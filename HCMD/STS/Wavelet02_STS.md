# STS: Wavelet Notebook 02, Oscillation with Noise

## Goal

Specify a Jupyter notebook that lets users observe how fixed, reproducible
Gaussian measurement noise affects a known sinusoid and its Continuous
Wavelet Transform (CWT). The lesson is observation, not denoising: the clean
signal is known because the notebook generates it.

The notebook is `Physics/Wavelet02_Noise.ipynb`. This canonical STS describes
its expected behavior. Preserve the earlier specification separately as
`Wavelet02_STS_original.md`.

## 1. Scientific signal

Generate a clean sinusoid and a measured noisy signal:

`S[n] = A sin(2 pi f n + phi)`

`X[n] = S[n] + noise_amp * noise_pattern[n]`

where:

* `N = 10000`, with sample indices `n = 0 ... N-1`;
* `A` is the signal amplitude;
* `f` is normalized frequency in cycles/sample;
* `phi` is phase in radians; and
* `noise_pattern` is a unit-variance, zero-mean standard-normal realization.

Create the pattern once per notebook execution using
`np.random.default_rng(12345).standard_normal(N)`. Reuse the same pattern for
every control change; changing a parameter must not create a new random
realization. The adjustable noise amplitude scales this pattern.

Do not add another signal component or any signal behavior reserved for later
notebooks. The default noise should be visible while leaving the underlying
sinusoidal structure observable.

## 2. Interactive controls

Use `ipywidgets`. Sliders update on release
(`continuous_update=False`).

| Control | Initial value | Bounds | Step |
|---|---:|---:|---:|
| Amplitude `A` | `1.0` | `0.0` to `2.0` | `0.1` |
| Signal frequency `f` | `0.01` | `0.005` to `0.05` cycles/sample | `0.001` |
| Phase `phi` | `0.0` | `-pi` to `pi` radians | `pi/12` |
| Noise amplitude | `0.3` | `0.0` to `1.5` | `0.05` |
| Minimum visible CWT frequency (`CWT Freq.min`) | `0.0025` | `0.0025` to the current maximum minus one step | `0.0005` |
| Maximum visible CWT frequency (`CWT Freq.max`) | `0.1` | the current minimum plus one step to `0.1` | `0.0005` |

Keep the visible CWT frequency controls strictly ordered, with at least one
step between them. Adjust their bounds as needed so neither control can
produce an invalid range.

Also provide an **Overlay clean signal S[n]** checkbox, initially unchecked.
It shows or hides the known clean signal in the time-domain plot. Toggling it
must not change the measured signal, CWT coefficients, or CWT calculation.

Amplitude, signal frequency, phase, and noise amplitude affect `X[n]` and
must regenerate the signal and recalculate its CWT. The visible-frequency
sliders and clean-signal overlay are visualization-only controls and must not
recalculate the CWT.

Present the controls in this order: amplitude, signal frequency, phase, noise
amplitude, minimum visible CWT frequency, maximum visible CWT frequency, and
clean-signal overlay.

## 3. CWT

Use PyWavelets CWT with the fixed wavelet `cmor1.5-1.0`. Do not expose wavelet
selection or optimize the wavelet in response to noise.

Calculate 192 logarithmically spaced rows between `0.0025` and `0.1`
cycles/sample, using the corresponding PyWavelets scales. Use a sampling
period of `1.0` and the FFT CWT method. Transform the measured signal `X[n]`,
not the clean signal, and calculate the transform over all 10,000 samples
regardless of the current plot limits or visible frequency range.

Display physical normalized frequency on the vertical axis, not raw wavelet
scale.

## 4. Visualization and fixed presentation

Use interactive Matplotlib support (`%matplotlib widget`) for zooming and
panning in the VS Code notebook. Display two vertically aligned plots with a
shared sample-index axis and constrained layout.

* Use the fixed figure size `figsize=(8, 4)`.
* Place the Matplotlib toolbar on the **right side** of the figure without
  covering axis labels or plot content.
* Keep the figure size and toolbar placement fixed; they are not user
  controls.
* Use a fixed `viridis` colormap for the CWT heatmap.

### Top plot: Measured signal

* Show the measured signal `X[n]` as the primary trace.
* Use `tab:blue` for the measured trace (line width `1.0`) and `tab:orange`
  for the clean trace (line width `1.2`, alpha `0.8`).
* Label its vertical axis `X[n]`; use sample index `n` horizontally.
* Use fixed vertical limits of `-4.0` to `4.0`.
* Initially show samples `0` through `5000`.
* On initialization and after a signal-control change, identify the measured
  signal and selected `A`, `f`, `phi`, and noise amplitude in the title.
* Provide a legend in the upper-right.
* Show a light grid with alpha `0.25`.
* When the overlay checkbox is checked, show `S[n]` as a secondary trace;
  otherwise keep that trace hidden. The measured trace remains visible.

### Bottom plot: CWT magnitude of the measured signal

* Show the magnitude of the CWT coefficients of `X[n]` as a heatmap.
* Use nearest-neighbor shading.
* Use the same sample-index horizontal axis as the top plot.
* Label the vertical axis `CWT Freq`.
* Initially show the full CWT frequency range, `0.0025` through `0.1`
  cycles/sample.
* Label the colorbar `|CWT coefficients|`.
* Include horizontal frequency grid lines with alpha `0.25`.

The CWT minimum and maximum frequency controls set the heatmap's vertical
limits. The initial visible sample range is `0` through `5000`; users can
zoom or pan to other parts of the 10,000-sample signal. The Matplotlib Home
control restores the initial plot view.

## 5. Visible-area color normalization

The heatmap color limits and colorbar must represent coefficient magnitudes
within the currently visible two-dimensional CWT area, rather than over the
entire coefficient array.

Determine the visible coefficient subset from both:

* sample indices within the current horizontal axis limits; and
* normalized frequencies within the current vertical axis limits.

For finite magnitudes in that intersection, use the minimum and maximum as
the color limits when they are distinct. Update the colorbar with the
heatmap's normalization.

Handle an empty visible subset safely with valid limits. Ignore non-finite
magnitudes. If the remaining magnitudes are constant, avoid equal color
limits: use a safe range such as `0` to the positive constant, or `0` to `1`
when the values are zero.

## 6. Interaction behavior

### Zooming and panning

When zooming or panning changes the visible sample range, frequency range, or
both, update the visible-area color normalization and colorbar. Do not
recalculate the CWT.

### Visible CWT frequency controls

When either minimum or maximum visible-frequency slider changes:

* update the CWT heatmap y-axis limits;
* maintain a valid minimum-less-than-maximum range;
* update color normalization and the colorbar for the newly visible
  two-dimensional region; and
* do not change the signal, the CWT coefficients, or the sample-index view.

### Signal and noise controls

When amplitude, signal frequency, phase, or noise amplitude changes:

* regenerate `S[n]` and `X[n]` using the same fixed noise pattern;
* recalculate and display the CWT of `X[n]`;
* update the measured and clean signal line data; and
* normalize colors for the currently visible CWT area.

Preserve the user's current plot limits when signal or noise controls change.
The clean-signal overlay checkbox only shows or hides its trace; it does not
trigger the signal or CWT calculation.

## 7. Educational purpose and non-goals

Keep explanatory text short. Make it easy for users to:

1. set noise amplitude to zero and observe the clean sinusoid and CWT;
2. increase noise gradually and observe changes in both plots;
3. compare the measured signal with the known clean signal using the
   overlay;
4. adjust the visible CWT frequency range and inspect regions with zoom and
   pan; and
5. decide for themselves when the oscillatory structure remains
   recognizable.

Do not tell users in advance exactly what the CWT must look like.

Do not filter, smooth, threshold, denoise, reconstruct, estimate the true
signal, or calculate an optimal noise threshold. Do not introduce frequency
drift or jumps, phase jumps, secondary frequencies, spikes, DWT, alternative
wavelets, wavelet comparisons, selectable colormaps, logarithmic color
scaling, percentile clipping, per-frequency normalization, color-normalizing
controls, or unrelated features.

## 8. Validation

Run the notebook from beginning to end and report exactly what was tested,
the results, and anything that still requires manual verification.

Verify:

* all cells execute without error, and the signal plot, CWT heatmap, and
  colorbar appear;
* the clean signal and measured signal follow the specified equations, and
  the CWT is computed from the measured signal;
* the same fixed seed reproduces the same noise pattern, and parameter
  changes reuse that pattern;
* zero noise produces the clean-signal case, while noise-amplitude changes
  affect the measured signal and CWT;
* amplitude, signal frequency, phase, and noise amplitude each regenerate
  the signal and recalculate the CWT;
* toggling the clean-signal overlay changes only its visibility and does
  not recalculate the CWT;
* both visible-frequency sliders update the CWT y-axis and preserve a valid
  ordered range;
* visible-frequency changes update normalization and the colorbar without
  recalculating the CWT;
* visible-area normalization uses the two-dimensional intersection of the
  visible sample and frequency ranges;
* zooming and panning update the color limits and colorbar without
  recalculating the CWT;
* changing signal or noise controls preserves current plot limits and
  re-normalizes the regenerated CWT for the visible region;
* empty, all-zero, constant, or non-finite visible regions do not produce
  errors or invalid color limits; and
* the figure uses `figsize=(8, 4)`, begins with samples `0` through `5000`,
  labels the CWT frequency axis `CWT Freq`, uses the fixed `viridis`
  colormap, and places the toolbar on the right without obscuring plot
  content.

Manual verification in the VS Code notebook is recommended for toolbar
placement and interactive zoom/pan behavior.

Do not proceed to a more complicated signal after completing this notebook.
