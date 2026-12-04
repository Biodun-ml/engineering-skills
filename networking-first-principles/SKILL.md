---
name: networking-first-principles
description: Networking playbook from 13 videos (Nasser, Kurose, Kleppmann, Ben Eater, Computerphile, Ginnivan, Greer, ByteByteGo). Use when a page, API, widget or supplier call is slow or failing, or choosing DNS, TLS, HTTP/3, CDN, caching, load balancers, timeouts or retries.
---

# Networking from first principles

This skill turns 13 videos into working judgment about how requests travel and what that means
for product builders: procedures, recurring principles and checklists. Use it whenever a
request crosses a network, even if nobody says "networking": a slow first page load, a widget
on someone else's site, a supplier API that times out, choosing a CDN or load balancer, cache
headers, moving DNS, a mobile app that "hangs" after switching networks, an egress cost spike.

**How to use it**
1. For any slow or failing request, run the debugging procedure (section 1) before guessing.
2. For anything going public, run the deployment checklists (section 4).
3. Do the latency budget (section 2) before arguing about server CPU or bandwidth.
4. If a `references/` folder sits next to this file, use it for depth. `references/INDEX.md`
   lists every video with its line number, or run `grep -n -i "keyword" references/*.md`.
   Each video ends with a "Relevance to Sam" note (Trameter travel booking and its Drive Button
   blog widget, Tereka mobile money planner, Riselist agency site, Viator/RateHawk supplier
   APIs, Nigerian mobile users). Lines marked "(note: …)" and the Sam notes are helper
   additions, not the speaker's words. If `references/` is missing, the notes live in the
   private repo `Biodun-ml/engineering-skills` (`networking-first-principles/references/`).
5. Explain the *why*, and credit the teacher when you use a specific pattern.
6. Protocol adoption figures, CDN features and prices date quickly. Several "(note: …)"
   corrections in the notes already override the videos (server push is dead, ECH is shipped,
   HTTP/3 is mainstream, OCSP is fading). Follow the corrections and check current vendor docs
   before recommending a specific product setting.
7. Section 8 ("Not covered by the sources") is reviewer knowledge, not any teacher's. Use it for
   streaming, certificates, email DNS, timeouts in client libraries, widget embedding and SSRF.

---

## 1. Procedures

### 1a. The journey of one request (use it as a map)
On a cold machine, nothing useful moves until setup is done. *(Hussein Nasser — "type
google.com")*
1. Browser parses "URL or search?", picks a scheme. In the video, bare `example.com` goes to
   https:443 only if the domain is on the **HSTS preload list**; otherwise http:80, which is how
   SSL stripping works. (note: modern Chrome/Firefox now try HTTPS first for typed URLs, but may
   still fall back to HTTP; only HSTS preload guarantees no plaintext first contact.)
2. DNS: browser cache → OS cache/hosts → (DoH/DoT if set) → UDP port 53 to the resolver →
   root → TLD → authoritative, each answer cached for its TTL. *(Savill)*
3. Packet leaves via the gateway's MAC (ARP), the router NATs the private address to a public
   one and keeps a table entry. *(Nasser; Nasser — OSI)*
4. TCP handshake: SYN, SYN-ACK, ACK. 1 RTT and still zero application bytes. *(Ben Eater)*
5. TLS: ClientHello carries the key share, **SNI** (which hostname, so the right certificate
   and backend pool) and **ALPN** (h2/h3). 1 RTT in TLS 1.3, 2 in TLS 1.2. *(Nasser; Pound;
   Harmoush)*
6. HTTP request (HTTP/2 stream with HPACK-compressed headers), usually hitting a load
   balancer or CDN first, then the backend. *(Nasser; ByteByteGo)*
7. HTML parse discovers CSS/JS/images/third-party origins, and each **new origin repeats DNS +
   TCP + TLS**. *(Nasser)*

### 1b. Debug a slow or failing request
Work from the outside in and name the layer before you touch code. *(Nasser — OSI: DNS/HTTP
error = L7, TLS failure = L6-ish, refused/timeout = L4, unreachable = L3, Wi-Fi/cable = L1/L2)*
1. **Reproduce cold and warm.** First visits, new phones and cleared apps get the worst case;
   your warm laptop hides it. *(Nasser)*
2. **DNS.** `dig +trace host` walks root → TLD → authoritative and shows which level is wrong
   or slow; check record type (CNAME chain, A/AAAA), TTL, and whether the answer differs by
   resolver. Short names that work only internally rely on a search suffix: classic
   works-on-my-machine bug. *(Savill)*
3. **Connection timings.** `curl -v` (and per-phase timings) separates DNS, TCP connect, TLS,
   and time to first byte. In a packet capture, the SYN → SYN-ACK gap is network RTT; request
   → first response byte is server think time. *(Ben Eater)* (note: with `curl -w` timings,
   server time ≈ `time_starttransfer − time_appconnect`. If that is small but TTFB is large, the
   cost is round trips and distance; if it dominates, look at the server or its upstreams.)
4. **Read the TCP signs.** Repeated SYNs with no SYN-ACK = firewall, routing or blackhole. RST
   = port closed or rejected. Duplicate ACKs = loss being detected. *(Ben Eater)* Idle
   connections that die silently on mobile = NAT/carrier-grade NAT reaping the mapping.
   *(Nasser)*
5. **TLS.** No cipher overlap = TLS alert. Missing intermediate certificates break some mobile
   clients. Raw-IP access fails because certificates name hosts, not IPs. *(Pound; Savill)*
6. **Path.** (note: reviewer addition, tool not in the videos) `mtr`/`traceroute` shows where
   latency jumps, e.g. traffic hauled from Lagos to Europe and back. The fix for distance is an
   edge near the user, not a faster server. *(principle: Kurose 3.7; Ginnivan)*
7. **Protocol.** In devtools check the Protocol column (`h2`, `h3`); test HTTP/3 with `curl
   --http3`. *(Greer)* If h3 never appears, check `Alt-Svc`/HTTPS DNS records and whether
   UDP/443 is blocked. *(ByteByteGo)* The first visit is usually h2; h3 appears after discovery.
8. **Browser view.** Devtools waterfall: count distinct origins, CORS preflight OPTIONS
   requests, uncached assets, oversized payloads. Debug at two levels: HTTP view (devtools,
   Charles) for meaning, packet view (Wireshark/tcpdump) for timing, retransmissions and
   handshakes. *(Kleppmann 1.2)*
9. **Caching.** Check response `Cache-Control`, `Vary`, `Set-Cookie`, CDN hit/miss header, and
   the CDN cache-hit ratio. A sudden drop is both a latency and a cost incident. *(Ginnivan)*
10. **Upstreams.** For supplier calls: are timeouts above their p99? Are retries bounded with
    backoff and jitter? Is a new TCP+TLS connection opened per call? *(Kurose 3.6; Ben Eater)*

---

## 2. Latency budget math

**Latency is RTT count × RTT.** Cut the count (modern protocols, reuse) or the length (move
the handshake close to the user). *(Nasser; Harmoush; Greer)*

Handshake RTTs per new connection, before the request RTT *(Greer)*:
- TCP + TLS 1.2 = 3, TCP + TLS 1.3 = 2, QUIC = 1, QUIC 0-RTT resumption = 0.

Cold time to first byte including DNS *(Harmoush; Nasser)*:
- TLS 1.2: DNS 1 + TCP 1 + TLS 2 + HTTP 1 = **5 RTT**.
- TLS 1.3: **4 RTT** (a 20% cut just by upgrading).
- QUIC/HTTP/3: DNS 1 + 1 + HTTP 1 = **3 RTT** (at least one RTT faster than TCP+TLS 1.3).

Worked example from the notes: a Lagos user at ~250 ms RTT to a European origin waits ~1.25 s
(TLS 1.2), ~1.0 s (TLS 1.3), ~0.75 s (QUIC) before the first byte, and much less if TLS ends at
a nearby edge. *(Harmoush, Relevance to Sam)* The notes give Lagos/Nigerian mobile RTT to
European or US origins as roughly 100–300 ms. Cross-continent ~100 ms, same data centre ≤1 ms.
*(Kleppmann 1.2)*

Other numbers worth carrying:
- A chatty flow of 10 round trips across continents costs about a second before bandwidth
  matters. *(Kleppmann 1.2)*
- Throughput ≈ cwnd / RTT, so the same window gives half the speed at double the RTT. New
  connections start in slow start (window doubles per RTT), so small responses are RTT-bound,
  not bandwidth-bound. Linux default initial window IW10 ≈ 14 KB: keep critical first payloads
  under ~14 KB compressed. *(Kurose 3.7)*
- Loss-based TCP throughput is roughly MSS / (RTT × √loss) (Mathis). Cutting RTT and loss
  beats adding server bandwidth. *(Kurose 3.7)*
- Bandwidth is a separate axis: poor-signal mobile can fall to ~100 kbit/s, where a 2 MB page
  takes ~160 s. A 1 MB response is ~700 packets of ~1500 bytes, each exposed to loss.
  *(Kleppmann 1.2, with note: typical 4G is far faster now, but poor signal still drops this low)*
- Past ~70–80% utilisation on any queue or link, latency rises nonlinearly. *(Kurose 3.6)*

---

## 3. Principles that recur across the teachers

### Round trips and connections
- **Every new origin costs DNS + TCP + TLS.** Keep hostnames on the critical path few,
  `preconnect` to the ones you need, and serve static assets from a cookieless CDN host.
  *(Nasser; Pound)*
- **Reuse connections everywhere:** keep-alive, pooled HTTP clients to suppliers, one
  long-lived HTTP/2 or HTTP/3 connection per mobile app. *(Ben Eater; ByteByteGo)* (note:
  churning short connections also leaves sockets in TIME_WAIT, 60 s on Linux, and can exhaust
  ephemeral ports: a practitioner extrapolation in the notes, not shown in the video.)
- **Head-of-line blocking is the recurring enemy.** HTTP/1.1 pipelining blocked at HTTP, so
  browsers opened ~6 connections per host; HTTP/2 multiplexes on one TCP connection but a single
  lost packet stalls every stream (TCP's cumulative ACK); HTTP/3/QUIC gives each stream
  independent delivery. *(ByteByteGo; Ben Eater)*
- **Undo HTTP/1.1 hacks under HTTP/2+:** no domain sharding (extra handshakes, defeats
  multiplexing), moderate bundling. Server push is dead; use `103 Early Hints` and
  `<link rel=preload>`. *(ByteByteGo, with notes)*

### DNS
- **DNS is a delegated, cached hierarchy and the TTL is your control knob.** Long TTL = fast
  and resilient to DNS outages but slow to change; short = agile but more lookups. Lower the TTL
  a day or more before a migration (the old TTL must expire first), switch, then raise it.
  *(Savill)*
- **DNS is a single point of failure for everything.** Use an anycast authoritative provider
  or two providers; enable DNSSEC where supported. *(Savill)*
- **Plain DNS over UDP leaks and can be spoofed.** Defences are random transaction ID + source
  port (~2^32 combinations) and DNSSEC; DoH hides lookups from the ISP. *(Savill; Nasser)*
- **The name still matters after resolution.** SNI picks the certificate and backend on shared
  IPs and CDNs; you cannot "just use the IP". The apex can't be a plain CNAME, so use
  ALIAS/ANAME/CNAME flattening to put it behind a CDN. *(Savill)*
- **Geo-DNS steers by the resolver's location, not the user's.** A user on a distant ISP or
  public resolver can be sent to the wrong region; EDNS Client Subnet helps; anycast CDNs
  avoid the issue. Each extra subdomain (api., static.) buys independent routing and certs but
  costs a lookup and connection on cold start. *(Savill, Sam notes)*
- **HTTPS/SVCB DNS records** advertise h3 and carry ECH keys, letting browsers skip the
  first-visit h2 then upgrade dance. *(ByteByteGo; Harmoush notes)*

### TLS
- **A handshake buys four guarantees:** agreed algorithms (Hellos), a shared secret (ephemeral
  ECDHE, giving forward secrecy), server authentication (certificate plus a signature over the
  handshake), and tamper detection (Finished over the transcript, which defeats downgrades).
  *(Pound)*
- **TLS 1.3 is a free RTT.** It also encrypts everything after the Hellos, keeps client
  certificates private in mTLS, and derives separate keys per purpose so one compromise doesn't
  weaken the rest. *(Harmoush)*
- **0-RTT early data is replayable.** Allow it only for idempotent GETs of public content,
  never bookings, payments or writes. *(Harmoush; Greer; ByteByteGo)*
- **Never disable certificate validation** in apps "for testing"; it makes impostor servers
  trivial. *(Pound)* Pin only with a rotation plan *(Sam note)*; (note: with certificate
  lifetimes shrinking, see section 8, most consumer apps should not pin at all.)
- **mTLS for machine-to-machine trust you control** (your own services, partners that support
  it); in 1.3 the client certificate is encrypted. Budget for issuance and rotation. *(Harmoush)*
- (note: post-quantum hybrid key exchange, X25519MLKEM768, is on by default in Chrome,
  Firefox and Cloudflare as of 2026. It enlarges the ClientHello past one packet, which can
  break old middleboxes and badly written TLS-inspecting proxies.)
- **TLS protects the transport only.** Still sign and verify webhooks and use idempotency
  keys. *(Pound, Sam note)*

### Transport and congestion
- **Senders probe for capacity and back off on signals** (loss, delay, ECN). AIMD halves on
  triple duplicate ACK; a timeout resets the window to 1 MSS, so timeouts are expensive.
  CUBIC is the Linux default. *(Kurose 3.7)* (note: CUBIC actually cuts to 0.7 of the window,
  not half; the notes' "same decrease" is a simplification.)
- **Loss-based control misreads radio loss as congestion** and fills buffers; delay/model-based
  BBR keeps the pipe "just full". Consider BBR on servers you control that serve lossy mobile
  networks. *(Kurose 3.7)* (note: mainline Linux `bbr` is still BBRv1; BBRv3 is out-of-tree
  or in QUIC stacks. On managed CDNs and cloud LBs you don't choose, so measure instead.)
- **Congestion costs three ways:** queueing delay near full utilisation, capacity burned on
  retransmissions and duplicates, and upstream work thrown away downstream. In the limit,
  useful throughput goes to zero (congestion collapse). *(Kurose 3.6)*
- **Retries and timeouts are congestion control at the application layer.** n retries can
  cost n times the load for one useful result. Bound retries, use exponential backoff with
  jitter, retry budgets and circuit breakers; set timeouts above realistic p99; shed load at the
  edge before doing expensive work. *(Kurose 3.6, 3.7)*
- **Fairness is voluntary.** Build on transports with congestion control (TCP, QUIC), not raw
  UDP. *(Kurose 3.7)*
- **Paths are stateful.** NAT and carrier-grade NAT reap idle mappings; many mobile users
  share one IPv4, so IP-based rate limits misfire. Use keepalives or reconnection, and
  token/user-based limits. *(NAT tables: Nasser; the carrier-grade NAT consequences are helper
  extrapolations in the notes)*

### HTTP/3 and QUIC
- **QUIC folds transport and TLS 1.3 into one handshake over UDP**, adds per-stream delivery
  and connection IDs that survive Wi-Fi ↔ cellular switches. It ships over UDP because the
  network has ossified around TCP and UDP. *(Greer; ByteByteGo)*
- **Get HTTP/3 from the CDN or load balancer**, not your own origin, and always keep HTTP/2
  over TCP as fallback for networks that block UDP/443 (hotel, corporate). *(Greer)*

### CDNs and caching
- **Put a CDN in front of almost everything, even uncached traffic:** TLS ends near the
  user, the private backbone routes around congestion, it absorbs DDoS, fails over between
  regional origins, routes by path, logs at the edge and often cuts egress cost. *(Ginnivan)*
- **The cache key must cover every input the origin reads.** Unkeyed headers or cookies that
  change the response are cache-poisoning bugs. Anything that sets cookies or depends on auth
  is `private, no-store`. "Logged in as someone else" is a cached `Set-Cookie`. *(Ginnivan)*
- **Normalise before the cache, personalise after it.** Validate a JWT at the edge and pass
  only a coarse variant (tier, currency, locale) so there are a few cache entries, not one per
  user; set analytics cookies in the viewer-response hook. Edge code has four hook points:
  viewer request (normalise), origin request (redirects, migrations), origin response (image
  conversion, stored once), viewer response (per-user cookies). *(Ginnivan)*
- **Serverless behind no shield auto-scales into a DDoS bill.** The CDN absorbs the attack;
  premium tiers add cost protection. *(Ginnivan)*
- **Cache hard at the CDN, carefully in browsers.** You can purge a CDN, not users' browsers.
  Content-hashed filenames + `max-age=31536000, immutable`; `s-maxage`/`CDN-Cache-Control` for
  shared caches; `stale-if-error` to survive origin outages. *(Ginnivan)*
- **GET must never mutate state.** Caches swallow the side effect. POSTs must be idempotent.
  *(Ginnivan)*
- **Same-origin routing removes whole problems.** Route `/api/*` through the CDN to the API
  origin: no CORS, no preflight round trip. Serve runtime config from a path, not baked into the
  build. *(Ginnivan)*
- **Cost and hit ratio are reliability signals.** A ~600 KB polyfill and a config change that
  killed cache hits (Troy Hunt, ~AUD 4,500) both went unnoticed until the bill. *(Ginnivan)*

### Load balancing and layers
- **A load balancer can only act on what it can see.** L4: IPs/ports, per-connection,
  content-blind, holds no TLS keys, any protocol. L7: terminates TLS, routes per request by
  path/header, caches, rewrites, two connections with separate timeouts. *(Nasser — L4 vs L7)*
- **Long-lived HTTP/2, gRPC and WebSocket connections need L7 or client-side balancing**, or
  they pin load to whichever backend accepted them. *(Nasser — L4 vs L7)*
- **Health checks plus multiple backends turn a dead server into a non-event.** *(Nasser — L4
  vs L7)*
- **The client IP is lost behind proxies.** Pass it via X-Forwarded-For/Forwarded or the PROXY
  protocol and trust it only from your own LB. *(Nasser — L4 vs L7)*
- **Think in messages, measure in packets.** Design every API as messages that may be
  delayed, lost or duplicated. *(Kleppmann 1.2)*

---

## 4. Checklists

**Deploying a public site or API**
- [ ] Domain on HSTS preload; HSTS header served; no plain-HTTP first contact. *(Nasser)*
- [ ] Correct `Content-Type` plus `X-Content-Type-Options: nosniff` on every response. *(Nasser)*
- [ ] Anycast authoritative DNS (or two providers); DNSSEC if supported; CNAME flattening for
      the apex; TTL chosen per record (short for failover records, long for stable ones).
      *(Savill)*
- [ ] TLS 1.3 on; TLS 1.0/1.1 off; 1.2 limited to ECDHE + AES-GCM/ChaCha20-Poly1305; full
      certificate chain; session resumption. *(Pound; Harmoush)* (note: Pound's "OCSP
      stapling" is now mostly moot: Let's Encrypt ended OCSP in 2025. Automate ACME renewal.)
- [ ] 0-RTT either off or limited to GET/HEAD; idempotency keys on every mutating endpoint.
      *(Harmoush)*
- [ ] CDN in front, HTTP/3 enabled with HTTP/2 fallback. *(Ginnivan; Greer)*
- [ ] Cache headers set deliberately per route: hashed assets immutable; HTML short TTL plus
      `stale-if-error`; auth/cookie/personal routes `private, no-store`; cache key reviewed
      against every input the origin reads. *(Ginnivan)*
- [ ] `/api` same-origin via the CDN where possible; few distinct origins on the critical path;
      `preconnect` for the rest. *(Ginnivan; Nasser)*
- [ ] L7 entry with path routing, active health checks, client and server timeouts set
      separately, at least two backends. *(Nasser — L4 vs L7)*
- [ ] Rate limits keyed on user or token, not just IP. *(helper, from Nasser's NAT model)*
- [ ] Alerts on CDN hit ratio, egress cost and bundle size in CI. *(Ginnivan)*

**Calling an upstream (supplier) API**
- [ ] Pooled keep-alive client; no new TCP+TLS per call. *(Ben Eater)*
- [ ] Timeout above the supplier's measured p99; bounded retries with exponential backoff and
      jitter; retry budget; circuit breaker. *(Kurose 3.6)*
- [ ] Idempotency keys on bookings so a duplicate retry cannot double-book. *(Kurose 3.6)*
- [ ] Load shed at your edge (rate limits, bounded queues) before fan-out. *(Kurose 3.6)*
- [ ] mTLS or IP allow-lists planned with certificate rotation tooling if the partner needs it.
      *(Harmoush)*

**Mobile clients on poor networks**
- [ ] One long-lived HTTP/2 or HTTP/3 connection; an HTTP/3-capable client library (e.g.
      Cronet on Android, URLSession on iOS 15+). *(Greer, Sam note)*
- [ ] Keepalive or graceful reconnect for carrier-grade NAT. *(Nasser)*
- [ ] Payload budgets; images resized at the edge to AVIF/WebP at device width; ETags for cheap
      304s. *(Kleppmann 1.2; Ginnivan; ByteByteGo)*
- [ ] Client retries back off; writes queue safely and are idempotent. *(Kurose 3.6)*
- [ ] Chatty sequences (search then N detail calls) collapsed into one request. *(Kleppmann 1.2)*

---

## 5. Failure modes to hunt for in reviews

- One distant origin, tuned for CPU instead of RTT; a dozen third-party origins on the critical
  path; HTTP/1.1-era sharding or giant bundles; a new TCP+TLS connection per API call.
- Unbounded retries, no jitter, timeouts below p99 (or no timeout at all, see section 8).
- Mutating GETs; non-idempotent POSTs; 0-RTT accepted on writes.
- Caching `Set-Cookie`, auth-dependent or unkeyed-header responses; long browser `max-age` on
  unhashed filenames; no alert on cache-hit ratio or egress cost.
- DNS changes without lowering the TTL first; disabled certificate validation, pinning without
  rotation, missing intermediates, manual certificate renewal.
- IP-based rate limits against CGNAT users; L4 balancing of long-lived HTTP/2/gRPC/WebSocket
  traffic; no fallback when UDP/443 is blocked.

---

## 6. Where teachers disagree, and how to resolve it

- **L4 vs L7 security.** Nasser calls L4 more secure because it never holds the TLS key. The
  notes flag this as his opinion: L7 with WAF rules often improves security, and keys can live
  in HSM/keyless setups. Resolve: L7 at the edge for HTTP products (routing, observability,
  auth), L4 for non-HTTP protocols or very high throughput, and re-encrypt LB-to-backend.
- **One connection vs many.** HTTP/2's single connection is better in general, but on lossy,
  high-latency links one lost packet stalls all streams, so it can be no better than 1.1's six
  connections *(ByteByteGo)*. Resolve with HTTP/3, not by reviving sharding.
- **Long vs short TTL** *(Savill)*. Long for stable records, ~300 s (helper suggestion) for
  records you may fail over, and lower ahead of planned changes.
- **CUBIC vs BBR** *(Kurose)*. BBR is better on lossy mobile links but early versions were
  unfair to CUBIC (note: BBRv3 reduced this, but see section 3 on mainline Linux). Resolve: BBR on servers you control that serve
  mobile users; let the CDN choose at the edge.
- **0-RTT speed vs safety** *(Harmoush; Greer)*. Take the RTT only on idempotent GETs.
- **Aggressive vs patient timeouts** *(Kurose 3.6)*. Aggressive timeouts cut one request's
  tail but create duplicates exactly when the system struggles. Set them from measured p99.
- **Privacy vs visibility.** DoH and ECH hide names but remove visibility that admins and
  middleboxes rely on *(Nasser; Harmoush)*. For consumer products, favour privacy.
- **Running hot vs headroom** *(Kurose 3.6)*: keep headroom. **OSI vs TCP/IP** *(Nasser —
  OSI)*: the four-layer model matches reality; OSI is vocabulary for "how deep does this box look".

---

## 7. Applying this to Sam's work

- **Nigerian mobile users (Tereka, Trameter).** High RTT, radio loss, network switching and
  carrier-grade NAT. Biggest wins in order: CDN edge with a nearby PoP, TLS 1.3, HTTP/3 with
  fallback, few origins, small first payloads (~14 KB critical), edge-resized images,
  immutable hashed assets, user-based rate limits, idempotent writes.
- **Global travel users (Trameter).** Whole site and API behind a CDN, multiple regional
  origins with lowest-latency routing, `stale-if-error` on destination/catalogue pages.
  Personalised prices and availability are `private, no-store`, or normalised into a few
  cache-key variants (currency, locale) at the edge. Travellers on hotel Wi-Fi and captive
  portals need a healthy TCP fallback. *(Ginnivan; Greer)*
- **Supplier calls (Viator, RateHawk).** Pooled connections, p99-based timeouts, bounded
  jittered retries, circuit breakers, idempotency keys on bookings. A slow supplier must not
  become a self-made retry storm. *(Kurose 3.6; Ben Eater)*
- **Drive Button script on third-party blogs.** It is an extra origin on someone else's page,
  so every cold reader pays DNS + TCP + TLS for it. Serve it from a CDN with TLS 1.3 and
  HTTP/3, keep the script small, version content-hashed bundles as immutable, and give any
  stable loader URL a short TTL plus `stale-if-error` so fixes roll out and outages degrade
  gracefully. *(Nasser; Ginnivan)* (note: helper inference: since the blog can't route `/api`
  same-origin, keep widget API calls to CORS "simple" requests where possible so they avoid a
  preflight round trip, and keep them GET for cacheable data, never for writes. Section 8
  covers CSP, cookies and SSRF for the widget and its article fetcher.)
- **Mobile apps.** One long-lived connection, HTTP/3-capable client, keepalives, never
  disable certificate validation. *(Greer; Pound)*
- **Large data moves (GeoNames/OSM scale).** Bandwidth and egress dominate; co-locate storage
  and compute instead of shuttling across regions. *(Kleppmann 1.2)*

---

## 8. Not covered by the sources, but know this (reviewer additions, late 2026)

None of the 13 videos say these; they are the reviewer's practitioner knowledge. Verify
vendor specifics before quoting them.
- **Client timeouts are not on by default.** Python `requests` has no timeout unless you pass
  one; `aiohttp` defaults to 5 minutes total; `httpx` defaults to 5 s. Always set connect and
  read timeouts separately, pass an overall deadline down the call chain, honour `429` and
  `Retry-After`, and send an `Idempotency-Key` header on booking/payment POSTs.
- **Certificates are getting short-lived.** CA/Browser Forum rules cap public certificates at
  200 days from March 2026, 100 days from 2027 and 47 days by 2029; Let's Encrypt is moving
  from 90 to 45 days and ended OCSP in 2025. Only fully automated ACME renewal survives this;
  alert on expiry, add CAA records, and do not pin leaf certificates.
- **Streaming (LLM output, live prices, chat agents).** SSE or chunked HTTP through a CDN or
  proxy needs response buffering off, compression that flushes, heartbeats every ~15–30 s, and
  idle timeouts raised on every hop (CDNs and cloud LBs often cut idle connections at
  60–100 s). Clients must reconnect and resume (SSE `Last-Event-ID`).
- **Embedding a widget on others' sites (Drive Button).** Host blogs may run a CSP that blocks
  your origin, so publish the exact `script-src`/`connect-src` lines to add. Do not rely on
  third-party cookies (Safari and Firefox block them; use tokens or partitioned CHIPS cookies).
  Isolate UI in Shadow DOM; cache preflights with `Access-Control-Max-Age`; load `async`.
- **SSRF in anything that fetches a URL** (the Drive Button article fetcher, link previews,
  webhooks): resolve the name, block private, loopback, link-local and cloud-metadata ranges
  (169.254.169.254) after every redirect, pin the resolved IP for the request (DNS rebinding),
  and cap size and time.
- **Email DNS is part of the network.** Outreach from Riselist or Gombella domains needs SPF,
  DKIM and DMARC (Gmail, Yahoo and Microsoft enforce these for bulk senders since 2024–25);
  send bulk mail from a subdomain so a bad campaign cannot hurt the main domain.
- **Measure from real users, by country.** Lab tests from a laptop lie. Collect RUM (Core Web
  Vitals: LCP, INP, CLS at p75), add `Server-Timing` headers, and test with throttled mobile
  profiles from an African location. OpenTelemetry traces show which supplier call is slow.
- **Compression and hints.** Brotli for text at the edge (zstd is now supported by Chrome and
  Firefox); `stale-while-revalidate` alongside `stale-if-error`; Speculation Rules to prerender
  the likely next page; `fetchpriority=high` on the hero image.
- **Regional fragility.** West African subsea cable cuts (March 2024) slowed or cut Nigerian
  links for days. In-country CDN caches plus `stale-if-error`, and offline-first mobile writes,
  keep Tereka and Trameter usable when international transit fails.
- **Private by default.** Databases and internal services never get public IPs; use private
  networking (VPC, private links, WireGuard/Tailscale for admin), and DNSSEC only with
  provider-managed signing (a broken DNSSEC chain is a full outage). Publish AAAA records via
  the CDN so IPv6 clients avoid an extra NAT layer (Happy Eyeballs handles fallback).

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Meta — DNS taken offline by its own backbone (2021).** On 4 October 2021 a maintenance command meant to measure backbone
capacity disconnected every Meta data centre, and an audit-tool bug failed to stop it. Meta's DNS servers withdraw their BGP
routes when they cannot reach the data centres, so they vanished while still running (about 15:40 to 21:28 UTC). Internal tools
also relied on that DNS, so engineers went on site, and resolvers worldwide saw ~30x normal queries from retrying clients.
**Lesson:** DNS sits under everything (section 3); keep admin access, status page and runbooks off your own DNS and network.
Source: [Meta: details of the October 4 outage](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/); [Cloudflare's view](https://blog.cloudflare.com/october-2021-facebook-outage/)

**Slack — a DNSSEC rollout that could not be rolled back (2021).** On 30 September 2021, Slack's third attempt to sign slack.com
hit a Route 53 bug in NSEC answers for wildcard records; some resolvers (including 8.8.8.8) cached "no such record". Pulling
DNSSEC did not help because the parent .com zone tells resolvers to cache the DS record for 24 hours, and Terraform hid a key
warning. Under 1% of users lost Slack for 24 hours while Slack asked ISPs and public resolvers to flush caches.
**Lesson:** before any DNS change, list every TTL in the chain, including parent-zone ones you cannot lower, and test on a
domain shaped like production (wildcards, apex ALIAS); it backs section 8's "provider-managed DNSSEC only".
Source: [What happened during Slack's DNSSEC rollout](https://slack.engineering/what-happened-during-slacks-dnssec-rollout/)

**Fastly — one customer config took down the CDN (2021).** A bug shipped on 12 May 2021 sat dormant until a valid customer
configuration change on 8 June triggered it, and 85% of Fastly's network returned errors. Fastly detected it within one minute
and had 95% of the network normal within 49 minutes. **Lesson:** the CDN is itself a dependency, and `stale-if-error` cannot
help when the edge is the thing failing; for the Drive Button loader and Trameter's main site, keep a written plan B (a
short-TTL CNAME you can point at a second CDN or the origin). Source: [Fastly: summary of June 8 outage](https://www.fastly.com/blog/summary-of-june-8-outage)

**Uber — QUIC for riders on lossy mobile networks (2019).** Measuring production traffic in India, Uber saw p95 RTT ~725 ms,
p99 ~2,300 ms, ~3.5% average loss (~7% at stations and airports) and tail latency almost six times the median, and could not
tune TCP on users' phones. It moved its apps to QUIC through Cronet (under OkHttp on Android, with OkHttp as fallback) and cut
tail latency 10–30% at scale. **Lesson:** on Nigerian mobile (Tereka, Trameter), measure p95/p99 per carrier, not the median,
and take HTTP/3 from the edge with TCP fallback (section 3). Source: [Uber: employing QUIC to optimise app performance](https://www.uber.com/blog/employing-quic-protocol/)

**Stripe — idempotency keys make retries safe (2017).** Clients send a unique `Idempotency-Key` header with each mutating POST
and reuse the same key on retry, so the server recognises the repeat instead of charging twice. Retries back off roughly as 2^n
with random jitter to avoid thundering herds, and Stripe's Ruby library does this automatically. **Lesson:** this is the
supplier checklist in section 4 made concrete; store key and result for every Trameter booking and Tereka write, so a retry
after a timeout returns the first result. Source: [Stripe: designing robust APIs with idempotency](https://stripe.com/blog/idempotency)

**Netflix — Open Connect puts the bytes inside the ISP (2011 onward).** Built in 2011 and announced in 2012, Open Connect
places Netflix cache appliances inside ISP networks at no charge and fills them during off-peak hours. By 2016 they ran in close
to 1,000 locations, and close to 90% of traffic went over direct connections to residential ISPs. **Lesson:** the cheapest
round trip is the one that never leaves the user's network (section 2); for Trameter, precompute destination and catalogue data
off-peak and serve it from an edge near the user. Source: [Netflix: how we work with ISPs](https://about.netflix.com/en/news/how-netflix-works-with-isps-around-the-globe-to-deliver-a-great-viewing-experience)

**IXPN and Cloudflare Lagos — keeping Nigerian traffic in Nigeria (2018–2020).** Before local exchanges, about 99% of sites
used by Nigerians were hosted abroad. The Internet Exchange Point of Nigeria (founded 2006) helped raise local traffic from 30%
to 70% over eight years, with peering networks rising from 30 to 71 (2012–2020). In October 2018 Cloudflare opened Lagos,
connected to IXPN, "instead of serving Nigeria from Europe". **Lesson:** confirm your CDN has a Lagos PoP and that Nigerian
users actually land on it (check its PoP response header); with the 2024 cable cuts (section 8), in-country edge is resilience,
not just speed. Source: [Internet Society on Nigeria's IXPs](https://www.internetsociety.org/blog/2020/09/nigerias-ixps-enabling-better-connectivity-faster-internet-delivery-and-improving-internet-service/); [Cloudflare: Lagos](https://blog.cloudflare.com/lagos)

---

## 9. Where to look in `references/`

| File | What it covers |
|---|---|
| `net-1-nasser-savill-kurose-pound-harmoush-greer.md` | End-to-end "type google.com" journey (Nasser); DNS hierarchy, TTLs, poisoning, SNI (Savill); TCP congestion control, AIMD/CUBIC/BBR/ECN (Kurose 3.7); congestion costs and collapse (Kurose 3.6); TLS 1.2 handshake and cipher suites (Pound); TLS 1.3 changes, 0-RTT, mTLS, ECH (Harmoush); QUIC/HTTP/3 (Greer) |
| `net-2-bytebytego-ginnivan-nasser-eater-kleppmann.md` | HTTP/1 vs 2 vs 3 and head-of-line blocking (ByteByteGo); CDNs, cache keys, edge compute, incidents (Ginnivan, NDC Oslo 2023); L4 vs L7 load balancing with HAProxy (Nasser); TCP handshake and teardown in Wireshark (Ben Eater); OSI by example, NAT (Nasser); networks in distributed systems, latency vs bandwidth (Kleppmann 1.2) |
| `INDEX.md` | Every video with its line number |
