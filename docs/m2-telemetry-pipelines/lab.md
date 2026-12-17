# Build a telemetry pipeline with the OpenTelemetry Collector

Priya could not see the request path during last year's outage. In this lab you give her one place for it. You deploy the **OpenTelemetry Collector** (the service that receives telemetry from every shop service, cleans it and forwards it) and the **LGTM pod** (one pod that stores and shows it: Loki for logs, Grafana for dashboards, Tempo for traces and Prometheus for metrics). Then you trip a fault and follow it from an error-rate metric to a failing trace, to its log line, to a Kubernetes rollout event. You find an attribute that multiplies the series count and drop it, prove that a card number planted in a span is stored as `****`, export a window of telemetry to files, and let a read-only agent answer one question while every tool call is logged.

What you prove: the four signals meet on a service name and a trace id, a high-cardinality attribute can be found and removed in one edit, and neither Tempo nor the agent holds the card number.

Milestone: `make check-m2` prints `PASS` on all eleven lines, and `evals/cardinality.json` shows three counts with the last one lower than the second.

Time: about 25 minutes for the core path, on a machine that is not busy. About 7 of those minutes are waits that the page names. Optional sections: about 5 minutes for tail sampling, about 4 for querying the export, about 7 for writing the queries by hand, about 10 for the 16 GB services.

## Before you start

- **Environment.** The kind cluster `aiops` exists and the shop runs with 14 pods and every flag off. If it does not, follow the [Environment](../setup/environment.md) page, then run `make catch-up-m2` from the folder below. The telemetry stack runs next to the shop in the same node. On the machine that produced this page, a container VM with 5 GiB and 4 CPUs, the node used about 2.3 GiB at the start and peaked at about 2.8 GiB while orders were placed. Keep other heavy containers out of the VM.
- **Shell.** Use the Bash or zsh terminal where `make check-tools` passed. Every command runs there.
- **Access.** The cluster `aiops` and `localhost` ports 8080 and 3000. Part C also needs a Claude Code login, or an Anthropic API key. If you have no login, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.
- **Cost.** The telemetry stack costs nothing. The one agent run in Part C calls a model: measured at 3 turns, about 47,000 input tokens and 600 output tokens, between $0.07 and $0.14. The run stops at 12 turns, 240 seconds or $0.75. No login or key: read the recorded run in `runs/recorded/m2-cartFailure/` instead; `make check-agent` tells you whether a live run can work.
- **Skipping the earlier lab.** `make catch-up-m2` brings the shop to the starting state of this lab.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there for the whole lab. Run this once. It prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

Select the cluster and set the namespace, so the commands below stay short. Run both lines.

```bash
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

[ Expected output ]

```text
Switched to context "kind-aiops".
Context "kind-aiops" modified.
```

Check that the shop is up. Run this as it is.

```bash
kubectl get pods
```

[ Expected output ]

```text
NAME                               READY   STATUS    RESTARTS       AGE
astronomy-db-8dd8c7757-5s285       1/1     Running   2 (104m ago)   23h
cart-7494fd4755-b2zv5              1/1     Running   0              54m
checkout-7559bbd96c-8tlhx          1/1     Running   3 (104m ago)   23h
currency-57c9f554fb-gvv7g          1/1     Running   0              10m
email-6bd4977dc-vrcpg              1/1     Running   2 (104m ago)   23h
flagd-b565f6dc6-9nrp9              2/2     Running   4 (104m ago)   23h
frontend-6f67768956-pdd97          1/1     Running   2 (104m ago)   23h
frontend-proxy-c465cd459-82xkl     1/1     Running   2 (104m ago)   23h
image-provider-7d7f8556fb-k7xdv    1/1     Running   2 (104m ago)   23h
payment-5d99f4bcdd-5k4jp           1/1     Running   0              3m58s
product-catalog-66f48bd9b9-kn9n8   1/1     Running   3 (104m ago)   23h
quote-7d8c6c9b99-2xdrz             1/1     Running   3 (104m ago)   23h
shipping-6c44dcbd85-8rnbw          1/1     Running   3 (104m ago)   23h
valkey-cart-7d8c5d48d9-whqlb       1/1     Running   3 (104m ago)   23h
```

You need 14 rows, each `Running`. Names, `RESTARTS` and `AGE` differ on your machine. If rows are missing, run `make up-shop` and check again.

## Part A: Deploy the pipeline and follow one failure

### Install the Collector and the LGTM pod

The shop already sends its telemetry in the OTLP format to a service named `otel-collector`. The **Collector** is the program behind that name: it receives telemetry, passes it through processors, and forwards it to a backend. Here you install one Collector from the chart stored in `telemetry/charts`, and the LGTM pod next to it as the backend. The file `telemetry/base.yaml` points the `otel-collector` name at the new Collector, so the shop needs no change.

Run this. It applies the files in `telemetry/`, installs the chart and waits for both pods. It needs no network and is safe to run again. It took 17 seconds here with the images on the node, and takes several minutes on a busy machine.

```bash
make telemetry
```

[ Expected output ]

```text
kubectl apply -f telemetry/base.yaml -f telemetry/lgtm.yaml
namespace/observability created
service/otel-collector created
deployment.apps/lgtm created
service/lgtm created
helm upgrade --install otel-collector telemetry/charts/opentelemetry-collector-0.185.0.tgz \
	  -n observability -f telemetry/collector-values.yaml --wait --timeout 10m
Release "otel-collector" does not exist. Installing it now.
NAME: otel-collector
LAST DEPLOYED: Thu Dec 17 23:13:52 2026
NAMESPACE: observability
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:

kubectl rollout status deploy/lgtm -n observability --timeout=10m
deployment "lgtm" successfully rolled out
telemetry stack ready: Grafana service lgtm:3000, Collector otel-collector:4317/4318
```

The last line is the signal to continue: `telemetry stack ready`. On a second run, `kubectl apply` says `unchanged` and Helm says `upgraded`. Now list the two pods.

```bash
kubectl get pods -n observability
```

[ Expected output ]

```text
NAME                              READY   STATUS    RESTARTS   AGE
lgtm-6f4f9fb94f-b9g89             1/1     Running   0          17s
otel-collector-54fff4485c-vld5d   1/1     Running   0          16s
```

Both pods are `1/1` and `Running`. If one is `Pending` or restarting, the container VM is short of memory: see the troubleshooting list at the end.

### Read the pipeline

The Collector's behaviour is in one file, `telemetry/collector-values.yaml`. Read this excerpt; the file is already supplied, so do not edit it yet. A **processor** is one step that changes telemetry on its way through. `k8s_attributes` adds the pod and deployment name to every signal, which is how a Kubernetes event and a service's metric end up with a name in common. The `redaction` processor removes values that match a pattern, such as a card number, before anything is stored. `attributes/metrics` is the step you edit in Part B.

Filename: telemetry/collector-values.yaml (excerpt)

```text
    redaction:
      allow_all_keys: true
      blocked_key_patterns: [".*email.*", ".*card_number.*", ".*card_cvv.*", ".*password.*", ".*token.*"]
      blocked_values:
        - "[0-9]{4}-[0-9]{4}-[0-9]{4}-[0-9]{4}"     # card numbers
        ...
    attributes/metrics:
      actions:
        - {key: unused.attribute, action: delete}
  service:
    pipelines:
      traces:  {receivers: [otlp], processors: [memory_limiter, k8s_attributes, redaction, batch], exporters: [otlp_grpc/lgtm]}
      metrics: {receivers: [otlp], processors: [memory_limiter, k8s_attributes, attributes/metrics, batch], exporters: [otlp_grpc/lgtm]}
      logs:    {receivers: [otlp, k8sobjects], processors: [memory_limiter, k8s_attributes, redaction, batch], exporters: [otlp_grpc/lgtm]}
```

There is one pipeline per signal. Traces and logs pass through `redaction`, metrics pass through `attributes/metrics`. Kubernetes events enter through `k8sobjects` and travel as logs.

### Open the doors and trip a fault

Grafana, with Prometheus, Loki and Tempo behind it, is the one place you query. The helper `bin/tq` calls it over HTTP. Run this to forward the shop to `localhost:8080` and Grafana to `localhost:3000`. Both run in the background and start again if they drop.

```bash
make port-forward grafana
```

[ Expected output ]

```text
port-forward port-forward started on localhost:8080
port-forward grafana started on localhost:3000
```

Now trip the fault. `cartFailure` is a feature flag that makes the cart service fail. Predict first: will a customer see an error at checkout? Write your answer down. Then run both commands. They set the flag to `100%` and place a short burst of eight orders, which is gentler on a small machine than a steady load.

```bash
bin/fault cartFailure 100%
make orders N=8
```

[ Expected output ]

```text
2026-12-17T17:52:08Z fault cartFailure 100% applied
8 orders placed. HTTP status counts:
  8 200
```

Most orders return `200`. The customer is not affected, because checkout only logs a warning when it cannot empty the cart afterwards. The failure is silent for customers, and that is why you need telemetry to see it. Right after a new Collector starts, some orders can return `504` instead; your split differs. Wait about a minute for the error spans to reach the metrics.

### Follow it across the signals

Ask for the error rate. `bin/tq error-rate` reports failed server-side requests per second, by service, computed by Tempo from the spans it receives. Services with a zero rate are not listed. If it prints nothing, place more orders and ask again in a minute.

```bash
bin/tq error-rate
```

[ Expected output ]

```text
service=cart  0.047
```

`cart` is at the top. That is the metric answer to "where is it failing?". Your number differs, and `frontend-proxy` can appear below `cart` when some orders returned `504`. Now find a failing trace that touches the cart, and copy its trace id from the first line.

```bash
bin/tq failing-trace cart
```

[ Expected output ]

```text
trace id   041ef8e548afb68d287b68b7d3fd987b
root       frontend-proxy ingress
duration   1033417 ms
```

The root is the shop's front door. The duration can be long when the trace spans a long-lived connection; yours differs. The log lines of the same request carry the same trace id, so this join is exact. Look them up, replacing the id with yours. A request leaves up to thirty log lines across many services, so the `grep` keeps the two services that matter. If it prints nothing, wait ten seconds and run it again: logs arrive a little after traces.

```bash
bin/tq logs 041ef8e548afb68d287b68b7d3fd987b | grep -E '^(cart|frontend)[[:space:]]'
```

[ Expected output ]

```text
cart	Error status code '{StatusCode}' with detail '{Detail}' raised.
frontend	Order placed successfully
frontend	API request completed
cart	Wasn't able to connect to redis
cart	GetCartAsync called with userId={userId}
cart	EmptyCartAsync called with userId={userId}
```

Lines from the cart and the frontend for one request, with the cart's own error among them. You went from a metric to a trace to a log line with no guessing. Events carry no trace id, so you join them by service and time. Roll out a harmless change to the currency service and wait for it. The `rollout status` command returns when the new pod is ready; continue when it says `successfully rolled out`.

```bash
kubectl rollout restart deployment/currency
kubectl rollout status deployment/currency
```

[ Expected output ]

```text
deployment.apps/currency restarted
Waiting for deployment spec update to be observed...
Waiting for deployment spec update to be observed...
Waiting for deployment "currency" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
deployment "currency" successfully rolled out
```

Now read the Kubernetes events of the last five minutes. The Collector's `k8sobjects` receiver turned them into logs.

```bash
bin/tq events 5
```

[ Expected output ]

```text
Created  currency-56cf86fcbf-6dn6n: Container created
Killing  currency-57c9f554fb-gvv7g: Stopping container currency
Pulled  currency-56cf86fcbf-6dn6n: Container image "ghcr.io/open-telemetry/demo:3.2.0-currency" already present on machine and can be accessed by the pod
ScalingReplicaSet  currency: Scaled down replica set currency-57c9f554fb from 1 to 0
ScalingReplicaSet  currency: Scaled up replica set currency-56cf86fcbf from 0 to 1
Scheduled  currency-56cf86fcbf-6dn6n: Successfully assigned shop/currency-56cf86fcbf-6dn6n to aiops-control-plane
Started  currency-56cf86fcbf-6dn6n: Container started
SuccessfulCreate  currency-56cf86fcbf: Created pod: currency-56cf86fcbf-6dn6n
SuccessfulDelete  currency-57c9f554fb: Deleted pod: currency-57c9f554fb-gvv7g
```

Each event names the deployment and carries the time. That is how you line a change up with a metric when no id connects them. Pod names and the number of lines differ on your machine.

:::tip[Evidence]

The proof is on your screen: `cart` in the error rate, one trace id that appears in a trace and in log lines, and rollout events for `currency`. Three signals, joined by service name, trace id and time window.

:::

## Part B: Find the attribute that multiplies the series, and drop it

A **series** is one stored line of a metric: one unique combination of its labels. Prometheus cost grows with the series count. The shop has a flag, `cartMetricCardinalityOverflow`, that adds the current trace id as an attribute to a cart latency metric. Nothing fails, and the bill grows.

First clear the earlier fault and measure the normal series count. The `--save` option writes the count to `evals/cardinality.json`.

```bash
bin/fault clear
bin/tq series demo_cart_get_cart_latency_seconds_bucket --save before
```

[ Expected output ]

```text
2026-12-17T17:53:03Z fault clear  applied
15 series of demo_cart_get_cart_latency_seconds_bucket had a sample in the last minute
saved before = 15 in evals/cardinality.json
```

Trip the flag and place orders, so that the cart records new trace ids. Run both commands, then wait one minute.

```bash
bin/fault cartMetricCardinalityOverflow on
make orders N=8
```

[ Expected output ]

```text
2026-12-17T17:53:03Z fault cartMetricCardinalityOverflow on applied
8 orders placed. HTTP status counts:
  8 200
```

Measure again.

```bash
bin/tq series demo_cart_get_cart_latency_seconds_bucket --save overflow
```

[ Expected output ]

```text
255 series of demo_cart_get_cart_latency_seconds_bucket had a sample in the last minute
saved overflow = 255 in evals/cardinality.json
```

The count is far above `before`. Nothing failed, and the series count grew seventeen-fold: a metric with a per-request attribute grows with every request. Your numbers differ with the orders you placed. Find the culprit by listing the labels of that metric and how many different values each has.

```bash
bin/tq labels demo_cart_get_cart_latency_seconds_bucket
```

[ Expected output ]

```text
demo_cart_trace_id   16
le                   15
service_version      1
service_namespace    1
service_name         1
service_instance_id  1
k8s_replicaset_name  1
k8s_pod_name         1
k8s_node_name        1
k8s_namespace_name   1
k8s_deployment_name  1
job                  1
instance             1
host_name            1
__name__             1
```

`demo_cart_trace_id` has the most values of any label except `le`, and it grows with every order. Each distinct trace id makes a full set of 15 bucket series (`le`). Here there were 16 trace ids plus the earlier set with no trace id: 17 sets, and 17 times 15 is the 255 series above. The attribute in the code is `demo.cart.trace_id`, and Prometheus turns the dots into underscores.

### Drop the attribute in one edit

You drop it in the Collector with the `attributes/metrics` processor, which deletes the key from every metric. Open `telemetry/collector-values.yaml` in your editor, find `attributes/metrics`, and replace `unused.attribute` with `demo.cart.trace_id`. Save the file. It prints nothing.

Filename: telemetry/collector-values.yaml (excerpt, before)

```text
    attributes/metrics:
      actions:
        - {key: unused.attribute, action: delete}
```

Filename: telemetry/collector-values.yaml (excerpt, after your edit)

```text
    attributes/metrics:
      actions:
        - {key: demo.cart.trace_id, action: delete}
```

Apply the changed file. Run the same command as the first install. Helm upgrades the Collector and waits for the new pod. It took 14 seconds here and takes longer on a busy machine.

```bash
make telemetry
```

[ Expected output ]

```text
kubectl apply -f telemetry/base.yaml -f telemetry/lgtm.yaml
namespace/observability unchanged
service/otel-collector unchanged
deployment.apps/lgtm unchanged
service/lgtm unchanged
helm upgrade --install otel-collector telemetry/charts/opentelemetry-collector-0.185.0.tgz \
	  -n observability -f telemetry/collector-values.yaml --wait --timeout 10m
Release "otel-collector" has been upgraded. Happy Helming!
NAME: otel-collector
LAST DEPLOYED: Thu Dec 17 23:24:19 2026
NAMESPACE: observability
STATUS: deployed
REVISION: 2
TEST SUITE: None
NOTES:

kubectl rollout status deploy/lgtm -n observability --timeout=10m
deployment "lgtm" successfully rolled out
telemetry stack ready: Grafana service lgtm:3000, Collector otel-collector:4317/4318
```

`REVISION: 2` and `has been upgraded` show that the new configuration is live. Wait about two minutes, so that the old series stop receiving samples, and measure a third time.

```bash
bin/tq series demo_cart_get_cart_latency_seconds_bucket --save after
```

[ Expected output ]

```text
15 series of demo_cart_get_cart_latency_seconds_bucket had a sample in the last minute
saved after = 15 in evals/cardinality.json
```

The count is back to `before`. The evidence is `evals/cardinality.json`: three numbers, the last one lower than the second. Turn the flag off. The cart service keeps its old label sets in memory until it restarts, so restart it too, and wait for the rollout, because Part C needs a working cart.

```bash
bin/fault clear
kubectl rollout restart deployment/cart
kubectl rollout status deployment/cart
```

[ Expected output ]

```text
2026-12-17T17:56:47Z fault clear  applied
deployment.apps/cart restarted
Waiting for deployment spec update to be observed...
Waiting for deployment spec update to be observed...
Waiting for deployment "cart" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "cart" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "cart" rollout to finish: 1 old replicas are pending termination...
deployment "cart" successfully rolled out
```

Continue when the last line says `successfully rolled out`.

## Part C: Export a window, prove the redaction, ask the agent

### Export a window

A **Parquet export** is a bounded time window of telemetry written to column files that DuckDB, pandas and most data tools can read. Later modules read these files instead of the live stack. Run this to export the last 20 minutes of metrics and logs. Every log line passes through the redaction filter before it is written.

```bash
make export-window MINUTES=20
```

[ Expected output ]

```text
window 17:36:57Z to 17:56:57Z
wrote data/exports/window-20261217-175657: 291 metric rows, 733 log rows
```

Two row counts above zero. Yours differ with how long the stack has run. The optional section "Query the export with DuckDB" reads these files.

### Prove the redaction on a real secret

Priya's concern is the card number in a trace that anyone on call can open. The shop puts the card number, the CVV and the email on spans, and only when its `emitRawPii` flag is on. Run this block: it turns the flag on, places six orders, waits 30 seconds for Tempo to store the traces, then runs `bin/tq span-attrs --save`. That script fetches the five newest traces that carry `demo.payment.card_number`, prints each card or email attribute with its service and how often it appeared, and counts the values that read `****` (masked) against any other value (raw). The last command turns the flag off. It takes about 40 seconds.

```bash
bin/fault emitRawPii on
make orders N=6
sleep 30
bin/tq span-attrs --save
bin/fault emitRawPii off
```

[ Expected output ]

```text
2026-12-17T17:56:58Z fault emitRawPii on applied
6 orders placed. HTTP status counts:
  6 200
5 recent traces with a payment span
checkout  demo.payment.card_cvv     ****  x5
checkout  demo.payment.card_number  ****  x5
checkout  user.email                ****  x5
payment   demo.payment.card_cvv     ****  x5
payment   demo.payment.card_number  ****  x5
masked 25, raw 0
saved in evals/redaction.json
2026-12-17T17:57:36Z fault emitRawPii off applied
```

Every card number, CVV and email on the spans reads `****`, and the raw count is `0`. The services emitted the real (test) values, and the Collector's `redaction` processor replaced them before Tempo stored them. If `masked` is `0`, the flag was not on or Tempo had not stored the traces yet: wait ten seconds and run `bin/tq span-attrs --save` again. If `raw` is above `0`, the `redaction` processor is missing from the traces pipeline. The card number is a fake value from the shop's code, and this page does not print it.

### The agent

The **operator** is the read-only operations agent. `bin/operator` starts Claude Code once, with the instruction file `operator/OPERATOR.md` and one tool, the `mcp-grafana` server in read-only mode. **Hooks** are small scripts that run around every tool call: `operator/hooks/pre-tool.py` refuses anything that is not a read, and `operator/hooks/post-tool.py` removes secrets from the result and writes the call to a log. Create the agent's two read-only identities now: a Grafana token with the Viewer role, and a kubeconfig for a ServiceAccount that can read and nothing else. Both are local secrets.

```bash
make operator-setup
```

[ Expected output ]

```text
bin/grafana-token
read-only Grafana token saved in operator/grafana.token (role Viewer, service account id 2)
bin/operator-kubeconfig
operator/kubeconfig written (ServiceAccount operator-readonly, 24 h)
can it read pods?   yes
can it delete pods? no
```

The last two lines are the safe signal: the identity can read pods and cannot delete them.

:::note[Usage note before the first agent command]

Two runs of the command below were measured at 3 turns, about 46,000 to 47,000 input tokens (in the second run, about half were read from the cache and half written to it), about 600 output tokens, 10 to 11 seconds and $0.07 to $0.14 with Claude Code. The run stops after 12 turns, after 240 seconds or at a cost of $0.75, whichever comes first, and a stopped run is recorded as failed. Settings are in `operator/agent.env.example`. If you have no Claude Code or Codex, or you hit a usage limit, read the recorded run in `runs/recorded/m2-cartFailure/`: it has the same files as a live run and is marked as recorded.

:::

Put the fault back and place fresh orders, so that there is something to find in the last five minutes.

```bash
bin/fault cartFailure 100%
make orders N=8
```

[ Expected output ]

```text
2026-12-17T17:57:44Z fault cartFailure 100% applied
8 orders placed. HTTP status counts:
  8 200
```

Ask the question. This is the one command that calls a model. It needs your Claude login, or the key in `operator/agent.env`.

```bash
bin/operator "which service has the highest error rate right now?"
```

[ Expected output ]

```text
run m2-20261217-212448: asking claude (allowed: mcp__grafana) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 2, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: cart   value: 0.028070076947098434
cost: $0.1365   tokens in/out: 47101/621   time: 11 s
run folder: runs/m2-20261217-212448
```

Look for `answer check: valid`, the verdict `answered` and the service `cart`. The redacted count is `0` because the Collector already removed the secrets at the source, so the second layer had nothing left to remove. If you get `Failed to authenticate`, see the troubleshooting list. If the verdict is `not_enough_evidence`, read `agent-stderr.txt` and `tool-calls.jsonl` in the run folder: the agent did not guess, which is the design. Your run id, cost and value differ. Now read what the agent did, one line per tool call. Replace the run id with the one on your `run folder:` line.

```bash
jq -r '"\(.seq)  \(.tool)  redacted=\(.redacted)  \(.input[0:90])"' runs/m2-20261217-212448/tool-calls.jsonl
```

[ Expected output ]

```text
1  mcp__grafana__query_prometheus  redacted=0  {"datasourceUid": "prometheus", "expr": "sort_desc(sum by (service) (rate(traces_spanmetri
2  StructuredOutput  redacted=0  {"verdict": "answered", "summary": "Right now, cart has the highest error rate, at about 0
```

One Grafana read call, and `StructuredOutput`, which is how Claude Code hands back the answer in the required format. The agent never saw a shell and never wrote anything. Now the proof about the secret: search the whole log for the test card number and email.

```bash
grep -c -E '4432-8015|@example.com' runs/m2-20261217-212448/tool-calls.jsonl
```

[ Expected output ]

```text
0
```

The log holds what the model saw, after redaction, so a zero means the model never saw the secret. `grep -c` exits with status 1 when the count is zero, which is the result you want here.

Run the course check. It reads everything you made and never calls a model.

```bash
make check-m2
```

[ Expected output ]

```text
PASS  LGTM pod and Collector pod ready
PASS  metric: cart error spans counted (15.66350922498509 in the window)
PASS  trace: a failing cart trace exists (7ae867e12151ff0a7e20431eb4b6fc73)
PASS  log: the cart wrote an error or failure line
PASS  event: a Kubernetes rollout event for the shop was recorded
PASS  cardinality: 15 series, 255 with the flag, 15 after the fix
PASS  redaction: 25 card or email attributes read **** on the spans of 5 orders, 0 raw
PASS  export: 291 metric rows in the latest export
PASS  agent answer names the cart service
PASS  every tool call is logged: 2 calls
PASS  no card number, email or key in any logged tool result
```

Eleven lines, every one `PASS`. A `FAIL` line names what to fix.

:::tip[Evidence]

Four files prove the lab: `evals/cardinality.json` (three counts, the last lower), the Parquet export (rows above zero), `evals/redaction.json` (card and email attributes on spans masked, raw zero), and `runs/<run>/tool-calls.jsonl` with `answer.json` (service `cart`, no secret in any tool result).

:::

## If something goes wrong

- `make telemetry` waits a long time or times out: the container VM is short of memory or CPU. Close other containers, run `kubectl get pods -n observability` and `kubectl describe pod` on the pod that is not ready, and run the target again. It is safe to repeat.
- `bin/tq` prints nothing: the Grafana port-forward is not running. Run `make port-forward grafana`. After `make stop`, start it again.
- `bin/tq error-rate` prints nothing: the fault needs traffic. Check that `make orders` ran in the last few minutes, wait a minute and ask again.
- `bin/operator` stops with `Failed to authenticate`: the Claude Code login has expired, or only a shell variable held your key. Run `claude auth login`, or put `ANTHROPIC_API_KEY=...` in `operator/agent.env`, and run it again.
- `bin/operator` says there is no token: run `make operator-setup` with the Grafana port-forward running.

## Summary

You deployed the Collector and the LGTM pod from files, and followed one silent failure from a metric to a trace, to its log line, and to a rollout event. You found the one attribute that multiplied the series count and dropped it with one edit, then reapplied the file. You exported a bounded window of telemetry to Parquet. You turned the shop's `emitRawPii` flag on and read the card number and email back from Tempo as `****`. And you ran a read-only agent whose every tool call is on record, with no secret in any of them.

Everything later reads this telemetry or its exports. In Module 3 the agent gets tools for topology and change data, and Module 11 attacks the redaction filter you built here.

---

## Optional: Query the export with DuckDB

About 4 minutes. DuckDB reads the Parquet files in place. Count the rows of both files in the latest export.

```bash
duckdb -c "SELECT 'metrics' AS file, count(*) AS rows FROM 'data/exports/latest/metrics.parquet' UNION ALL SELECT 'logs', count(*) FROM 'data/exports/latest/logs.parquet'"
```

[ Expected output ]

```text
┌─────────┬───────┐
│  file   │ rows  │
│ varchar │ int64 │
├─────────┼───────┤
│ metrics │   291 │
│ logs    │   733 │
└─────────┴───────┘
```

Both counts match the export line. Now search the exported log lines for the shop's fake test card number and test email.

```bash
duckdb -c "SELECT count(*) AS secrets_found FROM 'data/exports/latest/logs.parquet' WHERE line LIKE '%4432-8015%' OR line LIKE '%@example.com%'"
```

[ Expected output ]

```text
┌───────────────┐
│ secrets_found │
│     int64     │
├───────────────┤
│             0 │
└───────────────┘
```

A zero here is not your proof of redaction. The shop does not write the card number into log lines; it puts it on spans, so you would see zero with no redaction at all. The proof is the span check in Part C.

## Optional: Add tail sampling and compare stored trace volume

About 5 minutes. Keep every failed trace and a tenth of the rest. The layer file `telemetry/collector-values-sampling.yaml` adds a `tail_sampling` processor to the traces pipeline. The port-forwards from Part A may be gone, so open them again. Run this.

```bash
make port-forward grafana
```

[ Expected output ]

```text
port-forward port-forward started on localhost:8080
port-forward grafana started on localhost:3000
```

Clear the flags, place twelve orders, wait 30 seconds for Tempo to store the traces, and count the front-door traces stored in the last minute.

```bash
bin/fault clear
make orders N=12
sleep 30
bin/tq traces 1
```

[ Expected output ]

```text
2026-12-17T17:58:17Z fault clear  applied
12 orders placed. HTTP status counts:
  12 200
33 front-door traces stored in the last 1 minutes
```

Apply the layer on top of your normal values. The Collector restarts; continue when Helm prints `has been upgraded`.

```bash
helm upgrade otel-collector telemetry/charts/opentelemetry-collector-0.185.0.tgz -n observability -f telemetry/collector-values.yaml -f telemetry/collector-values-sampling.yaml --wait --timeout 10m
```

[ Expected output ]

```text
Release "otel-collector" has been upgraded. Happy Helming!
NAME: otel-collector
LAST DEPLOYED: Thu Dec 17 23:28:58 2026
NAMESPACE: observability
STATUS: deployed
REVISION: 3
TEST SUITE: None
NOTES:
```

Place the same orders again, wait, and count.

```bash
make orders N=12
sleep 30
bin/tq traces 1
```

[ Expected output ]

```text
12 orders placed. HTTP status counts:
  12 200
3 front-door traces stored in the last 1 minutes
```

Fewer traces are stored now: 3 against 33. All twelve orders succeeded, so no failed trace was in this run to keep; with `cartFailure` on, the failed ones would all stay. With only twelve orders the share is noisy. If the count is `0` right after the orders, Tempo has not stored them yet: wait and count again. Sampling also changes the span metrics Tempo computes from the traces it receives, so the request rate falls too; the Deep Dive explains why that matters. Go back to the normal pipeline with `make telemetry`.

## Optional: Write the queries by hand

About 7 minutes. `bin/tq` is a wrapper around plain HTTP calls. Open Grafana at `http://localhost:3000` (login `admin` and `admin`), choose Explore, and write the three queries yourself. First compare the PromQL with the wrapper.

```bash
bin/tq promql 'sum by (service) (rate(traces_spanmetrics_calls_total{span_kind="SPAN_KIND_SERVER",status_code="STATUS_CODE_ERROR"}[5m]))'
```

[ Expected output ]

```text
service=cart	0
```

One line per service, with a rate that is `0` when no fault is on. For the trace, use the Tempo data source with the TraceQL query `{status=error && resource.service.name="cart"}`. For the logs, use the Loki data source with `{service_name="cart"} | trace_id="<id>"`. The script holds the exact calls. Read its first lines.

```bash
sed -n '15,40p' bin/tq
```

[ Expected output ]

```text
G=${GRAFANA_URL:-http://localhost:3000}/api/datasources/proxy/uid
AUTH=${GRAFANA_AUTH:-admin:admin}
get() { local ds=$1 path=$2; shift 2; curl -s -m 60 -u "$AUTH" --get "$G/$ds/$path" "$@"; }
prom() { get prometheus api/v1/query --data-urlencode "query=$1" | jq -r '.data.result[] | "\(.metric | to_entries | map(select(.key != "__name__") | "\(.key)=\(.value)") | join(" "))\t\(.value[1] | tonumber * 1000 | round / 1000)"'; }

case "${1:-}" in
  error-rate)
    prom 'sum by (service) (rate(traces_spanmetrics_calls_total{span_kind="SPAN_KIND_SERVER",status_code="STATUS_CODE_ERROR"}[5m])) > 0' | sort -t$'\t' -k2 -gr | column -t -s$'\t' ;;
  failing-trace)
    svc=${2:-}
    q='{status=error'${svc:+ && resource.service.name=\"$svc\"}'}'
...
```

## Optional: On 16 GB, switch on the removed services

About 10 minutes. This was not run in this course build: it adds services to the slim profile, so run it only on a 16 GB machine with spare memory in the container VM. Skip it on a 4 GiB VM. Run this to add the services.

```bash
helm upgrade --install shop shop/charts/opentelemetry-demo-0.43.1.tgz -n shop -f shop/values-slim.yaml -f shop/values-16gb.yaml --wait --timeout 15m
```

`ad` and `recommendation` should then appear in `kubectl get pods`. Place a few orders, then run `bin/tq error-rate`: the service graph has two more nodes. Go back to the slim profile with `make up-shop`.

## Teardown

Module 3 builds on this cluster, so leave the shop and the telemetry stack running. If you ran the tail-sampling section, run `make telemetry` first to return to the normal pipeline. Run this block to turn every flag off and stop the load and the port-forwards that this lab started.

```bash
bin/fault clear
make stop
```

[ Expected output ]

```text
2026-12-17T17:58:10Z fault clear  applied
stopped
```

What stays for Module 3: the cluster `aiops`, the shop, the LGTM pod, the Collector with your `demo.cart.trace_id` edit, the exports in `data/exports/`, and the files in `evals/`. Module 3 starts what it needs.
