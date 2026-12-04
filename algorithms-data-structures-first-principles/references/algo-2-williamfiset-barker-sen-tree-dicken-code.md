# algo-2 — cross-cutting principles

1. **Count the expensive operation, not the comparisons.** Pick structures by what actually costs time: node fetches/I/Os (B-trees: wide, shallow nodes), cache misses (open-addressing hash tables beat chained ones; tries and skip lists lose to arrays at scale), or network/remaps (consistent hashing). [Spanning Tree B-trees; Nic Barker hash maps; Gaurav Sen Bloom filters]
2. **Everything is built on arrays; dense integer ids unlock them.** Re-index arbitrary keys (GeoNames ids, UUIDs) to 0..n−1, then dist[], prev[], parent[], size[] and flat heaps are plain arrays: compact, fast, easy. [WilliamFiset trees, union-find, Dijkstra; Inside code heaps]
3. **Collisions are a fact of life; design for them.** Pigeonhole guarantees hash collisions; always compare real keys, size by load factor, and resize/rehash before clustering kills you. Same `% N` remapping problem reappears in sharding. [Nic Barker; ByteByteGo]
4. **Partial order is often enough.** A heap answers "what's next?" in O(1)/O(log n) without fully sorting; use bounded heaps for top-k (O(n log k)) and heap-driven k-way merges for external sort/compaction. [Inside code; Ben Dicken LSM]
5. **Greedy works only when its invariant holds.** Dijkstra is correct because non-negative weights make a popped distance final; negative costs silently break it. Check the precondition before reusing an algorithm. [WilliamFiset Dijkstra]
6. **Lazy vs eager updates is a recurring design choice.** Lazy (push duplicates, skip stale on read; tombstones in LSMs and open addressing) is simpler and write-cheap; eager (indexed PQ decrease-key, in-place B-tree updates) keeps structures lean and reads fast. [WilliamFiset Dijkstra; Ben Dicken; Nic Barker]
7. **Write-optimised vs read-optimised storage.** B-trees pay at write time to keep one tidy index (great for reads, ranges); LSMs buffer and flush sorted runs (cheap writes) and pay later via compaction and multi-run reads mitigated by Bloom filters. Match the engine to the workload. [Spanning Tree; Ben Dicken]
8. **Balance by construction or by randomness.** B-trees stay perfectly balanced because they only grow at the root; skip lists get expected O(log n) from coin flips with no rebalancing code. [Spanning Tree; Algorithms Lab]
9. **Probabilistic sketches trade a little accuracy for enormous memory savings.** Bloom filters (membership, no false negatives, ~10 bits/item for 1% FP) and HyperLogLog (distinct counts, ~1–2% error in KBs, mergeable) — use them as pre-filters and for analytics; verify positives when correctness matters. [Gaurav Sen; Victor Sanches Portella]
10. **Hash quality is the hidden dependency.** Hash maps, Bloom filters, HLL and consistent hashing all assume well-mixed, uniform hashes; toy hashes (char sums, small mods) produce correlated collisions and wrong estimates. Use xxHash/Murmur/SipHash. [Nic Barker; Gaurav Sen; Victor Sanches Portella; ByteByteGo]
11. **Minimise movement when membership changes.** Consistent hashing with virtual nodes moves ~1/n of keys on scale events and spreads a failed node's load; modulo sharding moves almost everything. [ByteByteGo]
12. **Spatial search = candidate generation by cell, then exact filtering.** Geohash/H3/quadtree cells narrow the search; always include neighbour cells (boundary problem), then compute true haversine distance and rank with a heap. [DevMonk geohash/quadtree, with corrections]
13. **Grouping by transitive matches is union-find territory, and transitivity is dangerous.** Union by size + path compression gives near-O(1) clustering of match edges, but one bad edge merges whole clusters; guard with precise thresholds and cluster-size/diameter checks. [WilliamFiset union-find]
14. **Prefix structure for prefix questions.** Tries (and compressed tries/FSTs) answer prefix, autocomplete and longest-prefix queries with cost ∝ key length and give sorted order for free; for plain membership a hash set is leaner. [Jacob Sorber; Gaurav Sen]
15. **Gate caches by frequency, not just recency.** One-hit wonders pollute LRU caches; admit on second sighting (Bloom filter / TinyLFU-style). [Gaurav Sen]
16. **Keep what you need to reconstruct answers.** Store prev[] for routes, terminal flags for words, tombstones for deletes, per-level predecessors for skip-list inserts: the "extra" metadata is what makes the result usable and correct. [WilliamFiset Dijkstra; Jacob Sorber; Ben Dicken; Algorithms Lab]
17. **Tune the shape to the operation mix.** D-ary heaps with D ≈ E/V for Dijkstra's update-heavy load, skip-list promotion probability, vnode counts, Bloom k = (m/n)·ln2, HLL register count: each structure has a knob that trades one operation's cost for another's. [WilliamFiset; Algorithms Lab; ByteByteGo; Gaurav Sen; Victor Sanches Portella]

---

## WilliamFiset — Dijkstra's Shortest Path Algorithm | Graph Theory (https://www.youtube.com/watch?v=pSqmAO-m7Lk)
**Dijkstra = greedy single-source shortest paths on non-negative weights, driven by a min-priority-queue; implementation choices (lazy vs eager, heap type, early exit) decide real speed.**

- **Mental model / first principles**
  - Single-source: pick a start node, get the shortest distance to every other node. Typical cost O(E log V) with a binary heap.
  - Hard precondition: all edge weights must be non-negative. That is what makes the greedy step safe: once a node is popped (visited) with the smallest tentative distance, no later path can beat it, because adding more non-negative edges never makes a path shorter.
  - Two pieces of state: `dist[]` (best known distance, init +inf except start = 0) and a priority queue of (node, distance) pairs ordered by distance that says "who to settle next".
- **Mechanisms**
  - Loop: pop smallest (node, d); mark visited; for each outgoing edge, *relax*: `nd = dist[u] + w`; if `nd < dist[v]`, set `dist[v] = nd` and push (v, nd). Stop when PQ empty. Any node still at +inf is unreachable.
  - **Lazy version** (most common): standard library PQs have no decrease-key, so instead of updating an entry you push a duplicate with the better distance. Reason: insert is O(log n) but *finding* a key inside a heap is O(n) because a heap is ordered by value, not by key. Stale entries are skipped on pop: if `dist[node] < popped d`, continue.
  - **Path reconstruction**: keep `prev[v] = u` whenever a relaxation succeeds. To get the path to `end`, check `dist[end] != inf`, walk `prev` backward to the start (sentinel null), then reverse.
  - **Early exit**: if you only need one target, return as soon as the target is popped; its distance is final at that moment. Worst case still visits everything, but often a big win.
  - **Eager version**: use an *indexed priority queue* (heap plus position map) so each node has at most one entry; O(1) lookup by key, O(log n) decrease-key. On relaxation: insert if absent, else decrease-key (only applies if the new value is strictly smaller). Avoids the PQ bloat the lazy version suffers on dense graphs.
  - **D-ary heap**: each heap node has D children. Decrease-key (sift up) gets cheaper (shallower tree, log_D n), while pop (sift down) gets dearer (compare D children per level). Example given: D=4, a decrease-key took 2 swaps, a remove-min took ~8 comparisons/swaps. Dijkstra does far more decrease-keys than pops on dense graphs, so pick D ≈ E/V; complexity becomes O(E · log_{E/V} V).
  - **Fibonacci heap**: theoretical best, O(E + V log V), but hard to implement and large constant overhead; only pays off on very large graphs.
- **Decisions & trade-offs**
  - Lazy + built-in binary heap: simplest, fine for sparse graphs (road/transit networks are sparse: E is a small multiple of V). Cost: memory for duplicate entries, O(E) PQ size.
  - Eager + indexed PQ: better for dense graphs; more code.
  - D-ary heap: a cheap tuning knob; D = E/V balances the two heap operations.
  - Fibonacci heap: rarely worth it in practice.
- **Rules of thumb**
  - Always include the stale-entry skip check in lazy Dijkstra; without it you re-relax from outdated states.
  - Skip already-visited neighbours.
  - Store `prev[]` if you will ever need the actual route, not only the cost.
  - Use early termination for point-to-point queries.
- **Failure modes / gotchas**
  - Negative edges silently break correctness (use Bellman-Ford or reweighting instead). Negative weights can sneak in through "discount" or "bonus" style costs.
  - Forgetting to reverse the reconstructed path; forgetting the unreachable check.
  - Lazy PQ growing to O(E) entries on dense graphs.
  - (note: the teacher only covers textbook optimisations. Production routing engines (OSRM, Valhalla, GraphHopper) rely on graph preprocessing such as contraction hierarchies, A* with landmarks (ALT), or multi-level partitioning (CRP) to get millisecond queries on continental graphs; bidirectional search also roughly halves work. For timetable transit, RAPTOR / Connection Scan are standard rather than plain Dijkstra on a static graph.)
- **Relevance to Sam**
  - Trameter routes / multimodal trip building: model stops/terminals as nodes and legs (ferry, bus, walk) as weighted edges; weights must stay non-negative (time, price, or a weighted blend). Keep `prev[]` to render the itinerary.
  - GTFS work: plain Dijkstra ignores departure times; for "earliest arrival" use time-expanded/dependent graphs or RAPTOR/CSA. Dijkstra is still right for walking transfers and footpath graphs between terminals.
  - Multi-criteria (cheapest vs fastest vs fewest transfers) needs Pareto sets, not a single `dist[]`; a single blended weight is the simple first version.
  - Early exit + bidirectional + A* with a great-circle-distance heuristic (admissible if speed upper bound is used) are the cheap first wins for point-to-point queries.

## WilliamFiset — Introduction to tree algorithms | Graph Theory (https://www.youtube.com/watch?v=1XC3p2zBK34)
**A tree is an undirected acyclic connected graph (n nodes, n-1 edges); how you store it (edge list, adjacency list, child pointers, flat array) decides which queries are cheap.**

- **Mental model / first principles**
  - Definition: undirected graph with no cycles. Fast sanity check for a connected graph: exactly n nodes and n-1 edges (note: the n-1 test only proves tree-ness if you also know the graph is connected; a forest plus a cycle can fake the count).
  - Trees show up everywhere: file systems, org hierarchies, ASTs for code and maths expressions, the HTML DOM, game/decision trees. In CS they mostly appear *inside* data structures (heaps, BSTs, tries, B-trees, segment trees, Fenwick trees).
  - Rooted trees (one designated root, edges conceptually pointing away from it) are much easier to program than free undirected trees because recursion falls out naturally.
  - Binary trees (at most 2 children) rarely occur in nature; they are an engineered shape used to guarantee O(log n) insert/delete/lookup.
  - BST invariant: every value in the left subtree <= node, right subtree >= node. Make it strict (<) if you need uniqueness so duplicates cannot creep in.
- **Mechanisms: representations**
  - Label nodes 0..n-1 first, so arrays can be indexed by node id.
  - *Edge list*: list of (u, v). Cheapest to store and fastest to scan, but "neighbours of u" needs a full scan.
  - *Adjacency list*: node -> list of neighbours (e.g. node 4 -> [1, 5, 8]). Default choice.
  - *Adjacency matrix*: n×n; avoid for trees, it uses n² cells to store ~2n entries.
  - *Rooted tree with child pointers*: hold a reference to the root; each node keeps its children; leaves have none. Optional parent pointer lets you walk up (bidirectional edges). The teacher notes you often do not need it because a recursive traversal returns to the parent as stack frames pop (the transcript says "necessary", clearly meaning "unnecessary").
  - *Flattened array (binary trees)*: root at index 0; children of i at 2i+1 and 2i+2; parent of i at (i-1)//2. Every possible position has a fixed slot even if empty. This is exactly how binary heaps are stored.
- **Decisions & trade-offs**
  - Need full scans / bulk loading (e.g. union-find over edges, Kruskal) -> edge list.
  - Need traversal / neighbour queries -> adjacency list.
  - Complete or near-complete binary tree (heap) -> flat array: no pointers, cache-friendly, O(1) parent/child arithmetic. For sparse/unbalanced trees the array wastes space on empty slots.
  - Parent pointers cost memory and must be kept in sync on updates; add them only if you navigate upward outside recursion (e.g. "breadcrumb" ancestry queries).
- **Rules of thumb**
  - Re-index arbitrary ids (GeoNames ids, UUIDs) into dense 0..n-1 integers before running graph algorithms; then everything is arrays.
  - Prefer rooting a tree when you can; pick a root and recurse.
  - Never allocate n² for a sparse structure.
- **Failure modes / gotchas**
  - Treating a graph as a tree when a stray edge introduces a cycle: recursion without a visited/parent check loops forever. In undirected trees, pass the parent to avoid walking back.
  - Duplicate keys in a BST with <= on both sides make search/delete ambiguous.
  - Deep recursion on degenerate (path-like) trees blows the stack in Python; use iterative traversal.
- **Relevance to Sam**
  - Location hierarchy (country -> admin1 -> admin2 -> city -> POI) in GeoNames/Trameter master data is a rooted tree; store as `parent_id` column (edge list) for storage, build child adjacency in memory for traversal, and validate: exactly one root per country, no cycles, every non-root has a parent, n-1 edges. Cycles or orphan parents are classic data-quality bugs in admin hierarchies.
  - Ancestry queries ("is this hotel inside Lagos State?") benefit from precomputed paths (materialised path / ltree, or Euler tour + interval nesting) rather than repeated upward walks.
  - DOM-as-tree matters for the Drive Button pipeline that injects booking buttons into blog articles.

## Nic Barker — HashMaps & Dictionaries, Explained Simply (https://www.youtube.com/watch?v=y11XNXi9dgs)
**A hash map is just an array plus a function that turns a key into an index; everything interesting is about handling collisions, load factor, resizing and deletion.**

- **Mental model / first principles**
  - Problem: you have many records but look them up by a natural key (username, email), not by array position. Linear scan is O(n) and gets worse as you grow.
  - Every data structure sits on arrays. A hash map's job: map key -> integer index, then index the array directly.
  - Naive "sum the character codes" collides constantly (anagrams, 7+3 = 6+4). A real hash function mixes chunks of the key so different inputs scatter across the output range.
  - Collisions are unavoidable (pigeonhole): a 32-bit hash has ~4.3 billion values, but 7-letter lowercase usernames alone give 26^7 ≈ 8 billion keys. Design *assuming* collisions.
- **Mechanisms**
  - Using the raw 32-bit hash as an index would need a 4-billion-slot array: at 32 bytes/record that is 128 GB, and it still would not be collision-free.
  - Instead size the array to the data (example: 10,000 users -> 20,000 slots ≈ 625 KB) and compute `index = hash % capacity`. Modulo folds any range evenly onto 0..capacity-1; slots are called buckets.
  - **Open addressing ("one array")**: on collision, probe forward (linear probing) to the next empty slot. Lookup: hash, mod, then compare the stored key; keep stepping until match or empty slot (empty = not present).
  - **Closed addressing / separate chaining**: each bucket points to a collection elsewhere. Simplest version shown: a primary array plus an overflow array; each entry stores the index of the next colliding entry, i.e. a linked list threaded through an array.
- **Decisions & trade-offs**
  - Open addressing problems:
    1. *Clustering*: displaced items occupy other items' home slots, forming long contiguous runs; probes degrade toward a full scan, and run length explodes as the table fills. So keep the **load factor** (fill %) moderate and resize before it gets high.
    2. *Resize cost*: changing capacity changes `hash % capacity`, so every element must be rehashed and reinserted; new clusters may appear.
    3. *Deletion*: emptying a slot breaks probe chains (a later key looks "not found" because the scan stops at the hole). Must use tombstones ("deleted" markers), which also worsen clustering until a rebuild.
  - Chaining fixes: chain length limited to one bucket's collisions, no cross-bucket clustering, deletion is a pointer change, overflow storage can grow by plain copy.
  - But open addressing usually wins on *random lookup speed* with a good hash function, sane load factor and anti-clustering tricks, because scanning adjacent array slots is cache-friendly while chasing linked-list pointers causes cache misses.
  - (note: in the teacher's two-array chaining design, growing the overflow array avoids rehashing, but once the primary bucket array is too small chains lengthen and you still have to grow and rehash it to keep O(1). Modern production tables, e.g. Swiss tables in Abseil/Rust's hashbrown and CPython's dict, are open-addressing with SIMD metadata probing or perturbed probing rather than plain linear probing.)
- **Rules of thumb**
  - Lookup always compares the stored key; equal hash never means equal key.
  - Watch load factor; open-addressing tables typically resize around 0.5–0.9 depending on design; amortised resize keeps average insert O(1).
  - Use tombstones (or backward-shift deletion) with open addressing; never just blank the slot.
  - A good, well-distributed hash function matters more than the collision strategy. Weak hashes (summing chars) cluster badly.
  - Implement one yourself once to feel the trade-offs.
- **Failure modes / gotchas**
  - Overwriting a colliding entry (Jeff's profile replaced by Bob's) if you forget key comparison.
  - "User not found" bugs after deletes in open-addressing tables.
  - Performance cliffs near a full table; latency spikes during a rehash of a huge table.
  - (note: also hash flooding: attacker-chosen keys that all collide can turn O(1) into O(n); languages use randomised/seeded hashes such as SipHash for this reason. Matters for any public API that puts user input into dict keys.)
- **Relevance to Sam**
  - Dedup of millions of place rows: first pass is exact-key hashing on a normalised key (e.g. lowercased, accent-stripped name + rounded lat/lon or geohash + country). A dict/hash join is the O(n) backbone; fuzzy matching only runs within hash-defined blocks.
  - On a 16 GB laptop (or any machine), Python dicts of millions of tuples are memory-heavy (~100+ bytes per entry plus objects); prefer columnar hash joins (DuckDB/Polars) which use compact open-addressing tables.
  - Caches of supplier responses (Viator, RateHawk) are hash maps keyed by request signature; make the key canonical (sorted params) or you get misses.

## Gaurav Sen — What are Bloom Filters? - Hashing (https://www.youtube.com/watch?v=bgzUdBVr5tE)
**A Bloom filter is a bit array plus k hash functions that answers "definitely not seen" or "probably seen", using a tiny fraction of the memory of storing the keys.**

- **Mental model / first principles**
  - Comparing strings costs O(len); comparing hashes is O(1). Hashing is often more practical than fancier string structures (tries, suffix trees), which look good on paper but are hard to make fast in practice.
  - If one hash range is small, use several independent hashes: two different strings matching on all k hashes is unlikely. That is the Bloom filter idea.
  - One-sided error: a single 0 bit proves the item was never inserted (hash functions are deterministic). All 1s only means "probably" (false positive). No false negatives, ever (as long as you never delete/clear bits).
- **Mechanisms**
  - Bit array of size m, all 0. Insert x: compute h1..hk(x) mod m and set those bits to 1. Query x: check those k bits; any 0 -> absent; all 1 -> probably present.
  - Worked example: "cat" sets bits 3, 7, 2; "mat" maps to 4, 7, 2; bit 4 is 0, so "mat" is definitely new.
  - Collision example with mod-based toy hashes: "ABC"->126 and "CC"->36 both map to bit 0 under mod 4, mod 9, mod 3 -> CC falsely reported as seen.
  - False-positive rate after inserting i items: p ≈ (1 − (1 − 1/m)^{k·i})^k ≈ (1 − e^{−k·i/m})^k.
  - Numbers given (n=1000, m=5000 i.e. 5 bits per item, halfway i=500): k=3 -> 1.7%; k=4 -> 1.18%; k=20 -> 5.4%. Too many hashes fill the array and hurt. Optimal k = (m/n)·ln 2.
  - Bits saturate over time; once ~70–80% are 1, the filter is useless, so reset/rebuild it (with fresh filter sized for the expected n).
  - Counting "seen N times": chain several Bloom filters as levels: on a hit in level 1, check/insert into level 2, etc. After passing L levels, the item has been seen L+1 times.
- **Application: avoiding one-hit wonders in caches**
  - With LRU, a query seen once evicts something you search often. Gate cache admission: only cache an item after the filter says it has been seen before (or N times). The teacher attributes this to Facebook/browser caches. (note: the well-documented production case is Akamai's CDN, which found ~75% of objects were requested only once and used a Bloom filter to cache on second request; the same idea underlies TinyLFU admission in Caffeine/Ristretto caches.)
- **Decisions & trade-offs**
  - Pick target false-positive rate p and expected n, then m = −n·ln p / (ln 2)² and k = (m/n)·ln 2. Rule: ~9.6 bits per item for 1%, ~14.4 for 0.1%.
  - Plain Bloom filters cannot delete. Need deletes -> counting Bloom filter (small counters) or cuckoo filter. (note: cuckoo/xor/binary-fuse filters are often smaller and faster for static sets in 2026.)
  - Size must be known up front; for growing sets use scalable Bloom filters (stacked filters) or rebuild periodically.
  - Use a Bloom filter as a *pre-check* in front of an expensive exact lookup (disk, network, DB); a false positive just costs one wasted exact lookup, never a wrong answer if you confirm.
- **Rules of thumb**
  - Generate k hashes cheaply from two base hashes: h_i = h1 + i·h2 (Kirsch–Mitzenmacher), rather than k unrelated functions.
  - Never use a Bloom filter where a false "seen" is harmful without verification (e.g. "username taken").
  - Monitor fill ratio; rebuild before saturation.
- **Failure modes / gotchas**
  - Toy hash functions (character arithmetic, mod by small numbers) produce correlated collisions; real filters need well-mixed hashes (MurmurHash, xxHash).
  - Under-sizing m vs real n makes false-positive rate climb fast.
  - Choosing too many hash functions raises error.
- **Relevance to Sam**
  - Pipelines over millions of GeoNames/OSM rows: "have I already processed/emitted this ID or normalised key?" across chunks without holding all keys in RAM; confirm positives against the exact store.
  - LSM-style storage (RocksDB, Cassandra, and DuckDB/Parquet row-group bloom filters) skips files that cannot contain a key; Parquet bloom filters on `place_id`/`geonames_id` columns speed point lookups.
  - Cache admission for supplier API results (only cache hotel/tour availability queries that repeat) protects cache hit rate from long-tail searches.
  - Crawl/dedup for the Research Scout or Drive Button: "URL already fetched?" checks.

## Spanning Tree — Understanding B-Trees: The Data Structure Behind Modern Databases (https://www.youtube.com/watch?v=K1a2Bk8NrYQ)
**When fetching a node is far more expensive than comparing keys, use wide, shallow, always-balanced trees: the B-tree.**

- **Mental model / first principles**
  - A BST halves the search space per node (one comparison per node). A wider node (2 keys, 3 children) makes the tree shallower but costs more comparisons per node, so in RAM it is often *not* faster.
  - The calculus flips when the dominant cost is fetching the next node (disk page, SSD block, network, even a cache miss). Comparisons inside a node are nearly free once the node is loaded; what matters is how many nodes you touch. So pack many keys (tens to hundreds+) into each node: B-tree.
- **Mechanisms**
  - Node with j sorted keys has j+1 children. Search: scan/binary-search keys in the node; descend into the child between the two keys that bracket the target; repeat to a leaf.
  - Invariants: (1) all leaves at the same depth (perfect balance); (2) each non-root node has between min and max keys, where min = floor(max/2); the root may have fewer. Demo used max 4, so nodes hold 2–4 keys.
  - **Insert**: always insert at the bottom (leaf) in sorted position. If the leaf overflows (5th key), split into two half-full nodes (2 smallest, 2 largest) and push the middle key up into the parent as the separator. If the parent overflows, split recursively. The tree only grows taller when the root splits and a new root is created, which is why all leaves stay at the same depth.
  - **Delete from leaf**: just remove if the node stays >= min.
  - **Underflow**: borrow via *rotation* from a sibling with spare keys: the sibling's nearest key (smallest from right sibling / largest from left) moves up to become the new separator, and the old separator moves down into the deficient node. You cannot move the sibling key directly or the separator invariant breaks.
  - If both siblings are at minimum: *merge* node + sibling + the separator between them into one node; the parent loses a key and may underflow, so repeat recursively upward.
  - **Delete from internal node**: the key is a separator; replace it with its in-order predecessor (max of left subtree) or successor (min of right subtree), then fix any leaf underflow as above.
  - Half-full-to-full slack means most inserts just fill a free slot without restructuring; splits and merges are occasional.
- **Decisions & trade-offs**
  - B-tree vs BST: B-tree for anything on block storage or large enough to be memory-hierarchy bound; balanced BSTs (red-black, AVL) are a simpler in-memory option, though cache-aware B-trees (e.g. Rust's BTreeMap) often beat them in RAM too.
  - Node size = page size (4–16 KB typical) so one I/O fetches one node. With ~100–500 keys per node, 3–4 levels index hundreds of millions to billions of rows.
  - (note: the video describes the classic B-tree. Databases (PostgreSQL, MySQL InnoDB, SQLite indexes) actually use B+ trees: values/row pointers only in leaves, internal nodes hold only separators (higher fan-out), and leaves are linked for fast range scans. That leaf chaining is why B-tree indexes are great for `ORDER BY` and `BETWEEN` queries.)
  - B-trees favour reads and range scans; write-heavy workloads may prefer LSM trees (see Ben Dicken below), at the cost of read amplification.
- **Rules of thumb**
  - Count I/Os (node fetches), not comparisons, when data does not fit in fast memory.
  - Balanced height is guaranteed by construction: growth happens at the root, never by deepening one branch.
  - Random-key inserts (e.g. UUIDv4 primary keys) scatter writes across leaves and cause many page splits and poor cache locality; time-ordered keys (UUIDv7, ULID, bigserial) append at the right edge.
- **Failure modes / gotchas**
  - Moving a borrowed key directly into the sibling (skipping the separator rotation) silently corrupts ordering.
  - Forgetting that merges cascade upward.
  - Index bloat/fragmentation after heavy deletes (pages half-empty); databases need VACUUM/REINDEX/OPTIMIZE.
- **Relevance to Sam**
  - Every Postgres/SQLite index Sam creates on `geonames_id`, `name_normalised`, `country_code` is a B+ tree; composite indexes serve prefix lookups (country, admin1, name) and range scans; use `text_pattern_ops` / `LIKE 'abc%'` prefix queries for basic autocomplete.
  - Choose time-ordered IDs for Trameter bookings/events tables to avoid random-insert page splits.
  - Spatial indexes (R-tree/GiST in PostGIS) are B-tree generalisations: nodes hold bounding boxes instead of key ranges; same balance and fan-out logic.
  - For read-mostly place catalogs, B-tree indexes are right; for heavy event/click logging, consider LSM-based or append-only columnar storage.

## Ben Dicken — FAST database writes with LSM (Log-Structured Merge trees) (https://www.youtube.com/watch?v=9Plg3Oi1MT8)
**LSM trees make writes cheap by buffering them in a sorted in-memory table and flushing immutable sorted chunks to disk sequentially, then paying the cost later in background compaction and multi-chunk reads.**

- **Mental model / first principles**
  - A B-tree write = traverse to the right leaf, place the row, maybe split nodes up the tree: random I/O and structural change on every write.
  - An LSM write = append to the write-ahead log (durability) + insert into an in-memory sorted structure (the *memtable*). Goal: ~one I/O per row written, no in-place updates, everything expensive deferred to background work.
  - Trade: write speed now, read cost and background maintenance later.
- **Mechanisms**
  - *Memtable*: any in-memory sorted structure (skip list, red-black tree, in-memory B-tree). Because it lives in RAM, it need not be page-shaped; a plain BST is fine.
  - Size cap (e.g. 10k/100k rows, or hundreds of MB to ~1 GB). When full, it becomes immutable ("flushing memtable"), a fresh active memtable takes new writes, and a background thread writes the full one to disk as one sorted chunk (SSTable) in a single sequential write.
  - Result: a growing series of on-disk chunks, each internally sorted, but key ranges overlap across chunks.
  - *Updates* are just new versions written later; *deletes* write a **tombstone** record. The store holds the whole history until compaction.
  - *Read path*: check active memtable, then flushing memtable, then disk chunks newest to oldest; first hit wins (a tombstone means "deleted"). Worst case touches every chunk, each needing its own search: a "forest" of trees versus one B-tree traversal.
  - *Compaction*: when the count of small chunks hits a threshold (example 6; real systems hundreds+), merge several sorted chunks (k-way merge, like merge sort), keep only the newest version per key, drop shadowed values and (eventually) tombstones, and write a bigger chunk to the next level. Levels typically grow ~10x per level. Merged chunks cover more data in one sorted run, so lookups touch fewer runs.
  - *Read accelerators*: per-chunk Bloom filters ("could key K be in this chunk?") let reads skip most chunks; per-chunk sparse indexes / min-max key ranges also prune.
- **Decisions & trade-offs**
  - Choose LSM for write-heavy, append-mostly workloads: metrics, logs, events, time series, ingest pipelines (RocksDB, Cassandra, ScyllaDB, MyRocks for MySQL; ClickHouse cited for metrics ingest). (note: ClickHouse's MergeTree is LSM-like - immutable sorted parts merged in background - but it does not use a classic memtable+WAL path by default; inserts write parts directly, so many tiny inserts are an anti-pattern there.)
  - Choose B-tree for read-heavy, point-lookup and range-scan workloads with frequent updates of existing rows (Postgres, InnoDB).
  - Costs of LSM: read amplification (many chunks), space amplification (old versions + tombstones until compaction), write amplification from repeated rewriting during compaction, and compaction I/O spikes competing with foreground traffic.
  - Compaction strategy knobs: leveled (lower read/space amp, more write amp) vs size-tiered (cheaper writes, more space/read amp). (note: this split is not in the video but is the key tuning decision in RocksDB/Cassandra.)
- **Rules of thumb**
  - Still keep a WAL; the memtable alone is volatile.
  - Use Bloom filters per SSTable; they are what make LSM point reads tolerable.
  - Deletes are not free: tombstones linger, and mass deletes can slow reads until compaction.
  - Batch writes; the whole design rewards sequential bulk I/O.
- **Failure modes / gotchas**
  - Unbounded chunk growth if compaction falls behind ingest -> reads slow down and disk fills (write stalls in RocksDB).
  - Hot keys updated constantly create many versions; range scans over tombstone-heavy regions get slow.
  - Reading "latest value" must search newest-first; reading in the wrong order returns stale data.
- **Relevance to Sam**
  - The same pattern Sam can use in data pipelines on any hardware: buffer records in memory sorted by key, flush sorted Parquet chunks, then k-way merge / compact with "latest version wins" — an external-sort dedup for millions of location rows.
  - Trameter event tracking (searches, clicks, Drive Button impressions) is a write-heavy append workload: LSM/columnar stores (ClickHouse, or Postgres with batched inserts into partitioned tables) fit better than row-at-a-time B-tree inserts.
  - Supplier catalogue snapshots (Viator/RateHawk) with frequent updates: storing as versioned append-only records + periodic compaction gives history for free and simple, idempotent ingestion.

## Inside code — Heaps, heapsort, and priority queues (https://www.youtube.com/watch?v=pLIajuc31qk)
**A binary heap is a complete binary tree stored in an array with a parent-vs-child ordering rule, giving O(1) peek, O(log n) insert/extract/update and O(n) build: the standard engine for priority queues.**

- **Mental model / first principles**
  - Need: always get the most important item fast while items keep arriving.
    - Unsorted array: insert O(1), find-min O(n).
    - Sorted array: find-min O(1), but build O(n log n) and insert O(n) (shifting, even with binary search to find the slot).
    - Heap: partial order is enough. Each node <= its children (min-heap) or >= (max-heap), so the root is the global min/max. You do not need total order to answer "what is next?".
  - Variants: binary, d-ary, Fibonacci, 2-3 heaps; binary is the workhorse.
- **Mechanisms**
  - *Complete binary tree*: all levels full except possibly the last, which fills left to right. That shape allows array storage with no gaps: children of i at 2i+1, 2i+2; parent at (i−1)//2. Height is O(log n).
  - *Sift-up*: swap a node with its parent while it is smaller. *Sift-down*: swap with the smaller child while either child is smaller. Each step moves one level -> O(log n).
  - *Insert*: append to array end, sift-up. O(log n).
  - *Get-min*: heap[0]. O(1).
  - *Extract-min*: save root, swap root with last element, pop the end, sift-down from index 0. O(log n).
  - *Update value*: if new < old sift-up, else sift-down. O(log n) **only if you know the element's index**; otherwise you must search first, O(n). Fix: keep a side map element -> index (the "indexed priority queue" from the Dijkstra video).
  - *Heapify (build)*: walk indices backward and sift-down each (leaves do nothing; start effectively at n/2−1). Cost is O(n), not O(n log n): about n/2 nodes cost 0, n/4 cost 1, n/8 cost 2... the sum Σ k·n/2^{k+1} is bounded by n (teacher derives it via the derivative of the geometric series 1/(1−x) at x=1/2). Building by repeated sift-up costs O(n log n) because most nodes sit at the bottom, far from the root.
  - *Heapsort*: heapify, then extract-min n times. O(n log n), like selection sort but with O(log n) min extraction instead of O(n).
  - *Priority queue* operations map 1:1: enqueue = insert, dequeue = extract, peek = get, change_priority = update (needs index map), is_empty = len check. Python: `heapq` (min-heap on a list).
- **Decisions & trade-offs**
  - Heap vs sorted structure: heap when you only need the top item repeatedly; balanced BST/skip list when you also need ordered iteration, range queries, or arbitrary deletes.
  - Heapsort: O(n log n) worst case and in place, but in practice slower than quicksort/timsort due to poor cache locality (jumps between i and 2i). Most libraries prefer introsort/timsort/pdqsort.
  - Lazy deletion (mark and skip on pop) vs indexed heap with decrease-key: lazy is simpler, indexed saves memory/time when updates are frequent.
- **Rules of thumb**
  - Top-k of a big stream: keep a **min-heap of size k** (push, pop when size > k): O(n log k) time, O(k) memory. `heapq.nlargest/nsmallest` does this.
  - Merge k sorted files/runs: heap of the current head of each run (k-way merge) — exactly LSM compaction and external sort.
  - Build with heapify (O(n)), not n pushes, when you have all items upfront.
  - Python `heapq` is min-only; negate keys for max-heap, and add a tie-breaker counter in tuples so incomparable payloads never get compared.
- **Failure modes / gotchas**
  - The sift-up loop condition must be "not root AND smaller than parent" (the narration says "or", which would loop wrongly).
  - Mutating an item's priority in place without re-sifting corrupts the heap silently.
  - Searching for an element in a heap is O(n): a heap is ordered by priority, not by identity.
- **Relevance to Sam**
  - Ranking results (top 20 hotels/tours by score out of thousands of supplier results): bounded heap, no full sort needed.
  - Dijkstra/A* over transit and road graphs; Prim's MST for clustering nearby places.
  - External sort-merge for deduping millions of location rows in sorted chunks: k-way merge via heap.
  - Job schedulers (priority of enrichment/scraping tasks, retry-after times for supplier API rate limits): a heap keyed by next-run time.

## WilliamFiset — Union Find - Union and Find Operations (https://www.youtube.com/watch?v=0jNmHPfA_yE)
**Union-find (disjoint set) tracks which group each element belongs to using a parent array: find = follow parents to the root, union = point one root at the other.**

- **Mental model / first principles**
  - Problem: elements get progressively merged into groups (connected components); you repeatedly ask "are x and y in the same group?" and "merge x's group with y's".
  - Represent each group as a tree whose root is the group's identity. Only parent links are needed; you never need children lists.
  - Groups only grow: the number of components = number of roots, and it never increases.
- **Mechanisms**
  - Step 1: bijection from arbitrary objects to integers 0..n−1 (store in a hash map). Not strictly required, but enables a flat array implementation that is fast and simple.
  - `parent[i] = i` initially (every node is its own root, a self loop).
  - **Find(x)**: follow `parent` until reaching a node whose parent is itself; that root names x's component.
  - **Union(a, b)**: ra = find(a), rb = find(b); if equal, already joined (no-op); otherwise set the smaller component's root to point at the larger component's root (union by size; track `size[root]`).
  - Walkthrough: unify pairs like (C,K), (F,E), (A,J), (A,B)...; when merging C's group (size 4) with A's group (size 3, root J), J is pointed at C. Later E's group joins C's because C's is larger.
- **Decisions & trade-offs**
  - Without path compression, finds can take several hops (example: 5 hops to check H and B), and naive linking can degrade to O(n) chains. Union by size keeps trees O(log n) deep. Adding path compression (next video in the series: during find, repoint every visited node straight at the root) gives amortised near-constant time, O(α(n)) where α is the inverse Ackermann function (≤ 4 for any practical n).
  - Union-find does not support splitting ("unioning out") efficiently: you have no child pointers to fix up. If groups must split, rebuild from scratch or use a different structure (dynamic connectivity is much harder).
  - Compared with BFS/DFS connected components: BFS/DFS is fine for a static graph computed once; union-find shines when edges arrive incrementally/streamed, or when you need to stop early (Kruskal's MST, cycle detection).
- **Rules of thumb**
  - Always use both union by size (or rank) and path compression; together they make the structure effectively O(1) per operation.
  - Map external ids to dense integers first; use numpy/int32 arrays for millions of items.
  - Count components by counting roots (or decrement a counter on each successful union).
  - Check `find(a) == find(b)` before union to detect "already connected" (this is cycle detection in Kruskal).
- **Failure modes / gotchas**
  - Linking non-roots (setting parent[a] = b instead of parent[find(a)] = find(b)) corrupts groups.
  - Recursive find with path compression can overflow the stack on long chains in Python; use iterative two-pass or path halving.
  - Transitivity is absolute: one wrong pairwise "match" merges two whole clusters (A~B and B~C forces A~C). In record linkage, a single bad edge can chain-merge hundreds of records into a giant cluster.
- **Relevance to Sam**
  - Core of entity resolution / dedup on millions of place records: after blocking and pairwise scoring, run union-find over all "match" edges to produce clusters (canonical place ids). Near-linear time and memory of two int arrays, so it scales to tens of millions of records easily.
  - Guard against chain-merges: use high-precision match thresholds, cap cluster sizes or flag clusters whose diameter (max distance or name dissimilarity) is suspicious, and consider splitting large clusters with a stricter graph method (e.g. connected components on a higher threshold, or correlation clustering).
  - Transit networks: union nearby stops across GTFS feeds into "stations" (merge stops within X metres with similar names); Kruskal MST for clustering points.

## Algorithms Lab — Skip Lists (https://www.youtube.com/watch?v=NDGpsfwAaqo)
**A skip list is a sorted linked list with randomly built "express lanes" that gives expected O(log n) search/insert/delete and O(n) space without any rebalancing logic.**

- **Mental model / first principles**
  - Goal: a *simple* dynamic ordered structure: search, successor/predecessor, insert, delete.
  - Sorted linked list: O(1) update once positioned, but O(n) search (must walk from head).
  - Sorted array: O(log n) binary search, but O(n) updates (shifting).
  - Balanced BSTs combine both but balancing (rotations, colour rules) is fiddly. Skip lists get the same bounds with randomness instead of rebalancing.
  - Analogy: bottom level is the slow local train; each level above is an express train stopping at a subset of stations.
- **Mechanisms**
  - *Perfect skip list*: level 0 has all n elements; level 1 every 2nd; level 2 every 4th... until one element on top. Size < 2n (geometric series). Search: start at top-left; move right while the next key <= target; otherwise drop down a level. At most one horizontal step per level (two steps would have been one step a level higher), so O(log n). But the rigid structure breaks on any insert/delete.
  - *Randomised skip list*: each element is in level 0; flip a fair coin, on heads promote to the next level, repeat until tails. Expected nodes at level i = n/2^i; expected total ≈ 2n (linear space). At level log n there is ~1 element in expectation; all levels above contribute only O(1) more.
  - *Insert*: search for the key, recording the predecessor at every level; flip coins to decide the new node's height; splice it into each of those levels using the saved predecessors. Delete is the mirror: unlink at every level it appears.
  - *Analysis by backwards reasoning*: trace the search path from the end back to the start. Whether you came from the left or from above is decided purely by each node's coin flips. In each of the bottom log n levels, horizontal steps = number of tails before the first heads, expected 1. Vertical steps = log n. Top levels add O(1). Total expected path O(log n). Both size and path length also hold *with high probability*, not just in expectation.
- **Decisions & trade-offs**
  - Skip list vs balanced BST: similar asymptotics; skip list is much simpler to implement and to make concurrent (lock-free skip lists exist, e.g. Java's ConcurrentSkipListMap), since inserts only touch local pointers. Cost: pointer-heavy, worse cache locality than B-trees/arrays; probabilistic, not worst-case, guarantees.
  - Promotion probability p (1/2 here) trades space vs speed; p = 1/4 is common in practice (fewer pointers, slightly longer searches).
  - In production: Redis sorted sets (ZSET) use skip lists (+ hash map) for ranked leaderboards and range-by-score queries; LevelDB/RocksDB memtables use skip lists (the LSM video above mentions this).
- **Rules of thumb**
  - Use when you need an ordered, mutable, in-memory index with range queries and concurrency, and want simple code.
  - Cap the max level at ~log_{1/p}(n_max) to bound memory.
  - Use a good random source; adversarial/deterministic levels can degrade to O(n).
- **Failure modes / gotchas**
  - Forgetting to keep per-level predecessors during insert forces a second search.
  - Biased or seeded-the-same RNG can produce unbalanced towers.
  - Pure linked structures thrash the CPU cache at large n; for big read-mostly data prefer sorted arrays or B-trees.
- **Relevance to Sam**
  - Leaderboard/ranking style features (top-rated places, trending destinations, creator rankings for Riselist): Redis ZSETs (skip-list backed) give O(log n) updates and range reads by score.
  - Time-ordered queues for scheduled jobs and rate-limited supplier calls (sorted by next-run timestamp), via Redis ZSET.
  - The randomised level-sampling idea also appears in HNSW vector indexes (hierarchical navigable small-world graphs), which pick node levels with a geometric distribution like skip lists: directly relevant for embedding-based place/name matching and semantic search.

## DevMonk — How Uber Finds Nearest Driver So Fast? Geohashing & QuadTree Explained (https://www.youtube.com/watch?v=eBuHWBSu18Y)
**Turn 2-D nearest-neighbour search into prefix/cell lookups: geohash encodes lat/lon as a hierarchical string, and a quadtree recursively splits space where points are dense; search your cell, then neighbours.**

- **Mental model / first principles**
  - Scanning every driver and computing distance is O(n) per request; at city scale with constant requests this is too slow. Need a spatial index so you only examine points near the rider.
  - Hierarchical grid: split the world into 4 (or 32) cells, each child inherits the parent's prefix and appends a digit. Longer shared prefix generally means closer together (e.g. cells 132 and 133 share "13").
  - Resolution is an application choice: subdivide until a cell covers a useful search radius (teacher suggests a few km for ride-hailing).
- **Mechanisms**
  - **Geohash encoding** = repeated binary search on each axis. Latitude range [−90, 90], longitude [−180, 180]. At each step, compare the value to the range midpoint: upper half -> bit 1, lower half -> bit 0, then narrow the range. Example: lat 48.85 -> 1 (>0), 1 (>45), 0 (<67.5), ...
  - Interleave longitude and latitude bits into one bit string, then encode in a base (standard geohash uses base32). More bits = smaller cell = more precision.
  - **Quadtree**: recursively split a 2-D region into 4 equal quadrants, but only where a node holds more than a threshold of points (e.g. split if > 10 drivers). Dense downtown gets deep, small cells; empty areas stay as big leaves. Adaptive to density, unlike a fixed geohash level.
  - Search flow described: find the rider's cell (via geohash), descend the quadtree to the rider's sub-quadrant; if it has no drivers, look in adjacent quadrants; compute distances for candidate drivers and pick the closest.
- **Decisions & trade-offs**
  - Geohash: trivial to compute, stores as a string column, indexable with an ordinary B-tree, prefix query = "everything in this cell". Fixed resolution per length; cell sizes distort with latitude.
  - Quadtree: adapts to uneven density; good in-memory index; more complex, must be rebalanced as points move.
  - Static vs dynamic data: static places/POIs suit precomputed geohash/quadtree; moving drivers need cheap updates (just recompute a point's cell id and move it between buckets every few seconds), which favours fixed grids (geohash/H3/S2 cell ids in a hash map) over restructuring a tree.
- **Corrections & gotchas (important)**
  - (note: shared prefix implies closeness, but the converse fails. Two points a metre apart on either side of a cell boundary (e.g. the equator or prime meridian, or any parent boundary) can share *no* prefix. Correct geohash search always queries the target cell **plus its 8 neighbours**, then filters by true distance.)
  - (note: finding a driver in your own cell does not mean it is the nearest; one in an adjacent cell may be closer. Expand to neighbours/rings until the search radius covers the best distance found so far.)
  - (note: distances should be computed from raw lat/lon with haversine (or projected coordinates), not from geohash values as the narration implies. Geohash only selects candidates.)
  - (note: standard geohash interleaves starting with longitude, and its base32 alphabet is 0–9 plus 22 letters omitting a, i, l, o; the video's base-10 output is illustrative only.)
  - (note: Uber itself moved to its own hexagonal grid H3 (open-sourced 2018), after earlier S2 use; hexagons have uniform neighbour distances (all 6 neighbours equidistant), which makes k-ring searches, surge pricing zones and aggregation cleaner than squares. Google S2 (Hilbert-curve cells) is another common choice.)
  - The quadtree search described (check own quadrant, then siblings) is a simplification; a correct k-NN on a quadtree uses a priority queue of nodes ordered by min distance to the query (best-first search), pruning nodes farther than the current k-th best.
- **Rules of thumb**
  - Precision guide for geohash length: 5 chars ≈ 4.9 km × 4.9 km, 6 ≈ 1.2 km × 0.6 km, 7 ≈ 150 m, 8 ≈ 38 m (at the equator).
  - Pick a cell size near your typical search radius, query cell + neighbours, filter by exact distance, rank, return top-k (heap).
  - Store the cell id as an indexed column; refresh moving-object cells on each location ping.
- **Relevance to Sam**
  - Place dedup across GeoNames/OSM/supplier feeds: use geohash/H3 cell as a **blocking key** (with neighbour cells to avoid boundary misses), then fuzzy-compare names only within the block. This turns O(n²) into near-linear work on millions of rows.
  - "Hotels/tours near this landmark" and "nearest airport/ferry terminal" lookups for Trameter: H3 or geohash bucket + haversine filter, or PostGIS GiST / DuckDB spatial R-tree for the exact step.
  - Car Park Pulse and density analyses: H3 hex aggregation is the standard way to bin points.
  - Travel-time distance is not straight-line distance; spatial index finds candidates, then routing (Dijkstra/OSRM) ranks them.

## Jacob Sorber — The Trie Data Structure (Prefix Tree) (https://www.youtube.com/watch?v=3CbFFVHQrk4)
**A trie stores a set of strings as a tree of symbols: lookup/insert cost depends on the key's length, not on how many keys are stored, and a DFS yields keys in sorted order.**

- **Mental model / first principles**
  - "A tree and a lookup table had a baby": each node is one symbol position; its children are the possible next symbols, indexed directly like a lookup table. Name comes from re*trie*val (Fredkin, 1960); also called prefix tree or digital tree.
  - Works on any symbol sequence: ASCII chars, bytes, bits, tokens.
  - Keys sharing a prefix share the path, so prefix questions ("all words starting with `ca`") are natural.
- **Mechanisms**
  - Node = `terminal` flag + array of child pointers. The node's own character is *not stored*; it is implied by which slot in the parent points to it.
  - Terminal flag is essential: without it you cannot tell "cat" (a word) from "cat" as merely the prefix of "cattle".
  - Child table sized 256 (one per byte value) in the demo: O(1) child lookup with no bounds checks; trades space for speed. Smaller alphabets (letters/digits) save memory but need input validation.
  - C details: cast input to `unsigned char` so bytes > 127 never become negative array indexes; pass `TrieNode**` root so insert can create the root when the trie is empty.
  - *Insert*: walk the string; for each symbol, create the child if null, then step into it. At the end: if the node is already terminal, return false (duplicate); else mark terminal, return true.
  - *Search*: walk symbols; missing child -> absent; at end check terminal.
  - *Print all*: recursive DFS carrying the prefix built so far; when a node is terminal, emit the prefix, but **keep recursing** (a terminal node can still have children). Visiting children in slot order yields lexicographic (byte) order.
  - Compressed variant (one node holds a substring, i.e. radix/Patricia tree) gives far fewer nodes; more complex, left as an exercise. Search and delete were deferred to a follow-up video.
- **Decisions & trade-offs**
  - Trie vs hash set: both O(L) for exact lookups (hashing also reads the whole key). Trie wins when you need prefix queries, sorted iteration, or longest-prefix match; hash set wins on memory and simplicity for exact membership.
  - Trie vs sorted array/B-tree with binary search: sorted array + prefix range scan (`>= 'ca'` and `< 'cb'`) is very compact and often good enough for autocomplete over static vocabularies.
  - Memory: a 256-pointer node is ~2 KB on 64-bit; millions of nodes become gigabytes. Use radix trees, child maps/sorted child lists, double-array tries, or FSTs (finite-state transducers, as Lucene/Elasticsearch use for term dictionaries) at scale.
  - (Gaurav Sen's Bloom-filter video makes the same practical point: tries look great on paper but are often slower in practice due to pointer chasing and poor cache use.)
- **Rules of thumb**
  - Always have an explicit end-of-key marker (flag or sentinel child).
  - Normalise input before insertion (case-fold, Unicode NFKC, strip accents as needed) or "São Paulo" and "Sao Paulo" become separate paths.
  - Test with out-of-order inputs to prove sorting works; actively try to break your code.
  - For autocomplete, store at each node (or precompute) the top-k completions by popularity so you do not DFS an entire subtree per keystroke.
- **Failure modes / gotchas**
  - Signed `char` producing negative indexes (C-specific but a classic memory bug).
  - Returning early at a terminal node during traversal and missing longer words.
  - Memory blow-up from wide fixed-size child arrays on sparse alphabets (Unicode).
  - Deleting a key must clear the terminal flag and prune now-childless, non-terminal nodes upward.
- **Relevance to Sam**
  - Destination/hotel/airport autocomplete in Trameter: trie or FST over normalised names and alternate names (GeoNames `alternatenames`), with per-node top-k by population/popularity to rank suggestions. For multi-word and typo-tolerant matching, pair with n-gram indexes or a search engine (Elasticsearch/OpenSearch completion suggester, Typesense, Meilisearch).
  - Longest-prefix matching: phone country codes, IATA/ICAO code lookups, URL routing in the Drive Button pipeline.
  - Dedup: grouping place names that share long normalised prefixes is a cheap blocking signal.

## Victor Sanches Portella — The Algorithm with the Best Name - HyperLogLog Explained (https://www.youtube.com/watch?v=2PlrMCiUN_s)
**HyperLogLog estimates the number of distinct items in a stream with ~2 KB of memory (about 2% error at a billion), by hashing items and tracking the longest run of leading zeros across many buckets.**

- **Mental model / first principles**
  - Counting total events is trivial; counting *unique* ones exactly needs a set of everything seen: memory grows with the number of distinct items (teacher's toy figure: ~1 GB for a billion visitors at 1 byte each; real IDs are far bigger) and every event needs a membership check.
  - Trade exactness for memory: an estimate in O(log log n) bits per counter. Memory is effectively constant whether you count one or a billion.
  - Randomness via hashing: a good hash turns each item into a pseudo-random bit string; duplicates map to the identical string, so they cannot change the statistics. De-duplication is automatic.
- **Mechanisms**
  - Coin-flip intuition: a run of exactly L heads then a tail has probability 1/2^{L+1}. If the longest leading-zero run you have seen is L, you have probably seen about 2^{L+1} distinct strings.
  - Storing L needs only log(log n) bits, since L <= log n. Hence "LogLog".
  - Problems with one counter: estimates only powers of two, and one lucky early hash with many zeros ruins it (high variance).
  - Fix: many counters (buckets/registers). Use the first few hash bits to pick a bucket (stochastic averaging, avoids needing many independent hash functions), and run the leading-zeros counter on the remaining bits.
  - *LogLog*: estimate = 2^(arithmetic mean of bucket maxima) times a bias-correction constant.
  - *SuperLogLog*: drop the outlier buckets, average the lowest ~70%.
  - *HyperLogLog*: combine buckets with the **harmonic mean**, which is naturally robust to a few large outliers. Result: about 2% error at ~1 billion with < 2 KB, with high probability.
  - Used widely: Reddit post view counts, Facebook databases, Google internal systems.
- **Decisions & trade-offs**
  - Accuracy is set by the number of registers m: standard error ≈ 1.04/√m. (note: not in the video, but the key sizing rule. Redis PFCOUNT uses m = 16384 registers in 12 KB for ~0.81% error.)
  - HLL sketches are **mergeable**: union of two sketches = element-wise max of registers. So you can compute per-day/per-region sketches and combine them for any range without re-reading raw data. Intersections are possible only indirectly (inclusion-exclusion), with poor accuracy for small overlaps.
  - Exact COUNT(DISTINCT) vs HLL: exact when the number is billed/audited or small; HLL for dashboards, analytics, large-scale monitoring.
  - (note: production variants such as HyperLogLog++ (Google) add bias correction and sparse/linear-counting mode for small cardinalities, where raw HLL is inaccurate; use library implementations, not a hand-rolled one.)
- **Rules of thumb**
  - Hash quality is everything; use a 64-bit well-mixed hash (xxHash, Murmur3).
  - Keep sketches per time bucket and merge; never try to "subtract" sketches.
  - Expect ~1–2% error; do not show HLL counts as exact numbers in billing or contracts.
- **Failure modes / gotchas**
  - Tiny cardinalities with plain HLL are badly biased (use the small-range correction).
  - Correlated or poor hashes inflate counts.
  - Mixing sketches built with different precision or hash seeds cannot be merged.
- **Relevance to Sam**
  - Trameter analytics: unique searchers per destination per day, unique users clicking Drive Button links per article, unique visitors per creator campaign for Riselist reporting, all at near-zero memory and mergeable across days/regions. DuckDB `approx_count_distinct`, BigQuery `APPROX_COUNT_DISTINCT`/HLL_COUNT, Postgres `postgresql-hll`, Redis PFADD/PFCOUNT, ClickHouse `uniq`.
  - Data profiling of huge location files: approximate distinct counts of names, geohash cells or supplier IDs per column to spot duplicates and cardinality issues quickly before exact processing.

## ByteByteGo — Consistent Hashing | Algorithms You Should Know #1 (https://www.youtube.com/watch?v=UF9Iqmg94tk)
**Place both servers and keys on a hash ring so that adding or removing a server moves only ~1/n of the keys, and use many virtual nodes per server to even out load.**

- **Mental model / first principles**
  - Horizontal scaling spreads data over many machines; to get predictable performance the spread must be even.
  - Simple hashing: `server = hash(key) % N` (hash with MD5/MurmurHash). Even and stable *while N is fixed*.
  - The flaw: change N (a server dies, or you add one) and almost every key's `% N` result changes, not just the keys on the affected server. Example: 4 servers -> 3 and most of 8 keys move. Result: a storm of cache misses and mass data movement. Same root cause as hash-table resizing in Nic Barker's video.
  - Goal of consistent hashing: when membership changes, almost all keys stay put.
- **Mechanisms**
  - Hash servers (by name or IP) and keys with the *same* hash function into the same range; join the ends of the range into a ring.
  - A key belongs to the first server found walking clockwise from the key's position.
  - Add server s4 just before s0: only keys between s4's predecessor and s4 move (in the example only k0). Remove s1: only s1's keys move to its clockwise successor (k1 -> s2). Expected moved fraction ≈ 1/n.
  - Lookup implementation: sorted array of server positions + binary search for the first position >= hash(key), wrapping to index 0.
  - Problem: n random points rarely split a ring evenly; one server may get a huge arc and most keys. Removing a server doubles its neighbour's arc.
  - **Virtual nodes**: each physical server is placed at many points (s0_0, s0_1, s0_2...). More vnodes -> smoother balance, and a failed server's load spreads over many servers rather than dumping on one neighbour. Cost: more metadata. Vnode count can also be weighted by server capacity.
- **Decisions & trade-offs**
  - Modulo hashing: fine for fixed-size clusters and in-process sharding.
  - Consistent hashing: dynamic membership (caches, partitioned stores). Real users: DynamoDB and Cassandra (partitioning, minimal movement on rebalancing), Akamai CDN (spreading content across edge servers), Discord, Google's load balancer (keeping persistent connections stable when a backend dies).
  - Number of vnodes: balance vs metadata size and lookup table size (typically 100–256 per node).
  - (note: alternatives worth knowing in 2026: rendezvous/highest-random-weight hashing (no ring, O(n) per lookup, excellent balance), Google's jump consistent hash (no memory, but servers must be numbered and only removed from the end), and Maglev hashing for load balancers. Also, many modern databases (e.g. CockroachDB, TiDB, Spanner) use range partitioning with automatic splitting instead of hash rings, because it preserves key order for range scans.)
- **Rules of thumb**
  - Never shard on `% N` if N will ever change and remapping is expensive.
  - Use vnodes; replicate each key to the next R distinct physical servers clockwise for fault tolerance (Dynamo style).
  - Hot keys are not solved by consistent hashing; a single celebrity key still lands on one server (add key-splitting or caching).
- **Failure modes / gotchas**
  - Uneven arcs without vnodes -> one overloaded node.
  - Cascading failure: dead node's whole load goes to one neighbour, which then fails too (vnodes mitigate).
  - Clients with different views of membership route the same key to different servers; membership must be consistently propagated.
- **Relevance to Sam**
  - Scaling Trameter's caches (supplier availability/pricing responses) across multiple Redis/memcached nodes: client-side consistent hashing keeps hit rate when a node is added or lost.
  - Parallel processing of millions of location rows across workers: partition by a stable hash of the blocking key (e.g. geohash prefix) so related records always meet on the same worker, and adding workers moves only a fraction of partitions.
  - Sticky routing of user sessions or conversational-agent state to the same backend instance.
