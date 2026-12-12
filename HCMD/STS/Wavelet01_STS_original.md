# STS: Wavelet Notebook 01, Simple Oscillation

## Goal

Create a Jupyter Python notebook that demonstrates the Continuous Wavelet
Transform (CWT) of a single, perfectly clean sinusoidal signal.

The educational purpose is **not to teach wavelet theory**. It is to let the
user interactively change a simple known signal and learn how to interpret the
corresponding 2-D CWT plot.


## 1. Notebook

Create:

`Wavelet01_SimpleOscillation.ipynb`

The notebook must run in VS Code using a Python Jupyter kernel.


## 2. Signal

Generate a single sinusoidal signal with:

* `N = 10000`
* sample index `n = 0 ... N-1`
* adjustable amplitude `A`
* adjustable normalized frequency `f`, expressed as cycles/sample
* adjustable phase `phi`

Choose reasonable initial values so that multiple oscillations are clearly
visible.

Do not add any noise or other signal components.


## 3. Interactive controls

Use `ipywidgets`.

Provide controls for:

* Amplitude
* Frequency
* Phase
* Minimum visible CWT frequency
* Maximum visible CWT frequency

Changing Amplitude, Frequency, or Phase must regenerate both the signal and its
CWT visualization.

Prefer controls that do not cause unnecessarily expensive continuous CWT
recalculation while a slider is being dragged.


### 3.1 CWT visible frequency range

The Minimum visible CWT frequency and Maximum visible CWT frequency sliders
control the visible normalized-frequency range of the CWT Magnitude heatmap.

These sliders control only the displayed y-axis range of the CWT Magnitude
heatmap.

Changing either slider must:

* update the visible normalized-frequency range of the CWT Magnitude heatmap;
* preserve a valid range in which the minimum frequency is less than the
  maximum frequency;
* update the CWT color normalization and colorbar using the coefficient
  magnitudes within the newly visible two-dimensional CWT area.

Changing these sliders must **not recalculate the CWT**.

The two sliders are visualization controls only.

Use sensible slider bounds consistent with the frequency range represented by
the existing CWT calculation.


## 4. CWT

Use PyWavelets CWT.

For this notebook, use this wavelet:

`cmor1.5-1.0`

Treat this as a **fixed implementation choice**, not something for the user to
select or compare.

Choose a suitable frequency range and resolution for clearly displaying the
selected sinusoidal frequency.

Display physical normalized frequency on the vertical axis, not raw wavelet
scale.


## 5. Visualization

Display two vertically aligned plots using:

`figsize=(7, 4)`

Treat this as a fixed presentation choice, not an adjustable user parameter.


### Top plot: Original signal

* horizontal axis: sample index `n`
* vertical axis: `X[n]`


### Bottom plot: CWT Magnitude heatmap

* horizontal axis: the same sample index `n`
* vertical axis: normalized frequency
* y-axis label: `Freq`
* color: magnitude of the CWT coefficients

Use:

`Freq`

as the y-axis label instead of:

`Normalized frequency (cycles/sample)`

This is a fixed presentation choice to keep the label compact within the
reduced figure height.

The two plots should make it easy to visually associate locations in the
original signal with locations in the CWT.

Use interactive Matplotlib support so the plots can be zoomed and panned in
the VS Code notebook.


### 5.1 CWT color normalization

The CWT color normalization and its colorbar must represent the range of CWT
coefficient magnitudes within the **currently visible two-dimensional area of
the CWT Magnitude heatmap**.

Determine the visible area from both:

* the currently visible sample-index range on the horizontal axis; and
* the currently visible normalized-frequency range on the vertical axis.

For the CWT coefficients contained within that visible two-dimensional region:

* determine the minimum magnitude;
* determine the maximum magnitude;
* use those values as the color normalization limits; and
* update the colorbar to represent those limits.

Therefore, the displayed color range must correspond to:

`(minimum visible CWT magnitude, maximum visible CWT magnitude)`

rather than the minimum and maximum over the complete CWT coefficient array.


### 5.2 Zoom and pan behavior

When interactive Matplotlib zooming or panning changes the visible sample-index
range, frequency range, or both, update the CWT color normalization and
colorbar to correspond to the new visible two-dimensional area.

Zooming or panning must **not recalculate the CWT**.

Only the visualization normalization and colorbar should be updated as a
consequence of changing the visible plot area.


### 5.3 Interaction with signal controls

When Amplitude, Frequency, or Phase changes and causes the signal and CWT to be
recalculated, preserve the existing notebook behavior.

After the CWT plot is regenerated, its color normalization must again
correspond to the currently visible CWT area.


### 5.4 Interaction with CWT frequency-range controls

When Minimum visible CWT frequency or Maximum visible CWT frequency changes,
update the CWT Magnitude heatmap y-axis limits.

The resulting visible frequency range must also be used when determining the
visible-area CWT color normalization.

Changing either of these controls must **not recalculate the CWT**.


### 5.5 Numerical robustness

If the visible CWT region is empty, or if its coefficient magnitudes do not
provide a meaningful distinct minimum and maximum, handle the condition safely
without producing an error or invalid color normalization.

Do not introduce additional scientific interpretation or visualization
features to handle such cases.


## 6. Educational emphasis

Keep explanatory text short.

The notebook should encourage the user to:

1. change frequency and observe the original waveform and CWT;
2. change amplitude and observe the effect;
3. change phase and observe the effect;
4. adjust the visible CWT frequency range;
5. zoom into interesting regions;
6. form observations from the plots.

Do not provide an extensive theoretical explanation of CWT.


## 7. Explicit non-goals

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
* add selectable colormaps;
* introduce logarithmic color scaling;
* introduce percentile clipping or other contrast enhancement;
* normalize individual frequencies independently;
* add user controls for color normalization;
* change the CWT calculation merely because the visible frequency range
  changes;
* add unrelated features.

Those belong to later notebooks or are outside the purpose of this notebook.


## 8. Validation

Run the notebook from beginning to end and verify:


### Existing behavior

* all cells execute without error;
* the original sinusoidal signal appears;
* the CWT Magnitude heatmap appears;
* the dominant CWT structure corresponds to the selected signal frequency;
* Amplitude, Frequency, and Phase controls work;
* both plots update appropriately;
* plot zoom and pan work.


### Figure presentation

Verify that:

* the figure uses `figsize=(7, 4)`;
* the CWT Magnitude heatmap y-axis label is `Freq`.


### Adjustable CWT frequency range

Verify that:

* two sliders control the minimum and maximum visible normalized frequency;
* the CWT Magnitude heatmap y-axis follows the selected range;
* the minimum frequency cannot produce an invalid range relative to the
  maximum frequency;
* the maximum frequency cannot produce an invalid range relative to the
  minimum frequency;
* changing either frequency-range slider updates the visible-area color
  normalization and colorbar appropriately;
* changing either frequency-range slider does not recalculate the CWT;
* the existing Amplitude, Frequency, and Phase controls continue to work.


### Visible-area color normalization

Verify that:

* the initial CWT colorbar corresponds to the coefficient magnitudes in the
  initially visible CWT area;
* changing the visible sample-index range updates the color normalization using
  the new visible area;
* changing the visible frequency range updates the color normalization using
  the new visible area;
* changing both ranges uses the coefficient magnitudes within their
  two-dimensional intersection;
* panning updates the color normalization appropriately;
* the colorbar updates to show the current normalization range;
* zooming or panning does not cause the CWT itself to be recalculated;
* changing Amplitude, Frequency, or Phase still recalculates and displays the
  signal and CWT correctly;
* after such recalculation, color normalization again corresponds to the
  visible CWT area;
* no error or invalid color normalization occurs for unusual visible ranges.

Report what was actually tested and identify anything that still requires
manual verification.

Do not proceed to a more complicated signal after completing this notebook.
