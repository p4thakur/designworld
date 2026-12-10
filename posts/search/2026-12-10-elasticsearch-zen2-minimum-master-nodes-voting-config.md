---
date: 2026-12-10
company: Elasticsearch (Zen1 minimum_master_nodes -> Zen2 voting configurations)
topic: Before 7.0, Elasticsearch split-brain safety rested on discovery.zen.minimum_master_nodes, a hand-computed quorum (master_eligible/2 + 1) that defaulted to 1 in the docs (-1 in code, where the election check returns true when the value is < 1) and had to be updated by hand as the cluster grew; misconfiguration only logged a "This can result in data loss!" warning. Elasticsearch 7.0's new cluster coordination (Zen2, TLA+-specified, one-to-one with CoordinationState.java) ignores the setting and stores a voting configuration of node IDs in the cluster state. The Reconfigurator rounds it down to odd size (4 nodes -> 3 voters so a 2-2 split keeps one side available), elections need a quorum of both last committed and last accepted configs, and it keeps the old config if the new one lacks a live quorum. The cost moved to cluster.initial_master_nodes bootstrapping and voting exclusions.
category: search
post_type: narrative
opening_style: mid_scene
slug: elasticsearch-zen2-minimum-master-nodes-voting-config
---

## Sources

- Elasticsearch 6.8 reference, [`modules/node.asciidoc` "Avoiding split brain with minimum_master_nodes"](https://github.com/elastic/elasticsearch/blob/6.8/docs/reference/modules/node.asciidoc). Primary. Setting "defaults to `1`"; two-node partition walkthrough: "Each node elects itself as the new master... the result is two clusters, or a _split brain_. These two nodes will never rejoin until one node is restarted. Any data that has been written to the restarted node will be lost."; quorum formula `(master_eligible_nodes / 2) + 1`; can be changed dynamically via the cluster update settings API.
- Elasticsearch 6.8 reference, [`setup/important-settings/discovery-settings.asciidoc`](https://github.com/elastic/elasticsearch/blob/6.8/docs/reference/setup/important-settings/discovery-settings.asciidoc) and [`modules/discovery/zen.asciidoc`](https://github.com/elastic/elasticsearch/blob/6.8/docs/reference/modules/discovery/zen.asciidoc). Primary. "To prevent data loss, it is vital to configure..."; the same setting gates elections and cluster-state commits.
- Elasticsearch 6.8 source, [`ElectMasterService.java`](https://github.com/elastic/elasticsearch/blob/6.8/server/src/main/java/org/elasticsearch/discovery/zen/ElectMasterService.java). Primary. `intSetting("discovery.zen.minimum_master_nodes", -1, ...)`; `if (minimumMasterNodes < 1) { return true; }`; `hasTooManyMasterNodes` triggers `logger.warn("value for setting ... is too low. This can result in data loss! ...")`.
- Elasticsearch 7.0 [migration notes, discovery changes](https://github.com/elastic/elasticsearch/blob/7.0/docs/reference/migration/migrate_7_0/discovery.asciidoc). Primary. "The `discovery.zen.minimum_master_nodes` setting is permitted, but ignored, on 7.x nodes"; `cluster.initial_master_nodes` required for bootstrapping; voting exclusions needed to remove half or more of the master-eligible nodes.
- Elasticsearch 7.0 reference, [`voting.asciidoc`](https://github.com/elastic/elasticsearch/blob/7.0/docs/reference/modules/discovery/voting.asciidoc) and [`quorums.asciidoc`](https://github.com/elastic/elasticsearch/blob/7.0/docs/reference/modules/discovery/quorums.asciidoc). Primary. Voting configuration stored in cluster state; majority of it decides; even-count clusters leave one node out, 4-node 2-2 split example; bootstrap "must come from outside the cluster: there is no safe way for the cluster to determine the bootstrap configuration correctly on its own."
- Elasticsearch 7.0 source, [`Reconfigurator.java`](https://github.com/elastic/elasticsearch/blob/7.0/server/src/main/java/org/elasticsearch/cluster/coordination/Reconfigurator.java) and [`CoordinationState.java`](https://github.com/elastic/elasticsearch/blob/7.0/server/src/main/java/org/elasticsearch/cluster/coordination/CoordinationState.java). Primary. `roundDownToOdd`; auto-shrink keeps at least 3; "If there are not enough live nodes to form a quorum in the newly-proposed configuration, it's better to do nothing."; `isElectionQuorum` requires a quorum of both `getLastCommittedConfiguration()` and `getLastAcceptedConfiguration()`.
- [elastic/elasticsearch-formal-models README](https://github.com/elastic/elasticsearch-formal-models). Primary. The cluster coordination TLA+ model "represents the core cluster coordination and metadata replication algorithm implemented in Elasticsearch 7.0" and has "a direct one-to-one implementation in Elasticsearch" (CoordinationState.java).
- Not reachable from this run's network, so not used: Elastic's blog "A new era for cluster coordination in Elasticsearch" (elastic.co) and GitHub meta-issue #32006. No figures from them are cited.

**Key primary-source detail:** the docs say minimum_master_nodes "defaults to 1", but the 6.8 source defaults it to -1 and the election check opens with `if (minimumMasterNodes < 1) return true;`. With the default, there was no quorum check at all. And the Zen2 Reconfigurator's fallback, which keeps the current voting config if the new one has no live quorum, is commented "it's better to do nothing."

Derived/interpretive (the author's reading, not stated by a source): "safety depended on a human doing arithmetic," "the mess didn't vanish, it moved," "they fail by stopping, not by forking your data" and the closing line are opinion. The 3->5 nodes / 2->3 example applies the documented quorum formula. "Zen2" is the internal name used in Elastic's issue tracker; the 7.0 docs just call it cluster coordination.

## LinkedIn Post

A network link between two Elasticsearch master-eligible nodes drops for a few seconds. Each node looks around, sees one master-eligible node (itself), and elects itself master. Both keep accepting writes.

That was the documented default behavior for years. The 6.x docs walk through this exact scenario: two clusters that "will never rejoin until one node is restarted," and anything written to the restarted side is lost.

The guard was one setting: discovery.zen.minimum_master_nodes. Set it to (master_eligible / 2) + 1 and a minority side refuses to elect anyone. The docs say it defaults to 1. In the 6.8 source the default is -1, and the election check starts with "if (minimumMasterNodes < 1) return true." No quorum required at all.

So safety depended on a human doing arithmetic, and redoing it every time the cluster changed. Grow from 3 to 5 master-eligible nodes and the number had to move from 2 to 3, in the config file and live via the settings API. Elasticsearch noticed when you got it wrong. It logged a warning: "This can result in data loss!" Then it carried on.

Elasticsearch 7.0 rebuilt cluster coordination (internally, Zen2) and the setting became "permitted, but ignored." The design was specified in TLA+, with a direct one-to-one Java implementation in CoordinationState.java.

The core idea: stop asking operators how many nodes to expect. The cluster stores a voting configuration, the exact set of node IDs whose votes count, inside the cluster state itself. A decision needs a majority of that set.

The Reconfigurator recomputes it as nodes come and go. It rounds the set down to an odd size, so with 4 master-eligible nodes only 3 vote. That sounds like losing a vote. It's the opposite: split 4 nodes 2-2 and neither side has 3 of 4, so the whole cluster stalls. With 3 voters, one half holds 2 of 3 and keeps going.

Changing the voting set is itself the dangerous moment, so an election needs a quorum of both the last committed and the last accepted configuration. And if the newly computed config doesn't have a live quorum, the code keeps the old one: "it's better to do nothing."

The mess didn't vanish, it moved. A brand-new cluster still needs cluster.initial_master_nodes, because "there is no safe way for the cluster to determine the bootstrap configuration correctly on its own." Removing half or more of the masters now means calling the voting exclusions API first. Those are new ways to hold it wrong. But they fail by stopping, not by forking your data.

The old setting asked operators for a number. The new design asks for names, once, and remembers them.

#Elasticsearch #DistributedSystems #SystemDesign #SRE

## Twitter Version

1/ Two Elasticsearch master nodes lose their link for a few seconds. Each sees one master-eligible node, itself, and elects itself master. Two clusters, both taking writes. Pre-7.0, that was the default.

2/ The guard was discovery.zen.minimum_master_nodes = (masters / 2) + 1. Docs said it defaulted to 1. The 6.8 source defaults to -1, and the election check opens with: if (minimumMasterNodes < 1) return true;

3/ Grow from 3 to 5 masters? You had to change it from 2 to 3 yourself. Get it wrong and Elasticsearch logged "This can result in data loss!" and kept going.

4/ 7.0 ignores the setting. The cluster stores a voting configuration (exact node IDs) in its own state, and a majority of that set decides. The protocol was specified in TLA+ first.

5/ It rounds voters down to an odd count. 4 nodes, 3 vote, so a 2-2 split still leaves one side with a quorum. If a new config has no live quorum, the code keeps the old one: "it's better to do nothing."

6/ The cost moved to day one: cluster.initial_master_nodes, because the cluster can't safely work out its first voters by itself. Misconfigure that and the cluster stops instead of forking.
