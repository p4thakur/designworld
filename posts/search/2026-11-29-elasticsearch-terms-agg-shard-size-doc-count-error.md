---
date: 2026-11-29
company: Elasticsearch (terms aggregation)
topic: A terms aggregation over N shards is a distributed top-K. Each shard ranks terms by its local doc count and sends only its top shard_size (default size * 1.5 + 10, so 25 for the default size of 10). The coordinator sums what it received. A term that sits just below the cutoff on every shard is under-counted or dropped entirely, even if it is the global #1. Elasticsearch reports this: sum_other_doc_count, and doc_count_error_upper_bound, computed as the sum over shards of the smallest doc count each shard returned (0 for a shard that returned fewer than shard_size terms, 0 for key order, -1 = unbounded for ascending count or sub-aggregation order). The docs say raising shard_size is "much cheaper" than raising size. Exact alternatives: order by key, composite aggregation, include partitions, or one shard.
category: search
post_type: contrarian
opening_style: shared_pain_point
slug: elasticsearch-terms-agg-shard-size-doc-count-error
---

## Sources

- Elasticsearch reference, [Terms aggregation](https://github.com/elastic/elasticsearch/blob/main/docs/reference/aggregations/search-aggregations-bucket-terms-aggregation.md) (main branch docs source; the same text is in the 8.15 `terms-aggregation.asciidoc`). Primary.
  - "By default, the `terms` aggregation returns the top ten terms with the most documents."
  - "the `terms` agg fetches more than the top `size` terms from each shard. It fetches the top `shard_size` terms, which defaults to `size * 1.5 + 10`."
  - "This helps, but it's still quite possible to return a partial doc count for a term. It just takes a term with more disparate per-shard doc counts."
  - "It is much cheaper to increase the `shard_size` than to increase the `size`. However, it still takes more bytes over the wire and waiting in memory on the coordinating node."
  - "`sum_other_doc_count` is the number of documents that didn't make it into the the top `size` terms. If this is greater than `0`, you can be sure that the `terms` agg had to throw away some buckets."
  - `doc_count_error_upper_bound` "is an upper bound to the error on the `doc_count` returned by each shard. It's the sum of the size of the largest bucket on each shard that didn't fit into `shard_size`."
  - Key order: "there is no error in the document count since if a shard does not return a particular term which appears in the results from another shard, it must not have that term in its index." Sub-aggregation or ascending count order: "the error in the document counts cannot be determined and is given a value of -1."
  - "Ordering terms by ascending document `_count` produces an unbounded error that Elasticsearch can't accurately report." Recommends `rare_terms` instead.
  - Sub-aggregation ordering is safe only for "sorting by a maximum in descending order, or sorting by a minimum in ascending order... the global answer (from combined shards) must be included in one of the local shard answers."
  - `min_doc_count` "is only applied after merging"; shard-level candidate selection "depends only on the order computed on the shard using local shard frequencies."
  - "If you have more unique terms and you need them all, use the composite aggregation instead." Also `include.partition` / `num_partitions` for splitting a full scan across requests.
- elastic/elasticsearch, [BucketUtils.java](https://github.com/elastic/elasticsearch/blob/main/server/src/main/java/org/elasticsearch/search/aggregations/bucket/BucketUtils.java). Primary. `suggestShardSideQueueSize(finalSize)`: "Request 50% more buckets on the shards in order to improve accuracy as well as a small constant that should help with small values of 'size'" → `(long) (finalSize * 1.5 + 10)`.
- elastic/elasticsearch, [TermsAggregatorFactory.java](https://github.com/elastic/elasticsearch/blob/main/server/src/main/java/org/elasticsearch/search/aggregations/bucket/terms/TermsAggregatorFactory.java). Primary. `adjustBucketCountThresholds()` applies the heuristic only when `isKeyOrder(order) == false` and the user left shard_size at default: "Use default heuristic to avoid any wrong-ranking caused by distributed counting".
- elastic/elasticsearch, [AbstractInternalTerms.java](https://github.com/elastic/elasticsearch/blob/main/server/src/main/java/org/elasticsearch/search/aggregations/bucket/terms/AbstractInternalTerms.java). Primary. `getDocCountError()` returns 0 if a shard sent fewer buckets than shard_size or the order is by key; for count-descending it returns "the doc count of the last term in the aggregation" (the minimum returned); otherwise -1. The reduce sums these across shards, and "If we are reducing only one aggregation (size == 1), the doc count error should be 0."
- Not used: elastic.co pages were blocked by this session's network settings, so the docs were read from their source files in the elastic/elasticsearch repo.

**Key primary-source detail:** the error bound isn't magic. In `AbstractInternalTerms.getDocCountError()`, each shard's contribution is simply the smallest doc count it sent back, because any term it didn't send must have had at most that many docs. A shard that returned fewer than shard_size terms contributes 0 since it sent everything. The bound is that per-shard floor, summed. The heuristic itself is a one-liner, `finalSize * 1.5 + 10`, and the factory skips it entirely for key order, where shards can't disagree about ranking.

Derived/interpretive (the author's, not stated by a source): the 5-shard "kiwi" scenario (300 docs on each shard, ranked #26 locally, 1,500 globally; error bound 5 × 400 = 2,000) is an illustrative construction that follows the documented algorithm; it is not from Elastic. The time-based-index framing ("a steady term loses to daily spikes") is the author's example of where disparate per-shard counts come from. The rule of thumb "if the error bound is larger than your smallest returned bucket, the ranking can't be trusted" is the author's reading of what the bound means.

---

## LinkedIn Post

Every "top 10" dashboard on Elasticsearch has the same quiet problem: the list may be wrong, and the response tells you so in a field almost nobody reads.

A terms aggregation looks like GROUP BY with ORDER BY count DESC LIMIT 10. It isn't. Over N shards, it is a distributed top-K, and exact distributed top-K means every shard shipping every term.

So each shard ranks terms by its own local count and sends only its top shard_size. The default is size × 1.5 + 10. In the source it's one line in BucketUtils: "Request 50% more buckets on the shards in order to improve accuracy." For the default size of 10, each shard sends 25.

The coordinator only sums what arrived. A term just below the cutoff on every shard is under-counted, or never shows up.

An illustration (mine, not Elastic's): 5 daily indices. Each day has 25 spiky terms with 400 docs, all different. "kiwi" has a steady 300 every day, ranked #26 locally. Globally kiwi has 1,500, almost 4× anything else. It is missing from your top 10.

The reflex fix is a bigger size. Elastic's own docs say the opposite: raising shard_size is "much cheaper" than raising size, since more candidates per shard is what fixes ranking. More output rows doesn't.

The contrarian move is to stop treating the number as exact and read the error bar Elasticsearch already computes.

sum_other_doc_count > 0 means buckets were thrown away. Set show_term_doc_count_error and you get doc_count_error_upper_bound. The math in AbstractInternalTerms is simple. Any term a shard didn't send had at most as many docs as the smallest one it did send. Sum that floor across shards and you have the worst case. A shard that sent fewer than shard_size terms adds 0, because it sent everything.

In the kiwi case that bound is 2,000: five shards, each with a floor of 400. Your #1 bucket is 400. The ranking is noise, and the response says so.

The order you sort by matters more than size. Order by term key and the error is zero: if a shard didn't send a key, it doesn't have it. Order by ascending count, or most sub-aggregations, and the bound becomes -1. Unbounded. The docs "strongly recommend against" _count asc and point you to rare_terms.

When you need the exact answer, use a different tool: composite aggregation, include partitions, or route the data to one shard.

Top-N over shards is an estimate. Elasticsearch gives you the error bar, and most dashboards drop it.

#Elasticsearch #DistributedSystems #Search #SystemDesign

---

## Twitter Version

Your Elasticsearch "top 10" may be missing the real #1. The response says so in a field nobody reads.

A terms agg is a distributed top-K. Each shard sends only its local top shard_size = size × 1.5 + 10. Default: 25.

A term ranked #26 on every shard can be the global winner and never arrive.

Fix isn't a bigger size. Docs: raising shard_size is "much cheaper."

Read the error bar: doc_count_error_upper_bound = sum, over shards, of the smallest count each shard sent.

Order by key: error 0. Order by _count asc: -1, unbounded.

Need exact? composite agg, or partitions.
