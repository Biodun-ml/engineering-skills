# algo-1 — cross-cutting principles

1. **Specify the problem as a predicate before solving it.** A problem is a relation from inputs to acceptable outputs; write down how you would *check* an output. This becomes the test oracle. (Ku, MIT L1)
2. **Constant code on unbounded input means loops/recursion, so reason with invariants and induction.** State "after processing the first k items, X holds", prove it at k=0, show each step preserves it. (Ku, MIT L1; Demaine, MIT L15)
3. **Measure cost in operations vs. honest input size, not seconds.** Size = what it takes to describe the input (n² for a matrix, V+E for a graph). Log factors are nearly free; exponential is unusable. (Ku, MIT L1)
4. **Interface first, data structure second.** List the operations your workload calls and how often, then pick the representation that makes those fast; the same interface can be swapped between implementations. (Demaine, MIT L2)
5. **Arrays = O(1) positional access and cache-friendly scans; linked structures = cheap edits at known positions; neither does arbitrary insert + index fast.** (Demaine, MIT L2)
6. **Grow geometrically, never additively.** Multiplying capacity by a constant gives O(1) amortized appends; adding a constant gives quadratic total cost (the `pd.concat`-in-a-loop trap). Amortized ≠ worst-case: individual operations can still pause for Θ(n). (Demaine, MIT L2)
7. **Augment structures with maintained extra fields (tail pointer, length, counts) to make chosen queries O(1) — and update them on every code path.** (Demaine, MIT L2)
8. **Duplicate detection is the birthday problem: use a hash set or sort, never all-pairs.** For fuzzy matches, block first so the expensive comparison runs only within small candidate groups. (Ku, MIT L1, applied)
9. **SRTBOT for any recursive design: Subproblems (defined in words), Relate, Topological order (prove acyclic), Base cases, Original problem, Time.** (Demaine, MIT L15)
10. **DP = recursion + memoization = local brute force.** Guess one small feature of the solution, try all its values, recurse, combine with max/min/or/sum. Overlapping subproblems collapse exponential search to polynomial. (Demaine, MIT L15–16)
11. **DP time ≤ #subproblems × non-recursive work per subproblem.** Use it to get a quick polynomial bound, then optimise. (Demaine, MIT L15)
12. **Sequence subproblems: prefixes/suffixes (n) first, substrings (n²) when you consume from both ends, never subsequences (2ⁿ). Multiple inputs → product of their subproblem spaces.** (Demaine, MIT L15–16)
13. **If the recurrence will not come out, strengthen the subproblem (add a constraint like "starts with item i") or expand it with state (e.g. whose turn), then brute-force over the constraint at the end.** (Demaine, MIT L16 — LIS, coin game)
14. **Keep parent pointers so a DP returns the actual solution (alignment, path, strategy), not just its score; this also makes results explainable.** (Demaine, MIT L16)
15. **Prefer bottom-up loops for production DPs (no recursion depth, can keep only the last row); memoized recursion is fine for prototypes and only visits reachable states.** (Demaine, MIT L15)
16. **Many DPs are shortest/longest paths in a DAG, and DAG shortest paths is a DP in O(V+E).** Time-expanded transit networks are DAGs. (Demaine, MIT L15–16)
17. **Reduce graph questions to known problems and choose by graph properties:** unweighted → BFS; non-negative weights → Dijkstra/A*; negative weights → Bellman-Ford (detects negative cycles); reachability with incremental edges → union-find; NP-hard (TSP) → heuristics/approximation beyond tiny n. (Fiset)
18. **Use structural graph analysis for resilience:** bridges and articulation points = single points of failure; SCCs = closed regions in directed networks; max-flow/min-cut = capacity bottlenecks. (Fiset)
19. **Design the algorithm (plain steps + complexity + domain rules) before coding; analyse the design, test the implementation.** Especially important when AI writes the code. (Bari)

## Jason Ku (MIT 6.006, Spring 2020) — 1. Algorithms and Computation (https://www.youtube.com/watch?v=ZA-tUyM_y7s)
**An algorithm is a fixed-size procedure that maps every input of arbitrary size to a correct output; you must show it is correct (induction) and efficient (count operations as a function of input size on a defined machine model).**

- **Mental models / first principles**
  - A *problem* is a binary relation between a space of inputs and a space of outputs: for each input, which outputs count as correct. There can be several correct outputs (e.g. "give an index holding the value 5" when 5 appears many times). In practice you define the problem by a *predicate* — a check that says whether a given output is right for a given input — not by listing pairs.
  - An *algorithm* is a function: one output per input, and that output must be one of the correct ones for every input in the domain.
  - The interesting problems take inputs of unbounded size (a classroom of 300 vs. a billion users) while the code stays constant-size. Constant code on unbounded input forces loops or recursion — which is exactly why proofs about algorithms are inductive.
  - The course's three goals: solve the problem, prove it correct, argue it is efficient — and *communicate* all three to other humans. The bar: a peer could code it from your description.
- **Mechanisms**
  - Worked example, "do any two people share a birth time?": keep a record; interview people one by one; for each, check if their birthday is already in the record (return the pair if so), else append them; if you finish, return "none".
  - Correctness by induction. Hypothesis: if the first k people contain a match, the algorithm has returned one before interviewing person k+1. Base case k=0 (trivially true; there is nothing to match). Step: either a match already existed among the first k (already returned), or any new match must involve person k+1, and the check against the whole record catches it. At k=n this gives correctness.
  - Efficiency is not wall-clock time (depends on hardware); it is the *count of fundamental operations* as a function of input size n. Input size must be measured honestly: an n×n matrix has size n², a graph has size |V|+|E|.
  - Asymptotic notation: O = upper bound, Ω = lower bound, Θ = tight (both).
  - Common growth classes from best to worst: Θ(1), Θ(log n), Θ(n), Θ(n log n), Θ(n²), Θ(n^c) polynomial, 2^Θ(n) exponential. On a plot to n=1000, log n looks almost flat like a constant; n log n looks like a slightly steeper line; exponential is near-vertical. "Efficient" in this course means polynomial.
  - Machine model: the **word RAM**. Memory is a byte-addressed array of bits; the CPU reads/writes one *word* (w bits, 64 on modern machines) at any address in O(1), and does arithmetic, comparisons, logical and bitwise ops on words in O(1). Word size caps addressable memory: 32-bit words → 2^32 bytes ≈ 4 GB; 64-bit → about 16–18 exabytes. Touching n words necessarily costs Θ(n).
  - High-level language containers (Python list/set/dict) hide a lot of code between you and the machine; their real costs are not obvious until you know how they are built (the next lectures).
- **Decisions & trade-offs**
  - Two strategies for any algorithmic problem: (1) **reduce** to a problem you already know how to solve (store things in a known data structure, sort, or search a graph); (2) **design your own recursive algorithm** using paradigms (divide and conquer, dynamic programming, etc.).
  - The birthday algorithm's cost depends entirely on how "check if in record" is implemented: a list scan makes the whole thing Θ(n²); a hash set makes it expected Θ(n); sorting first gives Θ(n log n) deterministically. (Ku defers this, but it is the point of the example.)
- **Rules of thumb**
  - Before coding, write the problem as a predicate: what makes an output correct? Note when multiple outputs are acceptable.
  - State an invariant ("after processing the first k items, X holds"), prove the base case at 0, and show each step preserves it.
  - Measure input size by what it takes to describe the input (cells, vertices + edges), not by the most convenient variable.
  - Treat log factors as nearly free; treat anything exponential as unusable beyond tiny n.
- **Failure modes / gotchas**
  - Timing code on one machine and calling it "the speed of the algorithm".
  - Assuming a library container operation is O(1) without knowing its implementation.
  - Probabilistic arguments (birthday paradox: collisions become likely once the space is smaller than about n²) are different from a deterministic guarantee; know which one you need.
  - (note: Ku's "Google stores about 10 exabytes" figure is an informal 2020 remark; treat it as illustrative only.)
- **Relevance to Sam**
  - The birthday problem *is* duplicate detection. Deduping millions of GeoNames/OSM rows is "for each record, is something equivalent already in the record?" Exact-key dedup should be a hash set/dict pass (expected linear) or a sort + adjacent-compare pass (n log n, streams well under limited RAM, e.g. DuckDB `ORDER BY`/`GROUP BY`), never an all-pairs scan. Fuzzy matching is harder because "equivalent" is not an equality predicate — which is why blocking (reduce candidates via a hashable key such as geohash cell + normalized name prefix) is the standard trick: it turns fuzzy matching back into many small exact-key groups.
  - Defining "correct output" as a predicate is the right way to specify matching, ranking and booking-flow behaviour before building, and gives you test oracles.
  - Input-size honesty matters for transit graphs: cost is in terms of stops + connections, not just stops.

## Erik Demaine (MIT 6.006) — 2. Data Structures and Dynamic Arrays (https://www.youtube.com/watch?v=CHhwJjR0mZA)
**Separate the interface (what operations you need) from the data structure (how they are implemented); arrays win at random access, linked lists win at cheap edits at the ends, and a dynamic array with geometric resizing gets most of both via amortization.**

- **Mental models / first principles**
  - *Interface* (API / ADT / specification) = what data is stored and what operations mean. *Data structure* = representation + algorithms for those operations. The same interface can be served by many structures, each fast at different operations; you pick by which operations your workload actually calls.
  - Two core interfaces for the course: **sequence** (items in an extrinsic order you impose: x0..x(n-1)) and **set** (items keyed by value, searched by key, maybe kept sorted). Two core implementation tools: **arrays** (contiguous memory) and **pointers** (linked nodes).
  - Static sequence interface: build(X), len, iterate, get_at(i), set_at(i,x). Dynamic sequence adds insert_at / delete_at, plus first/last special cases. Special cases matter because they can be made faster than the general operation; full dynamic sequence in O(1) for everything is provably impossible.
- **Mechanisms**
  - **Static array**: a contiguous run of words; element i lives at address(base)+i, so get/set are O(1) — this is the entire reason arrays exist and depends on the word-RAM's O(1) random access. Build and iterate are Θ(n). Memory-allocation model: allocating n words costs Θ(n) (you must initialise it), which gives the handy fact that space used ≤ time used.
  - Word size must be at least about log n bits so an index/pointer to any of n items fits in one word; theory lets w grow with n (bigger inputs → bigger machines).
  - Static array insert/delete anywhere is Θ(n): shifting items near the front, and even at the end you cannot grow in place (the neighbouring memory may be taken), so you allocate a new array and copy.
  - **Singly linked list**: nodes of (item, next) scattered anywhere in memory; the list is a head pointer (optionally plus length). insert_first/delete_first are O(1) pointer rewiring; get_at(i)/set_at(i) cost Θ(i), worst Θ(n).
  - **Augmentation**: storing extra maintained info (a tail pointer) makes get_last and insert_last O(1). delete_last needs a doubly linked list (prev pointers). Every augmentation must be kept correct on every update.
  - **Dynamic array** (Python's list): relax "array size = n" to "array size = Θ(n), ≥ n". Keep `length` (items in use) and `size` (capacity). insert_last writes into a[length] and increments; only when length == size, allocate a new array of *size × constant factor*, copy, discard the old one.
  - Why multiply, not add: growing by +5 just reallocates every 5 inserts — still Θ(n) per insert. Doubling resizes at n = 1, 2, 4, 8, …; total copy cost is the geometric series 1+2+4+…+n = Θ(n). Geometric series are dominated by their largest term.
  - **Amortized cost**: an operation is T(n) amortized if any sequence of k operations costs ≤ k·T(n). Insert_last on a dynamic array is O(1) amortized even though an individual resize costs Θ(n) — the expensive copy is "charged" to the cheap inserts that preceded it.
  - Summary table: static array get/set O(1), all inserts/deletes Θ(n). Linked list insert/delete_first O(1), everything else Θ(n). Dynamic array get/set O(1), insert/delete_last O(1) amortized, insert/delete_first and _at Θ(n).
- **Decisions & trade-offs**
  - Random access by position, append-heavy → dynamic array. Frequent inserts/removals at the front → linked list or a deque (circular dynamic array). Arbitrary-position inserts plus fast indexing → neither; needs a balanced-tree sequence (covered later in the course).
  - Growth factor is a space/time knob: larger factor → fewer copies but more wasted capacity; any constant > 1 keeps O(1) amortized.
  - Delete_last by just decrementing length leaves capacity Θ(old n); to reclaim space, shrink when the array drops to (say) a quarter full — shrinking at half full can thrash between grow and shrink.
- **Rules of thumb**
  - List the operations and their frequencies first, then choose the structure.
  - Amortized O(1) is fine for throughput but not for hard per-request latency budgets: one insert can pause for Θ(n).
  - If you know the final size, preallocate (build in one go) and skip repeated resizing.
  - Pointer-based structures cost extra memory per item and scatter data in memory (poor cache locality), which theory's word-RAM ignores.
- **Failure modes / gotchas**
  - `list.insert(0, x)` / `list.pop(0)` in Python are Θ(n); use `collections.deque` for queues.
  - Additive growth policies silently make appends quadratic overall.
  - Forgetting to update an augmented field (tail, length) on one code path corrupts the structure.
  - (note: CPython's list grows by roughly 1.125× plus a small constant, not 2×; the asymptotics are the same. Demaine's lecture ends before covering the set interface, which comes in later lectures.)
- **Relevance to Sam**
  - Building multi-million-row datasets: appending to Python lists is fine; repeated `pd.concat` / DataFrame append inside a loop is the "+constant growth" trap (copies everything each time) — collect chunks in a list and concat once, or stream to Parquet/DuckDB.
  - Columnar formats (Arrow/Parquet/NumPy) are static/dynamic arrays: O(1) positional access and cache-friendly scans — the reason vectorised pipelines beat row-by-row object code on a GeoNames-scale table.
  - For BFS frontiers over transit graphs, use a deque (O(1) both ends), not a list popping from the front.
  - Interface-vs-implementation thinking applies to supplier adapters (Viator, RateHawk): define the operation set Trameter needs, then pick or swap implementations behind it.
  - Latency-sensitive paths (autocomplete, booking) should avoid structures with large occasional pauses; preallocate or use structures with worst-case bounds.

## Erik Demaine (MIT 6.006) — 15. Dynamic Programming, Part 1: SRTBOT, Fib, DAGs, Bowling (https://www.youtube.com/watch?v=r4-cftqTcdI)
**Dynamic programming = recursion + memoization over a polynomial set of subproblems whose dependencies form a DAG; design it with the SRTBOT checklist, and cost = sum over subproblems of the non-recursive work.**

- **Mental models / first principles**
  - All algorithm design is recursive at heart: constant-size code must handle arbitrary n, so it must reuse itself. Recursion fits proof by induction.
  - **SRTBOT** — the template for specifying any recursive algorithm:
    - **S**ubproblems: define them in words (what each one *means*), aiming for polynomially many. This is the hard, creative step.
    - **R**elate: a recurrence expressing one subproblem via strictly "smaller" ones.
    - **T**opological order: the dependency graph between subproblems must be acyclic (a DAG), otherwise the recursion loops forever. Usually just a for-loop order.
    - **B**ase cases.
    - **O**riginal problem: how to get the answer from subproblems (often it is one of them; sometimes a combination).
    - **T**ime analysis.
  - **Memoization**: remember and reuse solved subproblems (a "memo" dictionary — direct-access array or hash table). It is the one idea DP adds to plain recursion.
  - DP is **local brute force**: at each subproblem, try every option for one small decision (e.g. what to do with the first item), recurse on what is left, take the best. Trying all options everywhere would be exponential (3×3×3…), but because the remainders collapse onto a small set of shared subproblems, total work is polynomial. It works when the choice for this item does not depend much on far-away choices.
- **Mechanisms**
  - Merge sort in SRTBOT: subproblem S(i,j) = sort A[i:j]; relate by merging S(i,m) and S(m,j); order by increasing j−i; base: empty/size-1; original S(0,n). No repeated subproblems, so memoization buys nothing.
  - **Fibonacci**: naive recursion T(n)=T(n−1)+T(n−2)+O(1) is ≥ F(n) ≈ φⁿ — exponential. With a memo, each of n subproblems is solved once with one addition → O(n) additions. Subtlety: F(n) has Θ(n) bits, so each addition costs ⌈n/w⌉ word ops; true cost Θ(n + n²/w) — still polynomial.
  - **Generic DP time bound**: time ≤ Σ over subproblems of non-recursive work ≤ (#subproblems) × (max work per subproblem). Loose bounds are allowed: memoized merge sort analysed this way gives O(n³) (n² subproblems, linear merge each), a valid but weak bound vs. the true Θ(n log n).
  - **DAG shortest paths as DP**: subproblem δ(s,v) for each v; relate δ(s,v) = min over incoming edges (u,v) of δ(s,u)+w(u,v), with ∞ if none; base δ(s,s)=0; topological order = the DAG's. Work = Σ in-degree + 1 = O(V+E). This is DAG relaxation run backwards (pull from predecessors instead of push to successors).
  - Top-down memoized recursion *is* a DFS over the subproblem graph (the memo is the "visited" set), so it computes a topological order for free.
  - **Subproblem design for sequence inputs**: prefixes x[:i] (Θ(n)), suffixes x[i:] (Θ(n)), substrings x[i:j] (Θ(n²)). Never subsequences — there are 2ⁿ. Prefer prefixes/suffixes; escalate to substrings only if needed. With suffixes, decide about the *first* item; with prefixes, the *last*; with substrings, possibly any item in the middle (splitting into two substrings).
  - **Bowling example**: pins in a line with values vᵢ (can be negative). Hitting one pin scores vᵢ; hitting adjacent pair i,i+1 scores vᵢ·vᵢ₊₁; you may skip pins. B(i) = best score on suffix i..n−1. B(i) = max(B(i+1) [skip], B(i+1)+vᵢ [hit alone], B(i+2)+vᵢvᵢ₊₁ [hit pair, if i<n−1]). Base B(n)=0; answer B(0); order i = n down to 0; O(1) work × n subproblems = O(n).
  - **Bottom-up DP**: write base case as assignment, loop over the topological order, apply the relation, return the original. No recursion overhead or stack-depth risk; Demaine's preferred way to implement.
- **Decisions & trade-offs**
  - Top-down memo: easy to write straight from the recurrence, only computes reachable subproblems; costs function-call overhead and recursion depth limits (Python's default ~1000).
  - Bottom-up: fastest, enables space-saving (keep only the last few rows), but you must know an explicit order and it computes all subproblems.
  - Combine choices with max/min for optimisation, OR/AND for feasibility, sum for counting.
- **Rules of thumb**
  - Always state in words what each subproblem returns before writing the recurrence — the most common mistake is skipping this.
  - Ask: "what single feature of the optimal solution, if I knew it, would reduce this to a smaller subproblem?" Then brute-force that feature's (few) possible values.
  - Polynomial #subproblems × polynomial work each ⇒ polynomial algorithm; optimise later.
  - Test the subproblem choice by whether a clean recurrence falls out; if not, add a parameter (constraint) to the subproblem.
- **Failure modes / gotchas**
  - Recursion over overlapping subproblems without a memo → exponential blow-up (naive Fibonacci).
  - Cyclic subproblem dependencies → infinite recursion; you need a proof of acyclicity.
  - Forgetting boundary conditions inside the relation (the pair option needs i+1 to exist).
  - Assuming arithmetic is O(1) when numbers grow beyond a machine word.
- **Relevance to Sam**
  - Transit/route networks that are time-expanded (each node = stop at a time) are DAGs, so earliest-arrival/cheapest-itinerary is DAG-shortest-path DP in O(V+E) — the basis of CSA/RAPTOR-style journey planners on GTFS.
  - Segmenting sequences (splitting a trip into days, chunking an article for Drive Button placements, choosing which adjacent records to merge in a sorted block) are "decide about the first item" suffix DPs like bowling.
  - Use `functools.lru_cache`/`cache` for quick top-down prototypes; convert to bottom-up loops (or NumPy vectorised rows) for production-scale data.

## Erik Demaine (MIT 6.006) — 16. Dynamic Programming, Part 2: LCS, LIS, Coins (https://www.youtube.com/watch?v=KLBCUx1is2c)
**Three new DP moves: multiply subproblem spaces for multiple inputs (LCS), add a constraint to the subproblem when the recurrence is not expressible (LIS), and expand the subproblem with extra state such as whose turn it is (coin game); recover the actual solution with parent pointers.**

- **Mental models / first principles**
  - Review of the method: pick subproblems (prefix/suffix/substring for sequences), find a *question* about the solution whose answer reduces to smaller subproblems, brute-force the (polynomially many) answers, combine with max/min. Running time ≤ #subproblems × non-recursive work per subproblem (+ cost of assembling the original answer).
  - **Multiple inputs → product of subproblem spaces.** Two sequences A, B: subproblems are pairs (suffix of A, suffix of B), |A|·|B| of them. A constant number of sequences stays polynomial; n sequences would be n^n — general multi-sequence LCS likely has no polynomial algorithm.
  - **Subproblem constraint**: if the natural subproblem does not give you enough information to write the relation, strengthen it ("the best solution that *starts with item i*"), then recover the unconstrained answer by brute-forcing over the constraint at the end.
  - **Subproblem expansion**: if the problem changes shape after a move (it becomes the opponent's turn), add a parameter to the subproblem to cover the new shape. More subproblems are fine as long as the count stays polynomial.
  - Many DPs are shortest/longest path in the subproblem DAG; writing the DP directly is simpler than building the graph and running a generic algorithm — but the equivalence is a useful sanity check. (Fibonacci is a DP that is not a shortest-path problem.)
- **Mechanisms**
  - **Longest Common Subsequence** (subsequence = any subset of positions, order kept; e.g. "hieroglyphology" vs "Michelangelo" → "hello"). L(i,j) = LCS length of A[i:] and B[j:], with i ∈ 0..|A|, j ∈ 0..|B| (include empty suffixes for easy bases).
    - If A[i] = B[j]: L(i,j) = 1 + L(i+1,j+1) — no choice needed; exchange argument: some optimal solution matches these two first letters (if either were unmatched or matched elsewhere, re-pair them without losing length).
    - Else: at least one of them is not in the LCS; try both: max(L(i+1,j), L(i,j+1)).
    - Base: L(|A|,j) = L(i,|B|) = 0. Order: decreasing i and j. Answer L(0,0). Time Θ(|A|·|B|).
    - The table is a grid DAG; diagonal edges are matches. Following **parent pointers** (which option produced the max) from (0,0) to a base case reconstructs the subsequence itself (e.g. "their" vs "habit" → "HI", length 2). Equivalent to a DAG shortest path with weight −1 on diagonals.
  - **Longest Increasing Subsequence** (e.g. "carbohydrate" → "abort"; "empathy" → "empty").
    - Naive L(i) = LIS of A[i:] fails: you cannot check "increasing" without knowing where the rest of the solution starts.
    - Constrained: L(i) = length of the longest increasing subsequence of A[i:] that *starts with A[i]*. Relation: L(i) = 1 + max{ L(j) : i < j < n, A[i] < A[j] } (empty max = 0). Use ≤ for non-strict. Base L(n)=0 conceptually; order i from n down to 0.
    - Original: max over all i of L(i). Time: n subproblems × Θ(n) choices = Θ(n²). The DAG is "edge from each letter to every later, larger letter"; LIS = longest path; parent pointers give the sequence.
  - **Alternating coin game**: coins v0..v(n−1) in a row; two players alternately take the leftmost or rightmost coin; maximise my total. Example 5,10,100,25: taking 25 first loses the 100; taking 5 first guarantees 105 vs 35.
    - Removing from both ends ⇒ **substrings** (if you need both prefixes and suffixes, you need substrings). x(i,j,p) = max value *I* get from coins i..j if player p moves first.
    - x(i,j,me) = max( v_i + x(i+1,j,you), v_j + x(i,j−1,you) ).
    - x(i,j,you) = min( x(i+1,j,me), x(i,j−1,me) ) — the opponent's move adds nothing to my score and, in a zero-sum game, is assumed adversarial, so take the min.
    - Base x(i,i,me)=v_i, x(i,i,you)=0. Order: increasing j−i. Answer x(0,n−1,me). Θ(n²) subproblems × O(1) = Θ(n²).
- **Decisions & trade-offs**
  - Prefix/suffix first (linear count); substrings only when the process consumes from both ends or splits in the middle (quadratic count).
  - Doubling the state (me/you) to get a clean recurrence is cheap; the alternative zero-sum formulation without it is messier.
  - LIS has a known O(n log n) method (patience sorting / binary search over tails) — Demaine mentions faster versions are possible with augmented data structures; the quadratic DP is the teaching version.
- **Rules of thumb**
  - Store, for each subproblem, which choice won (parent pointer); reconstruct the solution by walking back — almost every DP should return the solution, not just its score.
  - When stuck writing a relation, ask "what do I wish I knew about the subproblem's solution?" and make that part of the subproblem.
  - In adversarial settings: max on your move, min on theirs (minimax).
  - Include empty prefixes/suffixes as subproblems; base cases become trivial.
- **Failure modes / gotchas**
  - An unconstrained LIS recurrence silently produces non-increasing answers — the bug is in the subproblem definition, not the code.
  - Allowing j ≥ i (instead of j > i) in a "next item" brute force creates a self-loop → infinite recursion.
  - Quadratic memory for LCS on long strings: if only the length is needed, keep two rows (O(min(|A|,|B|)) memory); to also recover the alignment in linear space, use Hirschberg's divide-and-conquer.
  - (note: for real string similarity, edit distance — mentioned as LCS's cousin — is usually what you want; plain LCS ignores substitutions.)
- **Relevance to Sam**
  - Fuzzy name matching for place dedup (GeoNames vs OSM vs supplier names like "Lagos Murtala Muhammed Intl" vs "Murtala Mohammed International Airport") rests on LCS/edit-distance-style DPs (Levenshtein, Jaro-Winkler, token-based variants). They are O(|a|·|b|) per pair, so they must run only on candidate pairs produced by blocking — never all-pairs over millions of rows. Use optimised libraries (RapidFuzz) rather than Python loops.
  - Parent-pointer reconstruction gives explainable matches ("these tokens aligned"), useful for review queues.
  - LIS-style "longest consistent chain" appears in aligning GTFS stop sequences or matching route variants; sequence alignment DPs also apply to comparing trip itineraries.
  - Minimax thinking is a good frame for adversarial product risks (fraud, scraping) though not a literal DP there.

## Abdul Bari — 1. Introduction to Algorithms (https://www.youtube.com/watch?v=0IAPZzGSbME)
**An algorithm is the design-time, machine-independent description of a solution, written by someone who understands the domain and then analysed; a program is its implementation-time, platform-specific realisation, which is tested.** (Short, introductory video — about 9k characters, mostly course framing; notes scaled accordingly.)

- **Mental models / first principles**
  - Both algorithms and programs are step-by-step procedures for a computational problem; the difference is *when* and *how* they are used in the software lifecycle.
  - Engineering analogy: in physical construction you design thoroughly before building, because trial-and-error is ruinously expensive. Software makes rewriting feel free, which tempts people to skip design and waste time on throwaway code. Algorithms are the design artefact.
- **Mechanisms — algorithm vs. program (his comparison)**
  - *Phase*: algorithm = design phase; program = implementation phase.
  - *Author*: algorithm = someone with domain knowledge of the problem (an accountant for accounting software, hospital staff for a hospital system) — possibly the programmer if they have that knowledge; program = programmer.
  - *Language*: algorithm = any notation readers on the team understand (plain English-like steps, maths notation; Bari uses C-like syntax because most graduates know C); program = a real programming language (C, C++, Java, Python).
  - *Dependence*: algorithm is independent of hardware and OS; program depends on both (and on environment details).
  - *Evaluation*: algorithms are **analysed** (is it correct, how much time and space does it need?); programs are **tested** (run and check).
- **Decisions & trade-offs**
  - Pseudocode notation is a communication choice: pick what the whole team (designers and implementers) can read unambiguously.
  - Analysis before implementation lets you compare candidate approaches cheaply; testing after implementation catches what analysis abstracts away (constants, platform behaviour).
- **Rules of thumb**
  - Write the algorithm in plain steps before coding; get it reviewed by someone who knows the domain.
  - Analyse time and space at design time; test at implementation time — you need both.
  - Keep the design free of platform details so it survives a change of language, library or infrastructure.
- **Failure modes / gotchas**
  - Trial-and-error programming without a design: lots of discarded code and no clear idea what you are building.
  - Letting a programmer without domain understanding define the solution logic.
  - (note: the "algorithms are analysed, programs are tested" split is a teaching simplification; in practice you also benchmark implementations and property-test algorithms. Also, in 2026, AI coding tools make the "rewriting is cheap" trap stronger, so the design-first discipline matters more, not less.)
- **Relevance to Sam**
  - Sam builds largely by directing AI. The algorithm-first habit translates directly: write the matching/dedup/ranking procedure as plain steps plus its expected complexity (e.g. "block by geohash-6 + name prefix, compare pairs within block with Jaro-Winkler, union-find to cluster — O(n · avg block size)") *before* asking an AI to code it, then test the produced program against that spec.
  - Domain knowledge belongs in the algorithm: travel-specific rules (a city and its airport are different entities; transliterations; alternate names) should be specified at design time, not discovered by debugging.

## William Fiset — Overview of algorithms in Graph Theory (https://www.youtube.com/watch?v=87X57ldq1ok)
**Most graph problems you meet are a known problem in disguise — shortest path, connectivity, negative cycles, SCCs, TSP, bridges/articulation points, MST, max flow — so first recognise which one, then pick its standard algorithm and a representation that fits the graph.** (Short survey video, ~8k characters.)

- **Mental models / first principles**
  - Reduction is the main skill: map the product question onto a famous graph problem (or a variant), then reuse its solution.
  - Before choosing an algorithm, answer four modelling questions: directed or undirected? weighted or unweighted? sparse or dense? which representation — adjacency matrix, adjacency list, edge list, or something else?
- **Mechanisms — the catalogue**
  - **Shortest path** (weighted graph, A→B minimal total cost; e.g. a road network): BFS for unweighted; Dijkstra (non-negative weights); Bellman-Ford (handles negative weights); A* (heuristic-guided); and others.
  - **Connectivity** (can A reach B at all, cost irrelevant): union-find, or a plain DFS/BFS.
  - **Negative cycles** in directed graphs: a cycle whose weights sum below zero makes "shortest path" undefined — you can loop forever getting cheaper. Detect with Bellman-Ford or Floyd-Warshall. Useful case: currency arbitrage — inconsistent exchange rates let you cycle through currencies and end with more than you started.
  - **Strongly connected components** (directed analogue of connected components: maximal sets where every vertex reaches every other): usually an intermediate step; Tarjan's algorithm is the elegant standard.
  - **Travelling salesperson** (visit every city once, return home, minimum cost): NP-hard. Options: Held-Karp DP (exact, exponential), branch and bound, or approximations/heuristics such as ant colony optimisation.
  - **Bridges** (edges whose removal increases the number of connected components) and **articulation points** (vertices with the same property): reveal weak points, bottlenecks, single points of failure in a network.
  - **Minimum spanning tree**: subset of edges connecting all vertices, no cycles, minimum total weight. All MSTs of a graph share the same total cost but may differ in edges. Uses: least-cost network design, circuit design, transport networks, and as a building block of approximation algorithms. Algorithms: Kruskal, Prim, Borůvka.
  - **Maximum flow** on a flow network (edge weights = capacities: cars per road, pipe volume, boats on a river): how much can be pushed from source to sink with unlimited supply? The answer identifies the bottleneck edges worth upgrading.
- **Decisions & trade-offs**
  - Unweighted → BFS (linear) beats Dijkstra; non-negative weights → Dijkstra; negative weights → Bellman-Ford (slower, but detects negative cycles); all-pairs on small dense graphs → Floyd-Warshall; a good admissible heuristic (e.g. straight-line distance) → A*.
  - Connectivity that changes by adding edges over time → union-find (near-constant per operation); one-off query → BFS/DFS.
  - NP-hard problems: accept exact exponential for tiny n (Held-Karp feasible to roughly 20 nodes), otherwise heuristics/approximations.
  - Dense graphs → adjacency matrix (O(1) edge lookup, O(V²) memory); sparse graphs (almost all real-world ones) → adjacency lists.
- **Rules of thumb**
  - Name the problem before writing code; most "new" graph problems are variants.
  - Check for negative weights before trusting Dijkstra.
  - Run bridge/articulation-point analysis to find single points of failure.
  - Use max-flow/min-cut thinking to find capacity bottlenecks.
- **Failure modes / gotchas**
  - Dijkstra silently returns wrong answers with negative edges.
  - Negative cycles make shortest paths undefined; detect them first.
  - Treating an NP-hard problem as if an exact fast solution must exist.
  - (note: the survey omits topological sort/DAG shortest paths, bipartite matching and Hungarian assignment, and modern transit routing algorithms such as RAPTOR/CSA and contraction hierarchies, which matter in practice. Arbitrage via negative cycles is real in theory, but fees and latency usually eliminate it in practice.)
- **Relevance to Sam**
  - **Transit/GTFS routing**: stops+trips form a time-dependent directed graph; plain Dijkstra on a static stop graph is wrong for timetables. Use time-expanded DAGs or RAPTOR/CSA; for road distance use Dijkstra/A* with contraction hierarchies (OSRM, Valhalla, GraphHopper).
  - **Dedup clustering**: once candidate match pairs are scored, treat records as nodes and accepted matches as edges; connected components via union-find yield entity clusters. Watch out for "bridge" edges — one bad match joining two big clusters (chaining) — and inspect bridges or apply cluster-size limits.
  - **Ferry/transit network health**: articulation points and bridges show which terminals or links are single points of failure; SCCs reveal parts of a directed network you can enter but not leave (data errors or one-way services).
  - **Multi-city trip planning** for Trameter is a TSP/orienteering variant: use heuristics (nearest-neighbour + 2-opt) or OR-Tools, not exact search, beyond a handful of stops.
  - **Tereka**: cycles between money "cups" or transfers can be modelled as a directed graph; cycle detection flags circular flows.
