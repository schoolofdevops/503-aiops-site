# Lesson: Headless Operators, Alert Triggers and Subagents

**Milestone:** An alert starts the agent with no human typing, and the operator installs as one bundle.

:::note[Scaffolded — not yet authored]

This lesson is a scaffold stub for **M10 · Headless Operators**. `course-authoring` (Slice 2) writes the
analogy-first concepts and at least one Mermaid diagram here.

:::

## What you'll learn

- Start a headless agent run from an Alertmanager webhook, through a queue that removes duplicates
- Bound every run with a time limit, a query budget and a required answer format, and turn a failed or empty run into a visible hand-off
- Run the same job on Claude Code and on Codex and name the differences that matter
- Compare a single agent with a subagent design on the same evidence, and keep what the numbers support
- Package the operator as a plugin so another team can review and install it as one versioned bundle
