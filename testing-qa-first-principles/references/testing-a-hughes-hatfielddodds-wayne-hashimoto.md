# testing-a — cross-cutting principles

1. **Generate, don't hand-write.** Feature interactions grow combinatorially (pairs, triples, races); random generation of inputs and call sequences is the only scalable answer. Example tests pin known points; properties sweep the space. Keep both. (Hughes, *Don't Write Tests*; Wayne, *Beyond Unit Tests*)
2. **Shrinking is what makes random testing usable.** Noise provokes bugs; a minimal counterexample explains them. The dets race took 6 weeks of guessing on site vs one day once shrunk to ~5 calls. (Hughes, *Don't Write Tests*)
3. **Generate long, shrink short.** Bug-revealing probability per executed command peaked at ~20–40-step sequences because a short bug pattern embeds in a long sequence in exponentially many ways. (Hughes, *Don't Write Tests*)
4. **Avoid the oracle trap.** Never re-implement the function to predict its output. Use model-based properties (abstraction function + simple model; most effective and fastest), metamorphic relations (how an input change alters output; no model needed), postconditions with forced cases, and invariants (cheap but weak, ~38%). (Hughes, *How to Specify It!*; Hatfield-Dodds)
5. **Test your tests first.** Assert that generators and shrinkers only produce valid data; a bug in code used by the generator makes every other property fail misleadingly. Expect early failures to be spec bugs, not code bugs (AUTOSAR: 100+ of 200+ problems were in the standard). (Hughes, both talks)
6. **Measure what was generated.** Random tests are invisible; collect statistics (sizes, branch hits, key collisions ~5%) and reweight generators, or a green run is false confidence. (Hughes, *Don't Write Tests*; Hatfield-Dodds `show-statistics`/`event`)
7. **Property starter kit:** (a) just call it with any valid input; (b) round-trip (serialise/parse, set/get); (c) invariants/algebraic laws; (d) oracle vs old/single-threaded version; (e) reverse oracle (generate the answer, derive the question); (f) metamorphic (adding a filter never increases results; page size never changes the result set). (Hatfield-Dodds)
8. **Contracts + property tests = localising integration tests.** Pre/postconditions and class invariants throughout the stack turn one top-level generative test into a bug-locator: a precondition failure blames the caller, a postcondition failure blames the callee. Contracts may be slow brute-force checkers in test builds. (Wayne, *Beyond Unit Tests*)
9. **Weak properties localise; strong properties assure.** The test pyramid exists for diagnosis: many fine-grained checks tell you (or an AI agent) *why* it fails; a few end-to-end checks tell you *whether* it works. (Wayne, *Bugs in Systems That Don't Exist*)
10. **Separate safety and liveness.** "Never do it twice" and "eventually do it" need different checks and assumptions; check-then-mark loses work on failure, do-then-mark duplicates under concurrency or retry; an atomic claim fixes safety but liveness still needs eventual success. (Wayne, *Bugs in Systems That Don't Exist*)
11. **Model the design before building.** An abstraction is weaker than the implementation: if the design is broken, no implementation can save it. Use data abstraction (rows to counters) and non-determinism (all failures = "succeed or retry"), then explore every state, or think adversarially ("what's the worst choice here?"). (Wayne, *Bugs in Systems That Don't Exist*)
12. **Write down assumptions.** Stronger properties need stricter assumptions; when assumptions loosen (more workers, flakier network), re-check which guarantees survive. Better designs buy looser assumptions. (Wayne, *Bugs in Systems That Don't Exist*)
13. **Testability is half of testing: isolate side effects.** Restructure into read -> pure process -> write; test the pure core with realistic inputs (garbage in, garbage out). This is the biggest force multiplier. (Hashimoto; Hatfield-Dodds on design for testability)
14. **Snapshots for rich output, chosen for their diffs.** Golden files plus context-rich diffs (image diffs, coloured graph diffs) shorten debugging more than single assertions. (Hashimoto)
15. **Push "untestable" to a thin, stable shell.** GPU = CPU graph builder (assert shape + snapshot buffers) + pure evaluator (render one tiny frame to a readable buffer); only irreducible real-world effects go to reproducible VMs with pinned versions. (Hashimoto)
16. **Reproducibility is non-negotiable.** Persist failing examples and replay them first; print seeds in CI; for nondeterministic bugs, re-run each shrink candidate many times; after a fix, re-run the saved case *and* fresh random tests. Flaky tests destroy trust. (Hatfield-Dodds; Hughes)
17. **Black-box model testing scales to real systems.** 3,000 spec pages became 20k lines of model (~6 lines/page), tested 1M lines of C from 6 suppliers, and was ~9x shorter than the hand-written tests it replaced. That is directly analogous to testing many travel suppliers against one internal contract. (Hughes, *Don't Write Tests*)

---

## John Hughes — Don't Write Tests (Curry On!) (https://www.youtube.com/watch?v=hXnS_Xjwk2Y)
**Core idea in one line:** hand-written example tests cannot keep up with feature interactions, so write a model/property once, let a tool generate random call sequences, and shrink any failure to a minimal reproducer.

- **Mental models / first principles**
  - The testing cost explosion: n features need ~linear tests for single-feature bugs, quadratic for pairwise interactions, cubic for three-way, and race conditions make failures intermittent on top. You can never hand-write enough cases. The answer is to generate them.
  - QuickCheck workflow (Claessen & Hughes, Haskell, 2000; Hughes demos the commercial Erlang version, Quviq): API + a specification -> generate random sequences of calls -> run until one fails -> shrink to a minimal failing sequence -> report that.
  - Random noise is good at *provoking* failures and bad for *debugging* them; shrinking "extracts the signal from the noise." Shrinking is what makes random testing practical, not a nice extra.
  - The spec is new code, so it has bugs too. Early failures are often spec misunderstandings; you iterate spec and code until the failures that remain are real implementation bugs. This is a cheap step before any formal proof.

- **Mechanisms**
  - Demo: a C circular buffer tested from Erlang via a state-machine model (preconditions, postconditions, state transitions). One unchanged test model found three distinct bugs in a row:
    1. Size-1 queue: put one item, `size` returns 0 — full and empty are indistinguishable when indices wrap (classic representation bug). Fix: allocate n+1 slots.
    2. `(in - out) mod size` went negative because the language's modulo returns negative for negative operands (-1 mod 2 = -1). "Fix" with abs() looked green on the rerun of the last failing case...
    3. ...but more random runs found a size-2 queue case where abs gives 1 instead of 2. Real fix: `(in - out + size) mod size`.
  - Lesson from the sequence: rerunning only the last failing case after a fix is not enough; keep generating fresh random tests.
  - Test length distribution: generated sequences varied from 0 to 200+ steps, average ~15, while the minimal bug needed 5. Failure probability *per command executed* peaked at roughly 20–40-command sequences. Reason: a 5-step bug pattern can be embedded in a length-n sequence in exponentially many ways, and the unrelated commands usually don't stop it from firing. So: generate long, then shrink short. This is consistently the fastest way to find short failing examples.
  - Non-deterministic bugs: shrink by re-running each candidate many times (he ran each 1000 times for a database race) and judging "still fails" statistically. Tune repeats to how rare the race is.

- **Scale evidence (case study: AUTOSAR for Volvo Cars)**
  - AUTOSAR basic software is standardised so multiple suppliers' stacks (CAN, Ethernet, routing) interoperate; in practice integrated cars initially could not even boot.
  - 3,000 pages of PDF spec became ~20,000 lines of QuickCheck models (~6 lines per spec page). Tested ~1M lines of C from 6 suppliers; found 200+ problems, over 100 of them in the standard itself (including a requirement contradicted by its own explanatory paragraph). Where compared, the model-based test code was ~9x shorter than existing test code and tested more.
  - CAN bug found: send msg priority 1 (bus busy), queue priorities 2 and 3, confirm 1 sent; stack sent 3 before 2. Cause: priority 2 used a 29-bit extended ID stored in a uint32 whose top bit flagged "extended"; the comparison forgot to mask that bit, so priority became 2^31+2. Low-level C bug, found by a short API sequence.
  - Erlang database (dets) bug: open table, close, reopen, then one lookup and two inserts in parallel; ~1 in 100 runs crashed the database. In production it crashed at a large Swedish user about monthly; the maintainer spent 6+ weeks on site guessing "around 1 GB files, maybe rehashing." Shrunk repro needed at most one record and 5–6 calls; fixed the next day. Nobody would ever hand-write that test.

- **Decisions & trade-offs**
  - Black-box testing through the same interfaces anyone else uses: can't exploit source code, but can test any language/system (they crashed a C++ base station; first symptom appeared as Java exceptions in the operator GUI because the core invariant had been corrupted).
  - Contracts in the code (Eiffel-style) help detect failures, but generators need preconditions *outside* the system under test to steer generation.
  - Teaching: properties pay off once the code is more complex than the property; for trivial functions the property is as hard as the code.

- **Rules of thumb / checklist**
  - Don't trust what you can't see: measure the distribution of generated tests (coverage, sizes of internal tables, lengths). His process-registry generator produced almost-always-empty tables until he measured and reweighted. Random testing raises the level of thinking to "what should I measure, and how do I tune the distribution?"
  - Prefer long random sequences + shrinking over hand-picking short cases.
  - After a fix, re-run the saved counterexample and then a fresh batch of random tests.
  - For flaky/race bugs, repeat each shrink candidate N times.

- **Failure modes / gotchas**
  - Language modulo semantics for negatives (Erlang, C, Java, JS all return negative remainders; Python does not).
  - Bit-packed fields compared without masking.
  - False confidence from generators that only produce trivial states.

- **Relevance to Sam**
  - Trameter supplier adapters (Viator, RateHawk): model the booking API as a state machine (search -> hold/prebook -> book -> cancel -> status) and generate random command sequences against a fake or sandbox; postconditions check the adapter's view vs the model (no booking confirmed twice, cancel after cancel is idempotent, price/currency stays consistent). Expect the first failures to reveal where you misread the supplier's docs, just like the AUTOSAR spec bugs.
  - Booking flow race bugs (double-submit, concurrent holds on the last room) are dets-style bugs: run parallel command sets and shrink with repeats.
  - Tereka money logic: ring buffers, modulo, and rounding are exactly where negative-remainder and representation bugs hide; property-test with arbitrary amounts/dates.
  - Data pipelines: instrument generators to report what they actually produced (row counts, null rates, Unicode place names) so a green run means something.

## John Hughes — How to Specify It! A guide to writing properties of pure functions (Code Mesh LDN 19) (https://www.youtube.com/watch?v=zvRAyq5wj38)
**Core idea in one line:** the hard part of property-based testing is deciding *what* to assert without re-implementing the code; five systematic property families (invariant, postcondition, metamorphic, inductive, model-based) solve that, and model-based plus metamorphic properties find bugs best.

- **Mental models / first principles**
  - The central trap: writing a property that *predicts the result* by recomputing it ("the oracle is the function again"). It is expensive (code written twice) and low value (you repeat the same misconception). People who fall in it give up on PBT.
  - A weak property can be worse than one example test: `reverse(reverse xs) == xs` passes for `reverse = id`, which the single hand-written example `reverse [1,2,3] == [3,2,1]` catches. Properties need to pin down behaviour, not just a symmetry.
  - Shrinking gives canonical counterexamples (`[0,1]` is the smallest list that is not its own reverse) where every element is relevant.

- **Mechanisms: the five property families (example: binary search tree as a finite map with find/nil/insert/delete/union, plus helper `toList`/`keys`)**
  1. **Invariants.** Write `valid(tree)` (BST ordering) and assert every operation returns a valid tree given valid input. Write the checker for *obvious correctness*, not speed (his is quadratic and he doesn't care).
  2. **Postconditions.** What must be true after a call? For insert: finding the inserted key returns its value; any other key returns what it did before. When a postcondition seems to need the function under test (find needs "is the key present?"), *force* each case instead of detecting it: one property inserts k first (present case), another deletes k first (absent case). Then ask whether the forcing covers all states (can every tree containing k be written as insert k v t?).
  3. **Metamorphic.** Don't predict the output; predict how *changing the input* changes the output. E.g., insert k' then insert k equals insert k then insert k' (for k != k'). With n operations you get ~n^2 candidate properties (every input-modifying op vs every other op).
  4. (Inductive properties were in the paper but skipped for time.)
  5. **Model-based.** Abstraction function (`toList`) maps the real structure to a simple model (sorted key/value list); check real-op-then-abstract == abstract-then-model-op. One property per operation; this is Tony Hoare's 1972 data-representation proof idea turned into tests.

- **Evidence (8 planted bugs: 3 in insert, 2 delete, 3 union; one bug at a time)**
  - Invariant properties missed 5/8 (bugs that do the wrong thing while keeping the tree valid); ~38% effectiveness.
  - Every other family, taken as a set, found all 8 bugs.
  - Per-property effectiveness (bugs found / bugs it could reach): postconditions ~80%, metamorphic ~90%, model-based 100% (they are a complete spec).
  - Speed: for one union bug the postcondition needed ~50 tests on average; the model-based property needed ~8.3 (about 5x faster) though logically equivalent, because the postcondition checks one random key and the model compares all keys at once. Across bugs model-based had the lowest mean tests-to-failure. (note: the transcript's per-family averages are garbled; the published paper gives exact figures and the ranking model-based < metamorphic < postcondition.)
  - Counting cost: 4 invariant, 5 postcondition, 16 metamorphic, 5 model-based properties.

- **Decisions & trade-offs**
  - Default to model-based when a simple, obviously-different model exists: systematic, one property per op, most effective, fastest.
  - When the model would end up resembling the implementation (the trap again), fall back to metamorphic: no model needed, easiest to brainstorm, nearly as strong.
  - Invariants are cheap and always worth writing, but weak alone.
  - Stateful code: postconditions and models carry over (Quviq's state-machine testing is the model approach); metamorphic for stateful systems is an active research area.

- **Rules of thumb / checklist ("test your tests")**
  - First property: every generated value is valid. If it fails, ignore all other failures — a bug in insert made the generator (built from insert) produce invalid trees, so delete and union "failed" too.
  - Also check shrinking preserves validity: `valid t ==> all valid (shrink t)`. Add the precondition so invalid inputs are discarded rather than reported. Generic shrinkers don't know your invariant; filter invalid shrink candidates.
  - Expect the first failures of a new property to be bugs in the property (same-key double insert; structurally different but equivalent trees). Define an equivalence (same toList) instead of structural equality.
  - Watch the distribution: independently chosen keys collide only ~5% of the time, so "same key" branches are rarely tested; bias generators.
  - Let the tool do the thinking: write the obvious property, run it, refine from the counterexample.

- **Failure modes / gotchas**
  - Generators built on the code under test propagate its bugs into every other test.
  - Over-strong equality (comparing representation rather than meaning) produces false failures.
  - Properties that test one sampled point (one key) are slow to find bugs compared with whole-state comparison.

- **Relevance to Sam**
  - Tereka: model-based is natural — model a budget/"cups" allocation as a plain list of (cup, amount) in integer kobo; check the real engine against it after every operation. Invariants: sums conserve money, no negative balances unless allowed.
  - Trameter location/matching pipelines: metamorphic properties are ideal where no oracle exists. Shuffling input rows must not change matches; adding an unrelated place must not change existing matches; uppercasing/diacritic changes should map to the same entity; deduping twice equals deduping once.
  - Supplier adapters: model a supplier's inventory/booking state as a dict and compare after each adapter op; force-the-case trick (create the booking first, then test lookup) avoids needing the adapter to test itself.
  - LLM features (Drive Button): metamorphic checks like "rewording a paragraph without changing place names should not change which places get buttons."
  - Always test generators first, especially when they use Trameter's own parsing/normalising code.

## Zac Hatfield-Dodds — Escape from auto-manual testing with Hypothesis! (PyCon 2019) (https://www.youtube.com/watch?v=KcyGUVzL7HA)
**Core idea in one line:** stop hand-picking inputs ("auto-manual testing"); describe the space of valid inputs with Hypothesis strategies and assert properties (oracles, round-trips, invariants, metamorphic relations, state machines) that must hold for all of them.

- **Mental models / first principles**
  - Testability is mostly design: immutable data, a canonical representation (exactly one way to encode a value, so equality is unambiguous), well-defined interfaces, I/O separated from logic so logic takes plain arguments, explicit dependencies, deterministic behaviour.
  - Put many `assert`s in production code: an assertion states something true unless there is a bug, so it localises "my mental model differs from reality" right where it happens instead of six months later as silent data corruption. (note: Python strips asserts under `-O`/`PYTHONOPTIMIZE`; he presents that as a feature — checks run in tests, free in prod — but it also means asserts must never guard real input validation or security.)
  - A good test fails if and only if there is a bug. Flaky tests erode trust until failures are ignored; tests that miss bugs are useless. Test behaviour users care about.
  - "Auto-manual": automated runner, but a human still invents every input. PBT moves the human's job to describing valid input and the expected relationship.

- **Mechanisms (Hypothesis)**
  - `@given(strategy)` is like a generative `pytest.mark.parametrize`. Example: test `dubious_sort` either against `sorted` (oracle) or by checking the output is a permutation of the input (same element counts) and each adjacent pair is ordered — no need to know how to sort.
  - Strategies: primitives with constraints (`integers(min_value=1)`, non-infinite floats, timezone-aware datetimes), collections with `min_size`/`max_size`, `.map` (prefer: even = `x*2`, odd = `x*2+1`) over `.filter` (rejection wastes ~half the work), `sampled_from`, `one_of`/`|`, `recursive` (JSON-like data), `builds(Class, **strategies)`, inference from regexes, NumPy/pandas dtypes and type hints, extensions (Django, Lark grammars, dateutil/pytz), `data()` for interactive draws that depend on earlier values or system behaviour (powerful; prefer `@composite` when enough, easier to debug). No intersection of strategies (intractable in general).
  - Inferred strategies test logic *and* schema together: a failure might mean your schema accepts input the code can't handle — tighten it.
  - Stateful testing: subclass `RuleBasedStateMachine`, define state, `@rule`s (methods) and preconditions (e.g., divide only when the number is non-zero); Hypothesis picks random valid action sequences until confident or a bug appears.
  - Shrinking works bottom-up on the underlying choice sequence, so design composite strategies so that shrinking the parts (ints toward 0, shorter lists/strings) makes the whole example simpler.
  - No-flakiness design: failing examples are cached in a local example database and replayed first on the next run (fast edit-debug loop); on CI it prints the seed and can print a base64 blob to reproduce exactly.
  - Observability: `--hypothesis-show-statistics` (time per example, generation time, why the run stopped), `event()` for custom counters, `note()` = print only for the final failing example, verbosity settings. `settings` profiles per test or suite: deadline, max examples (default 100), report multiple bugs, example database.

- **Tactics (where properties come from)**
  - Oracle: a trusted implementation (old version before refactor, single-threaded version vs parallel, the version in another language). Partial oracles that only cover part of the input space still help.
  - Reverse oracle: generate the answer, compute the question (generate factors, multiply, ask the function to factorise).
  - Special-case oracles: cases where the answer is trivial (empty list, single element).
  - Partial specifications: constraints without exact answers (temperature above absolute zero; min <= mean <= max — which *fails* for floats due to rounding).
  - Common properties, in his recommended order: (1) just call it with valid input and see if it crashes (`max([])` raises); (2) round-trip (serialize/deserialize, set/get, factor/multiply); then invariants/algebraic laws (sort is a permutation, `set(set(x)) == set(x)`).
  - Metamorphic relations for "untestable" black boxes: for a REST search API, adding a search term returns at most as many results; repeating a query without DB changes returns the same results; results must not depend on page size (a real Spotify bug); set-then-get, delete-then-get-404.
  - ML/neural nets: testing state of the art is poor; embed assertions (a training step actually changes weights) and use simple properties widely.

- **Decisions & trade-offs**
  - Test vs mock is orthogonal: Hypothesis just calls your function; you decide what to mock.
  - Cost scales linearly with examples and data size; heavy filtering is slow. Very slow tests: keep the Hypothesis test but mark it skip and run on demand.
  - Other test kinds to keep in mind: diff/golden tests (matplotlib regenerates figures and compares pixel-for-pixel), mutation testing (flip `<` to `>`; if tests still pass, tests are weak or code is redundant), doctests (keep docs fresh), coverage (useful to find never-executed code; he dislikes coverage % as a target). Performance tests in the normal suite are hard to make fail iff slower — use benchmark suites.
  - Type checkers/linters are valuable but are not tests in his definition (tests execute code).

- **Rules of thumb**
  - First Hypothesis test: call it. Second: a round-trip.
  - Use `.map` constructively rather than `.filter`.
  - Check statistics so you know what was actually generated.
  - Stay on the latest release (they release every merged PR).
  - Don't over-optimise shrinking beyond the debugging time it saves.

- **Relevance to Sam**
  - Supplier adapters: round-trip properties for every mapper (supplier JSON -> internal model -> supplier request); `from_type`/schema-inferred strategies from Pydantic models will reveal fields the model accepts but the adapter mishandles. Metamorphic: adding a filter never increases hotel results; page size never changes the set of results; same search twice (with a frozen fake) is identical.
  - Booking flow: `RuleBasedStateMachine` with rules search/hold/book/cancel/pay and preconditions mirroring the real state machine; invariants after every step (never charged without booking, never two confirmations).
  - Pipelines (GeoNames/OSM, GTFS): separate I/O from transforms so each transform is a pure function of a DataFrame; use hypothesis pandas/NumPy extensions; canonical forms for place names help equality. Partial specs: coordinates in range, row counts conserved or reduced by dedupe only.
  - Tereka: watch float traps (mean outside min/max); use integer minor units or `Decimal`, and test that totals reconcile.
  - CI: keep the Hypothesis example database (or print seeds) so a found failure becomes a permanent regression replay.

## Hillel Wayne — Beyond Unit Tests: Taking Your Testing to the Next Level (PyCon 2018) (https://www.youtube.com/watch?v=MYucYon2-lk)
**Core idea in one line:** unit tests generalise to property tests, static types generalise to runtime contracts, and property tests *plus* contracts give integration tests that both find bugs and localise them.

- **Mental models / first principles**
  - Keep writing unit tests; they are the foundation. Unit, integration and acceptance tests are all "auto-manual": a human picks every input.
  - State-space view: tests are points in the input space. Four hand-picked tests for `add(x, y)` leave whole quadrants untouched; clamp is 3-D, slope-between-points is a hypercube, and for `left_pad` you may not even know what the space is. Humans systematically miss edge cases there.
  - Division of labour: unit tests *pin down correct behaviour* at known points; property tests *sweep the whole space for wrong behaviour*.
  - Why integration testing is hard: invariants of a whole system are hard to state, and when one breaks you don't know which module is to blame. Hence the common advice "few integration tests, many unit tests." Contracts fix the localisation problem.
  - Type checkers localise bugs (mypy says "this function's return is wrong" or "this argument is wrong") but types in mainstream languages express structure, not behaviour. Contracts are runtime "types" with the full power of the language.

- **Mechanisms**
  - Hypothesis `@given(integers())` turns one test into a template; it tries small values, huge values, negatives, and for strings Unicode, CJK, thousands of non-breaking spaces.
  - Commutativity property `add(a,b) == add(b,a)` found a planted bug (a=0, b=1) that passed all unit tests.
  - Regressions: Hypothesis caches failures and replays them; you can also pin cases with `@example`.
  - Worked example `max_product` (largest product of two list elements): author's version sorted and multiplied the top two; good-looking unit tests passed. Generator needed `min_size=2`. Property "result >= product of the first two elements" found the bug: negatives (-1 * -1 = 1 > top two 0 * -1). (note: a full fix must consider the two smallest as well as the two largest.)
  - Design by contract: preconditions (`require`) on arguments, postconditions (`ensure`) on output, raise immediately when violated. `tail(l)`: pre `len(l) > 0`; post `[l[0]] + result == l`. With that contract the *entire* property test is "call it with any non-empty list" — the contract is a full spec, so no separate assertion needed.
  - Contracts can be slow because they run in dev/test: a brute-force O(n^2) `is_max_product` checker as a postcondition on the efficient version makes the property test complete.
  - Localisation: in a call graph A->B->{C,F}, a precondition failure on F says the caller B is at fault; a postcondition failure on F says F is wrong; a wrong result from B to A with C and F's contracts satisfied points to B's combining logic. One property test at the top plus contracts throughout = an integration test that names the guilty module.
  - Extensions: class invariants (e.g., a bank account must never be overdrawn after any public method, even if private methods pass through intermediate states); Hypothesis stateful/model-based testing chooses calls, arguments, order and length — pointed at a whole system, effectively random acceptance testing (simulated users clicking around, third-party failures).
  - Other ecosystems: Clojure spec derives generators from contracts; Eiffel composes contracts across inheritance; Ada/SPARK can state global effects (must not touch some global state, must/must not log); Dafny statically proves contracts without running code.

- **Decisions & trade-offs**
  - Full specifications are feasible for pure functions; mutation, globals and third-party systems make them hard, but partial specifications still give most of the value.
  - Runtime contracts cost CPU; keep expensive ones for test/dev builds.
  - Contract libraries: he picked one focused on behaviour (Rob King's `dpcontracts`) rather than runtime type checkers since mypy already covers types. (note: as of 2026, `icontract` / `deal` are the more maintained Python DbC libraries, and `deal` integrates with Hypothesis to generate tests from contracts; Pydantic validators cover much boundary checking. CrossHair can symbolically check contracts.)

- **Rules of thumb**
  - For every important function: what must be true of inputs (pre), of outputs given inputs (post), of the object between calls (invariant)?
  - Write a brute-force, obviously-correct checker and use it as an oracle/postcondition for the optimised code.
  - Ban invalid inputs loudly at the boundary rather than letting an IndexError surface three modules later.

- **Failure modes / gotchas**
  - "It passed the unit tests" means nothing about unexplored quadrants (negatives, empty, huge).
  - Generators that produce inputs outside the precondition cause false failures; constrain the strategy (`min_size`) or use the precondition to filter.

- **Relevance to Sam**
  - Supplier adapters: put contracts at the adapter boundary — pre: request has valid dates (check-in < check-out), currency ISO code, occupancy > 0; post: every returned offer has a positive price in the requested currency, IDs non-empty, cancellation deadline before check-in. Then a single Hypothesis test driving search->book through the whole stack localises which adapter/mapper broke.
  - Booking/payment and Tereka: class invariants (balance never negative, sum of cup allocations == income, booking total == sum of line items) checked after every public method.
  - Pipelines: brute-force reference implementations (e.g., O(n^2) nearest-station search) as postconditions for the fast spatial-index version on small samples.
  - LLM features: postconditions on structured outputs (every Drive Button links to a place mentioned in the article; JSON schema valid) act as runtime contracts in production too.

## Hillel Wayne — How to Find Bugs in Systems That Don't Exist (Software Should Work 2026) (https://www.youtube.com/watch?v=zSZkLyD9ILI)
**Core idea in one line:** four ideas from formal methods — properties, abstraction, verification by state-space exploration, and environment assumptions — let you find design bugs before code exists and sharpen everyday testing.

- **Mental models / first principles**
  - Running example, the "thing doer" (really: send package, cat feeder, app installer):
    - v1 *check-done -> mark-done -> do-thing*: if do-thing fails and the process restarts, it sees "done" and never does it — a **liveness** bug (something good never happens).
    - v2 *check -> do -> mark*: no liveness bug from a single failure, but two concurrent doers can both pass the check and do it twice — a **safety** bug (something bad happens). Real case: a vendor app installer corrupted data if asked to install an app already mid-install; modelling was used to design around it.
  - **Properties** = what "correct" means. Asserts, "no input crashes the program", "one server handles 10k req/s", type signatures, and unit tests are all properties.
  - **Implication / strength:** P implies Q means Q is weaker (10k QPS implies 2 QPS; no memory errors implies no use-after-free; strong consistency implies eventual consistency). Contrapositive: if the weaker property fails, the stronger one must fail too.
  - Key insight on the test pyramid: **strong properties show a system is correct; weak properties show *why* it is incorrect.** "User can buy with a coupon" (e2e) implies login, browse, add to cart, apply coupon, add shipping. When debugging (or when an AI agent is debugging), knowing "everything works except add-shipping" is far more useful than "checkout fails." That localisation is the real reason to have many small tests.
  - **An abstraction is weaker than its implementation.** If the abstract design (request -> magic -> result) is broken, no careful implementation can save it; if it works, the implementation can still fail (misconfigured LB, wrong server config). Abstractions take hours/days; implementations take months — so finding design bugs early is cheap.

- **Mechanisms**
  - Abstraction techniques:
    - *Data abstraction*: a package on a truck becomes a DB row becomes an integer `count_done`. Properties become crisp: safety `always count_done <= 1`; liveness `eventually count_done >= 1`.
    - *Non-determinism as simplification*: you reason about `rand()` as "some number in [0,1)" not the LCG (C99 example: multiply by 1103515245, add 12345, mod 2^32). Likewise, every failure cause (missing package, jammed mechanism, permissions, file lock, disk full, network drop, crash) collapses into "succeed or start over," chosen non-deterministically. You choose how much detail to model.
  - Verification by brute force: define the state (`count_done`, `marked` boolean, program counter), enumerate initial states, expand every successor, repeat until the full graph is known.
    - Invariants (`always`) are checked per state.
    - Liveness (`eventually`) is checked per *path/behaviour*: a path that reaches a dead end where it can never become true violates it.
    - Concurrency = more non-determinism: at each step either process A or process B moves; shared `marked`/`count_done`. The two-process toy model has 87 states; production models he works with have millions to tens of millions (model checkers like TLC enumerate them). One violating state is enough to stop.
  - **Adversarial non-determinism** (a mental model checker): at every choice point, ask "what's the worst that could happen?" Code with a billion states but an obvious "if x=y=z=1, erase disk" is spotted instantly this way. Applied to v2: the adversary makes do-thing fail forever, so liveness fails unless you assume eventual success (fairness).

- **Environments / assumptions**
  - Every correctness claim rests on assumptions outside your control (compiler, firmware, hardware, power, cosmic-ray bit flips — real for NASA).
  - Assumptions can be stricter or looser, like properties. v1 liveness needs "do-thing never fails"; v2 needs only "eventually succeeds once." Safety for v1/v2 needs "only one doer."
  - Trade law: **stronger properties need stricter assumptions; looser assumptions force weaker properties.** "count_done <= 6" needs only "at most 6 doers."
  - Smarter design buys looser assumptions: v3 uses a DB transaction to check-and-mark atomically — safety now holds with any number of doers (no assumption), but liveness still needs "do never fails" (because the side effect cannot be inside the transaction). Different designs trade which assumptions they need.

- **Decisions & trade-offs**
  - Model the design when the system is concurrent/distributed or the cost of a design bug is high; the model is cheap relative to the build.
  - Keeping model and code in sync is the open problem; the best current practice is generating test suites from the spec (MongoDB's "eXtreme Modelling in Practice" paper generated many C++ tests from a TLA+ model). LLMs now make spec-to-test generation easier.

- **Rules of thumb**
  - Name each requirement as safety ("never X") or liveness ("eventually Y"); test both.
  - Write many weak properties for diagnosis plus a few strong ones for assurance.
  - For any step that touches the outside world, ask: what if it fails? what if it runs twice? what if two run at once? what if it fails forever?
  - Write the assumptions down next to the properties; when an assumption loosens (more workers, flaky network), re-check which properties survive.

- **Relevance to Sam**
  - Booking is a thing doer: "charge card / create supplier booking" is the side effect. v1 ordering (mark booked then call supplier) loses bookings on failure; v2 ordering (call supplier then mark) double-books on retries or concurrent clicks. Use v3-style atomic claims (DB unique constraint/idempotency key claimed in a transaction) plus an idempotency key passed to the supplier, and a reconciliation job for liveness. Model this flow in TLA+/PlusCal or a Hypothesis state machine with two concurrent workers before building it.
  - Riselist creator payouts and Tereka reminders: same at-most-once / at-least-once analysis.
  - Pipelines: data abstraction (rows -> counts) gives crisp invariants: rows_out <= rows_in for dedupe; every input ID appears in exactly one output cluster.
  - Agent debugging: keep fine-grained weak tests for supplier adapters so Claude can localise failures quickly.

## Mitchell Hashimoto — Can we test it? Yes, we can! (Antithesis) (https://www.youtube.com/watch?v=MqC3tudPH6w)
**Core idea in one line:** "this can't be tested" usually means "not *yet*" or "not *easily*"; pair a testing strategy with deliberate *testability* work — above all isolating side effects — and use snapshots, split CPU/GPU testing, and reproducible VMs for the rest.

- **Mental models / first principles**
  - Common PR excuse: "can't be tested, verified manually." The talk is not about *whether* testing is worth it (sometimes it isn't), but *how* to test messy things: side effects, complex world state, networks, devices/GPUs, concurrency.
  - Two equal halves: **testing strategy** (how to test) and **testability** (shaping code so it can be tested: structure, APIs, automation hooks). Without testability, "can't be tested" is literally true. Testability is the half engineers neglect.
  - Learning many testing patterns is like learning many languages: it improves pattern-matching even if you don't use them all. His background: HashiCorp tools (networked, large node counts, security-sensitive Vault) and Ghostty (cross-platform GPU-rendered desktop terminal).
  - Sequel to his 2017 GopherCon "Advanced Testing with Go" (more elementary concepts there).

- **Mechanisms**
  1. **Snapshot / golden-file testing.** Use when output is complex and hand-writing comparisons is painful — but the underrated benefit is *better diffs*: a snapshot carries context a single assertion lacks.
     - Ghostty rasterises box-drawing/Powerline glyphs programmatically to fit the grid pixel-perfectly; an off-by-one appeared on odd grid sizes. They commit a bitmap of every generated glyph and compare; on failure they write an image diff to disk. A planted one-pixel shift on vertical bars showed up across many glyphs, immediately pointing to the shared vertical-bar helper.
     - Terraform (~a decade ago): resource-graph tests said "expected edge missing" and engineers wasted time; he dumped expected/actual graphs as DOT with missing edges red and extra edges green, making failures readable.
  2. **Isolating side effects (his #1 force multiplier).** Inside I/O-heavy "state soup", find the pure logic, reorder into **read -> process (pure) -> write**, then feed artificial inputs to the pure core.
     - Ghostty key input handler originally interleaved reading mouse state, keyboard state (modifiers, repeat), terminal settings (legacy vs Kitty protocol, alternate Unicode codepoints), encoding, and PTY writes. After hours of staring he hoisted all reads to the top; the pure encoder takes ~15 fields of state and returns bytes. Now there are many layout-specific tests (Russian layout + Kitty flags + alternate Unicode, Japanese, Chinese, Hungarian) and it became fuzzable; most bugs lived in the pure part.
     - Caveat: garbage in, garbage out — the artificial inputs must be realistic or the test proves nothing.
  3. **GPU testing.** Vendor docs (~4,000 pages across Khronos/Apple/Microsoft for Metal, D3D, OpenGL/Vulkan) contained zero hits for test/verify/snapshot; web search was nearly empty. Ghostty has ~15k lines of renderer code (~13k CPU, ~2k shader).
     - Split: CPU side is a function scene-state -> (render graph of passes with data-dependency edges, byte-buffer attachments). Test it by asserting graph shape and snapshotting the buffers; keep the thin translate-to-GPU-API layer small and untested.
     - GPU side is a pure function evaluator (no disk/network, only its own memory): easy to test in principle, hard to submit work. Shipped approach: full single render pass of a tiny (e.g., 2x2) terminal into a CPU-readable buffer, compare byte-exact with a snapshot. Fast and robust (one frame, no timing, window, or input synthesis), and runs on software drivers so CI needs no GPU (assume drivers are correct).
     - Experiments: OpenGL transform feedback to capture shader outputs into CPU buffers (only some shader types; not in Vulkan); on Metal/D3D extract shared logic into compute shaders and build a home-made feedback path (works for any shader but forces restructuring).
  4. **VM testing for what truly needs the real world** (keyboard/mouse synthesis, input methods, desktop integration, network/disk faults — the latter is Antithesis's specialty). Spin up a full VM, act, assert via screenshots/OCR or SSH commands.
     - NixOS VM test framework: first-party (Nix tests itself with it, thousands of jobs continuously), a real test framework (Python test scripts, wait for systemd units, OCR wait-for-text, interactive REPL, run a single test), multi-machine networking, and pinning any version of kernel/libc/packages from nixpkgs history — the only way he found to reproduce "doesn't work on my old Debian LTS." Used for Linux input methods (IME framework, compositor and windowing developed independently, so versions interact badly) and right-click "Open in Ghostty" integrations. Steep learning curve.

- **Decisions & trade-offs**
  - Prefer restructuring code (testability) over jumping to VM-based end-to-end tests; reserve VMs for the irreducible side-effect boxes.
  - Keep untested glue minimal and stable; test everything that changes often.
  - Snapshots need a review/update workflow and good diff rendering; otherwise they become rubber-stamped.
  - (note: in many app stacks, containers + Testcontainers or Playwright cover similar ground without Nix; Nix wins when exact OS/library version matrices matter.)

- **Rules of thumb**
  - When you hear "can't be tested," ask what side effect blocks it and whether the logic can be hoisted out.
  - Read -> pure process -> write. Pass state in as data.
  - Snapshot anything with rich structure; invest in a diff format that shows context (images, coloured graphs).
  - Every regression from a weird real-world environment becomes a named test case.
  - Make outputs CPU/test-readable (render to buffers, return data instead of writing it).

- **Failure modes / gotchas**
  - Whack-a-mole regressions in untested renderer and input code for years before testability work.
  - Unrealistic synthetic inputs give false confidence.
  - Assertion-only failures ("pixel wrong", "edge missing") waste debugging time.

- **Relevance to Sam**
  - Supplier adapters: split into fetch (HTTP) -> pure parse/normalise/price logic -> write. Test the pure core with *recorded real supplier responses* (realistic inputs, avoiding GIGO) and snapshot the normalised output; the HTTP layer stays thin. Re-record periodically to catch supplier drift (a form of contract testing).
  - Drive Button: snapshot the pipeline's structured output per article (which spans got buttons, which places matched) and render diffs as highlighted HTML so reviewers see what changed after a prompt/model change.
  - Data pipelines: snapshot small canonical fixture outputs (GeoNames/OSM/GTFS samples) with readable row-level diffs; property tests on the pure transforms.
  - Tereka: keep money logic pure (inputs: transactions, rules, date) so it's trivially testable and fuzzable; side effects (notifications, storage) at the edges.
  - End-to-end: use reproducible containers/VMs only for browser flows and payment redirects.

