# Lab: Introduction to AIOps and the Manual Baseline

**Your project gains:** The shop runs, breaks on demand, and you have a recorded manual baseline.

**Time:** about 20 minutes core. Optional sections: about 8 minutes for the second fault, about 7 minutes for the flag list.

Lena asked what AIOps would have changed in last year's 47-minute outage. You cannot answer that without a number for the
manual fix. In this lab you break the checkout path on demand, find the cause with `kubectl` alone, and write down how long
each step took. Then you run the kind of automation most teams already have, a threshold and a restart, and see it fail
for a reason it cannot see. Finally you open a recorded run of the finished agent on the same fault.

Everything you measure here is the baseline that M12 compares against. If you skip this lab, `make catch-up-m2` supplies a recorded baseline.

Setup is already done: the tools are installed, the images are pulled and the `kind` cluster `aiops` exists. Run every
command from the `aiops-lab/` folder of your clone (`labs/aiops-lab`).

## Part A: Break it, find the cause by hand, restore, record

**Install** the slim shop from the chart stored in `shop/charts` (version `0.43.1`) with the values file `shop/values-slim.yaml`. The target runs `helm upgrade --install` from that file, so it needs no network, and waits for all 14 pods.

```
make up-shop
```

Observe: helm ends with `STATUS: deployed`. It took about a minute here with the images already on the node. A cold machine takes a few minutes.

**Point** `kubectl` at the cluster and set the namespace once, so the commands below stay short.

```
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

**Open** the shop's front door on `localhost:8080` and start the named load profile, `steady`: five shoppers browsing, adding to the cart and checking out. Both run in the background.

```
make port-forward load
```

Place one order through the front door. This is the plain thing, working. The script prints the HTTP status. Right after a fresh install the first order can print `504` while the services warm up. Wait half a minute and run it again.

```
bin/try-checkout
```

[ Expected output ]

```
200
```

Predict before you go on: how many minutes will it take you to find the cause once checkout breaks? Write the number down. You will compare it with the result.

Stamp the start of the fault, then trip `paymentFailure` at 100%.

```
bin/baseline mark fault_start
```

```
make fault-payment
```

Wait about ten seconds for the change to reach the payment service, then place an order again.

```
bin/try-checkout
```

[ Expected output ]

```
422
```

**Read** the body of the failed order. The script saved it in `/tmp/checkout.out`.

```
cat /tmp/checkout.out
```

[ Expected output ]

```
{"error":"Your payment could not be processed. Please check your card details and try again.","code":"PAYMENT_FAILED"}
```

You have detected the fault. Stamp it, and start the worked diagnosis. Time is running.

```
bin/baseline mark detected
```

The path of a checkout is frontend, then checkout, then payment. Start at the front and move back one service at a time. **Ask** the frontend what it logged for the failed orders.

```
kubectl logs deploy/frontend --tail=50 | grep declined
```

Observe: lines with `"msg":"Checkout payment declined"`. The `details` field says the card could not be charged and carries `Payment request failed. Invalid token`. The frontend is only reporting the failure. The next hop is payment.

**Ask** payment itself.

```
kubectl logs deploy/payment --since=2m | grep -m3 'Payment request failed'
```

Observe: payment raises the same message, so the failure starts here and not in a caller. Check the pod too with `kubectl get pods`: payment is `Running`, `1/1`, with no restarts. The process is healthy, and it still rejects every charge. That is not a crash, so a restart should not help. Hold that thought for Part B.

Something told payment to fail. In this shop the switch is a feature flag served by `flagd`. **Look** at what flagd did recently.

```
kubectl logs deploy/flagd -c flagd --tail=3
```

Observe: `filepath event: etc/flagd/demo.flagd.json WRITE`, with a timestamp a few seconds before your first 422. Someone changed the flag file. **List** the flags that are not off.

```
bin/fault list | grep -v off
```

[ Expected output ]

```
paymentFailure                 100%
```

That is the cause: the flag `paymentFailure` is on at 100%. Stamp the diagnosis, then turn every flag off.

```
bin/baseline mark diagnosed
```

```
make fault-clear
```

Wait about five seconds, then check that orders go through again.

```
bin/try-checkout
```

[ Expected output ]

```
200
```

Stamp the restore and write down the active human minutes: the minutes you were reading and typing, not waiting. Use your own number here. The time between detect and restore is its upper limit.

```
bin/baseline mark restored
```

```
bin/baseline minutes 8
```

```
bin/baseline show
```

Observe: the file holds `fault_start`, `detected`, `diagnosed`, `restored` and `active_human_minutes`, and below it the elapsed seconds for each step. Compare the diagnose time with your prediction.

:::tip[Evidence]

The proof is `evals/baseline.json`, not your memory of the lab. `bin/baseline show` prints the four times from the file. These are the numbers M12 will be compared with.

:::

## Part B: Run the traditional automation

Most teams already have automation for this: count the errors, and when a threshold is crossed, restart the thing that looks broken. `bin/restart-on-errors` is that script. The main loop is below.

`file: bin/restart-on-errors`

```
for _ in $(seq "$MAX_CHECKS"); do
  before=$(failures)                       # how many of WINDOW test orders failed
  if [ "$before" -ge "$THRESHOLD" ]; then  # static threshold: 3 of 5 by default
    kubectl rollout restart deploy/payment -n "$NS"
    kubectl rollout status deploy/payment -n "$NS" --timeout=120s
    after=$(failures)
    bin/baseline restart "$before" "$after"
    exit 0
  fi
  sleep "$INTERVAL"
done
```

Trip the same fault again, then start the script.

```
make fault-payment
```

```
bin/restart-on-errors
```

[ Expected output ]

```
18:03:24 5 of 5 test orders failed (threshold 3)
threshold crossed: restarting deployment/payment
deployment.apps/payment restarted
Waiting for deployment "payment" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "payment" rollout to finish: 1 old replicas are pending termination...
deployment "payment" successfully rolled out
after the restart: 5 of 5 test orders failed
restart_script recorded
```

The times and the number of `Waiting` lines differ on your machine. Observe three things in the output: the threshold is crossed, the restart succeeds with `deployment "payment" successfully rolled out`, and the line `after the restart` still reports failed orders. The script did its job and fixed nothing. It restarted a healthy process. The cause is in `flagd`, and a restart cannot reach it.

Turn the fault off again.

```
make fault-clear
```

## Part C: Read a recorded run of the finished agent

:::note[This run is recorded]

Everything in Part C is a recording supplied with the course. The agent did not run on your machine and nothing here calls a model. In the live labs from M5, a replayed run goes through the same checks as a live one and is marked as a replay.

:::

The finished agent worked this same fault. Its run folder holds the answer in a fixed format and a log of every tool call. **Start** with the verdict, the root cause and the action it requested.

```
jq '{verdict, root_cause, requested_action}' runs/recorded/m1-paymentFailure/answer.json
```

[ Expected output ]

```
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

Observe: the agent does not change anything. It requests a named runbook with typed parameters, at level L2, and waits for a human to approve. **Now** the evidence behind the answer.

```
jq -r '.evidence[] | "\(.id)  \(.kind)  \(.finding)"' runs/recorded/m1-paymentFailure/answer.json
```

[ Expected output ]

```
e1  metric  Frontend 422 responses went from 0 to 61 in five minutes. 500 responses stayed at 0, so this is a rejected request, not a crash.
e2  log  Frontend logs 'Checkout payment declined' with 'Payment request failed. Invalid token' on every checkout since 17:14:19Z.
e3  log  The payment service itself raises 'Payment request failed. Invalid token' for each charge. The failure starts inside payment, not in a caller.
e4  state  The payment pod is Running and Ready with 0 restarts. A restart would not change anything: the pod is not the problem.
e5  config  paymentFailure has defaultVariant 100%. flagd reloaded its flag file at 17:14:16Z, three seconds before the first 422.
```

Compare it with Part A. Evidence e2, e3 and e5 are the three things you did by hand. Evidence e4 is what would have stopped the restart script. **See** how each piece of evidence was gathered: every item names a `tool_call`, which is a line in the log.

```
jq -r '"\(.seq)  \(.input)"' runs/recorded/m1-paymentFailure/tool-calls.jsonl
```

Observe: six calls, five reads and one `submit_answer`. The agent only reads. Its answer cites the call behind every claim, and the answer is checked against its format outside the agent.

Record what the agent asked for, so the baseline file shows you read it. Then run the check.

```
bin/baseline set recorded_run_action runbook-flag-off
```

```
make check-m1
```

Observe: every line says `PASS`. The check is read-only: it reads `evals/baseline.json` and the pod list, and it does not trip a fault or call a model.

## Optional: Trip a second fault and diagnose it without the guide

About 8 minutes. Same method, no worked steps.

Trip `paymentUnreachable`, wait about twenty seconds, and place an order. If it prints `200`, the change has not reached checkout yet: wait ten more seconds and try again.

```
bin/fault paymentUnreachable on
```

```
bin/try-checkout
```

This fault does not return 422. Find where it fails and why. Use the same path: frontend, checkout, payment, then the flags. The payment pod is healthy here too, so ask what is different from Part A. When you have a cause, record it in a few words and turn the fault off.

```
bin/baseline set second_fault_cause "your words here"
```

```
bin/fault clear
```

Answer, to read after you have tried: the front end returns `500` with `Failed to place order`, and its log says `name resolver error: produced zero addresses` for the charge call. Checkout was given a bad address for payment, so it cannot find a healthy service. The flag is `paymentUnreachable`. The failure happens in checkout, before any call reaches payment. A restart of payment would not help here either.

## Optional: Read the flag list and predict each symptom

About 7 minutes. The shop has more flags than the slim profile can show.

```
bin/fault describe
```

Observe: each flag, its variants and a one-line description. For each of these, write down what you expect to see in the slim shop before you read on: `adFailure`, `kafkaQueueProblems`, `imageSlowLoad`, `cartMetricCardinalityOverflow`.

Expected answers, from how the slim profile is built (not every flag was run during validation): `adFailure` and `kafkaQueueProblems` change nothing here, because the ad and Kafka services are removed from the slim profile. `imageSlowLoad` slows images in the browser only, so no backend signal exists to find. `cartMetricCardinalityOverflow` produces no error at all: it grows a metric's label count, which you will see in M2. A flag does not guarantee a visible symptom, and some faults have no backend evidence. M6 returns to that case.

## Troubleshooting

- `bin/try-checkout` prints nothing or `000`: the port-forward is not running. Run `make port-forward` again.
- The order still returns `200` right after `make fault-payment`: wait ten seconds and try again.
- `make check-m1` fails a time check: run `bin/baseline show` and look at which of the four times is missing. Stamp it with `bin/baseline mark <name>`, or start over with `bin/baseline reset`.

## Teardown

Nothing needs removing. M2 builds on this cluster. Leave the shop, the port-forward and the load running, or stop the last two with `make stop`.

## Summary

You broke the checkout path with a flag, found the cause by following the request back one service at a time, restored it, and recorded the times in `evals/baseline.json`. You saw why a threshold and a restart fixed nothing: the process was healthy and the cause lived in configuration. And you read an agent's answer, evidence and requested action in a fixed format, with every claim tied to a tool call.

You will practise the same read-the-evidence habit with real telemetry in M2. The fault comes back in M12, run through the finished system, and the numbers you recorded here are what it is compared with.
