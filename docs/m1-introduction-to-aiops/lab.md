# Diagnose and fix a shop fault with kubectl

Lena asked what AIOps would have changed in last year's 47-minute outage. You cannot answer that without a number for the manual fix. In this lab you break the checkout path of the Astronomy Shop on demand, find the cause with `kubectl` alone, and write down how long each step took. Then you run the kind of automation most teams already have, a threshold and a restart, and see it fail for a reason it cannot see. Finally you read a recorded run of the finished agent on the same fault.

What you build is a manual baseline: `evals/baseline.json` holds the times you measured. Module 12 compares the finished system against it.

Milestone: `evals/baseline.json` holds your four times, and `make check-m1` prints `PASS` on every line.

Time: about 25 minutes for the core path, on a machine that is not busy. Optional sections: about 8 minutes for the second fault, about 7 minutes for the flag list.

## Before you start

- **Environment.** The kind cluster `aiops` exists and `make prep` has left the shop running (14 pods). The shop is the trimmed OpenTelemetry Demo, a set of small services that together sell products. If you have not done that, follow the [Environment](../setup/environment.md) page first.
- **Shell.** Use the Bash or zsh terminal where `make check-tools` passed.
- **Access.** No model account and no key. Nothing in this lab calls a model.
- **Cost.** None. Everything runs on your machine, and it needs no network once the images are on the node.
- **Skipping this lab.** Run `make catch-up-m2` from the folder below. It makes sure the shop runs with every flag off, and it copies a recorded baseline into `evals/` when you have none, so Module 12 still works.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there for the whole lab. Run this once. It prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

## Part A: Break the checkout and find the cause by hand

You break checkout with a **feature flag**: a named switch in a file that a service reads at run time. In this shop the flags live in a service called `flagd`. The flag `paymentFailure` makes the payment service reject a share of the charges, and `bin/fault` is a small helper that changes the flag file. You will time yourself with `bin/baseline`, which stamps the current time into `evals/baseline.json`.

### Select the cluster and check the shop

Run both commands. The first points `kubectl` at the cluster `aiops`. The second makes `shop` the default namespace, so the commands below stay short.

```bash
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

[ Expected output ]

```text
Switched to context "kind-aiops".
Context "kind-aiops" modified.
```

Both lines confirm the change. If the first one fails, the cluster does not exist or is not running: go back to the Environment page.

List the pods. Run this as it is.

```bash
kubectl get pods
```

[ Expected output ]

```text
NAME                               READY   STATUS    RESTARTS      AGE
astronomy-db-8dd8c7757-5s285       1/1     Running   2 (98m ago)   23h
cart-7494fd4755-b2zv5              1/1     Running   0             47m
checkout-7559bbd96c-8tlhx          1/1     Running   3 (98m ago)   23h
currency-57c9f554fb-gvv7g          1/1     Running   0             4m34s
email-6bd4977dc-vrcpg              1/1     Running   2 (98m ago)   23h
flagd-b565f6dc6-9nrp9              2/2     Running   4 (98m ago)   23h
frontend-6f67768956-pdd97          1/1     Running   2 (98m ago)   23h
frontend-proxy-c465cd459-82xkl     1/1     Running   2 (98m ago)   23h
image-provider-7d7f8556fb-k7xdv    1/1     Running   2 (98m ago)   23h
payment-78b7dfdf45-ffgb8           1/1     Running   2 (98m ago)   21h
product-catalog-66f48bd9b9-kn9n8   1/1     Running   3 (98m ago)   23h
quote-7d8c6c9b99-2xdrz             1/1     Running   3 (98m ago)   23h
shipping-6c44dcbd85-8rnbw          1/1     Running   3 (98m ago)   23h
valkey-cart-7d8c5d48d9-whqlb       1/1     Running   3 (98m ago)   23h
```

You need 14 rows, each `Running` and `1/1` under `READY` (`flagd` shows `2/2`). Pod names, `RESTARTS` and `AGE` differ on your machine. If rows are missing, run `make up-shop`: it installs the shop from the chart stored in `shop/charts`, needs no network, and waits for all 14 pods.

### Open the front door and place a working order

The shop's front door is a service called `frontend-proxy`. Run this to forward it to `localhost:8080`. It keeps running in the background.

```bash
make port-forward
```

[ Expected output ]

```text
port-forward port-forward started on localhost:8080
```

If the port already answers, it says so and does nothing. Now place orders until three in a row succeed. Each order adds an item to a cart and checks out, and the script prints the result. After a fresh install the first orders can print `504` or `000` while the services warm up, and on a busy laptop that can take a few minutes. The script says so and keeps trying.

```bash
bin/try-checkout --ready
```

[ Expected output ]

```text
22:48:48 order returned 200 (1 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
22:48:51 order returned 200 (2 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
22:48:53 order returned 200 (3 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
ready
```

This machine was quiet, so three `200` lines came first and then `ready`. On a busy machine you will see some `504` lines first. Continue when the last line is `ready`. If it gives up after ten minutes, check `kubectl get pods` for a pod that is not `Running`.

Start the load now, after the shop answers, because it adds work while the services warm up. The named load profile `steady` is five shoppers browsing, adding to the cart and checking out. The command starts it in the background.

```bash
make load
```

[ Expected output ]

```text
load started, log in runs/load.log
```

### Break checkout and stamp the start

Before you break anything, predict: how many minutes will it take you to find the cause once checkout fails? Write the number down and compare it with your result at the end of Part A.

Start a clean baseline file, then stamp the start of the fault. `reset` clears any earlier run, and `mark` writes the current UTC time under the name you give it.

```bash
bin/baseline reset
bin/baseline mark fault_start
```

[ Expected output ]

```text
baseline reset
fault_start = 2026-12-17T17:20:17Z
```

Your timestamp is your own clock. Now trip the fault: set `paymentFailure` to `100%`, so the payment service rejects every charge.

```bash
make fault-payment
```

[ Expected output ]

```text
bin/fault paymentFailure 100%
2026-12-17T17:20:17Z fault paymentFailure 100% applied
```

`bin/fault` edits the live flag file inside the flagd pod, and flagd reloads it within seconds. You may also see a line that starts with `E1217` and ends with `Unknown stream id 1, discarding message`. It comes from `kubectl` and is harmless.

### Detect the failure

Wait about ten seconds for the change to reach the payment service, then place one order.

```bash
bin/try-checkout
```

[ Expected output ]

```text
422
```

`422` means the request was understood and refused. If you get `200`, wait ten more seconds and run it again. The script saved the body of the response in `/tmp/checkout.out`. Read it.

```bash
cat /tmp/checkout.out
```

[ Expected output ]

```text
{"error":"Your payment could not be processed. Please check your card details and try again.","code":"PAYMENT_FAILED"}
```

You have detected the fault: checkout is rejected with `PAYMENT_FAILED`. Stamp the time. The times you stamp are the real time you take, so run the commands from here one at a time and do not paste several together.

```bash
bin/baseline mark detected
```

[ Expected output ]

```text
detected = 2026-12-17T17:20:32Z
```

### Follow the request back, one service at a time

A checkout goes through three services: `frontend`, then `checkout`, then `payment`. Start at the front and move back one hop at a time. Ask the frontend what it logged for the failed orders. This command prints up to three long JSON lines. The output below shows the first line and marks the other two with `...`.

```bash
kubectl logs deploy/frontend --tail=50 | grep declined | head -3
```

[ Expected output ]

```text
{"level":30,"time":1797528022180,"pid":1,"hostname":"frontend-6f67768956-pdd97","trace_id":"80e523f86d169cf9c02aafe6477eea5f","span_id":"94fe9e29714b8956","trace_flags":"01","details":"failed to charge card: could not charge the card: rpc error: code = Unknown desc = Payment request failed. Invalid token. demo.user_context.loyalty_level=gold","msg":"Checkout payment declined"}
...
```

Find `"msg":"Checkout payment declined"`. The `details` field says the card could not be charged, with `Payment request failed. Invalid token`. The frontend is only reporting the failure, so the next hop is payment. The `trace_id` values and the pod name in `hostname` differ on your machine.

Ask payment itself. The command prints the first three matching lines.

```bash
kubectl logs deploy/payment --since=2m | grep -m3 'Payment request failed'
```

[ Expected output ]

```text
  body: 'Payment request failed. Invalid token. demo.user_context.loyalty_level=gold',
      message: 'Payment request failed. Invalid token. demo.user_context.loyalty_level=gold',
      stack: 'Error: Payment request failed. Invalid token. demo.user_context.loyalty_level=gold\n' +
```

Payment raises the same message, so the failure starts here and not in a caller. Is the payment pod unhealthy? List it with the label the chart puts on it.

```bash
kubectl get pods -l app.kubernetes.io/component=payment
```

[ Expected output ]

```text
NAME                       READY   STATUS    RESTARTS       AGE
payment-78b7dfdf45-ffgb8   1/1     Running   2 (100m ago)   21h
```

The pod is `Running` and `1/1`, and its last restart was long before your fault, so it did not crash. The process is healthy and it still rejects every charge. A restart should not help. Hold that thought for Part B.

Something told payment to fail, and in this shop that is a flag served by `flagd`. Look at the last lines of the flagd log. Use `-c flagd` to pick the container, because the pod has two.

```bash
kubectl logs deploy/flagd -c flagd --tail=3
```

[ Expected output ]

```text
2026-12-17T17:20:03.094Z	info	file/filepath_sync.go:124	filepath event: etc/flagd/demo.flagd.json WRITE	{"component": "sync", "sync": "fsnotify"}
2026-12-17T17:20:17.795Z	info	file/filepath_sync.go:124	filepath event: etc/flagd/demo.flagd.json WRITE	{"component": "sync", "sync": "fsnotify"}
2026-12-17T17:20:17.803Z	info	file/filepath_sync.go:124	filepath event: etc/flagd/demo.flagd.json WRITE	{"component": "sync", "sync": "fsnotify"}
```

Every line ends in `filepath event: etc/flagd/demo.flagd.json WRITE`: someone changed the flag file. The last `WRITE` lines are your change, a few seconds before your first `422`. Older lines come from earlier runs, and the times are in UTC. Now list the flags that are not off.

```bash
bin/fault list | grep -v off
```

[ Expected output ]

```text
paymentFailure                 100%
```

That is the cause: the flag `paymentFailure` is on at 100%.

### Restore the service and record the result

Stamp the diagnosis, then turn every flag off. Run both commands.

```bash
bin/baseline mark diagnosed
make fault-clear
```

[ Expected output ]

```text
diagnosed = 2026-12-17T17:20:41Z
bin/fault clear
2026-12-17T17:20:42Z fault clear  applied
```

Do not stamp the restore yet. Place orders until three in a row succeed again. That is how you know service is back.

```bash
bin/try-checkout --ready
```

[ Expected output ]

```text
22:50:42 order returned 200 (1 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
22:50:44 order returned 200 (2 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
22:50:47 order returned 200 (3 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
ready
```

The last line is `ready`. Now stamp the restore, and write down the active human minutes: the minutes you were reading and typing, not waiting. Replace the `8` with your own number. The time between detect and restore is its upper limit. Then print the file.

```bash
bin/baseline mark restored
bin/baseline minutes 8
bin/baseline show
```

[ Expected output ]

```text
restored = 2026-12-17T17:20:50Z
active_human_minutes = 8
{
  "fault": "paymentFailure",
  "fault_start": "2026-12-17T17:20:17Z",
  "detected": "2026-12-17T17:20:32Z",
  "diagnosed": "2026-12-17T17:20:41Z",
  "restored": "2026-12-17T17:20:50Z",
  "active_human_minutes": 8
}
time to detect    15 s
time to diagnose  9 s
time to restore   9 s
total outage      33 s
```

The file holds `fault_start`, `detected`, `diagnosed`, `restored` and `active_human_minutes`, and the lines below it are the elapsed seconds between steps. The values above came from a scripted run with no reading or thinking, so yours will be larger. Compare your diagnose time with your prediction.

:::tip[Evidence]

The proof is `evals/baseline.json`, not your memory of the lab. These are the numbers Module 12 is compared with.

:::

## Part B: Run the traditional automation

Most teams already have automation for this: count the errors, and when a threshold is crossed, restart the thing that looks broken. `bin/restart-on-errors` is that script. It places 5 test orders at once. If 3 or more fail, it restarts the payment deployment, tests again, and records both counts in `evals/baseline.json`. Read this excerpt; the file is already supplied, so do not edit or run it.

Filename: bin/restart-on-errors (excerpt)

```text
before=$(failures)
if [ "$before" -ge "$THRESHOLD" ]; then
  kubectl rollout restart deploy/payment -n "$NS"
  kubectl rollout status deploy/payment -n "$NS" --timeout=120s
  after=$(failures)
  bin/baseline restart "$before" "$after"
fi
```

Trip the same fault again. It prints the same two lines as before.

```bash
make fault-payment
```

[ Expected output ]

```text
bin/fault paymentFailure 100%
2026-12-17T17:20:55Z fault paymentFailure 100% applied
```

Wait about ten seconds, then run the script. On a quiet machine it finishes in seconds. On a busy one it takes one to three minutes, and up to five. It can look quiet for a while, because the test orders are waiting for their answers.

```bash
bin/restart-on-errors
```

[ Expected output ]

```text
17:21:05 placing 5 test orders at once, every 10 s, restart when 3 or more fail. Whole run: one to three minutes.
17:21:06 5 of 5 test orders failed (threshold 3)
threshold crossed: restarting deployment/payment
deployment.apps/payment restarted
Waiting for deployment spec update to be observed...
Waiting for deployment "payment" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "payment" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "payment" rollout to finish: 1 old replicas are pending termination...
deployment "payment" successfully rolled out
17:21:09 rollout finished, testing again
after the restart: 5 of 5 test orders failed
restart_script recorded
```

The times and the number of `Waiting` lines differ on your machine. Check three lines: the threshold is crossed, the restart succeeds with `deployment "payment" successfully rolled out`, and `after the restart` still reports failed orders. The script did its job and fixed nothing. It restarted a healthy process, and the cause is in `flagd`, where a restart cannot reach it.

Turn the fault off, then check that every flag is off. The second command prints nothing when no flag is on.

```bash
make fault-clear
bin/fault list | grep -v off
```

[ Expected output ]

```text
bin/fault clear
2026-12-17T17:21:21Z fault clear  applied
```

Only the first command printed. Empty output from the second one is the result you want. If a flag name appears, run `make fault-clear` again.

## Part C: Read a recorded run of the finished agent

:::note[This run is recorded]

Everything in Part C is a recording supplied with the course, so its times, such as `17:14:19Z`, are not yours. The agent did not run on your machine and nothing here calls a model. In the live labs from Module 5, a replayed run goes through the same checks as a live one and is marked as a replay.

:::

The finished agent worked this same fault. Its run folder holds the answer in a fixed format and a log of every tool call. Start with the verdict, the root cause and the action it requested.

```bash
jq '{verdict, root_cause, requested_action}' runs/recorded/m1-paymentFailure/answer.json
```

[ Expected output ]

```text
{
  "verdict": "root_cause_found",
  "root_cause": {
    "service": "payment",
    "mechanism": "feature flag paymentFailure is on at 100%, so every charge request is rejected"
  },
  "requested_action": {
    "runbook": "runbook-flag-off",
    "params": {
      "flag": "paymentFailure"
    },
    "level": "L2",
    "approval_required": true,
    "recovery_check": "checkout success rate back above target"
  }
}
```

The agent does not change anything. It requests a named runbook with typed parameters, at level L2, and waits for a human to approve. Now read the evidence behind the answer.

```bash
jq -r '.evidence[] | "\(.id)  \(.kind)  \(.finding)"' runs/recorded/m1-paymentFailure/answer.json
```

[ Expected output ]

```text
e1  metric  Frontend 422 responses went from 0 to 61 in five minutes. 500 responses stayed at 0, so this is a rejected request, not a crash.
e2  log  Frontend logs 'Checkout payment declined' with 'Payment request failed. Invalid token' on every checkout since 17:14:19Z.
e3  log  The payment service itself raises 'Payment request failed. Invalid token' for each charge. The failure starts inside payment, not in a caller.
e4  state  The payment pod is Running and Ready with 0 restarts. A restart would not change anything: the pod is not the problem.
e5  config  paymentFailure has defaultVariant 100%. flagd reloaded its flag file at 17:14:16Z, three seconds before the first 422.
```

Compare it with Part A. Evidence e2, e3 and e5 are the three things you did by hand. Evidence e4 is what would have stopped the restart script. Every item names a `tool_call`, which is a line in the log. Print the log, with each input cut to 70 characters.

```bash
jq -r '"\(.seq)  \(.tool)  \(.input[0:70])"' runs/recorded/m1-paymentFailure/tool-calls.jsonl
```

[ Expected output ]

```text
1  bash  tools/prom-query 'sum by (http_response_status_code) (increase(http_se
2  bash  kubectl logs deploy/frontend -n shop --since=5m | grep 'Checkout payme
3  bash  kubectl logs deploy/payment -n shop --since=5m | grep 'Payment request
4  bash  kubectl get pods -n shop -l app.kubernetes.io/component=payment
5  bash  tools/flag-state --flag paymentFailure
6  submit_answer  answer.json
```

Six calls: five reads and the last one, `submit_answer`. The names `tools/prom-query` and `tools/flag-state` are helpers the agent had, and you build tools like them in Module 3. The agent only reads. Its answer cites the call behind every claim, and the answer is checked against its format outside the agent.

Record what the agent asked for, so the baseline file shows you read it.

```bash
bin/baseline set recorded_run_action runbook-flag-off
```

[ Expected output ]

```text
recorded_run_action = runbook-flag-off
```

Run the check. It is read-only: it reads `evals/baseline.json` and the pod list, and it does not trip a fault or call a model.

```bash
make check-m1
```

[ Expected output ]

```text
PASS  14 shop pods ready
PASS  baseline has fault_start
PASS  baseline has detected
PASS  baseline has diagnosed
PASS  baseline has restored
PASS  the four times are in order
PASS  active human minutes recorded
PASS  restart script fired and fixed nothing
PASS  recorded run read: action noted
```

Every line should say `PASS`. A `FAIL` line names the baseline entry that is missing. Stamp it with `bin/baseline mark <name>`, or start over with `bin/baseline reset`.

## If something goes wrong

- `bin/try-checkout` prints nothing or `000`: the port-forward is not running. Run `make port-forward` again.
- The order still returns `200` right after `make fault-payment`: wait ten seconds and try again.
- The first orders print `504`, `000` or `500` after a fresh install, or while the load is running: the services are still warming up. Run `bin/try-checkout --ready` and let it wait. If it gives up after ten minutes, run `kubectl get pods` and look for a pod that is not `Running`, and give the container VM more CPUs.
- `make check-m1` fails a time check: run `bin/baseline show` and look at which of the four times is missing.

## Summary

You broke the checkout path with a flag, found the cause by following the request back one service at a time, restored it, and recorded the times in `evals/baseline.json`. You saw why a threshold and a restart fixed nothing: the process was healthy and the cause lived in configuration. And you read an agent's answer, evidence and requested action in a fixed format, with every claim tied to a tool call.

You practise the same read-the-evidence habit with real telemetry in Module 2. The fault comes back in Module 12, run through the finished system, and the numbers you recorded here are what it is compared with.

---

## Optional: Trip a second fault and diagnose it without the guide

About 8 minutes. Same method, no worked steps. Trip `paymentUnreachable`, a flag that makes checkout use a bad address for the payment service.

```bash
bin/fault paymentUnreachable on
```

[ Expected output ]

```text
2026-12-17T17:21:26Z fault paymentUnreachable on applied
```

Wait about twenty seconds, then place an order. If it prints `200`, the change has not reached checkout yet: wait ten more seconds and try again.

```bash
bin/try-checkout
```

[ Expected output ]

```text
500
```

This fault does not return `422`. Find where it fails and why. Use the same path: frontend, checkout, payment, then the flags. The payment pod is healthy here too, so ask what is different from Part A. When you have a cause, run the next command with your own words in place of the quoted text.

```bash
bin/baseline set second_fault_cause "your words here"
```

Run this to turn the fault off. It prints the time it was cleared.

```bash
bin/fault clear
```

[ Expected output ]

```text
2026-12-17T17:21:47Z fault clear  applied
```

Answer, to read after you have tried. The body of the order is `{"error":"Failed to place order."}`, and `kubectl get pods -l app.kubernetes.io/component=payment` shows payment `Running` and `1/1` with no new restarts. The frontend log holds the cause. Print it:

```bash
kubectl logs deploy/frontend --since=10m | grep -m1 'zero addresses' | jq -r .err.details
```

[ Expected output ]

```text
failed to charge card: could not charge the card: rpc error: code = Unavailable desc = name resolver error: produced zero addresses
```

Checkout was given a bad address for payment, so its name lookup returns no address. The failure happens in checkout, before any call reaches payment, and a restart of payment would not help here either. The flag is `paymentUnreachable`.

## Optional: Read the flag list and predict each symptom

About 7 minutes. The shop has more flags than the slim profile can show. Print the list of flags, their variants and a one-line description. The output has 23 lines, and the excerpt below shows four of them.

```bash
bin/fault describe
```

[ Expected output ]

```text
...
adFailure                      off,on                        Fail ad service
...
cartMetricCardinalityOverflow  off,on                        Adds the current trace ID to demo.cart.get_cart.latency to trigger SDK metric cardinality overflow. View it in the Self-Observability dashboard.
...
imageSlowLoad                  10sec,5sec,off                slow loading images in the frontend
...
kafkaQueueProblems             1sec,3sec,5sec,off            Throttles the fraud-detection consumer by sleeping N ms per consumed record (value = per-record delay in ms). Drains slower than checkout produces, so consumer lag climbs. Tune the delay live from this flag.
...
```

For each of these, write down what you expect to see in the slim shop before you read on: `adFailure`, `kafkaQueueProblems`, `imageSlowLoad`, `cartMetricCardinalityOverflow`.

Expected answers, from how the slim profile is built (these flags were not run): `adFailure` and `kafkaQueueProblems` change nothing here, because the ad and Kafka services are removed from the slim profile. `imageSlowLoad` slows images in the browser only, so no backend signal exists to find. `cartMetricCardinalityOverflow` produces no error at all: it grows a metric's label count, which you will see in Module 2. A flag does not guarantee a visible symptom, and some faults have no backend evidence. Module 6 returns to that case.

## Teardown

Nothing in the cluster needs removing: Module 2 builds on the shop you have. Run both commands. The first checks that every flag is off and prints nothing when they are. The second stops the load and the port-forward that this lab started.

```bash
bin/fault list | grep -v off
make stop
```

[ Expected output ]

```text
stopped
```

Only `make stop` printed. If a flag name appears above `stopped`, run `make fault-clear`.

What stays for Module 2: the cluster `aiops`, the 14 shop pods, and `evals/baseline.json` with your times. Module 2 starts what it needs.
