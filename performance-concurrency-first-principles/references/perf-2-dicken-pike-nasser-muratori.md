# perf-2 — cross-cutting principles

1. **Know the latency ladder by heart**: ~1 ns instruction/L1, ~10 ns L3, ~100 ns RAM, ~10–100 µs NVMe, ~1 ms same-region network or network disk, 1–10 ms HDD seek, 70–250 ms cross-continent RTT. Order of magnitude is what matters. (Dicken, napkin math)
2. **Budget before you profile**: sum the hops (network, proxies, storage, CPU) to get an expected time; a measurement several times above budget is a bug worth chasing, one near budget is physics. (Dicken; Muratori, Marco Show)
3. **Estimate the peak, aim within ~2x**: compute the hardware ceiling (bandwidth, cores, RTT) on paper; distrust claims that something "can't be faster" without that estimate (Windows Terminal: 7,000 fps renderer in a day). (Muratori, Marco Show)
4. **Get the cheap 30x first**: most gains come from not doing something wasteful, not from heroic micro-optimisation; read assembly to know what code becomes, never hand-write it. (Muratori, Marco Show)
5. **Kill serial dependency chains**: overlap independent work (parallel fetches, concurrent supplier calls); a 3 s waterfall can become ~50 ms. Latency of a fan-out = slowest branch, not the sum. (Muratori, Marco Show; Pike, Go Concurrency Patterns)
6. **Concurrency is structure, parallelism is execution**: design independent, communicating pieces first; parallel degree is a later, tunable knob. A correct concurrent design runs correctly on 1 core or 100. (Pike, Concurrency is not Parallelism)
7. **Adding stages or workers can speed things up only if resources scale and contention is removed**: more gophers without more carts just adds contention; pipelines with buffers keep every stage busy. (Pike, Concurrency is not Parallelism)
8. **Fan-out + deadline + replication = fast and robust**: fan out to backends, bound total time with a timeout, return partial results, and hedge with replicas (first reply wins) for idempotent reads; always cancel losers. (Pike, Go Concurrency Patterns)
9. **Share memory by communicating**: pass data over channels/queues instead of locking shared state; use atomics/mutexes only for tiny things like counters. (Pike, both talks)
10. **The channel/queue is the interface**: a service that exposes one result stream is trivially mockable and composable (generator, fan-in, quit, round-trip cleanup). (Pike, Go Concurrency Patterns)
11. **Never decide on stale concurrent state**: checking a channel's reader count or length before acting is a time-of-check/time-of-use bug; rely on the operation itself. (Pike, Go Concurrency Patterns Q&A)
12. **Waiting vs computing decides the tool**: I/O-bound (APIs, disk, DB) -> async/event loop on few threads; CPU-bound and partitionable -> processes (or native multithreaded engines); shared-memory threads are fast but hardest to get right. (Nasser)
13. **Never block the event loop**: one synchronous call or CPU-heavy step stalls every request on that loop; offload to a process/thread pool. (Nasser; implied by Pike's runtime design)
14. **Data format determines parallelism**: newline-delimited or row-group/columnar files split cleanly across cores; JSON needs speculative parsing; LZ streams are inherently serial. Choose storage formats with parallel processing in mind. (Muratori, Marco Show / 1BRC)
15. **Prefer associative aggregates and partition-local state**: compute min/max/sum/count per core and merge once; medians and exact distinct counts are harder to parallelise. Per-key hash lookup is usually the real hot loop. (Muratori, Marco Show / 1BRC)
16. **"Someone else is slow" is not an excuse unless it is physics**: investigate artificially slow dependencies (DB, services), or the slowness cascades across teams. (Muratori, Marco Show)
17. **Performance is a business lever, not a niche**: Facebook, Twitter and Uber repeatedly did multi-year whole-system rewrites for 2x–5x speed, 50% less hardware or 75% smaller apps, backed by engagement data; slowness is usually spread everywhere, not in one hotspot. (Muratori, Performance Excuses Debunked)
18. **Preserve performance options in V1**: choose language, data store and architecture so that V2 does not require a rewrite (Uber Python -> Go, Facebook HTML5 -> native). (Muratori, Performance Excuses Debunked)
19. **Build vs buy is a maintenance decision**: only own a core component (DB, server) if people want to maintain it for a decade. (Muratori, Marco Show)

---

## Ben Dicken — The numbers EVERY ENGINEER should know (napkin math) (https://www.youtube.com/watch?v=PFEBo7SMX3M)
**Core idea in one line.** Memorise order-of-magnitude latencies for CPU, cache, RAM, disk and network so you can instantly tell whether a measured time is "physics" or "something is wrong".

- **Mental models / first principles**
  - A computer is a hierarchy: CPU (with L1/L2/L3 cache inside) -> RAM (volatile, fast, pricier per GB) -> disk (persistent, cheaper, slower) -> network (other machines, same rack to other continents). Each step outward costs roughly one or more orders of magnitude.
  - Most useful work today is networked (client -> server -> DB -> other APIs), so network hops usually dominate end-to-end latency, not CPU.
  - You do not need exact numbers; you need the order of magnitude, held in your head without looking anything up.
- **Mechanisms / the napkin table** (rounded, as given)
  - Clock: 4 GHz = 4 billion cycles/s per core; an 8-core chip does that on each core. Instructions take 1 to ~10 cycles; napkin it as **~1 ns per instruction**.
  - Units: ms = 10^-3 s, µs = 10^-6 s, ns = 10^-9 s (x1000 per step).
  - CPU cache: **L1 ~1 ns, L2 ~3 ns, L3 ~10 ns** (varies by vendor and year).
  - **RAM ~100 ns** (a full order of magnitude above L3; sometimes worse).
  - **NVMe SSD random read ~10–100 µs** (say ~50 µs); SATA SSD slower; **network-attached disk ~1 ms or more**; **spinning HDD random read 1–10 ms**.
  - Network: **same region/datacenter ~0.5–1 ms**; US east–west coast ~70 ms RTT; US East–Europe ~150 ms; US–Asia-Pacific 200–250 ms.
  - Object stores (S3, R2) sit on HDD-class storage: optimised for cheap, durable, huge files, not low latency.
  - Latency (time for one operation) differs from throughput (work per second); sequential vs random access and payload size (1 MB vs 1 GB) change the answer massively. Reference: Simon Eskildsen's (Turbopuffer) "napkin-math" GitHub repo and his SRECon talk, which includes benchmarks plus throughput numbers (Redis/Memcached/MySQL query, sequential SSD, fsync, etc.).
- **Decisions & trade-offs**
  - RAM vs disk: RAM is ~2–3 orders of magnitude faster than even NVMe but volatile and costlier; HDD still wins for cheap bulk storage (media, object stores).
  - Data-centre placement: if users are on another continent, a single round trip is 150–250 ms; this is a hard floor no code optimisation fixes. Put compute/data near users or reduce round trips.
- **Rules of thumb / checklist**
  - Before profiling, build a budget: count network hops (proxy, load balancer, DB, storage) x ~1 ms each in-region, plus disk reads, plus a little CPU. Compare to measured time.
  - Worked example: `SELECT * FROM users WHERE id = 5000` in-region. Budget: ~1 ms network + possibly another hop to network storage + maybe a load balancer hop + ~50 µs NVMe read = worst case ~3–4 ms. If you measure 10 ms, something is off (bad network path, untuned Postgres, etc.) and worth investigating. If you measure 2 ms, it is roughly physics; move on.
  - Same for frontend/full-stack: user in California, servers in Oregon -> ~15–20 ms RTT. If a page click should be ~50 ms by the budget and takes 300 ms, dig in.
- **Failure modes / gotchas**
  - Believing "SSD is fast" means disk is free: it is still ~100–1000x slower than RAM.
  - Treating RAM as "instant": a cache miss to RAM is ~100 cycles of lost work.
  - Ignoring hidden hops (proxies, LBs, network-attached volumes such as cloud EBS-type disks) that each add ~1 ms.
  - (note: numbers drift by hardware generation; NVMe Gen5 and CXL memory shift some figures, but the order-of-magnitude ladder remains valid in 2026.)
- **Relevance to Sam**
  - Trameter booking flows chain supplier APIs (Viator, RateHawk, Coras) often hosted in EU/US while users and the hub sit in Lagos: each sequential call may cost 100–250 ms RTT. Budget per hop, then parallelise independent calls and cache supplier responses near the app.
  - For the 6M-row GeoNames/OSM pipelines: keep hot working sets in RAM and read files sequentially (columnar Parquet, large chunks) rather than random row reads; a random disk read per row is ~1000x a RAM read.
  - Use napkin budgets as an alerting baseline: if a Tereka or Trameter endpoint's p50 is far above its hop budget, investigate before scaling hardware.

## Rob Pike — Concurrency is not Parallelism (Heroku Waza 2012) (https://www.youtube.com/watch?v=oV9rvDllKEg)
**Core idea in one line.** Concurrency is a way to *structure* a program as independently executing pieces that communicate; parallelism is *executing* many things simultaneously. Get the structure right and parallelism becomes a free, tunable variable.

- **Mental models / first principles**
  - The world is parallel (multicore, networks, users), but mainstream languages model it badly. The fix is a vocabulary for composition, not just "run on more cores".
  - Concurrency = dealing with many things at once (structure). Parallelism = doing many things at once (execution). Related but distinct.
  - Example of concurrency without parallelism: OS device drivers (mouse, keyboard, network) are independent pieces even on one core. Example of parallelism without much concurrency: a vector dot product split across SIMD lanes. Pike also cites Sawzall, a highly parallel language with no concurrency.
  - Concurrency needs communication to coordinate pieces. Foundation: Tony Hoare's 1978 paper "Communicating Sequential Processes" (CSP); Erlang and Go derive from it.
  - Symptom of confusing the two: people ran Go programs on more processors and they got *slower*, then concluded Go was broken. The design, not the language, was wrong.
- **Mechanisms (the gopher parable)**
  - One gopher moves books from pile to incinerator with a cart. Adding a second gopher without a second cart does nothing; resources must scale with workers. Two gophers sharing a pile and incinerator need coordination (contention at the shared ends).
  - Duplicate everything (pile, incinerator, gophers) -> 2x throughput: this is "concurrent composition" of one procedure, instantiated twice.
  - Pipeline design: split into stages (loader, carrier, unloader, empty-cart returner). Adding a stage *adds* work but can make the whole thing faster because each stage stays busy; up to 4x in the ideal case.
  - Staging pile in the middle: two different procedures decoupled by a buffer. Then replicate the whole pipeline along another axis (8, 16 gophers).
  - Key point: each design is correct whether one gopher runs at a time (single core) or all run at once. Parallelism is decided later.
  - Map to real systems: books = web content, gophers = CPUs, cart = network/marshalling code, incinerator = proxy/browser. That is a web-serving architecture (proxies, buffers, forwarding agents, replicas).
- **Go primitives**
  - `go f(x)`: start f without waiting (like `&` in a shell). Goroutines share an address space, are far cheaper than OS threads, start with small stacks that grow and shrink, and are multiplexed onto OS threads by the runtime; a goroutine blocking on a syscall does not stall others. Pike debugged a production program with 1.3 million goroutines, ~10,000 active.
  - Channels: typed pipes; a receive blocks until a value arrives. Channels are first-class values and can be sent inside messages (like passing a file descriptor), which enables direct reply paths.
  - `select`: a switch over communications; waits for whichever channel is ready, picks randomly if several are, and a `default` clause makes it non-blocking.
- **Patterns shown**
  - Background daemon: closure that ranges over an input channel and forwards to output.
  - Simple worker pool: shared input and output channels, N workers started with `go`, a generator sends work, a collector reads results in completion order. Correct on 1 or 1000 cores; no mutexes.
  - Load balancer: a request carries a function and its own reply channel. Workers hold a request channel and a pending count. The balancer loops on `select` over (new request -> dispatch to least-loaded worker via a heap/priority queue, increment pending) and (done -> decrement pending, fix heap). Replies flow worker -> requester directly, bypassing the balancer. Keeps workers at near-uniform load.
  - Replicated query / first response wins: fire the query at every replica in its own goroutine, writing into a channel buffered to the replica count; return the first answer. Tolerates a dead replica and cuts tail latency. Missing piece: cancel the losers (today: `context.Context`).
- **Decisions & trade-offs**
  - Design the decomposition first (pipeline stages vs replicated workers vs both); choose the parallelism degree afterwards based on hardware and measured bottlenecks.
  - Pipelines add hand-off overhead; they pay off only when stages are balanced and buffers absorb jitter.
  - Buffered channel sized to the number of senders prevents goroutine leaks when only one result is consumed.
- **Rules of thumb**
  - Prefer communicating over sharing memory; if the design needs locks everywhere, re-think the decomposition.
  - Scale the resources (carts, connections) with the workers, or adding workers just adds contention.
  - "More cores made it slower" means the work is serialised on shared state or communication overhead dominates; fix the structure.
- **Failure modes / gotchas**
  - Shared ends (pile, incinerator) become contention points.
  - First-response pattern without cancellation leaks work on the slow replicas.
  - (note: since Go 1.5, GOMAXPROCS defaults to all cores, so the "runs slower on more CPUs" confusion is rarer; `context` cancellation, `errgroup` and Go 1.21+ structured logging are the modern companions.)
- **Relevance to Sam**
  - Trameter supplier fan-out: treat each supplier (Viator, RateHawk, Coras) as an independent process; fan out concurrently, collect via a channel/queue, return partial results on timeout. Hedged/replicated requests suit idempotent reads (availability searches), not bookings.
  - Data pipelines: model 6M-row GeoNames jobs as read -> transform -> write stages connected by bounded queues; then scale the slow stage's worker count. In Python this maps to asyncio queues for I/O stages and a process pool for CPU stages.
  - A least-loaded dispatcher beats round-robin when task durations vary widely (e.g. LLM calls in the Drive Button pipeline).

## Rob Pike — Google I/O 2012: Go Concurrency Patterns (https://www.youtube.com/watch?v=f6kdp27TYZs)
**Core idea in one line.** A handful of tiny composable patterns (generator, fan-in, select, timeout, quit, replication) turn a slow, sequential, failure-sensitive service into a fast, concurrent, replicated, deadline-bounded one, with plain sequential code inside each piece.

- **Mental models / first principles**
  - Concurrency is the composition of independently executing computations; it is a software-construction model for interacting with a world full of independent agents. Parallelism is optional.
  - Lineage: Hoare's CSP (1978) -> Occam, Erlang, Newsqueak/Alef/Limbo, Concurrent ML -> Go. Go's distinction: channels are first-class values. Erlang/CSP address a process by name (like writing to a file by name); Go writes to a channel (like a file descriptor). Formally equivalent, but the indirection matters for composition and testing.
  - Motto: do not communicate by sharing memory; share memory by communicating.
- **Mechanisms**
  - Goroutine: independently executing function with its own small stack that grows/shrinks automatically (heap-allocated by a special allocator); multiplexed onto OS threads created as needed so no goroutine blocks others. Thousands to millions are practical. Gotcha: when `main` returns, the program exits and kills all goroutines.
  - Unbuffered channel: send and receive both block until the other side is ready, so a channel operation both communicates *and* synchronises (lockstep point). Buffered channels decouple sender from receiver (like Erlang mailboxes) and do not synchronise on send.
  - `select`: evaluates all channel cases, blocks until one can proceed, picks pseudo-randomly among ready ones, `default` makes it non-blocking. No priorities; to prioritise, nest selects (try important case first with default, then the general select).
  - Demo: a chain of 100,000 goroutines passing an int (Chinese whispers) compiles and runs in about a second.
- **The patterns**
  1. Generator: a function that starts a goroutine and returns a receive-only channel; from outside it looks like a service handle. Multiple instances = multiple services.
  2. Fan-in / multiplexer: merge several channels into one so a fast producer is not held back by a slow one (either one goroutine per input, or a single goroutine with `select`).
  3. Restoring sequence: send a message carrying a "wait" channel; producer blocks until the consumer signals, giving lockstep when needed.
  4. Timeout per message: `select` on the data channel and `time.After(1s)`.
  5. Timeout for the whole conversation: create the `time.After(5s)` channel once outside the loop.
  6. Quit channel: caller signals stop; for cleanup, make it round-trip (quit, then the worker replies "done" after cleanup) so main does not exit mid-cleanup.
  7. Daisy chain: pipelines of goroutines are cheap.
- **Worked case: "Google Search" toy**
  - Fake backends (web, image, video) each sleep up to ~100 ms.
  - v1 sequential: latency = sum of all backends (~100–300 ms).
  - v2 fan-out with goroutines + fan-in channel: latency = slowest backend (~15–90 ms). No locks or callbacks.
  - v2.1 add a global 80 ms timeout: bounded latency, but slow backends' results are dropped (partial results).
  - v3 replication: `First(query, replicas...)` launches the query on every replica and returns the first reply. Combined with fan-in and timeout: with very high probability all three result types return in under 80 ms (observed 18–56 ms).
  - Lesson: sequential + fragile -> concurrent + replicated + robust, without memory barriers or callback chains (contrast with Node.js callbacks of 2012).
- **Decisions & trade-offs**
  - Use channels/goroutines to glue big components together; use `sync` / `sync/atomic` for small things like a counter or reference count. A goroutine-plus-channel counter is overkill.
  - Per-message vs whole-conversation timeout depends on whether you bound each step or the end-to-end SLA.
  - Replication cuts tail latency but multiplies backend load; use for idempotent reads.
- **Rules of thumb (from Q&A too)**
  - Test concurrent services by substituting the channel: the channel *is* the interface, so a mock is just another goroutine feeding it.
  - Use the race detector (ThreadSanitizer-based, now `go test -race`) to catch data races; model checkers like SPIN for protocol verification.
  - Do not query "how many readers/writers" or channel length to make decisions: the answer can be stale before you act (time-of-check/time-of-use). Rely on the communication actually happening.
  - Multiple receivers on a channel get values FIFO, first come first served.
- **Failure modes / gotchas**
  - Forgetting that main exiting kills goroutines (lost cleanup).
  - Goroutine leaks: a goroutine blocked forever sending to a channel nobody reads. Pike says it is often garbage-collected in simple cases. (note: in reality a blocked goroutine is NOT garbage-collected in Go; it leaks until the program ends. Use buffered channels sized to senders or `context` cancellation. Also, before Go 1.23, an unstopped `time.After` timer was not collected until it fired; Go 1.23 fixed timer GC.)
  - Replicated requests without cancelling the losers waste backend capacity.
- **Relevance to Sam**
  - Trameter search is exactly this toy: query hotels (RateHawk), activities (Viator), transport (Coras/GTFS) concurrently, enforce a global deadline (e.g. 800 ms), return whatever arrived, and backfill later. In Python: `asyncio.gather` / `TaskGroup` with `asyncio.timeout`, or `asyncio.wait(..., return_when=FIRST_COMPLETED)` for hedged replicas.
  - Design every supplier adapter as a "generator": it owns its connection pool and retry logic and exposes a single result stream; this makes mocking in tests trivial.
  - Always pair fan-out with cancellation and a bounded number of in-flight requests to respect supplier rate limits.

## Hussein Nasser — Asynchronous vs Multithreading and Multiprocessing Programming (https://www.youtube.com/watch?v=0vFgKr5bjWI)
**Core idea in one line.** A blocked thread waiting on I/O does no work; async I/O frees that single thread to do other work, threads share memory (and its hazards), and processes isolate memory and scale out across cores and machines.

- **Mental models / first principles**
  - Distinguish CPU-bound work (computing primes, hashing: the thread really is busy on the CPU) from I/O-bound work (disk read, REST/gRPC call, printing: the disk controller, NIC or remote server does the work and your thread just waits).
  - Synchronous: issue a request and block until the answer arrives; all subsequent code in that thread, including UI handling in a single-threaded app, is frozen.
  - Async exists because waiting is wasted capacity: hand the I/O to the OS/controller with a callback, keep running other code, resume when the result is signalled.
- **Mechanisms**
  - Threads: a process is a container with at least one thread; you can spawn more, and they share the process's memory and resources. That sharing is the hazard: races and the need for locks/mutexes (thread safety), same class of problem as database locking. On multicore CPUs threads can truly run in parallel, not just time-slice.
  - Async / event loop (Node.js is the canonical example: single-threaded, non-blocking): the thread submits I/O, registers a callback, and keeps going; an event loop checks for ready callbacks and runs them. Evolution of ergonomics: nested callbacks ("callback hell", AJAX era ~2003–2004) -> promises (`then/catch`) -> `async/await`, which is syntactic sugar making async code read sequentially.
  - Multiprocessing: separate processes with their own memory; they communicate through IPC: sockets/TCP on localhost, a shared store like Redis, etc. Processes can be spread across machines; containers are a more isolated version of the same idea. Hadoop-style frameworks split work the same way.
  - Worked example: brute-forcing an MD5 hash. CPU-bound and embarrassingly parallel, so partition the candidate space (dictionary A–M to process 1, N–Z to process 2) across processes or machines; a reverse proxy (e.g. nginx with Lua) could even route partitions to containers.
  - Aside: on Linux threads are implemented as lightweight processes (tasks), while Windows has distinct thread objects.
- **Decisions & trade-offs**
  - I/O-bound and many concurrent waits -> async on one thread (cheap, no locks, but any CPU-heavy step blocks the whole loop).
  - CPU-bound and partitionable -> multiprocessing (true parallelism, isolation, scales beyond one box; cost: IPC/serialisation overhead and more memory).
  - Multithreading -> shared memory is fast but hard to make correct; Nasser personally avoids it and notes SQLite's author dislikes threads too.
- **Rules of thumb**
  - First ask: is the thread waiting or computing? That decides async vs processes.
  - Prefer async/await over raw callbacks for readability.
  - Share nothing between processes unless through an explicit channel (socket, queue, Redis).
- **Failure modes / gotchas**
  - Single-threaded UI or event loop stalls when any synchronous call sneaks in.
  - Race conditions and deadlocks with shared-memory threads.
  - (note: the talk is informal and opinionated. "Multithreading is evil" is too strong in 2026: thread pools are standard for blocking I/O libraries and Python 3.13+ free-threaded builds (PEP 703, officially supported from 3.14) make threads viable for CPU work in Python. Also, async does not help CPU-bound work at all; it must be offloaded to a process/thread pool. Rainbow tables are precomputed hash lookups, not brute force; the example conflates the two.)
- **Relevance to Sam**
  - Supplier calls (Viator, RateHawk, Coras), LLM calls in the Drive Button pipeline and geocoding APIs are I/O-bound: use `asyncio` + `httpx.AsyncClient` with a semaphore to cap concurrency per supplier, not a thread per call.
  - GeoNames/OSM matching, fuzzy string scoring and geometry joins are CPU-bound: use `ProcessPoolExecutor`, multiprocessing over Parquet chunks, or engines like Polars/DuckDB that parallelise natively in Rust/C++ (bypassing the GIL).
  - Mixed pipelines: async front for fetching, process pool for parsing/scoring, linked by bounded queues; never run a heavy pandas step inside the event loop of a FastAPI endpoint.

## Casey Muratori (Molly Rocket) — Performance Excuses Debunked (https://www.youtube.com/watch?v=x2EOOJg8FkA)
**Core idea in one line.** The five common excuses for ignoring performance collapse against the public engineering blogs of successful companies, which repeatedly spend years on whole-system performance rewrites; preserving performance options early is far cheaper.

- **Mental models / first principles**
  - Performance = resource consumption independent of correctness: CPU time, network time, disk footprint, memory, battery, binary size.
  - The five excuses: (1) hardware/compilers are so fast anything is fast enough; (2) the difference is always small (~10%); (3) not worth it financially, ship features instead; (4) only niche domains (games, embedded) care; (5) problems concentrate in a few hotspots that a specialist will fix later.
  - His claim is not that these are never true, but that they cannot be general excuses for the average developer.
- **Evidence (company case studies as cited by Muratori)**
  - **Facebook**: 2009 new storage system, couple of years of work, same load on ~50% less hardware. 2010 "make Facebook 2x faster": org-wide effort, 6+ months after 1.5 years of prior perf work, new libraries and rewrites; motivated by experiments (corroborated by Google/Microsoft) that faster pages mean more engagement. 2012 rewrote iOS app from HTML5 to native (6 months, no new features, gave up daily web-style updates), then Android the same year. 2017 React Fiber rewrite for responsiveness. 2018 PHP/Hack compiler work for ~21.7% gain at "huge" effort. 2020 Messenger rewritten from scratch to cut footprint ~75% (multi-year). 2020 facebook.com stack rebuilt for app-like performance ("performance can't be a tax on shipping"). 2021 Relay compiler rewritten in Rust (from JS) because incremental gains could not keep up with query growth; ~5x faster.
  - **Twitter**: 2011 search rewrite (MySQL -> real-time Lucene, Rails -> Java "Blender" server); 2012 built distributed profiling and undid front-end architecture choices from two years earlier; 2015 Heron replaced analytics stack, 2017 further low-level tuning, 2021 replaced Heron and other core infra.
  - **Uber**: 2016 moved from Postgres to the custom Schemaless store, claiming infra would fail by year-end without it (much of a year, many engineers); Schemaless workers first in Python, then rewritten in Go purely for speed; wrote Pyflame because existing Python profilers were too slow to be accurate, motivated by compute cost. Swift rewrite of the iOS app hit binary-size limits, reportedly an eight-figure business hit. 2020 Uber Eats app rewrite (performance one of two reasons); 2021 fulfillment platform rewrite (two years) because 2014 architecture would not scale.
  - Same pattern at Slack, Netflix, Yelp, Shopify, LinkedIn, eBay, HubSpot, PayPal, Salesforce, Microsoft.
- **Rebuttals**
  - (1) Fast hardware: if anything were fast enough, nobody would port JS to Rust or build Hack compilers.
  - (2) Small gains: observed gains were 2x, 5x, 75% smaller, 50% less hardware.
  - (3) Not worth it: a public company repeatedly funds it, backed by engagement data.
  - (4) Niche: rewrites touched iOS, Android, web front end, back end, internal tools.
  - (5) Hotspots: you do not rewrite an entire app or compiler if one hotspot were the issue; you would FFI that piece. Without deliberate design, slowness is spread across the whole codebase ("uniformly slow"), not concentrated.
- **Decisions & trade-offs**
  - Legit debate remains: how much to care in a quick V1 versus V2; but the evidence suggests early choices that ignored performance forced expensive full rewrites later.
  - The one genuinely obsolete practice is hand-written assembly; the excuses do apply there.
- **Rules of thumb**
  - Performance work today is mostly architecture: batching network requests, avoiding chains of dependent network calls (latency chains), planning for scale, disk efficiency in the data centre, memory on mobile, battery.
  - Learn to *read* assembly / understand what the CPU does with your code; you do not need to *write* it.
  - Do a little work continuously to "preserve performance options", so you never need the multi-year rewrite.
- **Failure modes / gotchas**
  - Choosing language/framework/architecture purely for developer taste and discovering at scale that the whole stack must be replaced (Uber Python -> Go, Facebook HTML5 -> native, JS -> Rust).
  - Profilers themselves can be too slow to measure accurately (Uber Pyflame).
  - (note: the case list is selective advocacy; companies also do rewrites for reasons other than performance, and survivorship bias applies. Still, the direction of the evidence is sound. Twitter's later history after 2022 is not covered.)
- **Relevance to Sam**
  - Trameter, Tereka and Riselist are V1 products; the cheap move is to pick architectures that keep options open: batch supplier calls, avoid sequential dependent API chains, store data in columnar formats, choose a fast core (Polars/DuckDB, Rust/Go for hot services) before scale forces a rewrite.
  - For Tereka's Nigerian users on low-end Android and expensive data, bundle size, memory and battery are product features, not polish.
  - Measure engagement versus latency early to justify performance work with data, as Facebook did.

## Casey Muratori (with Marco Behler, The Marco Show / JetBrains) — Software Performance: Avoiding Slow Code, Myths & Sane Approaches (https://www.youtube.com/watch?v=apREl0KmTdQ)
**Core idea in one line.** Most of the win is not heroic optimisation but "not being ridiculously slow": know roughly what the hardware/network must do, estimate a peak, and hand the machine work it can do easily; that alone is often a 10–30x gain.

- **Mental models / first principles**
  - Goal: go from the 30 s solution to the 1.3 s one; the last stretch to 300 ms is specialist "fancy footwork" and usually unnecessary.
  - False dichotomy: it is not "slow Java vs hand-written assembly". Fast and slow code exist in every language; the difference is whether the author knows what the CPU (and NIC, routers, disk) will do with it. Read assembly to see what your code becomes; do not write it.
  - Modern CPUs are built to chew through mediocre code (out-of-order execution, big caches, branch predictors), so reasonable code runs extremely fast; instruction-ordering micro-tricks of the 1990s no longer matter.
  - Expected-peak thinking: an expert estimates the peak from component limits (disk/memory bandwidth, cores, network), expects to land within ~2x of it, and treats anything far worse as a bug.
  - "Excuse parade": when someone shows a faster version, people claim the gap must be due to some missing feature, even when that feature could not plausibly cost the difference.
- **Case study: Windows Terminal**
  - Casey's tiny ANSI-colour terminal game (300–400 lines) ran painfully slowly in the classic console and slower still in the new Windows Terminal. He filed a GitHub issue; maintainers eventually said rendering via DirectWrite was the bottleneck and a fix would take years / research-level effort.
  - His suggestion: it is a monospace character-cell display, so cache glyphs per cell and blit them. Martins Mozeiko (now at Epic) wrote a ~7,000 fps DirectX character-cell renderer within about a day; Casey built a basic terminal (refterm) around it in a weekend, handling stdout/stderr and escape codes.
  - Lesson: assertions that something is fundamentally slow should be checked against a back-of-envelope peak; caching repeated expensive work (glyph rasterisation) is often the whole fix. Also: debuggers like RAD Debugger and RemedyBG start instantly, so nothing forces an IDE to start slowly; plugin/PDB loading can be deferred.
- **Mechanisms: the 1 Billion Row Challenge (1BRC) breakdown** (1B lines of `station;temperature`, compute min/mean/max per station, print sorted; naive Java ~30 s, top entries ~1.3–1.5 s)
  - Three stages to estimate: (1) ingest (disk or OS page cache at memory bandwidth), (2) parse, (3) compute.
  - File format decides parallelism: newline-delimited records with no parser state mean each core can take an equal byte range, scan to the next newline and go (linear speed-up). JSON needs parser state (inside a string? bracket depth?), forcing speculative parsing. Chunked binary formats (IFF/PSD-style size+tag blocks) need sequential hops; LZ-compressed streams are inherently serial because each byte depends on prior output.
  - Aggregates matter: min/max/mean are running, order-independent (associative) updates, so each core keeps private partial results and you merge once at the end; no inter-core communication. (Float sums may differ in last bits by order; fine for human output.) A median would require keeping values and a harder merge.
  - Final sorted output: each core sorts its own keys; one thread does a cheap merge of already sorted lists.
  - Likely bottleneck once I/O is solved: per-row lookup of the station's accumulator, so a fast hash table sized to avoid collisions (only a few hundred known station names; could even pick a collision-free hash) dominates.
  - The more constraints the client guarantees (bounded key count, known names), the simpler and faster the design.
- **Decisions & trade-offs**
  - Serial dependency chains: the commonest real-world waste is doing in sequence what could overlap, e.g. a web page that fetches script A, runs it, which fetches script B, and so on. Issue independent fetches together; a 3 s page can become ~50 ms. CDNs and faster networks cannot fix a chain you created.
  - Waiting on another component: if the limit is physics (e.g. 30 ms fibre RTT), do not over-optimise below it. If it is an artificial limit (slow DB, slow service), investigate and push the owners; otherwise "we're waiting on them anyway" cascades on both sides and the whole system stays slow.
  - Containers/cloud: code that is fast on your machine is fast in a container; tuning per-hardware is the last-mile tier (ffmpeg-level). Use CPU performance counters and peak estimates to check you are getting the CPU you pay for.
  - Build vs buy (rewriting a DB in-house, as JetBrains did for YouTrack): the question is not whether you can write it, but whether you have people who want to maintain it for 10+ years as it grows (cloud, multi-machine). Do not rewrite as a side quest by someone who would rather be elsewhere.
- **Rules of thumb**
  - Before optimising, do a pen-and-paper peak: drive/memory bandwidth, core count, network RTT; then measure the gap.
  - Look first for things done in order that need not be; overlap them.
  - Prefer formats that allow splitting (line-delimited, fixed-size records, columnar files with row groups) when data must be processed in parallel.
  - Prefer associative/commutative aggregations; partition, compute locally, merge once.
  - Management matters: two-week feature quotas with no time for performance train developers to ship slow software.
- **Failure modes / gotchas**
  - Declaring a component "the bottleneck" without a peak estimate (Windows Terminal).
  - Profiling-free "it's I/O bound anyway" reasoning.
  - Python: Casey's offhand view is that it is still mostly interpreted and hard to JIT. (note: as of late 2026 CPython 3.13/3.14 has an experimental JIT and free-threaded builds, and PyPy exists, but plain CPython remains slow for pure-Python loops; the practical answer is to push hot loops into vectorised/native engines such as NumPy, Polars, DuckDB, or Rust extensions.)
  - Opinion segments (AI coding quality, AI training-data ethics, Windows -> Linux, deleting Python) are personal views, not engineering claims; his view of AI-generated code quality reflects 2024–2025 tools.
- **Relevance to Sam**
  - GeoNames/OSM jobs are 1BRC-shaped: use splittable inputs (TSV with newline records, or Parquet row groups), give each core a byte range/row group, keep per-core dict/hash accumulators, merge at the end; avoid shared state. Polars/DuckDB already do exactly this.
  - Entity matching: per-key lookup cost dominates, so block keys well and use fast hash maps instead of repeated DataFrame filtering.
  - Trameter pages and APIs: hunt serial dependency chains (frontend fetch waterfalls, sequential supplier calls); overlap them. Treat "the supplier is slow" as something to measure and work around with caching/prefetching, not an excuse.
  - Make a habit of writing the expected peak next to each benchmark in the learning plan.
