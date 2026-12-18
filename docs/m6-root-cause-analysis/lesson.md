# Lesson: Root Cause Analysis and Incident History

**Milestone:** The agent produces a root cause report with evidence that resolves, and declines when it should.

<Slides src="decks/m6-root-cause-analysis.html" title="M6 — Root Cause Analysis and Incident History" />

## The job — the cause, with proof

Dev read the triage summary from module 5, the first look that says what is broken and who acts. (The **agent** is the headless Claude Code run that reads the shop's data through allowed commands; a **skill** is a short written procedure the agent loads and follows.) It said the checkout to payment call was failing. He asked three things. Was it code, a deploy or the node? Marcus says the team solved this in March, so is that true? And he wants the cause with proof he can open, not a guess.

**Root cause analysis** (RCA) is the work of finding the change or fault that started a problem, as opposed to the services that show it. Triage told Dev where to start. RCA has to say what happened there, and show how you know.

This module needs the topology file and change ledger from module 3 and the incidents and triage skill from module 5. If you skipped them, run `make catch-up-m6` from the `labs/aiops-lab` folder. It rebuilds that starting state without calling a model.

## Symptom and cause — the loud service is not the broken one

Think of a patient who comes in with a headache. The headache is real and it is what she feels. The cause may be her eyes, her blood pressure or a missed meal. A good doctor does not treat the head.

Your shop works the same way. In the lab, someone deploys a new release of `product-catalog`, and the release holds a lock on its database table. Product lookups wait for the lock, so product-catalog answers slowly. Checkout looks up every product in the order, so checkout gets slow. Every request enters through the front door, `frontend-proxy`, so the slow requests show there too. The users complain about the checkout page. The alerts fire on checkout and the front door. The service with the problem is the quiet one at the bottom.

```mermaid
flowchart LR
  D[deploy: release holds a table lock] --> C[product-catalog slow]
  C --> K[checkout slow]
  K --> F[front door slow]
  F --> U[users complain]
  K -.-> A[alerts fire here]
```

So the first rule is a direction. A service that is slow because something it calls is slow is a symptom. You look for the lowest slow service on the path, the one that got slow first and whose own callees are fine.

## Candidate ranking — topology, changes and findings

Think of a list of suspects in a detective story. You rank them by who was near the scene, who had a reason, and who was seen at the time. You still need proof before you name anyone.

The lab's ranker (`bin/rank`) does this with plain rules. It reads three things you built in earlier modules. The **topology** says who calls whom. The **change ledger** says what was deployed or edited, and when. The **findings** are what the detectors raised in module 4. A service earns points when:

- it got slower and nothing it calls got slower first (3 points),
- the services that call it got slower too, which is how users feel it (1 point for each, at most 2),
- a deploy (3 points) or a config change (1 point) was recorded on it in the 30 minutes before it slowed down,
- a detector raised a finding on it (1 point for each, at most 2), or its p95 reached five times its baseline (1 point).

"Slowed down" has one meaning in the ranker and in the lab's SQL notebook: the p95 stayed above three times the service's own baseline for three points in a row (45 seconds). A single slow sample, such as the first seconds of a load test, is not a slowdown.

The score says where to look first. It does not say why. Two things make a ranker mislead you.

First, **timing proves less than it seems**. A change recorded just before a slowdown is a strong lead, and it is also what a harmless change looks like when something else breaks at the same moment. A ledger that is missing an edit (a hand `kubectl edit`, a node change) hides the real cause. Second, **dependency evidence needs the graph to be complete**. A service that is not in the topology gets no credit for sitting at the bottom of anything, and a service that is in it can look like the origin only because the real one is missing.

## Causal graphs — what they add to a call graph and what they need

*Optional reading: the concept deck and the core lab do not cover this section. The Deep Dive picks it up.*

Think of two maps of a town. One is a road map: it shows which places are connected. The other is a plan of the water pipes: it shows which way the water flows, and what happens downstream if you close one valve. Both draw lines between the same places. Only the second answers "what if".

A call graph is the road map. A **causal graph** is the pipe plan: an arrow from A to B means that changing A changes B. With one, you can ask how much of an anomaly in checkout latency each upstream **node** (one box in the graph, here a service or a metric) explains. The method in the DoWhy library, `gcm.attribute_anomalies`, does this. It learns what normal looks like for every node from past data, then scores how unusual each node's own contribution is in the anomalous sample (the data from the bad minutes) (Budhathoki and others, ICML 2022).

It needs three things that a call graph does not. The graph must be right, and you write it by hand. The model needs enough normal data to learn each node's behaviour. And every cause must be a node: a cause that is not in the graph is blamed on the **target node**, the one you are explaining, as its own **noise**, the random part the model cannot explain. The optional lab shows that on a labelled event, and the Deep Dive shows what happens to the answer with a small sample.

## The evidence packet — a claim, a reference and a quote

Think of an exhibit in a court. Each one has a label, and anyone can ask to see it. A statement that nobody can ask to see is an opinion.

The agent's report is built the same way. Every **claim** carries a **reference**, a name that opens a saved record, and a **quote**, a few words copied from that record. A reference looks like `q:bad-deploy/change-before-onset` (a saved query result), `chg-...` (a change in the ledger), `pm-...` (a past incident), or `rank:bad-deploy` (the ranker's table). `bin/evidence` opens any of them and checks that the quote is in the record.

This is a check on one failure that matters: a claim that sounds right and has nothing under it. When the quote is not in the record, you drop the claim. You do not argue with the agent.

## The investigation procedure — propose, test, cite or decline

Think of a good colleague on a bad day. She proposes a cause, tests it with one query, keeps it if the query supports it, drops it if not, and says "I do not know yet" when she has run out of tests.

That is the procedure the `investigate-root-cause` skill gives the agent:

1. **Propose.** Rank the candidates. Take the top one.
2. **Test.** Run a query that could prove it wrong: does the slowdown start after the change? Does anything it calls slow down first?
3. **Cite or drop.** Keep a claim only with a reference that opens and a quote from it.
4. **Decline.** A root cause needs two things: a **service** and a **mechanism**. The mechanism is a recorded change before the onset, error text that names the cause, or a past incident that applies. A service without a mechanism is a lead. The verdict is `not_enough_evidence`, and the report says what would settle it.

The lab tests this on purpose. The skill ships with a one-line version of step 4: "name the top-scoring service". On `imageSlowLoad` that line says to name a loud service that has no recorded change. In the test runs on a clean export the agent did just that, and named the front door with the mechanism `unknown`; in earlier runs on other exports it sometimes declined on its own judgement. The line gives no reason to decline and no evidence standard, so the outcome is luck. You write the real rule, a service and a mechanism, with every reference opening, so the decline is principled and repeatable. You then compare the reasons the two runs give.

## Past incidents — plain search is enough

Think of the cupboard of old case files in a clinic. Nobody runs a model over them. The nurse looks up the file by the words on the card: the symptom, the medicine, the date.

Postmortems work the same way. Marcus's March incident is a Markdown file. The shop's `bin/postmortems` ranks files by how many of your words appear, with the title and error text counting double, and shows which words matched. That is enough, because the hard part is not finding the file. It is judging it.

A past incident **applies** only when the error text or the signals match and the mechanism matches. A past incident on the same service with a different cause does not. A past image slowdown caused by a CDN outside the cluster does not apply to a cluster that has no CDN. The skill `find-similar-incidents` makes the agent write the reason for each one it considers, and an empty list is a valid result.

## Where root cause analysis stands — the public benchmarks

*Optional reading: the concept deck and the core lab do not cover this section.*

Think of exam marks. A pass mark on one paper says little until you know what the paper tested.

Two public benchmarks put numbers on automated RCA. RCAEval (Pham and others, arXiv, December 2024; revised February 2025) collects 735 failure cases from three microservice systems, with fifteen reproducible baseline methods. OpenRCA (ICLR 2025) asks language models to find the root cause in telemetry from three enterprise systems; in the paper, the best result was 11.34 percent of cases, for Claude 3.5 inside the authors' RCA agent. Newer models may score differently, and any score depends on the benchmark version and who reported it.

Read these as a warning about difficulty and as a method: label your own cases, and score the agent against them. The lab does the smallest version of that, with a labelled replay of a past incident.

## Sources

- [Budhathoki and others, "Causal structure-based root cause analysis of outliers" (ICML 2022), as used by DoWhy](https://www.pywhy.org/dowhy/main/user_guide/causal_tasks/root_causing_and_explaining/anomaly_attribution.html)
- [Pham and others, "RCAEval: A Benchmark for Root Cause Analysis of Microservice Systems with Telemetry Data" (arXiv 2412.17015)](https://arxiv.org/abs/2412.17015)
- [RCAEval repository: datasets and baselines](https://github.com/phamquiluan/RCAEval)
- [OpenRCA: Can Large Language Models Locate the Root Cause of Software Failures? (ICLR 2025)](https://proceedings.iclr.cc/paper_files/paper/2025/file/d29b8d53678015079e1d245c023e49d2-Paper-Conference.pdf)
- [Microsoft OpenRCA repository](https://github.com/microsoft/OpenRCA)
- [DoWhy on PyPI, version 0.14](https://pypi.org/project/dowhy/)

## 60-second recap

:::tip[60-second recap]

- A symptom is a service that is slow because something it calls is slow. Look for the lowest slow service on the path that got slow first.
- A ranker scores candidates from topology, recorded changes and findings. It says where to look first, not why. A change just before a slowdown is a lead, not proof.
- A causal graph adds direction and "what if" to a call graph. It needs a correct graph, enough normal data, and every cause as a node. A cause that is not a node is reported as the target's own noise.
- A report is a list of claims. Each has a reference that opens a saved record and a quote that is in it. Drop a claim that fails either.
- A root cause needs a service and a mechanism. A service alone is a lead, and the verdict is `not_enough_evidence`.
- Past incidents are found by plain keyword search and judged by the reader: the same error text or signals and the same mechanism, or it does not apply.
- Public RCA benchmarks show the problem is hard. Label your own cases and score against them.

:::

For the lab: trip the bad deploy, rank the candidates, join the export with the ledger and the past incidents in SQL, read the agent's report claim by claim, make it decline on `imageSlowLoad`, and find the March postmortem on a replayed payment incident.

You will meet this again in modules 8, 10 and 12.
