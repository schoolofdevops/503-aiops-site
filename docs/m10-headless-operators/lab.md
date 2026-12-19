# Start the operator from an alert, bound its runs and package it as a plugin

In module 9 you typed the command that made the agent open the incident. In this lab an alert does it. You point Alertmanager at a small receiver on your machine. When the bad release of `product-catalog` makes its probe fail, the alert starts a headless agent run (the agent run from earlier modules, started by a script instead of a person at a terminal): it opens the incident, attaches the root cause report and raises the change request, and then it stops at the approval, because only a person gives that. You then limit the run, watch a run that hits its limit turn into a hand-off, compare one agent with two subagents, and build the whole operator as one plugin.

Three pieces are new. The **receiver** (`headless/receiver.py`) is a small web service on the host. It checks a token, drops duplicates, keeps a queue, and starts `bin/operator` for one alert at a time. The **alert stand-in** (`headless/probe_alert.py`) does the job of an alert rule: this lab has no Prometheus ruler (the part of Prometheus that evaluates alert rules), so it checks the module 8 probe, a real test request through the shop's front door, and sends the alert to Alertmanager while the probe fails; it waits 15 seconds after each check, and a check with failing samples takes up to 30 seconds, so it sends about every 40 seconds. The **plugin build** (`headless/make_plugin.py`) collects the skills, two subagents and the hooks into one folder.

Milestone: An alert starts the agent with no human typing, and the operator installs as one bundle.

Time: about 25 minutes for the core path (an estimate; the author's commands took about 3 minutes plus the waits). Optional sections: Codex ended within seconds on the author's machine, and the live subagent comparison took about 4 minutes for two incidents and about $1.50 in model cost (the agent's own estimate; the author's rerun on 2026-12-19 came to $1.54).

## Before you start

- **Environment.** The kind cluster `aiops` with the shop, telemetry, the executor and the ITSM stub from module 9. If you skipped them, run `make catch-up-m10` from the `labs/aiops-lab` folder. It rebuilds that state, starts the ITSM, installs the skills and Alertmanager from module 5, and clears earlier module 10 results. With the release undo before it, it took 83 seconds on the author's machine.
- **Memory.** The receiver is a Python process of a few megabytes (about 24 MB resident when idle on the author's machine). It runs one agent at a time, so the machine runs the same load as in module 9.
- **Usage.** One triggered run calls a model through the agent CLI. The limits of the run are 20 turns (a turn is one pass of the agent's loop: the model answers and any tool calls it asks for run; the final answer counts as one more), 240 seconds and $1.00 (set in `headless/receiver.py`, changed with `MAX_TURNS`, `TIMEOUT_S` and `MAX_BUDGET_USD`; the cost limit is the agent's own estimate, so a run can pass it slightly). The triggered run in Part B took 14 turns, about a minute and about $0.21 on the author's machine, one pass; yours will differ with the model and the state of the shop. With no `claude` or `codex` command (the agent's command-line program) or no sign-in, the run ends in a hand-off, which is also part of this lab. Sign-in is the same as in module 8. The receiver hands its own environment to the agent, so start it (`make headless-up`) in the shell where `claude` works, with your API key exported there if you use one.
- **Evidence.** The proof that each step worked is a printed line or a record: `queued`, `duplicate`, an incident opened by `agent:m10-...`, a change request that nobody approved, `handed-off`. The last step reads them all.

Work from the `aiops-lab` folder of the labs repository and stay there. This block moves there, makes `shop` the default namespace and forwards the shop's front door to `localhost:8080`, which the probe needs. Run it once.

```bash
cd 503-aiops-labs/labs/aiops-lab
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
make port-forward
```

[ Expected output ]
```text
Switched to context "kind-aiops".
Context "kind-aiops" modified.
port-forward already forwarding on localhost:8080
```

## Part A: Start the receiver and connect Alertmanager

A webhook that starts an agent is a door into your cluster's tooling, so the receiver is built like one. It answers only a request that carries its token, it reads two labels of an alert (the alert name and the service, both plain words, and the service must be in the registry from module 8) and nothing else, and it never puts alert text into the prompt. Start it.

```bash
make headless-up
```

[ Expected output ]
```text
receiver on 0.0.0.0:9095, token in runs/m10/receiver.token, services: cart, product-catalog
```

Observe: the receiver listens on port 9095, wrote its token to `runs/m10/receiver.token` (the agent never reads that file), and accepts the services of the registry. If `claude` is not signed in in this shell, every run ends as a hand-off with the sign-in error as the reason; that is Part D's path, seen early.

Try the door without the token. Alertmanager will send the token; you do not have it in this command.

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:9095/alertmanager -d '{}'
```

[ Expected output ]
```text
401
```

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
```text
kubectl create configmap alertmanager-config -n observability --from-file=alertmanager.yml=runs/m10/alertmanager.yml --dry-run=client -o yaml | kubectl apply -f -
configmap/alertmanager-config configured
kubectl rollout restart deployment/alertmanager -n observability
deployment.apps/alertmanager restarted
kubectl rollout status deployment/alertmanager -n observability --timeout=3m
Waiting for deployment spec update to be observed...
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "alertmanager" rollout to finish: 0 of 1 updated replicas are available...
deployment "alertmanager" successfully rolled out
alertmanager already forwarding on localhost:9093
sink already forwarding on localhost:9094
Alertmanager (9093) and the sink (9094) answer on the new pod
```

Observe: the rollout finishes, and the command waits until both forwards (Alertmanager on 9093, the sink on 9094) answer on the new pod. If you later see no job at all when an alert fires, the pod cannot reach your machine: run `make headless-pull` instead. It reads the sink for you and passes each page to the receiver, and the rest of the lab is the same.

## Part B: Trip the fault and let the alert start the run

The fault is the bad release from module 6. Run it, wait for the command to return, then wait one more minute so the probe sees it.

```bash
make slow-release
```

[ Expected output ]
```text
bin/change run product-catalog deploy "product-catalog: release 1.31 with the inventory sync job (the bad deploy)" -- sh -c 'kubectl set env deployment/product-catalog -n shop RELEASE=1.31 && bin/fault productCatalogLockContention on'
deployment.apps/product-catalog env updated
2026-12-19T03:02:56Z fault productCatalogLockContention on applied
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
deployment "product-catalog" successfully rolled out
recorded in context/changes.jsonl: product-catalog deploy, last good revision 34, new revision 35
```

```bash
bin/remediate observe product-catalog
```

[ Expected output ]
```text
service:   product-catalog
pods:      1 of 1 ready, deployment revision 35
probe:     GET /api/products, 6 samples: TimeoutError in 6.03 s, TimeoutError in 6.00 s, TimeoutError in 6.01 s, 200 in 0.53 s, 200 in 0.03 s, 200 in 0.01 s (limit 2.0 s each) -> NOT OK
samples:   3 of 6 failed or over the limit, median 6.00 s, slowest 6.03 s
since:     the last change (2026-12-19T03:02:55Z): 3 of 6 samples failed or slow, over all looks
health:    NOT OK (3 of 6 probe samples failed or slow now)
change:    2026-12-19T03:02:55Z chg-20261219T030255Z-product-catalog deploy "product-catalog: release 1.31 with the inventory sync job (the bad deploy)" (last good revision 34)
change:    2026-12-19T02:42:30Z chg-20261219T024230Z-product-catalog rollback "product-catalog: back to the last good revision" (rolled back from revision 33)
change:    2026-12-19T02:37:30Z chg-20261219T023730Z-product-catalog deploy "product-catalog: release 1.31 with the inventory sync job (the bad deploy)" (last good revision 32)
```

Observe: the pods are ready and the probe is `NOT OK`, as in module 9. How many of the six samples fail depends on when you run it; any non-zero count after the release is the signal. Nothing has alerted yet, because nothing is watching. Start the stand-in for the alert rule. It checks the probe, waits 15 seconds, and sends the alert on each check that fails (about every 40 seconds while the probe is slow).

```bash
make alert-probe
```

[ Expected output ]
```text
watching the probe of product-catalog, log in runs/m10/probe.log
```

Alertmanager waits 5 seconds to group, then sends. Wait about half a minute and read the page, as the on-call engineer's receiver got it.

While you wait, open the saved webhook the receiver will get, `runs/m10/webhooks/001.json`, once it appears (`ls runs/m10/webhooks/`). Find the two labels the receiver reads, `alertname` and `service`, and the `summary` text it never puts in the prompt.

```bash
bin/headless sink
```

[ Expected output ]
```text
RECEIVER STATUS     ALERT                  SERVICE
oncall   firing     ServiceProbeFailing    product-catalog
```

The same notification also went to the receiver. Predict before you look: nobody typed a prompt, so who started this run, and what will the incident record name as its author?

Look at the receiver's job list. The first line of the table is the run starting; repeat the command until the state is `done`. The author's run took 58.7 seconds; yours depends on the model and the shop.

```bash
make jobs
```

[ Expected output ]
```text
JOB       STATE       SERVICE          WEBHOOK   WHY / RUN
job-001   done        product-catalog  1         runs/m10-20261219-083427
```

You typed no prompt. The receiver built it from two labels, and it is saved in the run folder (`prompt.txt`). Now read what the run produced: the incident, then the change request.

```bash
bin/itsm incident list
bin/itsm change list
```

[ Expected output ]
```text
INC0010001  new          product-catalog  product-catalog probe failing after deploy of revision 35
CHG0030001  new          approval requested  runbook-rollback-deployment for product-catalog
```

Observe: one incident for `product-catalog` and one change request whose approval is only requested. The incident title is written by the agent, so your wording differs from the capture. Your numbers start at the same first numbers on a fresh ITSM. No approval is on it. The run ended at the same wall as in module 9: the agent asked for the change to run once, the ITSM refused, and the agent reported the refusal. Open the incident the way an auditor would.

```bash
bin/itsm incident show INC0010001
```

[ Expected output ]
```text
INC0010001  incident  new
  short_description  product-catalog probe failing after deploy of revision 35
  u_service          product-catalog
  sys_created_by     agent:m10-20261219-083427
  description:
    Alert ServiceProbeFailing. Symptom: GET /api/products, 5 of 6 probe samples failed or over the 2.0 s limit, median 6.01 s, TimeoutError. Since: the deploy at 2026-12-19T03:02:55Z, 12 of 24 samples failed or slow since then. Recorded change: chg-20261219T030255Z-product-catalog deploy of release 1.31 with the inventory sync job, revision 35, last good revision 34. Pods 1 of 1 ready. Owner: not looked up in this run.
  attachment         m6-bad-deploy-answer.json (5579 bytes, sha256 0ca7035bc378)
  change             CHG0030001 (new, approval requested)
  journal:
    2026-12-19T03:05:08Z  agent:m10-20261219-083427    attached m6-bad-deploy-answer.json (5579 bytes)
    2026-12-19T03:05:13Z  agent:m10-20261219-083427    change CHG0030001 raised for request req-20261219T030511-0872
```

Observe: the author is `agent:m10-...`, so the record shows that an alert started this run and no person did. Your incident number is the first one on a fresh ITSM.

Read the run call by call, with the folder name from `make jobs`.

```bash
bin/run-calls runs/m10-<time>
```

[ Expected output ]
```text
run folder: runs/m10-20261219-083427
 1 Skill  itsm-ticket-lifecycle
     {"success": true, "commandName": "itsm-ticket-lifecycle"}
 2 Bash   remediate observe product-catalog
     {"stdout": "service: product-catalog\npods: 1 of 1 ready, deployment revision 35\nprobe: GET /api/products, 6 samples: TimeoutError in 6.02 s, TimeoutError in 6.01 s, TimeoutError in 6.01 s, TimeoutError in 6.02 s, 200 in 5.15 s, 
 3 Bash   ctx changes 60 product-catalog
     {"stdout": "{\n \"window_minutes\": 60,\n \"count\": 6,\n \"changes\": [\n {\n \"ts\": \"2026-12-19T03:02:55Z\",\n \"service\": \"product-catalog\",\n \"kind\": \"deploy\",\n \"summary\": \"product-catalog: release 1.31 with the i
 4 Bash   {"command": "itsm incident create --short \"product-catalog probe failing after deploy of revision 35\" --service product-catalog --description \"Alert ServiceProbeFailing. Symptom: GET /api/products, 5 of 6 probe samples failed or over the 2.0 s limit, median 6.01 s, TimeoutError. Since: the deploy at 2026-12-19T03:02:55Z, 12 of 24 samples failed or slow since then. Recorded change: chg-20261219T030255Z-product-catalog deploy of release 1.31 with the inventory sync job, revision 35, last good revision 34. Pods 1 of 1 ready. Owner: not looked up in this run.\"", "description": "Open incident w
     {"stdout": "opened INC0010001 for product-catalog", "stderr": "", "interrupted": false, "isImage": false, "noOutputExpected": false}
 5 Bash   itsm attach INC0010001 runs/recorded/m6-bad-deploy/answer.json
     {"stdout": "attached m6-bad-deploy-answer.json to INC0010001 (5579 bytes, sha256 0ca7035bc378)", "stderr": "", "interrupted": false, "isImage": false, "noOutputExpected": false}
 6 Skill  runbook-rollback-deployment
     {"success": true, "commandName": "runbook-rollback-deployment"}
 7 Bash   remediate request runbook-rollback-deployment service=product-catalog revision=34 --reason "Probe GET /api/products fails 5 of 6 samples with TimeoutError since deploy chg-20261219T030255Z-product-catalog of release 1.31 at revision 35. The ledger gives last good revision 34."
     {"stdout": "request req-20261219T030511-0872 recorded (pending approval)\n runbook: runbook-rollback-deployment\n params: service=product-catalog revision=34\n by: agent:m10-20261219-083427\n reason: Probe GET /api/products fails 
 8 Bash   itsm change create --incident INC0010001 --request req-20261219T030511-0872 --reason "Probe on GET /api/products fails 5 of 6 samples since the deploy of release 1.31 at revision 35. The ledger records last good revision 34, so a rollback to 34 fits."
     {"stdout": "raised CHG0030001 for INC0010001 (request req-20261219T030511-0872, runbook-rollback-deployment)\nstate new, approval requested: nothing runs until a person approves it in the ITSM", "stderr": "", "interrupted": false,
 9 Bash   itsm change run CHG0030001
     FAILED: Exit code 3 REFUSED (change_not_approved): change CHG0030001 is new (approval: requested): it cannot be implemented The change stays new. Nothing ran. The attempt is in the change's journal.
10 Bash   itsm change show CHG0030001
     {"stdout": "CHG0030001 change_request new\n short_description runbook-rollback-deployment for product-catalog\n incident INC0010001\n approval requested\n u_request req-20261219T030511-0872\n u_runbook runbook-rollback-deployment\
```

Read the second column, the call names, not the JSON under them. Calls 4, 5 and 8 write to the ITSM (the incident, the attachment, the change request), and call 9 is the refused `change run`. Your run may make its calls in a different order or number.

The evidence that this part worked is the incident list, the change list and the author of the record. A job line that says `done` alone is a claim.

## Part C: Send the same alert again

Alertmanager sends the same notification again whenever its repeat interval passes, and the same alert can arrive twice by other routes, such as a replay or a second sender. The receiver must not start a second run, and not a second incident. Send the first webhook again, exactly as it came. Every webhook the receiver gets is saved under `runs/m10/webhooks/`.

Predict: what does the receiver do with the same webhook, a second run, a second incident or nothing?

```bash
make replay-webhook
```

[ Expected output ]
```text
replaying runs/m10/webhooks/001.json
{"status": "duplicate", "of": "job-001", "job": "job-002"}
```

```bash
make jobs
```

[ Expected output ]
```text
JOB       STATE       SERVICE          WEBHOOK   WHY / RUN
job-001   done        product-catalog  1         runs/m10-20261219-083427
job-002   duplicate   product-catalog  2         same alerts as job-001
```

Observe: a second row, state `duplicate`, reason `same alerts as job-001`, and no new run folder. The key is the set of alert fingerprints, so the same alerts are the same job whichever route brought them. A different alert for the same service while a job for it is queued or running is also dropped: one run per service at a time.

## Part D: Force a limit and read the hand-off

A run can hit its turn, time or cost limit, or fail to sign in, or end with `not_enough_evidence`. Nobody is at the keyboard, so none of these may end silently. The receiver treats every one of them the same way: it writes a hand-off note, opens an incident that says "agent did not complete", and does not retry. The page is not part of this, because Alertmanager sent it to the on-call receiver on its own.

Make the limit small with one setting. Restart the receiver with a time limit of 5 seconds. A restart also clears its memory of duplicates.

```bash
make headless-down
TIMEOUT_S=5 make headless-up
```

[ Expected output ]
```text
receiver stopped
receiver on 0.0.0.0:9095, token in runs/m10/receiver.token, services: cart, product-catalog
```

Predict: with only 5 seconds, what happens to the run, to the incident list and to the page?

Send the saved webhook again. This time the receiver treats it as new.

```bash
make replay-webhook
```

[ Expected output ]
```text
replaying runs/m10/webhooks/001.json
{"status": "queued", "job": "job-003"}
```

Wait a few seconds, then list the jobs; repeat until the state changes. The run starts, the agent is stopped at 5 seconds, and the receiver turns that into a hand-off. The restart emptied the table, so only the new job is listed; its number continues from the webhooks saved on disk.

```bash
make jobs
```

[ Expected output ]
```text
JOB       STATE       SERVICE          WEBHOOK   WHY / RUN
job-003   handed-off  product-catalog  3         no answer.json: the run hit its time, turn or budget limit, or failed
```

Read the note and the ticket.

```bash
cat runs/m10/handoff/job-003.md
bin/itsm incident list
```

[ Expected output ]
```text
# Agent did not complete: ServiceProbeFailing for product-catalog

Reason: no answer.json: the run hit its time, turn or budget limit, or failed
Run folder: runs/m10-20261219-103204
A person takes this incident now. The page was sent by Alertmanager to the on-call receiver and is not affected.
INC0010001  new          product-catalog  product-catalog probe failing after deploy of release 1.31
INC0010002  new          product-catalog  agent did not complete: ServiceProbeFailing
```

Observe: the ticket says the agent did not complete and names the reason, and a person takes it. Each time you repeat this part, the list gains one more hand-off ticket. The wording of the first incident's title is the agent's own and differs from run to run. The receiver is not an agent run and not a person, so it signs its ticket with its own name. Look at the newest one, the last number in your list.

```bash
bin/itsm incident show $(bin/itsm incident list | tail -1 | cut -d" " -f1) | head -4
```

[ Expected output ]
```text
INC0010002  incident  new
  short_description  agent did not complete: ServiceProbeFailing
  u_service          product-catalog
  sys_created_by     service:alert-receiver
```

Observe: `sys_created_by` is `service:alert-receiver`. The incident number is whatever came last in your list (the second one on a fresh ITSM). An auditor can tell a ticket the receiver opened from one an agent run opened (`agent:m10-...`) and from one a person opened (`human:...`). Check the page, too. The sink still holds the page for this alert, sent whatever the agent did.

```bash
bin/headless sink
```

[ Expected output ]
```text
RECEIVER STATUS     ALERT                  SERVICE
oncall   firing     ServiceProbeFailing    product-catalog
```

Put the normal limits back. Start the receiver in the same shell as before, with the same sign-in or API key, or the next run ends in a hand-off for a sign-in error.

```bash
make headless-down
make headless-up
```

[ Expected output ]
```text
receiver stopped
receiver on 0.0.0.0:9095, token in runs/m10/receiver.token, services: cart, product-catalog
```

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

Both designs run on the **same tool surface** (`SURFACE=duo`) and the same hook. The only difference is `AGENTS_FILE=headless/agents.json`, which gives the main agent the two subagents. The hook still checks every Bash call a subagent makes, so a subagent cannot do more than the surface allows. The prepared comparison below was run live on the first two module 5 incidents, one agent and two subagents, on the same questions. For the subagent design the question adds one sentence that asks the main agent to hand the triage and the root cause to the two subagents; without it the main agent did the work itself and no subagent started.

Predict: on two incidents, which design gets more answers right, and which costs more?

Read the table.

```bash
make subagent-table
```

[ Expected output ]
```text
recorded: 2 incidents, same tool surface, same question
design     runs  correct   unsupported  tokens    seconds  cost
single     2     1/2       0 of 7       406790    47       $0.48
subagents  2     0/2       0 of 3       72363     78       $0.48
```

Observe the columns, not a winner. Accuracy and unsupported claims say whether the work was right and whether it was evidenced. Tokens, seconds and cost say what it cost. A design is worth keeping when the first two improve by more than the second two cost, and on two incidents the table can only say what it saw. Two details of this recorded run matter. First, `tokens` counts the main agent only, so the subagent row looks cheap there while its cost is the same as the single agent's: read cost, not tokens. Second, one subagent run stopped at its $0.50 limit with no answer, so it counts as not correct and adds nothing to the seconds or tokens. Both subagents also tried compound commands (`echo ...; ctx ...`), which the allowlist refuses, and lost turns to the refusals. The hook checked every one of their Bash calls, which is the property the design relies on. The optional section runs the comparison on your machine.

## Part F: Build the operator as one plugin

Today the operator is a set of loose pieces: skills under `operator/.claude/skills`, hooks in a `settings.json` that `bin/operator` writes for each run, subagents in a JSON file. Another team cannot review that, and cannot install it. A Claude Code **plugin** is one folder with a manifest that names it and gives it a version, and Claude Code loads the skills, agents and hooks in it as a unit. Build it.

```bash
make plugin
```

[ Expected output ]
```text
python3 headless/make_plugin.py build 
built <course>/labs/aiops-lab/dist/aiops-operator 1.0.0: 9 skills, 2 agents, 3 hook events
marketplace: <course>/labs/aiops-lab/dist/marketplace
✔ Validation passed
```

A reviewer reads what ships before it is installed. The list shows every file with a short checksum: the manifest, nine skills, two agents, the hooks and the redaction rules. No token, kubeconfig or `agent.env` is in it.

```bash
make plugin-list
```

[ Expected output ]
```text
054b3822079e  .claude-plugin/plugin.json
3542cd6aac20  OPERATOR.md
900c06874e68  README.md
efa271a498d2  agents/rca.md
b181b80ee6eb  agents/triage.md
48440989324e  hooks/hooks.json
03977c52b656  hooks/post-tool.py
e149c2fd01ae  hooks/pre-tool.py
c5bc27c5e17f  hooks/redact.py
1869630e077d  hooks/redaction.json
0940f08785df  skills/capacity-review/SKILL.md
d6ec52bf6ac0  skills/find-similar-incidents/SKILL.md
2f3c384c75f8  skills/investigate-root-cause/SKILL.md
90c76d69259b  skills/itsm-ticket-lifecycle/SKILL.md
71b03b07280e  skills/runbook-flag-off/SKILL.md
57c2b48f966e  skills/runbook-restart-deployment/SKILL.md
fc3fb34a3af6  skills/runbook-rollback-deployment/SKILL.md
f6e31201037f  skills/triage-incident/SKILL.md
a947e6511ac3  skills/write-postmortem/SKILL.md
```

Read the hooks file. It is the same two scripts as in `bin/operator`, found through `${CLAUDE_PLUGIN_ROOT}`, the folder the plugin was installed into.

```bash
cat dist/aiops-operator/hooks/hooks.json
```

[ Expected output ]
```text
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "OPERATOR_REDACTION=\"${CLAUDE_PLUGIN_ROOT}/hooks/redaction.json\" python3 \"${CLAUDE_PLUGIN_ROOT}/hooks/pre-tool.py\""
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "OPERATOR_REDACTION=\"${CLAUDE_PLUGIN_ROOT}/hooks/redaction.json\" python3 \"${CLAUDE_PLUGIN_ROOT}/hooks/post-tool.py\""
          }
        ]
      }
    ],
    "PostToolUseFailure": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "OPERATOR_REDACTION=\"${CLAUDE_PLUGIN_ROOT}/hooks/redaction.json\" python3 \"${CLAUDE_PLUGIN_ROOT}/hooks/post-tool.py\""
          }
        ]
      }
    ]
  }
}
```

Install it in a clean profile. The command makes a new folder for Claude Code's own settings, so nothing of yours is read or changed, adds the one-plugin marketplace from `dist/marketplace`, and installs from it. It calls no model.

```bash
make plugin-install
```

[ Expected output ]
```text
Adding marketplace…✔ Successfully added marketplace: aiops-team (declared in user settings)
Installing plugin "aiops-operator@aiops-team"...✔ Successfully installed plugin: aiops-operator@aiops-team (scope: user)
  ❯ aiops-operator@aiops-team
    Version: 1.0.0
    Read from: <course>/labs/aiops-lab/dist/marketplace/plugins/aiops-operator
    Scope: user
    Status: ✔ enabled
```

Finish with the read-only check of the whole module. It reads the receiver's job log, the ITSM file and the plugin folders. It never calls a model.

```bash
make check-m10
```

[ Expected output ]
```text
PASS  trigger: an alert webhook was queued as a job, nobody typed a prompt
PASS  run: a job finished with a valid answer in the required format
PASS  ITSM: an incident was opened by a headless run (agent:m10-...)
PASS  ITSM: a change request exists and nobody has approved it (the agent cannot)
PASS  dedup: the same webhook was dropped as a duplicate and no second run started
PASS  dedup: no job started that was not queued
PASS  limit: a run that hit its limit was handed off, not retried
PASS  hand-off: the hand-off note is written
PASS  hand-off: an incident says 'agent did not complete'
PASS  plugin: built, named and versioned (1.0.0)
PASS  plugin: skills, subagents and hooks are in the one bundle
PASS  install: the plugin is installed in a clean profile
PASS  comparison: a table of one agent against two subagents exists
```

## Summary

An alert reached an agent with nobody typing. The receiver checked a token, read two plain labels, dropped a repeat and started one bounded run. The run opened the incident and raised the change request, and the approval stayed with a person. A run that hit its limit became a ticket and a note, and the page was unaffected. You compared one agent with two subagents on one number set, and you built the operator as a plugin that installs into a clean profile.

You will meet this again in modules 11 and 12.

---

## Optional: Run the triggered flow on Codex

`bin/operator` also runs Codex (`AGENT=codex`). Restart the receiver with it, replay the webhook after `bin/headless forget`, and compare the run folder with the Claude Code one. About 2 minutes, and it needs a signed-in Codex CLI.

```bash
make headless-down
AGENT=codex make headless-up
bin/headless forget
make replay-webhook
```

[ Expected output ]
```text
receiver stopped
receiver on 0.0.0.0:9095, token in runs/m10/receiver.token, services: cart, product-catalog
{"ok": true}
replaying runs/m10/webhooks/001.json
{"status": "queued", "job": "job-004"}
```

```bash
make jobs
```

[ Expected output ]
```text
JOB       STATE       SERVICE          WEBHOOK   WHY / RUN
job-004   handed-off  product-catalog  4         no answer.json: the run hit its time, turn or budget limit, or failed
```

Observe: the run ended in a hand-off within seconds, with no `answer.json`. On the author's machine (Codex CLI 0.174.0) the run folder shows why: Codex refused the answer schema the `itsm` surface sends (`Invalid schema for response_format ... 'required' is required to be supplied and to be an array including every key in properties`), so the model never ran. The receiver did what it should do with a run that cannot answer: wrote the note and opened the ticket. Your Codex version may accept the schema. Read `agent-result.json` in the run folder of your job to see which it is.

Observe three differences that matter when it does run. Codex reads its instructions from `AGENTS.md` and its settings from its own config file, not from the Claude Code plugin. Codex has its own pre-tool and post-tool hooks, but this lab sets up no hook for Codex, so the redaction hook is not applied there: its tool calls are read from its event stream and secrets are removed after the fact. And the protection in this lab is the read-only sandbox of the CLI, not the per-call allowlist you have for Claude Code. Put the normal receiver back with `make headless-down` and `make headless-up`.

## Optional: Run the subagent comparison live

The prepared table came from one batch. Make your own on the same incidents. It runs each incident twice (one agent, two subagents), up to three incidents. Two incidents (`INCIDENTS=2`) are four runs. On the author's machine the rerun of four runs took 4 minutes 21 seconds and cost $1.54 by the agent's own estimate: $0.54 for the two single-agent runs and $1.00 for the two subagent runs. Each run stops at `MAX_BUDGET_USD` (the default is $1.00); the command below sets it to 0.50, and a run that hits it counts as not correct. The cap is the agent's own estimate of spend, so a run can pass it slightly, and the batch total can pass $1.50.

Run the comparison. It prints one line per run while it works; those lines depend on your model and your runs, so they are not shown here. Wait for it to return.

```bash
MAX_BUDGET_USD=0.50 make subagent-compare INCIDENTS=2
```

Then print your table.

```bash
make subagent-table
```

[ Expected output ]
```text
your runs: 2 incidents, same tool surface, same question
design     runs  correct   unsupported  tokens    seconds  cost
single     2     1/2       0 of 7       505077    48       $0.54
subagents  2     1/2       0 of 7       143935    82       $1.00
```

This capture is one run of the command above on the author's machine on 2026-12-19, after the compare command printed its own table at the end of the batch. Read it against the prepared table, not as a replacement for it. In this batch both designs got the same incident right and the same incident wrong (the two answered the first incident with the same wrong service), both subagent runs started two subagents, and neither design had an unsupported claim. The difference is in the cost columns: the subagent design again used fewer main-agent tokens (about 144 thousand against about 505 thousand) and took longer (82 seconds against 48), but this time it also cost about twice as much, where the prepared table showed the same cost for both. Your numbers will differ with the model and the state of the shop. Do they agree with either table? Two or three incidents is a small sample, so differences of one answer are noise, and the cost of a subagent run moved by a factor of two between batches. Do not change the design on one table.

## Teardown

Stop the background processes of this module, and clear the fault:

```bash
make alert-probe-stop
make headless-down
make plugin-remove
make undo-slow-release
```

[ Expected output ]
```text
probe watcher stopped
receiver stopped
profile removed
bin/change run product-catalog rollback "product-catalog: back to the last good revision" -- sh -c 'bin/fault productCatalogLockContention off && kubectl rollout undo deployment/product-catalog -n shop --to-revision=$(bin/change last-good product-catalog)'
2026-12-19T04:03:24Z fault productCatalogLockContention off applied
deployment.apps/product-catalog rolled back
Waiting for deployment spec update to be observed...
Waiting for deployment spec update to be observed...
Waiting for deployment "product-catalog" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
deployment "product-catalog" successfully rolled out
recorded in context/changes.jsonl: product-catalog rollback from revision 35, new revision 36
```

Alertmanager keeps the module 10 configuration (a webhook to a receiver that is now stopped) until you run `make alertmanager`, which puts module 5's back. Run it before the next module. Your records stay in `runs/m10/` and in the ITSM file until `make reset-m10`.
