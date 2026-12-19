# Deep Dive: Agents as services

:::note[Where this picks up]

This page starts where the lab ended: a receiver that starts `bin/operator`, with limits, a hand-off and a plugin. If you ran the core lab, `runs/m10/jobs.jsonl` and at least one run folder exist and the commands below read them. If you did not, they print nothing or an error about a missing file, and the page still reads on its own.

:::

The receiver in the lab is a shell script around a command. It works. It also has four properties that an enterprise will ask about: it runs on one machine, it is started as a process by a person, its permissions are a list of strings, and its results are text files. Each way of running agents as a service changes some of those four. This page says which, and when the change is worth the new part.

## What a wrapper script cannot tell you

Think of a delivery van with a handwritten log. It carries the parcels, and the log is enough while there is one van. When there are twenty vans and an auditor, you need a dispatch system: who drove, what route, what happened to the parcel. The log is not wrong. It does not scale to the questions.

Start with what your wrapper already reads. The agent command prints one JSON result per run, and the lab's wrapper uses a few fields of it. Read them from a finished run.

```bash
jq '{is_error, subtype, num_turns, total_cost_usd}' runs/m10-<time>/agent-result.json
```

[ Expected output ]
```text
{
  "is_error": false,
  "subtype": "success",
  "num_turns": 14,
  "total_cost_usd": 0.21040679999999998
}
```

Observe: the run folder is the one `make jobs` showed for your finished job (use its name in place of `runs/m10-<time>`). A wrapper in any language can do this, and it has to know the field names of one tool's output. An SDK returns the same facts as typed messages, and an agent API returns them as a documented response. That is the first thing a library gives you: the parsing is somebody else's job to keep correct.

The receiver also keeps its own record of every job, one line per event. This is the data a service would send to a metrics system.

```bash
jq -s 'map(select(.event=="finished")) | map({job, state, reason})' runs/m10/jobs.jsonl
```

[ Expected output ]
```text
[
  {
    "job": "job-001",
    "state": "done",
    "reason": null
  },
  {
    "job": "job-003",
    "state": "handed-off",
    "reason": "no answer.json: the run hit its time, turn or budget limit, or failed"
  },
  {
    "job": "job-004",
    "state": "handed-off",
    "reason": "no answer.json: the run hit its time, turn or budget limit, or failed"
  },
  {
    "job": "job-003",
    "state": "handed-off",
    "reason": "no answer.json: the run hit its time, turn or budget limit, or failed"
  },
  {
    "job": "job-004",
    "state": "handed-off",
    "reason": "no answer.json: the run hit its time, turn or budget limit, or failed"
  }
]
```

Observe: one line per finished job, with a state and a reason; your list holds your own jobs, and a job number appears again after a receiver restart. States and reasons are already countable. The hand-off rate per week is the number a platform team would put on a dashboard first.

## Four ways to run the same agent

```mermaid
flowchart TB
  S[Shell wrapper: bin/operator] --> L[Library: Agent SDK in your service]
  L --> H[Hosted: the vendor runs the loop]
  L --> K[Cluster resource: agent as a Kubernetes object]
```

**The shell wrapper** is what you built. Choose it while one team owns it, one machine runs it, and the allowlist fits in a file. Its limit is the four properties above.

**A library.** The Claude Agent SDK gives the same tools, agent loop and context handling as Claude Code in Python and TypeScript, and it supports hooks, subagents, MCP, permissions, sessions and plugins as code. The permission decision becomes a function you write, so "may this alert's service use this tool at this hour" is code you can test, not a regex in a hook. The cost is a service of your own to deploy and keep updated. One term of use matters for an enterprise: a product built on the SDK authenticates with API keys, not with a personal claude.ai login. Check the same point for the Codex SDK in its current documentation before you plan around it.

**A hosted agent.** Managed Agents runs the agent loop for you in a cloud sandbox, or in a sandbox you host, and you reach it by API. You give up control of where the loop runs and gain someone else running it. It fits when you cannot run a long-lived worker with a sandbox, and the data you send is allowed to leave.

**An agent as a cluster object.** Projects such as kagent describe an agent as a Kubernetes resource that a controller manages, and the A2A protocol (agent to agent) lets one agent call another over HTTP with a published description. The cluster then gives you what it gives any workload: a service account per agent, network policy, audit of the API calls, rollout and rollback. It fits when the platform team already operates everything as manifests and wants agents under the same controls. The cost is a new control plane to learn and keep current.

## Which one, and when

Match the signal to the step.

| What you see | The step it points to |
| - | - |
| Two teams want the same operator and keep copying the folder | The plugin you built. Keep the shell wrapper |
| A permission decision depends on data (service, time, severity) | A library, with the decision as code |
| Runs must happen where you cannot keep a worker, or load is spiky | A hosted agent, after a data review |
| Security wants one identity and one policy per agent, like every workload | An agent as a cluster resource |
| Nobody asked yet | The wrapper |

:::tip[Where you will use this]

- **Choosing a platform for agents at a company.** Write the four properties (where it runs, how it starts, how permissions are decided, how results are recorded) for each option and score them against your real constraints. **Use it when:** a platform review asks "why a script and not a platform", or the reverse.
- **Reviewing a vendor's agent runtime.** Ask which of the four it changes and what you give up in return. **Use it when:** a vendor proposes to run the agent for you and the contract mentions data leaving your network.
- **Planning the first year of the operator.** Start with the wrapper and the plugin, and move one property at a time when a signal in the table appears. **Use it when:** the hand-off rate or the number of teams reaches the point where the wrapper's limits show.

:::
