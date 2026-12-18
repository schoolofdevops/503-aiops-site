# Forecast capacity and schedule an agent review

{/* DRAFT: authored offline on 2026-12-18. Nothing in this page has run against the cluster or a model. Every CAPTURE marker is one command whose real output the validator folds in. The spike list holds every assumption to prove. */}

# Forecast capacity and schedule an agent review

Lena wants to know what runs out before the sale, and when. In this lab you forecast the cart store's memory from a seeded history, grade the forecast against a simple baseline, and replay the history on an accelerated clock to see when a warning would have fired. Then you schedule the agent to write a capacity review. You trip `valkeyMemoryPressure`, which lowers the cart store's memory limit at once, and read the next review: it has to say the forecast no longer applies.

The **forecast** (`capacity/forecast.py`) fits a classical model, ETS, on the daily peak memory of `valkey-cart` and prints the days until the forecast meets the 20 MiB limit. The **scheduler** (`bin/schedule`) runs a command now and then every N seconds, the way cron would on a real host. The **review** is the agent's answer in the `capacity_review` format, written to a Markdown file.

Milestone: The system warns of an exhaustion ahead of time and writes a capacity review.

Time: about 25 minutes for the core path. Part C includes one wait of about three minutes for the second scheduled run. Optional sections: about 3 minutes for the PromQL comparison, 3 for the sale scenario, 8 for the zero-shot model (16 GB machines), 3 for the hosted run.

## Before you start

- **Environment.** Parts A and B run on the host and need no cluster. Part C needs the kind cluster `aiops` with the shop, the telemetry stack and the agent identities from modules 3 and 4. If you skipped them, `make catch-up-m7` in Part C rebuilds that state; it takes a few minutes.
- **What this lab adds.** No new pods. It adds the seeded history `data/seed/valkey-memory-daily.parquet`, the `capacity/` folder (forecast, settings, the job and an offline test), three small commands (`capacity`, `schedule`, and the check), one agent surface, one skill and two optional fields in the answer format (`capacity_review`) and the finding format (`forecast`). `make test-m7` runs the offline tests.
- **The history is synthetic.** The 63 daily points are generated from a fixed seed so every learner sees the same series. They are not the live store's memory, which is small. A real store's numbers will differ.
- **Packages.** The forecast runs with `uv`, which installs `statsforecast` 2.1.1 on the first run (about a minute) and then reuses it.
- **Access.** `localhost` port 6379 (the cart store) and 3000. Two runs call a model through the agent CLI. {/* CAPTURE: usage-ranges (cost and time of the two review runs, three passes) */} The limits of a run are 12 turns, 240 seconds and $0.75 (set in `bin/operator`). With no `claude` or `codex` command, or no sign-in, read the recorded runs `runs/recorded/m7-normal` and `runs/recorded/m7-limit-changed`; `make check-m7` marks those lines `(recorded run)`.
- **Sign-in for the agent.** If `make check-agent` fails with `Failed to authenticate`, copy `operator/agent.env.example` to `operator/agent.env` and add the line `ANTHROPIC_API_KEY=<your key>`. That file is a local secret and is in `.gitignore`.

Work from one folder, the `aiops-lab` folder of the labs repository, and stay there. This block moves there and makes `shop` the default namespace. Run it once; `cd` prints nothing.

```bash
cd 503-aiops-labs/labs/aiops-lab
kubectl config use-context kind-aiops
kubectl config set-context --current --namespace=shop
```

[ Expected output ]
{/* CAPTURE: a0 */}

## Part A: Forecast the cart store and grade the forecast

The cart store keeps every cart in memory, and its container is limited to 20 MiB. The seeded history is the highest memory the store reached each day, in MiB, for 63 days. It ends on the day the store first reached the limit. Look at what you have before you fit anything. Run this query with DuckDB.

```bash
duckdb -c "SELECT min(ts)::DATE AS first_day, max(ts)::DATE AS last_day, count(*) AS days, round(min(value),1) AS first_mib, round(max(value),1) AS last_mib FROM 'data/seed/valkey-memory-daily.parquet'"
```

[ Expected output ]
{/* CAPTURE: a1 */}

Observe: the series climbs from about 8 to just over 20 MiB and stops on the day it reaches the limit.

The settings of the forecast live in one file. Read it; you do not need to edit it. Two values matter now: `as_of_day` says which day is "today" in this story (42 days of history are visible, the other 21 are the future), and `limit_mib` is the limit the forecast measures against.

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

Run the forecast. It fits ETS on the first 42 days, forecasts the next 30 with an 80 percent interval, and reports when the forecast meets the limit.

```bash
make forecast
```

[ Expected output ]
{/* CAPTURE: a2 */}

Observe: **time to exhaustion** has three numbers. The first is the day the forecast line meets the limit. The other two come from the edges of the interval: the earliest and the latest the model thinks it could be. Your numbers are the same as another learner's because the history and the model are fixed; on real data they change every day.

Draw it. The chart is an SVG file; open it in your browser.

```bash
make forecast-chart
open evals/m7-forecast.svg
```

[ Expected output ]
{/* CAPTURE: a3 (the chart command prints the file name; the browser shows the chart. On Linux use xdg-open) */}

Observe: the solid line is history, the dashed line is the forecast, the grey band is the interval, and the red line is the limit. Find where the band first touches the red line and where the dashed line does. The gap between those two points is the uncertainty in days.

Now grade the forecast. The backtest pretends to stand on eight earlier days, forecasts the 14 days after each, and compares the model with a **seasonal-naive baseline** (next Tuesday equals last Tuesday). The error is the mean absolute miss in MiB, in three horizon buckets.

```bash
make backtest
```

[ Expected output ]
{/* CAPTURE: a4 */}

Read the table before you write anything. The `ratio` column is the model's error divided by the baseline's; below 1 means the model is better. The bucket that matters for a request that takes two weeks to fill is days 8 to 14. The last line says how much of the real data fell inside the 80 percent band.

Predict, then check: would the baseline be competitive on this series? Think about what it cannot do.

Record your reading in your own words, at least 30 characters. Say which one won in the 8 to 14 day bucket, by how much, and what the baseline cannot see. `make check-m7` looks for this. The quotes are part of the command.

```bash
make backtest-note READING="Model beats the baseline in every bucket; at 8 to 14 days its error is about a fifth of the baseline's, because the baseline repeats last week and cannot see growth."
```

[ Expected output ]
{/* CAPTURE: a5 */}

If your table shows something different, write what it shows. A reading that contradicts the table is the one defect the check cannot catch, and it is the one that costs you later.

## Part B: Replay the warning on an accelerated clock

A forecast is only useful if it speaks early enough. The **accelerated clock** replays the history one simulated day per tick: fit on the days so far, forecast, check the rule, move on. The rule is the one in `capacity.json`: raise a finding when the time to exhaustion is 14 days or less on two days in a row. The real forecast code runs on each tick; only the waiting is removed.

```bash
make replay-clock
```

[ Expected output ]
{/* CAPTURE: b1 (about 15 seconds; the table of ticks, the WARNING line and the lead-time line) */}

Observe: the "to limit" column wobbles from day to day, which is why the rule asks for two days in a row. Find the line that ends in `WARNING finding fnd-...`. The last line gives the **warning lead time**: the days between that warning and the day the store reached the limit. That number is what Lena can plan with.

The warning is a finding in the format from module 4, with a `forecast` section. Read it.

```bash
cat runs/m7/findings/*.json
```

[ Expected output ]
{/* CAPTURE: b2 */}

Observe: `detector.method` is `forecast`, `expected` is the limit, and the `forecast` section holds the time to exhaustion with its earliest and latest days. `clock` says `accelerated`, so nobody mistakes this for a live reading.

Now look at the future the forecast could not see. Draw the same chart again with the days that followed in grey.

```bash
make forecast-chart TRUTH=1
open evals/m7-forecast.svg
```

[ Expected output ]
{/* CAPTURE: b3 */}

Observe: the grey line should run through the band and meet the limit inside the earliest-to-latest range you read in Part A. If it does, the interval did its job. One series and one replay prove nothing about the next store, so keep the lead time as an example.

## Part C: Schedule the agent to write the review

The review needs the live limit, so Part C uses the cluster. Bring it to the starting state, and start the port-forward to the cart store. `make catch-up-m7` keeps the shop and telemetry that already run, clears old module 7 results, turns `valkeyMemoryPressure` off and forwards `valkey-cart` to `localhost:6379`.

```bash
make catch-up-m7
```

[ Expected output ]
{/* CAPTURE: c1 */}

Check that the agent can sign in. This makes one short call to the agent CLI and costs a fraction of a cent.

```bash
make check-agent
```

[ Expected output ]
{/* CAPTURE: c2 */}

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
{/* CAPTURE: c3 */}

The agent has a new tool, `capacity`, with two read-only commands. `capacity forecast` prints the forecast file. `capacity limit` asks `valkey-cart` for the limit it has now: two read-only questions, `CONFIG GET maxmemory` and `INFO memory`, and nothing else is ever sent. Run the second one yourself first, so you know what the agent will see.

```bash
bin/capacity limit
```

[ Expected output ]
{/* CAPTURE: c4 */}

Observe: `valkey_maxmemory_mib` is 0, which means no limit is set inside valkey, so the limit that counts is the container limit, 20 MiB. Compare `used_memory_mib` with the 16 to 20 MiB of the seeded history: the live store is nearly empty. The review treats the history as a stand-in and says so as an assumption; it does not call the gap a finding.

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
{/* CAPTURE: c5 */}

The first run takes about a minute. Check the scheduler until the log shows `done 1`.

```bash
make schedule-status
```

[ Expected output ]
{/* CAPTURE: c6 (run it again after about a minute if the first run is still going) */}

Read the review the first run wrote.

```bash
make review
```

[ Expected output ]
{/* CAPTURE: c7 */}

Observe: the status line says the forecast applies, the date and the days are the ones in `evals/m7-forecast.json` (the agent copied them), the assumptions include that the history is synthetic, and the review has an owner and a next decision. The owner comes from the CMDB (`ctx owner valkey-cart`) as given.

Evidence: the review proves nothing by itself. What proves it is that the numbers in it equal the numbers `make forecast` printed in Part A. Compare them.

Now the planned failure. Trip `valkeyMemoryPressure`. It sets the cart store's memory ceiling just below what it is using, with no eviction, so cart writes fail. The target also places four orders so the cart service applies the change. Some orders may fail; that is the symptom.

```bash
make fault-valkey
```

[ Expected output ]
{/* CAPTURE: c8 */}

Look at the limit the way the agent will.

```bash
bin/capacity limit
```

[ Expected output ]
{/* CAPTURE: c9 */}

Observe: `valkey_maxmemory_mib` is now above 0 and close to `used_memory_mib`, so `effective_limit_mib` is far below 20. No trend in the history led here: the series never moved toward this limit.

The scheduler fires again within the 240 seconds. If the first run took a minute, expect to wait about three. Check it, and read the review when the second run shows `done 2`.

```bash
make schedule-status
```

[ Expected output ]
{/* CAPTURE: c10 */}

```bash
make review
```

[ Expected output ]
{/* CAPTURE: c11 */}

Observe: the status line now says the forecast no longer applies and names both limits. There is no time to exhaustion and no date, because the forecast has no valid one to give. The next decision names who finds out what changed the limit. If the review still gives a date, the skill's step 4 did not hold; read `runs/m7-<time>/tool-calls.jsonl` to see which commands the run made.

Run the check. It reads your forecast, backtest and reading, the replay and its finding, the installed skill, and both reviews. It never calls a model and changes nothing.

```bash
make check-m7
```

[ Expected output ]
{/* CAPTURE: c12 */}

## Summary

You forecast the cart store's memory from a seeded history and drew the interval and the limit. The backtest compared the model with the seasonal-naive baseline by horizon, and you recorded your own reading of it. On the accelerated clock the rule raised a finding some days before the store reached its limit, and the lead time was the number to plan with. A scheduled agent run then wrote a review with the forecast's own numbers, the assumptions, an owner and a next decision. When `valkeyMemoryPressure` moved the limit, the next scheduled review said the forecast no longer applies instead of giving a new date.

---

## Optional: Compare with PromQL predict_linear

`predict_linear` is the function a Prometheus rule would use for this: it fits a straight line to the last N days and extends it. The lab does the same arithmetic on the seeded series over the last 14 days. Run it and compare the result with the ETS figure from `make forecast`.

```bash
make predict-linear
```

[ Expected output ]
{/* CAPTURE: o1 */}

Observe: a line has no weekly pattern and no interval, so it gives one date and no range. Its date also depends on which weekdays fall in the last 14 days. The PromQL expression is the one printed on the last line; this lab's Prometheus holds only the live shop's few minutes, so it cannot run it on the seeded history.

## Optional: Model the sale as an assumed traffic scenario

The history has no sale in it. To ask "what if sale traffic makes the cart grow 1.5 times faster", the scenario multiplies the forecast's daily growth. The numbers it prints are labelled as an assumption, and you keep them out of the review's measured fields.

```bash
make scenario UPLIFT=1.5
```

[ Expected output ]
{/* CAPTURE: o2 */}

Observe: the first line says it is an assumption. Change `UPLIFT` and run it again. Nothing in this section is evidence about the sale; it shows how much a guess moves the date.

## Optional: On 16 GB, run a zero-shot foundation model on the same series

A **time-series foundation model** forecasts a series it has never seen, with no fitting of your own. This section runs one on the same 42 days and prints the same time to exhaustion. It needs a machine with 16 GB of memory and downloads a model on the first run. Hold it to the same test as ETS: compare its error with the baseline on your own backtest before you trust it.

```bash
uv run --no-project --python 3.13 --with chronos-forecasting --with torch --with "pandas<3" --with pyarrow --with numpy python capacity/chronos_zero_shot.py
```

[ Expected output ]
{/* CAPTURE: o3 (needs 16 GB; the model id and API are unverified, see the spike list) */}

## Optional: Set the review up as a hosted scheduled run on the exported data

A hosted scheduled run executes your prompt in a vendor's cloud on a timer. It cannot reach a cluster that sits on your laptop or behind your firewall, so it works on data you exported. Export the series, then read the prompt it would run.

```bash
duckdb -c "COPY (SELECT ts::DATE AS day, value AS memory_peak_mib FROM 'data/seed/valkey-memory-daily.parquet') TO 'evals/m7-series.csv' (HEADER)"
```

[ Expected output ]
{/* CAPTURE: o4 (silent: no output expected; check with head evals/m7-series.csv) */}

The file `capacity/hosted-prompt.md` holds the prompt. It names the CSV, the limit, and the format of the review, and it states that the live limit cannot be checked from the cloud. Set it up in your provider's scheduled-run form with the CSV attached; availability depends on your account, and this lab does not run it. Compare what it can and cannot do with `capacity-review`: it has no `capacity limit`, so it cannot detect a changed limit.

## Teardown

Stop the scheduler and turn the fault off. Then confirm the cart store has no memory ceiling again.

```bash
make schedule-stop
make fault-valkey-clear
bin/capacity limit
```

[ Expected output ]
{/* CAPTURE: t1 (does valkey_maxmemory_mib return to 0 after the flag is off? If not, restart valkey-cart: kubectl rollout restart deployment/valkey-cart; carts are lost, which is harmless here) */}

The reviews in `runs/m7/`, the forecast files in `evals/` and the finding stay on purpose: `make check-m7` reads them. `make catch-up-m7` clears them when you start the module again.

You will meet this again in modules 10 and 12.
