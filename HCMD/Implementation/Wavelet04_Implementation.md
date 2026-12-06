# Wavelet Notebook 04 — Implementation Record

## Provenance

- Specification: `../STS/Wavelet04_STS.md`
- Resulting notebook: `../../Physics/Wavelet04_FrequencyJump.ipynb`
- Source: GitHub Copilot's response immediately after implementing the original STS, manually recovered from the original chat.
- Historical context: Implementation occurred before the project was reorganized into separate `Physics/` and `HCMD/` directories.
- Editing policy: Presentation and duplicated math rendering were repaired where the meaning was unambiguous. No new claims were added.

## GitHub Copilot response after implementation

### What's new over Notebook 03

- Piecewise-constant frequency: `f₁` before **Jump n**, `f₂` after.
- Phase remains accumulated as `φ₀ + 2π Σ f[k]`, so the oscillation is phase-continuous through the jump. Only frequency changes.
- **Jump n** slider: `500–9500`, default `5000`.
- Subtle dotted vertical markers at `n_jump` on both plots, gray on the signal and white on the scalogram; they move with the slider.
- **Show true frequency** overlays the exact step history, `f₁` then `f₂`, and defaults off.
- Initial view shows the full `0–10000` record so the default jump is visible. The user can zoom near the marker for detail.
- Same fixed-seed noise, `cmor1.5-1.0` CWT, clean-signal overlay, linked zoom/pan, and release-only updates.

### Validation (`env312` kernel)

- Full notebook executed start-to-end with the widget backend; no cell errors.
- Exactly one frequency discontinuity occurs at `n_jump`.
- Phase increments equal `2π f[n]` everywhere with no extra step; continuity was verified through the transition.
- `f1 = f2` reproduces the constant-frequency reference exactly, with closed-form match and ridge `0.0099`.
- Increasing jump `0.01 → 0.03`: ridge `0.0099` before and `0.0296` after.
- Decreasing jump `0.04 → 0.008`: ridge `0.0396 → 0.0078`.
- Moving **Jump n** to `2000` and `8000` relocates the transition and both markers correctly.
- Noise `0.8`: jump structure remains clearly visible; repeated settings give bit-identical arrays.
- Ground-truth overlay matches the generated frequency history exactly and defaults off.
- All six sliders, both checkboxes, markers, fixed color scale, and preserved zoom limits were verified.

Stopped per the specification. The deliberate phase jump was reserved for Notebook 05.
