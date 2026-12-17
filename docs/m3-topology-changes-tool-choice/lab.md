# Lab: Service Topology, Change Data and Agent Tool Choice

{/* DRAFT: not validated live; outputs to be folded by lab-validation */}

# Lab: Give the Agent Topology, Owners and Changes

**Your project gains:** The agent answers a dependency, ownership and recent-change question, and the learner has compared three tool surfaces.

**Time:** about 25 minutes core, on a machine that is not busy. Optional sections: about 6 minutes for trace and Kubernetes topology, about 8 for a second MCP server, about 8 for UTCP.

Dev asked two things: what depends on what, and what changed. In this lab you build the answers as three small files, ask the same question through a command-line helper, an HTTP call and an MCP tool, and then let the agent answer from the helper under an allowlist.

What you prove: the service graph gives you the dependencies, a ledger entry gives you the revision to go back to, a CMDB fact is only as good as its date, and each tool surface has a different cost.

Run every command from the `aiops-lab` folder. The shop and the telemetry stack from module 2 must be running. If they are not, run `make catch-up-m3` first. It starts both and makes the agent's read-only identities.

```
cd 503-aiops-labs/labs/aiops-lab
```

## Before you start

Point `kubectl` at the cluster, and set the namespace once.

```
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

Open Grafana on `localhost:3000`. It runs in the background and starts again if it drops.

```
make grafana
```

Observe: the command returns at once and leaves the port-forward running. If `localhost:3000` does not answer later, `kubectl get pods -n observability` shows whether the LGTM pod is ready.

## Part A: Write the topology file from the service graph

Tempo writes one counter per edge of the service graph. Place some orders so that checkout calls payment, then ask Prometheus how many edges it holds.

```
make orders N=12
bin/tq promql 'count(traces_service_graph_request_total)'
```

Observe: a number above zero. If you see nothing, wait a minute and ask again: the metric appears after Tempo has paired the first spans.

Now the edges themselves. This is the query that `bin/topology` runs, with the window of the last 30 minutes.

```
bin/tq promql 'sum by (client, server) (increase(traces_service_graph_request_total[30m]))'
```

Observe: one line for each pair of `client` and `server`. Find the line where `server=payment`. Its `client` is the caller. You may also see a `user` line: that is a caller that sent no spans of its own, a virtual node.

**Write** the topology file from these counters.

```
bin/topology build
```

Observe: a line that says how many edges and services it found, then one line per edge. The file `context/topology.json` also records `generated_at`, because the agent must know how old the map is.

Ask the helper the two questions Dev's complaint starts with. Predict first: which services call payment, and which does checkout call?

```
bin/ctx calls payment
bin/ctx depends checkout
```

Observe: `checkout` is listed as a caller of `payment`, and the output carries `topology_age_minutes`. An edge missing here means "not seen in the window". Nothing in this file says "never".

## Part B: Record the bad deploy in the change ledger

Before the change, read the revisions that currency has now.

```
kubectl rollout history deployment/currency
```

Observe: the highest revision number is the one running. It is the number the ledger will record as the last good revision.

Run the bad deploy through the wrapper. It lowers the CPU limit of currency to `10m`, waits for the rollout, and writes one line to `context/changes.jsonl`. Read the target first if you like: `make -n bad-deploy` prints the command it runs.

```
make bad-deploy
```

Observe: the last line says `recorded in context/changes.jsonl`, with a last good revision and a new revision that is one higher.

Ask the helper what changed in the last hour.

```
bin/ctx changes 60
```

Observe: one entry for `currency`, with `kind` set to `deploy`, the time, the summary and `last_good_revision`. This is the field a rollback needs.

Compare it with what Kubernetes itself kept. The rollout is also an event in Loki.

```
bin/tq events 10
```

Observe: events such as `ScalingReplicaSet` for currency say that something changed and when. They do not say who did it, why, or which revision to return to. Only the ledger line does.

:::tip[Evidence]

`context/changes.jsonl` holds the proof for this part: a `currency` entry whose `last_good_revision` differs from its `new_revision`.

:::

## Part C: Read the owners, and fix the stale one

Ask for the owner of checkout.

```
bin/ctx owner checkout
```

Observe: `checkout-team`, with a `last_verified` date, a `source`, and `stale` set to `false`.

Predict first: shipping was imported from an old asset register. Will its owner look right?

```
bin/ctx owner shipping
```

Observe: the owner is `logistics-team`, `owner_active` is `false` and `stale` is `true`, with the reason. The CMDB repeats a team that was disbanded, and without the date you could not tell. Dev, as lead of the team that calls shipping, confirms it now belongs to `checkout-team`. A person makes this change, through the one write path, which stamps today's date.

```
bin/ctx-edit verify shipping --owner checkout-team
bin/ctx owner shipping
```

Observe: the owner is `checkout-team`, `last_verified` is today and `stale` is `false`.

## Part D: Fetch one fact three ways

The question is the same each time: what calls payment, and what changed in the last hour? Only the tool surface changes. First look at the cost of the MCP server before any question is asked.

```
make check-mcp
```

Observe: the protocol version the server answered with, the number of tools, and the bytes of their descriptions and schemas. The agent carries those bytes on every run that loads this server. Write the numbers down. The same command makes one read-only query, so it also proves the token works.

Usage note before the first agent run. A module 2 run took 3 turns, 10 seconds and $0.0695. A run here is limited to 12 turns, 240 seconds and $0.75 (set in `bin/operator`). A run that hits a limit is recorded as failed and is not retried. If you have no `claude` or `codex` command, or you hit a limit, use the recorded runs in `runs/recorded/m3-cli`, `m3-http` and `m3-mcp`: `bin/surface-compare` reads them when it finds no run of yours.

**Run** the question through the command-line helper. The agent may use the Bash tool for `ctx` only.

```
SURFACE=cli bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: an answer check that says `valid`, a verdict `answered`, and the cost, tokens and time. Note how few tool calls it needed.

Now the same question through the Grafana HTTP API, with `curl` as the only command.

```
SURFACE=http bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: expect more tool calls than the helper needed, because the agent must write the queries itself. Check whether its answer carries a last good revision.

Last, the same question through the MCP tools of `mcp-grafana`.

```
SURFACE=mcp bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: the input token count is the largest of the three, even if the tool calls are few. That is the menu card.

Put the three side by side. The script reads each run's `answer.json` and `tool-calls.jsonl` and never calls a model.

```
bin/surface-compare
```

Observe: one row for each of `cli`, `http` and `mcp`, with tokens in and out, cost, seconds, turns, tool calls, lines of setup and whether the answer is `correct`. The Grafana surfaces can name callers from the service graph. The ledger is a file and not part of Grafana, so look at which rows carry a last good revision. Your numbers differ from anyone else's: read the order and the size of the gaps, not the exact values.

:::tip[Evidence]

`evals/m3-surfaces.json` holds the proof for this part: tokens, time and lines of setup for all three surfaces, from your own runs.

:::

## Part E: Put the read helper on the allowlist

The agent's allowlist is the file `operator/permissions.json`. Today it lets the agent use the Grafana tools only. Break it first: ask the full question and watch what an agent without the helper can say about owners.

```
RUN_PREFIX=m3 bin/operator "What does checkout call, who owns checkout, and what changed in the last hour? Give the last good revision of any change and the last_verified date of each owner."
```

Observe: the agent can read the service graph, but it has no way to read the CMDB or the ledger. A good agent says `not_enough_evidence` or leaves `owners` and `recent_changes` empty. It does not invent them.

Open `operator/permissions.json` in your editor. This is the one edit. Add the rule `Bash(ctx *)` to the list.

```json
{
  "allow": ["mcp__grafana", "Bash(ctx *)"]
}
```

The space before the star is part of the rule. It lets `ctx calls` through and does not match `ctx-edit`. The hook in `operator/hooks/pre-tool.py` is the second layer: it refuses anything but the four read commands, even if a rule is written too wide. Run the same question again.

```
RUN_PREFIX=m3 bin/operator "What does checkout call, who owns checkout, and what changed in the last hour? Give the last good revision of any change and the last_verified date of each owner."
```

Observe: the verdict is `answered`, and the tool calls are `ctx` commands. Read the answer, with the run folder name from the last line printed. Replace `<run>` with it.

```
jq '{summary, owners, recent_changes}' runs/<run>/answer.json
```

Observe: `owners` names `checkout-team` with its `last_verified` date, and `recent_changes` lists `currency` with its last good revision. Because you fixed shipping in Part C, the agent will not repeat the disbanded team.

Run the course check. It reads your files and the latest run, and never calls a model.

```
make check-m3
```

Observe: every line says `PASS`.

:::tip[Evidence]

`runs/<run>/answer.json` proves the milestone: `currency` under `recent_changes` with `last_good_revision`, `checkout-team` under `owners` with a date. `tool-calls.jsonl` in the same folder proves the agent read and never wrote.

:::

## Teardown

Currency still carries the bad CPU limit, and it would disturb the next module. Roll it back to the revision the ledger recorded. The target records the rollback in the ledger too.

```
make undo-bad-deploy
bin/ctx changes 60 currency
```

Observe: two entries now, the `deploy` and the `rollback`. Nothing else needs removing: module 4 builds on this cluster.

## Optional: Compare trace topology with Kubernetes topology

About 6 minutes. Kubernetes knows what exists, and traces know what talked. List the Services Kubernetes has, then the services the topology file has, and look for the difference.

```
kubectl get svc -n shop -o name
jq -r '.edges[] | .from, .to' context/topology.json | sort -u
```

Observe: Kubernetes lists services that no edge mentions, such as ones that nobody called in the window, and the topology file has `user`, which is not a Kubernetes Service at all. Neither list is the truth alone. Run `bin/topology build` again after a few more orders and see which names appear.

## Optional: Load a second MCP server and watch the context cost rise

About 8 minutes. Save the size of the Grafana server's tool descriptions, then the same for a small second server, `mcp-server-time`. The first start of a server downloads it.

```
bin/check-mcp --save
bin/check-mcp --server time --save
cat evals/m3-mcp-cost.json
```

Observe: tool counts and bytes for both servers. Now run the MCP question again with both servers loaded. The run goes to its own folder, so your table from Part D is unchanged.

```
EXTRA_MCP=time SURFACE=mcp RUN_PREFIX=m3-extra bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: compare the input tokens of this run with your `mcp` run from Part D. The agent did not need the time tool and still carried its description.

## Optional: Describe one HTTP endpoint in UTCP form and call it with a UTCP client

About 8 minutes. The file `context/utcp/prometheus.json` is a UTCP manual with one tool: an HTTP GET to Prometheus through Grafana. Read it, then serve it locally.

```
cat context/utcp/prometheus.json
python3 -m http.server 8099 --directory context/utcp &
```

Call the tool with a UTCP client. The client reads the manual and makes the HTTP call itself, with no server in between.

```
uv run --with utcp --with utcp-http bin/utcp-call 'count(traces_service_graph_request_total)'
```

Observe: a JSON answer from Prometheus. Compare the setup with MCP: you wrote one manual file and ran no tool server. Stop the file server with `kill %1`.

## Troubleshooting

- `bin/topology build` says there are no service-graph edges: place orders with `make orders N=12`, wait a minute and run it again. If `bin/tq promql 'count(traces_service_graph_request_total)'` stays empty, Tempo is not writing service-graph metrics.
- `make check-mcp` waits a long time on the first run: it downloads `mcp-grafana`. Run it again once the download finishes.
- `bin/operator` says there is no token: run `make operator-setup` with the Grafana port-forward running.
- `bin/change` prints `no deployment currency`: you are not on the `shop` namespace. Run `kubectl config set-context --current --namespace=shop`.

## Summary

You wrote the topology file from the service graph and read it with a helper that only reads. You recorded a bad deploy in a ledger with the revision to go back to, and corrected a CMDB owner that had gone stale. You asked one question through three tool surfaces and compared tokens, time and lines of setup. Then you added one allowlist rule and the agent answered a dependency, ownership and recent-change question from tool results.

You will meet this again in modules 5, 6, 8 and 9: alert grouping uses the topology, root cause analysis uses topology and changes as evidence, and the rollbacks use the last good revision you recorded here.
