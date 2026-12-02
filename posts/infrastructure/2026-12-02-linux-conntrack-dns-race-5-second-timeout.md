---
date: 2026-12-02
company: Linux netfilter conntrack / glibc resolver / Kubernetes (Weaveworks, Martynas Pumputis; Florian Westphal)
topic: Kubernetes pods saw DNS lookups take exactly 5s (or 10s, 15s...). glibc's resolver sends the A and AAAA queries in parallel from the same UDP socket (send_dg, default unless single-request is set), so both packets carry an identical 5-tuple. Netfilter creates a conntrack entry per packet but only inserts it into the hash table at "confirm" time, at the end of the hook path. Two in-flight packets for one flow therefore create two unconfirmed entries; the second to confirm loses, is dropped, and bumps the insert_failed counter. The resolver waits RES_TIMEOUT = 5 seconds and retries. Three variants: plain clash (already tolerated for UDP without NAT), SNAT clash (second packet handed a different source port), DNAT clash (each query load-balanced to a different CoreDNS replica). Fixes: ed07d9a021df (v4.19, merge clashing entries with matching tuples), 4e35c1cb9460 (v5.0, skip NAT clash resolution for same-origin entries), 6a757c07e51f (Westphal, 2020, insert clashing entry reply-direction-only with IPS_NAT_CLASH and a fixed 1-second timeout). Workarounds: resolv.conf single-request-reopen, NodeLocal DNSCache (skip DNAT and conntrack).
category: infrastructure
post_type: narrative
opening_style: mid_scene
slug: linux-conntrack-dns-race-5-second-timeout
---

## Sources

- Kubernetes issue [#56903 "DNS intermittent delays of 5s"](https://github.com/kubernetes/kubernetes/issues/56903), opened 2017-12-06. Primary.
  - Opener: "DNS lookup is sometimes taking 5 seconds", external and in-cluster names alike, Kubernetes 1.6/1.7 on AWS/kops.
  - GKE 1.8.4 user: "DNS latency varies between 10 and 40s in multiples of 5s."
  - Tim Hockin (Jan 2018): "5s is pretty much ALWAYS indicating a DNS timeout, meaning some packet got dropped somewhere."
  - Thread links kernel commit ed07d9a021df as "first included in v4.19-rc1"; later comments say fully fixed in 5.0. Workarounds discussed: `dnsPolicy: Default`, lower `ndots`, NodeLocal DNSCache. In March 2026 a maintainer noted the issue "covers the symptom but not a specific cause."
- glibc [resolv/res_send.c](https://github.com/bminor/glibc/blob/master/resolv/res_send.c), `send_dg`: "Queries are sent in parallel (default) or serially (RES_SINGLKUP or RES_SNGLKUPREOP)." Both queries go out on one socket per nameserver (`EXT(statp).nssocks[ns]`), via sendmmsg when available. With `single_request_reopen` the socket is closed and reopened between queries. Timeout: `int seconds = (statp->retrans << ns);`. Primary.
- glibc [resolv/resolv.h](https://github.com/bminor/glibc/blob/master/resolv/resolv.h): `#define RES_TIMEOUT 5 /* min. seconds between retries */`, `#define RES_DFLRETRY 2`, `RES_SNGLKUPREOP ... open new socket for each request`. Primary.
- Linux [net/netfilter/nf_conntrack_core.c](https://github.com/torvalds/linux/blob/master/net/netfilter/nf_conntrack_core.c): "IPS_CONFIRMED unset means 'ct not (yet) in hash', conntrack lookups skip entries that lack this bit"; `NF_CT_STAT_INC(net, insert_failed)` on the clash-drop path; in `nf_ct_resolve_clash_harder` the loser entry gets `nfct_time_stamp + HZ` ("1 second timeout") and `IPS_FIXED_TIMEOUT | IPS_NAT_CLASH`. Primary.
- Commit [ed07d9a021df](https://github.com/torvalds/linux/commit/ed07d9a021df6da53456663a76999189badc432a) "netfilter: nf_conntrack: resolve clash for matching conntracks" (Martynas Pumputis). Re-enables clash resolution for NAT (disabled by 590b52e10d41) when both entries have identical original and reply tuples; clashes happen for UDP "when two threads write to the same socket". Primary.
- Commit [4e35c1cb9460](https://github.com/torvalds/linux/commit/4e35c1cb9460240e983a01745b5f29fe3a4d8e39) "netfilter: nf_nat: skip nat clash resolution for same-origin entries" (Martynas Pumputis, martynas@weave.works; simplified by Florian Westphal). Two concurrent packets from one socket can be given different reply tuples; the second gets a new source port and is dropped. Primary. Version 5.0 per the Kubernetes thread and Ubuntu SRU bug 1836816 (search excerpt; launchpad.net not reachable from this session).
- Commit [6a757c07e51f](https://github.com/torvalds/linux/commit/6a757c07e51f80ac34325fcd558490d2d1439e1b) "netfilter: conntrack: allow insertion of clashing entries" (Florian Westphal, 2020). Problem: A and AAAA sent back-to-back, NAT sends each to a different DNAT backend, second is dropped. Fix: insert the clashing entry reply-direction only, tagged IPS_NAT_CLASH, "fixed 1 second timeout", never ASSURED. Primary. Release: 5.6 cycle per search excerpts tying the series to v5.6-rc3; not confirmed from git tags in this session.
- Kubernetes docs, [NodeLocal DNSCache](https://github.com/kubernetes/website/blob/main/content/en/docs/tasks/administer-cluster/nodelocaldns.md): "Skipping iptables DNAT and connection tracking will help reduce conntrack races" and "avoid UDP DNS entries filling up conntrack table." Primary.
- Weaveworks blog "Racy conntrack and DNS lookup timeouts" (Martynas Pumputis, 2018) is the original write-up, but weave.works is offline and was not reachable from this session (archive mirrors blocked). The post relies on the commits and source above, not on that blog.

**Key primary-source detail:** the "5" in "5-second DNS delay" is not a network constant or a Kubernetes setting. It is `RES_TIMEOUT 5` in glibc's resolv.h, the minimum wait before a retry. The kernel dropped one packet silently, so the resolver sat out its full default timeout. Second detail: a conntrack entry is invisible to lookups until it is confirmed (IPS_CONFIRMED) at the end of the hook path, which is exactly the window in which two packets from the same socket can each build their own entry.

Derived/interpretive (the author's reading, not stated verbatim by a source): the "three races" framing, the "no one was wrong" ending, and the claim that each layer behaved reasonably in isolation are the author's synthesis. The DNAT variant's link to multiple CoreDNS/kube-dns replicas behind a Service IP follows from the 6a757c07 description of different DNAT backends.

---

## LinkedIn Post

The DNS lookup took 5.0 seconds. Not 4.8, not 5.3. Exactly five. The next lookup was fine. Then one took 10.

That was Kubernetes issue #56903, opened in December 2017. It sat at the intersection of three pieces of software, and each one was doing something sensible.

Piece one: glibc. When an app resolves a name, glibc sends the A and AAAA queries in parallel, from the same UDP socket. Same source port, same destination. Two packets, one 5-tuple, microseconds apart. Good for latency.

Piece two: netfilter conntrack. Every packet gets a tracking entry, but that entry isn't visible in the hash table until it's "confirmed" at the end of the hook path. Before that, it's invisible to lookups. So two packets in flight for the same flow each build their own entry. At confirm time, the second one collides with the first.

Piece three: Kubernetes. The DNS server lives behind a Service IP, which is iptables DNAT. That collision path was where packets died. Sometimes SNAT had picked a different source port for the second packet. Sometimes DNAT had sent the A query to one CoreDNS replica and AAAA to another. The kernel couldn't reconcile two entries that disagreed, so it dropped the loser and incremented a counter called insert_failed. No ICMP, no log line.

And the 5? That's glibc's RES_TIMEOUT. The resolver waited its full default timeout for a reply that was never coming, then retried. Lose twice, 10 seconds.

Martynas Pumputis at Weaveworks traced it and sent two kernel patches. Linux 4.19 learned to merge clashing entries when their tuples matched exactly. Linux 5.0 stopped re-NATing the second packet from the same origin. The DNAT case was nastier, since two replicas were both legitimate answers. Florian Westphal's 2020 fix let the clashing entry exist anyway, in the reply direction only, with a hard 1-second timeout.

Meanwhile clusters lived on workarounds. single-request-reopen in resolv.conf, so glibc used a fresh socket per query. NodeLocal DNSCache, so pod DNS skipped DNAT and conntrack entirely.

No one was wrong. Parallel queries are a good idea. Lazy confirmation is a good idea. Load-balanced DNS is a good idea. Together, they built an intermittent drop whose only fingerprint was a number nobody read as a clue.

#Kubernetes #Linux #Networking #SRE

---

## Twitter Version

Kubernetes pods, 2017: DNS lookups taking exactly 5 seconds. Sometimes 10. Mostly fine.

glibc sends A and AAAA in parallel from the same UDP socket. Same 5-tuple, microseconds apart.

Conntrack only inserts an entry into its table when the packet is "confirmed." Two in-flight packets build two entries. The second loses. Dropped. insert_failed++.

Worse with NAT: different SNAT port, or A and AAAA DNAT'd to different CoreDNS replicas.

The 5? glibc's RES_TIMEOUT. The resolver just waited out a packet that no longer existed.

Fixed across Linux 4.19, 5.0 and a 2020 patch. Each layer was reasonable on its own.
