---
name: technical-writing-first-principles
description: Technical writing playbook from 16 talks (McEnerney, Pinker, Procida/Diataxis, Larson, Amazon narratives, Mihailescu, Cain, Dedi, Osman). Use for any design doc, RFC, README, API doc, postmortem, strategy memo, grant, pitch, proposal, skill file or status update, even if "writing" isn't said.
---

# Technical writing from first principles

This skill turns 16 talks into working judgment for writing that gets engineering work
understood, decided and adopted. Use it whenever words must move a reader to act: a design doc,
README, API page, runbook, postmortem, strategy, grant or pitch, client proposal, SKILL.md,
release notes or a status update. The reader is never paid to read you; every part has to pay
its way.

**How to use it**
1. Run the working procedure (section 1) for anything longer than a chat message.
2. Use the procedure for the document type in section 3, then the checklists in section 4.
3. For depth, use `references/` (`INDEX.md` lists every video; or `grep -n -i "keyword"
   references/*.md`); if missing, clone `Biodun-ml/engineering-skills`. "Relevance to Sam"
   notes there apply to Trameter (travel booking, Viator/RateHawk/Coras, the Drive Button,
   GeoNames/OSM data), Tereka (Nigerian money planner) and Riselist (TikTok agency). Lines
   marked "(note: …)" and the Sam notes are helper additions, not the speaker's words.
4. Explain the *why*, and credit the teacher when you use a specific pattern. Section 8 is
   reviewer knowledge (tools, agent readers, microcopy, AI rules), not any teacher's.
5. Advice here serves the reader and the product. Never shrink a document's ambition because of
   the writer's time, tools or budget; cut only what does not serve the reader's decision.

---

## 1. Working procedure

1. **Name the reader community and the decision.** Who reads this, what do they already believe,
   what do they doubt, and what decision or action should they take after reading? Founders,
   engineers, funders, users and an LLM agent are different communities with different doubts.
   *(McEnerney — Craft of Writing Effectively; Dedi — "what decision am I helping someone make?")*
2. **Pick the document type before writing a word.** Tutorial, how-to, reference, explanation,
   design doc, strategy, decision memo or postmortem. Each has a different job; mixing them is the
   most common failure. *(Procida — four quadrants; freeCodeCamp — informational vs examinational
   vs analytical reports)*
3. **Write to think, then rewrite for the reader.** Your first draft is in thinking order. The
   conclusion you reached last is usually the reader's first sentence. *(McEnerney — Tutino's
   final realisation became his opening line)*
4. **Open with the reader's problem or answer.** Problem = instability + cost to the reader (or
   benefit if resolved), then the solution. For decision readers, lead with the answer: "Don't
   build me a clock, tell me what time it is." *(McEnerney; Abramson via Pinker — HILT)*
5. **Structure for evaluation, not just reading.** Explain → compare → justify. Use a diagram to
   help the reader understand and a table to help them judge. *(Dedi)*
6. **Write in classic style.** Show the thing, as an equal; agents doing actions; one concrete
   example per abstraction. *(Pinker — Sense of Style)*
7. **Cut to a budget.** Digital text has no length limit, so impose one. Remove good material that
   does not support the decision. *(Abramson via Pinker; Dedi; Anderson — six-page cap)*
8. **Test on a cold reader, then revise.** Imagining the reader helps only a little. Give the
   draft to a real outsider (a teammate, a non-native English speaker, or a fresh Claude session
   with no context), or reread after time away. Most writing advice is revision advice.
   *(Pinker; Procida — non-native reviewers; Dedi — informed outsider)*
9. **Ship, then keep it alive.** A perfect document in a drawer has zero value. Record decisions
   made in chat back into the doc, and treat a reader's misunderstanding as a doc bug.
   *(McEnerney; Mihailescu — design docs; Procida — documentation-driven development)*

---

## 2. Principles that recur across the teachers

### Value and the reader
- **Value beats clarity, organisation and persuasion.** Clear-but-useless is useless, and value
  lives in a specific community of readers, not in the text. The same doc can be essential to
  engineers and worthless to a funder. *(McEnerney — Craft)*
- **Readers slow down, misunderstand, get irritated, then stop.** School habits (definitions
  first, method dumps) were built for readers paid to care. *(McEnerney — both talks)*
- **Ask "for which readers, for what function?" before applying any rule.** Jargon, sentence
  length, passive voice and "And"/"Because" openers are techniques, not rules. "Write for a
  sixth-grader" is wrong; write for your actual readers. *(McEnerney — Beyond the Academy)*
- **Rank your opening.** "This doc is about X" < "argues X" < "answers a question" < "answers
  *your* question". The lawyer's "You asked whether the new wage laws affect your overtime
  obligation…" beats "The following discussion outlines…". Readers distrust documents by default.
  Prefer words that imply use (tools, decide, cost) over contemplation (ideas, concepts).
  *(McEnerney — Beyond the Academy)*
- **Use tension and community words.** Instability words (but, however, although, inconsistent,
  anomaly) create the problem; community words (widely, accepted, reported) show people care.
  Flow words (and, because, if) add no value. *(McEnerney — Craft)*
- **"Error" beats "gap".** "There is a gap" assumes bounded knowledge and rarely creates value.
  "What you believe is wrong, and it costs you", said politely, does. Inside academia about 85% of
  papers open that way; outside, "I know what you need and this provides it" also works.
  *(McEnerney — both talks)*
- **Argue, don't explain, to expert readers.** Predict their doubts. When someone says "I don't
  see why this matters", more explanation makes it worse; "give more background" usually means
  "show me the problem". *(McEnerney — Craft)*
- **A report carries back what only you have;** compiling what the reader could find online is
  not reporting. *(freeCodeCamp)*

### Sentences and style
- **The curse of knowledge is the main cause of opaque technical prose.** Experts cannot recall
  not knowing, so they skip definitions, intermediate steps and concrete details, even when
  writing for peers. Internal names are "numbered jokes" to outsiders. *(Pinker — all three talks)*
- **Classic style: lead with the thing, not your activity of studying it.** "All children learn to
  speak without lessons. How?" beats "In recent years an increasing number of researchers…".
  Avoid professional narcissism: websites organised by org chart, status updates that "cover the
  coverage". *(Pinker — Sense of Style; Royal Institution)*
- **Cut apologies, reflexive hedges, scare quotes, clichés and meta-concepts** (approach,
  framework, level, strategy, process, issue, role). Better clear and possibly wrong than fuzzy and
  "not even wrong". Hedge once, where uncertainty is real and decision-relevant. *(Pinker — HILT)*
- **Agents doing actions, not zombie nouns.** "We tested them in a quiet room", not "tested under
  conditions of acoustic isolation". "Using a generator indoors can kill you in minutes" replaced
  a vague CO sticker. Concrete, consequence-first wording can save lives. *(Pinker, citing Helen
  Sword)*
- **Concrete is more rigorous, not less.** The cutaneous rabbit setup (taps on wrist, elbow,
  shoulder) lets readers check the inference; "stimulus" hides it. A concrete example costs no
  more words. *(Pinker)*
- **Order each sentence topic → focus.** Start with what the reader is already looking at, end
  with the new point; the end of a sentence carries stress. Use passive or cleft ("It was X
  who…") when that order needs it. The sin is the evasive passive ("mistakes were made"). If
  each sentence is clear but the whole is choppy, check that each starts with what the last one
  ended on; re-check this after any automated or AI rewrite, which often flattens deliberate
  passives. *(Pinker; McEnerney — stress position)*
- **Kill robo-writing:** reflexive stock phrases ("the stakes are high") that a reader skims
  past. *(Abramson via Pinker — HILT)* (note: this is exactly the failure of unedited LLM
  drafts; see section 8.)
- **Concision is reader processing time, not word count.** Underline every sentence subject; make
  them what the reader cares about (customer impact for execs, the component for engineers). Many
  short sentences put stress everywhere, so nothing stands out. *(McEnerney — Beyond the Academy)*
- **Gratuitous big words lower readers' judgement of you.** Usage correctness is the least
  important layer; check contested rules in a modern dictionary, since folklore rules (split
  infinitives, singular "they") make prose worse. *(Pinker)*
- **Define terms as term + narrowest class + distinguishing traits, never circularly.** "A
  hydrometer is an instrument for measuring the specific gravity of liquids." Make definitions
  concrete with form, examples, contrasts ("whereas") and synonyms for jargon. *(freeCodeCamp)*
- **Plain style for instructions; classic flourishes for essays and pitches;** adversarial readers
  (contracts, SLAs) need explicit defined terms. *(Pinker — HILT)*

### Documentation
- **Documentation is four things.** Tutorials (learning), how-to guides (a problem the user
  already has), reference (the machinery), explanation (the why). Keep them on separate pages;
  content in the wrong quadrant makes docs worse, and fixing often means moving, not writing.
  *(Procida — PyCon AU, PyCon 2017; later named Diataxis)*
- **Tutorials decide adoption and are the hardest.** One path, no options, a visible success at
  every step, works on every platform every time, minimal explanation. Goal: get the learner
  started and confident, not expert. *(Procida)*
- **How-tos are titled "How to X",** assume competence, start from a reasonable point, put
  usability before completeness and link out to explanation. *(Procida)*
- **Reference mirrors the code structure,** is as consistent as a dictionary and always accurate.
  Generated reference helps only people who already understand; humans write the rest. Without
  the other quadrants, everything leaks into reference. *(Procida — DDD, PyCon 2017)*
- **Explanation answers "why":** background, design decisions, alternatives, conflicting views;
  no steps, no API listing. Hardest to start (no built-in goal) and undervalued by page views.
  Design docs are mostly explanation; keep runbooks separate as how-tos. *(Procida)*
- **Docs are an activity of informing, not a content pile;** if the reader fails to understand,
  the doc is at fault. *(Procida — documentation-driven development)*
- **Hold docs to code standards.** A PR that changes behaviour without changing docs is
  incomplete; bounce weak docs; document your doc policy; declare the structure on page one.
  *(Procida)*
- **Test docs like code and measure them by support load.** Run a tutorial end to end as a
  beginner on a schedule (his team did one roughly every week). Many getting-started questions
  mean weak tutorials; recurring task questions mean missing how-tos. Page views undervalue
  explanation pages. *(Procida — PyCon 2017)* (note: Diataxis-structured pages also make better
  RAG sources because each chunk has one purpose.)

### Decisions, design and strategy
- **Design docs exist to surface contentious decisions before code.** Changing a sentence costs
  minutes; rebuilding costs days. Put them in an explicit "Contentious issues" section, not a
  buried "Note:". *(Mihailescu — design docs)*
- **Goals at the top of every design page.** They split "I dislike the goal" from "this design
  misses the goal"; settle goals first or "people will be making different games on the same
  team". Reject "I don't like it"; ask which goal it fails and how they would meet it.
  *(Cain, via Josh Sawyer)*
- **Write in dependency order: setting → story → system** (context → user journey → mechanism),
  and check every mechanism traces back to what the earlier docs promised. *(Cain)*
- **Pitch = familiar thing + twist, in one or two sentences.** Fallout: post-apocalypse through
  1950s predictions. The familiar part buys instant understanding. *(Cain)*
- **In decision docs, structure is the argument.** Reviewers compare the same section across
  about 15 proposals, form a first impression early and filter everything after through it.
  Invisible innovation scores as "incremental". *(Dedi)*
- **Features count only as discriminators:** tied to value in a context. "Higher accuracy" is
  not one; "holds accuracy in scenario X where others break down" is. *(Dedi)*
- **Strategy = honest diagnosis + practical approach that names its trade-off.** Rumelt's kernel
  is diagnosis → guiding policy → coherent actions; his fear is *inert* strategy that changes no
  action. No trade-off, no strategy; an approach nobody will enforce is dishonest. Diagnoses do
  not transfer between companies (Stripe's one Ruby monolith, Uber's own hardware in ~2014 were
  right for their context only). The goal is clarity about what is expected and tolerated, not
  making everyone happy. *(Larson, building on Rumelt)*
- **Write down the strategy you already have; grant exceptions in writing.** Unwritten strategy
  cannot be found, debated or enforced. "Write five design docs, synthesise a narrow strategy;
  five narrow → one broad." Building buy-in is the work, not the document. *(Larson)*
- **Narrative memos beat slides for consequential decisions.** Prose forces causal links and
  explicit assumptions; read silently together; keep the memo as the baseline when results
  disappoint. *(Anderson — Amazon six-page narrative)* (note: Amazon also uses 1–2 page
  narratives for smaller calls and allows appendices beyond the six pages.)

### Incidents
- **Blameless means analysing the system, not the person.** Blame is objectively distributed
  (author, reviewers, tests, deploy process) and practically useless; "be more careful" is not an
  action item. *(Mihailescu — blameless postmortems)*
- **Blamelessness is not psychological safety.** "I messed up" still centres the individual;
  analyse the conditions. *(Osman)*
- **Contributing factors, not a single root cause.** Different groups running five whys on the
  same accident reach different root causes (Leveson); Under Armour ran weekly root-cause reviews
  for about a year with essentially no improvement. *(Osman)*
- **Incidents are unplanned investments; learning is the main return** (Allspaw). Humans are the
  source of resilience ("that dashboard is always wrong"); stories spread it. *(Osman)*

---

## 3. Procedures by document type

### Design doc / RFC
1. **Summary for a zero-context reader** (future hire, other team, a later Claude session): the
   problem as instability + cost, and the proposal, in one paragraph. *(Mihailescu; McEnerney)*
2. **Goals and non-goals**, specific enough to justify every mechanism. *(Cain)*
3. **Context → user journey → design**, in that order. *(Cain)*
4. **Contentious issues first in reviewers' faces**, each with options. *(Mihailescu)*
5. **Alternatives as a comparison table** (current vs proposed, options × criteria). *(Dedi)*
6. **API surface sketched in prose** (endpoints, inputs, outputs) where changing it is cheap.
   *(Mihailescu)*
7. **Size it:** one-pager for most work; 3–12 pages for a typical Google-style doc; longer only
   for cross-team systems. Skip the doc for small, fast work. *(Mihailescu)*
8. **When a comment thread outgrows the doc, move to a call, then record the decision.**
   *(Mihailescu)*
9. **For a new pipeline or API, try writing the README before the code** (narrow
   documentation-driven development): it doubles as an acceptance test and lets non-engineers
   see the plan. *(Procida — DDD)*

### Postmortem / incident analysis
1. Assign one analyst to shepherd it; gather chat logs, call recordings, deploy history.
2. Interview each responder one-on-one (record with consent); ask what they knew, what helped and
   what hindered their decisions. (note: for AI-assisted work, reconstruct the agent session
   context too.)
3. Write a **draft narrative** people want to read, not a timeline-plus-actions form.
4. Cover: what happened and its user impact (consequence-first); **contributing factors**; **how
   it was detected** (monitoring, customer, press; customer detection is itself a finding);
   **where we got lucky**; sources of resilience to preserve.
5. Read the narrative back to the group ("did I miss or misrepresent anything?"), revise, publish.
6. Record action items **already taken** plus planned ones with owners; never "be more careful".
7. Store in a searchable, tagged library (`incidents/` by system and factor).
*(Osman; Mihailescu; Pinker on naming the actor: "the loader dropped rows with null admin
codes", not "rows were lost")*

### README, docs site and API docs
1. First screen answers the reader's first decision: "is this worth my time, can I get it working
   fast?" Open with their task ("You want to check live availability for a product"), not "This
   module provides…". *(Dedi; McEnerney)*
2. Split into the four quadrants and state the structure on the landing page. *(Procida)*
3. Tutorial: one path to a visible win, tested end to end on a schedule. How-tos: "How to X",
   numbered, one imperative action per step. *(Procida; freeCodeCamp)* (note: automate the
   schedule with a CI job that executes the tutorial's code blocks.)
4. Place graded callouts **immediately before** the risky step (dropping a table, re-running a
   large backfill, sending live bookings), not in a list at the end. *(freeCodeCamp)* (note:
   her severity meanings are non-standard; in ANSI Z535 "Warning" means death or serious injury
   is possible and "Caution" minor injury. In software docs use the platform's set, e.g. GitHub's
   Note / Tip / Important / Warning / Caution, and say what is lost: data, money, bookings.)
5. Reference: mirror the code, generate from code where possible, define each domain term as
   term + class + differentia. *(Procida; freeCodeCamp)*
6. Make "docs updated?" a merge gate. *(Procida)*

### Strategy memo or decision memo
1. Label the type: informational, examinational or analytical (recommendation-bearing).
   *(freeCodeCamp)*
2. Executive summary first, readable alone: why, how, what found / what we recommend.
   *(freeCodeCamp; Abramson)*
3. Honest diagnosis of *your* circumstances, then the approach and the trade-off it accepts, then
   allowed exceptions and who approves them in writing. *(Larson)*
4. Validate the diagnosis, then the approach, with the decision-maker and key people; share as a
   draft; debug feedback rather than fight it; frame as a low-risk experiment ("try for 3 months,
   stop if it fails"). *(Larson)*
5. For consequential, hard-to-reverse decisions, write a narrative of at most six pages, read it
   silently at the start of the meeting (Amazon used 10–30 minutes), and keep it to check
   assumptions later. *(Anderson)*

### Grant, pitch or client proposal
1. Read the funder's call and 5–10 funded examples; harvest their value words (McEnerney spends
   about 15 minutes a week on this) and check you can circle about 10 in your first two
   paragraphs. *(McEnerney)*
2. Open with the funder's problem in their vocabulary, as an error that costs them, then a
   one-sentence familiar-plus-twist pitch. *(McEnerney; Cain)*
3. One-pager up front: **Problem → Approach → Results → Impact**, with results labelled on the
   chart itself. *(Dedi)*
4. Discriminator table (feature | challenge | innovation, or features × competitors with your
   column highlighted), with the conditions where you win. Check you differentiate on the right
   axis. *(Dedi)*
5. Mirror the funder's scoring criteria in section labels; follow their instructions literally.
   *(Dedi)*
6. For a product bet, write a PR/FAQ: future press release, then FAQs including the data showing
   the problem is real and the resources needed. *(Anderson)*
7. Name weaknesses and who covers them; bios are two sentences plus a link. Cover both the
   technical panel and any business-impact reviewer. *(Dedi)*
8. Lead with the ask ("we need X to do Y by Z"), then evidence: Abramson's rough ratio is about
   10% claim, 90% vivid evidence. *(Abramson via Pinker)*

---

## 4. Checklists

**Any document**
- [ ] Reader community and their decision named; document type chosen.
- [ ] First sentence states the reader's problem, question or answer, not the doc's topic.
- [ ] Problem framed as instability + cost; tension words present; no martini-glass opening.
- [ ] Every internal name (codenames, supplier names, admin codes) defined or replaced.
- [ ] One concrete example per abstraction.
- [ ] Subjects underlined and checked; key points at sentence end.
- [ ] Zombie-noun, hedge, meta-concept and apology pass done.
- [ ] Length budget set and met; non-supporting material cut.
- [ ] Cold reader (person or fresh Claude session) has read it; confusions fixed.

**Design doc** — [ ] summary for zero context [ ] goals and non-goals [ ] contentious-issues
section [ ] alternatives table [ ] API surface sketched [ ] decisions from chat recorded.

**Postmortem** — [ ] narrative, consequence-first [ ] contributing factors, not one root cause
[ ] how detected [ ] where we got lucky [ ] what helped and hindered [ ] actions already taken
logged [ ] no person-blame action items [ ] tagged and searchable.

**Docs** — [ ] four quadrants on separate pages [ ] structure declared on landing page
[ ] tutorial tested end to end recently [ ] how-tos titled "How to X" [ ] warnings before the
risky step [ ] docs part of the merge gate.

**Grant / pitch** — [ ] funder vocabulary harvested [ ] familiar + twist pitch [ ] Problem →
Approach → Results → Impact [ ] discriminator table [ ] sections mirror scoring criteria
[ ] weaknesses named with coverage [ ] informed-outsider edit pass [ ] funder's AI-use rules
checked (section 8).

**Diagram** — [ ] one obvious entry point [ ] intentional flow [ ] legend for every colour
[ ] current vs proposed contrast where a change is argued [ ] result labelled on the chart, not
in the caption. *(Dedi)*

---

## 5. Failure modes to hunt for in reviews

- Openings: "This document aims to explore…", "In recent years…", a definition or history;
  "there is a gap" where a costly error could be named; more explanation in answer to "why
  does this matter?".
- Docs: a tutorial with options, a how-to stuffed with explanation, everything in reference.
- Decisions: the contentious point buried in a "Note:"; no goals; a strategy with no trade-off
  or an imported diagnosis; slides hiding missing logic; pre-reads nobody reads.
- Incidents: "mistakes were made"; one "root cause"; five whys only; rotting action items.
- Polish: mismatched counts ("three contributions", four described), vague "significant
  impact", multi-author redundancy, robo-writing.

---

## 6. Where the teachers disagree, and how to resolve it

- **Short vs long sentences.** Plain-language courses say keep it very easy and short
  (freeCodeCamp); McEnerney says long sentences grade importance and are fine when value appears
  along the way. Resolve: short and imperative for instructions; varied length for arguments.
- **Third person vs "we".** freeCodeCamp prescribes impersonal third person; Pinker wants agents
  doing actions. Use "we" and active agents in engineering docs (an academic convention loses).
- **Root cause vs contributing factors.** Mihailescu asks for "the root cause" though his own
  example has several; Osman (via Leveson) rejects one root cause. Use contributing factors.
- **Templates vs readers.** freeCodeCamp insists on fixed report sections; McEnerney says rules
  serve high-volume, low-value writing only. Use fixed sections (Context, Goals, Alternatives) for
  scannability, but write each section for the named reader.
- **Doc weight.** Amazon spends about a week on a memo; Mihailescu warns docs slow small teams and
  become promotion artifacts. Match weight to reversibility and blast radius.

---

## 7. Applying this to Sam's work

- **Trameter design docs** (supplier adapters, booking flow, master location dataset, Drive
  Button): open with the costly instability ("supplier availability responses disagree with our
  cached prices, costing N failed bookings a week"; fill N from real data), goals like "never
  auto-merge two distinct airports", and a concrete case ("two GTFS stops 30 m apart are the same
  ferry terminal") instead of "spatial deduplication of entities".
- **Trameter docs and strategy:** split integration docs into the four quadrants; write a one-page
  engineering strategy with its trade-off and written exceptions; synthesise existing design docs
  with "write five, synthesise".
- **Postmortems** for bad data pushes, booking failures or broken matching runs: narrative,
  contributing factors, "where we got lucky", and the review or test gate that would have caught
  an AI-generated bug. Keep `incidents/` tagged per repo.
- **Tereka:** user help as tutorial ("your first budget, a visible win per step"), how-tos from
  real WhatsApp support questions, explanation of why the method works. Lead copy with what
  Nigerian savers value, learned from them, not a generic "simple language" rule.
- **Riselist:** client proposals in the "You asked whether…" pattern; client reports that climb
  from informational (views) to examinational (why) to analytical (what to do next).
- **Skill files:** the reader is an agent with a task. Front-load the trigger and goal; keep
  instructions as how-to and reference, with the why in a separate section or file; define
  internal names; update the description whenever behaviour changes.

---

## 8. Not covered by the sources, but know this (reviewer additions, late 2026)

None of this comes from the 16 videos; do not credit it to the teachers.
- **AI drafts are first drafts.** LLM prose drifts to robo-writing: stock openers, triads,
  "it's not X, it's Y", hedged summaries, confident invented details (API fields, numbers,
  citations). Run the section 2 passes, then verify every fact, endpoint and figure against the
  source. In Sam's own voice (Substack, LinkedIn) use the biodun-voice skill.
- **Agents are now a reader community.** Write `AGENTS.md`/`CLAUDE.md` and SKILL.md files as
  how-to + reference: trigger and goal first, exact commands, constraints stated as rules with
  the reason, depth pushed to linked files (progressive disclosure). Tool and MCP descriptions,
  OpenAPI `description` fields and error messages are docs an agent acts on; vague ones cause
  wrong calls. Many docs sites now also publish `llms.txt` and plain-Markdown page copies.
- **Docs as code.** Markdown/MDX in the repo, reviewed in the same PR. Common sites: Docusaurus,
  Astro Starlight, Mintlify, Sphinx; Material for MkDocs entered maintenance mode in late 2025
  (its team now builds Zensical), so check before starting a new one. Lint prose with Vale
  using the Google or Microsoft style rules (those guides settle most style arguments), check
  links (lychee), run code samples in CI. Generate API reference from OpenAPI (3.1 widely
  supported; 3.2 released Sept 2025) with Redocly, Scalar or similar.
- **Decision records.** Next to design docs, keep short ADRs (Nygard: context, decision,
  consequences) numbered in `docs/adr/`; supersede, never edit, an accepted one. The cheapest
  way to give future engineers and Claude sessions the *why*.
- **Product writing (microcopy).** Error messages say what happened, why, and what to do next,
  in the user's words ("Your card was declined by your bank. Try another card or call them."),
  never a raw supplier code. Button labels name the action ("Book for ₦45,000", not "Submit").
- **Changes and incidents in public.** Changelogs grouped Added/Changed/Deprecated/Removed/Fixed
  (Keep a Changelog); deprecations carry a date and a migration path. During an incident, post
  updates on a fixed cadence (impact, known, unknown, next update time); the customer-facing
  summary afterwards is a different document from the internal narrative.
- **Measure docs** by support-ticket themes, zero-result searches and time to first successful
  API call. **Global readers:** descriptive link text, alt text, "4 Dec 2026", ₦/US$, WAT.
- **Grants: check the funder's AI rules.** NIH (from Sept 2025) will not treat applications
  substantially developed by AI as original and caps PIs at six applications a year; other
  funders publish their own rules. Read the call's AI clause before Claude drafts anything.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Google — design docs as trade-off records (2020).** Malte Ubl's account lists the usual
sections: context and scope, goals and non-goals, the design, alternatives considered, and
cross-cutting concerns (security, privacy, observability). Big projects run about 10–20 pages;
a 1–3 page "mini design doc" covers smaller changes. A doc that only says how to build
something, with no trade-offs, is a sign you did not need one. **Lesson:** add a
cross-cutting-concerns section to Trameter booking and supplier docs, and skip the doc when
nothing is contested. Source: [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)

**Uber — RFCs that scaled with the company (2018).** Started when engineering was small, as an
email to every engineer; it moved to per-domain mailing lists, gained backend and mobile
templates (about 11 sections each, e.g. SLAs, load testing, accessibility) and later tooling
to search and approve plans, carrying it from tens of engineers to the low thousands.
**Lesson:** start the written-plan habit while the team is two people (Sam plus Claude); it is
far harder to introduce later. Source: [Scaling Engineering Teams via RFCs](https://blog.pragmaticengineer.com/scaling-engineering-teams-via-writing-things-down-rfcs/)

**Basecamp — Shape Up pitches (2019).** Every pitch has five parts: problem (a specific story of
why today fails), appetite (time the team will spend), solution, rabbit holes, and no-gos.
Pitches are read asynchronously; comments add information, and the decision happens at a short
"betting table". **Lesson:** "appetite" and "no-gos" are goals and non-goals with a budget;
use this shape for Tereka and Drive Button feature proposals. Source: [Shape Up, ch. 6: Write the Pitch](https://basecamp.com/shapeup/1.5-chapter-06)

**Paystack — docs built from African developers' feedback (2024).** Paystack rebuilt its docs
around tasks (accept payments, send money, identify customers), with "In a nutshell" summaries,
runnable sample apps and a feedback form on every page. In 2024 its developer-relations team ran
15 interviews and a 194-response survey across Nigeria, Ghana, South Africa and Kenya: payment
flows were well covered, but refunds and disputes were not, and many developers did not know
the CLI and SDKs existed. **Lesson:** ask users which tasks the docs miss; for Trameter and
Tereka, document the after-payment paths (refunds, cancellations). Sources: [New Paystack docs](https://paystack.com/blog/product-engineering/docs), [DX roadmap](https://paystack.com/blog/engineering-design/developer-experience)

**Atlassian — a vague handoff deleted 883 sites (2022).** One team asked for a legacy app to be
deleted but supplied site IDs; the script removed 883 sites for 775 customers, and some waited
up to 14 days. Review checked the endpoint, not the IDs. The deletion also wiped customer
contact details, and Atlassian admits it should have communicated broadly much earlier, with
rough timelines and confidence levels. **Lesson:** a request that triggers destructive work must
name the exact object type ("app ID, not site ID"); state uncertainty early in incident
updates. Source: [Post-Incident Review on the April 2022 outage](https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage)

**GitLab — the outage run in public (2017).** An engineer wiped the primary database instead of
the secondary; about 300 GB was gone and each backup method turned out to be broken or partial.
GitLab kept a public Google Doc of progress and livestreamed recovery (peak about 5,000
viewers). The live doc first named the engineer; GitLab said it would redact names in future.
**Lesson:** live incident notes are a document too; write them blameless from the first line.
Source: [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)

**Cloudflare — same-day postmortem (2025).** A database permissions change doubled the size of
a Bot Management feature file past a 200-feature limit, and core traffic failed from 11:20 UTC;
the team first suspected a DDoS. The CEO's postmortem came out the same day with a timestamped
timeline, an impact table per service, the faulty query, an apology and four follow-ups.
**Lesson:** speed plus concrete mechanism builds trust; a Trameter supplier or booking outage
note should name the change, the limit it broke and what users saw. Source: [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/)

---

## 9. Where to look in `references/`

| File | What it covers |
|---|---|
| `writing-a-mcenerney-procida.md` | McEnerney ×2 (reader value, problem/instability/cost, value words, opening hierarchy, topic and stress positions); Procida ×2 (four documentation quadrants, testing tutorials, measuring docs by support load) |
| `writing-b-procida-pinker-mihailescu-cain.md` | Procida documentation-driven development (docs as merge gate, informing not content); Pinker ×2 (classic style, curse of knowledge, topic → focus, zombie nouns, usage); Mihailescu design docs (contentious issues, summary, API surface, sizing); Cain design docs (setting → story → system, goals per page, familiar + twist) |
| `writing-c-freecodecamporg-pinker-dedi-larson-anderson-mihailescu.md` | freeCodeCamp technical writing (definitions, notices, imperative steps, report types, executive summary); Pinker with Abramson (lead with the answer, cold readers); Dedi decision-facing writing (discriminators, diagrams vs tables, Problem → Approach → Results → Impact); Larson engineering strategy; Anderson Amazon six-page narrative and PR/FAQ; Mihailescu blameless postmortems; Osman incident analysis as interview-driven narrative |
