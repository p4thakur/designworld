---
date: 2027-01-01
company: Linux kernel (tcp_tw_recycle removal and the nine-year per-host TCP timestamp offset compromise)
topic: tcp_tw_recycle shortened TIME-WAIT to 3.5x RTO (tcp_minisocks.c `rto = (icsk_rto << 2) - (icsk_rto >> 1)`) and, to stay safe, remembered each peer IP's last TCP timestamp for TCP_PAWS_MSL = 60 s, dropping SYNs whose timestamp was more than TCP_PAWS_WINDOW = 1 behind (tcp_peer_is_proven, counter PAWSPassiveRejected). Broken behind NAT. Linux 4.10 (2017-02-19) randomized TS offsets per 4-tuple (95a22caee396, Florian Westphal, 2016-12-01) for privacy. 4396e46187ca (Soheil Hassas Yeganeh, 2017-03-15) removed tcp_tw_recycle in 4.12 (2017-07-02): "broken for all types of connections". Nine days later 28ee1b746f49 (Westphal, 2017-03-24, in 4.11, 2017-04-30) downgraded to per-host (saddr, daddr) offsets: "too many devices (not under our control) use tcp_tw_recycle=1". 165573e41f2f (Eric Dumazet, 2026-03-02, v7.0-rc3, 7.0 released 2026-04-12) reverted it after Zhouyan Deng reported an off-path source-port leak via a SYN cookie side channel: "tcp_tw_recycle went away in 2017." Backported to stable 6.18.17+, and present in 6.12.120, 6.6.165, 6.1.195 tags. Replay on 6.18.44: three SYNs 50 ms apart from 127.0.0.1 to 127.0.0.1:9000 carried TSvals 2830075486, 2810322862, 4279163423; the 4.11 check drops the second (s32 delta 19,752,624 > 1).
category: infrastructure
post_type: confessional
opening_style: cold_fact
slug: linux-tcp-tw-recycle-ghost-per-host-timestamp-offsets
---

## Sources

- Linux commit [95a22caee396](https://github.com/torvalds/linux/commit/95a22caee396cef0bb2ca8fafdd82966a49367bb) "tcp: randomize tcp timestamp offsets for each connection" (Florian Westphal, 2016-12-01). Primary. "jiffies based timestamps allow for easy inference of number of devices behind NAT translators and also makes tracking of hosts simpler." Code at [v4.10 net/core/secure_seq.c](https://raw.githubusercontent.com/torvalds/linux/v4.10/net/core/secure_seq.c): `*tsoff = ... hash[1]` from an MD5 over saddr, daddr, sport, dport.
- Linux commit [4396e46187ca](https://github.com/torvalds/linux/commit/4396e46187ca5070219b81773c4e65088dac50cc) "tcp: remove tcp_tw_recycle" (Soheil Hassas Yeganeh, 2017-03-15; signed off by Eric Dumazet, Neal Cardwell, Yuchung Cheng). Primary. "already broken for connections behind NAT, since the per-destination timestamp is not monotonically increasing"; after randomization "broken for all types of connections". Also removes the PAWSPassive SNMP counter. `tcp_tw_recycle` is in [v4.11 ip-sysctl.txt](https://raw.githubusercontent.com/torvalds/linux/v4.11/Documentation/networking/ip-sysctl.txt) and absent from v4.12.
- Linux commit [28ee1b746f49](https://github.com/torvalds/linux/commit/28ee1b746f493b7c62347d714f58fbf4f70df4f0) "secure_seq: downgrade to per-host timestamp offsets" (Westphal, 2017-03-24). Primary. "Unfortunately too many devices (not under our control) use tcp_tw_recycle=1, which depends on timestamps being identical of the same saddr. Although tcp_tw_recycle got removed in net-next we can't make such end hosts disappear". Code at [v4.11](https://raw.githubusercontent.com/torvalds/linux/v4.11/net/core/secure_seq.c): `secure_tcp_ts_off(saddr, daddr)` = `siphash_2u32(saddr, daddr, &ts_secret)`.
- Linux commit [165573e41f2f](https://github.com/torvalds/linux/commit/165573e41f2f66ef98940cf65f838b2cb575d9d1) "tcp: secure_seq: add back ports to TS offset" (Eric Dumazet, 2026-03-02). Primary. "This reverts 28ee1b746f49 ... tcp_tw_recycle went away in 2017. Zhouyan Deng reported off-path TCP source port leakage via SYN cookie side-channel that can be fixed in multiple ways. One of them is to bring back TCP ports in TS offset randomization." First tag v7.0-rc3; [v7.0 secure_seq.c](https://raw.githubusercontent.com/torvalds/linux/v7.0/net/core/secure_seq.c) derives seq and ts_off from one `siphash_3u32(saddr, daddr, ports)`.
- tw_recycle mechanics, [v4.11 tcp_minisocks.c](https://raw.githubusercontent.com/torvalds/linux/v4.11/net/ipv4/tcp_minisocks.c) (`recycle_ok` → `tw->tw_timeout = rto`, rto = 3.5x icsk_rto, otherwise TCP_TIMEWAIT_LEN), [tcp_input.c](https://raw.githubusercontent.com/torvalds/linux/v4.11/net/ipv4/tcp_input.c) (`sysctl_tw_recycle` → `tcp_peer_is_proven(..., true, ...)` → `LINUX_MIB_PAWSPASSIVEREJECTED`, drop), [tcp_metrics.c](https://raw.githubusercontent.com/torvalds/linux/v4.11/net/ipv4/tcp_metrics.c) (reject if `get_seconds() - tcpm_ts_stamp < TCP_PAWS_MSL && (s32)(tcpm_ts - req->ts_recent) > TCP_PAWS_WINDOW`), [tcp.h](https://raw.githubusercontent.com/torvalds/linux/v4.11/include/net/tcp.h) (TCP_PAWS_MSL 60, TCP_PAWS_WINDOW 1).
- Stable backports, checked in the [gregkh/linux](https://github.com/gregkh/linux) mirror's net/core/secure_seq.c: per-host in v6.18.16, per-connection from v6.18.17 (v6.18.44 too); per-connection in v6.12.120, v6.6.165, v6.1.195 (per-host still in v6.12.80); per-host still in v5.15.225 and v5.10.260 (newest tags checked, not necessarily newest released).
- Release dates from tag commits: v4.10 2017-02-19, v4.11 2017-04-30, v4.12 2017-07-02, v7.0 2026-04-12.

**Key primary-source detail:** the removal didn't end tw_recycle's influence. Nine days after the removal patch, the kernel weakened its own privacy fix to per-host offsets because other people's machines still had `tcp_tw_recycle=1`, and only a 2026 side-channel report brought the ports back ("tcp_tw_recycle went away in 2017").

**Replay (this session):** kernel 6.18.44 (Firecracker build; its stable base has 165573e41f2f). Python AF_PACKET capture on `lo` of pure SYNs, three connects to 127.0.0.1:9000, 50 ms apart: TSval 2830075486, 2810322862, 4279163423 (further connections to 127.0.0.2/127.0.0.3 equally scattered: 2764533323, 3341832904, 4134341922, 3561734955, 2163292216, 1173963810). Applying the v4.11 `tcp_peer_is_proven` predicate with the first SYN remembered: second SYN `(s32)(2830075486 - 2810322862) = 19,752,624 > 1` → drop; third `= -1,449,087,937` → accept. This is a replay of the old predicate on today's timestamps, not a run of a 4.11 kernel (the knob no longer exists). Script: capture + `s32` check as described.

Derived/interpretive (author's): "connections that just hung" describes the SYN drop with no RST (the code path is `drop_and_release`); the NAT two-laptop example is illustrative. Zhouyan Deng's report itself was not readable from this session (lore.kernel.org blocked); its description comes from the commit message only.

## LinkedIn Post

In March 2017, Linux deleted tcp_tw_recycle. Its ghost kept shaping Linux TCP timestamps for the next nine years.

The knob made sense in its day. Close lots of short connections and TIME-WAIT sockets pile up, each held for 60 seconds. With tw_recycle on, Linux cut that wait to 3.5x the RTO. To stay safe, it remembered the last timestamp seen from each peer IP for 60 seconds and dropped any new SYN from that IP carrying an older one.

That assumes one IP means one clock. Behind NAT, it doesn't. Two laptops behind one office router have unrelated timestamp clocks, so the server silently dropped SYNs from whichever was "behind." No RST, no log line. Connections that just hung.

Then Linux 4.10 (February 2017) made the assumption false everywhere. Florian Westphal randomized the timestamp offset per connection, because raw jiffies let anyone count devices behind a NAT. Now even one machine's SYNs arrived with random timestamps. The commit deleting tw_recycle says it plainly: broken "for all types of connections."

Here's the part that's easy to miss. Deleting a knob from new kernels doesn't delete it from servers already running old ones. Nine days after the removal patch, Westphal sent "secure_seq: downgrade to per-host timestamp offsets": "Unfortunately too many devices (not under our control) use tcp_tw_recycle=1." Linux 4.11 hashed only the two addresses. Every connection from your machine to a given server shared one offset again, so strangers' misconfigured boxes kept working.

That compromise lasted until March 2026. A researcher reported an off-path source-port leak through a SYN cookie side channel. One fix: put the ports back into the offset. Eric Dumazet's revert opens with "tcp_tw_recycle went away in 2017." It shipped in 7.0 and was backported to stable.

I replayed the old check on a 6.18.44 kernel that has the backport. Three connections to one local server, 50 ms apart. SYN timestamps: 2830075486, 2810322862, 4279163423. Feed the first two into the 4.11 tw_recycle check and the second SYN is dropped. It looks 19.7 million ticks in the past.

No one was careless. tw_recycle was written when one IP meant one clock. The privacy fix was right. The downgrade was a kindness to servers nobody at kernel.org could patch.

A sysctl dies when its code is deleted. It's gone when the last machine that set it is.

#Linux #TCP #Networking #SRE

## Twitter Version

1/ Linux deleted tcp_tw_recycle in 2017. It kept shaping Linux TCP timestamps until March 2026.

2/ The knob cut TIME-WAIT from 60s to 3.5x RTO. To stay safe it remembered each peer IP's last TCP timestamp for 60s and silently dropped SYNs with an older one. One IP = one clock. NAT says otherwise.

3/ Linux 4.10 randomized timestamp offsets per connection (privacy: jiffies let you count devices behind a NAT). Now every host looked like a NAT. The removal commit: broken "for all types of connections."

4/ Nine days later: "downgrade to per-host timestamp offsets." Why? "too many devices (not under our control) use tcp_tw_recycle=1." Old servers don't upgrade because you deleted a sysctl.

5/ March 2026: a SYN cookie side channel leaked source ports. Fix: ports back in the offset. Commit opens with "tcp_tw_recycle went away in 2017." Shipped in 7.0, backported to stable.

6/ Replay on 6.18.44: three SYNs 50ms apart, TSvals 2830075486 → 2810322862 → 4279163423. The old check drops #2. A sysctl is gone when the last machine that set it is.
