# mobile-b — cross-cutting principles

1. **The local DB is the single source of truth; the network is enrichment.** The UI reads and writes only local storage; sync is a background concern. Treat offline as the default state, never an error screen. (Liu & Aatif/NDC; Harun/Android; Lackner; Ganim/FB Lite)
2. **Write down four decisions before coding: read policy, write policy, sync trigger, and conflict rule.** Most offline-first "bugs" are undecided or undocumented policy. (Harun/Android Office Hours)
3. **Write locally first, then queue. Never tell the user "can't save, you're offline."** A persisted outbox (WorkManager / IndexedDB) survives process death and reboot. (Harun; Liu & Aatif "lazy writes"; Monsterlessons)
4. **Never overwrite an unsynced local edit.** Compare local `updated_at` against `synced_at` per record. Last-write-wins silently loses offline work. Escalate to per-field merge or CRDTs only when the product needs it. (Harun; Liu & Aatif; PowerSync)
5. **Use client-generated UUIDs plus idempotency keys for every queued mutation**, so offline-created records can be referenced and replays never duplicate (critical for payments and bookings). (from correcting Monsterlessons' sketch; consistent with Entur's order-import design)
6. **Delta sync with a server-issued cursor/version, not device clocks.** Use a change-list version (Now in Android), tombstones for deletes, upserts on insert, and skip empty deltas. (Harun)
7. **One request per business action from device to server; fan out server-side through a durable queue.** A backend-for-frontend that pre-packages and compresses read data (Entur offers cache: 20 min to under 1 min) and one that imports offline writes (Kafka-backed order import) gives layered fallbacks. (Liu & Aatif/NDC)
8. **Cache at moments of known connectivity, invalidate at known checkpoints, and prefetch the predictable next thing.** (Liu & Aatif login/logout; Lackner's Spotify prefetch)
9. **Choose storage by lifetime, cardinality, and shape:** memory (lose on process death), key-value (single value, encrypted if secret), SQLite (many structured records), files (binaries; `filesDir` for irreplaceable, `cacheDir` for re-fetchable). (Lackner)
10. **Classify errors and cap retries.** Retry transient failures with exponential backoff; dead-letter terminal ones (401/4xx). Endless retrying workers drain battery and get flagged by Play's excessive-wake-lock vital, which can cut store visibility. (Harun; Ben & Alice/I/O)
11. **Bulk-write in transactions and throttle UI emissions.** 15k single-row inserts with a live Flow turned a 5-minute sync into 2 hours. Use `@Transaction`, upsert, `conflate`/`sample`, and keep work off the main thread. (Harun)
12. **Data cost is the number-one constraint in emerging markets.** Users buy small weekly bundles, keep mobile data off, share APKs peer-to-peer, and don't update. Measure bytes per session, offer a low-data mode, keep the APK tiny, and keep old versions working. (Ganim/FB Lite)
13. **Test on the real target: low-RAM, low-year-class physical phones on 2G profiles with flapping connectivity.** Use the median for startup and P95 for frame overrun; emulator numbers aren't valid. (Ganim; Ben & Alice; Harun; Theo's Moto G10 FlashList benchmark)
14. **Build-level optimisation is the cheapest big win on Android:** R8 full mode, resource shrinking, and Baseline/Startup Profiles. Reddit: 40% faster cold start, 30% fewer ANRs, +1 star in two months. Androidify: 73% smaller APK, JIT eliminated. Reflection is the main source of R8 crashes; keep rules narrowly. (Ben & Alice/I/O)
15. **Surface sync state explicitly** with a sealed state model (Queued/Running/Progress/Success/Failed) and a visible indicator like Google Photos'. No silent failures, no blank screens. (Harun)
16. **Server-driven UI suits users who never update:** forms, KYC, settings, and A/B tests shipped as versioned JSON specs. Avoid it for animation-heavy screens. (Harun; motivated by Ganim's non-updaters)
17. **Don't assume learned UI conventions or literacy in the device locale.** Icon plus text labels and visible button borders raised engagement; a bilingual hint beside the English locale lifted survey completion several-fold; recovery shouldn't depend on email. (Ganim/FB Lite)
18. **React Native's New Architecture (JSI, Fabric, concurrent rendering) removes bridge serialization and enables sync layout and transitions, but it is not a silver bullet,** especially on Android, where JNI still costs. Virtualized lists (FlashList) and JSI-backed native libraries (SQLite, MMKV) matter more for low-end performance. (Pan/Meta; Theo)
19. **Offline-first is not local-first.** Local-first adds multi-device sync and collaboration plus user ownership, privacy, and longevity (Ink & Switch's seven ideals). Pick the ideals you promise; server-authoritative domains (bookings, payments, inventory) stay offline-first with server truth. (PowerSync; Liu & Aatif on offline validation limits)
20. **Ask "do we really need offline for this feature?"** Offline-first raises the cost of every change. Offline read-only, or disabling some actions offline, is a legitimate design. (Liu & Aatif/NDC)

---

## Zixuan Liu & Ahlam Aatif (NDC Conferences) — Offline-first Architecture: How to survive without the internet? (https://www.youtube.com/watch?v=G4b6X8WcbhY)
**Offline-first means the local database is the app's single source of truth and the network is an occasional sync channel; to make that work at scale you end up building backend-for-frontend services for both the read side (pre-packaged caches) and the write side (one-call durable import).**

- **Mental models / first principles**
  - Context: Entur (Norway's national public-transport data/ticketing backbone). Their "MT" (mobile terminal) native-Android app lets train conductors sell and inspect tickets. Norway is mountains and tunnels, so connectivity drops constantly; the app is also the national fallback when central ticketing is down. During a 2020 national outage the conductor app was the only sales channel that (sometimes) still worked.
  - Definition: offline-first treats *no connectivity as the default state*, not an error path. Design for an unreliable link, not a robust one.
  - Online-first: UI reads/writes the backend directly. Offline-first: UI talks **only** to a local DB; the local DB syncs with servers via two mechanisms: **caching** (offline reads: download before you need it, like downloading shows before a flight) and **queuing** (offline writes: write the text and hit send, it goes when signal returns). Caching + queuing = synchronization. "If you remember one slide, remember this one."
  - Digital-divide argument: about 2.9B people (2021 figure) lack internet, mostly in developing countries; offline-first is how essential services (banking, shopping) reach them.

- **Mechanisms**
  - Data layer: each offline-first repository has at least two data sources: a local source (never needs network) and a network source. The repository fills the local store from the network and exposes one app-level model. Example has three types: `LocalOffer`, `NetworkOffer`, and an exposed `MtOffer`; repository does fetching and mapping.
  - **When to cache**: exploit moments where connectivity is *known* to exist. They cache right after the conductor logs in (at home/depot, good network) and invalidate everything on shift end/logout (which itself requires network to settle accounts).
  - **Write strategies**: online-only writes, queued writes, and **lazy writes** (their pick, to minimise data loss): write to local DB first, enqueue the remote write, send when possible, resolve conflicts, then update the local DB with the server result. Implemented with background workers holding pending payloads plus retry. (note: they say "service workers"; on native Android the equivalent is WorkManager with network constraints; service workers are the web/PWA mechanism.)
  - **Sync modes**: push-based (server notifies, app fetches; like an assistant bringing your mail), pull-based (app fetches on navigation or schedule; you check the mailbox), or hybrid per data type.
  - **Conflict strategies**: (1) don't care / last-write-wins, users fix it; (2) version numbers per record, git-like; (3) CRDTs, data types designed to merge without conflict; (4) store operations and aggregate them server-side (event-log style).

- **Case study: the read side ("offers cache")**
  - Problem: a route with 25 stops needs every station pair, multiplied by passenger categories, ticket types, and dynamic pricing. Offer objects are large and complex; total ran to many GB on devices with about 30 GB storage. The naive version made one API call per station pair; worst case nearly **20 minutes** to cache, and at one point it **took down the offers API**. Real user feedback: a conductor started the cache in the morning before brushing his teeth. (note: station pairs grow quadratically, n(n−1)/2 = 300 for 25 stops, not "exponentially" as stated; the product dimensions multiply on top.)
  - Fix: a backend-for-frontend ("offers cache") that precomputes every sellable offer nightly, packages exactly what each device needs into **one request**, compresses it, and refreshes on per-route schedules (nightly for some, less often for others). Result: from 20 min worst case to **under 1 min average**. Side benefit: layered resilience. If the offers API is down the BFF still serves; if the BFF is down the device still has its last copy.

- **Case study: validation offline**
  - Offline is "a shop where all the staff have left": the server-side rules about who may buy what can't run, so you can sell tickets that are no longer valid.
  - Quick fix is hardcoding backend rules into the app. It works that day, then breaks the moment the backend changes, and leads to mismatched business logic and conflicts.
  - Better fix: owning teams publish **libraries** of their business rules (sales lib, control lib) that the app embeds, so rule changes stay with the owners. Keep a small hardcoded floor for must-work paths. Cost: teams push back on maintaining a library with one consumer.

- **Case study: the write side ("order import")**
  - One sale needs 10–20 sequential calls (order, payment, accounting...) to be legal. Any mid-sequence failure loses sales data, which is a tax-fraud risk.
  - Requirements they set: minimise requests per sale, persist everything sent, retry, monitor centrally.
  - Fix: a BFF "order import" that takes **one request per sale**, persists it, then fans out asynchronously via internal **Kafka** topics with retries. Monitoring is on Kafka topics, not 20 microservices. Double retry: the device retries until order import accepts; order import retries until downstream APIs accept.

- **Decisions & trade-offs**
  - Offline-first raises the cost of everything, including small bug fixes. Ask "do we really need it?" Then: does *everything* need it? Is offline read enough without offline write? Disabling some buttons when offline is acceptable.
  - Caching is a time/memory trade-off with no perfect balance; package and compress on the server, not the device.
  - Embedding backend logic on the client risks divergence. Prefer owner-maintained shared libraries to copy-pasted rules.

- **Rules of thumb**
  - UI reads only from local DB. Repository = local + network source.
  - Cache at moments of guaranteed connectivity; invalidate at known checkpoints.
  - Write locally first, then queue. Never lose a user-committed action.
  - One request per business action from device to server; do the fan-out server-side with a durable queue.
  - Design layered fallbacks so each tier can serve stale data when the tier above it is down.

- **Relevance to Sam**
  - Tereka: put transactions and budgets in an on-device DB (SQLite/Room or IndexedDB) as the source of truth; queue changes; sync a compact delta in one compressed call when online. For a single-user planner, conflict risk is low (mostly multi-device), so per-record versions or LWW per field is likely enough; CRDTs only if you add shared/family budgets.
  - Trameter booking: you can't confirm inventory or price offline, just as Entur can't validate offline. Cache search/offers/itineraries for offline *reading*, but treat booking as online-only or a "pending order" with explicit user messaging. A BFF that pre-packages supplier data (Viator/RateHawk) into one compressed payload per trip/destination mirrors the offers-cache win. An order-import style endpoint (one call in, durable queue, retries to suppliers) protects against supplier flakiness.
  - Cheap Android + 2G/3G: one-request designs and server-side compression matter more than client cleverness.

## Harun Wangereka (Android Developers Office Hours, host Chris Assigbe) — Offline First Architecture (https://www.youtube.com/watch?v=vpJIH1vSv0g)
**Make four explicit, documented decisions (how you read, write, sync, and resolve conflicts), then build them on Room as the single source of truth plus WorkManager for constrained, capped background sync, designed for 1–2 GB RAM phones on 2G.**

- **Mental models / first principles**
  - Sub-Saharan Africa baseline (GSMA figures he cited): about 37% mobile-internet use; intermittent, low-bandwidth links; devices with **1–2 GB RAM and under 8 GB storage**; 2G in last-mile villages. MENA: better coverage (about 50%) but aggressive OEM battery policies ("Doze mode plus"), roaming quality drops, RTL layouts.
  - Designing here means: anything over-allocated gets the process killed; small screens can't carry heavy graphs/animations; your app competes with others for storage; uploads must respect the network.
  - Tutorial-style apps (Retrofit call, spinner, error toast, "cache later", writes straight to API) work "until they don't", usually discovered after release.
  - Shift: local DB is the source of truth; **network is enrichment, not a dependency**; errors are first-class and recoverable; sync runs in the background on its own; writes go local first.
  - He says most offline-first bugs aren't code bugs, they're *undecided policy*. Document the four decisions so the whole team shares them.

- **The four decisions (from developer.android.com offline-first guide)**
  1. **Read**: cache-only; cache + network fallback on miss; cache + background refresh (stale-while-revalidate).
  2. **Write**: reject when offline; queue then send; local-first (write DB, upload in background).
  3. **Sync**: app-driven (open/navigate/pull-to-refresh/after an action) vs network-driven (periodic WorkManager, constraint-triggered, FCM push kicks a job). Production apps usually need both.
  4. **Conflicts**: last-write-wins by timestamp; server-authoritative; per-field merge.

- **Mechanisms**
  - Repository pattern: one "brain" over local (Room, DataStore, files) and remote (REST, gRPC, WebSockets) sources. UI observes a ViewModel and never knows where data came from.
  - Reads: Room DAO returns `Flow<List<T>>`; UI uses `collectAsStateWithLifecycle` (stops collecting off-screen). Sync writes to Room, Flow re-emits, UI updates. Cold start offline still shows last data.
  - **Delta sync, option A**: `?since=<lastSyncedAt>`; response has changed records plus `deletedIds` (tombstones). Risk: device/server clock skew returns wrong data. **Option B (Now in Android)**: change-list versions. Phase 1 asks "what changed since version N" (returns IDs plus new version); phase 2 fetches those IDs; then **upsert** into Room. (note: prefer a server-issued cursor/version over device timestamps; option B avoids the clock-skew problem entirely.)
  - WorkManager setup: `NetworkType.CONNECTED` constraint; unique work with `ExistingWorkPolicy` (he used REPLACE) so two syncs don't overlap (note: KEEP is often safer for a running sync, since REPLACE cancels in-flight work); expose progress to UI; read `runAttemptCount` to cap retries; store `lastSyncedAt` after success.
  - Uploads: write to Room, enqueue, show status. Group related jobs, require network, persist across process death and reboot, stop after a window (e.g. 8 h) and park the item. (note: the `groupBy/requireNetwork/persist` params he showed match the old android-priority-jobqueue / Firebase JobDispatcher style APIs, which are deprecated; WorkManager persists work across reboot by default.)

- **Incident: 5-minute sync became 2 hours**
  - 15,000 rows inserted one at a time in a loop while the UI observed a Flow. Every insert re-emitted the whole list to the UI; slow, and it risked DB lock contention.
  - Fixes: wrap bulk inserts in `@Transaction` (one notification at the end); use `OnConflictStrategy.REPLACE`/upsert instead of read-then-update; hide the list behind a loading state during first sync; throttle UI with `conflate()`/`sample()`; keep all DB/network on `Dispatchers.IO`. Host added: Room's observers are cheap; what costs memory is downstream mapping, so filter/map on `Dispatchers.Default` in the ViewModel.
  - Also: don't touch domain tables just to store sync metadata like timestamps, since that triggers recomposition. Keep metadata in DataStore/prefs.

- **Conflict handling details**
  - Entities carry `updated_at`, `created_at`, `deleted_at`, `synced_at`. Soft delete via `deleted_at` lets you recover from conflicts.
  - **Never overwrite an unsynced local edit**: user edits at 9:00 offline, sync at 9:05 pulls the stale server row. Per record, compare local `updated_at` vs `synced_at`; if local is newer, skip the overwrite. Losing a 10-form KYC flow is unacceptable.
  - Per-field tracking is the strongest strategy. LWW loses offline edits.

- **Rules of thumb**
  - Writes must never fail for lack of network. The user should never see "can't save, you're offline."
  - Classify errors: retryable (network, 5xx) vs terminal (401 needs re-auth; retrying forever drains battery). Exponential backoff plus hard cap (e.g. stop after N attempts, or after 8 h) then record it.
  - Cooldown between syncs; batch writes into several smaller jobs; send lean DTOs (not whole entities); upload images separately (object storage, then save the URL); skip empty deltas; put big uploads on `UNMETERED`, and let users choose (Google Photos' Wi-Fi vs data, quality options).
  - Surface sync state with a sealed class (Queued/Started/Progress/Success/Cancelled/Failed) so there are no silent blanks. Google Photos' backup indicator is the model.
  - Observability: track sync duration and error rates centrally. Your users are in villages you'll never visit.
  - Test on emulator airplane mode and EDGE/2G profiles; Robolectric with large fake datasets; `TestWorkerBuilder`; snapshot Room before/after sync.
  - Clean up with retention windows on timestamped rows and `CASCADE` deletes.
  - Images (Smile ID): compress at capture via camera quality setting; selfies down to KB range.

- **Server-driven UI (bonus)**
  - Why: users rarely update (v1.2 while you ship v1.8), Play review delays, storage pressure. Ship a JSON spec plus on-device renderer for forms/KYC/settings/A-B tests. Poor fit for heavy animation/custom interaction. Version the spec; keep backend backward-compatible with old spec versions; store version with saved data.
  - (note: the S3 SDK claim of working "offline" is really a local queue plus later upload; you still need connectivity to get a usable URL.)

- **Relevance to Sam**
  - Tereka targets exactly this profile (Nigeria, cheap Android, 2G/3G). Adopt the four-decision doc as a project artefact: reads = cache + background refresh; writes = local-first; sync = app-driven on open plus periodic constrained worker; conflicts = per-record versions with "never overwrite unsynced local edit."
  - Use a server cursor for delta sync, not phone clocks, because Nigerian phones often have wrong time settings.
  - Budget for 1–2 GB RAM: batch inserts in transactions, throttle UI emissions, avoid heavy charts.
  - Server-driven UI suits Tereka's onboarding and planner templates and Trameter's booking forms (supplier-specific fields) so fixes reach users who never update.
  - Trameter: same retry taxonomy for supplier calls; show a clear sync/booking-status indicator.

## Philipp Lackner — The 4 Types of Offline Caches On Android (Mobile System Design Basics) (https://www.youtube.com/watch?v=4FOw6a8Rrwc)
**Pick the cache by three questions: must it survive process death, how many instances are there, and is it structured or binary? That gives you in-memory, preferences, database, or file.**

- **Mental models / first principles**
  - A cache trades memory/storage for faster access and/or persistence, to avoid recomputing or refetching. On Android, "cache" often also means the persisted single source of truth, not just a speed layer.
  - The deciding constraint on Android is **process death**: the OS kills backgrounded apps under memory pressure, and anything held only in RAM is gone when the user returns.

- **The four types**
  1. **In-memory** (a field/var in RAM). Fastest and simplest, short TTL. Example: a paginator's current page key for a chat screen; only matters while that screen is on the back stack, and restarting from page 0 after leaving is fine. Image libraries (Coil, Glide) keep a partial in-memory bitmap cache. *Good for*: expensive-to-compute values you can lose after the session. *Bad for*: anything that must survive restarts (a session token) or large blobs (a 200 MB file in a field won't OOM alone on modern phones, but it pushes you toward it).
  2. **Preferences** (Jetpack DataStore, key-value persisted to a plain file). For data that must survive sessions and has **exactly one instance**: auth info (access/refresh token, user profile) stored as JSON, theme flag. *Bad for*: collections. (note: tokens in plain DataStore are readable on rooted devices; encrypt with an Android Keystore-backed key. Jetpack Security's EncryptedSharedPreferences was deprecated in 2025, so wrap DataStore with Tink or your own Keystore crypto.)
  3. **Database** (Room/SQLite; also the KMP go-to). Many instances of structured data, with relations, joins, queries. The default for offline-first: whatever you fetched from the network is persisted, and the UI always reads, listens to, and renders from the local DB as the single source of truth. *Bad for*: single values (one-row table for a token is overkill), non-persistent data, large binaries.
  4. **File** (your own files). Two locations: `filesDir` (internal, private, never auto-cleared; where DataStore's file lives) and `cacheDir` (temporary; **the OS may clear it under storage pressure**). *Good for*: files queued for upload, scratch files, **prefetched content**. Spotify-style: with about 30 s left in a track, prefetch the next one to disk so it starts instantly. *Bad for*: structured data (use DB) or key-value (use DataStore).

- **Mechanism: offline media attached to a record**
  - Shopping-list item ("banana") gets a photo while offline. You can't hold it in memory because the process may die before connectivity returns. Write the image to disk, store its path in the Room row, and on reconnect upload pending files then delete the local copies.
  - (note: he suggests `cacheDir` for this but also says the OS may clear `cacheDir`. A file that is the *only* copy of user data pending upload belongs in `filesDir`; use `cacheDir` only for re-fetchable things like prefetch.)

- **Decision table / rules of thumb**
  - Loss acceptable after session → in-memory.
  - One value, must persist → DataStore (encrypted if secret).
  - Many structured records, must persist/query → Room/SQLite.
  - Binary/large → files on disk, with the path in the DB.
  - Re-fetchable → `cacheDir`. Irreplaceable → `filesDir`.
  - Prefetch when the next need is predictable.

- **Relevance to Sam**
  - Tereka: transactions/budgets/cups → SQLite (Room, or SQLite via expo-sqlite/op-sqlite in RN, or IndexedDB/OPFS-SQLite in a PWA). Settings/session → encrypted key-value. Receipt photos → `filesDir` with path in DB, upload later on unmetered or user opt-in. Never keep unsynced money entries only in memory, because cheap 1–2 GB phones hit process death constantly.
  - Trameter: prefetch the likely next screen's data (destination details, offer images) while the user browses, Spotify-style; put booking vouchers/tickets in `filesDir` so they're available offline at the gate. Web equivalent: Cache Storage for re-fetchable assets; IndexedDB/OPFS for irreplaceable data, plus `navigator.storage.persist()` to reduce eviction.

## Phillip Pan (Meta, App.js Conf 2024) — React Native under the hood (https://www.youtube.com/watch?v=oLmGInjKU2U)
**React Native's New Architecture replaces the async JSON "bridge" with JSI, an engine-agnostic C++ interface. JS and native share memory through host functions and host objects, which removes serialization passes from native-module calls and rendering. It is not a silver bullet, especially on Android, where JNI still costs.**

- **Mental models / first principles**
  - A JS runtime = engine (executes code, manages memory/GC; e.g. V8, JavaScriptCore, Hermes) + host APIs (like the DOM in browsers) + queues/event loop.
  - Old RN (about 2015) embedded **JavaScriptCore** via its C API. All JS↔native traffic went through the **bridge**: commands serialized to JSON, batched asynchronously, deserialized on the other side, then dispatched to native modules.
  - Three problems with that: the C API was verbose, error-prone, with manual memory management; the bridge became a god-object bottleneck; and RN was **tightly coupled to one engine** (JSC).
  - The goal was a thin, engine-agnostic C++ interface, so they could swap engines (V8, Hermes, JSC; Microsoft plugged in Chakra for RN desktop) and drop the bridge as a dependency. Meta built **Hermes** when JSC limited them; JSI made swapping a dependency change instead of a fork.

- **Mechanisms (JSI primitives)**
  - `jsi::Runtime`: abstraction of the engine. Rules: **only touch it on the JS thread** (otherwise you get wrong values or undefined behaviour); RN owns its lifecycle and may tear it down and recreate it at any time, so if you capture it you own lifecycle management; almost every JSI call takes the runtime as an argument, even creating values, because C++ must track them for GC.
  - `jsi::Value` (typed conversions that throw on mismatch), `jsi::Object` (property get/set), `jsi::Function` (native can grab a global like `Promise` and construct one in JS memory; this is how native-module promises work).
  - **Host functions**: native functions installed on the JS global, so JS calls native synchronously.
  - **Host objects**: native objects exposed to JS whose `get` is overridden, giving lazy method/property lookup with memory managed by JSI. Shared memory means JS sees native updates immediately rather than via batched async messages.
  - **Native modules, evolution**: (1) bridge: JSON serialize → batch → deserialize → lookup → invoke. (2) early JSI: host function → `folly::dynamic` → module infra → native types (no bridge). (3) **TurboModules**: host object; on iOS, Objective-C++ toll-free bridging goes straight from `jsi::Value` to native types, saving a deserialization pass. The JS spec is the source of truth for the module's shape (codegen).
  - **Rendering (Fabric)**: the legacy path went through the UIManager native module with an extra generic-to-native props deserialization. The new path makes UIManager a host object, wraps `jsi::Value` as RawProps with no conversion, then converts directly to native view props. Benchmarks showed noticeable render wins at scale, **best on iOS; smaller on Android because JNI between Java/Kotlin and C++ still needs serialization**.
  - Threads: JS thread, UI thread (only one allowed to mutate views), and arbitrary worker threads. To touch the runtime from a non-JS thread use **CallInvoker** (`invokeAsync` with a lambda taking the runtime). Blocking until the JS thread finishes is not supported.
  - New public APIs for library authors (RN 0.74–0.75 era): host delegate / bindings-install callback (earliest safe moment to install globals; Meta binds logging there); **C++ TurboModules** (every method gets the runtime, run on JS thread, naturally cross-platform; experimental autolinking in 0.74); a TurboModule hook to install JSI bindings at module creation (`RCTTurboModuleWithJSIBindings` on iOS); CallInvoker access (`RCTCallInvokerModule` on iOS, ReactContext on Android). Before this, libraries such as Expo Modules and VisionCamera reached the runtime via private bridge methods and unchecked casts.

- **Decisions & trade-offs**
  - App developers: you almost never need raw JSI; use native components/modules (Expo Modules lets you write them in Swift/Kotlin with a DSL built on these mechanisms). Framework/library authors: maybe, for high-frequency or large-data JS↔native paths (camera frames, DB, crypto).
  - JSI enables synchronous calls but you must respect threading; misuse gives undefined behaviour.

- **Gotchas**
  - Capturing the runtime beyond its lifecycle (reload/teardown) gives a dangling runtime.
  - Reading the runtime off the JS thread is undefined behaviour.
  - The Android perf gain is smaller than iOS's; measure on real low-end Android before assuming the New Architecture fixes jank.
  - (note: as of late 2026 the New Architecture is the default since RN 0.76 and the legacy architecture was frozen and then removed in later releases (0.80–0.82 era); the 0.74/0.75 "experimental" labels in the talk are outdated. Hermes is the default engine.)

- **Relevance to Sam**
  - If Tereka/Trameter mobile go React Native: the JSI-based libraries (op-sqlite / expo-sqlite with JSI, react-native-mmkv for key-value, Reanimated, VisionCamera) are the reason RN can do offline-first DB work fast. A synchronous JSI SQLite call avoids the old bridge's JSON round-trip, which matters for bulk sync inserts on cheap Android.
  - Benchmark on a low-end Android (2 GB RAM) specifically, since JNI cost erodes some of the New Architecture's gains there.
  - Use Expo Modules rather than hand-written JSI unless you are building a reusable high-throughput native library.

## Theo (t3.gg) — The New React Native Architecture (https://www.youtube.com/watch?v=BdPkVl4Y8TQ)
**A commentary walk-through of the RN team's New Architecture post (React Native 0.73/0.74 era). The umbrella covers synchronous layout, the concurrent renderer (React 18 features), and JSI. Turning it on doesn't automatically speed up your app; list virtualization and refactoring to the new APIs often matter more.**

- **Mental models / first principles**
  - The RN team found limits in the legacy design that capped polish, and they were *fundamental*, not bugs. The New Architecture (opt-in since 0.68, 2022; dogfooded at Meta, with Microsoft, Amazon, and Shopify contributing) was the multi-year fix. RN also targets desktop, VR, and consoles (Xbox UI), so native binding quality matters.
  - On the web, CSS reflows layout without re-running React. On mobile there is no CSS, so anything layout-dependent that runs through JS after paint shows visible jumps.

- **Mechanisms (the three pillars)**
  1. **Synchronous layout and effects.** Legacy: `onLayout` measured *after* paint, then setState, so the user saw an intermediate frame (e.g. a tooltip jumping after scroll). New: `useLayoutEffect` measures and applies within the same commit before paint, so there's no jump. Blocking the frame briefly is better than visible jank. Debouncing does not fix layout/scroll-coupled UI; it just makes the tooltip stutter at the debounce rate. Debounce fetches, not layout.
  2. **Concurrent renderer.** Unlocks React 18+ in RN: Suspense for data fetching, transitions, **automatic batching**. Demo: a slider rendering 0→1000 tiles is visibly smoother with the same code. `startTransition` marks updates as interruptible: React discards stale in-progress renders when a newer value arrives, so it renders fewer intermediate states. Use it for expensive, non-urgent re-renders (filters, big lists) and keep direct input urgent.
  3. **JSI.** Replaces the async bridge. JS can hold references to C++ objects and vice versa, so calls skip serialization. Enables VisionCamera real-time frame processing: frame buffers about 10 MB each, roughly **1 GB/s** of data, which the old bridge could never pass. JSI can expose instance types like databases, images, and audio buffers.
  - Cross-platform C++ precedent: Twitch's readable-chat-colour maths written once in C++ for identical results on every platform (binding it to Android used to be painful; JSI makes it trivial). Facebook Messenger's Project Lightspeed rewrite leaned on SQLite as the cross-platform core because SQLite behaves identically everywhere.

- **Benchmarks cited (RN team)**
  - Rendering 1,500 views on a **Pixel 4**: about 282 ms (old) → 258 ms (new), a small gain. On an iPhone 12 the relative gain was much larger. The absolute saving is similar (about 20–25 ms), but iOS's baseline is faster, so the percentage is bigger.
  - **FlashList** (Shopify) vs FlatList on a low-end **Moto G10**: up to about 5x UI-thread FPS and 10x+ JS-thread FPS. It recycles cells instead of mounting/unmounting. Native long lists are also hard; Theo shows a laggy Swift list in Arc.

- **Decisions & trade-offs**
  - Enabling the New Architecture may not improve anything by itself: you must refactor to sync layout/transitions, and serialization may never have been your bottleneck. Profile first.
  - Server Components / `use` / Suspense in RN require the New Architecture (threading model change), and Expo is pushing RN devs toward full-stack (server functions).
  - Web alignment work (event loop, DOM-like node/layout APIs, Yoga for flexbox) aims at one codebase across iOS/Android/web; "react-strict-dom" is an experiment in that direction.

- **Gotchas / flags**
  - (note: Theo's claim that Android is "fundamentally" slow because of Java is opinion and overstated. ART compiles ahead of time and with JIT; the big gap is mostly device class (cheap SoCs, slow storage) and JNI crossing costs, not "Java the language".)
  - (note: the "not recommended for production yet" guidance is outdated. The New Architecture became the default in RN 0.76 (late 2024); the legacy architecture was frozen and then removed. FlashList v2 targets the New Architecture only. As of late 2026, start new RN apps on the New Architecture with Hermes, Expo SDK, and Expo Router.)
  - RN version upgrades are historically painful; budget for them, or use Expo to reduce the pain.
  - The Snapchat/Instagram Android camera story (screenshotting the viewfinder because the camera SDK was unreliable) is anecdote; modern CameraX fixed most of it.

- **Rules of thumb**
  - Use `useLayoutEffect` for measure-then-position UI; never debounce layout.
  - Wrap heavy, non-urgent updates in `startTransition`.
  - Use FlashList (or Legend List) for any long list; test on a Moto G-class phone.
  - Push high-volume work (DB, crypto, media, maths) into JSI-backed native libraries; keep the JS thread for UI logic.

- **Relevance to Sam**
  - For Tereka on cheap Android, RN with the New Architecture plus FlashList plus JSI SQLite (op-sqlite) is a credible stack. The Moto G10 benchmark is the right mental target device. Long transaction histories must be virtualized lists.
  - Trameter: search-result lists and date pickers benefit from transitions (filter changes interruptible) and sync layout (sticky price tooltips, maps overlays).
  - "SQLite as the cross-platform core" (Messenger Lightspeed) maps directly to a local-first Tereka where the same SQLite schema runs on Android, iOS, and web (wa-sqlite/OPFS), with one sync engine.

## Eli Ganim (Facebook, ADDC 2018) — Facebook Lite: Building for Emerging Markets (https://www.youtube.com/watch?v=XwwodpQnNeE)
**Emerging-market users have old-class phones, tiny storage, slow intermittent networks, and above all very expensive data. Many are also new to the internet. Treat every byte, every MB of storage, and every assumed UI convention as a cost you must justify.**

- **Mental models / first principles**
  - Emerging markets are where the next users come from. He cited projections that about 90% of new internet users by 2020 would be from these markets. India had about 1.5x the US's online users but only about a third of its population online; Indonesia about half; Nigeria, Philippines, and Egypt are large and growing.
  - Industry response (2017–18): Lite apps (FB Lite, Messenger Lite, Uber, Twitter, Skype, Spotify, LinkedIn Lite), YouTube Go, Google Go, Android Go.
  - **Facebook Lite** (launched 2015): near-full Facebook feature set (feed, messaging, posting, video), runs on **Gingerbread (2010)+**, works on 2G, recovers gracefully from dropouts, **APK about 1.5 MB**.

- **Challenge 1: Devices**
  - Release year tells you nothing. Four phones all released in 2017: Pixel 2 ($750, 4 GB RAM), Galaxy A3 ($250, **1 GB RAM**, 16 GB), InFocus Turbo 5 ($100, 2 GB), a $42 phone with **0.5 GB RAM, 4 GB storage**.
  - Facebook's **Year Class** metric: the year in which a device's specs (RAM, CPU cores, clock) would have counted as high-end, on a 2009–2015 scale. Pixel 2 = 2015, A3 = 2011, InFocus = 2012, the $42 phone = 2010. Year class 2012 was the single largest slice worldwide, and **over 50% of online users were year-class 2012 or below**. If you test on a flagship and see 3 s startup and smooth animations, you are testing the wrong phone. (note: the Year Class library is archived; today use Android's Performance Class (`MediaPerformanceClass`) or bucket devices yourself by RAM/cores/`isLowRamDevice`. Low-end Android in 2026 still means 2–3 GB RAM and Go edition.)
  - **Storage**: Google I/O data said about 1 in 3 Indian users hit a low-storage warning *daily*. They open a storage-manager app, sort by size, and delete the biggest non-essential apps. If you're in their top 5–10, you're gone. Keep APK, caches, and media small, and cap your caches.
  - **Language/fonts**: an Ethiopian user's 4-star review complained Amharic showed as "????". Zuckerberg forwarded it; the team shipped a bundled font so Ge'ez script rendered. (note: he attributes it to non-Unicode languages; Amharic/Ge'ez *is* in Unicode. The real gap was missing system fonts on older Android, so bundle or download fonts for scripts you serve.)
  - (note: his claim that Android Go apps must be 6 MB or less to appear in a separate Go Play Store is inaccurate; Google's Go guidance recommended small APKs (roughly under 40 MB, smaller is better) and low RAM use, in the same Play Store.)

- **Challenge 2: Network**
  - In India with full-bar 3G he waited over 60 s to open email. Coverage bars don't equal usable throughput; "4G" in India had far worse latency than in the US/EU. Under a quarter of India had 3G/4G then; Africa and the Middle East were worse.
  - **Offline is a state, not an error.** Never block the app with "you're offline."

- **Challenge 3: Data cost (his number-one takeaway)**
  - Users buy about 100 MB packs weekly and watch the counter. When it runs out they vanish until the next purchase.
  - **Nigeria anecdote**: a student kept mobile data *off* by default and turned it on only to use the app. He used FB Lite two days a week because his weekly bundle (bought by skipping lunch one day) ran out after two days.
  - Behaviours: mobile data toggled off when not in use; little Wi-Fi; **apps shared peer-to-peer over Bluetooth/SHAREit** (about 80% of Indian installs showed "unknown source"); **users don't update** (data cost plus fear the new version is heavier or won't run). Some were still on FB Lite v1 when the app was at v113.
  - Implications: low-data mode; careful prefetch; adaptive image/video resolution; measure bytes per session; keep old versions working (backward-compatible APIs).

- **Challenge 4: People (new to the internet)**
  - Shopkeepers create accounts for buyers and choose passwords that get lost. Users can't recover via email they can't access, so they create a new account (3–4 accounts per person, most dead). **Fix**: replaced "Are you sure you want to log out?" with "Save your password for next time?" Same friction, but it retains the user.
  - Don't assume learned conventions (blue underlined = link, pin = check-in). **Adding a text label beside the check-in icon** raised check-ins/posts; **adding a border to the Like-page button** made page likes "skyrocket". Usability beats minimalism.
  - **Women's safety**: about 30% of India's online users were women; many used male names to avoid harassment, and profile photos were misused or impersonated. **Profile Picture Guard** (blue shield; no download, no screenshot (screen goes black), no tagging) increased real profile-photo uploads. Many people also lack government ID, so you need alternative identity verification.
  - **Locale ≠ language**: over 90% of Indian users had English locale, but about 12% are fluent (status, or never changed the default). Fix: keep English but add the likely native language (e.g. Hindi) at key points like the composer prompt. Bilingual surveys raised completion by several hundred percent (he said "seven hundred percent").

- **Checklist he closes with**
  - Test on low-end devices (new-but-cheap counts).
  - Emulate 2G and frequent disconnects; verify graceful recovery on offline→online→offline.
  - **Measure data usage per feature/session**; it's the metric users actually feel.

- **Relevance to Sam**
  - Tereka is aimed at exactly the Nigerian student in his story. Design for a "data-off by default" user: full function offline, sync only when the user turns data on, with tiny sync payloads (KB not MB). Show "data used this month" in settings as a trust signal. Offer a Lite-sized install (APK in single-digit MB, or a PWA that installs from a link and shares well), and keep old app versions working for years with versioned APIs.
  - Account recovery: phone-number OTP or WhatsApp login rather than email; offer to save credentials/passkeys. Avoid ID-document requirements for a free planner.
  - Show icon plus text labels, visible button borders, and Pidgin/Yoruba/Hausa/Igbo hints alongside English at key moments (onboarding, the first "cup" setup).
  - Trameter: keep pages light, compress images adaptively, use text-first results with optional images in a data-saver mode, and keep booking confirmations retrievable offline.

## Ben & Alice (Android Developers, Google I/O 2025) — App performance improvements (https://www.youtube.com/watch?v=xMylnxek5a4)
**The cheapest big wins on Android are build-level: R8 in full optimization mode plus Baseline/Startup Profiles. Measure them with Macrobenchmark on real devices, and watch the Play vitals (crash, ANR, and now excessive wake locks) because they affect store visibility.**

- **Mental models / first principles**
  - Performance sits between users (no tolerance for jank), developers (robust and measurable), and business (ratings and retention). Technical metrics directly move business metrics; Reddit is the proof.
  - R8 has long been seen as a shrinker/obfuscator. Its real value is **whole-program optimization** (inlining, class merging, dead-code removal), which speeds up runtime, not just APK size.
  - **JIT is a startup tax.** Code not covered by an ahead-of-time profile is interpreted/JIT-compiled at first use. Baseline Profiles ship a list of hot classes/methods so ART pre-compiles them at install. Startup Profiles also reorder dex so startup code is contiguous.

- **Measurement toolkit**
  - **Jetpack Macrobenchmark**: drives a real user journey many times to remove outliers. Metrics: `StartupTimingMetric` (time to initial display / full display), `FrameTimingMetric` (frame duration/overrun distributions), CPU, memory, and `TraceSectionMetric` for custom slices (they tracked JIT compilation count/time and class-initialization count as custom metrics).
  - **UiAutomator 2.4 (alpha at the time)**: concise DSL: `startApp`, `onElement { textAsString() == "Let's Go" }.click()`, scrollable finders, nested child queries, built-in waits with a 10 s default timeout (override per call). Gotcha: compare `textAsString`, not `text` (CharSequence vs String equality always false).
  - Read results at the **median** for most metrics and around **P95 for frame overrun** (where it turns positive = real dropped frames). Run on **physical devices**; emulator numbers are not valid perf data.
  - **App Performance Score**: maps benchmark results plus tool adoption to a 0–100 score with recommendations; useful to communicate with product owners. **Startup Insights** (trace processor 1.4 alpha): flags blocking I/O, lock contention, dex/verification time, slow bindApplication, long JIT, resource loading.

- **Case study: Reddit**
  - Was on R8 basic mode; switched on full optimizations (default in AGP for years, but many apps never enabled them). Took **under two weeks**.
  - Results (measured in the field via Android vitals and Crashlytics): **cold start 40% faster, ANR rate down 30%, frame rendering 25% better, app size down 14%**. Play rating rose by more than **one full star in about two months**; about 92% of ratings were 4–5 stars.
  - Lab comparison on a Pixel Fold (unoptimized vs R8 plus partial Baseline Profile): startup down 55%, time to fully usable down 18%, JIT count down two-thirds, frame time down 12.8 ms (from over the vsync deadline to under it), about 90% more frames rendered, size down over a third.

- **Demo: Androidify**
  - Baseline: about 400 ms startup, 18 MB APK, no R8, no profiles.
  - Enable `isMinifyEnabled = true` and `isShrinkResources = true` (release only, since debugging and builds get slower). **The app crashed immediately** with NoSuchElementException. Diagnose by temporarily adding `-dontobfuscate`/`-dontoptimize` to read stack traces. Root cause: a library used **reflection** to reach a private constructor and a method by name, and R8 had renamed or removed them.
  - Fix: narrow `-keep` rules for exactly the reflected class constructor and method (not keep-everything). Better still, replace reflection with direct references. Library authors should ship **consumer keep rules**.
  - After R8: startup 21% faster, class inits down 36%, P95 frame overrun down 6 ms, 13% more frames, **APK down 73%**. After adding Baseline and Startup Profiles: **JIT eliminated**, class inits down 90%, 55% more frames, startup **36% faster** overall.

- **Vitals: battery and wake locks**
  - Core vitals were user-perceived crash and ANR rate; now battery is added. Wear OS: excessive if over 1% of watch-face sessions drain over 4.4%/hour. Phones (beta): **excessive partial wake locks** = background wake locks totalling **3 h or more per 24 h in over 5% of sessions**. Exceeding thresholds can **reduce Play Store visibility**.
  - Partial wake lock keeps the CPU on with the screen off; full also keeps the screen on. Wake locks can be acquired manually (PowerManager, often with a foreground service) or **on your behalf by APIs** and still be attributed to you.
  - Quiz answers: periodic sync for offline content → WorkManager/JobScheduler, no manual lock (but jobs show as `job/...` wake locks); background audio → system holds it (exempt); Bluetooth comms → may need a manual lock or WorkManager; location → system holds briefly per event.
  - **Debug scenario 1** (weather widget): 11.59% excessive sessions. The stuck-wake-lock dashboard pointed at `androidx.work` jobs. Android Studio **Background Task Inspector** showed a `WeatherSyncWorker` failing and retrying endlessly. The lesson: a failing worker with unbounded retries *is* a battery bug.
  - **Debug scenario 2** (complex app): use **Perfetto** system traces (pin top app, long wake locks, jobs); zoom in to see short but frequent location wake locks. Traces can be collected in production with **ProfilingManager (API 35)**.
  - **ANRs**: `ApplicationStartInfo` (API 35) gives startup reasons and timing. `ApplicationExitInfo` (`getHistoricalProcessExitReasons`, filter `REASON_ANR`) includes importance and a **tombstone trace of all threads**. Example "no response to onStopJob" ANR: a media `connectOnHandler` call was blocking the main thread.

- **Rules of thumb**
  - Ship release builds with R8 full mode, resource shrinking, Baseline Profile, and Startup Profile. Add keep rules narrowly; remove reflection.
  - Gate releases on Macrobenchmark startup/frame metrics from a low-end physical device in CI.
  - Use WorkManager instead of manual wake locks; cap retries (ties to Harun's talk); watch the stuck-wake-lock dashboard.
  - Log `ApplicationExitInfo` on next launch to capture field ANRs and OOM kills.

- **Relevance to Sam**
  - If Tereka ships as native Android or RN (RN apps also get R8 for the Java/Kotlin side and Hermes bytecode for JS), these are free wins for 1–2 GB phones: smaller APK (storage-delete risk, P2P sharing), faster cold start, fewer ANRs. Size reductions of 14–73% directly reduce install data cost.
  - Offline sync workers that fail and retry forever will be flagged as excessive wake locks and lose Play visibility. Classify errors, back off, and cap retries.
  - ApplicationExitInfo on low-RAM devices tells you how often the OS kills Tereka (LMK), which validates "persist every write immediately."
  - (note: as of late 2026, AGP 9 enables R8 optimizations more aggressively by default and the excessive wake lock metric has moved toward a core vital; check current Play thresholds.)

## Monsterlessons Academy — Progressive Web App: Enhance Offline Experience with Background Sync (https://www.youtube.com/watch?v=1FMkFc4TIio)
**A minimal hand-rolled PWA offline pattern: cache the app shell in a service worker, mirror API data into a local store, put failed mutations in a persisted FIFO outbox, and replay it in order when the app comes back online. Good as a teaching skeleton, but it has several production gaps (listed below).**

- **Mental models / first principles**
  - A service worker caching HTML/JS/CSS (Cache Storage) makes the *shell* load offline but gives you an empty app. Data needs its own offline layer. Their service worker deliberately excluded the API origin from caching.
  - Offline data = (1) a **read cache** of the last server state, (2) **optimistic local mutation** of that cache, (3) an **outbox queue** of intended server calls, (4) a **replayer** triggered by reconnect.

- **Mechanism (as built: a React-style to-do app)**
  - `getTodos`: on success write `cachedTodos` to localStorage. If `navigator.onLine === false`, return `Promise.resolve(JSON.parse(localStorage.cachedTodos) ?? [])`.
  - `addTodo`/`removeTodo`/`toggleTodo`: always update `cachedTodos` locally (push / filter by id / map-replace). The fetch's `.catch` calls `enqueueTask({url, method, action, body})` into `taskQueue` in localStorage, then **returns the optimistic value** (the new todo, `{id}`, or the updated todo) so the UI renders as if it succeeded.
  - `processTaskQueue` (async): load queue; `while (queue.length)` take `queue[0]`, `fetch(url, {method, headers: JSON, body})`; on success `shift()` and persist; on error **break** (preserves order, stops on first failure).
  - Triggers: on app load if `navigator.onLine`, and on `window.addEventListener('online', ...)`. Demo: offline delete, delete, create; back online, the Network tab shows DELETE, DELETE, POST in order; reload pulls true server state.

- **Decisions & trade-offs**
  - FIFO with stop-on-error keeps causal ordering (create before update before delete) at the cost of head-of-line blocking.
  - Optimistic local update gives instant UI, but the local cache can diverge from the server if replay fails permanently.

- **Gotchas and corrections** (these matter for production)
  - (note: despite the title, this is **not** the Background Sync API. Real Background Sync (`registration.sync.register('tag')` handled by the service worker's `sync` event, plus Periodic Background Sync) can replay after the tab is closed. Both remain **Chromium-only as of late 2026**; Safari/iOS and Firefox don't support them, so you still need the in-page `online` and app-open fallback shown here. Workbox's `BackgroundSyncPlugin`/`Queue` implements an IndexedDB outbox with that fallback built in.)
  - (note: **localStorage** is synchronous (blocks the main thread), string-only, roughly 5 MB, and not accessible from service workers. Use **IndexedDB** (via idb/Dexie) or SQLite-WASM on OPFS for both the cache and the outbox.)
  - (note: `navigator.onLine` only means "has a network interface". It is true on captive portals or dead 2G links. Treat fetch failure/timeout as the real signal and add a timeout via `AbortController`.)
  - **Temp IDs**: a todo created offline has no server ID, so a later offline toggle/delete references an ID the server doesn't know. Use **client-generated UUIDs** (v7 for sortability) as primary keys so offline-created records can be safely referenced.
  - **Idempotency**: if the POST reached the server but the response was lost, replay creates a duplicate. Send an idempotency key (the client UUID) and make the server upsert.
  - **Poison messages**: a permanently failing task (400/409/401) blocks the queue forever with `break`. Classify errors: retry transient ones with backoff; dead-letter or surface permanent ones to the user.
  - **Coalescing**: create then delete of the same offline item can be collapsed locally into nothing, saving bytes on 2G.
  - Auth tokens may expire while offline; refresh before replay.
  - Browsers can evict storage under pressure; call `navigator.storage.persist()` for user data.

- **Rules of thumb**
  - Shell in Cache Storage (precache, versioned); data in IndexedDB; mutations in an IndexedDB outbox keyed by client UUID with idempotency keys.
  - Replay on: app start, `online` event, `visibilitychange` to visible, SW `sync` where supported, and a periodic timer while open.
  - Return optimistic results from the data layer and reconcile with the server response afterwards.

- **Relevance to Sam**
  - If Tereka ships as a PWA (attractive: shareable by link, tiny install, no Play Store update friction for users who never update), this is the skeleton, built on IndexedDB/SQLite-WASM with UUIDs, idempotency keys, and error classification. On iOS Safari there is no background replay; sync happens only while the app is open, so make "open the app" sufficient.
  - Trameter booking must not be optimistically "done" offline (inventory/price). Queue it as a *pending request* clearly shown as such, and confirm server-side with an idempotency key so a flaky 3G retry never double-books or double-charges.

## PowerSync — Local-first vs Offline-first in 100 Seconds (https://www.youtube.com/watch?v=kjOx-Le5gB8)
**Offline-first is an architecture goal: the app works without a network. Local-first is a broader set of values: the app works offline *and* keeps the cloud's sync and collaboration, *and* the user owns their data long-term. Every local-first app is offline-first; not every offline-first app is local-first.**

- **Mental models / first principles (a short history)**
  1. **Desktop/local era**: apps read and wrote files on disk. They worked offline and data was private, but it was **trapped on one device**.
  2. **Cloud era**: data lives on central servers. You get any-device access and real-time multi-user collaboration, but you depend on the network.
  3. **Early 2010s, mobile**: the cloud's costs became visible. **Latency makes apps slow; no connection means no data.** Retrofitting offline support onto cloud apps proved complex and full of subtle bugs, so the **offline-first** movement began: design for offline from day one, not as an afterthought.
  4. **Late 2010s**: people noticed users had also lost **ownership and control** of their data. **Local-first** (Ink & Switch's 2019 essay) aims for the best of both: local ownership like old desktop apps plus cloud-style cross-device sync and collaboration.

- **Ink & Switch's seven ideals, mapped as the video maps them** (names filled in from the essay; the video only gives the grouping)
  - Shared with offline-first (2): **fast** (no spinners; reads and writes hit local storage) and **works offline**.
  - Keep the cloud's advantages (2): **multi-device sync** and **real-time collaboration**.
  - Local-first's own (3): **longevity** (data still usable if the vendor disappears), **privacy/security** (e.g. end-to-end encryption), **user ownership and control** (export, fork, delete).

- **Mechanisms implied** (brief in the video; summarised here)
  - Local-first apps keep a full local replica (SQLite/IndexedDB) as the primary copy and sync with peers or servers in the background. They commonly use CRDTs (Automerge, Yjs) for conflict-free merges, or server-authoritative sync engines (PowerSync, ElectricSQL, Zero, Replicache-style) that stream Postgres changes into client SQLite and upload a local write queue.
  - Local-first is now also a **movement**: shared tooling so developers don't each reinvent sync.

- **Decisions & trade-offs**
  - Offline-first can still be server-owned: the server is truth, and the device is a cache plus outbox (the Entur and Harun designs above). Simpler, and fine when the business needs central authority (payments, bookings, inventory).
  - Full local-first (CRDT, user-owned, E2E) costs more: schema migrations across replicas, merge semantics, authorization on replicated data, and storage growth from CRDT history. Choose it when collaboration, privacy, or longevity are product features.
  - (note: PowerSync is a vendor of sync tooling; the framing is accurate but naturally pro-local-first. PowerSync itself is server-authoritative (Postgres/Mongo/MySQL to SQLite) rather than CRDT-based.)

- **Rules of thumb**
  - Decide which of the seven ideals you actually promise, and write them down; that decides the architecture.
  - If you need offline only, use the cache plus outbox design. If you need multi-device or shared editing, add a sync engine. If you need ownership/privacy/longevity, add CRDTs or E2E encryption plus open export formats.

- **Relevance to Sam**
  - Tereka is a strong local-first candidate: personal financial data (privacy), used on flaky networks (offline, fast), and people change phones often (multi-device restore, longevity). A practical stack: SQLite on device plus a sync engine (PowerSync or ElectricSQL with Postgres) for backup, restore, and family sharing; CSV/JSON export for ownership; optional E2E encryption of budgets. Pitch it to users as "your money plan lives on your phone, works without data, and is backed up when you're online."
  - Trameter: offline-first (cached itineraries, tickets, vouchers) but server-authoritative for booking and payment. Local-first ownership ideals matter less there, except possibly for a user-owned trip journal.

