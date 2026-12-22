---
date: 2026-12-22
company: Go x/net/http2 and gRPC (ping-strike enforcement)
topic: x/net v0.31.0 fixed hung HTTP/2 connections (#59690) by bundling a PING with the RST_STREAM of each cancelled request and holding the concurrency slot until the ACK. gRPC servers count PINGs as possible abuse (gRFC A8, 5 min / 2 h windows, 2 strikes) and reset the count only when they SEND HEADERS or DATA, so a slow server receiving cancels sent GOAWAY ENHANCE_YOUR_CALM "too_many_pings" and closed the shared connection (#70575). v0.32.0 allows one such PING per HEADERS/DATA received; v0.48.0 (#76296) skips it when any stream frame has arrived since the request was sent. Reproduced locally, 4th sequential timeout kills the connection on v0.31.0.
category: microservices
post_type: narrative
opening_style: number_that_doesnt_add_up
slug: go-http2-ping-on-cancel-grpc-too-many-pings
---

## Sources

- golang/go #59690, [issue](https://github.com/golang/go/issues/59690). Primary. Opened Apr 18, 2023 (Go 1.20.3). Packets dropped, "Subsequent requests all attempt to use the dead connection and so time out"; the kernel retransmits until `tcp_retries2` is reached "about 17mins later".
- golang/net commit f35fec9, [commit](https://github.com/golang/net/commit/f35fec92ec9213ee211cf45f451a5970386f7978). Primary. "http2: detect hung client connections by confirming stream resets". Cancelled requests keep counting against the concurrency limit until the server answers a PING sent along with the RST_STREAM.
- golang/go #70575, [issue](https://github.com/golang/go/issues/70575). Primary. Opened Nov 26, 2024: x/net v0.31.0 in a service mesh sidecar (traefik as a library) in front of a gRPC Java server, "server sent GOAWAY and closed the connection; LastStreamID=561, ErrCode=ENHANCE_YOUR_CALM". Downgrading to 0.30 fixed it. Damien Neil (neild): "Two _hours_ is certainly...a choice."; rolling back rejected because "that change fixes real problems"; on gRPC's reset rule: "This is, in my opinion, backwards: It should reset the count when it _receives_ a HEADERS/DATA frame." Fixed Dec 2, 2024, "at most one PING sent per HEADERS/DATA frame received".
- golang/go #76296, [issue](https://github.com/golang/go/issues/76296). Primary. Opened Nov 13, 2025: "I have a report of Google GFEs sending an ENHANCE_YOUR_CALM error to Go clients when many requests are reset." Fix committed Nov 24, 2025, [commit bff14c5](https://github.com/golang/net/commit/bff14c52567061031b9761881907c39e24792736): no PING if any stream-related frame has arrived since the request was sent.
- x/net `http2/transport.go` at [v0.31.0](https://raw.githubusercontent.com/golang/net/v0.31.0/http2/transport.go), [v0.32.0](https://raw.githubusercontent.com/golang/net/v0.32.0/http2/transport.go), [v0.47.0](https://raw.githubusercontent.com/golang/net/v0.47.0/http2/transport.go), [v0.48.0](https://raw.githubusercontent.com/golang/net/v0.48.0/http2/transport.go). Primary. `pendingResets` in v0.31.0; `rstStreamPingsBlocked` ("works around an unfortunate gRPC behavior") in v0.32.0; `readBeforeStreamID` absent in v0.47.0, present in v0.48.0.
- gRFC A8, [client-side keepalive](https://github.com/grpc/proposal/blob/master/A8-client-side-keepalive.md). Primary. "if you have 1 million phones sending a PING every 10 seconds, that is 100 thousand QPS for no work." `MAX_PING_STRIKES = 2`; 5 minute default, 2 hours with no active streams; strikes reset when HEADERS or DATA is *sent*. "Immediately closing the connection fails any in-progress RPCs which increases the chance of the client author detecting the misconfiguration."
- grpc-go [`http2_server.go`](https://raw.githubusercontent.com/grpc/grpc-go/master/internal/transport/http2_server.go) `handlePing`, `maxPingStrikes = 2`, and grpc-java [`KeepAliveEnforcer.java`](https://raw.githubusercontent.com/grpc/grpc-java/master/core/src/main/java/io/grpc/internal/KeepAliveEnforcer.java), `MAX_PING_STRIKES = 2`, 2 h implicit permit time. Primary.

**Local reproduction (this session):** x/net `http2.Transport` client against a grpc-go v1.68.0 server with default settings, on loopback. The handler never responds. One long call stays open while others time out after 50 ms, one after another.

| x/net | Result |
|---|---|
| v0.30.0 | 10 cancels, 1 connection, long call alive |
| v0.31.0 | Connection closed on the 4th cancel. Long call fails with `GOAWAY ... LastStreamID=9, ErrCode=ENHANCE_YOUR_CALM, debug="too_many_pings"` |
| v0.32.0 | 10 cancels, 1 connection, long call alive |
| v0.48.0 | 10 cancels, 1 connection, long call alive |

LastStreamID=9 is stream 1 (the long call) plus the four cancels on streams 3, 5, 7 and 9. The long call's error surfaces shortly after the GOAWAY, not at the same instant.

**Key primary-source detail:** the strike counter resets on what the server *sends*, so a server too slow to respond is the one that never clears it. A8 also says closing the connection abruptly is deliberate, so that the client's author notices.

Derived/interpretive (author's): the "fourth" count is specific to grpc-go and sequential cancels; grpc-java counts slightly differently and was read, not run. The affected client is Go's x/net HTTP/2 transport (proxies, sidecars, net/http-style clients); grpc-go's own client uses a separate transport. "Both sides were defending themselves" is the author's framing.

## LinkedIn Post

Four requests timed out. The fifth was healthy, and it died with them.

All five shared one HTTP/2 connection from a Go client to a gRPC server. The server closed it with an error code that is really called ENHANCE_YOUR_CALM.

The story starts with a different bug. In April 2023, someone reported that when a network path died silently, Go's HTTP/2 client kept sending new requests into the dead connection. Each one timed out, freed its slot, and made room for the next. The kernel could take about 17 minutes to give up.

The fix, in x/net v0.31.0, was sensible. When a request is cancelled, send a PING along with the reset, and keep its slot occupied until the server answers. A dead connection fills up and stops getting traffic.

Then a team running a service mesh upgraded, and their sidecar started losing connections to a gRPC Java server that was alive.

gRPC servers treat pings as possible abuse. The design doc does the math: 1 million phones pinging every 10 seconds is 100,000 QPS "for no work." So by default a client gets one ping per 5 minutes, or per 2 hours with no active calls. More than two strikes and the connection is closed.

The strikes do reset, but only when the server sends headers or data. A server that's too slow to answer sends neither. So timeouts pile up, each one carries a ping, and nothing clears the count.

I reproduced it with a default grpc-go server and a handler that never replies. On v0.31.0, the fourth timeout in a row got the connection closed, and a long-running call on it failed too. On v0.30.0 and v0.32.0, ten timeouts did nothing.

Killing the bystanders is deliberate. The gRPC doc says failing in-progress calls "increases the chance of the client author detecting the misconfiguration."

Go's maintainer called the reset rule "backwards," but wouldn't roll back, because the original fix "fixes real problems." So v0.32.0 works around it: at most one of these pings per headers or data frame received.

A year later came another report, this time of Google's own front ends sending ENHANCE_YOUR_CALM to Go clients that reset many requests. v0.48.0 now skips the ping if the server has sent any stream frame since the request began.

The client was checking whether the server was alive. The server was checking whether the client was hostile. Both checks were reasonable, and they were reading the same frame.

#gRPC #Golang #HTTP2 #DistributedSystems

## Twitter Version

1/ Four requests time out. A fifth, perfectly healthy, dies with them. Same HTTP/2 connection, closed by the gRPC server with a real error code: ENHANCE_YOUR_CALM.

2/ Backstory: Go's HTTP/2 client used to keep feeding requests into dead connections. x/net v0.31.0 fixed that by sending a PING with every cancelled request and holding its slot until the server answered.

3/ But gRPC servers count pings as possible abuse. Default: one per 5 minutes, or per 2 hours with no active calls. More than two strikes and the connection is gone.

4/ Strikes reset only when the server SENDS headers or data. A server too slow to reply never sends any. So the slower it gets, the closer you are to being cut off.

5/ I ran it against a default grpc-go server. v0.31.0: closed on the 4th timeout in a row. v0.30.0 and v0.32.0: ten timeouts, no problem.

6/ The client was asking "are you alive?" The server heard "I'm attacking you." Same frame.
