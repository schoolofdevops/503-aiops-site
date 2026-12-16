# Lab: Introduction to AIOps and the Manual Baseline

**Your project gains:** The shop runs, breaks on demand, and you have a recorded manual baseline.

**Time:** about 25 minutes core, on a machine that is not busy. Optional sections: about 8 minutes for the second fault, about 7 minutes for the flag list.

Lena asked what AIOps would have changed in last year's 47-minute outage. You cannot answer that without a number for the
manual fix. In this lab you break the checkout path on demand, find the cause with `kubectl` alone, and write down how long
each step took. Then you run the kind of automation most teams already have, a threshold and a restart, and see it fail
for a reason it cannot see. Finally you open a recorded run of the finished agent on the same fault.

Everything you measure here is the baseline that M12 compares against. If you skip this lab, run `make catch-up-m2` from the folder below. It makes sure the shop is running with every flag off, and it copies a recorded baseline into `evals/` when you have none, so that M12 still works.

Setup is already done: the tools pass `make check-tools`, the cluster `aiops` exists, and `make prep` has pulled the images and left the shop running. If you have not done that, go back to the [Environment](../setup/environment.md) page first.

Run every command in this lab from the `aiops-lab` folder of the labs repository.

```
cd 503-aiops-labs/labs/aiops-lab
```

## Part A: Break it, find the cause by hand, restore, record

**Point** `kubectl` at the cluster and set the namespace once, so the commands below stay short.

```
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

**Check** that the shop is running.

```
kubectl get pods
```

Observe: 14 pods, each `Running`, with `1/1` ready (`flagd` shows `2/2`). If some are missing, run `make up-shop`. It installs the shop from the chart stored in `shop/charts`, needs no network, and waits for all 14 pods.

**Open** the shop's front door on `localhost:8080`. It runs in the background.

```
make port-forward
```

Place orders through the front door until three in a row go through. This is the plain thing, working: each order adds an item to a cart and checks out, and the script prints the HTTP status. After a fresh install the first orders can print `504` or `000` while the services warm up. On a busy laptop that can take a few minutes. The script says so, and keeps trying.

```
bin/try-checkout --ready
```

[ Expected output ]

```
00:59:12 order returned 504 (0 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
00:59:39 order returned 200 (1 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
01:00:09 order returned 504 (0 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
01:00:21 order returned 200 (1 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
01:00:33 order returned 200 (2 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
01:00:41 order returned 200 (3 of 3 clean orders in a row). A first order can take a few minutes on a busy laptop.
ready
```

The number of `504` lines on your screen differs. A quiet machine prints three `200` lines and `ready`. Start the load only now, after the shop answers: it adds work while the services warm up, so starting it earlier slows the first orders. The named load profile `steady` is five shoppers browsing, adding to the cart and checking out.

```
make load
```

Predict before you go on: how many minutes will it take you to find the cause once checkout breaks? Write the number down. You will compare it with the result.

Stamp the start of the fault, then trip `paymentFailure` at 100%.

```
bin/baseline mark fault_start
```

```
make fault-payment
```

`bin/fault` edits the live flag file inside the flagd pod, and flagd reloads it within seconds. You may see a line that starts with `E1217` and ends with `Unknown stream id 1, discarding message`. It comes from `kubectl` and is harmless.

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

You have detected the fault. Stamp it, and start the worked diagnosis. Time is running. The times you stamp are the real time you take, so run the commands one at a time and do not paste several together.

```
bin/baseline mark detected
```

The path of a checkout is frontend, then checkout, then payment. Start at the front and move back one service at a time. **Ask** the frontend what it logged for the failed orders.

```
kubectl logs deploy/frontend --tail=50 | grep declined | head -3
```

Observe: up to three long lines of JSON. Look for `"msg":"Checkout payment declined"`. The `details` field says the card could not be charged and carries `Payment request failed. Invalid token`. The frontend is only reporting the failure. The next hop is payment.

**Ask** payment itself.

```
kubectl logs deploy/payment --since=2m | grep -m3 'Payment request failed'
```

Observe: payment raises the same message, so the failure starts here and not in a caller. Check the pod too with `kubectl get pods`: payment is `Running`, `1/1`, with no restarts. The process is healthy, and it still rejects every charge. That is not a crash, so a restart should not help. Hold that thought for Part B.

Something told payment to fail. In this shop the switch is a feature flag served by `flagd`. **Look** at what flagd did recently.

```
kubectl logs deploy/flagd -c flagd --tail=3
```

Observe: lines that end in `filepath event: etc/flagd/demo.flagd.json WRITE`. The last `WRITE` is your change, a few seconds before your first 422. Older lines are from earlier runs. The times are in UTC, and `date -u` shows the same clock. Someone changed the flag file. **List** the flags that are not off.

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

Place orders until three in a row go through again. This is how you know service is back, and it takes a few seconds on a quiet machine.

```
bin/try-checkout --ready
```

Observe: it ends with `ready`. Now stamp the restore, and write down the active human minutes: the minutes you were reading and typing, not waiting. Replace the `8` with your own number. The time between detect and restore is its upper limit. Then print the file.

```
bin/baseline mark restored
bin/baseline minutes 8
bin/baseline show
```

Observe: the file holds `fault_start`, `detected`, `diagnosed`, `restored` and `active_human_minutes`, and below it the elapsed seconds for each step. Compare the diagnose time with your prediction.

:::tip[Evidence]

The proof is `evals/baseline.json`, not your memory of the lab. `bin/baseline show` prints the four times from the file. These are the numbers M12 will be compared with.

:::

## Part B: Run the traditional automation

Most teams already have automation for this: count the errors, and when a threshold is crossed, restart the thing that looks broken. `bin/restart-on-errors` is that script, and you can read it in about a minute. It places 5 test orders at once. If 3 or more fail, it restarts the payment deployment, tests again, and records both counts in `evals/baseline.json`.

Trip the same fault again, then start the script. It takes about one to three minutes, and up to five on a very busy machine. It can look quiet for a while, because the test orders are waiting for their answers, and it prints a line each time a step finishes.

```
make fault-payment
```

```
bin/restart-on-errors
```

[ Expected output ]

```
20:01:08 placing 5 test orders at once, every 10 s, restart when 3 or more fail. Whole run: one to three minutes.
20:01:41 5 of 5 test orders failed (threshold 3)
threshold crossed: restarting deployment/payment
deployment.apps/payment restarted
Waiting for deployment spec update to be observed...
Waiting for deployment spec update to be observed...
Waiting for deployment "payment" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "payment" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "payment" rollout to finish: 1 old replicas are pending termination...
deployment "payment" successfully rolled out
20:03:09 rollout finished, testing again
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

Everything in Part C is a recording supplied with the course, so its times, such as `17:14:19Z`, are not yours. The agent did not run on your machine and nothing here calls a model. In the live labs from M5, a replayed run goes through the same checks as a live one and is marked as a replay.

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
jq -r '"\(.seq)  \(.tool)  \(.input[0:70])"' runs/recorded/m1-paymentFailure/tool-calls.jsonl
```

[ Expected output ]

```
1  bash  tools/prom-query 'sum by (http_response_status_code) (increase(http_se
2  bash  kubectl logs deploy/frontend -n shop --since=5m | grep 'Checkout payme
3  bash  kubectl logs deploy/payment -n shop --since=5m | grep 'Payment request
4  bash  kubectl get pods -n shop -l app.kubernetes.io/component=payment
5  bash  tools/flag-state --flag paymentFailure
6  submit_answer  answer.json
```

Observe: six calls, with each input cut to 70 characters: five reads and the last one, `submit_answer`. The names `tools/prom-query` and `tools/flag-state` are helpers the agent had. You build tools like them in M3. The agent only reads. Its answer cites the call behind every claim, and the answer is checked against its format outside the agent.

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
- The first orders print `504`, `000` or `500` after a fresh install, or while the load is running: the services are still warming up, and on a busy laptop that can take a few minutes. Run `bin/try-checkout --ready` and let it wait. If it gives up after ten minutes, check `kubectl get pods` for a pod that is not `Running`, and give the container VM more CPUs.
- `make check-m1` fails a time check: run `bin/baseline show` and look at which of the four times is missing. Stamp it with `bin/baseline mark <name>`, or start over with `bin/baseline reset`.

## Teardown

Nothing needs removing. M2 builds on this cluster. Leave the shop, the port-forward and the load running, or stop the last two with `make stop`.

## Summary

You broke the checkout path with a flag, found the cause by following the request back one service at a time, restored it, and recorded the times in `evals/baseline.json`. You saw why a threshold and a restart fixed nothing: the process was healthy and the cause lived in configuration. And you read an agent's answer, evidence and requested action in a fixed format, with every claim tied to a tool call.

You will practise the same read-the-evidence habit with real telemetry in M2. The fault comes back in M12, run through the finished system, and the numbers you recorded here are what it is compared with.
