# sysdes-1 — cross-cutting principles

1. **Every remote call is a liability: give it a timeout, bounded retries, a fallback, its own bulkhead and a circuit breaker.** Slow failure is worse than fast failure because it ties up threads across the call chain. (Newman, Principles of Microservices; Evans, Mastering Chaos)
2. **Set timeouts from real latency percentiles, not defaults.** A 2-minute timeout let one slow legacy app take down a whole site in 15 minutes; ~2 s based on p90 fixed it. (Newman)
3. **Fallbacks must be tested end to end and sized for full failure.** Netflix's 2014 subscriber outage: fallbacks were returned correctly but callers two hops up mishandled them; and a cache-miss fallback to the DB cannot carry the whole cache's load. (Plsek, Chaos at Netflix; Evans)
4. **Define the critical path and prove it works with everything else switched off.** Classify dependencies as critical by experiment, not owner opinion (the "non-critical" DB that broke Bandersnatch). (Evans; Plsek)
5. **Availability multiplies down: ten 99.99% services in series give ~99.9%.** Fewer hard dependencies on the critical path beats making each one perfect. (Evans)
6. **Measure user outcomes, not server health.** One north-star metric (Netflix SPS) judges every change; canaries on cluster metrics miss retry-masked and downstream failures. Use sticky, hashed user cohorts and per-second, auto-aborting monitoring. (Plsek)
7. **Most outages come from change (~70% at Uber; Netflix outages peak at weekday 9am pushes).** Invest in safe delivery: canaries, staged one-region-at-a-time rollouts, fast rollback, feature flags with global kill switches. (Kalva, Uber; Evans; Fang, Cloudbleed)
8. **Kill switch first, root cause later.** Cloudflare stopped a memory leak by flipping per-feature global kills; the one old feature without a switch cost hours. Every feature, including legacy ones, needs one. (Fang, Cloudbleed)
9. **Retries require idempotency.** Generate an intent/idempotency ID before the side effect, reuse it on every retry, enforce it atomically (unique constraint), store and replay the original response; on unknown outcome, query status before re-executing. (Bhayani; Stripe API design)
10. **Each service owns its data; integrate through APIs, never a shared database.** Shared schemas freeze evolution (40 services on one schema; Netflix's add-a-column projects). Keep middleware and gateways dumb, smarts in services. (Newman; Evans)
11. **Independent deployability is the golden rule**, enabled by consumer-driven contract tests (Pact) and coexisting versioned endpoints (expand-contract). (Newman)
12. **Design APIs for the long term: plain names, enums over booleans, nested objects, verbs for side effects, echo changed state, `type` field for polymorphism, backward compatibility, gated betas.** Names and shapes outlive their authors. (Stripe)
13. **Collapse duplicate work before it reaches storage.** Discord's request coalescing plus routing by channel ID protected hot partitions; a faster database alone would not have. Request-level caching does the same inside one request. (Coding with Lewis/Discord; Evans)
14. **Expect whales: design partition keys and caches for entities orders of magnitude hotter than the median.** (Discord; Evans' subscriber service)
15. **Migrate with dual writes from a cut-over point plus checkpointed backfill; move small clusters first, the critical one last.** (Discord)
16. **Hidden hard limits and half-finished reconcile loops cause slow-burn outages.** Know every cap (slots, pools, quotas) and alert before it; make sync loops idempotent and tolerant of per-item failure; watch load distribution, not averages. (Fang, Slack 2020)
17. **Untested monitoring and untested implicit behaviour are both latent bugs.** Slack's alerts never fired because they'd never been tested; Cloudflare broke because a migration dropped a pointless empty buffer that old code depended on. (Fang x2)
18. **Test in production safely by tagging test traffic end to end** (headers propagated to every sink, test accounts, shadow writes), and probe public flows from outside your own infrastructure. (Kalva, Uber; Plsek)
19. **Turn incidents into automation.** Incident -> review -> pattern -> automated check in the "production ready" checklist and delivery pipeline; humans won't repeat manual tuning. Drill failovers on a schedule so they can't rot (Uber weekly DC failover). (Evans; Kalva)
20. **Organise teams around the architecture you want (inverse Conway); solutions first, team second.** (Evans; Stripe)

---

## Josh Evans (Netflix, InfoQ) — Mastering Chaos: A Netflix Guide to Microservices (https://www.youtube.com/watch?v=CZ3wIuvmHeM)
**Microservices are an organic system: their health depends on defending every dependency, removing single points of failure, automating operational discipline, making change safe, and organising teams around the solution rather than the org chart.**

- **Mental models / first principles**
  - Starting point (Netflix ~2000): one monolithic Java app plus one giant Oracle "store" DB linked to other DBs. Problems: a slow memory leak took over a week to find because many changes shipped together weekly; the DB was a single box (everything down when it went down), scaled only vertically each holiday; apps read table schemas directly, so adding a column was a cross-team project. Lesson: shared code base + shared schema = no agility and huge blast radius.
  - Microservice value = separation of concerns, encapsulated data behind an API, horizontal scaling, workload partitioning. Evans says it barely works without an elastic, automated (cloud) environment.
  - A "service" from a caller's point of view is not just the stateless box: it is client library + cache client + fallback orchestration (cache -> service -> DB -> backfill cache). Treat that whole bundle as the thing you own.
  - Four lenses for the problems: **dependency, scale, variance, change.**
- **Mechanisms**
  - Netflix edge: ELB -> Zuul (dynamic routing proxy) -> API gateway (fans out to middle tier) plus legacy NCCP tier for playback; middle tier includes A/B, subscriber, recommendations; platform services for discovery (Eureka), dynamic config, crypto; persistence.
  - **Hystrix**: structured timeouts and retries, fallbacks (static/degraded response instead of error), isolated thread pools per dependency (bulkheads), circuit breaker that stops calling a failing dependency and fails fast until it recovers. (note: Hystrix has been in maintenance since 2018; modern equivalents are Resilience4j, Envoy/service-mesh outlier detection, or library-level breakers.)
  - **FIT (Fault Injection Testing)**: inject failures via request context, either synthetic (per device/account override) or a percentage of real traffic, so a dependency looks down everywhere it is called, directly or indirectly, without actually taking it down.
  - **Availability arithmetic**: 10 services each at 99.99% (about 53 min/year down) compose to about 99.9% overall (about 8-9 hours/year). Dependencies multiply downtime.
  - **Critical microservices**: define the minimal set needed for core flow (open app, browse e.g. a popular list, press play). FIT "recipes" blacklist every non-critical service in production for short windows to prove the core still works. Much cheaper than testing every pairwise combination.
  - **Persistence / CAP**: under a network partition choose consistency or availability. Netflix chose availability plus eventual consistency with Cassandra; tunable consistency (write to one node, local quorum, or all) trades durability against availability.
  - **Multi-region**: after the Christmas Eve 2012 AWS ELB control-plane outage in us-east-1 (everything in one region), Netflix moved to 3 regions able to evacuate traffic from any one.
  - **Stateless services**: no instance affinity, losing a node is a non-event; autoscaling (min/max + metric, boot from an image) gives efficiency, replaces bad nodes and absorbs spikes, DDoS or perf regressions while you diagnose. Chaos Monkey kills nodes to keep that true.
  - **Stateful services** (DBs, caches, apps with big in-memory state): losing a node is an event, may take hours to replace. Avoid mixing business logic and large state in one app; it made multi-region replication hardest.
  - **EVCache**: memcached wrapper, sharded, each write copied to nodes in multiple availability zones; reads local, fall back cross-AZ. Scale at the time: ~30M req/s, ~2 trillion req/day, hundreds of billions of objects, tens of thousands of memcached instances, linear scaling with ms latency.
- **Decisions & trade-offs**
  - Client libraries vs bare REST: libraries remove duplicate logic across 20-30 callers, but they become a new in-process monolith inside callers (the "hookworm"): unexpected heap use, bugs, transitive dependency conflicts. Netflix's consensus: keep libraries thin, limit logic and heap, decide case by case.
  - Polyglot and containers (Python, Ruby, Node.js, Docker): sensible reasons (e.g. moving UI teams' Groovy scripts out of the API gateway into isolated Node apps, because those scripts once ate all API memory and got deleted by accident), but real costs: new tooling for insight/triage, fragmented base images, a whole new container platform (Titus), deciding whether to rewrite platform libraries, and a fresh learning curve of breakage. Response: make cost of variance visible, keep JVM primary, prioritise support by impact, seek reusable solutions (generic delivery, auto-generated clients).
  - Conway's law: two edge tiers (NCCP RPC/XML/custom tokens vs API REST/JSON/OAuth) came from two orgs, forcing client devs to switch worlds and blocking features like returning short-lived licences with the movie list. Fix ("Blade Runner"): fold NCCP into Zuul and the API gateway, push pieces into small services (security, subtitles/dubs, metadata), then reorganise teams. "Solutions first, team second."
- **Rules of thumb / checklist**
  - Every remote call: timeout, bounded retry, fallback, bulkhead, circuit breaker; then prove it with fault injection under real load.
  - Define and regularly test the critical-path service set with everything else turned off.
  - Request-level caching: first lookup per request pays, later ones are free. Never treat a cache or service as free to call repeatedly.
  - Separate batch/offline traffic from online traffic on shared clusters.
  - Fallbacks must be able to carry the load they will receive when the primary fails completely; otherwise fail fast.
  - Redundancy for stateful data across failure domains (AZs, regions).
  - "Production ready" checklist, each item automated: alerting, autoscaling, Chaos Monkey, red/black deploys for fast rollback, staged one-region-at-a-time rollouts, automated canary analysis.
  - Learning loop: incident -> review -> remediation -> spot pattern -> automate -> drive adoption ("knowledge becomes code"). Humans won't redo manual tuning repeatedly (operational drift in alert thresholds, timeouts, throughput).
  - Outages cluster on weekdays and around 9am pushes: change is the main cause, so invest in safe delivery (Spinnaker with canaries and staged regions).
- **Failure modes & incidents**
  - Squid/HAProxy caches with one copy per customer: one node died, all of Netflix went down (no bulkheads), 3.5 hours to refill the cache.
  - Subscriber service: called by almost everything, online and batch sharing one EVCache cluster, called many times per request, 800k-1M req/s at peak. When EVCache fell over, the "logical" fallback to service + DB could not take that load, so the whole subscriber service died. Fixes: split batch from real-time, request-level caching, fail fast, and plan an encrypted token on devices carrying enough identity to keep serving if subscriber is down.
  - Groovy scripts in the API gateway: rogue script versions exhausted memory.
  - Deploying a bad change to all regions at once leaves nowhere to fail over.
- **Relevance to Sam**
  - Trameter supplier calls (Viator, RateHawk) are exactly the "crossing a chasm" calls: each needs timeouts, retries with limits, breaker, and a degraded fallback (cached availability/prices marked stale, "check live price" CTA) so one supplier outage never takes down search or the Drive Button.
  - Define Trameter's critical path (search -> view -> book) and test it with all non-critical services (recommendations, analytics, enrichment) turned off.
  - Watch for the subscriber anti-pattern: a "user profile" or "location lookup" service that everything calls many times per request; cache per request and size fallbacks honestly.
  - For Tereka, keep the money-planning core independent of nice-to-have services, and stage releases so a bad deploy can be rolled back quickly.

## Ales Plsek (Netflix, AWS re:Invent 2022) — The evolution of chaos engineering at Netflix (NFX303) (https://www.youtube.com/watch?v=Xbn65E-BQhA)
**Chaos engineering matured from killing random instances into a general, safe, per-user experimentation platform that measures the member impact of any change (failure, code, config, data, load) in production.**

- **Mental models / first principles**
  - One business metric is the north star: **SPS (stream starts per second)**. Every experiment is judged by its effect on that user-facing number, not by server health alone.
  - Servers can look healthy while users cannot stream. Service-level metrics (CPU, error rate on a cluster) miss failures that surface further up the call chain or on the device.
  - Fallbacks that have never been exercised are untested code. The danger is often not the failing service but how its *callers' callers* handle the degraded response.
  - Every experiment is built from three knobs: **treatment** (failure, latency, code/config change, new data file), **allocation** (sticky vs non-sticky users), **scope** (instance, cluster, request/device, or unscoped = everywhere).
- **Mechanisms (evolution path)**
  1. **Chaos Monkey**: randomly terminate instances on a schedule. Built services resilient to node loss; today its value at Netflix is minimal because that resilience is assumed (Kubernetes gives much of it).
  2. **2014 subscriber outage**: the subscriber service (sign-up, profiles; not needed to stream for an already-authenticated device) threw errors and correctly returned fallbacks, but upstream callers mishandled the fallbacks, so nobody could stream. Led to **FIT (Failure Injection Technology)**: injection points in IPC libraries (gRPC, REST, GraphQL; client or server side), DB clients (Cassandra), caches, Kafka, S3; treatments of fail, delay, or delay-then-fail; scenario = blueprint, session = running scenario.
  3. **Game days**: team in a room launches a FIT scenario (e.g. fail gRPC calls from playback to subscriber) and watches errors and SPS; effective but costly in people-hours and crude (fails all A->B traffic).
  4. **Request-context propagation (CRR)**: custom headers carried through every hop; a **FIT filter at the edge gateway** tags requests; each injection point checks the header. Scope goes down to a single request or a single device/customer ID. Engineers could now test failures on their own device within seconds, without a chaos specialist; every session records distributed traces showing where the fallback broke. Example: the "double thumbs up" ratings launch was validated as non-critical (zero SPS impact) by failing ratings calls from playback on the developer's device. Teams added FIT headers to smoke and integration tests.
  5. **Canaries** (randomised controlled experiment): spin up a baseline cluster and a canary cluster from the same small random traffic slice; compare metrics (Spinnaker + Kayenta). Combining canary + FIT = inject failure only into the canary cluster.
  6. **Problems with plain canaries**: (a) non-sticky retries mask canary failures (retry lands on baseline and succeeds); (b) a "successful" response can break a device further upstream, invisible in cluster metrics.
  7. **Sticky experiments**: an override header pins each tagged request (and its retries) to its population's cluster. **User allocation via consistent hashing** of device ID (e.g. 1% canary, 1% baseline, 98% untouched), so you know exactly which devices were in the experiment.
  8. **Event-based member monitoring**: device logs (stream start, stream start error, app crash) plus first-tier service events, streamed in real time, filtered to experiment devices only; pushed to Elasticsearch for per-device debugging and turned into counters at **per-second resolution**. Runs of 20-40 minutes for statistical confidence, but auto-abort within seconds on deviation because sticky users cannot escape the treatment.
  9. **ChAP (Chaos Automation Platform)**: any engineer configures an experiment and it runs on random real users with automatic early termination. The 2014 subscriber scenario now runs monthly automatically.
- **Experiment types that fell out of the platform ("infrastructure experimentation")**
  - Sticky canary for any change (code, property, new instance type): the only way engineers trust "no SPS impact".
  - **Unscoped chaos**: fail a dependency from every caller to simulate a total outage and classify the service as critical or not. Story: a DB owner said "not critical"; minutes later Bandersnatch's interactive episodes broke. Run quarterly.
  - **Data canary**: serve a new version of a data file only to the canary.
  - **Squeeze**: step up traffic to the canary every ~5 minutes to find max throughput, tune concurrency limits/thread pools/container size; feeds autoscaling, failover and cost sizing. Run monthly.
  - **Priority load shedding** at the edge: throttle low-priority requests for the canary population and confirm play still works.
  - Chaos on Open Connect CDN boxes: confirm devices reconnect to another box or AWS.
- **Decisions & trade-offs**
  - Coarse scope (instance, cluster) is easy but noisy and risky; per-request scope plus stickiness gives precise, low-blast-radius, measurable experiments but needs context propagation, routing overrides and real-time client telemetry.
  - Short experiments limit user pain; per-second monitoring plus kill switch makes production experiments acceptable.
- **Rules of thumb / adoption ladder**
  - Have fallbacks first; chaos without them only proves you will fail.
  - Start with node-kill (Chaos Monkey, AWS Fault Injection Simulator, Kubernetes already helps), then canaries in the pipeline, then tracing/header propagation (Zipkin/OpenTelemetry), then fault injection in sidecars or interceptors (Envoy supports basic fault injection).
  - Measure from the user's device outward, not the server inward.
  - Classify every dependency as critical/non-critical by experiment, not by owner opinion.
- **Failure modes & gotchas**: fallback mishandled two hops up; retries hiding canary regressions; owners misjudging criticality; successful responses that still break the client.
- **Relevance to Sam**
  - Pick one north-star metric per product: for Trameter "successful bookings/min" or "search results rendered with bookable options"; for the Drive Button "articles rendered with working buttons"; for Tereka "plans saved/viewed correctly". Judge every release against it.
  - Add a request-scoped "fail this supplier" header to Trameter's supplier adapters (Viator/RateHawk) so you can test degraded booking flows on your own account in prod and in integration tests.
  - Use consistent-hash user bucketing for canaries; keep retries sticky so a broken new version is not hidden.
  - Classify each supplier and internal service as critical or not by actually switching it off for a test cohort.

## Siva Kalva (Uber Engineering) — Building Reliable Microservices @ Uber (https://www.youtube.com/watch?v=LFyK-Li2-ZQ)
**With ~4,000 microservices and most outages caused by code changes, reliability comes from a layered test pyramid that pushes feedback earlier, plus continuous load, failover and chaos testing in production with test traffic isolated end to end.**

- **Mental models / first principles**
  - Uber's goal framing: a rider must complete a trip and an eater must get food *despite* failures, including a whole data-centre failover.
  - Traffic is spiky (weekly cycles, intraday peaks, Halloween and New Year are annual peaks) and grows so fast that today's peak becomes normal load in 3-4 months. Capacity planning is a permanent, recurring problem, so it must be tooled, not done by hand.
  - Roughly **70% of outages traced to code changes** (their review of the prior year). One endpoint (e.g. driver goes online) can fan out to ~100 services; a business flow may touch ~300. So the core question is: how do I know my change breaks nothing *before* merge?
- **Mechanisms**
  - The Halloween 2014 outage spawned two platforms: **Hailstorm** (load testing for single services, sets of services, and data-centre capacity planning, run on commits to catch perf regressions against promised throughput) and **uDestroy** (chaos/resilience platform).
  - After a West Coast data-centre meltdown stopped trips, Uber built tooling to **simulate a full data-centre failover weekly** (e.g. every Wednesday). Every service is forced to be active-active across DCs by design; if someone forgets, the weekly drill reveals it.
  - **Test pyramid**: unit (most tests, cheap) -> integration (crosses 2+ services; run pre-PR, on PR, on master) -> performance/load -> resiliency (failure injection on prod services) -> external/public API probes -> very little manual testing.
  - **Integration testing across a huge graph**: two philosophies. (1) *Hermetic*: bring all dependencies up on one box (Docker containers on the laptop and in Jenkins), no network. (2) *Testing in production/staging*: share real infrastructure but isolate test traffic. A networking agent/router knows the environment (laptop, CI, staging, prod) and can, e.g., send **writes to a staging Cassandra cluster while reads hit production**. A declarative YAML lets owners choose local containers vs remote services.
  - **Multi-tenancy in prod**: every request is tagged (via tracing context) as test or prod and the tag propagates to leaf systems (Kafka, storage). Test accounts (test riders, drivers, eaters) are first-class; frameworks let engineers script a business flow without learning every system. **Shadow storage**: test writes go to separate namespaces/tables so they can be compared before rollout without polluting prod data. Must also isolate compute (so test load doesn't throttle prod), network, and in-memory state (e.g. a dictionary of driver IDs must not fill with test drivers). A test rider must never be dispatched to a real driver.
  - **Stubbing service / capture-and-replay**: record real requests and responses through a service, replay against a modified build in CI; good for config and schema changes. Idea: auto-generate tests from captured input/output. Downsides: fixtures go stale and miss rare scenarios, so mix with real integration tests.
  - **Test registry / bisecting the graph**: once a graph passes, swap nodes one at a time with new binaries to find which dependency caused a regression.
  - **Resiliency testing in prod**: network simulations, resource pressure, simulated DC migrations, run continuously; requires a defined steady state and automatic containment/stop when metrics leave bounds.
  - **External probes** from Google Cloud and AWS (outside Uber's DCs) hit public APIs and full scenario flows (request trip, complete, get charged) to catch breakage before customers do and protect promised 3-4 nines.
  - Manual visual tool: drop test riders and drivers in a city at a time and watch the flow, shareable as a file for edge cases.
  - Repos: ~2,000 repos for ~4,000 services (multi-repo): small test selection and fast runs, but version-conflict pain for shared libraries used by hundreds of services; experimenting with monorepo where test selection and flakiness become the issue. Mostly Go and Java.
  - Latency budget: most "touch" latencies under ~400 ms, so S3 is not on hot paths (used for backup); caches/DBs first, blob store only when needed.
- **Decisions & trade-offs**
  - Duplicate everything for test isolation (expensive hardware) vs share everything (needs very careful code everywhere). Uber leans on request tagging and shadow writes in shared infra.
  - Hermetic tests: fast and deterministic but can't run the whole world; prod testing: realistic but needs isolation at every layer.
  - Recorded fixtures: fast and high-confidence early, but drift from reality.
- **Rules of thumb**
  - Get feedback before the PR; run integration tests at pre-PR, PR, and master stages; load/resiliency on master builds heading to staging/prod; external probes on release/prod.
  - Load-test every service routinely and forecast capacity ~90 days ahead before known peaks.
  - Drill DC/region failover on a fixed schedule so active-active cannot rot.
  - Probe your public APIs from outside your own infrastructure, with end-to-end scenario checks, not just health endpoints.
  - Tag test traffic and test accounts from the edge to every sink.
- **Failure modes**: Halloween 2014 outage; DC meltdown stopping trips; shared-library version conflicts; stale replay fixtures; test data leaking into prod state.
- **Relevance to Sam**
  - Trameter booking: build synthetic "test traveller" accounts and tag their requests so a full search -> book -> confirm flow can run against production continuously, routed to supplier sandboxes (Viator/RateHawk test endpoints) and shadow tables, never creating real bookings or charges.
  - Record and replay supplier responses to test adapter changes and schema changes offline; refresh recordings regularly because supplier payloads drift.
  - Run an external synthetic probe (from a different cloud) that performs a scenario check of search and booking and alerts before users notice.
  - Plan capacity around travel peaks (holidays, Detty December in Lagos) with load tests, not guesswork. Same for Tereka around salary days and month-end.

## Sam Newman (ThoughtWorks, Devoxx 2015) — Principles of Microservices (https://www.youtube.com/watch?v=PFQnNFe27kU)
**Microservices are small, independently deployable services modelled around a business domain; eight principles (domain modelling, automation, hiding internals, decentralisation, independent deploy, consumer first, isolating failure, observability) decide whether you get the benefits or a distributed mess.**

- **Mental models / first principles**
  - Definition: small autonomous services that work together, modelled around a business domain; separate processes communicating over the network; the whole point is **independent evolution and deployment**. Microservices = an opinionated flavour of SOA.
  - Microservices "buy options": many more decisions (stack, datastore, patterns) per system. Without guiding principles that becomes exhausting and inconsistent. Use a layered set: **company goals -> architectural principles -> practices**. Goals change rarely (yearly), principles somewhat more often, practices often (tech churns). Heroku's 12 factors are an example of principles tied to an end goal.
  - Distribution does not give resilience for free: more machines and network links = larger failure surface. A monolith split into 12 pieces where any piece failing breaks everything is a "distributed single point of failure"; Newman's advice there was to merge it back.
- **The eight principles and mechanisms**
  1. **Model around the business domain** (vertical slices: invoicing, shipping, inventory), not technical layers (presentation/business/data services, which make every feature cut across 2-3 teams). Domain-aligned APIs are more stable; seams can be recombined for web/mobile; teams become domain experts. Use DDD bounded contexts and subdomains to find seams.
  2. **Culture of automation**: infrastructure as code, enough tests to trust a release, every check-in a release candidate. REA (Australia): 2 services to prod in 3 months, then 9 more months to reach ~10 because the platform/tooling had to be built, then 60 service types 6 months later (hockey stick; Gilt saw the same). Upfront and ongoing investment lowers the "transaction cost" per service.
  3. **Hide implementation details**: the most common integration anti-pattern is two services sharing a database. You can no longer rename a column or restructure safely. Story: 40 services integrated on one schema; to find who used it they switched the DB off during the day and waited for phone calls. Go through an API so owners choose what is exposed. Inside the API, think bounded context: "customer" in sales differs from "customer" in support; do not serialise a whole object graph to JSON. It is easier to expose something later than to hide something already exposed.
  4. **Decentralise**: optimise for team autonomy: self-service provisioning, shared/collective governance (communities of practice) rather than one central architect. **Keep middleware dumb** ("smart endpoints, dumb pipes"): message brokers that become domain-aware or enforce canonical models force changes in a centrally owned bus. Warns API gateways risk becoming the ESB of the microservice era.
  5. **Deploy independently** (the golden rule): if 5 services always deploy together, fix it before adding a 6th. Prefer **one service per host** (VM/container) over many per host (shared app servers like JBoss/IIS), which brings side effects (one CPU-hungry bug or conflicting prerequisite kills neighbours). **Consumer-driven contracts**: consumers write executable tests of their expectations, run in the provider's CI; a failure tells you which consumer you'd break (tool: **Pact**, plus Pact Broker storing expectations across consumer versions). For breaking changes: **coexist endpoints** (v1 and v2 side by side, migrate consumers, retire v1; expand-contract), or run two service versions (works when consumers can't change, but is effectively a code branch: bug fixes twice, harder discovery).
  6. **Consumer first**: APIs are UIs for developers. Good docs (Swagger/OpenAPI, try-it-in-browser), service discovery (Consul) for what runs where, a "humane registry" page per service joining docs, runtime info and an owner contact.
  7. **Isolate failure**: incident (classified-ads site, ~2009): a strangler proxy over legacy apps; ~10 nodes normally 30-60 concurrent requests each, with 6-8k req/s mostly cached; one rarely used downstream app started **failing slowly**, proxy threads blocked on 2-minute timeouts, the single shared thread pool exhausted, concurrency per node rose to 800+ within 15 minutes and the whole site died. Fixes: (a) **timeouts** cut from 2 min to ~2 s, set from normal response-time percentiles (~p90 fine) accepting some aggressive timeouts; (b) **bulkheads**: a thread pool per downstream app; (c) **circuit breakers**: open after N errors/timeouts, fail fast, degrade the UI for that vertical with a clear message; also used to take a dependency offline deliberately during deploys for near-zero downtime. Apply breakers even around DB connections. Reference: Michael Nygard, *Release It!*.
  8. **Highly observable**: stop SSH-ing into boxes; aggregate logs (Splunk, ELK, hosted) and metrics (Prometheus, time-series with drill-down). **Correlation IDs**: generate at the first action, pass in a header on every downstream call, log everywhere; then one ID pulls the full cross-service story (Zipkin for latency tracing). Establish the convention early because retrofitting into a complex system is costly. A client even drew live service-interaction diagrams from correlation IDs in logs.
- **Q&A points**
  - UI with vertical services: server-rendered page fragments stitched by thin scaffolding, or component composition; for mobile use **Backends for Frontends** (one BFF per client type, owned by that UI team) to make coarse calls and save battery/data.
  - "Customer" data: rather than one giant customer service, keep a small identity/auth core and let each domain store its own local records keyed to that identity (like separate government agencies holding licences, tax, health).
  - Shared data: avoid copying others' data into your DB (ownership becomes unclear); prefer caching with explicit cache headers; if you need strict consistency, go back to the source of truth.
- **Rules of thumb**: one owner per data store; contracts tested in CI; versioned coexisting endpoints for breaking changes; timeouts from real percentiles; a thread pool/bulkhead per dependency; breakers with UI degradation; correlation ID from day one.
- **Relevance to Sam**
  - Trameter: one adapter service per supplier (Viator, RateHawk) with its own bulkhead, timeout and breaker; when a supplier is down, hide only that supplier's inventory with a clear notice rather than failing search. Breakers double as a way to pause a supplier during maintenance.
  - Never let the Drive Button pipeline and the booking service read each other's tables; expose APIs and use contract tests so changes in one don't break the other.
  - Model Trameter around domains (search/discovery, booking, payments, content/Drive Button, locations) and keep a lean identity core with domain-local user data; same for Tereka (identity vs plans vs transactions).
  - Put a correlation ID on every request, including outbound supplier calls, so a failed booking can be traced end to end.
  - (note: Hystrix mentioned here is in maintenance; prefer Resilience4j/Polly or a mesh. Pact remains current. OpenAPI is the successor name of Swagger spec.)

## Coding with Lewis (summarising Bo Ingram's Discord engineering blog) — How Discord Stores TRILLIONS of Messages (https://www.youtube.com/watch?v=lLrzoyU4BPc)
**Discord moved trillions of messages from Cassandra to ScyllaDB with no downtime, but the bigger win was a request-coalescing data-service layer in front of the database; a new database alone would not have fixed hot partitions.**

- **Mental models / first principles**
  - Growth changes which problems matter: ~10M users (2017) to 140M+ (2021). Cassandra grew from 12 nodes (billions of messages) to 177 nodes (trillions) and became an operational burden.
  - The data model shapes the failure: messages were partitioned by **(channel_id, static time bucket)** and replicated 3x. A tiny server and a giant server (e.g. Midjourney, messages every millisecond) share the same scheme, so a giant channel becomes a **hot partition**.
  - In LSM-tree stores like Cassandra, **reads cost more than writes**: writes go to a commit log and memtable and flush later; reads may consult several SSTables on disk. A burst of reads on one hot partition raises latency for the whole cluster (one closed lane slows the whole road).
  - "Shiny object syndrome": changing databases is not the whole answer; much pain came from access patterns and your own setup. Yet do not cling to a stack that no longer fits.
- **Mechanisms**
  - Old pain: compaction (merging SSTables to keep reads fast) kept getting deferred, became more expensive, and cascaded into more slowdowns ("maintenance debt"). JVM garbage-collection pauses needed constant tuning.
  - **ScyllaDB**: Cassandra-compatible (same query/data model), written in C++, no GC pauses, shard-per-core design. Discord had already moved every other cluster to Scylla first, leaving the largest (messages, ~177-200 nodes) for last.
  - **Data services** (Rust + Tokio, between the API monolith and the DB): one gRPC endpoint per query, **no business logic**. Key feature: **request coalescing**: if many users request the same rows at once (e.g. an @everyone ping or announcement), only one DB query runs and the result fans out to all waiters. Plus **consistent routing by channel_id** so all requests for one channel hit the same data-service instance, which is what makes coalescing effective.
  - **Zero-downtime migration**: (1) boot a new Scylla cluster; (2) pick a cut-over time; dual-write new data to both; (3) back-fill historical data behind it. The stock Scylla/Spark migrator estimated ~3 months, so they wrote a Rust migrator: read token ranges, checkpoint progress in SQLite, write to Scylla. It ran at ~3.2M messages/s and finished in ~9 days (a few tombstone-heavy ranges needed special handling).
  - Results (from the blog): 177 Cassandra nodes -> 72 Scylla nodes; p99 historical message fetch from ~40-125 ms to ~15 ms; insert p99 from ~5-70 ms to a steady ~5 ms. The system was smooth through the 2022 World Cup final, with traffic spikes visible at each goal.
- **Decisions & trade-offs**
  - Wire-compatible replacement (Scylla for Cassandra) minimises app changes vs a full data-model rewrite; but compatible systems keep the same partition-design weaknesses, hence the coalescing layer.
  - A thin data-access tier adds a hop but gives a place to coalesce, route, rate-limit and protect the DB.
  - Writing a custom migrator is worth it when the generic tool's timeline makes dual-running too long.
- **Rules of thumb**
  - Design partition keys knowing that a few entities will be orders of magnitude hotter than the median.
  - Collapse identical concurrent reads (singleflight) before they reach storage; route by entity key so collapsing works.
  - Do not defer storage maintenance (compaction, vacuum, reindex); the debt compounds.
  - Migrate the easiest/smaller clusters first to build confidence, the critical one last.
  - Migration recipe: new cluster -> dual write from a cut-over point -> backfill history with checkpoints -> validate -> switch reads -> retire old.
- **Failure modes**: hot partitions causing cluster-wide latency; GC pauses; deferred compaction cascading; long dual-run windows; tombstones in LSM stores slowing reads/migration.
- **Relevance to Sam**
  - Trameter search and the Drive Button: popular destinations (e.g. Lagos, Dubai, Paris) or a viral blog post create hot keys. Put a coalescing/cache layer (singleflight per destination+date) in front of supplier calls and the location DB so 1,000 identical requests cause one Viator/RateHawk call; this also protects supplier rate limits.
  - Migrating the ~6M-row GeoNames/master location dataset or Tereka's store later: use dual-write + checkpointed backfill rather than a big-bang switch.
  - Choose partition keys for time-series data (bookings, Tereka transactions) by user/entity + time bucket, and watch for outlier "whale" entities.
  - (note: the video says "2023 Rust"; details are accurate to Discord's March 2023 blog. Scylla moved to a source-available licence in late 2024, worth checking before adopting.)

## Stripe (Stripe Sessions 2019 talk; speaker not named in transcript) — The principles behind great API design (https://www.youtube.com/watch?v=IEe-5VOv0Js)
**Great APIs come from putting users first, spending real time on polish, following explicit design conventions enforced by a cross-functional review, dogfooding, and shaping the org chart to match the product you want.**

- **Mental models / first principles**
  - APIs are infrastructure: every design decision is inherited by every business built on it, for years. Names and shapes live far longer than you expect (Unix `rm`/`cp`/`mv` were short because keystrokes and network time cost money on old terminals; we still type them).
  - Apollo analogy: the hardest problems of large software efforts are organisational (communication, onboarding, testing, modularity so teams can work in parallel, review gates before launch).
  - Stripe scale (2019): >250M API requests/day, >4,000 API versions shipped per year, >500 endpoints, >800 engineers worldwide.
  - There is no secret: polish is accumulated small decisions (the sourdough analogy). It requires many engineers who understand users involved across the whole lifecycle.
- **Mechanisms / process**
  - **Users first**: Amazon's "working backwards" (press release, FAQ, customer experience, mock-ups, user manual before code). Stripe's first API went through 3 major redesigns after sitting with prospective users; founders got an email for every API error and a page for every support ticket; engineers wrote the docs. Today: feedback widgets (CSAT + free text) on docs and dashboard routed to product teams; in-person sessions (e.g. London for SCA async payment APIs); top-asks lists across segments; products like Sigma (SQL over your Stripe data) came from seeing users repeatedly ETL their data.
  - **Design process for a new API**: design doc (endpoints, resources, events, response/param/webhook changes) -> cross-functional review (platform ops, developer experience, front-end tooling, security) asking: consistent with existing patterns? consistent across language libraries? how does it look to outsiders? what expectations could it break? effect on APIs layered on top? adoption/migration friction? -> user testing -> **gated beta** to specific users on a real working API -> docs + new API version -> incremental rollout with monitoring. Issuing ran behind a gate for over a year. Remove gates aggressively after launch to avoid long-lived dual code paths.
  - Client libraries and API reference are **auto-generated from source** so they are always accurate.
  - **Four properties**: simple (top-level resources map to real-world concepts), composable (blocks fit together; using more gives cumulative advantage, e.g. Connect -> Billing -> Terminal -> Sigma), predictable (same operation, same outcome; **idempotent requests** so retries never double-charge), backwards compatible by design (old integrations keep working; users upgrade versions when ready).
- **API review checklist items (concrete)**
  - Avoid industry jargon: `card.number`, not `card.pan`.
  - Group related fields in nested objects rather than flattening everything top-level (clarity and future extension).
  - **Prefer enums over booleans**: a `canceled: true/false` flag could not have absorbed the later "inactive" card state; a `status` enum can.
  - A request that changes state returns the changed object, so the caller can confirm the effect.
  - Polymorphic responses: a `type` field to disambiguate plus a nested object named for that type holding type-specific fields.
  - State-changing side effects as explicit **verbs** (e.g. `/capture` a payment, `/mark_uncollectible` an invoice), with related timestamps named after the verb (e.g. `captured_at`-style).
  - Try several designs with beta users before committing.
  - Exceptions are allowed but discussed; when in doubt, choose developer experience over ease of implementation.
  - Naming is the hardest part: "Issuer Fraud Record" confused beta users (the only search results were Stripe's own docs), renamed "Early Fraud Warning".
- **Dogfooding**: build with your own APIs; internal hackathons pre-launch; **developer-experience friction logs** (record every command and your reaction, e.g. confusing docs, too many steps) to catch sharp edges bug reports miss; staff run side businesses on Stripe.
- **Design your organisation**: Conway's law and its inverse: arrange teams to produce the architecture you want. Stripe's product map *is* its org chart: payments infrastructure and foundation groups underneath, product groups on top.
- **Decisions & trade-offs**: more review and beta time slows initial delivery (Stripe's 3 redesigns felt like an eternity) but avoids permanent API mistakes; versioning gives users control but adds maintenance; gates enable learning but must be removed promptly.
- **Rules of thumb**: build for today's users while remembering every feature is supported for years; APIs are building blocks, enable builders' creativity; name for a global, non-expert audience; enums, nested objects, verbs for side effects, echo state, idempotency, backward compatibility.
- **Relevance to Sam**
  - Trameter's booking API (and any partner-facing Drive Button API) should follow these: `booking.status` enum (pending, confirmed, cancelled, failed, refunded...) not booleans; explicit verb endpoints (`/bookings/{id}/cancel`, `/confirm`); return updated objects; `type` + nested object for polymorphic products (tour, hotel, transfer from Viator/RateHawk); idempotency keys on create-booking and payment.
  - Normalise supplier jargon into plain traveller words; keep a stable public model even when suppliers change theirs (versioned API, adapters underneath).
  - Write the press release and FAQ before building new Trameter or Tereka features; keep friction logs while using your own products.
  - Tereka: money planning must be predictable; design state-changing operations as verbs with timestamps and audit trail.

## Arpit Bhayani — Build a robust Payments service using Idempotency Keys (https://www.youtube.com/watch?v=m6DtqSb1BDM)
**An operation is idempotent if running it N times has the same effect as running it once; for payments you get this by generating one ID up front that threads through client, service and gateway, and checking its status before acting on a retry.**

- **Mental models / first principles**
  - Definition: repeated execution yields the same outcome as a single execution (an Instagram like stays +1 however many taps).
  - Duplicates come from **retries**: user double-clicks, client auto-retry, service crash-and-recover retry, and the nasty case where the work *succeeded* but the response was lost (network partition or caller crash). From the caller's side "no response" is indistinguishable from "failed".
  - Where it matters most: money transfers (A pays B 20,000 twice), placing orders twice, duplicate tweets/messages.
- **Mechanisms**
  - Failure walk-through: payment service -> gateway; gateway debits A and credits B; response lost; payment service (or the app) retries; gateway processes again -> 40,000 moved.
  - **Option 1: don't auto-retry.** Idempotency adds checks on client and server; if the product allows, surface the error and let the user explicitly start again. Arpit argues many APIs don't need idempotency.
  - **Option 2: check-then-update with a shared ID.** Before the transfer, the payment service asks the gateway to create a **payment ID** (e.g. `p1729`); store it in the client, the payment service DB and the gateway. Every attempt says "transfer 20,000 A->B for p1729". On retry, the gateway looks up p1729, sees it already processed, and returns "already completed" instead of moving money again. This is how Stripe, PayPal and Razorpay work: the first call returns an ID used for every later step.
- **Decisions & trade-offs**
  - Skipping idempotency is simpler but pushes recovery onto users and is only safe if nothing retries automatically anywhere (clients, SDKs, proxies, queues).
  - The ID approach costs an extra round trip (create intent) and persistent state in three places, but makes every layer safely retryable.
- **Rules of thumb**
  - Create the ID *before* the side effect and reuse it on every retry; never mint a new ID for a retry.
  - Keep the ID end to end (client -> your service -> provider) and store it with the record.
  - Decide per endpoint whether retries happen; if they do, the endpoint must be idempotent.
- **Gaps and corrections** (note: the talk is a simplified introduction; production systems need more)
  - Plain "check status, then act" has a race: two concurrent retries can both see "not processed". Enforce with an atomic operation: a **unique constraint** on the idempotency key or a conditional insert/lock, inside the same transaction as the state change.
  - Store the **original response** against the key and replay it, and track an in-progress state so a concurrent duplicate gets "still processing" (e.g. 409) rather than a second execution.
  - Reject the same key reused with a different payload (Stripe returns an error), and expire keys after a window (Stripe keeps them ~24 hours).
  - "Don't retry, show an error" still duplicates if the user clicks pay again after a lost-response success; you need the intent ID or a server-side reconciliation check before asking them to retry.
  - Combine with a reconciliation job that queries the provider for unknown-outcome payments rather than blindly retrying.
- **Relevance to Sam**
  - Trameter booking: create a booking intent ID before calling Viator/RateHawk, pass the supplier's own idempotency/partner reference if supported, and on timeout *query the supplier for that reference* before re-booking. A lost response must never become two bookings or two card charges.
  - Card payments (e.g. Paystack/Flutterwave/Stripe): always send an idempotency key / unique transaction reference; verify via webhook or status query.
  - Tereka: recording income/expense or moving money between "cups" should be idempotent (client-generated UUID per action), so flaky Nigerian mobile networks and double taps never double-count money.

## Kevin Fang — How One Line of Code Almost Blew Up the Internet (Cloudflare "Cloudbleed", Feb 2017) (https://www.youtube.com/watch?v=GEbn3nHyKnA)
**A buffer-end check using `==` instead of `>=` in an old HTML parser, made reachable by a harmless-looking change in a parser migration, caused Cloudflare's edge to leak private memory (cookies, keys, HTTP requests) into web pages; feature kill switches limited the damage.**

- **Mental models / first principles**
  - A CDN's edge servers cache and *transform* content close to users; any transformation code at the edge runs on every customer's traffic, so a bug there is multi-tenant: one customer's page can expose another customer's data.
  - Bugs are usually a conjunction: latent bug in old code + changed implicit behaviour in a migration + rare input. Each alone was harmless.
  - **Hyrum's-law style backward compatibility**: any long-standing behaviour, even a pointless one (an empty trailing buffer), becomes something other code depends on.
- **Mechanisms**
  - Timeline (Friday 17 Feb 2017, Pacific): ~16:11 a Google Project Zero researcher (Tavis Ormandy) found leaked memory in pages served through Cloudflare; contact made ~16:32. Cloudflare's own monitoring had not noticed. Leaked data was also sitting in search-engine caches.
  - Dashboards correlated the leaks with **email obfuscation**, which had recently been partly moved to a new parser (cf-html). Every feature had a **global kill** flag; email obfuscation was disabled worldwide by ~17:22 (about an hour in). Leaks continued.
  - ~20:24: two more culprits: **Automatic HTTPS Rewrites** (killed by flag) and **Server-Side Excludes**, an old feature that predated kill flags. Choice: build a kill switch (known effort) or hunt for root cause (unknown). They built the switch; deployed worldwide ~23:22 (~7 hours in). London team took over overnight.
  - Common factor: all three features parse and rewrite HTML at the edge and involved the new cf-html parser alongside the old **Ragel**-generated state-machine parser.
  - Root cause: Ragel parser consumes a sequence of buffers with pointer `p` and end `pe`. When an attribute was unfinished at the very end of the *last* buffer, the error action stepped the pointer forward and the end-of-buffer check used equality (`p == pe`), so `p` jumped past `pe` and kept reading heap memory into the output. The old pipeline always appended an empty dummy final buffer, so the unfinished tag was never in the true last buffer; cf-html stopped adding that buffer, exposing the bug only when features using both parsers were enabled together.
  - Follow-up: pointer-overrun checks rolled out two days later, features re-enabled three days later, worked with search engines to purge cached pages.
  - Scale: ~0.6% of Cloudflare sites ended with an unfinished tag; the bug fired more than 18 million times; one triggering feature had been live since Nov 2016. Cloudflare reported no evidence of exploitation. Kevin's take: they got lucky.
- **Decisions & trade-offs**
  - Kill switch first, root cause later: stopping the bleeding beats understanding it when data is leaking.
  - Incremental parser migration (running old and new side by side) reduces big-bang risk but creates new combinations of old and new behaviour that need explicit compatibility tests.
- **Rules of thumb**
  - Every feature ships behind a flag with a **global kill**; retrofit old features too. Practise using them.
  - Bounds checks use `>=`/`<`, never `==`, on pointers or indices that can skip.
  - Fuzz parsers and generated code; build test suites of malformed inputs (truncated tags, unfinished attributes); use static analysis and memory-safe languages for untrusted input handling (note: Cloudflare later moved much edge HTML rewriting to Rust-based lol-html).
  - When migrating, enumerate implicit behaviours of the old path (padding buffers, ordering, defaults) and test with old+new combinations.
  - Don't rely only on internal monitoring; make it easy for external researchers to reach you (security.txt, bug bounty).
  - After a data leak, clean up downstream copies (search caches, logs, CDNs), not only the source.
- **Failure modes**: memory-unsafe parser at the edge; equality end-check; changed implicit contract in migration; legacy feature without a kill switch; detection by a third party, not by the company.
- **Relevance to Sam**
  - The Drive Button pipeline *rewrites HTML of other people's articles* to inject booking buttons: this is the same class of risk. Use a robust, memory-safe HTML parser, fuzz it with truncated/malformed HTML, never mix data across tenants/requests, and put each injection feature behind a per-feature and per-publisher kill switch.
  - When migrating location or supplier pipelines, diff outputs of old vs new paths on real samples before switching; list the old system's quirks.
  - Tereka and Trameter both hold personal and financial data: a public security contact and fast "turn it off globally" controls are cheap insurance.

## Kevin Fang — How Slack Slowly Destroyed Itself Over 8 Hours (May 12, 2020 outage) (https://www.youtube.com/watch?v=OYrYgiktraE)
**A short morning incident pushed autoscaling past a hard limit of N load-balancer slots; a sync script that failed on "add" before it reached "remove" left HAProxy pointing at dead IPs, and eight hours later, as the fleet scaled in, all traffic piled onto a few old hosts and Slack went fully down.**

- **Mental models / first principles**
  - Latent limits: a "safe, we'll never hit it" constant becomes the failure trigger once some other event (here aggressive autoscaling) crosses it for the first time.
  - Partial failure in a reconcile loop is worse than total failure: a sync job that aborts halfway keeps the system silently drifting from reality.
  - Slow-burn incidents: the damage stayed hidden while retries papered over dead targets, then became visible only when conditions changed (evening scale-in).
  - Monitoring you have never seen fire is untested monitoring.
- **Mechanisms / timeline**
  - 08:30: a config change triggered a performance bug in the web app tier; DB and web load spiked, errors for ~3 minutes, rolled back quickly.
  - Because of the work-from-home surge Slack had made autoscaling more aggressive; the spike grew the web fleet by ~75-80% to an all-time high. Leaving it over-provisioned seemed safer than manual scale-down.
  - Architecture: Consul tracks healthy web instances -> consul-template emits the IP list -> a "server-state-management" task calls the **HAProxy runtime API** to fill a fixed number **N of server slots**. (Alternatives considered: Consul DNS, with TTL lag and very large DNS responses; rewriting config and graceful reload, with many lingering HAProxy processes under frequent changes; runtime API chosen, less flexible, more bug-prone.)
  - Fleet exceeded N, so every slot was full and some instances had no slot.
  - The sync logic: first add new instances (in Consul, not in HAProxy), then remove gone instances (in HAProxy, not in Consul). Adding failed when no slot was free, the script exited, and removal never ran. Each run failed the same way.
  - Through the day instances were replaced (scale-in, deploys, hardware), so slots increasingly pointed at non-existent IPs. Retries hid it while traffic was high.
  - ~16:45: as traffic dropped and the fleet scaled in, most slots were dead; only the few hosts up since morning received traffic, overloaded, and returned 503s; total outage.
  - Response: Sev-1, CEO paged, incident run on Zoom (Slack itself was down). On-call scaled out the web tier, which did nothing; noticing a few hot hosts and idle new hosts pointed to the load balancer. Fix: **rolling restart of HAProxy** to refill slots with real IPs.
  - Why alerts didn't catch it: the alerting for this case was broken because the system had "always worked" (never failure-tested) and it was scheduled for replacement, so nobody invested in it.
  - Long term: HAProxy ingress replaced with **Envoy**.
- **Decisions & trade-offs**
  - Over-provisioning was reasonable on its own; risk came from the interaction with an unknown hard cap.
  - Integration choice (DNS vs reload vs runtime API) was made under deadline with no clear decision owner (Kevin's dramatised design review), which is how fragile glue code gets shipped.
- **Rules of thumb**
  - Know and alert on every hard capacity limit (slots, connection pools, file descriptors, quotas) well before you reach it, and make autoscaling max values respect them.
  - Reconcile loops: compute desired vs actual state, **remove stale entries first or continue on per-item errors**, make the loop idempotent, and alert when it fails repeatedly or when drift exceeds a threshold.
  - Watch load *distribution*, not just averages: a few hot hosts and many idle ones means routing, not capacity, is broken. Scaling out won't help a routing bug.
  - Failure-test your alerts; systems "about to be replaced" still need working monitoring.
  - Keep an out-of-band incident channel that doesn't depend on your own product.
  - Load-test at fleet sizes beyond normal peaks to surface limits like N.
- **Failure modes**: config-induced perf bug, aggressive autoscaling, fixed slot cap, add-before-remove abort, silent drift masked by retries, broken unmonitored alerts.
- **Relevance to Sam**
  - Trameter syncs supplier catalogues and the location dataset into its own stores; those sync jobs are reconcile loops. Process removals and per-item failures independently, never abort the whole run on one bad item, and alert on drift (e.g. % of listings not refreshed in 24h, bookable products that suppliers have withdrawn).
  - Track hard limits on supplier APIs (rate limits, connection pools, quotas) and on your DB; set autoscaling/concurrency caps under them.
  - Have a status/incident channel independent of your own app (e.g. WhatsApp group + status page) for Trameter and Tereka.
