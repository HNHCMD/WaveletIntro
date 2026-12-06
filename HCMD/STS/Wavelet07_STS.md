## STS: Wavelet Notebook 07, Spikes

**Goal**

Create a seventh Jupyter Python notebook extending the educational sequence established by Notebooks 01–06.

The purpose is to observe how the CWT represents an otherwise simple oscillatory signal containing a **single, short-duration amplitude spike**.

This is an exploratory experiment.

Do **not** assume that the CWT will provide a particularly useful representation of the spike. Do not design or tune the analysis to force an impressive result.

The question is simply:

> **What does our existing CWT representation show when a short amplitude-domain disturbance occurs?**

### 1. Notebook

Create:

`Wavelet07_Spike.ipynb`

Do not modify Notebooks 01–06.

Preserve the general design, plotting conventions, interaction style, and CWT configuration used in the previous notebooks.

### 2. Background signal

Use the familiar constant-frequency reference signal:

S0[n]=Asin⁡(2πfn+ϕ)S_0[n] = A\sin(2\pi f n+\phi)S0​[n]=Asin(2πfn+ϕ)
with:

- `N = 10000`
- adjustable amplitude `A`
- adjustable normalized frequency `f`
- adjustable initial phase `phi`
- adjustable noise amplitude
- fixed random seed

Do not introduce frequency drift, frequency jumps, phase jumps, or secondary frequencies.

### 3. Add one spike

Add a single localized disturbance centered at an adjustable sample:

nspiken_{\text{spike}}nspike​
Create:

S[n]=S0[n]+P[n]S[n] = S_0[n] + P[n]S[n]=S0​[n]+P[n]
where P[n]P[n]P[n] is the spike.

Then:

X[n]=S[n]+ϵ[n].X[n]=S[n]+\epsilon[n].X[n]=S[n]+ϵ[n].

### 4. Spike model

The spike must have two independently adjustable properties:

- **Spike amplitude**
- **Spike width**

The width is important because this experiment should allow us to explore the transition from:

> almost instantaneous disturbance

to

> short but finite-duration disturbance.

Use a simple, clearly defined spike shape.

Prefer a **Gaussian-shaped pulse** centered at `n_spike`, because its amplitude and width can be varied smoothly and independently.

Do not present the Gaussian shape as physically special or as part of wavelet theory. It is only a convenient controlled synthetic disturbance.

Make the width control capable of producing a very narrow spike approaching only a few samples in extent.

### 5. Interactive controls

Use `ipywidgets`.

Provide controls for:

- Background amplitude
- Background frequency
- Initial phase
- Noise amplitude
- Spike position
- Spike amplitude
- Spike width

Avoid unnecessary continuous CWT recalculation while sliders are being dragged.

### 6. Essential control experiment

Allow:

Plain Text

Spike amplitude = 0

This must reproduce the ordinary constant-frequency reference case.

The learner should be able to alternate easily between:

**no spike**

and

**spike present**

without changing any other property of the signal.

### 7. CWT

Keep the CWT configuration **unchanged** from the previous notebooks.

Continue using:

Python

cmor1.5-1.0

This is important.

Do not select another wavelet because it might detect spikes better.

Do not tune the wavelet or frequency range specifically to make the spike more visible.

We are asking what our established CWT representation does with this new kind of event.

### 8. Visualization

Continue using the two vertically aligned plots.

#### Top: measured signal X[n]X[n]X[n]

- horizontal axis: sample index `n`
- vertical axis: signal amplitude
- retain the clean-signal comparison convention from previous notebooks if applicable
- mark `n_spike` with a subtle vertical line

The spike must be clearly visible when zooming into its neighborhood.

#### Bottom: CWT scalogram

- horizontal axis: sample index `n`
- vertical axis: normalized frequency
- color: magnitude of CWT coefficients
- mark the same `n_spike` position with a subtle vertical line

Keep both horizontal axes aligned.

Retain interactive Matplotlib zoom and pan.

### 9. Important zoom experiment

The spike may occupy only a tiny fraction of the 10,000-sample record.

Make it convenient to investigate the neighborhood of `n_spike`.

The learner should compare:

> **What happened in the original waveform?**

directly against:

> **What appeared at the same sample location in the CWT?**

Do not automatically extract or classify CWT features.

### 10. Educational experiment

Encourage investigation approximately in this order:

1. Set spike amplitude to zero.
2. Observe the ordinary reference signal and CWT.
3. Introduce a clearly visible spike.
4. Observe the complete 10,000-sample waveform.
5. Examine the CWT without making assumptions about what should appear.
6. Zoom into `n_spike` in both plots.
7. Increase and decrease spike amplitude.
8. Make the spike progressively narrower.
9. Make the spike somewhat wider.
10. Move the spike to another position.
11. Add moderate measurement noise.
12. Determine which observations remain recognizable.

### 11. Primary questions

Center the notebook around:

> **Does a short amplitude spike leave a recognizable signature in the CWT?**

Then:

> **If so, what does that signature look like?**

And particularly:

> **How does its appearance change as the spike becomes narrower or wider?**

Finally:

> **Does the CWT tell us anything useful beyond what is already obvious in the original waveform?**

That last question is important.

A scientifically honest outcome is allowed to be:

> **No, for this phenomenon the ordinary waveform tells us more clearly.**

Do not try to prevent that conclusion.

### 12. Interpretation discipline

Do not call the spike itself a particular frequency.

Do not interpret CWT structure around the spike as a new sustained oscillation unless the synthetic data actually contain one.

Remember that the underlying ground truth contains only:

- one continuous sinusoidal background;
- one localized amplitude disturbance;
- optional random noise.

Any other structure appearing in the CWT must be interpreted in that context.

### 13. Explicit non-goals

Do not:

- introduce multiple spikes yet;
- introduce frequency drift;
- introduce frequency jumps;
- introduce phase jumps;
- introduce secondary frequencies;
- change wavelets;
- compare wavelets;
- tune the wavelet for spike detection;
- introduce DWT;
- automatically detect the spike;
- extract CWT ridges;
- denoise;
- reconstruct the signal;
- classify events.

### 14. Validation

Run the notebook from beginning to end and verify:

- all cells execute without error;
- spike amplitude zero reproduces the reference case;
- exactly one spike is introduced;
- spike position is adjustable;
- spike amplitude is adjustable;
- spike width is adjustable;
- changing spike parameters does not change the underlying sinusoidal frequency or phase behavior;
- random noise remains reproducible;
- CWT updates correctly;
- interactive controls work;
- zoom and pan work;
- original waveform and CWT remain horizontally aligned.

Do not proceed to the combined-realities notebook after completing this notebook.