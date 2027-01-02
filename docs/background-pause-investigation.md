# Background Pause Investigation (Jon2G/driftdroid#2)

Investigation of the report that backgrounding DriftDroid mid-race (offline, Mario Kart Wii PAL `RMCP01`) loses the race instead of pausing and resuming, despite `README.md` stating that the game pauses when backgrounded instead of fast-forwarding (`README.md:138`).

## Scope and Snapshot Limitations

This working copy contains only:

- `android/` (Java/Kotlin app shell and Gradle configuration; `android/app/src/main/cpp/` contains only the P1 stub `hello.cpp` and `CMakeLists.txt`, not the game runtime)
- `docs/`
- `README.md`
- `CONTRIBUTING.md`

It does **not** include `runtime/`, `aurora-main/`, `translator/`, `Launcher/`, or SDL3's native Android C sources (e.g. `SDL_android.c`). Because of that:

- Android lifecycle, manifest, surface callback, sensor, and diagnostics behavior are traced directly from source in this snapshot.
- Native runtime, Aurora window/Vulkan, SDL3 C bridge, audio backend, and guest timer/clock behavior are marked **unverified in this snapshot**. Where comments or docs in this repo describe native behavior, those citations are identified as secondhand comments/docs rather than directly verified native source.

### Native files required to complete verification

Referenced in comments and docs across `android/` and `docs/` (absent from this snapshot):

- `aurora-main/lib/window.cpp` — `g_surfaceReady`, `aurora::window::is_presentable()`, `aurora::window::is_paused()`, `aurora::window::poll_events()`, `SDL_WaitEvent` blocking, gamepad event dispatch (`SDLSurface.java:38-44`, `MainActivity.kt:606`)
- `aurora-main/lib/webgpu/gpu.cpp` — `webgpu::initialize()`, Vulkan surface/swapchain creation and `QueuePresent` / `VK_ERROR_SURFACE_LOST_KHR` handling (`docs/android-gpu-compatibility.md:99`, `ModePickerActivity.kt:75-78`)
- `runtime/src/android_jni_bridge.cpp` — JNI entry points, `freopen()` redirect to `android_runtime_attempt.log`, callbacks back to `MainActivity` (`ModePickerActivity.kt:1105-1109`)
- `runtime/src/main.cpp` — `RuntimeMain`, per-run `Logs/<product>_<epoch>_pid<pid>/console.log` creation, signal/fault handling (`ModePickerActivity.kt:1105-1109`, `android/app/src/main/cpp/hello.cpp:32`)
- `runtime/src/hle/vi.cpp` — `VIWaitForRetrace_HLE_801b99ec` / `AdvanceRetrace` and frame timing (`docs/gecko-codes.md:83`)
- `runtime/src/hle/audio/ax_mix.cpp` and `audio_backend.cpp` — background audio close/reopen (`MainActivity.kt:212`, `ExternalMediaDetector.kt:19`, `docs/ported-changes.md:46`)
- `runtime/src/hle/input/pad.cpp` and `runtime/src/hle/input/wii_remote_input.cpp` — `nativeIsDriving()` and touch/motion input handling (`TouchInputBridge.kt:41, 53`)
- `runtime/src/android_touch_controls.cpp` — virtual gamepad backing touch controls (`TouchInputBridge.kt:5`)
- `runtime/src/settings_overlay.cpp` — settings sidebar state (`MainActivity.kt:56, 464, 622`)
- `runtime/src/combined_product.cpp` — `RuntimeProduct` provider (`MainActivity.kt:247`)
- Upstream SDL3 Android C backend (`SDL_android.c` or equivalent, not in snapshot) — `nativePause()`, `nativeResume()`, `nativeFocusChanged()`, `nativeLowMemory()`, `onNativeSurfaceDestroyed()`, `onNativeSurfaceChanged()`, `nativeAllowRecreateActivity()`, `nativeCheckSDLThreadCounter()`, `nativeSendQuit()`, `nativeQuit()`, `Android_ResumeSem`

---

## 1. How Backgrounding Is Supposed to Work Today

DriftDroid is a static ARM64 recompilation of Mario Kart Wii, not a VM/emulator (`README.md:10-12`, `docs/gecko-codes.md:10`). There is no guest state serialization or save-state snapshot anywhere in `android/`. Preserving a race across backgrounding relies entirely on the OS keeping the process and `MainActivity` alive while the SDL/Aurora layer pauses rendering and guest execution.

### 1.1 Manifest, SDK Level, and Process Configuration

- `android/app/build.gradle.kts:12-16`: `minSdk = 29`, `targetSdk = 34`, `versionName = "1.4.2"`, `versionCode = 9`.
- Because `minSdk` is 29 (`>= 24`), `SDLActivity.mHasMultiWindow` is **always `true`** on every supported device (`android/app/src/main/java/org/libsdl/app/SDLActivity.java:169`):
  ```java
  public static final boolean mHasMultiWindow = (Build.VERSION.SDK_INT >= 24 /* Android 7.0 (N) */);
  ```
- `android/app/src/main/AndroidManifest.xml:40-54`:
  - `ModePickerActivity` is the `MAIN`/`LAUNCHER` activity (no `launchMode`, no `configChanges`).
  - `MainActivity` has `android:exported="true"`, `android:screenOrientation="sensorLandscape"`, and:
    ```xml
    android:configChanges="layoutDirection|locale|orientation|uiMode|screenLayout|screenSize|smallestScreenSize|keyboard|keyboardHidden|navigation"
    ```
    Notice `density`, `fontScale`, `colorMode`, `fontWeightAdjustment`, `touchscreen`, `mcc`, and `mnc` are **not** masked. Also `MainActivity` uses the default `launchMode="standard"` (not `singleTop`/`singleTask`).
  - No foreground service runs during gameplay. `RetroRewindInstallService` (`android/app/src/main/AndroidManifest.xml:65-68`, `android/app/src/main/kotlin/com/driftdroid/android/RetroRewindInstallService.kt:18-26`) only runs while downloading/extracting Retro Rewind.
- `MainActivity` has **no** `onSaveInstanceState` override. Only `ModePickerActivity.onSaveInstanceState()` exists, saving `STATE_TAB` (`android/app/src/main/kotlin/com/driftdroid/android/ModePickerActivity.kt:156-159`).
- `MainActivity` tracks loaded state in process-wide companion-object statics: `sLoadedProduct` and `sLoadedOverlayRoots` (`android/app/src/main/kotlin/com/driftdroid/android/MainActivity.kt:692-703`). These survive Activity recreation only if the process stays alive, and are wiped on process death.

### 1.2 Startup and Native Thread Entry

- `ModePickerActivity.launchProduct()` (`ModePickerActivity.kt:901-913`) and `ModePickerActivity.playModGame()` (`ModePickerActivity.kt:830-832`) launch `MainActivity` via `startActivity(intent)` with `EXTRA_PRODUCT` and no `FLAG_ACTIVITY_SINGLE_TOP` / `FLAG_ACTIVITY_REORDER_TO_FRONT` flags.
- `MainActivity.onCreate()` (`MainActivity.kt:156-278`):
  - If `sLoadedProduct != null` and either `resolvedProduct` or `overlayRoots` changed, calls `restartIntoProduct()` (`MainActivity.kt:168-180, 371-383`), which launches `RestartActivity` (in `:restart` process) and calls `Process.killProcess(Process.myPid())`.
  - Sets `sLoadedProduct` and `sLoadedOverlayRoots`, loads native libraries, prepares bundled assets, acquires `MulticastLock`, calls `nativeSetInstallPaths`, `nativeSetSystemLanguage`, `nativeSetDeviceCanVibrate`, optional `nativeSetRetroRewindRoot`/`nativeAddOverlayRoot`, `nativeSetDetectedWidescreen`, `nativeSetActiveProduct`, then calls `super.onCreate(savedInstanceState)` (`SDLActivity.onCreate()`).
- `SDLActivity.onCreate()` (`SDLActivity.java:359-468`):
  - Guards against Activity recreation: if `mSDLMainFinished || mActivityCreated` (`SDLActivity.java:359`) or `nativeCheckSDLThreadCounter() != 0` (`SDLActivity.java:434-435`), calls `SDLActivity.nativeAllowRecreateActivity()`. If it returns `false`, logs `"activity finished"` (or `"activity finished // run_count: ..."`) and calls `System.exit(0)` (`SDLActivity.java:367-369, 440-442`).
  - Creates `SDLSurface` inside `mLayout` (`RelativeLayout`).
- `SDLThread` starts in `SDLActivity.handleNativeState()` (`SDLActivity.java:851-860`) only once `mSurface.mIsSurfaceReady && (mHasFocus || mHasMultiWindow) && mIsResumedCalled`. It runs `SDLMain.run()` (`SDLActivity.java:2157-2184`) at `THREAD_PRIORITY_URGENT_DISPLAY`, which invokes `nativeRunMain(library, "SDL_main", arguments)` (`SDLActivity.java:256-263`).
- Documented native worker threads (`docs/android-performance.md:40-41`): `SDLThread`, `GxWorker`, `FrameWorker`, `Presenter`, `ShaderWorker`, plus audio mixing worker (`mix_worker`, `docs/android-performance.md:22`).

### 1.3 Lifecycle Callbacks on Backgrounding

Because `mHasMultiWindow` is always `true` (`SDLActivity.java:169`), callbacks behave differently for partial focus loss vs. full backgrounding:

1. **Focus loss (`onWindowFocusChanged(false)`)** — `SDLActivity.java:619-642`:
   - Logs `"onWindowFocusChanged(): false"`.
   - Sets `mHasFocus = false` and calls `nativeFocusChanged(false)`.
   - Does **not** call `nativePause()` because `if (!mHasMultiWindow)` is always false (`SDLActivity.java:637-640`).
2. **Pause (`onPause()`)** — `MainActivity.kt:443-450` → `SDLActivity.onPause()` (`SDLActivity.java:531-541`):
   - `SDLActivity.onPause()` logs `"onPause()"`, calls `mHIDDeviceManager.setFrozen(true)`, and does **not** call `pauseNativeThread()` because `if (!mHasMultiWindow)` is always false (`SDLActivity.java:538-540`).
   - `MainActivity.onPause()` stops `motionSteering`, `wiiWheel`, `externalMediaDetector`, `thermalMonitor`, and calls `DeviceRumble.setPaused(true)`. It makes **no** native pause JNI call.
   - Touch views (`TouchButtonView.kt:171`, `TouchJoystickView.kt:113`) do not clear state in `onPause()`; they rely on `ACTION_UP`/`ACTION_CANCEL`.
3. **Surface teardown (`SDLSurface.surfaceDestroyed()`)** — `SDLSurface.java:112-122`:
   - Logs `"surfaceDestroyed()"`.
   - Sets `SDLActivity.mNextNativeState = NativeState.PAUSED` and calls `SDLActivity.handleNativeState()` (`SDLActivity.java:839-848`), which calls **`SDLActivity.nativePause()`** (if `mSDLThread != null`), calls `mSurface.handlePause()` (no-op for accelerometer because `SDLSurface.enableSensor()` returns early for `Sensor.TYPE_ACCELEROMETER` at `SDLSurface.java:342-344`), and sets `mCurrentNativeState = PAUSED`.
   - **After** `nativePause()` returns, sets `mIsSurfaceReady = false`, calls **`auroraNativeSetSurfaceReady(false)`**, and calls **`SDLActivity.onNativeSurfaceDestroyed()`**.
   - Per comment at `SDLSurface.java:38-44`, `auroraNativeSetSurfaceReady(boolean)` toggles `g_surfaceReady` in `aurora-main/lib/window.cpp`, making `aurora::window::is_presentable()` false and `is_paused()` true so `aurora::window::poll_events()` blocks in an infinite-timeout `SDL_WaitEvent`. Actual native implementation is **unverified in this snapshot**.
4. **Stop (`onStop()`)** — `SDLActivity.java:557-563`:
   - Logs `"onStop()"`.
   - Calls `pauseNativeThread()` (`mNextNativeState = PAUSED; mIsResumedCalled = false; handleNativeState()`).
   - If `surfaceDestroyed()` already ran, `mCurrentNativeState == PAUSED` so `handleNativeState()` returns early (`SDLActivity.java:826-829`) and only `mIsResumedCalled = false` takes effect.
5. **Memory pressure (`onTrimMemory(int level)`)** — `SDLActivity.java:645-654`:
   - Logs `"onTrimMemory()"` (does not log `level`) and unconditionally calls `SDLActivity.nativeLowMemory()` for **every** trim level. Native reaction is **unverified in this snapshot**.
6. **Destroy (`onDestroy()`)** — `MainActivity.kt:385-389` → `SDLActivity.onDestroy()` (`SDLActivity.java:681-716`):
   - `MainActivity.onDestroy()` releases `multicastLock`.
   - `SDLActivity.onDestroy()` logs `"onDestroy()"`, releases `HIDDeviceManager` and `SDLAudioManager`, sends **`SDLActivity.nativeSendQuit()`**, waits up to **1000 ms** on `mSDLThread.join(1000)`, then calls **`SDLActivity.nativeQuit()`**.

### 1.4 Lifecycle Callbacks on Resume

1. **Start (`onStart()`)** — `SDLActivity.java:566-572`:
   - Calls `resumeNativeThread()` (`mNextNativeState = RESUMED; mIsResumedCalled = true; handleNativeState()`). If `mSurface.mIsSurfaceReady` is still `false`, `handleNativeState()` does not resume yet (`SDLActivity.java:852`).
2. **Resume (`onResume()`)** — `MainActivity.kt:452-462` → `SDLActivity.onResume()` (`SDLActivity.java:544-554`):
   - `SDLActivity.onResume()` unfreezes `mHIDDeviceManager`; does **not** call `resumeNativeThread()` because `mHasMultiWindow` is true.
   - `MainActivity.onResume()` restarts `wiiWheel` or `motionSteering`, `externalMediaDetector`, `thermalMonitor`, and calls `DeviceRumble.setPaused(false)` **before** `surfaceChanged()` runs.
3. **Surface recreation (`surfaceCreated()` → `surfaceChanged()`)** — `SDLSurface.java:105-108, 126-226`:
   - `surfaceCreated()` calls `SDLActivity.onNativeSurfaceCreated()`.
   - `surfaceChanged()` calls `Surface.setFrameRate()`, `nativeSetScreenResolution()`, `onNativeResize()`. The orientation-mismatch `skip` guard is disabled on API 24+ (`SDLSurface.java:204-208`).
   - Calls `SDLActivity.onNativeSurfaceChanged()`, sets `mIsSurfaceReady = true`, calls `auroraNativeSetSurfaceReady(true)`, sets `mNextNativeState = RESUMED`, and calls `SDLActivity.handleNativeState()`.
   - Because `mHasMultiWindow` is always true, `mSurface.mIsSurfaceReady && (mHasFocus || mHasMultiWindow) && mIsResumedCalled` (`SDLActivity.java:852`) passes even before `onWindowFocusChanged(true)`. Since `mSDLThread != null`, it calls **`SDLActivity.nativeResume()`** (`SDLActivity.java:864`) and `mSurface.handleResume()`.
4. **Focus regain (`onWindowFocusChanged(true)`)** — `SDLActivity.java:627-633`:
   - Sets `mHasFocus = true`, calls `handleNativeState()`, then `nativeFocusChanged(true)`.

### 1.5 Native Bridge, Emulator Pause/Resume, and Timing/Clock Handling

- **JNI pause/resume bridge**: `SDLActivity` declares `nativePause()`, `nativeResume()`, `nativeFocusChanged(boolean)`, `nativeLowMemory()`, `nativeSendQuit()`, `nativeQuit()`, `onNativeSurfaceCreated()`, `onNativeSurfaceChanged()`, `onNativeSurfaceDestroyed()` (`SDLActivity.java:1055-1071`). `SDLSurface` adds `auroraNativeSetSurfaceReady(boolean)` (`SDLSurface.java:44`).
- **Pause/resume entry points in core**: **unverified in this snapshot**. Only two secondhand references exist:
  - `SDLSurface.java:38-44` states `g_surfaceReady` in `aurora-main/lib/window.cpp` causes `aurora::window::poll_events()` to block in `SDL_WaitEvent`.
  - `docs/ported-changes.md:46` and `docs/release-notes-1.4.2.md:81` note Android sound output closes in the background and reopens on return.
- **Timing/clock handling on resume**: **unverified in this snapshot**. `README.md:138` promises no fast-forwarding after backgrounding, and `docs/gecko-codes.md:83` cites `VIWaitForRetrace_HLE_801b99ec` / `AdvanceRetrace` in `runtime/src/hle/vi.cpp`, while `docs/ported-changes.md:23` notes the game clock starts at the real local date. Whether elapsed wall/monotonic time is clamped or frozen across `nativePause()` / `auroraNativeSetSurfaceReady(false)` — and whether audio/alarm/race timers jump on resume — cannot be verified without `runtime/src/hle/vi.cpp` and `aurora-main/lib/window.cpp`.

---

## 2. Ranked Root-Cause Hypotheses

Ranked by likelihood of producing *"race gone on return"* given evidence in this snapshot.

### Rank 1 — Android kills the backgrounded process (LMK / OEM background kill), with no resume snapshot

- **Evidence for:**
  - Heavy native memory footprint: `docs/release-notes-1.4.2.md:69` explicitly notes reducing initial graphics memory reservation *"for phones that close the game when memory runs out (#53)"*.
  - `ModePickerActivity.kt:1158-1162` explicitly notes silent kills with no crash log are often Android low-memory kills (which is why `exit_reasons.txt` was added to diagnostics).
  - `RetroRewindInstallService.kt:18-24` explicitly notes Android reclaims backgrounded activity processes unless a foreground service is active; **no foreground service runs during gameplay**.
  - There is zero saved-state / resume-snapshot persistence (`MainActivity` has no `onSaveInstanceState`; `sLoadedProduct` and `sLoadedOverlayRoots` at `MainActivity.kt:692-699` live only in memory).
  - `SDLActivity.onTrimMemory()` (`SDLActivity.java:645-654`) forwards every trim level straight to `nativeLowMemory()`; native handling (including whether it drops state or triggers anything fatal) is unverified.
- **Evidence against:**
  - Does not explain losing the race after a very brief switch (e.g. 1–2 s) on a phone with ample free RAM, nor on a notification shade pull-down.
- **Observable symptom:**
  - On return, the app cold-starts to `ModePickerActivity` (or boots Mario Kart Wii from the start in `MainActivity`).
  - `adb shell pidof com.driftdroid.android` changes (or is empty while backgrounded).
  - `exit_reasons.txt` in **Export diagnostics** shows `REASON_LOW_MEMORY` (or `REASON_SIGNALED` / OEM kill) with `pss`/`rss` MiB and a timestamp during the background interval.
  - A new `Logs/<product>_<epoch>_pid<pid>/` folder appears in diagnostics.

### Rank 2 — Activity destruction/recreation triggers `nativeQuit()` and `System.exit(0)`

- **Evidence for:**
  - `SDLActivity.onDestroy()` (`SDLActivity.java:696-714`) unconditionally calls `nativeSendQuit()`, waits at most `1000` ms on `mSDLThread.join(1000)`, and calls `nativeQuit()`, tearing down the running game even on non-user-initiated Activity recreation.
  - `SDLActivity.onCreate()` (`SDLActivity.java:359-371, 434-444`) checks `mSDLMainFinished || mActivityCreated` and `nativeCheckSDLThreadCounter() != 0`; unless `nativeAllowRecreateActivity()` returns `true` (unverified — SDL3 normally defaults to `false`), it calls `System.exit(0)`.
  - `MainActivity`'s `android:configChanges` (`AndroidManifest.xml:53`) omits `density`, `fontScale`, `colorMode`, `fontWeightAdjustment`, `touchscreen`, `mcc`, and `mnc`, so any of those changing while backgrounded (or having "Don't keep activities" enabled) destroys and recreates `MainActivity`.
  - `MainActivity` uses default `launchMode="standard"` (`AndroidManifest.xml:49-54`) and `ModePickerActivity` launches it without `FLAG_ACTIVITY_SINGLE_TOP` or `FLAG_ACTIVITY_REORDER_TO_FRONT` (`ModePickerActivity.kt:830-832, 910-912`). If the user returns via `ModePickerActivity` and presses Play while `MainActivity` is already alive, a second `MainActivity` hits the `mActivityCreated` → `System.exit(0)` path.
  - Separately, `MainActivity.onCreate()` (`MainActivity.kt:168-180, 371-383`) calls `restartIntoProduct()` (`Process.killProcess`) if `sLoadedProduct` or `sLoadedOverlayRoots` differs.
- **Evidence against:**
  - Standard Home-button backgrounding followed by switching back via Recents does not normally destroy `MainActivity` unless "Don't keep activities", a non-masked config change, or system reclamation occurs.
- **Observable symptom:**
  - Instant loss of the race even after a 1-second background switch on a device with plenty of RAM.
  - Logcat (`SDL` tag) shows `onDestroy()` followed by `onCreate()` → `activity finished` (or `activity finished // run_count: ...`).
  - `exit_reasons.txt` shows `REASON_EXIT_SELF` (from `System.exit(0)`) rather than `REASON_LOW_MEMORY`.

### Rank 3 — GPU / Vulkan surface loss crash (`VK_ERROR_SURFACE_LOST_KHR`) or surface-teardown crash

- **Evidence for:**
  - **Explicit on-device precedent in this repository**: `ModePickerActivity.kt:75-78` states that handing the screen to Android UI while a live game session's GPU surface is running *"lost the WebGPU/Vulkan surface on-device (`QueuePresent failed with VK_ERROR_SURFACE_LOST_KHR`) and crashed the game."*
  - `docs/ported-changes.md:17` cites WiiCompiled PR #308 (*"Wait for the GPU before releasing the screen surface"*), confirming teardown timing against active GPU work is a known hazard.
  - `SDLSurface.surfaceDestroyed()` (`SDLSurface.java:116-121`) calls `handleNativeState()` (`nativePause()`) **before** `mIsSurfaceReady = false`, `auroraNativeSetSurfaceReady(false)`, and `onNativeSurfaceDestroyed()`. If `nativePause()` does not synchronously drain `GxWorker`, `FrameWorker`, and `Presenter` (unverified), a worker can still submit/present to a torn-down surface.
  - Multithreaded graphics is enabled by default on Vulkan phones with at least four fast cores (`docs/release-notes-1.4.2.md:67-68`).
  - Native surface-recreation and `VK_ERROR_SURFACE_LOST_KHR` recovery in `aurora-main/lib/webgpu/gpu.cpp` and `aurora-main/lib/window.cpp` are **unverified in this snapshot**.
- **Evidence against:**
  - Typically manifests as a native crash/abort rather than silently failing to pause; usually does not trigger on a pure notification shade pull-down unless that OEM destroys/resizes the `SurfaceView`.
- **Observable symptom:**
  - App crashes or restarts to `ModePickerActivity` / title screen immediately upon backgrounding or immediately upon resuming (sometimes with a black frame first).
  - `exit_reasons.txt` shows `REASON_CRASH_NATIVE` or `REASON_SIGNALED`.
  - `android_runtime_attempt.log` or `Logs/*/console.log` ends with `VK_ERROR_SURFACE_LOST_KHR` or a Vulkan/Dawn/Aurora fatal error.

### Rank 4 — Pause never reaches the core during partial backgrounding (`mHasMultiWindow` always `true`)

- **Evidence for:**
  - `minSdk = 29` (`android/app/build.gradle.kts:13`) guarantees `SDLActivity.mHasMultiWindow == true` (`SDLActivity.java:169`).
  - Consequently, `SDLActivity.onPause()` (`SDLActivity.java:538-540`) and `SDLActivity.onWindowFocusChanged(false)` (`SDLActivity.java:637-640`) **never** call `nativePause()`.
  - `MainActivity.onPause()` (`MainActivity.kt:443-450`) stops only Kotlin sensors/monitors and `DeviceRumble`; it makes no native pause call.
  - During partial overlays (notification shade, heads-up incoming call, system dialog, split-screen keeping `MainActivity` visible), neither `onStop()` nor `surfaceDestroyed()` fires, so gameplay can continue unpaused while touch/sensor/HID input is frozen or stopped.
  - Whether native reacts to `nativeFocusChanged(false)` at all is **unverified in this snapshot**.
- **Evidence against:**
  - When `surfaceDestroyed()` **does** run (normal Home button / app switcher / lock screen), `SDLSurface.java:116-120` does call `nativePause()` and `auroraNativeSetSurfaceReady(false)`. So this hypothesis explains "the race kept running and finished/lost" rather than "the app restarted to the launcher/title screen".
- **Observable symptom:**
  - **Same PID** (`pidof` unchanged); on return you are still inside the race or on its results screen (not the title screen or `ModePickerActivity`), but the kart kept driving / timer advanced / race ended while you were away. Audio may also continue during the overlay.

### Rank 5 — Lifecycle vs. emulation-thread race condition

- **Evidence for:**
  - `SDLActivity.mNextNativeState` and `mCurrentNativeState` (`SDLActivity.java:207-208, 824-870`) are plain non-volatile static fields with no synchronization.
  - `SDLSurface.surfaceDestroyed()` (`SDLSurface.java:116-121`) orders `nativePause()` before `auroraNativeSetSurfaceReady(false)` and `onNativeSurfaceDestroyed()`.
  - `SDLSurface.surfaceChanged()` (`SDLSurface.java:218-225`) triggers `nativeResume()` under `(mHasFocus || mHasMultiWindow)` (`SDLActivity.java:852`), which is always true, so native can resume before `onWindowFocusChanged(true)`.
  - `MainActivity.onResume()` (`MainActivity.kt:452-462`) restarts `MotionSteering`, `WiiWheelMode`, `DeviceRumble`, `ExternalMediaDetector`, and `ThermalMonitor` **before** `surfaceChanged()` calls `nativeResume()`, letting sensor JNI calls (`TouchInputBridge.nativeIsDriving()`, `nativeSetTouchAxis()`, `nativeSetMotionSteer()`, `nativePublishWiiRemoteMotion()`, `nativeWiiRemoteTrickPulse()`) hit native while still paused.
  - `SDLActivity.onDestroy()` (`SDLActivity.java:707-713`) joins `mSDLThread` for only 1000 ms before calling `nativeQuit()`.
  - `SDLSurface.java:38-44` documents a prior infinite `SDL_WaitEvent` hang when `g_surfaceReady` was false.
- **Evidence against:**
  - Timing-dependent; more likely to cause intermittent freezes, black screens, ANRs, or crashes than a deterministic reset every time.
- **Observable symptom:**
  - Intermittent hang/black screen on return, `REASON_ANR`, or sporadic `REASON_CRASH_NATIVE` when rapidly switching apps or toggling screen off/on.

### Rank 6 — Resume resets/reinitializes state or fast-forwards guest clock

- **Evidence for:**
  - On the Java/Kotlin side, `MainActivity.onCreate()` calls `restartIntoProduct()` only when product or overlay roots change (`MainActivity.kt:168-180`), not during normal `onResume()`.
  - On the native side, **unverified in this snapshot**: without `runtime/src/hle/vi.cpp`, `aurora-main/lib/window.cpp`, and `runtime/src/android_jni_bridge.cpp`, we cannot rule out a clock delta jump (`AdvanceRetrace` / guest timebase catching up across paused time) or unintended re-initialization on `onNativeSurfaceChanged()` / `nativeResume()`.
- **Evidence against:**
  - No reset path exists in `MainActivity.onResume()` or `SDLActivity.handleNativeState()`'s `else { nativeResume(); }` branch (`SDLActivity.java:863-865`), and `README.md:138` specifically states pause-on-background avoids fast-forwarding.
- **Observable symptom:**
  - **Same PID**, no crash in `exit_reasons.txt`: either a visible burst of fast-forward / timer jump straight to race completion upon returning, or the game rebooting from its intro inside the same process.

---

## 3. On-Device Discrimination Tests

Run each test while **offline** in a Mario Kart Wii PAL (`RMCP01`) race (note the lap, race timer, and position before leaving). Record `pidof` before and after:

```bash
adb shell pidof com.driftdroid.android
```

And capture Java/SDL lifecycle logs (exact log tag `"SDL"` from `SDLActivity.java:63` / `SDLSurface.java`, `"SDLAudio"` from `SDLAudioManager.java:14`; note `MainActivity.kt` has no `Log.*` calls):

```bash
adb logcat -c
adb logcat -v time SDL:V SDLAudio:V AndroidRuntime:E libc:F DEBUG:F '*:S'
```

After reproducing, collect **Settings > Export diagnostics** (`SettingsPage.kt:51`, `ModePickerActivity.kt:1114-1255`) and inspect:

- `exit_reasons.txt` — look for `REASON_LOW_MEMORY`, `REASON_EXIT_SELF`, `REASON_CRASH_NATIVE`, `REASON_SIGNALED`, `REASON_ANR`, plus `pss`/`rss` MiB and timestamps.
- `android_runtime_attempt.log` and newest `Logs/<product>_<epoch>_pid<pid>/console.log` — look for `QueuePresent failed with VK_ERROR_SURFACE_LOST_KHR` (`ModePickerActivity.kt:77`), Vulkan/Dawn/Aurora errors, or abrupt EOF during `surfaceDestroyed()` / `onResume()`. (On debug builds, `adb shell run-as com.driftdroid.android cat files/WiiCompiled/android_runtime_attempt.log` also works directly per `CONTRIBUTING.md:70-71`.)
- Thread activity when hung (thread names from `docs/android-performance.md:40-41`):
  ```bash
  adb shell top -H -b -n 1 -p $(adb shell pidof com.driftdroid.android)
  ```

### Test Matrix

| # | Scenario | What to do | What it discriminates |
|---|---|---|---|
| 1 | **Short background (2–5 s)** | Press Home mid-race, wait 3 s, return via Recents (do **not** tap the launcher icon). | Isolates **H2/H3/H5/H6** from **H1** (LMK rarely kills in 3 s). New PID + `REASON_LOW_MEMORY` = **H1**. New PID + `REASON_EXIT_SELF` + `"activity finished"` = **H2**. `VK_ERROR_SURFACE_LOST_KHR` / `REASON_CRASH_NATIVE` = **H3**. Same PID + timer jumped/advanced = **H4/H6**. |
| 2 | **Long background (2–5 min) + memory pressure** | Press Home mid-race, open a browser/camera/other heavy app for 3 min, return via Recents. | Specifically tests **H1**. Check `exit_reasons.txt` for `REASON_LOW_MEMORY` and `pss`/`rss` MiB, and `SDL` log for `onTrimMemory()`. |
| 3 | **Don't keep activities** | Developer options → enable **Don't keep activities**. Press Home, return via Recents. | Forces **H2** (Activity destruction without LMK). Confirms whether `SDLActivity.onDestroy()` → `nativeSendQuit()` / `nativeQuit()` and `onCreate()` → `"activity finished"` → `System.exit(0)` reproduce the exact user-reported symptom. |
| 4 | **Return via launcher icon vs. Recents** | Press Home mid-race; try returning via Recents, then repeat returning via app icon (and also test navigating to `ModePickerActivity` and tapping Play if reachable). | Tests **H2** duplicate-instance / `launchMode="standard"` path (`mActivityCreated` → `System.exit(0)`) and `MainActivity.restartIntoProduct()`. |
| 5 | **Notification shade / quick settings** | Pull down notification shade mid-race, wait 10–15 s, dismiss shade. Watch for `"onWindowFocusChanged(): false"` without `"surfaceDestroyed()"` or `"onPause()"`. | Directly tests **H4**. If race clock/kart progresses or audio keeps running, pause never reached the core during focus loss because `mHasMultiWindow` is always `true`. |
| 6 | **Incoming call / heads-up vs. full-screen call** | Receive a call (or alarm/system dialog) mid-race; test both heads-up banner and full-screen answer/decline, then return. | Heads-up tests **H4** (focus/audio loss without `surfaceDestroyed()`); full-screen tests **H3/H5** (surface teardown + audio route change + focus churn). |
| 7 | **Split-screen / multi-window** | Put DriftDroid into split-screen mid-race, tap the other pane for 10–15 s, tap back. | Directly tests **H4** (`onPause()` without `onStop()` / `surfaceDestroyed()`) and **H3** (surface resize via `surfaceChanged()`, log `"Window size:"`). |
| 8 | **Config change while backgrounded** | Background mid-race, change Android **Font size** or **Display size** (`fontScale`/`density`, omitted from `AndroidManifest.xml:53`), return. | Specifically tests **H2** unmasked `configChanges` causing Activity recreation. |
| 9 | **Vulkan vs. OpenGL ES comparison** | Repeat Test 1 and Test 6 with **Settings > Graphics** set to **OpenGL ES** (and on Vulkan, with Multithreaded graphics toggled off if available). | Distinguishes **H3** (Vulkan `VK_ERROR_SURFACE_LOST_KHR` / multithreaded worker race) from **H1/H2/H4**. |
| 10 | **Rapid background/foreground churn** | Quickly switch Home ↔ DriftDroid 10× mid-race (and also toggle screen power off/on). | Exposes **H5** lifecycle/thread races (black screen, hang, `REASON_ANR`, sporadic `REASON_CRASH_NATIVE`). |

### Key Log Strings to Look For

From this snapshot's Java sources (`SDLActivity.java`, `SDLSurface.java`):

- Lifecycle: `onCreate()`, `onStart()`, `onResume()`, `onPause()`, `onStop()`, `onDestroy()`, `onWindowFocusChanged(): false/true`, `onTrimMemory()`, `onConfigurationChanged()`
- Surface: `surfaceCreated()`, `surfaceDestroyed()`, `surfaceChanged()`, `Window size: <w>x<h>`, `Skip .. Surface is not ready.`
- Recreation/exit: `SDL main() finished`, `activity re-created`, `activity finished`, `activity re-created // run_count: <n>`, `activity finished // run_count: <n>`, `Problem stopping SDLThread: <e>`, `Finished main function`

From comments/docs referencing native logs:

- `QueuePresent failed with VK_ERROR_SURFACE_LOST_KHR` (`ModePickerActivity.kt:77`)
- Native log files in diagnostics zip: `android_runtime_attempt.log`, `Logs/<product>_<epoch>_pid<pid>/console.log`, `exit_reasons.txt`

---

## 4. Proposed Fix Scope per Hypothesis (Smallest First)

Nothing below has been implemented or verified in this investigation; all changes touching lifecycle, surface teardown, rendering, or audio require real-device verification (`CONTRIBUTING.md:59-64`).

1. **H4 — Pause on focus loss / `onPause()` (smallest Android-side change)**
   - First verify in `aurora-main/lib/window.cpp` and `runtime/src/hle/vi.cpp` whether `nativeFocusChanged(false)` already pauses or not.
   - If not: either trigger pause on `MainActivity.onPause()` / `onWindowFocusChanged(false)` (being careful about intentional split-screen expectations) or drive a dedicated native pause flag via JNI when the game loses foreground focus. Also clear held touch states / non-locked buttons on `onPause()` if stuck inputs occur.
   - *Cannot verify without native source & device:* whether `nativePause()` alone halts audio, guest timers, and all worker threads without deadlocking `SDL_WaitEvent`.

2. **H2 — Prevent accidental Activity recreation / duplicate `MainActivity` launches**
   - Add missing non-game-breaking `configChanges` (`density|fontScale|colorMode|fontWeightAdjustment|touchscreen|mcc|mnc`) to `MainActivity` in `AndroidManifest.xml:53` (confirming touch/HUD scaling remains correct).
   - Set `android:launchMode="singleTop"` (or `singleTask` carefully checked against `RestartActivity`) on `MainActivity` and/or pass `FLAG_ACTIVITY_REORDER_TO_FRONT` / `FLAG_ACTIVITY_SINGLE_TOP` from `ModePickerActivity` when `MainActivity.isGameLoaded` is true and product/overlays match.
   - Note: this does **not** solve "Don't keep activities" or true process kills; SDL3 cannot survive `onDestroy()`'s `nativeSendQuit()` / `nativeQuit()` without major lifecycle decoupling (moving runtime ownership out of Activity destruction into an Application/process-scoped controller) or a resume snapshot.
   - *Cannot verify without native source & device:* what `nativeAllowRecreateActivity()` returns in this build's SDL3 configuration.

3. **H5 — Fix lifecycle/thread ordering and synchronization**
   - Synchronize `SDLActivity.mNextNativeState` / `mCurrentNativeState` transitions (or make volatile + lock) in `SDLActivity.java`.
   - In `SDLSurface.surfaceDestroyed()` (`SDLSurface.java:116-121`), review ordering of `auroraNativeSetSurfaceReady(false)`, `onNativeSurfaceDestroyed()`, and `nativePause()` against the actual native implementation in `aurora-main/lib/window.cpp` so GPU workers cannot touch a dying surface and `SDL_WaitEvent` cannot deadlock.
   - Gate `MotionSteering` / `WiiWheelMode` / `DeviceRumble` restart in `MainActivity.onResume()` until after native resume / surface readiness if native JNI calls race with paused state.
   - *Cannot verify without native source & device:* exact locking order between `SDLThread`, `GxWorker`, `FrameWorker`, `Presenter`, and the UI thread.

4. **H3 — Harden Vulkan surface loss / swapchain recovery**
   - Inspect `aurora-main/lib/webgpu/gpu.cpp` and `aurora-main/lib/window.cpp` (and verify PR #308's GPU-wait coverage) to ensure `surfaceDestroyed()` drains all in-flight GPU/present work before releasing the `ANativeWindow`, and that `VK_ERROR_SURFACE_LOST_KHR` / `VK_ERROR_OUT_OF_DATE_KHR` triggers clean swapchain recreation on the next valid surface instead of aborting.
   - *Cannot verify without native source & device:* whether current `1.4.2` still hits `VK_ERROR_SURFACE_LOST_KHR` on background/resume or only in specific drivers/multithreaded mode.

5. **H6 — Fix clock jump / fast-forward or unexpected reset on resume**
   - Inspect `runtime/src/hle/vi.cpp` (`AdvanceRetrace`), guest timebase/OSGetTime handling, and `onNativeSurfaceChanged()` / `nativeResume()` paths to verify elapsed background time is frozen or clamped and no state re-init runs on resume.
   - *Cannot verify without native source & device:* all clock/timer logic lives outside this snapshot.

6. **H1 — Mitigate process death (and fallback to resume snapshot / save-states issue #1)**
   - **Small mitigation (not a guarantee):** Inspect `SDLActivity.nativeLowMemory()` reaction to `onTrimMemory()` (`SDLActivity.java:645-654`) so minor trim levels (`TRIM_MEMORY_UI_HIDDEN`) do not discard live state or destabilize the runtime; avoid unnecessary allocations/caches while backgrounded (building on `1.4.2`'s reduced initial graphics memory reservation).
   - **Medium mitigation (risky/policy-sensitive):** Running a foreground service during background pause only slightly lowers kill priority on some OEMs and carries Android foreground-service policy/notification UX tradeoffs; it cannot prevent force-kills or extreme memory pressure.
   - **True fix for process death (fallback if H1 is confirmed):** A lightweight **resume snapshot** (save-states, issue #1) — serialize guest RAM, CPU/register/fiber state, and required HLE/audio/VI state when backgrounded (`onStop()` / `surfaceDestroyed()`), and restore on cold relaunch. Because DriftDroid runs statically recompiled native ARM64 code with multi-threaded HLE (`GxWorker`, `FrameWorker`, `Presenter`, `mix_worker`), deterministic snapshotting is a much larger engineering effort than lifecycle/surface fixes, so it should be treated as the dedicated fallback for **H1** (and "Don't keep activities" under **H2**) rather than a quick patch for **H2–H6**.
