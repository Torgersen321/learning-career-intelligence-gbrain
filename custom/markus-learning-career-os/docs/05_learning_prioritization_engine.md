# Learning Prioritization Engine

## Purpose

The prioritization engine decides what Markus should learn next. It should prevent optimization drift, scattered execution, and learning without a sink.

The core question:

> Where does this learning terminate, and who or what is waiting at the other end?

## Inputs

Evaluate each candidate topic against:

- Current 90-day cycle
- Current work demands
- Upcoming interviews or deadlines
- 12-month scorecard
- 18-month target
- Current competency gaps
- Known bottlenecks
- AI-era leverage
- Durability of the skill
- Relevance to financial-services AI
- Ability to create external proof
- Ability to create value for others
- Whether someone is waiting for the output
- Whether the learning has a terminating artifact

## Classification

Each candidate should be classified as:

- `must_learn_now`
- `learn_this_cycle`
- `maintain_baseline`
- `watch_monitor`
- `ignore_for_now`
- `delegate_to_ai_or_tools`
- `store_as_reference_only`

## Practical Scoring

Use a 0-3 score for each criterion:

- `cycle_alignment`
- `deadline_pressure`
- `career_leverage`
- `competency_gap`
- `work_value`
- `evidence_potential`
- `durability`
- `financial_services_ai_relevance`
- `termination_clarity`

Suggested interpretation:

- 22-27: must learn now or this cycle.
- 15-21: learn this cycle if it supports the active bracket; otherwise maintain or schedule.
- 8-14: watch, store, or delegate.
- 0-7: ignore for now.

## Bottleneck Override

If a topic directly attacks the current bottleneck, it can outrank a higher-scoring topic.

Example: If the bottleneck is stakeholder-facing clarity, another technical topic may wait even if interesting.

## Termination Test

Before approving a learning topic, define:

- Output
- Audience or beneficiary
- Deadline or review date
- Competency affected
- Evidence candidate
- Retrieval candidate

If these cannot be defined, the topic may be optimization drift.

