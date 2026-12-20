<p align="center"><img src="docs/assets/vita-banner.svg" alt="ppsspp-vita project banner" width="760"></p>

# ppsspp-vita

A native PS Vita port of PPSSPP using the ARMv7 JIT, GXM and Vita media services.

> ## About this fork
>
> **Status: Fork · Vita port planned.** The `vita-port` branch starts from [hrydgard/ppsspp](https://github.com/hrydgard/ppsspp).
> See the [upstream README](README.md) for existing platforms. There is no Vita build yet.

## Purpose

Phase 3 boots a small PSP homebrew program with input, sound and a visible frame. Phase 6 integrates
the measured hardware paths and compares each one against the same software workload.

## Scope and non-goals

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

## Ecosystem position

The native port runs PPSSPP on Vita. The separate NativeRes fork draws alongside Sony's PSP emulator.
Both projects use the same GE translation and measurement tools.

| Repository | Role | Status |
|---|---|---|
| [ge-gxm](https://github.com/mrfiskare/ge-gxm) | PSP GE → Vita GXM translation core | In development · partial implementation |
| [ge-bench](https://github.com/mrfiskare/ge-bench) | Baselines, profiling and regression measurements | Working; generated scenes only |
| [adrenaline-native-res](https://github.com/mrfiskare/adrenaline-native-res) | NativeRes dual-rendering integration fork | Fork · integration planned |
| [ge-capture](https://github.com/mrfiskare/ge-capture) | Low-overhead, faithful live GE capture and transport | Planned · scaffold only |
| [ge-cache](https://github.com/mrfiskare/ge-cache) | Graphics resource reuse and invalidation | Planned · scaffold only |
| [ge-fast](https://github.com/mrfiskare/ge-fast) | Measured performance patches for ge-gxm | Planned · scaffold only |
| [ge-present](https://github.com/mrfiskare/ge-present) | Nonblocking frame delivery and pacing | Planned · scaffold only |
| [ge-vita-companion](https://github.com/mrfiskare/ge-vita-companion) | Optional access to a physical Vita for hardware checks | In development |
| [vita-jit-mem](https://github.com/mrfiskare/vita-jit-mem) | JIT memory and PSP address space | Planned · scaffold only |
| [vita-platform](https://github.com/mrfiskare/vita-platform) | VitaSDK services and threading | Planned · scaffold only |
| **[ppsspp-vita](https://github.com/mrfiskare/ppsspp-vita)** (this repository) | Native PPSSPP integration fork | Fork · Vita port planned |
| [me-audiodec](https://github.com/mrfiskare/me-audiodec) | Media Engine audio decoding | Planned · scaffold only |
| [me-videodec](https://github.com/mrfiskare/me-videodec) | Media Engine AVC playback | Planned · scaffold only |

### Development order

**Phase 3 and 6.** vita-jit-mem → vita-platform → ppsspp-vita initial boot → me-audiodec → me-videodec → ppsspp-vita final integration.

## Build and test

The planned VitaSDK target packages PPSSPP and a redistributable homebrew test as a VPK.

1. Run the host checks, then install the VPK in the official Vita3K build pinned by `ge-gxm/tools/vita3k.py`.
2. Repeat the same workload on a physical Vita with `ge-vita-companion`. Follow its
   [integration guide](https://github.com/mrfiskare/ge-vita-companion/blob/HEAD/docs/integration.md)
   to install, launch and retrieve logs on a trusted network.
3. For comparison with `ge-bench`, compare cold boot, frame times, memory peaks and audio underruns per backend.
   Keep host, Vita3K and device results separate. Emulator timing cannot establish a hardware gain.

## Acceptance criteria

- A cold boot reaches a verified guest frame, responds to input, plays PCM and exits cleanly.
- CPU/VFPU results agree with the reference. Each optional backend can be disabled independently.
- Final integration records image, audio and timing comparisons and any unsupported cases.

The full implementation brief, including the shared engineering rules, is in
[initial-one-shot.md](initial-one-shot.md).

## License and attribution

PPSSPP remains under its [upstream terms](LICENSE.TXT). Retain all third-party notices.
Record source revisions and preserve notices. This independent community project is unaffiliated with Sony.

## Contributing

Issues and pull requests are welcome. Include reproduction steps and measured results. Keep game data,
firmware, private dumps and device settings out of commits.

## AI disclosure

AI assistance is used for project planning, documentation and development. AI-generated changes are subject to testing and review; no claim of hardware validation is made without measured evidence.
