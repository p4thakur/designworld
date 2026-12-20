---
date: 2026-12-20
company: Kubernetes SIG Network (kube-proxy iptables / IPVS / nftables)
topic: kube-proxy's iptables mode puts one rule per Service IP:port in the KUBE-SERVICES chain, so first-packet latency is O(n) in Services and depends on chain position; iptables has no incremental API (lock, download whole ruleset, edit, re-upload). KEP-3453 (1.26) halved p50 network programming latency in the 5,000-node test (~27s -> ~13s) but jobs still ran minSyncPeriod 10s. IPVS (2017) never became default - still needed iptables, every Service IP on kube-ipvs0, schedulers useless because per-node state isn't shared. nftables mode (alpha 1.29, beta 1.31, GA 1.33) = one rule + verdict map keyed ip . proto . port, ~O(1); at 30,000 Services nftables p99 beat iptables p01. IPVS deprecated (KEP-5495, 1.35). iptables still the default.
category: infrastructure
post_type: confessional
opening_style: cold_fact
slug: kube-proxy-iptables-to-nftables-verdict-map
---

## Sources

- Kubernetes blog, "NFTables mode for kube-proxy", Dan Winship (Red Hat), 2025-02-28, [source](https://raw.githubusercontent.com/kubernetes/website/main/content/en/blog/_posts/2025/nftables-kube-proxy/index.md). Primary. "The iptables API was designed for implementing simple firewalls"; one KUBE-SERVICES rule per Service IP and port, so first-packet check is "O(n) in the number of Services", with best/avg/worst "mostly determined by whether a given Service IP address appears earlier or later in the KUBE-SERVICES chain"; nftables "single rule, using a 'verdict map'", "roughly O(1)"; "In the 30,000 Service cluster, the p99 (approximately worst-case) latency for nftables manages to beat out the p01 latency for iptables by a few microseconds"; nftables updates are O(changed) and each component gets "its own private table", "no global lock contention"; IPVS: "kube-ipvs0 device needs to have every Service IP address assigned to it"; IPVS schedulers "had no way of sharing their state with the proxies on other nodes"; IPVS "probably doomed in the long run"; requires kernel 5.13+; iptables remains the default. Latency data from KubeCon NA 2024 talk "From Observability to Performance".
- KEP-3866 "Add an nftables-based kube-proxy backend", [raw](https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-network/3866-nftables-proxy/README.md), [kep.yaml](https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-network/3866-nftables-proxy/kep.yaml). Primary. "IPTables is the bottleneck in kube-proxy performance, and it always will be until we stop using it." Adding a rule: "acquire a lock, download the entire ruleset from the kernel, find the appropriate place... re-upload the entire ruleset to the kernel, and release the lock." IPVS "added... in 2017", "this never really happened"; kubeadm #817 quotes; the "[not sure that it was ever intended for IPVS to be the default]" link points to Wikipedia's "The Fox and the Grapes". Iptables-based 1000-node perf test "still uses minSyncPeriod: 10s, while the nftables-based one does not". Milestones: alpha 1.29, beta 1.31, stable 1.33. Endpoint dispatch via `numgen random mod N vmap`.
- KEP-3453 "Minimizing iptables-restore input size", [raw](https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-network/3453-minimize-iptables-restore/README.md). Primary. 5,000-node test: 2x improvement in network_programming_duration_seconds, p50 "from about 27 seconds to about 13"; tests ran `--iptables-min-sync-period 10s`; alpha 1.26.
- KEP-5495 "Deprecate ipvs mode in kube-proxy", [raw](https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-network/5495-deprecate-ipvs-mode-in-kube-proxy/README.md), [kep.yaml](https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-network/5495-deprecate-ipvs-mode-in-kube-proxy/kep.yaml). Primary. "sig-network currently lacks maintainers who are familar with the ipvs backend code"; milestone deprecated: v1.35; plan ends with `pkg/proxy/ipvs` removed.
- KEP-5343 "Make nftables the default kube-proxy backend", [raw](https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-network/5343-nftables-to-default/README.md). Status: provisional (so iptables is still the default).

**Key primary-source detail:** the IPVS post-mortem. Its one theoretical edge, smarter schedulers, was useless in practice because kube-proxy runs independently on every node and the schedulers can't share state. And the KEP answers "was IPVS ever meant to be the default?" with a link to Aesop's "The Fox and the Grapes". Neither shows up in secondary summaries.

Derived/interpretive (author's): the "nobody picked the wrong tool" reflection and the claim that 1.26 optimizations were "workarounds around a linear list". Deliberately not claimed: the year iptables became the default mode, or an IPVS removal release (KEP-5495 plans removal but no shipped release confirmed). kubernetes.io was not reachable from this session; blog text read from the kubernetes/website source repo. Benchmark charts (SVGs) not inspected; only numbers stated in the text are used.

## LinkedIn Post

Kubernetes' own design doc for kube-proxy says it plainly: iptables "is the bottleneck in kube-proxy performance, and it always will be until we stop using it."

That's the default Service proxy, judged by the people who maintain it.

It wasn't a bad call. iptables was in every kernel, every ops team knew it, and for a few hundred Services it was plenty.

The cost is in the shape of the ruleset. kube-proxy writes one rule per Service IP and port into the KUBE-SERVICES chain. Every new connection walks that list until it matches. First-packet latency is O(n) in Services, and how bad it is for you depends on where your Service sits in the chain.

Updates were worse. iptables has no incremental API. To add one rule you take a lock, download the whole ruleset from the kernel, edit it, and upload the whole thing back. Kubernetes 1.26 trimmed what gets sent to iptables-restore and cut p50 sync time in the 5,000-node test from about 27s to 13s. Even so, the big iptables scale tests still run with a 10-second minSyncPeriod so kube-proxy doesn't spend all its time rewriting rules.

IPVS was supposed to fix this in 2017. It never became the default. It still needed iptables for part of the Service semantics. Every Service IP had to be assigned to a kube-ipvs0 dummy device. And its smarter load-balancing schedulers turned out to be mostly useless, because each node's kube-proxy balances alone and can't share state with the others. When the KEP asks whether IPVS was ever meant to be the default, the link goes to Aesop's "The Fox and the Grapes."

What finally worked was nftables, GA in 1.33. One rule and one verdict map keyed on IP . protocol . port, a roughly O(1) lookup. In a 30,000-Service benchmark, nftables' p99 beat iptables' p01. Updates send only what changed, each component gets its own table, and there's no global lock.

IPVS mode is deprecated as of 1.35. iptables is still the default, for compatibility.

Nobody picked the wrong tool. They picked a firewall API at a time when a few hundred Services felt big, then spent years tuning a linear list. And the old default still works fine for most clusters, which is exactly why it's so hard to retire.

#Kubernetes #Linux #Networking #SystemDesign

## Twitter Version

1/ Kubernetes' own KEP: iptables "is the bottleneck in kube-proxy performance, and it always will be until we stop using it." It's still the default.

2/ Why: one rule per Service IP:port in KUBE-SERVICES. Every new connection walks the list. O(n), and your latency depends on where your Service landed in the chain.

3/ Updates: no incremental API. Lock, download the whole ruleset, edit, upload it all back. Big iptables scale tests still run minSyncPeriod 10s.

4/ IPVS (2017) was the fix that never got promoted. Still needed iptables, every Service IP on kube-ipvs0, and its schedulers couldn't share state across nodes. The KEP links "The Fox and the Grapes."

5/ nftables (GA 1.33): one rule, one verdict map, ~O(1). At 30,000 Services its p99 beat iptables' p01. IPVS deprecated in 1.35.

6/ Not a mistake. A firewall API that fit small clusters, and a default that works well enough to be hard to kill.
