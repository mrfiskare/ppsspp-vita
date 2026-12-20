# ppsspp-vita: initial one-shot implementation prompt

> Give this entire file to a capable coding agent started at the root of a checkout of `ppsspp-vita`.
> Deliver a working v1, tests and reproducible instructions in one session. Verify upstream facts against
> the checkouts you actually use. Do not stop at a plan or count a mock as a working Vita backend.

**Position:** phase 3 and 6 of the development order: vita-jit-mem → vita-platform → ppsspp-vita initial boot → me-audiodec → me-videodec → ppsspp-vita final integration.

## Context

Phase 3 boots a small PSP homebrew program with input, sound and a visible frame. Phase 6 integrates
the measured hardware paths and compares each one against the same software workload.

- **In scope:** VitaSDK builds, VPK packaging, platform adapters, backend selection and regression tests.
- **Non-goals:** replacing portable HLE or requiring the NativeRes dual-rendering pipeline.

## Architecture

### Custom hardware-mapped projects (5)

| Project | Boundary in the port |
|---|---|
| ge-gxm | Direct `GPU_GXM` backend for the tile-based SGX543MP4+. Bypass Thin3D on the GE draw path; retain PPSSPP's GE scheduling, interrupts and readback semantics. |
| vita-jit-mem | Executable pages, cache publication and guest mappings for the existing ARMv7 + NEON JIT. |
| vita-platform | Host input, sound output, vblank, clocks, power and thread placement. |
| me-audiodec | Compressed packets to PCM through `sceAudiodec` for supported streams. |
| me-videodec | AVC access units to GXM-visible YUV via `sceVideodec` / `sceAvcdec`. |

### Wrapper-only and reused categories (no standalone project needed)

1. **Audio output and mixing (`sceAudio`, `sceSasCore`).** Keep PPSSPP's ARM NEON-optimized SAS mixer.
   Route mixed PCM to `vita-platform`'s `sceAudioOut` queue.
2. **Input, power and clocks (`sceCtrl`, `scePower`, `sceRtc`, `sceHprm`).** Use thin 1:1 VitaSDK wrappers
   in `vita-platform` where available. Keep guest timing and unavailable accessory behaviour in HLE.
3. **Storage, networking and crypto (`sceIo`, `sceUmd`, `sceNet`, `sceNetAdhoc`, KIRK).** Reuse PPSSPP's
   VFS, AdHoc networking and software KIRK directly. Adapt only host file and socket calls as needed.
4. **Software HLE OS modules (roughly 80+).** Reuse kernel threading, memory partitioning, savedata
   dialogs, font rendering and math/string utilities untouched from PPSSPP.

## Workspace and inputs

Work only in this checkout. Inspect the current diff first. Treat sibling repositories as read-only.
Use the public projects under `https://github.com/mrfiskare/` for the named siblings. Check PPSSPP
interfaces against the fork or `hrydgard/ppsspp`. Use installed VitaSDK headers, stubs and samples to
verify signatures, alignment and resource limits. Record revisions. No later project may gate core tests.

## Your task: ppsspp-vita

Work on `vita-port`. Deliver a bootable phase 3 vertical slice in this session. Connect phase 6 backends
when their real libraries exist. Preserve upstream history, platform defaults and the upstream README.
Keep the following additions local to the Vita build except for narrow guarded integration points.

```text
CMakeLists.txt
Vita/CMakeLists.txt
Vita/main.cpp
Vita/VitaPort.h
Vita/VitaPort.cpp
Vita/Memory.cpp
Vita/Platform.cpp
Vita/Media.cpp
GPU/GXM/GPU_GXM.h
GPU/GXM/GPU_GXM.cpp
Vita/tests/BackendTest.cpp
Vita/tests/homebrew/main.c
Vita/tests/homebrew/Makefile
Vita/tests/check_run.py
```

### Public API and implementation

Expose the following in `Vita/VitaPort.h` under `namespace Vita`. Define `Options` with a guest path,
RAM model and independent JIT, GXM, audio and video switches. `Stats` must show actual selections,
fallback reasons, guest frames, input events, PCM submissions, memory peaks and errors.

```cpp
bool Init(const Options &options);
bool Boot(const char *guestPath);
bool RunFrame(Stats *stats);
void Suspend();
bool Resume();
void Shutdown();
```

1. Check submodules, build upstream tests first and record the baseline. Add `VITA_PORT` default OFF.
   Resolve `VITA_DEPS` relative to the source root, accepting explicit overrides. Check public headers
   and targets before linking. Require the phase 1/2 libraries for the integrated build. Build only
   target-compatible dependencies; avoid SDL, desktop window systems and host libraries on Vita.
2. Follow the existing headless boot loop and `Core/System.h`. Implement required `System_*` hooks,
   writable saves, bundled assets, logging, suspend/resume and orderly exit. Build the original PSP
   test with PSPSDK (`make -C Vita/tests/homebrew`) and package its EBOOT in the VPK. Draw a changing
   colour pattern with a frame counter, invert it on Cross and submit a tone. Provide an automatic exit.
3. Start with interpreter and PPSSPP software GPU plus Vita framebuffer presentation. Connect input,
   mixed audio, clocks and pacing to `vita-platform`. Bind `vita-jit-mem` to `Core/MemMap.cpp`, the ARM
   emitter and code cache. Enable fastmem only for valid aliases. Exercise invalidation, cache clear and
   restart. Keep interpreter fallback if executable allocation or safe mapping fails.
4. Implement `GPU_GXM.h` against the current GPU interface. Reuse PPSSPP list processing and dispatch
   supported GE draws to `ge-gxm`. Verify state changes, texture invalidation, frame completion and
   guest-visible framebuffer reads. Avoid per-draw flushes. Gate partial coverage to verified workloads;
   select software before boot for unsupported workloads, never silently drop commands mid-frame.
5. Phase 6: bind `me-audiodec` below `sceAudiocodec` and `AtracBase`, and `me-videodec` at the media
   engine's AVC boundary. Keep software paths for unsupported profiles and guest readbacks. Preserve
   timestamps, sample counts, audio/video sync and save compatibility. Recreate native resources on load.
   No changes to HLE registration order. Missing libraries must disable only their feature with a reason.

### Unit and integration tests

- Register host policy tests for missing libraries, denied VM, unsupported codecs, partial initialization,
  fallback selection and repeated shutdown. Keep desktop builds green. Test both options-off and enabled.
- Run the VPK for 300 guest frames. `check_run.py` must reject a blank frame, wrong pattern, unchanged
  input state after injection, zero PCM submissions, timeouts and fallback masquerading as acceleration.
  Compare interpreter/software to JIT, then enable one backend per run. Verify three cold boots and resume.
- Run one CPU and one VFPU `pspautotests` binary in both CPU modes against `.expected`. Compare captured
  test frames, decoded PCM and video PTS to software references. Check save/load and a missing fixture.
  Record unsupported GE operations and media profiles. Report phase 3 and phase 6 readiness separately.

## Shared engineering rules

Read AGENTS.md and docs/building.md. Update submodules on every host. Host commands below target Linux;
on Windows use Windows/PPSSPP.sln via MSBuild for UnitTest and PPSSPPHeadless, run UnitTest.exe all
from its output directory and run the same Python suite from the root. Cross-build in a VitaSDK shell.

### Build and package

Make these commands work from the repository root with CMake, a native compiler and a VitaSDK
environment exporting `VITASDK`. Keep native and cross builds separate.

```sh
git submodule update --init --recursive
cmake -S . -B build-host -DUNITTEST=ON -DHEADLESS=ON
cmake --build build-host --parallel
build-host/PPSSPPUnitTest all
python test.py -g --graphics=software
cmake -S . -B build-vita -DCMAKE_BUILD_TYPE=Release -DVITA_PORT=ON -DVITA_DEPS=.. \
  -DCMAKE_TOOLCHAIN_FILE="$VITASDK/share/vita.toolchain.cmake"
cmake --build build-vita --target vpk
```

In the Vita branch include `$ENV{VITASDK}/share/vita.cmake`, link only required SDK stubs and use
`vita_create_self` and `vita_create_vpk`. Provide a `vpk` target producing `build-vita/ppsspp-vita.vpk`.
Choose a unique nine-character test title ID and document it. The VPK must emit a build ID, active
backend, workload, positive work counters and a final PASS/FAIL/SKIP record. Bound all waits and report
the first native error. Release resources in reverse order even after partial initialization.

### Validation and measurement

1. Run all native tests. Add negative cases and fault injection for every acquisition step. Check for
   leaks and out-of-bounds access under sanitizers where available. Never loosen expected results to pass.
2. Use only the official Vita3K pinned by `../ge-gxm/tools/vita3k.py`. Install the VPK and check the
   completion record. A missing service is a named skip, never evidence of hardware support.
3. With an authorized device, follow `../ge-vita-companion/docs/integration.md` on a trusted network.
   Install and launch the same VPK, retrieve the log and match the build ID. Never edit plugin settings.
4. For `ge-bench`, compare cold boot, frame times, memory peaks and audio underruns per backend.
   Follow `../ge-bench/docs/adapters.md` and `docs/schema.md` in that sibling. Emit UTF-8 TSV with
   `ge-bench<TAB>1` header, metadata, duration and counter rows. Validate a sample with its parser.
   Compare three equal runs after warm-up; record sample counts, clocks and instrumentation overhead.
   Only physical measurements support device speed claims.

### Public repository hygiene

Never hardcode personal paths, local IP addresses, usernames, credentials or machine-specific settings.
Use relative paths, generic placeholders and environment variables. Keep logs, builds, private fixtures
and device configuration ignored. No game data or firmware. Credit sources and retain license notices.
Update `README-VITA.md` with actual build, test and integration steps. Review the diff. Do not push.

## Acceptance criteria

- A cold boot reaches a verified guest frame, responds to input, plays PCM and exits cleanly.
- CPU/VFPU results agree with the reference. Each optional backend can be disabled independently.
- Final integration records image, audio and timing comparisons and any unsupported cases.
- The documented build produces the VPK, tests exercise the real public interface and failures are reproducible.
- Mark missing evidence as pending. Do not describe a blocked build or an unrun integration as complete.

## Final report

1. Revisions, toolchain versions, changed files and public contracts.
2. Exact commands, actual counts and pass/fail/not-run status for each check.
3. Host, Vita3K (name the build) and hardware results separately, including measurement conditions.
4. Remaining gaps, blocked checks and exact steps to reproduce them.
