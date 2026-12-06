## STS: Wavelet Notebook 06, Temporary Second Frequency

**Goal**

Create a sixth Jupyter Python notebook extending the educational sequence established by Notebooks 01–05.

The purpose is to observe how the CWT represents a signal in which:

- one primary oscillation exists throughout the entire record;
- a second, different-frequency oscillation is added only during a limited interval;
- ordinary measurement noise may also be present.

This is an observational experiment. Do not predict or explain in advance what the temporary second frequency should look like in the CWT.

### 1. Notebook

Create:

`Wavelet06_TemporarySecondFrequency.ipynb`

Do not modify Notebooks 01–05.

Preserve the general design, interactive controls, plotting conventions, and CWT configuration established by the previous notebooks.

### 2. Signal model

Use:

- `N = 10000`
- sample index `n = 0 ... N-1`
- primary amplitude `A1`
- primary normalized frequency `f1`
- secondary amplitude `A2`
- secondary normalized frequency `f2`
- secondary-component start position `n_start`
- secondary-component end position `n_end`
- adjustable noise amplitude
- fixed random seed

The primary signal exists throughout the entire record:

S1[n]=A1sin⁡(2πf1n)S_1[n] = A_1\sin(2\pi f_1 n)S1​[n]=A1​sin(2πf1​n)
The second signal exists only within:

nstart≤n<nendn_{\text{start}} \le n < n_{\text{end}}nstart​≤n<nend​
Within that interval:

S2[n]=A2sin⁡(2πf2(n−nstart))S_2[n] = A_2\sin(2\pi f_2(n-n_{\text{start}}))S2​[n]=A2​sin(2πf2​(n−nstart​))
and outside it:

S2[n]=0S_2[n]=0S2​[n]=0
Generate the clean combined signal:

S[n]=S1[n]+S2[n]S[n]=S_1[n]+S_2[n]S[n]=S1​[n]+S2​[n]
and measured signal:

X[n]=S[n]+ϵ[n]X[n]=S[n]+\epsilon[n]X[n]=S[n]+ϵ[n]
using the same deterministic Gaussian-noise approach as the previous notebooks.

### 3. Critical scientific constraint

The primary oscillation must remain completely unchanged throughout the experiment.

Do not introduce:

- primary-frequency drift;
- primary-frequency jumps;
- primary phase jumps;
- primary amplitude change.

The single new phenomenon is:

> **A second frequency appears temporarily, coexists with the primary frequency, and then disappears.**

### 4. Interactive controls

Use `ipywidgets`.

Provide controls for:

- Primary amplitude `A1`
- Primary frequency `f1`
- Secondary amplitude `A2`
- Secondary frequency `f2`
- Secondary start position `n_start`
- Secondary end position `n_end`
- Noise amplitude

Require:

0≤nstart<nend≤N0 \le n_{\text{start}} < n_{\text{end}} \le N0≤nstart​<nend​≤N
Choose sensible defaults so the secondary component occupies a substantial but clearly bounded portion of the 10,000-sample record.

Avoid unnecessary continuous CWT recalculation while sliders are being dragged.

### 5. Useful control experiments

Make the following cases easy to investigate.

#### No secondary component

Set:

Plain Text

A2 = 0

This must reproduce the ordinary single-frequency reference case.

#### Distinct frequencies

Set `f2` clearly different from `f1`.

#### Nearby frequencies

Allow `f2` to approach `f1`.

This should let the learner experimentally investigate how easily two nearby oscillatory components can be distinguished.

#### Equal frequencies

Allow:

Plain Text

f2 = f1

Do not explain beforehand what this should look like.

Let the original signal and CWT reveal what happens when the temporary component no longer represents a distinct frequency.

### 6. CWT

Keep the CWT configuration consistent with Notebooks 01–05.

Continue using the fixed wavelet:

Python

cmor1.5-1.0

Do not introduce wavelet selection, comparison, or tuning.

Display normalized frequency rather than raw wavelet scale.

### 7. Visualization

Continue using two vertically aligned plots.

#### Top: measured signal X[n]X[n]X[n]

- horizontal axis: sample index `n`
- vertical axis: signal amplitude
- retain the optional clean-signal comparison used in previous notebooks, if applicable;
- mark `n_start` and `n_end` with subtle vertical lines.

The measured combined signal remains the primary displayed waveform.

#### Bottom: CWT scalogram

- horizontal axis: sample index `n`
- vertical axis: normalized frequency
- color: magnitude of CWT coefficients
- use corresponding subtle markers at `n_start` and `n_end`.

Keep both plots horizontally aligned.

Retain interactive Matplotlib zoom and pan.

### 8. Optional ground-truth overlay

Provide a control:

**Show true frequencies**

Default: **off**

When enabled, overlay ground truth on the CWT:

- `f1` across the entire record;
- `f2` only from `n_start` through `n_end`.

These lines represent the frequencies deliberately used to construct the synthetic signal.

They are **not frequencies estimated from the CWT**.

Keep the overlay visually simple so that it does not obscure the CWT itself.

### 9. Educational experiment

Encourage investigation approximately in this order:

1. Set `A2 = 0`.
2. Observe the single-frequency reference.
3. Introduce a clearly different `f2`.
4. Observe the original waveform first.
5. Observe the CWT without ground-truth overlays.
6. Identify whether the beginning and end of the second component can be recognized.
7. Turn on **Show true frequencies** and compare.
8. Change `n_start` and `n_end`.
9. Change `A2`.
10. Move `f2` progressively closer to `f1`.
11. Try `f2 = f1`.
12. Add moderate noise.
13. Zoom into the start and end of the temporary component.

### 10. Primary observational questions

Center the notebook around:

> **Can the CWT show that two oscillatory frequencies coexist only during part of the measurement?**

Then investigate:

> **Can we see when the second component begins and when it disappears?**

and:

> **What happens as the two frequencies become closer together?**

Finally:

> **How obvious is this information in the original 10,000-sample waveform compared with the CWT?**

Do not answer these questions in advance.

### 11. Important interpretation discipline

Do not automatically label every visible CWT feature as a separate physical frequency.

The synthetic data provide known ground truth, and the purpose of this notebook is to develop visual intuition by comparing the CWT against that truth.

Keep observations separate from assumptions.

### 12. Explicit non-goals

Do not:

- introduce frequency drift;
- introduce frequency jumps;
- introduce phase jumps;
- introduce spikes;
- introduce more than two physical oscillatory components;
- compare wavelets;
- tune the wavelet;
- introduce DWT;
- extract CWT ridges;
- estimate frequencies algorithmically;
- automatically detect `n_start` or `n_end`;
- perform denoising;
- reconstruct individual frequency components.

### 13. Validation

Run the notebook from beginning to end and verify:

- all cells execute without error;
- the primary oscillation exists throughout the complete record;
- the secondary oscillation exists only between `n_start` and `n_end`;
- `A2 = 0` gives the single-frequency reference case;
- `f1` and `f2` are independently adjustable;
- `f2 = f1` is permitted;
- changing `n_start` and `n_end` correctly changes the secondary interval;
- noise is reproducible;
- CWT updates correctly;
- optional ground-truth overlays match the signals actually generated;
- all interactive controls work;
- zoom and pan work;
- original waveform and CWT remain horizontally aligned.

Do not proceed to the spike experiment after completing this notebook.