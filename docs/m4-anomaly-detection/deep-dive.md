# Deep Dive: Anomaly Detection with Statistics and Machine Learning

{/* DRAFT: not validated live */}

# Deep Dive — Anomaly Detection with Statistics and Machine Learning

The lab showed one baseline, one prepared forest and one finding. Part 2 goes under them. It reads what the 2026 research says about time-series foundation models, runs the two one-line baselines that research compares against on this module's data, shows why a decomposition fitted to both weeks gives the wrong answer, and shows how much one setting of the forest moves its result. You use this layer when a vendor or a colleague proposes a new model for anomaly detection, and you have to decide in a meeting whether it is worth a trial.

:::info[Where this picks up]

This page needs only the files of the `labs/aiops-lab` folder and `uv`. It uses the seeded history, no cluster and no model account, and it does not need your lab results. Every command is safe to run again. The first run of each downloads a few Python packages.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

:::

## 1 — What the 2026 research shows

A **time-series foundation model** is a large model pretrained on many time series, which you then point at yours with little or no training. Think of a new hire who has read every runbook in the industry and has never seen your shop. They know a lot about how services usually behave. They do not know that your Monday is busy.

The papers disagree, and the reasons are in how each one was set up.

- Zhu, Carpentier and Verbeke (ICLR 2026, "When Foundation Models are One-Liners") tested five model families: MOMENT, Chronos, TimesFM, Time-MoE and TSPulse. Across model sizes and context lengths, they report performance that does not differ meaningfully from two one-line baselines, a moving-window variance and a squared difference. Their argument is that the assumption behind reconstruction and forecasting, that anomalies are harder to reconstruct or forecast, does not consistently hold.
- Park and Yoon (arXiv 2601.00446, January 2026) compare zero-shot use, full fine-tuning and parameter-efficient fine-tuning, and report that foundation models outperform task-specific baselines on AUC-PR and VUS-PR, particularly under severe class imbalance, even though they were pretrained for forecasting.
- The TSB-AD benchmark (Liu and Paparrizos, NeurIPS 2024) evaluated 40 detection algorithms on 1,070 series from 40 datasets. It reports that simpler architectures and statistical methods often yield better performance, and that foundation models are promising on point anomalies. It also names VUS-PR as the most reliable evaluation measure.
- Wu and Keogh (2021) showed that 316 of the 367 Yahoo series (86.1 percent) can be solved by a one-line detector, so a method that "wins" a popular benchmark may have solved a trivial problem.

These do not contradict each other as much as they seem. One paper asks whether the model works as it comes, another whether it works after adaptation. Metrics differ too. Before you take any of the claims to a meeting, ask what it was compared with, whether the model was adapted to the data, and which metric the claim uses.

```mermaid
flowchart TD
  S[Labelled history of your own] --> A{one-line baseline or seasonal baseline good enough?}
  A -->|yes| K[keep it]
  A -->|no| B{event only visible across several series?}
  B -->|yes| C[classical ML on the misses, backtested]
  B -->|no| D{still missing events after tuning?}
  D -->|yes| E[trial a foundation model, same backtest]
  D -->|no| K
```

The rule that comes out of all four: **a model that cannot beat a one-liner on your own labelled history has not earned a place on the data path.** The next sections run the one-liners.

## 2 — The two one-liners on your history

The two baselines from the ICLR paper are short. The **moving-window variance** is the standard deviation of the last 8 points, two hours. The **squared difference** is the change since the previous point, squared. Neither knows anything about the week. `detect/oneliners.py` flags a point when its score is far above the usual score of the series, with the same episode scoring as the lab.

```bash
uv run --no-project --with numpy --with "pandas<3" --with pyarrow python detect/oneliners.py
```

[ Expected output ]

```text
<expected output — folded in during live lab validation>
```

Read the precision column against the seasonal baseline from `make score-seasonal`. A one-liner flags a point because it changed, and the seasonal baseline flags a point because it differs from the same time last week. A busy Monday morning changes fast and is normal, so what you should look at is whether each one-liner raises false episodes, and which labelled events it finds. A one-liner is a fair opponent: when it ties or beats a new model, the new model has shown nothing yet.

## 3 — Why the baseline week is not scored

The lab learns the baseline from week one and scores week two. The alternative is to fit a decomposition to all 14 days at once. **MSTL**, from `statsmodels`, splits a series into a trend and several repeating patterns, each smoothed with LOESS (local fitting), and leaves a residual. It looks neat, so try it. `detect/mstl_demo.py` fits it, with robust weights, to the checkout latency of both weeks and prints the largest residual score at four places.

```bash
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 python detect/mstl_demo.py
```

[ Expected output ]

```text
<expected output — folded in during live lab validation>
```

Compare the two Monday rows with the `paymentSlowdown` row. With only two weekly cycles, each slot of the week has two values, and a smoother has very little to work with. Look at whether the residual scores at the two Mondays are as small as they should be for a normal peak, and whether the hours of the fault look different one week earlier. Whatever you see, the working rule holds: fit the baseline on the past, score the future, and keep the baseline week out of the score. A fit that has seen the fault can only treat it as part of the pattern.

## 4 — The setting that moves the forest

The prepared comparison used a contamination of 0.05. **Contamination** is the share of the data you tell the forest is abnormal. It decides the cut-off, so the forest always flags about that share of points, whatever the data. Run the same comparison at two other guesses.

```bash
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 --with scikit-learn==1.10.0 python detect/ml_compare.py --contamination 0.02
```

[ Expected output ]

```text
<expected output — folded in during live lab validation>
```

```bash
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 --with scikit-learn==1.10.0 python detect/ml_compare.py --contamination 0.10
```

[ Expected output ]

```text
<expected output — folded in during live lab validation>
```

Read the episodes, the false and the recall of the last row in each table. A low guess makes the forest quiet and lets real faults through. A high guess finds more and floods the pager. Nothing in the data tells you the right value, and a model with a free setting that decides its precision and recall needs a labelled backtest before anyone trusts it, which is the lab's rule again.

## 5 — A checklist for a model that wants the data path

Use this when someone proposes a foundation model, or any new detector.

1. Does it beat the seasonal baseline and the two one-liners on **your** labelled history, at the same scoring?
2. Is the score per episode, and does it count the false alarms your on-call person would feel?
3. Does it find an event the simple methods miss, and which one?
4. What does one run cost, and how often does it run? The data path is high volume.
5. When it flags something, can it say why in a form the agent can use? A finding with a score and an expected value can be checked. A bare label cannot.

:::tip[Where you will use this]

- **Research claims depend on what was compared and how the model was adapted.** **Use it when:** a vendor or a paper says a new model beats the rest: ask for the baseline, the adaptation and the metric before you agree to a trial.
- **A one-line baseline is a fair opponent.** **Use it when:** you start a detector for a new service: run the seasonal baseline and one of the one-liners first, and write down their scores.
- **A baseline learned on the past and scored on the future is the only fair test.** **Use it when:** a backtest looks perfect: check that the baseline week and the scored week are different.
- **A free setting such as contamination decides precision and recall.** **Use it when:** a forest or any outlier model goes into production: choose the value from a labelled backtest and write the choice down.
- **A trial of a new detector needs the same scoring as the old one.** **Use it when:** a team wants to replace a detector: run both on one labelled window and compare the episodes.

:::

## Sources

- [Zhu, Carpentier and Verbeke, "When Foundation Models are One-Liners" (ICLR 2026)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cf70320e93c08b39b1b29a348097a376-Abstract-Conference.html)
- [Park and Yoon, "A Comparative Study of Adaptation Strategies for Time Series Foundation Models in Anomaly Detection" (arXiv 2601.00446)](https://arxiv.org/abs/2601.00446)
- [Liu and Paparrizos, "The Elephant in the Room: Towards A Reliable Time-Series Anomaly Detection Benchmark" (NeurIPS 2024)](https://proceedings.neurips.cc/paper_files/paper/2024/file/c3f3c690b7a99fba16d0efd35cb83b2c-Paper-Datasets_and_Benchmarks_Track.pdf)
- [Wu and Keogh, "Current Time Series Anomaly Detection Benchmarks are Flawed and are Creating the Illusion of Progress" (arXiv 2009.13807)](https://arxiv.org/abs/2009.13807)
- [statsmodels: MSTL](https://www.statsmodels.org/stable/generated/statsmodels.tsa.seasonal.MSTL.html)
- [scikit-learn: novelty and outlier detection](https://scikit-learn.org/stable/modules/outlier_detection.html)
