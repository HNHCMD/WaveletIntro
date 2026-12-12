## STS: Wavelet Notebook 05, Sudden Phase Jump

**Goal**

Create a fifth Jupyter Python notebook extending the educational sequence established by Notebooks 01–04.

The purpose is to observe how the CWT represents an oscillatory signal whose **phase changes suddenly at a known sample position while its frequency remains exactly constant**.

This is an observational experiment. Do not assume or explain in advance what signature the phase jump should produce in the CWT.

### 1. Notebook

Create:

`Wavelet05_PhaseJump.ipynb`

Do not modify Notebooks 01–04.

Preserve the general design, interactive controls, plotting conventions, and CWT configuration established by the previous notebooks.

### 2. Signal model

Use:

- `N = 10000`
- sample index `n = 0 ... N-1`
- adjustable amplitude `A`
- adjustable normalized frequency `f`
- adjustable initial phase `phi0`
- adjustable phase jump `delta_phi`
- adjustable phase-jump location `n_jump`
- adjustable noise amplitude
- fixed random seed

Define phase as:

ϕ[n]={ϕ0+2πfn,n<njumpϕ0+2πfn+Δϕ,n≥njump\phi[n]=
\begin{cases}
\phi_0+2\pi fn, & n<n_{\text{jump}}\\
\phi_0+2\pi fn+\Delta\phi, & n\ge n_{\text{jump}}
\end{cases}ϕ[n]={ϕ0​+2πfn,ϕ0​+2πfn+Δϕ,​n<njump​n≥njump​​
Generate:

S[n]=Asin⁡(ϕ[n])S[n]=A\sin(\phi[n])S[n]=Asin(ϕ[n])
and:

X[n]=S[n]+ϵ[n]X[n]=S[n]+\epsilon[n]X[n]=S[n]+ϵ[n]
using the same deterministic Gaussian-noise approach as the previous notebooks.

### 3. Critical scientific constraint

The normalized frequency `f` must remain **exactly constant throughout the complete signal**.

Do not accidentally introduce:

- frequency drift;
- a frequency jump;
- amplitude change;
- a temporary second frequency.

The only intentional change at `n_jump` is:

ϕ→ϕ+Δϕ\phi\rightarrow\phi+\Delta\phiϕ→ϕ+Δϕ
This isolation of variables is fundamental to the experiment.

### 4. Interactive controls

Use `ipywidgets`.

Provide controls for:

- Amplitude
- Frequency
- Initial phase
- **Phase jump**
- **Jump location**
- Noise amplitude

Express the phase-jump control conveniently in **degrees** for educational use, while converting internally to radians for the signal calculation.

Provide a useful range such as:

- `0°`
- through positive phase jumps
- up to `360°`

The control should make important cases such as `0°`, `45°`, `90°`, `180°`, `270°`, and `360°` easy to investigate.

Avoid unnecessary continuous CWT recalculation while sliders are being dragged.

### 5. Essential control experiments

The notebook must support:

**`delta_phi = 0°`**

This should reproduce the ordinary constant-frequency reference signal.

Also allow:

**`delta_phi = 360°`**

This provides another particularly interesting control experiment.

Do not tell the learner beforehand whether or how it should differ from `0°` in the signal or CWT. Let the result demonstrate it.

### 6. CWT

Keep the CWT configuration consistent with Notebooks 01–04.

Continue using the fixed wavelet:

Python

cmor1.5-1.0

Do not introduce wavelet selection, comparison, or tuning.

Display normalized frequency rather than raw scale.

### 7. Visualization

Continue using the two vertically aligned plots.

#### Top: measured signal X[n]X[n]X[n]

- horizontal axis: sample index `n`
- vertical axis: signal amplitude
- retain the optional clean-signal comparison if already used consistently in previous notebooks
- indicate `n_jump` with a subtle vertical marker

#### Bottom: CWT scalogram

- horizontal axis: sample index `n`
- vertical axis: normalized frequency
- color: magnitude of CWT coefficients
- indicate the same `n_jump` with a subtle vertical marker

Keep the horizontal coordinates aligned.

Retain interactive Matplotlib zoom and pan.

### 8. Important zoom experiment

The complete 10,000-sample waveform may make a phase discontinuity difficult to recognize directly.

Make it particularly easy to zoom into the neighborhood of `n_jump` in the original signal and corresponding CWT.

The learner should be able to compare:

> What actually happened to the waveform at this exact location?

with:

> What does the CWT show at the same location?

Do not add automatic feature extraction.

### 9. Educational experiment

Encourage the learner to investigate in approximately this order:

1. Set phase jump to `0°`.
2. Observe the reference signal and CWT.
3. Introduce a small phase jump.
4. Try `90°`.
5. Try `180°`.
6. Try other phase jumps.
7. Try `360°`.
8. Move `n_jump`.
9. Change the constant carrier frequency.
10. Add moderate noise.
11. Zoom closely around `n_jump`.

For each case, compare the original signal and CWT before drawing conclusions.

### 10. Primary questions

Center the notebook around these questions:

> **Can the CWT reveal the location of a sudden phase change when the oscillation frequency itself never changes?**

and:

> **How does the appearance depend on the magnitude of the phase jump?**

Finally compare conceptually with Notebook 04:

> **Can we visually distinguish a frequency jump from a phase jump?**

Do not provide the answers in advance.

### 11. Ground truth

Unlike Notebook 04, there is no changing true-frequency trajectory to overlay because the true frequency is constant.

The vertical `n_jump` marker is sufficient ground-truth location information.

Do not calculate or display an estimated phase from the CWT in this notebook.

We are examining the CWT picture itself.

### 12. Explicit non-goals

Do not:

- introduce frequency drift;
- introduce frequency jumps;
- introduce amplitude jumps;
- introduce secondary frequency components;
- introduce spikes;
- compare wavelets;
- tune the wavelet;
- introduce DWT;
- extract CWT ridges;
- estimate phase from CWT;
- automatically detect the phase jump;
- denoise the signal;
- reconstruct the signal.

### 13. Validation

Run the notebook from beginning to end and verify:

- all cells execute without error;
- frequency remains constant throughout every experiment;
- `0°` produces the no-phase-jump reference case;
- changing `delta_phi` changes only phase at `n_jump`;
- changing `n_jump` correctly relocates the event;
- noise is reproducible;
- CWT updates correctly;
- interactive controls work;
- zoom and pan work;
- the original waveform and CWT remain horizontally aligned.

Do not proceed to the secondary-frequency experiment after completing this notebook.