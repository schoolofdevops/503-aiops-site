# Detect a memory leak and start an agent run

Priya's pager fires every Monday morning when traffic is normal, and it missed last month's slow memory leak on the email service. In this lab you measure why, using a labelled 14-day history, then watch a detector catch a real leak on the shop and start an agent run on its own. You finish by running a harmless deploy, and deciding what the detector should do about it.

A **finding** is the detector's hand-off to the agent: one abnormal signal on one service, in a fixed format. It matters at work because a detector that cries wolf gets muted, and a detector that stays silent on a leak gets you the page at the worst time. Precision and recall put numbers on both.

Milestone: A detector raises a finding for a real fault, stays quiet on the Monday peak, and starts an agent run.

Time: about 25 minutes for the core path, on a machine that is not busy. About 10 of those are commands and waits that the page names: the sampler needs two minutes, a finding takes one to two minutes to appear, and each of the three agent runs takes about 15 seconds. Optional sections: about 2 minutes for the isolation forest (3 more the first time, while PyOD downloads), about 6 for the shipping slowdown, about 2 for log templates, about 1 for sensitivity.

## Before you start

- **Environment.** The kind cluster `aiops` exists, the shop is running (14 pods), and the agent's read-only identities from module 3 exist. If you skipped module 3, run `make catch-up-m4` from the folder below. It rebuilds that state and keeps your own results in `evals/`.
- **Shell.** Use the Bash or zsh terminal where `make check-tools` passed. The detectors in Part A and Part D run on your machine from files, with `uv`, and need no cluster. The first run downloads a few Python packages, so it needs the network once.
- **Access.** The cluster `aiops` and `localhost` ports 8080 and 3000. Parts B, C and D call a model through the agent CLI. With no `claude` or `codex` command, or no sign-in, every run is replaced by a recording in `runs/recorded/m4-emailMemoryLeak` and `runs/recorded/m4-normalDeploy`, a prepared four-way table replaces your own runs, and the lab still passes (each agent line of `make check-m4` then ends with `(recorded run)`).
- **Sign-in for the agent.** The `claude` command needs a Claude Code login, or an Anthropic API key. If you have no login, or `make check-agent` below fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.
- **Cost.** A model run is limited to 12 turns, 240 seconds and $0.75 (set in `bin/operator`). Measured over two test passes, one run took 4 to 5 turns, 12 to 16 seconds and cost between $0.07 and $0.11, and the three runs of the core path together cost between $0.25 and $0.27. A run that hits a limit is recorded as failed and is not retried. The agent reads a few lines and answers in a fixed format, so a larger model adds cost and no accuracy. The model is chosen in `operator/agent.env`, not in this lab.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there. Run this once. It prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

Check that the agent signs in. It makes one small call and costs a fraction of a cent. `replay-only` here means no `claude` or `codex` command was found: continue, and use the recorded runs.

```bash
make check-agent
```

[ Expected output ]

```text
asking claude for one small JSON reply (up to 90 s)...
PASS  claude answered with valid JSON: {"ok": true}
```

`PASS` means Parts B, C and D can run live. A `FAIL` line with `Failed to authenticate` means the login is missing or has expired: add the key to `operator/agent.env` as described above and run it again.

## Part A: Score a static threshold and a seasonal baseline

The history is **synthetic**: 14 days of four series, one point every 15 minutes, generated from a fixed seed so every learner gets the same numbers. It lives in `data/seed/metrics-14d.parquet`, a column-oriented file that DuckDB reads directly. The timestamps are in UTC. DuckDB prints times in your computer's time zone unless told otherwise, so the commands below start with `set TimeZone='UTC'` and every learner sees the same days. Start by looking at what is in it.

```bash
duckdb -c "set TimeZone='UTC'; select series, count(*) as points, min(ts)::date as first_day, max(ts)::date as last_day from 'data/seed/metrics-14d.parquet' group by 1 order by 1"
```

[ Expected output ]

```text
┌──────────────────┬────────┬────────────┬────────────┐
│      series      │ points │ first_day  │  last_day  │
│     varchar      │ int64  │    date    │    date    │
├──────────────────┼────────┼────────────┼────────────┤
│ checkout_p95_ms  │   1344 │ 2026-11-30 │ 2026-12-13 │
│ currency_p95_ms  │   1344 │ 2026-11-30 │ 2026-12-13 │
│ email_memory_mib │   1344 │ 2026-11-30 │ 2026-12-13 │
│ orders_per_min   │   1344 │ 2026-11-30 │ 2026-12-13 │
└──────────────────┴────────┴────────────┴────────────┘
```

Observe: four series with 1344 points each (14 days at one point every 15 minutes), from Monday 30 November to Sunday 13 December. Now the labelled windows: what happened, when, and whether a detector should flag it.

```bash
duckdb -c "set TimeZone='UTC'; select event, label, series, min(ts) as starts, max(ts) as ends from 'data/seed/metrics-14d.parquet' where event <> '' group by all order by starts, series"
```

[ Expected output ]

```text
┌────────────────────────┬─────────┬──────────────────┬────────────────────────┬────────────────────────┐
│         event          │  label  │      series      │         starts         │          ends          │
│        varchar         │ varchar │     varchar      │     timestamptz_ns     │     timestamptz_ns     │
├────────────────────────┼─────────┼──────────────────┼────────────────────────┼────────────────────────┤
│ mondayPeak             │ normal  │ checkout_p95_ms  │ 2026-11-30 09:00:00+00 │ 2026-12-07 10:45:00+00 │
│ mondayPeak             │ normal  │ orders_per_min   │ 2026-11-30 09:00:00+00 │ 2026-12-07 10:45:00+00 │
│ currencyDeploy         │ normal  │ currency_p95_ms  │ 2026-12-08 10:00:00+00 │ 2026-12-09 03:45:00+00 │
│ paymentSlowdown        │ fault   │ checkout_p95_ms  │ 2026-12-09 14:00:00+00 │ 2026-12-09 14:45:00+00 │
│ paymentSlowdown        │ fault   │ orders_per_min   │ 2026-12-09 14:00:00+00 │ 2026-12-09 14:45:00+00 │
│ emailMemoryLeak        │ fault   │ email_memory_mib │ 2026-12-10 06:00:00+00 │ 2026-12-12 11:45:00+00 │
│ orderLatencyDecoupling │ fault   │ checkout_p95_ms  │ 2026-12-13 11:00:00+00 │ 2026-12-13 12:15:00+00 │
│ orderLatencyDecoupling │ fault   │ orders_per_min   │ 2026-12-13 11:00:00+00 │ 2026-12-13 12:15:00+00 │
└────────────────────────┴─────────┴──────────────────┴────────────────────────┴────────────────────────┘
```

Observe: `mondayPeak` and `currencyDeploy` are labelled `normal`: nobody needs paging for them. `paymentSlowdown`, `emailMemoryLeak` and `orderLatencyDecoupling` are labelled `fault`. A good detector flags the second group and stays quiet on the first. The deploy is harmless on purpose, and it is recorded in the change ledger of the history, `data/seed/changes.jsonl`. The `mondayPeak` window covers both Mondays, so `starts` and `ends` span a week.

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

[ Expected output ]

```text
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 python detect/detect.py score --method threshold
method: threshold; at least 2 points in a row
  static rules checkout_p95_ms > 300, email_memory_mib > 85
series             episode starts ends           true?  what it overlaps
checkout_p95_ms    Mon 07 Dec 09:30 Mon 07 Dec 10:45 no     nothing labelled (a false alarm)
checkout_p95_ms    Wed 09 Dec 14:00 Wed 09 Dec 14:45 yes    paymentSlowdown
fault events: 3. found: paymentSlowdown (+0 min). missed: emailMemoryLeak, orderLatencyDecoupling
episodes: 1 true, 1 false   precision 0.5   recall 0.333
saved in evals/m4-detectors.json (threshold)
```

Observe: the list of alert episodes (flagged points close together count as one). One episode on Monday 7 December is marked "a false alarm": that is Priya's Monday page. One is `paymentSlowdown`, a real fault. At the bottom, `emailMemoryLeak` is missed, as is `orderLatencyDecoupling`. The last lines give **precision** (of the episodes, how many were real) and **recall** (of the faults, how many were found). The scores are saved in `evals/m4-detectors.json`.

Predict before you run the next command: will a baseline built from the same time last week stay quiet on Monday? Will it find the leak? Will it flag the Tuesday deploy? Write your guesses down, then run it. The baseline smooths the first week with LOWESS from `statsmodels` and scores the second week by how far each point is from it, in robust standard deviations. The flag is set at 4.

```bash
make score-seasonal
```

[ Expected output ]

```text
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 python detect/detect.py score --method seasonal
method: seasonal; at least 2 points in a row
  seasonal baseline (the same time last week, smoothed), flag at 4.0 robust standard deviations
series             episode starts ends           true?  what it overlaps
checkout_p95_ms    Wed 09 Dec 14:00 Wed 09 Dec 14:45 yes    paymentSlowdown
currency_p95_ms    Tue 08 Dec 10:00 Tue 08 Dec 16:00 no     nothing labelled (a false alarm)
email_memory_mib   Thu 10 Dec 16:30 Sat 12 Dec 11:45 yes    emailMemoryLeak
fault events: 3. found: emailMemoryLeak (+630 min), paymentSlowdown (+0 min). missed: orderLatencyDecoupling
episodes: 2 true, 1 false   precision 0.667   recall 0.667
saved in evals/m4-detectors.json (seasonal)
```

Observe: no episode on Monday. `emailMemoryLeak` is found. `paymentSlowdown` is found. One episode is a false alarm: `currency_p95_ms` on Tuesday 8 December, from 10:00. That is the release recorded in `data/seed/changes.jsonl`, and it is harmless. `emailMemoryLeak` is found 630 minutes (10 and a half hours) after it starts, which is the delay the baseline needs to see a climb that is only a few points above its normal. This is the planned failure of the module: a statistic cannot tell a new normal from a fault. `orderLatencyDecoupling` is still missed, because no single series crosses the line.

Now the machine learning comparison. It is prepared, not run: one isolation forest scored on the same week, in three variants. An **isolation forest** is a model made of random decision trees. It scores a point by how few random splits isolate it from the rest. Read the table.

```bash
make ml-prepared
```

[ Expected output ]

```text
prepared result: scikit-learn 1.10.0, 200 trees, contamination 0.05, random_state 0. Scored on the second week, whole system.
detector                                   episodes  true   false  precision  recall  events missed
seasonal baseline                          3         2      1      0.667      0.667   orderLatencyDecoupling
isolation forest on raw values             4         3      1      0.75       0.667   orderLatencyDecoupling
isolation forest on all four misses        7         6      1      0.857      0.667   orderLatencyDecoupling
isolation forest on two related misses     7         5      2      0.714      1.0     none
Prepared result, made by detect/ml_compare.py --write on the seeded history in data/seed/. The data is synthetic: read the pattern, not the numbers.
```

Observe: the forest on raw values finds no fault that the seasonal baseline missed. The forest on all four misses finds none either. Only the forest on two related misses (orders and checkout latency, which move together) finds `orderLatencyDecoupling`, and its row has more false episodes. The contamination value (0.05) is a guess about how much of the data is abnormal, and the Deep Dive reruns it at 0.02 and 0.10 to show how much the result moves with it (the optional section reruns only 0.05). Machine learning earned a place here only for one event, and at a cost.

:::tip[Evidence]

The proof of Part A is `evals/m4-detectors.json`, not your reading of the table: it holds the episodes, the faults found and missed, precision and recall for each detector.

:::

## Part B: Trip the leak and watch a finding start an agent run

The history was a replay. Now the same idea runs on the live shop. Every confirmation e-mail the email service sends is kept in memory when the flag `emailMemoryLeak` is on, and the flag's value sets how much each one is padded. So memory grows with every order.

The live shop has minutes of history, not a week, so the live detector learns a short baseline from the minutes before you start the fault. The idea is the same, only the memory is shorter. A background **sampler** reads the memory of the `email` and `product-catalog` pods from the metrics server (the same numbers `kubectl top` shows, but from the raw metrics API, in KiB). The metrics server scrapes each pod about every 15 seconds, so the sampler keeps a new point whenever a pod's timestamp is newer, about every 15 to 30 seconds.

Point `kubectl` at the cluster and make `shop` the default namespace.

```bash
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

[ Expected output ]

```text
Switched to context "kind-aiops".
Context "kind-aiops" modified.
```

Orders come in through the shop's front door. Open it on `localhost:8080`; it keeps running in the background. Then place ten orders to warm the shop up. A pod's memory steps up with its first requests (in the test runs, `product-catalog` rose from 16 to 19 MiB, and a restarted `email` pod rose by about 10 MiB), and a baseline learned before that step would flag it as a fault.

```bash
make port-forward
make orders N=10
```

[ Expected output ]

```text
port-forward started on localhost:8080
10 orders placed. HTTP status counts:
  10 200
```

Start the sampler. It runs for 30 minutes in the background, which covers the rest of the core path, and writes `data/live/samples.jsonl`. It prints one line and returns.

```bash
make sample
```

[ Expected output ]

```text
sampling started, log in runs/sample.log
```

While it collects, look at the email pod yourself, the plain way.

```bash
kubectl top pod -l app.kubernetes.io/component=email
```

[ Expected output ]

```text
NAME                     CPU(cores)   MEMORY(bytes)   
email-6c46c6cc47-57dhj   3m           49Mi            
```

Observe: the memory of the one email pod, a steady number rounded to whole MiB (the sampler keeps two decimals). If it says `metrics not available yet`, the pod is new: wait half a minute and run it again. The metrics server updates every 15 seconds or so, so the same value can appear a few times. Wait until the sampler has run for two minutes, then learn what is normal. This reads the newest samples and writes a median and a spread for each watched service, `email` and `product-catalog`, to `data/live/baseline.json`.

```bash
make learn
```

[ Expected output ]

```text
python3 detect/live.py learn
email            normal 49.6 MiB, spread 1.49 MiB (8 samples)
product-catalog  normal 18.0 MiB, spread 1.00 MiB (8 samples)
saved in data/live/baseline.json
```

Observe: one line per service with its normal memory in MiB, a spread and the number of samples. The spread is never smaller than 3 percent of the normal value or 1 MiB, whichever is larger (`floor_pct` and `floor_mib` in the settings), because a quiet pod can have a spread of almost zero and every wobble would then look huge. Your values will differ: a pod that has been up for days normally sits at a different memory from one that has just restarted. If it says "not enough samples", wait one more minute.

Now trip the fault and place orders. `make leak` sets `emailMemoryLeak` to `100x` and places a burst of ten orders. Each order keeps one padded e-mail in memory. In the recorded test run ten orders added about 10 MiB to the email pod (49.6 to 60.1 MiB). The value `1000x` pads each e-mail ten times more: ten orders then took the pod to 99 MiB of its 100 MiB limit, and even four orders took it to 92 and 97 MiB, close enough to be killed, so the lab uses `100x`.

```bash
make leak
```

[ Expected output ]

```text
bin/fault emailMemoryLeak 100x
2026-12-17T19:53:46Z fault emailMemoryLeak 100x applied
10 orders placed. HTTP status counts:
  10 200
```

Observe: the flag line from `bin/fault` (its time is UTC, like every time this lab prints; only run-folder names such as `runs/m4-...-20261217-203500` use your local time), then ten orders with a count of `200` replies. Memory only grows when orders arrive, so for a slower leak you would place fewer orders.

Before the next command, the usage note: it waits for a finding and then starts an agent run, so it calls a model once, for about 15 seconds and a few cents (see **Cost** above). The run is read-only: it may use `ctx changes` and one `recheck`, and nothing else. With no agent CLI on this machine, the command stops after the finding and tells you to read `runs/recorded/m4-emailMemoryLeak`. It takes one to two minutes, because a finding needs three new samples.

Predict first: what will one agent run cost, and how long will it take? Write down a dollar figure and a number of seconds, then run it.

```bash
make watch
```

[ Expected output ]

```text
python3 detect/live.py watch --wait 300 --investigate
19:53:48 no samples after the baseline yet
19:54:03 email 49.6 MiB (z -0.0); product-catalog 18.0 MiB (z +0.0)
19:54:18 email 49.6 MiB (z -0.0); product-catalog 17.9 MiB (z -0.1)
19:54:33 email 60.1 MiB (z +7.1); product-catalog 17.9 MiB (z -0.1)
19:54:48 email 60.1 MiB (z +7.1); product-catalog 17.9 MiB (z -0.1)
19:55:03 email 60.1 MiB (z +7.0); product-catalog 18.0 MiB (z -0.1)
19:55:18 FINDING fnd-20261217T195518Z-email-memory: email is 60.1 MiB, normal is 49.6 MiB (z +7.0)
finding written to runs/findings/fnd-20261217T195518Z-email-memory.json
finding fnd-20261217T195518Z-email-memory starts an agent run
run m4-20261218-012518: asking claude (allowed: Bash(ctx *) Bash(recheck *)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 2, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: email   value: 60.11
cost: $0.0816   tokens in/out: 28322/1045   time: 13 s
run folder: runs/m4-20261218-012518
19:55:31 email 60.1 MiB (z +7.0); product-catalog 18.0 MiB (z -0.1)
```

Observe: one line per 15 seconds with the memory and the **z-score** (the distance from normal, in spreads) of each service. When the last three samples of `email` are all 5 or more spreads above normal, a `FINDING` line appears with the finding id and the path in `runs/findings/`. The finding id carries the UTC time. Then `bin/investigate` starts the run, and the lines that follow are the answer check, the number of tool calls (two here: `ctx changes` and `recheck`), the verdict, the service, the cost and the time. If no finding appears within five minutes, the command says so: check that the sampler still runs (`cat runs/sample.log`), and place another burst with `make orders N=10`.

Read the finding the detector wrote. It follows `schemas/finding.schema.json`, and it was checked before the run started.

```bash
cat $(ls -t runs/findings/*email*.json | head -1)
```

[ Expected output ]

```text
{
  "schema": "finding/v1",
  "id": "fnd-20261217T195518Z-email-memory",
  "ts": "2026-12-17T19:55:18Z",
  "detector": {
    "name": "live-short-baseline",
    "method": "short-baseline"
  },
  "service": "email",
  "signal": "memory_mib",
  "unit": "MiB",
  "observed": 60.11,
  "expected": 49.62,
  "score": 7.04,
  "window": {
    "start": "2026-12-17T19:54:16Z",
    "end": "2026-12-17T19:54:50Z"
  }
}
```

Observe: the `schema`, an `id`, the `detector`, `service` set to `email`, `signal`, `observed` well above `expected`, the `score` and the `window`. There is no `recent_change`: no change was recorded for email. Now the answer the agent gave.

```bash
jq '{verdict, service, value, summary}' $(ls -dt runs/m4-[0-9]*/ | head -1)answer.json
```

[ Expected output ]

```text
{
  "verdict": "answered",
  "service": "email",
  "value": 60.11,
  "summary": "fnd-20261217T195518Z-email-memory: fault. No change is recorded for email in the last 60 minutes, yet the same pod (email-6c46c6cc47-57dhj, no restart or rollout) jumped from about 49.6 MiB to 60.1 MiB at 19:54:16Z and held there for three samples, 7.0 spreads above its baseline of 49.62 MiB. It is a flat step, not a growing leak, but nothing on record explains it as an expected change."
}
```

Observe: the summary starts with the finding id and says `fault` or `expected change`, with the evidence. The `verdict` field is `answered` in both cases: it only says the agent could settle the question, and `not_enough_evidence` is the other value. The agent had `ctx changes` and one `recheck`, and made one of each. The hook refuses a second `recheck` with the reason "one re-check per run is allowed, and it has been used", so the limit does not depend on the model following the prompt. `make check-m4` shows the count at the end of the lab. Your wording will differ. The agent calls the jump "a flat step, not a growing leak" because a real leak grows with every order, and your burst of ten orders adds its memory in one go, which shows as a single step. The detector's job here is the jump away from the baseline, and the agent is right that the step alone does not show a slope.

## Part C: Run the normal deploy and switch on the change-ledger join

Think of a shopkeeper who rearranges the shelves on a Tuesday: footfall changes and nothing is wrong. The normal deploy here is the same. `make normal-deploy` scales `product-catalog` from one pod to two, through the change ledger, as a planned change for the sale. The service's total memory rises by the memory of one more pod, and the original pod stays about the same. A new pod's memory also grows for a minute or so as it warms up. The ledger is `context/changes.jsonl`, written by `bin/change`.

Learn a fresh baseline first. Wait two minutes after the last order so the samples are flat, then run this. It also clears the record of which findings were already written.

```bash
make learn
```

[ Expected output ]

```text
python3 detect/live.py learn
email            normal 60.1 MiB, spread 1.80 MiB (7 samples)
product-catalog  normal 18.0 MiB, spread 1.00 MiB (6 samples)
saved in data/live/baseline.json
```

Run the deploy.

```bash
make normal-deploy
```

[ Expected output ]

```text
bin/change run product-catalog config "product-catalog: scaled to 2 replicas for the sale (a planned change, no known defect)" -- kubectl scale deployment/product-catalog -n shop --replicas=2
deployment.apps/product-catalog scaled
Waiting for deployment "product-catalog" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "product-catalog" rollout to finish: 1 of 2 updated replicas are available...
deployment "product-catalog" successfully rolled out
note: the revision did not change, so this change started no rollout
recorded in context/changes.jsonl: product-catalog config, last good revision 1, new revision 1
```

Observe: the last line says the change was recorded in `context/changes.jsonl`. A scale does not start a new Deployment revision, so the note that "the revision did not change" is expected, and the "last good revision" in this entry (`1`, the same as the new one) is not a rollback target. Now watch for the finding, but with no agent run: `make watch-only` only writes the finding.

```bash
make watch-only
```

[ Expected output ]

```text
python3 detect/live.py watch --wait 300
19:56:53 no samples after the baseline yet
19:57:08 email 60.2 MiB (z +0.0); product-catalog 18.0 MiB (z +0.0)
19:57:23 email 60.2 MiB (z +0.0); product-catalog 18.0 MiB (z +0.0)
19:57:38 email 60.2 MiB (z +0.0); product-catalog 25.9 MiB (z +8.0)
19:57:53 email 60.2 MiB (z +0.0); product-catalog 26.0 MiB (z +8.0)
19:58:08 FINDING fnd-20261217T195808Z-product-catalog-memory: product-catalog is 26.1 MiB, normal is 18.0 MiB (z +8.1)
finding written to runs/findings/fnd-20261217T195808Z-product-catalog-memory.json
19:58:08 email 60.2 MiB (z +0.0); product-catalog 26.1 MiB (z +8.1)
```

Observe: the memory of `product-catalog` jumps by the memory of the second pod as soon as the metrics server shows it (here about 45 seconds after the scale), and after three samples a finding is written (about 75 seconds after the scale). The detector flagged a harmless change: that is the same planned failure as in Part A, on live data. Read the finding.

```bash
cat $(ls -t runs/findings/*product-catalog*.json | head -1)
```

[ Expected output ]

```text
{
  "schema": "finding/v1",
  "id": "fnd-20261217T195808Z-product-catalog-memory",
  "ts": "2026-12-17T19:58:08Z",
  "detector": {
    "name": "live-short-baseline",
    "method": "short-baseline"
  },
  "service": "product-catalog",
  "signal": "memory_mib",
  "unit": "MiB",
  "observed": 26.07,
  "expected": 17.96,
  "score": 8.11,
  "window": {
    "start": "2026-12-17T19:57:11Z",
    "end": "2026-12-17T19:57:42Z"
  }
}
```

Observe: `service` is `product-catalog` and `observed` is well above `expected` (here 26 MiB against 18 MiB: the second pod was still warming up, and it settles higher). There is no `recent_change`, although the ledger has one. The detector does not look at the ledger yet. The fix is one edit, and it is not to stay silent after a deploy. A bad deploy is a recent change too, and it is the cause of many real faults. The fix is to join the change to the finding and let the agent weigh it.

Find the line first. This is a read-only search and prints one line:

```bash
grep -n join_change_ledger detect/detect.json
```

[ Expected output ]

```text
19:  "join_change_ledger": false,
```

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

[ Expected output ]

```text
python3 detect/live.py watch --again --wait 60 --investigate
19:58:40 FINDING fnd-20261217T195840Z-product-catalog-memory: product-catalog is 26.8 MiB, normal is 18.0 MiB (z +8.8); recent change chg-20261217T195652Z-product-catalog
finding written to runs/findings/fnd-20261217T195840Z-product-catalog-memory.json
finding fnd-20261217T195840Z-product-catalog-memory starts an agent run
run m4-20261218-012840: asking claude (allowed: Bash(ctx *) Bash(recheck *)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 2, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: product-catalog   value: 26.77
cost: $0.0771   tokens in/out: 29123/1050   time: 12 s
run folder: runs/m4-20261218-012840
19:58:52 email 60.2 MiB (z +0.0); product-catalog 26.8 MiB (z +8.8)
```

Observe: the `FINDING` line now ends with `recent change chg-...` and the change id. The finding is raised in both cases; the join only adds the evidence. Read what the agent made of it. Predict first: scale-out or fault? Write down your answer, then run it.

```bash
jq '{verdict, service, summary, recent_changes}' $(ls -dt runs/m4-[0-9]*/ | head -1)answer.json
```

[ Expected output ]

```text
{
  "verdict": "answered",
  "service": "product-catalog",
  "summary": "fnd-20261217T195840Z-product-catalog-memory: expected change. The service total went from 17.99 to 26.77 MiB because a second pod (ttwzp, 8.79 MiB) started right after the planned scale to 2 replicas at 19:56:52Z. The original pod kn9n8 stayed flat at 17.98 MiB, and the change ledger shows revision 1 before and after, so this was a scale-out, not a new build.",
  "recent_changes": [
    {
      "service": "product-catalog",
      "at": "2026-12-17T19:56:52Z",
      "kind": "config",
      "summary": "Scaled to 2 replicas for the sale (a planned change, no known defect); revision unchanged at 1.",
      "last_good_revision": "1"
    }
  ]
}
```

Observe: the summary starts with the finding id, and the `recent_changes` list holds the scale-out, with its time. In both test passes the summary said `expected change`: a second pod, about 9 MiB when the finding fired, explained the rise while the original pod stayed flat. The `verdict` field says `answered`; a run that cannot settle it answers `not_enough_evidence`, and that is also valid. A change before a finding is not proof of the cause: the agent checked that the first pod did not grow.

## Part D: Four ways to give the agent the same window

You now have a finding and an agent. The next question is what the agent should be given. The same window of history, Thursday 10 December to Saturday 12 December, can reach it as **raw series** (every point, as text), a **short summary** (six numbers for each series), a **detector result** (the episodes from Part A), or **SQL** (a table the agent can query with `sql "select ..."`, read-only). Build the four inputs and see how big each one is.

```bash
bin/four-ways build
```

[ Expected output ]

```text
way       characters     what the agent is given
raw       24672          every point of the four series
summary   799            six numbers per series
detector  713            the detector's episodes in the window
sql       578            a table it can query
inputs written to evals/m4-four-ways/
```

Observe: the number of characters given in each way. The raw series is by far the largest, and the other three are small. Characters are not tokens, but tokens follow them. Open the prepared comparison: one recorded run for each way, with the tokens read and written, the cost, the time, the number of tool calls and whether the answer was correct (the service is `email` and the value is within 0.5 MiB of its last point).

Predict first: which way will turn out the cheapest run, and which one made tool calls? Write down your guess, then run it.

```bash
make four-ways
```

[ Expected output ]

```text
prepared comparison (one recorded run each; your numbers will differ)
way        chars given   tokens in tokens out    cost $    secs  calls correct
raw              24672       27791      1149    0.1619      13      0 yes
summary            799       11611      1246    0.0660      15      0 yes
detector           713       11544      1090    0.0625      12      0 yes
sql                578       44703       901    0.1032      13      2 yes
```

Observe: tokens in, tokens out, cost, seconds, calls and `correct` for each way. In this recording all four answers are correct, so the question is what each one cost. Read across: the raw series cost the most per run, `sql` is the only way that made tool calls, and it read more input tokens than `summary` because every call re-reads the conversation. Your own numbers will differ with the model and the day.

Now run one of the four live. The SQL way shows an agent asking for exactly what it needs. It asks the question once, then calls the read-only helper `sql` two or three times. `sql` runs in a locked DuckDB with no file access: it copies the window into memory first, then switches file and network access off. It takes about 15 seconds.

```bash
bin/four-ways run sql
```

[ Expected output ]

```text
run m4-sql-20261218-012921: asking claude (allowed: Bash(sql *)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 2, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: email   value: 73.828
cost: $0.0893   tokens in/out: 59250/1300   time: 16 s
run folder: runs/m4-sql-20261218-012921
saved in evals/m4-four-ways.json (sql: correct=True)
```

Observe: the run folder, the number of tool calls (a call the hook refuses is counted separately, and the agent then tries again), the cost and time, and a line `saved in evals/m4-four-ways.json (sql: correct=...)`. Write one sentence on which way you would give the agent for this question, and why. The command saves it and prints the table again with your row under the prepared one.

```bash
bin/four-ways note "sql for a window like this: it reads only what it asks for, and the answer was correct"
```

[ Expected output ]

```text
saved your reading in evals/m4-four-ways.json

prepared comparison (one recorded run each; your numbers will differ)
way        chars given   tokens in tokens out    cost $    secs  calls correct
raw              24672       27791      1149    0.1619      13      0 yes
summary            799       11611      1246    0.0660      15      0 yes
detector           713       11544      1090    0.0625      12      0 yes
sql                578       44703       901    0.1032      13      2 yes

your runs
way        chars given   tokens in tokens out    cost $    secs  calls correct
raw            not run
summary        not run
detector       not run
sql                578       59250      1300    0.0893      16      2 yes
```

Replace the sentence with your own. Run the check. It reads your scores, the findings, the run folder and the ledger. It never trips a fault or calls a model.

```bash
make check-m4
```

[ Expected output ]

```text
PASS  both detectors scored: threshold precision 0.5 recall 0.333; seasonal precision 0.667 recall 0.667
PASS  the threshold missed emailMemoryLeak and the seasonal baseline found it
PASS  planned failure seen: the threshold fires on the Monday peak and the seasonal baseline flags the harmless deploy
PASS  finding for the email memory leak: fnd-20261217T195518Z-email-memory, 60.11 MiB against 49.62 expected
PASS  the deploy finding carries its change id: product-catalog, chg-20261217T195652Z-product-catalog
PASS  an agent run started by a finding: verdict answered, service product-catalog
PASS  the run made one scoped re-check
PASS  the agent tried no write tool
PASS  four-way comparison read and your reading recorded: sql for a window like this: it reads only what it asks for, and the an
```

The last line is cut at 70 characters of your sentence by the checker itself, so it can end mid-word. That is expected.

Observe: every line should say `PASS`. A `FAIL` line names what is missing and the command that makes it. The lines are: both detectors scored, the leak missed by the threshold and found by the baseline, the planned failure, a finding for the leak, a deploy finding with its change id, an agent run that a finding started, one re-check, no write tried, and your reading of the four ways. The agent line shows the latest run a finding started, here the deploy; the re-check line says `no re-check` if the agent chose not to use its one call, which is allowed.

## Summary

You scored a static threshold and a seasonal baseline on the same labelled history, and saw the threshold fire on Monday and miss the leak, and the baseline flag a harmless deploy. You read a prepared isolation forest comparison, and saw that it earned a place for one event, at a cost. You tripped a real leak, and a finding in a fixed format started an agent run with one re-check that a hook enforced. You ran the normal deploy and added the change ledger to the finding with one edit, without staying silent. And you compared four ways of giving the agent the same window.

The findings feed module 5, which groups them into incidents. Module 6 uses them as evidence, module 7 reuses the history for forecasting, and module 11 shows a detector that has got worse.

---

## Optional: Run the isolation forest yourself with PyOD

About 2 minutes, and about 3 more the first time, while PyOD and scikit-learn download. Part A read a prepared result. This runs the same forest from PyOD, a Python library of outlier detectors, on the same week.

```bash
make ml-live
```

[ Expected output ]

```text
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 --with scikit-learn==1.10.0 --with pyod==3.6.9 python detect/ml_compare.py --lib pyod
scored on the second week, whole system (any series flagged); forest: 200 trees, contamination 0.05, random_state 0, pyod 3.6.9
detector                                   episodes  true   false  precision  recall  events missed
seasonal baseline                          3         2      1      0.667      0.667   orderLatencyDecoupling
isolation forest on raw values             4         3      1      0.75       0.667   orderLatencyDecoupling
isolation forest on all four misses        7         6      1      0.857      0.667   orderLatencyDecoupling
isolation forest on two related misses     7         5      2      0.714      1.0     none
saved in evals/m4-ml-live.json
```

Observe: the same four rows as `make ml-prepared`, with the library line saying `pyod`. The forest is seeded, so the table matches the prepared one. If a row differs, the difference is yours to explain: a library version, or a different guess for `contamination`.

## Optional: Record and replay intlShippingSlowdown

About 6 minutes, most of it two waits of about a minute. `intlShippingSlowdown` makes the shipping service slow for international orders. A recording of a window can be replayed through the detector as often as you like, at any sensitivity, with no cluster. Place a few orders first so the recording has a calm stretch before the fault.

```bash
make orders N=12
```

[ Expected output ]

```text
12 orders placed. HTTP status counts:
  12 200
```

Wait about a minute, then trip the flag and place more orders. The second burst takes about 17 seconds, because each order to an international address now waits 5 seconds.

```bash
bin/fault intlShippingSlowdown 5sec
make orders N=12
```

[ Expected output ]

```text
2026-12-17T20:30:53Z fault intlShippingSlowdown 5sec applied
12 orders placed. HTTP status counts:
  12 200
```

Wait another minute: the latency reaches Prometheus about a minute after an order, and a recording made too early has no point after the flag (the replay then says `need at least 4 points before and 1 after the fault`). Then record the last 10 minutes of the shipping p95 latency from Prometheus, through Grafana.

Start Grafana's port-forward first: the recording reads Prometheus through it, and the Teardown of Part D stopped it. If it is already running, the command says so and changes nothing.

```bash
make grafana
```

[ Expected output ]

```text
grafana started on localhost:3000
```

Now record.

```bash
python3 detect/replay.py record intl
```

[ Expected output ]

```text
recorded 11 points of shipping p95 latency in data/replay/intl.json (20:29:52Z to 20:32:22Z)
```

Replay it. The detector learns normal from the points before the time `runs/faults.log` gives for the flag, and flags the points after it.

```bash
python3 detect/replay.py replay intl
```

[ Expected output ]

```text
normal before the fault: 44.8 ms (spread 1.3 ms, 5 points). Flag trips at z >= 5.0
5 of 6 points after the fault are flagged; first flagged 29 s after the flag was tripped
saved in evals/m4-replay.json
```

Observe: the normal latency, how many points after the fault are flagged, and how long after the flag was tripped the first one was. If no point is flagged, the flag did not slow the orders you placed: international shipping depends on the address of the order.

```bash
bin/fault clear
```

[ Expected output ]

```text
2026-12-17T20:32:23Z fault clear  applied
```

## Optional: Mine log templates with Drain3

About 2 minutes. A detector can watch log lines too, but a raw line has ids and times in it. **Drain3** groups lines that differ only in those variable words into one template, so a template count becomes a number to watch. Export 15 minutes of telemetry first. The export reads through Grafana, so run `make grafana` first if you skipped the section above.

```bash
make export-window MINUTES=15
```

[ Expected output ]

```text
window 19:49:49Z to 20:04:49Z
wrote data/exports/window-20261217-200449: 732 metric rows, 2184 log rows
```

```bash
uv run --no-project --with drain3 python detect/templates.py
```

[ Expected output ]

```text
2184 log lines became 38 templates. The ten biggest:
lines   template
156     Transaction complete.
156     Charge request received.
156     Conversion successful
156     <*> "POST <*> HTTP/1.1" 200 - via_upstream - "-" <*> <*> <*> <*> "-" "curl/8.7.1" <*> "localhost:8080" "10.96.
156     API request completed
156     Product found: National Park Foundation Explorascope (OLJCESPC7Z) in <*> ms
156     GetCartAsync called with userId={userId}
78      Calculated quote
78      Order confirmation email sent
78      Order placed: <*> 1 distinct items, total 110.94 USD in <*> ms
saved in evals/m4-templates.json
```

Observe: about two thousand lines become a few dozen templates, each written with `<*>` where the words vary. A template that appears for the first time, or ten times as often as before, is a finding that needs no keyword list. The ten biggest are saved in `evals/m4-templates.json`.

## Optional: Tune sensitivity and plot the trade-off

About 1 minute. The flag of the seasonal baseline is set at 4 robust standard deviations. This runs it at eight settings and saves a plot.

```bash
make score-sweep
```

[ Expected output ]

```text
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 python detect/detect.py sweep
k      episodes   false    precision  recall
2.0    19         17       0.105      0.667
3.0    3          1        0.667      0.667
4.0    3          1        0.667      0.667
8.0    3          1        0.667      0.667
12.0   2          0        1.0        0.667
20.0   2          0        1.0        0.667
30.0   1          0        1.0        0.333
45.0   0          0        None       0.0
saved in evals/m4-sweep.json and evals/m4-sweep.svg (open the .svg in a browser)
```

Observe: at the lowest setting there are many false episodes. In the middle, the false episode of the deploy stays. Higher up, the deploy false alarm disappears, and so, at the top, do the real faults. Open `evals/m4-sweep.svg` in a browser to see precision against recall. Raising the setting until the deploy goes quiet is one answer to the planned failure, and its price is a detector that is less likely to see a weak real fault. Part C chose the other answer.

## Teardown

Remove what this lab changed on the cluster. The first line turns every flag off. The second scales `product-catalog` back to one pod and records it in the ledger. The third restarts the email pod in the `shop` namespace (the `-n shop` is there so it works whatever default namespace your `kubectl` has), which frees the memory the leak held. The last stops the sampler and the port-forwards (the shop, Grafana and the sampler).

```bash
bin/fault clear
make undo-normal-deploy
kubectl rollout restart deployment/email -n shop
make stop
```

[ Expected output ]

```text
2026-12-17T20:32:28Z fault clear  applied
bin/change run product-catalog config "product-catalog: back to 1 replica" -- kubectl scale deployment/product-catalog -n shop --replicas=1
deployment.apps/product-catalog scaled
deployment "product-catalog" successfully rolled out
note: the revision did not change, so this change started no rollout
recorded in context/changes.jsonl: product-catalog config, last good revision 1, new revision 1
deployment.apps/email restarted
stopped
```

Set `"join_change_ledger"` in `detect/detect.json` back to `false` if you want to repeat Part C. What stays for module 5: the cluster `aiops`, the shop, `evals/m4-detectors.json`, the findings in `runs/findings/` and the ledger.
