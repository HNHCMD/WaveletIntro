# STS: Wavelet Notebook 05, Sudden Phase Jump

## Goal

Specify a Jupyter notebook that demonstrates how the Continuous Wavelet
Transform (CWT) represents a sinusoidal signal with one abrupt phase change
at a known sample position while its carrier frequency remains exactly
constant.

The educational purpose is to let users compare the waveform around the
phase change with the corresponding CWT picture. Do not explain in advance
what signature the phase change must produce.

The notebook is `Physics/Wavelet05_PhaseJump.ipynb`.

## 1. Signal

Use `N = 10000` samples with indices `n = 0 ... N-1`. The user-adjustable
normalized frequency `f` is constant over the entire record. Define phase as:

`phi[n] = phi0 + 2*pi*f*n` for `n < n_jump`

`phi[n] = phi0 + 2*pi*f*n + delta_phi` for `n >= n_jump`

The phase jump control is in degrees; convert it to radians for this
calculation:

`delta_phi = deg2rad(jump_deg)`

Generate the clean signal and measured signal:

`S[n] = A*sin(phi[n])`

`X[n] = S[n] + noise_amp*noise_pattern[n]`

The only intentional event at `n_jump` is the phase step. Do not introduce
frequency drift, a frequency jump, amplitude change, or a secondary
frequency component. A `0°` phase step is the no-event reference. Keep
`360°` available as a control experiment without explaining its observed
result in advance.

Generate one fixed unit-variance noise pattern per notebook execution:

`noise_pattern = np.random.default_rng(12345).standard_normal(N)`

Reuse that same pattern after every control change. The noise-amplitude
control scales the pattern; it must not generate a new noise realization.

## 2. Interactive controls

Use `ipywidgets`. All sliders must use `continuous_update=False`.

| Control | Initial value | Bounds | Step |
|---|---:|---:|---:|
| Amplitude `A` | `1.0` | `0.0` to `2.0` | `0.1` |
| Normalized frequency `f` | `0.01` | `0.005` to `0.05` cycles/sample | `0.001` |
| Initial phase `phi0` | `0.0` | `-pi` to `pi` radians | `pi/12` |
| Phase jump | `0°` | `0°` to `360°` | `15°` |
| Jump location `n_jump` | `5000` | `500` to `9500` samples | `100` |
| Noise amplitude | `0.3` | `0.0` to `1.5` | `0.05` |
| Minimum visible CWT frequency | `0.0025` | `0.0025` to the current maximum minus one step | `0.0005` |
| Maximum visible CWT frequency | `0.1` | the current minimum plus one step to `0.1` | `0.0005` |

Use the phase-jump slider in degrees so that values such as `0°`, `45°`,
`90°`, `180°`, `270°`, and `360°` can be investigated.

The visible-frequency sliders control only the displayed CWT y-range. Keep
the minimum below the maximum by at least one step. Adjust their bounds as
needed when either value changes to prevent an invalid range. The CWT
calculation always covers its complete configured frequency grid.

Also provide one initially unchecked checkbox:

* **Overlay clean signal S[n]**: show or hide `S[n]` on the signal plot.

Present the controls in this order: amplitude, normalized frequency,
initial phase, phase jump in degrees, jump location, noise amplitude,
minimum visible CWT frequency, maximum visible CWT frequency, and the clean
signal overlay checkbox.

Amplitude, frequency, initial phase, phase jump, jump location, and noise
amplitude change the signal and must recalculate its CWT. The visible-
frequency sliders and clean-signal checkbox are visualization-only and
must not recalculate the CWT.

## 3. CWT

Use PyWavelets CWT with the fixed wavelet `cmor1.5-1.0`. Do not expose
wavelet selection, compare wavelets, or tune the wavelet.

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
* Include the selected amplitude, frequency, initial phase, phase-jump
  degrees, jump location, and noise amplitude in the measured-signal title.
* Show a legend in the upper-right and a grid with alpha `0.25`.
* Mark `n_jump` with a gray dotted vertical line, line width `1.0`, and
  alpha `0.7`.
* When **Overlay clean signal S[n]** is enabled, show `S[n]` in
  `tab:orange`, line width `1.2`, alpha `0.8`. Keep it hidden by default.
  The measured signal remains visible.

### Bottom plot: CWT magnitude

* Show the magnitude of the CWT coefficients of `X[n]` as a heatmap with
  nearest-neighbor shading and rasterization enabled.
* Use the same sample-index axis as the signal plot.
* Label the vertical axis `CWT Freq` and the horizontal axis
  `Sample index n`.
* Label the plot `CWT magnitude of X[n]` and the colorbar
  `|CWT coefficients|`.
* Initially show the complete CWT frequency range, `0.0025` to `0.1`
  cycles/sample, and initially show samples `0` through `5000`.
* Include horizontal frequency grid lines with alpha `0.25`.
* Mark `n_jump` with a white dotted vertical line, line width `1.0`, and
  alpha `0.6`.

There is no changing true-frequency trajectory in this experiment. Do not
add a true-frequency overlay or calculate or display a phase estimate from
the CWT.

Users can zoom and pan to inspect the full 10,000-sample record and closely
compare the waveform and CWT around `n_jump`. The toolbar's Home control
restores the initial view.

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
positive value. The phase-jump markers and clean-signal overlay must not
affect normalization.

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

When amplitude, frequency, initial phase, phase jump, jump location, or
noise amplitude changes:

* regenerate `phi[n]`, `S[n]`, and `X[n]` using the fixed noise pattern;
* keep the carrier frequency constant across the whole record;
* apply the phase offset only at and after `n_jump`;
* recalculate and display the CWT of `X[n]`;
* update both jump markers and the measured-signal title; and
* normalize colors for the currently visible CWT region.

Preserve the current plot limits when signal controls change. Do not force
the CWT vertical axis to follow the selected carrier frequency; the
visible-frequency sliders control the displayed frequency range.

### Clean-signal overlay

Changing **Overlay clean signal S[n]** only changes the clean trace's
visibility and redraws the figure. It must not change signal data, CWT
coefficients, or color normalization, and must not recalculate the CWT.

## 7. Educational purpose and non-goals

Keep explanatory text short. Encourage users to:

1. set the phase jump to `0°` and observe the reference signal and CWT;
2. introduce a small phase jump, then try `90°` and `180°`;
3. compare other phase-jump values, including `360°`, without assuming
   beforehand how the plots will respond;
4. move `n_jump` and closely zoom around the marker;
5. change the constant carrier frequency and add moderate noise; and
6. compare the original waveform and CWT at the same sample location, then
   compare conceptually with the frequency jump in Notebook 04.

Center the exploration on:

> Can the CWT reveal the location of a sudden phase change when the
> oscillation frequency itself never changes?

and:

> How does the appearance depend on the magnitude of the phase jump?

Do not provide the answers in advance.

Do not introduce frequency drift, frequency or amplitude jumps, secondary
frequency components, spikes, DWT, wavelet selection or comparison, wavelet
tuning, CWT ridge extraction, phase estimation from the CWT, automatic
phase-jump detection, denoising, reconstruction, selectable colormaps,
logarithmic color scaling, percentile clipping, per-frequency
normalization, user controls for color normalization, or unrelated
features.

Do not proceed to the secondary-frequency experiment after this notebook.

## 8. Validation

Run the notebook from beginning to end and report exactly what was tested,
the results, and anything that still requires manual verification.

Verify:

* all cells execute without error, and both plots and the colorbar appear;
* the clean and measured signals match the phase-step equations;
* frequency remains constant throughout every experiment;
* `0°` produces the no-phase-jump reference and `360°` is available as a
  control experiment;
* changing phase-jump magnitude changes only the phase offset at and after
  `n_jump`, and moving `n_jump` moves that event;
* the fixed seed reproduces the same noise pattern, which is reused after
  control changes;
* each of the six signal controls recalculates the CWT of the measured
  signal;
* both visible-frequency sliders update the y-range and colorbar without
  recalculating the CWT, and always preserve a valid ordered range;
* the clean-signal checkbox changes visibility only and does not
  recalculate the CWT;
* both jump markers follow `n_jump`;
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
