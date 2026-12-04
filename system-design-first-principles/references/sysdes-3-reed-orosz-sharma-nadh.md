# sysdes-3 — cross-cutting principles

1. **Isolate every bottleneck so faults can't cascade.** Use async messaging, per-destination queues/workers, and best-effort sends that don't block the sender. A sick node or slow dependency should only back up traffic *to itself*. (Rick Reed, WhatsApp Erlang Factory 2014)
2. **Single writer per key instead of locks.** Hash each record/user to one process or one owning node so operations on it are serialized without transactions, and replication flows one way. (Rick Reed, WhatsApp)
3. **Key-hash dispatch for deterministic work; FIFO dispatch for variable-latency work.** This avoids head-of-line blocking. Likewise, split read and write queues and split heavy and light job queues. (Rick Reed, WhatsApp; Kailash Nadh, Zerodha)
4. **Measure before you fix; bottlenecks hide in odd places.** Examples: a dispatcher's lock, one timer wheel, hash coincidence between two layers (a 2-line seed change gave 4x), selective-receive backlogs. (Rick Reed, WhatsApp)
5. **Fewer, bigger machines keep ops complexity down; keep headroom.** WhatsApp ran ~1M connections per box although 2M was possible. Kleppmann: modern hardware means far more workloads fit on one machine, so shard across machines only when forced. (Rick Reed; Martin Kleppmann)
6. **You can't simulate production at scale, so roll out to a slice and iterate.** Dogfood heavily (employees, then their families, as a beta ring) before a broad release. (Rick Reed; Jean Lee)
7. **Cache by access pattern.** Most messages are read within ~60 s, so a write-back cache served 98.7% of reads. Evict pathological keys (giant mailboxes) that pollute the cache. (Rick Reed, WhatsApp)
8. **Put a connection pooler in front of Postgres early.** Connections are processes that eat RAM; this is the first invisible wall. (Akhil Sharma, Instagram Postgres)
9. **Separate logical partitioning from physical placement.** Create thousands of logical shards mapped to a few nodes, so growth = move shards + update the mapping, with no data rewrite. Pick the shard key by the dominant query, because it's effectively permanent. (Akhil Sharma, Instagram)
10. **Time-ordered 64-bit IDs from day one** (timestamp | shard | sequence; or UUIDv7 today). They need no coordinator and no SPOF, and they sort by time. Avoid random UUIDv4 primary keys and central ticket servers. (Akhil Sharma, Instagram)
11. **Boring tech + a finite complexity budget.** Diagnose why the current system struggles before switching; spend new-infra budget only on genuinely new problem classes. (Akhil Sharma; Jean Lee on WhatsApp's minimalism)
12. **Never run slow, heavy queries synchronously in the request path.** Queue them, admit them at the DB's sustainable rate, write results to a disposable cache, and let the app poll or read. Demand spikes then become longer queues, not outages. (Kailash Nadh, Zerodha DungBeetle)
13. **Keep reporting/analytics apart from the OLTP source of truth.** Use a central middleware, not per-app logic, and use disposable caches reset by infra operations (swap the disk) rather than mass deletes. (Kailash Nadh, Zerodha)
14. **Don't trust networks, failure detectors or clocks.** Latency is unbounded, "crashed" may mean partitioned, clocks drift, and client timestamps can be forged. Design correctness around this, and expect routine faults at scale. (Martin Kleppmann; WhatsApp's VLAN-drop outage as a live example, Rick Reed)
15. **Availability is a business trade-off; the engineer's job is to make it explicit.** Single zone vs multi-region vs multi-cloud costs compute, people and consistency, and geopolitical/provider risk is now a real input. (Martin Kleppmann)
16. **Cost should track load at both ends.** Scale down cheaply (serverless) as well as up. Know your cost per user; WhatsApp even used a $1/yr fee to throttle growth and break even. (Martin Kleppmann; Jean Lee)
17. **Integrate data through an append-only log / change stream** (Kafka, Postgres logical replication/CDC), not app-level dual writes. (Martin Kleppmann on Kafka's origin; Akhil Sharma on logical replication)
18. **One sharp persona and ruthless "no" protect quality and reliability.** WhatsApp designed for "grandma on an old phone in a remote village," and its one visible metric was days since the last outage. (Jean Lee)
19. **Small, senior, high-ownership teams beat process-heavy large ones.** Most process solves problems that scale creates. Pair this with cheap safety nets: flags and staged rollout. (Jean Lee / Gergely Orosz)
20. **With AI writing more code, verification becomes the bottleneck.** Use property tests, model checking (TLA+/FizzBee) and, for critical invariants, proofs; LLMs are making these cheaper. (Martin Kleppmann)

---

## Rick Reed (WhatsApp) — Erlang Factory 2014: "That's 'Billion' with a 'B': Scaling to the Next Level at WhatsApp" (https://www.youtube.com/watch?v=c12cYAUTXXs)
**Core idea: at extreme scale, throughput survives only if every bottleneck is isolated (decoupled, async, partitioned) so a local fault never cascades — and you find bottlenecks by measuring, then fix them surgically, even inside the runtime.**

- **Mental models / first principles**
  - "An airplane that can never land but must keep being rebuilt bigger": the system is upgraded live (Erlang hot-loading, rolling restarts); downtime is not a tool you get to use.
  - Operational complexity scales with *node count*, not core count. So buy very large boxes and exploit SMP scaling to keep the fleet small. ~10 Erlang engineers ran dev *and* ops for ~450–500M monthly users (~40M users per engineer; caveat: SoftLayer ran hardware/network underneath).
  - The architecture is deliberately boring: clients -> chat front-ends -> backend services -> transient storage. Messages and media are stored only while in transit (until the recipient's phone picks them up).
  - Scalability is "clearing a minefield": detect and defuse bottlenecks before they blow up. Spikes come from world events (goals in live sport, New Year's midnight), RAM failures, network faults, bad pushes.

- **Mechanisms (with numbers, early 2014)**
  - Load: 19B msgs in / 40B out per day; peak ~147M concurrently connected phones; 230k connects/disconnects per second; peak ~350k msgs/s in, ~700k out, but ~1.6M protocol msgs/s once you add notifications and presence (typing, online). Christmas Eve media egress peaked at 146 Gb/s; one New Year image was forwarded 32M times.
  - Hardware: ~550 servers, ~150 chat servers holding ~1M phones each (down from 2M two years earlier because of more headroom, more active users and more logic moved into the front ends), ~250 multimedia servers; dual 10-core Ivy Bridge, 64–512 GB RAM, SSD for reliability (HDD for video due to cost), dual-link GigE front and back; ~11,000 cores. FreeBSD 9.2 + Erlang R16B01 with custom patches.
  - Mnesia (in-memory DB): multimedia metadata ~18B records, ~2 TB RAM across 16 partitions; some backends do ~75k writes/s per box.
  - **Decoupling**: async everywhere; Mnesia used `async_dirty` (no transactions); `call` only when data must come back, with timeouts instead of monitors; `cast` with `nosuspend` for best-effort sends so a sick downstream node doesn't suspend upstream processes; large distribution buffers to absorb blips; per-destination-node proxy processes so a jammed link only backs up traffic to that node.
  - **Parallelism**: single gen_server -> "gen_factory" (dispatcher + workers) -> "gen_industry" (many dispatchers) once the dispatcher's lock became the bottleneck. Workers chosen by key hash for DB work (so one record is always touched by one process = consistency without transactions), but FIFO dispatch for variable-latency work to avoid head-of-line blocking.
  - **Partitioning**: services split 2–32 ways (mostly 32), addressed via pg2. Nodes paired: primary for one partition, secondary for its peer's. Mnesia "islands" of only 2 nodes; each fragment is written by one node only, so replication flows one way (less lock contention, simpler ops, schema ops can complete under load).
  - Separate read and write queues so write latency doesn't block fast reads.
  - **Offline-message store**: ~50% of messages are fetched within 60 s, so they added a write-back cache with ~20 s sync delay; 98.7% of mailbox "pops" served purely from cache; cache also buffers I/O stalls during spikes. Huge mailboxes (users in tons of groups) are evicted from the cache because they polluted it.
  - Runtime patches: multiple Mnesia transaction managers for async_dirty replication; Mnesia data dir across multiple drives; round-robin async file I/O threads (BEAM hashed each file port to one thread -> head-of-line blocking); one timer wheel per scheduler (millions of connections resetting timers = lock contention); skip queuing redundant table dumps; load tables from a nearby node instead of cross-continent.
  - **Hash coincidence bug**: doubling hosts made throughput *drop*. Partition selection and ETS's internal linear hash both used phash2, so records clustered into few buckets (max chain >2,000 vs target ~7; ETS splits on *average* chain length so never noticed). A two-line seed change gave ~4x speed-up.
  - Wide-area "wandist": a dist-like transport over TCP that meshes only nodes that need to talk, with single-hop pg2-aware routing across data centres, to cap full-mesh cluster growth.

- **Decisions & trade-offs**
  - Dirty async writes + single-writer-per-key buys huge throughput at the cost of transactional guarantees; consistency comes from routing, not locks.
  - Fewer, bigger boxes = fewer things to operate but bigger blast radius per box (they keep headroom: 1M not 2M connections).
  - Power-of-two partitioning is simple but each step doubles (32->64->128); he flagged it would soon need something smarter (note: consistent hashing / virtual shards with rebalancing is the usual answer).

- **Rules of thumb**
  - Measure first (lock counting, ETS stats, queue lengths); the cause is often a non-obvious contention point.
  - Keep ≤ ~8 processes concurrently touching one table/fragment.
  - Use `call` only when you need the answer; otherwise fire-and-forget with timeouts.
  - Can't simulate this load: roll risky changes to a small slice of production, iterate, then roll wide. Versioned platform builds (OTP + patch set) deployed by rolling restart.
  - Cache by access pattern (most data is read back within seconds) and exclude pathological keys.

- **Failure modes & incidents**
  - Feb 22, 2014 outage (not load-related): a backend router dropped a VLAN -> mass node disconnect/reconnect -> cluster entered an unseen unstable state; pg2 message queues went 0 -> 4M in seconds. They had to "land the plane": full stop and cold restart, first in years. Found one over-coupled subsystem during recovery; patched pg2 to cut its messaging storm.
  - Mnesia network partitions: alert fast, keep running split, then manually reconcile via dump-and-load each side.
  - Loading huge tables (~1M records/s, 16 parallel loaders): fragments finish together and dump together, replication backlog then passes a "point of no return" and the node crashes. Selective-receive loops in Erlang are a recurring cause of runaway backlog.
  - Ops tooling doesn't scale past ~250 nodes of shell windows; need purpose-built cluster status/control.

- **Relevance to Sam**
  - Trameter supplier calls (Viator, RateHawk) have non-deterministic latency: use per-supplier isolated worker pools/queues (bulkheads) and FIFO dispatch so one slow supplier never blocks searches against the others.
  - Route all writes for one booking/user through one worker (key-hash) to get ordering without heavy locking; Tereka can do the same per user ledger.
  - Write-back cache idea maps to Drive Button: most generated buttons/articles are re-read soon after creation.
  - Big events (holiday sales, viral posts) are your "New Year's midnight": keep headroom and test changes on a traffic slice first.

## Jean Lee with Gergely Orosz (The Pragmatic Engineer) — Building WhatsApp with Jean Lee (https://www.youtube.com/watch?v=5Kn32cIWPSY)
**Core idea: a tiny, senior, high-trust team that says "no" to almost everything and obsesses over reliability on the weakest device can out-ship a 10,000-engineer org; most process exists to solve problems created by scale, not by the work.**

(Mostly an org/product-culture interview; light on architecture. Jean was engineer #19, joined 2012, through the 2014 $19B Facebook acquisition, later EM who opened WhatsApp London.)

- **Mental models / first principles**
  - Design target = "a grandma in a remote village on an old phone." That one persona drove: lightweight app, works on any device, very simple UX, and *native* clients on 8 platforms (iOS, Android, BlackBerry, Windows Phone, Nokia S40, S60/Symbian, KaiOS briefly, web) rather than a cross-platform layer, because cheap phones were where the users were.
  - Reliability *is* the product for a utility. The one metric displayed in the office was a countdown of days since the last outage. New Year's Eve ("everyone says happy new year at the same moment") was the annual stress test; surviving it was celebrated.
  - Saying no is a design tool. Founders (Jan Koum, Brian Acton) rejected ~99% of feature ideas while competitors (WeChat, Kakao, etc.) piled on stories and gimmicks. Features like video calling were built and dogfooded for a long time and shipped only when quality was certain.
  - Small teams are fast because communication cost is low, not because of tooling. Under 30 engineers served ~450M MAU at acquisition; Skype at the time had ~10,000 engineers with Scrum everywhere and was out-shipped.
  - Unit economics as a control loop: costs split ~1/3 servers, ~1/3 salaries, ~1/3 SMS verification codes. The $1/year fee (first year free, only in some countries) roughly covered all costs (break-even) and was deliberately used to *slow growth* so infra spend stayed manageable. An ~$8M Sequoia round was held untouched as a safety buffer. Facebook removed the fee after the acquisition and growth sped up.

- **Mechanisms (how the team actually worked)**
  - Backend in Erlang (picked after they used a tool built on it); see Rick Reed's talk (above) for the "rebuild the plane in flight" framing.
  - No routine code review: a founder did one deep, interview-style review of your first commit, asking about the problem, alternatives and edge cases; after that engineers pushed straight to production. Peers read each other's commits and discussed them in WhatsApp groups.
  - No canarying/feature-flag/experiment infrastructure in the early days; the safety net was heavy internal dogfooding before every release, with Jan acting as "chief QA officer" trying hard to break builds. Big features (voice/video) were enabled for employees' family members as a beta ring for a long time.
  - No stand-ups, sprints, TDD, design docs or blameless-postmortem documents; outages were discussed in the server team's group chat. Everyone knew who owned what, so blame was unnecessary.
  - Hiring: mostly senior (most of the first ~19 over 30, many ex-Yahoo), plus experienced, self-managing contractors in Europe; system-design-style conversations, no LeetCode early on; founders closed candidates in person within days.

- **Decisions & trade-offs**
  - Native per platform = more expensive, harder hiring (Symbian specialists), but best performance on low-end hardware. Cross-platform would have been cheaper but worse for the target user.
  - Polish-then-launch vs launch-early-and-iterate: for a communication utility where trust and reliability are core, they chose polish. (note: modern practice would add flags/canaries; WhatsApp got away without them partly because of tiny surface area and deep dogfooding.)
  - Minimal process works only with small headcount and very high hiring bar. As the London office grew past the point where you knew everyone's name (~18 months), it became "big tech."

- **Rules of thumb**
  - Pick one sharp persona and let it veto features.
  - Give new hires one deep review, then real ownership; responsibility makes most people step up.
  - Track one visible reliability number the whole team cares about.
  - Know your cost per user; use pricing as a throttle if infra or SMS/third-party costs scale linearly with users.
  - Foundations outlast tools; with AI tools everywhere, clarity of goal is the scarce thing.

- **Failure modes & gotchas**
  - Processes imported before scale needs them (Scrum, heavy docs) slow teams without adding quality.
  - After acquisition: leveling into big-company ladders (Jean came in as L3), visibility-driven calibration (engineers who post about their impact get promoted more easily); burnout after 8 years of perfectionism.
  - Without flags/canaries, a bad release reaches everyone at once; this only works with very small change surface and strong dogfooding.

- **Relevance to Sam**
  - Tereka: the "grandma on a cheap Android with patchy data" persona is literally Tereka's Nigerian user. Optimise for low-end devices, small APKs, offline-tolerant flows; say no to features that hurt that.
  - SMS/OTP cost is a real per-user line item in Nigeria; budget for it (or use WhatsApp/email OTP) and know cost per active user.
  - Trameter/Drive Button: dogfood booking flows internally (team books real trips) before external release; keep a visible "days since last booking failure" type metric.
  - Sam's AI-built, small-team model matches the WhatsApp lesson: stay small, high-ownership, low process, but add cheap safety nets (feature flags, staged rollout) that WhatsApp lacked.

## Akhil Sharma — How Instagram Scaled Postgres to 2 Billion Users (https://www.youtube.com/watch?v=YLoYcwnqVzM)
**Core idea: the database is rarely the bottleneck, the architecture around it is; fix the actual wall (connections, then single-node limits, then IDs) with boring tech, and decouple logical partitioning from physical placement so growth is a config change.**

- **Mental models / first principles**
  - Instagram 2010: 3 engineers, EC2 + S3 for photos + one Postgres for everything (users, metadata, comments, likes, graph). ~10M users in 2011; 27M users on a ~2 TB Postgres when Facebook bought them in 2012. Simplicity carried them a long way.
  - When one machine is not enough, the wrong move is panicking into a new database; the right move is diagnosing exactly *why* it struggles. They evaluated Cassandra/MongoDB and concluded their pain was scale, not Postgres; any store would need horizontal partitioning, and NoSQL just hides it behind another abstraction (and is a one-way door).
  - "Complexity budget": each new piece of infra costs learning, ops expertise, hiring, unknown failure modes. Spend it only on genuinely new problem classes (vector search at scale, real-time time-series, huge graph traversal), not on "we have lots of users."

- **Mechanisms**
  - **Wall 1, connections**: each Postgres connection is a backend process (~1.3 MB claimed). 50 Django app servers x 30 pooled connections = 1,500 connections ≈ 2 GB of RAM doing nothing. Fix: **PgBouncer**, a lightweight proxy that multiplexes thousands of client connections onto ~tens of real ones, freeing RAM for page cache, sorts, planning.
  - **Wall 2, vertical ceiling**: 2 TB nearing the biggest EC2 instance's RAM, disk I/O saturated. Fix: shard Postgres.
  - **Shard key = user_id**: single-user queries hit one shard; the feed ("photos from 200 people I follow" across ~50 shards) becomes scatter-gather, merge-sort in the app, and only as fast as the slowest shard. They accepted this and solved feeds with caching, fan-out, precomputed feeds. Shard key is effectively permanent (resharding = rewriting every row).
  - **Logical vs physical shards**: several thousand logical shards, each a Postgres *schema* with identical tables, initially all on one machine. A mapping table (logical shard -> physical node) is the real architecture. To grow: stand up node 16, stream-replicate half of node 7's schemas (e.g. shards 1920–2047), flip the mapping. No data rewrite, no app code change.
  - **IDs**: auto-increment collides across shards; UUIDs are 128-bit, random, unordered (bad index locality, can't sort by time); Flickr-style ticket server is a SPOF; Twitter Snowflake is a separate service to run. Instagram's answer: a 64-bit ID generated *inside each shard via a PL/pgSQL function*: 41 bits ms timestamp since custom epoch (~41 years), 13 bits logical shard ID (8,192 shards), 10 bits per-shard sequence (1,024 per ms per shard ≈ 1M/s). No coordination, no SPOF, roughly time-sortable, so "latest 20" = `ORDER BY id DESC LIMIT 20`.
  - **Postgres features they leaned on**: partial indexes (index only rows matching a predicate, e.g. recent/active rows, ~10x smaller); functional/expression indexes (index `substr(token, 0, 8)` of a 64-char token instead of the whole string, ~1/10 size); logical replication (stream row changes to search index, cache invalidation, warehouse without app dual-writes).

- **Decisions & trade-offs**
  - Shard by user: fast per-user reads vs expensive cross-user reads; every sharded system makes some version of this trade.
  - Many logical shards up front costs a little complexity early, saves a painful resharding later.
  - Embedded ID generation vs separate ID service: fewer moving parts, but shard ID bits cap the shard count, and clock skew/regression must be handled.
  - Stay on Postgres vs NoSQL: keep SQL, tooling, known failure modes; give up built-in horizontal scaling (you build routing yourself).

- **Rules of thumb (his takeaways)**
  1. Don't shard until you must (Instagram waited until ~27M users).
  2. When you shard, separate logical from physical; never hardcode the physical shard count in app code.
  3. Use Snowflake-style, time-ordered 64-bit IDs from day one; migrating from serial IDs at billions of rows is painful.
  4. Put a connection pooler in front of Postgres early; it is the first invisible bottleneck.
  5. Adopt new infra only for genuinely new problems.

- **Gotchas & corrections**
  - (note: "Instagram doesn't use Postgres in 2026" is an oversimplification; much of its graph moved to Meta's TAO and other data to Cassandra and internal stores, but treat the claim as "no longer the primary store for the social graph".)
  - (note: a partial index predicate must be immutable, so "last 30 days" means a fixed cutoff date that you periodically rebuild, or an `is_active`/`archived` flag; you cannot use `now()` in the predicate.)
  - (note: Postgres logical replication publishes to other Postgres subscribers; feeding a search index/cache usually needs a CDC consumer such as Debezium or a logical-decoding client. Also PgBouncer transaction-pooling breaks session features such as session-level prepared statements/advisory locks/`SET`; newer PgBouncer 1.21+ supports protocol-level prepared statements.)
  - (note: in late 2026, UUIDv7 is a standard time-ordered alternative to Snowflake IDs and is native in Postgres 18 via `uuidv7()`; it gives sortability without per-shard bit budgeting, at 128 bits.)
  - Scatter-gather feeds have tail-latency problems: one slow shard stalls the whole response.

- **Relevance to Sam**
  - Trameter/Tereka: Postgres + PgBouncer (or a managed pooler) is the default; add the pooler before launch, not after an incident.
  - Use time-ordered IDs (UUIDv7 or Snowflake-style) for bookings, ledger entries, Drive Button jobs from day one; they also sort naturally for "latest" queries and pagination.
  - Choose shard/partition keys by the dominant query: Tereka = user_id (all money data for one user together); Trameter bookings = customer or booking_id; location data (GeoNames/OSM) partition by geohash/country rather than user.
  - Use logical replication/CDC to keep search indexes (place search, Drive Button matching) in sync instead of dual writes.
  - Partial indexes fit Trameter: index only active/bookable products or unfinished bookings.

## Kailash Nadh (CTO, Zerodha) — Scaling 7M+ Postgres Tables (Perfology) (https://www.youtube.com/watch?v=4TE1xErXwGc)
**Core idea: never let user clicks drive slow, heavy queries synchronously against big databases. Put a queueing middleware in front that throttles to what the DB can take, and write each result into a disposable results cache (at Zerodha, one fresh Postgres table per report) that the app reads instantly.**

- **Mental models / first principles**
  - Users want mostly recent reports, but some need a 10-year-old statement, and the data sits in stores with hundreds of billions of rows (Zerodha: ~half a trillion rows of financial records across Postgres, ClickHouse, MariaDB). Big DBs with cross-table and cross-DB joins are slow whatever the engine.
  - That's why banks have a separate "old statements" menu: a different backend serves archival reports.
  - Synchronous report generation fails at peak (e.g. tax-filing day, ~2M users, tens of thousands of requests/s). Each request holds an app thread and a DB connection for 10–30 s, the load snowballs, and everything collapses. Adding read replicas of 10–30 TB databases is expensive and still doesn't scale.
  - Async queueing is ancient and correct: accept the request, say "being generated, check back", feed the DB only at its sustainable rate.
  - Don't re-implement queueing/pooling in every app (many languages, many drivers). Put it in an **independent middleware** so the reporting layer and app layer scale separately.

- **Mechanisms (DungBeetle, open-source Go, ~1,700 lines)**
  - Reports are named SQL queries ("tasks") defined in files, each optionally bound to a source DB.
  - App POSTs a job (task name + params) over a simple HTTP API -> job is queued -> immediate response with job ID/status -> app polls status.
  - Workers run the query against the slow DB at controlled concurrency; result rows are written to a **results DB** (Postgres), into a **brand-new table per job**; the app then does `SELECT *` on that small table directly. The app never touches the big DBs.
  - Column types of the result are mapped from the source driver's column metadata to target types via a simple type map, so sources (e.g. ClickHouse) and the cache (Postgres) can differ.
  - Separate queues per weight class: heavy reports go to a queue with e.g. 10 workers, light ones to a queue with 2. Runs as multiple distributed instances.
  - Follow-up actions (sort, filter, paginate) hit the cached table, not the source DB.
  - Scale: average ~7M tables per day in one results Postgres (peaks ~11–12M); single EC2 node, 64 vCPU, 128 GB RAM; `pg_attribute` catalog ~48 GB, total metadata ~60 GB; still restarts in ~3 s.
  - **Nightly reset**: you can't `DROP` millions of tables in time, so they stop Postgres, detach the disk, attach a fresh empty disk and restart, which takes seconds. The cache is ephemeral by design.

- **Decisions & trade-offs**
  - Async UX (poll/"come back later") vs instant results: they accept latency for heavy reports in exchange for never overloading the source of truth.
  - Table-per-result: trivially isolated, typed, queryable and indexable with zero schema design, but it bloats the catalog; workable only because the DB is throwaway and wiped nightly. A shared results table with JSONB or a job_id column is the conventional alternative.
  - One middleware for all apps vs logic in each app: central control of traffic and capacity, one more service to run.

- **Rules of thumb**
  - Any query that can take seconds belongs behind a queue with admission control, not in a request thread.
  - Size worker concurrency to the DB's capacity, not to incoming demand; demand spikes become longer queues, not outages.
  - Separate hot/recent OLTP from cold/archival reporting stores.
  - Make caches disposable and resettable by an infrastructure operation (swap disk/volume) instead of row-by-row deletes.
  - Bucket jobs by cost into separate queues to avoid head-of-line blocking of light jobs behind heavy ones.

- **Failure modes & gotchas**
  - Without this, a peak day = connection exhaustion + cascading timeouts across all apps sharing the DB.
  - Catalog bloat (pg_attribute 48 GB) and the impossibility of bulk drops; operations like full-table scans of the catalog or `DROP` at that scale won't finish.
  - (note: the results cache holds sensitive financial data; per-job tables need access control and the nightly wipe doubles as data-retention hygiene. Polling can be replaced by webhooks/SSE for better UX.)
  - (note: the talk is from ~2024; DungBeetle is on GitHub under zerodha/dungbeetle.)

- **Relevance to Sam**
  - Tereka: monthly/annual money summaries, exports and statements should be async jobs with a results cache, so year-end spikes (January planning, salary days) don't touch the main ledger DB.
  - Trameter supplier searches (Viator, RateHawk) are slow and rate-limited: treat them like DungBeetle tasks, a queue with per-supplier concurrency caps sized to the supplier's rate limit, results cached per search ID, and the UI polling/streaming results.
  - Drive Button pipeline: separate queues for heavy LLM extraction jobs vs light lookups; cache per-article results in a disposable store.
  - GeoNames/OSM heavy analytical queries: run against a separate analytical copy (DuckDB/ClickHouse), never the OLTP DB serving users.

## Martin Kleppmann with Gergely Orosz (The Pragmatic Engineer) — Designing Data-Intensive Applications (2nd edition) (https://www.youtube.com/watch?v=SVOrURyOu_U)
**Core idea: learn just enough of how data systems work inside to reason about trade-offs (availability vs consistency vs cost vs human effort). Cloud object stores, AI workloads and AI-written code shift *where* the hard problems sit, but the fundamentals stay the same.**

- **Mental models / first principles**
  - The book's three goals, as he defines them:
    - **Reliability** = fault tolerance: keep working when a link drops or a node crashes (replication etc.).
    - **Scalability** = how you add capacity as load changes, mostly horizontal/shared-nothing. Scaling *down* matters just as much: cost should track load, down to near-zero for tiny services (serverless scales down well; physical machines and fixed VMs don't).
    - **Maintainability.**
  - Know internals at app-developer depth, not database-builder depth: B-trees vs LSM-trees, row vs column storage. That is enough intuition to use a system well and to debug strange performance. This was exactly the gap at his startup Rapportive, where a Postgres app hit database performance problems and nobody knew how to diagnose them.
  - Abstractions are fine for business logic (like garbage collection is fine for most code). Someone still has to understand and build the layer underneath; specialisation, not loss.
  - Why Kafka exists (LinkedIn, Jay Kreps' "The Log"): data integration. Many sources of event-shaped data and many sinks (warehouse, Hadoop, ML). An append-only log is the lowest-common-denominator, general-purpose integration point, rather than a traditional message queue.

- **Mechanisms / what changed in the 2nd edition**
  - **Cloud-native data systems** are woven through the book. The 1st edition assumed machines with local disks and replication done by the database. Now many databases sit on **object storage** (S3-style), where durability/replication happens in the storage layer. That is a different abstraction from a cloud block device (EBS), which still pretends to be a local disk.
  - **Removed or shrunk**: MapReduce ("dead, nobody uses it"), kept only as a teaching device for sharded batch processing. Spark and Flink are the successors.
  - **Added**: vector indexes (just another indexing strategy, in the storage-engine chapter) and dataframes as a data model (e.g. for training data) alongside relational, document and graph models.
  - **Sharding today**: hardware got so big that more workloads fit on one machine. Parallelism across hundreds of cores still matters, but cross-machine sharding is needed less often. When you do need it, sharding is *not* transparent: it leaks into application code even on cloud services. Replication stays relevant at any scale because it is for fault tolerance, not scale.
  - **"Trouble with distributed systems"**: unbounded network delay (a message may take 100 µs or "10 years"); "crash" can mean a software crash, hardware failure, an unplugged cable, or a live node that is partitioned off the network; clocks are not precise enough to rely on. Drawn from real postmortems (shark bites on undersea cables; more recently, cows stepping on cables). At S3 scale these happen routinely; at a small company, once a decade, but they still happen.
  - **Formal methods**: model checking (TLA+, FizzBee) explores many scenarios of a spec. Proof assistants (Isabelle, Coq/Rocq, Lean) prove a property over *all* states; tests only check examples. Proofs are laborious. He predicts more use because LLMs are getting good at writing proofs, *and* vibe-coded output can't all be reviewed by humans. Start with model checkers, not proof assistants.
  - **Local-first software / Automerge (CRDTs)**: sync through any of several cloud providers or peer-to-peer, so no single provider can lock users out. A hard problem: access revocation that is concurrent with an edit by the revoked user. Devices that see the two events in different orders diverge permanently. Consensus needs quorums and online nodes, so they are solving it without consensus. Timestamps can't decide it, because a malicious user can backdate an edit.

- **Decisions & trade-offs**
  - Multi-zone vs multi-region vs multi-cloud: buy lower availability risk with compute cost, human design and ops cost, and weaker cross-region consistency. That is a *business* decision, and the engineer's job is to make the trade-off explicit. He now takes geopolitical risk seriously (e.g. Europe cut off from US clouds), which makes multi-cloud rational for critical workloads.
  - Managed services vs own infra: use them, but know enough internals to choose (row vs column store for analytics is a massive performance difference).
  - Formal verification is worth its cost where one bug means data corruption or a security hole.

- **Rules of thumb**
  - Don't assume bounded latency, reliable failure detection or synchronized clocks; design so correctness doesn't depend on them.
  - Make cost proportional to load at both ends.
  - Prefer a single big machine until it genuinely can't cope; keep replication for fault tolerance regardless.
  - Never use client-supplied timestamps for authorization or ordering decisions that matter.
  - Engineers must surface risks to decision-makers, including societal, privacy and reputational harm (data-protection law shapes architecture). Ethics now has its own chapter.
  - For AI-era learning: use AI to get unblocked on technicalities, but struggle through the core ideas yourself; writing is how he thinks, so he wrote every word of the book by hand.

- **Failure modes & gotchas**
  - "Failures are rare" is false at scale. Read postmortems.
  - Ordering anomalies in decentralized systems (revocation vs edit) cause permanent divergence unless designed for.
  - SaaS lock-in risk: the provider can hold your data hostage. For users this is a resilience risk, not just an ethical one.
  - Industry "short-circuit reasoning": adopting something because a conference talk said so, without reasoning from first principles.

- **Relevance to Sam**
  - Tereka: money data must survive device loss and provider failure. A local-first design (CRDT sync, data on the user's phone, cloud only for sync/backup) fits low-connectivity Nigerian users and builds trust ("you can't lose your plan"). Never trust device clocks for ledger ordering.
  - Trameter booking: write down your availability-vs-cost decision explicitly (single region + good backups vs multi-region). Supplier APIs are an unbounded-latency network, so use timeouts, idempotency keys and reconciliation instead of assuming replies arrive.
  - Use Kafka-style append-only event logs (or Postgres outbox/CDC) as the integration point between bookings, search indexes, analytics and the Drive Button pipeline.
  - Location data and analytics: use columnar formats (Parquet/DuckDB/ClickHouse) for scans and row stores for transactional lookups; vector indexes for semantic place/article matching.
  - With AI writing most code, invest in property-based tests and, for critical invariants (payment state machines, ledger balance), lightweight model checking with TLA+/FizzBee.
