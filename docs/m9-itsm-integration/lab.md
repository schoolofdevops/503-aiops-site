# Lab: ITSM Integration and Consoles Without an API

:::note[Scaffolded — not yet validated]

Scaffold stub for **M9 · ITSM Integration**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** A fault runs end to end through tickets, with a browser-read status attached.

**Time:** about 25 minutes (core path). Optional sections add their own time.

## Lab intent

Trip the config error. With itsm-ticket-lifecycle installed, the agent opens an incident through the HTTP adapter and attaches the triage summary and root cause report / Have the agent write a small Playwright reader for the mock status console using read-status-console. Review the script, run it, and attach the status and screenshot to the incident / The agent raises a change request for the rollback. Approve it in the ITSM; the executor runs and verifies; the agent closes the incident with notes

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Change the mock console's layout and watch the reader stop, not guess.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: On 16 GB, switch the adapter to GLPI.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Open a problem record for the email memory leak.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Run the CMDB reconcile and resolve the conflict it reports.

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
