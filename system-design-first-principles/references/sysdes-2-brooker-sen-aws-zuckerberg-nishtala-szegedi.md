# sysdes-2 — cross-cutting principles

1. **Never do more work when the system is failing.** Retries, hedging and failover all amplify load at the worst moment; cap them so total work stays close to normal (constant work). Naive 3 retries can push load to ~4x and keep a system down after the trigger is gone. [Brooker, AWS re:Invent ARC403; Gaurav Sen, cascading failures]
2. **Metastability / hysteresis is the most common cause of long outages.** Once past saturation, goodput falls and recovery requires load far below the level that broke you. Design for recovery, not just for peak. [Brooker]
3. **Retry budgets, not retry counts.** A token bucket (spend a token per retry, earn a fraction per success) caps retry traffic at ~101% of normal while still hiding transient errors. Always jitter. Backoff only helps in closed systems, not open (web/mobile) ones. Retry at one layer only. [Brooker; Sen on client error types]
4. **Shed load at the server with a bounded queue.** Know each node's capacity, reject the excess fast with a "temporary, retry later" error, and never assume survivors can absorb a dead peer's share. Serving some users beats serving none. [Sen]
5. **Scope circuit breakers narrowly and pair each with a degraded experience.** Global error-rate breakers turn a 25% shard failure into 100% failure. Key by endpoint plus domain dimension (country for payments, carrier for shipping, shard/API for internal), prefer adaptive AIMD-style limits, and test degradations with fault injection (Toxiproxy). Degrade UI features, never API payload fields. [Brooker; de Water, Shopify]
6. **Money-moving calls need idempotency keys plus persisted step progress.** On retry, run recovery (look up what already happened) before calling the remote side again. [de Water, Shopify]
7. **Bound the blast radius structurally: cells/pods with a thin router.** Independent full copies of the stack per tenant group, a dumb routing lookup, deploys cell by cell, and a tenant mover (bulk copy + binlog tail + brief write lock + routing flip; Shopify does it in <10–20 s). Every row carries a tenant key; every unit of work touches one tenant. [AWS Back to Basics, cells; de Water]
8. **Look-aside cache done right:** demand-fill, delete (idempotent) rather than update on write, leases against stale sets and hot-key stampedes, and invalidate from the DB commit log after commit (McSqueal/CDC). Use markers or read-from-primary for read-your-writes across replicas or regions. [Nishtala, NSDI '13; Zuckerberg et al., memcached tech talk]
9. **Fan-out has physics:** all-to-all connections, incast packet loss on wide multigets, and N x M connection state. Bound in-flight requests (sliding window), pool connections through a local proxy/sidecar, batch and route invalidations through layers. Size for the p99 of fan-out, not the mean. [Nishtala; Zuckerberg et al.]
10. **Choose where to pay: write time or read time.** Fan-out-on-write (precomputed per-user lists) makes reads cheap; fan-in at read (search indexes) makes writes cheap. Use a hybrid for the heavy hitters (celebrities: merge at read). Size for the amplified number (Twitter: 340M tweets -> 26B deliveries/day). [Szegedi, Twitter]
11. **Keep the synchronous path tiny.** Acknowledge fast (~50 ms), persist intent, then do the rest asynchronously on independent paths. Store references and hydrate at read time; skip work for inactive users. [Szegedi; de Water (defer post-payment work)]
12. **Push beats polling once most polls return nothing.** Split "when to push", "what payload" and "how to deliver" into separate components; deliver at-least-once with idempotent clients; backfill by pull on cold start. [Lackner, Uber RAMEN; Szegedi, Hosebird]
13. **Index space, do not scan it.** Map every coordinate to a cell ID (H3 hexagons, k-ring lookup) at write time; query neighbour cells, then compute exact distance on the small candidate set. One spatial key can serve matching, pricing zones and forecasting. [Lackner, Uber H3]
14. **Move bytes to the edge, keep a central control plane.** Pre-fill edge caches off-peak by predicted demand, tier caches so each fills from the nearest upstream, and steer clients with live telemetry. Find deployments that save your partners money too. [Interview Pen, Netflix Open Connect]
15. **Load-test the real flows in production, routinely.** Realistic multi-step scripts on benchmark tenants in every shard, a fake payment gateway with production-like latency and failures, SLO misses that page owners, plus resiliency matrices and game days. Freeze before big events. [de Water, Shopify]
16. **Simulate before you build.** Small, reviewable event simulations (or resampling real latency data) answer retry, hedging and queueing questions in an hour; LLMs can write them. Read latency as CDFs and look at p99.9+. [Brooker]
17. **Prefer constant-work tail-latency tools.** Always-hedge (2x requests, ~60% lower p99.99) or erasure coding (N requests, first k; Lambda uses 4-of-5) beat conditional hedging, which doubles traffic under stress unless budgeted. Redundancy also makes deploys and bad hosts invisible. [Brooker]
18. **Profile; small inefficiencies are big money at scale.** Slab growth factor 2 -> 1.3 took memory use from ~60% to ~90%; writev cut system CPU ~50%; caching strlen cut parse CPU ~3x; recovering nodes need warm-up or they get crushed on restart. [Zuckerberg et al.]
19. **Keep sensitive and hot paths physically separate from the big codebase.** Tokenize cards in a tiny isolated service (PCI scope), extract read-heavy cacheable paths (storefront) and validate by shadow traffic, and keep the rest as a modular monolith with machine-enforced boundaries. [de Water]
20. **Approximate what is not core.** Counters and other metadata can be stale or estimated to save huge read load; spread scheduled jobs and broadcasts over time with jitter. [Sen]

## Marc Brooker (AWS) — AWS re:Invent 2024: Try again: The tools and techniques behind resilient systems (ARC403) (https://www.youtube.com/watch?v=rvHd4Y76-fs)
**Core idea in one line: the worst outages come from systems that do MORE work when they are already struggling; design clients and servers to do constant (or less) work under failure, and use simulation to see this before production does.**

- **Mental models / first principles**
  - Two kinds of failure. *Transient* (one packet lost, one host rebooting, uncorrelated) — retries hide these almost perfectly. *Systemic* (overload, lock contention, bad deploy, bug — many failures with one cause) — retries actively make these worse. Because transient failures happen daily and systemic ones rarely, dashboards make naive retries look great right up until the big outage.
  - Real servers' latency rises with concurrency (contention, locks, latches, thread coordination). So overload -> timeouts -> retries -> more load -> more timeouts: a self-sustaining loop.
  - **Metastability**: plot goodput vs offered load. Past saturation, more load gives *less* success (cache thrash, scheduler thrash, too many threads, NIC packet drops, saturated disks). The killer is hysteresis: to recover you must drop load far *below* the level that broke you (in his retry simulation, to ~30% of the original healthy load). If the up-path and down-path enclose an "open area", the system can stay down after the trigger is gone. Brooker calls this the most common pattern behind long large-scale outages, having read 3,000–4,000 postmortems.
  - **Open vs closed systems** (paper "Open Versus Closed: A Cautionary Tale"). Open: requests arrive independently at random (websites, mobile backends, public APIs) — backing one client off does not delay the next arrival, so backoff barely reduces load. Closed: a fixed set of workers loop (stream consumers, a CloudFormation run) — slowing them directly reduces load, so backoff works. Most real systems (e.g. AWS control planes) are a mix; know where yours sits.

- **Mechanisms**
  - Simulation set-up: clients with timeout + 3 retries + exponential backoff + jitter; server always succeeds but latency grows linearly with load; inject a 1-second overload spike. No retries: outage lasts ~2x the spike, then full recovery. 3 retries: load goes to ~4x and the system *never recovers* without adding capacity or shedding clients.
  - **Adaptive retry / token bucket** (in AWS SDKs, internal frameworks, parts of the network stack for ~10 years): each retry must withdraw a token ("a dollar"); each success deposits a fraction ("a penny"). Effect: retry traffic is capped at about 101% of normal load vs up to 400% for 3 naive retries. Behaves identically to naive retries when error rate is under ~1%, so transient failures are still hidden, but the system recovers from overload whenever it would have recovered with no retries.
  - **Jitter**: sleep random(0, 2n) instead of n; always worth it, breaks up correlated spikes.
  - **Circuit breakers** — two different jobs: (1) *reduce harvest*: drop optional features (UI widgets) to keep the core up; humans tolerate this, API clients usually do not (missing fields break them). (2) *reject load*: the client sacrifices its own availability so the downstream can recover — what TCP does on latency/packet-loss signals.
  - **Tail latency maths** on a real AWS microservice (median ~1 ms, p99.99 ~8.5 ms): 100 serial calls -> mean x100 but p99.99 only x24 (tail gets relatively flatter); 100 parallel calls waiting for all -> mean ~4–5x, p99/p99.99 ~12x. Lesson: do the maths, intuition about tails is unreliable.
  - **Hedging, always send 2, take first**: mean/median ~20–30% better, p99.99 ~60–66% better, costs 2x requests. Even better for 1-in-a-million outliers. Constant work.
  - **Hedge after a delay** (send second request if first exceeds p90): only ~10% extra traffic, p99.99 down ~54% — but non-adaptive, when the service slows *everything* passes p90 and traffic doubles exactly when overloaded. Brooker dislikes it; if used, cap with a token bucket.
  - **Erasure coding**: send N requests, rebuild from first k (e.g. 6 out, any 4 suffice). Cost N x request rate, N/k x bandwidth and storage, but constant work and huge tail reduction. AWS Lambda's container-image loading uses a simple 4-of-5 (parity-like) code in a tiered cache; this helped support images ~40x larger without raising cold-start latency (USENIX ATC 2023 paper).
  - **Resampling simulation**: take raw latency samples from monitoring, draw 5 at random, keep the 4th fastest, repeat many times -> the real distribution for the 4-of-5 scheme, no distribution-fitting. About three lines of Python. System sims ~100 lines of plain OO Python (server object, client objects) that any engineer can review; he used one to validate the "Nudge" queueing paper (FCFS tail improvement) in under an hour before committing weeks of work, and now asks an LLM to write such sims from a short description.

- **Decisions & trade-offs**
  - No retries: safe under systemic failure, no help for transient ones. Naive N retries: great for transient, catastrophic under systemic. Token-bucket retries: near-best of both, small complexity.
  - Backoff: effective for closed systems, mostly useless for open ones. Jitter: always.
  - Binary on/off circuit breakers on error rate are dangerous in **sharded** systems (one of 4 shards down = 25% errors -> breaker trips -> 100% failure; DynamoDB, Aurora DSQL are sharded this way) and in **microservice trees** (API C's dependency fails, breaker cuts off healthy A, B, D). Prefer AIMD-style (additive increase, multiplicative decrease, like TCP) adaptive limiting; avoid high-blast-radius breakers; accept a small layering violation so the client knows shard/API structure (like electrical "reclosers" that know the downstream topology).
  - Tail tools: prefer constant-work ones (always-hedge, erasure coding) over conditional ones; cost is throughput.

- **Rules of thumb / checklist**
  - Never ship a `for i in range(3): retry` loop; use a retry budget/token bucket. Retry at only one layer (network, app and humans pressing F5 all multiply).
  - Ask "does this mechanism do more work when the system is failing?" If yes, cap it.
  - Prefer constant work in success and failure; ideally less work in failure.
  - Read latency as CDFs, not histograms; look at p99.9/p99.99.
  - Simulate before building: small, reviewable, real-data-driven sims.
  - Redundancy-based tail techniques also make deployments and bad-host handling easier, because one slow/down node becomes invisible to clients.

- **Failure modes & gotchas**: retry storms that keep a system down after the trigger is gone; breakers turning partial failure into total failure; delayed hedging doubling traffic under stress; teams turning on retries to clean up error-dashboard blips and buying longer outages.

- **Relevance to Sam**
  - Trameter calling Viator/RateHawk: wrap every supplier client in a token-bucket retry budget plus jitter; never let three layers (HTTP lib, SDK, our worker) each retry. Booking calls must be idempotent before any retry.
  - A per-supplier breaker should be per-endpoint/per-supplier, not global, so a RateHawk search outage does not kill Viator booking. Use "reduce harvest" on the UI (hide a widget like reviews or price comparisons), never on booking API payloads.
  - The Drive Button pipeline and search fan-out: hedge reads to replicas or caches for tail latency; erasure coding is relevant if building blob/cache tiers.
  - Tereka: a money planner's most likely metastable trigger is a payday or month-start spike; test with a small simulation before launch.
  - The habit to steal: write a 100-line simulation of client/server behaviour (or have Claude write it) before choosing timeouts, retries and concurrency limits.

## Gaurav Sen — How to avoid cascading failures in a distributed system (https://www.youtube.com/watch?v=xrizarXJgC8)
**Core idea in one line: when a node dies its load lands on its neighbours; unless every server refuses work beyond its capacity, the extra load knocks them over one by one, so cap load per server and spread out predictable spikes.**

- **Mental models / first principles**
  - **Cascading failure**: 4 servers each own 100 of 400 request "ranges". S1 dies; the balancer splits its range across S2–S4. The hidden assumption is that survivors have headroom. A weak S4 times out and dies; now S3 carries ~200% of its normal share, dies; S2 is at ~400% and the whole fleet is down. Recovery is a race between the next node falling over and new capacity arriving.
  - **Thundering herd**: a huge synchronized burst (event, viral post, cron at midnight) that is not a failure in itself but behaves like one.
  - Principle: serving some users is better than serving none. Partial, deliberate unavailability beats total collapse.

- **Mechanisms**
  - **Server-side rate limiting / load shedding with a bounded queue**: give each server a known capacity (e.g. 100, 300, 400, 200 req/s). Its request queue grows only up to that number; request N+1 is rejected immediately with an error. The server never exceeds what it can process, so it survives until autoscaling or a replacement node arrives.
  - **Error typing to the client**: *permanent* (the request is wrong; do not retry) vs *temporary* (overload, slow DB; retry later). Clients must not hammer on failure; the server should tell them how to behave. (In HTTP terms: 4xx vs 429/503 with Retry-After.)
  - **Predictable events (Black Friday)**: pre-scale (expect +50% users -> 4 servers become 6). Uncertain size: autoscale (cost scales with traffic, which usually means revenue). Viral spikes you cannot predict: rely on rate limiting.
  - **Batch scheduled jobs**: a midnight New Year email to 1M users fired at once is a self-inflicted herd. Chunk by user ID (1,000 per minute -> 1,000 minutes); tune chunk size to how much users care about timeliness.
  - **Fan-out to followers** (celebrity post): batch notifications and add jitter so followers do not all hit the page in the same second.
  - **Approximate non-core metadata**: views/likes/comments on a hot video need not be exact; extrapolate from the recent rate instead of querying the true count on every page view. Saves large numbers of DB reads; users only want a rough figure.
  - Other good practice: cache repeated responses; **gradual deployments** (deploy 10 of 100 servers, observe, continue), because deploys cause many incidents.
  - **Caching another service's data ("coupling", with a big asterisk)**: e.g. caching auth results for an hour to skip calls to an auth service. Fine for low-risk data (profile picture); dangerous for security-critical or financial data (a changed password or revoked session would keep working).

- **Decisions & trade-offs**
  - Shedding hurts the rejected users but keeps the rest served; without it everyone loses.
  - Pre-scale when you know the date; autoscale when you know the shape but not the size; rate-limit for the unknown. Autoscaling is too slow to save you from a sudden cascade on its own.
  - Exactness vs load: approximate anything that is not core to the product.
  - Caching cross-service data improves latency and decouples availability, but creates staleness and security risk; decide per data type.

- **Rules of thumb**
  - Know each server's real capacity (load test) and enforce it with an admission limit; never assume survivors can absorb a dead peer's share (plan N+1 headroom).
  - Reject fast rather than queue forever; a request that will time out anyway is wasted work.
  - Spread every scheduled or broadcast job over time, with jitter.
  - Mark which fields are "metadata" that can be stale or approximate.
  - Roll out deploys in waves.

- **Failure modes & gotchas**: smart rebalancing alone causes the cascade it is meant to prevent; dumb clients that retry instantly on errors; cron jobs and notifications all at 00:00; auth caching in finance systems.
  - (note: a beginner-level video, about 2019. Modern practice adds concurrency-based limits (e.g. Netflix's adaptive concurrency limits), priority-based shedding (drop low-value traffic first), client retry budgets (see Brooker above) and HTTP 429/503 + Retry-After. "Rate limiting" here really means per-server load shedding, not per-user quotas. Static capacity numbers are a simplification; capacity changes with request mix.)

- **Relevance to Sam**
  - Trameter: if a supplier adapter (say RateHawk search) falls over, do not let its traffic pile onto shared workers that also serve Viator booking; give each supplier its own bounded pool and shed search before booking.
  - Drive Button: when processing many blog articles, chunk and jitter the batch jobs rather than running them all at once; same for any "price dropped" or reminder emails.
  - Tereka: reminders or payday notifications for many users should be spread over minutes, not all sent at 09:00:00. Never cache auth or balance-sensitive data from another service without strict short TTLs and revocation.
  - Counters like "N people viewed this trip" can be approximate.

## AWS (Back to Basics) — Back to Basics: Cell-Based Architecture (https://www.youtube.com/watch?v=RbD0uK1lmz4)
**Core idea in one line: instead of one ever-growing system, run many small, identical, independent copies ("cells") behind a very thin router, so any fault, bad deploy or overload only hurts the customers in one cell.**

(Short 3-minute explainer; notes kept proportionate.)

- **Mental models / first principles**
  - The presenter's origin story: a standard design (load balancer -> autoscaling instances -> replicated DB) that grew. Symptoms of "too big": production bugs could not be reproduced in test; some components hit a practical size cap and stopped scaling even with more instances; hidden contention and coordination overhead between nodes made scaling non-linear; deploys got risky and rollbacks messy.
  - The fix is to bound the size of every unit. A cell is a complete, independent replica of the system (compute + data) serving a subset of customers. Blast radius = one cell's share of customers.

- **Mechanisms**
  - **Cell router / gateway**: the "thinnest possible" layer that maps each request to a cell (by partition key such as customer ID or geography). It must be simpler and more reliable than anything behind it, because it is shared by all cells.
  - Cells can be zonal (one AZ) or span AZs; can span regions using AWS routing services (e.g. Route 53) to survive a regional outage.
  - Data is sharded by business key (customer, geography). Big customers can get their own cell or be split across cells. Scale out by adding cells rather than enlarging one.

- **Benefits claimed**: fault containment per cell; higher MTBF (each cell is small and tested at a known size); lower MTTR (move affected customers or cells elsewhere); testability (a cell is a fixed-size unit you can load-test fully); safer deploys (roll out cell by cell, like canaries with real isolation); near-linear scalability.

- **Decisions & trade-offs** (partly from the wider AWS guidance, not all in this short video)
  - Costs: duplicated infrastructure; a router that becomes the critical component; cross-cell queries and reporting become harder; moving a customer between cells needs a migration process; choosing the partition key is a one-way-ish decision.
  - Fits when you have many independent tenants or users and a natural partition key; poor fit when most operations need global data.
  - (note: AWS's 2023 "Reducing the Scope of Impact with Cell-Based Architecture" whitepaper is the fuller reference; AWS uses cells in services like EBS, Route 53 and DynamoDB, and Slack, DoorDash and others have published cellular migrations. Combine with shuffle sharding to reduce overlap between customers.)

- **Rules of thumb**
  - Fix a maximum cell size and load-test at that size; grow by adding cells.
  - Keep the router dumb (lookup table, cached mapping), with no business logic.
  - Deploy one cell first, bake, then the rest in waves.
  - Plan how to move a tenant from one cell to another before you need it.

- **Failure modes**: a "smart" router that fails and takes every cell down; a shared dependency (one global DB, one auth service) silently reconnecting all cells into one blast radius.

- **Relevance to Sam**
  - Trameter: cells could partition by market or region (e.g. Africa, Europe), or by partner/affiliate for the Drive Button so one publisher's traffic spike or bad data cannot hurt others. Too early to build now, but choose a clean partition key (tenant or region ID on every row) so cells are possible later.
  - Tereka: per-country cells line up with data-residency rules for financial data (e.g. Nigeria's NDPA) and limit the blast radius of a bad deploy to one country.
## Mark Zuckerberg & Facebook engineers (Meta Developers) — Facebook and memcached - Tech Talk (https://www.youtube.com/watch?v=UH7wkvcf0ys)
**Core idea in one line: a dumb, fast, distributed in-memory hash table in front of the databases made Facebook's "everyone's page is different" workload possible, and at scale the wins came from relentless measurement of small inefficiencies (allocation, syscalls, connections, packets).**

(Talk from about 2008, ~100–150M users. The stored transcript ends mid-sentence during the kernel/NIC section, so the last minutes and Q&A are missing.)

- **Mental models / first principles**
  - Social data access differs from email: email data for one user lives in one place; a Facebook page (newsfeed, search) pulls from many friends whose data lives on many shards and is assembled on the fly per viewer. That requires very fast fan-out reads ("multiget" many keys across many servers).
  - Why a cache: even well-tuned DB queries cost ~2–4 ms; memcache gets averaged under ~0.5 ms. With ~95% hit rate most reads never touch MySQL. Goal at the time: render any page under ~200 ms.
  - At large scale, tiny per-operation costs (a strlen call, one syscall per buffer) become millions of dollars of hardware, so profiling pays.

- **Mechanisms & history**
  - First version built in a weekend in 2005 by a handful of people, based on LiveJournal's memcached. Early pain: 32-bit build could not address >4 GB RAM and crashed; the "fix" was a script restarting memcache every 15 minutes until 64-bit support was added.
  - **Restart storm**: a crashed server coming back was immediately flooded with requests and could never come up (an early thundering-herd / metastability case).
  - Client rewritten from PHP to C: PHP serialization was slow and bloated (e.g. timestamps taking ~2x the memory).
  - Scale then: tens of thousands of web servers, ~50M requests/s to memcache (he said numbers on slide not exact), ~20–30 TB of cache RAM, close to 1,000 memcache machines.
  - **Connection explosion**: every thread on every web server kept a persistent TCP connection to every memcache server: ~10K connections per web server, hundreds of thousands per memcache box, ~5 GB of RAM per cache server spent on connection state. Linux connection limits were hit.
  - **Fix 1, UDP for gets**: no connection state. Also solved **incast**: a big multiget fanned out to hundreds of servers and all replies arrived at once, overflowing buffers; dropped TCP packets cost a ~250 ms retransmit timeout. With UDP the application handles loss itself (treat as miss) and can pace replies.
  - **Fix 2, memcache proxy (mcproxy)**: one local proxy per web host that multiplexes all threads over a small set of persistent connections (connection pooling/aggregation). It also became the replication tool.
  - **Multi-datacenter coherence**: caches must sit next to web servers (a ~2 ms hop to another Bay Area DC would wipe out the benefit). Deletes must reach every region's cache tier. Problem: the East Coast DB replica receives writes via MySQL replication; if the cache delete arrives before the replicated write, the cache is refilled with stale data (race). **Fix**: embed the cache invalidation in the SQL statement itself (a modified MySQL that carries the memcache "delete/dirty" command); when the replica applies the query it sends the delete via mcproxy, so invalidation is ordered after the data change in each region.
  - **Slab allocator tuning**: default slab classes grew by powers of 2, so a 129-byte item sat in a 256-byte chunk; only ~60% of memory used. Switching growth factor to 1.3 for Facebook's item-size distribution raised utilization to ~90%.
  - **writev / scatter-gather I/O** instead of one write() per buffer: cut system CPU by ~50%.
  - **strlen in the text-protocol parser**: most user CPU was parsing; caching the length in a variable cut it ~3x.
  - Kernel/NIC work: NICs sent most interrupts to a single core on multi-core boxes; they modified drivers to spread interrupts (the transcript cuts off here; this is what later became RSS/multiqueue practice).

- **Decisions & trade-offs**
  - TCP vs UDP for cache reads: UDP saves memory and avoids incast retransmit stalls but you must handle loss in the client; writes/deletes stayed reliable.
  - Proxy vs direct connections: proxy adds a local hop but collapses connection count and is a natural place for routing and replication.
  - Fix with a crude hack first (cron restart), then properly; move fast but come back.

- **Rules of thumb**
  - Measure your real item-size distribution before choosing allocator classes; defaults are tuned for nobody.
  - Watch for N x M connection growth (clients x servers); pool via a proxy or sidecar.
  - Big fan-out reads cause incast; bound fan-out width and pace or batch replies.
  - Ordering invalidation after the replicated write is the key to cross-region cache consistency.
  - Recovering nodes need warm-up / admission limits or they get crushed on restart.

- **Failure modes & gotchas**: 32-bit address limits; restart storms; connection memory eating cache memory; TCP retransmit timeouts on incast; delete-before-replicate race leaving stale data in remote caches.
  - (note: 2008 view. Facebook later wrote mcrouter (open-sourced 2014) to replace mcproxy, and its NSDI 2013 paper (next entry) formalised leases, regions and McSqueal (invalidations tailed from the MySQL commit log instead of embedded in queries). Modern NICs/kernels spread interrupts via RSS/RPS by default.)

- **Relevance to Sam**
  - Trameter search pages assemble data from many sources (locations, suppliers, prices) per user: same multiget pattern. Batch cache lookups per page; cap fan-out.
  - Always profile before buying hardware: in Sam's 16GB-laptop-style pipelines the analogue is serialization formats (e.g. Parquet/Arrow vs JSON/pickle) and per-row Python overhead.
  - If Tereka or Trameter ever runs multi-region with read replicas, invalidate caches from the replication stream, not from the app right after the primary write.
## Rajesh Nishtala (Facebook) — NSDI '13 - Scaling Memcache at Facebook (https://www.youtube.com/watch?v=m4_7W4XzRgk)
**Core idea in one line: scale a look-aside cache in stages (one cluster -> many clusters -> many regions), and at each stage the hard problem shifts from raw read capacity to fan-out, then to consistency of invalidation; solve it with simple, idempotent primitives and smart clients.**

- **Mental models / first principles**
  - Requirements: near-real-time updates, pages aggregated on the fly from many sources, very hot shared items (a celebrity status), >1 billion gets/s, trillions of cached items, global footprint, constantly changing product. Crucial freedom: the cache makes **no persistence promises**; anything can be evicted and refilled.
  - Even a "small" page request has a data-dependency DAG with ~20 rounds of dependent fetches; the DB alone cannot serve that.
  - Reads outnumber writes by ~100x (two orders of magnitude), which justifies paying extra on writes (cross-country writes to the master) to make reads cheap.
  - "Small data problem, not big data": fetch huge numbers of tiny items very fast.

- **Mechanisms, stage by stage**
  - **Stage 1, one front-end cluster (tens of servers, millions of ops/s)**: memcache as a **demand-filled look-aside cache**: get; on miss read DB and set. Writes go to DB, then the app **deletes** the key (not updates it). Deletes are idempotent, so they can be replayed safely if lost or delayed.
  - **Stale sets problem**: web server A reads value "a" from DB, then the DB changes to "b"; server B reads b and sets it; straggler A then sets "a" -> cache permanently wrong until next delete. **Leases**: every miss returns a 64-bit lease token; a delete invalidates outstanding leases; a set with a dead lease is dropped (like load-link/store-conditional).
  - **Thundering herd on hot keys**: a popular key is invalidated; thousands of web servers miss at once and hammer one DB shard, taking down everyone on that shard. Leases also **rate-limit refills**: the cache hands out a lease to one requester and tells the rest to wait briefly and retry, so only one goes to the DB.
  - **Stage 2, hundreds of servers (tens of millions ops/s)**: keys spread via **consistent hashing**; individual items are rarely accessed so replicating them is wasteful. But every web server talks to every cache server (all-to-all). **Incast congestion**: a wide parallel fetch returns all at once and overflows the *client-side* network (switch buffers), causing drops. Fix: client-side **sliding window** limiting outstanding requests; too big = congestion, too small = extra round trips; there is a sweet spot.
  - **Stage 3, multiple front-end clusters (thousands of servers, hundreds of millions ops/s)**: all-to-all does not scale, so replicate into independent clusters (web + cache) and accept some over-replication of data. Consistency: **McSqueal** tails the MySQL commit log, extracts keys to invalidate and broadcasts deletes to all clusters. Because it reads committed transactions, invalidation always happens *after* commit, so a later miss reads fresh data. Deletes are batched through layers of **mcrouter**, cutting packet rate ~18x, simplifying config (each stage only knows its downstream) and letting each stage buffer deletes if the next hop fails.
  - **Stage 4, multiple regions (>1B ops/s; e.g. Forest City NC, Prineville OR, Luleå Sweden)**: driven by fault tolerance (earthquakes, hurricanes). **Single master region**, others hold MySQL replicas. A write from a non-master region goes directly cross-country to the master and deletes the local cache. Race: replication lag means a local miss could read the old value from the replica and set it. **Remote markers**: before the cross-region write, set a marker key in local cache; replication's arrival deletes it. On a miss, if the marker exists, read from the master (slow but correct); else read the local replica. Acceptable because misses are rare.
  - Q&A: provision for the **tail** of all-to-all fan-out, not the average (per-server load gets "white hot" at peaks). Data partitioned into **pools** by churn and cost of a miss (high-churn pools keep items hours to days; expensive-miss data kept longer). Caches hold only the hot head; the DB holds the long tail. Flash-backed cache (McDipper) for colder data.

- **Decisions & trade-offs**
  - Delete vs update on write: delete is idempotent and fits demand-fill; update risks ordering bugs.
  - Over-replicating data across clusters costs memory but removes all-to-all scaling limits.
  - Multi-level routing is slower per operation but far simpler to operate; "operational efficiency is as important as performance".
  - Reading from the master on marker hit trades latency for read-your-writes consistency, only for the rare racing keys.
  - Separate cache and storage so read rate and storage capacity scale independently.

- **Rules of thumb / lessons they state**
  - Push complexity into the client library (mcrouter on each web server); no server-to-server communication between cache nodes.
  - Invalidate from the commit log, after commit, never before.
  - Use leases (or equivalent version tokens) on any look-aside cache that has concurrent writers.
  - Bound in-flight requests for wide fan-outs.
  - Size for p99 of fan-out load, not mean.
  - Partition cache by workload pattern (pools).

- **Failure modes & gotchas**: permanent staleness from racing sets; hot-key herds killing a DB shard (and every user on it); incast packet loss; cross-region replication-lag races; packet storms from naive invalidation broadcast.
  - (note: the 2013 design still holds conceptually; today many teams get similar properties from Redis/Valkey with client-side caching or from managed caches, and CDC tools like Debezium play McSqueal's role. Meta itself has since moved much of the social-graph caching to TAO, a write-through graph cache over MySQL, so read the TAO paper for graph-shaped data.)

- **Relevance to Sam**
  - Trameter supplier responses (hotel rates, Viator availability) are perfect look-aside cache items; use delete-on-change plus leases (or Redis SET NX "refill lock") so a hot destination page does not stampede RateHawk/Viator and burn rate limits.
  - When Trameter adds Postgres read replicas or a second region, drive cache invalidation from logical replication/CDC (Debezium) rather than app code; use a "recently written, read from primary" marker for the user's own bookings (read-your-writes).
  - Tereka: a user who just changed a budget must see the change instantly; the remote-marker idea is the pattern for read-your-writes on a replica.
  - Drive Button pages that fan out to many products per article: cap in-flight lookups (sliding window) rather than firing all at once.
## Attila Szegedi (ex-Twitter, presenting for Raffi Krikorian) — Real-Time Delivery Architecture at Twitter (https://www.youtube.com/watch?v=J5auCY4ajK8)
**Core idea in one line: acknowledge the write fast, then do everything else asynchronously, and choose per feature whether to pay at write time (fan-out-on-write into per-user Redis lists) or at read time (fan-in search), with a hybrid for celebrities.**

(Talk from about 2012–2013: ~150M active users, ~340M tweets/day.)

- **Mental models / first principles**
  - A home timeline is a reverse-chronological merge of everyone you follow, with rules (replies shown only if you follow both people, retweets from people you do not follow). Computing it on every read is too slow, so precompute.
  - **Write-path vs read-path duality**: home timelines = fan-out on write (expensive write, cheap read); search = index per token, fan-in at query time (cheap write, expensive read). Choose based on which operation is more frequent: timeline reads vastly outnumber searches.
  - Both are really Boolean operations over indexes (a timeline is a union of followees' streams; a search is an intersection of term postings), which is why Twitter considered unifying them.
  - The headline number is not 340M tweets/day; it is ~26 billion **deliveries**/day (~300K/s) because each tweet fans out to many followers. Size systems for the amplified number.
  - "Machines fall over all the time at this scale" — never assume anything is up.

- **Mechanisms**
  - **Write API**: persist tweet, dedupe, basic validation, return HTTP 200 in ~50 ms (mobile clients on flaky links should not hold connections). Everything else is decoupled and async along three independent paths: timeline fan-out, search ingest, push delivery (plus batch analytics).
  - **Fan-out service**: asks the social graph service for the author's followers and appends the tweet to each follower's timeline in a **Redis** cluster, pipelined in batches of ~4,000 destinations. Each timeline is replicated on **3 Redis instances** (hashing picks the first; fall back to others).
  - Why Redis over memcache: memcache stores opaque blobs, so appending meant fetch-deserialize-append-reserialize-write; Redis has native lists, so append is one command. Use **RPUSHX** (push only if key exists) so inactive users whose timelines were evicted cost nothing.
  - Store only tweet ID + user ID + a few flag bits (retweet source ID), not the tweet body, avoiding millions of copies for a celebrity tweet. Redis is configured with LRU eviction at a memory limit.
  - **Cross-DC replication** at the write-API level (replicate the incoming tweet stream and recompute in every data centre) rather than replicating Redis, which would cost too much bandwidth.
  - **Timeline service (read)**: fetch IDs from Redis then **hydrate** (author, avatar, text, geo, favourited state) from other services. Cache hit: ~1 ms Redis, p50 ~1 ms and p99 ~4 ms for lookup, ~50 ms total. Cache miss (user inactive for weeks): rebuild from social graph + followees' timelines, ~3 s, then reinsert.
  - **Search**: Ingester tokenizes; **Earlybird** (optimised Lucene) index shards; **Blender** scatter-gathers across Earlybirds, applies personal signals (location, interests), ranks and merges. Discover tab is an implicit Blender query.
  - **Push (Hosebird)**: ~1M persistent client sockets; a 4-level cascading fan-out tree of machines (add a level if traffic grows); edge boxes on gigabit NICs provisioned at **2–3x the highest spike ever seen**; SLA ~150 ms. Streams: firehose (all public tweets, ~25 MB/s, paid), garden hose (~1% sample), track/follow (server filters by tokens/users; may over-send and the client filters the rest), user streams (your home timeline pushed live).
  - **Social graph events are ~10x more frequent than tweets**; most edge RAM/CPU goes to keeping the follow graph coherent on each edge box; periodic rolling full refresh from the graph service as a consistency backstop.
  - Clients: on launch pull the timeline (backfill), then stay on push; pull again only on deep scroll.
  - **Mobile push/SMS**: separate "mobile follow" graph; dedicated data centre with lines to carriers; carriers apply back-pressure, so dropped SMS are usually the carrier.
  - Batch: Hadoop nightly analytics for "tweets you missed" emails.
  - Numbers: ~300K timeline reads/s, ~30K search queries/s, average ~4K tweets/s, peak ~6K, events push past ~10K; goal of finishing all computation for a tweet within a bounded time (he said ~100 s).

- **Decisions & trade-offs**
  - **Celebrity problem**: a 2M+ follower tweet means millions of Redis writes, making latency unpredictable and capacity planning hard. Proposed hybrid: above a follower threshold, skip fan-out; at read time merge the precomputed timeline with a live query of followed celebrities. Moves cost from write to read; tune threshold for the sweet spot. (note: Twitter did adopt this hybrid; it is now the textbook answer for feed design.)
  - Store references, hydrate at read: less memory, more read-time calls.
  - Push vs pull: push for active clients, pull for cold start and backfill.
  - Replicate inputs and recompute per DC vs replicating derived state: recompute when derived state is bigger than inputs.
  - Streaming compute (Storm, then) to do more on write and less on read, e.g. real-time reranking from clickstreams. (note: Storm was replaced at Twitter by Heron in 2015; today Flink/Kafka Streams are the usual choices.)

- **Rules of thumb**
  - Make the synchronous path tiny and fast; return early, process async.
  - Measure amplification factors (fan-out per write, events per user action) before capacity planning.
  - Provision edge/push capacity at 2–3x the worst observed spike.
  - Use data-structure-aware stores when you mutate collections; avoid read-modify-write of blobs.
  - Do not spend work on inactive users (conditional writes, eviction, rebuild on return).
  - Over-filter at the server cheaply and let clients refine.

- **Failure modes & gotchas**: celebrity fan-out causing unpredictable lag; evicted timelines making returning users wait ~3 s; social-graph churn dominating push cost; carrier back-pressure; the "I could build Twitter in an afternoon" fallacy (works for 5 friends, not at scale).

- **Relevance to Sam**
  - Trameter booking: accept the booking request quickly, persist an intent record, return an ID, then call Viator/RateHawk asynchronously with status updates (push via websocket/SSE or poll). Never hold a mobile user's connection for a slow supplier.
  - Feeds or "deals for you": fan-out-on-write for small audiences, fan-in at read for very popular items (e.g. a trending destination), same celebrity hybrid.
  - Drive Button: store references (product/supplier IDs) in articles and hydrate prices/availability at render time; replicate raw inputs and recompute derived buttons rather than syncing derived state.
  - Tereka: notification sends to many users should go through a queue with back-pressure handling; SMS/WhatsApp providers in Nigeria will throttle like carriers did.
## Bart de Water (Shopify Payments) — Shopify's Architecture to Handle the World's Biggest Flash Sales (https://www.youtube.com/watch?v=MV5Kdwzwcag)
**Core idea in one line: isolate tenants into "pods", keep the sensitive payment path physically separate, test at full scale in production every week, and assume dependencies fail (circuit breakers scoped narrowly, idempotent payment calls), because today's flash sale is tomorrow's base load.**

(InfoQ talk, late 2021. Stack: Rails monolith deployed ~40x/day by hundreds of devs, MySQL, Redis, memcache; Go and Lua for hot paths; React/GraphQL; React Native.)

- **Mental models / first principles**
  - Flash sales (sneaker/lipstick "drops" hyped on social media) produce a massive spike in seconds; stock can sell out instantly. Growth makes the spike permanent: today's flash sale becomes tomorrow's normal load.
  - Storefront and checkout are different systems in disguise: storefront = huge, read-heavy, cacheable traffic (most browsers never buy); checkout = write-heavy, touches many tables and external payment processors. Scale and protect them separately.
  - **Tenant isolation principle**: every request or job works on exactly one shop. Code never needs to know which pod a shop is on, so you can add pods to scale horizontally and move shops between them. Cross-shop features (Shop Pay) live in separate apps or the data warehouse.

- **Mechanisms**
  - **Pods**: a pod is a full, isolated copy of Shopify's stateful systems (MySQL, Redis, etc.) for one-to-many shops. Stateless workers are shared within a region so compute can flow to whichever pod has a sale. An overloaded MySQL in one pod does not affect others. Each pod is active in one region with replication to a passive region; whole-pod regional failover is possible. Pods are "cattle": they can rebuild or move a pod (e.g. for Kubernetes upgrades).
  - **Edge routing with OpenResty (nginx + Lua)**: blocks bots (resellers' bots hammer harder than humans and scalp limited stock) and runs **"Sorting Hat"**, a Lua lookup from host/domain to pod, then routes to the active region.
  - **Shop mover (rebalancing)**: copy all rows with the shop's ID to the new pod, tail the MySQL binlog to catch up (open-sourced as **Ghostferry**), when nearly in sync briefly lock writes and queue them, copy Redis jobs, flip the pod ID in the routing table, unlock. Downtime under ~10 s for most shops, under ~20 s for large ones. Old data deleted asynchronously. New shops are round-robined onto pods; the mover fixes hot spots later; the largest merchants get a dedicated pod; other big ones are throttled so they cannot monopolise a shared pod.
  - **PCI scope reduction**: card fields are iframes on a separate domain. They post to **CardSink**, which encrypts and returns a token; the monolith only ever sees the token. A background job sends token + metadata to **CardServer**, which decrypts, picks the processor via an adapter library and calls it (acquirer -> card network -> issuer). Result: hundreds of monolith developers stay out of PCI audit scope.
  - **Storefront rewrite**: new storefront renderer as a separate Ruby app; validated by **shadow traffic** (compare rendered HTML with the monolith's) before cutting over, with Lua-switchable instant fallback. Now faster and independently scalable. Next step: headless commerce (Hydrogen React framework, Oxygen hosting).
  - **Load testing in production with "Genghis"**: many worker VMs run Lua scripts describing realistic end-to-end flows (browse, add to cart, checkout; logged-in vs anonymous, which hit different code paths and caches), against benchmark shops that exist on every pod. Payments go to a **benchmark gateway** (Go) that returns successes/failures with production-like latency distributions so real processors are not load-tested. Run at least weekly. SLOs per service in "ServicesDB"; missing an SLO in a load test pages the owners to prioritise a fix. Two kinds: early **architecture tests** (new components) and later **scale tests** (push until it breaks). Close to the event, freeze and accept the measured limit rather than ship risky changes.
  - **Resiliency matrix + game days**: list each dependency, its failure modes and user impact; simulate outages to check alerts, automation and human runbooks.
  - **Circuit breakers (Semian library)** for HTTP, Redis, MySQL, gRPC clients: after several timeouts, open and fail instantly instead of waiting for more timeouts; half-open lets a few requests probe recovery. Fail fast enables **graceful degradation**: if the Redis session store is down, show a logged-out storefront rather than HTTP 500. **Toxiproxy** (Go) injects latency/outages into tests so degradation paths do not regress.
  - **Breaker scope**: default key is host+port/endpoint. For payments, add **country** to the key (acquiring is local; a Canadian processing outage should not block US or Mexican merchants). For shipping labels, add the **carrier**.
  - **Idempotent payments**: retrying a charge can double-charge -> disputes, fees, lost trust. Send an idempotency key per payment attempt. Internal library **Resumption**: an action is a list of steps; progress for each step is stored in the DB; on retry with the same key it runs each step's *recover* logic before calling the remote API again. Goal: effectively exactly-once.
  - Scale: BFCM peak ~32M requests/minute, ~$6.3B sales over the weekend (figures as presented).
  - **Modular monolith**: checkout is too entangled (orders, payouts, shipping, taxes) to extract; instead enforce component boundaries with static analysis (**Packwerk**): start by logging violations, then keep a list of known violations and fail the build on new ones. Goal: microservice-like isolation without network calls.
  - Analytics: pods' read replicas feed a central warehouse (Presto) for cross-shop analysis.

- **Decisions & trade-offs**
  - Pods/sharding vs bigger DB: they sharded around 2010–2012 when vertical scaling ran out; rewrites were too costly.
  - Monolith vs microservices: keep single-shop domains in the monolith with enforced boundaries; extract only parts with very different traffic profiles (storefront rendering) or regulatory needs (card vault).
  - Circuit breaker granularity: coarse keys are simple but over-block; adding domain dimensions (country, carrier) costs some coupling to the downstream's internals but limits blast radius (echoes Brooker).
  - Defer non-critical work until after the payment completes to shorten the "spinner" time.

- **Rules of thumb / checklist**
  - Every row carries a tenant ID; every unit of work touches one tenant.
  - Build a tenant mover early (bulk copy + binlog/CDC tail + brief write lock + routing flip).
  - Keep card data in a tiny separate service; tokenize at the browser.
  - Load-test realistic multi-step flows in production weekly, with a fake payment gateway.
  - Pair every breaker with a degraded experience and a fault-injection test.
  - Idempotency keys on every money-moving call, with persisted step progress.

- **Failure modes & gotchas**: bots scalping drops; one big merchant starving co-located shops; double charges from naive retries; breakers keyed too broadly blocking healthy countries; boundary erosion in a big monolith under deadline pressure.
  - (note: Ruby YJIT shipped experimentally in 3.1 and was rewritten in Rust; it is production-default-quality by Ruby 3.3+. Temporal or similar durable-execution engines now cover much of what Resumption does.)

- **Relevance to Sam**
  - Trameter bookings are Shopify's checkout problem: give each booking attempt an idempotency key, persist step progress (quote -> hold -> pay -> confirm with Viator/RateHawk), and on retry *recover* by querying the supplier's booking status before re-booking. Consider Temporal for this.
  - Key circuit breakers by supplier + endpoint + region (e.g. RateHawk hotels-EU vs hotels-Africa), and define a degraded UI per breaker.
  - Never touch raw cards: use Paystack/Flutterwave/Stripe hosted fields/tokens to stay out of PCI scope (also for Tereka).
  - Keep a fake supplier gateway with realistic latency and error mix for load and chaos tests; run Toxiproxy against it.
  - Drive Button: separate the read-heavy, cacheable "render button" path from the write path (click -> booking).
  - Start with a modular monolith with enforced boundaries (Python: import-linter or Tach do what Packwerk does) rather than microservices.
## Interview Pen — How does Netflix's CDN scale to over 100TB/s? | System Design (https://www.youtube.com/watch?v=pdPSLm629yk)
**Core idea in one line: Netflix built its own CDN (Open Connect) and pushes the content physically into ISPs and internet exchange points, pre-filled overnight by predicted popularity, with a cloud control plane steering each client to the best box.**

(Short explainer, ~10 minutes; simplified. Corrections flagged below.)

- **Mental models / first principles**
  - The internet is a mesh of ISPs that exchange traffic at **Internet Exchange Points (IXPs)** via peering. Without a CDN, a viewer in ISP A reaches Netflix in ISP C through multiple hops and maybe intercontinental cables: high latency, low throughput and enormous transit cost.
  - Video is huge, read-only and predictable, so the winning move is to put bytes as close to the viewer as possible and keep the origin out of the hot path.
  - **Aligned incentives**: Netflix is a large share of internet traffic, so placing Netflix boxes inside an ISP saves the ISP backbone and transit bandwidth too. That symbiosis is why ISPs host the hardware. (Netflix supplies the appliances to qualifying ISPs at no charge.)
  - **Separate control plane from data plane**: the data plane (streaming bytes) lives on the appliances; the control plane (what goes where, which box serves which client) runs centrally in AWS.

- **Mechanisms**
  - **Open Connect Appliances (OCAs)** at two kinds of site: at IXPs (serving many ISPs that peer there) and embedded inside ISP networks near users.
  - Hardware tiers per the video: storage (HDD-heavy, large catalogue), flash (SSD, for the hottest titles at high-traffic sites), and "global" (cheaper, for smaller/less-developed sites).
  - **Fill**: content flows from origin to IXP OCAs **nightly in off-peak windows**, driven by new releases and changing viewing patterns; embedded ISP OCAs then fill from the IXP boxes, so fill traffic avoids crossing ISP boundaries.
  - **Telemetry and steering**: every OCA reports health, load, network conditions and what it stores to a cache-control service in AWS (must be globally available). When a client presses play, a steering service (the video calls it "Koda") picks OCAs based on the client's location, network conditions and which boxes hold that title, and returns URLs; the client streams directly from them.
  - The design is openly documented on Netflix's Open Connect site, including ISP integration guides.

- **Decisions & trade-offs**
  - Build own CDN vs rent: only worth it at extreme, predictable volume; buys cost control, peering relationships and tailored hardware, costs a hardware/ops organisation.
  - Proactive fill (push predicted content in quiet hours) vs reactive cache-on-miss: proactive avoids peak-time origin load and cold-miss latency but needs good popularity prediction.
  - Storage tiers trade cost per TB vs throughput per box; place flash where demand is concentrated.
  - Central steering keeps appliances simple but makes the control plane a critical global dependency (it must be highly available; if it fails, playback start fails even though bytes are local).

- **Rules of thumb**
  - Push static heavy content to the edge; keep the origin only for fill and long-tail misses.
  - Schedule bulk replication off-peak.
  - Tier caches (origin -> regional/IXP -> embedded edge) so each layer fills from the nearest upstream.
  - Steer clients with live telemetry, not static DNS geography alone.
  - Look for deployment models where your infrastructure saves your partner money.

- **Gotchas / corrections**
  - (note: OCAs do **not** each hold the whole catalogue, despite a line in the video; they hold the subset predicted to be popular in that area, and the video itself later says not every node has all content. Steering returns a ranked list of OCAs so clients can fail over between them.)
  - (note: "Koda" is the video's name; Netflix public material describes the playback/steering services in AWS rather than a service by that name. Netflix also uses peer filling between OCAs, and its FreeBSD/NGINX OCAs serve on the order of hundreds of Gb/s per box using kernel TLS and sendfile. The "100 TB/s" title figure is not discussed in the transcript.)
  - Skipped course promotion at the end.

- **Relevance to Sam**
  - Trameter: images and static destination content should sit on a CDN (Cloudflare/CloudFront) with long cache lifetimes. Precompute and push popular destination pages, location tiles or search suggestions off-peak, as Netflix pre-fills by predicted demand.
  - The control-plane/data-plane split applies to the Drive Button: a central service decides which bookable buttons to embed (control plane), while the rendered widgets or JSON are served from edge cache (data plane), so publishers' pages stay fast even if the backend is slow.
  - For Africa-first products (Tereka, Trameter), latency to European/US origins is large; Cloudflare has PoPs in Lagos and elsewhere, so serve static assets and cacheable API responses from the edge.
## Philipp Lackner — The Genius System Behind the Uber App's Real-Time Map (https://www.youtube.com/watch?v=gHIs0Mdow8M)
**Core idea in one line: Uber's live map works because it replaced polling with a push pipeline that separates "when", "what" and "how" to push, indexes the world into H3 hexagons so "nearby" is a cell lookup instead of a distance scan, and hides bad mobile networks with edge servers and client-side prediction.**

(Short explainer, ~10 minutes, mobile-developer angle.)

- **Mental models / first principles**
  - Riders, drivers and backend services must stay in near-real-time sync across millions of devices on flaky cellular networks.
  - **Polling is waste at scale**: most polls return nothing new yet each costs headers, server work and battery. At Uber, polling grew to ~80% of all app network requests, and concurrent polls at launch competed and delayed first render (cold start got much worse).
  - **"Nearby" is the core query**: computing distance from each rider to every driver is O(N) per rider, so O(riders x drivers) overall. Spatial partitioning turns it into a lookup of a few cells.
  - On mobile you cannot rely on steady updates; the UI must stay smooth with missing data.

- **Mechanisms**
  - **RAMEN (Real-time Asynchronous MEssaging Network)**, a push system with three separated responsibilities:
    1. **Fireball** decides *when* to push: listens to domain events (ride requested, driver accepted, location changed) and filters, e.g. skip location updates that moved too little.
    2. **API gateway** decides *what*: expands the minimal trigger into the full client payload (locale, OS, other context).
    3. **RAMEN server** decides *how*: holds the client connection and delivers with **at-least-once** guarantees. Originally built on **Server-Sent Events**; migrated to **gRPC bidirectional streaming** so clients can also send on the same channel.
  - **H3 hexagonal index** (open-sourced by Uber): any lat/lon maps to a hexagon cell ID at a chosen resolution. Query nearby drivers with a **k-ring** (all cells within k steps; k=1 gives 7 cells, k=2 gives 19). Cost drops from O(N drivers) to about O(k^2) cells + O(M) drivers actually nearby (e.g. check 100 drivers, not millions).
  - Why hexagons, not squares: every hexagon neighbour's centre is the same distance away; with squares, diagonal neighbours are farther ("corner bias"), so a k-ring of hexagons approximates a circle better.
  - The same index powers surge-pricing zones, ETA prediction and demand forecasting: one spatial key reused across the business.
  - **Edge servers**: entry points near users (e.g. Frankfurt for Berlin rather than California), with caching; ~100 ms saved per request on 4G vs a server ~10,000 km away.
  - **Client smoothing**: **dead reckoning** predicts position from last known speed and heading between sparse updates; a **Kalman filter** blends predictions with real GPS fixes so the car icon glides instead of jumping.
  - Aside: rumours of "phantom cars" to make areas look served; Uber denies this.

- **Decisions & trade-offs**
  - Poll vs push: push needs persistent connections and delivery logic but slashes wasted requests and latency. SSE is simple, server-to-client only; gRPC streams are bidirectional but heavier. WebSockets are the common alternative.
  - Filter at the source (Fireball's "moved enough?") vs send everything: less traffic, slightly staler map.
  - Squares/geohash vs hexagons: geohash is simpler, has prefix locality and works in plain B-tree indexes, but has edge/corner artefacts; H3 has uniform neighbours but cells do not nest perfectly between resolutions (children only approximately cover the parent).
  - Client prediction trades accuracy for perceived smoothness; must correct gracefully when real fixes disagree.

- **Rules of thumb**
  - If most requests return "no change", switch to push or long-poll with change notifications.
  - Split "should we notify?", "build payload" and "deliver" into separate components so each scales and evolves independently.
  - Index geographic data by cell ID at write time; query by neighbour cells, then do exact distance on the small candidate set.
  - Put entry points near users; design the client to tolerate gaps.

- **Gotchas**
  - (note: H3 cells are not all identical: the grid includes 12 pentagons and cell areas vary with latitude, so equal neighbour distance holds locally, not globally. The k-ring cost is 3k(k+1)+1 cells.)
  - (note: RAMEN's move from SSE to gRPC is documented in Uber engineering posts around 2022–2023.)
  - At-least-once delivery means clients must dedupe or handle repeated events idempotently.

- **Relevance to Sam**
  - Directly relevant to Trameter's location data (GeoNames ~6M rows, OSM, GTFS transit stops): pre-compute an H3 cell ID column (e.g. res 7–9) for every place, hotel, stop and supplier product; "nearby" and spatial joins become integer-key joins in DuckDB (the H3 DuckDB extension) or Postgres, then refine with exact distance. This also helps Sam's 16GB-RAM limit: joins on cell IDs are cheap and chunkable by parent cell.
  - Entity matching between suppliers (Viator activities vs RateHawk hotels vs GeoNames) can use H3 cells as a blocking key before fuzzy name matching.
  - Booking status updates (pending -> confirmed) should be pushed via SSE/WebSocket with at-least-once delivery and idempotent client handling instead of polling the supplier status endpoint from the app.
  - Demand heatmaps by H3 cell can drive which destinations to precompute or promote (and relate to Sam's car-park satellite idea).
