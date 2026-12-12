# STS: Wavelet Notebook 08, Reality

## Goal

Create an eighth Jupyter Python notebook that combines the previously studied signal phenomena into one synthetic measured-data record.

The notebook should test whether a learner can interpret a complicated CWT scalogram using the visual intuition developed in Notebooks 01–07.

The synthetic record must contain known ground truth, but the ground truth should initially be hidden. The learner should first examine the measured signal and CWT, form an interpretation, and only then reveal what was deliberately placed in the signal.

This notebook is not intended to introduce another wavelet concept or another signal phenomenon.

Its central question is:

> **Can we read the history of a realistic, imperfect oscillatory signal from its CWT representation?**

---

## 1. Notebook

Create:

`Wavelet08_Reality.ipynb`

Do not modify Notebooks 01–07.

Preserve their established:

- visual style;
- plotting conventions;
- CWT configuration;
- normalized-frequency axis;
- interactive Matplotlib support;
- vertically aligned original-signal and CWT plots;
- deterministic random-noise behavior.

---

## 2. General signal definition

Use:

- `N = 10000`
- sample index `n = 0 ... N-1`
- one primary oscillatory signal;
- additive Gaussian measurement noise;
- fixed random seed;
- several deliberately introduced events.

Construct the signal through a clearly separated process:

1. define the primary instantaneous frequency;
2. accumulate the primary phase;
3. generate the primary oscillation;
4. apply the intentional phase jump;
5. add the temporary secondary-frequency component;
6. add isolated spikes;
7. add deterministic Gaussian measurement noise.

Keep these stages visible and understandable in the notebook code.

Do not hide signal construction inside an unnecessarily complicated class or framework.

---

## 3. Fixed scenario rather than many controls

Unlike the earlier exploratory notebooks, Notebook 08 should begin with a **carefully designed, fixed scenario**.

Do not provide sliders for every event parameter in the initial version.

The purpose is no longer to explore one parameter independently. It is to inspect an unfamiliar-looking record and diagnose what happened.

Store important scenario parameters together in one clearly labeled configuration section near the beginning of the notebook so they can be edited later if desired.

Use one main interactive control:

- **Reveal ground truth**

Default: **off**

Optional display controls may be provided for:

- show clean signal;
- show event markers;
- show true primary frequency;
- show true secondary frequency.

However, all ground-truth-related displays must default to **off**.

---

## 4. Primary oscillation

Generate a primary signal with adjustable constants defined in the configuration section:

- primary amplitude `A1`;
- initial phase `phi0`;
- initial normalized frequency.

The primary oscillation must exist throughout the entire 10,000-sample record.

Its frequency history should include distinct regions that combine behavior studied previously.

---

## 5. Primary-frequency history

Construct a continuous primary-frequency function with the following broad sequence:

### Region A: constant frequency

Begin with a stable, constant-frequency oscillation.

This gives the learner an initial reference region.

### Region B: slowly drifting frequency

Over a later interval, let the primary frequency change smoothly and linearly.

Preserve phase continuity by generating phase from the accumulated instantaneous frequency.

### Region C: another stable region

After the drift, include a period of stable frequency so that the end of the drift can be recognized.

### Region D: sudden frequency jump

At a later known sample, introduce one abrupt frequency jump.

The phase must remain continuous through this frequency jump.

### Region E: final stable region

After the jump, continue with another constant-frequency interval.

The exact region boundaries and frequencies should be selected so that:

- every region is long enough to inspect;
- the drifting-frequency region is clearly distinguishable from the sudden jump;
- all frequencies remain within the useful range already established by the previous notebooks;
- no event is placed too close to the global signal boundaries.

---

## 6. Phase jump

At a known sample position, introduce exactly one deliberate phase jump:

ϕ→ϕ+Δϕ\phi \rightarrow \phi+\Delta\phiϕ→ϕ+Δϕ
Requirements:

- the primary instantaneous frequency must not change at that position;
- the primary amplitude must not change;
- the phase jump should be large enough to be recognizable but not chosen merely for maximum visual drama;
- place it away from the frequency-jump location;
- place it away from the boundaries of the temporary secondary-frequency interval;
- place it away from the spikes.

The purpose is to determine whether the learner can distinguish a phase-jump signature from the other event types.

---

## 7. Temporary secondary frequency

Add one secondary oscillatory component over a bounded interval:

nsecond,start≤n<nsecond,endn_{\text{second,start}}
\le n <
n_{\text{second,end}}nsecond,start​≤n<nsecond,end​
Within that interval:
S2[n]=A2sin⁡(2πf2(n−nsecond,start)+ϕ2)S_2[n]
=

A_2
\sin\left(
2\pi f_2
(n-n_{\text{second,start}})
+\phi_2
\right)S2​[n]=A2​sin(2πf2​(n−nsecond,start​)+ϕ2​)
Outside the interval:

S2[n]=0S_2[n]=0S2​[n]=0
Requirements:

- choose `f2` clearly different from the primary frequency in that region;
- use a moderate secondary amplitude;
- ensure the primary oscillation continues unchanged underneath it;
- place the interval away from the deliberate phase jump;
- avoid making its start or end coincide with the primary-frequency jump;
- ensure the interval is long enough for the secondary component to appear as a genuine temporary oscillation.

---

## 8. Spikes

Add a small number of isolated spikes.

Use exactly **three spikes** in the initial fixed scenario:

1. one narrow, moderate spike;
2. one narrow, larger spike of opposite sign;
3. one somewhat wider pulse.

Use simple Gaussian-shaped pulses with known:

- center positions;
- signed amplitudes;
- widths.

Requirements:

- place the spikes at clearly separated positions;
- do not place a spike directly on another known event;
- do not arrange them as a periodic sequence;
- keep them recognizable as isolated amplitude-domain disturbances;
- allow both positive and negative spikes.

The spike parameters must be recorded as ground truth.

---

## 9. Measurement noise

Add zero-mean Gaussian measurement noise:

X[n]=S[n]+ϵ[n]X[n]=S[n]+\epsilon[n]X[n]=S[n]+ϵ[n]
Use:

- a fixed random seed;
- a moderate default noise amplitude;
- the same deterministic noise convention as the earlier notebooks.

The noise should make the measured signal realistic without completely hiding the deliberately constructed events.

Do not filter, smooth, or denoise the signal.

---

## 10. CWT

Keep the wavelet and basic CWT implementation unchanged:

Python

wavelet = "cmor1.5-1.0"

Requirements:

- display normalized frequency, not raw scale;
- use a frequency range sufficient to cover both primary and secondary frequencies;
- preserve the CWT magnitude display convention established in the previous notebooks;
- do not optimize the wavelet for the combined scenario;
- do not compare wavelets;
- do not introduce DWT.

The point is to test the visual language already learned using the same fixed CWT tool.

---

## 11. Main visualization

Display two vertically aligned plots with the same horizontal sample-index axis.

### Top: measured signal

Plot:

X[n]X[n]X[n]
Requirements:

- horizontal axis: sample index `n`;
- vertical axis: measured amplitude;
- measured signal must be the primary display;
- no event markers initially;
- clean signal hidden initially;
- interactive zoom and pan enabled.

### Bottom: CWT scalogram

Requirements:

- horizontal axis: sample index `n`;
- vertical axis: normalized frequency;
- color: CWT magnitude;
- no ground-truth trajectories or event markers initially;
- interactive zoom and pan enabled.

The plots must remain horizontally aligned.

---

## 12. Ground-truth reveal

Provide a clearly labeled control:

**Reveal ground truth**

Default:

Plain Text

False

When ground truth is revealed, update the visualization to show:

### On the original-signal plot

- optional clean combined signal;

- vertical markers for:

- phase jump;

- frequency jump;

- secondary-frequency start;

- secondary-frequency end;

- each spike center.

Use distinct but restrained marker styles.

### On the CWT plot

Overlay:

- the true primary instantaneous-frequency trajectory;
- the true secondary frequency only during its active interval;
- the same event-location markers.

These overlays are exact construction truth.

They must not be presented as quantities estimated from the CWT.

Provide a concise legend that distinguishes:

- primary true frequency;
- temporary secondary frequency;
- phase jump;
- frequency jump;
- spikes;
- secondary-component boundaries.

Do not allow the overlays to obscure the CWT.

---

## 13. Diagnostic worksheet

Before the ground truth is revealed, provide a Markdown section titled:

## Your interpretation

Ask the learner to inspect the plots and record observations such as:

1. Where does the primary frequency appear stable?
2. Where does it drift?
3. Is there an abrupt frequency change?
4. Is there evidence of an event that does not permanently change frequency?
5. Does another frequency appear temporarily?
6. Where are strongly localized events visible?
7. Which observations are clear in the original waveform?
8. Which observations become clear only in the CWT?
9. Which CWT features remain uncertain?
10. What story would you tell about the measured system?

Do not automatically fill in the answers.

The notebook may provide an empty multiline text-entry widget for personal notes, but this is optional. A Markdown prompt is sufficient.

---

## 14. Reveal and compare section

After the diagnostic exercise, include a section titled:

## Reveal and compare

The learner should:

1. record an initial interpretation;
2. enable **Reveal ground truth**;
3. compare every suspected event with the known construction;
4. identify correct interpretations;
5. identify missed events;
6. identify any CWT features that were overinterpreted;
7. distinguish physical signal components from transform-related spreading around localized events.

Keep the tone observational rather than evaluative.

This is not a scored quiz.

---

## 15. Interpretation discipline

The notebook must reinforce the following principle:

> **A CWT scalogram is evidence to interpret, not an automatically labeled map of physical causes.**

Do not claim that every bright feature represents an independent physical oscillation.

Use the known synthetic ground truth to distinguish:

- sustained oscillatory components;
- smoothly changing frequency;
- sudden frequency change;
- phase discontinuity;
- temporary second frequency;
- isolated amplitude disturbances;
- random measurement noise;
- spreading caused by finite time-frequency localization.

Do not hide ambiguous behavior. Ambiguity is educational.

---

## 16. Scenario-design constraints

Design the fixed scenario so that events are separated enough to interpret individually.

Do not create a deliberately chaotic signal.

The scenario should be realistic enough to require careful inspection but structured enough that the learner can apply lessons from Notebooks 01–07.

In particular:

- do not overlap the phase jump with the frequency jump;
- do not overlap spikes with event boundaries;
- do not place the secondary-frequency interval across every other event;
- do not make all abnormalities occur within one short region;
- do not put important events too close to sample `0` or sample `9999`;
- do not use parameter values outside the frequency range demonstrated successfully in the previous notebooks.

If exact previous parameter values are unavailable, choose reasonable values consistent with the earlier notebooks and place them together in the configuration section for easy review.

---

## 17. Explicit non-goals

Do not:

- add a new type of signal abnormality;
- introduce amplitude modulation as a new study topic;
- introduce dropouts or missing data;
- introduce multiple simultaneous secondary frequencies;
- compare wavelets;
- tune the Morlet-wavelet parameters;
- introduce DWT;
- calculate an FFT comparison unless already essential to the established notebook design;
- extract ridges;
- estimate instantaneous frequency algorithmically;
- automatically detect events;
- classify events;
- score the learner’s interpretation;
- denoise;
- reconstruct separated signal components;
- infer physical causes from transform features;
- create Notebook 09.

---

## 18. Code-structure requirement

Keep synthetic-data construction understandable.

Use small functions with clear responsibilities, for example:

Python

build_primary_frequency(...)

build_primary_phase(...)

build_secondary_component(...)

build_spikes(...)

build_measured_signal(...)

compute_cwt(...)

plot_reality_case(...)

These names are suggestions, not mandatory API requirements.

Avoid:

- unnecessary object-oriented architecture;
- hidden mutable state;
- duplicated signal-generation logic;
- unexplained constants scattered through cells.

All scenario parameters should be visible in one configuration cell.

---

## 19. Validation

Run the notebook from beginning to end and verify:

- all cells execute without error;
- the record contains exactly 10,000 samples;
- the primary oscillation exists throughout the record;
- the slow frequency drift is continuous;
- the frequency jump is abrupt but phase-continuous;
- the phase jump does not alter instantaneous frequency;
- the temporary secondary component exists only within its intended interval;
- exactly three configured spikes are added;
- noise is deterministic and reproducible;
- the initial display does not expose ground truth;
- **Reveal ground truth** correctly displays all known events;
- the primary-frequency overlay matches the frequency used to construct the signal;
- the secondary-frequency overlay appears only during its active interval;
- event markers correspond to the actual construction parameters;
- the measured-signal and CWT plots remain horizontally aligned;
- zoom and pan work;
- ground-truth overlays can be hidden again;
- no automatic event detection or interpretation is performed.

Do not proceed to another notebook after validation.
