# WaveletIntro

Learning Continuous Wavelet Transform by observation, and documenting a disciplined AI-assisted development process

Created by Hiroshi Nishimura

## Purpose

WaveletIntro has two related but deliberately separated purposes. The Physics material is for scientists and engineers who want to develop practical intuition for the Continuous Wavelet Transform (CWT) by observing controlled signals. The HCMD material documents how the notebooks were developed incrementally with human judgment, bounded Structured Task Specifications (STSs), and GitHub Copilot implementation.

## Project structure

* `Physics/` — the scientific and educational product
* `HCMD/` — the development-process record and AI-assisted development case study

## Physics: learning CWT by observation

The notebooks begin with a trivial, completely known oscillatory signal and add one element of reality at a time. The emphasis is not on wavelet theory or comparing wavelet families. It is on learning how to interpret the two-dimensional CWT representation while always comparing it with the original signal.

1. 01 — Simple Oscillation: Establish the clean reference case.
2. 02 — Noise: Observe the effect of ordinary measurement noise.
3. 03 — Frequency Drift: Observe a smoothly changing frequency.
4. 04 — Frequency Jump: Observe a sudden frequency change while preserving phase continuity.
5. 05 — Phase Jump: Observe a sudden phase change while frequency remains constant.
6. 06 — Temporary Second Frequency: Observe a second oscillatory component that appears only during a bounded interval.
7. 07 — Spike: Observe the CWT signature of a localized amplitude disturbance.
8. 08 — Reality: Combine the learned phenomena and interpret the signal before revealing ground truth.

A central design rule is: show the measured signal and its CWT together, aligned on the same sample axis. Synthetic ground truth is used to test interpretation rather than to replace it.

## HCMD: the development record

The same notebook sequence also serves as a compact HCMD case study in disciplined AI-assisted development. The scientific direction and acceptance decisions remain human responsibilities. AI assistance is used to clarify and bound each next task and to implement it efficiently.

### The working cycle

1. Human identifies the next scientific question.
2. The question is discussed and reduced to one bounded increment.
3. A self-contained, implementation-neutral original STS is created to express the intended behavior.
4. GitHub Copilot implements the STS in VS Code.
5. The notebook is run and the scientific result is inspected by the human.
6. The implementation may be interactively refined until the result is accepted.
7. The accepted implementation may then be used to recover an updated STS describing the realized behavior.
8. Only after acceptance is the next scientific increment defined.

The original and recovered STSs have different roles. The original STS preserves the human meaning supplied before implementation. A recovered STS describes the behavior realized through the accepted implementation and may therefore contain implementation-dependent details.

This project informally used a “Copilot Duo”: conversational Copilot helped formulate the next bounded STS, and GitHub Copilot implemented it in VS Code. Copilot Duo describes the working arrangement used in this project; HCMD describes the broader development approach being explored.

The HCMD records preserve the original STSs, implementation records, and recovered STSs as distinct artifacts. Implementation records document the historical implementation step rather than attempting to reconstruct the current source code. Detailed policy for STS evolution and preservation is maintained within `HCMD/` and continues to evolve through experience.

## Development principles demonstrated here

* One new scientific phenomenon per notebook until the final combined case.
* Preserve established behavior and visual conventions while adding the next increment.
* Keep scientific direction and acceptance decisions with the human.
* Validate every implemented increment before defining the next one.
* Preserve original specifications and historical implementation records rather than rewriting them to describe later results.
* Keep STSs and implementation records separate from the Physics notebooks so physicists can use the educational material without needing the development history.
* Prefer a small trustworthy next step over asking AI to construct an entire imagined destination.

## Intended audiences

Physicists and engineers. Start in `Physics/`. The sequence is designed to build visual intuition for CWT without requiring a theory-first approach.

AI-assisted software developers. Start in `HCMD/`. The development records show how small, explicit STSs and human checkpoints were used during the implementation workflow.

## Scope

WaveletIntro is an introduction and an experimental learning environment. It is not intended to be a comprehensive treatment of wavelet mathematics, a comparison of wavelet families, or a general-purpose wavelet-analysis library. The initial sequence deliberately keeps one CWT approach stable so attention remains on interpreting signals and their time-frequency structure.

## Status

The initial Physics sequence consists of eight notebooks, ending with `Wavelet08_Reality.ipynb`. Further work should be driven by what is learned from reviewing the completed sequence and, eventually, by the needs of real measured data rather than by an assumption that more notebooks are required.

WaveletIntro — learn by seeing, change one thing at a time, and keep the human in control.
