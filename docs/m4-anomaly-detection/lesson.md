# Lesson: Anomaly Detection with Statistics and Machine Learning

**Milestone:** A detector raises a finding for a real fault, stays quiet on the Monday peak, and starts an agent run.

:::note[Scaffolded — not yet authored]

This lesson is a scaffold stub for **M4 · Anomaly Detection**. `course-authoring` (Slice 2) writes the
analogy-first concepts and at least one Mermaid diagram here.

:::

## What you'll learn

- Score a static threshold and a seasonal baseline on labelled windows with precision and recall
- Read a prepared comparison with a classical ML detector and say when ML is worth adding
- Explain why a normal deploy looks like an anomaly, and treat a recent change as evidence to weigh, not a reason to stay silent
- Emit a finding in a fixed format and have it start an agent run
- Compare four ways of giving the agent the same window: raw series, a short summary, a detector result, and a SQL query over the export
