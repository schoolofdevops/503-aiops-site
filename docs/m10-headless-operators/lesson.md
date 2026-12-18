# Lesson: Headless Operators, Alert Triggers and Subagents

{/* DRAFT: authored offline on 2026-12-18. Nothing here has run against the cluster or a model. */}

# Headless Operators, Alert Triggers and Subagents

**Milestone:** An alert starts the agent with no human typing, and the operator installs as one bundle.

This module needs the shop, the ITSM and the rollback runbook from module 9, and Alertmanager and the sink from module 5. If you skipped them, `make catch-up-m10` from the `labs/aiops-lab` folder rebuilds that starting state.

## The job — the alert, not a person, starts the work

Priya reviewed the sale-weekend timeline. "The payment alert fired at the start of the evening peak. Dev saw it, opened a terminal, found the right `make` target and started the agent. That took most of the time the whole incident needed. We built the agent to be fast and then put a person in front of it."

An agent that waits for someone to type is a faster search box. The job of this module is to take the person out of the start, and to keep them in the decision. A **headless** run is an agent run with no terminal and nobody watching: `claude -p` starts it from a script, and it prints one result and exits. The alert starts it. The approval stays with a person.

Taking the person out of the start creates three problems. Who may start a run? What happens when a run fails and nobody sees it? And how does another team install an operator made of skills, hooks and subagents without copying folders by hand?

## Doorbell and receptionist — webhook, queue and duplicates

Think of a clinic. A doorbell rings when a patient arrives. A receptionist decides what happens: is this person known, are they already being seen, is the doctor free, or should they wait? The doorbell does not treat anyone.

Alertmanager is the doorbell. It already groups alerts and sends one notification per group. A **webhook** is its way of calling a program: it sends an HTTP POST with the alerts as JSON. The receptionist is a small receiver on your machine. In the lab it is `headless/receiver.py`, and it does five things in a fixed order.

It checks a **token**, a shared secret in the `Authorization` header, because a webhook that starts an agent is a door. It reads two labels, the alert name and the service, and only if both are plain words and the service is in the registry from module 8. Everything else in the alert, such as the summary text, never reaches the prompt, because alert text is written by whoever can write an alert. It drops **duplicates**: the same set of alert fingerprints inside the window, or a second alert for a service that already has a job queued or running. It puts the job in a **queue** of three, and answers 503 when full, so Alertmanager sends it again later. And one worker takes one job at a time, so ten alerts do not start ten model calls on a 5 GiB machine.

```mermaid
flowchart LR
  AM[Alertmanager] -->|webhook + token| RX{Receiver}
  AM -->|page| ON[On-call receiver]
  RX -->|duplicate or bad label| DROP[Recorded, no run]
  RX -->|new| Q[Queue of 3]
  Q --> W[Worker: bin/operator, one at a time]
  W -->|valid answer| ITSM[(ITSM: incident, change request)]
  W -->|limit hit, no answer| HO[Hand-off note and ticket]
```

Look at the second arrow from Alertmanager. The page goes to the on-call receiver on its own path. If the agent fails, the page still arrives. The agent adds work; it never stands in front of the human alert.

## A bounded shift — limits, a required answer and a hand-off

A night nurse works a fixed shift and writes a handover note, whatever happened. An agent run needs the same: a start, an end and a note.

Four limits end a run, and each one is a flag or a setting. A turn limit (`--max-turns`) stops the loop of model calls and tool calls. A cost limit (`--max-budget-usd`) stops it by spend. A time limit is yours: the wrapper kills the process after `TIMEOUT_S` seconds, because a run that waits on a slow tool can stay busy without being useful. The fourth is the **answer format**: `--json-schema` makes the run return a verdict, a summary and a list of evidence, in a field called `structured_output`. A run that ends without one has no answer, and the receiver does not guess one.

The receiver treats four outcomes the same way. No answer file, an answer that fails the schema check, a verdict of `not_enough_evidence`, or a timeout: each is a **hand-off**. The receiver writes a note with the reason, opens an incident that starts "agent did not complete", and stops. It does not retry, because a retry on a timeout doubles the cost of a problem it does not understand. A person takes the ticket. In the lab you force this with one setting, `TIMEOUT_S=5`, and read the result.

The same run works on Codex. Setting `AGENT=codex` swaps the command, and three things change in a way that matters. Codex takes its instructions from `AGENTS.md`, not from a Claude Code plugin. The per-call hook that refuses commands and removes secrets does not run, so the protection is the read-only sandbox of the command plus a clean-up from its event stream. And the limits are different flags.

:::tip[Where you will use this]

When an alert starts an agent, review the limits before you review the prompt. A run that can spend $1 and run 4 minutes per alert, on a flapping alert, is a bill and a queue. Set the turn, time and cost limits, then watch the first week of hand-offs. Their count tells you where the limits or the skills are wrong.

:::

## Specialists on one case — one agent or subagents

A casualty doctor sees a patient, then calls the radiologist for one picture and gets one report back. The doctor does not read the radiologist's thinking and does not carry the scan machine around. A **subagent** works like that. The main agent starts it with a task. It runs with its own instructions, its own tool list and its own context window, and it hands back one message. The main agent's context grows by that message and not by every query the subagent ran.

Claude Code defines a subagent as a Markdown file with a name, a description and a tool list, or as JSON through the `--agents` flag for one session. The module's design has two: `triage` reads the incident, the recorded changes and the owners, and `rca` finds the root cause from the triage summary. A single agent does both in one conversation.

When does the split help? Three reasons. The root cause work reads a lot, and a separate context keeps the main conversation short. Each specialist has fewer tools, so there is less it can misuse. And two short prompts are easier to test than one long one. When does it hurt? Every hand-over loses detail, each subagent pays for its own start-up, and the main agent can still repeat a claim the subagent did not support. So the module does not argue. It measures: the same incidents, the same tool surface, one agent against two subagents, and four columns. Accuracy, unsupported claims, tokens and seconds. Keep the design that the numbers support, and on three incidents that is a small claim.

One safety point. A subagent's tools are a list of tool names, and `Bash` is one name. The command-level rule stays in the pre-tool hook, which checks subagent calls too, and the main agent may start a subagent only in a run that was started with them.

## A toolbox with a label — the operator as one plugin

By now the operator is a skill folder, a hooks script written to a `settings.json` for each run, an agent JSON, an instructions file, and a list of commands to put on `PATH`. Dev knows how it fits together. Another team does not, and Marcus cannot review what he cannot list.

A Claude Code **plugin** is a folder that Claude Code loads as one unit. A manifest at `.claude-plugin/plugin.json` gives it a name and a version. The skills sit under `skills/`, the subagents under `agents/`, and the hooks in `hooks/hooks.json`, which refers to its own scripts through `${CLAUDE_PLUGIN_ROOT}`. Plugin skills get the plugin name as a prefix, as in `aiops-operator:triage-incident`, so two plugins can have a skill of the same name. A plugin is installed from a **marketplace**, which is a catalog file that says where each plugin is. A marketplace can be a folder or a repository, so a team can host its own.

What goes in matters as much as what stays out. The bundle holds procedures and policy: skills, two subagents, the hooks and their redaction rules. It holds no token, no kubeconfig, no `agent.env`, and not the tools themselves (`ctx`, `itsm`, `remediate`), which belong to the team's own `bin/`. A reviewer reads the file list with checksums, then installs. Two notes the lab shows. A plugin's agents do not honour `permissionMode`, `hooks` or `mcpServers` in their own files, so the safety rules must live in the plugin's hooks. And what an installed plugin runs, it runs with your permissions, which is why the review comes first.

You can test the bundle without touching your own settings: give Claude Code a new, empty folder as its config directory, add the marketplace, install, list. The lab does exactly that, and it calls no model.

:::tip[Where you will use this]

When a second team asks for the operator, send the plugin and its file list, not a folder to copy. When you change a skill, bump the version, so the change is a diff someone can review. In module 11 the same bundle is what you sign and audit.

:::

## Worked example — a bad release starts a run

The fault is the bad release of `product-catalog` from module 6. The probe of module 8 fails. A small watcher, standing in for an alert rule, sends `ServiceProbeFailing` to Alertmanager. Alertmanager sends the page to the on-call receiver and the same alert to the receiver on your machine. The receiver checks the token, reads the labels, queues a job and starts `bin/operator` with the `itsm` tool surface. The agent reads the service and the ledger, opens the incident with a triage summary, attaches the root cause report, asks the gate for the rollback and raises the change request. When it asks for the change to run, the ITSM refuses, because nobody approved it, and the agent reports that.

Send the same webhook again and the receiver records a duplicate and starts nothing. Set a five-second limit and replay it: the run ends without an answer, the receiver opens "agent did not complete", and the page is still in the sink.

## It comes back later

The receiver and the plugin are what module 11 governs: who may start a run, what a run may touch, and how to prove it afterwards. Module 12 runs this chain from the first alert to the last ticket as the capstone, and measures it. The deep dive covers when a team needs an agent SDK, a managed agent or an agent as a Kubernetes resource instead of a shell script.

You will meet this again in modules 11 and 12.

## 60-second recap card

- An alert starts the run through a webhook receiver with a token, a queue and a duplicate check. The page does not depend on it.
- Read two plain labels, never the alert text. A label that is not a plain word, or a service not in the registry, starts nothing.
- Every run has a turn, a time and a cost limit and a required answer format. Anything else is a hand-off: a note and a ticket, no retry.
- Subagents give their own context and tools. Measure them against one agent on the same incidents before you keep them.
- The operator ships as one plugin with a name, a version and a file list. It holds procedures and policy, not secrets or tools.

For the lab: you will trip the fault, watch the alert start the run, replay it, force a timeout, read the comparison and install the plugin.

### Sources

- [Run Claude Code programmatically (`-p`, `--output-format json`, `--json-schema`)](https://code.claude.com/docs/en/headless)
- [Create custom subagents (file format, `--agents`, tools)](https://code.claude.com/docs/en/sub-agents)
- [Create plugins (manifest, layout, `--plugin-dir`, `claude plugin validate`)](https://code.claude.com/docs/en/plugins/create)
- [Install and manage plugins (marketplaces, scopes, `claude plugin install`)](https://code.claude.com/docs/en/plugins/install)
