# Blood `pkg/audio` Package Inventory and Gap Analysis

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

- **Date:** 2026-12-27
- **Pinned checkout:** `/home/gec/Projects/Other/blood` at commit `b6682ab73230ad0c31f378f0ee7a17f05521fdb8` (branch `dev`)
- **Packages inspected:** `pkg/audio` (`audio`) and its subpackage `pkg/audio/sfx` (`audio.sfx`)
- **Installed CLI reported by `blood --version`:** `blood 0.0.24 (store vintage #e480e909)` (no build/test commands run against the checkout)

## Answer

`pkg/audio` is a pure-Blood, `caps: []` DSP library of about 36.6k lines (`.blood` sources, tests, and README). It contains a large pure-synthesis instrument and effect set: band-limited oscillators, unison supersaw, warm sub, 16-voice virtual-analog poly synth, 4-op FM, 16-mode modal resonators, 3-band and 5-formant vocal choir, Karplus-Strong pluck, NES/Game Boy chiptune, Reese bass, Braam horn, 4-voice CinemaDrum, 6-voice swell bank, tension riser, and a hybrid drum rack whose pads layer clip playback over synthesized bodies. Separate, self-contained DSP nodes cover filters, saturators, chorus/tape drift, lo-fi grit, FDN reverb, ping-pong delay, FFT convolution, dynamics, and BS.1770-4 LUFS/true-peak mastering. Rhythm is a fixed 16th-note grid (`BeatGrid` with editable `beats_per_bar`/`steps_per_beat`, default 4×4) plus MPC swing and deterministic humanize; there are no polyrhythm, euclidean, probability, tuplet, or tempo-map facilities. Authoring is a Blood API (`Groove`/`Score`/typed `*Spec` structs/`Rack`), not a text DSL; `Score` compiles to a fixed, hard-coded `Studio` console graph. Bounce paths are fixed at 48 kHz with 1024/256-frame chunks, zero-allocation kernel tests, deterministic seeds, WAV encode/decode, LUFS/true-peak mastering, QA reports, and a silent critic. Sample dependence is concentrated in `KitBank` clip slots (`HybridDrumRack`, `Score.room_air`, all `Score.bounce*` signatures), the SFZ multisample player/fixtures, `SwellBank.add_from_buffer`, and `audio.sfx` buffer-taking helpers (`Track.sample`, `Track.grains`, `Track.mix_buffer`, `add_cinema_impact_with`); no `.wav` or `.sfz` assets are bundled in the checkout.

## Inventory

### 1. Package layout and manifest

- `pkg/audio/package.blood` declares `Package { name: "audio", caps: [] }` with no `deps`, no `entry`.
- `pkg/audio/sfx/package.blood` declares `Package { name: "audio.sfx", caps: [], deps: [Dep { name: "audio" }] }`.
- Files in `pkg/audio` declare `namespace audio`; files in `pkg/audio/sfx` declare `namespace audio.sfx`.
- Layout: `core/` (buffers, clocks, math, FFT, resampling, grooves, harmony, foley sync, ring), `dsp/` (osc, filters, dynamics, automation, events, console, kernel, level, voice pick), `dsp/fx/` (convolve, grit, modfx, saturate, space), `dsp/synth/` (analog, braam, chiptune, cinema drum, drums, FM, formant, modal, pluck, reese, riser, swell), `dsp/speech/` (declick, pause, vad, vocoder), `sample/` (SFZ parser and player), `score/` (Score/Rack/specs/voices/dark/bounce), `verify/` (qa, critic), `sfx/` (second package), and `tests/`.
- The top-level README layout section lists `core/`, `dsp/`, `score/`, `verify/`, `tests/`, but not `sample/` or `sfx/`.

### 2. Sound sources

**Pure synthesis (no sample input):**

| Family | Types / entry points | Notes |
|---|---|---|
| Band-limited oscillators | `OscShape`, `PolyBlepOsc`, `UnisonSupersaw`, `WarmSubOsc` | Saw/Pulse/Tri/Sine PolyBLEP, 8-voice stereo supersaw, sub with 2nd/3rd harmonics |
| Virtual analog poly | `AnalogPolySynth`, `AnalogPolyVoice`, `AnalogPatch` | 16 defaults, 1..32 voices, dual PolyBLEP oscs, sub/noise, drift, SVF + 2x Ladder, ADSR, 2 LFOs; presets `moog_lead_or_bass`, `cs80_brass_pad`, `juno_strings`, `horror_drone` |
| FM | `FmVoice`, `FmAlgo`, `FmPatch`, `FmOpEnv` | 4-op, 2x oversampled, SIMD, 24-voice pool in `Studio`, custom ratios/levels/mod index/feedback/per-op ADSR, glide, shape |
| Modal | `ModalVoice`, `ModalMaterial`, `modal_material_ratios` | 16 damped complex-phasor modes; `Wood`, `Glass`, `Metal`, `Membrane`, `Bell` |
| Formant / voice | `FormantFilter`, `VocalVoice`, `Vowel`, `VoicePart`, `FormantShape5` | 3-band parallel biquads with vowel morph, breath, vibrato, glide; 5-formant SATB tables |
| Plucked string | `PluckVoice` | Karplus-Strong, fractional allpass tuning, damping, pick-position comb |
| Chiptune | `ChipOsc`, `ChipVoice`, `ChipWave`, `ChipDuty` | PolyBLEP pulse duties, 4-bit 32-step triangle, 15-bit LFSR noise (white + 93-step metallic), 3-note arp, glide |
| Reese bass | `ReeseBass`, `ReeseTone` | Mono sub + 4 saws, M/S split, Ladder + tape, glide/dive, configurable SR |
| Braam horn | `BraamHorn` | Detuned PolyBLEP brass bank, sub, M/S cut, Ladder, saturation, body controls |
| Cinema drum | `CinemaDrum` | 4-voice poly boom: pitch stages, membrane modes, mallet/skin transient, transformer saturation, sub phase lock |
| Reverse swell | `SwellBank` (`SwellSpec`), `SwellBank.add` | Pure FDN generation rendered to buffer; `add_from_buffer` is the sample-based alternative |
| Tension riser | `TensionRiser` | Filtered noise + supersaw shimmer crescendo |
| Hybrid drum rack | `HybridDrumRack`, `DrumPadConfig`, `PadSynthKind`, `PadRole` | Synthesized kick/hat/rim/clap/modal bodies layered with KitBank clip playback; 4 Foley pads have `PadSynthKind.None` and are clip-only |
| `audio.sfx` procedural layer | `Track` + `tap`, `chime`, `sweep`, `brush`, `glide_tone`, `sub_lock`, UI/document foley presets, `add_room_tone`, `add_early_reflections`; `ModalMaterial`/`strike`/`clack`/`friction` (8-mode modal); velvet bowed-bass/bronze gong; calibrated `FoleyLevel` cues; `add_studio_bed`, `add_anticipation_riser`, `add_cinema_impact`, `add_harmonic_tick` | Pure synthesis; `add_early_reflections` is Schroeder comb/allpass, not convolution with recorded IR |

**Sample- or buffer-dependent paths:**

- `KitBank` holds pre-decoded `Vec<Buffer>` clips and onset frames; `KitBank.empty()` exists; `KitBank.with_clips` validates equal lengths. `Rack` itself is only macros, not audio.
- `HybridDrumRack` pads 0–4 layer clip slots with synth bodies; pads 5–9, 12, 13 layer clips with modal bodies; pads 10, 11, 14, 15 (`FoleySlide`, `FoleyWave`, `FoleySwoosh`, `FoleyRoll`) have `synth_kind: None` and are clip-only. Clip layers are skipped when `clips.len` is too small, so empty `KitBank` renders synth-only pads.
- `Score.room_air(clip_slot, gain_db)` mixes a KitBank clip beneath stems pre-master; all `Score.bounce*` functions take a `KitBank`.
- `SwellBank.add_from_buffer(source: Buffer, ...)` builds a reverse swell from caller audio.
- `sample/sfz.blood` parses SFZ text; `sample/voice.blood` places samples (caller-supplied decoded `Buffer`s). No filesystem I/O.
- `audio.sfx`: `Track.sample` / `Track.sample_hit` (`sampler.blood`), `Track.grains` (`grains.blood`), `Track.mix_buffer` (`track.blood`), `Track.add_cinema_impact_with` (`cinema_sfx.blood`).
- `dsp/fx/convolve.blood` takes arbitrary `f32` impulse responses (`Convolver.new(ir, block_size)`, `StereoConvolver.from_*`); it is generic IR convolution, not tied to recorded assets.
- WAV decoding (`decode_wav`, `decode_wav_mono`) is a codec boundary that can import samples; encoding is output-only.
- No `.wav` or `.sfz` files were found in the checkout (`find` over the repository returned none).

**Exclusion boundary for a no-samples rule:** exclude `KitBank` clips / clip layers in `HybridDrumRack`, `Score.room_air`, the `Buffer` input form of `SwellBank.add_from_buffer`, `sample/sfz.blood` + `sample/voice.blood`, and the buffer-taking `audio.sfx` calls (`Track.sample`, `Track.sample_hit`, `Track.grains`, `Track.mix_buffer`, `Track.add_cinema_impact_with`). Passing `KitBank.empty()` to `Score.bounce*` keeps the Studio kernel sample-free; sample-free paths still include all synth voices, the `Studio` graph, oscillators, filters, effects, WAV encoding/decoding codecs, QA/critic, and pure procedural `audio.sfx` cues.

### 3. Filters, effects, dynamics, spatial, modulation, automation, mixing

- **Filters** (`dsp/filters.blood`): `CytomicSvf` (LP/BP/HP/Notch), `LadderFilter` (4-pole nonlinear ZDF, smooth ramps), `Ladder2x` (2x oversampled ladder), `Lr8Split` (48 dB/oct Linkwitz-Riley), `Hp4`, `MidSideLowCut`, `MonoBassCrossover`. Several provide `*_at_sr` / `new_at_sr`.
- **Saturation** (`dsp/fx/saturate.blood`): `TapeSaturator` (2x), `TapeSaturator4x` (4x), halfband polyphase helpers, `oversample_chain_phase`, `tanh7` / `tanh7_x4` in `fast_math`.
- **Modulation FX** (`dsp/fx/modfx.blood`): `EnsembleChorus` (3-phase BBD-style, modes `Solina`/`JunoI`/`JunoII`/`Custom`, shimmer, Hermite taps), `TapeDrift` (seeded wow/flutter/drift/stereo delay). Both have `step` and `process_buffer`, plus `new_at_sr`.
- **Grit** (`dsp/fx/grit.blood`): `GritFx` combines decimator, bitcrusher, 2x tape saturation, and 2-tap chorus; `step` and in-place `process_buffer`.
- **Spatial** (`dsp/fx/space.blood`): `HouseholderFdnReverb` (8-line orthogonal FDN, predelay, 12-tap early reflections, input HPF, per-line Jot absorption, LFO modulation, 2-band LF damping, `set_params`/`set_size`/`set_lf_damp`/`set_mod_depth`/`set_early_level`), `PingPongDelay` (bandpass + tape warmth). `dsp/fx/convolve.blood`: `Convolver` and `StereoConvolver` (mono, dual-mono, true-stereo LL/LR/RL/RR), block-based overlap-save.
- **Dynamics / mastering** (`dsp/dynamics.blood`): `SidechainDucker`, `TransientShaper`, `GlueCompressor` (SSL-style with 110 Hz sidechain HPF, power-sum link, parallel mix), `measure_lufs`, `LufsStats`, `apply_true_peak_limiter` (192-sample lookahead, 4x true-peak), `master_buffer_lufs`, `master_loop`; `dsp/level.blood`: `ChunkMetrics`, `measure_chunk`, `level_db`.
- **Automation** (`dsp/automation.blood`): `AutoParam` has 9 fixed lanes (`ReeseCutoff`, `ReeseResonance`, `ReeseGrit`, `ReeseMix`, `ReverbSend`, `PitchBend`, `BassRelease`, `DuckDepth`, `GlassGain`); `AutoCurve` has `Linear`, `Exp`, `EaseIn`, `EaseOut`, `Step`; `AutoLanes` advances on the 64-frame quantum. `Score.automate_ns` and `Score.lock_steps` schedule ramps/locks.
- **Mixing graph:** `Studio` is a concrete struct with fixed members: drum rack/shaper/sat, sub/ladder/sat, fixed FM/modal/vocal/pluck/chip pools, Reese, CinemaDrum, Braam, `AutoLanes`, `SwellBank`, riser, ducker, `HouseholderFdnReverb`, `PingPongDelay`, optional `GritFx`, `MonoBassCrossover`, `GlueCompressor`. `Studio.new` constructs one hard-wired delay (dotted 8th from BPM) and reverb. `Studio.render_block_inner` fixes the per-sample signal flow and summing/sends, then `bus -> optional GritFx -> MonoBassCrossover -> GlueCompressor`; there is no node graph, insert routing, or per-channel effect chain API. `Score` exposes only `space(t60, predelay, damp, size)`, `grit_fx(GritSpec)`, `mono_below(hz)`, `sidechain_pump_db`, `master_target`, `tail_fade` on top of that graph.
- **Reusable node-level pieces:** the individual effect/filter/dynamics/saturation/modulation/spatial structs expose `new`/`step`/`process_buffer` and can be instantiated standalone from caller Blood code, but `Studio` does not accept external nodes. `Score.compile_studio()` produces the fixed `Studio`; `Studio.set_events`, `rewind`, `render_block`, `render_block_stems` are public.

### 4. Rhythm and time infrastructure

- `BeatGrid` stores `bpm` (validated > 1, else 120 fallback), `beats_per_bar` default 4, `steps_per_beat` default 4; methods compute beat/bar/bar-beat/bar-step timestamps in integer nanoseconds (rounded). Fields are struct-public, so callers can build other meters as literals.
- `Groove` holds `BeatGrid`, `swing_pct` (clamped 50..75 for `mpc`), `humanize_ms` (clamped 0..8), and `seed`. `swung_step_ns` delays odd 16th steps by `(swing_pct - 50)/50 * step_ns`; `step_time_ns(global_step, track_id)` adds deterministic bipolar jitter from `hash_event_seed`, with downbeats weighted 0.2 and step 0 fixed.
- `Score` pattern lanes (`drums`, `drums_panned`, `bass`, `reese`, `pluck`, `string_plucks`, `chip`) iterate `0..steps_per_bar()` of the single `Groove` grid and index step/velocity strings modulo their lengths. `parse_cell` accepts `X`, `x`, `o`, `1..9`, `a..f` for degrees/velocity; `~` holds a degree, `.` rests; malformed cells are refused. `degree_lane` resolves `~` hold lengths. Drums keep kicks on the straight grid and swing/jitter other roles.
- `Score.lock_steps` writes per-16th parameter locks with optional glide; `Score.automate_ns` schedules start/end ramps with the five curves.
- `Key`/`ScaleKind`/`Chord`/`midi_to_hz`/`Key.degree_midi` provide scales (minor, major, dorian, pentatonic, phrygian, locrian, harmonic minor, diminished), open/rub/tritone/cluster chords, and micro-detune helpers.
- `LoopSpec` defines loop/tail/preroll timing in ns/hz from a `BeatGrid`; `LoopSpec.bars` uses bar multiples.
- No facilities were found for polyrhythm/polymeter, euclidean or algorithmic rhythm generation, rational time signatures beyond the integer `beats_per_bar`/`steps_per_beat` fields, tempo maps/ramps, probability or conditionals on steps, ratchets/flams/tuplets, per-lane independent pattern lengths or clocks, swing other than the MPC odd-16th formula, MIDI-file import/export, or musical notation parsing. `FoleyRatchet` is a drum pad name, not a rhythm operator.

### 5. Rendering, bounce, QA, tests

- **Sample rate / blocks:** `SR = 48000`, `QUANTUM = 64`. `Studio.new` takes no sample rate; `Score` converts all ns using `SR`. Some standalone voices/FX support arbitrary rates (`FmVoice.new_with_rate`/`set_sample_rate`, `ReeseBass.new_with_rate`, `AnalogPolySynth.with_config`, `EnsembleChorus.new_at_sr`, `TapeDrift.new_at_sr`, `CytomicSvf.new_at_sr`, `audio.sfx.Track` caps 8k..192k). `Buffer` carries a `sample_rate`, and WAV/QA/mastering helpers read it, though limiter lookahead/smoother constants are fixed sample counts (192 / 90) and `master_window_lufs` decimates by 16 frames.
- **Kernel:** `Studio.render_block` renders arbitrary requested frame counts; `render_block_inner` splits work at events and 64-frame quantum boundaries, documents bit-identical output across 64/128/4096 block splits, and defines seek semantics (backward seek rewinds, forward seek skips notes while keeping tails). `render_block_stems` emits 14 stems plus per-frame bus gains; `STUDIO_STEM_COUNT = 14`, names in `studio_stem_name`.
- **Bounce:** `Score.compile_studio`; `bounce_raw` (1024-frame chunks, no fades/mastering, room-air pre-master if enabled); `bounce` (edge-guard fades 144/4560 frames, optional tail fade, `master_buffer_lufs`); `bounce_loop` (preroll+loop+tail, additive tail fold, `master_loop` cyclic seam warmth); `bounce_stems` (256-frame chunks, labeled `StemBuffer`s, per-stem mono-bass/glue gain reconstruction, RMS sum target `<= -120 dB`).
- **Mastering:** `master_buffer_lufs` does decimated LUFS search then 4x true-peak brickwall limiting with up to two polish passes; `master_loop` masters across cyclic preroll/postroll; `measure_lufs` reports integrated/max momentary/LRA/true peak/clipped samples; `apply_true_peak_limiter` is public.
- **WAV codec:** in-memory RIFF/WAVE encode/decode with no `Fs`: decode stereo `decode_wav` (mono/stereo 8/16/24/32-bit PCM, 32-bit float, WAVE_FORMAT_EXTENSIBLE), decode mono `decode_wav_mono` (any channel count fold-down), encode stereo `encode_wav_i16`/`i24`/`f32` with fixed-seed TPDF dither for PCM, mono `encode_wav_mono_i16`/`i24`/`f32`, raw interleaved `encode_wav_pcm16` without conversion/dither. Decoder rejects malformed headers, non-finite float samples, block-align mismatches.
- **Determinism:** `splitmix64`, `hash_event_seed(base_seed, track_id, event_idx)`; event seeds derived from `Groove.seed`/track/frame unless explicit; fixed dither RNG seeds in WAV encoders; `Studio.rewind` resets all voice/effect state and control lanes. Tests assert zero heap allocations and block-size bit-identity for the full studio bounce and Wave 4 voices.
- **QA / analysis:** `verify/qa.blood` `analyze_qa`/`analyze_qa_loop` returns `QaReport` with sample rate/frames/duration, integrated & max momentary LUFS, true peak (`dBTP`), LRA, RMS/peak/crest, four Welch FFT bands (20–80, 80–250, 250–4000, 4000–20000 Hz), `<120 Hz` side energy, stereo correlation, DC offset, click count/max step, seam delta/ok, clipped samples, `passed` based on LUFS tolerance, true peak ceiling, correlation >= 0.15, DC < 0.005, no clicks/clipping, seam limit. JSON (`to_json`) and ASCII table (`to_table`), plus `Buffer.stitched_wrap_clicks`.
- **Critic:** `analyze_critic` (`CriticReport`: `bars`, `sub_spread_db` per-bar 20–50 Hz spread, `bar_env_corr` 24-band one-bar-lag spectral envelope correlation, `sharp_transients` >15 dB 1 ms attacks); `Buffer.attack_contrast_db` and `attack_loss_db`; `CriticReport.to_json`.
- **Other analysis/processing:** `YinDetector`, `psola_shift`, `phase_vocoder_stretch`, `phase_vocoder_pitch_shift` in `dsp/speech/vocoder.blood`; `declick` (mono 16k/48k in-place), `VadParams`/`vad_probs_to_segments`/`LiveVadEndpoint`, `SpeechFrames`/`SpeechFramer`/`PauseSegmenter`.
- **Tests:** 408 `test` declarations across 51 files under `pkg/audio/tests/*.blood` and `pkg/audio/sfx/*tests.blood`; includes `zero_alloc_tests.blood` (@budget max_heap_allocs 0, zero buffer copies, block invariance, clip playback), WAV codec, convolution, space, dynamics, QA/critic with real signals (`tests/signals.blood`), SFZ, bounce/stems, groove, specs, voice tests, speech, and sfx bounds/hermetic tests.

### 6. Authoring surface and extensibility

- **Today:** Blood source code constructs a `Groove` (`Groove.straight(bpm)` or `Groove.mpc(bpm, swing_pct)` with `.with_humanize_ms`/`.with_seed`), a `Key`, then `Score.new(groove, key, dur_ns)`, and calls methods such as `drums`, `drums_panned`, `drum_hit`, `modal_hit`, `bass`, `bass_note_ns`, `pluck`, `pluck_chord_ns`, `cue_ns`, `riser_ns`, `sidechain_pulse_ns`, `vocal_note`, `vocal_chord_ns`, `string_pluck`, `string_plucks`, `chip_note`, `chip`, `grit_fx`, `reese_note`, `reese`, `glass`, `glass_chord_ns`, `automate_ns`, `lock_steps`, `swell`, `boom`, `braam`, `space`, `mono_below`, `tail_fade`, `room_air`, `sidechain_pump_db`, `master_target`. Typed specs (`DrumSpec`, `ModalSpec`, `VocalSpec`, `PluckSpec`, `ChipSpec`, `BoomSpec`, `BraamSpec`, `ReeseSpec`, `GlassSpec`, `SwellCue`, `GritSpec`) are struct literals with `.at(...)`/`.ending(...)`. `Rack` presets (`braun_kit`, `warm_analog_sub`, `glass_fm_pluck`, `hardware_foley`, `tension_riser`) expose six macros (`tight`, `warm`, `grit`, `room`, `punch`, `bright`) and `fm_algo`.
- **Pattern mini-language:** two-character cell parsing (`step_ch`, `vel_ch`) with a strict ladder; lanes take step/velocity strings and bar ranges. There is no general text DSL, notation parser, or serialization format for scores.
- **Compilation:** `Score` stores a `Vec<ScheduledEvent>` (14-variant enum) and `Score.compile_studio()` wires it into `Studio.set_events`, which time-sorts events, pre-renders reverse swells, and rewinds. `Studio.render_block` dispatches each event in a closed `match`.
- **Extensibility:** adding voices/events requires modifying `ScheduledEvent`, `Studio.dispatch_event`, and the kernel mix; `AutoParam` is a fixed 9-lane enum; `Studio` fields/pools/sends and `GritSpec` are concrete; `Rack` macros are fixed. Standalone DSP structs are callable outside Studio (e.g., build a custom pipeline with `CytomicSvf`, `TapeSaturator`, `EnsembleChorus`, `GritFx`, `HouseholderFdnReverb`, `PingPongDelay`, `Convolver`, `GlueCompressor`, `apply_true_peak_limiter`). Score-level routing exposes only shared `space`, `grit_fx`, `mono_below`, sidechain pump, and master targets.
- **General graph/DSL layer requirements (from current gaps):** a node/edge abstraction wrapping existing `step`/`process_buffer` structs, arbitrary insert/send routing and channel summing, per-node parameter automation lanes, a time/tempo map independent of the single 16th grid, a parser/serializer for patterns and graphs, and extension points for new voices/events without editing the kernel match.

### 7. Using `pkg/audio` from another Blood package

- In a workspace, add `Dep { name: "audio" }` to `package.blood`; for `audio.sfx`, add `Dep { name: "audio.sfx" }` (and it itself depends on `"audio"`). `audio` and `audio.sfx` declare `caps: []`, so consumers do not need host capability grants for them.
- Blood package docs state: only `name` is required in `package.blood`; `.Blood` sources fetch at the compiler tag, `.Path` names a workspace folder, `.Git` pins repo/tag/branch/rev; for a workspace dependency, consumer `caps` and the dependency's `Dep.caps` must both cover what it declares; tests use `test_deps`; `blood pkg lock` pins contents.
- The `pkg/**` workspace glob includes both `pkg/audio` and `pkg/audio/sfx`. API references use the namespace `audio.<symbol>` and `audio.sfx.<symbol>` (e.g., `site/BeatSound.blood` calls `audio.sfx.Track`).
- Version/source caveats: `pkg/audio/package.blood` has no `version` field; `package.blood` has no `version`/`toolchain` pin. The docs note `.Blood` uses the release tag and that between releases a source build can keep the last version number while `std` changes; matching a non-release build requires pinning a full commit SHA in the dependency source. The installed CLI in this environment reports `blood 0.0.24`. The pinned checkout is branch `dev` at `b6682ab7`; downstream consumers should pin an explicit rev/commit rather than relying on a moving branch.
- No FFI, `std.Unsafe`, or `std.sys.*` usage was found in `pkg/audio` sources; WAV encode/decode runs in memory and callers perform filesystem writes.

## Evidence

One claim per citation (paths relative to the pinned checkout; `path:line`):

- `pkg/audio/package.blood:4` — package name is `audio`.
- `pkg/audio/package.blood:5` — package declares `caps: []`.
- `pkg/audio/sfx/package.blood:4` — subpackage name is `audio.sfx`.
- `pkg/audio/sfx/package.blood:6` — subpackage dependency is `Dep { name: "audio" }`.
- `pkg/audio/README.md:5` — README states no `std.sys.Fs`, in-memory WAV codec, no C FFI, zero warm allocations.
- `pkg/audio/score/score.blood:4` — Score namespace is `audio`.
- `pkg/audio/sfx/track.blood:7` — sfx namespace is `audio.sfx`.
- `pkg/audio/sample/sfz.blood:13` — sample parser is in namespace `audio`.
- `pkg/audio/README.md:8` — README layout starts with `core/`.
- `pkg/audio/README.md:12` — README layout ends with `tests/` (no `sample/` or `sfx/` entry listed).
- `pkg/audio/core/buffer.blood:6` — `SR` is 48000.
- `pkg/audio/core/buffer.blood:9` — `QUANTUM` is 64.
- `pkg/audio/dsp/osc.blood:7` — `OscShape` enum exists.
- `pkg/audio/dsp/osc.blood:50` — `PolyBlepOsc` exists.
- `pkg/audio/dsp/osc.blood:89` — `UnisonSupersaw` exists.
- `pkg/audio/dsp/osc.blood:151` — `WarmSubOsc` exists.
- `pkg/audio/dsp/synth/analog_poly.blood:21` — `ANALOG_DEFAULT_VOICES` is 16.
- `pkg/audio/dsp/synth/analog_poly.blood:409` — `AnalogPolySynth` exists.
- `pkg/audio/dsp/synth/analog_presets.blood:153` — `AnalogPatch.moog_lead_or_bass` exists.
- `pkg/audio/dsp/synth/analog_presets.blood:200` — `AnalogPatch.cs80_brass_pad` exists.
- `pkg/audio/dsp/synth/analog_presets.blood:253` — `AnalogPatch.juno_strings` exists.
- `pkg/audio/dsp/synth/analog_presets.blood:305` — `AnalogPatch.horror_drone` exists.
- `pkg/audio/dsp/synth/fm.blood:1` — FM module is a 4-operator 2x-oversampled SIMD synth.
- `pkg/audio/dsp/synth/fm.blood:9` — `FmAlgo` enum exists.
- `pkg/audio/dsp/synth/fm.blood:26` — `FmOpEnv` exists.
- `pkg/audio/dsp/synth/fm.blood:36` — `FmPatch` exists.
- `pkg/audio/dsp/synth/fm.blood:46` — `FmVoice` exists.
- `pkg/audio/dsp/synth/fm.blood:456` — `FmVoice.trigger_custom` exists.
- `pkg/audio/dsp/synth/modal.blood:6` — `ModalMaterial` enum exists.
- `pkg/audio/dsp/synth/modal.blood:17` — `ModalVoice` exists.
- `pkg/audio/dsp/synth/modal.blood:52` — `modal_material_ratios` returns 16 ratios.
- `pkg/audio/dsp/synth/modal.blood:100` — `ModalVoice.trigger` exists.
- `pkg/audio/dsp/synth/formant.blood:1` — formant module is a 3-band parallel biquad vocal resonator.
- `pkg/audio/dsp/synth/formant.blood:95` — `FormantFilter` exists.
- `pkg/audio/dsp/synth/formant.blood:209` — `VoicePart` exists.
- `pkg/audio/dsp/synth/formant.blood:376` — `VocalVoice` exists.
- `pkg/audio/dsp/synth/pluck.blood:13` — `PluckVoice` exists.
- `pkg/audio/dsp/synth/pluck.blood:1` — pluck module is Karplus-Strong with dispersionless damping.
- `pkg/audio/dsp/synth/chiptune.blood:1` — chiptune module covers pulse, triangle, LFSR noise.
- `pkg/audio/dsp/synth/chiptune.blood:56` — `ChipOsc` exists.
- `pkg/audio/dsp/synth/chiptune.blood:145` — `ChipVoice` exists.
- `pkg/audio/dsp/synth/reese.blood:1` — `ReeseBass` module description.
- `pkg/audio/dsp/synth/reese.blood:157` — `ReeseBass.trigger` exists.
- `pkg/audio/dsp/synth/braam.blood:1` — `BraamHorn` module description.
- `pkg/audio/dsp/synth/braam.blood:119` — `BraamHorn.trigger` exists.
- `pkg/audio/dsp/synth/cinema_drum.blood:1` — `CinemaDrum` module description.
- `pkg/audio/dsp/synth/cinema_drum.blood:147` — `CinemaDrum.trigger` exists.
- `pkg/audio/dsp/synth/drums.blood:1` — `HybridDrumRack` layers WAV transients over synthesized bodies.
- `pkg/audio/dsp/synth/drums.blood:9` — `PadRole` enum exists.
- `pkg/audio/dsp/synth/drums.blood:50` — `PadSynthKind` enum exists.
- `pkg/audio/dsp/synth/drums.blood:69` — `DrumPadConfig` exists.
- `pkg/audio/dsp/synth/drums.blood:189` — `HybridDrumRack.new` pre-allocates 16 pads.
- `pkg/audio/dsp/synth/drums.blood:226` — FoleySlide pad has `synth_kind: None`.
- `pkg/audio/dsp/synth/drums.blood:231` — FoleyRoll pad has `synth_kind: None`.
- `pkg/audio/dsp/synth/drums.blood:292` — clip layer only activates when `ci < clips.len`.
- `pkg/audio/dsp/synth/drums.blood:442` — step plays clip layer via `sinc8_stereo`.
- `pkg/audio/dsp/synth/swell.blood:1` — `SwellBank` renders reverse-reverb swells.
- `pkg/audio/dsp/synth/swell.blood:77` — `SwellBank.new` exists.
- `pkg/audio/dsp/synth/swell.blood:101` — `SwellBank.add` renders pure synth swell.
- `pkg/audio/dsp/synth/swell.blood:212` — `SwellBank.add_from_buffer` accepts caller `Buffer`.
- `pkg/audio/dsp/synth/riser.blood:9` — `TensionRiser` exists.
- `pkg/audio/sfx/track.blood:16` — `Track` is deterministic stereo procedural SFX accumulator.
- `pkg/audio/sfx/synth.blood:1` — sfx synth primitives are procedural on `Track`.
- `pkg/audio/sfx/modal.blood:1` — sfx modal is an 8-mode parallel 2-pole `f64` resonator bank.
- `pkg/audio/sfx/velvet.blood:1` — sfx velvet module provides bowed bass/gong voices on `Track`.
- `pkg/audio/sfx/foley.blood:1` — sfx foley provides calibrated cue levels.
- `pkg/audio/sfx/cinema_sfx.blood:1` — sfx cinema module provides procedural production cues.
- `pkg/audio/score/rack.blood:91` — `KitBank` struct exists.
- `pkg/audio/score/rack.blood:97` — `KitBank.empty()` exists.
- `pkg/audio/score/rack.blood:102` — `KitBank.with_clips` validates lengths.
- `pkg/audio/score/score.blood:49` — `Score.room_air` takes a clip slot and gain.
- `pkg/audio/score/bounce.blood:126` — `mix_room_air_pre_master` mixes a KitBank clip.
- `pkg/audio/score/bounce.blood:170` — `Score.bounce_raw` takes `KitBank`.
- `pkg/audio/score/bounce.blood:182` — `Score.bounce` takes `KitBank`.
- `pkg/audio/score/bounce.blood:205` — `Score.bounce_loop` takes `KitBank`.
- `pkg/audio/score/bounce.blood:259` — `Score.bounce_stems` takes `KitBank`.
- `pkg/audio/sample/sfz.blood:1` — SFZ module parses SFZ v1/v2 subset with no filesystem I/O.
- `pkg/audio/sample/sfz.blood:587` — `parse_sfz` exists.
- `pkg/audio/sample/voice.blood:1` — SFZ player is polyphonic multisample over pre-decoded Buffers.
- `pkg/audio/sample/voice.blood:67` — `SfzPlayer` struct exists.
- `pkg/audio/sample/voice.blood:341` — `SfzPlayer.note_on` exists.
- `pkg/audio/sample/voice.blood:637` — `SfzPlayer.render_stereo_add` exists.
- `pkg/audio/sfx/sampler.blood:1` — sampler mixes pre-decoded `audio.Buffer` clips.
- `pkg/audio/sfx/sampler.blood:98` — `Track.sample` exists.
- `pkg/audio/sfx/sampler.blood:113` — `Track.sample_hit` exists.
- `pkg/audio/sfx/grains.blood:35` — `Track.grains` takes an `audio.Buffer`.
- `pkg/audio/sfx/track.blood:71` — `Track.mix_buffer` mixes an `audio.Buffer`.
- `pkg/audio/sfx/cinema_sfx.blood:528` — `Track.add_cinema_impact_with` accepts transient slices.
- `pkg/audio/dsp/fx/convolve.blood:185` — `Convolver.new` takes an IR slice.
- `pkg/audio/dsp/fx/convolve.blood:320` — `StereoConvolver.from_true_stereo` takes four IR channels.
- `pkg/audio/core/buffer.blood:306` — `decode_wav` decodes RIFF/WAVE bytes to stereo Buffer.
- `pkg/audio/core/buffer.blood:389` — `decode_wav_mono` folds any channel count to mono.
- `pkg/audio/dsp/filters.blood:28` — `CytomicSvf` exists.
- `pkg/audio/dsp/filters.blood:101` — `LadderFilter` exists.
- `pkg/audio/dsp/filters.blood:324` — `Lr8Split` exists.
- `pkg/audio/dsp/filters.blood:375` — `Hp4` exists.
- `pkg/audio/dsp/filters.blood:405` — `MidSideLowCut` exists.
- `pkg/audio/dsp/filters.blood:439` — `MonoBassCrossover` exists.
- `pkg/audio/dsp/filters.blood:480` — `Ladder2x` exists.
- `pkg/audio/dsp/fx/saturate.blood:110` — `TapeSaturator` exists.
- `pkg/audio/dsp/fx/saturate.blood:222` — `TapeSaturator4x` exists.
- `pkg/audio/dsp/fx/modfx.blood:34` — `EnsembleChorus` exists.
- `pkg/audio/dsp/fx/modfx.blood:218` — `TapeDrift` exists.
- `pkg/audio/dsp/fx/grit.blood:14` — `GritFx` exists.
- `pkg/audio/dsp/fx/grit.blood:113` — `GritFx.step` exists.
- `pkg/audio/dsp/fx/grit.blood:172` — `GritFx.process_buffer` exists.
- `pkg/audio/dsp/fx/space.blood:31` — `HouseholderFdnReverb` exists.
- `pkg/audio/dsp/fx/space.blood:175` — `HouseholderFdnReverb.set_params` exists.
- `pkg/audio/dsp/fx/space.blood:208` — `HouseholderFdnReverb.set_lf_damp` exists.
- `pkg/audio/dsp/fx/space.blood:389` — `PingPongDelay` exists.
- `pkg/audio/dsp/dynamics.blood:10` — `SidechainDucker` exists.
- `pkg/audio/dsp/dynamics.blood:66` — `TransientShaper` exists.
- `pkg/audio/dsp/dynamics.blood:105` — `GlueCompressor` exists.
- `pkg/audio/dsp/dynamics.blood:376` — `measure_lufs` exists.
- `pkg/audio/dsp/dynamics.blood:533` — `apply_true_peak_limiter` exists.
- `pkg/audio/dsp/dynamics.blood:697` — `master_buffer_lufs` exists.
- `pkg/audio/dsp/dynamics.blood:707` — `master_loop` exists.
- `pkg/audio/dsp/dynamics.blood:463` — limiter lookahead constant is 192 samples.
- `pkg/audio/dsp/automation.blood:8` — `AutoParam` is a fixed 9-variant enum.
- `pkg/audio/dsp/automation.blood:29` — `AUTO_LANES` is 9.
- `pkg/audio/dsp/automation.blood:46` — `AutoCurve` has Linear/Exp/EaseIn/EaseOut/Step.
- `pkg/audio/dsp/automation.blood:73` — `AutoLanes` is fixed-size.
- `pkg/audio/dsp/automation.blood:103` — `AutoLanes.start` exists.
- `pkg/audio/dsp/console.blood:38` — `Studio` is a concrete console struct with fixed members.
- `pkg/audio/dsp/console.blood:87` — `Studio.new(pump_db, bpm)` has no sample-rate parameter.
- `pkg/audio/dsp/console.blood:125` — Studio constructs ping-pong delay at `beat_ms * 0.75`.
- `pkg/audio/dsp/console.blood:199` — `Studio.set_events` sorts events and pre-renders swells.
- `pkg/audio/dsp/kernel.blood:565` — mix bus sums dry buses and effect returns.
- `pkg/audio/dsp/kernel.blood:568` — optional `GritFx` is in the fixed bus chain.
- `pkg/audio/dsp/kernel.blood:569` — mono-bass crossover follows grit.
- `pkg/audio/dsp/kernel.blood:570` — glue compressor is the final stage.
- `pkg/audio/score/dark.blood:7` — `Score.space` sets shared FDN parameters.
- `pkg/audio/score/voices.blood:206` — `Score.grit_fx` sets bus grit.
- `pkg/audio/score/score.blood:6` — `Score` struct holds a single `Groove`, key, duration, pump, targets, optional room/grit/space/mono/tail.
- `pkg/audio/score/score.blood:25` — `Score.new(groove, key, dur_ns)` is the constructor.
- `pkg/audio/score/score.blood:100` — pattern lanes iterate the grid's steps-per-bar range.
- `pkg/audio/score/score.blood:108` — kicks use straight grid while other roles use swung/jittered time.
- `pkg/audio/score/score.blood:189` — `degree_lane` scans degree strings with hold markers.
- `pkg/audio/core/groove.blood:6` — `BeatGrid` struct exists.
- `pkg/audio/core/groove.blood:8` — `beats_per_bar` defaults to 4.
- `pkg/audio/core/groove.blood:9` — `steps_per_beat` defaults to 4.
- `pkg/audio/core/groove.blood:33` — `step_ns` derives from BPM and steps per beat.
- `pkg/audio/core/groove.blood:65` — `Groove` holds grid, swing, humanize, seed.
- `pkg/audio/core/groove.blood:79` — `Groove.mpc` clamps swing 50..75.
- `pkg/audio/core/groove.blood:88` — `with_humanize_ms` clamps 0..8 ms.
- `pkg/audio/core/groove.blood:97` — `swung_step_ns` delays odd steps.
- `pkg/audio/core/groove.blood:111` — `step_time_ns` applies deterministic per-track jitter.
- `pkg/audio/score/specs.blood:66` — `parse_cell` parses step/velocity characters strictly.
- `pkg/audio/score/specs.blood:8` — degree characters map `1..9` and `a..f`.
- `pkg/audio/score/specs.blood:20` — velocity characters map `X/x/o/1..9/a..f`.
- `pkg/audio/score/dark.blood:154` — `Score.lock_steps` schedules per-step parameter locks.
- `pkg/audio/score/dark.blood:136` — `Score.automate_ns` schedules ramps.
- `pkg/audio/core/harmony.blood:7` — `ScaleKind` enum exists.
- `pkg/audio/core/harmony.blood:25` — `Key` struct exists.
- `pkg/audio/core/harmony.blood:113` — `Chord` struct exists.
- `pkg/audio/score/bounce.blood:37` — `LoopSpec.bars` builds bar-aligned loop specs.
- `pkg/audio/score/bounce.blood:49` — `Score.compile_studio` compiles Score to Studio.
- `pkg/audio/score/bounce.blood:101` — `render_studio_frames` renders in fixed chunks.
- `pkg/audio/score/bounce.blood:114` — bounce chunk size is 1024 frames.
- `pkg/audio/score/bounce.blood:245` — `StemBuffer` exists.
- `pkg/audio/score/bounce.blood:276` — stem bounce block size is 256 frames.
- `pkg/audio/score/bounce.blood:329` — stem sum rounding is reconciled to ~1 ULP.
- `pkg/audio/dsp/kernel.blood:282` — render_block doc states arbitrary block sizes yield bit-identical output.
- `pkg/audio/dsp/kernel.blood:293` — `Studio.render_block` exists.
- `pkg/audio/dsp/kernel.blood:310` — `Studio.render_block_stems` exists.
- `pkg/audio/dsp/kernel.blood:380` — seek semantics documented in code.
- `pkg/audio/dsp/console.blood:156` — `Studio.rewind` resets state for zero-alloc re-bounce.
- `pkg/audio/tests/zero_alloc_tests.blood:75` — test asserts warm full studio bounce has zero allocs/copies.
- `pkg/audio/tests/zero_alloc_tests.blood:137` — test asserts KitBank clip playback is zero-alloc.
- `pkg/audio/tests/zero_alloc_tests.blood:166` — test asserts Wave 4 voices are zero-alloc and block-size invariant.
- `pkg/audio/tests/zero_alloc_tests.blood:257` — test compares 64- vs 1024-frame block output equality.
- `pkg/audio/core/fast_math.blood:237` — `splitmix64_next` PRNG step exists.
- `pkg/audio/core/fast_math.blood:243` — `hash_event_seed` exists.
- `pkg/audio/core/buffer.blood:507` — fixed-seed TPDF dither for 16-bit encoding.
- `pkg/audio/core/buffer.blood:542` — 16-bit WAV encoding description.
- `pkg/audio/core/buffer.blood:543` — `encode_wav_i16` exists.
- `pkg/audio/core/buffer.blood:552` — `encode_wav_i24` exists.
- `pkg/audio/core/buffer.blood:562` — `encode_wav_f32` exists.
- `pkg/audio/core/buffer.blood:572` — `encode_wav_mono_i16` exists.
- `pkg/audio/core/buffer.blood:581` — `encode_wav_mono_i24` exists.
- `pkg/audio/core/buffer.blood:591` — `encode_wav_mono_f32` exists.
- `pkg/audio/core/buffer.blood:603` — `encode_wav_pcm16` exists.
- `pkg/audio/verify/qa.blood:16` — `QaReport` struct exists.
- `pkg/audio/verify/qa.blood:69` — `analyze_qa_loop` exists.
- `pkg/audio/verify/qa.blood:153` — Welch 8192-point FFT section.
- `pkg/audio/verify/qa.blood:230` — QA pass criteria start at LUFS check.
- `pkg/audio/verify/qa.blood:341` — `QaReport.to_json` exists.
- `pkg/audio/verify/qa.blood:373` — `QaReport.to_table` exists.
- `pkg/audio/verify/critic.blood:25` — `CriticReport` struct exists.
- `pkg/audio/verify/critic.blood:253` — `attack_loss_db` exists.
- `pkg/audio/verify/critic.blood:259` — `analyze_critic` exists.
- `pkg/audio/verify/critic.blood:281` — `CriticReport.to_json` exists.
- `pkg/audio/dsp/speech/vocoder.blood:23` — `YinDetector` exists.
- `pkg/audio/dsp/speech/vocoder.blood:156` — `psola_shift` exists.
- `pkg/audio/dsp/speech/vocoder.blood:404` — `phase_vocoder_stretch` exists.
- `pkg/audio/dsp/speech/vocoder.blood:411` — `phase_vocoder_pitch_shift` exists.
- `pkg/audio/dsp/speech/declick.blood:186` — `declick` exists.
- `pkg/audio/dsp/speech/vad.blood:9` — `VadParams` exists.
- `pkg/audio/dsp/speech/pause.blood:178` — `PauseSegmenter` exists.
- `pkg/audio/dsp/level.blood:15` — `ChunkMetrics` exists.
- `pkg/audio/dsp/level.blood:52` — `measure_chunk` exists.
- `pkg/audio/dsp/synth/fm.blood:93` — `FmVoice.new_with_rate` exists.
- `pkg/audio/dsp/synth/reese.blood:67` — `ReeseBass.new_with_rate` exists.
- `pkg/audio/dsp/fx/modfx.blood:62` — `EnsembleChorus.new_at_sr` exists.
- `pkg/audio/dsp/filters.blood:44` — `CytomicSvf.new_at_sr` exists.
- `pkg/audio/sfx/track.blood:27` — `Track.new(duration_ns, sample_rate)` accepts arbitrary rate.
- `pkg/audio/score/score.blood:68` — `Score.drums` is a pattern lane entry point.
- `pkg/audio/score/score.blood:215` — `Score.bass` exists.
- `pkg/audio/score/score.blood:273` — `Score.pluck` exists.
- `pkg/audio/score/score.blood:338` — `Score.pluck_chord_ns` exists.
- `pkg/audio/score/voices.blood:23` — `Score.vocal_note` exists.
- `pkg/audio/score/voices.blood:144` — `Score.chip_note` exists.
- `pkg/audio/score/dark.blood:228` — `Score.braam` exists.
- `pkg/audio/score/specs.blood:85` — `BoomSpec` exists.
- `pkg/audio/score/specs.blood:100` — `BraamSpec` exists.
- `pkg/audio/score/specs.blood:114` — `ReeseSpec` exists.
- `pkg/audio/score/specs.blood:129` — `GlassSpec` exists.
- `pkg/audio/score/specs.blood:163` — `DrumSpec` exists.
- `pkg/audio/score/specs.blood:195` — `VocalSpec` exists.
- `pkg/audio/score/specs.blood:223` — `PluckSpec` exists.
- `pkg/audio/score/specs.blood:257` — `ChipSpec` exists.
- `pkg/audio/score/specs.blood:283` — `GritSpec` exists.
- `pkg/audio/score/rack.blood:7` — `Rack` struct has six macro fields plus FM algo.
- `pkg/audio/score/rack.blood:18` — `Rack.braun_kit` exists.
- `pkg/audio/score/rack.blood:56` — `Rack.hardware_foley` description mentions sampled ElevenLabs/mechanical transients.
- `pkg/audio/dsp/events.blood:9` — `ScheduledEvent` is a closed enum.
- `pkg/audio/dsp/kernel.blood:122` — `dispatch_event` matches every event variant.
- `pkg/audio/dsp/console.blood:199` — `Studio.set_events` takes a sorted event Vec.
- `pkg/audio/sfx/README.md:15` — sfx README lists layer 4 arrangement/mixer as separate (e.g. MixGraph, Ensemble).
- `pkg/audio/sfx/README.md:51` — sfx README example constructs `audio.sfx.Track`.
- `pkg/audio/sfx/README.md:8` — sfx depends downward only on `pkg/audio`.
- `site/BeatSound.blood:1` — site example is built on `pkg/audio` / `audio.sfx.Track`.
- `site/BeatSound.blood:53` — example declares `audio.sfx.Track` parameter in an sfx voice function.
- `docs/guide/packages.md:8` — package manifest example starts with `Package {` and name/deps fields.
- `docs/guide/packages.md:28` — caps description (including `[]` for none).
- `docs/guide/packages.md:29` — workspace dep caps must both cover what a dep declares.
- `docs/guide/packages.md:62` — `.Blood` uses release tag; source builds can pin full commit SHA.
- `docs/guide/packages.md:66` — toolchain pinning section.
- `docs/guide/packages.md:79` — Blood packages lock to release tags and need `blood pkg update` when version changes.
- `workspace.blood:4` — workspace members include `pkg/**`.
- `pkg/audio/core/buffer.blood:300` — decode accepts mono/stereo 8/16/24/32-bit PCM and 32-bit float.
- `pkg/audio/core/buffer.blood:383` — `decode_wav_mono` accepts any channel count.
- `pkg/audio/dsp/filters.blood:1` — filter module description lists SVF, ladder variants, crossover.
- `pkg/audio/dsp/fx/space.blood:2` — spatial module describes `HouseholderFdnReverb`.
- `pkg/audio/dsp/fx/modfx.blood:3` — modulation module describes `EnsembleChorus`.
- `pkg/audio/dsp/fx/modfx.blood:6` — modulation module describes `TapeDrift`.
- `pkg/audio/dsp/fx/grit.blood:2` — grit module describes decimator/bitcrusher/tape/chorus chain.
- `pkg/audio/dsp/fx/saturate.blood:1` — saturate module description lists 2x/4x oversampled saturators.
- `pkg/audio/dsp/dynamics.blood:1` — dynamics module description lists ducker/shaper/glue/LUFS/limiter.
- `pkg/audio/dsp/fx/convolve.blood:2` — convolution module describes mono/stereo convolvers with true-stereo IR support.

## Conflicts / Not Found

- **Stale path reference:** `pkg/audio/core/fft.blood:5` and `pkg/audio/tests/vocoder_tests.blood:1` refer to `dsp/vocoder.blood`, but the file is at `pkg/audio/dsp/speech/vocoder.blood:1` (namespace `audio`, confirmed by its header).
- **README layout omission:** `pkg/audio/README.md:7` lists `core/`, `dsp/`, `score/`, `verify/`, `tests/` but does not list the present `pkg/audio/sample/` and `pkg/audio/sfx/` directories.
- **Layer-4 references not found:** `pkg/audio/sfx/README.md:15` names `MixGraph` and `Ensemble` as separate layer-4 facilities; a repository-wide search found no definitions of either (only README mentions and `EnsembleChorus`/`EnsembleMode` in `modfx.blood`).
- **No bundled sample assets found:** a `find` for `*.wav` and `*.sfz` across the checkout returned no files, so all `KitBank`/`SFZ`/sampler audio must be supplied by callers in memory. The `Rack.hardware_foley()` description refers to sampled ElevenLabs/mechanical transients, but the rack itself only stores macros (`pkg/audio/score/rack.blood:56`); clips come from `KitBank`.
- **No rich rhythm constructs found:** repository searches in `pkg/audio` for euclidean, polyrhythm/polymeter, tuplet, tempo map, probability, and ratchet operators found only the `FoleyRatchet` pad role and prose comments; no parser/generator for these rhythms exists.
- **No general score/graph DSL found:** only `parse_cell` (`pkg/audio/score/specs.blood:66`) and the sample-oriented `parse_sfz` (`pkg/audio/sample/sfz.blood:587`) parse text; no score text format, node graph type, or serialization format was found in `pkg/audio`.
- **`audio` package version:** `pkg/audio/package.blood` has no `version` field; the root `package.blood` also has no version/toolchain pin. `blood --version` reported `0.0.24 (store vintage #e480e909)`, while the pinned checkout is branch `dev` at `b6682ab7`; docs warn release-tag `.Blood` deps can diverge from in-between source builds (pin a commit SHA in that case).

## [inference] Gap list

The following are observations about gaps relative to the stated app goal, not implementation proposals in this document:

- No text DSL or serialization layer for agents to author/iterate scores as files: score authoring currently requires writing Blood code against `Score`/`*Spec`; only cell-grid mini-parsing exists.
- No arbitrary graph/routing/pipeline for effects: `Studio` hard-codes one console layout and a small set of global controls (`space`, `grit_fx`, `mono_below`); reusable DSP structs are not composable through a node graph or per-track chain.
- No sample-free enforcement boundary in types: `KitBank` is threaded through every `Score.bounce*` and the drum rack, `room_air` is a `Score` field, and `score`/`sfx` share the same package with SFZ/sampler modules; there is no distinct pure-synthesis surface excluding sample slots.
- Fixed-48 kHz `Studio`/`Score` render path: standalone voices support other rates, but the console, bounce, reverb/delay, mastering lookahead constants, and `Score` ns conversion assume 48 kHz.
- Rhythm is limited to a single 16th-note grid with MPC odd-step swing and seeded jitter; no tempo maps, polyrhythm/polymeter, rational/tuplet grids, euclidean/probability/ratchet/trigger-condition generation, or per-lane clocks.
- Automation has 9 fixed `AutoParam` lanes and no tempo/transport/mixer-wide automation graph; modulation is per-voice only with fixed routing.
- Extensibility requires editing closed enums/matches (`ScheduledEvent`, `AutoParam`, kernel dispatch); no plugin/voice/node registration interface or external instrument definition.
- MIDI/notation import-export, score file formats, and stem-level authoring beyond fixed `Studio` stems are absent.
- Sample-rate-agnostic `master_buffer_lufs` behavior is not uniform because limiter lookahead/smoothing constants and 16-frame decimation are fixed sample counts rather than scaled by `sr`.
- Largest test coverage is on DSP invariants, zero-allocation, QA/critic, and fixed Score lanes; no tests exist for (absent) graph composition, tempo maps, polyrhythm, or generic DSL parsing.

## References

- Pinned source checkout: `/home/gec/Projects/Other/blood` at `b6682ab73230ad0c31f378f0ee7a17f05521fdb8` (branch `dev`).
- Key files: `pkg/audio/package.blood`, `pkg/audio/README.md`, `pkg/audio/sfx/package.blood`, `pkg/audio/sfx/README.md`, `pkg/audio/core/groove.blood`, `pkg/audio/core/buffer.blood`, `pkg/audio/core/fast_math.blood`, `pkg/audio/core/harmony.blood`, `pkg/audio/core/resample.blood`, `pkg/audio/dsp/osc.blood`, `pkg/audio/dsp/filters.blood`, `pkg/audio/dsp/dynamics.blood`, `pkg/audio/dsp/automation.blood`, `pkg/audio/dsp/events.blood`, `pkg/audio/dsp/console.blood`, `pkg/audio/dsp/kernel.blood`, `pkg/audio/dsp/fx/{convolve,grit,modfx,saturate,space}.blood`, `pkg/audio/dsp/synth/*.blood`, `pkg/audio/dsp/speech/*.blood`, `pkg/audio/sample/{sfz,voice}.blood`, `pkg/audio/score/{score,rack,specs,voices,dark,bounce}.blood`, `pkg/audio/verify/{qa,critic}.blood`, `pkg/audio/sfx/*.blood`, `pkg/audio/tests/*.blood`.
- Primary docs consulted: `docs/guide/packages.md`, `workspace.blood`, `site/BeatSound.blood`.
- Command evidence: `blood --version` -> `blood 0.0.24 (store vintage #e480e909)`; `find` for `*.wav`/`*.sfz` -> no matches; grep test declarations -> 408 `test` declarations in 51 files under `pkg/audio/tests` and `pkg/audio/sfx`.
