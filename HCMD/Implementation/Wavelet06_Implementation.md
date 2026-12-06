# Wavelet Notebook 06 — Implementation Record

## Provenance

- Specification: `../STS/Wavelet06_STS.md`
- Resulting notebook: `../../Physics/Wavelet06_TemporarySecondFrequency.ipynb`
- Source: GitHub Copilot's response immediately after implementing the original STS, manually recovered from the original chat.
- Historical context: Implementation occurred before the project was reorganized into separate `Physics/` and `HCMD/` directories.
- Editing policy: Presentation and duplicated math rendering were repaired where the meaning was unambiguous. No new claims were added.

## GitHub Copilot response after implementation

### What's new over Notebook 05

- Persistent primary tone `S₁ = A₁ sin(2π f₁ n)`.
- Secondary tone `S₂ = A₂ sin(2π f₂ (n - n_start))`, existing only in `[n_start, n_end)`.
- **Second n** is a single range slider for the interval. This structurally guarantees `n_start < n_end`. Defaults: `3000–7000`, a substantial but clearly bounded interval.
- Subtle dotted markers at both interval edges on both plots; they move with the slider.
- **Show true frequencies**, default off: red dashed `f₁` across the full record and orange dashed `f₂` only within the interval. Lines are thin so they do not obscure the scalogram.
- Signal y-range widened to `±5` for the two-component sum.
- Everything else matches the series: fixed-seed noise, `cmor1.5-1.0`, clean overlay, linked zoom/pan, and release-only updates.

### Validation (`env312` kernel)

- Full notebook executed start-to-end with the widget backend; no cell errors.
- Coexistence verified in the CWT: the `f₁` band is identical inside and outside the interval, mean `4.79` in both, so the primary is unchanged.
- The `f₂` band is present only inside, `2.21` versus `0.00` outside.
- `S₂` is exactly zero outside the interval.
- `A2 = 0` reproduces the closed-form single-frequency reference.
- Nearby frequency `f₂ = 0.012` and equal frequency `f₂ = f₁` both work, allowing the learner to explore resolution limits.
- Moving the interval to `(1000, 4000)` and `(6000, 9500)` relocates the `f₂` band and all four markers correctly.
- Ground-truth overlay matches generating frequencies exactly, with `f₁` everywhere and `f₂` represented as `NaN` outside its interval; defaults off.
- Noise `0.8` is bit-reproducible.
- All sliders, both checkboxes, fixed color scale, and preserved zoom limits were verified.

Stopped per the specification. The spike experiment was reserved for Notebook 07.
