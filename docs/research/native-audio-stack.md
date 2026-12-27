# Native audio/DSP implementation stack and architecture

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.
>
> **Superseded recommendation (2026-12-27):** This file assumes a free choice of implementation language and recommends Rust. The implementation runtime is fixed to Blood (native, MIT-licensed, existing `pkg/audio`/`pkg/mcp` in the Blood checkout). Read only the vendor-neutral DSP/runtime constraints here; see `blood-runtime-capabilities.md` and `blood-audio-output-options.md` for the Blood-native stack.

Date: 2026-12-27

Scope: native, cross-platform, agent-first, sample-free music application; real-time playback + offline render; CLI/daemon/GUI. Research only — no implementation. All upstream versions were queried on 2026-12-27 unless stated otherwise; license strings come from crates.io API metadata (`/api/v1/crates/<name>`) unless a license file is cited.

## Answer

**Primary shortlist: Rust + `cpal` + a custom audio graph + `serde`, with a deliberately small real-time core.**

- **Language/runtime:** Rust (1.101.0, released 2026-12-22) is the best fit across real-time safety, offline determinism, performance, cross-platform packaging, GUI options, and agent familiarity. It does not make real-time safety automatic: allocations, locks, I/O, panics, and unbounded work must be excluded by construction and checked in debug/test builds.
- **Audio I/O:** `cpal` 0.18.2 (Apache-2.0, 2026-08-16) covers Linux (ALSA default; optional JACK/PipeWire/PulseAudio), macOS/iOS (CoreAudio), Windows (WASAPI; optional ASIO/JACK), Android (AAudio), and WASM. Its own docs say the callback "is real-time code. You must not allocate, lock, block, or do I/O in it." Caveat: its CoreAudio backend lists macOS 14.2 as the minimum.
- **Concurrency/RT plumbing:** `rtrb` 0.4.1 (wait-free SPSC, MIT/Apache) for audio-thread command/event ingress and sample egress; `triple_buffer` 9.0.1 (bounded wait-free latest-value, MPL-2.0) for meters/scope/parameter snapshots; `basedrop` 0.1.3 (MIT/Apache) for deferred deallocation; `audio_thread_priority` 0.38.0 (MPL-2.0) or cpal's `realtime`/`realtime-dbus` features for RT scheduling. `crossbeam` is not audio-RT-targeted; keep it off the audio thread.
- **DSP building blocks:** build our own graph/scheduler/voice/event model. Use `fundsp` 0.23.0 (MIT/Apache) selectively for primitives/filters/SIMD block buffers only if its 64-frame block model and type-level graph fit; do not mistake it for a DAW graph/scheduler. Skip `dasp` 0.11.0 (no release since 2020-05-29).
- **Files/resampling:** `hound` 3.5.1 (Apache-2.0, WAV) or `symphonia` 0.6.1 (MPL-2.0, decode/demux only) and `rubato` 5.1.1 (MIT/Apache, `process_into_buffer()` documented allocation-free). `flacenc` 0.5.1 (Apache-2.0) covers FLAC encoding; lossy encoders need `opus` + libopus (BSD-3) or an external encoder. There is no single Rust crate covering all lossy encode formats.
- **App shell:** headless engine crate + CLI (`clap` 4.6.10) + optional daemon (`tokio` 1.55.0) + GUI. `egui`/`eframe` 0.38.1 (MIT/Apache, pure Rust) is the lowest-friction native GUI; `tauri` 2.13.1 (Apache-2.0 OR MIT; 3.0 is still alpha at 3.0.0-alpha.7) if a web UI is required. Tauri uses system webviews (WKWebView, WebView2, WebKitGTK).
- **Avoid for a proprietary/permissive product:** JUCE 9.0.7 (AGPLv3 or paid tiers starting above USD 20k revenue), Tracktion Engine (GPL-3.0-or-later/commercial), and GPL synth codebases (Surge XT, Vital, LMMS, Ardour, VCV Rack/Cardinal, Bespoke, ZynAddSubFX, Helio). `nih-plug` is explicitly in maintenance mode (last commit 2026-09-03, not published on crates.io); its ISC-licensed community fork `nice-plug` 0.4.2 exists, but plugin formats are optional for v1.
- **Viable alternatives:** C++ with `miniaudio` 0.11.26 (public domain/MIT-0) or `RtAudio` 6.0.1 (MIT-style) plus a custom graph if the team is C++-native; or a TypeScript control plane over a Rust DSP core using `web-audio-api` 1.8.0 / `node-web-audio-api` 2.3.0 (BSD-3-Clause) or napi-rs. Go, C#, pure Python, and Zig are weaker choices for the real-time core (GC pauses or missing ecosystem; see Evidence).

## Evidence (with versions)

### 1. Local environment probe (2026-12-27)

- OS: NixOS 26.11 (Linux 7.4.0 x86_64, `PREEMPT_DYNAMIC`).
- Present: `python3` 3.14.10, `git` 2.56.1, `nix` 2.35.6, `bun` 1.5.0, `pw-cli` (PipeWire CLI).
- **Not present:** `rustc`, `cargo`, `rustup`, `cmake`, `gcc`, `g++`, `clang`, `zig`, `go`, `dotnet`, `node`, `npm`, `ffmpeg`, `make`, `ninja`, `pkg-config`, `jack`, `sox`, `pip3`, `uv`, `numpy`.
- Consequence: no local builds, tests, latency measurements, or license scans were possible. All version claims below come from upstream metadata fetched during this research.

### 2. Language/runtime candidates

| Candidate | Current version evidence | Real-time / offline fit | GUI / packaging fit | Assessment |
| --- | --- | --- | --- | --- |
| **Rust** | 1.101.0 (2026-12-22 per `static.rust-lang.org/dist/channel-rust-stable.toml`, channel date 2026-12-24) | No GC; ownership + `Send`/`Sync`; RT rules still convention-enforced; `std::simd` still nightly (`portable_simd` #86656 in 1.101.0); `wide` 1.8.0 for stable SIMD | `egui`/`eframe` 0.38.1, `wgpu` 31.0.1, Tauri 2.13.1; cargo cross-compilation; native binaries | **Best overall fit**; main cost is writing graph/scheduler ourselves and avoiding hidden allocations/panics on audio thread |
| **C++** | JUCE 9.0.7, miniaudio 0.11.26 (2026-10-31), RtAudio 6.0.1, libsndfile 1.2.2, CLAP 1.2.11 | Mature real-time libraries; manual lifetime/thread discipline; SIMD via compilers/SIMDe; deterministic offline render straightforward | JUCE (AGPLv3/commercial) or miniaudio/RtAudio + custom GUI; broad OS/toolchain support | Viable; permissive stack is lower-level than Rust's; agents produce riskier manual memory/concurrency code (assessment) |
| **Zig** | 0.17.1 (2026-11-02; 0.18.0-dev.2031 on 2026-12-26) | "No hidden control flow. No hidden memory allocations." C interop and cross-compilation out of the box; audio I/O would bind C libs (miniaudio/RtAudio) | Zig build + "zero-dependency, drop-in C/C++ compiler"; GUI would use C libs or webview | Technically interesting; audio/DSP ecosystem and GUI story unproven for this app (no first-party audio stack found) |
| **Go** | go1.27.5 (2026-12-04) | GC is "not fully stop-the-world" but still incurs CPU/pause overhead; audio callbacks would need to avoid allocation and ideally run in a non-Go or carefully isolated path; `oto` v3 is pure Go on Windows/macOS/Linux/BSD/WASM (PulseAudio on Linux) | Single binaries; GUI via third-party bindings (not researched) | Not recommended for the audio callback/DSP hot path |
| **C# / .NET** | .NET 11.0.1 (2026-12-08, STS); .NET 10.0.16 LTS (same date) | GC latency docs: "the garbage collector (GC) must stop all the executing threads"; low-latency modes only for short periods; managed audio thread remains GC-exposed | Strong cross-platform runtime; NAudio feature list is Windows APIs (WASAPI, ASIO, DirectSound, WaveOut, Media Foundation); Avalonia/etc. not researched | Not recommended for the RT core; possible for GUI/control plane |
| **Python + compiled kernels** | Latest 3.15.3 (2026-12-08); 3.14 line 3.14.11; local 3.14.10 | Default build has GIL; 3.14 free-threaded mode still has ~5–10% single-thread penalty per What's New; `sounddevice` callback runs in PortAudio's high/real-time-priority thread and docs prohibit allocation, filesystem/blocking calls; DSP must live in compiled extensions | Packaging heavy (Python runtime + native libs); Qt webview/etc. not researched | Useful for orchestration/tests/agent tooling around a compiled core; not suitable as the engine runtime |
| **Native Node/WebAudio hybrid** | Node 26.15.1 LTS "Lithium" (2026-12-17); Electron 45.8.2; `node-web-audio-api` 2.3.0 (BSD-3-Clause, Node >=22); `web-audio-api` 1.8.0 (MIT, 2026-11-12) | `web-audio-api-rs`: pure Rust Web Audio API, cpal backends, 128-frame render quantum (`RENDER_QUANTUM_SIZE = 128` in `src/lib.rs`), `OfflineAudioContext` exists; Node bindings via napi-rs | Node native addon or Electron; Electron adds Chromium footprint; Node SEA/packaging not verified | Credible hybrid (TS control plane + Rust engine + Web Audio graph semantics), but heavier and adds a second API/runtime layer |

Additional findings:

- **Tauri 2.13.1** (2026-12-12, Apache-2.0 OR MIT) is stable; **3.0.0-alpha.7** (2026-12-13) is pre-release. Tauri README: uses `tao` 0.38.0 and `wry` 0.58.2, rendering with WKWebView on macOS/iOS, WebView2 on Windows, WebKitGTK on Linux, Android System WebView. That means OS webview variance and a Linux WebKitGTK runtime dependency.
- **egui/eframe 0.38.1** (2026-12-15, MIT/Apache-2.0): immediate-mode GUI, "runs on the web, natively, and in your favorite game engine" (README). **wgpu 31.0.1** (2026-12-05, MIT/Apache-2.0) is the GPU backend option.
- **Rust portable SIMD:** `https://doc.rust-lang.org/std/simd/index.html` on Rust 1.101.0 carries "🔬 This is a nightly-only experimental API. (portable_simd #86656)". `nih-plug` also gates its `simd` feature as "Requires a nightly compiler". Stable alternative: `wide` 1.8.0 (Zlib OR Apache-2.0 OR MIT, 2026-12-13), used by `fundsp`.
- **Electron 45.8.2** (MIT) is the browser-engine route if Chromium's Web Audio implementation is desired; not evaluated for offline determinism or binary size.

### 3. Rust ecosystem (crates.io/docs.rs/GitHub, queried 2026-12-27)

#### 3.1 I/O and platform bindings

| Crate | Version (date) | License | Covers | Real-time / maintenance notes |
| --- | --- | --- | --- | --- |
| `cpal` | 0.18.2 (2026-08-16) | Apache-2.0 | Cross-platform audio I/O, device enumeration, input/output/duplex/loopback | Callback "is real-time code. You must not allocate, lock, block, or do I/O in it"; callback size "may vary between calls"; supports input/output formats and compile-time/runtime sample formats; optional features `jack`, `pipewire`, `pulseaudio`, `asio`, `asio-new` (experimental), `realtime`, `realtime-dbus`, `custom`, `wasapi-winrt`, `audioworklet`. Linux build always needs ALSA dev files. |
| `alsa` | 0.12.2 (2026-12-09) | Apache-2.0/MIT | Thin safe ALSA wrappers | Escape hatch for Linux-only features; active. |
| `coreaudio-rs` | 0.14.2 (2026-04-29) | MIT/Apache-2.0 | Apple CoreAudio bindings | Escape hatch for macOS-only features; active. |
| `cubeb` (Rust bindings) | 0.39.0 (2026-12-08) | ISC | Mozilla cubeb bindings | Alternative backend; README of `web-audio-api-rs` calls it "experimental support" and requires cmake. |
| `midir` | 0.11.2 (2026-11-25) | MIT | Cross-platform MIDI I/O (ALSA, WinMM, CoreMIDI, WinRT, Windows MIDI Services `winmidi2`, JACK, Web MIDI, Android) | Callbacks must be queued to the audio thread; active. |
| `wmidi` | 4.0.11 (2026-04-19) | MIT | MIDI message parsing | Low-level helper. |

`cpal` 0.18.2 platform/feature evidence (README):

- Default backends: Android AAudio; FreeBSD OSS; BSD/Linux ALSA; iOS/tvOS/visionOS/macOS CoreAudio; WASM Web Audio API; Windows WASAPI.
- Optional: JACK (Linux, BSD, macOS, Windows), PipeWire (Linux, BSD; requires PipeWire >= 0.3.53), PulseAudio (Linux, BSD), ASIO (Windows), `asio-new` (experimental pure-Rust ASIO, MSRV 1.100), Audio Worklet (WASM, nightly).
- Minimum supported OS: **macOS 14.2** for CoreAudio (loopback recording 14.6+), Windows 10, Android 8.0 (API 26), FreeBSD 8.0.
- MSRV varies by backend: 1.85 generally, 1.88 for JACK/PulseAudio, 1.95 for `wasapi-winrt`, 1.100 for `asio-new`.
- RT scheduling: feature `realtime` raises callback priority (Linux needs `CAP_SYS_NICE`, root, or `rtprio` limit); `realtime-dbus` uses rtkit over D-Bus and implies `realtime`; `RealtimeDenied` surfaces on the error callback if promotion fails.

#### 3.2 DSP, graph, resampling, file I/O

| Crate | Version (date) | License | Covers | Real-time / maintenance notes |
| --- | --- | --- | --- | --- |
| `fundsp` | 0.23.0 (2026-01-07) | MIT OR Apache-2.0 | Audio DSP/synthesis; graph notation; block processing; filters/oscillators/effects/analysis | README: `allocate` preallocates all needed memory "It should be called last before sending something into a real-time context"; `Net` splits frontend from "real-time safe backend"; 64-sample fixed buffers (`MAX_BUFFER_SIZE`) with `wide::f32x8`; `no_std` with `alloc`; default features `std`, `files` (uses Symphonia 0.5.5), `fft` (`fft_convolver`). Last release Jan 2026. |
| `dasp` (and `dasp_sample`, `dasp_signal`, etc.) | 0.11.0 (2020-05-29) | MIT OR Apache-2.0 | PCM sample conversion, signals, interpolation, envelopes, peak/RMS | **No release since May 2020**; treat as stale/unmaintained. |
| `rubato` | 5.1.1 (2026-12-10) | MIT OR Apache-2.0 | Sample-rate conversion (`Fft`, `Async`, `Slip`) | README "Real-time considerations": use `Resampler::process_into_buffer()` with pre-allocated buffers and no allocations/blocking; `process_all()` allocates and is for clips; disable `log` feature in RT; uses `audioadapter` 5.0.0 (MIT OR Apache-2.0, 2026-07-31). Release cadence fast (5.0.0 Aug, 5.1.1 Dec 2026). |
| `hound` | 3.5.1 (2023-09-25) | Apache-2.0 | WAV reading/writing | File I/O only; use off audio thread. Stable but no recent release. |
| `symphonia` | 0.6.1 (2026-08-13) | MPL-2.0 | Pure-Rust demuxing + decoding: AAC, ADPCM, AIFF, ALAC, CAF, FLAC, MKV, MP1/MP2/MP3, MP4, OGG, Vorbis, WAV, WebM | README says "100% safe Rust"; **decoding/demuxing only**; encoding not listed. 0.5 → 0.6 major jump May 2026. |
| `flacenc` | 0.5.1 (2025-12-18) | Apache-2.0 | Pure-Rust FLAC encoder | Candidate for FLAC export. |
| `opus` | 0.4.0 (2026-08-23) | MIT/Apache-2.0 | Safe Rust bindings to libopus | libopus itself is BSD-3-Clause (COPYING fetched). Native dependency. |
| `rustfft` | 6.4.1 (2025-09-18) | MIT OR Apache-2.0 | FFT | Pure Rust; used for spectral/convolution DSP. |
| `realfft` | 3.5.1 (2026-10-26) | MIT | Real-to-complex FFT wrapper | By `rubato` author. |
| `web-audio-api` | 1.8.0 (2026-11-12) | MIT | Pure-Rust Web Audio API implementation for non-browser contexts; cpal backend; `OfflineAudioContext`; 128-frame render quantum | Also has Node bindings (`node-web-audio-api` 2.3.0). Deviates from W3C naming (snake_case). |

Note: `fundsp` 0.23.0 pins `symphonia` 0.5.5 in its `Cargo.toml`, while latest `symphonia` is 0.6.1; using both directly may compile two versions. `mp3`/AAC/Vorbis encode is not covered by the crates above; external encoder or additional crates needed (not surveyed).

#### 3.3 Real-time concurrency, memory, scheduling

| Crate | Version (date) | License | Covers | Real-time / maintenance notes |
| --- | --- | --- | --- | --- |
| `rtrb` | 0.4.1 (2026-10-25; also 0.3.6 on 2026-10-25) | MIT OR Apache-2.0 | Wait-free SPSC ring buffer | Crate docs: fixed capacity allocated at construction; "Reading from and writing into the ring buffer is lock-free and wait-free"; push/pop return errors instead of overwriting; `no_std` with `alloc`. Tests mention Miri/TSan. Good for commands/events and audio block handoff. |
| `ringbuf` | 0.6.1 (2026-12-24; 0.6.0 2026-10-30; 0.5.3 2026-10-08) | MIT OR Apache-2.0 | Lock-free SPSC FIFO; `HeapRb`/`StaticRb`; overwrite insertion; slice ops | README: "Lock-free operations - they succeed or fail immediately without blocking or waiting"; supports static allocation. Recent API churn (0.5 → 0.6 within 2026; docs describe new standalone buffer/endpoint model). |
| `triple_buffer` | 9.0.1 (2026-11-07) | MPL-2.0 | Single-producer/single-consumer latest-value buffer | README: "nonblocking, and more precisely bounded wait-free"; producer moves/updates value, consumer reads latest; in-place API avoids allocation. MSRV 1.86. Good for meters/scope snapshots. |
| `basedrop` | 0.1.3 (2025-10-29) | MIT/Apache-2.0 | Real-time memory management: `Owned`, `Shared` (Box/Arc-like) dropped via deferred queue; `Collector` on non-RT thread; `SharedCell`; `no_std` | Lets audio thread drop/swap heap data without freeing; small 0.1.x version line, last release Oct 2025. |
| `audio_thread_priority` | 0.38.0 (2026-09-17) | MPL-2.0 | Promote thread to RT priority | Docs: macOS Mach time-constraint policy; Windows MMCSS "Pro Audio"; Linux rtkit over D-Bus by default (`dbus` feature), else `pthread_setschedparam`/`SCHED_FIFO`; other platforms "no-op that reports success". cpal 0.18 also has built-in `realtime`/`realtime-dbus`. |
| `crossbeam` | 0.8.5 (2026-09-05) | MIT/Apache-2.0 | General concurrent queues/channels/utilities | Not marketed as audio-RT-safe; allocations/blocking semantics possible. Use off the audio thread. (Assessment; docs.rs pages for individual queues not audited here.) |
| `assert_no_alloc` | 1.1.2 (2021-08-03) | BSD-1-Clause | Debug assertion against allocations | Stale release; `nih-plug` uses a maintained fork via git (`assert_process_allocs`). |
| `atomic_float` | 1.1.0 (2024-08-31) | Apache-2.0 OR MIT OR Unlicense | Atomic f32/f64 | For lock-free meters/flags if latest-value semantics suffice. |
| `wide` | 1.8.0 (2026-12-13) | Zlib OR Apache-2.0 OR MIT | Portable SIMD types (`f32x8` etc.) on stable Rust | Used by `fundsp`; active. |
| `hot-lib-reloader` | 0.8.2 (2025-08-11) | MIT | Hot reload of Rust dylibs | Build-time tooling; ABI/versioning risks; last release Aug 2025. |
| `libloading` | 0.9.1 (2026-11-13) | ISC | Platform dynamic library loading | Building block for hot reload or plugin loading. |

#### 3.4 Serialization, CLI/daemon, GUI, plugin frameworks

| Crate | Version (date) | License | Notes |
| --- | --- | --- | --- |
| `serde` | 1.0.230 (2026-12-08) | MIT OR Apache-2.0 | Project/config/IR serialization; standard. |
| `serde_json` | 1.0.157 (2026-12-07) | MIT OR Apache-2.0 | JSON output/agent-friendly interchange. |
| `clap` | 4.6.10 (2026-11-24) | MIT OR Apache-2.0 | CLI parsing. |
| `tokio` | 1.55.0 (2026-12-20) | MIT | Async daemon/IPC/server if needed; do not put runtime work on audio thread. |
| `egui` / `eframe` | 0.38.1 (2026-12-15) | MIT OR Apache-2.0 | Native immediate-mode GUI; pure Rust; web/native. |
| `wgpu` | 31.0.1 (2026-12-05) | MIT OR Apache-2.0 | GPU rendering backend / visualizers. |
| `tauri` | 2.13.1 (2026-12-12); 3.0.0-alpha.7 (2026-12-13) | Apache-2.0 OR MIT | System-webview desktop shell; 2.x is the stable line. |
| `tao` / `wry` | 0.38.0 (2026-11-24) / 0.58.2 (2026-11-26) | Apache-2.0 / Apache-2.0 OR MIT | Tauri windowing/webview layers. |
| `rodio` | 0.23.0 (2026-10-11) | MIT OR Apache-2.0 | High-level playback on cpal + Symphonia. README warns: "We are currently rewriting Rodio's core audio engine... under documented", examples lag current crates.io release. Not a foundation for a custom engine. |
| `nih-plug` | not on crates.io (404); git repo, last commit 2026-09-03 | ISC | README: "currently in maintenance mode"; points to community fork `nice-plug` (Codeberg, 0.4.2, 2026-09-14, ISC). Cargo features: `standalone` pulls cpal/jack/midir/rtrb; `assert_process_allocs` kills debug builds on processing allocations; `simd` needs nightly. |
| `nice-plug` | 0.4.2 (2026-09-14) | ISC | Maintained community fork of nih-plug, hosted on Codeberg. Not independently audited here. |
| `vst` | 0.4.0 (2023-03-15) | MIT | VST 2.4 bindings; stale. |

### 4. C/C++ alternative ecosystem

| Project/library | Version (evidence) | License | What it covers / notes |
| --- | --- | --- | --- |
| **JUCE** | 9.0.7 (`CMakeLists.txt` on `master`; latest release tag `9.0.7`) | Dual **AGPLv3** or commercial JUCE 9 licence | Full C++ framework: audio devices, formats, plugin hosting/wrapping (VST3/AU/AUv3/AAX/LV2), DSP, GUI, CMake. EULA published 2026-06-17, modified 2026-12-10. Tiers: Starter free (revenue/funding up to USD 20k), Indie USD 40/user/mo or USD 800 perpetual (up to USD 300k), Pro USD 175/user/mo or USD 3,500 perpetual (no limit), Educational free. AGPL means network-use source obligations and full copyleft. |
| **miniaudio** | 0.11.26 (2026-10-31; `miniaudio.h` header) | Public domain or MIT-0 | Single-file C library; low-level device API and high-level engine/node graph; decoders WAV/FLAC/MP3; encode WAV only; effects/resampling/channel mapping; "all major desktop and mobile platforms" per README. No external deps beyond libc. |
| **RtAudio** | 6.0.1 (`RtAudio.h` macros; latest tag `6.0.1`) | MIT-style (permission + notice; request to share modifications is non-binding) | Single-header/source C++ real-time I/O; backends: ALSA, JACK, PulseAudio, PipeWire, OSS (Linux), CoreAudio + JACK (macOS), DirectSound/ASIO/WASAPI (Windows); automatic format/channel conversion; C++20 module via `import rt.audio`. |
| **libsndfile** | 1.2.2 (`CMakeLists.txt`; latest release tag `1.2.2`) | LGPL-2.1 | C library reading/writing many sampled audio formats. LGPL obligations for dynamic linking/relinking. |
| **dr_wav** | 0.14.7 (`dr_wav.h`; header version says 0.14.7, date "TBD") | Public domain or MIT-0 | Single-header WAV loader/writer. |
| **FAUST** | 2.95.5 latest release tag (2026-11-28 per release page); `master-dev` Makefile/COPYING says 2.98.5 | `COPYING.txt` (2.98.5): LGPL-2.1-or-later; release 2.95.5 notes "Relicense GRAME C/C++ sources to the LGPL 2.1". Older packaging metadata (Homebrew/Arch/Fedora) still lists GPL-2.0-or-later/GPL-3.0. | Functional DSP DSL compiling to C++/C/LLVM IR/WASM/etc. Licensing of compiler, libraries, generated code, and architecture files must be verified per component; sources conflict with older metadata. |
| **Tracktion Engine** | Latest release tag `v3.2.0`; `modules/tracktion_engine/tracktion_engine.h` on `develop` reports version 3.5.0 | Dual GPL-3.0-or-later / commercial | C++20 JUCE module for DAW/sequencer engine; platforms macOS, Windows, Linux, Raspberry Pi, iOS, Android. Requires JUCE; commercial tiers. |
| **CLAP** | 1.2.11 (`include/clap/version.h`) | MIT | Stable C ABI plugin standard (1.x ABI compatible). Events carry `uint32_t time` = "sample offset within the buffer"; `clap_process` has `steady_time`, `frames_count`, transport, sorted input event lists. |
| **VST3 SDK** | `LICENSE.txt` on `steinbergmedia/vst3sdk` `master` (fetched 2026-12-27) reads "MIT License, Copyright (c) 2026, Steinberg Media Technologies GmbH" | MIT (per master `LICENSE.txt`; older releases were GPLv3/proprietary dual) | Verify the pinned tag/version before relying on the 2026 relicense. |
| **PortAudio** | Version not fetched | MIT-style | Alternative C audio I/O; callback rules quoted by Ross Bencina and sounddevice docs. |
| **cubeb** | Version not fetched (Rust binding `cubeb` 0.39.0) | Not verified (README/LICENSE fetch 404; Rust binding metadata says ISC) | Alternative audio backend used by Firefox; `web-audio-api-rs` cubeb feature experimental. |

### 5. Existing open-source synths/DAWs/frameworks (architecture lessons only)

| Project | Current release / source evidence | License | Stack and lessons relevant to us |
| --- | --- | --- | --- |
| **Surge XT** | v1.4.1 latest release tag; `.gitmodules` on `main` | GPL-3.0 (`LICENSE`, README says GPL3) | Uses a JUCE fork (`surge-synthesizer/JUCE`), `clap-juce-extensions`, `simde` for portable SIMD, `sst-*` submodules, LuaJIT, pybind11, `pffft`. Lesson: isolate DSP modules from wrappers; abstract SIMD portably. |
| **Vital** | No GitHub releases returned; source on `main` | GPL-3.0, commercial alternative by contact; presets separately licensed | README: source "updated on a delay after binary releases"; "I will not take any pull requests"; prohibits iOS App Store distribution unless GPL exception; forbids use of names/trademarks and connecting to vital.audio services. Lesson: source-available-ish but hostile to reuse/contribution; avoid copying. |
| **ZynAddSubFX** | Release tag `2.5.3-osx`; `README.adoc` describes synth engines (additive, subtractive, PAD), effects, kits | GPL-2.0 (`COPYING`) | `src/Misc/Master.h` marks `AudioOut(...) REALTIME`; UI↔backend messaging uses `rtosc::ThreadLink* bToU/uToB`; `Part`, `EffectMgr`, `Allocator` separation. Lesson: explicit RT annotation on audio entry points and message-based UI boundary. |
| **Helio** | Latest release page for `helio-fm/helio-sequencer`; Android CMake references bundled JUCE modules | GPL-3.0 | JUCE-based sequencer + custom audio core (`Source/Core/Audio`). Secondary source (DeepWiki) describes a `TransportPlaybackCache` that pre-sorts MIDI events to avoid touching complex structures in real time (not verified in source). Lesson: precompute event lists off the audio thread. |
| **Cardinal** | Latest release tag `26.02` | GPL-3.0 | `DISTRHO/Cardinal`: DPF-based plugin wrapper around VCV Rack code (not a fork), self-contained; ships AU/CLAP/LV2/VST2/VST3 and standalone for FreeBSD/Linux/macOS/Windows/Web; all Rack core modules replaced by plugin-friendly equivalents. Lesson: engine separate from wrapper; plugins/standalone share engine. |
| **Bespoke Synth** | `BespokeSynth/BespokeSynth` (renamed repo; `bespoke-synth/bespoke` 404), CMake project version 1.3.0 | GPL-3.0 | JUCE + OpenGL UI; live-patchable modular environment; hosts VST/VST3/LV2; Python livecoding; CMake switches include `BESPOKE_SYSTEM_READERWRITERQUEUE`, JUCE, pybind11. Lesson: live graph edits are possible when UI commands are queued to the audio thread; uses reader-writer queue dependency. |
| **LMMS** | v1.2.2 latest release tag | GPL-2.0 (`LICENSE.txt`) | Qt; `AudioEngine` has `renderOnly()` mode; `renderNextPeriod()` runs stages (note setup → instruments → effects → mix) on worker threads (`AudioEngineWorkerThread`, `LocklessList<PlayHandle*>`); `ProjectRenderer` (QThread) drives the same `renderNextPeriod()` to files. Caveat: `renderNextPeriod()` takes `std::lock_guard{m_changeMutex}` — a lock in the render path, contrary to strict RT guidance. Lesson: stage/offline reuse is powerful; avoid the render-path lock. |
| **Ardour** | Releases page present; source on `master` | GPL-2.0-or-later (`COPYING` with plugin clarification) | `Graph` (libs/ardour/graph.h/.cc): worker `process_thread`s, `PBD::MPMCQueue<ProcessNode*> _trigger_queue`, atomic work counters; `Graph::main_thread`/`helper_thread`; `DEBUG_RT_ALLOC` hooks; `AudioEngine` has `freewheel(bool)` (export runs graph faster than real time; `Freewheel` signal fires per process cycle instead of normal session process); `Session` uses `SerializedRCUManager<RouteList> routes` and `SerializedRCUManager<IOPlugList>` plus `Butler` for disk/background work. Lesson: multithreaded graph is proven at DAW scale, but RCU/deferred reclamation and careful ownership are mandatory. |
| **VCV Rack** | Releases page; source `v2` branch | GPL-3.0-or-later plus an additional VCV Rack grant (per `LICENSE.md`; read full text) | `Engine` (`src/engine/Engine.cpp`, `include/engine/Engine.hpp`) processes modules in `stepBlock(int frames)`; multi-threaded processing with a spin/mutex barrier and worker threads; engine has a shared mutex for state access (share-lock in `stepBlock`); modules expose `process(ProcessArgs&)`; uses RtAudio, RtMidi, libsamplerate, PFFFT, libspeexdsp. Lesson: simple module interface; shared-mutex state access is a contention/priority-inversion risk to design out. |

### 6. Architecture patterns (primary-source notes)

**Real-time callback invariant**

- Ross Bencina, "Real-time audio programming 101: time waits for nothing" (2011-07-05): "If you don't know how long it will take, don't do it." Do not allocate/deallocate, lock a mutex, do I/O (including `printf`/`NSLog`/GUI), call OS functions that may block, or execute code with unpredictable/poor worst-case timing; locks cause priority inversion; "general purpose memory allocation algorithms and garbage collectors also have unpredictable time behaviour, even if they don't use locks." Prefer O(1) worst-case and spread heavy work across samples/callbacks. (http://www.rossbencina.com/code/real-time-audio-programming-101-time-waits-for-nothing)
- `cpal` 0.18.2 crate docs: audio callback is on a dedicated high-priority thread (or CPAL-created thread for blocking APIs); "The data callback is real-time code. You must not allocate, lock, block, or do I/O in it"; pass data via lock-free ring buffer or share simple state; callback size may vary between calls; `BufferSize::Fixed(x)` is only a request.
- PortAudio via `sounddevice` docs: callback runs at very high/real-time priority in a separate thread; no allocation, filesystem, blocking/unpredictable library calls.

**Lock-free command queues, deferred reclamation, latest-value sharing**

- Inbound events/commands: `rtrb` (wait-free SPSC, fixed capacity, errors on full/empty, `write_chunk`/`read_chunk` batch APIs) or `ringbuf` (lock-free SPSC, static storage available, overwrite insertion). Choose SPSC because there is one audio callback consumer and typically one control-plane producer; merge multiple producers in a non-RT thread.
- Deallocation: `basedrop` `Owned`/`Shared` defer drops to a `Collector` drained off the audio thread (`README`, `src/lib.rs`). Needed when swapping instruments/buffers/wavetables or retiring voices.
- Latest-value state (meters, playhead, scope frames): `triple_buffer` is bounded wait-free, no `unsafe` in calling code required, avoids locks; good when consumer only needs newest value and producer can overwrite. If every event must be delivered, use a queue instead (README's guidance).
- Avoid `crossbeam` channels and `std::sync::mpsc` in the callback path; they are general-purpose and may allocate/block (assessment).

**Sample-accurate event scheduling**

- CLAP 1.2.11 encodes event timing as `clap_event_header_t.time` = "sample offset within the buffer for this event" (`include/clap/events.h`), and `clap_process_t` has `steady_time`, `frames_count`, transport pointer at sample 0, and input events "sorted in sample order" (`include/clap/process.h`). This is a proven wire format for our internal event list: timestamps relative to block start (or absolute sample position) sorted before processing.
- Web Audio renders in 128-frame quanta (`web-audio-api-rs` `RENDER_QUANTUM_SIZE = 128`, citing W3C Web Audio `#render-quantum`); parameter automation is scheduled at sample time inside the quantum. Useful model: fixed small internal quantum decoupled from device callback size.
- Ardour tracks `samplepos_t start_sample/end_sample` per graph process (`Graph::process_routes`) and supports freewheeling render; its transport/event timing is sample-based (source headers). Not a full event model to copy; confirms sample clock as the canonical time base.

**Block processing and SIMD**

- `fundsp` 0.23.0 buffers are 64 samples (`MAX_BUFFER_SIZE`) and explicitly SIMD-accelerated with `wide::f32x8`; `BufferArray` is stack/no-alloc for compile-time channels; `BufferVec` heap-allocated for runtime channels.
- Rust stable (1.101.0) does not expose `std::simd`; use `wide` 1.8.0, auto-vectorization, or runtime dispatch to stable intrinsics; `nih-plug`'s `simd` feature requires nightly. C++ projects (Surge XT) use `simde` to keep SIMD portable across x86/ARM.
- `fundsp` also has `biquad_bank` SIMD-accelerated filters (README table: 4 channels double / 8 channels single) and `no_std` support with `alloc`.

**Offline render reusing the same graph**

- LMMS: `ProjectRenderer` runs in a `QThread`, configures the same `AudioEngine` with a file encoder device, calls `renderNextPeriod()` in a loop, and stops the engine (`src/core/ProjectRenderer.cpp`). `AudioEngine::renderOnly()` exists (`include/AudioEngine.h`). This proves the "same graph, different sink and clock" pattern; the implementation still uses worker threads and a change mutex.
- Ardour: `AudioEngine::freewheel(bool)` and `Freewheel` signal for export ("This signal is sent for every process() cycle while freewheeling"; `libs/ardour/ardour/audioengine.h`). Graph processes sample ranges (`start_sample`/`end_sample`).
- Design consequence: define a single `process(block_start_sample, frames, events) -> audio` engine API; real-time backend supplies device-sized blocks at the device clock; offline backend supplies fixed-size blocks as fast as possible and writes via `hound`/`flacenc`/`opus`; preview path taps the same engine output.

**Multi-core audio graphs**

- Proven in production: Ardour (worker process threads + MPMC trigger queue), VCV Rack (optional engine threads with barrier), LMMS (worker pools per stage).
- Costs: locking/synchronization in the callback path, priority inversion risks (VCV Rack shared mutex; LMMS `m_changeMutex`), non-deterministic parallel accumulation order. If we add parallelism, restrict it to independent voice/subgraph work with an explicit deterministic merge order, or parallelize only offline render. For v1, single audio callback thread + off-thread workers for disk/decoding/serialization is simpler and deterministic.

**Plugin vs headless, wrappers**

- Cardinal wraps the Rack engine with DPF to ship standalone + AU/CLAP/LV2/VST2/VST3 from one engine; nih-plug's `standalone` feature reuses the plugin framework for standalone binaries using cpal/jack/midir/rtrb. Lesson: engine should be wrapper-agnostic; plugin export is a later adapter, not the core architecture.
- Standards licensing (as of 2026-12-27): CLAP 1.2.11 MIT; VST3 SDK `master` `LICENSE.txt` says MIT (2026 Steinberg); JUCE 9 dual AGPLv3/commercial; AU is Apple platform framework (not a portable standard).

**GUI/control-plane decoupling**

- Tauri uses system webviews (README); egui is pure Rust native/web. In either case, GUI and agent CLI should talk to a headless engine via an in-process/daemon API, not touch audio-thread data directly. Share state via snapshots (`triple_buffer`) and command queues (`rtrb`); meters/scope are display data, never authoritative.

**Preview streaming, metering, hot reload (design patterns, not sourced implementations)**

- Preview: render offline blocks ahead of playback, copy into an SPSC ring buffer consumed by the cpal callback; if file sample rate ≠ device rate, use `rubato` `Async`/`Fft` in the non-RT or RT-safe preallocated path; commands for seek/pause/cancel go through the command queue. Requires backpressure/overflow policy (drop preview, never block render). No primary implementation matching this exactly was found in surveyed projects; treat as design inference.
- Metering: accumulate peak/RMS per block on the audio thread into atomics or a `triple_buffer` snapshot; publish at UI rate (30–60 Hz); do not format strings or call GUI/logging in the callback.
- Hot reload: `libloading` 0.9.1 / `hot-lib-reloader` 0.8.2 can reload a dylib off the audio thread; ABI compatibility, old-code lifetime while audio thread may still execute it (keep loaded until graph swap acknowledged / basedrop-deferred destruction), and security (native code execution from agent-authored code) are major hazards. Hot-swapping data (graph IR/presets/wavetables) is safer than hot-swapping native code.

## Conflicts

1. **`nih-plug` status vs common recommendation.** The repo README (fetched 2026-12-27) says the framework is "currently in maintenance mode" and points to the Codeberg fork `nice-plug`; last commit is 2026-09-03 and the crate is not on crates.io. Older advice treats `nih-plug` as the default Rust plugin framework.
2. **`dasp` still appears in Rust audio lists** but has had no release since 0.11.0 on 2020-05-29; `fundsp` 0.23.0 (2026-01-07) is active.
3. **macOS minimum in cpal 0.18.2.** README lists CoreAudio minimum as macOS 14.2 (loopback 14.6+). This may be newer/stricter than expected for a desktop music app. Whether older cpal (0.17.x) or direct `coreaudio-rs` supports older macOS was not checked — verify before choosing cpal 0.18.
4. **Single-threaded audio callback vs real DAWs.** RT advice says keep callback simple and lock-free, yet Ardour (worker pool + MPMC queue), VCV Rack (engine threads + barrier, shared mutex for state), and LMMS (worker threads, plus `m_changeMutex` in `renderNextPeriod`) all do forms of parallel processing or locking in the render path. The principles describe worst-case latency avoidance; production DAWs trade some of it for throughput and features. Decide explicitly for our determinism goals.
5. **Licensing differs from older memory.**
   - VST3 SDK `LICENSE.txt` on `master` now says MIT (© 2026 Steinberg), whereas older releases were GPLv3/proprietary dual. Pin a tag and verify.
   - FAUST `COPYING.txt` on `master-dev` says LGPL-2.1-or-later (2.98.5), and 2.95.5 release notes mention relicensing GRAME C/C++ sources to LGPL 2.1; Homebrew/Arch/Fedora metadata still shows GPL-2.0-or-later. Generated code/architecture file licensing not verified.
   - JUCE is still AGPLv3/commercial in v9, but free tier is now "Starter" up to USD 20k (plus Indie/Pro/Educational), and the EULA explicitly covers JUCE 8 and earlier once accepted. Don't rely on old "free for small revenue" summaries without checking the current EULA.
   - `rodio` 0.23.0 README itself warns the core engine is being rewritten and examples are behind crates.io.
6. **SPSC naming/claims.** `ringbuf` says "lock-free" ("succeed or fail immediately without blocking or waiting") and accepts overwrite/static storage; `rtrb` explicitly says "lock-free and wait-free". Both are viable; `rtrb` has the stronger formal wording and lower API churn; `ringbuf` 0.6.x was released in the last three months (0.6.1 on 2026-12-24).
7. **Web Audio beyond the browser.** `web-audio-api-rs` / `node-web-audio-api` implement Web Audio natively in Rust/Node (not Chromium). That means "use Web Audio" does not require Electron, but it is a third-party implementation with documented spec deviations (snake_case API, caveats in `node-web-audio-api` README such as `AudioBuffer#getChannelData` reliability/streams limited).
8. **`fundsp` dependency overlap.** `fundsp` 0.23.0 depends on `symphonia` 0.5.5 while current `symphonia` is 0.6.1; using both directly duplicates the dependency and may create type/API friction.

## Not found

- No local compiler/toolchain or audio stack, so no reproducible builds, latency measurements, allocation traces, or benchmarks were produced.
- No maintained Rust crate that is a complete DAW-grade graph + sample-accurate transport + voice scheduler + offline renderer; `fundsp`, `web-audio-api-rs`, and `nih-plug` each cover only parts (graph primitives, Web Audio semantics, plugin format/wrapper).
- No primary-source architecture documentation for Vital's DSP engine, and no architecture docs for Surge XT beyond repo structure/README; Helio internals rely partly on secondary summaries (DeepWiki) and were not audited line by line.
- No first-party audio I/O or GUI stack found for Zig in this pass; Zig claim is limited to language/toolchain docs.
- No cross-platform, bit-exact deterministic-render guarantee documented for `fundsp` or Rust's transcendental math functions; SIMD/parallel reduction and libm differences were not measured.
- No survey of lossy encoders beyond `opus` + libopus and `flacenc` (MP3/AAC/Vorbis encode gaps not resolved).
- No version/license verification for PortAudio (license only), cubeb, Rack's additional grant terms, or all transitive dependencies. No license scan of any stack.
- No evaluation of Node SEA/Electron packaging sizes, Tauri IPC performance, or LLM-agent coding accuracy by language (assessment only).
- No check of whether cpal 0.17.x avoids the macOS 14.2 minimum or what exactly forced it.

## Design implications

**Proposed shape (subject to decisions):**

1. **Workspace split**
   - `engine-core` (Rust, `no_std`-friendly where practical): node/param/event/transport/graph model; no I/O, no runtime, no GUI types; all allocations happen at build/compile time; `process()` takes preallocated buffers.
   - `engine-rt` / `io`: cpal stream setup, command/telemetry queues, thread priority, device reconfiguration; owns the callback.
   - `engine-offline`: same graph trait, fixed block size, deterministic event iteration, file writers (`hound`, `flacenc`, `opus`/external), resampling (`rubato` `Fft`/`process_all`).
   - `engine-daemon`/`cli` (`clap`, `tokio` optional): project load/save (`serde`/`serde_json`), transport control, render jobs, agent-facing JSON API.
   - `app-gui` (egui/eframe first; Tauri 2 optional): meters, waveform/spectrum, transport; never linked into the real-time callback path.

2. **Audio-thread contract (enforce in code review + tests):**
   - No heap allocation/free, no locks/blocking, no file/network/console logging, no panics/asserts with formatting, no unbounded loops, no `std::time` in the render path.
   - All buffers (`Vec`, wavetables, scratch, parameter smoothers) preallocated before a node joins the graph; deferred drops via `basedrop`.
   - Ingress: bounded `rtrb` queue of `Copy` POD commands with sample offsets; drain at block start, process sub-blocks at event boundaries. If command queue is full, drop/merge safely (never block).
   - Egress: audio to device buffer directly; metering via `atomic_float`/`triple_buffer`; preview via separate `rtrb` sample queue; errors reported via non-RT channel, not formatted in callback.
   - Debug builds: allocation guard around `process()` (e.g., `assert_no_alloc`-style or nih-plug's approach; note stale crate) and a test that runs `process()` under the guard.

3. **Determinism and sample-accuracy:**
   - Canonical clock = `u64` sample counter at project sample rate; events carry integer sample positions; tempo map converts beats to samples with documented rounding; no wall-clock dependence.
   - Fixed internal block (e.g., 64 frames like `fundsp` buffers or 128 like Web Audio) independent of device callback size; event splitting guarantees sample-accurate onsets; device callback may vary in size so the engine must carry no per-callback assumptions.
   - Offline render: single-threaded graph traversal in fixed topological order by default; seeded deterministic RNG per node; same `process()` as real-time; no dependence on device buffer boundaries. Document limits: libm/transcendental functions and SIMD/parallel reductions may differ across platforms; if bit-exact cross-platform output matters, define a policy (single-thread, scalar or fixed-SIMD path, own deterministic approximations) — needs verification/decision.
   - SIMD: start with `fundsp` primitives and/or autovectorization + `wide`; keep `std::simd` out of stable requirements; isolate kernels so a future nightly/stable upgrade is localized.

4. **Graph and scheduling:**
   - Precompute topological order and buffer assignment off the audio thread; graph edits built as immutable new graph off-thread and swapped at a block boundary via command/`basedrop`; no mutex on audio thread.
   - v1: single audio callback thread. Optional later: parallelize independent voices/subgraphs with a deterministic merge; only if profiling shows need; Ardour/Rack/LMMS show feasibility but also the synchronization cost.
   - Parameter changes: lock-free snapshot/queue + smoothing in audio thread; avoid per-sample heap allocations.

5. **Preview while rendering:**
   - Render in chunks ahead of playback into a bounded SPSC ring buffer; playback callback drains at device rate; apply `rubato` `Fft`/`Async` when file/device rates differ (preallocated processing path); drop frames/never block on overflow; expose progress via telemetry; cancel/seek via command queue. Validate with a test harness that simulates slow consumers and rate drift.

6. **Platform/packaging:**
   - Linux: cpal default ALSA requires ALSA dev headers at build time; ship optional JACK/PipeWire/PulseAudio features if needed; RT scheduling via `realtime`/`realtime-dbus` (rtkit) or document `rtprio` limits.
   - macOS: verify cpal 0.18.2 macOS 14.2 minimum against product target; sign/notarize; CoreAudio; cpal `realtime` feature.
   - Windows: WASAPI default; ASIO optional (needs drivers; `asio-new` experimental); `realtime` feature.
   - GUI: choose egui if a native tool/agent-first UI is enough; Tauri 2 if web UI is needed, accepting WebKitGTK on Linux and system-webview differences; keep GUI out of audio process if it can block (daemon separation helps). Tauri 3 alpha is not a safe base yet.
   - Licensing hygiene: prefer MIT/Apache/ISC/BSD/Zlib; maintain an allowlist; treat MPL-2.0 (`symphonia`, `triple_buffer`, `audio_thread_priority`) as acceptable only with policy sign-off (file-level copyleft, patent grant) and retain notices; avoid GPL/AGPL libraries in proprietary builds; re-verify VST3 SDK/FAUST license if used.

7. **Testing:**
   - Cargo unit/integration tests; golden offline renders (float buffers with tolerance + structural checks; exact hashes only within one platform/toolchain if determinism limits accepted); property tests for event ordering/sample offsets; fuzz graph/event parsing; Miri/TSan for lock-free code (rtrb README shows this practice); allocation-guard tests; soak/latency tests on real devices per OS; cross-platform CI matrix (Linux/macOS/Windows) plus optional JACK/PipeWire/ASIO smoke tests.

**Shortlist with risks**

| Option | Stack | Why | Main risks |
| --- | --- | --- | --- |
| **A (recommended)** | Rust + cpal 0.18.2 + custom graph + rtrb/triple_buffer/basedrop + serde + hound/symphonia/rubato + clap/tokio + egui (or Tauri 2) | Best combination of RT control, determinism, tooling, CLI/daemon/GUI, agent familiarity | We own graph/scheduler/voice code; cpal macOS 14.2 floor; MPL-2.0 deps; `std::simd` not stable; no local benchmarks yet |
| **B** | Rust + miniaudio via bindings (or cpal) | Fallback if cpal backend/OS coverage fails; miniaudio permissive, single-file | Rust bindings not evaluated; likely unsafe FFI layer; still own graph |
| **C** | C++ + miniaudio 0.11.26 or RtAudio 6.0.1 + custom graph + libsndfile (LGPL) / dr_wav | Mature, permissive I/O; no JUCE license/AGPL | Slower memory-safety/tooling story for agents; LGPL obligations for libsndfile; write own graph |
| **D** | TypeScript control plane + Rust DSP core (`web-audio-api` 1.8.0 / `node-web-audio-api` 2.3.0 or napi-rs) | Web Audio graph semantics + JS agent ecosystem; offline context exists | Two runtimes; Node/Electron packaging weight; third-party Web Audio deviations; need native addon toolchain; unclear "native app" fit |
| **E (not for RT core)** | Python orchestration + Rust/C++ kernels | Fast iteration for tooling/tests/agent glue | GIL/packaging; callback cannot host Python; best only as control/CLI layer |

## Open questions

1. **Product license posture:** Is proprietary/closed distribution required, or is GPL/AGPL acceptable? This decides whether MPL-2.0 crates are acceptable and rules JUCE/Tracktion/GPL study code out. (Also: is AGPL acceptable for a network daemon?)
2. **Minimum macOS/Windows/Linux targets:** Is cpal 0.18.2's macOS 14.2 minimum acceptable? If not, pin cpal 0.17.x, use `coreaudio-rs`, or check cpal history. Which Linux audio servers must be first-class (ALSA vs PipeWire vs JACK), and is Windows ASIO required?
3. **Agent interface contract:** Should agents author a text/JSON graph or DSL that the engine compiles, and should "hot reload" mean reloading that data/IR (safe) or native dylibs/WASM (fast but hazardous)? Does the engine need embedded scripting?
4. **Process model:** One binary with engine thread + GUI vs headless daemon (auto-spawned) + CLI/GUI clients. What IPC (Unix socket/JSON-RPC/stdio) and what offline-render job model (sync CLI, daemon queue)?
5. **Graph scope:** Do we need plugin hosting (CLAP/VST3/AU) and external MIDI, or only our own nodes first? Is `fundsp` the node primitive library or only a source of kernels/formulas? Does the graph need feedback cycles with delay compensation, buses, sends, and sidechains (not covered by `fundsp`'s feed-forward graph)?
6. **Determinism requirement:** Does "offline deterministic render" mean bit-identical across runs on one machine, across machines/OSes, or only musically identical? This determines threading, SIMD, RNG, and math-library policies.
7. **Multithreading in v1:** Single audio thread only, or parallel graph from day one? If parallel, what is the deterministic merge/ordering guarantee?
8. **GUI choice:** egui vs Tauri 2 vs both; is a web UI/agent HTML report requirement? What visualizations are needed (waveform, spectrum, meters) and do they justify `wgpu` from the start?
9. **Export formats:** WAV + FLAC only initially, or lossy MP3/AAC/Opus? If lossy, embed `libopus`/LAME/etc. or shell out to ffmpeg (adds external dependency)?
10. **Platform/architecture matrix:** x86_64 + arm64 macOS/Windows/Linux? Mobile/WASM later? Tauri/egui/audio backend choices change for mobile/WASM.

## References

All URLs fetched 2026-12-27 unless noted. crates.io versions/licenses were retrieved via `https://crates.io/api/v1/crates/<crate>` and `/versions`.

**Local/toolchain**
- Rust stable channel manifest (1.101.0, 2026-12-24): https://static.rust-lang.org/dist/channel-rust-stable.toml
- `std::simd` (nightly-only `portable_simd` #86656 in 1.101.0): https://doc.rust-lang.org/std/simd/index.html
- Go version (go1.27.5): https://go.dev/VERSION?m=text
- Zig downloads/versions (0.17.1, 0.18.0-dev): https://ziglang.org/download/index.json ; Zig homepage (no hidden control flow/allocations): https://ziglang.org/
- Node.js distribution index (v26.15.1 LTS, 2026-12-17): https://nodejs.org/dist/index.json
- .NET releases index (11.0.1, 10.0.16 LTS): https://raw.githubusercontent.com/dotnet/core/main/release-notes/releases-index.json
- Python release data (3.15.3, 3.14.11): https://endoflife.date/api/python.json ; downloads: https://www.python.org/downloads/
- Python 3.14 What's New, free-threaded mode: https://docs.python.org/3/whatsnew/3.14.html

**Real-time practice / architecture**
- Ross Bencina, "Real-time audio programming 101: time waits for nothing" (2011-07-05): http://www.rossbencina.com/code/real-time-audio-programming-101-time-waits-for-nothing
- cpal crate docs/README: https://docs.rs/cpal/0.18.2/cpal/ ; https://github.com/RustAudio/cpal/blob/master/README.md ; callback rules in https://github.com/RustAudio/cpal/blob/master/src/lib.rs
- CLAP events/process/version headers: https://github.com/free-audio/clap/blob/main/include/clap/events.h ; https://github.com/free-audio/clap/blob/main/include/clap/process.h ; https://github.com/free-audio/clap/blob/main/include/clap/version.h
- Ardour graph/engine/session/RCU/butler: https://github.com/Ardour/ardour/blob/master/libs/ardour/ardour/graph.h ; https://github.com/Ardour/ardour/blob/master/libs/ardour/graph.cc ; https://github.com/Ardour/ardour/blob/master/libs/ardour/ardour/audioengine.h ; https://github.com/Ardour/ardour/blob/master/libs/ardour/ardour/session.h ; https://github.com/Ardour/ardour/blob/master/libs/pbd/pbd/rcu.h ; https://github.com/Ardour/ardour/blob/master/libs/ardour/ardour/butler.h
- VCV Rack engine: https://github.com/VCVRack/Rack/blob/v2/src/engine/Engine.cpp ; https://github.com/VCVRack/Rack/blob/v2/include/engine/Engine.hpp ; https://github.com/VCVRack/Rack/blob/v2/src/engine/Module.cpp ; license: https://github.com/VCVRack/Rack/blob/v2/LICENSE.md
- LMMS audio engine/renderer: https://github.com/LMMS/lmms/blob/master/include/AudioEngine.h ; https://github.com/LMMS/lmms/blob/master/src/core/AudioEngine.cpp ; https://github.com/LMMS/lmms/blob/master/src/core/ProjectRenderer.cpp ; https://github.com/LMMS/lmms/blob/master/include/LocklessList.h

**Rust crates (sources/docs)**
- cpal: https://crates.io/crates/cpal ; https://github.com/RustAudio/cpal
- alsa: https://crates.io/crates/alsa ; coreaudio-rs: https://crates.io/crates/coreaudio-rs ; cubeb: https://crates.io/crates/cubeb
- fundsp: https://crates.io/crates/fundsp ; https://github.com/SamiPerttu/fundsp ; Cargo.toml: https://github.com/SamiPerttu/fundsp/blob/master/Cargo.toml
- dasp: https://crates.io/crates/dasp
- rubato: https://crates.io/crates/rubato ; https://github.com/HEnquist/rubato (Real-time considerations section)
- hound: https://crates.io/crates/hound ; symphonia: https://crates.io/crates/symphonia ; https://github.com/pdeljanov/Symphonia ; license: https://github.com/pdeljanov/Symphonia/blob/master/LICENSE
- flacenc: https://crates.io/crates/flacenc ; opus: https://crates.io/crates/opus ; libopus COPYING: https://github.com/xiph/opus/blob/main/COPYING
- rustfft: https://crates.io/crates/rustfft ; realfft: https://crates.io/crates/realfft
- rtrb: https://crates.io/crates/rtrb ; docs/source: https://github.com/mgeier/rtrb/blob/main/src/lib.rs
- ringbuf: https://crates.io/crates/ringbuf ; https://github.com/agerasev/ringbuf
- triple_buffer: https://crates.io/crates/triple_buffer ; https://github.com/HadrienG2/triple-buffer
- basedrop: https://crates.io/crates/basedrop ; https://github.com/micahrj/basedrop ; https://github.com/micahrj/basedrop/blob/master/src/lib.rs
- audio_thread_priority: https://crates.io/crates/audio_thread_priority ; https://github.com/mozilla/audio_thread_priority ; platform docs in src/lib.rs
- crossbeam: https://crates.io/crates/crossbeam ; atomic_float: https://crates.io/crates/atomic_float ; wide: https://crates.io/crates/wide ; assert_no_alloc: https://crates.io/crates/assert_no_alloc
- hot-lib-reloader: https://crates.io/crates/hot-lib-reloader ; libloading: https://crates.io/crates/libloading
- serde: https://crates.io/crates/serde ; serde_json: https://crates.io/crates/serde_json ; clap: https://crates.io/crates/clap ; tokio: https://crates.io/crates/tokio
- midir: https://crates.io/crates/midir ; https://github.com/Boddlnagg/midir ; wmidi: https://crates.io/crates/wmidi
- rodio: https://crates.io/crates/rodio ; https://github.com/RustAudio/rodio
- egui/eframe: https://crates.io/crates/egui ; https://crates.io/crates/eframe ; https://github.com/emilk/egui ; wgpu: https://crates.io/crates/wgpu
- tauri: https://crates.io/crates/tauri ; https://github.com/tauri-apps/tauri ; tao: https://crates.io/crates/tao ; wry: https://crates.io/crates/wry
- nih-plug: https://github.com/robbert-vdh/nih-plug (README/Cargo.toml/LICENSE; last commit via commits atom 2026-09-03) ; nice-plug: https://crates.io/crates/nice-plug ; https://codeberg.org/RustAudio/nice-plug
- web-audio-api (Rust): https://crates.io/crates/web-audio-api ; https://github.com/orottier/web-audio-api-rs ; OfflineAudioContext: https://docs.rs/web-audio-api/1.8.0/web_audio_api/context/struct.OfflineAudioContext.html ; render quantum const: https://github.com/orottier/web-audio-api-rs/blob/main/src/lib.rs
- node-web-audio-api: https://www.npmjs.com/package/node-web-audio-api ; https://github.com/ircam-ismm/node-web-audio-api ; Electron: https://www.npmjs.com/package/electron

**C/C++ ecosystem**
- JUCE: https://github.com/juce-framework/JUCE ; CMakeLists (9.0.7): https://github.com/juce-framework/JUCE/blob/master/CMakeLists.txt ; license: https://github.com/juce-framework/JUCE/blob/master/LICENSE.md ; EULA: https://juce.com/legal/juce-9-licence/ ; pricing: https://juce.com/get-juce/
- miniaudio: https://github.com/mackron/miniaudio ; https://raw.githubusercontent.com/mackron/miniaudio/master/miniaudio.h (v0.11.26, 2026-10-31)
- RtAudio: https://github.com/thestk/rtaudio ; https://raw.githubusercontent.com/thestk/rtaudio/master/RtAudio.h (6.0.1)
- libsndfile: https://github.com/libsndfile/libsndfile ; https://raw.githubusercontent.com/libsndfile/libsndfile/master/CMakeLists.txt (1.2.2) ; COPYING (LGPL-2.1)
- dr_libs/dr_wav: https://github.com/mackron/dr_libs ; https://raw.githubusercontent.com/mackron/dr_libs/master/dr_wav.h (0.14.7)
- FAUST: https://github.com/grame-cncm/faust ; COPYING.txt: https://raw.githubusercontent.com/grame-cncm/faust/master-dev/COPYING.txt ; releases: https://github.com/grame-cncm/faust/releases ; Makefile version: https://raw.githubusercontent.com/grame-cncm/faust/master-dev/Makefile
- Tracktion Engine: https://github.com/Tracktion/tracktion_engine ; LICENSE.md ; version header: https://raw.githubusercontent.com/Tracktion/tracktion_engine/develop/modules/tracktion_engine/tracktion_engine.h
- CLAP: https://github.com/free-audio/clap ; license: https://github.com/free-audio/clap/blob/main/LICENSE
- VST3 SDK license: https://raw.githubusercontent.com/steinbergmedia/vst3sdk/master/LICENSE.txt
- PortAudio license: https://raw.githubusercontent.com/PortAudio/portaudio/master/LICENSE.txt

**Existing projects**
- Surge XT: https://github.com/surge-synthesizer/surge ; LICENSE ; .gitmodules
- Vital: https://github.com/mtytel/vital ; README.md ; LICENSE
- ZynAddSubFX: https://github.com/zynaddsubfx/zynaddsubfx ; README.adoc ; COPYING ; https://github.com/zynaddsubfx/zynaddsubfx/blob/master/src/Misc/Master.h
- Helio: https://github.com/helio-fm/helio-sequencer ; README.md ; LICENSE ; Android CMakeLists (JUCE paths): https://github.com/helio-fm/helio-sequencer/blob/master/Projects/Android/app/CMakeLists.txt
- Cardinal: https://github.com/DISTRHO/Cardinal ; README.md ; LICENSE
- Bespoke Synth: https://github.com/BespokeSynth/BespokeSynth ; CMakeLists.txt ; LICENSE (GPL-3.0)
- LMMS: https://github.com/LMMS/lmms ; LICENSE.txt
- Ardour: https://github.com/Ardour/ardour ; COPYING

**Secondary / lower confidence (marked as such in text)**
- DeepWiki architecture summaries for Helio and Bespoke (used only as leads; verify against source): https://deepwiki.com/helio-fm/helio-sequencer ; https://deepwiki.com/BespokeSynth/BespokeSynth
- MS Learn GC latency modes / fundamentals: https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/latency ; Go GC guide: https://go.dev/doc/gc-guide
- `sounddevice` stream docs (callback rules): https://python-sounddevice.readthedocs.io/en/0.5.2/api/streams.html
