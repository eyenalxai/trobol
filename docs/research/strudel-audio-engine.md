# Strudel Audio Engine: superdough + @strudel/webaudio

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27
**Pinned source:** `/home/gec/Projects/Other/strudel`, git `b65e402` (repo version `0.5.0`; `superdough` package version `1.4.0`). All paths below are relative to that repo unless stated. Local code and docs only for Strudel claims; Web Audio spec cited from W3C primary document.

---

## Answer

### 1. How scheduled events become Web Audio graphs

**Clock → scheduler → event.**
- Strudel's pattern clock (`zyklus`) is a JS `setInterval` ticker (default interval 0.1 s, overlap 0.1 s, lookahead = now + interval + overlap) that invokes a callback slightly ahead of each step (`packages/core/zyklus.mjs:17-51`). `Cyclist` adds a fixed 0.1 s latency offset to every scheduled onset and calls `onSchedule(hap, targetTime + latency, cps)`; it guards against querying past haps (`packages/core/cyclist.mjs:18,62-68,98-117`).
- `webaudioOutput` is the binding: `hapDuration = hap.duration / cps`, then `superdough(hap.value, t, hapDuration, cps, cycle)` (`packages/webaudio/webaudio.mjs:38-41`).
- `superdough(value, t, hapDuration, cps, cycle)` is **async** and builds an AudioContext subgraph per event (`packages/superdough/superdough.mjs:450-1044`). It rejects events whose target time is already in the past (`:473-478`), compensates phase-vocoder latency by shifting `t` back 0.04 s (`:457-462`), and enforces global polyphony (default 128; on overflow, oldest sources are ramped to 0 and stopped at `t+0.25`; `:32,536-544`). Muted sounds `-`, `~`, `_` return early (`:546-548`).

**Sound lookup and source creation.**
- Sounds live in a nanostores `soundMap`; `registerSound(key, onTrigger, data)` registers an `onTrigger(t, value, onEnded, cps)` returning `{node, nodes, stop}` (`packages/superdough/superdough.mjs:59-64,556-589`). `bank` prefixes `s` (`:549-552`). If a sound isn't registered, `superdough` throws `sound ${s} not found!` (`:582-584`). Non-string `s` falls back to `triangle` via `getSound` (`:171-177`). Default `s` is `triangle` (`:191-193`).
- Each event gets a `Chain` object that tracks linear tails, can fan out to several nodes with `connect(...nodes)`, supports one-indexed parallel branch tails (`connectOne`), and releases nodes via pools or disconnect on end (`:422-448`). `onEnded` is fired by a zero-gain `ConstantSourceNode` scheduled to stop at `endWithRelease` (`:564-573`; `packages/superdough/helpers.mjs:409-433`).
- `activeSoundSources` holds WeakRefs so polyphony management can stop stale sources (`packages/superdough/superdough.mjs:415,535-544,577-580`).

**Per-event serial chain (fixed order; main value runs last).**
1. `FX = [...value.FX ?? [], value]` — each numbered FX stage and then the outer/main stage runs the same ordered builder (`packages/superdough/superdough.mjs:598-616`). `Pattern.prototype.FX(...)` builds the `FX` array from call order (`packages/pattern/misc.mjs:83-114`).
2. Optional third-party chain effects via `registerChainEffect` (the Kabelsalat modular-DSL hook) (`packages/superdough/superdough.mjs:66-69,625-640`).
3. Phase vocoder worklet (`stretch`) (`:642-646`), transient shaper worklet (`:648-664`).
4. Gain node (`fx.gain * velocity`; `velocity` only multiplies gain) (`:617-622,666-669`).
5. Filters: lowpass (`:675-710`), highpass (`:712-746`), bandpass (`:748-782`) — in that order — then vowel filter (`:784-788`).
6. `coarse` (`:791-795`), `crush` (`:796-800`), `shape` (`:801-805`), `distort` (`:806-810`).
7. `tremolo` (`:812-843`), `compressor` (`:845-856`), `pan` (`:859-864`), `phaser` (`:866-879`).
8. **Only on non-main FX stages**: local delay `:880-896` and local reverb `:897-930` (`key !== 'main'` check).
9. Extra FX release ramp if `FXrelease > release` (`:933-938`), then `postgain` node (`:940-943`).
10. Main-stage sends and routing: orbit delay send (`:945-952`), orbit reverb send (`:953-971`), `bus` send (`:972-976`), orbit `djf` worklet (`:978-981`), analyser send when not offline (`:983-988`), then dry or full signal into the orbit summing node (`:989-996`).
11. Modulators (`lfo`, `env`, `bmod`) are wired **after** the chain is built, targeting the node/param registry in `superdoughdata.mjs` (`packages/superdough/superdough.mjs:998-1043`; `packages/superdough/modulators.mjs:116-204`).

**Effects routing primitives.**
- Delay is a custom `DelayNode` subclass with a feedback gain (capped 0.995 locally; orbit path clamps feedback to 0.98) and a wet gain; its `connect` is overridden to route through the wet gain (`packages/superdough/feedbackdelay.mjs:1-29`; `packages/superdough/superdoughoutput.mjs:53-67`).
- Reverb is a `ConvolverNode` assigned a generated stereo impulse response (noise burst with exponential decay, fade-in, optional gradual lowpass rendered via `OfflineAudioContext`) or a sample IR; regenerated lazily when params change (`packages/superdough/reverb.mjs:26-56`; `packages/superdough/reverbGen.mjs:27-50,88-118`; `packages/superdough/superdoughoutput.mjs:69-93`).
- `drywet` helper mixes two nodes (`packages/superdough/helpers.mjs:334-365`), but standard delay/reverb splits are built inline with fan-out `Chain.connect(dry).connect(dryReverb, reverbNode)...` (`packages/superdough/superdough.mjs:881-896,898-930`).

**Orbits, buses, output.**
- `SuperdoughAudioController` owns one `SuperdoughOutput` plus `nodes` (orbits) and `buses` maps (`packages/superdough/superdoughoutput.mjs:178-236`).
- An `Orbit` is a fixed stereo bus: summing node → output gain; it lazily owns **one** delay node, **one** reverb convolver, and optionally one DJF worklet; delay/reverb returns feed back into `summingNode`; `output.gain` is used for `duck` (`packages/superdough/superdoughoutput.mjs:19-131`). Orbits default to `orbit: 1` (`packages/superdough/superdough.mjs:206`). Multi-channel orbits map orbit n to channels `2n-1, 2n` (`:516-520`).
- `bus` is a plain stereo `GainNode` shared in the controller; it can be a source (`s("bus")` reads it) or a send destination, and source of `bmod` modulation (`packages/superdough/superdoughoutput.mjs:230-235`; `packages/superdough/synth.mjs:369-402`; `packages/superdough/modulators.mjs:172-204`).
- Output routes through a `ChannelMergerNode` configured to destination channel count, then a destination gain → `audioContext.destination`. `connectToDestination` up-mixes through a `StereoPannerNode` then splits/merges channels (`packages/superdough/superdoughoutput.mjs:133-176`). `Orbit` is created lazily and connected to the requested channels (`:222-228`).
- Analysers are created on demand (`superdough.mjs:377-407`).

**Audio context, clock bridge, init.**
- Lazy singleton `AudioContext`; `setAudioContext` clears node pools, closes old context, creates a `ClockBridge` (`packages/superdough/audioContext.mjs:13-53`).
- `ClockBridge` reads `audioContext.getOutputTimestamp()`, computes `performanceTime - contextTime*1000`, exponentially smooths the offset (decay 1/10000, snaps on >20 ms jump), and converts between performance and audio-context time (`packages/superdough/clockbridge.mjs:13-48`).
- Worklets are imported as `worklets.mjs?audioworklet` (`superdough.mjs:11`), transformed by a Vite plugin into an IIFE bundle embedded as a `data:text/javascript;base64,...` URL, then loaded with `audioContext.audioWorklet.addModule(...)` (`packages/superdough/vite.config.js:1-20`; `packages/vite-plugin-bundle-audioworklet/vite-plugin-bundle-audioworklet.js:5-46`; `packages/superdough/superdough.mjs:256-267`).
- `initAudio` sets polyphony/multi-channel orbits, optionally selects audio sink via `getUserMedia`/`enumerateDevices`/`setSinkId`, attempts resume, and loads worklets (unless `disableWorklets`) (`packages/superdough/superdough.mjs:270-316`). `initAudioOnFirstClick` waits for a `mousedown` listener only (`:317-329`).
- `ensureMinimalOutput` keeps a near-silent `ConstantSourceNode` connected so browsers don't throttle timing when only MIDI/clock runs (`packages/superdough/helpers.mjs:15-28`).

**Node pools.**
- `nodePools` stores WeakRefs per key; `getNodeFromPool(key, factory)` reuses nodes (`biquad` filters, `DynamicsCompressorNode`, supersaw worklet, wavetable worklet), `releaseNodeToPool` disconnects and cancels scheduled AudioParams; source nodes are not pooled (`packages/superdough/nodePools.mjs:10-96`; usages `superdough.mjs:358`, `helpers.mjs:191,284`, `synth.mjs:180,254`). Worklets are eligible only within a 0.5 s post-`end` grace window (`nodePools.mjs:65-76`).
- Synth registration also tags sounds with `{prebake: true, type: 'synth'}` metadata used by UI listings (`packages/superdough/synth.mjs:81,151,213,289,366,401,484,530`; `website/src/repl/components/panel/SoundsTab.jsx:40`).

**Worklets and JS DSP.**
- `worklets.mjs` registers `AudioWorkletProcessor`s: LFO (`:114-190`), coarse sample-hold (`:192-222`), bit crush (`:224-256`), shape (`:258-294`), DJF two-pole filter (`:296-361`), ladder filter (`:363-426`), distortion with JS algorithm callbacks (`:428-462`), supersaw polyBLEP oscillator (`:464-577`), phase vocoder via OLA (`:579-749`; `ola-processor.js:1-204`), band-limited pulse/half-Tomisawa oscillator (`:751-851`), bytebeat JS-expression evaluator (`:853-988`), goabd frequency envelope (`:990-1031`), envelope generator (`:1033-1137`), wavetable oscillator with 22 warp modes (`:1139-1162,1207-1461`), transient shaper (`:1463-1540`). All process loops assume Web Audio's 128-frame render quantum (`worklets.mjs:9,155,542`; `ola-processor.js:4,16`).
- A separate `dspworklet.mjs` compiles user `dsp()` code into a one-off `AudioWorkletProcessor` via a base64 data URL and queues trigger messages by deadline (`packages/superdough/dspworklet.mjs:4-52,70-80`; wired as `Pattern.prototype.rawdsp` in `packages/webaudio/webaudio.mjs:264-266`).
- `zzfx_fork.mjs` is main-thread JS sample generation (20-parameter ZzFX port) written into an `AudioBuffer` (`packages/superdough/zzfx_fork.mjs:5-120`; `zzfx.mjs:8-79`).

### 2. Built-in sample-free synthesis

**Oscillators / waveforms.**
- `registerSynthSounds()` registers `triangle`, `square`, `sawtooth`, `sine`, `user`, `one` plus aliases `tri`, `sqr`, `saw`, `sin`, default ADSR `[0.001, 0.05, 0.6, 0.01]`, internal gain 0.3 (`packages/superdough/synth.mjs:24-30,43-83,533`). Plain waveforms use native `OscillatorNode`; `one` is a `ConstantSourceNode` (`:583-611`). `user` with `partials` builds additive waveforms using `createPeriodicWave`/`setPeriodicWave`; `partials`+`phases` apply to any of saw/square/triangle (`:537-580,608-611`; docs `website/src/pages/learn/synths.mdx:50-139`). All synths need `duration` except one-shots; README notes duration required for these waveforms (`packages/superdough/README.md:93,95-103`).
- Vibrato (`vib`, `vibmod`) is native `OscillatorNode` → gain → `detune` (`packages/superdough/helpers.mjs:388-407`). Pitch envelope `penv` uses AudioParam ADSR on `detune` (`:368-386`).
- FM: an 8×8 modulation matrix creates `OscillatorNode`/noise modulators with per-carrier harmonicity `fmhN`, amount `fmiN`/`fmiNM`, optional FM ADSR `fmattack...`, waveform `fmwaveN`; allowed on any synth exposing a frequency param (`packages/superdough/helpers.mjs:435-536`; control mapping `packages/superdough/superdoughdata.mjs:122-137`).
- Noise: `white`, `pink`, `brown`, `blue`, `crackle` are pre-generated 2-second loops (`packages/superdough/noise.mjs:7-82`); `noise` param mixes pink noise into any oscillator (`:84-95`; `synth.mjs:621-624`).
- `supersaw`: worklet, 1–100 detuned saw voices (polyBLEP), stereo pan spread, unison/detune/spread, FM/vibrato/pitch env (`packages/superdough/synth.mjs:154-214`; `worklets.mjs:464-577`).
- `pulse`: worklet half-Tomisawa band-limited PWM oscillator with `pw`, `pwrate`, `pwsweep` (`synth.mjs:292-367`; `worklets.mjs:751-851`).
- `sbd`: synthesized bass drum — triangle osc + pitch decay + brown noise burst + `WaveShaperNode` saturation (`synth.mjs:85-152`).
- `goabd`: sine with dedicated frequency-envelope worklet (`synth.mjs:404-485`; `worklets.mjs:990-1031`).
- `bytebeat`: worklet evaluating JS bytebeat expression with 15 built-in expressions selected by `n` (`synth.mjs:216-290`; `worklets.mjs:853-988`).
- `bus`: input source reading an internal bus (`synth.mjs:369-402`).
- ZZFX: `zzfx`, `z_sine`, `z_sawtooth`, `z_triangle`, `z_square`, `z_tan`, `z_noise` — 20-parameter ZzFX synth generated in JS into a buffer (`packages/superdough/zzfx.mjs:8-100`; `zzfx_fork.mjs:5-120`; docs `website/src/pages/learn/synths.mdx:199-232`).
- Wavetable: oscillator is a worklet with 22 warp modes, frame interpolation, unison/spread, position (`wt`) and warp envelopes/LFOs (`packages/superdough/wavetable.mjs:18-41,224-355`; `worklets.mjs:1139-1162,1207-1461`). **But tables are WAV samples** loaded via `tables()`/`samples()` (`wt_` prefix), 2048-sample frames; not sample-free unless tables are generated or embedded (`wavetable.mjs:49-65,81-128,143-222`; `sampler.mjs:407-413`).

**Envelopes.**
- Standard ADSR uses scheduled AudioParam ramps (`getParamADSR`, linear/exponential, duration-aware) (`packages/superdough/helpers.mjs:62-121`); defaults for synths `[0.001,0.05,0.6,0.01]` (`synth.mjs:48-52`). `getADSRValues` has special derivation when only some stages set (`helpers.mjs:209-220`).
- Amplitude envelope ramps are attached to a per-event gain node in each synth/sampler (`synth.mjs:66-72`, `sampler.mjs:339-348`); filter envelopes (`lpenv/hpenv/bpenv` + attack/decay/sustain/release) modulate filter frequency exponentially, with anchor and clamp 0–20000 Hz (`helpers.mjs:292-306`); pitch envelope `penv` (`:368-386`); FM envelopes (`:490-508`); wavetable position/warp envelopes (`wavetable.mjs:261-322`); generic `env` modulator uses an `envelope-processor` worklet with curvature (`modulators.mjs:150-170`; `worklets.mjs:1033-1137`).

**Filters.**
- `cutoff/resonance` lowpass, `hcutoff/hresonance` highpass, `bandf/bandq` bandpass; `ftype` selects `12db` (default), `ladder`, `24db` (two cascaded biquads); numbers wrap modulo 3 (`packages/superdough/superdough.mjs:371-375,672-782`). Ladder is a worklet only for lowpass; other types fall back to biquad (`helpers.mjs:261-291`).
- Filter models: biquad (`createBiquadFilter`) with optional LFO (`rate/depth/sync/shape/skew/dc/depthfrequency`), ladder four-stage nonlinear tanh worklet (`helpers.mjs:261-332`; `worklets.mjs:363-426`).
- `vowel`: 5 parallel bandpass biquads per vowel formant table (14 vowels + aliases), makeup gain 8 (`packages/superdough/vowel.mjs:4-41,42-86`; node created `superdough.mjs:784-788`).
- Orbit `djf` worklet: two-pole low/high-pass sweep (`superdoughoutput.mjs:41-51`; `worklets.mjs:312-361`).

**Effects / dynamics / space.**
- `tremolo` (LFO worklet → gain; sync/depth/skew/phase/shape) (`superdough.mjs:812-843`), `compressor` (`DynamicsCompressorNode`, pooled; threshold/ratio/knee/attack/release; default -3, 10, 10, 0.005, 0.05) (`helpers.mjs:190-203`; `superdough.mjs:845-856`), `pan` `StereoPannerNode` (`:859-864`), `phaser` 1-stage notch biquad + LFO (`:349-369,866-879`), `shape` waveshaper worklet (`:801-805`; `worklets.mjs:258-294`), `distort` worklet with 9 algorithms (`scurve`, `soft`, `hard`, `cubic`, `diode`, `asym`, `fold`, `sinefold`, `chebyshev`; `helpers.mjs:540-632`; `worklets.mjs:428-462`), `coarse` and `crush` worklets (`worklets.mjs:192-256`), `transient` worklet (`worklets.mjs:1463-1540`), `stretch` phase vocoder (`worklets.mjs:579-749`; `ola-processor.js`).
- Delay and reverb as above; `dry` controls direct gain before orbit summing (`superdough.mjs:989-996`; docs `controls.mjs:2308` approx / `website/src/pages/learn/effects.mdx:48-57`), `room/size`, `roomsize`, `roomfade`, `roomlp`, `roomdim`, `ir`, `irspeed`, `irbegin` (`superdough.mjs:499-506,898-930,954-971`; `reverb.mjs:26-56`). Orbit delay/reverb defaults: delay 0, feedback 0.5, delaysync 3/16 (`superdough.mjs:204-205`); reverb generator defaults duration 2 s, fade 0.1, lp 15000, dim 1000 (`reverb.mjs:28`).
- Dynamics: per-event gain × velocity × postgain; global `setGainCurve` transform; orbit duck (`duckorbit`, onset, attack, depth) ramps orbit output gain (`superdough.mjs:526-528,617-622;` `superdoughoutput.mjs:102-126,201-220`; `helpers.mjs:71-91`).
- Modulation: LFO worklet shapes `tri`/`sine`/`ramp`/`saw`/`square` by name or index, skew/curve/phase/depth/min/max (`helpers.mjs:123-188`; `worklets.mjs:69-111`). `connectLFO`/`connectEnvelope` scale depth by the target param's current value (unless `depthabs`) and connect to one or more AudioParams through `CONTROL_TARGETS` (`packages/superdough/modulators.mjs:33-170`; `superdoughdata.mjs:8-146`). `bmod` modulates from a bus plus DC offset, with WaveShaper clamping for frequency ranges (`modulators.mjs:172-204`; drive range clamp special-cased `:40-47`).
- `FX()` allows repeated effects in separate numbered stages, and `registerChainEffect` is an extension seam, but the stage-internal order remains fixed (`packages/pattern/misc.mjs:83-114`; `superdough.mjs:598-931,625-640`).

**Buses / orbits / outputs.**
- Orbit = shared stereo (or multi-channel) summing bus with one delay + one reverb + optional DJF + duck on output; `bus` = named shared stereo gain used for sends, source input, and bus modulation; no arbitrary multi-bus routing graph or send/return matrix beyond these (`superdoughoutput.mjs:19-131,178-236`; `superdough.mjs:945-996`).
- Master output is channel merger + destination gain (`superdoughoutput.mjs:133-176`).

**Parameter ranges / validation.**
- Most controls are passed straight through with no central schema/range enforcement; validation is local and piecemeal. Examples of explicit clamps/ranges: delay feedback ≤ 0.98 orbit / ≤ 0.995 node (`superdoughoutput.mjs:54-58`; `feedbackdelay.mjs:9`), ladder Q clamped to k≤8 and cutoff≤1 cycle/sample (`worklets.mjs:396-405`), shape < 1 (`worklets.mjs:281-284`), postgain clamped 0.001–1 (`worklets.mjs:284,452`), crush/coarse ≥ 1 (`worklets.mjs:212-213,244-245`), filter envelope cutoff 0–20000 Hz (`helpers.mjs:302-304`), supersaw voices 1–100 and spread 0–1 (`synth.mjs:170-171`), wavetable position/warp 0–1 (`worklets.mjs:1215-1216,1417-1423`), default noise density 0.03 / 0.02 (`superdough.mjs:195`; `noise.mjs:72`). Docs describe ranges for lpf (0–20000, `packages/core/controls.mjs:1525` region), compressor (`controls.mjs:2954` region), roomsize 0–10 (`controls.mjs:2863` region), feedback 0–1 (`controls.mjs:2207` region), etc., but these are docs, not enforced centrally.

### 3. What is missing relative to a modular "stack-anything" DSP graph

- **Fixed serial topology per event**, not a graph editor: stages are hard-coded in one order (filters LP→HP→BP→vowel, then drive/crush/distort, then tremolo/compressor/pan/phaser), and each stage is single-instance except via `FX()` which adds whole copies of the canonical ordered chain (`superdough.mjs:598-931`; docs `website/src/pages/learn/effects.mdx:28-47`). You cannot interleave arbitrary nodes, split a voice into parallel paths with independent processing, merge arbitrary branches, or build feedback loops other than the built-in delay/send loops. `Chain` has simple fan-out and `connectOne` for the built-in dry/wet splits, not user-defined routing (`superdough.mjs:422-448`).
- **No user-facing general audio graph**: sources are registered callbacks returning a node/tail; effects are implemented by `superdough` itself; `registerChainEffect` is an escape hatch (`superdough.mjs:66-69,625-640`) and Kabelsalat is a separate pattern-level abstraction (`packages/pattern/misc.mjs:123-127`).
- **Modulation is control→AudioParam one level deep and registry-bound**: only targets in `CONTROL_TARGETS` are modulatable; routing uses node keys `'main'`/FX index; LFO/envelope modulators attach after graph creation; bus modulation is the only cross-voice audio-rate route (`modulators.mjs:33-88,116-204`; `superdoughdata.mjs:8-146`). Modulating an LFO's own params uses `subControl` names mapped statically. No arbitrary rate-changing/audio-rate FM between user-defined modules except the hard-coded FM matrix on oscillator frequency and hard-coded `bmod`.
- **Global state with coarse addressing**: one delay + one reverb per orbit, shared across all events; changing params from concurrent patterns overwrites the same shared node (documented behavior/conflict in `website/src/pages/learn/effects.mdx:73-105`; implementation `superdoughoutput.mjs:53-93`). Reverb regeneration is async and expensive; room params are global per orbit. Buses are plain shared stereo gains with no processing/return structure (`superdoughoutput.mjs:230-235`).
- **Effects only at event onsets**: parameters sampled per triggered event, not continuously automatable across an event's lifetime except built-in envelopes/LFOs/tremolo/phaser/vibrato/duck (`website/src/pages/learn/effects.mdx:107-136`). Events cannot be scheduled as parameter automation lanes separately from sound events.
- **No polyphonic voice model / voice stealing by group**: global FIFO max-polyphony 128 with 0.25 s fade (`superdough.mjs:32,536-544`); only sample cut groups `cut` and `scut` are tracked (`sampler.mjs:292-293,369-394`); no per-voice note-off/gate graph beyond `duration`+`release`.
- **No built-in sample-free reverb IR** (always generated random noise or a sample IR) and no spectral effects outside phase vocoder/stretch (`reverb.mjs:26-56`; `worklets.mjs:579-749`).
- **No general persistence/serialization/introspection of the audio graph**: nodes are created imperatively per event and released; Web Audio spec itself notes `BaseAudioContext` lacks introspection/serialization primitives (W3C Web Audio API 1.1 §1.1.6, WD 2026-09-22), and superdough keeps parallel node maps only transiently (`superdough.mjs:450-452,998-1043`).
- **Offline/online split and shared mutable controller**: live playback uses a singleton realtime context; export closes it and swaps a global `OfflineAudioContext` and controller (`webaudio.mjs:87-96,119-121`; `superdough.mjs:331-342`). Not parallel-safe.

### 4. Web Audio limitations/constraints for this use case

- **Real-time thread vs main thread**: graph construction and sound loading happen on the main thread, asynchronously per hap; `superdough` awaits `onTrigger` and skips events if `ac.currentTime > t` after loading (`superdough.mjs:575-594`; `sampler.mjs:325-331`; `wavetable.mjs:257-260`). Offline rendering also schedules sequentially in JS with a 1 s grace-period suspension scheme (`webaudio.mjs:164-216,228-251`).
- **Timing precision**: Web Audio nodes can be scheduled sample-accurately once created (W3C Web Audio API 1.1 §Features, "Sample-accurate scheduled sound playback"), but Strudel's event dispatch rides JS timers (`setInterval` 100 ms) plus 100 ms overlap lookahead and 100 ms latency offset (`zyklus.mjs:17-51`; `cyclist.mjs:18,107`). `ClockBridge` compensates clock drift between performance and audio time (`clockbridge.mjs:21-48`). `webAudioTimeout` uses a `ConstantSourceNode` + `onended` rather than JS timers for scheduled callbacks (`helpers.mjs:409-433`). Consequences: jitter at the scheduling boundary, past-event drops (`superdough.mjs:473-478`), event order sensitivity during offline render (`webaudio.mjs:229-230`).
- **AudioWorklet constraints**: audio-thread processors run in 128-frame render quanta (`worklets.mjs:9`; W3C Web Audio API 1.1 §2.5 Supported Render Quantum Sizes), must return a boolean from `process` to keep alive, communicate via async `port` messages (`worklets.mjs:468-473,903-921`; `dspworklet.mjs:13-21`), and worklet scripts are loaded once via `addModule`; local comment says the bundled worklet file "does not support imports on deployment" (`worklets.mjs:3`) and Strudel bundles it to a base64 data URL at build time (`vite-plugin-bundle-audioworklet.js:18-44`). `ola-processor.js` assumes fixed 128-sample blocks and preallocates buffers to avoid live allocation (`ola-processor.js:4,14-18,59-93`). Some processors allocate per sample (e.g. `EnvelopeProcessor` constructs a `states` array inside the sample loop, `worklets.mjs:1107-1131`) and `ByteBeatProcessor` evaluates a JS function per sample in the audio thread (`worklets.mjs:887-897,970-981`).
- **Determinism**: several sources use `Math.random`: noise buffers (`noise.mjs:12,32-33,67`), reverb IR (`reverbGen.mjs:133-135`), supersaw/wavetable initial phases (`worklets.mjs:558,1444`), ZzFX `randomness` (`zzfx_fork.mjs:32`). Reverb generation can be asynchronous and parameters can regenerate IR mid-session (`reverboutput` `superdoughoutput.mjs:76-91`; `reverb.mjs:39-52`). So identical patterns/inputs do not guarantee bit-identical output; offline render still pulls these random sources. No seed API was found in superdough.
- **Autoplay / user gesture**: browsers block audio until a gesture; Strudel waits for `mousedown` only (`superdough.mjs:317-329`; `packages/superdough/README.md:161-166`). Worklet loading failure is logged and continued (`superdough.mjs:309-314`); `disableWorklets` option exists (`:270-276,305-308`).
- **Browser/platform variance**: chunked offline rendering checks for `audioContext.suspend === undefined` and falls back because Firefox lacks it (`webaudio.mjs:98-103,156-157`); OLA comments handle inputs becoming zero-length on pause (`ola-processor.js:101-108`); custom prototype extensions (`createFeedbackDelay`, `createReverb`, `createVowelFilter`, `adjustLength`) mutate `BaseAudioContext.prototype` (`feedbackdelay.mjs:27-29`; `reverb.mjs:4-56`; `vowel.mjs:83-85`); channel counts and `maxChannelCount` are hardware/browser dependent (`superdoughoutput.mjs:143-150`). `initAudio` resume condition `(!audioCtx) instanceof OfflineAudioContext` appears precedence-broken (`superdough.mjs:302-304`) — works only because context is typically created inside the gesture handler.
- **Offline rendering limits**: export creates a fresh offline context and closes the live one, supports max 32 channels for multi-channel orbits and rejects WAV > `2^32` bytes, files are 16-bit PCM by default (optional float32 encoder flag exists internally), and analyser sends skip offline contexts (`webaudio.mjs:43-57,83-96,276-287`; `superdough.mjs:984`). Offline rendering is a separate code path with its own chunking/grace logic; not a unified renderer.
- **Node lifecycle / GC**: node pooling avoids allocation churn in part, but per-event objects/AudioNodes are created and torn down; `releaseAudioNode` has special cases for never-started sources and worklets (`helpers.mjs:658-699`), and `activeSoundSources` uses WeakRefs (`superdough.mjs:579`). Polyphony cap is global, not a per-bus mixer policy.
- **No sample-accurate feedback for arbitrary scripts**: worklet parameters are mostly a-rate via AudioParam, but some descriptors are `k-rate` (`voices` in supersaw/wavetable; `worklets.mjs:522,1218`), read only the first value or last per block (`worklets.mjs:625,1413`), and port messages are block-delayed/async.

### 5. Sample-free path vs sample leaks

**Already sample-free (when registered).**
- `registerSynthSounds()` provides `triangle/square/sawtooth/sine/user/one`, `supersaw`, `pulse`, `sbd`, `goabd`, `bytebeat`, `bus` (input-only), and `white/pink/brown/blue/crackle` noise (`synth.mjs:24-30,43-152,154-214,216-290,292-367,369-402,404-485,487-532`). `registerZZFXSounds()` adds `zzfx`/`z_*` (`zzfx.mjs:81-99`).
- Wavetable synthesis is procedurally generated at playback but tables are WAV files fetched into the registry; `samples({ wt_*: ... })` routes to `registerWaveTable` (`sampler.mjs:407-413`; `wavetable.mjs:49-65,143-222`).
- Default `s` is `triangle`, so `note("c3")` is sample-free if synths are registered (`superdough.mjs:191-193`; docs `website/src/pages/learn/synths.mdx:25`). The website prebake registers synths + ZzFX unconditionally (`website/src/repl/prebake.mjs:16-18`); `@strudel/web`'s `defaultPrebake` also calls `registerSynthSounds()` (`packages/web/web.mjs:19-30`). A minimal embedding that only calls `webaudioOutput` without either call gets "sound ... not found" (`superdough.mjs:582-584`).
- `packages/superdough/README.md` explicitly distinguishes `registerSynthSounds()` default waveforms vs `samples(sampleMap)` (`README.md:95-159`).

**Where samples still leak in.**
- Website prebake eagerly loads sample packs from CDN: piano, VCSL, tidal-drum-machines, uzu-drumkit, uzu-wavetables, mridangam, Dirt-Samples map, plus soundfonts (`website/src/repl/prebake.mjs:13-159`; soundfont import `:24`); `packages/repl/prebake.mjs:48-65` similarly loads sample libraries. Default tunes/docs examples use `bd`, `sd`, `hh`, `bank('RolandTR909')` conventions that require those sample maps (`website/src/pages/learn/effects.mdx:256-261`; `website/src/repl/tunes.mjs` multiple `samples(...)` calls; README `:28-33`).
- `bank` is pure sample-name prefixing; there are no built-in drum banks (`superdough.mjs:549-552`; `website/src/repl/prebake.mjs:158`).
- Soundfonts are sample-based (`packages/soundfonts/fontloader.mjs:145-181` loaded by prebake), and `ir` reverb takes a sample from the sound map (`superdough.mjs:900-908,955-964`).
- Wavetables are a "synth" requiring WAV data; the bundled >1000 AKWF-style tables come from `uzu-wavetables.json` samples (`website/src/pages/learn/synths.mdx:181-185`; `website/src/repl/prebake.mjs:38-40`).
- `s("bd")` etc. in docs/README assume sample registration; only `s()` with registered synth names or `note()` default avoids samples. `registerSynthSounds` metadata marks `type: 'synth'`, `prebake: true` (`synth.mjs:81` etc.), while samples register `type: 'sample'` (`sampler.mjs:399-404`) — UI/SoundsTab uses prebake flag; type distinguishes synth vs sample if a native engine wants to filter.

---

## Evidence

All citations verified in local pinned checkout commit `b65e402` on 2026-12-27.

| # | Claim | Evidence (`path:line`) |
|---|-------|------------------------|
| E1 | Scheduler ticks via JS interval, 0.1 s interval/overlap, lookahead window | `packages/core/zyklus.mjs:17-51` |
| E2 | Cyclist adds 0.1 s latency offset; invokes `onSchedule(hap, targetTime + latency, cps)` | `packages/core/cyclist.mjs:18,98-117` |
| E3 | `webaudioOutput` computes hapDuration and calls `superdough(value,t,dur,cps,cycle)` | `packages/webaudio/webaudio.mjs:38-41` |
| E4 | `superdough` async, builds `nodes` map keyed `main`/FX indices, returns on past targets | `packages/superdough/superdough.mjs:450-478` |
| E5 | Global polyphony default 128; FIFO steal ramps to 0 at t+0.25 and stops | `packages/superdough/superdough.mjs:32,536-544` |
| E6 | Muted `s` values return; `bank` prefixes `s`; missing sound throws | `packages/superdough/superdough.mjs:546-552,582-584` |
| E7 | `Chain` tracks linear tails, fan-out `connect`, `connectOne`, releases via pool/disconnect | `packages/superdough/superdough.mjs:422-448` |
| E8 | `onEnded` fired by scheduled ConstantSourceNode timeout | `packages/superdough/superdough.mjs:564-573`; `packages/superdough/helpers.mjs:409-433` |
| E9 | Per-event FX chain order and FX array concatenation | `packages/superdough/superdough.mjs:598-931` |
| E10 | `FX()` stores effects array from call order | `packages/pattern/misc.mjs:83-114` |
| E11 | `registerChainEffect` custom hook used inside chain loop | `packages/superdough/superdough.mjs:66-69,625-640` |
| E12 | Filters LP→HP→BP→vowel; filter model selection + 24db cascade | `packages/superdough/superdough.mjs:371-375,672-788`; `packages/superdough/helpers.mjs:261-332` |
| E13 | Local delay/reverb only on numbered FX stages; main-stage orbit sends | `packages/superdough/superdough.mjs:880-930,945-971` |
| E14 | `postgain`, dry output, bus send, DJF, analyser | `packages/superdough/superdough.mjs:940-996` |
| E15 | Modulators wired after graph creation; LFO/env/bmod | `packages/superdough/superdough.mjs:998-1043`; `packages/superdough/modulators.mjs:116-204` |
| E16 | Control→node/param map | `packages/superdough/superdoughdata.mjs:8-146` |
| E17 | Orbit owns one delay, one reverb, optional DJF, duck gain | `packages/superdough/superdoughoutput.mjs:19-131,201-228` |
| E18 | Delay feedback node subclass; feedback caps | `packages/superdough/feedbackdelay.mjs:1-29`; `packages/superdough/superdoughoutput.mjs:53-67` |
| E19 | Reverb convolver + generated IR + gradual lowpass offline | `packages/superdough/reverb.mjs:26-56`; `packages/superdough/reverbGen.mjs:27-50,88-118` |
| E20 | Reverb regenerated only when params change | `packages/superdough/superdoughoutput.mjs:69-93` |
| E21 | Output channel merger/controller/orbits/buses | `packages/superdough/superdoughoutput.mjs:133-176,178-236` |
| E22 | AudioContext singleton lifecycle + ClockBridge | `packages/superdough/audioContext.mjs:13-53`; `packages/superdough/clockbridge.mjs:13-48` |
| E23 | Worklet URL bundling to data URL and addModule | `packages/superdough/superdough.mjs:11,256-267`; `packages/superdough/vite.config.js`; `packages/vite-plugin-bundle-audioworklet/vite-plugin-bundle-audioworklet.js:5-46` |
| E24 | initAudio options, device selection, resume, worklet loading; first-click listener | `packages/superdough/superdough.mjs:270-329` |
| E25 | Node pool WeakRefs, AudioParam reset, 0.5 s worklet grace | `packages/superdough/nodePools.mjs:10-96` |
| E26 | Worklet processors and render-quantum loops; OLA 2048/128 | `packages/superdough/worklets.mjs:9,114-190,192-462,464-577,579-749,751-851,853-988,990-1031,1033-1137,1207-1461,1463-1540`; `packages/superdough/ola-processor.js:1-204` |
| E27 | Separate dynamic `dsp()` worklet and queued triggers | `packages/superdough/dspworklet.mjs:4-52,70-80`; `packages/webaudio/webaudio.mjs:264-266` |
| E28 | Basic waveforms + aliases + ADSR defaults; `user` additive periodic waves; `one` constant | `packages/superdough/synth.mjs:24-30,43-83,537-611,533` |
| E29 | Vibrato/pitch env/FM matrix | `packages/superdough/helpers.mjs:368-407,435-536` |
| E30 | Noise buffers generated with Math.random, cached 2 s; noise mix | `packages/superdough/noise.mjs:7-95` |
| E31 | Extra synths supersaw/sbd/bytebeat/pulse/bus/goabd | `packages/superdough/synth.mjs:85-485`; `packages/superdough/worklets.mjs` (`supersaw` `:464-577`, pulse `:751-851`, bytebeat `:853-988`, goabd `:990-1031`) |
| E32 | ZZFX buffer-generation synth and registered z_* waves | `packages/superdough/zzfx.mjs:8-100`; `packages/superdough/zzfx_fork.mjs:5-120` |
| E33 | Wavetable worklet + WAV table loading via registry; 2048 frame length | `packages/superdough/wavetable.mjs:49-65,81-128,143-222,224-355`; `packages/superdough/worklets.mjs:1139-1162,1207-1461`; `packages/superdough/sampler.mjs:407-413` |
| E34 | Vowel formant table + 5-bandpass node | `packages/superdough/vowel.mjs:4-86` |
| E35 | Distortion algorithms and worklet; compressor; tremolo; phaser | `packages/superdough/helpers.mjs:190-203,540-632`; `packages/superdough/superdough.mjs:349-369,812-879`; `packages/superdough/worklets.mjs:428-462` |
| E36 | `dry` direct output gain; duck only on orbit output gain | `packages/superdough/superdough.mjs:989-996`; `packages/superdough/superdoughoutput.mjs:102-126` |
| E37 | LFO worklet shapes, modulators, bmod, control target lookup | `packages/superdough/helpers.mjs:123-188`; `packages/superdough/worklets.mjs:69-190`; `packages/superdough/modulators.mjs:33-204` |
| E38 | Offline export closes live context, uses OfflineAudioContext, chunking/suspend, 32-ch and 2^32 limits | `packages/webaudio/webaudio.mjs:43-57,60-123,156-157,164-251` |
| E39 | Website prebake loads synth + ZzFX + sample packs + soundfonts + alias | `website/src/repl/prebake.mjs:13-159` |
| E40 | Package prebake similar sample loads | `packages/repl/prebake.mjs:21-66`; `packages/web/web.mjs:19-30` |
| E41 | Sample-free vs samples documentation; default `s` triangle | `packages/superdough/README.md:95-166`; `packages/superdough/superdough.mjs:171-177,191-193`; `website/src/pages/learn/synths.mdx:14-48,181-232` |
| E42 | Documentation of fixed signal chain and orbit conflicts | `website/src/pages/learn/effects.mdx:15-105,107-136` |
| E43 | License mix: AGPL package header, WebDirt adaptation note, Apache-2.0 reverbGen | `packages/superdough/package.json:29`; `packages/superdough/worklets.mjs:1-2`; `packages/superdough/reverbGen.mjs:1-10` |
| E44 | `AudioWorklet`/render-quantum/offline/context spec sections | W3C Web Audio API 1.1 (WD 2026-09-22) §1.1.6, §1.3, §1.6, §2.5, §1.32, §Features |

---

## Conflicts

- **"Effects can be chained" vs fixed order / single-use**: docs say effects occur in fixed order and repeated effects are single-use overriding values (`website/src/pages/learn/effects.mdx:28-31`), while `FX()` creates multiple ordered stages and allows repeated effects in call order (`packages/pattern/misc.mjs:83-114`; `superdough.mjs:598-599`). The net rule is: canonical internal order per stage, stage ordering via `FX()`.
- **"Stack-anything" impression vs reality**: `registerChainEffect`/Kabelsalat and `FX()` suggest modularity, but built-in graph topology is still the hard-coded per-event chain; no arbitrary graph construction API in superdough (`superdough.mjs:66-69,598-931`; `packages/pattern/misc.mjs:123-127`).
- **Worklet imports**: comment says "THIS FILE DOES NOT SUPPORT IMPORTS ON DEPLOYMENT" (`worklets.mjs:3`), while build plugin bundles worklets to a data URL; runtime worklet imports are unsupported, build-time imports are bundled. Not a runtime contradiction but important packaging constraint.
- **`initAudio` resume guard**: condition `(!audioCtx) instanceof OfflineAudioContext` (`superdough.mjs:302-304`) is precedence-broken and never resumes; browser gesture creation hides it. Treat as implementation bug, not contract.
- **Wavetable framing**: docs present wavetables as synth alongside sample-free waveforms (`website/src/pages/learn/synths.mdx:181-185`), but implementation resolves them through sample maps and fetches WAVs (`wavetable.mjs:49-65,143-222`; `sampler.mjs:407-413`) — "sample-free at synthesis time", not "sample-free at install time".
- **`dry` semantics**: controls docs say 0 = wet, 1 = dry (`packages/core/controls.mjs:2308` region; `effects.mdx:48-57`); implementation applies `dry` only to direct orbit path and leaves sends intact (`superdough.mjs:945-971,989-996`), and local FX delay/reverb use `fx.dry ?? 1` separately (`:886,921`, `:921` uses `fx.dry ?? 1`). Two different dry controls exist (per-event direct gain vs per-FX dry mix).
- **Parameter range docs vs enforcement**: docs state ranges (e.g., lpf 0–20000, feedback 0–1), but superdough largely passes values through; only local clamps listed above (`packages/core/controls.mjs:1525,2207,2863,2954` regions; `superdough.mjs:450-1044`; `worklets.mjs` clamps).
- **"Sample-free Strudel"**: core synth set is sample-free, but the default website REPL preloads massive sample packs and examples rely on `bd/sd/hh` sample names (`website/src/repl/prebake.mjs:13-159`; `website/src/pages/learn/effects.mdx:260`). Needs the caveat "sample-free if you register only synths and avoid sample names".
- **Reverb "roomsize when changed" docs**: docs warn changing room params regenerates reverb (`controls.mjs:2863` region); implementation only regenerates when value actually changed and only on shared orbit node (`superdoughoutput.mjs:76-91`), and generation is async via callback (`reverb.mjs:39-52`) so immediate changes can leave stale `convolver.buffer` briefly.
- **Windowing/OLA assumptions**: phase vocoder sets `BUFFERED_BLOCK_SIZE = 2048` and OLA hop fixed at 128 (`worklets.mjs:580`; `ola-processor.js:15-18`); latency compensation hard-coded 0.04 s (`superdough.mjs:457-462`) — only valid for that fixed configuration; future changes would break sync.

---

## Not found

- No central declarative schema of all controls, types, defaults, units, or min/max in superdough; defaults live in a small object and control map, docs live separately in core controls/website (`superdough.mjs:191-213`; `superdoughdata.mjs:8-146`; `packages/core/controls.mjs`).
- No deterministic RNG seed or render-determinism flag in superdough (`noise.mjs`, `reverbGen.mjs`, `worklets.mjs:558,1444`, `zzfx_fork.mjs:32` use `Math.random` directly). `resetSeenKeys` resets wavetable cache keys only (`wavetable.mjs:43-47`).
- No built-in sample-free drum kit beyond `sbd`/`goabd`/noise/ZZFX; plain `bd/sd/hh` are sample-map names in prebake only (`website/src/repl/prebake.mjs:25-41`; `synth.mjs:85-152,404-485`).
- No sample-free reverb IR preset or algorithmic FDN/Schroeder reverb; only random-noise convolution generation or sample IR (`reverb.mjs:26-56`; `reverbGen.mjs:27-50`).
- No per-voice mixer/bus architecture, arbitrary send/return matrix, parameter-automation tracks separate from sound events, or graph serialization/undo (only imperative nodes, transient `nodes` map, orbit/bus maps; `superdough.mjs:451-452,998-1043`; `superdoughoutput.mjs:178-236`).
- No Web Audio implementation for `leslie`, `chorus`, `fadeInTime`/`fadeOutTime`, `hold`, `sdbus` etc. inside superdough (controls registered in `packages/core/controls.mjs` e.g. `chorus:909`, `leslie:2459`, `fadeTime:2324`, `sdbus` around `:133`; no corresponding handling found in `superdough.mjs` — some are superdirt-only controls).
- No tests for superdough worklets/DSP found under `packages/superdough` (only `packages/webaudio/test/util.test.mjs` exists; `packages/superdough` has no test directory in pinned tree).
- No explicit audio-graph latency reporting API; only hard-coded stretch compensation and clock offset smoothing (`superdough.mjs:457-462`; `clockbridge.mjs:21-48`).

---

## Design implications for a native sample-free agent-first music app

1. **Make sample-free the default and the invariant.** Ship built-in procedural oscillators/noise/drums/FX; treat samples as an optional asset layer, not a prerequisite for `s("bd")` or examples. Resolve "sound" via a typed registry with explicit `synth | noise | wavetable | sample | input` kinds; never silently fall back to a sample bank or triangle on lookup failure (contrast `superdough.mjs:171-177,191-193`). Avoid preloading CDN sample packs as default app behavior (contrast `website/src/repl/prebake.mjs:13-159`).
2. **Design a real routing graph from day one.** Strudel's fixed serial chain + orbit/bus special cases is the main architectural gap for a "stack-anything" app. Native engine should have first-class nodes (sources, filters, FX, mixers, sends/returns, modulators) with arbitrary acyclic (or explicitly delayed) routing, per-node param schemas, sample-accurate automation tracks, and deterministic render/online parity. Consider exposing JSON graph definitions that an agent can read/write/validate, unlike Strudel's imperative transient graph.
3. **Fix determinism and time semantics.** Seed all randomness (noise, reverb IR, phase init, ZzFX); use a monotonic sample clock rather than `setInterval` lookahead + latency offset; make event onset/offset/gate sample-accurate; report and compensate latency explicitly per module (not a hard-coded 0.04 s phase-vocoder shift). Offline render should be the same engine with a different driver, not a context-swap/chunking hack (`webaudio.mjs:60-123,164-216`).
4. **Reuse Strudel's strong sample-free DSP ideas, not its Web Audio wiring.** Worth porting/reimplementing natively: supersaw polyBLEP + stereo spread, band-limited pulse half-Tomisawa, wavetable warp modes (with built-in procedural tables, no WAV requirement), 9 distortion algorithms, vowel formant table, FM matrix semantics, generator-shaped reverb/duck, `FX()` stage ordering, `bcut`/cut groups, polyphony cap semantics, and the `lfo`/`env`/`bmod` modulation vocabulary (`worklets.mjs`, `helpers.mjs`, `vowel.mjs`, `worklets.mjs:1139-1461`, `modulators.mjs`).
5. **Give voices and buses real ownership.** Per-voice gain/filter/FX state; per-bus or per-track delay/reverb/FX instances; avoid one mutable reverb/delay per shared orbit that concurrent events overwrite (`superdoughoutput.mjs:53-93`; docs conflict `effects.mdx:73-105`). Support continuous parameter modulation and automation lanes independent of note events (Strudel's event-onset sampling is a documented limitation, `effects.mdx:107-136`).
6. **Worklet/real-time lessons if any JS/web target remains.** Keep audio-thread code allocation-free and import-free; preallocate buffers; avoid per-sample object creation (`worklets.mjs:1107-1131`); keep message passing off the audio thread for timing-critical triggers; plan for 128-frame block boundaries. Native engine avoids these constraints but should preserve deterministic block boundaries for reproducibility.
7. **Agent-first surfaces.** Typed introspection of available sources, params, ranges, defaults, units, and routing is absent from Strudel (only `CONTROL_TARGETS` + docs). A native app should expose a machine-readable registry (name/kind/params/ranges/defaults/aliases/license), deterministic patch/scene descriptions, and validation errors instead of silent NaN fallbacks (`superdough.mjs:617-621`; `util.mjs:61-67`).
8. **Legal hygiene.** superdough is AGPL-3.0-or-later and includes GPL-adapted worklets, Apache-2.0 reverbGen, and other third-party derivations (`packages/superdough/package.json:29`; `worklets.mjs:1-2`; `reverbGen.mjs:1-10`). Do not copy code into the new native app without license review; reimplement algorithms from primary specs/papers or clean-room descriptions.
9. **Verification focus.** Any claim here should be re-checked against the pinned source before acting; worklets file is large and version-specific (repo 0.5.0/superdough 1.4.0 at b65e402). Build golden-render tests for deterministic sample-free patches and test offline/online equivalence once implemented.

---

## Open questions

- Is there a public, documented contract for `registerChainEffect`/Kabelsalat, or is it an internal/third-party hook? (Only local code reference found in `superdough.mjs:66-69,625-640` and a Kabelsalat pattern helper in `packages/pattern/misc.mjs:123-127`; external docs not fetched.)
- Should wavetables count as "sample-free" for this product if their frames are procedurally generated or embedded, or must the native app ship oscillator models only?
- What exact Web Audio spec version/implementation differences matter for native parity? (W3C WD 2026-09-22 used; behavior of custom nodes, worklet sample rates, Firefox offline suspend noted in code comments.)
- Does `_stretch`/phase-vocoder latency (fixed 0.04 s) correspond to an actual measured latency for all contexts, or only typical 44.1/48 kHz? No measurement found in repo.
- Are there intentionally undocumented superdough controls (e.g., `overshape`, `overgain`, `fadeTime`) that belong to SuperDirt compatibility paths and are ignored by superdough? Not traced exhaustively.
- Should a native engine replicate Strudel's "default `s` triangle" and `note→freq` mapping for compatibility with existing Strudel patterns? Mapping details at `superdough.mjs:191-193`; `helpers.mjs:634-646`; `util.mjs:23-33`.

---

## References

**Local pinned source (commit `b65e402`, repo v0.5.0, `superdough` v1.4.0, read 2026-12-27):**
- `packages/superdough/` — `superdough.mjs`, `superdoughoutput.mjs`, `helpers.mjs`, `synth.mjs`, `worklets.mjs`, `ola-processor.js`, `dspworklet.mjs`, `nodePools.mjs`, `audioContext.mjs`, `clockbridge.mjs`, `modulators.mjs`, `superdoughdata.mjs`, `wavetable.mjs`, `noise.mjs`, `vowel.mjs`, `reverb.mjs`, `reverbGen.mjs`, `feedbackdelay.mjs`, `zzfx.mjs`, `zzfx_fork.mjs`, `sampler.mjs`, `util.mjs`, `index.mjs`, `README.md`, `package.json`.
- `packages/webaudio/webaudio.mjs`, `packages/webaudio/util.mjs`, `packages/webaudio/README.md`.
- `packages/core/cyclist.mjs`, `packages/core/zyklus.mjs`, `packages/core/controls.mjs`.
- `packages/pattern/misc.mjs`; `packages/web/web.mjs`; `packages/repl/prebake.mjs`.
- `packages/vite-plugin-bundle-audioworklet/vite-plugin-bundle-audioworklet.js`.
- `website/src/repl/prebake.mjs`; `website/src/pages/learn/synths.mdx`; `website/src/pages/learn/effects.mdx`; `website/src/pages/learn/lfo.mdx`; `website/src/repl/components/panel/SoundsTab.jsx`; `website/src/repl/tunes.mjs`.

**Primary web documentation:**
- W3C, *Web Audio API 1.1*, W3C Working Draft 22 September 2026, https://www.w3.org/TR/webaudio-1.1/ — Features ("Sample-accurate scheduled sound playback"), §1.1.6 "Lack of Introspection or Serialization Primitives", §1.3 "The OfflineAudioContext Interface", §2.5 "Supported Render Quantum Sizes", §1.32 "The AudioWorklet Interface", §1.6 "The AudioParam Interface", §7.1 "Latency" (accessed 2026-12-27).
- Local docs are primary for Strudel behavior; no Codeberg fetching was performed (per policy). Third-party algorithms referenced from source comments but not independently fetched: WebDirt, Phaze OLA/phase vocoder, ZzFX, reverbGen (Apache-2.0).
