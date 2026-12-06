# HCMD in WaveletIntro

## Purpose

The `Physics/` directory is the scientific and educational product of WaveletIntro. This `HCMD/` directory documents **how that product was developed**.

The eight wavelet notebooks were not requested from an AI coding agent as one large project. They were developed one accepted experiment at a time. Each step began with human scientific intent, was clarified through discussion, converted into a bounded Structured Task Specification (STS), implemented by GitHub Copilot, run and observed, and accepted by the human before the next step was defined.

This directory preserves that development process as a practical example of **Human-Controlled Model Development (HCMD)**.

## What HCMD means here

HCMD uses AI as a development collaborator while keeping the human responsible for:

- project purpose and meaning;
- scientific judgment;
- scope and boundaries;
- acceptance or rejection of results;
- the decision to proceed to the next step.

AI can assist with understanding, specification, implementation, explanation, and review. It does not acquire authority over the project's meaning simply because it can generate code.

HCMD in WaveletIntro is not presented as a rejection of other specification-driven or AI-assisted development methods. It is a deliberately human-controlled way of applying the basic idea that implementation becomes more dependable when the coding agent receives sufficiently clear intent, constraints, and acceptance conditions.

## The problem HCMD is intended to reduce

A coding AI can be asked to do two difficult things at the same time:

1. infer what the human actually means; and
2. modify the software accordingly.

If important meaning is missing, an intelligent coding agent must somehow deal with the gaps. It may make reasonable assumptions, propose additional features, choose among alternatives, or otherwise exercise creativity. Those choices may be technically good and still not represent what the human intended.

Therefore, the central concern is not AI creativity itself.

> **Creativity is not the problem. Unresolved meaning is the problem.**

WaveletIntro follows a different division of work:

> **Do not ask the coding AI to discover the user's meaning while it is modifying the software.**

First establish enough shared meaning to define the next task. Then give the coding AI freedom to implement that accepted task without also requiring it to decide what the task was supposed to mean.

## Copilot Duo

WaveletIntro informally calls its two-AI working arrangement **Copilot Duo**.

The two Copilots have deliberately different roles.

### Conversational Copilot: meaning to specification

The human first explains the project goal and the scientific situation in ordinary language.

Conversational Copilot helps to:

- explore and clarify the intended meaning;
- expose ambiguities or unresolved choices;
- incorporate human corrections;
- preserve already accepted constraints;
- identify one useful next increment;
- convert the accepted meaning into a detailed STS.

The human then reviews the STS. An STS is not authoritative merely because AI produced it. It becomes the task specification only after the human accepts it.

### GitHub Copilot: specification to implementation

The accepted STS is then given to GitHub Copilot in the development environment.

At this stage, GitHub Copilot should not need to invent the scientific purpose or decide which experiment the project ought to perform. Those questions have already been addressed.

The STS deliberately constrains **what** is to be implemented while leaving appropriate implementation freedom over **how** to implement it.

The result is then executed and inspected. Successful execution alone is not acceptance. For these notebooks, the human must also judge whether the scientific result actually addresses the intended question.

## Why the STSs are deliberately long and precise

Some STSs in this project may look unusually detailed for a small coding increment. That is intentional.

A detailed STS can state:

- the exact goal of the increment;
- behavior that must be preserved;
- parameters that may vary;
- quantities that must remain fixed;
- scientific constraints;
- explicit non-goals;
- validation requirements;
- the boundary at which implementation must stop.

Writing such a specification manually for every small step could be burdensome. Copilot Duo changes that economics: **AI itself helps create the detailed specification**.

The human contributes the harder and more valuable material: purpose, meaning, observations, corrections, constraints, and judgment. Conversational Copilot turns that accepted material into an explicit STS. The human reviews it. GitHub Copilot then receives a task whose unresolved meaning has been reduced as much as practical.

The detailed specification is therefore not additional bureaucracy imposed on the human. It is an AI-generated engineering artifact under human control.

## The HCMD loop used in WaveletIntro

The working cycle is:

1. **Establish project meaning.** The human explains the scientific goal to conversational Copilot.
2. **Confirm understanding.** Discussion continues until the human judges that the relevant meaning is sufficiently understood.
3. **Choose one next increment.** Do not ask for the whole imagined destination when one trustworthy next step is enough.
4. **Create the STS.** Conversational Copilot converts the accepted meaning into a detailed, bounded task specification.
5. **Human review of the STS.** Correct or reject anything that does not express the intended task.
6. **Implement.** Give the accepted STS to GitHub Copilot.
7. **Run the actual artifact.** Compilation or execution success is necessary but may not be sufficient.
8. **Observe and judge.** The human examines the scientific or functional result.
9. **Review together.** Human and conversational Copilot discuss what worked, what was surprising, and what was learned.
10. **Human acceptance checkpoint.** Accept, correct, or reject the increment.
11. **Only then define the next step.** Repeat the cycle using what has actually been learned.

The essential rule is:

> **Do not generate the next STS until the current implementation has been run, observed, and accepted.**

## WaveletIntro as a concrete example

The Physics notebooks accumulated reality one controlled step at a time:

1. `Wavelet01_SimpleOscillation.ipynb` — establish the ideal reference.
2. `Wavelet02_Noise.ipynb` — add measurement noise.
3. `Wavelet03_FrequencyDrift.ipynb` — add smooth frequency drift.
4. `Wavelet04_FrequencyJump.ipynb` — study an abrupt frequency change while preserving phase continuity.
5. `Wavelet05_PhaseJump.ipynb` — change phase while keeping frequency constant.
6. `Wavelet06_TemporarySecondFrequency.ipynb` — introduce a temporary second oscillation.
7. `Wavelet07_Spike.ipynb` — introduce a localized amplitude disturbance.
8. `Wavelet08_Reality.ipynb` — combine the learned phenomena and diagnose the signal before revealing ground truth.

This sequence could have been requested from a coding AI all at once. It deliberately was not.

Each completed notebook changed the humans' practical understanding of CWT before the next STS was written. Some results exceeded expectation, particularly the phase-jump, temporary-second-frequency, and spike experiments. Those observations became part of the context from which later tasks were defined.

Thus the sequence records not only incremental implementation but **incremental human learning**.

## Historical record preserved here

The HCMD record now preserves three artifacts for each notebook:

1. **The exact STS received by GitHub Copilot** — what the coding AI was asked to implement.
2. **GitHub Copilot's implementation record** — what it actually implemented, including significant choices, validation, and any deviations.
3. **The executable notebook in `../Physics/`** — the actual result that the human ran and judged.

The original STSs should be preserved rather than retrospectively rewritten to make the history appear cleaner.

Implementation reports should likewise distinguish recorded actions from retrospective explanation. They should not invent reasoning, validation, or work that did not occur.

### Historical chronology

The eight notebooks were implemented before the current directory structure was created. After the notebook sequence was complete, WaveletIntro was reorganized into `Physics/` and `HCMD/` so the scientific product and the development-process record could be presented separately. The STS and Implementation records preserve that chronology rather than implying that the present folder structure existed during implementation.

The implementation reports were manually recovered from the original GitHub Copilot conversations. Formatting damage may be repaired where the intended meaning is unambiguous, but the substantive historical reports should not be retrospectively rewritten.

## The lesson

WaveletIntro is not intended to demonstrate that AI can generate Python notebooks. That would be a much weaker result.

Its secondary purpose is to demonstrate a disciplined collaboration pattern:

> **Human meaning → AI-assisted specification → human acceptance → AI implementation → execution → human observation and judgment → next bounded step.**

The coding AI does not have to be less capable or less creative. It is given a better-defined responsibility.

The human does not have to write exhaustive specifications alone. AI helps transform human meaning into the precision required by another AI.

That is the role of Copilot Duo inside HCMD.
