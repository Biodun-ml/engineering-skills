# writing-a — cross-cutting principles

1. **Value beats clarity, organisation and persuasion.** Clear-but-useless is useless. Value lives in a specific community of readers, not in the text. Pick the reader before writing. (McEnerney, Craft of Writing Effectively)
2. **Nobody is paid to read you any more.** School readers were paid to care; professional readers slow down, misunderstand, get irritated, then stop. Every part of the document must pay its way. (McEnerney, both talks)
3. **Writing is changing readers' thinking, not conveying yours.** Drop "demonstrating what I know" habits: definitions up front, method dumps, "this paper is about X". (McEnerney, both talks)
4. **Open with the reader's problem: instability + cost/benefit.** Use tension words (but, however, inconsistent, anomaly) and community words (widely, accepted, reported). Problem first, then solution. Avoid the "martini glass" opening. (McEnerney, Craft)
5. **"Error" beats "gap".** "There's a gap" assumes bounded knowledge and rarely creates value. "What you believe is wrong, and it costs you" does, delivered in the community's polite code. (McEnerney, Craft)
6. **Argue, don't explain, to expert readers.** Predict their doubts. When someone says "I don't see why this matters", more explanation makes it worse; show the problem. "More background" usually means "show me the problem". (McEnerney, Craft)
7. **Openings ranked:** about X < argues X < answers a question < answers *your* question. Lead with the reader's own question ("You asked whether..."). Readers distrust documents by default. (McEnerney, Beyond the Academy)
8. **No writing rule is meaningful without "for which readers, for what function?"** Jargon, sentence length, passive voice and "and"/"because" openers are techniques, not rules. (McEnerney, Beyond the Academy)
9. **Topic and stress positions.** The subject sets what a sentence is about, so put what the reader cares about there. The end of the sentence carries emphasis. Concision means reader processing time, not word count. Diagnostic: underline every sentence subject. (McEnerney, Beyond the Academy)
10. **Harvest the community's value vocabulary.** Circle value words in published or accepted texts from your target venue (about 15 minutes a week) and keep a list. Check your first two paragraphs against it. (McEnerney, Craft)
11. **Ship to move the conversation forward.** A perfect document in a drawer has zero value. (McEnerney, Craft)
12. **Documentation is four things, not one:** tutorials (learning), how-to guides (a problem the user already has), reference (information about the machinery) and explanation (understanding, the "why"). Each needs its own mode of writing. (Procida, PyCon AU and PyCon 2017)
13. **Keep the quadrants separate.** Neighbouring quadrants pull on each other (practical vs theoretical, studying vs working), and content in the wrong quadrant makes docs worse. Material can be fixed by moving it, without writing anything new. (Procida, both)
14. **Tutorials are the hardest and the most important for adoption.** They need to be concrete, follow one path with no options, give a visible success at every step and repeat on every platform, and they should explain only what's essential. They decide whether learners become users. (Procida, both)
15. **How-tos are titled "How to X".** They assume competence, put usability before completeness, adapt to nearby cases and contain no explanation. (Procida, both)
16. **Reference mirrors the code structure**, is as consistent as a dictionary and is always accurate. Without other quadrants, everything ends up in reference. (Procida, both)
17. **Test docs like code and measure them by support load.** Run tutorials end to end as a beginner on a schedule. Mine forum and chat questions for missing how-tos and tutorial gaps. Support questions shifting from basic to novel is the success signal; page views undervalue explanation docs. (Procida, PyCon 2017 Q&A)
18. **Declare the structure on page one** to get a team to adopt it. Ship the restructure rather than debate it. (Procida, PyCon 2017 Q&A)

## Larry McEnerney (UChicago Writing Program) — LEADERSHIP LAB: The Craft of Writing Effectively (https://www.youtube.com/watch?v=vtIzMaLkCaM)
**Writing is not conveying your ideas; it is changing what a specific community of readers thinks, and it only works if those readers find it valuable.**

- Mental models / first principles:
  - Expert writers use writing to *think*. That generates text along a "horizontal axis" (the writer's thinking order), but whether a text works depends on the "vertical axis" (how readers move through it looking for value). Expert thinking patterns systematically interfere with expert reading patterns, even when readers are also experts.
  - What happens to a reader you interfere with, in order: they slow down (reread), they misunderstand, they get irritated, they stop. Readers only push through when they *must* (paid, graded). Teachers were paid to care about you; nobody in the professional world is. Rules you learned in school were built for readers paid to care.
  - Four qualities: clear, organized, persuasive, valuable. Value dominates; clear-and-useless is useless. Value is not in the text, it is in a particular community of readers. The same text can be essential to one community and worthless to another, so "which journal/reader?" is the first question, not an afterthought.
  - "New" and "original" are not value. Counting people in a room creates new knowledge nobody cares about. Knowledge is what a community of people in a conversation says it is; the conversation moves through time and also discards stuff.
  - The function of a text: help a particular set of readers understand better something they want to understand well (non-academics: fix a problem they care about). Not "preserve my ideas" or "share my feelings". The job is to move the conversation forward, which a perfect draft in a drawer cannot do (anecdote: a former student with a 400-page book was told simply "You're done").
  - Professional readers' function is to *challenge* you (Western academic norm: nothing counts as knowledge until challenged by someone competent). So you cannot just explain; explanation only works *inside* already-established value and persuasion. Ask "why should I think that?", not "why do you think that?".

- Mechanisms:
  - Value is signalled by a community-specific "code" of words. In the biology grant example, version B wins over A purely through words like "nonetheless", "widely reported", "accepted model", "however", "although", "inconsistent", "anomaly". Two word classes:
    1. Community words ("widely", "accepted", "reported") that show a group of people who care.
    2. Instability words ("but", "however", "although", "inconsistent", "anomaly") that create tension. Contrast with pure flow words ("and", "because", "if") which add no value.
  - Problem-first opening, not "martini glass" (general background -> thesis -> generalization). Structure: problem (instability + cost/benefit to readers) -> solution/thesis. A thesis only reads as a solution if the reader has first seen the problem.
  - Problem = instability + consequence. Code the consequence either as a *cost* to readers if unresolved, or a *benefit* if resolved. Check which one your target venue tends to use and copy the pattern.
  - "Gap" framing is weak: it assumes bounded knowledge (crossword puzzle); with infinite knowledge, filling one gap leaves infinite gaps. "Error" framing (the community believes something wrong, and it costs them) is stronger. Words like "rarely" often encode a gap.
  - Telling powerful readers they are wrong is done in code: deferential acknowledgement, then the specific thing that's wrong, then an *argument* (anticipate their doubts), not an explanation.
  - A professional literature review is not a list ("in 1998 X said..."); it layers tensions between sources to enrich the problem and raise its costs ("and that means we are wrong too as we build on it").
  - Introductions name the communities being addressed (Sewell example: narrative historians and historical sociologists, two sentences each). Interdisciplinary work is hard because each community defines problems and arguments differently.
  - When reviewers say "give more background", they usually mean "I can't tell why this matters"; the background they need is a problem, not history.
  - Tutino example: after ~3 years, a final reviewer pointed out his data implied the field's view of the Hidalgo Revolt was wrong; that realisation, reached last in his thinking, became his first sentence.

- Decisions & trade-offs:
  - Rules vs readers: rules are fine for high-volume, low-value writing (routine memos). For high-value work, think about specific readers instead.
  - Gap vs error: gap feels safe but often fails to create value; error risks offending but is how nearly every published article opens. Not challenging at all guarantees rejection.
  - Writing to think is necessary; the cost is that the draft is in thinking order and must be reorganised for the reader.

- Rules of thumb / checklist:
  - Name the reader community before writing. Ask: what do they believe, what do they doubt, what do they care about?
  - Open with a problem located in what readers care about (not your curiosity: "ever since I was young I've been fascinated by..." is the wrong location).
  - Spend ~15 minutes a week circling value words in published texts from your target venue; build a word list; before submitting, check you can circle ~10 in your first two paragraphs and add them if not.
  - Don't open with a definition or general background (that's demonstrating knowledge to a grader).
  - Argue, don't explain, to readers who know the field: predict their doubts.
  - Ship: the goal is moving the conversation, not perfection.

- Failure modes & gotchas:
  - Answering "I don't see why this matters" by explaining more; it makes things worse.
  - Writing "this important study" instead of showing why it matters.
  - Continuity/consistency language in the opening where readers hunt for instability: they quit after two paragraphs.
  - Standardized-test training teaches writing for a generic reader, which doesn't exist.
  - (note: framing is academic/US-centric and he acknowledges real ethical tension in "give those with power what they want"; the mechanics transfer well to business writing.)

- Relevance to Sam:
  - Design docs / RFCs for Trameter: first paragraph should state the instability (e.g. "supplier X's availability responses are inconsistent with our cached prices, costing N failed bookings/week") before describing the design. No preamble on what GeoNames is.
  - Grant applications and pitches (Tereka, Riselist, Trameter): locate the problem in what the funder cares about, using their own vocabulary; read 5–10 funded proposals or the funder's call text and harvest their value words. Prefer "the current approach is wrong and costs X" to "there is a gap".
  - Strategy memos: name the audience (founders, engineers, investors) explicitly; each is a different community with different doubts.
  - Skill files/READMEs: the reader is an agent or engineer with a task; value = solving their problem, not displaying what Sam knows.
  - Postmortems: frame the incident as instability in a belief the team held ("we assumed retries were idempotent").

## Larry McEnerney (UChicago Writing Program) — LEADERSHIP LAB: Writing Beyond the Academy 1.23.15 (https://www.youtube.com/watch?v=aFwVf5a3pZM)
**Outside school no one is paid to read you, so every part of the reading process must feel valuable to a specific reader; style "rules" are really techniques for controlling that process.**

- Mental models / first principles:
  - Students have written for ~20 years but never "really" written: their readers were paid to assess them. That leaves bad habits, not neutral ones: writing to demonstrate what you know. After school, readers effectively demand payment (their time) before they read. The hardest transition is school -> work, not high school -> college.
  - He borrows Wittgenstein's "form of life"/"language game": school writing and professional writing are different games with different rules of success.
  - Text-based advice ("no jargon", "short sentences", "no passive voice", "max six sentences per paragraph", "have a thesis") is meaningless until you specify *which readers and what function*. Language is not rule-following; it's a technique for controlling a reader's reading process.
  - Readers do not trust you. They have read many useless documents (clients pay lawyers for useless memos). Signal from sentence one that the text is about their need.
  - Language is social: a relationship between writer and readers, not a window into the writer's head.

- Mechanisms:
  - Same writer (economist Roger Myerson), three venues: a theory journal, a New York Times op-ed, a conflict-resolution journal. Surface differences (equations, sentence length, starting sentences with "And"/"Because") are effects; what's constant is that each opening creates value for that venue's readers.
  - Sentence length: journal readers will push to the end of a 3–4 line sentence where the value sits; a commuter reading an op-ed won't. You can still write long sentences for busy readers if value appears in parts along the way.
  - Stress position: English puts emphasis at the *end* of a sentence (not the start). Many short sentences = many stress points; over pages everything screams "important" and nothing is. Long sentences let you grade importance (Lincoln's second inaugural closing sentence builds to "lasting peace").
  - Topic/focus position: the grammatical subject (about 4 of 5 times) tells the reader what the sentence is about; it is "invisible" but frames how the rest is processed. "The dog chased the cat" vs "The cat was chased by the dog": neither is more concise in the abstract. If the reader cares about the cat, the active version forces a double parse. Concision = reader processing time, not word count.
  - Diagnostic: underline the subjects of every sentence in a passage. Book-of-Amos example: version A's subjects are prior *studies*, B's are the *book*, C's are *we readers*. Each suits a different audience. Put what your readers care about in subject position.
  - Opening hierarchy: (1) "this paper is about X" (no role for the reader; invites "I don't care about X") < (2) "this paper argues X" < (3) "this paper answers a question" < best: "this paper answers a question *you* have" (or one you should have).
  - Myerson's word choice "tools" (vs "ideas") signals usefulness. His next sentence ("it is unrealistic to assume every player knows all other players") describes the *readers' assumption* and calls it wrong, politely.
  - Inside academia ~85% of papers open with "I know what you think, and you're wrong". Outside, value is more varied: "I know what you need and this provides it".
  - Urgency/tension draws readers (crisis, seize; no one reads "Yesterday nothing changed"). Op-eds have to entertain/distract; that is a real reader value, not cynicism.
  - Lawyer memo example: "The following discussion outlines obligations concerning overtime under FLSA..." vs "You asked whether the new wage-and-hour laws will affect your obligation to pay overtime..." The second puts the client's question first.
  - Anecdote: his mentor published a 15-page article arguing grammar rules aren't rules, planted 100+ "errors" (one sentence with 7, including subject-verb disagreement); readers noticed none until told.

- Decisions & trade-offs:
  - Jargon: not banned. Some jargon signals value to insiders; some destroys it. Choose per reader.
  - Short sentences are easier to make valuable (lower skill needed) but flatten emphasis; long ones need skill to front-load value.
  - Active vs passive: choose by which entity the reader wants as topic.
  - "Write for a sixth-grader": wrong; write for your actual readers and what they value.

- Rules of thumb / checklist:
  - Before any writing advice, ask "for which readers, for what function?"
  - First sentence states the reader's question/need, not the document's topic. Avoid "tell them what you're going to tell them".
  - Underline sentence subjects; make them things readers care about.
  - Put the key point at the end of the sentence (stress position).
  - Use words implying use (tools, decide, cost) over words implying contemplation (ideas, concepts).
  - Kill "demonstrating" passages (here's what I know, here's my method) unless the reader needs them.

- Failure modes & gotchas:
  - Blaming readers ("they're not rigorous") when they stop reading.
  - Op-ed drafts that are rigorous but boring never get read.
  - Assuming the reader remembers their own question.
  - (note: the transcript is auto-captioned; names like "Vickenstein" = Wittgenstein, "Zenapon"= Xenophon.)

- Relevance to Sam:
  - API docs/READMEs for Trameter integrations: open with the reader's task ("You want to check live availability for a Viator product"), not "This module provides...".
  - Postmortems and design docs: run the underline-the-subjects test. Subjects should be the system/users the reader cares about, not "we tried...". For exec readers, subject = customer impact; for engineers, subject = component.
  - Pitch decks/grants/Riselist client proposals: client memo pattern ("You asked whether...") directly applies; readers distrust vendor documents.
  - Skill files: front-load the trigger condition and the user's need; place the key instruction at sentence end for emphasis; avoid uniform short bullet "shouting".
  - Tereka copy for Nigerian users: no generic "simple language" rule; learn what these users value (control, avoiding month-end shortfall) and lead with it.

## Daniele Procida (PyCon AU) — What nobody tells you about documentation (https://www.youtube.com/watch?v=t4vKPhjcMZg)
**There is no single thing called "documentation": there are four kinds (tutorials, how-to guides, reference, explanation/"discussion"), each serving a different user need, and they must be kept separate.**

- Mental models / first principles:
  - Docs decide adoption: if documentation is inadequate, people pick another tool; even captive users (employees) use the software poorly. Most teams try hard and still fail because they do it the wrong way, not because of low effort. The right structure is also *less* work to write and maintain.
  - Treat technology as a craft/skill, not machinery. Skills are learned by doing, from the concrete and particular to the general and abstract.
  - Four functions -> four modes of writing:
    - Tutorials: learning-oriented (teaching a child to cook).
    - How-to guides: problem-oriented (a recipe).
    - Reference: information-oriented (an encyclopedia entry about an ingredient).
    - Discussion/explanation: understanding-oriented (a book like Harold McGee's *On Food and Cooking*).
  - The axes: tutorials + how-to = practical steps; how-to + reference = what you need while working at the keyboard; reference + explanation = theoretical knowledge; tutorials + explanation = useful while studying. These overlaps create a "gravitational pull" that blurs the quadrants; the writer's job is to resist it.

- Mechanisms:
  - Tutorials: lessons that lead the reader by the hand through a meaningful exercise (not the real task). Goals: build confidence (in themselves, the tool, and you), produce a small visible success at every step, be repeatable on every platform every time, let the learner leave midway and easily return. The teacher chooses everything: no options, no alternatives, minimal explanation. What's taught matters less than the learner enjoying it and returning. A bad/missing tutorial means no new users; hardest quadrant to do well.
  - How-to guides: ordered steps solving a specific real-world problem the user can already articulate (how to create a web form, enable LDAP auth, plot 3D data). Start from a reasonable point, not from zero. Must be reliable, not bulletproof; allow some flexibility to adapt. Practical usability beats completeness. Title them "How to X" (not "X" or "Creating X").
  - Reference: austere, accurate description of the machinery (classes, functions, APIs, commands, fields). Structure mirrors the codebase. Dictionary-level consistency in tone and structure. Examples okay; no concept teaching, no task instructions, no opinion. Must stay in sync with code.
  - Discussion/explanation: background, design decisions, history, alternatives (e.g. several deployment options), conflicting opinions (e.g. where tests should live), connections to other topics. No instruction, no technical description. Hard to write because there's no built-in goal; you face a blank page.
  - Make the structure explicit in the docs' landing page so future contributors keep it (he did this for Django and Django CMS).

- Decisions & trade-offs:
  - Tutorial vs how-to: in a tutorial the author knows the questions and decides for the learner; in a how-to the user brings the question. Mixing them is the most common failure.
  - Adding material in the wrong quadrant makes docs *worse* (harder to use and maintain): documentation technical debt.
  - Reference-only docs: tempting for developers who already understand the system, but then teaching and problem-solving content leaks into reference and degrades it.

- Rules of thumb / checklist:
  - For every page ask: is the reader studying or working? Do they need practical steps or theoretical knowledge? Place it accordingly.
  - Tutorial: concrete, one path, test on every platform, a visible success per step, explain only what's strictly necessary.
  - How-to: title "How to <goal>", steps in order, assume competence, link out to explanation instead of inlining it.
  - Reference: mirror code structure; generate/validate from code where possible; keep consistent.
  - Explanation: answer "why"; include alternatives and trade-offs.
  - State the four-part structure explicitly at the top-level index.

- Failure modes & gotchas:
  - Programmers' urge to explain inside tutorials and how-tos; explanation gets in the way of action.
  - Wikis invite dumping mixed content; fixing requires actively reorganising and constant maintenance. Tools with explicit structure (reStructuredText/Sphinx toctrees) hold the line better.
  - Even a decent tutorial still loses some users; test with real beginners.
  - (note: Procida later renamed this "Diátaxis" and the fourth quadrant "Explanation"; see diataxis.fr. Talk predates that naming.)

- Relevance to Sam:
  - Trameter internal docs (supplier integrations, GeoNames pipeline): split into a tutorial ("run the location pipeline on a sample of 10k rows and see a match"), how-tos ("How to add a new supplier mapping", "How to backfill RateHawk hotels"), reference (API endpoints, schemas, config flags, generated from code), and explanation (why chunked parallel matching, why the master dataset is keyed as it is).
  - Skill files for Claude are mostly how-to + reference; put "why" material in a separate section or file so instructions stay crisp.
  - Tereka user help: onboarding tutorial (create your first cups budget in 3 minutes with a visible win per step), how-tos ("How to split salary into cups"), reference (field definitions), explanation (why the cups method works).
  - Riselist client onboarding docs: same split; a clean how-to list reduces support DMs.
  - Design docs/RFCs are mostly explanation; keep step-by-step runbooks separate (how-to).

## Daniele Procida (PyCon 2017) — How documentation works, and how to make it work for your project (https://www.youtube.com/watch?v=azf6yzuJt54)
**Earlier delivery of the same four-quadrant model; the main talk overlaps heavily with the PyCon AU version above, so these notes record only what is added or sharper here, mostly from the Q&A on maintenance, adoption and measurement.**

- Mental models / first principles:
  - Same thesis: four functions (tutorials, how-to, reference, discussion/explanation), each its own writing mode, kept strictly apart. He stresses better docs may need *no new words*, just moving existing material to the right place.
  - Tutorial goal stated plainly: get the learner *started* on the journey, not make them an expert. Confidence has four targets: the docs, the software, the teacher, and themselves.
  - He presents the framework as new and asks for critical feedback (it later became Diátaxis).

- Mechanisms:
  - Why tutorials rot: they must work end-to-end for every OS and toolchain while dependencies keep changing. His team's fix: roughly every week someone in the company runs one tutorial start-to-finish exactly as a beginner would. It's costly but it's the only reliable check.
  - Why reference gets bloated: it's the section developers *know* they must update when code changes, so everything else gets dumped there unless other quadrants exist.
  - Adoption tactic: he merged his own pull request declaring the structure on the docs' front page; once written on page one, people follow it. Django and Django CMS spell the structure out explicitly.
  - Measurement: no formal metrics. Signal used: support questions on the project's IRC channel fell sharply. Remaining questions shifted from "things that were in the docs but in the wrong place" to harder, novel questions. Explanation pages get few hits by nature (read once), so page views undervalue them.

- Decisions & trade-offs:
  - Stack Overflow / Q&A forums vs docs: forums are not documentation (unstructured, don't build trust), but their questions are a diagnostic: many getting-started questions = weak tutorials; recurring task questions = missing how-tos.
  - Bot/chat-delivered "nuggets" instead of pages: he disagrees for tutorials, since learning requires doing along a path a teacher designed; only humans could do that well (2017 view). (note: by late 2026, LLM assistants and docs chatbots are routine and handle how-to/reference retrieval well; his point still holds that a designed, tested learning path is not replaced by Q&A retrieval. Diátaxis-structured docs also make far better RAG sources because each chunk has one purpose.)
  - "Standardization is too hard": counter that the structure makes writing and maintenance easier and can be applied by reshuffling.

- Rules of thumb / checklist:
  - Schedule recurring "beginner walkthroughs" of tutorials; treat a broken step as a P1 doc bug.
  - Mine support channels/forums for missing how-tos and tutorial gaps.
  - Judge explanation docs by drop in conceptual confusion, not page views.
  - Declare the structure on the first page of the docs and enforce in review.
  - Title how-tos as "How to X".

- Failure modes & gotchas:
  - Code changes silently break tutorials (no test catches them).
  - Treating Q&A threads as a substitute for docs.
  - Measuring all quadrants with the same metric.

- Relevance to Sam:
  - Trameter/Tereka: add automated or scheduled "fresh-machine" runs of onboarding tutorials (CI job executing tutorial code blocks; doctest/notebook execution), since he and Claude change code fast.
  - Use support WhatsApp/DM questions from Tereka users and Riselist clients as the backlog for how-to guides.
  - For Claude-facing skill files and RAG over internal docs, single-purpose pages per quadrant improve retrieval precision.
  - When pushing a docs standard to Trameter colleagues, just ship the restructure with the structure stated at the top rather than debating it.
