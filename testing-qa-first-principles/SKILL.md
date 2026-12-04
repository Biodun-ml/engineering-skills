---
name: testing-qa-first-principles
description: Testing and QA playbook from 17 videos (Hughes, Hatfield-Dodds, Wayne, Hashimoto, Beck, PactFlow, Horsdal, Aronson, k6). Use when writing, planning or reviewing tests, booking/payment flows, supplier adapters, pipelines, LLM output or load tests, even if "testing" isn't said.
---

# Testing and QA from first principles

This skill turns 17 videos into judgment for deciding *what* to test and *how*, so products
(and the paths that move money) ship fast without breaking. `references/` (when present) holds
detailed notes for every video, each credited to its teacher.

Use it whenever code is about to change or ship: a feature, supplier integration, booking or
payment flow, money calculation, data transform, LLM output, traffic spike, or "verified manually".

**How to use it**
1. For any new feature, run the test-plan procedure (section 1).
2. Pick the techniques from section 2 and run the checklists in section 3 against the design,
   tests or PR.
3. For Trameter supplier adapters, booking, Tereka money logic and data pipelines, start from
   the recipes in section 4.
4. For depth, use `references/` (`INDEX.md` gives line numbers; or `grep -n -i "keyword"
   references/*.md`). If missing, clone the private repo `Biodun-ml/engineering-skills`. Each
   section's "Relevance to Sam" note covers Trameter (Viator/RateHawk/Coras adapters, booking,
   the Drive Button), Tereka (money planner) and Riselist. Lines marked "(note: …)" and the
   Sam notes are helper additions, not the speaker's words.
5. Explain the *why*, and credit the teacher when you use a specific pattern.
6. Tool names and commands date quickly (k6 subcommands, Python contract and mutation
   libraries). Check current docs before pasting commands.

---

## 1. Test plan for a new feature

1. **Set the bar by risk, not coverage.** The goal is enough confidence to deploy at sensible
   maintenance cost; "enough" follows likelihood x consequence of failure. Money, bookings and
   anything users can't undo get the strongest tests; a cosmetic change can ship on a manual
   look. *(Horsdal; Beck — Automated)*
2. **Write the properties before the code.** List what "correct" means and label each one
   **safety** ("never charge twice", "balance never negative") or **liveness** ("every paid
   booking is eventually confirmed or refunded"). Write the assumptions each needs next to it
   (one worker? network eventually succeeds?). *(Wayne — Bugs in Systems That Don't Exist)*
3. **If it is concurrent, retried or distributed, model the design first.** Abstract data to
   counters, collapse every failure into "succeed or retry", then ask at every step: what if
   it fails, runs twice, runs concurrently, fails forever? Use TLA+/PlusCal (or FizzBee/P) when
   the cost of a design bug is high. A broken design cannot be saved by a careful
   implementation, and the model costs hours versus months. *(Wayne)* (note: Hypothesis state
   machines run rules sequentially; to explore two workers, make each worker's step a separate
   rule so Hypothesis picks the interleaving. It does not run real threads for you.)
4. **Shape the code for testability.** Restructure into **read -> pure process -> write**;
   pass time, timezone, seeds and locale in as parameters; keep the untested shell thin and
   stable. If a test is expensive to write, treat it as design feedback and add a seam.
   *(Hashimoto; Beck — Deterministic, Automated; Hatfield-Dodds)*
5. **Choose the test portfolio per layer:** pure core -> property tests plus a few pinned
   examples *(Hughes; Hatfield-Dodds)*; boundaries -> contracts and class invariants *(Wayne)*;
   the service or adapter -> service tests with real DB/HTTP/queue and tiny fake neighbours,
   every important positive and negative scenario *(Horsdal)*; arrows between services ->
   contract tests *(PactFlow)*; whole system -> a few happy-path E2E checks only; capacity ->
   smoke-load in CI, stress/spike/soak on a schedule *(Chapsas; Grafana k6)*.
6. **Work outside-in.** Start with a failing service-level test in business words; drop to unit
   tests when setting up a case at that level starts to hurt. *(Horsdal, after GOOS)*
7. **Test the tests.** Assert generators produce only valid data, check what was actually
   generated, and run mutation testing on the changed code: no unexplained surviving mutants in
   new code (equivalent mutants get an ignore comment). *(Hughes — How to Specify It!; Aronson)*
8. **Tier for speed:** pure logic under ~1 s; DB/network/browser separate. *(Beck)* (note: live
   supplier sandboxes and live LLM calls belong in scheduled jobs, not the PR gate.)
9. **Gate release on compatibility and thresholds,** not on a shared staging environment: the
   contract matrix says which versions work together; load thresholds give a pass/fail verdict.
   *(PactFlow Part 2; Chapsas)*

---

## 2. Principles that recur across the teachers

### Generate, don't hand-pick
- **Hand-written examples can't keep up:** tests needed grow linear, quadratic, cubic with
  feature interactions, plus races. Generate inputs and call sequences; keep examples to pin
  known points. *(Hughes — Don't Write Tests; Wayne — Beyond Unit Tests)*
- **Shrinking is what makes random testing usable.** Noise provokes bugs; the shrunk minimal
  case explains them. An Erlang database race cost 6+ weeks of on-site guessing; once shrunk
  to 5–6 calls it was fixed the next day. *(Hughes)*
- **Generate long, shrink short.** Failure probability per executed command peaked at roughly
  20–40-step sequences (average generated ~15, minimal bug 5), because a short bug pattern
  embeds in a long sequence in exponentially many ways. *(Hughes)*
- **Model-based testing scales to real multi-supplier systems.** AUTOSAR: 3,000 spec pages
  became ~20,000 lines of model (~6 lines/page), tested ~1M lines of C from 6 suppliers, found
  200+ problems (over 100 in the standard itself), and was ~9x shorter than the hand-written
  tests it replaced. *(Hughes)*

### What to assert without re-implementing the code
- **Avoid the oracle trap:** recomputing the result repeats your misconception at double cost.
  *(Hughes — How to Specify It!)*
- **Rank the property families by power.** With 8 planted bugs: invariants alone caught 3/8
  (~38%); postconditions ~80% of reachable bugs, metamorphic ~90%, model-based 100%.
  Model-based was also fastest (~8 tests to failure vs ~50 for a postcondition on one bug,
  about 5x), because it compares the whole state rather than one sampled key. Default to
  model-based when a simple, obviously different model exists; fall back to metamorphic when
  the model would end up resembling the code; always add cheap invariants. *(Hughes)*
- **Force the case instead of detecting it:** if a postcondition needs "is the key present?",
  write one property that inserts the key first and one that deletes it first. *(Hughes)*
- **Starter kit, in order:** (1) just call it with any valid input; (2) round-trip
  (serialise/parse, set/get); (3) invariants and algebraic laws; (4) oracle against an old,
  single-threaded or brute-force version; (5) reverse oracle (generate the answer, derive the
  question); (6) metamorphic (adding a filter never increases results; page size never changes
  the result set, a real Spotify bug). *(Hatfield-Dodds)*
- **A weak property can be worse than one example.** `reverse(reverse xs) == xs` passes for
  `reverse = id`; the example `reverse [1,2,3] == [3,2,1]` catches it. Keep both. *(Hughes)*

### Contracts localise; strong tests assure
- **Contracts plus one top-level property test = an integration test that names the culprit.**
  A precondition failure blames the caller; a postcondition failure blames the callee.
  Expensive brute-force checkers are fine as postconditions in test builds. *(Wayne)*
- **Weak properties tell you why; strong ones tell you whether.** Many fine-grained checks
  localise failures (for you or an AI agent); a few E2E checks assure. *(Wayne — Bugs)*
- **Specific tests name the cause.** Test each layer at its own seam; when many fail, read
  from the leaves of the call stack up. Specific pulls toward small tests, predictive toward
  broad ones; you need a portfolio of both. *(Beck — Specific)*
- **Assert generously in production code** so a wrong mental model fails where it happens, not
  as silent corruption months later. (note: Python strips `assert` under `-O`; never use it for
  input validation or security.) *(Hatfield-Dodds)*

### Correctness of side effects
- **Separate safety from liveness.** Check-then-mark-then-do loses the work if "do" fails
  (liveness bug); check-do-mark duplicates under retries or concurrency (safety bug). An
  atomic check-and-mark in a transaction fixes safety for any number of workers, but liveness
  still needs "do eventually succeeds", because the side effect can't live in the
  transaction. *(Wayne — Bugs)*
- **Stronger properties need stricter assumptions;** when they loosen, re-check what
  survives. At each choice point ask "what's the worst?" *(Wayne)*

### Testability and trust
- **Isolating side effects is the biggest force multiplier.** Hoist all reads to the top,
  make the core pure, write at the end; most bugs live in the pure part. Feed realistic inputs:
  garbage in, garbage out. *(Hashimoto)*
- **Snapshot rich output and invest in the diff.** Golden files with image diffs or coloured
  graph diffs point to the shared helper at fault; bare "edge missing" assertions waste hours.
  Snapshots need a review workflow or they get rubber-stamped. *(Hashimoto)*
- **Determinism: inject the outside world.** Clock, timezone, seeds, locale and external
  services cause flakes; a flaky test retried to green teaches everyone to ignore red.
  *(Beck — Deterministic)*
- **Isolation: leave no trace.** Pass alone, together, in any order; clean up after, not
  only before. *(Beck — Isolated)*
- **Speed is about human flow.** Under ~1 s you run tests constantly; at ~10 s your mind
  wanders. Optimise time-to-first-failure (failed/changed first, cut startup). *(Beck — Fast)*
- **Automate by default.** Manual regression has an n-squared problem and worsens under
  deadline stress. *(Beck — Automated)* (note: exploratory testing still has value.)

### Services, suppliers and integration
- **Shared-environment E2E suites don't scale:** slow, flaky from drift, hard to diagnose,
  lock-step releases. *(PactFlow 1)*
- **Make one service or adapter the main testable unit.** Real DB, HTTP and queue; tiny
  in-process fakes that record what they receive; positive and negative scenarios in business
  language. Test units of behaviour, not classes; mock sparingly. *(Horsdal)*
- **Test the arrows.** Consumer-driven contracts: the consumer records only what it reads, the
  provider replays and verifies every consumer's contract, and a broker answers "which versions
  are compatible?". OpenAPI/proto schemas cover shape, not behaviour ("when I send X I get Y").
  Fakes drift unless something checks them against the real thing. *(PactFlow Part 2; Horsdal)*
- **Spend test effort on the core domain;** bought generic parts (auth, email, payments) get
  integration tests only. *(Horsdal)*

### Measuring test strength
- **Coverage proves code ran, not that it was checked.** Every small semantic mutation should
  fail at least one test. A survivor means lax tests, meaningless code, or an equivalent
  mutant; ask "so what does that mean?" until you hit a gap or a redundancy. ~200x a normal
  run (10 s -> ~2,000 s): incremental per PR, full overnight. *(Aronson)*
- **Choose non-degenerate inputs.** `power(2,2)==4` lets `+`, `*` and swapped `**` survive;
  `power(2,3)==8` kills them all. Test chunked loops at chunk size and size + 1. *(Aronson)*
- **Measure what the generator produced.** Random keys collide ~5% of the time, so "same key"
  branches are rarely hit. *(Hughes; Hatfield-Dodds `event()`, `--hypothesis-show-statistics`)*

### Performance
- **Load testing is five questions:** smoke (works at all?), load (typical traffic), stress
  (breaking point, recovery), spike (sudden surge), soak (hours, leaks). Ramp, hold, ramp down:
  holds show stability, ramp-downs show recovery. *(Chapsas; Grafana k6)*
- **Every performance test needs a verdict.** Thresholds such as `p(99)<150` ms plus an
  error-rate limit; percentiles over averages; config in code. *(Chapsas; Grafana k6)*
- **Observability's partner is pre-production testing.** Monitoring alone makes users the load
  test; send results to the production dashboards. *(Grafana k6)*
- **Shapes:** stress 0->100->...->400 VUs with holds, ~10 min ramp down; spike to ~1,400 VUs in
  ~10 s, graded excellent/good/poor (errors, recovers)/bad (no recovery); soak at ~75–80% of the
  stress breaking point for 4–12 h (leaks, connection exhaustion, full disks). *(Chapsas)*

---

## 3. Checklists

**Test plan review**
- [ ] Requirements labelled safety or liveness, assumptions written; side-effect steps
      checked for fail / twice / concurrent / fails forever.
- [ ] Pure core separated from I/O; `now`, timezone, seed, locale injected.
- [ ] Model-based or metamorphic properties on the core; contracts at boundaries.
- [ ] Service tests cover negative paths (neighbour down, timeout, not found, duplicate).
- [ ] Contract or drift check per integration; few E2E tests; no unexplained mutants survive.

**Property-based tests (Hypothesis)**
- [ ] First property: every generated value is valid; shrinks stay valid. If it fails, ignore
      all other failures (generators built on the code under test spread its bugs).
- [ ] Generators built with `.map`/`@composite` rather than heavy `.filter` (rejection wastes
      e.g. filtering for evens discards half); `min_size` and similar constraints match preconditions.
- [ ] Statistics checked (`event()`, `--hypothesis-show-statistics`); rare branches biased in.
- [ ] Equivalence defined by meaning (same `toList`), not representation.
- [ ] Failures reproducible: local example database replays them; CI prints the blob; every
      found bug pinned with `@example`. (note: when `CI` is set, Hypothesis auto-loads its `ci`
      profile: `derandomize=True`, `database=None`, `print_blob=True`, `deadline=None`. CI then
      re-runs the same inputs each time, so add a nightly randomized run with more examples.)
- [ ] After a fix: saved counterexample *and* a fresh random batch re-run (an `abs()` "fix"
      passed the saved case and failed new ones). *(Hughes)*
- [ ] Race bugs: Hughes re-ran each shrink candidate 1,000 times (Quviq). (note: Hypothesis has
      no such mode and reports non-reproducing failures as flaky; model interleavings as rules.)
- [ ] Default 100 examples; more for critical paths (nightly); very slow tests on demand.

**Test suite health**
- [ ] Inner tier under ~1 s; `pytest --ff`/`--lf` or testmon for fast first failure.
- [ ] Runs in random order (pytest-randomly) and in parallel (pytest-xdist) without change.
- [ ] Fixtures tear down what they create (`tmp_path`, rolled-back transactions, reset caches,
      `lru_cache`, singletons, token caches).
- [ ] No fixed sleeps for async results: poll with a timeout. *(Horsdal)*
- [ ] Fresh containerised infra per CI run; no shared broker whose consumers steal messages.
- [ ] Flakes quarantined with a ticket, never retried to green.
- [ ] UI tests use test IDs/roles/exact match, not substring text (a random name "Meredith"
      contained "edit"). *(Beck — Deterministic)*
- [ ] Time tests cover midnight, DST, month/quarter/year ends, leap years, local vs UTC.

**Load test**
- [ ] Baseline load test run first; its numbers set stress targets; stress sets soak level.
- [ ] Thresholds on p95/p99 latency and error rate in every script.
- [ ] Open-model executors (`constant-arrival-rate`) when the question is "N requests/second".
      (note: VUs with `sleep` are a closed model and suffer coordinated omission.)
- [ ] Generator off the system-under-test's machine; suppliers stubbed, never their sandboxes.

---

## 4. Recipes for Sam's systems

**Supplier adapters (Viator, RateHawk, Coras)**
- Split into fetch (thin HTTP) -> pure parse/normalise/price -> write. Test the pure core on
  *recorded real responses* and snapshot the normalised output. *(Hashimoto)*
- Round-trip every mapper (supplier JSON -> internal model -> supplier request); derive
  strategies from the models to find fields the schema accepts but the mapper mishandles.
  *(Hatfield-Dodds)* (note: Pydantic v2 dropped its Hypothesis plugin and `st.builds` may not
  honour `Field` constraints; generate from `model_json_schema()` via `hypothesis-jsonschema`.)
- Contracts at the boundary: pre — check-in < check-out, ISO currency, occupancy > 0; post —
  positive price in the requested currency, non-empty IDs, cancellation deadline before
  check-in. *(Wayne)*
- Metamorphic: adding a filter never increases results; page size never changes the result
  set; the same search against a frozen fake is identical. *(Hatfield-Dodds)*
- Model the supplier as a state machine (search -> hold/prebook -> book -> cancel -> status)
  and run random command sequences against a fake: no double confirmation, cancel-after-cancel
  idempotent, price and currency consistent. Expect the first failures to reveal where the
  supplier docs were misread, as in AUTOSAR. *(Hughes)*
- Service tests with an in-process stub that returns recorded responses and records requests;
  cover timeout, 5xx, sold out at book after availability said yes, price changed between
  search and book, duplicate request. *(Horsdal)*
- Suppliers won't verify your pact, so do the consumer half: record the fields the adapter
  reads, validate against their OpenAPI where published, and run a scheduled sandbox drift
  check that fails loudly on removed, renamed or re-typed fields. (note: this is PactFlow's
  "bi-directional" approach.) *(PactFlow Part 2; Horsdal)*
- Mutation-test price, markup, currency and deadline comparisons (`<` vs `<=`). *(Aronson)*

**Idempotent booking and payment**
- Treat "charge card / create supplier booking" as Wayne's thing doer. Mark-then-call loses
  bookings; call-then-mark double-books on retries or double clicks. Claim atomically (unique
  constraint or idempotency key in a DB transaction), pass an idempotency key to the supplier,
  and run a reconciliation job for liveness. *(Wayne)*
- Properties: safety `always confirmations_per_key <= 1`, never charged without a booking;
  liveness: every paid attempt eventually ends confirmed or refunded (assumes the supplier
  eventually answers).
- `RuleBasedStateMachine` (search/hold/book/pay/cancel) with each worker's steps as separate
  rules so interleavings are generated, plus duplicate-click and retry rules; `now` and
  property timezone injected. *(Hatfield-Dodds; Beck)* Back it with a real-Postgres test that
  fires N concurrent requests with one idempotency key and asserts one booking. (note)

**Tereka money logic**
- Keep it pure: transactions, rules, date in; plan out; side effects at edges. *(Hashimoto)*
- Model-based: a plain list of (cup, amount) in integer kobo checked after every operation.
  Invariants: money conserved (sum of cups == income), no negative balance unless allowed.
  *(Hughes; Wayne — class invariants)*
- Use integer minor units or `Decimal`; floats break even "min <= mean <= max".
  *(Hatfield-Dodds)* Watch negative modulo (C, Java, JS return negative remainders; Python
  does not). *(Hughes)*
- Test leaf maths (split, rounding, percentage) separately from full-plan generation.
  *(Beck — Specific)* Run mutation testing on the core with zero survivors and non-degenerate
  amounts (avoid only 0, 100, 50/50). *(Aronson)*
- Inject the date; cover 28/29/30/31-day months, leap years and month-end rollover; load-test
  payday spikes. *(Beck; Chapsas)*

**Data pipelines (GeoNames, OSM, GTFS, matching)**
- Each transform a pure function; test on dozens of rows in the fast tier, large-data checks
  scheduled. *(Beck — Fast; Hatfield-Dodds)*
- Metamorphic, since no oracle exists: shuffling rows doesn't change matches; adding an
  unrelated place doesn't change existing matches; case/diacritic variants map to one entity;
  dedupe twice == dedupe once. *(Hughes)*
- Counting invariants: rows_out <= rows_in for dedupe; every input ID in exactly one cluster;
  coordinates in range. *(Wayne — data abstraction)*
- Brute-force O(n^2) nearest search as the oracle for the spatial-index version on samples.
  *(Wayne)* Chunked loops tested at chunk size and chunk size + 1. *(Aronson)*
- Snapshot canonical fixture outputs with row-level diffs; automate data-quality checks (row
  counts, null rates, unique keys) instead of eyeballing CSVs. *(Hashimoto; Beck)*

**Drive Button (LLM pipeline and widget)**
- Per-stage tests plus one golden-article E2E check; snapshot buttons per article with
  highlighted HTML diffs. *(Beck; Hashimoto; PactFlow Part 1)*
- The LLM's JSON is a contract: schema-validate in tests and at runtime; every button must link
  to a place in the article; recorded responses in the deterministic tier. *(Wayne; Beck)*
- Metamorphic: rewording a paragraph, place names kept, keeps the same buttons. (note)
- A viral article is the classic spike: spike-test the button API with suppliers stubbed,
  checking caching and circuit breakers; inject slow/5xx suppliers (xk6-disruptor or a stub
  server) to check timeouts and fallbacks. *(Chapsas; Grafana k6)*
- Every bug from a weird real page becomes a named regression case. *(Hashimoto)*

---

## 5. Failure modes to hunt for in reviews

- "Can't be tested, verified manually" without naming the side effect that blocks it.
- Properties that re-implement the function, or only invariant properties.
- Generators that use the code under test, never validated, never measured.
- Retrying flakes to green; `today()`/`random()` called deep inside logic.
- Tests that pass alone and fail together; coverage % as the bar; degenerate inputs (2,2; 0,1).
- Heavy mocking and tests mirroring class structure, blocking refactors.
- Only end-to-end tests ("total is wrong" for every bug), or a 30–60 min shared-environment
  suite gating every release.
- Fakes or recorded fixtures never checked against the real supplier.
- Load tests with no thresholds, averages instead of percentiles, supplier sandboxes under load.
- Check-then-do or do-then-mark on a money side effect with no idempotency key.
- AI-written tests that pass without checking anything, and dead code the AI added: mutation
  testing exposes both. *(Aronson)*

---

## 6. Where the teachers disagree and how to resolve it

- **How many unit tests?** Horsdal makes service tests the main unit and accepts fewer unit
  tests; Beck and Wayne want many small tests for specificity and localisation. Resolve: cover
  business scenarios at service level, then add unit or property tests where logic is dense
  (pricing, money, matching) or where failures are hard to localise. Contracts give
  localisation without mirroring every class.
- **Random data vs determinism.** Beck shows random fixtures causing unreproducible flakes;
  Hughes and Hatfield-Dodds rely on randomness to find bugs. Resolve: use seeded property
  tests with shrinking and a replayed example database, never ad-hoc random fixtures.
- **Model the design or drive it outside-in?** Wayne models before building; Horsdal starts
  from a failing service test. Resolve: model first when the flow is concurrent, retried or
  money-moving; outside-in for ordinary features.
- **Pact or home-made contracts?** PactFlow's consumer-driven flow needs the provider to run
  verification; Horsdal records requests from his service tests' fakes and replays them.
  Resolve: Pact for internal boundaries (widget -> booking API, Tereka app -> backend, queue
  messages); recorded fixtures plus scheduled drift checks for external suppliers.
- **Contracts at runtime?** Wayne keeps expensive contracts to test builds; Hatfield-Dodds
  likes asserts that vanish in production. Resolve: brute-force checkers in tests only;
  validation of untrusted input (LLM output, supplier data) as explicit checks that always run.
- **Coverage.** Hatfield-Dodds uses it only to find never-run code; Aronson shows 100% with no
  assertions. Resolve: mutation score on changed code is the bar; line coverage only finds
  never-run code.
- **Load test cadence.** Chapsas puts a ~20-min load test in CI. (note: most teams run a short
  smoke-load per PR, the full load nightly, stress and soak on a schedule.)

---

## 7. Applying this to Sam's work

- First steps with the most leverage: pure cores in supplier adapters and Tereka's money engine;
  a two-worker (interleaved-rules) state machine for booking; a scheduled supplier drift check.
- Code is largely AI-written and changes fast: keep the inner tier under a second in watch mode
  and mutation-test changed core modules. *(Beck; Aronson)*
- Spend most testing on core domains: discovery, matching and booking (Trameter), money
  planning (Tereka), campaign and payout logic (Riselist). *(Horsdal)*
- Before a big creator launch, know the Drive Button and search capacity curve, with results on
  the same Grafana dashboards as production. *(Chapsas; Grafana k6)*

---

## Not covered by the sources, but know this

*Reviewer additions (late 2026), not from the videos. Verify versions before pasting commands.*

- **LLM features need evals, not just tests.** For the Drive Button, keep a labelled set of
  real articles (expected places, expected "no button" cases), score precision/recall per
  stage on every prompt or model change, and read failures by hand before writing metrics.
  An LLM-as-judge is only trusted after it agrees with human labels on a sample. Pin model
  versions; run live evals on a schedule, recorded responses in the PR tier.
- **Generate API tests from your own schema.** Schemathesis (Hypothesis under the hood) fuzzes
  every endpoint from the OpenAPI spec and finds 500s, schema violations and auth gaps cheaply.
  Run it against the booking API and any widget-facing endpoints.
- **Use the real database.** Testcontainers (Postgres, Redis, queues) per CI run; SQLite as a
  stand-in hides the locking and constraint behaviour idempotency depends on.
- **Record HTTP with care** (vcrpy/pytest-recording, respx): scrub keys and PII from cassettes.
- **Payments and webhooks.** Use the provider's test mode (Paystack, Flutterwave, Stripe) and
  test: signature verification, duplicate delivery, out-of-order events, a webhook arriving
  before the redirect, and a reconciliation job that fixes missed events.
- **Browser and widget E2E.** Playwright (role/test-id locators, auto-waiting, trace viewer)
  for the few happy paths; axe-core for accessibility; screenshot diffs for the embedded
  widget across host-page CSS. Test the widget inside a hostile host page (old jQuery, odd
  fonts, strict CSP).
- **Fault injection and simulation.** Toxiproxy (latency, resets, timeouts) between service and
  supplier stub; for distributed flows, deterministic simulation testing (FoundationDB style,
  Antithesis) finds rare interleavings that unit tests never reach.
- **Coverage-guided fuzzing** for parsers and importers: Atheris; HypoFuzz runs Hypothesis
  tests as a long-running fuzzer.
- **Data quality in pipelines:** pandera or Great Expectations schemas on DataFrames, dbt tests
  for SQL; fail the job on schema or null-rate drift rather than writing bad rows.
- **Mobile (Tereka):** test on low-end Android, slow or dropped 3G, app killed mid-save, and
  offline-then-sync conflicts; Maestro or Espresso for flows, Firebase Test Lab for devices.
  Nigeria is WAT with no DST, but test users and servers in other zones anyway.
- **Testing in production is the last layer.** Canary or feature-flagged rollout, synthetic
  checks that run a real search-to-prebook every few minutes, and alerts on booking success
  rate. Pre-production tests never see real supplier behaviour.
- **AI-written tests:** look for asserts that restate the code, mocks of the unit under test,
  `assert result is not None`, and snapshots accepted blindly. Mutation testing and "would
  this test fail if I broke X?" are the review questions.
- **Flakes:** track rate per test; quarantine with owner and deadline. Security testing lives
  in the api-payments-security skill.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Stripe — idempotency keys for retried payments (2017).** A network failure leaves the client
unsure whether a charge happened, and a blind retry can charge twice. Clients send an
`Idempotency-Key` header; the server stores the result for that key and replays it on retry,
with clients backing off exponentially plus jitter. **Lesson:** this is Wayne's atomic claim in
production; test it with duplicate and concurrent requests per key, for Trameter bookings and
Riselist payouts. Source: [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)

**AWS — TLA+ finds a design bug testing missed (2015).** Since 2011 AWS teams have modelled
DynamoDB, S3 and other systems in TLA+. The model checker found a DynamoDB data-loss bug whose
shortest trace was 35 steps, which had passed design reviews, code reviews and testing;
engineers learned TLA+ in two to three weeks. **Lesson:** model retried, concurrent money flows
before building (section 1 step 3). Source: [How Amazon Web Services Uses Formal Methods](https://cacm.acm.org/magazines/2015/4/184701-how-amazon-web-services-uses-formal-methods/fulltext)

**Dropbox — seeded randomized testing of the sync engine (2020).** Rewriting sync for hundreds
of millions of machines, Dropbox made every random test deterministic: a seed (plus commit
hash) replays any failure. CanopyCheck generates trees and minimises failures QuickCheck-style;
Trinity mocks filesystem, network and timers, reorders responses and injects crashes. Tens of
millions of runs a night. **Lesson:** design for determinism first (one control thread, mocked
clock), then randomize; the same shape fits a booking state machine. Source: [Testing sync at Dropbox](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine)

**Google — measuring flakiness (2016).** About 1.5% of test runs were flaky, almost 16% of
tests showed some flakiness, and about 84% of pass-to-fail transitions involved a flaky test.
Google reran failures and auto-quarantined very flaky tests with a filed bug, noting this can
hide real bugs. **Lesson:** measure flake rate and quarantine with an owner (Beck's
determinism); never let retries become the gate. Source: [Flaky Tests at Google and How We Mitigate Them](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)

**Shopify — Toxiproxy and the resiliency matrix (2015).** Before Black Friday 2014, Shopify
mapped every external service against every app section for "degraded" and "down", built
Toxiproxy to inject latency and outages in automated tests, and wrote failing tests first (e.g.
session store down) until fallbacks such as guest checkout made them pass. **Lesson:** build a
supplier-by-page matrix for Viator/RateHawk slow or down, and test each cell. Source: [Building and testing resilient Ruby on Rails applications](https://shopify.engineering/building-and-testing-resilient-ruby-on-rails-applications)

**CrowdStrike — the config file the tests never exercised (2024, failure).** On 19 July 2024 a
content update gave the Windows sensor 21 input fields where it supplied 20, causing an
out-of-bounds read and crashes worldwide. Every test instance used a wildcard in the 21st field,
so build validation, release and stress tests never hit the fault; there was no staged rollout.
**Lesson:** treat config, prompts and data as code; generate non-wildcard inputs and canary
every change, including Drive Button prompt updates. Source: [Channel File 291 Root Cause Analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf)

**Knight Capital — dead code plus a bad deploy (2012, failure).** A function left unused in an
order router since 2005 was triggered when new code was deployed incorrectly on 1 August 2012;
in 45 minutes Knight lost over $460 million and later paid a $12 million SEC penalty.
**Lesson:** delete dead code (mutation survivors reveal it, per Aronson) and verify what was
actually deployed on every server. Source: [SEC charges Knight Capital](https://www.sec.gov/newsroom/press-releases/2013-222)

**Paystack — routing around failing banks in production (undated post).** Paystack tracks
success rates per bank and gateway; its SWAN system checks each gateway every minute (example:
last 10 minutes, at least 30 transactions), disables it below threshold for about 20 minutes,
and pages on-call if it can't recover. **Lesson:** pre-production tests can't see Nigerian bank
downtime; Tereka and Trameter need per-provider success-rate checks live. Source: [How Paystack uses monitoring and observability to keep payments reliable](https://paystack.com/blog/engineering-design/how-paystack-uses-monitoring-and-observability-to-keep-payments-reliable)

---

## 8. Where to look in `references/`

| File | What it covers |
|---|---|
| `testing-a-hughes-hatfielddodds-wayne-hashimoto.md` | Hughes: Don't Write Tests (QuickCheck, shrinking, AUTOSAR, dets race) and How to Specify It! (five property families, evidence); Hatfield-Dodds: Hypothesis strategies, stateful testing, property tactics; Wayne: Beyond Unit Tests (contracts + properties) and How to Find Bugs in Systems That Don't Exist (safety/liveness, abstraction, assumptions); Hashimoto: testability, snapshots, GPU and VM testing |
| `testing-b-pactflow-chapsas-grafana-aronson-beck-horsdal.md` | PactFlow Parts 1–2 (E2E problems, Pact contract testing); Chapsas and Grafana k6 (smoke/load/stress/spike/soak, thresholds); Aronson (mutation testing); Beck Test Desiderata: Fast, Deterministic, Isolated, Specific, Automated; Horsdal (service tests, fakes, home-made contracts, outside-in) |
| `INDEX.md` | Line number of every video section in both files |
