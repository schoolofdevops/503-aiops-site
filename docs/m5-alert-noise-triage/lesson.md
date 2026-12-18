# Lesson: Alert Noise Reduction and Incident Triage

**Milestone:** An alert storm becomes two incidents with a triage summary, and the reduction is measured.

<Slides src="decks/m5-alert-noise-triage.html" title="M5 — Alert Noise Reduction and Incident Triage" />

## The job — one payment fault, 43 pages

Priya is the on-call lead, the engineer whose phone rings when production breaks. A **page** is that call or push notification. She said: "One payment problem paged me 43 times last quarter: frontend, checkout, cart, all of them. I want one page that tells me where to start."

Her pager did what it was told. Every service has rules, and each rule fires on its own symptom. When one call fails, every service near it has a bad minute, so every rule fires. The fault was one. The pages were dozens.

In this module you take a prepared burst of 40 alerts and count what reaches a person. Then you bring it down in four steps: page on what users feel, let Alertmanager group and mute, correlate what is left into incidents, and let the agent triage one incident. To **triage** is to decide what is broken, how bad it is and who acts first. The **agent** is the headless Claude Code run you set up in module 2 (the operator wrapper that `bin/operator` calls): it reads data through **tool calls** (commands it is allowed to run), and a **hook**, a small script, checks every call before it runs. Last, you measure what you saved, and what you may have hidden.

This module needs the topology file `context/topology.json` and the change ledger from module 3, and the agent wrapper and findings idea from module 4. If you skipped them, run `make catch-up-m5` from the `labs/aiops-lab` folder. It rebuilds that starting state.

## Why alert storms happen — one fault, many symptoms

Think of a building with a smoke alarm in every room and no panel. A small fire in the kitchen sets off the kitchen, the hall, the stairs and the flat above. Four alarms, one fire, and nobody knows which room to run to.

Your shop does the same. In the lab, `paymentUnreachable` gives checkout a wrong address for payment. Payment is healthy and shows no errors, only silence: its requests stop. Checkout fails, the frontend returns 500, the front proxy (the `frontend-proxy` service) returns 500, and latency rises on all three. Rules written per service see only their own service, so each fires, and each page says "something is wrong here", which is true and does not help.

```mermaid
flowchart LR
  F[wrong payment address] --> C[checkout errors]
  C --> FE[frontend 500s]
  FE --> P[proxy 500s]
  F -.-> PAY[payment: requests stop]
  C --> A1[alert]
  FE --> A2[alert]
  P --> A3[alert]
  PAY --> A4[alert]
```

An unrelated cart fault at the same time adds its own set. The pager cannot tell the sets apart, because no per-service rule says which user problem it belongs to.

## Burn-rate alerts — page on what users feel

Think of a car. You do not want a light for every sensor; you want the fuel gauge, which answers the one question that matters: will I arrive. Users ask one thing too: does checkout work.

An **SLO** (service level objective) is a target for that: for example, 99.9 percent of checkout requests succeed over 30 days. The **error budget** is what the target leaves: 0.1 percent of requests may fail. **Burn rate** is how many times faster than allowed you are spending that budget. Burn rate 1 spends it exactly over 30 days. Burn rate 14.4 spends 2 percent of it in one hour.

The Google SRE Workbook recommends paging on a burn rate of 14.4 measured over one hour, and also over five minutes. The long window says the burn is real. The short one says it is still happening, so the page clears soon after you fix it. The workbook sets the short window at one twelfth of the long one. Slower burns get a lower rate over longer windows: 6 over six hours pages, 1 over three days opens a ticket.

Two things change for the on-call lead. A page now means users are hurt, which is the SRE book's test that every page is actionable. And the per-service symptom rules are not deleted. They become tickets: evidence for whoever investigates, not a reason to wake anyone.

## Alertmanager rules — deduplication, grouping, inhibition, silence, enrichment

Think of the sorting office of a post room. Letters arrive from everywhere. The room removes copies, puts letters for one address in one bag, holds some back, and sends the rest on. It does not read the letters.

Alertmanager is that room. It applies five plain rules, and none of them needs a model.

- **Deduplication.** An alert carries **labels**, name and value pairs such as `service="checkout"` or `severity="page"`, and it is identified by them. Prometheus sends every firing alert again about every minute (the default resend delay), and Alertmanager treats a repeat as the same alert. A group that has not changed is not sent again before `repeat_interval`.
- **Grouping.** `group_by` names the labels that decide what travels in one notification. `group_wait` holds the first notification for a moment so related alerts can join it. The special value `'...'` groups by every label, which turns grouping off, and the Prometheus docs say that is unlikely to be what you want.
- **Inhibition.** While one alert fires, it mutes others. In the lab a burn-rate page mutes the symptom alerts of the same user journey (a `journey` label such as `checkout`, the path a user takes), with `equal: [journey]`. The muted alerts are kept, not lost.
- **Silence.** A silence is a record, created at run time, that mutes alerts matching a label for a stated time. It is for planned work, and it carries a comment and a name.
- **Enrichment.** Adding labels before the alert arrives. The lab adds `journey`, so a rule can group on the user's problem and not on the service.

```mermaid
flowchart LR
  R[rules and re-sends] --> D[deduplicate by labels]
  D --> S{silenced?}
  S -- yes --> X[muted, kept]
  S -- no --> I{inhibited?}
  I -- yes --> X
  I -- no --> G[group_by, group_wait]
  G --> N[notification]
```

One timing detail matters. An inhibiting alert must arrive before the alerts it mutes are sent. The lab's ticket route waits longer (`group_wait: 20s`) than the page route (`5s`) so the page can arrive first. In production the defaults are 30 seconds, 5 minutes and 4 hours; set them from how fast pages should arrive.

## Correlation — time, topology and text into incidents

Think of a detective's pinboard: a photo, a receipt, a ticket stub. Two items go together when they happened close in time, when they can be connected, and when they talk about the same thing.

Correlation does the same with alerts. Two alerts link when all three hold:

1. **Time.** They started within a few minutes of each other.
2. **Topology.** Their services are the same, or one call apart, in the call graph you built in module 3. An alert on payment and an alert on checkout belong together because checkout calls payment.
3. **Text.** They share words of their operation or error text, for example the same failed address.

A chain of links is one incident. The lab shows what happens when you drop a test. With time and topology alone, checkout calls cart, and the frontend calls both, so the cart problem is one hop from the payment problem and the two merge into one incident. The cart outage is still in the alert list, but nobody looks for it inside the payment incident. The fix is the third test. Narrowing the rule brings the second incident back.

Grouping by a label, as Alertmanager does, needs someone to maintain the label. Correlation by topology follows the system as it changes. That is why you keep both: labels for routing, topology for incidents.

## Measuring noise reduction — five numbers

Think of a spam filter. An inbox cut from 40 mails to 3 looks clean until a bank notice sits in the spam folder.

A drop from 40 to 2 looks good. It is only good if nothing real was lost. Report five numbers together:

- alerts fired
- notifications delivered
- incidents created
- incidents missed: real problems that no incident contains
- alerts wrongly merged: alerts placed in an incident they do not belong to

The lab scores the correlator against a known truth, because for a synthetic burst you can know it. In your own system you build that truth from past incidents and their postmortems, and you re-run it whenever a rule changes. A rule change that improves the first three numbers and worsens the last two is a regression, not progress.

## Agent skills — triage from an incident, not from raw alerts

Think of a recipe card pinned in the kitchen. The cook does not read every card each morning. They read the titles, and open the one that fits tonight's dish.

A **skill** is a folder with a `SKILL.md`. Its short description is loaded so the agent knows the skill exists. Its body loads when the agent uses it, so a long procedure costs almost nothing until needed, which is the point the Claude Code documentation makes about skills.

Where an agent helps here, and where it does not:

- It helps to **summarise** a group: read an incident and say which call fails, where to start and who owns it, in three sentences.
- It does not need to **deduplicate or group**. Those are plain rules that run the same way every time, cost nothing and can be explained. The optional lab asks the agent to group the same alerts five times and measures how much the runs differ.

The triage skill holds a procedure and two sections that you write. **Evidence required** lists what must be in hand before the agent names a failing call: the edge in the topology, the error text, whether the callee reports errors or only a drop in requests. **Hand over when** lists the cases where it must stop and give the incident to a person. A skill is guidance, not enforcement: the hook that refuses any tool call outside a short list does the enforcing, and the agent reads and changes nothing.

## Sources

- [Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Google SRE book: Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Prometheus: Alertmanager configuration (group_by, inhibit_rule, timers)](https://prometheus.io/docs/alerting/latest/configuration/)
- [Prometheus: Alertmanager overview (grouping, inhibition, silences)](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Claude Code: extend Claude with skills](https://code.claude.com/docs/en/skills)

## 60-second recap

:::tip[60-second recap]

- One fault fires a rule in every nearby service. Per-service rules cannot say which user problem an alert belongs to.
- Page on burn rate: how many times faster than allowed the error budget is spent. 14.4 over one hour and five minutes is the page level for a 99.9 percent objective. Symptom rules become tickets.
- Alertmanager has five plain rules: deduplicate by labels, group with `group_by`, inhibit, silence, and enrich with labels before the alert arrives.
- An inhibiting alert must arrive before the alerts it mutes are sent, so tickets wait longer than pages.
- Correlate by time, topology and text. Drop the text test and a cart outage merges into the payment incident and is hidden.
- Measure five numbers together: alerts fired, notifications delivered, incidents created, incidents missed, alerts wrongly merged.
- A skill is a recipe card: its description is always loaded, its body only when used. Write the evidence it requires and when it hands over.

:::

For the lab: replay the burst with naive rules, group it with one edit and a silence, page on burn rate, correlate with the topology and fix the broad rule, then write the two sections of the triage skill and read what the agent does with it.

You will meet this again in modules 6, 9, 10 and 12.
