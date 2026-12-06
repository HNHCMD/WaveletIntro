# Wavelet Notebook 03 — Implementation Record

## Provenance

- Specification: `../STS/Wavelet03_STS.md`
- Resulting notebook: `../../Physics/Wavelet03_FrequencyDrift.ipynb`
- Source: GitHub Copilot's response immediately after implementing the original STS, manually recovered from the original chat.
- Historical context: Implementation occurred before the project was reorganized into separate `Physics/` and `HCMD/` directories.
- Editing policy: Presentation and duplicated math rendering were repaired where the meaning was unambiguous. No new claims were added.

## GitHub Copilot response after implementation

### What's new over Notebook 02

- Linear frequency drift: `f[n]` goes from **Start freq** to **End freq** across the record.
- Phase is built as `φ₀ + 2π Σ f[k]`, continuous by construction, with `S[n] = A sin(φ[n])`.
- Same fixed-seed noise pattern (`seed = 12345`), scaled by the **Noise amp** slider.
- New **Show true frequency** checkbox, default off. It overlays the exact generating `f[n]` on the scalogram as a thin red dashed line. This is ground truth, not an estimate.
- Same `cmor1.5-1.0` CWT, normalized-frequency axis, clean-signal overlay, linked zoom/pan, and release-only slider updates.

### Validation (`env312` kernel)

- Full notebook executed start-to-end with the widget backend; no cell errors.
- Phase continuity: increments are exactly `2π f[n]`, all positive and bounded.
- Increasing drift `0.01 → 0.03`: ridge tracks local instantaneous frequency, from `0.0117` at local `f = 0.0120` to `0.0274` at local `f = 0.0280`.
- Equal start/end frequencies reproduce the constant-frequency case exactly, verified against the closed-form sinusoid; ridge `0.0099` for `f = 0.01`.
- Decreasing drift `0.04 → 0.008`: ridge falls from `0.0359` to `0.0111`.
- Noise `0.8`: identical drift structure remains visible; repeated settings give bit-identical arrays; other sliders preserve the exact noise realization.
- Overlay line matches the generating `f[n]` to machine precision, defaults off, and toggles correctly.
- All five sliders, both checkboxes, fixed color scale, and preserved zoom limits were verified.

A note from the first validation pass: the ridge near the record start read about `0.0117` rather than `0.010`. This was correct because by samples `500–1500`, instantaneous frequency had already drifted to about `0.012`. The CWT follows local frequency, which is the intended lesson.

Stopped per the specification. Frequency jumps were left for the next notebook.
