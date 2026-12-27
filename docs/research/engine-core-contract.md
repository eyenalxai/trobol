# Engine Core Contract — Language-Agnostic Specification (Decision-Ready Proposal)

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27  
**Status:** Proposed specification for design review; normative recommendations only, not an implemented contract or a decision to adopt a language/runtime.  
**Scope:** Implementation-language-independent contracts for the engine core: typed graph and scopes, composition, node registry, modulation, smoothing, safety, voices, transport/time, online/offline parity, latency/tail, hot swap, seeds, render manifests/cache keys, validation taxonomy, and determinism tiers. Out of scope: authoring syntax/grammar, DSP algorithm choices, storage/write protocols, GUI, codecs, and measured performance budgets.  
**Normative keywords:** MUST, MUST NOT, SHOULD, SHOULD NOT, MAY follow RFC 2119/8174. Defaults are normative for this proposal unless a document overrides them explicitly and records the override in the render manifest.

---

## 1. Typed Graph Model

### 1.1 Document and stable identity

- A **graph document** is a versioned, canonical collection of node instances, typed ports, edges (audio, control, modulation), scope containers, macros, transport maps, and a seed plan. It MUST be identity-hashed from its canonical form; runtime objects, pointers, and iteration order MUST NOT affect identity.
- Every **node instance** MUST have a stable string `id`, unique within its document, plus `typeId`, exact `typeVersion`, `scopePath`, parameter values, and port bindings. IDs MUST be stable across edits that preserve semantic identity; generated IDs MUST derive deterministically from source path/role, never from random values or creation order of unrelated elements.
- Edges and modulation routes MUST reference `(nodeId, portName)` or `(routeId)`, never positional slot indices or hash-map order. Renaming a node/port is a breaking change for all references and MUST be reported by validation.
- Scope containers are stable-ID nodes in the same namespace (or a disjoint validated namespace); ambiguous references MUST be rejected.

### 1.2 Ports and channel layouts

- Ports are directional and typed. Minimum kinds: `audio` (sample stream, channel layout), `control` (scalar stream with declared unit/domain and rate), and `event` (discrete timestamped message; MAY be used for note/gate/automation ingress). A separate `trigger`/`gate` role MAY be modeled as a control port with a declared domain.
- Audio ports MUST declare a channel layout: `mono` (1), `stereo` (2), fixed `N`, or a declared flexible layout with minimum/maximum channels. Layout compatibility MUST be checked at compile time; implicit channel-count conversion MUST NOT occur. Any up/downmix MUST be an explicit node with declared law (e.g., equal-power mono pan, stereo balance), latency, and gain behavior.
- Control ports MUST declare `rate` (`sample` or `block`), unit, domain, and default. A block-rate target MUST NOT silently consume a sample-rate source; either the schema declares deterministic sample→block reduction/interpolation, or validation rejects the route.
- Fan-out is allowed. Audio fan-in sums inputs in a deterministic order: declared input order, then stable node/port ID as tie-break. Control fan-in MUST be declared by the target node (summing is not assumed). Optional/variadic ports MUST declare minimum/maximum arity.
- Sidechain/key inputs and analysis/metadata outputs MUST be named ports with the same typing rules; they MUST NOT be hidden parameter conventions.

### 1.3 Scopes and scoping rules

Required scopes:

| Scope | Lifetime/state | Receives | Routes to | Legal content |
|---|---|---|---|---|
| `voice` | Per-note instance from a preallocated pool; state reset at note start; reclaim after tail | Note/expression events and per-voice modulation | Owning `track` sum only | Per-voice oscillators, envelopes, filters, drive, formants, LFOs |
| `track` | Persistent across notes | Scheduled events/automation; summed voice output | A `bus` or `master`; sends to `sendReturn` | Merge/sum node, voice template(s), inserts, mixer gain/pan, pre/post-fader send taps |
| `bus` | Persistent summing container | Child tracks/buses and explicit returns | Parent `bus` or `master`; sends to `sendReturn` | Summing, inserts, group dynamics/EQ |
| `sendReturn` | Persistent; owns tail state | Audio only via explicit send edges (and declared feedback paths) | A `bus` or `master` | Reverb/delay/parallel-compression returns, return gain/pan/mute |
| `master` | Persistent; final stage | Top-level buses/tracks/returns | Render/device output tap only | Final EQ, limiter, loudness/true-peak meter/tap |

Rules:

1. Every node instance MUST belong to exactly one scope and be instantiated at that scope's lifetime. A voice template is a prototype; each allocated voice is a separate instance with private state and seed derivation.
2. Events (notes, gates, automation triggers) MUST enter through `track` or `voice` ingress only; sending note events directly to `bus`, `sendReturn`, or `master` MUST be rejected.
3. Cross-scope edges are limited to: voice→owning track sum; track/bus→bus/master; track/bus/return→sendReturn send; sendReturn→bus/master; and explicit schema-declared read/key ports targeting a named bus/return. Any other cross-scope edge MUST be rejected.
4. Voice-scope modulation sources (note, velocity, gate, key tracking, MPE expression) MUST affect only the same voice instance. They MUST NOT target track/bus/return/master parameters. Track/transport/macro sources MAY target descendant voice instances only as declared broadcast modulation; they MUST NOT be captured per-instance in a way that changes result with voice allocation order.
5. Shared stateful effects MUST be explicit nodes in track/bus/sendReturn scope. Two events MUST NOT silently overwrite each other's parameters; parameter ownership is resolved to node IDs and scope macros.
6. Mixer controls (mute/solo/bypass) operate at their declared scope. Bypass MUST lower to a defined crossfade path with latency matching the active path, not to ad hoc dry addition on filters.

---

## 2. Composition Constructs

Authoring constructs MAY be textual or programmatic, but MUST lower deterministically to the typed graph. Minimum constructors:

- **Serial**: connect source output to destination input with matching kind/layout. Chain latency is the sum of node latencies plus any declared compensation delays.
- **Parallel**: copy/fan out an input to N branches and sum outputs with declared gains and mix law (linear or equal-power, default linear unity). Branch input/output layouts MUST match the merge. Merge order MUST be the declared branch order (or stable ID order), and shorter-latency branches MUST receive PDC delay before summing.
- **Split / merge**: `channelSplit` partitions one N-channel signal into exhaustive, disjoint named layouts; `channelMerge` combines K signals into one declared layout. `bandSplit`/`bandMerge` MUST declare crossover topology, slope, phase response, and latency; the reconstructed sum MUST be latency-aligned. Invalid arity or overlapping/missing channels MUST error.
- **Dry/wet and bypass**: lower to parallel branches with declared crossfade law; dry and wet paths MUST be latency-equalized. Time-based and nonlinear effects MAY expose mix; linear filters/EQ SHOULD use true bypass crossfade rather than dry+wet sum.
- **Feedback**: implicit cycles MUST NOT be inferred from evaluation order, node order, or "previous block" behavior. Audio or control feedback MUST be expressed by an explicit feedback construct or edge carrying both:
  1. an **explicit delay** with minimum delay ≥ 1 sample (or a node whose schema declares intrinsic minimum loop delay ≥ 1 sample), and
  2. a **safety guard**: a bounded saturator/limiter inside the loop, or a compile-time-proven linear loop-gain bound with positive margin plus DC blocking/damping.
- The compiler MUST detect cycles over audio, control, modulation, and send edges. A cycle with no explicit delay MUST fail with `E_ZERO_DELAY_CYCLE`; a delayed cycle without a guard MUST fail with `E_FEEDBACK_UNGUARDED`; delay < 1 sample MUST fail (or clamp only if schema explicitly declares a minimum and reports it). Node-internal algebraic zero-delay feedback (e.g., TPT/ZDF filter solved internally) is legal only when the node schema declares it as internal state and exposes no external zero-delay graph cycle.
- Feedback delay MUST be specified in samples or in continuous-time/musical units resolved at compile time with a documented rounding rule; it MUST NOT depend on block size. Loop gain MUST be validated across the declared frequency range where linear, and user feedback parameter maxima MUST be clamped/rejected per §6.
- Deterministic evaluation order is a topological order of the reduced graph with feedback components isolated; within a feedback component, the declared delay/state order defines per-sample evaluation. Summation and tie order MUST be stable and part of the compiled schedule.

---

## 3. Node Schema Registry — Minimal Fields

Every node type/version MUST publish a machine-readable schema. Missing required fields MUST fail registry validation. Minimum fields:

| Field | Requirement |
|---|---|
| `typeId`, `typeVersion` | Stable namespaced type name and SemVer version; incompatible changes bump major. Registry snapshot/build ID is pinned in manifests. |
| `summary`, `category` | Human/agent-readable description and classification. |
| `ports` | Inputs/outputs: name, kind (`audio`/`control`/`event`), channel layout (audio) or unit/domain/rate (control), optional/variadic arity, sidechain/key flag, direction. |
| `params` | For each: stable name, value type (float/int/bool/enum/rational/string as needed), unit (Hz, cents, semitones, ms/s, beats/cycles, dB, linear gain, ratio, linear Q or explicit Q unit, octaves, percent, samples), domain `[min,max]` or allowed enum set, default, value curve (linear/log/exp/power/stepped), `modulatable`, modulation domain/units and depth semantics, clamp/smoothing class. Unknown params MUST be errors. |
| `latency` | Formula/function of sample rate and params returning integer samples ≥ 0; declare whether parameter changes alter latency. |
| `tail` | `none`, bounded formula in seconds, or declared decay-to-threshold bound with a finite maximum; required for offline length and voice reclamation. |
| `cost` | Estimate of CPU per instance/sample (or relative tier), memory bytes (state/delay), and scaling with channels/voices/quality; used for warnings/budgets, not billing. |
| `safety` | Domain guards, feedback/loop limits, required DC blocking, non-finite behavior, oversampling/anti-alias mode, max channels, whether self-oscillation is explicit/bounded. |
| `scope` | Legal scopes (`voice`, `track`, `bus`, `sendReturn`, `master`) and any key/sidechain requirements. |
| `provenance` | Algorithm/paper/source citation, SPDX license identifier(s) and attribution, clean-room/provenance status, whether the node is `sampleFree` (see policy flags). |
| `examples` | At least one valid parameter/connection example and, where useful, an invalid example with expected diagnostic. |

Schemas MUST also declare `deterministic`/seed requirements (e.g., noise requiring a seed purpose), discrete enum semantics, invalid parameter combinations, and structured error codes for semantic misuse. Defaults MUST be resolved before graph hashing and recorded as effective values in the render manifest. Registry entries with sample-bearing assets or unpinned external inputs MUST set a policy flag that strict sample-free profiles reject.

---

## 4. Modulation Matrix and Domains

- A **modulation source** is a typed output port or scope source with declared rate, polarity (unipolar/bipolar), range, and domain. Minimum sources: LFO (periodic, random/S&H, smooth random; free/synced/retrigger modes; phase offset), envelope (ADSR/AD/ASR with curve per segment), envelope follower (key input, peak/RMS, attack/release), voice expression (key, velocity, gate, MPE pitch/pressure/timbre), scope macro, automation lane, and seeded random.
- A **route** MUST contain: stable `routeId`, source reference, destination `(nodeId, paramId)`, depth (in destination modulation-domain units), bias/offset, source shaping/curve/polarity, unit mode, and enable state. Targets MUST be stable IDs/ports; index-based or "previous parameter" implicit targets MUST NOT be used.
- Combination law MUST be explicit and deterministic. Mandatory default: evaluate each contribution `c_i = depth_i * shape(source_i) + bias_i` in the destination's declared modulation domain, sum in stable route order, then clamp once to the parameter domain: `effective = clamp(base + Σ c_i, min, max)`. Base value changes are smoothed per §5; audio-rate modulation is summed per sample and MUST NOT be flattened by a slow global smoother after summation. If a node supports multiplicative/nonlinear routing, the schema MUST declare the law and evaluation order.
- Every modulatable parameter MUST declare a modulation domain and depth unit. Required conventions: frequency/cutoff/formant centres use log-frequency domain (octaves or semitones); gain levels use dB (or declared linear); pan uses angle; time/delay constants use seconds (or explicitly declared logarithmic mode); mix/width/Q/resonance/feedback use their typed linear/decibel domain. Tempo-synced symbolic values are rational and MUST NOT be continuously modulated unless the node declares a specific tape/sync mode.
- Discrete/enum parameters MUST NOT accept continuous modulation; a route MUST fail with `E_MOD_DISCRETE`. Continuous morphing across modes MUST be modeled by declared crossfade/morph ports.
- Scoping: routes flow within a scope or from an ancestor scope to a descendant scope with declared broadcast semantics. Routes MUST NOT flow from a voice into an ancestor scope (use an explicit output port/analysis tap instead). Voice-only expression sources MUST NOT target non-voice scopes.
- Multiple routes to one destination are allowed and MUST be summed in a deterministic order (declaration order in canonical graph, else route ID). Compile-time validation SHOULD warn when maximum possible sum can saturate the clamp or when a route is unreachable/disabled. Macros are named sources with declared range/curve/unit and fan out through ordinary routes; they are persisted/automated like parameters.

---

## 5. Parameter Smoothing Defaults

Smoothing MUST be deterministic in sample time and sample-rate aware; it MUST initialize from the effective value at render start (fresh offline render starts at base, not inherited live state). Defaults are time constants or ramp durations; exact shape (one-pole vs linear ramp) MUST be published in the schema.

| Parameter class | Default | Allowed/notes |
|---|---|---|
| Gain, mix, wet/dry, width | 10 ms one-pole or linear ramp | 0–100 ms configurable; smooth pan angle (not independent L/R gains) for equal-power law |
| Pan | 10 ms on angle parameter | Recompute gains per sample from smoothed angle |
| Filter frequency/cutoff, Q, coefficients | 10 ms in log-frequency domain (Q in declared log/linear domain); TPT/ZDF per-sample update or coefficient interpolation | Avoid fast modulation of direct-form RBJ biquads; nonlinear stages use oversampling/ADAA as schema declares |
| Delay time | 30 ms crossfade between read pointers | 10–50 ms default range; optional explicit tape-style glide mode; no raw pointer jump |
| Feedback/resonance/self-oscillation controls | 15 ms, plus bounded slope and safety clamp/saturator | Must not jump across instability boundary; self-oscillation only explicit/bounded |
| Discrete/enum/mode changes | No numeric interpolation | Crossfade old/new processing paths (default 10 ms, 5–20 ms) or apply at note/event boundary; reset state deterministically |
| Note on/off and choke/steal | 1–5 ms declick at note edges; steal/choke fade 10 ms default (5–20 ms) | Envelopes start/end at zero or declick; no hard state reset at non-zero output |
| Modulation source/route slew | 0 by default; optional per-source slew where declared | Do not apply slow smoothing to audio-rate modulation after summation; smooth at source or interpolate coefficients inside the node |

Smoothing class, time, and curve are part of the node schema and compiled/live state; overrides and initial-state behavior MUST be recorded in the render profile/manifest.

---

## 6. Safety Primitives

These primitives MUST be implemented once and applied at engine boundaries, not only at the master output:

1. **Finite validation**: all parameters MUST be finite and in-domain at compile/runtime ingress (`E_PARAM_NONFINITE`, `E_PARAM_OUT_OF_RANGE`). Node inputs, state, and outputs MUST be checked for NaN/±Inf. On non-finite internal state/output, the engine MUST reset that node's state, substitute silence/zero for that node, emit a rate-limited structured diagnostic, and continue without poisoning other scopes. Clamping a NaN is not valid.
2. **Domain clamps**: parameters MUST be clamped to declared domains after modulation and smoothing, before use; compile-time validation rejects static out-of-range values. Mathematical domains (`log`/`pow`/division/`tan` near Nyquist, filter cutoff) MUST be guarded; cutoff/frequency bounds MUST stay below Nyquist with a declared margin; delay lengths MUST stay within allocated buffers.
3. **DC blocking**: nodes that are asymmetric or nonlinear MUST incorporate or require a DC blocker after the stage, and delay/comb/FDN feedback loops and dynamics detectors MUST include DC blocking in-loop. Default one-pole blocker `y[n] = x[n] - x[n-1] + R*y[n-1]` with `R = exp(-2π·f_c/fs)`, default `f_c = 10 Hz` (configurable 5–20 Hz), `0 < R < 1`; its low-frequency tail MUST be accounted for in node tail.
4. **Denormals**: render threads MUST use FTZ/DAZ where available, plus portable state snap-to-zero below a declared threshold (suggest `1e-20` for float32 state, `1e-30` for float64) in recursive/tail states. The math/denormal mode MUST be recorded in the render profile; denormal handling MUST NOT be relied on to fix NaN/Inf.
5. **Feedback margin**: any user-configurable feedback parameter MUST be range-limited below unity with margin; default schema maximum `0.98` linear loop gain (hard ceiling `0.99`; loop gain margin at least `0.01`). User feedback loops MUST contain a saturator/limiter or validated gain bound, damping, and DC block. Statically provable linear loops MUST verify loop magnitude `< 1` at all frequencies; nonlinear/self-oscillating loops MUST bound output and expose reset/silence behavior.
6. **Headroom/limiting**: internal buses use float headroom; the master scope SHOULD include a true-peak-aware limiter with declared latency and configurable ceiling (delivery default `-1 dBTP` only as policy, not a standard loudness target). Loudness/true-peak metering SHOULD be available on master and stems.
7. **State transitions**: parameter/enum/topology changes that can click MUST fade/crossfade or defer to an event boundary before resetting state. No abrupt reset of audible voice/filter/delay state.

---

## 7. Voices: Allocation, Stealing, Choke Groups, Release Tails, MPE

- A **voice** is a runtime instance of a voice-scope template owned by a track, allocated from a preallocated pool. It carries: unique voice slot, stable note/event key, channel/zone, note/pitch (fractional semitones), velocity, gate state, start frame, age, phase (`active`, `releasing`, `stealing/fading`, `idle`), per-note expression, and derived seed key. Allocation/reclamation MUST NOT allocate memory on the render thread.
- **Allocation**: note-on MUST select (a) an idle voice, else (b) a releasing voice using deterministic policy, else (c) steal per deterministic priority. Policy MUST be configured in the render profile and recorded; default order: oldest releasing voice → oldest unprotected active voice with lowest priority (protect flags for designated parts/stems) → oldest active voice. Ties MUST break by (start frame, voice slot index, event key). Voice availability/count and steal counts MUST be observable/diagnostic.
- **Stealing**: a stolen voice MUST fade its old contribution over `stealFade` (default 10 ms, 5–20 ms allowed) while the new note's scheduled onset frame is preserved; the old state MUST be cleared only after the fade and MUST NOT leak into the new voice. If no fade budget is possible, the engine MUST report `W_VOICE_STEAL` and apply the defined fallback policy; silent corruption/clicks are not acceptable.
- **Choke groups**: instruments/tracks MAY declare a choke group key and choke mode (`exclusive` default). On a new trigger in the group, existing voices in that group MUST enter fast release/fade (default 10 ms, 5–15 ms) at the triggering sample; the newest trigger wins, ties by event order/key. Choke behavior MUST be deterministic and independent of block boundaries.
- **Release tails**: note-off enters release; a voice remains active until all envelopes and declared node tails fall below the silence threshold or the declared maximum tail expires, then becomes reclaimable. Reclaim MUST occur only after the fade/decay completes. Tail limits are schema-declared and finite; offline render uses the same reclamation policy.
- **MPE-like expression**: voices SHOULD accept per-note pitch bend (14-bit mapping to semitones with configurable zone range; MPE defaults ±48 semitones member, ±2 manager per MPE v1.1), channel pressure, CC74/timbre, and optional aftertouch. Per-note controllers affect only the matching voice; repeated notes MUST carry distinct stable event keys. Expression values are stored once per voice/event (not re-derived from gain) and smoothed on the order of 1–5 ms where routed to audio parameters. Note-off matching uses channel/zone + note ID/event instance; voice reset at note-on is deterministic and resets per-voice state and derived random stream.

---

## 8. Transport, Time, Tempo/Meter Maps, Performance Layer, Hot Swap

### 8.1 Time domains

1. **Musical time**: exact rational **beats** (quarter-note beats) from a defined origin. Tempo and meter maps use exact rational positions; floating-point accumulation MUST NOT determine musical positions.
2. **Cycle coordinate**: exact rational `cycle = beat / cycleLengthBeats`, with `cycleLengthBeats` an explicit piece-level/pattern mapping (default 4 quarter notes). Cycles are for pattern evaluation and MUST NOT implicitly track meter changes; authors may align `cycleLengthBeats` to a bar or keep it fixed for polymeter.
3. **Seconds**: derived from the tempo map. **Sample frames**: canonical render time is an unsigned integer sample counter at the session sample rate. Conversion MUST compute exact rational seconds first, then round once at the frame boundary with a declared rule (suggest round-half-up for non-negative positions: `frame = floor(seconds·fs + 1/2)`); negative times are rejected or explicitly handled by pre-roll policy.
4. **Tempo map**: ordered segments covering the timeline with rational start beats and tempo (rational beats/second or quarter-note BPM with explicit unit). Piecewise-constant tempo is mandatory; linear-in-beats ramp segments MAY be supported with a closed-form integral and exact rational breakpoints; unknown curve types MUST be rejected. Tempo changes MUST NOT re-anchor from wall-clock tick timing. A tempo change while sounding MAY follow a declared policy (new echoes only, tape glide, or crossfade); it MUST be deterministic and recorded.
5. **Meter map**: ordered segments of rational start beat, time signature (numerator/denominator), optional beat grouping (e.g., 7/8 = 2+2+3), bar origin/anacrusis. Groupings MUST sum consistently; segment boundaries MUST align to valid bar/beat positions. Meter drives bars/beats/UI/arrangement; it does not silently rescale beat durations.
6. **Swing and humanization**: a separate deterministic performance layer applied after written symbolic time and before frame conversion. Swing is declared by grid/subdivision and rational ratio (e.g., 2:1), optionally a function of tempo with recorded parameters; humanization is seeded offset/loudness deviation with declared units (beats or ms), distribution, range, and seed purpose. Written event identity/seed key is derived from the pre-performance (written) position, so enabling humanization or changing unrelated performance settings MUST NOT reshuffle other events' random keys. Ordering is: written position → swing → systematic offsets → humanization → tempo map → frame rounding; offsets in ms apply after seconds conversion. Ties at the same frame break by (written onset, track declaration order, voice index, event key).

### 8.2 Sample-clock transport state

- The transport is driven by the render sample clock. Live lookahead wake-ups MUST only enqueue events with target frames; callback arrival time MUST NOT define onset time. The engine MUST support: `Stopped`, `Playing`, `Paused`, and a monotonic `transportEpoch` incremented on seek, loop wrap, stop/start, and graph/tempo revision.
- **Play/Pause/Stop**: Pause freezes musical position and frame, cancels undispatched lookahead events, and fades sounding voices (default 10 ms) unless `holdTails` is explicitly selected; resume continues from the exact frozen position. Stop fades voices and returns to the configured start position. Stop/reset MUST NOT advance position through stale wall-clock phases.
- **Seek**: sets musical position/frame to an exact or quantized target (grid options: sample, beat, bar, cycle). Effective position after rounding MUST be reported. Events queued under an older `transportEpoch` MUST be discarded; already-sounding voices follow the declared fade/hold policy.
- **Loop**: region `[start, end)` in exact musical positions; wrap occurs at the rounded frame boundary without a gap/overlap. Loop passes reuse the same musical seed keys by default (identical audio unless a seed plan explicitly includes loop iteration). Events crossing the loop boundary are clipped/released at the boundary as declared (default: cut note duration at loop end with normal release).
- **Late policy**: an event is late when its target frame precedes the current render frame. Per-session/track policy MUST be declared: `drop` (default: do not sound, emit `W_LATE_EVENT` and increment counters), `immediate` (sound at current frame, mark late), or `nextGrid` (quantize to declared next beat/cycle). Offline rendering MUST process every in-range event at its exact frame and has no late-drop concept; events before the render start are excluded unless pre-roll is requested and recorded.
- **Hot graph swap**: graphs are compiled, validated, and preallocated off the render path. Swap MUST be atomic at a declared boundary: `immediate` (next internal block boundary, with crossfade), `nextBeat`, `nextBar`, or `nextCycle` (default `nextCycle`). Transport position, tempo/meter maps (unless part of the new revision), and epoch continuity are preserved. On swap, stateful nodes MAY preserve state only for matching `(scope, id, type+version, topology)` and compatible latency as declared; otherwise old voices/paths fade over the crossfade window (default 10–20 ms) and new instances start from declared initial state. Events already sounding may finish release tails tagged to the old graph unless hard-cut is requested. A failed validation/swap MUST leave the previous graph running unchanged (`E_GRAPH_SWAP_REJECTED`). Swap revision and graph hash MUST be observable/logged.

---

## 9. Offline/Online Parity, PDC, Latency, and Tail Rules

- **One engine, two drivers**: offline and realtime MUST execute the same compiled graph, DSP kernels, parameter semantics, smoothing math, voice policy, seed derivation, and event planner. Only the driver, I/O, and quality/render profile may differ. Offline MUST run fresh (reset caches, voice pools, RNG, smoothers, defaults, external inputs) and MUST NOT depend on wall time, device callbacks, async asset loads, or prior sessions.
- **Block invariance**: output MUST be invariant to outer device callback size/chunking for the same total frame range, initial state, and profile. Events MUST be applied at their exact sample offset inside the processing block (or via fixed internal scheduling with carried state). Rendering `[0,N)` as one call vs many fixed-size calls MUST be bit-identical within the pinned render tier. Offline chunking MUST NOT change tails, RNG, or voice stealing.
- **Parity diagnostics**: any node/feature unsupported offline or online MUST fail validation or be flagged; live-only measurement/UI taps MUST NOT alter audio. Preview/draft quality profiles are allowed only as explicitly named profiles with separate cache keys; they MUST NOT masquerade as identical renders.
- **Latency/PDC**: node schemas declare latency in samples at the render sample rate/profile (including oversampling, lookahead, FFT, slope/phase filters). The compiler MUST compute per-path latency from ingress to every merge/send/master tap. At every merge (parallel, split/merge, bus sum, dry/wet, send/return), shorter paths MUST be delayed to the maximum path latency; tempo-synced modulation and sidechain/key paths MUST be aligned with their reference path unless deliberate lookahead is declared. Compensation MUST NOT add delay inside a feedback loop beyond the declared loop delay. Total latency, per-node/per-path latency, and PDC delays MUST be reported in the compiled graph manifest.
- **Offline alignment**: offline master output MUST be trimmed by the declared total master-path latency so output frame 0 corresponds to transport frame 0; the untrimmed total latency and trim amount MUST be recorded. Realtime output retains device latency and MUST report it from engine + device measurement, not a hard-coded offset. Parameter changes that alter latency MUST trigger recompile/PDC and crossfaded transition or a recorded latency change.
- **Tail policy**: render requests MUST specify range `[start, end)` plus tail policy: `none`, `fixed(seconds)`, `auto` (voice releases + longest declared node/feedback tail, optionally until silence threshold with a finite max), or `untilSilence(threshold, maxSeconds)`. The effective frame count, tail bound, silence threshold, and whether output was truncated at max MUST be recorded in the manifest. Tails MUST NOT be silently cut at the musical end; if a caller requests `none` or a short cap, the truncation MUST be explicit. Stems MUST share timeline origin, length, and tail policy with the master unless declared otherwise.

---

## 10. Seed Derivation

- There MUST be no shared sequential global RNG across nodes, voices, events, or render passes. Every stochastic decision derives from a declared root seed (hex/bytes, ≥128-bit; 256-bit recommended) via a versioned, domain-separated hash key derivation, then a declared deterministic PRNG/stream.
- **Derivation shape**: `key = KDF(seed, domainTag, structuredFields...)` where fields are length-prefixed and type-tagged (UTF-8 strings, unsigned integers including rational numerator/denominator, explicit version tags), concatenation is unambiguous, and hashing uses a pinned algorithm (e.g., SHA-256 per FIPS 180-4). Domain tags MUST separate purposes such as `pattern/random`, `voice/phase`, `noise/source`, `lfo/random`, `humanize/timing`, `velocity/humanize`, `dither`, `reverb/ir`. Algorithm ID, derivation version, and PRNG ID are part of render identity; changing any bumps keys and manifests.
- **Stable event keys**: event identity MUST derive from stable score/graph identity and written musical position — e.g., `(pieceId, section/clip/track stable ID, node/pattern stable ID, exact rational written onset, occurrence index at that onset, note/voice index within chord, purpose)` — NOT array index, parse order, insertion order of unrelated events, query-window boundaries, sample rate, loop pass (unless explicitly included), or absolute performance time.
- **Stream usage**: per-voice streams initialize from `derive(seed, "voice/v1", eventKey, trackId, voiceSlot, purpose)` at voice start; per-sample noise consumes `(counter | sampleOffset)` deterministically, independent of block size and caching. No global noise/reverb buffers cached solely by type; generated wavetables/IRs use recipe/parameters + domain-separated seed and are content-hashed. Two identical voices/events MUST NOT correlate unless the score explicitly omits distinguishing identity or requests sharing.

---

## 11. Render Manifest and Content-Addressed Cache Keys

All hashes are lowercase hex SHA-256 unless versioned otherwise; canonical manifest JSON MUST use RFC 8785 JCS with I-JSON restrictions, reject NaN/Inf, and omit wall-clock time, hostname, and user paths from identity fields.

**Render manifest (minimum):**

- `manifestVersion`, `renderId`, `inputHash` (content hash of canonical manifest identity subset), `graphHash`.
- Source inputs: score/source bytes hash, parser/compiler/DSL semantics versions, imported library hashes, node registry snapshot/build ID, asset hashes or procedural recipe hashes.
- Engine identity: engine/renderer name/version/build hash, math mode/precision, SIMD/threading policy, denormal/FTZ-DAZ policy, internal render sample rate/quality profile, oversampling factors.
- Seed plan: root seed, derivation/hash/PRNG algorithm IDs and versions, humanization/random settings.
- Effective transport/maps: tempo map, meter map, cycle length, swing/humanization, render range `[start,end)`, tail policy/effective frame count, loop/seek behavior if relevant.
- Render profile: output sample rate, channel layout, bit depth/format for deliverables, polyphony/voice pool and stealing policy, chunk/block rules if observable.
- Outputs: list of artifacts with role (`master`, `stem`, `preview`, `analysis`), format, byte size, channel layout, sample rate, bit depth, output SHA-256; stem scope/routing declarations; measured loudness/true-peak/peak/RMS/DC/clipping per analyzer version/config.
- Any deviations/truncation/overrides and quality warnings; no identity-affecting field may be implicit.

**Cache layers and keys (each cache entry is an immutable action-key → output-hash map; cache is disposable and rebuildable):**

| Layer | Key inputs |
|---|---|
| Parse | source hash + grammar/parser version + resolver version |
| Compiled graph/schedule | AST hash + registry definitions/snapshot hash used + compiler version + resolved defaults + params + seed plan + transport maps + PDC/latency plan |
| Event log | compiled graph key + query range + event/planner semantics version (must be sample-rate independent) |
| Stem render | event/graph key + stem scope + node/library/registry hashes + seed derivation + engine/build/math mode + render profile (rate, channels, quality, oversampling, polyphony/stealing) + tail policy + routing/shared-bus/sidechain dependencies |
| Mix/master | all contributing stem hashes (or full mix subgraph key) + master chain/settings + render profile + tail policy + engine |
| Delivery encode | master output hash + encoder build/options + tags + loudness-normalization target/limiter version; separate from master |
| Preview | preview range/profile + event log key + engine; separate namespace, never pollutes master cache |
| Analysis | artifact hash + analyzer version + analyzer config |

Shared buses, sends, and sidechains MUST be explicit dependencies of any stem/mix key. Changing any key component MUST miss the cache; hex prefix/alias resolution MUST verify full hash. Cache entries and renders live outside canonical version control; manifest/render IDs are content identity, not history.

---

## 12. Validation Error Taxonomy

Validation MUST be strict by default (agent-authored patches), deterministic in ordering, and return structured issues with stable `code`, `severity` (`error`/`warning`), `path` (graph/scope/node/port/param), `message`, `expected`/`actual`, and optional repair `hint`. Minimum categories:

- **Document/schema**: `E_PARSE_*`, `E_SCHEMA_VERSION_UNSUPPORTED`, `E_UNKNOWN_NODE_TYPE`, `E_UNKNOWN_NODE_VERSION`, `E_DUPLICATE_ID`, `E_INVALID_ID`, `E_UNKNOWN_PARAM`, `E_UNKNOWN_FIELD` (strict mode; warnings only if explicitly allowed).
- **Ports/types/units**: `E_PORT_MISSING`, `E_PORT_ARITY`, `E_PORT_KIND_MISMATCH`, `E_CHANNEL_LAYOUT_MISMATCH`, `E_UNIT_MISMATCH`, `E_CONTROL_RATE_MISMATCH`, `E_COMBINATION_UNSUPPORTED`.
- **Domain/range**: `E_PARAM_OUT_OF_RANGE`, `E_PARAM_NONFINITE`, `E_ENUM_INVALID`, `E_SAMPLE_RATE_DOMAIN` (e.g., cutoff ≥ Nyquist margin), `E_UNIT_CONVERSION_UNDEFINED`.
- **Scope/graph**: `E_SCOPE_ILLEGAL`, `E_CROSS_SCOPE_EDGE`, `E_UNKNOWN_REFERENCE`, `E_SEND_TARGET_INVALID`, `E_EVENT_TARGET_INVALID`, `E_SCOPE_OWNERSHIP`.
- **Feedback/composition**: `E_ZERO_DELAY_CYCLE`, `E_FEEDBACK_UNGUARDED`, `E_FEEDBACK_DELAY_TOO_SMALL`, `E_FEEDBACK_GAIN_UNSAFE`, `E_SPLIT_OVERLAP`, `E_MERGE_ARITY`.
- **Modulation**: `E_MOD_DISCRETE`, `E_MOD_DOMAIN_MISMATCH`, `E_MOD_SCOPE_ILLEGAL`, `E_MOD_RATE_UNSUPPORTED`, `E_MOD_TARGET_UNKNOWN`.
- **Latency/resources**: `E_LATENCY_UNRESOLVED`, `E_PDC_UNSATISFIED`, `E_TAIL_UNBOUNDED`, `E_RESOURCE_BUDGET_EXCEEDED` (error or warning by profile), `W_EXPENSIVE_GRAPH`, `W_UNBOUNDED_TAIL`.
- **Determinism/sample-free policy**: `E_NONDETERMINISTIC_NODE`, `E_UNSEEDED_RANDOM`, `E_SAMPLE_BEARING_NODE` (in strict sample-free profile), `E_UNPINNED_ASSET`.
- **Transport**: `E_INVALID_TEMPO_SEGMENT`, `E_INVALID_METER_SEGMENT`, `E_METER_GROUPING_MISMATCH`, `E_LOOP_RANGE_INVALID`, `E_SEEK_OUT_OF_RANGE`, `E_TEMPO_MAP_DISCONTINUITY` when not representable.
- **Runtime/swap**: `E_GRAPH_SWAP_REJECTED`, `E_RUNTIME_NONFINITE` (diagnostic + state reset), `E_RUNTIME_DOMAIN`, `W_LATE_EVENT`, `W_VOICE_STEAL`, `W_OUTPUT_LIMITER_ACTIVE`.

Unknown node/param/enum, wrong units, zero-delay cycles, illegal scopes, discrete modulation, and sample-free violations MUST be errors. Warnings MAY allow rendering only when the effective warning state is recorded in the manifest.

---

## 13. Determinism Tiers

Every determinism claim MUST name its tier:

- **Tier 1 — Score determinism**: same canonical score/graph + resolved libraries/registry + seed plan + semantics/compiler version produces the same ordered symbolic event log (exact rational onset/duration, payloads, stable event keys) on any platform, independent of sample rate, device, chunking, and wall clock. Verified by event-log hash and golden event assertions.
- **Tier 2 — Pinned-renderer determinism**: same Tier-1 inputs + pinned renderer build + render profile + math/denormal/threading policy + fresh process produces bit-identical PCM on the tested platform/build, including block-size/chunk invariance and repeated renders. RNG, DSP state, smoothing, voice policy, and tail are fully specified.
- **Tier 3 — Cross-platform bit-exact (optional strict tier)**: guaranteed only for a pinned reference renderer container/build with controlled CPU/math/SIMD/threading policy and deterministic transcendental approximations; otherwise cross-platform renders guarantee event equality plus documented audio tolerance (e.g., refactor with no math change: bit-exact; calculation-preserving change: RMS difference ≤ −70 dB relative and true-peak rise ≤ 0.01 dB; deliberate sound changes excluded). SIMD/parallel reduction order and `libm` variance MUST be addressed explicitly before claiming Tier 3.
- Live playback is not required to be bit-exact: it is judged on event plan + measured lateness + device latency reporting. Offline is the canonical reproducible path.

---

## 14. Illustrative Graph/Patch Sketch (non-normative, not a spec lock)

```json
{
  "format": "engine-graph-proposal",
  "formatVersion": 1,
  "cycleLengthBeats": [4, 1],
  "rootSeed": "sha256:...",
  "transport": { "tempoMap": [{ "beat": [0, 1], "qpm": [120, 1] }], "meterMap": [{ "beat": [0, 1], "time": "4/4" }] },
  "scopes": {
    "master": { "id": "master", "nodes": ["lim"] },
    "track.bass": { "id": "track.bass", "output": "master", "voiceTemplate": "sub",
      "sends": [{ "to": "return.room", "tap": "post", "gainDb": -12 }] },
    "return.room": { "id": "return.room", "output": "master", "tail": "auto" },
    "voice.sub": { "id": "voice.sub", "nodes": ["osc", "flt", "env"] }
  },
  "nodes": [
    { "id": "osc", "type": "oscillator/saw", "version": "1.0.0", "scope": "voice.sub", "ports": { "out": "mono" } },
    { "id": "flt", "type": "filter/svf", "version": "1.0.0", "scope": "voice.sub",
      "params": { "cutoff": { "value": 800, "unit": "Hz" }, "q": { "value": 2, "unit": "linearQ" } } },
    { "id": "env", "type": "envelope/adsr", "version": "1.0.0", "scope": "voice.sub",
      "params": { "attack": "2ms", "decay": "180ms", "sustain": "0.4", "release": "120ms" } },
    { "id": "lim", "type": "dynamics/truePeakLimiter", "version": "1.0.0", "scope": "master",
      "params": { "ceilingDb": -1, "lookahead": "2ms" } }
  ],
  "edges": [
    { "from": "osc.out", "to": "flt.in" },
    { "from": "flt.out", "to": "env.audioIn" },
    { "from": "env.out", "to": "track.bass.sum" },
    { "from": "return.room.out", "to": "master.sum" }
  ],
  "modulation": [
    { "id": "m1", "source": "voice.keytrack", "destination": "flt.cutoff", "depth": 1, "unit": "octave" }
  ]
}
```

---

## 15. Evidence and Primary Citations

- **Web Audio graph/cycles/latency/errors**: W3C *Web Audio API 1.1* (WD 2026-09-22), https://www.w3.org/TR/webaudio-1.1/ — §1.1.6 (no introspection/serialization), §1.6.3 (NaN/default handling), §1.13.2/§1.13.5 (Q units, automation instability warning), §1.18.2 & §2.6 (cycles need DelayNode; cycle-breaker semantics), §4 & §6.3.3 (channel mixing and equal-power pan), §7.1/§7.3 (latency sources, AudioParam smoothing) (accessed 2026-12-27).
- **Delay/feedback/routing algebra**: Faust documentation, *Faust Syntax* (sequential/parallel/split/merge/recursive operators with implicit one-sample recursive delay; UI smoothing notes) https://faustdoc.grame.fr/manual/syntax/ and *Error Messages* https://faustdoc.grame.fr/manual/errors/ (accessed 2026-12-27).
- **Stability/dynamics/safety**: J. O. Smith III, *Physical Audio Signal Processing*, “Feedback Comb Filters”, “FDN Stability”, “Delay-Line Interpolation”, “DC Blocker” https://ccrma.stanford.edu/~jos/pasp/ ; J. O. Smith III, *Introduction to Digital Filters*, “DC Blocker” https://ccrma.stanford.edu/~jos/filters/DC_Blocker.html ; Giannoulis, Massberg & Reiss (2012), *Digital Dynamic Range Compressor Design* https://joshreiss.github.io/documents/2012/GiannoulisMassbergReiss-dynamicrangecompression-JAES2012.pdf ; Hämäläinen (2002), *Smoothing of the Control Signal without Clipped Output in Digital Peak Limiters* https://mediatech.aalto.fi/~pjhamala/dafx2002/dafx_hamalainen.pdf ; ITU-R BS.1770-5 (11/2023) Annex 2 true peak https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en (accessed 2026-12-27).
- **Time/frames/transport**: W3C *Web Audio API 1.1* §1.1.1 (`currentTime`/render quantum), §1.3 (`OfflineAudioContext`), §2.5–2.6 (sample rates/rendering); WHATWG *HTML Living Standard* §8.7 Timers (timers not exact) https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#timers ; MIDI 1.0 Detailed Specification v4.2.1 (1996) System Real Time messages; MIDI Association MPE v1.1 (M1-100-UM) pitch-bend rules https://midi.org/mpe-midi-polyphonic-expression (accessed 2026-12-27).
- **Canonical bytes, schemas, cache/manifest practice**: RFC 8785 JCS https://www.rfc-editor.org/rfc/rfc8785 ; RFC 8259 JSON https://www.rfc-editor.org/rfc/rfc8259 ; JSON Schema 2020-12 https://json-schema.org/draft/2020-12 ; SemVer 2.0.0 https://semver.org/ ; Reproducible Builds docs https://reproducible-builds.org/docs/ ; Bazel remote caching (action cache vs CAS) https://bazel.build/remote/caching ; Nix content-addressed store https://nix.dev/manual/nix/stable/store/store-object/content-address.html ; FIPS 180-4 SHA-256 https://csrc.nist.gov/pubs/fips/180-4/upd1/final (accessed 2026-12-27).
- **Seeds/PRNG**: PCG (O'Neill 2014) https://pcg-random.org/paper.html ; SplitMix OOPSLA 2014 https://gee.cs.oswego.edu/dl/papers/oopsla14.pdf ; JAX PRNG design key splitting/folding https://docs.jax.dev/en/latest/jep/263-prng.html (accessed 2026-12-27).
- **Floating-point/math variance**: IEEE 754-2019 https://standards.ieee.org/ieee/754/6210/ ; Goldberg, *What Every Computer Scientist Should Know About Floating-Point Arithmetic*, Appendix D https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html ; ECMAScript 2026 implementation-approximated Math functions https://tc39.es/ecma262/2026/multipage/numbers-and-dates.html (accessed 2026-12-27).
- **Workspace exploratory findings used as secondary synthesis** (not source of truth): `docs/research/dsp-effects-routing.md`, `dsp-synthesis-techniques.md`, `file-formats-determinism.md`, `rhythm-and-time.md`, `strudel-*.md`, `native-audio-stack.md`, `audio-analysis-for-agents.md`, `music-languages-for-agents.md`, `licensing-and-boundaries.md` (all dated 2026-12-27).

## 16. Conflicts

- **Web Audio cycle-breaker minimum vs sample-level feedback**: Web Audio clamps cycles containing a DelayNode to at least one render quantum (128 frames at 48 kHz ≈ 2.7 ms), while native DSP needs one-sample/continuous loop delays for combs/FDNs. This contract requires ≥1 sample explicit delay and guarded loops, not a render-quantum minimum; Web Audio is cited as precedent, not copied semantics.
- **Linear vs dB Q**: RBJ/JOS use linear Q; Web Audio uses dB Q for LP/HP and linear Q for BP/notch/allpass. This contract requires typed Q units and forbids bare `Q`.
- **Block boundaries**: Web Audio processes fixed 128-frame quanta; this contract requires output invariance to outer block sizes and event offsets, with per-sample feedback/state where needed.
- **Determinism scope**: event-level determinism is achievable across platforms; bit-identical audio is not guaranteed by IEEE 754 basic operations, JS/libm approximations, or browser DSP. Tiers 1–3 separate these claims.
- **"BPM" ambiguity**: cycle-based systems and meter-based notation define beats differently. This contract uses exact rational quarter-note beats and explicit tempo units/cycle mapping.
- **Tail/export practice**: common pattern exporters stop at the musical end with no release/reverb tail. This contract makes tail policy explicit and records truncation.
- **Seed practice**: parse-order or array-index seed offsets correlate/shift after edits. This contract requires stable event-key derivation.
- **Sample-free boundary**: procedural wavetables and synthesized impulse responses are sample-free under one definition but may be generated buffers; registry policy flags and strict profile validation are required to make the boundary explicit.

## 17. Not Found

- No primary standard fixes default smoothing times, voice-steal priority, choke fade durations, or feedback caps; the numeric defaults here are proposals grounded in cited DSP practice and require listening/benchmark validation.
- No single published format combines node/port scope schemas, modulation domains, render manifests, and cache keys; this contract synthesizes RFC 8785, JSON Schema, reproducible-build, Bazel/Nix, and audio standards.
- No measured CPU/latency/aliasing validation for this proposed contract was performed in this research pass.
- No single standard for modulation depth semantics across log-frequency vs linear parameters; domain conventions here are design choices.
- Full text of some DSP references (e.g., Jot & Chaigne FDN, Klatt formant paper, some limiter/oversampling details) was not read; claims rely on the cited primary/secondary sources noted in the sibling research documents.

## 18. Open Questions

1. Should the canonical time primitive be rational beats, high-resolution integer ticks, or both, and what is the default `cycleLengthBeats` mapping for pattern-first scores?
2. Are linear or exponential tempo ramps required in v1, or is piecewise-constant tempo sufficient until a later format version?
3. What is the default hot-swap quantization (next cycle/bar/beat), and which stateful node IDs are allowed to preserve state across edits?
4. Should modulation offer a multiplicative mode in addition to additive domain summing, and what exact depth units apply to pan/time/Q parameters?
5. Should voice pools be per-track or global, and what default steal-priority protects bass/lead roles without surprising agents?
6. Is cross-platform bit-exact rendering a product requirement (Tier 3), and what reference renderer/math/threading policy is acceptable?
7. What is the sample-free policy for procedurally generated wavetables and synthesized impulse responses, and should strict profiles reject them by default?
8. Should the master always enforce a true-peak limiter by default, and who owns loudness-target profiles versus measurement-only output?
9. What silence threshold and maximum tail policy should "auto" use, and how should loop boundaries interact with reverb/delay tails?
10. Should node-internal zero-delay algebraic feedback (e.g., TPT/ZDF filters, nonlinear ladders) be listed as an explicit schema capability with stability tests, or modeled through a standard intrinsic-state interface?

## 19. References

- W3C, *Web Audio API 1.1*, W3C Working Draft 22 September 2026, https://www.w3.org/TR/webaudio-1.1/ (accessed 2026-12-27).
- Faust Documentation, *Faust Syntax* and *Error Messages*, https://faustdoc.grame.fr/manual/syntax/ and https://faustdoc.grame.fr/manual/errors/ (accessed 2026-12-27).
- ITU-R BS.1770-5 (11/2023), https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en ; EBU R 128 v5.0 (Nov 2023), https://tech.ebu.ch/publications/r128/ (accessed 2026-12-27).
- RFC 8785 (JCS), https://www.rfc-editor.org/rfc/rfc8785 ; RFC 8259 (JSON), https://www.rfc-editor.org/rfc/rfc8259 ; JSON Schema 2020-12, https://json-schema.org/draft/2020-12 ; RFC 2119/8174 (normative keywords), https://www.rfc-editor.org/rfc/rfc2119 and https://www.rfc-editor.org/rfc/rfc8174 (accessed 2026-12-27).
- J. O. Smith III, *Physical Audio Signal Processing* and *Introduction to Digital Filters*, CCRMA, https://ccrma.stanford.edu/~jos/pasp/ and https://ccrma.stanford.edu/~jos/filters/ (accessed 2026-12-27).
- MIDI Association, *MIDI 1.0 Detailed Specification* v4.2.1 (1996); *MPE: MIDI Polyphonic Expression* M1-100-UM v1.1, https://midi.org/mpe-midi-polyphonic-expression (accessed 2026-12-27).
- Workspace research documents listed in §15 (local, 2026-12-27), including primary-source citations therein for DSP filters, effects, synthesis, storage/determinism, rhythm/time, audio analysis, licensing, and native stack context.
