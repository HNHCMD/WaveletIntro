## STS: Wavelet Notebook 02, Oscillation with Noise

**Goal**

Create a second Jupyter Python notebook by extending the concept of `Wavelet01_SimpleOscillation.ipynb`.

The educational purpose is to observe how ordinary random measurement noise changes:

1. the observed time-domain signal, and
2. its CWT scalogram.

The underlying physical signal remains a single, constant-frequency sinusoid.

### 1. Notebook

Create:

`Wavelet02_Noise.ipynb`

Preserve the general visual design and interaction style established in Notebook 01.

Do not modify Notebook 01.

### 2. Signal model

Generate an underlying clean signal:

for:

Generate the measured signal:

where (\epsilon[n]) is zero-mean Gaussian random noise.

Keep:

* `N = 10000`
* adjustable amplitude `A`
* adjustable normalized frequency `f`, in cycles/sample
* adjustable phase `phi`
* fixed random seed for reproducibility

Add one new adjustable parameter:

* **Noise amplitude**

The default noise should be clearly visible but should not obscure the underlying sinusoidal signal.

### 3. Interactive controls

Continue using `ipywidgets`.

Provide controls for:

* Amplitude
* Frequency
* Phase
* **Noise amplitude**

Changing a control must regenerate the displayed signal and CWT.

Keep the random noise realization deterministic by using the same fixed random seed. Changing a parameter must therefore not introduce an unrelated new random-noise pattern.

### 4. CWT

Keep the CWT method unchanged from Notebook 01.

Continue using:

cmor1.5-1.0

Do not add wavelet selection.

Do not optimize or tune the wavelet in response to the noise.

Use normalized frequency on the vertical axis rather than raw scale.

### 5. Visualization

Display vertically aligned plots using the same sample-index horizontal coordinate.

**Top: Measured signal (X[n])**

Show the noisy signal.

Also provide a simple way to compare it visually with the known clean signal (S[n]), for example by optionally overlaying the clean signal.

The measured signal must remain visually primary.

**Bottom: CWT scalogram of (X[n])**

* horizontal axis: sample index `n`
* vertical axis: normalized frequency
* color: magnitude of CWT coefficients

Retain interactive Matplotlib zoom and pan.

### 6. Educational experiment

The notebook should make this experiment easy:

1. Set noise amplitude to zero.
2. Observe the clean sinusoid and its CWT ridge.
3. Gradually increase noise.
4. Observe what changes in the time-domain plot.
5. Observe what changes in the CWT background.
6. Determine whether the known sinusoidal structure remains recognizable.

Do **not** tell the user in advance exactly what the CWT must look like.

Let the plots provide the observation.

### 7. Important scientific constraint

This notebook is about **observation, not denoising**.

Do not:

* filter the signal;
* smooth the signal;
* threshold CWT coefficients;
* reconstruct a cleaner signal;
* attempt to estimate the true signal;
* calculate an "optimal" noise threshold.

We already know the true signal because we generated it.

The question is simply:

> **As measurement noise increases, what happens to the known signal and its CWT representation?**

### 8. Explicit non-goals

Do not yet introduce:

* frequency drift;
* frequency jumps;
* localized phase jumps;
* secondary frequencies;
* spikes;
* DWT;
* alternative wavelets;
* wavelet comparisons;
* denoising or reconstruction.

Those are separate later experiments.

### 9. Validation

Run the notebook from beginning to end and verify:

* all cells execute without error;
* zero noise reproduces the qualitative behavior of Notebook 01;
* increasing noise visibly affects (X[n]);
* the CWT plot updates correctly;
* the known oscillatory component can be investigated in the CWT as noise increases;
* the same fixed random seed gives reproducible results;
* all interactive controls work;
* zoom and pan work.

Do not proceed to the next signal complication after completing this notebook.