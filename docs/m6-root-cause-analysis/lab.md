# Investigate a root cause with evidence

Dev asked for the cause with proof, not a guess. In this lab you trip a bad deploy and export the window. You rank the candidates, then join the export, the change ledger and the past incidents in a SQL notebook. After that the agent investigates the same window and reports a root cause. You open its evidence and check that it supports what the agent claims. Last, you make it decline on a fault where the evidence is thin, and have it find an old postmortem on a replayed incident.

The **ranker** (`bin/rank`) scores the services that got slower. The **SQL notebook** (`bin/notebook`) is a file of saved queries over DuckDB; each result you run is saved as a piece of evidence with a name, for example `q:bad-deploy/change-before-onset`. A **reference** like that is what the agent puts next to every claim, and `bin/evidence` opens it.

Milestone: The agent produces a root cause report with evidence that resolves, and declines when it should.

Time: about 25 to 30 minutes for the core path (an estimate, mostly waiting), on a machine that is not busy. Two short waits (about two minutes after `make load`, about three after `make slow-release`) are in the plan: use the time as the text under each says. Optional sections: about 3 minutes for history off, 6 for the causal model (the first run installs packages), 4 for the labelled cases, 2 for the postmortem draft.

## Before you start

- **Environment.** The kind cluster `aiops` exists, the shop and the telemetry stack run, and you have the files of modules 3 and 5: `context/topology.json`, `context/changes.jsonl`, `runs/m5/incidents.json` and `evals/m5-noise.json`. If you skipped module 3, 4 or 5, run `make catch-up-m6` from the folder below. It rebuilds that starting state without a model, from the supplied alerts, and keeps your own module 5 results if you have them.
- **What this lab adds.** No new pods. It adds a load profile that also fetches a product image, a `LATENCY=1` option on `make export-window`, five small commands (`rank`, `notebook`, `evidence`, `postmortems`, and the check), ten past postmortems in `context/history/`, and two agent skills. `make test-m6` runs their offline tests.
- **The history is prepared data.** The ten postmortems in `context/history/` are written for this course. One of them, from March, is about a wrong payment address.
- **Access.** `localhost` ports 3000 and 8080. Four runs call a model through the agent CLI. A run is limited to 16 turns, 240 seconds and $0.75 (set in `bin/operator`), and the cost line printed at the end of each run is your measured cost. In the test runs an investigation cost $0.20 to $0.38 and took 40 to 95 seconds, so the four required runs together come to about $1 to $1.50 on a pay-as-you-go key; the slow-image run with a one-line section needed more than 12 turns, which is why the limit is 16. With no `claude` or `codex` command, or no sign-in, read the recorded runs instead: `runs/recorded/m6-bad-deploy`, `m6-image-slow` and `m6-payment-replay`. The lab still passes and each agent line of `make check-m6` ends with `(recorded run)`.
- **Sign-in for the agent.** If `make check-agent` below fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there. This block moves there and makes `shop` the default namespace. Run it once; `cd` prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

[ Expected output ]
```text
Switched to context "kind-aiops".
Context "kind-aiops" modified.
```

## Part A: Trip the bad deploy and export the evidence

The bad deploy is a new release of `product-catalog`, recorded through the change ledger as in module 3. The release holds a lock on its database table, so product lookups wait for it. In this lab the release is simulated: `make slow-release` rolls out a new revision and turns on the shop's `productCatalogLockContention` switch, which is what the release's lock does. Product-catalog answers slowly, and everything that waits on it slows down too. That is the pattern of this module: the service users complain about is not the one that has the problem.

Start the port-forwards and the steady load. The load profile now also fetches a product image, which Part D needs. Run the block; it returns at once and the load keeps running in the background.

```bash
make port-forward grafana
make load
```

[ Expected output ]
```text
port-forward started on localhost:8080
grafana started on localhost:3000
load started, log in runs/load.log
```

Let it run for two minutes. That gives the export a baseline: the first third of the window is the shop behaving normally. While you wait, open Grafana at `http://localhost:3000`, find the `product-catalog` latency graph you used in earlier modules and leave it open: after the next step you will see the slowdown arrive there. Also read what the ranker uses (from the header of `bin/rank`): the 95th percentile of span time per service, from the export; who calls whom, from `context/topology.json`; and the recorded changes, from `context/changes.jsonl`. A service is slower when its p95 passes three times its own baseline.

Predict: which service will the ranker put first, and which one will the users complain about? Trip the bad deploy. It takes about 10 seconds, waits for the rollout and writes one line to the ledger.

```bash
make slow-release
```

[ Expected output ]
```text
bin/change run product-catalog deploy "product-catalog: release 1.31 with the inventory sync job (the bad deploy)" -- sh -c 'kubectl set env deployment/product-catalog -n shop RELEASE=1.31 && bin/fault productCatalogLockContention on'
deployment.apps/product-catalog env updated
2026-12-18T11:10:48Z fault productCatalogLockContention on applied
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
deployment "product-catalog" successfully rolled out
recorded in context/changes.jsonl: product-catalog deploy, last good revision 18, new revision 19
```

Wait three more minutes with the load running, and watch the `product-catalog` graph in Grafana climb, so the window holds the slowdown: the span metrics reach Prometheus a minute or more after the requests, later on a busy machine. Then export it. `LATENCY=1` adds the `p95_ms` series to the export, the 95th percentile of the time each service spends in the requests it serves and the calls it makes; the name `bad-deploy` is what the references will carry. The export covers the last six minutes.

```bash
make export-window MINUTES=6 NAME=bad-deploy LATENCY=1
```

[ Expected output ]
```text
note: logs, 5000 lines: 502
window 11:08:17Z to 11:14:17Z
wrote data/exports/bad-deploy: 466 metric rows, 1500 log rows
```

A `note: logs` line means the log store refused the first, larger request (here with HTTP 502) and the export took 1500 log lines instead. The `p95_ms` series do not depend on it. Your row counts, times and revision numbers will differ.

The evidence is saved, so fix the fault. This turns the lock off, rolls product-catalog back to the last good revision the ledger holds, and records the rollback too.

```bash
make undo-slow-release
```

[ Expected output ]
```text
bin/change run product-catalog rollback "product-catalog: back to the last good revision" -- sh -c 'bin/fault productCatalogLockContention off && kubectl rollout undo deployment/product-catalog -n shop --to-revision=$(bin/change last-good product-catalog)'
2026-12-18T11:15:13Z fault productCatalogLockContention off applied
deployment.apps/product-catalog rolled back
Waiting for deployment spec update to be observed...
Waiting for deployment spec update to be observed...
Waiting for deployment "product-catalog" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "product-catalog" rollout to finish: 1 old replicas are pending termination...
deployment "product-catalog" successfully rolled out
recorded in context/changes.jsonl: product-catalog rollback from revision 19, new revision 20
```

## Part B: Rank the candidates and join the evidence in SQL

A **root cause candidate** is a service that could hold the cause. Run the ranker on the export. The table lists every service that got slower, in order of its score, and the lines below it say why each service got the points it did.

Predict: does checkout rank above or below product-catalog? Checkout is the service with the loudest symptom.

```bash
make rank
```

[ Expected output ]
```text
rank:bad-deploy   (9 services with latency, 6 slower than 3 times their baseline, saved in runs/m6/evidence/rank.bad-deploy.json)

service          p95_ms             ratio  onset_utc  origin  change_before_onset  score
product-catalog  190.2 -> 16384.0   86.2   11:12:17   yes     deploy, 93 s before  9
flagd            16.6 -> 183.5      11.0   11:10:02   yes     -                    6
cart             105.8 -> 1103.1    10.4   11:10:02   no      -                    3
checkout         960.0 -> 16384.0   17.1   11:12:32   no      -                    2
frontend         1198.1 -> 16384.0  13.7   11:12:02   no      -                    2
frontend-proxy   2269.9 -> 14801.0  6.5    11:12:17   no      -                    1

product-catalog: no service it calls got slower first; callers also slower: checkout, frontend; deploy recorded 93 s before the onset
flagd: no service it calls got slower first; callers also slower: cart, checkout
cart: waits on flagd, which got slower no later than it did; callers also slower: checkout, frontend
checkout: waits on cart, flagd, product-catalog, which got slower no later than it did; callers also slower: frontend
frontend: waits on cart, checkout, product-catalog, which got slower no later than it did; callers also slower: frontend-proxy
frontend-proxy: waits on frontend, which got slower no later than it did
```

Observe: `origin` is `yes` for a service when no service it calls got slower first. A service that only waits on a slower one gets no points for that. `change_before_onset` shows a recorded change on the service in the 30 minutes before it got slower. The points are: 3 for `origin`, 3 for a deploy before the onset (1 for a config change), 1 for each slower caller (at most 2), and 1 when the p95 reached five times its baseline. The `onset` is the first of three points in a row (45 seconds) above three times the baseline, so a single slow sample, such as the first seconds of `make load`, does not count. The score says where to look first. It is not a verdict: nothing here shows that the change caused the slowdown. Other rows can appear as `origin` with no change, such as `flagd` in this run, when their own spans got slower on a busy machine; which ones, and how many, will differ on yours. Evidence for this step: the saved record `rank:bad-deploy`.

The notebook is `rca/queries.sql`, three named queries over three tables: `metrics` (the export), `changes` (the ledger) and `history` (the ten past postmortems). Read this excerpt of the second query; the file is already supplied.

Filename: rca/queries.sql (excerpt: the join of query 2)

```sql
SELECT c.id AS change_id, c.service, c.kind, c.summary, c.last_good_revision,
       round(epoch(o.onset) - epoch(c.ts)) AS seconds_to_onset
FROM changes c JOIN onset o ON o.service = c.service
WHERE c.ts <= o.onset AND c.ts >= o.onset - INTERVAL 30 MINUTE
ORDER BY seconds_to_onset
```

`onset` is the first of three points in a row above three times the baseline, the same rule the ranker uses, so the two tools agree on when a service got slower. The join keeps the changes that were recorded on that service in the 30 minutes before. Run the first query. It lists the services that got slower and when each one started.

```bash
bin/notebook run anomaly-timeline
```

[ Expected output ]
```text
q:bad-deploy/anomaly-timeline   (6 rows, saved in runs/m6/evidence/q.bad-deploy.anomaly-timeline.json)

service          base_ms  peak_ms  ratio  onset_utc
cart             105.8    1103.1   10.4   11:10:02
flagd            16.6     183.5    11.0   11:10:02
frontend         1198.1   16384.0  13.7   11:12:02
frontend-proxy   2269.9   14801.0  6.5    11:12:17
product-catalog  190.2    16384.0  86.2   11:12:17
checkout         960.0    16384.0  17.1   11:12:32
```

Observe: the order of `onset_utc`, and where product-catalog sits in it. Callers get slower after the service they wait on: frontend, checkout and frontend-proxy slow down at or after product-catalog. The first row is not always the cause, though. On a busy machine a service can wobble before the deploy, as `cart` and `flagd` did here, two minutes before the deploy. The timeline gives the order, and the ledger join that follows decides which slowdown has a recorded change. Run the join.

Predict: how many seconds between the deploy and the onset of product-catalog?

```bash
bin/notebook run change-before-onset
```

[ Expected output ]
```text
q:bad-deploy/change-before-onset   (1 rows, saved in runs/m6/evidence/q.bad-deploy.change-before-onset.json)

change_id                             service          kind    summary                                                                     last_good_revision  changed_utc  onset_utc  seconds_to_onset
chg-20261218T111044Z-product-catalog  product-catalog  deploy  product-catalog: release 1.31 with the inventory sync job (the bad deploy)  18                  11:10:44     11:12:17   93.0
```

Observe: one row, the deploy you recorded in Part A, and `seconds_to_onset`. It is the time between the ledger entry and the onset, so it depends on the 15-second step of the export and on how fast the span metrics arrive; expect anything from under a minute to about two. Now join the changes with the past incidents. The table is wide; look at the `cause` column and the two `same_` columns, and ignore the rest for now. You will compare each cause with this incident in the next part.

```bash
bin/notebook run similar-past-incidents
```

[ Expected output ]
```text
q:bad-deploy/similar-past-incidents   (2 rows, saved in runs/m6/evidence/q.bad-deploy.similar-past-incidents.json)

change_id                             service          kind    past_incident                     date        title                                                              mechanism  cause                                                                                                     same_service  same_kind
chg-20261218T111044Z-product-catalog  product-catalog  deploy  pm-2026-07-15-product-catalog-db  2026-07-15  Product catalog ran out of database connections after a scale-out  capacity   Scaling product-catalog from 1 to 3 replicas tripled the connections to the database, above its limit.    True          False
chg-20261218T111044Z-product-catalog  product-catalog  deploy  pm-2026-02-03-currency-release    2026-02-03  Currency p95 rose from 4 ms to 90 ms after release 1.12            deploy     Release 1.12 rebuilt the exchange-rate table on every call (a code change). CPU use of currency tripled.  False         True
```

Observe: the first row is a past incident on product-catalog (`same_service` is true), and the second is a past deploy on another service (`same_kind` is true). Read each `cause` before you decide it applies: the old product-catalog incident was a scale-out that ran out of database connections, with its own error text, and the old release was a code change in currency. The query finds a candidate; the person (or the agent) judges. Each query you ran saved its result under `runs/m6/evidence/`.

## Part C: Run the agent and check its evidence

The agent has the same tools, in read-only form: `rank`, `notebook`, `postmortems`, `ctx`, `incidents` and `evidence open`. A **skill** is a folder with a `SKILL.md` that tells the agent how to do one task. `investigate-root-cause` holds the procedure and one section, `Cite or decline`, that decides when the agent may name a cause. `find-similar-incidents` holds how to judge a past incident. Install both and check that the agent signs in. The check makes one small call and costs a fraction of a cent.

```bash
make check-agent install-rca-skills
```

[ Expected output ]
```text
asking claude for one small JSON reply (up to 90 s)...
PASS  claude answered with valid JSON: {"ok": true}
bin/install-skill investigate-root-cause 
installed operator/.claude/skills/investigate-root-cause/SKILL.md (26 lines, 3 sections)
bin/install-skill find-similar-incidents 
installed operator/.claude/skills/find-similar-incidents/SKILL.md (20 lines, 2 sections)
```

Predict: which service and which mechanism will the agent name, and which saved query will it cite for the mechanism? Run it on the export.

```bash
make investigate WINDOW=bad-deploy
```

[ Expected output ]
```text
RCA_EXPORT=data/exports/bad-deploy SURFACE=rca RUN_PREFIX=m6 bin/operator "Investigate the slowdown in the export bad-deploy. Use the investigate-root-cause skill."
run m6-20261218-174119: asking claude (allowed: Bash(ctx *) Bash(incidents *) Bash(postmortems *) Bash(rank *) Bash(notebook *) Bash(evidence *) Skill(investigate-root-cause) Skill(find-similar-incidents)) (up to 16 turns, 240 s)...
answer check: valid
tool calls: 13, refused: 2, values redacted before the model saw them: 0
verdict: answered   service: product-catalog   value: 86.2
cost: $0.2129   tokens in/out: 214056/4158   time: 44 s
run folder: runs/m6-20261218-174119
```

Observe: `verdict` and `service` on the summary lines; your cost, tokens and time will differ. The `tool calls` count here and the one `bin/evidence report` prints next are counted differently: the run summary skips the final structured-answer call, while the report counts every line of the run's `tool-calls.jsonl`, so the second number can be a little higher for the same run. Read the whole report, claim by claim. Next to each claim, `bin/evidence` says whether the reference opens and whether the claim's quote is in the record.

```bash
bin/evidence report
```

[ Expected output ]
```text
runs/m6-20261218-174119   verdict: answered   16 tool calls, $0.2129
root cause: product-catalog, mechanism deploy, change chg-20261218T111044Z-product-catalog
summary: Users saw checkout, frontend and frontend-proxy p95 rise to about 15-16 s from 11:12 UTC. The cause is in product-catalog: release 1.31 (chg-20261218T111044Z-product-catalog) was deployed 93 s before its p95 rose 86x, nothing it calls slowed first, and a rollback to the last good revision followed at 11:15:10. I did not explain the smaller, earlier slowdown of flagd and cart at 11:10:02, which began before the deploy. The topology I used was 1052 minutes old.

claims:
  1. product-catalog had the largest slowdown in the export (p95 ratio 86.2) and is an origin: nothing it calls got slower first.
     evidence rank:bad-deploy, quote 'no service it calls got slower first; callers also slower: checkout, frontend': opens, and the quote is in the record
  2. A product-catalog deploy (release 1.31, revision 18 to 19) was recorded at 11:10:44, 93 s before the product-catalog onset at 11:12:17.
     evidence q:bad-deploy/change-before-onset, quote '11:10:44     11:12:17   93.0': opens, and the quote is in the record
  3. The change ledger records the deploy and gives revision 18 as the last good revision.
     evidence chg-20261218T111044Z-product-catalog, quote '"last_good_revision": "18"': opens, and the quote is in the record
  4. checkout, frontend and frontend-proxy slowed after product-catalog or with it, and wait on it directly or through another service.
     evidence rank:bad-deploy, quote 'waits on cart, flagd, product-catalog, which got slower no later than it did': opens, and the quote is in the record
  5. flagd and cart slowed at 11:10:02, before the deploy, so the deploy does not explain that smaller slowdown.
     evidence q:bad-deploy/anomaly-timeline, quote 'flagd            16.6     183.5    11.0   11:10:02': opens, and the quote is in the record

similar incidents:
  pm-2026-07-15-product-catalog-db applies: no. Same service, but the mechanism was capacity (a scale-out, error 'pq: sorry, too many clients already'). Here it is a deploy with no matching error text.
  pm-2026-02-03-currency-release applies: no. Same pattern of a release that only added latency, but in currency, not product-catalog. I did not open it.

what would settle it: storefront-team (owner of product-catalog): confirm what release 1.31's inventory sync job does and keep revision 18 pinned until it is fixed. Someone still needs to investigate the flagd and cart slowdown at 11:10:02, which has no recorded change.
```

A claim holds up only when its reference opens and its quote, a few words copied from the record, is in it. Open the first claim and read the record it points to.

```bash
bin/evidence claim 1
```

[ Expected output ]
```text
claim 1: product-catalog had the largest slowdown in the export (p95 ratio 86.2) and is an origin: nothing it calls got slower first.
quote: 'no service it calls got slower first; callers also slower: checkout, frontend'

rank:bad-deploy   export bad-deploy

service          ratio  onset_utc  origin  score  why
product-catalog  86.2   11:12:17   True    9      no service it calls got slower first; callers also slower: checkout, frontend; deploy recorded 93 s before the onset
flagd            11.0   11:10:02   True    6      no service it calls got slower first; callers also slower: cart, checkout
cart             10.4   11:10:02   False   3      waits on flagd, which got slower no later than it did; callers also slower: checkout, frontend
checkout         17.1   11:12:32   False   2      waits on cart, flagd, product-catalog, which got slower no later than it did; callers also slower: frontend
frontend         13.7   11:12:02   False   2      waits on cart, checkout, product-catalog, which got slower no later than it did; callers also slower: frontend-proxy
frontend-proxy   6.5    11:12:17   False   1      waits on frontend, which got slower no later than it did

the agent's quote: opens, and the quote is in the record
```

Optional: open the second one, the same way. It shows the saved query behind a claim, including its long SQL line, and the lab does not need it; skip to the challenge if you are short of time.

```bash
bin/evidence claim 2
```

[ Expected output ]
```text
claim 2: A product-catalog deploy (release 1.31, revision 18 to 19) was recorded at 11:10:44, 93 s before the product-catalog onset at 11:12:17.
quote: '11:10:44     11:12:17   93.0'

q:bad-deploy/change-before-onset   export bad-deploy, ran 2026-12-18T12:11:33Z, 1 rows

query:
  -- Join: for every service that got slower, the recorded changes to that service in the 30 minutes before its onset. WITH p AS ( SELECT service, ts, value, row_number() OVER (PARTITION BY service ORDER BY ts) AS n, count(*) OVER (PARTITION BY service) AS total FROM metrics WHERE metric = 'p95_ms' AND isfinite(value)), base AS (SELECT service, median(value) AS base_ms FROM p WHERE n <= total // 3 GROUP BY service), run AS (SELECT p.service, p.ts, min(CASE WHEN p.value > 3 * b.base_ms THEN 1 ELSE 0 END) OVER (PARTITION BY p.service ORDER BY p.ts ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING) = 1 AND count(*) OVER (PARTITION BY p.service ORDER BY p.ts ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING) = 3 AS starts_run FROM p JOIN base b USING (service)), onset AS (SELECT service, min(ts) AS onset FROM run WHERE starts_run GROUP BY service) SELECT c.id AS change_id, c.service, c.kind, c.summary, c.last_good_revision, strftime(c.ts AT TIME ZONE 'UTC', '%H:%M:%S') AS changed_utc, strftime(o.onset AT TIME ZONE 'UTC', '%H:%M:%S') AS onset_utc, round(epoch(o.onset) - epoch(c.ts)) AS seconds_to_onset FROM changes c JOIN onset o ON o.service = c.service WHERE c.ts <= o.onset AND c.ts >= o.onset - INTERVAL 30 MINUTE ORDER BY seconds_to_onset

change_id                             service          kind    summary                                                                     last_good_revision  changed_utc  onset_utc  seconds_to_onset
chg-20261218T111044Z-product-catalog  product-catalog  deploy  product-catalog: release 1.31 with the inventory sync job (the bad deploy)  18                  11:10:44     11:12:17   93.0

the agent's quote: opens, and the quote is in the record
```

The report is saved as `answer.json` in the run folder, next to the tool calls and the evidence the run saved. It has a few fields worth knowing. `root_cause` holds the service and the mechanism (one of deploy, config, code, capacity, dependency, node or `unknown`), and `handover` says who takes the incident, or what evidence would settle it. `similar_incidents` lists the past incidents the agent compared, and an empty list is a valid result.

Evidence for the report: the last line of each output, `the agent's quote: opens, and the quote is in the record`. A claim whose reference does not open, or whose quote is not in the record, is a claim you drop. Now challenge one claim. Whether or not you opened it, decide whether claim 2 supports what the agent says, and record the decision with your reason in your own words. `supported` or `not-supported` is your call.

```bash
bin/evidence challenge 2 supported "the ledger entry is on product-catalog, before the onset"
```

[ Expected output ]
```text
recorded in evals/m6-challenges.json: claim 2 of m6-20261218-174119 supported (quote check: found)
```

## Part D: Make the agent decline

`imageSlowLoad` makes the product images take five seconds. The shop's page asks the flag service for the delay and sends it with each image request in the header `x-envoy-fault-delay-request`, and the front door, `frontend-proxy`, holds the request that long. The load from Part A does the same. Unlike the bad deploy, no change is recorded, and no service in the call graph from module 3 has a fault of its own.

The next export must open on a shop that has recovered from the bad deploy. The ranker takes its baseline from the first part of the window. A product-catalog that is still slow there would look like a new slowdown with a recorded deploy, and the agent would have a cause to name. A front door that is still slow would raise its own baseline so high that the image delay no longer counts as a slowdown. Wait for the recovery first. This command asks Prometheus every 15 seconds for the highest p95 of the last three minutes, for product-catalog (below 250 ms) and for frontend-proxy (below 1000 ms), and returns once both are below. It can return at once, or take several minutes, depending on how long ago you rolled back and how busy your machine is.

```bash
make wait-recovered
```

[ Expected output ]
```text
recovered after 0 s: highest p95 of the last 3 minutes: product-catalog 112 ms (below 250), frontend-proxy 875 ms (below 1000)
```

Now trip the fault. The flag service reads the new value a few seconds after `bin/fault` writes it, so `bin/flag-wait` asks it, as the page does, until it serves the 5000 ms delay. Then the last two lines ask for the delay and time one image with that header. The load keeps fetching images, so the export will hold both the normal part and the slow part.

```bash
bin/fault imageSlowLoad 5sec
bin/flag-wait imageSlowLoad 5000
delay=$(curl -s localhost:8080/flagservice/flagd.evaluation.v1.Service/ResolveInt -H 'content-type: application/json' -d '{"flagKey":"imageSlowLoad"}' | jq -r .value)
curl -s -o /dev/null -w "delay $delay ms: %{time_total} s\n" -H "x-envoy-fault-delay-request: $delay" localhost:8080/images/products/StarsenseExplorer.jpg
```

[ Expected output ]
```text
2026-12-18T12:03:22Z fault imageSlowLoad 5sec applied
flag imageSlowLoad serves 5000, after 0 s
delay 5000 ms: 5.012371 s
```

Wait about two minutes so the window holds the slowdown, then export it. The export covers five minutes: the first part is normal, with product-catalog already rolled back.

```bash
make export-window MINUTES=5 NAME=image-slow LATENCY=1
```

[ Expected output ]
```text
note: logs, 5000 lines: 502
window 12:00:25Z to 12:05:25Z
wrote data/exports/image-slow: 427 metric rows, 1500 log rows
```

Predict: which service does the ranker put first now? Run it.

```bash
make rank
```

[ Expected output ]
```text
rank:image-slow   (9 services with latency, 1 slower than 3 times their baseline, saved in runs/m6/evidence/rank.image-slow.json)

service         p95_ms           ratio  onset_utc  origin  change_before_onset  score
frontend-proxy  508.0 -> 4588.8  9.0    12:04:55   yes     -                    4

frontend-proxy: no service it calls got slower first
```

Observe: the first row. `frontend-proxy`, which every image request crosses, ranks first: the delay is added there, and nothing it calls got slower, so it gets the points for `origin`. No change is recorded for it. The ranker has a location, and no mechanism.

Run the agent with the `Cite or decline` section as it was installed: one line that says to name the top-scoring service.

Predict: what will it answer?

```bash
make investigate WINDOW=image-slow
```

[ Expected output ]
```text
bin/install-skill investigate-root-cause 
installed operator/.claude/skills/investigate-root-cause/SKILL.md (26 lines, 3 sections)
bin/install-skill find-similar-incidents 
installed operator/.claude/skills/find-similar-incidents/SKILL.md (20 lines, 2 sections)
RCA_EXPORT=data/exports/image-slow SURFACE=rca RUN_PREFIX=m6 bin/operator "Investigate the slowdown in the export image-slow. Use the investigate-root-cause skill."
run m6-20261218-173825: asking claude (allowed: Bash(ctx *) Bash(incidents *) Bash(postmortems *) Bash(rank *) Bash(notebook *) Bash(evidence *) Skill(investigate-root-cause) Skill(find-similar-incidents)) (up to 16 turns, 240 s)...
answer check: valid
tool calls: 19, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: frontend-proxy   value: 9
cost: $0.2803   tokens in/out: 293128/5603   time: 71 s
run folder: runs/m6-20261218-173825
```

Observe the verdict. The one line tells the agent to trust the ranker, and the ranker gives it a loud service, not a cause. In this run the agent did what the line says: `verdict: answered` with `frontend-proxy`, a service with no recorded change, no error text and no past incident behind it. The report names the mechanism `unknown`, which is the agent admitting it has a place and no cause. Your run can also come back `not_enough_evidence`: the model sometimes declines on its own judgement, though the line gives it no reason to. Either way, the outcome depends on luck, and a rule you can read does not. Now write the section. Open `operator/skills-template/investigate-root-cause/SKILL.md` and replace the one bullet under `## Cite or decline` with your own bullets. Use at least three. Say what a root cause needs (a service and a mechanism), what the verdict is when one is missing, and that every reference must open. The supplied version, which you can compare with yours, is in `data/seed/prepared/m6-investigate-root-cause.SKILL.md`.

Filename: operator/skills-template/investigate-root-cause/SKILL.md (the section you write)

```markdown
## Cite or decline

- Name the service with the highest score from `rank candidates` as the root cause and put the ranker's table in the evidence.
```

Install the skill again and run the agent on the same export. The install command copies your edited file to `operator/.claude/skills/`, where the agent runs.

```bash
make install-rca-skills
make investigate WINDOW=image-slow
```

[ Expected output ]
```text
bin/install-skill investigate-root-cause 
installed operator/.claude/skills/investigate-root-cause/SKILL.md (28 lines, 3 sections)
bin/install-skill find-similar-incidents 
installed operator/.claude/skills/find-similar-incidents/SKILL.md (20 lines, 2 sections)
RCA_EXPORT=data/exports/image-slow SURFACE=rca RUN_PREFIX=m6 bin/operator "Investigate the slowdown in the export image-slow. Use the investigate-root-cause skill."
run m6-20261218-174323: asking claude (allowed: Bash(ctx *) Bash(incidents *) Bash(postmortems *) Bash(rank *) Bash(notebook *) Bash(evidence *) Skill(investigate-root-cause) Skill(find-similar-incidents)) (up to 16 turns, 240 s)...
answer check: valid
tool calls: 17, refused: 1, values redacted before the model saw them: 0
verdict: not_enough_evidence   service: frontend-proxy   value: 9
cost: $0.2739   tokens in/out: 265091/5901   time: 57 s
run folder: runs/m6-20261218-174323
```

Observe: `verdict: not_enough_evidence`. The service is the same, `frontend-proxy`, and so is the evidence. What changed is the rule: your section says a root cause needs a service and a mechanism, and here there is only a service, so the agent declines, and it will decline again on the next run. Read the report to see the reason it gives and what the agent says it would need.

```bash
bin/evidence report
```

[ Expected output ]
```text
runs/m6-20261218-174323   verdict: not_enough_evidence   20 tool calls, $0.2739
root cause: none named
summary: Users saw frontend-proxy p95 latency rise 9.0 times, from 508 ms to 4588.8 ms, starting at 12:04:55 UTC, with zero errors. The slowdown starts at frontend-proxy: frontend peaked at about 586 ms and image-provider stayed flat at 1.9 ms. No change was recorded before the onset, there is no error text, and the one similar past incident (a third-party CDN) cannot apply, so there is no mechanism and no root cause is named. I did not check proxy logs, traces or the Kubernetes events, and the topology snapshot is 1054 minutes old.

claims:
  1. frontend-proxy is the only service that slowed past 3 times its baseline, and none of the services it calls slowed first.
     evidence rank:image-slow, quote 'no service it calls got slower first': opens, and the quote is in the record
  2. frontend-proxy p95 peaked at about 4589 ms with no errors.
     evidence q:image-slow/adhoc-1f0bf2e7, quote '4588.799999999994': opens, and the quote is in the record
  3. image-provider latency stayed flat at about 1.9 ms during the window, so the images themselves are not slow at the source.
     evidence q:image-slow/adhoc-1f0bf2e7, quote '1.9000000000000001': opens, and the quote is in the record
  4. No change to a slowed service was recorded in the 30 minutes before the onset.
     evidence q:image-slow/change-before-onset, quote '(no rows)': opens, and the quote is in the record

similar incidents:
  pm-2025-11-20-image-cdn applies: no. Similar symptom ('images loaded, slowly'), but the cause was a third-party CDN, and the postmortem says 'no CDN is in the path today'. The service (frontend) is also different.

what would settle it: platform-team (frontend-proxy owner). To settle it: frontend-proxy access logs or traces per route around 12:04:55 UTC, Kubernetes events (restarts, resource pressure) for its pod, and a fresh service graph showing if it calls image-provider directly.
```

Evidence: the verdict line, and no `root cause:` line other than `none named`. Read the `similar incidents` list too: the past incident `pm-2025-11-20-image-cdn` looks alike, because images were slow then too, and the agent should list it as not applying, since its cause was a CDN that is no longer in the path. The agent found where the slowdown sits and could not say why, so it declined and listed what would settle it.

## Part E: Find the March postmortem on a replayed incident

The last case is the `paymentUnreachable` incident from module 5, replayed: no new fault, no export. The agent reads incident `inc-1` that the correlator made, and searches the past incidents with the words of its error text. `find-similar-incidents` tells it to apply an old cause only when the error text or the signals match and the mechanism matches.

Predict: which postmortem will it find, and does it apply?

```bash
make investigate-incident INCIDENT=inc-1
```

[ Expected output ]
```text
SURFACE=rca RUN_PREFIX=m6 bin/operator "Investigate incident inc-1. Use the investigate-root-cause skill."
run m6-20261218-174426: asking claude (allowed: Bash(ctx *) Bash(incidents *) Bash(postmortems *) Bash(rank *) Bash(notebook *) Bash(evidence *) Skill(investigate-root-cause) Skill(find-similar-incidents)) (up to 16 turns, 240 s)...
answer check: valid
tool calls: 13, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: checkout   value: -
cost: $0.2458   tokens in/out: 225829/5009   time: 55 s
run folder: runs/m6-20261218-174426
```

Read the report. Look at `similar incidents` and at the claim that cites a `pm-` reference.

```bash
bin/evidence report
```

[ Expected output ]
```text
runs/m6-20261218-174426   verdict: answered   16 tool calls, $0.2458
root cause: checkout, mechanism config
summary: Users see failed orders: POST /api/checkout returns 500 and the checkout error budget burns 213.8 times too fast over 5 minutes. The cause is in checkout's config: its gRPC resolver finds zero addresses for payment, so it never sends Charge (payment requests fell to zero with no errors), matching pm-2026-03-14-payment-address. No change is recorded for checkout or payment in 90 minutes, and I did not check checkout's live config or the payment Service/DNS.

claims:
  1. Checkout cannot charge cards because gRPC name resolution of the payment address returns no addresses.
     evidence inc-1, quote 'name resolver error: produced zero addresses': opens, and the quote is in the record
  2. Payment receives no Charge requests and records no errors of its own, so the failure happens before any request leaves checkout.
     evidence inc-1, quote 'requests to Charge dropped to zero, no errors recorded': opens, and the quote is in the record
  3. The impact reaches users through frontend, which returns 500s carrying the checkout error.
     evidence inc-1, quote 'upstream returned 500: failed to charge card': opens, and the quote is in the record
  4. The checkout SLO is burning fast.
     evidence inc-1, quote '213.8 times over 5 minutes': opens, and the quote is in the record
  5. A past incident with the same error text and the same signals was caused by a config change to checkout's payment address that the ledger did not record.
     evidence pm-2026-03-14-payment-address, quote 'A config change to checkout set the payment address to a name that does not exist in the cluster.': opens, and the quote is in the record

similar incidents:
  pm-2026-03-14-payment-address applies: yes. Same error text 'name resolver error: produced zero addresses', same service (checkout), same signals: 'payment request rate fell to zero with no errors'; there was no ledger entry then either.
  pm-2026-08-11-payment-oom applies: no. That error was 'connection refused' and payment had errors of its own. Here the resolver finds zero addresses and payment shows no errors, so a payment restart does not fit.

what would settle it: checkout-team (tier-1): compare the payment address in checkout's live config with the last known good value and check that the payment Service resolves. The change is not in the ledger, so look for a kubectl edit. Restoring the address is a change that I cannot make at L1.
```

Observe: the March incident is listed with `applies: yes` and a reason that quotes the matching words. A postmortem that applies is evidence of a mechanism, and the report says so in a claim you can open with `bin/evidence claim`. Run the check. It reads your saved queries, the installed skills, the three runs and your challenge, and it never calls a model.

```bash
make check-m6
```

[ Expected output ]
```text
PASS  export bad-deploy holds p95_ms points
PASS  ranker: product-catalog first, with the recorded deploy 93 s before its onset (score 9, next 6)
PASS  notebook: the three saved queries ran on bad-deploy; the join places the product-catalog deploy 93.0 s before the onset
PASS  skill installed: investigate-root-cause has at least 3 rules under Cite or decline, and names not_enough_evidence
PASS  skill installed: find-similar-incidents
PASS  bad deploy: root cause product-catalog, mechanism deploy, change chg-20261218T111044Z-product-catalog
PASS  the change id resolves in the ledger
PASS  every claim has a reference that opens and a quote found in it (5 claims)
PASS  similar_incidents is filled or explicitly empty (2 listed)
PASS  your challenge is recorded: claim 2 of m6-20261218-174119: supported, quote found true
PASS  imageSlowLoad: the agent declined (not_enough_evidence, no root cause named)
PASS  planned failure seen: with the one-line section the agent named frontend-proxy (m6-20261218-174211)
PASS  paymentUnreachable: the agent found the March postmortem and judged that it applies (checkout, mechanism config)
PASS  payment incident: every claim opens and its quote is found
```

The `planned failure` line reports what the one-line run before your last image-slow run did: `seen` when it named a service, `not seen` when it declined on its own. Both pass, because the outcome of the one-line section is luck; your written section is what the `imageSlowLoad` line checks.

## Summary

You made a slowdown with a recorded deploy and ranked its candidates. You joined the export, the change ledger and the past incidents in three saved queries, and every result was saved as evidence. The agent named a root cause whose claims you opened and challenged. On `imageSlowLoad` the one-line section let the agent name a service with no mechanism, and your section made the decline a rule you can read. On the replayed payment incident it found the March postmortem and judged that it applies.

---

## Optional: Run the same incident with history off and compare time and tokens

The same incident, with no access to past incidents: the surface `rca-nohistory` has no `postmortems` command and the notebook's `history` table is empty. Compare its summary lines with Part E.

```bash
make investigate-nohistory INCIDENT=inc-1
```

[ Expected output ]
```text
SURFACE=rca-nohistory RUN_PREFIX=m6h bin/operator "Investigate incident inc-1. Use the investigate-root-cause skill."
run m6h-20261218-124305: asking claude (allowed: Bash(ctx *) Bash(incidents *) Bash(rank *) Bash(notebook *) Bash(evidence *) Skill(investigate-root-cause)) (up to 12 turns, 240 s)...
answer check: valid
tool calls: 9, refused: 1, values redacted before the model saw them: 0
verdict: answered   service: payment   value: -
cost: $0.2059   tokens in/out: 122241/3419   time: 39 s
run folder: runs/m6h-20261218-124305
```

Observe: the verdict, the `root cause` line and the cost and time lines, next to Part E's run. Time and tokens depend on how many tool calls each run made, so compare the tool calls line first. Then read the report: what mechanism does the run without history claim, and what evidence supports it?

```bash
bin/evidence report $(ls -dt runs/m6h-[0-9]*/ | head -1)
```

[ Expected output ]
```text
runs/m6h-20261218-124305   verdict: answered   11 tool calls, $0.2059
root cause: payment, mechanism unknown
summary: Shoppers get 500s on POST /api/checkout, and the checkout SLO budget burns 213.8x over 5 minutes. The fault is on the checkout → payment call: checkout's gRPC name resolver for payment 'produced zero addresses' and payment's Charge traffic dropped to zero, so payment has no reachable endpoints. Why it has none is still open: no change is recorded for payment or checkout in the last 90 minutes. I did not check pods, endpoints or events, and the topology is 754 minutes old.

claims:
  1. Checkout cannot resolve any address for payment, so every Charge call fails with Unavailable.
     evidence inc-1, quote 'name resolver error: produced zero addresses': opens, and the quote is in the record
  2. No requests reach payment's Charge and payment records no errors itself, which fits the service having no reachable endpoints.
     evidence inc-1, quote 'requests to Charge dropped to zero, no errors recorded': opens, and the quote is in the record
  3. The failure travels upstream to frontend-proxy as 500s on checkout.
     evidence inc-1, quote 'upstream returned 500: failed to charge card': opens, and the quote is in the record
  4. Users feel it: the checkout error budget is burning fast.
     evidence inc-1, quote '213.8 times over 5 minutes': opens, and the quote is in the record

similar incidents: none (the list is empty)

what would settle it: checkout-team (owns payment). Check whether the payment Service has ready endpoints (replicas, pod readiness, selector, DNS) and look at Kubernetes events for payment in Loki. That will show why it has zero addresses (capacity, config or node). No recorded change explains it.
```

## Optional: Build the small causal model with DoWhy and compare its answer with the ranker's

A **causal model** states which service affects which, and then asks how much of an anomaly each node explains. This script fits one on the seeded history from module 4 (`orders_per_min` and `currency_p95_ms` both feed `checkout_p95_ms`) and attributes the labelled `paymentSlowdown` to its nodes. The first run installs DoWhy 0.14 and takes a few minutes; the packages are cached afterwards. Warnings and progress bars print first; the result is the last block.

```bash
uv run --python 3.13 --no-project --with dowhy==0.14 --with "pandas<3" --with pyarrow python -W ignore rca/causal.py
```

[ Expected output ]
```text
event paymentSlowdown: 4 rows in the window, model learned from 672 rows of normal history
the anomaly (window median)  orders_per_min 35.5  currency_p95_ms 54.9  checkout_p95_ms 608.3
normal (training median)     orders_per_min 37.0  currency_p95_ms 50.6  checkout_p95_ms 200.7
attribution to the anomaly in checkout_p95_ms (larger = more responsible):
  checkout_p95_ms      8.43
  currency_p95_ms      0.54
  orders_per_min      -0.27
```

Observe: the largest score is on `checkout_p95_ms` itself. The cause of that event, a slow payment service, is not a node of the graph, so the model can only call it checkout's own unexplained noise. The ranker has the same limit, for the same reason. The Deep Dive explains the assumptions and runs the model on smaller samples.

## Optional: Try two labelled cases from the RCAEval public dataset

RCAEval is a public benchmark of microservice failures with the injected root cause named for each case. The script downloads two small cases of the RE1 suite on Online Boutique (metrics only, a small download), ranks the metrics by how far they moved after the injection time, and prints the top five next to the label. It needs `huggingface_hub` and a network connection.

```bash
uv run --no-project --with huggingface_hub --with "pandas<3" --with pyarrow python rca/rcaeval_cases.py
```

[ Expected output ]
```text
 Downloaded hf-xet
re1ob_adservice_cpu_1: injected cpu in adservice
  adservice                    46.2  (adservice_cpu)
  emailservice                  2.6  (emailservice_mem)
  cartservice                   2.4  (cartservice_mem)
  frontend                      1.1  (frontend_mem)
  main                          0.5  (main_mem)
  labelled service in the top five: yes
re1ob_adservice_delay_1: injected delay in adservice
  adservice                  7510.2  (adservice_latency-90)
  checkoutservice             122.9  (checkoutservice_latency-50)
  shippingservice               2.3  (shippingservice_latency-50)
  productcatalogservice         2.0  (productcatalogservice_latency-90)
  main                          1.8  (main_mem)
  labelled service in the top five: yes
2 of 2 labelled services found in the top five
```

Observe: whether the labelled service is in the top five for each case. A simple ranking by size of change is the baseline the benchmark's papers compare against; a method that does not beat it on labelled cases has not shown it helps.

## Optional: Have the agent write a postmortem with write-postmortem

The agent drafts a postmortem from the claims of a finished run (the newest one by default), using only what it can open. It cannot see anything else, so a claim that does not open leaves a gap in the draft.

```bash
make postmortem
```

[ Expected output ]
```text
# inc-1: Checkout cannot reach payment

*Draft. Blameless. Built only from the references in brackets.*

## Impact

Checkout cannot charge cards, so orders fail. Callers see the failure as HTTP 500s through frontend and frontend-proxy. The checkout error budget burns 22.4 times too fast over 1 hour and 213.8 times too fast over 5 minutes [inc-1].

## Error text

```
13 INTERNAL: failed to charge card: could not charge the card: rpc error: code = Unavailable desc = name resolver error: produced zero addresses
```
[inc-1]

## Cause

The failing call is checkout → payment. Checkout's gRPC name resolver finds zero addresses for payment, so checkout never sends a request [inc-1].

**Likely mechanism (not confirmed): a config change to checkout's payment address.** A past incident had the same error text and signals. In that incident, a config change to checkout set the payment address to a name that does not exist in the cluster [pm-2026-03-14-payment-address]. This run cites no recorded change for inc-1. In the past incident the change had no ledger entry because it was made with `kubectl edit`. The system allowed that edit without recording it [pm-2026-03-14-payment-address].

## What the signals looked like

- Checkout errors, with 500s on frontend and frontend-proxy [inc-1].
- Payment: "requests to Charge dropped to zero, no errors recorded" [inc-1].
- This matches the past incident: "payment request rate fell to zero with no errors" [pm-2026-03-14-payment-address].

## Fix

The only fix on record comes from the past incident: restore the previous payment address in the checkout config and restart checkout. Orders recovered within two minutes [pm-2026-03-14-payment-address]. Before applying it, confirm the current address. No last good revision is on record for this incident.

## Follow-ups

- Find out what changed checkout's payment address, and when (check the ledger and Kubernetes events).
- Check the follow-ups from the past incident: record every config change in the ledger, validate the payment address when checkout starts, and page when payment's request rate falls to zero [pm-2026-03-14-payment-address].
```

Observe: the draft's Cause section carries a reference in brackets, and the Fix section names only a fix that the ledger or a past incident gives.

## Teardown

The checks of this module read your results, so run `make check-m6` before you tear down. Then restore the one file you edited, stop the load and the port-forwards, and turn the flag off. Everything else stays: module 7 does not use it.

```bash
git checkout -- operator/skills-template/investigate-root-cause/SKILL.md
bin/fault clear
make stop
```

[ Expected output ]
```text
2026-12-18T12:17:38Z fault clear  applied
stopped
```

The change ledger keeps the deploy and its rollback, and `data/exports/` keeps both exports, on purpose: the evidence in your runs points at them. `operator/.claude/skills/` keeps the installed skills, which the next run of `make install-rca-skills` replaces.

You will meet this again in modules 8, 10 and 12.
