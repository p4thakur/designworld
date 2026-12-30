---
date: 2026-12-30
company: Node.js (http server keepAliveTimeout vs headersTimeout, behind AWS ALB)
topic: AWS ALB holds idle target connections 60 s by default and recommends the app's idle timeout be larger; Node's server.keepAliveTimeout defaults to 5 s, so teams set 65 s. Node 10.14.0 (2018-11-27, CVE-2018-12122) added server.headersTimeout = 40 s, but parsingHeadersStart was only set at connection start and zeroed after headers, so later keep-alive requests had no limit. 10.15.2 (2019-02-28, CVE-2019-5737) added resetHeadersTimeoutOnReqEnd, restarting the clock when each request ends, so idle keep-alive time counted toward headersTimeout. The check runs in onParserExecute when data arrives ("destroyed on the next received chunk"), and only if headers are still incomplete after that read, so only requests split across reads die. Issue #27363 (2019-04-23, 10.15.2/10.15.3 behind ALB): workaround headersTimeout > keepAliveTimeout; real fix #32329 "fix incorrect headersTimeout measurement" in 12.19.0 (2020-10-06). Node 19.0.0 (2022-10-18, #43522) made the global agent keepAlive: true, timeout 5000, honoring the server's Keep-Alive timeout hint with no margin; 22.9.0 / 20.18.0 (#54863) added 1 s buffers on both sides (server waits keepAliveTimeout + 1 s, client uses hint - 1 s); 22.19.0/22.20.0 made them configurable (keepAliveTimeoutBuffer, agentKeepAliveTimeoutBuffer).
category: availability
post_type: narrative
opening_style: specific_number_doesnt_add_up
slug: nodejs-headers-timeout-keepalive-alb-502
---

## Sources

- Node.js `lib/_http_server.js` at [v10.15.1](https://raw.githubusercontent.com/nodejs/node/v10.15.1/lib/_http_server.js). Primary. `keepAliveTimeout = 5000`, `headersTimeout = 40 * 1000`; `parser.parsingHeadersStart = nowDate()` only in the connection listener; `parserOnIncoming` sets it to 0 ("Set to zero to communicate that we have finished parsing"); `onParserExecute` destroys the socket if `start !== 0 && nowDate() - start > server.headersTimeout`.
- Node.js `lib/_http_server.js` at [v10.15.3](https://raw.githubusercontent.com/nodejs/node/v10.15.3/lib/_http_server.js). Primary. `req.on('end', resetHeadersTimeoutOnReqEnd)` when `keepAliveTimeout > 0`; `resetHeadersTimeoutOnReqEnd` sets `parser.parsingHeadersStart = nowDate()`.
- Node.js [CHANGELOG_V10.md](https://raw.githubusercontent.com/nodejs/node/v10.x/doc/changelogs/CHANGELOG_V10.md). Primary. 10.14.0 (2018-11-27): "A timeout of 40 seconds now applies to servers receiving HTTP headers ... the socket is destroyed on the next received chunk." (CVE-2018-12122). 10.15.2 (2019-02-28): "consistently applying the receive timeout set by `server.headersTimeout` to connections in keep-alive mode" (CVE-2019-5737).
- [nodejs/node#27363](https://github.com/nodejs/node/issues/27363) "Regression issue with keep alive connections" (2019-04-23). Primary. Behind AWS ALB; 10.15.0/10.15.1 fine, 10.15.2/10.15.3 return 502; "With version 10.15.3 setting `server.keepAliveTimeout = X` does not work anymore."; maintainer: "`headersTimeout` should be longer than `keepAliveTimeout`"; later comment: v12.19.0 contains the fix (#32329).
- Node.js [CHANGELOG_V12.md](https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V12.md). Primary. 12.19.0 (2020-10-06): "http: fix incorrect headersTimeout measurement" [#32329](https://github.com/nodejs/node/pull/32329).
- Node.js [CHANGELOG_V19.md](https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V19.md). Primary. 19.0.0 (2022-10-18): "Node.js sets `keepAlive` to true by default ... The default waiting window is 5 seconds." (#43522). `lib/_http_agent.js` at [v19.x](https://raw.githubusercontent.com/nodejs/node/v19.x/lib/_http_agent.js): `globalAgent: new Agent({ keepAlive: true, scheduling: 'lifo', timeout: 5000 })`, server hint `timeout=(\d+)` × 1000 used if smaller, no margin.
- Node.js `lib/_http_agent.js` / `lib/_http_server.js` at v22.8.0 vs [v22.9.0](https://raw.githubusercontent.com/nodejs/node/v22.9.0/lib/_http_agent.js) and v20.17.0 vs v20.18.0. Primary. `HTTP_AGENT_KEEP_ALIVE_TIMEOUT_BUFFER = 1000` (hint − 1 s) and `HTTP_SERVER_KEEP_ALIVE_TIMEOUT_BUFFER = 1000` (`socket.setTimeout(server.keepAliveTimeout + 1000)`) first appear in 22.9.0 / 20.18.0: "http: reduce likelihood of race conditions on keep-alive timeout" [#54863](https://github.com/nodejs/node/pull/54863). Configurable since 22.19.0 (`server.keepAliveTimeoutBuffer`, #59243) and 22.20.0 / 24.7.0 (`agentKeepAliveTimeoutBuffer`, #59315). `lib/_http_outgoing.js` ([v24.x](https://raw.githubusercontent.com/nodejs/node/v24.x/lib/_http_outgoing.js)) writes `Keep-Alive: timeout=${MathFloor(timeout / 1000)}`.
- AWS, [Edit attributes for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html). Primary (read via search excerpt; docs host not reachable from this session). Default idle timeout 60 seconds; "We recommend that you configure the idle timeout of your application to be larger than the idle timeout configured for the load balancer."

**Key primary-source detail:** the 10.15.2 check is not a timer. It runs in `onParserExecute` after a read, and parserOnIncoming zeroes the clock if the headers completed in that read. So an expired clock only kills requests whose headers arrive across more than one read, which is why the 502s looked random.

**Reproduction (this session):** scaled-down ALB scenario, server `headersTimeout = 4000`, `keepAliveTimeout = 6500`, raw TCP client sends request 1, idles, sends request 2 on the same socket.
- Node v10.15.3, idle 3 s, either write mode: 200 / 200.
- Node v10.15.3, idle 5 s, request 2 in one write: 200 / 200.
- Node v10.15.3, idle 5 s, request 2 split into two writes 10 ms apart: socket closed after 1 response, client EPIPE, no response to request 2.
- Node v22.24.0, idle 5 s, split: 200 / 200; response carries `Keep-Alive: timeout=6` (floor of 6.5 s).

Derived/interpretive (author's): "the 502s came back" generalizes the #27363 reporter's experience. Whether ALB requests arrive in one read depends on size and segmentation; not tested against a real ALB. The client-side ECONNRESET race from Node 19 to 22.9.0 is inferred from the agent code (client 5 s, server 5 s, no margin) and #54863's title; not reproduced here.

## LinkedIn Post

Teams set keepAliveTimeout to 65 seconds, exactly as AWS recommends. Node.js kept killing the connections at 40.

The setup is the most common one there is: Node behind an AWS Application Load Balancer. The ALB holds idle connections to targets for 60 seconds by default. Node's server.keepAliveTimeout defaulted to 5. So Node closed an idle socket, the ALB sent the next request into it, and the user got a 502. AWS's docs give the fix: make the app's idle timeout longer than the load balancer's. 65 seconds, done.

Then in February 2019, Node 10.15.2 shipped a security fix and the 502s came back.

The fix was for CVE-2019-5737, a Slowloris variant. 10.14.0 had added server.headersTimeout: 40 seconds to receive a request's headers. But the clock started only when the connection opened, so the second request on a keep-alive connection had no limit at all.

10.15.2 closed the hole by restarting the headers clock every time a request ended. That clock now ran through idle time. A socket that sat quiet for 45 seconds had already "spent" 45 seconds receiving headers before the next request's first byte showed up.

And the check wasn't a timer. It ran when data arrived. Per the changelog, the socket "is destroyed on the next received chunk." The ALB's request reached Node, and Node hung up on it. 502.

The part that made it look random: if the request landed in one read, its headers were parsed and the clock zeroed before the check ran. Only requests split across reads died. A scaled-down repro on 10.15.3 (headersTimeout 4s, keepAliveTimeout 6.5s, 5s idle): request in two writes, socket closed with no response. Same request in one write: 200. Node 22: 200 both ways.

The workaround from issue #27363 became folklore: headersTimeout must be longer than keepAliveTimeout. The real fix, "fix incorrect headersTimeout measurement," landed in 12.19.0 in October 2020.

Then the race moved to the client. Node 19 turned keep-alive on in the global agent by default, with a 5-second idle timeout, matching the server's 5. Two sides holding the same socket for the same 5 seconds, and whoever reuses it at the instant the other closes it gets ECONNRESET.

Since 22.9.0 (and 20.18.0), both sides flinch. The server advertises "Keep-Alive: timeout=5" but waits 6. The client hears 5 and gives up at 4. A two-second margin built from two separate one-second buffers.

No one was wrong. The Slowloris fix was right. The ALB advice was right. Two timeouts measured the same idle second, and the one nobody was tuning won.

#NodeJS #AWS #DistributedSystems #SRE

## Twitter Version

1/ AWS says: set your app's keep-alive timeout above the ALB's 60s. Node teams set keepAliveTimeout = 65s. In Feb 2019 the 502s came back anyway, at 40 seconds.

2/ Node 10.15.2 fixed a Slowloris hole (CVE-2019-5737) by restarting the 40s headersTimeout clock when each request ended. So idle keep-alive time counted as "time spent receiving headers."

3/ The check wasn't a timer. It ran when the next request's bytes arrived, and then destroyed the socket. The ALB delivered the request; Node hung up on it.

4/ Only if the headers came in more than one read. One read: parsed, clock zeroed, served. That's why it looked random. Repro on 10.15.3: split request after idle = dead socket. Single write = 200.

5/ Folklore fix: headersTimeout > keepAliveTimeout. Real fix: 12.19.0, Oct 2020.

6/ Then Node 19 made clients keep-alive by default, 5s vs the server's 5s. Today the server says 5, waits 6; the client hears 5, leaves at 4. Two timeouts, one idle second, and the one nobody tuned won.
