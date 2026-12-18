# Lesson: Runbook Skills and Guarded Remediation

{/* DRAFT: authored offline on 2026-12-18. Nothing here has run against the cluster or a model. */}

# Runbook Skills and Guarded Remediation

**Milestone:** The system diagnoses, requests, waits for approval, fixes, verifies and records.

<Slides src="decks/m8-guarded-remediation.html" title="M8 — Runbook Skills and Guarded Remediation" />

## The job — from "find it" to "fix it" without handing over the keys

Marcus owns the product-catalog service. After the last review he said: "Your agent found the bad release in four minutes. A person took another twenty to roll it back, because it was a Friday and nobody wanted to type `kubectl` (the Kubernetes command line) with a sale coming. Can it do the rollback? And what stops it from doing something else?"

That is the whole module. (The **agent** is the headless Claude Code run that reads the shop's data through allowed commands. A **skill** is a short written procedure the agent loads and follows. A **hook** is a small script that runs before each command the agent tries and can refuse it.) The agent already reads telemetry, the **change ledger** (the log of every deploy and configuration change, from module 3) and past incidents. Marcus asks for a write. The answer is not "give the agent write access". The answer is a path that a change must walk: the agent can start it, a person has to approve it, and a different identity (a separate account with its own rights) does the work and checks the result.

This module needs the shop and the change ledger from module 3, the read-only agent identity (the account the agent runs as, which can read and not write), the agent wrapper from module 4 (the command that starts a run within set limits) and the root cause work from module 6. If you skipped them, run `make catch-up-m8` from the `labs/aiops-lab` folder. It rebuilds that starting state.

One analogy carries this lesson. Picture a restaurant. The waiter (the agent) writes the order, but only from the menu. The manager signs the ticket for exactly that order. The kitchen (the **executor**, the separate program that runs an approved fix) cooks it with its own keys, and the waiter has no key to the kitchen. Before a plate leaves, someone tastes it. If the dish is wrong, the kitchen stops and calls the manager. It does not cook a different dish on its own.

```mermaid
flowchart LR
  A[Agent: diagnoses and requests] --> R{Registry: listed? parameters in range?}
  R -- refused --> X[Audit record]
  R -- accepted --> P[Person: dry-run, then approve]
  P --> E[Executor: its own identity]
  E --> V{Verify}
  V -- pass --> X
  V -- fail --> S[Stop and escalate]
  S --> X
```

## Runbook as a skill — the recipe card

A recipe card says when to cook the dish, when not to, what you need on the counter first, how to taste it, and what to do if it goes wrong. A **runbook** is that card for an operational fix. The change here is small and important: you write the runbook as a skill, a folder with one `SKILL.md` file (the six parts below) that the agent loads when the task matches its description.

A runbook skill has six parts: when it applies, when it does not, preconditions, the exact request, how to verify, and what to do if verification fails. People skip "does not apply" and the failure part, and they matter most. An agent that only knows when a rollback fits will propose one for every slowdown. In the lab you complete a rollback runbook from a template with three gaps, and a check refuses it until each gap is filled.

The skill does not contain the command that changes the cluster. It tells the agent how to **ask**. The command lives where the agent cannot edit it.

## The registry — the menu

A waiter cannot order a dish that is not on the menu, or fifty portions of it. The **runbook registry** is that menu. It is one file, `remediation/registry.json`, owned by the platform team, not by the agent. Each entry names the runbook, its parameters and their ranges, its risk, and what it does on failure.

Three checks run when a request arrives. The runbook must be listed. Every parameter must be in range: a service from a short list, a revision number from 1 to 1000. And the preconditions the registry can verify itself must hold. For the rollback, the revision must equal the last good revision the change ledger recorded for that service. An agent that invents a revision is refused with the ledger's own number in the message.

Two refusals are different in kind, and you will see both in the lab. The registry refuses a **request** outside the menu. Kubernetes refuses an **identity** that has no right to act. The first protects you from a wrong question, the second from a wrong answer.

## Dry-run, approval and the executor — the manager's signature and the kitchen's keys

A request is only a ticket. Nothing has run. A person reads it with a **dry-run**: the exact commands the executor would run, the preconditions with their results, how the result will be verified, and what happens on failure. Nothing changes.

Then the person **approves**. An approval is bound to the exact parameters. The approval record holds a fingerprint (a hash) of the runbook and its parameters, and a fingerprint of the plan, which includes the commands and the verification. If a parameter changes after approval, or the registry's plan for that runbook changes, the executor refuses. An approval for "roll back product-catalog to revision 3" cannot be reused for revision 2, for the cart service or for a different runbook. It is also single use.

The executor has a separate Kubernetes identity: a ServiceAccount (an account for a program) that can patch (edit) Deployments, the objects that run a service's pods, and nothing else. The agent's identity can only read. The agent holds no credential that could change the cluster. Every change the executor makes is written to the change ledger, with the executor as the actor. The audit record then answers four questions: who asked, who approved, what ran, and what the result was.

One limit to state plainly. On a laptop, the agent and the executor run as the same user, so a file permission is not a boundary. What stands in the lab is the Kubernetes identity, the hook and the fingerprint checks. In production the request goes through a queue or a ticket system (module 9), and the executor runs where the agent cannot reach.

## Verification and failure — tasting before it leaves the kitchen

A fix is not done when the command returns, because a command can succeed and the service stay broken. Two cases in this lab show it. The bad release of `product-catalog` ships with a fault switch built into the lab shop (the `productCatalogLockContention` flag), so a rollback that only reverts the Deployment would leave the slowdown in place. The registry knows that pairing, so the rollback runbook turns the switch off and then rolls back, and the approver sees both steps in the dry-run. The second case is a wrong fix: a restart for a problem a restart cannot touch.

So the executor verifies with the same measure a person would use. All pods of the Deployment (the running copies of the service) report ready, and a timed probe, a real test request through the shop's front door, answers inside its limit. The probe is a real request, not a status field. It is retried for a minute while pods settle.

When verification fails, the executor does three things and nothing else. It stops. It writes an **escalation**: what was requested, who approved it, what ran, what verification saw, and the state of the cluster. And it records the failure in the audit file. It does not try the next runbook or undo its own change without a person deciding. The lab shows this with `failedReadinessProbe`, a second fault switch that makes the cart service report itself not ready. The agent, which cannot see switch state, asks for a restart. The restart runs, verification fails, the executor stops and escalates. Only then does a person approve `runbook-flag-off`, and the same verification passes.

The skill carries the same rule on the agent's side: when verification fails, stop and escalate. A wrong fix that the system catches costs minutes. A chain of automatic follow-up fixes costs an outage.

## Two locks and a stop button — the hook, the identity and the kill switch

Suppose someone asks the agent to delete a pod "so a new one starts". Two separate layers answer. Back in the restaurant: the head waiter reads every slip before it goes through the pass and tears up any that is not a dish. That is the hook. Separately, the kitchen door opens only to a cook's key. That is the permission system. If the head waiter is off duty, the waiter still cannot open the door.

The first layer is the hook, which Claude Code (the tool the agent runs in) runs before every tool call. The pre-tool hook of this course allows `kubectl get`, `describe`, `logs` and `top`, and refuses every other `kubectl` verb before it runs.

The second is **Kubernetes RBAC**, the permission system of the cluster. Turn the hook off for one run and the same `kubectl delete pod` reaches the API server (the cluster's front door for every request) with the agent's own identity. The answer is `Forbidden`, because that account has no permission to delete. Neither lock replaces the other. The hook fails if someone edits it. RBAC fails if someone grants a broad role. You want both, and you want to have seen each one say no.

The **kill switch** is the stop button on the kitchen line. It is a file, `runs/m8/KILL`. While it exists, the executor refuses to run anything, even an approved request, and a new request is recorded as held instead of pending. A person removes the file and held requests return to pending, still needing approval. Decide in advance who may pull it and who may release it. Pulling it must take one command and no permission.

## Fixing by pull request — a different case

Not every fix should be a live action. Think of a building made from blueprints. If the fault is in the blueprint, mending the wall by hand does not last: the next time the builders rebuild from the blueprint, your repair disappears. In the platform, Git is the blueprint and a **sync** tool rebuilds the cluster from it. If the cause is a value in Git, the safest fix is a reviewed commit through the normal deployment path. A live rollback leaves the cluster different from Git (that gap is **drift**), and the next sync undoes your fix or hides the gap. The Deep Dive covers when to choose a pull request over a runbook.

## It comes back later

The registry, the audit file and the executor identity are the base of the next modules. Module 9 replaces the request file with a ticket in an ITSM stub (a small local copy of a service-desk tool), so the approval is a change record. Module 10 runs this agent without a person watching. Module 11 governs the whole path.

## Sources

- [Claude Code hooks reference: PreToolUse hooks and permission decisions](https://code.claude.com/docs/en/hooks)
- [Claude Code permissions: allow rules and permission modes](https://code.claude.com/docs/en/permissions)
- [Kubernetes documentation: Using RBAC Authorization (Role, RoleBinding, ServiceAccount)](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

## 60-second recap

:::tip[60-second recap]

- A runbook becomes a skill with six parts. The two that matter most are "when it does not apply" and "if verification fails".
- The registry is the menu: a listed runbook, parameters inside their range, and preconditions the registry checks itself, such as the revision matching the ledger.
- Dry-run shows what would run. Approval is bound to the exact parameters and plan.
- The executor has its own identity and records every change in the ledger. The agent's identity can only read.
- Verification measures the symptom, not the command. A failed check stops the executor and escalates; it never chains another fix.
- Two denials, two meanings: the registry refuses a wrong request, Kubernetes refuses a wrong identity. The hook sits in front.
- The kill switch is one command, and a request made while it is on is held.

:::

For the lab: complete the rollback runbook, trip the bad release, let the agent request the rollback, dry-run and approve it, and watch the executor run and verify. Then trip `failedReadinessProbe`, watch a wrong fix fail verification and escalate, and approve the flag runbook. End with the two denials and the kill switch.

You will meet this again in modules 9, 10 and 11.
