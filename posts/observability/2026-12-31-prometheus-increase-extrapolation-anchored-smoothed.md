---
date: 2026-12-31
company: Prometheus (rate()/increase() extrapolation vs the `anchored` and `smoothed` range-selector modifiers)
topic: Prometheus docs say increase() "is extrapolated to cover the full time range ... so that it is possible to get a non-integer result even if a counter increases only by integer increments." The raw alternative (last - first sample inside the window) undercounts, because in Prometheus 3 range selectors are left-open, so a [1m] window with 15 s scrapes holds 4 samples spanning 45 s (steady +4/min counter reads 3). extrapolatedRate() scales the observed delta to the window when the first/last samples are within 1.1x the average sample interval of the edges, otherwise extrapolates only half an interval (2.51.0, #13725), and never extrapolates below zero (durationToZero). Proposals named xrate / yrate / arate never reached consensus (design doc 0052). Prometheus 3.7.0 (2025-10-15) added `anchored` and `smoothed` behind --enable-feature=promql-extended-range-selectors (#16457); 3.16.0 (2026-11-04) made them stable and always-on (#19697). anchored uses the last sample before the range within the lookback delta (default 5 m) and returns integers on float counters; smoothed interpolates across both boundaries and needs a sample after the range, so docs require query_offset on rule groups. Reproduced on the v0.316.0 PromQL engine: after a 4-minute scrape gap on a 4/min counter, increase(c[1m]) = 1.5, anchored = 18, smoothed = 4; at "now" smoothed reads 3.667 then 3.333 on a steady 4.
category: observability
post_type: contrarian
opening_style: challenge_assumption
slug: prometheus-increase-extrapolation-anchored-smoothed
---

## Sources

- Prometheus docs, [querying/functions.md](https://raw.githubusercontent.com/prometheus/prometheus/main/docs/querying/functions.md). Primary. `increase()`: "The increase is extrapolated to cover the full time range as specified in the range vector selector, so that it is possible to get a non-integer result even if a counter increases only by integer increments." `rate()`: "the calculation extrapolates to the ends of the time range, allowing for missed scrapes or imperfect alignment of scrape cycles with the range's time period."
- Prometheus docs, [querying/basics.md, "Extended range selectors"](https://raw.githubusercontent.com/prometheus/prometheus/main/docs/querying/basics.md). Primary. `anchored`: "Uses the most recent sample (within the lookback delta) at the beginning of the range ... No extrapolation or interpolation is applied"; "When using the anchored modifier with the increase function on float samples, the results returned are integers." `smoothed`: "requires a sample after the evaluation interval"; in rules it "will typically *under-estimate* the result", "you **must** apply a `query_offset` to the rule group".
- Prometheus proposal [0052 Extended range selectors semantics](https://raw.githubusercontent.com/prometheus/proposals/main/proposals/0052-extended-range-selectors-semantics.md) (originally 2025-04-04, owner @roidelapluie). Primary. "has long been a source of confusion, unintended results, and misaligned expectations"; "proposals like xrate, arate, and others have surfaced over the years, none have achieved wide consensus"; links x-rate, y-rate, a-rate docs; mentions "the left-open range selectors introduced in Prometheus v3"; Q&A admits anchored over short ranges can be "significantly" influenced by datapoints far before the range; non-goal: "Make silent or implicit changes to existing functions".
- Prometheus [CHANGELOG.md](https://raw.githubusercontent.com/prometheus/prometheus/main/CHANGELOG.md). Primary. 2.51.0 (2024-03-18): "Constrain extrapolation in rate() to half of sample interval #13725". 3.7.0 (2025-10-15): "Add support for experimental anchored and smoothed rate behind feature flag `promql-extended-range-selectors`. #16457". 3.16.0 (2026-11-04): "Smoothed and Anchored vector selectors are now stable and always-on. #19697".
- Prometheus `promql/functions.go`, `extrapolatedRate()` at [v2.51.0](https://raw.githubusercontent.com/prometheus/prometheus/v2.51.0/promql/functions.go) and v0.316.0 (Go module tag for 3.16.0). Primary. `extrapolationThreshold := averageDurationBetweenSamples * 1.1`; beyond it `durationToStart/End = averageDurationBetweenSamples / 2`; `durationToZero := sampledInterval * (samples.Floats[0].F / resultFloat)` caps start extrapolation so counters never extrapolate below zero.

**Key primary-source detail:** the integer answer people wanted (raw last minus first) is itself biased low. A left-open [1m] window with 15 s scrapes contains 4 samples covering 45 s, so a counter climbing a steady 4/min reads 3 in every window. Extrapolation exists to fix coverage; the fractions come with it.

**Reproduction (this session):** `promqltest` + `promql.Engine` from `github.com/prometheus/prometheus@v0.316.0`, lookback delta 5 m, 15 s load interval.
- A, steady +1 per scrape, eval at t=300/305/310/600 s: `max_over_time - min_over_time` over [1m] = 3; `increase`, `anchored`, `smoothed`, `c - c offset 1m` = 4.
- B, single increment (0 → 1 between t=120 s and t=135 s): at t=140 s `increase` = 1.111, anchored/smoothed = 1. At t=180 s `increase` = 0, anchored = 1, smoothed = 1. At t=190 s smoothed = 0.3333, anchored = 1.
- C, counter c=8 at t=120 s, no samples until t=375 s (c=25), then +1 per scrape: at t=390 s `increase` = 1.5, **anchored = 18**, smoothed = 4, `c - c offset 1m` = 18; at t=420 s anchored = 20, others 4; at t=435 s all 4.
- D, eval past the newest sample (t=600 s) on a steady counter: smoothed 4 at t=600, **3.667 at t=605, 3.333 at t=610**; default and anchored 4.

Derived/interpretive (author's): "an alert firing on a scrape gap" is an inference from scenario C, not a reported incident. The scenario uses an evaluation time 15 s after recovery; real gaps also produce staleness markers, which the design doc says `anchored` ignores (the repro has no staleness markers because samples were simply absent). Issue threads for the xrate history (#3806, #8429, #12967) were not readable from this session; history claims rely on design doc 0052.

## LinkedIn Post

Everyone calls a fractional increase() a Prometheus bug. The integer everyone asked for is the number that lies worst.

The docs say it outright: increase() is extrapolated to cover the full range, "so that it is possible to get a non-integer result even if a counter increases only by integer increments." Prometheus' own design doc calls rate() and friends "a source of confusion, unintended results, and misaligned expectations." Proposals named xrate, yrate and arate came and went without consensus.

Here's why the obvious fix is wrong. A 1-minute window with 15-second scrapes holds 4 samples. In Prometheus 3 the range is left-open, so those samples span 45 seconds, not 60. Last minus first gives you 45 seconds of growth. On a counter climbing a steady 4 per minute, that's 3. In every window. A 25% undercount wearing the costume of exactness.

So rate() and increase() stretch what they saw to the window. If the first and last samples sit within 1.1 average intervals of the edges, scale to the full range; otherwise extrapolate half an interval; never extrapolate below zero. Right on average, fractional in particular. One single increment, caught near the edge: 1.111.

Prometheus 3.7 (October 2025) finally shipped the integer as a modifier: increase(x[1m] anchored). Since 3.16 in November it's stable and always on. It borrows the last sample before the window, so that single increment reads exactly 1.

Now the part nobody reads. "Before the window" means anywhere inside the lookback delta: 5 minutes by default. On the v0.316.0 PromQL engine: a counter growing 4 per minute, scrapes missing for 4 minutes, then back. Fifteen seconds after recovery, increase(c[1m] anchored) returned 18. Plain increase() returned 1.5. smoothed returned 4.

The integer pinned four minutes of growth onto one minute. That's an alert firing because a scrape gap ended.

smoothed interpolates across both edges and got the gap right. It also needs a sample after the window. Evaluated at "now" on a steady 4, it read 3.667, then 3.333. The docs say any rule group using it must set a query_offset.

There was never an exact increase on sampled data. There are three answers that cheat in three directions. The default stays inside the window and invents fractions. anchored hands you integers by reaching up to 5 minutes into the past. smoothed is the most accurate and borrows from the future.

Prometheus didn't fix rate(). It made you pick which lie your alert can live with.

#Prometheus #Observability #SRE #PromQL

## Twitter Version

1/ A fractional increase() isn't a Prometheus bug. The integer people wanted is worse: a [1m] window with 15s scrapes holds 4 samples spanning 45s. Last minus first on a steady 4/min counter = 3. Every window.

2/ So rate()/increase() extrapolate to the window edges. Right on average, fractional per window. One increment can read 1.111.

3/ Prometheus 3.7 added the integer as a modifier, `[1m] anchored`. Stable since 3.16 (Nov 2026). It borrows the last sample before the window.

4/ "Before" means up to the 5-min lookback delta. Repro on the real engine: 4/min counter, 4-min scrape gap. Right after recovery: increase = 1.5, anchored = 18, smoothed = 4.

5/ smoothed fixes the gap but needs a sample after the window. At "now" a steady 4 reads 3.667, then 3.333. Docs: set query_offset in rules.

6/ No exact increase on sampled data. Default invents fractions, anchored reaches 5 min back, smoothed needs the future. Pick the lie your alert can live with.
