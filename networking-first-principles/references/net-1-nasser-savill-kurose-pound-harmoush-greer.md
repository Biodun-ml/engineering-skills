# net-1 — cross-cutting principles

1. **Latency is RTT count times RTT.** Before the first useful byte, a cold HTTPS visit pays DNS (1) + TCP (1) + TLS (2 in 1.2 / 1 in 1.3) + request (1). Cutting either the number of round trips or the length of each one is where speed comes from. [Nasser; Harmoush; Greer]
2. **Shorten the RTT by moving the handshake close to the user.** Terminate TCP/TLS/QUIC at a CDN edge near users, then reuse warm, pooled connections back to the origin. For high-RTT mobile users (Lagos to Europe is 150–300 ms) this matters more than server CPU or bandwidth. [Kurose 3.7; Pound; Harmoush]
3. **Cut the RTT count with modern protocols.** Use TLS 1.3 (1-RTT) everywhere and HTTP/3/QUIC (transport + TLS in a single RTT, 0-RTT on resume), with HTTP/2 over TCP as the fallback. [Harmoush; Greer; Nasser]
4. **0-RTT early data can be replayed.** Allow it only for idempotent GETs. Never allow it for bookings, payments or writes. Give every mutating endpoint an idempotency key anyway. [Harmoush; Greer]
5. **Every new origin costs a full DNS + TCP + TLS setup.** Keep the number of hostnames and third parties on the critical path low. Use `preconnect` for the ones you need. Reuse connections (HTTP/2/3 multiplexing instead of 6 parallel HTTP/1.1 sockets). [Nasser; Pound]
6. **DNS is a delegated hierarchy with caching (root -> TLD -> authoritative), and the TTL is your control knob.** Use long TTLs for speed and resilience. Lower the TTL well before a migration. Use an anycast authoritative provider. Debug with `dig +trace`. [Savill]
7. **The hostname still matters after DNS resolves.** SNI in the ClientHello picks the certificate and backend pool on shared IPs and CDNs. Raw IPs break TLS. Encrypted DNS (DoH) plus ECH is what hides the name. [Savill; Nasser; Harmoush]
8. **DNS over plain UDP can be spoofed.** Defences against cache poisoning are randomised transaction IDs and source ports plus DNSSEC. Plaintext DNS also leaks every domain a user visits to the ISP. [Savill; Nasser]
9. **First contact should never be plain HTTP.** Use HSTS plus the preload list to stop SSL stripping. Send correct Content-Type plus `nosniff` to stop MIME-sniffing attacks. [Nasser]
10. **A TLS handshake gives you four guarantees.** Agreed algorithms (Hellos), a shared secret (ephemeral ECDHE, for forward secrecy), server authentication (certificate + signature over the handshake) and tamper detection (Finished over the transcript). Disable TLS 1.0/1.1 and use AEAD suites only. Never skip certificate validation in apps. [Pound; Harmoush]
11. **TLS 1.3 encrypts almost the whole handshake and derives separate keys for each purpose.** This enables private client certificates in mTLS, ECH, and limits the damage if one key is compromised. Use mTLS for machine-to-machine trust you control. [Harmoush]
12. **Throughput is roughly cwnd / RTT, and new connections start in slow start.** Small responses are bound by RTT, not bandwidth. Keep critical first payloads around 14 KB compressed (IW10). Reuse warm connections. [Kurose 3.7]
13. **Loss-based congestion control (AIMD/CUBIC) mistakes radio loss for congestion and fills buffers.** Delay/model-based control (BBR) and ECN keep the pipe "just full". Consider BBR on servers that serve lossy mobile networks. [Kurose 3.7]
14. **Congestion costs three ways: queueing delay near full utilisation, capacity wasted on retransmissions and duplicates, and upstream work discarded downstream.** In the limit this is congestion collapse. Keep headroom on every queue or link. [Kurose 3.6]
15. **Retries and timeouts are congestion control at the application layer.** Bound retries, use exponential backoff with jitter, use retry budgets and circuit breakers, and set timeouts above p99. Otherwise a slow supplier becomes a self-inflicted retry storm. Shed load at the edge, before doing expensive work. [Kurose 3.6, 3.7]
16. **Fairness is voluntary.** Nobody polices it. Uncontrolled UDP senders or many parallel connections can starve well-behaved flows. Build on transports that have congestion control (TCP, QUIC), not raw UDP. [Kurose 3.7]
17. **Network paths are stateful (NAT, carrier-grade NAT).** Idle connections get reaped silently. Mobile clients need keep-alives or graceful reconnection. QUIC's connection IDs survive network changes. [Nasser; Greer]
18. **New protocols ship on top of what middleboxes already pass (UDP), because the network has ossified.** Always keep a fallback path (HTTP/2 over TCP) for networks that block UDP/443, such as hotel and corporate Wi-Fi. [Greer]

## Hussein Nasser — What happens when you type google.com into your browser and press enter? (Detailed Analysis) (https://www.youtube.com/watch?v=dh406O2v_1c)
**A single Enter press triggers a chain: URL-vs-search parse, protocol choice (HSTS), DNS over UDP through NAT, TCP handshake, TLS 1.3 + ALPN/SNI, HTTP/2 streams, then a cascade of sub-resource fetches, each step a round trip you pay for.**

- Mental models / first principles
  - Assume a cold machine (no cache, no history): every layer of caching is absent, so every round trip is visible. Real users on first visit (or a new phone, or cleared app) experience exactly this worst case.
  - Nothing application-level moves until DNS, TCP and TLS are done. "I still haven't sent a single byte of data" after DNS + TCP is the key insight: connection setup is pure latency overhead.
  - Every hop between client and internet is stateful (NAT tables in routers), which is why connection reuse matters and why long-lived idle connections can silently die.
- Mechanisms
  1. Typing: browser autocompletes from history, a local index, or sends keystrokes to the default search engine.
  2. Parse: decide "URL or search term".
  3. Protocol/port: bare `google.com` has no scheme. Old browsers defaulted to http:80, enabling SSL-stripping MITM. Browsers ship an **HSTS preload list**; if the domain is on it, go straight to https:443.
  4. DNS lookup chain: browser cache -> OS cache / hosts file -> (optionally DoH/DoT) -> UDP datagram to configured resolver on port 53 (ISP resolver via the router, or 1.1.1.1 / 8.8.8.8). Classic DNS is plaintext: the ISP/employer sees every domain even though HTTPS hides paths. DoH hides DNS inside normal HTTPS traffic (network admins dislike it because they lose visibility); DoT uses a dedicated port.
  5. Getting the packet out: destination not in local subnet -> frame addressed to the gateway's MAC (learned via ARP). Router does **NAT**: rewrites private source IP (10.0.0.2) to its public IP, records (private ip:port <-> public ip:port <-> destination) in the NAT table, reverses it on the response.
  6. TCP three-way handshake to the resolved IP:443 (new ephemeral source port, same ARP/NAT path).
  7. TLS 1.3 (one round trip): ClientHello carries key share (Diffie-Hellman), supported ciphers, **SNI** (which hostname, because one IP hosts many domains/certs), and **ALPN** (h2, h3...). Server picks cipher, computes the shared secret, returns ServerHello + the certificate matching the SNI. Both derive the same symmetric key; bulk data uses fast symmetric crypto.
  8. HTTP request: GET / with Host header, cookies, compressed headers (HPACK) as a binary HTTP/2 stream, encrypted, sent over the same TCP connection.
  9. Server side: likely a load balancer. L4 LB just forwards the byte stream to a backend; L7 LB terminates TLS, reads HTTP, routes.
  10. Response: headers (Content-Type, Set-Cookie) + body on streams; client decrypts and acts by Content-Type (parse HTML, render image, run JS).
  11. HTML parse discovers CSS/JS/images -> more GETs. With HTTP/2 each gets its own stream on one connection, in parallel. With HTTP/1.1 browsers open ~6 TCP connections per host instead.
- Decisions & trade-offs
  - HTTP/1.1 (6 parallel connections, each with its own handshake + slow start) vs HTTP/2 (one connection, multiplexed streams, header compression) vs HTTP/3/QUIC (HTTP/2 semantics over UDP, removes TCP handshake cost).
  - L4 LB (cheap, opaque, no TLS termination) vs L7 LB (terminates TLS, content-aware routing, more CPU and a trust boundary).
  - DoH (privacy) vs plain DNS (operator visibility/filtering).
  - HTTP/2 server push: server sends resources the client did not request. (note: push is effectively dead as of 2026; Chrome removed it in 2022. Use `103 Early Hints` and `<link rel=preload>` instead.)
- Rules of thumb / checklist
  - Get your domains on the HSTS preload list and serve HSTS headers, so first visits never touch plain HTTP.
  - Always send a correct `Content-Type` and `X-Content-Type-Options: nosniff`; missing types let browsers MIME-sniff and execute attacker-controlled content.
  - Count round trips: DNS (1) + TCP (1) + TLS 1.3 (1) + HTTP (1) = ~4 RTT before the first HTML byte on a cold visit; fewer with QUIC (TCP+TLS merged) and with cached DNS / resumed sessions.
  - Reduce the number of origins a page touches: each new hostname repeats DNS + TCP + TLS.
  - Cookies are sent on every request to the domain; keep them small, and serve static assets from a cookieless domain/CDN.
- Failure modes & gotchas
  - SSL stripping when first contact is HTTP (fixed by HSTS preload).
  - MIME sniffing attacks when servers omit Content-Type.
  - Proxies change the picture: with an HTTPS/CONNECT proxy, the TCP destination is the proxy, not the origin.
  - Downgrade attacks during cipher negotiation (TLS 1.3 adds protections).
  - (note: the teacher's description of DH as "merging two prime numbers" and the "three keys" is loose. In TLS 1.3, each side sends an ephemeral (EC)DHE public key share; the shared secret is computed from own private + peer public, then fed through HKDF. The certificate is used to sign the handshake (authentication), not to exchange keys. Also "QUIC" is no longer an acronym; HTTP/3 was standardised in 2022 as RFC 9114.)
- Relevance to Sam
  - For Trameter/Tereka on Nigerian mobile networks with 150-300 ms RTTs, a cold page load spends ~1 s just on setup before any HTML. Mitigations: CDN edge close to users (Lagos/Johannesburg PoPs) to shorten RTT, HTTP/3 enabled, TLS 1.3 only, few third-party origins, `preconnect` for the API host, long DNS TTLs on stable records.
  - Use an L7 load balancer/CDN that terminates TLS near the user, then reuses warm connections to the origin.
  - Mobile carriers use carrier-grade NAT; idle connections get reaped by NAT timeouts, so apps need keep-alives or graceful reconnect.
  - Ship HSTS (with preload) and nosniff on every Trameter/Tereka domain from day one.

## John Savill — How DNS Works (https://www.youtube.com/watch?v=Ah7fYex6Ups)
**DNS is a distributed hierarchy (root -> TLD -> authoritative) walked by a recursive resolver and cached at every level by TTL; the name still matters after resolution because TLS/SNI and CDNs route by hostname, not IP.**

- Mental models / first principles
  - Problem: humans remember names, machines route by IP; IPs change, and one service sits behind many IPs. DNS is the indirection layer that decouples a stable name from changing infrastructure. (Reverse zones map IP -> name.)
  - No single database could hold every record, so authority is delegated down a tree. Each level only knows who is responsible for the next level.
  - Anatomy of `www.youtube.com.`: implicit trailing dot = root; `com` = TLD (generic, sponsored like gov/mil, country-code like uk); `youtube` = second-level; `youtube.com` = the domain; `www` = subdomain/host; the whole thing = FQDN. `youtube.com` with nothing in front is the **zone apex**.
- Mechanisms
  - Client has configured DNS servers (corporate: AD domain controllers; home: router/ISP; or public resolvers). These are **recursive resolvers**; they may also be authoritative for their own zones.
  - A cold resolver knows only the **root hints**: 13 named root server identities (a–m.root-servers.net), each with one IPv4 + IPv6 address. The limit of 13 came from fitting the referral into a small UDP DNS packet. Operators include Verisign, NASA, US DoD, ICANN.
  - Walk demonstrated with `nslookup -type=ns`: root -> "I don't know www.youtube.com, but here are the `com` nameservers" (referral) -> gTLD server -> "here are youtube.com's nameservers" (Google's ns*.google.com) -> authoritative server -> answer.
  - The answer was a **CNAME** (www.youtube.com aliases to a Google-owned name) pointing to many A records. Servers rotate the order of returned records each time to spread load (round-robin).
  - Results cached at the resolver and in the client's OS cache (`ipconfig /displaydns`, `Get-DnsClientCache`) for each record's **TTL**. A warmed resolver already holds TLD NS records (com, net, akamai...), so most lookups skip the upper levels.
  - Resolvers can **forward** instead of recursing (e.g., to the ISP or Azure DNS, which can also resolve private zones), and do **conditional forwarding** per domain.
- Why IP alone is not enough
  - Browsing to `https://<ip>` fails: certificate names contain hostnames, not IPs, so validation breaks; and the same IP fronts many sites (his demo landed on Google, not YouTube). www.youtube.com and studio.youtube.com shared IPs.
  - TLS ClientHello carries **SNI** (the hostname) right after the TCP handshake, before any HTTP; the server/CDN uses it to choose certificate and backend pool. HTTP Host header arrives too late because it is inside the encrypted session.
- Decisions & trade-offs
  - Recurse yourself (independence, more work/latency on cold cache) vs forward to a big upstream (shared hot cache, dependence on upstream).
  - Long TTL (fewer lookups, faster, resilient to DNS outages; slow failover/migration) vs short TTL (agile, more queries, more exposure to resolver latency). Attackers also abuse long TTLs in poisoning.
  - Apex vs www: apex cannot be a plain CNAME in standard DNS, so providers offer ALIAS/ANAME/CNAME-flattening records to serve the apex from a CDN.
- Failure modes & gotchas
  - **DNS cache poisoning** (Kaminsky-style): DNS is UDP and stateless; attacker triggers a lookup at a shared resolver then floods forged responses guessing the 16-bit transaction ID. With sequential IDs this was easy; a forged answer with a huge TTL poisons everyone using that resolver (phishing, malware). Fixes: random transaction ID + random source port (~2^32 combinations), and **DNSSEC** (signed records validated through a chain of trust).
  - Short names resolve internally only because a search suffix is appended; adding a trailing dot disables that and "breaks" them. Classic source of works-on-my-machine bugs.
  - Getting DNS wrong breaks TLS: you cannot "just use the IP".
  - (note: the CNAME target and IPs he shows were specific to the recording date. Also, as of 2026 most root/TLD servers are anycast: each of the 13 identities is actually hundreds of instances worldwide, including in Lagos, which is why root lookups are fast.)
- Rules of thumb
  - Know your record chain: `dig +trace` (or nslookup per level) is the debugging tool for "works for me, not for users".
  - Before a migration, lower TTL a day or more ahead (old TTL must expire first), switch, then raise it back.
  - Use at least two authoritative DNS providers or an anycast provider with strong SLA; DNS is a single point of failure for everything.
  - Enable DNSSEC where the registrar/provider supports it; always use hostnames + valid certs, never raw IPs.
- Relevance to Sam
  - Trameter's global users hit whatever resolver their ISP/carrier gives them (Nigerian carriers' resolvers can be slow or flaky). Use an anycast authoritative DNS (Cloudflare, Route 53, NS1) so the authoritative hop is near everyone, and keep TTLs moderate (e.g., 300 s for records you might fail over, hours for stable ones).
  - CDNs route by SNI/hostname, and geo-DNS can steer users to the nearest region; know that ISP resolvers far from the user can mis-steer them (EDNS Client Subnet helps).
  - Use CNAME-flattening for apex domains (tereka.com, getriselist.com) served from a CDN.
  - Separate subdomains (api., static., app.) give independent routing, certificates and caching policies, but each costs an extra DNS lookup + connection on cold start.

## Jim Kurose — 3.7 TCP Congestion Control (https://www.youtube.com/watch?v=cIHiSR4j3g4)
**TCP senders probe for the fastest loss-free rate by growing a congestion window and backing off on congestion signals (loss, delay, or ECN marks); this end-to-end scheme has kept the internet stable for 35+ years.**

- Mental models / first principles
  - History: in the 1980s, before congestion control, the internet saw **congestion collapse** (more offered load, less useful throughput). Van Jacobson's 1988 paper introduced the scheme still in use while traffic grew more than a billion-fold.
  - TCP is **end-to-end**: routers do not tell senders their rate; senders infer congestion from loss (classic), RTT inflation (delay-based) or router marks (ECN).
  - Sender's job = find the fastest rate with no loss, then keep probing because capacity changes (his analogy: a child asking for "just a bit more" until told no).
  - Only the **bottleneck link** matters; once it is saturated, sending faster adds queueing delay and loss, not throughput.
- Mechanisms
  - **Congestion window (cwnd)** limits unacknowledged bytes in flight. Throughput ~ cwnd / RTT bytes per second. So for a fixed window, higher RTT = lower throughput: the same window gives half the speed at double the RTT.
  - **AIMD**: on each RTT without loss, cwnd += 1 MSS (additive increase); on loss detected by **triple duplicate ACK**, cwnd halves (multiplicative decrease). Produces the sawtooth.
  - On **timeout** (worse signal: nothing is getting through), cwnd resets to 1 MSS.
  - **Slow start**: new connection starts at a small window and **doubles every RTT** (exponential, not slow). Switches to congestion avoidance (linear) when cwnd reaches **ssthresh**, which is set to half the cwnd at the last loss.
  - Why additive increase: stability. AIMD has been shown to be a distributed asynchronous optimisation algorithm that converges to fair, efficient rates.
  - **TCP CUBIC**: same decrease, different increase. Remembers W_max (window at last loss); grows as a cubic function of time to a target time: fast when far below W_max, cautious near it, then probes beyond. Higher average throughput than AIMD; default in Linux; roughly half of top-5000 web servers ran it at the time of the lecture.
  - **Delay-based control**: measure RTT_min (uncongested). If cwnd/RTT_measured is close to cwnd/RTT_min, path is uncongested so grow; if throughput falls short (RTT inflating from queueing), shrink. Goal: "keep the pipe just full, no fuller", avoiding filling router buffers. **BBR** (Bottleneck Bandwidth and RTT) from Google replaced CUBIC on Google's inter-datacenter network and is deployed on Google/YouTube front ends.
  - **ECN**: congested router sets bits in the IP header; receiver echoes via the ECE flag in TCP ACKs; sender halves cwnd as for a loss, without any packet actually being dropped. Mechanism is standardised, but the policy of when a router marks is operator-configured.
- Fairness
  - Definition: K flows sharing a bottleneck of rate R each get R/K on average.
  - Two-flow phase diagram: equal additive increases move along a 45-degree line; halving moves toward the origin, shrinking the gap. AIMD converges to the fair share from any starting point.
  - Not enforced by anyone ("no internet police"). A UDP app with its own reliability but no congestion control would grab bandwidth from TCP flows. Browsers opening multiple parallel connections to one server also take more than a fair share.
- Decisions & trade-offs
  - Loss-based (CUBIC): fills buffers, causes bufferbloat/latency on deep-buffered links, misreads random wireless loss as congestion. Delay/model-based (BBR): lower latency, better on lossy links, but can be unfair to CUBIC flows (note: BBRv1 was notably unfair; BBRv3 in 2023–2025 reduced this. As of 2026 BBR variants carry a large share of internet traffic, and QUIC stacks let you choose CUBIC or BBR per connection in user space).
  - ECN needs both ends and the path to cooperate; L4S (2023+ RFCs 9330–9332) builds on ECN for very low queueing latency (note: newer than the lecture).
- Rules of thumb
  - Throughput <= cwnd/RTT, and for loss-based TCP roughly proportional to MSS / (RTT * sqrt(loss rate)) (Mathis formula). Cutting RTT (edge servers) and loss helps more than adding server bandwidth.
  - New connections start slow: short transfers (API responses, small pages) finish while still in slow start, so they are RTT-bound, not bandwidth-bound. Reuse warm connections; raise the initial window (Linux default IW10 = ~14 KB); keep critical first responses under ~14 KB.
  - Servers serving lossy mobile networks: consider BBR (`net.ipv4.tcp_congestion_control=bbr` with `fq` qdisc).
- Failure modes & gotchas
  - Congestion collapse if many senders ignore congestion signals (e.g., aggressive UDP blasting, aggressive retry storms at the app layer have the same shape).
  - Timeouts are expensive: back to cwnd = 1 MSS.
  - Wireless/mobile loss is not always congestion; loss-based TCP halves anyway, crushing throughput on flaky radio links.
- Relevance to Sam
  - Nigerian mobile users face high RTT (often 100–300 ms to European servers), random radio loss and variable bandwidth: exactly where loss-based TCP underperforms. Serve from nearby edges (shorter RTT = faster slow start), enable BBR on origin/edge servers you control, and prefer HTTP/3 (QUIC) which handles loss better per stream.
  - Keep API payloads small and the first page bundle under ~14 KB compressed where possible, so it arrives in the first round trip.
  - The same principle applies in app design: client retry logic should back off (exponential backoff + jitter) like TCP, or a supplier outage turns into a self-inflicted retry storm.

## Jim Kurose — 3.6 Principles of Congestion Control (https://www.youtube.com/watch?v=Fm92xvIp6JY)
**Congestion is many senders collectively overloading a shared link; its costs are queueing delay, wasted retransmissions, and upstream work thrown away downstream, which in the limit drives useful throughput to zero (congestion collapse).**

- Mental models / first principles
  - Congestion vs flow control: flow control matches one sender to one receiver's buffer; congestion control is about the aggregate of many senders vs a shared network link. Kurose calls it a top-five networking problem.
  - When packet arrival rate approaches a link's transmission rate R, queues grow and delay rises sharply (queueing theory: delay blows up as utilisation approaches 1). When buffers fill, packets drop.
  - Distinguish **lambda_in** (original application data rate = goodput demand), **lambda_in'** (offered load including retransmissions) and **lambda_out** (delivered throughput). Congestion widens the gap between lambda_in' and lambda_out.
- Mechanisms: four idealised-to-realistic scenarios (two flows through a router with link rate R)
  1. **Infinite buffers**: no loss; throughput tracks sending rate up to R/2 per flow, but delay explodes as rate nears R/2. Cost: latency even with perfect delivery.
  2. **Finite buffers, perfect knowledge** (sender only sends when space exists): no loss, throughput = demand, still delay near capacity.
  3. **Finite buffers, retransmitting only truly lost packets**: at high load a growing share of capacity carries retransmissions; max goodput falls below R/2. n transmissions of one packet consume n times resources for one unit of goodput.
  4. **Premature timeouts**: delayed (not lost) packets get retransmitted too; receiver gets duplicates; goodput drops further.
  5. **Multi-hop** (4 flows, 2 routers each): a packet that crosses hop 1 and is dropped at hop 2 wasted hop-1 bandwidth and buffer. As senders push harder, first-hop traffic crowds out second-hop traffic at every router and end-to-end throughput for all flows tends to **zero**: congestion collapse.
- Two approaches to control
  - **End-to-end**: network gives no explicit help; sender infers congestion from loss (timeout, triple dup ACK) or rising RTT. Original TCP/IP approach, still required.
  - **Network-assisted**: routers explicitly signal congestion (e.g., ECN bits, or rate hints), possibly before loss/heavy delay. Modern TCP combines it with end-to-end control.
- Decisions & trade-offs
  - Running links near 100% utilisation maximises throughput on paper but buys large delay and loss; target headroom.
  - Aggressive timeouts reduce tail latency for an individual request but cause spurious retransmissions that inflate load exactly when the system is struggling.
  - Bigger buffers reduce loss but add delay (bufferbloat); smaller buffers drop more.
- Rules of thumb
  - Work done before a request is dropped is waste. Shed load early (at the edge/ingress), not deep in the pipeline after expensive work.
  - Retries multiply load: n retries = up to n times the cost for the same useful result. Cap retries, add exponential backoff with jitter, use retry budgets.
  - Set timeouts above realistic tail latency (with adaptive RTT estimates), or you create duplicates.
  - Watch utilisation: past ~70–80% on any queue/link, latency rises nonlinearly.
- Failure modes & gotchas
  - Congestion collapse (observed on the 1980s internet).
  - Premature timeouts producing duplicate deliveries: receivers must be idempotent/dedupe.
  - Multi-hop waste: drops late in a chain are the most expensive.
- Relevance to Sam
  - These principles apply directly to Trameter's application layer: a search fans out to suppliers (Viator, RateHawk, etc.). If a supplier slows, naive clients time out and retry, multiplying load on an already congested supplier (scenario 3/4 at app level) and wasting the upstream work already done (scenario 5). Use timeouts tuned to supplier p99, bounded retries with jitter, circuit breakers, and idempotency keys on booking calls so duplicate requests cannot double-book.
  - Admission control at the edge (rate limits, queues with max length) is cheaper than dropping mid-pipeline.
  - On congested Nigerian mobile networks, apps that retry aggressively make their own experience worse; design clients with backoff and offline-friendly queuing.

## Mike Pound (Computerphile) — TLS Handshake Explained (https://www.youtube.com/watch?v=86cQJ0MMses)
**The TLS 1.2 handshake, read through its cipher suite, delivers four things in two round trips: agreed algorithms, a shared secret (ECDHE), server authentication (certificate + signature), and tamper detection (Finished messages over the whole transcript).**

- Mental models / first principles
  - Almost all of TLS's security lives in the handshake; bulk encryption afterwards is the easy part.
  - Teaching choice: learn 1.2 first because each step is explicit, then understand 1.3 as a set of deltas.
  - A **cipher suite** string names every component. Example: `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` =
    - ECDHE: elliptic-curve Diffie-Hellman, *ephemeral* (fresh keys per connection) for key exchange;
    - RSA: how the server authenticates (certificate key + signature);
    - AES-128-GCM: symmetric bulk cipher, key size, mode (authenticated encryption);
    - SHA256: hash used in key derivation (PRF) and MACs.
  - Four goals and where each is met: (1) agree what to use -> Hellos; (2) shared secret -> key exchange messages; (3) authenticate server -> Certificate + signature; (4) no tampering/replay -> randoms + Finished.
- Mechanisms (TLS 1.2, after the TCP handshake)
  1. **ClientHello**: max supported TLS version, a client random (anti-replay, fresh key material), list of cipher suites (as short numeric IDs).
  2. **ServerHello**: server chooses version (e.g., downgrades to 1.2 if that is its max), one cipher suite per its preference config, server random. No overlap -> TLS alert, connection fails.
  3. **Certificate**: server's X.509 cert with its public key; client validates the chain up to a trusted CA.
  4. **ServerKeyExchange**: (EC)DH parameters (curve / generator+prime) + server's DH public value + a **digital signature** over the handshake data so far, made with the private key matching the cert. Pound calls this the most important message: it proves the server holds the private key, so it is not an impostor.
  5. **ServerHelloDone**.
  6. **ClientKeyExchange**: client's DH public value (client normally sends no certificate on the web).
  7. Both compute the **pre-master secret** from DH, combine with both randoms -> **master secret** -> all session keys.
  8. **ChangeCipherSpec** + encrypted **Finished** (hash of all handshake messages) from client, then the same from server. If an attacker altered anything (e.g., forced a lower version), the transcripts differ, Finished fails, connection aborts. Early SSL lacked this.
  - Cost: **2 RTTs** for TLS 1.2 (on top of TCP's 1). At 200 ms RTT, ~400 ms just for TLS. TLS 1.3 needs 1 RTT.
- Session lifetime
  - One TLS connection is reused for many resources (HTML, images) on the same host; third-party hosts (ads, CDNs) each need their own handshake.
  - **Session resumption** (server-configured) avoids full handshakes on return visits, saving certificate verification CPU and RTTs.
  - Long sessions may rekey periodically. Ephemeral DH gives **perfect forward secrecy**: stealing the server's long-term key later does not decrypt recorded past sessions.
  - Mixed content warnings: page over HTTPS loading some resource over HTTP.
- Decisions & trade-offs
  - TLS 1.0/1.1 are deprecated. 1.2 configured with only ECDHE + AEAD suites is nearly as secure as 1.3, just slower to handshake. 1.3 also removed many weak options.
  - Server chooses the suite: your server config, not the client, decides security level, so order suites deliberately.
  - Static RSA key exchange (not in this suite, but common in old configs) lacks forward secrecy; prefer ECDHE.
- Rules of thumb / checklist
  - Disable TLS 1.0/1.1; enable 1.3; for 1.2 allow only ECDHE + AES-GCM/ChaCha20-Poly1305 suites.
  - Enable session resumption (tickets) and OCSP stapling to cut handshake latency/CPU.
  - Serve full certificate chains (missing intermediates break some mobile clients).
  - No mixed content; set HSTS.
- Failure modes & gotchas
  - Downgrade attacks (manipulating Hellos) are what Finished-message transcript checks defend against.
  - Impostor servers if certificate/signature checks are skipped (common bug in mobile apps that disable cert validation "for testing").
  - (note: the transcript ends with an unrelated spliced fragment about Heartbleed-style over-read; it is not part of this lecture. Also, as of 2026, TLS 1.3 is the large majority of web connections, and post-quantum hybrid key exchange (X25519+ML-KEM, "X25519MLKEM768") is on by default in Chrome, Firefox and Cloudflare; it enlarges ClientHello, which can trip old middleboxes.)
- Relevance to Sam
  - On a 200–300 ms mobile path from Lagos to a European origin, TLS 1.2 alone adds ~0.5 s. Terminate TLS at a CDN edge near users (Lagos/Johannesburg PoPs) and serve TLS 1.3 so it costs 1 short RTT; edge-to-origin uses warm pooled connections.
  - Keep the number of distinct third-party origins small (analytics, fonts, supplier widgets on Drive Button pages): each is another DNS + TCP + TLS.
  - In mobile apps (Tereka, Trameter) never disable certificate validation; consider certificate pinning only with a rotation plan (pinning outages are a classic self-inflicted incident).
  - Payments/bookings: TLS protects transport only; still sign/verify webhooks and use idempotency.

## Ed Harmoush (Practical Networking) — TLS 1.3 Handshake: many changes from prior versions (https://www.youtube.com/watch?v=JA0vaIb4158)
**TLS 1.3 changes the handshake in four ways: 1-RTT (and optional 0-RTT) setup, almost everything after the Hellos encrypted, client certificates always encrypted in mutual TLS, and a key schedule that derives many cryptographically separated keys.**

- Mental models / first principles
  - Count round trips, not messages. Messages sent back-to-back by the same side ride in the same flight, so the "4 messages vs 3 messages" comparison hides the real gain.
  - Time to first byte (TTFB) on a cold HTTPS visit = DNS + TCP + TLS + HTTP request. Client-sent messages piggyback: the TCP final ACK and the ClientHello leave together.
- Mechanisms
  1. **Round trips**
     - TLS 1.2: 2 RTT handshake. Cold TTFB = 5 RTT (DNS 1, TCP SYN/SYN-ACK 1, ACK+ClientHello -> server flight 1, client key exchange/Finished -> server Finished 1, HTTP GET -> response 1).
     - TLS 1.3: ClientHello (with key share) -> ServerHello + 4 encrypted records (EncryptedExtensions, Certificate, CertificateVerify, Finished); the server could even send app data right then. Client Finished + HTTP request go together. Cold TTFB = 4 RTT: a 20% cut just by upgrading.
     - **0-RTT / early data**: on resumption, client sends encrypted application data inside the first flight with ClientHello. Has security caveats (see below).
  2. **Encrypted handshake**: only ClientHello and ServerHello are plaintext; certificates and extensions are encrypted. This is what makes **encrypted SNI / ECH (Encrypted Client Hello)** meaningful: in 1.2, hiding SNI was pointless because the server certificate came back in clear text and revealed the site. Chicken-and-egg: you need keys before the handshake to encrypt the ClientHello; one idea was publishing keys in DNS. (note: this is now resolved. As of 2026 ECH is standardised by the IETF, keys are published in DNS HTTPS/SVCB records, and Chrome, Firefox and Cloudflare support it by default. Requires DoH/encrypted DNS to be meaningful, since plaintext DNS still leaks the name.)
  3. **Mutual TLS**: server sends CertificateRequest; client replies with Certificate + CertificateVerify. In 1.3 the client cert is always encrypted; in 1.2 it went in clear text, leaking names, emails, device IDs that client certs often contain.
  4. **Key schedule**: TLS 1.2 derived one long key block and sliced it into client/server encryption and HMAC keys (+ IVs): 4–6 "keys" from one string. TLS 1.3's HKDF-based key schedule derives separate keys per purpose: handshake traffic, application traffic, early data, resumption secret, etc. (~11+), with cryptographic separation so compromise of one does not weaken others.
- Decisions & trade-offs
  - 0-RTT: saves a full RTT on returning visits, but early data is **replayable** (no server-fresh random has been mixed in yet) and lacks forward secrecy with respect to the resumption key. Only allow it for idempotent, safe requests (GET of public content), never for POSTs like "book this trip" or "transfer money". Servers often reject or limit it; CDNs typically only accept 0-RTT for GET/HEAD.
  - mTLS: strong service/device identity (good for B2B supplier APIs, internal service mesh), at the cost of certificate issuance/rotation operations.
  - ECH improves privacy but removes SNI visibility that enterprise firewalls and some CDNs/middleboxes relied on.
- Rules of thumb
  - Enable TLS 1.3 everywhere you terminate TLS; it is a free ~1 RTT win on every new connection.
  - If enabling 0-RTT, gate it to idempotent methods and add replay protection on the server; make all mutating endpoints idempotent with keys anyway.
  - Use mTLS for machine-to-machine trust where you control both ends (e.g., webhooks between your own services, partner integrations that support it).
  - Measure TTFB as RTT count x RTT; reducing RTT (edge proximity) and RTT count (TLS 1.3, QUIC, connection reuse) both matter.
- Failure modes & gotchas
  - Replay attacks via 0-RTT early data on non-idempotent endpoints.
  - Privacy leaks from plaintext SNI and (in 1.2) plaintext certificates; client cert leaks in 1.2 mTLS.
  - Middleboxes that inspect handshakes break when more of it is encrypted (TLS 1.3 deployment used "middlebox compatibility mode" to look like 1.2 resumption for this reason).
- Relevance to Sam
  - For a Lagos user at 250 ms RTT to an origin in Europe: TLS 1.2 cold TTFB ~1.25 s of pure waiting vs ~1.0 s with 1.3, ~0.75 s with QUIC, and much less if TLS terminates at a nearby edge. Returning users with 0-RTT on cached GETs (destination pages, static content) feel near-instant.
  - Never let Trameter booking, Tereka writes, or Riselist payment endpoints accept 0-RTT early data; idempotency keys on all POSTs.
  - Supplier integrations (Viator, RateHawk) may support or require mTLS or IP allow-lists for B2B; plan certificate rotation tooling.

## Chris Greer — How QUIC Works: Intro to the QUIC Transport Protocol (https://www.youtube.com/watch?v=HnDsMehSSY4)
**QUIC folds transport setup and TLS 1.3 into one handshake over UDP, saving at least one round trip versus TCP+TLS (and all of it on 0-RTT resumption), while re-implementing reliability, flow control and loss recovery in user space.**

- Mental models / first principles
  - TCP has dominated for ~40 years; QUIC v1 (RFC 9000, 2021) is the first serious new transport for the web. It already carried YouTube, Facebook and mobile apps such as Uber at recording time.
  - Round trips are cheap when the server is a few ms away and painful across oceans: the same handshake count costs far more for distant users.
  - "QUIC" is a name, not an acronym.
- Mechanisms
  - **TCP + TLS 1.3 + HTTP/2**: SYN / SYN-ACK / ACK (1 RTT, still unencrypted) -> ClientHello / ServerHello+cert+Finished (1 RTT) -> H2 GET / response (1 RTT). TTFB >= 3 RTT after DNS, assuming no loss.
  - **QUIC + HTTP/3**: no TCP handshake. The client's first (Initial) packet already carries the TLS ClientHello; the server replies with ServerHello, certificate and Finished (possibly several packets in quick succession, still one RTT); then an **HTTP/3** GET and response. TTFB >= 2 RTT: at least one RTT faster.
  - **0-RTT**: if client and server talked recently, cached parameters let the client send an encrypted request in its very first packet and get the response within one RTT total.
  - QUIC runs over UDP but is reliable: retransmission, flow control and loss recovery live inside QUIC. TLS 1.3 is built in, not layered on top.
  - Why UDP rather than a new IP protocol: every OS kernel and middlebox already passes UDP. A new protocol number would need years of OS, firewall and NAT updates (ossification). UDP lets QUIC ship in user space and evolve at app speed.
  - Visible in Wireshark as UDP/443 traffic, mostly encrypted.
- Beyond the video (context worth knowing, not covered by the teacher)
  - Independent streams: a lost packet stalls only its own stream, removing TCP's transport-level head-of-line blocking that hurts HTTP/2 on lossy links.
  - **Connection migration**: connections are identified by connection IDs, not the IP/port 4-tuple, so a phone switching Wi-Fi -> mobile data (or a NAT rebinding) can keep the same connection.
  - Congestion control is pluggable per app (CUBIC or BBR), since it is in user space.
  - Costs: more CPU per byte than kernel TCP (less hardware offload), UDP sometimes blocked or rate-limited on corporate networks, so browsers race/fallback to TCP. Servers advertise HTTP/3 via `Alt-Svc` header or DNS HTTPS records.
  - (note: as of 2026 HTTP/3 is supported by all major browsers and CDNs and carries roughly a third of web traffic on major CDNs; the "new player" framing is outdated.)
- Decisions & trade-offs
  - Enable HTTP/3 at your CDN/edge (usually one toggle) but keep HTTP/2 over TCP as fallback.
  - 0-RTT carries the same replay risk as TLS 1.3 early data: restrict to idempotent requests.
  - Running QUIC yourself at origin is rarely worth it; get it from the CDN or load balancer.
- Rules of thumb
  - Count handshake RTTs per connection: TCP+TLS1.2 = 3, TCP+TLS1.3 = 2, QUIC = 1, QUIC 0-RTT = 0 (before the request RTT).
  - Allow UDP/443 outbound in any network you control; verify HTTP/3 with browser devtools (Protocol column "h3") or curl `--http3`.
- Relevance to Sam
  - QUIC is built for Sam's users: Nigerian mobile users on high-RTT, lossy links who switch between Wi-Fi and cellular and sit behind carrier NAT. Turning on HTTP/3 at the CDN for Trameter, Tereka and Riselist sites is one of the cheapest big latency wins.
  - For mobile apps, use an HTTP client that supports HTTP/3 (e.g., Cronet on Android, URLSession on iOS 15+) to get migration and fewer stalls when the network changes mid-booking.
  - Travellers abroad on roaming/hotel Wi-Fi hit captive portals and UDP blocks; fallback to TCP must stay healthy.

