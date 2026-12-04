# writing-b — cross-cutting principles

1. **Write for the reader you can't see.** Writing is simulated conversation with someone who can't interrupt; every technique compensates for that missing feedback loop. (Pinker, both talks)
2. **The curse of knowledge is the main cause of unclear technical prose.** Experts can't recall not knowing; they skip jargon definitions, intermediate steps and concrete details, even when writing "for peers". (Pinker; Procida's "experts forget how they learned")
3. **Test drafts on a real representative reader, or on yourself after time away.** Imagining the reader helps only a little; people are bad at modelling others' knowledge. Most writing advice is revision advice. (Pinker)
4. **If the reader fails to understand, the doc is at fault.** Treat docs as an activity of informing (clarity, relevance, pitched to the reader's level, confirmed understanding), not a content dump to point people at. (Procida)
5. **Classic style: show the reader the thing, as an equal.** Lead with the subject, not with how your team studies it ("professional narcissism"); cut apologies, reflexive hedges, clichés and meta-concepts (approach, framework, level, strategy). Clear-and-possibly-wrong beats fuzzy-and-not-even-wrong. (Pinker)
6. **Agents doing actions, not zombie nouns.** "We tested them in a quiet room", not "tested under conditions of acoustic isolation". Concrete, direct wording can save lives (CO-generator warning). (Pinker)
7. **Concrete examples make claims checkable.** Spelling out the scenario costs no more words and lets readers evaluate the argument. (Pinker, rabbit illusion)
8. **Order sentences topic → focus.** Start with what the reader is already looking at, end with the new point; use passive or cleft constructions when they serve that order. "Never use the passive" is bad advice; the evasive passive that hides responsibility is the real sin. (Pinker)
9. **Separate doc types by reader need: tutorial, how-to, reference, explanation; never mix them.** Auto-generated reference only helps people who already understand. (Procida — precursor of Diataxis)
10. **Hold docs to code standards.** Docs are a merge requirement like tests; review and bounce weak docs; document your doc policy; recognise and fund doc contributors. Bad code harms the app; bad docs harm the community. (Procida)
11. **Design docs exist to surface contentious decisions before code.** Put them in an explicit "Contentious issues" section with alternatives; sketch the API surface in prose where changing it is cheap. (Mihailescu)
12. **Always open with a summary for a zero-context reader** — future engineers, other teams, funders. Design docs double as the archive of *why*. (Mihailescu)
13. **Write docs in dependency order: context → user journey → mechanism,** and check every mechanism traces back to what the earlier docs promised. (Cain: setting → story → system)
14. **Put explicit goals at the top of every design page.** They let reviewers split "wrong goal" from "design misses goal"; agree goals first, or teams build different products. (Cain, via Josh Sawyer)
15. **Pitch = familiar thing + twist, in one or two sentences.** The familiar part buys instant understanding; the twist is the originality. (Cain: Fallout, Arcanum)
16. **Feedback must be actionable.** "I don't like it" is worthless; tie critique to a goal and ask for an alternative. (Cain)
17. **Right-size the process.** Docs cost time; skip them for small, fast work; watch for promotion-driven docs and comment threads longer than the doc — move to a call, then record the decision in the doc. (Mihailescu)
18. **Usage correctness is the least important layer.** Follow rules that carry grammar logic or real meaning distinctions; look up contested ones in a modern dictionary; folklore rules can make prose worse. (Pinker)
19. **Writing docs is the fastest way to understand a system,** and the easiest on-ramp for new contributors. (Procida)

---

## Daniele Procida — Documentation-driven development (EuroPython) (https://www.youtube.com/watch?v=31Uhdd1efYA)
**Treat documentation as an activity of informing people, not a pile of content; that one stance shapes the software, the contributors and the community.**

- Mental models / first principles:
  - "Documentation-driven development" in the narrow sense = write the docs first, then code to match (like TDD: state what *should* be true before what *is*). Benefits he lists: a shared, readable high-level overview of the work; a shared metric of success; a way for non-programmers to take part; one coherent narrative binding the coding effort. He admits he knows little more about that narrow practice.
  - His real thesis: documentation "drives development" of three things — the software, the programmers, and the community. Using Django as the case: good docs make the framework easier to adopt, make its users better programmers, cut the support burden, and speed up core development.
  - Content vs activity. If docs are *content*, then "the answer is out there, RTFM / let-me-google-that-for-you" feels justified. If docs are an *activity* (a communicative transaction between two people), that response is impossible, because informing someone demands: clarity, intelligibility, relevance to their actual problem, comprehension, attention to their level, and confirmation that they understood.
  - Default assumption: if a reader fails to understand the docs, the fault is in the docs, not the reader. Experts forget what it was like not to know (curse of knowledge, though he doesn't use the term).
  - "Inform" literally means to press a shape into something: Django's docs shaped the community's tone (friendly IRC, mailing lists) and values.
- Mechanisms (what makes Django docs good):
  - Correct structure: a strict split into tutorials, how-to guides, reference, and topics (this is the seed of what later became Diataxis, where "topics" are called "explanation").
    - Tutorial: takes the learner by the hand from a known low starting point to a guaranteed success on one task.
    - How-to: a recipe; assumes you already know your way around the kitchen.
    - Reference: describes what exists; never tells anyone how to do anything.
    - Topic/explanation: discursive, higher-level understanding; no steps, no API listing.
  - Within the structure: clear, consistent, comprehensive, held to the same standard as code, and expressing values (clarity, courtesy, friendliness).
  - Docs as a process: contributions go through the same multi-round review "wringer" as code; Django rule is a patch must fix tests *and* docs or it is sent back.
  - A clear structure tells a new contributor where and how to write, the way well-structured code does; this works for a whole new tutorial section or a one-line clarification.
- Decisions & trade-offs:
  - Auto-generated reference (docstrings, doctests) vs human-curated docs: generated reference only helps people who already understand the thing; it cannot give a beginner a tutorial or a practitioner a how-to. Use generation for reference at most; humans must write the rest.
  - Keeping docs in sync with code: no tool solves it; the fix is cultural/policy — make docs a merge requirement, just like passing tests.
  - Accepting weak docs "because any docs is good" vs bouncing them back: bounce them. Bad code harms the app; bad docs harm the community, which is worse.
- Rules of thumb / checklist:
  - Never mix the four doc types on one page.
  - Make doc review as rigorous as code review; a PR that changes behaviour without changing docs is incomplete.
  - Document your documentation: write down what each section is for and the policy for contributors.
  - Recognise doc contributors publicly; it's possible to reach core-team status on docs alone (he did).
  - Fund it: make "documentation manager" part of someone's role; spend time and money.
  - Non-native English speakers are valuable reviewers: if they can't follow it, it isn't clear enough; they push toward simpler language.
  - Writing docs is the best way to learn a codebase and the easiest first contribution to any project.
- Failure modes & gotchas:
  - Sarcastic RTFM culture drives off newcomers and signals that knowledge is a status game.
  - "Ninja/rock-star" hiring culture devalues documentation work; he argues pilots/surgeons/chefs (disciplined, collaborative) are better models.
  - Docstrings drift out of date when docs are not a merge gate.
  - Read the Docs was (at the time) badly underfunded (note: 2015-era talk; RTD has since gained commercial/ad funding, but the general point about funding doc infrastructure stands).
- Relevance to Sam:
  - For Trameter, Tereka and Riselist repos and APIs, organise docs into the four types from day one (tutorial: "book your first Viator activity via our API"; how-to: "add a new supplier adapter"; reference: endpoint/schema tables; explanation: "why we match places with GeoNames+OSM this way").
  - Make "docs updated?" a PR checklist item, enforced like tests; for Claude skill files, the same: a skill change that alters behaviour must update the SKILL.md description.
  - Try writing the README/design doc before the code for new pipelines (narrow DDD): it doubles as an acceptance test and lets non-engineers (ops, partners, grant reviewers) see the plan.
  - When a teammate or user misunderstands a doc, treat it as a doc bug and fix the page, not the person.
  - Grant/pitch writing: the "affirm mutual understanding" value means test drafts on someone outside the field before sending.

## Steven Pinker — The Sense of Style (Talks at Google) (https://www.youtube.com/watch?v=3ZKTmsgqi0U)
**Bad writing is mostly not deliberate obfuscation; it comes from the curse of knowledge plus a wrong model of what prose is for. Fix it with "classic style", topic-then-focus ordering, and revision with real readers.**

- Mental models / first principles:
  - Speech is instinctive; writing is not. The reader is invisible, can't interrupt, can't ask "what do you mean?". So writing is pretense (simulating a conversation) and craft.
  - Two popular theories of bad writing are weak: (1) deliberate bamboozlement (true sometimes, but brilliant honest people also write badly); (2) "digital media ruined language" (complaints about declining writing go back to 1961, 1917, 1785).
  - Traditional style manuals (Strunk & White) are lists of personal peeves, not principles, so readers can't generalise from them and some advice is plainly wrong (bans on "contact" as a verb, "six people", passive voice). Better: ground advice in linguistics and cognitive science.
  - **Classic style** (Thomas & Turner, *Clear and Simple as the Truth*): prose is a window onto the world. The writer has noticed something; positions the reader to see it with her own eyes; writer and reader are equals; the mode is conversation; the goal is to show objective reality. Contrast "postmodern/self-conscious" style, whose hidden goal is to avoid being caught as philosophically naive. Classic style sets aside "can we even talk about this?" and just treats the subject (cookbook analogy).
  - Example: Brian Greene explaining the Big Bang by running the expansion movie backwards, and equations "breaking down" like a calculator dividing 1 by 0 — the reader can check it themselves.
  - **Language as linearisation**: knowledge is a web (semantic network); a sentence is a string. Word order must do two jobs at once: encode who-did-what-to-whom, and present information in an order the reader can absorb. Early = topic (what the reader is already looking at); late = focus (the new thing to notice). Violating that feels choppy/incoherent.
  - **Curse of knowledge**: we can't imagine not knowing what we know (M&M box/ribbons false-belief experiment; experts underestimate how long a gadget takes others to learn; people assume others know the words they know). Pinker calls it the chief cause of opaque prose: unexplained jargon, skipped steps, missing concrete details.
  - **Usage rules are tacit, evolving conventions** (like currency or driving side): no authority legislates them; dictionaries track careful writers (American Heritage usage panel of ~200 writers polled).
- Mechanisms / concrete techniques:
  - Lead with the thing, not the activity of studying it. Bad: "In recent years an increasing number of researchers have turned their attention to…". Good: "All children learn to speak without lessons. How?"
  - Cut apologising ("this is extremely complex, hard to define, more research needed") — readers know; they want to see what you'll do about it.
  - Cut reflexive hedges (somewhat, relatively, virtually, to some extent, presumably) and scare quotes. Rely on conversational cooperation: "Seattle is rainy" isn't read as 24/7 rain. Better to be clear and possibly wrong than fuzzy and "not even wrong". Hedge only where you truly mean it.
  - Avoid clichés (they turn off the reader's visualisation and invite mixed metaphors) and meta-concepts (approach, framework, level, perspective, process, strategy, issue, model). "On an aspirational level, an amendment strategy…" → "it may be worth aspiring to".
  - Avoid nominalisations / "zombie nouns" (Helen Sword): "make an appearance", "prevention of neurogenesis" → "when we prevented neurogenesis, the mice…"; "tested under conditions of good to excellent acoustic isolation" → "we tested them in a quiet room".
  - Safety warning case: generator sticker "mild exposure to CO can result in accumulated damage…" → people kept dying; rewritten as "Using a generator indoors can kill you in minutes." Concrete, agentive, direct prose can be life-or-death.
  - **Passive voice is a tool, not a sin**: it lets you keep the same meaning but start with the done-to when that's where the reader's gaze already is. Wikipedia's Oedipus passage chains three passives (messenger → baby → other shepherd) so each sentence begins with what the last one ended on. Rewriting in active makes characters "parachute in". Strunk & White and Orwell both use passives while banning them.
  - Why passives are common in bad writing: bad writers dump ideas in the order they occur to them, starting from the outcome they know and tacking the cause on; good writers narrate agents causing things.
  - Agreement errors: strip the intervening phrase to check ("the impact of the cuts have" → "the impact have").
  - Don't use posh near-synonyms: fulsome ≠ full, simplistic ≠ simple, fortuitous ≠ fortunate, meretricious ≠ meritorious.
- Decisions & trade-offs:
  - Prescriptivist vs descriptivist is a false dichotomy. Follow rules that (a) extend everyday grammar logic (agreement) or (b) preserve distinctions literate readers rely on. Ignore folklore rules (split infinitives, singular "they" — Jane Austen used it 87 times — ending with a preposition, dangling-participle pedantry) that good writers have always broken.
  - How to tell which: look it up in a modern dictionary/usage guide; they are the strongest debunkers of myths.
  - New words (incentivize, task, verbing nouns) can earn their place when they save words and add meaning (direct causation); about a fifth of English verbs began as nouns.
- Rules of thumb / checklist:
  - Who is the reader and what am I trying to show them? Write as one equal pointing at something.
  - Start sentences with the known (topic), end with the new (focus); choose active/passive/cleft ("It was X who…") to fit that.
  - Replace every meta-concept and zombie noun with an agent doing an action.
  - Give the concrete example (cutaneous rabbit illusion: taps on wrist, elbow, shoulder feel like a hopping rabbit) instead of "stimulus/post-stimulus" abstraction; it costs no more words and lets readers evaluate the claim.
  - "Imagine the reader over your shoulder" helps a little, but people are bad at guessing others' knowledge. Much better: show a draft to a real person; or reread your own draft after time away.
  - Most writing advice is really revision advice.
  - Correct usage is the *least* important part of good writing; behind classic style, curse of knowledge, factual diligence, and coherent argument.
- Failure modes & gotchas:
  - The "numbered jokes" trap: insiders use labels (acronyms, internal codenames) that mean nothing to outsiders.
  - CYA hedging and the evasive passive ("mistakes were made") hide the agent and responsibility.
  - (note: the 2014 talk mentions "140 characters" on Twitter; that limit is long gone, irrelevant to the argument.)
- Relevance to Sam:
  - Postmortems: avoid "mistakes were made"; name the system/actor and the action ("the GeoNames loader dropped rows with null admin codes") while staying blameless toward people.
  - Design docs, READMEs, grant applications: open with the thing itself ("Travellers can't tell which places they can reach by ferry"), not "In recent years, interest in…". Strip "leverage/framework/strategy/approach" language.
  - Curse of knowledge is acute for Sam: internal names (Drive Button, Passport Ladder, Coras, RateHawk, admin1 codes) are numbered jokes to grant reviewers, partners and new hires. Define or replace them; add one concrete example per abstraction.
  - Have a real outsider (or a fresh Claude session with no context) read drafts before shipping; reread after a day.
  - For skill files and prompts, the same rules apply: concrete, agent-action sentences beat meta-concept piles for both human and LLM readers.

## Steven Pinker — Linguistics, Style and Writing in the 21st Century (Royal Institution) (https://www.youtube.com/watch?v=OV5J6BfToSw)
**Same four-part argument as the Google talk (classic style, linearisation of a web of ideas, curse of knowledge, usage as convention), with several extra points worth keeping; notes below focus on what's new.** (The transcript ends as the Q&A begins; no Q&A answers are recorded.)

- Mental models / first principles (additions):
  - **Professional narcissism**: confusing the activities of your guild with the subject it exists to deal with. Not just academia: news "covering the coverage"; film/music writing about opening-weekend grosses and chart weeks instead of the work; museum labels classifying a pottery shard with nothing about the people who made it; government and business websites organised around the org chart instead of what the visitor needs. This is the deeper diagnosis behind "lead with the thing, not with how we study it".
  - Language is "an app for converting a web of thoughts into a string of words". When you just think, you can surf the web in any order; writing forces one order, so ordering becomes a design decision.
  - The passive is described as a *workaround* for a design limitation of English: it keeps who-did-what-to-whom fixed while changing which entity comes first. It has survived ~1,500 years because it does a job.
  - "Writing for peers" is not an excuse to skip explanation: the curse of knowledge makes even peer-to-peer prose opaque (the *Trends in Cognitive Sciences* "rabbit illusion" passage was meant for cognitive scientists and still lost a 40-year veteran).
- Mechanisms / examples (new or sharper):
  - Zombie-noun rewrites: "Participants read assertions whose veracity was either affirmed or denied by the subsequent presentation of an assessment word" → people saw sentences, each followed by "true" or "false". Politician example: "the president is desirous of trying to see how we can make our best efforts…to facilitate" → the president wants to help.
  - Generator/heater warnings: vague CO sticker coincided with several hundred US deaths a year; replaced by "using a generator indoors can kill you in minutes".
  - Evasive passive example updated to Chris Christie's lane-closure scandal ("mistakes were made").
  - Concrete scenario is *more* scientific, not less: once you know the cutaneous rabbit setup (3 taps wrist, 3 elbow, 3 shoulder → feels like hopping up the arm), you can judge whether it really shows the brain edits experience after the fact, or whether there's another explanation. Abstraction hides the claim from evaluation.
  - **Obeying bogus rules makes prose worse**: Harvard newsletter "to increase dramatically learning opportunities" (contorted to avoid a split infinitive). 2009 inauguration: Chief Justice Roberts moved "faithfully" to avoid splitting the verb phrase, the oath no longer matched the Constitution's wording, and it had to be re-administered privately — a pedantry-caused governance risk.
  - Shakespeare ends a sentence with a preposition ("such stuff as dreams are made on"); Austen used singular "they" 87 times.
  - Modern dictionaries base usage advice on evidence: practice of good contemporary and past writers, usage-panel polling for contested cases, effect on clarity, consistency with English grammar logic.
- Decisions & trade-offs:
  - Active vs passive: choose by where the reader's attention is, not by rule. Cleft sentences ("It was Oedipus who…") are another order-shifting tool.
  - Follow usage rules that extend grammar logic or protect real meaning distinctions; drop folklore rules; when unsure, look it up rather than trust memory.
  - Revision: rewrite "ideally several times, with the single goal" of making it understandable; empathy alone is unreliable, a real representative reader is reliable.
- Rules of thumb / checklist:
  - Ask: am I writing about the subject, or about my team/process/tools? Cut the latter unless the reader needs it.
  - Even for expert audiences, define the named thing with a concrete scenario the first time.
  - Watch for prose where each sentence is clear but the whole is choppy: check that each sentence starts with what the previous one ended on.
  - Copy editors who mechanically convert passives to actives can break coherence; review such edits.
  - Rank of importance: factual diligence and sound argument > coherent ordering, classic style, beating the curse of knowledge > correct usage.
- Failure modes & gotchas:
  - Website structured by internal org rather than user need (professional narcissism) — a UX failure as much as a writing one.
  - Hypercorrection producing ungrammatical or legally risky text (oath example).
- Relevance to Sam:
  - Trameter/Tereka product copy, help pages and grant applications should be organised around what the traveller/saver/funder needs, not around Sam's org structure or pipeline stages ("Supplier Integrations team" → "Book tours and hotels in one place").
  - Postmortems and status updates: avoid "covering the coverage" (how many meetings, what was investigated) — lead with what broke and what it did to users.
  - Design docs for peers still need the concrete scenario: e.g. "a GTFS feed where two stops 30 m apart are the same ferry terminal" beats "spatial deduplication of terminal entities".
  - Don't let AI-assisted editing (or Grammarly-like tools) flatten deliberate passives or reorder sentences in a way that breaks topic-focus flow; check flow after any automated rewrite.

## Clément Mihailescu — What Is A Design Doc In Software Engineering? (full example) (https://www.youtube.com/watch?v=bgHL41e7vgI)
**A design doc is a cheap, pre-implementation English document whose main job is to surface and settle the contentious decisions before anyone writes code.**

- Mental models / first principles:
  - Problem: implementing a feature one way and only afterwards discovering the team wanted it another way wastes days. Changing a sentence in a doc costs minutes.
  - Definition (from ~2 years at Google, plus his 5-person startup AlgoExpert): written by the implementing engineer before building; scopes how the feature will be designed; lists the potentially contentious aspects; names alternatives; opens team discussion before implementation.
  - His Google manager's line: the *main* purpose of a design doc is hashing out the contentious issues; that's where the value is.
  - Format is deliberately low-tech: a plain Google Doc in English, not code, so anyone can comment.
  - Secondary value: a permanent artifact explaining *why* something was built a certain way, for people ramping up on a service whose author left years ago. Matters far more at large companies.
  - Design docs are subjective; even within Google, teams disagree on what they should contain.
- Mechanisms (the AlgoExpert "course certificate" example):
  - Sections used: **Summary** (for readers without context — critical at big orgs or for future readers); **UX/UI impact**; **API surface** (endpoints, parameters, return types, sketched rather than coded); contentious notes inline.
  - Contentious item 1: proposal to disable "Submit code" if the user had viewed a solution or unblurred test cases. Review comment: that's too harsh, it would block certificates for anyone who looked at one solution and undermines the platform's value. Discussed in a comment thread, then in chat, before any code.
  - Contentious item 2: API had a "send certificate by email" endpoint. A reviewer suggested a "download as PDF" button instead; the team agreed (fewer email-related issues, looks more legitimate). Direction changed without building and throwing away the email path.
  - Critique of his own example: the contentious note was buried as "Note: …"; he'd lift it into an explicit **"Contentious issues"** subsection.
- Decisions & trade-offs:
  - Sizes: "one-pager" (short, often spills over one page) vs typical Google design doc (3–12 pages) vs large cross-team docs (he cites a ~20-page doc for a GCP UI–API middleware layer).
  - When to write one: features with real design choices, API surfaces others depend on, cross-team impact, long-lived systems. When not: most small work at a fast-moving small company; Facebook (in his experience) used far fewer design docs than Google.
  - Cost of design docs: (1) they're hard to write well; (2) they slow you down when unneeded; at Google some were written for the sake of it or as performance-review artifacts; (3) review by many opinionated engineers produces comment threads longer than the doc and stalls progress, especially when the doc becomes the *only* discussion channel.
- Rules of thumb / checklist:
  - Always start with a summary for a reader with zero context.
  - Sketch the API surface (endpoints, inputs, outputs) before implementing; it's the cheapest place to catch disagreement with UI or consumers.
  - Put contentious decisions in their own section, explicitly, with options.
  - Don't write it like a graded school essay aiming for academic perfection; write for the purpose (decisions and alignment). He struggled with this in his first Google year.
  - Calibrate length: neither too thin nor bloated.
  - When a comment thread gets long, move to a call or chat, then record the decision back in the doc.
- Failure modes & gotchas:
  - Bureaucratic docs written for promotion packets.
  - Comment-thread wars among ~30 reviewers; slows the org (he cites this as part of why Google can feel slow).
  - Burying the controversial point so reviewers skim past it.
- Relevance to Sam:
  - For Trameter supplier work (Viator, RateHawk, Coras adapters) and Tereka features, a one-pager with Summary / User impact / API surface / Contentious issues / Alternatives is a good default; reserve longer docs for cross-cutting pieces (master location dataset, booking flow).
  - The "contentious issues" section is the thing to put first in reviewers' faces; in a small team (or Sam + Claude), it's also where to ask Claude to argue the other side.
  - Since Sam often works solo with AI, the doc's archival value ("why did we design matching this way?") matters even more for future hires and for future Claude sessions that lack context.
  - Avoid the grant-application failure mode he describes for design docs: writing to look impressive rather than to get a decision.
  - Record decisions made in chat (WhatsApp/Slack) back into the doc so it stays the source of truth.

## Timothy Cain — How To Write Design Docs (https://www.youtube.com/watch?v=ohHLUKj3NTk)
**Write design docs in dependency order (setting → story → systems), and put explicit goals at the top of every system page so debate splits into "is this the right goal?" vs "does this mechanic meet the goal?".**

- Mental models / first principles:
  - Cain (co-creator of Fallout, Arcanum; later Outer Worlds) writes docs before a team joins because a team immediately needs answers. Different docs serve different readers and are written differently.
  - **Order matters: Setting → Story → System.** Setting defines the space; story defines what every player will experience (main quests, even with multiple solutions); systems come last so mechanics *support* what the first two promised. Mechanics disconnected from setting/story are a sign of bad mechanics. (Software analogue: context/problem → user journey → architecture/API.)
  - Setting doc's reader is often the funder/publisher, so it must compress into a sentence or two (elevator pitch). Pattern: "an easy-to-explain familiar thing, but with a twist"; the familiar part gives instant understanding, the twist gives originality and a space to explore.
    - Fallout: post-apocalypse seen through 1950s predictions (radiation, mutants, gangs, rogue robots) — the reader already imagines the game.
    - Arcanum: standard Tolkien-style fantasy where the industrial revolution *didn't stop*, so magic and technology collide.
  - Good settings leave room for agency (not too authoritarian/lawful).
  - Story must make sense in the setting, let players explore it, and allow any player-created character. Fallout: the Vault dweller is chosen by lottery, which justifies any build (even a dumb one); the water chip is a McGuffin that pulls you into a bigger stake. Arcanum: airship shot down by orcs in biplanes; mocks the chosen-one trope.
- Mechanisms:
  - Systems must reinforce setting in tone *and* mechanics. Fallout: unknown dangers → combat, stealth and dialogue skills; radiation and drugs as setting-native systems. Arcanum: a magic-vs-tech meter on the character sheet, so the setting's cultural war plays out in every purchase decision.
  - **Goals at the top of every mechanic page** (learned from Josh Sawyer on Pillars of Eternity). Not "be fun" (a given) — a justification for why this mechanic exists. Hierarchical:
    - High-level (Outer Worlds): melee and ranged should feel substantially different but neither should be significantly stronger.
    - Page-level (melee): simple and accessible for casual players, with higher-skill maneuvers for advanced players.
    - Resulting design: melee always hits if the target is in range and in the facing arc; skill scales damage. Ranged: skill determines whether you hit; damage is in the weapon's range. Plus power attack (beats armor) and sweep attack (multiple enemies) for advanced play.
  - Goals let reviewers separate two disagreements: "I don't like the goal" vs "this design doesn't achieve the goal". Settle goal agreement first (or at minimum, agreement that these *are* the goals being pursued).
- Decisions & trade-offs:
  - Without shared explicit goals, "people will be making different games on the same team" — he saw this at Carbine and Obsidian, unlike Fallout/Arcanum.
  - Design is uniquely exposed to opinion: everyone (team, management, players, reviewers) thinks they're a designer; nobody tells a programmer to switch quicksort for insertion sort. Written goals turn vague opinions into testable claims.
- Rules of thumb / checklist:
  - Write the context doc first, the user-experience doc second, the mechanism doc last; check each mechanism traces back to the earlier docs.
  - Pitch = familiar thing + twist, one or two sentences.
  - Every mechanic/component page begins with its goals; goals must be specific and justify inclusion.
  - When receiving feedback, ask which goal it disputes or which goal the design fails; respond with "how would you meet this goal differently?".
  - Feedback must be constructive: "I don't like that" is worthless because nobody can act on it.
- Failure modes & gotchas:
  - Systems designed in isolation from setting/story feel disconnected.
  - Implicit goals (Cain admits he used them implicitly for years) don't scale to a team; write them down.
  - Discussion that mixes goal-disagreement with execution-disagreement goes in circles.
- Relevance to Sam:
  - Map to products: Setting = problem/context + pitch ("Booking.com, but it starts from your passport and tells you where you can actually go" — Trameter visa discovery; "a budgeting app, but every naira is poured into a named cup" — Tereka (illustrative wording, not Sam's actual pitch)). Familiar + twist is a strong pattern for grant and investor pitches.
  - Story = user journey doc (what every traveller/saver experiences end to end); System = design doc/API. Write in that order so architecture serves the journey.
  - Put a "Goals" block (and ideally "Non-goals") at the top of every design doc and skill file section; e.g. matching pipeline: "high recall on city-level matches; never auto-merge two distinct airports". Review comments then target either the goal or the mechanism.
  - Use Cain's feedback rule with Claude and teammates: reject "this feels off" without a reason; ask which goal it violates.
  - Skill files: open each SKILL.md with the goal it serves so future edits can be judged against it.

