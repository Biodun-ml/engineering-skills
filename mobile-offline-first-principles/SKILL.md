---
name: mobile-offline-first-principles
description: Mobile and offline-first playbook from 14 talks (Kleppmann, Linear's Artman, Entur, Harun Wangereka, Lackner, Meta RN, Theo, Facebook Lite, Google I/O). Use for any app, PWA, sync, cache, outbox or booking flow that must work on cheap Android or bad networks.
---

# Mobile and offline-first from first principles

This skill turns 14 talks into working judgment for building mobile and web apps that stay fast
and usable on cheap Android phones, flaky 2G/3G links and expensive data: PWA vs React Native
vs native, local storage, sync or a mutation queue, booking or payment flows that must not
double-submit, slow startup, janky lists, app size, data cost, first-time internet users.

**How to use it**
1. Follow section 1 for any feature that reads or writes data; section 2 if the platform is open.
2. Run the relevant checklists (section 4) against the design, PR or release build.
3. For depth, use `references/` (`INDEX.md` lists every video with line numbers; or
   `grep -n -i "keyword" references/*.md`). Each section ends with a "Relevance to Sam" note
   (Trameter: travel discovery/booking and the Drive Button widget; Tereka: mobile-first money
   planner for Nigerians; Riselist: creator agency site). "(note: …)" lines and Sam notes are
   helper additions, not the speaker's words. If `references/` is missing, clone
   `Biodun-ml/engineering-skills` (folder `mobile-offline-first-principles/references/`).
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Framework versions and Play thresholds date quickly: follow "(note: …)" corrections and
   check current docs before naming an API. Design for the end user's phone and network.

---

## 1. Design procedure for an offline-capable feature

1. **Ask "do we need offline for this?" and then "does everything need it?"** Offline-first
   raises the cost of every later change, including small bug fixes. Offline read-only, or
   disabling some buttons offline, is a legitimate design. *(Liu & Aatif — Entur/NDC)*
2. **Decide which promises you make** and write them down: fast, works offline, multi-device,
   collaboration, longevity, privacy, ownership. Offline only → cache plus outbox. Multi-device
   or shared editing → add a sync engine. Ownership, privacy, longevity → add CRDTs or E2E
   encryption plus open, re-importable export. *(PowerSync; Kleppmann)*
3. **Name the authority per data type.** User-owned data (budgets, notes, saved trips) can be
   client-primary. Inventory, prices, bookings and payments stay server-authoritative: the
   device holds a cache plus an outbox, never the truth. Offline is "a shop where all the staff
   have left": server rules can't run. *(Liu & Aatif; PowerSync; Kleppmann)*
4. **Write the four decisions** for each data type before coding *(Harun Wangereka, from the
   Android offline-first guide)*:
   - Read: cache-only / cache + network on miss / cache + background refresh.
   - Write: reject offline / queue then send / local-first (write DB, upload in background).
   - Sync trigger: app-driven (open, navigate, pull-to-refresh, after an action) and
     network-driven (periodic constrained job, push kicks a job). Production needs both.
   - Conflict: last-write-wins / server-authoritative / per-field merge / CRDT.
   Most offline-first "bugs" are undecided policy, not code. *(Harun)*
5. **Make the local store the only thing the UI touches.** Repository = local source + network
   source, exposing one app model. Sync writes to the DB; the DB re-emits; the UI updates.
   *(Liu & Aatif; Harun; Lackner)*
6. **Pick storage by lifetime, cardinality and shape** (3.2). *(Lackner)*
7. **Design the wire:** server-issued change cursor, delta endpoint, one request per business
   action, pre-packaged and compressed server-side, idempotency keys on every mutation (3.3–3.4).
8. **Design loading states:** "not loaded" vs "empty", preload by intent, visible sync state (3.6).
9. **Test on the real target:** a low-RAM physical phone on a 2G profile with flapping
   connectivity, offline → online → offline. Measure bytes per session. *(Ganim; Harun;
   Ben & Alice)*

---

## 2. Decision procedure: PWA, React Native or native

Work through in order; the first rule that clearly applies usually decides.

1. **Distribution and update friction dominate for first-time, data-poor users.** Users share
   APKs peer-to-peer (about 80% of Indian FB Lite installs were "unknown source"), don't update
   (some on v1 while the app was at v113), and delete the biggest apps when storage warns.
   *(Ganim)* If reach-by-link, a tiny install and no store updates matter most → lean **PWA**
   (this inference is the notes', not Ganim's; FB Lite itself was a tiny native APK).
2. **Background work decides against PWA on iOS.** Background Sync and Periodic Background Sync
   are Chromium-only (note: still true as of late 2026); Safari/iOS sync only while the app is
   open, and Safari can purge script-written storage of a non-installed site after ~7 days
   without a visit (reviewer note). If the product must replay or refresh with the app closed
   on iPhones, or needs reliable background jobs, choose **RN or native**. *(Monsterlessons,
   with corrections)*
3. **Storage durability:** browsers can evict storage under pressure; call
   `navigator.storage.persist()` for user data. If the only copy of money or booking data
   lives in a browser, that risk must be acceptable. *(Monsterlessons note; Lackner note)*
4. **Need device-level performance work** (camera frames, heavy local DB, crypto, long lists on
   a Moto G-class phone)? **React Native with the New Architecture** is credible only with JSI
   libraries (op-sqlite/expo-sqlite, MMKV, Reanimated, VisionCamera) and FlashList. Start new RN
   apps on the New Architecture with Hermes, Expo SDK and Expo Router (note: legacy
   architecture removed; the talks' "experimental" labels are outdated). *(Pan; Theo)*
5. **Android-first, emerging-market, performance-critical, needs WorkManager/Room/Baseline
   Profiles directly** → **native Android** (Kotlin). FB Lite shipped a near-full feature set in
   a ~1.5 MB APK on Gingerbread-class phones. *(Ganim; Ben & Alice)*
6. **Don't pick RN expecting the New Architecture alone to fix jank.** Pixel 4 render of 1,500
   views: ~282 → 258 ms; gains are larger on iOS because Android still pays JNI serialization.
   FlashList on a Moto G10 gave up to ~5x UI-thread and 10x+ JS-thread FPS: virtualization
   mattered more. Profile first. *(Theo; Pan)*
7. **Whatever you pick, keep SQLite as the cross-platform core** (Android, iOS, and web via
   wa-sqlite/OPFS) so the schema and sync engine are shared. *(Theo — Messenger Lightspeed)*

---

## 3. Principles that recur across the teachers

### 3.1 Definitions that drive architecture
- **Offline is a state, not an error.** Never block the app with "you're offline". *(Ganim;
  Liu & Aatif)*
- **Local-first test:** network gone? our sync server gone? our company gone? The user must
  still work and keep data each time ("Incredible Journey proof"). Offline-first is a required
  subset. CRDTs are neither necessary nor sufficient: Skiff used Yjs and still died with its
  vendor. *(Kleppmann — Past/present/future)*
- **Every local-first app is offline-first; not every offline-first app is local-first.**
  Offline-first can be server-owned. *(PowerSync)*
- **Client copy primary, server demoted** to backup, relay and collaboration fan-out. Keep logic
  on the client so the server is dumb and replaceable. Use P2P only as an opportunistic
  accelerator; it still needs signaling/TURN servers. *(Kleppmann — both talks)*
- **Easy provider switching is the resilience primitive.** Multi-provider active-active beats
  "we can migrate if needed", because migration under time pressure is what fails. Assess
  vendor and jurisdiction dependency for cloud, AI APIs and payment rails. *(Kleppmann —
  Unstable world)*

### 3.2 Storage and caching
- **Choose the cache by three questions:** must it survive process death? one instance or many?
  structured or binary? *(Lackner)*
  - Loss acceptable after session → in-memory.
  - One value, must persist → key-value (DataStore). Encrypt secrets with a Keystore-backed key
    (note: EncryptedSharedPreferences is deprecated; wrap DataStore with Tink).
  - Many structured records → SQLite/Room (the default offline-first source of truth).
  - Binary → files, path stored in the DB. Re-fetchable → `cacheDir` (OS may clear it).
    Irreplaceable, e.g. a photo pending upload → `filesDir` (note: correcting the video).
- **Process death is the deciding constraint.** Never hold unsynced user data only in memory;
  1–2 GB phones kill backgrounded apps constantly. *(Lackner; Harun)*
- **Web:** shell in versioned Cache Storage; data and outbox in IndexedDB or SQLite-WASM/OPFS.
  Never localStorage (sync, string-only, ~5 MB, no service-worker access). *(Monsterlessons notes)*
- **Cache at moments of known connectivity, invalidate at known checkpoints** (Entur caches
  after conductor login at the depot, clears at logout). Prefetch the predictable next thing
  (Spotify fetches the next track with ~30 s left). *(Liu & Aatif; Lackner)*
- **Package and compress on the server, not the device.** Entur's per-station-pair calls took
  up to ~20 min and once took down the offers API; a backend-for-frontend that precomputes
  nightly and ships one compressed request cut it to under 1 min average, and adds layered
  fallbacks (API down → BFF serves; BFF down → device has its last copy). *(Liu & Aatif)*

### 3.3 Writes, outbox and idempotency
- **Write locally first, then queue. Writes never fail for lack of network.** *(Harun; Liu &
  Aatif "lazy writes")*
- **Persist the outbox** (WorkManager on Android, IndexedDB on web) so it survives process
  death and reboot. Run sync as unique work so two syncs never overlap (Harun used REPLACE;
  note: KEEP is usually safer, since REPLACE cancels an in-flight sync). *(Harun; Monsterlessons)*
- **Client-generated UUIDs (v7 for sortability)** as primary keys so offline-created records can
  be referenced; **send the UUID as an idempotency key and upsert server-side**, so a POST whose
  response was lost never duplicates on replay. Critical for bookings and payments.
  *(the notes' correction of Monsterlessons' temp-ID sketch, not the video itself; Artman shows
  the same need: resent transactions are harmless only because property sets are idempotent)*
- **One request per business action from device to server; fan out server-side through a
  durable queue.** Entur's sale needed 10–20 sequential calls; an "order import" endpoint takes
  one, persists it, fans out via Kafka with retries. Double retry: device until import accepts,
  import until downstream accepts. Monitor the queue, not 20 services. *(Liu & Aatif)*
- **Optimistic UI, confirmed by the server stream:** apply in memory instantly, persist the
  transaction queue, batch to the server, write to the local DB only when it comes back via
  sync, roll back visibly (Linear: revert plus toast ~500 ms later) on rejection. Validate on the
  client so rejections are rare. *(Artman — Scaling)*
- **Replay FIFO for causal order, but classify errors.** Transient (network, 5xx) → exponential
  backoff with a hard cap (N attempts or ~8 h, then park). Terminal (400/401/409) → dead-letter
  or surface to the user; a poison message must not block the queue forever. Refresh auth
  tokens before replay. Coalesce create-then-delete of the same item locally. *(Harun;
  Monsterlessons corrections)*
- **Unbounded retries are a battery bug.** A worker retrying forever shows up as excessive
  partial wake locks and can cut Play Store visibility; the Background Task Inspector found a
  weather worker retrying endlessly. Use WorkManager/JobScheduler, not manual wake locks.
  *(Ben & Alice; Harun)* (reviewer correction: the talk's beta bar was 3 h/24 h; since Nov
  2025 it is a **core vital**: >2 h of non-exempt wake locks per 24 h in ≥5% of sessions,
  enforced from 1 March 2026 with reduced discovery and a possible store battery warning.)

### 3.4 Sync and delta protocol
- **A monotonic, server-issued change ID is the backbone.** Snapshot stamped with its sync ID +
  "deltas since N" + buffer live events during catch-up; apply snapshot → delta → buffer. It
  lets you serve snapshots from stale read replicas (Linear's lagged up to ~10 min) safely.
  *(Artman)*
- **Never use device clocks for `since=`.** Clock skew returns wrong data; use a change-list
  version (Now in Android: "what changed since N" → IDs + new version → fetch → upsert). Send
  tombstones for deletes; skip empty deltas. *(Harun)*
- **Keep the stateful real-time server for fan-out only.** Serve catch-up and bootstrap from
  stateless endpoints, streamed row by row with spill-to-disk for slow clients. Linear's GraphQL
  bootstrap built ~150 MB JSON in memory; ~20 concurrent bootstraps killed 2 GB pods. *(Artman)*
- **Scaling a sync engine is moving the bottleneck:** client hydration → API memory → database →
  payload size. In order: lazy collections and lazy observability, delayed bootstrap of heavy
  models (~5x faster start), streaming endpoint, read replica, pre-serialized snapshot cache,
  then on-demand network loading. *(Artman)*
- **Batch and dedupe on-demand loads** in a ~50 ms window and merge into coarser queries; a
  naive per-collection fetch fired 50 requests for one list. *(Artman)*
- **Sync engines pay for themselves:** devs mutate local state; persistence, queueing, retries,
  rollback and rebasing are written once. Linear estimates ~2x productivity and ~10x fewer
  servers because only mutations hit the network. *(Artman; Kleppmann)*
- **Schema changes are cache invalidation.** Version-hash local tables, drop and re-fetch only
  changed models, and batch schema changes into one release. *(Artman)*
- **Bulk-write in one transaction and throttle UI emissions.** 15k single-row inserts under a
  live Flow turned a 5-minute sync into 2 hours. Use `@Transaction`, upsert, `conflate`/`sample`,
  IO dispatchers; keep sync metadata out of domain tables. *(Harun)*
- **Payload encoding matters by orders of magnitude.** Columnar delta + run-length + varint cut
  Automerge's ~300k-op history from ~150 MB JSON to ~700 KB (~200x), ~300 KB gzipped (under 1
  byte/op, full history kept); Protobuf/MessagePack would give only ~2–3x. Dropping tombstones
  saves little and kills mergeability. Send lean DTOs, not whole entities; upload images separately to object storage.
  *(Kleppmann — Hard Parts; Harun)*

### 3.5 Conflicts and CRDTs
- **Never overwrite an unsynced local edit.** Per record, compare local `updated_at` with
  `synced_at`; if local is newer, skip the overwrite. LWW silently loses offline work; per-field
  tracking is strongest. Soft-delete via `deleted_at` so conflicts are recoverable. *(Harun)*
- **Convergence is not correctness.** CRDTs must preserve intent. Logoot and LSEQ interleave
  concurrent typing into a jumble; RGA-family (fixed variant) is safer. Use a mature library
  (note: newer text CRDTs such as Fugue/Eg-walker; check Automerge/Yjs/Loro docs). *(Kleppmann)*
- **Never implement move as delete + insert.** Concurrent moves duplicate the item. Model
  position or parent as an LWW register over stable IDs. For trees, use a timestamped op log with
  undo/redo and skip moves that would create a cycle. Test same-position inserts and crossing
  moves explicitly. *(Kleppmann)*
- **Model money as append-only operations, not an LWW balance field**; the sum is derived and
  concurrent edits merge. (Entur's option 4: store operations, aggregate server-side.) *(Liu &
  Aatif; Kleppmann note for Sam)*

### 3.6 Perceived speed and loading states
- **Put a seam between code and storage from day one:** own collection/reference types, even if
  they're plain arrays in v1. Linear went from all-in-memory to ~95% lazily loaded without
  touching feature code. *(Artman — Synchronous experience)*
- **Distinguish "not loaded" from "empty".** Gate rendering with Suspense-style boundaries and
  encode loaded-ness in types (`Hydrated<T>`) so users never see a false empty state. *(Artman)*
- **Preload by route and intent.** Linear starts loading on >5 ms hover; on phones use press-in,
  viewport visibility or next-screen prediction (note). Render a page in one pass, not popcorn.
  *(Artman)*
- **Surface sync state** with a sealed model (Queued/Running/Progress/Success/Failed) and a
  visible indicator like Google Photos' backup badge. No silent failures. *(Harun)*
- **RN UI:** `useLayoutEffect` for measure-then-position (never debounce layout; debounce
  fetches); `startTransition` for heavy non-urgent updates like filters; FlashList (or Legend
  List) for any long list. *(Theo)*

### 3.7 App performance (Android build and runtime)
- **Build-level optimisation is the cheapest big win:** R8 full mode, resource shrinking,
  Baseline and Startup Profiles. Reddit: under two weeks of work, cold start 40% faster, ANRs
  -30%, frame rendering +25%, size -14%, Play rating up more than one star in ~two months.
  Androidify: APK -73%, JIT eliminated, startup 36% faster. JIT is a startup tax; Baseline
  Profiles pre-compile hot code at install. *(Ben & Alice — I/O 2025)*
- **Reflection is the main source of R8 crashes.** Debug with `-dontobfuscate`/`-dontoptimize`,
  add narrow `-keep` rules, or better, remove the reflection. *(Ben & Alice)*
- **Measure with Macrobenchmark on physical devices:** median for startup, ~P95 for frame
  overrun. Emulator numbers are not valid. Gate releases on a low-end device in CI. *(Ben &
  Alice)*
- **Log `ApplicationExitInfo` on next launch** to capture field ANRs and low-memory kills.
  *(Ben & Alice)*
- **RN apps still get R8 on the Kotlin/Java side and Hermes bytecode for JS.** Use Expo Modules
  rather than hand-written JSI unless building a high-throughput native library; touch the JSI
  runtime only on the JS thread. *(Pan; Ben & Alice note)*

### 3.8 Emerging markets: data cost, devices, people
- **Signal bars are not throughput.** Ganim waited over 60 s to open email on full-bar 3G in
  India; design for latency and loss, not the network type the phone reports. *(Ganim)*
- **Data cost is the number-one constraint.** Users buy ~100 MB weekly packs, keep mobile data
  off, and vanish when it runs out (Ganim's Nigerian student used FB Lite two days a week).
  Measure bytes per feature and per session; offer a low-data mode; adapt image/video
  resolution; prefetch carefully. *(Ganim)*
- **Cap caches and install size:** ~1 in 3 Indian users hit a low-storage warning daily and
  delete the biggest apps first. *(Ganim)*
- **Release year tells you nothing about the device.** Four 2017 phones ranged from 4 GB to
  0.5 GB RAM; over 50% of online users were year-class 2012 or below. Bucket devices by RAM,
  cores and `isLowRamDevice` or Performance Class (note: Year Class library archived). *(Ganim)*
- **Sub-Saharan baseline:** ~37% mobile-internet use, 1–2 GB RAM, under 8 GB storage. *(Harun)*
- **Keep old versions working** with backward-compatible, versioned APIs. Consider
  server-driven UI (versioned JSON specs) for forms, KYC, settings and A/B tests so fixes reach
  non-updaters; avoid it for animation-heavy screens. *(Ganim; Harun)*
- **Don't assume learned conventions or literacy in the device locale.** Icon plus text label
  raised check-ins; a border on the Like button made page likes jump; bilingual prompts lifted
  survey completion several-fold although over 90% had English locale. *(Ganim)*
- **Recovery must not depend on email.** Replace "Are you sure you want to log out?" with "Save
  your password for next time?" Many users lack government ID. Bundle fonts for scripts you
  serve (Amharic showed as "????" on older Android). *(Ganim)*
- **Safety and privacy features raise real usage.** Profile Picture Guard (no download,
  screenshot or tagging) increased genuine photo uploads by women in India. For a money app on
  shared family phones, an app lock and hidden balances play the same role (note). *(Ganim)*

---

## 4. Checklists

**Offline-sync design (per data type)**
- [ ] "Do we need offline?" answered; promised ideals written down.
- [ ] Authority named: client-primary or server-authoritative.
- [ ] Four decisions documented: read, write, sync trigger, conflict rule.
- [ ] UI reads only the local DB; repository maps local + network to one model.
- [ ] Storage chosen by lifetime/cardinality/shape; irreplaceable files in `filesDir`/IndexedDB,
      re-fetchable in `cacheDir`/Cache Storage; `navigator.storage.persist()` on web.
- [ ] Client UUIDs (v7) as keys; idempotency key on every mutation; server upserts.
- [ ] Persisted outbox; FIFO replay; transient vs terminal errors; backoff with cap; dead-letter.
- [ ] Replay triggers: app start, reconnect, visible, SW `sync` where supported, periodic timer.
      Fetch failure/timeout (AbortController) as the real offline signal, not `navigator.onLine`.
- [ ] Server-issued change cursor; tombstones; empty deltas skipped; snapshot carries its sync ID.
- [ ] Unsynced local edits never overwritten; soft deletes.
- [ ] Moves modelled as LWW position/parent, never delete + insert.
- [ ] Bulk inserts in one transaction; UI emissions throttled.
- [ ] Lean compressed payloads; images uploaded separately, on unmetered or user opt-in.
- [ ] "Not loaded" vs "empty" distinguished; visible sync-state indicator.
- [ ] Tested offline → online → offline on a 2G profile; sync duration and error rate monitored.

**Release performance (Android/RN)**
- [ ] R8 full mode + resource shrinking, narrow keep rules; Baseline and Startup Profiles.
- [ ] Macrobenchmark startup (median) and frame overrun (P95) on a low-end physical device.
- [ ] Long lists virtualized (FlashList / RecyclerView / LazyColumn).
- [ ] No unbounded retries; wake locks under the core-vital bar (>2 h/24 h in <5% of sessions);
      ANR vitals watched; `ApplicationExitInfo` logged.
- [ ] Install size and cache size budgeted and capped.

**Emerging-market UX**
- [ ] Works with data off; bytes per session measured; low-data mode; adaptive images.
- [ ] Old app versions still served by versioned APIs.
- [ ] Icon + text labels; visible button borders; local-language hints at key moments.
- [ ] Account recovery via phone/OTP, not email; no ID requirement unless essential.

---

## 5. Failure modes to hunt for in reviews

- "Can't save, you're offline" dialogs; spinners blocking on the network for local data.
- Unsynced data held only in memory or localStorage; bookings shown "done" while offline.
- Temp IDs; mutations without idempotency keys (double bookings, double charges).
- A queue that retries a 401/400 forever, blocking everything behind it and draining battery.
- `?since=<device timestamp>` delta sync; no tombstones.
- Sync pulling a stale server row over an unsynced local edit.
- Move as delete + insert; LWW on a money balance.
- One API call per item (N+1) from the device; fan-out of 10–20 calls per business action.
- Building giant JSON responses in memory for bootstrap.
- Empty-state flash ("You have no transactions") before the DB has loaded.
- 15k single-row inserts under a live observer.
- Benchmarks on a flagship or emulator; release builds without R8 or Baseline Profiles.
- Turning on RN's New Architecture and expecting jank to vanish; FlatList for long lists.
- Hardcoded backend rules that drift; icon-only, English-only UI; email-only recovery.

---

## 6. Where the teachers disagree, and how to resolve it

- **Server truth vs client truth.** Kleppmann wants the client copy primary and the server a dumb
  relay; Entur, Harun and PowerSync keep the server authoritative. Resolve by data type:
  user-owned records → client-primary; inventory, prices, payments → server-authoritative.
- **LWW vs per-field vs CRDT.** Liu & Aatif accept LWW ("users fix it"); Harun says LWW loses
  offline work; Kleppmann says CRDTs need intent preservation. Start with per-record versions
  plus "never overwrite unsynced edits"; go per-field when two devices edit one record; adopt a
  CRDT library only for real shared editing (lists, trees, text).
- **Full replica vs on-demand loading.** Full local replication gives the best offline UX;
  Artman moved Linear to ~95% on-demand for scale. Replicate when per-user data is small; use
  partial bootstrap + batched on-demand loading + write-through cache when the catalogue is huge.
- **Embedding business rules on the client.** Artman validates on the client to make rejections
  rare; Liu & Aatif warn hardcoded rules drift. Ship rules as owner-maintained shared libraries
  (or server-driven specs) with a small hardcoded floor for must-work paths.
- **How much the RN New Architecture helps.** Pan and the RN team show real gains; Theo and the
  benchmarks show small Android gains. Profile on a low-end Android first; virtualization and
  JSI libraries usually matter more. (note: Theo's "Java makes Android slow" is overstated; the
  gap is device class and JNI.)

---

## 7. Applying this to Sam's work

- **Tereka (money planner):** strong local-first candidate. SQLite on device as source of truth;
  per-user data small enough for full replication; append-only transactions with derived sums;
  LWW positions for reordering cups/categories; persisted outbox; server change cursor (phone
  clocks in Nigeria are often wrong); compact delta in one compressed call when the user turns
  data on. Keep the current month eager, history and receipts lazy, and gate "no transactions"
  behind a loaded state. Receipt photos in `filesDir`, uploaded on unmetered or opt-in. Open,
  re-importable export; optional second backup path. Show data used; phone/OTP recovery;
  icon + text and Pidgin/Yoruba/Hausa/Igbo hints at onboarding. Platform: PWA if link-sharing
  and no-update reach dominate (accept no iOS background sync; make "open the app" sufficient);
  RN (New Architecture, op-sqlite, FlashList) or native if background sync and device
  performance dominate.
- **Trameter mobile booking:** offline-first but server-authoritative. Cache viewed and saved
  destinations, itineraries, vouchers and confirmations for offline reading (vouchers in
  `filesDir` for the gate). Use Linear's model for the catalogue: small eager bootstrap,
  on-demand batched loading (~50 ms window) with write-through cache, press-in/viewport
  prefetch. A BFF that pre-packages supplier data (Viator, RateHawk) into one compressed payload
  per destination mirrors Entur's offers cache. Booking is never optimistically "done": queue it
  as a visible *pending request*, send one call with an idempotency key to an order-import
  endpoint that persists and fans out to suppliers with retries, so flaky 3G never double-books
  or double-charges. Keep supplier adapters swappable behind one booking interface.
- **Drive Button and Riselist (web):** light pages, adaptive images, text-first data-saver mode.

---

## Not covered by the sources, but know this (reviewer additions, late 2026)

None of this is from the videos; verify versions against current docs before relying on it.
- **Buy the sync engine before building one.** Server-authoritative Postgres→SQLite: PowerSync,
  ElectricSQL (read-path sync; writes go through your API), Zero (Rocicorp, 1.0 in mid-2026;
  supersedes Replicache). CRDT/document: Automerge 3, Yjs, Loro. Pick by authority (3 above),
  not hype; a hand-rolled outbox is fine for Tereka v1 if the four decisions are written down.
- **On-device migrations are the silent killer.** Every shipped schema version must upgrade
  cleanly (users skip versions); test v1→latest in CI; never use destructive fallback
  migrations on client-primary data. Version the sync protocol separately from the app.
- **Reach non-updaters without the store:** Expo EAS Update (JS/asset OTA, within store
  rules), Play In-App Updates (flexible/immediate), App Bundles plus Play Feature Delivery to
  keep the base install small, and a server-side minimum-version kill switch for unsafe builds.
- **Respect the user's data saver:** Android `getRestrictBackgroundStatus()` and metered checks;
  on web `Save-Data`/`navigator.connection.saveData` (Chromium only). Compress with Brotli or
  zstd, serve AVIF/WebP at the rendered size, prefer HTTP/3 (QUIC handles lossy links better).
- **OEM background killing:** Tecno, Infinix and itel (Transsion, dominant in Nigeria), Xiaomi
  and others kill background work beyond stock Android (see dontkillmyapp.com). Make
  app-open sync sufficient; treat WorkManager and FCM data pushes as best-effort.
- **Clocks:** for ordering use server sequence numbers or hybrid logical clocks; store a
  server-time offset for display; never trust phone time for expiry, `since=` or conflicts.
- **Money and payments are never offline.** Card, transfer and USSD payments (Paystack,
  Flutterwave) confirm asynchronously: show "pending", confirm only from a verified server
  webhook or a status query, and reconcile; the client redirect is not proof of payment.
- **Security of the local copy:** encrypt sensitive DBs (SQLCipher or OS file encryption plus
  Keystore/Keychain keys), offer an app PIN/biometric lock, wipe on logout, and keep refresh
  tokens long enough that a week offline doesn't log the user out mid-queue. Nigeria's NDPA
  2023 applies to personal and financial data you sync.
- **Test loss, not just slowness:** DevTools throttling models latency only. Use the Android
  emulator network profiles, Network Link Conditioner, or `tc netem`/Toxiproxy for loss and
  drops; in production, track outbox depth, oldest-pending age and sync lag per app version.
- **Cross-platform moved on:** Kotlin Multiplatform with Room KMP or SQLDelight, plus Compose
  Multiplatform (iOS stable since 2025), is a real alternative to RN for a shared offline core.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Figma — server-authoritative multiplayer without full CRDTs (2019).** Figma needed live co-editing plus offline edits.
It borrowed CRDT ideas but let the server decide: last-writer-wins per property, fractional indexing for sibling order,
server rejects any reparent that would form a cycle; on reconnect the client fetches a fresh copy and reapplies pending edits.
**Lesson:** with a server, per-field LWW plus stable IDs and fractional order is enough (3.5); Tereka's cup reordering needs this, not a text CRDT.
Source: [How Figma's multiplayer technology works](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)

**Meta Messenger — SQLite as the app's engine (2020).** Core iOS code had passed 1.7M lines and the binary peaked above 130 MB.
Project LightSpeed moved caching, filtering, transactions and sync queueing into SQLite ("the UI merely reflects the tables"),
with per-feature size budgets: core code fell 84% to 360k lines, the binary to a quarter, startup twice as fast.
**Lesson:** make the local DB the only thing the UI reads (section 1 step 5) and give every Tereka feature a byte budget.
Source: [Project LightSpeed: Rewriting the Messenger codebase](https://engineering.fb.com/2020/03/02/data-infrastructure/messenger/)

**Dropbox — rewriting the sync engine around its data model (2020).** "Sync Engine Classic" had no stable file ID across moves
and modelled a move as delete plus add, so a failure in between could make files vanish elsewhere and concurrent offline folder
moves duplicated directories. After about four years Nucleus shipped in Rust, with stable IDs and seed-replayable random tests (millions a day).
**Lesson:** "never move as delete + insert" (3.5) is a production scar; give sync code randomized offline/online tests from day one.
Source: [Rewriting the heart of our sync engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine)

**Stripe — idempotency keys and jittered retries (2017).** A client that times out cannot tell whether the charge ran.
Stripe's POSTs take an `Idempotency-Key`; a retry with the same key after a lost response returns the stored result instead of
charging again, and clients back off exponentially with random jitter so a recovering server is not stampeded.
**Lesson:** this is 3.3's client UUID as idempotency key; Trameter's order-import endpoint must never double-book a Viator/RateHawk trip.
Source: [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)

**Slack — reconnecting clients kept an outage going (2022, postmortem).** A Consul rollout emptied cache nodes at peak; client boot
(run after restarts and network drops) then caused scatter queries across every DB shard and the system stayed overloaded. Jittered
client backoff was not enough: recovery needed server-side boot throttling, raised in small steps after one big increase relapsed.
**Lesson:** treat reconnect/bootstrap (3.4) as your heaviest request: cheap, cached and rate-limited, so a mass return from offline can't sink you.
Source: [Slack's Incident on 2-22-22](https://slack.engineering/slacks-incident-on-2-22-22/)

**Jumia Travel — offline-first PWA for African travel booking (2016–17).** With 75% of sub-Saharan mobile connections on 2G,
cheap phones and data limits, native-app drop-off was steep. The PWA needed no store account, used 25x less storage than the
native app, lifted conversion 33% over the old mobile site, halved bounce rate and drew over 12x the native apps' users.
**Lesson:** for Trameter in Africa and the Drive Button, a light offline-capable web flow can beat an app on reach (section 2 rule 1).
Source: [Jumia sees 33% increase in conversion rate](https://web.dev/case-studies/jumia)

**Twitter Lite — data cost as the design constraint (2017).** It shipped 600 KB over the wire versus 23.5 MB for the Android app,
cut image data by up to 70% while scrolling, added a data saver where users choose when media loads, and booted returning
users in under 3 s; pages per session rose 65% and Tweets sent 75%.
**Lesson:** make bytes per session a product metric with a user-facing low-data mode (3.8); measure Tereka and Riselist pages in KB.
Source: [Twitter Lite PWA case study](https://web.dev/case-studies/twitter)

---

## 8. Where to look in `references/`

| File | What it covers |
|---|---|
| `INDEX.md` | Every video with line numbers |
| `mobile-a-kleppmann-artman.md` | Kleppmann: local-first definition and vendor-proofing; local-first in an unstable world (provider switching); CRDTs: The Hard Parts (interleaving, moves, tree cycles, 200x encoding). Artman: scaling Linear's sync engine (transaction queue, sync IDs, delta sync, streaming bootstrap, batch loader); synchronous experience with async data (lazy collections, Suspense, Hydrated types, route preloading) |
| `mobile-b-liu-wangereka-lackner-pan-theo-ganim.md` | Liu & Aatif (Entur): caching + queuing, offers-cache BFF, order import via Kafka, offline validation. Harun Wangereka: four decisions, Room + WorkManager, delta sync, retry taxonomy, 15k-insert incident, server-driven UI. Lackner: four cache types. Pan: JSI/TurboModules/Fabric. Theo: New Architecture, FlashList benchmarks. Ganim: Facebook Lite and emerging markets. Ben & Alice: R8, Baseline Profiles, Macrobenchmark, wake-lock vitals. Monsterlessons: PWA outbox pattern with corrections. PowerSync: local-first vs offline-first |
