# Deep Dive: Telemetry at Enterprise Scale

The lab showed one cardinality fix, one export and one redaction filter. Part 2 goes below them. It reads the series count where the database keeps it, shows where the SDK itself gives up, checks what the Collector can do besides dropping an attribute, explains why sampling changes your metrics, draws the Kafka-buffered pipeline, and turns an exported window into a cost estimate. You use this layer when a bill arrives that nobody can explain, when a dashboard slows down for everyone, or when the platform team asks whether the Collector can survive a backend outage.

:::info[Where this picks up]

This page needs the shop, the telemetry stack from `make telemetry` and the Grafana port-forward. It does not need your lab results. Every command below is safe to run again.

```bash
cd 503-aiops-labs/labs/aiops-lab && make telemetry && make grafana
```

If you have no export yet, run `make export-window` once in section 6 before the cost query. Sections 1 and 2 read the live database, so they show whatever your shop produced in the last few minutes. Run `make orders` first if it has been quiet.

:::

## 1 — Read the series count from the database

In the lab you counted series for one metric. At work the first question is different: which metric is the problem? Prometheus keeps the answer itself. Think of the stock register of a warehouse that lists which shelf holds the most boxes. You do not walk the aisles.

```bash
bin/tq tsdb
```

[ Expected output ]

```text
metrics with the most series:
  900	traces_spanmetrics_latency_bucket
  270	demo_cart_get_cart_latency_seconds_bucket
  240	http_client_request_duration_seconds_bucket
  210	http_server_request_duration_seconds_bucket
  153	traces_service_graph_request_client_seconds_bucket
labels with the most values:
  205	__name__
  67	le
  49	span_name
  16	demo_cart_trace_id
  15	error_type
```

The first list is the metrics with the most series. The second is the labels with the most distinct values. Run right after the lab, as it was here, the list still shows `demo_cart_get_cart_latency_seconds_bucket` and the label `demo_cart_trace_id`: the series from the overflow flag are still in Prometheus' recent data even though the Collector now drops the attribute. A fix in the pipeline stops new damage; it does not erase what was stored, and the series age out with retention. Without that leftover, the top metric is `traces_spanmetrics_latency_bucket`, which Tempo derives from every span, one series per service, operation, status and histogram bucket: telemetry you did not write can be the biggest line on the bill. Your counts differ. A label with thousands of values, such as a user id, would rise to the top of the second list, and it is a candidate for dropping or for being turned into a log field.

This matters when a monitoring bill jumps: the top of this list names the metric, and the label list names the attribute, without anyone reading dashboards.

## 2 — The overflow series, where the SDK gives up

The OpenTelemetry SDK inside the cart service also limits cardinality. By default it keeps at most 2,000 distinct attribute sets per metric. Past that limit it stops creating new series and folds the rest into one series that carries the attribute `otel.metric.overflow="true"`. Think of a cinema that stops issuing numbered seats once the hall is full and hands out one "standing" ticket for everybody else. The count stays correct, but you can no longer tell the people apart.

```mermaid
flowchart LR
  A[Request with a unique trace id] --> B{SDK limit reached?}
  B -->|no| C[New series per trace id]
  B -->|yes| D[One overflow series]
  C --> E[Collector]
  D --> E
  E --> F[Prometheus]
```

```bash
bin/tq promql 'count({otel_metric_overflow="true"})'
```

[ Expected output ]

```text
```

The capture block is empty on purpose: on lab traffic the command prints nothing at all, because the cart stays far below the limit. The default limit in the OpenTelemetry specification is 2,000 attribute sets per metric, and a lab run of a few dozen orders adds only a few dozen trace ids. A non-zero count tells you the application already hit its own limit, so the numbers behind that metric are blurred even if your database looks fine. The SDK limit protects the application's memory. It does not protect your bill, which is why you still drop the attribute at the Collector.

This matters when someone asks why a latency panel shows a flat line and a label named `overflow`: the answer is in the SDK, and the fix is in the attribute.

## 3 — What the Collector can do besides drop an attribute

You edited one processor in the lab. The Collector has many more. The image you run is a specific build, so check what it contains before you design around a component.

```bash
kubectl exec -n observability deploy/otel-collector -- /otelcol-k8s components | grep -E "^ +- name: (tail_sampling|redaction|filter|transform|kafka|k8s_attributes)"
```

[ Expected output ]

```text
    - name: filter
    - name: k8s_attributes
    - name: redaction
    - name: tail_sampling
    - name: transform
```

`kubectl exec` can add a harmless line starting `Unknown stream id 1, discarding message`; it is left out above. Read the list as a menu. `filter` and `transform` drop or rewrite telemetry by rule. `tail_sampling` keeps whole traces by outcome. And there is no `kafka` line at all: the Kubernetes build you run has no Kafka exporter or receiver, which matters for section 5. A component missing from the list means you need a different build of the Collector, such as the contrib image or one you assemble yourself, and that is a decision for your platform team, not a config edit.

This matters when a design review says "we will just sample in the Collector": run this command first, and you know whether the build in front of you can.

## 4 — Sampling changes your metrics

In this stack the span metrics, the `traces_spanmetrics_calls_total` series you used for the error rate, are computed by Tempo from the spans it receives. Think of a school that estimates attendance from the sign-in sheets it gets. If half of the sheets are thrown away before they arrive, the estimate halves, even though the same number of students came.

Tail sampling in the Collector, placed before Tempo, does exactly that to your rates: if you keep every error and one in ten successes, the calls rate falls, and the error share rises. Two ways to stay correct are to compute span metrics in the Collector before sampling (the `spanmetrics` connector), or to keep sampled and unsampled traffic on separate paths.

```bash
kubectl exec -n observability deploy/lgtm -- grep -n -A6 "metrics_generator:" /otel-lgtm/tempo-config.yaml
```

[ Expected output ]

```text
36:metrics_generator:
37-  processor:
38-    span_metrics:
39-      dimensions:
40-        - service_name
41-        - operation
42-        - status_code
--
51:    metrics_generator:
52-      processors: [service-graphs, span-metrics]
```

The block shows where the generator writes its output. Anything that removes spans before Tempo changes what it counts.

This matters when you add sampling to cut cost and the error-rate alert goes quiet or the traffic graph drops: the sampling rule, not the shop, moved the number.

## 5 — A Kafka-buffered pipeline

A single Collector sends straight to the backend. If the backend is slow or down, the Collector's queue fills, then it drops data. At enterprise scale you split the work into two tiers with a queue between them. Think of a courier company: the pickup vans deliver parcels to a central warehouse, and separate trucks carry them onward. If the road is blocked, parcels wait in the warehouse and nothing is lost.

```mermaid
flowchart LR
  S[Services] --> C1[Collector tier 1: receive, enrich, redact]
  C1 -->|kafka exporter| K[(Kafka topic)]
  K -->|kafka receiver| C2[Collector tier 2: sample, batch]
  C2 --> B[Backend: Prometheus, Loki, Tempo]
```

The lab cluster does not run Kafka, and section 3 showed that its Collector build has no Kafka components, so this section is a design to read and not a deployment. You would run the two tiers on the contrib image or a custom build. The file below holds the first tier, kept in the repository next to the others.

```bash
sed -n '1,18p' telemetry/kafka-buffered.example.yaml
```

[ Expected output ]

```text
# Two Collector tiers with Kafka between them. A design to read: the lab cluster does not run Kafka.
# Tier 1: receive, enrich, redact, publish. Small and stateless.
---
tier1:
  receivers:
    otlp: {protocols: {grpc: {}, http: {}}}
  processors:
    k8s_attributes: {}
    redaction:
      allow_all_keys: true
      blocked_values: ["[0-9]{4}-[0-9]{4}-[0-9]{4}-[0-9]{4}"]
  exporters:
    kafka/traces: {brokers: ["kafka:9092"], topic: otlp_spans, protocol_version: 2.8.0, sending_queue: {enabled: true, queue_size: 5000}}
    kafka/logs:   {brokers: ["kafka:9092"], topic: otlp_logs,  protocol_version: 2.8.0}
  service:
    pipelines:
      traces: {receivers: [otlp], processors: [k8s_attributes, redaction], exporters: [kafka/traces]}
      logs:   {receivers: [otlp], processors: [k8s_attributes, redaction], exporters: [kafka/logs]}
```

Tier 1 is small and stateless: it enriches, redacts and publishes. Tier 2 reads at its own pace, samples and writes. Redaction belongs in tier 1, so a secret never enters the queue. The cost of the design is one more system to run and a delay between the event and its arrival, which is why small setups do not use it.

This matters when a backend upgrade or an outage is planned: with a queue in the middle, you can stop tier 2 for an hour and replay the backlog afterwards.

## 6 — A cost estimate from your own export

Cost models need three volumes: series stored, log bytes ingested and spans stored. The lab export gives you the log bytes for a real window. Scaling that to a day is plain arithmetic, and DuckDB does it from the file.

```bash
make export-window MINUTES=15 NAME=cost-window
```

[ Expected output ]

```text
window 18:02:13Z to 18:17:13Z
wrote data/exports/cost-window: 78 metric rows, 342 log rows
```

Now count the lines and bytes of that window and scale them to a day.

```bash
duckdb -c "SELECT count(*) AS lines, sum(length(line)) AS bytes, round(sum(length(line)) / 15.0 * 60 * 24 / 1e6, 1) AS mb_per_day_at_this_rate FROM 'data/exports/cost-window/logs.parquet'"
```

[ Expected output ]

```text
┌───────┬────────┬─────────────────────────┐
│ lines │ bytes  │ mb_per_day_at_this_rate │
│ int64 │ int128 │         double          │
├───────┼────────┼─────────────────────────┤
│   342 │  37664 │                     3.6 │
└───────┴────────┴─────────────────────────┘
```

The result is an estimate for the 14 shop pods under a small, steady load, not a forecast. Multiply by your own price per gigabyte ingested and by the days of retention. The point is the method: measure a bounded window, scale it, then ask which service produced most of the bytes.

```bash
duckdb -c "SELECT service, count(*) AS lines, sum(length(line)) AS bytes FROM 'data/exports/cost-window/logs.parquet' GROUP BY service ORDER BY bytes DESC LIMIT 5"
```

[ Expected output ]

```text
┌─────────────────┬───────┬────────┐
│     service     │ lines │ bytes  │
│     varchar     │ int64 │ int128 │
├─────────────────┼───────┼────────┤
│ unknown_service │    16 │  19192 │
│ frontend-proxy  │    24 │   6188 │
│ checkout        │    48 │   3132 │
│ cart            │    48 │   2472 │
│ product-catalog │    26 │   1972 │
└─────────────────┴───────┴────────┘
```

Look at the first row: 16 lines from `unknown_service` carry more than half of all bytes. Those are the Kubernetes events, which arrive as large JSON records with no service name. The biggest source of log volume is the platform, not the application, and it has no owner until you give it one with a processor.

This matters when finance asks what the new service will add to the telemetry bill: you export a window from a comparable service, scale it and answer with a range.

## Teardown

Remove only what this page created, and leave the telemetry stack running for module 3.

```bash
bin/fault clear
rm -rf data/exports/cost-window
```

[ Expected output ]

```text
2026-12-17T18:17:15Z fault clear  applied
```

The `rm` prints nothing. If `data/exports/latest` pointed at `cost-window`, run `make export-window MINUTES=20` once so that it points at a real folder again.

:::tip[Where you will use this]

- **The database knows which metric and which label cost the most.** **Use it when:** the monitoring bill jumps or dashboards slow down: run `bin/tq tsdb`, name the metric and the label, and send that to the owning team.
- **The SDK folds extra series into an overflow series.** **Use it when:** a panel shows a flat line or a series labelled overflow: the application already hit its limit, so drop the attribute at the Collector and do not trust the blurred numbers.
- **The Collector build decides what you can design.** **Use it when:** a design review proposes sampling, filtering or Kafka: list the components in your image first.
- **Sampling before Tempo changes the span metrics.** **Use it when:** you add sampling and an error-rate alert goes quiet: compare the sampling rule with where the metrics are computed.
- **A queue between two Collector tiers turns an outage into a delay.** **Use it when:** a backend is planned for maintenance or has lost data before: split collection from writing and put redaction in tier 1.
- **A bounded export, scaled, is a cost estimate.** **Use it when:** a team asks what a new service adds to the telemetry bill: export a comparable window and answer with bytes per day per service.

:::
