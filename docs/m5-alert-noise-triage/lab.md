# Cut an alert storm to two incidents and triage one

{/* DRAFT: commands, assets and checks are written and tested offline. Every CAPTURE placeholder below must be replaced with real output from a live run of that exact command before this page is published. */}

# Cut an alert storm to two incidents and triage one

Priya's pager went off 43 times for one payment problem. In this lab you replay a prepared 40-alert burst through Alertmanager and count what reaches a person. You change the rules until the count is two pages, then correlate the alerts into incidents and have the agent triage one of them.

**Alertmanager** is the Prometheus project's alert router: rules send it alerts, and it removes duplicates, groups alerts, mutes some, and sends notifications to receivers. It matters at work because most of the noise your on-call lead feels is created, or removed, in this one component and in the rules in front of it.

Milestone: An alert storm becomes two incidents with a triage summary, and the reduction is measured.

Time: about 25 minutes for the core path, on a machine that is not busy. Each of the three replays takes about a minute and a half: 30 seconds of posts and a 40-second wait for the group timers (`--speed` and `--settle` in `correlate/burst.py`). Optional sections: about 10 minutes for the five grouping runs, and about 15 for Keep.

## Before you start

- **Environment.** The kind cluster `aiops` exists, the shop is running (14 pods), the LGTM pod and the Collector run in `observability`, and `context/topology.json` and `context/changes.jsonl` from module 3 are in place. If you skipped module 3 or 4, run `make catch-up-m5` from the folder below. It rebuilds that starting state and sets the correlator back to its starting settings.
- **What this lab adds to the cluster.** One pod in `observability` with two containers: Alertmanager v0.35.1 and a small webhook sink that keeps every notification so you can count them. It asks for 40 MiB of memory in total and is limited to 160 MiB (`telemetry/alertmanager.yaml`). The first start pulls two small images.
- **The burst is prepared data.** `data/seed/alert-burst.json` holds 40 alerts and two success series, made from a fixed seed by `correlate/make_burst.py`. It is modelled on one storm: checkout cannot reach payment (the fault you trip in Part A) while the cart fails for an unrelated reason. It is replayed, not recorded from your cluster, so every learner gets the same 40 alerts.
- **Access.** `localhost` ports 8080, 9093 and 9094. Part E calls a model through the agent CLI, and a run is limited to 12 turns, 240 seconds and $0.75 (set in `bin/operator`). The cost line printed at the end of the run is the measured cost of your run. With no `claude` or `codex` command, or no sign-in, read the recorded run in `runs/recorded/m5-triage` instead; the lab still passes, and each agent line of `make check-m5` then ends with `(recorded run)`.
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

{/* CAPTURE: A0 */}

## Part A: See what one fault does

The storm in this lab starts with one fault. `paymentUnreachable` gives the checkout service a wrong address for payment. Payment itself stays healthy, so there is nothing to see in payment's own errors. Open the shop's front door and trip the flag.

```bash
make port-forward
bin/fault paymentUnreachable on
```

{/* CAPTURE: A1 */}

Place one order. A `200` is a success. Anything else is the symptom; the flag takes a few seconds to reach checkout, so run it again if you see a `200`.

```bash
bin/try-checkout
```

{/* CAPTURE: A2 */}

Read the last lines of the checkout log. This is the text that a failing call leaves behind, and the burst you replay next carries the same kind of text in its alerts.

```bash
kubectl logs deploy/checkout --tail=3
```

{/* CAPTURE: A3 */}

Observe: the error comes from the call to payment, not from payment. A rule on every service would now fire for checkout (errors), for the frontend and the proxy (500 replies), and for payment (its requests stopped). One user-facing problem becomes four services' alerts. Turn the flag off.

```bash
bin/fault clear
```

{/* CAPTURE: A4 */}

## Part B: Replay the burst with naive rules

Install Alertmanager and its sink. `make alertmanager` makes two ConfigMaps from `correlate/alertmanager.yml` and `correlate/sink.py`, applies `telemetry/alertmanager.yaml`, restarts the pod and starts port-forwards on 9093 (Alertmanager) and 9094 (the sink).

```bash
make alertmanager
```

{/* CAPTURE: B1 */}

Check the pod. Both containers must be ready.

```bash
kubectl get pods -n observability
```

{/* CAPTURE: B2 */}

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

Predict before you run: 40 distinct alerts, no grouping. How many notifications reach `oncall`? Then replay the burst with the naive rules, in which every symptom alert has severity `page`. `make burst` applies your configuration first (it restarts Alertmanager, so every replay starts empty), posts the alerts the way Prometheus does (every alert that is still firing is sent again every 30 burst seconds) and counts what the sink received.

```bash
make burst RULES=naive
```

{/* CAPTURE: B3 */}

Observe: `distinct alerts` is 40, and `alert posts` is much higher, because Alertmanager received each firing alert again at every re-send and treated the repeats as the same alert. That is **deduplication**: an alert is identified by its labels, so a repeat changes nothing. Then read `notifications delivered`: this is the number a person feels. The proof is `evals/m5-noise.json`, key `naive`, not your reading of the table.

## Part C: Group, silence and page on burn rate

Three changes, in the order a team would make them. Grouping needs one edit. A silence is a record you create. Burn-rate pages are a different set of rules.

Open `correlate/alertmanager.yml` in your editor. In the `route:` block, put a `#` in front of `group_by: ['...']` and remove the `#` in front of the line under it. Save the file. This is the one edit of the lab.

Filename: correlate/alertmanager.yml (the edit)

```diff
-  group_by: ['...']
-  # group_by: ['journey']               # one notification per user journey: checkout, cart, other
+  # group_by: ['...']
+  group_by: ['journey']                 # one notification per user journey: checkout, cart, other
```

`journey` is a label the replay adds before an alert reaches Alertmanager (`correlate/enrich.json` maps a service or an operation to `checkout`, `cart` or `other`). Adding it is **enrichment**: the alert now says which user journey it belongs to, so a rule can group on it.

The second change is a **silence**: a record in Alertmanager that mutes alerts matching a label, for a stated time, with a comment. Two of the burst's services, `shipping` and `quote`, were being changed on purpose, which is why they alerted (6 alerts). `SILENCE=shipping,quote` makes the replay create that silence before the first alert. Replay the same naive rules with both changes.

```bash
make burst RULES=naive STAGE=grouped SILENCE=shipping,quote
```

{/* CAPTURE: C1 */}

Observe: `silenced` is 6, and the notifications fall because alerts of one journey travel together. Check whether more than one notification reaches `oncall` for the same journey: a group sends again every `group_interval` when new alerts join it, and the alerts of this burst arrive over several minutes. That is correct behaviour, and it is why the next change pages on something else.

Now the rules. Read the page rule. The objective is that 99.9 percent of checkout requests succeed, so the **error budget** is the 0.1 percent allowed to fail. **Burn rate** is how many times faster than allowed the budget is being spent.

Filename: correlate/rules-burnrate.yaml (excerpt)

```yaml
      - alert: SLOBurnFast
        expr: journey:checkout_error_ratio:rate1h > (14.4 * 0.001) and journey:checkout_error_ratio:rate5m > (14.4 * 0.001)
        labels: {severity: page, kind: slo, journey: checkout}
```

At 14.4 times, a 30-day budget is gone in about two days, and 2 percent of it is spent in one hour: the page level of the Google SRE Workbook for a 99.9 percent objective. Both windows must agree: the long one says the burn is real, the short one says it is still happening. The per-service symptom rules stay, but as `severity: ticket`. The replay evaluates the same test (both windows above 14.4 times the budget) on the two success series in the burst.

Predict: the config already has the grouping edit and the inhibition rule. How many notifications reach `oncall` now? Replay with the burn-rate rules.

```bash
make burst RULES=burnrate SILENCE=shipping,quote
```

{/* CAPTURE: C2 */}

Observe: two pages, one per journey, and the line `silenced` and `inhibited`. The symptom alerts of the paged journeys are **inhibited**: while the page for a journey fires, the rule with `equal: [journey]` mutes its symptom alerts. The checkout page arrives at +30 s and the cart page at +90 s of burst time in this data; the tickets route waits 20 s (`group_wait`) so the page can arrive before any ticket is sent. Put the three stages side by side.

```bash
make noise-table
```

{/* CAPTURE: C3 */}

Evidence: `evals/m5-noise.json` holds the three stages. Read the three columns as one story: 40 alerts and as many notifications, then grouped, then two pages. Two limits of the numbers: the burst is synthetic, and fewer notifications is only good if the same incidents are still visible, which Part D checks.

## Part D: Correlate the alerts into incidents

Two pages say users are hurt, in two journeys. They do not say where to start. The correlator in `correlate/correlate.py` reads the alerts that are still firing (silenced ones are left out, inhibited ones are kept) and links two alerts when all three hold: they started within `window_s` seconds, their services are at most `topology_hops` calls apart in `context/topology.json`, and they share at least `min_shared_terms` words of operation and error text. A chain of links makes an incident.

Filename: correlate/correlate.json

```json
{
  "window_s": 180,
  "topology_hops": 1,
  "min_shared_terms": 0,
  "min_alerts": 2,
  "stop_words": ["post", "get", "api", "13", "internal", "..."]
}
```

`min_shared_terms: 0` means the text test is off: time and topology alone link alerts. Run the correlator and score it. The score compares each incident with the truth of the burst (`data/seed/alert-burst.truth.json`), which only the scorer reads.

```bash
make correlate
```

{/* CAPTURE: D1 */}

Observe: one incident, and `incidents missed: cart`. The cart alerts are not gone, they are inside the payment incident, where nobody will look for them. Checkout calls cart, and the frontend calls both, so in the topology every service of the cart problem is one hop from the payment problem and the alerts started within three minutes of each other. This is the planned failure of the lab: a grouping rule that is too broad hides the second incident.

Narrow the rule. In `correlate/correlate.json` set `"min_shared_terms"` to `1`. Now two alerts are linked only when they also share a word of their error text or operation, such as `charge` or `cart`. Run it again.

```bash
make correlate
```

{/* CAPTURE: D2 */}

Observe: two incidents, nothing missed, and `alerts wrongly merged: 0`. The alerts left `ungrouped` are noise that no rule should merge into either incident: they stay visible, one by one. The numbers that show whether the reduction is real are all in this output: alerts fired (40), notifications delivered (Part C), incidents created, incidents missed and alerts wrongly merged. A reduction that hides an incident is not a reduction.

Look at the incident that holds checkout, the way the agent will see it. The output is long; read the `calls_between_these_services` list and `error_text`.

```bash
bin/incidents show inc-1
```

{/* CAPTURE: D3 */}

Observe: the call `checkout` to `payment` is in the list, and the error text is a failed lookup of an address. The payment alert in the list is a drop in requests, with no error. Those two facts decide Part E.

## Part E: Write the triage skill and have the agent use it

A **skill** is a folder with a `SKILL.md` that tells the agent how to do one task: when it applies, the steps, the evidence it must have and when to hand over. The agent sees only the skill's name and description at the start. It reads the rest when it decides to use the skill, so a long procedure costs almost nothing until it is needed.

`operator/skills-template/triage-incident/SKILL.md` has the steps written and two sections for you to write: what evidence the skill requires before it names a failing call, and when it must hand over to a person. Those two sections are what keeps an agent from guessing.

Filename: operator/skills-template/triage-incident/SKILL.md (the two sections you write)

```markdown
## Evidence required

TODO(you): list the evidence this skill must have before it names a failing call. Write three to five bullet points. ...

## Hand over when

TODO(you): list the cases in which the skill must stop and hand the incident to a person instead of naming a failing call. ...
```

Open the file and replace each `TODO(you)` paragraph with three to five bullets. Use what Part D showed you: the edge in the incident, the error text, the callee's own alerts, the recorded changes. Then check that the agent signs in. It makes one small call and costs a fraction of a cent.

```bash
make check-agent
```

{/* CAPTURE: E1 */}

Install the skill. The command refuses a file that still has a `TODO(you)` line, and copies a finished one to `operator/.claude/skills/triage-incident/SKILL.md`, where the agent runs.

```bash
make install-skill
```

{/* CAPTURE: E2 */}

Run the agent on the payment incident. The prompt gives it an incident id, not a pile of alerts. It can read the incident (`incidents show`), the topology and changes (`ctx`), and load this one skill. It cannot change anything.

```bash
make triage INCIDENT=inc-1
```

{/* CAPTURE: E3 */}

Read the answer. `failing_call` says which call, `injected_in` says in which service the fault sits, and `handover` says who takes it.

```bash
jq '{incident, failing_call, injected_in, handover, summary}' $(ls -dt runs/m5-[0-9]*/ | head -1)answer.json
```

{/* CAPTURE: E4 */}

Observe: the failing call is `checkout` to `payment`, injected in `checkout`. That is the answer because payment's alert shows no errors, only a drop in requests, so payment is healthy and is not being reached. If your skill left that rule out, the agent may have named payment instead; read your sections again.

Evidence: do not trust the summary. Read what the agent actually did: the order of its tool calls.

```bash
jq -r 'select(.seq) | "\(.seq) \(.tool) \(.input)"' $(ls -dt runs/m5-[0-9]*/ | head -1)tool-calls.jsonl
```

{/* CAPTURE: E5 */}

Observe: a `Skill` call first, then `incidents show`, then `ctx` calls for changes and owner. Run the check for the whole lab.

```bash
make check-m5
```

{/* CAPTURE: E6 */}

## Summary

You replayed one burst four ways and counted: 40 alerts became 40 notifications with naive rules, fewer with grouping and a silence, and two pages with burn-rate rules and inhibition. You correlated the alerts into incidents with time, topology and text, saw a broad rule hide the cart incident inside the payment incident, narrowed it, and measured the result. Then you wrote the two sections of a skill that matter, and the agent triaged from an incident and not from raw alerts.

The agent's answer is only as good as the evidence rules in your skill. Module 6 starts from `runs/m5/incidents.json` and asks which of the calls in it is the cause.

---

## Optional: Ask the agent to group the same alerts five times

The rules gave the same two incidents each time. Ask the agent to group the same 36 alerts (the burst without the silenced ones) five times, and compare the groupings with each other and with the rules. The alerts are in the question, so a run needs no tool. `make group-agent` runs five agent runs one after the other and prints how much each grouping agrees with the rules. Agreement is the share of alert pairs on which two groupings give the same verdict, together or apart: 1.0 means identical.

Predict: will five runs give the same grouping? Will they match the rules?

```bash
make group-agent
```

{/* CAPTURE: O1 */}

Observe: the table lists the number of groups and the agreement with the rules for each run, then the lowest and highest agreement between the runs. The saved numbers are in `evals/m5-consistency.json`. A rule gives agreement 1.0 with itself every time, and it costs no tokens. Read how far the runs differ, and what each cost, and decide what you would let the agent do in your own pipeline: group, or only explain a grouping the rules made.

## Optional: On 16 GB, send the alerts to Keep

Needs 16 GB of memory for the Colima VM. Keep is an open source alert correlation tool with an incident inbox. This section sends the same burst to Keep and lets you compare its inbox with your own incidents. Keep is large next to Alertmanager (it runs a backend, a UI and a database), so stop other work first.

Add the chart repository and look at what it offers. The course was written against Keep v0.55.0, so check the `APP VERSION` column.

```bash
helm repo add keephq https://keephq.github.io/helm-charts
helm search repo keephq/keep
```

{/* CAPTURE: K1 */}

Install Keep in its own namespace and wait for the pods.

```bash
helm install keep keephq/keep -n keep --create-namespace --wait --timeout 10m
```

{/* CAPTURE: K2 */}

List the services. The one that serves the web UI is the one with the port you open in a browser; use its name in the next command.

```bash
kubectl get svc -n keep
```

{/* CAPTURE: K3 */}

Open the UI on `localhost:3001`, with the service name from the table in place of `<ui-service>` and its port in place of `<port>`. It keeps running in the background; `make stop` ends it.

```bash
bin/forward keep keep <ui-service> 3001:<port>
```

{/* CAPTURE: K3b */}

In the Keep UI, open Providers, add the Prometheus (Alertmanager) provider and copy the webhook URL and API key it shows. Add a second webhook receiver to `correlate/alertmanager.yml`, with that URL, next to `oncall` and `tickets`. Keep's page lists the exact fields. Then route a copy of every alert to it by adding `continue: true` to the root route's first child route, and replay.

```bash
make burst RULES=naive STAGE=keep
```

{/* CAPTURE: K4 */}

Observe: open the alert feed and the incidents view in Keep. Compare the incidents Keep proposes with the two incidents of Part D: how many, which alerts are in each, and what you had to configure to get there. Remove Keep when you are done: `helm uninstall keep -n keep`.

## Teardown

Nothing has to be removed for module 6, which reads `runs/m5/incidents.json`, `evals/m5-noise.json` and the installed skill. The flag is already off. If you want the memory back, `make alertmanager-down` removes Alertmanager and the sink, and `make stop` ends the port-forwards.
