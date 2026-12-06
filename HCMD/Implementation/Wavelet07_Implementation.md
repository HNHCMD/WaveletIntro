# Wavelet Notebook 07 — Implementation Record

## Provenance

- Specification: `../STS/Wavelet07_STS.md`
- Resulting notebook: `../../Physics/Wavelet07_Spike.ipynb`
- Source: GitHub Copilot's response immediately after implementing the original STS, manually recovered from the original chat.
- Historical context: Implementation occurred before the project was reorganized into separate `Physics/` and `HCMD/` directories.
- Editing policy: Presentation and duplicated math rendering were repaired where the meaning was unambiguous. No new claims were added.

## GitHub Copilot response after implementation

### What's new over Notebook 06

- Constant-frequency background `S₀` plus one additive Gaussian pulse:

  `P[n] = A_spike exp[-(1/2)((n - n_spike)/w)^2]`

  It is presented as a convenient controlled disturbance, not as anything wavelet-theoretic.
- Independent controls for **Spike amp** (`0–4`), **Spike n** position, and logarithmic width (`1` to approximately `316` samples), allowing a smooth sweep from near-instantaneous to short-but-finite disturbances.
- Subtle dotted markers at `n_spike` on both plots.
- Signal y-range extended from `-5` to `+7` so a tall spike is not clipped.
- CWT deliberately unchanged: same `cmor1.5-1.0` and same frequency grid.
- Notebook Markdown explicitly permits the honest conclusion that the waveform may tell more than the CWT.

### Validation (`env312` kernel)

- Full notebook executed start-to-end with the widget backend; no cell errors.
- Spike amplitude `0` reproduces the closed-form reference, ridge `0.0099`.
- Exactly one spike: residual `X - S₀` equals the Gaussian pulse to machine precision and is zero beyond `±200` samples.
- Background sinusoid is unchanged for every spike setting.
- CWT signature is sharply localized: change `1.32` near the marker versus `1.4 × 10⁻⁵` far away. The far-field residue is the physical tail of the largest-scale wavelets, not an error.
- Width control verified: footprint `7` samples at `w = 1`, versus `607` samples at `w = 100`, with distinct CWT responses.
- Amplitude scales the disturbance linearly.
- Relocation to `n = 2000` moves the signature and markers.
- Noise `0.8` is bit-reproducible.
- All seven sliders, overlay toggle, fixed color scale, and preserved zoom limits were verified.

Stopped per the specification. The combined-realities notebook was left for the next task.
