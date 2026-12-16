# Lab: Alert Noise Reduction and Incident Triage

:::note[Scaffolded — not yet validated]

Scaffold stub for **M5 · Alert Noise and Triage**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** An alert storm becomes two incidents with a triage summary, and the reduction is measured.

**Time:** about 25 minutes (core path). Optional sections add their own time.

## Lab intent

Trip paymentUnreachable and place one failed checkout to see the symptom. Replay the alert burst through Alertmanager with naive rules and count notifications / Switch on burn-rate alerts, grouping and inhibition (annotated config, one edit), replay, and count again. Run the correlator with the M3 topology and get incidents / Complete the triage-incident skill from a template (fill in the evidence required and when to hand over), install it, and have the agent write the triage summary

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Ask the agent to group the same alerts across five runs and compare its consistency with the rules.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: On 16 GB, send the alerts to Keep.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
