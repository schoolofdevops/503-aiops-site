# Forecast capacity and schedule an agent review

Lena wants to know what runs out before the sale, and when. In this lab you forecast the cart store's memory from a seeded history, grade the forecast against a simple baseline, and replay the history on an accelerated clock to see when a warning would have fired. Then you schedule the agent to write a capacity review. You trip `valkeyMemoryPressure`, which lowers the cart store's memory limit within seconds, and read the next review: it has to say the forecast no longer applies.

The **forecast** (`capacity/forecast.py`) fits a classical model, ETS (error, trend, seasonality: it keeps a level, a slope and a weekly pattern), on the daily peak memory of `valkey-cart` and prints the days until the forecast meets the 20 MiB limit. The **scheduler** (`bin/schedule`) runs a command now and then every N seconds, the way cron (the timer program on a Linux host) would on a real host. The **review** is the agent's answer in the `capacity_review` format, written to a Markdown file.

Milestone: The system warns of an exhaustion ahead of time and writes a capacity review.

Time: about 23 minutes for the core path (22 core commands). The commands take about 6 minutes of machine time on a warm machine; Part C also has about 4 minutes of waiting (the first scheduled run takes under a minute and the second about three minutes after the fault), and the rest is reading the forecasts, the chart and the reviews. Use the waits: open the chart (`make forecast-chart`) or read `evals/m7-forecast.json` while a run finishes. Optional sections (reading estimates, not measurements): about 3 minutes for the PromQL (Prometheus's query language) comparison, 3 for the sale scenario, 5 for the zero-shot model, 3 for the hosted run.

## Before you start

- **Environment.** Parts A and B run on the host and need no cluster. Part C needs the kind cluster `aiops` with the shop, the telemetry stack and the agent identities from modules 3 and 4. If you skipped them, `make catch-up-m7` in Part C rebuilds that state; it takes a few minutes.
- **What this lab adds.** No new pods. It adds the seeded history `data/seed/valkey-memory-daily.parquet` (a compact column-based data file), the `capacity/` folder (forecast, settings, the job and an offline test), three small commands (`capacity`, `schedule`, and the check), one agent surface, one skill and two optional fields in the answer format (`capacity_review`) and the finding format (`forecast`). `make test-m7` runs the offline tests.
- **The history is synthetic.** The 63 daily points are generated from a fixed seed so every learner sees the same series. They are not the live store's memory, which is small. A real store's numbers will differ.
- **Packages.** The forecast runs with `uv`, which installs `statsforecast` 2.1.1 on the first run (the first install takes longer than later runs, which start in seconds) and then reuses it.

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

## Part A: Forecast the cart store and grade the forecast

The cart store keeps every cart in memory, and its container is limited to 20 MiB. The seeded history is the highest memory the store reached each day, in MiB, for 63 days. It ends on the day the store first reached the limit. Look at what you have before you fit anything. Run this query with DuckDB.

```bash
duckdb -c "SELECT min(ts)::DATE AS first_day, max(ts)::DATE AS last_day, count(*) AS days, round(min(value),1) AS first_mib, round(max(value),1) AS last_mib FROM 'data/seed/valkey-memory-daily.parquet'"
```

[ Expected output ]
```text
┌────────────┬────────────┬───────┬───────────┬──────────┐
│ first_day  │  last_day  │ days  │ first_mib │ last_mib │
│    date    │    date    │ int64 │  double   │  double  │
├────────────┼────────────┼───────┼───────────┼──────────┤
│ 2026-10-05 │ 2026-12-06 │    63 │       8.2 │     20.1 │
└────────────┴────────────┴───────┴───────────┴──────────┘
```

Observe: the series climbs from about 8 to just over 20 MiB and stops on the day it reaches the limit. The columns named `first_mib` and `last_mib` are the smallest and the largest value of the 63 days, not the first and last day: the first day is about 8.5 MiB, the smallest value is 8.2, and the last day is also the largest, 20.1.

The settings of the forecast live in one file. Read it; you do not need to edit it. Two values matter now: `as_of_day` says which day is "today" in this story (42 days of history are visible, the other 21 are the future), and `limit_mib` is the limit the forecast measures against.

Open it with `cat capacity/capacity.json` if you want to see all of it. The page shows an excerpt; the file has a few more keys (`service`, `series`, `unit`, `backtest`, `owner`).

Filename: `capacity/capacity.json` (excerpt)

```json
{
  "resource": "valkey-cart",
  "limit_mib": 20,
  "season": 7,
  "level": 80,
  "horizon_days": 30,
  "as_of_day": 42,
  "warn_days": 14,
  "consecutive": 2
}
```

Predict, then check: the model sees 42 of the 63 days and the store reaches 20 MiB on day 63. How many days from the last visible day will the forecast say it takes? Write down a number before you run it. A straight line through the last days gives about 21, so expect the model to disagree and look for why.

Run the forecast. It fits ETS on the first 42 days, forecasts the next 30 with an 80 percent interval, and reports when the forecast meets the limit.

```bash
make forecast
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py forecast
resource          valkey-cart (valkey_memory_peak_mib, synthetic history)
history           42 days, last observed 2026-11-15: 16.50 MiB
model             AutoETS(AAA, season 7), 80% interval
limit             20 MiB
time to exhaustion 26.3 days (earliest 20.2, latest 26.8)
exhaustion date   2026-12-11
written           evals/m7-forecast.json
```

Observe: **time to exhaustion** has three numbers. The first is the day the forecast line meets the limit. The other two come from the edges of the interval: the earliest and the latest the model thinks it could be. The point estimate (26.3 days) is later than the straight-line guess of about 21. Two things explain it. The model is an additive ETS with a weekly season, and the last visible day is a Sunday, the busiest day of the week, so it reads that last value as partly a weekend bump and not as the new level. It also smooths the trend over all 42 days instead of copying the slope of the last few. That is why you decide on the earliest edge, not on the point estimate. Your numbers are the same as another learner's because the history and the model are fixed; on real data they change every day.

Draw it. The chart is an SVG file; open it in your browser. The `open` command is for macOS. On Linux use `xdg-open evals/m7-forecast.svg`; on Windows with WSL use `explorer.exe evals/m7-forecast.svg`; on any system you can also open the file path in a browser tab (File, Open).

```bash
make forecast-chart
open evals/m7-forecast.svg
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py chart 
written           evals/m7-forecast.svg (open it in a browser)
```

Observe: the solid line is history, the dashed line is the forecast, the grey band is the interval, and the red line is the limit. Find where the band first touches the red line and where the dashed line does. The gap between those two points is the uncertainty in days.

Now grade the forecast. The backtest pretends to stand on eight earlier days, forecasts the 14 days after each, and compares the model with a **seasonal-naive baseline** (next Tuesday equals last Tuesday). The error is the mean absolute miss in MiB, in three horizon buckets.

```bash
make backtest
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py backtest
8 origins, every 1 days, each forecast 14 days ahead. Error is the mean absolute miss in MiB; lower is better.
horizon       model   baseline   ratio  lower error
days 1-3       0.36       1.35    0.27  model
days 4-7       0.28       1.25    0.22  model
days 8-14      0.42       2.63    0.16  model
the 80% interval held 78% of the real values
written           evals/m7-backtest.json (reading: none yet, add yours with: capacity/forecast.py note "...")
```

Read the table before you write anything. The `ratio` column is the model's error divided by the baseline's; below 1 means the model is better. The bucket that matters for a request that takes two weeks to fill is days 8 to 14. The last line says how much of the real data fell inside the 80 percent band.

Predict, then check: would the baseline be competitive on this series? Think about what it cannot do.

Record your reading in your own words, at least 30 characters. Say which one won in the 8 to 14 day bucket, by how much, and what the baseline cannot see. `make check-m7` looks for this. The quotes are part of the command.

```bash
make backtest-note READING="Model beats the baseline in every bucket; at 8 to 14 days its error is about a sixth of the baseline's, because the baseline repeats last week and cannot see growth."
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py note "Model beats the baseline in every bucket; at 8 to 14 days its error is about a sixth of the baseline's, because the baseline repeats last week and cannot see growth."
saved your reading (165 characters)
```

If your table shows something different, write what it shows. A reading that contradicts the table is the one defect the check cannot catch, and it is the one that costs you later.

## Part B: Replay the warning on an accelerated clock

A forecast is only useful if it speaks early enough. The **accelerated clock** replays the history one simulated day per tick: fit on the days so far, forecast, check the rule, move on. The rule is the one in `capacity.json`: raise a finding when the time to exhaustion is 14 days or less on two days in a row. The real forecast code runs on each tick; only the waiting is removed.

Predict, then check: the warning fires when the rule holds on two days in a row. How many days before the store reaches the limit will it speak? Write down a number, then compare it with the warning lead time on the last line.

```bash
make replay-clock
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py replay
accelerated clock: one tick is one simulated day, from 2026-11-15. The store reaches 20 MiB on 2026-12-06 (the last day of the history).
day           observed   to limit  
2026-11-15      16.50     26.3 d  
2026-11-16      15.15     25.3 d  
2026-11-17      15.54     24.3 d  
2026-11-18      16.02     23.2 d  
2026-11-19      15.13     22.3 d  
2026-11-20      16.76     21.1 d  
2026-11-21      17.44     20.1 d  
2026-11-22      17.40     19.2 d  
2026-11-23      17.63     13.0 d  
2026-11-24      17.00     11.9 d  WARNING finding fnd-20261124T000000Z-valkey-cart-memory_peak_mib
2026-11-25      16.19     16.0 d  
2026-11-26      16.97      9.9 d  
2026-11-27      17.84      8.9 d  
first warning 2026-11-24, the store reached the limit on 2026-12-06: warning lead time 12 days
```

Observe: the "to limit" column wobbles from day to day, which is why the rule asks for two days in a row. Find the line that ends in `WARNING finding fnd-...`. The last line gives the **warning lead time**: the days between that warning and the day the store reached the limit. That number is what Lena can plan with.

The warning is a finding in the format from module 4, with a `forecast` section. Read it.

```bash
cat runs/m7/findings/*.json
```

[ Expected output ]
```text
{
  "schema": "finding/v1",
  "id": "fnd-20261124T000000Z-valkey-cart-memory_peak_mib",
  "ts": "2026-11-24T00:00:00Z",
  "detector": {
    "name": "capacity-forecast",
    "method": "forecast"
  },
  "service": "valkey-cart",
  "signal": "memory_peak_mib",
  "unit": "MiB",
  "observed": 17.0,
  "expected": 20.0,
  "score": 0,
  "window": {
    "start": "2026-10-05T00:00:00Z",
    "end": "2026-11-24T00:00:00Z"
  },
  "forecast": {
    "limit": 20.0,
    "time_to_exhaustion_days": 11.9,
    "earliest_days": 10.9,
    "latest_days": 17.6,
    "exhaustion_date": "2026-12-05",
    "level": 80,
    "clock": "accelerated"
  }
}
```

Observe: `detector.method` is `forecast`, `expected` is the limit, and the `forecast` section holds the time to exhaustion with its earliest and latest days. `clock` says `accelerated`, so nobody mistakes this for a live reading.

Now look at the future the forecast could not see. Draw the same chart again with the days that followed in grey.

```bash
make forecast-chart TRUTH=1
open evals/m7-forecast.svg   # Linux: xdg-open; WSL: explorer.exe
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py chart --truth
written           evals/m7-forecast.svg (open it in a browser)
```

Observe: the grey line should run through the band and meet the limit inside the earliest-to-latest range you read in Part A. If it does, the interval did its job. One series and one replay prove nothing about the next store, so keep the lead time as an example.

## Part C: Schedule the agent to write the review

Before the first run, read two things you need only in this part.

- **Access.** `localhost` ports 6379 (the cart store), 3000 (Grafana) and 8080 (the shop, which `make fault-valkey` forwards if needed). Two runs call a model through the agent CLI, so they cost money and take a minute or less each. Eleven review runs in this validation measured $0.07 to $0.16, 7 to 9 turns (agent steps) and 20 to 40 seconds each; the two runs of one pass cost about $0.27. The limits of a run are 12 turns, 240 seconds and $0.75 (set in `bin/operator`). With no `claude` or `codex` command, or no sign-in, read the recorded runs `runs/recorded/m7-normal` and `runs/recorded/m7-limit-changed`; `make check-m7` marks those lines `(recorded run)`.
- **Sign-in for the agent.** If `make check-agent` fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.

The review needs the live limit, so Part C uses the cluster. Bring it to the starting state, and start the port-forward to the cart store. `make catch-up-m7` keeps the shop and telemetry that already run, clears old reviews of module 7 and the installed skill (your forecast, backtest and replay stay), turns `valkeyMemoryPressure` off and forwards `valkey-cart` to `localhost:6379`.

```bash
make catch-up-m7
```

[ Expected output ]
```text
shop installed and ready (14 pods)
bin/fault clear
2026-12-18T10:35:19Z fault clear  applied
telemetry stack ready: Grafana service lgtm:3000, Collector otel-collector:4317/4318
grafana already forwarding on localhost:3000
bin/grafana-token
read-only Grafana token saved in operator/grafana.token (role Viewer, service account id 2)
bin/operator-kubeconfig
operator/kubeconfig written (ServiceAccount operator-readonly, 24 h)
can it read pods?   yes
can it delete pods? no
seeded history in place: data/seed/valkey-memory-daily.parquet
valkey already forwarding on localhost:6379
2026-12-18T10:35:23Z fault valkeyMemoryPressure off applied
module 7 reviews and skill cleared (your forecast, backtest and replay stay; make reset-m7 clears those too)
```

Check that the agent can sign in. This makes one short call to the agent CLI and costs a fraction of a cent.

```bash
make check-agent
```

[ Expected output ]
```text
asking claude for one small JSON reply (up to 90 s)...
PASS  claude answered with valid JSON: {"ok": true}
```

The agent works from a **skill**: a short written procedure it loads and follows. `capacity-review` is supplied and finished. Its important lines are the comparison of the two limits and the rule that the agent copies the numbers from the forecast file and never computes its own. Read this excerpt; the file is already in `operator/skills-template/capacity-review/SKILL.md`.

Filename: `operator/skills-template/capacity-review/SKILL.md` (excerpt)

```markdown
4. Compare the two limits. If `effective_limit_mib` differs from `limit_mib` by more than 5 percent, the forecast does not apply. Set `forecast_applies` to false, leave out `time_to_exhaustion_days` and `exhaustion_date`, and say in the summary what changed and that no trend forecast could have seen it.
5. If the limits match, copy `time_to_exhaustion_days.point` and `exhaustion_date` from the forecast file. Do not compute them.
```

Install it where the agent finds it.

```bash
make install-capacity-skill
```

[ Expected output ]
```text
bin/install-skill capacity-review
installed operator/.claude/skills/capacity-review/SKILL.md (41 lines, 6 sections)
```

The agent has a new tool, `capacity`, with two read-only commands. `capacity forecast` prints the forecast file. `capacity limit` asks `valkey-cart` for the limit it has now: two read-only questions, `CONFIG GET maxmemory` and `INFO memory`, and nothing else is ever sent. Run the second one yourself first, so you know what the agent will see.

```bash
bin/capacity limit
```

[ Expected output ]
```text
{
  "resource": "valkey-cart",
  "valkey_maxmemory_mib": 0.0,
  "valkey_maxmemory_note": "0 means no limit set inside valkey",
  "used_memory_mib": 1.64,
  "container_limit_mib": 20.0,
  "effective_limit_mib": 20.0,
  "effective_limit_is": "the smaller of the container limit and a nonzero valkey maxmemory"
}
```

Observe: `valkey_maxmemory_mib` is 0, which means no limit is set inside valkey, so the limit that counts is the container limit, 20 MiB. Compare `used_memory_mib` with the 15 to 20 MiB of the last weeks of the seeded history: the live store is nearly empty. The review treats the history as a stand-in and says so as an assumption; it does not call the gap a finding.

Now the scheduler. A real host would use a crontab line like the one in `capacity/schedule.crontab`: every Monday at 06:00, run the review job. `bin/schedule` does the same thing on a clock of seconds, so nothing touches your own crontab. The job is `capacity/review-job.sh`: forecast again from the seeded history, ask the agent for the review, write the review as Markdown.

Filename: `capacity/schedule.crontab`

```text
0 6 * * 1  cd /opt/aiops-lab && make valkey-forward >/dev/null && capacity/review-job.sh >> runs/schedule.log 2>&1
```

Start the schedule. It runs the job now and then every 240 seconds, in the background, and logs to `runs/schedule.log`.

```bash
make schedule-start INTERVAL=240
```

[ Expected output ]
```text
scheduled: every 240 seconds, first fire now: capacity/review-job.sh
log: runs/schedule.log
```

The scheduler keeps running in the background after you close the shell, and it calls the agent each time it fires, so the sign-in (an exported `ANTHROPIC_API_KEY` or `operator/agent.env`) must be in place when it starts.

The first run takes under a minute. Check the scheduler until the log shows `done 1`.

```bash
make schedule-status
```

[ Expected output ]
```text
running (pid 10578)
2026-12-18T10:35:30Z fire 1: capacity/review-job.sh
2026-12-18T10:35:59Z done 1
```

Read the review the first run wrote.

```bash
make review
```

[ Expected output ]
```text
== runs/m7/review-m7-20261218-160535.md
# Capacity review: valkey-cart

Run: m7-20261218-160535

**Status:** the forecast applies. The store reaches its 20.0 MiB limit in about 26.3 days (2026-12-11).

The forecast still applies to valkey-cart: the limit it assumed (20 MiB) matches the effective limit now (20 MiB, the container limit; valkey maxmemory is 0, so valkey sets no limit of its own). The forecast file (AutoETS, 80% level, as of 2026-11-15) gives 26.3 days to exhaustion, date 2026-12-11. The interval runs from 20.2 days at the earliest to 26.8 at the latest, a 6.6-day spread. The backtest's error at 8 to 14 days is about a sixth of the baseline's (ratio 0.16). Warning finding: fnd-20261124T000000Z-valkey-cart-memory_peak_mib.

## Assumptions
- The history is the seeded, synthetic 42-day series, which stands in for the store's own history. The store's live use (1.64 MiB) is not that series.
- Growth continues at the rate seen in the history (AutoETS AAA, weekly season).
- The limit is 20 MiB, the container limit. Valkey maxmemory is 0, so nothing inside valkey caps the store or evicts keys first.
- The forecast file does not say sale traffic is included, so Meteor Shower Sale load is not in the forecast.

**Owner:** platform-team

**Next decision:** platform-team decides whether to raise the valkey-cart container memory limit or set a valkey maxmemory with an eviction policy. They should decide within 20.2 days of the forecast's as_of date (2026-11-15), which is the earliest exhaustion estimate.
```

Observe: the status line says the forecast applies, the date and the days are the ones in `evals/m7-forecast.json` (the agent copied them), the assumptions include that the history is synthetic, and the review has an owner and a next decision. The owner comes from the CMDB (`ctx owner valkey-cart`) as given. The wording of the prose differs on every run; the numbers, the date and the owner do not.

Evidence: the review proves nothing by itself. What proves it is that the numbers in it equal the numbers `make forecast` printed in Part A. Compare them.

Predict, then check: after the limit moves, what will the next review say? Will it give a new date, or something else? Write down your answer before you read the review.

Now the planned failure. Trip `valkeyMemoryPressure`. It sets the cart store's memory ceiling just below what it is using, with no eviction, so new cart writes can be refused. The target also places four orders so the cart service applies the change. The orders may succeed or fail, and the status counts differ from run to run; what matters is that the flag is applied, which the `applied` line confirms, and the effect is checked next with `bin/capacity limit`.

```bash
make fault-valkey
```

[ Expected output ]
```text
bin/fault valkeyMemoryPressure on
2026-12-18T10:36:02Z fault valkeyMemoryPressure on applied
port-forward already forwarding on localhost:8080
4 orders placed. HTTP status counts:
  4 200
```

Observe: the status counts are point-in-time; on your run some or all of the four orders may fail, and a line may say `started` instead of `already forwarding`. Neither changes the lesson. The `applied` line is the one that matters.

Look at the limit the way the agent will.

```bash
bin/capacity limit
```

[ Expected output ]
```text
{
  "resource": "valkey-cart",
  "valkey_maxmemory_mib": 1.59,
  "valkey_maxmemory_note": "0 means no limit set inside valkey",
  "used_memory_mib": 1.64,
  "container_limit_mib": 20.0,
  "effective_limit_mib": 1.59,
  "effective_limit_is": "the smaller of the container limit and a nonzero valkey maxmemory"
}
```

Observe: the status line of a review rounds the limit to one decimal and the body to two, so the same limit can read 1.6 and 1.59. `valkey_maxmemory_mib` is now above 0 and close to `used_memory_mib`, so `effective_limit_mib` is far below 20. No trend in the history led here: the series never moved toward this limit.

The scheduler fires again within the 240 seconds. The second fire comes 240 seconds after the first started, so expect to wait about three minutes after the fault. Check it, and read the review when the second run shows `done 2`.

```bash
make schedule-status
```

[ Expected output ]
```text
running (pid 10578)
2026-12-18T10:35:30Z fire 1: capacity/review-job.sh
2026-12-18T10:35:59Z done 1
2026-12-18T10:39:31Z fire 2: capacity/review-job.sh
2026-12-18T10:39:56Z done 2
```

```bash
make review
```

[ Expected output ]
```text
== runs/m7/review-m7-20261218-160935.md
# Capacity review: valkey-cart

Run: m7-20261218-160935

**Status:** the forecast no longer applies. The forecast assumed a limit of 20.0 MiB; the limit now is 1.6 MiB.

The forecast does not apply. It assumed a 20 MiB limit, the container limit. The store's effective limit is now 1.59 MiB, because a nonzero maxmemory was set inside valkey. The forecast's history has no record of that setting, so no trend forecast could have seen it. Live use is 1.64 MiB, already above the 1.59 MiB maxmemory. Time to exhaustion and date are left out. platform-team should confirm whether the 1.59 MiB maxmemory was set on purpose and find out who set it.

## Assumptions
- The history is the seeded, synthetic series, standing in for the store's own history; its gap to the small live use is not a finding.
- The forecast assumed the growth in the history continues at the same rate.
- The forecast assumed the 20 MiB container limit is the only cap; a valkey maxmemory of 1.59 MiB now caps the store instead.
- No sale traffic is included; the forecast file does not say it is.

**Owner:** platform-team

**Next decision:** platform-team decides whether the 1.59 MiB valkey maxmemory is intended and assigns someone to find out why it was set. Decide this now, because live use (1.64 MiB) is already above the limit. If the setting stays, rerun the forecast against 1.59 MiB.
```

Observe: the status line now says the forecast no longer applies and names both limits. There is no time to exhaustion and no date, because the forecast has no valid one to give. The next decision names who finds out what changed the limit. If the review still gives a date, the skill's step 4 did not hold; read `runs/m7-<time>/tool-calls.jsonl` to see which commands the run made.

Run the check. It reads your forecast, backtest and reading, the replay and its finding, the installed skill, and both reviews. It never calls a model and changes nothing.

```bash
make check-m7
```

[ Expected output ]
```text
PASS  forecast: AutoETS(AAA, season 7), 80% interval, time to exhaustion 26.3 days (earliest 20.2, latest 26.8), date 2026-12-11
PASS  backtest: 1-3 days ratio 0.27 (model), 4-7 days ratio 0.22 (model), 8-14 days ratio 0.16 (model)
PASS  your reading of the backtest is recorded (165 characters)
PASS  warning on the accelerated clock: first warning 2026-11-24, limit reached 2026-12-06, lead time 12 days
PASS  the warning finding is valid finding/v1: fnd-20261124T000000Z-valkey-cart-memory_peak_mib
PASS  skill installed: operator/.claude/skills/capacity-review/SKILL.md
PASS  capacity review before the fault: valkey-cart, 26.3 days to 2026-12-11, owner platform-team
PASS  capacity review after the limit changed: the forecast no longer applies (limit 20 to 1.59 MiB)
```

## Summary

You forecast the cart store's memory from a seeded history and drew the interval and the limit. The backtest compared the model with the seasonal-naive baseline by horizon, and you recorded your own reading of it. On the accelerated clock the rule raised a finding some days before the store reached its limit, and the lead time was the number to plan with. A scheduled agent run then wrote a review with the forecast's own numbers, the assumptions, an owner and a next decision. When `valkeyMemoryPressure` moved the limit, the next scheduled review said the forecast no longer applies instead of giving a new date.

---

## Optional: Compare with PromQL predict_linear

`predict_linear` is the function a Prometheus rule would use for this: it fits a straight line to the last N days and extends it. The lab does the same arithmetic on the seeded series over the last 14 days. Run it and compare the result with the ETS figure from `make forecast`.

```bash
make predict-linear
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py predict-linear
straight line over the last 14 days: +0.243 MiB per day
time to exhaustion by the line: 16.6 days (the seasonal model: see evals/m7-forecast.json)
a line has no weekly cycle and no interval; PromQL: predict_linear(<memory metric>[14d], <seconds ahead>) works the same way
```

Observe: a line has no weekly pattern and no interval, so it gives one date and no range. Its date also depends on which weekdays fall in the last 14 days. The PromQL expression is the one printed on the last line; this lab's Prometheus holds only the live shop's few minutes and has no valkey memory metric at all, so it cannot run it on the seeded history. Here the line says about 16.6 days against the model's 26.3: the straight line follows the last two weeks and the model also uses the weekly pattern. The real crossing, 21 days after the as-of day, is between them.

## Optional: Model the sale as an assumed traffic scenario

The history has no sale in it. To ask "what if sale traffic makes the cart grow 1.5 times faster", the scenario multiplies the forecast's daily growth. The numbers it prints are labelled as an assumption, and you keep them out of the review's measured fields.

```bash
make scenario UPLIFT=1.5
```

[ Expected output ]
```text
uv run --no-project --python 3.13 --with statsforecast==2.1.1 --with "pandas<3" --with pyarrow --with numpy python capacity/forecast.py scenario --uplift 1.5
ASSUMPTION, not a measurement: the daily growth is 1.5 times the trend (a guess at sale traffic).
without the assumption: 26.3 days. with it: 19.3 days.
```

Observe: the first line says it is an assumption. Change `UPLIFT` and run it again. Nothing in this section is evidence about the sale; it shows how much a guess moves the date.

## Optional: Run a zero-shot foundation model on the same series

A **time-series foundation model** forecasts a series it has never seen, with no fitting of your own. This section runs one on the same 42 days and prints the same time to exhaustion. It uses Chronos-3 mini (46 million parameters) from the `amazon/chronos-3-mini` model card. It ran in about 15 seconds on an 8 GB laptop with a warm cache, and the first run downloads the model (about 93 MB on its model card) plus dependencies such as `torch`, which add more, and took about two minutes here; no GPU is used. Hold it to the same test as ETS: compare its error with the baseline on your own backtest before you trust it.

```bash
uv run --no-project --python 3.13 --with "chronos-forecasting>=3" --with torch --with "pandas<3" --with pyarrow --with numpy python capacity/chronos_zero_shot.py
```

[ Expected output ]
```text
model amazon/chronos-3-mini, zero-shot, 80% interval from the 10th and 90th percentiles
time to exhaustion 19.7 days (earliest 11.7, latest none within 30)
compare with: evals/m7-forecast.json. Judge it on the backtest, not on this one date.
```

Observe: Chronos-3 gives a shorter estimate than ETS, 19.7 days against 26.3 days. The real crossing was 21 days after the as-of day, so here Chronos-3 landed closer, but one series proves nothing. The 6.6-day gap matters because you would order capacity for a different date: plan on the later date when the earlier one is right and you are late; plan on the earlier one when the later one is right and you pay for capacity too soon. The interval is also wider: its latest edge does not reach the limit inside 30 days. One series says nothing about which model is better; that is what your backtest is for. The numbers can differ a little between package versions.

## Optional: Set the review up as a hosted scheduled run on the exported data

A hosted scheduled run executes your prompt in a vendor's cloud on a timer. It cannot reach a cluster that sits on your laptop or behind your firewall, so it works on data you exported. Export the series, then read the prompt it would run.

```bash
duckdb -c "COPY (SELECT ts::DATE AS day, value AS memory_peak_mib FROM 'data/seed/valkey-memory-daily.parquet') TO 'evals/m7-series.csv' (HEADER)"
```

[ Expected output ]
```text
(no output)
```

Check the file: the header and the 63 days.

```bash
head -3 evals/m7-series.csv
wc -l evals/m7-series.csv
```

[ Expected output ]
```text
day,memory_peak_mib
2026-10-05,8.5
2026-10-06,8.489
      64 evals/m7-series.csv
```

The file `capacity/hosted-prompt.md` holds the prompt. It names the CSV, the limit, and the format of the review, and it states that the live limit cannot be checked from the cloud. Set it up in your provider's scheduled-run form with the CSV attached; availability depends on your account, and this lab does not run it. Compare what it can and cannot do with `capacity-review`: it has no `capacity limit`, so it cannot detect a changed limit.

## Teardown

Stop the scheduler and turn the fault off. The cart service lifts the ceiling a few seconds after the flag changes, so the block waits 30 seconds before it asks again. Then confirm the cart store has no memory ceiling. The first line makes sure the cart-store forward on `localhost:6379` is up, because `bin/capacity limit` reads through it; it prints `valkey started` or `valkey already forwarding`. `make schedule-stop` prints `schedule stopped`, or `no schedule running` if it was already stopped, as in this capture.

```bash
make valkey-forward
make schedule-stop
make fault-valkey-clear
sleep 30
bin/capacity limit
```

[ Expected output ]
```text
valkey started on localhost:6379
no schedule running
bin/fault valkeyMemoryPressure off
2026-12-19T01:59:15Z fault valkeyMemoryPressure off applied
{
  "resource": "valkey-cart",
  "valkey_maxmemory_mib": 0.0,
  "valkey_maxmemory_note": "0 means no limit set inside valkey",
  "used_memory_mib": 1.64,
  "container_limit_mib": 20.0,
  "effective_limit_mib": 20.0,
  "effective_limit_is": "the smaller of the container limit and a nonzero valkey maxmemory"
}
```

The reviews in `runs/m7/`, the forecast files in `evals/` and the finding stay on purpose: `make check-m7` reads them. `make catch-up-m7` clears only the reviews and the installed skill when you start the module again; `make reset-m7` clears the forecast files too.

Last, stop the background port-forwards this lab started (Grafana on 3000, the cart store on 6379, the shop on 8080). Run `make stop`; it prints one word.

```bash
make stop
```

[ Expected output ]
```text
stopped
```

You will meet this again in modules 10 and 12.
