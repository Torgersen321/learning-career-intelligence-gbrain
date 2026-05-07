# Competency Model

## Principle

The competency layer matters more than the knowledge layer.

A knowledge page can say Markus has notes on RAG. A competency page should say whether Markus can explain RAG, design a regulated financial-services RAG architecture, discuss tradeoffs with a stakeholder, and point to an artifact proving it.

Self-assessment is useful, but insufficient. Competency should be anchored in output, retrieval, explanation, transfer, and proof.

## Implementation Shape

Start with competency pages or YAML records, not a heavy graph database.

Each competency should have:

- Current best understanding.
- Current level and target level.
- Dependencies and prerequisite concepts.
- Linked current work.
- Linked goals and 90-day cycles.
- Linked retrieval prompts.
- Evidence timeline.
- Next proof opportunity.
- Weakest dimension.

This gives the benefits of a Personal Competency Graph while staying close to a GBrain-style compiled brain. If the links become too numerous to reason about manually, the same records can later be indexed into a graph.

## Ladder

### Level 0 - Unknown

No meaningful exposure.

Evidence: none.

### Level 1 - Familiarity

Can recognize terms and basic ideas.

Evidence: short summary, source list, glossary, or first-pass orientation map.

### Level 2 - Explanation

Can explain clearly without notes.

Evidence: written explanation, verbal explanation transcript, concept map, compare/contrast answer, or first-principles breakdown.

### Level 3 - Application

Can apply in a familiar or guided task.

Evidence: solved case, small implementation, worked example, practice interview answer, or applied work note.

### Level 4 - Transfer

Can apply in a novel interview, work, project, or stakeholder context.

Evidence: adapted architecture, stakeholder explanation, novel case solution, production design decision, or cross-domain application.

### Level 5 - Evidence-Backed Competence

Has produced a real artifact proving the skill.

Evidence examples:

- Work deliverable
- Shipped project
- Architecture diagram
- Code repo
- Public article
- Client or executive presentation
- CV bullet
- STAR interview story
- Certification plus practical project
- Internal reusable framework

## Assessment Questions

For every competency, ask:

- Can Markus explain the mechanism?
- Can Markus identify boundary conditions and tradeoffs?
- Can Markus apply it to current work?
- Can Markus transfer it to a novel situation?
- Can Markus explain it to an executive stakeholder?
- Can Markus teach or critique it?
- What artifact proves this level?
- What should be reviewed later?

## Evidence Requirements

Each competency should define:

- Current level
- Target level
- Required evidence to advance
- Weakest dimension
- Next proof opportunity
- Confidentiality constraints

## Connection Mechanism

Competency should connect to the rest of the OS through typed links:

- `requires_knowledge`: concepts, principles, models, or sources needed for the competency.
- `used_in_work`: real tasks where the competency appears.
- `serves_goal`: 12-month, 18-month, or cycle-level targets.
- `proved_by`: evidence artifacts, work deliverables, demos, memos, or interview stories.
- `protected_by_retrieval`: prompts that keep the competency fluent.
- `challenged_by`: bottlenecks, failed attempts, weak explanations, or review comments.
- `amplified_by_trend`: AI or market signals that increase the competency's leverage.

The key is not that every edge exists. The key is that any competency upgrade can answer: what changed, where was it used, what proved it, and what should happen next?

## Anti-Pattern

Do not upgrade a competency because Markus consumed material about it. Consumption may support Level 1. Explanation, application, transfer, and proof require output.
