---
date: 2026-12-25
company: Socket.IO / Engine.IO (heartbeat, browser timer throttling)
topic: Up to Socket.IO v2 (Engine.IO protocol v3) the browser sent the heartbeat ping on setTimeout, and background-tab timer throttling made it late; Engine.IO 3.2.0 had also cut the default pingTimeout from 60 s to 5 s. Protocol v4 (Socket.IO v3+, engine.io-client 4.0.0-alpha.0, Feb 2020) reversed the direction so the server sends pings, because "the timers set in the browsers are not reliable enough", which broke compatibility with v2 clients. Default pingTimeout then went from 5,000 to 20,000 ms (engine.io 5.0.0, backported to 3.6.0). The client still arms setTimeout(pingInterval + pingTimeout), 45 s by default, to detect a silent server, and that timer is late when a laptop sleeps or a phone locks. Until engine.io-client 6.6.1 (Sept 2024, shipped in socket.io-client 4.8.0), emit() during that window wrote into a connection the server had already dropped. The fix records Date.now() + delay and checks it on every emit: if the deadline has passed, the packet is buffered, the socket closes, and the packet is resent after reconnecting. engine.io-client 6.6.9 (Dec 2026) clamps the delay to 2,147,483,647 ms. Local repro: 4.7.5 lost the message, 4.8.0 delivered it on reconnect.
category: real-time systems
post_type: structured
opening_style: the_decision
slug: socketio-heartbeat-reversal-throttled-client-timer
---

## Sources

- Engine.IO protocol spec, [socketio/engine.io-protocol README](https://raw.githubusercontent.com/socketio/engine.io-protocol/main/README.md). Primary. Heartbeat section: "the server sends a `ping` packet and the client has a few seconds (the `pingTimeout` value) to send a `pong` packet back"; "if the client does not receive a `ping` packet within `pingInterval + pingTimeout`, then it SHOULD consider that the connection is closed." History, v3 to v4: "reverse ping/pong mechanism. The ping packets are now sent by the server, because the timers set in the browsers are not reliable enough. We suspect that a lot of timeout problems came from timers being delayed on the client-side." v4 "is included in Socket.IO `v3` and above"; v3 was used by Socket.IO v1 and v2. Example handshake: `pingInterval: 25000, pingTimeout: 20000`.
- engine.io-client CHANGELOG ([monorepo](https://raw.githubusercontent.com/socketio/socket.io/main/packages/engine.io-client/CHANGELOG.md)). Primary. 4.0.0-alpha.0 (2020-02-12): "reverse the ping-pong mechanism", BREAKING: "v3.x clients will not be able to connect anymore (they will send a ping packet and timeout while waiting for a pong packet)". 6.6.1 (2024-09-21): "do not send a packet on an expired connection (#5134)" and "do not reset the heartbeat timer on each packet". 6.6.9 (2026-12-11): "clamp the delay of the heartbeat timer (#5609)".
- engine.io-client `lib/socket.ts` ([main](https://raw.githubusercontent.com/socketio/socket.io/main/packages/engine.io-client/lib/socket.ts)). Primary. `_pingTimeoutTime` comment: "tracked, in case the timer is throttled and the callback is not fired on time. This can happen for example when a laptop is suspended or when a phone is locked." `_resetPingTimeout()` arms `setTimeoutFn(() => this._onClose("ping timeout"), delay)` with `delay = Math.min(this._pingInterval + this._pingTimeout, MAX_TIMER_DELAY)`; `MAX_TIMER_DELAY = 2147483647` with comment "the maximum delay of setTimeout() (about 24.8 days), a larger value makes the timer fire immediately". `_hasPingExpired()` compares `Date.now() > this._pingTimeoutTime`, logs "throttled timer detected, scheduling connection close".
- socket.io-client `lib/socket.ts` ([main](https://raw.githubusercontent.com/socketio/socket.io/main/packages/socket.io-client/lib/socket.ts)). Primary. `const isConnected = this.connected && !this.io.engine?._hasPingExpired();` otherwise `this.sendBuffer.push(packet)`.
- npm tarballs (registry.npmjs.org), primary: `_hasPingExpired` absent in engine.io-client 6.6.0, present in 6.6.1; socket.io-client 4.7.5 depends on `engine.io-client ~6.5.2`, 4.8.0 on `~6.6.1`. engine.io 3.5.0 `pingTimeout || 5000` vs 3.6.0 `|| 20000`; engine.io 4.1.1 `pingTimeout: 5000` vs 5.0.0 `pingTimeout: 20000`.
- engine.io server CHANGELOG ([monorepo](https://raw.githubusercontent.com/socketio/socket.io/main/packages/engine.io/CHANGELOG.md)) and `lib/socket.ts` ([main](https://raw.githubusercontent.com/socketio/socket.io/main/packages/engine.io/lib/socket.ts)). Primary. 5.0.0 (2021-03-10) and 3.6.0 (2022-06-06): "increase the default value of pingTimeout". Server code: "in protocol v3, the client sends a ping, and the server answers with a pong"; in v3 the server timeout is `pingInterval + pingTimeout`.
- socket.io CHANGELOG ([monorepo](https://raw.githubusercontent.com/socketio/socket.io/main/packages/socket.io/CHANGELOG.md)). Primary. From Engine.IO 3.2.0: "`pingTimeout` now defaults to 5 seconds (instead of 60 seconds)".
- Socket.IO troubleshooting docs ([socket.io-website](https://raw.githubusercontent.com/socketio/socket.io-website/main/docs/categories/01-Documentation/troubleshooting.md)). Primary. "When a browser tab is not in focus, some browsers (like Chrome) throttle JavaScript timers, which could lead to a disconnection by ping timeout in Socket.IO v2, as the heartbeat mechanism relied on `setTimeout` function on the client side."
- Chrome, "Heavy throttling of chained JS timers beginning in Chrome 88" ([developer.chrome.com](https://developer.chrome.com/blog/timer-throttling-in-chrome-88/)). Not reachable from this session; conditions (hidden 5+ minutes, chain count 5+, silent 30+ s, timers checked once per minute) confirmed via search snippets of the post and its translations.
- Local reproduction (this session, Node 22.24, socket.io 4.8.1 server, pingInterval 300 / pingTimeout 200, websocket transport). The client's 500 ms heartbeat timer is stretched to 10 s to simulate a throttled/suspended timer; a TCP proxy blackholes the live connection (no FIN, no RST) 0.3 s after connect; the app emits at 2.0 s. socket.io-client 4.7.5: server logs "ping timeout" about 0.2 s after the network goes silent (server and client clocks offset by ~0.69 s, aligned on the connect event); client keeps `connected=true`, emits, disconnects only at 10.0 s, and the server never receives the message. socket.io-client 4.8.0: same emit triggers immediate "ping timeout" on the client, reconnects at 2.09 s, server receives the message on the new connection about 0.1 s after the emit. Single run each, simulated throttling, not a browser test.

**Key primary-source detail:** reversing the ping did not remove the client's timer. The client still runs `setTimeout(pingInterval + pingTimeout)` to notice a silent server, and the 2024 fix exists because that timer misses its deadline on a suspended laptop or locked phone. The remedy was not a better timer but a wall-clock comparison (`Date.now() > _pingTimeoutTime`) at the moment of `emit()`.

Derived/interpretive (author's): "years of mysterious disconnects" summarizes the protocol notes' "a lot of timeout problems"; exact issue counts were not checked. The framing that the failure "moved" from detection to delivery, and the closing line, are the author's.

## LinkedIn Post

Socket.IO looked at years of mystery disconnects and made a protocol-breaking call: stop letting the browser send the heartbeat.

Up to Socket.IO v2, the client pinged every 25 seconds, on setTimeout. Browsers throttle timers in background tabs. Chrome 88 went further: chained timers in a tab hidden for 5+ minutes wake up once per minute. The ping arrived late, and the server had stopped waiting. Engine.IO 3.2.0 had cut pingTimeout from 60 seconds to 5.

Protocol v4 (Socket.IO v3+) reversed the direction. The server, whose timers fire on time, sends the ping. The client only answers, and answering is a network event, not a timer. The protocol notes are blunt: "the timers set in the browsers are not reliable enough." v2 clients can't connect to new servers anymore. That was the price.

Then the default pingTimeout went from 5,000 to 20,000 ms (engine.io 5.0.0, backported to 3.6.0). Headroom for a slow tab.

The part most write-ups skip: the client never stopped keeping a timer. It still arms setTimeout(pingInterval + pingTimeout), 45 seconds by default, to notice a server that went silent. When a laptop sleeps or a phone locks, that timer is late too.

So the failure moved. On resume, the app calls emit(). socket.connected is still true, because the callback that would flip it hasn't run. The packet goes into a connection the server dropped long ago. No error.

I reproduced it with socket.io-client 4.7.5. The server timed the client out 0.2 s after the network went silent. The client said "connected" for another 9.5 s, and the message sent in that window never arrived.

engine.io-client 6.6.1 (Sept 2024, shipped in socket.io-client 4.8.0) fixed it without trusting the timer. When it arms the timer it stores Date.now() + delay, and every emit() checks that deadline against the clock. Past it? Buffer the packet, close, reconnect, resend. Same repro on 4.8.0: delivered on the reconnect, about 0.1 s later.

This month's 6.6.9 adds one more guard: the delay is clamped to 2,147,483,647 ms, because anything larger makes setTimeout fire immediately.

Moving the ping to the side with the reliable clock fixed detection. It didn't fix what the client does in the seconds before it finds out. Any decision made on a timer still needs a clock check at the moment it acts.

#WebSockets #SocketIO #RealTime #DistributedSystems

## Twitter Version

1/ Socket.IO broke its own protocol to fix flaky heartbeats: from v3 on, the server sends the ping, not the browser. Reason, per the spec: "the timers set in the browsers are not reliable enough."

2/ Background tabs throttle setTimeout. Chrome 88: tab hidden 5+ min, chained timers wake once a minute. The v2 client's 25 s ping showed up late, and pingTimeout had been cut to 5 s.

3/ But the client still keeps a timer: pingInterval + pingTimeout (45 s) to detect a silent server. Laptop asleep, phone locked: that one is late too.

4/ So on resume, socket.connected is still true and emit() writes into a connection the server already dropped. Repro on 4.7.5: 9.5 s of "connected", message gone.

5/ Fix in socket.io-client 4.8.0: store Date.now() + delay, check it on every emit. Expired? Buffer, reconnect, resend. Delivered about 0.1 s later.

6/ A timer tells you when to check. Only the clock tells you what time it is.
