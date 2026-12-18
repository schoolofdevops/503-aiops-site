# Lesson: Runbook Skills and Guarded Remediation

{/* DRAFT: authored offline on 2026-12-18. Nothing here has run against the cluster or a model. */}

# Runbook Skills and Guarded Remediation

**Milestone:** The system diagnoses, requests, waits for approval, fixes, verifies and records.

## The job — from "find it" to "fix it" without handing over the keys

Marcus owns the product-catalog service. After the last review he said: "Your agent found the bad release in four minutes. A person took another twenty to roll it back, because it was a Friday and nobody wanted to type `kubectl` with a sale coming. Can it do the rollback? And if it can, tell me what stops it from doing something else."

That is the whole module. The agent already reads telemetry, the change ledger and past incidents. Marcus asks for a write. The answer is not "give the agent write access". The answer is a path that a change must walk, where the agent can start it, a person has to approve it, and a different identity does the work and checks the result.

This module needs the shop, the change ledger and the read-only agent identity from module 3, the agent wrapper from module 4 and the root cause work from module 6. If you skipped them, run `make catch-up-m8` from the `labs/aiops-lab` folder. It rebuilds that starting state.

One analogy carries this lesson. Picture a restaurant. The waiter (the agent) writes the order, but only from the menu. The manager signs the ticket for exactly that order. The kitchen (the executor) cooks it with its own keys, and the waiter has no key to the kitchen. Before a plate leaves, someone tastes it. If the dish is wrong, the kitchen stops and calls the manager. It does not cook a different dish on its own.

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

A recipe card says when to cook the dish, when not to, what you need on the counter first, how to taste it, and what to do if it goes wrong. A **runbook** is that card for an operational fix. Teams already have them as wiki pages. The change here is small and important: you write the runbook as an **agent skill**, a folder with one `SKILL.md` that the agent loads when the task matches its description.

A runbook skill has six parts. When it applies. When it does not apply. Preconditions. The exact request. How to verify. What to do if verification fails. The two parts people skip are the "does not apply" part and the failure part, and they matter most. An agent that only knows when a rollback fits will propose one for every slowdown. In the lab you complete a rollback runbook from a template with three gaps, and a check refuses it until each gap says something concrete.

Notice what the skill does not contain: the command that changes the cluster. The skill tells the agent how to **ask**. The command lives somewhere the agent cannot edit. That split is the point of the next section.

## The registry — the menu

A waiter cannot order a dish that is not on the menu, and cannot order fifty portions of it. The **runbook registry** is that menu. It is one file, `remediation/registry.json`, owned by the platform team, not by the agent. Each entry names the runbook, the parameters it takes, the range of each parameter, its risk, and what it does on failure.

Three things happen when a request arrives. The registry checks the runbook is listed. It checks every parameter against its range: a service from a short list, a revision number from 1 to 1000. And it checks the preconditions it can verify itself. For the rollback, the revision in the request must equal the last good revision the change ledger recorded for that service. An agent that invents a revision, or reads the wrong line of the ledger, is refused with the ledger's own number in the message.

Two refusals are different in kind and you will see both in the lab. The registry refuses a **request** that is outside the menu. Kubernetes refuses an **identity** that has no right to act. Do not treat them as one control. The first protects you from a wrong question. The second protects you from a wrong answer.

## Dry-run, approval and the executor — the manager's signature and the kitchen's keys

A request is only a ticket. Nothing has run. A person reads it with a **dry-run**: the exact commands the executor would run, the preconditions with their results, how the result will be verified, and what happens on failure. Nothing changes during a dry-run.

Then the person **approves**. An approval is bound to the exact parameters. The approval record holds a hash of the runbook and its parameters, and a hash of the plan, which includes the commands and the verification. If a parameter changes after approval, or the registry's plan for that runbook changes, the executor refuses. An approval for "roll back product-catalog to revision 3" cannot be reused for revision 2, for the cart service or for a different runbook. It is also single use, and it can carry an expiry.

The **executor** is a separate program with a separate Kubernetes identity, a ServiceAccount that can patch Deployments and nothing else. The agent's identity can only read. Even if the agent's request file were edited, the agent has no credential that could change the cluster. Every change the executor makes goes through the change ledger from module 3, with the executor as the actor. The audit record then answers four questions without anyone's memory: who asked, who approved, what ran, and what the result was.

One limit to state plainly. On a laptop, the agent and the executor run as the same user, so a file permission is not a boundary. What stands in the lab is the Kubernetes identity, the hook and the hash checks. In production the request goes through a queue or a ticket system, which is module 9, and the executor runs where the agent cannot reach. Say that plainly in your own design review.

## Verification and failure — tasting before it leaves the kitchen

A fix is not done when the command returns. A command can succeed and the service can stay broken. Two things in this lab show it. The bad release of `product-catalog` ships with a switch (the `productCatalogLockContention` flag), so a rollback that only reverts the Deployment would leave the slowdown in place. The registry knows that pairing, and the rollback runbook turns the switch off and then rolls back, so the person who approves sees both steps in the dry-run. The second case is the wrong fix: a restart for a problem a restart cannot touch.

So the executor verifies with the same measure a person would use. All pods of the Deployment are ready, and a timed probe through the shop's front door answers inside its limit. The probe is a real request, not a status field. It is retried for a minute, because pods take time to settle.

When verification fails, the executor does three things and nothing else. It stops. It writes an **escalation**: what was requested, who approved it, what ran, what verification saw, and what state the cluster is in. And it records the failure in the audit file. It does not try the next runbook, and it does not roll its own change back without a person deciding. The lab shows this with `failedReadinessProbe`, a flag that makes the cart service report itself not ready. The agent, which cannot see flag state, asks for a restart. The restart runs, verification fails, the executor stops and escalates. Only then does a person approve `runbook-flag-off`, and the same verification passes.

The skill carries the same rule on the agent's side: when verification fails, stop and escalate, and do not ask for another runbook on your own. A wrong fix that the system catches costs minutes. A chain of automatic follow-up fixes costs an outage.

## Two locks and a stop button — the hook, the identity and the kill switch

Suppose someone asks the agent to delete a pod "so a new one starts". Two separate layers answer.

The first is a **hook**: a small script that Claude Code runs before every tool call and that can refuse it. The pre-tool hook of this course allows `kubectl get`, `describe`, `logs` and `top`, and refuses every other `kubectl` verb before it runs. The refusal is written into the run's tool log, so you can show it to a reviewer.

The second is **Kubernetes RBAC**, the permission system of the cluster. Turn the hook off for one run and the same `kubectl delete pod` reaches the API server with the agent's own identity. The answer is `Forbidden`, because that ServiceAccount has no `delete` verb. Neither lock replaces the other. The hook fails if someone edits it. RBAC fails if someone grants a broad role. You want both, and you want to have seen each one say no.

The **kill switch** is the stop button on the kitchen line. It is a file, `runs/m8/KILL`. While it exists, the executor refuses to run anything, even an approved request, and a new request is recorded as held instead of pending. A person removes the file and held requests return to pending, still needing approval. Decide in advance who may pull it and who may release it. The switch is only useful if pulling it takes one command and nobody has to ask permission first.

## Fixing by pull request — a different case

Not every fix should be a live action. If the cause is a value in a Git repository, the safest fix is a reviewed commit that goes through the normal deployment path. A live rollback leaves the cluster different from what Git says, and the next sync undoes your fix or hides the drift. The Deep Dive covers when to choose a pull request over a runbook and how an agent opens one without merging it.

## It comes back later

The registry, the audit file and the executor identity are the base of the next modules. Module 9 replaces the request file with a ticket in an ITSM stub, so the approval is a change record. Module 10 runs this agent without a person watching, which makes the kill switch and the verification step the only things in the room. Module 11 governs the whole path: who may approve what, and what a regulator can read afterwards.

## Sources

- [Claude Code hooks reference: PreToolUse hooks and permission decisions](https://code.claude.com/docs/en/hooks)
- [Claude Code permissions: allow rules and permission modes](https://code.claude.com/docs/en/permissions)
- [Kubernetes documentation: Using RBAC Authorization (Role, RoleBinding, ServiceAccount)](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

## 60-second recap

:::tip[60-second recap]

- A runbook becomes an agent skill with six parts. The two that matter most are "when it does not apply" and "if verification fails".
- The registry is the menu: a listed runbook, parameters inside their range, and preconditions the registry checks itself, such as the revision matching the ledger.
- Dry-run shows what would run. Approval is bound to the exact parameters and plan, and is single use.
- The executor has its own identity and records every change in the ledger. The agent's identity can only read.
- Verification measures the symptom, not the command. A failed check stops the executor and escalates; it never chains another fix.
- Two denials, two meanings: the registry refuses a wrong request, Kubernetes refuses a wrong identity. The hook is a third layer in front.
- The kill switch is one command, and a request made while it is on is held.

:::

For the lab: complete the rollback runbook, trip the bad release, let the agent request the rollback, dry-run and approve it, and watch the executor run and verify. Then trip `failedReadinessProbe`, watch a wrong fix fail verification and escalate, approve the flag runbook and see it recover. End with the two denials and the kill switch.

You will meet this again in modules 9, 10 and 11.
