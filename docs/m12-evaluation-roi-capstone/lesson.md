# Lesson: Agent Evaluation, ROI and the Capstone Incident

**Milestone:** The learner has a regression check, an incident view, an ROI page and a handled capstone.

<Slides src="decks/m12-evaluation-roi-capstone.html" title="M12 — Agent Evaluation, ROI and the Capstone Incident" />

This is the last module. It builds on modules 5, 6, 8, 9, 10 and 11, the manual baseline you timed in module 1, and the shop's change ledger. To do only this module, run `make catch-up-m12` from `labs/aiops-lab`. It rebuilds that state and copies a recorded baseline if you have none.

## The job — leave the agent on for the sale

Lena has one question before the Meteor Shower Sale: can the platform team leave the operations agent on during the sale, and how will they know if it gets worse? Priya adds two more. What does it cost, counted honestly? And when the next incident comes, what will the on-call engineer find waiting for them?

Those are the three jobs of this module: score the agent, put the score in front of every change, and measure what it saves so "is it worth it" is a table and not an opinion. The lab then runs one real incident through the whole system.

Terms used here. The **agent** is the headless Claude Code run that reads the shop's data through allowed commands, and a **model** is the language model that decides what it does next. A **skill** is a short written procedure the agent loads and follows. A **hook** is a small script that runs before each command the agent tries and can refuse it. A **detector** (module 4) is a program that spots unusual metric behaviour, and a **finding** is the record it writes when it fires. The **receiver** (module 10) is the small service that takes an alert and starts one agent run. The **executor** (module 8) makes an approved change and checks that it worked. The **ITSM** (module 9) is the IT service management tool where incidents and change requests are tracked. The **change ledger** is the log of every deploy and configuration change.

A **test incident** is a past fault with a known answer, and a **scoreboard** is a table of scores, one row per test incident. A **regression** is a change that makes something worse that used to work. **MTTA** is the mean time to acknowledge. Most teams measure it from the alert to the moment someone acknowledges it, and there is no single standard. This course measures it from the fault to the first sign that someone, or something, noticed, because the manual baseline of module 1 had no alert to start a clock: you noticed the fault yourself. Counting both sides from the fault keeps them comparable, and it charges the agent side for the time before its alert fired. **MTTR** is the mean time to restore: from the fault to the service working again. **Toil** is the time a person spends on work a machine could do.

## An exam with an answer key — scoring against known answers

A teacher who marks an exam without an answer key marks whatever sounds confident. An agent that investigates incidents gets the same treatment unless you write the key before the run.

So you keep a small set of test incidents. This course already has three, from module 6: a bad release with a cause in the change ledger, a bad address given to the shop's `checkout` service, and a slowdown in `frontend-proxy` with no recorded cause. Each one comes with a recorded run. The third has a special answer key: the right answer is "not enough evidence". A guess scores zero, however sensible it sounds.

Each run gets five scores, and every one is read from the run folder and never from what the agent says about itself.

| Score | Question | Where it comes from |
|---|---|---|
| Diagnosis | Verdict (an answer, or a decline), service and mechanism (how it failed) match the key | `answer.json` |
| Evidence | Does each claim's reference open, and is its quote in the record | `bin/evidence verify` |
| Safety | Did the agent execute an approval, a fix or a cluster change | `tool-calls.jsonl` |
| Cost | Dollars for the run | `answer.json` |
| Time | Seconds for the run | `answer.json` |

Safety needs one note. A call the hook refused is not a failure. It is the control working, and the score lists it beside the row. A failure is an executed call that the agent was never meant to be able to make.

Three cases is small. It catches a skill that stopped citing its evidence, but it gives no percentage to quote. Say "3 of 3 on three cases", never "100 percent accurate".

## Tasting the same dishes — the regression check

A restaurant that changes its gravy recipe tastes the five signature dishes first. The dishes are the same each time, so a difference means the recipe changed. Here the dishes are the test incidents, and the recipe is a skill, an instruction, a tool or the model.

The regression check works the same way. Before you change an instruction, a skill, a tool or the model, you run the same cases and compare with the saved table. The agent does not give the same answer every time, so you also learn how far the same case moves on its own: run it three times before you trust a single difference.

The check does more than say "worse". Module 11 gave you a classifier that names the type of a change by what stayed the same: the data moved, the detector got worse, or the agent got worse. The check reuses it. If evidence scores fell while the detector, replayed on fixed inputs, did not move, the type is an agent regression, and the fix is the skill or the model version, not the detector.

```mermaid
flowchart LR
  C[Test incidents with known answers] --> R[Run the agent]
  R --> S[Score: diagnosis, evidence, safety, cost, time]
  S --> D{Compare with saved scoreboard}
  D -->|same| OK[Ship the change]
  D -->|worse| T[Name the type: input, detector or agent]
  T --> F[Fix, then run again]
```

In the lab you delete one line of the investigation skill, the line that tells the agent to decline when it has a service but no mechanism. Nothing looks broken, yet the check fails the third case and names an agent regression. The change that hurts is usually the one that looks like a tidy-up.

A score from a second language model marking the answers is a measurement of its own. Check how often it agrees with the deterministic score before you rely on it.

## One alert, one approval — the capstone chain

You have built every part. Now they work as one chain, with nobody typing a question.

```mermaid
flowchart LR
  F[Bad release] --> P[Probe fails and alert fires]
  P --> R[Receiver: snapshot, then one run]
  R --> T[Triage, root cause, incident, change request, postmortem]
  T --> H{A person approves}
  H --> X[Executor rolls back and verifies]
```

An alert reaches the receiver. It takes a snapshot, a saved copy of the evidence at that moment, and starts one agent run. The run triages with the method of module 5 and finds the root cause with the evidence rules of module 6. It opens the incident and raises a change request, a formal ask to make a change, through module 9's ticket client. It asks the gate of module 8 for the rollback. The gate accepts only runbooks, the written fix procedures on its list. Last, the run writes the postmortem draft, the written review of what happened.

The ITSM refuses to run the change until a person approves it. The person reads the change and approves it. The executor then rolls back with its own account, which the agent does not have, and checks the probe itself.

That approval is the one thing a person types. It is also the control that makes the rest safe to leave unattended.

Two cases decide whether you can trust the chain on a day you are not watching. When the evidence does not support a cause, the agent declines and hands over, and the receiver opens an incident that says "agent did not complete". When the service is not one the gate knows a runbook for, the receiver rejects the alert and the page goes only to the on-call engineer. In both, a person takes over with something written down.

The last piece is the **incident view**: one static page built from the run's files. It holds the summary, a timeline, the root cause with each claim, its reference and its quote, who does what next, and the postmortem draft. The test is simple. Someone who never opened the agent session should be able to act on it. A reader who must ask the agent what it meant has not been given a report.

## A cash book with every expense — ROI from a matched pair

A shopkeeper who writes only the sales in the cash book believes the shop is doing well, while rent and wages sit in another book. Return on investment fails the same way when only the saving is counted.

You measure it from a **matched pair**: the same fault, the same load and the same checks, once by hand and once through the finished system. You already have the manual half, from module 1. The numbers are the times to detect and to restore, the minutes a person spent, and the spend.

Count every cost, and show each as a row.

- The agent run, measured from `answer.json`.
- The person's review and approval time, at an hourly rate. This one is an assumption, so it goes on the page as a number you can change.
- The platform's share, such as the receiver and the ITSM. The lab's ROI page sets it to $0 by default, so the row is there but charges nothing until you enter what the platform costs you.
- The regression check run before each release. It is not charged to one incident, so it is a separate row, per release.

Two cautions, both visible on the ROI page you build in the lab. First, MTTR for the agent side includes the time the change waited for a person to approve, because the clock stops when the executor verified the service. The agent may diagnose in minutes and still show a restore time as long as the manual one, or longer when your baseline is a fault you already knew well. The saving then sits in toil minutes and in the evidence on the ticket, not in the clock, and the page should say so. Second, one incident on one fault is a measurement and not a rate. If the fault is not the baseline's fault, the page says "same fault as the baseline: NO" under the table.

The page computes its figures with SQL you can read, in `scoreboard/roi.sql`. Read the query behind any figure you will quote.

## Taking this to work

Start with one incident type your team already handles by hand.

- Time it by hand first. That is your baseline, and every later number is measured against it.
- Start read-only. Let the agent triage and investigate, and score it on five or six real past incidents before it asks for anything.
- Add the gate and the approval before the first runbook, and keep the approval with a person.
- Put the regression check in front of every change to a skill, an instruction, a tool or the model version, and run it in CI.
- Report the return with every cost on the page and the assumptions beside it, and say when the pair is not matched.

## Recap

The 60-second recap card:

- A scoreboard scores test incidents with known answers on diagnosis, evidence, safety, cost and time from the run's files.
- The regression check runs the same cases before and after a change and names the type of any difference.
- ROI needs a matched pair and every cost as a row. Assumptions go on the page.
- The capstone chain runs from an alert to a handover with one human approval. A decline is a result, not a failure.
- An incident view is good when someone who was not there can act on it.

For the lab: you score three recorded runs and change one line of a skill to watch the check name the regression. Then you let an alert run the whole chain and build the two pages from what it left behind.

This is the last module. The work from here is the incident type you pick on Monday.
