# Start the operator from an alert, bound its runs and package it as a plugin

{/* DRAFT: authored offline on 2026-12-18. Nothing in this page has run against the cluster or a model. Every CAPTURE marker is one command whose real output the validator folds in. */}

# Start the operator from an alert, bound its runs and package it as a plugin

In module 9 you typed the command that made the agent open the incident. In this lab an alert does it. You point Alertmanager at a small receiver on your machine. When the bad release of `product-catalog` makes its probe fail, the alert starts a headless agent run (the agent run from earlier modules, started by a script instead of a person at a terminal): it opens the incident, attaches the root cause report and raises the change request, and then it stops at the approval, because only a person gives that. You then limit the run, watch a run that hits its limit turn into a hand-off, compare one agent with two subagents, and build the whole operator as one plugin.

Three pieces are new. The **receiver** (`headless/receiver.py`) is a small web service on the host. It checks a token, drops duplicates, keeps a queue, and starts `bin/operator` for one alert at a time. The **alert stand-in** (`headless/probe_alert.py`) does the job of an alert rule: this lab has no Prometheus ruler (the part of Prometheus that evaluates alert rules), so it checks the module 8 probe, a real test request through the shop's front door, every 15 seconds and sends the alert to Alertmanager while the probe fails. The **plugin build** (`headless/make_plugin.py`) collects the skills, two subagents and the hooks into one folder.

Milestone: An alert starts the agent with no human typing, and the operator installs as one bundle.

Time: about 25 minutes for the core path. Optional sections: about 6 minutes for Codex, 12 for the live subagent comparison, 10 for HolmesGPT (an open-source AI troubleshooting tool), 8 for an agent SDK (a code library for building agents).

## Before you start

- **Environment.** The kind cluster `aiops` with the shop, telemetry, the executor and the ITSM stub from module 9. If you skipped them, run `make catch-up-m10` from the `labs/aiops-lab` folder. It rebuilds that state, starts the ITSM, installs the skills and Alertmanager from module 5, and clears earlier module 10 results. It takes a few minutes.
- **Memory.** The receiver is a Python process of a few megabytes. It runs one agent at a time, so the machine runs the same load as in module 9. {/* CAPTURE: host-memory (resident memory of the receiver while idle and while one run is going) */}
- **Usage.** One triggered run calls a model through the agent CLI. The limits of the run are 20 turns (a turn is one model call plus the tool call it asks for), 240 seconds and $1.00 (set in `headless/receiver.py`, changed with `MAX_TURNS`, `TIMEOUT_S` and `MAX_BUDGET_USD`). {/* CAPTURE: usage-ranges (cost, turns and time of the triggered run, three passes) */} With no `claude` or `codex` command (the agent's command-line program) or no sign-in, the run ends in a hand-off, which is also part of this lab. Sign-in is the same as in module 8.
- **Evidence.** The proof that each step worked is a printed line or a record: `queued`, `duplicate`, an incident opened by `agent:m10-...`, a change request that nobody approved, `handed-off`. The last step reads them all.

Work from the `aiops-lab` folder of the labs repository and stay there. This block moves there, makes `shop` the default namespace and forwards the shop's front door to `localhost:8080`, which the probe needs. Run it once.

```bash
cd 503-aiops-labs/labs/aiops-lab
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
make port-forward
```

[ Expected output ]
{/* CAPTURE: a0 */}

## Part A: Start the receiver and connect Alertmanager

A webhook that starts an agent is a door into your cluster's tooling, so the receiver is built like one. It answers only a request that carries its token, it reads two labels of an alert (the alert name and the service, both plain words, and the service must be in the registry from module 8) and nothing else, and it never puts alert text into the prompt. Start it.

```bash
make headless-up
```

[ Expected output ]
{/* CAPTURE: a1 (receiver on 0.0.0.0:9095, token in runs/m10/receiver.token, services: cart, product-catalog) */}

Try the door without the token. Alertmanager will send the token; you do not have it in this command.

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:9095/alertmanager -d '{}'
```

[ Expected output ]
{/* CAPTURE: a2 (401) */}

Observe: `401`, and nothing recorded. Now the other end. Module 5's Alertmanager sends each page to one webhook, the sink. Read the excerpt below; the file `headless/alertmanager.yml.tmpl` is supplied. It is module 5's configuration with one added webhook, to the receiver, in the **same** receiver block as the page.

```yaml
receivers:
  - name: oncall
    webhook_configs:
      - url: http://localhost:9094/oncall                 # the sink: the page, as before
      - url: http://@RECEIVER_HOST@:9095/alertmanager     # the host receiver: starts bin/operator
        http_config:
          authorization: {type: Bearer, credentials: "@TOKEN@"}
```

Apply it. The command fills in the token and the host name (`host.docker.internal` is how a pod reaches your machine), replaces the Alertmanager configuration and restarts it, so it starts empty.

```bash
make headless-alertmanager
```

[ Expected output ]
{/* CAPTURE: a3 (configmap configured, rollout restarted and successfully rolled out, two port-forwards started) */}

Observe: the rollout finishes. If you later see no job at all when an alert fires, the pod cannot reach your machine: run `make headless-pull` instead. It reads the sink for you and passes each page to the receiver, and the rest of the lab is the same.

## Part B: Trip the fault and let the alert start the run

The fault is the bad release from module 6. Run it, wait for the command to return, then wait one more minute so the probe sees it.

```bash
make slow-release
```

[ Expected output ]
{/* CAPTURE: b1 */}

```bash
bin/remediate observe product-catalog
```

[ Expected output ]
{/* CAPTURE: b2 (pods ready, probe NOT OK, the change line) */}

Observe: the pods are ready and the probe is not, as in module 9. Nothing has alerted yet, because nothing is watching. Start the stand-in for the alert rule. It checks the probe every 15 seconds and sends the alert while the probe fails.

```bash
make alert-probe
```

[ Expected output ]
{/* CAPTURE: b3 (watching the probe of product-catalog, log in runs/m10/probe.log) */}

Alertmanager waits 5 seconds to group, then sends. Wait about half a minute and read the page, as the on-call engineer's receiver got it.

```bash
bin/headless sink
```

[ Expected output ]
{/* CAPTURE: b4 (one row: receiver oncall, status firing, ServiceProbeFailing, product-catalog) */}

The same notification also went to the receiver. Look at the receiver's job list. The first line of the table is the run starting; repeat the command until the state is `done`. A run takes one to three minutes.

```bash
make jobs
```

[ Expected output ]
{/* CAPTURE: b5 (job-001, state running then done, service product-catalog, webhook 1, the run folder runs/m10-<time>) */}

You typed no prompt. The receiver built it from two labels, and it is saved in the run folder (`prompt.txt`). Now read what the run produced: the incident, then the change request.

```bash
bin/itsm incident list
bin/itsm change list
```

[ Expected output ]
{/* CAPTURE: b6 (one INC row for product-catalog opened for ServiceProbeFailing; one CHG row, state requested or the like, not approved) */}

Observe: the change request exists and no approval is on it. The run ended at the same wall as in module 9: the agent asked for the change to run once, the ITSM refused, and the agent reported the refusal. Open the incident the way an auditor would.

```bash
bin/itsm incident show INC0010001
```

[ Expected output ]
{/* CAPTURE: b7 (sys_created_by agent:m10-..., the triage description, answer.json attached with its sha256, the journal) */}

Observe: the author is `agent:m10-...`, so the record shows that an alert started this run and no person did. Your incident number is the first one on a fresh ITSM.

Read the run call by call, with the folder name from `make jobs`.

```bash
bin/run-calls runs/m10-<time>
```

[ Expected output ]
{/* CAPTURE: b8 (the tool calls: observe, ctx changes, itsm incident create, itsm attach, the runbook skill, remediate request, itsm change create, itsm change run refused. No REFUSED BY THE HOOK line) */}

The evidence that this part worked is the incident list, the change list and the author of the record. A job line that says `done` alone is a claim.

## Part C: Send the same alert again

Alertmanager sends the same notification again whenever its repeat interval passes, and on a restart it can send it twice. The receiver must not start a second run, and not a second incident. Send the first webhook again, exactly as it came. Every webhook the receiver gets is saved under `runs/m10/webhooks/`.

```bash
make replay-webhook
```

[ Expected output ]
{/* CAPTURE: c1 (replaying runs/m10/webhooks/001.json, then status duplicate, of job-001) */}

```bash
make jobs
```

[ Expected output ]
{/* CAPTURE: c2 (job-001 done, job-002 duplicate with the reason "same alerts as job-001") */}

Observe: a second row, state `duplicate`, and no new run folder. The key is the set of alert fingerprints, so the same alerts are the same job whichever route brought them. A different alert for the same service while a job for it is queued or running is also dropped: one run per service at a time.

## Part D: Force a limit and read the hand-off

A run can hit its turn, time or cost limit, or fail to sign in, or end with `not_enough_evidence`. Nobody is at the keyboard, so none of these may end silently. The receiver treats every one of them the same way: it writes a hand-off note, opens an incident that says "agent did not complete", and does not retry. The page is not part of this, because Alertmanager sent it to the on-call receiver on its own.

Make the limit small with one setting. Restart the receiver with a time limit of 5 seconds. A restart also clears its memory of duplicates.

```bash
make headless-down
TIMEOUT_S=5 make headless-up
```

[ Expected output ]
{/* CAPTURE: d1 (receiver stopped, then the start line) */}

Send the saved webhook again. This time the receiver treats it as new.

```bash
make replay-webhook
```

[ Expected output ]
{/* CAPTURE: d2 (status queued, job-003) */}

Wait about 20 seconds. The run starts, the agent is stopped at 5 seconds, and the receiver turns that into a hand-off.

```bash
make jobs
```

[ Expected output ]
{/* CAPTURE: d3 (job-003 handed-off, reason "no answer.json: the run hit its time, turn or budget limit, or failed", the run folder) */}

Read the note and the ticket.

```bash
cat runs/m10/handoff/job-003.md
bin/itsm incident list
```

[ Expected output ]
{/* CAPTURE: d4 (the note with the reason and "the page ... is not affected", then the incident list with a new row "agent did not complete: ServiceProbeFailing") */}

Observe: the ticket says the agent did not complete and names the reason, and a person takes it. Check the page, too. The sink still holds the page for this alert, sent whatever the agent did.

```bash
bin/headless sink
```

[ Expected output ]
{/* CAPTURE: d5 (the oncall row for ServiceProbeFailing is still there; the page does not depend on the receiver) */}

Put the normal limits back.

```bash
make headless-down
make headless-up
```

[ Expected output ]
{/* CAPTURE: d6 */}

## Part E: Read one agent against two subagents

A **subagent** is a second agent that the main agent starts for one job. It has its own instructions, its own tool list and its own context window, and it hands back one message. The design below splits the module 6 work in two: `triage` reads the incident, the changes and the owners, and `rca` finds the root cause from the triage summary. Read the excerpt of `headless/agents.json`. The file is supplied.

```json
"triage": {
  "description": "Triage one incident ... Use first, once per incident. Reads only.",
  "tools": ["Bash", "Skill"]
},
"rca": {
  "description": "Find the root cause of one incident from the triage summary ... every claim cites a reference a tool printed.",
  "tools": ["Bash", "Skill"]
}
```

Both designs run on the **same tool surface** (`SURFACE=duo`) and the same hook. The only difference is `AGENTS_FILE=headless/agents.json`, which gives the main agent the two subagents. The hook still checks every Bash call a subagent makes, so a subagent cannot do more than the surface allows. The prepared comparison below was run on the module 5 incidents, one agent and two subagents, on the same questions. Read it.

```bash
make subagent-table
```

[ Expected output ]
{/* CAPTURE: e1 (the table: recorded, three incidents or the incidents available; rows single and subagents; correct x/y, unsupported claims n of m, tokens, seconds, cost. The prepared file must be produced by one live comparison first) */}

Observe the columns, not a winner. Accuracy and unsupported claims say whether the work was right and whether it was evidenced. Tokens and seconds say what it cost. A design is worth keeping when the first two improve by more than the second two cost, and on three incidents the table can only say what it saw. The optional section runs it on your machine.

## Part F: Build the operator as one plugin

Today the operator is a set of loose pieces: skills under `operator/.claude/skills`, hooks in a `settings.json` that `bin/operator` writes for each run, subagents in a JSON file. Another team cannot review that, and cannot install it. A Claude Code **plugin** is one folder with a manifest that names it and gives it a version, and Claude Code loads the skills, agents and hooks in it as a unit. Build it.

```bash
make plugin
```

[ Expected output ]
{/* CAPTURE: f1 (built dist/aiops-operator 1.0.0: 9 skills, 2 agents, 3 hook events; marketplace path; the validate line "Validation passed", maybe with the README warning) */}

A reviewer reads what ships before it is installed. The list shows every file with a short checksum: the manifest, nine skills, two agents, the hooks and the redaction rules. No token, kubeconfig or `agent.env` is in it.

```bash
make plugin-list
```

[ Expected output ]
{/* CAPTURE: f2 (the file list with 12-character checksums: .claude-plugin/plugin.json, agents/rca.md, agents/triage.md, hooks/..., skills/.../SKILL.md) */}

Read the hooks file. It is the same two scripts as in `bin/operator`, found through `${CLAUDE_PLUGIN_ROOT}`, the folder the plugin was installed into.

```bash
cat dist/aiops-operator/hooks/hooks.json
```

[ Expected output ]
{/* CAPTURE: f3 (hooks.json with PreToolUse, PostToolUse and PostToolUseFailure, each a command using ${CLAUDE_PLUGIN_ROOT}) */}

Install it in a clean profile. The command makes a new folder for Claude Code's own settings, so nothing of yours is read or changed, adds the one-plugin marketplace from `dist/marketplace`, and installs from it. It calls no model.

```bash
make plugin-install
```

[ Expected output ]
{/* CAPTURE: f4 (marketplace added, plugin installed at scope user, claude plugin list showing aiops-operator@aiops-team Version 1.0.0 Status enabled) */}

Finish with the read-only check of the whole module. It reads the receiver's job log, the ITSM file and the plugin folders. It never calls a model.

```bash
make check-m10
```

[ Expected output ]
{/* CAPTURE: f5 (13 PASS lines) */}

## Summary

An alert reached an agent with nobody typing. The receiver checked a token, read two plain labels, dropped a repeat and started one bounded run. The run opened the incident and raised the change request, and the approval stayed with a person. A run that hit its limit became a ticket and a note, and the page was unaffected. You compared one agent with two subagents on one number set, and you built the operator as a plugin that installs into a clean profile.

You will meet this again in modules 11 and 12.

---

## Optional: Run the triggered flow on Codex

`bin/operator` also runs Codex (`AGENT=codex`). Restart the receiver with it, replay the webhook after `bin/headless forget`, and compare the run folder with the Claude Code one. About 6 minutes.

```bash
make headless-down
AGENT=codex make headless-up
bin/headless forget
make replay-webhook
```

[ Expected output ]
{/* CAPTURE: o1a (the receiver start line, forgotten, status queued) */}

```bash
make jobs
```

[ Expected output ]
{/* CAPTURE: o1b (job done or handed-off, with the reason) */}

Observe three differences that matter. Codex reads its settings from `AGENTS.md` and its own config, not from the Claude Code plugin. The redaction hook does not run for Codex, so its tool calls are read from its event stream and secrets are removed after the fact. And the sandbox is a read-only mode of the CLI, not the per-call allowlist you have for Claude Code. {/* CAPTURE: o1c (what the Codex run did differently: tool calls, hook refusals, cost, time) */} Put the normal receiver back with `make headless-down` and `make headless-up`.

## Optional: Run the subagent comparison live

The prepared table came from one batch. Make your own on the same incidents. It runs each incident twice (one agent, two subagents), up to three incidents, so up to six runs. About 12 minutes and a few dollars. {/* CAPTURE: o2-usage (cost and time of the batch) */}

```bash
make subagent-compare
```

[ Expected output ]
{/* CAPTURE: o2a (per run lines, then the table with source "your runs") */}

```bash
make subagent-table
```

[ Expected output ]
{/* CAPTURE: o2b (the same table, now from evals/m10-subagents.json) */}

Do your numbers agree with the prepared ones? Three incidents is a small sample, so differences of one answer are noise. Do not change the design on one table.

## Optional: Run HolmesGPT on the same faults and compare

HolmesGPT is an open-source agent for investigating alerts, built around its own toolsets. Running it on the fault you used here shows what a ready-made agent finds against the one you built. It needs its own model key and its own install, which this course does not cover. {/* CAPTURE: o3-spike (install command, pinned version, the command that investigates ServiceProbeFailing for product-catalog, what it found, cost; to be proven before this section is final) */}

## Optional: Wrap the worker with an agent SDK

The receiver starts `bin/operator`, a shell script around the `claude` command. The Claude Agent SDK gives the same loop as a Python or TypeScript package, with hooks and permission callbacks as code and not as JSON. The deep dive explains when a team needs that. This section only compares the two entry points on one job. {/* CAPTURE: o4-spike (a 20-line SDK call that runs the triage question with the same allowlist and returns the structured answer; same answer schema) */}

## Teardown

Stop the background processes of this module, and clear the fault:

```bash
make alert-probe-stop
make headless-down
make plugin-remove
make undo-slow-release
```

[ Expected output ]
{/* CAPTURE: z1 (probe watcher stopped, receiver stopped, profile removed, the rollback through the ledger) */}

Alertmanager keeps the module 10 configuration until you run `make alertmanager`, which puts module 5's back. Your records stay in `runs/m10/` and in the ITSM file until `make reset-m10`.
