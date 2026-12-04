# testing-b — cross-cutting principles

1. **Test for "confidence to deploy", at sensible maintenance cost.** The amount of testing follows the risk and consequence of failure, not a coverage target. (Horsdal, NDC 2022; Beck, Automated)
2. **Shared-environment end-to-end suites don't scale.** They are slow, flaky (data, version and config drift), hard to diagnose and force lock-step releases; costs grow non-linearly with services and teams. Keep only a few happy-path E2E checks. (PactFlow Part 1; Horsdal)
3. **Make one service or adapter your main testable unit.** Run it for real (real DB, HTTP, queue), fake its neighbours with tiny in-process stubs, and cover every important positive and negative business scenario at that level. (Horsdal)
4. **Test the arrows, not just the boxes.** Contract tests check that each side of an integration agrees: the consumer records what it needs, the provider replays and verifies it. Fakes drift unless something checks them against reality. OpenAPI/proto schemas cover shape, not behaviour. (PactFlow Part 2; Horsdal)
5. **Gate releases on compatibility knowledge, not a staging environment.** A broker or matrix of verified contracts tells you statically which versions work together, which enables independent deploys. (PactFlow Part 2)
6. **Coverage only proves code ran; mutation testing proves tests would catch a wrong change.** Every small semantic mutation should fail at least one test. Survivors mean lax tests, meaningless (dead or redundant) code, or an equivalent mutant. (Aronson, Devoxx)
7. **Choose non-degenerate test inputs.** With inputs like 2,2 or 0,1, wrong operations still give the right answer. Pick values where only the correct logic gives the expected result, and test sizes just above and at boundaries (chunk size + 1). (Aronson)
8. **Run mutation testing incrementally on changed code and fully on a schedule.** Policy: no surviving mutants in new code, no increase in old code. (Aronson)
9. **Speed is about human flow.** Under ~1 s you run tests constantly; at ~10 s you're already distracted. Optimise time-to-first-failure (run likely failures first, cut startup), not just throughput. (Beck, Fast)
10. **Determinism: inject the outside world.** Pass time, timezone, random seeds and locale in explicitly. A flaky test retried to green destroys trust in every red. (Beck, Deterministic)
11. **Isolation: leave no trace.** Tests must pass alone, together and in any order; use only local state, or restore shared state on teardown. "Clean before" is a safety net, not the rule. (Beck, Isolated)
12. **Specificity: a failure should name the cause.** Test each layer at its own seam; when many fail, read from the leaves of the call stack up. Balance this against predictive, broad tests. (Beck, Specific)
13. **Automate by default; the cost of automation is a design problem.** Manual regression has an n-squared retest problem and gets worse under stress. Narrow seams (little in, little out) make tests cheap. Skip automation only for low-risk cosmetic changes. (Beck, Automated)
14. **Test units of behaviour, not classes, and mock sparingly.** Mirroring production structure in tests and heavy mocking block refactoring. (Horsdal)
15. **Work outside-in.** Start with a failing service-level test and drop to unit tests when setting up a case at the high level becomes awkward. (Horsdal, after GOOS)
16. **Spend test effort where the business differentiates** (DDD core domain); buy or lightly test generic parts, and revisit as things commoditise. (Horsdal)
17. **Load testing is a family of questions.** Smoke (does it work), load (typical: CI benchmark with thresholds), stress (breaking point and recovery), spike (sudden surge, graded excellent/good/poor/bad), soak (hours at ~75-80% of capacity, for leaks). Ramp, hold, ramp down. (Chapsas; Grafana k6)
18. **Every performance test needs a verdict.** Use thresholds such as p99 < 150 ms and an error-rate limit, look at percentiles rather than averages, and keep test config in code. (Chapsas; Grafana k6)
19. **Observability needs a partner.** Monitoring finds incidents after users feel them, while pre-production load and fault-injection tests find them first. Send both to the same dashboards. (Grafana k6)
20. **Async assertions should poll with a timeout**, never sleep for a fixed time. Give each CI run fresh containerised infrastructure and avoid shared brokers, where competing consumers steal test messages. (Horsdal)

## PactFlow — [Introduction to contract testing - Part 1] The problem with end-to-end integrated tests (https://www.youtube.com/watch?v=U05q0zJsKsU)
**End-to-end integrated test suites give confidence but are slow, flaky, hard to debug and scale non-linearly with the number of services and teams.**

- Mental models / first principles
  - Integration testing exists to prove the moving parts of a distributed system work together. The default approach is "deploy everything into one prod-like environment and drive real requests through every layer" (UI, gateway, each microservice, back to the client).
  - The confidence is real, but you pay for it with time, fragility and coordination; those costs grow faster than the system does.
  - Key framing: the problem is less any single test and more the *release process* it forces: a shared environment, a separate test team, a go/no-go gate, and lock-step deploys.
- Mechanisms (why E2E suites hurt)
  - Slow: real requests go through real systems over the network and do real side effects (e.g. send real emails). Usually can't be parallelised because tests share state, so they run sequentially. Suites of 30 minutes to an hour or more are common.
  - Fragile/flaky, failing "for no apparent reason". Typical causes: wrong test data in the environment, wrong version of a service deployed, a test that doesn't match that set of service versions, wrong environment configuration.
  - Hard to diagnose: failure in service B shows up only at the edge; internal exceptions are (correctly) hidden by encapsulation, so you dig through log tools with correlation IDs, find which build was deployed, then read the code.
  - Test data and environment management are ongoing work for someone.
  - Coverage is hard to reason about; teams fall back on heuristics ("did we cover what we expect?").
  - Deployment coupling: if you only proved things work together, you must release them together. Big-bang (often night-time) releases, harder rollbacks as component count rises, teams queuing on each other (queues slow the whole flow, per agile/lean theory).
- Decisions & trade-offs
  - Typical pipeline: CI build and unit tests are fine; then a dedicated integration environment (often a separate team and access coordination), then an opaque go/no-go process, then deploy. The middle two stages are the bottleneck.
  - Add services/teams linearly and you see non-linear growth in environment count/complexity, build time, change risk and developer idle time.
- Rules of thumb
  - Treat a single shared integration environment as a scaling smell, not a goal.
  - If a test can fail due to data, version or config drift rather than a code defect, its signal is weak; count how often failures are "environment" vs real bugs.
  - Independent deployability requires a way to verify compatibility *without* deploying everything together (motivates contract testing, Part 2).
- Failure modes & gotchas
  - "Don't walk past the server while it's testing" style flakiness: tests whose outcome depends on environment state you don't control.
  - Long feedback loops mean failures are found far from the change that caused them, so debugging cost balloons.
  - Rollback complexity scales with the number of components released in a batch.
- Relevance to Sam
  - Trameter talks to Viator, RateHawk, Coras and other suppliers: an E2E suite hitting their sandboxes will be slow, rate-limited, and flaky because of *their* data and uptime. Keep a thin layer of real-sandbox smoke tests (a few happy-path bookings, run on a schedule) and push most verification into adapter-level tests with recorded/contract fixtures.
  - The Drive Button pipeline (blog article -> LLM -> product match -> button) has many stages; testing it only end-to-end makes failures hard to localise. Test each stage at its boundary with fixed inputs and keep one E2E "golden article" check.
  - Tereka and Riselist are smaller, but the same rule applies once they have a frontend plus a backend deployed separately: avoid lock-step releases by having a contract between them.
  - Track flake rate and "cause of failure" categories; if most red builds are environment/data issues, the suite is costing more than it saves.

## PactFlow — [Introduction to contract testing - Part 2] Contract testing and how Pact works (https://www.youtube.com/watch?v=IetyhDr48RI)
**Test each side of every integration point separately, and use a shared, versioned contract so the two sides' unit tests cannot drift apart.**

- Mental models / first principles
  - Spec-first API design (OpenAPI/Swagger, RAML) is a good communication tool but does not *prevent* breaking changes: v2 ships, some lagging consumer still relies on a v1 field, and it breaks.
  - Consumer-driven contracts invert the flow: each consumer states exactly what it uses; the provider must prove it still satisfies every consumer's contract before it can change. The provider can then change anything no consumer depends on.
  - Contract testing replaces "test the whole map at once" with "test each edge of the map, one side at a time".
- Mechanisms (Pact, HTTP)
  - Terms: consumer (calls/needs data), provider (serves it), contract (the sum of all request/response interactions between them, e.g. GET /orders/1234 -> expected response).
  - Step 1, consumer test: consumer code runs against a Pact *mock provider*. Each interaction declares the expected request and the canned response. The mock checks the consumer sends exactly the declared requests and can handle the response. Only if the consumer tests pass is the contract (pact file) written.
  - Step 2: publish the contract to a Pact Broker (PactFlow is the commercial broker) where it is versioned and shared.
  - Step 3, provider verification: Pact fetches all consumers' contracts for this provider from the broker, replays each request against the real provider (running locally, dependencies stubbed), and checks status code, headers and body shape match.
  - The two sides never talk to each other in a test; each runs like a unit test on a dev machine. Transitive providers are not stood up.
- Mechanisms (Pact, async messages: Kafka, Kinesis, SNS, ActiveMQ)
  - Consumer side: Pact plays the queue and invokes the consumer's message handler with the example message; the test passes if the handler processes it.
  - Provider (producer) side: Pact calls the function that *produces* the message and checks the produced message and metadata (topic, content type) match the contract. No real broker needed.
- Decisions & trade-offs
  - Benefits claimed: simpler (one integration at a time), no dedicated environments, fast reliable feedback, test time scales linearly, independent releases, and at release time you know statically which versions are compatible (the broker knows which provider versions verified which consumer contracts; this is what "can-i-deploy" style checks use).
  - Protocol-agnostic: anything over HTTP+JSON or messages with JSON/XML; used for React sites, native mobile apps, REST services, message queues, even embedded devices. Not microservice-specific.
  - Goal is to remove most E2E integrated tests and reduce or remove complex test environments.
  - (note: contract tests verify shape/compatibility, not business correctness or provider performance; consumer-driven contracts need the provider team to run verification, which you can't impose on an external supplier. For third-party APIs PactFlow promotes "bi-directional" contract testing against the provider's OpenAPI spec.)
- Rules of thumb
  - Write the consumer's expectations from what the code actually reads, not the full provider schema; minimal contracts mean fewer false breakages.
  - Contracts are only written when consumer tests pass, so the contract reflects verified behaviour.
  - Gate deployment on the broker's compatibility matrix rather than on a shared integration environment.
- Failure modes & gotchas
  - Relying on an OpenAPI spec alone: lagging consumers break silently on version bumps.
  - Spinning up real providers recursively (provider has a provider has a provider) is exactly what contract tests avoid.
- Relevance to Sam
  - Supplier adapters (Viator, RateHawk): you can't make Viator verify your pact, so do the consumer half: record the fields your adapter depends on as a contract/schema, validate it against the supplier's published OpenAPI where available, and run a scheduled "drift check" calling the sandbox and validating responses against that contract. Fail loudly on removed/renamed/re-typed fields.
  - Internal boundaries are where full consumer-driven contracts fit: Drive Button frontend widget -> Trameter booking API; Tereka web app -> its backend; any Kafka/queue events in data pipelines (e.g. location-update events) can use message pacts.
  - LLM features: treat the LLM's structured output (JSON for trip buttons) as a contract between the prompt and the downstream code; validate with a schema in tests and at runtime.

## Nick Chapsas — Getting started with API Load Testing (Stress, Spike, Load, Soak) (https://www.youtube.com/watch?v=r-Jte8Y8zag)
**Four load-test shapes answer four different questions; k6 lets you express each as a few lines of JS with ramping stages and pass/fail thresholds.**

- Mental models / first principles
  - "Load testing" is not one test. Each shape asks a different question: what's normal performance (load), where does it break and does it recover (stress), what happens on a sudden surge (spike), what degrades over hours (soak).
  - Run the baseline load test first; its numbers set the targets for the others.
- Mechanisms (k6)
  - A test is a JS file: `export let options = {...}` plus `export default function () {...}`. The default function is what each virtual user (VU) executes, in a loop, for the test duration. Put auth, headers, user-agent etc. inside it.
  - `vus` and `duration` give a flat load; with no `sleep`, each VU hammers the endpoint as fast as it can (useful only as a rough check). Adding `sleep(1)` makes each VU issue roughly one request per second, so 1 VU x 10 s gives about 10 requests.
  - `stages: [{duration, target}]` ramps VUs linearly between targets (0 -> 100 over 2 min means ~50 at 1 min, ~75 at 1.5 min).
  - Output metrics: data sent/received, blocked/connecting time, `http_req_duration` (the one to watch), iterations, averages and percentiles.
  - `thresholds`, e.g. `http_req_duration: ['p(99)<150']`, make the run pass/fail, which is what lets it gate CI.
  - Demo used `insecureSkipTLSVerify` for a local self-signed API (local only; never in real runs).
- The four shapes (example stage plans from the video)
  - Stress: find max capacity, the breaking point, and whether the system self-recovers. Ramp 0->100 (2 min), hold 5 min, ->200, hold, ->300, ->400 (around or beyond breaking point), then ramp down over ~10 min to watch recovery (circuit breakers, retry policies). About 38 min total.
  - Spike: sudden surge (post goes viral on Reddit, a big account shares it). Warm up to a low normal load, then jump to ~1,400 VUs in ~10 s, hold ~3 min, drop back to normal, then zero. Grade the outcome: excellent (no degradation), good (slower, no errors), poor (errors but recovers), bad (crashes, doesn't recover).
  - Load (performance): typical expected users. Ramp 5 min, hold ~10 min, ramp down; ~20 min so it can live in CI/CD and compare commit to commit (e.g. 1 ms -> 2 ms means "why did we get twice as slow?"). Use strict thresholds here: normal load should have no errors and no slow responses.
  - Soak: reliability over hours. Take ~75-80% of the capacity found by the stress test (e.g. 800 if it broke at 1,000), hold 4-12 hours. Finds memory leaks, unexpected restarts, DB connection exhaustion, logs filling disks.
- Decisions & trade-offs
  - k6 vs JMeter: both fine; k6 chosen for low barrier (code-as-test, free OSS, optional managed cloud). Managed version is optional.
  - Soak tests give results only at the end; schedule them, don't sit and watch.
  - (note: `sleep(1)` with VUs is a closed model; throughput then depends on latency. For "can we handle N requests/second" use k6's open-model executors such as `constant-arrival-rate` / `ramping-arrival-rate`, which avoid coordinated omission. Also, a 20-minute load test on every commit is expensive; most teams run a short smoke-load per PR and the full one nightly. Running the generator on the same machine as the API, as in the demo, skews results.)
- Rules of thumb
  - Always set thresholds (p95/p99 latency, error rate) so the test has a verdict.
  - Ramp, hold, ramp down: holds reveal stability, ramp-downs reveal recovery.
  - Derive soak level from stress results; derive stress targets from load baselines.
  - Percentiles over averages.
- Failure modes & gotchas
  - Unthrottled VUs measure "how fast can one client loop", not realistic user behaviour.
  - Systems that survive the spike but never recover without a manual restart: that is what the ramp-down phase is for.
  - Slow leaks (memory, connections, disk via logs) only appear in long runs.
- Relevance to Sam
  - Drive Button is the clearest spike case: a creator's article goes viral and thousands of readers hit the button/booking-availability endpoint in seconds. Spike-test the button API with supplier calls stubbed (never load-test Viator/RateHawk sandboxes; you'll get rate-limited or banned) and verify caching plus circuit breakers keep it up.
  - Stress-test the booking search path to find where supplier fan-out or DB pools saturate; soak-test data pipelines and any long-running worker for leaks (relevant for 6M-row GeoNames processing services).
  - Tereka: payday spikes (25th-30th of the month) are a natural spike/load scenario.
  - Put a short k6 smoke-load with p95/error thresholds in CI; run stress and soak on a schedule against a staging copy.

## Grafana — Grafana k6 for Beginners: Why observability needs testing (https://www.youtube.com/watch?v=1mtYVDA2_iQ)
**Observability tells you after the fact that you're slow or down; load/reliability testing is its partner that finds the same problems before users do.**

- Mental models / first principles
  - Monitoring and observability detect incidents (latency spikes, crashes) but don't prevent them. Pre-production performance testing is the preventive half of the same loop.
  - Users expect instant responses; slow pages drive them to competitors, so performance is a functional requirement.
  - Performance testing should be everyone's job, not a specialist's; tests-as-code (JS) lowers the barrier and makes tests reviewable and maintainable as a team.
- Mechanisms (k6)
  - Script = `import http from 'k6/http'`, `export default function` (run by each VU as often as config allows; with no config, once), `sleep(n)` to simulate think time.
  - Built-in metrics after `k6 run script.js`: request duration, failed requests, iteration duration, iteration count, VUs.
  - Config via CLI flags (`--vus 10 --iterations 40` -> 40 iterations shared among 10 VUs, 4 each) or in-script `export const options = {...}`; in-script is better for CI/CD (versioned with the test).
  - Ramping via `stages`: example average-load test 0->50 VUs over 5 min, then to 100 and hold for ~30 min, then ramp down to 0.
  - Outputs: terminal, CSV/JSON, InfluxDB, New Relic, Grafana. Grafana Cloud k6: `k6 cloud script.js` runs in the cloud; `k6 run --out cloud script.js` runs locally and streams results to the cloud for dashboards and run-over-run trends.
  - Extensible via xk6: e.g. xk6-disruptor for fault injection, xk6-dashboard for a web metrics dashboard. k6 also covers browser testing now.
  - (note: as of late 2026 `k6 cloud run` is the current subcommand form and k6 v1.x is released; the browser module is built in. Check current docs before copying commands.)
- Test-type taxonomy (adds smoke to Nick Chapsas's four)
  - Smoke: minimal load, does it work at all and are baseline numbers sane.
  - Load (average): typical load.
  - Stress: well above typical.
  - Spike: sudden surge.
  - Soak: typical-ish load over a long period, for reliability.
- Decisions & trade-offs
  - Local runs are free and fast for iteration; cloud runs give geographic distribution, more load capacity and history, at a cost.
  - Keep test config in code for reproducibility vs CLI flags for quick experiments.
- Rules of thumb
  - Start every service with a smoke test in CI, then grow to load/stress/spike/soak.
  - Send results to the same dashboards you use for production observability so test and prod numbers are comparable.
  - Model ramp-up and ramp-down, not a cliff of users at t=0 (unless you're testing a spike).
- Failure modes & gotchas
  - Relying on observability alone means your users are the load test.
  - A test with no thresholds just produces numbers nobody acts on (pair with Chapsas's thresholds advice).
- Relevance to Sam
  - Trameter already has (or should have) Grafana-style monitoring; wire k6 output into it so the Drive Button and search endpoints have a known capacity curve before a big creator launch.
  - Use xk6-disruptor-style fault injection (or simple stub servers) to simulate Viator/RateHawk being slow or returning 5xx, and check timeouts, retries and fallbacks in the booking flow.
  - For Tereka/Riselist, a smoke + short load test in CI is enough early on; add soak tests when there are background jobs (reminders, scheduled jobs).

## Dave Aronson (Devoxx) — Kill All Mutants! Intro to Mutation Testing (https://www.youtube.com/watch?v=AsVt_dzTmN4)
**Coverage only proves code ran; mutation testing proves your tests would notice if the code were subtly wrong, and exposes code that does nothing.**

- Mental models / first principles
  - Most testing checks "is the code correct". Mutation testing assumes the code passes its tests and asks two other questions: are the tests *strict* (would they catch a small wrong change?) and is the code *meaningful* (does every small semantic change actually alter behaviour?).
  - Coverage only says at least one test executed a line. Delete every assertion and coverage stays 100% while nothing is checked.
  - Core invariant: every mutation should make at least one test fail.
  - Theory: the *competent programmer hypothesis*: real bugs are usually one small slip (+ vs -, >= vs >, wrong constant). Mutation operators deliberately reproduce those slips, so a mutant is a "did you mean...?" alternative the tests must reject.
  - It's a fault-based technique, related to Chaos Monkey (inject faults, see if recovery works) and fuzzing (perturb inputs), but inverted: it perturbs *code copies*, in the test environment, deterministically from a fixed operator set, and "everything still passes" means there IS a problem.
- Mechanisms
  - Parse source into an AST; find function subtrees; map each function to the tests that exercise it (via annotations, naming conventions, call analysis, or a coverage run; tools that run the whole suite per mutant are very slow).
  - For each mutable node, for each operator that applies, create one mutant with exactly one change.
  - Run that function's tests against each mutant; first failure = mutant *killed*, stop early. All pass = mutant *survived*. No tests found = warn.
  - Operator catalogue: swap arithmetic/logical/bitwise operators (even across categories), swap operand order, change comparisons, add/remove negation, delete a statement, delete an if-condition (always execute), delete a loop condition (run exactly once), replace a body with return-constant/return-an-argument/raise/nothing, change literals (42 -> 0, 1, -1, min/max ints, floats), change types (number -> string/None).
  - Worked example 1: `power(x, y) = x ** y` tested only with `power(2, 2) == 4`. Survivors: `x + y`, `x * y`, `y ** x` (all give 4). `power(2,4)==16` kills + and *, but `4**2` is also 16 so swap survives; `power(2,3)==8` kills all (2+3=5, 2*3=6, 3**2=9). Lesson: pick inputs where only the correct operation yields the expected answer; avoid symmetric/degenerate values like 2,2 or 0,1.
  - Worked example 2: `send_message` loops over `send_bytes` until all bytes are sent (chunk max 10,000). A "loop runs once" mutant survives. Interpretation A: tests only use a 3-byte message, so add a test with size = max_chunk + 1. Interpretation B: even the "large" predefined message fits in one chunk, so the loop (and possibly the whole wrapper) is redundant; delete it.
- Decisions & trade-offs
  - Cost: rough math from the talk: ~10 lines/function x ~5 mutable spots x ~20 alternatives = ~1,000 mutants per function; if each mutant runs ~1/5 of the function's tests on average, that's ~200x a normal test run, so a 10 s suite becomes ~2,000 s (over half an hour). Modern tools prune equivalent/obviously-failing mutants (about 1/3 remain), but it's still heavy; cloud CI cost goes up.
  - Mitigations: scope by function/class/file/directory; incremental modes (only code changed since last run, last commit, or vs main).
  - Why one mutation per mutant: easier to interpret (single-responsibility), multiple changes can cancel out (more false alarms), and combinations explode.
  - Interpretation is the hard part: a survivor may mean lax tests, meaningless code, both, or an *equivalent mutant* (no behavioural difference at all; a false alarm that still costs time).
  - Exclude code you don't care to test (debug-trace strings etc.) via ignore comments, at some readability cost.
- Rules of thumb
  - Place it at the change-approval stage: e.g. no surviving mutants in new code, no increase in survivors in modified/old code; enforce in CI. Also run it locally alongside linters before asking for review.
  - Run full-codebase mutation runs over lunch, overnight or at weekends; run incremental on each change.
  - When a mutant survives, ask "so what does that mean?" repeatedly until you reach a test gap or a redundancy.
  - Kill mutants one or two at a time; no need for one heroic test.
  - Useful at any coverage level; at 0% coverage everything survives trivially, so get basic tests first.
  - Tools: PIT/Pitest for Java; (note: as of 2026, common choices are mutmut and cosmic-ray for Python, Stryker for JS/TS/C#/Scala, cargo-mutants for Rust, go-mutesting/gremlins for Go. History: Lipton proposed it in 1971; first tool from Budd's PhD at Yale ~1980.)
- Failure modes & gotchas
  - Mistaking high coverage for strong tests.
  - Test inputs that are algebraically degenerate (2+2 = 2*2 = 2**2) let wrong implementations pass.
  - Loop/chunking code tested only with small inputs never exercises the boundary.
  - Equivalent mutants waste time; budget for them.
- Relevance to Sam
  - Tereka money logic is the best target: budget splits, percentage allocations, rounding, date/period boundaries. Run mutmut on that core module and demand zero survivors; pick test amounts that don't collapse (avoid 0, 100, 50/50 splits only).
  - Supplier adapters: price/currency conversion, markup, cancellation-window comparisons (`<` vs `<=` on deadlines) are classic survivor spots. Mutation-test the mapping functions for Viator/RateHawk responses.
  - Data pipelines: chunked processing of 6M GeoNames rows is literally the `send_message` example; test with input size = chunk size + 1 and exactly chunk size, and mutation-test the chunk/merge logic.
  - AI-written code (much of Sam's code is built with AI): mutation testing is a cheap way to detect tests that the AI wrote to pass rather than to check, and dead code the AI added.

## Kent Beck (with Kelly Sutton) — Test Desiderata 5/12: Tests Should be Fast (https://www.youtube.com/watch?v=L0dZ7MmW6xc)
**Fast tests are not a luxury: test speed decides whether you stay in flow, and runners should optimise time-to-first-failure, not throughput.**

- Mental models / first principles
  - Test Desiderata frame: tests have a set of desirable properties (12 in Beck's list) and each one costs something; you decide which to pay for.
  - Speed is about human cognition, not entitlement. There are thresholds where behaviour changes: under ~1 s you run tests constantly (on every save, even between keystrokes); ~10 s and your mind wanders (groceries, bills); ~1 min; ~10 min; beyond that you stop caring and batch.
  - Computers should work for you; spending machine resources to protect developer attention is a good trade.
- Mechanisms / demo
  - Small hourly-wage-calculator suite: runs imperceptibly fast. Adding a 10 s sleep instantly breaks flow; the difference is qualitative, not just quantitative.
- Decisions & trade-offs
  - Beck is willing to pay "a fair amount" for faster feedback.
  - Current test runners favour throughput (farm out to thousands of machines, load everything, then blast through), so first feedback can still take 10-20 s of startup. He argues for optimising *latency to first failure*: if anything will fail, show it in the first second. Passing tests give probabilistic reassurance; the failing one is the valuable signal.
  - Implication for test frameworks, runners and IDE integration: prioritise likely-to-fail tests (recently changed code, recently failed tests) and minimise startup.
- Rules of thumb
  - Aim for the inner-loop suite to run in under one second; treat 10 s as already out of flow.
  - Measure startup overhead separately from per-test time; startup is often the real cost.
  - Order tests so recently failing / most relevant ones run first (e.g. pytest `--ff`/`--lf`, pytest-testmon, Jest `--onlyChanged`).
  - Keep slow tests (network, DB, browser) in a separate tier so the fast tier stays fast.
- Failure modes & gotchas
  - Accepting slowness as normal ("who am I to want fast tests") silently changes how often people run tests, so bugs are found later.
  - Massively parallel CI that still has long setup gives good throughput but bad latency.
- Relevance to Sam
  - Sam's Python pipelines and adapters should have a pure-logic test tier (mapping, pricing, matching rules) runnable in under a second with pytest, separated from tests that touch DuckDB/large files or supplier sandboxes.
  - For data work, test on tiny fixture frames (dozens of rows) rather than samples of the 6M-row GeoNames file; keep large-data checks as a separate scheduled job.
  - Use watch mode (pytest-watch / testmon) while building with AI so each AI-generated change gets instant feedback.

## Kent Beck (with Kelly Sutton) — Test Desiderata 6/12: Tests Should be Deterministic (https://www.youtube.com/watch?v=PwWyp-wpFiw)
**A test must give the same result every time for the same code; flakiness comes from inputs the test doesn't control (time, randomness, environment), and the fix is to pass those in explicitly.**

- Mental models / first principles
  - Determinism = same code, same verdict, every run. A sometimes-red test destroys trust: "two out of three green" becomes acceptable, and then real failures get retried away.
  - People tolerate flakes because the local fix (rerun) is cheap; the global cost (no one believes red) is large and invisible.
  - Root cause is always something entering from outside the test's control: clock, date, timezone, locale/location, random numbers, generated data, external services.
- Case study (Gusto)
  - A browser test clicked "the link containing text 'Edit'" on an admin dashboard. It failed once, nothing apparently changed. Cause: test data used randomly generated names; this run generated "Meredith", which contains "edit", so two matching links existed. The test was more behaviour-sensitive than intended (matching on substring text), and random fixtures exposed it intermittently.
  - Also mentioned: tests breaking when run at 4:59 pm on 30 September as UTC rolled into a new quarter (local vs UTC date boundary).
- Mechanisms / fix
  - Make non-deterministic inputs explicit parameters: pass the current time/date, the random seed or RNG, location, etc. into the code under test instead of calling `today()`/`random()` deep inside.
  - Cost: an extra parameter on otherwise clean signatures, and these inputs must become part of the domain model. Beck judges it worth paying.
- Decisions & trade-offs
  - All desiderata trade off; determinism usually wins because trust in the suite underpins everything else.
  - Random data can find bugs (it did find a fragile selector), but uncontrolled randomness gives unreproducible failures. (note: property-based testing tools such as Hypothesis keep the bug-finding power while staying reproducible, by seeding, shrinking and replaying failing examples. That's the right way to use randomness in tests.)
- Rules of thumb
  - Never retry a flaky test into green without opening a ticket; quarantine and fix.
  - Inject clocks (freezegun / time-machine, or a `now` parameter), seeds and locale. Run CI in a fixed timezone, and also test across date/quarter/DST boundaries deliberately.
  - Prefer precise selectors (test IDs, roles, exact match) over substring text in UI tests.
  - When a dev says "I changed nothing", look for something external that changed.
- Failure modes & gotchas
  - Random-name generators producing collisions with UI text.
  - End-of-day/month/quarter/year and timezone rollover bugs.
  - Order-dependent or shared-state tests (see the isolation episode).
- Relevance to Sam
  - Trameter is all about time: availability dates, cancellation deadlines, check-in in the property's local timezone vs UTC. Every booking/cancellation rule should take `now` and timezone as inputs; test around midnight, DST changes and month/year ends.
  - Tereka: monthly budget cycles, salary days, month-end rollovers; inject the date and test 28/29/30/31-day months and leap years.
  - LLM features: model outputs are non-deterministic; fix temperature/seed where possible, assert on structure/properties rather than exact text, and keep live-LLM evals separate from the deterministic unit suite (record responses as fixtures).
  - Supplier sandboxes return changing inventory; use recorded responses (VCR-style) in the deterministic tier.

## Kent Beck (with Kelly Sutton) — Test Desiderata 8/12: Tests Should Be Isolated (from each other) (https://www.youtube.com/watch?v=HApI2cspQus)
**Each test must pass alone, in a group, and in any order; achieve it by touching only local state or by restoring any shared state exactly as you found it.**

- Mental models / first principles
  - Isolation is a sibling of determinism: the verdict must depend only on the code, not on which other tests ran before.
  - Order dependence makes the suite lie: unchanged code flips from green to red just because test declaration order changed.
- Mechanisms / demo
  - Contrived wage calculator that increments a global counter on every call and multiplies pay by it. Two tests ("Kelly's pay", "Kent's pay") each pass in their original order; swap the order and both fail with odd numbers even though neither code nor test bodies changed.
  - Point: globals and other shared resources creep into real code unexpectedly (module-level caches, singletons, class attributes, env vars, DB rows, files, sockets).
- Decisions & trade-offs
  - Simplest guarantee: tests refer only to local state they create and then discard.
  - If shared/global state is unavoidable, the test must restore it (close sockets it opened, delete files it created, reset globals) so the world is exactly as it was at the start.
  - Beck's "lint trap" analogy: the dryer says "clean before using"; correct isolated-test discipline is "clean up *after* yourself". Cleaning *before* each test is a defensive add-on but lets sloppy tests off the hook; if one test doesn't clean up, others become order-dependent. Doing both is safest.
- Rules of thumb
  - Leave-no-trace rule for every test: whatever you allocated or mutated, undo it on teardown (use fixtures with teardown/`yield`, context managers, `tmp_path`, transactions rolled back per test).
  - Run tests in random order (pytest-randomly) and individually in CI occasionally to surface hidden coupling.
  - Run in parallel (pytest-xdist) as a further isolation check; shared state breaks quickly under parallelism.
  - Avoid module-level mutable state in production code; inject dependencies instead.
- Failure modes & gotchas
  - Test passes alone but fails in the suite (or vice versa) = leaked state.
  - Caches (e.g. `functools.lru_cache`) and singletons persisting between tests.
  - A setup step that resets state masking a test that leaks it.
- Relevance to Sam
  - Supplier adapters often have module-level HTTP sessions, token caches (OAuth tokens for suppliers) and rate-limit counters; reset or inject them per test, otherwise auth/rate-limit tests become order-dependent.
  - Data pipelines writing to DuckDB/Parquet: give each test its own temp directory and in-memory DB; never share an output folder between tests.
  - Booking-flow tests against a DB: wrap each in a transaction and roll back, or build fresh fixtures, so a test that creates a booking doesn't change availability for the next.
  - LLM feature tests: clear prompt/response caches between tests.

## Kent Beck (with Kelly Sutton) — Test Desiderata 10/12: Tests Should be Specific (https://www.youtube.com/watch?v=8lTfrCtPPNE)
**A good failing test tells you immediately where the defect is; small tests at each level of the call stack give that, while whole-system tests force a debugging hunt.**

- Mental models / first principles
  - The goal moment: a test fails and you instantly know what's wrong, versus "something broke, go find it" which sends you to the debugger. Being proud of debugger skill is a sign tests lack specificity.
  - Specificity = the failure points straight at the cause.
- Mechanisms / demo
  - Payroll example refactored into `calculate(employee)` (top level) and `calculate_for(hours, rate)` (leaf). Each has its own test.
  - Inject an off-by-one into the top-level method: exactly one test fails, naming that method and line.
  - Inject the bug into the leaf: two tests fail (leaf test and the caller's test). Slightly less specific, but still precise if you read failures bottom-up: when a leaf test fails, that's most likely the cause of failures further up the stack.
  - Contrast: tests that create a company, an admin and employees, run full payroll and inspect a PDF. Same bug gives an unexpected number somewhere and a large debugging task.
- Decisions & trade-offs
  - Specificity tends to pull toward small, focused tests; the next desideratum, *predictive* (passing tests mean production will work), pulls toward broad, realistic tests. Beck flags that apparent conflict as central to good test design: you need a portfolio that is both, not one or the other.
- Rules of thumb
  - Test each layer at its own seam, especially leaf computations.
  - When many tests fail at once, start at the leaves of the call stack.
  - Write assertion messages and test names that state the expected behaviour so the failure reads as a diagnosis.
  - Keep a few broad tests for prediction, but don't rely on them for diagnosis.
- Failure modes & gotchas
  - Only having end-to-end/report-level tests: every bug looks the same ("total is wrong").
  - Over-decomposed tests coupled to internal structure can make refactoring costly (that's the structure-insensitive desideratum; balance it).
- Relevance to Sam
  - Tereka: test the leaf maths (allocate amount to cups, rounding, percentage) separately from the full monthly plan generation, so a wrong total is traced to one rule.
  - Trameter supplier adapters: separate tests for parse (raw JSON -> internal model), price/currency normalisation, availability rules, and the booking orchestration. A Viator response change then fails the parse test, not a vague booking-flow test.
  - Drive Button pipeline: per-stage tests (entity extraction, location matching, product lookup, button rendering) plus one golden-article E2E test for prediction.
  - Data pipelines: unit-test each transform function on tiny frames, with one end-to-end row-count/checksum test.

## Kent Beck (with Kelly Sutton) — Test Desiderata 7/12: Tests Should Be Automated (https://www.youtube.com/watch?v=YQlmP08dj6g)
**Bias hard toward automated, machine-checked tests; manual "poke, peek, look" testing doesn't scale because every new change resets the clock, and the cost of automation is a design problem, not a testing one.**

- Mental models / first principles
  - Spectrum: humans manually exercising an app and eyeballing results ("poke-peek-look", as in old quarterly releases with months of QA) at one end; the computer checking results and giving a binary verdict at the other.
  - Like every desideratum, it's a trade-off governed by cost curves; Beck's curves for automation make him lean almost fully toward automating everything he can.
- Mechanisms (the economics)
  - Manual testing is cheap to start: click through an empty app on day one. Automation has setup cost (frameworks, harness, seams); the less test-ready the code, the steeper that cost.
  - Manual testing has an n-squared problem: each new change means retesting from the start; while one person clicks through, another lands a change, and the work restarts. Total effort grows with changes x features.
  - Stress makes it worse: under deadline pressure (a press push in an hour, a two-hour test loop), tired humans make more mistakes, exactly when accurate feedback is most needed. Automated feedback lowers the "emotional temperature".
- Decisions & trade-offs
  - Legit exception: a cosmetic change, small chance and small consequence of failure, while automating it would take days because the codebase isn't set up for it. Then just ship with a manual check.
  - Default is still automation. Reducing automation cost is software design: create interfaces at app level and inside the app where a little goes in and a little comes out (narrow, testable seams). Better design -> cheaper tests -> more feedback -> cheaper design changes -> more learning: a virtuous loop.
- Rules of thumb
  - If you'd have to ask a colleague "can you click through once more?", that check should be automated.
  - Judge manual-only checks by risk = likelihood x consequence vs automation cost.
  - When a test is expensive to write, treat that as design feedback and add a seam (pure functions, injected dependencies, small interfaces).
  - (note: manual exploratory testing still has value for discovering unknowns and UX issues; the argument is against manual *regression* checking.)
- Failure modes & gotchas
  - Release candidates gated on long manual QA cycles: slow and still error-prone.
  - The "it'll take an hour to write vs a minute to click" voice: true once, false across hundreds of future changes.
- Relevance to Sam
  - Sam builds largely with AI assistance; AI makes changes fast, so manual click-through cannot keep up. Every booking-flow path (search -> select -> price check -> book -> confirm -> cancel) should have automated checks with stubbed suppliers.
  - Drive Button: automate a regression set of real articles with expected buttons, rather than eyeballing output after each prompt change. For LLM parts, automated evals with scored assertions are the "automated" end of the spectrum.
  - Tereka/Riselist landing pages: purely cosmetic changes can ship on a manual look; money calculation and payment/subscription logic must be automated.
  - Data pipelines: automate data-quality checks (row counts, null rates, unique keys, coordinate ranges) instead of spot-checking CSVs by eye.

## Christian Horsdal (NDC Oslo 2022) — Effective testing in microservice systems (https://www.youtube.com/watch?v=8XbuJ_DczL8)
**Make the single microservice your main testable unit: service-level tests run one real service with its real infrastructure and fake neighbours, covering every important business scenario, plus contract tests recorded from those fakes to cover the arrows between services.**

- Mental models / first principles
  - Goal of testing: enough confidence to deploy to production, at sensible maintenance cost. "Enough" depends on risk tolerance and consequence of failure.
  - Microservice counts grow slowly, then explode (months for the first, then 5, then 100, then 300); you can't run every service in every combination locally, so the strategy must be in place before that.
  - His definition: a microservice owns one *business capability*, is individually deployable (so confidence must be per-service), owns its data store, is small enough that a small team runs a handful, and is replaceable.
  - Because a service = business capability, its tests can be phrased in business terms ("register user, create special offer, assert notification sent").
  - Moving to microservices doesn't remove complexity; it moves some from the code base onto the network (queues, HTTP, gRPC). The arrows must be tested too.
- Mechanisms
  - Pyramid relabelled: unit tests (bottom), *service tests* (middle, instead of "integration"), system tests (top).
  - System tests: black-box, cover only the most important happy paths across everything; no different from monolith practice.
  - Service tests (grey box): run the real service with real DB, real HTTP, real RabbitMQ; replace neighbouring services with simple fakes. Cover all important scenarios, positive and negative (neighbour down, user not found).
  - Demo: loyalty program service. Test registers a user via `POST /users` (real HTTP client), publishes a "special offer created" event onto RabbitMQ using the same event type the real producer uses (the fake producer is just the test publishing a canned message), and the loyalty service calls a fake notifications endpoint hosted in-process (an ASP.NET controller that returns 200 and records the call). The assertion polls with exponential retry (Polly): fast when it passes, slow only when it fails.
  - Gotcha seen live: test failed because a stray copy of the service was already running and consumed the RabbitMQ message first; competing consumers on shared infra break tests.
  - Contract tests, home-made: the fake records each incoming request body to a file (e.g. `recorded-contracts/post-notifications.json`). A second, generic parameterised test (xUnit Theory with InlineData: file path + expected status) replays each recorded request against the *real* notifications service (localhost or test env) and asserts the response status. A mismatch means the fake is wrong; fix the fake and see whether the consumer's tests now fail.
  - Write the behaviour tests specific and business-worded; write the contract tests generic and data-driven.
  - Tools: Mountebank, Pact (more unit-test style; doesn't record from service tests, which is why he rolled his own).
- Decisions & trade-offs
  - Unit tests: test a *unit of behaviour*, not a class or function; test and production structure needn't mirror each other (mirroring hampers refactoring). Avoid heavy mocking; you end up fighting the mocking framework.
  - Prioritise: happy paths at system level; many positive and negative scenarios at service level; leftover details at unit level.
  - Outside-in TDD (from *Growing Object-Oriented Software, Guided by Tests*): start with a failing service-level test, drive implementation until setting up a case at that level "hurts" (e.g. needs exactly 101 users with special interest permutations: poking a light switch with a long stick), then shift down to a unit test. Result may look less like a pyramid, with fewer unit tests, and that's fine. He disagrees with GOOS's heavy mock use.
  - Where to spend effort: DDD core domain chart (business differentiation vs complexity). Core domain gets the most testing (and tends to be broken into smaller services, which fit service tests well); supporting subdomains next; generic ones (auth, notifications) may be bought. Things commoditise over time, so revisit: let generic parts slide to a vendor, keep investing in the differentiator.
  - Q&A: contract tests depend on output of behaviour tests, a deliberate trade-off; run them as a sequential second CI stage. Treat contracts as arguably a third test level.
  - Q&A: side effects/DB state: spin up the service in a fresh container per CI run; wiping DB between every test is purer but slower; per-suite fresh start is usually good enough.
  - Q&A: read-style (GET) contracts: the fake controls the answer, so you must check the fake's canned response against the real one; hand-rolled approaches need manual upkeep, which is where Pact helps.
  - Q&A: OpenAPI/proto/GraphQL schemas cover message *shape* but not behavioural assumptions ("when I send X I get Y"); they reduce but don't replace contract tests.
- Rules of thumb
  - Focus on service-level tests; one microservice is a nice testable unit.
  - Fakes should be tiny, in-process, record what they receive.
  - Use polling with timeout for async assertions, never fixed sleeps.
  - Fresh containerised infra per CI run.
- Failure modes & gotchas
  - Competing consumers on a shared broker stealing test messages.
  - Fakes drifting from real services: only contract checks catch it.
  - Over-mocking at unit level makes refactoring painful.
- Relevance to Sam
  - Treat each Trameter supplier adapter and the booking service as a service under test: run it for real (with real Postgres/queue in Testcontainers), fake Viator/RateHawk with a small in-process HTTP stub that returns recorded responses *and records requests*. Then replay recorded requests against the supplier sandbox on a schedule as a contract drift check.
  - Cover negative scenarios at service level: supplier timeout, 500, sold-out on book after availability said yes, price changed between search and book, duplicate booking request (idempotency).
  - Core domain for Trameter is discovery and booking (Drive Button, matching); spend testing effort there. Auth, email, payments: buy and test only the integration.
  - Tereka: core is the money-planning logic; heavy behaviour tests there, light tests on generic plumbing.
  - Riselist: campaign/payout logic is core; test with business-worded scenarios ("creator posts, views verified, payout calculated").

