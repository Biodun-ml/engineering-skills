# ux-2 — cross-cutting principles

1. **Start from a people problem, stated in the user's words, and prove it is real before building.** Human wording, no solution baked in, not about "us winning", gets at the *why*, can be emotional/social. Requests ("add Dislike") are suggestions; dig for the problem underneath. Look for what users already hack (Groups You Should Join drove 1/3 of joins). — Zhuo; Norman (find the right problem); Tim Brown (never solve the problem you're given).
2. **Define success before launch, and pick metrics that promotion can't fake.** Meaningful joins still active at ~3 months; net-new usage, not one-for-one substitution; repeat use; both sides of a two-sided product (posters and receivers, broadcasters and viewers). — Zhuo; Yablonski (success = users closer to their goals, not time in app).
3. **Users bring mental models from everywhere else; reuse conventions and avoid abrupt redesigns.** Jakob's Law; mental-model discordance (Snapchat's overnight redesign vs YouTube's opt-out period); learned signifiers like ▶/❚❚ get reused. — Yablonski; Norman/Udacity; Nielsen #4 (consistency and standards).
4. **Every action needs an affordance (possible for *this* person), a signifier (what and where), and a fit with the conceptual model.** Hidden actions (click-anywhere, long-press, secret car gestures) are fine as accelerators only when a visible path also exists. — Norman/Simsarian; Wroblewski (gestures as keyboard shortcuts); Nielsen #7.
5. **Immediate feedback, nothing hidden.** Creators and users need to see the effect of each change instantly; on touch screens elements must react the moment a finger lands and follow it. Keep system status visible. — Bret Victor; Wroblewski; Nielsen #1.
6. **Show the data, show comparisons; map time to space.** Leave a ghost of the previous state when tweaking; draw past/future trails for anything that unfolds over time. — Bret Victor.
7. **Cut choices and load: decision time grows with number and complexity of options.** Small, *right* sets (Reactions cut to 6 instead of ~20); team rule "max 3 choices, explanations ≤80 chars"; one primary action per page. — Yablonski (Hick's Law); Zhuo; Schoger; Nielsen #8.
8. **Progressive disclosure and just-in-time education beat front-loaded tours.** Slack's Slackbot-first onboarding, Google's filters only after a search, contextual tips at the moment a gesture is relevant ("intro tours are intro tests"). — Yablonski; Wroblewski.
9. **Design the peak and the end.** People remember the most intense moment and the ending (Kahneman's cold-water study). Mailchimp's sweating chimp at Send and high-five after; Uber's transparent wait screen cut drop-off. Use journey maps to find emotional peaks and valleys. — Yablonski.
10. **Touch-first sizing and input.** Mis-taps spike to ~20% at 5 mm targets; ~10 mm (≈ 44 pt / 48 dp) keeps errors under 1%; ~2 mm gaps; larger for frequent, risky, edge or sequential actions. Keyboard is the last resort (auto-detect, sliders, taps). Big targets work for mice; small ones fail for fingers, so lead with touch, which also forces simplification. — Wroblewski.
11. **Content is the interface.** Reduce chrome (WIMP); let people manipulate the content directly; use gesture direction as intent (show the toolbar when scrolling up). — Wroblewski.
12. **Hierarchy comes from de-emphasis.** Lighter, smaller icons than text; tiny uppercase labels with added tracking; big, high-contrast values; demote secondary buttons; white cards on a grey canvas; shadows instead of borders; around 3 greys matched to the brand's warmth. — Schoger; Kennedy ("design judo": style B to make A work).
13. **Every kind of space has a reason.** Letter spacing serves legibility (tighten large display text about −1%, add 3–4% to small caps); line height serves readability (long lines need more, big headings about 100%); space between elements shows how related they are. Fix reading width before font size. — Kennedy; Schoger.
14. **Typography and colour must express the brand and pass accessibility.** Match font shapes to brand adjectives and mine the font for its best weights and italics. Pair fonts using real examples (fontsinuse). When white text fails on orange or yellow, use a lighter tint with dark, warm-tinted text. — Kennedy; Schoger.
15. **Polish through believable materials and one consistent light source from above.** Glass needs something behind it to blur; elevation is shown by shadow blur and opacity; an inset line is darker on top and lighter below. Use these sparingly, as the differentiator once AI makes "good enough" cheap. — Kennedy.
16. **Prevent errors first, then make recovery easy.** Constraints and early warnings (the car dashboard), an obvious emergency exit (undo or back), plain-language errors that name the problem. — Nielsen heuristics #3, #5, #9.
17. **Design for all the people in the system, and for the end goal rather than the tool.** Local optimisation is not global optimisation. A camera's controls only matter because of the photo. — Norman.
18. **Use psychology ethically.** Variable rewards (pull-to-refresh), autoplay and likes can turn products into compulsion loops. Sometimes add friction on purpose, and measure whether users are getting closer to their own goals. Write principles as principle → heuristic → actionable rule. — Yablonski.
19. **Follow one specific, testable principle.** "Did they see the effect immediately? Yes or no." "Is this person trapped in a mode? Yes or no." (Tesler: modeless editing, cut/copy/paste.) Vague goals like "make it simple" don't tell you what to do. — Bret Victor.

**For Sam's products, in short:** Tereka should let people drag money between cups and see the live result (immediate connection, time mapped to space). It needs 48 dp targets, no keyboard where possible, onboarding that starts with one core action, a satisfying month-end moment, and success measured by goals met. Trameter booking should show its status and be open about the wait after payment (Uber pattern), end on a clear confirmation, use autocomplete in search, and give each result card one CTA. The Drive Button is a two-sided product (readers and bloggers), so track both sides. It needs a strong signifier and a ≥48 dp target, and must hold up visually on any blog background. The Riselist site should be touch-first, with one primary CTA and a font chosen for the brand.

---

## Jon Yablonski — Laws of UX: Using Psychology to Build Better Products (https://www.youtube.com/watch?v=FVOTfT2IIIk)
**Design around the mental blueprint humans share (mental models, biases, working-memory limits) instead of making people bend to the tech, and use that psychology ethically and operationally via team design principles.**

- **Mental models / first principles**
  - Technology and conventions change; human cognition (how we perceive, process, decide) barely does. That is why psychology heuristics are timeless and apply equally to web, mobile, in-car and VR.
  - About 95% of cognition is estimated to run below conscious awareness. People rely on mental shortcuts (cognitive biases) to avoid being paralysed by thousands of daily decisions. Shortcuts are efficient but sometimes faulty (especially memory), and design either works with or against them.
  - Problem drift: products start by solving human problems and, over time (acquisition, revenue targets), the team's focus migrates to business problems. Quant data tells you *what* (time on app, pages) but not *why* or whether the product is helping the person's life.

- **Jakob's Law** (Nielsen, 2000): users spend most of their time on *other* sites, so they expect yours to work the same way.
  - Underlying concept: a mental model = what a person believes they know about how a system works, carried over from past experience. Users always bring that "baggage".
  - Examples: early web switches/toggles/radio buttons copied physical control panels; a Mercedes seat-control panel shaped like a seat (spatial mapping to an existing model); e-commerce conventions (product tile with prominent price, grid, cart icon top-right, the "cart" metaphor itself). On a shop, the last thing you want is people learning how to use the site instead of buying.
  - **Mental model discordance**: biggest risk in redesigns. YouTube/Google let users opt back into the old version for a period so the new model forms gradually. Snapchat flipped a full redesign overnight; many users left for Instagram and never came back.
  - Paired artifact: **personas**, to escape "as a user I would…" self-referential critique and frame features around real audience needs.

- **Peak-End Rule** (Kahneman): people judge an experience mostly by how it felt at its most intense moment and at its end, not the sum/average.
  - Study "When more pain is preferred to less": group 1 held a hand in cold water 60 s; group 2 did the same 60 s plus ~30 s in slightly warmer water. Group 2 endured more total pain yet remembered it more favourably and were likelier to repeat.
  - Mailchimp: the "Send" moment is a stress peak (no take-backs with email). Freddie the chimp's hand hovers over the red button and sweats more the longer you wait; at the end he high-fives you (an Easter egg: keep clicking until his hand goes red). Brand humour placed exactly at peak and end.
  - Uber Express Pool: research found waiting for pickup was the worst pain point. Combo fix: engaging animation + operational transparency (driver/vehicle details) + a visible progression of steps/distance. This dramatically reduced drop-off during the wait.
  - Paired artifact: **journey maps** — linear timeline by phase, overlay qualitative data, pain points, metrics, and literally see emotional peaks/valleys to fix lows and amplify highs.
  - Q&A note: negativity bias also exists — a single negative moment can outweigh highs (recommended reading: David Dylan Thomas, *Design for Cognitive Bias*).

- **Hick's Law**: decision time increases with the number and complexity of choices.
  - Linked to **cognitive load** = mental resources needed to understand and use an interface. Working memory is like RAM: finite slots; the more occupied, the slower the reaction.
  - Universal TV remotes vs "grandparent remotes" (taped over all unneeded buttons) vs minimal smart-TV remotes.
  - **Progressive onboarding** (Slack): don't front-load a feature tour people must memorise. Drop the user straight in with Slackbot, a safe place to learn the core action (messaging) with no fear of mistakes; reveal other features only after.
  - Google homepage: one input, zero friction; filters (images, news, shopping) appear only after you search. Progressive disclosure of complexity.
  - Paired artifact: **card sorting** — let real users group topics so navigation/IA matches *their* mental model, not the designer's.

- **Ethics (decisions & trade-offs)**
  - Skinner box / variable rewards: pull-to-refresh behaves like a slot-machine lever with variable rewards, which conditions compulsive repetition. Autoplay removes the conscious decision to continue (convenient, but leads to binge rabbit holes). The Like button plays to the need for social affirmation, harming susceptible teens.
  - "Move fast and break things" shipped innocent features to millions without thinking through long-term effects. Counterweight: sometimes deliberately add friction to slow people down and make use more thoughtful (his project Humane by Design).
  - Measure success by whether people got closer to their goals (qualitative: "what were you doing in that time, did it help you?"), not raw time-in-app. Automotive UX is regulated for occupant safety/distraction; consumer apps have no equivalent and could learn from it.

- **Operationalising (rule-of-thumb template)**
  - Posters of the laws in the studio as visual reminders in critiques.
  - Better: team **design principles** in a 3-layer form: *Principle* ("clarity over abundance of choice" — a value chosen over another valid value) → *backed by a heuristic* (Hick's Law) → *actionable rule* ("limit choices to no more than 3 items at a time; give brief explanations of ≤80 characters when useful").
  - Usually one predominant heuristic applies to a given feature with secondary ones around it; whole-product evaluation needs the principle framework.
  - Psychology arguments help break "we've always done it this way" stalemates when there is no data.

- **Relevance to Sam**
  - Tereka: copy conventions Nigerian users already know from banking/fintech apps (OPay, Kuda-style layouts) — Jakob's Law — and avoid surprise redesigns; if you must, offer a fallback period. Progressive onboarding: let a new user do one core action (e.g. split this month's income into cups) before showing budgets/goals/reports. Design the peak (first allocation, month-end review) and the end (a satisfying "you're set for the month" moment). Be wary of streaks/variable rewards that turn a money planner into a compulsion loop; success = users' money goals met.
  - Trameter booking: the wait after "Book/Pay" is the anxiety peak — use Uber-style transparency (status steps, what's happening, confirmation details) and end on a clear confirmation. Search: Google-style single input first, filters after results.
  - Drive Button: the end of the widget flow (booking confirmation) disproportionately shapes how readers and bloggers remember it.
  - Riselist site: card-sort the nav with actual brands/creators; limit primary choices to ~3.

## Bret Victor — Inventing on Principle (https://www.youtube.com/watch?v=PUv66718DII)
**Creators need an immediate connection to what they are making: every change must show its effect instantly with nothing hidden; more broadly, find one specific, testable principle and let it guide everything you build.**

- **Mental models / first principles**
  - Ideas start tiny and fragile; they grow only where the creator can see and shape them. Any delay between "think of it" and "see it" means a whole class of ideas never gets thought.
  - So much of creation is *discovery*: you cannot discover what you cannot see.
  - Most tools still carry the assumptions of old media. Code-as-text-handed-to-a-compiler comes from Fortran/Algol on punch cards (late 1950s, no interactivity); C was built for teletypes; a REPL/terminal is a teletype emulator. Circuit squiggle symbols exist because they are easy to draw with a pencil. A new medium demands rethinking the representation.
  - Skilled programmers today are mostly people who are good at "playing computer" in their heads. If the computer can simulate, it should show you instead.

- **Mechanisms (the demos, each a fix for a principle violation)**
  - *Live code + picture*: editing code updates the canvas instantly; no compile-run. Ctrl-drag any number to scrub it (branch length); scrubbing a loop count (~16–20 blossoms) revealed an unexpected "wind shimmer" effect — discovery he'd never have found via compile/run. Autocomplete previews each method's effect as you arrow through the list (no docs, no imagining). Colour literals open a palette; a white "sun" became a moon and suggested night.
  - *Two-way mapping*: hover a line of code to highlight what it drew; hover a pixel to jump to the line that drew it. The user no longer holds the code↔output map in their head; it also becomes navigation.
  - *Time*: a platformer where code edits apply live; pause, scrub a timeline back, and replay with recorded inputs under new code. Still not immediate enough → **map time to space**: draw the character's trail (past and predicted future); changing the bounce value redraws the future path so you can tune it to land exactly in the gap. If your thing unfolds in time, you must be able to control time and see across it.
  - *Abstract algorithms*: writing binary search next to a live pane showing concrete values for example inputs (array a–f, key "d"). `mid = (low+high)/2` showed 2.5 immediately → add floor; bug caught the second it was typed, instead of via 20 unit tests. Loops render as columns per iteration. Searching for a missing key showed low > high → fix the loop condition to `low <= high` and return a sentinel.
  - *Circuits*: show voltage plots on every node, hover to overlay one node's waveform on all others for comparison, drag a resistor and see waveforms change with a ghost of the previous waveform left behind. Then replace components with plots of current. His two golden rules of information design: **show the data; show comparisons.**
  - *Animation*: keyframing a falling leaf in Flash = guessing positions in time, result looks like billiard balls. His iPad tool lets you *perform* motion with your hands (layers chosen with the left thumb, rotation controller, parallax sensitivity, horizontal-only dragger, pose toggles). He made a full piece in 2 minutes; the old approach cost a whole day and failed.

- **Decisions & trade-offs**
  - Three career paths: the craftsman (master a skill), the problem solver (entrepreneur/researcher picking known problems in a field), and the principled inventor who sees a wrong no one else recognises and fights it by inventing. None is mandatory; the third is rarely mentioned to you.
  - Larry Tesler: watched users (he pioneered software user studies) and saw that modal editors (insert mode, move mode, etc.) kept people uncomfortable even after weeks. Principle: **no person should be trapped in a mode** ("Don't mode me in"). Result: the Gypsy editor — insertion point, typed letters always appear, click-and-drag selection, cut/copy/paste. Novices were productive in about half an hour. Others: Engelbart (augment collective intelligence), Alan Kay (computing literacy through children), Stallman (software freedom).

- **Rules of thumb**
  - A good principle is a *specific, testable insight*, not a vague wish. "Make it simple", "delight users", "easy to use" are too vague. Good: "Did you immediately see the effect of that change — yes or no?" / "Is this person in a mode — yes or no?" If no, fix it.
  - Find violations by watching people work; each demo came only from looking for places the principle was broken.
  - Finding your principle is self-discovery; for him it took about a decade of doing many different things and noticing what resonated or repelled. Over-specialising narrows the experience you need.

- **Failure modes**
  - Treating a hidden/delayed feedback loop as normal because "that's how computers work" (as modes once were).
  - Adding replay/rewind but still not making the result *immediately visible* — half-measures.

- **Relevance to Sam**
  - Tereka: the core interaction should give an immediate connection — drag an amount between cups and see the month's outcome (left-over, goal date, end-of-month balance) update live; show a projected "future trail" of the balance across the month (time mapped to space), with a ghost of the previous plan for comparison. Avoid modes (separate "edit mode" screens); let users edit in place.
  - Trameter search/booking: as filters, dates or travellers change, show results and price instantly with nothing hidden (total price, fees). Show comparisons.
  - Drive Button / internal tools: give Sam's own pipelines live previews (e.g., see which button gets injected into which article paragraph as the matching threshold changes) instead of run-and-inspect loops.
  - As a founder: write a specific testable principle for each product (e.g., Tereka: "a user should never be unsure where every naira of this month is going").

## Luke Wroblewski — Designing for Touch (ConveyUX 2013) (https://www.youtube.com/watch?v=xwQZiqTlVEA)
**Touch is on every screen size now, so design touch-first: make the content itself the interface, size targets for real fingers (~10 mm), keep the keyboard as a last resort, and make gestures forgiving, responsive and discoverable.**

- **Mental models / first principles**
  - Touch is not a phone/tablet niche: hybrid laptops, 20–27" touch desktops, touch Chromebooks, in-air gesture devices (Leap Motion). Fingers in the air are imprecise like fingers on glass, so in-air UIs resemble touch UIs, not mouse UIs. Keyboard/cursor still must be supported everywhere too.
  - Old paradigm = **WIMP** (windows, icons, menus, pointers): heavy UI "chrome"; you spend time fiddling with controls instead of your stuff. Touch paradigm (his tongue-in-cheek "CDGF"): **Content, Direct manipulation, Gestures, Feedback**. Touch the list to move it; spread a pile to see inside; touch an item to open it. Remove chrome between people and content; borrow physicality (natural scrolling, things follow your finger).
  - Flat glass gives none of the physical feedback (pressure, movement) that real objects do, so the interface must supply feedback deliberately.
  - Touch brings the human body back into design: with a mouse every user was reduced to a cursor; now a baby's finger (~7 mm) and a basketball player's finger are both real inputs.

- **Mechanisms & numbers**
  - Error data: mis-taps spike sharply around a 5 mm target (~20% errors). Aim for <1% errors → ~10 mm targets. Average finger pad 10–14 mm, fingertip 9–10 mm.
  - Microsoft (Windows 8) guidelines: keyboard/mouse-first apps — 5 mm minimum, 7 mm recommended, 10 mm for frequently hit controls. Touch-first apps — 7 mm minimum, 10 mm recommended, larger for frequent/edge controls. ~2 mm minimum spacing between targets in all cases.
  - Make targets *larger* than 9–10 mm when: frequently used, an error would be costly, placed near screen edges, or part of a sequential task.
  - Physical units, not pixels, because pixel density varies across devices. (note: today's platform equivalents are Apple HIG 44×44 pt and Material 48×48 dp with ~8 dp spacing; same idea.)
  - Intel's touch-laptop testing: over three-quarters of interactions came via the touchscreen, then mouse, then keyboard, trackpad last. Touch for scrolling/tapping, mouse for precision, keyboard for typing.

- **Decisions & trade-offs**
  - "Touch-enabled" (inflate existing controls — Office ribbon's touch mode) only stops the bleeding. "Touch-optimised" redesigns layout: big targets on the side/bottom, fewer controls, chrome removed.
  - **Lead with touch**: big targets work for mouse users too; small targets fail for touch. The size constraint forces simplification — "I have too much stuff" is usually the real problem; decide primary vs secondary and use progressive disclosure.
  - Forms: **keyboard is the last resort**. Auto-detect location (removed ~7 inputs in his storm-report example), use photo/video capture, sliders and taps for categorical values (tornado severity) instead of text fields.

- **Gesture rules of thumb**
  - Gesture vocabulary: tap, double tap, drag, flick, pinch/spread, press (long-press) + tap/drag, rotate (varies most across platforms). Common mappings: long press = change mode/contextual menu; swipe across an item = delete/actions. Make long-press timers not too short to avoid accidental triggers.
  - **Multi-finger tolerance**: if one finger scrolls a list, two or three fingers should do the same thing, not something drastically different.
  - **Gestures as keyboard shortcuts** (Josh Clark): swipe-to-reveal actions on a row is a faster path, but the same actions must exist visibly when you tap into the item. Never make a hidden gesture the only way.
  - **Immediate feedback**: on touch, react instantly — colour, size or movement change. Draggable things should start following the finger at once (Hotel Tonight's photo teaser starts responding as soon as you touch it). Feedback also signals "this is touchable" and shows its physics.
  - **Use gestures as intent signals**: hide toolbars while scrolling down, bring them back as soon as the user scrolls up (they're likely heading to top/nav). Saves space on small screens.
  - "Big screens invite big gestures": allow a whole-hand pinch to close, using the entire screen as a control.

- **Discoverability (the #1 complaint about gesture UIs)**
  - Remove everything else so the only possible action is the gesture (box them into a corner).
  - Tease content: show slivers of the next/previous images at the edges to imply swiping.
  - Animate a control in, then hide it (shows it exists; tap brings it back).
  - **Just-in-time education** instead of intro tours ("intro tests" — people skim them, forget, and are then blamed). Show a tip at the moment it is relevant, e.g. after a few votes: "not interested? swipe across it."
  - Gestures are invisible; experiment, but always pair them with a discoverability strategy.

- **Relevance to Sam**
  - Tereka (mobile, Nigerian users on varied Android devices): primary targets ≥48 dp with spacing; bigger for money-moving actions where errors are costly. Let users drag/slide amounts between cups rather than type (keyboard last resort); auto-fill from known salary/date; swipe on a transaction as a shortcut but keep tap-into actions. Tips just-in-time, not onboarding carousels.
  - Trameter booking: date pickers, traveller counts and filters as large touch controls; tease photo galleries; show/hide the search/filter bar on scroll direction.
  - Drive Button widget: embedded in blog articles read largely on phones — the button must be ≥48 dp tall with breathing room from surrounding links, and respond instantly on press.
  - Riselist site: touch-first layout also yields a simpler desktop.

## Julie Zhuo — How a Facebook Designer Thinks (Stanford eCorner, 2016) (https://www.youtube.com/watch?v=b78zq-kimVs)
**Before building, every team member should be able to answer three questions: what *people* problem are we solving, how do we know it is real, and how will we know we solved it — with success criteria fixed before launch.**

- **Mental models / first principles**
  - At the start of a project everyone is excited and it feels like rolling dice whether it will be valuable, usable and well-crafted. Facebook mined years of post-mortems for patterns behind successes/failures and compressed them into three simple questions anyone (engineer, designer, PM) can ask in any meeting — not a manual.
  - Teams drift into company-speak ("optimise CTR of this page"); that is not a people problem.

- **Question 1 — What people problem are we trying to solve?** A good statement is what a person on the street would say. Checklist:
  1. Human and straightforward — no "CTR", "optimise", "integrate".
  2. Solution-agnostic — not "build an app that…"; maybe an app/website is the wrong form.
  3. Not about us winning ("our service will be the best at…") — users don't care who wins.
  4. Gets at the *why* — "people aren't discovering this page" → why: hidden? confusing?
  5. Can be emotional or social, not just functional (belonging, validation).
  - Examples: "I want to talk about an interest with others who share it, but I don't know where to find them" (new moms, Mom 2.0 Summit). The years-long top request "add a Dislike button" is a *suggestion*, not a problem; the underlying problem: "not everything in Feed is likable and I want to easily express other things." Opportunity-type: "I want to share spontaneously and authentically, in the moment."

- **Question 2 — How do we know it's a real problem (worth solving)?** Evidence, qualitative and quantitative; resources are limited so pick problems that matter to the audience, not to yourself.
  - Groups: designed around invites, but an engineer-hacked "Groups You Should Join" feed unit was driving **one third of group memberships** — latent demand for discovery using existing tools. Interviews confirmed: Physician Moms group (~1 in 4 US doctor-mothers), reunion/dorm groups half the people didn't know existed, Designers Guild ("I didn't know about this"). → Built a simple Discover tab with category browsing of public groups seeking members.
  - Reactions: users narrated their feeds story by story and said they love Like's simplicity (one gesture, no keyboard, one hand) but it is the only option. Data: which stickers/emoji were used to express non-like feelings, and how many comments were just 1–2 words ("awesome", "that sucks"). Built a scrub-to-pick tray of the most common universal emotions.
  - Live: built for celebrities first (they asked directly). To test whether normal people want it: turn it on internally (dogfood) — staff used it for team meetings (recording a bonus for absentees), family brunch, a relay race. Then a small-percentage test on Android: tattoo artist, a bride broadcasting to relatives who couldn't travel.

- **Question 3 — How will we know we solved it?** Define success *before* launch; afterwards you're biased toward reading good news into dashboards and justifying the effort. "Measurable" need not be numbers, but you must know what a given result means.
  - Groups Discover: not raw joins (a giant flashing red button inflates joins) but **meaningful joins** — still active (posting, reading, commenting) ~3 months later.
  - Reactions: (a) *net-new* expression — total users of Reactions should exceed the previous users of stickers/emoji/short comments, not a one-for-one swap; (b) every reaction gets fair use across countries and demographics (universality); (c) the **receiver's** experience is good — not confused or discouraged from posting.
  - Live: repeat broadcasting (one-off tries can be bought with promotion; coming back is the true test), and the other side of the market — watch time on live videos rising proportionally and surveys saying it is worth watching.

- **Decisions & trade-offs**
  - Reactions cut to **six**: options like an "awesome" button were considered, but a grid of ~20 stops feeling lightweight (Hick's Law in practice). Small set, but the *right* set.
  - No Dislike: ambiguous (dislike the post? the person? the opinion?) and bad for the receiver.
  - Two-sided products: measure both sides (broadcasters and viewers; reactors and posters).

- **Failure modes**
  - Treating feature requests as problems; vanity metrics (first-use, clicks) that promotion can inflate; defining success after seeing data; solving your own or your company's problem.

- **Relevance to Sam**
  - Tereka: write the people-problem in a Lagos user's words, e.g. "My salary lands and by the 20th I don't know where it went" — not "increase budgeting engagement". Evidence: interviews + look for what users already hack (WhatsApp notes, multiple bank accounts as "cups"). Success: users still allocating 3 months on, and finishing months with money left / goals hit, not signups.
  - Trameter: the Drive Button is two-sided (bloggers and readers) — success = readers booking *and* bloggers keeping the button on/earning, not impressions. Booking/search: completed bookings without support contact, not clicks.
  - Riselist: brands and creators both must win; measure repeat campaigns.
  - Keep option sets small and universal (e.g., Tereka's default cup types).

## Erik Kennedy (Learn UI Design) — My top 8 ADVANCED UI design tips (https://www.youtube.com/watch?v=-2vzMH8iqsg)
**Taking a "fine" design to "wow" is about deliberate polish: fonts that express the brand, mining a typeface for its best treatments, spacing with a reason for each type of space, doing what tools make hard, believable materials/lighting, and styling the surroundings to make the focal element work.** (Title says 8; the video actually gives 6 tips.)

- **Mental models / first principles**
  - As AI takes designs from zero to "good enough", the extra polish layer becomes the differentiator.
  - Set explicit goals first: "if you aren't clear on your design goals, you only hit them by accident." His goal here: a crafted visual that makes people go "ooh", plus a working signup.
  - Fonts are vector shapes; brands are adjectives/values. The designer's job is to connect them. His framework: most projects fit roughly five brand archetypes (the video names *techy* and *fancy*; the others are in his course). Techy fonts → geometric, angular, squared; fancy → serifs or handwriting-inspired sans.
  - Tools shape aesthetics: what Figma makes easy is everywhere, so what it makes hard looks fresh.

- **Tips & mechanisms**
  1. **Match font to brand.** For a workshop that is both techy and fancy he picked *Signifier* (Klim): old-style serif forms built from straight lines and sharp angles — classic but digital. Title bumped to ~80 px.
  2. **Look for gold in your fonts.** Explore weights (the bold headline looked too chunky), italics, uppercase. Uppercase is less reliably good in serifs, so labels/buttons used a sans (Rajdhani). Use less common characters: an em dash (⌥⇧- on Mac) between date and time looks intentional; italics differentiate pieces of information.
  3. **Understand the logic of spacing** — each kind of space has a reason:
     - *Letter spacing = legibility.* Fonts are tuned for body-size sentence case. Large display text has excess space → tighten (~-1%). Small uppercase is harder to distinguish → add positive tracking (~3–4%; 6–7% was too much).
     - *Line height = readability* (eye travelling back to the next line). Long lines need more; a big H1 can go to ~100% (not 120%), lower bound is descenders (g, y) not hitting the next line.
     - *Space between elements = relatedness.* Session details sat 48 px from both the title and the form, implying equal relation; since you RSVP for a specific session he tightened toward the form slightly (~38 px tested; tighter felt wrong).
  4. **Do what is hard to do in Figma.** Replaced a flat blue background with a "prism light" made of heavily blurred blue/red/yellow shapes using lighten-family blend modes (screen, plus lighter, color dodge, overlay, soft light; avoid the darken group) and opacity tweaks; duplicated reds (orange-red + pink-red). Admits this part is tinkering.
  5. **Incorporate real-world materials** (going the extra mile because it is not required).
     - Frosted glass input: background blur needs a low *fill* opacity (not layer opacity), ~20%; fill off-white tinted with the background hue; white text. Height 48 px → corner radius 24 → horizontal padding 24 (padding matches radius on pills). Top sheen via a white inner shadow with 0 blur (easier to implement in code than a stroke). Glass can also catch light on the bottom edge — even brighter than the top. Slight convexity: a white 100%→0% gradient fill at ~10% opacity (lighter top, darker bottom).
     - Metallic button: same base plus a light→slightly darker linear gradient in the same hue, darker text, darker (not bright) bottom edge, subtle outer shadow (small Y, blur ≤4) because it sits right on the glass. The whole input group gets a larger, more opaque shadow (it floats higher; dark background needs more opacity).
     - Inset divider line: top pixel darker (faces away from the light, which comes from above), bottom pixel lighter. Principle: **light comes from the sky**.
  6. **Design judo — emphasise X by styling Y.** The glass didn't read as frosted because nothing behind it changed. Fix the *background*, not the input: place a subtle illustration under it, softened with a radial gradient mask (white 100% centre → 0% edges) so it fades out. Subtlety is the goal.

- **Rules of thumb / process**
  - Going from boring to interesting is non-linear: throw many permutations on frames and fiddle.
  - Use material/lighting effects sparingly — one or two places, consistent single light source from the top.
  - Shadows encode elevation: higher float = more blur; layered elements get progressively larger shadows.

- **Failure modes**
  - Settling for a decent font without exploring its weights/italics; using default 0% tracking and 120% line-height everywhere; equal spacing that implies the wrong relationships; effects (blur) that can't be perceived because the background is flat.

- **Relevance to Sam**
  - Tereka: pick type that fits a "trustworthy, warm, Nigerian, modern" brand; tighten large numeric headings (balances), add tracking to small uppercase labels ("THIS MONTH"); group each cup's amount closer to its label than to the next cup. A subtle material/depth on the main balance card can make a free app feel premium.
  - Riselist landing page: this exact workflow (brand → font → polish → one hard-to-make hero background) applies; "design judo" for the CTA.
  - Drive Button: inside someone else's blog it cannot rely on background tricks; make it self-contained (own shadow/edge) so it reads as a tappable object on any background.

## Steve Schoger — Refactoring UI: Bad About (https://www.youtube.com/watch?v=S6-q5BheEYU)
**A live redesign of a crowded list page showing how hierarchy is made by de-emphasising the secondary (lighter icons, smaller labels, one primary action, fewer greys) rather than shouting the primary, inside a disciplined grid.**

- **Mental models / first principles**
  - Most "cramped/messy" pages are hierarchy problems: too many things at equal weight, inconsistent alignment and spacing, repeated elements, competing actions.
  - Clean up without changing functionality: pull one component (a post card) out of the page, fix it in isolation, then reapply across the list.
  - Emphasis is relative: often the fix is to tone down neighbours, not boost the target.

- **Mechanisms (the concrete moves)**
  - **Reading width first**: the post panel was too narrow for long titles. Widening it reduced wrapping so, despite adding more vertical padding, total page height went *down*. Split card into 2/3 title, 1/3 voting. Title 20 px → 18 px with a slightly taller line-height.
  - **Group related meta**: username · date (dot separator) with action icons right beside them, under the title — instead of scattered.
  - **Icons lighter and smaller than text**: solid-filled icons carry more visual weight than adjacent text, so lighten them and size them to roughly text height to balance. Applied consistently to share/report/vote/menu icons.
  - **De-emphasise "Show more"**: a clunky button became an inline text link after the title (as YouTube does). (Side observation: most descriptions duplicated the title — an argument for making descriptions optional.)
  - **Voting block**: stacked up/down arrows instead of side-by-side (saves width, feels natural); value made bigger and higher contrast for glanceability; repeated labels kept small but uppercase with added letter spacing (uppercase lacks varied word shapes, so it's harder to read without tracking). Left-aligned (centered content "floats"; left alignment anchors it) and baseline-aligned with the first line of the title.
  - **Remove repetition**: a help icon repeated on every post moved to a single sidebar help item.
  - With generous padding inside cards, the gaps between cards could be removed.
  - **Heavy header** toned down: same background as posts, inverted text colour, lighter title weight, more spacing; help icon moved next to the title; "Load more" given the same treatment so the section reads as one group; consistent corner radius with buttons.
  - **Figure/ground flip**: important content was grey on white (recedes). Make the page background grey and the cards white; replace borders with layered box shadows (multiple shadows look more natural).
  - **Discoverability**: categories below the fold weren't noticed → sticky left vertical nav of anchor links, each with a post count (since some posts hide behind "show more"), inactive items lightened, active item with light background plus a small orange accent bar ("hints of colour" to draw attention cheaply).
  - **Layout**: 12-column grid for centered layouts (divides into 2, 3, 4): nav 1/4, content 3/4; cards 2/3 + 1/3. Title + share at top-left, primary CTA top-right for balance.
  - **Orange buttons**: white on orange fails contrast; darkening orange makes brown. Use a lighter, yellower orange with *dark* text, and tint that text with a warm hue (not grey) so it feels part of the button. Uppercase CTA → add letter spacing. Simplify copy.
  - **One primary action per page**: "New post" is primary; "Sign in" demoted to a secondary (1 px border, inverted). A header button whose label clashed with "post" renamed to say exactly what it does, toned down, and given a leading icon; acceptable because it sits with search (its context).
  - **Inputs**: grey fill on white background removes the need for borders.
  - **Colour discipline**: the design had many greys, some blue-tinted. Use ~3 greys: dark for primary text (titles, values), lighter for secondary text, third for icons. Choose true/warm greys with a warm primary (orange); cool blue-greys clash.
  - **Typography upgrade**: Roboto → Proxima Nova (already in the logo) for body, paired with Freight Sans bold for the page title, found via fontsinuse.com (search a font to see real-world pairings).

- **Rules of thumb (checklist)**
  - Fix reading width before font size. Group meta; lighten icons; 3 greys; one primary button; left-align and baseline-align; remove per-item repeated UI; shadows over borders; white cards on grey canvas; counts in nav; accent bars for active state; 12-col grid.

- **Failure modes**
  - Multiple same-weight CTAs; centered content in left-aligned layouts; scattered greys "messy in design and in code"; content hidden below the fold with no cue; accessibility-failing brand colours.

- **Relevance to Sam**
  - Tereka: list of cups/transactions = this exact card pattern (amount big and high-contrast, label small uppercase tracked, icons lighter). One primary action per screen (e.g., "Allocate"). Define a 3-grey + brand palette as tokens from day one.
  - Trameter search results: widen title area, group meta (rating · location · duration), price as the glanceable value, one "Book" CTA per card, counts in filter facets.
  - Riselist site: if the brand colour is orange/yellow-ish, use dark text on it. Drive Button: check its contrast on unknown blog backgrounds.

## Don Norman, Kristian Simsarian, Tim Brown (Udacity "Design of Everyday Things" clip, posted by Leah Greis) — Affordances & Signifiers (https://www.youtube.com/watch?v=UtulTXJLGOI)
**Affordances are what a thing lets a particular person do; signifiers tell people what to do and where; conceptual models let them predict how it works — and hidden signifiers trade learnability for elegance.**

- **Mental models / first principles**
  - **Affordance** = a *relationship* between an object and a person, jointly set by the object's properties and the person's abilities. A chair affords sitting for a human, not for an elephant. A thrown box affords catching because it's light, grippable, right-sized; it affords hiding behind because it doesn't transmit light.
  - **Signifier** = a communication device that tells people *what* action is possible and *where* to do it. People constantly hunt for clues to cope with a product; signifiers are those clues. The pull-tab on a gift box signifies "open here" when the lid itself gives no clue.
  - **Conceptual model** = the person's explanation of how something works, built from evidence (shaking the box, hearing something inside → "there's an object in it"). It lets people predict outcomes.
  - Design thinking (Tim Brown, IDEO): start by looking, listening and studying people; **never solve the problem you're given — find the real problem.** The most interesting solutions come from the most interesting questions; asking the same question as everyone else yields the same answer. Applicable beyond product (a dinner party, a career, finance processes).

- **Mechanisms / examples**
  - Good car door handles: a visible recess shows where the hand goes and the shape (horizontal or vertical slot) shows the pull — signifier and affordance aligned.
  - Video player: ▶ and ❚❚ are learned conventions; once learned they are reused everywhere. Clicking anywhere on the video to play/pause, or double-click for fullscreen, has **no visible signifier** — you just have to know. Convenient accelerator, poor discoverability. (Open question posed: good or bad design? Answer depends on whether a visible path also exists.)
  - Keyless car: unlocks as your hand enters the handle with the key nearby; a small raised area locks it; **holding** it closes all windows and the sunroof — a "secret" in a thick manual nobody reads, so many owners never learn it. A flush handle is "half a signifier": shows *where*, not *what to do*. But auto-presenting the handle when the authorised key approaches is clever: hide the signifier from people who don't need it, reveal it to the owner at the right moment.
  - Design is the whole system: a tape dispenser includes the tape's non-stick end, the holder, the mount, packaging, instructions, even the shipping box.

- **Rules of thumb**
  - For every action ask: is it afforded for *this* user's abilities? Is there a signifier showing what and where? Does the result fit their conceptual model?
  - Hidden gestures/long-presses are fine as accelerators only if a visible path exists; otherwise the feature effectively doesn't exist for most users.
  - Contextual signifiers (appear when relevant) can give both clean surfaces and discoverability.

- **Relevance to Sam**
  - Tereka: a cup that can be dragged needs a visible handle/affordance cue; long-press-to-edit must have a visible edit button too. Users' conceptual model of "cups/envelopes" must match how the app actually moves money.
  - Drive Button: on an unfamiliar blog, the button must signify "bookable, tap here" unmistakably — a plain text link is half a signifier.
  - Trameter: tap-anywhere-on-card vs explicit "View" — provide both.

## David Lazarus — 10 Usability Heuristics (Jakob Nielsen) (https://www.youtube.com/watch?v=hWc0Fd2AS3s)
**A short illustrated walkthrough of Nielsen's 10 heuristics, each paired with a physical-world analogy and a one-line "user voice".**

- **The 10, with the video's analogy and a practical reading**
  1. **Visibility of system status** ("what's going on?") — keep users informed via timely feedback; a lamp's light shows on/off. → Loading states, progress, saved/sent confirmations.
  2. **Match between system and real world** ("what are you talking about?") — speak the user's language, familiar words and concepts; children's books use simple concrete words. → No internal jargon.
  3. **User control and freedom** ("oops") — people make mistakes and need a clearly marked emergency exit; TV remote's "previous channel" button. → Undo, back, cancel.
  4. **Consistency and standards** ("oh, I know that") — same words/situations mean the same thing; follow conventions (restroom symbols).
  5. **Error prevention** ("glad I didn't do that") — better than good error messages is preventing the error; a car dashboard warns of overheating before failure. → Constraints, confirmations for destructive actions, smart defaults, inline validation.
  6. **Recognition rather than recall** ("wait, what was that?") — make objects, actions and options visible to cut memory load; Google's autocomplete helps you recognise rather than recall.
  7. **Flexibility and efficiency of use** ("expert or newbie") — accelerators invisible to novices but speeding experts; Photoshop's mouse tools vs keyboard shortcuts (V, M, F, +/-).
  8. **Aesthetic and minimalist design** ("wow and whoa") — every extra unit of information competes with relevant information and reduces its visibility; Apple remote: beautiful and simple.
  9. **Help users recognise, diagnose and recover from errors** ("my bad") — plain-language error messages that precisely state the problem (and suggest a fix); a broken pencil tip is self-evident.
  10. **Help and documentation** ("now I get it") — ideally usable without docs, but provide help when needed; IKEA manuals.

- **Use**: as a checklist for expert review (heuristic evaluation) of any screen, before or alongside user testing. (note: the video is a basic overview; Nielsen's own wording adds that error messages should *suggest a solution* and help should be searchable, task-focused and concise.)

- **Relevance to Sam**
  - Tereka: status (#1) after every money action ("₦20,000 moved to Rent cup"), undo (#3) for allocations, prevent errors (#5) like allocating more than income, plain Nigerian-English wording (#2).
  - Trameter booking: payment-in-progress status, clear recoverable errors when a supplier (Viator/RateHawk) rejects or times out (#9), autocomplete destinations (#6).
  - Run a 10-heuristic pass on each flow before shipping.

## Don Norman (NNgroup) — Principles of Human-Centered Design (https://www.youtube.com/watch?v=rmM0kRf8Dbk)
**Three principles apply even without the full HCD process: focus on all the people involved, solve the root problem rather than the symptom, and think in systems because local optimisation is not global optimisation — and remember the tool serves the end goal.**

- **Principles**
  1. **Be human-centred — and include *all* the people.** Not just the end user retrieving items, but the people stocking the shelves. In healthcare: patients, families, physicians, nurses, technicians, schedulers, cleaners.
  2. **Find the right problem.** Norman usually refuses the problem he's handed because it is a symptom; solve the root and the symptoms disappear. Trade-off: root-cause work can take a long time, and sometimes treating symptoms is acceptable.
  3. **Think of everything as a system.** Optimising each small piece can yield an inferior whole. Keep asking what final result we care about.
  - **UX of the tool isn't always the point**: a camera's controls are a means; the real experience is enjoying the photo/video. Make the path to the end result easy; tools must be understandable and usable but aren't the goal.

- **Relevance to Sam**
  - Tereka: the end goal is financial calm and goals met, not a pretty budgeting UI; the system includes salary timing, bank transfers, family obligations (black tax), and possibly a partner.
  - Trameter / Drive Button: "all the people" = travellers, bloggers, suppliers, support staff and finance reconciling bookings; optimising click-through on the button while bookings fail at supplier level is local optimisation.
  - Riselist: brands, creators, and Riselist's own ops staff are all users.
