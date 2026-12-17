# Lesson: Service Topology, Change Data and Agent Tool Choice

**Milestone:** The agent answers a dependency, ownership and recent-change question, and the learner has compared three tool surfaces.

<Slides src="decks/m3-topology-changes-tool-choice.html" title="M3 — Service Topology, Change Data and Agent Tool Choice" />

This module needs the telemetry stack from module 2: the shop, the Collector (the OpenTelemetry service that receives every signal and forwards it), the LGTM pod (one pod that holds Grafana for dashboards, Prometheus for metrics, Loki for logs and Tempo for traces), and the agent's read-only identities. If you skipped module 2, run `make catch-up-m3` from the `labs/aiops-lab` folder. It starts the shop, installs the telemetry stack and makes the identities, and that is the starting state for this module.

## The job — know what depends on what, who owns it and what changed

Dev owns checkout and payment. After last year's outage he said: "Every time something breaks, checkout gets blamed. Half the time someone deployed something else ten minutes earlier. Can the system know what depends on what, and what changed?"

Telemetry tells you that something is wrong and where it hurts. It does not tell you who calls payment, who to phone about shipping, or that currency was deployed at 10:40. Those are three facts of a different kind: **topology** (what depends on what), **ownership** (who is responsible) and **change data** (what changed, and what to go back to). Together we call them **context**. (Later in this module "context" also means the text sent to the model; the lesson says which.) An agent with telemetry and no context can say "checkout is failing". With context it can say "checkout is failing, it calls currency, and currency was deployed twelve minutes ago".

In this module you build all three as small files, then decide how the agent reads them.

## Topology — a map drawn from traffic

Think of two maps of a city. One is the planning department's map of every road ever sanctioned. The other is drawn from GPS traces of phones, so it shows only roads people really drove on last week. Your tracing data is the second kind: what actually talked to what.

When checkout calls payment, the trace holds two spans (timed steps): a **client span** on the caller's side and a **server span** on the callee's side. Tempo, the trace store in the LGTM pod, pairs them and counts one request on an edge from `client` to `server`. It writes the counts into Prometheus as `traces_service_graph_request_total`, with failures in `traces_service_graph_request_failed_total`. Both carry the labels (key-value pairs attached to every metric sample) `client`, `server` and `connection_type`.

```mermaid
flowchart LR
  U[user] --> FP[frontend-proxy]
  FP --> F[frontend]
  F -->|client to server| CO[checkout]
  CO --> P[payment]
  CO --> CU[currency]
  CO --> S[shipping]
  CO --> CA[cart]
  CO --> E[email]
  CO --> FL[flagd]
  CO --> PC[product-catalog]
```

Two details matter when an agent reads this. First, a service that sends no spans of its own still appears, as a **virtual node**: if a client span names a peer and no server span matches, the peer becomes a node, and an untraced caller is named `user`. Second, the processor must see both sides of a call, and all spans of one trace. So a missing edge means "not seen in this window", not "no dependency". A job that calls payment once a day will not appear in a 30-minute window.

### Three maps that disagree — traces, Kubernetes and the CMDB

The trace graph is one source. There are two more, and each is wrong in its own way.

- **Kubernetes** knows what exists: Services, and the pods behind them. It does not know who calls whom. An optional lab section puts the two side by side.
- **The service catalogue** lists the services you run, with a tier and a short description. Teams keep it by hand.
- **The CMDB** (configuration management database) holds facts about each service, such as its owner. It is useful only if every fact carries **where it came from and the date it was last verified**.

Take the register of a housing society. "Flat 304: Mr Rao" was true on the day someone knocked on the door. A year later it may be a different family. A good register records the date next to every name. In the lab, the register says shipping belongs to a team that was disbanded. You will see the helper flag it, correct the record, and see the date change.

The working rule for the whole module: **every fact the agent receives has a source and an age.** The topology file records when it was generated. The CMDB records `last_verified`. The change ledger records the time of every change.

## Change data — the ledger and the last good revision

Priya's first question on any incident is "what changed?" A rollout shows up as a Kubernetes event, and the Collector already puts those events in Loki. But an event does not say who did it, why, or what to go back to.

Think of the watchman's logbook at the gate of a housing society. Every visitor is written down: the time, the flat, the purpose. When the water stops, the first thing anyone asks is what the logbook says about the plumber. A **change ledger** is that logbook for your platform. One line for each deploy or configuration change, with the time, the service, what was done, who did it, and the **last good revision**.

The last good revision is the Deployment revision that was running just before the change. Kubernetes keeps revisions of a Deployment (`kubectl rollout history` lists them), and `kubectl rollout undo` can return to one. If the ledger records that number at the moment of the change, a rollback in module 8 needs nobody's memory. "Good" here only means "was serving before this change". Module 8 verifies it before it acts.

Who writes the ledger matters: a ledger a person fills in afterwards is the first thing forgotten. In the lab the change goes through a small wrapper, `bin/change`, which reads the revision, runs the command and writes the line. In a real platform the record comes from your deploy tool: a GitOps sync history, a CI pipeline or a change request.

## How an agent works — one recorded run

An agent is an AI language model, the model, that can call tools and act on what they return. Think of a new colleague on the on-call rota. You ask a question. They look something up, read what came back, and either look up something else or answer. An agent runs the same loop: the model reads the question, asks for a tool call, the tool returns a result, and the model reads that and either calls again or answers. Limits end it: turns, time and budget.

The recorded run from module 2, `runs/recorded/m2-cartFailure`, shows it in small. It took 3 turns: one Prometheus query through the Grafana tool, the result, and the answer in the required format. It reports 46,112 input tokens (the pieces of text sent to the model; a token is roughly three quarters of a word) and 626 output tokens (the text the model wrote back), in 10 seconds, for $0.0695. Only one data tool call, yet a large input count, because every turn sends the instructions, the tool descriptions and everything said so far to the model again.

## Tool surfaces — CLI helper, HTTP API, MCP and browser

When the agent must answer "what calls payment, and what changed in the last hour?", you can give it the ability in several ways. The choice decides what it costs, how much you control, and how much work you do. Think of getting a document from a government office.

- A **counter with a fixed form**. There are few options, and a clerk checks the form. That is a **command-line helper**: a small script with explicit arguments, a timeout, a short JSON result and a clear exit code.
- A **letter in the department's own format**. You can ask for anything their rules allow, but you must know the format, and nobody checks it for you. That is an **HTTP API**.
- A **help desk that first hands you a menu card** listing every counter and how to ask. That is **MCP**, the Model Context Protocol. The menu card is read at every visit.

```mermaid
flowchart LR
  A[Agent] -->|Bash: ctx| C[CLI helper]
  C --> F[context files]
  A -->|Bash: curl| G[Grafana API]
  A -->|MCP tools| M[mcp-grafana]
  M --> G
  G --> D[Prometheus and Loki]
```

The menu card is the cost you will measure. Each tool an MCP server offers has a name, a description and an input schema, and the agent carries all of them in the model's context, the text it is sent on every turn, on every run, whether it uses them or not. `mcp-grafana` has many tool groups. Some are off by default, `--enabled-tools` turns one on, and `--disable-write` skips the tools that change things. The course loads five groups: search, datasource, prometheus, loki and tempo. You measure the cost in the lab. 

### MCP in brief, and what the 2026 revision changes

MCP is a protocol, a fixed set of rules for the messages two programs exchange. Its messages use JSON-RPC, a standard format for asking another program to run a named function and send back the result. They pass between a host (the AI application), a client inside it, and servers. Servers offer tools, resources and prompts. The current revision is 2026-07-28, which follows 2025-11-25. For a person who operates it, four changes matter:

- **No handshake and no session.** The `initialize` step is gone, and every request carries its protocol version and capabilities. Servers must answer `server/discover` to say what they support.
- **Caching hints.** Results such as `tools/list` carry a `ttlMs` and a `cacheScope`, and servers should return tools in a fixed order, which helps the prompt cache: the model provider stores the start of a request it has seen before, so an identical start costs less and arrives faster next time.
- **Extensions.** Tasks (long-running work) moved out of the core into an optional extension, agreed between client and server.
- **Trust.** Clients must treat tool annotations as untrusted unless the server is trusted, and there should always be a human in the loop who can deny a tool call.

Which revision `mcp-grafana` speaks is something you read from the server, not assume: `make check-mcp` prints the protocol version it negotiated. The lab's check asks for 2025-11-25 and `mcp-grafana` 2.7.0 answers with 2025-11-25, one revision behind the one described above; the check still performs the `initialize` handshake.

### Restrict the agent to an allowlist of reads

Claude Code checks permission rules in the order deny, then ask, then allow, and the first match decides. To let the agent run the read helper and nothing else, you add one rule, `Bash(ctx *)`. The space before the star is part of the rule: `Bash(ctx *)` does not match `ctx-edit`, but `Bash(ctx*)` would. The docs also warn that Bash rules which constrain arguments are fragile. So the rule is one layer, the hook (a small script Claude Code runs before every tool call, built in module 2) that allows only the four read commands (`ctx calls`, `ctx depends`, `ctx owner` and `ctx changes`) and narrow GET requests to the Grafana data source proxy is the second, and the read-only identities are the real boundary. `ctx-edit`, the write command, is for people.

### UTCP and the browser

UTCP, the Universal Tool Calling Protocol, is an alternative idea. Its site says you describe your existing endpoints in a JSON **manual**, and the client then calls them directly over their own protocol, with no wrapper server in between. It has no core lab, because this course's agent tools speak MCP and the shell. An optional section writes one manual and calls it. The **browser** is the fourth surface, for a console that has no API. You meet it in module 9.

How to choose, in short:

- A bounded question you ask again and again: a CLI helper. You own the output, and it is small.
- Open-ended reading of a system with a documented API: HTTP through a read-only identity, or MCP.
- Many tools, several agents, a vendor server that already exists: MCP, with only the groups you need.
- A console with no API: the browser.

## Sources

- [Grafana Tempo: service graphs](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/)
- [MCP specification, revision 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [MCP key changes since 2025-11-25](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [mcp-grafana: tools, flags and setup](https://github.com/grafana/mcp-grafana)
- [Claude Code: configure permissions](https://code.claude.com/docs/en/permissions)
- [UTCP: universal tool calling protocol](https://www.utcp.io/)

## 60-second recap

:::tip[60-second recap]

- Context is topology, ownership and change data. Every fact needs a source and an age.
- Matched client and server spans become `traces_service_graph_request_total`. A missing edge means "not seen", not "not a dependency".
- A CMDB fact without a `last_verified` date is a guess.
- Events say that something changed. The ledger says what to go back to.
- Every agent turn resends the tool descriptions, so a loaded MCP server costs something on every run.
- A CLI helper gives control, HTTP gives reach, MCP gives a shared standard. Allowlist plus hook, with the read-only identity as the boundary.

:::

For the lab: build the topology file from the service graph, record the bad deploy in the ledger, ask the same question through a CLI helper, an HTTP call and MCP and compare the cost, then add the read helper to the allowlist and ask the agent about checkout.

You will meet this again in modules 5, 6, 8 and 9.
