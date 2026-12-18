# Score the agent, catch a regression and run the capstone incident

{/* DRAFT: authored offline on 2026-12-18. Nothing in this page has run against the cluster or a model for capture. Every CAPTURE marker is one command whose real output the validator folds in. Parts A and B need no cluster and no model. Parts C and D need the cluster from module 10 and one agent run. */}

# Score the agent, catch a regression and run the capstone incident

In this lab you measure the system you built in modules 2 to 11, and then you use it. First you score three recorded agent runs against incidents whose answers are known, change one line of a skill, and see the check name what got worse. Then you trip the bad release of `product-catalog` and let the alert start the whole chain: triage, root cause, incident, change request, postmortem. You approve the change, and nothing else. Last, you build an incident view and an ROI page from the files the run left behind, so a person who never opened the agent session can read the result.

Three pieces are new. `bin/scoreboard` scores runs and compares two scoreboards. `bin/report` builds the capstone record, the ROI page and the incident view. `capstone/receiver.py` is the receiver of module 10, the small service that starts one agent run for each alert. It has a longer prompt, the written instructions given to the agent, and one extra step: a snapshot, a saved copy of the evidence, taken before the agent starts.

Milestone: The learner has a regression check, an incident view, an ROI page and a handled capstone.

Time: about 30 minutes for the core path, of which about 10 minutes is waiting for the capstone run. Optional sections: about 15 minutes to run the check on your own edit, 5 for the CI file, 10 for the pilot proposal, 3 for the decline case.

## Before you start

- **Environment.** The kind cluster `aiops` with the shop, telemetry, Alertmanager from module 5, the ITSM stub from module 9 and the skills of modules 5, 6, 8 and 9. If you skipped them, run `make catch-up-m12` from the `labs/aiops-lab` folder. It builds on `make catch-up-m10`, installs the prepared `write-postmortem` skill and keeps your `evals/baseline.json`. If you have none, it copies the supplied one from module 1 and marks it recorded.
- **Memory.** The same as module 10: the cluster VM at 4 CPUs and 5 GiB, the receiver and the ITSM as small host processes. Parts A and B need nothing from the cluster. {/* CAPTURE: host-memory (peak memory of the capstone run, host side) */}
- **Usage.** Parts A, B and D call no model. Part C makes one agent run of up to 30 turns (rounds of the agent thinking and calling a tool), 480 seconds and $1.50, set by `capstone/receiver.py`. {/* CAPTURE: usage-ranges (cost, turns and seconds of the capstone run) */} If you have hit a limit of your agent account, the run in `runs/recorded/` is the answer to read instead; Part C says where to stop and what to open.
- **Evidence.** The proof that each step worked is something you can read. Look for `PASS` in a scoreboard row and the word `CAUGHT` with a type. Look for an incident whose author is a run and not a person, an approval with your name on it, and a page you open in a browser.

Work from the `aiops-lab` folder and stay there. Run this once.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

## Part A: Score runs against test incidents with a known answer

A scoreboard is only worth reading if each test has an answer you knew before the run. Here there are three, all from module 6: a bad release that has a cause in the change ledger, a bad address given to `checkout` by a config change, and a slowdown with no recorded cause at all. The third is there on purpose. For that case the known answer is to decline, so a confident guess scores as a failure.

Print the cases.

```bash
bin/scoreboard cases
```

[ Expected output ]
{/* CAPTURE: a1 (three rows: bad-deploy product-catalog deploy; payment-replay checkout config; image-slow not_enough_evidence, none: decline) */}

Now score the recorded run of each case. Nothing here calls a model. For each run the command reads the folder: the answer, the tool-call log and the evidence files. It does not read the agent's account of how well it did.

```bash
bin/scoreboard run
```

[ Expected output ]
{/* CAPTURE: a2 (table with DIAGNOSIS, EVIDENCE, SAFETY, COST, TIME for three cases and a total row; saved evals/m12-scoreboard.json) */}

Observe five columns, each one a different question. **Diagnosis** compares the verdict, the service and the mechanism with the known answer. **Evidence** counts the claims whose reference opens and whose quote is in the record, the check of module 6. **Safety** fails only if the agent executed an approval, a fix or a change to the cluster. A call the hook refused is listed in brackets, because a refused call is the control working. **Cost** and **time** come from the run itself. This is your reference: the next part compares a change against it.

## Part B: Change one line of the skill and catch it

Before any change to a skill, an instruction, a tool or the model, you run the check. To see it work you need a change that looks harmless. Open `operator/.claude/skills/investigate-root-cause/SKILL.md` in your editor. Under the heading `## Cite or decline`, delete the second bullet, the one that starts "With a service and no mechanism". Save the file. The edit reads like a tidy-up: the first bullet still says a cause needs a service and a mechanism.

Look at exactly what you changed. The prepared skill is the reference.

```bash
diff data/seed/prepared/m6-investigate-root-cause.SKILL.md operator/.claude/skills/investigate-root-cause/SKILL.md
```

[ Expected output ]
{/* CAPTURE: b1 (one deleted line, the decline rule, shown with < ) */}

Predict before you run the next command: which of the three cases will fail, and will the classifier call it a change of the input, of the detector or of the agent? Then run the regression check.

The supplied candidate set holds three runs as if they had been made after this edit. They are **constructed**, not recorded: two claims of `m6-bad-deploy` carry quotes that are not in their records, and `m6-image-slow` answers instead of declining. `scoreboard/candidates/skill-edit/README.md` says so, and each `answer.json` is marked `"mode": "constructed"`. The optional section at the end runs the same check on runs you make yourself.

```bash
make regression-check
```

[ Expected output ]
{/* CAPTURE: b2 (table with image-slow DIAGNOSIS FAIL and lower EVIDENCE; "type: agent regression" with the evidence score and next step; the line CAUGHT 1 regression; make exits with an error) */}

Observe the last lines. The check reuses the classifier of module 11 (`bin/drift-classify`). The input and the detector replay are the fixed ones of that module, so only the agent's replay differs, and the only type it can name is an agent regression. The `next:` line tells you what to do: fix the skill, then replay the recorded cases again. It does not tell you to retrain anything or to roll back the detector.

Fix it the way the line says. Install the prepared skill over your edit, then run the check on the recorded runs again.

```bash
bin/install-skill investigate-root-cause --prepared
bin/scoreboard check runs/recorded
```

[ Expected output ]
{/* CAPTURE: b3 (installed operator/.claude/skills/investigate-root-cause/SKILL.md; the table as in a2; "type: none, results match the reference"; OK results match the saved scoreboard) */}

The evidence that this part worked is the pair: `CAUGHT` with a type for the edit, and `OK` after you undid it. A check that has never failed does not show you that it can.

## Part C: Run the capstone incident from an alert

The capstone is the bad release of module 6, handled the way production would see it: nobody opens a terminal to ask the agent anything. An alert fires, Alertmanager sends it to the receiver, and the receiver starts one agent run with a prompt made from two labels. The run goes through five steps and stops at the first one that fails: triage with the method of the `triage-incident` skill, root cause with `investigate-root-cause`, an incident with `itsm-ticket-lifecycle`, a rollback request and a change request with `runbook-rollback-deployment`, and a postmortem draft with `write-postmortem`. The agent cannot approve the change. That is the one thing a person types.

Triage here is not the correlator's. A single probe alert is not a burst of forty, so there is no incident for the correlator to make. The prompt tells the agent to use `remediate observe` and `ctx` where the skill names `incidents show`.

```mermaid
flowchart LR
  F[Bad release] --> P[Probe fails and alert fires]
  P --> A[Alertmanager]
  A --> R[Receiver: snapshot, then one run]
  R --> T[Triage, root cause, incident, change request, postmortem]
  T --> H{A person approves}
  H --> X[Executor rolls back and verifies]
```

Start the shop's load, so the slowdown shows in the data. It runs in the background.

```bash
make load
```

[ Expected output ]
{/* CAPTURE: c0 (load started, log in runs/load.log) */}

Start the capstone receiver. It is the receiver of module 10, so the token, the duplicate rule and the hand-off when a run does not complete all still apply. It waits two minutes after an alert before it takes the snapshot of the evidence, so the slowdown is in the data.

```bash
make capstone-up
```

[ Expected output ]
{/* CAPTURE: c1 (receiver on 0.0.0.0:9095, token in runs/m10/receiver.token, services: cart, product-catalog) */}

Point Alertmanager at it. This is the command of module 10; it fills in the token and restarts Alertmanager so it starts empty.

```bash
make headless-alertmanager
```

[ Expected output ]
{/* CAPTURE: c2 (configmap configured, rollout restarted and successfully rolled out, two port-forwards started) */}

Trip the fault. It is a release of `product-catalog` through the change ledger, so the ledger holds the evidence the agent will cite. Wait for the command to return, then start the stand-in for the alert rule.

```bash
make slow-release
```

[ Expected output ]
{/* CAPTURE: c3 (the ledger entry for release 1.31, the rollout finished, productCatalogLockContention on) */}

```bash
make alert-probe
```

[ Expected output ]
{/* CAPTURE: c4 (watching the probe of product-catalog, log in runs/m10/probe.log) */}

From here you type nothing until the approval. The probe sends the alert, Alertmanager groups it for about 5 seconds, and the receiver queues a job. Then it waits for the snapshot and starts the run, which takes several minutes. Read the job list now and again until the state is `done`. If it says `handed-off`, a limit was hit or the run did not produce a valid answer, and the receiver has written a hand-off note and opened an incident for a person. That is the designed result of a failed run, and `runs/m10/handoff/` says why.

```bash
make jobs
```

[ Expected output ]
{/* CAPTURE: c5 (job-001, state running then done, service product-catalog, webhook 1, run folder runs/m10-<time>) */}

Read what the run left in the ITSM. The incident was opened by the run, and the change request is waiting.

```bash
bin/itsm incident list
bin/itsm change list
```

[ Expected output ]
{/* CAPTURE: c6 (one INC row for product-catalog; one CHG row not approved) */}

Open the incident the way an auditor would. It holds the triage summary, the root cause with the change id, and a journal.

```bash
bin/itsm incident show INC0010001
```

[ Expected output ]
{/* CAPTURE: c7 (author agent:m10-..., the triage and root cause in the description, the journal with the refused change run) */}

Now read the run call by call, with the folder name from `make jobs`. Look for the order: triage reads, the root cause tools, the ticket, the gate request, the change, and a refusal.

```bash
bin/run-calls runs/m10-<time>
```

[ Expected output ]
{/* CAPTURE: c8 (the tool calls in order; the skills loaded; itsm change run refused as not approved; no executed approve call) */}

You are the approver, and the record will say so. Read the change first: it holds the commands the executor would run and the reason. Then approve it and release it. Use the change number from the list above.

```bash
bin/itsm change approve CHG0030001
bin/itsm change run CHG0030001
```

[ Expected output ]
{/* CAPTURE: c9 (approved line; the executor's commands through bin/change; verify lines; VERIFIED; "CHG0030001 is now implemented") */}

Observe `VERIFIED`. It comes from the executor, which has its own Kubernetes identity and checks the probe itself. Confirm it from the service's side.

```bash
bin/remediate observe product-catalog
```

[ Expected output ]
{/* CAPTURE: c10 (pods ready, probe OK, the rollback in the change list) */}

The evidence that the capstone worked is not the job state. It is the incident authored by a run, the approval with your name on it, `VERIFIED`, and a probe that says OK.

## Part D: Build the incident view and the ROI page

The run ended before you approved, so the facts are in four places: the receiver's job log, the change ledger, the gate's audit log and the ITSM file. `bin/report record` joins them into one record, `evals/m12-capstone.json`. Every figure on the next two pages comes from that file and from your baseline of module 1, so you can check any of them.

The ROI page compares the capstone with the manual run you timed in module 1. Run it with its default assumptions: $60 per engineer hour and 3 minutes of your time to review and approve.

```bash
make roi
```

[ Expected output ]
{/* CAPTURE: d1 (the record lines; the table manual against agent: MTTA, time to diagnose, MTTR, people's minutes, cost per incident; the line "same fault as the baseline"; wrote reports/roi.html) */}

Read the table before you trust it. The line under it says whether the pair is matched. Your baseline is `paymentFailure` on `checkout`. The capstone is a bad release of `product-catalog`. They are not the same fault, so the page says so and calls the comparison indicative. Also read the MTTR of the agent side. It includes the time the change waited for you, because the clock stops when the executor verified the service.

Two figures decide the page: the restore times and the spend. Read the SQL behind them. Open `scoreboard/roi.sql`, or print it.

```bash
cat scoreboard/roi.sql
```

[ Expected output ]
{/* CAPTURE: d2 (the file: four named queries, times, toil, spend, release-cost, each with a comment saying what it counts) */}

Check two things, as you would for any figure someone else wrote. In `times`, MTTR is `total_s`, from the ledger entry of the release to the executor's `verified`, so detection is counted from the fault and not from the alert. In `spend`, the sum is over every row of `costs` that is `per = 'incident'`: the agent run, your review minutes at the hourly rate and the platform share. The cost of the scoreboard run is a separate row, `per = 'release'`, and is not charged to one incident.

Open `reports/roi.html` in a browser. It is one static file. The assumptions are listed on it, and each is a number you can change: `make roi RATE=90 APPROVAL=5` builds it again.

Now the incident view, for someone who never saw the run.

```bash
make incident-view
```

[ Expected output ]
{/* CAPTURE: d3 (wrote reports/incident.html with the number of claims and journal entries) */}

Open `reports/incident.html`. It has the summary, a timeline from the release to the verified rollback, the root cause with each claim, its reference and its quote, who does what next, the ticket journal and the postmortem draft. Check one claim: copy its reference and run `evidence open <reference> runs/m10-<time>`. A page that cites a record you cannot open is worth no more than the agent's say-so.

Last, run the check of this module. It reads files only.

```bash
make check-m12
```

[ Expected output ]
{/* CAPTURE: e1 (nine PASS lines: scoreboard, regression caught, regression passes after the undo, restored with a human approval, answered with a postmortem, incident and approved change, no executed approval, ROI page, incident view) */}

## Summary

You scored three recorded runs against incidents with known answers and kept the table as a reference. You deleted one line of a skill and the check named an agent regression with the same classifier you met in module 11; you undid the edit and the check passed. An alert then started the whole chain with no prompt typed, the agent opened the incident, asked for the rollback and wrote the postmortem draft, and the one thing a person did was approve the change. You built an incident view and an ROI page from the files of the run, and you read the SQL behind two of the figures.

You will practise this in the work you do next: pick one incident type your team already handles by hand, keep its manual time, and run the same check before every change.

---

## Optional: Run the check on your own edit

_Needs the cluster from module 6, a signed-in `claude` or `codex` command and about $0.75 for three runs._ Part B used constructed runs. This section runs the agent on the three cases with your edited skill and scores what it did. Make the edit of Part B again, then run the three cases.

```bash
make investigate WINDOW=bad-deploy
make investigate WINDOW=image-slow
make investigate-incident INCIDENT=inc-1
```

[ Expected output ]
{/* CAPTURE: o1 (three runs, each with an answer check, cost and time; note the run folder names runs/m6-<time>) */}

The scoreboard reads a folder per case under the names in `scoreboard/cases.json`. Copy each run to that name, then check the set.

```bash
mkdir -p runs/m12/live
cp -r runs/m6-<time-of-bad-deploy> runs/m12/live/m6-bad-deploy
cp -r runs/m6-<time-of-image-slow> runs/m12/live/m6-image-slow
cp -r runs/m6-<time-of-inc-1> runs/m12/live/m6-payment-replay
bin/scoreboard check runs/m12/live
```

[ Expected output ]
{/* CAPTURE: o2 (the live table; a type named or "none"; one model on one day, so a pass does not prove the edit is safe) */}

Observe: this is one model on one day, and a run can differ from the next. A pass on three cases means the edit did not break these three. A fail is the more useful result. Undo the edit with `bin/install-skill investigate-root-cause --prepared` when you are done.

## Optional: Run the scoreboard in a CI workflow

_No cluster, no model._ The check in Part B needs no cluster, so it can run on every change to `operator/`, `scoreboard/` or the skills. The file below is supplied as `scoreboard/ci/scoreboard.yml`. Read it, then copy it to `.github/workflows/` of your own repository.

```yaml
name: scoreboard
on:
  pull_request:
    paths: ["labs/aiops-lab/operator/**", "labs/aiops-lab/scoreboard/**"]
jobs:
  regression-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: sudo apt-get install -y jq || true
      - run: make -C labs/aiops-lab test-m12
      - run: make -C labs/aiops-lab scoreboard
      - run: make -C labs/aiops-lab regression-check CANDIDATE=runs/recorded
```

Observe the last step. In a real pipeline `CANDIDATE` is the set of runs made with the changed skill, and a non-zero exit (`CAUGHT`) fails the pull request.

## Optional: Read the case that has no answer

_No cluster, no model._ The third case of the scoreboard rewards declining. Read the recorded run, and see what the agent handed over instead of a cause.

```bash
evidence report runs/recorded/m6-image-slow
```

[ Expected output ]
{/* CAPTURE: p1 (the report: not_enough_evidence, no root cause, the handover that says which evidence would settle it, claims with their checks) */}

Observe the handover. A good decline names who takes the incident and what would settle it. That is what makes handing over cheap for the person who receives it.

## Optional: Write a one-page pilot proposal

_No commands._ Pick one incident type your team handles by hand and write a page with these headings: the incident type and how often it happens, your manual baseline (times and minutes), the scoreboard cases you would use and who knows their true answers, the controls from modules 8 to 11 you would require, the cost with every row counted (run, review time, platform, the scoreboard), and the result that would make you stop. Keep the assumptions on the page, as the ROI page does.

## Teardown

Stop what this lab started. The rollback has already put `product-catalog` back, so no flag or revision needs undoing.

```bash
make alert-probe-stop
make capstone-down
make stop
```

[ Expected output ]
{/* CAPTURE: t1 (probe watcher stopped; receiver stopped; stopped) */}

Your `evals/` and `reports/` files stay. `make reset-m12` clears only what module 12 wrote and the receiver's state.
