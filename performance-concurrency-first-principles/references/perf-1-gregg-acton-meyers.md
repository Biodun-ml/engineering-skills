# perf-1 — cross-cutting principles

1. **Start from questions, not tools.** First ask: what changed, has it ever been fast, and how big is the problem expressed as latency? Then run a systematic scan before deep-diving. The anti-methods are blaming another team and reaching for familiar tools (the "streetlight"). (Gregg, LISA '12)
2. **USE method: check Utilization, Saturation and Errors for every resource**, including interconnects and software resources (locks, thread pools, connection pools, API quotas). Check errors first because they are cheapest to rule out. A missing metric becomes a "known unknown" you can fix. (Gregg, LISA '12)
3. **Queueing makes utilization non-linear.** Latency climbs well before 100%. Non-preemptible I/O often bottlenecks at ~60%, and any sustained saturation adds latency. Use short sampling intervals, since a 5-minute average hides bursts. (Gregg, LISA '12)
4. **The biggest wins come from removing unnecessary work** (workload characterization), e.g. LANG=C made grep about 2000x faster. Find out who and what drives the load before tuning anything. (Gregg, LISA '12)
5. **Latency analysis: break an operation into synchronous components, find the dominant one, and estimate the speed-up before fixing (Amdahl).** Record both time and count, to tell one slow call apart from many fast ones. (Gregg, LISA '12)
6. **Beware target fixation.** A 5-minute broad check found paging and disk saturation behind a "network" problem. Confirm and quantify with a deeper method afterwards. (Gregg, LISA '12)
7. **Experiments complement observation.** Toggle a factor (off-line a socket, shrink a buffer, even make performance worse on purpose) to test a hypothesis quickly. (Gregg, LISA '12)
8. **Profile the whole stack with sampling, not just your runtime.** In a flame graph, width means share of samples. The x-axis is not time. Look at the widest towers, then walk down to code you own. (Gregg, ATC '17)
9. **Profiles are only as good as their stacks and symbols.** Keep frame pointers, install symbol packages, and emit perf map files for JITs. Otherwise you get "grass" or mislabeled frames. (Gregg, ATC '17)
10. **Measure off-CPU time as well as on-CPU time.** Blocked time (I/O, locks, waiting on other threads) is invisible to CPU profiles. Off-wake and chain analysis shows *who* you were waiting on. Idle threads waiting for work pollute this view, so mark request boundaries. (Gregg, LISA '12 & ATC '17)
11. **Flip the merge direction and diff profiles.** Icicle (top-down) views expose kernel work scattered across many callers (a NUMA-rebalance bug burned ~60% CPU). Differential flame graphs per deploy catch regressions, but watch for towers that disappear entirely. (Gregg, ATC '17)
12. **Small is fast: there is no time-space trade-off in hardware.** L1 is ~4 cycles and DRAM 100+, so "100% CPU" can mostly be memory stalls. (Meyers)
13. **Arrays and linear access win.** Cache lines (64 B) plus prefetchers reward contiguous, predictable traversal. A sorted array or linear scan often beats pointer-based trees and hash tables at small and medium n. Big-O takes over at large n. (Meyers)
14. **False sharing kills scaling.** Independent hot variables on one cache line written by different cores cause coherence ping-pong. Use thread-local accumulators and merge once, or pad to a cache line (128 B on some 2026 CPUs). Symptom: it should scale and doesn't. (Meyers)
15. **Data-oriented design: lay out data by how it is accessed.** Split hot from cold fields, keep flags in separate bitsets or arrays, batch by type to keep the instruction cache warm, and keep branches out of hot paths. (Meyers; Acton, transcript incomplete)
16. **Avoid power-of-two strides and sizes on hot arrays.** Cache associativity can make a larger array faster than a smaller one. (Meyers)
17. **Let the toolchain help.** PGO plus LTO/WPO often gives 10–20% for free in compiled code. In Python stacks, the equivalent lever is moving hot loops into vectorized or columnar engines. (Meyers)
18. **Make profiling cheap and routine.** One-click or continuous flame graphs, per-deploy diffs, and USE dashboards in the monitoring product. (Gregg, ATC '17 & LISA '12)

## Brendan Gregg (Joyent) — LISA '12: Performance Analysis Methodology (https://www.youtube.com/watch?v=abLan0aXJkw)
**Core idea: performance work should follow a methodology that asks the right questions in the right order (problem statement -> USE -> deeper latency/stack analysis), not whichever tool is familiar.**

- **Mental models / first principles**
  - Tools and metrics are always incomplete; vendors never ship every useful counter. A methodology starts from the *questions* (and the resources that exist), so it exposes missing metrics, turning "unknown unknowns" into "known unknowns".
  - Dynamic tracing (DTrace then; today eBPF/bpftrace on Linux) can instrument almost anything, so the bottleneck shifts from "can I measure it?" to "what should I ask?". Methodologies supply the questions.
  - The biggest wins (2x, 20x, 2000x) usually come from **eliminating unnecessary work**, not from tuning knobs.
  - Fast root-causing also saves people: once the problem is located and quantified, the other teams on the incident call can stop, and management gets numbers to justify a fix.

- **Opening case (target fixation)**
  - Customer: database queries sometimes take seconds; traceroute showed packet drops, so they blamed the network. First- and second-line support checked network and CPU and found them fine.
  - Gregg ran the USE method first (5 minutes): CPU fine, network fine, but **memory exhausted and the system paging** (anonymous page-ins), and disks hitting **periodic 100% utilization bursts**. Everyone had missed this because they fixated on the network.
  - He then confirmed it with latency analysis (about an hour): microstate accounting showed threads blocked ~100 ms on anonymous page-ins, and tracing showed ~1000 ms fsync calls inside application context. Lesson: a quick broad scan first, then a deep method to prove and quantify.

- **Anti-methods (recognise and avoid)**
  - *Blame someone else*: pick a component you don't own, guess it's at fault, hand it off. You can spot it because there is no data. Counter it by asking for the evidence (screenshots, metrics).
  - *Streetlight*: run whatever tools are familiar (ping, top for days). Slow, chases false positives, and misses whole classes of problems the tools can't see.

- **Methods, in suggested order**
  1. *Problem statement* (no tools; ask these first): What makes you think there's a problem? Has it **ever** performed well? What changed recently (including load spikes, e.g. being on the front page of HN)? Can you express it as **latency** (10% slower or 10x slower)? Does it affect others? What's the environment, i.e. versions? Search each component's bug tracker for "performance"; old firmware/kernels miss known fixes. A bare figure like "1000 disk IOPS" tells you nothing without a baseline, I/O size and read/write mix.
  2. *USE method*: for **every resource**, check **Utilization, Saturation, Errors**. Check errors first because they are easy to interpret and quick to rule out.
     - Utilization means time busy (I/O resources) or space used (capacity resources like memory). Saturation means queued extra work (run-queue length, scheduler latency, paging/swapping, TCP retransmits/drops). Errors means anything that failed.
     - List resources from a server functional diagram: CPUs, memory, NICs, storage devices, controllers, and the **interconnects** (memory bus, CPU interconnect, I/O bus). Also software resources: mutexes (utilization = % of time held; saturation = spins/waiters), thread pools, file descriptors.
     - Interpretation: 100% utilization means queueing and fast-growing latency. On non-preemptible I/O devices, **>60% utilization is often already a bottleneck** (queueing theory). Any sustained non-zero saturation adds latency.
     - Watch averaging intervals: 60% over 5 minutes can mean 100% for 3 minutes, then idle. Use the shortest interval you can (he uses sub-second offset heat maps).
     - Case: a benchmark lost 10% throughput for an hour because the OS had predictively off-lined 1 of 16 CPUs after correctable ECC errors. A USE check on CPU errors would have caught it at once.
     - Case: a CPU interconnect (HyperTransport) link at saturation limited a storage system; upgrading HT1 to HT3 gave +25–75%. He only found it by reading CPU performance counters for interconnect throughput.
     - Pros: complete, fast, not limited to your current tools. Con: it only finds resource bottlenecks and errors.
  3. *Workload characterization*: measure the input, not the resulting performance. Who (PID, user, IP), why (code path), what (IOPS, throughput, read/write, sync/async), and how it changes over time. Case: grep took 8 minutes on a small log file after an upgrade. LANG=en_US.UTF-8 forced UTF-8 handling; setting LANG=C made it **~2000x faster**. Don't assume you know who is driving the disks; often it's a forgotten cron job.
  4. *Drill-down analysis*: start at the top level and descend layer by layer (app -> syscalls -> VFS -> FS -> block -> driver), each time following the most interesting breakdown. It finds root causes but takes time.
  5. *Latency analysis*: measure the operation's latency, split it into synchronous components, and keep splitting (a binary search over components) until the origin is clear. Then **estimate the speed-up**: if FS I/O is 90% of query time, removing it gives ~10x (use Amdahl's law when work runs in parallel). Also log *count* alongside total time: it tells "one slow I/O" apart from "10,000 fast I/Os per query". A trick is to correlate outliers across layers (a 1512 ms disk I/O and a 1590 ms app wait are probably the same event). Async disk outliers may never reach the app, so don't panic over them. It can solve almost anything, but it is slow. Related to Cary Millsap's Method R.
  6. *Scientific method*: question, hypothesis, prediction, test (observational **or** experimental). Strong engineers use both. Experimental tests can be faster: they suspected NUMA effects and simply off-lined the second socket, and performance improved 50%. You can also *make performance worse on purpose* (shrinking record size step by step) to confirm a hypothesis. Example: about 95% of slow query time was outside the filesystem, which ruled out the "noisy neighbour disk" theory.
  7. *Ad hoc checklist*: fast, consistent, usable by non-experts. But it only covers what's listed, goes stale, and people follow it without understanding.
  8. *Stack profile method*: sample stacks both **on-CPU and off-CPU** (time blocked), collapse them, and read them bottom-up as flame graphs. The x-axis is population, not time. It finds a wide range of issues quickly but doesn't show dependencies (what you were blocked *on*).

- **Rules of thumb**
  - Ask problem-statement questions first, then USE, then latency/stack analysis.
  - Always ask "latency from what to what?" because the word is ambiguous.
  - In the cloud, where you can't see backend devices, measure latency as close to the boundary as you can and express it as a share of response time; ask the provider for USE metrics through an API.
  - If you keep needing tracing to get a metric, ask the developers to build it into the product as a counter.

- **Relevance to Sam**
  - For any slow Trameter endpoint or pipeline: write the problem statement (p50/p99 before vs after, what changed), run a USE pass on the box (CPU, RAM/swap, disk, network) and on the software resources (DB connection pool, thread/async pools, rate-limit quotas from suppliers such as Viator and RateHawk). Then break request latency into components: supplier API wait, DB, serialization, CPU.
  - On data jobs that handle millions of rows, check swap/paging first. Paging silently turns a CPU-bound job into a disk-bound one.
  - Characterize the workload before optimizing; the biggest win is usually work you can delete.
  - (note: DTrace examples are Solaris-era; on Linux in 2026 use perf, eBPF/bpftrace and BCC tools, plus py-spy for Python. "Methodologies" was later a book, *Systems Performance*, 2nd ed. 2020.)

## Brendan Gregg (Netflix) — USENIX ATC '17: Visualizing Performance with Flame Graphs (https://www.youtube.com/watch?v=D53T1Ejig1Q)
**Core idea: sample stack traces across the whole stack (user, runtime and kernel), merge them into a flame graph, and the widest towers show you in seconds where time goes. Most of the real engineering is getting correct stacks and symbols.**

- **Mental models / first principles**
  - At Netflix, CPU utilization is the metric they scale the cloud on, so cutting 1–5% of CPU is a major cost win. Code changes ship several times a week, so a profile has to be understood in **under 5 minutes**. A 13,000-line `perf report` tree is unreadable; humans compare bar widths far better than walls of numbers.
  - A flame graph is an adjacency diagram of a *collection* of stacks. The y-axis is stack depth (parent below child). The x-axis is **sample population sorted alphabetically, not time**; that sort is what lets identical frames merge into wide boxes. Width is proportional to the share of samples. The top edge is what was actually running on the CPU. Colour is random warm hues (or a chosen dimension).
  - A **flame chart** (Chrome DevTools) puts *time* on the x-axis. That works for single-threaded V8 JavaScript but turns into noise for multi-threaded servers unless you draw one per thread.
  - Use a **system-wide** profiler (Linux `perf`). Runtime-level profilers (e.g. JVMTI-based Java ones) can't see the kernel, native libraries or GC threads, and those blind spots hide real costs.

- **Mechanisms**
  - Sample by timer, typically `perf record -F 99 -a -g -- sleep 30` (99 Hz on all CPUs, with call graphs, for 30 s). Overhead is low and accuracy coarse, but thousands of samples over 30–120 s are enough. 99 Hz rather than 100 avoids lockstep with periodic activity.
  - Pipeline: `perf script` -> `stackcollapse-perf.pl` (one line per stack, frames joined by `;`, followed by a count) -> `flamegraph.pl` -> interactive SVG. Collapsers exist for DTrace, Instruments, ETW and others. Linux 4.9+ BPF can aggregate stacks **in the kernel** and emit the folded format directly, which skips writing perf.data files of tens to hundreds of MB and the costly post-processing.
  - Interactive features: hover for percentages, click to zoom, Ctrl-F search, which reports the **total % matched** for a function scattered across many towers. That total is exactly the input you need for an Amdahl-style speed-up estimate.
  - Mixed-mode colouring: green = JIT (Java), aqua = inlined, red = user-level native, orange = kernel, yellow = C++.
  - **Broken stacks**: compilers reuse the frame-pointer register (RBP) as a general-purpose register (`-fomit-frame-pointer`) for ~1% gain, so frame-pointer stack walking fails. You see "grass": stacks one or two frames deep. Fixes:
    - (a) compile with `-fno-omit-frame-pointer`;
    - (b) DWARF unwinding (works, but not every profiler supports it, and debuginfo is large, ~1 GB for the kernel);
    - (c) runtime-specific walkers (rich, but blind to the kernel);
    - (d) Intel LBR (often blocked inside cloud hypervisors, and depth-limited).
    - For Java: `-XX:+PreserveFramePointer` (Gregg prototyped it; shipped in JDK 8u60).
  - **Symbols**: stripped binaries need debug-symbol packages. JIT runtimes need `/tmp/perf-<pid>.map`, written by tools like perf-map-agent. If you build a runtime, emit this file. Gotcha: the JIT moves code during a 60 s profile, so a single map snapshot mis-labels some frames. Options: diff before/after snapshots and flag the frames that moved, or use timestamped JIT logs.
  - **Inlining** hides frames: in Java about two of every three frames are inlined (up to 9 levels by default). Use perf-map-agent's unfoldall or relax inlining. Deep Groovy/Java stacks overflowed perf's 127-frame limit; this became tunable in Linux 4.8. Truncated stacks show up as detached thin towers.
  - Containers: perf on the host can't find symbol and map files inside containers (fixes were in progress in 2017).

- **Variants (any event that can produce a stack)**
  - Page-fault flame graphs: a cheap, low-frequency view of **RSS growth and memory leaks**. Tracing malloc/free is far more expensive.
  - Others: disk I/O (trace at block insert, which still happens in the app's synchronous context; asynchronous write-back shows kernel flusher threads instead), TCP send/connect, cache misses (via PMC sampling), and the **CPI flame graph**, where colour shows cycles per instruction (red = instruction-heavy, blue = stall-heavy/memory-bound).
  - **Icicle graphs** merge top-down. Case: at Netflix a kernel **NUMA rebalancing** bug consumed ~60% of CPU. In a normal flame graph it was scattered ("rain") across every app path; merged top-down it became one tower.
  - **Off-CPU flame graphs**: trace context switches and the time spent blocked, to show *why* threads wait. Limitation: much of it reads "blocked on a pipe/mutex/select". **Off-wake graphs** (enabled by BPF) attach the waker's stack, e.g. gzip waiting on tar's write. Real root causes can need about 7 wakeup hops, hence "chain graphs" (in development in 2017).
  - Unsolved problem: idle threads waiting for new work dominate off-CPU graphs. With 2 of 50 Java threads on-CPU, the wait time swamps the signal. No OS has a thread state for "idle, waiting for work". Workarounds: regex out known wait functions, or have the app mark request start and end.
  - **Differential flame graphs**: red/blue for increase/decrease. Gotcha: towers that vanished in the new version can't be painted blue. Bezemer's flamegraphdiff shows A->B, B->A and the diff side by side. Netflix wanted automatic per-deploy diffs in CI and canary runs.

- **Exception-handling case**: twice at Netflix, flame graphs showed towers of CPU time spent in exception handling that should not have been there. They were obvious at a glance and easy wins.

- **Rules of thumb**
  - Look for the widest tower or plateau. If the top frame is uninteresting (a spinlock), walk down the stack until you reach a function you can change.
  - Use flame graphs to learn an unfamiliar codebase: they show only the code paths that actually ran, weighted by cost.
  - Fix frame pointers and symbols *before* trusting any profile.
  - Make profiling a one-click button for engineers (Netflix Vector).

- **Relevance to Sam**
  - For Python pipelines: `py-spy record --native` (or `perf` with Python 3.12+'s `-X perf` / `PYTHONPERFSUPPORT=1`, which writes perf map files) produces flame graphs of pandas/polars jobs without code changes.
  - For I/O-bound async API integrations, the CPU profile looks thin. The time is off-CPU (waiting on supplier APIs), so measure wait time with tracing or spans as well.
  - Run differential flame graphs before and after a refactor of the GeoNames/matching pipeline.
  - (note: as of 2026, frame pointers are re-enabled by default in Fedora 38+ and Ubuntu 24.04+ packages, and continuous profilers such as Parca, Pyroscope/Grafana and the OpenTelemetry eBPF profiler give always-on flame graphs. Netflix Vector was retired. Off-CPU and off-wake analysis is standard in BCC: `offcputime`, `offwaketime`.)

## Mike Acton (Insomniac Games) — CppCon 2014: Data-Oriented Design and C++ (https://www.youtube.com/watch?v=rX0ItVEVjHc)
**TRANSCRIPT INCOMPLETE: the stored transcript is only 3,021 characters. It covers the introduction by Alex Rosenberg (Sony) and Acton's first minute describing his team, then stops. The substance of the talk was NOT in the source.**

- **What the transcript does contain**
  - Insomniac reliably ships about two console games a year with hundreds of people involved.
  - Acton's engine team owns the most performance-critical runtime systems, the ones that transform the most data: rendering, animation and gestures, streaming, cinematics, VFX/post-FX, navigation, localization. They also build hundreds of internal content tools (level, lighting, material, animation state-machine, visual scripting).
  - Implicit framing: engine code is judged by how efficiently it transforms large volumes of data every frame.

- **Background on the talk's known thesis (NOT from this transcript, so verify before relying on it; flagged for the skill author)**
  - The purpose of all programs is to transform data from one form to another. Hardware is the platform, and different problems call for different solutions.
  - Where there is one, there are many: design for the common case of processing arrays of things, not single objects.
  - Memory latency dominates: an L2 miss costs on the order of a couple of hundred cycles, so cache-line utilisation matters more than instruction count.
  - Group data by how it is accessed (struct-of-arrays, hot/cold splitting).
  - Avoid per-object virtual dispatch and booleans that cause branchy, cache-hostile loops. Sort or partition by state instead of testing a flag per item.
  - Pay attention to padding and unused bytes in each cache line you fetch.
  - Reason from the actual data and its statistics (counts, frequencies), not from a model of the "world".

- **Relevance to Sam**
  - Same lesson as columnar engines: Polars, DuckDB and Arrow are data-oriented design applied to analytics.
  - For multi-million-row GeoNames/OSM matching:
    - keep columns contiguous;
    - filter and sort first, then process in batches;
    - avoid row-wise Python objects and `df.apply`.

- **Action needed**: re-scrape this transcript. The full talk is ~1h30m; a complete transcript should be roughly 70–90k characters.

## Scott Meyers — code::dive 2014: CPU Caches and Why You Care (https://www.youtube.com/watch?v=WDIkqP4JbkE)
**Core idea: the hardware has no time-space trade-off. Small means fast, and the memory hierarchy (cache lines, prefetching, coherence, associativity) decides real performance whatever language you use.**

- **Two opening puzzles**
  - *Traversal order*: row-major vs column-major traversal of the same matrix does identical work with almost identical code. Yet column-major is much slower and non-linear, on both GCC and MSVC, so the cause is not the compiler.
  - *Scalability* (from Herb Sutter's article): count the odd elements of a matrix with P threads, each incrementing `result[p]` in a shared array. On a 24-hardware-thread box: 2 threads ran >40% *slower* than 1; ~16 threads gave just +10%; ~20 threads gave +40%; more threads made it slower again. Fix: each thread counts in a **local variable** and writes `result[p]` once at the end. That gives **perfect linear scaling**, even though it "does more work" on paper.

- **Mechanisms**
  - Cache types: data cache (D$), instruction cache (I$), and the TLB (caches virtual-to-physical page translations). Improve D$ and I$ use and TLB use usually improves too.
  - Example hierarchy (Intel Core i7-900, ~2011):
    - L1: 32 KB D + 32 KB I per core;
    - L2: 256 KB per core;
    - L3: 8 MB shared by 4 cores / 8 hardware threads, also shared with the OS and every other process. L3 is inclusive, so the sizes don't add up.
    - For a 100 MB program image: ~8% fits in L3, ~0.25% in L2, ~0.03% in L1.
  - Latency: **L1 ~4 cycles, L2 ~11, L3 ~39, DRAM ~107**, so DRAM is about 27x L1. In practice your "memory" is your cache.
  - **Profilers count a CPU stalled on memory as 100% busy**, so "100% CPU" can be a mostly idle pipeline (cross-ref: Gregg's CPI flame graphs and stall-cycle counters).
  - **Cache lines** are 64 bytes on Intel/AMD (16 int32 or 8 int64). Reading one byte fetches the whole line; writing one byte eventually writes the whole line back. Row-major order consumes each line fully; column-major wastes nearly all of each line and misses on every access.
  - **Hardware prefetchers** detect linear forward/backward access and even regular strides (per thread) and fetch line n+1 ahead. So linear, predictable access is the best case for both data and instructions; straight-line, branch-free code suits the I$ prefetcher.
  - Consequences:
    - a **linear array scan can beat a binary search of a pointer-based tree**;
    - a **binary search of a sorted array can beat an O(1) heap-allocated hash table**, because pointer chasing costs ~107 cycles per miss.
    - Big-O still wins for large n (hence hash tables at Google/Facebook scale), but small working sets follow cache rules.
  - **Cache coherence**: the hardware presents one value per address and invalidates other cores' copies on a write. If you avoid data races (mutexes or atomics), you never see incoherence, but coherence traffic costs time. Undefined behaviour for data races exists precisely because the hardware result is unpredictable.
  - **False sharing**: independent variables on the **same cache line**, accessed by threads on **different cores**, **frequently**, with **at least one writer**. Each write invalidates the line everywhere (and across sockets it is worse). Correct results, ruined scalability. It also depends on the data: more odd numbers means more writes and worse scaling, so it can appear "randomly". Any storage can suffer: globals and statics the linker packs together, adjacent heap allocations, even stack or thread-local variables once you hand out pointers to them. Compilers won't save you. The symptom to learn: **"this should scale and doesn't"**. Microsoft's Parallel Extensions team said most of their beta performance problems were false sharing.
  - **Instruction cache**: Windows CE routing had more I$ misses than Linux. After a cache-local rewrite: 12 -> 35 Mbit/s wired and 6 -> 25 Mbit/s wireless, ending ~20% faster than Linux. Polymorphic containers with mixed types (A, B, C, A, ...) thrash the I$, because each virtual `process()` body evicts the others. Fix: **sort or partition objects by type** and process each batch.
  - **Branches and inlining**: handle rare cases up front with out-of-line calls, then fall through to straight-line hot code. Inlining removes branches and enables optimizations, but duplicates code and shrinks the effective I$.
  - **PGO** (profile-guided optimization: instrument, run representative workloads, recompile; it lays out hot branches and speculatively devirtualizes hot calls) typically gives ~10–20%. Combine with **WPO/LTO**.
  - **Associativity**: a line can only go into one of N slots (4/8-way), chosen by its address. Strides at powers of two (e.g. **512**) map many lines to the same set and collapse effective cache size. Meyers' column-major data had a 21 MB matrix *slower* than a 27–28 MB one. Igor Ostrovsky's chart shows step 512 is bad at nearly all sizes. Avoid power-of-two strides and leading dimensions on hot arrays; pad them.

- **Data-oriented design** (cross-ref Acton)
  - Bruce Dawson (Xbox): an `isLive` bool inside a ≥64-byte object means you load a whole line to test one bit. Xbox tools reported the % of each cache line used before eviction; 2–5% use pointed straight at this.
  - Fix: keep a separate bit array of live flags, so one line covers 512 objects.
  - Acton's heuristic: a bool in a struct is a red flag.

- **Rules of thumb**
  1. Prefer arrays and linear traversal; "the array beats your fancy data structure" (said by an algo-trading CTO) is true often enough to be the default.
  2. Use every byte of each cache line: pack hot fields together and split cold ones out.
  3. Give each thread its own accumulators and merge at the end; pad or align shared per-thread slots to 64 bytes (`alignas(64)`, `std::hardware_destructive_interference_size`).
  4. Fit the hot working set in cache, for both code and data.
  5. Batch processing by type or kind.
  6. Avoid power-of-two strides.
  7. Measure before pinning anything in cache. Hot data stays cached naturally, and pinning can shrink the cache available to other data.

- **Q&A**
  - Readability vs speed: following Acton, grouping data by how it is used makes performance *easier* to reason about.
  - Databases are caches all the way down; caching in general is latency hiding.
  - Hardware details vary (line size could become 128 B), but the principles hold, and the CPU–memory gap keeps widening.

- **Relevance to Sam**
  - Columnar formats (Parquet, Arrow, Polars, DuckDB) are this talk applied to analytics. Prefer vectorized column operations to row loops or `apply`.
  - Sort or partition before joins.
  - In multiprocessing jobs, aggregate locally per worker and reduce once; never share a counter (e.g. `multiprocessing.Value`) in a hot loop.
  - In Rust/C extensions, pad per-thread counters.
  - Treat "100% CPU" with suspicion; check cache misses or IPC with `perf stat`.
  - (note: 2026 hardware has larger caches, e.g. 1–2 MB L2 per core, 32–96 MB+ L3, AMD 3D V-Cache. Apple M-series has 128-byte lines; Intel adjacent-line prefetch effectively pairs 64 B lines, so pad to 128 B for false sharing. DRAM latency is ~80–100 ns, which is hundreds of cycles at 4–5 GHz, so the gap is wider than his numbers show. Drepper's paper is still the reference.)

