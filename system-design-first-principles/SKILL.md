---
name: system-design-first-principles
description: System design and resilience playbook from 29 talks (Netflix, AWS/Brooker, Facebook, Twitter, Shopify, WhatsApp, Discord, Instagram, Zerodha, Uber, Kleppmann, Hello Interview). Use when designing, scaling or reviewing any system, booking or payment flow, feed, search, pipeline or failure plan.
---

# System design from first principles

This skill turns 29 talks into working judgment for designing large, resilient systems and for
borrowing what real companies learned the hard way. It holds a design procedure, the building
blocks and when to use them, resilience patterns, one case file per company, worked designs for
Sam's products, and review checklists. `references/` (when present) holds detailed notes for
every video, each credited to its teacher.

Use it whenever Claude designs or reviews how a product's parts fit together, even if nobody says
"system design": a booking flow, supplier integration, search, a feed or notifications, a batch or
AI pipeline, a migration, caching, a new service, a launch spike, or "what happens when X is down?".
The goal is a world-class product; design for what the product needs, not for any one laptop or
budget. Cross-reference `backend-first-principles` (APIs, databases, queues in depth) and
`production-ops-first-principles` (deploys, SLOs, alerting, incidents) instead of repeating them.

**How to use it**
1. Follow the design procedure (section 1) for any new system or major feature.
2. Pick building blocks from section 2, then run the resilience patterns (section 3) and the
   checklists (section 6) against the design.
3. When a problem resembles a known company's, read its case file (section 4) and copy the lesson,
   not the scale.
4. If a `references/` folder sits next to this file, use it for depth. `references/INDEX.md`
   lists every video with its line number, or run `grep -n -i "keyword" references/*.md`. Each
   section ends with "Relevance to Sam" (Trameter travel booking over Viator/RateHawk plus the
   Drive Button; Tereka, a mobile-first money planner for Nigerians; Riselist; GeoNames/OSM/GTFS
   data). "(note: …)" lines and "Relevance to Sam"/"For Sam" parts are helper additions, not the
   speaker's words. If `references/` is missing, clone the private repo
   `Biodun-ml/engineering-skills` (folder `system-design-first-principles/references/`).
5. Explain the *why*, and credit the teacher or company when you use a specific pattern.
6. Several talks are 2008–2015. Their lessons hold; their tools (Hystrix, mcproxy, Storm) are
   replaced. Follow the "(note: …)" corrections and check current tools before naming one.
7. For rate limits, consensus, outbox/sagas, multi-region/residency and Paystack/Flutterwave,
   the talks are silent: use section 10 (reviewer additions).

---

## 1. Design procedure

1. **Fence the scope and challenge the ask.** Write ~3 functional requirements as "users should
   be able to…", list out-of-scope items explicitly, and question each one: "must this be
   real-time?" can delete half the architecture. *(Hello Interview — Delivery Framework; Arpit —
   How to approach system design)*
2. **Quantify the 3–5 non-functional requirements that make this system hard.** Each names a path
   and a threshold ("feed <200 ms", "match <1 min", "absorb 100k+ requests per region"). Choose
   consistency vs availability *per sub-system*: strong for booking, matching and money; available
   for search, browse and feeds. *(Hello Interview — Delivery Framework, Ticketmaster, Uber)*
3. **Do back-of-envelope maths only when it decides something.** 100M users × 200 IDs × 8 B =
   160 GB → shard the cache; 3M drivers / 5 s = 600k writes/s → in-memory geo store. Size for the
   *amplified* number: 340M tweets/day became ~26B deliveries/day. *(Hello Interview; Szegedi —
   Twitter)*
4. **Name the entities, then the API.** REST nouns + verbs ~95% of the time; SSE/WebSockets only
   for real push. One endpoint per requirement. Identity comes from the token, never the body.
   Use enums not booleans, verbs for side effects (`/cancel`), return the changed object, `type`
   plus a nested object for polymorphic items, idempotency keys on anything that creates or pays.
   *(Hello Interview; Stripe — API design)*
5. **Data model and keys.** Pick the partition/shard key by the dominant query; it is effectively
   permanent. Expect "whales" orders of magnitude hotter than the median. Use time-ordered IDs
   from day one. *(Akhil Sharma — Instagram; Coding with Lewis — Discord)*
6. **Draw the simplest end-to-end design, endpoint by endpoint.** Note problems; don't fix them
   yet. For pipelines, write the numbered data flow first. Get everything working end to end
   before any deep dive. *(Hello Interview)* Grow it either by **spiral** (known domain: start from
   a confident core) or **incremental MVP** (unclear domain: one server + one DB, solve only the
   next bottleneck). *(Arpit)*
7. **Deep-dive the NFRs one by one** (1–3 areas): classify each hard part as one of Jordan's eight
   patterns (section 2) and apply its known answer. *(Jordan — Systems Design in an Hour)*
8. **Failure analysis.** For every dependency: what if it is slow, down, or answers twice? What is
   the blast radius? What is the degraded experience? Which component does more work when the
   system is failing? Run the section 6 checklist. *(Kleppmann; Brooker; Evans)*
9. **Check every requirement against the design**, write down the availability-vs-cost decision
   (single zone, multi-region, multi-cloud) as an explicit business trade-off, and say what you
   would simulate or load-test first. *(Hello Interview; Kleppmann — DDIA 2e; Brooker)*

---

## 2. Building blocks and when to use each

**Distribute only for a reason.** The four legitimate reasons: the problem is inherently
distributed, reliability, latency (~100 ms per intercontinental round trip from light alone), or
scale beyond one box. Otherwise one strong machine wins; replication stays for fault tolerance
regardless. *(Kleppmann — DS 1.1, DDIA 2e)* Split a service only for a different compute profile,
sync vs async nature, or ownership. *(Hello Interview — Uber)*

**Jordan's eight patterns** (classify first; most of the work is recognising the bucket):
contending updates (mergeable counters or funnel through a stream), derived data (CDC → log →
target), fan-out (async on write, hybrid for celebrities), proximity (geo index, many small
movable geo shards), job scheduling (competing-consumer queue, not a partitioned log), aggregation
(partition the stream by key), idempotency (key checked before acting, dedupe at the receiver),
durable data (consensus-backed log + derived views; never last-write-wins for money).
*(Jordan)*

| Block | Use when | Rules and numbers |
|---|---|---|
| Look-aside cache | Reads ≫ writes (e.g. ~100:1 browse-to-buy, Hello Interview — Ticketmaster) | Demand-fill; on write **delete**, don't update (deletes are idempotent); leases against stale sets and hot-key herds; invalidate from the commit log after commit. Cache hit ~0.5 ms vs 2–4 ms DB. *(Nishtala; Zuckerberg et al.)* |
| Request coalescing | Many identical concurrent reads | Collapse to one backend query; route by entity key so collapsing works. *(Discord)* Request-level cache: first lookup per request pays. *(Evans)* |
| Write-back cache | Data read back soon after write | WhatsApp: ~50% of messages fetched within 60 s → 98.7% of mailbox pops from cache; evict pathological keys. *(Rick Reed)* |
| Queue, competing consumers | Uneven jobs, slow work off the request path | At-least-once, so every job is idempotent. Admit at the DB's sustainable rate; separate heavy and light queues; FIFO for variable latency, key-hash for per-record order. *(Nadh — Zerodha; Rick Reed; Jordan)* |
| Partitioned log (Kafka) | Ordered, replayable streams; integration between systems | Integrate via log/CDC, not app dual writes; checkpoint stateful consumers. *(Kleppmann; Jordan)* |
| Sharding | One primary can't hold data or writes | Don't shard until forced (Instagram waited until ~27M users). Thousands of **logical** shards mapped to few nodes by a lookup table (or consistent hashing); never `hash % physical_nodes`, which reshuffles everything on resize. *(Sharma; Jordan)* |
| Replication | Fault tolerance, read scale, latency | Single-leader default; async failover can lose last writes; read-your-writes via read-from-primary markers. *(Jordan; Nishtala)* |
| IDs | Every table | Time-ordered 64-bit (41-bit ms timestamp / 13-bit shard / 10-bit sequence) or UUIDv7 (native in Postgres 18); no random UUIDv4 keys, no central ticket server. *(Sharma, with note)* |
| Connection pooler | Any Postgres with many app servers | 50 servers × 30 connections = 1,500 ≈ 2 GB idle RAM; add PgBouncer before launch. *(Sharma)* |
| Search index | Text/geo search | Never the source of truth; feed from Postgres via CDC; queue + batch only at high write volume. *(Hello Interview — Ticketmaster)* |
| Spatial index | "Nearby" | Static, density-skewed POIs → quad-tree/R-tree (PostGIS); fast-moving objects → geohash/H3 in memory; cell ID at write time, exact distance on the small candidate set. H3 k-ring: k=1 → 7 cells, k=2 → 19. *(Hello Interview — Uber; Lackner)* |
| Fan-out | Feeds, notifications | On write for normal users, merge at read for celebrities; store IDs, hydrate at read; skip inactive users (Redis RPUSHX). *(Szegedi; Hello Interview)* |
| Push channel | Most polls return nothing (Uber: polling hit ~80% of requests) | Split *when* / *what* / *how* to push; at-least-once + idempotent clients; pull to backfill on cold start. Pick the least capable channel that works: long-poll → SSE → WebSocket. *(Lackner; Hello Interview)* |
| Expiring claim | Holds, offers | Atomic `SET key NX EX` TTL lock + conditional final DB write (`WHERE status='available'`); not status column + cron. *(Hello Interview, with note)* |
| Waiting room | Flash crowds on one hot item | Redis sorted set, admit in batches; admission beats autoscaling. *(Hello Interview — Ticketmaster)* |
| CDN / edge | Static or cacheable bytes, far users | Tier caches, pre-fill off-peak by predicted demand, steer with live telemetry; control plane central, data plane at edge. *(Interview Pen — Netflix Open Connect)* |
| Cells / pods | Many independent tenants, natural key | Full stack copies behind a dumb router; tenant key on every row; deploy cell by cell. *(AWS — cells; de Water — Shopify)* |
| Async report middleware | Heavy queries users trigger | Queue → controlled workers → disposable results store → app polls. *(Nadh — Zerodha DungBeetle)* |

Storage engine choice: B+ tree for reads and ranges, LSM for writes (reads cost more and
compaction debt compounds); rows for OLTP, columns for analytics. *(Jordan; Discord; Kleppmann)*

---

## 3. Resilience patterns

**Every remote call** gets a timeout, a bounded retry, a fallback, its own bulkhead (pool) and a
circuit breaker, then is proven with fault injection under real load. *(Evans — Netflix; Newman)*

- **Timeouts from real percentiles.** A 2-minute default let one slow legacy app exhaust a shared
  thread pool (concurrency 30–60 → 800+ per node) and kill a whole site in 15 minutes; ~2 s from
  p90 fixed it. Slow failure is worse than fast failure. *(Newman)*
- **Retry budgets, not retry counts.** Three naive retries push load to ~4× and in Brooker's
  simulation the system *never recovers*; recovery needs load far below what broke it (~30% of
  normal). A token bucket (a token per retry, a fraction earned per success) caps retries near
  101% of normal and still hides transient errors. Always jitter (`random(0, 2n)`). Backoff helps
  closed systems (worker loops), barely helps open ones (web/mobile). Retry at one layer only.
  Ask of every mechanism: "does this do more work when the system is failing?" *(Brooker — AWS)*
- **Shed load at the server.** Bounded queue at known capacity, reject the excess fast with a
  temporary error (429/503 + Retry-After) vs permanent (4xx: don't retry). Never assume survivors
  absorb a dead peer's share; that is how cascades run. Serving some beats serving none.
  *(Gaurav Sen, with note)*
- **Spread self-inflicted herds.** Chunk scheduled sends by user ID, jitter broadcasts, pre-scale
  for known dates, autoscale for unknown size, rate-limit for the unknowable. *(Sen)*
- **Breakers scoped narrowly, paired with a degraded experience.** A global error-rate breaker
  turns one dead shard (25% errors) into 100% failure. Key by endpoint plus a domain dimension:
  country for payments, carrier for shipping. Prefer adaptive (AIMD) limits. Degrade UI features,
  never API payload fields. Test degradations with fault injection (Toxiproxy). *(Brooker; de
  Water — Shopify Semian)*
- **Fallbacks sized and tested end to end.** Netflix's cache-miss fallback to the DB could not
  carry 800k–1M req/s; its 2014 subscriber fallbacks were correct but callers two hops up
  mishandled them. *(Evans; Plsek)*
- **Critical path proven by experiment.** Define the minimal service set for the core flow and run
  it with everything else switched off; classify dependencies by experiment, not owner opinion.
  Ten 99.99% services in series ≈ 99.9%. *(Evans; Plsek)*
- **Idempotency end to end.** Mint the intent ID *before* the side effect, reuse it on every retry,
  enforce atomically (unique constraint in the same transaction), store and replay the original
  response, return "still processing" for concurrent duplicates, reject same key with a different
  payload, expire keys (Stripe ~24 h). On unknown outcome, *query status before re-executing*;
  run a reconciliation job. Persist step progress so a retry runs each step's recover logic first.
  *(Arpit, with note; Stripe; de Water — Resumption)*
- **Tail latency without extra load under stress.** Always-hedge (2×, p99.99 ~60–66% better) or
  erasure coding (Lambda's 4-of-5) are constant work; hedge-after-p90 costs ~10% normally but
  doubles traffic when slow, so cap it with a token bucket. *(Brooker)*
- **Blast radius bounded structurally.** Cells/pods with a router simpler than anything behind
  it; watch for a shared dependency that reconnects all cells. *(AWS; Shopify)*
- **Kill switch first, root cause later.** Every feature, legacy included, behind a global flag.
  *(Fang — Cloudbleed)*
- **Reconcile loops tolerate partial failure.** Remove stale entries first or continue per item;
  alert on drift and on every hard cap before you hit it. *(Fang — Slack)*
- **Isolate bottlenecks so faults back up only to themselves.** Per-destination queues,
  best-effort async sends, single writer per key instead of locks. *(Rick Reed — WhatsApp)*
- **Keep the synchronous path tiny.** Acknowledge in ~50 ms, persist intent, do the rest async on
  independent paths. *(Szegedi — Twitter; de Water)*
- **Simulate before you build.** ~100 lines of reviewable Python (or resampling real latency
  samples) answers retry, hedging and queueing questions in an hour; read latency as CDFs at
  p99.9+. *(Brooker)*
- **Test in production safely.** Tag test traffic from edge to every sink, test accounts, shadow
  writes, sticky hashed cohorts, per-second user-outcome monitoring with auto-abort, external
  probes from another cloud, scheduled failover drills. ~70% of Uber outages came from changes.
  *(Kalva — Uber; Plsek)* Rollout mechanics live in `production-ops-first-principles`.

---

## 4. Company case files

**Netflix — microservices (Evans).** Problem: monolith + one Oracle DB; a memory leak took a week
to find; adding a column was a cross-team project. Design: Zuul → API gateway → middle tier,
Hystrix-style resilience, EVCache across AZs, 3 regions after the 2012 us-east-1 ELB outage.
Broke: per-customer Squid caches with no bulkheads (3.5 h to refill); subscriber service shared by
batch and online, fallback overwhelmed the DB. Lesson: defend every dependency, split batch from
online, size fallbacks honestly, automate the production-ready checklist.
**Netflix — chaos (Plsek).** Chaos Monkey → FIT (failures injected by request header) →
sticky canaries via consistent-hashed device cohorts → ChAP automated experiments judged on one
north star (SPS, stream starts/s). Broke: retries masked canary failures; a "non-critical" DB broke
Bandersnatch. Lesson: measure user outcomes from the device outward; scope experiments to
requests; "squeeze" tests find real capacity.
**Netflix — Open Connect (Interview Pen).** Own CDN appliances inside ISPs and at IXPs, filled
nightly by predicted popularity, steered from AWS. Lesson: bytes at the edge, control plane
central and highly available, and a deployment that saves partners money. (note: each box holds
a predicted subset, not the whole catalogue.)
**AWS — retries (Brooker).** Problem: retries hide daily transient errors and amplify rare
systemic ones into metastable outages (most long outages in 3,000–4,000 postmortems). Design: SDK
token-bucket retries, jitter, constant-work hedging. Lesson: cap work under failure.
**AWS — cells.** Problem: a grown system that can't be reproduced, tested or safely deployed.
Design: fixed-size cells, thin router, grow by adding cells. Lesson: bound every unit's size.
**Facebook — memcache (Zuckerberg et al.; Nishtala).** Problem: every page assembled per viewer
from many shards; >1B gets/s later. Broke: restart storms; 10K connections per web server (~5 GB
per cache box of connection state); incast drops; stale sets; cross-region delete-before-replicate
races. Design: UDP gets + local proxy (mcproxy → mcrouter), leases, sliding-window fan-out,
McSqueal invalidation from the commit log, remote markers, pools by churn. Profiling paid: slab
factor 2 → 1.3 lifted memory use ~60% → ~90%; writev cut system CPU ~50%. Lesson: simple
idempotent primitives, smart clients, size for the p99 of fan-out.
**Twitter — timelines (Szegedi).** Problem: 300K timeline reads/s. Design: ack in ~50 ms, async
fan-out into per-user Redis lists (IDs only, 3 replicas, RPUSHX), hydrate at read, Earlybird +
Blender search, Hosebird push sized at 2–3× the worst spike. Broke: celebrity fan-out lag; ~3 s
rebuilds for returning users. Lesson: choose write-time vs read-time cost per feature; hybrid for
heavy hitters.
**Shopify — flash sales (de Water).** Problem: drops spike in seconds; today's sale is tomorrow's
base load. Design: pods (isolated stateful stacks, shared stateless workers), Sorting Hat routing,
shop mover (Ghostferry: copy + binlog tail + brief lock, <10–20 s), CardSink/CardServer outside the
monolith for PCI, modular monolith with Packwerk, weekly Genghis production load tests with a fake
payment gateway, Semian breakers keyed by country/carrier, idempotent payments. Lesson: tenant
key everywhere, isolate the money path, test at full scale weekly, freeze near the event.
**WhatsApp (Rick Reed; Jean Lee).** Problem: ~147M concurrent phones, ~10 engineers doing dev and
ops. Design: Erlang, async everywhere, key-hash single writer, 32-way partitions, ~1M connections
per box though 2M was possible (headroom), write-back mailbox cache. Broke: a two-line hash seed
coincidence (fix gave ~4×); Feb 2014 VLAN drop forced a full cold restart. Culture: one persona
("grandma on an old phone"), "no" to ~99% of features, days-since-outage as the visible metric,
$1/yr fee to throttle growth. Lesson: measure before fixing; fewer, bigger boxes; small senior
team, but add the flags and canaries they lacked.
**Discord — messages (Coding with Lewis).** Problem: 12 → 177 Cassandra nodes; hot partitions
from giant channels; deferred compaction; GC pauses. Design: Rust data services with request
coalescing and routing by channel ID, then Scylla via dual-write + checkpointed backfill (~9 days
at ~3.2M msgs/s vs a ~3-month stock estimate); 72 nodes, p99 reads ~15 ms. Lesson: the coalescing
layer, not the new DB, fixed hot keys; migrate small clusters first. (note: check Scylla's licence.)
**Instagram — Postgres (Sharma).** One Postgres carried them to ~27M users; walls in order:
connections (PgBouncer), single-node size (shard by user_id over thousands of logical schemas),
IDs (in-shard 64-bit time-ordered). Lesson: diagnose the actual wall; boring tech; finite
complexity budget.
**Zerodha — reports (Nadh).** Problem: tax-day report spikes held threads and connections for
10–30 s each. Design: DungBeetle queues named SQL jobs, workers at DB-safe concurrency, results in
a fresh table per job (~7M tables/day), nightly reset by swapping the disk. Lesson: spikes should
become longer queues, not outages; make caches disposable.
**Uber — reliability (Kalva).** ~4,000 services, ~70% of outages from changes. Design: Hailstorm
load tests, uDestroy chaos, weekly DC failover, test-tagged traffic with shadow storage, external
probes. Lesson: push feedback before merge and drill failover so active-active can't rot.
**Uber — real-time (Lackner; Hello Interview).** RAMEN push (Fireball/gateway/server, SSE → gRPC
streams), H3 hexagons, edge entry points, dead reckoning on the client; matching with
region-partitioned queues, adaptive client updates (600k → ~100k writes/s), per-driver TTL lock.
Lesson: reduce load at the source; index space, don't scan it.
**Cloudflare — Cloudbleed (Fang).** An `==` end check in an old parser plus a migration that
dropped an empty buffer leaked memory into pages 18M+ times; found by an outsider. The one feature
without a kill switch took ~7 hours to stop. Lesson: kill switches on everything, fuzz parsers,
enumerate old implicit behaviour before migrating.
**Slack — May 2020 (Fang).** Autoscaling passed a fixed N of HAProxy slots; the sync script failed
on "add" before "remove", slots drifted to dead IPs, and evening scale-in caused total outage;
alerts had never been tested. Lesson: know hard caps, make reconcile loops per-item tolerant,
watch load distribution, test alerts, keep an out-of-band incident channel.
**Stripe — APIs (Stripe; Arpit).** Users first, design review, gated betas, idempotent requests,
backward compatibility, org chart shaped like the product. Lesson: API names and shapes outlive
their authors.

---

## 5. Applying this to Sam's work: worked designs

**Trameter booking + supplier aggregation.** Two systems: an available, cached read side and a
consistent write side *(Hello Interview — Ticketmaster)*. Booking is a persisted state machine
(searched → held → paying → confirmed / failed / expired / cancelled, as a `status` enum) in
Postgres. Create a booking intent ID first; pass it (or the supplier's partner reference) on
every call; on timeout query the supplier before re-booking; reconcile unknown outcomes on a
schedule *(Arpit; de Water)*. Mirror supplier holds with TTL locks plus a conditional final write.
Ack the user fast and push status by SSE *(Szegedi; Lackner)*. One adapter per supplier with its
own pool, timeout, retry budget and breaker keyed by supplier + endpoint (+ region); when one is
down, hide only its inventory with a notice *(Newman; Brooker; Shopify)*. Payments through hosted
fields/tokens so raw cards never touch Trameter; idempotent webhook handlers keyed on the
provider's payment ID (Paystack/Flutterwave specifics: section 10). Hotel + tour + transfer in one
trip is a saga: per-step compensation (cancel) on later failure (reviewer note, section 10). North star: successful bookings per minute *(Plsek)*. Keep a fake supplier
gateway with realistic latency and errors for load and chaos tests *(Shopify)*.

**Search.** Postgres is the source of truth; feed OpenSearch (or Postgres FTS + PostGIS while
small) via CDC *(Hello Interview)*. Precompute an H3 cell for every place, hotel, stop and product;
"nearby" is a cell lookup then exact distance *(Lackner)*. Live supplier search runs as queued
jobs with per-supplier concurrency sized to their rate limits, results cached per search ID,
streamed to the UI *(Nadh)*. Coalesce identical in-flight queries per destination + date so a hot
destination makes one supplier call; leases against stampedes *(Discord; Nishtala)*. Never cache
live availability long; cache static destination content hard at the CDN.

**Drive Button pipeline.** Write the numbered flow (ingest article → extract places → match
inventory → generate button → publish) *(Hello Interview)*. It is job scheduling + idempotency:
competing-consumer queue, heavy LLM jobs separate from light lookups, key on article ID + content
hash so reruns never duplicate buttons *(Jordan; Nadh)*. Challenge "real-time": batch if it works
*(Arpit)*. Store references and hydrate prices at render *(Szegedi)*. Control plane decides,
edge serves the widget so publishers' pages stay fast when the backend is slow *(Interview Pen)*.
It rewrites other people's HTML: robust parser, fuzz malformed input, per-feature and
per-publisher kill switches *(Fang — Cloudbleed)*. Partner ID on every row so cells are possible
later *(AWS cells)*.

**Tereka.** One well-run Postgres with HA and tested backups; don't distribute early *(Kleppmann)*.
Money entries are an append-only ledger with derived views, never last-write-wins; client-generated
ID per action against double taps and retries *(Jordan; Arpit)*. Never trust device clocks for
ordering *(Kleppmann)*: a phone-minted UUIDv7 carries the phone's clock, so dedupe on it but order
by server sequence (reviewer note). Exports are async *(Nadh)*. Spread payday reminders over minutes
*(Sen)*. Persona: low-end Android on patchy data, and say no to what hurts it *(Jean Lee)*. Consider
local-first sync *(Kleppmann)*.

**Riselist and data jobs.** Incremental MVP: one app + managed Postgres + backups, add pieces per
measured bottleneck *(Arpit)*. Large location jobs: columnar files for scans, row store for
lookups, H3 as a blocking key *(Jordan; Lackner)*.

---

## 6. Checklists

**Design review**
- [ ] Inbound and outbound rate limits defined per caller/supplier (token bucket, 429 + Retry-After) — section 10.
- [ ] Every DB write that must emit an event uses an outbox (or durable workflow), consumers dedupe — section 10.
- [ ] ≤3 functional requirements; out-of-scope listed; "real-time?" and similar challenged.
- [ ] NFRs quantified with path + threshold; CAP choice stated per sub-system.
- [ ] Maths done only where it changed a decision; amplification factors measured.
- [ ] API: identity from token; enums, verbs, returned objects; idempotency keys on creates/pays.
- [ ] Partition key chosen by dominant query; whale entities considered; time-ordered IDs.
- [ ] Tenant/partner/region key on every row; one unit of work touches one tenant.
- [ ] Each service owns its data; no shared tables; contracts tested. *(Newman)*
- [ ] Synchronous path minimal; slow work queued with admission control.
- [ ] Search and caches are derived data fed by CDC, never the source of truth.
- [ ] Pooler in front of Postgres; analytics off the OLTP store.
- [ ] Availability-vs-cost decision written down; distribution justified by one of four reasons.

**Failure-mode analysis** (per dependency and per component)
- [ ] Slow? Timeout from real percentiles. Down? Fallback sized for full load, or fail fast.
- [ ] Answered twice or lost response? Idempotent, status query before re-executing, reconciler.
- [ ] Retries: one layer, token bucket, jitter. Hedging capped.
- [ ] Breaker keyed narrowly with a defined degraded experience and a fault-injection test.
- [ ] Bounded queue / load shedding at known capacity; temporary vs permanent errors typed.
- [ ] Hot keys: coalescing, leases, request-level cache. Restarted nodes warmed up.
- [ ] Hard caps (slots, pools, quotas, supplier rate limits) known and alerted before reached.
- [ ] Reconcile/sync loops continue past per-item errors; drift alerted.
- [ ] Blast radius: what share of users does one fault, deploy or tenant affect?
- [ ] Critical path tested with every non-critical dependency off.
- [ ] Kill switch on every feature; alerts themselves tested; out-of-band incident channel.
- [ ] Scheduled jobs and broadcasts spread with jitter; known peaks pre-scaled and load-tested.
- [ ] Correlation ID from the edge through every outbound call. *(Newman)*

---

## 7. Anti-patterns to hunt for

- `for i in range(3): retry` loops, or retries at several layers. *(Brooker)*
- Default or minute-long timeouts; one shared thread pool for all dependencies. *(Newman)*
- A global error-rate breaker over a sharded or multi-supplier system. *(Brooker; Shopify)*
- "Logical" fallbacks to the database that can't carry the cache's load. *(Evans)*
- Check-then-act idempotency without a unique constraint; minting a new key per retry. *(Arpit)*
- Hold expiry by status column + cron; non-atomic lock GET-then-SET. *(Hello Interview)*
- Search engine or cache as source of truth; app-level dual writes. *(Hello Interview; Sharma)*
- `hash % N` sharding; physical shard count hardcoded in app code. *(Jordan; Sharma)*
- Heavy reports run synchronously in request threads. *(Nadh)*
- Last-write-wins or client timestamps for money or authorization. *(Jordan; Kleppmann)*
- Smart routers, gateways or brokers holding business logic. *(AWS cells; Newman)*
- Switching databases before diagnosing the real wall. *(Sharma; Discord)*
- Microservices that always deploy together: a distributed single point of failure. *(Newman)*
- Deploying to every region at once; features without kill switches. *(Evans; Fang)*

---

## 8. Where the teachers disagree

- **Microservices vs monolith.** Netflix and Uber run thousands of services for independent
  deployment and scale *(Evans; Kalva)*; Newman says split by business domain and merge back a
  "distributed single point of failure"; Shopify keeps a modular monolith with machine-enforced
  boundaries and extracts only parts with different traffic or regulatory needs *(de Water)*;
  Hello Interview splits only for compute profile, sync/async or ownership. **Resolve:** default to
  a modular monolith with enforced boundaries; extract a service when one of those reasons is
  concrete. Microservices need an automated platform first (REA took 9 months to reach ~10).
- **Retries.** Netflix-era advice says retry with backoff *(Evans)*; Brooker shows naive retries
  cause metastable outages and backoff barely helps open systems; Arpit's option 1 is not to
  auto-retry. **Resolve:** token-bucket retries at one layer, and only on idempotent operations.
- **Circuit breakers.** Newman and Shopify champion them; Brooker warns binary breakers turn
  partial failure into total failure. **Resolve:** narrow keys plus adaptive limits, always paired
  with a degraded experience.
- **Distribution and scale.** WhatsApp, Instagram and Kleppmann favour few big machines and late
  sharding; Uber and Netflix go multi-region active-active. **Resolve:** reliability needs drive
  replication and regions; raw size drives sharding only when one box truly can't cope.
- **Process and safety nets.** WhatsApp shipped without code review, flags or canaries, relying on
  dogfooding *(Jean Lee)*; Netflix, Uber and Shopify invest heavily in canaries and production
  testing. **Resolve:** keep the team small and low-process, but add cheap flags, staged rollout
  and kill switches.
- **Polish vs iterate.** WhatsApp and Stripe polished before launch (Stripe redesigned its first
  API 3 times); Arpit's incremental MVP ships the next step only. **Resolve:** polish public APIs,
  money flows and trust-critical UX; iterate on everything internal.
- **Cache coherence.** Facebook deletes on write and invalidates from the commit log; Jordan lists
  write-through and write-back as options. **Resolve:** cache-aside + delete for shared data;
  write-back only where loss is tolerable (WhatsApp's in-transit mailbox).
- **Lock stores.** Hello Interview uses Redis TTL locks; the notes flag Redlock's safety as
  debated (Kleppmann). **Resolve:** Redis for the UX hold, a conditional DB write or fencing token
  as the real guard.

---

## 9. Where to look in `references/`

| Need | File (see INDEX.md) |
|---|---|
| Netflix microservices and chaos, Uber reliability/testing, Newman's eight principles, Discord storage migration, Stripe API design, idempotency keys (Arpit), Cloudbleed and Slack 2020 postmortems | `sysdes-1-evans-plsek-kalva-newman-lewis-stripe.md` |
| Brooker retries/metastability/hedging, cascading failures (Gaurav Sen), cell-based architecture, Facebook memcache ×2, Twitter fan-out, Shopify flash sales, Netflix Open Connect CDN, Uber real-time map (RAMEN, H3) | `sysdes-2-brooker-sen-aws-zuckerberg-nishtala-szegedi.md` |
| WhatsApp Erlang scaling and team culture, Instagram Postgres sharding and IDs, Zerodha DungBeetle async reports, Kleppmann on DDIA 2e | `sysdes-3-reed-orosz-sharma-nadh.md` |
| Kleppmann distributed systems intro, Hello Interview framework + Ticketmaster + Uber, Jordan's building blocks and eight patterns, Arpit's approach to design | `sysdes-4-kleppmann-interview-jordan-bhayani.md` |

---

## 10. Not covered by the sources, but know this (reviewer additions, late 2026)

Reviewer additions from current practice, not any teacher's words; check vendor docs for numbers.

**Rate limiting and quotas (inbound and outbound).** Not Sen's load shedding: shedding protects
*your capacity*; rate limits enforce *fairness per caller*. Key by API key, user, partner and IP (in
that order of trust). Token bucket for bursty APIs, sliding-window counter or GCRA for smooth
limits; keep state in Redis/Valkey with one atomic script per check (never GET-then-SET), and fail
*open* on the limiter's own outage for reads, *closed* for money. Return 429 + `Retry-After`. Quotas
(per day/month) are not rate limits (per second). Outbound: every supplier (Viator, RateHawk) and
LLM provider gets a *shared* client-side token bucket set ~80% of its published limit, across all
workers, so retries and backfills cannot burn the quota live users need; reserve a slice for
bookings over search. Alert at 70% of any daily quota.

**Consensus and leader election.** Raft/Paxos = a replicated log agreed by a majority quorum: 3
nodes tolerate 1 failure, 5 tolerate 2; even sizes add cost, not tolerance. Don't implement it: use
etcd, ZooKeeper, Kafka KRaft, or a managed HA database (Patroni on etcd, RDS/Aurora, Cloud SQL,
Neon). For "only one worker runs this cron/reconciler", a Postgres advisory lock or a lease row is
enough. Any lease can outlive its holder (GC pause, partition), so writes from a leader carry a
*fencing token* (monotonic number) that storage checks. Split brain is the failure to design
against.

**Outbox, inbox, sagas, durable execution.** Fix the dual-write bug (commit, then publish; crash
between) with the **transactional outbox**: write the business row and an `outbox` row in one
transaction; a relay (polling with `FOR UPDATE SKIP LOCKED`, or CDC via Debezium) publishes it.
Delivery is at-least-once, so consumers keep an **inbox** table of processed event IDs. Multi-step
bookings across suppliers are **sagas**: each step has a compensating action (cancel the hotel if
the tour fails), and some steps can't be undone (non-refundable rates), so order irreversible steps
last. Once flows have timers, retries and human waits, a durable-execution engine (Temporal,
Restate, DBOS, Step Functions) beats a home-made state machine plus cron. **Event sourcing** (events
are the source of truth, state is a projection) suits ledgers and audit trails, (Tereka's ledger);
costs are event schema evolution, snapshots for long streams, rebuild time, and personal data
erasure (keep PII out of events or crypto-shred per-user keys). Not the whole app.

**Multi-region and data residency.** Decide RPO (data you may lose) and RTO (time to recover) per
sub-system first. Ladder: single region multi-AZ with tested backups → warm standby in a second
region (async replica, rehearsed failover) → active-active only when latency or regulation demands
it, ideally with each user or tenant *homed* in one region for writes. Globally consistent databases
(Spanner, CockroachDB, Aurora DSQL, YugabyteDB) trade write latency for that. For Nigerian users the
nearest hyperscaler regions are in South Africa (AWS Cape Town, Azure, GCP Johannesburg) and Europe,
plus an AWS Lagos Local Zone and CDN PoPs in Lagos; measure latency from Nigerian mobile networks
before choosing. Law: the NDPA 2023 and NDPC's GAID (2025) regulate cross-border transfers
(adequacy, safeguards) rather than banning them; a June 2026 CBN circular (reported, verify with
counsel) requires payment transaction data generated in Nigeria to be stored in Nigeria from 1 Jan
2027, which matters if Trameter or Tereka ever hold or process payments themselves rather than via a
licensed PSP. EU travellers bring GDPR. Keep a region/residency tag on every row.

**Nigerian payment rails (Paystack, Flutterwave) for resilient payments.**
- Never give value on the client callback or redirect. Give value only after a server-side verify
  call (Paystack `GET /transaction/verify/:reference`; Flutterwave verify by ID or `tx_ref`) that
  checks status, **amount, currency and reference** against your own record.
- Webhooks: Paystack signs with `x-paystack-signature` (HMAC-SHA512 of the raw body with your secret
  key) and retries failed deliveries (live: every 3 min for 4 tries, then hourly for 72 h);
  Flutterwave v3 sends your secret in `verif-hash` (constant-time compare) and retries a few times
  if enabled; check the v4 docs for its signing. Return 200 fast, enqueue, process idempotently on
  the provider's transaction ID; duplicates and out-of-order events are normal.
- Mint your own reference before redirecting and store a `pending` payment; a reconciler polls
  verify for stale pendings and a daily job matches settlement reports to the ledger. Bank transfer
  and USSD payments can confirm minutes later, so the UX needs a "confirming" state.
- Resilience: integrate two providers behind one internal payment interface, track success rate per
  provider per channel (card, transfer, USSD) and per bank, and route away when one degrades (a
  breaker keyed by provider + channel, per Shopify's country/carrier idea). Payouts and transfers
  need their own idempotency reference and a "pending/reversed" state.
- Hosted checkout keeps cards (and PCI scope) with the provider; store amounts as integer kobo.
