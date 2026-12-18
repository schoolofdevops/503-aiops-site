# Deep Dive: Causal Inference for Operations

The lab ranked candidates with plain rules and ended with one optional run of a causal model. Part 2 goes under that model. It shows how it splits an anomaly between nodes, which assumptions that split depends on, and what happens when the graph is small or the sample is thin. It uses the seeded 14-day history from module 4, so it needs no cluster and no model account.

:::info[Where this picks up]

This page needs only the files of the `labs/aiops-lab` folder and `uv`. It does not need your lab results or a running cluster. Every command is safe to run again. The first run installs DoWhy 0.14 and its packages and takes a few minutes; later runs reuse them. Warnings and progress bars print before the result, and the numbers vary a little between runs.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

:::

## 1 — How the model splits an anomaly

Think of a class test. Each student's mark has two parts: what the hours of study explain, and the rest, which is that student's own luck on the day. If one student scores far above what her study hours predict, her luck is the unusual part. You would not give the credit to the hours.

A **structural causal model** works the same way. Each node is its parents plus its own noise: `checkout_p95_ms = f(orders_per_min, currency_p95_ms) + noise`. Fitting the model on normal history learns `f` and the usual spread of the noise for every node. For an anomalous sample, the model works backwards: it recovers the noise each node must have had, and asks how unlikely that noise is. Large attribution means that node's own noise is the unusual part. This is the method of Budhathoki and others (ICML 2022), which DoWhy exposes as `gcm.attribute_anomalies`.

```mermaid
flowchart LR
  O[orders_per_min] --> C[checkout_p95_ms]
  U[currency_p95_ms] --> C
  N1[noise] --> O
  N2[noise] --> U
  N3[noise] --> C
  P[payment: not a node] -.-> N3
```

Two consequences follow from the picture. A node with no parents in the graph can only be explained by its own noise. And a cause outside the graph, the dotted arrow, does not disappear: it lands in the target's own noise, because that is the only place left for it.

## 2 — A cause that is not a node

The script fits the three-node graph on the first week of the history and attributes the `paymentSlowdown` event, an hour in week two when checkout latency is far above what orders and currency predict. Payment is not in the graph.

```bash
uv run --python 3.13 --no-project --with dowhy==0.14 --with "pandas<3" --with pyarrow python -W ignore rca/causal.py
```

Expected output

```text
event paymentSlowdown: 4 rows in the window, model learned from 672 rows of normal history
the anomaly (window median)  orders_per_min 35.5  currency_p95_ms 54.9  checkout_p95_ms 608.3
normal (training median)     orders_per_min 37.0  currency_p95_ms 50.6  checkout_p95_ms 200.7
attribution to the anomaly in checkout_p95_ms (larger = more responsible):
  checkout_p95_ms      8.43
  currency_p95_ms      0.54
  orders_per_min      -0.27
```

Read the last four lines. The score on `checkout_p95_ms` is far above the other two, and the other two are close to zero. The model is not saying checkout is broken. It is saying that nothing in the graph explains the event. Treat a large score on the target itself as "the cause is outside this graph".

## 3 — Two small anomalies at once

In the event `orderLatencyDecoupling` each series is only a little off, about two noise units, in opposite directions: orders a little lower and latency a little higher. A threshold on either series stays quiet. Run the model on it.

```bash
uv run --python 3.13 --no-project --with dowhy==0.14 --with "pandas<3" --with pyarrow python -W ignore rca/causal.py --event orderLatencyDecoupling
```

Expected output

```text
event orderLatencyDecoupling: 6 rows in the window, model learned from 672 rows of normal history
the anomaly (window median)  orders_per_min 36.4  currency_p95_ms 54.9  checkout_p95_ms 221.0
normal (training median)     orders_per_min 37.0  currency_p95_ms 50.6  checkout_p95_ms 200.7
attribution to the anomaly in checkout_p95_ms (larger = more responsible):
  checkout_p95_ms      4.31
  currency_p95_ms      0.08
  orders_per_min      -3.74
```

Observe: which node has the largest score and the sign of the score on `orders_per_min`. Neither series is far enough off to pass a threshold alone, so a large score on one node says that its own noise is the unusual part. The sizes of these numbers are for comparing nodes within one run, not for comparing one run with another.

## 4 — The same model on twelve rows

A small system has few normal points. Here the graph is the same and the model learns from twelve rows picked at random from the first week, instead of 672. Run it for three seeds. Each seed picks different rows.

```bash
for s in 0 1 2; do uv run --python 3.13 --no-project --with dowhy==0.14 --with "pandas<3" --with pyarrow python -W ignore rca/causal.py --train-rows 12 --seed $s 2>&1 | tail -4; done
```

Expected output

```text
attribution to the anomaly in checkout_p95_ms (larger = more responsible):
  checkout_p95_ms      8.70
  orders_per_min       0.00
  currency_p95_ms      0.00
attribution to the anomaly in checkout_p95_ms (larger = more responsible):
  checkout_p95_ms      8.03
  currency_p95_ms      1.34
  orders_per_min      -0.67
attribution to the anomaly in checkout_p95_ms (larger = more responsible):
  checkout_p95_ms      8.70
  orders_per_min       0.00
  currency_p95_ms      0.00
```

Observe: whether the scores on `currency_p95_ms` and `orders_per_min` move from seed to seed while `checkout_p95_ms` stays the largest. The model fitted on a few rows learns a rough `f` for checkout, so the part it calls noise includes whatever `f` got wrong. On a small graph with a short history, the ordering of the small scores is not information.

## 5 — What the ranker cannot do either

The offline tests of the ranker include the two cases the model also gets wrong or cannot decide: a deploy recorded just before the onset on a service that did not slow down (it scores nothing), and `imageSlowLoad`, where the service that holds the fault is missing from the topology (the loud neighbour ranks first). Run them.

```bash
make test-m6
```

Expected output

```text
python3 rca/test_m6.py
..........
----------------------------------------------------------------------
Ran 10 tests in 11.991s

OK
```

Observe: the line `OK`. Both rankers, the rules and the model, share the same dependence on what is written down: the topology, the ledger, the graph. When the missing piece is a hidden cause, neither of them can name it.

## 6 — Assumptions to check before you trust an answer

The model's answer is only as good as these. Check them in this order.

1. **The graph.** Who wrote it, from what, and when? A graph built from the service graph metrics is a call graph. An arrow from caller to callee is a guess about causal direction for latency, and a wrong one for a retry storm, where the callee's load is caused by the caller.
2. **No hidden common cause.** If a shared node (a database, a DNS service, a node) slows two services at once, the model with both as separate nodes will blame each service's own noise.
3. **Stable normal behaviour.** The training window must hold the usual patterns: a daily cycle, a Monday peak. Normal data from a quiet week makes a normal busy hour look anomalous.
4. **Enough data.** Count the rows per node. Section 4 shows what twelve rows do.
5. **Validation on labelled cases.** Run it on incidents whose cause you know and write the hit rate down. RCAEval (arXiv 2412.17015) provides 735 labelled microservice failure cases for this, and the optional lab in this module runs two of them.

## 7 — A checklist for a tool that promises root causes

Use this when a vendor or a team proposes one.

1. Where does its graph come from, and can you see it?
2. What is it trained on, how many rows per node, and how is "normal" chosen?
3. What does it say when the cause is not in its graph?
4. Can it show the evidence behind each claim in a form you can open?
5. What is its hit rate on cases that you labelled yourself, and who scored it?

:::tip[Where you will use this]

- **A large score on the target node means the cause is outside the graph.** **Use it when:** a causal tool names the service that already has the alert as its own root cause: widen the graph before you believe it.
- **Direction is an assumption you write down.** **Use it when:** you draw a graph from the call graph: ask whether latency really flows from callee to caller, and whether a retry storm reverses it.
- **Few rows make the small scores noise.** **Use it when:** you fit a model on a service with a short history: count the rows per node and rerun with another seed before you rank anything.
- **A hidden common cause hides itself in each node's noise.** **Use it when:** two unrelated services slow at the same moment: look for the shared dependency before you blame either.
- **A labelled hit rate is the only fair test.** **Use it when:** a team wants to buy or build an RCA tool: run it on ten incidents whose cause the team already knows.

:::

## Sources

- [DoWhy: anomaly attribution (gcm.attribute_anomalies)](https://www.pywhy.org/dowhy/main/user_guide/causal_tasks/root_causing_and_explaining/anomaly_attribution.html)
- [Budhathoki and others, "Causal structure-based root cause analysis of outliers" (ICML 2022)](https://proceedings.mlr.press/v162/budhathoki22a/budhathoki22a.pdf)
- [DoWhy on PyPI, version 0.14](https://pypi.org/project/dowhy/)
- [Pham and others, "RCAEval: A Benchmark for Root Cause Analysis of Microservice Systems with Telemetry Data" (arXiv 2412.17015)](https://arxiv.org/abs/2412.17015)
- [OpenRCA: Can Large Language Models Locate the Root Cause of Software Failures? (ICLR 2025)](https://proceedings.iclr.cc/paper_files/paper/2025/file/d29b8d53678015079e1d245c023e49d2-Paper-Conference.pdf)
