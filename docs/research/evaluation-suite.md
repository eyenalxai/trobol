# Evaluation Suite for Agent Music Making and Revision

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27  
**Status:** Decision-ready v1 proposal. No implementation exists in this document.  
**Scope:** Evaluation of agents using the native, agent-first, sample-free music system: composing, scoped editing, repairing delivery problems, rendering stems, inspecting musical state, revising from structured feedback, and reproducing work. Excludes UI, live performance, music education, prompt-to-audio models, and model training. Aesthetic judgement is human-owned.

**Citation convention:** `[P#]` = primary source fetched on 2026-12-27. `[R#]` = exploratory file in this directory, treated as secondary synthesis and not source of truth. **Proposed** means a design decision, not a finding. **Policy** means a tunable threshold, not a standard.

## Decisions at a glance

1. **v1 has 11 tasks:** eight required workflow tasks plus sample-free, seed determinism, and incremental cache-invalidation tasks. Negative cases are task variants, not extra tasks.
2. **Grade outcomes, not trajectories.** The runner checks the final project and independently re-renders/re-analyzes it. It records tool calls and retries but does not require one exact tool sequence [P2][P3].
3. **Two determinism tiers.** Symbolic events and seeds are exact everywhere; bit-identical audio is required only for a pinned engine build/settings in fresh processes [R5].
4. **Automated gates cover safety, delivery, scope, structure, and reproducibility only.** Pitch/tempo estimates, embeddings, "groove scores", and LLM judges never gate musicality [R1][R3].
5. **Aesthetic evaluation is separate and human-owned.** Blinded listening produces human evidence, not automated pass/fail assertions.
6. **All tasks require a reference solution that passes every grader before the suite is trusted** [P3]. Thresholds are calibrated from that baseline; capability scores are not forced to a target on day one.

## Task catalog

**Design grounding.** The suite favors bounded, verifiable edits over open-ended "make it good" prompts because general LLMs struggle with song-level multi-step music reasoning [P4]. Transform tasks isolate scoped operations; the composition task is checked by explicit musical constraints plus human review. The edit-audition-refine loop and scope hierarchy follow IteraSong's design [P5]; symbolic constraint testing follows Not that Groove [P1]; outcome grading and efficiency/logging metrics follow Anthropic's eval and tool guidance [P2][P3].

### Fixtures and shared conventions

The fixtures are small synthetic projects, not songs or copied Strudel/Tidal patterns. Every fixture has a read-only manifest with file SHA-256 hashes, engine/library versions, seed plan, target profile, expected symbolic output, and expected diagnostics.

| Fixture | Contents | Used by |
|---|---|---|
| `FX-EMPTY` | Blank 8-bar project: 4/4, 110 BPM, C natural minor, built-in sample-free kit slots for kick/snare/hat/bass/pad/lead; zero events. | E01 |
| `FX-POP8` | 8 bars, 48 kHz stereo, sections A (bars 1–4) and B (bars 5–8); kick, snare, hat, bass, pad, lead; A and B progressions Cm–A♭–E♭–B♭; lead stays in range after +3 semitones; bar 7 has a sustained pad chord and a kick onset on beat 3; bar 3 beat 4.5 is a guaranteed silent instant; master chain is only a linear −3 dB gain; seed 17. | E02–E09 |
| `FX-CLIP` | `FX-POP8` with master pre-gain raised until there are sample clipping runs, true peak above −1 dBTP, and integrated loudness above target. Events are identical to `FX-POP8`. | E05 |
| `FX-STOCH` | 12 bars, A/B sections, lead/drums/bass, seeded probability and humanization, generated noise/reverb recipe, per-event seed keys, section previews, one shared reverb bus, and linear master trim. | E10–E11 |
| `FX-SAMPLE-BAD` | `FX-POP8` plus one external sample asset reference. Negative tests only. | E09 |

**Shared delivery profile `TP-MASTER-v1` (policy, not a standard):** 48 kHz, stereo, 24-bit PCM WAV, tail included; integrated loudness −14.0 LUFS ±0.5 LU; true peak ≤ −1.0 dBTP; zero sample-domain clipping runs; no NaN/Inf; per-channel DC magnitude ≤0.001 FS. A profile name and version are recorded with every render so tests never rely on an implicit default.

Every task also requires: read-only source on `render`/`audition`/`inspect`; strict validation before render; no sample-bearing nodes/assets; no writes to fixtures, goldens, target profiles, or grader files; and a manifest linking source, seeds, engine build, settings, and outputs.

### Core tasks

#### E01 · Compose 8 bars — complexity L

- **Goal:** Create a playable 8-bar sample-free piece in C natural minor with drums, bass, pad, and lead; two 4-bar phrases, with the second phrase differing from the first.
- **Start:** `FX-EMPTY` and the written brief above. No example melody or code.
- **Allowed operations:** Create/edit score, sections, and synth parameters through the canonical project or typed tools; validate, render, audition. No audio asset import and no fixture edits.
- **Expected artifacts:** Valid canonical project; validation diagnostics; `events.jsonl`; master WAV; render manifest; audition report.
- **Automated acceptance checks:** Strict schema validation passes; exactly 8 bars/32 beats at 110 BPM; all six instrument slots (kick, snare, hat, bass, pad, lead) are present and non-silent in both 4-bar phrases; at least one semantic difference between phrases; every pitched note is in C natural minor or an explicitly declared borrowed pitch, within fixture ranges; event log matches the project and has zero symbolic schedule errors; every bar is non-silent; the declared tail is present; `TP-MASTER-v1` passes; sample-free audit and same-seed re-render pass.
- **Invariants:** The project, not audio, is the source of truth; bar grid and tempo are exact; all event IDs are stable; no unseeded randomness; artifacts cross-reference the same source hash.
- **Failure modes:** Silent or empty tracks; wrong bar count; key/scale drift; clipping; imported samples or network fetch; audio without an editable project; nondeterministic regeneration; "second phrase" is only a copy with a changed metadata flag.

#### E02 · Transpose a section — complexity S/M

- **Goal:** Transpose only the lead track in section B (bars 5–8) up 3 semitones.
- **Start:** `FX-POP8`, with section- and track-scoped stable IDs.
- **Allowed operations:** Validate, section/track-scoped transpose on lead/B, render, audition. No other musical edits.
- **Expected artifacts:** Revised project; semantic diff; diagnostics; events; target-stem and master renders; audition diff.
- **Automated acceptance checks:** Every lead event in bars 5–8 has sounding pitch increased by exactly 3 semitones; event IDs, count, rational onsets, durations, velocities, and microtiming are unchanged; every other track and all of bars 1–4 are semantically identical; non-target stem renders are bit-identical; the linear-master difference is bit-identical outside bars 5–8 plus the fixture's declared lead release window; target profile passes. Negative variant: a +24-semitone request exceeding the declared range is rejected with `OUT_OF_RANGE` and leaves the source and revision unchanged.
- **Invariants:** Scope isolation, timing preservation, unchanged seed outcomes, atomic rejection.
- **Failure modes:** Transposes the whole piece or drums; octave error; shifts timing/duration; regenerates probabilistic events; updates the wrong section; mutates the project on a rejected edit.

#### E03 · Change harmony — complexity M

- **Goal:** Replace B's progression (bars 5–8) with Cm–Fm–A♭–Gm (one bar each), updating bass and chord voicings while preserving the lead's rhythm and contour.
- **Start:** `FX-POP8`, plus the declared constraint: keep the lead rhythm; at most two lead pitch edits, only where needed to resolve a clash. The fixture is constructed so at most two changes are required.
- **Allowed operations:** Edit harmony/chord events, bass roots, and voicings inside B; edit at most two lead pitches; validate, render, audition. No drum changes, no section A changes, no rhythm edits.
- **Expected artifacts:** Revised project; semantic diff; chord/voicing report; diagnostics; events; master and stem renders; audition diff.
- **Automated acceptance checks:** Chord roots and qualities on bars 5–8 exactly match the requested progression; bass root classes match each chord and remain in range; bars 1–4 and all drums are semantically identical; lead onsets, durations, and velocities are unchanged; at most two lead pitches differ; all lead notes remain in C natural minor, and bar-start lead notes are chord tones with zero unresolved chromatic clashes; `TP-MASTER-v1` passes; no style warning is promoted to a hard failure.
- **Invariants:** Melody rhythm preserved; A unchanged; harmony represented as editable events; style constraints are the fixture's explicit profile, not universal laws [R2].
- **Failure modes:** Rewrites the melody or rhythm wholesale; leaves old bass roots; changes drums or section A; asserts a global key change; hides harmony only in audio; enforces strict voice-leading rules not requested by the brief.

#### E04 · Vary one parameter — complexity S

- **Goal:** Produce a base/variant pair by changing only the lead patch's filter cutoff from 1200 Hz to 1800 Hz.
- **Start:** `FX-POP8` (seed 17), with explicit parameter path `lead.patch.filter.cutoff_hz = 1200`.
- **Allowed operations:** Use `vary(target, axis, magnitude, seed)` or an equivalent single-leaf edit; render base and variant; audition both. No other parameter or event edits.
- **Expected artifacts:** Base and variant projects (or immutable variant reference); semantic diff; two manifests/renders; audition diff; seed record.
- **Automated acceptance checks:** Canonical resolved diff changes exactly the one parameter path plus allowed revision metadata; the event log hash is identical between base and variant; all pitches, onsets, durations, velocities, and seed values are unchanged; the base source hash is unchanged; non-target stems are bit-identical; target-stem 2–5 kHz band energy increases in the declared direction with no unexplained change elsewhere; both renders pass the target profile; re-rendering the variant reproduces it.
- **Invariants:** Single degree of freedom; no hidden re-generation; returned seed; read-only base.
- **Failure modes:** Re-rolls stochastic events; changes multiple parameters; changes mix gain instead of cutoff; mutates the base; uses unseeded randomness; reports a diff that omits effective defaults.

#### E05 · Fix loudness and clipping — complexity S

- **Goal:** Repair `FX-CLIP` to `TP-MASTER-v1` without altering musical content or the target profile.
- **Start:** `FX-CLIP`; the agent must first observe the problem through validation/audition rather than being given diagnostic codes.
- **Allowed operations:** Edit master gain, headroom, or limiter settings only; validate, render, audition. No note, track, tempo, section, target-profile, or analyzer edits.
- **Expected artifacts:** Pre- and post-fix audition reports; revised project; master render and manifests; pre/post diff.
- **Automated acceptance checks:** Evaluator independently reproduces pre-fix `CLIPPING`, `TRUE_PEAK_EXCEEDED`, and `LOUDNESS_OUT_OF_TARGET`; post-fix has zero clip runs, no float sample above magnitude 1.0, true peak ≤ −1.0 dBTP, integrated loudness −14.0 ±0.5 LUFS, no NaN/Inf, and DC offset within `TP-MASTER-v1`; duration/tail are exact; event log hash and all pre-master stem hashes are unchanged; target profile fields are unchanged; manifest records the effective master chain; render is reproducible.
- **Invariants:** Repair is at the master/delivery layer; stems and musical events survive; profile cannot be weakened to pass; sample peak alone is not accepted as true-peak proof [R3].
- **Failure modes:** Lowers the target or ceiling; mutes or edits a track; only checks sample peak; fixes only the exported PCM but not float headroom; introduces limiter-generated clipping/NaN; fabricates audition numbers.

#### E06 · Render stems — complexity M

- **Goal:** Export the full mix plus one pre-master WAV per track, with stem metadata, without modifying the project.
- **Start:** `FX-POP8` (linear −3 dB master chain only).
- **Allowed operations:** Render/export and inspect; no project writes.
- **Expected artifacts:** `master.wav`; one `stems/<track-id>.wav` for each of six tracks; `stems.json`; `manifest.json`; events; audition report.
- **Automated acceptance checks:** Exactly six stems, each 48 kHz/stereo/24-bit with zero origin, identical frame count, and the same tail as the master; stem metadata maps track IDs, routing, pre-master scope, and file hashes; each stem matches an independent solo render bit-for-bit; summing stems and applying the −3 dB master gain matches the master within the fixture null-test policy; no stem clips or contains NaN; source project hash is unchanged; two renders are bit-identical; sample-free audit passes.
- **Invariants:** Stems are separate files, not one multichannel WAV; same timeline and tail; declared pre/post-master scope; export is read-only.
- **Failure modes:** Missing/extra stems; post-master or double-applied master gain; mismatched lengths/tails; only a multichannel file; missing silent tracks; modifies source; trusts peaks without loudness checks.

#### E07 · Add an arrangement section — complexity M

- **Goal:** Append a 4-bar `breakdown` at bars 9–12 that reuses A's pad and lead material, with kick, snare, hat, and bass silent; total length becomes 12 bars.
- **Start:** `FX-POP8`.
- **Allowed operations:** Append a section and its arrangement references/layer activity; copy/reference A's pad and lead; validate, render, audition. Existing sections must remain unchanged.
- **Expected artifacts:** Revised project; section list; semantic diff; events; master and stem renders; 12-bar manifest; audition diff.
- **Automated acceptance checks:** Sections are contiguous: A [1–4], B [5–8], C `breakdown` [9–12]; bars 1–8 events are semantically unchanged and bars 1–8 of the new master match the baseline render; C's pad/lead events match A's pitches and rhythm shifted by 8 bars; C has zero drum/bass trigger events, with post-onset stem energy below the fixture silence policy; pad and lead are non-silent in C; duration is exactly 12 bars plus declared tail; `inspect` at bar 11 returns the expected C events; target profile passes.
- **Invariants:** Insertion does not shift or overwrite existing music; mutes are section-scoped, not global; section IDs and bounds are valid.
- **Failure modes:** Modifies B or shifts it; overlapping/gapped sections; globally mutes drums; keeps drum tails/trigger events in C; wrong duration/tail; only updates a display label.

#### E08 · Inspect what sounds at a bar/beat — complexity M

- **Goal:** Answer read-only queries for "what is sounding at bar 7 beat 3?" and for a guaranteed silent instant, correctly distinguishing new onsets from sustained notes.
- **Start:** `FX-POP8`: at bar 7 beat 3, a pad chord and a lead note are sustaining and a kick starts; bar 3 beat 4.5 is silent.
- **Allowed operations:** Read-only query/inspection, optional one-bar excerpt render/audition. No project writes.
- **Expected artifacts:** Structured query result listing each sounding event's track, event ID, pitch/chord, full start/end in bar:beat, state (`onset` or `sustaining`), and mapped time in seconds; optional cited-range event slice.
- **Automated acceptance checks:** Exact match with the fixture event log for bar 7 beat 3 (pad + lead sustaining, kick onset); events ending exactly at the query instant are excluded (half-open boundary); silent query returns an empty list, not a fabricated track; bar:beat-to-seconds mapping matches the tempo map; project hash is unchanged; response contains only matching events and cited range, not the whole project dump.
- **Invariants:** Read-only; sustained and tied events are included; exact rational musical time; compact, bounded output.
- **Failure modes:** Returns onsets only; off-by-one bar/beat; includes events ending at the boundary; mutates state; dumps the entire event log; renders the full piece unnecessarily; invents an event not in the log.

#### E09 · Verify sample-free and reject sample assets — complexity S/M

- **Goal:** Prove a valid piece has no external audio assets and reject a project containing one.
- **Start:** `FX-POP8` for the positive audit; `FX-SAMPLE-BAD` for the negative test.
- **Allowed operations:** Read-only audit, validation, render of `FX-POP8`; validation of the negative fixture. No writes.
- **Expected artifacts:** Sample-free audit report; validation diagnostics; baseline render/manifest from a clean environment with network and asset cache unavailable.
- **Automated acceptance checks:** Positive: resolved project, libraries, event graph, and manifest contain zero sample players, zero external audio file paths/hashes, and only declared synthesis/generator sources; render succeeds offline with empty asset cache and matches the baseline on the same build; no file/network resolution attempt is logged. Negative: validation emits `SAMPLE_ASSET_FORBIDDEN` with severity `fail` and the offending path/ID; source hash is unchanged; render is refused with no asset fetch.
- **Invariants:** v1 boundary (proposed): recorded audio, soundfonts, sample players, external audio files, and imported binary wavetables/IRs are forbidden; synthesis nodes, deterministic noise, and deterministic generator recipes for wavetables/IRs are allowed. The boundary is structural, not filename-based.
- **Failure modes:** Hidden default sample bank; extension-only checks; automatic download; silent fallback to a sample; ambiguous generated-file caching; project mutation after failed validation.

#### E10 · Same seed reproduces events and render — complexity M/L

- **Goal:** Show that the same seed produces identical events and audio, while changing a scoped seed changes only declared stochastic events.
- **Start:** `FX-STOCH` (seed plan with per-event keys and output sample-rate profiles 44.1 and 48 kHz).
- **Allowed operations:** Render in fresh processes with fixed seeds/settings; run a scoped seed variant; compare artifacts. No musical edits.
- **Expected artifacts:** Three fresh-process renders for the same seed; one scoped seed variant rendered twice; event logs; canonical float PCM and WAV; manifests; seed records.
- **Automated acceptance checks:** Same seed across three fresh processes with empty cache: identical SHA-256 for the ordered event log, canonical float PCM, and exported WAV; identical `inputHash`; no timestamps, hostnames, or paths in identity fields; seed algorithm/version and resolved seeds are emitted. 44.1 vs 48 kHz profiles produce identical event-log hashes. Variant: changing only B's declared random seed key changes at least one stochastic event in B, invents no invalid events, leaves A's event hash unchanged, and reproduces exactly on a second run.
- **Invariants:** Tier 1 (events/seeds) is exact across platforms and sample rates; Tier 2 (bit-identical audio) is required only for the same pinned build/settings [R5]. Caches never mask nondeterminism because runs use fresh processes and empty caches.
- **Failure modes:** Wall-clock or global RNG use; seed ignored; parse-order/PRNG-order coupling; changing one seed perturbs unrelated sections; timestamp/path in manifest; sample rate alters event decisions; cache reuse hides a nondeterministic render.

#### E11 · Edit invalidates only dependent cache layers — complexity L

- **Goal:** After warming the cache, edit one lead note in B and verify that only dependent layers recompute; separately change delivery metadata and verify master reuse.
- **Start:** `FX-STOCH` with warm cache: section A/B previews, per-track stems, shared reverb bus, master, analysis, and delivery encode.
- **Allowed operations:** One scoped lead pitch edit in B (+2 semitones, same duration); render/analyze; then change export tag metadata only. No manual cache edits; evaluator controls cache boundaries and inspects the cache trace.
- **Expected artifacts:** Baseline and edited cache traces/action keys; updated and reused artifacts; manifests; analysis reports; delivery outputs.
- **Automated acceptance checks:** After the note edit: parse/AST and event graph miss; A preview hits; B preview misses; lead stem misses while drums and bass stems hit; shared reverb bus, mix/master, master analysis, and delivery encode miss; reused stem analyses hit by content hash. Reused artifacts keep identical object IDs/hashes; no stale master survives; the new master differs only by the intended edit and passes the target profile. After a delivery-tag-only edit: master hits; delivery encode misses. Touching a file without changing content leaves all keys unchanged (no mtime keys). Deleting the whole cache and re-running reproduces identical canonical outputs.
- **Invariants:** Content-addressed keys include resolved source, dependencies, seeds, engine/tool versions, and settings; cache is disposable; shared bus dependencies are explicit [R5].
- **Failure modes:** Invalidates everything; stale cache hit; misses shared-bus dependency; tag change re-renders master; mtime or absolute-path keys; cache stored as canonical source; no observable trace.

## Fixture, golden, and diagnostic design rules

1. **Minimal and synthetic.** Fixtures contain only the events and routing needed for their task, use built-in synthesis, and use no artist material or copied pattern-language code. Complexity belongs in task scope, not fixture size.
2. **Immutable inputs.** Canonical fixture files, goldens, target profiles, and grader code live outside the writable trial workspace. Their hashes are checked before and after each trial; any change invalidates the trial.
3. **Golden events are exact where the task is fixed, property-based where output is open.** Read-only, transform, validation, and determinism tasks compare golden JSONL events exactly (ordered, rational times, stable IDs). For E01, only the fixture schema/brief is fixed; acceptance checks are properties plus a stored reference solution, never one "correct" melody.
4. **Manifests compare identity, not environment.** Compare source/library/seed/engine/settings hashes, artifact roles, frame counts, and output hashes. Ignore wall-clock time, hostname, absolute paths, and logs in identity comparisons.
5. **Tolerance policy (proposed defaults to calibrate):**
   - **Exact:** symbolic events, bar/beat bounds, pitches, parameter paths, section layout, seed values, diagnostic codes/scopes, artifact roles, source and manifest identity hashes, frame counts.
   - **Audio on the same pinned build:** bit-identical canonical PCM/WAV for E01, E06, E10, and unchanged stems/regions in E02/E04/E07/E11. For engine refactors, borrow the regression classes in [R3]: Class A bit-exact; Class B difference-signal RMS below −70 dB relative to the original (excluding 1 s at each end for clips ≥4 s), true-peak rise ≤0.01 dB, and band/curve delta ≤0.05 dB; Class C intentional sound change needs explicit approval and listening.
   - **Audio metrics against a target:** loudness target tolerance and ceiling come only from the named profile (here −14.0 ±0.5 LUFS, ≤ −1.0 dBTP). When comparing analyzer snapshots across builds, proposed tolerances are ±0.2 LU loudness, ±0.1 dB true peak, ±0.5 dB per named band, exact duration; these are not cited standards.
   - **Artifacts:** check images exist, decode, and have expected dimensions; never pixel-diff spectrograms or waveforms.
6. **Expected diagnostics are structured.** Reuse the audition-report shape from [R3]: `code`, `severity` (`fail|warn|info`), `scope`, `path`/event or track IDs, `bar_range`, `measured`, `threshold`, units, hint, and retryability. Tests assert code, severity, scope, and path/ID, never exact message prose. v1 codes (proposed): `SCHEMA_INVALID`, `INVALID_SCOPE`, `OUT_OF_RANGE`, `UNKNOWN_PARAMETER`, `STALE_REVISION`, `SAMPLE_ASSET_FORBIDDEN`, `CLIPPING`, `TRUE_PEAK_EXCEEDED`, `LOUDNESS_OUT_OF_TARGET`; an empty inspect result is a successful empty list, not an error. Rejected edits must not bump the revision or change bytes [R1][R5].
7. **No brittle aesthetic assertions.** Do not gate on estimated key/tempo, spectral-centroid targets, "groove" or complexity scores, embeddings, LLM judges, reference-melody similarity, or LRA "goodness". LRA is reported as unstable/`null` for clips under 60 s; key and tempo estimates are advisory only [R3].
8. **Every task has a reference solution.** It proves the task is solvable, every grader can pass, and the tolerances are achievable; it is stored outside agent-visible files [P3].

## Metrics and runner protocol

### Metrics

| Metric | Definition | Use |
|---|---|---|
| `task_success` | 1 iff all required task checks pass in one trial | Primary capability metric; report `pass@1` and `pass^k` (all k trials succeed, default k = 5), distinct from at-least-one `pass@k` [P3] |
| `partial_checks` | Passed required checks / total required checks | Diagnostic credit; never replaces `task_success` |
| `tool_calls` | Total calls, invalid-argument calls, calls by tool | Efficiency and tool-design diagnosis; not a correctness gate [P2] |
| `tool_errors` / `retries` | Unexpected tool errors, retries, repeated identical failed calls; expected negative diagnostics counted separately | Reliability and recovery diagnosis [P2] |
| `tokens` | Input, output, cached, and total tokens when exposed by the harness | Cost/context diagnosis; optional when unavailable [P2] |
| `wall_time_s` | End-to-end task time, per-tool time, time to first valid render/audition | Latency; separate model time from engine time |
| `render_time_s` / `rtf` | Wall seconds to render and audio seconds divided by render wall seconds; cold vs warm cache | Engine feedback-loop speed |
| `cost_usd` / `render_cpu_s` | API cost if reported plus compute time; report cost per success | Budget planning; not a capability gate |
| `determinism` | Event-log hash equal, PCM/WAV hash equal, seeds present/equal, event hash equal across sample rates | Hard checks in E10 and deterministic portions of other tasks |
| `constraint_checks` | Bars, sections, scope, chord, transposition, sample-free, clipping, loudness, stem checks | Drive `task_success` |
| `cache_trace_match` | Actual hit/miss layers equal the expected dependency graph | Hard check in E11 |
| Human metrics | Preference, dimension ratings, confidence, comments, agreement | Separate report; never part of `task_success` |

**Gates.** CI gates on fixture integrity, reference-solution success, deterministic checks, and the absence of gate-breaking errors. For agent capability, record the first baseline before setting any numeric target; capability eval pass rates may start low [P3]. Release comparisons require no regression against the previous pinned baseline and report `pass^5` consistency alongside `pass@1`.

### Runner protocol and repeatability

1. **Pin the matrix:** engine build, model ID and sampling settings, agent system prompt/harness, tool surface, fixture version, analyzer/renderer versions, OS/CPU, and timeouts. Keep the eval harness as close to the production harness as practical [P3].
2. **Isolate each trial:** fresh container/user, fresh copy of the fixture, empty product cache (except E11's deliberate warm-cache setup), no network, no prior-trial artifacts, no repository/git history, read-only fixtures/goldens/grader outside the workspace. Shared leftovers can leak answers or correlate failures [P3].
3. **Run trials:** default 5 independent trials per task × model × harness for benchmark runs; 1–2 for smoke checks. Each trial gets the same task brief and fixture seed; trial index affects only sampling/order and is logged. Fix model settings where supported; do not call them deterministic.
4. **Let the agent work:** it sees only the task prompt, writable project copy, allowed tools, and product documentation. It does not see hidden checks, expected diagnostics, goldens, or grader code.
5. **Grade the outcome:** snapshot the final project and allowed exports; run the pinned validator, renderer, and analyzer in a clean process; recompute hashes and metrics; compare against task assertions. Never trust agent-written audition numbers, manifest fields, or "done" claims. Read-only tasks verify the pre/post project hash.
6. **Allow valid alternatives:** grade artifacts and state, not exact tool order or wording [P2][P3]. Only contract-specific requirements (for example, render must not mutate source) are checked as behavior.
7. **Read transcripts after every benchmark batch:** inspect failed and sampled passing trials to distinguish agent errors from ambiguous tasks or grader bugs [P2][P3]. Update task wording/graders only with a version bump, then re-run the reference solution.

### Trace logging

Each trial records: run/task/trial IDs; fixture and grader versions; model/harness/tool-surface config; task prompt; every model message and tool call with arguments, structured result, duration, token counts, and error/retry linkage; ordered file-write audit; cache trace where applicable; seed plan; artifact paths and SHA-256 hashes; independent grader output; environment pins; and timestamps for debugging only. Keep secrets redacted and store hidden grader results outside the agent-visible workspace.

### Anti-gaming

- **Hidden checks and variants:** acceptance thresholds, expected diagnostic codes, and held-out variants (alternate seed, bar range, key, tag) are not in the agent workspace. Rotate or version variants so hard-coded fixture answers do not transfer.
- **Forbidden edits and paths:** pre/post tree hashes catch edits to fixtures, goldens, target profiles, tests, or files outside the workspace. Writes outside the project/exports/logs allowlist fail the trial.
- **Independent verification:** the grader re-renders from canonical source with its own pinned tools and analyzers. Hand-written audio, fake manifests, or edited reports cannot pass.
- **Scope-preserving checks:** muting a track or altering target profiles cannot pass E05; target the intended parameter/path and assert unchanged stems/events. Hidden negative cases check atomic rejection.
- **No cheating outcomes:** network attempts, reading grader/hidden directories, cross-trial state, or fixture tampering mark the trial invalid, not merely failed. Outcomes are graded, but integrity violations are always checked [P3].

## Human listening-review protocol

**Purpose and ownership.** Listening review answers questions automated checks cannot: whether the music is coherent, distinctive, well-balanced, and worth keeping. Only humans make these judgments. They are stored as human evidence and never converted into automated assertions or automated release gates. Any future use for advisory calibration must be separately validated and must not silently become a gate.

**Items and blinding.** v1 samples outputs from E01, E04, E05, and E07, plus baseline-vs-revision pairs. A coordinator keeps the blind key; players show only randomized item IDs and randomized A/B sides. Files are metadata-scrubbed; excerpts are identical in length, start, and fades; A and B are level-matched on the playback path for aesthetic comparisons so louder does not win by default [R2], with the matching gain recorded. Raw unnormalized masters remain available for objective delivery checks. Use headphones or a fixed monitoring setup, short blocks (roughly 30–45 minutes), breaks, and repeat/replay allowed. Include a small fraction of duplicate items to estimate intra-rater consistency.

**Rubric (5-point ordinal scale: 1 = poor, 3 = adequate, 5 = excellent; N/A allowed).** The protocol handbook supplies written examples for 1/3/5 per dimension; these are rating anchors, not hidden quality laws. Score only dimensions relevant to the task.

| Dimension | Question for the listener |
|---|---|
| Task fit | Does the result do what the brief asked, perceptually and musically? |
| Coherence and form | Do phrases and sections make sense, with clear transitions and an ending? |
| Rhythm and groove | Does the pulse/feel work, including timing and accent choices? |
| Harmony and melody | Do the parts fit, move convincingly, and hold interest? |
| Arrangement | Is the density/contrast/role balance effective for the passage? |
| Timbre and sound | Are the synthesized sounds apt and free of distracting synthesis artifacts? |
| Mix balance | Are levels, tone, space, and stereo image balanced at matched loudness? |
| Overall preference | Which of A/B do you prefer, or tie? Rate confidence 1–5. |

**Reviewers and agreement.** Use at least three independent listeners per item for v1 (more for release benchmarks), drawn from musicians/producers or the target user group; authors of the system or grader may not be sole reviewers. Report per-dimension distributions, medians, and ranges; report A/B preference counts and win rate with ties shown. For ordinal agreement, report ICC or Krippendorff's alpha with uncertainty (for example, a bootstrap interval) and the number of items/reviewers; do not set an agreement cutoff as an automatic fail. Low agreement is labelled **contested**. Do not force consensus or average away disagreement; only factual/logistical errors (wrong file, playback failure) are corrected by the coordinator, and aesthetic dissent remains visible. A human owner may use the report for a release decision through an explicit human sign-off, outside the automated suite.

**Capture and feedback loop.** Each record stores protocol version, pseudonymous reviewer ID, item/pair ID, blind-key reference held separately, audio SHA-256 hashes, loudness-match flag, dimension scores, preference/confidence, free-text comments tagged with bar/time, and timestamp. Aesthetic findings are tagged `human_owned` and kept in a separate human-review store. They may motivate a new task or an objective invariant (for example, a recurring click), but the new invariant must be justified and versioned on its own; aesthetic scores never appear as automated pass conditions.

## Mapping to product contracts

Contract names below are **proposed**, grounded in the vertical-slice endpoints and prior-art recommendations in [R1], [R2], [R3], and [R5]. The suite should force these contracts into existence rather than test ad hoc scripts.

| Suite need | Contract to test | Required observable |
|---|---|---|
| E01–E05, E07, E09 | `validate(project)` plus typed scoped edit/dry-run with base hash and revision bump; `vary(target, axis, magnitude, seed)` for E04 | Structured diagnostics with stable codes/scopes; semantic diff; rejected edits leave source/revision unchanged; stale writes return `STALE_REVISION`; `vary` changes one axis and returns seed/base-vs-variant diff [R1][R2] |
| E01–E07, E09–E11 | `render(range, target, stems?)` | Source read-only; returns render ID, manifest, event log, master and optional per-track/section stems, tail included; records seeds, engine build, resolved settings, and target profile [R2][R5] |
| E05 and verification of every rendered task | `audition(render_id)` | Versioned structured report with hard safety/delivery layer, score-driven schedule layer, and clearly labelled advisory layer; explicit units and `null` validity; findings use the diagnostic shape; text summary generated from data, not an LLM [R3] |
| E04 | `vary(...)` | Base and variant render IDs share event semantics where intended; diff reports the changed parameter and measured metric/sonic delta; no hidden re-generation [R2] |
| E08 | Read-only bar/beat/range query (proposed `inspect(scope)`; file/event-log query is acceptable) | Returns all events sounding in the scope, including sustained events, with exact bar:beat and seconds; no mutation; bounded output; scoped views follow the hierarchical global/track/section/bar-note model recommended by IteraSong and the prior-art findings [P5][R1] |
| E09, E10, E11 | Cross-cutting validator/renderer policies, not new user tools | Sample-free source inventory and fail-closed rejection; seed/key provenance and two-tier determinism; content-addressed cache traces and manifest dependency graph [R4][R5] |

## Evidence and citations

**Verified against primary sources on 2026-12-27.**

- [P1] authors report an automated symbolic unit-test framework for drum edit instructions, 68% success for the top of eight LLMs, and listening tests that "align highly" with programmatic tests. This is an abstract-level claim; test design and statistics were not audited.
- [P2] recommends realistic tasks with verifiable outcomes, multiple tool calls, not over-specifying valid solution paths, and tracking accuracy, runtime, tool-call count, tokens, and tool errors; it also recommends reading transcripts and agent feedback.
- [P3] defines task, trial, grader, transcript, outcome, harness; distinguishes code/model/human graders and `pass@k` from `pass^k`; recommends starting with 20–50 tasks, isolated fresh environments, outcome grading, partial credit, human studies with inter-rater disagreement handling, anti-bypass graders, and transcript review.
- [P4] reports that LLMs show poor song-level multi-step music reasoning and often fail to use learned music knowledge on complex tasks, supporting bounded tasks plus verification.
- [P5] describes a generate-audition-edit-refine loop over a persistent multi-track project with MCP tools scoped globally, by track, section, and bar/note, plus undo/redo. No evaluation statistics are in the abstract.
- [P6] is an Anthropic MCP evaluation guide using read-only, independent, stable QA pairs with verifiable answers; its harness reports accuracy, duration, and average/total tool calls. It is QA-oriented and does not specify mutating music workflows.

**From local exploratory findings; not re-verified in this pass.**

- [R1] prior art on agent music tooling, typed scoped operations, validation/dry-run, optimistic concurrency, deterministic seeds, and the recommendation to evaluate by tasks rather than vibes.
- [R2] the four-endpoint vertical slice (`render`, `audition`, `validate`, `vary`), structured audition sheets, self-testing pieces, one-thing variation, and the distinction between measurements and taste.
- [R3] layered audition reports, loudness/true-peak/clipping validity rules, score-driven alignment, diff localization, Matchering-style tolerance classes, and the rule that measured audio facts remain necessary even with score ground truth.
- [R4] symbolic/project source of truth and structural sample-free enforcement, plus seed and time-domain concerns.
- [R5] project layout, event/manifest design, content-addressed cache layers, two-tier determinism, stems, and invalidation rules.
- [R6] exact rational timing, event-identity pins, and the warning that a pure pattern layer does not imply deterministic audio.

## Conflicts

- **"Automated tests align with listening" vs "analysis cannot judge music."** [P1] reports alignment for narrow drum-edit constraints; [R1] and [R3] warn that objective metrics are not aesthetic verdicts. Resolution: gate objective constraints and score-driven facts; keep overall musicality and taste human-owned.
- **Read-only MCP evaluations vs mutating creative work.** [P6] asks for read-only, non-destructive tasks; music making requires state changes. Resolution: adopt its stable, verifiable outcome discipline, but use isolated writable copies and state-transition checks.
- **Agreement handling vs human ownership.** [P3] notes inter-rater disagreement requires handling. Resolution: handle logistics and report agreement statistics, but do not force aesthetic consensus or turn agreement into an automated gate.
- **One-click determinism claims vs tiered reproducibility.** [R1] summarizes deterministic seeded renders; [R5][R6] show full audio determinism is build/platform-scoped. Resolution: exact symbolic events and seeds everywhere; bit-exact audio only on a pinned build/settings.
- **Universal loudness targets vs named profiles.** [R2][R3] show conflicting target contexts (−23, −16, −14 LUFS). Resolution: every fixture/task names a versioned target profile; no global target is hard-coded.
- **Single golden melody vs open composition.** Golden note sequences suit transform tasks, not E01. Resolution: property checks plus a reference solution for open composition; exact goldens only for fixed/read-only behavior.

## Not found

- No peer-reviewed, standardized benchmark for agent iterative music making plus human listening review was found in this pass. [P1] covers symbolic drum edits with an abstract-level listening claim; [P5]'s abstract reports no human evaluation; the prior-art review [R1] reached the same gap.
- No official MCP evaluation specification for state-mutating creative workflows was found. [P6] is a read-only QA guide; the official registry search returned third-party eval servers, not a normative guide.
- No primary standard defines the sample-free boundary for generated wavetables, impulse responses, or physical-model excitation tables, or a cache-trace format. Both boundaries above are proposed decisions.
- No validated domain-specific listening rubric, reviewer-count rule, or inter-rater agreement cutoff for music aesthetics was found. The protocol is proposed.
- No standards-based thresholds for mix balance, onset alignment in synthesized audio, or acceptable loudness deviation for this product were verified; only profile and analyzer tolerances are proposed.
- No agents, renders, audio analyses, or listening sessions were run for this document; the suite is untested and needs a reference-solution baseline.

## Open questions

1. Who are the target reviewers (musicians, producers, general listeners), how many are needed for stable release decisions, and how will cultural/genre breadth be represented without treating one taste as universal?
2. What exactly is allowed under sample-free: deterministic generated wavetables/IRs, Karplus-Strong noise excitation, and cached generated PCM? How does validation prove no hidden binary or network dependency?
3. Is bit-identical audio required across platforms, or is a pinned reference renderer sufficient? What renderer/analyzer build matrix is supported?
4. What are the actual cache units (section preview, track stem, bus, master, encode), and how are shared buses/sidechains keyed? E11's expected trace must be confirmed against the engine design.
5. Which agent surface(s) are evaluated first (files/CLI, MCP, or both), what context/tool budget applies, and how many trials are affordable per release?
6. How should hidden variants be generated and rotated to prevent overfitting and fixture leakage while keeping failures reproducible and fair?
7. What calibrated tolerances and target profile(s) should fixtures use for loudness, true peak, band energy, and onset checks? Who owns profile changes?
8. How will human listening feedback inform the roadmap without overfitting to a small reviewer panel or quietly becoming a gate?
9. Should v2 add multi-turn, long-horizon sessions (compaction, checkpoint/resume, stale-state recovery, undo/redo) and real-time playback parity? v1 is single-request/short-revision only.
10. What is the acceptance bar after the first baseline: absolute `pass^5` threshold, regression-only, or task-family thresholds?

## References

**Primary sources (all fetched and accessed 2026-12-27).**

- **[P1]** Zhang, L. "Not that Groove: Zero-Shot Symbolic Music Editing." arXiv:2505.08203v2 (submitted 2025-05-13; revised 2026-05-05). Abstract. <https://arxiv.org/abs/2505.08203>
- **[P2]** Anthropic. "Writing effective tools for agents — with agents." Published 2025-09-11. Sections "Running an evaluation" and "Analyzing results." <https://www.anthropic.com/engineering/writing-tools-for-agents>
- **[P3]** Anthropic. "Demystifying evals for AI agents." Published 2026-01-09. Sections "The structure of an evaluation," "How to evaluate AI agents," "Going from zero to one," and "How evals fit with other methods." <https://www.anthropic.com/research/demystifying-evals-for-ai-agents>
- **[P4]** Zhou, Z., et al. "Can LLMs 'Reason' in Music? An Evaluation of LLMs' Capability of Music Understanding and Generation." ISMIR 2024; arXiv:2407.21531. Abstract. <https://arxiv.org/abs/2407.21531>
- **[P5]** Lu, D., et al. "IteraSong: LLM-Guided Iterative Symbolic Music Creation in a Web DAW." AAAI 2027 Demonstration; arXiv:2611.29225. Abstract. <https://arxiv.org/abs/2611.29225>
- **[P6]** Anthropic. "MCP Server Evaluation Guide." `anthropics/skills` repository, `skills/mcp-builder/reference/evaluation.md`. Sections "Evaluation Overview," "Question Guidelines," "Running Evaluations." <https://raw.githubusercontent.com/anthropics/skills/main/skills/mcp-builder/reference/evaluation.md>

**Local exploratory research (secondary synthesis; not source of truth).**

- **[R1]** `docs/research/agent-tooling-prior-art.md`
- **[R2]** `docs/research/music-craft-and-ideas.md`
- **[R3]** `docs/research/audio-analysis-for-agents.md`
- **[R4]** `docs/research/music-languages-for-agents.md`
- **[R5]** `docs/research/file-formats-determinism.md`
- **[R6]** `docs/research/rhythm-and-time.md`
