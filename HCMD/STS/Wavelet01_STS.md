## STS: Wavelet Notebook 01, Simple Oscillation

**Goal**

Create a Jupyter Python notebook that demonstrates the Continuous Wavelet Transform (CWT) of a single, perfectly clean sinusoidal signal.

The educational purpose is **not to teach wavelet theory**. It is to let the user interactively change a simple known signal and learn how to interpret the corresponding 2-D CWT plot.

### 1. Notebook

Create:

`Wavelet01_SimpleOscillation.ipynb`

The notebook must run in VS Code using a Python Jupyter kernel.

### 2. Signal

Generate

with:

* `N = 10000`
* sample index `n = 0 ... N-1`
* adjustable amplitude `A`
* adjustable normalized frequency `f`, expressed as cycles/sample
* adjustable phase `phi`

Choose reasonable initial values so that multiple oscillations are clearly visible.

Do not add any noise or other signal components.

### 3. Interactive controls

Use `ipywidgets`.

Provide controls for:

* Amplitude
* Frequency
* Phase

Changing the controls must regenerate both the signal and its CWT visualization.

Prefer controls that do not cause unnecessarily expensive continuous CWT recalculation while a slider is being dragged.

### 4. CWT

Use PyWavelets CWT.

For this notebook, use this wavelet:

cmor1.5-1.0

Treat this as a **fixed implementation choice**, not something for the user to select or compare.

Choose a suitable frequency range and resolution for clearly displaying the selected sinusoidal frequency.

Display physical normalized frequency on the vertical axis, not raw wavelet scale.

### 5. Visualization

Display two vertically aligned plots:

**Top plot: Original signal**

* horizontal axis: sample index `n`
* vertical axis: `X[n]`

**Bottom plot: CWT scalogram**

* horizontal axis: the same sample index `n`
* vertical axis: normalized frequency
* color: magnitude of the CWT coefficients

The two plots should make it easy to visually associate locations in the original signal with locations in the CWT.

Use interactive Matplotlib support so the plots can be zoomed and panned in the VS Code notebook.

### 6. Educational emphasis

Keep explanatory text short.

The notebook should encourage the user to:

1. change frequency and observe the original waveform and CWT;
2. change amplitude and observe the effect;
3. change phase and observe the effect;
4. zoom into interesting regions;
5. form observations from the plots.

Do not provide an extensive theoretical explanation of CWT.

### 7. Explicit non-goals

Do **not**:

* introduce DWT;
* compare different wavelets;
* optimize or search for a better wavelet;
* introduce noise;
* introduce frequency drift;
* introduce frequency jumps;
* introduce phase jumps within the signal;
* introduce secondary frequency components;
* introduce spikes;
* perform denoising;
* perform signal reconstruction;
* add unrelated features.

Those belong to later notebooks.

### 8. Validation

Run the notebook from beginning to end and verify:

* all cells execute without error;
* the original sinusoidal signal appears;
* the CWT scalogram appears;
* the dominant CWT structure corresponds to the selected signal frequency;
* amplitude, frequency, and phase controls work;
* both plots update appropriately;
* plot zoom and pan work.

Do not proceed to a more complicated signal after completing this notebook.