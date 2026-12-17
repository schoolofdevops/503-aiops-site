# Deep Dive: Anomaly Detection with Statistics and Machine Learning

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
- Wu and Keogh (arXiv 2020, ICDE 2022) showed that 316 of the 367 Yahoo series (86.1 percent) can be solved by a one-line detector, so a method that "wins" a popular benchmark may have solved a trivial problem. They name four flaws: triviality, unrealistic anomaly density, mislabelled ground truth and run-to-failure bias. The lesson keeps one paragraph on this, and the slide that showed it was moved here because no lab step uses it.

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
one-line baselines, second week, flag at 6.0 robust standard deviations of the score, at least 2 points in a row
baseline                   episodes  true   false  precision  recall  events missed
moving-window variance     14        2      12     0.143      0.667   orderLatencyDecoupling
squared difference         8         1      7      0.125      0.333   orderLatencyDecoupling, paymentSlowdown
```

Read the precision column against the seasonal baseline from `make score-seasonal` (precision 0.667, recall 0.667). A one-liner flags a point because it changed, and the seasonal baseline flags a point because it differs from the same time last week. The moving-window variance finds the same recall, 0.667 (`paymentSlowdown` and `emailMemoryLeak`, and it misses `orderLatencyDecoupling`), but it raises 14 episodes against the baseline's 3, and 12 of them are false: its precision is 0.143. The squared difference raises 8 episodes, 7 of them false, and finds only one fault. Neither beats the seasonal baseline on this history, and neither is useless: a one-liner costs nothing to run and is a fair opponent. When it ties or beats a new model, the new model has shown nothing yet. Your numbers match these, because the history is seeded.

## 3 — Why the baseline week is not scored

The lab learns the baseline from week one and scores week two. The alternative is to fit a decomposition to all 14 days at once. **MSTL**, from `statsmodels`, splits a series into a trend and several repeating patterns, each smoothed with LOESS (local fitting), and leaves a residual. It looks neat, so try it. `detect/mstl_demo.py` fits it, with robust weights, to the checkout latency of both weeks and prints the largest residual score at four places.

```bash
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 python detect/mstl_demo.py
```

[ Expected output ]

```text
MSTL, periods 96 and 672, robust, fitted on all 14 days of checkout_p95_ms
place                                        largest |z| of what is left over
Monday 30 Nov 09:00-11:00 (week 1)           31.4
Monday 07 Dec 09:00-11:00 (week 2)           29.7
paymentSlowdown, Wed 09 Dec (week 2)         74.4
the same hours one week earlier (week 1)     1.4
compare: the week-1 baseline used by detect.py scores the second week only; this fit scores both weeks.
```

Compare the two Monday rows with the `paymentSlowdown` row. Both Monday mornings, which are normal, leave a residual near 30 (31.4 and 29.7), and the fault leaves 74.4, while the same hours one week before the fault leave 1.4. So the fit separates a fault from a quiet hour, but it cannot separate a normal Monday from a fault: with only two weekly cycles, each slot of the week has two values, and a smoother has very little to work with, so the Monday peak is left over instead of being absorbed into the pattern. A flag at 4 would page on both Mondays. The seasonal baseline of the lab does not have this problem, because it compares the second Monday with the first. The working rule holds: fit the baseline on the past, score the future, and keep the baseline week out of the score.

## 4 — The setting that moves the forest

The prepared comparison used a contamination of 0.05. **Contamination** is the share of the data you tell the forest is abnormal. It decides the cut-off, so the forest always flags about that share of points, whatever the data. Run the same comparison at two other guesses.

```bash
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 --with scikit-learn==1.10.0 python detect/ml_compare.py --contamination 0.02
```

[ Expected output ]

```text
scored on the second week, whole system (any series flagged); forest: 200 trees, contamination 0.02, random_state 0, scikit-learn 1.10.0
detector                                   episodes  true   false  precision  recall  events missed
seasonal baseline                          3         2      1      0.667      0.667   orderLatencyDecoupling
isolation forest on raw values             2         1      1      0.5        0.333   emailMemoryLeak, orderLatencyDecoupling
isolation forest on all four misses        2         2      0      1.0        0.667   orderLatencyDecoupling
isolation forest on two related misses     2         1      1      0.5        0.333   emailMemoryLeak, orderLatencyDecoupling
```

```bash
uv run --no-project --with numpy --with "pandas<3" --with pyarrow --with statsmodels==0.15.0 --with scikit-learn==1.10.0 python detect/ml_compare.py --contamination 0.10
```

[ Expected output ]

```text
scored on the second week, whole system (any series flagged); forest: 200 trees, contamination 0.10, random_state 0, scikit-learn 1.10.0
detector                                   episodes  true   false  precision  recall  events missed
seasonal baseline                          3         2      1      0.667      0.667   orderLatencyDecoupling
isolation forest on raw values             10        4      6      0.4        0.667   orderLatencyDecoupling
isolation forest on all four misses        13        10     3      0.769      0.667   orderLatencyDecoupling
isolation forest on two related misses     14        11     3      0.786      1.0     none
```

Read the episodes, the false column and the recall of each forest row, and compare with the prepared table at 0.05 from the lab. At 0.02 the forest on two related misses finds nothing the seasonal baseline missed and loses the leak too (recall 0.333), while the forest on all four misses becomes the best row of the table (precision 1.0, recall 0.667). At 0.10 the forest on raw values raises 10 episodes, 6 of them false (precision 0.4), and the forest on two related misses finds every fault (recall 1.0) with 14 episodes, 3 of them false. The data and the forest are the same; which row looks best changes with the guess. Nothing in the data tells you the right value, and a model with a free setting that decides its precision and recall needs a labelled backtest before anyone trusts it, which is the lab's rule again.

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
