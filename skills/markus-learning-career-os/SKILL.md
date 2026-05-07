---
name: markus-learning-career-os
version: 0.1.0
description: Operate Markus's Learning & Career Intelligence OS on top of GBrain. Use for 90-day cycles, competency review, retrieval design, evidence extraction, study workflow, career-compounding decisions, and synthesis of the custom learning/career research overlay.
triggers:
  - "learning career os"
  - "learning and career intelligence"
  - "90-day cycle"
  - "90 day cycle"
  - "competency review"
  - "retrieval design"
  - "anki retrieval"
  - "evidence extraction"
  - "study workflow"
  - "career compounding"
mutating: true
writes_pages: true
writes_to:
  - custom/markus-learning-career-os/
  - concepts/
  - projects/
---

# markus-learning-career-os — GBrain Overlay for Learning and Career Compounding

> **Convention:** read `skills/conventions/brain-first.md` before any lookup.
> Search GBrain first, then use the custom overlay docs when the brain is thin.
>
> **Convention:** durable state stays in human-readable pages, links, timelines,
> and evidence artifacts. Model providers are replaceable.

## What This Is

This skill runs Markus's learning and career-compounding system as a GBrain
overlay. It deliberately does not build a separate Personal Knowledge Graph or
Personal Competency Graph service. GBrain is the runtime substrate; competency
is represented through pages, typed links, metadata, evidence timelines,
retrieval prompts, and review workflows.

Use this when the user is asking:

- What to learn next.
- How to plan or review a 90-day cycle.
- Whether a competency moved.
- What should become retrieval practice.
- What evidence a work task created.
- How daily work should feed long-term career positioning.
- How research recommendations should become `adopt`, `adapt`, `reject`,
  `defer`, or `open_question` decisions.

## Source Overlay

Primary overlay material lives under:

```text
custom/markus-learning-career-os/
```

Read these first when the task is specifically about the OS:

1. `custom/markus-learning-career-os/docs/01_conceptual_foundation.md`
2. `custom/markus-learning-career-os/docs/04_90_day_cycle_model.md`
3. `custom/markus-learning-career-os/docs/08_retrieval_anki_model.md`
4. `custom/markus-learning-career-os/docs/12_research_output_synthesis.md`
5. `custom/markus-learning-career-os/examples/first_90_day_cycle_2026_q2.yaml`

If a task concerns schemas or concrete fields, also inspect:

```text
custom/markus-learning-career-os/schemas/
```

## Operating Model

### Brain-First Chain

1. Search GBrain for existing pages about the topic, competency, project,
   person, or evidence artifact.
2. Read the relevant overlay docs.
3. Ask for the user's current explanation or current work context when the
   missing information is personal judgment rather than stored fact.
4. Produce a decision or artifact that changes action.
5. Save durable outcomes as pages, links, timeline entries, or overlay docs
   when the user asks for persistence.

### 90-Day Cycle Work

For cycle planning and review, always resolve:

- Focus bracket.
- Cycle thesis.
- Current bottleneck.
- Capability target.
- Proof target.
- Competencies to move.
- Work loops.
- Retrieval targets.
- Evidence outputs.
- Baseline maintenance for non-focus brackets.

### Competency Work

Do not upgrade competency from consumption alone. A competency update needs
evidence from explanation, application, transfer, or proof.

Represent competency with typed links:

- `requires_knowledge`
- `used_in_work`
- `serves_goal`
- `proved_by`
- `protected_by_retrieval`
- `challenged_by`
- `amplified_by_trend`

### Retrieval Work

Retrieval is downstream of encoding. Prefer prompts that force Markus to:

- Reconstruct mechanisms without notes.
- Connect ideas and boundary conditions.
- Apply concepts to familiar work.
- Transfer concepts to new work, interview, or stakeholder contexts.
- Perform under pressure while producing an artifact or answer.

Avoid card explosion and isolated fact memorization.

## Output

Use the smallest durable artifact that changes action:

- 90-day cycle YAML.
- Competency page or competency update.
- Evidence timeline entry.
- Retrieval prompt set.
- Work-to-learning loop.
- Research synthesis with `adopt`, `adapt`, `reject`, `defer`,
  `open_question`.
- Review memo with next action.

## Quality Bar

- Keep GBrain upstream compatibility in mind.
- Prefer overlay files and pages over core runtime changes.
- Cite source pages, overlay docs, or raw research when making claims.
- Separate facts, patterns, hypotheses, preferences, and commitments.
- Keep OpenAI/Gemini/Claude/local models as provider choices, not the system
  architecture.
- Never turn the OS into scaffolding that avoids doing the work.

## Related Skills

- `skills/query/SKILL.md` — brain lookup and graph queries.
- `skills/maintain/SKILL.md` — link extraction, timeline population, brain
  health.
- `skills/strategic-reading/SKILL.md` — source-to-problem applied reading.
- `skills/concept-synthesis/SKILL.md` — deduplicating concepts into maps.
- `skills/perplexity-research/SKILL.md` — brain-augmented external research.

## Contract

This skill guarantees:

- GBrain remains the runtime substrate.
- Markus-specific logic stays in the overlay unless core changes are explicitly
  required.
- Competency is modeled through pages, links, evidence, and retrieval before
  any separate graph infrastructure.
- Recommendations use explicit decision labels when synthesizing research.
- Provider-specific prompts or model calls do not become canonical state.

## Output Format

For research or architecture synthesis, use:

```markdown
## Adopt
## Adapt
## Reject
## Defer
## Open Questions
## Next Actions
```

For cycle work, use the cycle fields from the overlay model and include the
current bottleneck, proof target, competencies, work loops, retrieval targets,
and evidence outputs.

## Anti-Patterns

- Building a bespoke PKG/PCG app before GBrain workflows are exhausted.
- Treating model memory, embeddings, or chat transcripts as canonical state.
- Creating retrieval cards before encoding.
- Upgrading competency because material was consumed.
- Adding upstream core changes for Markus-specific behavior that belongs in the
  overlay.
