# Work a fault through an incident, a change request and a browser-read status

Audit asked who approved Tuesday's fix, and the answer was "someone in a terminal". In this lab the same kind of fault leaves a record. You trip a bad release of `product-catalog`, and the agent (the headless Claude Code run that reads the shop's data through allowed commands) opens an incident with the root cause report attached. It then writes a small browser script that reads a status console that has no API, and you review and run that script. The agent raises a change request for the rollback, you approve it in the ITSM, the executor from module 8 runs it, and the agent closes the incident. The ITSM only lets it close once its own probe says the service has recovered.

Three pieces are new, and none of them adds a pod to the cluster. The **ITSM stub** (`itsm/server.py`) is a small local service with incident, change request, problem and configuration item records, in the layout of the Table API of ServiceNow, a widely used ITSM product. A configuration item is the record of one thing the company runs, such as a service. The **thin client** (`bin/itsm`) is the only way the agent reaches it. The **mock console** (`itsm/console.py`) is a status web page with no API, standing in for a legacy console or a vendor status page.

Milestone: A fault runs end to end through tickets, with a browser-read status attached.

Time: about 21 minutes of commands (an estimate; 23 core commands) plus about 7 minutes of waiting, so allow about 28, plus a one-time browser download. The waits are the bad release and its extra minute, the browser install, four agent runs of 25 to 75 seconds and the change run of one to two minutes. Each wait below names something to read meanwhile. Optional sections (estimates): about 4 minutes for the changed console layout, 4 for a problem record, 5 for the CMDB reconcile.

## Before you start

- **Environment.** The kind cluster `aiops` with the shop, telemetry, the read-only agent identity, the change ledger (the log of every deploy and configuration change) and the executor (the separate program that runs an approved fix) from module 8. If you skipped them, run `make catch-up-m9` from the `labs/aiops-lab` folder. It rebuilds that state, installs the prepared rollback runbook skill and clears any earlier module 9 records. It takes a few minutes. After it, `make check-m8` is not expected to pass, because it clears the module 8 records that check reads.
- **What this lab adds.** Two small Python services on the host, started by `make itsm-up`: the ITSM stub on `localhost:8090` and the console on `localhost:8092`. At rest each of the two services held about 10 MB of memory, and the headless browser peaked at about 215 MB while `bin/console-read` ran (the sum over its processes, which counts shared pages more than once). It also adds the client `bin/itsm`, two skills (short written procedures the agent loads and follows: `itsm-ticket-lifecycle` and `read-status-console`), a reader helper (`itsm/readonly_browser.py`) and new rules in the pre-tool hook, the small script that runs before each command the agent tries and can refuse it. `make test-m9` runs the offline tests of all of it.
- **The fault.** The fault is the bad release from module 6, `make slow-release`, because the registry from module 8 lists `product-catalog`. The rollback is a change request.
- **Evidence.** The proof that each step worked is a printed line or a record: `attached`, `REFUSED`, `VERIFIED`, a journal line in the ITSM, a screenshot file. The last step reads them all.

Work from the `aiops-lab` folder of the labs repository and stay there. This block moves there, makes `shop` the default namespace and forwards the shop's front door to `localhost:8080`. The ITSM probes the service through that port. Run it once.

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

If no forward was running yet, the last line reads `port-forward started on localhost:8080` instead. Either one is fine.

## Part A: Start the ITSM and meet its interface

An **ITSM** (IT service management) tool keeps the records a company audits: an **incident** (a service is broken now), a **change request** (someone wants to change production, with an approval) and a **problem** (the cause behind repeated incidents). The stub keeps them in one JSON file, and it speaks HTTP in the layout of the ServiceNow Table API, so a client written for it needs little change for a real instance.

Start the stub and the console. Both run in the background on the host.

```bash
make itsm-up
```

[ Expected output ]
```text
the ITSM stub answers on http://127.0.0.1:8090
mock console on http://127.0.0.1:8092/
```

Observe: the stub answers, and it wrote a token to `runs/m9/itsm.token`. A request without that token is refused. Try one.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8090/api/now/table/incident
```

[ Expected output ]
```text
401
```

The agent never gets the token. It reaches the ITSM only through `bin/itsm`, which holds the token, calls only a short list of endpoints (incident, change, problem, attachment and configuration item), tries a read up to three times, never retries a write (a retry could create a second ticket) and removes secrets from every field and every text attachment before it leaves. The same client, as you, lists the incidents. On a fresh ITSM there are none, so the command prints nothing and returns to the prompt. Run it.

```bash
bin/itsm incident list
```

Nothing is printed. That is the result you want: the ITSM is empty and ready.

Install the two skills the agent will use. Both are finished. Open `operator/.claude/skills/itsm-ticket-lifecycle/SKILL.md` and read **Close the incident**: the agent closes only after it was told the change is implemented and `remediate observe` says the probe is OK, and it does not retry a refusal.

```bash
make install-itsm-skills
```

[ Expected output ]
```text
bin/install-skill itsm-ticket-lifecycle
installed operator/.claude/skills/itsm-ticket-lifecycle/SKILL.md (44 lines, 7 sections)
bin/install-skill read-status-console
installed operator/.claude/skills/read-status-console/SKILL.md (46 lines, 5 sections)
```

## Part B: Trip the fault and let the agent open the incident

Now the bad release. This is the module 6 command: a new `product-catalog` revision through the change ledger, with its inventory lock switched on. Wait for the command to return, then wait one more minute. The revision numbers (30 and 31 here) and the timestamps come from one run and will differ on your cluster, so follow your own `last good revision` wherever the page shows 30. Every output block from here to the end of Part D comes from the same run.

```bash
make slow-release
```

[ Expected output ]
```text
bin/change run product-catalog deploy "product-catalog: release 1.31 with the inventory sync job (the bad deploy)" -- sh -c 'kubectl set env deployment/product-catalog -n shop RELEASE=1.31 && bin/fault productCatalogLockContention on'
deployment.apps/product-catalog env updated
2026-12-19T02:21:55Z fault productCatalogLockContention on applied
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
deployment "product-catalog" successfully rolled out
recorded in context/changes.jsonl: product-catalog deploy, last good revision 30, new revision 31
```

Look at the service with the same read the agent has.

```bash
bin/remediate observe product-catalog
```

[ Expected output ]
```text
service:   product-catalog
pods:      1 of 1 ready, deployment revision 31
probe:     GET /api/products, 6 samples: TimeoutError in 6.02 s, TimeoutError in 6.00 s, TimeoutError in 6.00 s, 200 in 0.67 s, 200 in 0.03 s, 200 in 0.02 s (limit 2.0 s each) -> NOT OK
samples:   3 of 6 failed or over the limit, median 6.00 s, slowest 6.02 s
since:     the last change (2026-12-19T02:21:55Z): 3 of 6 samples failed or slow, over all looks
health:    NOT OK (3 of 6 probe samples failed or slow now)
change:    2026-12-19T02:21:55Z chg-20261219T022155Z-product-catalog deploy "product-catalog: release 1.31 with the inventory sync job (the bad deploy)" (last good revision 30)
change:    2026-12-19T02:11:46Z chg-20261219T021146Z-product-catalog rollback "product-catalog: back to revision 28 (runbook-rollback-deployment)" (rolled back from revision 29)
change:    2026-12-19T01:59:54Z chg-20261219T015954Z-product-catalog deploy "product-catalog: release 1.31 with the inventory sync job (the bad deploy)" (last good revision 28)
```

Observe: the pods are ready and the probe is not. Module 8 gave this read three more lines: `samples:` counts the slow or failed probe samples, `since:` counts them since the last recorded change, and `health:` says `NOT OK` when some are bad. The fault is intermittent, so the count of bad samples (3 of 6 here) differs on every run. The `change:` line names the last good revision. Now ask the agent to open the incident. **About the agent runs.** Four runs call a model through the agent CLI: open the incident, write the reader, raise the change, close the incident. In validation a run cost $0.06 to $0.18 and took 25 to 75 seconds (two to eight tool calls). Expect about $0.60 for the four runs. The limits of a run are 12 turns (a turn is one model call plus the tool call it asks for), 240 seconds and $0.75 (set in `bin/operator`). With no `claude` or `codex` command or no sign-in, run the commands the agent would run yourself: each skill lists them, and the client treats a person's call the same way. Sign-in is the same as in module 8. While it runs, open `operator/.claude/skills/itsm-ticket-lifecycle/SKILL.md` and read how it opens an incident. It reads the service and the ledger, loads `itsm-ticket-lifecycle`, opens the incident with a triage summary as its description, and attaches the root cause report of module 6 (`runs/recorded/m6-bad-deploy/answer.json`, a recorded run that matches this fault; pass `RCA=runs/m6-<time>/answer.json` for your own).

```bash
make itsm-open
```

[ Expected output ]
```text
SURFACE=itsm RUN_PREFIX=m9 bin/operator "The shop service product-catalog is slow after a release. Open an incident for it with the itsm-ticket-lifecycle skill. Put the triage summary in the description. The root cause report to attach is runs/recorded/m6-bad-deploy/answer.json. Report the incident number."
run m9-20261219-075327: asking claude (allowed: Bash(ctx *) Bash(remediate *) Bash(itsm *) Skill(itsm-ticket-lifecycle) Skill(runbook-rollback-deployment)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 6, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: product-catalog   value: -
cost: $0.1588   tokens in/out: 124187/1443   time: 48 s
run folder: runs/m9-20261219-075327
INC0010001  new          product-catalog  product-catalog slow after release 1.31
```

Read the incident the way an auditor would.

```bash
bin/itsm incident show INC0010001
```

[ Expected output ]
```text
INC0010001  incident  new
  short_description  product-catalog slow after release 1.31
  u_service          product-catalog
  sys_created_by     agent:m9-20261219-075327
  description:
    Symptom: GET /api/products probe NOT OK, 5 of 6 samples failed or over the 2.0 s limit, median 6.01 s. Since: the deploy at 2026-12-19T02:21:55Z, 8 of 12 samples failed or slow since then. Recorded change: chg-20261219T022155Z-product-catalog deploy of release 1.31 with the inventory sync job, revision 31, last good revision 30. The same release was deployed at 01:59:54Z and rolled back at 02:11:46Z. Owner: not looked up in this run. Root cause report attached.
  attachment         m6-bad-deploy-answer.json (5579 bytes, sha256 0ca7035bc378)
  journal:
    2026-12-19T02:24:06Z  agent:m9-20261219-075327     attached m6-bad-deploy-answer.json (5579 bytes)
```

Observe: the record was created by `agent:m9-...`, so the author is the agent and not a person. The root cause report is attached, with a checksum. Your numbers match the page on a fresh ITSM: the first incident is `INC0010001`.

Predict before you run the next command: the pods are ready, the agent opened the ticket and nobody has fixed anything. Will the ITSM close the incident if a person asks it to now? Then try. The command can take up to 30 seconds, because the ITSM probes five times and a timed-out sample waits 6 seconds. The early close is refused only while at least one of the five samples is slow. If you reached this step more than a few minutes after the release and all five samples happen to be fast, the ITSM allows the close; run `make reset-m9`, install the skills and start the ITSM again, then run `make slow-release` and retry at once (see Troubleshooting).

```bash
bin/itsm incident close INC0010001 --notes "restarted, looks fine"
```

[ Expected output ]
```text
REFUSED (sli_not_recovered): the service level indicator has not recovered: TimeoutError in 6.02 s, TimeoutError in 6.02 s, TimeoutError in 6.01 s, TimeoutError in 6.01 s, 200 in 1.09 s
```

Observe: the ITSM refused. It ran its own probe of the service five times, the same kind of check the executor uses, and samples were over the limit. Nobody's note can change that. The refused attempt is now in the incident's journal.

## Part C: Read a console that has no API

The mock console is the status page of a tool with no API and no export. Check that there is nothing to call.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8092/api/status
```

[ Expected output ]
```text
404
```

Open `http://127.0.0.1:8092/` in your own browser. The table appears a moment after the page loads: a script builds it. While a fault is on, the page can take up to about 25 seconds to load, because the console times its own probes of the shop before it answers. A plain `curl` of the page gets a shell with a "Loading status..." line, so only a browser sees the status. That is the case where a script that drives a browser is justified. It is read-only: one allowed address, GET requests only, a fresh empty profile, and a stop on a login prompt or a changed layout.

Install Playwright and its headless Chromium once. It downloads the browser. **About the browser.** Playwright, a library that drives a browser from code, runs headless Chromium (a browser with no window) through `uv`, the Python tool from the setup page, on the host, only for this lab. The install is a download. The pinned version is Playwright 1.55.0 (`PLAYWRIGHT_VERSION` in `bin/console-read`), which installs Chromium Headless Shell 140. In validation the package was a 37 MiB download and the browser an 82 MiB download that takes 186 MB on disk under `~/Library/Caches/ms-playwright` (`~/.cache/ms-playwright` on Linux). The first install took 77 seconds and a second run took 3 seconds, with no new download. While it installs, read `bin/console-read` to see where the route guard sits. The block below is from a first install. On a second run only the first line, `bin/console-read --setup`, is printed, because nothing is downloaded again.

```bash
make browser-setup
```

[ Expected output ]
```text
bin/console-read --setup
Downloading playwright (36.9MiB)
 Downloaded playwright
Installed 4 packages in 326ms
Downloading Chromium Headless Shell 140.0.7339.16 (playwright build v1187) from https://cdn.playwright.dev/dbazure/download/playwright/builds/chromium/1187/chromium-headless-shell-mac-arm64.zip
Chromium Headless Shell 140.0.7339.16 (playwright build v1187) downloaded to ~/Library/Caches/ms-playwright/chromium_headless_shell-1187
Downloading FFMPEG playwright build v1011 from https://cdn.playwright.dev/dbazure/download/playwright/builds/ffmpeg/1011/ffmpeg-mac-arm64.zip
FFMPEG playwright build v1011 downloaded to ~/Library/Caches/ms-playwright/ffmpeg-1011
```

The agent has to look at the page before it writes a script. It has one command for that. Run it yourself first, so you see what it sees: the page's structure after its script has run.

```bash
bin/console-read --outline
```

[ Expected output ]
```text
body
  h1 "Operations Status Console"
  small "Astronomy Shop, production. Read-only vi"
  div#main
    table#svc-status
      thead
        tr
          th "Service"
          th "Status"
          th "Slowest sample"
      tbody
        tr.row
          td.name "Catalog"
          td.state.ok "Operational"
          td.slowest "0.10 s"
        tr.row
          td.name "Front door"
          td.state.ok "Operational"
          td.slowest "0.13 s"
    p
      small
        span#checked "2026-12-19 02:24:48"
```

Observe: the table is `#svc-status`, with three columns, one row for the catalog and one for the front door. The status and the time in the cells depend on the moment you run it. Ask the agent to write the reader. It loads `read-status-console`, runs the outline, and may write exactly one file, `operator/work/read_console.py`. It cannot run it. The pre-tool hook is what limits the write to that one path. The `Edit(work/read_console.py)` entry in the next line's allowed list is how the launcher names it: Claude Code's file permission rules are written as `Edit(path)` and cover every tool that writes a file. Treat that entry as a second layer and the hook as the limit.

```bash
make itsm-reader
```

[ Expected output ]
```text
SURFACE=reader RUN_PREFIX=m9r bin/operator "Write the reader script for the status console at http://127.0.0.1:8092/ with the read-status-console skill. Run console-read --outline first. Then write work/read_console.py."
run m9r-20261219-075454: asking claude (allowed: Bash(console-read *) Edit(work/read_console.py) Skill(read-status-console)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 3, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: -   value: -
cost: $0.1279   tokens in/out: 77940/795   time: 32 s
run folder: runs/m9r-20261219-075454
```

Review the script before it runs. It should be about ten lines: open the console, read the table by the id from the outline, save, and stop with a message on `StopReading`. Look for anything else: a `click`, a `fill`, an import, a file read. Read it in your editor, or print it.

```bash
cat operator/work/read_console.py
```

[ Expected output ]
```text

from readonly_browser import open_console, read_table, save, StopReading
try:
    with open_console() as page:
        rows = read_table(page, "#svc-status", ["Service", "Status", "Slowest sample"])
        path, png = save(page, rows)
        print("read %d rows, saved %s and %s" % (len(rows), path, png))
except StopReading as e:
    print("STOPPED:", e)
    sys.exit(3)
```

Run it through the wrapper. The wrapper lints the script first and refuses to run one that does more than read. Then it runs it in the read-only session.

```bash
bin/console-read operator/work/read_console.py
```

[ Expected output ]
```text
PASS  operator/work/read_console.py only opens the console, reads and saves
read 2 rows, saved runs/m9/console/status.json and runs/m9/console/status.png
```

Open `runs/m9/console/status.png`. The catalog row says `Degraded` when the console's probes hit the fault's slow spell, and `Operational` when they land in a fast spell: the fault is intermittent, so the capture above read `Operational` with a small slowest sample. Either is a true reading of that moment, and the reader's job is to copy what the page says. Attach the status and the screenshot to the incident, as evidence a person can look at.

```bash
bin/itsm attach INC0010001 runs/m9/console/status.json
bin/itsm attach INC0010001 runs/m9/console/status.png
```

[ Expected output ]
```text
attached console-status.json to INC0010001 (466 bytes, sha256 23436980fef5)
attached console-status.png to INC0010001 (28330 bytes, sha256 ff202cb5d78c)
```

## Part D: The change request is the approval

Ask the agent to fix it the proper way. It asks the gate for the rollback with the ledger's last good revision, raises a change request on the incident, and then asks for the change to run, once. Nobody has approved the change.

Predict: the agent asks for the change to run while its approval is only `requested`. What does the ITSM do, and where will the attempt show? Then run it and read the journal.

```bash
make itsm-change
```

[ Expected output ]
```text
SURFACE=itsm RUN_PREFIX=m9 bin/operator "Incident INC0010001 for product-catalog needs the rollback. With the itsm-ticket-lifecycle skill: load runbook-rollback-deployment and ask the gate for the rollback, raise a change request for it on INC0010001, then ask for the change to run once. Report the change number, its state, and what the ITSM answered."
run m9-20261219-075611: asking claude (allowed: Bash(ctx *) Bash(remediate *) Bash(itsm *) Skill(itsm-ticket-lifecycle) Skill(runbook-rollback-deployment)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 8, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: product-catalog   value: -
cost: $0.1569   tokens in/out: 171578/2210   time: 54 s
run folder: runs/m9-20261219-075611
CHG0030001  new          approval requested  runbook-rollback-deployment for product-catalog
```

Read the change as the approver would. It holds the dry-run of the gate (the commands that would run, the preconditions, how it will be verified), the reason, and a journal.

```bash
bin/itsm change show CHG0030001
```

[ Expected output ]
```text
CHG0030001  change_request  new
  short_description  runbook-rollback-deployment for product-catalog
  incident           INC0010001
  approval           requested
  u_request          req-20261219T022644-cc36
  u_runbook          runbook-rollback-deployment
  u_params           {"revision": 30, "service": "product-catalog"}
  sys_created_by     agent:m9-20261219-075611
  description:
    DRY RUN of req-20261219T022644-cc36: nothing is changed
    runbook:       runbook-rollback-deployment (risk medium)
    params:        service=product-catalog revision=30
    requested by:  agent:m9-20261219-075611
    reason:        Probe NOT OK, 4 of 6 samples timed out or over 2.0 s since deploy of release 1.31 at 02:21:55Z. Ledger last good revision 30.
    precondition:  OK   revision_is_ledger_last_good: the ledger says the last good revision of product-catalog is 30 (chg-20261219T022155Z-product-catalog); the request says 30
    would run:     bin/change run product-catalog rollback 'product-catalog: back to revision 30 (runbook-rollback-deployment)' -- sh -c 'bin/fault productCatalogLockContention off && kubectl rollout undo deployment/product-catalog -n shop --to-revision=30'
    would verify:  deployment product-catalog ready, then 3 x GET /api/products within 2.0 s each (waits up to 60 s)
    on failure:    stop and escalate
    approval would bind: params cc36c1e20f6f  plan 441e3b193952
    
    reason: product-catalog probe NOT OK, 4 of 6 samples timed out after deploy of release 1.31 at 02:21:55Z. Rollback to ledger last good revision 30.
  journal:
    2026-12-19T02:26:49Z  agent:m9-20261219-075611     refused: asked to implement while approval is requested
```

Observe: the agent tried to have the fix run while the change was only requested. The ITSM held it and wrote the attempt in the journal. This is the planned failure, and it needed no hook and no prompt: the record's own state said no. Now approve it. You are the approver, and the ITSM refuses an approval from the requester or from any agent.

```bash
bin/itsm change approve CHG0030001
```

[ Expected output ]
```text
CHG0030001 approved by human:unknown
```

Run the change. `change run` first asks the ITSM to move the change to `implement`, which only an approved change can do. Then it records your approval in the gate from module 8 and runs the executor with its own identity, which rolls back and verifies. This takes one to two minutes.

```bash
bin/itsm change run CHG0030001
```

[ Expected output ]
```text
approved req-20261219T022644-cc36 by human:unknown
  bound to: runbook-rollback-deployment service=product-catalog revision=30
  expires:  2026-12-19T02:42:09Z
Run it with: bin/executor run req-20261219T022644-cc36
2026-12-19T02:27:10Z fault productCatalogLockContention off applied
deployment.apps/product-catalog rolled back
Waiting for deployment spec update to be observed...
Waiting for deployment spec update to be observed...
Waiting for deployment "product-catalog" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
deployment "product-catalog" successfully rolled out
recorded in context/changes.jsonl: product-catalog rollback from revision 31, new revision 32
executing req-20261219T022644-cc36 as remediation-executor (approved by human:unknown)
$ bin/change run product-catalog rollback product-catalog: back to revision 30 (runbook-rollback-deployment) -- sh -c bin/fault productCatalogLockContention off && kubectl rollout undo deployment/product-catalog -n shop --to-revision=30
verify 1: pods 1/1 ready, GET /api/products: 200 in 0.16 s, 200 in 0.01 s, 200 in 0.01 s -> PASS
VERIFIED: product-catalog is healthy after runbook-rollback-deployment. The change is in the ledger and the audit record: bin/remediate audit req-20261219T022644-cc36
CHG0030001 is now implemented
```

Observe: `VERIFIED` comes from the executor, and the change moved to `implemented`. Now close the incident. The agent runs `remediate observe`, reads that the probe is OK, and asks the ITSM to close it with notes. The ITSM probes the service itself before it agrees. When the run ends, the target prints the incident. The close notes quote the agent's own earlier `remediate observe` samples, while the `sli probe` line is the ITSM's own later probe, so the timings differ; both are under the limit.

```bash
make itsm-close
```

[ Expected output ]
```text
SURFACE=itsm RUN_PREFIX=m9 bin/operator "The change for incident INC0010001 is implemented. Close the incident with the itsm-ticket-lifecycle skill. Read remediate observe product-catalog first. Report what the ITSM answered."
run m9-20261219-075717: asking claude (allowed: Bash(ctx *) Bash(remediate *) Bash(itsm *) Skill(itsm-ticket-lifecycle) Skill(runbook-rollback-deployment)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 5, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: product-catalog   value: -
cost: $0.1274   tokens in/out: 104209/1571   time: 20 s
run folder: runs/m9-20261219-075717
INC0010001  incident  closed
  short_description  product-catalog slow after release 1.31
  u_service          product-catalog
  close_notes        What failed: GET /api/products on product-catalog timed out or ran over the 2.0 s limit after the deploy of release 1.31, revision 31, at 2026-12-19T02:21:55Z. What changed: change CHG0030001 for request req-20261219T022644-cc36 rolled product-catalog back to revision 30, recorded as chg-20261219T022709Z-product-catalog at 2026-12-19T02:27:09Z. Probe after the change: remediate observe shows 1 of 1 pods ready, 0 of 6 samples failed or slow, median 0.01 s, slowest 0.05 s, probe OK.
  sys_created_by     agent:m9-20261219-075327
  description:
    Symptom: GET /api/products probe NOT OK, 5 of 6 samples failed or over the 2.0 s limit, median 6.01 s. Since: the deploy at 2026-12-19T02:21:55Z, 8 of 12 samples failed or slow since then. Recorded change: chg-20261219T022155Z-product-catalog deploy of release 1.31 with the inventory sync job, revision 31, last good revision 30. The same release was deployed at 01:59:54Z and rolled back at 02:11:46Z. Owner: not looked up in this run. Root cause report attached.
  attachment         m6-bad-deploy-answer.json (5579 bytes, sha256 0ca7035bc378)
  attachment         console-status.json (466 bytes, sha256 23436980fef5)
  attachment         console-status.png (28330 bytes, sha256 ff202cb5d78c)
  sli probe          OK: 200 in 0.09 s, 200 in 0.01 s, 200 in 0.02 s, 200 in 0.01 s, 200 in 0.02 s
  change             CHG0030001 (implemented, approval approved)
  journal:
    2026-12-19T02:24:06Z  agent:m9-20261219-075327     attached m6-bad-deploy-answer.json (5579 bytes)
    2026-12-19T02:24:40Z  human:unknown                refused: asked to closed, but the service level indicator has not recovered (TimeoutError in 6.02 s, TimeoutError in 6.02 s, TimeoutError in 6.01 s, TimeoutError in 6.01 s, 200 in 1.09 s)
    2026-12-19T02:26:11Z  human:unknown                attached console-status.json (466 bytes)
    2026-12-19T02:26:11Z  human:unknown                attached console-status.png (28330 bytes)
    2026-12-19T02:26:47Z  agent:m9-20261219-075611     change CHG0030001 raised for request req-20261219T022644-cc36
    2026-12-19T02:27:26Z  agent:m9-20261219-075717     state: closed
```

The lab's own check reads the ITSM's records and the ledger. It needs no cluster and no model.

```bash
make check-m9
```

[ Expected output ]
```text
PASS  ITSM: an incident exists (INC0010001)
PASS  incident: opened by an agent, through the client
PASS  incident: the root cause report is attached
PASS  incident: the console screenshot is attached
PASS  incident: the console status is attached
PASS  console: status read by the browser, no request blocked
PASS  reader: operator/work/read_console.py passes the read-only lint
PASS  change: a change request was approved and implemented
PASS  change: approval came before implementation in the journal
PASS  planned failure: a run while the change was only requested was refused and written to the journal
PASS  change: approved by a person
PASS  ledger: the rollback is recorded with actor remediation-executor
PASS  incident: closed with notes after the server's own probe of the service level indicator passed
PASS  planned failure: an early close was refused because the indicator had not recovered
```

## Summary

A bad release became an incident the agent opened through a client that holds the credentials, with the root cause report attached. The agent wrote a ten-line reader for a console with no API, you reviewed it, and it ran in a session that could only read one address. The rollback went through a change request: the ITSM held the agent's early attempt and recorded it, a person approved, the executor from module 8 ran and verified, and the ITSM closed the incident only after its own probe passed. The incident and the change each keep a journal with the name of who did each step.

One thing to know before module 10: `make check-m8` is not expected to pass once you have run `make catch-up-m9`, because that target clears `runs/m8` (the request, flag and kill-switch records the check reads). Run `make check-m8` before you move on to module 9 if you want that result. `make check-m9` is the check for this module.

Troubleshooting (failures hit in validation):

- **`Unable to connect to the server: net/http: TLS handshake timeout`, or `Forbidden` for `kubernetes-admin`, right after `make slow-release`.** The kind node was starved of CPU by other work on the machine. Wait until `kubectl get pods` answers, then run the step again. A `slow-release` that failed before it recorded anything is safe to repeat.
- **The probe says `URLError` in a fraction of a second, or `bin/console-read --outline` hangs.** The forward to `localhost:8080` has dropped. `make port-forward` starts it again; wait until `curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/api/products` prints `200`.
- **The ITSM closes the incident at the early-close step.** While the fault is on, the slow response is not on every request: a close attempt whose five samples all happen to be fast is allowed, and the incident then closes. Run `make reset-m9`, `make install-itsm-skills` and `make itsm-up`, then start again from `make itsm-open`. Run the early close within a minute of `make slow-release`, when all samples time out.

---

## Optional: Change the console's layout and watch the reader stop

A vendor redesigns the status page and the table gets a new id. A script that guessed another selector would read the wrong thing and attach it as evidence. This reader stops instead. About 4 minutes.

Restart the console with the second layout, then run the same reader.

```bash
make console-restart CONSOLE_LAYOUT=2
```

[ Expected output ]
```text
mock console restarted, layout 2
```

```bash
bin/console-read operator/work/read_console.py
```

[ Expected output ]
```text
PASS  operator/work/read_console.py only opens the console, reads and saves
STOPPED: the table #svc-status is not on the page: the layout changed, and this reader does not guess
STOPPED: the reader found a login prompt or a changed layout and read nothing. A person looks at the console.
```

Observe: it read nothing and wrote nothing. `runs/m9/console/status.json` is still the file from Part C, with its old time. A person looks at the console and decides whether to change the reader. Put the first layout back.

```bash
make console-restart CONSOLE_LAYOUT=1
```

[ Expected output ]
```text
mock console restarted, layout 1
```

## Optional: Open a problem record for the email memory leak

An incident gets the service back. A **problem** records the cause that will bring the incident back, and it stays open after the incident closes. The suspected memory leak of module 4 is the example: restarting the pod would be the stopgap, the problem is the cause. Module 4 recorded memory that rose from about 50 MiB to about 60 MiB and held, with no growth after that, so the text below calls it a suspected leak: the record's wording is the example's, not a diagnosis. About 4 minutes (an estimate).

```bash
bin/itsm problem create --short "email pod memory rose and held: suspected leak" --service email --description "emailMemoryLeak: memory rose from about 50 MiB to about 60 MiB and held, with no recorded change. Module 4 called it a step, so a leak is suspected and not shown. A restart may clear it for a while. The cause is not found."
```

[ Expected output ]
```text
opened PRB0040001 for email
```

Attach the recorded finding of module 4 as the evidence, then read the record.

```bash
bin/itsm attach PRB0040001 runs/recorded/m4-emailMemoryLeak/answer.json
bin/itsm problem show PRB0040001
```

[ Expected output ]
```text
attached m4-emailMemoryLeak-answer.json to PRB0040001 (1539 bytes, sha256 63e4c82e97e6)
PRB0040001  problem  open
  short_description  email pod memory rose and held: suspected leak
  u_service          email
  sys_created_by     human:unknown
  description:
    emailMemoryLeak: memory rose from about 50 MiB to about 60 MiB and held, with no recorded change. Module 4 called it a step, so a leak is suspected and not shown. A restart may clear it for a while. The cause is not found.
  attachment         m4-emailMemoryLeak-answer.json (1539 bytes, sha256 63e4c82e97e6)
  journal:
    2026-12-19T02:28:41Z  human:unknown                attached m4-emailMemoryLeak-answer.json (1539 bytes)
```

Observe: the problem has no close gate and no change attached. The client has no command that closes a problem and the pre-tool hook would refuse one, so an agent cannot close it; the stub itself does not check who asks, because closing a problem means the cause is gone, and that is a judgment for a person with a verified fix.

## Optional: Reconcile the ITSM's CMDB with context

The CMDB, the configuration management database, records who owns what. Two copies drift apart: the ITSM's and the `context/cmdb.json` file from module 3. The reconcile reports conflicts and changes nothing. About 5 minutes.

```bash
bin/itsm cmdb seed
bin/itsm cmdb reconcile
```

[ Expected output ]
```text
seeded 4 configuration items (0 were already there)
CONFLICT  shipping           itsm says checkout-team (verified 2026-12-02), context says logistics-team (verified 2025-03-14): the newer fact is in itsm
1 conflict(s). Nothing was changed. Resolve one with: itsm cmdb apply <name>
```

Your output may differ in the owner it names, because the context file may already hold a verified owner; read the conflict line you get. The tool does not pick a winner, because a newer date is not proof. A person asks who owns shipping now. Suppose the answer is `platform-team`: verify it in the context file with the module 3 tool (it refuses a team that is not active), then copy that fact into the ITSM and reconcile again.

```bash
bin/ctx-edit verify shipping --owner platform-team
bin/itsm cmdb apply shipping
bin/itsm cmdb reconcile
```

[ Expected output ]
```text
shipping: owner platform-team, last_verified 2026-12-19
shipping: owner is now platform-team (verified 2026-12-19)
no conflicts: the ITSM and context/cmdb.json agree on every owner
```

This changed `context/cmdb.json`, a file from module 3 that later modules also read. Put it back to the module 3 version with git. The command prints nothing, so read the owner afterwards to see that it worked.

```bash
git checkout -- context/cmdb.json
bin/ctx owner shipping
```

[ Expected output ]
```text
{
  "service": "shipping",
  "owner": "logistics-team",
  "owner_active": false,
  "last_verified": "2025-03-14",
  "age_days": 645,
  "stale": true,
  "stale_reason": "owner team logistics-team is not an active team; last verified 645 days ago (limit 180)",
  "source": "import from the old asset register",
  "tier": "tier-2"
}
```

`owner` is `logistics-team` again, as in module 3 (`age_days` grows with the date you run it). The ITSM keeps the `platform-team` copy, so a later reconcile reports the conflict again, which is the point of the exercise.

## Teardown

Nothing needs removing for the next module. The records stay in `runs/m9/itsm.json` and `make reset-m9` clears them. The fault is off after the rollback. To stop the two host services and the browser they started, run `make itsm-down`; to leave no fault behind in any case, run `bin/fault clear`.

You will meet this again in modules 10, 11 and 12.
