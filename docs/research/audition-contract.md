# Audition Contract v1: Structured Audio Verification and Agent-Facing Audition Reporting

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27  
**Status:** Decision-ready v1 research contract (proposal; no implementation authorized). Thresholds marked **[P]** are proposed project policy, not standards, and require calibration/owner sign-off.  
**Contract version:** `audition-contract/1.0`; wire schemas `audition-report/1.0` and `audition-diff/1.0` (supersedes exploratory `0.1` names). Additive optional fields stay within 1.x; breaking changes bump major.  
**Scope:** Verification metrics, mandatory gates vs advisory fields, policy profiles, render-manifest inputs, score-vs-render trace checks, finding taxonomy, deterministic summary text, diff schema, artifacts, tooling, and calibration for a native, agent-first, sample-free music system. Implementation is language-agnostic; Rust choices are noted where relevant.  
**Citation convention:** Bracketed references point to §References (all URLs accessed 2026-12-27 unless noted). `[P]` = proposed policy, not a standard. `(reported)` = came from the exploratory findings and was not independently re-fetched in this pass. Normative words MUST/SHOULD/MAY follow RFC 2119.

## Key decisions and recommendations

1. **Use three explicit layers in one report.** (a) **Gate layer** — hard safety/delivery metrics only: decode/format validity, non-finite samples, clipping, true peak, loudness-target compliance where the profile demands it, DC/silence/tail limits, and symbolic schedule invariants. (b) **Trace layer** — score/event ground truth vs rendered stems: missing/extra events, onset offsets, tail/release integrity, isolated-voice tuning. (c) **Advisory layer** — band balance, spectral descriptors, key/tempo estimates, HPSS, embeddings/captions; never gates. [AA §Answer]
2. **Loudness/true-peak baseline is ITU-R BS.1770-6 (12/2026, in force, approved 2026-12-15), with EBU R 128-2023 / Tech 3341-2023 / Tech 3342-2023 for mode semantics and tolerances.** BS.1770-6 carries the same Annex 1 gating and Annex 2 true-peak procedure as the -5 version cited in the exploratory findings, and adds higher-sample-rate guidance/attachments. Existing meters are validated against EBU 2023 vectors; re-run those vectors against the pinned implementation. [1][2][3][4]
3. **Never hardcode one loudness target.** Named, versioned **policy profiles** select target, tolerance, telemetry ceilings, and severity maps. −14 LUFS is a Spotify mastering/playback target, −23 LUFS is EBU broadcast, −16 LUFS is reported AES streaming guidance, and FFmpeg `loudnorm` defaults (−24 LUFS/LRA 7/−2 dBTP) are none of these. [6][7][15]
4. **Validity is first-class.** Every metric is `null` when undefined/invalid; never coerce to `0` or `−70`. Integrated loudness requires a complete 400 ms gating block; LRA is `null`/unstable below 60 s; true peak and sample peak remain valid on short clips. Every report records `measured_on`, channel layout, and `dual_mono`. [1][3][4][16]
5. **Gate on both measurement surfaces when quantization exists.** Measure the pre-quantization float master (if provided) and the exported PCM deliverable. Delivery gates evaluate the exported PCM; pre-quantization `|x| > 1.0` is still a gate finding. Record which surface each `levels` block represents. [16]
6. **Score-vs-render trace is score-driven, never beat-tracker-driven.** Streams from a sample-free engine know exact event IDs, times, pitch, and expected tails. Compare scheduled events to rendered onsets per stem/pre-master bus using maximum bipartite matching; full-mix per-note timing is advisory/not applicable. [AA §3][10]
7. **JSON is canonical; text is derived.** `audition-report/1.0` JSON is the single source for verdicts/numbers. `summary_text` is a deterministic template rendering of the report (no LLM, no timestamps, no absolute paths). Finding `message` text is generated from templates too. [AA §5]
8. **Diffs are intent-aware.** `audition-diff/1.0` aligns first, checks sample/spectral/timing deltas, and labels changes `expected` vs `unexpected` against declared edit intent. Same-engine renders expect zero-sample alignment; DTW is diagnostic only and must not mask fixed-grid regressions. [AA §5][13]
9. **Rust for gates, optional pinned Python for advisory MIR.** Default gate path: `ebur128` 0.1.11 (MIT) + own validated DSP (`rustfft`/`realfft`, `rubato`, `symphonia`/`hound`, `plotters`). Cross-check with EBU vectors; optional Python sidecar (librosa/pyloudnorm/mir_eval) for advisory analysis. Avoid AGPL/GPL/NC-licensed dependencies in a proprietary binary. [11][12][13][14][17]
10. **Artifacts aid review; they never gate audio.** Emit spectrogram/waveform/loudness-curve/crops with config hashes; assert existence/shape/metadata only, not pixel equality. [AA §5]
11. **Determinism/caching is part of the contract.** Cache/report identity uses render PCM hash + analyzer version/build + JCS config + policy name@version + contract version. `generated_at` is metadata excluded from `report_id`; artifact bytes are excluded from pass/fail. [FF §Determinism]

## Metric definitions, units, validity, and layer

Every numeric metric field MUST carry a unit suffix from: `_lufs`, `_lu`, `_dbtp`, `_dbfs`, `_db`, `_fs`, `_s`, `_ms`, `_hz`, `_cents`, `_bpm`, `_ratio`, `_fraction`, `_count`. Display vs gate: gates evaluate unrounded values; text formatting rounds per §Summary.

| Metric (field suffix) | Definition / measurement point | Validity / notes | Layer |
|---|---|---|---|
| **Integrated loudness** `integrated_lufs` | BS.1770 K-weighted, channel-weighted (L/C/R 1.0; Ls/Rs 1.41 ≈ +1.5 dB; LFE excluded), 400 ms blocks at 75% overlap, absolute gate −70 LKFS then relative gate −10 dB; incomplete final blocks dropped. `1 LUFS = 1 LKFS`. [1 Annex 1, Table 3] | Valid only if duration ≥ 0.4 s and ≥1 complete gating block survives; `null` below 400 ms. For 0.4 s ≤ duration < 3 s report value but set `integrated_short_programme=true` and do not gate unless profile allows. [1][3][16] | Gate if profile targets; else report |
| **Momentary / Short-term** `max_momentary_lufs`, `max_short_term_lufs` | Ungated sliding rectangular windows: M = 0.4 s, S = 3 s; EBU Mode updates ≥10 Hz (M/S), ≥1 Hz (I). [3 §2.2] | M valid if duration ≥0.4 s; S valid if ≥3 s. Use M/S or RMS for short loops/sections instead of I/LRA. | Report/advisory |
| **Loudness Range** `loudness_range_lu` | 3 s sliding windows at ≥10 Hz, abs gate −70 LUFS, rel gate −20 LU, difference between 10th and 95th percentiles. [4 §3.1] | Contract sets `null`/`lra_stable=false` below 60 s; EBU Mode requires meters to indicate instability during first 60 s. [3 §2.4] | Report; compare to prior/intent |
| **True peak** `true_peak_dbtp` | Maximum continuous-time waveform magnitude, estimated by oversampling (BS.1770 Annex 2 reference: ≥4× at 48 kHz → ≥192 kHz, low-pass FIR; higher input rates proportionally less). dB relative to full scale. [1 Annex 2] | Always valid for finite PCM; record meter/oversampling and measurement tolerance used. Sample-peak meters can under-read; keep margin under ceiling. | Gate (ceiling) |
| **Sample peak** `sample_peak_dbfs` | Max `|x|` in sample domain over channels. | Always valid. Per-channel peaks also reported. | Report; clipping is separate |
| **RMS** `rms_dbfs` | `20·log10(sqrt(mean(x²)))` unweighted over declared window/channels; not loudness. | `null` when window empty or all-zero RMS (not −∞ JSON). | Report |
| **Crest factor** `crest_factor_db` | `sample_peak_dbfs − rms_dbfs` (dB). Explicitly convert SoX's linear ratio before comparing. [9] | `null` if RMS invalid/zero. | Advisory |
| **PLR** `plr_lu` | `true_peak_dbtp − integrated_lufs`; report both constituents. Tech 3343 describes PLR as peak level minus loudness level (micro-dynamics). [5] | `null` when integrated invalid. | Advisory |
| **Clipping** `clip_runs_count`, `clipped_samples_count`, `max_clip_run_samples`, `float_over_count` | `clip_run` = ≥2 consecutive samples at full-scale code/`|x| ≥ 1.0` at declared sample format; `float_over_count` = samples with `|x| > 1.0` on pre-quantization float. Report channel, sample index, start/end time. FFmpeg/SoX flat-factor and peak-count stats are supplementary only. [7 §8.59][9] | Always valid; gate any `clip_run` or `float_over_count > 0`. Override only as in §Gates. | Gate (delivery) |
| **DC offset** `dc_offset_max_fs` | Max per-channel `|mean(x)|` as linear fraction of full scale (SoX "mean amplitude"/FFmpeg `DC_offset`). [7][9] | Always valid. Proposed warn threshold `> 0.001 FS` (≈ −60 dBFS); not a standard. | Warn **[P]** |
| **Silence** `leading_silence_s`, `trailing_silence_s`, `internal_gaps[]` | Regions at/below configured threshold for ≥ configured duration; FFmpeg defaults are −60 dB / 2 s, but music profiles must set explicit values. [7 §8.107] | Detector config recorded; compare internal gaps to scheduled rests. Proposed: −60 dBFS; internal unexpected gap ≥0.25 s; leading >0.10 s; trailing mismatch >0.5 s. **[P]** | Leading/internal warn; tail cut gate |
| **Duration / tail** `duration_s`, `expected_duration_s`, `expected_release_end_s`, `tail_cut` | Actual decoded/frame duration vs manifest range + tail/release end; `tail_cut=true` if audio ends before expected release/decay or energy at EOF exceeds silence threshold. | Always valid with manifest; missing manifest tail -> `MANIFEST_INVALID` in delivery profiles. | Gate (tail cut/duration) |
| **Band balance** `band_energy_db_rel_total{}` | Fixed bands: sub 20–60, bass 60–250, low-mid 250–500, mid 500–2k, high-mid 2k–5k, presence 5k–8k, air 8k–20k (Hz); STFT power summed over channels/frames (power-sum convention), dB relative to total 20 Hz–20 kHz energy. Record `n_fft`, `hop_length`, window, sample rate; default 4096/1024/Hann at 48 kHz **[P]**. [13] | Valid when spectral config recorded and enough frames; values not comparable across configs. No standard balance thresholds. | Advisory; shift vs prior/intent warn **[P: >3 dB outside intent]** |
| **Spectral descriptors** `centroid_hz`, `rolloff85_hz`, `flatness`, `stereo_correlation` | STFT descriptors per librosa conventions (rolloff 85% energy; flatness geometric/arithmetic 0–1; correlation computed per frame/channel pair). [13] | Advisory; config recorded; never pass/fail. | Advisory |
| **Onset-grid alignment** `scheduled_offset_ms`, `rendered_onset_offset_ms{p50,p95,max}`, `matched_count` | Symbolic: event `scheduled_time_s` vs nominal grid/declared swing/humanization (0 ms unless declared). Rendered: per-stem onset envelope around scheduled event; maximum bipartite matching; report raw and preset-calibrated latency. [AA §3][10] | Valid only with event trace + isolated stem/pre-master bus; full-mix per-note offsets = not applicable. Tolerance must be policy-selected (see §Trace). | Trace; gate symbolic invariants |
| **Missing / extra events** `missing_events[]`, `extra_onsets[]` | Scheduled events with no matched rendered onset within search window; detected onsets unmatched after matching. | Valid with trace; reverb/echo can cause extra candidates — mark confidence; per-stem only. | Warn default; profile can fail |
| **Pitch/tuning deviation** `tuning_error_cents{p50,p95_abs,max}` | Score-driven FFT/partial or mono F0 estimate on isolated sustained notes vs score target. MIR pitch tolerance ±50 cents is generic evaluation convention. [10] | Valid only on isolated monophonic stems with declared pitch targets; never gate full-mix F0. Proposed warn if p95 `|cents| > 5`. **[P]** | Advisory/warn |
| **Stem balance** `stem_rms_dbfs`, `stem_energy_share_db`, `stem_delta_vs_prior_db` | Per-stem RMS and `10·log10(E_stem/E_mix)` using aligned same-timeline files; report stem scope (`pre_master`/`post_bus`), `sums_to_mix`, channel layout. BS.1770 stem LUFS are standalone only and cannot be summed energetically. [1][FF §caching] | `stem_energy_share_db` valid only when stems align with mix and manifest declares linear sum; otherwise report per-stem RMS/LUFS only. Proposed warn on >3 dB shift outside intent. **[P]** | Advisory/warn |
| **Mono fold-down** `mono_fold_down_delta_db`, `side_mid_ratio` | Convention **[P]**: mono `m = 0.5·(L+R)`; delta vs stereo RMS across both channels; correlation/side-mid reported. | Valid for stereo; proposed warn if fold-down loss >3 dB. **[P]** | Advisory/warn |
| **Key / tempo / HPSS / embeddings** `key_estimate`, `tempo_estimate`, `hpss_ratio`, `semantic` | Advisory only; record model/profile/checkpoint/version. Tempo has half/double ambiguity; key profiles are repertoire-dependent; ML captions/embeddings are not measurements. [13][17] | Never gates; no numeric model text parsed into report fields. | Advisory |

**Common validity fields:** `measured_on` (`pre_quantization_float|exported_pcm`), `dual_mono` (bool; FFmpeg `loudnorm` defaults false and warns mono-on-stereo misestimate [7]), `sample_rate_hz`, `channels`, `channel_layout`, `duration_s`, `non_finite_samples_count`, `integrated_loudness_valid`, `integrated_short_programme`, `momentary_valid`, `short_term_valid`, `lra_valid`, `lra_stable`, `true_peak_valid`, `onset_trace_valid`, plus `invalid_reasons[]`.

## Mandatory gates vs advisory fields

- **Always mandatory (all profiles):** successful decode, format/sample-rate/channel-layout match to manifest, `non_finite_samples_count == 0`, valid manifest inputs needed for chosen gates, and no `TAIL_CUT`/duration mismatch when duration/tail is declared. These cannot be overridden.
- **Delivery profiles (`streaming-spotify@1`, `streaming-aes@1`, `broadcast-r128@1`, `stem-mix@1`, `loop@1`):** `TRUE_PEAK_EXCEEDED`, `CLIPPING`, `PRE_QUANTIZATION_OVER`, profile loudness-target miss (when `target_lufs != null`), and declared `SCHEDULE_INVALID` fail by default. Explicit manifest `overrides` MAY downgrade only `CLIPPING`, `PRE_QUANTIZATION_OVER`, and `TRUE_PEAK_EXCEEDED` from `fail` to `warn` with `{codes[], reason, approved_by}`; measurements remain and `OVERRIDE_APPLIED` is emitted. Never silently bypass safety gates.
- **Never gates:** spectral descriptors, band balance, key, tempo, HPSS, embeddings/captions, mono fold-down, stem balance, PLR/crest/LRA trend, and artifact bytes. Onset/tuning checks are trace-level: missing/extra/offset/DC/silence warnings by default, configurable to `fail` only when `strict_trace` is set in policy (e.g., loop/stem QA).
- **Short-clip rule:** below 400 ms, `integrated_loudness_valid=false` and both I and LRA are `null`; true peak and sample peak remain gates. Between 0.4 s and 60 s, I is reported with `integrated_short_programme=true`; LRA is `null`. `loop@1` and `raw-preview@1` do not target integrated loudness.

## Named policy profiles (all thresholds proposed policy unless a standard is cited)

Profile fields are resolved into the report (`name`, `version`, `target_lufs`, `tolerance_lu`, `true_peak_ceiling_dbtp`, `severity_map`, `silence`, `trace`). Unknown profile → `MANIFEST_INVALID`.

| Profile | Target I / tolerance | True-peak ceiling | Other policy defaults |
|---|---|---|---|
| `streaming-spotify@1` | −14.0 LUFS; ±0.5 LU warn **[P]** (Spotify mastering target [6]) | −1.0 dBTP fail; if I > −14.0 LUFS then −2.0 dBTP fail (Spotify guidance: keep below −1 dBTP, below −2 dBTP if louder than −14 LUFS [6]) | Clipping/non-finite/format fail; target miss warn; LRA reported, shift >3 LU vs prior/intent warn **[P]**; DC/silence warnings **[P]**; trace warn defaults. |
| `streaming-aes@1` | −16.0 LUFS (track-normalized distribution; reported AES TD1008); tolerance ±0.5 LU warn **[P]** | −1.0 dBTP fail at codec input (reported AES TD1008 [15]) | Same safety gates as streaming; verify AES primary before locking (reported). |
| `broadcast-r128@1` | −23.0 LUFS; ±0.2 LU fail (R 128 QC tolerance; ±1.0 LU is practical live tolerance, not the file-master default) [2] | −1.0 dBTP fail; R 128 measurement tolerance ±0.3 dB for 20 kHz-limited signals is recorded, not added to ceiling [2] | LRA/Tech 3342 reported (no standard LRA target); max M/S reported; measure full programme without foreground emphasis [2]. |
| `stem-mix@1` | `target_lufs: null` (measure only); per-stem LUFS/RMS reported, never summed as loudness | Master −1.0 dBTP fail; per-stem sample/true peak > 0 dBFS warn **[P]** | Stem balance/band shift >3 dB outside intent warn **[P]**; missing events warn (or fail if `strict_trace=true`); onset p95 >20 ms or max >50 ms warn **[P/MIR max]**; stem DC/clipping warnings; mono fold-down warn. |
| `loop@1` | `target_lufs: null`; no I/LRA gate; report RMS, true peak, M (if ≥0.4 s), DC, silence | −1.0 dBTP fail | Exact duration vs manifest sample count (±1 ms if only seconds) fail on mismatch **[P]**; leading silence >10 ms warn unless expected **[P]**; internal unexpected gap ≥0.25 s warn **[P]**; clipping/non-finite/tail-cut fail; trace optional/not applicable if no events. |
| `raw-preview@1` | `target_lufs: null` | Measure/report only; TP/clipping become warn **[P]** | Iteration profile: only decode/format/non-finite/manifest gates fail. Explicitly not a delivery verdict; do not use for export sign-off. |

## Render manifest inputs (analyzer-facing view)

The analyzer MUST verify referenced hashes and lengths. Logical fields: `manifest_schema` (`render-manifest/1.0`), `render_id`, `input_hash`, `source_sha256`, `score_sha256`, `graph_hash`; `engine{name, version, build_hash, math_mode}`; `seed_plan{seed_algorithm, seeds}`; `render_profile{sample_rate_hz, channels, channel_layout, sample_format, bit_depth, dither, internal_rate_hz}`; `range{start_bar, end_bar, start_s, end_s}`; `tail_policy{mode, requested_tail_s, effective_end_s, expected_release_end_s, truncated}`; `tempo_map[]`, `meter_map[]`, `bar_beat_table` (or exact rational tick rule + sample rounding rule); `swing_humanization`; `sections[]{id, bar_range, time_range_s}`; `tracks[]{id, role, voice_refs}`; `stems[]{id, path, sha256, scope(pre_master|post_bus), timeline_origin_s, duration_s, channel_layout, sums_to_mix}`; `events[]` (or `events.jsonl` artifact) `{event_id, track_id, voice_id, bar, beat, nominal_time_s, scheduled_time_s, duration_s, expected_release_end_s, pitch_hz, midi, velocity, seed_key}` with unique IDs; `outputs[]{role(master|preview|stem), path, sha256, codec, sample_rate_hz, bit_depth, channels}`; optional `pre_quantization_float{path, sha256}`; `policy{name, version}`; optional `overrides[]`; optional `intent` for edit diffs. Missing required field for a selected gate → `MANIFEST_INVALID` fail; optional metadata absent → `MANIFEST_INCOMPLETE` warn with affected metrics null.

## Score-vs-render trace checks

1. **Symbolic schedule validation (deterministic, no audio):** unique event IDs; tempo/meter map covers range; exact rational/tick → seconds → sample frame with one declared rounding rule; non-negative durations; valid voice/instrument refs; onsets inside render range; swing/humanization declared. Unexpected grid offsets fail (`SCHEDULE_INVALID`); declared offsets report `scheduled_offset_ms` and are not failures. [AA §3]
2. **Rendered onset matching (per stem/pre-master bus):** compute onset strength/energy envelope with recorded config (default hop 5 ms at 48 kHz **[P]**), search `scheduled_time_s ± search_window` (start 3× policy tolerance **[P]**), pick local attack candidate, solve maximum bipartite matching so each expected/detected event matches at most once (mir_eval model). Report matched/missing/extra, offset `{p50,p95,max}`, per-bar worst offenders, raw and calibrated offsets (preset calibration versioned). Full-mix per-note matching is not valid; full mix gets only global/energy checks. [AA §3][10]
3. **Tolerances:** generic MIR convention: onset ±50 ms, pitch ±50 cents, offset within `max(20% ref duration, 50 ms)`. [10] Proposed project trace defaults: per-stem p95 ≤20 ms and max ≤50 ms; sharp/percussive presets calibrated tighter (start p95 ≤10 ms); sustained isolated pitch p95 ≤5 cents. **[P]** A policy may set `strict_trace=true` to make missing events/offset breaches fail.
4. **Effects caveat:** heavy saturation/compression/reverb/sidechain can destroy direct onset mapping on processed stems. Run trace on appropriate pre-master/isolated stems where available; if a check cannot be performed, emit `ANALYSIS_NOT_APPLICABLE` info and `null` — never report a pass.
5. **Tail/release check:** compute last frame above silence threshold and compare to manifest `expected_release_end_s`; `tail_cut` fails if file ends early or energy at EOF exceeds threshold; trailing silence mismatch >0.5 s warns **[P]**. Optional stem-sum check: if `sums_to_mix=true`, report residual RMS (`sum(stems) − mix`) and `stem_sum_residual_db`; warning threshold to be calibrated before gating.

## Finding codes and severities

`verdict.status` = any `fail` → `fail`; else any `warn` → `warn`; else `pass`. Finding fields: `code`, `severity` (`fail|warn|info`), `layer` (`gate|trace|advisory`), `scope` (`mix|stem|bar|section|event`), optional `stem`, `section_id`, `event_id`, `bar_range`, `time_range_s`, `measured` (unit-suffixed), `threshold`, `message` (templated), optional `suggestion`, `override_applied`. Sort deterministically by severity rank, scope/time/bar, code, location key.

| Codes | Default severity / layer | Meaning |
|---|---|---|
| `DECODE_ERROR`, `FORMAT_MISMATCH`, `MANIFEST_INVALID` (fail); `MANIFEST_INCOMPLETE` (warn) | gate | Unreadable, wrong format/layout/rate, missing required manifest data, optional metadata absent. |
| `NON_FINITE_SAMPLES` | fail / gate | NaN/Inf count >0; never override. |
| `TRUE_PEAK_EXCEEDED`, `CLIPPING`, `PRE_QUANTIZATION_OVER` | fail / gate; override-capable except pre-quant over | Ceiling breach, full-scale sample run, float over-range on pre-quantization master. |
| `TAIL_CUT`, `DURATION_MISMATCH` | fail / gate | Audio ends before expected release/tail or duration/format mismatch. |
| `LOUDNESS_TARGET_MISS`, `LOUDNESS_SHORT_PROGRAMME` | fail in broadcast, warn in streaming; info / gate-report | Target outside tolerance; I reported on 0.4–3 s clip. |
| `DC_OFFSET`, `SILENCE_LEADING`, `SILENCE_UNEXPECTED`, `TAIL_SILENCE_MISMATCH` | warn / gate-report | Policy-threshold DC/silence/tail issues; list times/ranges. |
| `SCHEDULE_INVALID` | fail / trace | Broken symbolic events/tempo/map/grid invariant. |
| `SCHEDULE_MISSING_EVENT`, `SCHEDULE_EXTRA_ONSET`, `ONSET_OFFSET_EXCEEDED` | warn (fail if `strict_trace`) / trace | Trace mismatch/offset breach; include event IDs, bar/beat, offsets. |
| `PITCH_DEVIATION`, `BAND_BALANCE_SHIFT`, `STEM_BALANCE_SHIFT`, `MONO_FOLD_DOWN_LOSS`, `LRA_SHIFT` | warn / advisory | Comparative geometry/balance/tuning issues; declare intent/reference context. |
| `KEY_ESTIMATE_MISMATCH`, `TEMPO_ESTIMATE_AMBIGUOUS` | info / advisory | Diagnostic only; never gate. |
| `ANALYSIS_NOT_APPLICABLE` | info / trace | Check skipped; metric null with reason. |
| `ARTIFACT_GENERATION_FAILED`, `OVERRIDE_APPLIED` | warn / info (artifact layer) | Artifact failure does not change audio verdict; override records info/warn. |
| Diff-only: `ALIGNMENT_OFFSET`, `UNEXPECTED_CHANGE`, `HARD_LIMIT_REGRESSION` | warn, warn/fail / diff | Nonzero same-engine lag; change outside intent; new hard-limit breach. |

## Deterministic summary text rules

`summary_text` MUST be a pure function of validated report JSON with fixed English templates (`summary_locale: "en"`), UTF-8, `\n`, single trailing newline, no wall-clock/absolute paths/randomness/LLM text. Finding `message` values also come from fixed templates. Ordering: severity `fail`, `warn`, `info`; then `bar_range[0]`, `time_range_s[0]`, `code`, `scope`, `stem`, `section_id`, `event_id`. Number formatting: LUFS/LU/dBTP/dBFS/dB/ms/cents → 1 decimal; seconds → 2 decimals; Hz → integer; counts → integer; ratios → 3 decimals; round half away from zero; normalize `-0.0` to `0.0`; `null` → `n/a` (with validity reason when gate-relevant). First line: `<STATUS>: <f> fail, <w> warn, <i> info | I=<integrated_lufs|n/a> LUFS (target <target|none>, Δ=<delta|n/a> LU) | TP=<true_peak_dbtp|n/a> dBTP (ceiling <ceiling|n/a>) | LRA=<lra_lu|n/a> LU | surface=<measured_on>`. Then one line per finding up to 20 lines, always including all `fail`s; aggregate truncation as `... and N more <severity> findings (CODE×count, ...)`. Append an `Advisory:` line only when advisory fields are present (key/tempo/tuning/stereo), never gating. Exact example: `FAIL: ...` shown in §Example report.

## Diff schema (`audition-diff/1.0`)

Required fields: `schema`; `a`, `b` (`{report_id, render_id, manifest_sha256, pcm_sha256}`); optional `generated_at` (excluded from ID); `alignment{method(zero|xcorr|sample_offset|dtw), offset_samples, offset_ms, gain_matched_lu, sample_rate_match, channel_layout_match}`; `sample{bit_exact, max_abs_diff, rms_diff_db_rel, changed_fraction, corr_loudness_normalized}`; `levels{integrated_delta_lu, true_peak_delta_dbtp, lra_delta_lu, rms_delta_db, valid_flags}`; `spectral{log_mel_cosine, log_mel_mae_db, band_delta_db{}, config}`; `timing{onset_offset_p95_delta_ms, matched_event_delta, missing_delta, extra_delta}`; `affected_bars[]`/`affected_sections[]` (bar range + top metric deltas, proposed reporting localization when band ≥3 dB, loudness ≥1 LU, or timing change **[P]**); `intent{declared, bar_range, time_range_s, description, expected_metrics[]}|null`; `unexpected_changes[]`; `findings[]`; `verdict`; `summary_text`. Rules: verify sample rate/layout match first; same-engine renders expect zero-sample lag and report `ALIGNMENT_OFFSET` before sample diffs; gain-normalize (subtract I-LUFS delta or least-squares scalar, state which) before correlation; correlation is a phase-sensitive identity check, not a quality score; DTW only for unlike recordings/intended timing edits and never masks fixed-grid error; changes inside declared intent matching declared direction are expected, everything else outside is unexpected; hard-limit regressions always fail/unexpected. [AA §5][10]

## Artifacts

Emit relative paths under artifacts with `{kind, path, media_type, sha256, config{analyzer_version, stft/size/scale/drange/window...}}`: `spectrogram_overview.png|svg` (log fscale, fixed dB range e.g. 96 dB, ≥1600×800, section/bar markers, legend), `waveform_overview.png` (peak filter, split channels, ≥1600×400), `loudness_curve.csv` (+ optional PNG; M/S, target/ceiling), `onset_matches.jsonl`/`onset_trace.csv`, `band_energy.csv`, optional `crops/*.png` around `fail`/`warn` findings with event markers, optional per-stem small-multiples spectrogram. Keep large per-bar/per-stem arrays in separate CSV/JSON artifacts; embed only summaries in report. Never pixel-diff images; test existence, decodability, dimensions, and metadata. [AA §5][7][13]

## Tooling choices (pinned observations 2026-12-27)

- **Gate/fast path (Rust, default):** `ebur128` 0.1.11 (MIT, published 2026-10-26; implements M/S/I, LRA, true-peak scanning, arbitrary sample rates; README claims all Tech 3341/3342 tests pass; optional `precision-true-peak` feature — record feature set). Validate independently with EBU vectors. Own DSP: `rustfft` 6.4.1, `realfft` 3.5.1 (STFT/band/onset), `hound` 3.5.1 (WAV I/O), `symphonia` 0.6.1 (MPL-2.0; FLAC/Opus decode), `rubato` 5.1.1 (resampling if needed), `plotters` 0.3.7 + `image` 0.25.10/`png` 0.18.1 (PNG/SVG). Versions verified on crates.io 2026-12-27. [11][12]
- **Optional CLI cross-check:** FFmpeg `ebur128=peak=true` (peak mode defaults to `none`; true peak requires libswresample build), `astats`, `silencedetect`, `showspectrumpic`, `showwavespic`. Pin exact FFmpeg build; respect LGPL-2.1+/GPL build obligations; do not use `loudnorm` defaults as policy. SoX `stat`/`spectrogram` optional; crest factor is linear there. [7][8][9]
- **Advisory sidecar (optional, pinned):** librosa 1.1.0 (ISC; Python ≥3.13) for STFT/spectral/chroma/key/onset advisory; pyloudnorm 0.2.0 (MIT; BS.1770-4, no advertised true peak — cross-check only); mir_eval 0.8.2 (MIT; matching semantics tests). Reported versions; verify at pin time. Avoid Essentia (AGPL-3.0-only), aubio (GPL-3.0-or-later), madmom models (CC BY-NC-SA 4.0) in a proprietary distribution; Basic Pitch 0.4.0 (Apache-2.0) only as fallback transcription when symbolic events are missing; Demucs never for gates; CLAP/LALM off by default, advisory text only. [13][14][10][17]
- **Provenance/cache key:** record analyzer name/version/build hash, feature flags, meter oversampling, spectral/onset config, policy name@version, contract version; cache key = SHA-256 over `(pcm_sha256, analyzer_version, JCS(config), policy_id, contract_version)`. `report_id` = SHA-256 of JCS canonical report excluding `report_id`, `generated_at`, artifact bytes/paths.

## Calibration and test fixtures

1. **Meter conformance (non-negotiable):** EBU Tech 3341 Table 1 signals 1–23 across 44.1/48/96 kHz (M/S/I expected ±0.1 LU; true-peak signals 15–23 accepted +0.2/−0.4 dBTP); Tech 3342 LRA vectors ±1 LU. Run through `ebur128` crate, pinned FFmpeg/libebur128 cross-check; these are meter tests, not music targets. [3 §2.6, Table 1][4 Table 1]
2. **Signal/reference fixtures (deterministic, hashed in manifest):** 997 Hz sine: single channel 0 dBFS ≈ −3.01 LKFS; stereo in-phase −23 dBFS per channel ≈ −23.0 LUFS; dual-mono vs mono +3.01 LU; white noise → flatness ≈1; full-scale DC → exact DC/RMS; digital silence; known clipping plateau → exact run/sample counts; fs/4 and fs/6 phase-shifted tones → TP > sample peak (Tech 3341 15–23); impulse/sweep → STFT centroid/band sanity; 100 ms sine → `integrated_lufs: null` while TP valid; 30 s vs 61 s dynamic fixture → LRA unstable/null vs stable; NaN/Inf/denormal injection; pre-quantization `|x|>1.0`; reverb tail cutoff; mono fold-down anti-phase; multichannel layout weights (Ls/Rs 1.41, LFE excluded) if supported. [1][3][4][16]
3. **Renderer/trace fixtures:** deterministic mini-songs with hashed event manifests; known click/tone sequences with injected onset jitter (±5/±20/±60 ms) → matched/missing/extra and p95/max; tail-cut and missing-stem cases; golden `audition-report` snapshots with per-field tolerances and exact `summary_text`; refactor classes: Class A bit-exact PCM, Class B RMS difference < −70 dB relative (exclude 1 s ends for clips ≥4 s), true-peak rise ≤0.01 dB, EQ curve ≤0.05 dB (Matchering precedent, not a standard; reported). [16]
4. **Intent/diff tests:** known edit (e.g., +3 dB high shelf bars 9–16) must localize to those bars, show correct direction, and report no unintended changes/hard-limit regressions elsewhere. Artifact smoke tests (PNG/SVG parse, dimensions, metadata); repeated-render PCM hash determinism; policy calibration on fixtures/internal tracks before promoting any **[P]** threshold.

## Schema sketch (`audition-report/1.0`)

```json
{
  "schema": "audition-report/1.0",
  "report_id": "sha256:...",
  "generated_at": "2026-12-27T12:00:00Z",
  "render": {
    "render_id": "string", "input_hash": "sha256:...", "manifest_sha256": "sha256:...",
    "engine": "string", "sample_rate_hz": 48000, "channels": 2,
    "channel_layout": "stereo", "bit_depth": "integer|null", "duration_s": "number"
  },
  "policy": {
    "name": "streaming-spotify", "version": 1,
    "target_lufs": "number|null", "tolerance_lu": "number|null",
    "true_peak_ceiling_dbtp": "number|null", "strict_trace": "boolean"
  },
  "provenance": {
    "contract_version": "1.0", "loudness_standard": "ITU-R BS.1770-6",
    "analyzers": [{"name": "string", "version": "string", "build": "string", "config_sha256": "sha256:..."}]
  },
  "validity": {
    "measured_on": "pre_quantization_float|exported_pcm", "dual_mono": false,
    "integrated_loudness_valid": true, "integrated_short_programme": false,
    "momentary_valid": true, "short_term_valid": true, "lra_valid": true,
    "lra_stable": true, "true_peak_valid": true, "onset_trace_valid": true,
    "non_finite_samples_count": 0, "invalid_reasons": []
  },
  "verdict": {"status": "pass|warn|fail", "fail_count": 0, "warn_count": 0, "info_count": 0},
  "levels": {
    "integrated_lufs": "number|null", "delta_to_target_lu": "number|null",
    "max_momentary_lufs": "number|null", "max_short_term_lufs": "number|null",
    "loudness_range_lu": "number|null", "true_peak_dbtp": "number|null",
    "true_peak_headroom_to_ceiling_db": "number|null", "sample_peak_dbfs": "number|null",
    "rms_dbfs": "number|null", "crest_factor_db": "number|null", "plr_lu": "number|null",
    "dc_offset_max_fs": "number|null", "clip_runs_count": 0, "clipped_samples_count": 0,
    "float_over_count": 0, "leading_silence_s": "number|null", "trailing_silence_s": "number|null",
    "tail_cut": false, "surfaces": {"pre_quantization_float": "Levels|null", "exported_pcm": "Levels|null"}
  },
  "sections": [{"id": "string", "bar_range": [1, 4], "time_range_s": [0.0, 8.0], "integrated_lufs": "number|null", "true_peak_dbtp": "number|null", "flags": ["string"]}],
  "stems": [{"id": "string", "role": "string", "scope": "pre_master|post_bus", "rms_dbfs": "number|null", "integrated_lufs": "number|null", "true_peak_dbtp": "number|null", "sample_peak_dbfs": "number|null", "dc_offset_fs": "number|null", "clip_runs_count": 0, "stem_energy_share_db": "number|null"}],
  "spectral": {"method": "object", "band_energy_db_rel_total": "object", "centroid_hz": "object", "rolloff85_hz": "object", "flatness": "object", "stereo_correlation": "number|null"},
  "tonal": {"advisory": true, "authored_key": "string|null", "key_estimate": "object|null", "tuning_error_cents": "object|null"},
  "rhythm": {"authored_tempo_bpm": "number|null", "tempo_estimate": "object|null", "schedule": {"events_expected": 0, "matched_count": 0, "missing_events": [], "extra_onsets": [], "onset_offset_ms": {"p50": "number|null", "p95": "number|null", "max": "number|null"}, "tail": "object"}},
  "semantic_advisory": {"enabled": false, "items": []},
  "findings": [{"code": "string", "severity": "fail|warn|info", "layer": "gate|trace|advisory", "scope": "mix|stem|bar|section|event", "bar_range": [1, 4], "time_range_s": [0.0, 8.0], "measured": "object", "threshold": "object", "message": "string", "suggestion": "string?", "override_applied": false}],
  "artifacts": [{"kind": "string", "path": "artifacts/...", "media_type": "image/png", "sha256": "sha256:...", "config": "object"}],
  "summary_text": "string"
}
```

## Example report (illustrative values; `exported_pcm` surface)

```json
{
  "schema": "audition-report/1.0",
  "render": {"render_id": "render_01h...", "engine": "engine@1.2.3", "sample_rate_hz": 48000, "channels": 2, "channel_layout": "stereo", "bit_depth": 24, "duration_s": 192.0},
  "policy": {"name": "streaming-spotify", "version": 1, "target_lufs": -14.0, "tolerance_lu": 0.5, "true_peak_ceiling_dbtp": -2.0, "base_true_peak_ceiling_dbtp": -1.0},
  "provenance": {"contract_version": "1.0", "loudness_standard": "ITU-R BS.1770-6", "analyzers": [{"name": "ebur128", "version": "0.1.11", "build": "sha256:...", "config_sha256": "sha256:..."}]},
  "validity": {"measured_on": "exported_pcm", "dual_mono": false, "integrated_loudness_valid": true, "integrated_short_programme": false, "momentary_valid": true, "short_term_valid": true, "lra_valid": true, "lra_stable": true, "true_peak_valid": true, "onset_trace_valid": true, "non_finite_samples_count": 0, "invalid_reasons": []},
  "verdict": {"status": "fail", "fail_count": 2, "warn_count": 2, "info_count": 0},
  "levels": {"integrated_lufs": -12.6, "delta_to_target_lu": 1.4, "max_momentary_lufs": -9.4, "max_short_term_lufs": -10.8, "loudness_range_lu": 6.2, "true_peak_dbtp": 0.2, "true_peak_headroom_to_ceiling_db": -2.2, "sample_peak_dbfs": -0.1, "rms_dbfs": -15.8, "crest_factor_db": 15.7, "plr_lu": 12.8, "dc_offset_max_fs": 0.0004, "clip_runs_count": 3, "clipped_samples_count": 41, "float_over_count": 0, "leading_silence_s": 0.02, "trailing_silence_s": 1.3, "tail_cut": false},
  "spectral": {"method": {"n_fft": 4096, "hop_length": 1024, "window": "hann", "sample_rate_hz": 48000}, "band_energy_db_rel_total": {"sub_20_60": -19.0, "bass_60_250": -8.0}},
  "rhythm": {"authored_tempo_bpm": 128.0, "schedule": {"events_expected": 1342, "matched_count": 1341, "missing_events": ["lead:bar21:beat3"], "extra_onsets": 3, "onset_offset_ms": {"p50": 4.0, "p95": 11.0, "max": 22.0}}},
  "findings": [
    {"code": "TRUE_PEAK_EXCEEDED", "severity": "fail", "layer": "gate", "scope": "section", "bar_range": [17, 24], "time_range_s": [32.0, 48.0], "measured": {"true_peak_dbtp": 0.2}, "threshold": {"ceiling_dbtp": -2.0, "base_ceiling_dbtp": -1.0}, "message": "True peak +0.2 dBTP exceeds the -2.0 dBTP ceiling in bars 17-24 (32.00-48.00 s)."},
    {"code": "CLIPPING", "severity": "fail", "layer": "gate", "scope": "mix", "bar_range": [17, 24], "time_range_s": [41.2, 41.3], "measured": {"clip_runs_count": 3, "clipped_samples_count": 41}, "threshold": {"clip_runs_allowed": 0}, "message": "3 full-scale runs (41 samples) occur in bars 17-24 near 41.20 s."},
    {"code": "LOUDNESS_TARGET_MISS", "severity": "warn", "layer": "gate", "scope": "mix", "measured": {"integrated_lufs": -12.6, "delta_to_target_lu": 1.4}, "threshold": {"target_lufs": -14.0, "tolerance_lu": 0.5}, "message": "-12.6 LUFS is +1.4 LU above the -14.0 LUFS target (tolerance 0.5 LU)."},
    {"code": "SCHEDULE_MISSING_EVENT", "severity": "warn", "layer": "trace", "scope": "stem", "stem": "lead_synth", "bar_range": [21, 21], "measured": {"missing_count": 1}, "threshold": {"missing_allowed": 0}, "message": "Scheduled event lead:bar21:beat3 has no matched rendered onset on stem lead_synth."}
  ],
  "artifacts": [{"kind": "spectrogram_overview", "path": "artifacts/render_01h/spectrogram_overview.png", "media_type": "image/png", "config": {"size": [1600, 800], "fscale": "log", "drange_db": 96, "window": "hann"}}],
  "summary_text": "FAIL: 2 fail, 2 warn, 0 info | I=-12.6 LUFS (target -14.0, +1.4 LU) | TP=+0.2 dBTP (ceiling -2.0) | LRA=6.2 LU | surface=exported_pcm\n[TRUE_PEAK_EXCEEDED] bars 17-24 (32.00-48.00 s): True peak +0.2 dBTP exceeds the -2.0 dBTP ceiling in bars 17-24 (32.00-48.00 s).\n[CLIPPING] bars 17-24 (41.20-41.30 s): 3 full-scale runs (41 samples) occur in bars 17-24 near 41.20 s.\n[LOUDNESS_TARGET_MISS] mix: -12.6 LUFS is +1.4 LU above the -14.0 LUFS target (tolerance 0.5 LU).\n[SCHEDULE_MISSING_EVENT] stem lead_synth bar 21: Scheduled event lead:bar21:beat3 has no matched rendered onset on stem lead_synth.\n"
}
```

## Evidence and verification notes

- **Re-verified 2026-12-27 from primary sources:** ITU-R BS.1770-6 official page/PDF (status, approval date, Annex 1 gating/weights, Annex 2 true-peak 4×/48-tap), BS.1770-5 PDF mirror for continuity; EBU R 128 PDF (target −23, ±1.0 practical, ±0.2 QC, −1 dBTP, ±0.3 dB measurement tolerance); EBU Tech 3341 PDF (0.4 s/3 s windows, true-peak test tolerances, LRA 60 s indicator); EBU Tech 3342 PDF (3 s/≥10 Hz, −70/−20 gates, 10th–95th percentiles, ±1 LU test tolerance); Spotify artist loudness page (−14 LUFS, TP guidance); FFmpeg filters docs (`ebur128` peak default, `loudnorm` defaults/dual_mono, `silencedetect` defaults, image filters); `ebur128` 0.1.11 metadata/README; crates.io versions for Rust tooling; `mir_eval` transcription docs (onset ±50 ms, pitch ±50 cents, offset max(20%, 50 ms), bipartite matching). [1]–[12]
- **(reported) / not independently re-verified in this pass:** BS.1770-4 behavior of pyloudnorm; librosa 1.1.0 metadata/license/Python requirement; AES TD1008.1.21-9 numbers (AES page returned 403); EBU R 128 s2 exact numeric glyphs (PDF text extraction lost numeric glyphs; values as reported: −23 default, −20 to −16 interim range); Tech 3343 PLR phrasing; Matchering 2.1.0 regression classes and short-clip/dual-mono changelog; FAD/ViSQOL/CLAP/LLM reliability claims. Verify before locking profiles/tooling that depend on them. [13]–[16]
- 4× true-peak oversampling has informative worst-case under-read `20·log10(cos(π·f_norm/n))` (~0.55 dB at 0.45 fs, ~0.69 dB at Nyquist) plus filter pass-band/ripple tolerances, so leave margin under delivery ceilings and validate with EBU vectors. [1 Annex 2 Attachment 1][3]

## Conflicts

1. **BS.1770-5 vs -6:** exploratory docs cite BS.1770-5 (11/2023); ITU now lists BS.1770-6 (12/2026, approved 2026-12-15, in force). Contract baseline is -6; Annex 1/2 core algorithm matches -5, but higher-sample-rate attachments/coefficients were added — pinned meters must be re-validated across rates. [1]
2. **Loudness target contexts:** EBU −23 LUFS, Spotify −14 LUFS (with −2 dBTP conditional guidance for louder masters), reported AES −16 LUFS, FFmpeg `loudnorm` default −24 LUFS; none is universal. Use named profiles and record the chosen one. [2][6][7][15]
3. **Tolerances are not interchangeable:** R 128 ±0.2 LU = QC measurement; Tech 3341 ±0.1 LU = EBU Mode meter minimum requirement; R 128 ±0.3 dB = true-peak measurement tolerance for 20 kHz-limited signals; Tech 3341 +0.2/−0.4 dBTP = true-peak test acceptance; Tech 3342 ±1 LU = LRA test acceptance. Name the tolerance source in every use. [2][3][4]
4. **Short-clip loudness:** Matchering returns no loudness under 400 ms while true peak remains valid; BS.1770 gates on 400 ms complete blocks; EBU Mode flags LRA unstable for first 60 s. Contract: I `null` <400 ms, LRA `null`/unstable <60 s; never report −70 as a measurement. [1][3][4][16]
5. **Mono/dual-mono:** FFmpeg `loudnorm` defaults `dual_mono=false` and warns mono-on-stereo is perceptually misestimated; Matchering measures mono as dual mono. Contract records `dual_mono` per report and uses `false` for stems unless policy declares playback-as-stereo. [7][16]
6. **Stem aggregation:** BS.1770 channel weights assume simultaneous playback; independent stem LUFS do not sum to mix loudness. Report per-stem LUFS/RMS separately and use aligned energy share or RMS only when stems share timeline and scope is declared. [1][FF]
7. **License conflict:** FFmpeg GPL builds, SoX GPL app/possibly GPL builds, Essentia AGPL-3.0, aubio GPL-3.0, madmom noncommercial models conflict with proprietary distribution; permissive Rust path + optional isolated advisory sidecar avoids most. [7][8][13][14][16][17]
8. **Processed stems vs score trace:** heavy effects/sidechain intentionally break direct onset correspondence; trace must run on appropriate stems/pre-master buses or report not applicable. [AA §7]
9. **Reported-only values:** AES TD1008, Tech 3343 PLR wording, Matchering tolerances, and library versions from exploratory findings were not all re-verified; keep them marked until verified. [13]–[16]

## Not found

- No standards-based thresholds for band balance, DC offset, silence durations, spectral descriptors, crest/PLR targets, stem balance, transient/attack integrity, or "good mix" were found in BS.1770/EBU documents; all such numbers here are labeled **[P]**. [AA §Not found]
- No official standard for an audition-report or diff schema, finding taxonomy, or deterministic summary grammar; this contract is a synthesis.
- No mature, independently validated comprehensive Rust MIR library; no `audio_analysis`/`audio-analysis` crate on crates.io; young Rust MIR crates are unvetted for gates. [AA §Not found]
- No single perceptual quality metric validated for arbitrary musical mix changes (FAD/ViSQOL are corpus/impairment-oriented; PEAQ out of scope).
- No official Apple numeric stereo LUFS target found; reported "Apple ≈ −16 LUFS" is secondary/folklore and not a profile here. [MC Not found]

## Open questions

1. Should streaming `LOUDNESS_TARGET_MISS` be warn-only (current proposal) or fail outside a wider delivery tolerance? Should the conditional −2 dBTP ceiling at I > −14 LUFS be exact policy?
2. Who may sign an aesthetic clipping/true-peak override in product/agent workflows? v1 requires `approved_by`/`reason`; confirm agents cannot self-approve delivery overrides.
3. Confirm default `dual_mono` for mono delivery masters vs mono stems and channel layouts beyond stereo (weights/fixtures).
4. Do we add attack/transient envelope comparison as an advisory metric in v1.1 once preset-specific thresholds are calibrated? Current v1 treats it out of gates.
5. What is the canonical bar/section loudness convention for bars shorter than 400 ms — M-window clipped to section, ungated RMS, or `null`? v1 reports I only if ≥400 ms and otherwise RMS/M; validate on fixtures.
6. What stem-balance metric best predicts mix problems (energy share vs masked/partial loudness), and should `sums_to_mix=true` residual have a failure threshold?
7. Should delivery profiles also gate true peak on decoded lossy previews (Opus/AAC), given codec overshoot? v1 checks exported PCM only and reports lossy decode as advisory if added.
8. Which policy thresholds pass calibration on internal fixtures/tracks before `[P]` is promoted to stable profile versions?

## References

1. ITU-R, *Recommendation ITU-R BS.1770-6 (12/2026): Algorithms to measure audio programme loudness and true-peak audio level*, approved 2026-12-15, in force. https://www.itu.int/rec/R-REC-BS.1770-6-202612-I/en ; PDF https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.1770-6-202612-I!!PDF-E.pdf (accessed 2026-12-27). Prior version: BS.1770-5 (11/2023), https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en ; mirror PDF https://pforret.github.io/leqm-nrt/leqm/R-REC-BS.1770-5-202311.pdf. Sections used: Annex 1 (400 ms/75% overlap, gates −70 LKFS/−10 dB, Table 3 weights 1.0/1.41, LFE excluded, 997 Hz note), Annex 2 (true peak 12.04 dB, 4× to 192 kHz, 48-tap FIR, ≥192 kHz reporting), Annex 2 Attachment 1 (under-read).
2. European Broadcasting Union, *EBU R 128-2023: Audio loudness normalisation and permitted maximum level of audio signals* (v5, Nov 2023). https://tech.ebu.ch/docs/r/r128.pdf (accessed 2026-12-27). Recommendations h–m: target −23.0 LUFS, ±1.0 LU practical, ±0.2 LU QC, true peak not exceed −1 dBTP, ±0.3 dB measurement tolerance for 20 kHz-limited signals; LRA per Tech 3342.
3. EBU, *EBU Tech 3341-2023: Loudness Metering: 'EBU Mode' Metering to Supplement EBU R 128 Loudness Normalization* (v4, Nov 2023). https://tech.ebu.ch/docs/tech/tech3341.pdf (accessed 2026-12-27). §2.2 M=0.4 s / S=3 s / I gated, update rates; §2.4 LRA unstable during first 60 s; §2.6 Table 1 M/S/I ±0.1 LU, true peak signals 15–23 +0.2/−0.4 dBTP.
4. EBU, *EBU Tech 3342-2023: Loudness Range: A Measure to Supplement EBU R 128 Loudness Normalization* (v4, Nov 2023). https://tech.ebu.ch/docs/tech/tech3342.pdf (accessed 2026-12-27). §3.1 algorithm: 3 s windows at ≥10 Hz, abs gate −70 LUFS, rel gate −20 LU, 10th–95th percentile range; Table 1 LRA test tolerance ±1 LU.
5. EBU, *EBU Tech 3343-2023: Guidelines for Production of Programmes in Accordance with EBU R 128* (v4, Nov 2023), https://tech.ebu.ch/docs/tech/tech3343.pdf — PLR defined as peak level minus loudness level (reported in exploratory findings, not re-fetched this pass).
6. Spotify for Artists, *Loudness normalization on Spotify* (© 2026), https://support.spotify.com/us/artists/article/loudness-normalization/ (accessed 2026-12-27): playback normalization −14 LUFS per ITU 1770; mastering target −14 LUFS, TP below −1 dBTP, below −2 dBTP if master louder than −14 LUFS; 1 dB headroom for lossy encoders.
7. FFmpeg project, *FFmpeg Filters Documentation*, https://ffmpeg.org/ffmpeg-filters.html (accessed 2026-12-27): §20.10 `ebur128` (peak mode `none` default, `true` requires libswresample, `dualmono`, target default −23); §8.97 `loudnorm` (defaults I=−24, LRA=7, TP=−2, `dual_mono=false`, 192 kHz dynamic upsample, linear fallback); §8.107 `silencedetect` (default −60 dB/2 s); §8.59 `astats`; §20.27 `showspectrumpic`; §20.30 `showwavespic`.
8. FFmpeg project, *FFmpeg License and Legal Considerations*, https://ffmpeg.org/legal.html (accessed 2026-12-27): LGPL-2.1+ base, GPL if built with GPL parts.
9. SoX, *sox(1) manual page* (Debian trixie, page dated 2014-12-31), https://manpages.debian.org/trixie/sox/sox.1.en.html (accessed 2026-12-27): `stat` mean amplitude/DC, crest factor as linear ratio not dB, flat factor, peak count, `spectrogram` PNG.
10. `mir_eval` documentation, transcription module, https://mir-eval.readthedocs.io/latest/api/transcription.html (accessed 2026-12-27): note matching onset ±50 ms (0.05 s), pitch ±50 cents, offset within max(20% ref duration, 50 ms), maximum bipartite matching. Version 0.8.2 MIT (reported).
11. `ebur128` Rust crate 0.1.11 (MIT, published 2026-10-26): https://docs.rs/ebur128/latest/ebur128/ ; https://crates.io/crates/ebur128 ; https://github.com/sdroege/ebur128 (README: M/S/I per EBU Tech 3341, LRA per Tech 3342, true-peak scanning, arbitrary sample rates, passes all EBU Tech 3341/3342 tests — README claim requiring independent validation). Crates.io metadata shows optional `precision-true-peak` feature (accessed 2026-12-27).
12. crates.io API metadata (accessed 2026-12-27): `rustfft` 6.4.1, `realfft` 3.5.1, `rubato` 5.1.1, `hound` 3.5.1, `symphonia` 0.6.1, `plotters` 0.3.7, `image` 0.25.10, `png` 0.18.1. `symphonia` MPL-2.0; others permissive as listed in exploratory findings.
13. librosa 1.1.0 documentation (reported; https://librosa.org/doc/1.1.0/): `stft` (`n_fft=2048`, Hopf default etc.), spectral centroid/rolloff (default 85%)/flatness, onset strength, beat/tempo, tuning, DTW; ISC license, Python ≥3.13 (reported).
14. pyloudnorm 0.2.0 (PyPI 2026-01-04; MIT), https://pypi.org/project/pyloudnorm/ , https://github.com/csteinmetz1/pyloudnorm — BS.1770-4 integrated loudness and Tech 3342-based LRA; no true-peak advertised (reported).
15. AES, *AES TD1008.1.21-9 (2021)* — reported via `music-craft-and-ideas.md` as −16 LUFS track-normalized, −14 LUFS album-loudest-track, −1 dBTP at codec input; AES page returned 403 on 2026-12-27, not independently verified. Also EBU R 128 s2 (streaming; v2/v3, https://tech.ebu.ch/docs/r/r128s2v2_0.pdf, numeric glyphs not extracted; values as reported: −23 default, −20 to −16 interim).
16. Matchering 2.1.0 regression suite/tolerance classes and changelog (reported via exploratory findings; https://github.com/sergree/matchering/blob/2.1.0/tools/regress/README.md , https://github.com/sergree/matchering/blob/master/CONTRIBUTING.md): Class A bit-exact; Class B RMS difference <−70 dB relative (excluding 1 s ends for clips ≥4 s), true-peak rise ≤0.01 dB, EQ curve ≤0.05 dB; short-clip `None` loudness <400 ms, dual-mono measurement, pre-quantization measurement; GPL-3.0-or-later (precedent, not a standard).
17. Companion exploratory files: `docs/research/audio-analysis-for-agents.md` [AA], `docs/research/file-formats-determinism.md` [FF], `docs/research/music-craft-and-ideas.md` [MC], `docs/research/agent-tooling-prior-art.md`, `docs/research/dsp-synthesis-techniques.md` (accessed 2026-12-27); not source of truth.
