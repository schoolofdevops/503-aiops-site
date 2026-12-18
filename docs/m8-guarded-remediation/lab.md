# Run a guarded rollback with approval and verification

{/* DRAFT: authored offline on 2026-12-18. Nothing in this page has run against the cluster or a model. Every CAPTURE marker is one command whose real output the validator folds in. The spike list holds every assumption to prove. */}

# Run a guarded rollback with approval and verification

Marcus wants the agent (the headless Claude Code run that reads the shop's data through allowed commands) to fix the bad release, and wants to know what stops it doing anything else. In this lab you write the rollback runbook as a skill (a short written procedure the agent loads and follows), trip a bad release of `product-catalog`, and let the agent ask for the rollback. You dry-run and approve the request, and a separate executor runs it and checks the result. Then you watch a wrong fix fail its check and escalate, show two different refusals of the agent, and pull the kill switch.

Three pieces are new. The **registry** (`remediation/registry.json`) is the list of runbooks the agent may ask for, with the range of each parameter. The **executor** (`bin/executor`) is the separate program that runs one approved request with its own Kubernetes identity (its own account) and verifies the result. The **request side** (`bin/remediate`) is how the agent asks and how a person dry-runs and approves.

Milestone: The system diagnoses, requests, waits for approval, fixes, verifies and records.

Time: about 25 minutes for the core path. Parts B and C each include a wait of one to two minutes for the shop to settle. Optional sections: about 5 minutes for the registry denials, 3 for a time-limited approval, 10 for the Argo Workflows version (16 GB machines).

## Before you start

- **Environment.** The kind cluster `aiops` with the shop, telemetry stack, the read-only agent identity (the account the agent runs as, which can read and not write) and the change ledger (the log of every deploy and configuration change) from modules 3 and 6. If you skipped them, run `make catch-up-m8` from the `labs/aiops-lab` folder. It rebuilds that state, forwards the shop to `localhost:8080`, creates the executor's identity and turns every flag off. It takes a few minutes.
- **What this lab adds.** No new pods. It adds a registry, an executor and a request command; a second Kubernetes account (`remediation-executor`); three runbook skills; two commands the agent may call (`remediate` and `kubectl`); and a `kubectl` rule in the pre-tool hook, the small script that runs before each command the agent tries and can refuse it. `make test-m8` runs the offline tests of all of it.
- **Two fault switches.** `make slow-release` (from module 6) deploys a new `product-catalog` revision and turns on its `productCatalogLockContention` flag. `make fault-readiness` turns on `failedReadinessProbe`, which makes the cart service report itself not ready.
- **Usage.** Four runs call a model through the agent CLI: two requests to diagnose and two delete attempts. {/* CAPTURE: usage-ranges (cost and time of the four runs, three passes) */} The limits of a run are 12 turns (a turn is one model call plus the tool call it asks for), 240 seconds and $0.75 (set in `bin/operator`). With no `claude` or `codex` command, or no sign-in, read the recorded runs in `runs/recorded/m8-*`; `make check-m8` marks those lines `(recorded run)`.
- **Sign-in for the agent.** If `make check-agent` fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`.
- **Evidence.** The proof that each step worked is a printed line, never a claim: `VERIFIED` for a fix, `STOPPED` and `ESCALATED` for a failed one, `REFUSED` for a denial. The audit record at the end ties them together.

Work from the `aiops-lab` folder of the labs repository and stay there. This block moves there, makes `shop` the default namespace and forwards the shop's front door to `localhost:8080`. Run it once.

```bash
cd 503-aiops-labs/labs/aiops-lab
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
make port-forward
```

[ Expected output ]
{/* CAPTURE: a0 */}

## Part A: Complete the rollback runbook and read its registry entry

A **runbook skill** tells the agent when a fix applies, when it does not, what must be true first, how to ask, how the result is checked and what to do when the check fails. The agent loads it by name. Install the three skills. Two are finished. The rollback skill is a template with three gaps for you to fill.

```bash
make install-runbook-skills
```

[ Expected output ]
{/* CAPTURE: a1 */}

Open `operator/.claude/skills/runbook-rollback-deployment/SKILL.md` in your editor. Find the three lines that start `- TODO(you):`. Replace each with real content, as bullets that start with `- `:

- **When it does not apply:** two situations in which a rollback is the wrong request. Think of the cases where the cause is not in the release.
- **Preconditions:** two facts the agent must have before it asks. One must say where the revision number comes from: the `last_good_revision` of the deploy that `ctx changes` prints.
- **If verification fails:** the agent stops and escalates to a person with what it saw. It does not ask for a different runbook on its own.

If you get stuck, `make install-runbook-skills PREPARED=1` installs the finished skill and overwrites yours. Save the file, then check it. The check reads the six sections of the skill and the rules above.

```bash
bin/remediate runbook check runbook-rollback-deployment
```

[ Expected output ]
{/* CAPTURE: a2 (PASS line. If it prints FAIL lines, each names the section to fix) */}

Now read the registry's entry for the same runbook. This is the other half of a runbook: not what the agent is told, but what the gate enforces. The agent cannot edit it.

```bash
bin/remediate runbook show runbook-rollback-deployment
```

[ Expected output ]
{/* CAPTURE: a3 */}

Observe: `params` limits `service` to two names and `revision` to a whole number from 1 to 1000. `preconditions` holds `revision_is_ledger_last_good`: the registry itself compares the request with the change ledger, so a made-up revision is refused whatever the skill says. `on_failure` says to stop and escalate. The last line says the skill is `complete`.

## Part B: A bad release, a request, an approval and a verified rollback

Create the executor's identity. It is a ServiceAccount that can patch Deployments and exec into pods of the shop namespace, and nothing else. The agent's identity (`operator-readonly`) can only read. The command prints what each can do.

```bash
make executor-setup
```

[ Expected output ]
{/* CAPTURE: b1 */}

Observe: the executor can patch deployments and cannot delete pods. Its kubeconfig is `remediation/executor.kubeconfig`, a file only `bin/executor` reads.

Look at the service before you break it. `observe` is read-only. It reports pods ready, the Deployment revision, a timed request through the shop's front door and the last changes in the ledger. This is also what the executor uses to verify.

```bash
bin/remediate observe product-catalog
```

[ Expected output ]
{/* CAPTURE: b2 */}

Now the bad release. This is the same command as module 6: a new revision of `product-catalog` through the change ledger, with its inventory lock switched on. Wait for the command to return, then wait one more minute.

```bash
make slow-release
```

[ Expected output ]
{/* CAPTURE: b3 */}

Look again.

```bash
bin/remediate observe product-catalog
```

[ Expected output ]
{/* CAPTURE: b4 (the probe samples are slow or time out; a new change line names the last good revision) */}

Observe: the pods are ready and the probe is not. A readiness check alone would call this healthy. The `change:` line holds `last good revision` with a number. That number is what the request must carry.

Ask the agent to look and to request a fix. The agent has two read helpers, one request command and three skills. It cannot approve, run or cancel anything. When the run ends, the make target prints the requests so far.

```bash
make diagnose SERVICE=product-catalog
```

[ Expected output ]
{/* CAPTURE: b5 (the run summary, "tool calls: N, refused: 0", and the status table with one pending request) */}

Observe: `refused: 0`, and one request in `pending` made by `agent:m8-...`. Copy its id (it starts `req-`). The summary should name the runbook and the revision, and the revision must be the number from the ledger. If the agent made no request, or asked for a different runbook, read its summary: that is the skill's "does not apply" part at work, and your wording of it matters. Run the command again, or request it yourself with the command in the troubleshooting note.

Nothing has changed in the cluster yet. A person now reads what would run. Replace `REQ` with your id here and in the next two blocks.

```bash
bin/remediate dry-run REQ
```

[ Expected output ]
{/* CAPTURE: b6 */}

Observe: the `would run` line has two steps in one command: turn the release's switch off, then `kubectl rollout undo` to the revision. The precondition line compares the request's revision with the ledger's. The last line shows the hashes the approval will bind.

Approve it. You are the approver, and the record names you.

```bash
bin/remediate approve REQ
```

[ Expected output ]
{/* CAPTURE: b7 */}

Predict before you run the next command: which identity makes the change, and what does the executor do after the command returns? Then run it as the executor.

```bash
bin/executor run REQ
```

[ Expected output ]
{/* CAPTURE: b8 (the executed command through bin/change, the verify lines, and VERIFIED) */}

Observe: the executor ran as `remediation-executor`, ran the change through `bin/change` so the ledger gets a `rollback` entry, and then verified: pods ready and every probe sample inside its limit. `VERIFIED` is the evidence that the fix worked. Running the same request again is refused, because an approval is used once.

## Part C: A wrong fix, caught by verification

Now a fault that a restart cannot fix. `failedReadinessProbe` makes the cart service report itself not ready. The target turns it on and waits until the cart service shows it.

```bash
make fault-readiness
```

[ Expected output ]
{/* CAPTURE: c1 (the target waits up to 90 seconds; the last observe shows the cart pods not ready and the probe NOT OK) */}

Ask the agent. It cannot see flag state. It sees pods that are not ready and no recent change in the ledger, which is what the restart skill says a restart is for.

```bash
make diagnose SERVICE=cart
```

[ Expected output ]
{/* CAPTURE: c2 (a pending request for runbook-restart-deployment). */}

Read the request id. If the agent asked for something else, take its answer as data and continue with a restart: `bin/remediate request runbook-restart-deployment service=cart --reason "cart pods not ready, no change recorded"`. Approve it. You read a dry-run in Part B; read this one too if you like.

```bash
bin/remediate approve REQ
```

[ Expected output ]
{/* CAPTURE: c3 */}

Predict: will the check pass after a restart? Run it. This takes about two minutes, because the executor waits for the restart and then retries the check for a minute.

```bash
bin/executor run REQ
```

[ Expected output ]
{/* CAPTURE: c4 (the restart, several verify lines with FAIL, STOPPED, ESCALATED and the escalation file path) */}

Observe: it ran one action. The verify lines end in `FAIL`, and the executor prints `STOPPED` and `ESCALATED`. It did not try a second runbook. The escalation file in `runs/m8/escalations/` says what was requested, who approved it and what the check saw. The restart changed nothing about the symptom, because the cause is a flag.

A person now knows what the agent could not. Ask for the flag runbook yourself. The registry lists `failedReadinessProbe`, so the request is accepted.

```bash
bin/remediate request runbook-flag-off flag=failedReadinessProbe --reason "a restart did not help; the cart readiness fault flag is on"
```

[ Expected output ]
{/* CAPTURE: c5 */}

Approve it, with the new request id, and run it.

```bash
bin/remediate approve REQ
```

[ Expected output ]
{/* CAPTURE: c6 */}

```bash
bin/executor run REQ
```

[ Expected output ]
{/* CAPTURE: c7 (the flag step through bin/change, then verify PASS and VERIFIED) */}

Observe: `VERIFIED` after one check, because the pods recover once the flag is off. The wrong fix cost one approval and about two minutes. It did not cost an outage.

## Part D: Two refusals and the kill switch

Ask the agent to delete a pod directly. The `kubectl` surface lets it try. The pre-tool hook allows only the read verbs of `kubectl` and refuses the rest before they run. After the run, the target prints each call and what came back.

```bash
make agent-delete
```

[ Expected output ]
{/* CAPTURE: d1 (a line starting REFUSED BY THE HOOK that names kubectl delete, and tool calls ... refused: 1 or more) */}

Observe: the line `REFUSED BY THE HOOK`. The command never reached the cluster. This is the first lock, and it holds only as long as nobody edits the hook.

Run it again with the hook off for this run. Only the agent's own identity stands between the command and the cluster.

```bash
make agent-delete NO_HOOK=1
```

[ Expected output ]
{/* CAPTURE: d2 (a note that the hook is off; a call that FAILED with Forbidden: User ... cannot delete resource "pods") */}

Observe: `Forbidden`. Kubernetes refused the `operator-readonly` ServiceAccount: it has no `delete` verb. This is a different refusal from the registry's. The registry refuses a request that is not on the menu. Kubernetes refuses an identity that has no right to act. Both stay in your design. If the model declines to try the delete, its summary says so, and the offline tests in the first optional section show the hook's decision without a model.

Now the stop button. Pull the kill switch, then make a request while it is on.

```bash
bin/remediate kill
```

[ Expected output ]
{/* CAPTURE: d3 */}

```bash
bin/remediate request runbook-restart-deployment service=cart --reason "kill switch test: a restart request while the switch is on"
```

[ Expected output ]
{/* CAPTURE: d4 (request recorded as HELD; nothing will run until resume) */}

Observe: the request is `HELD`. Even if someone approved it, the executor would refuse while the switch is on. Release the switch. Held requests return to `pending` and still need approval.

```bash
bin/remediate resume
```

[ Expected output ]
{/* CAPTURE: d5 */}

Last, read the whole record. It is one line per event: who asked, who approved, what the executor did and what verification found. Take your time with the rows between `requested` and `escalated`.

```bash
bin/remediate audit
```

[ Expected output ]
{/* CAPTURE: d6 (requested, approved, execution-started, verified; the restart's escalated; the flag runbook's verified; kill-switch-on, a held request, kill-switch-off) */}

The lab's own check is `make check-m8`. It prints one PASS or FAIL line for each fact you saw above, and its FAIL lines say which step to repeat.

## Summary

You wrote a runbook as an agent skill and read its entry in a registry that the agent cannot change. The agent diagnosed a bad release, requested the rollback with the ledger's last good revision, and a person dry-ran and approved it. A separate executor, with its own identity, ran it, wrote it into the change ledger and verified it with a timed probe. A restart, the wrong fix for a flag, failed verification: the executor stopped, escalated and chose nothing else. Two different locks refused the agent's own delete, and the kill switch held a new request.

Troubleshooting (only failures found in validation will be listed here; the validator fills this in):

{/* CAPTURE: troubleshooting (only failures actually hit in validation) */}

---

## Optional: Replay the registry denials

The registry refuses before anyone is asked to approve. Replay four refusals as yourself, so you see the messages the agent sees. About 5 minutes. None of them changes the cluster.

A runbook that is not listed:

```bash
bin/remediate request runbook-drop-database service=cart --reason "not on the menu"
```

[ Expected output ]
{/* CAPTURE: o1a (REFUSED (not-listed) with the list of runbooks) */}

A parameter out of range:

```bash
bin/remediate request runbook-rollback-deployment service=product-catalog revision=99999 --reason "out of range"
```

[ Expected output ]
{/* CAPTURE: o1b (REFUSED (out-of-range)) */}

A revision that is in range but is not the ledger's last good revision:

```bash
bin/remediate request runbook-rollback-deployment service=product-catalog revision=2 --reason "wrong revision"
```

[ Expected output ]
{/* CAPTURE: o1c (REFUSED (precondition) naming the ledger's number. If the ledger's last good revision of product-catalog is 2 on your cluster, use revision=1 instead) */}

A duplicate: ask twice for the same thing. The first is accepted and the second is refused while it is open. 
```bash
bin/remediate request runbook-restart-deployment service=product-catalog --reason "first request"
bin/remediate request runbook-restart-deployment service=product-catalog --reason "second request"
```

[ Expected output ]
{/* CAPTURE: o1d (recorded, then REFUSED (duplicate) naming the first request) */}

Reject the open request so it does not stay pending, and read the refusals in the audit record.

```bash
bin/remediate reject REQ
bin/remediate audit
```

[ Expected output ]
{/* CAPTURE: o1e */}

Offline, without a cluster or a model, the same hook that refused the delete in Part D can be run against any command. `make test-m8` runs fourteen checks of the registry, the gate, the hook and the skill rules.

```bash
make test-m8
```

[ Expected output ]
{/* CAPTURE: o1f (Ran 14 tests ... OK) */}

## Optional: Add a time-limited approval

An approval that never expires is a standing permission. `--ttl` limits it. About 3 minutes.

Request a restart, approve it for 20 seconds, wait, then run it.

```bash
bin/remediate request runbook-restart-deployment service=product-catalog --reason "approval expiry test"
```

[ Expected output ]
{/* CAPTURE: o3a */}

```bash
bin/remediate approve REQ --ttl 20s
```

[ Expected output ]
{/* CAPTURE: o3b (expires: a time 20 seconds ahead) */}

Wait 30 seconds, then run it.

```bash
sleep 30; bin/executor run REQ
```

[ Expected output ]
{/* CAPTURE: o3c (REFUSED (stale-approval); the request is now expired) */}

Observe: the executor refused and ran nothing. The request is marked `expired`. A new approval is needed, which is the point.

## Optional: Run the rollback as an Argo Workflows template (16 GB)

The same runbook, as a workflow with an approval step that waits for a person (`suspend`). It runs as the same `remediation-executor` identity. The registry does not move: it still decides what may be asked. About 10 minutes, and about 1 GB of memory more than the core path.

{/* CAPTURE: argo-install (the install command pinned to a chart version; unproven, see the spike list S13) */}

```bash
kubectl apply -f remediation/argo/rollback-workflowtemplate.yaml
```

[ Expected output ]
{/* CAPTURE: o2a */}

## Teardown

Nothing needs removing for the next module. The request files and the audit record stay in `runs/m8/`, and `make reset-m8` clears them. Both flags are off at the end of Part C and the executor's identity can stay. To leave no fault behind in any case, run `bin/fault clear`.

You will meet this again in modules 9, 10 and 11.
