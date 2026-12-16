# Lab: Telemetry Pipelines for Logs, Metrics, Traces and Events

:::note[Scaffolded — not yet validated]

Scaffold stub for **M2 · Telemetry Pipelines**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** The checkout path is visible in all four signals, and a redacted window is exported.

**Time:** about 25 minutes (core path). Optional sections add their own time.

## Lab intent

Deploy the Collector and the LGTM pod. Trip cartFailure and follow it with saved queries: the error-rate metric, a failing trace, and the matching log line. Roll out a harmless change and find its Kubernetes event / Find the per-user attribute that is multiplying the series count, drop it in the Collector config (one edit), and measure again / Export the incident window with make export-window and count rows with one DuckDB query. Ask the agent "which service has the highest error rate right now?" and read its tool calls in runs/, confirming the planted secret was removed

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Add tail sampling and compare stored trace volume.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Write the queries by hand.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: On 16 GB, switch on the removed services.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
