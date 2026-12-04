# db-a — cross-cutting principles

1. **An UPDATE is an INSERT of a new row version plus marking the old one expired.** Every write-path decision (indexes, fillfactor, batch updates, vacuum) follows from this. [Nasser; Momjian]
2. **Visibility = xmin/xmax checked against a snapshot.** READ COMMITTED takes a snapshot per statement, REPEATABLE READ/SERIALIZABLE one per transaction. Writes always act on the newest committed version. [Momjian; Nasser]
3. **Long transactions are a database-wide hazard.** They pin the xmin horizon, so dead tuples can't be cleaned, which causes bloat and slow scans. Keep transactions short, set idle_in_transaction_session_timeout, and run reports on replicas. [Nasser; Momjian]
4. **Protect HOT updates.** Don't index columns that change often, and leave page free space (fillfactor below 100) on update-heavy tables. Then updates reuse index entries and can be pruned per page without full VACUUM. [Momjian; Nasser (corrected)]
5. **Cleanup has layers:** per-page pruning on any access, VACUUM for index entries, item pointers, the free-space and visibility maps, and HOT chains. Tune autovacuum early because the defaults are too conservative for OLTP. [Momjian; Erdogan]
6. **Indexes are a storage-for-time trade, and the planner thinks in pages.** Each index adds write amplification, disk and RAM. Design each index for a named query, not for a column. [Maloney; Benita DjangoCon]
7. **Selectivity decides index use.** pg_stats (n_distinct, most-common-value frequencies) tells the planner when a seq scan is cheaper. Indexing a skewed boolean is mostly waste, while a partial index on the rare value is tiny (7 MB down to 232 KB). [Benita SQL Tricks]
8. **Partial indexes are the biggest cheap win:** for soft-deleted/hidden rows, rare statuses and mostly-NULL columns. Examples: 7 MB to 88 KB; about 20 GB saved in one real system. [Benita DjangoCon; Maloney]
9. **Composite index order:** equality columns first, then the range/sort column. The leftmost prefix serves shorter queries. The right composite removes sort steps, and including every needed column gives index-only scans (INCLUDE for non-key columns). [Maloney; Benita DjangoCon]
10. **Pick the index type for the data shape.** B-tree is the default. Use hash for equality on long, near-unique keys (smaller, crash-safe since PG10). Use GIN for multi-valued data (JSONB, arrays, full-text). Use BRIN for huge append-only, physically ordered columns (around 100x smaller). [Benita DjangoCon; Maloney]
11. **Correlation (physical vs logical order) matters.** It decides Index Scan vs Bitmap Scan and whether BRIN works at all. Load data sorted by your main range column. Fix after the fact with pg_repack (online) rather than CLUSTER (which blocks). [Benita SQL Tricks; Benita DjangoCon]
12. **Prefer derived stored columns to expression indexes** when you can compute the value at write time. Expression indexes only work when the query repeats the exact expression. [Benita DjangoCon; Maloney]
13. **Bulk-load discipline:** UNLOGGED staging table, then COPY sorted data, then build indexes and FKs, then ANALYZE, then swap. Load-then-constrain was about 6x faster. On live tables use NOT VALID + VALIDATE. [Benita SQL Tricks]
14. **Never rewrite rows that are already correct.** Every bulk UPDATE or upsert needs a WHERE / IS DISTINCT FROM guard. This cuts WAL, dead tuples and lock time. [Benita SQL Tricks]
15. **Production guardrails from day one:** a low default statement_timeout (for example 10 s, raised for named jobs), auto_explain for slow plans, EXPLAIN (ANALYZE, BUFFERS) habits, and named indexes. [Benita DjangoCon; Maloney]
16. **Random UUIDv4 keys destroy insert locality and correlation.** Use time-ordered UUIDv7 (RFC 9562; native uuidv7() in PG 18). [Benita SQL Tricks (updated)]
17. **Scale up, tune and partition before you shard.** Shard out when you're on the second-largest instance, vacuum is tuned but still struggling, or the cache hit ratio falls below 95-99%. [Erdogan]
18. **Model multi-tenant data hierarchically.** Put tenant_id in every key and index from the start. Shared tables scale best; database-per-tenant isolates best; schema-per-tenant blows up the catalog. Replicate small reference tables. Measure the size of your largest tenant (Zipf) to know how much sharding can gain you. [Erdogan]

---

## Hussein Nasser — you won't forget how postgres works after this (https://www.youtube.com/watch?v=q9jixKv4h2I)
**A Postgres table is an unordered heap of 8 KB pages holding row *versions* (tuples); indexes map keys to tuple IDs (ctid), and MVCC headers decide which version each transaction sees.**

- Mental models / first principles
  - Every table (and every index) is a file on disk that is conceptually an array of fixed-size pages, 8 KB by default (compile-time constant). Page N sits at a computable file offset, so Postgres can seek straight to it.
  - A "row" is really a tuple = one *version* of a row. Updates never overwrite in place; they write a new tuple and mark the old one as ended. This is the root of both Postgres's MVCC elegance and its bloat/vacuum problems.
  - The table storage is called the heap: rows live wherever there was free space, in no particular key order.
- Mechanisms
  - Inside a page, a line-pointer array (item IDs) points to the byte offset of each tuple. A tuple's physical address is the ctid = (page number, line-pointer index), e.g. (0,0), (1,5).
  - Large values may be moved out of line into a TOAST table, so the tuple in the page can hold a pointer instead.
  - A B+tree index is effectively a sorted key -> ctid map; leaf pages are linked. Lookup = traverse tree, get ctid, read that one 8 KB heap page (from shared_buffers if cached, else disk). Table size barely matters for a point lookup: it is roughly "one index walk + one heap page".
  - Each tuple header carries xmin (the transaction ID that created it) and xmax (the transaction that deleted/superseded it; 0 = still live; also reused for row locking). XIDs are 32-bit.
  - Worked example: row id=100 price $10 created by tx 1 at (0,0); tx 7 updates price to $20, creating (0,2) with xmin=7, and setting xmax=7 on (0,0). A query from tx 10 finds two index entries for key 100, visits both heap tuples, and keeps the one whose [xmin, xmax) window contains its snapshot -> $20. An old snapshot from tx 5 (repeatable read) sees $10.
  - Hence a non-covering index lookup must visit the heap for two reasons: to fetch non-indexed columns and to check visibility.
- Decisions & trade-offs
  - ctid-as-index-value is fast for reads (direct physical address, single page I/O) but expensive for writes: a new tuple version at a new location can require new entries in every index on the table (write amplification). Other engines (e.g. MySQL InnoDB) point secondary indexes at the primary key instead, which trades an extra lookup on reads for cheaper updates.
- Rules of thumb
  - Think of every UPDATE as "INSERT a new version + mark the old one dead".
  - Leave free space in pages for update-heavy tables so new versions can land on the same page.
  - Avoid long-running transactions: they pin old snapshots, so dead tuples they might still see cannot be vacuumed.
- Failure modes & gotchas
  - Long-lived transactions ("snapshot pinning") stop vacuum from reclaiming dead tuples -> table and index bloat, slower scans.
  - Many versions of a hot row means index scans check several heap tuples per key.
  - (note: the teacher says the update always adds a new index entry. In fact Postgres has HOT (heap-only tuple) updates: if no indexed column changes and the new version fits on the same page, no new index entry is written; the old tuple chains to the new one. That is why fillfactor < 100 and avoiding indexes on frequently-updated columns matter.)
  - (note: he says "indexes are clustered by default", which is wrong for Postgres. All Postgres indexes are secondary; the heap is unordered. CLUSTER is a one-time physical reorder that is not maintained.)
  - (note: 32-bit XIDs mean wraparound is a real risk; anti-wraparound autovacuum/freezing must keep up on high-write tables.)
- Relevance to Sam
  - Trameter booking/supplier-rate tables that are updated constantly (availability, prices, statuses): keep the number of indexes small, don't index columns that change every update (e.g. last_seen_at, price) unless needed, and set fillfactor ~70-90 so HOT updates apply.
  - 6M-row GeoNames master locations: mostly read-heavy; point lookups by id are cheap regardless of size. Bulk re-imports that UPDATE every row double the table's physical size until vacuum, so prefer load-into-new-table-and-swap.
  - Tereka ledger: model money movements as append-only inserts (fits MVCC naturally, no dead tuples) rather than updating a balance row repeatedly.
  - Watch for idle-in-transaction sessions from app pools/notebooks; they block vacuum across the whole database.

## Curtis Maloney (PyCon AU) — PostgreSQL Indexing: How, why, and when (https://www.youtube.com/watch?v=clrtT_4WBAw)
**An index is a pre-sorted, smaller copy of the columns you filter/sort on that lets the planner touch fewer 8 KB pages; you pay for it in storage, RAM and write amplification, so design each index for a specific query.**

- Mental models / first principles
  - The planner minimises an estimated cost that is dominated by the number of pages it must read. Indexes win because they hold fewer bytes per row (only indexed columns + a tuple pointer) and are sorted, so fewer pages need reading.
  - Indexes are a storage-for-time trade: extra disk, extra shared_buffers/RAM pressure (which matters more as concurrency grows), and extra work on every INSERT/UPDATE.
  - Index = precomputed work: sorting and expression evaluation are done once at write time instead of on every read ("a cache with a correct expiry policy").
- Mechanisms
  - Demo schema: account / thread / post; 100 users, 1,000 threads, 100,000 posts. post heap ~24 MB; primary key auto-creates a unique B-tree (~2 MB).
  - B-tree: self-balancing; an index entry for a small key is ~16 bytes, so fan-out per 8 KB page is in the hundreds, giving very shallow trees even for huge tables. B+tree leaves are linked so range scans walk sideways without re-descending.
  - Plan types seen with EXPLAIN ANALYZE:
    - Seq Scan with Filter: read every page; "Rows Removed by Filter" near 100% is the signal an index is missing. Query 1 (posts by account): cost 4379, 32 ms.
    - Bitmap Index Scan + Bitmap Heap Scan: index builds an in-memory bitmap of matching pages/tuples, then heap pages are read in physical order. Same query after CREATE INDEX on account_id: cost 1439, 6.7 ms.
    - Index Only Scan: when every column needed is in the index (e.g. COUNT(*) WHERE account_id=?), the heap is skipped: 34 ms -> 0.8 ms.
    - BitmapAnd: Postgres can combine two single-column indexes (thread_id AND account_id) -> cost 4629 -> 21, 13 ms -> 0.4 ms.
    - "Recheck Cond" appears on bitmap heap scans because of MVCC/lossy bitmaps; it is usually cheap.
  - Composite index (thread_id, visible) beat the single-column one; (thread_id, account_id, visible) gave an index-only scan for the count query: 0.355 -> 0.097 ms.
  - Partial index (thread_id, account_id) WHERE visible: smaller (saved ~300 KB) and slightly faster (0.079 ms), and still usable by queries that filter on a left prefix (thread_id).
  - Ordering: an index on (thread_id, created) turned "WHERE thread_id=1 AND visible AND created > now()-1 month ORDER BY created" into a plain Index Scan with no sort step: 33 ms -> 0.094 ms, cost 5700 -> ~12.
  - Expression index: e.g. index on array_length(regexp_split_to_array(content, '\s+'), 1) to make word-count statistics a lookup; the query must use the identical expression.
  - Other index types: Hash (equality only, single column, not sortable), GIN (multi-valued data: full-text, JSONB, arrays), BRIN (stores min/max per block range; on `created` it was 24 KB vs 2.2 MB for B-tree; only useful when values correlate with physical row order, i.e. very large append-mostly tables).
- Decisions & trade-offs
  - Single-column indexes + BitmapAnd are flexible; a composite index tailored to the hot query is faster and can enable index-only scans and sort elimination.
  - Leftmost-prefix rule: a (a, b, c) index also serves queries on a and (a, b), so one well-ordered composite can replace several indexes.
  - Partial indexes when queries always exclude a big subset (soft-deleted, hidden, cancelled rows).
  - BRIN vs B-tree: tiny and cheap to maintain vs precise; use BRIN only for naturally ordered data (timestamps in insert order).
- Rules of thumb
  - Always read EXPLAIN (ANALYZE, BUFFERS), not just timings; timings on a laptop are noisy, page counts/cost are more stable.
  - Put equality columns first, then the range/sort column last in composite indexes.
  - Include every referenced column to get index-only scans for hot count/exists queries.
  - Index for the query, not the column; drop indexes made redundant by a composite.
- Failure modes & gotchas
  - Each extra index multiplies write cost (write amplification) and memory footprint; four indexes on one table each cost 2-3 MB even on this toy dataset.
  - An expression index is only used if the query repeats the exact expression.
  - (note: GIN is "Generalized Inverted Index"; the speaker's mention of date-times needs the btree_gin extension. Hash indexes have been WAL-logged and crash-safe since PG 10, so they are now a legitimate choice for large equality-only keys like long strings/UUID text. Since PG 11 B-tree also supports INCLUDE columns for covering indexes without widening the key.)
  - (note: index-only scans only skip the heap for pages marked all-visible in the visibility map, so they depend on vacuum keeping up.)
- Relevance to Sam
  - Trameter: queries like "available products for supplier X in city Y, ordered by price" want a composite (supplier_id, city_id, price) with a partial WHERE status='active'. Booking lists per user ordered by created_at: (user_id, created_at DESC).
  - GeoNames 6M rows: expression index on lower(unaccent(name)) or a trigram GIN index for name search; B-tree on (country_code, feature_class) for filtered lookups; BRIN is a fit only if rows are loaded in a meaningful physical order (e.g. by geonameid).
  - Riselist campaign metrics/time series: BRIN on event_time for large append-only tables; B-tree on (campaign_id, event_time) for dashboards.
  - Tereka: index-only count/sum-friendly composites on (user_id, month, category) for monthly summaries.

## Haki Benita (DjangoCon Europe 2021) — Unlocking the full potential of PostgreSQL indexes in Django (https://www.youtube.com/watch?v=BhxCYK6TCwo)
**Performance is balancing CPU, memory, disk and money, not only latency: choose the index type and shape (covering, partial, expression, hash, BRIN) that answers the query with the least total resource.**

- Mental models / first principles
  - "Fast enough and much smaller" often beats "slightly faster and huge": index size drives disk, cache hit rate, backup size, and write cost. A background job taking 60 s instead of 30 s may be fine; one that eats RAM/CPU hurts everything else.
  - Every index choice starts from what you know about the data distribution: how many rows match, whether values are near-unique, whether they are physically ordered (correlation).
- Mechanisms (URL-shortener model, 1M rows: id bigint, key unique char, url, created_at, hits counter)
  - B-tree: root/branch blocks route by ranges, leaf blocks hold sorted values + row pointers. Default and right ~90% of the time.
  - Covering ("inclusive") index: UNIQUE (key) INCLUDE (url). Resolve-key query that selects only url becomes an Index Only Scan with no heap visit. In Django this needs an explicit UniqueConstraint/Index with include= (Django 3.2+). Also fetch only needed columns (values_list(flat=True)) so covering is possible.
  - Partial index: B-tree on hits for "unused keys (hits=0)" was 7 MB; partial index WHERE hits=0 was 88 KB (~99% smaller) because almost every short URL gets clicked. He cites a real case saving ~20 GB by turning indexes on mostly-NULL nullable columns into partial indexes WHERE col IS NOT NULL.
  - Function/expression index: querying by domain extracted with a regex took ~3 s on 1M rows (seq scan); an index on the same expression made it ~51 ms (~60x). His preference: avoid them when you can instead store a derived column (domain) at write time.
  - Hash index: hashes the value into buckets and stores only hash + pointer, so size is independent of key length. For reverse lookup by url: B-tree 47 MB (over half the table), hash 32 MB (~30% smaller) and a bit faster. Production-safe since PG 10. Limits: no uniqueness enforcement, single column, equality only, no ordering/range. (note: the transcript says it "can" be used for sorting/range; he clearly means it cannot.)
  - BRIN: groups adjacent pages into ranges and stores only min/max per range; a lookup reads only ranges whose [min,max] can contain the value. Works only when column order correlates with physical order (created_at on append-only tables, sequential ids). B-tree on created_at 21 MB vs BRIN 248 KB (~99% smaller), at the cost of slightly slower queries. Shuffled data makes BRIN useless. pages_per_range is tunable. Check pg_stats.correlation.
- Decisions & trade-offs
  - Covering index vs plain: avoids heap but makes the index bigger; good candidates are existing composite indexes whose trailing columns are only selected, not filtered (convert them to key + INCLUDE). He warns ~99% of covering indexes he sees are misused.
  - Expression index vs stored derived column: derived column is simpler, reusable and indexable normally; expression index requires queries to match the expression exactly.
  - Hash vs B-tree for long near-unique text: hash smaller/faster for equality; B-tree if you need uniqueness, prefix/range or sort.
  - BRIN vs B-tree for timestamps: accept ~1 ms more for ~100x less space on large append-only tables.
- Rules of thumb
  - Inspect generated SQL (Django: queryset.query, django.db.backends logger in dev only) and the plan (queryset.explain()); check index size with \di+.
  - Index nullable / rarely-set columns partially (WHERE col IS NOT NULL).
  - Name indexes explicitly so they're recognisable in plans and logs.
  - Production guardrails: set a low default statement_timeout (he uses 10 s at connection/pool level, raised explicitly for known long jobs), and enable auto_explain to log plans of slow queries.
  - Indexes slow writes and take space: don't overdo them.
- Failure modes & gotchas
  - A table whose rows arrive out of order (late backfills/syncs) loses correlation, degrading BRIN. Fix with CLUSTER (takes an ACCESS EXCLUSIVE lock; blocks the table) or online tools pg_repack / pg_squeeze. Many Bitmap Heap Scans where you'd expect Index Scans hint at poor correlation.
  - (note: as of PG 16/17, B-tree deduplication (PG 13+) shrinks indexes on repeated values, narrowing the hash-vs-B-tree size gap for duplicate-heavy columns, but hash still wins for long, near-unique keys.)
- Relevance to Sam
  - Trameter: supplier product codes/URLs and long external IDs looked up by equality -> hash index or store a short hashed key column. Booking status columns where "pending/failed" is a small minority -> partial indexes WHERE status IN ('pending','failed') for worker queues.
  - GeoNames: alternate-names table is huge; partial indexes (e.g. WHERE isolanguage IN ('en','fr') or is_preferred) can cut index size dramatically. Store normalised name columns rather than relying on expression indexes.
  - Riselist/Tereka event or transaction logs appended in time order -> BRIN on created_at, B-tree only where precise lookups are needed. If you backfill historical data out of order, expect BRIN to degrade; load backfills sorted.
  - Set statement_timeout and auto_explain from day one on every Postgres Sam runs.

## Haki Benita (Tiger Data / Timescale community day) — SQL Tricks of an Application DBA (https://www.youtube.com/watch?v=PBfq14Jr2gU)
**The planner uses column statistics (distinct values, most-common-value frequencies, correlation) to choose plans, so indexes help only selective predicates; and bulk data movement is fastest when you avoid unnecessary writes, constraints during load, WAL for disposable data, and out-of-order loads.**

- Mental models / first principles
  - Two DBA roles: infrastructure DBA (install, storage, backups) vs application DBA (schema, indexes, query performance, ETL). The application side is where product engineers win or lose.
  - "Indexes make every query faster" is a myth: if a predicate matches most of the table, reading the index plus the heap costs more than a sequential scan. The planner decides via statistics in pg_stats (n_distinct, most_common_vals/most_common_freqs, histogram, correlation) gathered by ANALYZE.
  - Correlation = statistical correlation between a column's logical order and the physical row order on disk: +1 sorted ascending, -1 descending, ~0 scattered. Auto-increment ids and insert-time timestamps in append-only tables are naturally ~1.
- Mechanisms & numbers
  - users table, 1M rows, 65 MB; B-tree on boolean `activated` 7 MB (21 MB before PG 13 deduplication). 99% activated: WHERE activated -> Seq Scan; WHERE NOT activated (~1%) -> Index Scan.
  - Partial index ON users(id) WHERE NOT activated: 232 KB vs 7 MB; serves both "list inactive users" and "is user X inactive".
  - Updating only what needs updating: `UPDATE customer SET email=lower(email)` rewrote every row (~1.5 s); adding `WHERE email <> lower(email)` touched only ~10K rows and was far faster, with fewer dead tuples, less WAL and fewer locks.
  - Load then constrain: adding FKs + index before inserting 1M sales rows: ~15 s; loading first then adding constraints/indexes: ~2 + ~2.2 s total, ~6x faster overall (bulk validation and index build beat per-row checks/inserts).
  - Correlation effect: 100K sales rows over two years inserted in random order -> range query on created_at for May 1-10 used Bitmap Index Scan (~3 ms). Same data inserted with ORDER BY created_at -> correlation 1 -> plain Index Scan, much faster. Bitmap scans collect all matching page refs first then visit pages; with high correlation the planner expects neighbouring values on the same page and walks the index directly.
  - BRIN: min/max per range of pages; `pages_per_range` default 128 (smaller = more precise, bigger index). On created_at: 48 KB vs >2 MB B-tree. Useless when correlation is low.
  - UNLOGGED tables skip WAL: faster for intermediate/staging tables in ETL or migrations, but they are truncated after a crash and not replicated.
  - "Invisible index" trick using transactional DDL: BEGIN; DROP INDEX ...; EXPLAIN ...; ROLLBACK; to see the plan without an index (Postgres has no optimizer hints).
- Decisions & trade-offs
  - Full index vs partial: partial when queries target a small, well-defined subset; full index on low-cardinality columns is mostly wasted.
  - Constraints during load vs after: after is much faster for bulk loads, but you must validate afterwards and handle failures (bad rows found late).
  - CLUSTER vs pg_repack vs load sorted: CLUSTER blocks and needs extra space and changes other columns' correlation; pg_repack is online; best is to load sorted in the first place.
  - Random UUID primary keys have ~0 correlation (scattered inserts, poor locality, bad for BRIN); time-prefixed UUIDs restore correlation.
- Rules of thumb
  - Every bulk UPDATE needs a WHERE that excludes rows already in the target state (data migrations, backfills, quick prod fixes).
  - For large loads: create table -> COPY/INSERT sorted by your main range column -> add indexes and constraints -> ANALYZE.
  - Use UNLOGGED for throwaway staging tables.
  - Schedule nightly jobs at off-round times (e.g. 03:48, 02:15) because cron spikes cluster at :00 and :30.
  - Check pg_stats for n_distinct, most_common_freqs and correlation before deciding on an index.
- Failure modes & gotchas
  - "Quick fix" UPDATE without WHERE in production locks/rewrites the whole table.
  - (note: the "invisible index" trick takes an ACCESS EXCLUSIVE lock on the table for the whole transaction, blocking all reads and writes; only do it on a replica/staging or with a tiny lock_timeout. Safer modern options: the hypopg extension for hypothetical indexes, or setting enable_indexscan/enable_bitmapscan off in the session.)
  - (note: the "UUID v6/v7 in draft" remark is outdated: RFC 9562 (May 2024) standardised UUIDv7, and PostgreSQL 18 (2025) ships a native uuidv7() function. Prefer UUIDv7 over v4 for keys.)
  - (note: when adding FKs after a load on a live system, use ADD CONSTRAINT ... NOT VALID then VALIDATE CONSTRAINT to avoid long blocking locks.)
- Relevance to Sam
  - GeoNames 6M-row master dataset rebuild: load into an UNLOGGED staging table, sorted by geonameid (or country_code, then id), build indexes and FKs after, ANALYZE, then swap into place (and SET LOGGED or INSERT into the logged table).
  - Daily supplier syncs (Viator, RateHawk): upsert with `ON CONFLICT ... DO UPDATE ... WHERE existing IS DISTINCT FROM excluded` so unchanged rows are not rewritten; this cuts bloat and WAL massively.
  - Booking status flags and Riselist campaign states are skewed (most are completed): partial indexes on the active minority.
  - Use UUIDv7 for booking/ledger ids exposed to clients; keeps insert locality and BRIN-friendliness.
  - Schedule Tereka/Riselist batch jobs at odd minutes.

## Bruce Momjian (EDB, PGConf India 2024) — MVCC Unmasked (https://www.youtube.com/watch?v=KSAy0QjHTN4)
**Postgres keeps multiple versions of each row, stamped with creating/expiring transaction IDs, and each statement or transaction judges visibility against a snapshot; that is what lets readers and writers never block each other, and it is why cleanup (pruning, vacuum, HOT) is essential.**

- Mental models / first principles
  - Goal: high concurrency under heavy read/write. Lock-based engines make readers and writers wait for each other; MVCC lets them proceed because an UPDATE leaves the old version for existing readers and creates a new one for future readers. Most relational engines use MVCC (Oracle, InnoDB, Firebird; SQL Server offers both modes).
  - The counter-intuitive part: different sessions looking at the same table at the same moment may legitimately see different rows. A snapshot freezes "what I'm allowed to see".
  - Three reasons to understand it: predict concurrency behaviour, understand performance, and understand storage growth.
- Mechanisms
  - Hidden columns: xmin (creating XID) and xmax (expiring XID). You can SELECT xmin, xmax, ctid from any table. Insert: xmin set, xmax 0. Delete: xmax set (old tuple stays). Update: old tuple gets xmax, new tuple created with xmin = same XID.
  - Snapshot = (highest committed XID / horizon, list of in-progress XIDs at snapshot time). Visibility: xmin must be committed and visible to the snapshot, and xmax must be absent, aborted, in progress, or in the snapshot's future. Worked example: snapshot horizon 100, running {25, 50, 75}: row created by 30 visible; created by 50 invisible (was running); created by 110 invisible (future); 30/expired 80 invisible; 30/expired 75 visible (expirer was running); 30/expired 110 visible.
  - When snapshots are taken: READ COMMITTED takes a new snapshot at the start of every statement; REPEATABLE READ and SERIALIZABLE take one at the first statement of the transaction and keep it, giving a consistent view across many queries (ideal for reports). (note: in the talk he misspeaks once and swaps the two levels; the rule above is the correct one, and the default is READ COMMITTED.)
  - Writes always act on the newest committed version of the row, even under READ COMMITTED, i.e. UPDATE "breaks out" of the snapshot to find the latest version (and re-checks the WHERE).
  - Rollback is nearly free: Postgres does not undo rows; it sets the XID's status in pg_xact (formerly pg_clog), 2 bits per transaction (4 XIDs per byte). Later readers see the abort status and ignore those tuples.
  - Row locks (SELECT ... FOR UPDATE) are stored by writing the locker's XID into xmax with a flag bit marking it as a lock, not a delete; waiters sleep on that XID. No in-memory lock table for rows.
  - cmin/cmax (command IDs) and "combo command IDs" handle rows created and deleted by different statements within the same transaction block (e.g. a cursor still sees old values after a later UPDATE in the same transaction).
  - Page layout: header, then item pointers growing downward, tuples growing upward from the end; page full when they meet. Indexes point to item pointers, which point to tuples, so tuples can move within a page without index changes.
  - Cleanup has three layers:
    1. On-demand single-page pruning: any access (even a SELECT) to a page can remove tuples invisible to everyone and mark their item pointers dead, reclaiming the tuple space. Item pointers remain because indexes still reference them.
    2. VACUUM / autovacuum: removes index entries pointing to dead items, then marks item pointers unused, updates the free space map (where new rows go) and visibility map, and truncates empty pages at the end of the file.
    3. HOT (heap-only tuple) updates: if no indexed column changes and there is room on the same page, the new version is chained from the old one and the index entry is reused; pruning can then collapse the chain with a redirect pointer. Makes high-update workloads cheap in space and index churn.
  - Index entries hold no xmin/xmax, so index lookups must check the heap; when a read finds a tuple dead to all, it can mark the index entry as dead (kill bit) so later scans skip it.
- Decisions & trade-offs
  - MVCC trades storage (old versions, bloat) and cleanup work for non-blocking concurrency.
  - Updating an indexed column disables HOT: every update creates new entries in every index and those can only be removed by full VACUUM, not by page pruning.
  - REPEATABLE READ gives consistency for multi-query reports but holds back cleanup for the whole transaction duration.
- Rules of thumb
  - Keep transactions short; an open REPEATABLE READ/SERIALIZABLE transaction (or a single long statement in READ COMMITTED) prevents cleanup in that database for its whole life.
  - Avoid indexing columns updated often; leave free space (fillfactor) on update-heavy tables to enable HOT.
  - Use pageinspect and pg_freespacemap extensions to look inside pages when debugging bloat.
- Failure modes & gotchas
  - Long-running transactions/statements pin the xmin horizon -> dead tuples accumulate -> bloat and slower queries.
  - (note: Momjian says an idle open connection is harmless. That's true for idle connections, but "idle in transaction" sessions, replication slots, and hot_standby_feedback from replicas also hold back the horizon. Set idle_in_transaction_session_timeout.)
  - (note: he describes HOT as "about 12 years ago"; it actually shipped in PostgreSQL 8.3 in 2008.)
  - VACUUM only returns space to the OS for trailing empty pages; space in the middle is reused but not released (VACUUM FULL/pg_repack needed).
- Relevance to Sam
  - Trameter availability/price caches with constant updates: keep updated columns out of indexes, fillfactor 70-80, monitor n_tup_hot_upd vs n_tup_upd in pg_stat_user_tables.
  - Booking flow: use SELECT ... FOR UPDATE (or SKIP LOCKED for job queues) knowing locks live in tuple xmax, so they're cheap but they still write to the page.
  - Analytics/report queries over Tereka ledgers or Riselist campaigns: run on a replica or in short REPEATABLE READ transactions; never leave notebooks with open transactions on the primary.
  - Rollbacks are cheap, so wrapping supplier-sync batches in transactions and aborting on validation failure is fine, but aborted rows still leave dead tuples for vacuum.

## Ozgun Erdogan & Lukas Fittl (Citus Data, PGCon 2017) — Designing for Scale with Postgres (https://www.youtube.com/watch?v=aoqUinFmYJ8)
**Scale up and tune first; when you must scale out, model data hierarchically around the tenant (tenant_id in every key) so a tenant's rows co-locate and transactions, joins and constraints stay on one machine.**
(Transcript covers Ozgun's half only: scaling, multi-tenant modelling, the three tenancy patterns and tenant-size distribution. It stops when Lukas begins the application-integration section and demo, so that part is not in these notes.)

- Mental models / first principles
  - Scaling = giving the database more hardware/software resources. Scaling stateless compute is easy (add servers behind a load balancer); scaling data is hard.
  - Vertical first: moving to a 4x bigger box is the simplest fix. Then tune config and queries. Only scale out (horizontal/sharding) when forced. "If you don't need to scale out, don't."
  - Workload shape decides design: B2B vs B2C, and transactional vs analytical (orthogonal axes). B2B SaaS is naturally multi-tenant: almost all data belongs to one customer/account.
  - Relational vs hierarchical modelling (from Google's F1 paper on AdWords, >1M tenants): with plain per-table primary keys (customer.id, campaign.id, ad_group.id), a sharded cluster scatters one customer's data across machines, so every transaction/join/FK check crosses the network. Hierarchical model: every table carries customer_id as the leading part of its primary key; shard everything on it so one tenant's rows co-locate.
- Mechanisms
  - Co-location: stores/products/purchases all distributed on store_id; transactions, joins and FK constraints for a store push down to a single node. Also simplifies failure handling.
  - Tables that don't fit: (1) cross-tenant tables like a global users/login table: keep as a normal (non-distributed) table, or shard by user_id and never join it with tenant tables; (2) small shared lookup tables (countries, time zones, regions): denormalise into big tables or make them reference tables replicated to every node.
  - Three tenancy patterns:
    1. Database per tenant: strongest isolation (regulatory, healthcare/finance), lets tenants run their own SQL; cost: managing many databases, per-database resources (shared_buffers, connections), and orchestrating schema changes across thousands of DBs (partial failures mid-migration).
    2. Schema per tenant (SET search_path): middle ground; but 1,000 tenants x 100 tables = 100,000 tables + indexes, and every backend caches catalog metadata for them -> memory and catalog bloat.
    3. Shared tables with tenant_id column: scales to tens/hundreds of thousands of tenants, one DDL applies to all, best resource sharing; cost: weaker isolation, app must always filter by tenant_id.
  - Rule: optimise for scale -> shared tables; optimise for isolation -> database per tenant.
  - When-to-scale-out heuristics: (1) you're on the second-largest instance type of your cloud and still growing (leave headroom for the migration); (2) autovacuum is already tuned (defaults are too conservative) yet vacuum-related issues persist; (3) cache hit ratio for tables/indexes (pg_statio_user_tables / pg_statio_user_indexes) drops below ~95-99% for OLTP.
  - Tenant sizes follow a Zipf/power-law: few huge tenants, long tail. Key question before sharding: what share of data is your largest tenant? That bounds your scale-out gain. Rough Zipf guide: 10 tenants -> biggest ~60%; 10,000 tenants -> biggest ~2-3%, i.e. ~50x headroom. Citus can isolate a whale tenant onto its own node.
- Decisions & trade-offs
  - Scale up vs out: up is simple but hits a ceiling and cost curve; out needs a distribution key decision that is hard to change later.
  - Shared-table multi-tenancy maximises efficiency and operational simplicity, at the cost of isolation and the risk of cross-tenant leaks (mitigate with row-level security).
- Rules of thumb
  - Put tenant_id in every tenant-owned table, lead composite primary keys and indexes with it, and include it in every query and FK, even before you shard.
  - Tune autovacuum early (lower scale factors, raise cost limits) on OLTP.
  - Monitor cache hit ratio; working set should fit in RAM.
  - Measure your tenant size distribution from a sample before committing to a sharding design.
- Failure modes & gotchas
  - Schema migrations across per-tenant databases can half-apply when a node fails.
  - Per-tenant schemas explode catalog size and per-connection memory.
  - (note: 2017 talk on Citus 6.1. As of 2026 Citus is open source and runs as Azure Cosmos DB for PostgreSQL / self-hosted; Citus 12+ also supports schema-based sharding, which softens the schema-per-tenant objections. Large single-node instances now reach hundreds of vCPUs and multiple TB of RAM, so the vertical runway is much longer; Postgres native declarative partitioning (PG 10+) also handles many "one huge table" problems without sharding.)
- Relevance to Sam
  - Riselist (agency serving many brands/creators) and any Trameter B2B features (partner blogs in the Drive Button, supplier accounts) are multi-tenant: add tenant_id/brand_id to every table and lead keys/indexes with it now, plus row-level security, so later sharding (Citus) or per-tenant isolation is a configuration change, not a rewrite.
  - Tereka (B2C, per-user money data): user_id plays the tenant role; key ledgers by (user_id, ...) so a user's data co-locates.
  - GeoNames master locations and currency/country lookups are the classic "reference tables": replicate them to every node rather than sharding.
  - Before scaling Trameter's Postgres out, scale up, tune autovacuum, and watch cache hit ratio; use partitioning for large time-based booking/event tables first.

