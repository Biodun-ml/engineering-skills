# db-b — cross-cutting principles

1. **The planner is cost-based and statistics-driven, and garbage in means garbage out.** Every plan choice (scan, join order, join method) comes from estimated row counts. Most bad plans trace back to bad estimates. [floy; Fittl]
2. **Compare estimated vs actual rows first.** `EXPLAIN (ANALYZE, BUFFERS)` is the main diagnostic tool, and a large gap between estimated and actual rows is the first red flag. Re-time the bare query too, because instrumentation adds overhead. [floy; Fittl]
3. **Postgres never self-corrects.** It keeps running a bad plan as data grows, does not re-plan mid-query and does not learn from past executions. Humans close the loop with stats, indexes, config and query rewrites, then ship the fix through a migration. [Fittl]
4. **Selectivities multiply because columns are assumed independent.** Correlated columns (brand/model, ZIP/state, country/admin1) get underestimated by 10x or more. Fix with `CREATE STATISTICS (dependencies, ndistinct, mcv)`, raise per-column statistics targets on both sides of a join, and always run `ANALYZE` afterwards. [floy; Fittl]
5. **Tune the cost constants to the hardware.** The defaults (`random_page_cost` = 4) assume spinning disks. On SSD or RAM-resident data, set it to about 1.1 and set `effective_cache_size`, or the planner wrongly prefers seq scans. Change one thing at a time and watch other queries for regressions. Disabling plan nodes (`enable_*`) is for diagnosis only, never for prod. [floy]
6. **The right plan depends on the parameter values.** The same SQL legitimately gets different plans for different values. Debugging with one sample value or an added `LIMIT` can mislead you. [floy; Fittl]
7. **Low selectivity → seq scan; high selectivity → index or bitmap scan.** A bitmap heap scan collects TIDs, sorts them by page and reads each heap page once, which avoids random I/O from an unclustered index. [floy; Pavlo]
8. **A parameterized index scan only exists on the inner side of a nested loop.** It is great when the outer side is small and disastrous when the outer estimate is wrong. In multi-tenant schemas, repeat the tenant filter on every joined table so other join methods stay available. [Fittl]
9. **The B+tree is the default index.** It has high fan-out (height 3–4), and its sorted, linked leaves serve equality, range, ORDER BY and leading-prefix lookups. Hash indexes serve full-key equality only. Order composite index columns as: equality columns first, then range/sort columns. [Pavlo]
10. **Heap order is not key order in Postgres.** MVCC writes new row versions wherever there is free space. Physical correlation decays unless you insert in key order (identity/UUIDv7) or re-cluster. Random UUIDv4 keys scatter inserts across the B+tree. [floy; Pavlo]
11. **Bulk load, then index.** Load with `COPY` into an index-free table, then `CREATE INDEX` (a sorted, bottom-up, packed build). Run `ANALYZE` after every bulk load. [Pavlo; floy]
12. **Store atomic, natively-typed, in-domain values.** Avoid composite strings, dates as text, sentinel or "unknown" codes, images in the DB, and JSON for fields you filter or join on. Decompose values: an atomic value becomes a typed column, a dictionary becomes columns, a list becomes a child table. [Halperin]
13. **No multi-entity or repeating-group tables.** Alternating NULL columns, or `exam1..exam3` / `teacher, assistant` columns, mean the table needs a subtype or child table. Sparse columns hurt estimates, bloat indexes, widen lock contention and spread NULL logic through the app. [Halperin]
14. **Keys should be meaningful or at least stable, compact and globally unambiguous.** Use authority-issued natural keys for small stable domains (ISO country/currency codes, GeoNames id). Otherwise, the pragmatic 2026 default is a surrogate PK (`bigint identity` or UUIDv7) **plus** a UNIQUE constraint on the natural key. Environment-local sequences collide when you merge or copy data across systems. [Halperin, with correction]
15. **Price each schema change before you commit to it.** Adding a nullable column is near free. Dropping tables or columns, and changing FK-involved or narrowed types, cascade. All DDL goes through versioned migrations in CI, never hand edits in prod. [Halperin]
16. **ORMs are good for pooling and type mapping, and bad as a repository abstraction.** Used that way they produce N+1/chatty or chunky queries plus change-tracking complexity. Find N+1 with traces; find slow single queries with EXPLAIN. [Halperin; Fittl]
17. **Write-heavy workloads trade read cost for buffered writes.** Examples are LSM trees and B^ε/fractal trees with per-node modification logs. In Postgres, keep hot-updated columns out of indexes (to preserve HOT updates) and lower `fillfactor` on churny tables. [Pavlo]
18. **Instrument before you need it.** Turn on `pg_stat_statements`, `auto_explain` (with a duration threshold, analyze, buffers) and `track_io_timing`. Use a plan visualiser (PEV2, pganalyze) for complex plans. EXPLAIN only shows the winning plan. [floy; Fittl]

## floy (GPN, media.ccc.de) — Introduction to Postgres Query Planning (https://www.youtube.com/watch?v=k9AAkbII3Pg)
**SQL says *what*; the planner picks *how* by enumerating equivalent plans (proved safe by relational algebra) and choosing the lowest estimated cost, and the estimate is only as good as its statistics and cost constants.**

- **Mental models / first principles**
  - Relational algebra is the correctness contract: projection (pi) = SQL `SELECT` column list; selection (sigma) = SQL `WHERE` (confusing naming); theta-join = `JOIN ... ON`. A query is an expression tree, data flowing leaves to root. The "naive" order (tables -> joins -> filter -> project) is always correct; every optimisation is a rewrite that must give the same result.
  - Two always-good rewrites: (1) **project early** (drop unused columns as soon as possible, but keep columns that later filters/joins need); (2) **push selections down** (split `A AND B` into separate filters and apply each right above the table it references, so the join sees fewer rows and the filter can use an index).
  - Other choices (join order, join algorithm — nested loop vs hash etc., index vs not, parallel workers) have no universally-right answer: they depend on table sizes, filter selectivity and the actual data. That is why a cost-based planner exists.
- **Mechanisms**
  - `EXPLAIN` shows the chosen plan without running it (fast). `EXPLAIN ANALYZE` runs it and adds actual rows and per-node timing (results not returned). In Postgres one node often fuses scan + filter + projection (e.g. a Seq Scan with a Filter and an Output list).
  - **Statistics**: gathered by `ANALYZE` or by autovacuum's auto-analyze. Visible in `pg_stats` per column: `null_frac`, `n_distinct`, `most_common_vals` + `most_common_freqs`. For equality on an MCV the planner reads the frequency directly; for a non-MCV value it knows the value is rarer than the least common MCV, giving an upper bound.
  - **Storage**: tables live in ~1 GB segment files of 8 KB pages; each page holds a header, item pointers and tuples. Because of MVCC an UPDATE writes a new row version wherever there is space and marks the old one dead, so physical row order is effectively random — never assume heap order = PK order.
  - **Bitmap index scan -> bitmap heap scan**: index scan builds an in-memory bitmap (one bit per heap page) of pages containing matches; heap scan visits those pages in physical order and re-filters every row in the page with the "Recheck Cond" (it knows the page, not the slot, in lossy mode).
  - **Cost model** (arbitrary units, lower wins): seq scan ≈ pages × `seq_page_cost` + rows × `cpu_tuple_cost`. Index paths add `random_page_cost`, set higher than seq cost (default 4 vs 1) on the assumption of spinning disks. Demo: `num_foos = 0` (25% of rows) -> bitmap index scan; `num_foos > 0` (75%) -> seq scan cost 1790 vs forced bitmap plan 2330 — yet the index plan was actually faster on the speaker's laptop. The model was wrong for SSD/RAM-resident data.
- **Decisions & trade-offs**
  - Low selectivity predicates (matching a large share of the table) favour seq scans; high selectivity favours index/bitmap. The crossover point depends on `random_page_cost`.
  - Planning time is itself latency: for complex many-join queries the planner cannot try everything (note: Postgres switches to the genetic optimizer, GEQO, beyond `geqo_threshold` = 12 FROM items and stops reordering explicit joins beyond `join_collapse_limit` = 8).
  - Correlated columns: the planner assumes column independence and multiplies selectivities (brand=Ford 10% × model=Focus 1% -> 0.1% estimated vs 1% actual: 10x underestimate). Fixes: `CREATE STATISTICS ... (dependencies, ndistinct, mcv)` (multivariate stats), or normalise the dependent pair into its own table.
- **Rules of thumb / checklist for a slow query**
  1. `EXPLAIN ANALYZE` (add `BUFFERS`); look for big gaps between estimated and actual rows — the classic root cause of bad join choices.
  2. Is it ignoring an index you expected? Is one missing?
  3. For diagnosis only, disable node types (`SET enable_seqscan = off` etc.) and compare costs to learn *why* the planner rejected a path. Never ship this to prod.
  4. Tune cost constants to the hardware (SSD/NVMe or fully cached: `random_page_cost` ~1.1–1.5; set `effective_cache_size`), step by step, measuring other queries for regressions. Raise `work_mem` if sorts/hashes spill to disk (defaults are very conservative).
  5. Use a plan visualiser (speaker used PEV2) for complex plans.
- **Failure modes & gotchas**
  - Plans depend on parameter values: `> 0` and `> 3` can produce different plans; one EXPLAIN of one value is not the whole story (and generic vs custom plans for prepared statements make this worse).
  - Adding `LIMIT` while debugging changes the plan (planner optimises for first-N rows), so you may debug the wrong plan.
  - Stats only refresh on ANALYZE/auto-analyze, so after bulk loads estimates are stale until you run `ANALYZE`.
  - EXPLAIN only shows the winning plan, not the rejected ones. To capture plans of slow production queries use `auto_explain` with `log_min_duration` (the speaker was vague; this is the mechanism).
  - Subqueries are mostly transparent: the planner can pull them up and push conditions across them; CTEs are inlined since PG12 unless `MATERIALIZED`.
- **Relevance to Sam**
  - GeoNames 6M-row master locations: after each bulk load run `ANALYZE`; `country_code` + `admin1_code` + `feature_code` are strongly correlated — create extended statistics on them or estimates will be off by orders of magnitude and joins to suppliers will pick nested loops wrongly. Queries like `feature_class = 'P'` match a large share of rows -> expect a seq scan, that's fine; a filter on a rare `feature_code` should use an index.
  - Trameter supplier/booking tables (Viator, RateHawk): status columns are heavily skewed (most bookings "confirmed"); a query for "pending" should hit a partial index, while "confirmed" will seq scan. Check plans with realistic parameter values, not one sample.
  - Managed Postgres on SSD: set `random_page_cost` ≈ 1.1 and `effective_cache_size` to ~50–75% of RAM; enable `pg_stat_statements` + `auto_explain` from day one on Tereka and Riselist so slow-plan evidence exists before incidents.

## Nuri Halperin (NDC Oslo 2023) — Design Good Schemas, Get a Better Database (https://www.youtube.com/watch?v=iDWwoz9ZUzw)
**Design the schema for the long run: model the real business, store atomic, correctly-typed, in-domain values, separate different entities, pick meaningful keys, and make every DDL change a versioned script — because schema regret is paid for in joins, NULL logic, downtime and migrations for years.**

- **Mental models / first principles**
  - "Good" = (1) solves a real business problem (not internal pressure or speculative features), (2) easy to reason about for your future self and team, (3) change-tolerant with minimal impact.
  - **Model vs schema**: the model is the slice of the real world you care about (a catalog item has a name, weight); the schema implements it in the engine's language (weight -> `numeric` grams). Design is the translation. Domains (e.g. countries = ISO-2 `char(2)`) are value universes; enforce them with `CREATE DOMAIN`, CHECK constraints or lookup tables.
  - **Cost-of-change map** — think about it at design time: create table ≈ free; drop table = cost grows with how many FKs/dependents; add nullable column ≈ free (backfilling a huge table costs more); touching columns in FKs/constraints = cascading work; drop column ≈ like dropping a dependent table; type change: widening is cheap and safe, changing kind (text->int) or narrowing breaks consumers and can silently lose precision.
  - The physical layer (partitioning, index strategy, clustering) can vastly improve or kill performance; learn your specific engine.
- **The seven errors and their fixes**
  1. **Opaque / wrong data types**: composite strings (full name when you must sort by surname), blobs, binary images (store files in object storage, keep a pointer), JSON/XML the DB can't reason about, dates stored as strings. Use native types (`timestamptz`, `date`, numeric). Decomposition algorithm: is the value atomic? -> native type. Is it a set of key/value properties? -> each key becomes a typed column, recurse on each value. Is it a list? -> child table with FK to parent.
  2. **Non-domain values**: sentinel values (country code 0) or NULL meaning "unknown" spread special-case logic everywhere. Keep columns within their domain; model absence explicitly.
  3. **Multi-entity tables**: one table holding several kinds (shirt rows with `letter_size`, trouser rows with `numeric_size`; columns NULL in alternating patterns). Fix: base table + per-subtype tables (1:1 by key), join/view when a flat shape is needed.
  4. **Abnormal (un-normalised) form**: `exam1, exam2, exam3`, `teacher, assistant` columns. Symptoms: fixed cardinality, sparse NULL columns, duplicated data that drifts, baked-in predictions about the future. Costs: worse estimates for the planner, bloated indexes on mostly-NULL columns, wider lock contention (every change hits the hot table), queries branching on NULL meanings. Fix: child tables (`exam_score`, `course_staff`).
  5. **Meaningless keys** — his taxonomy: natural key (observable in the real world or issued by an authority, e.g. ISO country code, username, SKU you issue), artificial key (real but foreign to the entity), exposed locator (identity/sequence/UUID visible to apps), internal surrogate (row/block id; never use, e.g. Postgres `ctid`). Meaningless keys force a join for every human-readable answer, need extra FK indexes, drift between environments and collide when merging data from systems; sequential keys can cause right-edge insert hotspots.
  6. **ORM as repository**: tables aren't classes; ORMs generate chatty (N+1) or chunky (load everything) queries, push change-tracking and optimistic-concurrency complexity, and lock the schema to generated classes. Keep: connection pooling and row-to-type mapping. Prefer the driver directly for procedures/complex SQL.
  7. **Ad-hoc DDL**: hand-applied changes are unrepeatable and unauditable. Use migration tools (Flyway, Liquibase; in Python, Alembic, sqitch) stored in git and run in CI/CD with rollback.
- **Decisions & trade-offs**
  - Primary key wish-list: familiar (meaningful), *stable* (rarely changes, not necessarily immutable — changing it is a transactional delete+insert with cascades), compact and simple (avoid wide composite keys). If no authority exists, *become the authority* and issue your own meaningful code (like a SKU).
  - (note: his "natural keys wherever possible" stance is contested. Mainstream practice in 2026, especially in Postgres, is a compact surrogate PK (`bigint identity` or UUIDv7, now native as `uuidv7()` in PG18) **plus** a UNIQUE constraint on the natural key. Natural keys do change (emails, renamed countries, supplier codes being reissued), and cascading updates across a large FK graph are a production incident. Use natural keys for small, stable, authority-issued domains like ISO country/currency codes; otherwise surrogate + unique natural key. The "clustered index hotspot" point is SQL Server-specific; Postgres heaps don't cluster by PK, and the B-tree right-edge is generally beneficial for Postgres inserts. Random UUIDv4 hurts locality; v7 fixes it.)
  - JSON: he rejects it in relational DBs outright (note: Postgres `jsonb` + GIN indexes is a legitimate choice for genuinely schemaless, rarely-filtered payloads such as raw supplier responses; promote anything you filter, join or aggregate into typed columns).
- **Rules of thumb / checklist**
  - Before adding a column ask: is it atomic, typed natively, always inside its domain, and true for every row of this table? If it's NULL for a whole subtype, it belongs in a subtype table.
  - Never store dates/money/amounts as text; never store images in the DB.
  - Every FK column gets an index (Postgres does not create one automatically).
  - Estimate "what if this changes?" against the cost-of-change map before committing.
  - All DDL goes through versioned migrations; no console edits in prod.
- **Failure modes described**
  - EAV schema regretted "wholeheartedly": every query an uphill battle.
  - Copying prod data back to UAT caused key collisions and drift because of environment-local sequences; cross-system IDs that meant different rows in another system.
  - ORM: fine in week one, fought for five years afterwards.
- **Relevance to Sam**
  - Trameter supplier tables: Viator, RateHawk and Coras products differ — avoid one `product` table with dozens of supplier-specific NULL columns; use a common `product` core + `product_viator`/`product_ratehawk` extension tables (or keep raw payload in `jsonb` and promote filterable fields). Natural key for supplier rows = `(supplier, supplier_product_code)` with a UNIQUE constraint; internal `bigint` PK for joins.
  - GeoNames: `geonameid` is a real authority-issued key — use it. Country = ISO-2 `char(2)` with a FK/CHECK; `admin1_code` as text tied to country. Don't store "unknown" as `''` or `00`.
  - Tereka ledger: money as `numeric`/integer minor units with a `currency char(3)` domain, never float or text; transactions as rows in a child table, never `month1..month12` columns.
  - Riselist campaigns: posts/metrics per creator as child rows, not `post1_views, post2_views`.
  - Use Alembic/sqitch migrations in CI for all of them.

## Lukas Fittl (pganalyze, North Bay Python 2024) — How to optimize Postgres queries for Python developers (https://www.youtube.com/watch?v=9Sg3ozDoZRA)
**Query tuning is a loop — get the real SQL, EXPLAIN (ANALYZE, BUFFERS), form a thesis from a mental model of costs/selectivity/join order, test, then ship via migration — and the planner will keep doing the wrong thing forever until a human intervenes.**

- **Mental models / first principles**
  - The planner's job is "fuzzy" (Tom Lane): find a *good* plan quickly and cheaply, while staying extensible (pgvector's IVFFlat/HNSW indexes plug in their own cost functions). It does **not** enumerate every plan, does **not** re-plan when its expectations are wrong mid-query, and does **not** learn from past execution times. The feedback loop is you.
  - Garbage in, garbage out: costs drive every choice, and selectivity estimates drive costs. Selectivity is "the hard part".
  - Two classes of slowness: N+1 (many fast queries — find with APM/traces, not EXPLAIN) vs a genuinely slow query (his Honeycomb example: ~25 s of a 30 s request in one query) — the subject here.
- **Mechanisms**
  - Plan output: each node shows `cost=startup..total`, `rows`, `width`. Costs are **cumulative including children**; subtract child costs to find the expensive node (Gather 97366 over a Parallel Seq Scan 96366 -> the scan is the cost). Total cost is what the planner minimises. Width matters: vector embeddings make rows very wide.
  - Cost is an arbitrary currency to compare paths. Seq scan ≈ `seq_page_cost` (1.0) × pages (+ CPU per tuple). Index cost functions vary per access method.
  - `EXPLAIN ANALYZE` adds actual time/rows and "Rows Removed by Filter" (a large number there on a seq scan = missing index). `BUFFERS` adds shared hit/read pages and I/O timing (with `track_io_timing` on); in his example 95 ms of 307 ms was I/O. Most production slow queries he sees are I/O bound. (note: since PostgreSQL 18, `EXPLAIN ANALYZE` includes BUFFERS by default.)
  - Buffer "hit" counts can double-count: re-visiting the same page counts again, so millions of hits ≠ that many bytes loaded. Large buffer counts relative to rows returned also reveal table bloat/dead rows.
  - EXPLAIN ANALYZE has overhead (timing instrumentation): a `count(*)` took 340 ms bare, ~2x with all options. Re-time the plain query.
  - **Selectivities multiply** across ANDed predicates -> tiny estimates when columns are correlated (functional dependency). Example: almost all US ZIP codes sit in one state (he says only ~41 cross state lines), so `state='CA' AND zip='94116'` is underestimated. Fix: `CREATE STATISTICS s (dependencies) ON zip, state FROM t; ANALYZE t;` — Postgres never creates these automatically.
  - Join row estimates use MCV lists from **both** sides; raise `ALTER TABLE ... ALTER COLUMN ... SET STATISTICS n` (default target 100) on both joined columns, then ANALYZE.
  - **Join planning**: for each base relation the planner keeps its cheapest path plus *parameterized* paths. Three coupled choices: scan method (seq/index/bitmap), join order (n! possibilities; exhaustive DP below 12 relations, GEQO at `geqo_threshold` = 12 and above, which he finds usually poor), join method (nested loop / hash / merge). Join order is directional (`(A B) C` ≠ `(B A) C`). The same query can get very different join orders just because parameter values change selectivity.
  - **Parameterized index scan**: inner side of a nested loop does an index lookup per outer row using the outer row's value (`Index Cond: t2.t1_id = t1.id`). Only possible with nested loops and only on the inner side — so needing it constrains join order and method. Great when the outer side is small; disastrous when the outer estimate is wrong and it's actually huge.
- **Decisions & trade-offs**
  - Hash join (scan both independently, hash one) vs nested loop + parameterized index scan: the right choice flips with outer-row count, which is why bad row estimates create bad joins.
  - Extended stats/raised targets cost ANALYZE time and catalog space; apply them where estimates are measurably off.
- **Rules of thumb — his five tips**
  1. Large slow seq scan -> it's an indexing problem; add the right index (tiny tables don't need one; the planner may ignore it anyway).
  2. Always `EXPLAIN (ANALYZE, BUFFERS)`; interpret hit counts carefully.
  3. Row estimates off + bad plan -> `CREATE STATISTICS` or raise the statistics target, then **run ANALYZE**.
  4. Multi-tenant schemas: repeat the tenant filter on every joined table (`a.customer_id = 123 AND b.customer_id = 123`), not just one; otherwise the planner is pushed into a parameterized nested loop and can't use other join types or per-table indexes.
  5. Query optimisation is a team sport: application engineers know the access patterns; don't dump everything on an overwhelmed DBA/SRE team.
  - Process: capture the real SQL (slow-query log / traces), benchmark, hypothesise, change (config/index), re-measure, then make it permanent through a tested migration.
- **Failure modes**
  - Postgres silently keeps executing a bad plan as data grows; no self-correction.
  - Correlated predicates and thin MCV lists produce under-estimates -> nested loops over far more rows than expected.
- **Relevance to Sam**
  - Riselist (agency -> campaigns -> creators -> posts) and any Tereka multi-user tables: carry `tenant_id/user_id` on child tables and filter on it in every joined table; lead composite indexes with it.
  - GeoNames: `CREATE STATISTICS (dependencies, mcv) ON country_code, admin1_code, feature_code` and raise the statistics target on `country_code`/`feature_code` (skewed: a few countries dominate 6M rows).
  - Trameter booking searches joining supplier products to locations: watch for nested loop + parameterized index scans with estimated rows=1 but actual thousands — the classic sign that stats are wrong.
  - Install pganalyze or at least `pg_stat_statements` + `auto_explain` with `log_analyze`/`log_buffers` on production; enable `track_io_timing`.

## Andy Pavlo (CMU 15-445, Fall 2024) — #08 Tree Indexes: B+Trees (https://www.youtube.com/watch?v=scUtG_6M_lU)
**The B+tree is a high-fanout, always-balanced, sorted tree whose leaves form a linked list: guideposts in inner nodes route you down in ~3–4 page reads, then you scan leaves sequentially. That makes it the default index for point *and* range access, and nearly every real-world optimisation is about page size, compression, duplicates and write cost.**

- **Mental models / first principles**
  - Index = sorted, auxiliary copy of a subset of columns that locates tuples. Filter (e.g. Bloom) = only answers "maybe present / definitely absent", not where. Both must stay in sync with the table (no false negatives).
  - Hash index: O(1) average, but equality on the *full* key only. B+tree: O(log n) with fan-out in the hundreds (8 KB page of 64-bit key/pointer pairs), so height is typically 3, rarely 5 — and it supports ranges, prefixes, ordering.
  - **B-tree vs B+tree**: B-trees store values in inner nodes too (each key appears once, more space-efficient, occasional early hit). B+trees keep values only in leaves; inner keys are mere separators that can be stale or abbreviated. Win: a range scan descends once and then walks leaves sequentially without bouncing up and down.
  - The leaf level is "just a linked list"; the tree is scaffolding to jump into it. Lehman–Yao **B-link tree** (1981) adds sibling pointers (also on inner levels) to make concurrent splits safe; Postgres's nbtree is explicitly a Lehman–Yao implementation with doubly-linked leaves. Traversal only goes top-down (no parent pointers), avoiding latch deadlocks.
- **Mechanisms**
  - Node = header (level, free slots, prev/next page ids) + sorted key array + value array. Storing keys contiguously separate from values is better (binary search over packed keys, column-store-like).
  - Leaf values: either a record id (page, slot) — Postgres, most systems — or the tuple itself (index-organized: MySQL InnoDB, SQLite always; Oracle/SQL Server optional). In index-organized systems secondary indexes store the **primary key**, so a secondary lookup = two tree descents (and a wide PK bloats every secondary index).
  - **Insert**: descend; if leaf full, split in half, push the new leaf's smallest key up as separator; recurse if the parent is full; splitting the root adds a level. **Delete**: remove; if under half-full, borrow from a sibling with the same parent (update separator), else merge and remove a separator, recursively; can shrink height by one. Stale separators may stay — still correct.
  - Composite index (a,b,c) with per-column ASC/DESC and NULLS FIRST/LAST (Postgres default NULLS LAST for ASC). Supports full-key and **prefix** lookups (a; a,b). Non-prefix "skip scan" he says only Oracle/SQL Server do (note: outdated — MySQL 8.0.13+ has skip scan and PostgreSQL 18 (2025) added B-tree skip scan for omitted leading columns with few distinct values).
  - **Duplicates**: best practice is to append the record id to the key internally so every key is unique (Postgres does this since v12); overflow leaf chains are the alternative — avoid (skew -> long chains, breaks log n).
  - **Clustering**: heap is unordered, so a range scan via an unclustered index jumps randomly across heap pages (thrashing). Postgres `CLUSTER` sorts the heap once by an index but doesn't maintain it. Mitigation: collect TIDs, sort by page, then fetch each page once — Postgres's bitmap heap scan; bitmaps from multiple indexes can be AND/ORed.
- **Design choices & optimisations**
  - **Node size** tracks storage speed: ~512 B for in-memory, up to 1 MB+ for slow disks; DB2 lets you set page size per buffer pool. Postgres is fixed at 8 KB.
  - **Merge threshold**: relaxing "half-full" avoids split/merge thrash on insert/delete churn (why the code calls itself not strictly balanced). Inner and leaf nodes may differ in size.
  - **Variable-length keys**: pointers to keys (T-trees) are bad (fetch tuple per comparison); padding wastes space; the common answer is slotted-page style key storage inside the node, with overflow when needed.
  - **In-node search**: linear, SIMD linear (compare 4–16 keys per instruction with AVX), binary (sorted, standard); interpolation search is mostly academic.
  - **Compression**: prefix compression (shared leading bytes stored once); deduplication (store a repeated key once with a list of TIDs — Postgres added this; note: it shipped in PG13, 2020, not "two years ago"); suffix truncation in inner nodes (store only enough of the separator to route; Postgres does this since v12).
  - **Pointer swizzling**: cache raw memory addresses of hot pages (root, upper levels) to skip buffer-pool page-id lookups; requires pinning and careful eviction order.
  - **Bulk load**: drop indexes, load, then `CREATE INDEX`: sort keys, pack leaves (fully if read-mostly), build bottom-up — much faster than incremental inserts and can be parallel. Some engines build throwaway B+trees mid-query.
  - **Write-optimised B^ε / fractal trees**: per-node modification log absorbs inserts/deletes and flushes downward in batches (LSM-like); lookups must check logs top-down. Used by TokuDB (dead), SplinterDB (VMware). More complex; for write-heavy workloads.
- **Rules of thumb**
  - B+tree is almost always the right default for an ordered/point index; skip lists are a bad choice per Pavlo; tries can live inside B+tree nodes.
  - Put equality columns first in composite indexes, range/sort column last; the index serves any leading prefix.
  - Low-cardinality keys (zip, status) are fine thanks to TID-suffixing and deduplication.
  - For bulk loads, build indexes after loading (keep unique constraints if you need validation during load).
- **Failure modes / gotchas**
  - Unclustered range scans over large ranges cause random I/O; correlation between index order and heap order matters (Postgres tracks this as `pg_stats.correlation`).
  - Overflow chains for duplicates degrade to sequential scans.
  - Insert/delete churn at the half-full boundary causes split/merge thrash.
- **Relevance to Sam**
  - GeoNames 6M rows: load with `COPY` into an index-less table, then build indexes (raise `maintenance_work_mem`, parallel workers). Composite `(country_code, admin1_code, feature_code)` serves country-only and country+admin1 prefixes. Name search needs a different structure (trigram GIN), not B+tree prefix tricks beyond `text_pattern_ops` for left-anchored LIKE.
  - Time-ordered tables (Tereka ledger entries, Trameter bookings, Riselist metrics): ordered PKs (`bigint identity`/UUIDv7) append to the rightmost leaf and keep heap and index correlated; random UUIDv4 causes splits all over the tree, bloated indexes and poor cache locality.
  - Postgres secondary indexes point to heap TIDs, so updating an indexed column defeats HOT updates; keep frequently-updated columns (status, last_synced_at on supplier rows) out of indexes where possible, or set `fillfactor` < 100 on hot tables.
  - Range queries on booking dates that return many rows will use bitmap heap scans; a periodic `CLUSTER`/`pg_repack` by date can restore correlation for read-heavy historical tables.

