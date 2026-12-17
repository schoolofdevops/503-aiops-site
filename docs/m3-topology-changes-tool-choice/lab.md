# Build topology, owner and change data for an agent

Dev asked two things during the last incident review: what depends on what, and what changed. In this lab you build the answers as three small files and give an agent a read-only way to use them. You write a **topology file** from the service graph that Tempo already computes, record a bad deploy in a **change ledger** with the revision to go back to, and correct a **CMDB** owner that went stale. Then you ask one question through three **tool surfaces** (a command-line helper, an HTTP call and an MCP tool), compare what each costs, and put the helper on the agent's **allowlist**.

What you prove: the service graph gives you the dependencies, a ledger entry gives you the revision to return to, a CMDB fact is only as good as its date, and each tool surface has a different cost.

Milestone: `make check-m3` prints `PASS` on all twelve lines, and the agent's answer lists `currency` under `recent_changes` with its last good revision and `checkout-team` under `owners` with a date.

Time: about 25 minutes for the core path, on a machine that is not busy. About 4 of those minutes are agent runs and rollouts that the page names. Optional sections: about 6 minutes for trace and Kubernetes topology, about 8 for a second MCP server, about 8 for UTCP.

## Before you start

- **Environment.** The kind cluster `aiops` exists, and the shop (14 pods) and the telemetry stack from Module 2 are running. If they are not, follow the [Environment](../setup/environment.md) page, then run `make catch-up-m3` from the folder below. It installs both, turns every fault flag off and makes the agent's read-only identities. It takes about 10 seconds when the stack already exists, and several minutes on a cold machine.
- **Shell.** Use the Bash or zsh terminal where `make check-tools` passed. Every command runs there.
- **Access.** The cluster `aiops` and `localhost` ports 8080 and 3000.
- **Sign-in for the agent.** Parts D and E run an agent, so the `claude` command needs a Claude Code login, or an Anthropic API key. If you have no login, or `make check-agent` below fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.
- **Cost.** Everything except Parts D and E costs nothing. The agent runs in those two parts call a model. Measured over three test passes, one run took 4 to 9 turns, 13 to 37 seconds, and cost between $0.06 and $0.28; Parts D and E together are 5 runs and cost between $0.70 and $1.00. Each run stops at 12 turns, 240 seconds or $0.75 (set in `bin/operator`); a run that hits a limit is recorded as failed and is not retried. No login or key: `bin/surface-compare` and `make check-m3` read the recorded runs in `runs/recorded/m3-cli`, `m3-http`, `m3-mcp` and `m3-checkout` instead, and the lab still passes (each line then ends with `(recorded run)`).

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there for the whole lab. Run this once from the folder that holds your clone. It prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

Select the cluster and set the namespace, so the commands below stay short. Run both lines.

```bash
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

[ Expected output ]

```text
Switched to context "kind-aiops".
Context "kind-aiops" modified.
```

Check that the shop is up. Run this as it is.

```bash
kubectl get pods
```

[ Expected output ]

```text
NAME                               READY   STATUS    RESTARTS       AGE
astronomy-db-8dd8c7757-5s285       1/1     Running   2 (177m ago)   24h
cart-74f8bbdf6f-xv69j              1/1     Running   0              41m
checkout-7559bbd96c-8tlhx          1/1     Running   3 (177m ago)   24h
currency-56cf86fcbf-6dn6n          1/1     Running   0              45m
email-6bd4977dc-vrcpg              1/1     Running   2 (177m ago)   24h
flagd-b565f6dc6-9nrp9              2/2     Running   4 (177m ago)   24h
frontend-6f67768956-pdd97          1/1     Running   2 (177m ago)   24h
frontend-proxy-c465cd459-82xkl     1/1     Running   2 (177m ago)   24h
image-provider-7d7f8556fb-k7xdv    1/1     Running   2 (177m ago)   24h
payment-5d99f4bcdd-5k4jp           1/1     Running   0              76m
product-catalog-66f48bd9b9-kn9n8   1/1     Running   3 (177m ago)   24h
quote-7d8c6c9b99-2xdrz             1/1     Running   3 (177m ago)   24h
shipping-6c44dcbd85-8rnbw          1/1     Running   3 (177m ago)   24h
valkey-cart-7d8c5d48d9-whqlb       1/1     Running   3 (177m ago)   24h
```

You need 14 rows, each `Running`. Names, `RESTARTS` and `AGE` differ on your machine. If rows are missing, run `make catch-up-m3`.

Open Grafana on `localhost:3000` and the shop on `localhost:8080`. Run this. Each one runs in the background and starts again if it drops; placing orders needs the shop's port, and `bin/tq` needs Grafana's.

```bash
make grafana port-forward
```

[ Expected output ]

```text
grafana started on localhost:3000
port-forward started on localhost:8080
```

Each line is the signal that the port answers (`localhost:3000 already answers` is just as good). `make stop` ends both. If `localhost:3000` does not answer later, `kubectl get pods -n observability` shows whether the LGTM pod is ready.

Last, check the agent's sign-in before any lab step needs it. This is the one command in this section that calls a model, with the smallest model and a one-line reply, so it costs a fraction of a cent.

```bash
make check-agent
```

[ Expected output ]

```text
asking claude for one small JSON reply (up to 90 s)...
PASS  claude answered with valid JSON: {"ok": true}
```

`PASS` means Parts D and E can run live. A `FAIL` line with `Failed to authenticate` means the login has expired or is missing: add the key to `operator/agent.env` as described above and run it again. `replay-only` means no `claude` or `codex` command was found; continue and use the recorded runs.

## Part A: Write the topology file from the service graph

Tempo watches the spans it receives and writes one counter for every pair of services that call each other. That is the **service graph**: a Prometheus metric named `traces_service_graph_request_total` with a `client` label (the caller) and a `server` label (the service called). You will turn it into a small file the agent can read, so it never has to guess what depends on what.

Place some orders, so that checkout calls payment, then ask Prometheus how many pairs it holds. Run both commands.

```bash
make orders N=12
bin/tq promql 'count(traces_service_graph_request_total)'
```

[ Expected output ]

```text
12 orders placed. HTTP status counts:
  12 200
	16
```

The number on the last line is the count of pairs, and it is above zero. It can start lower and grow for a minute while Tempo pairs the first spans: ask again until it stops rising (the test runs settled between 16 and 18). If you see nothing at all, wait a minute and ask again.

The **topology file**, `context/topology.json`, is that metric frozen into JSON: the caller, the service called, the request count and the failed count of each pair over the last 30 minutes, plus the time it was built, because the agent must know how old the map is. `bin/topology build` runs the query `sum by (client, server) (increase(traces_service_graph_request_total[30m]))` and writes the file. Run it.

```bash
bin/topology build
```

[ Expected output ]

```text
context/topology.json: 17 edges between 13 services (window 30m)
  cart             -> flagd               134 requests  0 failed  ()
  cart             -> valkey-cart         177 requests  0 failed  (database)
  checkout         -> cart                 29 requests  0 failed  ()
  checkout         -> currency             29 requests  0 failed  ()
  checkout         -> email                14 requests  0 failed  ()
  checkout         -> flagd                29 requests  0 failed  ()
  checkout         -> payment              14 requests  0 failed  ()
  checkout         -> product-catalog      14 requests  0 failed  ()
  checkout         -> shipping             29 requests  0 failed  ()
  frontend         -> cart                 27 requests  0 failed  ()
  frontend         -> checkout             14 requests  0 failed  ()
  frontend         -> product-catalog      14 requests  0 failed  ()
  frontend-proxy   -> frontend             28 requests  0 failed  ()
  payment          -> flagd                 9 requests  0 failed  ()
  product-catalog  -> astronomy-db         29 requests  0 failed  (database)
  user             -> flagd                52 requests  0 failed  (virtual_node)
  user             -> frontend-proxy       28 requests  0 failed  (virtual_node)
```

The first line says how many edges and services it found; each line after it is one edge. Look for the `checkout -> payment` line. The `user` lines are callers that sent no spans of their own, called virtual nodes. Your counts differ, and the number of edges can be a little lower or higher than the one above. The `failed` column is `0` here because no fault was active. If you ran the cart fault of Module 2 in the last 30 minutes, `checkout -> cart` shows failures, which is the same fault seen from the caller's side.

Ask the helper the two questions Dev's complaint starts with. `bin/ctx` reads the topology file and nothing else, and it only reads. Predict first: which services call payment, and which services does checkout call? Run the first one.

```bash
bin/ctx calls payment
```

[ Expected output ]

```text
{
  "service": "payment",
  "callers": [
    {
      "service": "checkout",
      "requests": 14,
      "failed": 0,
      "connection_type": ""
    }
  ],
  "topology_generated_at": "2026-12-17T18:39:19Z",
  "topology_age_minutes": 0,
  "window": "30m"
}
```

`checkout` is the only caller of `payment`, and the answer carries `topology_age_minutes`, so a reader knows how old the map is. Now the second question. The output is long, so this is an excerpt of the first lines; the full output lists seven callees.

```bash
bin/ctx depends checkout
```

[ Expected output ]

```text
{
  "service": "checkout",
  "callees": [
    {
      "service": "cart",
      "requests": 29,
      "failed": 0,
      "connection_type": ""
    },
    {
      "service": "currency",
      "requests": 29,
      "failed": 0,
      "connection_type": ""
    },
...
```

Each callee has its own request and failed counts. An edge missing here means "not seen in the window". Nothing in this file says "never".

## Part B: Record the bad deploy in the change ledger

A **change ledger** is a file that records what was changed, when, by whom, and which revision to return to. Kubernetes events say that a rollout happened. They do not say why, who started it, or which revision was good. `context/changes.jsonl` holds one JSON line per change, and the wrapper `bin/change` writes it for you: it runs your command, waits for the rollout, and appends the entry. Currency, the service that converts prices, is the one you change.

Before the change, read the revisions that currency has now. Run this.

```bash
kubectl rollout history deployment/currency
```

[ Expected output ]

```text
deployment.apps/currency 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
4         <none>
10        <none>
11        <none>
12        <none>
```

The highest revision number is the one running (`12` here). It is the number the ledger will record as the last good revision. Your list differs: it can be shorter or have gaps, because Kubernetes drops a revision when a rollback returns to it.

Now the bad deploy. It lowers the CPU limit of currency to `10m` (one hundredth of a CPU), waits for the rollout, and writes one line to the ledger. Read the target first if you like: `make -n bad-deploy` prints the command it runs. Run it. It takes about 25 seconds.

```bash
make bad-deploy
```

[ Expected output ]

```text
bin/change run currency deploy "currency: CPU limit lowered to 10m (the bad deploy)" -- kubectl set resources deployment/currency -n shop --limits=cpu=10m
deployment.apps/currency resource requirements updated
Waiting for deployment spec update to be observed...
Waiting for deployment "currency" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
deployment "currency" successfully rolled out
recorded in context/changes.jsonl: currency deploy, last good revision 12, new revision 13
```

The last line is the signal to continue: `recorded in context/changes.jsonl`, with a last good revision and a new revision one higher. Currency keeps serving at `10m`: the pod stays `Running` and the shop works. The point of this part is the record, not an outage.

Ask the helper what changed in the last hour. Run this.

```bash
bin/ctx changes 60
```

[ Expected output ]

```text
{
  "window_minutes": 60,
  "count": 1,
  "changes": [
    {
      "ts": "2026-12-17T18:39:50Z",
      "service": "currency",
      "kind": "deploy",
      "summary": "currency: CPU limit lowered to 10m (the bad deploy)",
      "last_good_revision": "12",
      "new_revision": "13",
      "actor": "unknown"
    }
  ]
}
```

One entry for `currency`, with `kind` set to `deploy`, the time, the summary and `last_good_revision`. That field is what a rollback needs, and no Kubernetes event carries it. The `actor` is your login name (`unknown` when the shell has none). Your `count` is higher if you made other recorded changes in the last hour.

:::tip[Evidence]

`context/changes.jsonl` holds the proof for this part: a `currency` entry whose `last_good_revision` differs from its `new_revision`.

:::

## Part C: Read the owners, and fix the stale one

The **CMDB** (configuration management database) is where an organisation keeps the facts about its services, such as the owning team. Here it is `context/cmdb.json`, and every fact in it carries a `last_verified` date and a `source`, because a fact with no date cannot be trusted. Two smaller files sit next to it: `context/catalogue.json` gives each service a tier and a description, and `context/teams.json` says which teams are still active. `bin/ctx owner` joins the three and flags a fact as stale when its team is disbanded or its date is older than 180 days.

Ask for the owner of checkout. Run this.

```bash
bin/ctx owner checkout
```

[ Expected output ]

```text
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

The owner is `checkout-team`, with a `last_verified` date, a `source`, and `stale` set to `false`. Your `age_days` differs.

Predict first: shipping was imported from an old asset register. Will its owner look right? Run this.

```bash
bin/ctx owner shipping
```

[ Expected output ]

```text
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

The owner is `logistics-team`, `owner_active` is `false` and `stale` is `true`, with the reason. The CMDB repeats a team that was disbanded, and without the date you could not tell. Your `age_days` is higher than 643. Dev, as lead of the team that calls shipping, confirms it now belongs to `checkout-team`. A person makes this change, through the one write path, `bin/ctx-edit`, which stamps today's date and your login. The agent cannot use it. Run it.

```bash
bin/ctx-edit verify shipping --owner checkout-team
```

[ Expected output ]

```text
shipping: owner checkout-team, last_verified 2026-12-17
```

The date is today's. Read the record again to see what changed.

```bash
bin/ctx owner shipping
```

[ Expected output ]

```text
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

The owner is `checkout-team`, `last_verified` is today and `stale` is `false`. The `source` carries your own login name, shown here as `<your login>`.

## Part D: Fetch one fact three ways

The question is the same each time: what calls payment, and what changed in the last hour? Only the **tool surface** changes, which is the way the agent reaches the data:

- `cli`: the helper `bin/ctx` you just used, through the Bash tool.
- `http`: the Grafana HTTP API, with `curl` as the only command.
- `mcp`: the tools of `mcp-grafana`, a server that exposes Grafana's data through the Model Context Protocol.

`mcp-grafana` is a program the agent starts. It lists tools, each with a name, a description and an input schema, and the agent sends that whole list to the model on every turn. That list is a cost you pay before any question is asked. Here it is started read-only (`--disable-write`) with five tool groups: `search`, `datasource`, `prometheus`, `loki` and `tempo`. Measure it. This starts the server, counts its tools and makes one read-only query, which also proves the token works. Run it.

```bash
make check-mcp
```

[ Expected output ]

```text
PASS  grafana MCP server started (protocol 2025-11-25), 25 tools, 37933 bytes of tool descriptions and schemas
PASS  one read-only query through the server answered: {"content": [{"type": "text", "text": "{\"data\":[{\"metric\":{},\"value\":[1797532796.705,\"2\"]}],\"exploreUrl\":\"http://localhost:3000/explore?panes=%7B%22a
```

Read the first line: the number of tools (25) and the bytes of their descriptions and schemas (about 38 KB). The second line is cut short by the script and only needs to start with `PASS`. Write the byte count down: the agent carries it on every run that loads this server. The server is `mcp-grafana` 2.7.0. The first start downloads it, which takes longer.

Now the three runs. The agent may use only the one surface of each run. Each run goes to its own folder under `runs/`, named with the surface and the time. Run the command-line helper first.

```bash
SURFACE=cli bin/operator "What calls payment, and what changed in the last hour?"
```

[ Expected output ]

```text
run m3-cli-20261218-001003: asking claude (allowed: Bash(ctx *)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 2, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: payment   value: 14
cost: $0.0944   tokens in/out: 40678/963   time: 13 s
run folder: runs/m3-cli-20261218-001003
```

Look for `answer check: valid` and the verdict `answered`. `value` is the number behind the answer, in the unit the summary names. Here it is 14, the requests from checkout to payment in the helper's 30-minute window. `refused: 1` means the hook turned one call down, because the agent used a shell operator; it asked again with a plain command. Your numbers differ: over three test passes the helper's run used 23,000 to 41,000 input tokens and cost $0.06 to $0.10.

Now the same question through the Grafana HTTP API, where the agent must write the queries itself. Run this.

```bash
SURFACE=http bin/operator "What calls payment, and what changed in the last hour?"
```

[ Expected output ]

```text
run m3-http-20261218-001016: asking claude (allowed: Bash(curl *)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 3, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: payment   value: 61.87
cost: $0.1247   tokens in/out: 47626/1932   time: 21 s
run folder: runs/m3-http-20261218-001016
```

The `value` is 61.87 here, not 14. The agent asked Prometheus for one hour of requests, and the helper uses the topology file's 30 minutes, so the two answers count different things. That is a property of the surface, not an error: read the `summary` for the unit. This run needed more calls, and it reads the rollouts from Kubernetes events in Loki. Over three passes it used 48,000 to 68,000 input tokens and cost $0.12 to $0.17.

Last, the same question through the MCP tools of `mcp-grafana`. Run this.

```bash
SURFACE=mcp bin/operator "What calls payment, and what changed in the last hour?"
```

[ Expected output ]

```text
run m3-mcp-20261218-001037: asking claude (allowed: mcp__grafana) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 2, refused: 0, values redacted before the model saw them: 0
verdict: answered   service: payment   value: 61.96
cost: $0.2826   tokens in/out: 71317/2063   time: 20 s
run folder: runs/m3-mcp-20261218-001037
```

Over three passes this surface used 71,000 to 108,000 input tokens and cost $0.19 to $0.28, the most of the three. The number of calls and turns varies from run to run (two calls here, four in another pass), but the 25 tool descriptions are sent again on every turn, so the input count rises with the turns.

Predict first: which surface used the fewest input tokens, and which answer carries a last good revision? Then put the three side by side. The script reads each run's `answer.json` and `tool-calls.jsonl` and never calls a model.

```bash
bin/surface-compare
```

[ Expected output ]

```text
        tokens in      out   cost $    secs  turns   calls   setup   correct last good revision
cli         40678      963   0.0944      13      5       2     110      True yes
http        47626     1932   0.1247      21      5       3       6      True no
mcp         71317     2063   0.2826      20      4       2       7      True no
saved in evals/m3-surfaces.json
```

One row for each of `cli`, `http` and `mcp`, with tokens in and out, cost, seconds, turns, tool calls, lines of setup and whether the answer is `correct`. All three name `checkout` as the caller. The ledger is a file and not part of Grafana, so look at the last column: only the helper's answer carries a last good revision, because no Grafana query can return one. The helper costs the most setup (110 lines, because the table counts `bin/ctx` itself) and the fewest tokens. Read the order and the size of the gaps, not the exact values: your numbers differ, and a row marked `(recorded)` comes from a supplied run, not yours.

:::tip[Evidence]

`evals/m3-surfaces.json` holds the proof for this part: tokens, time and lines of setup for all three surfaces, from your own runs.

:::

## Part E: Put the read helper on the agent's allowlist

The agent's **allowlist** is the file `operator/permissions.json`: a list of the tools a run may use, and nothing else is available to it. A run without `SURFACE` reads this file. You edit it once. A rule such as `Bash(ctx *)` allows the Bash tool only when the command starts with `ctx `. A second layer, the hook in `operator/hooks/pre-tool.py`, allows only the four read commands of `ctx` and narrow GET requests to Grafana, even if a rule is written too wide.

Break it first. Ask the full question and watch what an agent without the helper can say about owners. Run this.

```bash
RUN_PREFIX=m3 bin/operator "What does checkout call, who owns checkout, and what changed in the last hour? Give the last good revision of any change and the last_verified date of each owner."
```

[ Expected output ]

```text
run m3-20261218-001108: asking claude (allowed: mcp__grafana) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 5, refused: 0, values redacted before the model saw them: 0
verdict: not_enough_evidence   service: checkout   value: 7
cost: $0.26   tokens in/out: 205067/3904   time: 37 s
run folder: runs/m3-20261218-001108
```

The verdict is `not_enough_evidence`. The agent reads the service graph and the Kubernetes events, but it has no way to read the CMDB or the ledger, so it reports no owner and no last good revision, and does not invent them. This is the correct failure.

Here is the allowlist as it is now. Read it; the file is already in `operator/`.

Filename: operator/permissions.json

```json
{
  "allow": ["mcp__grafana"]
}
```

Open `operator/permissions.json` in your editor. This is the one edit: add the rule `Bash(ctx *)` to the `allow` list, keeping `mcp__grafana`. The space before the star is part of the rule: it lets `ctx calls` through and does not match `ctx-edit`.

Filename: operator/permissions.json (after the edit)

```json
{
  "allow": ["mcp__grafana", "Bash(ctx *)"]
}
```

Save the file and run the same question again.

```bash
RUN_PREFIX=m3 bin/operator "What does checkout call, who owns checkout, and what changed in the last hour? Give the last good revision of any change and the last_verified date of each owner."
```

[ Expected output ]

```text
run m3-20261218-001150: asking claude (allowed: mcp__grafana Bash(ctx *)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 5, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: checkout   value: 7
cost: $0.226   tokens in/out: 136141/2970   time: 27 s
run folder: runs/m3-20261218-001150
```

The verdict changed from `not_enough_evidence` to `answered`. That is the result of the edit: the agent can now answer ownership and change questions. Do not expect the run to be cheaper. The 25 Grafana tool descriptions are still loaded (`allowed:` lists `mcp__grafana` as well), so the input tokens stay high, and the cost of two runs of the same question can differ by more than the change itself. Dropping `mcp__grafana` from the list would remove that weight, and it would also remove the agent's access to metrics and logs. Read the answer, with the run folder name from your last line. Replace `<run>` with it.

```bash
jq '{summary, owners, recent_changes}' runs/<run>/answer.json
```

[ Expected output ]

```text
{
  "summary": "Checkout calls seven services: cart, currency, email, flagd, payment, product-catalog and shipping. None of these calls failed in the 30-minute topology window. Its only caller is frontend. The owner is checkout-team, an active team that is not stale, last_verified 2026-11-20. One change in the last hour: a deploy to currency at 2026-12-17T18:39:50Z lowered its CPU limit to 10m and moved it from revision 12 to 13, so the last good revision is 12. Currency is a callee of checkout. The change is evidence that something changed, not proof of a cause.",
  "owners": [
    {
      "service": "checkout",
      "owner": "checkout-team",
      "last_verified": "2026-11-20",
      "stale": false,
      "note": "Active owner, source: quarterly ownership review, 27 days old, tier-1."
    }
  ],
  "recent_changes": [
    {
      "service": "currency",
      "at": "2026-12-17T18:39:50Z",
      "kind": "deploy",
      "summary": "currency: CPU limit lowered to 10m; revision 12 -> 13; actor unknown",
      "last_good_revision": "12"
    }
  ]
}
```

`owners` names `checkout-team` with its `last_verified` date, and `recent_changes` lists `currency` with its last good revision. The agent's wording differs from run to run, and it may list more owners than the question asked for. Read each entry against the tool result: an `owners` entry must match `bin/ctx owner <service>`, and a deploy is a change to a service, not a change of its owner. The check below compares both. The agent never touched `ctx-edit`, and the hook would have refused it: the owner of shipping, which you fixed by hand in Part C, is not something it can change.

Run the course check. It reads your files and the latest run, and never calls a model.

```bash
make check-m3
```

[ Expected output ]

```text
PASS  topology: context/topology.json has the edge checkout -> payment (17 edges, built 2026-12-17T18:39:19Z)
PASS  ledger: the currency deploy is recorded with its last good revision (12)
PASS  owner: checkout is owned by checkout-team
PASS  CMDB: every fact has a last_verified date
PASS  planned failure fixed: shipping has an active owner, verified recently
PASS  allowlist: Bash(ctx *) is allowed, and nothing broader or writing
PASS  surfaces: evals/m3-surfaces.json is filled for cli, http and mcp
PASS  agent answer lists currency under recent_changes with its last good revision
PASS  agent answer names the owner of checkout
PASS  every owner in the answer carries a last_verified date
PASS  every owner in the answer matches the CMDB, and no note claims an owner changed
PASS  the agent never reached for a write command
```

Twelve lines, every one `PASS`. A `FAIL` line names what to fix. Without a login or key, the agent lines read the supplied runs and end with `(recorded run)`.

:::tip[Evidence]

`runs/<run>/answer.json` proves the milestone: `currency` under `recent_changes` with `last_good_revision`, `checkout-team` under `owners` with a date that matches the CMDB. `tool-calls.jsonl` in the same folder proves the agent read and never wrote.

:::

## If something goes wrong

- `make orders N=12` reports `12 000` instead of `12 200`: the shop's port-forward is not running. Run `make port-forward` and place the orders again. The topology stays empty until some orders have gone through.
- `bin/topology build` finds no edges, or `bin/tq` prints nothing: the Grafana port-forward is not running, or Tempo has not paired spans yet. Run `make grafana`, place orders and wait a minute.
- `bin/operator` stops with `Failed to authenticate`: the Claude Code login has expired, or only a shell variable held your key. Run `claude auth login`, or put `ANTHROPIC_API_KEY=...` in `operator/agent.env`, and run it again.
- `bin/operator` says there is no token: run `make operator-setup` with the Grafana port-forward running.

## Summary

You wrote the topology file from the service graph and read it with a helper that only reads. You recorded a bad deploy in a ledger with the revision to go back to, and corrected a CMDB owner that had gone stale. You asked one question through three tool surfaces and compared tokens, time and lines of setup. Then you added one allowlist rule, and the agent went from `not_enough_evidence` to an answer on dependencies, owners and recent changes from tool results.

You will meet this again in modules 5, 6, 8 and 9: alert grouping uses the topology, root cause analysis uses topology and changes as evidence, and the rollbacks use the last good revision you recorded here. Run the Teardown at the end of the page, after any optional section.

---

## Optional: Compare trace topology with Kubernetes topology

About 6 minutes. Kubernetes knows what exists, and traces know what talked. List the Services Kubernetes has, then the services the topology file has, and look for the difference. Run both commands.

```bash
kubectl get svc -o name
jq -r '.edges[] | .from, .to' context/topology.json | sort -u
```

[ Expected output ]

```text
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
shipping
user
valkey-cart
```

The first 15 lines are Kubernetes, the rest are the topology file. Kubernetes lists `image-provider`, `otel-collector` and here `quote`, which no edge mentions (nobody called them through a traced call in the window), and the topology file has `user`, which is not a Kubernetes Service at all. Neither list is the truth alone. Run `bin/topology build` again after a few more orders and see which names appear.

## Optional: Load a second MCP server and measure the context cost

About 8 minutes. Every MCP server you load adds its tool descriptions to every turn. Save the size of the Grafana server's descriptions, then the same for a small second server, `mcp-server-time`, which tells the time. Run the three commands. The first start of a server downloads it.

```bash
bin/check-mcp --save
bin/check-mcp --server time --save
cat evals/m3-mcp-cost.json
```

[ Expected output ]

```text
PASS  grafana MCP server started (protocol 2025-11-25), 25 tools, 37933 bytes of tool descriptions and schemas
saved grafana in evals/m3-mcp-cost.json
PASS  one read-only query through the server answered: {"content": [{"type": "text", "text": "{\"data\":[{\"metric\":{},\"value\":[1797532952.391,\"2\"]}],\"exploreUrl\":\"http://localhost:3000/explore?panes=%7B%22a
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

The time server adds 3 tools and 4,630 bytes, about 12 percent on top of the 37,933 bytes of the Grafana server. That size is the stable fact: it does not change from run to run. Now measure what it does to a run. A single run is a noisy measurement, because the agent decides how many calls and turns to make. So run the same question twice with the second server loaded, and once without, each in its own folder. The `EXTRA_MCP=time` lines load the second server; the runs do not touch your table from Part D. Run these three commands. They call a model, and each costs between $0.10 and $0.28.

```bash
EXTRA_MCP=time SURFACE=mcp RUN_PREFIX=m3-extra bin/operator "What calls payment, and what changed in the last hour?"
EXTRA_MCP=time SURFACE=mcp RUN_PREFIX=m3-extra bin/operator "What calls payment, and what changed in the last hour?"
SURFACE=mcp RUN_PREFIX=m3-plain bin/operator "What calls payment, and what changed in the last hour?"
```

Each prints a result block like the ones in Part D. Compare the runs. Each line is the run folder, the turns, the input tokens, the input tokens per turn, and the cost. Your `mcp` run from Part D is the first line.

```bash
jq -r '[.run.id, .turns, .tokens.input, (.tokens.input / .turns | floor), .cost_usd] | @tsv' runs/m3-mcp-*/answer.json runs/m3-plain-*/answer.json runs/m3-extra-*/answer.json
```

[ Expected output ]

```text
m3-mcp-20261218-001037	4	71317	17829	0.2826
m3-plain-20261218-001340	6	108779	18129	0.1398
m3-extra-20261218-001238	6	112561	18760	0.2239
m3-extra-20261218-001302	6	112555	18759	0.0994
```

Three things hold in the captured runs, and one does not. The total input tokens follow the number of turns: the Part D run took 4 turns and the others 6. Per turn, the runs with the time server carried about 600 to 700 tokens more (18,760 against 18,129), which is what 4,630 bytes of descriptions comes to. The two identical `extra` runs differ by $0.12 in cost for the same tokens, so cost is not a reliable signal here: how much of the context the model reads from its cache varies. Treat the per-turn token count and the byte size as the measurement, and your own runs as a check on the direction, not on the size. The agent did not need the time tool and still carried its description on every turn.

## Optional: Describe one HTTP endpoint in UTCP form and call it with a UTCP client

About 8 minutes. UTCP (Universal Tool Calling Protocol) is a way to describe a tool in a file, so a client can call it directly with no server in between. The file `context/utcp/prometheus.json` is a UTCP manual with one tool: an HTTP GET to Prometheus through Grafana. Read it. Run this.

```bash
cat context/utcp/prometheus.json
```

[ Expected output ]

```text
{
  "manual_version": "1.0.0",
  "utcp_version": "1.0.1",
  "tools": [
    {
      "name": "prometheus_query",
      "description": "Run one instant PromQL query against the course's Prometheus, through Grafana's read-only data source proxy.",
      "inputs": {
        "type": "object",
        "properties": {"query": {"type": "string", "description": "a PromQL expression"}},
        "required": ["query"]
      },
      "tool_call_template": {
        "call_template_type": "http",
        "url": "http://localhost:3000/api/datasources/proxy/uid/prometheus/api/v1/query",
        "http_method": "GET",
        "auth": {"auth_type": "basic", "username": "admin", "password": "admin"}
      }
    }
  ]
}
```

The `inputs` say what the tool takes, and `tool_call_template` says how to call it: a plain HTTP GET. The client discovers the manual from a web address, so serve the folder locally. This starts a small file server in the background and keeps its process id in `runs/utcp.pid`, so you can stop it by id later. It prints nothing.

```bash
python3 -m http.server 8099 --directory context/utcp >runs/utcp-server.log 2>&1 & echo $! > runs/utcp.pid
```

Call the tool with a UTCP client. The client reads the manual and makes the HTTP call itself. The first run downloads the client packages.

```bash
uv run --with utcp --with utcp-http bin/utcp-call 'count(traces_service_graph_request_total)'
```

[ Expected output ]

```text
2026-12-18 00:14:11,536 [INFO] discovery.py:29 - Registered auth type: oauth2
...
2026-12-18 00:14:11,713 [INFO] http_communication_protocol.py:165 - Discovering tools from 'prom' (HTTP) at http://localhost:8099/prometheus.json
2026-12-18 00:14:11,726 [INFO] http_communication_protocol.py:232 - Detected UTCP manual from 'prom'.
2026-12-18 00:14:11,726 [INFO] utcp_client_implementation.py:304 - Successfully registered manual 'prom' with 1 tools
2026-12-18 00:14:11,822 [INFO] utcp_client_implementation.py:118 - UTCP client closed, with the protocols it owned.
{"status": "success", "data": {"resultType": "vector", "result": [{"metric": {}, "value": [1797533051.721, "17"]}]}}
```

The `[INFO]` lines say the client registered the manual and found 1 tool; the last line is Prometheus's answer, the same count you asked for in Part A. Compare the setup with MCP: you wrote one manual file and ran no tool server. Stop the file server.

```bash
kill $(cat runs/utcp.pid); rm runs/utcp.pid
```

It prints nothing. `curl -s localhost:8099` now fails to connect.

## Teardown

Currency still carries the bad CPU limit, and it would disturb the next module. Roll it back to the revision the ledger recorded. The target records the rollback in the ledger too. Run it.

```bash
make undo-bad-deploy
```

[ Expected output ]

```text
bin/change run currency rollback "currency: back to the last good revision" -- kubectl rollout undo deployment/currency -n shop --to-revision=$(bin/change last-good currency)
deployment.apps/currency rolled back
Waiting for deployment "currency" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "currency" rollout to finish: 1 old replicas are pending termination...
deployment "currency" successfully rolled out
recorded in context/changes.jsonl: currency rollback from revision 13, new revision 14
```

The last line is the signal that the rollback finished and was recorded. Read the ledger to see both entries.

```bash
bin/ctx changes 60 currency
```

[ Expected output ]

```text
{
  "window_minutes": 60,
  "count": 2,
  "changes": [
    {
      "ts": "2026-12-17T18:42:24Z",
      "service": "currency",
      "kind": "rollback",
      "summary": "currency: back to the last good revision",
      "rolled_back_from": "13",
      "new_revision": "14",
      "actor": "unknown"
    },
    {
      "ts": "2026-12-17T18:39:50Z",
      "service": "currency",
      "kind": "deploy",
      "summary": "currency: CPU limit lowered to 10m (the bad deploy)",
      "last_good_revision": "12",
      "new_revision": "13",
      "actor": "unknown"
    }
  ]
}
```

Two entries now, the `deploy` and the `rollback`. The rollback entry has no `last_good_revision` on purpose: it records the revision it left, so nobody reads a rollback as a place to go back to. Kubernetes gives the rollback a new revision number (14), not the old one. Leave the shop and the telemetry stack running: module 4 builds on this cluster. `make stop` ends the port-forwards if you want them closed.
