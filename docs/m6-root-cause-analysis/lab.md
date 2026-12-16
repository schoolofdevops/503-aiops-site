# Lab: Root Cause Analysis and Incident History

:::note[Scaffolded — not yet validated]

Scaffold stub for **M6 · Root Cause Analysis**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** The agent produces a root cause report with evidence that resolves, and declines when it should.

**Time:** about 25 minutes (core path). Optional sections add their own time.

## Lab intent

Trip the bad deploy. Run the candidate ranker, then open the SQL notebook and run three saved queries that join the export with the change ledger and the incident history / Install investigate-root-cause and find-similar-incidents and run the agent. Open two of its evidence references and check that each supports its claim / Trip imageSlowLoad and run the agent; it should decline. Then run it on the replayed paymentUnreachable incident and see it find the March postmortem

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Run the same incident with history off and compare time and tokens.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Build the small causal model with DoWhy, read its assumptions, and compare its answer with the ranker's.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Try two labelled cases from the RCAEval public dataset.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Have the agent write a postmortem with write-postmortem.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
