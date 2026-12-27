# Symbolic Music Languages and Authoring Formats for an Agent-First, Native, Sample-Free Music Application

Date: 2026-12-27

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

## Answer

No evaluated language or format meets all of the product goals at once. The field splits into three established layers, plus newer integrated experiments, each optimized separately:

- **Pattern languages** (Strudel/TidalCycles) are the best fit for concise rhythm and generative pattern editing, but Strudel's Web Audio engine uses a **fixed-order effect chain per stage**: within one stage each effect is single-use and repeated effects override (for example `lpf → distort → lpf` in one stage is not expressible), though `.FX()` creates ordered repeatable stages and still provides no arbitrary parallel graph. Tidal delegates sound generation to SuperDirt/SuperCollider or external synths. Neither ships a full arrangement model.
- **DSP and timed-audio languages** (FAUST, ChucK, SuperCollider, Csound, and more recent Glicol, Kabelsalat, and Syntə) can express sample-free synthesis and arbitrary effect graphs or stacks. They are weak at song-level arrangement, and several are runtime- or GUI-coupled. FAUST has the best documented agent workflow: compiler as oracle, JSON/SVG inspection, offline probes, and an explicit "Using LLMs with Faust" guide that names common syntax traps.
- **Symbolic notation and interchange formats** (ABC, LilyPond, MusicXML, Standard MIDI Files) are renderer-independent score or event representations. They cannot express sample-free synthesis or effect stacks, and MusicXML/MIDI are verbose or binary. Their role is interoperability and export, not the primary authoring format.
- **Newer integrated experiments** matter. **niminal** is the closest existing prior art to the target product: one `.nml` file declares typed instruments, effects, buses, mini-notation patterns, clips, scenes, and arrangements; it renders offline to WAV and replays live sessions to identical samples. It is, however, explicitly alpha/beta with rapid change and little independent validation. Glicol, Kabelsalat, and Syntə demonstrate compact text graphs, single-sample feedback, and sample-free synthesis, but not complete arrangement workflows.

**Recommendation: choose option (d), a hybrid "pattern-first" DSL, with a canonical versioned JSON AST as the compiled interchange layer.** The authoring surface should combine:

1. **Concise pattern expressions** over rational bar/beat time, mini-notation, combinators, and explicit seeds.
2. **Named, typed instruments and effects** defined as ordered signal graphs or chains, with repeatable nodes, parallel sends, named buses, and explicit feedback delays. Repeated filters after distortion must be ordinary, not a special case.
3. **Explicit arrangement** through clips, scenes, sections, automation, and tempo/meter changes.
4. **One deterministic engine** shared by live playback and offline WAV rendering, with a compiled AST that supports static validation, semantic diffs, and round-tripping.

A Tidal-like pattern DSL alone (option a) is insufficient for arbitrary sound design and effect graphs. A purely imperative score language (option b) works but is verbose and makes timing/state bugs and sandboxing harder. A bare JSON/YAML AST (option c) is good as an intermediate representation or tool protocol, but poor as the main authoring surface for rhythm and generative structure.

## Evidence

### Scope and method

Primary documentation and source were reviewed on 2026-12-27. Strudel findings come from the local checkout at `/home/gec/Projects/Other/strudel`, commit `b65e402`; no Codeberg URL was fetched for Strudel. Ergonomics ratings below are **analyst judgment grounded in the cited syntax and documentation**, not measured token counts, benchmark scores, or user studies. "Ecosystem familiarity" is a qualitative proxy for likely training-data exposure and available examples, not a measurement. "Sample-free synthesis" means the language/runtime has built-in tone generation that does not require audio samples or a soundfont. "Arbitrary effect stacks" means ordered, repeatable processing can be expressed freely, not merely a fixed set of one-shot parameters.

### Capability matrix

| Candidate / authoring model | Sample-free synthesis | Arbitrary effect stacks and DSP graphs | Rhythm and arrangement | Determinism and offline rendering | Round-trip, renderer, and interop |
| --- | --- | --- | --- | --- | --- |
| **Strudel / Tidal** — pattern DSL embedded in JS / Haskell | **Strudel: yes** for built-in oscillators, noise, additive partials, FM; wavetables and default banks use samples. **Tidal: via backend** (SuperDirt synths or external OSC/MIDI synths). | **Strudel: no** in the default engine. Effects run in a fixed order and each effect is single-use within a stage; a second `lpf` in a stage overrides the first. Ordered repeatable stages exist via `.FX()`, but there is no arbitrary parallel graph. Experimental Csound and Kabelsalat integrations exist. **Tidal: docs say filters/effects are patternable** through its synth backend. | **Excellent** cycle/mini-notation and pattern combinators. Arrangement is limited to stacked pattern definitions; no built-in timeline or scenes. | Pattern queries are pure over time spans; random signals are deterministic from time and seed. Strudel can render WAV offline through browser `OfflineAudioContext`. No cross-browser bit-exactness promise. | Mini-notation/JS code is transpiled and evaluated to patterns, not preserved as a canonical score AST. Renderer: Web Audio/SuperDough (Strudel, AGPL) or external backend (Tidal). MIDI/OSC/SuperDirt packages; no MusicXML. |
| **Sonic Pi** — imperative live-coding Ruby DSL | **Yes.** 20+ built-in synths with ADSR envelopes; samples are optional. | **Yes for stacks:** nested `with_fx` blocks in any order, with mutable parameters; resource-heavy. **No raw arbitrary synth graph:** synths are a fixed library. | Explicit `sleep`, loops, `in_thread`/`live_loop`, `cue`/`sync`. Good for concurrent parts; no clips/scenes/arrangement abstraction. | Seeded randomness is deterministic and repeatable (default seed 0); time state is designed to survive reruns. Thread timing, shared mutable variables, and external I/O can diverge. No offline WAV/headless render path verified. | Evaluates Ruby directly; no lossless AST. Renderer: SuperSonic/SuperCollider-derived engine, desktop/web/plugin. MIDI, OSC, Link. |
| **SuperCollider** — general-purpose OO language plus audio server | **Yes.** `SynthDef` UGen graphs include oscillators, noise, filters, envelopes. | **Yes.** Arbitrary UGen graphs, buses, groups, synth nodes, feedback, and effect synths. | `Pbind` streams events to SynthDefs; polyphony and effects via buses. No high-level arrangement/clip model; patterns can become `Score` objects. | NRT `Score.recordNRT` renders WAV faster than real time; live mode is asynchronous over OSC. Random seeding and cross-platform bit-exactness were not verified. | Source → SynthDef bytecode/Score; no source round-trip. Renderer: `sclang` + `scsynth`/`supernova`. OSC/MIDI/HID; no MusicXML. |
| **Csound** — orchestra instruments plus numeric score in a `.csd` container | **Yes.** Oscillator, noise, physical-model, and spectral opcodes. | **Yes.** Arbitrary chains of opcodes, user-defined opcodes, buses, and feedback inside instruments. | Numeric score `i` statements, functions tables, sections via `s`, carry and relative start-time shorthand. No clips/scenes; score is event-oriented. | CLI is offline-render-first (`-o`, `--format=wav`); `seed` is an orchestra header statement. Bit-exactness across versions and platforms not verified. | `.csd` combines options/orchestra/score; score preprocessing produces a readable sorted score but not a source round-trip. Own engine. WAV and MIDI file I/O; many frontends. |
| **ChucK** — strongly timed, typed concurrent audio language | **Yes.** Built-in UGens including `SinOsc`, envelopes, filters, STK instruments; chugins extend them. | **Yes.** `foo => bar` chains, dynamic connect/disconnect, feedback, any UGen graph; no fixed effect slots. | Native `time`/`dur`/`now`, explicit time advancement, `spork` shreds, sample-synchronous concurrency. No score, clips, or arrangements. | Docs call timing and concurrency deterministic; `--silent` disables real-time audio while logical time still works, useful for file rendering. RNG seeding and bit-exact WAV output not verified. | Compiles to VM instructions; no source round-trip. Renderer: own VM, native and WebChucK. MIDI, OSC, HID. |
| **FAUST** — pure functional DSP block-diagram language compiling to multiple targets | **Yes.** Oscillators, filters, delays, physical models, etc. | **Yes.** Composition operators support arbitrary serial, parallel, split, merge, and recursive feedback graphs; polyphony and global effects via architectures. | **None built in.** Needs a host sequencer, MIDI/OSC controller, or score driver. | Signal function is deterministic for a given input/control trajectory. Offline probe/render tooling exists; output depends on compiled target and numeric precision. | Source → Box → Signal → FIR/target code. JSON metadata and SVG diagrams expose structure; no target-to-source round-trip. Many backends (C++, Rust, LLVM IR, WebAssembly, Cmajor). |
| **Pure Data** — graphical real-time dataflow environment with `.pd` text files | **Yes.** `osc~`, noise, filters, signal objects. | **Yes.** Dataflow graphs with feedback, abstractions, and externals. | No built-in sequencer or notion of musical time; sequencing is built from delays, metronomes, lists, and data structures. Batch use via disk-streaming objects and `-nogui`/`-send`. | DSP is block-based and deterministic for a fixed graph/input; GUI/real-time-centric. No first-class offline renderer found. Random seeding not verified. | Patch files store objects, arguments, pixel positions, and connections; old unofficial notes describe object-index-based `connect` records. Not a text-authoring DSL. Renderer: Pd/libpd. MIDI/OSC. |
| **Tone.js** — JavaScript library over Web Audio (not a language) | **Yes.** Oscillators, noise, and built-in synth classes. | **Yes.** Node `chain`/`connect`/`fan` allow arbitrary graphs, parallel branches, and feedback using Web Audio nodes. | `Transport`, `Part`, `Sequence`, and JS scheduling; no declarative score or arrangement format. | `Tone.Offline(callback, duration, channels, sampleRate)` renders through `OfflineAudioContext` and returns a buffer. User randomness and browser differences are not controlled. | No file format or AST; the JS program is the source. Browser/Web Audio runtime. Web MIDI. Best treated as an implementation substrate. |
| **Orca** — 2D esoteric sequencer on a character grid | **No.** README states it "is not a synthesizer" and sends MIDI/OSC/UDP to external instruments; some ports list a built-in `=` play operator. | **No.** No audio-processing graph. | Frame-based procedural sequencing: operators for clocks, Euclidean rhythm, variables, random values, and MIDI/OSC/UDP output. No note-duration/bar abstraction or arrangement model. | Deterministic frame stepping except the random operator; external targets vary. No audio rendering. | `.orca` grid is the program; edits are spatial. Universal external-event interop (MIDI/OSC/UDP), no synthesis semantics. |
| **ABC notation** — text music notation standard | **No.** | **No.** | Header fields plus body for pitches, durations, bars, repeats, chords, voices, parts, lyrics. `abc2midi` converts to SMF. | Symbolic notation is deterministic; playback depends on MIDI synth. No audio rendering. | Text score → MIDI via `abc2midi`; `midi2abc` is described as crude and sometimes hard to read. `abc2abc` reformats/transposes. Renderer-independent score. |
| **LilyPond** — text music engraving and programming language | **No.** | **No.** | Full staff notation: pitches, rhythms, tuplets, voices, contexts, repeats, dynamics, lyrics, parts. `\midi` block exports MIDI. | Deterministic engraving given a pinned version; MIDI output depends on GM instruments/MIDI player. No audio synthesis. | Text → PDF/PNG/MIDI; Scheme extension and programmatic generation. No official reverse MIDI-to-source path. Renderer-independent notation. |
| **MusicXML 4.0** — XML notation interchange | **No.** | **No.** | Full score/parts/measures/voices/notation; playback metadata via `<sound>`, MIDI instruments, tempo, dynamics, pedals. | XML data is exact; W3C Community Group report, not a W3C Standard. XSD validation is preferred and DTDs are deprecated in 4.0. Playback varies by app. | `score-partwise` and `score-timewise` stylesheets transform views; XSD validation. Not a native synthesis format. MIDI-compatible subset; no WAV. |
| **Standard MIDI Files (SMF)** — binary time-stamped MIDI event stream | **No.** | **No** beyond MIDI messages, CC, SysEx, and program changes. | Tracks, sequences, tempo, time signatures, markers; arrangement via tracks/markers. MIDI 2.0 Clip File uses UMP. | Event data is exact; playback and sound are renderer-dependent. No audio rendering. | Binary compact interchange, explicitly "not intended to replace the normal file format of any program." Not hand-editable or diffable. Universal MIDI tooling. |
| **Glicol** — Rust/WASM graph-oriented live-coding DSL | **Yes.** Built-in oscillators, noise, filters, delays, plate reverb, envelopes; samples optional. | **Yes for chains and referenced graph nodes** (`>>` chains, `~ref` modulation). Free graph cycles were not verified. | `seq`, `speed`, `choose`, patterns, an `arrange` node. Good pattern/graph blocks; no clips/scenes/arrangement model. | Random nodes exist; seeding and bit-exactness not verified. README lists offline WAV rendering through native N-API bindings. | Parser → graph with LCS-like live graph updates; no source pretty-printer found. Browser/WASM, native, VST, Bela. Pre-1.0 and explicitly experimental. |
| **Kabelsalat** — JavaScript-like chained DSL compiled to an audio graph | **Yes.** Sine, saw, pulse, triangle, noise, envelopes. | **Yes.** Chains, modules, multichannel expansion, single-sample feedback via lambdas, filters/distortion/delay. | `impulse`, `seq`, `clockdiv`; no score or arrangement abstraction. | `lcgnoise` has a reset input, but global determinism and offline WAV export were not verified. | Chain DSL is syntactic sugar for graph primitives; compiler targets JS in browser or C. AGPL. Browser-first, experimental CLI, graphviz. |
| **Syntə** — Go single-binary live DSP language | **Yes.** Chain of float-producing DSP operations; feedback allowed. | **Yes.** Low-level signal operations composed into patterns/abstractions. | No sequencing or note concept; rhythms are built from signal shapes and timebases. No arrangement model. | No determinism or offline render documentation found. | Dense atomic text listings; MIDI/OSC listed as future work as of June 2025. Own Go engine; no web/WASM port. |
| **niminal** — Rust engine plus integrated `.nml` language | **Yes.** Oscillators, noise, filters, envelopes, spectral/granular opcodes; samples optional. | **Yes.** Chained per-note instruments, persistent fx instances, buses/sends, sample feedback via `prev`, block feedback via `late`; graph cycles rejected by compiler. | Typed units/rates, mini-notation patterns, clips, scenes, arrangements, quantized live commands, `.nms` JSON scores. | `niminal render` produces WAV, stems, and bar/beat ranges; session `replay` reproduces identical samples when run with the same block size and control step. Per-note noise is identical every render; explicit `noise(seed:)`. | `.nml` source plus JSON-RPC engine API and `.nms` scores. Rust engine and WASM build; LSP diagnostics/hover. MIDI/OSC control. No source pretty-printer/round-trip verified. MIT. |
| **Alda** — text music composition language with REPL | **No currently.** Playback through General MIDI instruments; waveform synthesis is listed as planned. | **No.** | Markup-like notes, lengths, octaves, chords, voices, tempos, markers, per-instrument attributes. No generative pattern algebra. | Text score is deterministic; playback depends on MIDI synth. Offline WAV render not verified. | Text score → MIDI events; MusicXML export listed as planned. MIDI/GM renderer. |

### Agent-ergonomics matrix (judgment, not benchmark data)

| Candidate | Token efficiency | Syntax regularity and validation | Diff-friendliness | Ecosystem familiarity | Signature agent failure modes |
| --- | --- | --- | --- | --- | --- |
| **Strudel / Tidal** | **High** for rhythm and variation. | **Medium.** JS method chains are regular; mini-notation is compact but symbol-dense. No static validation; dynamic JS semantics. | **High** for small pattern/chain edits. | **High.** JS surface plus large Tidal/Strudel literature. | Repeating or reordering effects silently overrides; shared orbit state changes another pattern's reverb/delay; cycle alignment/tempo surprises; mini-notation quoting; sample-name dependence. |
| **Sonic Pi** | **Medium.** Readable but verbose for dense patterns. | **High** surface readability; dynamic Ruby and **unknown synth opts are silently ignored**. | **High** for local edits. | **High.** Long-running, well-documented teaching ecosystem. | Typos in option names produce no error; thread races/shared variables; sleep drift; duplicate named loops skipped; thread exceptions can fail quietly. |
| **SuperCollider** | **Medium to low** for a full piece. | **Low** authoring regularity: two processes, terse OO syntax, many `P*` classes, implicit Event defaults. Server-side errors are asynchronous. | **Medium.** | **Medium.** Large help system and academic community. | Server not booted / SynthDef missing (especially NRT); async errors detached from source; hidden Pbind defaults; bus/buffer/NRT resource mistakes; random seeding. |
| **Csound** | **High** per opcode, **low** per musical idea. | **Low.** Positional pfields, rate suffixes, overloaded opcode names, carry rules. Errors surface in multiple compiler/performance stages. | **Medium.** Lines are local, but positional fields and macro flow are brittle. | **Low to medium.** Large legacy corpus, little agent-oriented guidance. | Wrong pfield/rate, forgotten `endin`, carry shorthand changing notes, wrong version-specific opcode, valid-looking render with wrong audio. |
| **ChucK** | **High** for DSP, **medium** for scores. | **Medium.** Strong types help, but `=>` chucking and reversed assignments (`440 => s.freq`) are unlike mainstream code. | **Medium.** | **Low to medium.** | Backwards operator direction, shred lifetime (parent exit kills children), time/unit conversion, real-time setup instead of `--silent` file render, RNG seeding. |
| **FAUST** | **High.** Extremely compact DSP. | **Medium to high formally.** Compiler checks arity/routing, but point-free composition and feedback are subtle; some errors lack line numbers. | **Medium.** Edits to point-free expressions can ripple. | **Low to medium.** Official manual says LLMs have less Faust training data than Python/JS/C++. | Missing `stdfaust.lib`; invented functions/wrong arity; wrong `:`/`,`/`<:`/`:>`/`~`; off-by-one feedback (`~` is one sample); `-(x)` is not negation; compiles but clips, self-oscillates, denormalizes, or is silent. |
| **Pure Data** | **Low.** | **Low.** GUI-oriented netlist with pixel positions and object-index connections; runtime console errors. | **Low.** Inserting/removing an object can invalidate connection indices. | **Low** for `.pd` text; **medium** for Pd concepts. | Broken `connect` indices, DSP off, missing externals, no time/sequencer abstraction, visual layout assumptions. |
| **Tone.js** | **Low to medium.** Verbose JS setup. | **High** for TS/JS developers; compile-time types at best; audio graph errors still surface at runtime. | **High** as code. | **High.** Large JS/Web Audio ecosystem. | AudioContext autoplay/lifecycle, nodes not connected/disposed, Transport lookahead/timing, unseeded `Math.random`, browser differences. |
| **Orca** | **High glyph count, low clarity.** | **Low.** Esoteric 2D operator grid with neighbor coupling and base-36 values; little validation. | **Low.** Spatial edits can change neighbor inputs. | **Low.** | Editing a cell changes adjacent operators; frame units mistaken for beats; random operator; no sound engine; MIDI/OSC device setup. |
| **ABC** | **Very high** for monophonic melody. | **Medium to low.** Context-dependent octave and default note length; strict vs loose interpretation; warnings may not stop conversion. | **High** for local melody edits; semantic drift possible. | **Medium.** Folk/traditional music corpus; standard well documented. | Loose dialect differences, omitted unit length, mismatched repeats auto-repaired, bar-length warnings, accidental scope, no effects/synthesis. |
| **LilyPond** | **Low** for audio output. | **Medium** for notation, but a huge surface with layout commands and Scheme. | **Medium.** | **Medium.** | Relative-octave mistakes, layout syntax consuming attention, Scheme complexity, MIDI subset differs from printed score, version changes. |
| **MusicXML** | **Very low.** Verbose XML. | **High** via XSD, with strict element order. | **Low.** Large nested documents and ordered children. | **Medium.** Standard sheet-music vocabulary. | Well-formed but schema-invalid XML, wrong element order, divisions arithmetic, ties/voices, notation present but playback data absent, token bloat. |
| **MIDI SMF** | **Low** for an agent reading bytes; **high** binary compactness. | **Not text.** Validation requires a parser; event/timing math is error-prone by hand. | **Low.** | **Medium** via libraries. | Variable-length quantities, running status, delta-time errors, tempo math, channel collisions, lossy conversion, no sound semantics. |
| **Glicol** | **High.** | **Medium.** Regular chain grammar and fixed node vocabulary; **on error the previous music keeps playing**. | **High.** | **Low** (new, small community). | Console-only errors while audio continues; node parameter order; pre-1.0 API changes; random/seed behavior; graph semantics. |
| **Kabelsalat** | **High.** | **Medium to high.** JS-like chains, but custom node signatures and JS lambdas for feedback. | **High.** | **Medium** (JS syntax, new DSL). | Argument order, feedback lambda scoping, browser runtime assumptions, pre-1.0 API, no static types. |
| **Syntə** | **High** for DSP gestures. | **Low.** Terse stack-like operations with little type/error guidance documented. | **Medium.** | **Very low.** | Undocumented-feeling atomics, no notes/sequencing, no MIDI/OSC integration, sparse examples. |
| **niminal** | **High** for a complete piece. | **High.** Units, ranges, named arguments, chaining, compile checks, LSP diagnostics/hover; alpha/beta grammar may change. | **High.** | **Low** (new project). | Unstable syntax/behavior, engine/sequencer split, replay flag mismatch (block size, control step), unproven edge cases. |
| **Alda** | **High** for simple scores. | **High** markup-like syntax; runtime errors. | **High.** | **Medium.** | No effects/synthesis, GM-only sound, limited generative tools, MIDI-player dependence. |

### Compositionality, parseability, and discoverability

Compositionality is highest where the language has first-class reuse: Strudel/Tidal pattern combinators, Sonic Pi `define`/blocks, ChucK classes and UGens, Csound user-defined opcodes, FAUST definitions and composition operators, and niminal functions/instruments/fx. ABC, MusicXML, MIDI SMF, and LilyPond notation are mostly event/score containers and weak at generative composition, though LilyPond can be made programmable through Scheme. Parseability is strongest for MusicXML (XSD), FAUST (compiler stages, JSON metadata, SVG), and niminal (typed source, unit checker, LSP); Strudel and Sonic Pi parse through dynamic host runtimes, while Pure Data and Orca depend on positional or spatial encodings. Self-documentation is strongest in FAUST (metadata, library `llms.txt`, compiler/probe tools), niminal (typed signatures, units, hover diagnostics), SuperCollider (large built-in help system), and Strudel (generated JSDoc pages); it is weakest for Csound pfield conventions, Orca, and terse Syntə listings. [1][3][5][8][10][11][13][15][16][21]

### Primary-source details behind the ratings

**Strudel/Tidal patterns.** Strudel patterns are functions from time spans to events, with fractional event times; `queryArc` is pure, so any interval can be queried without changing results, and random signals depend on time plus an explicit seed. This is excellent for deterministic pattern evaluation. However, the effects page lists a fixed chain and states that effects are "single use, meaning that multiple occurrences of them in a pattern will simply override the values," explicitly giving `lpf(100).distort(2).lpf(800)` as impossible. It also warns that an orbit has only one delay and one reverb, so two patterns sharing an orbit can unpredictably overwrite each other's settings. Strudel does have built-in sample-free synthesis (`sine`, `sawtooth`, `square`, `triangle`, noise, additive `partials`/`phases`, FM), and `renderPatternAudio` in the local `webaudio` package renders a pattern through `OfflineAudioContext` to a WAV blob in the browser. Tidal's own documentation says sound defaults to SuperDirt and that "every filter and effect can be manipulated independently with Tidal patterns," a capability that does not carry over unchanged to Strudel's Web Audio backend. The local Strudel source is AGPL-3.0-or-later; its README also states a policy against LLM-authored upstream contributions, so direct code reuse is both a licensing and community-governance decision. [1][2]

**Sonic Pi.** The model is imperative and readable: `play`, `sleep`, `use_synth`, samples via `sample`, `with_fx` blocks, loops, `in_thread`, `live_loop`, `cue`/`sync`, and `define`. Nested `with_fx` blocks provide real arbitrary effect stacks, and the tutorial even discusses nesting depth and CPU cost. The homepage advertises "Deterministic randomness: a program plays exactly the same every time"; the tutorial explains that the default random seed is 0 and `use_random_seed` changes it. That guarantee should not be read as full-program bit-exactness: the same tutorial warns that variables shared across threads produce race conditions, and real-time audio/IO timing remains an external dependency. One agent-hostile behavior is explicit: "Opts that aren't recognised by the synth are just ignored," so a misspelled `cutof:` or `relese:` fails silently. [3][4]

**SuperCollider, Csound, ChucK.** These are the heavy-duty sample-free graph/timing engines. SuperCollider cleanly separates reusable DSP templates (`SynthDef`) from event patterns (`Pbind`), and `Pbind.asScore` plus `Score.recordNRT` gives an offline path to WAV, but the agent must reason across two languages/processes and asynchronous server state. Csound's unified `.csd` is an XML-like wrapper around options, instruments, and a numeric score; instruments are line-oriented opcode statements with init/control/audio rates, while the score uses positional `p` fields and shorthand carry rules. It is built for offline command-line rendering and has a `seed` header statement, but the syntax is hostile to source-level semantic editing. ChucK makes time and duration native types, advances time only explicitly by chucking to `now`, and documents timing and concurrency as deterministic; `--silent` keeps logical timing while disabling real-time audio, which is the intended route for file rendering. Its arbitrary UGen chains and sample-synchronous shreds are powerful, but none of the three supplies a high-level arrangement format. [5][6][7][8][9]

**FAUST.** FAUST is the strongest model for a DSP-definition layer inside another system. It is conceptually a block-diagram algebra rather than an imperative score, compiles one source to C++, Rust, LLVM IR, WebAssembly, Cmajor, and other targets, and exposes structured JSON/SVG metadata from the compiler. Its official "Using LLMs with Faust" page is the most detailed primary-source treatment of agent ergonomics found in this survey. It recommends the loop "prompt → generated Faust → compile → inspect JSON/SVG → listen/measure → targeted correction" and lists actual model failure modes: missing imports, invented library names, wrong arity/I/O counts, invalid composition operators, off-by-one feedback around `~`, `-(x)` mistaken for negation, unsafe parameter ranges, and code that compiles but is silent, clips, self-oscillates, or denormalizes. The error-message chapter is candid that some compiler errors lack file/line attribution and print an internal Box/Signal description instead. The page also documents tooling built for this loop: `faustprobe` offline rendering/measurement, JSON verdicts and exit codes, library search, an MCP server, and agent skills. [10]

**Pure Data and Tone.js.** Pure Data is a real-time graphical environment; even though `.pd` files are text, the manual describes saving "what you see" (creation arguments and interconnections), not full program state, and notes there is no built-in sequencer. An unofficial 2004 file-format note describes `#X connect source outlet target inlet` records, object numbering by order of appearance, and pixel coordinates, which explains why random-access text editing is fragile. It does support arbitrary dataflow, sample-free synthesis, feedback, and batch/disk-streaming setups, but it is not an agent-first text format. Tone.js is a capable JS/Web Audio library with arbitrary node graphs, `PolySynth`, partial-based oscillators, and `Tone.Offline` buffer rendering. It is best viewed as an implementation substrate; the program is JavaScript, with no declarative score or canonical AST. [11][12]

**Notation and interchange.** ABC is compact and human-readable; version 2.1 distinguishes strict mode (versioned) from loose legacy interpretation, and `abc2midi` converts tunes to SMF. The abcMIDI documentation admits that `midi2abc` output "is not particularly easy to read" and that the converter may auto-repair mismatched repeats and keep going after most errors; that resilience is friendly to humans but dangerous for an agent expecting fail-stop semantics. LilyPond is an engraving compiler: the music expression language is rich, Scheme (Guile) makes it programmable, and `\midi` exports MIDI from `\score`, but the primary abstraction is notation/layout, not sound. MusicXML 4.0 is a W3C Community Group Final Report, explicitly "not a W3C Standard nor ... on the W3C Standards Track"; XSD validation is strong, element order is significant, and the tutorial separates notation from performance/playback data. SMF is a compact binary event container for interchange, with no synthesis or effect semantics; MIDI 2.0's Clip File uses Universal MIDI Packets. Alda is a readable, REPL-friendly MIDI score language, but waveform synthesis and MusicXML export are still listed as planned rather than shipped. None of these can replace a sample-free synthesis/effect format. [14][15][16][17][22]

**Newer text languages.** Glicol uses compact `name: node params >> node` chains and `~reference` modulation, has built-in sample-free nodes, reports errors only in the console while leaving previous music running, renders offline WAV through its native N-API, and warns that its API may change before 1.0. Kabelsalat is a JS-like chain DSL where `x.y()` means `y(x)`, supports single-sample feedback via lambdas and multichannel expansion, and compiles graphs to browser JavaScript or native C; it is a useful proof that a Strudel-like surface can target a richer graph compiler. Syntə is a single-binary Go synthesis language whose model is one float updated per operation per sample, with feedback and no concept of notes or sequencing; MIDI/OSC were still future work in mid-2025. [18][19][20]

**niminal as closest integrated prior art.** niminal's `.nml` format combines typed instrument parameters and units (`hz`, `db`, `ms`, `deg`, ranges, beat divisions), chainable DSP expressions, `fn` with `state`/`prev` for per-sample feedback, fx instances and named buses, mini-notation patterns, clips, scenes, and arrangements. Its docs state that offline `niminal render` produces WAV (including stems and bar ranges), that session `replay` reproduces identical samples, that each note's noise is the same on every render, and that `noise(seed:)` makes noise repeat across notes. Its compiler supplies diagnostics and an LSP with hover/completion; errors are compile-time for many unit/shape/arity mistakes. The key caveat is maturity and determinism scope: the landing page says "Alpha," the README says "Beta," and the CLI docs note that `--block-size` and `--control-step` are fixed at server startup and are not recorded in session logs, so identical replay requires passing the same values. [21]

## Conflicts

- **Tidal vs Strudel effect independence.** Tidal's docs claim filters and effects can each be manipulated independently with patterns; Strudel's docs explicitly say its effects are single-use and fixed-order. The sibling names imply equivalent semantics, but the Web Audio backend is materially less expressive for effect chains. [1][2]
- **"Chainable effects" vs arbitrary stacks.** Strudel's fluent `.lpf().distort()` style looks composable, yet repeated effects override rather than append. Documentation states the caveat, but syntax suggests the opposite of the runtime model. [1]
- **Sonic Pi "deterministic" vs full program determinism.** The marketing guarantee and seeded-random tutorial concern random values, not sample-exact rendering or race-free concurrent timing. The same tutorial shows a shared-variable race condition. [3]
- **MusicXML "W3C standard."** It is frequently called a standard; the 4.0 specification itself says it is a Community Group Final Report, not a W3C Standard or Standards Track document. [16]
- **ABC "standard" vs loose dialects.** Version 2.1 defines strict behavior when versioned, but unversioned or older files are to be interpreted loosely, and abc2midi supports extensions and auto-repair behaviors. "Valid ABC" is not one deterministic language in practice. [14]
- **Orca as sequencer vs synthesizer.** The primary README says Orca is not a synthesizer and sends events to external tools; the xxiivv operator manual lists `=` as "play note with built-in synth" on some platforms. Platform behavior diverges; neither version provides an effect graph. [13]
- **niminal maturity.** The site describes the project as Alpha; the repository README describes it as Beta. Both agree it is not production-ready. [21]
- **Pure Data "text format" vs GUI patch format.** `.pd` files are textual, but the manual's saved artifact is a visual patch netlist and the 2004 unofficial format description calls the format undocumented and GUI-coupled. Treating it as a clean text DSL is unsafe. [11]
- **Offline rendering is not reproducibility.** Tone.js `Offline`, Strudel's `renderPatternAudio`, and niminal's `render`/`replay` all render offline, but only niminal explicitly promises sample-identical replay under stated engine flags. Offline rendering on its own does not fix random seeds, floating-point differences, or browser/host variation. [1][12][21]
- **Strudel "sample-free" scope.** Built-in synth sources make sample-free patterns possible, but wavetables, banks, default sample packs, and the experimental Csound integration are sample- or file-backed paths that must be excluded by policy. [1]

## Not found

- No quantitative token counts, LLM success-rate benchmarks, or controlled human/agent comparisons for these languages were found or run. All ergonomics ratings are qualitative.
- No evidence that any evaluated format supports lossless round-tripping between its authoring text and an internal AST, except that some preserve exact low-level data: Orca preserves its grid, MIDI preserves events, and MusicXML preserves XML; none offers a general source ↔ AST pretty-printer workflow with stable comments and formatting.
- **Sonic Pi:** no verified headless offline WAV export or cross-platform sample-exact render guarantee in the sources fetched. MIDI/OSC/Link exist, but no MusicXML or MIDI-file export path was verified.
- **SuperCollider:** no verified global RNG-seed procedure or cross-platform bit-exactness guarantee for NRT renders.
- **Csound:** no verified bit-exact render guarantee across versions/platforms, no source round-trip from `.snd`/MIDI, and no MusicXML bridge evaluated.
- **ChucK:** RNG seeding, sample-exact offline file output mechanics beyond `--silent`, and MIDI-file export were not verified.
- **Pure Data:** no first-class modern command-line offline renderer was confirmed; batch rendering appears to rely on `writesf~`/`soundfiler` plus `-nogui`/`-send`. Current stable CLI details and a formal current `.pd` file-format specification were not verified.
- **Tone.js:** no built-in deterministic seeding model or cross-browser sample-exact guarantee.
- **Orca:** no built-in synthesis/effects or offline WAV rendering; not applicable.
- **ABC:** direct fetch of `abcnotation.com` was blocked by a bot check; standard 2.1 content was reviewed through the indexed page text, so verify against the live standard. Status of the 2.2 draft and a current machine-readable grammar were not verified.
- **LilyPond:** no audio synthesis/effects, no MusicXML export, and no reverse MIDI-to-source workflow were verified.
- **MusicXML:** no audio rendering or synthesis semantics; no evaluation of any post-4.0 drafts or vendor-specific playback profiles.
- **MIDI:** the full paid RP-001 SMF specification PDF was not read; findings rely on the MIDI Association's SMF overview and Library of Congress format description. General MIDI/DAW-specific effect semantics were not evaluated.
- **Glicol:** global determinism/seed behavior, feedback-graph cycles, and license terms were not verified. Offline WAV is documented in the README via native bindings, not independently tested.
- **Kabelsalat:** global determinism/seed behavior, offline WAV rendering, and current Codeberg repository state were not verified.
- **Syntə:** no offline render, deterministic replay, or current (post-2025) MIDI/OSC support documentation was found; the site notes docs moved to Codeberg.
- **niminal:** no independent evaluation, cross-platform bit-exactness test, or verified MIDI-file/MusicXML export was found. Findings rely on official docs and README.
- **Alda:** no current waveform-synthesis or effect support; README lists both waveform synthesis and MusicXML export as planned. Offline WAV rendering was not verified.
- Other relevant systems not covered in depth: Cmajor, Extempore, Nyquist, FoxDot/Renardo, Sardine, Overtone, Tidal's current Haskell engine internals, and commercial/integrated languages such as Cables/Strudel derivatives.

## Design implications

### What an agent-first native music DSL should optimize for

1. **Make the three layers explicit.** Separate (a) symbolic music (notes, rhythm, patterns, arrangement), (b) sound definitions (oscillators, envelopes, filters, effects, routing), and (c) execution (sample clock, live updates, offline render, logging). SuperCollider's `SynthDef` + `Pbind` split, MusicXML's notation/playback split, and niminal's engine/sequencer split all show why this boundary matters. A single file can contain all three layers without conflating their semantics.
2. **Use a thin text surface and a versioned canonical AST.** Text should optimize for reading, writing, patching, and review; the AST should optimize for validation, tools, regeneration, and round-trip stability. JSON/YAML alone is not the right primary surface, but a JSON AST (with schema/version, spans, stable IDs, and semantic diffs) is an excellent contract between parser, validator, UI, live engine, and renderer.
3. **Make effect graphs first-class.** An ordered chain must allow repeated nodes (`lpf → drive → lpf → drive`), named instances, parallel branches, dry/wet sends, and buses. Provide explicit feedback primitives with well-defined delay units (`prev` = one sample; `late` = one block) rather than relying on implicit node cycles. Strudel's fixed single-use chain, Pure Data's fragile node-index connections, and Orca's neighbor-cell coupling are anti-patterns for generated edits.
4. **Make time rational and deterministic at the API boundary.** Separate musical time (bars, beats, fractions, tempo maps) from sample time (sample rate, block size, latency). Use exact rational arithmetic for musical durations until conversion to samples. Seed randomness explicitly and key it by stable event/voice identity so editing an unrelated clip does not change earlier notes.
5. **Engineer the compile → inspect → render → measure → repair loop.** FAUST's LLM guidance and `faustprobe` show the bar. Minimum contract: structured diagnostics with file/span/code/hint; compile-time unit/range/arity checks; machine-readable registry of opcodes and signatures; graph/score inspection (JSON and ideally SVG); offline render with measured peak, RMS, DC, NaN/Inf, clipping, silence, spectral centroid, loudness, and optional comparison against a baseline. The agent cannot listen, so the format must make sound measurable.
6. **Fail loudly and locally.** Never ignore unknown options (Sonic Pi), never silently overwrite repeated effects (Strudel), never continue playback on parse/eval errors without reporting the error as a failed run (Glicol), and never auto-repair malformed musical structure without failing a strict mode (abc2midi). A strict lint mode should be the default for agent-authored files.
7. **Keep sample-free synthesis structural, not incidental.** Provide oscillators, noise, envelopes, filters, delays, reverbs, dynamics, and physical models as native deterministic primitives. Treat samples, soundfonts, and wavetables as explicit opt-in imports. If the product says "sample-free," the format should make sample-bearing nodes visible and policy-checkable, rather than silently depending on defaults.
8. **Design for small semantic diffs.** Prefer named definitions over positional fields, one declaration per logical unit, stable IDs for clips/tracks/nodes, optional trailing commas, comments preserved in AST/formatting, and canonical formatting. Csound pfields, MusicXML element ordering, Pure Data connection indices, and Orca cell positions are all high-friction diff surfaces.
9. **Borrow opcode vocabulary and typing, not surface traps.** Adopt CSS-like/JS-like method chaining from Strudel/niminal for readability, units and ranges from niminal/FAUST, explicit time operators from ChucK, explicit stage/routing separation from FAUST, and named FX blocks from Sonic Pi. Hide FAUST's point-free operator traps and Csound's positional fields behind a regular, typed surface.
10. **Use standards at the edges.** Export WAV for deliverables and MIDI SMF/MusicXML for interoperability. Import MIDI/MusicXML lossily into the native AST. Do not attempt to encode arbitrary synthesis or effect graphs in MIDI or MusicXML.

### Candidate shape A: Pattern-first hybrid DSL (recommended primary surface)

A compact textual music language with pattern expressions, named typed instrument/effect graph definitions, clips, scenes, and arrangement. The following is illustrative only, not an implemented grammar:

```text
tempo 110bpm
seed 7
swing 0.08

instr pluck(freq: hz, bright: 0..1 = 0.5) -> stereo {
  osc(saw, freq)
  |> lpf(cutoff: freq * (2 + 6 * bright), q: 2)   # repeatable
  |> drive(amount: 1.5)                           # ordered
  |> lpf(cutoff: 1.8khz, q: 1)                    # same op again: allowed
  |> env(perc: 180ms)
  |> pan(angle: 0deg)
}

fx room on bus space {
  in |> reverb(room: 0.85, damp: 0.4) |> gain(-9db)
}

clip bass {
  instrument: pluck(bright: 0.2)
  notes: [c2 ~ c2 eb2 ~ g1 bb1 ~]
}

clip lead {
  instrument: pluck(bright: 0.8)
  notes: [c4 e4 g4 b4].every(2, reverse)
  send: space -12db
}

scene verse { bass, lead }
arrangement song {
  bars 1..8   verse
  bars 9..16  verse with lead.transpose(+5st)
  bars 17..20 hush
}
```

- **Pros:** Excellent rhythm/token efficiency; readable left-to-right DSP chains; repeated effects and parallel buses are natural; typed units and ranges catch common errors; named clips/scenes make arrangement legible; text is compact and diff-friendly.
- **Cons:** Requires designing two interacting sublanguages (patterns and graphs) plus an arrangement layer; cycle-relative pattern semantics can confuse agents unless time basis is explicit; custom syntax has little training data at launch; an escape hatch for arbitrary per-sample DSP may be needed.
- **Fit:** Best match for "agent-first, native, sample-free" if the implementation binds it to a strict compiler, canonical AST, and measurement loop.

### Candidate shape B: Compound programmable score (imperative score-first)

A typed, imperative language close to Sonic Pi/ChucK but designed for offline determinism and arbitrary DSP blocks:

```text
tempo 110bpm
instrument pluck(freq: hz, bright: 0..1 = 0.5) { /* same DSP block */ }
section verse bars 1..8 {
  for bar in 1..8 {
    play pluck at bar:1 note c2 for 1beat
    with fx chain [lpf(800hz), drive(1.5), lpf(1800hz)] {
      play pluck at bar:1.5 note [c4, e4, g4] for 2beats
    }
  }
}
```

- **Pros:** Explicit and readable control flow; arbitrary effect stacks via nested `with fx` blocks; familiar to agents that know Python/Ruby/JS; easy to add conditionals, functions, and scheduling; direct mapping to a score event stream.
- **Cons:** Verbose for pattern-heavy music; loops hide repetitive structure from static analysis; thread/state timing is where bugs cluster; programmability requires an execution sandbox and resource limits; editing a loop has wide semantic diffs.
- **Fit:** Good secondary syntax or a lower-level "score" target; weaker as the only format for generative pattern editing.

### Candidate shape C: Declarative JSON AST with optional text surface

A schema-versioned document as the canonical native format, with a human-friendly surface that round-trips to it. Graph structure is explicit:

```json
{
  "format": "sounddoc",
  "version": 1,
  "seed": 7,
  "tempo": { "bpm": 110 },
  "instruments": {
    "pluck": {
      "params": {
        "freq": { "unit": "hz" },
        "bright": { "unit": "range", "min": 0, "max": 1, "default": 0.5 }
      },
      "body": [
        { "op": "osc", "wave": "saw", "freq": { "ref": "freq" } },
        { "op": "lpf", "cutoff": { "mul": [{ "ref": "freq" }, 2] }, "q": 2 },
        { "op": "drive", "amount": 1.5 },
        { "op": "lpf", "cutoff": { "unit": "hz", "value": 1800 }, "q": 1 },
        { "op": "env", "kind": "perc", "decay": { "unit": "ms", "value": 180 } }
      ]
    }
  },
  "clips": {},
  "arrangement": []
}
```

- **Pros:** Unambiguous, schema-validatable, easy to generate programmatically, lossless under schema versioning, stable IDs, and directly inspectable by tools and runtime; graph edits can be semantically diffed.
- **Cons:** Very token-expensive for rhythms and arrangements; poor hand-authoring ergonomics; XML/JSON verbosity and nesting hurt small edits; requires an expression sublanguage for algorithmic composition; YAML adds whitespace ambiguity without solving verbosity.
- **Fit:** The right **compiled representation and engine protocol**, not the primary authoring surface. Expose it for tooling and advanced users; make text the default editing layer.

### Recommended architecture

Use **Candidate A as the authoring surface**, lower it to **Candidate C as a canonical AST/IR**, and borrow Candidate B's explicit section/scene timing where needed. The stable contracts should be:

- `source text (agent/human)` → parser with spans → `versioned AST` → semantic/type/unit validation → `validated graph + score IR` → shared real-time/offline engine.
- Every AST node has a stable ID; every edit can be semantically diffed; every diagnostic carries code, span, and suggested repair; every render emits machine-readable measurements.
- Keep opcode signatures, units, defaults, and examples in a queryable registry rather than relying on model memory. FAUST's official LLM docs report that models invent library names and misremember arity; a built-in registry and error feedback loop are therefore product features, not documentation niceties. [10]

## Open questions

1. **DSP expressiveness boundary:** Should "arbitrary effect stacks" mean reorderable/repeatable built-in effects only, or user-defined per-sample DSP functions with persistent state and feedback? User-defined DSP is far more powerful but raises sandboxing, CPU, stability, and error-location problems.
2. **Pattern time model:** Should patterns be cycle-relative like Tidal/Strudel, linear rational bar/beat time, or both with explicit conversion? How should polymeter, tuplets, tempo maps, and swing be represented, and how do live edits quantize?
3. **Source of truth and round-trip contract:** Is the text file canonical with the AST derived, or is the AST canonical with text as a view? What exact round-trip guarantee (formatting, comments, unknown fields) is required by tools and version control?
4. **Live coding scope for v1:** Does the app need quantized live re-evaluation and session replay at launch, or can v1 be offline-render-first and add live sessions later? If live, must event logs record block size, control step, sample rate, engine version, and seeds by default?
5. **Determinism promise:** What does "deterministic" mean across platforms: same event stream? same samples on the same machine? bit-identical WAV across OS/CPU? The last requires a strict numeric policy (precision, denormals, SIMD/order of operations) and version pinning.
6. **Sample-free definition:** Are wavetables, convolution impulse responses, physical-model excitation tables, and resampled noise allowed? Should the compiler reject sample-bearing nodes in a "sample-free" profile, or only omit bundled samples?
7. **Arrangement model:** Clips/scenes like niminal, tracker-like patterns, timeline sections, or freeform patterns with a separate arrangement description? How are tempo/meter changes, automation, buses, sends, and mute/solo represented?
8. **Interop priorities:** Which exports are required in v1: WAV, MIDI SMF (type 0/1), MusicXML, stems, JSON session logs? Which imports are worth the lossiness: MIDI, MusicXML, ABC? Is MIDI 2.0/UMP support in scope or only SMF 1.0?
9. **Agent interface beyond the file:** Is the format consumed through files + CLI + LSP, or also through MCP/JSON-RPC tool calls? What is the required validation/measurement contract, and should a render be considered failed if it clips, is silent, or produces NaN even when compilation succeeded?
10. **Build vs reuse for the engine/DSP layer:** Build a custom engine, embed FAUST as the DSP backend, or build on an alpha system such as niminal/Glicol? FAUST offers portability and mature diagnostics for DSP but needs a score/arrangement layer and a friendlier surface; a custom engine offers tighter live/offline parity but much more implementation risk.
11. **Execution safety:** If the format allows user functions, loops, or stateful DSP, what are the limits (max graph size, feedback depth, delay memory, polyphony, CPU time, compile-time evaluation budget, sandbox boundary)? FAUST explicitly notes compile-time pattern matching is Turing-complete and can loop; an agent-first format should define those limits up front.
12. **Human/agent syntax tradeoff:** How much Tidal-style symbolic density (mini-notation, implicit durations) is acceptable before error risk outweighs token savings? The answer should be tested with real repair-loop evaluations, not syntax preference alone.

## References

Accessed 2026-12-27 unless noted. Local Strudel paths are relative to `/home/gec/Projects/Other/strudel` at commit `b65e402`.

1. **Strudel local checkout, commit `b65e402`:** `packages/pattern/signal.mjs`; `packages/webaudio/webaudio.mjs`; `packages/superdough/superdough.mjs`; `packages/transpiler/README.md`; `website/src/pages/technical-manual/patterns.mdx`, `repl.mdx`; `website/src/pages/learn/mini-notation.mdx`, `synths.mdx`, `effects.mdx`, `csound.mdx`, `strudel-vs-tidal.mdx`; `README.md`; `package.json`.
2. **TidalCycles documentation:** https://tidalcycles.org/docs/ and https://tidalcycles.org/docs/reference/pattern_structure/
3. **Sonic Pi tutorial and homepage:** https://sonic-pi.net/ ; https://sonic-pi.net/tutorial-02.html ; https://sonic-pi.net/tutorial-04.html ; https://sonic-pi.net/tutorial-05.html ; https://sonic-pi.net/tutorial-06.html
4. **Sonic Pi language core docs (source):** https://github.com/sonic-pi-net/sonic-pi/blob/dev/app/server/ruby/lib/sonicpi/lang/core.rb
5. **SuperCollider `SynthDef`:** https://docs.supercollider.online/Classes/SynthDef.html
6. **SuperCollider `Pbind`:** https://docs.supercollider.online/Classes/Pbind.html
7. **SuperCollider Non-Realtime Synthesis (NRT):** https://docs.supercollider.online/Guides/Non-Realtime-Synthesis.html
8. **Csound manual:** Getting Started https://csound.com/docs/manual/PrefaceGettingStarted.html ; Orchestra syntax https://csound.com/docs/manual/OrchTop.html and https://csound.com/docs/manual/OrchIblock.html ; Numeric score https://csound.com/docs/manual/ScoreTop.html ; Command flags https://csound.com/docs/manual/CommandFlagsCategory.html
9. **ChucK documentation:** Language spec index https://chuck.cs.princeton.edu/doc/language/ ; Time https://chuck.cs.princeton.edu/doc/language/time.html ; Concurrency/shreds https://chuck.cs.princeton.edu/doc/language/spork.html ; Unit generators https://chuck.cs.princeton.edu/doc/language/ugen.html ; Command-line options https://chuck.cs.princeton.edu/doc/program/options.html
10. **FAUST manual:** Syntax https://faustdoc.grame.fr/manual/syntax/ ; Using the compiler https://faustdoc.grame.fr/manual/compiler/ ; Error messages https://faustdoc.grame.fr/manual/errors/ ; Using LLMs with Faust https://faustdoc.grame.fr/manual/llm/
11. **Pure Data:** Pd Manual chapter 2 https://msp.ucsd.edu/Pd_documentation/2.theory.of.operation.htm ; README https://github.com/pure-data/pure-data/blob/master/README.txt ; unofficial "Pd's File Format" note http://gem.iem.at/dev/docs/fileformat
12. **Tone.js 15.1.22 API:** Offline https://tonejs.github.io/docs/15.1.22/offline/ ; ToneAudioNode https://tonejs.github.io/docs/15.1.22/toneaudionode/ ; PolySynth https://tonejs.github.io/docs/15.1.22/classes/PolySynth.html ; Oscillator https://tonejs.github.io/docs/15.1.22/oscillator/
13. **Orca:** README https://github.com/hundredrabbits/Orca ; operator manual https://wiki.xxiivv.com/site/orca.html
14. **ABC:** The abc music standard 2.1 https://abcnotation.com/wiki/abc:standard:v2.1 (direct fetch bot-blocked; content reviewed through indexed page text) ; abcMIDI project https://abc.sourceforge.net/abcMIDI/ ; abc2midi guide https://abc.sourceforge.net/standard/abc2midi.txt ; abcMIDI site https://abcmidi.sourceforge.io/
15. **LilyPond 2.24:** Simple notation https://lilypond.org/doc/v2.24/Documentation/learning/simple-notation ; Creating MIDI files https://lilypond.org/doc/v2.24/Documentation/notation/creating-midi-files ; Scheme tutorial https://lilypond.org/doc/v2.27/Documentation/extending/scheme-tutorial ; Architecture overview https://lilypond.org/doc/v2.26/Documentation/contributor/overview-of-lilypond-architecture
16. **MusicXML 4.0:** Specification home https://www.w3.org/2021/06/musicxml40/ ; "Hello World" tutorial https://www.w3.org/2021/06/musicxml40/tutorial/hello-world/ ; `<score-partwise>` https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/score-partwise/ ; `<sound>` https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/sound/ ; XSD https://www.w3.org/2021/06/musicxml40/listings/musicxml.xsd/
17. **MIDI:** MIDI Association Standard MIDI Files https://midi.org/standard-midi-files ; MIDI specifications index https://midi.org/specs ; Library of Congress SMF format description https://www.loc.gov/preservation/digital/formats/fdd/fdd000119.shtml
18. **Glicol:** README https://github.com/chaosprint/glicol ; tour https://glicol.org/tour ; JavaScript API docs https://glicol.js.org/dsl ; parser grammar https://docs.rs/crate/glicol_parser/latest/source/src/glicol.pest
19. **Kabelsalat:** Learn https://kabel.salat.dev/learn/ ; Reference https://kabel.salat.dev/reference/ ; ICLC 2025 paper page https://iclc.toplap.org/2025/catalogue/paper/kabelsalat-live-coding-audio-visual-graphs-on-the-web-and-beyond.html (DOI https://doi.org/10.5281/zenodo.15527772)
20. **Syntə:** What is Syntə https://syntelang.github.io/what-is-synt%C9%99/ ; TOPLAP "Introducing: Syntə" https://blog.toplap.org/2025/06/08/introducing-synt%c9%99/
21. **niminal:** Site https://niminal.dev/ ; README https://github.com/martineastwood/niminal ; Language overview https://niminal.dev/reference/language/ ; Instruments https://niminal.dev/reference/language/instruments/ ; Functions https://niminal.dev/reference/language/functions/ ; Routing https://niminal.dev/reference/language/routing/ ; CLI https://niminal.dev/reference/server/cli/ ; Offline rendering https://niminal.dev/guide/offline-rendering/ ; Engine API https://niminal.dev/reference/engine-api/
22. **Alda:** Site https://alda.io/ ; Tutorial https://alda.io/tutorial/ ; README https://github.com/alda-lang/alda
