# Audio Analysis, Verification, and Visualization for Agent Self-Review

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

Research date: **2026-12-27**. All URLs accessed 2026-12-27 unless noted. Bracketed numbers refer to [References](#references). Statements labelled **(secondary)** or **(inference)** are not primary-source facts. Proposed thresholds are explicitly labelled as project policy, not standards.

## Answer

1. **Build the "agent audition report" around three layers, not one.**
   - **Hard audio safety and delivery layer:** BS.1770/EBU R 128 loudness, true peak, sample peak, RMS, crest/PLR, clipping/full-scale runs, DC offset, silence, duration/tail, format. These are the only metrics suitable for mandatory gates.
   - **Ground-truth musical layer:** compare the rendered audio against the score/pattern and per-track stems the engine already knows: scheduled-vs-rendered event onsets, missing/extra events, timing offsets, note pitch/tuning on isolated voices, per-bar/per-stem loudness, band balance, tail cut-off. In a sample-free system this is more reliable than blind transcription, key finding, beat tracking, or source separation.
   - **Advisory layer:** spectral descriptors, estimated key, estimated tempo, HPSS noise/harmonic balance, audio embeddings/captioning. Report them; do not gate musical correctness on them.

2. **Loudness numbers that matter.** ITU-R BS.1770-5 (11/2023, in force) defines K-weighted, gated loudness with 400 ms blocks, 75% overlap, absolute gate −70 LKFS, relative gate −10 dB; M=400 ms ungated, S=3 s ungated, I=gated, LRA=10th–95th percentile with a −20 LU relative gate and −70 LUFS absolute gate [1][2][3][4]. True peak is defined in the continuous-time waveform and estimated by oversampling: 4× at 48 kHz (to 192 kHz) with a low-pass FIR; dBTP is relative to full scale [1, Annex 2]. Peak-sample meters can under-read badly (e.g. 3 dB at fs/4, much worse near fs/2) [1, Annex 2 Attachment 1]. Peak-sample, true peak, RMS, crest factor, and PLR are different things; store each explicitly with units.

3. **Loudness targets are contextual.** EBU R 128's −23.0 LUFS target is a broadcast production target, not a music-release target. Spotify's published guidance (2026) normalizes to −14 LUFS and recommends mastering around −14 LUFS integrated, keeping true peak below −1 dBTP, or below −2 dBTP if the master is louder than −14 LUFS [26]. FFmpeg `loudnorm` defaults to −24 LUFS / LRA 7 LU / −2 dBTP, which matches neither [7]. Make target, tolerance, and ceiling explicit project policy. EU/EBU tolerances from different contexts must not be conflated: ±0.2 LU is R 128 QC measurement tolerance, ±0.1 LU is the EBU Tech 3341 meter minimum-requirement test tolerance, ±0.3 dB is R 128's true-peak measurement tolerance for 20 kHz-limited signals, and +0.2/−0.4 dBTP is Tech 3341's true-peak test tolerance [2][3].

4. **Spectral/tonal metrics are directional, not pass/fail.** STFT, spectral centroid/rolloff (default 85% energy)/flatness (0 = tonal-like … 1 = white-noise-like)/flux, chroma, tuning, and key estimates are mature and useful [13][15]. But key profiles are repertoire-dependent (Krumhansl, Temperley, Shaath, EDM-specific `edma`/`bgate`, etc.) [15][20], polyphonic mixes conflate notes into chroma, and monophonic F0 trackers (YIN, pYIN, CREPE) are not chord analyzers [14][18]. Use them to explain *what changed* ("more high-mid energy", "brighter centroid", "tuning +7 cents on lead stem") and to compare against the previous render/reference; for correctness, check the known score and isolated stems.

5. **Rhythm checks should be score-driven, not beat-tracker-driven.** Tempo estimation has half/double and metrical-level ambiguity [13][15][22]. The engine knows exact event times, swing, humanization, and tempo map. Compare scheduled events with rendered onsets per stem (missing, extra, latency/offset distribution) and report estimated tempo/key as advisory sanity checks. MIR evaluation conventions are useful tolerance anchors: note onset ±50 ms, pitch ±50 cents, offset within max(20% of note duration, 50 ms), beat F-measure ±70 ms, onset F-measure ±50 ms [22]. `mir_eval` itself is an evaluation library, not a render matcher, but its bipartite matching approach is a good model for event matching.

6. **Tooling reality (2026-12-27).**
   - **FFmpeg** is the strongest single CLI for loudness/true peak/levels/silence plus spectrogram/waveform PNGs; enable `peak=true` explicitly (peak mode defaults to `none`) [7]. License is LGPL-2.1+ base, GPL if built with GPL parts [8].
   - **SoX** remains useful for classic time-domain stats (`stat`, `stats`), flat-factor/peak-count clipping heuristics, and PNG spectrograms, but reports crest factor as a linear ratio and has no true-peak measurement in the classic man page [10].
   - **pyloudnorm 0.2.0** (MIT, released 2026-01-04) implements BS.1770-4 integrated loudness and a Tech 3342-based LRA; its docs do not advertise true-peak measurement, so pair it with another meter [11].
   - **librosa 1.1.0** (ISC, released 2026-12-14, Python ≥3.13) is the most practical Python MIR toolkit for spectral/chroma/onset/pitch/DTW/display [12][13]. Its `load` defaults to 22,050 Hz mono; use `sr=None, mono=False` for full-band/level work [13].
   - **Essentia** (AGPL-3.0-only, commercial license offered; newest tagged official release is pre-release 2.1 beta5 from 2019, with 2026 PyPI dev builds) has strong tonal/rhythm algorithms, but copyleft and beta-branch status matter [15].
   - **aubio** is GPL-3.0-or-later; PyPI release 0.4.9 dates to 2019 even though the repo has 2026 commits [16].
   - **madmom** is not a safe default: PyPI 0.16.1 is from 2018, the repo's main version is `0.17.dev0`, model files are CC BY-NC-SA 4.0 (noncommercial), and NumPy/Python compatibility fixes were still open in 2026 [17].
   - **Rust:** `ebur128` 0.1.11 (MIT, 2026-10-26) implements M/S/I, LRA, and true peak and its README says it passes all EBU Tech 3341/3342 tests [31]. Pair it with `rustfft`/`realfft`, `symphonia` or `hound`, `rubato`, and `plotters`/`image`. No crate named `audio_analysis` or `audio-analysis` exists on crates.io, and high-level Rust MIR crates are young/low-adoption; do not put them in the gate path without independent validation [31].
   - **ML/audio-language models:** CLAP and Qwen2-Audio are useful for coarse semantic/advisory checks only. Benchmarks and 2026 hallucination studies show substantial reliability limits; Qwen2-Audio's own README says models perform best on clips under 30 seconds [27][28][29].

7. **Sample-free synthesis changes the analysis strategy substantially.** It supplies ground truth (score/pattern events, synth parameters, per-track stems, exact schedule), so blind MIDI extraction, source separation, beat tracking, and key detection are mostly unnecessary for QA. It does **not** remove the need for audio measurement: loudness normalization, intersample peaks, clipping, DC, aliasing, phase cancellation, limiter artifacts, and balance bugs exist in fully synthesized audio. Deterministic offline rendering also enables bit-exact determinism tests plus tolerance-based audio regression tests.

8. **Reporting shape.** Emit schema-versioned JSON as the canonical output, with explicit units, analyzer versions, render hashes, validity flags (`null` when a metric is not defined for a short clip), per-bar/section findings, per-stem metrics, and a deterministic short text summary generated from the same findings. Attach PNG/SVG visual artifacts (spectrogram, waveform, loudness curve) but keep them out of pass/fail assertions. See [Design implications](#design-implications).

## Evidence

### 1. Loudness, peaks, levels, clipping, DC, silence

**ITU-R BS.1770-5 (11/2023).** The recommendation is in force (approved 2023-11-22) and specifies Annex 1 (≤5 main channels), Annex 2 (true peak), Annex 3 (advanced speaker layouts), Annex 4 (object-based audio) [1].

- Algorithm stages: K-weighting (head shelving filter + high-pass RLB filter), per-channel mean-square, channel-weighted sum, gating [1, Annex 1]. LFE is excluded. Weights for L/C/R = 1.0, Ls/Rs = 1.41 (~+1.5 dB) [1, Table 3]. A 997 Hz (nominally "1 kHz") 0 dBFS sine in L/C/R reads −3.01 LKFS because of the −0.691 constant [1].
- Gating: 400 ms gating blocks, 75% overlap (100 ms hop); absolute threshold −70 LKFS, then relative threshold 10 dB below the absolute-gated loudness; incomplete final blocks are discarded [1, Annex 1; 3 §2.3].
- BS.1770 warns the algorithm is suitable for typical broadcast programmes but "not, in general, suitable ... to estimate the subjective loudness of pure tones" [1, Annex 1]. Still use sine-wave vectors for meter calibration, not as a model of music.
- **Momentary** = 0.4 s sliding rectangular window, ungated; **Short-term** = 3 s sliding window, ungated; **Integrated** = gated per BS.1770. EBU Mode updates at ≥10 Hz for M/S and ≥1 Hz for I; display precision at most 1 decimal [3 §2.1–2.2, §2.8].
- **Loudness Range (LRA)** uses 3 s windows sampled at ≥10 Hz, absolute gate −70 LUFS, relative gate −20 LU (relative to the absolute-gated loudness), and the difference between the 10th and 95th percentiles [4 §2]. It is macroscopic loudness variation, "should not be confused with ... crest factor" [4 §2]. During the first 60 s of measurement a meter must indicate LRA is not yet stable [3 §2.4]. Fade-outs and isolated loud events are intentionally down-weighted by the percentiles [4 §2].
- **True peak (BS.1770 Annex 2).** True peak is the maximum positive/negative continuous-time waveform value, which may exceed the largest sample [1, Annex 2]. Reference procedure at 48 kHz: optionally attenuate 12.04 dB for integer headroom (unnecessary in float), 4× oversample to 192 kHz, low-pass FIR interpolate, absolute value, convert to dBTP (add back 12.04 dB if attenuated); higher input rates need proportionally less oversampling [1, Annex 2 §1–3]. The informative attachment gives worst-case under-read `20·log10(cos(π·f_norm/n))`: at 4×, ~0.554 dB for f_norm=0.45 and ~0.688 dB at Nyquist [1, Annex 2 Attachment 1]. The handbook text also gives a 48-tap, 4-phase FIR example and notes that meters using ≥192 kHz oversampling should report dBTP [1, Annex 2].
- **Why sample peak is insufficient:** the Annex 2 attachment notes peak-sample meters can under-read a quarter-rate tone by 3 dB depending on phase, severely under-read near Nyquist, and miss transient overloads; signal processing after metering (filtering, sample-rate conversion, lossy encoding) can raise peaks [1, Annex 2 Attachment 1]. EBU R 128 sets production true-peak ceiling −1 dBTP, measurement tolerance ±0.3 dB for 20 kHz-limited signals; some codecs/distribution need lower ceilings (Tech 3343 cites −2 dBTP for MPEG-1 Layer II / AC-3 examples) [2][5].
- **True-peak compliance test tolerances (EBU Tech 3341 Table 1):** M/S/I expected ±0.1 LU on test signals 1–14; true-peak signals 15–23 accepted +0.2/−0.4 dBTP [3 §2.6, Table 1]. Tech 3342 LRA tests use ±1 LU [4, Table 1]. These are meter conformance tests, not composition targets.
- **Loudness normalization targets.** EBU R 128: programme loudness −23.0 LUFS; ±1.0 LU allowed in practice (e.g. live), ±0.2 LU for QC measurement tolerances; higher/lower target only as signalled exception [2, recommends h–l]. EBU R 128 s2 (v2 2021 consulted; v3 Nov 2023) says streaming should normally stay −23 LUFS, with an interim distribution range −20 to −16 LUFS where metadata/gain management is absent [6, recommends e–h]. Spotify's 2026 artist documentation normalizes playback to −14 LUFS, recommends masters at −14 LUFS integrated, below −1 dBTP, and below −2 dBTP if louder than −14 LUFS; it also explains that positive gain is capped to leave 1 dB of lossy-encoding headroom [26].
- **Short clips.** Integrated loudness is built from 400 ms gating blocks, and incomplete final blocks are dropped [1][3]. Matchering's 2.1.0 report implementation explicitly notes clips under 400 ms can have a true peak while loudness is `None` (and measures mono as dual mono, before quantization/encoding) [25, CHANGELOG]. LRA should be flagged unstable under 60 s [3]. For loops, one-shots, and very short sections, use M/S or a documented short-window RMS, or omit integrated/LRA rather than reporting a misleading number.
- **Mono/dual-mono semantics.** BS.1770 sums channel powers. `loudnorm`'s `dual_mono=true` treats a mono input as intended for stereo playback; FFmpeg documents that otherwise "its EBU R128 measurement will be perceptually incorrect" in that use case [7]. Matchering measures mono as dual mono [25]. The report must state `channel_layout`, `mono_as_dual_mono`, and whether metrics are per-stem or summed mix.

**RMS, crest factor, PLR, headroom, clipping, DC, silence.**

- **RMS** is unweighted average signal power (`20·log10(sqrt(mean(x²)))` dBFS), not loudness. SoX `stat`/`stats` provide RMS, peak, RMS peak/trough over a short window (default 50 ms), DC offset, crest factor, flat factor, and peak count [10]. FFmpeg `astats` provides per-channel/overall peak, RMS, crest factor, DC offset, flat factor, peak count, noise floor, zero-crossing rate, etc. [7, §8.59].
- **Crest factor:** define it in the report as `sample_peak_dbfs − rms_dbfs` (dB). SoX explicitly reports crest factor as a linear peak/RMS ratio, "not in dB" [10]; normalize before comparing tools.
- **PLR (peak-to-loudness ratio):** EBU Tech 3343 describes PLR as the difference between peak level and loudness level, a measure of micro-dynamics [5 §3.1, §9.3.1]. Compute `plr_lu = true_peak_dbtp − integrated_lufs`; it combines gate-dependent loudness with peak behavior, so report both constituents.
- **Clipping:** sample-domain clipping is best flagged by runs of consecutive samples at full scale / flat-topped plateaus. SoX documents `Flat factor` (flatness at peaks) and `Pk count` (number of occasions at min/max), explicitly saying peak count near 1 increases confidence audio has not been clipped [10]. FFmpeg `astats` exposes `Peak_count`, `Abs_Peak_count`, `Flat_factor`. A true-peak exceedance above the configured ceiling is a separate finding even when sample peak ≤ 0 dBFS [1][2]. Measure on pre-quantization float and on the exported file: quantization/dither can change peaks [25].
- **DC offset:** mean sample amplitude; SoX `stat` calls it "Mean amplitude" and notes non-zero indicates DC offset, removable with `dcshift` [10]; FFmpeg `astats` exposes `DC_offset`; `dcshift` notes DC offset reduces headroom [7]. No EBU/ITU music threshold was found; an initial warning threshold of `|DC| > 0.001 FS` (~−60 dBFS) is a proposed policy, not a standard.
- **Silence:** FFmpeg `silencedetect` flags regions whose volume stays at/below `noise` (default −60 dB, or 0.001 amplitude) for at least `duration` (default 2 s), per-channel optionally [7, §8.107]. For music, thresholds are project policy: leading silence before intended start, trailing tail loss, internal gaps longer than score rests (and internal gaps where no rest was scheduled), and abrupt fade/tail cut-off. `silencedetect` should be treated as a candidate generator; verify against score/section expectations.

### 2. Spectral and tonal analysis

**STFT and frame choice.** `librosa.stft` computes DFTs over overlapping Hann-windowed frames; defaults `n_fft=2048`, `hop_length=win_length//4`, Hann window, `center=True`; output shape `(1+n_fft/2, n_frames)` [13]. With 48 kHz material, 2048 samples = 42.7 ms (frequency resolution 23.4 Hz before window effects); 4096 = 85.3 ms (11.7 Hz); hop 512 = 10.7 ms. The docs explicitly describe the time-frequency localization tradeoff [13]. Record `sr`, `n_fft`, `hop_length`, `window`, and magnitude/power convention in the report; feature values are not comparable across configurations.

**Spectral features** (all inexpensive and explainable, but genre/production dependent):

| Feature | Definition / defaults | Use | Caveat |
|---|---|---|---|
| Spectral centroid | Magnitude-weighted mean frequency per frame [13] | Brightness trend; compare render to previous/reference | Noise or a strong cymbal moves it; not quality |
| Spectral rolloff | Frequency below which `roll_percent` of energy lies; default 0.85 [13] | Bandwidth / top-end extent | Sensitive to narrowband content and analysis window |
| Spectral flatness | Geometric/arithmetic mean ratio, 0–1; high = white-noise-like, low = tonal; often converted to dB [13] | Rough "noisy vs tonal" balance | Depends on `amin`, power spectrum, band; not a harmonic/noise separation |
| Spectral flux / onset strength | `mean_f max(0, S[f,t] − S_ref[f,t−lag])`; default log-power mel spectrogram, local-max frequency filtering; or complex-domain mode using phase continuity [13] | Transient/onset evidence, texture change | Percussive/noisy passages dominate; threshold parameters are data-dependent |
| Chroma (STFT/CQT/CENS/VQT) | 12 pitch-class energy profile; `chroma_cqt` supports tuning offset, `n_chroma`, per-column normalization [13] | Key/chord/harmony trend, transposition checks | Polyphonic mixes blur pitch classes; timbre and harmonics leak; use tuning correction |
| Tuning | `estimate_tuning` returns deviation as a fraction of a bin; Essentia `TuningFrequency` returns Hz and cents relative to 440 Hz [13][15] | Verify A4/detune intent on stems | Reliable with strong harmonic peaks; noisy/short/percussive material is poor |

**Key detection.** The Krumhansl-Schmuckler approach correlates a 12-element pitch-class salience vector (originally note durations) with 24 major/minor key profiles derived from listener ratings, choosing the highest correlation [20]. Temperley's 1999 re-examination and later work show that key profiles and inputs matter, and Essentia exposes Krumhansl, Temperley, Shaath, Noland, `edma` (electronic dance music), `bgate`, etc., plus `strength` and `firstToSecondRelativeStrength` [15][20]. Essentia's own docs note `edma` is specifically for EDM and that profiles are repertoire-dependent; its default is `bgate` [15]. Therefore key estimation on a full mix is advisory: short vamps, modal/ambiguous harmony, relative major/minor, and non-Western tonality make a single label unreliable. If the score declares a key, report estimated key plus margin as a diagnostic, not an error. If the task is "is this in C minor," check the score/notes and use stem/chroma evidence, not a single full-mix key label.

**Pitch detection.**

- **YIN** computes a normalized difference function (autocorrelation-based) over frames, selects the first trough below `trough_threshold`, and refines with parabolic interpolation; librosa recommends fmin≈C2 (65 Hz), fmax≈C7 (2093 Hz), default 2048-sample frames (~93 ms at 22,050 Hz) [13][14].
- **pYIN** builds YIN candidate probabilities and applies Viterbi decoding to estimate the most likely F0 sequence plus voicing flags/confidence [13][14].
- **CREPE** is a CNN operating on the time-domain waveform; its paper targets monophonic F0 estimation and reports performance comparable to or better than pYIN [18]. The README says it is a monophonic pitch tracker, defaults to 10 ms steps, resamples input to 16 kHz (trained at 16 kHz), supports WAV input only in the packaged tool, and is dominated by vocal/instrument training datasets [18]. TensorFlow/Keras dependency cost is real.
- **`piptrack`** finds thresholded, parabolically interpolated STFT peaks per frame, returning pitch candidates and magnitudes, not assigned notes [13]. Useful for partial tracking/inharmonicity/tuning; not a full polyphonic transcription.
- **Polyphony caveat:** YIN/pYIN/CREPE estimate one F0 per frame; chords, doubled vocals, kick+bass overlap, and dense mixes invalidate that model. For polyphonic audio-to-MIDI, Spotify's **Basic Pitch** (Apache-2.0; `basic-pitch` PyPI 0.4.0, 2024-08-16) jointly predicts onsets, multipitch, and note activations and supports polyphonic instruments, but its README says it "works best on one instrument at a time" [19]; the TypeScript sibling confirms stereo is downmixed to mono and audio resampled to 22,050 Hz [19]. Its ICASSP 2022 paper reports strong lightweight instrument-agnostic transcription, not perfect accuracy [19]. Use per stem and only as fallback when symbolic events are missing.

**Harmonic vs noise balance.** Spectral flatness is the simplest continuous "noisy vs tonal" indicator [13]. HPSS (Fitzgerald 2010; librosa `effects.hpss`) median-filters the spectrogram across time and frequency and applies masks; librosa exposes kernel size, mask margin, soft-mask power, and returns harmonic/percussive waveforms [21][13]. Fitzgerald's paper explicitly notes guitar/piano attacks are captured by the percussive component and some drum traces appear in the harmonic component because the method assumes stable-pitch harmonic sources [21]. So an HPSS harmonic/percussive energy ratio is a useful texture diagnostic on stems, but not ground truth and not a reason to discard real attacks.

### 3. Rhythm, events, and alignment to the score

**Onsets.** `librosa.onset.onset_strength` defaults to spectral flux on a log-power mel spectrogram with vibrato-suppressing local-max reference; `mode="complex"` models energy and phase trajectory [13]. `onset_detect` peak-picks a normalized envelope (default) and can backtrack to preceding energy minima; its tutorial notes it may select points on the rising edge rather than the exact peak [13]. Frame quantization limits precision: hop 512 at 48 kHz = 10.7 ms; hop 512 at 22,050 Hz = 23.2 ms. For score-driven checks, use the score's own expected onset and compute a local envelope/attack feature around it rather than relying only on global peak-picking.

**Tempo and beats.** `librosa.beat.beat_track` follows Ellis's dynamic-programming tracker: onset strength → tempo from autocorrelation → peak picking consistent with tempo; `start_bpm` defaults to 120 with a tempo prior when supplied [13]. `librosa.feature.tempo` uses autocorrelation with a pseudo-log-normal tempo prior by default [13]. Essentia's `RhythmExtractor2013` (`multifeature` or `degara`) outputs bpm, beat ticks, confidence (0 for `degara`), a list of BPM estimates, and beat intervals; its documentation states it requires 44,100 Hz input to work correctly [15]. `mir_eval.beat` explicitly notes that beat metrics compare at different metrical levels "to deal with the ambiguity of tempo" [22]. Therefore:
- Do not report a single estimated BPM as "the" tempo; report candidates and note integer-ratio ambiguity (half/double).
- Use the score tempo map for schedule checks, and treat estimated BPM as a sanity check/trend.
- If human swing/shuffle/humanization exists, check against the intended groove offsets, not a straight 50% grid.

**Score/pattern alignment in a sample-free engine.** This is primarily a *symbolic-vs-audio* problem, not a blind MIR problem:

1. **Symbolic schedule check (source of truth):** from the engine's event log, verify each pattern event resolves to a valid voice/instrument, non-negative duration, correct bar/beat quantization, tempo-map mapping, swing/humanization policy, choke/voice-stealing behavior, and expected total duration. This is deterministic and needs no audio. Report offsets vs nominal grid (`scheduled_offset_ms`).
2. **Rendered-onset check per stem:** for each stem (or pre-master bus), compute onset strength/energy envelope; around each scheduled event (`expected_time ± window`), locate the rendered attack; match expected to detected events using maximum bipartite matching (as `mir_eval` does for notes [22]). Report `matched`, `missing`, `extra`, offset distribution (`p50`, `p95`, `max`, per-bar worst offenders), and note attack latency calibration per instrument preset.
3. **Polyphony:** on chords or dense stems, onset peaks merge; prefer per-voice/per-instrument stems, or verify note presence via score-driven partial energy near the expected f0/harmonics. Do not pretend full-mix onset detection separates simultaneous notes.
4. **Reference tolerances:** MIREX/mir_eval note matching conventions are onset ±50 ms, F0 ±50 cents, offset within max(0.2×reference duration, 0.05 s), and they ignore offset when `offset_ratio=None` [22]. For a fixed electronic grid in a sample-free engine, 50 ms is extremely loose; a tighter project tolerance (e.g. p95 ≤ 10 ms for percussive events, calibrated per preset) is reasonable. Use 50 ms only as the generic MIR-level tolerance.
5. **DTW:** `librosa.sequence.dtw` supports subsequence matching, step-size weights, and Sakoe-Chiba band constraints [13]. Use DTW only to diagnose *intended* timing differences (rubato, humanization, tempo change) or to align two unlike recordings; never let DTW hide a fixed-grid scheduling regression. Check raw offsets first.
6. **Transient integrity:** no standard metric was found. Practical proxies (proposed): attack contrast for each event (short-window peak RMS, e.g. first 5–30 ms after scheduled onset, minus body RMS 50–200 ms after), envelope-shape difference vs the preset's golden event, true-peak/short-term-loudness ratio, and altered onset-strength/spectral flux at scheduled hits. Envelope comparison is more direct than global crest factor.
7. **Tail/decay integrity:** compute last frame above a silence threshold and compare with the expected final release/reverb tail; flag both abrupt cut-off (energy ends at file boundary) and excessive trailing silence. Matchering's report treats loudness as undefined below 400 ms while true peak remains valid, reinforcing that short/edge regions need null-aware metrics [25].

**MIDI extraction from render.** Treat it as a diagnostic when the symbolic score is unavailable or to validate a preset's pitch: run Basic Pitch per stem/instrument (not on the full mix), then compare notes using mir_eval-style tolerances [19][22]. It will miss quiet notes, merge fast passages, and confuse percussion; on full polyphonic mixes it is not an oracle. For a sample-free app, use the already-known pattern events instead of transcribing them back.

**Stem-by-stem analysis.** If renderer stems exist, analyze each stem separately for loudness, true peak, clipping, DC, silence, onset timing, tuning, and band balance. Full-mix analysis answers "what will the listener hear?"; stem analysis answers "which part caused it?". When only a mix exists, source separation (e.g. Demucs) is an estimate: HT Demucs reports 9.00 dB SDR on MUSDB HQ test; the repo was archived Jan 1 2025 (fork processes only important bug fixes), and even its README warns automatic stem rescaling to avoid clipping "can ... break the relative volume between stems" and that the 6-stem piano model has artifacts/bleeding [24]. Do not rely on separation for level or correctness claims when direct stems are available.

### 4. Libraries, licenses, maintenance, performance

Versions reflect PyPI/GitHub/crates.io metadata observed 2026-12-27. GitHub repository "latest commit" dates come from commit Atom feeds; treat as point-in-time snapshots.

| Tool / library | Version & date | License | Strengths | Caveats for agent QA |
|---|---|---|---|---|
| **FFmpeg** (CLI/filters) | Current ffmpeg.org docs accessed 2026-12-27; no single version claimed | LGPL-2.1+ base; GPL if built with GPL parts [8] | `ebur128` (I/M/S/LRA, peak sample/true), `loudnorm` (target IL/LRA/TP, JSON stats), `astats`, `aspectralstats`, `silencedetect`, `showspectrumpic`, `showwavespic` [7] | `ebur128` peak mode default `none`; must pass `peak=true` or `peak=sample`; true-peak requires libswresample build [7]. `loudnorm` defaults are −24 LUFS/LRA 7/−2 dBTP. `-af loudnorm=print_format=json` is for normalization measurement, not a substitute for standalone loudness QC. |
| **SoX** | Debian trixie man page dated 2014-12-31; `sox_ng` fork active (secondary) | `sox` app GPL, `libsox` LGPL per upstream `COPYING`; some external codecs make build GPL [10] | Fast classic stats (`stat`/`stats`), DC/crest/flat-factor/peak count, PNG `spectrogram -L` log axis, `-R` range [10] | No true-peak/R128 in classic man page; crest factor linear not dB; optional spectrogram effect may be absent in minimal builds [10]. |
| **pyloudnorm** | 0.2.0, 2026-01-04 | MIT [11] | BS.1770-4 integrated loudness, LRA (Tech 3342-based), normalized peak/loudness; NumPy/SciPy only | True peak not advertised; docs say BS.1770-4 not -5; default block 400 ms → short-clip validity concerns [11]. |
| **librosa** | 1.1.0, 2026-12-14; repo active Dec 2026 | ISC; Python ≥3.13 [12] | STFT, spectral features, chroma, onset, beat/tempo, YIN/pYIN/piptrack, tuning, HPSS, DTW, display [13] | `load` defaults 22,050 Hz mono; not a loudness/true-peak tool; full-mix key/pitch are advisory; heavy Numba/SciPy stack. |
| **Essentia** | PyPI 2.1b6.dev1438, 2026-05-19; latest official pre-release v2.1 beta5, 2019-09-05; repo commits Nov 2026 | AGPL-3.0-only; commercial license available [15] | Broad descriptors, KeyExtractor with many profiles, TuningFrequency, RhythmExtractor2013, HPCP, extractors | Copyleft (network use included); README tells users to install from master; `RhythmExtractor2013` requires 44.1 kHz; beta status [15]. |
| **Sonic Annotator** | Repo active; v1.1 JSON/JAMS writer described as provisional | GPL-2.0-or-later [23] | Batch feature extraction via Vamp plugins; CSV/LAB/RDF/JSON/MIDI writers; reproducible transforms | Plugin-dependent; GPL; RDF transform files recommended over defaults in production [23]. |
| **aubio** | PyPI 0.4.9, 2019-02-08; repo commits Apr 2026 | GPL-3.0-or-later [16] | Lightweight CLI/library onset, pitch, beat, notes, MFCC, quiet detection; fast C | Old release; GPL; pitch/notes monophonic assumptions; limited modern packaging. |
| **madmom** | PyPI 0.16.1, 2018-11-14; repo commits Aug 2024; main `0.17.dev0` | Source BSD; **models/data CC BY-NC-SA 4.0** [17] | Strong historical beat/downbeat/onset/note models | Noncommercial model license; stale PyPI; NumPy ≥1.24 alias breakage and Python 3.14/NumPy 2.4 fixes open in 2026; avoid as default dependency. `madmom-infer` (0.2.0, 2026-07-12, BSD-2-Clause) is a community reimplementation to audit separately. |
| **Basic Pitch** | Python 0.4.0, 2024-08-16; repo commits Nov 2025 | Apache-2.0 [19] | Lightweight polyphonic MIDI transcription, pitch bends; Python + TS (`@spotify/basic-pitch`) | Best on one instrument at a time; TS pipeline downmixes to mono and resamples 22,050 Hz; ML output needs tolerance-based matching [19]. Unofficial Rust port `basic-pitch-rs` 0.2.1 exists but is unvetted [31]. |
| **CREPE** | 0.0.16, 2024-08-19; repo commits Aug 2024 | MIT [18] | Monophonic F0 with confidence, 10 ms default hop | Monophonic only; 16 kHz internal model; WAV-only packaged CLI; TensorFlow/Keras dependency [18]. |
| **Demucs** | Original repo archived 2025-01-01; PyPI 4.1.0, 2026-07-11 | MIT [24] | 4-stem source separation (HT Demucs); research baseline | Archived; fork only bug fixes; separation artifacts; auto-rescale breaks relative stem levels; 6-stem piano weak [24]. Only needed if stems are unavailable. |
| **Matchering** | 2.1.0, released 2026-12-26 UTC (CHANGELOG says 2026-12-27) | GPL-3.0-or-later [25] | Reference mastering matching level/EQ/width; JSON `--report` with integrated LUFS & true peak; documented audio regression suite | GPL; mastering transformation not analysis-only; its regression thresholds are strict for code refactors, not general musical tolerances [25]. |
| **Rust: ebur128** | 0.1.11, 2026-10-26 | MIT [31] | M/S/I, LRA, true peak; supports arbitrary sample rates; README claims full Tech 3341/3342 pass; port of libebur128 | Crate is 0.1.x; verify independently with official vectors; no spectral/rhythm features. |
| **Rust: audio/plot primitives** | `symphonia` 0.6.1 (MPL-2.0), `hound` 3.5.1 (Apache-2.0), `rustfft` 6.4.1 (MIT/Apache), `realfft` 3.5.1 (MIT), `rubato` 5.1.1 (MIT/Apache), `plotters` 0.3.7 (MIT), `image` 0.25.10 (MIT/Apache), `png` 0.18.1 (MIT/Apache) [31][32] | permissive except Symphonia MPL-2.0 | Build a custom analyzer and SVG/PNG renderer in Rust | You own correctness/validation; no single comprehensive MIR crate. `plotters` supports Bitmap and SVG backends [32]. |
| **Rust high-level MIR** | `aubio-rs` 0.2.0 (2021-04-30, GPL-3.0); `pitch-detection` 0.3.0 (2022-06-30, MIT/Apache); `broadcast-loudness` 0.11.0 (2026-12-04, 560 downloads); `stratum-dsp` 2.2.0 (2026-12-04, ~49k downloads, BPM/key/beatgrid); `resonant-analysis` 0.4.0 (~1.9k); `librosa-rs` 0.1.0 (65 downloads); `oximedia-mir` 0.2.1 (~9k) [31] | mixed | Some are promising for prototypes or DJ-style grid analysis | Young/low adoption or stale; no `audio_analysis`/`audio-analysis` crate exists; treat parity/accuracy claims as unverified until tested on your fixtures [31]. |

**Python vs Rust recommendation.** Prototype and calibrate in Python (librosa + FFmpeg + pyloudnorm + mir_eval) because the ecosystem and validation corpus are strongest. For a native Rust product, use Rust for loudness/peak/format checks (`ebur128` + pinned FFmpeg or your own validated checks), DSP via `rustfft`/`realfft`, and plotting via `plotters`; run advisory MIR either through a pinned Python sidecar or a thin vetted Rust subset. Avoid Essentia/aubio in a proprietary binary unless the AGPL/GPL implications are acceptable; avoid madmom models in commercial products without separate permission.

**Performance notes (qualitative).** FFmpeg/ebur128 run in a single streaming pass and are fast enough for whole songs; librosa loads arrays into memory and Numba-JITs some functions, so first-call latency is higher; Essentia/aubio are C/C++ core and fast for frame features; Basic Pitch advertises up to ~10× realtime on modern computers (secondary vendor claim) [19]; CREPE/Qwen/CLAP are ML workloads dominated by model inference or API latency. For agent iteration, separate a **fast pass** (levels, peaks, silence, loudness, schedule alignment, band energies on mix + stems) from a **slow/advisory pass** (full chroma/key, pitch tracking, HPSS, embeddings, spectrogram rendering). Cache by render hash + analyzer version + config.

### 5. Agent-oriented reporting, visualization, diffing, regression tests

**Why JSON first, text second.** Agents need stable field names and units to plan edits; humans need short actionable findings. Generate the prose summary from structured findings so the numbers can never drift from measurements. Never let a language model author numeric findings from waveforms; a captioning model can add only a clearly labelled advisory annotation.

**Diffing two renders.**

- **First align.** For same-engine renders, expected alignment is zero samples; verify with cross-correlation and report any lag. If lag exists, report it as a finding before comparing waveforms. For unlike recordings or intentional timing edits, use DTW on chroma/log-mel features and report the warping path separately [13]; do not let warping mask fixed-grid errors.
- **Gain-normalized waveform correlation.** Subtract the integrated-LUFS difference (or compute the least-squares scalar gain) before Pearson correlation. This is a phase-sensitive identity check: any EQ, phase rotation, reverb, or limiter change can lower it even when the audio is perceptually close. Report it only alongside spectral/temporal features; do not use it alone as a quality score.
- **Spectral distance.** Use log-mel or fixed 1/3-octave band energies: per-band delta in dB, log-mel L1/MAE, and cosine similarity of mean log-mel vectors. Pin `n_mels`, `fmin`/`fmax`, mel formula (Slaney default vs HTK), power, and dB reference; librosa's mel docs expose these choices [13]. For interpretability, always show plain-language bands (`sub 20–60 Hz`, `bass 60–250`, `low-mid 250–500`, `mid 500–2k`, `high-mid 2k–5k`, `presence 5k–8k`, `air 8k–20k`) with explicit edges.
- **Timing diff.** Compare matched-event onset offset distributions (p50, p95, max), missing/extra counts, and affected bars; a loudness-only diff will miss flams, doubled triggers, and shifted hits.
- **Perceptual metrics.** FAD is reference-free but corpus/embedding-based, not a per-file regression metric; its paper reports only ~0.52 correlation with human perception versus 0.39 for SDR, −0.15 for cosine distance, and −0.01 for magnitude L2 distance on its distortion set [30]. ViSQOL v3 is an open audio/speech quality metric aimed at quality impairments, not a judge of musical mix intent [30]. Use them at most as advisory trend metrics after pinning models; never as the sole fail gate.
- **Intent-aware comparison.** Attach the agent's edit intent (e.g. "bars 9–16, +3 dB high-mid", "fixed clipped snare"). Diffs should mark changed regions as `expected` vs `unexpected` against that intent. A practical rule: no unintended change outside the declared bar range; inside the range, changed metrics must match the declared direction and not violate hard safety limits.

**Golden audio tests.**

1. **Validate the analyzer itself first.** Run EBU Tech 3341 Table 1 signals 1–23 (M/S/I ±0.1 LU; true-peak cases +0.2/−0.4 dBTP) and Tech 3342 LRA vectors (±1 LU) [3][4]. For your own loudness/peak implementation (especially in Rust), this is non-negotiable. Also test 44.1/48/96 kHz, mono/dual-mono, short (<400 ms) and long (>60 s) signals, and non-finite/denormal inputs.
2. **Synthetic renderer fixtures:** deterministic tones, sweeps, impulses, noise bursts, known chord/drum patterns, clipping case, DC case, silence case, extreme loudness case, long reverb tail case, and a tiny clip. Hash the generated inputs to a manifest so accidental fixture edits fail loudly. Matchering's regression suite is a concrete precedent: deterministic synthetic audio plus hashed manifest, fixed reference/candidate environments with shared pinned dependencies, dither disabled for comparison, separate dither tests, and documented tolerance classes [25].
3. **Matchering's tolerance classes** [25, CONTRIBUTING]:
   - **Class A (no math change):** bit-for-bit samples; previews and intermediate arrays byte-identical.
   - **Class B (different calculations, same intended sound):** EQ curve delta ≤0.05 dB; RMS of difference signal below −70 dB relative to original (excluding 1 s at each end for clips ≥4 s); true-peak rise ≤0.01 dB.
   - **Class C (deliberate sound change):** off by default; requires explicit approval/blind listening.
   These are excellent defaults for *engine refactors that must not change sound*, not for evaluating musical edits. For musical edits, compare the report's deltas against the declared intent and hard safety limits.
4. **Bit-exactness vs tolerance:** if the engine is deterministic and pinned to one platform/build, hash canonical float PCM (or exported PCM with pinned dither) for a smoke determinism test. Cross-platform SIMD/libm differences can break bit-exactness, so keep tolerance-based assertions as the semantic contract.
5. **Snapshot report tests:** store compact golden JSON per fixture and assert tolerances per field with explicit units. Do not pixel-diff spectrogram PNGs as a pass/fail test (font/rendering/version differences); use images as review artifacts, or test image *dimensions/metadata/existence* only.

**Spectrogram and waveform rendering.** All three options below were verified from primary docs:

- **FFmpeg `showspectrumpic`** produces a single PNG/bitmap frame; options include `size` (default 4096×2048), `mode=combined|separate`, colour maps (`intensity`, `viridis`, `magma`, etc.), `scale` (`lin|sqrt|cbrt|log`, default `sqrt`), `fscale` (`lin|log`, default `lin`), window (default `hann`), `legend` on by default, `drange` default 120 dBFS (10–200), `limit` default 0 dBFS [7, §20.27]. Example from docs: `ffmpeg -i audio.flac -lavfi showspectrumpic=s=1024x1024 spectrogram.png`. For music QA, override defaults explicitly: log frequency axis, log or sqrt magnitude, 80–100 dB range, legend on, separate or stacked channels, 1600×800 or larger.
- **FFmpeg `showwavespic`** produces one waveform image; defaults 600×240, linear scale, `filter=average`, channels overlaid; options include `split_channels`, `scale=log`, `filter=peak`, `draw=full` [7, §20.30]. Prefer `filter=peak`, `split_channels=1`, labelled axes/scale; average downsampling hides short transients.
- **SoX `spectrogram`** produces PNG with axes and legend, optional `-L` log frequency, `-R 100:8k` frequency range, `-z 100` dB range, `-w kaiser`, `-x/-X/-y/-Y` size, `-o out.png`; multichannel is stacked top-to-bottom [10]. It is PNG-only.
- **librosa + matplotlib**: `librosa.display.specshow(D, x_axis="time", y_axis="log", vscale="dBFS", sr=sr, hop_length=hop, top_db=80, cmap="magma")` with colorbar; `matplotlib.pyplot.savefig` supports PNG and SVG [13][32].
- **Rust `plotters`** supports `BitMapBackend` (PNG via `image`) and `SVGBackend`; use it for loudness curves/bar charts and custom spectrogram tiles, with `image`/`png` for raster output [31][32].
- **Recommended artifact set:** (1) whole-track spectrogram with section/bar grid, log frequency, fixed dB scale and legend; (2) whole-track peak waveform; (3) loudness-over-time curve showing M/S (if ≥3 s) and max/peak lines; (4) zoomed crops around each `fail`/`warn` finding, with markers at scheduled/clipped onsets; (5) optionally a per-stem small-multiples spectrogram. Embed config metadata (`n_fft`, hop, window, frequency scale, dB range, colour range, analyzer version) next to each artifact. Agents that can view images benefit from the overview + crops; text-only agents rely on JSON. Pixel coordinates should not be used as data.

### 6. Existing precedents and ML-based checks

**Music analysis/education and batch annotation.**

- **Sonic Visualiser / Sonic Annotator / Vamp** (Queen Mary University of London) established layered visual annotation and batch feature extraction with CSV/LAB/RDF/JSON/MIDI outputs; Sonic Annotator lets you pin transforms in RDF for reproducibility and generate summaries/segments [23]. Its caveat is directly relevant: defaults may change across plugin versions, so save explicit transform definitions [23].
- **Essentia** (MTG/UPF) is the long-running music-descriptor library behind many analyzers, with HPCP/key, tuning, rhythm, loudness, and extractors; it also supplies a Vamp plugin [15]. Its licensing and beta-branch status are the main practical issues.
- **Spotify's published loudness guidance** is an operational precedent for playback normalization and master targets [26].

**Automated mastering / reference matching.** Matchering (GPL-3.0-or-later) matches a target to a reference's level, tonal balance, and stereo width; v2.1.0 (2026-12-26) adds `--report report.json` that measures integrated loudness and true peak before/after, handles failed/skipped tracks, measures mono as dual mono, measures before quantization/encoding, and returns `None` loudness for clips <400 ms [25]. Its report has only level/true-peak measurements; it does not claim spectral/rhythm diagnostics. Its documented audio regression suite (Class A/B/C, hashed synthetic fixtures, tolerances) is the best open precedent found for audio CI in a music-processing project [25].

**CI audio tests.** FFmpeg's FATE is a large client/server regression suite with per-platform result aggregation and pinned media samples [9]; it demonstrates reference-media regression hygiene (sample manifests, platform matrix, explicit expected results), though it tests codec/filter correctness, not musicality. Matchering shows how to layer tolerance classes and self-tests on top of a music processor [25]. Web-platform/browser and audio-library test suites exist but were not audited here.

**ML audio captioning and embeddings.**

- **LAION-CLAP** (ICASSP 2023; code repo CC0-1.0; PyPI 1.1.7, 2025-05-04) learns a joint audio-text embedding from LAION-Audio-630K (633,526 pairs) and evaluates text-to-audio retrieval, zero-shot classification, and supervised classification [27]. The README reports zero-shot GTZAN 71% for the music+AudioSet checkpoint and 90.14% ESC50 for one checkpoint [27]. That supports coarse "does this resemble genre X / mood class Y?" checks, not exact timing, loudness, mix balance, or per-bar correctness. Embeddings depend heavily on which checkpoint (general/music/music+speech) is loaded; pin it and calibrate similarity thresholds on your own tracks.
- **Qwen-Audio** (2023) scaled audio-language pretraining across 30+ tasks and audio types including music and songs; **Qwen2-Audio** (7B, 2024) adds voice-chat and audio-analysis modes and reports strong AIR-Bench results [28]. Qwen2-Audio's README says the models "currently perform best with audio clips under 30 seconds" and directs users to each Hugging Face repo for its license [28]. That makes full-song, time-localized review awkward (chunking loses global context), and output is free text, not calibrated measurements.
- **Reliability evidence:** MMAU (10k clips, 27 skills) reports Gemini Pro v1.5 at 52.97% and Qwen2-Audio at 52.50% [29]; MMAU-Pro (5,305 instances, 49 skills) reports 59.2% for Gemini 2.5 Flash and 51.7% for Audio Flamingo 3 [29]; AudioBench (8 tasks, 26 datasets) finds "no single model excels consistently across all tasks" [29]. 2026 arXiv preprints report substantial hallucination/grounding failures: MISHAP-Bench (12k QA pairs) reports a 36.5% hallucination rate for a frontier model; AHA reports query/audio attack success rates of 95.35% (Audio Flamingo 3) and 79.65% (Gemini 3 Pro); a nine-model music-hallucination study finds vocal misperception universal and mitigation gains inconsistent [29]. These are recent preprints and should be independently checked, but together with the benchmark results they justify treating LALM/caption outputs as advisory only.
- **Recommended use:** (1) never let ML produce gated findings or numeric levels; (2) use CLAP only for coarse embedding similarity with pinned checkpoint + validated thresholds, and always pair with deterministic spectral/rhythm evidence; (3) use Qwen2-Audio or similar only to generate optional descriptive notes on ≤30 s excerpts, clearly marked `advisory: true`, `model: ...`, `not_a_measurement: true`; (4) never parse numeric claims from model text into the report.

### 7. Does sample-free synthesis affect analysis?

**Yes, mostly by making hard analysis easier and shifting effort to perceptual/deliberate checks. (inference grounded in primary tool behavior)**

- **Ground truth replaces inverse problems.** The score/pattern, synth presets, tempo map, swing/humanization settings, and voice assignments are known. Key, tempo, note onset, note pitch, duration, and instrumentation do not need to be re-estimated from audio. Blind MIR (key profiling, polyphonic F0, beat tracking) and source separation (Demucs) become optional cross-checks, not the foundation of QA.
- **Stems are free.** Per-track/per-instrument render stems eliminate separation artifacts and let the report attribute loudness, masking, clipping, timing, and tuning to a specific part. Full-mix analysis still answers the listener-facing question.
- **Determinism enables strong regression tests.** Identical source + engine + settings should produce identical PCM; hash it. Changes to synthesis math can be tested with Matchering-style tolerance classes; intentional creative changes can be scoped by bars and declared intent.
- **But audio reality remains.** Synthesized audio still has sample-rate/bit-depth issues, intersample peaks, limiter/clipping distortion, DC from oscillators/waveshapers, phase cancellation, aliasing from naive oscillators, clicks at note boundaries, reverb tail truncation, loudness drift, and mix-balance problems. The score says what was intended; only measured audio says what came out. Moreover, heavy effects (saturation, compression, reverb, sidechain) intentionally break direct score-to-waveform correspondences, so schedule/tuning checks should run on appropriate stems/pre-master buses while mix checks run on the master.
- **No sample library does not mean no reference.** Sample-free tracks can still be compared with previous renders, against a target loudness/spectral profile, or against a reference track's mastering profile (Matchering-style), subject to the perceptual caveats above.

## Conflicts

1. **Loudness target: −23 vs −14 LUFS.** EBU R 128 targets −23.0 LUFS for broadcast [2]; Spotify targets playback normalization at −14 LUFS and advises masters at −14 LUFS [26]; FFmpeg `loudnorm` defaults to −24 LUFS [7]. These serve different chains. Do not hardcode −23 LUFS as the music master target; make target a named policy/profile and say which one was applied.
2. **Tolerance numbers are not interchangeable.** R 128 QC tolerance ±0.2 LU, EBU Mode test tolerance ±0.1 LU, R 128 true-peak measurement tolerance ±0.3 dB (20 kHz bandwidth), and Tech 3341 true-peak test tolerance +0.2/−0.4 dBTP all describe different things [2][3]. A report that says "within ±0.1 LU" without naming the tolerance source invites misreading.
3. **Short-clip loudness validity.** Integrated loudness and LRA require enough complete gating windows; Matchering returns `None` loudness under 400 ms while still reporting true peak [25][1][3]. Do not let a meter print `-70 LUFS` or a gated number as if it were a valid integrated loudness of a one-shot.
4. **4× true peak vs tolerance.** Annex 2 uses 4× oversampling at 48 kHz as its guidelines, while its own informative table shows ~0.55–0.69 dB worst-case under-read for arbitrary-phase high-frequency content; EBU test tolerance is +0.2/−0.4 dBTP and R 128's measurement tolerance is ±0.3 dB for 20 kHz-limited signals [1][2][3]. Implementations can differ by tenths of a dB. Pin a validated meter; consider higher oversampling for your own meter and validate with official vectors; leave margin under the ceiling.
5. **Mono measurement mode.** FFmpeg `loudnorm` defaults `dual_mono=false` and warns mono-on-stereo is misestimated without it [7]; Matchering measures mono as dual mono [25]. State the convention whenever measuring mono stems or exports.
6. **Library maintenance signals conflict.** `aubio` has 2026 repo commits but a 2019 PyPI release [16]; Essentia has 2026 repo/PyPI activity but the latest tagged official release is a 2019 beta [15]; madmom has a 2024 repo commit and a 2018 PyPI release with active compatibility issues and a 2026 community reimplementation [17]; Demucs' original repo is archived while PyPI saw a 4.1.0 release in 2026 [24]. Judge by pinned commits plus tests, not by stars or last-commit date alone.
7. **License ambiguity.** SoX's `COPYING` declares the app GPL and libsox LGPL, while the sox_ng fork's wiki argues the whole work is GPLv2-only because of included code (secondary) [10]. Essentia is AGPL-3.0-only with a commercial option [15]. madmom's source is BSD but its models are noncommercial [17]. Confirm licensing for your distribution model before selecting any of these; treat CI use versus redistribution differently.
8. **Key/tempo "ground truth" is model-dependent.** Krumhansl, Temperley, and EDM-specific profiles disagree by design/repertoire [15][20]; beat trackers disagree on metrical level [22]. There is no conflict to resolve by choosing a better estimator—there is no unique answer for much music. Keep these advisory.
9. **ML claims vs measured reliability.** Vendors report strong benchmark scores (e.g. Qwen2-Audio AIR-Bench) [28], while independent-style benchmarks and hallucination studies show ~50–60% accuracy on harder audio reasoning and high rates of ungrounded claims [29]. Both can be true: models are useful for coarse descriptions and unreliable as measurement devices.
10. **Release-date bookkeeping (minor).** Matchering 2.1.0 is dated 2026-12-26 on PyPI/GitHub release page and 2026-12-27 in the CHANGELOG [25]. Use the release tag/PyPI timestamp as canonical.

## Not found

- **No standards-based thresholds** for musical spectral balance by band, crest factor, PLR, spectral flatness, centroid, DC offset magnitude, transient integrity, or "good mix" were found in ITU-R BS.1770-5 / EBU R 128 documents. Those documents define measurement and delivery limits, not aesthetic targets. Any such numbers in this report are labelled proposed policy.
- **No single objective perceptual quality metric** validated for arbitrary musical mix changes across genres was found. FAD reports only moderate correlation with human perception on its evaluated distortions and is corpus/embedding-based [30]; ViSQOL targets audio/speech quality impairment, not creative mix intent [30]; PEAQ (ITU-R BS.1387) was not assessed here and should be researched separately if considered.
- **No peer-reviewed evidence** that audio-language models or CLAP embeddings can reliably gate per-bar level/timing/tonal correctness of music renders. Evidence points the other way [29].
- **No mature, comprehensive pure-Rust MIR library** and **no crate named `audio_analysis` or `audio-analysis`** on crates.io as of 2026-12-27. High-level crates found are young, low-adoption, stale, or unvalidated for this use [31].
- **No native RGB image/SVG spectrogram path in FFmpeg or SoX beyond PNG/bitmap output**; SVG requires a plotting library such as matplotlib or plotters [7][10][32].
- **No verified primary PDF at the canonical ITU URL on the access date.** `https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.1770-5-202311-I!!PDF-E.pdf` returned HTTP 404 on 2026-12-27; content was read from a public PDF mirror and cross-checked against ITU's recommendation page and EBU citations [1]. Re-check the official link before citing page numbers externally.
- **No first-class "agent audition report" standard** was found. The schema below is a synthesis and design proposal.

## Design implications

### Architecture

1. **Renderer exports an immutable render manifest** alongside audio: engine version/commit, song/score/pattern hashes, tempo map, time signature map, bar/beat-to-time table, swing/humanization settings, section list, instrument/voice/stem list, event list (with nominal and scheduled times), tail expectations, sample rate, bit depth, channel layout, master chain settings, and whether output is pre- or post-master. This manifest is the ground truth that audio analysis aligns to.
2. **Analyzer pipeline (fast pass, always run):**
   - Decode master (float32/float64, native sample rate/channels) and stems; verify no NaN/Inf; record actual duration/sample rate/channels/bit depth and PCM hash (pre-quantization float hash when available).
   - Loudness/peaks with one pinned validated meter (FFmpeg `ebur128=peak=true` or `ebur128` crate): integrated LUFS (only if duration supports it), LRA (only if ≥60 s; flag stability), max M, max S, true peak, sample peak, per-channel peaks, clipping runs, DC offset, silence regions, RMS, crest, PLR. Measure both pre-export float and exported PCM where quantization/encoding occurs.
   - Per-bar/section and per-stem rollups of integrated/short-term loudness (or RMS if too short), true peak, sample peak, clipping, DC, band energies. Build `findings` with bar/time ranges.
   - Score-driven schedule check: symbolic quantization/validity; on stems, rendered onset offsets vs calibrated expected event times; missing/extra events; tail/duration check.
   - Band balance and spectral features (fixed STFT/log-mel config) on master and stems; compare to previous render/reference if available.
3. **Analyzer pipeline (slow/advisory pass, on request or CI):**
   - Tempo/beat estimate, key estimate with profile/strength/margin, chroma, HPSS harmonic/percussive ratio, YIN/pYIN or CREPE on isolated monophonic stems, Basic Pitch fallback per stem, stereo correlation/width, full loudness curve export, spectrogram/waveform PNG/SVG, optional CLAP similarity or short-excerpt LALM note (clearly advisory).
4. **Diff engine:** takes two report+audio pairs and optional declared intent; performs alignment, fast metrics diff, affected-bar localization, and findings diff. Output uses schema `audition-diff/0.1`.
5. **Policy profiles:** named, versioned threshold sets (`broadcast_r128`, `streaming_master`, `loop_stem`, `mix_reference`). Hard gates only on safety/delivery metrics and symbolic schedule invariants; sounding/key/tempo checks are advisory unless the user explicitly opts in.

### Policy and threshold table

The "Standard/derived" column is grounded in cited sources. The "Example starting policy" is a **proposal to calibrate**, not a standard.

| Check | Unit | Standard/derived basis | Example starting policy (proposed) |
|---|---|---|---|
| Integrated loudness | LUFS | BS.1770 gated; target from profile [1][2][26] | Master target `-14.0` LUFS (streaming profile, from Spotify guidance); broadcast profile `-23.0`. Warn if `abs(lufs - target) > 0.5` (config; QC measurement tolerance in R 128 is ±0.2 LU [2]). |
| True peak | dBTP | BS.1770 Annex 2; ±0.3 dB measurement tolerance, +0.2/−0.4 dB test tolerance [1][2][3] | Fail if `true_peak_dbtp > ceiling` (default `-1.0`; if integrated > target, consider `-2.0` per Spotify guidance [26]). Report `headroom_to_ceiling_db = ceiling - true_peak_dbtp`. |
| Sample peak | dBFS | SoX/FFmpeg stats [7][10] | Report; fail on sample-domain clipping runs (`clip_runs > 0`), not merely peak == 0 dBFS. |
| Crest factor / PLR | dB / LU | SoX ratio; Tech 3343 PLR [5][10] | Report and compare to previous/reference; warn on large unexplained drop (e.g. >3 dB vs prior) rather than absolute cut-off. |
| LRA | LU | Tech 3342; unstable <60 s [3][4] | Report as `null` under 60 s (`lra_stable=false`); warn if `abs(LRA - previous) > 3` LU for a mix-only edit (relative comparison). |
| DC offset | fraction of FS | SoX mean amplitude / FFmpeg DC_offset [7][10] | Warn if `max_abs_channel_dc > 0.001` (~−60 dBFS). |
| Clipping runs | count / events | Flat factor, peak count [7][10] | Fail on any consecutive full-scale run or pre-quantization `|x| > 1.0`. Include channel, sample index, start/end ms, count. |
| Silence | dBFS, s | `silencedetect` defaults −60 dB / 2 s [7] | Music profile: threshold −60 dBFS, internal gaps ≥0.25 s flagged only if not expected by score; leading silence >0.10 s, trailing mismatch/tail cut flagged; calibrate with fixture. |
| Tail / duration | s | Score manifest vs audio | Fail if rendered audio ends before expected final release/decay (energy at EOF above threshold or last event active); warn on trailing silence > expected by > 0.5 s (proposed). |
| Schedule/onset offsets | ms | Score manifest + mir_eval tolerance concepts [22] | Symbolic: exact grid check (0 ms unless swing/humanization declared). Rendered audio on isolated stems: configurable per-instrument; start with p95 ≤ 20 ms and max ≤ 50 ms (MIR convention). For sharp synth events calibrate tighter (e.g. p95 ≤ 5–10 ms). |
| Missing/extra events | count | Score manifest + matched audio onsets [22] | Any missing event in a stem = warn/fail depending on part; extra audible onsets > threshold = warn (ghost notes, bleed, retrigger). |
| Pitch/tuning deviation | cents | YIN/pYIN/CREPE on monophonic stem; MIDI note matching ±50 cents [13][14][18][22] | On isolated sustained notes with known score target, warn if p95 |cents error| > 5 cents (proposed; tune to synth modulation/vibrato). Never gate full-mix F0. |
| Band-balance delta vs prior/reference | dB | Log-mel / fixed bands; no standard [13] | Warn if any named band shifts >3 dB outside declared-intent bars (proposed; use 6–8 broad bands). |
| Key estimate | label, margin | Essentia Key profiles [15][20] | Advisory only. Report profile, strength, first/second margin, and whether it matches authored key; do not fail. |
| Tempo estimate | BPM | Beat tracker; half/double ambiguity [13][22] | Advisory only. Report candidates/metrical ambiguity; compare to authored tempo by integer ratios; fail only score-tempo inconsistency. |
| Semantic/embedding/caption check | similarity / text | CLAP / Qwen [27][28][29] | Advisory only; pinned model/checkpoint; no gating. |

### Recommended audition report schema (`audition-report/0.1`)

Required properties:
- `schema` string with version; `generated_at` ISO-8601 UTC; `render.id`; `render_manifest_sha256`.
- Every numeric metric is an object or annotated by unit key suffix (`_lufs`, `_lu`, `_dbtp`, `_dbfs`, `_db`, `_ms`, `_cents`, `_hz`, `_s`, `_bpm`, `_fs`, `_count`).
- `null` means not defined/invalid; never coerce to 0 or −70.
- `validity` booleans: `integrated_loudness_valid`, `lra_stable`, `true_peak_valid`, `dual_mono`, `measured_on`.
- `findings` is the canonical list of issues; each has `code`, `severity` (`fail|warn|info`), `scope` (`mix|stem|bar|section`), `bar_range`, `time_range_s`, `measured`, `threshold`, `message`, and optional `suggestion`. `verdict.status` is derived: any `fail` → `fail`, else any `warn` → `warn`, else `pass`.
- `provenance` records exact analyzer names/versions, meter mode/oversampling, policy name/version.
- `summary_text` is generated deterministically from `verdict`, `levels`, and `findings`; it is not generated by an LLM.
- `artifacts` list each image/CSV with path/URI, media type, `sha256`, and render/analysis config. Keep raw per-bar arrays in a separate JSON/CSV artifact if large.

Example (values illustrative, not a real render):

```json
{
  "schema": "audition-report/0.1",
  "generated_at": "2026-12-27T12:00:00Z",
  "render": {
    "id": "render_01h...",
    "engine": "synth-engine@1.2.3",
    "song_hash": "sha256:...",
    "score_hash": "sha256:...",
    "manifest_sha256": "sha256:...",
    "sample_rate_hz": 48000,
    "channels": 2,
    "channel_layout": "stereo",
    "bit_depth": 24,
    "duration_s": 192.0,
    "policy": {
      "name": "streaming-master",
      "version": "2026-12-27",
      "target_lufs": -14.0,
      "target_tolerance_lu": 0.5,
      "true_peak_ceiling_dbtp": -1.0
    }
  },
  "provenance": {
    "loudness_meter": "ffmpeg-ebur128 (peak=true), pinned build",
    "spectral": "librosa-1.1.0 stft n_fft=4096 hop=1024 hann",
    "onset": "librosa-1.1.0 onset_strength (log-mel flux), hop=256",
    "policy": "streaming-master@2026-12-27"
  },
  "validity": {
    "measured_on": "pre_quantization_float",
    "dual_mono": false,
    "integrated_loudness_valid": true,
    "lra_stable": true,
    "true_peak_valid": true
  },
  "verdict": {
    "status": "fail",
    "fail_count": 2,
    "warn_count": 2,
    "info_count": 1
  },
  "levels": {
    "integrated_lufs": -12.6,
    "target_lufs": -14.0,
    "delta_to_target_lu": 1.4,
    "loudness_range_lu": 6.2,
    "max_momentary_lufs": -9.4,
    "max_short_term_lufs": -10.8,
    "true_peak_dbtp": 0.2,
    "true_peak_headroom_to_ceiling_db": -1.2,
    "sample_peak_dbfs": -0.1,
    "rms_dbfs": -15.8,
    "crest_factor_db": 15.7,
    "plr_lu": 12.8,
    "dc_offset_max_fs": 0.0004,
    "clip_runs": 3,
    "clipped_samples": 41,
    "silence": {
      "leading_s": 0.02,
      "trailing_s": 1.3,
      "trailing_expected_s": 1.3,
      "internal_unexpected_count": 0
    }
  },
  "sections": [
    {
      "id": "intro",
      "bar_range": [1, 4],
      "time_range_s": [0.0, 8.0],
      "integrated_lufs": -11.8,
      "delta_to_target_lu": 2.2,
      "true_peak_dbtp": -1.4,
      "flags": ["LOUDNESS_ABOVE_TARGET"]
    },
    {
      "id": "chorus_1",
      "bar_range": [17, 24],
      "time_range_s": [32.0, 48.0],
      "integrated_lufs": -13.8,
      "delta_to_target_lu": 0.2,
      "true_peak_dbtp": 0.2,
      "flags": ["TRUE_PEAK_EXCEEDED", "CLIPPING"]
    }
  ],
  "stems": [
    {
      "name": "kick",
      "role": "rhythm",
      "integrated_lufs": -18.1,
      "true_peak_dbtp": -1.1,
      "sample_peak_dbfs": -1.5,
      "dc_offset_fs": 0.0001,
      "clip_runs": 0,
      "pan": 0.0
    },
    {
      "name": "lead_synth",
      "role": "lead",
      "integrated_lufs": -16.0,
      "true_peak_dbtp": -0.4,
      "sample_peak_dbfs": -2.5,
      "dc_offset_fs": 0.0002,
      "clip_runs": 0,
      "pan": 0.0
    }
  ],
  "spectral": {
    "method": {
      "n_fft": 4096,
      "hop_length": 1024,
      "window": "hann",
      "sample_rate_hz": 48000,
      "mel_bins": 64,
      "mel_formula": "slaney",
      "fmin_hz": 30.0,
      "fmax_hz": 18000.0
    },
    "band_energy_db_rel_total": {
      "sub_20_60": -19.0,
      "bass_60_250": -8.0,
      "low_mid_250_500": -11.0,
      "mid_500_2k": -10.0,
      "high_mid_2k_5k": -14.0,
      "presence_5k_8k": -22.0,
      "air_8k_20k": -31.0
    },
    "centroid_hz": {"mean": 1840.0, "p10": 420.0, "p90": 5200.0},
    "rolloff85_hz": {"mean": 4300.0, "p90": 9000.0},
    "flatness": {"mean": 0.021, "p90": 0.08},
    "stereo_correlation": 0.62
  },
  "tonal": {
    "authored_key": "C minor",
    "key_estimate": {
      "key": "Eb",
      "scale": "major",
      "profile": "bgate",
      "strength": 0.61,
      "first_to_second_margin": 0.04,
      "advisory_note": "relative major; low margin; not a finding"
    },
    "tuning": {"method": "score-driven_FFT_on_isolated_stems", "median_cents": 1.5, "p95_abs_cents": 4.0}
  },
  "rhythm": {
    "authored_tempo_bpm": 128.0,
    "tempo_estimate": {
      "bpm": 127.9,
      "candidates_bpm": [127.9, 63.95, 255.8],
      "advisory_note": "half/double candidates present"
    },
    "schedule": {
      "events_expected": 1342,
      "events_matched": 1341,
      "missing_event_ids": ["lead:bar21:beat3"],
      "extra_onset_count": 3,
      "onset_offset_ms": {"p50": 4.0, "p95": 11.0, "max": 22.0},
      "tail": {
        "last_expected_release_s": 190.7,
        "last_audible_energy_s": 190.7,
        "file_duration_s": 192.0,
        "tail_cut": false
      }
    }
  },
  "semantic_advisory": {
    "enabled": false,
    "note": "Optional pinned CLAP / short-excerpt LALM annotations only; never gated."
  },
  "findings": [
    {
      "code": "LOUDNESS_ABOVE_TARGET",
      "severity": "warn",
      "scope": "section",
      "section_id": "intro",
      "bar_range": [1, 4],
      "time_range_s": [0.0, 8.0],
      "measured": {"integrated_lufs": -11.8},
      "threshold": {"target_lufs": -14.0, "tolerance_lu": 0.5},
      "message": "Bars 1-4 are +2.2 LU above the -14.0 LUFS target."
    },
    {
      "code": "TRUE_PEAK_EXCEEDED",
      "severity": "fail",
      "scope": "mix",
      "section_id": "chorus_1",
      "bar_range": [17, 24],
      "time_range_s": [32.0, 48.0],
      "measured": {"true_peak_dbtp": 0.2},
      "threshold": {"ceiling_dbtp": -1.0},
      "message": "True peak +0.2 dBTP exceeds the -1.0 dBTP ceiling in bars 17-24 (00:32.0-00:48.0)."
    },
    {
      "code": "CLIPPING",
      "severity": "fail",
      "scope": "mix",
      "bar_range": [17, 24],
      "time_range_s": [41.2, 41.3],
      "measured": {"clip_runs": 3, "clipped_samples": 41, "max_run_samples": 18},
      "threshold": {"clip_runs_allowed": 0},
      "message": "3 full-scale runs (41 samples) in bars 17-24 near 00:41.2; reduce pre-master gain or limiter drive."
    },
    {
      "code": "SCHEDULE_MISSING_EVENT",
      "severity": "warn",
      "scope": "stem",
      "stem": "lead_synth",
      "bar_range": [21, 21],
      "measured": {"missing_count": 1, "event_ids": ["lead:bar21:beat3"]},
      "threshold": {"missing_events_allowed": 0},
      "message": "Scheduled lead event bar 21 beat 3 has no matched rendered onset; check mute, voice stealing, or note duration."
    },
    {
      "code": "LOUDNESS_RANGE_SHIFT",
      "severity": "info",
      "scope": "mix",
      "measured": {"lra_lu": 6.2},
      "threshold": {"previous_lra_lu": 7.6},
      "message": "LRA decreased by 1.4 LU vs previous render; compare with intended dynamics change."
    }
  ],
  "artifacts": [
    {
      "kind": "spectrogram_overview",
      "path": "artifacts/render_01h/spectrogram_overview.png",
      "media_type": "image/png",
      "config": {"size": [1600, 800], "fscale": "log", "scale": "log", "drange_db": 96, "window": "hann"}
    },
    {
      "kind": "waveform_overview",
      "path": "artifacts/render_01h/waveform_overview.png",
      "media_type": "image/png",
      "config": {"size": [1600, 400], "split_channels": true, "filter": "peak", "scale": "db"}
    }
  ],
  "summary_text": "FAIL: true peak +0.2 dBTP exceeds -1.0 dBTP ceiling and 3 clip runs occur in bars 17-24 (around 00:41.2). WARN: bars 1-4 are -11.8 LUFS (+2.2 LU over -14.0 target). WARN: scheduled lead event bar 21 beat 3 is missing from the rendered stem. Advisory: key estimate Eb major vs authored C minor is a low-margin relative-key ambiguity."
}
```

### Diff report schema (`audition-diff/0.1`)

Include: `schema`, `a`, `b`, `intent` (`{declared: true, bar_range, description, expected_metrics: [...]}` or `null`), `alignment` (`offset_samples`, `offset_ms`, `method`, `gain_matched_lu`), `sample` (`max_abs_diff`, `rms_diff_db_rel`, `changed_fraction`, `corr_loudness_normalized`, `bit_exact`), `levels` (`lufs_delta`, `true_peak_delta_dbtp`, `lra_delta_lu`, etc.), `spectral` (`log_mel_cosine`, `log_mel_mae_db`, `band_delta_db`), `timing` (`onset_offset_p95_delta_ms`, `matched_event_delta`, `missing_delta`, `extra_delta`), `affected_bars` (list of bar ranges with largest changes), `unexpected_changes`, `findings`, `verdict`.

Example summary lines (generated from diff JSON):

```text
B vs A: +1.4 LU integrated (-14.0 -> -12.6 LUFS); true peak -1.4 -> +0.2 dBTP.
Spectral: bars 9-16 high-mid (2-5 kHz) +3.2 dB; other bands within ±0.5 dB.
Timing: onset p95 shift +3 ms; 2 extra onsets in bars 21 and 22; 1 missing lead event bar 21 beat 3.
Expected change: none declared -> unexpected clipping, +3.2 dB high-mid shift, 2 extra onsets, and 1 missing event.
```

### Event/schedule matching algorithm (concrete)

1. From score+performance model, compute nominal event time on the audio timeline via the tempo map and bar/beat table; apply swing/humanization to get `scheduled_time_s`. Also compute expected release end and expected tail.
2. For each stem/bus, compute a short-time onset-strength envelope (fixed hop, e.g. 5–10 ms at 48 kHz) and optionally a short-window energy envelope. For tonal/sustained parts, use attack transient plus expected f0 partial energy.
3. For each scheduled event, search a ±`search_window` (larger than timing tolerance, e.g. 3× tolerance) for the local onset candidate. Solve maximum bipartite matching between expected and detected events within tolerance using the same idea as `mir_eval` (each event matched at most once) [22]. If per-instrument attack latency is stable, calibrate it from a reference fixture and subtract it before offset statistics, but report both raw and calibrated.
4. Report matched count, missing expected events (with IDs/bar/beat), extra detected events (with time/bar), `scheduled_offset_ms` (symbolic), `rendered_offset_ms` stats, and per-bar worst offsets. For sequences with intentional timing (rubato/humanization), compare against `scheduled_time_s`, not the nominal grid.
5. For full mix, run only global checks (loudness, peaks, section balance, gross event count). Do not assert per-note timing from a dense full mix when stems exist.

### Golden test plan (concrete)

1. **Meter conformance suite:** EBU Tech 3341 Table 1 signals 1–23 and Tech 3342 LRA vectors, plus 44.1/48/96 kHz variants; expected tolerances ±0.1 LU (M/S/I), +0.2/−0.4 dBTP, ±1 LU LRA [3][4]. Test true peak with intentionally phase-shifted fs/4 and fs/6 signals (the inter-sample problem) [1][3].
2. **Analyzer unit fixtures:** pure sine (expected RMS/peak/centroid/FFT frequency), white noise (flatness near 1), DC-only (DC offset exact, RMS exact), silence (all silence region), known clipping plateau (clip run count), known true-peak case > sample peak, synthetic mono dual-mono loudness (+3 LU difference vs single channel), short 100 ms clip (`integrated_lufs: null`, true peak valid), 61 s LRA stable vs 30 s unstable.
3. **Renderer fixture suite:** deterministic synthetic mini-songs with hashed input manifest; golden `audition-report` snapshots; tolerances on numeric fields. For code refactors expected to preserve sound: bit-exact check (Class A) then Matchering-style limits (Class B: relative RMS of difference < −70 dB excluding 1 s ends for clips ≥4 s, true-peak rise ≤0.01 dB, EQ/output curve ≤0.05 dB) [25].
4. **Intent tests:** apply a known edit (e.g. +3 dB high shelf on bars 9–16) and assert the diff localizes to bars 9–16, direction is correct, and hard limits outside the region are unchanged. This tests the agent feedback loop, not just the analyzer.
5. **Artifact smoke tests:** images exist, parse as PNG/SVG, have expected dimensions/metadata; never assert pixel equality across environments.
6. **Determinism test:** render the same manifest N times and compare PCM hashes; if non-deterministic (live/GPU/randomized), mark determinism false and test distribution/tolerance instead.

### Tooling recommendation by layer

- **Fast pass / gates:** Rust `ebur128` 0.1.11 or FFmpeg `ebur128=peak=true` + a small Rust DSP layer (`rustfft`, `realfft`, `rubato`, `symphonia`/`hound`) for levels, clipping runs, DC, silence, band energies, and schedule matching; validate the meter with EBU vectors [3][4][31]. If shipping FFmpeg, respect LGPL/GPL build obligations [8].
- **Python sidecar for advisory MIR/analysis:** librosa 1.1.0 (ISC) + pyloudnorm (MIT, cross-check) + mir_eval (MIT) for event matching conventions + FFmpeg/SoX for images; avoid AGPL Essentia unless the product license permits it (or obtain a commercial license) [11][12][15][22].
- **Visualization:** FFmpeg `showspectrumpic`/`showwavespic` or SoX `spectrogram` for quick PNGs; matplotlib/librosa for annotated PNG/SVG; plotters for native Rust PNG/SVG [7][10][13][32].
- **Fallback transcription/separation (only if no stems or no symbolic events):** Basic Pitch 0.4.0 per instrument/stem; Demucs only as a last resort with explicit uncertainty, never for level/mix-balance gates [19][24].
- **ML advisory (optional, off by default):** pinned LAION-CLAP music checkpoint for coarse embedding similarity, or short-excerpt Qwen2-Audio notes; label all outputs advisory, store model/checkpoint names, never parse numbers from model text into report fields [27][28][29].

## Open questions

1. **What overall verdict policy works for a sample-free music agent?** Should clipping/true-peak exceedance always fail the render, or can a "raw preview" profile mark them as intended warnings? How should deliberate lo-fi/clipping aesthetics be declared (per-track intent manifest) without disabling safety checks globally?
2. **What are robust transient-integrity metrics for synthesized presets?** Envelope-shape comparison vs preset golden is promising, but thresholds across presets, velocities, effects (reverb/delay/compression), and sample rates need empirical calibration.
3. **How should bar/section loudness be aggregated?** Per-bar integrated loudness is invalid for short bars (<400 ms); should we use 400 ms sliding windows clipped to sections, ungated RMS, or momentary maxima? Need a defined, tested convention. (`loudnorm`/`ebur128` LRA and M/S window behavior on short segments needs fixtures.)
4. **Stem vs master measurement semantics.** BS.1770 sums channel powers for simultaneous playback; summing independently measured stem LUFS is not valid energetically. What is the right "stem balance" metric: per-stem LUFS, RMS, spectral band energy, or masked/partial loudness? Should stems be analyzed pre- or post-bus FX?
5. **Reference matching for music without samples.** Is Matchering-style band/EQ matching useful and safe for agent guidance, or does it flatten genre-specific balance? How should reference profiles be represented and versioned without copying copyrighted audio into the repo?
6. **Which CLAP checkpoint and similarity thresholds are stable across synth genres?** The README shows large ESC50 differences across checkpoints; per-checkpoint calibration on original sample-free tracks is required [27].
7. **FFmpeg version pinning.** Which exact FFmpeg build's `ebur128`/`loudnorm` output should be pinned, and how do LRA/true-peak outputs compare with `ebur128` crate and libebur128 across sample rates and channel layouts? Run the same official vectors through each candidate meter.
8. **Native Rust MIR feasibility.** Are any of the young Rust MIR crates (`stratum-dsp`, `resonant-analysis`, `librosa-rs`, `oximedia-mir`) accurate and maintained enough to replace a Python sidecar for advisory checks? None were independently validated in this research; benchmark on your fixtures before adopting [31].
9. **PEAQ / ViSQOL / other perceptual metrics.** Are any licensed and validated for full-mix music mastering deltas, and do they add value over log-mel/band deltas plus intent-aware checks? PEAQ was out of scope here; ViSQOL/FAD are not drop-in music-quality gates [30].
10. **LALM reliability over time.** The 2026 hallucination preprints may not reflect newer models; re-test on a held-out set of your own tracks before allowing any ML output beyond advisory text [29].

## References

[1] International Telecommunication Union, Radiocommunication Sector. *Recommendation ITU-R BS.1770-5 (11/2023): Algorithms to measure audio programme loudness and true-peak audio level.* Approved 2023-11-22. Metadata page: https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en . Official PDF URL returned HTTP 404 on 2026-12-27; text read from public copy: https://pforret.github.io/leqm-nrt/leqm/R-REC-BS.1770-5-202311.pdf . Sections used: Annex 1, Annex 2, Annex 2 Attachment 1, Table 3.

[2] European Broadcasting Union. *EBU R 128-2023: Loudness normalisation and permitted maximum level of audio signals* (v5, November 2023). Publication page: https://tech.ebu.ch/publications/r128 ; PDF: https://tech.ebu.ch/docs/r/r128.pdf .

[3] European Broadcasting Union. *EBU Tech 3341-2023: Loudness Metering: 'EBU Mode' Metering to Supplement EBU R 128 Loudness Normalization* (v4, November 2023). https://tech.ebu.ch/docs/tech/tech3341.pdf .

[4] European Broadcasting Union. *EBU Tech 3342-2023: Loudness Range: A Measure to Supplement EBU R 128 Loudness Normalization* (v4, November 2023). https://tech.ebu.ch/docs/tech/tech3342.pdf .

[5] European Broadcasting Union. *EBU Tech 3343-2023: Guidelines for Production of Programmes in Accordance with EBU R 128* (v4, November 2023). https://tech.ebu.ch/docs/tech/tech3343.pdf .

[6] European Broadcasting Union. *EBU R 128 s2: Loudness in Streaming* (v3, November 2023 publication page: https://tech.ebu.ch/publications/r128s2 ; PDF v2, June 2021 consulted: https://tech.ebu.ch/docs/r/r128s2v2_0.pdf ).

[7] FFmpeg project. *FFmpeg Filters Documentation* (accessed 2026-12-27). https://ffmpeg.org/ffmpeg-filters.html . Filters cited: §8.59 `astats`, §8.97 `loudnorm`, §8.107 `silencedetect`, §20.10 `ebur128`, §20.27 `showspectrumpic`, §20.30 `showwavespic`; also §8.57 `aspectralstats`, §8.81 `dcshift`.

[8] FFmpeg project. *FFmpeg License and Legal Considerations* (accessed 2026-12-27). https://ffmpeg.org/legal.html .

[9] FFmpeg project. *FFmpeg Automated Testing Environment (FATE)* (accessed 2026-12-27). https://ffmpeg.org/fate.html .

[10] SoX. *sox(1) manual page* (Debian trixie; page dated 2014-12-31), https://manpages.debian.org/trixie/sox/sox.1.en.html ; upstream `sox.1`: https://sourceforge.net/p/sox/code/ci/master/tree/sox.1 ; upstream `COPYING`: https://sourceforge.net/p/sox/code/ci/master/tree/COPYING .

[11] Steinmetz, C. J. *pyloudnorm 0.2.0* (PyPI, released 2026-01-04; MIT). https://pypi.org/project/pyloudnorm/ ; repository/README: https://github.com/csteinmetz1/pyloudnorm .

[12] librosa developers. *librosa 1.1.0* (released 2026-12-14; ISC; Python ≥3.13). Release notes: https://github.com/librosa/librosa/releases/tag/1.1.0 ; PyPI: https://pypi.org/project/librosa/1.1.0/ ; license: https://github.com/librosa/librosa/blob/main/LICENSE.md ; changelog: https://librosa.org/doc/1.1.0/changelog.html .

[13] librosa 1.1.0 documentation (accessed 2026-12-27): `stft` https://librosa.org/doc/1.1.0/api/generated/librosa.stft.html ; `load` https://librosa.org/doc/1.1.0/api/generated/librosa.load.html ; spectral features https://librosa.org/doc/1.1.0/api/generated/librosa.feature.spectral_centroid.html , `feature.spectral_rolloff`, `feature.spectral_flatness`, `feature.chroma_cqt`, `feature.melspectrogram` (same directory); `onset_detect` https://librosa.org/doc/1.1.0/api/generated/librosa.onset.onset_detect.html ; `onset_strength` https://librosa.org/doc/1.1.0/api/generated/librosa.onset.onset_strength.html ; `beat_track` https://librosa.org/doc/1.1.0/api/generated/librosa.beat.beat_track.html ; `yin`/`pyin`/`piptrack`/`estimate_tuning` (pitch docs: https://librosa.org/doc/1.1.0/api/pitch.html ); `effects.hpss` https://librosa.org/doc/1.1.0/api/generated/librosa.effects.hpss.html ; `display.specshow` https://librosa.org/doc/1.1.0/api/generated/librosa.display.specshow.html ; `sequence.dtw` https://librosa.org/doc/1.1.0/api/generated/librosa.sequence.dtw.html .

[14] De Cheveigné, A., & Kawahara, H. (2002). "YIN, a fundamental frequency estimator for speech and music." *Journal of the Acoustical Society of America* 111(4), 1917–1930. Mauch, M., & Dixon, S. (2014). "pYIN: A fundamental frequency estimator using probabilistic threshold distributions." *ICASSP 2014*. Both cited in librosa docs [13].

[15] Music Technology Group, Universitat Pompeu Fabra. *Essentia 2.1-beta6-dev documentation* (accessed 2026-12-27): `Key` https://essentia.upf.edu/reference/std_Key.html ; `TuningFrequency` https://essentia.upf.edu/reference/std_TuningFrequency.html ; `KeyExtractor` https://essentia.upf.edu/reference/std_KeyExtractor.html ; `RhythmExtractor2013` https://essentia.upf.edu/reference/std_RhythmExtractor2013.html ; beat tutorial https://essentia.upf.edu/tutorial_rhythm_beatdetection.html ; tonality tutorial https://essentia.upf.edu/tutorial_tonal_hpcpkeyscale.html . Repository: https://github.com/MTG/essentia ; licensing page: https://essentia.upf.edu/licensing_information.html ; license SPDX via PyPI 2.1b6.dev1438 (2026-05-19): https://pypi.org/project/essentia/ ; releases: https://github.com/MTG/essentia/releases .

[16] aubio. *README* https://github.com/aubio/aubio ; *Command line tools, aubio 0.4.9 documentation* https://aubio.org/manual/latest/cli.html ; PyPI 0.4.9 (2019-02-08, GPL-3.0): https://pypi.org/project/aubio/ ; commits feed (latest observed 2026-04-10): https://github.com/aubio/aubio/commits/master .

[17] CPJKU/madmom. *README* https://github.com/CPJKU/madmom/blob/main/README.rst ; *CHANGES* https://github.com/CPJKU/madmom/blob/main/CHANGES.rst ; PyPI 0.16.1 (2018-11-14): https://pypi.org/project/madmom/ ; issue #557 (NumPy ≥1.24) https://github.com/CPJKU/madmom/issues/557 ; PR #559 (Python 3.14/NumPy 2.4 compatibility) https://github.com/CPJKU/madmom/pull/559 ; commit feed latest observed 2024-08-25: https://github.com/CPJKU/madmom/commits/main.atom ; community alternative `madmom-infer` 0.2.0 (2026-07-12): https://pypi.org/project/madmom-infer/ .

[18] Kim, J. W., Salamon, J., Li, P., & Bello, J. P. (2018). *CREPE: A Convolutional Representation for Pitch Estimation.* ICASSP 2018. arXiv:1802.06182 https://arxiv.org/abs/1802.06182 ; repository/README (monophonic, 10 ms steps, 16 kHz resampling, WAV-only, datasets) https://github.com/marl/crepe ; PyPI 0.0.16 (2024-08-19): https://pypi.org/project/crepe/ .

[19] Bittner, R. M., Bosch, J. J., Rubinstein, D., Meseguer-Brocal, G., & Ewert, S. (2022). *A Lightweight Instrument-Agnostic Model for Polyphonic Note Transcription and Multipitch Estimation.* ICASSP 2022. arXiv:2203.09893 https://arxiv.org/abs/2203.09893 ; Python repo/README (Apache-2.0; "works best on one instrument at a time") https://github.com/spotify/basic-pitch ; TypeScript sibling (mono downmix, 22,050 Hz resampling) https://github.com/spotify/basic-pitch-ts ; PyPI 0.4.0 (2024-08-16): https://pypi.org/project/basic-pitch/ .

[20] Krumhansl, C. L. (1990/2001 online). *Cognitive Foundations of Musical Pitch.* Oxford University Press. Book DOI: https://doi.org/10.1093/acprof:oso/9780195148367.001.0001 ; Chapter 4, "A key-finding algorithm based on tonal hierarchies": https://doi.org/10.1093/acprof:oso/9780195148367.003.0004 (abstract page: https://academic.oup.com/book/40395/chapter-abstract/347203084 ). Temperley, D. (1999). "What's Key for Key? The Krumhansl-Schmuckler Key-Finding Algorithm Reconsidered." *Music Perception* 17(1), 65–100. https://davidtemperley.com/wp-content/uploads/2015/11/temperley-mp99.pdf .

[21] FitzGerald, D. (2010). "Harmonic/Percussive Separation Using Median Filtering." *Proceedings of DAFx-10*, Graz. https://dafx10.iem.at/proceedings/papers/DerryFitzGerald_DAFx10_P15.pdf .

[22] Raffel, C., et al. *mir_eval documentation* (version 0.8.2; PyPI 2025-02-25, MIT). Transcription: https://mir-eval.readthedocs.io/latest/api/transcription.html ; Beat: https://mir-eval.readthedocs.io/latest/api/beat.html ; Onset: https://mir-eval.readthedocs.io/latest/api/onset.html ; repo: https://github.com/craffel/mir_eval ; PyPI: https://pypi.org/project/mir-eval/ .

[23] Sonic Annotator. *README* (GPL-2.0-or-later; batch Vamp feature extraction; JSON/JAMS provisional in v1.1). https://github.com/sonic-visualiser/sonic-annotator .

[24] Défossez, A., et al. *Demucs* README (repo archived 2025-01-01; MIT; 9.00 dB SDR; auto-rescaling warning; 6-stem piano caveat). https://github.com/facebookresearch/demucs ; PyPI 4.1.0 (2026-07-11): https://pypi.org/project/demucs/ .

[25] Matchering. Official site/docs https://sergree.github.io/matchering/ ; release 2.1.0 (26 Dec 2026): https://github.com/sergree/matchering/releases/tag/2.1.0 ; CLI docs (`--report`): https://sergree.github.io/matchering/docs/cli.html ; regression suite README: https://github.com/sergree/matchering/blob/2.1.0/tools/regress/README.md ; contributing/tolerance classes: https://github.com/sergree/matchering/blob/master/CONTRIBUTING.md ; changelog (short-clip `None` loudness, dual-mono, pre-quantization measurement): https://github.com/sergree/matchering/blob/develop/CHANGELOG.md ; PyPI 2.1.0: https://pypi.org/project/matchering/ .

[26] Spotify for Artists. *Loudness normalization on Spotify* (© 2026). https://support.spotify.com/us/artists/article/loudness-normalization/ ; related: https://support.spotify.com/us/artists/article/track-not-as-loud-as-others/ .

[27] Wu, Y., Chen, K., Zhang, T., Hui, Y., Nezhurina, M., Berg-Kirkpatrick, T., & Dubnov, S. (2024). *Large-scale Contrastive Language-Audio Pretraining with Feature Fusion and Keyword-to-Caption Augmentation.* arXiv:2211.06687 (v4, 2024-03-21; ICASSP 2023). https://arxiv.org/abs/2211.06687 ; repository/README (CC0-1.0; checkpoints and reported zero-shot numbers): https://github.com/LAION-AI/CLAP ; PyPI 1.1.7 (2025-05-04): https://pypi.org/project/laion-clap/ .

[28] Chu, Y., et al. (2023). *Qwen-Audio: Advancing Universal Audio Understanding via Unified Large-Scale Audio-Language Models.* arXiv:2311.07919 https://arxiv.org/abs/2311.07919 ; Chu, Y., et al. (2024). *Qwen2-Audio Technical Report.* arXiv:2407.10759 https://arxiv.org/abs/2407.10759 ; repository/README (licenses per HF repo; "perform best with audio clips under 30 seconds"): https://github.com/QwenLM/Qwen2-Audio .

[29] Benchmarks and hallucination studies: *MMAU: A Massive Multi-Task Audio Understanding and Reasoning Benchmark* (arXiv:2410.19168) https://arxiv.org/abs/2410.19168 ; *MMAU-Pro* (arXiv:2508.13992) https://arxiv.org/abs/2508.13992 ; *AudioBench: A Universal Benchmark for Audio Large Language Models* (arXiv:2406.16020) https://arxiv.org/abs/2406.16020 ; *AIR-Bench: Benchmarking Large Audio-Language Models via Generative Comprehension* (arXiv:2402.07729) https://arxiv.org/abs/2402.07729 ; *MISHAP-Bench: A Hallucination Benchmark for Large Audio-Language Models* (arXiv:2609.33893, 2026) https://arxiv.org/abs/2609.33893 ; *Audio Hallucination Attacks: Probing the Reliability of Large Audio Language Models* (arXiv:2603.29263, 2026) https://arxiv.org/abs/2603.29263 ; *Music Hallucination in Audio-Language Models: A Hierarchical Formulation and Empirical Study* (arXiv:2609.20195, 2026) https://arxiv.org/abs/2609.20195 . All are preprints/benchmark papers; 2026 preprints should be treated as provisional.

[30] Kilgour, K., Zuluaga, M., Roblek, D., & Sharifi, M. (2019). *Fréchet Audio Distance: A Metric for Evaluating Music Enhancement Algorithms.* arXiv:1812.08466v4 https://arxiv.org/abs/1812.08466 . Chinen, M., et al. (2020). *ViSQOL v3: An Open Source Production Ready Objective Speech and Audio Metric.* arXiv:2004.09584 https://arxiv.org/abs/2004.09584 .

[31] Rust crates (crates.io/docs.rs metadata observed 2026-12-27): `ebur128` 0.1.11 docs https://docs.rs/ebur128/latest/ebur128/ and repo https://github.com/sdroege/ebur128 ; crates.io pages: `symphonia` https://crates.io/crates/symphonia , `rustfft` https://crates.io/crates/rustfft , `realfft` https://crates.io/crates/realfft , `rubato` https://crates.io/crates/rubato , `hound` https://crates.io/crates/hound , `image` https://crates.io/crates/image , `png` https://crates.io/crates/png , `plotters` https://crates.io/crates/plotters , `aubio-rs` https://crates.io/crates/aubio-rs , `pitch-detection` https://crates.io/crates/pitch-detection , `broadcast-loudness` https://crates.io/crates/broadcast-loudness , `stratum-dsp` https://crates.io/crates/stratum-dsp , `resonant-analysis` https://crates.io/crates/resonant-analysis , `librosa-rs` https://crates.io/crates/librosa-rs , `basic-pitch-rs` https://crates.io/crates/basic-pitch-rs , `oximedia-mir` https://crates.io/crates/oximedia-mir . `audio_analysis` and `audio-analysis` returned "crate does not exist" from the crates.io API. `pitch-detection` repo: https://github.com/alesgenova/pitch-detection .

[32] Plotting docs: plotters 0.3.7 crate docs (Bitmap and SVG backends; `BitMapBackend::new`, `SVGBackend::new`) https://docs.rs/plotters/latest/plotters/ ; `plotters-svg` 0.3.7 https://crates.io/crates/plotters-svg . Matplotlib 3.11.2 `savefig` (format inferred from extension; PNG/SVG) https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.savefig.html .
