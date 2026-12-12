## STS: Wavelet Notebook 04, Sudden Frequency Jump

**Goal**

Create a fourth Jupyter Python notebook extending the educational sequence established by Notebooks 01–03.

The purpose is to observe how the CWT represents an oscillatory signal whose frequency changes **suddenly at a known sample position**.

The frequency changes discontinuously, but the **oscillation itself must remain phase-continuous across the transition**.

This notebook is about visual observation and interpretation, not wavelet theory.

### 1. Notebook

Create:

`Wavelet04_FrequencyJump.ipynb`

Do not modify Notebooks 01–03.

Preserve the general visual design, interactive controls, plotting conventions, and CWT configuration established in Notebook 03 wherever applicable.

### 2. Signal model

Use:

- `N = 10000`
- sample index `n = 0 ... N-1`
- adjustable amplitude `A`
- adjustable first frequency `f1`
- adjustable second frequency `f2`
- adjustable initial phase `phi0`
- adjustable frequency-jump location `n_jump`
- adjustable noise amplitude
- fixed random seed

Define the instantaneous normalized frequency as:

f[n]={f1,n<njumpf2,n≥njumpf[n] =
\begin{cases}
f_1, & n < n_{\text{jump}}\\
f_2, & n \ge n_{\text{jump}}
\end{cases}f[n]={f1​,f2​,​n<njump​n≥njump​​
Construct the phase by accumulating instantaneous frequency:

ϕ[n]=ϕ0+2π∑k=0nf[k]\phi[n] = \phi_0 + 2\pi\sum_{k=0}^{n}f[k]ϕ[n]=ϕ0​+2πk=0∑n​f[k]
and generate:

S[n]=Asin⁡(ϕ[n]).S[n]=A\sin(\phi[n]).S[n]=Asin(ϕ[n]).
Then add Gaussian measurement noise:

X[n]=S[n]+ϵ[n].X[n]=S[n]+\epsilon[n].X[n]=S[n]+ϵ[n].
Use the same deterministic noise approach as the previous notebooks.

### 3. Critical scientific requirement: phase continuity

The frequency jump must **not introduce an independent phase jump**.

The accumulated phase must remain continuous through `n_jump`.

This requirement is important because the notebook is intended to isolate one phenomenon:

> **A sudden change in frequency.**

A separate phase jump will be studied in Notebook 05.

### 4. Interactive controls

Use `ipywidgets`.

Provide controls for:

- Amplitude
- Frequency before jump `f1`
- Frequency after jump `f2`
- Jump location `n_jump`
- Initial phase
- Noise amplitude
- Show true frequency

Choose reasonable parameter ranges appropriate for normalized frequency in cycles/sample.

Avoid unnecessary continuous CWT recalculation while sliders are being dragged.

### 5. Important control experiment

Allow:

Plain Text

f1 = f2

This must produce an ordinary constant-frequency oscillation with no actual frequency jump.

This provides a useful reference case within the same notebook.

### 6. CWT

Keep the CWT configuration consistent with Notebook 03.

Continue using the fixed wavelet:

Python

cmor1.5-1.0

Do not introduce wavelet selection, comparison, or optimization.

Display normalized frequency rather than raw wavelet scale.

### 7. Visualization

Continue using two vertically aligned plots with corresponding horizontal sample axes.

#### Top: measured signal X[n]X[n]X[n]

- horizontal axis: sample index `n`
- vertical axis: signal amplitude
- retain the optional clean-signal comparison if used in Notebook 03

Indicate `n_jump` with a subtle vertical marker so its location can be identified.

#### Bottom: CWT scalogram

- horizontal axis: sample index `n`
- vertical axis: normalized frequency
- color: magnitude of the CWT coefficients

Retain interactive Matplotlib zoom and pan.

Use a corresponding subtle vertical marker at `n_jump`.

### 8. Ground-truth frequency overlay

As in Notebook 03, provide:

**Show true frequency**

When enabled, overlay the exact frequency used to generate the signal:

- `f1` before `n_jump`
- `f2` after `n_jump`

This is **ground truth**, not frequency estimated from the CWT.

Default the ground-truth frequency overlay to **off**.

### 9. Educational experiment

The notebook should make the following sequence easy:

1. Set `f1 = f2`.
2. Observe the reference constant-frequency case.
3. Make `f2` slightly different from `f1`.
4. Observe the waveform near `n_jump`.
5. Observe the CWT near `n_jump`.
6. Increase the difference between `f1` and `f2`.
7. Move `n_jump` to another location.
8. Reverse the direction of the jump by setting `f2 < f1`.
9. Add moderate noise.
10. Turn on **Show true frequency** and compare the known frequency history with the CWT.

Use zoom around `n_jump` whenever useful.

### 10. Primary observational question

Do not tell the learner beforehand exactly what the CWT transition must look like.

Instead, center the notebook on the question:

> **How does a sudden frequency change appear in the CWT, and how sharply can we identify when it occurred?**

Also encourage comparison with Notebook 03:

> **How does a sudden frequency jump differ visually from a slow continuous frequency drift?**

### 11. Explicit non-goals

Do not:

- introduce a deliberate phase jump;
- introduce smooth frequency drift;
- introduce secondary frequency components;
- introduce spikes;
- introduce DWT;
- compare wavelets;
- tune the wavelet;
- estimate the jump location algorithmically;
- extract CWT ridges;
- denoise or reconstruct the signal.

### 12. Validation

Run the notebook from beginning to end and verify:

- all cells execute without error;
- `f1 = f2` produces the expected constant-frequency reference case;
- `f1 != f2` produces exactly one frequency jump;
- phase remains continuous through `n_jump`;
- changing `n_jump` correctly moves the transition;
- increasing and decreasing frequency jumps both work;
- noise is reproducible;
- the CWT updates correctly;
- the optional ground-truth frequency overlay matches the generated frequency history;
- all controls work;
- zoom and pan work.

Do not proceed to the phase-jump experiment after completing this notebook.