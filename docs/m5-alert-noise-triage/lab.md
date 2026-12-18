# Cut an alert storm to two incidents and triage one

Priya's pager went off 43 times for one payment problem. In this lab you replay a prepared 40-alert burst through Alertmanager and count what reaches a person. You change the rules until the count is two pages, then correlate the alerts into incidents and have the agent triage one of them.

**Alertmanager** is the Prometheus project's alert router: rules send it alerts, and it removes duplicates, groups alerts, mutes some, and sends notifications to receivers. It matters at work because most of the noise your on-call lead feels is created, or removed, in this one component and in the rules in front of it.

Milestone: An alert storm becomes two incidents with a triage summary, and the reduction is measured.

Time: about 25 minutes for the core path, on a machine that is not busy. Each of the three replays takes about two minutes: a pod restart, 30 seconds of posts and a 40-second wait for the group timers (`--speed` and `--settle` in `correlate/burst.py`). Use that time: open `http://localhost:9093` in a browser while each one runs. Optional sections: about 1 minute to weaken the skill and compare, and about 2 minutes for the five grouping runs. Keep is a pointer only: it was not installed on the 5 GiB lab machine, and the course suggests a 16 GB machine for it.

## Before you start

- **Environment.** The kind cluster `aiops` exists, the shop is running (14 pods), the LGTM pod and the Collector run in `observability`, and `context/topology.json` and `context/changes.jsonl` from module 3 are in place. If you skipped module 3 or 4, run `make catch-up-m5` from the folder below. It rebuilds that starting state and sets the correlator back to its starting settings.
- **What this lab adds to the cluster.** One pod in `observability` with two containers: Alertmanager v0.35.1 and a small webhook sink that keeps every notification so you can count them. It asks for 40 MiB of memory in total and is limited to 160 MiB (`telemetry/alertmanager.yaml`); measured use was about 19 MiB and 12 MiB. The first start pulls two small images. Alertmanager's own cluster port is turned off in that file, because it would collide with the sink on port 9094.
- **The burst is prepared data.** `data/seed/alert-burst.json` holds 40 alerts and two success series, made from a fixed seed by `correlate/make_burst.py`. It is modelled on one storm: checkout cannot reach payment (the fault you trip in Part A) while the cart fails for an unrelated reason. It is replayed, not recorded from your cluster, so every learner gets the same 40 alerts.
- **Access.** `localhost` ports 8080, 9093 and 9094. Part E calls a model through the agent CLI, and a run is limited to 12 turns, 240 seconds and $0.75 (set in `bin/operator`). The cost line printed at the end of the run is the measured cost of your run; in validation a triage run cost between $0.07 and $0.16 and took 21 to 25 seconds. With no `claude` or `codex` command, or no sign-in, read the recorded run in `runs/recorded/m5-triage` instead; the lab still passes, and each agent line of `make check-m5` then ends with `(recorded run)`.
- **Sign-in for the agent.** If `make check-agent` below fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there. Run this once. It prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

Point `kubectl` at the cluster and make `shop` the default namespace. Commands that use another namespace say so.

```bash
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```


[ Expected output ]
```text
Switched to context "kind-aiops".
Context "kind-aiops" modified.
```

## Part A: See what one fault does

The storm in this lab starts with one fault. `paymentUnreachable` gives the checkout service a wrong address for payment. Payment itself stays healthy, so there is nothing to see in payment's own errors. Open the shop's front door and trip the flag.

```bash
make port-forward
bin/fault paymentUnreachable on
```

[ Expected output ]
```text
port-forward started on localhost:8080
2026-12-18T03:54:16Z fault paymentUnreachable on applied
```

`localhost:8080` is the shop's front door. The second line confirms the flag change was applied; the time and the word `applied` are what matter.

Place one order. A `200` is a success. Anything else is the symptom; the flag takes a few seconds to reach checkout, so run it again if you see a `200`.

```bash
bin/try-checkout
```

[ Expected output ]
```text
500
```

A `500` is the symptom. The flag took about six seconds to reach checkout in validation; if you see `200`, run the command again.

Find the error text of the failed order. The checkout service writes nothing to its own log in this chart; the front end logs the error it received, as one JSON line per event. This command takes the last logged error message and prints only that text. The burst you replay next carries the same kind of text in its alerts.

```bash
kubectl logs deploy/frontend --tail=20 | jq -r 'select(.err) | .err.message' | tail -1
```

[ Expected output ]
```text
13 INTERNAL: failed to charge card: could not charge the card: rpc error: code = Unavailable desc = name resolver error: produced zero addresses
```

Observe: the message says checkout failed to charge the card because the name of the payment address resolved to zero addresses. The error comes from the call to payment, not from payment. Your exact text can differ by a few words if the chart version changes.

A rule on every service would now fire for checkout (errors), for the frontend and the proxy (500 replies), and for payment (its requests stopped). One user-facing problem becomes four services' alerts. Turn the flag off.

```bash
bin/fault clear
```

[ Expected output ]
```text
2026-12-18T03:55:30Z fault clear  applied
```

The next order returns `200` after a few seconds.

## Part B: Replay the burst with naive rules

The fault in Part A showed you the symptom on your own cluster. The burst you replay from here is a prepared, labelled recording of a storm of the same kind, so everyone counts the same alerts.

Install Alertmanager and its sink. `make alertmanager` makes two ConfigMaps from `correlate/alertmanager.yml` and `correlate/sink.py`, applies `telemetry/alertmanager.yaml`, restarts the pod and starts port-forwards on 9093 (Alertmanager) and 9094 (the sink).

```bash
make alertmanager
```

[ Expected output ]
```text
kubectl create configmap alertmanager-config -n observability --from-file=alertmanager.yml=correlate/alertmanager.yml --dry-run=client -o yaml | kubectl apply -f -
configmap/alertmanager-config created
kubectl create configmap alertmanager-sink -n observability --from-file=sink.py=correlate/sink.py --dry-run=client -o yaml | kubectl apply -f -
configmap/alertmanager-sink created
kubectl apply -f telemetry/alertmanager.yaml
deployment.apps/alertmanager created
service/alertmanager created
kubectl rollout restart deployment/alertmanager -n observability
deployment.apps/alertmanager restarted
kubectl rollout status deployment/alertmanager -n observability --timeout=3m
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 of 1 updated replicas are available...
deployment "alertmanager" successfully rolled out
alertmanager started on localhost:9093
sink started on localhost:9094
```

The pod comes up in under 10 seconds when the images are already on the node. Rollout lines will repeat a different number of times on your machine. The two `started on localhost` lines are the port-forwards. If an earlier attempt left a port-forward running, a line reads `already forwarding on localhost:9093` or `localhost:9093 already answers` instead, which is just as good. Running `make alertmanager` again never starts a second port-forward.

Check the pod. Both containers must be ready.

```bash
kubectl get pods -n observability
```

[ Expected output ]
```text
NAME                              READY   STATUS    RESTARTS     AGE
alertmanager-c8fb459d8-ts957      2/2     Running   0            18s
lgtm-6f4f9fb94f-b9g89             1/1     Running   0            10h
otel-collector-54fff4485c-lznf5   1/1     Running   3 (8h ago)   9h
```

Both containers (`2/2`) must be ready. Right after the rollout an older `alertmanager` pod can still show `Terminating`; ignore it. The `AGE` and the pod name suffix will differ.

Look at the routing part of the configuration you just applied. Read it; you edit one line of it in Part C.

Filename: correlate/alertmanager.yml (excerpt)

```yaml
route:
  receiver: oncall
  group_by: ['...']        # '...' means every label: nothing is grouped
  group_wait: 5s
  group_interval: 10s
  repeat_interval: 4h
  routes:
    - matchers: [severity="ticket"]
      receiver: tickets
      group_by: ['journey']
      group_wait: 20s
inhibit_rules:
  - source_matchers: [kind="slo"]
    target_matchers: [kind="symptom"]
    equal: [journey]
```

`group_by` names the labels that decide which alerts travel in one notification. `'...'` is the special value for "all labels", so every alert is its own group and its own notification. That is the setting of a team that has never tuned Alertmanager. The `inhibit_rules` entry is already there but has nothing to act on yet, because the naive rules never create an alert of `kind="slo"`.

Predict before you run: 40 distinct alerts, no grouping. How many notifications reach `oncall`? Then replay the burst with the naive rules, in which every symptom alert has severity `page`. `make burst` applies your configuration first (it restarts Alertmanager, so every replay starts empty), posts the alerts the way Prometheus does (every alert that is still firing is sent again every 30 burst seconds) and counts what the sink received. The output lists every notification, 40 lines, one per alert; only the start and the end are shown below. Read the `notifications delivered` line.

While it runs (about two minutes), inspect: open `http://localhost:9093` in a browser and reload it now and then, because the replay restarts Alertmanager first. Watch the alerts arrive on the Alerts page, each one in its own group, because nothing is grouped yet. Nothing to type; the command below is the only thing to run.

```bash
make burst RULES=naive
```

[ Expected output ]
```text
Alertmanager restarted with correlate/alertmanager.yml
python3 correlate/burst.py replay --rules naive  
replayed 600 burst seconds in 30 s: 738 alert posts
waiting 40 s for the group timers to run...

stage naive
  distinct alerts seen by Alertmanager   40
  alert posts (re-sends included)        738
  silenced / inhibited                   0 / 0
  notifications delivered                40  (oncall 40)
    ...
    page: 1 alert(s), group {"alertname": "HighLatencyP99", "journey": "other", "kind": "symptom", "operation": "GetQuote", "service": "quote", "severity": "page"}
saved in evals/m5-noise.json (naive)
```

Observe: `distinct alerts` is 40, and `alert posts` (738 in this run) is much higher, because Alertmanager received each firing alert again at every re-send and treated the repeats as the same alert. That is **deduplication**: an alert is identified by its labels, so a repeat changes nothing. `notifications delivered` is 40, all to `oncall`: this is the number a person feels. The proof is `evals/m5-noise.json`, key `naive`, not your reading of the table.

## Part C: Group, silence and page on burn rate

Three changes, in the order a team would make them. Grouping needs one edit. A silence is a record you create. Burn-rate pages are a different set of rules.

Open `correlate/alertmanager.yml` in your editor. In the `route:` block, put a `#` in front of `group_by: ['...']` and remove the `#` in front of the line under it. Save the file. This is the one edit of the lab.

Filename: correlate/alertmanager.yml (the edit: two lines of the file, each shown before with `-` and after with `+`; the comment at the end of the second line stays)

```diff
-  group_by: ['...']
-  # group_by: ['journey']               # one notification per user journey: checkout, cart, other
+  # group_by: ['...']
+  group_by: ['journey']                 # one notification per user journey: checkout, cart, other
```

`journey` is a label the replay adds before an alert reaches Alertmanager (`correlate/enrich.json` maps a service or an operation to `checkout`, `cart` or `other`). Adding it is **enrichment**: the alert now says which user journey it belongs to, so a rule can group on it.

The second change is a **silence**: a record in Alertmanager that mutes alerts matching a label, for a stated time, with a comment. Two of the burst's services, `shipping` and `quote`, were being changed on purpose, which is why they alerted (6 alerts). `SILENCE=shipping,quote` makes the replay create that silence before the first alert. Predict: one grouping edit and one silence, same 40 alerts. How many notifications now? Replay the same naive rules with both changes.

While it runs, inspect `http://localhost:9093` again: this time the alerts gather into a few groups by journey, and the Silences tab shows the silence on `shipping` and `quote` with its comment. Nothing to type.

```bash
make burst RULES=naive STAGE=grouped SILENCE=shipping,quote
```

[ Expected output ]
```text
Alertmanager restarted with correlate/alertmanager.yml
python3 correlate/burst.py replay --rules naive --silence shipping,quote --stage grouped
silence created for service shipping, quote
replayed 600 burst seconds in 30 s: 738 alert posts
waiting 40 s for the group timers to run...

stage grouped
  distinct alerts seen by Alertmanager   40
  alert posts (re-sends included)        738
  silenced / inhibited                   6 / 0
  notifications delivered                5  (oncall 5)
    page: 14 alert(s), group {"journey": "cart"}
    page: 2 alert(s), group {"journey": "other"}
    page: 15 alert(s), group {"journey": "checkout"}
    page: 4 alert(s), group {"journey": "other"}
    page: 16 alert(s), group {"journey": "checkout"}
saved in evals/m5-noise.json (grouped)
```


Observe: the order of the five notifications can differ on your machine. `silenced` is 6, and the 40 notifications fall to 5 because alerts of one journey travel together. Five is not three, because a group sends again every `group_interval` when new alerts join it: checkout notified twice (15 alerts, then 16) and `other` twice (2, then 4). That is correct behaviour, and it is why the next change pages on something else.

Now the rules. Read the page rule. The objective is that 99.9 percent of checkout requests succeed, so the **error budget** is the 0.1 percent allowed to fail. **Burn rate** is how many times faster than allowed the budget is being spent.

Filename: correlate/rules-burnrate.yaml (excerpt)

```yaml
      - alert: SLOBurnFast
        expr: journey:checkout_error_ratio:rate1h > (14.4 * 0.001) and journey:checkout_error_ratio:rate5m > (14.4 * 0.001)
        labels: {severity: page, kind: slo, journey: checkout}
```

At 14.4 times, a 30-day budget is gone in about two days, and 2 percent of it is spent in one hour: the page level of the Google SRE Workbook for a 99.9 percent objective. Both windows must agree: the long one says the burn is real, the short one says it is still happening. The per-service symptom rules stay, but as `severity: ticket`. The replay evaluates the same test (both windows above 14.4 times the budget) on the two success series in the burst.

Predict: the config already has the grouping edit and the inhibition rule. How many notifications reach `oncall` now? Replay with the burn-rate rules.

While it runs, inspect `http://localhost:9093` once more. Two pages arrive, one per journey, and the symptom alerts behind them go quiet: tick the **Inhibited** filter to see the alerts the pages mute, and **Silenced** for the six from the silence. These are the 30 and the 6 that the table below counts. Nothing to type.

```bash
make burst RULES=burnrate SILENCE=shipping,quote
```

[ Expected output ]
```text
Alertmanager restarted with correlate/alertmanager.yml
python3 correlate/burst.py replay --rules burnrate --silence shipping,quote 
silence created for service shipping, quote
replayed 600 burst seconds in 30 s: 776 alert posts
waiting 40 s for the group timers to run...

stage burnrate
  distinct alerts seen by Alertmanager   42
  alert posts (re-sends included)        776
  silenced / inhibited                   6 / 30
  notifications delivered                3  (oncall 2, tickets 1)
    page: 1 alert(s), group {"journey": "checkout"}
    page: 1 alert(s), group {"journey": "cart"}
    ticket: 4 alert(s), group {"journey": "other"}
saved in evals/m5-noise.json (burnrate)
```


Observe: two pages, one per journey (`oncall 2`), one ticket group for the four unrelated alerts of journey `other`, and the line `silenced / inhibited` reading 6 / 30. The symptom alerts of the paged journeys are **inhibited**: while the page for a journey fires, the rule with `equal: [journey]` mutes its symptom alerts. The checkout page arrives at +30 s and the cart page at +90 s of burst time in this data (1.5 s and 4.5 s of real time at the replay speed); the tickets route waits 20 s (`group_wait`) so the page can arrive before any ticket is sent. Put the three stages side by side.

```bash
make noise-table
```

[ Expected output ]
```text
stage         alerts notifications     pages  silenced  inhibited
naive             40           40        40         0          0
grouped           40            5         5         6          0
burnrate          42            3         2         6         30
```


Predict: is a drop to a few notifications good on its own? Evidence: `evals/m5-noise.json` holds the three stages. Read the three columns as one story: 40 alerts and as many notifications, then grouped, then two pages. Two limits of the numbers: the burst is synthetic, and fewer notifications is only good if the same incidents are still visible, which Part D checks.

## Part D: Correlate the alerts into incidents

Two pages say users are hurt, in two journeys. They do not say where to start. The correlator in `correlate/correlate.py` reads the alerts that are still firing (silenced ones are left out, inhibited ones are kept) and links two alerts when all three hold: they started within `window_s` seconds, their services are at most `topology_hops` calls apart in `context/topology.json`, and they share at least `min_shared_terms` words of operation and error text. A chain of links makes an incident.

Filename: correlate/correlate.json (excerpt: the first four settings; the `stop_words` list that follows them in the file is not shown)

```json
  "window_s": 180,
  "topology_hops": 1,
  "min_shared_terms": 0,
  "min_alerts": 2,
```

`min_shared_terms: 0` means the text test is off: time and topology alone link alerts. Predict: with time and topology alone, how many incidents will the correlator make from the alerts that are left? Run the correlator and score it. The score compares each incident with the truth of the burst (`data/seed/alert-burst.truth.json`), which only the scorer reads.

```bash
make correlate
```

[ Expected output ]
```text
python3 correlate/correlate.py run
correlator: window 180 s, topology hops 1, shared terms 0 (alerts used 36, silenced and left out 6)
inc-1  35 alerts, services cart, checkout, currency, email, frontend, frontend-proxy, payment, product-catalog, first alert at +5 s
ungrouped: 1 (HighLatencyP95 on image-provider)
python3 correlate/correlate.py score
incidents created: 1   incidents missed: cart   alerts wrongly merged: 18   alerts ungrouped: 1
  inc-1 is about payment: 35 alerts, 18 wrongly merged
saved in evals/m5-noise.json (correlator)
```


Observe: one incident, `incidents missed: cart` and `alerts wrongly merged: 18`. The cart alerts are not gone, they are inside the payment incident, where nobody will look for them. Checkout calls cart, and the frontend calls both, so in the topology every service of the cart problem is one hop from the payment problem and the alerts started within three minutes of each other. This is the planned failure of the lab: a grouping rule that is too broad hides the second incident.

Narrow the rule. In `correlate/correlate.json` set `"min_shared_terms"` to `1`. Now two alerts are linked only when they also share a word of their error text or operation, such as `charge` or `cart`. Run it again.

```bash
make correlate
```

[ Expected output ]
```text
python3 correlate/correlate.py run
correlator: window 180 s, topology hops 1, shared terms 1 (alerts used 36, silenced and left out 6)
inc-1  17 alerts, services checkout, frontend, frontend-proxy, payment, first alert at +5 s
inc-2  15 alerts, services cart, frontend, frontend-proxy, first alert at +12 s
ungrouped: 4 (HighLatencyP95 on currency, HighLatencyP95 on product-catalog, HighLatencyP95 on image-provider, HighErrorRate on email)
python3 correlate/correlate.py score
incidents created: 2   incidents missed: none   alerts wrongly merged: 0   alerts ungrouped: 4
  inc-1 is about payment: 17 alerts, 0 wrongly merged
  inc-2 is about cart: 15 alerts, 0 wrongly merged
saved in evals/m5-noise.json (correlator)
```


Observe: two incidents, nothing missed, and `alerts wrongly merged: 0`. The alerts left `ungrouped` are noise that no rule should merge into either incident: they stay visible, one by one. The numbers that show whether the reduction is real are all in this output: alerts fired (40), notifications delivered (Part C), incidents created, incidents missed and alerts wrongly merged. A reduction that hides an incident is not a reduction.

Look at the incident that holds checkout, the way the agent will see it. The output is long; read the `calls_between_these_services` list and `error_text`. The command prints the whole incident, 17 alerts in all; only the start is shown below, with the `...` standing for the other alerts.

```bash
bin/incidents show inc-1
```

[ Expected output ]
```text
{
  "id": "inc-1",
  "first_alert_s": 5,
  "services": [
    "checkout",
    "frontend",
    "frontend-proxy",
    "payment"
  ],
  "calls_between_these_services": [
    {
      "from": "checkout",
      "to": "payment",
      "requests": 14
    },
    {
      "from": "frontend",
      "to": "checkout",
      "requests": 14
    },
    {
      "from": "frontend-proxy",
      "to": "frontend",
      "requests": 28
    }
  ],
  "error_text": [
    "13 INTERNAL: failed to charge card: could not charge the card: rpc error: code = Unavailable desc = name resolver error: produced zero addresses",
    "failed to charge card: could not charge the card: rpc error: code = Unavailable desc = name resolver error: produced zero addresses",
    "requests to Charge dropped to zero, no errors recorded",
    "upstream returned 500: failed to charge card: could not charge the card: rpc error: code = Unavailable desc = name resolver error: produced zero addresses"
  ],
  "slo_detail": [
    "the checkout error budget burns 22.4 times too fast over 1 hour and 213.8 times over 5 minutes"
  ],
  "alerts": [
    {
      "alertname": "HighErrorRate",
      "service": "checkout",
      "operation": "PlaceOrder",
      "kind": "symptom",
      "at_s": 5,
      "inhibited": true
    },
    ...
  ]
}
```

Observe: the call `checkout` to `payment` is in the list, and the error text says the address of payment resolved to zero addresses. The payment alert in the list is a drop in requests, with no error. Those two facts decide Part E.

## Part E: Write the triage skill and have the agent use it

A **skill** is a folder with a `SKILL.md` that tells the agent how to do one task: when it applies, the steps, the evidence it must have and when to hand over. The agent sees only the skill's name and description at the start. It reads the rest when it decides to use the skill, so a long procedure costs almost nothing until it is needed.

`operator/skills-template/triage-incident/SKILL.md` has the steps written and two sections for you to write: what evidence the skill requires before it names a failing call, and when it must hand over to a person. Those two sections are what keeps an agent from guessing.

Filename: operator/skills-template/triage-incident/SKILL.md (the two sections you write)

```markdown
## Evidence required

TODO(you): replace this whole line with three to five bullet points: the evidence this skill must have before it names a failing call, and which command or field provides each (for example "the edge caller to callee in `calls_between_these_services`").

## Hand over when

TODO(you): replace this whole line with three to five bullet points: the cases in which the skill must stop and hand the incident to a person instead of naming a failing call, each one a condition you can check in the incident.
```

Open the file and replace each whole `TODO(you)` line with three to five bullets. Use what Part D showed you: the edge in the incident, the error text, the callee's own alerts, the recorded changes. A bullet names one thing the agent must have or one case it must stop on. Two examples of what a good bullet looks like (write your own, do not copy these):

Filename: operator/skills-template/triage-incident/SKILL.md (example bullets, one per section)

```markdown
## Evidence required

- The callee's own alerts: say whether it reports errors or only a drop in requests, because a callee with no errors is not the failing side.

## Hand over when

- No change is recorded for either service and the error text names no address or service: stop, give the owner from `ctx owner`, and list what you did not check.
```

Then check that the agent signs in. It makes one small call and costs a fraction of a cent.

```bash
make check-agent
```

[ Expected output ]
```text
asking claude for one small JSON reply (up to 90 s)...
PASS  claude answered with valid JSON: {"ok": true}
```

A `PASS` line means the agent CLI is signed in. A `FAIL` with `Failed to authenticate` means you need the `agent.env` file from Before you start.

Install the skill. The command refuses a file that still has a `TODO(you)` line, and copies a finished one to `operator/.claude/skills/triage-incident/SKILL.md`, where the agent runs.

```bash
make install-skill
```

[ Expected output ]
```text
bin/install-skill triage-incident 
installed operator/.claude/skills/triage-incident/SKILL.md (38 lines, 4 sections)
```

The line count depends on the bullets you wrote, so yours will differ; `4 sections` should match. If a `TODO(you)` line is left, the command refuses and prints `FAIL operator/skills-template/triage-incident/SKILL.md still has a TODO(you) line`; fill in the section and run it again.

Predict: which call will the agent name as the failing one, and where will it say the fault was injected? Run the agent on the payment incident. The prompt gives it an incident id, not a pile of alerts. It can read the incident (`incidents show`), the topology and changes (`ctx`), and load this one skill. It cannot change anything.

```bash
make triage INCIDENT=inc-1
```

[ Expected output ]
```text
SURFACE=triage RUN_PREFIX=m5 bin/operator "Triage incident inc-1. Use the triage-incident skill."
run m5-20261218-093714: asking claude (allowed: Bash(ctx *) Bash(incidents *) Skill(triage-incident)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 5, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: checkout   value: 213.8
cost: $0.1576   tokens in/out: 93768/2079   time: 25 s
run folder: runs/m5-20261218-093714
```

The `tool calls` line counts the calls the agent made (five in this run; it can be six) and one refused: the agent tried a command with a shell operator, and the hook turned it down (`shell operators are not allowed`). That is the hook working. Your cost, token and time numbers will differ. So can `value`: it is the one number the agent read to support its answer (here a burn rate), and it varies between runs, so match the `verdict` and `service`, not the value.

Read the answer. `failing_call` says which call, `injected_in` says in which service the fault sits, and `handover` says who takes it.

```bash
jq '{incident, failing_call, injected_in, handover, summary}' $(ls -dt runs/m5-[0-9]*/ | head -1)answer.json
```

[ Expected output ]
```text
{
  "incident": "inc-1",
  "failing_call": {
    "from": "checkout",
    "to": "payment"
  },
  "injected_in": "checkout",
  "handover": "checkout-team (active, verified 2026-11-20): checkout cannot resolve the payment address ('produced zero addresses'). Check the payment address checkout is configured with and whether that name resolves. No change id was recorded in the last 60 minutes.",
  "summary": "Users get HTTP 500s on checkout (POST /api/checkout), and the checkout error budget is burning 213.8 times too fast over 5 minutes. Start in checkout: its call to payment Charge fails with 'name resolver error: produced zero addresses', and payment shows only a drop in requests with no errors, so the problem is in how checkout reaches payment. No changes were recorded for either service in the last 60 minutes; I did not check DNS, the payment Service/Endpoints, or checkout's config."
}
```


Observe: the failing call is `checkout` to `payment`, injected in `checkout`. That is the answer because payment's alert shows no errors, only a drop in requests, so payment is healthy and is not being reached. In validation, a skill whose evidence section held one bullet ("The incident lists a failing service") still reached the same answer, because the Steps section already says it; the evidence and hand-over sections matter most on incidents that are less clear than this one, so write them as if the next incident will be harder. The optional section "Weaken the skill and compare the answers" below reruns this with the weak skill.

Evidence: do not trust the summary. Read what the agent actually did: the order of its tool calls.

```bash
jq -r 'select(.seq) | "\(.seq) \(.tool) \(.input)"' $(ls -dt runs/m5-[0-9]*/ | head -1)tool-calls.jsonl
```

[ Expected output ]
```text
1 Skill {"skill": "triage-incident", "args": "inc-1"}
2 Bash {"command": "incidents show inc-1", "description": "Show incident inc-1 details"}
3 Bash {"command": "ctx changes 60 checkout", "description": "Recent changes for checkout"}
4 Bash {"command": "ctx changes 60 payment", "description": "Recent changes for payment"}
5 Bash {"command": "ctx owner checkout", "description": "Owner of checkout"}
```


Observe: the list can be longer than this one (a last `StructuredOutput` line carries the answer itself) and the `Skill` line may or may not show `args`. Expect a `Skill` call first, then `incidents show`, then `ctx` calls for changes of the caller and the callee, then the owner. The refused call is not in this list because it never ran. Run the check for the whole lab.

```bash
make check-m5
```

[ Expected output ]
```text
PASS  naive rules: 40 alerts became 40 notifications
PASS  grouping and a silence: 40 notifications became 5, 6 alerts silenced
PASS  burn rate: 2 pages for 42 alerts, 30 symptom alerts inhibited
PASS  the burst became two incidents: inc-1 with 17 alerts, inc-2 with 15 alerts
PASS  no wrong merge, no incident missed
PASS  planned failure seen: a broader rule merged the cart into the payment incident, and you narrowed it
PASS  skill installed: operator/.claude/skills/triage-incident/SKILL.md has at least 3 evidence rules and 3 hand-over rules
PASS  triage summary: failing call checkout to payment, injected in checkout (inc-1, verdict answered)
PASS  the agent loaded the triage-incident skill
PASS  the hook refused 1 call(s); read runs/m5-20261218-093714/tool-calls.jsonl
```

Every line should read `PASS`. Your run folder name will differ.

## Summary

You replayed one burst three ways and counted: 40 alerts became 40 notifications with naive rules, 5 with grouping and a silence, and 3 (two pages and one ticket) with burn-rate rules and inhibition. You correlated the alerts into incidents with time, topology and text, saw a broad rule hide the cart incident inside the payment incident, narrowed it, and measured the result. Then you wrote the two sections of a skill that matter, and the agent triaged from an incident and not from raw alerts.

The milestone, measured, with the five numbers side by side. These are the values from the validated run, read from the three replays (Part C table) and the two correlator runs (Part D). The burst is fixed, so your counts should match.

| Stage | Alerts fired | Notifications | Incidents created | Incidents missed | Alerts wrongly merged |
|---|---|---|---|---|---|
| Naive rules | 40 | 40 | not scored | not scored | not scored |
| Grouping and a silence | 40 | 5 | not scored | not scored | not scored |
| Burn-rate pages | 42 | 3 (2 pages, 1 ticket) | not scored | not scored | not scored |
| Correlator, text test off | 36 used (6 silenced left out) | not scored | 1 | cart | 18 |
| Correlator, text test on | 36 used (6 silenced left out) | not scored | 2 | none | 0 |

The last row is the result you were after: 40 alerts reach a person as 3 notifications, they sit in two incidents, none is missed and none is merged into the wrong one. The reduction counts only because the last two columns stay at none and 0.

The agent's answer is only as good as the evidence rules in your skill. Module 6 starts from `runs/m5/incidents.json` and asks which of the calls in it is the cause.

---

## Optional: Weaken the skill and compare the answers

Your two sections are the part of the skill you control. To see what they buy, give the agent a weak version and run the same triage again. About one minute and a few cents.

Edit the installed copy, which is the one the agent reads, so your finished file in `operator/skills-template/` stays as it is. Open `operator/.claude/skills/triage-incident/SKILL.md` and replace the bullets under `## Evidence required` with one line: `The incident lists a failing service`. Do the same under `## Hand over when` with one short line of your choice. Save the file. Edit only; no command.

Run the same triage as in Part E.

```bash
make triage INCIDENT=inc-1
```

[ Expected output ]
```text
SURFACE=triage RUN_PREFIX=m5 bin/operator "Triage incident inc-1. Use the triage-incident skill."
run m5-20261218-093820: asking claude (allowed: Bash(ctx *) Bash(incidents *) Skill(triage-incident)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 5, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: checkout   value: 213.8
cost: $0.0699   tokens in/out: 92708/1784   time: 21 s
run folder: runs/m5-20261218-093820
```

Observe: in validation the weak skill named the same service, `checkout`, for $0.0699 and 21 seconds, so on this clear incident the agent reached the same answer without your sections, because the Steps already say what to do. The cost moved less between skills than between two runs of the same skill ($0.0699 here, $0.0781 for the prepared skill, $0.1576 in Part E). Now read the `handover` line of this run with the `jq` command from Part E and compare it with the one you saw there: that line is where the hand-over rules you wrote show up, and an incident less clear than this one is where the evidence rules decide the answer. Put your skill back with `make install-skill`.

## Optional: Ask the agent to group the same alerts five times

The rules gave the same two incidents each time. Ask the agent to group the same 36 alerts (the burst without the silenced ones) five times, and compare the groupings with each other and with the rules. The alerts are in the question, so a run needs no tool. `make group-agent` runs five agent runs one after the other (about two minutes in total, and between $0.04 and $0.09 each in validation) and prints how much each grouping agrees with the rules. Agreement is the share of alert pairs on which two groupings give the same verdict, together or apart: 1.0 means identical.

Predict: will five runs give the same grouping? Will they match the rules?

```bash
make group-agent
```

[ Expected output ]
```text
bin/group-agent 5
--- run 1 of 5
tool calls: 0, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: -   value: -
cost: $0.0874   tokens in/out: 13760/1863   time: 19 s
run folder: runs/m5-group-20261218-095940
--- run 2 of 5
tool calls: 0, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: -   value: -
cost: $0.0436   tokens in/out: 13760/2043   time: 21 s
run folder: runs/m5-group-20261218-095959
--- run 3 of 5
tool calls: 0, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: -   value: -
cost: $0.0898   tokens in/out: 30168/3554   time: 32 s
run folder: runs/m5-group-20261218-100020
--- run 4 of 5
tool calls: 0, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: -   value: -
cost: $0.0659   tokens in/out: 29243/2589   time: 24 s
run folder: runs/m5-group-20261218-100052
--- run 5 of 5
tool calls: 0, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: -   value: -
cost: $0.0913   tokens in/out: 30216/3615   time: 32 s
run folder: runs/m5-group-20261218-100116

run                         groups agreement with rules
m5-group-20261218-095940         2              1.000
m5-group-20261218-095959         2              1.000
m5-group-20261218-100020         3              1.000
m5-group-20261218-100052         3              1.000
m5-group-20261218-100116         3              1.000

agreement between the runs, over 10 pairs: lowest 1.000, highest 1.000
saved in evals/m5-consistency.json
```


Observe: the table lists the number of groups and the agreement with the rules for each run, then the lowest and highest agreement between the runs. The saved numbers are in `evals/m5-consistency.json`. A rule gives agreement 1.0 with itself every time, and it costs no tokens. In this run the five groupings agreed with each other and with the rules (1.000) even where the number of groups differed (two or three): the extra group holds the alerts that belong to neither incident. A run of the same command at another time gave one run at 0.978, so agreement can slip by a little. Read what each run cost, and decide what you would let the agent do in your own pipeline: group, or only explain a grouping the rules made.

## Optional: On 16 GB, send the alerts to Keep

Needs 16 GB of memory for the Colima VM. Keep is an open source alert correlation tool with an incident inbox. It is large next to Alertmanager (a backend, a UI and a database), so it was not installed on the 5 GB machine used to validate this lab, and the steps after the chart lookup below are not validated here. Add the chart repository and look at what it offers.

```bash
helm repo add keephq https://keephq.github.io/helm-charts
helm search repo keephq/keep
```

[ Expected output ]
```text
"keephq" has been added to your repositories
NAME       	CHART VERSION	APP VERSION	DESCRIPTION    
keephq/keep	0.1.97       	0.54.3     	Keep Helm Chart
```

Observe: the newest chart at validation time shipped Keep 0.54.3. Install it with `helm install keep keephq/keep -n keep --create-namespace --wait --timeout 10m`, then follow the Keep documentation to add its Alertmanager provider and route a copy of the burst to it. Compare the incidents Keep proposes with the two incidents of Part D: how many, which alerts are in each, and what you had to configure. Remove Keep when you are done with `helm uninstall keep -n keep`.

## Teardown

Nothing has to be removed for module 6, which reads `runs/m5/incidents.json`, `evals/m5-noise.json` and the installed skill. The flag is already off. If you want the memory back, `make alertmanager-down` removes Alertmanager and the sink, and `make stop` ends the port-forwards, including the ones that restart themselves.

Your two edits are still in the files: `group_by: ['journey']` in `correlate/alertmanager.yml` and `"min_shared_terms": 1` in `correlate/correlate.json`. To repeat the lab from its starting rules, put both files back. This does not touch your skill, which lives in `operator/skills-template/`. Run it from the `aiops-lab` folder.

```bash
git checkout -- correlate/alertmanager.yml correlate/correlate.json
```

It prints nothing. Run `git status --short correlate` afterwards: it should print nothing either.
