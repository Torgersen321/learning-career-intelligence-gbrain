# Conceptual Foundation

## Governing Idea

The system treats learning as a career-compounding loop:

```text
goals -> cycle focus -> work and learning loops -> competency growth -> evidence -> reflection -> next focus
```

The system must preserve the distinction between knowledge, competence, evidence, retrieval, and career leverage.

## Future-Proofing Rule

The system should be model-agnostic even if the first implementation uses OpenAI models.

Durable state belongs in human-readable files, schemas, timelines, links, and evidence artifacts. Model calls should be replaceable services that read and write those artifacts through explicit roles.

Avoid storing irreplaceable intelligence inside prompts, chat histories, embeddings, fine-tunes, vendor-specific assistants, or hidden model memory. Any model should be able to reconstruct the current state from the repo, compiled pages, and evidence timeline.

## Practical Architecture Bias

The PKG and PCG are logical layers, not necessarily two separate databases.

The practical starting point should be closer to a Karpathy/GBrain-style compiled knowledge base:

- Markdown/YAML pages as the source of durable truth.
- A "current best understanding" section above the line.
- An append-only evidence and change timeline below the line.
- Typed links and backlinks between people, topics, projects, competencies, work tasks, sources, and artifacts.
- Optional embeddings, search indexes, or graph databases as rebuildable indexes rather than the canonical source.

This keeps the system easier to start and maintain. The competency layer can begin as structured metadata and evidence sections on the same pages, then become a separate graph only if daily use proves that the separation creates value.

## System Layers

### 1. PIOS Kernel

The kernel is the governing layer. It owns OS-level goals, memory rules, bridge rules, vertical boundaries, permissions, autonomy, and kaizen.

Learning is the first active vertical, but the kernel must prevent Learning from silently becoming the whole OS.

### 2. Personal Knowledge Layer

The knowledge layer stores concepts, principles, sources, notes, concept maps, questions, explanations, retrieval items, and reflections.

It answers: what has Markus processed, understood, connected, and explained?

It may be implemented as compiled Markdown pages, a local database, a graph, a search index, or a combination. The canonical requirement is traceable, editable, model-readable knowledge, not a specific graph technology.

### 3. Competency Layer

The competency layer stores what Markus can actually do. It distinguishes exposure, familiarity, explanation, application, transfer, and evidence-backed competence.

It answers: what can Markus explain, apply, transfer, teach, and prove?

It should start as typed links and structured fields attached to compiled pages, work tasks, and evidence artifacts. A distinct Personal Competency Graph should be treated as an upgrade path, not a day-one requirement.

### 4. Career-Goal Layer

The career-goal layer stores 12-month and 18-month targets, target role direction, market identity, scorecards, proof points, current gaps, and portfolio needs.

It answers: what does the next career step require?

### 5. 90-Day Cycle Layer

The cycle layer chooses one active development bracket and defines the cycle thesis, capability target, proof target, learning target, retrieval target, work integration target, and bottleneck.

It answers: what matters most this quarter?

### 6. Work-to-Learning Loop

The work-to-learning loop turns interviews, presentations, stakeholder conversations, project work, certifications, writing, technical builds, and difficult books into deliberate learning opportunities.

It answers: how does real work become capability?

### 7. Retrieval Layer

Retrieval and Anki sit downstream of encoding. Cards should be created after Markus has explained, applied, mapped, or repaired a concept.

It answers: what must stay fluent long-term?

### 8. Evidence and Portfolio Layer

This layer converts work and learning into CV bullets, interview stories, portfolio projects, architecture diagrams, public articles, case studies, technical decision records, speaking ideas, and reusable frameworks.

It answers: what did this prove?

### 9. AI-Trend Filtering Layer

This layer classifies new AI and data developments as ignore, watch, read once, test, integrate, add to cycle, convert to thought leadership, convert to portfolio artifact, or use to revalidate existing knowledge.

It answers: does this development matter for Markus now?

### 10. Reflection and Metacognition Layer

This layer tracks what changed in Markus's model, what proved false, what became clearer, what bottleneck was exposed, what should be learned next, and what should be reviewed later.

It answers: what did this change?

## Memory Rule

The system must distinguish facts, patterns, preferences, commitments, beliefs and values, and hypotheses.

Hypotheses about Markus must not be treated as facts. Personalization must be traceable to stated facts or repeated patterns.

## Bridge Rule

Verticals stay specialized and bridge explicitly.

A bridge artifact should include:

- Source vertical
- Target vertical
- Reason
- Payload
- Action level
- Expiry or review date
- Status

Example: Learning can emit a CV bullet candidate to Career/Evidence. Learning should not directly publish.
