# db-c — cross-cutting principles

1. **Choose isolation per transaction, not per database.** Postgres defaults to READ COMMITTED, which permits lost updates and write skew in read-then-write logic. Use FOR UPDATE, atomic conditional UPDATEs, unique constraints, or SERIALIZABLE/REPEATABLE READ plus a retry loop on SQLSTATE 40001. Same-named levels behave differently across engines. (Dicken, DDIA ch.7)
2. **Consistency is partly your job.** The DB only enforces what you declare: PK, UNIQUE, FK, CHECK, NOT NULL. Declare invariants in the schema, especially for money and bookings. Schemaless JSON trades away exactly this. (Dicken; Postgres.FM)
3. **In Postgres, every UPDATE is an INSERT of a new tuple.** Dead versions linger until vacuum. Churn creates bloat, and autovacuum can fall behind. VACUUM FULL reclaims space but locks the table, so prefer pg_repack/pg_squeeze. Append-only designs (ledgers, events) fit MVCC best. (Dicken; Nasser/Hailey: 10M rows × 3 updates/day)
4. **Long transactions are poison.** They pin old row versions (bloat), block vacuum and freezing, hold locks until commit, make PgBouncer PAUSE hang, and make DDL queue. Enforce statement_timeout and idle_in_transaction_session_timeout, and keep analytics off the OLTP primary. (Dicken; Postgres.FM; PgBouncer talk)
5. **The lock queue is the hidden outage.** A DDL needing a 1 ms ACCESS EXCLUSIVE lock, waiting behind a long transaction or a wraparound vacuum, blocks every SELECT queued after it. Always run DDL with `lock_timeout` (around 100–500 ms) and retry with backoff and jitter. (Postgres.FM)
6. **Never rewrite or scan a big table under an exclusive lock.** Use CREATE/DROP INDEX CONCURRENTLY. Add constraints as NOT VALID, then VALIDATE separately. Do NOT NULL via a validated CHECK. Backfill in batches. Use expand/contract for renames and type changes. (Postgres.FM; Angelakos)
7. **Use bigint/UUIDv7 keys from day one.** An int4 to int8 PK migration on a billion-row table is a multi-step, multi-day project people get paid six figures to do. (Postgres.FM)
8. **Test migrations and partition schemes at production scale.** Lock and rewrite problems are invisible on small dev DBs and appear suddenly with traffic. Use thin clones or synthetic data at real size. (Postgres.FM; Nasser/Hailey)
9. **Put a queue in front of the database.** DB concurrency is finite (about cores × small factor). Internet demand isn't. A pooler with a small backend pool turns overload into brief waiting instead of errors or thrashing. Monitor cl_waiting/maxwait as the saturation signal. (PgBouncer talk)
10. **Decouple apps from DB topology.** Apps connect to a local pooler or a single endpoint, and one config layer knows where the databases live. Failovers and moves become one change plus PAUSE/RESUME, not a fleet-wide redeploy. (PgBouncer talk)
11. **Know your pool mode's contract.** Transaction or statement pooling breaks session state (SET, advisory locks, LISTEN/NOTIFY, temp tables). Prepared statements need PgBouncer 1.21+. Run migrations on direct or session connections. (PgBouncer talk, with updates)
12. **Partition for manageability, not as a speed hack.** Wins: pruning (key in WHERE), retention by DROP instead of DELETE, per-partition vacuum and freeze, escaping the 32 TB table limit. It is not sharding and not a fix for bad design. (Angelakos)
13. **Dimension before you partition.** Rows/day × bytes × growth × retention determines the method (range/list/hash) and granularity. Pick a stable, query-aligned key with enough cardinality. Partitions can be unequal (monthly hot, yearly cold). Partition early; retrofitting a live 20 TB table needs hacks. (Angelakos)
14. **Partition count has a cost curve with a cliff.** Locks per query ≈ partitions touched × (1 + indexes). Beyond 16 fast-path slots per backend (pre-PG18), locks go to the shared lock manager, and at high QPS LWLock:LockManager waits explode suddenly. Prefer fewer, larger partitions and lean indexes. Make pruning happen at plan time. (Nasser/Hailey)
15. **DDL on partitioned parents is dangerous.** Plain DETACH, DROP INDEX and similar take ACCESS EXCLUSIVE on the parent and block all reads. Use DETACH ... CONCURRENTLY (PG14+), CONCURRENTLY index ops, and lock_timeout. Attach big tables after validating a matching CHECK to skip the scan. (Nasser/Hailey; Angelakos)
16. **Stay on recent Postgres majors.** PG11 brought instant ADD COLUMN DEFAULT and partition basics. PG12 brought NOT NULL via CHECK and cheaper ATTACH. PG14 brought DETACH CONCURRENTLY. PG18 brought scalable fast-path lock slots. Many classic outages are fixed in newer versions. (Postgres.FM; Angelakos; Nasser)
17. **Durability = replication topology.** fsync on one box isn't durable against disk or data-centre loss. Decide copies, zones/regions and sync vs async explicitly, trading latency against loss. (Dicken)
18. **Watch the leading indicators on a log scale.** Lock-manager waits, cl_waiting, dead tuples, vacuum age and lock waits creep up for weeks before the wall. Alert on trends, not just thresholds. (Nasser/Hailey; PgBouncer talk)

---

## Ben Dicken (PlanetScale) — Transactions, ACID, and Isolation levels. Designing Data-Intensive Apps chapter 7 (https://www.youtube.com/watch?v=AiYvR8yBMaU)
**Core idea in one line:** transactions let many concurrent clients act as if they were alone, and the isolation level plus the MVCC storage design (Postgres tuple versions vs MySQL undo log) decide what anomalies you can see and what operational cost (bloat, vacuum, long-transaction pain) you pay.

**Mental models / first principles**
- A relational DB's big selling point is that it absorbs the hard problems of concurrent reads/writes, partial failures and hardware loss so the app doesn't have to hand-code locks and critical sections.
- ACID, unpacked:
  - *Atomicity*: a transaction (one statement or many) fully commits or fully disappears. Example: inserting 10 rows where row 6 violates a unique constraint must leave zero rows, not five.
  - *Consistency*: the weakest letter. The DB supplies tools (PKs, unique, FK, check constraints) but correctness of what you insert is the engineer's job. Kleppmann and Dicken both say it is really an application property.
  - *Isolation*: the real meat; it is about concurrency. Each connection should get a consistent view and not have to resolve conflicts itself.
  - *Durability*: locally = WAL + fsync + checksums; in the modern sense = replication. A single perfect disk still dies in a data-centre fire, so real durability means 2–3+ copies (some cloud DBs write 6 copies), ideally across zones/regions. Synchronous cross-globe replication is usually a bad latency trade.

**Mechanisms**
- Isolation levels (SQL standard names, but semantics differ per engine): read uncommitted < read committed < repeatable read (≈ snapshot isolation) < serializable.
- Snapshot isolation: when a transaction (or a single statement) starts, it sees the data as of that moment for its whole life, whether it lasts 2 ms or an hour.
- Postgres MVCC: an UPDATE never changes a row in place. It writes a whole new tuple (even if one column changed) into the heap. Each tuple carries hidden xmin (creating txid) and xmax (txid that deleted/superseded it). A transaction uses its snapshot to decide which version is visible. Old versions stay until no running transaction can need them.
- Cleanup: autovacuum (or manual VACUUM) scans for dead tuples older than the oldest running snapshot and marks that space reusable (it does not shrink the file). Later inserts/updates that fit can reuse the slots. VACUUM FULL rewrites/compacts the table and returns disk space but takes an ACCESS EXCLUSIVE lock for the duration, so it is painful on big tables; pg_squeeze / pg_repack do online rebuilds. Vacuum also freezes old txids to prevent transaction-ID wraparound.
- Bloat: under heavy update/delete churn autovacuum can fall behind; a table can occupy e.g. 100 GB on disk with only 30 GB of live data.
- MySQL/InnoDB: updates in place in the clustered B-tree and records the prior values in an undo log. Old snapshots are rebuilt by walking undo records backward. Undo is purged once no transaction needs it. Bloat is bounded more tightly than in Postgres, but you maintain an extra structure.
- Serializable: the result must equal some one-at-a-time order. It costs more waiting and aborts; deadlocks (A waits on B, B on A) get resolved by killing one transaction.
- Read uncommitted: you can see other transactions' uncommitted writes (dirty reads). Fast, but it breaks isolation.

**Decisions & trade-offs**
- Postgres's append-new-version model makes writes simple (every update is an insert) but turns vacuum, bloat and wraparound into ongoing ops work. It fits read-heavy loads or loads with quiet windows for maintenance. Heavy-churn workloads (constant overwrite/expire) can do better on InnoDB's undo-log design. "Postgres is popular" does not mean it is better for every workload.
- Stronger isolation means fewer anomalies but more locking, waiting and retries. Pick per transaction, not globally.
- Read uncommitted: basically never. At most for approximate counters (view counts), and even there read committed plus good schema design is the better answer. Never for money.

**Rules of thumb**
- Keep OLTP transactions short. A long-running transaction (an hour-long analytics query) pins old row versions in Postgres (blocking vacuum, growing bloat) and grows the undo log in MySQL (slowing reads that must walk it). Put analytics on a replica or warehouse.
- Use DB constraints as your consistency backstop. Don't trust app code alone.
- Think about durability as a replication topology question (how many copies, where, sync or async), not just "the DB fsyncs".
- Watch dead-tuple counts and autovacuum lag on hot tables.

**Gotchas / corrections**
- (note: Dicken was unsure of Postgres's default isolation. It is READ COMMITTED; MySQL/InnoDB's default is REPEATABLE READ.)
- (note: in Postgres, READ UNCOMMITTED behaves exactly like READ COMMITTED, so dirty reads never happen. Postgres REPEATABLE READ is true snapshot isolation: a concurrent update to the same row aborts with a serialization failure (SQLSTATE 40001), which the app must retry. It still allows write skew. Postgres SERIALIZABLE uses SSI (predicate tracking plus aborts), not heavy table locking, so it is cheaper than he implied but you must retry on 40001.)
- (note: MySQL RR differs. Plain SELECTs read the snapshot, but locking reads/updates see the latest committed data and use gap/next-key locks, so the "same name" levels give different anomaly behaviour across engines. Kleppmann's point.)
- (note: replicas. Postgres physical standbys replay vacuum's effects from WAL and don't vacuum themselves. Long queries on a standby can either be cancelled by replay conflicts or, with hot_standby_feedback=on, hold back vacuum on the primary and cause bloat there.)
- (note: the 1st-edition DDIA (2017) is what he read. The 2nd edition is due around 2026.)

**Relevance to Sam**
- Trameter bookings / supplier inventory and Tereka ledger: never rely on the default READ COMMITTED for read-then-write logic (check availability, then book; check balance, then debit). Use SELECT ... FOR UPDATE, atomic conditional UPDATEs (`UPDATE ... SET qty=qty-1 WHERE qty>0`), unique constraints on idempotency keys, or SERIALIZABLE with a retry loop on 40001.
- Tereka's ledger should be append-only inserts (no in-place balance updates). That fits Postgres MVCC well: no dead tuples from churn, and balances come from sums or snapshot rows.
- The 6M-row GeoNames master table: bulk re-loads done as UPDATE-everything double the heap with dead tuples. Prefer load-into-new-table plus swap, or run VACUUM (ANALYZE) after big batches. Never keep a multi-hour pipeline transaction open against the production primary.
- Riselist campaign counters (views, clicks) are high-churn updates. Batch them, or append events and aggregate, so autovacuum isn't fighting hot-row update storms. Lower autovacuum_vacuum_scale_factor on those tables.

## Nikolay Samokhvalov & Michael Christofides (Postgres.FM) — Zero-downtime migrations | Postgres.FM 048 (https://www.youtube.com/watch?v=mr_J5v398Qo)
**Core idea in one line:** almost every Postgres schema change needs an exclusive lock at some point. "Zero-downtime" (better: *online*) migrations come from keeping that lock tiny, never holding it while you rewrite or scan a big table, and never letting a stuck lock request queue up all other traffic.

**Mental models / first principles**
- Schema changes are inevitable. "Put everything in JSON so we never migrate" trades away validation and data quality, which is fatal for billing and money systems. Normalisation (and deliberate denormalisation) stays in the toolbox.
- Prefer the term *online operation* over zero-downtime. Blocking one table is "partial downtime": that table's traffic stalls while everything else is fine.
- The three classes of danger (Nikolay's taxonomy):
  1. **Full table rewrite under an exclusive lock.** Example: `ALTER COLUMN id TYPE int8` on a 1B-row table. No one can even SELECT until it finishes.
  2. **Full table scan under an exclusive lock.** No rewrite, but Postgres must read every row to validate: adding a NOT NULL, or a CHECK/FK without NOT VALID.
  3. **Lock-queue pile-up (the nasty one).** The DDL needs only ~1 ms of ACCESS EXCLUSIVE to edit catalogs. But it can't get it because a long transaction (even an idle-in-transaction session that read the table) or an anti-wraparound autovacuum (which does not yield) holds a conflicting lock. While the DDL waits, *every* later query on that table, including plain SELECTs, queues behind it. A one-line `ADD COLUMN` takes the table down for minutes. It is invisible until you reach thousands of TPS.

**Mechanisms / recipes**
- **lock_timeout + retries.** Set `lock_timeout` (e.g. 100 ms–~500 ms, tied to what users perceive as slow) on the DDL session. If the lock isn't acquired, fail fast and retry with backoff and jitter, a bounded number of times. Accept that a deploy may fail and be retried later. Prefer lock_timeout over statement_timeout: statement_timeout caps the whole statement, including legit DML/SELECTs in the same transaction, while lock_timeout only caps lock waiting. Put lock-taking steps as late in the transaction as possible, since locks are held until commit/rollback.
- **Blocked by anti-wraparound autovacuum:** you can terminate it, but start your lock attempt *first*, then kill the autovacuum. Otherwise autovacuum restarts and grabs the lock before you do.
- **Indexes:** `CREATE INDEX CONCURRENTLY` / `CREATE UNIQUE INDEX CONCURRENTLY` are online. A plain CREATE INDEX blocks writes. Concurrent builds can fail (e.g. on duplicates) and leave an INVALID index to drop and retry.
- **Constraints in two phases:** `ADD CONSTRAINT ... NOT VALID` (brief lock; already enforced for new and updated rows, it only skips existing ones), then `VALIDATE CONSTRAINT` in a separate transaction with a weaker lock that doesn't block normal traffic. Works for CHECK and FK.
- **NOT NULL:** on PG12+, first add `CHECK (col IS NOT NULL) NOT VALID`, validate it, then `SET NOT NULL` (Postgres uses the validated check to skip the scan), then drop the check. Before PG12 they used a trick: add the new column with `DEFAULT -1 NOT NULL` (virtual default from PG11, so no rewrite), backfill in batches, then drop the default.
- **ADD COLUMN with DEFAULT:** before PG11 this rewrote the whole table. Since PG11 a constant default is stored as metadata. (Volatile defaults like random() still rewrite.)
- **int4 to int8 primary key** (Nikolay has done this as paid work for at least 4 companies). Start worrying around 50% of 2.1B. Two approaches:
  - *New column:* add an int8 column, sync it with a trigger, backfill in batches, build the unique index concurrently, ensure NOT NULL safely, then swap the PK and rename in one short transaction.
  - *New table* (pg_repack-style): triggers log changes to a delta table, copy a snapshot, rebuild indexes/constraints/FKs, apply the delta in steps (only the final delta goes inside the rename transaction).
- **Foreign keys** lock *both* tables (with different lock modes). This bit GoCardless. Partitioned tables complicate FK propagation to partitions. Read the docs or source, and test.
- Renames break multiple app versions running at once (rolling deploys). Use an expand/contract approach (add new, dual-write, migrate reads, drop old) rather than a straight rename.
- Recent Postgres added some non-blocking partition ops (e.g. `DETACH PARTITION CONCURRENTLY`, PG14).

**Decisions & trade-offs**
- Simple single-statement DDL is fine on small or quiet tables. Past a few million rows or meaningful TPS, use the multi-step online pattern every time.
- New-column vs new-table for type changes: new-column is simpler. New-table (pg_repack-like) also de-bloats but is more complex (FKs, indexes, delta replay).

**Rules of thumb / checklist**
- Use bigint (int8) or UUIDv7 for every new PK. Never int4. It avoids the most expensive migration later.
- Every DDL in CI/CD runs with `SET lock_timeout` plus a retry wrapper. GitLab's migration helpers are the reference implementation and worth reading even if you don't use Ruby.
- Before deploy, check `pg_stat_activity` for long or idle-in-transaction sessions and wraparound vacuums. Set `idle_in_transaction_session_timeout`.
- Test migrations on production-sized data. Thin clones (Database Lab Engine / DBLab) or synthetic data at real scale catch rewrites and scans that tiny dev DBs hide.
- Batch large backfills (thousands of rows per transaction) to limit lock time, WAL bursts, replica lag and bloat.
- "Our migrations are fine" usually means "we haven't hit the case yet". A 1-second stall becomes 10 s, then minutes, as traffic grows.

**Failure modes**
- An innocent `ALTER TABLE ADD COLUMN` causes a multi-minute partial outage via lock queueing behind a long transaction.
- A pre-PG11 ADD COLUMN DEFAULT rewrote a huge table.
- An FK addition locked the referenced table too (GoCardless).
- int4 PK exhaustion forced an emergency type change.
- (note: the transcript is from ~2023. As of PG17/18 the core advice is unchanged; Postgres still has no built-in lock-retry for DDL. PG18 also allows NOT NULL constraints to be added as NOT VALID. Check your version's docs.)

**Relevance to Sam**
- Trameter bookings/supplier tables and Tereka ledgers: wrap every migration in lock_timeout plus retry. Add FKs and CHECKs as NOT VALID then VALIDATE. Build indexes CONCURRENTLY. Use bigint/UUIDv7 keys from day one.
- 6M-row GeoNames table: a type change or ADD COLUMN with a volatile default rewrites the whole table. For big reshapes, build a new table and swap names in one quick transaction. Backfill derived columns (normalised names, geohash) in batches.
- Use expand/contract when changing columns that the app and data pipelines read at the same time. Riselist and Trameter likely deploy app servers and pipelines on different schedules.

## Postgres Conference speaker (likely Peter Eisentraut, then DBA at MeetMe; inferred from the talk) — Connection pooling, routing, and queuing with PgBouncer (https://www.youtube.com/watch?v=CAKI_eZiRAU)
**Core idea in one line:** PgBouncer is a lightweight Postgres-protocol proxy. Its biggest value is not cheaper connects but *queuing* (capping concurrent backend work so the DB never thrashes), *routing* (apps only know "localhost:port") and *online maintenance* (PAUSE/RESUME, socket-handoff restarts).

**Mental models / first principles**
- Think of the proxy like an HTTP proxy for the Postgres wire protocol. It reads just enough of the protocol to decide where a connection goes, then forwards bytes both ways.
- Opening a Postgres connection is expensive (a process fork plus auth plus catalog cache warm-up). Pooling was born for 1990s/PHP-style "connect per page".
- The DB has a hard ceiling of useful concurrency (roughly proportional to CPU cores and disks). Internet-facing apps have effectively unbounded incoming demand. Something must turn excess demand into *waiting* rather than *errors* or *thrashing*. A queue in front of the DB does that.
- "Plumbing": in multi-hop setups you are sizing pipes at every hop (app pools, local bouncers, central bouncers, max_connections). Mismatches cause bursts or back-ups.

**Mechanisms (with his numbers; simple C benchmarks, 10k iterations)**
- Connect and disconnect 10,000 times: direct to Postgres ~24 s, via PgBouncer ~4 s, via a naive Python proxy he wrote ~10 s. Even a dumb proxy beats direct connects.
- Connect + `SELECT 1` + disconnect, 10k times: direct ~27 s, PgBouncer ~7 s, Python proxy ~13 s.
- One persistent connection, 100k queries: direct ~7 s, PgBouncer ~11 s, Pgpool ~12 s, Python proxy ~21 s. So the proxy adds per-query latency. It is noticeable for trivial queries and fades as query work grows.
- Pgpool crashed on his connect-heavy tests. It also doesn't pool connections to the `postgres` database at all, which skewed his first benchmark.
- Config is an ini file. `[databases]` maps a logical DB name to a real connection string (unknown names get rejected). `[pgbouncer]` holds the listen port (6432 by convention), `default_pool_size` (default 20), and `reserve_pool_size` / `reserve_pool_timeout` (e.g. open 5 extra connections if a client waits 3 s+).
- Admin console: connect to the virtual `pgbouncer` DB. `SHOW POOLS` gives cl_active, cl_waiting, sv_active, maxwait. Feed these into monitoring and alert on cl_waiting/maxwait. Sustained waiting means you need more DB capacity, sharding or query tuning.
- **Routing architecture at MeetMe:** a PgBouncer on every app host on localhost (pooling plus "connect to localhost" simplicity). This feeds a central tier of several PgBouncers behind a load balancer, on separate hardware. Only that tier knows where every database lives. Failover or moving a DB means editing one config and reloading, almost atomically, instead of pushing to hundreds of hosts (some of which may be down). Cost: an extra hop of latency, acceptable since caches sit in front. It mirrors team boundaries (Conway's law).
- **PAUSE db / RESUME db:** waits for in-flight queries to finish, then holds new ones (clients just see a brief stall). Restart or move Postgres, then resume, and clients notice only a few seconds of latency. Long-running queries make PAUSE hang, so enforce statement timeouts. `KILL db` is the blunt fallback.
- **Online restart `-R`:** the new process connects to the old one, takes over its sockets, then kills it, with no dropped clients. Check that your init/systemd script really does this rather than stop/sleep/start. Use RELOAD for most config changes. Restart only for upgrades or port changes.
- Single-process, libevent-based, effectively one CPU (Redis-like). It handled tens of thousands of client connections for them. You can run several per box.
- **Pool modes:** session (a client keeps one server connection), transaction (returned at commit), statement (returned after each statement; multi-statement transactions are forbidden). MeetMe used *statement* mode for everything because all app access went through stored procedures. They lost prepared statements and session state but got maximum multiplexing.

**Decisions & trade-offs**
- PgBouncer: lightweight, fast, does one job. Pgpool-II: parses SQL, splits reads and writes, load-balances, health-checks, but is heavier and was buggier in his tests.
- Virtual IPs for failover: simpler conceptually but not protocol-aware, so they break live connections. PgBouncer PAUSE is protocol-aware.
- Pool size: keep backend connections small (tens to low hundreds, never ~1000), proportional to cores, and let clients queue.

**Rules of thumb**
- Hard-code nothing. Apps connect to a local bouncer, and one config file knows topology. Hunting down rogue hard-coded hostnames in cron jobs was a year of his job.
- Monitor cl_waiting and maxwait. They are the earliest saturation signal.
- Use statement_timeout and idle-in-transaction timeouts so PAUSE and failovers complete.
- Don't run a single central bouncer (single point of failure). Run several, spread across hardware.

**Outdated / gotchas**
- (note: talk is ~2016. PgBouncer has supported TLS on both sides since 1.7. It has auth_query (look up passwords in Postgres), HBA-style auth (1.17+), multi-process on one port via so_reuseport (1.12+), and protocol-level named prepared statement support in transaction mode (1.21, 2023). It is actively maintained by a community team (some at Microsoft/Citus). His "weak auth/no SSL, doubtful maintenance" points no longer hold.)
- (note: transaction mode is today's common default. It breaks session features: SET without LOCAL, advisory session locks, LISTEN/NOTIFY, temp tables and WITH HOLD cursors. Use session mode for migrations or LISTEN.)
- (note: modern alternatives include PgCat and Supavisor (sharding/routing, multi-threaded), Odyssey, and managed poolers such as RDS Proxy and the poolers in Neon, PlanetScale and Supabase.)

**Relevance to Sam**
- Trameter API servers and supplier-sync workers (Viator/RateHawk fan-out with high concurrency) should go through PgBouncer in transaction mode with a small backend pool, so a burst of async workers queues instead of exhausting max_connections. Set pool sizes so the sum across pools stays well below max_connections.
- Run migrations and LISTEN/NOTIFY-based jobs on a direct or session-mode connection, not the transaction pool.
- Alert on cl_waiting. For Tereka and Riselist launch spikes it is the signal to add read replicas or tune queries before users see errors.
- Use PAUSE/RESUME or a managed equivalent for zero-downtime Postgres upgrades and failovers.

## Jimmy Angelakos (EDB) — PostgreSQL Partitioning in Production: A Practical Guide (https://www.youtube.com/watch?v=edQZauVU-ws)
**Core idea in one line:** partition when size makes a table hard to *manage* (vacuum, freezing, retention, disk), choose the key from how you query and how data ages, size partitions from real ingestion maths, and do it early, because partitioning a live 20 TB table later takes careful lock-free tricks.

**Mental models / first principles**
- Partitioning means splitting one logical table horizontally (by row) into independent child tables. It is mainly a *manageability* tool, with performance gains only under certain conditions.
- It is not a fix for bad design (normalisation, dimensioning). It is not sharding: all partitions live on one node. It is not a generic speed-up: partitioning an ordinary table usually gains nothing.
- Postgres hard limits: DB size effectively unlimited. ~1.4B tables per DB. Max table size 32 TB at the default 8 KB block (about 4.2B blocks), which is reachable today. Partitioning sidesteps it.

**Mechanisms**
- History: inheritance-based partitioning plus constraint exclusion since 8.1 (2005), which was clunky. Declarative partitioning since PG10 (2017): `PARTITION BY RANGE|LIST|HASH (key)`, then `CREATE TABLE child PARTITION OF parent FOR VALUES ...`.
- Range bounds: lower inclusive, upper exclusive. List: explicit values (e.g. 10 status codes give 10 partitions). Hash (PG11+): `MODULUS n REMAINDER r` for near-unique keys, giving roughly even partitions.
- Sub-partitioning: declare a partition itself as `PARTITION BY ...` (e.g. month range, then 4 hash buckets on location_code). You must plan this up front.
- A multi-column range key is NOT sub-partitioning. Bounds compare as a tuple, so (June, 'A..') and (June, 'B..') overlap and the second partition is rejected.
- Benefits:
  - *Partition pruning*: scan only partitions that can match, with smaller indexes too. It requires the key in the WHERE clause.
  - *Cheap retention*: DETACH plus DROP instead of a mass DELETE (which also avoids slow deletion of many files on e.g. XFS).
  - *Vacuum and freeze per partition*: small tables finish vacuum and freeze tuples in time, avoiding bloat and txid wraparound.
  - *Tablespaces* per partition to spread across disks.
- Hidden pitfall of huge tables: Postgres stores tables as 1 GB segment files (compile-time setting). A 20 TB table has about 20,000 files, and older md.c code walked a linked list of segments on page access. It has been optimised since, but still adds cost.
- Version features: PG11 added runtime (dynamic) pruning, default partitions, updates that move rows across partitions, hash partitioning, PKs/indexes on the parent. PG12 added faster COPY and pruning, FKs *referencing* partitioned tables, and ordered scans. PG13 added logical replication of and into partitioned tables, partition-wise joins, and BEFORE row triggers. PG14 added DETACH ... CONCURRENTLY and REINDEX CONCURRENTLY on partitioned tables.

**Decisions & trade-offs**
- Dimensioning first. Measure rows/day and bytes/row, projected growth (25 to 200 locations this year), and retention (e.g. a legal 6 years). Example: 1,000 sensors give about 500M rows/yr. Revisit estimates mid-project.
- Key choice: the column(s) that nearly every query filters on (usually time for transactional/event data). Enough cardinality for the partition count (low-cardinality columns like gender are bad). Stable values, since key updates physically move rows between partitions.
- Partition sizes need not be equal: monthly for hot recent data, yearly for cold history. His example targeted about 30 GB per monthly partition.
- Core Postgres does not auto-create partitions (use cron or pg_partman), cannot merge or split, and cannot place partitions on other nodes (needs FDW or Citus).

**Live-migration recipe (20 TB OLTP table, vacuum running for a month without finishing, queries slowing)**
- Constraints: no ACCESS EXCLUSIVE lock for long, no I/O or disk blow-up (can't copy 20 TB into a new table), no inconsistent or partial view of the data.
- Steps, in ONE short transaction:
  1. Rename the big table and its indexes to *_legacy.
  2. Create the new partitioned parent under the original name, with its indexes (they propagate to future partitions).
  3. Create the partition for current and future data.
  4. Attach the legacy table as a partition covering [min(date), cutover).
- The ATTACH would normally scan 20 TB to prove the bounds. His hack: add a matching CHECK ... NOT VALID, then directly `UPDATE pg_constraint SET convalidated = true`, and attach. Milliseconds of locking.
- Then, at your own pace (quiet hours, batches), move data with `WITH moved AS (DELETE FROM legacy WHERE date range RETURNING *) INSERT INTO parent SELECT * FROM moved`. Rows vanish from one side and appear in the other atomically. Make sure the target partition exists first.
- (note: editing pg_catalog is unsupported and risky. A bad row would silently violate the partition bound. The safer standard route gets the same result: `ADD CONSTRAINT ... CHECK (...) NOT VALID`, then `VALIDATE CONSTRAINT` (SHARE UPDATE EXCLUSIVE, so reads and writes continue, just slowly on 20 TB), then ATTACH. PG skips the scan when a validated CHECK implies the bound. Since PG12, ATTACH PARTITION takes only SHARE UPDATE EXCLUSIVE on the parent.)

**Rules of thumb**
- Partition early, while the table is still small enough to rebuild. Retrofitting is where the hacks come from.
- Stay on a recent major version; partitioning improves every release.
- Pre-create future partitions automatically, and keep a DEFAULT partition only if you monitor it. A big default partition makes creating new partitions slow, because the default must be scanned.
- Check data quality before choosing bounds (e.g. future-dated rows).
- (note: unique/PK constraints on a partitioned table must include the partition key. No global unique indexes as of PG18.)
- (note: PG17 committed MERGE/SPLIT PARTITION but reverted it before release. As of PG18 core still lacks them; pg_partman covers automation.)
- (note: talk is from 2021 (PG13 era). Later releases improved planning with thousands of partitions, but keep counts to hundreds to low thousands; per-partition planning and locking costs still exist.)

**Relevance to Sam**
- Trameter bookings and supplier price/availability snapshots, Riselist campaign event streams, Tereka ledger entries: these are time-series. Range-partition by created_at or booking date (monthly). Retention becomes DROP PARTITION, and vacuum/freeze stay healthy. Include the date in hot queries so pruning works.
- The 6M-row GeoNames master table does NOT need partitioning. It fits comfortably in one table. Good indexes (B-tree on IDs and normalised names, GiST/SP-GiST on geometry, trigram GIN for fuzzy names) matter far more. If anything, list-partition by country only if you routinely reload one country at a time and want DETACH/ATTACH swaps.
- Tereka per-user data could use hash partitioning on user_id only at very large scale. A unique constraint must include the key, so idempotency keys should be (user_id, key) pairs.

## Hussein Nasser (on Kyle Hailey's blog "Postgres Partition Pains: Lock Manager Waits") — They Enabled Postgres Partitioning and their Backend fell apart (https://www.youtube.com/watch?v=YPorP8BsF_c)
**Core idea in one line:** every partition *and every index on it* is a separate relation that a query must lock. Too many partitions × many indexes overflows Postgres's 16 per-backend fast-path lock slots, and at 10k QPS the shared lock manager becomes a contention wall that hits suddenly, not gradually.

**Case study (what broke)**
- Startup on Postgres 13: an 8 TB database, about 10k queries/s, about 10M new orders/day with roughly 3 updates each (about 30M tuple versions/day, since a Postgres UPDATE writes a new tuple).
- The orders table got so big that vacuum stalled and queries slowed. On 1 Apr 2023 they converted it to **daily** range partitions (about 10M rows each). It ran well at first.
- Lock-manager waits began quietly around 11 Apr, visible only on a log-scale chart, at about 12 partitions. They went severe on 6 May, about 40 partitions in. Nginx gateway errors peaked around 1,000/s. Mitigation: detach 7 partitions.
- Arithmetic: the table had **22 indexes**. A query touching N partitions takes AccessShareLock on each partition plus each of its 22 indexes, about 23 × N locks. At 10 partitions that is about 230, at 40 partitions about 880 *per query*. On PG13, even a query whose WHERE clause targets one day still locked all partitions (in their workload).
- Hailey expected latency to rise gradually with partition count. Instead it hit a cliff.

**Mechanisms**
- Table-level lock modes: SELECT takes ACCESS SHARE. INSERT/UPDATE/DELETE take ROW EXCLUSIVE (despite the name, a table-level lock). DDL like DETACH/DROP/VACUUM FULL take ACCESS EXCLUSIVE, which conflicts with everything including SELECT. Indexes are relations and get locked too. Row-level locks are a separate mechanism.
- Each connection is a backend process. Weak locks (ACCESS SHARE, ROW SHARE, ROW EXCLUSIVE) on unshared relations normally go in a per-backend **fast-path** array: `FP_LOCK_SLOTS_PER_BACKEND = 16`, hard-coded in proc.h. Beyond 16 relations, locks go to the **shared lock manager** hash table, protected by LWLock partitions. Thousands of backends contending for it show up as `LWLock:LockManager` wait events.
- Diagnose with `pg_locks.fastpath` (true/false per lock) and wait-event sampling (pg_stat_activity, or AWS Performance Insights in their case). Hailey learned the mechanism mostly from reading the source.
- Locks are held to the end of the transaction, so long transactions make it worse. Short transactions release quickly.

**Remediation and the second wave of pain**
- Moved to **weekly** partitions (about 70M rows each, roughly 7× fewer partitions). Consolidating 7 daily partitions into one weekly one caused more contention.
- Dropping indexes to speed the bulk insert took ACCESS EXCLUSIVE locks. Plain DROP INDEX, not CONCURRENTLY.
- DETACH PARTITION (pre-PG14) takes ACCESS EXCLUSIVE on the *parent*, so the entire orders table was blocked, even reads. They had to kill sessions. PG14's `DETACH PARTITION ... CONCURRENTLY` takes a weaker lock, so selects and DML continue (it blocks other DDL and vacuum on it and can't run inside a transaction block).
- Weekly partitions only buy time (4–6 months by their estimate). The real fixes are fewer partitions per query, fewer indexes, upgrading, and pruning that limits locking.

**Decisions & trade-offs**
- Smaller partitions mean faster vacuum and pruning, but more relations: more planning time, more locks per non-pruned query, more catalog and cache memory per backend. Bigger partitions mean the reverse.
- Each extra index costs write amplification *and* a lock per partition per query. Audit them: 22 indexes is a smell.
- Pruning only helps when the partition key is in the WHERE clause and pruning happens at *plan* time.

**Rules of thumb**
- Budget locks per query: (partitions touched) × (1 + indexes per partition). Keep the common path at or under 16 relations, or expect lock-manager traffic at high QPS.
- Always filter on the partition key with literal or plan-time-known values. Check `EXPLAIN` for "Subplans Removed" and pg_locks for what actually gets locked.
- Use DETACH CONCURRENTLY and CREATE/DROP INDEX CONCURRENTLY. Never plain DDL on a hot partitioned parent. Combine with lock_timeout.
- Watch LockManager waits on a log scale. Early small growth predicts the cliff.
- Load into a fresh unindexed table, then build indexes and ATTACH, instead of dropping indexes on live tables.

**Version notes / corrections**
- (note: plan-time pruning has locked only surviving partitions since roughly PG12. Queries pruned only at *execution* time (generic plans for prepared statements, parameters known only at runtime) still lock all partitions at executor start. That is likely what bit them via the ORM/driver. Hussein's "fixed in PG14" is only partly accurate. Test on your version with pg_locks. A PG18 patch to defer those locks was reverted.)
- (note: **PG18 (Sept 2025) made the fast-path lock slots scale with `max_locks_per_transaction`** instead of a fixed 16, which greatly eases this exact failure. Raising that setting on PG18+ is a real lever.)
- (note: the blog author is Kyle Hailey. Hussein spells it "Haley".)

**Relevance to Sam**
- When partitioning Trameter bookings, supplier rate snapshots or Riselist events, prefer monthly (or weekly at very high volume) over daily, keep partition count modest, and keep indexes per table lean (only the ones queries truly use).
- Supplier-sync fan-out at high concurrency plus a pooler means many backends. Lock-manager contention appears exactly in that pattern. Run on PG18+ and check pg_locks.fastpath under load tests.
- Use prepared statements (asyncpg/SQLAlchemy default to them) carefully with partitioned tables. Generic plans can defeat plan-time pruning. Consider `plan_cache_mode = force_custom_plan` for those queries.
- Retention: DETACH ... CONCURRENTLY then DROP, from a scheduled job with lock_timeout.

