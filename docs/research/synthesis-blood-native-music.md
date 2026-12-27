# Synthesis: Blood-native, sample-free, agent-first music system

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27
**Status:** Partial — verified fact base for wayfinding; owner decisions remain open.
**Pins:** Blood `/home/gec/Projects/Other/blood` @ `b6682ab73230ad0c31f378f0ee7a17f05521fdb8` (CLI `blood 0.0.24`); Strudel `/home/gec/Projects/Other/strudel` @ `b65e402426a1f95ee460d12dfd3f9b61c5793eaa`; OpenCode @ `e80e6c1cda08c483f9f3bc867dd8d1b2ef88014c`; Hex @ `ec4ba777da1fdaa561fd2d949194d80734dcf317`.
**Scope:** synthesize the 24 research files in this directory into the fact base and decision frontier for a Blood-native, sample-free, agent-first music creation app. No implementation.

## Answer

Blood is a viable full native host for this product, and it changes the architecture substantially from the generic research: Blood is MIT-licensed, AOT-compiled, has a large pure-Blood offline DSP package (`pkg/audio`, ~36.6k lines, `caps: []`), first-class filesystem/process/JSON/CLI/MCP/watch/atomic-write primitives, and FFI/C interop for a future audio device backend. The missing product pieces are not language primitives; they are music-system design decisions and layers:

1. **A general stackable signal graph** (the existing `pkg/audio` `Studio` is one fixed hard-coded console; standalone filter/FX structs are reusable, but arbitrary ordered/parallel/send chains, modulation, and per-node automation are not expressible).
2. **A richer rhythm/pattern engine** (existing `BeatGrid`/`Groove` is one 16th grid with MPC swing and deterministic humanize; no euclidean, polymeter, probability, tuplets, tempo maps, or arrangement model).
3. **A strict file authoring format** (today `Score` is a Blood API; there is no text DSL parser or canonical score serialization).
4. **An agent surface and iteration loop** (CLI + skill + optional MCP, validate/render/analyze/diff/history; offline rendering exists, device playback does not).
5. **A sample-free boundary** (`pkg/audio` contains optional sample/kit paths that must be excluded or replaced, while most of its synthesis/effects/QA is procedural).

Strudel is worth mining for ideas — pure time-queried patterns, rational cycle time, deterministic time-addressed randomness, tiny pattern syntax — but its runtime is the wrong fit (browser JS/Web Audio, fixed-order single-use effects per stage, no arbitrary graph, unseeded audio randomness, AGPL). The local Hex/OpenCode sources confirm the agent contract shape: one typed CLI with `--json`, stable exit/error codes, shipped `SKILL.md`, narrow MCP fallback, file-first state, atomic owner-only writes, and bounded structured output.

## Evidence (research map)

- **Strudel internals (pinned source):** `strudel-pattern-engine.md`, `strudel-scheduler-runtime.md`, `strudel-audio-engine.md`, `strudel-app-integration.md`, `strudel-docs-ecosystem.md`, `rhythm-and-time.md`. Key reusable ideas: `Pattern` as query function over rational cycle spans; `whole` vs `part` event spans; alignment lattice; mini-notation PEG lowering to combinators; hash-addressed randomness; lookahead scheduler with tempo checkpoints. Key traps: fixed effect order/single-use within a stage (repeatable stages only via `.FX()`), no arbitrary graph, unseeded noise/IR randomness, mutable globals, stale docs vs code.
- **Blood `pkg/audio`:** `blood-audio-package-inventory.md`. Pure-Blood `caps: []`, zero FFI; oscillators, analog poly, 4-op FM, modal, formant choir, Karplus-Strong, chiptune, Reese, Braam, CinemaDrum, riser, procedural SFX; filters, saturators, chorus/drift, grit, FDN reverb, ping-pong delay, convolution, dynamics, LUFS/true-peak mastering/limiter, QA/critic; deterministic 64-frame quantum, zero-alloc kernel, WAV encode/decode, bootstrap/stems/loop bounces. Sample-dependent paths to exclude: `KitBank` clips/`HybridDrumRack` clip layers, `Score.room_air`, `SwellBank.add_from_buffer`, `sample/sfz.blood`+`sample/voice.blood`, buffer-taking `audio.sfx` calls. Fixed `Studio` graph; no general node graph; no device I/O.
- **Blood runtime/agent surfaces:** `blood-runtime-capabilities.md`, `local-sources-hex-opencode.md`, `agent-tool-contract.md`, `agent-tooling-prior-art.md`. Blood has `pkg/mcp` (`caps: []`) + `pkg/mcp/stdio`, `pkg/jsonrpc`, `std.json` derive/DOM/Cursor/Writer, pure TOML/YAML, `@derive(cli.Command)`, `pkg/watch`, `std.sys.Process` spawn/pipes, TCP/UDP/Unix sockets, structured tasks/threads, atomic/durable `Fs.write`/`write_atomic`/`AtomicFile`, advisory/range/path locks, `Fs.exchange`, BLAKE3 (unaudited) / FNV / CRC, `pkg/bsqlite`, `pkg/kv`, `pkg/cache`, read-only `pkg/git`, `pkg/core` content digests. No public runtime Blood eval/JIT; handwritten parsers are the norm; `pkg/lua` can embed a sandboxed interpreter; hot reload exists via `dylib` + `--export-rt`.
- **Playback options:** `blood-audio-output-options.md`. No audio device API in Blood. Options: offline WAV/FLAC + external player (`std.sys.Process`, pure Blood); C FFI to miniaudio (Unlicense/MIT-0, cross-platform, needs C toolchain/trusted native code); browser Web Audio via Wasm; separate helper/daemon. `Studio.render_block` is zero-allocation, arbitrary-block, sample-accurate, and already structured like a callback feed. `pkg/ui` is visualization only.
- **DSP/effects/rhythm/craft:** `dsp-synthesis-techniques.md`, `dsp-effects-routing.md`, `music-craft-and-ideas.md`, `music-languages-for-agents.md`, `engine-core-contract.md`, `file-formats-determinism.md`, `audio-analysis-for-agents.md`, `audition-contract.md`, `evaluation-suite.md`, `licensing-and-boundaries.md`, `native-audio-stack.md` (Rust recommendation superseded), `audit-of-prior-research.md`.

## Conflicts and corrections

- **Implementation runtime is Blood**, fixed by the product requirement. `native-audio-stack.md` (Rust + cpal), Rust-oriented analysis tooling in `audio-analysis-for-agents.md`, `audition-contract.md`, and `licensing-and-boundaries.md` crates list are reference only; Blood's MIT `pkg/audio`, pure-Blood analyzers, and FFI rules govern.
- **Sample-free definition conflict:** `agent-tooling-prior-art.md` allows optional user samples; `file-formats-determinism.md` leaves sample libraries out of scope; strict research (`dsp-synthesis-techniques.md`, `dsp-effects-routing.md`, `evaluation-suite.md`, `agent-tool-contract.md`) bans recorded assets/sample players. Strict ban is the working constraint; whether procedurally generated wavetables/IRs count as allowed synthesis remains a decision.
- **Canonical source conflict:** `music-languages-for-agents.md` recommends a canonical JSON AST; `file-formats-determinism.md` and `dsp-effects-routing.md` make a strict text DSL canonical with JSON AST as a build product. The latter is the current research preference, not settled.
- **Contract naming/version conflict:** `audition-report/0.1` vs `*/1.0`; camelCase vs snake_case manifest fields; `TRUE_PEAK_CEILING` vs `TRUE_PEAK_EXCEEDED`; envelope `v=1` vs slash versions. Normalize in one spec.
- **Master format conflict:** 24-bit PCM vs 32-bit float; `pkg/audio` encodes both.
- **Rust gate tooling vs Blood:** `pkg/audio/verify` already has LUFS/true peak/LRA/QA; earlier research prescribes `ebur128`/Rust crates. Blood-native needs its own validation against EBU vectors.
- **Strudel citation corrections applied:** package versions (`webaudio`/`superdough` 1.4.0), `.FX()` ordered stages, `cps=0.5` code default vs docs. Audit found all 19 pre-existing files carried the required warning.
- **Clean-room risk:** `licensing-and-boundaries.md` defines a source-blind clean room, but 10 research files quote Strudel implementation source. Treat them as source-informed research; an implementation spec must either be clean-room rewritten or accept Strudel/Tidal derivative-work risk. Blood `pkg/audio` reuse is MIT and clean.

## Not found / open verification

- No real-time audio device/callback backend in Blood; FFI integration is untested in this checkout.
- No music text DSL parser/serializer in Blood; no runtime eval for authoring Blood source (static compile only).
- No measured performance/compile budget for a generic graph over `pkg/audio` nodes in Blood.
- `pkg/audio` version/toolchain pin vs installed `blood 0.0.24` and branch `dev` @ `b6682ab7`; local shell lacks `clang`, so build/CI provisioning is unverified.
- No evidence for external web-sourced claims re-verified in the audit; only local Strudel/Blood source was re-checked.

## Decision frontier (all open; proposals labelled inference)

1. **Playback/audition modes for v1** — offline render only vs offline + external player preview vs FFI real-time engine. (Likely default: offline canonical + optional player preview; FFI later unless live preview is required.)
2. **Sample-free boundary** — strict recorded-audio ban only, or also allow generated wavetables/IRs/tables; which `pkg/audio` sample paths are permanently excluded.
3. **Authoring surface and canonical storage** — strict declarative text score + JSON sidecars vs JSON/YAML vs Blood source; canonical text vs canonical AST; project directory layout.
4. **Stackable effects/routing model** — per-voice insert chains only vs DAG with parallel/sends vs bounded feedback; node registry, modulation, smoothing, automation; reuse `pkg/audio` structs in a new graph package.
5. **Rhythm/pattern model depth** — step grid vs rational-time pattern algebra with mini-notation/combinators; tempo/meter maps, euclidean, polymeter, probability, swing/humanize, arrangement.
6. **Agent surface for v1** — files only vs CLI + skill vs CLI + MCP stdio; operation set (validate, render, audition/analyze, diff, vary, history); preview daemon or direct CLI.
7. **Reuse/package strategy** — extend `pkg/audio` in Blood workspace vs a new Blood package/workspace depending on pinned `pkg/audio`; how to handle pre-alpha package/compiler churn.
8. **Determinism and verification contract** — symbolic determinism tier vs bit-identical audio on a pinned build; which QA gates/policy profiles ship; how renders/manifests/hashes work.
9. **v1 scope and acceptance loop** — minimum iteration loop, self-testing pieces/evaluation suite, stems, exports (WAV/FLAC/MIDI), UI out of scope.
10. **Clean-room boundary** — whether implementation specs are rewritten source-blind before build; how research provenance is recorded.
