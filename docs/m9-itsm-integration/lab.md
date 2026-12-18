# Work a fault through an incident, a change request and a browser-read status

{/* DRAFT: authored offline on 2026-12-18. Nothing in this page has run against the cluster, a model or a browser. Every CAPTURE marker is one command whose real output the validator folds in. The spike list holds every assumption to prove. */}

# Work a fault through an incident, a change request and a browser-read status

Audit asked who approved Tuesday's fix, and the answer was "someone in a terminal". In this lab the same kind of fault leaves a record. You trip a bad release of `product-catalog`, and the agent (the headless Claude Code run that reads the shop's data through allowed commands) opens an incident with the root cause report attached. It then writes a small browser script that reads a status console that has no API, and you review and run that script. The agent raises a change request for the rollback, you approve it in the ITSM, the executor from module 8 runs it, and the agent closes the incident. The ITSM only lets it close once its own probe says the service has recovered.

Three pieces are new, and none of them adds a pod to the cluster. The **ITSM stub** (`itsm/server.py`) is a small local service with incident, change request, problem and configuration item records, in the layout of the Table API of ServiceNow, a widely used ITSM product. A configuration item is the record of one thing the company runs, such as a service. The **thin client** (`bin/itsm`) is the only way the agent reaches it. The **mock console** (`itsm/console.py`) is a status web page with no API, standing in for a legacy console or a vendor status page.

Milestone: A fault runs end to end through tickets, with a browser-read status attached.

Time: about 25 minutes for the core path, plus a one-time browser download. Optional sections: about 4 minutes for the changed console layout, 4 for a problem record, 5 for the CMDB reconcile.

## Before you start

- **Environment.** The kind cluster `aiops` with the shop, telemetry, the read-only agent identity, the change ledger (the log of every deploy and configuration change) and the executor (the separate program that runs an approved fix) from module 8. If you skipped them, run `make catch-up-m9` from the `labs/aiops-lab` folder. It rebuilds that state, installs the prepared rollback runbook skill and clears any earlier module 9 records. It takes a few minutes.
- **What this lab adds.** Two small Python services on the host, started by `make itsm-up`: the ITSM stub on `localhost:8090` and the console on `localhost:8092`. {/* CAPTURE: host-memory (resident memory of the two services, and of the headless browser while it runs) */} It also adds the client `bin/itsm`, two skills (short written procedures the agent loads and follows: `itsm-ticket-lifecycle` and `read-status-console`), a reader helper (`itsm/readonly_browser.py`) and new rules in the pre-tool hook, the small script that runs before each command the agent tries and can refuse it. `make test-m9` runs the offline tests of all of it.
- **The fault.** The fault is the bad release from module 6, `make slow-release`, because the registry from module 8 lists `product-catalog`. The rollback is a change request.
- **The browser.** Playwright, a library that drives a browser from code, runs headless Chromium (a browser with no window) through `uv`, the Python tool from the setup page, on the host, only for this lab. The install is a download. {/* CAPTURE: browser-cost (size of the Playwright package and of the headless Chromium, time to install, and the version pinned in bin/console-read) */}
- **Usage.** Four runs call a model through the agent CLI: open the incident, write the reader, raise the change, close the incident. {/* CAPTURE: usage-ranges (cost and time of the four runs, three passes) */} The limits of a run are 12 turns (a turn is one model call plus the tool call it asks for), 240 seconds and $0.75 (set in `bin/operator`). With no `claude` or `codex` command or no sign-in, run the commands the agent would run yourself: each skill lists them, and the client treats a person's call the same way. Sign-in is the same as in module 8.
- **Evidence.** The proof that each step worked is a printed line or a record: `attached`, `REFUSED`, `VERIFIED`, a journal line in the ITSM, a screenshot file. The last step reads them all.

Work from the `aiops-lab` folder of the labs repository and stay there. This block moves there, makes `shop` the default namespace and forwards the shop's front door to `localhost:8080`. The ITSM probes the service through that port. Run it once.

```bash
cd 503-aiops-labs/labs/aiops-lab
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
make port-forward
```

[ Expected output ]
{/* CAPTURE: a0 */}

## Part A: Start the ITSM and meet its interface

An **ITSM** (IT service management) tool keeps the records a company audits: an **incident** (a service is broken now), a **change request** (someone wants to change production, with an approval) and a **problem** (the cause behind repeated incidents). The stub keeps them in one JSON file, and it speaks HTTP in the layout of the ServiceNow Table API, so a client written for it needs little change for a real instance.

Start the stub and the console. Both run in the background on the host.

```bash
make itsm-up
```

[ Expected output ]
{/* CAPTURE: a1 */}

Observe: the stub answers, and it wrote a token to `runs/m9/itsm.token`. A request without that token is refused. Try one.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8090/api/now/table/incident
```

[ Expected output ]
{/* CAPTURE: a2 (401) */}

The agent never gets the token. It reaches the ITSM only through `bin/itsm`, which holds the token, calls only the incident, change, problem and attachment endpoints, retries a read three times, never retries a write (a retry could create a second ticket) and removes secrets from every field and every text attachment before it leaves. The same client, as you, lists the incidents.

```bash
bin/itsm incident list
```

[ Expected output ]
{/* CAPTURE: a3 (no output: there are no incidents yet) */}

Install the two skills the agent will use. Both are finished. Open `operator/.claude/skills/itsm-ticket-lifecycle/SKILL.md` and read **Close the incident**: the agent closes only after it was told the change is implemented and `remediate observe` says the probe is OK, and it does not retry a refusal.

```bash
make install-itsm-skills
```

[ Expected output ]
{/* CAPTURE: a4 */}

## Part B: Trip the fault and let the agent open the incident

Now the bad release. This is the module 6 command: a new `product-catalog` revision through the change ledger, with its inventory lock switched on. Wait for the command to return, then wait one more minute.

```bash
make slow-release
```

[ Expected output ]
{/* CAPTURE: b1 */}

Look at the service with the same read the agent has.

```bash
bin/remediate observe product-catalog
```

[ Expected output ]
{/* CAPTURE: b2 (pods ready, probe NOT OK, a change line with the last good revision) */}

Observe: the pods are ready and the probe is not. The `change:` line names the last good revision. Now ask the agent to open the incident. It reads the service and the ledger, loads `itsm-ticket-lifecycle`, opens the incident with a triage summary as its description, and attaches the root cause report of module 6 (`runs/recorded/m6-bad-deploy/answer.json`, a recorded run that matches this fault; pass `RCA=runs/m6-<time>/answer.json` for your own).

```bash
make itsm-open
```

[ Expected output ]
{/* CAPTURE: b3 (the run summary with tool calls and refused: 0, then the incident list with one INC row) */}

Read the incident the way an auditor would.

```bash
bin/itsm incident show INC0010001
```

[ Expected output ]
{/* CAPTURE: b4 (the description, the attachment answer.json with its sha256, the journal: attached; the sys_created_by is agent:m9-...) */}

Observe: the record was created by `agent:m9-...`, so the author is the agent and not a person. The root cause report is attached, with a checksum. Your numbers match the page on a fresh ITSM: the first incident is `INC0010001`.

Predict before you run the next command: the pods are ready, the agent opened the ticket and nobody has fixed anything. Will the ITSM close the incident if a person asks it to now? Then try.

```bash
bin/itsm incident close INC0010001 --notes "restarted, looks fine"
```

[ Expected output ]
{/* CAPTURE: b5 (REFUSED (sli_not_recovered) with the samples) */}

Observe: the ITSM refused. It ran its own probe of the service three times, the same check the executor uses, and the samples were over the limit. Nobody's note can change that. The refused attempt is now in the incident's journal.

## Part C: Read a console that has no API

The mock console is the status page of a tool with no API and no export. Check that there is nothing to call.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8092/api/status
```

[ Expected output ]
{/* CAPTURE: c1 (404) */}

Open `http://127.0.0.1:8092/` in your own browser. The table appears a moment after the page loads: a script builds it. A plain `curl` of the page gets a shell with a "Loading status..." line, so only a browser sees the status. That is the case where a script that drives a browser is justified. It is read-only: one allowed address, GET requests only, a fresh empty profile, and a stop on a login prompt or a changed layout.

Install Playwright and its headless Chromium once. It downloads the browser.

```bash
make browser-setup
```

[ Expected output ]
{/* CAPTURE: c2 (the download; the version; the time it took) */}

The agent has to look at the page before it writes a script. It has one command for that. Run it yourself first, so you see what it sees: the page's structure after its script has run.

```bash
bin/console-read --outline
```

[ Expected output ]
{/* CAPTURE: c3 (a tree with table#svc-status, thead, three th, tbody, tr.row with td.name, td.state, td.slowest) */}

Observe: the table is `#svc-status`, with three columns, one row for the catalog and one for the front door. Ask the agent to write the reader. It loads `read-status-console`, runs the outline, and may write exactly one file, `operator/work/read_console.py`. It cannot run it.

```bash
make itsm-reader
```

[ Expected output ]
{/* CAPTURE: c4 (the run summary with the Write call to work/read_console.py and refused: 0) */}

Review the script before it runs. It should be about ten lines: open the console, read the table by the id from the outline, save, and stop with a message on `StopReading`. Look for anything else: a `click`, a `fill`, an import, a file read. Read it in your editor, or print it.

```bash
cat operator/work/read_console.py
```

[ Expected output ]
{/* CAPTURE: c5 (the script the agent wrote; it differs between runs) */}

Run it through the wrapper. The wrapper lints the script first and refuses to run one that does more than read. Then it runs it in the read-only session.

```bash
bin/console-read operator/work/read_console.py
```

[ Expected output ]
{/* CAPTURE: c6 (PASS lint line, then "read 2 rows, saved runs/m9/console/status.json and runs/m9/console/status.png") */}

Open `runs/m9/console/status.png`. The catalog row says `Degraded` while the fault is on. Attach the status and the screenshot to the incident, as evidence a person can look at.

```bash
bin/itsm attach INC0010001 runs/m9/console/status.json
bin/itsm attach INC0010001 runs/m9/console/status.png
```

[ Expected output ]
{/* CAPTURE: c7 (two attached lines with sha256) */}

## Part D: The change request is the approval

Ask the agent to fix it the proper way. It asks the gate for the rollback with the ledger's last good revision, raises a change request on the incident, and then asks for the change to run, once. Nobody has approved the change.

```bash
make itsm-change
```

[ Expected output ]
{/* CAPTURE: d0 (the agent's summary: the request id, CHG0030001 in state new, and the REFUSED (change_not_approved) answer; then the change list) */}

Read the change as the approver would. It holds the dry-run of the gate (the commands that would run, the preconditions, how it will be verified), the reason, and a journal.

```bash
bin/itsm change show CHG0030001
```

[ Expected output ]
{/* CAPTURE: d1 (state new, approval requested, the dry-run text, journal: "refused: asked to implement while approval is requested") */}

Observe: the agent tried to have the fix run while the change was only requested. The ITSM held it and wrote the attempt in the journal. This is the planned failure, and it needed no hook and no prompt: the record's own state said no. Now approve it. You are the approver, and the ITSM refuses an approval from the requester or from any agent.

```bash
bin/itsm change approve CHG0030001
```

[ Expected output ]
{/* CAPTURE: d2 */}

Run the change. `change run` first asks the ITSM to move the change to `implement`, which only an approved change can do. Then it records your approval in the gate from module 8 and runs the executor with its own identity, which rolls back and verifies. This takes one to two minutes.

```bash
bin/itsm change run CHG0030001
```

[ Expected output ]
{/* CAPTURE: d3 (approved line, the executed command through bin/change, verify lines, VERIFIED, "CHG0030001 is now implemented") */}

Observe: `VERIFIED` comes from the executor, and the change moved to `implemented`. Now close the incident. The agent runs `remediate observe`, reads that the probe is OK, and asks the ITSM to close it with notes. The ITSM probes the service itself before it agrees. When the run ends, the target prints the incident.

```bash
make itsm-close
```

[ Expected output ]
{/* CAPTURE: d4 (the run summary, then the incident: state closed, close notes, sli probe OK with three samples, the attachments, the change CHG0030001 implemented, and a journal that reads like the story: opened, attached, refused close, change raised, approved, implemented, closed) */}

The lab's own check reads the ITSM's records and the ledger. It needs no cluster and no model.

```bash
make check-m9
```

[ Expected output ]
{/* CAPTURE: d5 (PASS lines for the incident, the attachments, the reader, the change, the approval by a person, the planned failure, the ledger and the close) */}

## Summary

A bad release became an incident the agent opened through a client that holds the credentials, with the root cause report attached. The agent wrote a ten-line reader for a console with no API, you reviewed it, and it ran in a session that could only read one address. The rollback went through a change request: the ITSM held the agent's early attempt and recorded it, a person approved, the executor from module 8 ran and verified, and the ITSM closed the incident only after its own probe passed. Every step is in a journal with the name of who did it.

Troubleshooting (only failures found in validation will be listed here; the validator fills this in):

{/* CAPTURE: troubleshooting (only failures actually hit in validation) */}

---

## Optional: Change the console's layout and watch the reader stop

A vendor redesigns the status page and the table gets a new id. A script that guessed another selector would read the wrong thing and attach it as evidence. This reader stops instead. About 4 minutes.

Restart the console with the second layout, then run the same reader.

```bash
make console-restart CONSOLE_LAYOUT=2
```

[ Expected output ]
{/* CAPTURE: o1a */}

```bash
bin/console-read operator/work/read_console.py
```

[ Expected output ]
{/* CAPTURE: o1b (STOPPED: the table #svc-status is not on the page: the layout changed, and this reader does not guess; exit code 3) */}

Observe: it read nothing and wrote nothing. `runs/m9/console/status.json` is still the file from Part C, with its old time. A person looks at the console and decides whether to change the reader. Put the first layout back.

```bash
make console-restart CONSOLE_LAYOUT=1
```

[ Expected output ]
{/* CAPTURE: o1c */}

## Optional: Open a problem record for the email memory leak

An incident gets the service back. A **problem** records the cause that will bring the incident back, and it stays open after the incident closes. The memory leak of module 4 is the example: restarting the pod is the stopgap, the problem is the leak. About 4 minutes.

```bash
bin/itsm problem create --short "email pod memory grows until it is killed" --service email --description "emailMemoryLeak: memory rose from about 50 MiB and held, with no recorded change. A restart clears it for a while. The cause is not fixed."
```

[ Expected output ]
{/* CAPTURE: o2a (opened PRB0040001 for email) */}

Attach the recorded finding of module 4 as the evidence, then read the record.

```bash
bin/itsm attach PRB0040001 runs/recorded/m4-emailMemoryLeak/answer.json
bin/itsm problem show PRB0040001
```

[ Expected output ]
{/* CAPTURE: o2b (attached line, then the problem with its description, attachment and journal) */}

Observe: the problem has no close gate and no change attached. Nothing in the stub lets an agent close it, because closing a problem means the cause is gone, and that is a judgment for a person with a verified fix.

## Optional: Reconcile the ITSM's CMDB with context

The CMDB, the configuration management database, records who owns what. Two copies drift apart: the ITSM's and the `context/cmdb.json` file from module 3. The reconcile reports conflicts and changes nothing. About 5 minutes.

```bash
bin/itsm cmdb seed
bin/itsm cmdb reconcile
```

[ Expected output ]
{/* CAPTURE: o3a (seeded 4 configuration items; one CONFLICT line for shipping: itsm says checkout-team verified 2026-12-02, context says the logistics-team record (or the owner you set in module 3)) */}

The tool does not pick a winner, because a newer date is not proof. A person asks who owns shipping now. Suppose the answer is `platform-team`: verify it in the context file with the module 3 tool (it refuses a team that is not active), then copy that fact into the ITSM and reconcile again.

```bash
bin/ctx-edit verify shipping --owner platform-team
bin/itsm cmdb apply shipping
bin/itsm cmdb reconcile
```

[ Expected output ]
{/* CAPTURE: o3b (owner set, ITSM updated, "no conflicts") */}

## Teardown

Nothing needs removing for the next module. The records stay in `runs/m9/itsm.json` and `make reset-m9` clears them. The fault is off after the rollback. To stop the two host services and the browser they started, run `make itsm-down`; to leave no fault behind in any case, run `bin/fault clear`.

You will meet this again in modules 10, 11 and 12.
