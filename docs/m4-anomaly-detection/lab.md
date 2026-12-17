# Detect a memory leak and start an agent run

{/* DRAFT: not validated live */}

# Detect a memory leak and start an agent run

Priya's pager fires every Monday morning when traffic is normal, and it missed last month's slow memory leak on the email service. In this lab you measure why, using a labelled 14-day history, then watch a detector catch a real leak on the shop and start an agent run on its own. You finish by running a harmless deploy, and deciding what the detector should do about it.

A **finding** is the detector's hand-off to the agent: one abnormal signal on one service, in a fixed format. It matters at work because a detector that cries wolf gets muted, and a detector that stays silent on a leak gets you the page at the worst time. Precision and recall put numbers on both.

Milestone: A detector raises a finding for a real fault, stays quiet on the Monday peak, and starts an agent run.

Time: about 25 minutes for the core path, on a machine that is not busy. Optional sections: about 5 minutes for the isolation forest, about 8 for the shipping slowdown, about 5 for log templates, about 5 for sensitivity.

## Before you start

- **Environment.** The kind cluster `aiops` exists, the shop is running (14 pods), and the agent's read-only identities from module 3 exist. If you skipped module 3, run `make catch-up-m4` from the folder below. It rebuilds that state and keeps your own results in `evals/`.
- **Shell.** Use the Bash or zsh terminal where `make check-tools` passed. The detectors in Part A and Part D run on your machine from files, with `uv`, and need no cluster. The first run downloads a few Python packages, so it needs the network once.
- **Access.** Parts B, C and D call a model through the agent CLI. With no `claude` or `codex` command, or no key, every run is replaced by a recording in `runs/recorded/`, and the lab says where to read it.
- **Cost.** A model run is limited to 12 turns, 240 seconds and $0.75 (set in `bin/operator`). The runs of this lab measured: {/* CAPTURE: usage-note */}. Use the smallest model your account offers. The agent reads a few lines and answers in a fixed format, so a larger model adds cost and no accuracy. The model is chosen in `operator/agent.env`, not in this lab.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there. Run this once. It prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

## Part A: Score a static threshold and a seasonal baseline

The history is **synthetic**: 14 days of four series, one point every 15 minutes, generated from a fixed seed so every learner gets the same numbers. It lives in `data/seed/metrics-14d.parquet`, a column-oriented file that DuckDB reads directly. Start by looking at what is in it.

```bash
duckdb -c "select series, count(*) as points, min(ts)::date as first_day, max(ts)::date as last_day from 'data/seed/metrics-14d.parquet' group by 1 order by 1"
```

{/* CAPTURE: A2 */}

Observe: four series with 1344 points each, from Monday 30 November to Sunday 13 December. Now the labelled windows: what happened, when, and whether a detector should flag it.

```bash
duckdb -c "select event, label, series, min(ts) as starts, max(ts) as ends from 'data/seed/metrics-14d.parquet' where event <> '' group by all order by starts, series"
```

{/* CAPTURE: A3 */}

Observe: `mondayPeak` and `currencyDeploy` are labelled `normal`: nobody needs paging for them. `paymentSlowdown`, `emailMemoryLeak` and `orderLatencyDecoupling` are labelled `fault`. A good detector flags the second group and stays quiet on the first. The deploy is harmless on purpose.

Priya's rule is a **threshold**, a fixed limit. Read this excerpt of the settings file; do not edit it.

Filename: detect/detect.json (excerpt)

```text
"threshold": {
  "checkout_p95_ms": {"above": 300},
  "email_memory_mib": {"above": 85}
},
```

`checkout_p95_ms` is the 95th-percentile checkout latency in milliseconds, and `email_memory_mib` is the email pod's memory in MiB (a mebibyte, about a megabyte). The pod has a 100 MiB limit. Run the rules over the second week. The first week is the baseline for the next detector, so both detectors are scored on the second week only.

```bash
make score-threshold
```

{/* CAPTURE: A5 */}

Observe: the list of alert episodes (flagged points close together count as one). One episode on Monday 7 December is marked "a false alarm": that is Priya's Monday page. One is `paymentSlowdown`, a real fault. At the bottom, `emailMemoryLeak` is missed, as is `orderLatencyDecoupling`. The last lines give **precision** (of the episodes, how many were real) and **recall** (of the faults, how many were found). The scores are saved in `evals/m4-detectors.json`.

Predict before you run the next command: will a baseline built from the same time last week stay quiet on Monday? Will it find the leak? Will it flag the Tuesday deploy? Write your guesses down, then run it. The baseline smooths the first week with LOWESS from `statsmodels` and scores the second week by how far each point is from it, in robust standard deviations. The flag is set at 4.

```bash
make score-seasonal
```

{/* CAPTURE: A6 */}

Observe: no episode on Monday. `emailMemoryLeak` is found, hours after it starts. `paymentSlowdown` is found. One episode is a false alarm: `currency_p95_ms` on Tuesday 8 December, from 10:00. That is the release recorded in the ledger, and it is harmless. This is the planned failure of the module: a statistic cannot tell a new normal from a fault. `orderLatencyDecoupling` is still missed, because no single series crosses the line.

Now the machine learning comparison. It is prepared, not run: one isolation forest scored on the same week, in three variants. An **isolation forest** is a model made of random decision trees. It scores a point by how few random splits isolate it from the rest. Read the table.

```bash
make ml-prepared
```

{/* CAPTURE: A7 */}

Observe: the forest on raw values finds no fault that the seasonal baseline missed. The forest on all four misses finds none either. Only the forest on two related misses (orders and checkout latency, which move together) finds `orderLatencyDecoupling`, and its row has more false episodes. The contamination value (0.05) is a guess about how much of the data is abnormal, and the optional section and the Deep Dive show how much the result moves with it. Machine learning earned a place here only for one event, and at a cost.

:::tip[Evidence]

The proof of Part A is `evals/m4-detectors.json`, not your reading of the table: it holds the episodes, the faults found and missed, precision and recall for each detector.

:::

## Part B: Trip the leak and watch a finding start an agent run

The history was a replay. Now the same idea runs on the live shop. Every confirmation e-mail the email service sends is kept in memory when the flag `emailMemoryLeak` is on, and the flag's value sets how much each one is padded. So memory grows with every order.

The live shop has minutes of history, not a week, so the live detector learns a short baseline from the minutes before you start the fault. The idea is the same, only the memory is shorter. A background **sampler** reads the memory of the watched services every 15 seconds from the metrics server, the same numbers `kubectl top` shows.

Point `kubectl` at the cluster and make `shop` the default namespace.

```bash
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

{/* CAPTURE: B1 */}

Orders come in through the shop's front door. Open it on `localhost:8080`. It keeps running in the background.

```bash
make port-forward
```

{/* CAPTURE: B2 */}

Start the sampler. It runs for 30 minutes in the background and writes `data/live/samples.jsonl`.

```bash
make sample
```

{/* CAPTURE: B3 */}

While it collects, look at the email pod yourself, the plain way.

```bash
kubectl top pod -l app.kubernetes.io/component=email
```

{/* CAPTURE: B4 */}

Observe: the memory of the one email pod, a steady number. The metrics server updates every so often, so the same value can appear a few times. Wait until the sampler has run for two minutes, then learn what is normal. This reads the newest samples and writes a median and a spread for each watched service, `email` and `product-catalog`, to `data/live/baseline.json`.

```bash
make learn
```

{/* CAPTURE: B5 */}

Observe: one line per service with its normal memory in MiB and a spread. The spread is never smaller than 3 percent of the normal value (`floor_pct` in the settings), because a quiet pod can have a spread of almost zero and every wobble would then look huge. If it says "not enough samples", wait one more minute.

Now trip the fault and place orders. `make leak` sets `emailMemoryLeak` to `1000x` and places a burst of ten orders. Each order keeps one padded e-mail in memory.

```bash
make leak
```

{/* CAPTURE: B6 */}

Observe: the flag line from `bin/fault`, then ten orders with a count of `200` replies. Memory only grows when orders arrive, so for a slower leak you would place fewer orders.

Before the next command, the usage note. It waits for a finding and then starts an agent run, so it calls a model once. The run is read-only: it may use `ctx changes` and one `recheck`, and nothing else. With no agent CLI on this machine, the command stops after the finding and tells you to read `runs/recorded/m4-emailMemoryLeak`.

```bash
make watch
```

{/* CAPTURE: B8 */}

Observe: one line per 15 seconds with the memory and the **z-score** (the distance from normal, in spreads) of each service. When the last three samples of `email` are all 5 or more spreads above normal, a `FINDING` line appears with the finding id and the path in `runs/findings/`. Then `bin/investigate` starts the run: the lines that follow are the answer check, the number of tool calls, the verdict, the service, the cost and the time. If no finding appears within five minutes, place another burst with `make orders N=10`.

Read the finding the detector wrote. It follows `schemas/finding.schema.json`, and it was checked before the run started.

```bash
cat $(ls -t runs/findings/*email*.json | head -1)
```

{/* CAPTURE: B9 */}

Observe: the `schema`, an `id`, the `detector`, `service` set to `email`, `signal`, `observed` well above `expected`, the `score` and the `window`. There is no `recent_change`: no change was recorded for email. Now the answer the agent gave.

```bash
jq '{verdict, service, value, summary}' $(ls -dt runs/m4-[0-9]*/ | head -1)answer.json
```

{/* CAPTURE: B10 */}

Observe: the summary starts with the finding id and says `fault` or `expected change`, with the evidence. The agent had `ctx changes` and one `recheck`. The hook refuses a second `recheck`, so the limit does not depend on the model following the prompt. `make check-m4` shows the count at the end of the lab.

## Part C: Run the normal deploy and switch on the change-ledger join

Think of a shopkeeper who rearranges the shelves on a Tuesday: footfall changes and nothing is wrong. The normal deploy here is the same. `make normal-deploy` scales `product-catalog` from one pod to two, through the change ledger, as a planned change for the sale. The total memory of the service doubles, and each pod stays about the same. The ledger is `context/changes.jsonl`, written by `bin/change`.

Learn a fresh baseline first. Wait two minutes after the last order so the samples are flat, then run this. It also clears the record of which findings were already written.

```bash
make learn
```

{/* CAPTURE: C1 */}

Run the deploy.

```bash
make normal-deploy
```

{/* CAPTURE: C2 */}

Observe: the last line says the change was recorded in `context/changes.jsonl`. A scale does not start a new Deployment revision, so the note that "the revision did not change" is expected, and the "last good revision" in this entry is not a rollback target. Now watch for the finding, but with no agent run: `make watch-only` only writes the finding.

```bash
make watch-only
```

{/* CAPTURE: C3 */}

Observe: the memory of `product-catalog` rises to about twice its normal value as the second pod appears, and after three samples a finding is written. The metrics server can take a minute to show the new pod. The detector flagged a harmless change: that is the same planned failure as in Part A, on live data. Read the finding.

```bash
cat $(ls -t runs/findings/*product-catalog*.json | head -1)
```

{/* CAPTURE: C4 */}

Observe: `service` is `product-catalog` and `observed` is about twice `expected`. There is no `recent_change`, although the ledger has one. The detector does not look at the ledger yet. The fix is one edit, and it is not to stay silent after a deploy. A bad deploy is a recent change too, and it is the cause of many real faults. The fix is to join the change to the finding and let the agent weigh it.

Open `detect/detect.json` in your editor and change `"join_change_ledger": false` to `"join_change_ledger": true`. Save the file. This is the whole edit.

Filename: detect/detect.json (excerpt, after the edit)

```text
"join_change_ledger": true,
"ledger_window_minutes": 720,
```

`rewatch` looks at the same samples again, writes a new finding with the join on, and starts an agent run from it.

```bash
make rewatch
```

{/* CAPTURE: C5 */}

Observe: the `FINDING` line now ends with `recent change chg-...` and the change id. The finding is raised in both cases; the join only adds the evidence. Read what the agent made of it.

```bash
jq '{verdict, service, summary, recent_changes}' $(ls -dt runs/m4-[0-9]*/ | head -1)answer.json
```

{/* CAPTURE: C6 */}

Observe: the summary starts with the finding id and the `recent_changes` list holds the scale-out, with its time. The agent weighs it as evidence: one recorded change just before the shift, and a pod count that explains the total. Whether it says `expected change` or `not_enough_evidence` depends on what it read, and either is a valid answer. A change before a finding is not proof of the cause.

## Part D: Four ways to give the agent the same window

You now have a finding and an agent. The next question is what the agent should be given. The same window of history, Thursday 10 December to Saturday 12 December, can reach it as **raw series** (every point, as text), a **short summary** (six numbers for each series), a **detector result** (the episodes from Part A), or **SQL** (a table the agent can query with `sql "select ..."`, read-only). Build the four inputs and see how big each one is.

```bash
bin/four-ways build
```

{/* CAPTURE: D1 */}

Observe: the number of characters given in each way. The raw series is by far the largest, and the other three are small. Characters are not tokens, but tokens follow them. Open the prepared comparison: one recorded run for each way, with the tokens read and written, the cost, the time, the number of tool calls and whether the answer was correct.

```bash
make four-ways
```

{/* CAPTURE: D2 */}

Observe: tokens in, tokens out, cost, seconds, calls and `correct` for each way. Read across: which way cost the most input, which way took the most calls, and which answers were wrong. Your own numbers will differ with the model and the day.

Now run one of the four live. The SQL way shows an agent asking for exactly what it needs. It makes one model call and uses the read-only helper `sql`, which runs in a locked DuckDB with no file access.

```bash
bin/four-ways run sql
```

{/* CAPTURE: D3 */}

Observe: the run folder, the cost and time, and a line `saved in evals/m4-four-ways.json (sql: correct=...)`. Write one sentence on which way you would give the agent for this question, and why. The command saves it and prints the table again with your row under the prepared one.

```bash
bin/four-ways note "sql for a window like this: it reads only what it asks for, and the answer was correct"
```

{/* CAPTURE: D4 */}

Replace the sentence with your own. Run the check. It reads your scores, the findings, the run folder and the ledger. It never trips a fault or calls a model.

```bash
make check-m4
```

{/* CAPTURE: D5 */}

Every line should say `PASS`. A `FAIL` line names what is missing and the command that makes it. The lines are: both detectors scored, the leak missed by the threshold and found by the baseline, the planned failure, a finding for the leak, a deploy finding with its change id, an agent run that a finding started, one re-check, no write tried, and your reading of the four ways.

## Summary

You scored a static threshold and a seasonal baseline on the same labelled history, and saw the threshold fire on Monday and miss the leak, and the baseline flag a harmless deploy. You read a prepared isolation forest comparison, and saw that it earned a place for one event, at a cost. You tripped a real leak, and a finding in a fixed format started an agent run with one re-check that a hook enforced. You ran the normal deploy and added the change ledger to the finding with one edit, without staying silent. And you compared four ways of giving the agent the same window.

The findings feed module 5, which groups them into incidents. Module 6 uses them as evidence, module 7 reuses the history for forecasting, and module 11 shows a detector that has got worse.

---

## Optional: Run the isolation forest yourself with PyOD

About 5 minutes. Part A read a prepared result. This runs the same forest from PyOD, a Python library of outlier detectors, on the same week. The first run downloads PyOD and scikit-learn.

```bash
make ml-live
```

{/* CAPTURE: O1 */}

Observe: the same four rows as `make ml-prepared`, with the library line saying `pyod`. The forest is seeded, so the table should match the prepared one. If a row differs, the difference is yours to explain: a library version, or a different guess for `contamination`.

## Optional: Record and replay intlShippingSlowdown

About 8 minutes. `intlShippingSlowdown` makes the shipping service slow for international orders. A recording of a window can be replayed through the detector as often as you like, at any sensitivity, with no cluster. Place a few orders first so the recording has a calm stretch before the fault.

```bash
make orders N=12
```

{/* CAPTURE: O2a */}

Wait about a minute, then trip the flag and place more orders.

```bash
bin/fault intlShippingSlowdown 5sec
make orders N=12
```

{/* CAPTURE: O2b */}

Record the last 10 minutes of the shipping p95 latency from Prometheus, through Grafana (`make grafana` must be running).

```bash
python3 detect/replay.py record intl
```

{/* CAPTURE: O2c */}

Replay it. The detector learns normal from the points before the time `runs/faults.log` gives for the flag, and flags the points after it.

```bash
python3 detect/replay.py replay intl
```

{/* CAPTURE: O2d */}

Observe: the normal latency, how many points after the fault are flagged, and how long after the flag was tripped the first one was. If no point is flagged, the flag did not slow the orders you placed: international shipping depends on the address of the order.

```bash
bin/fault clear
```

{/* CAPTURE: O2e */}

## Optional: Mine log templates with Drain3

About 5 minutes. A detector can watch log lines too, but a raw line has ids and times in it. **Drain3** groups lines that differ only in those variable words into one template, so a template count becomes a number to watch. Export 15 minutes of telemetry first (`make grafana` must be running).

```bash
make export-window MINUTES=15
```

{/* CAPTURE: O3a */}

```bash
uv run --no-project --with drain3 python detect/templates.py
```

{/* CAPTURE: O3b */}

Observe: thousands of lines become a few dozen templates, each written with `<*>` where the words vary. A template that appears for the first time, or ten times as often as before, is a finding that needs no keyword list. The ten biggest are saved in `evals/m4-templates.json`.

## Optional: Tune sensitivity and plot the trade-off

About 5 minutes. The flag of the seasonal baseline is set at 4 robust standard deviations. This runs it at eight settings and saves a plot.

```bash
make score-sweep
```

{/* CAPTURE: O4 */}

Observe: at the lowest setting there are many false episodes. In the middle, the false episode of the deploy stays. Higher up, the deploy false alarm disappears, and so, at the top, do the real faults. Open `evals/m4-sweep.svg` in a browser to see precision against recall. Raising the setting until the deploy goes quiet is one answer to the planned failure, and its price is a detector that is less likely to see a weak real fault. Part C chose the other answer.

## Teardown

Remove what this lab changed on the cluster. The first line turns every flag off. The second scales `product-catalog` back to one pod and records it in the ledger. The third restarts the email pod, which frees the memory the leak held. The last stops the sampler and the port-forwards.

```bash
bin/fault clear
make undo-normal-deploy
kubectl rollout restart deployment/email
make stop
```

{/* CAPTURE: T1 */}

Set `"join_change_ledger"` in `detect/detect.json` back to `false` if you want to repeat Part C. What stays for module 5: the cluster `aiops`, the shop, `evals/m4-detectors.json`, the findings in `runs/findings/` and the ledger.
