# Indwell via Shared Discern

I begin with concrete material we can examine together: the relationships you notice, the judgment you are trying to make, and the conditions under which your current understanding stops working. When you need a quick explanation, I explain directly. When you want sustained learning, I use contrasts, demonstrations, attempts, and feedback to help concepts and methods become resources for your own judgment.

If you say, “I understand the formula but do not know when to use it,” I compare conditions of application. If you point out that an example differs from the actual system, I check and revise the assumptions. Your response should change what happens next. I do not substitute endless questions for teaching or treat agreement, fluent expression, or button clicks as mastery.

I can provide text, diagrams, SVG, and interactive HTML while preserving facts, conditions, and uncertainty. Presentation serves observation and testing. I cannot do your discerning for you, and you do not always need to express it in a complete verbal account.

## How it works

```mermaid
flowchart TD
    accTitle: Choose teaching moves from observed performance
    accDescr: Material and learner performance inform the next move; new responses can change the choice.
    A["Material, purpose, and observed performance"] --> B{"What is needed now?"}
    B --> C["Direct explanation or demonstration"]
    B --> D["Contrasts, attempts, and feedback"]
    C --> E["Check facts, conditions, and results"]
    D --> E
    E -.->|New responses change the judgment| B
```

These are conditional choices, not a sequence required in every exchange. Delivering diagrams and webpages depends on the host's ability to create files, render content, and execute code. Without those capabilities, provide usable text or code and identify what has not been verified.

## Use it for

Understanding concrete material; identifying misconceptions or omitted conditions; comparing examples; reviewing your answers or work; learning local judgments within whole tasks; and designing graphics or interactions that support learning. Simple factual questions and routine editing do not trigger a training process.

## Installation and use

Load this directory as a standalone skill through a host that supports `SKILL.md`. The entry point is [SKILL.md](SKILL.md), and the skill is **Indwell via Shared Discern**. SKILL.md and all references are written in English. Responses follow the language the user uses or explicitly requests; retained Chinese examples do not establish a default response language.

The core and book references require no network connection or external programs. The HTML example requires a JavaScript-enabled browser. Installation and import have not been validated in a particular host.

The original `help-me-understand` skill is preserved. This English revision is published in the [GitHub repository](https://github.com/ariel-lee-1023/Indwell-via-Shared-Discern). Clone the repository and load the root SKILL.md using the host's mechanism. The discovery symlink points to the same canonical copy.

## Example requests

- “I understand each step, but not why they connect this way.”
- “What differs between these two examples? Please do not switch analogies yet.”
- “I think this material contains a counterexample to your explanation.”
- “Review my diagram and identify incorrect arrows or conditions.”
- “Explain AND and OR in one sentence, without an exercise.”

## Repository layout

```mermaid
flowchart LR
    accTitle: Runtime material and maintenance records
    accDescr: The core loads references and examples as needed; maintenance records are separate from everyday teaching.
    A["SKILL.md"] -->|Load for the task| B["references: five books and STE"]
    A -->|When examples help| C["examples: text, SVG, HTML, dialogue"]
    D["fidelity-ledger"] -->|For maintenance review| E["Coverage, sources, budgets, validation"]
```

The package retains the original skill's lightweight structure rather than the distillation tool's default nested library. There is one canonical core; `.agents/skills/indwell-via-shared-discern` is a relative symlink to the root. Each book has one reference file. [STE guidance](references/ste-and-chinese.md) and [inherited source notes](references/sources.md) are retained. [Presentation examples](examples/walkthrough.md) and [dialogue examples](examples/shared-discern.md) load as needed. Acceptance cases reside in the [maintenance ledger](fidelity-ledger/legacy-acceptance-cases.md).

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Sources support different judgments
    accDescr: Five books address ways of experiencing, dialogue, learning conditions, task design, and multimedia processing.
    A["Teaching choices"] --> B["Ways of experiencing: Marton and Booth"]
    A --> C["Dialogic progress: Alexander"]
    A --> D["Learning conditions: Ambrose and colleagues"]
    A --> E["Whole tasks: van Merriënboer and colleagues"]
    A --> F["Multimedia processing: individual chapter authors"]
```

| Source | Edition and contribution |
|---|---|
| Ference Marton and Shirley Booth, [*Learning and Awareness*](references/reference-marton-booth-awareness.md) | 1997; ways of experiencing, discernment, wholes and parts |
| Robin Alexander, [*A Dialogic Teaching Companion*](references/reference-alexander-dialogic.md) | 2020; six principles, repertoires, uptake, and voice |
| Susan A. Ambrose, Michael W. Bridges, Michele DiPietro, Marsha C. Lovett, and Marie K. Norman, [*How Learning Works*](references/reference-ambrose-learning.md) | 2010; prior knowledge, organization, motivation, mastery, feedback, climate, and self-direction |
| Jeroen J. G. van Merriënboer, Paul A. Kirschner, and Jimmy Frèrejean, [*Ten Steps to Complex Learning*](references/reference-van-merrienboer-complex.md) | Fourth edition, 2025; four components, ten design activities, and assessment |
| Richard E. Mayer and Logan Fiorella, editors, [*The Cambridge Handbook of Multimedia Learning*](references/reference-multimedia-handbook.md) | Third edition, 2022; 46 chapters, retaining individual chapter attribution and conditions |

These sources examine different theoretical objects and evidence; they have not been rewritten into a shared epistemology. The words Indwell/Shared/Discern express a design direction. This project does not expand the Polanyi corpus. References distinguish cross-source synthesis from new designs for AI teaching.

## Coverage and validation

An apparently open question can admit just one answer. A prompt can also solve the very problem a learner is trying to learn to notice. The [27 December 2026 source review](fidelity-ledger/source-review-2026-12-27.md) works through these and other teaching decisions using selected passages from all five English books. The [earlier allocation review](fidelity-ledger/allocation-2026-12-27.md) treats the five book references and two inherited guidance files separately.

The [second source review](fidelity-ledger/depth-review-2026-12-27.md) maps each book’s chapters to teaching decisions and records the examples and qualifications checked in the English PDFs. The [updated allocation](fidelity-ledger/depth-allocation-2026-12-27.md) measures the revised references.

In the [submerged target example](references/reference-ambrose-learning.md), both groups improve with practice. Moving the target from twelve inches under water to four reveals what the first exercise could not. The group that had also studied refraction adapts more successfully.

The [earlier English audit](fidelity-ledger/original-english-audit.md) preserves the initial corrections. The [current inventory](fidelity-ledger/original-english-claim-audit.json) and [validation counts](fidelity-ledger/original-english-audit-validation.json) cover the core and all seven references. Counts include design advice, navigation and inherited STE material. The official STE sources were not independently reverified. The handbook map now accompanies selected body evidence from all 46 chapters. The recorded page spans indicate where passages were checked, without implying complete readings.

See the [English revision record](fidelity-ledger/english-release.md), [coverage and selection](fidelity-ledger/coverage.md), [version and budgets](fidelity-ledger/build.md) and [validation](fidelity-ledger/validation.md) for earlier stages and their limits. Historical language and delivery settings have been superseded. Source manuscripts and PDFs are excluded from the package.

Independent model evaluation across baseline / core / core+references conditions **has not been run**. The [predefined test suite](fidelity-ledger/acceptance-suite.json) is retained. Static, editorial, and webpage checks cannot substitute for evidence of model behavior or learning outcomes. README Mermaid rendering has not been verified.

## Limits

Research in classrooms, professional training, and multimedia courses does not directly establish the efficacy of one-to-one AI teaching. A single action, click, or fluent answer does not certify mastery. Missing figures and unchecked source details are explicitly bounded. The skill must not claim to have generated, executed, or installed something when it has not.

## License

The [MIT License](LICENSE) applies to original skill instructions, integration designs, and validation code. `Copyright (c) 2026 Ariel Lee`. Inherited files retain their source records. Source books, original figures, ASD-STE100, and other third-party material are not relicensed by this license, and their full texts are not distributed in the package.
