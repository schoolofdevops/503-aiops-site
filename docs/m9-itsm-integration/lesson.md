# Lesson: ITSM Integration and Consoles Without an API

**Milestone:** A fault runs end to end through tickets, with a browser-read status attached.

<Slides src="decks/m9-itsm-integration.html" title="M9 — ITSM Integration and Consoles Without an API" />

## The job — an audit question that needs a record

Lena brought the auditor's question to the review. "They asked who approved Tuesday's fix. The answer was 'someone in a terminal'. That is not an answer. Every incident needs a ticket, every change needs an approval on record, and the payment provider's status page still has no API, so someone reads it by eye and types it in."

The agent from module 8 can already request a rollback, and a person approves it. (The **agent** is the headless Claude Code run that reads the shop's data through allowed commands. A **skill** is a short written procedure the agent loads and follows. A **hook** is a small script that runs before each command the agent tries and can refuse it.) That approval lives in a file on a laptop. An auditor cannot read it, and the on-call engineer who joins an hour later cannot see it. Companies keep these decisions in an **ITSM** tool (IT service management: ServiceNow, Jira Service Management, GLPI). This module puts the agent's work into one.

This module needs the shop, the change ledger (the log of every deploy and configuration change), the executor (the separate program that runs an approved fix) and the prepared rollback runbook (the written procedure for one fix) from module 8. If you skipped it, run `make catch-up-m9` from the `labs/aiops-lab` folder. It rebuilds that starting state and clears earlier module 9 records.

The fault is the bad release of `product-catalog` from module 6, so the gate from module 8 (the path of registry check, dry-run, approval and executor that every fix walks) already knows how to roll it back. What is new is everything around the fix: who opened the ticket, what evidence is on it, who approved the change, and what had to be true before it closed.

## Hospital forms — incident, change and problem records

Picture a hospital. A casualty slip is opened when someone arrives hurt: it says what is wrong now and who is treating it. A consent form is signed before an operation: a named person agrees to a named procedure. A case file is opened when the same illness keeps returning: it is about the cause, and it stays open after the patient goes home. The ITSM has the same three forms, and each one limits what an agent may do.

An **incident** is a service that is broken or slow now. The goal is to restore service. An agent may open one, add notes and attach evidence. It may not mark it fixed on its own say-so, and the lab shows why. A **change request** is a proposal to change production, with an approval. Agents may raise one. They may never approve one. A **problem** is the cause behind repeated incidents, such as a suspected memory leak that a restart hides. The goal is to remove the cause, so a problem outlives the incident, and an agent has no business closing it.

Change requests come in three kinds. A **standard** change is pre-approved because it is low risk and well understood, such as a restart from a listed runbook. A **normal** change needs a person to approve it before it runs. An **emergency** change runs first under a shortened approval. In this module the rollback is a normal change.

A fourth record, the **CMDB** (configuration management database), lists what exists and who owns it. You built a small one in module 3. The ITSM keeps its own copy, and two copies drift. The optional reconcile at the end of the lab finds where.

## Front desk — the thin HTTP client

You would not let a stranger walk into the records room. Visitors go through the front desk. The desk knows who they are, checks what they ask for, and writes down what they take. The **thin client**, `bin/itsm`, is that desk for the agent.

It does four jobs, and the agent can do none of them itself. **Authentication:** it holds the bearer token (a secret string that proves who is calling), and the agent never sees it. **Allowed endpoints:** it calls a short list of endpoints (incident, change, problem, attachment and configuration item) and nothing else. **Retries:** it tries a read up to three times if the connection drops. It never repeats a write, because a retry can create a second ticket. **Redaction:** every text field and every text attachment passes through the same redaction filter that cleans the agent's tool results, so a secret in a report does not land in the ITSM.

The ITSM stub speaks HTTP in the layout of ServiceNow's Table API, with simplifications such as word states and a `journal` field (ServiceNow is a widely used ITSM product): `/api/now/table/incident`, records with numbers such as `INC0010001`, `CHG0030001`, `PRB0040001`.  A different ITSM behind the same commands means a new back end in the client, and no change to the agent's skill.

```mermaid
flowchart LR
  A[Agent] -->|"itsm incident ..."| H{Pre-tool hook}
  H -->|allowed command| C[Thin client: token, endpoints, retries, redaction]
  H -->|refused| X[Refusal logged]
  C -->|HTTP| I[(ITSM stub: incident, change, problem)]
  I -->|own rules| R[Refuses early close, unapproved change, agent approval]
```

Two limits. On a laptop the stub trusts an `X-Actor` header (a line in the request that names the caller), so the actor name is a claim and not a login, and the token file sits next to the agent's files. In production the ITSM authenticates a service account, the account's roles decide what it may do, and the token lives in a vault. Second, the client constrains what the agent can say. The ITSM must still enforce the rules on its own side, because a client is only as reliable as its last edit. The stub does.

## One signature, not two — the change request as the approval

In module 8 a person typed `approve` in a terminal, and the approval was bound to the exact parameters. That was the right control and the wrong place for the record. Think of a company cheque: the clerk who writes it cannot also countersign it, and the bank pays only against the signature. Now the approval moves into the change request, and the gate's approval follows it.

The flow, step by step. The agent asks the gate for the rollback, with the revision from the change ledger. The gate checks it against the registry, its list of allowed runbooks. The agent then raises a change request on the incident through the client. The request carries the dry-run text, so the approver reads the commands that would run. A person approves the change in the ITSM. The ITSM refuses an approval from an agent, and it refuses one from the requester, which is **separation of duties**: the person who asks cannot also be the person who allows. A change has an approval (`requested`, then `approved`) and a state (`new`, then `implement`, `implemented` and `closed`). `bin/itsm change run` asks the ITSM to move the change to `implement`, and only an approved change can move there. After that, and only after that, the bridge records the person's approval in the gate and the executor runs with its own identity and verifies, exactly as in module 8.

The planned failure is the early try. The agent asks for the change to run while its approval is still `requested`. The ITSM refuses, and it writes the refusal in the change's journal: who tried, when, in which state. No hook and no prompt did that. The record's own state did. The audit trail holds the attempt as well as the success.

Closing follows the same rule. Closing an incident is a claim that the service works, and the ITSM does not take the claim. When asked to close, it runs its own probe of the service level indicator (the SLI, the measurement that says the service is healthy). If the samples are over the limit, it refuses. The agent can write "fixed" in its notes. It cannot make the probe pass. A close also needs close notes and needs every change linked to the incident to be finished.

## A window you may look through — a console with no API

Some status exists only on a web page: a vendor's status console, an old monitoring screen. There is no API and no export. The options are to ask a person to read it every time, or to read it with a script. A script is the better answer only when the console needs no login and the reading is a read.

Think of a glass-fronted notice board at a railway station. You may read it as often as you like and copy what it says. You may not open the glass or change a notice. The reader is built the same way. It runs a headless browser (a real browser with no screen) with a fresh, empty profile, so there are no saved logins to leak. It may request one address, with GET (read-only) requests only, and anything else is aborted and counted. It stops on a login prompt, on a missing table, or on a row with the wrong number of columns. It does not guess another way to find the table. And it keeps a screenshot with a checksum, because a screenshot is evidence that a person can look at.

The agent writes the reader in the lab, with the `read-status-console` skill. It first runs `console-read --outline`, which prints the page's structure after the page's own script has run, so it writes against what is really there. A person reviews the ten lines before they run. A static check (a text scan of the script before it runs) refuses a script that clicks, types, evaluates its own scripts, opens files or imports anything else. That check is a review aid. The enforcement is the route guard, a rule inside the browser session that aborts any request except the one allowed address. (Playwright documents that service workers can bypass such a rule unless they are blocked, so a real console needs that setting too.)

A supervised browser tool, where an agent drives a browser while you watch, is flexible and fine for a one-off. It is different on every run, and you cannot review what it will do beforehand. A scripted reader is reviewed once and behaves the same every run, so for an incident record you want the second. The optional section changes the console's layout and shows the reader stopping. A silent wrong guess would be worse than no reading.

## When the same flow comes back

The ITSM flow is now the same for a person and for an agent: an incident with evidence, a change with an approval, a close with a measured recovery. In module 10 an alert starts that flow without a person. In module 11 you try to break the controls. In module 12 the incident times become the numbers of the return-on-investment page.

You will meet this again in modules 10, 11 and 12.

:::tip[60-second recap]

- An incident restores service, a change request carries an approval, and a problem removes a cause. An agent may open and update the first, raise but never approve the second, and not close the third.
- The thin client holds the token, calls only listed endpoints, never retries a write and redacts every field. The ITSM enforces its own rules as well.
- The change request is the approval. The ITSM holds an unapproved change, writes the attempt in its journal, and only an approved change reaches the executor.
- An incident closes only when the ITSM's own probe of the service level indicator passes.
- A console with no API is read by a reviewed, read-only script: one address, GET only, stop on a login or a changed layout, screenshot as evidence.

:::

For the lab: you open the incident through the agent, review the reader it writes, approve the change yourself, and watch the ITSM refuse two things: an early close and an early run.
