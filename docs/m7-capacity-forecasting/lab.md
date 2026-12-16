# Lab: Capacity Forecasting and Scheduled Agent Runs

:::note[Scaffolded — not yet validated]

Scaffold stub for **M7 · Capacity Forecasting**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** The system warns of an exhaustion ahead of time and writes a capacity review.

**Time:** about 25 minutes (core path). Optional sections add their own time.

## Lab intent

Forecast cart-store memory from the seeded history, chart it with its interval, and backtest it against the seasonal-naive baseline / Compute time to exhaustion against the fixed limit and watch the warning finding appear on the accelerated clock / Install capacity-review and run the agent from the scheduler to write the review. Trip valkeyMemoryPressure, rerun, and see the review state that the limit changed and the forecast no longer applies

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Compare with PromQL predict_linear.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Model the sale as an assumed traffic scenario, labelled as an assumption.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: On 16 GB, run Chronos-3 zero-shot on the same series.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Set the review up as a hosted scheduled run on the exported data.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
