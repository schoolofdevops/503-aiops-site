# Lesson: Anomaly Detection with Statistics and Machine Learning

**Milestone:** A detector raises a finding for a real fault, stays quiet on the Monday peak, and starts an agent run.

<Slides src="decks/m4-anomaly-detection.html" title="M4 — Anomaly Detection with Statistics and Machine Learning" />

This module needs the shop and the agent's read-only identities from module 3, and the change ledger (the file `context/changes.jsonl` that records every deploy). If you skipped module 3, run `make catch-up-m4` from the `labs/aiops-lab` folder. It rebuilds that starting state and keeps your own results in `evals/`.

## The job — stop the Monday pages and catch the slow leak

Priya is the on-call lead. She said: "Our alerts are static thresholds. They fire every Monday morning when traffic is normal, and they missed the slow memory leak last month."

Both complaints come from one rule: "alert when this number is above X". A **threshold** is a fixed number that a metric must not cross. It knows nothing about the day or the hour. Monday at ten is the busiest hour of the week, so checkout latency is high and normal. A memory leak grows by a small amount every hour and may be restarted before it reaches X.

In this module you score that rule against a better one on the same history, so "better" becomes a number. Then you let a detector start the agent.

## What an anomaly is — and what it is not

Think of a corner shop. A hundred customers on Sunday evening is normal. Thirty at that hour is strange, though thirty is a low number in itself. Strange means "different from what the shop expects at this time", never "a big number".

An **anomaly** is a point or a stretch of a metric that differs from what is expected for that time. It says nothing about the cause. A fault is an anomaly, and so is a deploy that shifts latency for six hours and then settles. Only one of them needs a person.

So a detector should not page anyone. The Google SRE book says every page should be actionable, and a page that merely needs a robotic response should not be a page. Paging stays on what users feel, such as checkout failing. A detector produces a **finding**: one abnormal signal on one service, in a fixed format, handed to the next stage.

## Static thresholds and seasonal baselines — expected for this time of the week

Think of an electricity bill: a high bill in May is judged against last May, not last February. Your metrics repeat. Traffic has a daily cycle and a weekly cycle. That repeating pattern is **seasonality**. A **baseline** is what you expect the metric to be at this moment. A **seasonal baseline** answers with the pattern: "the same time last week".

The seasonal baseline in the lab is simple on purpose:

1. Take the first week of history as the baseline week.
2. Smooth it a little with LOWESS, a method from the `statsmodels` library that fits a smooth line through noisy points, so one noisy sample is not copied forward.
3. For each point of the second week, take the **miss**: the value minus the baseline.
4. Divide the miss by its usual size to get a **z-score**, the miss counted in standard deviations. The lab uses a robust version: the usual size is 1.4826 times the **median absolute deviation (MAD)**, the typical distance of a miss from the middle miss. A few huge faults barely move a median, so they do not inflate the yardstick.
5. Flag a point when the z-score is 4 or more, and keep the flag only when at least two points in a row agree.

```mermaid
flowchart LR
  H[last week's history] --> B[smoothed baseline]
  N[this week's value] --> M[miss = value - baseline]
  B --> M
  M --> Z[z-score: miss / usual miss]
  Z --> E[episode: flagged points close together]
  E --> F[finding]
```

A static threshold uses none of this. Prometheus has a `for` clause that keeps an alert pending until the condition has held for a set time. That removes one-point spikes, but it does not know that Monday is busy.

### Scoring with precision and recall

Think of the pager as a smoke alarm. **Precision** asks: of the times it rang, how many were real fires? **Recall** asks: of the real fires, how many did it ring for? An alarm that rings for toast has poor precision. An alarm that stays silent in a real fire has poor recall.

The lab scores in **episodes**, because that is what on-call feels. Flagged points that are close together form one alert episode. A **labelled** history is one where someone has marked, in advance, exactly when each real fault happened; those marks are the labels. An episode is true when it overlaps a labelled fault, and false when it does not. A fault is found when any true episode overlaps it. Precision is true episodes divided by all episodes. Recall is faults found divided by faults.

The history is synthetic: 14 days of four series (a **time series** is one metric's values in time order, one number every 15 minutes here; this page also says metric or signal for the same thing), generated from a fixed seed so every learner gets the same numbers. It holds a Monday peak, one fault, a leak, a harmless deploy, and one joint anomaly. You will measure both detectors on it. The seasonal baseline fixes both of Priya's complaints. It also fails in two ways: it flags the harmless deploy, and it misses the joint anomaly. The first is the planned failure of this module.

### Why benchmarks mislead

Wu and Keogh examined the popular benchmark datasets from Yahoo, Numenta and NASA and named four flaws: triviality, unrealistic anomaly density, mislabelled ground truth and run-to-failure bias. Of the 367 Yahoo series, they report, 316 (86.1 percent) can be solved with a one-line detector. A later benchmark of 40 algorithms, TSB-AD, reports that simpler architectures and statistical methods often yield better performance. So label your own windows, score your own history, and start with the simple method.

## Where classical machine learning earns its place

In this lesson a **machine learning model** means a program whose settings are learned from data, not written by you. **Classical** machine learning means the older, smaller methods, such as forests of decision trees, as against large neural networks.

The lab's example is an **isolation forest**. Imagine a security guard in a hall of people. To single out one person, the guard asks random questions: "Are you taller than this line? Are you left of that pillar?" Someone ordinary needs many questions. Someone far from the crowd is isolated after a few. The scikit-learn guide says the same: random partitioning gives noticeably shorter paths for anomalies. The forest scores a point by the average number of questions.

Reading the prepared comparison, you will see three things.

- The forest has no idea of a week. Given raw values, it must be told the hour of the week, and it finds no fault that the seasonal baseline missed.
- Given the misses from the seasonal baseline, it can look at several series together. On the joint anomaly, where orders are a little low and latency a little high, no single series crosses the line, and only a forest that sees the two related series together finds it.
- It has a setting called **contamination**: your guess of how much of the data is abnormal. The result changes a lot with that guess, and the price of finding the joint case is more false alarms.

So the rule is: add machine learning when a labelled backtest (a replay of the detector over that marked history, scored against the labels) shows it finds something the simple method misses, and you can accept what it costs. Not before.

**Time-series foundation models** are large models pretrained on many time series, then used on yours. A 2026 ICLR paper tested five families on anomaly detection and found performance no meaningfully better than two one-line baselines. Other 2026 work reports gains after fine-tuning. The Deep Dive reads both and runs the one-liners on this module's data.

## A normal deploy looks like an anomaly — weigh the change, do not hide it

Think of a shopkeeper who rearranges the shelves on Tuesday. Footfall in the aisles changes for a few hours. A detector that compares footfall with last week sees a strong anomaly. Nothing is wrong.

Your platform has the same event: a deploy. The seasonal baseline flags currency latency for six hours after a harmless release. You could tell the detector to stay silent after any deploy. Do not. A **bad deploy** is also a recent change, and it is the most common cause of a real fault. A rule that hides findings after a change hides exactly the incident you care about.

Instead you join the change ledger to the finding. When a change for the same service was recorded just before the window, the finding carries a `recent_change` field with the change id, the summary and the minutes before. That is one edit in `detect/detect.json`: `"join_change_ledger": true`. The finding is still raised. The agent, which has the ledger and can look at the signal, weighs it: a scale-out that adds one pod's memory to the total while the original pod stays flat is expected, and a rollout followed by a climb on one pod is not. A change is evidence to weigh, not proof of cause and not a reason to stay silent.

## The finding — a fixed format that starts an agent run

Think of a nurse who watches every patient and hands the doctor one referral note. The data path of the course is high volume and belongs to statistics and classical machine learning. The decision path is low volume and belongs to the agent. A finding is the hand-off between them.

An **agent** here means a language model, the model, that can call tools and act on what they return, inside limits. A finding follows `schemas/finding.schema.json`: an id, a time, the detector, the service, the signal, the observed and expected values, the score, the window and, when the join is on, `recent_change`. It is checked outside the detector, so a malformed finding costs no model call.

A finding starts one run. The prompt gives the agent the finding, the read helper `ctx` for changes, and **one** re-check: `recheck <service>` prints the newest samples of the signal. The limit is not a request in the prompt. The hook that runs before every tool call refuses a second `recheck`. The agent's answer is the same fixed answer format as before, with `fault` or `expected change` in the summary.

### Four ways to give the agent the same window

Think of briefing a colleague: a full printout, a short note, a report, or access to the table. The agent needs the data of the window, and there are four ways to hand it over.

- **Raw series:** paste every point. Nothing is lost, and the model reads every number on every turn.
- **A short summary:** six numbers for each series: the point count, first, last, minimum, maximum and median. Small, and it hides the pattern of the curve.
- **A detector result:** the episodes. Small, and only as right as the detector.
- **SQL over the export:** give the agent a table and let it query. **SQL** is the standard language for asking questions of a table. The agent reads only what it asks for, and every query is logged. The cost is more turns.

Input is counted in **tokens**, the pieces of text, whole words or parts of words, that a model reads and is billed for. You measure tokens, cost and time for each way in the lab, and check each answer against the data. The cheapest way to hand over the data is not always the cheapest run: SQL sends the fewest characters and still reads more input tokens than a short summary, because every tool call re-reads the conversation.

## Sources

- [Google SRE book: Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Wu and Keogh, "Current Time Series Anomaly Detection Benchmarks are Flawed and are Creating the Illusion of Progress" (arXiv 2009.13807)](https://arxiv.org/abs/2009.13807)
- [Liu and Paparrizos, "The Elephant in the Room: Towards A Reliable Time-Series Anomaly Detection Benchmark" (NeurIPS 2024)](https://proceedings.neurips.cc/paper_files/paper/2024/file/c3f3c690b7a99fba16d0efd35cb83b2c-Paper-Datasets_and_Benchmarks_Track.pdf)
- [scikit-learn: novelty and outlier detection, isolation forest](https://scikit-learn.org/stable/modules/outlier_detection.html)
- [Zhu, Carpentier and Verbeke, "When Foundation Models are One-Liners" (ICLR 2026)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cf70320e93c08b39b1b29a348097a376-Abstract-Conference.html)
- [Prometheus: alerting rules, the `for` clause](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [OpenTelemetry Demo: feature flags](https://opentelemetry.io/docs/demo/feature-flags/)

## 60-second recap

:::tip[60-second recap]

- A threshold knows nothing about time. Monday at ten is busy and normal, and a slow leak may never cross the line.
- A seasonal baseline compares with the same time last week. Score it with precision (how many alerts were real) and recall (how many faults were found), per episode.
- A statistical detector cannot tell a new normal from a fault, so a harmless deploy looks like an anomaly.
- Add classical machine learning only when a labelled backtest shows it finds something the simple method misses. Its contamination setting is a guess.
- Join the change ledger to the finding. A recent change is evidence to weigh, never a reason to stay silent.
- A finding in a fixed format starts one agent run, with one re-check that a hook enforces.
- The same window can reach the agent as raw series, a summary, a detector result or SQL. Measure tokens, cost, time and correctness.

:::

For the lab: score the threshold and the seasonal baseline with one command each, read the prepared forest comparison, trip the leak and watch a finding start an agent run, run the normal deploy with and without the ledger join, then compare the four ways of giving the agent a window.

You will meet this again in modules 5, 6, 7 and 11.
