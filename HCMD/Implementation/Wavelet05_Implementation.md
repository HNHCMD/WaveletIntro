# Wavelet Notebook 05 — Implementation Record

## Provenance

- Specification: `../STS/Wavelet05_STS.md`
- Resulting notebook: `../../Physics/Wavelet05_PhaseJump.ipynb`
- Source: GitHub Copilot's response immediately after implementing the original STS, manually recovered from the original chat.
- Historical context: Implementation occurred before the project was reorganized into separate `Physics/` and `HCMD/` directories.
- Editing policy: Presentation and duplicated math rendering were repaired where the meaning was unambiguous. No new claims were added.

## GitHub Copilot response after implementation

### What's new over Notebook 04

- Frequency is exactly constant. The only event is a phase step `Δφ` added for `n ≥ n_jump`.
- **Jump (deg)** slider: `0–360°` in `15°` steps. `0°`, `45°`, `90°`, `180°`, `270°`, and `360°` land exactly. Values are converted to radians internally.
- Default is `0°`, so the learner starts from the reference case.
- Jump-location slider and subtle dotted markers on both plots, as in Notebook 04.
- No frequency overlay, per specification. True frequency is constant; the marker is the ground truth.
- Clean-signal overlay retained.
- Same fixed-seed noise, `cmor1.5-1.0` CWT, linked zoom/pan, and full-record initial view for the zoom experiment.

### Validation (`env312` kernel)

- Full notebook executed start-to-end with the widget backend; no cell errors.
- `0°` reproduces the closed-form constant sinusoid exactly; no event occurs at the marker.
- For `90°`, `180°`, and `270°`, exactly one phase increment deviates, by precisely `Δφ`, and the CWT ridge is bit-identical before and after the jump. Frequency is therefore constant.
- At `180°`, samples before the jump are untouched and the sign flips exactly afterward. The CWT disturbance is sharply localized at the marker: maximum change `4.77` near `n = 5000`, versus approximately zero elsewhere.
- `360°`: signal and CWT are identical to the `0°` reference. The control experiment demonstrates itself, and the notebook text does not reveal the answer beforehand.
- Moving the jump to `n = 2000` relocates the event, CWT signature, and both markers.
- Noise `0.8` is bit-reproducible.
- Carrier-frequency changes keep the ridge equal across the jump.
- All sliders, overlay toggle, fixed color scale, and preserved zoom limits were verified.

Stopped per the specification. The secondary-frequency experiment was left for Notebook 06.
