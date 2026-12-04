# sysdes-4 — cross-cutting principles

1. **Don't distribute until you must.** Only for inherent distribution, reliability, latency (light alone costs ~100 ms intercontinental) or beyond-one-box scale; otherwise one strong machine wins. [Kleppmann, DS 1.1]
2. **Design for partial failure as the default.** Networks drop and delay, processes crash, non-deterministically; "slow" and "dead" look the same. Define what "correct" means under failure before choosing mechanisms. [Kleppmann, DS 1.1]
3. **Working end-to-end first, then deep dives driven by NFRs.** Requirements → entities → API → simplest design per endpoint → fix the limitations NFR by NFR. Note problems, don't fix them mid-sketch. [Hello Interview, Delivery Framework; Ticketmaster; Uber]
4. **Quantify NFRs and make them system-specific.** "Feed <200 ms", "match <1 min", "surges of 100k+ requests per region", not "scalable, low latency". [Hello Interview, Delivery Framework; Uber]
5. **Do math only when it decides something.** E.g. 100M × 200 × 8 B = 160 GB → shard the cache; 3M drivers / 5 s = 600k writes/s → in-memory geo store. [Hello Interview, Delivery Framework; Uber]
6. **Choose CAP per sub-system.** Strong consistency for booking/matching/money; high availability for search, browse and feeds. [Hello Interview, Ticketmaster; Uber]
7. **Expiring claims = atomic TTL lock + conditional final write.** Holds, driver offers: Redis `SET NX EX` (or DynamoDB TTL row) beats status column + cron (imprecise by the cron interval); the DB's ACID write is the last line against double booking if the lock store dies. [Hello Interview, Ticketmaster; Uber; note added on atomicity/fencing]
8. **Two-phase reserve → confirm with async payment webhooks.** Payment providers call back asynchronously; handlers must be idempotent. [Hello Interview, Ticketmaster; Jordan, idempotency pattern]
9. **Never use a search engine as the source of truth; feed it with CDC.** Postgres primary → change stream → Elasticsearch/OpenSearch; batch/queue only if write volume demands. This is the general *derived data* pattern. [Hello Interview, Ticketmaster; Jordan, patterns]
10. **Admission control beats autoscaling for flash crowds.** Virtual waiting room (Redis sorted set, batch admission), region-partitioned request queues that also give retry-on-worker-death. [Hello Interview, Ticketmaster; Uber]
11. **Pick the spatial index by write rate and density.** Quad-tree/R-tree (PostGIS) for static, density-skewed POIs; geohash/H3 in memory for high-frequency moving objects; shard by geographic cell with many small, movable partitions. [Hello Interview, Uber; Jordan, proximity pattern]
12. **Reduce load at the source.** Adaptive client updates (by status, speed, demand proximity) cut 600k → ~100k writes/s before any backend scaling. [Hello Interview, Uber]
13. **Learn the ~8 recurring patterns.** Contending updates, derived data, fan-out (hybrid for celebrities), proximity, job scheduling, aggregation, idempotency, durable data. Classifying the problem is most of the work. [Jordan, Systems Design in an Hour]
14. **Match broker to workload.** Competing-consumer in-memory queue for uneven jobs (no head-of-line blocking); partitioned log (Kafka) for ordered, replayable streams and keyed aggregation; checkpoint stateful consumers. [Jordan]
15. **Know the storage engine trade-offs.** B+ tree (reads, ranges) vs LSM (writes); row (OLTP) vs column (analytics); hash vs range sharding; consistent hashing, never `hash % N`; local vs global secondary indexes. [Jordan]
16. **Durable money data = consensus-backed log + derived views; never last-write-wins.** [Jordan, durable data pattern]
17. **Auth identity comes from the token, never the request body.** [Hello Interview, Ticketmaster; Uber]
18. **SQL vs NoSQL is the wrong debate.** State the properties you need (transactions, access patterns, scale) and pick the tool you know that has them. [Hello Interview, Ticketmaster; Jordan]
19. **Fence scope, clarify, challenge requirements.** "Must this be real-time?" can delete half the architecture. Grow by spiral (known domain) or incremental MVP (unknown: solve only the next bottleneck). [Arpit Bhayani; Hello Interview]
20. **Separate services only for a reason.** Different compute profile, sync vs async, or ownership (e.g. Uber's matching service vs ride service), not by default. [Hello Interview, Uber]

---

## Martin Kleppmann — Distributed Systems 1.1: Introduction (https://www.youtube.com/watch?v=UEAMfLPZZhE)
**A distributed system is many computers cooperating over an unreliable network with no shared memory; only go distributed when you must, and then design for faults as the normal case.**

- **Mental models / first principles**
  - What changes from single-process concurrency: threads share one address space (you can pass a pointer); across machines there is no shared memory, so a pointer or object reference means nothing to the receiver. Everything must be serialised into messages, and the network sits in the middle.
  - Lamport's joke definition: a system where a machine you never knew existed can fail and break your own work. The point: hidden dependencies are the norm.
  - Kleppmann's working definition: multiple devices (phones, servers, cars, robots) talking over some network, coordinating to achieve a shared task. The field is the study of that coordination.
- **Why distribute (the four legitimate reasons)**
  1. Inherently distributed problem: messaging between two phones cannot be single-machine.
  2. Reliability: if one machine fails or reboots, others take over its work.
  3. Performance / latency: put data near users. Intercontinental round trips cost on the order of 100 ms from the speed of light alone, so regional replicas cut latency.
  4. Scale beyond one box: e.g. CERN's LHC processing on roughly a million CPU cores; no single supercomputer can hold it.
- **Mechanisms / what goes wrong**
  - Networks drop, delay or are cut: weak Wi-Fi, unplugged cable, overload causing dropped packets, deliberate DoS.
  - Processes crash or are rebooted mid-task.
  - Both happen non-deterministically, at any moment, so code must be correct under any interleaving of failures.
  - Goal: fault tolerance, meaning the service as a whole keeps working while some parts are broken, under an explicit definition of "correct".
- **Decisions & trade-offs**
  - Distributing a system opens a "Pandora's box" of partial failure. Many practitioners' rule: if it fits on one machine, keep it on one machine. Pay the distribution cost only for one of the four reasons above.
  - Distribution buys reliability and latency but costs simplicity, debuggability and consistency guarantees.
- **Rules of thumb**
  - Assume every remote call can fail, hang, or succeed without you hearing back. Design for that from day one, not as a patch.
  - Write down what "correct" means under failure before choosing mechanisms (retries, replication, consensus).
  - Prefer one big machine (vertical scale) until a concrete reason forces horizontal distribution. (note: in 2026, single machines with hundreds of cores and TBs of RAM make this rule even stronger.)
  - Reading list he gives: van Steen & Tanenbaum (applied), Cachin/Guerraoui/Rodrigues (theory), his own *Designing Data-Intensive Applications* (industrial, distributed databases; note: a 2nd edition, co-authored with Chris Riccomini, came out around 2025/26), Bacon & Harris (OS link).
- **Failure modes & gotchas**
  - Hidden dependencies (the "computer you didn't know existed") cause cascading outages; e.g. a supplier's auth service or a DNS provider.
  - Network faults look the same as slow peers: you can't tell "dead" from "slow".
- **Relevance to Sam**
  - Trameter's booking flow is inherently distributed: Trameter, Viator/RateHawk, payment provider and the user's phone. Every supplier call can time out after the supplier actually booked. Design for "unknown outcome" (idempotency keys, booking-status reconciliation) rather than assuming success/failure.
  - Tereka (money planner) likely fits on one well-run Postgres plus backups for a long time; don't distribute it early. Reliability comes from good backups and failover, not microservices.
  - Drive Button / search: put read replicas or CDN edges near users (Nigeria/Africa → EU/US round trips are real latency) only once latency matters to users.
  - Real companies follow the same logic: WhatsApp famously ran huge load on few Erlang servers; Stack Overflow ran on a handful of machines. Netflix and Uber distribute because they need reliability across regions and scale.

## Hello Interview (Evan King) — How to Answer Any System Design Interview: The Delivery Framework (https://www.youtube.com/watch?v=FkLAEAcQXcc)
**Get a working end-to-end design first, then spend your remaining effort on the few non-functional requirements that make this system hard; poor time allocation, not lack of knowledge, is what sinks designs.**

- **Mental models / first principles**
  - Most failed designs (in interviews and real projects) are half-finished: too long on requirements, estimates, or one fascinating sub-problem (e.g. caching) while the rest never gets built.
  - Fixed order, with rough budgets (45-60 min interview): functional requirements (~5 min) → core entities (~2) → API → optional data flow → high-level design (10-15) → deep dives (~10). Protect the last two; that is where the real engineering is.
- **Mechanisms (step by step)**
  - *Functional requirements*: "users should be able to..." statements, like a PM conversation. Ask targeted questions (can tweets be edited? chronological or ranked feed?). Trick if stuck: picture the app's screens. Keep it to ~3; every line is something you must now build. State out-of-scope items explicitly (likes, search, DMs) and let the stakeholder pull them back in.
  - *Non-functional requirements*: system qualities, made specific and quantified. "Low latency" says nothing; "feed loads in <200 ms" says which path must be fast and how fast. Twitter example: feed <200 ms, availability over consistency, 100M DAU.
  - NFR checklist: consistency vs availability; environment constraints (battery, bandwidth); scalability and read:write ratio; latency; durability; security; fault tolerance; compliance. Pick the 3-5 uniquely interesting for this system (Twitter: extremely read-heavy; a tweet appearing seconds late is fine, a slow feed kills retention).
  - *Back-of-envelope math*: defer it. Only compute when the answer changes a decision. Example: precomputed feed cache = 100M users × 200 tweet IDs × 8 bytes = 160 GB → too big for one node comfortably → shard.
  - *Core entities*: the nouns (User, Tweet, Follow), derived from requirements. Don't write columns yet; add fields next to the DB when you draw it. Name things well.
  - *API*: two decisions, protocol and endpoints. REST with resource nouns + HTTP verbs ~95% of the time; WebSockets/SSE only for real-time push; gRPC rarely worth debating. One endpoint per functional requirement: POST /tweets, GET /tweets/:id, POST /follows, GET /feed.
  - *Data flow* (optional): for pipelines/crawlers, write a numbered list (fetch seeds → parse HTML → extract URLs → store → repeat) and draw each step.
  - *High-level design*: simplest design that satisfies each endpoint, walked endpoint by endpoint (gateway → tweet service → DB), narrating what each request carries and mutates. Note problems as you see them, but don't fix them yet.
  - *Deep dives*: walk the NFRs one by one. Feed <200 ms → fan-out-on-write into per-user precomputed feeds in Redis so a feed read is one lookup; celebrities with millions of followers stay on fan-out-on-read (hybrid). That trade-off is the heart of the design.
- **Decisions & trade-offs**
  - Fan-out on write: fast reads, expensive and slow writes for high-follower accounts. Fan-out on read: cheap writes, expensive reads. Hybrid by follower count.
  - Availability vs consistency chosen per feature, not per system.
- **Rules of thumb**
  - Working end-to-end before optimising; "start one step above naive" is fine for seniors, but never go deep on one box before everything has a path.
  - Every number in an NFR should name a path and a threshold.
  - Draw enough that someone arriving halfway (or reading the diagram tomorrow) can follow it; design docs are read later by busy people.
  - Seniors find the weak spots themselves; leading ≠ talking nonstop. Pause and check what the stakeholder wants to focus on.
- **Failure modes & gotchas**
  - 10 minutes of DAU/QPS arithmetic ending in "it's a big number" teaches nothing.
  - Spending 8 minutes fixing a bottleneck before the rest of the system exists.
  - Long requirement lists dilute focus and create scope you're accountable for.
- **Relevance to Sam**
  - Use this as the default design-doc template for Trameter/Tereka features: requirements → entities → API → simplest design → NFR-driven deep dives. It's as useful for planning real builds as for interviews.
  - Quantify NFRs: e.g. "search results <300 ms p95 in Lagos", "booking confirmation never double-charges (consistency over availability)", "Drive Button pipeline processes N articles/hour". Different features get different CAP choices: browsing/search favours availability; booking/payment and Tereka balances favour consistency.
  - Drive Button pipeline is a data-flow problem: write the numbered flow (ingest article → extract places → match to inventory → generate button → publish) before drawing boxes.

## Hello Interview (Evan King) — Design Ticketmaster (https://www.youtube.com/watch?v=fhdPyoO6aXI)
**A booking system is two systems with opposite needs: an available, cacheable, searchable read side and a strongly consistent, contention-handling write side; reserve-then-confirm with expiring holds is the core pattern.**

- **Mental models / first principles**
  - Functional core: search events → view event (seat map) → book. Found by walking the user flow backwards from "book".
  - CAP per sub-system, not per product: strong consistency for booking (no double booking: a seat belongs to exactly one user), high availability for search/view (a new event appearing a few seconds late is fine). Saying "consistency" for the whole system is the mid-level answer.
  - Read:write ratio roughly 100:1 (about 1% conversion), so the read path dominates scaling.
  - Access pattern is bursty, not uniform: quiet most days, then tens of millions arrive at once for Taylor Swift / Super Bowl / World Cup. "Scalability" must be stated as "absorb surges for hot events".
  - Booking is inherently two-phase: pick a seat → hold it ~10 min while paying → confirm or release (same as airline seat selection).
- **Mechanisms**
  - Entities: Event, Venue, Performer, Ticket (seat, price, status, event FK, user FK when booked).
  - API: `GET /events/:id` (event + venue + performer + tickets for seat map); `GET /search?term&location&type&date` returning *partial* events; `POST /bookings/reserve {ticketId}`; `PUT /bookings/confirm {ticketId, paymentDetails}`.
  - Security: never put `userId` in the body (anyone could book as someone else); derive the user from a JWT/session in the header.
  - Services: API gateway (routing, auth, rate limiting) → event CRUD service, search service, booking service → Postgres. Chose Postgres for ACID transactions and relational joins, but says SQL vs NoSQL is a stale debate: state the properties you need (e.g. DynamoDB also offers transactions) and pick the one you know.
  - Payment: hand off to Stripe (PaymentIntents). Stripe processes asynchronously and calls back via a registered webhook; on success mark ticket `booked` with user ID.
  - Expiring holds, three escalating answers:
    1. Status `reserved` + `reserved_at`; queries treat stale reservations as available. Works, but the status column lies and two fields must stay consistent.
    2. Cron job every N minutes resets stale reservations. Mid-level pass; but a seat can be held up to 10 + N minutes (e.g. 19 min).
    3. Distributed lock in Redis: `ticketId → true` with 10-min TTL, no DB write on reserve. Seat-map read = DB tickets with status available minus those present in Redis. Expiry is automatic and exact. Must be external (not in-process) because booking service instances scale horizontally and need one shared view.
  - If Redis dies: holds from the last 10 minutes vanish; several users may reach payment for the same seat. Postgres ACID on the final `available→booked` write still guarantees only one wins; the others get an error. Consistency preserved, UX degraded; a product decision he'd accept.
  - Search deep dive: `LIKE '%term%'` = full table scan. Use Elasticsearch: inverted index (term → event IDs) plus geospatial indexes, combining term + location + date filters.
  - Don't use Elasticsearch as primary store (weak durability, no complex transactions; his first startup learned this the hard way). Keep Postgres primary and sync: (a) dual-write in app code (must handle partial failure / retries / rollback), or (b) CDC: DB change stream → worker → ES. ES has limited write throughput because each write updates indexes; high write volume needs a queue + batching. Here events change rarely (tens-thousands/day), so direct CDC is fine.
  - Caching search: OpenSearch per-shard query cache (LRU over recent queries); Redis/Memcached keyed by normalised query with invalidation; or CDN caching of the search API response for ~30-60 s. CDN loses value as query permutations grow (raw lat/long kills hit rate; city names OK) and breaks if results become personalised.
  - Stale seat map: data goes stale seconds after load. Options: long polling (cheap, no new infra, fine for 1-5 min page sessions) or SSE (persistent, server→client only, which is all that's needed; WebSockets are bidirectional and unnecessary here).
  - Hot events: a real-time map just goes black in milliseconds as 1M users fight for 10-100k seats. Fix: **virtual waiting queue** as a choke point, enabled per event by admin. Redis sorted set (by arrival time, or randomised for fairness), admit users in batches as seats are booked, notify via SSE / admission token. Simple, but it protects the backend and gives a better UX.
  - General scaling: managed API gateway + horizontally autoscaled services on CPU/memory. Shard Postgres by event ID (most queries) or venue ID if geo-distributing. Cache Event/Venue/Performer in Redis aggressively (rarely change; can bound to upcoming events); never cache ticket availability, the only dynamic part.
- **Decisions & trade-offs**
  - Cron vs TTL lock: cron is simpler but imprecise; TTL lock is exact but adds an infra dependency whose failure must be reasoned about.
  - Dual-write vs CDC: dual-write is simpler but leaves partial-failure handling in app code; CDC decouples but adds a stream and lag.
  - Long polling vs SSE vs WebSocket: pick the least capable channel that meets the need.
- **Rules of thumb**
  - Go deep on 1-3 areas; drive deep dives from the NFR list; it's fine to add a missed NFR (he added "low-latency search" mid-design).
  - Do math only when it decides something (e.g. does Postgres need sharding?).
  - Finish by checking every functional and non-functional requirement against the design.
  - The best answer is often the simple-but-clever one (waiting room), not the most complex.
- **Failure modes & gotchas**
  - Forgetting hold expiry → seats reserved forever by abandoned sessions.
  - Using a search engine as source of truth.
  - (note: the Redis lock must be acquired atomically, e.g. `SET key val NX EX 600`; a separate check-then-set lets two users grab the same seat. The final DB write should also be conditional, e.g. `UPDATE ... SET status='booked' WHERE id=? AND status='available'`. Also, Stripe webhooks can arrive more than once or out of order, so the confirm handler must be idempotent, keyed on the PaymentIntent ID; and handle the case where payment succeeds after the hold expired: refund or honour.)
- **Relevance to Sam**
  - Trameter booking (Viator, RateHawk) maps directly: search/browse is the available, cached side; booking is the consistent side. RateHawk/Viator have their own hold/prebook → book steps; mirror them with an explicit state machine (searched → held → paying → confirmed/failed/expired) and TTL'd holds, and reconcile with supplier status when callbacks or responses are lost.
  - Never trust a client-sent user ID; derive from auth.
  - Trameter location/event search should sit on a search engine (ES/OpenSearch, or Postgres FTS + PostGIS while small), fed from Postgres via CDC, never as primary store.
  - Hot-launch surges (a viral Drive Button article, a Riselist campaign) → waiting room / admission control rather than hoping autoscaling keeps up. Cloudflare Waiting Room offers this off the shelf.
  - Tereka: same rule as booking for anything touching money: ACID store, conditional updates, idempotent webhook handlers.

## Hello Interview (Evan King) — Design Uber (https://www.youtube.com/watch?v=lsKU38RKQSo)
**Proximity matching = a write-heavy, ephemeral location index (in-memory geohash) plus a short-TTL distributed lock so one driver gets one offer at a time; queue and regionalise to survive surges.**

- **Mental models / first principles**
  - Functional core: (1) enter source + destination → fare estimate; (2) request a ride → matched in real time with a nearby driver; (3) driver accepts/denies and navigates to pickup then drop-off. Out of scope: multiple car types, ratings, scheduled rides.
  - NFRs, quantified and specific: match in <1 minute (or fail with "no drivers"); strong consistency *of matching only* (ride↔driver is 1:1; no driver flooded with simultaneous offers); high availability everywhere else; absorb surges (stadium exit, New Year's Eve: hundreds of thousands of requests in one region). Out of scope listed explicitly: GDPR, monitoring, CI/CD.
  - Uber is the hardest "proximity search" problem; Yelp and Find My Friends reuse the same parts.
  - Location is a separate entity: drivers' *current* position is hot, ephemeral data, unlike durable ride records.
- **Mechanisms**
  - API: `POST /ride/fare-estimate {source, destination}` → partial Ride {id, eta, fare}; persist the estimate as a Ride row (status `fare_estimated`) even if not booked, useful for analytics; `PATCH /ride/request {rideId}` (async, returns 202-ish); `POST /location/update {lat,lng}` from drivers every N seconds; `PATCH /ride/driver/accept {rideId, accept}`; `PATCH /ride/driver/update {rideId, status}` → returns next lat/lng (destination after pickup, null after drop-off). Identity from JWT/session header, never from body.
  - Don't waste time on obvious types (lat is a number); spell out only non-obvious ones like enums.
  - Services: managed API gateway (routing, LB, auth, TLS termination, rate limit) → Ride service (fare estimate via third-party maps ETA × simple pricing; real Uber uses ML) → primary DB; separate **Ride Matching service** because it is compute-heavy, async and long-running (scale and own independently); Location service writing a Location DB; Notification service (APNs / Firebase Cloud Messaging) to push offers to drivers.
  - Matching flow: get drivers within radius → filter by driver status (available/in-ride/offline) → offer to one driver at a time with a ~5-10 s timeout → on accept, set ride.driverId, status matched.
  - **Back-of-envelope only where it decides something**: ~6M drivers, assume 3M active, update every 5 s → **600k writes/s** into the location store.
  - Location store options:
    - Postgres with lat/lng B-tree indexes: B-trees are 1-D, so a 2-D bounding box scans many rows; he cites ~2-4k TPS as the ceiling. Bad. (note: a tuned modern Postgres on big hardware does far more than 2-4k simple writes/s, tens of thousands+; the conclusion still holds for 600k/s of constantly-updating rows.)
    - PostGIS (quad-tree-style/GiST index) + a queue that batches writes: fixes query shape but adds staleness from batching and expensive re-indexing of a density-adaptive tree. Acceptable mid-level answer.
    - **Redis (cluster) with geohashing** (GEOADD/GEOSEARCH): in-memory, ~100k to ~1M ops/s per well-sized cluster; geohash is a string from recursive equal-size subdivision (base-32), prefix = coarser area, no extra tree to maintain. Best answer.
  - Quad-tree vs geohash: quad-tree adapts to density (good for Yelp: dense NYC, empty ocean) but hates frequent updates; geohash is density-blind but cheap to compute and update, so it wins for high-write moving objects. Uber built **H3**, a hexagonal hierarchical grid (hexagons have uniform neighbour distances, unlike squares' corner-vs-edge distances).
  - Cut write load at the source: adaptive client-side updates based on driver status (not accepting → no updates), speed (parked 20 min → none), proximity to demand hotspots. Maybe 600k → ~100k/s.
  - Consistency of matching, two invariants:
    1. A ride is offered to one driver at a time: easy, because one matching instance owns one ride request; a simple loop (lock next driver → notify → wait ~10 s → next).
    2. A driver receives one offer at a time across *many* matching instances: needs shared state. A `request_sent` status column gets stuck if the driver ignores it; a cron cleanup adds up to (cron interval − 5 s) of wrongly blocked driver. Best: distributed lock `driverId` with TTL ≈ offer window (5-10 s) in Redis, or a DynamoDB lock table with TTL to avoid another technology.
  - Surges: put a **ride request queue** in front of matching. Partition by fine-grained region so a hard-to-match rural request doesn't block a Manhattan one (FIFO head-of-line blocking). Bonus: if a matching worker dies mid-match, the un-acked message is redelivered.
  - Availability: horizontally scaled services behind load balancers; DynamoDB as primary store; replicate the whole stack per region/datacentre (NE, SW, NW), with user data replicated for travellers. Regionalisation also makes queue partitioning natural.
- **Decisions & trade-offs**
  - Accuracy vs write load (update interval); freshness vs throughput (batching); density-adaptive vs write-cheap spatial index; separate lock store vs consolidating into the primary DB.
- **Rules of thumb**
  - Separate services when workloads differ in compute profile, sync/async nature, or ownership, not by default.
  - Fix load at the source (smarter clients) before scaling the sink.
  - Choose spatial index by write rate and density skew.
  - Any "claim" that must expire → TTL lock, not status column + cron.
- **Failure modes & gotchas**
  - Many matching instances all picking "closest driver" → driver gets 100 simultaneous offers after a concert.
  - Stuck statuses when a party never responds.
  - FIFO queues create head-of-line blocking across unrelated regions.
  - (note: lock acquisition must be atomic, `SET driver:ID 1 NX PX 10000`; GET-then-SET races. For critical locks on multi-node Redis, Redlock's safety is debated (Kleppmann's critique); use fencing tokens or a conditional DB write for the final assignment, e.g. `UPDATE rides SET driver_id=? WHERE id=? AND driver_id IS NULL`.)
- **Relevance to Sam**
  - Directly relevant to Trameter's location work: GeoNames/OSM POIs are static and density-skewed → PostGIS/quad-tree/R-tree style indexes are right; anything moving (vehicles, live transit from GTFS-RT) → geohash/H3 in an in-memory store. H3 is a strong default for aggregations and "nearby" bucketing over the 6M-row location dataset.
  - Provider holds (RateHawk prebook, Viator availability holds) are the same "expiring claim" pattern: TTL locks plus a conditional final write.
  - Queues partitioned by region/supplier stop one slow supplier (e.g. Viator latency spike) from blocking all bookings: per-supplier queues and worker pools (bulkheads).
  - Persisting every fare/price quote as a row (even unbooked) gives conversion analytics for free; Trameter can store every search/quote shown for funnel analysis and price-change disputes.

## Jordan (Jordan has no life) — Systems Design in an Hour (https://www.youtube.com/watch?v=iYIjJ7utdDI)
**A one-hour survey of the building blocks (storage engines, transactions, replication, sharding, streams, caches, LBs, consensus) and the ~8 recurring design patterns that cover ~90% of problems; recognising the pattern is most of the work.**

- **Mental models / first principles**
  - Disk locality: keep data read together stored together; sequential I/O beats random I/O. Indexes trade write cost and space for read speed.
  - Most "design X" problems are a few patterns in disguise (contending updates, derived data, fan-out, proximity search, job scheduling, aggregation, idempotency, durable data). Identify the bucket first.
  - "NoSQL is more scalable" is misleading: NoSQL drops features (cross-shard transactions and joins) and forces single-partition access patterns, *that* is what scales.
- **Mechanisms**
  - *Storage engines*: append-only write-ahead log = fastest writes, O(n) reads. Hash index: keys in memory → O(1) point reads/writes; keyset must fit in RAM; no range queries. **B+ tree**: sorted on-disk pages, O(log n), great for range queries; slower writes (in-place updates). **LSM tree + SSTables**: writes to in-memory sorted tree (memtable), flushed to sorted immutable files; reads check memtable then SSTables newest→oldest; background compaction merges; Bloom filters / sparse indexes speed reads. Write-optimised.
  - *Transactions (ACID)*: atomicity via WAL (replay or discard uncommitted on crash). Serialisability via: true single-threaded execution (VoltDB); pessimistic concurrency (locks; better under high contention); optimistic concurrency (validate at commit, abort on conflict; better under low contention). Transactions simplify reasoning but cost throughput.
  - *Row vs column storage*: rows for OLTP (fetch a whole profile); columns for analytics (read 2 of 200 columns, great compression).
  - *Serialisation*: JSON for flexible schemas; Protocol Buffers (schema + numbered field tags, so field names aren't sent) for compact typed messages across languages.
  - *Replication*: via a replication log. Sync = no stale reads but any replica down blocks writes; async = eventual consistency.
    - Single-leader: simple default; write throughput capped at the leader; failover causes write downtime; async lag can lose the last writes on failover.
    - Multi-leader: more write throughput, but write conflicts. Resolutions: last-write-wins (timestamps drift, silently drops data); store **siblings** detected with **version vectors** (per-leader counters; if neither vector dominates, the writes are concurrent → keep both, client merges); automatic merge via CRDT-style types (counters, sets, sequences).
    - Leaderless (Dynamo-style): write/read to many nodes; no failover; tail latency = slowest node of the quorum. Quorum: W + R > N (e.g. N=3, W=2, R=2) so read and write sets overlap.
  - *Sharding*: aim for single-shard reads and writes (a multi-shard op is as slow as the slowest shard); avoid hotspots. Key-range partitioning keeps range queries but skews (many names start with A/J). Hash partitioning balances but kills range queries. Never `hash % N` (adding a node reshuffles most keys); use **consistent hashing** (ring; new node takes only a slice from its neighbour; virtual nodes for balance).
  - *Secondary indexes under sharding*: local (per-shard; cheap writes, scatter-gather reads) vs global (partitioned by indexed field; fast reads, writes touch multiple shards). Keep global indexes in sync by 2PC (coordinator: prepare → commit; expensive, blocking) or async forwarding (eventually consistent).
  - *Batch processing*: MapReduce/Spark handle worker death, stragglers, retries and checkpoints over huge datasets in distributed FS / object stores.
  - *Stream processing*: producer → broker → consumer. In-memory brokers (RabbitMQ/SQS-style): round-robin to competing consumers, high parallelism, no ordering, messages deleted on ack, broker RAM can overflow. Log-based brokers (Kafka): durable partitioned log, consumer offsets, replayable, ordered per partition, one consumer per partition per group. Stateful stream processors (Flink) checkpoint state + offset so recovery doesn't replay from scratch.
  - *Other stores*: search index (inverted index); distributed FS (HDFS; compute near data); graph DB (non-native = edge table with index, slows log-n as it grows; native = on-disk pointers, random I/O); object store (S3; cheap, no compute); time-series DB (columnar, compressed, sequential inserts, time-range caching); geospatial index (geohash/quad-tree turn 2-D into 1-D sortable keys so proximity = prefix/range scan); coordination service (ZooKeeper/etcd; consensus; slow, only for critical metadata: leader, partition map, locks).
  - *Caching*: LRU eviction; replicate and shard caches. Write-through (cache + DB together; consistent, slower writes); "write-around" as he describes it (write DB, read through cache, fill on miss; misses cost two reads); write-back (write cache, flush async; fastest, but others reading the DB see stale data and a crash loses data). CDN = geo-distributed cache for static assets.
  - *Load balancing*: round robin; consistent hashing for cache affinity; L4 (IP/port) vs L7 (reads HTTP content). LBs themselves need HA: active-active, or active-passive with heartbeats via a coordination service.
- **The patterns (most reusable part)**
  1. **Contending updates** (counters, hot inventory): avoid single-row lock contention with multi-leader + mergeable types (CRDT counters/sets) or by funnelling through a stream and writing mini-batches.
  2. **Derived data** (global indexes, read views, search): prefer CDC → log broker → transform → target store (eventually consistent) over 2PC unless perfect sync is required.
  3. **Fan-out** (~50% of problems: feeds, notifications, stock tickers, mutual friends): push work to the write path asynchronously via log broker + consumer into per-user caches; hybrid for celebrities (popular items go to a shared cache and are pulled at read time).
  4. **Proximity search** (Uber, Yelp, Airbnb): geospatial index; shard by geographic cell, using many small partitions moved dynamically because density is uneven (NYC vs Wyoming).
  5. **Job scheduling** (job scheduler, video transcoding): use an in-memory/competing-consumer queue, not a partitioned log, since a slow job in a log partition blocks everything behind it while other workers idle.
  6. **Aggregation** (metrics, logs, enrichment joins): batch job works but is slow; better to partition the stream by aggregation key and aggregate in Flink/Spark Streaming.
  7. **Idempotency** (exactly-once effects: job outputs, confirmation emails): idempotency key checked before acting; dedup on the receiving side too; for third-party side effects you don't control, true exactly-once may be impossible.
  8. **Durable data** (financial transactions): sync replication to all kills availability; use consensus (Raft/Paxos) to build a replicated log/ledger, then CDC to build per-user query views.
- **Decisions & trade-offs** (summarised): B-tree vs LSM (read vs write optimised); pessimistic vs optimistic locking (by contention level); sync vs async replication; key-range vs hash sharding; local vs global secondary index; in-memory vs log broker (throughput/no order vs replay/order); write-through vs cache-aside vs write-back.
- **Failure modes & gotchas**
  - LWW silently loses user writes; clock skew makes "latest" a lie.
  - Async failover drops recent writes.
  - Modulo hashing → mass reshuffles on resize.
  - In-memory brokers run out of RAM when consumers lag.
  - Head-of-line blocking in log partitions for uneven jobs.
  - (note: corrections: (a) consensus protocols like Raft/Paxos are majority-quorum replication with leader election, *not* two-phase commit; 2PC is atomic commit across different participants and blocks if the coordinator dies. (b) Fencing tokens are monotonically increasing numbers issued with a lock/lease; the storage system rejects writes carrying an older token. That's a protection against zombie lock holders, not just dedup. (c) What he calls write-around is usually called cache-aside / lazy loading; true write-around means writes skip the cache. (d) W+R>N alone doesn't give linearisability (sloppy quorums, concurrent writes). (e) The spinning-disk framing is dated; on NVMe SSDs random I/O is far cheaper, though sequential writes still matter for write amplification and LSM design.)
- **Relevance to Sam**
  - Pattern map for Trameter: supplier inventory/price sync into a search index = *derived data* (CDC from Postgres → Kafka/Redpanda or Debezium → OpenSearch). Drive Button pipeline over many articles = *job scheduling* (competing-consumer queue, so one slow article/LLM call doesn't block others) + *idempotency* (re-running an article must not inject duplicate buttons; key on article ID + content hash). Booking confirmation emails and supplier book calls = *idempotency keys* end to end. Location/"near me" = *proximity search*.
  - Tereka: *durable data* pattern: append-only ledger of money events as source of truth (single Postgres with sync replica or managed HA like Aurora/Cloud SQL/Neon is a sane consensus-backed choice), derived per-user balance views. Never LWW for money.
  - GeoNames/OSM analytics: columnar Parquet + DuckDB fits the column-store point; LSM-backed stores (RocksDB/Cassandra) only if write-heavy ingestion appears.
  - Real companies: Discord moved messages Cassandra → ScyllaDB (LSM, partition-key design); Twitter's timeline is the fan-out hybrid; Uber/Netflix use Kafka + Flink for aggregation; Stripe's idempotency keys are the canonical API idempotency design.

## Arpit Bhayani — How to approach System Design? (https://www.youtube.com/watch?v=1r9bPisYaOQ)
**Two ways to grow a design: spiral out from a confident core, or evolve a day-zero MVP one scale step at a time. Either way, fence the scope, ask clarifying questions, challenge every decision, and divide and conquer.**

- **Mental models / first principles**
  - System design starts from a customer/business need translated into product requirements; the "system" might be an end-to-end app, an internal microservice whose customer is another team, a library, or shipped hardware.
  - Three layers of design: **high-level architecture** (services, interactions, persistence; bird's-eye); **logical design** (business logic, algorithms, core data structures, storage and persistence techniques); **physical design** (storage/IO, instance types, CPUs/GPUs, capacity, backup and restore, data pipelines). At work you owe all three; in an interview, pick one and do it well.
- **Mechanisms: the two approaches**
  - **Spiral**: choose the core (e.g. the database), then grow outward: API servers around it → more services each with their own DB (e.g. payments + payment gateway) → supporting mechanisms (retry for failed payments). Use when the problem is well understood and you're confident in each decision; it's fast and predictable.
  - **Incremental MVP** (non-concentric ellipses: the system may drift in unexpected directions): day-zero = one API server + one DB. Each new scale level forces the next change: more users → load balancer + multiple API servers; DB choking → read replicas; slow synchronous work → message broker + async workers; then split into services. Use when the solution is unclear: solve only the next bottleneck.
- **Decisions & trade-offs**
  - Spiral risks over-confidence in a wrong core; MVP risks local fixes that need rework later but avoids speculative complexity.
  - Questioning a requirement can collapse the design: "does this really need to be real-time?" can remove WebSockets entirely and make the system synchronous/simpler. HTTP vs gRPC, sync vs async: make each choice deliberate.
- **Rules of thumb / checklist**
  1. Every system is infinitely buildable: **fence the scope** to what can ship in the time you have (e.g. two weeks), and commit only to that.
  2. **Seek clarifications**: will requirements change? What happens if component A breaks? Is 5 minutes of downtime acceptable?
  3. **Ask critical questions that challenge decisions**, including your own and the stakeholders'. Independent thinking is the valued skill.
  4. **Divide and conquer**: break into sub-problems, solve each well, compose.
- **Failure modes & gotchas**
  - Taking the problem statement as given (building real-time when batch would do).
  - Unbounded scope: designing everything, shipping nothing.
  - Designing for scale you don't have yet instead of the next step.
- **Relevance to Sam**
  - Tereka and new Riselist tools: use the incremental MVP path (one app server + managed Postgres + backups → LB → replicas → queue), adding pieces only when a measured bottleneck appears.
  - Trameter booking, a well-understood domain: spiral from the core (booking state machine + ledger in Postgres) outward to supplier adapters (Viator, RateHawk), retries/reconciliation, notifications.
  - Physical design matters for Sam's data work: backup/restore plans, instance sizing and data-pipeline structure for the GeoNames/OSM jobs are part of "the design", not afterthoughts.
  - Challenge "real-time" requirements in the Drive Button pipeline: if articles can be processed in batches, a scheduled batch job is far simpler and cheaper than streaming.
