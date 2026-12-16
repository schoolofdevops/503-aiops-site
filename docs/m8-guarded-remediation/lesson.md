# Lesson: Runbook Skills and Guarded Remediation

**Milestone:** The system diagnoses, requests, waits for approval, fixes, verifies and records.

:::note[Scaffolded — not yet authored]

This lesson is a scaffold stub for **M8 · Guarded Remediation**. `course-authoring` (Slice 2) writes the
analogy-first concepts and at least one Mermaid diagram here.

:::

## What you'll learn

- Write a runbook as an agent skill: when it applies, when it does not, preconditions, verification, and what happens on failure
- Run one action through the full gate: registry, dry-run, approval bound to exact parameters, execution by a separate identity, verification, audit
- See a wrong fix caught by verification, and a failed action stop and escalate
- Show two separate denials: the registry refusing a request, and Kubernetes refusing the agent's own identity
- Add a hook that refuses write commands before they run, and use the kill switch
