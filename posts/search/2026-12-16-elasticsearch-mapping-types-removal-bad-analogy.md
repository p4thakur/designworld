---
date: 2026-12-16
company: Elasticsearch (removal of mapping types)
topic: Elasticsearch shipped mapping types with the analogy "index ~ database, type ~ table". Its own reference docs later called this "a bad analogy that led to incorrect assumptions." Same-named fields across types were the same Lucene field, so they had to share one mapping. Unrelated entities in one index meant sparse data. In 5.x, norms reserved one byte per document per field (M docs, M bytes per field), and doc values had a similar problem. Identity leaked too, since _uid was type + "#" + id. The unwind went 5.6 (index.mapping.single_type, join field), 6.x (one type per index, _uid an alias of _id), 7.0 (types deprecated, _doc is an endpoint), 8.0 (types removed from requests).
category: search
post_type: confessional
opening_style: cold_fact
slug: elasticsearch-mapping-types-removal-bad-analogy
---

## Sources

- Elasticsearch reference, [`docs/reference/mapping/removal_of_types.asciidoc` (7.17 branch)](https://raw.githubusercontent.com/elastic/elasticsearch/7.17/docs/reference/mapping/removal_of_types.asciidoc). Primary; the 6.8 branch has the same text. "Initially, we spoke about an ``index'' being similar to a ``database'' in an SQL database, and a ``type'' being equivalent to a ``table''. This was a bad analogy that led to incorrect assumptions." "In an Elasticsearch index, fields that have the same name in different mapping types are backed by the same Lucene field internally ... both `user_name` fields must have the same mapping (definition) in both types." "...you want `deleted` to be a `date` field in one type and a `boolean` field in another type in the same index." "...storing different entities that have few or no fields in common in the same index leads to sparse data and interferes with Lucene's ability to compress documents efficiently." "The `_type` field was combined with the document's `_id` to generate a `_uid` field." Schedule: 5.6.0 adds `index.mapping.single_type: true` and the `join` field. 6.x enforces a single type per index and makes `_uid` an alias for `_id`. In 7.x, "`_doc` is a permanent part of the path, and represents the endpoint name rather than the document type". 8.x: "Specifying types in requests is no longer supported."
- Elasticsearch 5.6 source, [`core/src/main/java/org/elasticsearch/index/mapper/Uid.java`](https://raw.githubusercontent.com/elastic/elasticsearch/5.6/core/src/main/java/org/elasticsearch/index/mapper/Uid.java). Primary. `DELIMITER = '#'`; `createUid(String type, String id) { return type + DELIMITER + id; }`
- Elasticsearch 6.8 source, [`server/.../index/mapper/MapperService.java`](https://raw.githubusercontent.com/elastic/elasticsearch/6.8/server/src/main/java/org/elasticsearch/index/mapper/MapperService.java). Primary. "Rejecting mapping update to [...] as the final mapping would have more than 1 type".
- Elasticsearch 5.6 reference, [`docs/reference/how-to/general.asciidoc`, "Avoid sparsity"](https://raw.githubusercontent.com/elastic/elasticsearch/5.6/docs/reference/how-to/general.asciidoc). Primary. "The way this `norm` lookup is implemented currently is by reserving one byte for each document ... documents that do not have a value will also require one byte of storage." "...if an index has `M` documents, norms will require `M` bytes of storage *per field*." "Avoid putting unrelated data in the same index."
- Apache Lucene 7.0.0, [`lucene/CHANGES.txt`](https://raw.githubusercontent.com/apache/lucene-solr/releases/lucene-solr/7.0.0/lucene/CHANGES.txt). Primary. "LUCENE-7407: Doc values APIs have been switched from random access to iterators." "LUCENE-7489: Better storage of sparse doc-values fields with the default codec."
- Background only, not quoted: Elastic blog "Sparse versus dense document values with Apache Lucene". www.elastic.co wasn't reachable from this session, so the post doesn't rely on it.

**Key primary-source detail:** the 5.6 docs explain sparsity at the byte level, with norms read by indexing a one-byte-per-document array at `doc_id`, so every document pays for every normed field. And in 5.x `_uid` really was the string `type + "#" + id` (Uid.java). Both details are buried below the headline "same field name, same mapping" explanation most summaries give.

Derived/interpretive (author's reading): "four major versions" counts 5.x through 8.x. The claims that the analogy "cost nothing on day one" and that the fix was "about admitting the mental model was wrong" are the author's framing. Doc values' exact per-document overhead depended on encoding (the docs say "slightly more complex"), so the post only says they had "a similar problem."

## LinkedIn Post

Elasticsearch's reference docs contain a sentence few vendors ever write about their own core abstraction: "This was a bad analogy that led to incorrect assumptions."

The analogy: an index is a database, a mapping type is a table. It shipped with the first release, and for years it was how everyone modeled data. One twitter index, with a user type and a tweet type.

It made sense. People already knew databases and tables. Separate types looked like separate schemas, with one index to operate.

But types were never tables. An Elasticsearch index sits on Lucene indices, and Lucene has a single namespace for fields. user_name in the user type and user_name in the tweet type were the same Lucene field, so they had to share one mapping. Want deleted to be a date in one type and a boolean in another? You couldn't.

The second cost was quieter. Lucene identifies documents by integer doc IDs. The 5.6 docs explain that norms were looked up by "reserving one byte for each document", read at index doc_id. So an index with M documents paid M bytes per field with norms, even if only a few documents had that field. Doc values had a similar problem. Mixing users and tweets meant every tweet paid for user fields it would never have. The same docs told you to "avoid putting unrelated data in the same index", which is exactly what types encouraged.

Even identity leaked. In 5.x, _uid was literally type + "#" + id. That's how two documents with the same _id could live in one index.

Unwinding it took four major versions. 5.6 added index.mapping.single_type and the join field to replace type-based parent/child. 6.x allowed one type per index and made _uid an alias for _id. 7.0 deprecated types in requests. _doc stayed in the URL, but now it names an endpoint, not a type. 8.0 removed types from requests entirely.

It's hard to blame the original designers. Explaining a new system through a familiar one is how adoption happens. The analogy cost nothing on day one. Years later it cost a migration that every user had to go through.

Lucene 7 eventually stored sparse doc values much better. By then the decision had already been made, and the fix wasn't really about bytes. It was about admitting that the mental model was wrong.

#Elasticsearch #Lucene #Search #SystemDesign

## Twitter Version

1/ Elasticsearch's docs, about their own original abstraction: "This was a bad analogy that led to incorrect assumptions." The analogy: index = database, type = table.

2/ Types were never tables. Lucene has one field namespace per index. user_name in "user" and user_name in "tweet" were the same field and had to share one mapping.

3/ The quiet cost: norms reserved 1 byte per document per field, read at doc_id. M docs, M bytes per field, whether a doc had the field or not. Mixing entities in one index was exactly what types invited.

4/ Even IDs leaked. In 5.x, _uid was literally type + "#" + id.

5/ The unwind: 5.6 single_type + join field → 6.x one type per index → 7.0 types deprecated, _doc becomes an endpoint → 8.0 gone.

6/ A familiar analogy is how a new system gets adopted. It's also a debt every user ends up paying back.
