## STS: Wavelet Notebook 03, Slowly Changing Frequency

**Goal**

Create a third Jupyter Python notebook extending the educational sequence established by `Wavelet01_SimpleOscillation.ipynb` and `Wavelet02_Noise.ipynb`.

The purpose is to observe how the CWT represents an oscillation whose frequency **changes smoothly over time**.

This notebook is about visual interpretation, not wavelet theory.

### 1. Notebook

Create:

`Wavelet03_FrequencyDrift.ipynb`

Do not modify the previous notebooks.

Preserve their overall design and interaction style.

### 2. Signal model

Use:

* `N = 10000`
* sample index `n = 0 ... N-1`
* adjustable amplitude
* adjustable starting frequency
* adjustable ending frequency
* adjustable initial phase
* adjustable noise amplitude
* fixed random seed

The instantaneous normalized frequency should change **linearly and continuously** from the starting frequency to the ending frequency over the complete data record.

Generate the signal by constructing its phase from the instantaneous frequency so that phase remains continuous:

and

Then generate:

using the same type of deterministic Gaussian noise used in Notebook 02.

### 3. Interactive controls

Use `ipywidgets`.

Provide controls for:

* Amplitude
* Starting frequency
* Ending frequency
* Initial phase
* Noise amplitude

The controls should allow these especially useful experiments:

* starting frequency = ending frequency
* slowly increasing frequency
* slowly decreasing frequency
* increasing noise while keeping the frequency evolution unchanged

Avoid unnecessary continuous CWT recalculation while sliders are being dragged.

### 4. CWT

Keep the wavelet and basic CWT configuration consistent with the previous notebooks:

cmor1.5-1.0

Do not introduce wavelet selection or comparison.

Display normalized frequency rather than raw wavelet scale.

### 5. Visualization

Keep the two vertically aligned plots.

**Top: Original measured signal (X[n])**

* horizontal axis: sample index `n`
* vertical axis: signal amplitude
* provide the same optional clean-signal comparison used in Notebook 02

**Bottom: CWT scalogram**

* horizontal axis: sample index `n`
* vertical axis: normalized frequency
* color: magnitude of CWT coefficients

The horizontal axes should be aligned so that features can be compared directly.

Retain Matplotlib zoom and pan interaction.

### 6. Add the known frequency trajectory

Because this is synthetic educational data, the true instantaneous frequency is known exactly.

Provide an optional control:

**Show true frequency**

When enabled, overlay the known (f[n]) trajectory on the CWT scalogram as a thin, clearly visible line.

This line is **ground truth**, not a frequency estimated from the CWT.

The purpose is to let the learner compare:

> What we deliberately put into the signal

with

> What appears in the CWT.

Default this overlay to **off**, so the learner can first examine the CWT without being given the answer.

### 7. Educational experiment

Encourage the learner to perform these observations:

1. Set starting frequency equal to ending frequency and confirm correspondence with the previous notebooks.
2. Increase the ending frequency.
3. Observe the time-domain waveform.
4. Observe how the CWT structure changes across the record.
5. Turn on **Show true frequency** and compare the known trajectory with the CWT.
6. Reverse the experiment so frequency decreases.
7. Add moderate noise and determine whether the changing-frequency structure remains recognizable.

Do not state beforehand exactly what shape the CWT must produce.

Let the learner observe it.

### 8. Important constraint

The frequency change in this notebook must be **smooth and continuous**.

Do not introduce:

* frequency jumps;
* phase jumps;
* secondary frequencies;
* spikes.

Those are separate experiments.

### 9. Explicit non-goals

Do not:

* introduce DWT;
* compare wavelets;
* tune the wavelet;
* estimate instantaneous frequency from CWT;
* perform ridge extraction;
* perform denoising;
* reconstruct the signal;
* introduce discontinuities or transient events.

### 10. Validation

Run the notebook from beginning to end and verify:

* all cells execute without error;
* equal start/end frequencies reproduce a constant-frequency signal;
* increasing and decreasing frequency cases work;
* phase remains continuous throughout the record;
* noise remains reproducible;
* all interactive controls work;
* the CWT responds visibly to the changing frequency;
* the optional true-frequency overlay accurately represents the frequency used to generate the signal;
* zoom and pan work.

Do not proceed to frequency jumps after completing this notebook.