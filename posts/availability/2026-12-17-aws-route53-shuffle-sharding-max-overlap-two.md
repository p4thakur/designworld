---
date: 2026-12-17
company: AWS Route 53 (shuffle sharding, Infima)
topic: Route 53 assigns each hosted zone 4 of 2,048 virtual name servers (C(2048,4) = 730,862,190,080 shuffle shards). Compared with 512 fixed groups of 4, shuffle sharding touches more customers partially (~0.78% of random shards share 1+ server vs 0.2% sharing a fixed group) but almost none fully. Infima's StatefulSearchingShuffleSharder enforces maximumOverlap by storing every (overlap+1)-subset of each assigned shard and backtracking past candidates whose subsets are taken. It only helps if clients retry across endpoints. SimpleSignatureShuffleSharder seeds java.util.Random from MD5(seed + identifier) and warns to use an app-unique seed against targeted collision attacks.
category: availability
post_type: structured
opening_style: specific_number
slug: aws-route53-shuffle-sharding-max-overlap-two
---

## Sources

- Amazon Route 53 Infima, [`README.md`](https://raw.githubusercontent.com/awslabs/route53-infima/master/README.md). Primary (AWS-authored, Apache-2.0). "If the client has some built in resilience, such as support for multiple endpoints with short timeouts, and/or uses Route 53 DNS failover to handle endpoint failures, then Shuffle Sharding may exponentially increase the degree of isolation." "The overall service-level impact is dramatically reduced to 1/(N choose K)". StatefulSearchingShuffleSharder "can then use this datastore to enforce guarantees about overlap between shuffle shards. For example you may specify that no two assigned shuffle shards may overlap by more than two endpoints."
- Infima source, [`StatefulSearchingShuffleSharder.java`](https://raw.githubusercontent.com/awslabs/route53-infima/master/src/main/java/com/amazonaws/services/route53/infima/StatefulSearchingShuffleSharder.java). Primary. After assigning a shard it saves every sublist of size `maximumOverlap + 1` (`new IterableSubListGenerator<T>(shard.getAllEndpoints(), maximumOverlap + 1)` then `store.saveFragment(fragment)`). `areThereTooManyCollisions` rejects a candidate if any of its (maximumOverlap+1)-subsets `isFragmentUsed`. "This class will perform a recursive backtracking search and make every effort to identify any computable shuffle shards." Throws `NoShardsAvailableException` when nothing fits.
- Infima source, [`SimpleSignatureShuffleSharder.java`](https://raw.githubusercontent.com/awslabs/route53-infima/master/src/main/java/com/amazonaws/services/route53/infima/SimpleSignatureShuffleSharder.java). Primary. `MessageDigest.getInstance("MD5")` over `seed` + `identifier`, "Use the first 64 bits of the checksum as our seed for Random()", then `Collections.shuffle(..., entropy)`. Comment: "It's therefore important to use a seed likely to be unique to your application, to protect against targeted collision attacks."
- AWS Builders' Library, "Workload isolation using shuffle-sharding" (https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding/). Source of the Route 53 figures: 2048 virtual name servers, a shuffle shard of four per customer domain, "730 billion" possible shards, and no customer domain sharing more than two virtual name servers with another. **aws.amazon.com and builder.aws.com were not reachable from this session**; these figures were confirmed through search-engine excerpts of that page, not a direct read. Worth a manual check before posting.

**Key primary-source detail:** the overlap guarantee isn't a property of the math. It's bookkeeping. Infima stores every 3-endpoint subset of every assigned 4-endpoint shard and backtracks past any candidate that reuses one. The hash-based sharder's comment warning about "targeted collision attacks" via a predictable seed is also only in the source.

Derived/interpretive (author's own math, Python `math.comb`): C(2048,4) = 730,862,190,080. A random 4-of-2048 shard shares >=1 server with another random shard with probability 1 - C(2044,4)/C(2048,4) ≈ 0.78%, and >=2 with ≈ 0.0017%. 512 fixed groups of 4 gives 1/512 ≈ 0.2%. Each overlap-2 shard consumes C(4,3) = 4 of C(2048,3) = 1,429,559,296 triples, an upper bound of ~357M shards (not in the post). "Most HTTP clients don't" retry across endpoints is the author's judgment.

## LinkedIn Post

Route 53 splits its capacity into 2,048 virtual name servers and gives every hosted zone 4 of them. That's 730,862,190,080 possible combinations. The number matters less than what it lets AWS promise.

Start with plain sharding. Put the same 2,048 servers into 512 fixed groups of 4. If one customer's traffic is poisonous, or a DDoS lands on their domain, the group dies. So do the other customers in that group, and 1/512 of everyone goes fully dark.

Shuffle sharding gives each customer their own 4 servers, picked from all 2,048. AWS's open-source Infima library describes the result as a blast radius of "1/(N choose K)".

That phrase hides the interesting part. A random 4-of-2,048 shard shares at least one server with about 0.78% of other shards. That's more customers touched than the 0.2% under plain sharding. The win is that almost nobody is taken out. Under 0.002% of random shards share even two servers, and none share all four.

Then AWS removes the luck. Infima's StatefulSearchingShuffleSharder enforces a maximumOverlap by storing every (overlap+1)-sized subset of each assigned shard. With overlap 2, each new 4-server shard saves its 4 triples. A candidate gets rejected if any of its triples is already taken, and the search backtracks until it finds one that fits. That's how AWS can say no domain shares more than two name servers with any other.

There's a catch the math doesn't show. Shuffle sharding only helps if the client retries. The README says it plainly: it works "if the client has some built in resilience", such as multiple endpoints with short timeouts. DNS resolvers already try another name server when one fails. Most HTTP clients don't.

One detail from the source code: the simpler hash-based sharder seeds its shuffle from MD5(seed + id), and the comments warn you to pick a seed "unique to your application, to protect against targeted collision attacks." If an attacker can predict the mapping, they can choose identifiers that share your servers.

The lesson isn't "add more shards." Isolation is something client and server do together. The server spreads each customer across a unique set of servers. The client has to be willing to try the next one.

#SystemDesign #DistributedSystems #AWS #Reliability

## Twitter Version

1/ Route 53: 2,048 virtual name servers, 4 per hosted zone. C(2048,4) = 730,862,190,080 possible shards. The number isn't the point.

2/ Fixed groups of 4: one poisoned customer takes down their group. 1/512 of everyone goes dark.

3/ Shuffle sharding: a random 4-of-2,048 overlaps at least one server with ~0.78% of others. That's more people touched, but almost nobody is down. They still have 3 healthy servers.

4/ AWS doesn't leave that to chance. Infima stores every 3-server subset of every assigned shard and backtracks past any candidate that reuses one. So no two zones share more than 2 servers.

5/ The fine print: it only works if the client tries the next endpoint. DNS resolvers do. Your HTTP client probably doesn't.

6/ Also from the source: the hash sharder seeds from MD5(seed + id), with a warning. If the seed is predictable, attackers can choose ids that land on your servers.
