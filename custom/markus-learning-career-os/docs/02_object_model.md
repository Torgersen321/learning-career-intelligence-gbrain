# Object Model

## Design Intent

The object model should support manual use first and implementation later. Objects should be simple enough to maintain in Markdown/YAML, but precise enough to become JSON or Python models once the behavior is validated.

## Core Entities

### BrainPage

A durable, model-readable page that can hold current understanding, structured metadata, links, and an evidence timeline.

Key fields:

- `id`
- `title`
- `page_type`
- `current_best_understanding`
- `status`
- `owners_or_contexts`
- `typed_links`
- `backlinks`
- `tags`
- `model_notes`
- `evidence_timeline`
- `last_compiled_at`
- `revalidation_date`

Design rule: a `BrainPage` can represent a concept, competency, person, company, project, work task, source, or artifact. It is an implementation-neutral container, not a replacement for the more precise object types below.

### Goal

A career or operating-system target with a time horizon.

Key fields:

- `id`
- `title`
- `horizon`
- `description`
- `success_signals`
- `linked_cycles`
- `linked_competencies`
- `linked_evidence`

### 90DayCycle

A focused development cycle with one main bracket and explicit outputs.

Key fields:

- `id`
- `title`
- `bracket`
- `start_date`
- `end_date`
- `cycle_thesis`
- `capability_target`
- `proof_target`
- `learning_target`
- `work_integration_target`
- `retrieval_target`
- `bottleneck_target`
- `external_signaling_target`
- `baseline_maintenance`
- `weekly_review_questions`
- `end_review`

### Competency

A capability Markus can develop, assess, and prove.

Key fields:

- `id`
- `title`
- `domain`
- `description`
- `current_level`
- `target_level`
- `evidence_required`
- `linked_knowledge_nodes`
- `linked_work_tasks`
- `linked_retrieval_items`
- `linked_evidence_artifacts`
- `linked_goals`
- `linked_cycles`
- `linked_trend_signals`
- `current_best_understanding`
- `evidence_timeline`

### CompetencyEvidence

Evidence that a competency has moved beyond self-assessment.

Key fields:

- `id`
- `competency_id`
- `evidence_type`
- `title`
- `description`
- `artifact_link`
- `date`
- `confidence`
- `visibility`
- `confidentiality_level`
- `notes`

### KnowledgeNode

A concept, principle, source, explanation, or mental model.

Key fields:

- `id`
- `title`
- `type`
- `domain`
- `explanation`
- `key_principles`
- `boundary_conditions`
- `connections`
- `sources`
- `volatility`
- `revalidation_date`

### WorkTask

A real obligation or opportunity that can become a learning loop.

Key fields:

- `id`
- `title`
- `context`
- `deadline`
- `stakeholder`
- `required_output`
- `learning_opportunity`
- `linked_competencies`
- `urgency`
- `strategic_value`
- `learning_value`
- `evidence_potential`

### LearningSession

A bounded learning event focused on explanation, application, repair, transfer, or critique.

Key fields:

- `id`
- `date`
- `mode`
- `topic`
- `cycle_id`
- `work_task_id`
- `competency_id`
- `prompt`
- `user_explanation`
- `ai_pushback`
- `weakest_dimension`
- `output_artifacts`
- `retrieval_items_created`
- `evidence_candidates`
- `reflection`

### RetrievalItem

A prompt or card used to preserve fluency after encoding.

Key fields:

- `id`
- `type`
- `front`
- `back`
- `depth`
- `linked_knowledge_node`
- `linked_competency`
- `linked_evidence`
- `review_schedule`
- `source`
- `volatility`
- `revalidation_needed`
- `practice_context`
- `performance_mode`
- `retirement_condition`

### EvidenceArtifact

A career-facing proof object.

Key fields:

- `id`
- `title`
- `type`
- `description`
- `linked_goal`
- `linked_cycle`
- `linked_competencies`
- `source_work_task`
- `public_private_status`
- `cv_bullet_candidate`
- `interview_story_candidate`
- `portfolio_candidate`
- `confidentiality_notes`

### TrendSignal

A new external development that may or may not matter.

Key fields:

- `id`
- `title`
- `source`
- `date`
- `summary`
- `relevance_to_goals`
- `relevance_to_current_cycle`
- `action_classification`
- `experiment_candidate`
- `revalidation_effect`

### BridgeArtifact

An explicit transfer between PIOS verticals.

Key fields:

- `id`
- `source_vertical`
- `target_vertical`
- `reason`
- `payload`
- `action_level`
- `expiry_or_review_date`
- `status`

## Key Relationships

- A `BrainPage` can be the compiled human-readable representation of any core entity.
- A `Goal` is advanced by many `90DayCycle` objects.
- A `90DayCycle` targets many `Competency` objects.
- A `Competency` is supported by `KnowledgeNode` objects but proven by `CompetencyEvidence`.
- A `WorkTask` can generate `LearningSession`, `RetrievalItem`, and `EvidenceArtifact` objects.
- A `LearningSession` should produce at least one artifact, decision, repaired explanation, retrieval candidate, or evidence candidate.
- A `RetrievalItem` should link back to the knowledge, competency, or evidence it protects.
- A search index, embedding index, graph database, or agent memory should be rebuildable from `BrainPage` files and structured objects.
- A `TrendSignal` can affect a cycle, trigger a small experiment, or mark a knowledge node for revalidation.
- A `BridgeArtifact` prevents silent leakage between verticals.

## Non-Modeling Rule

Do not model everything. Model only what changes a decision, supports review, improves learning, or creates evidence.
