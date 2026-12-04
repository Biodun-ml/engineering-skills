# mobile-a — cross-cutting principles

1. **Definition test for local-first:** the unavailability of any other computer (network, your sync server, your company) must never block the user. Offline-first is a required subset, not the whole. Ask "network gone? server gone? company gone?" of every design. (Kleppmann, Past/present/future of local-first)
2. **Client copy is primary; servers are demoted** to backup, sync relay and collaboration fan-out. Keep business logic on the client so the server can be dumb and replaceable. (Kleppmann, both Local-First Conf talks)
3. **Easy provider switching is the resilience primitive** (vs one server, one company, one country), achieved through commoditization, which needs a standardized sync protocol. Multi-provider active-active beats "we can migrate if needed". (Kleppmann, Local-first in an unstable world)
4. **P2P is an opportunistic accelerator, not the sole path**: it still needs signaling/TURN servers and both peers online. Combine cloud + P2P because they fail in different situations. (Kleppmann, Past/present/future)
5. **Sync engines simplify app code**: developers mutate local state; the engine handles persistence, offline queueing, retries, rollback and rebasing, removing per-feature network error handling. Linear estimates ~2x productivity and ~10x fewer servers because only mutations hit the network. (Kleppmann; Artman, Scaling)
6. **Convergence is not correctness.** CRDTs must also preserve intent: avoid algorithms with interleaving anomalies (Logoot/LSEQ); prefer RGA-family/fixed variants or a mature library. (Kleppmann, CRDTs: The Hard Parts)
7. **Never implement move as delete+insert** in replicated data: concurrent moves duplicate items. Model position/parent as a last-writer-wins register over stable IDs; for trees, use a timestamped op log with undo/redo and skip moves that would create cycles. (Kleppmann, Hard Parts)
8. **Encoding matters by orders of magnitude**: column-wise delta + run-length + varint encoding cut Automerge history 200x vs JSON (under 1 byte/op), while dropping tombstones saves comparatively little and costs mergeability. Generic binary formats give only 2-3x. (Kleppmann, Hard Parts)
9. **Optimistic UI with a persisted transaction queue**: apply edits in memory instantly, persist the queue locally, batch to server, write to local DB only once confirmed by the sync stream, roll back visibly on rejection. Validate on the client so rejections are rare; make mutations idempotent for double-sends. (Artman, Scaling)
10. **A monotonic change-log ID is the backbone**: snapshot stamped with sync ID + "deltas since N" + buffer live events during catch-up, apply snapshot -> delta -> buffer. It lets you serve snapshots from stale replicas/caches safely. (Artman, Scaling)
11. **Keep the stateful real-time server for fan-out only**; serve catch-up and bulk bootstrap from stateless, horizontally scalable endpoints, streamed row by row (not built-in-memory GraphQL JSON), with spill-to-disk for slow clients. (Artman, Scaling)
12. **Scaling a sync engine = moving the bottleneck**: client object hydration -> API memory -> database -> payload size. Fixes in order: lazy collections and lazy observability, delayed bootstrap of heavy models (~5x faster start), streaming endpoint, read replica then pre-serialized snapshot cache, then on-demand network loading. (Artman, Scaling)
13. **Batch and dedupe on-demand loads** in a short window (~50 ms) to kill UI-driven N+1 request storms; merge to coarser queries when cheaper. (Artman, Scaling)
14. **Put a seam between code and storage from day one**: own collection/reference types (even if they're plain arrays initially) let you move from all-in-memory to lazy disk to network loading without touching feature code. (Artman, Synchronous experience)
15. **Distinguish "not loaded" from "empty"**: gate rendering with Suspense-style boundaries and encode loaded-ness in types (Hydrated<T>), so users never see a false empty state. (Artman, Synchronous experience)
16. **Preload by route and by intent** (hover >5 ms on desktop; on mobile use press-in, viewport visibility or next-screen prediction) so pages render in one coherent pass rather than popping in. (Artman, Synchronous experience)
17. **Schema evolution on clients is a cache-invalidation event**: version-hash local tables, drop and re-fetch only changed models, and batch schema changes into one release. (Artman, Scaling)
18. **Local-first weakens the data-hostage business model**: monetize value (sync, sharing, insights), not lock-in; export must be re-importable, not "a zip of JSON". (Kleppmann, Past/present/future)

**Application note for Sam:** Tereka fits full local replication (small per-user data, SQLite on device, append-only transactions, LWW fields, compact delta sync over 2G/3G). Trameter fits the Linear hybrid instead: a small eager bootstrap, on-demand batched loading of catalogue data with write-through local cache, and offline-readable saved trips and booking confirmations. Booking and payment stay explicitly online and server-authoritative.

---

## Martin Kleppmann — The past, present, and future of local-first (Local-First Conf) (https://www.youtube.com/watch?v=NMq0vncHJvU)
**Core idea in one line: local-first means the availability of any other computer (network, sync server, or the vendor itself) must never stop the user from working.**

- Mental models / first principles
  - History: Shapiro et al.'s 2011 CRDT paper -> Kleppmann's academic CRDT work (a toy Ruby editor that took minutes to save) -> Automerge with Ink & Switch from 2017 (JS, later rewritten in Rust) -> the 2019 "local-first software" essay with seven ideals.
  - The seven ideals turned out to be *benefits*, not a crisp *definition*. New definition, built on Lamport's 1987 quip that a distributed system is one where a computer you never knew existed can break yours: **in local-first software, another computer's unavailability never blocks the user.**
  - Three consequences of that definition:
    1. It is multi-device by definition (sync between a user's own devices or between collaborators). Pure local-only desktop software is not what's meant.
    2. Network unavailability is included, so **offline-first is a necessary subset of local-first**, not the whole thing.
    3. Vendor unavailability is included: if the app stops working when the developer shuts down its servers, it is not local-first. He calls this being "Incredible Journey proof" (after the blog cataloguing startup shutdown announcements; also "Killed by Google", ~300 products).
  - CRDTs are neither necessary nor sufficient. Skiff (E2E-encrypted docs on Yjs) still died when acquired by Notion: the *whole architecture* must survive the vendor, not just the merge algorithm.

- Mechanisms / architectural options for vendor-resilience, and their weaknesses
  - Proprietary sync server: fails the test outright; users can't recover.
  - Open-source self-hostable server: helps a bit, but only a small technical minority will self-host, and even they don't want to run servers.
  - Pure peer-to-peer: appealing but still hard. Both devices must be online at once; NAT/firewalls need signaling servers and TURN relays for fallback, so you end up running servers anyway, and then you might as well sync through them. High complexity, modest benefit today.
  - Generic cloud file storage (Dropbox/Drive/iCloud) as the sync medium: more durable than a startup's backend, but file-oriented, so poor for real-time collaboration (presence, cursors).
  - Proposed future: a **generic, app-agnostic sync service** that just moves opaque bytes (all business logic lives on clients), speaking a **standardized open protocol** with multiple interoperable providers (he imagines an S3-like "AWS sync", swappable for an Azure one via a config change). Layer opportunistic P2P/LAN sync on top: two devices on the same table shouldn't round-trip via us-east-1. Cloud and P2P fail in different situations, so combining them adds robustness.
  - He says it's too early (as of the talk, ~2024) to standardize at the IETF; the ecosystem needs more experimentation first.

- Decisions & trade-offs
  - Developer-side benefits (missed in the original essay): no in-house backend/devops/on-call team if sync is commodity infrastructure; far less network-error-handling code because the UI reads/writes local state and sync runs in the background; no cloud bill if users pay a sync provider directly. Net effect: changes the *economics* of software; small teams can serve niche audiences and prototype collaborative apps in about a week.
  - Biggest open problem is also economic: SaaS's implicit "pay or lose your data" lever (data moat) weakens when users can take their data elsewhere. Business model must rest on the software's value, not data hostage-taking.

- Rules of thumb
  - Test your architecture with three "what if" questions: network gone? our sync server gone? our company gone? The user should still work and keep their data each time.
  - Keep the server dumb (byte relay/storage); keep logic on the client.
  - Use P2P only as an opportunistic accelerator, never as the sole sync path.
  - Export of "a zip of JSON nobody can import" doesn't count as data ownership.

- Failure modes / gotchas
  - Acquisition shutdowns (Skiff), big-company product kills (Google Reader).
  - P2P's hidden server dependencies (signaling, TURN).
  - Confusing local-first with "uses CRDTs" or "no servers at all"; both definitions are wrong per Kleppmann.

- Relevance to Sam
  - Tereka: a money planner is exactly the data people must never lose and must reach at any time. Tereka should be fully usable with zero connectivity on cheap Android (local DB as the source of truth), with sync as a background bonus. Being "Incredible Journey proof" (portable, importable export format; data stays on device) is also a trust selling point for a free Nigerian finance tool and dovetails with privacy.
  - Since the server can be a dumb relay, Tereka's backend can stay tiny: good for a small team and low cloud cost.
  - Trameter booking is different: inventory, prices and payments are authoritative on supplier servers, so it can't be fully local-first. Apply the principle selectively: browsing, saved trips, itineraries, tickets/vouchers and booking confirmations should be local-first and readable offline; the booking/payment step is an explicitly online operation.
  - Business-model note: Tereka is free, so the "data moat" problem is less pressing, but any future paid tier should sell value (insights, sync across devices, family sharing), not data lock-in.

## Martin Kleppmann — Local-first in an unstable world (Local-First Conf) (https://www.youtube.com/watch?v=--Ru7cL22rI)
**Core idea in one line: decentralization via easy provider switching (commoditized, standardized sync) makes software resilient to single servers, single companies and even single countries.**

- Mental models / first principles
  - Historical arc: pre-web internet was protocol-centric (email, Usenet) and designed to keep working when links or sites fail. The web era (from 1989) moved control into centralized products and then cloud computing.
  - Centralization brought real gains he explicitly credits: much better UX, effective spam/abuse control (Usenet died partly from spam), and efficiency (one copy of data, no replication/crypto overhead). The cost is reduced resilience.
  - His argument: post-1989 geopolitical stability is eroding (AI disruption, great-power rivalry, war in Ukraine, US-EU tension). Probability of being cut off from a foreign cloud has moved from "zero" to "non-zero", and impact would be huge, so measured mitigation is rational. Examples: EU cloud market ~70% AWS/Azure/GCP vs ~15% European providers; John Deere remotely disabling stolen tractors in 2022; Germany's dependence on Russian gas constraining sanctions in 2022-23. (note: he also cites a recent US restriction of an AI model to US users; treat that specific example as the speaker's claim, unverified here.)
  - Recap of local-first: invert the cloud model. The copy on the user's device is primary; cloud services are demoted to backup + sync + collaboration relay. Because no sync service is "the authority", several can be used side by side, and P2P becomes possible.
  - Three beneficiaries: users (fast UI with no round trips, offline, survives vendor death, agency/privacy), developers (sync engine instead of REST error handling; no backend team), and **society** (resilience against geopolitical blackmail).

- Mechanisms
  - Ladder of decentralization: avoid a single *server* (classic replication / fault tolerance; well understood) -> avoid a single *company* (easy provider switching, ideally multiple providers in parallel so no migration is needed when one dies) -> avoid a single *country* (same mechanism, providers in different jurisdictions).
  - The enabling primitive is **easy switching**, achieved by **commoditization**, which requires **standardization** (his flour analogy: standardized grain size makes suppliers interchangeable).
  - Internet hourglass analogy: IP (or arguably HTTP today) is the narrow waist; many apps above, many link technologies below. Once a waist is fixed it's very hard to change (IPv6 migration pain), but it unlocks huge innovation.
  - Local-first needs its own narrow waist for *state synchronization*: apps and diverse CRDT libraries/VCSs above; diverse sync servers, self-hosting, P2P and end-to-end encryption below. Ink & Switch is exploring a protocol/data structure called "Sedimentree" (transcribed "sedimentary"); early, little public info.

- Decisions & trade-offs
  - Decentralization costs efficiency and some UX polish; justify it by the risk profile (probability x impact), not ideology.
  - Multi-provider active-active > "we can migrate if needed": migration under time pressure is exactly what fails.
  - Standardizing too early freezes mistakes (IPv6 lesson); too late leaves lock-in.

- Rules of thumb
  - Treat the client copy as primary; servers are replaceable plumbing.
  - Design data formats and sync so a second provider (or self-hosted / P2P path) can be added without app changes.
  - Assess vendor and jurisdictional dependency explicitly for critical services (cloud, AI APIs, payment rails).

- Failure modes / gotchas
  - Centralized products die with their company or get cut off by policy; a "download your JSON in 60 days" export is not continuity.
  - Remote kill switches cut both ways: whoever controls the server controls the device.
  - Ecosystem concentration (70% on three US hyperscalers) means no quick exit.

- Relevance to Sam
  - Nigeria has its own version of this risk: FX restrictions and card-payment blocks on foreign SaaS, sudden policy changes, unreliable power and networks. An app whose core works on-device is resilient to all of these, not just to tunnels and 2G dead zones.
  - Tereka: keep the on-device database primary; make the backend a replaceable sync/backup layer; consider a second backup path (e.g. user's Google Drive export or local file) so users never depend solely on Tereka's servers or a single foreign cloud region. Choose an open, documented data format so exports are re-importable.
  - Trameter: dependency on suppliers (Viator, RateHawk, etc.) is the analogous single point of failure; design supplier adapters so providers are swappable "commodities" behind one internal booking interface, and cache discovery content locally so browsing survives supplier or network outages.
  - Also relevant to his AI-heavy work: avoid hard-wiring one model vendor; keep a provider-agnostic layer.

## Martin Kleppmann — CRDTs: The Hard Parts (https://www.youtube.com/watch?v=x7drE24geUw)
**Core idea in one line: convergence is the easy part of CRDTs; matching user intent (no interleaving, safe moves, no duplication) and keeping metadata small are the hard parts, and each has a concrete technique.**

- Mental models / first principles
  - Collaboration software = many users mutating shared state (Docs, Figma, Trello).
  - **OT vs CRDT.** Operational Transformation (Google Docs) addresses edits by index and rewrites ("transforms") indexes against concurrent ops (insert at 4 becomes 5 if someone inserted at 3). It assumes a single central server sequencing every op, so two people in the same room can't sync over local Wi-Fi/Bluetooth. CRDTs make no assumption about network topology; any channel works.
  - Correctness criterion for both: **convergence** = replicas that have seen the same set of ops are in the same state, regardless of order (achieved by making ops commutative). But convergence says nothing about *whether the merged state is what humans wanted*. "CRDTs are easy to implement badly."

- Mechanisms
  1. **Interleaving anomaly (text).** CRDTs give every character a stable unique ID, conceptually a point on a 0..1 number line (+ node ID as tiebreak); the doc is a set of (char, position, node) tuples sorted by position. Many algorithms add randomness to positions to avoid collisions, so two users concurrently typing "Alice" and "Charlie" at the same spot can merge into a character-level jumble. Proven in **Logoot and LSEQ** (baked in, unfixable), and the 2016 A_strong spec permits it. **Treedoc and WOOT** don't interleave but are the least space-efficient (LSEQ was invented to be more efficient, and that optimization caused the bug). **RGA** stores each char as a child of its predecessor at insert time; doc order = depth-first traversal, siblings ordered by descending timestamp. It only interleaves whole runs typed after cursor jumps ("dear Alice reader"), and char-by-char only if someone types back-to-front. A fixed RGA variant is in the 2019 paper "Interleaving anomalies in collaborative text editors".
  2. **Moving list items.** List CRDTs only have insert/delete; implementing move as delete+reinsert **duplicates** the item when two users move it concurrently. Fix by composition: an add-wins set of items, each with a **last-writer-wins register holding its position**, where the position value is a stable list-CRDT ID. Concurrent moves -> one deterministic winner, no duplication. Composition of CRDTs is itself a CRDT. **Open problem:** moving a *range* (e.g. a bullet line of characters) while someone edits inside it leaves the edit stranded at the old location ("soy M").
  3. **Moving subtrees (file systems, outlines).** Concurrent moves of the same node: duplicate (bad), make a DAG (not a tree), or LWW pick one (chosen). Worse: replica 1 moves B into A while replica 2 moves A into B; each is safe alone, together they create a cycle detached from the root. Google Drive at the time looped forever on "unknown error" in this case. Algorithm: every op has a globally unique Lamport timestamp; each replica keeps an **op log in timestamp order**; when an older op arrives, **undo** newer ops back to its slot, apply it, **redo** the rest. A move is a "stealing move" (timestamp, child, new parent, metadata e.g. filename); log entries also record old parent + old metadata to enable undo. A move is skipped (no-op) if child == parent or child is an ancestor of the new parent. Proven to preserve tree invariants (unique parent, acyclic) and to converge. Perf: 3 replicas on 3 continents (>100 ms RTT) sustained ~600 moves/sec, far beyond any single user.
  4. **Metadata overhead.** Naively each 1-byte char carries tens to 100+ bytes (tree path, 16-byte UUID, etc.). Case study: keystroke history of a paper, ~100 KB final LaTeX, ~300k ops incl. cursor moves. Old Automerge JSON: ~150 MB (~500 B/op); gzip -> ~6 MB. New columnar binary format: ~700 KB lossless (200x smaller), ~300 KB gzipped (<1 byte per op, full history). Drop cursor history: -22%. Drop text change history but keep all merge metadata incl. tombstones: ~230 KB (~2x raw text; gzipped ≈ raw size). Drop tombstones too: ~50 KB metadata (~48% overhead), but then you can no longer merge concurrent/older edits.
     - Encoding tricks: store ops as a table in document order (op ID = Lamport (counter, actorId), reference = predecessor's ID, deletion columns); encode **each column separately**: delta encoding (1,2,3,4 -> 1,1,1,1), run-length encoding (6 x 1), LEB128-style varints; actor IDs via lookup table to small ints; UTF-8 bytes concatenated with a separate length column. Typing patterns produce long monotone runs, so it compresses superbly. Generic binary (Protobuf/MessagePack) would give only ~2-3x.

- Decisions & trade-offs
  - Pick CRDT algorithms for intent-preservation, not just speed or size; some "efficient" ones (Logoot/LSEQ) are unsuitable for text.
  - For "who wins" semantics on position/parent/scalar fields, LWW registers are reasonable and simple; flag the losing write to the user if it matters.
  - Keeping full history is cheap with a good encoding; tombstone GC buys relatively little and costs merge ability.
  - Undo/redo log replay costs CPU proportional to how late ops arrive; fine for human-rate edits.

- Rules of thumb
  - Never implement move as delete + insert in a replicated system.
  - Domain-specific columnar encoding beats generic serialization by orders of magnitude; design storage/wire formats around actual edit patterns.
  - Test concurrent scenarios explicitly: same-position inserts, concurrent moves of one item, crossing moves that could form cycles.
  - Use Lamport timestamps (counter + actor ID) for total ordering.

- Failure modes / gotchas
  - Interleaved gibberish in Logoot/LSEQ; RGA partial interleaving.
  - Duplicated list items from concurrent drag-and-drop.
  - Tree cycles / orphaned subtrees; Google Drive sync loop.
  - Range moves with concurrent edits: unsolved at the time. (note: by late 2026 there has been follow-up research and newer text CRDTs such as Fugue/Eg-walker address interleaving more cleanly; check current Automerge/Yjs/Loro docs before choosing.)

- Relevance to Sam
  - Tereka data is mostly records (transactions, budgets, "cups"), not collaborative text, so he mostly needs **per-field LWW maps plus add-wins sets**, not text CRDTs. Moving money between cups or reordering categories is exactly the list-move case: model order as an LWW position, never delete+reinsert, or category/transactions will duplicate after offline edits on two phones.
  - Money values should usually be modelled as **append-only transactions** (sum is derived) rather than an LWW "balance" field; concurrent edits then merge naturally.
  - Bandwidth matters on 2G/3G and metered data: use compact, column/delta/varint-encoded sync payloads (or a library that does, like Automerge) instead of verbose JSON; 200x size differences are realistic.
  - Trameter: shared group-trip itineraries (reorder days/activities, nested day->activity trees) hit the list-move and tree-move problems directly; use a library that implements proper move ops rather than rolling your own.

## Tuomas Artman (Linear) — Scaling the Linear Sync Engine (https://www.youtube.com/watch?v=Wo2m3jaJixU)
**Core idea in one line: a sync engine is just "get the client up to speed, then keep it in sync", and scaling it is a sequence of moving the bottleneck (client hydration -> API memory -> database -> payload size) while never changing the developer-facing API.**

- Mental models / first principles
  - Linear built the sync engine first, before product validation, because the market (issue tracking) was proven and the bet was a 10x better experience.
  - User benefits: real-time updates, speed (no network per page view; data in local DB or memory), offline capability.
  - Surprise engineering benefits: devs just mutate an in-memory object graph; persistence, rollback on server rejection, offline queueing, rebasing local in-flight changes on remote ones are all handled once by the engine. He estimates ~2x team productivity. Server load is tiny since only *mutations* hit the network; he estimates ~10x fewer servers than request-per-page apps.
  - A local change and a remote change look identical to the UI; the view is a pure function of the object graph.

- Mechanisms (recap of v1 architecture)
  - Client: an **object pool** of model objects (org/workspace, teams, issues, users...), hoisted into an **object graph** via foreign-key properties (issue.team -> team.issues collection). MobX observables bind views; wrapping a component in `observer` makes it re-render on any property change.
  - Writes: change properties in memory (UI updates instantly, optimistic) -> `save()` creates a transaction in a **transaction queue persisted to IndexedDB** -> batched into one GraphQL mutation -> server validates, may run workflows -> writes to Postgres plus a **sync action** row (model ID, changed props, actor, type: insert/update/delete/archive) into a log table with a **monotonic sync ID** -> sync server tails that table and broadcasts over WebSocket to connected clients with access.
  - **Optimistic changes are not written to the client DB** until they come back via the sync stream; on rejection, the in-memory change is rolled back (user sees it revert ~500 ms later plus an error toast). Validate on the client to make rejections rare.
  - Duplicate submits after a refresh mid-flight: client compares queued transaction IDs with incoming sync actions; resending is mostly harmless (idempotent property sets); a double delete just yields an error toast.
  - IndexedDB layout: a registry DB listing per-user/workspace databases; DB name is a hash of client/user IDs + a **schema version hash** (bump it to nuke and rebuild everything). One object store per model (name = hash of model schema), keyed by UUID, value = JSON. Plus `transactions` and `metadata` (last sync ID seen, per-model "persisted" flags). If a model's schema hash changes, only that table is dropped and re-fetched (partial bootstrap). Gotcha: batch schema changes into one release, because each one forces clients to re-download that model.

- Scaling timeline (problem -> fix)
  1. **Gap between full bootstrap and WebSocket connect** loses changes -> **delta sync** using last sync ID.
  2. Delta sync served by the stateful sync server: clients returning after a week in a 500-user org needed tens of thousands of changes; the server paused everyone else's stream while serving one client -> burned out/crashed. Fix: serve deltas from the **stateless, horizontally scalable API**. Add a client-side **in-memory queue**: connect socket, buffer incoming sync actions, fetch delta up to the server's current sync ID, apply it, then flush the buffer. Prevents out-of-order writes.
  3. **Slow client startup** with 80k-100k objects: reading from IndexedDB was fine, but constructing objects and making them MobX-observable was slow. Fixes: **lazy collections** (same interface; first access returns empty, hydrates from IndexedDB, MobX re-renders); **make objects observable lazily** on access; React **Suspense boundaries** to avoid flashing "no comments"; **prefetch on hover** so data is ready before click.
  4. **Slow server bootstrap**: split into a main bootstrap (org, teams, users, issues) and a **delayed bootstrap** for plentiful, rarely-first-viewed models (comments, issue history ~10/issue). About **5x faster** startup.
  5. **GraphQL API out of memory**: GraphQL builds the whole JSON response in memory before sending (data held twice, kept until slow clients finish). A workspace can be ~150 MB uncompressed; pods capped at 2 GB, so ~20 concurrent bootstraps killed them. Fix: internal **streaming REST endpoint** streaming DB rows straight to the client, with **spill-to-disk** past a memory high-water mark for slow clients. Faster and more concurrent.
  6. **Postgres overloaded** by big bootstrap queries: moved to **read replica** (can lag up to ~10 min, so the payload must carry the sync ID it reflects and the client delta-syncs from there). Still not enough -> **pre-serialized per-org snapshot cache in MongoDB** (beat GCP Bigtable in their tests), refreshed periodically/when enough changes accrue, stamped with its sync ID; endpoint picks dump if fresh, else Postgres while generating a dump. Delta sync stays on primary Postgres (needs to be current).
  7. **Payload too big for large orgs** (still several MB; ~3-4 s even for Linear's own workspace): in progress (at talk time) **batch loader**: bootstrap only small, always-needed models (org, teams, users); issues/attachments/comments load **on demand from the network** through lazy collections. "Partial index" records on disk track what's been fully loaded per scope. Naive per-collection fetches caused an N+1 storm (50 requests for one list's attachments), so the batch loader collects requests over a **~50 ms window**, dedupes, merges (e.g. "all attachments for this team" instead of 50 issue-level requests), sends one request. Target: loads under ~500 ms-1 s; a loader appears only after 4 s.
  - API for laziness: references become a `CachedPromise` with an optional `.value`; `hydrate()` returns a TypeScript `Hydrated<T>` type where those values are non-optional, giving type-safe access.

- Decisions & trade-offs
  - Stateful real-time fan-out server vs stateless API: keep the stateful server doing only live fan-out; put catch-up and bulk reads on stateless, scalable endpoints.
  - GraphQL is fine for small ops, bad for huge responses; use streaming for bulk.
  - Replicas/caches are stale by design; make every snapshot carry a high-water mark (sync ID) so clients can catch up exactly.
  - Full local replica gives the best offline UX but doesn't scale for huge datasets; on-demand loading trades some offline completeness for startup time.

- Rules of thumb
  - A global, monotonically increasing change log ID is the backbone: snapshot @ ID + deltas since ID.
  - Buffer live events while catching up; apply snapshot -> delta -> buffer in order.
  - Hide every loading strategy behind the same model/collection interface so you can change it without touching feature code.
  - Batch and dedupe network requests in a short time window; avoid N+1 from UI.
  - Prefetch on intent signals (hover, viewport).

- Failure modes / gotchas
  - Sync server stalling all clients to serve one slow delta.
  - API OOM on concurrent large JSON responses.
  - Replica lag breaking consistency unless snapshots are versioned.
  - Schema changes invalidating client caches repeatedly; ship them together.
  - Double-submit on refresh mid-flight; make mutations idempotent.

- Relevance to Sam
  - Tereka can copy the core pattern cheaply: local DB (SQLite on Android) as source of truth for the UI, persisted mutation queue, server-assigned monotonic change IDs, "give me changes since N" delta endpoint. On flaky 2G/3G this means the app opens instantly and never blocks on the network.
  - Keep per-user Tereka data small enough for full local replication (it is: one person's transactions), so the batch-loader complexity isn't needed there. Do apply delayed loading for heavy, rarely viewed things (old history, receipts/images).
  - Cheap Android CPUs make step 3 directly relevant: object construction/observability overhead at startup dominates, so hydrate lazily and render the first screen from a small slice.
  - Trameter: the catalogue is huge and changes on supplier servers, so use the Linear "partial bootstrap + on-demand batch loader + prefetch on hover/scroll" model rather than full replication; cache what the user has viewed or saved. Stream large responses rather than building giant JSON; avoid N+1 calls to supplier APIs with a 50 ms batching window.
  - Server-side optimistic validation: Tereka rules (e.g. can't overspend a cup) should be validated on the client first so server rejections are rare.

## Tuomas Artman (Linear) — Building a synchronous experience with asynchronous data: Linear's sync engine (Local-First Conf) (https://www.youtube.com/watch?v=bnOpm3a1fRE)
**Core idea in one line: keep the developer API looking synchronous (an in-memory object graph) even when ~95% of the data is actually lazily loaded from disk or network, by putting abstractions (collections, lazy references, hydrate, route preloading) between code and storage from day one.**

- Mental models / first principles
  - Start simple and knowingly unscalable: load *everything* into memory so UI = f(state) is trivial in React. That shipped features fast for ~2 years (he recalls shipping four medium features in one Friday).
  - Even in v1 they **didn't expose raw arrays**: one-to-many relations were `Collection` objects with array-like methods. That foresight is what later let them go async without rewriting feature code.
  - Data is a **graph, not a tree** (~95-100 model types today): issue.assignee -> user and user.issues back; many-to-many (issues <-> labels); self-references (comment threads); one-way references (favorite -> issue with no back-collection). Five relation kinds: one-to-many, many-to-one, many-to-many, one-to-one, plain reference.
  - View state (e.g. side panel open) also lives in the synced model graph (user settings object), so it persists and syncs for free.
  - The wall: ~50,000 objects. On a modern machine that's ~0.8-1 s to load into memory, acceptable but not fast enough, and they needed far more. Only a few model types (workspace, teams, users) are small; issues, comments and history are the bulk.
  - Key abstraction claim: queries are an implementation detail; the right layer is a graph that is synchronous-looking yet asynchronous underneath.

- Mechanisms (the API evolution)
  1. **Lazy collections.** Same array-like API (`elements`, `length`, `map`, `filter`, `find`, `forEach`). Any access is a hint to start hydration; it immediately returns what it has (possibly empty), then populates; MobX re-renders. Problem: "empty" is ambiguous; an empty team shows the onboarding splash then flips to the issue list (flash).
  2. **Suspense integration.** `collection.hydrate()` returns a promise (already-resolved if loaded); helper `resolvePromise(p)` returns the value if resolved or **throws the promise** to the nearest React Suspense boundary, which shows a fallback and re-renders when resolved. Now an empty state is only shown when truly empty.
  3. **Lazy references.** Plain JS pointers to not-yet-loaded objects become `undefined` and crash. Replaced with a `LazyReference` object that *is* a promise (await/resolvePromise in components) and also exposes `.value` (possibly undefined) for imperative code like command-menu actions.
  4. **Bulk hydrate + types.** `hydrate(comment)` resolves the object and all its lazy refs; return type `Hydrated<Comment>` maps every lazy reference's `.value` to non-optional at the type level. Components can declare they *require* a hydrated object, pushing loading responsibility up the tree.
  5. **Network fallback for free.** A model loader tries IndexedDB first, then fetches over the network (GraphQL), writes into IndexedDB, returns. No front-end change; latency goes from ~10-100 ms to ~0.5-1 s on cache miss. Today ~95% of data is not on the client until needed.
  6. **Route-level preloading on intent.** Associate routes (React Router) with the models they need; start loading when the user hovers a link for more than ~5 ms; on click, data is usually ready, else show one spinner and render the page in one go. Avoids the "20 objects popping in one by one" effect of pure eventual hydration.

- Decisions & trade-offs
  - Synchronous in-memory graph = fastest dev velocity, limited by memory/startup at ~tens of thousands of objects.
  - Lazy-with-flash (eventually consistent UI) works with zero dev effort but looks janky; Suspense + preloading costs a bit of API surface but gives coherent rendering.
  - `.value` (may be undefined) vs awaited/hydrated access: convenience for imperative code vs type-safe guarantees.
  - Network-backed lazy loading sacrifices full offline coverage for unlimited dataset size.

- Rules of thumb
  - Wrap relations in your own collection/reference types from day one, even if they're just arrays now; it's the seam that lets you change loading strategy later.
  - Distinguish "not loaded yet" from "empty"; never render empty-state UI until data is known complete.
  - Encode loading guarantees in types (Hydrated<T>) so the compiler enforces them.
  - Preload by route and by user intent (hover/press-in), not by click.
  - Load small, always-visible models eagerly; make the high-cardinality ones lazy.

- Failure modes / gotchas
  - Empty-state flash when lazy collections start empty.
  - Undefined-pointer crashes when references point at unloaded objects.
  - Waterfall/popcorn rendering if nothing preloads.
  - (note: Linear-style hover prefetch doesn't translate directly to touch screens; on mobile use press-in, viewport visibility, or next-likely-screen prediction instead.)

- Relevance to Sam
  - Tereka/Trameter apps (React Native or PWA) should define a thin data layer of collections and lazy references over the local DB from day one, even if v1 loads everything; it costs little and saves a rewrite.
  - Tereka: keep current month's cups/budgets/transactions eager; make multi-year history, receipts, and analytics lazy. Use Suspense-like gating so a slow phone never shows "You have no transactions" before the DB has loaded; that kind of flash destroys trust in a money app.
  - Trameter: local cache first, network on miss, write-through to cache, matches a travel catalogue well; previously viewed destinations and bookings then work offline automatically. Preload the next screen's data when a result card becomes visible or is pressed, since hover doesn't exist on phones; on 2G/3G that prefetch window is what makes the app feel instant.
  - Combined with the previous talk: the same seam lets you start with full local replication and later move to on-demand + batched loading as data grows, without touching screens.

