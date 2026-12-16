# Lab: Introduction to AIOps and the Manual Baseline

:::note[Scaffolded — not yet validated]

Scaffold stub for **M1 · Introduction to AIOps**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** The shop runs, breaks on demand, and the learner has a recorded manual baseline.

**Time:** about 20 minutes (core path). Optional sections add their own time.

## Lab intent

Bring up the slim shop with the named load profile and trip paymentFailure with a timer running. Follow a worked diagnosis using only kubectl, restore service, and record each time / Run the supplied "traditional automation", a threshold check that restarts the failing pod. Watch it fire, restart, and fix nothing, because the cause is a feature flag / Open a recorded run of the finished agent on the same fault and find its evidence, its answer and its requested action

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Trip a second fault and diagnose it without the worked guide.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Read the flag list and predict each symptom.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
