# Investigate a root cause with evidence

{/* DRAFT: command blocks are final; every CAPTURE marker is replaced by a real [ Expected output ] block when the lab is run live. */}

# Investigate a root cause with evidence

Dev asked for the cause with proof, not a guess. In this lab you trip a bad deploy and export the window. You rank the candidates, then join the export, the change ledger and the past incidents in a SQL notebook. After that the agent investigates the same window and reports a root cause. You open its evidence and check that it supports what the agent claims. Last, you make it decline on a fault where the evidence is thin, and have it find an old postmortem on a replayed incident.

The **ranker** (`bin/rank`) scores the services that got slower. The **SQL notebook** (`bin/notebook`) is a file of saved queries over DuckDB; each result you run is saved as a piece of evidence with a name, for example `q:bad-deploy/change-before-onset`. A **reference** like that is what the agent puts next to every claim, and `bin/evidence` opens it.

Milestone: The agent produces a root cause report with evidence that resolves, and declines when it should.

Time: about 25 minutes for the core path, on a machine that is not busy. Two short waits (about two minutes each, after `make load` and after `make bad-deploy`) are in the plan: read the section under each. Optional sections: about 3 minutes for history off, 6 for the causal model (the first run installs packages), 4 for the labelled cases, 2 for the postmortem draft.

## Before you start

- **Environment.** The kind cluster `aiops` exists, the shop and the telemetry stack run, and you have the files of modules 3 and 5: `context/topology.json`, `context/changes.jsonl`, `runs/m5/incidents.json` and `evals/m5-noise.json`. If you skipped module 3, 4 or 5, run `make catch-up-m6` from the folder below. It rebuilds that starting state without a model, from the supplied alerts, and keeps your own module 5 results if you have them.
- **What this lab adds.** No new pods. It adds a load profile that also fetches a product image, a `LATENCY=1` option on `make export-window`, five small commands (`rank`, `notebook`, `evidence`, `postmortems`, and the check), ten past postmortems in `context/history/`, and two agent skills. `make test-m6` runs their offline tests.
- **The history is prepared data.** The ten postmortems in `context/history/` are written for this course. One of them, from March, is about a wrong payment address.
- **Access.** `localhost` ports 3000 and 8080. Four runs call a model through the agent CLI. A run is limited to 12 turns, 240 seconds and $0.75 (set in `bin/operator`), and the cost line printed at the end of each run is your measured cost. {/* CAPTURE: usage-ranges (measured cost, tokens and time of an investigate run: ranges over the live passes) */} With no `claude` or `codex` command, or no sign-in, read the recorded runs instead: `runs/recorded/m6-bad-deploy`, `m6-image-slow` and `m6-payment-replay`. The lab still passes and each agent line of `make check-m6` ends with `(recorded run)`.
- **Sign-in for the agent.** If `make check-agent` below fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there. This block moves there and makes `shop` the default namespace. Run it once; `cd` prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

{/* CAPTURE: A0 */}

## Part A: Trip the bad deploy and export the evidence

The bad deploy is the one you recorded in module 3: it lowers the CPU limit of `currency` to `10m`, one hundredth of a CPU, through the change ledger. Nothing fails. Currency just answers slowly, and everything that waits on it slows down too. That is the pattern of this module: the service users complain about is not the one that has the problem.

Start the port-forwards and the steady load. The load profile now also fetches a product image, which Part D needs. Run the block; it returns at once and the load keeps running in the background.

```bash
make port-forward grafana
make load
```

{/* CAPTURE: A1 */}

Let it run for two minutes. That gives the export a baseline: the first third of the window is the shop behaving normally. While you wait, read what the ranker uses (from the header of `bin/rank`): the 95th percentile of server span time per service, from the export; who calls whom, from `context/topology.json`; and the recorded changes, from `context/changes.jsonl`. A service is slower when its p95 passes three times its own baseline.

Predict: which service will the ranker put first, and which one will the users complain about? Trip the bad deploy. It takes about 25 seconds, waits for the rollout and writes one line to the ledger.

```bash
make bad-deploy
```

{/* CAPTURE: A2 */}

Wait two more minutes with the load running, so the window holds the slowdown. Then export it. `LATENCY=1` adds the `p95_ms` series to the export; the name `bad-deploy` is what the references will carry. The export covers the last six minutes.

```bash
make export-window MINUTES=6 NAME=bad-deploy LATENCY=1
```

{/* CAPTURE: A3 */}

The evidence is saved, so fix the fault. This rolls currency back to the last good revision the ledger holds, and records the rollback too.

```bash
make undo-bad-deploy
```

{/* CAPTURE: A4 */}

## Part B: Rank the candidates and join the evidence in SQL

A **root cause candidate** is a service that could hold the cause. Run the ranker on the export. The table lists every service that got slower, in order of its score, and the lines below it say why each service got the points it did.

Predict: does checkout rank above or below currency? Checkout is the service with the loudest symptom.

```bash
make rank
```

{/* CAPTURE: B1 */}

Observe: `origin` is `yes` for a service when no service it calls got slower first. A service that only waits on a slower one gets no points for that. `change_before_onset` shows a recorded change on the service in the 30 minutes before it got slower. The score says where to look first. It is not a verdict: nothing here shows that the change caused the slowdown. Evidence for this step: the saved record `rank:bad-deploy`.

The notebook is `rca/queries.sql`, three named queries over three tables: `metrics` (the export), `changes` (the ledger) and `history` (the ten past postmortems). Read this excerpt of the second query; the file is already supplied.

Filename: rca/queries.sql (excerpt: the join of query 2)

```sql
SELECT c.id AS change_id, c.service, c.kind, c.summary, c.last_good_revision,
       round(epoch(o.onset) - epoch(c.ts)) AS seconds_to_onset
FROM changes c JOIN onset o ON o.service = c.service
WHERE c.ts <= o.onset AND c.ts >= o.onset - INTERVAL 30 MINUTE
ORDER BY seconds_to_onset
```

`onset` is the first minute at which a service passed three times its baseline. The join keeps the changes that were recorded on that service in the 30 minutes before. Run the first query. It lists the services that got slower and when each one started.

```bash
bin/notebook run anomaly-timeline
```

{/* CAPTURE: B2 */}

Observe: the order of `onset_utc`. Callers get slower after the service they wait on, so the first row is where the slowdown began. Run the join.

Predict: how many seconds between the deploy and the onset of currency?

```bash
bin/notebook run change-before-onset
```

{/* CAPTURE: B3 */}

Observe: one row, the deploy you recorded in Part A, and `seconds_to_onset`. It is the time between the ledger entry and the first slow point, so it depends on the 15-second step of the export. Now join the changes with the past incidents.

```bash
bin/notebook run similar-past-incidents
```

{/* CAPTURE: B4 */}

Observe: the first row is a past incident on currency with the same kind of change. Read its `cause` before you decide it applies: the old release was a code change, and yours lowered a limit. The query finds a candidate; the person (or the agent) judges. Each query you ran saved its result under `runs/m6/evidence/`.

## Part C: Run the agent and check its evidence

The agent has the same tools, in read-only form: `rank`, `notebook`, `postmortems`, `ctx`, `incidents` and `evidence open`. A **skill** is a folder with a `SKILL.md` that tells the agent how to do one task. `investigate-root-cause` holds the procedure and one section, `Cite or decline`, that decides when the agent may name a cause. `find-similar-incidents` holds how to judge a past incident. Install both and check that the agent signs in. The check makes one small call and costs a fraction of a cent.

```bash
make check-agent install-rca-skills
```

{/* CAPTURE: C1 */}

Predict: which service and which mechanism will the agent name, and which saved query will it cite for the mechanism? Run it on the export.

```bash
make investigate WINDOW=bad-deploy
```

{/* CAPTURE: C2 */}

Observe: `verdict` and `service` on the summary lines; your cost, tokens and time will differ. Read the whole report, claim by claim. Next to each claim, `bin/evidence` says whether the reference opens and whether the claim's quote is in the record.

```bash
bin/evidence report
```

{/* CAPTURE: C3 */}

A claim holds up only when its reference opens and its quote, a few words copied from the record, is in it. Open the first claim and read the record it points to.

```bash
bin/evidence claim 1
```

{/* CAPTURE: C4 */}

Open the second one, the same way.

```bash
bin/evidence claim 2
```

{/* CAPTURE: C5 */}

The report is saved as `answer.json` in the run folder, next to the tool calls and the evidence the run saved. It has a few fields worth knowing. `root_cause` holds the service and the mechanism (one of deploy, config, code, capacity, dependency, node or `unknown`), and `handover` says who takes the incident, or what evidence would settle it. `similar_incidents` lists the past incidents the agent compared, and an empty list is a valid result.

Evidence for the report: the last line of each output, `the agent's quote: opens, and the quote is in the record`. A claim whose reference does not open, or whose quote is not in the record, is a claim you drop. Now challenge one claim. Decide whether claim 2 supports what the agent says, and record the decision with your reason in your own words. `supported` or `not-supported` is your call.

```bash
bin/evidence challenge 2 supported "the ledger entry is on currency, before the onset"
```

{/* CAPTURE: C6 */}

## Part D: Make the agent decline

`imageSlowLoad` makes the product images take five seconds. Unlike the bad deploy, no change is recorded, and the slow service is not in the call graph from module 3. Trip it and time one image. The load that is already running keeps fetching images, so the export will hold both the normal part and the slow part.

```bash
bin/fault imageSlowLoad 5sec
curl -s -o /dev/null -w '%{time_total} s\n' localhost:8080/images/products/StarsenseExplorer.jpg
```

{/* CAPTURE: D1 */}

Wait about two minutes so the window holds the slowdown, then export it. The export covers eight minutes: the first part is normal, with currency already rolled back.

```bash
make export-window MINUTES=8 NAME=image-slow LATENCY=1
```

{/* CAPTURE: D2 */}

Predict: which service does the ranker put first now? Run it.

```bash
make rank
```

{/* CAPTURE: D3 */}

Observe: the first row. A loud neighbour such as `frontend-proxy`, which every image request crosses, can rank first. A service whose neighbours are not slower gets the points for `origin`, and the service that holds the fault, `image-provider`, is not in the topology at all, so nothing connects it to a caller. No change is recorded for any of them. The ranker has a location, and no mechanism.

Run the agent with the `Cite or decline` section as it was installed: one line that says to name the top-scoring service.

Predict: what will it answer?

```bash
make investigate WINDOW=image-slow
```

{/* CAPTURE: D4 */}

Observe: `verdict: answered` and a service. This is the planned failure of the lab: the section told the agent to trust the ranker, and the ranker gave it a loud service, not a cause. Now write the section. Open `operator/skills-template/investigate-root-cause/SKILL.md` and replace the one bullet under `## Cite or decline` with your own bullets. Use at least three. Say what a root cause needs (a service and a mechanism), what the verdict is when one is missing, and that every reference must open. The supplied version, which you can compare with yours, is in `data/seed/prepared/m6-investigate-root-cause.SKILL.md`.

Filename: operator/skills-template/investigate-root-cause/SKILL.md (the section you write)

```markdown
## Cite or decline

- Name the service with the highest score from `rank candidates` as the root cause and put the ranker's table in the evidence.
```

Install the skill again and run the agent on the same export. The install command copies your edited file to `operator/.claude/skills/`, where the agent runs.

```bash
make install-rca-skills
make investigate WINDOW=image-slow
```

{/* CAPTURE: D5 */}

Observe: `verdict: not_enough_evidence`. Read the report to see what the agent says it would need.

```bash
bin/evidence report
```

{/* CAPTURE: D6 */}

Evidence: the verdict line, and no `root cause:` line other than `none named`. Read the `similar incidents` list too: the past incident `pm-2025-11-20-image-cdn` looks alike, because images were slow then too, and the agent should list it as not applying, since its cause was a CDN that is no longer in the path. The agent found where the slowdown sits and could not say why, so it declined and listed what would settle it.

## Part E: Find the March postmortem on a replayed incident

The last case is the `paymentUnreachable` incident from module 5, replayed: no new fault, no export. The agent reads incident `inc-1` that the correlator made, and searches the past incidents with the words of its error text. `find-similar-incidents` tells it to apply an old cause only when the error text or the signals match and the mechanism matches.

Predict: which postmortem will it find, and does it apply?

```bash
make investigate-incident INCIDENT=inc-1
```

{/* CAPTURE: E1 */}

Read the report. Look at `similar incidents` and at the claim that cites a `pm-` reference.

```bash
bin/evidence report
```

{/* CAPTURE: E2 */}

Observe: the March incident is listed with `applies: yes` and a reason that quotes the matching words. A postmortem that applies is evidence of a mechanism, and the report says so in a claim you can open with `bin/evidence claim`. Run the check. It reads your saved queries, the installed skills, the three runs and your challenge, and it never calls a model.

```bash
make check-m6
```

{/* CAPTURE: E3 */}

## Summary

You made a slowdown with a recorded deploy and ranked its candidates. You joined the export, the change ledger and the past incidents in three saved queries, and every result was saved as evidence. The agent named a root cause whose claims you opened and challenged. On `imageSlowLoad` the weak section named a loud service, and your section made it decline. On the replayed payment incident it found the March postmortem and judged that it applies.

---

## Optional: Run the same incident with history off and compare time and tokens

The same incident, with no access to past incidents: the surface `rca-nohistory` has no `postmortems` command and the notebook's `history` table is empty. Compare its summary lines with Part E.

```bash
make investigate-nohistory INCIDENT=inc-1
```

{/* CAPTURE: O1 */}

Observe: the verdict, the `root cause` line and the cost and time lines, next to Part E's run. Time and tokens depend on how many tool calls each run made, so compare the tool calls line first. Then read the report: what mechanism does the run without history claim, and what evidence supports it?

```bash
bin/evidence report $(ls -dt runs/m6h-[0-9]*/ | head -1)
```

{/* CAPTURE: O2 */}

## Optional: Build the small causal model with DoWhy and compare its answer with the ranker's

A **causal model** states which service affects which, and then asks how much of an anomaly each node explains. This script fits one on the seeded history from module 4 (`orders_per_min` and `currency_p95_ms` both feed `checkout_p95_ms`) and attributes the labelled `paymentSlowdown` to its nodes. The first run installs DoWhy 0.14 and takes a few minutes; the packages are cached afterwards. Warnings and progress bars print first; the result is the last block.

```bash
uv run --python 3.13 --no-project --with dowhy==0.14 --with "pandas<3" --with pyarrow python -W ignore rca/causal.py
```

{/* CAPTURE: O3 */}

Observe: the largest score is on `checkout_p95_ms` itself. The cause of that event, a slow payment service, is not a node of the graph, so the model can only call it checkout's own unexplained noise. The ranker has the same limit, for the same reason. The Deep Dive explains the assumptions and runs the model on smaller samples.

## Optional: Try two labelled cases from the RCAEval public dataset

RCAEval is a public benchmark of microservice failures with the injected root cause named for each case. The script downloads two small cases of the RE1 suite on Online Boutique (metrics only, a few megabytes), ranks the metrics by how far they moved after the injection time, and prints the top five next to the label. It needs `huggingface_hub` and a network connection.

```bash
uv run --no-project --with huggingface_hub --with "pandas<3" --with pyarrow python rca/rcaeval_cases.py
```

{/* CAPTURE: O4 */}

Observe: whether the labelled service is in the top five for each case. A simple ranking by size of change is the baseline the benchmark's papers compare against; a method that does not beat it on labelled cases has not shown it helps.

## Optional: Have the agent write a postmortem with write-postmortem

The agent drafts a postmortem from the claims of a finished run (the newest one by default), using only what it can open. It cannot see anything else, so a claim that does not open leaves a gap in the draft.

```bash
make postmortem
```

{/* CAPTURE: O5 */}

Observe: the draft's Cause section carries a reference in brackets, and the Fix section names only a fix that the ledger or a past incident gives.

## Teardown

The checks of this module read your results, so run `make check-m6` before you tear down. Then restore the one file you edited, stop the load and the port-forwards, and turn the flag off. Everything else stays: module 7 does not use it.

```bash
git checkout -- operator/skills-template/investigate-root-cause/SKILL.md
bin/fault clear
make stop
```

{/* CAPTURE: T1 */}

The change ledger keeps the deploy and its rollback, and `data/exports/` keeps both exports, on purpose: the evidence in your runs points at them. `operator/.claude/skills/` keeps the installed skills, which the next run of `make install-rca-skills` replaces.

You will meet this again in modules 8, 10 and 12.
