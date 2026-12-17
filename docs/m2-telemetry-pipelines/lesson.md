# Lesson: Telemetry Pipelines for Logs, Metrics, Traces and Events

**Milestone:** The checkout path is visible in all four signals, and a redacted window is exported.

<Slides src="decks/m2-telemetry-pipelines.html" title="M2 — Telemetry Pipelines for Logs, Metrics, Traces and Events" />

This module needs the running shop from module 1: the cluster `aiops`, the 14 shop pods and every feature flag off. A feature flag is a built-in switch in the shop; module 1 used one to turn on a fault. If you skipped module 1, run `make catch-up-m2` from the `labs/aiops-lab` folder. It starts the shop and clears the flags, and that is the starting state for this module.

## The job — see the whole checkout path in one place

Priya leads on-call at Astronomy Shop. After last year's outage she said: "I had four terminals open and still could not see the request path. I want every signal for checkout in one place."

She is describing a pipeline problem before it is a tool problem. The shop already produces the evidence. It sits in four places, in four formats, with no shared key. In this module you collect it, clean it, connect it and export a slice of it. The agent you meet at the end, an AI model such as Claude or Codex that calls tools to read your systems and answers in a fixed format, reads this telemetry, so what you build here limits what the agent can ever know.

## The four signals — one question each

Think of a corner shop. The electricity meter gives you a number that changes with time. The shopkeeper's diary says what happened and when. A courier's tracking page shows where one parcel went, hub by hub. A notice board by the door lists what changed today: a new delivery, a repaired fridge. Each answers a different question, and you need all four.

| Signal | What it is | The question it answers | In this lab |
|---|---|---|---|
| **Metrics** | Numbers sampled over time, kept as time series (one line on a graph) | Is something wrong, and how much? | Error rate per service, in Prometheus |
| **Logs** | Text records of single events | What exactly happened here? | The failing line from the cart, in Loki |
| **Traces** | The path of one request across services, as spans (one timed step each) | Where did this request go, and where did it fail? | One failed checkout, in Tempo |
| **Events** | Records of changes in the platform itself | What changed just before it broke? | A Kubernetes rollout event |

Metrics are cheap and good for alerting, but they cannot tell you why. Logs say why, and they cost the most to store. Traces connect the services. Events are the signal teams forget, and they answer the first question every on-call person asks: what changed?

## OpenTelemetry and the Collector — one pipeline, three stages

**OpenTelemetry** (OTel) is the open standard for producing and sending telemetry: one set of libraries in your code and one wire format, called OTLP, for all signals. The shop's services already speak it. They send OTLP to an address and do not care what lies behind it.

Behind that address sits the **Collector**, a small program that receives telemetry, changes it and passes it on. Think of the sorting centre of a post office. Parcels arrive from many senders. The centre reads each label, stamps the area code, takes out anything that must not travel, and puts parcels into bags for the right truck. The Collector has the same three stages: **receivers** take data in, **processors** change it, **exporters** send it out.

```mermaid
flowchart LR
  S[Shop services] -->|OTLP| R[Receivers]
  K[Kubernetes events] --> R
  R --> P[Processors: add pod name, remove secrets, drop attributes, batch]
  P --> E[Exporters]
  E --> L[LGTM pod: Prometheus, Loki, Tempo]
  L --> G[Grafana, your queries, the agent]
```

Why put a Collector in the middle at all? Because it is the one place where you can fix things for every service at once. Add the Kubernetes pod name to every signal. Remove a card number before it is stored. Drop an attribute (a key-value pair attached to a signal, such as `service=cart`) that is costing you money. Without it, each of those is a code change in every service.

The lab uses **grafana/otel-lgtm**, one pod that bundles Loki (logs), Grafana, Tempo (traces) and Prometheus (metrics), so you can run a full backend on a laptop. In production these run as separate, scaled services. The idea does not change.

## Join keys — how to follow one request across signals

Four stores are useless if you cannot get from one to the next. You need keys that appear in more than one signal.

- **Service name.** Every signal says which service produced it. This is the first join: the error-rate metric names `cart`, so you look at `cart` traces and `cart` logs.
- **Trace id.** A request gets one id, and every span of it carries that id. If the application writes the id into its log lines, you can go from a failing trace to the exact log line. Where a trace id is present, use it. It is exact.
- **Time window.** Metrics and events usually carry no trace id. A rollout event says which deployment changed and when. You line it up with the metric by service and time: "the error rate moved at 10:42, the cart rollout was at 10:41."

Keep that order in mind. Use the trace id when you have it. When you do not, join on service and a narrow time window, and say in your notes that the join is by time and not by id. An agent should do the same, and the answer format you use later asks it to cite its evidence for that reason.

One more point on keys. The Collector's `k8s_attributes` processor adds the pod and deployment name to everything that passes through. That is how a Kubernetes event and a service's metric end up with a common name to join on.

## Telemetry at scale — cardinality, sampling, buffering and cost

**Cardinality** is the number of distinct time series a metric produces. A series exists for every distinct combination of label values. A label is what Prometheus calls a metric's attribute: the same key-value pair under another name. Think of a wedding register. A line per table is short. A line per guest, repeated for every course served, is a book. A metric with a label for `service` and `status_code` has a few dozen series. Add a label whose value is different on every request, such as a user id or a trace id, and it has a new series for every request.

That is the failure you will trigger in the lab. The shop has a feature flag, `cartMetricCardinalityOverflow`, that adds the current trace id to a cart latency metric. Nothing breaks. No alert fires. The series count and the bill rise, and queries slow down. You find the attribute, drop it in one Collector processor, and measure again. The Collector is the right place for this fix because the attribute comes from application code you may not own.

Three more levers control volume and cost:

- **Sampling** keeps only some traces. *Head sampling* decides when the request starts, which is cheap but blind: it cannot know the request will fail. *Tail sampling* waits until the trace is complete, then keeps all the errors and slow ones and a small share of the rest. It needs memory in the Collector and all spans of a trace on the same instance. You try it in an optional section.
- **Buffering** protects you when the backend is slow or down. Small setups use the Collector's queue. Large ones put a message queue such as Kafka between a collecting tier and a writing tier, so a burst waits instead of being lost. The Deep Dive covers it.
- **Retention** decides how long each signal is kept. Metrics are kept longest because they are cheap. Logs and traces are kept for days.

What does telemetry cost? Mostly volume ingested, series stored and days retained. That is why the order of work is: remove what nobody reads, then sample, then buffer. The Deep Dive puts numbers on it.

## Files for agents, and what leaves the building

An agent can read telemetry in two ways. It can call an API again and again, one page at a time. Or it can work on a file.

Imagine looking up a year of train bookings. Through a small window, a clerk hands you one page per request and you read each one. Or you are handed the register and a calculator. The window costs a turn of the agent for every page, and every page goes into the model's context, which is slow and expensive. With a register, one SQL query does the counting and the model sees only the answer rows.

So the lab exports a bounded window of metrics and logs to Parquet (a compact column file format) and counts rows with DuckDB, a small database that queries such files directly. Metrics and logs are good at this. Questions of the kind "which service has the highest error rate right now?" are different: they are one small, live query, and the agent asks Prometheus directly.

Now the part that matters for governance. **Everything a tool returns goes to a model provider.** Telemetry holds more than numbers. A span attribute can carry an email address or a card number, and a log line can carry a key. If the agent reads it, it has left your building. There are three layers of defense, and the lab builds all three:

1. **At the source.** The Collector's redaction processor removes known patterns before storage. A value that was never stored cannot be read by anyone.
2. **At the agent.** A hook, a small program that Claude Code runs after every tool call, filters the result again before the model sees it. This catches what the Collector missed.
3. **In the record.** The same hook script then writes every tool call to `runs/<run-id>/tool-calls.jsonl`, after redaction, so you can prove later what the model saw.

Underneath all three is a read-only identity. The agent's Kubernetes access is a ServiceAccount that can only read (get, list and watch) and never change or delete anything. Its Grafana token has the Viewer role. Kubernetes access rules are the real boundary. The hooks and the instruction file are additional layers, not substitutes. You attack this filter in module 11.

## 60-second recap

:::tip[60-second recap]

- Four signals answer four questions: metrics (how much), logs (what exactly), traces (where), events (what changed).
- The Collector is the single place to enrich, redact, drop and batch telemetry for every service: receivers, processors, exporters.
- Join on the trace id when it exists. Otherwise join on service and a narrow time window, and say so.
- Cardinality is the series count. A per-request label multiplies it. Drop the attribute in the Collector, then measure again.
- Sampling, buffering and retention control volume and cost. Export a bounded window to files when an agent must analyse a lot of data.
- Everything a tool returns reaches the model provider: redact at the source and at the agent, log every call, and give the agent a read-only identity.

:::

For the lab: deploy the Collector and the LGTM pod, follow a failing cart request across metric, trace, log and event, find and drop a high-cardinality attribute, export a window, and read an agent's tool calls to confirm the secret was removed.

You will meet this again in module 11.
