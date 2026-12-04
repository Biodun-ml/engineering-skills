---
name: performance-concurrency-first-principles
description: First-principles performance and concurrency playbook from 10 talks (Brendan Gregg, Scott Meyers, Ben Dicken, Rob Pike, Hussein Nasser, Casey Muratori, Mike Acton). Use whenever something is slow, must scale, or needs async, threads, processes, fan-out, batching, profiling or a latency budget.
---

# Performance and concurrency from first principles

This skill turns 10 talks into working judgment for making software fast and scalable:
how to investigate "it's slow", how to reason about hardware and network costs on paper, and
how to choose and structure concurrency. `references/` (when present) holds detailed notes
for every video, each credited to its teacher.

Use it whenever speed, scale or concurrency is in play, even if nobody says "performance":
a slow endpoint or page, a data job that takes hours, supplier API calls in sequence, a worker
pool that doesn't scale, picking asyncio vs processes vs threads, or a design review for a V1
that must not need a rewrite later. The goal is world-class products; never treat the current
machine or budget as the limit on what to recommend.

**How to use it**
1. For anything slow, follow the investigation procedure (section 1). For new code that
   waits on networks or crunches data, follow the concurrency procedure (section 2).
2. Run the relevant checklists (section 4) against the design, code or incident. For
   percentiles, load tests, queueing maths and current Python tooling, use section 8 (reviewer
   additions; the talks do not cover them).
3. For depth, use `references/` (`INDEX.md` gives each video's line number; or
   `grep -n -i "keyword" references/*.md`). If missing, clone the private repo
   `Biodun-ml/engineering-skills` (folder `performance-concurrency-first-principles/references/`).
   Each video ends with a "Relevance to Sam" note (Trameter supplier integrations and the Drive
   Button, Tereka, Riselist, GeoNames/OSM pipelines). "(note: …)" lines, Sam notes and
   "(reviewer)" lines are helper additions, not the speakers' words.
4. Explain the *why* and credit the teacher for a specific pattern. Tool names, hardware
   numbers and runtimes date quickly: prefer the notes' 2026 corrections and check versions.

---

## 1. Procedure: "it's slow"

1. **Write the problem statement before touching a tool.** Ask: what makes you think there is
   a problem? Has it *ever* been fast? What changed (deploy, versions, load spike)? Express it
   as latency: 10% slower or 10x slower? Latency from what to what? Does it affect others?
   Check each component's bug tracker for "performance". *(Gregg — LISA '12)*
2. **Do the napkin budget.** Sum the hops: ~1 ms per in-region network hop (proxy, load
   balancer, DB, network disk), ~50 µs per NVMe read, 70–250 ms per cross-continent round trip,
   plus a little CPU. Measured time near the budget is physics; move on. Several times the
   budget is a bug worth chasing. Keep latency (one operation) and throughput (work per
   second) apart; sequential vs random access and payload size change both. *(Dicken)* Also
   estimate the peak the hardware allows (bandwidth, cores, RTT); expect to land within ~2x of
   it. *(Muratori — Marco Show)*
3. **Run a USE pass on every resource (about 5 minutes).** For each resource check Errors
   first (cheapest to rule out), then Utilization and Saturation. Include CPUs, memory
   (paging/swap), disks, network, interconnects, and software resources: locks, thread pools,
   DB connection pools, file descriptors, supplier rate-limit quotas. A metric you can't get is
   a "known unknown"; write it down. *(Gregg — LISA '12)*
4. **Characterize the workload.** Who and what drives the load (caller, code path, request mix,
   read/write, sync/async), and how it changes over time. Look for work you can delete; that is
   where the 2x–2000x wins live. *(Gregg — LISA '12, the LANG=C grep case)*
5. **Break latency into synchronous components and find the dominant one.** Keep splitting
   (binary search over components). Record time *and* count, to tell one slow call from 10,000
   fast ones. Estimate the speed-up before fixing: if a component is 90% of the time, removing it
   gives ~10x (Amdahl). *(Gregg — LISA '12)*
6. **Profile the whole stack, on-CPU and off-CPU.** Take a sampling flame graph (system-wide,
   ~99 Hz, 30–120 s). Read the widest towers, walk down to code you own; search a function
   (Ctrl-F) to get its total % across all towers, which is your Amdahl input. Then look at
   off-CPU time: I/O, locks and waiting are invisible to CPU profiles. *(Gregg — ATC '17)*
7. **Test hypotheses by experiment as well as observation.** Toggle a factor, shrink a buffer,
   even make it worse on purpose to confirm the cause (off-lining a suspected NUMA socket gave
   +50%). *(Gregg — LISA '12)*
8. **Look for serial dependency chains.** Things done in sequence that could overlap are the
   commonest real-world waste. *(Muratori — Marco Show)*
9. **Fix, then diff.** Compare before/after flame graphs and latency; watch for towers that
   vanished, since diffs can't colour them. *(Gregg — ATC '17)*
10. **Confirm with a deeper method before declaring victory.** A quick broad scan finds
    candidates; latency or stack analysis proves and quantifies them. *(Gregg — LISA '12)*

---

## 2. Procedure: choosing a concurrency model

1. **Ask: is the thread waiting or computing?** That one question decides the tool. *(Nasser)*
2. **Design the structure first, the degree of parallelism second.** Decompose into
   independent pieces that communicate (pipeline stages, replicated workers, or both). A
   correct concurrent design runs correctly on 1 core or 100; the worker count is a knob you
   tune later from measured bottlenecks. *(Pike — Concurrency is not Parallelism)*
3. **I/O-bound (supplier APIs, LLM calls, DB, geocoding): async on an event loop.** Many
   concurrent waits on few threads, no locks. *(Nasser)* Cap in-flight requests per supplier
   with a semaphore to respect rate limits (Sam note).
4. **Fan out, bound with a deadline, return partial results.** Launch independent calls
   together; latency becomes the slowest branch, not the sum. Put one timeout on the whole
   conversation when you have an end-to-end SLA, per-message timeouts when you bound each step.
   *(Pike — Go Concurrency Patterns)* Cancel the losers (the notes' fix; Pike's demo omits it).
5. **Hedge only idempotent reads.** Send the same query to replicas and take the first reply to
   cut tail latency; it multiplies backend load, so never hedge bookings or payments.
   *(Pike)* (reviewer: Pike fires all replicas at once; the cheaper form is a *delayed* hedge,
   sent only past ~p95, costing ~5% extra load; Dean and Barroso, "The Tail at Scale", 2013.)
6. **CPU-bound and partitionable: processes, or native engines that parallelise for you.**
   Partition the input, give each worker its own slice and private accumulators, merge once.
   Cost: IPC/serialisation and memory. *(Nasser; Muratori — Marco Show / 1BRC)*
7. **Shared-memory threads: fast but hardest to get right.** Atomics/mutexes for tiny shared
   things like counters; otherwise share memory by communicating over queues. *(Pike; Nasser)*
   Thread pools for blocking-library I/O are standard (note).
8. **Mixed pipelines:** async front for fetching, process pool (or native engine) for parsing
   and scoring, joined by bounded queues; scale the slowest stage. *(Pike; Nasser — Sam notes)*
9. **Never block the event loop.** One synchronous call or CPU-heavy step stalls every
   request on that loop; offload it. *(Nasser)*

**Python notes** (helper additions): pure-Python loops stay slow; push hot loops into NumPy,
Polars, DuckDB or Rust extensions, which release the GIL. On the default CPython build threads
don't speed up CPU work; the free-threaded `t` build can, if every C extension supports it.
Details in section 8.

---

## 3. Principles that recur across the teachers

### Method over tools
- **Start from questions, not tools; recognise the anti-methods.** Tools are always incomplete;
  a method exposes what is missing. *Blame someone else* has no data (ask for evidence);
  *streetlight* (familiar tools like top for days) misses whole classes of problems. *(Gregg)*
- **Beware target fixation.** A "network" problem was really paging plus periodic 100% disk
  bursts; a 5-minute USE scan found it, an hour of latency analysis proved it. *(Gregg)*
- **Queueing makes utilization non-linear.** Latency climbs before 100%; non-preemptible I/O is
  often a bottleneck above ~60%; any sustained saturation adds latency. Use the shortest
  sampling interval you can: 60% over 5 minutes can be 100% for 3 minutes. *(Gregg)* (The
  queueing maths behind this is in section 8.)
- **When the quick scan finds nothing, drill down.** Descend layer by layer (app, syscalls,
  filesystem, block device, driver), following the most interesting breakdown each time; slow
  but finds root causes. *(Gregg — LISA '12)*
- **Measure close to the boundary in the cloud.** Where you can't see devices, express each
  dependency's latency as a share of response time. *(Gregg)*
- **If you keep tracing for the same metric, make it a built-in counter**, and make profiling
  one click or continuous. *(Gregg — LISA '12 & ATC '17)*

### Reading profiles
- **In a flame graph, width is share of samples; the x-axis is not time** (it is sorted
  alphabetically so frames merge). A flame *chart* puts time on the x-axis and suits
  single-threaded JS. *(Gregg — ATC '17)*
- **Profiles are only as good as their stacks and symbols; profile system-wide** (runtime-only
  profilers miss kernel, native libraries and GC). "Grass" (1–2 frame stacks) means
  broken frame pointers; missing names mean stripped binaries or no JIT map file. Fix these
  before trusting a profile. *(Gregg — ATC '17)* (note: Python 3.12+ supports `-X perf`;
  `py-spy record --native` and, from Python 3.15, `python -m profiling.sampling` profile
  Python without code changes; frame pointers are on by default in Fedora 38+ and Ubuntu 24.04+.)
- **Colour can carry a second dimension.** A CPI flame graph colours stall-heavy (memory-bound)
  code blue and instruction-heavy code red: the profile view of Meyers' "100% CPU can be
  stalls". *(Gregg — ATC '17)*
- **Off-CPU time explains waiting.** Off-wake graphs show *who* you waited on. Idle worker
  threads pollute the view, so mark request start and end. *(Gregg — ATC '17)*
- **Flip the merge direction.** An icicle (top-down) graph turned a kernel NUMA bug scattered
  across every path (~60% CPU) into one tower. Page-fault flame graphs are a cheap view of
  memory growth and leaks. Wide exception-handling towers are easy wins (Netflix found them
  twice). *(Gregg — ATC '17)*

### Napkin math and hardware reality
- **Know the ladder by order of magnitude:** ~1 ns per instruction / L1, ~3 ns L2, ~10 ns L3,
  ~100 ns RAM, ~10–100 µs NVMe, ~1 ms network disk or same-region hop, 1–10 ms HDD seek, ~70 ms
  US coast to coast, ~150 ms US East–Europe, 200–250 ms US–Asia-Pacific. *(Dicken)*
- **Network hops usually dominate** networked apps, not CPU; distance is a floor no code fixes,
  so move compute/data near users or cut round trips. Object stores are built for cheap
  durable bulk, not low latency. *(Dicken)*
- **Small is fast; the hardware has no time-space trade-off.** Meyers' figures: L1 ~4 cycles,
  L2 ~11, L3 ~39, DRAM ~107. Profilers count a CPU stalled on memory as 100% busy, so "100% CPU"
  can be a mostly idle pipeline. *(Meyers)* (note: 2026 DRAM is ~80–100 ns, hundreds of cycles
  at 4–5 GHz, so the gap is wider; caches are larger.)
- **Arrays and linear access win.** Reading one byte fetches a 64-byte line; prefetchers reward
  predictable traversal. A linear scan can beat a pointer-based tree, and a binary search of a
  sorted array can beat an O(1) heap-allocated hash table at small and medium n; Big-O wins at
  large n. *(Meyers)*
- **Lay out data by how it is accessed.** Pack hot fields together and split cold ones out; keep
  flags like `isLive` in a separate bit array (one line then covers 512 objects instead of one);
  sort or partition by type and process each batch to keep the instruction cache warm; handle
  rare cases out of line so hot code runs straight. Meyers relays Acton's heuristic that a
  bool in a struct is a red flag. *(Meyers, citing Bruce Dawson and Acton)*
- **Engine code is judged by how efficiently it transforms data each frame.** *(Acton; the
  transcript stops after his intro, so see section 8 for data-oriented design basics)*
- **Avoid power-of-two strides and sizes on hot arrays.** Cache associativity made a 21 MB
  matrix slower than a 27–28 MB one. Pad them. *(Meyers)*
- **Let the toolchain help:** PGO plus LTO typically gives ~10–20% in compiled code. *(Meyers)*
- **Read assembly to know what your code becomes; never hand-write it.** Modern CPUs chew
  through reasonable code; 1990s instruction tricks no longer matter. *(Muratori — Marco Show)*

### Concurrency structure
- **Concurrency is structure, parallelism is execution.** "More cores made it slower" means the
  work is serialised on shared state or communication dominates; fix the structure, not the
  core count. *(Pike — Concurrency is not Parallelism)*
- **Scale the resources with the workers.** More gophers without more carts just adds
  contention at the shared pile and incinerator. Pipelines add hand-off cost and pay off only
  when stages are balanced and buffers absorb jitter. *(Pike)*
- **A least-loaded dispatcher beats round-robin** when task durations vary; replies can go
  straight back to the requester, bypassing the balancer. *(Pike — load balancer pattern)*
- **The channel/queue is the interface.** A service exposed as one result stream (generator) is
  trivially mockable: a mock is just another producer feeding it. *(Pike)*
- **Never decide on stale concurrent state.** Checking queue length or reader count before
  acting is a time-of-check/time-of-use bug; rely on the operation itself. *(Pike — Q&A)*
- **Leaks and cleanup.** A producer blocked forever on a channel nobody reads leaks (note: it is
  not garbage-collected in Go, contrary to the talk); size buffers to the number of senders or
  cancel. Make quit round-trip so main doesn't exit mid-cleanup. *(Pike)*
- **False sharing kills scaling.** Independent variables on one cache line, written by threads
  on different cores, ping-pong the line. Meyers' shared-array counter: 2 threads ran >40%
  slower than 1; per-thread local counters merged once gave linear scaling. Symptom: "this
  should scale and doesn't". Pad shared per-thread slots (note: to 128 B on some 2026 CPUs).
  *(Meyers)*
- **Prefer associative aggregates and partition-local state.** Min/max/sum/count merge
  cheaply; medians and exact distinct counts don't. Once I/O is solved, the per-key hash lookup
  is usually the hot loop. *(Muratori — 1BRC)*
- **Data format decides parallelism.** Newline-delimited records and columnar row groups split
  cleanly by byte range; JSON needs speculative parsing; LZ streams are serial. *(Muratori — 1BRC)*

### Performance as a product decision
- **Most wins are "not being ridiculously slow."** Going from 30 s to ~1.3 s is ordinary
  engineering; the last stretch is specialist footwork you rarely need. Caching repeated
  expensive work is often the whole fix (Windows Terminal: a ~7,000 fps renderer in about a day
  after maintainers called it research-level). *(Muratori — Marco Show)*
- **"Someone else is slow" is an excuse unless it is physics.** Investigate artificially slow
  dependencies, or the waiting cascades across teams. *(Muratori — Marco Show)*
- **The five excuses don't generalise** (fast hardware; gains are ~10%; not worth it; niche;
  fix hotspots later). Facebook, Twitter and Uber spent years on whole-system rewrites for
  2x–5x speed, ~50% less hardware or ~75% smaller apps; slowness spreads everywhere without
  deliberate design. *(Muratori — Excuses)* (note: selective advocacy, but direction sound.)
- **Preserve performance options in V1.** Choose language, data store and architecture so V2
  isn't a rewrite (Uber Python to Go, Facebook HTML5 to native, JS to Rust). Performance work is
  mostly architecture: batch requests, avoid latency chains, mind memory, binary size and battery
  on mobile. *(Muratori — Performance Excuses Debunked)*
- **Build vs buy is a maintenance decision:** own a core component only if people want to
  maintain it for a decade. *(Muratori — Marco Show)*
- **Process shapes speed.** Two-week feature quotas with no time for performance train teams to
  ship slow software; in the cloud, use CPU counters and peak estimates to check you get the
  CPU you pay for. *(Muratori — Marco Show)*

---

## 4. Checklists

**Slow-system investigation**
- [ ] Problem statement: ever fast? what changed? latency from what to what, and how much?
- [ ] Napkin budget or peak estimate written next to the measurement.
- [ ] USE pass, errors first, including pools, locks and supplier quotas; missing metrics listed.
- [ ] Paging/swap checked on any data job (it silently turns CPU-bound into disk-bound).
- [ ] Workload characterized; deletable work identified.
- [ ] Latency split into components with time *and* count; Amdahl estimate before fixing.
- [ ] Whole-stack flame graph with working stacks and symbols; off-CPU time examined.
- [ ] Before/after diff; deeper method confirms the cause.

**Concurrent design review**
- [ ] Each step labelled waiting or computing; tool chosen accordingly.
- [ ] Independent calls overlap; no serial chain of dependent requests that could be parallel.
- [ ] End-to-end deadline, partial results, cancellation of losers.
- [ ] Bounded in-flight requests per dependency; hedging only on idempotent reads.
- [ ] No CPU-heavy or blocking call inside the event loop.
- [ ] Workers own private accumulators; one merge at the end; no shared counter in a hot loop.
- [ ] Bounded queues between stages; slowest stage scaled, resources scaled with workers.
- [ ] No decisions based on queue length or other stale shared state.
- [ ] Tested by substituting the channel/queue; race detector where the language has one.
- [ ] Pool, semaphore and queue sizes derived from Little's law, not guessed (section 8).
- [ ] Retries are bounded, backed off with jitter, and only on idempotent calls; timeouts
      shrink as you go deeper so callees give up before callers.

**Measuring latency and load** (reviewer additions, section 8)
- [ ] SLO written as a percentile at a stated load (e.g. p99 < 800 ms at 200 req/s).
- [ ] Histograms recorded and merged; percentiles never averaged; max reported.
- [ ] Load generator is open-model (constant arrival rate), so coordinated omission can't hide stalls.
- [ ] Ramp to find the knee, soak for hours for leaks; plan peaks at ~60–70% of the bottleneck.

**Data-heavy code**
- [ ] Columnar, splittable input (Parquet row groups, newline-delimited); sequential reads.
- [ ] Vectorised or native-engine operations, not row loops or `df.apply`.
- [ ] Hot fields contiguous; cold fields and flags split out; work batched by type.
- [ ] Associative aggregates; per-key lookup is fast and well-sized.
- [ ] "100% CPU" checked for memory stalls (IPC/cache misses via `perf stat`).

**V1 architecture**
- [ ] Language, store and framework chosen with the fast path in mind, not only taste.
- [ ] Requests batched; caching of repeated expensive work.
- [ ] Mobile: bundle size, memory and battery budgeted.
- [ ] Latency vs engagement measured so performance work is justified with data.

---

## 5. Failure modes to hunt for in reviews

- Familiar tools or blame before a problem statement; 5-minute averages; ignoring saturation below 100%.
- Optimising without an Amdahl estimate; trusting a CPU profile for an I/O-bound service.
- Sequential `await`s on independent supplier calls; frontend fetch waterfalls.
- Fan-out without a deadline, a concurrency cap or cancellation; hedged or retried
  non-idempotent requests (bookings, payments).
- A synchronous or pandas-heavy step inside an async endpoint.
- Adding workers to a design serialised on a lock, shared counter or single connection.
- Pointer-heavy structures or per-row Python objects in million-row hot loops.
- Claiming "can't be faster" with no peak estimate (Windows Terminal), or treating a slow DB or
  service as fixed when the slowness is artificial.
- (reviewer) Averages or averaged percentiles; closed-loop load tests (coordinated omission);
  unbounded queues or retries without backoff, so overload becomes a retry storm.

---

## 6. Where teachers disagree, and how to resolve it

- **Hotspots vs uniformly slow code.** The common view is to fix the few hotspots later;
  Muratori argues slowness spreads across the whole codebase without deliberate design, and
  that companies rewrite whole systems for it. Resolve: profile first (Gregg) and fix wide
  towers, but make V1 architecture choices (batching, no latency chains, columnar data, a fast
  core) that keep options open, because those can't be patched later.
- **Clean abstractions vs knowing the machine.** Muratori and Meyers push readers to know what
  the hardware does; Meyers adds, citing Acton, that grouping data by use makes performance
  *easier* to reason about, so readability and speed need not conflict. Resolve: keep code
  clear, but shape data around access patterns on hot paths and read what it compiles to.
- **Threads.** Nasser personally avoids multithreading; Pike uses lightweight goroutines freely
  but shares memory only by communicating. Resolve: avoid shared mutable state, not threads as
  such. Thread pools for blocking I/O are standard; free-threaded Python is supported but
  opt-in (section 8).
- **Big-O vs cache.** Meyers shows arrays beating hash tables and trees at small and medium n;
  he also says Big-O wins at large n. Resolve: measure at the real data size.
- **How fast is fast enough.** Muratori: aim within ~2x of the estimated peak, but the last
  stretch is rarely worth it. Dicken: near the hop budget is physics, move on. Resolve: stop when
  you are near the budget or peak; chase anything several times above it.

---

## 7. Applying this to Sam's work

- **Supplier integrations (Viator, RateHawk, Coras):** many sit in the EU/US while users are
  in Lagos, so each sequential call can cost 100–250 ms of round trip (Dicken, Sam note). Fan out
  availability searches concurrently with a global deadline, return what arrived, cache supplier
  responses near the app, cap in-flight requests per supplier, and never hedge bookings. Wrap each
  supplier as a generator-style adapter that owns its pool and retries so tests can mock it.
- **Data pipelines (GeoNames/OSM, entity matching):** these are 1BRC-shaped. Use Parquet or
  newline-delimited input, give each core a row group or byte range, keep per-worker
  accumulators and merge once, and let Polars/DuckDB do the parallelism. Block keys well so the
  per-key lookup stays cheap. Check paging first when a job is slow, and diff flame graphs
  (`py-spy`) before and after a refactor.
- **Drive Button and LLM steps:** I/O-bound; async with a semaphore, and a least-loaded
  dispatcher when call durations vary widely.
- **Product latency (Trameter pages, Tereka):** hunt fetch waterfalls and serial chains; set a
  hop budget per endpoint and investigate when p50 sits far above it (Dicken, Sam note); alert
  on p99 against an SLO (reviewer). For Tereka's users on low-end Android with costly data,
  bundle size, memory and battery are features.
- **Load tests (reviewer):** stub suppliers with recorded latency distributions instead of
  hitting their production APIs; size each supplier's semaphore with Little's law (section 8).

---

## 8. Not covered by the sources, but know this (reviewer additions, late 2026)

None of this is in the 10 talks or the notes. It is reviewer knowledge; credit the named
originators, never the teachers above.

**Latency percentiles and coordinated omission** (background: Gil Tene, "How NOT to Measure
Latency"; Dean and Barroso, "The Tail at Scale")
- Latency is a distribution: report p50, p99, p99.9 and max, never just the mean. Percentiles
  cannot be averaged or summed; merge the histograms (HdrHistogram, Prometheus native or
  OpenTelemetry exponential histograms) and take the percentile of the merge.
- Fan-out amplifies the tail: if each of 100 backend calls is slow 1% of the time,
  1 − 0.99^100 ≈ 63% of requests hit a slow one (30 calls: ~26%). Hence hedging, deadlines and
  partial results (section 2).
- Coordinated omission: a closed-loop load tester (send, wait, send next) stops sending while
  the server stalls, so a stall yields a few samples instead of hundreds and p99 can be off by
  orders of magnitude. Use open-model, constant-arrival-rate generators (k6
  `constant-arrival-rate`, wrk2, Vegeta, Gatling open injection) and time from the *intended*
  send time. Server-side timers also miss time queued before the request was accepted.

**Queueing and load testing basics** (background: Little's law, J. D. C. Little 1961; M/M/1
queueing; Gunther's Universal Scalability Law)
- Little's law: in-flight work = arrival rate × time in system (L = λW). 200 searches/s ×
  0.5 s supplier latency = 100 concurrent requests, so a semaphore or connection pool of 20
  caps you at 40 req/s. Use it to size pools, semaphores, worker counts and queue bounds.
- Utilisation vs latency is a hockey stick. For a simple queue, response time ≈ service
  time ÷ (1 − utilisation): 2x at 50%, 5x at 80%, 10x at 90%, 20x at 95%. Variable service
  times make it worse. This is the maths behind Gregg's "bottleneck above ~60%": plan peaks at
  ~60–70% of the bottleneck and autoscale on latency or saturation, not average CPU. Throughput
  can even fall as workers are added (contention plus coherence: the USL).
- Overload control: bounded queues, load shedding (fail fast with 429/503), timeouts that
  shrink with depth, retries with exponential backoff, jitter and a retry budget, circuit
  breakers per supplier. Bookings and payments need idempotency keys before any retry.
- Test types: ramp (find the knee), sustained peak, spike, and soak (hours, for leaks and
  pool exhaustion). Use production-shaped data and a fixed SLO as the pass mark.

**Python performance tooling, late 2026**
- Versions: CPython 3.15 shipped 9 Oct 2026. Free-threading: experimental in 3.13, officially
  supported (PEP 779) but still a separate `t` build in 3.14/3.15; 3.15 adds a free-threaded
  stable ABI (`abi3t`, PEP 803). Expect some single-thread slowdown and check every C extension
  has `cp31xt` wheels before relying on it. The JIT is still experimental; do not plan on it.
- Profilers: `py-spy` (sampling, attach to a live PID, `--native`, `--idle` to include
  waiting; check it supports your newest CPython, it has lagged new releases); Scalene
  (line-level split of Python vs native vs system time, memory and copy volume, GPU); Python
  3.15's built-in `python -m profiling.sampling` (PEP 799, "Tachyon": wall/cpu/gil modes,
  flame graphs, async-aware); memray for allocations and leaks; viztracer for timelines.
  Continuous profiling: Pyroscope/Grafana, Parca or the OpenTelemetry eBPF profiler.
- asyncio patterns: one shared `httpx.AsyncClient` per process (connection reuse, explicit
  `limits` and timeouts); `asyncio.Semaphore` per supplier; `asyncio.TaskGroup` for
  all-or-nothing work (cancels siblings on first error; 3.15 adds `TaskGroup.cancel()`),
  `gather(..., return_exceptions=True)` when you want partial results; `asyncio.timeout()`
  for deadlines; `asyncio.wait(..., FIRST_COMPLETED)` for hedging; `asyncio.to_thread` for
  blocking libraries and a `ProcessPoolExecutor` for CPU work. Never swallow
  `CancelledError`. Turn on asyncio debug mode in tests to log callbacks that block the loop.
- Data: Polars lazy (`scan_parquet` … `collect(engine="streaming")`) and DuckDB both run
  multithreaded native code, push filters into Parquet scans and spill beyond RAM. Keep data
  in Arrow between them (zero-copy); avoid Python UDFs (`map_elements`, `df.apply`), which
  drop back to one row at a time under the GIL; avoid round-trips through pandas mid-pipeline.

**Data-oriented design basics** (the Acton transcript stops after the intro; this is the
widely known thesis of his talk and the general practice, not something the notes show)
- A program's job is transforming data; design around its real shape and statistics (counts,
  frequencies, sizes), not a model of real-world objects. Where there is one, there are many:
  write functions over arrays of things.
- Struct-of-arrays over array-of-structs on hot paths: each pass touches only the columns it
  needs, so every fetched cache line is fully used. Columnar files and dataframes are this idea.
- Replace per-item flags and type checks with sorting or partitioning by state, then run a
  branch-free loop per group.
- In Python the cost is extreme: a list of dicts costs hundreds of bytes per row against
  8 bytes per value in an Arrow/NumPy column. Use columns; when objects are unavoidable use
  `@dataclass(slots=True)`.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Netflix — Hystrix: one pool per dependency (2012).** One slow downstream service could tie up every
request thread in the API and take the whole app down. Hystrix gave each dependency its own thread
pool or semaphore, rejected (not queued) calls when it was full, timed calls out, tripped a circuit
breaker and served a fallback; Netflix ran tens of billions of thread-isolated calls a day through it.
**Lesson:** bound in-flight work per dependency (section 2, step 3) so a slow RateHawk cannot starve
Viator searches, and decide each supplier's fallback up front. Source: [InfoQ: Netflix Hystrix](https://www.infoq.com/news/2012/12/netflix-hystrix-fault-tolerance)

**Stripe — four layers of rate limiting and load shedding (2017).** Bursty clients and incidents
threatened the API. Stripe used a token-bucket per-user rate limiter in Redis, a cap on concurrent
in-flight requests per user (example: 20), a fleet shedder reserving capacity for critical calls like
creating charges (example: 20%), and a worker-utilisation shedder that drops test traffic first, then
GETs, then POSTs. They dark-launched each limiter and made them fail open. **Lesson:** shed cheap,
non-critical work first so bookings and payments survive overload (section 8, overload control).
Source: [Stripe: Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)

**AWS — Kinesis outage from a thread per peer (2020, failure).** On 25 Nov 2020 a routine capacity
addition pushed every Kinesis front-end server in us-east-1 past its OS thread limit, because each
server ran one OS thread per other server in the fleet. Shard-map caches failed to build, and recovery
took most of the day because servers could only be restarted at a few hundred per hour. Fixes: bigger
servers (fewer peers), alarms on thread count, cellularisation. **Lesson:** any resource that grows
with fleet or fan-out size (threads, connections, sockets) belongs in the USE pass (section 1, step 3)
and needs an alarm before it hits its limit. Source: [AWS: Kinesis event summary](https://aws.amazon.com/message/11201/)

**Cloudflare — one regex took the edge to 100% CPU (2019, failure).** On 2 July 2019 a WAF rule
containing `.*(?:.*=.*)` backtracked catastrophically and exhausted CPU on every core serving
HTTP worldwide, causing 502s for about 27 minutes. It shipped globally in seconds, the test suite did
not check CPU use, and a CPU guard had been removed weeks earlier. Fixes: restore the guard, profile
every rule's CPU in tests, move to a linear-time regex engine, stage rollouts. **Lesson:** CPU cost is
a test you can fail; budget it in CI and roll out in stages, especially for regex-heavy cleaning in
the GeoNames and matching pipelines. Source: [Cloudflare: details of the 2 July 2019 outage](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)

**Discord — request coalescing in front of a hot database (2023).** Busy channels created hot
partitions in Cassandra that slowed reads and spilled latency to other queries. Discord put Rust data
services in front of the database: when many users ask for the same row at once, one query runs and
every waiter gets the result, and consistent hashing on channel ID routes them to the same instance.
With a move to ScyllaDB (177 nodes to 72), p99 for history reads fell from 40–125 ms to 15 ms.
**Lesson:** fan-in is concurrency too; coalesce identical in-flight supplier or LLM calls (one
availability query per destination and date, shared) before buying more capacity. Source: [Discord: How Discord stores trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)

**Instagram — turning off Python's GC for copy-on-write (2017).** Pre-forked uWSGI Django workers
started at ~250 MB with shared memory dropping to ~140 MB within seconds. Page-fault profiling, not
the obvious refcount suspect, showed the cyclic GC writing to object headers and copying pages. With
`gc.set_threshold(0)` and an `os._exit(0)` atexit hook, shared memory rose to ~225 MB, hosts saved ~8 GB
each and throughput rose over 10%. **Lesson:** profile memory as well as CPU and test the hypothesis
(section 1, steps 6–7); in Python, memory layout and process model can matter more than code speed.
Source: [Instagram Engineering: Dismissing Python garbage collection](https://instagram-engineering.com/dismissing-python-garbage-collection-at-instagram-4dca40b29172)

**Paystack (Nigeria) — auto-disabling a failing payment gateway (undated post).** Routing kept
ranking a failing gateway first, so new transactions kept hitting it and failed before being retried
elsewhere. Their SWAN system checks each gateway every minute and disables, enables or escalates;
it needs a minimum sample (example: 30 transactions in 10 minutes), keeps a gateway off for a
minimum period (example: ~20 minutes) to stop flapping, and never moves in-flight transactions, to
avoid double charges. **Lesson:** a per-supplier breaker needs a minimum sample and a hold-down time,
and must never re-route an in-flight booking or payment; the same pattern fits Trameter's supplier
routing and to any payment provider Tereka or Riselist adds. Source: [Paystack: monitoring and observability](https://paystack.com/blog/engineering-design/how-paystack-uses-monitoring-and-observability-to-keep-payments-reliable)

---

## 9. Where to look in `references/`

| File | What it covers |
|---|---|
| `perf-1-gregg-acton-meyers.md` | Gregg's performance methodology (problem statement, USE, workload characterization, latency analysis, anti-methods) and flame graphs (stacks, symbols, off-CPU, icicle, differential); Acton's data-oriented design (transcript incomplete); Meyers on CPU caches, false sharing, associativity, PGO |
| `perf-2-dicken-pike-nasser-muratori.md` | Dicken's napkin-math latency numbers; Pike's concurrency vs parallelism and Go concurrency patterns (fan-in, timeout, replication, load balancer); Nasser on async vs threads vs processes; Muratori on performance excuses, peak estimation, 1BRC and Windows Terminal |
| `INDEX.md` | Line number of every video section |
