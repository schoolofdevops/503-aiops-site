# Lab: Runbook Skills and Guarded Remediation

:::note[Scaffolded — not yet validated]

Scaffold stub for **M8 · Guarded Remediation**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** The system diagnoses, requests, waits for approval, fixes, verifies and records.

**Time:** about 25 minutes (core path). Optional sections add their own time.

## Lab intent

Complete runbook-rollback-deployment from a template and read its entry in the registry. Trip the bad deploy; the agent requests the rollback with the last good revision. Dry-run it, approve it, and watch the executor run and verify / Trip failedReadinessProbe. The agent requests a restart; approve it and watch verification fail and the executor stop and escalate. Then approve runbook-flag-off and watch it recover / Ask the agent to delete a pod directly: the hook refuses the command, and with the hook off Kubernetes refuses the identity. Pull the kill switch and see a new request held

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Replay the registry denials: a runbook that is not listed, a parameter out of range, a stale approval, a duplicate request.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: On 16 GB, run the same runbooks as Argo Workflows templates.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Add a time-limited approval.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
