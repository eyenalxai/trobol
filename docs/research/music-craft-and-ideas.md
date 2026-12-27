# Music Craft, Sound Design Recipes, and Creative / Agent-Native Feature Ideas

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27  
**Track:** Music craft, sample-free sound design, mixing/mastering basics, generative composition, and agent-native feature ideas.  
**Scope:** A native, agent-first, sample-free music application with rhythm controls, stackable filters/effects, and files as the working surface. Research only; no implementation.  
**Citation convention:** `[P#]` = primary, standards-body, peer-reviewed, or official vendor/project documentation. `[S#]` = secondary, practitioner, magazine, or independent analysis. Claims marked **[design inference]** are this report's synthesis or proposal, not research findings. All web sources accessed 2026-12-27. Companion research files in this directory cover agent tooling, Strudel patterns, Strudel audio, and Strudel docs; this file does not duplicate them.

---

## Answer

1. **Treat music as a small set of composable, serializable operations over an explicit symbolic score.** Motifs, rhythms, chord schemas, sections, patches, FX chains, and automation should each be addressable data with stable IDs. Operations such as transpose, invert, retrograde, augment/diminish, fragment, sequence, displace, reharmonize, vary-one-parameter, and render should be pure or explicitly seeded, diffable, and testable. This is the common thread in music theory's motivic operations, pattern languages, and reproducible computational workflows. [P1][P6][P47][P54]

2. **Make rhythm a first-class programmable surface, not a fixed 16-step grid.** Support tick/beat/bar time, tempo maps, swing/microtiming, velocity, probability, flams/ratchets, choke groups, polymeter, and Euclidean/rotation operations. Four-on-the-floor, trap half-time, drum-and-bass two-step, broken beat, tresillo/dembow, and "amen-style" breaks are useful editable templates and grammars—not genre laws. [P9][P11][S9][S11][S12][S14][S15]

3. **Sample-free percussion is very achievable, and the classics are simple synthesis circuits.** A convincing kit needs only oscillators, noise, envelopes, filters, saturation, and routers: pitch-swept sine + click for kicks; two pitched resonators + high-passed noise for snares; inharmonic square/square-FM clusters + high-pass for hats/cymbals; multi-burst filtered noise + tail for claps. Circuit-faithful models (e.g., TR-808 bridged-T resonators) are a richer but optional layer. Starting recipes are in §2. [P29][P30][P42][P43][P44]

4. **Synth and FX design should be a graph of explicit primitives with ordered, stackable chains.** Subtractive (oscillator → filter envelope → amp envelope), 2/3/4/6-operator FM/PM, Karplus-Strong, noise + modulation, algorithmic reverb, delay, chorus, saturation, and dynamics cover an enormous palette. Stacking must define series/parallel order, wet/dry, gain compensation, tail handling, and resource limits; different tools choose different semantics, so the app should make its semantics explicit. [P35][P37][P41][P47][P48][P49]

5. **Loudness is destination-dependent, not a single "-14 LUFS" rule.** ITU-R BS.1770 defines measurement; EBU R 128 targets −23 LUFS / −1 dBTP for broadcast; AES TD1008 recommends −16 LUFS for track-normalized music and −14 LUFS for album-loudest-track normalization, with −1 dBTP at codec input; Spotify normalizes playback to −14 LUFS and gives its own headroom guidance; Apple does not publish a numeric stereo LUFS target in the documents reviewed. Store a loudness target profile per render/export and report integrated LUFS, true peak, loudness range, short-term loudness, mono fold-down, and band balance. [P18][P19][P21][P22][P23][S16]

6. **Do not make generative algorithms the editor.** Markov models, constraint solvers, L-systems, cellular automata, evolutionary search, serial/sieve procedures, and neural models are strongest as bounded *generators* that write editable, seeded material into the symbolic score. Theory constraints solve harmonization puzzles but do not by themselves produce interesting music; rules are style-specific and should be linter profiles, not universal laws. [P7][P57][P58][P59][P60][P61][P62][P65]

7. **The biggest agent-native opportunities are around perception and verification, not just note entry.** Highest-leverage features: a deterministic project/IR with render manifests; fast offline render + live preview daemon; structured "audition sheets" (loudness, true peak, LRA, mono fold-down, band balance, onset-grid error, stem balance, warnings); "change one thing" seeded A/B variations; an arrangement planner with energy/tension arc; a motif library/development autopilot; a patch bank as files plus text-to-patch search; a style-aware music-theory linter; self-testing pieces; score-to-audio event tracing; stems/null tests; and MIDI/MusicXML/DAWproject/OSC interop. [P18][P19][P21][P25][P37][P47][P49][P50][P51][P53][P54][P55]

8. **Recommended first vertical slice [design inference]:** one project format + a deterministic offline renderer with manifest + a small sample-free kit (kick/snare/hat/clap + subtractive/FM patch primitives) + a rhythm/motif/harmony operation set + four core tools for agents (render, render-section/stems, structured audition, validate/lint) + a seeded "change one thing" operation. That proves the edit → render → inspect → revise loop before expanding into planners, generators, and collaboration.

---

## Evidence

### 1. Musical structure for generative and agent music

#### 1.1 Form, sections, and energy over time

- **Hierarchy of form.** Open Music Theory describes form as a hierarchy of nested groupings (movements → sections → themes → phrases → ideas → motives), while warning that levels sometimes collapse and are a guide rather than a strict definition. A *motive* is a short, regularly recurring unit; an *idea* is a short grouping that contains motivic material (often about two bars); a *phrase* is a relatively complete thought that moves toward closure, often marked by a cadence. [P1]
- **Pop sections.** In pop/rock, a section typically spans 8–24 bars and contains 2–4 phrases. Sections carry functions such as verse, chorus/strophe, bridge, prechorus, introduction, outro, or coda; "core" sections carry main content while "auxiliary" sections frame or relieve them. [P2]
- **Boundaries are multi-cue.** Section boundaries are commonly signalled by a clear rhythmic/harmonic/melodic arrival, a change in instrumentation or volume, or a return to previously heard material. The verse→chorus example in OMT lists a drum fill, quick dynamic increase, more active/doubled guitar, higher vocal register, and added backing vocals occurring together. [P2] **[design inference]** Encode section boundaries as *transition bundles* (drum fill + riser + filter open + register lift + layer add), not as a single marker.
- **Harmonic openness/closing and transitions.** OMT defines harmonically open vs closed sections and *turnaround* (a non-tonic, usually dominant chord at the end of a closed unit to lead into the next on-tonic unit), plus closing rhetoric (repeated core section, thinning texture, late-song intensification, fadeout, bringing an open section to harmonic closure). [P2]
- **Common pop/classical schemas.** Modal schemas include Mixolydian double plagal `♭VII–IV–I` and subtonic shuttle `I–♭VII`; Aeolian `i–♭VII–♭VI–♭VII`, cadence `♭VI–♭VII–i`, and lament `i–♭VII–♭VI–v`; Dorian shuttle `i–IV`; Lydian shuttle `I–II♯` and cadence `II♯–IV–I`. [P5] Classical-pop schemas add the lament progression and circle-of-fifths (roots descending by fifth for at least four chords, often moving toward the relative major). [P10]
- **Tension/release is wider than harmony.** Expectation research frames emotion in music as arising from multiple pre- and post-outcome systems (imagination, tension, prediction, reaction, appraisal), not only from chord resolution. [P12][P16] **[design inference]** Represent an arrangement as a *tension/energy arc* with several independently automatable dimensions: harmonic tension, rhythmic density/syncopation, register/spectral brightness, loudness/dynamics, layer count, and timbral roughness. Do not collapse these to one "intensity" number unless a specific UI needs it.

**Form as reusable section operations [design inference]:** a `Section` has an ID, function label, length in bars, meter/tempo, harmonic plan, active layers, energy targets, motif references, and outgoing transitions. An `Arrangement` is a list of section instances with overrides. Operations: `repeat`, `vary(section, axis)`, `thin`, `intensify`, `reharmonize`, `transpose`, `insert_transition`, `drop_out(layer, bars)`, `swap_section_order`, `make_aaba`, `make_verse_chorus`, `add_turnaround`, `add_closing_rhetoric`. Default templates can cover AABA, verse–chorus, 12-bar/blues-based cycles, and club forms (`intro / build / drop / breakdown / drop / outro`); the last is practitioner vocabulary rather than an OMT category.

#### 1.2 Motifs and transformations

OMT lists these common motivic transformations: **enlargement** (longer durations), **contraction** (shorter durations), **inversion** (reverse interval direction), **displacement** (change metric position), **retrograde** (backward), **intervallic manipulation** (change interval size), and **embellishment** (add embellishing tones). [P1] Twelve-tone theory adds explicit **T/I/R/RI** operations on pitch-class rows and a 48-form matrix. [P6]

**Operation vocabulary [design inference; standard terms where noted].** Each operation should carry parameters, a deterministic seed if relevant, and provenance (parent motif hash + op + params). Terms marked *standard* are included for a complete toolkit even when not in [P1]'s list.

| Operation | Meaning | Typical parameters | Musical use |
|---|---|---|---|
| `transpose` | Shift pitches diatonically or chromatically | interval, mode/key, clamp range | Adapt motif to new harmony/register |
| `invert` | Reverse interval directions around an axis | axis pitch, diatonic vs chromatic | Contrast/answer without losing contour identity |
| `retrograde` | Reverse event order | preserve or re-bar rhythms | Unfamiliar variation; crab canon |
| `retrograde_invert` | Inversion then retrograde (or vice versa) | axis | Dense development; 12-tone RI [P6] |
| `augment` / `diminish` | Scale durations by a factor | factor, anchor beat | Broadening at cadences; faster drops |
| `fragment` | Take a sub-span of the motif | start, length, snap rule | Developmental compression, hooks, fills |
| `displace` | Shift metric placement | beats/ticks, wrap or extend | Syncopation, tension, groove change |
| `sequence` *(standard)* | Restate motif at new pitch level(s) | interval, count, harmonic adaptation | Forward motion, building sections |
| `ornament` / `embellish` | Add neighbouring/passing tones or grace notes | rule set, density, style | Style character, variation |
| `thin` / `thicken` | Remove/add notes or voices | rate, keep strong beats, seed | Arrangement density, energy changes |
| `rotate` | Rotate rhythmic cycle or pitch list | steps, direction | Euclidean rotation, ostinato variation |
| `reharmonize` | Keep motif, change underlying progression | new schema/chords, melody-fit constraint | Section contrast; modal color |
| `reorchestrate` | Keep notes, change patch/layer/register | patch ref, doubling, octave | Same motif, new scene |
| `call_response` *(standard)* | Split material between leader and follower voices | phrase lengths, overlap, registers | Dialogue, trading bars, arrangement hooks |
| `canon` *(standard)* | Delay a copy with optional T/I/R | delay, transformation, number of voices | Counterpoint, accumulation |
| `negative` / `invert_rhythm` | Swap sounding and silent pulses (or accent pattern) | grid, keep downbeat | Rhythmic surprise, IDM/breakcore variation |

**Why this matters for agents:** motifs are small enough to inspect and vary safely, and transformations preserve identity while changing surface. Music Transformer's authors motivate their architecture by noting that music repeats structure at multiple timescales, from motifs to phrases to reused sections such as ABA. [P68] **[design inference]** A motif library should show every transformation as a named, reversible variant, with a "show me three contrasting developments" query and an audition of each.

#### 1.3 Harmony, voice leading, modes, and bass

- **Harmonic function and phrase model.** OMT groups common-practice chords into tonic (T), predominant (PD), and dominant (D), and describes the phrase model as movement T → (PD) → D → T. Phrases almost always move left-to-right; D implies urgency to resolve to T. [P3]
- **Cadences.** An authentic cadence is V–I (or V–i); it is perfect (PAC) when both chords are root position and scale degree 1 is in the soprano over tonic, otherwise imperfect (IAC). A half cadence ends on V (x–V). PACs are the strongest, HCs weakest, IACs in between. [P3]
- **Voice-leading baseline.** For strict style: move each voice as little as possible (common tone > step > skip > leap); prefer contrary or oblique motion against the bass; resolve tendency tones (`ti → do`, `le → sol`) and functional dissonances downward by step; avoid parallel perfect fifths and octaves, and avoid approaching perfect intervals by similar motion; first-species counterpoint begins/ends on perfect consonances and avoids voice crossing/overlap. [P4][P7][P8]
- **But these are style-specific rules.** OMT's "Style and tendency" chapter applies Leonard Meyer's distinction between laws, rules, and strategies: voice-leading and harmonic-progression principles are culturally conditioned rules, not biological absolutes, and "rules" are descriptive tendencies before they are prescriptive instructions. [P7] It also notes the prohibition on parallel fifths as one Western mediation of tonal fusion, goal-directed motion, and line independence. [P7]
- **Bass lines.** Smooth voice leading generally lets the bass leap while upper voices move minimally. [P7] OMT describes tonic-prolongation bass lines such as `do–ti–do`, `do–re–mi`, `do–re–do`, and `do–fa–mi`, the lament bass `do–te–le–sol` (often `i–♭VII–♭VI–V`), and circle-of-fifths root motion. [P10] **[design inference]** Bass needs its own operations: `root_follow(progression, rhythm)`, `invert`, `lament`, `walking_approach`, `pedal`, `glide/portamento` (for 808/303 styles), `sidechain_trigger`, and `sub_register_guard`.

**Encoding harmony [design inference]:** store chords as `{root, quality, inversion, extensions[], voicing[]}` and progressions as schema instances `{key, mode, chords[{symbol, start, duration}], schema_ref}`. Generate voicings with a configurable solver/optimizer: hard constraints (range, doubling limits, parallel perfects in strict profiles), soft costs (voice movement, common tones, tendency-tone resolution, spacing, register center), and style tags. Reharmonization operations should preserve melody-fit constraints and report violated assumptions.

**Modes [design inference]:** mode is not just a scale. Use modal *schemas* with characteristic color tones (`♭VII`, `♭VI`, `♮6` in Dorian, `♯4` in Lydian) as first-class progression templates, with borrowed chords and modal mixture as explicit operations rather than opaque pitch rewrites. [P5]

#### 1.4 Melody generation, counterpoint, and algorithmic techniques

- **Constraint-based harmonization** is mature for four-voice harmonization: CSP with arc consistency and proper problem structuring solves the technical harmonization problem, but Pachet and Roy explicitly note that producing "musically nice or interesting melodies" remains unsolved. [P61]
- **Markov models** generate sequences from transition probabilities. Ames's survey/tutorial is a standard reference; variable-order models capture more context, and the Continuator extended Markov models to rhythm, beat, harmony, and imprecision for real-time style imitation. [P57][P64] A survey of AI methods notes the classic trade-off: low-order Markov chains wander aimlessly, while high-order chains essentially rehash corpus segments and cost more to train. [P65]
- **L-systems** rewrite strings in parallel; Prusinkiewicz's score generator maps L-system strings through turtle geometry into pitch and duration. [P58] They naturally produce hierarchical, self-similar, branching patterns; without mapping constraints they can sound mechanically fractal.
- **Cellular automata** evolve a grid from local rules. Miranda's CAMUS mapped one-dimensional CA behaviour to triads/pitches and other musical parameters; WolframTones turns slices of CA evolution into scores and uses music-theory rules to "dress" raw patterns. [P59][P60] Good for evolving rhythmic/contour fields; raw CA output usually needs musical reduction/filtering.
- **Generative grammars.** Fernández and Vico's survey groups grammatical representations among algorithmic-composition methods. [P65] L-systems (above) are the parallel-rewriting case [P58]; context-free or weighted grammars can expand symbols into hierarchical phrases/motifs, with nonterminals representing sections, phrases, or cells and productions carrying harmony/rhythm/register annotations. Hidden Markov/PCFG hybrids can blend rule structure with probabilities. [design inference]
- **Evolutionary methods** search a space of musical ideas. GenJam maintained populations of measures/phrases, mapped ideas through chord scales, and used real-time human mentor feedback as fitness. [P62] Fitness can be structural metrics + human ratings + style constraints; pure audio fitness is expensive and easy to game.
- **Real-time improvisation agents.** Voyager (Lewis) analyses a performer in real time and generates both responses and independent behaviour—a non-hierarchical "virtual improvising orchestra" rather than a stimulus-response instrument. [P63] The Continuator learns style from input and operates in continuation/question-answer and collaboration protocols. [P64] **[design inference]** Agent improvisation features should define explicit protocols (`continue`, `answer`, `comp`, `trade_4s`, `interrupt`, `background`) and timing budgets, rather than a single "improvise" button.
- **Counterpoint as rule profile.** First-species rules (start/end perfect consonance, mostly stepwise, no parallel perfects, prefer contrary motion, single climax per line, no simultaneous climaxes, range limits) make an excellent linter/solver profile. [P4] They should not reject other styles by default. [P7]

#### 1.5 Tension, release, and dynamics

- **Expectation and reward.** Huron's ITPRA theory separates imagination, tension (pre-outcome arousal/attention), prediction (reward/warning for predictive accuracy), reaction, and appraisal responses. [P12][P16] Salimpoor et al. found dopamine release in the striatum at peak emotional arousal to music, with caudate activity more involved in anticipation and nucleus accumbens in the peak experience. [P13] This supports designing anticipation (build-ups, delays, repeated hooks with withheld resolution) and arrival (drops, cadences, payoffs) as distinct moments. **[design inference]**
- **Dynamics are macro and micro.** Deruty and Tardieu distinguish long-term/macro dynamics from short-term/micro dynamics: in their corpus, the loudness war reduced peak salience and "naturalness" while macrodynamics (pianissimi/fortissimi) remained largely untouched. [P28] **[design inference]** Encode both an arrangement-level loudness/density arc (macro) and performance-level velocity, accent, ghost notes, swing, articulation, and microtiming (micro).
- **Groove and syncopation.** Witek et al. found an inverted-U relationship between syncopation in funk drum breaks and both wanting to move and pleasure, with medium syncopation highest (and dance enjoyment moderating ratings). [P14] See §6 for caveats and conflicting findings.

#### 1.6 Encoding craft as reusable operations [design inference]

A practical score model for an agent-first app has five kinds of objects, all serializable:

| Layer | Contents | Why it must be explicit |
|---|---|---|
| **Time** | sample rate, tempo map, meter map, swing/groove map, bar:beat:tick ↔ samples conversion | Deterministic scheduling, alignment, quantization, audio trace |
| **Score** | notes and percussion hits with onset, duration, pitch/voice, velocity, microtiming, articulation/slide/accent, probability, tags | Editable musical intent; analysis and variation operate here |
| **Structure** | sections, transitions, motifs and provenance, harmony/progression refs, layer activity/energy targets, arrangement instances | Form-level edits without touching every note |
| **Sound** | patch refs, voice graphs, FX chains, sends, buses, gain staging, macros, automation lanes | Reproducible timbre and mix; stackable processing |
| **Process** | seeds, generator cards, render settings, target profiles, test assertions, render/analysis manifests, version/provenance | Reproducibility, A/B comparison, agent self-verification |

Pure operation families:

1. **Transforms** — deterministic functions `Score/Motif → Score/Motif`; return new objects plus provenance (never mutate silently). Include all motif, rhythm, harmony, velocity, and orchestration operations above.
2. **Generators** — seeded functions `Params + Constraints → Candidate[]`; every candidate is inserted as editable score data, never a hidden black box. Examples: constrained Markov melody, Euclidean rhythm with rotation/probability, L-system ornament, CA contour, voice-leading solver, bass-line generator.
3. **Analysers** — read-only functions returning metrics, traces, and warnings (loudness, spectrum, onsets, harmony, counterpoint, motif recurrence, clipping, mono compatibility).
4. **Renderers** — deterministic `Project + Section/Range + Target → Audio + Manifest + Trace`; supports full mix, stems, sections, loops, and solo/mute sets.
5. **Automation & macro ops** — deterministic curves/functions applied to any parameter; e.g., `ramp`, `lfo`, `step`, `sidechain(source)`, `morph(macro, 0→1)`.

This separation is the single most important enabler for agent iteration: generators, planners, and "AI" can be swapped without changing the score representation, renderer, or tests.

---

### 2. Drum and percussion synthesis from first principles

All recipes below are **starting points for design, not canonical settings**. Values should be verified by measurement and listening; analog classics vary between units and revisions. Oscillator/filter/envelope primitives are standard: SuperCollider's `Env` models envelopes as breakpoint nodes with level, transition time, and curve shape, including percussive `Env.perc`, ADSR, ASR, and looping shapes [P45]; Sonic Pi's envelope docs describe attack/decay/sustain/release phases and durations in beats [P46]; biquad filter coefficients are tabulated in the Audio EQ Cookbook [P40].

#### 2.1 A general percussion voice model

`trigger → excitation (pulse/click/noise) → sound source(s) (oscillator, resonator, filtered noise, metallic bank) → amp envelope → filter(s) → optional saturation → output`

Every drum patch is a small graph of these primitives. The classic 808 makes this especially clear: the TR-808 service-manual circuits use bridged-T networks in every voice, and the bass drum is a 1 ms trigger pulse driving a pulse shaper and a bridged-T band-pass resonator, with a feedback buffer for decay and an envelope that briefly raises the center frequency at the attack. [P29]

#### 2.2 Kick / bass drum

**Recipe K1 — stylized pitch-swept sine + click (simple, versatile):**

- **Source:** sine (or triangle), starting 2–4× above the target fundamental (e.g., ~120–220 Hz), sweeping exponentially to ~45–60 Hz over ~25–60 ms. Tone fundamental ~40–60 Hz for club/streaming; raise for small speakers.
- **Pitch envelope:** fast attack, exponential decay; 25–80 ms is a typical sweep; longer sweeps read as "boomy/808", shorter as "clicky/techno".
- **Amp envelope:** instant attack, exponential decay ~0.2–0.5 s for house/techno, ~0.5–1.5 s for trap/808-style bass hits. Add small fade-out to avoid clicks.
- **Click/beater:** 1–5 ms high-passed noise burst or impulse, mixed at roughly 5–25% level; band ~1–6 kHz. Filter it high-pass so it does not fight the body.
- **Processing:** high-pass ~20–30 Hz; soft saturation (`tanh`/wavefolder) for harmonics and perceived punch; low-pass to taste (~6–12 kHz); optional bus compression. SOS demonstrates that a self-oscillating low-pass filter with an envelope can produce the swept tone on simple synths, and that a fast VCA attack itself creates an audible click. [S1]

**Recipe K2 — circuit-informed 808-style kick (bridged-T resonator):**

- **Circuit facts:** the TR-808 bass drum's simplified bridged-T core centre frequency is about 49.5 Hz (Roland's tuning chart lists 56 Hz as typical). The 1 ms trigger activates an envelope that shifts the centre frequency upward by more than an octave for roughly the first 5–6 ms, making the attack punchier/crisper; a feedback buffer sets decay; leakage through the retriggering path causes the audible downward "sigh" of pitch. [P29]
- **Synthesis approximation:** a saturated sine-like oscillator with a very short (5–8 ms) upward pitch blip on top of the normal downward sweep, a decay controlled by feedback, gentle saturation, and a slow downward pitch drift ("sigh") over the tail. Add the external trigger/click path separately. [P29]
- **Why it matters:** "pitch-swept sine + click" is a useful cartoon, not a literal 808. The circuit-informed recipe explains the 808's characteristic weight, attack, and tail behavior. [P29][S1]

**Recipe K3 — TR-909-style kick:**

- SOS's analysis of the TR-909 bass drum: a sawtooth oscillator with instant-attack/slow-decay pitch envelope is waveshaped to something close to a sine, then passed through a VCA with an amplitude envelope; a parallel noise generator → low-pass → short pulse ("click") path is mixed in, then a final VCA/mixer; accent modifies envelopes/attack. [S1]
- **Approximation:** sine/triangle oscillator with fast downward pitch envelope, waveshaped to reduce overtones, plus band-limited noise/impulse click; slightly more "knock" and click than the 808, shorter/medium decay. [S1]

**Recipe K4 — trap/808 sustained bass-kick:**

- Long-decay pitched bass drum (often 0.5–1.5 s), pitched to the bass line, with glide/portamento between notes, distortion/saturation for harmonics, and sidechain/EQ separation from the rest of the mix. Attack Magazine describes splitting sub ("boom") and a higher, saturated "top" layer with low end carved out and a short metallic delay; Native Instruments describes the 808 as a pitched bass drum that doubles as the bass line. [S13][S12]
- **[design inference]** Because the 808 is both rhythm and bass, the app should support a `bass_drum_voice` that can be sequenced as a pitched instrument and optionally trigger ducking on other buses.

#### 2.3 Snare

**Recipe S1 — two tones + noise (classic analog-style):**

- **Tone A:** decaying sine/triangle around ~170–250 Hz; **Tone B:** around ~330–500 Hz (roughly an octave, ratio ~1.9–2.0); amp decays ~50–150 ms, possibly slightly different per tone. Real 808s vary: the service-notes "typical" chart reportedly lists 238 Hz and 476 Hz with 60 ms decay, while revised component values give nearer 173 Hz and 336 Hz, and measured units fall in between. [S19][S2] SOS's TR-909 analysis notes two pitched partials around 180 Hz and 330 Hz. [S2]
- **Noise:** white noise through a high-pass or band-pass around ~1–6 kHz (909 splits noise into a low-passed band and a high-passed narrow band, each with its own envelope; 808 uses white noise → VCA → high-pass). [S2] Noise decay ~80–250 ms, often longer than the tonal "shell".
- **Click/transient:** very short 0.5–3 ms broadband burst for stick/attack.
- **Blend:** 30–70% noise vs tone depending on style (more tone = "drum machine", more noise = "acoustic/snappy").
- **Processing:** high-pass ~100–150 Hz (keep out of sub); gentle saturation for density; transient shaping; short room/plate send; parallel compression. In DnB production, snares are often layered from low punch + mid body + high transient, then bus-compressed/saturated. [S11]

**Recipe S2 — noise-only snare (lo-fi/electro/early drum machine):**

- Band-passed noise (or noise through LPF+HPF) with a fast attack and 80–180 ms exponential decay, plus optional resonance; SOS describes early drum machines using static low-pass/band-pass filters with AR envelopes, and the simplest synth snare as noise → filter → VCA with a snappy envelope. [S2]

**Recipe S3 — clap/snare hybrid:** layer a short clap burst pattern (below) with a snare body; use on backbeats in house/electro/hip-hop. [S21][S2]

#### 2.4 Hi-hats, cymbals, shakers, and metallic percussion

**Circuit facts (TR-808):** the cowbell, cymbal, open hi-hat, and closed hi-hat share a bank of **six Schmitt-trigger square-wave oscillators**; nominal frequencies/ranges are 205.3, 369.6, 304.4, 522.7, 359.4–1149.9, and 254.3–627.2 Hz (the last two have internal trimpots, factory-tuned to 800 Hz and 540 Hz). They sum through a passive mixer, pass through band-pass filters into three envelope-controlled bands, then Sallen-Key high-pass filters and a tone/level stage. Duty cycle is about 47.98% with a 5 V supply. [P30]

**Recipe H1 — 808-style metallic hat/cymbal (metallic bank):**

- **Oscillators:** 6 pulse/square waves at the nominal frequencies above, or a slightly detuned/inharmonic set; optionally add small per-hit random phase/frequency variation.
- **Filtering:** sum → high-pass to remove lows and emphasize upper harmonics (e.g., high-pass/band-pass emphasis in roughly the 6–10 kHz region for a bright hat); optionally split into two or three bands with their own envelopes, as in the 808's multi-band filter/envelope architecture. [P30] Noise can be layered for "air".
- **Envelopes:** closed hat ~20–80 ms decay; open hat ~150–500 ms; cymbal/crash ~0.5–2+ s with more complex multi-band decay. 808 hi-hats share a "shut-off" circuit: a closed hat cuts off the open hat's decay. [S3][P30]
- **Musical usage:** closed hats on 8ths/16ths with accents; open hat on offbeats to mark the "and" of each beat; choke open with closed; humanize velocity slightly.

**Recipe H2 — noise-based hat/shaker (cheap, sample-free):**

- **Hat:** white noise → high-pass ~6–10 kHz (plus a band-pass around 8–11 kHz) → exponential decay 15–50 ms closed / 120–350 ms open → optional saturation. Slight metallic ring can come from a high-Q band-pass around 8–10 kHz or 2–3 inharmonic square oscillators mixed low.
- **Shaker:** white/pink noise → band-pass ~4–8 kHz + high-pass ~3–5 kHz → attack 5–20 ms, decay 30–100 ms, with alternating accents/velocities and subtle timing jitter. Use 2–3 variants to avoid machine-gun repetition. [design inference]
- **Cymbal/crash:** noise + metallic bank with multiple decay bands, high-pass, long decay, slight stereo spread; avoid constant white-noise wash.

**909 caveat:** TR-909 hi-hats, ride, and crash were **digital samples** of acoustic cymbals (recorded at 6-bit; top Paiste Sound Edge, bottom Zildjian New Beat), while its kick/snare/clap/toms were analog; Roland's own history describes this hybrid design. [P71] Therefore a strictly sample-free app cannot literally reproduce the 909's sampled hats from its original medium; it should synthesize metallic/noise equivalents and label them "909-style" rather than bit-faithful. [P71][design inference]

**Recipe H3 — FM/metallic percussion (bells, gongs, cowbell, weird metals):**

- Inharmonic FM pairs or sums (e.g., carrier:modulator ratios like 1:1.41, 1:3.5, or several detuned pairs) + high-pass + short/long envelopes produce metallic timbres; SOS's cymbal/bell patches use pairs of frequency-modulated oscillators to create dense enharmonic partials, and shortening envelopes yields hi-hat-like or bell-like sounds. [S3][P35]
- **Cowbell:** two square oscillators near ~540 Hz and ~800 Hz → band-pass around ~700–900 Hz → envelope ~100–400 ms; [P30][S3] **clave/woodblock:** short decaying sine/band-pass resonance around 1.5–3 kHz (design starting point).

#### 2.5 Clap

**Circuit facts / synthesis model:** classic analog claps take band-pass-filtered noise and shape it with several rapid bursts followed by a longer tail. A 1983 *Electronics & Music Maker* "Synclap" design used four short envelopes spaced ~10–30 ms plus a longer band-pass "ambience" envelope for pseudo-reverb. [P44] Clark's Nord Modular percussion chapter describes white noise amplitude-modulated by a fast envelope triggered by four pulses about 11 ms apart. [P42] Research on hand-clapping synthesis models a single clap as a short noise burst exciting a cavity resonance around roughly 0.8–1.6 kHz depending on hand configuration, with the room/tail supplying much of what we hear as a clap. [P43] For the TR-909, the hand-clap circuit similarly uses filtered noise split into a direct multi-pulse path and a longer "pseudo-reverb" envelope path. [S20][S18]

**Recipe C1 — clap:**

- **Noise:** white noise → band-pass centered ~900–1400 Hz, Q ~1–2 (or band-pass + high-pass for air). [P42][P43][P44]
- **Burst envelope:** 3–4 short bursts spaced ~10–14 ms apart (e.g., 0, 10.7, 21.4, 32.1 ms); each burst decay ~3–10 ms; final burst can be slightly longer/softer to hand off to the tail. [P42][P43][P44][S20]
- **Tail:** dark/low-passed filtered noise envelope ~100–300 ms, lower level than bursts, optionally panned wider; avoids sounding like a single noise hit.
- **Processing:** high-pass ~150–300 Hz; saturation/compression for density; short room/plate; layer with snare for backbeats. Check mono because stereo width in the tail can cancel.

#### 2.6 Toms, rim, and additional percussion

| Voice | Core model (starting point) | Envelope / tuning | Notes |
|---|---|---|---|
| **Tom** | Sine/triangle oscillator with pitch drop (e.g., 100–200 Hz down toward 70–120 Hz, or per-tom target), plus low-level filtered noise attack; or bridged-T resonator as in 808/909 | Pitch drop over 20–80 ms; amp decay 0.15–0.6 s | Tune low/mid/high to intervals (often fourths/fifths or to key); 808 toms use bridged-T networks [P29] |
| **Rim** | Short click/pulse + 1–2 narrow band-pass/sine resonances around ~1–3 kHz | 5–30 ms decay | Slight noise/click; useful for syncopated accents and breakbeats |
| **Clave / woodblock** | Decaying sine/band-pass resonance ~1.5–3 kHz | 15–60 ms | Two-pitch variants; tune to style; avoid long tails |
| **Cowbell** | Two square waves ~540/800 Hz → band-pass ~700–900 Hz | 100–400 ms decay | 808 shares oscillator bank with hats/cymbal [P30] |
| **Shaker** | Band-passed noise, softer attack, ~30–100 ms decay | attack 5–20 ms; variable velocity | Layer 2–3 grains/variants; high-pass to sit above snare |
| **Tambourine / metallic jingle** | High-passed noise + several inharmonic square/sine clusters, slow attack/decay slightly | 40–150 ms with jingle modulation | Slight random amplitude modulation gives "jingles" |
| **Ride / crash** | Metallic bank/noise, multi-band envelopes, longer decays | 0.5–2+ s | Keep out of sub; watch high-frequency buildup |

#### 2.7 Drum processing, layering, and bus architecture

- **Per-voice:** high-pass for headroom, low-pass/tilt for tone, transient/click balance, saturation/waveshaping for harmonics and density, small pitch envelope for punch, choke/mute groups (open/closed hat).
- **Layering:** combine transient/click layer + body/tone layer + noise/air layer, with polarity/phase checks, time alignment, and mono compatibility (layering similar hits with tiny delays can comb-filter). DnB snares and trap/house claps are commonly assembled from multiple layers; Attack's DnB guide describes three-layer snares and bus compression/saturation. [S11][S12][S21][S22]
- **Drum bus:** gentle saturation, compressor for glue/punch, EQ; use parallel compression for energy without losing transient snap. Compressor behavior is governed by threshold, ratio, knee, attack, release, detector, and makeup; feed-forward, log-domain designs are predictable. [P25]
- **Space:** short room for cohesion (drum bus send) plus longer plate/hall for snares/claps; keep sub dry and centered; delay throws for transitions.
- **Groove:** velocity/accent, ghost notes, flams, ratchets/rolls, swing, and microtiming before heavy processing; heavy compression before groove design flattens the life out of patterns. [design inference]

#### 2.8 Pattern conventions and genre templates (use as editable starting points)

**Notation:** 16 steps per 4/4 bar, step 1 = beat 1. `x` = hit, `o` = ghost/quiet hit, `.` = rest. Steps are 16th notes unless noted. These are simplified templates drawn from practitioner sources; genre boundaries and actual patterns vary. [S9][S10][S11][S12][S14]

| Style | Tempo (practitioner) | Skeleton | Character / notes | Source |
|---|---|---|---|---|
| **Four-on-the-floor / house** | ~120–128 BPM | Kick: `x...x...x...x...` (steps 1,5,9,13); clap/snare: steps 5,13; open hat: steps 3,7,11,15; closed hats: 8ths/16ths with velocity variation | Steady pulse; offbeat open hat; clap layering; swing optional; add ghost kick or 16th hat variation | [S9][S10][S21] |
| **Trap (half-time feel)** | Often ~130–200 BPM, commonly ~140 (or 70–85 felt half-time) | Clap/snare on beat 3 (step 9) or sparse 2/4; syncopated kicks; closed hats on 8ths/16ths with 32nd/triplet rolls; long 808 bass hits with glide | Sparse, sub-heavy; straight sequencer feel (not swing) with sudden hat-roll subdivisions; velocity taper on rolls; 808 kick doubles as bass | [S12][S13] |
| **Drum & bass two-step** | ~168–178 BPM | Kick: steps 1, 11; snare: steps 5, 13; hats/ride: 8ths; ghost snares around main hits | Snare on 2 and 4; second kick on "and" of 3 drives forward motion; common half-time variant moves the main snare to step 9; layered snare + sub bass | [S11][S23] |
| **Broken beat / bruk** | ~120–130 BPM | Displaced kick (not simply 1/3); snare/rim near beat 2 and 4 with extra off-grid hits; 16th hats with 60–70% swing; 2-bar variations; busy syncopated bass | West London scene; jazz-funk harmony; "broken" but still danceable; varies every bar or two | [S14] |
| **Tresillo (3+3+2)** | Any | On 8 pulses: `x..x..x.` = `E(3,8)` (steps 1,4,7) | Afro-Cuban/Cuban-derived timeline; can sit at 8th-note or 16th-note level; common in pop/rock and Latin music | [P9][P11] |
| **Dembow / reggaeton** | Any | Kick on four beats + snare/rim pattern built from 3+3+2 (tresillo) cross-rhythm | Historically tied to Jamaican dancehall → reggaeton; variations common; avoid treating as one fixed grid | [P72] |
| **Breakbeat / "amen-style"** | Original ~136 BPM; jungle/DnB often ~160–180 BPM | 4-bar break: ride/hat 8ths, snare on 2 and 4 plus ghost/extra snares, syncopated kicks, turnaround displacement in bars 3–4 | Not a single canonical 1-bar loop; live performance has microtiming and fills; see below | [P46][S15] |

**"Amen-style" as patterns—what is safe to claim:** The break comes from the 1969 recording "Amen, Brother" by The Winstons (drummer Gregory Coleman) and became foundational in hip-hop, jungle, drum & bass, and breakcore; Sonic Pi's docs describe this history. [P46] Secondary grid transcriptions differ in detail (kick placements, ghost snares, whether bars 3–4 displace specific hits, tempo ~136 vs ~140), and the original is a four-bar live drum performance, not an exact quantized loop. [S15] One commonly cited 16th-grid analysis gives bars 1–2 as kick 1,3,11,12; snare 5,8,10,13,16; ride on all odd 8th steps, with bars 3–4 shifting the snare/kick pairs. [S15] **Recommendation [design inference]:** encode "breakbeat" as a *grammar*: ride/hat pulse + backbeat 2/4 + syncopated kick/kick-double + ghost-snare/interjection probabilities + 4-bar turnaround with displaced hits + human timing/velocity variance; provide presets labeled "amen-style" with provenance and a note that they are stylistic approximations, not transcriptions. Sample-free drums make this a new performance of a rhythmic idea, not a copy of the recording.

**How the rhythm layer should work [design inference]:** one bar/cycle is a cyclic set of pulses; patterns are functions of pulse index and state. Provide `step`, `euclid(k,n,rotation)`, `probability(p)`, `ratchet(n, velocities)`, `flam`, `swing(amount, subdivision)`, `nudge(ms/ticks)`, `rotate`, `reverse`, `thin`, `choke(group)`, `poly(meterA, meterB)`, `humanize(seed, timing, velocity)`, and `follow/ghost(source, rule)`. Represent timing as exact rational ticks plus an optional microtiming offset in ms/ticks; keep random decisions time-addressed or seed-derived per event so re-rendering is reproducible. [P47][P54]

### 3. Synth sound design building blocks and recipes

#### 3.1 Primitives and their musical character

| Primitive | What it gives you | Design notes / sources |
|---|---|---|
| **Sine** | Pure fundamental; no harmonics | Sub bass, FM carriers/modulators, kick body, bell partials, test tones |
| **Triangle** | Odd harmonics falling as 1/n²; soft, flute-like/round | Sonic Pi's additive-synthesis article uses odd harmonics at 1/n² to build a triangle and notes its mellow character. [P46] |
| **Sawtooth** | All harmonics falling as 1/n; bright, buzzy, rich | Core of subtractive pads, leads, acid bass; detuned saw stacks for width. [P46][P34][S5] |
| **Square / pulse** | Odd harmonics (square); pulse width changes spectrum; hollow/reedy | PWM pads/strings, chiptune leads, clarinet-ish tones, 808 metallic bank. [P46][S5][P30] |
| **White noise** | Equal energy per Hz; dense, bright | Snare/clap/hat source, risers, textures, physical-model excitation |
| **Pink / filtered noise** | More low-frequency energy; softer/“natural” | Wind, surf, rumble, breath; shape with band-pass and slow modulation. [P41] |
| **Envelopes** | Time-varying control (ADSR, AD, percussive, multi-segment, loops) | `Env` supports arbitrary breakpoint sequences, curves (lin/exp/sine/welch/…), ADSR/ASR/percussive/cyclic envelopes. [P45] |
| **Filters** | Spectrally shape signal; resonance emphasizes cutoff | Biquad low/high/band/notch/shelves/peaking formulas [P40]; Moog-style 4-pole ladder digital designs need care to preserve constant-Q and keep cutoff/resonance controls decoupled [P38] |
| **Modulation** | LFO, envelope, velocity, key tracking, macros, audio-rate FM/AM | One-shot vs LFO; sync to tempo or free-running; smooth parameter changes to avoid zipper noise/clicks. [P48] |
| **Saturation / waveshaping** | Nonlinear transfer adds harmonics and compresses peaks | `tanh`, soft clip, wavefold; oversample or band-limit when pushing hard to control aliasing. [design inference] |
| **Physical-model resonators** | Delay-line/resonant structures that ring | Karplus-Strong plucks [P37]; modal/bridged-T resonators for drums [P29][P30]; noise-excited resonators for claps [P43] |

**Aliasing and quality:** naive saw/square oscillators and high-index FM create energy above Nyquist that folds back as inharmonic digital grit; virtual-analog literature develops alias-reduced saw/pulse/triangle generators and improved digital ladder filters. [P39] **[design inference]** The engine should expose oscillator quality/oversampling options, test high notes and high FM indices for aliasing, and keep deterministic behavior across sample rates or explicitly version renders.

#### 3.2 Subtractive synthesis

**Signal path:** oscillator(s) → optional mixer/noise → filter (cutoff, resonance, envelope amount, key tracking) → amplifier (amp envelope) → optional drive → FX.

**Why it works:** a harmonically rich source (saw/square) is shaped by removing frequencies with a filter; a filter envelope makes brightness move over time; detuned oscillators/PWM create motion and width.

- **PWM strings/pads:** mix two saws or a saw + pulse; modulate pulse width with a triangle LFO; SOS notes that mixing two saws with one slightly frequency-modulated is sonically close to a single PWM pulse oscillator. [S5]
- **Classic string machines:** detuned/modulated oscillators + chorus; SOS describes using multiple detuned saws, PWM, and chorus (often three modulated delay lines). [S5]
- **Plucks:** fast filter-envelope decay with low sustain + fast amp decay; or Karplus-Strong.
- **Basses:** saw/square through low-pass with envelope; sub sine/triangle on top or separate; saturation for harmonics. For acid, see §3.5.

#### 3.3 FM / phase modulation (PM)

Chowning's 1973 paper showed that frequency modulation of an audio-rate carrier by a modulator creates sidebands at `f_c ± n·f_m` and gives precise control of spectra. [P35][S4] SOS summarizes the practical rules: the modulator frequency determines sideband *positions*; the modulation index (roughly modulator amplitude / modulator frequency) determines how many significant sidebands and their amplitudes; the modulator envelope therefore works like a timbre envelope (a "filter envelope" substitute). [S4]

- **Harmonic vs inharmonic:** integer carrier:modulator ratios produce harmonic spectra; non-integer ratios produce inharmonic/metallic spectra. [S4][P35] (Exact spectra and amplitudes still depend on index, feedback, and algorithm.)
- **Operators/algorithms:** Yamaha's DX7 formalized operators (sine oscillator + envelope), algorithms (wiring of carriers/modulators, with feedback), and 6 operators. [P36] Digital "FM" synths of the DX7 type commonly implement *phase modulation* (PM), which yields closely related spectra while keeping pitch/tuning stable under heavy modulation; verify the exact implementation if emulating a specific instrument. **[design note; standard DSP practice]**
- **Feedback:** self-modulation of an operator enriches a sine toward saw/square/noise-like spectra at high settings; feedback should be bounded to avoid blow-up/instability. [P36]
- **Velocity/key tracking:** route velocity to modulator index for brightness that increases with playing strength (classic FM e-piano "bark"). [P36]

#### 3.4 Karplus-Strong and physical modeling

Karplus and Strong's 1983 paper introduced a simple plucked-string algorithm: excite a delay line (period = pitch) with noise, then circulate/filter the signal so it decays into a plucked-string timbre; it also offered a drum variant and cost roughly as much as one or two sine oscillators. [P37] **[design inference]** This is an ideal sample-free "acoustic-ish" voice family: plucks, harps, muted strings; noise-excited resonant filters for claps/drums; modal resonators for bells/marimbas/toms. Expose damping/brightness, excitation type/position, decay/t60, and pitch bend.

#### 3.5 Recipe card (starting points; verify by ear/measurement)

| Target | Core recipe | Envelopes & modulation | Processing / notes | Sources |
|---|---|---|---|---|
| **Acid bass (303-like)** | Saw or square in low register, mono; high-resonance low-pass filter (e.g., 4-pole ladder-style); sequence 16-step pattern with accents and slides | Filter cutoff low; `env mod` opens filter per note; short/medium filter decay; amp envelope follows notes; slide/portamento on marked steps; accent boosts level/brightness | Drive/saturation after filter; keep bass mono; use high resonance carefully (level jumps, self-oscillation risk); TB-303 panel controls are cutoff, resonance, env mod, decay, accent, waveform, plus per-step accent/slide. | [P31][P32][P33] |
| **Warm pad** | 2–7 detuned saws (Super Saw = 7 saws with detune + mix) and/or PWM saw/pulse; optional noise layer | Slow attack (e.g., 0.2–2 s), long release (1–4+ s); filter cutoff low–mid with slow envelope/LFO; subtle pitch drift/vibrato | High-pass ~100–200 Hz; chorus (modulated delays) + algorithmic reverb; stereo spread but check mono; keep sub bass separate. JP-8000 Super Saw uses detune and mix controls. | [P34][S5][P44][S6] |
| **Pluck** | Karplus-Strong: noise burst → tuned delay line + damping filter; or saw/square → filter with fast decay | Very fast amp attack, short/medium decay, low sustain; filter env decay 10–200 ms; velocity to brightness/level | Slight chorus/delay/reverb for space; lower damping = brighter/longer sustain. | [P37] |
| **Lead** | Saw/square or detuned pair; mono or poly; optional sub oscillator/noise | Fast attack; filter env + sustain; portamento for legato; delayed vibrato LFO (pitch); slight amp vibrato/tremolo | Delay (dotted 8th), subtle saturation, reverb send; keep dry/wet defined for mono compatibility. | [design inference; standard subtractive] |
| **Sub bass** | Sine or triangle at fundamental; optionally add low-passed saw/square harmonics or saturation | Near-instant attack (or short 5–20 ms to avoid clicks), long sustain/decay aligned to notes; sidechain duck from kick if needed | Center mono; high-pass other non-bass layers; harmonics via saturation help translation to small speakers; beware stereo widening/sub phase cancellation. | [S13][S8] |
| **FM electric piano** | Three modulator→carrier pairs (DX7 E.PIANO 1 style): body pair(s) at 1:1 (one detuned slightly for beating/width), plus tine pair with modulator ratio ~14:1 at lower level | Body carriers/pairs have piano-like decay; tine modulator has very fast decay to zero; velocity strongly controls modulator index so hard notes "bark"/brighten | Optional feedback for edge; chorus/tremolo and reverb; check high notes for aliasing. Yamaha's FM 101 reconstruction documents ratio 14, short modulator envelope, detuned carriers, and velocity sensitivity. | [P36][S17] |
| **FM bell** | Carrier + modulator at non-integer ratio (e.g., illustrative 1:1.41 or 1:3.5); optionally multiple inharmonic pairs/additive partials; feedback | Fast attack; long decay (0.5–4+ s), little/no sustain; velocity to index/brightness; slight detuned beating | High-pass low end, long reverb; keep index moderate on high notes; combine additive stretched partials for realism. | [P35][S3] |
| **FM bass** | 1:1 or 1:2 carrier:modulator ratio; index moderate–high; or 2-op with feedback | Fast attack; decay to medium sustain; velocity to index; optional pitch envelope/click | Low-pass after FM to tame highs; mono; drive for translation; avoid aliasing at high index. | [S4][design inference] |
| **Bell/organ additive** | Sine partials at harmonic or stretched ratios, each with own envelope; organ = drawbars (1′, 2′, 4′… harmonic levels) | Bell: multi-stage/unequal decays; organ: fast attack/release, maybe vibrato/chorus/rotary-like modulation | Sonic Pi's additive bell example layers detuned triangle and sine oscillators around octaves and near-octave/fifth offsets, with a short "hit" layer and long "ringing" layer; useful template. | [P46] |
| **Riser / sweep** | White/pink noise through a high-resonance band-pass/low-pass whose cutoff and gain rise, plus optional rising pitched oscillator/noise-modulated tone; or reversed envelope on metallic/noise bank | Ramp over 4–16 bars (or 1–4 beats for short transitions); accelerate modulation near the end; cut/drop exactly on section boundary | Automate filter cutoff, resonance, pan, reverb/delay send; layer with snare roll; watch level jump at drop; sample-free alternative to sampled risers. | [P40][P44]; recipe [design inference] |
| **Downlifter / impact / sub drop** | Reverse riser recipe (falling filter/pitch), low sine pitch drop, noise burst with decay, low tom/boom | Fast attack, 1–8 bar fall; sub drop 40–50 Hz with decay; impact noise low-passed + reverb | Use sparingly at section boundaries; manage headroom and low-end mono; avoid masking kick on drop. | [design inference] |
| **Noise texture / wind / rain** | White/pink noise → parallel band-pass filters with different Q; slow LFO/random walk on cutoff/gain/pan; optional amplitude modulation | Slow swells (seconds to minutes); no hard transient; layer several bands with decorrelated phase | For "rain" add sparse high-passed resonant ticks/impulses; for wind use band-pass sweep + resonant noise; stereo decorrelation, check mono. | [P41][design inference] |
| **Drone / generative bed** | Several detuned saw/sine/triangle oscillators at harmonic/inharmonic ratios; noise layer; slow filter/amp LFOs | Long fades (5–60 s), quasi-periodic modulation; avoid exact repetition by independent LFO rates | Reverb/delay; low-pass to sit under other elements; useful Eno-style generative texture. | [P66][design inference] |

#### 3.6 Effects as composable building blocks

| Effect | What it does | Useful controls | Primary/practitioner notes |
|---|---|---|---|
| **Filter / EQ** | Shapes magnitude/phase; low-pass, high-pass, band-pass, notch, shelves, peaks | type, cutoff/center, Q/bandwidth, slope/order, gain, key tracking, envelope/LFO amount | Biquad formulas [P40]; ladder filter options [P38]; per-voice filter vs bus filter are different musical tools |
| **Saturation / waveshaper** | Adds harmonics, compresses peaks, changes timbre | drive, bias/asymmetry, mix, output compensation, oversampling | `WaveShaperNode` in Web Audio [P49]; use oversampling; different curves = different harmonic signatures |
| **Compressor** | Reduces dynamic range above threshold | threshold, ratio, knee, attack, release, lookahead, makeup, detector (peak/RMS), sidechain filter, mix | Standard definitions and design guidance in Giannoulis et al. [P25]; sidechain semantics in Ableton manual [P56] |
| **Limiter** | Fast/hard peak ceiling; usually final stage | ceiling (true-peak aware), release, lookahead, oversampling | Must respect target true-peak ceiling; do not use as a substitute for gain staging [P18][P21] |
| **Delay** | Repeats signal after time delay; rhythmic/echo/space | delay time (ms or beats), feedback, mix, damping/filter in feedback, ping-pong/stereo, modulation | Tempo-synced delays; filtering feedback prevents harsh buildup; delay can alter mono sum if out of phase. [design inference] |
| **Chorus / flanger / phaser** | Time-varying delay/all-pass modulation for movement/width | rate, depth, delay, feedback, voices, stereo phase, mix | Dattorro covers delay-line interpolation and chorus; modulated delay lines are core to chorus/flanger. [P44] |
| **Reverb** | Simulates dense reflections/diffusion; creates space/size | algorithm type (room/plate/hall), pre-delay, decay time, damping (HF/LF), diffusion, width, early/late mix, HP/LP, modulation | Dattorro's plate topology: pre-delay, bandwidth filter, four input diffusers, cross-coupled tank with modulated delays; FreeVerb exposes `mix`, `room`, `damp`. [P44][P45] |
| **Tremolo / auto-pan** | Periodic amplitude or pan modulation | rate, depth, waveform, stereo phase, sync | Simple, musical movement; can be tempo-synced; use sparingly on low end. |
| **Pitch/glide/portamento** | Continuous pitch transitions | glide time, mode (always/legato), range | Essential for 303-style acid, trap 808 bass, leads. [P31][P32][S13] |
| **Bitcrush / sample-rate reduction** | Deliberate aliasing/quantization grit | bit depth, rate reduction, mix | Creative lo-fi effect; not a substitute for good anti-aliased sources. [design inference] |

#### 3.7 Stacking semantics—what "stackable filters/effects" must specify [design inference]

Different music systems handle stacking differently:

- **Sonic Pi** nests `with_fx` blocks; signal flows from the innermost block outward (inside→outside), and deep nesting costs resources; `reps:` can amortize one FX instance over repetitions. [P46]
- **Strudel** has a fixed, single-use effect pipeline for standard controls (multiple `.lpf()` calls override rather than chain), while `.FX(...)` allows explicit ordered chains of repeated effects such as `phaser → bpf → distort → room → delay → distort`; outer effects apply after the chain. [P47]
- **FAUST** treats DSP as block diagrams assembled by sequential (`:`), parallel (`,`), split, merge, and recursive (`~`) composition; parameters/widgets can be modulated; smoothing avoids clicks when changing controls. [P48]
- **Web Audio** is an audio routing graph of `AudioNode`s with `AudioParam` automation; native graphs support cycles only through `DelayNode`; it explicitly notes lack of introspection/serialization primitives in the core API. [P49]

**Therefore, the app's FX model should define:**

1. **Graph semantics:** ordered series chains, parallel branches, sends/returns, buses; per-voice vs per-layer vs bus placement.
2. **Explicit ordering and repetition:** allow the same effect type at multiple points; never silently override an earlier instance.
3. **Wet/dry and gain staging at each node:** automatic gain compensation or explicit input/output gain, metering, and optional auto-makeup; prevent clipping inside the graph.
4. **Tail and scheduling semantics:** FX tails across section boundaries/loops, freeze/flush on seek, latency compensation, deterministic state reset on render; seeded modulation.
5. **Automation of any parameter:** curves, LFOs, envelopes, macros, sidechain sources; smoothing/ramp to avoid clicks; deterministic offline behavior.
6. **Resource and stability guards:** polyphony/voice caps, denormal/NaN guards, instability detection for high-Q/high-feedback, oversampling limits, and deterministic offline vs real-time behavior where possible.
7. **Serialization and introspection:** every node/edge/parameter is file-serializable and inspectable by agents; render manifest reports chain order, gain reduction, and latency.

A good default UX metaphor is "modular pedalboard/graph with named macros": players see `filter → drive → chorus → delay → reverb`, while agents see the underlying typed graph. Macros (`brightness`, `grit`, `space`, `width`, `motion`, `weight`) map to multiple parameters while remaining inspectable and overridable.

**Modular stacking also covers control routing:** audio-rate versus control-rate modulators, envelope/LFO sources, velocity/key-tracking, macros, feedback loops (with mandatory delay and stability guards), and parallel branches such as multiband distortion or parallel compression. Treating sources, modulators, and processors as nodes in one serializable graph lets agents inspect and rewire timbre without special-case code. [P48][P49]; **[design inference]**

---

### 4. Mixing and mastering basics for an agent

#### 4.1 Gain staging and headroom

- **Keep sane nominal levels through the chain.** Sound on Sound's gain-staging guidance recommends leaving generous headroom and feeding plugins at levels they expect; it gives example starting points of roughly −12 to −18 dBFS peaks on individual channels and matching plug-in input/output levels when bypassing. It also warns that 32/64-bit floating-point internal headroom does not make hot levels harmless: analog-modeled/nonlinear processors can behave badly when overdriven, and fixed-threshold processors depend on input level. [S7]
- **Digital output is different.** Internal float mixing may not clip, but the final output to hardware and encoders must stay below full scale; true-peak ceilings exist for a reason. [P18][P21][P23]
- **Practice [design inference]:** give every track/bus/node an explicit input trim and output gain; display peak and short-term loudness; normalize generator outputs to a consistent reference (e.g., RMS/peak target) before mixing; never rely on hidden normalization.

#### 4.2 Loudness measurement, targets, and safe listening

**Measurement standard (ITU-R BS.1770-5, 11/2023).** The loudness algorithm uses K-frequency weighting, per-channel mean-square calculation, channel-weighted summation (surround channels weighted higher; LFE excluded), and 400 ms blocks with 75% overlap, gated by an absolute threshold of −70 LKFS and a relative threshold of −10 dB relative to the level measured after the first gate. It also specifies true-peak measurement (oversampled) to estimate inter-sample peaks. [P18]

**Broadcast (EBU R 128 v5, 11/2023).** Target Programme Loudness −23.0 LUFS; tolerance ±0.2 LU in QC and ±1 LU where exact normalization is impractical (e.g., live); maximum True Peak Level −1 dBTP during production (measurement tolerance ±0.3 dB for 20 kHz-limited signals); loudness range is a supplementary descriptor. [P19] EBU Tech 3342 defines LRA from 3 s sliding loudness windows (≥10 Hz sampling), absolute gate −70 LUFS, relative gate −20 LU, and the difference between the 10th and 95th percentiles; it is a macroscopic loudness-variation descriptor, not crest factor. [P20]

**Streaming distribution (AES TD1008.1.21-9, 2021).** Recommended distribution loudness: **−16 LUFS** for track-normalized music (+0.2 LU upper tolerance), **−14 LUFS** for album-loudest-track normalization (e.g., on-demand services), and **−18 LUFS** for speech/assorted content; maximum true peak **−1 dBTP at the codec input** of lossy-encoded streams. [P21]

**Spotify (official artist documentation).** Spotify says it normalizes playback to **−14 dB LUFS** using the ITU 1770 standard, for compressed and lossless playback; tracks/albums can receive positive or negative gain compensation. For mastering, Spotify recommends targeting **−14 dB integrated LUFS**, keeping true peak **below −1 dBTP**, and if the master is louder than −14 LUFS, keeping true peak **below −2 dBTP** to avoid extra distortion in lossy encoding. Positive gain is headroom-limited (e.g., a −20 LUFS track with −5 dBFS true peak is lifted only to −16 LUFS); Premium listeners can choose Loud (−11), Normal (−14), or Quiet (−19), with a limiter on the Loud setting. Spotify also notes that the web player and some third-party devices do not apply loudness normalization. [P22]

**Apple (official docs reviewed).** Apple's Digital Masters source profile requires 24-bit delivery and approved sample rates (44.1, 48, 88.2, 96, 176.4, 192 kHz) for the badge. [P23] No Apple-published numeric stereo LUFS target was found in the reviewed materials; the widely repeated "Apple Music ≈ −16 LUFS" figure comes from secondary measurement/analysis, not an Apple specification. [S16][P23]

**Safe listening.** ITU-T H.870 (03/2022) specifies safe-listening device/system requirements: track exposure time and estimate sound level against a weekly sound allowance—Mode 1 (adult) 1.6 Pa²h per 7 days, derived from 80 dBA for 40 h/week; Mode 2 (more conservative) 0.51 Pa²h per 7 days, derived from 75 dBA for 40 h/week—and provide health communication. [P24] **[design inference]** Integrate a listening-exposure meter and monitor-gain cap/warning into long playback sessions; keep a safety limiter on the physical output path and tell the user when it engages.

**Target profiles [design inference]:** do not hard-code one loudness target. Offer named export profiles such as `streaming_spotify` (≈−14 integrated, TP < −1 or < −2 dBTP when louder than −14), `streaming_aes` (≈−16 track-normalized, TP ≤ −1 dBTP), `broadcast_ebu` (−23 LUFS, TP ≤ −1 dBTP), `apple_digital_masters` (24-bit/approved rate; loudness left to artistic choice, measured and reported), and `preserve_artistic` (measure only, no normalization). Every render manifest should report integrated LUFS, true peak, sample peak, LRA, short-term loudness min/max, and peak-to-loudness ratio (PLR).

#### 4.3 Frequency balance and masking

- **Perceptual baselines.** ISO 226:2023 specifies normal equal-loudness contours for pure continuous tones in a frontal free field, 20 Hz–12.5 kHz, based on otologically normal listeners aged 18–25. [P17] It is a reminder that perceived low/high balance changes with playback level and that bass needs far more energy at low SPL; it is not a mixing target for complex music. **[design inference]** Level-match comparisons and avoid mixing at wildly varying monitor levels.
- **Useful measurements, not rules:** per-band energy (e.g., octave or third-octave bands), spectral centroid, rolloff, flatness, and contrast can summarize brightness/balance and are available in standard MIR tooling. [P55] **[design inference]** Compare a mix to itself across sections or to a user-supplied target curve/reference descriptor rather than enforcing "kick at 60 Hz, vocal at 3 kHz" folklore.
- **Arrangement is frequency planning.** Sparse arrangements make each element louder and clearer; Native Instruments notes that trap's minimal instrumentation makes each element sound larger. [S12] Give sub/bass, low-mid, mid, presence, and air distinct roles; high-pass non-bass sources; use sidechain or arrangement alternation between kick and bass instead of stacking both constantly. [S13][P56]
- **EQ as corrective + tonal shaping [design inference]:** gentle broad moves for balance; narrow cuts for resonances/masking; dynamic EQ/ducking for frequency-specific conflicts; always level-match A/B and check phase when boosting.

#### 4.4 Stereo width and mono compatibility

- **Mid/Side math.** Mid (`M`) is the sum (`L+R`) and Side (`S`) is the difference (`L−R`); in mono, Side cancels and only Mid survives. Increasing Side relative to Mid widens the image; pushing S above M can create an "outside the speakers" unstable image and mono/phase problems. [S8] M/S EQ can widen or narrow specific frequency ranges. [S8]
- **Low end and mono.** **[design inference, practitioner heuristic]** Keep sub and strong bass centered/mono and check the mono fold-down; stereo detune/chorus on bass can cancel or lose energy in mono. This is not an absolute law (some styles intentionally widen low-mid "bass" layers), so make it a warning/check rather than a prohibition.
- **Checks to report:** L/R correlation per band, mono fold-down level change (`L+R` vs stereo loudness/energy), mono spectrum change, side/mid energy ratio, and worst-case narrow-band cancellation. [S8][design inference]
- **Stereo tools:** pan (constant-power), M/S width, stereo chorus/delay, double-tracking via detuned/delayed copies, reverb width; each should have a mono-compatibility warning and level-matched bypass. [P44][S8]

#### 4.5 Dynamics processing: compression, limiting, sidechain

- **Compressor model.** Threshold, ratio, knee, attack, release, makeup gain, detector (peak/RMS), feed-forward/feedback topology, and sidechain filter/EQ. Giannoulis et al. survey designs and recommend feed-forward, log-domain detector placement after the gain computer for stable, predictable behavior with smooth envelope behavior. [P25]
- **Musical uses [design inference]:** control peaks, glue buses, shape attack/sustain, increase density, or create rhythmic pumping. A fast attack clamps down quickly on the transient (compressing the attack); a slow attack lets the transient through and compresses the body; release should be musical/tempo-aware.
- **Sidechain/ducking.** With sidechaining, the external source is only a trigger for compression, not audible in the output; sidechain EQ can filter what triggers compression (e.g., low-pass to isolate a kick from a drum bus), and automatic makeup is unavailable with external sidechain in Ableton Live. [P56] Common uses: duck bass/pads from kick, duck voiceovers from music, create pumping in dance music. [P56] Pattern-level ducking also exists (e.g., Strudel's `duck` controls the volume of an orbit). [P47]
- **Bus compression [design inference]:** use for cohesion ("glue"), usually conservative gain reduction, slow-ish attack, tempo-related release; verify by level-matched A/B; avoid stacking multiple compressors that sum to heavy pumping.
- **Limiting:** last-stage peak control; use lookahead/true-peak-aware limiter for target ceilings; pushing a limiter into heavy gain reduction trades transients and dynamics for loudness, which streaming normalization may negate. [P19][P22][P27][P28]
- **Evidence is not one-sided.** Croghan et al. found a small amount of compression was preferred in an unequalized condition, but the highest compression levels were generally detrimental to quality whether loudness was equalized or varied. [P26] Hjortkjær and Walther-Hansen, testing original vs higher-compression remasters on 15-second clips, found no evidence of preference or perceived-depth differences and noted listeners were less sensitive to compression than commonly believed; their commentary acknowledges 15-second stimuli, accompanying remaster processing, and untested fatigue effects. [P27] Deruty and Tardieu found loudness-war-era processing reduced peak salience and "naturalness" while macrodynamics remained largely untouched. [P28] **Design implication:** do not encode "compression = bad" or "loud = good"; evaluate on full sections, level-matched, with genre-appropriate expectations, and expose gain reduction/PLR/LRA in the audition sheet.

#### 4.6 Reverb and delay as space

- **Algorithmic reverb:** pre-delay, early reflections, diffusion/all-pass network, feedback delay tank with damping, decay time, modulation, stereo width, wet/dry. Dattorro's plate reverb is a compact reference design (input bandwidth filter → four diffusers → cross-coupled tank with modulated delays → multi-tap output); FreeVerb exposes simple `mix`, `room`, `damp` parameters. [P44][P45]
- **Sends vs inserts:** use sends so dry signal stays present and multiple sources share one coherent space; high-pass/lower-cut the reverb return so low end stays tight; automate send/decay/filter for transitions. [design inference]
- **Delay:** tempo-synced times (e.g., 1/8, dotted 1/8, 1/4), feedback, damping, ping-pong, and modulation; long feedback with filtering creates dub-style tails; watch mono compatibility and masking. [design inference]
- **Chorus/ensemble:** modulated short delays create width/motion; good for pads/strings, risky on bass/kick. [P44][S5]

#### 4.7 Arrangement density, automation, and mix moves

- **Density as a first-class arrangement axis [design inference]:** active layers, events per bar, spectral flux/onset density, register spread, loudness/LRA, and spectral centroid. Arrange by adding/removing layers and changing register/filter/rhythm density; OMT's boundary cues (instrumentation/volume changes, fills, register lifts) and house production's section mutes support this. [P2][S21]
- **Automation should be data, not hidden UI gestures.** Every continuous parameter can accept curves/LFOs/envelopes/macros/sidechain; Web Audio defines scheduled `AudioParam` automation; FAUST emphasizes smoothing UI/control changes to avoid clicks; Sonic Pi supports sliding FX/synth options while running. [P49][P48][P46]
- **Mix moves to make programmable [design inference]:** section-level volume rides, filter sweeps into drops, reverb/delay send throws, bus mute/unmute, sidechain depth automation, stereo-width automation, macro morphs (e.g., `energy 0→1` controlling layer gains, filter cutoff, send levels), and transition FX triggered by section boundaries.
- **Mixing assistant behavior [design inference]:** diagnose issues (e.g., "mono fold-down loses 4.2 dB at 80–160 Hz", "kick and bass overlap 65% of beats in 60–100 Hz", "true peak +0.8 dBTP after limiter", "LRA 2 LU over 64 bars — little macro contrast", "hat pattern has 0 velocity variance and sits 2 dB too high vs snare") → propose at most 1–3 concrete, reversible edits with expected effect → render A/B level-matched → accept/reject. Never silently rewrite the user's mix.

### 5. Generative and algorithmic composition systems

#### 5.1 Historical anchors

- **Serialism / twelve-tone.** Twelve-tone composition orders all twelve pitch classes in a row and derives 48 forms via transposition (T), inversion (I), retrograde (R), and retrograde inversion (RI). OMT notes that "serialism" is broader than twelve-tone technique: it can order pitches, durations, dynamics, or other elements. [P6] **[design inference]** A serial/sieve card can generate a row/matrix or Xenakis-style sieves and map them to pitch, duration, accent, or timbre with editable constraints.
- **Stochastic music and sieves.** Xenakis's *Formalized Music* (rev. 1992) collects work on free stochastic music, Markovian stochastic music, musical strategy, sieves, and dynamic stochastic synthesis. [P67] These are early examples of algorithmic composition treating distributions, constraints, and synthesis as compositional material.
- **Generative music as a system.** Brian Eno's 1996 talk describes generative music in terms of setting a system or set of rules in motion to create music; his 1996 *Generative Music 1* was released as rule-based software on a floppy disk, with each play potentially different. [P66] **[design inference]** An agent-first app can make "generative" pieces first-class: a piece file plus generator seeds/constraints can render an authorized range of realizations, with each rendered instance logged.

#### 5.2 Technique map

| Technique | Mechanism | Best use in this app | Limitations / controls |
|---|---|---|---|
| **First-order / variable-order Markov** | Next symbol sampled from transition probabilities conditioned on 1..n previous symbols | Melodic/riff continuation; style imitation; chord/rhythm successors | Low order wanders; high order memorizes/rehashes corpus and is expensive; needs constraints/soft priors and seeds. [P57][P64][P65] |
| **Constraint programming / CSP** | Declare variables, domains, hard constraints; propagate/solve/optimize | Voice-leading and harmonization, rhythm grid validity, register/range rules, patch parameter constraints | Solves well-defined puzzles, not taste; "nice/interesting melodies" remain unsolved [P61]; use hard constraints + soft costs + user choice |
| **L-systems / grammars** | Parallel string rewriting; symbols interpreted as events/gestures | Recursive ornament, self-similar rhythm/contour, motif family trees, structural branching | Raw output can be mechanical; need musical mapping and phrase-level constraints [P58] |
| **Cellular automata** | Local update rule on a cell grid; read rows/slices as events | Evolving rhythmic gates, contour fields, polyrhythmic layers, slow textural mutation | Simple rules produce boring or chaotic output; aesthetic reduction/dressing needed [P59][P60] |
| **Evolutionary / genetic** | Population of candidates, mutation/crossover, fitness selection | Searching motif variations, drum patterns, patch parameters against structured metrics + human ratings | Fitness is the hard part; audio-only fitness is costly; preserve diversity/archive. [P62] |
| **Serial / sieve / permutation** | Orderings, modular filters, interval/ratio sets | Artificial scales, rhythmic sieves, serialized parameters, modern/experimental textures | Can lack tonal pull; combine with contour/rhythm/register shaping. [P6][P67] |
| **Neural / latent models** | Learned distributions over symbolic events or raw audio | Optional suggestion layer: style completion, latent blending, texture/audio references | Data-hungry, opaque, stochastic/hard to edit deterministically; raw-audio models don't expose note-level intent; unsuitable as the editing substrate. [P68][P69][P70] |
| **Interactive/improvisation agents** | Analyze incoming performance/control stream; generate style-consistent or contrasting responses under a protocol | Rehearsal partner, call-and-response, trading, comping, live generative installation | Latency, timing, and role negotiation matter; Voyager is a multi-stream "player" environment, Continuator defines continuation/collaboration protocols. [P63][P64] |

**Neural contrast in more detail.** MusicVAE learns a hierarchical latent space for musical scores and presents it as a "palette" for blending/exploring musical ideas. [P69] Music Transformer motivates its long-term structure by music's self-reference across motifs, phrases, and sections. [P68] Jukebox generates raw audio with singing via a multi-scale VQ-VAE and autoregressive Transformers, showing what end-to-end audio generation can do—and how far it sits from editable, deterministic note-level control. [P70] **[design inference]** Neural features should be optional, offline-or-explicit-service, and always return editable proposals/provenance rather than a final opaque audio file.

#### 5.3 Agent-native iteration patterns [design inference, grounded in cited sources]

1. **"Change one thing" iteration.** Define an operation `vary(target, axis, magnitude, seed)` that changes exactly one axis (e.g., swing, snare ghost density, pad cutoff, bass glide, reverb send, motif tail). Return base and variant renders, a human-readable diff of the symbolic change, and a metric delta. This makes A/B comparison interpretable and reversible. Reproducibility guidance: record parameters/seeds, avoid manual manipulation steps, version-control scripts/data, and archive intermediate results. [P54]
2. **Deterministic variation sets.** Every piece has a root seed and named sub-seeds (`seed: "verse-drums"`). Randomized choices derive from a hash of `(seed, event_id, choice_index)`, not from global PRNG call order, so inserting a note earlier does not scramble later variations. Sonic Pi documents `use_random_seed` resetting a random stream to get the same 16 notes and exploring new melodies by changing one seed; Strudel's time-addressed randomness (per companion research) is another model. [P46]
3. **Parameter sweeps.** Sweep one or two musical parameters (e.g., filter cutoff × decay, swing × ghost-note probability) over a grid of values; render previews + metric table; store as a "study" artifact. **[design inference]** Good for sound design and for finding groove sweet spots (cf. medium syncopation evidence [P14]).
4. **Stems, sections, and A/B.** Render loop, sections, full mix, and stems; audition solo/mute combinations; level-match comparisons; null-test variant minus base (for deterministic effects). Report both objective metrics and a short human-readable summary. [P18][P25][P55]
5. **Self-testing pieces.** A piece can carry assertions such as: render duration/bars; integrated loudness/true peak limits for a target profile; no clipping/NaN/DC; section presence ("drop at bar 33 adds bass + kick + lead"); motif recurrence count; onset-grid error; mono fold-down loss; stem peak headroom; no runaway FX feedback; LRA/dynamic-contrast ranges. Tests run in CI/agent loops on every change. **[design inference]** This turns taste into a mix of explicit invariants, heuristic lint warnings, metrics, and human audition—not a claim that tests can judge beauty.
6. **Style-aware linter, not a correctness police.** Lint profiles: `strict_species`, `common_practice`, `pop_tonal`, `modal`, `jazz`, `free`, `drum_programming`, `mix_target`. Warnings cite the rule and location; auto-fixes are suggestions. Style rules are culturally situated tendencies, not universal laws. [P7]
7. **Preview daemon + offline parity.** A long-lived local process keeps the project/engine loaded for low-latency preview and quick incremental renders; offline renderer produces canonical audio/manifests. **[design inference]** Run both through the same engine/code path and test that preview and offline renders match (or document allowable real-time differences).
8. **Agent audition sheet.** Agents cannot reliably judge audio by listening; give them structured evidence plus optional audio files for humans. Include warnings and concrete suggestions, not just raw numbers.

---

### 6. What makes music pleasant—quick literature pointers

- **Expectation and prediction.** Huron's ITPRA theory argues that emotional responses to music arise from multiple expectation systems: imagination (vicarious preview), tension (pre-outcome arousal/attention), prediction (reward for accurate prediction / warning for error), reaction (fast protective response), and appraisal (slower evaluation of outcomes). [P12][P16] The practical implication is that pleasure is tied to *managed expectation*—predictable enough to track, uncertain enough to matter—not simply to novelty or consonance. **[design inference]**
- **Reward and anticipation are dissociable.** Salimpoor et al. found endogenous dopamine release in the striatum at peak emotional arousal to music; fMRI showed caudate involvement more during anticipation and nucleus accumbens more during peak experience. [P13] This supports building both anticipation (build-up, withheld resolution, repeated hook) and arrival (drop, climax, cadence). **[design inference]**
- **Complexity/familiarity inverted-U.** Chmiel and Schubert reviewed 57 music-preference studies on collative variables (especially familiarity and complexity): 50 (87.7%) were compatible with an overarching (segmented) inverted-U model, 5 mixed, 2 incompatible; 15 of the 50 were strictly inverted-U. They caution that Berlyne's psychobiological arousal theory has scientific inconsistencies while the preference pattern still explains much data. [P15]
- **Syncopation and groove.** Witek et al. varied syncopation in funk drum breaks and found an inverted-U relationship with wanting to move and pleasure, peaking at medium syncopation; entropy was a poor predictor, and enjoyment of dancing moderated ratings. [P14] **Conflict/caveat:** Senn et al. (2024) tested 40 idiomatic popular-music drum patterns with 179 participants using a perceived-complexity measure independent of syncopation and did not confirm the inverted-U: complexity had no significant effect on urge to move. The authors discuss metric clarity and rhythmic interest as separate routes to groove. [P73] This does not erase the syncopation findings; it means "medium syncopation" is a useful default hypothesis, not a guarantee.
- **Repetition and variation.** Musical form and self-reference operate across timescales from motives to phrases to sections. [P1][P2][P68] Empirical aesthetics suggests familiarity/exposure and complexity jointly shape preference (inverted-U; [P15]); music-theory and generative-music practice use repetition with controlled variation as a core technique (motivic development, section returns, turnarounds). [P1][P2]
- **Sound itself matters.** Timbre, spectral balance, loudness, and spatial impression influence evaluation; equal-loudness contours explain why low/high balance changes with level [P17], and loudness normalization removes the "just make it louder" advantage on platforms that normalize [P22]. Evidence on compression's perceptual cost is mixed (§4.5), so judge at matched loudness and on complete musical passages. [P26][P27]

**Pleasantness design heuristics [design inference, not laws]:** clear pulse and backbeat; one or two stable anchor patterns; controlled deviations (ghost notes, an extra syncopation, one timbral lift); phrase-level tension and release; contrast in register/timbre/density at section boundaries; hooks that repeat with small variations; resolution timed to a downbeat or cadence; avoid constant maximal brightness/loudness/complexity. Individual taste, culture, familiarity, and context dominate—validate with humans rather than optimizing a single metric.

---

### 7. Standards and prior art relevant to agent-native features

- **Symbolic/file interop.** Standard MIDI Files carry note/tempo/tick data at a lower level than a DAW project; MusicXML 4.0 is an open interchange format for digital sheet music supported by a large application ecosystem; OSC 1.0 is a message-based protocol for control/communication among computers, synths, and multimedia devices, with time-tagged bundles; DAWproject 1.0 is an open ZIP+XML project-exchange format (beats and seconds, audio/notes/automation/plug-in state) supported by several DAWs, aiming to preserve project structure beyond MIDI. [P50][P51][P52][P53] Web Audio is a W3C Recommendation defining an audio routing graph and AudioParam automation, while explicitly noting lack of introspection/serialization primitives. [P49]
- **Reproducibility.** Sandve et al.'s ten rules include tracking how results were produced, avoiding manual manipulation, archiving exact program versions, version-controlling scripts, recording intermediate results in standard formats, and noting random seeds for analyses involving randomness. [P54] These map directly to project files, render manifests, seed logs, and deterministic operation provenance.
- **MIR/audition tooling.** librosa documents spectral features (centroid, bandwidth, band energies, flatness, rolloff, chroma, MFCC), onset-strength/onset detection, tempo estimation/autocorrelation/tempogram, and beat tracking via dynamic programming; its docs warn onset envelopes are soft evidence and detectors require peak-picking heuristics. [P55] **[design inference]** Audition metrics should therefore be treated as diagnostic signals with uncertainty, not absolute truth; preserve raw traces and allow thresholds to be configured.
- **Companion local research.** `agent-tooling-prior-art.md` in this directory surveys agent-facing music tooling/MCP servers; `strudel-pattern-engine.md`, `strudel-audio-engine.md`, and `strudel-docs-ecosystem.md` analyze Strudel's pure pattern model, per-event audio graph, and docs. This file focuses on musical craft, sound-design recipes, and music-specific features; it does not re-derive their tooling findings.

## Conflicts

1. **Loudness targets are not universal.** Spotify's −14 LUFS is a *playback normalization* target and also its recommended mastering target, with special true-peak guidance for louder masters; AES TD1008 recommends −16 LUFS for track-normalized music and −14 LUFS for album-loudest-track music; EBU R 128 targets −23 LUFS for broadcast; Apple's reviewed docs specify bit depth/sample rate but no numeric stereo LUFS target. A single hard-coded "master to −14 LUFS" rule would be wrong for several destinations. [P18][P19][P21][P22][P23][S16]
2. **"Apple Music = −16 LUFS" is folklore unless Apple changes its docs.** Secondary analyses report that Apple's public loudness guidance contains no numeric stereo LUFS target and that −16 is derived from third-party measurement; we found no Apple-published number in the pages reviewed. Treat −16 as a reported/measured value, not a published specification. [P23][S16]
3. **Dynamic-range compression evidence is mixed.** Croghan et al. found high compression generally detrimental to quality and small compression sometimes preferred; Hjortkjær and Walther-Hansen found no preference/depth difference for higher-compression remasters (15-second clips, confounded remaster processing, no fatigue test); Deruty and Tardieu found loudness-war processing reduced peak salience/"naturalness" while macrodynamics stayed largely intact. "Never compress" and "compress to win loudness" are both unsupported as blanket rules. [P26][P27][P28]
4. **Classic drum-machine circuits differ from simple textbook recipes.** The TR-808 bass drum is not literally a pitch-swept sine plus click; it is a pinged bridged-T resonator (~49.5–56 Hz) with a brief attack frequency lift, feedback decay, and pitch-sigh leakage. The pitch-swept sine is a useful stylized model, not circuit truth. [P29][S1]
5. **TR-808/909 snare tuning is not one fixed pair.** Service-manual "typical" values, revised component values, and measured units disagree (e.g., 808 low/high networks around 238/476 Hz typical vs ~173/336 Hz revised; 909 cited around 180/330 Hz). Treat pitch pairs as ranges and tune by ear/style. [S2][S19]
6. **TR-909 cymbals/hats are sampled, not synthesized.** Official Roland history says the 909's hi-hats, ride, and crash were 6-bit digital samples of acoustic cymbals, while kick/snare/clap/toms were analog. A strict sample-free app can only make synthesized "909-style" metallic/noise approximations; "authentic 909" and "sample-free" conflict for those voices. [P71]
7. **Amen-break transcriptions disagree.** Secondary grid analyses differ on kick/snare placements, ghost notes, bar-3/4 displacements, and even tempo (~136 vs ~140 BPM); the original is a four-bar live performance with microtiming. Use "amen-style" as a breakbeat grammar/skeleton, not a supposed canonical grid. [P46][S15]
8. **The "medium syncopation is optimal" finding is not universal.** Witek et al. found an inverted-U for syncopation and pleasure/wanting to move in funk breaks, but Senn et al. (2024) did not confirm an inverted-U for perceived complexity of 40 idiomatic drum patterns: complexity had no significant effect on urge to move, and the authors discuss metric clarity vs rhythmic interest as separate routes. Complexity/familiarity preference is broadly compatible with an inverted-U across many studies, but not in every study or stimulus type. [P14][P15][P73]
9. **"Music theory rules" conflict across styles.** Strict species counterpoint forbids parallels and prescribes preparation/resolution of dissonances; modal/pop/blues practice uses parallel fifths, unresolved sevenths, modal shuttles, and groove-based repetition. OMT explicitly frames these as style-dependent rules/tendencies. A single "correct music" linter would be musically wrong; use selectable profiles with explanations. [P4][P5][P7][P8]
10. **Generative methods trade off differently.** Markov chains are simple/real-time but wander or memorize; CSP solves harmonization but not taste; L-systems/CA give structure but need musical mapping; evolutionary methods depend on fitness quality; neural methods scale with data but are opaque and hard to edit. No method dominates for all tasks. [P57][P58][P59][P61][P62][P65][P68][P70]
11. **"Stackable FX" means different things in different systems.** Strudel's standard effect controls are fixed-order and single-use, while its `.FX(...)` chains are ordered and repeatable; Sonic Pi nests blocks inside-out; FAUST composes block diagrams; Web Audio uses a graph. The app must choose and document its own semantics rather than assuming a universal "stack." [P46][P47][P48][P49]
12. **Width helps stereo and can hurt mono.** Side-heavy mixes sound wider but lose level/tone in mono; low-end stereo is often discouraged, yet some genres deliberately widen bass layers. Report mono fold-down and band-specific correlation rather than enforcing a universal "bass must be mono" rule. [S8][S13]
13. **Genre/tempo labels are fuzzy and overlapping.** Trap is cited at 130–200 BPM (or ~70–85 felt half-time); house ~120–128; DnB ~168–178; broken beat ~120–130. These are practitioner ranges, not definitions; style recipes should be editable descriptors, not classifiers. [S9][S10][S11][S12][S14]

## Not found

- **No primary standard for club/EDM form** ("intro/build/drop/breakdown/outro"). OMT covers pop/classical forms and functions but not the genre-specific "drop" as a formal category. The EDM form vocabulary here is a design synthesis from practitioner conventions and general form principles, not a cited standard. [P2]
- **No uniquely correct sample-free "909 hi-hat" or canonical "amen break" grid.** 909 cymbal/hat voices were sampled in hardware, and secondary Amen transcriptions conflict. No primary listening study comparing sample-free synthesized versions against originals was found.
- **No primary research source for concrete riser/downlifter/FX recipes.** Those recipes are built from documented filter/noise/modulation primitives and marked as design starting points.
- **No Apple-published numeric stereo LUFS target** found in the official pages reviewed; secondary measurement/analysis reports ≈−16 LUFS, which remains unverified.
- **No standard or peer-reviewed specification for a "music theory linter"** or for the agent-native features proposed here (audition sheets, self-testing pieces, change-one-thing workflow). These are design proposals; their educational/creative efficacy is untested in this research.
- **No direct inspection of every original manual/paper.** Some IEEE/AES/Springer/ACM works were read via abstracts, author preprints, or official summaries; the ITU BS.1770-5 PDF download failed during this session, so its algorithm summary relies on ITU metadata/search excerpts and should be verified against the official PDF. Roland 808/909 service-manual details were partly read through quotations in secondary sources, not the original scanned notes.
- **No listening tests, benchmarks, or implementation measurements.** No claims are made here about CPU cost, latency, synthesis quality, or agent task success; effort ratings are qualitative.
- **Thin coverage of non-Western music theory.** Rhythm coverage includes Euclidean/tresillo/clave-adjacent ideas, but maqam, raga, gamelan, and many African/Caribbean/Asian formal systems were not researched here. A production app needs broader cultural and theoretical coverage than this pass provides.

## Design implications (feature ideas prioritized)

> All items below are **[design inference] product proposals**, not findings. Effort is relative complexity only—**S** = small/self-contained, **M** = one subsystem plus tests, **L** = cross-cutting, algorithmically hard, or multi-subsystem. These are not time estimates.

### Prioritized feature list

| Tier | ID | Feature | Why it matters for this app | Effort intuition |
|---|---|---|---|---|
| **P0** | F1 | **Project-as-files + deterministic render manifest** | The working surface for agents: versioned JSON/TOML/text files for project, score, motifs, patches, FX chains, mix, tests, plus a render manifest (engine/schema version, seeds, source hashes, target profile, audio hashes, metrics). Human-readable diffs and reproducible renders are prerequisites for every other feature. [P54] | **L** (sliceable; start with one canonical project format) |
| **P0** | F2 | **Core Music IR + pure operation algebra** | Time/tempo/swing map, notes/percussion events, sections, motifs+provenance, harmony/progressions, patches, FX graph, automation, seeds. Pure transforms/generators/analysers/renderers with stable IDs; enables safe composition, dry-run diffs, undo, and agent reasoning at musical level. [P1][P6][P47][P54] | **M** |
| **P0** | F3 | **Deterministic audio graph with explicit ordered stackable FX + gain/safety rails** | Owner requirement. Series/parallel chains, repeated filter/FX types, sends/returns, per-voice vs bus placement, explicit order/override semantics, parameter smoothing, tail/latency handling, NaN/clip/instability guards, per-node gain, final true-peak limiter and monitor safety. [P46][P47][P48][P49][P25] | **L** |
| **P0** | F4 | **Preview daemon + offline renderer + structured "audition sheets"** | Agents need fast preview and trustworthy offline results; structured audition (integrated LUFS, true peak, LRA, short-term range, PLR, mono fold-down, band energies, centroid, onset-grid error, stem balance, warnings) lets them "hear" numerically and target fixes. Audio files remain for human listening. [P18][P19][P20][P21][P55] | **M** |
| **P0** | F5 | **Core sample-free kit + rhythm toolkit** | Ships the musical vocabulary: kick/snare/hat/clap/tom/rim/shaker/cowbell patches (with starting recipes §2), subtractive + FM + Karplus-Strong voice templates, and rhythm ops (Euclidean, rotation, swing, probability, ratchets, flam, choke, microtiming, polymeter). Without good defaults, agents produce generic beeps. [P11][P29][P30][P35][P37][P43][P44] | **M** |
| **P0** | F6 | **Validators: style-aware theory linter + render invariants + golden tests** | Catch musically embarrassing or technically broken output before a human sees it: voice-leading/range/cadence checks per style profile, rhythm-grid sanity, missing layers, clipping/NaN/DC, loudness/true-peak target violations, runaway FX feedback, excessive silence, determinism checks. Warnings with locations and suggested fixes, not just pass/fail. [P4][P7][P8][P18][P54] | **M** |
| **P1** | F7 | **Arrangement planner + tension/energy arc + transition bundles** | Most agent music fails at form: loops repeat without development. Provide section templates (AABA, verse–chorus, club forms, 12-bar variants), layer activity/density curves, harmony/motif assignment, and boundary bundles (fill + riser + filter open + register lift + layer add). Planner proposes; user/agent edits plan then realizes. Same material can be re-planned as club/radio/ambient/short versions. [P1][P2][P12][P16][S21] | **M** |
| **P1** | F8 | **"Change one thing" seeded variation generator + diff + A/B** | Makes iteration legible and fast: choose one axis (rhythm, motif, harmony, patch, FX, mix), magnitude, and seed; return symbolic diff, base/variant renders, metric delta, and optional trial set (e.g., 8 variations); optionally store pairwise preference ratings to guide future suggestions. Prevents wholesale random rewrites. [P46][P54] | **S–M** |
| **P1** | F9 | **Motif library + development autopilot** | Capture hooks from any layer; automatically catalogue transformations and recurrences; suggest sequences, inversions, augmentations, fragments, call-and-response placements at section boundaries. Helps agents write recognizable pieces instead of endless new material. [P1][P6][P68] | **M** |
| **P1** | F10 | **Style recipes / reference-style prompts without samples** | Natural-language or tag prompts ("deep house", "half-time trap", "broken beat", "acid line", "ambient pad") compile to explicit, editable parameter recipes (tempo/swing ranges, rhythm weights, patch archetypes, arrangement tendencies, mix profile) with provenance and "the recipe is a starting point" framing. Supports blending two style recipes by weights. Optional reference-track analysis (tempo, onset density, loudness, spectral balance) could derive descriptors without copying audio, but must stay clearly separate from sample-free output. [S9][S10][S11][S12][S14][P55] | **M** |
| **P1** | F11 | **Patch bank as files + text-to-patch + patch auditor** | Patches are reusable musical assets: human-readable name/tags/description/parameter metadata/starting recipes/macros/preview MIDI; `text-to-patch` searches/combines primitives or translates descriptions into candidate graphs; auditor checks ranges, instability, aliasing risk, missing gain staging, and polyphony cost. [P35][P36][P37][P39][P45] | **M** |
| **P1** | F12 | **Macro morphs + score-level sidechain/automation library** | Musical "tension" or "energy" is multi-parameter. Macros map one control to many targets; reusable automation shapes (riser, filter open, duck-from-kick, fade, send throw, width sweep) attach to sections/events and stay editable/inspectable. [P49][P48][P56] | **S–M** |
| **P1** | F13 | **Automated mixing assistant ("Mix Doctor") + level-matched A/B + mono check** | Diagnoses masking/sub overlap, headroom/true-peak, mono fold-down, band imbalance, excessive compression/limited LRA, stem balance; proposes 1–3 reversible edits with explanations and expected effect; renders level-matched A/B; includes translation simulations (mono, high-passed small-speaker check, sub-heavy check) and stem-balance diagnostics; never silently overwrites. [P18][P21][P25][P26][P27][P55][S8] | **M–L** |
| **P1** | F14 | **Stems, null tests, and version compare** | Render any bus/voice/section as stems; solo/mute/compare; null-test deterministic processing (variant − base); compare loudness/band/onset metrics across versions. Essential for isolating what changed and for debugging mix/arrangement. [P18][P54][P55] | **S–M** |
| **P1** | F15 | **Score-to-audio trace + "what sounds here?" inspector** | Every event/automation/FX node has an ID and sample-accurate trace in the render manifest; query "what is sounding at bar 12 beat 3?", "which FX processed this hit?", "where did this peak come from?", "which score event generated this onset?". Foundation for targeted fixes, visualizers, and live preview. (Design inference; builds on F2/F4.) | **M** |
| **P1** | F16 | **Self-testing pieces** | Project/piece-local assertions + golden renders for musical intent: sections exist, layers enter/exit, motif recurs, target loudness/peak, mono fold-down loss, onset-grid alignment, no clipping/feedback blow-up, deterministic re-render. Makes agent edits verifiable and catches regressions. [P54][P18][P55] | **S–M** |
| **P1** | F17 | **Interop: WAV stems, MIDI, MusicXML, DAWproject, OSC** | Avoid lock-in and connect to human DAWs/notation/controllers: MIDI + MusicXML for notes/notation, DAWproject for project/timeline/automation exchange, OSC for control, WAV for delivery. Preserve provenance on import; lossy mappings should be reported. [P49][P50][P51][P52][P53] | **M–L** (incremental; MIDI/WAV first) |
| **P1** | F18 | **Hearing-safety + accessibility baseline** | Long agent/human sessions at high monitor gain are a real risk. Listening-exposure meter/warnings (H.870-style sound allowance), default monitor gain cap, visible limiter engagement, keyboard-first operation, screen-reader labels, reduced-motion visuals, configurable safe volume. [P24] | **S–M** |
| **P2** | F19 | **Generative cards: constrained Markov, L-systems, CA, evolutionary, serial/sieve** | Adds surprise and stylistic range within the score model. Each card declares inputs, constraints, seed, preview count, and writes editable candidates. Start with constrained Markov + Euclidean/probability + L-system ornament; add CA/evolutionary/serial later. [P57][P58][P59][P60][P62][P67] | **M–L** |
| **P2** | F20 | **Rehearsal partner / improvisation protocols** | Structured musical dialogue: question/answer, continue, comp, trade 4s, interrupt, background. Works over symbolic timeline/render loop first (asynchronous rehearsal), later live input/OSC/MIDI. Inspired by Voyager's independent streams and Continuator's protocols. [P63][P64] | **L** |
| **P2** | F21 | **Collaboration and semantic versioning** | Files in git plus semantic diff/merge for notes, motifs, patches, FX chains, automation, comments anchored to bars/events, proposals/branches, conflict review with audio/preview. Extends reproducibility into human+agent teamwork. [P54][P53] | **L** |
| **P2** | F22 | **Visualizers and ear-training views tied to event IDs** | Synchronized piano-roll, groove grid, harmony map, tension/density curves, spectrum/spectrogram, stereo vectorscope, loudness history, and A/B overlay. Click a visual anomaly to jump to the score event; click an event to hear/solo it. [P55]; design inference. | **M** |
| **P2** | F23 | **Physical-modeling expansion pack** | Sample-free acoustic-ish instruments beyond drums: Karplus-Strong plucks/harps/muted strings; modal resonators for mallets/bells/toms; noise-excited resonators for claps; simple wind/brass models. Broadens palette without samples. [P37][P43][P42] | **M** |
| **P2** | F24 | **Live generative mode / installation** | "Same piece, new realization": a saved rule/seed system renders continuously evolving realizations while logging each seed/parameter state; reproducible snapshot of any moment. Echoes Eno's generative-music concept in a file/agent-native form. [P66] | **M–L** |

### Illustrative structured audition sheet [design inference; schema not validated]

Agents cannot hear audio, and raw numbers without context are easy to misread. A compact, render-scoped summary with explicit targets and warnings makes iteration concrete. Fields below are illustrative, not a standard:

```json
{
  "render_id": "sha256:…",
  "range": { "bars": [17, 32], "name": "drop" },
  "target": "streaming_spotify",
  "engine_version": "…",
  "seeds": { "root": 1234 },
  "levels": {
    "integrated_lufs": -14.2,
    "true_peak_dbtp": -1.4,
    "sample_peak_dbfs": -1.6,
    "lra_lu": 5.2,
    "short_term_lufs": { "min": -18.0, "max": -12.8 },
    "plr_db": 12.8
  },
  "stereo": {
    "mono_fold_loss_db": 0.7,
    "lr_correlation": 0.41,
    "side_mid_energy_db": -6.5
  },
  "spectrum": {
    "band_energy_db": { "sub": -9.1, "bass": -3.2, "low_mid": -5.8, "mid": -7.4, "presence": -10.2, "air": -14.5 },
    "spectral_centroid_hz": 1840
  },
  "rhythm": {
    "expected_onsets": 128,
    "detected_onsets": 124,
    "mean_abs_grid_error_ms": 6.3,
    "swing_ratio": 0.58
  },
  "integrity": {
    "clipped_samples": 0,
    "nan_or_inf": false,
    "dc_offset": 0.0002,
    "runaway_feedback": false
  },
  "stems": {
    "kick": { "peak_dbfs": -6.0, "integrated_lufs": -19.4 },
    "bass": { "peak_dbfs": -7.2, "integrated_lufs": -18.8 },
    "pad":  { "peak_dbfs": -11.0, "integrated_lufs": -25.1 }
  },
  "assertions": { "no_clipping": true, "loudness_in_target": true, "drop_has_bass": true },
  "warnings": [
    { "code": "mono_loss_notice", "severity": "info", "where": "pad bus 300–800 Hz", "message": "Mono fold-down loses 0.7 dB; within tolerance." }
  ]
}
```

The sheet is evidence for decisions, not a score of beauty; thresholds and severities should be profile-specific and validated with human listening.

### Recommended first vertical slice [design inference]

Build the smallest loop that lets an agent make, hear (structurally and via audio), inspect, and revise a piece:

1. **One canonical project layout** (score + motifs + patches + FX graph + mix + tests + seeds) with schema validation. (F1/F2)
2. **Headless offline renderer** producing audio, stems, a render manifest, and score-to-audio trace; deterministic with recorded seeds and engine version. (F3/F4/F15)
3. **A small sample-free kit and three synths**: kick/snare/closed+open hat/clap; subtractive voice; FM voice; Karplus-Strong pluck; plus 4 FX primitives (filter, drive, tempo delay, algorithmic reverb) and a compressor/sidechain. (F3/F5)
4. **A small craft operation set**: Euclidean/step rhythm + swing + probability/ratchet/choke; motif transforms (transpose, invert, retrograde, augment/diminish, fragment, sequence, displace); progression/schema + voice-leading solver; section repeat/thin/intensify; vary-one-thing. (F2/F8)
5. **Four agent endpoints/tools**: `render(range, target, stems?)`; `audition(render_id)`; `validate(project)`; `vary(target, axis, magnitude, seed)`. Each returns typed results + warnings + next-action hints.
6. **Self-test fixture** ("agent smoke piece"): 16–32 bars with intro/groove/variation/drop; asserts loudness/peak/headroom, mono fold-down, section layers, motif recurrence, onset alignment, and deterministic re-render. (F6/F16)

This slice tests the core hypothesis—*agents can iterate on music through files + fast renders + structured feedback*—before investing in planners, generators, collaboration, or visual polish.

### Anti-features to avoid [design inference]

- **Audio-only or opaque binary state** that agents cannot diff, query, or repair.
- **Global unseeded randomness** or PRNG-order-dependent variation that makes renders irreproducible.
- **A single hard-coded loudness target** or hidden master limiter that always squashes to "loud."
- **Fixed single-use effect slots** that silently override earlier filters, or FX chains whose order/latency/tails are unspecified.
- **One universal theory linter** that treats strict common-practice rules as laws for every genre.
- **Generators that bypass the score** (opaque audio blobs or locked presets) or silent auto-mixing that overwrites user decisions.
- **Agent-facing "success" based only on render completion**, with no musical, loudness, mono, or structural checks.
- **Sample-library shortcuts** (relying on recorded breaks, cymbal samples, impulse responses) that violate the sample-free premise; if any generated wavetables/IRs are later allowed, define that boundary explicitly.

## Open questions

1. **Platform and engine boundary.** Native language/framework, audio backend, real-time preview architecture, and whether a single engine can serve real-time and deterministic offline rendering identically. What level of bit-exact reproducibility is required across machines, OSes, CPUs, and sample rates?
2. **Determinism definition.** Should "same project + seed + engine version" guarantee identical samples? If not, what is the contract: identical symbolic events, identical feature metrics within tolerance, or identical audio on a reference platform? How are engine/plugin/oscillator-algorithm version changes recorded and migrated?
3. **Sample-free boundary.** Are procedurally generated wavetables, generated impulse responses, or physical models allowed? Is "basic waveforms/noise" restricted to sine/triangle/saw/square/pulse/white/pink noise (plus envelopes/filters/FM/modulation), or are modal/additive/Karplus-Strong primitives in scope? Are emulations of named classic machines acceptable if clearly named "-style"?
4. **Taste and style scope.** Which genres/forms must launch recipes cover? How opinionated should defaults be? How are non-Western rhythms/scales/forms represented without tokenizing them into "world" presets? Who curates and tests style recipes?
5. **Rule enforcement vs creative freedom.** Should the music-theory linter ever block a render, or always warn? Which invariant violations are hard errors (clipping, NaN, runaway feedback) versus style warnings (parallel fifths, unresolved leading tones, density)?
6. **Agent audition thresholds.** What numeric thresholds (true peak, LUFS tolerance, LRA contrast, mono fold-down loss, onset-grid error, stem balance) should be hard/soft warnings by default? How should thresholds vary by genre/target? How do we avoid agents "teaching to the metric" (e.g., maximizing loudness or syncopation score)?
7. **Evaluation of agent features.** How will the team measure whether structured audition sheets, self-testing pieces, style recipes, and "change one thing" actually improve musical output or agent productivity? What human listening protocol and inter-rater method will be used?
8. **File format and interop priority.** Custom JSON/text IR versus building on MusicXML/MIDI/DAWproject or a DAWproject-compatible subset; what must round-trip losslessly? How should notation (MusicXML) vs sequencer timing (ticks, swing, microtiming, glides, probability) coexist?
9. **Variation/seed semantics.** Event-addressed hashing vs stream PRNG vs explicit per-op seeds; how do inserts/deletes/reorders preserve unaffected random choices? How are variations stored (deltas, seeds, full snapshots) and garbage-collected?
10. **Real-time vs file-first workflows.** Is live preview a core requirement for launch, or can rendering be near-real-time offline? What latency is acceptable for audition/preview, and must live preview and offline renders match exactly? (Companion research on Strudel/agent tooling suggests preview daemons and quick renders are highly valuable, but no user testing was done here.)
11. **Safety and loudness defaults.** What monitor-gain cap, limiter, and exposure-warning defaults are appropriate? Should export profiles always include a true-peak-safe master, even when measuring "preserve artistic" renders?
12. **Ownership/provenance of style and classic-machine recipes.** How should "amen-style", "808-style", "909-style", and genre tags be labeled and licensed? What attribution/provenance metadata should recipe/patch files carry?
13. **Collaboration model.** Is multi-agent collaboration local-first through files/git, live through a shared daemon, or both? What merge semantics are needed for interdependent score/patch/FX data, and who resolves conflicts?

## References

### Primary, standards-body, peer-reviewed, and official documentation

- **[P1]** Peterson, J. "Foundational Concepts for Phrase-Level Forms." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/foundational-concepts/> (accessed 2026-12-27).
- **[P2]** Hughes, B., & Lavengood, M. "Introduction to Form in Popular Music." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/intro-to-form-in-popular-music/> (accessed 2026-12-27).
- **[P3]** Peterson, J. "Introduction to Harmony, Cadences, and Phrase Endings." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/intro-to-harmony/> (accessed 2026-12-27).
- **[P4]** Gotham, M., & Shaffer, K. "First-Species Counterpoint." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/first-species-counterpoint/> (accessed 2026-12-27).
- **[P5]** Lavengood, M. "Modal Schemas." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/modal-schemas/> (accessed 2026-12-27).
- **[P6]** Gotham, M., & Moseley, B. "Basics of Twelve-Tone Theory." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/basics-of-twelve-tone-theory/> (accessed 2026-12-27).
- **[P7]** "Style and tendency." *Open Music Theory* (legacy edition, openmusictheory.github.io). <https://openmusictheory.github.io/tendency.html> (accessed 2026-12-27).
- **[P8]** "Tendency tones and functional harmonic dissonances." *Open Music Theory* (legacy edition, openmusictheory.github.io). <https://openmusictheory.github.io/tendencyTonesFunctionalDissonances.html> (accessed 2026-12-27).
- **[P9]** Hughes, B., Lavengood, M., & Shaffer, K. "Rhythm and Meter in Pop Music." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/rhythm-and-meter-in-pop-music/> (accessed 2026-12-27).
- **[P10]** Hughes, B., & Shaffer, K. "Classical Schemas (in a Pop Context)." *Open Music Theory* (Fall 2023). <https://viva.pressbooks.pub/openmusictheory/chapter/classical-schemas/> (accessed 2026-12-27).
- **[P11]** Toussaint, G. T. (2005). "The Euclidean Algorithm Generates Traditional Musical Rhythms." *Proceedings of BRIDGES: Mathematical Connections in Art, Music and Science*, Banff, pp. 47–56. <https://archive.bridgesmathart.org/2005/bridges2005-47.html>; author PDF: <https://cgm.cs.mcgill.ca/~godfried/publications/banff.pdf> (accessed 2026-12-27).
- **[P12]** Huron, D. (2006). *Sweet Anticipation: Music and the Psychology of Expectation*. MIT Press. <https://mitpress.mit.edu/9780262083454/sweet-anticipation/> (accessed 2026-12-27).
- **[P13]** Salimpoor, V. N., Benovoy, M., Larcher, K., Dagher, A., & Zatorre, R. J. (2011). "Anatomically distinct dopamine release during anticipation and experience of peak emotion to music." *Nature Neuroscience* 14: 257–262. <https://www.nature.com/articles/nn.2726> (accessed 2026-12-27).
- **[P14]** Witek, M. A. G., Clarke, E. F., Wallentin, M., Kringelbach, M. L., & Vuust, P. (2014). "Syncopation, Body-Movement and Pleasure in Groove Music." *PLOS ONE* 9(4): e94446. <https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0094446> (accessed 2026-12-27).
- **[P15]** Chmiel, A., & Schubert, E. (2017). "Back to the inverted-U for music preference: A review of the literature." *Psychology of Music* 45(6): 886–909. <https://doi.org/10.1177/0305735617697507> (accessed 2026-12-27).
- **[P16]** Huron, D. (2020). "Psychological Anticipation: The ITPRA Theory." *Journal of Consciousness Studies* 27(3–4): 185–202. <https://theisticscience.com/papers/tree/PredictivePsych/Huron-JSC2020.pdf> (accessed 2026-12-27).
- **[P17]** ISO 226:2023. *Acoustics — Normal equal-loudness-level contours* (Edition 3, 2023-03). <https://www.iso.org/standard/83117.html> (accessed 2026-12-27).
- **[P18]** ITU-R BS.1770-5 (11/2023). *Algorithms to measure audio programme loudness and true-peak audio level*. <https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en> (accessed 2026-12-27; PDF download failed in session; verify against official text).
- **[P19]** EBU R 128 v5 (November 2023). *Loudness normalisation and permitted maximum level of audio signals*. <https://tech.ebu.ch/publications/r128>; PDF: <https://tech.ebu.ch/docs/r/r128.pdf> (accessed 2026-12-27).
- **[P20]** EBU Tech 3342 v4 (November 2023). *Loudness Range: A measure to supplement EBU R 128 loudness normalisation*. <https://tech.ebu.ch/publications/tech3342>; PDF: <https://tech.ebu.ch/files/live/sites/tech/files/shared/tech/tech3342v4_0.pdf> (accessed 2026-12-27).
- **[P21]** AES Technical Council (2021). *AES TD1008.1.21-9: Recommendations for Loudness of Internet Audio Streaming and On-Demand Distribution*. <https://aes.org/community/technical-council/technical-document-aestd1008> (accessed 2026-12-27).
- **[P22]** Spotify for Artists. "Loudness normalization on Spotify." <https://support.spotify.com/us/artists/article/loudness-normalization/> (accessed 2026-12-27).
- **[P23]** Apple. "Apple Digital Masters Source Profile" and "Apple Digital Masters." <https://help.apple.com/itc/videoaudioassetguide/en.lproj/itc229ed12b2.html>; <https://www.apple.com/apple-music/apple-digital-masters/> (accessed 2026-12-27).
- **[P24]** ITU-T H.870 (03/2022). *Guidelines for safe listening devices/systems*. <https://www.itu.int/rec/T-REC-H.870/en> (accessed 2026-12-27).
- **[P25]** Giannoulis, D., Massberg, M., & Reiss, J. D. (2012). "Digital Dynamic Range Compressor Design—A Tutorial and Analysis." *Journal of the Audio Engineering Society* 60(6): 399–408. <https://joshreiss.github.io/documents/2012/GiannoulisMassbergReiss-dynamicrangecompression-JAES2012.pdf> (accessed 2026-12-27).
- **[P26]** Croghan, N. B. H., Arehart, K. H., & Kates, J. M. (2012). "Quality and loudness judgments for music subjected to compression limiting." *Journal of the Acoustical Society of America* 132(2): 1177–1188. <https://doi.org/10.1121/1.4730881> (abstract via PubMed, accessed 2026-12-27).
- **[P27]** Hjortkjær, J., & Walther-Hansen, M. (2014). "Perceptual Effects of Dynamic Range Compression in Popular Music Recordings." *Journal of the Audio Engineering Society* 62(1/2): 37–41. <https://aes.org/publications/elibrary/elibrary-page/?id=17084> (accessed 2026-12-27).
- **[P28]** Deruty, E., & Tardieu, D. (2014). "About Dynamic Processing in Mainstream Music." *Journal of the Audio Engineering Society* 62(1/2): 42–55. <https://doi.org/10.17743/jaes.2014.0001> (accessed 2026-12-27).
- **[P29]** Werner, K. J., Abel, J. S., & Smith, J. O. III (2014). "A Physically-Informed, Circuit-Bendable, Digital Model of the Roland TR-808 Bass Drum Circuit." *Proceedings of DAFx-14*, Erlangen, pp. 159–166. <https://www.dafx.de/paper-archive/2014/dafx14_kurt_james_werner_a_physically_informed%2C_ci.pdf> (accessed 2026-12-27).
- **[P30]** Werner, K. J., Abel, J. S., & Smith, J. O. III (2014). "The TR-808 Cymbal: a Physically-Informed, Circuit-Bendable, Digital Model." *Proceedings of ICMC/SMC 2014*, Athens, pp. 1453–1460. <https://ccrma.stanford.edu/papers/tr-808-cymbal-physically-informed-circuit-bendable-digital-model> (accessed 2026-12-27).
- **[P31]** Roland Corporation (1982). *Computer Controlled Bass Line TB-303 Owner's Manual*. <https://static.roland.com/assets/media/pdf/TB-303_OM.pdf> (accessed 2026-12-27).
- **[P32]** Roland. *TB-303 Software Bass Line Owner's Manual* (Roland Cloud). <https://www.rolandcloud.com/getmedia/b3e2da28-1951-467e-bd79-7aae34481570/TB-303-Manual-E.pdf> (accessed 2026-12-27).
- **[P33]** Roland Articles (2025-03-03). "Beyond Acid: Pushing the TB-303 into New Sonic Territory." <https://articles.roland.com/beyond-acid-pushing-the-tb-303-into-new-sonic-territory> (accessed 2026-12-27).
- **[P34]** Roland Corporation. *JP-8000 Owner's Manual* (Super Saw description; DETUNE and MIX controls) and JP-8000 product page. <https://static.roland.com/assets/media/pdf/JP-8000_OM.pdf>; <https://www.roland.com/us/products/jp-8000> (accessed 2026-12-27).
- **[P35]** Chowning, J. M. (1973). "The Synthesis of Complex Audio Spectra by Means of Frequency Modulation." *Journal of the Audio Engineering Society* 21(7): 526–534. Digital version: <https://ccrma.stanford.edu/sites/default/files/user/jc/fm_synthesis_paper.pdf> (accessed 2026-12-27).
- **[P36]** YamahaSynth (2020-10-07). "FM 101, Part Five: Expanding Your Sound" (E.PIANO 1 reconstruction); Yamaha DX7 Owner's Manual. <https://yamahasynth.com/learn/synth-programming/fm-101-part-five-expanding-your-sound/>; <https://data.yamaha.com/files/download/other_assets/5/320805/DX7E2.pdf> (accessed 2026-12-27).
- **[P37]** Karplus, K., & Strong, A. (1983). "Digital Synthesis of Plucked-String and Drum Timbres." *Computer Music Journal* 7(2): 43–55. <https://users.soe.ucsc.edu/~karplus/papers/digitar.pdf> (accessed 2026-12-27).
- **[P38]** Stilson, T., & Smith, J. O. (1996). "Analyzing the Moog VCF with Considerations for Digital Implementation." *Proceedings of ICMC 1996*, Hong Kong. <https://ccrma.stanford.edu/~stilti/papers/moogvcf.pdf> (accessed 2026-12-27).
- **[P39]** Välimäki, V., & Huovilainen, A. (2006). "Oscillator and Filter Algorithms for Virtual Analog Synthesis." *Computer Music Journal* 30(2): 19–31. <https://doi.org/10.1162/comj.2006.30.2.19> (accessed 2026-12-27).
- **[P40]** Bristow-Johnson, R. "Cookbook formulae for audio equalizer biquad filter coefficients." W3C-hosted adaptation. <https://webaudio.github.io/Audio-EQ-Cookbook/audio-eq-cookbook.html> (accessed 2026-12-27).
- **[P41]** Dattorro, J. (1997). "Effect Design, Part 1: Reverberator and Other Filters." *Journal of the Audio Engineering Society* 45(9): 660–684. <https://ccrma.stanford.edu/~dattorro/EffectDesignPart1.pdf> (accessed 2026-12-27).
- **[P42]** Clark, J. (2003). "Chapter 5. Percussion Synthesis." *Nord Modular Book*. <https://cim.mcgill.ca/~clark/nordmodularbook/nm_percussion.html> (accessed 2026-12-27).
- **[P43]** Jylhä, A., & Erkut, C. (2007). "Synthesis of Hand Clapping Sounds." *IEEE Transactions on Audio, Speech, and Language Processing* 15(3): 1021–1029. <https://ieeexplore.ieee.org/document/4100694/>; companion DAFx-08 paper: <https://www.dafx.de/paper-archive/2008/papers/dafx08_52.pdf> (accessed 2026-12-27).
- **[P44]** McAlpine, K. (1983). "The Synclap." *Electronics & Music Maker*, September 1983. <https://www.muzines.co.uk/articles/the-synclap/6177> (accessed 2026-12-27).
- **[P45]** SuperCollider documentation: "Env" and "FreeVerb." <https://doc.sccode.org/Classes/Env.html>; <https://doc.sccode.org/Classes/FreeVerb.html> (accessed 2026-12-27).
- **[P46]** Aaron, S., et al. *Sonic Pi Tutorial* (sections 2 Synths, 6 FX, A.1 tips/random seeds, A.19 Subtractive Synthesis). <https://sonic-pi.net/tutorial.html>; <https://sonic-pi.net/tutorial-02.html>; <https://sonic-pi.net/tutorial-06.html>; <https://sonic-pi.net/tutorial-a.html> (accessed 2026-12-27).
- **[P47]** Strudel documentation: "Audio effects," "Time Modifiers," "Pattern Effects," "Mini Notation," and "Reference." <https://strudel.cc/learn/effects>; <https://strudel.cc/learn/time-modifiers>; <https://strudel.cc/workshop/pattern-effects>; <https://strudel.cc/learn/mini-notation>; <https://strudel.cc/reference> (accessed 2026-12-27).
- **[P48]** GRAME. *Faust Documentation*: "Faust Syntax" and "Overview of the Faust Universe." <https://faustdoc.grame.fr/manual/syntax/>; <https://faustdoc.grame.fr/manual/overview/> (accessed 2026-12-27).
- **[P49]** W3C (2021-06-17). *Web Audio API*, W3C Recommendation. <https://www.w3.org/TR/webaudio-1.0/> (accessed 2026-12-27).
- **[P50]** MIDI Association. *Standard MIDI Files Specification* (RP-001 v1.0, 1996-01-04). <https://midi.org/standard-midi-files-specification> (accessed 2026-12-27; spec download requires membership/login).
- **[P51]** W3C Music Notation Community Group (2021-06-01). *MusicXML Version 4.0*, Final Community Group Report. <https://www.w3.org/2021/06/musicxml40/> (accessed 2026-12-27).
- **[P52]** Wright, M. (2002-03-26). *OpenSoundControl Specification 1.0*. <https://opensoundcontrol.stanford.edu/spec-1_0.html> (accessed 2026-12-27).
- **[P53]** Bitwig & PreSonus. *DAWproject 1.0* specification. <https://github.com/bitwig/dawproject> (accessed 2026-12-27).
- **[P54]** Sandve, G. K., Nekrutenko, A., Taylor, J., & Hovig, E. (2013). "Ten Simple Rules for Reproducible Computational Research." *PLOS Computational Biology* 9(10): e1003285. <https://doi.org/10.1371/journal.pcbi.1003285> (accessed 2026-12-27).
- **[P55]** librosa developers. *librosa documentation* (1.1.0): Feature extraction, Onset detection, Rhythm analysis, `spectral_centroid`. <https://librosa.org/doc/latest/>; <https://librosa.org/doc/latest/auto_tutorials/01-intro/05-onsets.html>; <https://librosa.org/doc/latest/auto_tutorials/01-intro/06-rhythm.html>; <https://librosa.org/doc/latest/api/generated/librosa.feature.spectral_centroid.html> (accessed 2026-12-27).
- **[P56]** Ableton. *Live 12 Reference Manual*, "30.9 Compressor / 30.9.1 Sidechain Parameters"; "Sidechain Compression: Part 2 – Common and Uncommon Uses" (2018-04-05). <https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/>; <https://www.ableton.com/en/blog/sidechain-compression-part-2-common-and-uncommon-uses> (accessed 2026-12-27).
- **[P57]** Ames, C. (1989). "The Markov Process as a Compositional Model: A Survey and Tutorial." *Leonardo* 22(2): 175–187. <https://doi.org/10.2307/1575226> (accessed 2026-12-27).
- **[P58]** Prusinkiewicz, P. (1986). "Score Generation with L-Systems." *Proceedings of ICMC 1986*, The Hague, pp. 455–457. <https://www.algorithmicbotany.org/papers/score.icmc86.html> (accessed 2026-12-27).
- **[P59]** Miranda, E. R. (1993). "Cellular Automata Music Composition: a bio-logical inspiration." *ISEA 1993*. <https://www.isea-symposium-archives.org/wp-content/uploads/2019/09/1993_Miranda_Cellular_Automata_Music_Composition.pdf> (accessed 2026-12-27).
- **[P60]** Wolfram, S. (2011-06-17). "Music, Mathematica, and the Computational Universe." *Wolfram Writings*; WolframTones, "How It Works." <https://writings.stephenwolfram.com/2011/06/music-mathematica-and-the-computational-universe>; <https://tones.wolfram.com/about/how-it-works> (accessed 2026-12-27).
- **[P61]** Pachet, F., & Roy, P. (2001). "Musical Harmonization with Constraints: A Survey." *Constraints* 6(1): 7–19. <https://doi.org/10.1023/A:1009897225381>; author PDF: <https://www.francoispachet.fr/wp-content/uploads/2021/01/pachet-01-Musical_Harmonization_with_Constraints.pdf> (accessed 2026-12-27).
- **[P62]** Biles, J. A. (1994). "GenJam: A Genetic Algorithm for Generating Jazz Solos." *Proceedings of ICMC 1994*, pp. 131–137. <https://quod.lib.umich.edu/i/icmc/bbp2372.1994.033> (accessed 2026-12-27).
- **[P63]** Lewis, G. E. (2000). "Too Many Notes: Computers, Complexity and Culture in Voyager." *Leonardo Music Journal* 10: 33–39. <https://doi.org/10.1162/096112100570585>; author PDF: <https://eamusic.dartmouth.edu/~larry/algoCompClass/readings/george%20lewis/lewis.too_many_notes.pdf> (accessed 2026-12-27).
- **[P64]** Pachet, F. (2003). "The Continuator: Musical Interaction With Style." *Journal of New Music Research* 32(3): 333–341. <https://doi.org/10.1076/jnmr.32.3.333.16861>; author PDF: <https://www.francoispachet.fr/wp-content/uploads/2021/01/pachet-03d.pdf> (accessed 2026-12-27).
- **[P65]** Fernández, J. D., & Vico, F. (2013). "AI Methods in Algorithmic Composition: A Comprehensive Survey." *Journal of Artificial Intelligence Research* 48: 513–582. <https://doi.org/10.1613/jair.3908> (accessed 2026-12-27).
- **[P66]** Eno, B. (1996-06-08). "Generative Music." Talk delivered at the Imagination Conference, San Francisco; transcript published in *In Motion Magazine* (1996-07-07). <https://www.inmotionmagazine.com/eno1.html> (accessed 2026-12-27).
- **[P67]** Xenakis, I. (1992). *Formalized Music: Thought and Mathematics in Composition* (rev. ed.). Stuyvesant, NY: Pendragon Press. <https://books.google.com/books/about/Formalized_Music.html?id=y6lL3I0vmMwC> (accessed 2026-12-27; contents/preface only reviewed).
- **[P68]** Huang, C.-Z. A., Vaswani, A., Uszkoreit, J., Shazeer, N., Simon, I., Hawthorne, C., Dai, A. M., Hoffman, M. D., Dinculescu, M., & Eck, D. (2018). "Music Transformer: Generating Music with Long-Term Structure." arXiv:1809.04281. <https://arxiv.org/abs/1809.04281> (accessed 2026-12-27).
- **[P69]** Roberts, A., Engel, J., Raffel, C., Hawthorne, C., & Eck, D. (2018). "A Hierarchical Latent Vector Model for Learning Long-Term Structure in Music." *Proceedings of ICML 2018*, PMLR 80: 4364–4373. <https://proceedings.mlr.press/v80/roberts18a.html> (accessed 2026-12-27).
- **[P70]** Dhariwal, P., Jun, H., Payne, C., Kim, J. W., Radford, A., & Sutskever, I. (2020). "Jukebox: A Generative Model for Music." arXiv:2005.00341. <https://arxiv.org/abs/2005.00341> (accessed 2026-12-27).
- **[P71]** Roland Articles. "Roland Engineering: Atsushi Hoshiai and the TR-909" (2020-09-05) and "Roland – TR-909 Software Rhythm Composer" product page. <https://articles.roland.com/atsushi-hoshiai-tr-909/>; <https://www.roland.com/global/products/rc_tr-909/> (accessed 2026-12-27).
- **[P72]** "The 3–2 Son Clave." *Music Theory for the 21st-Century Classroom* (University of Puget Sound). <https://musictheory.pugetsound.edu/mt21c/ThreeTwoClave.html> (accessed 2026-12-27).
- **[P73]** Senn, O., Hoesl, F., Bechtold, T. A., Kilchenmann, L., Jerjen, R., & Witek, M. (2024). "Null effect of perceived drum pattern complexity on the experience of groove." *PLOS ONE* 19(11): e0311877. <https://doi.org/10.1371/journal.pone.0311877> (accessed 2026-12-27).

### Secondary, practitioner, and independent analysis

- **[S1]** Reid, G. (2002-02). "Practical Bass Drum Synthesis." *Sound on Sound* (Synth Secrets). <https://www.soundonsound.com/techniques/practical-bass-drum-synthesis> (accessed 2026-12-27).
- **[S2]** Reid, G. (2002-04). "Practical Snare Drum Synthesis." *Sound on Sound* (Synth Secrets). <https://www.soundonsound.com/techniques/practical-snare-drum-synthesis> (accessed 2026-12-27).
- **[S3]** Reid, G. (2002-08). "Synthesizing Bells." *Sound on Sound* (Synth Secrets). <https://www.soundonsound.com/techniques/synthesizing-bells> (accessed 2026-12-27).
- **[S4]** Reid, G. (2000-04). "An Introduction To Frequency Modulation." *Sound on Sound* (Synth Secrets). <https://www.soundonsound.com/techniques/introduction-frequency-modulation> (accessed 2026-12-27).
- **[S5]** Reid, G. "Synthesizing Strings: PWM & String Sounds." *Sound on Sound* (Synth Secrets). <https://www.soundonsound.com/techniques/synthesizing-strings-pwm-string-sounds> (accessed 2026-12-27).
- **[S6]** *Sound on Sound*. "Creating & Using Synth Pad Sounds." <https://www.soundonsound.com/techniques/creating-using-synth-pad-sounds> (accessed 2026-12-27).
- **[S7]** Houghton, M. (2013-09). "Gain Staging In Your DAW Software." *Sound on Sound*. <https://www.soundonsound.com/techniques/gain-staging-your-daw-software> (accessed 2026-12-27).
- **[S8]** *Sound on Sound*. "Processing Stereo Audio Files" (Mid/Side, mono compatibility). <https://www.soundonsound.com/techniques/processing-stereo-audio-files> (accessed 2026-12-27).
- **[S9]** *Attack Magazine*. "Drum Programming: Stripped Deep House." Beat Dissected. <https://www.attackmagazine.com/technique/beat-dissected/deep-house-stripped-workout-beat-dissected/> (accessed 2026-12-27).
- **[S10]** *Attack Magazine*. "90s Jersey House." Beat Dissected. <https://www.attackmagazine.com/technique/beat-dissected/90s-jersey-garage-house/> (accessed 2026-12-27).
- **[S11]** *Attack Magazine*. "Drum Programming: Raw Drum & Bass." Beat Dissected. <https://www.attackmagazine.com/technique/beat-dissected/raw-drum-bass/> (accessed 2026-12-27).
- **[S12]** Cant, T. (2022-11-22). "How to make a trap beat." Native Instruments Blog. <https://www.native-instruments.com/blogs/blog/how-to-make-a-trap-beat> (accessed 2026-12-27).
- **[S13]** Douglas, A. (2021-09-01). "Creating 808-Style Basslines For Jungle, Trap And Footwork." *Attack Magazine*. <https://www.attackmagazine.com/technique/tutorials/creating-808-style-basslines-for-jungle-trap-and-footwork/> (accessed 2026-12-27).
- **[S14]** Sonaa. "Broken Beat: history, key tracks and production guide." <https://sonaa.ca/en/styles/breaks/broken-beat/>; MusicRadar (2020-11-18). "The beginner's guide to: broken beat." <https://www.musicradar.com/how-to/the-beginners-guide-to-broken-beat> (accessed 2026-12-27).
- **[S15]** Secondary Amen-break pattern transcriptions/analyses: Plastic, "The amen break pattern"; Beep Boop, "The Amen break: all four bars, step by step" (2026-10-10); SuperTime Ultra, "Amen Break drum pattern." <https://plastic.audio/drum-patterns/amen-break/>; <https://beatmaker.au/patterns/amen-break>; <https://supertimeultra.com/grooves/amen-break> (accessed 2026-12-27). Sources disagree in detail.
- **[S16]** Secondary analyses of Apple loudness guidance: Erasy, "LUFS for Spotify: Which Targets Are Real (2026)"; MUED, "LUFS Targets for Spotify, Apple Music & YouTube (2026)." <https://erasy.co/blog/lufs-for-spotify-and-streaming>; <https://mued.jp/learn/lufs-targets-streaming> (accessed 2026-12-27).
- **[S17]** *Attack Magazine* (2014-08-21). "FM Electric Piano." <https://www.attackmagazine.com/technique/tutorials/fm-electric-piano/> (accessed 2026-12-27).
- **[S18]** Network-909. "Hand Clap" (TR-909 hand-clap circuit description). <http://www.network-909.de/handclap.htm> (accessed 2026-12-27).
- **[S19]** Norgatronics (2021-11-10). "808 Snare – Mutations" and "SD 80'81 – Tuning Theory" (service-note values and measurements); Baratatronix (2024-05-29). "Simplified 808 Snare." <https://norgatronics.blogspot.com/2021/11/808-snare-mutations.html>; <https://norgatronics.blogspot.com/2021/11/sd-8081-tuning.html>; <https://www.baratatronix.com/cascadia/cascadia-simplified-808-snare> (accessed 2026-12-27).
- **[S20]** Whittle, R. (2018-10-10). "TR-909 sound mods – BD, SD, HH Tuning and HCP with external signal inputs for SD Snappy and HCP" (quotes/describes TR-909 hand-clap and noise circuitry). <https://www.firstpr.com.au/rwi/tr-909/TR-909-Sound-Mods.pdf> (accessed 2026-12-27).
- **[S21]** *Attack Magazine*. "80s-Style Chicago House." Beat Dissected. <https://www.attackmagazine.com/technique/beat-dissected/80s-style-chicago-house/> (accessed 2026-12-27).
- **[S22]** *Attack Magazine*. "Polished House." Beat Dissected. <https://www.attackmagazine.com/technique/beat-dissected/polished-house/> (accessed 2026-12-27).
- **[S23]** DNB Academy. "Drum and Bass Drum Patterns: 6 DnB Beats (Audio + MIDI)" (updated 2026-10-22). <https://app.dnbacademy.net/learn/drum-and-bass-drum-patterns> (accessed 2026-12-27; practitioner guide).




