---
date: 2027-01-02
company: MongoDB (5.0 implicit default write concern w:"majority" and the primary-secondary-arbiter exception)
topic: Before 5.0 a replica set's default write concern was w:1, acknowledged by the primary alone, and the rollback docs say such writes "may be rolled back if the primary steps down before the write operations have replicated". MongoDB 5.0 made w:"majority" the implicit default write concern (IDWC), except where the Default Write Concern Formula says `if ((#arbiters > 0) AND (#non-arbiters <= majority(#voting nodes)) then {w:1} else {w:majority}` (ReplSetConfig::isImplicitDefaultWriteConcernMajority, present at r5.0.0, absent at r4.4.0). Reason (repl README): a PSA set that loses its secondary keeps a primary through the arbiter's vote but cannot satisfy majority writes. A reconfig (including a force reconfig) that would change the IDWC is rejected unless a cluster-wide write concern (CWWC) is set; shard servers fassert on startup (5684400) if the formula yields w:1 and no CWWC is set. Reproduced on Docker mongo images: 4.4.30 PSS and 5.0.33/8.0.40 PSA return no defaultWriteConcern field from getDefaultRWConcern; 5.0.33 PSS and 8.0.40 4-data+1-arbiter return w:"majority" (source implicit). rs.addArb on an 8.0.40 two-node set fails with code 103 NewReplicaSetConfigurationIncompatible. Partitioning the primary and inserting from a client on the same host: PSA acknowledged in 0.53 s, then rolled back into rollback/<uuid>/removed.2027-01-02T01-31-01.0.bson (36 bytes, {_id:"order-1042",total:129}); PSS returned NotWritablePrimary after 9.9 s and the same document was also rolled back locally. PSA with the secondary stopped: default write acknowledged, w:majority with wtimeout 3000 failed WriteConcernFailed, lastCommittedOpTime 15 s behind appliedOpTime.
category: databases
post_type: structured
opening_style: the_decision
slug: mongodb-5-default-majority-write-concern-psa-arbiter
---

## Sources

- MongoDB server [src/mongo/db/repl/README.md](https://raw.githubusercontent.com/mongodb/mongo/master/src/mongo/db/repl/README.md), sections "Cluster-Wide Write Concern", "Implicit Default Write Concern", "Implicit Default Write Concern and Sharded Clusters", "Replica Set Reconfigs", "Force Reconfigs". Primary. The formula verbatim; "for replica sets with arbiters, we want to ensure that we set the implicit default to a value that the set can satisfy in the event of one data-bearing node going down"; "Once a user sets a CWWC, we disallow unsetting it"; "If the new value of the implicit default write concern is different from the old value, we will fail the reconfig"; "we will also fail force reconfigs that may change the IDWC"; "We will fassert shard servers on startup if no CWWC is set and the result of the default write concern formula is `{w: 1}`".
- [src/mongo/db/repl/repl_set_config.cpp](https://raw.githubusercontent.com/mongodb/mongo/master/src/mongo/db/repl/repl_set_config.cpp) `ReplSetConfig::isImplicitDefaultWriteConcernMajority()`: `return arbiters == 0 || _writableVotingMembersCount > _majorityVoteCount;` with the comment "This will prevent arbiters from keeping the primary elected while no majority write can be fulfilled." The function exists at tag [r5.0.0](https://raw.githubusercontent.com/mongodb/mongo/r5.0.0/src/mongo/db/repl/repl_set_config.cpp) and not at [r4.4.0](https://raw.githubusercontent.com/mongodb/mongo/r4.4.0/src/mongo/db/repl/repl_set_config.cpp) (grep count 1 vs 0).
- [src/mongo/db/repl/replication_coordinator_impl.cpp](https://raw.githubusercontent.com/mongodb/mongo/master/src/mongo/db/repl/replication_coordinator_impl.cpp): reconfig check returning `NewReplicaSetConfigurationIncompatible` "Reconfig attempted to install a config that would change the implicit default write concern..."; shard startup `fassert(5684400, ...)` "Cannot start shard because the implicit default write concern on this shard is set to {w : 1}...".
- MongoDB docs (mongodb/docs on GitHub): [includes/5.0-default-wc.rst](https://raw.githubusercontent.com/mongodb/docs/master/source/includes/5.0-default-wc.rst) (formula and the 2+1 → w:1, 4+1 → majority table); [core/replica-set-rollbacks.txt](https://raw.githubusercontent.com/mongodb/docs/main/content/manual/manual/source/core/replica-set-rollbacks.txt) ("{ w: 1 } only provides acknowledgment of write operations on the primary. Data may be rolled back if the primary steps down before the write operations have replicated"); [tutorial/mitigate-psa-performance-issues.txt](https://raw.githubusercontent.com/mongodb/docs/main/content/manual/manual/source/tutorial/mitigate-psa-performance-issues.txt) (lagged commit point: storage engine keeps all changes after the commit point, "increase cache pressure", oplog allowed to grow past its configured size; mitigation votes:0/priority:0 then rs.reconfigForPSASet()); [includes/fact-eMRC-always-true-in-5.0.rst](https://raw.githubusercontent.com/mongodb/docs/main/content/manual/manual/source/includes/fact-eMRC-always-true-in-5.0.rst) (enableMajorityReadConcern can no longer be set to false in 5.0; earlier it was the PSA cache-pressure escape hatch).
- Not readable from this session: www.mongodb.com docs site, jira.mongodb.org, the 5.0 release notes page (network policy). The docs text above comes from the docs source repo instead.

**Key primary-source detail:** the arbiter carve-out is deliberately sticky. A reconfig (even a force reconfig) that would flip the implicit default in either direction is refused until you set a cluster-wide write concern, and once set, that cluster-wide value can never be unset. Sharded clusters won't even start a PSA shard without one.

**Reproduction (this session):** Docker images mongo:4.4 (4.4.30), mongo:5.0 (5.0.33), mongo:8.0 (8.0.40), one container per member on a user-defined bridge network.
- `getDefaultRWConcern`: 4.4.30 PSS: no defaultWriteConcern field. 5.0.33 PSS: `{w:'majority', wtimeout:0}`, source implicit. 5.0.33 PSA: no defaultWriteConcern field. 8.0.40 PSA: none. 8.0.40 four data + one arbiter: `{w:'majority'}`.
- 8.0.40 two-node set (implicit majority), `rs.addArb(...)`: `code=103 NewReplicaSetConfigurationIncompatible: Reconfig attempted to install a config that would change the implicit default write concern. Use the setDefaultRWConcern command to set a cluster-wide write concern and try the reconfig again.`
- Partition test (8.0.40): baseline doc written with w:majority, then `docker network disconnect` of the primary, then `insertOne({_id:"order-1042", total:129})` with no write concern from mongosh inside the primary's container. PSA: `{"acknowledged":true}`, client returned in 0.53 s; new primary elected from secondary + arbiter; after reconnect the old primary was SECONDARY, the doc was absent everywhere, and `/data/db/rollback/<uuid>/removed.2027-01-02T01-31-01.0.bson` (36 bytes) contained `{"_id":"order-1042","total":129}`. PSS: client got `NotWritablePrimary: not primary` after 9.9 s; the document had also been applied locally and was also rolled back into a removed.*.bson file.
- PSA with secondary stopped (8.0.40): default insert acknowledged; `w:"majority", wtimeout:3000` → `WriteConcernFailed waiting for replication timed out`; after ~9 s more of default writes, lastCommittedOpTime trailed appliedOpTime by 15 s.

Derived/interpretive (author's): "the topology people pick to save money" is opinion; the order-1042 document is a test value; election timing for the PSA case was not measured separately (checked 20 s later).

## LinkedIn Post

MongoDB 5.0 made an unusual call: it changed what "acknowledged" means for every app that never chose a write concern. Then it wrote one topology out of the change.

Before 5.0 the default was w:1. The primary applies your write, says OK, and replicates afterwards. If that primary drops off the network before a secondary copies the write, the others elect a new primary. When the old one returns, it rolls the write back and dumps it into a BSON file on disk. Your app got an OK for an order nobody can find.

5.0 made w:"majority" the implicit default: no OK until a majority of voting members have the write. No driver change, no config change.

Except when arbiters are involved. The rule, from the server's repl README:

arbiters > 0 AND data-bearing voters <= majority of voters → w:1

Primary + secondary + arbiter: 3 voters, majority 2, 2 data nodes. So w:1. The reasoning: if the secondary dies, the arbiter's vote keeps the primary in place, but only one node has the data. Majority writes would wait forever, because wtimeout defaults to 0. MongoDB picked "writes keep working" over "acknowledged means durable" for the topology people choose to save a server.

And it locks that choice in. Add an arbiter to a 2-node set and the server refuses: "Reconfig attempted to install a config that would change the implicit default write concern." You have to set a cluster-wide default first, and once set it can't be unset. A sharded cluster won't start a PSA shard without one.

I ran both shapes in containers on 8.0.40. Cut the primary off the network, then insert from a client on that same machine.

PSA: acknowledged in 0.53 s. A new primary was elected. When the old one rejoined, order-1042 sat in rollback/…/removed.2027-01-02T01-31-01.0.bson. 36 bytes the app believed were saved.

Three data nodes: the write also landed locally and was also rolled back. The difference was the client. It waited 9.9 s and got NotWritablePrimary. The data was never safe in either case. Majority just stops telling you it is.

With the PSA secondary stopped, default writes kept succeeding, a majority write timed out, and the commit point froze 15 s behind the newest write. The docs spell out the next stage: cache pressure, and an oplog allowed to grow past its size limit.

The takeaway isn't "majority good, w:1 bad." A default write concern is a promise about what happens in a failure, and an arbiter is a vote that holds no copy of the data. Run getDefaultRWConcern. If there's no defaultWriteConcern field and your driver doesn't set one, you're on w:1.

#MongoDB #Databases #DistributedSystems #SRE

## Twitter Version

1/ MongoDB 5.0 changed the default write concern from w:1 to w:"majority". Unless your replica set has an arbiter. Then you're still on w:1, and nothing in the output says so.

2/ w:1 = the primary says OK before any secondary has the write. Partition the primary, a new one gets elected, the old one rolls your write back into a .bson file. The app already got its OK.

3/ The carve-out: arbiters > 0 AND data voters <= majority(voters) → w:1. For PSA that's 2 <= 2. Why: lose the secondary and the arbiter keeps the primary elected, but majority writes can never finish.

4/ It's sticky on purpose. Adding an arbiter to a 2-node set fails with error 103: "would change the implicit default write concern." Set a cluster-wide default first. It can't be unset afterwards.

5/ Repro on 8.0.40, primary cut off, insert with no write concern set. PSA: acked in 0.53 s, later found in rollback/removed.*.bson. 3 data nodes: same doc rolled back, but the client got NotWritablePrimary after 9.9 s.

6/ Majority didn't save the write. It stopped lying about it. Run getDefaultRWConcern: no defaultWriteConcern field means w:1.
