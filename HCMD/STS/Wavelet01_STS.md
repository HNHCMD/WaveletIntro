# STS: Wavelet Notebook 01, Simple Oscillation (Revision)

## Goal

Specify the current behavior and presentation of the simple-oscillation
notebook. It demonstrates the Continuous Wavelet Transform (CWT) of one
perfectly clean sinusoid. The educational purpose is to let users adjust a
known signal and interpret its corresponding CWT magnitude heatmap, not to
teach wavelet theory.

The notebook is `Physics/Wavelet01_SimpleOscillation.ipynb`. This document is
a separate, revised specification; do not overwrite the original
`Wavelet01_STS.md`.

## 1. Signal

Generate exactly one sinusoid:

`X[n] = A sin(2 pi f n + phi)`

where:

* `N = 10000` and `n = 0 ... N-1`;
* `A` is amplitude;
* `f` is normalized frequency in cycles/sample; and
* `phi` is phase in radians.

Use no noise or additional signal components. Initial values must show
multiple oscillations.

## 2. Interactive controls

Use `ipywidgets`. All sliders update on release (`continuous_update=False`).

Provide these controls:

| Control | Initial value | Bounds | Step |
|---|---:|---:|---:|
| Amplitude `A` | `1.0` | `0.0` to `2.0` | `0.1` |
| Signal frequency `f` | `0.01` | `0.005` to `0.05` cycles/sample | `0.001` |
| Phase `phi` | `0.0` | `-pi` to `pi` radians | `pi/12` |
| Minimum visible CWT frequency | `0.0025` | `0.0025` to the current maximum minus one step | `0.0005` |
| Maximum visible CWT frequency | `0.1` | the current minimum plus one step to `0.1` | `0.0005` |

The CWT frequency controls are visualization controls. Keep the minimum
strictly below the maximum by at least one slider step. Their bounds must
adjust with the other slider as needed so that users cannot select an invalid
range.

Changing amplitude, signal frequency, or phase regenerates the signal and
recalculates the CWT. Changing either visible-frequency control changes only
the heatmap's y-axis limits and its visible-area color normalization; it must
not recalculate the CWT.

## 3. CWT

Use PyWavelets CWT with the fixed wavelet `cmor1.5-1.0`. Do not expose the
wavelet as a user-selectable option.

Calculate CWT rows for 192 logarithmically spaced normalized frequencies
between `0.0025` and `0.1` cycles/sample. Use the corresponding PyWavelets
scales, display physical normalized frequency on the vertical axis, and
calculate the transform over all 10,000 samples regardless of the visible
frequency range.

## 4. Visualization

Use interactive Matplotlib support (`%matplotlib widget`) so users can zoom
and pan in a VS Code notebook. Display two vertically aligned axes that share
the sample-index axis.

### Figure and toolbar

* Use the fixed figure size `figsize=(8, 4)` with constrained layout.
* Place the interactive Matplotlib toolbar on the **right side** of the
  figure. It must not cover axis labels or plot content.
* Keep the figure size and toolbar placement fixed; they are not user
  controls.

### Top plot: Original signal

* Horizontal axis: sample index `n`.
* Vertical axis: `X[n]`.
* Initial horizontal view: samples `0` through `1000`.
* Keep the signal y-limits fixed at `-2.2` to `2.2`.
* Show the selected `A`, `f`, and `phi` in the signal plot title after a
  signal-control change.

### Bottom plot: CWT Magnitude

* Horizontal axis: the same sample index as the signal plot.
* Vertical axis: normalized frequency in cycles/sample.
* Use the y-axis label `CWT Freq`.
* Initial y-limits come from the minimum and maximum visible CWT frequency
  slider values (`0.0025` and `0.1` cycles/sample).
* Show the magnitude of the CWT coefficients as a heatmap, using a fixed
  `viridis` colormap.
* Include a colorbar labelled `|CWT coefficients|`.

The initial horizontal view is `0` through `1000`; users can pan or zoom to
inspect other parts of the complete signal and transform.

## 5. Visible-area color normalization

The heatmap normalization and colorbar must describe the coefficient
magnitudes in the currently visible two-dimensional heatmap region, not the
entire coefficient array.

Determine the visible coefficients using both:

* sample indices within the current horizontal axis limits; and
* CWT frequency values within the current vertical axis limits.

Use the minimum and maximum finite magnitudes in that intersection as the
color limits when they are distinct. Update the colorbar whenever the limits
change.

If the visible region contains no coefficients, use a safe valid fallback
range. If the visible magnitudes are constant, avoid equal color limits by
using a safe range (for example, `0` to the positive constant, or `0` to `1`
when the values are zero). Ignore non-finite magnitudes when determining
limits.

## 6. Interactions

### Zoom and pan

When zooming or panning changes the visible sample or frequency range,
recompute only the visible subset's color limits and update the colorbar.
Do not recalculate the CWT as a result of zooming or panning.

### Visible-frequency sliders

Changing either visible-frequency slider must update the CWT heatmap y-limits
and normalize the colors using the resulting visible two-dimensional region.
These controls must not change the signal, the CWT coefficients, or the
sample-index view.

### Signal sliders

Changing amplitude, signal frequency, or phase must recalculate the signal
and CWT, update both plots, and normalize the color range using the currently
visible CWT area. Preserve the current plot limits, including a y-range
selected with the visible-frequency sliders or Matplotlib navigation.

## 7. Educational emphasis and non-goals

Keep explanatory text short. Encourage users to:

1. change signal frequency and compare the waveform with the CWT band;
2. change amplitude and observe waveform height and band magnitude;
3. change phase and observe the waveform and CWT;
4. adjust the visible CWT frequency range;
5. zoom or pan to inspect regions; and
6. form their own observations.

Do not introduce DWT, other wavelets, wavelet selection or optimization,
noise, drift, jumps, secondary frequencies, spikes, denoising, reconstruction,
selectable colormaps, logarithmic color scaling, percentile clipping,
per-frequency normalization, color-normalization controls, or unrelated
features.

## 8. Validation

Run the notebook from beginning to end and report what was actually tested.
Identify any behavior that still requires manual verification.

Verify:

* all cells execute without error, and both plots and the colorbar appear;
* the signal contains only the specified sinusoid and has 10,000 samples;
* the dominant CWT band corresponds to the selected signal frequency;
* amplitude, signal frequency, and phase changes update the signal and CWT;
* both visible-frequency sliders update the y-axis and preserve a valid
  minimum-less-than-maximum range;
* visible-frequency slider changes do not recalculate the CWT;
* slider changes, zooming, and panning use the currently visible
  two-dimensional coefficient region for color normalization;
* zooming and panning update the colorbar without recalculating the CWT;
* signal-control changes preserve the visible plot range and normalize the
  regenerated CWT for that range;
* empty, zero-valued, constant-valued, or non-finite visible regions do not
  cause errors or invalid color limits;
* the figure uses `figsize=(8, 4)`, the CWT y-axis label is `CWT Freq`, and
  the toolbar is on the right without obscuring plot content.

Manual verification in the VS Code notebook is recommended for toolbar
placement and interactive zoom/pan behavior.

Do not proceed to a more complicated signal after completing this notebook.
