# Wavelet Notebook 02 — Implementation Record

## Provenance

- Specification: `../STS/Wavelet02_STS.md`
- Resulting notebook: `../../Physics/Wavelet02_Noise.ipynb`
- Source: GitHub Copilot's response immediately after implementing the original STS, manually recovered from the original chat.
- Historical context: Implementation occurred before the project was reorganized into separate `Physics/` and `HCMD/` directories.
- Editing policy: Presentation was lightly normalized for Markdown. No new implementation claims or validation results were added.

## GitHub Copilot response after implementation

Created `Wavelet02_Noise.ipynb`, preserving Notebook 01's design. `Wavelet01_SimpleOscillation.ipynb` was untouched.

### What's new over Notebook 01

- `X[n] = S[n] + ε[n]`, with a **Noise amp** slider. Default: `0.3`, clearly visible without obscuring the signal.
- One fixed-seed unit-variance noise pattern (`seed = 12345`), scaled only by the slider. Changing any parameter never produces a new random realization.
- **Overlay clean signal `S[n]`** checkbox; the measured signal remains visually primary.
- Same `cmor1.5-1.0` CWT, normalized-frequency axis, linked zoom/pan, and release-only slider updates.

### Validation (`env312` kernel)

- Full notebook executed start-to-end with the widget backend; no cell errors.
- Zero noise reproduces Notebook 01: ridge at `0.00985` for `f = 0.01`.
- Noise `0.8` visibly alters `X[n]` with deviations greater than `2.0` and raises the CWT background from `0.016` to `0.41`, while the ridge remains at the signal frequency.
- Determinism confirmed: repeated settings yield bit-identical signal and CWT arrays; other sliders preserve the exact same noise realization.
- All four sliders, overlay toggle, fixed color scale, and preserved zoom limits across updates were verified.
- One bug was caught and fixed during validation: the update callback originally computed the CWT but did not push it to the scalogram because `set_array` was missing. Numeric checks flagged the blank scalogram.
- Zoom/pan use the same `ipympl` toolbar as Notebook 01, already verified manually.

Stopped per the specification. No further signal complications were added.
