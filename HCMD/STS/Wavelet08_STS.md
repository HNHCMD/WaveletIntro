# STS: Wavelet Notebook 08, Reality

## Goal

Specify a Jupyter notebook that combines previously studied signal phenomena
in one fixed, synthetic measured record. The learner should inspect the
waveform and its Continuous Wavelet Transform (CWT), record an
interpretation, and only then reveal the known construction.

The central question is:

> Can we read the history of a realistic, imperfect oscillatory signal from
> its CWT representation?

The scalogram is evidence to interpret, not an automatically labeled map of
physical causes. Ambiguity is educational; do not score or automatically
interpret the learner's observations.

## 1. Notebook

Create:

`Physics/Wavelet08_Reality.ipynb`

The notebook must run in VS Code with a Python Jupyter kernel. Use
`ipywidgets` controls and interactive Matplotlib support for zooming and
panning. Keep the synthetic scenario parameters together in a clearly
labeled configuration section and use understandable signal-building stages.

This is a fixed scenario, not a collection of event-parameter sliders. Do not
modify earlier notebooks or introduce a new signal phenomenon.

## 2. Fixed signal scenario

Use `N = 10000` samples and sample indices `n = 0 ... N-1`. Normalized
frequencies are in cycles/sample.

### Primary frequency and phase

The primary oscillation has amplitude `1.0` and initial phase parameter
`0.0`. Its instantaneous frequency `f[n]` is:

| Sample interval | Frequency |
|---|---|
| `0 <= n < 2500` | `0.010` |
| `2500 <= n < 4500` | linear drift from `0.010` to `0.020`, including both endpoints |
| `4500 <= n < 6500` | `0.020` |
| `6500 <= n < 10000` | `0.035` |

Use `np.linspace(0.010, 0.020, 2000)` for the drift interval. Accumulate
phase from the instantaneous frequency, then apply one phase jump:

`phi[n] = 2*pi*sum(f[k] for k in 0..n) + (2*pi/3 if n >= 1500 else 0)`

The primary signal is `S1[n] = sin(phi[n])`. The intentional phase jump at
sample `1500` does not change primary amplitude or the configured
instantaneous frequency. The frequency jump at sample `6500` changes the
frequency used for phase accumulation without adding a separate phase
discontinuity.

### Temporary secondary oscillation

Add a second oscillation only in the half-open interval
`4800 <= n < 6000`:

`S2[n] = 0.6 * sin(2*pi*0.045*(n - 4800))` inside the interval,
and `S2[n] = 0` outside it.

The primary oscillation continues unchanged beneath the secondary component.

### Spikes

Add exactly three Gaussian pulses. For each `(center, amplitude, width)`,
use:

`P[n] = amplitude * exp(-0.5 * ((n - center) / width)**2)`

| Center | Signed amplitude | Width in samples |
|---:|---:|---:|
| `800` | `+1.5` | `3.0` |
| `8000` | `-2.5` | `2.0` |
| `9200` | `+1.0` | `40.0` |

The centers are separated from the phase jump, frequency jump, and secondary
interval boundaries. These pulses are localized amplitude disturbances, not
additional sustained oscillations.

### Clean and measured signals

Let `S[n]` be the sum of the primary oscillation, secondary oscillation, and
three pulses. Generate reproducible Gaussian measurement noise and form:

`noise = np.random.default_rng(12345).standard_normal(N)`

`X[n] = S[n] + 0.25 * noise[n]`

Rebuilding the same scenario must reproduce the same noise and measured
signal. Do not smooth, filter, denoise, or reconstruct the signal.

## 3. CWT

Use PyWavelets CWT on the full measured signal `X[n]`, with fixed wavelet
`cmor1.5-1.0`, sampling period `1.0`, and method `fft`.

Use 192 logarithmically spaced normalized-frequency rows:

`frequency_grid = np.geomspace(0.0025, 0.1, 192)`

Derive scales with `pywt.frequency2scale` and displayed frequencies with
`pywt.scale2frequency`. Display the magnitude of the coefficients against
normalized frequency, not raw scale. Do not select, compare, or tune
wavelets for this scenario.

## 4. Controls

Present three `ipywidgets` checkboxes side by side, in this order:

| Control | Initial checked state | Effect |
|---|---|---|
| `Reveal ground truth` | `False` | Show or hide all true-frequency lines and event markers on both plots. |
| `Show clean signal S[n]` | `False` | Show or hide the clean combined signal independently of the reveal setting. |
| `Show truth legend` | `True` | Permit the CWT ground-truth legend to appear when ground truth is revealed. |

The truth legend is visible **only** when both `Reveal ground truth` and
`Show truth legend` are checked. Unchecking either one hides the legend.
Hiding and revealing the ground truth must retain the user's legend-checkbox
selection. Changing the legend checkbox must not change the visibility of the
ground-truth lines or markers.

Initially the ground-truth lines, event markers, clean signal, and truth
legend are hidden, even though the legend checkbox is checked. The clean
signal can be shown without revealing the event markers or frequency lines.
The controls change visibility and redraw the figure; they do not regenerate
the signal or recalculate the CWT.

## 5. Figure and plots

Use `%matplotlib widget` and two vertically aligned plots with a shared
sample-index axis and constrained layout.

* Use fixed `figsize=(8, 4)` and put the interactive toolbar on the right.
* Initially display sample indices `0` through `10000`.
* Zoom and pan must be available, with both plots horizontally aligned.

### Measured signal

* Plot `X[n]` in `tab:blue`, line width `1.0`, titled `Measured signal`.
* Label the vertical axis `X[n]` and use vertical limits `-4.5` to `4.5`.
* Show a grid with alpha `0.25`.
* Provide the initially hidden clean `S[n]` trace in `tab:orange`, line width
  `1.2`, alpha `0.8`, controlled by `Show clean signal S[n]`.
* Do not display a signal-plot legend.

### CWT magnitude

* Show the CWT coefficient magnitude as a rasterized `viridis` heatmap with
  nearest-neighbor shading.
* Label the horizontal axis `Sample index n`, the vertical axis `CWT Freq`,
  and the plot `CWT magnitude of X[n]`.
* Initially show the full calculated frequency range, `0.0025` to `0.1`
  cycles/sample.
* Label the colorbar `|CWT coefficients|`.
* Set the heatmap color limits to `0` and the maximum magnitude over the
  complete CWT array. Zooming, panning, and toggling controls do not
  recompute the normalization or the CWT.

This notebook does not provide visible-frequency sliders or visible-area
color normalization.

## 6. Ground-truth overlays

The `Reveal ground truth` checkbox shows or hides all of the following
construction-truth overlays together. They are not estimates from the CWT.

### Frequency trajectories on the CWT plot

* Draw the complete primary frequency history as a red dashed line, width
  `1.0`.
* Draw the secondary frequency as an orange dashed line, width `1.0`, only
  for `4800 <= n < 6000`.

### Event markers on both plots

Draw dotted vertical markers with line width `1.0` and alpha `0.8` at:

| Event | Sample index | Color |
|---|---:|---|
| Phase jump | `1500` | `magenta` |
| Frequency jump | `6500` | `tab:cyan` |
| Secondary start and end | `4800`, `6000` | `orange` |
| Spike centers | `800`, `8000`, `9200` | `tab:green` |

### Truth legend

On the CWT plot, provide an upper-right legend with font size `8` and
frame alpha `1`. It must distinguish `True primary f[n]`, `True second f2`,
`Phase jump`, `Frequency jump`, `Second start/end`, and `Spike` using their
corresponding line styles and colors. Its visibility follows the two-checkbox
rule in Section 4.

## 7. Educational progression

Keep the introduction concise and ask the learner to inspect the waveform
and CWT before revealing the ground truth.

Provide a Markdown section titled **Your interpretation** that asks the
learner to record observations about:

1. where the primary frequency appears stable;
2. where it drifts;
3. whether an abrupt frequency change is present;
4. whether an event does not permanently change frequency;
5. whether another frequency appears temporarily;
6. where strongly localized events are visible;
7. which observations are clear in the waveform;
8. which observations become clear only in the CWT;
9. which CWT features remain uncertain; and
10. what story the measured system might suggest.

Provide a **Reveal and compare** section that instructs the learner to
record an initial interpretation, reveal the ground truth, compare suspected
events with the known construction, and consider correct interpretations,
missed events, overinterpretation, and transform-related spreading. Mention
the truth-legend checkbox.

Do not treat every bright feature as an independent physical oscillation.
Distinguish the known primary history, phase jump, temporary second tone,
three spikes, noise, and spreading caused by finite time-frequency
localization. Do not supply automatic answers or a score.

## 8. Non-goals

Do not introduce a new signal abnormality, amplitude modulation as a new
topic, dropouts, missing data, more secondary oscillations, wavelet
comparison or tuning, DWT, an FFT comparison, ridge extraction,
algorithmic frequency estimation, automatic event detection or classification,
scoring, denoising, separated-signal reconstruction, or inferred physical
causes. Do not proceed to another notebook.

Do not add signal-parameter controls, visible-frequency sliders,
visible-area color normalization, or unrelated visualization features as
part of reproducing this accepted notebook.

## 9. Validation

Run the notebook from beginning to end and verify:

* all cells execute without error, and the controls, two plots, and colorbar
  appear;
* the record contains 10,000 samples and the primary frequency uses the
  specified constant, drift, constant, and post-jump intervals;
* phase uses the stated cumulative-frequency convention, the phase jump
  occurs at `1500`, and the frequency jump adds no independent phase jump;
* the secondary component is present only in `[4800, 6000)`, and the
  primary oscillation continues through that interval;
* exactly three pulses use the specified centers, signed amplitudes, and
  widths, and the noise and measured signal are reproducible;
* the CWT uses the fixed wavelet, full measured record, FFT method, and
  specified frequency grid;
* ground-truth trajectories and markers are initially hidden, and the
  reveal control shows and hides each at the correct location;
* the primary trajectory matches the constructed frequency and the
  secondary trajectory is restricted to its active interval;
* the clean-signal checkbox independently controls the clean trace;
* all four combinations of reveal and truth-legend checkbox states obey the
  visibility rule, including retention of the legend selection when reveal is
  switched off and back on;
* toggling controls leaves the signal, CWT, plot limits, and color
  normalization unchanged;
* the heatmap and colorbar use the full-array limits from `0` to the global
  maximum, including after zooming or panning;
* the figure uses the specified size, axis labels, initial limits,
  colormap, and right-side toolbar; and
* the shared horizontal axis keeps the plots aligned during zoom and pan.

Manually verify toolbar placement and mouse-driven zoom and pan in the VS
Code notebook.
