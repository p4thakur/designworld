---
date: 2026-12-29
company: Elasticsearch / Lucene (default shards 5 -> 1, per-shard BM25 statistics)
topic: BM25 idf = log(1 + (N - n + 0.5)/(n + 0.5)) uses per-shard docCount and docFreq by default, so with ES's pre-7.0 default of 5 primary shards (murmur3(_id) routing) small indices, custom routing and multi-index queries score identical documents differently. Lucene term statistics still count deleted docs until a merge, so primary and replica copies diverge. Fixes: preference string (same copies per user), dfs_query_then_fetch (extra round trip, global stats), and 7.0's default number_of_shards 1 (PR #30539). 7.0 also auto-sets number_of_routing_shards to the largest numShards x 2^x <= 1024 (PR #27451) so a 1-shard index can be _split later; 6.x logged a deprecation warning when no shard count was given. Lucene 9.12 repro: same doc 0.86 vs 2.98 across two shards; 1 shard 1.21 for both; primary merged 2.24 vs replica unmerged 0.86 with the same 811 live docs.
category: search
post_type: structured
opening_style: mid_scene
slug: elasticsearch-default-shards-five-to-one-per-shard-idf
---

## Sources

- Lucene `BM25Similarity.java`, [main](https://raw.githubusercontent.com/apache/lucene/main/lucene/core/src/java/org/apache/lucene/search/similarities/BM25Similarity.java). Primary. `idf(long docFreq, long docCount)`: "Implemented as `log(1 + (docCount - docFreq + 0.5)/(docFreq + 0.5))`"; explanation text "N, total number of documents with field".
- Lucene `TermsEnum.java`, [main](https://raw.githubusercontent.com/apache/lucene/main/lucene/core/src/java/org/apache/lucene/index/TermsEnum.java). Primary. `totalTermFreq()`: "like other term measures, this measure does not take deleted documents into account" (i.e. deleted docs are not subtracted).
- Elasticsearch docs, "Getting consistent scoring", [`docs/reference/how-to/recipes/scoring.asciidoc` @ 7.17](https://raw.githubusercontent.com/elastic/elasticsearch/7.17/docs/reference/how-to/recipes/scoring.asciidoc). Primary. "Index statistics ... may be different across copies of the same shard due to deleted documents ... for practical reasons, those deleted documents are taken into account for index statistics"; recommends a user/session id as `preference`; "By default, Elasticsearch makes each shard responsible for producing its own scores"; lists index-time routing, querying multiple indices, "too little data in your index"; recommends `index.number_of_shards: 1` "which is the default" or `dfs_query_then_fetch`, whose extra round trip "should be very cheap" except with "a very large number of fields/terms or fuzzy queries".
- Elasticsearch 7.0 breaking changes, [`migrate_7_0/indices.asciidoc` @ 7.17](https://raw.githubusercontent.com/elastic/elasticsearch/7.17/docs/reference/migration/migrate_7_0/indices.asciidoc). Primary. "Index creation no longer defaults to five shards ... Starting with 7.0.0, the default is now one shard per index." Also: indices created from 7.0 get an automatic `index.number_of_routing_shards`.
- Elasticsearch 7.0.0 release notes, [`release-notes/7.0.asciidoc` @ 7.17](https://raw.githubusercontent.com/elastic/elasticsearch/7.17/docs/reference/release-notes/7.0.asciidoc). Primary. "Default to one shard #30539"; "Automatically prepare indices for splitting #27451".
- `IndexMetaData.buildNumberOfShardsSetting()` at [v6.8.0](https://raw.githubusercontent.com/elastic/elasticsearch/v6.8.0/server/src/main/java/org/elasticsearch/cluster/metadata/IndexMetaData.java) (`Math.min(5, maxNumShards)`) vs [v7.0.0](https://raw.githubusercontent.com/elastic/elasticsearch/v7.0.0/server/src/main/java/org/elasticsearch/cluster/metadata/IndexMetaData.java) (default `1`). Primary.
- `MetaDataCreateIndexService.java` [v6.8.0](https://raw.githubusercontent.com/elastic/elasticsearch/v6.8.0/server/src/main/java/org/elasticsearch/cluster/metadata/MetaDataCreateIndexService.java). Primary. When no shard count is set: `deprecationLogger.deprecated("the default number of shards will change from [5] to [1] in 7.0.0; if you wish to continue using the default of [5] shards, you must manage this on the create index request or with an index template")`.
- `MetadataCreateIndexService.calculateNumRoutingShards`, [7.17](https://raw.githubusercontent.com/elastic/elasticsearch/7.17/server/src/main/java/org/elasticsearch/cluster/metadata/MetadataCreateIndexService.java). Primary. "We use as a default number of routing shards the higher number that can be expressed as numShards * 2^x that is less than or equal to the maximum number of shards: 1024"; `numSplits = Math.max(1, numSplits)`.
- Split index docs, [`indices/split-index.asciidoc` @ 7.17](https://raw.githubusercontent.com/elastic/elasticsearch/7.17/docs/reference/indices/split-index.asciidoc) and [@ v6.1.0](https://raw.githubusercontent.com/elastic/elasticsearch/v6.1.0/docs/reference/indices/split-index.asciidoc) (the page does not exist at v6.0.0). Primary. Split hard-links segments, then "Hashes all documents again ... to delete documents that belong to a different shard"; a one-shard index "may by split into an arbitrary number of shards greater than 1"; 6.1 required a `number_of_routing_shards` set at creation, "This requirement has been removed in Elasticsearch 7.0." Also the section on why ES does not do incremental (N to N+1) resharding.
- `IndexRouting.java` and `OperationRouting.java`, [7.17](https://raw.githubusercontent.com/elastic/elasticsearch/7.17/server/src/main/java/org/elasticsearch/cluster/routing/IndexRouting.java). Primary. Shard = `Math.floorMod(hash, routingNumShards) / routingFactor` with `Murmur3HashFunction.hash(effectiveRouting)`; `preference` is hashed with `Murmur3HashFunction.hash(preference)` to pick copies.
- `index-modules.asciidoc` at [v7.0.0](https://raw.githubusercontent.com/elastic/elasticsearch/v7.0.0/docs/reference/index-modules.asciidoc) and v7.2.0 still say "Defaults to 5." while the code default was 1; v7.3.0 says "Defaults to 1." (Side detail, not in the post.)
- Local reproduction (this session): Lucene 9.12.0 `lucene-core` jar, `ByteBuffersDirectory`, `StandardAnalyzer`, default `BM25Similarity`, `TermQuery(body:refund)`. Each "shard" = 1,000 filler docs ("order refund status update" or "order status update") + one target doc "refund policy". Shard A (201 docs with "refund"): target scores 0.86109114. Shard B (3 docs): 2.9776764. Both shards combined via `addIndexes` into one index (N = 2,002, docFreq 204): both targets 1.2133127. Primary/replica: two copies of shard A, 190 "refund" filler docs deleted in both; the copy that ran `forceMerge(1)` has maxDoc 811, docFreq 11, score 2.2432177; the copy with `NoMergePolicy` has maxDoc 1,001, numDocs 811, docFreq 201, score 0.86109114. The skew between shards is deliberately extreme to make the effect visible.
- Not reachable from this session: elastic.co (blog, guide) and the GitHub PR pages for #30539/#27451 (api.github.com blocked). Release dates are not used in the post.

**Key primary-source detail:** The change that made a 1-shard default safe was not #30539 itself but #27451: since 7.0, `calculateNumRoutingShards` gives every new index `numShards x 2^x <= 1024` routing shards (1,024 for a 1-shard index), so `_split` works on any index without planning ahead. Before that (6.1-6.x), an index was only splittable if `number_of_routing_shards` had been set at creation.

Derived/interpretive (author's): "5 was headroom, because you couldn't add primaries later" is the author's reading of why 5 was the default; no primary source states the original rationale. "At millions of documents, hashing evens the statistics out" restates the docs' "since documents are routed evenly to shards by default, then index statistics should be very similar". "Whichever copy serves the request decides the order" follows from the docs' replica explanation (the post avoids claiming round-robin, since 7.0 enables adaptive replica selection). The closing "sampling decision" framing is the author's.

## LinkedIn Post

Same query, run twice in a row, nothing indexed in between. The results come back in a different order. Elasticsearch's own docs describe this, and the fix that stuck was changing a default.

BM25 weighs a term by how rare it is: idf = log(1 + (N - n + 0.5) / (n + 0.5)). N is documents with the field, n is documents containing the term. Each Elasticsearch shard is a separate Lucene index, and by default each shard scores with its own N and n.

Until 7.0, every index got 5 primary shards, with documents routed by murmur3 of the _id. At millions of documents, hashing evens the statistics out. With a small index, custom routing, or a query across several indices, it doesn't.

I reproduced it with Lucene 9.12. The same document, "refund policy", in two 1,001-doc shards. Where 201 docs mention "refund", it scores 0.86. Where 3 do, 2.98. Identical text, 3.5x apart. (The skew is deliberate.)

Replicas add a second source. A deleted or updated doc stays in its segment, marked deleted, until a merge, and Lucene's term statistics still count it. Primary and replica merge on their own schedules. Both of my copies held 811 live docs: the merged one saw n = 11 and scored 2.24, the unmerged one saw n = 201 and scored 0.86. Whichever copy serves the request decides the order.

Elastic's fixes come in three sizes.

A preference string (user or session id): murmur3 of it picks the same copies every time. Consistent for that user, not correct.

search_type=dfs_query_then_fetch: an extra round trip collects term stats from every shard, the coordinator merges them, and shards score with global numbers. Cheap, unless the query is fuzzy or spans many fields and terms, since every term is looked up in every terms dictionary first.

The default: 7.0 changed number_of_shards from 5 to 1 (PR #30539). One shard, one set of statistics. In my repro, both documents then score 1.21.

What made 1 safe is the quieter change. 5 was headroom, because you couldn't add primaries later. 7.0 also made every new index splittable (PR #27451): number_of_routing_shards defaults to the largest shards × 2^x up to 1,024. _split hard-links segments and deletes the docs that now hash elsewhere, no reindex. 6.x logged a warning on every index created without a shard count: "the default number of shards will change from [5] to [1] in 7.0.0".

Shard count looks like a capacity decision. In search it is also a sampling decision: every extra shard is a smaller sample of what counts as rare.

#Elasticsearch #Search #SystemDesign #DistributedSystems

## Twitter Version

1/ Same Elasticsearch query, twice in a row, nothing indexed in between. Different order. The cause is BM25's idf, computed per shard by default.

2/ Lucene 9.12 repro: identical doc "refund policy" in two shards. Shard where 201 docs say "refund": 0.86. Shard where 3 do: 2.98. Same text, 3.5x.

3/ Replicas drift too. Deleted docs count in term stats until a merge. Same 811 live docs: merged copy scores 2.24, unmerged copy 0.86.

4/ Fixes: preference=<user id> (consistent, not correct), dfs_query_then_fetch (global stats, +1 round trip), and in 7.0 the default went from 5 shards to 1.

5/ The quiet enabler: 7.0 also gave every index 1,024 routing shards (for 1 primary), so _split works later without a reindex. Shard count is a capacity decision and a sampling decision.
