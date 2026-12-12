# STS: Wavelet Notebook 04, Sudden Frequency Jump

## Goal

Specify a Jupyter notebook that demonstrates how the Continuous Wavelet
Transform (CWT) represents a sinusoidal signal with one frequency change at
an adjustable, known sample position. The frequency changes abruptly, while
the oscillation remains phase-continuous.

The educational purpose is visual observation and interpretation, not an
extensive explanation of wavelet theory.

The notebook is `Physics/Wavelet04_FrequencyJump.ipynb`.

## 1. Signal

Use `N = 10000` samples with indices `n = 0 ... N-1`. The user-adjustable
instantaneous normalized frequency is:

`f_inst[n] = f1` for `n < n_jump`

`f_inst[n] = f2` for `n >= n_jump`

Construct phase by accumulating the instantaneous frequency, including the
frequency at the current sample:

`phi[n] = phi0 + 2*pi*sum(f_inst[k] for k = 0 ... n)`

Generate the clean signal and measured signal:

`S[n] = A*sin(phi[n])`

`X[n] = S[n] + noise_amp*noise_pattern[n]`

This construction must keep phase continuous through the frequency change.
Do not add an independent phase jump. If `f1 == f2`, the signal is a
constant-frequency reference with no actual frequency change.

Generate one fixed unit-variance noise pattern per notebook execution:

`noise_pattern = np.random.default_rng(12345).standard_normal(N)`

Reuse that same pattern after every control change. The noise-amplitude
control scales the pattern; it must not generate a new noise realization.

## 2. Interactive controls

Use `ipywidgets`. All sliders must use `continuous_update=False`.

| Control | Initial value | Bounds | Step |
|---|---:|---:|---:|
| Amplitude `A` | `1.0` | `0.0` to `2.0` | `0.1` |
| Frequency before jump `f1` | `0.01` | `0.005` to `0.05` cycles/sample | `0.001` |
| Frequency after jump `f2` | `0.03` | `0.005` to `0.05` cycles/sample | `0.001` |
| Jump location `n_jump` | `5000` | `500` to `9500` samples | `100` |
| Initial phase `phi0` | `0.0` | `-pi` to `pi` radians | `pi/12` |
| Noise amplitude | `0.3` | `0.0` to `1.5` | `0.05` |
| Minimum visible CWT frequency | `0.0025` | `0.0025` to the current maximum minus one step | `0.0005` |
| Maximum visible CWT frequency | `0.1` | the current minimum plus one step to `0.1` | `0.0005` |

The start and end frequencies are independent: either can be less than,
equal to, or greater than the other. The jump location selects the first
sample using `f2`.

The visible-frequency sliders control only the displayed CWT y-range. Keep
the minimum below the maximum by at least one step. Adjust their bounds as
needed when either value changes to prevent an invalid range. The CWT
calculation always covers its complete configured frequency grid.

Also provide two initially unchecked checkboxes:

* **Overlay clean signal S[n]**: show or hide `S[n]` on the signal plot.
* **Show true frequency**: show or hide the exact piecewise-constant
  `f_inst[n]` on the CWT plot as ground truth, not as a CWT estimate.

Present the controls in this order: amplitude, `f1`, `f2`, jump location,
initial phase, noise amplitude, minimum visible CWT frequency, maximum
visible CWT frequency, then the two checkboxes together.

Amplitude, `f1`, `f2`, jump location, initial phase, and noise amplitude
change the signal and must recalculate its CWT. The visible-frequency
sliders and both checkboxes are visualization-only and must not recalculate
the CWT.

## 3. CWT

Use PyWavelets CWT with the fixed wavelet `cmor1.5-1.0`. Do not expose
wavelet selection, compare wavelets, or optimize the wavelet.

Calculate 192 logarithmically spaced rows over `0.0025` to `0.1`
cycles/sample using corresponding PyWavelets scales. Convert scales to
physical normalized frequency for display. Use sampling period `1.0` and
the FFT CWT method.

Transform the measured signal `X[n]` over all 10,000 samples, regardless
of the visible sample or frequency ranges. Do not recalculate the CWT when
only the displayed frequency range changes.

## 4. Visualization and fixed presentation

Use interactive Matplotlib support (`%matplotlib widget`) so the plots can
be zoomed and panned in VS Code. Display two vertically aligned plots with a
shared sample-index axis and constrained layout.

* Use fixed `figsize=(8, 4)`.
* Place the Matplotlib toolbar on the right side of the figure without
  obscuring plot content or axis labels.
* Use `viridis` for the CWT heatmap.
* Keep figure size, toolbar position, and colormap fixed; they are not user
  controls.

### Top plot: Measured signal

* Plot `X[n]` as the primary trace in `tab:blue`, line width `1.0`.
* Use sample index `n` on the horizontal axis and label the vertical axis
  `X[n]`.
* Keep the vertical limits at `-4.0` to `4.0`.
* Initially display samples `0` through `5000`.
* Include the selected amplitude, `f1`, `f2`, `n_jump`, initial phase, and
  noise amplitude in the measured-signal title.
* Show a legend in the upper-right and a grid with alpha `0.25`.
* Mark `n_jump` with a subtle gray dotted vertical line.
* When **Overlay clean signal S[n]** is enabled, show `S[n]` in
  `tab:orange`, line width `1.2`, alpha `0.8`. Keep it hidden by default.
  The measured signal remains visible.

### Bottom plot: CWT magnitude

* Show the magnitude of the CWT coefficients of `X[n]` as a heatmap with
  nearest-neighbor shading.
* Use the same sample-index axis as the signal plot.
* Label the vertical axis `CWT Freq` and the horizontal axis
  `Sample index n`.
* Label the plot `CWT magnitude of X[n]` and the colorbar
  `|CWT coefficients|`.
* Initially show the complete CWT frequency range, `0.0025` to `0.1`
  cycles/sample, and initially show samples `0` through `5000`.
* Include horizontal frequency grid lines with alpha `0.25`.
* Mark `n_jump` with a subtle white dotted vertical line.
* When **Show true frequency** is enabled, overlay the exact frequency
  history as a red dashed line of width `1.0`. Keep it hidden by default.

Users can zoom and pan to inspect the full 10,000-sample record and the
region around the jump. The toolbar's Home control restores the initial
view.

## 5. Visible-area color normalization

The CWT heatmap's color normalization and colorbar must describe the
coefficient magnitudes in the currently visible two-dimensional region,
not the complete CWT array.

Determine the visible coefficients using both:

* sample indices within the current horizontal axis limits; and
* normalized frequencies within the current vertical axis limits.

Ignore non-finite magnitudes. When the visible region has finite values with
distinct minimum and maximum, use those as the color limits and update the
colorbar to represent them.

Handle an empty region, a region containing no finite values, or
non-distinct limits without errors or invalid color normalization. For an
empty or all-zero region, use a safe range such as `0` to `1`. For a
positive constant region, use a distinct safe range such as `0` to its
positive value. The ground-truth line and jump marker must not affect
normalization.

## 6. Interaction behavior

### Zoom and pan

When zooming or panning changes the visible sample range, frequency range,
or both, recompute only the visible-area color limits and update the
colorbar. Do not recalculate the CWT.

### Visible CWT frequency sliders

When either visible-frequency slider changes:

* update the CWT heatmap's vertical limits;
* maintain a valid minimum-less-than-maximum range separated by at least
  one step;
* update color normalization and the colorbar for the newly visible
  sample-frequency intersection; and
* leave the signal, CWT coefficients, and horizontal view unchanged.

Changing these sliders must not recalculate the CWT.

### Signal controls

When amplitude, `f1`, `f2`, jump location, initial phase, or noise
amplitude changes:

* regenerate the piecewise-constant `f_inst[n]`, accumulated phase,
  `S[n]`, and `X[n]` using the fixed noise pattern;
* recalculate and display the CWT of `X[n]`;
* update the clean signal, true-frequency trajectory, and both jump markers;
* update the measured-signal title; and
* normalize colors for the currently visible CWT region.

Preserve the current plot limits when signal controls change. Do not force
the CWT vertical axis to follow `f1` or `f2`; the visible-frequency sliders
control the displayed frequency range.

### Overlay controls

Changing either checkbox only changes the visibility of its corresponding
overlay and redraws the figure. It must not change signal data, the
frequency history, CWT coefficients, or color normalization, and must not
recalculate the CWT.

## 7. Educational purpose and non-goals

Keep explanatory text short. Make it easy for users to:

1. set `f1 = f2` and observe the constant-frequency reference;
2. make `f2` slightly different from `f1` and inspect the signal and CWT
   near `n_jump`;
3. increase the difference between the two frequencies;
4. move the jump location;
5. reverse the jump direction by choosing `f2 < f1`;
6. add moderate noise;
7. reveal the true-frequency overlay and compare it with the CWT; and
8. compare the sudden jump with the slow continuous drift in Notebook 03.

Center the exploration on:

> How does a sudden frequency change appear in the CWT, and how sharply can
> we identify when it occurred?

Do not state in advance exactly what shape the CWT transition must have.

Do not introduce a deliberate phase jump, smooth frequency drift, secondary
frequency components, spikes, DWT, wavelet selection or comparison, wavelet
optimization, algorithmic jump estimation, CWT ridge extraction, denoising,
reconstruction, selectable colormaps, logarithmic color scaling,
percentile clipping, per-frequency normalization, user controls for color
normalization, or unrelated features.

Do not proceed to the phase-jump experiment after this notebook.

## 8. Validation

Run the notebook from beginning to end and report exactly what was tested,
the results, and anything that still requires manual verification.

Verify:

* all cells execute without error, and both plots and the colorbar appear;
* the clean signal, measured signal, piecewise frequency, and accumulated
  phase follow their definitions;
* `f1 = f2` produces constant frequency, while `f1 != f2` produces one
  frequency change at `n_jump`;
* phase remains continuous across the change;
* moving `n_jump`, increasing the frequency, and decreasing the frequency
  all work;
* the fixed seed reproduces the same noise pattern, which is reused after
  control changes;
* each of the six signal controls recalculates the CWT of the measured
  signal;
* both visible-frequency sliders update the y-range and colorbar without
  recalculating the CWT, and always preserve a valid ordered range;
* both overlays toggle visibility only and do not recalculate the CWT;
* both jump markers follow `n_jump`, and the true-frequency line matches
  the exact frequency history;
* visible-area color limits use the intersection of visible samples and
  frequencies, and the colorbar updates to those limits;
* zooming and panning update color normalization without recalculating the
  CWT;
* signal-control changes preserve the current plot limits and normalize
  the regenerated CWT for the visible region;
* empty, all-zero, constant, or non-finite visible regions do not cause
  errors or invalid color limits; and
* the figure uses `figsize=(8, 4)`, initially displays samples `0` through
  `5000`, labels the CWT axis `CWT Freq`, uses `viridis`, and places the
  toolbar on the right without obscuring plot content.

Manual verification in the VS Code notebook is recommended for toolbar
placement and interactive zoom/pan behavior.
