# Lesson: Capacity Forecasting and Scheduled Agent Runs

**Milestone:** The system warns of an exhaustion ahead of time and writes a capacity review.

In plain words: the system names the day the cart store will be full, with an earliest and a latest day, and writes a note a person can sign off.

<Slides src="decks/m7-capacity-forecasting.html" title="M7 — Capacity Forecasting and Scheduled Agent Runs" />

## The job — what runs out, and when

Lena leads the storefront team. She said: "I do not want to learn on day two of the Meteor Shower Sale that the cart store is full. Tell me now what runs out, and when."

The **cart store** is `valkey-cart`, the small Valkey (an in-memory key-value store) that holds every shopper's cart. Its container has a 20 MiB memory limit (the value in the chart you installed). Everything so far in this course reacted to a problem that had already started. This request is about a problem that has not started. You need three things: a forecast with a range you can defend, a warning that arrives early enough to act on, and a written review that a person can sign off.

This module needs the shop and telemetry from module 3 and the agent wrapper from module 4. (The **agent** is the headless Claude Code run that reads the shop's data through allowed commands; a **skill** is a short written procedure the agent loads and follows; a **finding** is the structured record that a detector or a warning writes, so a person or the agent can read what fired.) If you skipped them, run `make catch-up-m7` from the `labs/aiops-lab` folder. It rebuilds that state. The history you forecast is a seeded file (generated from a fixed recipe, not collected), so nothing waits for real data.

## Predictive operations — a fuel gauge, not a warning light

A warning light tells you the tank is empty. A fuel gauge tells you how far you can still drive. Reactive operations is the light: an alert fires when a limit is hit or close. **Predictive operations** is the gauge: you read the trend and decide while there is still time to refuel.

Predictive work is worth doing only where the answer arrives in days or weeks and the fix takes days: memory growth, disk fill, certificate expiry, connection pools, quota. For a problem that arrives in minutes you need detection (a rule that spots the problem in the data as it arrives), which you built in module 4. Here the useful output is a date, with a range around it, early enough for a change request.

```mermaid
flowchart LR
  H[Seeded history] --> M[Forecast + interval]
  M --> T[Time to exhaustion]
  T --> W[Warning finding]
  L[Limit now] --> R[Capacity review]
  M --> R
  S[Scheduler] --> R
  W --> R
```

## Trend, seasonality and the interval — a shop's weekly rhythm

Think of a household's water meter. Use climbs as the family grows (trend), and every weekend is higher than a weekday (seasonality). To guess next Saturday you do not average everything; you take the weekend pattern and add the growth.

The cart store works the same way. Its daily peak memory rises as carts that are never removed pile up, and the weekend is higher than the week. In the lab that series is **synthetic**: the file is generated from a fixed seed so every learner gets the same 63 days, ending on the day the store reaches 20 MiB. A real store's numbers will differ, and the page says so wherever it matters.

The model is **ETS** (error, trend, seasonality), a classical model that keeps a level, a slope and a weekly pattern and updates each a little every day. It comes from the `statsforecast` library, and the lab fits it (adjusts its numbers to match the history) with an additive trend (growth by a fixed amount each day) and a weekly cycle. A forecast is not one line. The **prediction interval** is the band that should hold most of the real values, and the lab uses 80 percent. A wide band says "I am not sure", and you must show it. A single date without a band looks more certain than the model is.

## Backtesting — grading the forecast on the past

Before you trust a gauge, you check it against a tank you already know. **Backtesting** does that for a forecast: pretend you are standing on an earlier day, forecast what followed, and compare with what really happened. Repeat from several earlier days (**forecast origins**) and average the misses.

You need a yardstick. The **seasonal-naive baseline** says "next Saturday will equal last Saturday". It is cheap, it needs no fitting, and it is what a sensible colleague would say. Your model has to beat it on the horizon you act on (how many days ahead you need the answer), or the model is machinery you do not need. The lab reports the error in three buckets (1 to 3 days ahead, 4 to 7, 8 to 14) and the ratio of the model's error (the average miss, in MiB) to the baseline's. A ratio under 1 means the model is better. A ratio close to 1 means ship the baseline.

Read the table the way a reviewer would. Which bucket matters for a request that takes two weeks to fill? Did the 80 percent band hold about 80 percent of the real values? A result that says "the model wins" without those two answers is a claim, not evidence. When the baseline wins, say so in the review. That is a good result: you saved the team a model to maintain.

## Time to exhaustion — when the line meets the limit

The question Lena asked has a number as its answer: **time to exhaustion** is how many days until the forecast reaches the limit. Take the day the forecast first meets 20 MiB. Take it again for the top edge of the band (the earliest the model thinks it could happen) and the bottom edge (the latest). Report all three. On the fuel gauge, it is the day the needle reaches empty. "Between 20 and 27 days, most likely 26" is a sentence you can defend. "26 days" is not.

A **warning** is a rule on that number: raise a finding when time to exhaustion is 14 days or less. The number moves every day because every new point nudges the fit, so the rule asks for two days in a row before it speaks. The warning is a finding, the record defined at the top of this page, with an added `forecast` section. The **warning lead time** is the gap between the warning and the day the store really hits the limit. It is the number that tells you whether the forecast was useful: a warning with three days of lead is a forecast that arrived too late for a change request.

To watch this without waiting weeks, the lab uses an **accelerated clock**. It replays the seeded history one simulated day per tick (one step of the clock): fit on the days so far, forecast, check the rule, move on. The method is real and only the waiting is removed. The result also has a limit: it is one series and one replay, so the lead time you see is an example, not a promise.

## When a forecast does not apply — the limit moved

A map is accurate until the road is closed. A forecast assumes the world keeps behaving as it did, and that includes the limit. Change the limit and every number on the page is about a store that no longer exists.

That is the planned failure of this module. A fault switch built into the lab shop, `valkeyMemoryPressure`, sets the cart store's memory ceiling just below what it is using now, with no eviction (the store refuses new writes instead of dropping data). New cart writes can then be refused. No trend forecast could have seen this: the series did not drift toward it. The right behaviour is not a revised date. It is a review that says: the limit changed from 20 MiB to this, the forecast no longer applies, and someone should find out who changed it.

This is also why the review step reads the limit **live** and compares it with the limit the forecast assumed. By design it also catches a quieter case: someone raises the limit after a ticket, and the warning keeps paging for a problem that has already been fixed.

## Agents on a schedule — a review that writes itself

A scheduled run is the same agent defined at the top of this page, started by a clock instead of an alert. Think of the Monday stock-take at a warehouse: same person, same checklist, every week, a written note at the end. The checklist here is the **`capacity-review` skill**, and the note is the review.

You have three places to run a schedule. A **local scheduler** (cron, the timer program on a Linux host, or `bin/schedule` in the lab, which does the same on a seconds clock) can reach your cluster. A **CI schedule** (a pipeline that runs on a timer) is good for the same job when the runner can reach what it needs. A **hosted scheduled run** (a vendor's cloud runs your prompt on a timer) usually cannot reach a private cluster, so use it for cleaned, exported data, never for live investigation.

A scheduled run has no one watching it, so the limits do the supervising. The run is read-only, bounded in turns (the steps the agent takes, each a reply or a tool call), cost and time, and it must return the answer format (the fixed fields the agent has to reply with). This module adds a `capacity_review` section to that format with the resource, the limit assumed and the limit now, whether the forecast applies, the assumptions, the owner and the next decision. A review without an owner and a next decision is a report nobody acts on.

## What a forecast can and cannot claim about the sale

*Optional reading: not in the deck or the core lab.*

The Meteor Shower Sale is a traffic event the history never saw. A trend model does not know about it. If you want a sale date, build an **assumed scenario** (for example, growth at 1.5 times the trend) and label every number from it as an assumption. Never mix scenario numbers with measured ones in the same table. A **time-series foundation model** (a large model trained on many series, run as it is, with no fitting of your own) can be tried on the same series, and it is held to the same test: beat the baseline on your backtest, or leave it out. The lab keeps both as optional sections.

## Sources

- [Hyndman and Athanasopoulos, "Forecasting: Principles and Practice" (3rd edition), prediction intervals and time series cross-validation](https://otexts.com/fpp3/)
- [Nixtla statsforecast documentation: AutoETS and SeasonalNaive](https://nixtlaverse.nixtla.io/statsforecast/)
- [Valkey documentation: the `maxmemory` setting and eviction policies](https://valkey.io/topics/lru-cache/)

## 60-second recap

:::tip[60-second recap]

- Predictive operations gives you a date and a range early enough to act. It suits slow problems: memory growth, disk, quota, certificates.
- A forecast needs a trend, a weekly or daily pattern and an interval. Show the band; a date without it looks more certain than it is.
- Backtest against a seasonal-naive baseline from several origins, by horizon. If the ratio is close to 1, ship the baseline.
- Time to exhaustion is the day the forecast meets the limit, with an earliest and a latest from the band. A warning rule on it needs a lead time you can measure.
- A forecast assumes the limit. When the limit changes, the forecast no longer applies, and the review must say so instead of giving a new date.
- A scheduled agent run is the same read-only agent started by a clock. Hosted runs are for exported data, not for a private cluster.
- A review without an owner and a next decision is a report, not a decision.

:::

For the lab: forecast and backtest the cart store, replay the accelerated clock to see the warning, then schedule the agent's review, trip the `valkeyMemoryPressure` fault switch and read the next review.

You will meet this again in modules 10 and 12.
