---
name: databases-first-principles
description: Postgres playbook from 15 talks (Hussein Nasser, Momjian, Haki Benita, Lukas Fittl, Pavlo, Postgres.FM, Angelakos, Halperin). Use whenever designing tables or keys, writing or tuning SQL, indexing, reading EXPLAIN, migrating schemas, pooling or partitioning.
---

# Databases from first principles

Working judgment from 15 talks for designing, querying, tuning and evolving relational
databases, Postgres first. Use it whenever data lives in a relational database, even if the user doesn't say "database":
a new feature that needs a table, a slow page or API, a bulk import or supplier sync, a
booking or payment flow, a schema change on a live system, "too many connections", or a table
that keeps growing.

**How to use it**
1. For a slow query, follow the triage procedure (1B). For a new table or feature, follow the
   design procedure (1A). For any schema change, run the migration checklist (section 3).
2. Run the relevant checklists against the schema, query, migration or config.
3. For depth use `references/` (`INDEX.md` gives line numbers; or `grep -n -i "keyword"
   references/*.md`). "(note: …)" lines and "Relevance to Sam" notes are helper additions, not
   the speaker's words; where a note corrects a speaker, follow the note. If `references/` is
   missing, clone the private repo `Biodun-ml/engineering-skills`
   (`databases-first-principles/references/`).
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Postgres changes every release (PG11, 12, 14, 18 each removed classic outages). Check the
   version in use before giving version-dependent advice. As of December 2026 the newest major
   is PG19 (released 19 Nov 2026); PG18 (Sept 2025) is the safe default for new builds.
6. Section 7 (reviewer additions: outbox, replicas, backups, security) before any new system.

---

## 1. Working procedures

### 1A. Designing a table or feature
1. **Model the real business, then translate.** Write the entities and their values; each value
   is atomic → native typed column, a set of properties → typed columns, a list → child table.
   *(Halperin)*
2. **Pick keys.** Small, stable, authority-issued domains (ISO country/currency, GeoNames id)
   can be natural keys. Otherwise use a surrogate `bigint identity` or UUIDv7 PK (native
   `uuidv7()` in PG18) **plus** a UNIQUE constraint on the natural key. Never int4; never
   random UUIDv4 as a PK. *(Halperin with correction; Postgres.FM; Benita)*
3. **Declare every invariant** as PK, UNIQUE, FK, CHECK, NOT NULL. Consistency is the app's job
   and the schema is its backstop. *(Dicken)* For "no two bookings overlap" use an exclusion
   constraint (`EXCLUDE USING gist (unit_id WITH =, period WITH &&)`, needs `btree_gist`).
   *(reviewer addition)*
4. **Name the hot queries** and design one index per query (section 2, Indexes). Index every FK
   column that is joined on or whose parent rows get deleted/updated; Postgres does not create
   these for you. *(Halperin)*
5. **Decide the write shape.** Append-only (ledgers, events) fits MVCC best. For update-heavy
   rows keep changing columns out of indexes and set fillfactor below 100. *(Nasser; Momjian)*
6. **Multi-tenant?** Put tenant_id in every tenant-owned table, lead PKs and indexes with it,
   filter on it in every joined table, add row-level security. *(Erdogan; Fittl)*
7. **Will it be huge and time-series?** Do the partition maths now (rows/day × bytes × growth ×
   retention), because retrofitting later is the hard part. *(Angelakos)*
8. **Ship it as a versioned migration in CI** (Alembic, sqitch, Flyway), never a console edit.
   *(Halperin)*

### 1B. Slow-query triage
1. **Classify the slowness.** Many fast queries (N+1, chatty ORM) show up in traces/APM, not
   EXPLAIN. One genuinely slow query (Fittl's example: ~25 s of a 30 s request) is a plan
   problem. *(Fittl; Halperin)*
2. **Get the real SQL and real parameter values** from `pg_stat_statements`, `auto_explain` or
   traces. Plans legitimately differ per value; never debug with one sample or an added `LIMIT`
   (it changes the plan). *(floy; Fittl)*
3. **Run `EXPLAIN (ANALYZE, BUFFERS)`** (BUFFERS is default from PG18) with `track_io_timing`
   on. Re-time the bare query: instrumentation can double runtime. *(Fittl)*
4. **Find the expensive node.** Costs are cumulative; subtract children. Use PEV2 or pganalyze
   for big plans. *(Fittl; floy)*
5. **Compare estimated vs actual rows on every node.** A large gap is the first suspect: it
   causes wrong join order and nested loops over far more rows than expected. *(floy; Fittl)*
6. **Match the symptom to the fix:**
   - Seq Scan with "Rows Removed by Filter" near 100% on a large table → missing index. *(Maloney; Fittl)*
   - Nested loop + parameterized index scan with estimated rows=1, actual thousands → bad
     stats: `CREATE STATISTICS (dependencies, ndistinct, mcv)` on correlated columns or raise
     `SET STATISTICS` on both join columns, then **ANALYZE**. *(Fittl)*
   - Seq scan on a predicate matching most rows → expected and correct. *(Benita; floy)*
   - Sort or hash spilling to disk → raise `work_mem` for that query/role. *(floy)*
   - Many Bitmap Heap Scans where you expected Index Scans → poor physical correlation. *(Benita)*
   - Buffer counts huge relative to rows returned → bloat or dead rows. *(Fittl)*
   - Planner prefers seq scans on SSD/RAM-resident data → `random_page_cost` ~1.1–1.5 and set
     `effective_cache_size`. *(floy)*
   - Multi-tenant join → repeat the tenant filter on each joined table. *(Fittl)*
   - Partitioned table → plan-time pruning means pruned partitions are simply absent from the
     plan; "Subplans Removed: N" means pruning happened only at executor start (generic plans,
     runtime parameters), and those queries can still lock every partition. *(Nasser/Hailey,
     corrected by reviewer)*
7. **Test the hypothesis safely.** To see a plan without an index use hypopg or session
   `enable_*` switches, not `BEGIN; DROP INDEX` on the primary (that holds ACCESS EXCLUSIVE).
   `enable_*` is for diagnosis only, never prod. *(Benita with note; floy)*
8. **Change one thing, re-measure this and neighbouring queries,** then make it permanent
   through a tested migration. Postgres never learns; it will run the bad plan forever until a
   human fixes the inputs. *(Fittl; floy)*

---

## 2. Principles that recur across the teachers

### Storage and MVCC
- **An UPDATE is an INSERT of a new row version plus marking the old one dead.** The heap is an
  unordered pile of 8 KB pages; a tuple's address is its ctid. Every write decision follows
  from this. *(Nasser; Momjian; Dicken)*
- **Visibility = xmin/xmax against a snapshot.** READ COMMITTED takes a snapshot per statement;
  REPEATABLE READ and SERIALIZABLE one per transaction. Writes always act on the newest
  committed version and re-check the WHERE. Rollback is nearly free (2 bits in pg_xact) but
  leaves dead tuples. *(Momjian)*
- **Protect HOT updates.** If no indexed column changes and the new version fits on the same
  page, no new index entries are written and pruning can clean the chain without VACUUM. So:
  don't index columns that change often, set fillfactor ~70–90 on update-heavy tables, and
  watch `n_tup_hot_upd` vs `n_tup_upd`. *(Momjian; Nasser, corrected)*
- **Cleanup has layers:** page pruning on any access, VACUUM for index entries, free-space and
  visibility maps, freezing against 32-bit XID wraparound. VACUUM reuses space but only returns
  trailing pages to the OS; VACUUM FULL locks the table, so use pg_repack/pg_squeeze (or PG19's
  `REPACK (CONCURRENTLY)`, reviewer note). Dicken's example: 100 GB on disk for 30 GB live.
  *(Momjian; Dicken)*
- **Long transactions are a database-wide hazard.** They pin the xmin horizon (bloat), hold
  locks to commit, queue DDL and hang PgBouncer PAUSE. Idle-in-transaction sessions, replication
  slots and `hot_standby_feedback` do the same. Set `idle_in_transaction_session_timeout` and
  run reports on replicas. *(Nasser; Momjian with note; Postgres.FM; Dicken)*
- **Tune autovacuum early;** defaults are too conservative for OLTP (lower scale factors, raise
  cost limits, per hot table). *(Erdogan; Dicken)*

### Indexes
- **An index is a storage-for-time trade and the planner thinks in pages.** Each index adds
  write amplification, disk and RAM, and in partitioned tables a lock per partition per query.
  Design each index for a named query, not a column; drop ones a composite makes redundant.
  *(Maloney; Benita; Nasser/Hailey)*
- **Selectivity decides use.** If a predicate matches most rows, a seq scan is cheaper; check
  `pg_stats` (n_distinct, most_common_freqs, correlation) first. A B-tree on a 99%-true boolean
  was 7 MB; a partial index on the rare value was 232 KB. *(Benita — SQL Tricks)*
- **Composite order: equality columns first, range/sort column last.** The leftmost prefix
  serves shorter queries; the right order removes the sort step (Maloney: 33 ms → 0.094 ms).
  PG18 adds skip scan for omitted low-cardinality leading columns. *(Maloney; Pavlo with note)*
- **Covering indexes give index-only scans.** Use `INCLUDE` for columns that are only selected,
  not filtered, and select only needed columns. Index-only scans skip the heap only on
  all-visible pages, so they depend on vacuum. Benita warns most covering indexes he sees are
  misused. *(Benita — DjangoCon; Maloney)*
- **Partial indexes are the biggest cheap win** for soft-deleted/hidden rows, rare statuses and
  mostly-NULL columns: 7 MB → 88 KB; ~20 GB saved in one real system. *(Benita; Maloney)*
- **Prefer a stored derived column to an expression index;** an expression index only works
  when the query repeats the exact expression (still ~60x on a regex domain lookup). *(Benita)*
- **Match index type to data shape.** B-tree by default (~90% of the time). Hash for equality
  on long near-unique keys (Benita's URL index: ~30% smaller than B-tree; crash-safe since PG10;
  no uniqueness, ranges or sort). GIN for JSONB, arrays, full-text, trigram. BRIN for huge
  append-only columns correlated with physical order (~100x smaller, useless if shuffled).
  *(Benita; Maloney; Pavlo)* GiST/SP-GiST for geometry (PostGIS nearest-X, `<->` KNN), ranges
  and exclusion constraints; HNSW (pgvector) for embeddings. *(reviewer addition)*
- **Correlation matters.** It decides Index vs Bitmap scan and whether BRIN works. Load data
  sorted by the main range column; fix later with pg_repack (online), not CLUSTER (blocks, and
  is not maintained). Random UUIDv4 keys destroy locality; UUIDv7 restores it. *(Benita; Pavlo)*
- **B+tree depth is 3–4 even for huge tables;** a point lookup is roughly one index walk plus
  one heap page, whatever the table size. *(Pavlo; Nasser)*

### Planner and statistics
- **Garbage in, garbage out.** Every plan choice comes from estimated rows, and Postgres never
  re-plans mid-query or learns from history. *(Fittl; floy)*
- **Selectivities multiply because columns are assumed independent,** so correlated columns
  (brand/model, ZIP/state, country/admin1) are underestimated 10x or more. Extended statistics
  are never created automatically. *(floy; Fittl)*
- **Run ANALYZE after every bulk load;** stats are stale until then. *(floy; Pavlo)*
- **Join choice flips with outer row count.** A parameterized index scan only exists on the
  inner side of a nested loop: great with a small outer side, disastrous when the estimate is
  wrong. At 12 or more FROM items GEQO takes over (Fittl finds it usually poor). *(Fittl; floy)*
- **Prepared statements and generic plans** can defeat plan-time partition pruning; consider
  `plan_cache_mode = force_custom_plan` for those queries. *(Nasser/Hailey note)*

### Schema and keys
- **Store atomic, natively typed, in-domain values.** No dates or money as text, no composite
  strings, no sentinel "unknown" codes, no images in the DB (object storage plus a pointer).
  *(Halperin)*
- **No multi-entity or repeating-group tables.** Alternating NULL columns mean subtype tables;
  `exam1..exam3` means a child table. Sparse columns hurt estimates, bloat indexes and widen
  lock contention. EAV was regretted "wholeheartedly". *(Halperin)*
- **JSON:** Halperin rejects it; the corrected stance is `jsonb` + GIN for genuinely schemaless,
  rarely-filtered payloads (raw supplier responses), promoting anything filtered, joined or
  aggregated into typed columns. "JSON so we never migrate" is fatal for money. *(Halperin with
  note; Postgres.FM)*
- **Price each change with the cost-of-change map:** create table and add nullable column ≈
  free; dropping or touching FK-involved columns cascades; widening a type is cheap, narrowing
  or changing kind breaks consumers. *(Halperin)*
- **ORMs: keep pooling and type mapping,** avoid them as a repository abstraction (N+1, chunky
  loads). Inspect the generated SQL. *(Halperin; Benita)*

### Transactions and isolation
- **Choose isolation per transaction.** READ COMMITTED (Postgres default) allows lost updates and
  write skew in read-then-write logic. Use `SELECT … FOR UPDATE`, atomic conditional updates
  (`UPDATE … SET qty = qty - 1 WHERE qty > 0`), unique idempotency keys, or SERIALIZABLE /
  REPEATABLE READ with a retry loop on SQLSTATE 40001. *(Dicken with notes)*
- **Postgres specifics:** READ UNCOMMITTED behaves as READ COMMITTED; REPEATABLE READ is true
  snapshot isolation that aborts on concurrent update but still allows write skew; SERIALIZABLE
  is SSI (aborts, not heavy locks). Same-named levels differ across engines. *(Dicken notes)*
- **Row locks live in the tuple's xmax,** so they're cheap but still write the page. Use
  `SKIP LOCKED` for job queues. *(Momjian)*
- **Durability is a replication topology,** not just fsync: decide copies, zones and sync vs
  async, trading latency against loss. Replication is not a backup (a bad DELETE replicates
  instantly); see section 7. *(Dicken; backup point is a reviewer note)*

### Zero-downtime migrations
- **Three dangers:** a full rewrite under exclusive lock, a full scan under exclusive lock, and
  the lock-queue pile-up — a DDL needing 1 ms of ACCESS EXCLUSIVE waits behind a long
  transaction or anti-wraparound vacuum and every later SELECT queues behind it. *(Postgres.FM)*
- **Every DDL runs with `lock_timeout` (~100–500 ms) and bounded retries with backoff and
  jitter.** Prefer it to statement_timeout; take locks late in the transaction. GitLab's
  migration helpers are the reference. *(Postgres.FM)*
- **Past a few million rows or meaningful TPS, always use the multi-step online pattern;**
  single-statement DDL is fine only on small or quiet tables. *(Postgres.FM)*
- **Expand/contract** for renames and type changes, because rolling deploys run two app
  versions at once. *(Postgres.FM)*

### Connections
- **Put a queue in front of the database.** Useful concurrency is about cores × a small factor;
  internet demand is unbounded. A pooler with a small backend pool (tens to low hundreds, never
  ~1000) turns overload into brief waiting. Alert on `cl_waiting`/`maxwait`. *(PgBouncer talk)*
- **Decouple apps from topology:** apps connect to a local pooler or one endpoint; one config
  knows where databases live, so failover is one change plus PAUSE/RESUME. Run several poolers,
  never a single central one. *(PgBouncer talk)*
- **Know the pool mode's contract.** Transaction mode (what most deployments and managed
  poolers use; PgBouncer's own config default is still `session`) breaks session SET,
  advisory locks, LISTEN/NOTIFY, temp tables and WITH HOLD cursors; prepared statements need
  PgBouncer 1.21+. Run migrations and LISTEN on direct or session connections. *(PgBouncer talk notes)*

### Partitioning and scale
- **Partition for manageability, not speed:** pruning, retention by DROP instead of DELETE,
  per-partition vacuum and freeze, escaping the 32 TB table limit. It is not sharding and not a
  fix for bad design. *(Angelakos)*
- **Key = the column nearly every query filters on** (usually time), stable and with enough
  cardinality. Unique/PK constraints must include the key. Partitions may be unequal (monthly
  hot, yearly cold; ~30 GB per monthly partition in his example). *(Angelakos)*
- **Partition count has a cliff.** Locks per query ≈ partitions touched × (1 + indexes). Pre-PG18
  only 16 fast-path slots per backend; beyond that the shared lock manager saturates at high
  QPS. Hailey's case: 22 indexes, daily partitions, waits from ~12 partitions, outage at ~40.
  PG18 scales the slots with `max_locks_per_transaction`. *(Nasser/Hailey)*
- **Scale up, tune and partition before you shard.** Scale out when you're on the
  second-largest instance, vacuum is tuned yet struggling, or cache hit ratio falls below
  95–99%. Measure your largest tenant's share first: it bounds the gain. Single nodes now go
  far larger than in 2017. *(Erdogan with note)*
- **Tenancy patterns:** shared tables + tenant_id scale best; database-per-tenant isolates best;
  schema-per-tenant bloats the catalog. Replicate small reference tables. *(Erdogan)*

---

## 3. Checklists

**New table**
- [ ] Every column atomic, natively typed, in domain, true for every row. Money as numeric or
      integer minor units with a `char(3)` currency, never float or text.
- [ ] PK is `bigint identity` or UUIDv7; natural key has a UNIQUE constraint.
- [ ] PK/UNIQUE/FK/CHECK/NOT NULL declare the invariants; every FK column indexed.
- [ ] Each index names the query it serves; partial where a minority is queried.
- [ ] Update-heavy? Changing columns unindexed, fillfactor < 100, autovacuum tuned per table.
- [ ] tenant_id/user_id leads keys and indexes if multi-tenant.
- [ ] Partition maths done if time-series and large.

**Migration safety** *(Postgres.FM; Angelakos; Benita; Nasser/Hailey)*
- [ ] Tested on production-sized data (thin clone or synthetic at real size).
- [ ] `SET lock_timeout` plus bounded retry with backoff and jitter on every DDL.
- [ ] Checked `pg_stat_activity` for long, idle-in-transaction or wraparound-vacuum sessions.
- [ ] Indexes via `CREATE/DROP INDEX CONCURRENTLY`; drop any INVALID index left by a failed build.
- [ ] CHECK and FK added `NOT VALID`, then `VALIDATE CONSTRAINT` in a separate transaction; FKs
      lock both tables.
- [ ] NOT NULL via validated `CHECK (col IS NOT NULL)`, then `SET NOT NULL`, then drop the check
      (PG18+: add the NOT NULL constraint `NOT VALID`, then validate it).
- [ ] ADD COLUMN default is constant (volatile defaults rewrite the table).
- [ ] No type change that rewrites a big table; use new column + trigger + batched backfill, or
      new table and swap.
- [ ] Backfills batched (thousands of rows per transaction) with a `WHERE … IS DISTINCT FROM`
      guard so correct rows aren't rewritten.
- [ ] Renames done expand/contract; runs on a direct/session connection.
- [ ] Partitioned parent: `DETACH … CONCURRENTLY` (PG14+); attach after a validated matching CHECK.

**Bulk load / reload** *(Benita; Pavlo; floy)*
- [ ] UNLOGGED staging table → `COPY` sorted by main range column → build indexes and FKs
      (raise `maintenance_work_mem`) → ANALYZE → swap in one short transaction.
- [ ] Never UPDATE every row in place; upsert with `ON CONFLICT … DO UPDATE … WHERE … IS
      DISTINCT FROM excluded`.

**Production guardrails from day one** *(Benita; Fittl; floy; Postgres.FM)*
- [ ] Low default `statement_timeout` (Benita uses 10 s), raised for named jobs.
- [ ] `idle_in_transaction_session_timeout`; `lock_timeout` for DDL.
- [ ] `pg_stat_statements`, `auto_explain` (duration threshold, analyze, buffers), `track_io_timing`.
- [ ] `random_page_cost` and `effective_cache_size` set for the hardware.
- [ ] Pooler in front; alerts on cl_waiting, dead tuples, vacuum age, cache hit ratio, lock waits
      — trends on a log scale, not just thresholds.
- [ ] Named indexes; nightly jobs at off-round minutes (cron spikes cluster at :00 and :30).

**Before partitioning**
- [ ] Rows/day, bytes/row, growth and retention measured; data quality checked for bad dates.
- [ ] Hot queries filter on the key with plan-time-known values (pruned partitions absent from
      EXPLAIN; `pg_locks` shows only the surviving partitions locked).
- [ ] Lock budget: partitions touched × (1 + indexes) ≤ 16 on the common path (pre-PG18).
- [ ] Future partitions pre-created (cron or pg_partman); DEFAULT partition only if monitored.

---

## 4. Failure modes to hunt for in reviews

- A "quick fix" UPDATE with no WHERE, or a bulk upsert that rewrites unchanged rows.
- int4 PKs or random UUIDv4 keys on tables that will grow.
- Indexes on columns updated every write (price, status, last_synced_at) killing HOT updates.
- A full B-tree on a skewed boolean or status; indexes "for every column"; 22 indexes on a table.
- Read-then-write logic (check availability then book, check balance then debit) at READ
  COMMITTED with no lock, conditional update or unique key; no retry on 40001.
- Notebooks, workers or reports holding transactions open on the primary.
- Plain `CREATE INDEX`, `ADD CONSTRAINT` without NOT VALID, or plain DETACH on a hot table.
- Debugging a plan with one parameter value or an added LIMIT; trusting timing without BUFFERS.
- Shipping `enable_seqscan = off` or other planner switches to production.
- Daily partitions with many indexes at high QPS; partitioning as a "speed hack".
- Supplier-specific columns piled into one table; dates, money or codes stored as text.
- Hundreds of backend connections and no pooler; session features used through transaction pooling.
- Sharding before scaling up, tuning autovacuum and checking cache hit ratio.
- *(reviewer additions)* A supplier/payment HTTP call made while a DB transaction is open; deep
  `OFFSET` pagination; string-built SQL; app connecting as the table owner or superuser (RLS
  bypassed); `timestamp` without time zone for real-world instants; no tested restore.

---

## 5. Where the teachers disagree, and how to resolve it

- **Natural vs surrogate keys.** Halperin wants natural keys wherever possible; surrogate PK
  plus UNIQUE natural key wins (natural PK only for small authority-issued domains). His
  clustered-hotspot worry is SQL Server-specific.
- **JSON.** Halperin says never; use `jsonb` for raw, rarely-filtered payloads, promote the rest.
- **Every update adds index entries?** Nasser says yes; Momjian's HOT explanation is right.
- **Idle connections harmless?** Momjian says yes; not idle-in-transaction, replication slots
  or `hot_standby_feedback`.
- **Postgres vs InnoDB for churn.** Dicken notes InnoDB's undo log bounds bloat better for
  constant-overwrite workloads; in Postgres, design append-only or HOT-friendly instead.
- **Smaller partitions vs fewer partitions.** Angelakos favours partitions small enough to
  vacuum; Hailey's outage shows the lock cliff. Resolve with monthly (weekly at very high
  volume), lean indexes and PG18+.
- **Schema-per-tenant.** Erdogan rejects it for catalog bloat; Citus 12+ schema sharding softens
  this. Default to shared tables + tenant_id.
- **Attaching a huge legacy partition.** Angelakos edits `pg_constraint` directly; use
  `NOT VALID` + `VALIDATE CONSTRAINT` + ATTACH instead (supported, non-blocking).
- **"Invisible index" via transactional DROP.** Benita's trick locks the table; use hypopg or
  session `enable_*` switches.
- **PgBouncer pool mode.** The talk ran statement mode everywhere (stored-procedure-only access);
  today use transaction mode for app traffic, session mode for migrations and LISTEN.
- **Hash vs B-tree.** PG13 dedup narrows the gap; hash still wins for long near-unique keys.

---

## 6. Applying this to Sam's work

- **Trameter bookings and supplier syncs.** Never book on a plain read-then-write: use a
  conditional UPDATE, `FOR UPDATE`, or a unique idempotency key, with a 40001 retry under
  stronger isolation. Upsert supplier rows with an `IS DISTINCT FROM` guard. Common `product`
  core plus per-supplier extension tables (or raw `jsonb` with promoted fields), natural key
  `(supplier, supplier_product_code)` UNIQUE, bigint/UUIDv7 PK. Partial indexes on rare
  statuses (`pending`, `failed`); keep churny price/availability columns unindexed with
  fillfactor ~70–90. Workers go through PgBouncer in transaction mode; check `pg_locks.fastpath`
  under load. Range-partition bookings and rate snapshots monthly once size demands it.
  Never hold a transaction open across a Viator/RateHawk call: record intent, commit, call the
  supplier with the idempotency key, then record the result (outbox pattern, section 7).
- **GeoNames 6M-row master dataset.** Use `geonameid` as the key and ISO-2 `char(2)` for
  country; no `''`/`00` sentinels. Reload via UNLOGGED staging + sorted COPY + indexes + ANALYZE
  + swap, never UPDATE-everything. `CREATE STATISTICS (dependencies, mcv)` on country_code,
  admin1_code, feature_code. Composite `(country_code, admin1_code, feature_code)`; stored
  normalised-name column with trigram GIN for fuzzy search; PostGIS `geography` point with a
  GiST index for nearest-X (reviewer addition). Expect seq scans on broad filters
  like `feature_class = 'P'`. No partitioning needed. Treat it as a replicated reference table
  if sharding ever comes.
- **Tereka ledger.** Append-only inserts keyed by `(user_id, …)`, never an updated balance row
  or `month1..month12` columns. Money as numeric/minor units with currency domain. Idempotency
  key as `(user_id, key)` (partition-safe). Reports on a replica or short REPEATABLE READ.
- **Riselist.** brand/tenant_id in every table and every join filter, with row-level security.
  Counters as appended events aggregated later, not hot-row updates; BRIN on event_time plus
  B-tree on `(campaign_id, event_time)`.

---

## 7. Not covered by the sources, but know this

*Reviewer additions (late 2026), not from the videos. Do not credit them to the teachers.*

- **External calls and the outbox.** Never call an HTTP API (supplier, Paystack, email) inside
  a DB transaction: it holds locks and the xmin horizon for seconds, and a rollback cannot undo
  the call. Write the business row plus an `outbox` row in one transaction; a worker
  (`FOR UPDATE SKIP LOCKED`) sends it with an idempotency key and records the result. For
  change streams use logical replication/CDC (Debezium, or a managed equivalent).
- **Pagination.** `OFFSET n` reads and discards n rows, so deep pages get slower and skip or
  repeat rows under writes. Use keyset pagination: `WHERE (created_at, id) < ($1, $2) ORDER BY
  created_at DESC, id DESC LIMIT 50` with a matching composite index.
- **Read replicas.** Replicas lag (ms to minutes). Send read-your-own-write paths (just booked,
  just paid) to the primary or wait for the replica to pass the commit's LSN. Long replica
  queries either get cancelled or, with `hot_standby_feedback`, bloat the primary.
- **Backups and recovery.** Replication is not backup. Run continuous WAL archiving with
  point-in-time recovery (pgBackRest, Barman, or the managed service's PITR), set an RPO/RTO,
  and rehearse a restore on a schedule; an untested backup is a hope. Use `pg_dump` for
  logical copies, not as the only backup.
- **High availability and upgrades.** Use a managed service or Patroni for automatic failover;
  apps must reconnect and retry. Major upgrades via `pg_upgrade --link` (minutes) or logical
  replication to a new cluster (near-zero downtime). Stay within community support (5 years).
- **Time and text types.** `timestamptz` for instants (store UTC, render in the user's zone);
  `date` for calendar dates such as check-in; `text` plus a CHECK instead of `varchar(n)`;
  `numeric` or integer minor units for money (kobo for NGN).
- **Security basics.** Parameterised queries only. The app connects as a least-privilege role,
  never the owner or superuser, otherwise row-level security is skipped (or use `FORCE ROW
  LEVEL SECURITY`). With transaction pooling set tenant context via `SET LOCAL` or
  `set_config(..., true)` inside each transaction. TLS on every connection; secrets in a vault.
- **Queues in Postgres:** `SKIP LOCKED` tables (or pgmq, River); purge done jobs to avoid bloat.
- **Search and AI.** `tsvector` + GIN for keywords, `pg_trgm` for fuzzy names, pgvector HNSW
  for embeddings (check recall with real filters applied); dedicated engines only when needed.
- **Analytics belongs elsewhere:** DuckDB, ClickHouse or BigQuery fed by CDC/Parquet exports.
- **Recent versions.** PG18: async I/O (`io_method`), native `uuidv7()`, B-tree skip scan,
  virtual generated columns by default, OAuth auth, `EXPLAIN ANALYZE` shows BUFFERS, planner
  stats kept across `pg_upgrade`. PG19 (Nov 2026): `REPACK (CONCURRENTLY)` replaces VACUUM
  FULL/CLUSTER for online rebuilds, parallel autovacuum of indexes, `max_locks_per_transaction`
  default 128, `log_lock_waits` on and JIT off by default, lz4 TOAST compression by default.
- **Managed Postgres** (Neon, Supabase, RDS/Aurora, Cloud SQL/AlloyDB, Azure, PlanetScale)
  differ on extensions, poolers and PITR; confirm PostGIS/pgvector/pg_partman support first.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**GitLab — the backup that never existed (2017).** While rebuilding a broken replica, an engineer
ran a delete on the primary's data directory; about 300 GB went before it was stopped. The daily
pg_dump job had been failing silently (pg_dump 9.2 against Postgres 9.6, alert emails rejected),
so the S3 bucket was empty. They restored from a 6-hour-old LVM snapshot: about 18 hours down, and
roughly 5,000 projects, 5,000 comments and 700 users' data lost. **Lesson:** a backup counts only
once a restore is tested automatically and someone owns it; give Tereka and Trameter PITR and a
scheduled restore drill. Source: [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/)

**Sentry — transaction ID wraparound (2015).** Autovacuum could not keep up (3 workers, high
`autovacuum_freeze_max_age`, cost delay throttling), so Postgres stopped accepting writes to
protect itself, for most of a US working day. They recovered by letting vacuums finish on bigger
hardware and truncating one large non-critical table, then retuned autovacuum (6 workers, zero
cost delay, lower freeze age). **Lesson:** "tune autovacuum early" is an outage-prevention task;
alert on `age(datfrozenxid)` long before the limit. Source: [Transaction ID Wraparound in Postgres](https://blog.sentry.io/transaction-id-wraparound-in-postgres/)

**GoCardless — 15 seconds of downtime from an "empty" FK (2015).** A migration added foreign keys
from new, unused tables to a busy parent table. Adding an FK takes a strong lock on both tables;
it queued behind a long-running SELECT, and every later API query on the parent queued behind it.
**Lesson:** the lock-queue rule in section 2 applies even to "trivial" DDL; always `lock_timeout`,
kill long queries on the primary, and enable `log_lock_waits`. Source: [Zero-downtime Postgres migrations: the hard parts](https://gocardless.com/blog/zero-downtime-postgres-migrations-the-hard-parts/)

**Uber — leaving Postgres over write amplification (2016).** Uber described one logical update
forcing several physical writes (every index points at the tuple's physical location), physical
WAL replication too heavy for cross-datacentre links, replica queries conflicting with replay, and
painful major upgrades; they moved that workload to MySQL. **Lesson:** this is the HOT and
lean-index argument at scale: on churny tables (supplier prices, availability) keep updated
columns unindexed and measure HOT ratio. Source: [Why Uber Engineering Switched from Postgres to MySQL](https://www.uber.com/blog/postgres-to-mysql-migration/)

**Figma — scaling Postgres about 100x since 2020 (2024).** Starting from one Postgres on AWS's
largest instance, they added replicas, caching and a dozen vertically split databases, then
horizontally sharded tables by keys such as UserID, FileID and OrgID behind a Go proxy (DBProxy).
"Logical" sharding via views came first and could be reverted by config; the first physical shard
shipped in September 2023 after about nine months. **Lesson:** scale up and split by domain
before sharding, and pick shard keys now by putting tenant/user ids in every table. Source: [How Figma's databases team lived to tell the scale](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)

**Stripe — idempotency keys for safe retries (2017).** Clients send an `Idempotency-Key` on every
mutating request; a retry with the same key returns the stored result instead of charging twice,
and clients retry with exponential backoff plus jitter. **Lesson:** back this with a UNIQUE
`(user_id, key)` constraint; use the same pattern for Trameter supplier bookings and Tereka
payment events. Source: [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)

**Paystack — 11 production databases upgraded with zero incidents (2026).** Facing the end of
Aurora MySQL v2, Paystack audited every app and job (4–6 weeks), ran upgrade checkers and staging
rehearsals (which exposed replication problems on a cluster with widened integer columns), froze
DDL, and did blue-green cutovers by switching CNAMEs. The work fit a 3-hour window, finishing in
under 2. **Lesson:** major-version upgrades are rehearsed projects; apps should reach the
database through one swappable name. Source: [How we pulled off a zero incident migration across 11 production databases](https://paystack.com/blog/engineering-design/how-we-pulled-off-a-zero-incident-migration-across-11-production-databases)

## 8. Where to look in `references/`

| File | What it covers |
|---|---|
| `db-a-nasser-maloney-benita-momjian-erdogan.md` | Postgres heap/pages/ctid and MVCC (Nasser); indexing with EXPLAIN walkthroughs, composite/partial/BRIN (Maloney); covering, partial, expression, hash, BRIN in Django (Benita); pg_stats, correlation, bulk loads, UUIDv7 (Benita SQL Tricks); snapshots, pruning, VACUUM, HOT (Momjian); scale-up vs out and multi-tenant modelling (Erdogan) |
| `db-b-floy-halperin-fittl-pavlo.md` | Query planning, cost model, statistics, cost constants (floy); schema design errors, keys, cost of change (Halperin); EXPLAIN (ANALYZE, BUFFERS), extended stats, join planning (Fittl); B+tree internals, composites, bulk build (Pavlo) |
| `db-c-dicken-samokhvalov-speaker-angelakos-nasser.md` | ACID and isolation levels (Dicken); zero-downtime migrations and lock queues (Postgres.FM); PgBouncer pooling, routing, queuing; partitioning in production (Angelakos); partition lock-manager outage (Nasser on Hailey) |
| `INDEX.md` | Every video with its line number |
