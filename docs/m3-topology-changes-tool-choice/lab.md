# Lab: Service Topology, Change Data and Agent Tool Choice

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

Open Grafana on `localhost:3000` and the shop on `localhost:8080`. Each runs in the background and starts again if it drops. Placing orders needs the shop's port.

```
make grafana
make port-forward
```

Observe: each command returns at once and leaves a port-forward running (`make stop` ends them). If `localhost:3000` does not answer later, `kubectl get pods -n observability` shows whether the LGTM pod is ready.

## Part A: Write the topology file from the service graph

Tempo writes one counter per edge of the service graph. Place some orders so that checkout calls payment, then ask Prometheus how many edges it holds.

```
make orders N=12
bin/tq promql 'count(traces_service_graph_request_total)'
```

[ Expected output ]

```
12 orders placed. HTTP status counts:
  12 200
	18
```

Observe: a number above zero after the order counts (here 18 edges). If you see nothing, wait a minute and ask again: the metric appears after Tempo has paired the first spans.

Now the edges themselves. This is the query that `bin/topology` runs, with the window of the last 30 minutes.

```
bin/tq promql 'sum by (client, server) (increase(traces_service_graph_request_total[30m]))'
```

[ Expected output ]

```
client=cart server=valkey-cart	764.588
client=cart server=flagd	612.275
client=frontend-proxy server=frontend	135.165
client=checkout server=flagd	135.165
client=checkout server=cart	135.165
client=frontend server=cart	133.147
client=product-catalog server=astronomy-db	135.165
client=shipping server=quote	67.582
client=checkout server=currency	135.165
client=frontend server=checkout	67.582
client=checkout server=payment	67.582
client=checkout server=product-catalog	67.582
client=checkout server=shipping	135.165
client=user server=flagd	274.364
client=checkout server=email	67.582
client=user server=frontend-proxy	135.165
client=payment server=flagd	31.269
client=frontend server=product-catalog	67.582
```

Observe: one line for each pair of `client` and `server`. Find the line where `server=payment`. Its `client` is the caller. The `user` lines are callers that sent no spans of their own, virtual nodes. The counts are not whole numbers because `increase()` estimates over the window, and your numbers will differ. The topology file rounds them.

**Write** the topology file from these counters.

```
bin/topology build
```

[ Expected output ]

```
context/topology.json: 18 edges between 14 services (window 30m)
  cart             -> flagd               610 requests  0 failed  ()
  cart             -> valkey-cart         764 requests  0 failed  (database)
  checkout         -> cart                136 requests  28 failed  ()
  checkout         -> currency            136 requests  0 failed  ()
  checkout         -> email                68 requests  0 failed  ()
  checkout         -> flagd               136 requests  0 failed  ()
  checkout         -> payment              68 requests  0 failed  ()
  checkout         -> product-catalog      68 requests  0 failed  ()
  checkout         -> shipping            136 requests  0 failed  ()
  frontend         -> cart                134 requests  0 failed  ()
  frontend         -> checkout             68 requests  0 failed  ()
  frontend         -> product-catalog      68 requests  0 failed  ()
  frontend-proxy   -> frontend            136 requests  0 failed  ()
  payment          -> flagd                31 requests  3 failed  ()
  product-catalog  -> astronomy-db        136 requests  0 failed  (database)
  shipping         -> quote                68 requests  0 failed  ()
  user             -> flagd               275 requests  1 failed  (virtual_node)
  user             -> frontend-proxy      136 requests  7 failed  (virtual_node)
```

Observe: a line that says how many edges and services it found, then one line per edge. The `failed` counts on `checkout -> cart` come from the cart fault of module 2, still inside the 30-minute window. The file `context/topology.json` also records `generated_at`, because the agent must know how old the map is.

Ask the helper the two questions Dev's complaint starts with. Predict first: which services call payment, and which does checkout call?

```
bin/ctx calls payment
```

[ Expected output ]

```
{
  "service": "payment",
  "callers": [
    {
      "service": "checkout",
      "requests": 68,
      "failed": 0,
      "connection_type": ""
    }
  ],
  "topology_generated_at": "2026-12-17T16:47:40Z",
  "topology_age_minutes": 0,
  "window": "30m"
}
```

```
bin/ctx depends checkout
```

Observe: `checkout` is listed as the only caller of `payment`, and the output carries `topology_age_minutes`. The second command lists the seven services checkout calls, each with its request and failed counts. An edge missing here means "not seen in the window". Nothing in this file says "never".

## Part B: Record the bad deploy in the change ledger

Before the change, read the revisions that currency has now.

```
kubectl rollout history deployment/currency
```

[ Expected output ]

```
deployment.apps/currency 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
4         <none>
6         <none>
7         <none>
```

Observe: the highest revision number is the one running (7 here). It is the number the ledger will record as the last good revision. Your list may be shorter or have gaps: Kubernetes drops a revision when a rollback returns to it.

Run the bad deploy through the wrapper. It lowers the CPU limit of currency to `10m`, waits for the rollout, and writes one line to `context/changes.jsonl`. Read the target first if you like: `make -n bad-deploy` prints the command it runs.

```
make bad-deploy
```

[ Expected output ]

```
bin/change run currency deploy "currency: CPU limit lowered to 10m (the bad deploy)" -- kubectl set resources deployment/currency -n shop --limits=cpu=10m
deployment.apps/currency resource requirements updated
Waiting for deployment spec update to be observed...
Waiting for deployment "currency" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
deployment "currency" successfully rolled out
recorded in context/changes.jsonl: currency deploy, last good revision 7, new revision 8
```

Observe: the last line says `recorded in context/changes.jsonl`, with a last good revision and a new revision that is one higher. Currency keeps serving at `10m`: the pod stays `Running` and the shop works. The point of the lab is the record, not an outage.

Ask the helper what changed in the last hour.

```
bin/ctx changes 60
```

[ Expected output ]

```
{
  "window_minutes": 60,
  "count": 1,
  "changes": [
    {
      "ts": "2026-12-17T16:53:40Z",
      "service": "currency",
      "kind": "deploy",
      "summary": "currency: CPU limit lowered to 10m (the bad deploy)",
      "last_good_revision": "7",
      "new_revision": "8",
      "actor": "unknown"
    }
  ]
}
```

Observe: one entry for `currency`, with `kind` set to `deploy`, the time, the summary and `last_good_revision`. This is the field a rollback needs. The `actor` is your login name (`unknown` when the shell has none).

Compare it with what Kubernetes itself kept. The rollout is also an event in Loki.

```
bin/tq events 10
```

[ Expected output ]

```
Created  currency-56cfbdc86d-xs494: Container created
Killing  currency-57c9f554fb-8ns5n: Stopping container currency
Pulled  currency-56cfbdc86d-xs494: Container image "ghcr.io/open-telemetry/demo:3.2.0-currency" already present on machine and can be accessed by the pod
ScalingReplicaSet  currency: Scaled down replica set currency-57c9f554fb from 1 to 0
ScalingReplicaSet  currency: Scaled up replica set currency-56cfbdc86d from 0 to 1
Scheduled  currency-56cfbdc86d-xs494: Successfully assigned shop/currency-56cfbdc86d-xs494 to aiops-control-plane
Started  currency-56cfbdc86d-xs494: Container started
SuccessfulCreate  currency-56cfbdc86d: Created pod: currency-56cfbdc86d-xs494
SuccessfulDelete  currency-57c9f554fb: Deleted pod: currency-57c9f554fb-8ns5n
```

Observe: events such as `ScalingReplicaSet` for currency say that something changed and when. They do not say who did it, why, or which revision to return to. Only the ledger line does. The command looks back 10 minutes, so a rollout from an earlier step may show up as well.

:::tip[Evidence]

`context/changes.jsonl` holds the proof for this part: a `currency` entry whose `last_good_revision` differs from its `new_revision`.

:::

## Part C: Read the owners, and fix the stale one

Ask for the owner of checkout.

```
bin/ctx owner checkout
```

[ Expected output ]

```
{
  "service": "checkout",
  "owner": "checkout-team",
  "owner_active": true,
  "last_verified": "2026-11-20",
  "age_days": 27,
  "stale": false,
  "stale_reason": "",
  "source": "quarterly ownership review",
  "tier": "tier-1"
}
```

Observe: `checkout-team`, with a `last_verified` date, a `source`, and `stale` set to `false`.

Predict first: shipping was imported from an old asset register. Will its owner look right?

```
bin/ctx owner shipping
```

[ Expected output ]

```
{
  "service": "shipping",
  "owner": "logistics-team",
  "owner_active": false,
  "last_verified": "2025-03-14",
  "age_days": 643,
  "stale": true,
  "stale_reason": "owner team logistics-team is not an active team; last verified 643 days ago (limit 180)",
  "source": "import from the old asset register",
  "tier": "tier-2"
}
```

Observe: the owner is `logistics-team`, `owner_active` is `false` and `stale` is `true`, with the reason. The CMDB repeats a team that was disbanded, and without the date you could not tell. Dev, as lead of the team that calls shipping, confirms it now belongs to `checkout-team`. A person makes this change, through the one write path, which stamps today's date.

```
bin/ctx-edit verify shipping --owner checkout-team
bin/ctx owner shipping
```

[ Expected output ]

```
shipping: owner checkout-team, last_verified 2026-12-17
{
  "service": "shipping",
  "owner": "checkout-team",
  "owner_active": true,
  "last_verified": "2026-12-17",
  "age_days": 0,
  "stale": false,
  "stale_reason": "",
  "source": "verified by <your login>",
  "tier": "tier-2"
}
```

Observe: the owner is `checkout-team`, `last_verified` is today and `stale` is `false`. The `source` carries your own login name, shown here as `<your login>`.

## Part D: Fetch one fact three ways

The question is the same each time: what calls payment, and what changed in the last hour? Only the tool surface changes. First look at the cost of the MCP server before any question is asked.

```
make check-mcp
```

[ Expected output ]

```
PASS  grafana MCP server started (protocol 2025-11-25), 25 tools, 37933 bytes of tool descriptions and schemas
PASS  one read-only query through the server answered: {"content": [{"type": "text", "text": "{\"data\":[{\"metric\":{},\"value\":[1797526560.828,\"2\"]}],\"exploreUrl\":\"http://localhost:3000/explore?panes=%7B%22a
```

Observe: the protocol version the server answered with, the number of tools (25 here), and the bytes of their descriptions and schemas (about 38 KB). The agent carries those bytes on every run that loads this server. Write the numbers down. The same command makes one read-only query, so it also proves the token works. The server is `mcp-grafana` 2.7.0, started with `--disable-write` and the five tool groups `search`, `datasource`, `prometheus`, `loki` and `tempo`.

Usage note before the first agent run. A module 2 run took 3 turns, 10 seconds and $0.0695. The runs in this lab, measured while the lab was validated, took 6 to 9 turns, 14 to 33 seconds and $0.07 to $0.23 each; the whole of Parts D and E is about 6 runs and about $1. A run here is limited to 12 turns, 240 seconds and $0.75 (set in `bin/operator`). A run that hits a limit is recorded as failed and is not retried. If you have no `claude` or `codex` command, or you hit a limit, use the recorded runs in `runs/recorded/m3-cli`, `m3-http` and `m3-mcp`: `bin/surface-compare` reads them when it finds no run of yours.

**Run** the question through the command-line helper. The agent may use the Bash tool for `ctx` only.

```
SURFACE=cli bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: an answer check that says `valid`, a verdict `answered`, and the cost, tokens and time. In the validated run it made 3 data calls (`ctx calls payment`, `ctx changes 60`, `ctx owner payment`), used 38,955 input tokens and cost $0.07. One call the agent tried was refused by the hook because it used a shell operator; the agent simply asked again with a plain command. The run folder is `runs/m3-cli-<time>/`.

Now the same question through the Grafana HTTP API, with `curl` as the only command.

```
SURFACE=http bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: the agent must write the queries itself, so it needed more calls (4 here) and more tokens (68,487 in, $0.17, 24 seconds). It reads the rollouts from the Kubernetes events in Loki. Check whether its answer carries a last good revision: it does not, because no Grafana query can return one.

Last, the same question through the MCP tools of `mcp-grafana`.

```
SURFACE=mcp bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: the input token count is the largest of the three (108,262 here, $0.22) with only 4 data calls, one more than the helper. Most of the difference is the menu card: the 25 tool descriptions are sent again on every turn, and the input count adds up every turn. The MCP tools also return longer results than the helper does.

Put the three side by side. The script reads each run's `answer.json` and `tool-calls.jsonl` and never calls a model.

```
bin/surface-compare
```

[ Expected output ]

```
        tokens in      out   cost $    secs  turns   calls   setup   correct last good revision
cli         38955     1148   0.0722      14      6       3     110      True yes
http        68487     2462   0.1697      24      6       4       6      True no
mcp        108262     2026   0.2201      22      6       4       7      True no
saved in evals/m3-surfaces.json
```

Observe: one row for each of `cli`, `http` and `mcp`, with tokens in and out, cost, seconds, turns, tool calls, lines of setup and whether the answer is `correct`. All three name `checkout` as the caller. The ledger is a file and not part of Grafana, so look at which rows carry a last good revision: only the helper's does. The helper costs the most setup (110 lines, because the table counts `bin/ctx` itself) and the least in tokens and money, about a third of the MCP run. Your numbers differ from anyone else's: read the order and the size of the gaps, not the exact values. A row marked `(recorded)` comes from a supplied run, not yours.

:::tip[Evidence]

`evals/m3-surfaces.json` holds the proof for this part: tokens, time and lines of setup for all three surfaces, from your own runs.

:::

## Part E: Put the read helper on the allowlist

The agent's allowlist is the file `operator/permissions.json`. Today it lets the agent use the Grafana tools only. Break it first: ask the full question and watch what an agent without the helper can say about owners.

```
RUN_PREFIX=m3 bin/operator "What does checkout call, who owns checkout, and what changed in the last hour? Give the last good revision of any change and the last_verified date of each owner."
```

Observe: the agent can read the service graph and the Kubernetes events, but it has no way to read the CMDB or the ledger. In the validated run the verdict was `not_enough_evidence`, `owners` was empty, and the rollouts it listed carried no last good revision. It did not invent an owner. It took 7 data calls and cost $0.18.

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

Observe: the verdict is `answered`, and the tool calls are `ctx` commands (4 in the validated run: `ctx calls`, `ctx owner`, `ctx changes` and `ctx depends`, 76,841 input tokens, $0.09). Read the answer, with the run folder name from the last line printed. Replace `<run>` with it.

```
jq '{summary, owners, recent_changes}' runs/<run>/answer.json
```

[ Expected output ]

```
{
  "summary": "Over a 30-minute window, checkout calls 7 services: cart, currency, email, flagd, payment, product-catalog and shipping. Cart is the only one with failures, 28 of 136 requests. Frontend is checkout's one caller. Checkout is owned by checkout-team, last_verified 2026-11-20, not stale. One change was recorded in the last hour: a currency deploy at 16:53:40Z that lowered the CPU limit to 10m, going from revision 7 to 8. The last good revision is 7. This deploy shows something changed. It does not prove it caused any problem.",
  "owners": [
    {
      "service": "checkout",
      "owner": "checkout-team",
      "last_verified": "2026-11-20",
      "stale": false,
      "note": "owner_active true; source quarterly ownership review; tier-1; 27 days old"
    }
  ],
  "recent_changes": [
    {
      "service": "currency",
      "at": "2026-12-17T16:53:40Z",
      "kind": "deploy",
      "summary": "currency: CPU limit lowered to 10m; revision 7 -> 8; actor unknown",
      "last_good_revision": "7"
    }
  ]
}
```

Observe: `owners` names `checkout-team` with its `last_verified` date, and `recent_changes` lists `currency` with its last good revision. The agent's wording differs from run to run; the fields are what you check. The agent never touched `ctx-edit`, and the hook would have refused it: the owner of shipping, which you fixed by hand in Part C, is not something it can change.

Run the course check. It reads your files and the latest run, and never calls a model.

```
make check-m3
```

[ Expected output ]

```
PASS  topology: context/topology.json has the edge checkout -> payment (18 edges, built 2026-12-17T16:47:40Z)
PASS  ledger: the currency deploy is recorded with its last good revision (7)
PASS  owner: checkout is owned by checkout-team
PASS  CMDB: every fact has a last_verified date
PASS  planned failure fixed: shipping has an active owner, verified recently
PASS  allowlist: Bash(ctx *) is allowed, and nothing broader or writing
PASS  surfaces: evals/m3-surfaces.json is filled for cli, http and mcp
PASS  agent answer lists currency under recent_changes with its last good revision
PASS  agent answer names the owner of checkout
PASS  every owner in the answer carries a last_verified date
PASS  the agent never reached for a write command
```

Observe: every line says `PASS`. Without Claude Code or Codex, the agent lines read the supplied runs, and each of those lines ends with `(recorded run)`.

:::tip[Evidence]

`runs/<run>/answer.json` proves the milestone: `currency` under `recent_changes` with `last_good_revision`, `checkout-team` under `owners` with a date. `tool-calls.jsonl` in the same folder proves the agent read and never wrote.

:::

## Teardown

Currency still carries the bad CPU limit, and it would disturb the next module. Roll it back to the revision the ledger recorded. The target records the rollback in the ledger too.

```
make undo-bad-deploy
bin/ctx changes 60 currency
```

[ Expected output ]

```
bin/change run currency rollback "currency: back to the last good revision" -- kubectl rollout undo deployment/currency -n shop --to-revision=$(bin/change last-good currency)
deployment.apps/currency rolled back
Waiting for deployment spec update to be observed...
Waiting for deployment "currency" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
deployment "currency" successfully rolled out
recorded in context/changes.jsonl: currency rollback from revision 8, new revision 9
{
  "window_minutes": 60,
  "count": 2,
  "changes": [
    {
      "ts": "2026-12-17T16:54:13Z",
      "service": "currency",
      "kind": "rollback",
      "summary": "currency: back to the last good revision",
      "rolled_back_from": "8",
      "new_revision": "9",
      "actor": "unknown"
    },
    {
      "ts": "2026-12-17T16:53:40Z",
      "service": "currency",
      "kind": "deploy",
      "summary": "currency: CPU limit lowered to 10m (the bad deploy)",
      "last_good_revision": "7",
      "new_revision": "8",
      "actor": "unknown"
    }
  ]
}
```

Observe: two entries now, the `deploy` and the `rollback`. The rollback entry has no `last_good_revision` on purpose: it records the revision it left, so nobody reads a rollback as a place to go back to. Kubernetes gives the rollback a new revision number (9), not the old one. Nothing else needs removing: module 4 builds on this cluster.

## Optional: Compare trace topology with Kubernetes topology

About 6 minutes. Kubernetes knows what exists, and traces know what talked. List the Services Kubernetes has, then the services the topology file has, and look for the difference.

```
kubectl get svc -n shop -o name
jq -r '.edges[] | .from, .to' context/topology.json | sort -u
```

[ Expected output ]

```
service/astronomy-db
service/cart
service/checkout
service/currency
service/email
service/flagd
service/frontend
service/frontend-proxy
service/image-provider
service/otel-collector
service/payment
service/product-catalog
service/quote
service/shipping
service/valkey-cart
astronomy-db
cart
checkout
currency
email
flagd
frontend
frontend-proxy
payment
product-catalog
quote
shipping
user
valkey-cart
```

Observe: Kubernetes lists `image-provider` and `otel-collector`, which no edge mentions (nobody called them through a traced call in the window), and the topology file has `user`, which is not a Kubernetes Service at all. Neither list is the truth alone. Run `bin/topology build` again after a few more orders and see which names appear.

## Optional: Load a second MCP server and watch the context cost rise

About 8 minutes. Save the size of the Grafana server's tool descriptions, then the same for a small second server, `mcp-server-time`. The first start of a server downloads it.

```
bin/check-mcp --save
bin/check-mcp --server time --save
cat evals/m3-mcp-cost.json
```

[ Expected output ]

```
PASS  grafana MCP server started (protocol 2025-11-25), 25 tools, 37933 bytes of tool descriptions and schemas
saved grafana in evals/m3-mcp-cost.json
PASS  one read-only query through the server answered: {"content": [{"type": "text", "text": "{\"data\":[{\"metric\":{},\"value\":[1797526561.933,\"2\"]}],\"exploreUrl\":\"http://localhost:3000/explore?panes=%7B%22a
PASS  time MCP server started (protocol 2025-11-25), 3 tools, 4630 bytes of tool descriptions and schemas
saved time in evals/m3-mcp-cost.json
{
  "grafana": {
    "tools": 25,
    "bytes": 37933
  },
  "time": {
    "tools": 3,
    "bytes": 4630
  }
}
```

Observe: tool counts and bytes for both servers. Now run the MCP question again with both servers loaded. The run goes to its own folder, so your table from Part D is unchanged.

```
EXTRA_MCP=time SURFACE=mcp RUN_PREFIX=m3-extra bin/operator "What calls payment, and what changed in the last hour?"
```

Observe: compare the input tokens of this run with your `mcp` run from Part D. In the validated pair, the same four data calls cost 113,088 input tokens with the time server against 108,262 without it: about 4,800 more (the extra tool descriptions are sent on every turn), and $0.23 against $0.22. The agent did not need the time tool and still carried its description. The first start of `mcp-server-time` downloads it.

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

[ Expected output ]

```
{"status": "success", "data": {"resultType": "vector", "result": [{"metric": {}, "value": [1797526536.577, "18"]}]}}
```

Observe: a JSON answer from Prometheus, on the last line, after some `[INFO]` log lines from the client that say it registered the manual and found 1 tool. Compare the setup with MCP: you wrote one manual file and ran no tool server. Stop the file server with `kill %1`.

## Troubleshooting

- `make orders N=12` reports `12 000` instead of `12 200`: the shop's port-forward is not running. Run `make port-forward` and place the orders again. The topology stays empty until some orders have gone through.

## Summary

You wrote the topology file from the service graph and read it with a helper that only reads. You recorded a bad deploy in a ledger with the revision to go back to, and corrected a CMDB owner that had gone stale. You asked one question through three tool surfaces and compared tokens, time and lines of setup. Then you added one allowlist rule and the agent answered a dependency, ownership and recent-change question from tool results.

You will meet this again in modules 5, 6, 8 and 9: alert grouping uses the topology, root cause analysis uses topology and changes as evidence, and the rollbacks use the last good revision you recorded here.
