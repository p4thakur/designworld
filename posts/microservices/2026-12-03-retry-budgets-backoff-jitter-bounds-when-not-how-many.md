---
date: 2026-12-03
company: gRPC (gRFC A6 retry throttling) / Twitter Finagle (RetryBudget) / Envoy (retry budget)
topic: Exponential backoff with jitter controls when retries happen, not how many. gRPC's retry policy already jitters every backoff by random(0.8, 1.2) and caps maxAttempts at 5 client-side, so during a sustained outage every request still makes all 5 attempts (5x load; 125x when three layers each retry 5 times). gRFC A6 therefore adds retry throttling: a per-server-name token_count starting at maxTokens, -1 per failure, +tokenRatio per success, retries and hedges disabled at token_count <= maxTokens/2. With maxTokens 10 and tokenRatio 0.1: five consecutive failures trip it; break-even failure rate is 0.1/1.1 ~ 9.1%. Finagle's default RetryBudget deposits 1,000 per request and withdraws 5,000 per retry (20%), 10-second TTL on deposits, 10 retries/sec floor. Envoy's retry budget caps concurrent retries at 20% of active + pending requests, min_retry_concurrency 3.
category: microservices
post_type: contrarian
opening_style: challenge_assumption
slug: retry-budgets-backoff-jitter-bounds-when-not-how-many
---

## Sources

- gRFC [A6: gRPC Retry Design](https://github.com/grpc/proposal/blob/master/A6-client-retries.md) (Noah Eisen, Eric Gribkoff; status Implemented; last updated 2024-08-23). Primary.
  - Backoff: "The initial retry attempt will occur after `initialBackoff * random(0.8, 1.2)`. After that, the `n`-th attempt will occur after `min(initialBackoff*backoffMultiplier**(n-1), maxBackoff) * random(0.8, 1.2))`."
  - "`maxAttempts` in both `retryPolicy` and `hedgingPolicy` have, by default, a client-side maximum value of 5." Higher service-config values are treated as 5 unless the client changes the channel argument.
  - Throttling: "gRPC prevents server overload due to retries and hedged RPCs by disabling these policies when the client's ratio of failures to successes passes a certain threshold. The throttling is done per server name." Example config `"maxTokens": 10, "tokenRatio": 0.1`.
  - "Every failed RPC will decrement the `token_count` by 1. Every successful RPC will increment the `token_count` by `tokenRatio`."
  - "If `token_count` is less than or equal to the threshold, defined to be `(maxTokens / 2)`, then RPCs will not be retried until `token_count` rises over the threshold." Retries do not block: "Retry attempts are canceled and the failure returned to the client application."
  - Only retryable / non-fatal status codes and pushback count as failures, "This avoids conflating server failure with responses to malformed requests (such as the `INVALID_ARGUMENT` status code)."
  - `maxTokens` must be in (0, 1000]; `tokenRatio` > 0, precision beyond 3 decimals ignored.
- Twitter Finagle [RetryBudget.scala](https://github.com/twitter/finagle/blob/develop/finagle-core/src/main/scala/com/twitter/finagle/service/RetryBudget.scala). Primary.
  - Doc comment: "A retry budget is useful for attenuating the amplifying effects of many clients within a process retrying requests multiple times. This acts as a form of coordination between those retries."
  - `DefaultTtl = 10.seconds`, `DefaultMinRetriesPerSec = 10`, default `percentCanRetry` 0.2 ("allows for about 20% of the total requests to be retried on top of a minimum number per second").
  - `ScaleFactor = 1000.0`; `depositAmount = 1000`; `withdrawalAmount = ScaleFactor / percentCanRetry` = 5,000 at 20%; `reserve = minRetriesPerSec * ttl.inSeconds * withdrawalAmount`; backed by `TokenBucket.newLeakyBucket(ttl, reserve, ...)`.
- Envoy [circuit_breaker.proto](https://github.com/envoyproxy/envoy/blob/main/api/envoy/config/cluster/v3/circuit_breaker.proto), `Thresholds.RetryBudget`. Primary.
  - `budget_percent`: "limit on concurrent retries as a percentage of the sum of active requests and active pending requests ... Defaults to 20%."
  - `min_retry_concurrency`: "The limit on the number of active retries may never go below this number ... Defaults to 3."
  - Without a budget, `max_retries` (parallel retries to the cluster) defaults to 3.
- Not reachable from this session: Google SRE book chapter "Addressing Cascading Failures" (sre.google) and the AWS Builders' Library article on timeouts, retries and backoff with jitter (aws.amazon.com). Both discuss retry amplification and budgets, but nothing in the post is sourced from them.

**Key primary-source detail:** gRPC already puts jitter on every retry (`random(0.8, 1.2)`) and its designers still added a separate failure-ratio throttle. Working the A6 numbers through: starting at 10 tokens with a threshold of 5, five consecutive failures disable retries, and the drift per RPC, 0.1 x (1 - f) - f, is zero at f = 0.1/1.1, about 9.1%. That is why the doc describes the example as roughly "10%". Second detail: Finagle avoids floats in its token bucket by depositing 1,000 per request and charging 1,000 / percentCanRetry per retry, so the 20% default is literally "five requests buy one retry".

Derived/interpretive (the author's reading, not stated verbatim by a source): the 5x worst case assumes a sustained outage where all attempts fail; the 125x figure is 5^3 for three layers that each retry 5 times; the ~1.2x worst case for a 20% budget ignores the per-second floor (Finagle) and min_retry_concurrency (Envoy); the 9.1% break-even and "five straight failures" are arithmetic on A6's example values; the diagram's curve assumes independent failures (1 + f + f^2 + f^3 + f^4). The "loan / credit limit" framing and why teams default to backoff are opinion.

---

## LinkedIn Post

Exponential backoff with jitter is the standard answer to retry storms. It answers the wrong question.

Backoff decides when a retry happens. It says nothing about how many.

Look at gRPC's own retry policy. Jitter is already built in: every backoff is multiplied by random(0.8, 1.2). Clients cap maxAttempts at 5 by default. Now take a backend that's down for 30 seconds. Every request that arrives still makes all 5 attempts, just nicely spread out. The backend sees 5x its normal load at exactly the moment it can least afford it. Jitter made the storm smooth. It didn't make it smaller.

Stack it three services deep, 5 attempts each, and one user click can become 125 calls to the database at the bottom.

That's why the gRPC retry design (gRFC A6) puts a second mechanism next to backoff: retry throttling. Each client keeps a token count per server name, starting at maxTokens, say 10. Every failure costs 1 token. Every success earns back tokenRatio, say 0.1. Once the count falls to maxTokens/2, retries stop and the failure goes straight back to the caller.

The math is the clever part. Five failures in a row with no successes is enough to trip it. The break-even failure rate is 0.1/1.1, about 9.1%. Above it, the bucket drains. Below it, it refills. The client never needs to be told the backend is overloaded. Its own success ratio tells it.

Finagle does the same thing with different bookkeeping. Every request deposits 1,000 units, every retry withdraws 5,000. Five requests buy one retry: a 20% budget, deposits expire after 10 seconds, and a floor of 10 retries per second keeps quiet clients from being starved. Envoy caps concurrent retries at 20% of active requests, minimum 3.

Notice the shape. None of these are about timing. They're ratios. A budget turns "retry each failure up to N times", unbounded in aggregate, into "retries may be at most X% of traffic", bounded no matter how bad it gets. Worst case drops from 5x to about 1.2x.

So why do we default to backoff alone? Because it's local. One request, one loop, easy to approve in a code review. A budget needs state shared across every request in the process, and that looks like overengineering right up until the outage.

Retries are a loan against the backend's spare capacity. Backoff sets the payment schedule. Only a budget sets the credit limit.

#DistributedSystems #Microservices #SRE #gRPC

---

## Twitter Version

Backoff with jitter is not a retry storm fix. It's a retry storm scheduler.

gRPC already jitters every backoff by random(0.8, 1.2). Clients cap attempts at 5. Backend down for 30s? Every request still makes all 5 attempts. 5x load, just smoother.

Three layers deep, 5 attempts each: 125 calls for one click.

So gRPC added retry throttling. Token count starts at 10. Failure: -1. Success: +0.1. At 5 or below, no retries. Break-even ≈ 9.1% failures.

Finagle: each request deposits 1,000, each retry costs 5,000. Envoy: retries ≤ 20% of active requests.

Backoff picks when. A budget picks how many.
