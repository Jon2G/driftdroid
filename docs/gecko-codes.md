# Gecko Code Support — Maintainer Decision

**Issue:** `Jon2G/driftdroid#3` ("[Feature] Gecko code support (or a documented equivalent)")  
**Status:** Decided — classic Gecko code handler support is **out of scope** as-is.

## 1. Decision Summary

DriftDroid will **not** implement a classic WiiRd/Gecko code handler (`codehandler.bin` / runtime PowerPC cheat engine).

Because DriftDroid runs Mario Kart Wii as ahead-of-time statically recompiled native ARM64 code with no PowerPC interpreter or JIT at runtime (`README.md`), it cannot execute arbitrary PowerPC payloads (`C0`, `C2`, `D2`, etc.) or follow arbitrary runtime writes into executable memory (`04`/`06` patches against `.text`). The runtime actively forbids unapproved writes to executable guest memory (`runtime/src/recomp_mod_loader.cpp`, `runtime/src/guest_flat_memory.cpp`) and keeps the WFC codehandler probe word at `0x80001920` clean (`translator/src/Translator.Core/Mods/KamekPatchPlanner.cs`).

**Supported equivalents today:**

- **File-overlay mods** (Riivolution-shaped packs and loose archives) managed by `ModManager` (`android/app/src/main/kotlin/com/driftdroid/android/ModManager.kt`) and served by the DVD/Riivolution HLE (`runtime/src/hle/storage/riivolution.cpp`, `runtime/src/hle/storage/dvd.cpp`). On Switch, enabled mods under the mods folder are discovered via `runtime/src/switch_mods.cpp`.
- **Retro Rewind `Patches` folder overrides** laid out by `RetroRewindPatches.sync` (`android/app/src/main/kotlin/com/driftdroid/android/mods/RetroRewindPatches.kt`), including loose archive overrides (`Name.race.szs`) merged by Retro Rewind's compiled Pulsar code.
- **Built-in Retro Rewind and mod-game code patches**, translated ahead of time from Kamek `Code.pul` binaries into native C++/ARM64 overlays (`translator/src/Translator.Cli/Program.cs`, `translator/src/Translator.Core/Mods/OverlayFunctionBuilder.cs`, `translator/src/Translator.Core/Mods/ModDataPatchWriter.cs`) and distributed either in the APK or via **DriftDroid Builder game packs / mod packs** (`android/app/src/main/kotlin/com/driftdroid/android/GamePack.kt`, `android/app/src/main/kotlin/com/driftdroid/android/ModGames.kt`, `docs/pc-builder.md`).
- **Native runtime features** that replace specific popular Gecko codes cleanly in host C++ (for example, dynamic widescreen/ultrawide/portrait aspect ratio in `runtime/src/hle/gx/gx_dynamic_aspect.h` and `runtime/src/dynamic_aspect.cpp`, verified against a reference Gecko patch at 2560x1080).

A narrow future path—build-time or restricted translation of **data-only** RAM-write codes for offline play—is technically feasible and outlined in [Section 4](#4-possible-future-partial-support-path), but requires maintainer approval and infrastructure that does not exist today.

---

## 2. How This Codebase Executes Code and Applies Mods

Every claim below is grounded in the current repository layout.

### 2.1 Static recompilation (no PowerPC at runtime)

- Mario Kart Wii (`main.dol` and `rel/StaticR.rel`, clean PAL `RMCP01` only) is translated offline to C++ and compiled into native ARM64 libraries (`libWiiCompiled.so` / `libGameCombined.so`) (`README.md`, `docs/pc-builder.md`).
- There is no PowerPC interpreter, JIT, or dynamic code cache at runtime. Guest instructions do not execute out of guest RAM.
- Guest memory is backed by a flat 4 GiB virtual address space (`GuestFlat`, `runtime/include/guest_flat_memory.h`) with two views:
  - The **guest view** (`MKW_FLAT_GUEST_BASE`) uses OS page protections (`PROT_NONE` / `PROT_READ` / `PROT_READ | PROT_WRITE`) to trap MMIO, deferred EFB reads, and writes to executable pages (`runtime/src/guest_flat_memory.cpp`).
  - The **host view** (`GuestFlat::HostPointer`) lets native runtime code (DVD reads, image loading, HLE, GX) write unchecked.
  - Note: on Nintendo Switch, Horizon OS rejects sub-range permission changes on these aliased views, so `GuestFlat` falls back to the checked path (`runtime/src/guest_flat_memory.cpp`).
- Both the flat page-fault path (`GuestFlat::HandleAccessViolation` in `runtime/src/guest_flat_memory.cpp`) and the checked scalar write path (`WriteScalar` in `runtime/src/memory.cpp`) call `RecompMod::HandleExecutableWrite`. Any write into a registered executable range aborts the process with a fatal error unless it is a known `StaticR.rel` loader relocation or an explicitly registered runtime-patched instruction (`runtime/src/recomp_mod_loader.cpp`).
- The runtime registers translated executable ranges from `baseManifest.Sections` during mod initialization (`ModDataPatchWriter.cs`).

### 2.2 File-overlay mods and Retro Rewind `Patches` layout

- **Android mod management (`android/app/src/main/kotlin/com/driftdroid/android/ModManager.kt`):**
  - Each installed mod lives in its own subdirectory under `WiiCompiled/TexturePacks` (legacy folder name preserved for existing installs).
  - Priority order is stored in `.mod_order` (index `0` wins). Disabled mods carry a `.disabled` marker.
  - On launch, `MainActivity.onCreate` calls `ModManager.prepareEnabledPacks(this)` (which ensures Riivolution XML choices and adds PAL `_E.szs` twins for `_U.szs` UI archives via `RetroRewindPatches.addRegionTwins`), gathers `enabledOverlayRoots`, and passes each root to native code via `nativeAddOverlayRoot` (`android/app/src/main/kotlin/com/driftdroid/android/MainActivity.kt`, `runtime/src/android_jni_bridge.cpp`).
  - Changes require restarting the game because `RuntimeRiivolution::Overlays()` caches roots once at DVD init (`MainActivity.kt`, `runtime/src/hle/storage/riivolution.cpp`).
- **Switch mod management (`runtime/src/switch_mods.cpp`):**
  - Uses the same `.disabled` marker and `.mod_order` convention; `RiivoDiscoverRoots` adds enabled roots ahead of the Retro Rewind pack (`runtime/src/hle/storage/riivolution.cpp`).
- **DVD / Riivolution serving (`runtime/src/hle/storage/riivolution.cpp`, `runtime/src/hle/storage/dvd.cpp`):**
  - `DVDInit` applies overlays in reverse discovery order (`overlays.rbegin()`..`rend()`), so earlier-discovered roots win file-path collisions (`runtime/src/hle/storage/dvd.cpp`).
  - Roots with `riivolution/*.xml` apply `<file>`, `<folder>`, and `<savegame>` patches. Roots without XML fall back to recursive by-filename matching (`ApplyFolderByNameMapping`).
  - **Important:** Riivolution `<memory>` patches—including the `ocarina` attribute—are parsed by `runtime/include/hle/riivolution_contract.h` and **deliberately never applied** at runtime. The header states explicitly: *"guest code patching belongs to the translator's Code.pul/lowmem pipeline, not the runtime."*
- **Retro Rewind `Patches` folder (`android/app/src/main/kotlin/com/driftdroid/android/mods/RetroRewindPatches.kt`):**
  - On a fresh Retro Rewind start (`MainActivity.kt`), `ModManager.syncRetroRewindPatches` hard-links (or copies) files from enabled non-Riivolution mods into `<retroRewindRoot>/Patches`, tracking app-placed files in `.driftdroid_patches.txt`.
  - Loose archive overrides matching `*.<tag>.szs` (for example `Name.race.szs`) receive a numeric priority prefix (`<index>.<name>`) so Retro Rewind's compiled Pulsar code can resolve conflicts when merging them into game archives.

### 2.3 How Retro Rewind code patches are incorporated

- Retro Rewind's code lives in `RetroRewind6/Binaries/Code.pul` (a Kamek PowerPC binary).
- At **build time**, the translator (`translator/src/Translator.Cli/Program.cs`) loads `Code.pul` (`KamekPulFile.Load`), selects the PAL region (`P`), suppresses the legacy Retro WFC bootstrap hook if configured (`translator/src/Translator.Core/Mods/Mkwii/RetroWfcBootstrapSuppressor.cs`), validates any shared Retro WFC payload (`translator/src/Translator.Core/Mods/Mkwii/RetroWfcContractLoweringPlanner.cs`), and classifies every Kamek command (`translator/src/Translator.Core/Mods/KamekPatchPlanner.cs`).
- Supported Kamek commands (`translator/src/Translator.Core/Parsing/Kamek/KamekCommandId.cs`):
  - Relocations/pointers: `Addr32` (`WritePointer`), `Addr16Lo`, `Addr16Hi`, `Addr16Ha`, `Rel24`
  - Direct/conditional writes: `Write32`, `Write16`, `Write8`, `CondWritePointer`, `CondWrite32`, `CondWrite16`, `CondWrite8`
  - Control flow: `Branch`, `BranchLink`
- `OverlayFunctionBuilder.BuildAndWrite` (`translator/src/Translator.Core/Mods/OverlayFunctionBuilder.cs`) builds a relocated Kamek module image and patched base-function images, which the translator compiles into native C++/ARM64 overlay functions.
- `ModDataPatchWriter.Write` (`translator/src/Translator.Core/Mods/ModDataPatchWriter.cs`) generates C++ that:
  - Copies the Kamek module image into guest RAM and zeroes its BSS (`InitializeModuleImage`).
  - Writes the source Kamek SHA-1 digest to `0x800017B0` when present.
  - Applies static data patches (`Memory::Write8/16/32`) and conditional data patches.
  - Applies executable shadow writes to guest RAM (`PatchGuestU8/16/32` via unchecked host pointer) *before* registering executable guard ranges (`RegisterExecutableRanges`). The shadow bytes keep guest-RAM reads consistent while the compiled overlay functions supply the actual executed code.
  - Registers `RunCtors` and optional `RunRetroWfcInitializer` as post-REL initializers.
  - Defers all registration behind `RecompMod::RegisterProfileInitializer("retro_rewind", ...)` so combined libraries (`libGameCombined.so`) do not apply Retro Rewind patches when running the base game (`runtime/src/product/combined_product.cpp`).
- **WFC codehandler probe guard:** `KamekPatchPlanner` explicitly classifies writes to `0x80001920..0x80001924` as `DroppedReservedRegion` so the WFC anticheat probe reads an untouched word (`translator/src/Translator.Core/Mods/KamekPatchPlanner.cs`, `translator/src/Translator.Cli/Program.cs`).
- **Runtime compatibility check:** On Android, `RetroRewindCatalog` checks `Code.pul`'s SHA-256 against the built-in hash or the active game pack's `retroRewindCodeSha256` (`android/app/src/main/kotlin/com/driftdroid/android/RetroRewindCatalog.kt`, `android/app/src/main/kotlin/com/driftdroid/android/GamePack.kt`). Asset-only updates work automatically; code updates require either a new APK release or a game pack produced by DriftDroid Builder (`docs/pc-builder.md`). Standalone code mods like Item Fever and Mario Kart Wii Deluxe follow the same model via `ModGames` (`android/app/src/main/kotlin/com/driftdroid/android/ModGames.kt`).

### 2.4 Existing patch and hook mechanisms a future layer could build on

| Mechanism | Location | What it provides | Limit for Gecko codes |
|---|---|---|---|
| `RecompMod::RegisterMemoryInitializer` / `RunMemoryInitializers` | `runtime/include/recomp_mod_loader.h`, `runtime/src/recomp_mod_loader.cpp`, called from `runtime/src/hle/os/os_init.cpp` | One-shot native callback during `StaticR.rel` prolog (`0x8055531C`), before `func_8055531C`. | Runs once at boot; no per-frame tick and no per-code toggle UI. |
| `RecompMod::RegisterPostRelInitializer` / `RunPostRelInitializers` | Same as above | One-shot native callback right after `func_8055531C`. | Same boot-time-only limit. |
| `PPC_NATIVE_OVERRIDE` / `REGISTER_NATIVE_FUNCTION` | `runtime/src/abi_bridge.cpp` (used across `runtime/src/hle/` and `runtime/src/dynamic_aspect.cpp`) | Replaces a translated guest function at a specific guest PC with native C++ (higher dispatch priority). | Static/compile-time registration only; requires knowing the exact guest function boundary. |
| `runtime_patched_instructions` + `RecompMod::RegisterRuntimePatchedInstruction` | `translator/src/Translator.Core/Lifting/PpcLifter.RuntimePatched.cs`, `runtime/src/recomp_mod_loader.cpp` | Lifts declared guest instruction addresses so they re-read their word from guest RAM at runtime. | Build-time declared only; accepts only 3 shapes: `addi`/`li` immediate edits, `bl`↔`nop` switches, and in-place `rlwinm`→`li rA, 0`. |
| `Memory::Read*/Write*` & `Memory::TryRead32` | `runtime/src/memory.cpp` | Safe checked guest-memory access with endian swapping. | Writes to executable ranges abort via `HandleExecutableWrite`. |
| `VIWaitForRetrace_HLE_801b99ec` / `AdvanceRetrace` | `runtime/src/hle/vi.cpp` | Natural per-frame boundary on the VI retrace path (runs pre/post retrace guest callbacks via `InvokeIndirectCpu`). | Not currently exposed as a generic hook registry for user data patches. |
| `OfflineGameMode()` | `runtime/src/hle/audio/sound_core.cpp` | Reads `*(0x809BD728) + 0xB70 <= 5` (Grand Prix, VS, Time Trial, Battle, Mission, Ghost Race) to distinguish offline race modes. | Anonymous-namespace helper local to `sound_core.cpp`; not shared, and does not cover online login/menu states by itself. |

---

## 3. Gecko Code Types Feasibility Table

In standard WiiRd/Gecko codetype numbering, adding `0x10` to the leading byte uses the pointer address (`po`) instead of the base address (`ba`) (e.g., `04`→`14`, `20`→`30`, `C2`→`D2`, `C6`→`D6`), and adding `0x01` adds `0x01000000` to the offset.

Feasibility below assumes **no PowerPC interpreter/JIT is added to the runtime**.

| Code type | Standard meaning | Feasibility in static recomp | Technical notes |
|---|---|---|---|
| `00` / `01` | 8-bit RAM write & fill (`ba` + offset, repeat count + 1) | **Feasible** (data addresses only) | Direct translation to `Memory::Write8` loop. Fails/aborts on executable ranges (`.text`) unless handled as a build-time overlay or `runtime_patched_instructions` case. |
| `02` / `03` | 16-bit RAM write & fill | **Feasible** (data addresses only) | Same as `00`/`01` with `Memory::Write16`. |
| `04` / `05` | 32-bit RAM write | **Feasible** (data addresses only) | Simplest case (`Memory::Write32`). Works for static data/heap globals only; writing PPC instructions to code addresses does **not** alter compiled ARM64 code and triggers the executable-write guard. |
| `06` / `07` | String / byte-array patch write | **Feasible** (data addresses only) | Maps to bounded byte writes into data memory. Must be rejected if the target range overlaps any registered executable range. |
| `08` / `09` | Serial write (address increment + value increment loop) | **Feasible** (data addresses only) | Translates cleanly to a bounded native loop calling `Memory::Write8/16/32`. Needs loop-count sanity checks to avoid out-of-bounds writes. |
| `20`–`2F` | 32-bit / 16-bit conditionals (`==`, `!=`, `>`, `<`, masked 16-bit comparisons; `30`–`3F` for `po`) | **Feasible** (with data-address targets) | Straightforward `if` guards using `Memory::Read32` / `Memory::Read16` with mask/comparison semantics. Exact signed vs. unsigned comparison nuances and `endif` nesting rules need verification against the reference WiiRd specification before writing a translator. |
| `40`–`4F` (incl. `4A`/`4B`) | Base address (`ba`) and pointer address (`po`) load/set/store ops (including Gecko register forms) | **Hard** (partially feasible) | Simple pointer dereferencing (`po = *(uint32_t*)(...)`) can translate to safe `Memory::TryRead32` chains. Null/wild-pointer safety, aliasing with `gr0`–`grF`, and exact sub-op encodings (e.g., `4A`/`4B` addressing modes and `gr` variants) need verification against the canonical Gecko codetype spec and WiiRd handler source. |
| `60`–`66` | Repeat / counter / execute-next control flow | **Hard** | Needs a small stateful VM/interpreter frame for counters and nested blocks if supported generically; simpler to reject or unroll at build time. Exact sub-op behavior needs verification. |
| `80`–`86`, `A0`–`A8` | Gecko register (`gr0`–`grF`) arithmetic/memory ops and conditionals | **Hard** | Feasible only if a minimal translated state struct holds `gr0`–`grF` and evaluates ops at the hook tick. |
| `C0` | Execute standalone PowerPC ASM every code-handler tick | **Infeasible** without guest instruction execution | Contains raw PowerPC machine code. Would require either a runtime PPC interpreter/JIT (explicitly absent) or an offline build-time PPC→C++ lifting pipeline (major complexity and security/maintenance burden). |
| `C1` | Non-standard / reserved in standard WiiRd spec | **Needs verification** | Not part of the standard primary WiiRd codetype table. Any code pack using `C1` should be inspected individually before deciding feasibility. |
| `C2` / `C3` | Insert PowerPC ASM at target instruction address (hook cave + branch back) | **Infeasible** at runtime; **Hard** at build time | Raw PPC payload + instruction patching. The existing translator (`OverlayFunctionBuilder.cs`, `KamekPatchPlanner.cs`) proves that *known, curated* PPC hooks can be compiled ahead of time (as Retro Rewind's `Code.pul` is), but arbitrary user-supplied `C2` codes would require full per-code retranslation and recompilation. |
| `C6` / `C7` | Create branch instruction at target address | **Infeasible** at runtime; **Hard** at build time | Rewrites executable control flow. Same constraint as `C2`: ignored/aborted at runtime; would require build-time overlay compilation. |
| `D2` / `D3` | Insert PowerPC ASM relative to `po` (`C2` counterpart using `po`) | **Infeasible** at runtime (even harder than `C2`) | Combines raw PPC payload execution with a dynamic runtime pointer `po`. Cannot even be statically anchored at build time unless `po` is proven constant. |
| `E0` / `E2` / `F0` | Terminator (`E0`), end-if (`E2`), end-of-codes (`F0`) | **Feasible** | Structural parser directives for conditional scoping and list termination. |
| `F2` / `F3`, `F6` / `F7` | Checksum-guarded patch (`F2`/`F4` XOR) / byte-pattern search (`F6` sets `po` to match) | **Hard** (partially feasible) | Pattern scanning across guest RAM is doable at runtime (expensive on large ranges) or build time, though codes using `F6` frequently pair it with `C2`/`D2` ASM writes—which remain infeasible. Exact `F2`/`F3` variant behavior needs verification against the Gecko OS codetype specification. |

---

## 4. Possible Future Partial-Support Path

If a maintainer later decides to support a curated subset of **data-only** Gecko codes (offline only), the most realistic architecture is **build-time translation** (or strict parse-time validation) into native C++ hooks—never a runtime PowerPC interpreter.

### 4.1 What infrastructure is missing today

1. **Shared guest memory / validation layer for user data patches:** There is no API that validates a patch target against registered executable ranges *before* writing (today `HandleExecutableWrite` aborts the process on violation) or bounds-checks dynamic pointer chains against valid MEM1/MEM2 regions (`GuestFlat`, `runtime/include/guest_flat_memory.h`).
2. **Per-frame native hook registry:** Only one-shot boot initializers exist (`RunMemoryInitializers` / `RunPostRelInitializers` in `runtime/src/hle/os/os_init.cpp`). Continuous codes (like button-activated modifiers or RAM freezes) need a deterministic per-frame tick—for example inside the VI retrace path (`runtime/src/hle/vi.cpp`) or a dedicated post-input hook—without interfering with fiber scheduling or frame pacing.
3. **Robust offline/online gating:** `OfflineGameMode()` in `runtime/src/hle/audio/sound_core.cpp` is local to that file and only checks `*(0x809BD728) + 0xB70 <= 5`. A shared runtime gate must also fail closed whenever Retro WFC / DWC networking is active (e.g., login, friend rooms, matchmaking, online races) and never allow writes to `0x80001920` (the WFC codehandler probe word).
4. **Canonical PAL `RMCP01` address-mapping & compatibility metadata:** DriftDroid supports only clean PAL `RMCP01`, and Retro Rewind / mod games relocate code and alter memory usage (`kModuleGuestBase`, `kModuleReservedEnd` in `ModDataPatchWriter.cs`). Any code list must be explicitly keyed to a game profile (`base`, `retro_rewind` + `Code.pul` SHA-256, or `mod:<id>`) because a code written for vanilla PAL or another region (e.g. `RMCE01` / `RMCJ01`) will silently corrupt unrelated memory.
5. **Per-frame vs. one-shot semantics:** Boot-time `04`/`06` writes into data initialized later by `StaticR.rel` or dynamic heaps can be overwritten or land in uninitialized space. A spec must distinguish one-shot boot writes, one-shot post-REL writes, and per-frame continuous writes.
6. **Launcher UI & configuration format:** Neither the Android launcher (`android/app/src/main/kotlin/com/driftdroid/android/`) nor the Switch launcher (`runtime/src/switch_launcher.cpp`) has a code editor, `.gct`/`.txt` parser, per-code toggle list, or online-disabled warning banner.

### 4.2 Phased proposal and risks

- **Phase 0 — Curated native equivalents (current approach):** Keep porting high-value, universally wanted enhancements directly as native runtime features (like `MkwDynamicAspect`) or Android settings (like 30 FPS races). Zero untrusted code surface; safest for online parity.
- **Phase 1 — Build-time offline data-patch compiler (prototype):** Add a strict parser/validator (likely in `translator/`) accepting only `00`–`09`, `20`–`3F`, `E0`/`E2`/`F0`, and optionally restricted `4A`/`4B` pointer chains. Reject all `C0`/`C2`/`C6`/`D2` payloads and any address overlapping executable sections or `0x80001920`. Emit profile-scoped C++ hooks registered via a new per-frame offline-only hook in `RecompMod`.
  - *Risk:* Still requires DriftDroid Builder / a source rebuild per code set, limiting accessibility for phone-only users.
- **Phase 2 — Runtime data-only `.gct`/`.txt` loader (offline only):** Only if Phase 1 proves demand, interpret the exact same safe subset (`00`–`09`, `20`–`3F`, safe pointer ops) from a parsed IR at runtime during a per-frame hook, hard-gated behind an offline check and explicit user opt-in.
  - *Risk:* Any bug in online-state detection risks desyncs or bans on Retro WFC. Wrong-region codes or stale heap pointers can still crash or corrupt `rksys.dat` saves.
- **Phase 3 (not recommended) — Automated build-time `C2` lifting:** Extending `OverlayFunctionBuilder` / `PpcLifter` to compile user-supplied `C2` codes via DriftDroid Builder.
  - *Risk:* High maintenance cost, fragile interaction with Retro Rewind `Code.pul` and leaf-inlining/residency invariants (`translator/src/Translator.Cli/Program.cs`), and large per-code compile times (~30 min–2 hr full builder runs per `README.md`).

---

## 5. Guidance for Users Today

If you want gameplay tweaks or mods that are commonly distributed as Gecko codes on Wii/Dolphin:

1. **Check built-in DriftDroid settings first.** Features such as dynamic aspect ratio / widescreen, 30 FPS races, simpler computer karts, touch/motion steering, and frame interpolation are implemented natively in the app without codes (`README.md`).
2. **Check Retro Rewind built-ins.** Many popular Mario Kart Wii quality-of-life Gecko codes are already built into Retro Rewind's compiled `Code.pul`.
3. **Look for file-overlay or Retro Rewind `Patches` versions.** Models, textures, UI changes, music, and custom tracks work today via the launcher's **Mods** page (`ModManager`), both as Riivolution packs and loose `.zip`/`.7z`/`.rar` files (including `Name.race.szs` archive overrides for Retro Rewind).
4. **Remember the PAL `RMCP01` requirement.** Only clean PAL `RMCP01` discs are supported. Note that DriftDroid automatically creates `_E.szs` twins for `_U.szs` UI archives (`RetroRewindPatches.addRegionTwins`), so many UI mods still work, but memory-address codes from NTSC-U/J (`RMCE01`/`RMCJ01`) do not match PAL addresses.
5. **Never use cheats or gameplay-altering codes online.** Gecko codes must **never** apply during online Retro WFC play. DriftDroid intentionally keeps the WFC codehandler probe word (`0x80001920`) untouched, and running modified gameplay state online causes desyncs, unfair races, and risks server bans.

---

## 6. Open Questions for the Maintainer

Before accepting any PR or starting implementation on a partial-support path:

1. **Scope:** Is "documented decision + native ports of select QoL tweaks" sufficient to close `#3`, or is there concrete user demand for a data-only Gecko loader?
2. **Delivery model:** Should any future data-only support be **build-time only** (via DriftDroid Builder / `translator/`) or **runtime-interpreted** (usable on Android without a PC)?
3. **Save corruption policy:** Should codes be forced off by default with a save backup (or separate save redirect, similar to `ModGames` / `RuntimeRiivolution::SaveRedirect`) when active?
4. **Online gating contract:** What is the authoritative signal for "offline only" across both Original MKW and Retro Rewind (e.g., combining `OfflineGameMode()` with network/socket state from `runtime/src/hle/net/`)? Should enabling any code block Retro WFC login outright for the entire session until restart?
5. **Upstream alignment:** Since core recompiler and `RecompMod` behavior originates upstream in WiiCompiled (`CONTRIBUTING.md`), should any `RecompMod` per-frame hook or Gecko-IR work be proposed upstream first rather than carried as a fork-only change?
6. **Code type verification:** If a data-only parser is ever specced, which exact WiiRd/Gecko handler extensions (e.g., `4A`/`4B` sub-modes, `F2`/`F3` variants, `gr0`–`grF` semantics) must be supported versus rejected?
