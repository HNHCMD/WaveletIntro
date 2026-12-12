# STS: Wavelet Notebook 06, Temporary Second Frequency

## Goal

Specify a Jupyter notebook that lets users observe how the Continuous
Wavelet Transform (CWT) represents a primary oscillation that runs through
the complete record and a second oscillation that is present only during a
user-selected interval.

The notebook is an observational experiment. Do not predict or explain in
advance what the temporary component should look like in the CWT.

## 1. Notebook

Create:

`Physics/Wavelet06_TemporarySecondFrequency.ipynb`

The notebook must run in VS Code with a Python Jupyter kernel. Preserve the
scientific purpose and educational progression of this notebook. Do not
modify Notebooks 01–05 or proceed to the spike experiment.

## 2. Signal

Use `N = 10000` samples and sample indices `n = 0 ... N-1`.

The primary oscillation is present and unchanged throughout the complete
record:

`S1[n] = A1 * sin(2*pi*f1*n)`

The secondary oscillation is present only in the half-open interval
`n_start <= n < n_end`:

`S2[n] = A2 * sin(2*pi*f2*(n - n_start))` within the interval

`S2[n] = 0` outside the interval

Combine the components and add noise:

`S[n] = S1[n] + S2[n]`

`X[n] = S[n] + noise_amplitude * noise_pattern[n]`

Generate one fixed unit-variance noise pattern per notebook execution:

`noise_pattern = np.random.default_rng(12345).standard_normal(N)`

Reuse this same pattern after every control change. The noise-amplitude
control scales the pattern and must not generate a new realization.

The primary component must remain a constant-amplitude, constant-frequency,
constant-phase sinusoid throughout the record. Do not introduce any primary
component change. The only intentional event is the temporary addition and
removal of the second oscillation.

## 3. Interactive controls

Use `ipywidgets`. All sliders must use `continuous_update=False`.

| Control | Initial value | Bounds | Step |
|---|---:|---:|---:|
| Primary amplitude `A1` | `1.0` | `0.0` to `2.0` | `0.1` |
| Primary normalized frequency `f1` | `0.01` | `0.005` to `0.05` cycles/sample | `0.001` |
| Secondary amplitude `A2` | `0.8` | `0.0` to `2.0` | `0.1` |
| Secondary normalized frequency `f2` | `0.03` | `0.005` to `0.05` cycles/sample | `0.001` |
| Secondary interval `[n_start, n_end)` | `[3000, 7000]` | `0` to `N` samples | `100` |
| Noise amplitude | `0.3` | `0.0` to `1.5` | `0.05` |
| Minimum visible CWT frequency | `0.0025` | `0.0025` to current maximum minus one step | `0.0005` |
| Maximum visible CWT frequency | `0.1` | current minimum plus one step to `0.1` | `0.0005` |

Use one interval range slider for `n_start` and `n_end`. Enforce
`0 <= n_start < n_end <= N`; if the two interval handles meet, move an
endpoint by one interval step so the interval remains nonempty.

Allow `f2` to equal `f1`. The user must be able to set `A2 = 0` for the
single-frequency reference case, choose clearly distinct or nearby
frequencies, and investigate equal frequencies.

Also provide two initially unchecked checkboxes:

* **Overlay clean signal S[n]**: show or hide the clean combined signal on
  the signal plot.
* **Show true frequencies**: show or hide the ground-truth frequency lines
  on the CWT plot.

Present the controls in this order: `A1`, `f1`, `A2`, `f2`, the interval,
noise amplitude, minimum visible CWT frequency, maximum visible CWT
frequency, then the two checkboxes side by side.

Use the widget descriptions `Primary A1`, `Primary f1`, `Second A2`,
`Second f2`, `Second n`, `Noise amp`, `CWT Freq.min`, and `CWT Freq.max`
for the corresponding controls.

Changes to `A1`, `f1`, `A2`, `f2`, the interval, or noise amplitude must
regenerate the signal and recalculate the CWT of `X[n]`. The visible-
frequency sliders, clean-signal checkbox, and true-frequency checkbox are
visualization-only controls and must not recalculate the CWT.

The visible-frequency sliders control only the displayed CWT y-range. Keep
the minimum strictly below the maximum by at least one step, updating their
bounds as either value changes.

## 4. CWT

Use PyWavelets CWT with fixed wavelet `cmor1.5-1.0`. Do not expose wavelet
selection, comparison, or tuning.

Calculate 192 logarithmically spaced rows from `0.0025` to `0.1`
cycles/sample using corresponding PyWavelets scales. Convert scales to
physical normalized frequency for display. Use sampling period `1.0` and
the FFT method.

Transform the measured signal `X[n]` over all 10,000 samples regardless of
the visible sample or frequency ranges. Changing the visible frequency
range, zooming, panning, or changing either checkbox must not recalculate
the CWT.

## 5. Visualization and fixed presentation

Use interactive Matplotlib support (`%matplotlib widget`) so users can zoom
and pan in the VS Code notebook. Display two vertically aligned plots with
a shared sample-index axis and constrained layout.

* Use fixed `figsize=(8, 4)`.
* Place the Matplotlib toolbar on the right side of the figure without
  obscuring plot content or axis labels.
* Use `viridis` for the CWT heatmap.
* Keep figure size, toolbar position, and colormap fixed; they are not user
  controls.
* Initially display samples `0` through `10000`.

### Top plot: measured signal

* Plot `X[n]` in `tab:blue` with line width `1.0`; label the vertical axis
  `X[n]`.
* Keep the vertical limits at `-5.0` to `5.0`.
* Include the selected `A1`, `f1`, `A2`, `f2`, interval, and noise
  amplitude in the measured-signal title.
* Format the interval portion of the title as
  `2nd in [{n_start},{n_end})`, with no spaces around the comma.
* Show the legend in the upper-right and a grid with alpha `0.25`.
* Mark `n_start` and `n_end` with gray dotted vertical lines, line width
  `1.0`, and alpha `0.7`.
* When **Overlay clean signal S[n]** is enabled, show `S[n]` in
  `tab:orange`, line width `1.2`, and alpha `0.8`. Keep it hidden by
  default; the measured signal remains visible.

### Bottom plot: CWT magnitude

* Show the magnitude of the CWT coefficients of `X[n]` as a rasterized
  heatmap with nearest-neighbor shading.
* Use the same sample-index axis as the signal plot.
* Label the vertical axis `CWT Freq` and horizontal axis `Sample index n`.
* Title the plot `CWT magnitude of X[n]` and label the colorbar
  `|CWT coefficients|`.
* Initially show the complete CWT frequency range, `0.0025` to `0.1`
  cycles/sample, using the visible-frequency slider values.
* Include horizontal frequency grid lines with alpha `0.25`.
* Mark `n_start` and `n_end` with white dotted vertical lines, line width
  `1.0`, and alpha `0.6`.

Users must be able to zoom and pan to inspect the full record and compare
the waveform and CWT around the interval boundaries. The toolbar's Home
control restores the initial view.

## 6. Ground-truth frequency overlay

When **Show true frequencies** is enabled, overlay:

* `f1` across the complete record as a red dashed line with line width
  `1.0`;
* `f2` only over the secondary-component interval as an orange dashed line
  with line width `1.0`.

Keep both lines hidden by default. These lines show frequencies used to
construct the synthetic signal; they are not estimates from the CWT. The
overlay must not affect the heatmap color normalization or trigger a CWT
recalculation.

## 7. Visible-area color normalization

The heatmap color normalization and colorbar must describe CWT coefficient
magnitudes in the currently visible two-dimensional region, not over the
complete CWT array.

Determine the visible coefficients using both:

* sample indices within the current horizontal axis limits; and
* normalized frequencies within the current vertical axis limits.

Ignore non-finite magnitudes. When the visible region has finite values with
distinct minimum and maximum, use those as the color limits and update the
colorbar to represent them.

Handle an empty visible region, a region containing no finite values, and
non-distinct limits without errors or invalid normalization. Use a safe
range of `0` to `1` for an empty or all-zero region. For a positive
constant region, use a distinct safe range from `0` to its positive value.
Interval markers and overlays must not affect normalization.

## 8. Interaction behavior

### Zoom and pan

When zooming or panning changes the visible sample range, frequency range,
or both, recompute only the visible-area color limits and update the
colorbar. Do not recalculate the CWT.

### Visible CWT frequency sliders

When either visible-frequency slider changes:

* update the heatmap's vertical limits;
* maintain a valid ordered range separated by at least one step;
* update the color normalization and colorbar for the newly visible
  sample-frequency intersection; and
* leave the signal, CWT coefficients, and horizontal view unchanged.

Changing these sliders must not recalculate the CWT.

### Signal controls

When `A1`, `f1`, `A2`, `f2`, the interval, or noise amplitude changes:

* regenerate `S1[n]`, `S2[n]`, `S[n]`, and `X[n]` using the fixed noise
  pattern;
* preserve the unchanged primary oscillation and the half-open secondary
  interval;
* recalculate and display the CWT of `X[n]`;
* update both interval markers, the measured-signal title, and ground-truth
  frequency data; and
* normalize colors for the currently visible CWT region.

Preserve the current plot limits when signal controls change.

### Checkboxes

Changing **Overlay clean signal S[n]** only changes the clean trace's
visibility and redraws the figure. Changing **Show true frequencies** only
changes the two ground-truth lines' visibility and redraws the figure.
Neither checkbox may alter signal data, CWT coefficients, or color
normalization, or recalculate the CWT.

## 9. Educational purpose and non-goals

Keep explanatory text short. Encourage users to:

1. set `A2 = 0` and observe the single-frequency reference;
2. choose a clearly distinct `f2` and inspect the waveform before the CWT;
3. compare the CWT with and without **Show true frequencies**;
4. move and resize the secondary interval;
5. change `A2`;
6. move `f2` progressively closer to `f1`, then try `f2 = f1`;
7. add moderate noise; and
8. zoom into the beginning and end of the temporary component.

Center the exploration on whether the CWT shows two frequencies coexisting
only during part of the record, whether the interval boundaries are
recognizable, and how the observation compares with the original waveform.
Do not answer these questions in advance. Keep observations separate from
assumptions; not every visible CWT feature is a separate physical frequency.

Do not introduce primary-frequency drift or jumps, primary phase or
amplitude changes, phase jumps, spikes, more than two physical
oscillations, DWT, wavelet comparison or tuning, CWT ridge extraction,
algorithmic frequency estimation, automatic interval detection, denoising,
signal reconstruction, selectable colormaps, logarithmic color scaling,
percentile clipping, per-frequency normalization, user controls for color
normalization, or unrelated features.

## 10. Validation

Run the notebook from beginning to end and verify:

* all cells execute without error and both plots and the colorbar appear;
* the primary oscillation exists throughout the complete record and does
  not change when the secondary controls change;
* the secondary oscillation exists only for `n_start <= n < n_end`, and
  the interval control never permits an empty interval;
* `A2 = 0` gives the single-frequency reference;
* `f1` and `f2` are independently adjustable and `f2 = f1` is permitted;
* the fixed seed reproduces the same noise pattern after control changes;
* all six signal controls recalculate the CWT and update the plots and
  interval markers;
* both visible-frequency sliders update the y-range and visible-area
  colorbar without recalculating the CWT and maintain a valid range;
* the clean-signal and true-frequency checkboxes change visibility only;
* the true-frequency overlay matches the frequencies and interval used to
  generate the signal;
* the color limits use the visible sample-frequency intersection, including
  after x- or y-range changes and signal-control recalculations;
* zooming and panning update color normalization without recalculating the
  CWT;
* empty, all-zero, constant, or non-finite visible regions do not produce
  errors or invalid color limits;
* the plots remain horizontally aligned and preserve the current view when
  signal controls change; and
* the figure uses `figsize=(8, 4)`, initially displays samples `0` through
  `10000`, labels the CWT axis `CWT Freq`, uses `viridis`, and places the
  toolbar on the right without obscuring plot content.

Manual verification in the VS Code notebook is recommended for toolbar
placement and interactive zoom/pan behavior.
