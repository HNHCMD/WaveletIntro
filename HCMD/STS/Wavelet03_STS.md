# STS: Wavelet Notebook 03, Slowly Changing Frequency

## Goal

Specify the accepted slowly-changing-frequency notebook. It demonstrates how
the CWT represents a sinusoidal oscillation whose normalized frequency
changes smoothly across the record. It also lets users compare the measured
signal with the known clean signal and, optionally, the true frequency
trajectory.

The notebook is `Physics/Wavelet03_FrequencyDrift.ipynb`. Preserve the prior
specification as `Wavelet03_STS_original.md`; this document is the canonical
specification for the accepted implementation.

## 1. Signal model

Use `N = 10000` samples with indices `n = 0 ... N-1`. Define the instantaneous
normalized frequency as a linear trajectory from the selected start frequency
to the selected end frequency:

`f_inst[n] = f_start + (f_end - f_start) * n / (N - 1)`

Construct phase by accumulating the instantaneous frequency, including the
frequency at the current sample:

`phi[n] = phi0 + 2 pi * sum(f_inst[k] for k = 0 ... n)`

Generate the clean signal and measured signal:

`S[n] = A sin(phi[n])`

`X[n] = S[n] + noise_amp * noise_pattern[n]`

This phase construction must remain continuous for increasing, decreasing,
and constant-frequency settings. Do not insert frequency or phase
discontinuities.

Generate the unit-variance standard-normal pattern once per notebook
execution using:

`np.random.default_rng(12345).standard_normal(N)`

Reuse that same pattern after every control change. The noise-amplitude
control scales it; changing signal parameters must not produce an unrelated
random-noise realization.

## 2. Interactive controls

Use `ipywidgets`. All sliders update on release
(`continuous_update=False`).

| Control | Initial value | Bounds | Step |
|---|---:|---:|---:|
| Amplitude `A` | `1.0` | `0.0` to `2.0` | `0.1` |
| Start frequency `f_start` | `0.01` | `0.005` to `0.05` cycles/sample | `0.001` |
| End frequency `f_end` | `0.03` | `0.005` to `0.05` cycles/sample | `0.001` |
| Initial phase `phi0` | `0.0` | `-pi` to `pi` radians | `pi/12` |
| Noise amplitude | `0.3` | `0.0` to `1.5` | `0.05` |
| Minimum visible CWT frequency (`CWT Freq.min`) | `0.0025` | `0.0025` to the current maximum minus one step | `0.0005` |
| Maximum visible CWT frequency (`CWT Freq.max`) | `0.1` | the current minimum plus one step to `0.1` | `0.0005` |

The start and end frequencies have the same independent bounds; either may
be greater than, equal to, or less than the other. The CWT visible-frequency
sliders are separate visualization controls. Keep the minimum below the
maximum by at least one step, adjusting their bounds as needed to prevent an
invalid range.

Also provide two initially unchecked checkboxes:

* **Overlay clean signal S[n]**: show or hide `S[n]` on the time-domain plot.
* **Show true frequency**: show or hide `f_inst[n]` on the CWT heatmap as
  ground truth, not as an estimate from the CWT.

Present the sliders in this order: amplitude, start frequency, end
frequency, initial phase, noise amplitude, minimum visible CWT frequency,
maximum visible CWT frequency. Place the two overlay checkboxes together
after the sliders.

Amplitude, start frequency, end frequency, initial phase, and noise
amplitude affect `X[n]` and must regenerate the signal and recalculate its
CWT. The visible-frequency sliders and both checkboxes are visualization-only
and must not recalculate the CWT.

## 3. CWT

Use PyWavelets CWT with the fixed wavelet `cmor1.5-1.0`. Do not expose
wavelet selection, compare wavelets, or tune the wavelet for the changing
frequency.

Calculate 192 logarithmically spaced rows between `0.0025` and `0.1`
cycles/sample using corresponding PyWavelets scales. Use a sampling period
of `1.0` and the FFT CWT method. Transform the measured signal `X[n]`, not
the clean signal, over all 10,000 samples regardless of the visible plot
limits or frequency range.

Display physical normalized frequency on the vertical axis, not raw
wavelet scale.

## 4. Visualization and fixed presentation

Use interactive Matplotlib support (`%matplotlib widget`) for zooming and
panning in VS Code. Display two vertically aligned plots with a shared
sample-index axis and constrained layout.

* Use the fixed figure size `figsize=(8, 4)`.
* Place the Matplotlib toolbar on the **right side** without covering plot
  content or axis labels.
* Keep figure size and toolbar placement fixed; they are not user controls.
* Use `viridis` for the CWT heatmap.

### Top plot: Measured signal

* Show measured signal `X[n]` as the primary trace, in `tab:blue` with line
  width `1.0`.
* Use sample index `n` horizontally and label the vertical axis `X[n]`.
* Keep vertical limits fixed at `-4.0` to `4.0`.
* Initially display samples `0` through `5000`.
* On initialization and after signal-control changes, identify the selected
  amplitude, start and end frequencies, initial phase, and noise amplitude
  in the measured-signal title.
* Provide a legend in the upper-right and a grid with alpha `0.25`.
* When the clean-signal checkbox is checked, overlay `S[n]` in `tab:orange`
  with line width `1.2` and alpha `0.8`; otherwise keep the clean trace
  hidden. Keep the measured trace visible.

### Bottom plot: CWT magnitude of the measured signal

* Display CWT coefficient magnitude for `X[n]` as a heatmap with
  nearest-neighbor shading.
* Use the same sample-index axis as the top plot.
* Label the vertical axis `CWT Freq`.
* Initially display the complete CWT frequency range, `0.0025` through
  `0.1` cycles/sample.
* Label the plot `CWT magnitude of X[n]` and the colorbar
  `|CWT coefficients|`.
* Include horizontal frequency grid lines with alpha `0.25`.
* When **Show true frequency** is enabled, overlay the exact `f_inst[n]`
  trajectory as a red dashed line of width `1.0`. This is the known
  generating trajectory, not a CWT estimate.

The initial horizontal display range for both plots is `0` through `5000`.
The toolbar's Home control restores the initial view. Users can zoom or pan
to inspect the full 10,000-sample record.

## 5. Visible-area color normalization

The heatmap normalization and colorbar must describe the CWT magnitudes in
the currently visible two-dimensional region, not over the full coefficient
array.

Determine the visible coefficients using both:

* sample indices within the current horizontal axis limits; and
* normalized frequencies within the current vertical axis limits.

Use the minimum and maximum finite magnitudes in this intersection as the
color limits when they are distinct. Update the colorbar to represent those
limits.

Handle empty or degenerate visible regions safely. Ignore non-finite
magnitudes. If all visible values are equal, avoid equal color limits by
using a safe range, such as `0` to the positive constant or `0` to `1` when
the visible values are zero.

The true-frequency overlay must not affect CWT coefficient normalization.

## 6. Interaction behavior

### Zoom and pan

When zooming or panning changes the visible sample range, frequency range,
or both, update the visible-area color normalization and colorbar. Do not
recalculate the CWT.

### Visible CWT frequency sliders

When either visible-frequency slider changes:

* update the CWT heatmap's vertical limits;
* preserve a valid minimum-less-than-maximum range;
* update color normalization and the colorbar for the newly visible
  two-dimensional region; and
* do not change signal data, CWT coefficients, or the sample-index view.

### Signal controls

When amplitude, start frequency, end frequency, initial phase, or noise
amplitude changes:

* regenerate `f_inst[n]`, `phi[n]`, `S[n]`, and `X[n]` using the fixed noise
  pattern;
* recalculate and display the CWT of `X[n]`;
* update measured and clean signal data and the true-frequency trajectory;
* update the measured-signal title; and
* normalize colors using the currently visible CWT area.

Preserve current plot limits when signal controls change. Do not force the
vertical axis to follow either endpoint frequency; the visible-frequency
sliders control the CWT y-range.

### Overlay controls

Changing either checkbox only changes the visibility of its corresponding
overlay and redraws the figure. It must not change the signal, the frequency
trajectory, or the CWT coefficients, and must not recalculate the CWT.

## 7. Educational purpose and non-goals

Keep explanatory text short and encourage users to:

1. set start frequency equal to end frequency and compare with a
   constant-frequency oscillation;
2. increase and then decrease the end frequency;
3. observe the measured waveform and CWT across the record;
4. reveal the true-frequency overlay to compare ground truth with the CWT;
5. increase noise while keeping the frequency evolution unchanged; and
6. adjust the visible frequency range and zoom or pan to inspect regions.

Do not state in advance exactly what shape the CWT must produce.

Do not introduce frequency jumps, phase jumps, secondary frequencies,
spikes, DWT, alternative or selectable wavelets, wavelet comparisons,
instantaneous-frequency estimation, ridge extraction, denoising,
reconstruction, discontinuities, transient events, selectable colormaps,
logarithmic color scaling, percentile clipping, per-frequency normalization,
color-normalization controls, or unrelated features.

## 8. Validation

Run the notebook from beginning to end and report exactly what was tested,
the results, and anything that still needs manual verification.

Verify:

* all cells execute without error, and both plots and the colorbar appear;
* the clean signal, measured signal, and linear instantaneous-frequency
  trajectory match their definitions;
* equal start and end frequencies produce constant instantaneous frequency;
* increasing and decreasing frequency settings work, and phase remains
  continuous across the record;
* the fixed seed reproduces the same noise pattern and parameter changes
  reuse it;
* each of the five signal controls recalculates the CWT of the measured
  signal;
* each visible-frequency slider updates the CWT y-limits and colorbar
  normalization without recalculating the CWT, while preserving a valid
  ordered range;
* toggling either overlay changes visibility only and does not recalculate
  the CWT;
* the true-frequency line matches the generating frequency trajectory;
* visible-area color limits use the intersection of the visible sample and
  frequency ranges;
* zooming and panning update color normalization and the colorbar without
  recalculating the CWT;
* signal-control changes preserve the current plot limits and normalize the
  regenerated CWT for the visible region;
* empty, all-zero, constant, or non-finite visible regions do not produce
  errors or invalid color limits; and
* the figure uses `figsize=(8, 4)`, begins with samples `0` through `5000`,
  labels the CWT axis `CWT Freq`, uses `viridis`, and positions the toolbar
  on the right without obscuring plot content.

Manual verification in the VS Code notebook is recommended for toolbar
placement and interactive zoom/pan behavior.

Do not proceed to frequency jumps after completing this notebook.
