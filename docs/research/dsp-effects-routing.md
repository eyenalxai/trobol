# Filters, Effects, Modulation, and Stackable Signal Routing for a Native DSP Engine

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27
**Track:** Filters, effects, modulation, and stackable signal routing for a native DSP engine
**Status:** Research only — no implementation decisions are authorized by this document.

Conventions used below:

- **Primary** = peer-reviewed papers, books, standards, official library/product documentation, or direct inspection of pinned source code.
- **Secondary** = tutorials, blog posts, forum answers, code archives. Claims that rest only on secondary sources are explicitly marked **(secondary)**.
- **Abstract only** = only the paper abstract/metadata was retrieved; claims from it are marked accordingly.
- Strudel references are to local checkout `/home/gec/Projects/Other/strudel`, git `b65e402426a1f95ee460d12dfd3f9b61c5793eaa` (2026-12-26), `packages/superdough` v1.4.0; paths below are relative to that checkout. These are primary evidence of what that code does, not proof that the behavior is correct.
- "Strudel `file:line`" references were read on 2026-12-27 and may drift with later commits.
- "Sample-free" here means no recorded audio assets or externally loaded sample tables. Synthesised impulse responses, procedural wavetables, and scratch delay memory are in scope; sample libraries and sample IRs are not.

---

## Answer

**Do not model effects as a list of named slots. Model audio as a typed, acyclic-by-default graph of stateful nodes with explicit scopes, and compile it from a compact block/tree authoring syntax.** A native engine needs first-class nodes for filters, effects, mixers, sends/returns, modulators, and analysis taps; arbitrary serial and parallel stacking; duplicate nodes of the same type; and explicit treatment of feedback loops. The authoring language can look like nested chains and parallel stacks, but its meaning must be a graph with typed ports, typed parameters, declared units, and validation. The Web Audio API itself has no graph serialization format and explicitly notes that its imperative graph is unsuitable as one [2, §1.1.6]; the format therefore has to be ours, not inferred from the runtime.

**Filter portfolio.** Use three complementary families, not one universal filter:

1. **RBJ biquads** for static musical EQ and tone shaping (LP, HP, BP, notch, allpass, peak, low/high shelf) because the cookbook formulas are exact bilinear-transform prototypes at the specified `f0`, and the Web Audio specification adopts the same family (with important `Q`-unit differences; see Conflicts). Buffer states are direct-form; they are not suitable for fast, large coefficient jumps [1][2][3].
2. **Trapezoidal-integrated, zero-delay-feedback state-variable filters (TPT/ZDF SVF)** as the default resonant multimode filter. They are stable for every `0 < fc < fs/2` and `k > 0`, produce all nine standard responses from one state update, and tolerate audio-rate modulation far better than direct-form biquads [3][4]. The Chamberlin SVF is cheaper at audio-rate updates but has a hard `fc/fs < ~0.17` stability ceiling for Butterworth damping [3].
3. **Nonlinear ladder / four-pole lowpass** as a character filter: four saturating one-pole sections with global feedback. The analog prototype oscillates at cutoff when feedback gain reaches 4 [5]; digital implementations need saturating states, oversampling or anti-aliasing, and finite guards. Strudel's ladder is an instructive but non-oversampled model [worklets.mjs:29-32,364-426].

Add **combs and allpasses** as first-class building blocks for delays, chorus/flanger, and reverbs; **parallel (and optional cascade) formant banks** for vowels; and **per-filter key tracking, envelope modulation, and an envelope-follower source**. Oversample or anti-alias only nonlinear/most time-varying stages, not linear biquads/SVFs: the latter already have exact sampled prototypes, whereas nonlinearities create unbounded new spectrum and time-varying topology causes different modulation sideband artifacts [5][6][12][13].

**Effects.** The minimum credible native set is:

- **Delay family:** mono/stereo/ping-pong/multi-tap delay with fractional-sample interpolation, tempo sync, per-tap filtering/damping, feedback with explicit loop safety, and crossfade or tape-style treatment of delay-time changes [7][10][7, Delay-Line Interpolation].
- **Modulation family:** chorus, flanger, phaser, vibrato, tremolo/auto-pan. Chorus/flanger/phaser all combine a phase-modified copy of the signal with the dry signal: phaser = allpass chain (notches from phase), flanger = short modulated delay (comb), chorus = longer multi-voice modulated delay; the minimum delay separates them [6, ch. 11][10].
- **Reverb:** algorithmic FDN/plate/Schroeder-style structure with predelay, decay, damping, diffusion, input bandwidth, and (if desired) slow delay modulation. Use a delayed feedback network, not a stock convolution node, as the primary reverb: it is parameter-continuous, time-varying, sample-free, and cheap in memory [7][8][9][10][11]. Convolution with a procedurally synthesised decaying/velvet-noise IR is a valid optional "room snapshot", but changing its parameters requires regenerating the IR and crossfading, and it adds latency [2, §1.17; 27][28].
- **Dynamics:** feed-forward compressor with log-domain or decoupled peak detector, soft knee, attack/release, optional hold and sidechain filter [14]; look-ahead limiter with explicit latency and running-max detector [15]; gate/downward expander with documented threshold/range/attack/hold/release controls, plus hysteresis/close-threshold handling as standard design practice [16]; true side-chain ducking keyed from another track/bus, not a scheduled event envelope. Add true-peak limiting/metering at the master [17].
- **Saturation/waveshaping/bitcrush:** a small family (soft algebraic, tanh-style, hard clip, wavefolder, asymmetric/diode, bit-depth and sample-rate reduction) with DC blockers after asymmetric stages and oversampling/ADAA where aliasing matters [6, §6.13; 12][13].
- **EQ, panning, stereo width:** RBJ multi-band EQ; equal-power panning as specified by Web Audio [2, §6.3.3]; explicit mid/side width and mono-bass options (derived design practice, not a standard); linked stereo detectors for dynamics; defined mono/stereo/multichannel mixing rules.

Pitch shifting/time stretching is a separate, latency-heavy family (STFT phase vocoder and relatives) and should not block the core effects engine [24].

**Routing and modulation.** Adopt scopes—**voice**, **track/part**, **bus/group**, **send/return**, **master**—and make scope part of where a node lives. Per-voice filters/drive give independent nonlinearity and key tracking; per-track/bus dynamics, EQ, chorus and delay share state and save CPU; send/return reverbs and tempo delays keep tails alive across notes. Feedback is legal only where an explicit delay (or delay+limiter/saturator) breaks the algebraic loop; Web Audio's own graph rules use exactly that idea but force a minimum one-render-quantum delay in cycles (2.67 ms at 48 kHz/128 frames), which is too coarse for sample-level comb loops [2, §1.18.2, §2.6]. Modulation must be a first-class connection system: LFO (free/synced/retriggered), ADSR envelopes, envelope followers, random/S&H/noise, key tracking, macros, and automation, routable to any numeric parameter with a declared modulation domain (e.g. octaves for cutoff, seconds for times, linear for gains) and summed/clamped consistently [6, §2.7, §2.16; 3]. Macros and snapshots are then views over this parameter graph, not ad-hoc scalings.

**Format implication.** A flat list of effect names can express only a linear chain and cannot express parallel stacks, nested stacks, sends, or duplicate ordering unambiguously. Use hierarchical block composition (serial, parallel, split/merge, feedback) and/or an explicit typed node graph. Every node type publishes a machine-readable signature: audio ports and channel layouts, sidechain/key ports, parameters with units/domains/defaults/curves, modulation inputs, latency, tail, and safety limits. Validate arity, domains, cycles, feedback-delay presence, channel layouts, and latency mismatches before rendering, in the spirit of Faust's block-diagram connection/range checks [22]. Keep one canonical representation (source text or graph, not both as authority) and cache compiled graphs.

**Safety is a design feature, not a final limiter.** Every sample-bearing state must be finite-checked; every parameter clamped in its declared domain; nonlinear and asymmetric stages DC-blocked [20]; feedback loops gain-bounded or saturated; denormals handled with FTZ/DAZ and/or state snapping [19]; output peaks controlled with headroom, true-peak limiter and optional loudness normalisation [17][18]; latency declared and compensated per path [2, §7.1; 21]; continuous parameters smoothed per-sample or per-block with state-preserving topologies [2, §7.3; 3][22].

**Strudel today** is a large, useful vocabulary of effects but is structurally a fixed serial chain per event plus one shared delay/reverb "orbit" per bus, with limited flat-list stacking via `.FX(...)` [superdough.mjs:598-931; pattern/misc.mjs:108-114]. It has no arbitrary graph, parallel dry/wet stacks (except inline delay/reverb), standalone comb/allpass, chorus/flanger, key tracking, envelope follower, pseudo-random LFO, gate/limiter, real side-chain detector, per-voice/track routing, or graph serialization. Its reverb is convolution with a noise-generated IR; its "phaser" is one swept notch without dry/wet; its "duck" is a scheduled orbit gain envelope; its ladder reads cutoff once per block. Treat its parameter vocabulary, distortion/vowel tables, LFO/envelope worklets, and `.FX()` stage idea as reusable design input, not as architecture.

---

## Evidence

### 1. Filters

#### 1.1 RBJ biquads: formulas, strengths, traps

Robert Bristow-Johnson's cookbook defines biquads as

```text
H(z) = (b0 + b1 z^-1 + b2 z^-2) / (a0 + a1 z^-1 + a2 z^-2)
Direct Form I:
y[n] = (b0/a0)x[n] + (b1/a0)x[n-1] + (b2/a0)x[n-2]
       - (a1/a0)y[n-1] - (a2/a0)y[n-2]
```

with `A = 10^(dBgain/40)`, `w0 = 2*pi*f0/Fs`, and either

```text
alpha = sin(w0)/(2Q)                                  (case: Q)
alpha = sin(w0)*sinh(ln(2)/2 * BW * w0/sin(w0))       (case: bandwidth BW in octaves)
alpha = sin(w0)/2 * sqrt((A + 1/A)*(1/S - 1) + 2)     (case: shelf slope S)
```

The six coefficients for the common types [1]:

| Type | b0 | b1 | b2 | a0 | a1 | a2 |
|---|---|---|---|---|---|---|
| LPF | `(1-c)/2` | `1-c` | `(1-c)/2` | `1+α` | `-2c` | `1-α` |
| HPF | `(1+c)/2` | `-(1+c)` | `(1+c)/2` | `1+α` | `-2c` | `1-α` |
| BPF (constant skirt, peak gain `Q`) | `sin/2 = Qα` | `0` | `-sin/2` | `1+α` | `-2c` | `1-α` |
| BPF (constant 0 dB peak) | `α` | `0` | `-α` | `1+α` | `-2c` | `1-α` |
| Notch | `1` | `-2c` | `1` | `1+α` | `-2c` | `1-α` |
| APF | `1-α` | `-2c` | `1+α` | `1+α` | `-2c` | `1-α` |
| Peaking EQ | `1+αA` | `-2c` | `1-αA` | `1+α/A` | `-2c` | `1-α/A` |
| Low shelf | `A[(A+1)-(A-1)c+2√A α]` | `2A[(A-1)-(A+1)c]` | `A[(A+1)-(A-1)c-2√A α]` | `(A+1)+(A-1)c+2√A α` | `-2[(A-1)+(A+1)c]` | `(A+1)+(A-1)c-2√A α` |
| High shelf | `A[(A+1)+(A-1)c+2√A α]` | `-2A[(A-1)+(A+1)c]` | `A[(A+1)+(A-1)c-2√A α]` | `(A+1)-(A-1)c+2√A α` | `2[(A-1)-(A+1)c]` | `(A+1)-(A-1)c-2√A α` |

(`c = cos(w0)`, `sin = sin(w0)`; all coefficients are divided by `a0`.)

- The cookbook derives the transfer functions from analog prototypes and digitises with the bilinear transform, including prewarping and bandwidth readjustment [1]. For shelves, `S=1` is the steepest monotonic slope; the comment thread notes the exact conversion between `S` and dB/oct and warns that large boosts still overshoot (secondary comment, not main text).
- Static biquads are stable for normal parameter ranges, but direct-form state does not track moving poles well: when cutoff jumps, stored states represent a differently scaled internal signal. The JOS SVF comparison reports direct-form lowpass peaks 654–923× (Q=0.707) and 1880–2190× (Q=10) static reference after 100 Hz↔5 kHz cutoff jumps, versus 1.0× for trapezoidal/Chamberlin SVFs; under audio-rate modulation at Q=10 the direct form diverges [3].
- **Web Audio's BiquadFilterNode is not a drop-in RBJ implementation in two places.** The spec uses `alpha_QdB = sin(w0)/(2*10^(Q/20))` for lowpass/highpass, and states explicitly that `Q` is interpreted in dB for lowpass/highpass but as a linear value for bandpass, notch, allpass and peaking; shelves do not use `Q` and fix `S=1` [2, §1.13.2, §1.13.5]. It also warns that automation of AudioParams can make a biquad unstable and that NaN in filter state usually indicates that [2, §1.13.5].
- Strudel delegates LP/HP/BP to Web Audio `BiquadFilterNode` and passes `q`/`resonance` straight into `filter.Q` without unit conversion [helpers.mjs:261-291]. `ftype: '24db'` cascades a second identical filter, not a Butterworth/critical-damping-aligned fourth-order design [superdough.mjs:698-709,734-745,770-781]; `ftype: 'ladder'` is only honoured for lowpass and falls back to a biquad for HP/BP [helpers.mjs:280-291].

#### 1.2 State-variable filters and modulation stability

JOS's primary derivation for the trapezoidal SVF [3] gives the per-sample equations:

```text
g  = tan(pi*fc/fs);   k = 1/Q
b1 = 1/(1 + g*(g + k));  b2 = g*b1;  b3 = g*b2;

v  = u - s2;
yb = b1*s1 + b2*v;          // bandpass
yl = s2 + b2*s1 + b3*v;     // lowpass
s1 = 2*yb - s1;
s2 = 2*yl - s2;
yh = u - k*yb - yl;         // highpass
```

- `b1, b2, b3` stay bounded even though `g` is unbounded as `fc → fs/2`; the filter is stable for every `0 < fc < fs/2` and every `k > 0` because it is the bilinear transform of a stable analog prototype [3].
- Simper's resonance mapping is `k = 2 - 2r` with `r ∈ [0,1]`; `r=1` gives `k=0` (infinite Q). JOS notes that for floating-point accuracy at low cutoff, solving for the highpass first is preferable. Simper's paper is the original source cited by JOS [3][4]; the sst-filters implementation clamps `freq*invSr` to `[0, 0.499]`, `res` to `[0, 0.98]` (so `k ∈ [0.04, 2]`, maximum Q=25), and linearly interpolates all coefficients across a block [4].
- **All nine responses share the same state update** and differ only in `g`, `k`, and output mix `y = m0*u + m1*yb + m2*yl`. JOS Table 1 [3]:

| Response | `g` scaling | `k` | `(m0, m1, m2)` |
|---|---|---|---|
| Lowpass | 1 | `1/Q` | `(0, 0, 1)` |
| Bandpass | 1 | `1/Q` | `(0, 1, 0)` |
| Highpass | 1 | `1/Q` | `(1, -k, -1)` |
| Notch | 1 | `1/Q` | `(1, -k, 0)` |
| Allpass | 1 | `1/Q` | `(1, -2k, 0)` |
| "Peak" (LP−HP) | 1 | `1/Q` | `(-1, k, 2)` |
| Bell / peaking EQ | 1 | `1/(Q A)` | `(1, k(A²-1), 0)` |
| Low shelf | `1/√A` | `1/Q` | `(1, k(A-1), A²-1)` |
| High shelf | `√A` | `1/Q` | `(A², k(1-A)A, 1-A²)` |

  (Here `g` is relative to `tan(π fc/fs)`, and `A = 10^(G/40)`. Some sources call LP−HP "peak" and some use HP−LP with opposite sign; magnitudes agree. Pure peak/highpass responses are sign-sensitive, so name the response and convention in the node schema.)
- **Time-varying behavior (the decisive argument for SVF over DF biquads under modulation)** [3]:
  - States are integrator outputs at output-signal scale; a jump in `g` is smoothed by the integrators. Direct-form states describe `u/A(z)`, whose DC gain is about `1/(4g²)` at low cutoff, so jumps rescale them abruptly.
  - With white-noise input and `fc = 1000[1 + 0.9 sin(2π·500t)]`, Q=10, the direct form diverges, while Chamberlin stays at 1.01–1.28× static peak and trapezoidal at 1.02–1.28×. At Q=0.707 all three stay bounded (direct form 4.1–4.7×, SVF ≈1.23–1.33×).
  - With a smooth `±800 Hz` sweep around 1200 Hz at 20 Hz (Q=10), direct form differs from the trapezoidal SVF by 23% RMS at 48 kHz and 25% at 192 kHz, even though each instant implements the same bilinear transform. Oversampling does **not** remove this difference; topology choice is part of the sound.
  - Simper reports the trapezoidal SVF stays stable and smooth under audio-rate parameter modulation, apart from aliasing of modulation sidebands above Nyquist [3][4].
- **Chamberlin form** (forward/backward Euler, no delay-free loop): stability conditions are `0 < gk < 2` and `g² + 2gk < 4`; for Butterworth `k=√2`, with `g = 2 sin(π fc/fs)`, this requires `fc < 0.173 fs`. It is cheaper for per-sample coefficient updates but mistuned near Nyquist and unstable above that limit [3].
- **Self-oscillation:** a linear SVF at `k=0` is on the stability boundary; a real self-oscillating filter needs nonlinear amplitude limiting and either a tiny excitation/DC or slight negative damping (Zavalishin treats unstable linear circuits as the basis for nonlinear self-oscillating filters [6, §3.13]). Expose self-oscillation as an explicit mode with bounded output, not as `k=0` plus hope.
- **Strudel:** filter envelopes and LFOs are applied to Web Audio `AudioParam`s (`frequency`) or the ladder worklet's `frequency` parameter [helpers.mjs:292-329]. For biquad paths, a-rate LFO worklet output and AudioParam automation can vary per sample; for `ladder`, the processor reads `parameters.frequency[0]` once per render quantum and ignores the rest of the a-rate array, so cutoff modulation is block-rate, not per-sample [worklets.mjs:396-405]. There is no key tracking and no envelope follower.

#### 1.3 Moog ladder / four-pole lowpass

Stilson & Smith's analysis [5] gives the analog ladder prototype as four identical one-pole sections `G1(s) = 1/(1 + s/ωc)` with overall negative feedback gain `k`:

```text
H(s) = G1(s)^4 / (1 + k*G1(s)) = 1 / (k + (1 + s/ωc)^4)
```

- At `s = jωc`, each one-pole section has magnitude `1/√2` and phase `-45°`; four sections therefore have magnitude `(1/√2)^4 = 1/4` and phase `-180°`, i.e. `G1(jωc)^4 = -1/4`. With inverting feedback, this gives negative feedback that peaks at cutoff. As `k → 4`, loop gain approaches 1 and gain at resonance goes to infinity; at `k=4` the filter oscillates at cutoff [5].
- Bilinear conversion of the ladder creates a delay-free loop and cannot be used without an ad-hoc delay; the paper explores delay-free-loop solutions, discrete redesign via root locus, and oversampling as a way to keep constant-Q/high-frequency sweeps stable [5].
- **Strudel ladder worklet** [worklets.mjs:363-426]:
  - Four cascaded nonlinear one-pole stages using `fast_tanh(x) = x(27 + x²)/(27 + 9x²)`, a cheap rational approximation, not a bounded true tanh; for large `|x|` it grows roughly like `x/9`.
  - `resonance = q` (default 1), `k = min(8, q*0.13)`; loop gain 8 is reached around `q≈61.5`; `k=4` around `q≈30.8`. `drive = clamp(exp(driveParam), 0.1, 2000)`; makeup `= (1/drive) * min(1.75, 1+k)`.
  - Cutoff is clamped to `≤ 1 rad/sample` (`≈ 0.159 fs`) [worklets.mjs:399-401]. There is no oversampling, no output limiter, no NaN/finite guard on state, and parameters are read per block (`[0]`). The output is `out = 0.360891*p3 + 0.41729*p32 + 0.177896*p33 + 0.0439725*p34` from delayed stage values before updating states [worklets.mjs:409-420].
  - Because the nonlinearity is applied per stage and the feedback is global, this is closer to a nonlinear "ladder-style" model than a drop-in Moog emulation; for a native engine, oversample 2×–4× (or use ADAA) and use a bounded saturator (true tanh or a rational approximation with proven bound).

#### 1.4 Comb and allpass filters

- **Feedback comb** [7, Feedback Comb Filters]: `y[n] = b0*x[n] - a_M*y[n-M]`; the special case `y[n] = x[n] + g*y[n-M]` models echoes between parallel walls and is stable only if `|g| < 1`. This is the core of Schroeder/Freeverb combs and dub delays. A lowpass damping filter inside the loop makes high frequencies decay faster (Schroeder–Moorer comb) [7, Freeverb].
- **Schroeder allpass** [7, Schroeder Reverberators; 7, Allpass Filters]: `AP_N(g) = (-g + z^-N)/(1 - g z^-N)`, built by combining feedback and feedforward combs. Ideal allpasses are colourless in steady state, but long allpass impulse responses (>~10 ms) sound like dense comb-like echoes and are used as diffusers in series [7, Schroeder Reverberators]. For diffusers, delay lengths are mutually prime or otherwise incommensurate; Dattorro uses two-multiplier allpass lattices, requires coefficient magnitudes below 1 (recommended range 0 to `0.9999999` in q23 fixed point), and notes that coefficients near unity produce local buzzing while zero diffusion corresponds to zero allpass coefficients [9].
- **Strudel** exposes no standalone comb or allpass filter. Web Audio `BiquadFilterNode` can in principle do a second-order allpass, but superdough's filter builder only emits lowpass/highpass/bandpass [superdough.mjs:671-782]. Allpass-like diffusion exists only implicitly inside generated convolution reverb IRs, not as a graph node.

#### 1.5 Formant / vowel filters

- Klatt's formant synthesizer establishes the canonical structure: formant resonators connected in **cascade or parallel**; frication spectra require parallel resonators; formant frequencies are control data sequences varying over time [26, abstract]. For musical vowel filters, parallel banks with independent formant gains are simple and robust; cascade banks give different spectral tilt and interaction.
- Strudel's `VowelNode` is a 5-band parallel bandpass bank [vowel.mjs:4-19,42-86]: it reads a static table of `{freqs, gains, qs}` for `a, e, i, o, u, ae, aa, oe, ue, y, uh, un, en, an, on` (credited to WebDirt), sends the input to all five `BiquadFilterNode`s (`type='bandpass'`, `Q=qs[i]`, `frequency=freqs[i]`), multiplies each by its gain, sums them, and applies a fixed makeup gain of 8 [vowel.mjs:53-66]. `vowel` is a per-event string control; there is no continuous morph between vowel targets.
- The vowel table itself has no further derivation or primary citation in Strudel beyond the WebDirt credit [vowel.mjs:3]; treat it as empirical. The high Q values (40–140) in that table are **linear Q** because Web Audio uses α_Q for bandpass [2, §1.13.2], so the bands are narrow; this is not a typical speech formant bandwidth (typically tens to low hundreds of Hz in Klatt-style synthesis; the table's effective bandwidths vary with frequency).
- Native design: store formant targets as `(frequency, bandwidth or Q, gain, optional phase/polarity)`, interpolate frequencies logarithmically and gains linearly, and either crossfade parallel banks on discrete vowel changes or smooth all formant parameters. If per-voice formant morphing via LFO/automation is desired, make each band's frequency a modulation destination rather than switching whole tables.

#### 1.6 Key tracking, envelope followers, per-sample modulation, oversampling

**Key tracking (common synth feature, but conventions vary).** Official manuals define 0% as no dependency on note; 100% as cutoff moving one-for-one with keyboard pitch around a centre key; intermediate values as partial tracking [25]. Waldorf's Pulse 2 manual uses `+32% = 1:1` on a −64…+63 scale, and Korg's opsix exposes separate slopes below/above the centre key [25]. The design formula is therefore:

```text
cutoff_eff = cutoff_base * 2^( keytrack * (midiNote - centerNote) / 12 )
```

where `keytrack=1` means 100% tracking, evaluated per voice in log-frequency space; different products map percent to that normalized value differently. Strudel has no key tracking; only an explicit cutoff control plus envelope/LFO offsets [helpers.mjs:292-329].

**Envelope follower.** The standard digital detector is a one-pole smoother with `α = e^(-1/(τ fs))`, where attack and release are separate time constants [14]. Peak detection uses `|x|`; RMS uses a low-pass on `x²`; feed-forward or feedback placement changes behavior; log-domain detection is recommended by Giannoulis et al. for smooth gain envelopes [14]. For a modulation source, expose: input/key, detector mode (peak/RMS), attack, release, floor/ceiling, optional `dB` or linear output, and optional sidechain high-pass. A simple decoupled peak detector from [14, Eq. 14] is:

```text
y1[n] = max(|x[n]|, alphaR * y1[n-1])
yL[n] = alphaA * yL[n-1] + (1 - alphaA) * y1[n]
```

Its measured release is roughly `τR + τA`, so use the branching/smoothed variants or calibrate; for compressor gain, the paper recommends a smooth, decoupled peak detector [14]. Strudel has no envelope follower. Its `bmod` is a raw DC-offset bus signal added to a parameter, not rectified or smoothed [modulators.mjs:172-204]; feeding audio through it can drive the target bipolar unless the source is already a smoothed control.

**Per-sample cutoff modulation.** TPT SVF is the safe default [3]; RBJ/direct-form biquads are conditionally unsafe under rapid modulation [2, §1.13.5; 3]; nonlinear ladders should be evaluated at oversampled rate or with ADAA; in a block-based processor, read a-rate modulation arrays per sample rather than only `[0]` (Strudel's ladder is the counterexample [worklets.mjs:396-405]). Frequency modulation should be expressed in the log domain (octaves/semitones) for musical scaling and clamped to `[fmin, f_nyquist*(1-ε)]` after summing; linear Hz LFO depth makes low-cutoff sweeps tiny and high-cutoff sweeps enormous.

**Oversampling and anti-aliasing.** Linear biquads and TPT SVFs do not require oversampling for stability or alias-free response at their own output, but modulation sidebands above Nyquist must be allowed to alias or be band-limited [3]. Nonlinear elements create harmonics far above Nyquist: Zavalishin proves that any non-polynomial/piecewise waveshaper expands the spectrum without bound [6, §6.13]; Parker et al.'s ADAA computes a continuous-time antiderivative and replaces the pointwise nonlinearity with a finite difference, reducing fold-back without raising the sample rate significantly and working inside feedback loops [12]. Kahles et al. evaluated 8× oversampling for hard clipping and found the upsampling filter and decimation filter both matter: zero-order hold is inadequate, linear interpolation equalised with a high shelf is a good upsampler, and the CIC decimator was the only tested decimator with perceptually sufficient suppression across the piano range at 8×; 2×/4× may be acceptable for milder nonlinearities [13]. Web Audio's WaveShaperNode offers `oversample: "none" | "2x" | "4x"` [2, §1.31]. Strudel's custom waveshapers (`shape`, `distort`, transient shaper) and ladder do not oversample [worklets.mjs:258-294,363-426,428-462,1463-1540]. Native engine: default 2×–4× around nonlinear stages, 8× (or ADAA) for hard clipping/folding on sustained tonal sources, with latency reported and compensation applied.

---

### 2. Effect families

#### 2.1 Delay

- **Semantics.** Web Audio defines `DelayNode` as `output(t) = input(t - delayTime(t))`, with the delay time an a-rate AudioParam, maximum set at creation, and a processing latency equal to the delay [2, §1.18]. A DelayNode in a cycle is clamped to a minimum of one render quantum; the spec's graph renderer treats DelayNodes in cycles as cycle breakers, and mutes any remaining cycles without a delay [2, §1.18.2, §2.6]. The spec does **not** prescribe the fractional-delay interpolation algorithm; Web Audio implementations vary. Strudel relies on Web Audio `DelayNode` for both local and orbit delays, so interpolation is engine-defined [feedbackdelay.mjs:2-25; superdough.mjs:880-896,945-952].
- **Stability.** A feedback delay is a comb filter: for pure `g` feedback, `|g| < 1` is required [7, Feedback Comb Filters]. Strudel clamps local feedback to 0.995 and orbit feedback to 0.98 [feedbackdelay.mjs:8-10; superdoughoutput.mjs:53-58]; Dattorro's fixed-point chorus caps feedback at `0.9999999` [10]. A native engine should cap feedback by loop gain margin (e.g. ≤0.95–0.99 in linear gain), include a damping lowpass and DC blocker in the loop, and put a limiter/saturator inside any user-configurable feedback path [20].
- **Fractional delay and interpolation.** For slowly varying delays, JOS recommends linear interpolation as the cheapest option, with first-order allpass interpolation as an equal-cost alternative without gain distortion, especially in near-lossless feedback loops [7, Delay-Line Interpolation]. Lagrange/Farrow interpolators offer higher orders for critical playback; Dattorro shows that linear interpolation under delay modulation is a time-varying low-pass filter, causes high-frequency loss and distortion, and recommends allpass interpolation for transparent chorus/flanger/vibrato; for feedback flanger, high-frequency loss reduces trough depth [7, Delay-Line Interpolation][10].
- **Topologies.** Mono/stereo delay = independent or linked delay lines with tap gains and optional damping; ping-pong = cross-feedback matrix (e.g. input summed to one side, left→right and right→left with gain `g`, or `L' = g*R`, `R' = g*L`), optionally with filtered cross-feed and width control; multi-tap = N read pointers into one buffer with individual gains, pan, filtering, and polarity. Ping-pong topology/head arrangement is a design convention, not a standard; verify loop gain for the full matrix (`|g| < 1` for a 2×2 cross matrix with unity gain per pass). Insert safety damping/DC blocking per loop.
- **Tempo sync.** Strudel's `delaysync` defaults to `3/16` cycle and resolves `delaytime = cycleToSeconds(delaysync, cps)`; local and main paths both use seconds computed from cycle-relative fractions [superdough.mjs:205,514,623]. Native design: store sync as rational beat/cycle durations, resolve to seconds at the render boundary, and decide the hard case of tempo changes while echoes are sounding: either recompute only new echoes (preserve tail rhythm), ramp delay time (pitch-bending tape behavior), or crossfade between two delay times (click-free, rhythmically quantised). Whichever is chosen, make it explicit and deterministic.
- **Strudel gaps:** no ping-pong/cross-feedback, no multi-tap, no independent L/R delay times, no filter in feedback, no interpolation choice; feedback cap is the only explicit safety; local delay/reverb mix is only available inside FX stages, while main delay/reverb are orbit sends with a separate `dry` control [superdough.mjs:880-896,945-996].

#### 2.2 Chorus, flanger, phaser, vibrato, tremolo

Dattorro Part 2 [10] and Zavalishin [6, ch. 11] give the primary theory:

- **Chorus, flanger, vibrato** are delay-modulation effects: `wet(t) = delay(x, D + d*LFO(t))`; the output is dry+wet (chorus/flange) or wet only (vibrato, where sinusoidal delay modulation produces periodic pitch change). Chorus and flanger share the same structure and differ primarily in minimum/nominal delay and feedback: flanging lives in the first ~1 ms region, chorus around several ms to tens of ms [10]. Dattorro's approximate ranges [10, Table 7]:

| Effect | Onset (ms) | Nominal (ms) | Range end (ms) |
|---|---|---|---|
| Vibrato | 0 | minimal | 5 |
| Flange | 0 | 1 | 10 |
| Chorus | 1 | 5 | 30 |
| Doubling | 10 | 20 | 100 |
| Echo | 50 | 80 | — |

- Dattorro's "white chorus" example: nominal delay 400 samples at 44.1 kHz (~9.1 ms), peak excursion ~350 samples (~7.9 ms), LFO ~0.15 Hz, negative feedback and allpass interpolation; stereo uses two circuits driven in quadrature for a moving stereo field [10]. Linear interpolation creates a time-varying low-pass effect; allpass interpolation is preferred for transparent chorus/flangers, and feedback magnitude must stay below the stability limit [10].
- **Phaser vs flanger** [6, ch. 11]: both are "multinotch" filters built as `H(s) = (1 + G(s))/2` plus dry/wet mixing and optional feedback, where `G` is an allpass chain. Notches occur where allpass phase is odd multiples of π, peaks where phase is even multiples of π. In a **phaser**, `G` is a chain of `N` first-order (or second-order) differential allpass sections and notches move when their common cutoff is modulated; `N` allpasses give roughly `N/2` notches/peaks. In a **flanger**, the allpass chain is replaced by a delay, giving the familiar comb. Feedback `k` raises peaks to `1/(1-k)`; negative feedback lowers/widens peaks; dry/wet crossfade is common (Zavalishin uses `y = a*(x̃+ỹ)/2 + (1-a)*x`) [6, §11.6-11.7]. True phasers therefore require dry/wet summation; a single notch without dry sum is not equivalent.
- **Strudel:**
  - `getPhaser` creates an LFO with `depth = sweep*2`, default `numStages = 1`, a **single notch** BiquadFilterNode at `centerFrequency + 282` Hz, `Q = 2 - clamp(depth*2, 0, 1.9)`, and connects the LFO to `filter.detune` (cents) [superdough.mjs:349-369]. The filter is inserted in the serial chain with no parallel dry path and no allpass stages [superdough.mjs:865-879]. So Strudel's "phaser" is a swept notch, and its `phasersweep` acts in cents (±2000 cents = ±2 octaves at sweep=2000) despite being documented as an LFO frequency sweep range [controls.mjs:1425-1438]. `phaserdepth` maps to `Q` [superdoughdata.mjs:89-93].
  - No chorus or flanger is implemented in superdough. `chorus` is still registered and documented in core controls [controls.mjs:898-909] but has no handler in superdough's chain builder; it is a SuperDirt-era control left in the surface vocabulary.
  - Vibrato is implemented as a native `OscillatorNode` → gain (`vibmod * 100` cents) → frequency `detune` [helpers.mjs:388-407], not as delay-line modulation. This is pitch modulation rather than tape-style vibrato; it has no delay-line filtering, but it cannot serve as a bus vibrato/chorus without an oscillator voice.
  - Tremolo is amplitude modulation: an LFO worklet drives a GainNode's gain, base gain is `max(1 - tremolodepth, 0)`, and the LFO call sets `dcoffset: 0`, `curve: 1.5`, `min: 0`, `max: 1` with `depth = tremolodepth`; supports `tremolosync`, `tremoloskew`, `tremoloshape`, `tremolophase` [superdough.mjs:812-843]. A non-obvious consequence: the LFO multiplies the waveform by `depth` before applying `pow(..., 1.5)` and clamping to 1 [worklets.mjs:178-180]. At depth 0.5, peak gain is `(1-0.5) + 0.5^1.5 = 0.854`, not 1; only depth=1 reaches unity peak, and depth>1 clamps base gain to 0 while flattening the waveform top. There is no auto-pan or stereo-offset tremolo.

#### 2.3 Reverb

**Schroeder and Freeverb.** Schroeder's classic reverberator is a series of allpass diffusers plus a parallel bank of feedback combs (with mixing matrix at the output); the allpasses create density/echo diffusion and the combs set decay; JOS quotes Schroeder's 3–4 parallel combs for ~15 peaks/100 Hz at `T60=1s`, delays around 30–45 ms, and open-loop comb gain not exceeding about 0.85 for smooth response [7, Schroeder Reverberators]. Freeverb (Jezar at Dreampoint, public domain) uses four Schroeder allpasses in series and eight parallel lowpass-feedback comb filters per channel, with right-channel delay lengths offset by `stereospread = 23` samples [7, Freeverb]. The lowpass inside each comb makes high frequencies decay faster—"damping" [7, Freeverb]. This is the cheapest credible algorithmic reverb family, with allpass diffusers supplying early density and parallel damped combs supplying decay.

**FDNs.** Jot & Chaigne's feedback delay network is the general recursive structure [7, FDN; 11]. With `N` delay lines of lengths `M_i`, state vector `x`, input `u`, feedback matrix `A = ΓQ`:

```text
x_i(n) = g_i * sum_j Q[i,j] * x_j(n - M_j) + u_i(n)      (per line i, delay M_i)
y_i(n) = x_i(n - M_i)                                      (or selected taps)
```

In vector/z form, `x = Γ Q D x + u`, `y = D x`, with `D = diag(z^-M_i)` [7, FDN].

- **Stability:** JOS proves that `||A||₂ < 1` is sufficient for decay when input is zero; a broad family with guaranteed stability is `A = ΓQ` with `Q` orthogonal and diagonal gains `|g_i| < 1` [8]. For uniform decay time `T60`, per-line gain is `g_i = 10^(-3 M_i / (T60 fs))` (derived from amplitude decay of 60 dB over `T60`); because `M_i` differs, literal `|g|<1` holds for any finite `T60` and the matrix remains contractive if `Q` is orthogonal. In practice, damping filters inside lines break pure orthogonality, so keep extra margin and monitor loop energy.
- **Design axes:** delay lengths should be mutually prime/incommensurate to avoid aligned comb peaks; `Q` mixes lines (Householder, Hadamard, random orthogonal, or dense mixing matrix); per-line lowpass damping makes HF decay faster; input lowpass sets bandwidth; input allpass diffusers add early density; predelay is an optional dry delay before the tank, not a fade-in; slowly modulated delay lengths reduce audible modes/"picket-fence" coloration without changing decay [7][9].
- **Plate topology (Dattorro Part 1)** [9]: four allpass lattice input diffusers → a recirculating "tank" of four more allpass lattices arranged in a global figure-eight feedback loop → multiple output taps (wet only). Knobs are **predelay** (delay line at input), **input diffusion 1/2** (allpass coefficients), **decay diffusion 1/2** (tank allpass coefficients, controlling tail density and tank decorrelation), **decay** (tank gain: "rate of decay"; coefficients near 1 with damping off hold the sound indefinitely), **bandwidth** (input lowpass, high frequencies attenuated before the tank), and **damping** (lowpass in the tank, so high frequencies decay faster) [9]. Table 1 defaults at `Fs=29761 Hz`: decay 0.50, decay diffusion 1 = 0.70, decay diffusion 2 = 0.50 (clamped `decay+0.15` to 0.25–0.50), input diffusion 1 = 0.750, input diffusion 2 = 0.625, bandwidth 0.9995, damping 0.0005, delay-modulation excursion 16 samples [9, Table 1]. Allpass coefficients must remain below 1; the paper recommends 0 to 0.9999999 in q23 and warns that coefficient >1 is unstable, near-unity coefficients can buzz, and zero means no diffusion [9].
- **Plate vs hall** is not a binary algorithm switch: a plate-class sound is densely diffused early with smooth exponential decay and low predelay; a hall-class sound typically uses longer predelay and longer, frequency-dependent decay with more low-frequency build-up. Both can be parameter presets over the same FDN/plate topology; the distinction is acoustic/artistic, not a formal standard. Design practice: expose predelay, size/decay (or RT60), HF damping, low-cut/bass multiplier, diffusion, modulation depth/rate, width, and mix.
- **Convolution vs algorithmic, under sample-free:** Web Audio's `ConvolverNode` computes linear convolution with an AudioBuffer IR; default normalisation is an RMS-power scale (with special true-stereo 4-channel matrix support and half-gain compensation) fixed when the buffer is set [2, §1.17]. Convolution has a fixed impulse response: changing room size, damping or modulation means replacing the IR; the spec warns replacing the buffer may glitch and recommends creating a new ConvolverNode and crossfading [2, §1.17]. FFT block convolution saves CPU but adds input–output delay; Gardner's hybrid direct-form/block-FFT convolver removes that latency at extra cost [28, abstract only]. In a sample-free app, a convolution IR must be generated, not loaded: decaying shaped noise, a modal model, or a velvet-noise representation. Velvet noise is sparse `{-1,0,+1}` noise; even with ~95% zeros it sounds smoother than Gaussian noise, and its convolution is a sparse, multiplication-free sum, making it attractive for synthetic IRs and late-reverb segments [27]. Still, a procedural convolution IR is parameter-static; an algorithmic FDN/plate/Schroeder reverb is the right primary because decay, damping, diffusion and modulation can be varied continuously without regenerating buffers.
- **Strudel's reverb is convolution, not algorithmic.** `createReverb` builds a `ConvolverNode`; without `ir` it calls `reverbGen.generateReverb` with `decayTime=duration`, `totalTime = 1.5*duration` (i.e. -90 dB rather than -60 dB total), `fadeInTime`, `lpFreqStart=lp`, `lpFreqEnd=dim`; `reverbGen` fills independent channels with `Math.random()*2-1` multiplied by exponential decay `decayBase^j`, applies a linear fade-in, then renders the IR through a Web Audio lowpass biquad (`Q=0.0001`) whose cutoff ramps linearly from `lpFreqStart` to `lpFreqEnd` over `decayTime` using an `OfflineAudioContext` [reverb.mjs:26-56; reverbGen.mjs:27-50,88-118,133-135]. If `ir` is provided, a loaded sample is stretched/looped by `adjustLength` into the IR buffer [reverb.mjs:5-24,36-37; superdough.mjs:900-909,956-964] — a sample dependency, not sample-free.
  - Strudel's only reverb controls are `room` (send/wet gain), `roomsize` (decay seconds passed as `duration`), `roomfade` (fade-in time passed as `fadeInTime`, multiplied by sample rate inside `reverbGen`), `roomlp` (initial LP cutoff), `roomdim` (LP cutoff at -60 dB), plus `dry` and optional sample `ir`/`irspeed`/`irbegin` [superdough.mjs:897-930,953-971; controls.mjs:2735-2843]. There is no predelay (fade-in is applied to the start of the IR, whose correlation with predelay is limited), no independent diffusion, damping slope, bass multiplier, modulation or width control.
  - The orbit reverb is regenerated when any of its parameters change; regeneration is asynchronous (callback after `OfflineAudioContext.startRendering`), so a quick change may briefly leave the previous buffer active; shared orbits mean another pattern changing `roomsize` overwrites the shared reverb (docs warn about this) [superdoughoutput.mjs:69-93; website effects.mdx:73-105]. It is also non-deterministic (`Math.random` unseeded) and sample-rate dependent.
- **Jot & Chaigne [11]:** citation/abstract only retrieved (AES e-library). The FDN equations and stability results above are from JOS [7][8]; the original 1991 paper was not read in full.

#### 2.4 Dynamics: compressor, limiter, gate, sidechain ducking

**Compressor theory (Giannoulis, Massberg, Reiss 2012 [14]).** A compressor splits input into a gain stage and a sidechain: level detector → gain computer → smoothing. In dB, with input level `xG`, output level `yG`, threshold `T`, ratio `R`, knee width `W`:

```text
Hard knee (Eq. 3):
  yG = xG                              if xG <= T
  yG = T + (xG - T)/R                  if xG > T

Soft knee (Eq. 4), with the knee distributed equally around T:
  yG = xG                                       if 2(xG - T) < -W
  yG = xG + (1/R - 1)(xG - T + W/2)^2/(2W)      if |2(xG - T)| <= W
  yG = T + (xG - T)/R                            if 2(xG - T) > W
```

- One-pole smoothing uses `α = e^(-1/(τ fs))` for time constant `τ` [14, Eq. 7]. Fixed attack/release applied to a single detector causes level errors and attack/release interaction; decoupled/level-corrected peak detectors or log-domain designs avoid these [14, §2.3].
- The paper's recommended topology is a **feed-forward** compressor with a **smooth, decoupled peak detector** placed in the log domain after the gain computer [14, §5]. Feedback compressors cannot implement true look-ahead or perfect limiting because a ratio of ∞ would require infinite feedback gain [14, §3.1]. Feed-forward limiter gain `g = min(1, T/|x|)` is well-defined.
- RMS detection via `yL²[n] = α yL²[n-1] + (1-α) xL²[n]` is useful for loudness-like level, but a rectangular-window RMS detector introduces `M/2` samples delay; real-time designs approximate with a one-pole on squared input [14, §2.3.1].
- Additional controls found in real compressors: hold, sidechain filtering, look-ahead [14, §1].

**Web Audio `DynamicsCompressorNode`.** Spec behavior [2, §1.19.4]: fixed 6 ms pre-delay (look-ahead) in the main path; **side-chain is not supported**; threshold, knee, ratio, attack, release are all k-rate AudioParams; makeup gain is fixed from threshold/knee/ratio (`fullRangeMakeupGain^0.6`); compression curve is identity → continuous soft knee → linear 1/ratio; output reports gain reduction via `reduction`. Strudel uses this node with threshold default -3 dB, ratio 10, knee 10 dB, attack 5 ms, release 50 ms [helpers.mjs:190-203; superdoughdata.mjs:82-87], so it inherits the 6 ms look-ahead latency and no external sidechain.

**Limiter.** Hämäläinen's peak limiter design [15] explains the standard look-ahead structure: delay the main path by `N` samples, detect over a running maximum of the *future* input window (`max` filter over `N`), compute a gain signal that envelopes the maximum and release smoothly, so `e(n) ≥ |x(n-N)|` and the gain-reduced output cannot exceed threshold. The cost is `N` samples of latency and explicit PDC; it solves overshoot/clipping that plain look-ahead plus low-pass smoothing still permits, and is suitable for interactive systems where input cannot be predicted [15]. A limiter's gain signal can also be linked stereo/multichannel or keyed by another bus. For **true-peak** limiting, sample peak is insufficient: ITU-R BS.1770-5 Annex 2 defines true peak as the continuous-time waveform maximum, estimated by oversampling (4× at 48 kHz with a 48-tap, 4-phase FIR interpolator in the recommendation, with higher oversampling preferred) [17]. So a true-peak limiter either operates on an oversampled signal or includes oversampled detection and applies gain with delay.

**Gate / downward expander.** A noise gate is a downward expander with very high ratio (or infinite ratio) and a range limit. The MathWorks gate specifies threshold, attack time, release time, hold time, and gain smoothing with `α = exp(-log(9)/(Fs*T))` using a 10–90% step definition [16]. Typical product gates add ratio, range (maximum attenuation), and hysteresis (a lower close threshold) so the gate does not chatter when the signal hovers at threshold. Ratio/range/hysteresis and the fast-attack/short-release peak follower used to avoid closing between cycles of low-frequency waveforms are common product/DSP practice (seen in console and DAW gate documentation), not specified by the MathWorks object [16]. A hard gate switches open/closed; a downward expander with ratio `R` reduces level by `(R-1)` dB per dB below threshold, clamped by range. Use clear schema semantics for "attack" vs "release" because product docs differ on whether "attack" means the opening or the attenuation onset [16].

**Sidechain ducking.** A true sidechain compressor/ducking node has a separate key input (mono/stereo sum) feeding the detector; the main path is delayed by any look-ahead. Stereo link the detector (max or RMS across channels) before computing one gain for both channels, otherwise the stereo image moves. For rhythmic ducking from a kick pattern, prefer keying from an audio bus or a dedicated trigger/control signal that the rhythm engine schedules sample-accurately; do not rely on a control-thread timeout (Strudel's current method below). Expose attack (duck depth onset), release/recovery (often called attack in Strudel), depth/range, threshold (if level-driven), key filter/high-pass (e.g. ignore sustained bass so only transients duck), and optional sidechain listen. A "volume ducking" macro can be a modulation routing from an envelope follower on the key bus to the target gain; a true dynamics node is better for ratio/threshold semantics.

**Strudel dynamics gaps:**
- Compressor: native Web Audio node, no sidechain, no look-ahead control (fixed 6 ms), no makeup control, no mix/parallel compression, no gate/limiter/expander [helpers.mjs:190-203; superdough.mjs:845-856].
- `duckorbit`: invoked when an event carries `duckorbit`; `SuperdoughAudioController.duck` calls `Orbit.duck`, which schedules a `webAudioTimeout` callback shortly before `t`, then on the control thread cancels and automates the orbit's output gain: exponential ramp from current toward `clamped(1 - sqrt(depth), 0.01, current)` at `t + onset`, then back to 1 at `t + onset + attack` [superdoughoutput.mjs:102-126,201-220; superdough.mjs:522-524]. Defaults: onset 0, attack 0.1 s, depth 1; minimum attack 2 ms; `depth=1` gives gain floor 0.01 (about -40 dB) [superdoughoutput.mjs:102-120]. This ducks everything on the orbit, including its delay/reverb returns, and uses a fixed envelope shape rather than a detector; it is not sample-accurate under heavy control-thread load and has no ratio/threshold/sidechain-filter semantics. The term "sidechain-like" in docs [controls.mjs:1215-1235] is accurate as an effect, not as an implementation of sidechaining.
- `gate` in core controls is a MIDI control-voltage name, not a dynamics gate [controls.mjs:2435-2436].

#### 2.5 Saturation, waveshaping, distortion, bitcrush

- **Why anti-alias:** waveshaping `y = f(x)` is memoryless but nonlinear; its output spectrum is the convolution of input spectrum with the spectrum of `f`, so a polynomial of order `N` expands bandwidth by `N` and an arbitrary/smooth nonlinearity generally produces unbounded harmonics above Nyquist, which fold back as inharmonic aliasing [6, §6.13; 12]. Hard clipping is the worst common case; tanh/smooth saturation still aliases at high drive; wavefolders/Chebyshev generate rich high-order harmonics. Solutions: oversampling with proper band-limiting filters (up- and down-sampling), ADAA first-order `y[n] = (F1(x[n]) - F1(x[n-1]))/(x[n] - x[n-1])` with `F1 = ∫f` and a branch to `f((x[n]+x[n-1])/2)` when inputs are close, or a combination [12][13].
- **Oversampling filter quality matters.** Kahles et al. studied 8× oversampling for hard clipping at 44.1 kHz; zero-order hold upsampling did not improve aliasing over the trivial case, linear interpolation plus high shelf did, and the CIC decimator was the only tested decimator meeting perceptual thresholds across 27.5 Hz–4.186 kHz [13]. At 2×/4×, use well-designed half-band/allpass/IIR or CIC+compensation filters, measure ANMR or at least alias energy, and account for filter latency.
- **Common shaper families and hazards:** soft algebraic `(1+k)x/(1+k|x|)` (bounded, asymmetric in drive but odd), tanh `tanh((1+k)x)` (bounded, odd), hard `clamp((1+k)x, -1, 1)`, fold `1 - |mod(y+1, 4) - 2|` (unbounded input maps into bounded range, rich aliasing), sine fold, cubic, diode/asymmetric (adds even harmonics and **DC offset**; must DC-block), Chebyshev polynomial waveshaping (controlled harmonic generation but unstable for `|x|>1` unless scaled/clamped). Strudel's nine algorithms and exact formulas are in [helpers.mjs:538-632]: `_scurve`, `_soft = tanh(x(1+k))`, `_hard`, `_cubic`, `_diode` with optional asymmetry, `_asym`, `_fold`, `_sineFold`, `_chebyshev`; the distortion worklet computes `shape = expm1(distort)` and `output = postgain * algorithm(x, shape)` with `postgain` clamped to `[0.001, 1]` [worklets.mjs:428-462]. No oversampling, DC blocker, or output finite guard is applied there.
- **Bitcrush / sample-rate reduction:** Strudel's `crush` worklet quantizes `round(x * 2^(crush-1)) / 2^(crush-1)` (mid-tread, no dither, no anti-alias) [worklets.mjs:224-256]; `coarse` holds a sample for `coarse` samples using `n % coarse < 1`, i.e. nearest-neighbor decimation without a pre-filter [worklets.mjs:192-222]; both read their control values per block. These are intentionally aliased effects. For native, sample-rate reduction is a sample-and-hold controlled by a fractional phase accumulator (for non-integer rates), with optional pre-lowpass and post-lowpass tone shaping; bit reduction can add optional dither or TPDF noise if the design goal is smooth degradation rather than raw aliasing. Document that these are not band-limited.
- **DC:** any asymmetric shaper, rectifier, single-ended saturator, or FM/ring-mod product can create DC; put a DC blocker (Section 5.3) after it, and before any feedback or dynamics stage.

#### 2.6 EQ

- RBJ biquads [1] are the natural implementation. A parametric EQ is a cascade of peaking/shelf bands; a graphic EQ is a bank of peaking bands (often with proportional-Q or constant-Q design); a tone control is low shelf + high shelf. Static EQ bands should be RBJ (or an EQ-specific SVF mix) and should not expose a dry/wet mix by default: summing a filter with its dry signal is not bypass—it changes magnitude response and can create notches/peaks (for allpass, dry+wet is exactly the phaser multinotch mechanism [6, §11.1-11.2]). Use a true bypass/crossfade instead.
- Boosting bands can clip intermediate nodes; maintain headroom or use pre-gain/post-gain auto compensation (common in EQs; specific product convention, not a standard). Show combined response via `H(z)` evaluation for UI/agent validation; Web Audio exposes `getFrequencyResponse` for its biquad [2, §1.13.3].
- Native options beyond RBJ: TPT SVF-based bell/shelves for modulated EQ (stable under sweeps); dynamic EQ (band gain driven by an envelope follower on a key input); multiband compressor (crossover by Linkwitz-Riley filters; linear-phase crossovers add latency and pre-ringing). Linear-phase FFT EQ is possible offline but adds latency and pre-ringing; keep it a separate deliberate node.
- Strudel exposes only LP, HP, BP and a vowel bank; no peaking/shelves/notch/graphic EQ, and `ftype` selector does not offer them [superdough.mjs:671-782; controls.mjs:1779-1794].

#### 2.7 Stereo widening and panning

- **Panning (primary).** Web Audio's `StereoPannerNode` algorithm [2, §6.3.3]: clamp `pan ∈ [-1,1]`; for mono input `x=(pan+1)/2`, `gainL=cos(xπ/2)`, `gainR=sin(xπ/2)`; for stereo input, negative pan computes `x=pan+1` and `L' = L + R cos(xπ/2)`, `R' = R sin(xπ/2)`, positive pan mirrors it (`L' = L cos(xπ/2)`, `R' = R + L sin(xπ/2)`). It is equal-power for mono and a stereo balance/crossfeed for stereo, not a constant-power stereo rotation. Strudel maps `pan ∈ [0,1]` to `-1..1` and uses `createStereoPanner` [superdough.mjs:858-864; controls.mjs:2592-2606].
- **Mid/side width (derived design math, not a cited standard):** with `M=(L+R)/2`, `S=(L-R)/2`, reconstruct `L'=M+wS`, `R'=M-wS` (or equivalently widen the side gain). The mono sum `L'+R' = 2M` cancels `S`, so widening by raising `S` is mono-compatible in the sense that it does not add a new mono signal, but existing out-of-phase side content becomes louder and can cancel when summed; excessive side gain raises peak level and can invert stereo image. Provide a width/mono-sum check and optional bass-mono high-pass on the side path; avoid claiming mono compatibility without testing the actual content. Panner and stereo width must state channel layout; mixing mono into stereo or stereo into mono must follow declared rules (Web Audio's up/down-mix rules are specified in [2, §4]).
- Stereo-linked dynamics/filters preserve image; independent per-channel processing (dual mono) changes image; M/S processing can widen or narrow; any `StereoPanner` after stereo reverb changes dry/wet balance if not gain-compensated. Strudel uses stereo-fixed orbit summing nodes and native StereoPanner nodes; it offers no width control, no M/S, no mono-bass, and no stereo-phase control for LFO/phaser modulation [superdoughoutput.mjs:14-32].

#### 2.8 Tremolo and vibrato

- **Tremolo** is amplitude modulation: `y = x * g(t)`, where `g(t)` normally moves between `1-depth` and `1` (unipolar) rather than multiplying by a bipolar LFO that would invert phase. Waveform shape, skew, phase offset, sync rate, stereo phase offset (e.g. 180° autopan) and depth curve are useful controls. Strudel implements unipolar-style tremolo with a worklet LFO, base gain `max(1 - depth, 0)` and per-sample clamped LFO output; depths >1 are allowed to clip the waveform, explicitly to prevent speaker overload and for more dynamics [superdough.mjs:817-843]. At depth 1, base gain 0 and the LFO output must reach 1 to pass full level; any LFO min/max error makes it quieter. At depth >1, base gain clamps to 0 and peaks are flattened.
- **Vibrato** is frequency modulation. Two implementations: (a) modulate oscillator pitch (cents/FM) directly—clean, no delay, good for synth voices (`vib`/`vibmod` in Strudel [helpers.mjs:388-407]); (b) modulate a delay line's delay time (Dattorro vibrato, 0–5 ms range [10])—works on any signal, but fractional-delay interpolation is required, and adding dry signal turns it into chorus/flange. For a sinusoidal delay LFO `D(t)=D0 + A sin(ωt)`, instantaneous frequency shift is `-dD/dt = -Aω cos(ωt)`; keep `A` small or pitch swings become large. Vibrato depth can be in cents (pitch-domain) or milliseconds (delay-domain); do not conflate the units.

#### 2.9 Pitch shift and time stretch

- STFT phase-vocoder pitch shifting (Bernsee 1999; secondary tutorial with reference C implementation) uses overlapping short-time Fourier frames; phase differences between frames estimate true partial frequencies; peaks/regions are shifted in frequency and the spectrum is resynthesized with phase accumulation; at least 4× overlap (~75%) is recommended to avoid phase-wrapping artifacts and transient smearing, and latency is inherently at least one frame plus overlap-add buffering [24]. Formants shift with pitch by default unless formant preservation is added (not covered by the tutorial's basic method).
- Strudel's `stretch` uses a phase-vocoder AudioWorklet via `OLAProcessor` (FFT 2048, hop 128, i.e. 16 overlaps, ~93.75% overlap), shifts spectral peaks and resynthesizes with Hann windows; the control `stretch` maps `-4..∞` to `pitchFactor = max(0, factor + 1)` (negative values scaled by 0.25) and the engine shifts event start times earlier by a hard-coded 0.04 s to compensate latency [worklets.mjs:579-749; ola-processor.js:1-204; superdough.mjs:457-462; controls.mjs:2981-2997]. That latency offset is a fixed constant, not derived from `fftSize`/`hop` or sample rate, so it is fragile; resynthesis in a shared OLA pipeline also adds transient smearing, and pitch/formant are coupled.
- Native recommendation: treat pitch/time processing as a separate optional category with explicit modes (offline/high-quality vs realtime low-latency), declared algorithm latency, and measured latency compensation. For time stretching without pitch change, WSOLA or phase vocoder with transient handling; for monophonic pitch shift, PSOLA; for general polyphonic audio, phase vocoder or granular. Do not include it in the minimal critical path for rhythm/effects stacking. (Algorithm selection beyond phase vocoder/OLA is design practice; no additional primary papers were read for this track.)

---

### 3. Routing, graph design, and modulation

#### 3.1 What primary sources establish

- **Web Audio graph semantics** [2]:
  - `connect()` supports fan-out (one output to many inputs) and fan-in (many outputs to one input, summed); connecting an AudioNode to an AudioParam converts the signal to mono by down-mixing, sums it with other connected signals, and adds it to the parameter's intrinsic value (including automation) [2, §1.5.5].
  - Cycles are structurally allowed at the API level, but only DelayNodes in cycles act as cycle breakers; a cycle without a DelayNode is muted; a DelayNode in a cycle is clamped to at least one render quantum, and the two ends are evaluated separately [2, §2.6, §1.18.2]. Default render quantum is 128 frames (configurable in 1.1) [2, §2.6]. Sample rates 3 kHz–768 kHz and render quantum sizes 1 sample–6 s must be supported [2, §2.4–2.5].
  - Audio sample format exposed to script is 32-bit float linear PCM; the nominal destination range is `[-1,1]`, and renditions outside that range or NaN/±Inf are **undefined** [2, §5].
  - The spec has no introspection or serialization primitives and no stable set of nodes to serialize [2, §1.1.6].
- **SuperCollider buses/groups** [23]: buses are numbered server resources with a fixed total count after boot; audio and control buses differ in rate; the lowest indices are hardware I/O; clients allocate private buses and pass bus indices to synths; nodes in a Group form a linked list, and groups are used both to control sets of nodes together and to control order of execution. This is a proven model for named buses plus explicit ordering, though the single flat bus index space becomes unwieldy at large scale; a native graph should use symbolic buses/IDs and allocate behind the scenes.
- **Faust block-diagram algebra** [22]: five binary composition operations—sequential `:`, parallel `,`, split `<:`, merge `:>`, recursive `~`. Parallel is associative and places blocks without connections; sequential requires `outputs(A)=inputs(B)`; split/merge require exact multiples; recursive composition introduces an implicit one-sample delay in the feedback path. Compilation checks diagram arity, types, parameter ranges, domain errors and delay bounds; the compiler type-annotates signals (int/real; init/control/sample rate) [22]. This is the strongest primary model for a compact textual surface that compiles to a typed DSP graph.
- **Modulation semantics lesson from Faust** [22]: UI controls (sliders, etc.) run at a slower rate than audio; using them directly in audio-rate formulas causes clicks/abrupt jumps, so Faust's `si.smoo` applies exponential smoothing (unit-DC-gain one-pole lowpass with pole 0.999). Faust's "widget modulation" allows routing an external signal to any named widget through a modulator expression (0-, 1-, or 2-input; default multiply, or `+`, etc.), without rewriting the underlying block. That is a good mental model for native macros/modulation: modulation targets parameters by stable path/label, not by fragile index.

#### 3.2 Graph model and scope

A native graph should distinguish at least:

| Scope | Lifetime/state | Receives | Typical nodes | Why it matters |
|---|---|---|---|---|
| **Voice** | Allocated per note from a pool; reset/reinitialised at note start; released after tail | Per-note pitch, velocity, gate, note-on/off, voice index, seeded RNG | Resonant filters, nonlinear drive, per-voice formant, per-voice envelopes/LFOs, oscillator-level effects | Key tracking, independent saturation, no intermodulation between notes; costs CPU per voice |
| **Track / part** | Persistent across events; one state per track | Pattern events/automation + summed voice outputs | Track EQ, compressor, chorus, insert delay, track-scope LFOs | Shared CPU/state, stable stereo image, musical timing; nonlinear inserts here saturate the whole track |
| **Bus / group** | Persistent; sums child tracks/groups | Summed audio + explicit sends | Bus compressor, tape saturation, shared filters, sidechain key generation | Group processing and headroom control; introduces latency for all descendants; must participate in PDC |
| **Send / return** | Persistent; has tail state; receives sum of sends | Send audio; optional key | Reverb, tempo delay, parallel compression, chorus | Keeps tails across notes; allows shared spatial effects and parallel processing; only one writer of its parameters unless designed for macro control |
| **Master** | Persistent; final stage | Mix bus | Final EQ, limiter/true-peak limiter, loudness/true-peak meter, render tap | Last safety/quality gate; must have deterministic offline/realtime parity |

Design rules that follow:

1. **Per-voice vs per-track/global inserts is a semantic and CPU decision, not an implementation detail.** Put keytracked filters, envelopes, distortion, and formant morphs at voice scope when they must respond per note; put EQ, bus compression, chorus/flanger/phaser and delays at track/bus scope to avoid multiplying cost and to share LFO phase. A preset/schema should make scope explicit (e.g. an instrument's `voice_chain`, a track's `insert_chain`, a bus's `bus_chain`).
2. **Serial and parallel stacks are both first-class.** A chain node is a serial composition; a `stack`/`parallel` node fans the input to N branches and sums their outputs (with per-branch gain/mix optional). This composes recursively and handles "filter after distortion after filter", two filters in parallel, or wet/dry within a branch. Do not force parallel stacks through separate tracks.
3. **Explicit dry/wet and bypass.** Mix parameters lower to parallel dry and wet branches with a declared crossfade law. Linear crossfade (`dry=1-m`, `wet=m`) keeps unity at endpoints but dips in power mid; equal-power (`cos(mπ/2)`, `sin(mπ/2)`) preserves power for uncorrelated paths but raises correlated peaks at `m=0.5`. For time-based/reverb/chorus/phaser effects, mix is musically intended; for EQ/filters, bypass with crossfade is safer than dry+wet [6, §11.7]. Stated latency must be equal on dry and wet branches (or dry delayed), otherwise comb-filtering/phase cancellation occurs.
4. **Sends/returns and bus semantics for Strudel comparison.** Strudel's orbit is an implicit send/return: every event has main dry path plus delay and reverb sends to shared orbit nodes; orbit returns sum back into orbit output; `dry` scales only the direct path; `duck` scales the whole orbit including returns; `bus` is a sum bus with `s("bus")` as a playback source and `bmod` as a modulation reader [superdough.mjs:945-996; superdoughoutput.mjs:19-131,230-235; synth.mjs:369-402]. This is a sensible minimal model but only one FX slot of each type per orbit and no pre/post-fader distinction or multiple returns.

#### 3.3 Feedback loops

- **Static vs dynamic feedback.** A feedback loop must contain at least one sample of delay to be causal (for feedback comb/FDN, this is the delay line itself; for ladder/TPT SVF, delay-free feedback is solved algebraically inside the node [3][5]). At the graph level, allow cycles only if every cycle contains an edge/node with `minDelaySamples ≥ 1` (or the cycle is collapsed into a single stateful node). Otherwise reject with a clear validation error. This matches Web Audio's DelayNode cycle-breaker rule [2, §2.6] but a native sample-level engine should not force a 128-sample minimum for all feedback—only 1 sample, unless the architecture chooses block-based feedback for performance.
- **Loop gain and safety.** For a pure gain loop, `|G| < 1`; for frequency-dependent loops, check the loop gain at all frequencies (or at least enforce a conservative gain cap and place a lowpass + DC blocker + limiter/saturator in the loop). Nonlinear saturation inside a feedback loop bounds amplitude and can create self-oscillation/chaos; make that behavior deliberate and bounded. An allpass or interpolating delay in the loop has unity/phase-dependent magnitude; ensure interpolation doesn't produce gain >1 at any frequency (Dattorro/JOS [7, Delay-Line Interpolation][10]).
- **Sends as feedback.** Sending a bus to its own return (or a return back into a track) creates feedback; Web Audio permits graph cycles only when a DelayNode breaks them [2, §2.6], and Ableton documents routing/PDC edge cases when returns are sent back to audio tracks [21]. Decide whether "feedback send" is allowed only through a delay node with explicit feedback gain; otherwise forbid it to keep validation and PDC manageable. Feedback through a reverb/delay is the normal case and lives inside the effect node, not in the routing graph.
- **Block-based vs sample-level.** In a block engine (Web Audio, 128 frames), a cycle with a DelayNode is one render quantum minimum; that limits comb fundamental frequencies and makes sample-accurate feedback impossible for high-frequency loops [2, §1.18.2]. A native sample-level engine can process delayed feedback with 1-sample lookback, which changes tuning by `fs/M` resolution and must be handled in scheduling (blocks are fine as long as state updates are per sample).

#### 3.4 Signal order and evaluation semantics

- **Explicit order inside chain nodes; commutative sum at fan-in.** `A |> B |> C` is unambiguous; summing branches is mathematically commutative but floating-point addition is not associative, so for deterministic rendering define a fixed branch ordering (e.g. declared order / stable ID order) in the compiled graph. Do not rely on hash-map iteration order.
- **Topological evaluation with SCCs.** Compile the graph to a DAG of nodes plus delayed feedback edges; evaluate in topological order per sample/block, and handle strongly connected components as explicit feedback units with delay state. Within a single node, internal state order is the node's implementation contract. Audio-rate modulation must be evaluated before the destination's sample computation (or use previous-sample modulation explicitly if that is the chosen contract; make it consistent and document it).
- **No implicit serialisation of parallel branches.** A parallel stack's branches are independent; their outputs sum. If one branch introduces latency (lookahead, oversampling filter, FFT), PDC must delay parallel branches to the max latency before summing, otherwise dry/wet comb filtering occurs. Report per-path latency in the compiled graph.
- **Node update atomicity.** Parameter updates and structural changes should be applied at block boundaries (or via lock-free queues); structural changes (adding/removing/reordering nodes) should either be precompiled into a new graph and crossfaded with the old one, or restricted to control-rate boundaries with state preservation rules. Never mutate graph topology from the audio thread.

#### 3.5 Modulation sources, destinations, macros, snapshots

**Sources (first-class, with sample-accurate scheduling):**

| Source | Key parameters | Notes |
|---|---|---|
| LFO | shape, rate Hz or sync division, phase, depth, offset, skew, fade-in, retrigger mode (free/synced/note), polarity | Per-voice or track/global scope. Include random/S&H and smooth random as shapes, not only periodic. Strudel has tri/sine/ramp/saw/square only [worklets.mjs:69-111,154-188; helpers.mjs:123-128]. |
| Envelope | ADSR/AD/ASR, curve per segment, loop, time units (s or sync), retrigger | Strudel has worklet envelope with per-sample attack/decay/release curvature and a target registry [worklets.mjs:1033-1137; modulators.mjs:150-170]. |
| Envelope follower | key input, peak/RMS, attack, release, floor/ceiling, output units | Not in Strudel; needed for filter auto-wah, compressor, sidechain, loudness mapping. |
| Key / velocity / MPE | note number, velocity, aftertouch, per-note CC, pitch bend | Key tracking is a source scaled by note distance from centre [25]. MPE/velocity optional. |
| Random | S&H rate/sync, smooth noise, seeded per voice/track/global, range/distribution | Must be deterministic from a seed plan (see file-format research). |
| Sequencer / automation | step curves, envelopes, recorded lanes, tempo-synced ramps | Independent of note events; resolves Strudel's event-rate limitation noted in its docs [website effects.mdx:107-136]. |
| Macro | named control with range, curve, unit | Maps to many destinations with depths; appears in UI/agent schema. |

**Destinations and mapping:**

- Every numeric parameter may declare `modulatable: true/false` plus a modulation domain. Discrete parameters (filter type, waveform, on/off) should not accept continuous modulation; either disallow or expose explicit crossfade/morph behavior.
- Define modulation summation per destination, e.g. `value = clamp(base + Σ (source_i * depth_i + bias_i), min, max)` in the declared domain. For log-frequency params (cutoff, formant centre, musical frequency), map modulation depth to octaves/semitones; for linear amplitude, mix, Q, feedback, dB gain, times, etc. declare units. Strudel multiplies LFO depth by the target's current value for relative depth and adds directly in target units (Hz for cutoff, Q units for Q, linear pan/gain), with special clamping only for parameters named `frequency` ≥30 Hz [modulators.mjs:40-47,116-148; helpers.mjs:308-329]. That produces inconsistent musical scaling (e.g. Q modulation linear, cutoff modulation linear Hz, no clamp for gain/feedback).
- **Key tracking is not an effect-specific hack**: it is `keytrack_source(note) * depth` routed to cutoff/formant/etc. A voice-scope modulation matrix handles it uniformly [25].
- **Envelope followers on buses** enable sidechain-style routing without a dedicated compressor: follower(key bus) → gain reduction or filter cutoff. A dedicated dynamics node remains better for compression/limiting semantics, but the modulation graph should be able to express "duck a pad filter by the kick envelope" too.

**Macros and snapshots/presets:**

- A **macro** is a named modulation source (with declared range/curve/unit) that fans out to multiple parameters with fixed depths/biases. It is a parameter of its parent scope and is saved/automated like any other.
- A **preset** should mean default values for a node type (e.g. plate reverb defaults). A **patch** should mean a graph fragment plus parameter values (e.g. an instrument/effect rack). A **snapshot/scene** should mean a set of macro/parameter values (and optionally automation state) applied to an existing graph, possibly with smooth interpolation; structural topology changes should be a patch swap/crossfade, not a snapshot.
- Morphing/interpolation rules must be declared per parameter: log for frequencies (Hz↔Hz interpolation in log domain), linear for gains/mix/dB? (actually dB-linear = exponential in linear gain; choose and document), discrete crossfade for enums, tempo-relative for synced times, and no interpolation for booleans/topology. Snapshots should not silently change latency; if a snapshot changes a latency-inducing parameter/mode, report/recompute PDC and handle transition.
- Strudel has no macro/snapshot system in superdough; patterns are code and control values are re-evaluated per event. `.FX()` is a value-level list of stage dictionaries, not a reusable typed patch [pattern/misc.mjs:108-114].

---

### 4. How a music file format should express arbitrary stacks

**Flat lists are insufficient.** A flat list of effect names (e.g. `["lpf", "distort", "lpf"]`) can express a linear chain if ordering is explicit, but it cannot express:

- parallel branches mixed together (`(filter_a || filter_b) -> drive`), nested stacks, or multi-band splits;
- sends/returns and buses shared across tracks without duplicating nodes;
- modulation routing from a source to arbitrary destinations, or macros with multiple targets;
- per-voice vs per-track/global scope distinctions;
- feedback loops with defined delays;
- typed ports and channel layouts; or
- structural sharing of stateful effects vs cloned instances (e.g. one shared reverb vs per-note reverb).

Strudel's `.FX(...)` illustrates the limit: it concatenates stage objects in order and then runs a fixed builder per stage [pattern/misc.mjs:108-114; superdough.mjs:598-931]. Repeating a filter is possible only by creating another whole stage, whose internal order is fixed (gain → LP → HP → BP → vowel → coarse → crush → shape → distort → tremolo → compressor → pan → phaser → local delay/reverb), and there is no parallel-within-stack or send routing inside `FX`.

| Representation | Expresses well | Limits / costs |
|---|---|---|
| Flat list of effect names | Linear chains; repeated order if explicit | No parallel branches, nested stacks, sends, per-node modulation routing, or scope; convenient only for simple inserts (cf. Strudel `.FX()`). |
| Nested tree / block AST | Serial + parallel stacks, nested groups, per-branch dry/wet, local modulators | Shared buses/returns and modulation across distant nodes need named references or a graph layer; a pure tree duplicates shared stateful nodes if expressed naively. |
| Explicit typed graph IR (nodes + ports + edges) | Arbitrary fan-out/fan-in, shared sends/returns, cycles via delayed edges, scopes, stable IDs for modulation/macros | Verbose for humans/agents; requires a naming/authoring layer, compiler, and strong validation; graph diffing is harder than block text. |
| Block-algebra surface compiled to graph IR (proposed) | Compact recursive serial/parallel/split/merge/feedback syntax, lexical scoping, arity/type checking, deterministic lowering; shared buses by name lower to graph nodes | Highest implementation effort: needs parser, symbol/bus resolution, stable IDs, source-to-graph error mapping, and a cache; closest proven precedent is Faust [22]. |

**Recommended two-level representation (design proposal, not a locked spec):**

1. **Authoring surface = compact, strict, non-Turing-complete block/tree syntax** with named definitions and composition operations. Examples of constructs: serial composition (`a |> b |> c`), parallel composition (`a || b`, summed), optional split/merge (N-way multiband), `chain` blocks, `send`/`return` bus blocks, scoped blocks (`voice { ... }`, `track { ... }`, `bus "reverb" { ... }`, `master { ... }`), parameter declarations with units, and modulation clauses. Recursion/feedback must require an explicit `feedback { delay: ... }` or a node with intrinsic delay. This keeps patches diff-friendly and readable for agents and humans; Faust's composition algebra is the closest well-documented precedent [22].
2. **Compiled IR = typed node-and-port graph** (or a tree of graph fragments) with stable IDs, typed ports, parameters resolved to canonical units, modulation edges, scopes/buses, and explicit latency/tail metadata. The compiler checks arity, types, units, domains, cycles, channel layouts, latency compatibility, and unsupported combinations; at render time it topologically sorts and produces a deterministic schedule. If the project format stores the authoring text as canonical (as proposed in the companion file-format research note [31], the compiled graph is a cache/build product, not a second source of truth. If a GUI builds graphs directly, the canonical representation can itself be a typed graph document; do not maintain handwritten text and edited graph as co-equal authorities.

**Typing and units required at node-definition time.** Each node/effect type should publish a schema that includes at least:

- **Audio ports:** input count and channel layout (mono, stereo, N-channel, flexible), output layout, optional sidechain/key input, optional modulation output (for followers/envelopes), `latencySamples` (can depend on parameters, e.g. lookahead/oversampling/FFT), `tailSeconds` or tail model (for offline render length and voice release), and process cost estimate.
- **Parameter schema:** name (stable), type (float/int/bool/enum/string), unit (`Hz`, `semitones`, `cents`, `seconds`, `beats/cycles` rational, `dB`, `linearGain`, `percent`, `linearQ`, `dBQ`, `octaves`, `degrees`, `samples`, etc.), range, default, curve (linear/log/exp/power), whether log-domain interpolation applies, and whether the parameter is modulatable with a modulation domain and clamp. **Name Q semantics explicitly**: RBJ-style linear Q vs Web Audio LP/HP Q-in-dB vs "resonance 0–1" normalized parameter [1][2, §1.13.2]. Do not expose one generic "Q" without type.
- **Enum values and compatibility:** filter type strings, shaper algorithm names, detector modes, quality modes. Unknown enums or unsupported combos (e.g. shelf with no gain, ladder with HP) must be compile errors or explicit fallbacks, not silent changes.
- **Modulation inputs:** each parameter that can be modulated gets a typed modulation port; sources must match signal type (audio-rate vs control-rate, units after depth). Macros have stable paths.
- **Resource/safety declarations:** max delay time, filter max Q/cutoff, feedback loop delay/gain constraints, oversampling factor, channel count changes with latency implications. The validator should reject impossible or unsafe structures and warn about expensive or latency-heavy ones.

**Validation layers (compile-time vs load-time vs runtime):**

| Layer | Checks | Examples |
|---|---|---|
| Parse/type | syntax, symbols, arity, channel/port compatibility, unit compatibility | Faust-style `outputs(A)=inputs(B)` errors [22]; connecting stereo output to a mono-only port; using `beats` where `seconds` required without tempo resolution; unknown node type or param |
| Domain/range | parameter min/max, enum membership, sample-rate-dependent bounds (`fc < fs/2`, delay > 0, ratio ≥ 1) | `cutoff = 0 Hz`, `Q < 0`, `feedback = 1.05` on a pure gain loop, FFT size not power of two; Faust's parameter-range/domain errors are precedents [22] |
| Graph structure | no zero-delay cycles; every feedback cycle has delay/limiter; send/return references exist; send cycles only via delay; scope legality (voice node cannot read a track audio bus unless explicitly allowed) | `filter -> drive -> filter` unrolled serial is fine; `gain -> gain` feedback without delay is rejected; `voice` sending to `master` not allowed |
| Latency/channel | per-path latency, PDC plan, dry/wet branch alignment, channel layout after up/downmix | lookahead limiter in one branch of a parallel stack must delay siblings; 4-channel reverb send from stereo track needs explicit up-mix |
| Resource | estimated CPU/memory at max polyphony, voice pool pressure, delay memory, oversampling cost | per-voice FDN reverb with 10 voices and 8× oversampling should be flagged; huge delay lines rejected/clamped with warning |
| Runtime safety | finite input/state checks, clamp after modulation, DC/denormal guards, feedback energy monitor, NaN reset policy, output limiter | any NaN in state resets that node/state and reports a diagnostic; master limiter/ceiling |

**Canonical unit semantics.** Musical time should be stored as exact rational cycles/beats and resolved to seconds only at the render boundary with tempo; absolute seconds for LFO attack/decay/release or lookahead; frequencies in Hz with optional note-name UI sugar; pitch in semitones/cents; gains in dB or linear with explicit type; mix in 0..1 with declared law; delay sync divisions as rational notes/cycles. This avoids conflating musical cycles with absolute seconds and keeps tempo changes deterministic. For a graph that must be sample-rate independent, node definitions should be written in continuous-time semantics (frequencies, seconds) and compiled per sample rate; FDN delay lengths and modulation depths in samples must be derived from seconds/meters, not hard-coded sample counts (contrast Dattorro's 29.761 kHz table and Strudel's hard-coded OLA sizes [9][worklets.mjs:580]).

**Versioning and determinism.** Node type definitions and graph schema need semantic versions; presets reference node type + version; a project pins engine/library versions or hashes. Randomness in IR generation, S&H LFO, noise, and dither must take a deterministic seed from a declared seed plan. Summation order, denormal handling, and evaluation order are part of the render contract. Graph validation errors should be structured (path, node ID, parameter, expected/actual) so agents can repair them without guessing.

---

### 5. Real-time DSP safety

#### 5.1 Stability and boundedness

| Structure | Stability rule / guard | Source |
|---|---|---|
| RBJ biquad (static) | Poles inside unit circle for standard parameter ranges; clamp `fc ∈ (0, fs/2)`, `Q > 0`; compute in double where needed; do not jump coefficients under audio-rate modulation | [1][2, §1.13.5][3] |
| TPT/ZDF SVF | Stable for `0 < fc < fs/2`, `k > 0`; solve denominator exactly; clamp `g`/frequency at Nyquist; guard `k` near 0 for self-oscillation mode | [3][4] |
| Nonlinear ladder | Feedback gain bounded; saturating states; oversampling/ADAA; finite-clamped input; output gain compensation; avoid unbounded cheap tanh for large drive | [5][worklets.mjs:363-426] |
| Feedback comb/echo | Loop gain < 1; damping and DC blocking inside loop; limiter/saturator for user-controlled feedback; interpolator must not add gain | [7][7, Delay-Line Interpolation][20] |
| Schroeder/Freeverb allpass | Allpass coefficient magnitude < 1; in fixed point use magnitude truncation / headroom | [9][7, Freeverb] |
| FDN | Feedback matrix spectral norm below 1; use `A=ΓQ` with orthogonal Q and `abs(g_i) < 1`; verify with damping filters and modulation; keep DC out of loop | [7][8] |
| Non-linear waveshapers | Bounded function or followed by limiter; DC blocker for asymmetric; oversample/ADAA; gain-stage makeup | [6, §6.13][12][13] |
| Compressor/limiter/gate | Finite detector state; log floor (avoid `log(0)`); sane attack/release coefficients in `(0,1)`; limiter threshold > 0; gate hold duration in samples; look-ahead ≥ 0 | [14][15][16] |
| Any stateful node | Finite check on state; reset to zero on NaN/Inf; bound output; optional block-level CPU watchdog/voice steal | design requirement |

**Self-oscillation is not “free gain”.** A linear filter at infinite Q rings forever in exact arithmetic, but in float it either decays from rounding or grows until saturation. Design self-oscillation explicitly: a nonlinear feedback loop or slight negative damping plus amplitude limiting, with a way to silence/reset, and keep its output bounded (see Zavalishin's discussion of unstable linear prototypes for nonlinear self-oscillating filters [6, §3.13]).

#### 5.2 NaN/Inf and state sanitation

- Sources of non-finite values: `0/0`, `log(0)`, `tan(π/2)` near Nyquist, `exp` overflow, division by feedback denominator `1+g(g+k)` approaching 0, unstable biquads, uninitialized arrays, out-of-range `pow` with negative base, delay reads beyond buffer, user expressions, audio input NaN. Web Audio's AudioParam computation replaces a NaN sum with the parameter's default value [2, §1.6.3], and its biquad section warns that NaN state usually indicates instability [2, §1.13.5]; at the destination, NaN/Inf/out-of-range values are undefined [2, §5.2].
- Required native policy: (a) validate parameters at the graph boundary (finite, in range; clamp or reject); (b) check node inputs for finite numbers (if a node emits non-finite, mark it and reset its state); (c) check state after each block or every sample in feedback-prone nodes (cost tradeoff); (d) reset only the offending node's state and emit a once-per-time-window diagnostic with node path to avoid log spam; (e) define output fallback (silence then recover) so one broken node cannot poison the whole mix. Strudel only applies `nanFallback` to some control values before scheduling (e.g. gain, env) [util.mjs:61-67; helpers.mjs:76-79; superdough.mjs:617,298-299]; worklet states have no finite guard, and `clamp(NaN, ...)` remains NaN in JS [worklets.mjs:299-303].

#### 5.3 DC offset

- DC enters from asymmetric waveshaping/rectification, ring modulation/FM products, uneven allpass/comb loops, envelope-controlled stages, and unbalanced stereo mixes. In feedback loops, DC accumulates and eats headroom; in dynamics detectors, DC biases gain reduction. JOS's standard DC blocker is `y[n] = x[n] - x[n-1] + R*y[n-1]`, with zero at DC and pole at `R`; typical `R` between 0.9 and 1, with `R = 0.995` at 44.1 kHz [20].
- Native policy: insert DC blockers after every asymmetric/nonlinear stage and inside delay/comb/FDN feedback paths; test filter/feedback stability with DC blocker included; use higher cutoff (e.g. 5–20 Hz) for audio-path DC removal and consider very low cutoff for modulation/control signals only if needed. A DC blocker itself is a highpass with a long tail; document its time constant and make it bypassable if strictly zero-phase/DC-preserving processing is required (rare for audio).

#### 5.4 Clipping, headroom, and loudness

- **Internal float is not a license to clip.** Web Audio uses 32-bit float processing and nominal `[-1,1]` destination range; values outside are undefined at the destination [2, §5]. Internal stages should keep headroom (e.g. nominal mix levels well below 0 dBFS, saturators with explicit drive/makeup, per-stage gain staging) and reserve clipping for intentional saturators or a final safety clamp. A final master limiter/true-peak limiter and meter are standard and should be part of the master scope.
- **Loudness and true peak measurement (primary standards):**
  - ITU-R BS.1770-5 (11/2023) defines integrated programme loudness via K-weighting (two-stage pre-filter: head shelving + RLB high-pass), channel-weighted mean-square power, 400 ms gating blocks with 75% overlap, absolute gate -70 LKFS and relative gate -10 dB below the ungated level; 0 dBFS 997 Hz sine in one main channel reads -3.01 LKFS; channel weights 1.0 for L/R/C, 1.41 for surrounds; LFE excluded [17, Annex 1]. True peak is the continuous-time maximum, estimated with ≥4× oversampling at 48 kHz and reported in dBTP [17, Annex 2].
  - EBU R 128 v5.0 (Nov 2023) recommends programme loudness normalization to -23.0 LUFS (live tolerance ±1.0 LU; QC measurement tolerance ±0.2 LU) and maximum true peak level not exceeding -1 dBTP in production (tolerance ±0.3 dB for 20 kHz-bandwidth signals); lower ceilings may be required by distribution/codecs [18]. This is a broadcast production standard; for a general music app, expose loudness/true-peak measurement and targets as settings or presets rather than hard-wiring -23 LUFS for all music. Streaming platform targets vary and were not researched here.
- **Strudel:** no limiter, true-peak meter, loudness meter, or headroom policy in superdough; web export behavior is outside this track's inspected scope. `postgain` is just a final GainNode [superdough.mjs:940-943], and the transient shaper uses `y /= 1 + |y|` soft clip locally [worklets.mjs:1527-1530]. Distortion docs explicitly warn "can get loud" / volume unpredictable [controls.mjs:2869-2887]; this is an admission that loudness safety is not solved.

#### 5.5 Latency compensation

- Web Audio [2, §7.1] lists latency sources: AudioWorklet internal buffering, `DelayNode`, causal phase response of BiquadFilter/IIRFilter, Convolver IR, DynamicsCompressor look-ahead, oversampling WaveShaper, ScriptProcessor buffers, media I/O. AudioWorklet processors can buffer internally; the spec gives no per-node latency-reporting API, so any intrinsic processing delay must be declared by the node definition and tracked by our PDC engine.
- **PDC algorithm (design):** each node declares latency in samples at the current sample rate (or a formula). For each path from a source/track to each merge/send/master destination, compute total latency; at merges and parallel stacks, the slowest path sets the reference, and all faster paths get compensation delay nodes of the difference. Sends/returns: delay dry and other branches to match the wet path's latency. Sidechains/lookahead: the main path must be delayed by the lookahead; if key and main share latency, align them explicitly. Master/export: report total latency and trim the silent prefix in offline renders if the render contract is sample-aligned to musical time; realtime playback keeps the latency in the output stream.
- Ableton's documentation gives the DAW analogue: every track is delayed to match the longest track latency; oversampling/convolution/lookahead devices introduce latency; tempo-synced modulation after latency-inducing devices can be out of sync with the grid; and there are edge cases (return tracks routed back to audio tracks, monitored tracks bypassing compensation) [21]. These edge cases are warnings for native design: define how latency compensation interacts with automation, tempo-synced LFOs, sidechain keys, and monitoring paths. A simple robust rule: PDC shifts audio paths and any transport-synced modulators together at the same scope; parameters that affect latency trigger a recompile/PDC update.
- **Strudel:** only the phase vocoder has explicit latency compensation, hard-coded 0.04 s [superdough.mjs:457-462; worklets.mjs:580]; DynamicsCompressor's 6 ms look-ahead is uncompensated in the per-event chain, so events/tracks with and without the compressor can be misaligned by 6 ms unless compensated elsewhere. Convolution latency is not reported and the per-event chain has no PDC engine [30].
- **Oversampling latency:** half-band/linear-phase up/down filters add latency; minimum-phase IIR oversampling filters trade phase distortion for latency. Whatever is used, latency must be part of the node's declared latency, and parallel dry branches must be delayed or the effect used only in wet-only mode. (Design implication from [13][2, §7.1].)

#### 5.6 Parameter smoothing and zipper noise

- **Problem.** Setting an AudioParam's `.value` directly is not smoothed; Web Audio recommends `setTargetAtTime()` with a small time constant for smooth transitions [2, §7.3]. Faust similarly notes UI controls run slower than audio and recommends `si.smoo` (one-pole exponential smoothing, pole 0.999) to avoid clicks/abrupt jumps [22]. Discontinuities are most audible on gain/mix/pan and on delay time (clicks or pitch zipper), and least problematic inside well-designed time-varying filters (TPT SVF) if parameters vary per sample [3].
- **Smoothing strategy per parameter class (design):**
  - Gain, mix, pan, width, wet/dry: one-pole smoothing with ~5–30 ms time constant, or per-sample linear ramp over a block; for equal-power pan, smooth the pan angle, not the sin/cos gains independently (or recompute gains from smoothed pan per sample).
  - Filter cutoff/Q: for TPT SVF, recompute coefficients per sample or per small block with coefficient interpolation [3][4]; for biquads, interpolate coefficients or avoid fast changes; frequency smoothing in log domain (octaves). Nonlinear ladder: use oversampling/ADAA and moderate coefficient smoothing.
  - Delay time: smoothing must not produce a long pitch glide when a musician wants a new sync delay; crossfade between two read pointers (equal-power/linear over ~10–50 ms), or accept tape-style pitch bend for creative delay; never jump the read pointer sample-to-sample without interpolation/fade.
  - Discrete/enum changes (filter type, waveform, algorithm): do not interpolate enums; crossfade old/new processing paths (5–20 ms) or require a note boundary; reset states deliberately to avoid stale-energy clicks.
  - Feedback/resonance/self-oscillation mode: smooth gain/feedback; clamp slopes; use saturators; prevent step changes crossing instability boundaries without transient guard.
  - Note on/off: envelopes must start/end at zero or use short (≥1–5 ms) declick ramps; voice stealing must fade the old voice before retriggering shared state (Strudel's polyphony steal uses a 0.25 s ramp to zero [superdough.mjs:536-544]).
- **Zipper is also a control-rate issue.** Block-rate coefficient updates (e.g. every 128 frames) without interpolation sound like zipper noise on fast sweeps; per-sample parameter streams (from LFO worklets or automation) plus per-sample coefficient calculation or blockwise interpolation solve it. Strudel's biquad path gets a-rate inputs, but its ladder reads only `[0]` per block [worklets.mjs:396-405]; its `shape`/`crush`/`coarse` worklets also read control parameters once per block [worklets.mjs:212,244,281-284] and therefore zipper/step on fast changes.

---

### 6. Strudel: what exists today and gaps versus a native modular graph

Pinned source: `/home/gec/Projects/Other/strudel` at `b65e402`, `packages/superdough` v1.4.0. This section complements [30] and focuses on DSP/routing semantics.

| Capability | Strudel implementation (path:line) | Native modular graph gap / implication |
|---|---|---|
| **Stacking/ordering** | Per-event chain built from `FX = [...FX, value]`; earlier FX stages run first, outermost value last; each stage executes a fixed internal order; `.FX()` concats stage dicts [superdough.mjs:598-640,642-931; pattern/misc.mjs:108-114]. `registerChainEffect` adds custom sinks (Kabelsalat worklets) into that chain [superdough.mjs:66-69,625-640; kabelsalat/kabelsalat.mjs:26-41]. | No parallel stacks inside a chain, no arbitrary reorder within stage, no duplicate filter/delay in one stage except `24db` cascading two biquads (and each stage adds its own gain), no reusable subgraphs; native needs recursive serial/parallel composition and explicit scopes. |
| **LP/HP/BP filters** | Web Audio BiquadFilterNode; `ftype` = `12db`, `ladder` (LP only), `24db` (two cascaded biquads); per-filter ADSR on cutoff in octaves with `fanchor`; LFO on frequency with Hz/relative depth; Q passed raw to Web Audio [helpers.mjs:261-332; superdough.mjs:671-782]. | Web Audio Q-in-dB trap for LP/HP vs linear for BP; 24 dB is two identical resonant biquads, not aligned Butterworth; no shelf/peak/notch/allpass controls; no key tracking; biquads can be unstable under fast modulation [2, §1.13.2/§1.13.5][3]. |
| **Ladder** | Custom AudioWorklet `ladder-processor`, 4 nonlinear stages, `k=min(8, 0.13*q)`, drive `exp`, per-block `[0]` reads, no oversampling, no finite guard [worklets.mjs:363-426]. | Block-rate modulation, no HP/BP ladder, aliasing/instability risk at high drive/cutoff; native should use oversampling/ADAA, bounded saturator, per-sample cutoff, explicit self-oscillation mode. |
| **Vowel / formant** | 5 parallel bandpass biquads per `vowel` string, gains summed, makeup 8; table from WebDirt, no continuous morph [vowel.mjs:4-19,42-86]. | No continuous formant morph, no source-filter semantics beyond 5 fixed bands, table unverified; native should expose per-band frequency/Q/gain and smooth morph. |
| **Phaser** | `getPhaser`: one notch biquad, LFO → `detune` (cents), Q = 2 − clamp(2*depth,0,1.9), no dry/wet sum, no allpass stages; inserted serially [superdough.mjs:349-369,865-879]. | Not a true phaser; native phaser = N allpass stages + dry/wet (+ optional feedback) [6, ch. 11]; docs mislead about sweep units. |
| **Chorus / flanger** | No superdough implementation; `chorus` control exists in core docs only [controls.mjs:898-909]. | Missing entire modulation-delay family; need fractional delay (allpass/Lagrange), quadrature LFOs, feedback/tone, stereo. |
| **Delay** | `FeedbackDelayNode` wraps DelayNode with feedback gain capped 0.995; local FX delay inline mix, main delay as orbit send with `dry`; feedback clamp 0.98 on orbit; sync via `delaysync` default 3/16 cycle [feedbackdelay.mjs:2-25; superdoughoutput.mjs:53-67; superdough.mjs:880-896,945-952; `delaysync` default :205]. | No ping-pong/cross-feedback, multi-tap, independent L/R times, feedback filtering/damping, interpolation mode, or explicit tempo-change policy; Web Audio DelayNode interpolation is engine-dependent; native needs full delay unit. |
| **Reverb** | ConvolverNode with generated stereo decaying noise IR (`reverbGen`; 1.5× decay time, fade-in, OfflineAudioContext lowpass sweep) or loaded sample IR; regenerated async on parameter change; shared per orbit; controls room/size/fade/lp/dim/dry/ir [reverb.mjs:26-56; reverbGen.mjs:27-50,88-118; superdoughoutput.mjs:69-93; superdough.mjs:897-930,953-971]. | No algorithmic FDN/plate/Schroeder, no predelay/diffusion/damping/EQ/modulation/width; IR regeneration is non-deterministic (`Math.random`) and asynchronous; sample IRs violate sample-free; native engine needs time-varying algorithmic reverb as primary. |
| **Compressor** | Native `DynamicsCompressorNode`, default threshold -3, ratio 10, knee 10, attack 5 ms, release 50 ms [helpers.mjs:190-203; superdoughdata.mjs:82-87]. | No sidechain, no look-ahead control, no makeup/mix, no gate/limiter/expander; fixed 6 ms latency; not enough for "all good stuff". |
| **Ducking** | `duckorbit` schedules gain automation on orbit output via control-thread timeout: floor `clamp(1-sqrt(depth),0.01,current)`, exponential down at `t+onset`, back to 1 at `t+onset+attack` [superdoughoutput.mjs:102-126,201-220]. | Works as rhythmic volume ducking, not signal sidechain; affects all orbit audio incl. reverb/delay returns; not sample-accurate; no threshold/ratio/key filter. Native needs true keyed dynamics + sample-accurate event routing. |
| **Distortion / bitcrush** | 9 waveshaping algorithms in worklet with `expm1(distort)` and clamped postgain; `shape` deprecated algebraic shaper; `coarse` sample-hold; `crush` bit quantizer; no oversampling/DC blocking/finite guard [helpers.mjs:538-632; worklets.mjs:192-294,428-462]. | Aliasing at high drive; no anti-alias/oversampling options; no DC blocker; bitcrush control only per block; native needs selectable oversampling/ADAA, DC blocking, and documented aliasing modes. |
| **EQ / stereo** | Only pan via native StereoPanner (last before phaser/delay); no EQ bands, no width/M/S, no mono-bass [superdough.mjs:858-864]. | Missing basic production EQ/stereo tools; native should have RBJ EQ, equal-power pan, linked stereo processing, width with mono check. |
| **Modulation** | `lfo`/`env`/`bmod` target controls by name through `CONTROL_TARGETS`, with `fxi` index selecting an FX stage; LFO shapes tri/sine/ramp/saw/square; envelope worklet; default target = preceding control; frequency targets clamped when ≥30 Hz; other targets unclamped [modulators.mjs:116-204; superdoughdata.mjs:8-146; controls.mjs:3557-3599; worklets.mjs:69-190,1033-1137]. | Fragile index-based targeting (fxi), no random/S&H LFO, no envelope follower, no key tracking source, no per-destination modulation units/curvature beyond generic depth, no clamp for gain/Q/delay params, no modulatable discrete params; native needs typed modulation matrix with stable node IDs. |
| **Routing** | Per-event serial chain into orbit summing node; orbit has exactly one delay + one reverb + optional DJF, plus optional duck; stereo fixed node; `bus` sum send; `s("bus")` plays a bus through an envelope; `bmod` reads a bus [superdoughoutput.mjs:19-131,178-236; superdough.mjs:945-996; synth.mjs:369-402]. | No per-voice/track hierarchy, no arbitrary buses/groups, no parallel stacks, no multiple returns, no PDC, no graph serialization [2, §1.1.6]. Orbits are global mutable state: concurrent patterns on same orbit overwrite delay/reverb params (documented in [website effects.mdx:73-105]). |
| **Pitch/time** | Phase vocoder worklet via OLA (2048 FFT, 128 hop), `stretch` control; hard-coded 0.04 s latency shift [worklets.mjs:579-749; ola-processor.js; superdough.mjs:457-462]. | Fixed latency offset not linked to sample rate/config; no time-stretch control distinct from pitch; formants shift; native engine should make this optional with declared latency and quality modes. |

**What Strudel does that is worth reusing conceptually:** its compact `lfo`/`env`/`bmod` control vocabulary and "default target = preceding control" authoring ergonomics [controls.mjs:3557-3599]; its 9 distortion algorithms [helpers.mjs:538-632]; the `FX()` stage concept [pattern/misc.mjs:83-114]; integrated `room`/`delay`/`orbit` sends so rhythm patterns do not need manual routing [superdough.mjs:945-996]; and its `s("bus")`/`bmod` idea that any bus can become an input or modulation source [synth.mjs:369-402; modulators.mjs:172-204]. A native graph should preserve these ergonomics while making the underlying model general and typed.

---

## Conflicts

1. **Q units in filters.** RBJ's cookbook and JOS use linear `Q` (`k=1/Q`, `alpha = sin(w0)/(2Q)`) [1][3]. Web Audio's `BiquadFilterNode` uses **dB** Q (`10^(Q/20)`) for lowpass/highpass, linear Q for bandpass/notch/allpass/peaking, and ignores Q for shelves (S=1) [2, §1.13.2, §1.13.5]. MDN and many Strudel docs describe the control simply as "Q factor" [29; controls.mjs:992-1007,1509-1525]. Strudel passes `resonance`/`lpq` raw into Web Audio's Q [helpers.mjs:287-289]. Porting Strudel filter presets to a native linear-Q SVF/biquad requires conversion for LP/HP (`Q_linear = 10^(Q_dB/20)`), while BP/notch Q should not be converted. This is a trap for native schema design.
2. **Shelf slope/Q.** RBJ supports `Q`, `BW`, or shelf slope `S` (S=1 = steepest monotonic) [1]; Web Audio fixes `S=1` and does not use Q for shelves [2, §1.13.5]. Do not assume a `q` parameter has an effect on shelves.
3. **"Single-use fixed effect order" docs vs `.FX()` stages.** Strudel docs say effects occur in a fixed order and are single-use, so `.lpf(100).distort(2).lpf(800)` cannot lowpass→distort→lowpass [website effects.mdx:28-31]. In code, `.FX()` creates multiple ordered stage dictionaries, so each *stage* can contain one of each effect and stages run in order; repeated filter/distort across stages is possible [pattern/misc.mjs:83-114; superdough.mjs:598-599]. The practical rule is "fixed order inside a stage; stage order via FX", not arbitrary stacking; still no parallel.
4. **Phaser docs vs implementation.** Core docs call `.phaser()` "a phaser audio effect that approximates popular guitar pedals" and describe `phasersweep` as an LFO frequency sweep in Hz-like values [controls.mjs:1405-1438]. The implementation is one notch biquad in series, LFO applied to `detune` in cents, no dry/wet sum, and no allpass stages [superdough.mjs:349-369,865-879]; `phaserdepth` is mapped to Q, not mix [superdoughdata.mjs:93]. It is functionally a swept notch, not a guitar phaser.
5. **"Duck = sidechain-like" docs vs implementation.** Docs describe `duckorbit` as creating a "sidechain-like effect" [controls.mjs:1215-1235]; implementation is a scripted gain envelope on the orbit output (including wet returns), triggered by a control-thread timeout, not a detector on an audio key [superdoughoutput.mjs:102-126]. It is a useful rhythmic volume effect but not a sidechain compressor and not sample-accurate at onset under control-thread jitter.
6. **Reverb "room" is convolution, not algorithmic.** Strudel's reverb controls resemble an algorithmic reverb (size/fade/lowpass/dim) but change parameters by regenerating a noise IR asynchronously [superdoughoutput.mjs:69-93; reverbGen.mjs:27-50]. Shared orbits mean concurrent patterns overwrite each other's reverb settings; the docs explicitly warn about this [website effects.mdx:73-105]. The code even comments that regeneration is avoided unless parameters actually changed [superdoughoutput.mjs:85-90].
7. **Generic "Q"/"resonance" naming hides units.** Strudel docs and code expose `resonance`/`lpq`/`bandq` as if they shared one Q scale, while Web Audio applies dB Q to LP/HP and linear Q to BP [2, §1.13.2; helpers.mjs:287-289; controls.mjs:992-1007,1509-1525]. Any native port of Strudel patches must not copy Q values verbatim across filter types.
8. **Feedback-loop limits differ by context.** Web Audio requires a DelayNode in a cycle, with minimum delay of one render quantum [2, §1.18.2, §2.6]; Strudel clamps feedback gain to 0.995 (local) or 0.98 (orbit) [feedbackdelay.mjs:8-10; superdoughoutput.mjs:54-58]; Dattorro caps at 0.9999999 for q23 fixed point [10]; JOS requires `|g|<1` for a feedback comb [7]. These are all "stability" statements under different numeric/architecture assumptions; a native engine needs its own margin based on float precision and any interpolator/filters in the loop.
9. **FDN "Jot & Chaigne" vs JOS derivation.** The original 1991 paper was not read; the FDN equation, stability proof, and orthogonal-matrix formulation here come from JOS's textbook [7][8], not directly from Jot & Chaigne [11]. Treat [11] as a citation-only attribution for the FDN concept.
10. **Plate vs hall not standardized.** Dattorro calls his network plate-class via its topology/behavior [9]; the mapping of "hall" and "plate" to specific parameter ranges/topologies is product/artistic convention, not a standard. Do not present a single "hall" topology as canonical.
11. **Strudel "chorus" docs vs missing implementation.** `chorus` is registered/documented in core controls [controls.mjs:898-909] but not handled in superdough; this is a surface-vs-engine mismatch, not a hidden implementation.
12. **Gating terminology.** MathWorks `noiseGate` calls the gain-down transition "attack" and gain-up "release" in its property description, while most synth/gate products call opening "attack" and closing "release" [16]. Native schema must define semantics rather than copying names.
13. **Web Audio spec version.** The spec cited is W3C Working Draft 1.1 (22 September 2026), not a Recommendation; details such as render quantum configurability and biquad wording may change before finalization. Web Audio API 1.0 (2021) is the current Recommendation-level baseline; the 1.1 draft was used because it has the fuller dynamical/compressor/worklet text.

---

## Not found

- **No primary source for Strudel's vowel formant table** beyond the WebDirt credit [vowel.mjs:3]. Which speaker/recordings/measurement method produced the frequencies, gains and Q values is unknown; values are treated as empirical presets, not a standard.
- **No cited standard for stereo widening or mid/side production rules** (width, bass-mono frequency, mono-compatibility threshold). The M/S math is derived here from the linear transform; Web Audio's panning and channel-mix rules are primary [2, §6.3.3, §4], but "how wide is good" and "where to mono the bass" are design/artistic choices. No universal mono-compatibility limit was verified.
- **No primary source for ping-pong delay topology** (exact head arrangement, cross-feedback ordering). It is a design pattern; only feedback-comb stability/mathematics and general delay interpolation have primary sources [7][7, Delay-Line Interpolation].
- **No standard for resonance 0–1 to Q mapping.** SVF `k=2-2r` (Simper/JOS), `res=0.98` clamp in sst-filters, Strudel's ladder `k=0.13*q`, and synth manuals' resonance knobs differ. The mapping is implementation-defined; only the mathematical effect of `k`/`Q` is shared [3][4].
- **No exact interpolation algorithm required by Web Audio DelayNode.** The spec requires exact delayed audio but leaves the method to implementations [2, §1.18.4]; behavior across browsers may differ.
- **No Strudel native implementation found** for: standalone comb/allpass nodes, chorus, flanger, true multi-stage phaser, key tracking, envelope follower, random/S&H LFO shape, gate, limiter, expander, external sidechain detector, stereo width, M/S processing, per-voice bus routing, PDC, graph serialization. (`chorus` exists as a control name only; `gate` is a MIDI CC name; `duckorbit` is a scripted envelope, not a detector.)
- **No Dattorro full pseudocode/tap tables** were extracted as clean text from [9] (PDF OCR/layout garbled parts of figures and equations); only topology, formulas, parameter table and stability limits were used. For implementation, use the paper's figures/pseudocode directly.
- **No primary paper read on look-ahead limiter true-peak strategy** beyond Hämäläinen [15] and ITU-R BS.1770-5 Annex 2 [17]; a joint look-ahead + true-peak + PDC design was not found in one source and is assembled here from those.
- **No additional primary sources retrieved for WSOLA/PSOLA/time-stretch** beyond Bernsee's phase-vocoder tutorial [24] (secondary); native time-stretch algorithm selection is deferred.
- **No direct full text of Jot & Chaigne [11], Klatt [26], or Gardner [28]**; only abstracts/metadata. Claims attributed to them are abstract-level only, except Klatt's cascade/parallel statement and FDN attribution which are confirmed in abstract/JOS.
- **No platform-specific streaming loudness targets** (Spotify/Apple/YouTube etc.) were researched; EBU R 128 is broadcast and ITU-R BS.1770 is a measurement standard, not a universal music delivery target.
- **No measurements** were run for CPU cost, aliasing spectra, or audible artifacts of Strudel worklets/native prototypes; everything performance-related here is analytic or from cited papers.

---

## Design implications for the native app

Ordered roughly by architectural leverage. These are proposals/recommendations, not decisions.

### 1. Core graph and execution model

1. **Make the typed graph the single runtime truth, with a compact authoring syntax that compiles to it.**
   - Runtime: `Graph { nodes: [{id, type, params, scope, children/ports}], edges, buses, modulationRoutes, macros }` with stable IDs and typed ports. Every node instance has a type signature/version and a schema.
   - Authoring: support nested serial/parallel chains (`|>`, `||` or equivalent) plus scoped blocks (`voice`, `track`, `bus`, `send`, `master`) and modulation clauses; compile to the graph. Do not try to force all patches into either one flat effect list or raw low-level node/edge JSON; let the compiler lower ergonomic block syntax to explicit ports/edges.
   - Cache compiled schedules/PDC/latency/resource estimates by graph hash. Audio thread executes immutable schedule; edits compile a new graph, then swap at a block boundary with a short crossfade (and state-transfer rules where safe).
2. **Implement scopes explicitly and early.** Voice, track, bus/group, send/return, master. Make scope affect node construction, parameter sources (note/velocity/keytrack only at voice scope; transport sync at track/bus/master), state lifetime, CPU pooling, and PDC. Do not allow a voice node to read arbitrary shared buses; allow explicit audio/key inputs only where the schema says so.
3. **Use sample-accurate per-sample processing for stateful audio and feedback; use blocks only as an outer work unit.** In particular, feedback loops with 1-sample delays, time-varying filters, and modulation must update per sample where needed. If an engine processes block-by-block, it still needs a sample loop inside each node and sample-level state lookback; block boundaries are for scheduling/parameter batching, not for delay resolution.
4. **Define deterministic evaluation/summation order.** Topological sort with stable node/branch order; fan-in sums in that order; feedback components topologically isolated. Record block size/oversampling/denormal mode in the render profile for reproducibility.

### 2. Filter suite (v1 priority)

5. **Ship TPT SVF as the primary multimode filter** (`LP, HP, BP, notch, allpass, peak, bell, low shelf, high shelf`) with `g = tan(π fc/fs)`, `k = 1/Q` (or `2-2r` internally), output mixing per JOS Table 1, per-sample coefficient update/optional intra-block interpolation, and clamps. `fc` and `Q` should be modulation destinations in log/octave and log-Q or linear-k domains. Provide a clean "clean/stable" mode and an optional "dirty" mode if nonlinear drive is desired.
6. **Ship RBJ biquads for static EQ and tone control** (LP/HP/BP/notch/allpass/peak/low shelf/high shelf), with explicit `Q` type (linear Q, dB Q, bandwidth BW, shelf S). Prefer cascade of biquads for multi-band EQ; use SVF-based bands for bands whose frequencies are modulated. Implement coefficient computation in double precision and state in float or double depending on measurement; do not expose damped/rapid modulation of RBJ biquads as a headline feature—use SVF.
7. **Ship a nonlinear ladder as a character filter, defaulting to lowpass only (plus optional HP/BP modes with verified tuning), with 2×–4× oversampling or ADAA and a bounded saturator.** Parameterize drive in dB, resonance as 0..1→feedback `k` up to just above oscillation, key tracking and envelope in octaves, and cutoff clamped well below Nyquist. Provide explicit self-oscillation mode with bounded output and a self-test/diagnostic. Do not copy Strudel's `k = 0.13*q`/unbounded fast_tanh/per-block `[0]` behavior.
8. **Add comb and allpass filter nodes** as primitives (not just reverb internals): feedback comb with damping, feedforward comb, Schroeder allpass, first-order allpass `(a + z^-1)/(1 + a z^-1)` for phaser/chorus/fractional delay, with `|a|<1` / `|g|<1` enforcement and DC blockers in feedback loops.
9. **Add formant/vowel as a bank node**: N bandpass resonators (default 5) with per-band frequency, Q/bandwidth, gain, and optional polarity; vowel presets are just tables of these values. Support logarithmic frequency morph, per-band LFO/env modulation, and a smooth initial mode (crossfade or parameter smoothing) rather than switching whole banks.
10. **Make modulation targets and sources first-class**: key tracking, ADSR (per voice and per track), LFO with random/S&H and smooth-random shapes, envelope follower (key input, peak/RMS, attack/release), velocity/MPE, automation lanes, macros. Every modulatable param declares its modulation domain/units; multiple sources sum and clamp at the final domain. Audio-rate modulators evaluated per sample; control-rate modulators evaluated at a declared block size with smoothing.

### 3. Effect family priorities

11. **Delay node family** (mono/stereo/multi-tap/ping-pong): sample-level ring buffer with fractional read interpolation (linear default, switchable allpass/Lagrange for quality); per-tap delay, gain, pan, filter; feedback path with damping lowpass, DC blocker, saturator/limiter and gain clamp; tempo sync as rational beats; delay-time changes via crossfade (default) or tape-style glide. Expose `mix` and `bypass`. Never allow feedback ≥ 1; for cross-feedback matrices check matrix norm/loop gain.
12. **Modulation effects**:
    - Chorus: 2–4 modulated delay voices (5–30 ms base, few ms excursion), quadrature/stereo LFO phases, allpass interpolation, mix/dry, optional feedback (small/negative). 
    - Flanger: short modulated delay (0.5–10 ms), feedback, dry/wet 50/50, optional tone/emphasis; allpass interpolation.
    - Phaser: 4–12 allpass stages (first-order TPT allpasses or SVF-based), LFO on their common coefficient/cutoff, feedback, dry/wet, stereo quadrature LFO; no single-notch shortcut.
    - Vibrato/tremolo/auto-pan: vibrato via pitch modulation (voices) or short delay (bus); tremolo via smoothed unipolar gain; allow stereo phase and tempo sync.
13. **Algorithmic reverb as primary**:
    - Implement a parameterized FDN or plate-class network with 4–8 delay lines (or Dattorro-style figure-eight plate), orthogonal mixing matrix, per-line damping lowpass, input bandwidth lowpass, input allpass diffusion, predelay, decay/T60, size scaling, low-cut/bass multiplier, modulation (slow, per-line, quadrature, allpass or linear interpolation), width, and wet/dry. Expose early/late balance if early reflections are added.
    - Delay lengths derived from seconds/size at runtime sample rate, not fixed sample tables; dilation/prime-length search for incommensurate sizes; loop gains computed with safety margin (`|A|<1`). Include DC blockers and damping in the loop; keep a limiter/safety clamp inside if modulation is aggressive.
    - Make all controls continuously modulatable/smooth (no IR regeneration). Presets "plate", "hall", "room", "cathedral" are parameter sets/topologies, with clear naming that they are models not standards.
    - Convolution can be an optional secondary node taking a *synthesised* IR (seeded decaying noise, velvet-noise-filtered model, or generated modal IR), with explicit latency and parameter-static warning; never load sample IRs or user WAVs in the sample-free build.
14. **Dynamics nodes**:
    - Compressor: feed-forward, log-domain gain computer with soft knee, selectable peak/RMS/decoupled detector, attack/release/hold, optional look-ahead with latency, stereo-link, mix (parallel compression), makeup, threshold/ratio/knee units in dB; explicit sidechain/key input port and optional key filter/high-pass. Do not just wrap a native Web Audio DynamicsCompressorNode; own the algorithm so sidechain/makeup/lookahead are controllable.
    - Limiter: true-peak-aware look-ahead peak limiter (running-max over look-ahead window, smooth attack/release envelope; output ceiling in dBTP; internal oversampling for detection), declared latency, stereo-linked; master instance always available, per-track/bus optional.
    - Gate/downward expander: threshold, ratio, range, hysteresis, hold, open/close times; detector with fast attack/short release; key input; no log(0) or divide-by-zero.
    - Sidechain ducking: true keyed compressor/ducking node; for rhythmic trigger from note events, connect an event-driven control source or audio bus sample-accurately rather than scheduling timeouts.
15. **Saturation/bitcrush**: offer soft algebraic, tanh, hard clip, cubic, diode/asymmetric, fold, sine fold, Chebyshev (with input range guard) as individual waveshaper types or one node with enum + oversampling options (none/2×/4×/8× or ADAA auto), pre/post gain/drive compensation, DC blocker, mix. Bitcrusher: bit depth, sample-rate reduction with fractional phase accumulator, optional dither, optional pre/post filter; mark as intentionally aliasing. Transient shaper (attack/sustain gain) is a useful extra dynamics node; make its envelope followers explicit and stable.
16. **EQ**: multiband RBJ EQ (peak/shelf/HP/LP/notch/allpass bands, with per-band bypass, Q/BW/S type, gain in dB, frequency in Hz), optional TPT SVF bands for modulated filters, optional dynamic bands (band gain modulated by a follower/key), optional linear-phase FFT EQ as a separate offline/latency-declared node. Show combined magnitude/phase response for validation.

### 4. Mixing, sends, panning, and master

17. **Pan and width**: implement equal-power mono pan per Web Audio and a clearly defined stereo balance/pan for stereo sources; add a separate width node (M/S derived) with `width=0..2`, optional `mono_below` frequency (side high-pass), and a mono-sum/mono-compat meter. Do not call width "stereoize" or use Haas delay without warning. State channel layout in every node/port.
18. **Buses and sends**: named buses/groups with sums; track/bus sends to named returns; pre/post-fader option; return gain/pan/mute/solo; sends are linear/equal-power gains (declare law); feedback sends only via delay-guarded paths. Provide multiple returns and per-return output routing; avoid Strudel's single mutable reverb/delay per orbit.
19. **Master chain**: final EQ/glue optional; **true-peak limiter** default on with configurable ceiling (e.g. -1 dBTP default for safety, not a universal loudness target); loudness and true-peak meters implementing BS.1770-5 K-weighting/gating (integrated, momentary, short-term, LRA if desired) and BS.1770 Annex 2 true-peak measurement; export/measurement mode uses the same engine; report measured values, don't silently normalize. Keep raw float master option separate from delivery loudness-normalized renders.

### 5. Modulation, macros, snapshots, and presets

20. **Modulation matrix**: sources and destinations are typed; connection = `{source, destination, depth, bias/offset, unit mode, curve, polarity}`. Sum multiple connections per destination; clamp in destination domain. Prefer stable node IDs/paths over Strudel-style FX indices. For macro controls, fan-out is just multiple modulation routes from one named source.
21. **Presets vs patches vs snapshots**: 
    - Node type presets = default param sets (e.g. "hall" reverb defaults) with version.
    - Patch/rack = typed subgraph + param defaults; can be saved/reused in a library.
    - Snapshot/scene = parameter/macro values over an existing patch, with interpolation rules per parameter domain; scene changes affecting topology/latency are patch swaps with crossfade, not snapshots.
    - Provide deterministic A/B/morph only for continuous params with known interpolation (log freq, linear/dB gain explicitly chosen, discrete crossfade).
22. **Modulation domain table** must be part of the schema:
    - Frequency → octaves/semitones (log), clamp to `[f_min, f_max]`; keytracking and filter envelopes use this domain.
    - Time/delay → seconds (linear for small smoothing) or musical beats (resolved at tempo); delay modulation in flanger/chorus is seconds; synced delay divisions are symbolic/rational and not continuously modulated unless using tape emulation.
    - Gain/mix/width/pan/feedback/Q/ratio/threshold → declared unit; pan angle smoothed; feedback and Q clamped; thresholds in dB; ratio ≥1; delay feedback < limit.
    - Discrete → no continuous modulation; explicit crossfade/morph or ignore with warning.

### 6. Format, validation, and agent ergonomics

23. **Node registry as an agent-readable contract**: machine-readable JSON (or equivalent) listing node type, version, category, ports/channel layouts, params (units/ranges/defaults/curves/enums/modulatable/mod domain), latency formula, tail, cost estimate, safety constraints, description/examples, license/provenance. The engine should expose this registry and validate patches against it. Agents can then compose stacks without guessing units.
24. **Validation should be strict by default, with actionable structured errors**: reject unknown node/param, wrong unit/type, arity/channel mismatch, out-of-domain values, cycles without delay, feedback gain without margin, sidechain missing, zero/negative delay, non-power-of-two FFT, unsupported filter/enum combos. Warnings for latency-heavy or expensive graphs, potential out-of-range modulation, and non-deterministic/no-sample-free nodes. No silent fallback to "triangle" or default sample packs; Strudel's silent fallbacks are convenient live-coding behavior but dangerous for reproducible agent projects.
25. **Units in the surface syntax**: support forms such as `440 Hz`, `-6 dB`, `0.5` linear, `1/8 beat`, `5 ms`, `2 oct`, and use explicit typed fields (for example `q: 2.0 linearQ` or `q_db: 6 dB`) rather than an untyped number for Q. Provide canonicalisation in the compiler and preserve user-facing units in errors/docs.
26. **Feedback loops in the format**: syntax for `feedback`/recirculating blocks requires explicit delay node or `delay` attribute; compiler verifies loop contains delay/limit and computes minimum period; if a high-level `comb`/`allpass`/`fdn` node hides internal feedback, its schema declares internal delay and safety limits. Disallow self-referential macros/modulation unless a 1-block delay is defined.
27. **Latency/tail as first-class format data**: every node declares latency (could depend on params) and tail; the compiled graph reports total latency and per-path latency, and the offline renderer knows how much tail to render/trim. Tests can assert PDC for nested parallel stacks and look-ahead/oversampling nodes.

### 7. Safety, DSP hygiene, and performance

28. **Implement safety primitives once**: `sanitize(x)` (finite check, clamp, optional flush), `dcBlock(state, x, R)` [20], `softClip`/hard limit, `denormalGuard` (FTZ/DAZ per audio thread + state snap) [19], `smoothedParam`, `feedbackGainClamp`, `resetState`. Insert DC blockers in/after nonlinear/asymmetric stages and in feedback loops; insert saturator/limiter before feedback gain in user-controlled loops; check outputs after each node in debug mode and periodically in release.
29. **Denormal handling**: enable FTZ/DAZ on audio worker threads with a scoped guard that restores flags (JUCE's `ScopedNoDenormals`/`disableDenormalisedNumberSupport` is a reference implementation model [19]); add explicit state snap-to-zero at feedback/tail nodes as a portable fallback; note Web Audio's cycle activity threshold uses `2^-126` (~minimum normal float32) as its silence/denormal cutoff [2, §1.5.3]. Guard against NaN in flags/parameters (FTZ doesn't fix NaN/Inf).
30. **Latency and PDC**: compute per-node latency in samples; run PDC at compile; align parallel branches, send dry/wet, sidechain/lookahead, and tempo-synced modulation to the same reference; report total latency; for offline render either trim the compensated latency or keep a documented alignment contract. Verify with impulse tests (parallel dry path + lookahead compressor/limiter/oversampler; send/return reverb).
31. **Smoothing defaults**:
    - All continuous params have a smoothing time default per class (gain/mix/pan ~10–20 ms; cutoff/Q per-sample or coefficient ramp; delay time crossfade ~20–50 ms; tail/large parameter changes ~50–100 ms).
    - Modulated params sum their sources first, then clamp/smooth; avoid smoothing away audio-rate modulation! For a-rate sources, smoothing should be part of the source/path, not a slow global smoother after the sum (or use per-sample coefficient interpolation).
    - Audio-thread code: no locks/allocations/GC, preallocated delay buffers, fixed-size voice pool, tail reclamation; parameter changes via lock-free queue or atomic snapshot; voice stealing with declick fades; FDN/delay memory budgeted per node and voice.
32. **Performance/quality tiers** (proposal):
    - *Draft/live*: TPT SVF, nonlinear ladder without oversampling or 2×, waveshapers 2×/ADAA, FDN 4–6 lines, per-voice effects limited, look-ahead limiter at 2× true-peak detection. 
    - *Balanced*: 2×–4× nonlinear stages, 8-line FDN, chorus 3 voices, 8–12 stage phaser, per-voice filters/drive + track modulation effects.
    - *High-quality/offline*: 8× nonlinear stages or ADAA+oversampling, plate/FDN with more lines and interpolation, true-peak limiter 4×+, long-window LUFS/true-peak analysis; render draft≈final checks.
    (Tier specifics are engineering proposals, not cited facts; Kahles et al. support 8× for aggressive nonlinearity [13].)

### 8. Testing and verification

33. **Unit tests per DSP block**: impulse/step/sine sweeps; frequency response vs analytic/SVF equations; stability at extreme cutoff/Q/feedback; denormal, NaN, DC injection; coefficient modulation at audio rate; self-oscillation boundedness; delay interpolation alias/attenuation vs delay; FDN decay time/damping vs target; compressor static curve vs Eq. 3/4 and attack/release timing; limiter no-overshoot under adversarial peak sequences; true-peak meter accuracy vs reference oversampled signal; gate hysteresis/hold; sidechain timing and stereo linking; PDC in nested parallel/send graphs.
34. **Golden graphs and error-case corpus for agents**: valid/invalid patches (zero-delay cycle, Q-in-dB confusion, unknown unit, feedback>1, stereo-to-mono mismatch, missing sidechain, excessive latency) with expected structured diagnostics; snapshot/serialization round-trip tests; deterministic render hashes for seeded noise/FDN/impulse generation.
35. **Benchmark real-time safety**: worst-case CPU with max polyphony and nested stacks; block overrun behavior; parameter-change bursts (modulation, snapshot morph) without allocations or clicks; graph-hot-swap crossfades; denormal-heavy silent tails.

### 9. Adjacent effect roadmap ("all other good stuff")

36. **Worth scheduling after the v1 core, because they reuse the same primitives:** ring modulation/amplitude modulation and auto-pan (LFO + mixer); multiband compressor and dynamic EQ (crossover or SVF bands + envelope followers); de-esser (band-limited follower on a sibilance band); spectral/frequency-domain effects such as freeze, vocoder, or spectral delay (FFT/frame latency, PDC, offline-quality mode); granular delay/pitch (deterministic grain scheduler + delay interpolation); shimmer reverb (pitch-shift stage in the reverb send/loop; its latency and artifacts need explicit handling); tape/vinyl coloration (modulated delay for wow/flutter, saturation, noise, DC blocking); rotary/Leslie-style Doppler + AM + filtering; and convolution/FIR utilities for synthetic IRs and linear-phase EQ. Each should ship with a schema entry, declared latency/tail, CPU tier, and safety tests before being exposed to agents.

---

## Open questions

1. **Canonical format ownership:** Should effect stacks live in the score DSL as block expressions (compiled to graph IR) or in a separate typed graph/preset library (versioned JSON/text) referenced by the score? This needs alignment with the file-format track; either way, avoid dual authority.
2. **Default scope for each effect in the authoring syntax:** When a user writes `lpf(500) |> drive(6 dB)` on a pattern, is that per voice or per track? Per-voice is musically expected for subtractive synths/key tracking; per-track may be expected for buses. What is the default, and how is the other exposed without verbosity?
3. **Exact filter set for v1:** Is a TPT SVF + RBJ EQ + nonlinear ladder + comb/allpass + formant bank sufficient, or is a dedicated 4-pole transistor/diode model needed at launch? Which ladder feedback mapping (`k` vs resonance curve) and self-oscillation behavior should be the product contract?
4. **Q unit policy:** Do we expose linear Q everywhere and convert legacy dB-Q presets at import, or expose both typed fields? How do we name resonance 0–1 vs Q vs bandwidth so agents don't confuse them?
5. **Modulation depth semantics:** For cutoff/frequency, is depth always in octaves/semitones, or can users also specify Hz depth? For gain, is depth in dB or linear? What is the formula for combining multiple modulators and macros, and how are clamps applied? These choices affect UX, file format, and agent reasoning.
6. **Tempo changes with synced delay/LFO:** Do sounding echoes re-time (tape behavior), keep their original repeats (new echoes only adopt new tempo), or crossfade? How are LFO phases re-aligned when tempo changes? Need an explicit deterministic policy.
7. **Reverb architecture choice:** Start with Dattorro-style plate + FDN hall presets, or a single generalized FDN with plate parameter settings? What is the minimum viable parameter set (predelay, size/decay, damping, diffusion, bass, modulation, width, mix) and CPU budget per instance? Is synthetic-IR convolution needed at all in v1?
8. **Sidechain/key representation:** Is a sidechain an explicit second audio input port on dynamics nodes, a named bus reference, or both? How do rhythm/event triggers (e.g. kick note-on) become a sample-accurate key signal without going through audio-rate generation? Should event-driven ducking be a separate control signal type?
9. **Feedback send policy:** Are user-level feedback sends (return→track) allowed only through a delay, or are sends strictly acyclic (feedback lives only inside effect nodes)? The answer affects graph validation, PDC, and stability guarantees.
10. **Latency policy for live vs render:** Is PDC always applied to live playback (adding latency to faster paths), or only to offline render? What is the maximum acceptable total latency, and which nodes are allowed in low-latency monitoring paths? How do tempo-synced modulators behave when latency changes?
11. **True-peak/loudness defaults:** Should the master always include a true-peak limiter at e.g. -1 dBTP, or only warn? Should there be a default LUFS target for playback/export, or only measurement and user-selected targets? What oversampling factor/quality for real-time true-peak detection vs offline?
12. **State handling on parameter/graph transitions:** When a filter type or shaper algorithm changes, do we crossfade old/new nodes, reset state, or map state (and how)? When a voice is stolen, do all per-voice nodes reset? What is the deterministic reset-to-silence policy?
13. **Snapshot interpolation:** Which parameters can be morphed, and in what domain? Are structural changes (changing reverb type, adding a filter) allowed in a scene, or must they be separate patches with crossfades? 
14. **Denormal policy across platforms:** Is FTZ/DAZ allowed in render (potential differences vs strict IEEE)? If bit-identical cross-platform render is a goal, snap-to-zero thresholds and math modes must be pinned; if not, document the render tier. (See file-format determinism research.)
15. **Time-stretch/pitch-shift scope:** Is `stretch`/vocal pitch shifting needed in the native core, or can it be deferred/optional? If included, what quality/latency trade-off and which algorithm(s) (phase vocoder, WSOLA, PSOLA) are acceptable, and how are formants handled?
16. **Strudel compatibility:** Should native presets transparently import Strudel patterns (`lpf`, `lpq`, `room`, `delay`, `phaser`, `distortion`)? If so, do we emulate Strudel's Web Audio Q-in-dB semantics, its convolution reverb sound, its fixed chain order, and its bugs/quirks? Compatibility needs a defined boundary (syntax/controls vs exact sound).

---

## References


### Local pinned source (primary evidence of Strudel behavior)

Pinned at `/home/gec/Projects/Other/strudel`, git `b65e402426a1f95ee460d12dfd3f9b61c5793eaa` (2026-12-26), `packages/superdough` v1.4.0 (repo 0.5.0). Read 2026-12-27.

- `packages/superdough/superdough.mjs` — chain/FX construction `:598-640,642-931`, filters `:671-782`, vowel `:784-788`, effects `:790-930`, postgain/sends/routing `:933-996`, modulators `:998-1043`, delay sync `:205,514,623`, phaser `:349-369`, pan `:858-864`, polyphony steal `:536-544`, phase-vocoder latency shift `:457-462`, defaults/control registration `:191-267`.
- `packages/superdough/helpers.mjs` — compressor `:190-203`, ADSR/Param helpers `:62-121,243-260`, filter construction/envelopes/LFO `:261-332`, vibrato `:388-407`, shaper functions `:538-632`, distortion selection `:615-632`.
- `packages/superdough/worklets.mjs` — LFO `:114-190`, coarse/crush/shape `:192-294`, two-pole/DJF `:296-361`, ladder `:363-426`, distort `:428-462`, phase vocoder `:579-749`, envelope `:1033-1137`, transient shaper `:1463-1540`; `fast_tanh` `:29-32`; block-size constant `:9`.
- `packages/superdough/ola-processor.js` — OLA phase-vocoder wrapper `:1-204`.
- `packages/superdough/vowel.mjs` — formant table `:4-19`, node `:42-86`.
- `packages/superdough/feedbackdelay.mjs` — feedback delay `:1-29`.
- `packages/superdough/reverb.mjs` — reverb wrapper `:1-56`; `reverbGen.mjs` — generated IR `:27-50`, gradual lowpass `:88-118`, PRNG `:133-135`.
- `packages/superdough/superdoughoutput.mjs` — Orbit/delay/reverb/duck `:19-131`, output/merge `:133-176`, controller/duck/bus `:178-236`.
- `packages/superdough/modulators.mjs` — LFO/env/bus modulator connections `:116-204`, target/range helpers `:35-88`.
- `packages/superdough/superdoughdata.mjs` — control-to-node/param targets `:8-146`.
- `packages/superdough/synth.mjs` — `bus` source `:369-402`.
- `packages/superdough/util.mjs` — note/frequency helpers and `nanFallback` `:23-78`.
- `packages/pattern/misc.mjs` — `Pattern.prototype.FX` `:83-114`.
- `packages/core/controls.mjs` — effect/control docs: `chorus` `:898-909`, `crush`/`coarse` `:1092-1108`, `duckorbit` `:1215-1256`, phaser docs `:1405-1473`, filters `:1509-1525,1779-1807`, `orbit`/`bus`/`pan` `:2544-2606`, `room*` `:2735-2843`, shape/distort `:2869-2939`, compressor `:2941-2964`, stretch `:2981-2997`, vowel `:3041-3057`, modulate/lfo/env/bmod `:3557-3749`, `gate` (MIDI name) `:2435-2436`.
- `packages/kabelsalat/kabelsalat.mjs` — custom chain effect worklet `:26-41`.
- `website/src/pages/learn/effects.mdx` — Strudel docs fixed effect order/single-use claim `:28-57`, orbit single reverb/delay warning `:73-105`, event-rate limitation `:107-136`.

### Primary web sources and standards (read 2026-12-27)

1. Robert Bristow-Johnson, *Cookbook formulae for audio EQ biquad filter coefficients* (RBJ Audio-EQ-Cookbook), musicdsp.org, created 2005-05-04; linked text `Audio-EQ-Cookbook.txt`. https://www.musicdsp.org/en/latest/Filters/197-rbj-audio-eq-cookbook.html and https://www.musicdsp.org/en/latest/_downloads/3e1dc886e7849251d6747b194d482272/Audio-EQ-Cookbook.txt
2. W3C, *Web Audio API 1.1*, W3C Working Draft 22 September 2026. https://www.w3.org/TR/webaudio-1.1/ — cited sections §1.1.6 (no serialization), §1.5.3/§1.5.5 (lifetime/connect/cycles/fan-in), §1.6.3 (AudioParam computation/NaN), §1.13 (BiquadFilter: Q units, cookbook formulas, automation warning), §1.17 (Convolver), §1.18 (DelayNode/cycle clamp), §1.19.4 (DynamicsCompressor processing), §1.30/§6.3.3 (StereoPanner), §1.31 (WaveShaper oversample), §1.32 (AudioWorklet), §2.4–2.6 (rates/render quantum/cycle breakers), §4 (channel mixing), §5 (signal format/rendering), §7.1/§7.3 (latency/AudioParam smoothing).
3. Julius O. Smith III, *Digital State-Variable Filters* (online book, CCRMA), copyright 2026-10-13. https://ccrma.stanford.edu/~jos/svf/ — subsections "Solving the Delay-Free Loops", "Output Mixing: Nine Filter Types", "Stability and Tuning", "Chamberlin Form: Forward and Backward Euler", "Time-Varying Behavior" (Tables 1 and 3).
4. Andrew Simper, *Solving the continuous SVF equations using trapezoidal integration and equivalent currents*, Cytomic technical paper, 2013 (updated 2016), https://cytomic.com/files/dsp/SvfLinearTrapOptimised2.pdf — direct PDF could not be retrieved (empty/blocked from this environment); equations and claims attributed via JOS [3]. Implementation reference actually read: Surge Synth Team, `sst-filters`, `include/sst/filters/CytomicSVF.h`, https://raw.githubusercontent.com/surge-synthesizer/sst-filters/main/include/sst/filters/CytomicSVF.h (clamps, coefficient smoothing, state update).
5. Tim Stilson and Julius O. Smith, *Analyzing the Moog VCF with Considerations for Digital Implementation*, Proc. ICMC 1996, pp. 398–401. https://ccrma.stanford.edu/~stilti/papers/moogvcf.pdf
6. Vadim Zavalishin, *The Art of VA Filter Design*, rev. 2.1.2 (14 February 2020), 520 pp. Read from https://www.discodsp.net/VAFilterDesign_2.1.2.pdf (also mirrored at https://producer.news/files/VAFilterDesign_2.1.2.pdf) — cited §3.13 (instantaneously unstable feedback), §6.13 (antialiasing of waveshaping), ch. 11 (multinotch filters, phaser/flanger, feedback, dry/wet), ch. 2.7/2.16.
7. Julius O. Smith III, *Physical Audio Signal Processing* (online book, W3K/CCRMA, 2010; copyright 2026-08-21) — combined reference for subsections: "Feedback Delay Networks (FDN)", https://ccrma.stanford.edu/~jos/pasp/Feedback_Delay_Networks_FDN.html ; "Schroeder Reverberators", https://ccrma.stanford.edu/~jos/pasp/Schroeder_Reverberators.html ; "Freeverb", https://ccrma.stanford.edu/~jos/pasp/Freeverb.html ; "Feedback Comb Filters", https://ccrma.stanford.edu/~jos/pasp/Feedback_Comb_Filters.html ; "Allpass Filters", https://ccrma.stanford.edu/~jos/pasp/Allpass_Filters.html ; "Delay-Line Interpolation", https://ccrma.stanford.edu/~jos/pasp/Delay_Line_Interpolation.html ; "Lagrange Interpolation", https://ccrma.stanford.edu/~jos/pasp/Lagrange_Interpolation.html
8. Julius O. Smith III, *Physical Audio Signal Processing* — "FDN Stability", https://ccrma.stanford.edu/~jos/pasp/FDN_Stability.html
9. Jon Dattorro, *Effect Design, Part 1: Reverberator and Other Filters*, J. Audio Eng. Soc. 45(9):660–684, September 1997. https://ccrma.stanford.edu/~dattorro/EffectDesignPart1.pdf
10. Jon Dattorro, *Effect Design, Part 2: Delay-Line Modulation and Chorus*, J. Audio Eng. Soc. 45(10):764–788, October 1997. https://ccrma.stanford.edu/~dattorro/EffectDesignPart2.pdf
11. J.-M. Jot and A. Chaigne, *Digital Delay Networks for Designing Artificial Reverberators*, Proc. 90th AES Convention, Paris, February 1991, Preprint 3030. AES e-library record: https://www.aes.org/e-lib/browse.cfm?elib=5663 — **abstract/citation only retrieved**; FDN math here is from [7][8].
12. Julien D. Parker, Vadim Zavalishin, Efflam Le Bivic, *Reducing the Aliasing of Nonlinear Waveshaping Using Continuous-Time Convolution*, Proc. DAFx-16, Brno, 2016, pp. 137–144. https://www.dafx.de/paper-archive/2016/dafxpapers/20-DAFx-16_paper_41-PN.pdf — abstract and CCRMA ADAA summary (https://ccrma.stanford.edu/~jos/wiki/virtual_analog/concepts/antiderivative-antialiasing.html) read; PDF body download failed in this environment, but the abstract states the method and claims used.
13. Julen Kahles, Fabian Esqueda, Vesa Välimäki, *Oversampling for Nonlinear Waveshaping: Choosing the Right Filters*, J. Audio Eng. Soc. 67(6):440–449, June 2019, DOI 10.17743/jaes.2019.0012. https://aaltodoc.aalto.fi/items/3d3a2f3d-022a-4b48-98a5-a172c79dfb7a — abstract and conclusion text retrieved.
14. Dimitrios Giannoulis, Michael Massberg, Joshua D. Reiss, *Digital Dynamic Range Compressor Design—A Tutorial and Analysis*, J. Audio Eng. Soc. 60(6):399–408, June 2012. https://joshreiss.github.io/documents/2012/GiannoulisMassbergReiss-dynamicrangecompression-JAES2012.pdf
15. Pekka Hämäläinen, *Smoothing of the Control Signal without Clipped Output in Digital Peak Limiters*, Proc. DAFx 2002. https://mediatech.aalto.fi/~pjhamala/dafx2002/dafx_hamalainen.pdf
16. MathWorks, *noiseGate — Dynamic range gate* (System object documentation; threshold, attack, release, hold, smoothing equations). https://www.mathworks.com/help/audio/ref/noisegate-system-object.html — official product documentation, read via search excerpt.
17. ITU-R Recommendation BS.1770-5 (11/2023), *Algorithms to measure audio programme loudness and true-peak audio level*, approved 2023-11-22. https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en — Annex 1 (loudness algorithm, K-weighting, gating), Annex 2 (true peak). Document text read via https://pforret.github.io/leqm-nrt/leqm/R-REC-BS.1770-5-202311.pdf
18. European Broadcasting Union, *EBU R 128 v5.0: Loudness normalisation and permitted maximum level of audio signals*, November 2023. https://tech.ebu.ch/publications/r128/ and https://tech.ebu.ch/docs/r/r128v5_0.pdf
19. JUCE documentation, `juce::FloatVectorOperations` (`disableDenormalisedNumberSupport`, `enableFlushToZeroMode`, FTZ/DAZ) and `juce::ScopedNoDenormals`. https://docs.juce.com/master/classjuce_1_1FloatVectorOperations.html and https://docs.juce.com/develop/classjuce_1_1ScopedNoDenormals.html
20. Julius O. Smith III, *Introduction to Digital Filters with Audio Applications* (online, September 2007 edition; copyright 2026-08-21), "DC Blocker". https://ccrma.stanford.edu/~jos/filters/DC_Blocker.html
21. Ableton, *Delay Compensation FAQ* (help.ableton.com) and *Live 12 Reference Manual*, "Working with Instruments and Effects" §24.3 Device Delay Compensation. https://help.ableton.com/hc/en-us/articles/209072409-Delay-Compensation-FAQ and https://www.ableton.com/en/live-manual/12/working-with-instruments-and-effects/ — official product documentation.
22. Faust Documentation (Grame), *Faust Syntax* and *Error Messages*, copyright 2020–2026. https://faustdoc.grame.fr/manual/syntax/ and https://faustdoc.grame.fr/manual/errors/ — block-diagram algebra, arity rules, type/range annotations, smoothing (`si.smoo`), unit metadata, widget modulation.
23. SuperCollider documentation, `Bus` and `Group` class help. https://doc.sccode.org/Classes/Bus.html and https://doc.sccode.org/Classes/Group.html
24. Stephan M. Bernsee, *Pitch Shifting Using The Fourier Transform*, Zynaptiq blog, 21 September 1999. http://blogs.zynaptiq.com/bernsee/pitch-shifting-using-the-ft/ — **(secondary tutorial, reference implementation)**.
25. Official product manuals for key tracking conventions: Korg, *minilogue xd Owner's Manual* (KEYTRACK 0/50/100%, centered on C4; 100% = cutoff changes at keyboard pitch rate); Waldorf, *Pulse 2 User Manual* (Keytrack −64…+63, +32% = 1:1, reference E3/note 64; self-oscillation tuning); Korg, *opsix native Owner's Manual* (K. Track center key, low/high slopes ±1.00). Read via search excerpts on 2026-12-27: https://cdn.korg.com/us/support/download/files/1362ee55daa0ec780da684b9ad9ad99b.pdf ; https://imagescdn.juno.co.uk/manual/446342-01U.pdf ; https://storage.korg.com/korgms/support/opsix_native/opsix_native_OM_E.pdf
26. Dennis H. Klatt, *Software for a cascade/parallel formant synthesizer*, J. Acoust. Soc. Am. 67(3):971–995, 1980, DOI 10.1121/1.383940. https://pubs.aip.org/asa/jasa/article-abstract/67/3/971/787172/ — **abstract only retrieved**.
27. Vesa Välimäki, Bo Holm-Rasmussen, Benoit Alary, Heidi-Maria Lehtonen, *Late Reverberation Synthesis Using Filtered Velvet Noise*, Applied Sciences 7(5):483, 2017 (open access), https://www.mdpi.com/2076-3417/7/5/483 (PDF read). Also cites Karjalainen & Järveläinen, "Reverberation modeling using velvet noise", AES 30th Int. Conf., 2007.
28. William G. Gardner, *Efficient Convolution without Input-Output Delay*, J. Audio Eng. Soc. 43(3):127–136, 1995. Record: https://www.aes.org/e-lib/browse.cfm?elib=7957 — **abstract only retrieved**.
29. MDN Web Docs, *BiquadFilterNode*, last modified 2025-06-23. https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode — cited only for the surface description of Q; the normative spec [2] takes precedence for formulas and units.
30. (Cross-reference, not an external source) *Strudel Audio Engine: superdough + @strudel/webaudio*, local research note `docs/research/strudel-audio-engine.md`, 2026-12-27.
31. (Cross-reference, not an external source) *File-based Project Storage, Determinism, Caching, and Export for an Agent-Iterated Music System*, local research note `docs/research/file-formats-determinism.md`, 2026-12-27.

**Source-access caveats**

- Simper's Cytomic PDF [4], Parker et al. full PDF [12] (abstract + CCRMA summary only), Jot & Chaigne [11], Klatt [26], and Gardner [28] were not read in full; each limitation is noted where cited.
- MathWorks [16] and the key-tracking manuals [25] were read through search excerpts of official documentation, not full manual downloads; they support product conventions and terminology, not universal standards.
- No external network access to Strudel's Codeberg was used in this track; all Strudel claims are from the pinned local checkout.
- Web Audio API 1.1 is a Working Draft (2026-09-22); re-verify section numbers and formulas against the current spec/Recommendation before implementation.
