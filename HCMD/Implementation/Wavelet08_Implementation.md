# Wavelet Notebook 08 — Implementation Record

## Provenance

- Specification: `../STS/Wavelet08_STS.md`
- Resulting notebook: `../../Physics/Wavelet08_Reality.ipynb`
- Source: GitHub Copilot's response immediately after implementing the original STS, manually recovered from the original chat.
- Historical context: Implementation occurred before the project was reorganized into separate `Physics/` and `HCMD/` directories.
- Editing policy: Presentation and duplicated math rendering were repaired where the meaning was unambiguous. No new claims were added.

## GitHub Copilot response after implementation

### Fixed scenario

All parameters were placed in one labeled configuration cell.

- Samples `0–2500`: Region A, stable `f = 0.010`.
- Sample `800`: Spike 1, narrow, `+1.5`, `w = 3`.
- Sample `1500`: Phase jump `+120°`, frequency untouched.
- Samples `2500–4500`: Region B, linear drift `0.010 → 0.020`.
- Samples `4500–6500`: Region C, stable `f = 0.020`.
- Samples `4800–6000`: Temporary second tone, `f₂ = 0.045`, `A₂ = 0.6`.
- Sample `6500`: Abrupt frequency jump to `0.035`, phase-continuous.
- Sample `8000`: Spike 2, narrow, `-2.5`, `w = 2`.
- Sample `9200`: Spike 3, wider, `+1.0`, `w = 40`.
- Noise amplitude `0.25`, seed `12345`.

Events are well separated and away from boundaries.

### Design per specification

- Construction uses small, visible functions: `build_primary_frequency`, `build_primary_phase`, `build_secondary_component`, `build_spikes`, `build_measured_signal`, and `compute_cwt`.
- No classes, hidden state, or scattered constants.
- CWT is computed once.
- Two controls, **Reveal ground truth** and **Show clean signal**, both default off and only toggle artist visibility, making interaction immediate.
- Reveal displays:
  - true `f[n]` trajectory as red dashed line;
  - `f₂` only during its interval as orange dashed line;
  - restrained event markers on both plots: magenta for phase jump, cyan for frequency jump, orange for second-tone boundaries, and green for spikes;
  - compact legend.
- Added **Your interpretation** worksheet with ten questions and a **Reveal and compare** section; tone is observational, with no scoring or automatic detection.

### Validation (`env312` kernel)

- Executed start-to-end; no cell errors.
- Frequency history is exact: drift continuous with steps smaller than `10⁻⁵`; exactly one abrupt change at `6500`, magnitude `+0.015`.
- Exactly one phase step, `120.000°` at `n = 1500`.
- Phase increment at the frequency jump is exactly `2π f`; phase and frequency discontinuity requirements were met independently.
- Second tone and three spikes match configuration to machine precision.
- Second tone is zero outside `[4800, 6000)`.
- Noise is deterministic; rebuild is bit-identical.
- Initial display hides every ground-truth artist and the legend.
- Reveal shows all truth information, with markers exactly at `{800, 1500, 4800, 6000, 6500, 8000, 9200}` on both axes; hide-again works.
- CWT reads the story: ridges `0.0099`, `0.0197`, and `0.0346` in Regions A, C, and E; a rising ridge through Region B; `f₂` band only in its interval, `1.36` inside versus `0.15` outside.
- Shared x-axes remain linked and zoom survives toggling.

Per the completion boundary, GitHub Copilot stopped without creating Notebook 09. It reported the eight-notebook sequence complete and ready for review as a practical diagnostic view for BPM-style oscillatory data.
