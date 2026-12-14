---
date: 2026-12-14
company: OpenTelemetry Collector (tail_sampling processor + load_balancing exporter)
topic: Tail-based sampling in the OTel Collector is stateful. The tail_sampling processor buffers spans per trace for decision_wait (default 30s) in a circular buffer of num_traces (default 50,000) and requires that "All spans for a given trace MUST be received by the same collector instance." The documented scaling pattern is two tiers, with the load_balancing exporter routing by traceID over a consistent-hash ring (CRC32, 131,071 positions, 200 points per endpoint). When the backend list changes, about R/N routes are rerouted, and resolvers (DNS polls every 5s by default) leave "a window of time in which the true topology doesn't match." So in-flight traces get split across sampler instances and decided twice. Separately, buffer overflow evicts the oldest trace before its decision (sampling_trace_dropped_too_early), and late spans whose decision has left the buffer get treated as a new trace unless decision_cache is configured.
category: observability
post_type: narrative
opening_style: mid_scene
slug: otel-tail-sampling-loadbalancing-ring-reshuffle
---

## Sources

- OpenTelemetry Collector Contrib, Tail Sampling Processor [`processor/tailsamplingprocessor/README.md`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md). Primary. Quotes and values used: "All spans for a given trace MUST be received by the same collector instance for effective sampling decisions"; Statefulness warning, "The processor keeps spans in memory while it waits to make a sampling decision"; `decision_wait` (default = 30s); `num_traces` (default = 50000); `block_on_overflow` (default = false), "the oldest traces are evicted to make room"; "A circular buffer is used ... When a new trace arrives, the oldest trace is removed. This can cause a trace to be dropped before it's sampled"; metric `otelcol_processor_tail_sampling_sampling_trace_dropped_too_early`; advice to compare p1 of `sampling_trace_removal_age` to `decision_wait`; Late-arriving spans, Scenario 2: "(Default, no decision cache configured) After the sampling decision is removed from the buffer, it's as if this component has never seen the trace before: The late spans are buffered for decision_wait seconds and then a new sampling decision is made"; Scaling section recommends "two layers of collectors ... one with the load balancing exporter, and one with the tail sampling processor"; example latency policy `threshold_ms: 5000`.
- OpenTelemetry Collector Contrib, Load Balancing Exporter [`exporter/loadbalancingexporter/README.md`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/README.md). Primary. "When a list of backends is updated, some of the signals will be rerouted to different backends. Around R/N of the 'routes' will be rerouted differently"; "if routing stability is important for your use case and your list of backends are constantly changing, consider using the groupbytrace processor"; "the actual backend load isn't taken into consideration"; DNS resolver `interval` default 5s; "a window of time in which the true topology doesn't match the view of the loadbalancingexporter remains"; re-route on delivery failure is disabled by default (exporter-level queue/retry off); "The consistent hashing mechanism will ensure a deterministic result between instances sharing the same configuration and resolve an exact list of backend endpoints."
- OpenTelemetry Collector Contrib, [`exporter/loadbalancingexporter/consistent_hashing.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/consistent_hashing.go). Primary. `maxPositions uint32 = 131071`, `defaultWeight int = 200` ("the number of points in the ring for each entry"), CRC32-IEEE of the identifier mod maxPositions, "a consistent hash ring following Karger et al." (current main, read 2026-12-14).

**Key primary-source detail:** the exporter's own README quantifies the damage of a resize, "Around R/N of the routes will be rerouted", and the processor's README says what happens to the half-trace that lands on the new owner: with no decision cache, "it's as if this component has never seen the trace before." Read together, every resize of the sampling tier splits in-flight traces and decides them twice. Neither README says that in one place.

Derived/interpretive (the author's reading, not stated verbatim by a source): the ~1,667 new traces/sec figure is arithmetic (50,000 buffered traces / 30s decision_wait), assuming steady arrival. "Two tier-1 instances can disagree for a few seconds" follows from per-instance resolvers polling independently plus the README's "sharing the same ... exact list" condition. The "incident = autoscale = split traces" framing and the operational advice are the author's.

## LinkedIn Post

The tail sampler kept the failing span from checkout and dropped the rest of the trace. Same trace ID. Two collectors. Two different decisions.

That's how tail-based sampling usually breaks. Nothing errors. The trace you need is just half there.

The idea is sound. Head sampling decides at the first span, before anyone knows the request will fail. Tail sampling waits. The OpenTelemetry tail_sampling processor buffers every span of a trace for decision_wait (default 30s), then runs policies: keep errors, keep anything over 5s, keep 1% of the rest.

Its README puts the catch in one line: all spans for a given trace MUST reach the same collector instance. Put three collectors behind round-robin and each sees a third of every trace, and decides alone.

The documented fix is a second tier. Tier 1 runs the load_balancing exporter, which hashes the trace ID with CRC32 onto a ring of 131,071 positions, 200 points per backend, and always forwards that trace to the same tier-2 collector. Tier 2 does the sampling.

That holds until tier 2 scales.

Add a pod and around R/N of routes move, per the exporter's own docs. A trace that started on collector B sends its remaining spans to new collector D. B decides on half a trace. D has never seen it, buffers the other half for 30s, and decides again. The DNS resolver re-polls every 5s by default, so two tier-1 instances can briefly hold different backend lists and send one trace ID two ways. The docs admit a window where "the true topology doesn't match."

Memory is the second trap. num_traces defaults to 50,000 in a circular buffer. At a 30s wait, that's about 1,667 new traces/sec before the oldest trace is evicted before its decision ever runs. The only signal is a counter: sampling_trace_dropped_too_early.

Then stragglers. Once a decision falls out of the buffer, a late span looks like a brand-new trace and gets sampled on its own, unless decision_cache is on.

No component here is wrong. The exporter is honest about remapping. The processor is honest about state. But the moment you scale the sampling tier is usually an incident, which is exactly when you wanted traces whole.

The mitigations are unglamorous: size tier 2 for peak instead of autoscaling it hard, add groupbytrace before the exporter, turn on decision_cache, and alert when removal age p1 creeps toward decision_wait.

Tail sampling doesn't remove the cost of keeping everything. It moves it into a stateful tier that hates being resized.

#OpenTelemetry #Observability #DistributedSystems #SRE

## Twitter Version

1/ Tail sampling has a quiet failure mode: one trace ID, two collectors, two different keep/drop decisions. You get the error span without the request that caused it.

2/ OTel's tail_sampling buffers each trace for 30s, then decides. Its README: all spans of a trace MUST hit the same collector instance.

3/ So you add a tier: load_balancing exporter, CRC32(traceID) on a 131,071-slot ring, 200 points per backend. Same trace, same sampler.

4/ Then you autoscale the sampler tier. ~R/N of routes move. Half a trace stays on the old pod, half lands on a new one that "has never seen the trace before." Decided twice.

5/ Also: a 50,000-trace circular buffer at 30s wait means ~1,667 new traces/sec before traces get evicted undecided.

6/ Stateful sampling tiers want fixed size. The time you're most tempted to scale them is mid-incident, exactly when you need whole traces.
