# Lab: Headless Operators, Alert Triggers and Subagents

:::note[Scaffolded — not yet validated]

Scaffold stub for **M10 · Headless Operators**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** An alert starts the agent with no human typing, and the operator installs as one bundle.

**Time:** about 25 minutes (core path). Optional sections add their own time.

## Lab intent

Start the worker and point Alertmanager's webhook at it. Trip paymentUnreachable and watch the alert start a run, the incident ticket open, and a change request appear, with nothing typed. Send the same webhook again and see it dropped as a duplicate / Force a run to time out (one setting) and see the hand-off: the ticket marked "agent did not complete", and the page still sent / Read the prepared comparison of the single agent and a subagent design on the same incidents (accuracy, unsupported claims, tokens, time). Then build the operator plugin with make plugin and install it in a clean profile

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Run the triggered flow on Codex.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Run the subagent comparison live.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Run HolmesGPT on the same faults and compare.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Wrap the worker with an agent SDK.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
