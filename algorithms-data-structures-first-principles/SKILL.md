---
name: algorithms-data-structures-first-principles
description: Algorithms and data structures playbook from 19 videos (MIT 6.006 Ku & Demaine, William Fiset, Nic Barker, Gaurav Sen, Ben Dicken, ByteByteGo). Use whenever choosing a structure, fixing slow code, deduping, autocomplete, nearest-X, routing, top-k, caching, sharding or counting at scale.
---

# Algorithms and data structures from first principles

Working judgment from 19 videos for choosing algorithms and data structures in real products,
not interview puzzles. Use it whenever speed or correctness depends on how data is stored and
searched: slow pipelines, dedup, search-as-you-type, "near me", routing, top-N ranking, job
queues, caches, shards, rate limits, unique counts, or choosing a database engine or index.

**How to use it**
1. Specify the problem, then follow the analysis procedure (section 1) before writing code.
2. Pick the structure from section 3, then the library in section 4; section 9 covers topics the
   videos miss (BFS/A*, rate limiters, ANN, R-trees, external sort). Hand-roll only to learn.
3. If a `references/` folder sits next to this file, use it for depth. `references/INDEX.md`
   lists every video with its line number, or run `grep -n -i "keyword" references/*.md`.
   Each section ends with a "Relevance to Sam" or "For Sam" note: Sam builds Trameter (travel
   discovery and booking, the Drive Button that injects bookable trips into travel blogs, place
   data from GeoNames/OSM/suppliers, GTFS transit), Tereka (a mobile-first money planner) and
   Riselist (a TikTok creator agency). Use those parts only in that context. Lines marked
   "(note: …)" and those Sam notes are helper additions, not the teacher's words. If
   `references/` is missing, the full notes live in the user's private GitHub repo
   `Biodun-ml/engineering-skills` (folder `algorithms-data-structures-first-principles/references/`);
   clone it when you need depth.
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Design for the product's real scale and latency needs. Never shrink the design to fit one
   developer's laptop; choose the engine that serves users well and run heavy jobs where they fit.

---

## 1. Procedure: analysing a problem or a slow system algorithmically

1. **Write the problem as a predicate.** What makes an output correct for an input? Note when
   several outputs are acceptable ("any duplicate pair", "any shortest route"). That check is
   your test oracle. *(Jason Ku — MIT 6.006 L1)*
2. **Measure input size honestly.** Size is what it takes to describe the input: n² for a
   matrix, V+E for a graph, stops plus connections for a transit network, rows times key length
   for string work. *(Ku)*
3. **List the operations and how often each runs.** Insert, delete, lookup by key, lookup by
   position, min/max, range, prefix, nearest, merge groups. Interface first, structure second;
   the same interface can be swapped between implementations later. *(Erik Demaine — MIT L2)*
4. **Name the expensive operation.** Is it comparisons, memory allocation and copying, cache
   misses, disk page fetches, network calls or key remapping? Count that, not wall-clock time
   on one machine. *(Ku; Spanning Tree — B-trees; Nic Barker; ByteByteGo)*
5. **Reduce to a known problem before inventing one.** Store in a known structure, sort, or
   search a graph; most "new" graph problems are shortest path, connectivity, MST, flow, SCCs or
   TSP in disguise. Only then design your own recursion (divide and conquer, DP).
   *(Ku; William Fiset — graph overview)*
6. **Write the algorithm in plain steps plus its complexity before coding,** with domain rules
   in the design (a city and its airport are different entities). Analyse the design; test the
   implementation. This matters more, not less, when AI writes the code.
   *(Abdul Bari — Intro; note on AI coding)*
7. **Check preconditions of any reused algorithm.** Dijkstra needs non-negative weights; union-find
   cannot split groups; plain Bloom filters cannot delete; heaps cannot find by identity.
   *(Fiset — Dijkstra, union-find; Gaurav Sen; Inside code)*
8. **State the invariant and prove it inductively:** "after the first k items, X holds", true at
   k=0, preserved by each step. *(Ku; Demaine — L15)*
9. **Implement with a library, then measure.** Confirm the hot path matches the analysis; look at
   constants and cache behaviour the RAM model hides. *(Bari; Demaine — note on pointer locality)*

Growth classes, best to worst: Θ(1), Θ(log n), Θ(n), Θ(n log n), Θ(n²), polynomial, exponential.
Treat log factors as nearly free and exponential as unusable beyond tiny n. *(Ku)*

---

## 2. Principles that recur across the teachers

### Cost models
- **Word RAM: O(1) read/write of a word at any address; touching n words costs Θ(n).** Library
  containers hide a lot of code; do not assume an operation is O(1) without knowing how it is
  built. *(Ku — MIT L1)*
- **When fetching a node dwarfs comparing keys, go wide and shallow.** That flips BST thinking
  into B-trees: node size = page size (4–16 KB), ~100–500 keys per node, 3–4 levels index
  hundreds of millions to billions of rows. *(Spanning Tree — B-trees)*
- **Cache locality decides real speed.** Arrays and open-addressing tables beat pointer-chasing
  structures (linked lists, chained tables, tries, skip lists) at scale. *(Demaine; Nic Barker;
  Algorithms Lab; Gaurav Sen)*
- **Amortised is not worst case.** A dynamic array's O(1) amortised append can still pause for
  Θ(n) on resize; keep that out of hard per-request latency budgets, or preallocate.
  *(Demaine — L2)*

### Arrays and hashing
- **Everything sits on arrays; dense integer ids unlock them.** Re-index GeoNames ids or UUIDs
  to 0..n−1, then dist[], prev[], parent[], size[] and heaps are flat arrays.
  *(Fiset — trees, union-find; Inside code)*
- **Grow geometrically, never additively.** Doubling gives total copy cost Θ(n); adding a
  constant gives quadratic total cost. Shrink at a quarter full, not half, to avoid thrashing.
  (note: CPython lists grow by ~1.125× plus a constant; same asymptotics.) *(Demaine — L2)*
- **Augment structures with maintained fields** (tail pointer, length, counts, size) to make
  chosen queries O(1), and update them on every code path. *(Demaine — L2)*
- **Collisions are guaranteed (pigeonhole); design for them.** Always compare the stored key;
  equal hash never means equal key. Size by load factor and resize before clustering bites
  (open addressing typically resizes around 0.5–0.9). Delete with tombstones, never blank slots.
  *(Nic Barker)*
- **Hash quality is the hidden dependency** of hash maps, Bloom filters, HLL and consistent
  hashing. Character sums and small mods collide in correlated ways; use xxHash, Murmur or
  SipHash. *(Barker; Sen; Victor Sanches Portella; ByteByteGo)* (note: seeded hashes such as
  SipHash defend public APIs against hash flooding; Murmur/xxHash are not DoS-resistant.)
- **Duplicate detection is the birthday problem.** List scan → Θ(n²); hash set → expected Θ(n);
  sort then compare neighbours → Θ(n log n), deterministic and streams well. *(Ku)*

### Order, priority and trees
- **Partial order is often enough.** A heap gives O(1) peek, O(log n) insert/extract, O(n) build
  via heapify. Top-k of a stream: a min-heap of size k, O(n log k) time, O(k) memory.
  *(Inside code — heaps)*
- **Write-optimised vs read-optimised storage.** B-trees pay at write time for one tidy index
  (fast point and range reads); LSM trees buffer writes in a sorted memtable, flush sorted
  chunks sequentially, and pay later in compaction and multi-chunk reads, eased by per-chunk
  Bloom filters. Match the engine to the workload. *(Spanning Tree; Ben Dicken — LSM)*
- **Keep what you need to reconstruct answers:** prev[] for routes, parent pointers for DP
  solutions, terminal flags in tries, tombstones for deletes. *(Fiset; Demaine — L16; Jacob Sorber)*

### Graphs
- **Choose the algorithm by graph properties.** Unweighted → BFS; non-negative weights →
  Dijkstra or A*; negative weights → Bellman-Ford (detects negative cycles); all-pairs on small
  dense graphs → Floyd-Warshall; incremental connectivity → union-find; TSP is NP-hard (Held-Karp
  exact to roughly 20 nodes, heuristics beyond). Sparse graphs → adjacency lists; never
  allocate n² for a sparse structure. *(Fiset — overview, trees)*
- **Greedy is correct only while its invariant holds.** Dijkstra's popped distance is final
  only because weights are non-negative; "discount" or "bonus" costs silently break it.
  *(Fiset — Dijkstra)*
- **Use structure for resilience:** bridges and articulation points are single points of
  failure; SCCs show regions you can enter but not leave; max-flow/min-cut finds capacity
  bottlenecks. *(Fiset — overview)*
- **Transitive grouping is union-find territory, and transitivity is dangerous.** Union by size
  plus path compression gives O(α(n)), effectively ≤ 4 per operation, but one bad edge merges
  two whole clusters. *(Fiset — union-find)*

### Dynamic programming
- **DP = recursion + memoization = local brute force.** Guess one small feature of the solution,
  try all its values, recurse, combine with max/min (optimise), or/and (feasibility) or sum
  (count). *(Demaine — L15)*
- **SRTBOT:** Subproblems defined in words, Relate, Topological order (prove acyclic), Base cases,
  Original problem, Time. Time ≤ #subproblems × non-recursive work each. *(Demaine — L15)*
- **Sequence subproblems:** prefixes or suffixes (n) first, substrings (n²) only when consuming
  from both ends, never subsequences (2ⁿ). Multiple inputs multiply the subproblem spaces.
  *(Demaine — L15–16)*
- **If the recurrence won't come out, constrain or expand the subproblem** ("starts with item i",
  "whose turn"), then brute-force over the constraint at the end. *(Demaine — L16: LIS, coin game)*
- **Many DPs are shortest/longest paths in a DAG,** and DAG shortest paths is a DP in O(V+E).
  Time-expanded transit networks are DAGs. *(Demaine — L15)*
- **Ship bottom-up loops** (no recursion-depth limit, keep only the last rows); memoized recursion
  is fine for prototypes. *(Demaine — L15)*

### Probabilistic and distributed structures
- **Sketches trade a little accuracy for huge memory savings.** Bloom filter: no false negatives,
  ~9.6 bits per item for 1% false positives, ~14.4 for 0.1%. HyperLogLog: ~2% error at about a
  billion distinct items in under 2 KB, mergeable by element-wise max. Verify positives when
  correctness matters. *(Gaurav Sen; Victor Sanches Portella)* (note: HLL standard error ≈ 1.04/√m
  for m registers; a Bloom filter sized optimally is ~50% bits set at its design n.)
- **Minimise movement when membership changes.** `hash % N` moves almost every key when N
  changes; a consistent-hash ring moves ~1/n, and 100–256 virtual nodes per server smooth load
  and spread a dead node's work. *(ByteByteGo)*
- **Spatial search = candidate cells, then exact filtering.** Query the cell plus its 8
  neighbours (boundary problem), compute true haversine distance, rank with a heap.
  *(DevMonk — geohash/quadtree, with corrections)*
- **Gate caches by frequency, not just recency:** admit on second sighting so one-hit wonders
  don't evict hot items. *(Gaurav Sen; note: Akamai saw ~75% one-hit objects; TinyLFU in Caffeine)*

---

## 3. Which structure when

| Need | Use | Why / watch out | Teacher |
|---|---|---|---|
| Positional access, appends, scans | Dynamic array / columnar arrays | O(1) get, amortised O(1) append, cache-friendly | Demaine L2 |
| Queue, BFS frontier, both ends | Deque (circular array) | `list.pop(0)` / `insert(0)` are Θ(n) | Demaine L2 |
| Lookup by exact key, exact dedup, joins | Hash map / set | Expected O(1); compare keys; seeded hash for user input | Barker; Ku |
| "What's next / best?" repeatedly; top-k | Binary heap (bounded size k) | O(log n); cannot search by identity | Inside code |
| Priority updates by item | Indexed priority queue | Heap + position map; O(log n) decrease-key | Fiset Dijkstra |
| Ordered data, ranges, ORDER BY, on disk | B+ tree (any database index) | Linked leaves make range scans cheap | Spanning Tree |
| Write-heavy append, events, logs | LSM engine / columnar parts | Cheap writes; read/space amp, compaction | Dicken |
| Ordered in-memory, concurrent, by score | Skip list (Redis ZSET) | Simple; pointer-heavy, probabilistic bounds | Algorithms Lab |
| Prefix, autocomplete, longest prefix | Trie / radix / FST; or sorted array + range scan | ~2 KB per 256-slot node; normalise input | Sorber |
| Grouping by transitive links | Union-find (size + path compression) | Can't split; one bad edge chain-merges | Fiset |
| Shortest path, non-negative weights | Dijkstra (lazy, binary heap); A* point-to-point | Negative weights break it | Fiset |
| Timetable transit routing | Time-expanded DAG DP / RAPTOR / CSA | Static Dijkstra ignores departure times | Demaine L15; Fiset (note) |
| Hierarchy (country → city → POI) | Rooted tree, parent_id + child adjacency | Check one root, no cycles, n−1 edges | Fiset trees |
| Optimal choices over a sequence | DP (SRTBOT), bottom-up | Keep parent pointers to return the solution | Demaine L15–16 |
| String similarity per candidate pair | LCS / edit-distance DP | O(\|a\|·\|b\|) per pair: only within blocks | Demaine L16 |
| "Definitely not seen?" pre-check | Bloom (cuckoo/xor if deletes or static) | Size up front; past ~50% bits set you exceed target FP; useless at 70–80% | Sen |
| Distinct counts at scale | HyperLogLog (library) | ~1–2% error; never for billing | Sanches Portella |
| Spread keys over changing servers | Consistent hashing + vnodes | Hot keys still land on one node | ByteByteGo |
| Nearest-X, within radius | Geohash/H3/S2 cell + neighbours, or R-tree/GiST | Cells select candidates; distance decides | DevMonk; Spanning Tree |

---

## 4. Use what already exists

Databases and libraries already implement these structures well. Pick them first.
- **Hash tables:** Python dict/set (open addressing, perturbed probing); DuckDB/Polars hash
  joins and GROUP BY with compact tables, far leaner than millions of Python tuples. *(Barker, notes)*
- **Heaps:** `heapq` (min-only: negate for max, add a tie-break counter), `heapq.nlargest`.
  *(Inside code)*
- **B+ trees:** every Postgres/SQLite/InnoDB index; composite indexes serve left-prefix lookups;
  `LIKE 'abc%'` with `text_pattern_ops` gives basic prefix search. R-tree/GiST in PostGIS is the
  same idea with bounding boxes. Prefer time-ordered keys (UUIDv7, ULID, bigserial) to avoid
  random page splits (note: Postgres 18 ships a native `uuidv7()`). For fuzzy or infix name
  search use `pg_trgm` GIN indexes, not B-trees. *(Spanning Tree, notes)*
- **LSM:** RocksDB, Cassandra, ScyllaDB, MyRocks; ClickHouse MergeTree is LSM-like (batch inserts;
  many tiny inserts are an anti-pattern). *(Dicken, notes)*
- **Skip lists:** Redis sorted sets for leaderboards and time-ordered job queues; RocksDB memtables.
  *(Algorithms Lab)*
- **Bloom filters:** per-SSTable in LSM stores; Parquet row-group bloom filters on id columns.
  *(Sen, notes)*
- **HyperLogLog:** DuckDB `approx_count_distinct`, BigQuery `APPROX_COUNT_DISTINCT`, Redis
  PFADD/PFCOUNT (16384 registers, 12 KB, ~0.81% error), ClickHouse `uniq`, `postgresql-hll`.
  Use HyperLogLog++-style library versions, never hand-rolled. *(Sanches Portella, notes)*
- **Tries/FSTs and search:** Lucene/Elasticsearch FST term dictionaries, completion suggesters,
  Typesense, Meilisearch. *(Sorber, notes)*
- **Routing:** OSRM, Valhalla, GraphHopper (contraction hierarchies, ALT, partitioning) for roads;
  RAPTOR/CSA for timetables (reviewer: OpenTripPlanner 2, R5 and MOTIS implement them over GTFS);
  OR-Tools for TSP-style trip ordering. *(Fiset, notes)*
- **Spatial:** H3 (Uber's hexagons, equidistant neighbours), S2, geohash columns on a B-tree,
  PostGIS GiST, DuckDB spatial. *(DevMonk, notes)*
- **Fuzzy string matching:** RapidFuzz rather than Python loops. *(helper note under Demaine L16)*
- **Graphs and ordered maps in Python** (reviewer addition): `networkx` is pure Python and slow past
  ~1M edges; use `rustworkx`, `igraph` or `scipy.sparse.csgraph` on CSR arrays. No built-in
  balanced tree: use `sortedcontainers` for mutable ordered sets, `bisect` on static sorted lists.

---

## 5. Worked mappings to Sam's products

**Dedup of millions of places (GeoNames, OSM, supplier feeds).** *(Ku; Barker; DevMonk;
Demaine L16; Fiset union-find; Dicken)*
1. Exact pass: normalise (case-fold, NFKC, strip accents) and hash on name + geohash/H3 cell +
   country; a hash join or GROUP BY is the O(n) backbone. Or sort and compare neighbours.
2. Blocking: candidate pairs only within the same cell **and its neighbours**, plus a name
   prefix or token key. This turns O(n²) into roughly O(n × average block size).
3. Score candidate pairs with edit-distance/Jaro-Winkler (RapidFuzz); keep the alignment for
   explainable review.
   (Reviewer: for production ER use the `entity-resolution-first-principles` skill / Splink.)
4. Cluster accepted edges with union-find on dense int ids. Guard against chain-merges: high
   precision thresholds, cap cluster size, flag clusters with large diameter, inspect bridge edges.
5. For incremental ingest, buffer sorted chunks and k-way merge with "latest version wins", the
   LSM pattern applied to a pipeline.

**Autocomplete (destinations, hotels, airports).** *(Sorber; Spanning Tree)* Trie or FST over
normalised names and alternate names, with precomputed top-k completions per node by
popularity so no keystroke walks a whole subtree. For a static vocabulary, a sorted array or
B-tree range scan (`>= 'ca' AND < 'cb'`) is compact and often enough. For typos and multi-word
queries, use a search engine's suggester. Keep the per-keystroke path free of resize pauses.

**Nearest-X (hotels near a landmark, nearest airport or ferry terminal).** *(DevMonk)* Pick a
cell size near the search radius (geohash 5 ≈ 4.9 km, 6 ≈ 1.2 × 0.6 km, 7 ≈ 150 m, 8 ≈ 38 m at
the equator), query cell + 8 neighbours, compute haversine on raw coordinates, rank with a
heap, and expand rings until the radius covers the best found. Travel time is not straight-line
distance: the index finds candidates, routing ranks them. For moving objects, recompute cell ids
in a hash map rather than restructuring a tree.

**Routes and transit graphs.** *(Fiset; Demaine L15)* Stops as nodes, legs as non-negative edges
(time, price or a blend); keep prev[] to render the itinerary; early exit for point-to-point;
A* with a great-circle heuristic (admissible with a speed upper bound). GTFS earliest arrival:
time-expanded DAG or RAPTOR/CSA. Cheapest vs fastest vs fewest transfers needs Pareto sets.
Multi-city ordering is TSP: heuristics (nearest-neighbour + 2-opt) or OR-Tools. Bridges and
articulation points flag fragile ferry links; SCCs expose one-way data errors. Location
hierarchies must be validated as trees.

**Ranking top-k (supplier results, trending, creator rankings).** *(Inside code; Algorithms Lab)*
Bounded heap for one-off top 20 of thousands; Redis ZSET when scores update continuously and you
need range-by-score reads. Merge sorted runs with a heap.

**Rate limiting, retries and scheduling (supplier APIs).** *(Inside code; Algorithms Lab)* A heap
or Redis ZSET keyed by next-run or retry-after time. Cache supplier responses in a hash map keyed
by a canonical request signature (sorted params), gate admission by frequency, and shard cache
nodes with consistent hashing. For the limiter itself see section 9 (token bucket / GCRA).

**Analytics and events (Drive Button impressions, searches, Riselist campaigns).** *(Dicken;
Sanches Portella)* Write-heavy append load suits LSM/columnar stores or batched inserts into
partitioned tables. Unique users per article, destination or campaign: per-day HLL sketches,
merged for any range; exact COUNT(DISTINCT) only for billed numbers.

**Tereka.** *(Fiset overview)* Money moving between cups is a directed graph; cycle detection
flags circular flows. Per-user data is small, so favour clarity over cleverness.

---

## 6. Checklists

**Before choosing a structure**
- [ ] Problem written as a predicate; acceptable outputs noted.
- [ ] Honest input size (rows, V+E, key length) and expected growth.
- [ ] Operation mix with frequencies; latency vs throughput requirement.
- [ ] Dominant cost named (CPU, allocation, cache misses, I/O, network, remaps).
- [ ] Reduced to a known problem; library or database feature identified.
- [ ] Plain-steps design with complexity written before code.

**Hashing, caching, sharding**
- [ ] Keys canonicalised; real key compared on lookup.
- [ ] Strong, seeded hash for user-controlled keys.
- [ ] Load factor and resize policy known; rehash latency acceptable.
- [ ] No `% N` sharding where N changes; vnodes in place; hot keys handled separately.

**Graphs and routing**
- [ ] Directed/undirected, weighted/unweighted, sparse/dense decided; ids densified.
- [ ] No negative weights before Dijkstra; stale-entry skip in lazy Dijkstra.
- [ ] prev[] stored; path reversed; unreachable (+inf) handled.
- [ ] Timetables use time-dependent methods, not static Dijkstra.
- [ ] Iterative traversal for deep graphs (Python recursion limit ~1000).

**DP**
- [ ] Subproblem stated in words; count is polynomial.
- [ ] Dependencies acyclic; boundary conditions inside the relation.
- [ ] Bottom-up for production; parent pointers to return the solution; rows dropped if only the
      score is needed (Hirschberg for linear-space alignment).

**Probabilistic and spatial**
- [ ] Bloom sized from n and p (m = −n·ln p/(ln 2)², k = (m/n)·ln 2); positives verified; fill
      ratio monitored (alarm above ~50%).
- [ ] HLL from a library; same precision and seed for merged sketches; labelled approximate.
- [ ] Spatial search includes neighbour cells and exact distance.

---

## 7. Failure modes to hunt for in reviews

- All-pairs comparison over millions of rows; fuzzy matching without blocking.
- `pd.concat` or DataFrame append inside a loop (additive growth, quadratic copying); collect
  chunks and concat once. *(Demaine)*
- `list.pop(0)` queues; searching a heap for an item; mutating a priority without re-sifting.
- Assuming a container operation is O(1) without knowing its implementation. *(Ku)*
- Overwriting on collision because keys weren't compared; blanking deleted open-addressing slots.
- Dijkstra with discount-style negative weights; static Dijkstra on timetables.
- Recursion without a visited/parent check on a "tree" that has a stray cycle.
- Union-find linking non-roots; recursive find blowing the stack; giant chain-merged clusters.
- Memoization missing on overlapping subproblems (exponential); cyclic subproblem dependencies.
- Bloom filter used for "username taken" without verification, or left to saturate.
- HLL counts shown as exact numbers in billing or contracts.
- Geohash search that skips neighbour cells, or "distance" computed from geohash strings.
- Random UUIDv4 primary keys on hot insert tables; LSM compaction falling behind ingest.
- Wide 256-slot trie nodes over Unicode, or unnormalised keys ("São Paulo" vs "Sao Paulo").
- Hand-rolling a structure a database or library already provides, tested and tuned.

---

## 8. Where teachers disagree, and how to resolve it

- **Tries vs hashing.** Sorber presents tries as the natural prefix structure; Gaurav Sen warns
  tries and suffix trees look good on paper but are slow in practice from pointer chasing.
  Resolve: hash set for exact membership; sorted array/B-tree range scan for static prefix
  lookups; compressed tries/FSTs or a search engine when prefix queries at scale are the product.
- **Open addressing vs chaining.** Nic Barker shows chaining fixes clustering, resize and delete
  pain, yet open addressing usually wins on lookup speed through cache locality. Resolve: use
  the language's built-in table (open addressing in modern runtimes) and keep load factor sane.
- **B-tree vs LSM.** Spanning Tree favours B-trees for reads and ranges; Ben Dicken shows LSM for
  write-heavy loads. Resolve by workload: read-mostly catalogs and bookings → B-tree; events and
  logs → LSM/columnar.
- **Balanced trees vs skip lists.** Algorithms Lab favours skip lists for simplicity and
  concurrency; Spanning Tree's cost model favours cache-friendly B-trees. Resolve: skip lists for
  mutable in-memory ordered sets (via Redis); B-trees or sorted arrays for large read-mostly data.
- **Lazy vs eager Dijkstra.** Fiset: lazy is fine for sparse graphs (road and transit); eager
  indexed PQ or a D-ary heap with D ≈ E/V for dense graphs. Fibonacci heaps rarely pay off.
- **Teaching vs production.** Several videos teach the textbook version (geohash quadrant search,
  classic B-tree, plain Dijkstra, consistent-hash ring). Follow the "(note: …)" corrections:
  neighbours plus exact distance, B+ trees, contraction hierarchies/RAPTOR, and alternatives like
  rendezvous or jump hashing and range partitioning.

---

## 9. Not covered by the sources, but know this (reviewer additions, late 2026)

Written by the reviewer, not the teachers. Do not credit these to any video.

- **BFS / DFS / A\*.** BFS (deque) = fewest hops: fewest transfers, degrees of separation; 0-1 BFS
  when weights are only 0/1; multi-source BFS for "distance to nearest X" on a grid. DFS (iterative
  stack in Python) for components, cycle detection (white/grey/black) and topological order; use
  Kahn's algorithm to order pipeline or dependency DAGs. A\*: f = g + h; h must never overestimate
  (admissible) for an optimal answer; h = 0 is Dijkstra. Haversine ÷ max speed is admissible for
  travel time. Bidirectional and ALT landmarks are the next wins before contraction hierarchies.
- **Balanced BSTs (red-black, AVL).** O(log n) worst case for ordered insert/delete/floor/ceiling/
  range. In Python use `sortedcontainers` (faster than any pure-Python tree); in Java `TreeMap`, C++
  `std::map`, Rust `BTreeMap`. Static data → sorted array + `bisect`; on disk → B+ tree; need rank
  ("position 1,234 of 50k") → order-statistic augmentation or `SortedList.index`.
- **Rate limiters.** Token bucket (capacity b, refill r/s): allows bursts up to b, the default for
  both inbound APIs and outbound supplier calls. GCRA (redis-cell, Envoy-style) is a token bucket in
  one timestamp per key. Fixed window: cheap but lets 2× through at window edges. Sliding-window log:
  exact, but memory per request. Sliding-window counter (weighted current + previous window): near
  exact in two counters; the usual distributed choice. Make it atomic (Redis Lua or `INCR`+expiry),
  key by API key/user, return 429 + `Retry-After`. Outbound: one bucket per supplier credential,
  obey their `Retry-After`, exponential backoff with full jitter, cap retries.
- **Edit distance / string similarity at scale.** Levenshtein is O(|a|·|b|); with a threshold k
  use banded/bit-parallel versions (RapidFuzz `score_cutoff`, `process.cdist(..., workers=-1)`).
  Jaro-Winkler suits short names; token-set/sort ratios handle word order ("Intl Airport Lagos").
  Normalise first (NFKC, case-fold, transliterate, expand "Intl", "St"). Candidate generation, never
  all-pairs: trigram indexes (`pg_trgm`, DuckDB), MinHash-LSH on shingles for Jaccard, or embeddings +
  ANN for transliterations and synonyms. SymSpell for typo correction against a dictionary.
- **External sorting.** When data exceeds RAM: sort runs that fit, spill, k-way merge with a heap;
  passes ≈ 1 + log_k(runs). Do not hand-roll: DuckDB `ORDER BY`/`GROUP BY` spill to disk (set
  `memory_limit`, `temp_directory`), Polars streaming, GNU `sort -S`. Writing Parquet sorted by key or
  H3 cell makes row-group min/max stats prune reads and enables merge joins.
- **Spatial indexes.** R-tree (PostGIS GiST, DuckDB spatial `RTREE`, SQLite R\*Tree, Shapely
  `STRtree`): exact geometry, polygons, point-in-polygon, KNN via `ORDER BY geom <-> pt LIMIT k`; use
  `ST_DWithin` on `geography` (metres). H3: binning, aggregation, joins on a cell id (res 7 ≈ 5.2 km²,
  8 ≈ 0.74 km², 9 ≈ 0.11 km²); children do not tile parents exactly and 12 pentagons exist per
  resolution. S2: exact quad hierarchy and region coverings (BigQuery GEOGRAPHY). Rule: geometry
  truth → R-tree; analytics and blocking → H3; containment-exact coverings → S2.
- **Vector / ANN indexes (HNSW).** HNSW = layered proximity graph, skip-list-like levels; high recall,
  RAM-hungry. pgvector HNSW defaults m=16, ef_construction=64, `hnsw.ef_search`=40 (raise for
  recall); use 0.8+ iterative scans so WHERE filters don't starve results. Beyond RAM: DiskANN
  (pgvectorscale), IVF-PQ/ScaNN, int8/binary quantisation with re-ranking. Under ~100k–1M vectors an
  exact flat scan is often fast enough. Always measure recall@k against exact search.
- **Segment / Fenwick trees.** Fenwick (BIT): prefix sums with point updates, O(log n), n+1 ints.
  Segment tree: range min/max/sum, range updates via lazy propagation. Use when updates and range
  queries interleave on an index such as dates: "min rooms free across a 5-night stay" is a range-min.
  Static data → prefix-sum array or sparse table; in SQL → window functions.
- **Sibling skills:** entity resolution (dedup), geospatial (CRS, PostGIS, H3), search-ranking (BM25,
  ANN, hybrid), backend (queues, caches, rate limits in context).

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Cloudflare — one regex took down the edge (2019, failure).** A new WAF rule containing a pattern
like `.*(?:.*=.*)` went out globally at once; the backtracking regex engine pushed CPUs serving
HTTP to nearly 100% across the network for about 27 minutes. Steps grow super-linearly with input
(`x=` plus 20 x's: 555 steps; 5,353 with a trailing `;`). Fixes: move to re2/Rust regex (linear-time
engines), restore CPU protection, profile every rule in tests, stage rollouts. **Lesson:** worst-case
complexity of anything run on user input is a production property (step 4 of section 1); never run
backtracking regex on supplier or blog text in the Drive Button hot path. Source: [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019)

**Discord — the cache was fine, the GC scanning it was not (2020).** The Read States service kept
an LRU cache of tens of millions of entries per server; Go forced a garbage collection at least
every 2 minutes and each one scanned the whole cache, causing regular latency spikes. Shrinking the
cache made p99 worse (more database misses). The Rust rewrite had no spikes, used a BTreeMap for
the LRU to cut memory, and later ran with 8 million read states per cache. **Lesson:** the
dominant cost may be the runtime walking your structure, not your algorithm; measure the hot path
before shrinking a cache that is doing its job. Source: [Why Discord is switching from Go to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust)

**Discord — LSM storage, hot partitions and tombstones (2022).** Messages lived in Cassandra (LSM)
partitioned by channel and time bucket; busy channels became hot partitions, compaction fell
behind and GC pauses paged on-call. They added Rust data services that coalesce identical reads and
route each channel to one instance by consistent hashing, then moved from 177 Cassandra nodes to 72
ScyllaDB nodes (fetch p99 40–125 ms down to ~15 ms). The migration stalled at 99.9999% on
uncompacted tombstones. **Lesson:** LSM deletes and compaction are real costs, and hot keys survive
any hash ring (section 6 checklist). Source: [How Discord stores trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)

**Amazon — Dynamo's ring needed virtual nodes (2007).** Plain consistent hashing gave uneven load
and ignored machine differences. Dynamo gave each node many tokens (virtual nodes) so a failed
node's load spreads widely and bigger machines take more; its best scheme used fixed equal-sized
partitions, cutting membership metadata by three orders of magnitude. Merkle trees find divergent
replicas by comparing hashes top-down. **Lesson:** the textbook ring is a starting point; equal
partitions plus vnodes is what survives growth (see section 8, "teaching vs production").
Source: [Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007)](https://www.cs.princeton.edu/courses/archive/fall15/cos518/papers/dynamo.pdf)

**Stripe — four limiters, token bucket first (2017).** Stripe runs a per-user request-rate limiter
(token bucket in Redis), a concurrent-requests limiter (example: 20 in flight), and two load
shedders that reserve capacity for critical calls like charges. In one month the rate limiter
rejected millions of requests and the worker shedder only 100. They dark-launch each limiter,
fail open if Redis breaks, and keep kill switches. **Lesson:** a rate limiter is a data structure
plus rollout discipline; build Trameter's per-supplier buckets the same way (section 9).
Source: [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)

**Grab — nearest driver by road, not by crow (2020, Southeast Asia).** Their earlier service ranked
drivers by haversine distance, so drivers across a river or highway looked close but were far by
road. Pharos snaps drivers onto an OpenStreetMap road graph, stores them in adaptive radix trees,
and runs incremental network expansion with two priority queues; p99 is 10 ms per location update
and 50 ms per nearby search, accepting slight staleness. **Lesson:** cells or straight-line distance
only pick candidates; routing must rank them, exactly the nearest-X rule in section 5 for Trameter
airports and ferry terminals. Source: [Pharos: searching nearby drivers on road network at scale](https://engineering.grab.com/pharos-searching-nearby-drivers-on-road-network-at-scale)

**GitHub — code search as an n-gram index, deduped first (2023).** Brute-force regex over 115 TB
would tie up 2,048 cores for ~96 s per query. Blackbird (Rust) builds inverted indexes of n-grams
(sparse grams, since plain trigrams give too many false positives), shards by Git blob ID so equal
files are stored once and no repo becomes a hot shard, and dedup cuts 115 TB to ~28 TB unique;
p99 per shard is ~100 ms. **Lesson:** dedup by content hash before indexing, and use a gram index
for candidate generation, as with `pg_trgm` for place-name search. Source: [The technology behind GitHub's new code search](https://github.blog/engineering/architecture-optimization/the-technology-behind-githubs-new-code-search/)

---

## 10. Where to look in `references/`

| File | Covers |
|---|---|
| `algo-1-ku-demaine-bari-fiset.md` | Ku: problems as predicates, induction, RAM model, growth classes, birthday-problem dedup. Demaine L2: interfaces vs structures, arrays, linked lists, dynamic arrays, amortisation. Demaine L15–16: DP, SRTBOT, Fibonacci, DAG shortest paths, bowling, LCS, LIS, coin game. Bari: algorithm vs program, design before code. Fiset: graph problem catalogue |
| `algo-2-williamfiset-barker-sen-tree-dicken-code.md` | Fiset: Dijkstra (lazy, eager, D-ary), tree representations, union-find. Barker: hash maps, collisions, probing, tombstones. Sen: Bloom filters, cache admission. Spanning Tree: B-trees. Dicken: LSM trees. Inside code: heaps, heapsort, priority queues. Algorithms Lab: skip lists. DevMonk: geohash, quadtree (with corrections). Sorber: tries. Sanches Portella: HyperLogLog. ByteByteGo: consistent hashing |
| `INDEX.md` | Every video with its line number |
