# Retrieval and Anki Model

## Principle

Anki is the retrieval layer, not the center of the system.

Cards should be created after encoding. Encoding means Markus has explained, applied, mapped, repaired, or transferred the idea.

Retrieval practice should protect usable understanding, not merely preserve words.

## What Should Become Retrieval

- Mechanisms Markus must reconstruct.
- Concepts that support repeated work or interviews.
- Boundary conditions and tradeoffs.
- Scenario applications.
- Stakeholder explanations.
- Architecture decisions.
- Interview answer structures.
- Durable principles.

## What Should Not Become Retrieval

- Material Markus does not understand yet.
- Vendor details likely to change before they matter.
- Long summaries.
- Interesting but strategically irrelevant facts.
- Cards with no linked competency, work task, or goal.

## Card Types

- `concept_recall`
- `mechanism_explanation`
- `compare_contrast`
- `boundary_condition`
- `scenario_application`
- `transfer_prompt`
- `interview_answer_rehearsal`
- `architecture_tradeoff`
- `stakeholder_explanation`
- `vendor_specific_detail`
- `deprecated_revalidation`

## Study Practice Ladder

Use this ladder when converting material into learning actions.

| Goal | Avoid | Good | Great |
| --- | --- | --- | --- |
| Improve understanding | Rereading notes or highlighting everything | Write a short summary in Markus's own words | Reconstruct how ideas connect and why the relationships matter |
| Perform under pressure | Memorizing wording | Test each section directly | Test from memory in realistic work, interview, or stakeholder scenarios |
| Build skill | Copying solutions or avoiding hard problems | Attempt a problem and check the answer | Tackle difficult problems and explain reasoning step by step, including mistakes |
| Learn new information | Long unfocused study blocks | Take intentional breaks when focus drops | Use active learning: questions, predictions, contrasts, and curiosity-driven repair |
| Maintain consistency | Wait for motivation or study from guilt | Break tasks into small steps | Identify the resistance source and change the environment or task shape |

## Retrieval Progression

Retrieval should move through increasing realism:

1. `reconstruct`: explain the concept without notes.
2. `connect`: map the concept to related ideas, tradeoffs, and boundary conditions.
3. `apply`: use it in a familiar example.
4. `transfer`: use it in a new work, interview, or stakeholder context.
5. `perform`: retrieve under pressure while producing an artifact or answer.

Cards should bias toward levels 2-5. Level 1 cards are allowed only for foundational vocabulary or definitions that unblock deeper work.

## Revalidation

Fast-changing AI and vendor details should carry volatility and revalidation metadata. Some knowledge should be reviewed for truth, not merely repeated for memory.

## Card Creation Gate

Before creating a card, ask:

- Can Markus explain this without notes?
- Is this durable enough to retrieve?
- Which competency does it support?
- Which work or career output does it serve?
- Is this a principle, scenario, tradeoff, or volatile detail?
- When should it be retired or revalidated?
- What realistic cue should trigger recall?
- What work output, interview answer, or decision would this support?

## Anti-Explosion Rule

Create fewer, higher-leverage cards. Prefer cards that protect explanations and transfer over cards that preserve isolated facts.
