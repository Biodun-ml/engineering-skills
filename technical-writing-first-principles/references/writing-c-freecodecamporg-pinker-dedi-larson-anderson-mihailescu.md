# writing-c — cross-cutting principles

1. **Write for a reader who lacks something, and name the decision they must make.** Technical writing is expert-to-non-expert (freeCodeCamp); decision-facing writing must make evaluation fast — ask "what decision am I helping someone make?" (Dedi). Applies to READMEs ("is this worth my time?"), runbooks ("is this safe?"), RFCs and grants.
2. **The curse of knowledge is the main cause of bad technical prose.** Experts can't simulate not knowing; imagining the reader isn't enough — test drafts on a real cold reader, or on yourself after time has passed, and revise for that reader (Pinker). An informed non-expert editor catches hidden assumptions, jargon and redundancy (Dedi).
3. **Lead with the answer.** "Don't build me a clock, tell me what time it is" (Abramson via Pinker talk); executive summary = why / how / what found (freeCodeCamp); first impressions filter everything a reviewer reads after (Dedi); PR/FAQ opens with the outcome (Anderson/Amazon).
4. **Classic style: show the reader the thing, not your activity of studying it.** Cut apology paragraphs, reflexive hedges, scare quotes, clichés, metaconcepts (approach, level, framework) and zombie nouns; restore agents doing actions (Pinker).
5. **Concrete beats abstract — and is more rigorous.** A concrete description lets the reader check the inference ("taps on wrist, elbow, shoulder" vs "stimulus"); consequence-first wording saves lives ("a generator indoors can kill you in minutes") (Pinker). Make definitions concrete with class, form, examples, contrasts (freeCodeCamp).
6. **Define terms precisely and non-circularly: term + narrowest class + distinguishing traits** (freeCodeCamp). Crucial for domain glossaries and data models.
7. **Instructions: numbered, one action per step, imperative mood, warnings placed immediately before the risky step**, graded by severity (note/caution/warning/danger) (freeCodeCamp).
8. **In decision documents, explain → compare → justify; structure is the argument.** Features only count when tied to value in a context ("discriminators"); use contrast diagrams (current vs proposed) to aid understanding and comparison tables to aid judgment; invisible innovation scores as "incremental" (Dedi).
9. **Clarity comes from cutting, and from limits.** Remove what doesn't support the decision even if it's good (Dedi); digital text has no length limit so impose a budget (Abramson); Amazon caps memos at six pages (Anderson).
10. **Strategy = honest diagnosis + practical approach that names its trade-offs.** No trade-off, no strategy; diagnoses don't transfer between companies; the goal is clarity about what's expected/tolerated, not making everyone happy (Larson, building on Rumelt).
11. **Write down the strategy you already have.** Unwritten strategy can't be found, debated, updated or enforced; exceptions must be granted in writing; "write five design docs, synthesise a narrow strategy; five narrow → one broad" works without a mandate (Larson).
12. **Building buy-in is the work, not the document.** Share as a draft, debug feedback instead of fighting it, write what the authority will actually enforce, frame as a low-risk experiment (Larson).
13. **Narrative memos beat slides for consequential decisions — and become the baseline for learning.** Prose forces complete reasoning; read silently together; revisit the memo's assumptions when results disappoint (Anderson/Amazon).
14. **Blameless means analysing the system, not the person.** Blame is objectively distributed (author, reviewers, tests, deploy process) and practically useless ("be more careful" isn't actionable) (Mihailescu); blamelessness is not the same as psychological safety — "I messed up" still centres the individual (Osman).
15. **Contributing factors, not a single root cause.** Five whys prunes to one chain and different groups reach different "root causes" (Leveson via Osman); include "where did we get lucky?" and "how did we detect it?" (Mihailescu).
16. **Postmortems are for learning, written as stories people want to read.** Incidents are unplanned investments (Allspaw); interview responders one-on-one, read their accounts back to the group, record actions already taken, and publish a searchable, tagged library (Osman).
17. **Humans are the source of resilience; documentation spreads their adaptive knowledge** ("that dashboard is always wrong") (Osman) — the same reason written strategy and incident lore matter for new hires (Larson).
18. **Clarity signals competence; obscurity backfires.** Gratuitous big words lower readers' judgement of the writer; reviewers and grant panels are put in a bad mood by turgid prose (Pinker); state limitations and gaps honestly, with how you cover them (freeCodeCamp, Dedi).

---

## freeCodeCamp.org (course by an Indian engineering-college business-communication lecturer, "Tal Talks") — Technical Writing Course for Beginners (https://www.youtube.com/watch?v=vT5pcc30Ffw)
**Technical writing is expert knowledge packaged for an information-deficient reader; every structural rule (definitions, notices, imperative steps, executive summary) exists to cut that reader's effort.**

- Mental models / first principles
  - "Technical" comes from the Greek *techne* (craft/skill), not "technology": any domain with specialist skill (cooking, finance, medicine) produces technical writing. A cookbook qualifies: an expert writes for non-experts.
  - Definition: audience-centred communication giving easy access to information. The reader arrives because they lack something (laptop won't boot, they search); the writer is the information-rich party.
  - Two golden rules: (1) keep language level very easy (she says a ~10-year-old should follow it); (2) pitch the *amount and depth* of information to the end user — a user manual (lay person), a repair manual (technician), a developer guide (programmer) cover the same product at different depths.
  - "Report" from Latin *re* + *portare*, "carry back": a report brings back information only the writer has. Compiling things the reader could find online is not reporting. Useful test for any memo: what does the reader learn here that they could not get elsewhere?
- Mechanisms
  - **Formal definition = term + class + distinguishing characteristics.** "A hydrometer [term] is an instrument [class] for measuring the specific gravity of liquids [characteristics]." Rule: never reuse the term or its root in the definition ("a resistor resists" → "opposes"; "a calculator calculates" → "performs mathematical operations quickly"). Circular definitions explain nothing.
  - **Class words carry meaning.** She gives a taxonomy: tool (handheld, no moving parts), instrument (measures/records, calibrated), apparatus (assembled lab set-up), machine (mechanical, interacting parts, converts energy), mechanism (manually operated, levers), engine (subset of machines, heat→motion), appliance (electric, labour-saving, domestic), gadget (portable, chip-enabled, luxury), and "device" only as a last resort with a qualifier. Digital: hardware, software, application (subset of software for end users), virtual platform, cloud. The principle generalises: pick the narrowest correct class so the reader's existing schema does the work. (note: her "virtual platform = Zoom/Google Classroom" and "cloud = a server/storage" are loose, lay definitions; don't reuse them in engineering docs.)
  - **Seven ways to make a definition concrete:** assign a class; describe form/look (distinguishes a bulb from a tube light); give etymology; go general→specific (thermometer → clinical vs resistance types, with ranges); swap jargon for synonyms (say "chest pain and shortness of breath", not only "angina"); compare/contrast ("whereas"); give examples ("like").
  - **Object description in four parts:** definition → labelled, numbered diagram read in a consistent direction → each component (what it is, what it does, normal ranges e.g. pulse 60–100 bpm, SpO2 95–100%) → how it works (oximeter: red + infrared light through the finger; absorbed fraction gives saturation).
  - **Special notices, four levels:** Note (tip; ignoring it costs time) – blue; Caution (damage to equipment or data) – yellow; Warning (minor injury) – orange; Danger (serious/fatal injury) – red, in caps. Place each notice exactly *before* the step where it matters, not in a dos-and-don'ts list at the end; make it visually distinct; use consistent colour. (note: real standards such as ANSI Z535 / ISO 3864 use different colour conventions — e.g. Warning is usually orange and Caution yellow, matching her, but Notice/Note is often blue without a hazard symbol; check the standard your domain uses.)
  - **Instructions:** short sentences, one action each, numbered, logical order, paired with images, headings for task groups, notices inline, and **imperative mood**. She walks the ladder: impersonal passive ("the casting is removed by the operator") → indirect third person → direct "you remove" → imperative "Remove the casting". Imperative wins because the reader already knows they are the subject.
  - **Process description** = definition + materials list + numbered imperative steps with diagrams + notices placed before the risky step (lamination: Warning about hot rollers sits right before "feed the sheet").
  - **Reports classified by function:** informational (facts only: "5 pizza shops in area A"), examinational (facts + analysis: "they are only breaking even"), analytical (facts + analysis + recommendation: "open in area B instead"). Also by period (periodic vs one-off), formality, length (memo, letter, short ~4–5 pp, long/book 20–150 pp), and reader-writer relationship (internal administrative, external professional, public independent).
  - **Long report anatomy (burger):** front matter (title fly, title page with audience/authors/date, TOC, list of illustrations if >10, executive summary) / main body / back matter. Main body: Introduction with fixed subsections (origin, purpose, scope, research question + hypothesis, limitations, background, sources and methods) → topic chapters funnelling general→specific → findings (one question/graph/inference per page) → summary and conclusion. Tables captioned above, figures below; numbering by chapter (Fig 2.3); title case for headings.
  - **Executive summary = one paragraph answering Why, How, What-found.** Written for a busy manager reading 10–15 reports a day; it is the whole report in a nutshell, unlike the end summary which only restates findings. Conclusion = answer to the research question / verdict on the hypothesis.
- Decisions & trade-offs
  - Depth vs audience: one product may need several documents at different depths rather than one compromise doc.
  - Rigid templates (fixed intro headings) trade creativity for scannability and completeness; she insists on them. For engineering docs the analogous fixed sections (Context, Goals, Non-goals, Alternatives) earn the same benefit.
  - Her report style prescribes third-person, no personal pronouns — an academic convention; most modern engineering writing (Google style guide, design docs) prefers active voice and "we". Treat this as context-specific. (note)
- Rules of thumb / checklist
  - Define every key term as term+class+differentia; no circularity.
  - Name the reader and pick the depth before writing.
  - One action per numbered imperative step; warnings immediately before the dangerous step.
  - State limitations explicitly (sample size, self-report bias, time).
  - Executive summary first: why / how / what found, readable alone.
  - Decide which report type you are writing: facts, facts+analysis, or facts+analysis+recommendation — and say so.
- Failure modes / gotchas
  - Circular definitions; vague class words ("device"); notices placed after the point of harm; passive, roundabout instructions; "reports" that just compile public information; executive summaries that tease instead of stating findings; small/biased samples (her own example: 1,000 English-literate Google-form respondents, generalised to "India" — she lists this as a limitation, a good model of honesty).
- Relevance to Sam
  - Trameter/Tereka glossaries and API docs: define domain terms (e.g. "destination", "place", "terminal", "cup") as term+class+differentia, non-circularly; this matters for the GeoNames/OSM/GTFS data where "place" vs "locality" vs "admin area" confusion causes bugs.
  - README/how-to and runbooks: numbered imperative steps with Caution/Warning callouts before destructive commands (dropping tables, re-running a backfill on 6M rows, sending live bookings to a supplier).
  - Strategy memos, grant applications and analyses: label them as analytical (recommendation-bearing) and lead with a Why/How/What-found executive summary; for Riselist client reports, move from informational ("views") to examinational ("why") to analytical ("what to do next").
  - Skill files: the "seven ways to concretise" list is a good checklist when a skill's description is too abstract — add examples, contrasts and the narrowest class word.

## Steven Pinker (with Jill Abramson; Harvard HILT) — Mastering Style: The Learning and Teaching of Writing (https://www.youtube.com/watch?v=cYhjo5O-nfg)
**Bad writing is mostly not malice or "the internet" but the curse of knowledge; the cure is classic style (prose as a window the writer points the reader through) plus testing drafts on real readers.**

- Mental models / first principles
  - Speech is instinctive; writing is not (Darwin). The reader is absent: they cannot interrupt, frown or ask "what do you mean?", so the writer must simulate them. Writing is therefore pretence plus craft.
  - Rejected theories: (a) deliberate obfuscation ("needs more gibberish") — true of some, but honest experts with nothing to hide also write badly; (b) "digital media ruined language" — complaints about graduates' illiteracy appear in 1961, 1917, 1785. Bad prose is perennial.
  - **Classic style** (Thomas & Turner, *Clear and Simple as the Truth*): the writer has seen something the reader hasn't, positions the reader to see it themselves; writer and reader are equals; the register is conversation; the goal is to show objective reality. Contrast with "self-conscious/postmodern" style, whose hidden aim is to avoid looking naive about one's own method — the dominant academic mode.
  - **Curse of knowledge**: once you know something you cannot simulate not knowing it (false-belief test: child who saw ribbons in the candy box predicts another child will say "ribbons" and even misremembers their own earlier belief). Adults: experts underestimate how long novices take to learn a phone. This is Pinker's chief cause of opaque writing: unexplained jargon, skipped "obvious" steps, missing concrete detail — even when writing for peers.
  - Graduate-school decline: undergraduates write to explain; grad students write to prove guild membership, so prose turns self-conscious, meta, hedged. Same risk for engineers writing to look senior.
  - Legalese has one legitimate excuse: its reader is adversarial, so ordinary conversational charity (Gricean cooperation) cannot be assumed — every gap will be exploited. But much of it is still padding.
  - Plain style vs classic style: plain only values clarity; classic adds wit and surprise that reward the reader's effort (Margalit Fox's obituary line about Helen Gurley Brown being 90 "but parts of her were much younger").
- Mechanisms (the concrete edits)
  - **Write about the subject, not the activity of studying it.** Bad: "In recent years an increasing number of researchers have turned their attention to…". Good: state the phenomenon and the question ("Children learn language without lessons. How?").
  - **Cut the apology paragraph** ("this is extremely complex, definitions are hard, more research is needed") — deletable as a block with zero content loss.
  - **Cut compulsive hedges** (somewhat, fairly, relatively, apparently, presumably, virtually) and scare quotes. "CYA" vs "So sue me": better clear and possibly wrong than "not even wrong". Rely on the reader to read generalisations charitably ("Americans are getting fatter" = on average).
  - **Avoid clichés** — they switch off the reader's visual imagination or produce mixed metaphors ("renaissance man drilling down while pushing the envelope").
  - **Avoid metaconcepts**: approach, framework, level, model, perspective, process, strategy, context, issue, role. "On an aspirational level a strategy may be valuable" → "it may be worth aspiring to".
  - **Kill zombie nouns** (nominalisations, Helen Sword's term): "make an appearance", "there is not any anticipation there will be a cancellation" → "we don't expect to cancel". Restore agents doing actions to objects. "Participants read assertions whose veracity was confirmed or denied by the subsequent presentation of an assessment word" → "people saw sentences, each followed by TRUE or FALSE."
  - **Be concrete**: "stimulus… ultimately perceived" vs "three taps on the wrist, elbow, shoulder feel like a rabbit hopping up the arm". The concrete version is *more* scientific because the reader can check the inference and think of alternative explanations.
  - **Life-and-death case**: generator warning "mild exposure to CO can result in accumulated damage…" was ignored; rewriting as "Using a generator indoors can kill you in minutes" reduced deaths. Concrete, agentive, consequence-first.
  - Abbreviations/jargon: the "joke number 37" story — codes only work for people who share the context.
  - Evidence Pinker cites: gratuitous big words make readers judge the writer *less* intelligent; Helen Sword found ~15% of articles in every field well-written, so good academic prose is possible everywhere.
- Decisions & trade-offs
  - Clarity vs hedging: hedge where uncertainty is real and decision-relevant (state it once, quantified), not as reflex.
  - Plain vs classic: plain style for instructions, runbooks, warnings; classic flourishes for essays, pitches, blog posts where delight keeps the reader going.
  - Adversarial readers (contracts, SLAs, terms of service, API contracts) justify more explicitness and defined terms than cooperative ones.
- Rules of thumb / checklist
  - Imagining the reader is necessary but insufficient — we are bad at modelling others' knowledge. **Get a real reader** to read the draft; or let time pass until the draft is unfamiliar and reread it yourself; then revise several times purely for the reader's understanding.
  - Abramson (ex-NYT executive editor): "Don't build me a clock, just tell me what time it is" — lead with the answer. Show, don't tell: support each authoritative claim with specific reported examples; her rough ratio is ~10% claim, ~90% vivid evidence.
  - Watch for "robo-writing" — reflexive stock phrases ("the stakes are high").
  - Digital has no length limit (print had ~900–1,200 words per story); without a hard budget, repetition creeps in. Impose your own word budget and edit with a blade.
  - Never let the reader feel lost: lead them step by step ("a walk of revelation"); at any point they can quit.
  - Build taste: when a sentence delights you, stop and reverse-engineer it (George Miller: "Wars are noisy. Armies must communicate.").
  - "Literally" used figuratively isn't a grammatical sin, but precise use adds sparkle; distinguish real errors from mere polish.
- Failure modes / gotchas
  - Writing to sound credible rather than to show; meta-talk about the doc ("This document aims to explore…"); stacked qualifications; jargon assumed shared; abstractions where an example would let the reader verify; padding when there is no length constraint.
- Relevance to Sam
  - Design docs/RFCs for Trameter: open with the problem in the world ("Users searching 'Lagos' get 14 duplicate places") not "This RFC explores the matching approach…". Replace metaconcepts ("leverage a hybrid strategy at the matching level") with agents and actions ("the matcher compares name tokens, then distance").
  - Postmortems and incident notes: concrete, consequence-first sentences like the CO sticker ("Running backfill X on prod deletes bookings").
  - Grant applications and pitches (Tereka, Riselist): reviewers penalise turgid prose; lead with the time ("we need $X to do Y by Z"), then evidence-heavy body; cut the apology/hedge paragraphs.
  - Skill files and READMEs written by Claude for Sam: run a "zombie noun / hedge / metaconcept" pass; test the draft on a cold reader (a fresh Claude session or a teammate like Pere) — the practical fix for the curse of knowledge in a 1-person or small team.
  - Substack/Biodun's View: classic style (wit, surprise) is appropriate there; plain style for docs.

## Mary Elise Dedi (Kitware; Write the Docs Portland 2026) — Documentation Thinking Beyond the Docs: Lessons from Decision-Facing Technical Writing (https://www.youtube.com/watch?v=Uof8UE5jfhU)
**When the reader must decide (fund, adopt, try, trust), explanation must become justification: design the document for fast evaluation — visible differentiation, explicit claims, and ruthless cutting of anything that doesn't support the decision.**

- Mental models / first principles
  - Context: 25 years of software docs (GE, Bank of America, Pitney Bowes/MapInfo GIS), then 7 years writing federal R&D proposals (NIH, NASA, DoE) at Kitware, an employee-owned open-source toolkit company. Grants fund the open-source core; customisation/support is the business.
  - Shift: users read docs to *understand*; reviewers read proposals to *judge*. Even ordinary docs contain decision moments (do I trust this, is this the right step, is it worth my time), but in proposals deciding is constant and there's no second pass.
  - Reviewer reality: dozens of dense proposals, on top of a day job, under time pressure. If something's unclear they *can* figure it out but won't bother. They don't read linearly — they compare the same section across ~15 proposals (e.g. all data-management plans), form a first impression, and filter everything after through it. If the core idea isn't clear early, you rarely recover.
  - Progression: **explain → compare → justify.** In docs, structure organises; in decision documents, structure *is the argument* — it dictates what is noticed first, what matters most, what is compared.
  - Clarity redefined: not "readable" but "interpretable fast enough to make a decision". "Correct vs helpful" (host's framing): information can be right and still not get the reader to a decision.
- Mechanisms
  - **Reviewer scoring**: multi-dimensional (impact, feasibility, innovation) on tight scales. Rejection feedback is terse: "not sufficiently innovative", "unclear differentiation", "incremental", or just "not transformative". Real innovation that the reader can't see in a few minutes scores as incremental — and incremental doesn't get funded.
  - **Diagrams**: the concept diagram drives the technical narrative. Failing version: technically accurate, everything present, nothing stands out, no entry point, no flow, unexplained colour coding (green vs purple boxes), caption doing the heavy lifting. Better version: obvious start, intentional flow, and **contrast** — current broken workflow on top, proposed workflow below — so the reader's question shifts from "what does this mean?" to "is this better and why?". Understanding must come before evaluation; if understanding is hard, evaluation doesn't happen or goes wrong.
  - **Discriminators** (proposal jargon): a capability that matters *in the decision* — what makes you meaningfully different, not just what you do. Features become discriminators only when tied to value in a context. "Higher accuracy" is not one; "holds accuracy in scenario X where competing models break down, so the output can be trusted in the field" is.
  - **Tables over paragraphs for differentiation**: the bad version was a paragraph mislabelled "Contributions", with 3 bullets but text referring to 4 discriminators, ending with vague "significant impacts". Better: a feature | challenge | innovation table with bolded keywords. Competitor comparison: a features × products matrix with "our" column highlighted, supporting text below. Under page limits you can cut the prose and keep the table — the core survives. "Diagrams help readers understand; tables help them judge."
  - **Problem → Approach → Results → Impact** structure. Case study: a funded Phase II damage-assessment model (structural damage after a past natural disaster) beat existing models, but the evidence was tables of standard deviations and multiple unconnected graphs. Rework: problem on top, approach left, results right with the result labelled *on the graph*, impact at the bottom; a graphic designer redrew graphs, CEO edited text, many rounds. Same model, but "the argument is built in" — reader no longer interprets.
  - **Informed outsider as editor**: not being the SME is an advantage — surfaces hidden assumptions, unexplained jargon, structural gaps and redundancy (multi-author proposals repeat the same point in different words because each author edits only their own section).
- Decisions & trade-offs
  - Completeness vs decisiveness: cutting genuinely good content (company track record, every system detail) feels risky but strengthens the argument. Remove what doesn't support the decision.
  - Technical depth: if you can verify reviewers are deep specialists (an obscure AI model, equations needed), keep the math; otherwise simplify — without being simplistic.
  - Multiple audiences: proposals usually have a homogeneous technical panel plus sometimes a business-impact reviewer ("does anyone besides a national lab want this?") — cover both explicitly.
  - Honesty about weaknesses: name the gap and show the partner/collaborator who covers it rather than overclaim.
- Rules of thumb / checklist
  - Ask of every doc: "What decision am I helping someone make here?"
  - Follow the funder's instructions literally: if they ask to highlight innovation, label a section that way and say it directly.
  - Every claim explicit; every difference visible; compared to what, under what conditions, why it matters.
  - Diagram: one entry point, a flow, a legend for every colour, before/after contrast.
  - Bios: two sentences + link, not full CVs.
  - Iterate: "clarity isn't written, it's built" — multiple rounds asking what is still unclear.
  - Check you're differentiating on the right axis: in one review they realised they were selling hardware all competitors also had; they flipped the proposal to software advantages over a weekend before the deadline.
- Failure modes / gotchas
  - When decisions aren't supported, readers slow down (hurts you relative to others), guess (worse), or leave — and leaving is itself a decision. Mislabelled sections, mismatched counts, vague "significant impact", undecoded diagrams, redundant multi-author text, leading with non-differentiating strengths.
- Relevance to Sam
  - Grant applications for Trameter, Tereka and Riselist: build a discriminator table (Trameter vs Viator/GetYourGuide/Google Travel; Tereka vs Nigerian savings apps) with conditions where you win; put the "Problem → Approach → Results → Impact" one-pager up front; label sections to mirror the funder's scoring criteria.
  - Design docs/RFCs and architecture choices (e.g. Splink vs custom matching, DuckDB vs Postgres): include an explicit alternatives comparison table — that's what lets a reader judge.
  - READMEs/getting-started pages: the reader's first decision is "is this worth my time / can I get it working fast?" — answer that in the first screen.
  - Troubleshooting docs/runbooks: the reader is deciding "is this the fix, is it safe, what happens if I run it" — state safety and side-effects inline.
  - Claude as Sam's "informed outsider" editor: run a pass for hidden assumptions, jargon, redundancy and missing comparisons on any proposal before submission.

## Will Larson (CTO Carta; ex-Calm, Stripe, Uber) — Solving the Engineering Strategy Crisis (https://www.youtube.com/watch?v=vkfzpQ10eI4)
**Engineering strategy = an honest diagnosis plus a practical approach that names its trade-offs; every company already has one, and half the "crisis" is solved just by writing it down.**

- Mental models / first principles
  - Builds on Richard Rumelt (*Good Strategy Bad Strategy*): diagnosis → guiding policy → coherent actions; Rumelt's fear is *inert* strategy — nice words that change no action. Example: $10M in bank, $2M burn, hard fundraising climate, want ≥3 years runway → policy: hold spend flat, no big tech changes, no hiring → actions: weekly spend review, close open roles, backfill only at same/lower level.
  - Larson compresses it to **honest diagnosis + practical approach**. He de-emphasises "coherent actions" because engineering strategy mostly shapes *future* decisions — how incoming product requests get translated into implementation — rather than one decision now.
  - **Honest diagnosis** = reality-based assessment of *your* circumstances. Nothing is universally honest: "we can migrate off the monolith in 3 months" can be true for a tiny new codebase and false for a 2-years-stuck migration. Senior hires fail by porting diagnoses from their last company.
  - **Practical approach** = acknowledges trade-offs and constraints. No trade-off named → not a real approach. Practical approaches are usually boring ("we don't adopt new languages because we can't staff support for them") — not conference-talk material, but they work.
  - Strategy's goal is not to make everyone happy; it's to be clear about the playing field: what's expected, tolerated, not tolerated.
  - Many valuable properties only come from **universal adoption** (one stack lets you concentrate tooling; owning all hardware lets you meet any data-locality law). That requires top-down, written rules.
- Mechanisms (worked examples)
  - **Widget & Hammer Co (hypothetical)**: new CTO mandates monolith→services; new product built as a service; 2 years later the original product is still in the monolith and shared functionality can't be shared. Dishonest diagnoses: "3 months", "we de-risked by building new things as services" (nothing was actually extracted), "we'll accept slower product velocity" (revealed preference says no), "we'll staff tooling for both worlds" (didn't). Practical approach: add 2 engineers to dev-tooling for a year; validate by moving Widget alone to a service and running it; if not more productive, move it back; nothing else moves until evaluated.
  - **Stripe (~2016) "We run a Ruby monolith"**: diagnosis — volatile external forces (regulators, card networks, banks change rules anytime; partners are "humans in a trench coat pretending to be an API"); complex platform. Approach: spend the entire risk budget on external change; minimise tech risk with one Ruby monolith and heavy tooling; narrow exceptions (Scala data eng, PCI tokenisation env). Impact: innovation budget went to product; avoided the decade-long microservices detour peers took; concentration enabled Sorbet (static typing for Ruby).
  - **Calm (2020) "We're a product engineering company"**: diagnosis — endless debate over adopting languages/service mesh for learning's sake; a year into a services migration with only infra pieces moved; ~4-person infra team split across both. Approach: adopt new tech only to create valuable product capabilities; all code in the (Node/TypeScript) monolith unless a clear functional requirement says otherwise (servers did ~20 rps; 10,000 rps might justify something else); exceptions granted by CTO **in writing** (undocumented exceptions get implied/claimed). Impact: tech arguments stopped, tooling consolidated, a few engineers left — acceptable.
  - **Uber (~2014) "We run our own hardware"**: diagnosis — expanding to new cities/countries weekly, many without cloud regions; tens of thousands of servers; self-hosting ~20–30% cheaper at that scale. Approach: own hardware in colos, no data or compute in cloud, cloud only as network PoPs, cloud experiments need CTO approval. Impact: could enter regions despite data-locality laws; stood up China data centres in ~6 months without co-locating US/EU data; cost: lots of not-invented-here rebuilding of cloud tooling. Lyft leaned on AWS, got better tooling, but (Larson argues) this partly limited international expansion. (note: example is dated ~2014; cloud regions now far more widespread, so the diagnosis would differ today — which is exactly his point about context.)
  - **Missing/bad strategy cases**: Digg v4 — honest diagnosis (custom sharded MySQL/PHP painful) but impractical approach (new Cassandra DB + new Python/PHP SOA at once), 3+ years, company effectively shut down after launch. Stripe's Java push — approach fine but diagnosis motivated (problems were system design, not Ruby). Uber's two request-routing systems — two teams with conflicting diagnoses and no mechanism to resolve which was true.
- Decisions & trade-offs
  - Written vs unwritten: written strategy is discoverable by new hires, can get feedback, can be updated with recorded reasons, clarifies ambiguous applications, and enables accountability ("I didn't know" stops working).
  - Top-down (borrow CTO authority) vs bottom-up (document reality) — use the first when possible, the second when not.
- Rules of thumb / checklist
  - **Borrowing authority**: write diagnosis → validate with CTO, peers, product, key engineers → draft approaches → validate → share explicitly as *draft* (lets people vent and builds trust) → CTO enforces → revise periodically. You can only borrow authority to write the strategy *the CTO wants*: debug their feedback, don't fight it; be reliably curious so dissenters feel heard; be pragmatic not dogmatic (pet tech like Rust/FP is not the exec's priority); **building buy-in is the work**, not the document; frame as a low-risk experiment ("try for 3 months, stop if it fails"). ~7/10 failures are writing the wrong strategy; ~3/10 the CTO won't resolve a live conflict right now.
  - Check enforceability: an approach the CTO won't enforce is dishonest even if it looks practical.
  - **Write five, synthesise**: write 5 design docs in one area → synthesise a narrow strategy; do that in 5 areas (frontend, mobile, platform, data…) → synthesise a broad strategy. It's authoritative because it describes how decisions are *actually* made. Then argue about specific points to improve.
- Failure modes / gotchas
  - Inert strategy; diagnoses imported from another company; motivated diagnoses; big-bang rewrites; unwritten exceptions; strategy that pleases everyone (and so constrains nothing); handing a doc to the exec to "get buy-in" for you.
- Relevance to Sam
  - Trameter: write a one-page engineering strategy now (e.g. "Python + DuckDB/Postgres monolith; new supplier integrations go through one adapter pattern; no new languages; exceptions in writing") — a small team gets the most from universal adoption and concentrated tooling.
  - Tereka and Riselist: diagnosis-first memos ("we have N users, M months runway, one engineer") before choosing stacks; name what you're giving up.
  - Sam's existing design docs (GeoNames pipeline, Drive Button, supplier integrations) are raw material for "write five, synthesise" — Claude can synthesise them into Trameter's narrow strategies (data, integrations, frontend).
  - Pitches/grants: Rumelt's diagnosis → policy → actions is a strong spine for a "problem and plan" section; show the trade-off you chose.
  - Skill files: encode strategies as explicit rules + allowed exceptions + who approves.

## Steve Anderson (interviewed by Russell Sarder) — Can you explain the philosophy of the Six Page Narrative? (https://www.youtube.com/watch?v=M4gTYVeJNUs)
**Amazon replaces slides with a ≤6-page narrative memo, read silently at the start of the meeting, so decisions rest on complete reasoning and leave an auditable record.** (Short clip, ~2.4k chars; notes scaled accordingly.)

- Mental models / first principles
  - Bezos banned PowerPoint/slide presentations in Amazon meetings. Slides let presenters skip connective reasoning; prose forces complete sentences, causal links and explicit assumptions.
  - Writing quality is treated as a core job skill: a bad memo is described as career-ending, and Amazon's interview guidance says candidates may be asked to write.
- Mechanisms
  - For a decision meeting (e.g. a new product needing buy-in), the project lead writes a **max six-page memo**. It typically opens with a **future press release** (written as if for launch day) followed by **FAQs**: what the product is, how it improves the customer experience, what resources it needs, and *what data shows this is a real customer problem*. (This is the "PR/FAQ" / working-backwards format.)
  - A good one takes at least a week to write.
  - **Study hall**: the memo is not pre-circulated; it's handed out on paper and the first 10–30 minutes of the meeting are silent reading, because people intend to pre-read and usually don't. Discussion then starts from shared context and is about questions, not "what does it say".
  - **The memo is a record for later**: if the product underperforms, the team returns to it to see which assumption failed — a pre-registered hypothesis that powers a later retrospective ("successful failure").
- Decisions & trade-offs
  - High writing cost (a week per memo) vs better decisions and fewer meetings — he notes many meetings would never be called if this bar applied. Use for consequential, hard-to-reverse decisions, not routine ones.
  - Hard length cap forces prioritisation (echoes Abramson's word budget and Dedi's cutting).
- Rules of thumb / checklist
  - Start from the customer outcome (press release) and work backwards.
  - Include evidence that the problem exists, required resources, and explicit assumptions.
  - Read together, then discuss; keep the doc as the baseline for post-launch review.
  - (note: "career-ending" is the interviewee's characterisation; Amazon also uses 1-page and 2-page narratives for smaller decisions, and has an appendix beyond the 6 pages. Remote-era Amazon meetings often read the doc silently in a shared document with comments, not on paper.)
- Failure modes / gotchas
  - Pre-reads that nobody reads; slide decks hiding missing logic; no written record, so failed bets teach nothing.
- Relevance to Sam
  - Trameter features (Drive Button, visa "Passport Ladder", Research Scout) and Tereka/Riselist launches: write a 1–2 page PR/FAQ before building — the press release tests whether the user value is real; FAQs force data on the problem and resource needs.
  - Grant applications and pitches are effectively PR/FAQs: future-state outcome first, then hard questions answered.
  - Keep each memo; after launch, run a retrospective against its stated assumptions (links to the postmortem notes below).
  - If Sam runs team decisions remotely, adopt "read silently for 10 minutes, comment inline, then discuss".

## Clément Mihailescu (ex-Google/Facebook engineer) — Blameless Postmortem Culture In Software Engineering (https://www.youtube.com/watch?v=Fv0nwb1Qn6A)
**Blaming the person who wrote the bad line is both objectively wrong (many people, systems and processes let it through) and useless (it produces no actionable fix and makes the team hide mistakes); instead write a blameless postmortem that asks how the system let it happen.**

- Mental models / first principles
  - Scenario: midnight page, whole site down, root cause is one line of code you wrote. Objectively, blame is distributed: two reviewers approved it (more senior reviewers arguably more culpable); no integration test caught a blank-page failure; no manual/pre-prod testing; the deploy process allowed it. Same for config changes, which cause many Google outages: why could that change ship, why did no test catch it?
  - Subjectively, blame accomplishes nothing: the individual disengages or leaves, everyone else becomes afraid to ship, culture turns toxic, and "write less buggy code" is not an action item.
- Mechanisms
  - Formality scales with severity and team: SRE-level incidents get a formal process; a small team bug gets a lighter one. Same idea either way: gather the team, analyse in hindsight, write it down for posterity so others can learn.
  - Questions the document answers: What was the issue? What caused it (root cause)? How could we have caught it (code review, automated tests, coverage, test infra being down at the time)? **Where did we get lucky?** (only noticed because someone happened to look at midnight; a customer told us; we read it in the news) What will we do to prevent recurrence?
  - Folklore examples: a Google intern (early 2000s) reportedly took down search and was not fired (allegedly promoted); a Facebook intern shipped changed placeholder text in the search bar to billions of users — framed as process failures ("why could they deploy that unchecked?"). He admits he's unsure of details.
- Decisions & trade-offs
  - Person-focused vs system-focused analysis: system focus yields actionable fixes (add tests, gate configs, staged rollouts) and keeps people reporting honestly.
- Rules of thumb / checklist
  - Never write "X should have been more careful" as an action item.
  - Always include a "where we got lucky" section — it exposes latent risks that didn't bite this time.
  - Ask how detection happened (monitoring vs customer vs press) — detection by customers is itself a finding.
  - Store postmortems where others can find and learn from them.
- Failure modes / gotchas
  - "Root cause" singular can mislead — his own analysis shows multiple contributing causes. (note: modern resilience engineering — Allspaw, Cook, the Learning-from-Incidents community — prefers "contributing factors" over a single root cause; treat "root cause" loosely.)
  - Blame drives under-reporting, which hides the next incident.
- Relevance to Sam
  - Trameter supplier integrations (Viator, RateHawk, Coras) and the 6M-row GeoNames pipeline: write short blameless postmortems for bad data pushes, booking failures or broken matching runs — with "contributing factors", "how detected", "where we got lucky", and owned action items.
  - With small teams (Sam, Pere, Hope), blamelessness matters even more: one person blamed is a big share of the team.
  - Claude-written code is a contributor too: postmortems should ask what review/test gate would have caught an AI-generated bug, not "the AI was wrong".

## Paul Osman (SRE lead, Under Armour — MapMyFitness, MyFitnessPal, Endomondo) — Taking Postmortems from Chores to Masterclasses (https://www.youtube.com/watch?v=AoWWZxrjPb8)
**Incidents are unplanned investments; the return comes mainly from organisational learning, so run postmortems as interview-driven stories about the context people were in — not timeline-plus-action-item theatre or five-whys root-cause hunts.**

- Mental models / first principles
  - He dislikes "post-mortem" (examining a corpse); the wider field is **incident analysis**.
  - John Allspaw (ex-Etsy CTO): **incidents are unplanned investments** — they cost time and stress for customers, engineers, support. A postmortem is how you get a return. Action items are one return; the bigger one is learning.
  - **Humans, not technical systems, are the source of resilience.** Systems are never fully correct or up to date; people with adaptive capacity cope ("we all know that dashboard is wrong, so double-check the metric"). Spreading those stories increases capacity.
  - The goal is not reconstructing a clean causal chain but understanding **the context responders had** — what helped (sources of resilience, to preserve) and what hindered decisions (to attack).
  - **Blamelessness ≠ psychological safety.** A safe team can still say "I messed up" — but that sentence centres the individual's bad decision, which is still blame-shaped. Blamelessness means analysing the conditions, not the person.
  - "All models are wrong, some are useful": five whys trains causal thinking but narrows it.
- Mechanisms
  - **The common (flawed) process**: assemble timeline → big meeting discusses causal chain → what went well/badly → action items. Problems: poor attendance; "theatre" where action items rot in a backlog while everyone feels improved; timeline pre-agreed before discussion; big groups are a bad place to relive a stressful 2 a.m. event; action items already done by engineers in the days after go unrecorded.
  - **Five whys / root cause critique**: Nancy Leveson observed that different groups applying five whys to the same accident reach different root causes — so the method prunes to one chain at each step and the stopping point is arbitrary. Better: **multiple contributing factors**. Under Armour ran weekly root-cause reviews for ~a year with essentially zero improvement and dwindling interest — the trigger for change.
  - **Adjusted process**:
    1. An analyst is assigned to shepherd the incident.
    2. Gather captured data (chat transcripts, call/bridge recordings).
    3. Identify key participants; schedule **one-on-one interviews** (inspired by Amy Tobey's "One-on-One SRE" talk); ask permission to record (most say yes) so the interviewer can focus on questions rather than notes.
    4. Analyse; pick further people to interview; iterate.
    5. Write a **draft narrative**, written to be read and enjoyed, not a customer-facing report.
    6. **Open-invite group review** where the analyst *reads back* what people said ("did I miss or misrepresent anything?") — participants report feeling more heard than when given the floor in a big meeting. First time the individual narratives are combined; discussion shows what the group thinks matters.
    7. Revise, re-review as needed, publish.
    8. Record action items **as things that happened along the way** (fixes engineers self-organised right after, next-sprint work), not as an output function of the meeting.
  - Interviews surface gems big meetings miss: tool ergonomics, known-bad dashboards, the responder's mental state and context.
  - **Publishing/accessibility**: vision of a searchable, tagged incident library ("show me everything that ever happened to this service / involved this factor") for onboarding. Pointer to Lorin Hochstein's (Netflix) curated resilience-engineering reading list (GitHub); most of the field's knowledge comes from outside software.
- Decisions & trade-offs
  - Action items vs stories: action items still matter, but if a backlog of them never gets done, question whether the process was just built to emit them.
  - Big meeting vs one-on-ones: one-on-ones cost analyst time but yield rapport, honest context and richer data; the group meeting becomes validation and shared learning.
  - Root-cause (simple, satisfying, arbitrary) vs contributing factors (messier, more learning).
- Rules of thumb / checklist
  - Interview responders individually; record with consent.
  - Write the incident report as a narrative people will want to read and retell; good ones become team lore ("new here? read the X incident").
  - Ask what helped and what hindered decisions, not just what broke.
  - Replace "root cause" with "contributing factors"; be suspicious of any method that converges on one cause.
  - Log action items already taken; track self-organised fixes as evidence the system learns.
  - Make reports searchable by system and factor.
  - Treat writing as a core SRE skill.
- Failure modes / gotchas
  - Postmortem theatre; rotting action-item backlogs; low attendance; pre-baked timelines; reliving trauma in large groups; mistaking "safe to confess" for blameless; five-whys pruning; weekly RCA rituals with no measurable improvement.
- Relevance to Sam
  - For Trameter supplier and booking incidents (or a bad GeoNames merge), even as a tiny team: one person collects chat logs and talks to each involved person (or reconstructs Claude/Antigravity session context), writes a short narrative with contributing factors, what helped, what hindered, and actions already taken.
  - Keep a tagged `incidents/` folder in each repo (Trameter, Tereka) so future engineers and Claude can search "everything that happened to the Viator adapter".
  - When Claude drafts postmortems for Sam: narrative first, contributing factors not single root cause, no five-whys-only analysis, include "context the responder had at the time".
  - The "read back what you told me" technique also works for user research on Tereka/Riselist: synthesise interviews, then play them back to participants to validate.

