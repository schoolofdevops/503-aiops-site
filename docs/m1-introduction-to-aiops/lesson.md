# Lesson: Introduction to AIOps and the Manual Baseline

**Milestone:** The shop runs, breaks on demand, and you have a recorded manual baseline, that is, a saved record of how long people take to fix a fault by hand.

<Slides src="decks/m1-introduction-to-aiops.html" title="M1 — Introduction to AIOps and the Manual Baseline" />

This module needs only the setup page: the tools installed and a small practice cluster (a group of machines that runs your apps) named `aiops`, created with a tool called `kind`. The starting state is the finished setup: `make check-tools` passes, the cluster exists and `make prep` has left the shop running. If you skip the lab, run `make catch-up-m2` from the `labs/aiops-lab` folder. It checks that the shop is running with every flag off, and it copies in a recorded baseline if you have none, so that module 12 still works. All twelve modules are listed on the [introduction page](../intro.md).

## The job — explain AIOps and what it would have changed

You work on the platform team at Astronomy Shop, an online retailer that sells telescopes. Lena is the engineering manager. Priya is the senior SRE (site reliability engineer, the person who keeps the shop running) and leads on-call, which is the rota of people who get paged when something breaks. Marcus is the DevOps engineer. Dev owns checkout and payment. Six weeks from now comes the Meteor Shower Sale, the biggest sales week of the year.

Last year's sale had a 47-minute checkout outage that took three people to diagnose. Such a problem, one that hurts customers and was not planned, is called an **incident**. Lena has been asked to make sure it does not happen again, without hiring. Her request to you: "Before we buy or build anything, show me what AIOps is and what it would have changed."

**AIOps** is a term from Gartner for applying AI to IT operations data{/* source: course research notes, PITFALLS pitfall m2 (jargon): AIOps is Gartner's term for applying AI to IT operations data; fact-check to confirm */}. It is nothing but using AI on the data your systems produce, to help people run them.

You cannot answer Lena with a slide. You need a clear picture of the pieces, and a number for how long the manual fix takes today. The lesson gives the picture, and the lab measures the number.

## Incident lifecycle — where the time goes

Think of a hospital emergency ward. A patient arrives, a nurse sorts the case by urgency, a doctor works out what is wrong, treatment starts, and someone checks that the patient is actually better. The slow part is working out what is wrong.

An incident follows the same path.

```mermaid
flowchart LR
  A[Detect] --> B[Triage]
  B --> C[Diagnose]
  C --> D[Restore]
  D --> E[Verify]
  E --> F[Learn]
```

- **Detect:** something notices the problem, an alert (an automatic message that a measurement crossed a limit) or a customer.
- **Triage:** someone decides how serious it is and who should look.
- **Diagnose:** someone finds the cause. This is the step where people read logs (the text records a program writes), compare dashboards (screens of graphs) and ask each other questions.
- **Restore:** someone changes something to bring the service back.
- **Verify:** someone confirms that the service is really back.
- **Learn:** the team writes down what happened.

Every AIOps idea in this course targets one of these steps. In the lab you time three of them yourself: detect, diagnose and restore. You also count the **active human minutes**, that is, the minutes a person was reading and typing, not waiting. That number matters to Lena, because it is the cost she can show finance.

## Evolution of AIOps — from models to agents

Think of the help a car gives its driver. First came the warning light on the dashboard: it tells you something is wrong, and you work out the rest. Then you could phone a mechanic, who explains the problem while you do the work. Now driver assist can steer the car itself, inside limits you set. AIOps grew up the same way, and knowing the three stages tells you what to expect from any tool a vendor shows you.

```mermaid
flowchart LR
  A["2016: Gartner names AIOps<br/>ML on big data"] --> B["Nov 2022: ChatGPT<br/>chat assistants, copilots"]
  B --> C["2024 onward: agents<br/>with tools, behind controls"]
```

- **Wave 1, machine learning on big data.** Gartner named the field in 2016, first as "Algorithmic IT Operations" and later as "AI for IT Operations"{/* source: en.wikipedia.org/wiki/AIOps citing Gartner 2016-07-01; cio.com 2017-05-30 */}. Its tools find unusual values, group related alerts and predict problems across large volumes of data. A person still does the investigation.
- **Wave 2, chat assistants and copilots.** ChatGPT was released on 30 November 2022{/* source: openai.com/index/chatgpt */}. Chat assistants arrived in operations tools: you ask in plain words and get an explanation or a draft query. A person still runs every step.
- **Wave 3, agents with tools, behind controls.** An agent calls tools to collect evidence and proposes a fix in a fixed format. Open standards for connecting models to tools appeared, such as the Model Context Protocol (MCP), published on 25 November 2024{/* source: anthropic.com/news/model-context-protocol */}. A gate and a human approve each change, and every step is logged.

This course builds the third wave without throwing away the first. Statistics and machine learning stay on the high-volume data path, where they are cheap and testable. An agent works on the decision path. A gated executor runs the action path, so nothing changes without approval. When someone asks you whether a new AIOps product is "just alert grouping" or a real agent, this picture is how you answer.

## Traditional automation vs AIOps

A thermostat switches the heater off at 25 degrees. It does what it was told, it never asks why the room is hot, and it cannot tell that someone left a window open. **Traditional automation** is the same: a script, a fixed limit, a restart. It works when the cause is known in advance.

AIOps handles the cases the thermostat cannot, where the cause is not in the rule. It reads the evidence for an incident, works out a likely cause, and proposes what to do.

In the lab you run exactly this contrast. You switch on a fault, and a script that counts errors and restarts the payment service runs when it should. It restarts a healthy process, and checkout still fails. The real cause is a **feature flag**, a setting that turns one feature on or off without a new release. The script followed its rule correctly, and the rule was wrong for this fault.

## Core components — and where your existing tools fit

You already run most of the tools below. AIOps does not replace them. It sits between them and takes over the reading and the reasoning. On-call tooling pages the right person and keeps the incident moving. ITSM, short for IT service management, holds the ticket, the change request and the approval.

| Component | What it does | The tool you already have |
|---|---|---|
| Data ingestion | Collects metrics (numbers over time), logs, traces (the path one request took across services) and events (such as a new deploy) | Your monitoring and logging stack |
| Context | Says what depends on what, who owns it, what changed | A CMDB (a database of your systems and how they connect), a service catalogue (a list of services and their owners), change records |
| Detection and correlation | Spots abnormal behaviour and groups related alerts | Alert rules, and tools that group related alerts into one |
| Diagnosis | Finds the likely cause and cites evidence | Today: a person reading dashboards |
| Remediation | Applies the fix | Runbooks (written steps for a known problem), scripts, a person typing `kubectl` (the command-line tool for talking to a Kubernetes cluster) |
| Governance | Controls who may do what, and records it | ITSM approvals, audit logs, access rules |

Vendors sell the same ideas as full-stack AIOps platforms (one product for all six jobs), event correlation layers (products that only group alerts) and operations agents (AI that investigates and acts). Here you build each component yourself, so you see which part needs a model and which does not.

## The three paths — data, decision and action

Think of a city water system. Big pipes carry all the water, all the time. That is our data path. A control room reads a short report and decides what to do. That is the decision path. A locked gate is the only thing that opens a valve, and it opens only with a signed order. That is the action path, and the gate is our **policy gate**, a check that compares each requested action with written rules and waits for a human to approve it. Nobody asks the control room to carry the water, and nobody lets it open a valve without the gate. Your system has the same three paths.

```mermaid
flowchart LR
  T[Telemetry: metrics, logs, traces, events] --> D[Data path: rules, statistics, classical ML]
  D --> P[Evidence packet per incident]
  P --> A[Decision path: AI agent]
  A --> R[Typed action request]
  R --> G{Policy gate and human approval}
  G --> E[Action path: executor]
  E --> V[Verify and audit log]
```

An **evidence packet** is a short file for one incident: the related alerts, the recent changes, the services affected, the key numbers and where each came from. A **typed action request** is a request in a fixed format. It names one approved fix from a short list, with its settings, and never free text.

| Path | What runs on it | Why |
|---|---|---|
| Data path | Every metric sample, log line, span and event, handled by deterministic logic (the same input always gives the same output), statistics and classical ML (models that learn from past data) | Volume is high. A language model, the kind of AI behind chat assistants, would be slow and expensive here |
| Decision path | One small evidence packet per incident, handled by the AI agent | Volume is low, and the work needs reasoning across topology (a map of which services call which), changes and history |
| Action path | The fix, run by a deterministic executor (the program that runs the fix) behind a policy gate | Every action must be a typed request, approved, verified and recorded |

Three consequences follow, and the rest of the course keeps coming back to them:

- **Much of the data path is not machine learning at all.** Parsing, routing, deduplication (removing repeated copies of the same alert) and grouping are plain rules. ML is used only where a labelled test, that is, a test on past cases with known answers, shows it beats the simple method.
- **The incident process does not depend on the model.** Paging and the manual process keep working if the agent fails, times out or returns nothing valid. A missing answer becomes a visible hand-off to a human.
- **Root cause analysis, finding the real cause and not just the symptom, is not solved.** "Not enough evidence" is a valid answer, and you will score the agent's claims against their sources.

### What the agent is used for, and what it is not

An **agent** here is a language model that can call tools in a loop. It reads what each tool returns and decides the next call. Its tools can be a command line, a web API or an MCP server, which is a standard way to offer tools to an AI. It follows written procedures called skills, and your permissions limit it.

It investigates, cites evidence, writes the answer in a fixed format and requests a fix. It does not score every event, remove duplicates, do threshold maths or run changes itself. That work belongs to the data path and the executor, where it is cheaper and can be tested.

### Permission levels

Think of a new engineer joining your team. First they read and suggest. Next they ask before changing anything. Only later do you let them run one trusted fix alone. The agent follows the same steps.

| Level | The agent may | Where |
|---|---|---|
| L1 | Read telemetry and context, answer and recommend | From M1 |
| L2 | Request a typed runbook action, which runs only after a human approves it | From M8 |
| L3 | Have one named runbook run without approval, inside limits | Explained in M10 and M12 |

In production you apply this per runbook. First comes shadow mode: the agent answers and nobody acts on it. Then come approved requests. A fix runs with no human only after replays (running the agent on past incidents) and a pilot (a small trial). In the recorded run you read in the lab, the agent is at L2. It asks for `runbook-flag-off` and waits.

## Course map: twelve modules, one running shop

You grow one repository, `aiops-lab/`, around a trimmed version of the OpenTelemetry Demo, a free sample online shop. It runs on `kind`. Each module adds one capability and starts from one request from the team. The [introduction page](../intro.md) lists all twelve.

At the end, an alert starts the agent. It investigates, cites evidence, requests a fix, waits for approval, verifies recovery, updates the ticket and builds an incident page. That finished system is what the recorded run in Part C of the lab shows, on the same fault you break by hand in Part A.

## 60-second recap

:::tip[60-second recap]

- Incident time goes mostly into diagnosis. You measure detect, diagnose, restore and active human minutes.
- Traditional automation runs a rule, so it fails when the cause is not in the rule. AIOps reads the evidence and proposes a cause.
- Components sit beside the tools you have: ingestion, context, detection, diagnosis, remediation, governance.
- Three paths: data (rules, statistics, ML), decision (the agent, one evidence packet per incident), action (a gated executor).
- The agent reads and requests. It does not score every event or change the cluster. Trust goes L1, L2, L3.

:::

For the lab: break the checkout path with a flag, diagnose it with `kubectl`, restore it, record the times, watch a restart script fail, and read a recorded agent run.

You will meet this again in module 12.
