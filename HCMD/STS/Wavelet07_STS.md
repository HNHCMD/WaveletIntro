# STS: Wavelet Notebook 07, Spikes

## Goal

Specify an interactive notebook for observing how the established
Continuous Wavelet Transform (CWT) represents a single, short-duration
amplitude disturbance added to a simple oscillatory signal.

The experiment is observational. Do not assume that the CWT will provide a
particularly useful representation of the spike or tune the analysis to make
the spike appear more prominent. The central question is:

> What does the existing CWT representation show when a short amplitude
> disturbance occurs?

An honest observation that the original waveform is clearer than the CWT is
valid.

## 1. Notebook

Create:

`Physics/Wavelet07_Spike.ipynb`

The notebook must run in VS Code with a Python Jupyter kernel. Use
`ipywidgets` for the interactive controls and interactive Matplotlib support
for plot zooming and panning.

Keep explanatory text short. Preserve the scientific purpose and sequence of
the prior notebooks without adding unrelated features.

## 2. Signal model

Use `N = 10000` samples and sample indices `n = 0 ... N-1`.

The clean background is a single constant-amplitude, constant-frequency,
constant-phase sinusoid:

`S0[n] = A * sin(2*pi*f*n + phi)`

Add exactly one Gaussian-shaped amplitude pulse:

`P[n] = spike_amp * exp(-0.5 * ((n - n_spike) / spike_width)**2)`

The clean signal and measured signal are:

`S[n] = S0[n] + P[n]`

`X[n] = S[n] + noise_amp * noise_pattern[n]`

The Gaussian pulse is a convenient controlled disturbance, not a physically
special signal or a wavelet-theory feature. Its peak is centered at
`n_spike`; its amplitude and width are independently adjustable. Do not
interpret the pulse itself as a particular frequency.

Create one reproducible unit-variance noise realization per notebook
execution:

`noise_pattern = np.random.default_rng(12345).standard_normal(N)`

Reuse that same pattern after every control change. The noise-amplitude
control scales the pattern; it must not generate a new realization.

Setting `spike_amp` to zero removes the pulse and gives the ordinary
single-sinusoid reference with the selected noise level. No other signal
component may be introduced.

## 3. Interactive controls

All sliders must use `continuous_update=False`.

| Control                       | Initial value | Bounds                                            | Step                       | Description    |
| ----------------------------- | -------------:| -------------------------------------------------:| --------------------------:| -------------- |
| Background amplitude `A`      | `1.0`         | `0.0` to `2.0`                                    | `0.1`                      | `Amplitude A`  |
| Normalized frequency `f`      | `0.01`        | `0.005` to `0.05` cycles/sample                   | `0.001`                    | `Frequency f`  |
| Initial phase `phi`           | `0.0`         | `-pi` to `pi`                                     | `pi/12`                    | `Phase phi`    |
| Noise amplitude               | `0.3`         | `0.0` to `1.5`                                    | `0.05`                     | `Noise amp`    |
| Spike position `n_spike`      | `5000`        | `500` to `9500` samples                           | `100`                      | `Spike n`      |
| Spike amplitude               | `2.0`         | `0.0` to `4.0`                                    | `0.1`                      | `Spike amp`    |
| Spike width                   | `5.0`         | logarithmic, approximately `1` to `316.2` samples | `0.05` in base-10 exponent | `Spike width`  |
| Minimum visible CWT frequency | `0.0025`      | `0.0025` to current maximum minus one step        | `0.0005`                   | `CWT Freq.min` |
| Maximum visible CWT frequency | `0.1`         | current minimum plus one step to `0.1`            | `0.0005`                   | `CWT Freq.max` |

Implement spike width as a base-10 logarithmic slider with exponent range
`0.0` to `2.5` and initial width `5.0`. This permits a very narrow pulse
approaching one sample in width.

Provide two initially unchecked checkboxes:

* **Clean signal**: show or hide `S[n]` on the signal plot.
* **CWT spike marker**: show or hide the vertical `n_spike` marker on the
  CWT heatmap.

Keep the controls in a compact two-column grid with equal-width columns.
Place the signal controls and frequency-range controls in row order as shown
in the control table, with the two checkboxes side by side in the final grid
cell. Use no vertical grid gap, an `8px` horizontal gap, and `28px` height
with zero margin for the controls. The control pane layout and sizing are
fixed presentation choices, not user controls.

The minimum and maximum visible-frequency sliders control only the heatmap's
displayed vertical range. Maintain a valid ordered range with at least one
step between the values by adjusting the opposite slider's bound as needed.
Their bounds must remain within the frequency range represented by the CWT.

Changes to `A`, `f`, `phi`, noise amplitude, spike position, spike amplitude,
or spike width must regenerate the signal and recalculate the CWT. Changes to
either visible-frequency slider or either checkbox are visualization-only and
must not recalculate the CWT.

## 4. CWT

Use PyWavelets CWT with the fixed wavelet:

`cmor1.5-1.0`

Do not expose wavelet selection, comparison, or tuning.

Calculate 192 logarithmically spaced frequency rows from `0.0025` to `0.1`
cycles/sample using:

* `frequency_grid = np.geomspace(0.0025, 0.1, 192)`
* scales derived with `pywt.frequency2scale`
* displayed physical frequencies derived with `pywt.scale2frequency`

Transform the full measured signal `X[n]` using sampling period `1.0` and
PyWavelets' FFT method. Display normalized frequency in cycles/sample, not
raw wavelet scale.

The CWT must cover all 10,000 samples regardless of the visible sample or
frequency ranges. Zooming, panning, changing a visible-frequency slider, or
toggling a checkbox must not recalculate it.

## 5. Visualization and fixed presentation

Use `%matplotlib widget` and display two vertically aligned plots with a
shared sample-index axis and constrained layout.

* Use fixed `figsize=(8, 4)`.
* Place the Matplotlib toolbar on the right side of the figure without
  obscuring plot content or axis labels.
* Use `viridis` for the CWT heatmap.
* Initially display samples `0` through `10000`.
* Keep figure size, toolbar position, colormap, and control-pane layout fixed;
  they are not user controls.

### Top plot: measured signal

* Plot `X[n]` against sample index `n` in `tab:blue`, with line width `1.0`.
* Label the vertical axis `X[n]`.
* Use vertical limits `-5.0` to `7.0`.
* Show a title containing the selected amplitude, frequency, phase, spike
  amplitude, spike width, spike position, and noise amplitude.
* Show the legend in the upper-right and a grid with alpha `0.25`.
* Mark `n_spike` with a gray dotted vertical line, line width `1.0`, and
  alpha `0.7`.
* Plot the clean signal `S[n]` in `tab:orange`, with line width `1.2` and
  alpha `0.8`. Keep it hidden by default. The **Clean signal** checkbox
  changes only its visibility.

### Bottom plot: CWT magnitude

* Display the magnitude of the CWT coefficients of `X[n]` as a rasterized
  heatmap with nearest-neighbor shading.
* Use the same sample-index axis as the signal plot.
* Label the axes `Sample index n` and `CWT Freq`.
* Use the title `CWT magnitude of X[n]`.
* Label the colorbar `|CWT coefficients|`.
* Initially display the full calculated frequency range, `0.0025` to `0.1`
  cycles/sample, according to the visible-frequency slider values.
* Draw horizontal frequency grid lines with alpha `0.25`.
* Mark `n_spike` with a white dotted vertical line, line width `1.0`, and
  alpha `0.6`. Keep this marker hidden by default. The **CWT spike marker**
  checkbox changes only its visibility; its position must still track
  `n_spike` when the checkbox is enabled.

The plots must remain horizontally aligned so the signal and CWT can be
compared at the same sample location. Users must be able to zoom and pan to
inspect the spike neighborhood.

## 6. Visible-area color normalization

The heatmap normalization and colorbar must describe coefficient magnitudes
within the currently visible two-dimensional heatmap region, not the complete
CWT array.

Determine the visible region using both:

* sample indices within the current horizontal axis limits; and
* normalized frequencies within the current vertical axis limits.

For the coefficient magnitudes in that intersection, ignore non-finite
values. If finite values have distinct minimum and maximum, use those as the
color limits and update the colorbar.

Handle empty regions and degenerate data safely:

* An empty visible sample-frequency intersection or no finite values uses
  color limits `0` to `1`.
* An all-zero region uses color limits `0` to `1`.
* A positive constant region uses color limits `0` to its positive value.

Markers, signal lines, and checkbox overlays must not affect normalization.

## 7. Interaction behavior

### Signal controls

When any signal control changes:

1. Recompute `S0[n]`, `P[n]`, `S[n]`, and `X[n]` using the fixed noise
   pattern.
2. Recalculate and display the CWT of the full measured signal.
3. Update the measured and clean signal traces, both spike-marker positions,
   and the measured-signal title.
4. Normalize the heatmap using the currently visible sample-frequency
   intersection.
5. Preserve the current plot limits.

Changing spike settings must not change the background sinusoid's frequency
or phase. Changing background settings must not introduce another event or
signal component.

### Visible-frequency sliders

When either visible-frequency slider changes:

* update the heatmap's vertical axis limits;
* maintain the valid, ordered range;
* update color normalization and the colorbar for the newly visible
  sample-frequency intersection; and
* leave the signal, CWT coefficients, and horizontal view unchanged.

These sliders must not recalculate the CWT.

### Zoom and pan

When zooming or panning changes the visible sample range, frequency range,
or both, update the color limits and colorbar for the new visible
two-dimensional region. Do not recalculate the CWT.

### Checkboxes

Changing **Clean signal** changes only the clean trace visibility and
redraws the figure. Changing **CWT spike marker** changes only the CWT
marker visibility and redraws the figure. Neither checkbox may change signal
data, coefficients, color normalization, or plot limits, or trigger a CWT
recalculation.

## 8. Educational progression and interpretation

Encourage users to:

1. Set **Spike amp** to zero and observe the ordinary reference signal and
   CWT.
2. Restore a clearly visible spike and inspect the complete waveform.
3. Examine the CWT without assuming what should appear.
4. Zoom into `n_spike` in both plots and compare the same sample region.
5. Increase and decrease spike amplitude.
6. Make the spike progressively narrower, then somewhat wider.
7. Move the spike to another position.
8. Add moderate noise and note which observations remain recognizable.
9. Ask whether the CWT provides information beyond the original waveform.

Keep the underlying truth explicit: the data contain one continuous
sinusoid, one localized amplitude disturbance, and optional random noise.
Do not describe the spike as a frequency or interpret surrounding CWT
structure as a new sustained oscillation unless such a component is present
in the signal definition.

## 9. Explicit non-goals

Do not:

* introduce multiple spikes;
* introduce frequency drift, frequency jumps, phase jumps, or secondary
  frequencies;
* change or compare wavelets, or tune the CWT specifically for spike
  detection;
* introduce DWT;
* automatically detect or classify the spike;
* extract CWT ridges;
* denoise or reconstruct the signal;
* add selectable colormaps, logarithmic color scaling, percentile clipping,
  per-frequency normalization, or user controls for color normalization; or
* add unrelated features.

## 10. Validation

Run the notebook from beginning to end and verify:

* all cells execute without error and both plots, controls, and colorbar
  appear;
* the figure uses `figsize=(8, 4)`, begins at sample range `0` to `10000`,
  uses the `CWT Freq` label and `viridis`, and places the toolbar on the
  right;
* the control pane has two columns, compact vertical spacing, and two
  side-by-side checkboxes;
* all sliders use `continuous_update=False` and remain within their
  specified bounds;
* zero spike amplitude gives the single-sinusoid reference with the same
  noise pattern;
* exactly one Gaussian pulse is present, and its position, amplitude, and
  width controls update the signal and marker positions;
* amplitude, frequency, phase, noise, and spike controls recalculate the
  CWT and update both plots;
* changing spike controls does not change background frequency or phase;
* toggling either checkbox changes only visibility and does not recalculate
  the CWT;
* changing either visible-frequency slider updates the y-axis and
  visible-area color normalization without recalculating the CWT, while
  maintaining a valid frequency range;
* zooming and panning update color normalization without recalculating the
  CWT;
* normalization uses the visible sample-frequency intersection and handles
  empty, all-zero, constant, and non-finite regions safely; and
* the signal and heatmap remain horizontally aligned and signal-control
  changes preserve the current plot limits.

Manual verification in the VS Code notebook is recommended for toolbar
placement and mouse-driven zoom/pan behavior.


