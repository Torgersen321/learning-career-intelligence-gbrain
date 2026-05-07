# Research Output Synthesis

Status: Gemini Deep Research Max completed; synthesis in progress.

Raw Gemini output should be saved unchanged at:

```text
research/raw/gemini_deep_research_max_2026-05-06.md
```

This document is the synthesis layer, not the raw transcript. Convert the research into decisions, model changes, and open questions.

## Source

- Prompt: `docs/11_deep_research_prompt.md`
- Raw output: `research/raw/gemini_deep_research_max_2026-05-06.md`
- Synthesis date: 2026-05-07

## Executive Decision Summary

The research direction is useful, but the PKG/PCG split should be treated as a logical architecture rather than a day-one storage architecture. Markus should start with a GBrain/Karpathy-style compiled brain: durable pages, current best understanding, evidence timelines, typed links, and model-readable Markdown/YAML. Competency tracking should be attached to that system as structured state and evidence before becoming a standalone graph.

The second correction is that retrieval needs a richer practice model. Retrieval should not only ask "what card should exist?" It should ask whether Markus is reconstructing understanding, applying under pressure, practicing difficult problems, maintaining focus, and removing resistance.

## Adopt

Recommendations to accept directly.

| Recommendation | Reason | Files to update |
| --- | --- | --- |
| Keep retrieval downstream of encoding | Prevents flashcard-driven shallow learning | `docs/08_retrieval_anki_model.md` |
| Keep competency tied to evidence | Avoids self-assessed fluency masquerading as skill | `docs/03_competency_model.md`, `docs/07_evidence_generation_model.md` |
| Add model-agnostic future-proofing | OpenAI can be the starting provider without becoming the architecture | `docs/01_conceptual_foundation.md`, `docs/09_ai_role_specification.md`, `docs/10_failure_modes_guardrails.md` |

## Adapt

Recommendations to keep, but reshape for Markus's OS and local-first constraints.

| Recommendation | Adaptation | Files to update |
| --- | --- | --- |
| Split PKG and PCG | Keep the distinction logically, but implement first as compiled pages, typed links, metadata, and evidence timelines | `docs/01_conceptual_foundation.md`, `docs/02_object_model.md`, `docs/03_competency_model.md` |
| Use graph-like relationships | Start with backlinks and typed links; defer graph database until repeated workflows need traversal | `docs/02_object_model.md`, `docs/10_failure_modes_guardrails.md` |
| Use retrieval practice | Expand from Anki card creation into realistic reconstruction, application, transfer, and performance practice | `docs/08_retrieval_anki_model.md` |

## Reject

Recommendations to explicitly not use.

| Recommendation | Reason |
| --- | --- |
| Build a separate graph database now | Maintenance burden is likely too high before manual workflows prove the relationships are valuable |
| Treat any model provider memory as canonical | Hidden memory is not inspectable, portable, or future-proof |

## Defer

Recommendations that may matter later but should not enter the documentation-first phase.

| Recommendation | Revisit trigger |
| --- | --- |
| Dedicated PCG database | Revisit when competency links become hard to inspect manually across multiple cycles |
| Embedding/vector search | Revisit after the page model and retrieval/evidence workflows are stable |
| Autonomous background agents | Revisit after daily and weekly manual loops are reliable |

## Open Questions

Questions that require Markus's judgment or more evidence.

| Question | Why it matters | Default until resolved |
| --- | --- | --- |
| Should Markus adopt GBrain directly or implement a simpler local variant? | GBrain may accelerate the compiled-brain layer, but could introduce complexity before the learning model is stable | Use GBrain as architectural inspiration; do not install into this repo yet |
| What is the minimum competency connection set? | Too many relationship types will create maintenance drag | Start with goals, cycles, work tasks, evidence, retrieval, and trend signals |
| Is a second Deep Research prompt needed for study practice and retrieval workflows? | The current research covered retrieval, but not enough practical day-to-day study operations | Draft a focused prompt before changing schemas |

## Model Changes

Capture approved changes to:

- Conceptual architecture
- Object model
- Competency model
- 90-day cycle model
- Prioritization engine
- Work-to-learning loop
- Evidence-generation model
- Retrieval model
- AI role specification
- Measurement framework
- Failure modes and guardrails

## Schema Changes

Capture approved schema edits only after the documentation model is stable.

## First 90-Day Cycle Implications

Capture what the research changes about `examples/first_90_day_cycle_2026_q2.yaml`.

## Non-Goals Preserved

The research synthesis must not introduce:

- Web app
- CLI prototype
- Notion integration
- AnkiConnect integration
- Calendar or email integration
- Autonomous background agent
- Large-scale RAG over personal data
- Public productization
