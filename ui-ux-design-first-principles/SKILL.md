---
name: ui-ux-design-first-principles
description: UI/UX playbook from 29 videos (Norman, Nielsen, Schoger, Wroblewski, Frost, Spool, Zhuo, Victor, Yablonski). Use when designing, building, reviewing or testing any screen, flow, form, widget, landing page, dashboard or design system, even if "UX" isn't said.
---

# UI/UX design from first principles

Working judgment from 29 videos (talks, live redesigns, lectures) for products people can use
and love: procedures, recurring principles, checklists, and a reviewer section on what the videos
miss. Use it whenever a human will touch what you build (screen, flow, booking or payment step,
embeddable widget, marketing page, table, token file) or for "why does this look off?" and "why do
users drop off here?". Aim for world-class; never downgrade advice for team size or budget.

**How to use it**
1. Pick the procedure in section 1 that matches the task (new screen/flow, review, test, design system).
2. Run the relevant checklists in section 3 against the design, mock-up or code, then the
   accessibility and performance floor in section 7 (the videos barely cover it; never skip it).
3. For depth, use `references/` (`INDEX.md` lists every video by line; or `grep -n -i "kw"
   references/*.md`). If missing, clone the private repo `Biodun-ml/engineering-skills`
   (folder `ui-ux-design-first-principles/references/`). Each section ends with a "For Sam" note
   (Trameter booking and the Drive Button blog widget, Tereka money planner, Riselist site); those
   notes and lines marked "(note: …)" are helper additions, not the speaker's words.
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Overlaps: for type and colour depth use `visual-design-typography-first-principles` (if
   installed); for problem discovery and interviews use `startup-product-first-principles`; for
   implementation, HTML/CSS, React and accessibility code use `frontend-fundamentals-first-principles`.

---

## 1. Procedures

### 1a. Design a new screen or flow
1. **State the people problem in the user's words.** Human, solution-agnostic, not about "us
   winning", gets at the *why*, can be emotional or social. A feature request ("add Dislike")
   is a suggestion; dig for the problem underneath. *(Julie Zhuo)* Don't solve the problem you
   are handed; find the root one. *(Don Norman — Human-Centered Design; Tim Brown)*
2. **Prove it is real.** Look for what users already hack (an engineer's "Groups You Should
   Join" unit drove a third of group joins), interview, dogfood, small-percentage tests. *(Zhuo)*
3. **Define success before launch**, with metrics promotion can't fake: repeat use, still active
   ~3 months later, net-new behaviour rather than one-for-one substitution, and both sides of a
   two-sided product. *(Zhuo)* Success means users got closer to *their* goals, not time in app. *(Yablonski)*
4. **Map the whole journey**, every touchpoint from discovery to support and word of mouth, on a
   frustration-to-delight scale. Fix the deepest valleys first. *(Norman — The Term "UX"; Spool — Kano)*
   For navigation, card-sort with real users so the IA matches their model, not yours. *(Yablonski)*
5. **Write real content first**, then sketch several layouts cheaply (left-aligned, side by side,
   stacked) before committing. Developers centre everything by default. *(Schoger — Visual Designer)*
   Never space or lay out with lorem ipsum; real content changes which elements relate. *(Chainlift; Frost)*
6. **Design for the dominant context first:** portrait phone, one thumb, touch. Lead with touch;
   big targets work for mice too, and the size limit forces simplification. *(Wroblewski ×2)*
7. **Order the flow for flow:** ask the disqualifying question first, look data up instead of
   asking (Progressive: postcode first, 6 screens, under 5 minutes). Keyboard is the last resort:
   auto-detect, camera, sliders, taps. *(Spool; Wroblewski — Touch)*
8. **One primary action per view**, then build hierarchy (section 2c), spacing (2d) and all
   states (default, hover, pressed, disabled, loading; focus, error, warning). *(Schoger; Kole Jain)*
   Plus empty, partial and offline states (reviewer addition).
   Edit in place; don't trap people in modes ("is this person in a mode? yes/no"). *(Bret Victor, after Tesler)*
9. **Design the peak and the end** (the anxious moment and the confirmation). *(Yablonski)*
10. **Validate at the page level** with real and extreme content and states (longest name,
    missing image, logged out, error), then heuristic-review (1b) and test (1c). *(Frost; Nielsen)*

### 1b. Review an existing UI (heuristic evaluation)
1. Walk each flow against Nielsen's 10 heuristics (checklist in section 3). They have held since
   1994 because they rest on human behaviour, not technology. If you deliberately break one, test
   heavily before launch. *(Nielsen — Heuristic Evaluation)*
2. Use 3–5 independent evaluators who review alone, then merge and rate severity; one evaluator
   finds only a fraction. (note: standard NN/g practice, beyond the short video.) An AI pass on
   screenshots counts as one evaluator among several.
3. Add Norman's per-action check: is it afforded for *this* user, is there a signifier for what
   and where, does the result fit their conceptual model? *(Norman/Simsarian — Udacity)*
4. Then a visual pass: fix global, non-destructive things first (width, base font, palette, nav),
   then the most complex instance of a repeated pattern, and roll that fix out. Pull one component
   out, fix it in isolation, reapply. *(Schoger — Transistor; Bad About)*
5. Audit emotionally at three levels: looks good at first glance (visceral), feels in control
   (behavioural), says something the user is proud of (reflective). *(Norman — TED)*

### 1c. Run a 5-user test
1. Recruit about 5 users from one segment; test ~5 per distinct segment. Give real tasks on real
   devices. *(Nielsen — 5 Users)*
2. Watch, don't help. By user 5 you are mostly re-watching known problems; stop.
3. Fix the severe issues first, then **test the new version**. Version 2 is a richer patch: users
   get deeper once blockers are gone, fixes may not work, and fixes can create new problems.
   Missed issues carry over, so stopping early loses little. *(Nielsen — Information Foraging)*
4. Budget in rounds: 20 participants = 4 iterations × 5, not one study of 20.
5. Tune n by two factors: insight skill (less skill or hard-to-read behaviour → more users) and
   cost of change (fast teams can go as low as 2 per round; slow sign-off → 10–20). Never 1 user:
   you can't separate idiosyncrasy from pattern. *(Nielsen — ROI Criteria)*
6. Don't report "3 of 5 failed = 60%". Quantitative metrics, card sorts and eyetracking need
   large n. *(Nielsen)* So do A/B tests (note: helper addition, not in the video).
7. Separate the question "can they use it?" (small qualitative rounds) from "did it move the
   number?" (analytics, funnels, A/B with a pre-set sample size). Use
   `data-science-statistics-first-principles` for the second. (reviewer addition)

### 1d. Set up a design system for a small product
1. Rank priorities (efficiency, consistency, communication); they decide trade-offs. Approach
   complexity with caution; validate before rolling out. *(Figma — Config 2024)*
2. Run an **interface inventory**: screenshot every button, input, icon, table into one deck. It
   exposes inconsistency, starts a shared vocabulary and wins buy-in. *(Frost — Atomic Design)*
3. Define **tokens** first: primitive values (colour ramps, spacing, type scale, radius, shadows)
   with semantic aliases; hide and scope the back-end values so consumers see only relevant
   choices. *(Figma; Frost)*
4. Build on an accessible base: don't hand-build commodity widgets (date pickers, form fields).
   Put brand in tokens via CSS custom properties; keep structure, semantics and accessibility in
   shared components. *(Frost — Is Atomic Design Dead?)*
5. Think atoms → molecules → organisms → templates → pages, designed concurrently. Pages
   stress-test patterns; fix breakages at the atomic level. Names don't matter, the hierarchy does. *(Frost ×2)*
6. Few, clear components. Split a variant set when options aren't obvious at first sight or
   variants aren't interchangeable. Use state variants plus content props; action-oriented prop names. *(Figma)*
7. Agree edge cases with engineers up front: long and translated text, overflow, ambiguous
   controls. 55% of front-end devs want earlier involvement. *(Figma)*
8. Let the system move slower than the product; branch big changes, pilot simple → complex,
   deprecate with a migration path. *(Figma)*
9. Work low-fi first ("ideas are meant to be ugly"), check visual direction with style tiles or
   one styled organism rather than full comps, and build in the browser alongside design. *(Frost — 2015)*
10. Store tokens in the W3C DTCG format (stable 2025.10) so Figma variables, CSS and native apps
    share one source; Style Dictionary or Tokens Studio can transform them. (reviewer addition)

---

## 2. Principles that recur across the teachers

### 2a. People, perception and the conceptual model
- **Affordance is a relationship** between object and person; a **signifier** says what and
  where; a **conceptual model** lets people predict results. A flush handle is "half a
  signifier". *(Norman/Simsarian — Udacity)*
- **Hidden actions are accelerators, never the only path.** Click-anywhere, long-press and swipe
  are fine only if a visible path exists. Contextual signifiers (shown when relevant) give clean
  surfaces and discoverability. *(Norman; Wroblewski — gestures as keyboard shortcuts, after Josh Clark)*
- **Users bring mental models from everywhere else** (Jakob's Law): reuse conventions. Abrupt
  redesigns cause mental-model discordance; Snapchat flipped overnight and lost users, YouTube
  gave an opt-out period. *(Yablonski)*
- **Make state visible** in form and feedback. Nielsen #1 applies to phones, watches and voice. *(Nielsen; Norman's tilting teapot)*
- **Design for all the people in the system** and for the end goal, not the tool; local
  optimisation is not global optimisation. *(Norman — Human-Centered Design)*

### 2b. Psychology, emotion and ethics
- **Hick's Law:** decision time grows with the number and complexity of choices. Small, *right*
  sets: Facebook cut Reactions to 6 because ~20 stopped feeling lightweight. A team rule like
  "max 3 choices, explanations ≤80 characters". *(Yablonski; Zhuo)*
- **Progressive disclosure and just-in-time education beat tours.** Slack drops you into
  Slackbot; Google shows filters only after a search; "intro tours are intro tests". *(Yablonski; Wroblewski)*
- **Peak-end rule:** people remember the most intense moment and the end. Mailchimp's sweating
  chimp at Send, Uber's transparent wait screen cut drop-off. A single bad moment can outweigh highs. *(Yablonski)*
- **Pleasant things work better.** Anxiety narrows thinking depth-first and makes users brittle;
  positive affect makes them breadth-first and tolerant. Reduce anxiety in high-stakes flows;
  put playful delight where stakes are low. *(Norman — TED)*
- **Use psychology ethically.** Variable rewards (pull-to-refresh), autoplay and likes build
  compulsion loops; sometimes add friction on purpose. *(Yablonski)* Perceived-value polish is
  legitimate; patterns that mislead about cost or consequence are not. (note: helper addition on Design Theory.)
- **Write team principles in three layers:** principle → heuristic → actionable rule. Vague
  goals ("make it simple") don't guide; a testable one does: "did they see the effect
  immediately, yes or no?", "is this person trapped in a mode?" *(Yablonski; Bret Victor)*

### 2c. Visual hierarchy and polish
- **Hierarchy comes from size, weight, colour, space and position together**, not size alone.
  Often the fix is to de-emphasise neighbours. Emphasise values over labels. *(Schoger ×4; Jain)*
- **One primary action per view.** Solid brand primary, outline or soft-tint secondary, text-link
  tertiary. Hierarchy beats semantics: a non-primary destructive action is quiet, placed away from
  frequent targets, and red only in the confirmation step. *(Schoger — Transistor; Little Details)*
- **If the brand colour is yellow, orange or red**, don't use white text on it; use a lighter
  tint with dark same-hue text, or near-black as primary. *(Schoger)*
- **Bigger text needs lower contrast;** if accessible text feels weak, add weight before size. *(Schoger)*
- **Fixed solid greys:** 9–10 steps, never opacity greys for text; ~3 text greys in use; tint
  them toward the brand temperature. Never grey text on colour: hand-pick a lighter, less
  saturated version of the background hue or rotate toward a brighter neighbour. *(Schoger ×3)*
- **Separate with background, space and subtle shadow before borders.** White cards on an
  off-white canvas; low-opacity, high-blur, downward shadows (~8% opacity in one example);
  two-part shadows on a ~5-step elevation scale. If you notice the shadow first, it is wrong. *(Schoger; Jain)*
- **Dark mode is not inversion:** raised surfaces stay lighter; only text and icons invert;
  lower border contrast. *(Schoger — Visual Designer; Jain)*
- **Icons subordinate to text:** sized to line-height, lighter than adjacent text, one set
  (outline *or* filled); put simple icons in a shape rather than scaling them up. *(Jain; Schoger)*
- **Active nav by colour, not weight** (weight shifts layout). Consistent submit position beats left vs right. *(Schoger)*
- **Type, briefly:** one good sans is usually enough; system stack for app UI, custom face for
  marketing. *(Jain; Schoger — CSS Day)* Start from a scale like 12/14/16/18/20/24/30/36; body 16px at
  1.5 line-height, tightening as size grows. *(Schoger — Little Details)* Large headings: tracking
  −1 to −3%, line-height ~100–120%; small uppercase labels: +3–4% tracking. *(Kennedy; Jain)* ≤~6
  sizes on marketing pages; dashboards rarely exceed 24px. *(Jain)* Re-tune size and weight after any
  font swap. *(Schoger)*
- **Colour, briefly:** one brand hue for actions, built into a 9–10 step ramp; semantic colours
  (green/yellow/red) carry meaning only; spend bold colour where attention matters most. Work in
  HSL (or OKLCH, reviewer note) not hex; perceived brightness differs by hue (yellow brightest,
  blue darkest). Check every text colour with a contrast tool. *(Schoger ×3; Jain)*
- **Data display:** drop labels when data is self-describing ("$1,295" is a price); merge
  secondary columns into lighter sub-text; fixed-ratio cover-cropped images; whole card clickable.
  Rewrite label/value pairs as sentences ("Your profile is 40% complete"). *(Schoger — CSS Day; Little Details)*
- **Minimalism is a means:** "good design communicates what is necessary". Stripping controls
  overloads the rest with hidden gestures; minimal UIs need more polish. *(Design Theory on Rams)*
- **Polish differentiates once AI makes "good enough" cheap:** brand-matched fonts, believable
  materials with one light source from above, "design judo" (style B so A works). Use sparingly. *(Erik Kennedy)*

### 2d. Space and layout
- **Spacing is grouping:** the stronger the relation, the smaller the gap; within group < between
  groups < between sections, with obvious (not 2px) differences. *(Chainlift; Showalter)*
- **Outside-in on an 8px base (4 for fine):** wrapper 24, sections 32, title-to-group 24, card
  padding 16, chips 8, element gap ≥6. Tap targets 12–42px apart. *(Showalter)*
- **Heading to its paragraph ≈1–1.25× the heading height**; apply the margin to the larger element;
  trim text top padding optically. *(Chainlift)*
- **Start with too much white space and remove it.** Lack of space is the #1 developer mistake. *(Schoger — CSS Day)*
- **Fix reading width before font size;** app content ~960–1024px max; 16px base. *(Schoger)*
- **Breakpoints go where the layout breaks,** not at device widths. Grids are guidelines: 12/8/4
  columns desktop/tablet/mobile. *(Wroblewski; Frost; Jain)*

### 2e. Mobile, touch and input
- **Portrait, one thumb:** 94% of phone views are portrait (2015 data; phones are now ~6–6.8"); ~75% of interactions are
  thumb-driven. Primary actions in the bottom thumb zone, not top corners. *(Wroblewski — Mobile Essentials)*
- **Targets ~10mm:** mis-taps spike to ~20% at 5mm; ~10mm keeps errors under 1%; ≥2mm gaps; larger
  when frequent, costly, near edges or sequential. *(Wroblewski — Touch, citing Microsoft's Windows 8 guidance)*
  Reviewer correction: the platform minimums are *not* 10mm. Apple's 44pt is ~7mm and Material's
  48dp ~9mm on typical phones; WCAG 2.2 AA (2.5.8) floors at 24×24 CSS px. Treat 44–48 as the
  default and go bigger (≥56) for money-moving or frequent actions.
- **React the instant a finger lands;** dragged things follow the finger. *(Wroblewski)*
- **Support every input at once** and surface hints for richer ones; don't detect-and-switch. *(Wroblewski)*
- **Keep the main CTA visible on short viewports;** use scroll direction as intent (show toolbar on scroll up). *(Wroblewski)*
- **Size by viewing distance** for TV/kiosk: ~0.5 inch of element per foot. *(Wroblewski, Netflix)*
- **Serve images matched to resolution and bandwidth.** *(Wroblewski)*
- **Adapt to properties (width, pointer, hover), not device names;** query `pointer`/`hover` rather
  than guessing "has keyboard" from screen size. *(Wroblewski)* For embeds like the Drive Button,
  respond to the *container* with container queries. (note: helper addition)

### 2f. Product strategy and delight
- **Basics before delight (Kano):** basic expectations take heavy investment, only reach neutral
  and are noticed when they fail; data quality is one (Apple Maps iOS 6). Delight over broken
  basics is wasted (Hyatt). *(Spool)*
- **Features rot experiences;** study usage, prune, say "no" by default, or a disruptor ships the
  3–5 features people use. *(Spool)*
- **Delight = pleasure, flow, meaning.** Rich, honest product story is cheap and high-return
  (Crutchfield buyers spent 137% more of their own money vs ~89% of budget at Walmart.com).
  Meaning must be authentic. Delighters decay into expectations. *(Spool, after Dana Chisnell)*
- **Innovation = combining existing parts at the most frustrating moment** (SnapTax). *(Spool)*
- **Immediate connection:** show the effect of each change instantly; show the data, show
  comparisons (ghost of the previous state); map time to space (draw past/future trails). *(Bret Victor)*

---

## 3. Checklists

**Nielsen's 10 heuristics** *(Nielsen; Lazarus)*
- [ ] 1 Status visible (loading, progress, saved/sent).
- [ ] 2 User's language, no internal jargon.
- [ ] 3 Emergency exits: undo, back, cancel.
- [ ] 4 Consistency with the product and platform conventions.
- [ ] 5 Errors prevented (constraints, smart defaults, inline validation, confirm destructive).
- [ ] 6 Recognition over recall (autocomplete, recent items).
- [ ] 7 Accelerators for experts, invisible to novices.
- [ ] 8 Nothing extra competing with what matters.
- [ ] 9 Plain-language errors that name the problem and suggest a fix.
- [ ] 10 Help that is searchable, task-focused, concise (note: Nielsen's fuller wording).

**Screen polish**
- [ ] One primary action; secondary and tertiary clearly demoted.
- [ ] Hierarchy by weight and colour, not only size; values over labels.
- [ ] Spacing from a 4/8 scale; inner gaps < outer gaps.
- [ ] Solid grey palette; no grey on colour; every text colour contrast-checked.
- [ ] Borders replaced by space/background where possible; soft shadows.
- [ ] Controls 40–48px; labels sentence case; inputs sized to expected content; labels kept beside icons.
- [ ] Numbers and money right-aligned with tabular figures (`tnum`); zebra rows over grid lines. *(Schoger — CSS Day)*
- [ ] Every component's states: default, hover, pressed, disabled, loading; focus, error, warning; empty.
- [ ] Micro-feedback confirms outcomes (a "Copied" chip), not just presses. *(Jain)*
- [ ] Transient status shown as a neutral alert and removed when the process ends. *(Schoger)*
- [ ] Text over images is readable: gradient (Jain prefers this over a full-screen dark overlay),
      colourised/duotone photo, an image with negative space, or a semi-transparent overlay
      (all listed by Schoger — CSS Day).
- [ ] Composers and filters progressively disclosed on focus, one high-value shortcut kept visible. *(Schoger)*

**Mobile/touch**
- [ ] Primary action in the bottom thumb zone and visible on short screens.
- [ ] Targets ≥44pt/48dp (never below WCAG's 24px), bigger for costly actions; gaps between targets.
- [ ] Every drag (e.g. moving money between cups) has a tap alternative (WCAG 2.2 2.5.7).
- [ ] Keyboard avoided where a tap, slider, GPS or camera works.
- [ ] Gestures have visible equivalents and just-in-time hints.
- [ ] Image weight matched to device and data cost.

**Flow and product**
- [ ] People problem written in user words; evidence; success metric set before launch.
- [ ] Disqualifying question first; lookups instead of questions.
- [ ] Anxiety peak handled with transparency; clear, satisfying end.
- [ ] Basic expectations (correct data, working payment) verified before any delighter.
- [ ] Choices per decision kept small; advanced options disclosed progressively.

---

## 4. Failure modes to hunt for

- Several same-weight CTAs; a red destructive button shouting beside a frequent target.
- Opacity greys, "50 shades" of grey, grey text on colour, white text on yellow/orange.
- Borders everywhere; heavy shadows; oversized, mixed-set or blown-up icon-font icons.
- Equal spacing everywhere (flat hierarchy) or so much space that groups fall apart.
- Lorem ipsum layouts; components never tried with long text, missing images or error states.
- False affordances (labels styled as buttons), missing signifiers, gesture-only paths, controls
  removed to "look minimal".
- No pressed or loading state (double-submits); front-loaded tours; feature bloat; delight over
  broken basics.
- Success defined after seeing the data; vanity metrics; one big study with no retest; 5-user
  results quoted as percentages.
- Device-list design; tiny targets in top corners; mega-components; editing the main library in place.
- Drip pricing, fake scarcity, hard-to-cancel flows (illegal in many markets now; section 7).
- Shipping AI-generated UI unchecked; the average home page has ~50 accessibility errors
  (WebAIM Million). *(Frost)*

---

## 5. Where teachers disagree, and how to resolve it

- **Minimal vs complete.** Rams' "as little design as possible" vs Design Theory's "communicates
  what is necessary" and Spool's "curate features". Resolve: count the interactions the user needs,
  not the visible elements. Price breakdowns and terms are necessary complexity; decoration is not.
- **Honesty vs enchantment.** Design Theory defends perceived-value polish; Yablonski warns about
  manipulation. Resolve: polish freely; never mislead about cost, consequence or commitment.
- **Grids.** Schoger uses a 12-column grid; Jain calls grids guidelines; Schoger also says break
  the grid for heroes. Resolve: grids for structured, repeating content; break them deliberately for expressive moments.
- **Links.** Schoger prefers dark bold text in link-heavy UIs, brand colour plus chevron elsewhere.
  Resolve: whatever you choose, links must look clickable and stay consistent.
- **Unobtrusive vs expressive.** Tools (payments, budgeting) should be unobtrusive; brand or
  lifestyle products can be expressive. A learning curve is acceptable only when mastery is the
  reward. *(Design Theory)*
- **Submit position.** Left vs right mattered less than consistency; Schoger left-aligned under the
  form for magnifier users but flagged it needs more research; elsewhere he puts it at the end of the
  reading path. Pick one per product and keep it everywhere.

---

## 6. Applying this to Sam's work

- **Trameter booking:** basics first (correct places, prices, availability, Nigerian phone and
  card formats). Destination and dates first, fail fast on availability, prefill travellers.
  Show the all-in total (taxes, fees) from the first price shown, not at the last step (section 7).
  One "Book" per card, price glanceable and right-aligned, Uber-style status after payment, clear
  confirmation at the end. Translate supplier errors into plain language. The experience includes
  the email, voucher, meeting point and refunds. *(Spool; Yablonski; Nielsen; Norman)*
- **Drive Button:** two-sided (readers and bloggers): measure bookings and bloggers keeping it on.
  Unmistakable signifier, ≥48dp, instant press feedback, self-contained edge and shadow, solid
  colours for predictable contrast on any background; a web component themed by a few scoped tokens. *(Zhuo; Wroblewski; Frost; Kennedy; Schoger)*
- **Tereka:** money is an anxious domain: calm colours, reassuring copy, no scolding red,
  semantic green/yellow/red only for status (resolve Jain vs Norman: amber "over by ₦5,000" with a
  fix, never a scolding red screen). Bottom-thumb actions; drag amounts between cups (plus a tap
  or stepper alternative) and see the month update live with a ghost of the old plan; one core
  action before anything else; undo for allocations; success = goals met months later. Test with real Nigerian content (₦1,250,000.00,
  Yoruba/Hausa/Igbo strings) on mid-range Android. *(Norman; Victor; Yablonski; Figma)*
- **Riselist site:** real content first, one brand colour for every CTA, restyled testimonials
  with photos, alternating section bands; can be more expressive. *(Schoger — Visual Designer)*
- **Shared:** one token file (spacing 4, 8, 12, 16, 24, 32, 48, 64; grey ramp; type scale) on an
  accessible primitive layer, themed per brand. Sam changes things in hours, so run frequent 2–3 user
  rounds, and 5+ for expensive-to-reverse flows (payment, onboarding). *(Chainlift; Frost; Nielsen)*
- **AI features (chat agent, Drive Button matching):** apply section 7's AI-UX rules.

---

## 7. Not covered by the sources, but know this (reviewer additions, late 2026)

Reviewer's own practitioner knowledge, not any teacher's: the videos (2003–2024) skip it, yet it is table stakes.

**Accessibility floor (WCAG 2.2 AA, the legal and practical baseline)**
- Contrast 4.5:1 for body text, 3:1 for large text and for UI parts and focus indicators. APCA /
  WCAG 3 is still a draft; don't ship against it alone.
- New in 2.2: target size ≥24×24 CSS px (2.5.8); every drag has a single-pointer alternative
  (2.5.7); focus never hidden under sticky headers or cookie bars (2.4.11); don't make users
  re-enter data they already gave in the same flow (3.3.7, booking); no cognitive tests or
  copy-paste blocking at login (3.3.8; allow paste and password managers, offer passkeys).
- Real labels (never placeholder-as-label), visible focus rings, logical heading order, errors
  tied to fields with `aria-describedby`, `prefers-reduced-motion` respected, 200% zoom and 320px
  width without horizontal scroll. Test with a screen reader (TalkBack on Android, VoiceOver) and
  keyboard only, plus axe/Lighthouse; automated tools fully check only a minority of WCAG criteria.
- The European Accessibility Act has applied to new e-commerce and booking services sold in the
  EU since 28 June 2025, so Trameter's EU-facing flows are in scope.

**Performance is UX**
- Core Web Vitals at the 75th percentile: LCP ≤2.5s, INP ≤200ms (INP replaced FID in March 2024),
  CLS ≤0.1. Measure on a real mid-range Android over 3G/4G, not a MacBook on fibre.
- Respond within ~100ms (pressed state, optimistic update); skeletons over spinners; reserve
  space so prices and images don't shift layout. Motion 150–300ms, to explain change, never to delay.
- For Tereka and Nigerian users: small JS bundles, offline-tolerant (PWA, queued writes), and
  data-light images (AVIF/WebP, `srcset`, lazy loading).

**Forms and content design**
- Single column, labels above fields, mark optional rather than required, validate on blur not on
  every keystroke, and keep what users typed on error.
- Use `autocomplete` tokens, the right `inputmode`/`type` (numeric keypad for amounts and OTP,
  `one-time-code`), and locale formatting via `Intl.NumberFormat("en-NG", {style:"currency",
  currency:"NGN"})`. Accept phone numbers with spaces and dashes, and normalise them yourself
  (Spool's "payment fails on dashes" valley).
- Microcopy is design: buttons say the outcome ("Pay ₦45,000", not "Submit"); errors say what
  happened and how to fix it, without blame; write for an 8th-grade reading level; plan for
  30–40% text expansion in translation.

**Honest pricing and dark patterns (regulated, not just ethical)**
- Drip pricing is now illegal in many markets: the US FTC fees rule (in force May 2025) requires
  the total price up front for short-term lodging and event tickets; EU consumer law and the DSA
  ban dark patterns such as fake urgency, confirmshaming, pre-ticked add-ons and hard-to-cancel
  subscriptions. Show the total price, real scarcity only, one-click cancel equal to sign-up.
- In Nigeria the FCCPA (consumer protection, enforced by the FCCPC) and the Nigeria Data Protection
  Act 2023 (consent, data use) apply; ask for permissions in context, after showing value.

**AI and agent UX (Drive Button, the chat agent, any LLM feature)**
- Stream output and show progress for anything slower than ~1s; let users stop, edit, retry and
  undo. Show sources or reasoning when trust matters, and say plainly when the AI is unsure.
- Chat is not the default UI: use AI to prefill, suggest and rank inside normal controls, and keep a
  non-AI path. Confirm before any AI action that spends money or sends messages.
- Evaluate AI-generated UI (v0, Figma Make, Claude) like any junior's work: run section 3 and the
  accessibility floor above before shipping (Frost's "be the 10%").

**Current tooling and platform (late 2026)**
- Build on accessible headless primitives (Radix, React Aria, Base UI) or shadcn/ui-style
  copy-in components; theme with CSS custom properties. Modern CSS removes old hacks: container
  queries, `:has()`, native `<dialog>` and `popover`, the View Transitions API, `light-dark()`
  and `color-scheme` for dark mode, OKLCH colour ramps (Tailwind v4's default), and
  `text-box-trim` for Chainlift's optical padding (check support).
- Research beyond 5-user tests: product analytics and session replay (e.g. PostHog) to find the
  valleys, unmoderated remote tests (Maze, Lyssna) for speed, and contextual interviews (see the
  Mom Test in `startup-product-first-principles`) before building.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Airbnb — the Design Language System (2016).** One-off solutions from a growing team made iOS and Android drift
apart. A small designer-engineer group set four principles, a foundation (type, colour, icons, spacing) and one
component library defined in both Sketch and code; after the April 2016 release one team built nearly 50 screens in
a few hours. Their regrets: table rows needed more pattern work up front, and docs lagged. **Lesson:** run 1d's
inventory and tokens early; one token file for Trameter, Tereka and Riselist pays back on the first screen built from parts.
Source: [Building a Visual Language](https://airbnb.design/building-a-visual-language/)

**Sonos — the app rewrite that removed basics (2024, failure).** The May 2024 redesign dropped sleep timers, alarms
and key accessibility options and broke setups. Sonos put the short-term fix at $20–30M, delayed two finished
products, cut its revenue outlook, laid off about 100 staff, and its CEO stepped down in January 2025. **Lesson:**
Kano basics and Jakob's Law; never remove a basic in a redesign, and run 1c rounds with heavy existing users first.
Source: [Sonos Q3 2024 earnings call](https://www.fool.com/earnings/call-transcripts/2024/08/08/sonos-sono-q3-2024-earnings-call-transcript/); [MacRumors](https://www.macrumors.com/2025/01/13/sonos-ceo-steps-down-after-app-redesign)

**Citibank — a $900M payment from unset fields (2020, failure).** Citi meant to send ~$7.8M of Revlon loan interest.
In its Flexcube screen, "front" and "fund" also had to be set to an internal account; they were left empty, so ~$894M
of principal went out. Three people approved it under a "six-eye" check, all believing the screen was right; lenders
kept ~$500M until an appeals court ordered it returned in 2022. **Lesson:** sign-offs can't fix a broken conceptual
model; before any money moves, state the outcome in words ("Pay ₦45,000 to 3 recipients") (Nielsen #1, #5).
Source: [The Register](https://www.theregister.com/2021/02/19/citibank_money_mistake/); [Business Standard on the 2022 appeal](https://www.business-standard.com/amp/article/international/citigroup-s-epic-500-mn-blunder-ends-in-legal-victory-for-the-bank-122090900153_1.html)

**Jumia — a light web app for 2G Africa (2016–17).** 75% of mobile connections in its markets were 2G and users feared
app data costs. Jumia Travel's offline-first web app got 33% higher conversion than the old mobile site, 50% lower
bounce, 12x the native apps' users, 80% less data to first transaction; web push recovered 9x more abandoned carts.
**Lesson:** for Nigerian users page weight and offline tolerance are UX (section 7); build Tereka and Trameter
booking web-first and light before asking for an install.
Source: [web.dev: Jumia PWA](https://web.dev/case-studies/jumia); [web.dev: Jumia web push](https://web.dev/case-studies/jumia2016)

**Safaricom — M-Pesa built for the phones people had (2005–07).** Basic handsets meant a SIM-toolkit menu, two
languages (Swahili SMS within 160 characters) and a cheap agent phone instead of a POS. The pilot showed training was
the hardest part and people used it in unplanned ways, so the 2007 launch focused on "Send Money Home"; 20,000+
signed up in month one. **Lesson:** design for the dominant context (1a step 6), watch what users hack (step 2),
then cut to that one job, as Tereka should with its single core action.
Source: [Hughes and Lonie, M-PESA (Innovations, 2007)](https://files.ifi.uzh.ch/hilty/t/Literature_by_RQs/RQ%20304/2007_Hughes_Lonie_M-PESA-%20Mobile%20Money%20for%20the%20Unbanked%20Turning%20Cellphones%20into%2024-Hour%20Tellers%20in%20Kenya.pdf)

**Booking.com — every UI change is an experiment (2017).** Staff across departments run over a thousand concurrent
experiments; "every change, from entire redesigns and infrastructure changes to bug fixes, is wrapped in an
experiment", with a searchable log of past wins and failures. **Lesson:** this is 1c's "did it move the number?"
half; find problems in small rounds, then A/B test Trameter booking changes once traffic allows, and log every test.
Source: [Democratizing online controlled experiments at Booking.com](https://arxiv.org/abs/1710.08217)

**Domino's — the order a screen reader couldn't place (2019, failure).** Guillermo Robles, who is blind, couldn't
order on Domino's site and app with his screen reader. In January 2019 the Ninth Circuit held the ADA covers them
and rejected the "no clear rules" defence; the Supreme Court declined review that October. **Lesson:** section 7's
accessibility floor is a legal duty; screen-reader-test Trameter booking and the Drive Button before EU or US launch.
Source: [Ninth Circuit opinion summary](https://us9thcircuitcourtofappealsopinions.justia.com/2019/01/15/robles-v-dominos-pizza-llc); [CNBC](https://www.cnbc.com/2019/10/07/dominos-supreme-court.html)

---

## 8. Where to look in `references/`

| File | What it covers |
|---|---|
| `ux-1-wroblewski-advocates-spool-frost-schoger-showalter.md` | Wroblewski mobile essentials (posture, thumb zones, breakpoints); Figma Config 2024 design-system practice (variants, props, tokens, adoption, deprecation); Spool's Kano model; Frost "Is Atomic Design Dead?"; Schoger Transistor redesign; Showalter spacing; Kole Jain UI concepts tour; Nielsen information foraging; Norman on the term "UX" |
| `ux-2-yablonski-victor-wroblewski-zhuo-kennedy-schoger.md` | Yablonski Laws of UX (Jakob, peak-end, Hick, ethics); Bret Victor Inventing on Principle; Wroblewski Designing for Touch (target sizes, gestures, discoverability); Zhuo's three questions; Kennedy advanced polish; Schoger Bad About redesign; Norman affordances and signifiers; Nielsen's 10 heuristics walkthrough; Norman human-centred design |
| `ux-3-schoger-frost-theory-norman-chainlift-nielsen.md` | Schoger Little Details, Refactoring UI (travel booking example: tables, shadows, text on photos) and Think Like a Visual Designer (dark mode, content first); Frost Atomic Design 2015 (interface inventory, workflow); Design Theory on Rams; Norman emotional design; Chainlift spacing science; Nielsen 5-user design process, ROI criteria, heuristic evaluation |
