# net-2 — cross-cutting principles

1. **Round trips, not bytes, dominate user-perceived latency.** Each new connection pays TCP (1 RTT) + TLS (1 RTT) before the first request; cross-continent RTT is ~100 ms+. Count RTTs per user action and remove them. [ByteByteGo HTTP 1/2/3; Ben Eater TCP walkthrough; Kleppmann 1.2]
2. **Head-of-line blocking is the recurring enemy; each protocol generation moves or removes it.** HTTP/1.1 pipelining blocked at HTTP; HTTP/2 moved it into TCP (one lost packet stalls all streams); HTTP/3/QUIC gives each stream independent delivery. [ByteByteGo; Ben Eater (cumulative ACKs explain why)]
3. **Reuse connections everywhere**: keep-alive, pooled HTTP clients to suppliers, one long-lived HTTP/2 or HTTP/3 connection per mobile app. Fresh connections cost handshakes and TIME_WAIT churn. [ByteByteGo; Ben Eater; Hussein L4/L7]
4. **Enable HTTP/3 at the edge for mobile users**: 1-RTT setup, 0-RTT resumption, and connection migration across Wi-Fi/cellular via connection IDs. Keep TCP fallback because some networks block UDP. Allow 0-RTT only for idempotent requests (replay risk). [ByteByteGo]
5. **Undo HTTP/1.1-era hacks under HTTP/2+**: no domain sharding, fewer distinct origins, moderate bundling. Server push is dead; use 103 Early Hints/preload. [ByteByteGo, with notes]
6. **Put a CDN in front of everything, even uncached traffic**, for TLS termination near the user, private-backbone routing, DDoS absorption, multi-origin failover, path routing and cheaper egress. [Ginnivan CDNs 101]
7. **The cache key must cover every input the origin reads.** Any unkeyed header/cookie that changes the response is a cache-poisoning bug; responses that set cookies or depend on auth are `private, no-store`. The "logged in as someone else" incident is a cached Set-Cookie. [Ginnivan]
8. **Normalise at the edge to keep cache hit rates high**: convert per-user signals (JWT) into a few coarse variants (tier, currency, locale) before the cache; do per-user work (analytics cookie) after it. [Ginnivan]
9. **Cache hard at the CDN, carefully in browsers**: you can purge a CDN, not users' browsers. Use content-hashed filenames with `max-age=1y, immutable`; `s-maxage`/`CDN-Cache-Control` for shared caches; `stale-if-error` to survive origin outages and bad deploys. [Ginnivan]
10. **Monitor cost and cache-hit ratio as reliability signals**: a 600 KB polyfill and a broken cache-hit config each caused big egress bills before anyone noticed (WA News; Troy Hunt). Budget bundle size in CI and alert on hit-ratio drops. [Ginnivan]
11. **GET must never mutate state; mutations must be idempotent.** Caches swallow GET side effects; retries and 0-RTT replays duplicate POSTs. Use idempotency keys for bookings and payments. [Ginnivan; ByteByteGo]
12. **A load balancer can only act on what it can see.** L4: IPs/ports, per-connection, content-blind, fast, no key custody. L7: decrypts, routes per request by path/header, caches, rewrites, holds your TLS key and runs two connections. Long-lived HTTP/2/gRPC/WebSocket traffic needs L7 or client-side balancing. [Hussein L4 vs L7]
13. **Health checks + multiple backends turn server death into a non-event**; set client and server timeouts separately on L7 proxies. [Hussein L4 vs L7]
14. **Locate every component and failure by OSI layer**: switch L2, router L3, NAT/L4 LB L4, CDN/API gateway/WAF L7. It tells you where auth, rate limiting, caching and logging can live, and how to triage errors (DNS/HTTP vs TLS vs refused/timeout vs unreachable). [Hussein OSI]
15. **Carrier-grade NAT shapes mobile backends**: many users share one IPv4, so IP-based rate limits misfire; NAT tables drop idle mappings, so idle TCP connections die silently. Use keepalives, retries, and token/user-based limits. [Hussein OSI, extrapolated]
16. **Think in messages, measure in packets.** Design APIs as messages that can be delayed, lost or duplicated; remember a large response is hundreds of ~1500-byte packets each exposed to loss. Debug both at HTTP level (devtools/Charles) and packet level (Wireshark). [Kleppmann 1.2; Ben Eater]
17. **Latency and bandwidth are separate axes**; on poor mobile links (~100 kbit/s) payload size is a product decision: a 2 MB page takes minutes. Edge image resizing to AVIF/WebP at device width and immutable assets matter most for Nigerian users. [Kleppmann 1.2; Ginnivan]
18. **Same-origin routing removes whole classes of problems**: route `/api` through the CDN to the API origin (no CORS, no preflight RTT) and serve runtime config from the server rather than baking it into SPA builds. [Ginnivan]

---

## ByteByteGo — HTTP 1 Vs HTTP 2 Vs HTTP 3! (https://www.youtube.com/watch?v=UMwQjFzTQXw)
**Core idea in one line:** each HTTP version exists to remove the latency tax of the one before it: per-request connections (1.0), then head-of-line blocking at the HTTP layer (1.1 to 2), then head-of-line blocking at the TCP layer plus slow handshakes and IP-bound connections (2 to 3/QUIC).

- **Mental models / first principles**
  - The real cost of a web request is not the bytes; it is round trips. Every new connection pays a TCP handshake (1 RTT) and, for HTTPS, a TLS handshake (1 more RTT with TLS 1.3, 2 with TLS 1.2) before any data moves.
  - Head-of-line (HOL) blocking is the recurring enemy: whenever things are forced into one ordered queue, one slow or lost item stalls everything behind it. HTTP/2 moved the queue from HTTP into TCP; HTTP/3 removed it by giving each stream independent delivery over UDP.
- **Mechanisms**
  - HTTP/0.9: GET only, no headers, no status codes, HTML only. HTTP/1.0 (1996): headers, status codes, POST/HEAD, but one TCP connection per resource.
  - HTTP/1.1 (1997): persistent (keep-alive) connections by default; pipelining (send several requests without waiting) but responses must return in order; chunked transfer encoding (stream a response before its total length is known, so the page can start rendering); caching and conditional requests via Cache-Control, ETag, If-Modified-Since (304 Not Modified saves the body).
  - Because pipelining suffered HOL blocking, browsers mostly disabled it and instead opened ~6 parallel connections per host. Workarounds: domain sharding (assets on extra subdomains to get 6 more connections each), image sprites, concatenated CSS/JS bundles.
  - HTTP/2 (2015): binary framing layer; messages split into frames tagged by stream ID and interleaved on ONE TCP connection (multiplexing); stream prioritisation; server push; HPACK header compression (static + dynamic table remembering earlier headers, so repeated cookies/user-agents cost a few bytes).
  - HTTP/3 (standardised 2022): runs over QUIC on UDP. QUIC folds the TLS 1.3 handshake into transport setup, so a new connection takes 1 RTT and a resumed one can send data in 0-RTT. Loss on one stream does not stall the others. Connections are identified by connection IDs, not the IP/port 4-tuple, so a phone switching Wi-Fi to cellular keeps the connection (connection migration).
- **Decisions & trade-offs**
  - HTTP/2 fixes HOL at the application layer but makes TCP loss hurt more: one lost packet stalls every multiplexed stream on that connection, whereas 6 HTTP/1.1 connections would only stall one. On lossy, high-latency networks HTTP/2 can be no better than 1.1.
  - 0-RTT data is replayable by an attacker; only allow it for idempotent requests (GETs), never for "create booking" or "charge card".
  - HTTP/3 needs UDP 443 open; some corporate and mobile networks block or throttle UDP, so clients must fall back to HTTP/2 over TCP (browsers discover HTTP/3 via the Alt-Svc header or HTTPS DNS records).
- **Rules of thumb**
  - Under HTTP/2+ undo HTTP/1.1 hacks: domain sharding is actively harmful (extra DNS + TCP + TLS and defeats one-connection multiplexing and prioritisation); giant bundles hurt cache granularity. Moderate bundling is still fine.
  - Use ETag/Cache-Control on API and static responses; conditional GETs are cheap wins on slow links.
  - Let the CDN/edge terminate HTTP/3 and HTTP/2; origin-to-CDN can stay HTTP/1.1 or 2.
- **Gotchas / corrections**
  - (note: the video says QUIC "combines with TCP 1.3"; it means TLS 1.3.)
  - (note: HTTP/2 server push is effectively dead: Chrome removed it in 2022 and it was rarely a win; use `103 Early Hints` and `<link rel=preload>` instead.)
  - (note: HTTP/2 prioritisation as originally specified was widely mis-implemented and was deprecated in RFC 9113; RFC 9218 "Extensible Priorities" with the `priority` header replaces it.)
  - (note: "over 60%" of requests on HTTP/2 was a 2023 figure; by late 2026 HTTP/3 carries roughly a third of browser traffic at large CDNs and HTTP/1.1 persists mainly for APIs, bots and origin hops.)
- **Relevance to Sam**
  - Nigerian mobile users (Tereka, Trameter) live on high-RTT (often 100–300 ms to European/US origins), lossy, frequently switching networks. Saving round trips matters more than saving bytes: serve via a CDN with HTTP/3 enabled so handshakes are 1-RTT, resumptions 0-RTT, and network switches do not kill in-flight requests.
  - Keep the number of distinct origins (API domain, image domain, analytics, fonts) small: each one costs DNS + TCP + TLS on a cold phone.
  - Booking/payment POSTs must be idempotent with idempotency keys anyway, because retries on flaky networks (and 0-RTT replays) will happen.

## Jake Ginnivan (NDC Oslo 2023) — CDNs 101: An Introduction to Content Delivery Networks (https://www.youtube.com/watch?v=djyt_mG3S60)
**Core idea in one line:** a CDN is a programmable, globally distributed reverse proxy that terminates TLS near the user; caching is only one of its jobs, and the real discipline is making your cache key match exactly what your origin reads.

- **Mental models / first principles**
  - Three parts: content (HTML, JS, images, video), delivery (HTTPS), and the network: hundreds of points of presence (PoPs), many inside ISPs, connected by the CDN's own private backbone. Cloud regions number a few dozen; PoPs number in the hundreds to thousands.
  - CDNs carry an estimated 50–70% of all internet traffic and well over 90% of video.
  - A CDN can only cache HTTPS content because it is the TLS termination point; it decrypts, caches, and opens its own TLS connection back to the origin. Old ISP-level transparent proxies died with HTTPS.
  - Speaker's rule: put a CDN in front of almost everything even when you cache nothing, purely for reverse-proxy flexibility (routing, failover, migrations, DDoS absorption, logging).
- **Mechanisms and benefits (the "why")**
  - **Egress cost**: at the time, AWS origin egress about $0.12/GB vs about $0.085/GB via CloudFront; Azure about $0.18 vs about $0.125 via Front Door; Cloudflare egress free (you still pay cloud-to-Cloudflare egress, often discounted via bandwidth alliances). At ~70M page views/month (WA News sites), egress is the dominant bill.
  - **TTL caching**: `Cache-Control: max-age=60` on a hot news homepage collapses origin traffic, cutting instances and compute. Static assets are prime candidates.
  - **stale-if-error**: the CDN always revalidates with origin, but if origin is down it serves the last good copy. This let the team do continuous deployment straight to production and tolerate 5–10 minute origin outages while they rolled forward.
  - **Latency**: the backbone routes around congestion like a GPS (Oslo to Perth is ~250 ms on the public internet). The CDN can also act as a global load balancer over multiple regional origins: route each PoP to the lowest-latency origin, fail over automatically.
  - **DDoS**: networks absorb attacks of 71M requests/s (Cloudflare, early 2023) and 3.5 Tbps (Azure, 2022). Elastic/serverless backends otherwise auto-scale into a huge bill under attack; premium tiers (e.g. AWS Shield Advanced) include cost-protection credits.
  - **Path routing to multiple origins**: `/static/*` to object storage (S3/Blob), rest to app servers; zero-downtime upgrades by draining one region; strangler-fig migrations (WordPress to Next.js) path by path.
  - **Edge logs/analytics**: bot vs human traffic, geography, referrers.
- **Edge compute, four hook points** (AWS names: viewer request, origin request, origin response, viewer response):
  1. *Before cache (viewer request)*: normalise the request so the cache works. Example: validate a JWT at the edge (signature check, no call to the auth server), extract only `subscription_level`, pass it as a header; now there are just two cached variants (paywalled/unlocked) instead of one per user, which would have a ~0% hit rate.
  2. *After cache miss (origin request)*: e.g. 301 redirects of old WordPress URLs during a migration, keeping redirect logic out of the origin.
  3. *Origin response (before storing)*: image optimisation: read `Accept`, convert a 1500x1200 PNG to WebP/AVIF at `?w=300` using Sharp, store the result once. Many CDNs offer this natively.
  4. *Viewer response (after cache)*: per-user work that must not pollute the cache, e.g. set an anonymous `viewer_id` cookie for analytics.
  - Whole frameworks (Next.js, Remix, Astro) can deploy to the edge; PartyKit uses edge compute for low-latency multiplayer/collaborative apps.
- **HTTP fundamentals for caching**
  - GET/HEAD are cacheable, so GET must never mutate state; a cache will silently swallow the side effect. POST is rarely cached; design it idempotent. Other methods are never cached.
  - Cache tiers: private (browser), shared managed (CDN/reverse proxy). `Cache-Control` directives: `private`, `no-store`, `max-age`, `s-maxage` (shared caches only), `immutable`, `must-revalidate`, `stale-if-error`. `CDN-Cache-Control` is read by the CDN and stripped before reaching the browser.
  - `Vary: Accept` makes the cache key include the Accept header (needed when the same URL returns WebP or JPEG). CDN support for Vary differs (Cloudflare only honours it for images).
  - Validators: `Last-Modified`/`If-Modified-Since`, `ETag`/`If-None-Match` give cheap 304s.
- **Rules of thumb**
  - Cache aggressively at the CDN (you can purge it), cautiously in the browser (you cannot purge users' browsers).
  - Content-hashed filenames (`chunk-3f9a1c.js`) plus `max-age=31536000, immutable`: the cheapest request is the one never sent.
  - Your origin must only read inputs that are in the cache key. Anything else (cookies, Authorization, odd headers, a GET body) must either be added to the key or the response marked `private, no-store`.
  - Auth endpoints (OAuth callbacks, login, anything setting cookies) get `no-store, private`.
  - Serve runtime config via a CDN path (`/config.js` routed to the API) instead of baking API URLs into the SPA build; route `/api/*` to the API origin on the same domain so CORS disappears (and with it preflight OPTIONS round trips).
- **Failure modes & incidents**
  - A polyfill pulling in ~600 KB of locale data for relative dates silently bloated the JS bundle and cost tens of thousands of dollars in egress before anyone noticed. Monitor bundle size in CI.
  - Troy Hunt (Have I Been Pwned): a config change killed CDN cache hits, all traffic fell through to Azure storage, roughly AUD 4,500 egress bill. Monitor cache-hit ratio and alert on drops.
  - Cache poisoning / "logged in as someone else": a response with `Set-Cookie` for user A got cached and served to user B. Because it reached browsers, the team had to ship code to find and delete poisoned cookies. Such postmortems appear yearly across the industry.
  - Unkeyed-input attacks: an attacker sends a header your origin reflects into the response but the cache does not key on, poisoning the cached copy for everyone.
- **Corrections / updates**
  - (note: "Safari doesn't support WebP" is outdated; Safari has supported WebP since 2020 and AVIF since 2023. Content negotiation is still worth doing for AVIF vs WebP vs JPEG.)
  - (note: JWT stands for JSON Web Token, not "JavaScript web token".)
  - (note: egress prices and attack records quoted are 2023 values; record DDoS sizes had passed 20 Tbps by 2025.)
- **Relevance to Sam**
  - Trameter is a global travel product: put the whole site and API behind a CDN from day one, multiple regional origins, lowest-latency routing, `stale-if-error` on destination/catalogue pages so supplier or origin outages degrade gracefully.
  - Nigerian mobile users: edge image resizing to AVIF/WebP at device width cuts megabytes per page; immutable hashed assets mean returning users download nothing. A CDN PoP in Lagos (Cloudflare, Akamai, etc. have them) avoids 150–250 ms trips to Europe for cached content.
  - Personalised prices/availability and Tereka's money data must be `private, no-store`; normalise anything cacheable (currency, locale, logged-in tier) into a small set of explicit cache-key headers at the edge instead of caching per user.
  - Same-origin `/api` routing removes CORS preflights, saving a full round trip per cross-origin non-simple request on slow networks.

## Hussein Nasser — Load balancing in Layer 4 vs Layer 7 with HAPROXY Examples (https://www.youtube.com/watch?v=aKMLgFVxZYk)
**Core idea in one line:** a load balancer is a reverse proxy; what it can do is bounded by what it can see: at L4 only IPs and ports (fast, content-blind, connection-level), at L7 the decrypted HTTP request (smart routing, caching, rewriting, at the cost of TLS termination and two connections).

- **Mental models / first principles**
  - Why balance at all: one server runs out of sockets/CPU, and you need to steer around dead machines. The LB hides backends from the client (reverse proxy) the way a forward proxy hides clients from servers.
  - Software-engineer view of OSI: L3 = IP addresses, L4 = TCP/UDP ports (L3 and L4 travel together), L7 = HTTP method, path, headers, cookies, body. An LB's "layer" is simply the highest layer it parses.
  - At L4 the payload is opaque bytes (often TLS-encrypted, maybe compressed), so there is nothing to reason about except addresses, ports, health and latency.
- **Mechanisms**
  - *L4 (as Hussein describes it)*: client connects to the LB's IP; the LB picks a backend (round robin, least connections, random, hash) and rewrites destination (and source) addresses via NAT, keeping a state table so replies flow back. From the client's view it is one TCP connection end to end; no TLS termination. Every packet of a given connection must go to the same backend, so L4 balancing is inherently per-connection, i.e. sticky for that connection's lifetime; a new connection may land elsewhere.
  - *L7*: the LB terminates TCP and TLS (presents its own certificate, uses SNI to pick among certificates for several domains on one IP), parses the HTTP request, applies rules, then opens a separate (ideally TLS) connection to the chosen backend. Two TCP connections, two sets of timeouts; it can add/modify headers (e.g. X-Forwarded-For), rewrite URLs, cache responses, and balance per request rather than per connection.
  - Backend connection pooling: an L7 proxy can multiplex many client requests over a small pool of persistent backend connections (Hussein speculates this; nginx, HAProxy and Envoy do in fact do it).
- **HAProxy demo**
  - Two/three trivial Node/Express servers each reporting their port. `mode tcp` frontend on one port with two backend servers: refreshes stuck on one backend (connection reuse by the browser keeps the same TCP connection), and when one server was killed HAProxy's health check marked it down and traffic moved to the survivor.
  - `mode http` frontend with ACLs on path (`/app1` to one backend pool, `/app2` to another); requests round-robin per request between servers in the pool; requests matching no rule get an error from the LB. Adding a server = edit backend list and reload.
  - Speaker prefers nginx `location` blocks over HAProxy ACL syntax for readability.
- **Decisions & trade-offs**
  - L4 pros: simpler, cheaper per byte, no need to hold TLS keys (a compromised LB leaks nothing readable), works for any TCP/UDP protocol (databases, MQTT, game traffic, QUIC passthrough).
  - L4 cons: no path/header/cookie routing, so no microservice ingress by path; no caching; no URL rewrites; balance only per connection, so long-lived connections (HTTP/2, WebSockets, gRPC) can pin load unevenly.
  - L7 pros: path-based microservice routing (`/pictures` to a media service with blob storage and caching, `/comments` to a service with its own DB and team), caching, header injection, rewrites, auth offload, per-request balancing, retries.
  - L7 cons: decrypt/re-encrypt CPU (small on modern hardware), must hold your private key, two connections to tune and keep alive, an extra hop to debug.
  - Re-encrypt LB-to-backend traffic in cloud environments; cost is modest.
- **Rules of thumb**
  - HTTP products: L7 at the edge (CDN/API gateway/ingress) for routing and observability; L4 in front of that or for non-HTTP protocols and very high throughput.
  - Always configure active health checks; set client and server timeouts deliberately at L7 since they are two separate connections.
  - Expect the client IP to be lost behind proxies; pass it via X-Forwarded-For/Forwarded or the PROXY protocol, and only trust it from your own LB.
  - For gRPC/HTTP/2 between services, use an L7 balancer (or client-side balancing); L4 will pin all requests of a connection to one backend.
- **Corrections / gotchas**
  - (note: HAProxy in `mode tcp` is not a NAT device; it terminates the client TCP connection and opens a second one to the backend, which is why the config still has separate client/server timeouts. The "single connection via NAT" description fits kernel/ASIC L4 balancers like LVS, Google Maglev, AWS NLB, which forward packets rather than proxy.)
  - (note: the "segments of one packet must go to the same server" discussion is muddled; IP packets carry TCP segments, and an L4 balancer pins the entire connection, selected by hashing the 5-tuple or a connection table, so every segment follows automatically.)
  - (note: the "L4 is more secure" claim is the speaker's opinion; in practice L7 with WAF rules often improves security, and TLS keys can live in HSM/keyless setups.)
  - (note: ~2019 video; Envoy and cloud-managed L7 (ALB, Cloud Load Balancing, Cloudflare) are now the common choices; HTTP/3 makes UDP L4 balancing and QUIC connection-ID-aware routing relevant.)
- **Relevance to Sam**
  - Trameter/Tereka APIs: one L7 entry (CDN + API gateway) routing `/search`, `/booking`, `/suppliers/*` to separate services lets each scale and fail independently; rate-limit and authenticate at that layer.
  - Long-lived mobile connections (HTTP/2, WebSockets for live price updates or chat agents) need L7 per-request balancing or they pile onto whichever backend accepted them first.
  - Health checks plus multiple backends are what turns "a server died" into a non-event for users on the other side of a slow Nigerian network, where retries are already costly.

## Ben Eater — TCP connection walkthrough | Networking tutorial (13 of 13) (https://www.youtube.com/watch?v=F27PLin3TV0)
**Core idea in one line:** a TCP connection is just two sides agreeing on starting sequence numbers and then acknowledging bytes by saying "the next byte I expect is N"; setup costs 3 packets, teardown 4, and Wireshark lets you verify every number.

- **Mental models / first principles**
  - "Client" is merely whoever initiated; once established, TCP is symmetric and full-duplex, each direction with its own independent sequence-number space.
  - Sequence numbers count bytes, not packets. An ACK number is cumulative: "I have everything before N; send N next." This is what lets TCP detect loss and reorder, and also why one missing byte blocks delivery of everything after it (the root of TCP head-of-line blocking).
  - SYN and FIN each consume one sequence number even though they carry no data, so they can themselves be acknowledged reliably.
- **Mechanisms (worked example)**
  - Setup: client 192.168.0.147, ephemeral port 56208, to server 192.168.192.10 port 13 (the old daytime service, which sends the time and closes).
    1. Client to server: SYN, seq=0 (relative).
    2. Server to client: SYN+ACK, its own seq=0, ack=1 ("got your SYN, expect byte 1").
    3. Client to server: ACK, seq=1, ack=1. Connection established; no data yet.
  - Data: server sends 22 bytes with seq=1; client ACKs with ack=23 (bytes 1–22 received).
  - Teardown (each direction closed separately, a half-close): server sends FIN seq=23; client ACKs 24; client sends its own FIN seq=1 (it never sent data); server ACKs 2. Fully closed after 4 packets.
  - Real initial sequence numbers are random 32-bit values (e.g. 0x5105B621); Wireshark shows "relative" numbers by subtracting the ISN. Randomness prevents stale packets from an old connection being accepted and makes blind spoofing/injection harder.
- **Decisions & trade-offs (extrapolated for practitioners)**
  - The 3-way handshake means 1 full RTT before the first request byte can be sent, plus TLS on top; this is why connection reuse (keep-alive, pooling, HTTP/2 multiplexing) and protocols like QUIC exist.
  - The 4-way close leaves the side that closed first in TIME_WAIT (typically 60 s on Linux), holding the 4-tuple; servers or clients that churn short connections can exhaust ephemeral ports. Reuse connections instead.
- **Rules of thumb**
  - When debugging network issues, capture (Wireshark/tcpdump) and read SYN/SYN-ACK timing: the gap between SYN and SYN-ACK is the network RTT to that host; the gap from request to first response byte is server think time.
  - Repeated SYNs with no SYN-ACK = firewall/routing/blackhole; RST = port closed or actively rejected; duplicate ACKs = loss being detected.
- **Gotchas**
  - (note: the video is a clean, loss-free LAN case; on real networks you also see window updates, SACK options, retransmissions, and many servers close with RST rather than a graceful FIN exchange. Modern stacks also combine the final ACK and FIN, sometimes giving a 3-packet close.)
- **Relevance to Sam**
  - On a Lagos 4G link with ~150–250 ms RTT to a European origin, the handshake alone costs that before anything useful happens, then TLS adds another RTT. Terminate connections at a nearby CDN PoP so the handshake RTT is local (tens of ms), and reuse connections in the mobile app (one long-lived HTTP/2 or HTTP/3 connection, not one per API call).
  - Backend-to-supplier integrations (Viator, RateHawk etc.): use pooled keep-alive HTTP clients; opening a fresh TCP+TLS connection per call adds latency and TIME_WAIT churn at scale.

## Hussein Nasser — The OSI Model by Example (Backend Engineering Show) (https://www.youtube.com/watch?v=eNF9z5JNl-A)
**Core idea in one line:** the OSI model is a vocabulary for "which headers can this box see?"; every request is a nested set of envelopes (frame > packet > segment > payload), and each device only opens as many envelopes as its job requires.

- **Mental models / first principles**
  - Learn the layers not for exams but so abstractions stop hiding things from you: an axios GET, a DB connection and a Wireshark trace are all the same stack.
  - Layer 1 exists because someone found ways to encode bits in a medium (voltage on copper, radio frequency for Wi-Fi/Bluetooth, light in fibre). Raw bits have no boundaries and get corrupted by attenuation, so every higher layer adds structure.
  - Encapsulation is a matryoshka doll: each layer wraps the one above with its own header, and the receiver peels them off in reverse.
  - Each device climbs the stack only as far as it needs: a switch reads L2 (MAC), a router L3 (IP), a NAT router L4 (ports), a firewall with deep inspection or an L7 proxy up to L7. "L4 load balancer", "L7 proxy", "L3 firewall" are statements of how deep the device looks.
- **Mechanisms (top down, sending a POST)**
  - **L7 application**: the program builds the HTTP request: method, path, headers, body.
  - **L6 presentation**: serialisation (an in-memory JS object is not transmissible until turned into a JSON string, then bytes), compression, and arguably TLS encryption. In practice done inside L7 libraries.
  - **L5 session**: connection/session state; in practice pushed down into TCP. Hussein notes some proxies (he mentions Linkerd) arguably operate here.
  - **L4 transport (TCP/UDP)**: adds destination port (e.g. 80) and an ephemeral source port so replies reach the right process on a shared IP; TCP adds sequence numbers etc. Unit = segment.
  - **L3 network (IP)**: adds source and destination IP. Unit = packet. Conceptually blind to ports.
  - **L2 data link**: adds source/destination MAC addresses. Unit = frame. The destination MAC is the target host's (found via ARP) if on the same subnet, otherwise the default gateway's. MACs are for the local hop; IPs are for end-to-end. A big packet may need several frames.
  - **L1 physical**: the frame is serialised to a bit stream and modulated onto the medium.
  - Receiving router: unwraps L2 (frame is addressed to it), sees the destination IP is not its own, and forwards; a home router also inspects L4 ports to perform NAT, mapping (private IP, random port) to (public IP, port) in a table. Then it re-wraps everything with new L2 headers for the next hop.
- **Decisions & trade-offs**
  - The TCP/IP four-layer model (application, transport, internet, link) maps better to reality; L5/L6 are folded into the application in nearly every real stack. OSI is still the lingua franca for naming proxies and balancers.
  - Deeper inspection = more capability (routing by path, filtering by domain) but more cost, more state, and the need to decrypt.
- **Rules of thumb**
  - When something fails, ask which layer: DNS/HTTP error (L7), TLS handshake (L6-ish), connection refused/timeout (L4), no route/unreachable (L3), Wi-Fi association or cable (L1/L2).
  - Know what metadata leaks at each layer even with TLS: IPs and ports always, SNI hostname usually (unless ECH), packet sizes and timing.
- **Corrections / gotchas**
  - (note: MAC addresses are 6 bytes / 48 bits, not 16 bytes as the speaker guesses; Ethernet frame header is 14 bytes plus a 4-byte FCS trailer.)
  - (note: IP packets larger than the link MTU (typically 1500 bytes) are fragmented at L3 or, better, avoided via path MTU discovery and TCP MSS; "jumbo frames" are a separate concept (L2 frames up to ~9000 bytes on LANs) and do not aggregate multiple frames. The speaker's description of a bit that aggregates frames is inaccurate.)
  - (note: in modern networks, routers inspecting ports for NAT and stateful firewalls means many middleboxes look at L4, which is one reason QUIC encrypts almost all of its transport header, to stop middleboxes ossifying the protocol.)
  - (note: Linkerd is a service mesh proxy working at L4/L7, not an OSI session-layer product.)
- **Relevance to Sam**
  - Nigerian mobile users sit behind carrier-grade NAT (many users share one public IPv4). Consequences: rate limiting or blocking by IP can hit hundreds of innocent users; NAT tables evict idle mappings quickly, silently killing idle TCP connections, so mobile apps need keepalives (or HTTP/3 with connection IDs) and retry-safe requests.
  - Choosing infrastructure for Trameter/Tereka is largely choosing at which layer each component works: CDN and API gateway at L7, cloud network LB at L4, security groups at L3/L4. Knowing what each layer can see tells you where to put auth, caching, rate limiting and logging.

## Martin Kleppmann (Cambridge) — Distributed Systems 1.2: Computer networking (https://www.youtube.com/watch?v=1F3DEq8ML1U)
**Core idea in one line:** for systems design, every network reduces to "node A sends a message to node B"; what differs between channels is only latency and bandwidth, and messages are a logical unit that the transport chops into ~1500-byte packets underneath.

- **Mental models / first principles**
  - A *node* is any participating device: phone, laptop, data-centre server. The single fundamental abstraction is sending a message from one node to another; every other communication pattern is built from it.
  - Physical channels are interchangeable from this view: copper, fibre (including undersea), radio (Wi-Fi, cellular), satellite, even "hard drives in a van". They are all message channels with different latency and bandwidth.
  - Latency (time for one message to arrive) and bandwidth (volume per unit time) are independent axes; a van of disks has awful latency and excellent bandwidth.
- **Mechanisms and numbers (orders of magnitude the lecturer gives)**
  - Latency: same LAN or same data centre about 1 ms or less; across continents on the internet about 100 ms; a courier of disks a day or more.
  - Bandwidth: 3G about 1 Mbit/s with good signal, about 100 kbit/s with poor signal; home broadband about 10 Mbit/s; a disk shipment box (AWS Snowball-style, ~50 TB per box) works out around 1 Gbit/s, multipliable by sending more boxes.
  - The web as a distributed system: client (browser) and server; URL = scheme, server name (where to send the message), path (carried inside the message). A GET request is one message; the response (HTML, image, video, PDF) is the other.
  - HTTP-level capture (Charles proxy) shows each request/response pair with headers such as User-Agent (client software version), Accept (content types understood), Accept-Encoding (compression), Accept-Language.
  - Packet-level capture (Wireshark) of the same page load shows many packets: the TCP handshake, the TLS handshake (with the server name visible in cleartext, i.e. SNI), then data packets capped at about 1500 bytes (the Ethernet MTU). TCP splits large HTTP messages into packets and reassembles them into a byte stream at the receiver.
- **Decisions & trade-offs**
  - When moving very large datasets, compare network transfer time against physical shipment; the "best network" is whichever gives the needed bandwidth/latency at acceptable cost.
  - Designing at the message level (requests/responses) is the right abstraction for distributed algorithms, but latency is per message and real messages may span many packets; a 1 MB response is ~700 packets, each exposed to loss.
- **Rules of thumb**
  - Keep latency-numbers intuition handy: same-DC sub-ms, cross-continent ~100 ms, a chatty protocol that needs 10 round trips across continents costs a second before bandwidth even matters.
  - Debug at two levels: an HTTP proxy view (Charles, browser devtools) for semantics, a packet view (Wireshark/tcpdump) for timing, retransmissions and handshakes.
- **Gotchas / updates**
  - (note: the 3G and 10 Mbit/s broadband figures date from 2020; by late 2026 typical 4G is 10–50 Mbit/s and fibre is 100 Mbit/s–1 Gbit/s+, but the relative point stands, and poor-signal mobile in many regions still falls to 3G-like rates.)
  - (note: Encrypted Client Hello (ECH), now enabled by default in major browsers on Cloudflare-fronted sites, hides the SNI server name that this capture showed in cleartext.)
  - (note: AWS has wound down the Snowball/Snowmobile physical transfer line for new customers since 2024–25; the physics argument still applies, and other vendors offer similar services.)
- **Relevance to Sam**
  - Design every Trameter/Tereka API as messages that may be delayed, lost or duplicated, especially for users on Nigerian mobile networks where bandwidth can collapse to ~100 kbit/s: at that rate a 2 MB page takes ~160 s, so payload size budgets are a product decision, not just an engineering nicety.
  - Count round trips per user action. Because cross-continent RTT is ~100 ms+, collapse chatty sequences (e.g. search then N detail calls) into one request, or move the work close to the user (CDN edge, regional deployments).
  - For moving huge GeoNames/OSM-scale datasets between clouds or into a warehouse, bandwidth and egress cost dominate; pick co-located storage and compute rather than shuttling data across regions.

