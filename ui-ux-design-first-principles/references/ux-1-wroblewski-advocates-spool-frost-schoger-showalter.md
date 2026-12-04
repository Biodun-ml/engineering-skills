# ux-1 — cross-cutting principles

1. **UX is the whole journey, not the screens.** Design every touchpoint from discovery to purchase, onboarding, support and word of mouth. Map it on a frustration-to-delight scale and fix the deepest valleys first. *(Don Norman — The Term "UX"; Jared Spool — Kano)*
2. **Basics before delight.** Basic expectations (correct data, working payments, hot water) take heavy investment, only bring you to neutral, and are noticed only when they fail. Delight laid over broken basics is wasted (Hyatt, Apple Maps iOS 6). *(Spool — Kano)*
3. **Features rot experiences; curation is strategy.** Each feature adds UI complexity. Study real usage, prune to the few things people use, and say "no" by default. Otherwise a disruptor ships the simple version. *(Spool — Kano; echoed by Figma on design-system complexity)*
4. **Delight comes in three forms: pleasure, flow and meaning.** Rich, honest product story (Crutchfield buyers spent 137% over budget vs ~89% at Walmart). Flow: ask the disqualifying question first and look up data instead of asking for it (Progressive: 6 screens, under 5 minutes). Meaning must be authentic. Delighters decay into expectations. *(Spool — Kano)*
5. **Innovation is combining existing parts to add value at the most frustrating moment** (SnapTax: camera + OCR + e-file). *(Spool — Kano)*
6. **Design for the dominant real context: portrait phone, one thumb.** 94% of phone use is portrait and ~75% of interactions are thumb-driven. Put primary actions in the bottom thumb zone, use big targets, and keep the main CTA visible on short viewports. *(Luke Wroblewski — Mobile Design Essentials)*
7. **Adapt to properties and posture, not device lists.** Breakpoints go where the layout breaks. Support all input modes at once and surface hints for the richer ones. Size UI by viewing distance (~0.5 inch of element per foot, Netflix: 500 SKUs collapse into 4 postures). *(Wroblewski)*
8. **Hierarchy comes from contrast: size, weight, position, colour.** One primary action per view. Hierarchy beats semantics, so a non-primary destructive action is a quiet tertiary button placed away from frequent targets, not a big red one. When text gets bigger, lower its contrast. *(Steve Schoger — Refactoring UI; Kole Jain)*
9. **Spacing is grouping.** Use a 4/8px scale and space outside-in: wrapper 24, sections 32, title-to-group 24, card padding 16, chips 8, minimum element gap ~6. Gaps inside a group must be smaller than the gaps around it. *(Jesse Showalter; Kole Jain)*
10. **Systematise visual primitives.** Use a fixed solid grey palette of 9-10 steps (no opacity greys), a colour ramp from one brand hue, semantic colours with meaning only, one typeface, few type sizes (≤6 for marketing pages, ≤24px for dashboards), 16px base text, 40-48px controls, icons sized to line-height. *(Schoger; Jain)*
11. **Separate with background, space and subtle shadow before borders.** Shadows should be low-opacity and high-blur. In dark mode, show elevation with lighter surfaces. Alerts use a soft tinted background with dark text of the same hue. Images under text get a gradient, not a flat overlay. *(Schoger; Jain)*
12. **Signifiers and feedback for everything.** Make affordances visible: selected, disabled and link states, and no fake buttons. Every control needs default, hover, pressed, disabled and loading states. Inputs need focus, error and warning states. Confirm outcomes with micro-interactions (e.g. a "Copied" chip). Remove status messages when the process ends. *(Jain; Schoger)*
13. **Consistency beats local optimisation.** The same submit position everywhere matters more than left vs right. Show active nav by colour, not weight, to avoid layout shift. *(Schoger)*
14. **Test small and iterate.** About 5 users per round, fix, retest v2. Fixes can fail or create new problems, and missed issues carry over anyway. *(Jakob Nielsen/NN/g — Information Foraging)*
15. **Think in atomic levels and validate at the page level.** Atoms, molecules, organisms, templates, pages. Components are only proven with real content and states (long text, missing image, logged out). *(Brad Frost — Is Atomic Design Dead?)*
16. **Design systems are products for designers and developers.** Approach complexity with caution, ground decisions in ranked priorities, validate before rolling out. Split mega-components, hide and scope back-end tokens, keep the system moving slower than the product, and use deprecation paths. *(Figma — Config 2024 design systems)*
17. **Brand in tokens, behaviour in shared accessible components.** Don't hand-build commodity widgets (date pickers, form fields). The average home page has ~50 accessibility errors. Theme an accessible base via CSS custom properties and design tokens. *(Frost; Figma)*
18. **Bring engineers in early and agree on edge cases** (long and translated text, i18n, ambiguous controls). 55% of front-end devs want earlier involvement. *(Figma — Config 2024)*
19. **AI makes producing UI cheap, so validation is the scarce skill.** Be the 10% signal: check accessibility, real content and ethics before shipping. *(Frost)*

## Luke Wroblewski — Mobile Design Essentials Part 1, Conversions@Google 2015 (https://www.youtube.com/watch?v=ZhnN1CdwvTs)
**Design for the medium: understand a screen's output, its input, and the human's posture toward it, then adapt the interface to those properties instead of to device names.**

- **Mental models / first principles**
  - "Online time is screen time": the glass is the window to the software, so designers need deep knowledge of screens the way a sculptor knows marble. Know the material before you shape it.
  - Not all screens are equal. Of the huge spread of devices (watches, VR, TVs, phones), the one that dominates growth and usage is the smartphone. Wroblewski's prototype mobile device: **4 to 5.5 inch screen, portrait, used one-handed**. Use that as the default baseline.
  - Three lenses for cross-device design: **output** (size, resolution, aspect ratio), **input** (touch, cursor, keyboard, pen, sensors), **posture** (viewing distance, grip, environment). The first two are device facts. Posture is about the human, and teams skip it most often.
  - His job description: "I make boxes for people to fill in on computers". Search, checkout and posting are all input boxes, so how people fill a box (typing vs camera, GPS, voice) is a lever for design.

- **Mechanisms & numbers given**
  - Usage data (Flurry): small phones (<3") are a decent share of devices but a much smaller share of active users, and only **~4% of sessions vs 16% of devices**. Medium phones are ~69-72% of active users. Full tablets: 7% of devices, 13% of active users. Count usage, not installs.
  - Average phone size was ~4.8" in 2015. Asia/Korea skew bigger (5-6"). Africa and South America ranged up to ~5.5". (note: 2015 data; today's phones are usually 6-6.8", but portrait and one-handed still dominate.)
  - Orientation: **94% of smartphone screen views are portrait**. Tablets are about 50/50, and landscape share grows with screen size from ~7" to 11".
  - Grip (Steven Hoober, ~1,300 field observations): **49% one-handed, 36% cradled (two hands), 15% two-thumbs**. Most cradled use is still the thumb, so **~75% of interactions are thumb-driven**.
  - Responsive web = fluid grid + fluid media + media queries, where the UI asks the screen a property (width, height, resolution, later hover/pointer, light level) and adjusts.
  - **Breakpoints go where the layout breaks, not at device widths.** Squeeze the page until the logo and menu collide or line length gets bad, then fix it there. Device sizes like 768 vs 820 don't matter.
  - Case results after optimising for mobile: one e-commerce site saw **+350% smartphone revenue and +178% tablet revenue** from a single breakpoint. Walmart saw **+20% mobile conversion**. Staples found new customers come from mobile and repeat users from desktop. His extra reason for low mobile conversion: the experience was never designed for mobile.
  - Resolution went from ~100 ppi (PC) to 200 to 326 (Retina) to 441 to 538+ ppi. A 5" phone now has 2560x1440, the pixels of a 27" monitor. Treat it as an opportunity, but don't send a 10 MB Ultra-HD hero image to a phone on a metered plan. Use resolution media queries or srcset, vectors and CSS.
  - Aspect ratios moved from 4:3 to 16:9/16:10 because half of North American downstream traffic is video. On short, wide viewports, **tighten vertical spacing and move the primary CTA up so it is always visible** ("where's the fold?" becomes a non-question).
  - Map example: in portrait, side menus squeeze the content. The fix is to push navigation to the bottom or off-canvas so the content keeps the space.
  - **Posture / viewing distance (Netflix)**: Netflix runs on 500+ device SKUs, but by viewing distance there are only 4 postures: 10 ft (TV), 2 ft (laptop), 18 in (tablet), ~1 ft (phone). Box art is sized in physical inches: **~1" phone, 1.75" tablet, 2.25" laptop, 5.25" TV**. That is roughly **half an inch of element height per foot of viewing distance**. The London Underground type rules use the same logic. Pixels lie here: a 50" 1080p TV and a 5" 1080p phone have the same pixel count but need completely different UIs.
  - Google Glass rendered pages like a wall display board seen from ~8 ft away.
  - Thumb zones: bigger phones grow the "ow zone" (top corners). Move frequent actions to the bottom. Examples: an inverted list with the most-used items at the bottom, Material's FAB, and Foursquare Swarm moving check-in from the top right to the bottom. Touch laptops and tablets are gripped at the sides, so Windows put persistent commands at the screen edges.
  - Environment: nav apps invert to a dark UI in low light using the ambient light sensor. The same idea applies to reading apps.

- **Decisions & trade-offs**
  - Input: don't try to detect one input mode and switch UIs. Detection is unreliable and users change modes mid-session. **Support every input at once (touch, mouse wheel, double-click, keyboard) and surface hints** for the richer ones (e.g., show keyboard-shortcut tips on large screens). Using screen size as a guess for "has keyboard" is a hack, so prefer pointer/hover media features where they exist.
  - Optimising per device class costs work, but it pays back on exactly the devices where growth is happening. Moving metrics on the mobile line has the biggest effect.
  - Voice won't replace screens for browsing-type tasks because it is awkward in public. Wearables are always on, so they may complement phones rather than replace them.

- **Rules of thumb**
  - Default canvas: portrait phone, one thumb. Design there first.
  - Put primary actions in the bottom-middle thumb zone. Avoid frequent targets in the top corners.
  - Make touch targets finger-sized. His airplane example: a woman scrolls fine but can't hit tiny links and has to shift to a two-hand grip.
  - Size UI in physical units relative to viewing distance when designing for TV, kiosk or large screens.
  - Serve images matched to resolution and bandwidth.
  - Keep the main CTA visible on short/wide viewports.

- **Failure modes**
  - Designing for device lists instead of properties and posture (500 SKUs become unmanageable).
  - Shipping desktop layouts to phones and blaming low mobile conversion on users.
  - Tiny tap targets and key actions placed in unreachable corners.
  - Sending huge images to phones on metered data.

- **Relevance to Sam**
  - **Tereka** (Nigerian mobile users, often on mid/low-end Android and costly data): design for one thumb, portrait, on ~6" screens. Put "add money / move to cup" in the bottom thumb zone. Keep image weight tiny, since data cost matters even more in Lagos than in his $60-plan Dublin example.
  - **Trameter booking flow**: mobile is where new customers arrive, so optimise checkout per device class. Keep "Book" pinned and visible on short viewports. Add breakpoints where the layout breaks.
  - **Drive Button widget**: it is embedded in unknown blog layouts, so it should respond to its container width (container queries), not the device. Its tap target must be thumb-sized on phones.
  - **Search boxes**: think beyond typing. Use GPS for "near me", dates from calendar pickers, and camera or voice where it fits.

## Figma designer advocates (Anna, Alexia, Chad) — Config 2024: Design systems best practices (https://www.youtube.com/watch?v=MJTCfSFLUGE)
**A design system is a product whose users are your designers and developers. Keep it simple, tie it to priorities, validate before shipping, and treat it as a living thing run by people.**

- **Mental models / first principles**
  - Three core principles:
    1. **Approach complexity with caution.** Complexity makes a system rigid and expensive to maintain and teach.
    2. **Be grounded in your priorities**, e.g. efficiency (build faster), consistency (same experience across products) or communication (designers and engineers understand each other). Rank them, because they decide the trade-offs. Expect them to change as the org changes.
    3. **Validate before execution.** Pilot small, gather signal, iterate. Rolling back an org-wide change causes "whiplash" and erodes trust in the system.
  - **Consumer-first**: the "users" of a design system are the people building with it, not end customers. Optimise for how fast a designer gets what they need in their workflow. Clarity beats cleverness.
  - Diminishing returns (citing Nathan Curtis): every added component costs more to maintain and gives each consumer less value. It is much easier to add components, styles and variables than to remove them.
  - Over-optimising usually comes from good intentions: one "super component" that covers every case, or copying the multi-brand, multi-platform setup of a huge org you are not.

- **Mechanisms (Figma specifics, transferable to code components)**
  - Figma saw a component set with **over 20,000 variants**. If you can't tell whether a component is an input, a dropdown or a text area, it has grown too far.
  - Split test: (1) will all options behind the default be obvious to a consumer at first sight? (2) are all variants actually interchangeable in the same use cases? If either answer is no, split the set. Dragging variants out keeps the links because IDs are preserved.
  - **Variants vs props**: variants show visual states, and props expose the overridable parts (swap icon, edit text, toggle visibility). Props can cut component weight by ~50%+ and are self-documenting. Using both together is the best practice. In code terms these map to state enums and slot/content props.
  - Order props so related ones sit together (a boolean that toggles another prop should sit next to it). Use **action-oriented names** that say what the toggle does.
  - Nested instances: "bubbling up" child props improves discoverability, until the panel becomes information overload. Only surface child props that matter to the flows being built (a checkbox that is always on doesn't need surfacing). Rename repeated nested layers so dropdown entries can be told apart. Put extra guidance in component descriptions.
  - **Variables vs styles**: raw values (a colour, a spacing number) are variables that feed layouts directly. Composite values (gradient, shadow, text style) are styles that bundle several variables. For typography, make a variable per parameter (family, size, line-height, weight), embed them in text styles, publish only the styles, and **hide the back-end variables** from consumers.
  - **Scoping**: restrict each variable to the fields where it applies (e.g., border-width only appears on strokes, never on padding). The architecture can be as complex as needed behind the scenes while consumers see only relevant choices. This is the same idea as primitive vs semantic tokens.

- **Designer-developer collaboration**
  - Figma's survey of 200 front-end devs: **55% wish they were brought in earlier; only 43% work with designers daily**.
  - Before building, agree on edge cases with developers. Example: a pill button when translated text gets long — truncate, swap the word, overflow, or wrap (which turns the pill into a "squircle")? Also: will people understand whether a control is tabs, nav or a stepper? Share test findings and the reasons behind decisions.
  - Agree on prop names (code-aligned vs designer-friendly). Attach dev resources (Storybook, GitHub links) to components so they survive even when an instance is detached.

- **Adoption & community**
  - Find champions: (a) enthusiasts, spotted through comments, branches, proposals and heavy library usage; (b) influential people (managers, ops) who control team workflows. Give them reusable training material. Capital One built an interactive "flight simulator" onboarding modelled on Figma playground files.
  - Reward contribution: put it in career levelling and performance reviews, and use badges, certificates and swag.

- **Measurement**
  - Qualitative and quantitative together, like user research. Any insight beats deciding in a vacuum.
  - Structure comment feedback with shared tags or emoji (priority, expected action) so it can be searched and synthesised. Teams at HubSpot, Swapcard and Hasura do this.
  - Two layers of metrics: **business metrics** tied to the priorities (efficiency, consistency) and **system health** (scale, adoption, anomalies).
  - Adoption can be measured by **breadth** (share of teams using the library) or **depth** (share of layers in hand-off files that come from the system). Use linting plugins, library analytics (CSV export) and the REST API for custom dashboards (Pinterest wrote up how they did this).

- **Change management**
  - "Nothing is forever": carousels die, rebrands happen (Chad's previous company went through 2 full rebrands, with a third being explored). Tokens get you most of the way, but overrides, custom patterns and divergent codebases resist.
  - The system should move **slower than the product** and be informed by it. Publishing at speed causes "flavour of the week" chaos.
  - Don't disrupt the source of truth. Use a branch or duplicate library for big overhauls. Share the branch's dev link and merge only when the code is ready too. Archive explorations so they can be restored later.
  - Breaking changes are inevitable. Pilot on a simple component, then an advanced one, then the most complex, then real design files. Use a **deprecation mode** with naming and visual hatching on deprecated components (Verizon's approach) and give a migration path.

- **Rules of thumb**
  - Fewer, clearer components. Split when variants aren't interchangeable.
  - Expose only what consumers need: scope, hide, and order the props.
  - Make the prioritisation matrix explicit: quick wins, long-term work, and "if time".
  - Bring developers in at design time and agree on edge-case behaviour (long text, i18n) up front.

- **Failure modes**
  - Mega-components, copying FAANG-scale systems, shipping before validating, publishing churn, editing the main library in place, and launching the system and calling it "done".

- **Relevance to Sam**
  - As a small team across Tereka, Riselist and Trameter widgets, Sam should not build a big system up front. Start with **tokens** (colour, spacing, type scale, radius) as primitive values with semantic aliases (e.g. `color.surface`, `color.danger`). Add a small set of components with clear props.
  - **Drive Button** is embedded in third-party blogs, so its themeable surface should be a few scoped tokens (accent colour, radius, font inherit), not dozens of variants.
  - Plan for long text now. **Yoruba, Hausa and Igbo strings, and Naira amounts like ₦1,250,000.00**, will break pill buttons and cards.

## Jared Spool — Building a Winning UX Strategy Using the Kano Model, USI 2015 (https://www.youtube.com/watch?v=Hr1rN3jibIk)
**Satisfaction comes from three kinds of investment. Meet basic expectations first (they only prevent frustration), curate performance features so they don't rot, and only then add delight through pleasure, flow and meaning.**

- **Mental models / first principles**
  - **Hyatt cautionary tale (2009)**: falling satisfaction led to "random acts of generosity" (free upgrades, paid room service), while the real causes went unfixed: broken AC, slow elevators, sloppy service, broken glass left for days, frozen pies served at banquets. Delight can't buy back broken basics.
  - **Journey map on a frustration-to-delight scale**: plot every touchpoint (search, property description, booking, payment) as a peak or valley. Example: payment fails on dashes in phone numbers or the CVV. This tells you where to invest.
  - The middle of the scale is "usable", meaning neither frustrating nor delightful. Getting from frustrating to usable is **subtractive** (carve away the frustration, like Michelangelo removing stone). Getting from usable to delightful is **additive**. "Not sucky" is not the same as delightful, and they need different methods.
  - A strategy must answer: what to build, where resources come from, **what to say no to**, how to judge success, how to differ from competitors, where value is added, and what it costs. Strategy is an investment decision.

- **Kano model (Noriaki Kano)**: satisfaction (y-axis) against investment (x-axis) gives three curves:
  1. **Performance payoff**: linear, more investment brings more satisfaction. This is "more features". The trap is **experience rot**: each feature adds menus, buttons and options, so complexity grows and the experience degrades. This creates design debt. A startup with 3 great features takes big-customer money for one-off features until new users can't do basic things. Smart companies study usage, find most users use only a few features, and **prune**. If you won't prune, a disruptor will ship just the 3-5 features people actually use, well integrated, and customers will switch. The defence is **curation and saying "no"** to almost every feature idea.
  2. **Basic expectations**: these need heavy investment just to reach neutral. They can remove frustration but never create delight. Nobody praises the toilet. You don't choose them: others set them (the industry, history, competitors), and you must meet them even though you never promised them.
     - Instant hot water in a 32-storey Hyatt needs circulating pumps and heaters running all night. Cut that at 3 a.m. and you frustrate the guest with a 6 a.m. flight.
     - Netflix set its own expectation of a huge catalogue in the DVD era. Streaming licensing shrank it, and users, who can't see the contracts, spend Saturday night hunting for something available.
     - Apple Maps iOS 6 was the best app of its day (excellent accessibility for blind users, with sonic cues and street names read aloud), but the data failed: a fake airfield in "Airfield, Ireland", a melted Hoover Dam. Great features can't compensate for broken basics, and **data quality is a basic expectation**.
     - You only learn about basic expectations when you miss one, so keep researching them continuously.
  3. **Excitement generators (delighters)**: this is where delight comes from. Dana Chisnell's three routes:
     - **Pleasure**: the Significant Objects project bought eBay junk for ~$3, had writers invent stories, and resold one figurine for **$193**. In Spool's camera-buying studies participants were given the purchase money. At Walmart.com (manufacturer copy-paste) they spent ~89% of it. At **Crutchfield** (staff enthusiasts make videos, deep comparison tables, "what's in the box") they spent 100% plus **137% more of their own money**. Rich, honest product story is cheap and high-return.
     - **Flow**: legacy online car insurance took ~20 minutes of forms, then said "not available in your area". Progressive asks for the postcode first and confirms eligibility immediately. Then it takes name, address and DOB, pulls your vehicles from the motor registry, auto-fills the equipment, and gives a full quote in **6 screens and under 5 minutes**. The lesson is to put the disqualifying question first and look up data instead of asking for it.
     - **Meaning**: Zipcar rents by the hour, includes gas and insurance, and parks cars nearby. It builds community: neighbourhood parties where badges show the car you rent, free rentals for delivering holiday toys, half-price rentals for driving voters to the polls. Meaning is the most expensive and must be **authentic**. United advertising its care of Olympians rings false when ordinary passengers are mistreated.
  - **Delighters decay into expectations**: hotel Wi-Fi went from amazing to mandatory in a few years, and now in-flight Wi-Fi is expected (and expected to be cheap or free).

- **Innovation**: map the current experience and the aspirational one. Innovation lives in the gap and is best aimed at the **most frustrating** moments. Intuit SnapTax photographs the employer form, extracts the fields, shows the filled return and e-files. For the **48%** of Americans whose taxes are all on that form, filing takes under 15 minutes. None of its parts were invented (camera, OCR, e-filing). **Innovation = combining existing things to add value.**

- **Decisions & trade-offs**
  - Spend in order: basics, then curated performance, then delight. Delight laid over broken basics wastes money (Hyatt).
  - More features bring short-term revenue but long-term rot. Pruning costs internal politics but protects the experience.
  - Pleasure through content and story is the cheapest delighter. Meaning is the most expensive and the riskiest if it isn't authentic.

- **Rules of thumb / checklist**
  - Build a frustration-to-delight journey map for every key flow and fix the deepest valleys first.
  - List your category's basic expectations (including ones competitors set) and research them continuously.
  - Ask for the eligibility or disqualifying input first. Prefill from data you can look up.
  - Default to "no" for feature requests that serve one customer.
  - Re-check delighters yearly. They become table stakes.

- **Failure modes**: delight as a bandage, feature bloat and experience rot, cost-cutting a basic expectation, inauthentic "meaning" campaigns, and treating innovation as invention instead of value-adding combination.

- **Relevance to Sam**
  - **Trameter**: for travel, the basic expectations are accurate location data, correct prices and availability, and a payment form that accepts Nigerian phone formats and cards. A wrong place match is Trameter's "Airfield, Ireland". Booking flow should follow Progressive: destination and dates first, fail fast on availability, prefill traveller data. Supplier content (Viator copy) should be enriched Crutchfield-style with honest local notes and comparisons, not pasted as-is.
  - **Tereka**: the basics are trust, correct maths and no data loss. Delighters could be pleasure (copy written in a warm local voice), flow (SnapTax-like: photo of a payslip or bank SMS fills in the plan) and meaning (community or savings-circle features, but they must be authentic). Guard against experience rot as features accumulate.
  - **Drive Button**: one job (book this trip) done in very few steps. Say no to extra options.

## Brad Frost — Is Atomic Design Dead? Hatch Conference Berlin 2023 (https://www.youtube.com/watch?v=PK_PICNTgAg)
**Atomic design is not a naming scheme but a mental model of UI as a nested hierarchy that runs from atoms up to real pages. It keeps the design system and the products it serves in a two-way relationship. The next step is a shared, accessible, themeable component base so nobody rebuilds the date picker again.**

- **Mental models / first principles**
  - History in brief: hand-written HTML (GeoCities), then sliced Photoshop comps, then brand books (since the '60s, but they don't tell you how to build a site), then Web 2.0 apps and mobile apps, each with separate Photoshop files "loosely connected" by dotted lines. Then Bootstrap and responsive design (2010-11), modular CSS (SMACSS, BEM, OOCSS), and Angular (2012) and React (2013) baked components into the foundations.
  - Team libraries arrived in Sketch and Figma only in 2017. Design systems (the first Clarity conf was 2016) and **design tokens** followed. Tokens define brand values once and ship them to web, iOS and Android regardless of stack. Web components deliver UI into any framework or CMS. Tools like zeroheight document the Figma and Storybook libraries live in one place. The trend is from PDFs to **importable, deployable** systems. There are also "recipes" or child systems, e.g. Material, then YouTube- and Gmail-specific patterns.
  - **The core relationship**: the system informs products, and products inform the system. Three failure dynamics:
    - The ivory-tower system team crafting the "perfect button" off to the side.
    - The **"pattern police"** punishing every detached instance.
    - The product swallowing the system so nothing is reusable.
  - **Atomic design levels** (they apply to any UI: Bloomberg terminal, ATM, iOS app):
    - **Atoms**: label, input, button. They can't be broken down further, roughly raw HTML elements, and are not useful alone.
    - **Molecules**: simple functional groups (label + input + button = search form). The label now defines the input, and the button acts on the form.
    - **Organisms**: complex sections such as a header (logo atom + nav molecule + search molecule) with their own properties and responsive behaviour (collapses to a hamburger at a breakpoint).
    - **Templates**: the skeleton or scaffolding showing how things fit together on a screen, content-agnostic.
    - **Pages**: templates filled with **real representative content**. This is what users see, and it is where you **validate the lower levels**. Does the card survive this photo and this long headline? Test states here too: logged in vs out, admin vs user, new vs veteran.
  - Frost's inbox is full of people arguing about the names (elements, modules, blocks, "screens not pages"). His answer: the labels don't matter, the interconnected hierarchy does.

- **The irony of design systems and the "global design system" idea**
  - Systems exist to stop 7 teams building 7 accordions, yet every company worldwide now builds the same accordion, tabs, form fields, and primary, secondary, icon-only buttons. Today's web platform is "IKEA parts" (dowels and screws) and everyone assembles their own dresser.
  - Evidence that this fails: **WebAIM Million** reports about **50 accessibility errors per home page** on average, mostly basic (unlabelled inputs and so on). He treats accessibility as a proxy for quality.
  - His proposal is a prefab layer above raw HTML: common components (date picker, form field with built-in label association) that are accessible and correct by default and ship plain, near browser-default styling. Teams then flow **design tokens via CSS custom properties** into them for their own look. Fix an accessibility bug once and the whole world gets the fix. "Artisanal form fields" keep aesthetic control while structure, semantics and behaviour are shared.
  - Date pickers are his example of wasted talent: right arrow, next month works the same in Germany and the US.

- **AI and "Death to Bullshit"**
  - He cites a projection that ~90% of online content could be AI-generated by 2025 (note: a speculative forecast, not a measurement). Sturgeon's law says 90% of everything is crap, so you have to choose to be in the 10% signal.
  - "Bullshit" in UX means superfluous, cluttered, clunky, needlessly complex, or deceptive and insincere.
  - Using AI is fine, but you have to check and validate the output for quality and ethics. That takes longer than generating it, and that gap is the choice you face.

- **Decisions & trade-offs**
  - Building custom components gives full control but means re-solving accessibility and behaviour. Shared or prefab components with tokens give correctness for free plus the brand look. For most components, prefer shared and spend the custom effort on what differentiates the product.
  - Strict governance gives consistency but invites rebellion and detaching. Loose governance means the system gets absorbed. Aim for a feedback loop.

- **Rules of thumb**
  - Always validate components at the **page level with real content and real states** (longest name, missing image, empty state, error).
  - Put brand in tokens and keep structure, semantics and accessibility in shared components.
  - Don't spend design time on solved commodity widgets. Use a good accessible library (e.g., headless or a11y-first primitives).

- **Failure modes**: arguing about taxonomy names, systems built in isolation from product reality, "pattern police", assembling primitives by hand and shipping basic accessibility bugs, flooding the world with unvalidated AI output.

- **Relevance to Sam**
  - Build Tereka, Riselist and Trameter UI on an accessible primitive layer (e.g., Radix, React Aria or native elements) plus a token file per brand. One button and form-field implementation can then be themed three ways. The Drive Button can be a **web component** themed by CSS custom properties, so it drops into any blog CMS (WordPress, Ghost, Substack-like) regardless of stack, which is exactly Frost's argument.
  - Test Trameter cards at the page level with real data: very long place names from GeoNames, missing photos, ₦/USD prices.
  - Since Sam builds heavily with AI, Frost's warning applies directly: add a validation step (accessibility lint, real-content review) before shipping AI-generated UI.

## Steve Schoger — Refactoring UI: Transistor (https://www.youtube.com/watch?v=ZT4WRRhacWk)
**A live redesign of a developer-built settings page. Visual polish comes from many small, systematic decisions: width, type scale, a fixed grey palette, alignment, de-emphasis, background instead of borders, and hierarchy over semantics.**

- **Mental model**: start with **global, non-destructive changes** (page width, base font, palette, nav) because the template is shared, and check the effect on other pages before making global changes. Then fix the **most complex instance** of a repeated pattern (the YouTube auto-post panel) and roll the solution out to the simpler ones.

- **Mechanisms & concrete numbers**
  - **Max width**: 1127px gave over-long inputs and reading lines. Reduce to **960-1024px**.
  - **Base font 16px** (1rem) instead of 14px. Build the hierarchy around it. When type grows, **scale line-height, margins and padding proportionally**.
  - **Grey palette**: inconsistency came from greys made with **reduced opacity**, which read differently on each background. Use a **fixed palette of 9-10 solid greys** defined up front, enough for light and dark mode. Tint them slightly blue for a cool look. With Tailwind's default greys, **600-900 pass contrast on white and 100-600 pass on black**.
  - **Nav active state**: don't use bold for the active link. Weight changes text width and makes the nav shift between pages. Keep the weight constant and use **colour only**.
  - **Reading width without narrowing the box**: increase the description text to **18px** so lines hold fewer characters while the block keeps the shared container width. Bigger text grabs attention, so **lower its contrast** to a lighter but still accessible grey.
  - **Alignment**: indent all panel text to one scan line next to the icon. Misaligned inputs and buttons across panels break scanning.
  - **Icons**: don't scale simple icons up (it looks clunky). Make them feel bigger by **placing them in a shape** (circle background). This also unifies the section icons.
  - **Hierarchy fixes**: a label and title styled like buttons misled users. Remove the button styling, make the title large, and de-emphasise the label with size, weight and colour. The title is actually an external link, so add an **external-link icon**. When two titles compete (both large and bold), reduce the weight of the less important one.
  - **Destructive actions**: developers default to red. If disconnect isn't the primary action, give it a **secondary or tertiary treatment** (soft grey, bolder weight and an icon so it still looks clickable). **Move it far from the link it sits beside** (right edge) to avoid accidental taps. A light border then ties it back to its context. Semantics come after hierarchy, and you add confirmation for the dangerous step itself.
  - **Borders**: too many make a design busy. Separate regions with **slightly different background colours** plus extra spacing. A container with a shadow doesn't need a border as well.
  - **Form flow**: keep inputs in the same column all down the page (the preview card and inputs were swapped to match the mailing-list section). Split 50/50.
  - **Inputs/buttons**: **40-48px tall**. Drop the **uppercase labels** for legibility. Use a consistent **2px** border width and soften the border colour to compensate for the extra weight.
  - **Button colour**: green Save plus a louder image-upload button was a hierarchy failure, and white on green failed contrast. Use the **brand colour for primary**. If the brand colour is yellow or red (warning or danger connotations), **use near-black dark grey as primary**. Make secondary buttons inverted: soft grey background with dark text.
  - Place **help text next to the action** it explains (upload constraints beside the upload button). Add a **label to preview cards** so it's clear what they show.
  - **Transient status**: the "posting all previous episodes" note stayed forever. Show it prominently right after connecting, as a **neutral alert** (neither success nor error), and remove it when processing completes.
  - **Alerts**: instead of a dark background with white text (hard to get accessible), use a **soft tinted background with dark text of the same hue** from the palette. The same inversion applies to the completion check: light green background, dark green check.
  - **Submit button position**: consistency matters more than side. His earlier employer's testing found left vs right didn't matter as long as it's the same everywhere. Twitter leaned right, but someone raised accessibility concerns (e.g. screen magnifier users following the left edge), so he **left-aligned it under the form** and flagged that it needs more research. Links use one consistent style.

- **Rules of thumb / checklist**
  1. Constrain the width (~960-1024 for app content). Base font 16. Scale spacing with type.
  2. Use one solid grey palette (9-10 steps), never opacity greys for text.
  3. Show active states by colour, not weight.
  4. Align text to a common edge. Put icons in shapes.
  5. Hierarchy before semantics: one primary per view. Destructive does not automatically mean red.
  6. Separate with background, space and shadow before reaching for borders.
  7. Controls 40-48px. No uppercase labels. Consistent border widths.
  8. Alerts: soft background with dark text. Messages that describe a process should disappear when it finishes.
  9. Keep the submit position consistent across the app.

- **Failure modes**: opacity-based greys, bold active nav causing layout shift, things that look like buttons but aren't (false affordance), links that don't look like links (missing signifier), destructive buttons that shout and sit next to frequent targets, border overload, white text on mid-saturation colours.

- **Relevance to Sam**
  - **Tereka**: a "delete plan / reset cup" action should be tertiary, placed away from frequent targets, and confirmed. Status like "syncing transactions" should be a neutral, temporary banner. Brand colours like orange or red shouldn't be the primary button colour if they read as warnings; use near-black or a calm brand hue instead.
  - **Trameter booking and Riselist forms**: 44-48px inputs (also good for thumb targets on mobile), labels in sentence case, one primary CTA per step, help text beside the field.
  - **Drive Button**: on unknown host backgrounds, use solid colours from a fixed palette, not opacity tints, to keep contrast predictable.

## Jesse Showalter — Master Spacing in UI Design (https://www.youtube.com/watch?v=cf95Z7Ngg8k)
**Pick a spacing system (an 8px grid) and apply it "outside-in": the biggest gaps sit between the biggest groupings and shrink as relationships get closer. Spacing is how you show what belongs together.**

- **Mental models**
  - Spacing is one of the clearest differences between junior and senior designers. A system exists so you **decide quickly and ask fewer questions**.
  - A column grid (e.g. 6 columns) helps with sizing and placement but doesn't tell you how far apart things should be. A **base-unit system** does. Showalter uses **8px** for spacing, corner radii and even type sizing, with 4px for fine adjustments.
  - Two forces to balance: **embrace whitespace**, but **don't separate related things so far that the grouping is lost** (proximity, Gestalt). Space between items must be smaller than the space around their group.

- **Hard numbers he gives**
  - At least **~6px** between any two adjacent elements. His example: a logo badge 1px from its text lock-up looks cluttered and illegible when scaled up.
  - Tappable buttons spaced **12-42px** apart depending on their size (to prevent mis-taps).
  - **Outside-in method**, from large to small:
    1. **Outer wrapper** padding (screen edge): **24-30px**. He uses **24** because it fits the 8 grid.
    2. **Between sections/containers** (e.g. "Full-time jobs" vs "Freelance jobs"): **32px**.
    3. **Section title to its content group**: **24px**. The title belongs to its cards more than to the previous section.
    4. **Between items in a group** (card to card): consistent, and smaller than title-to-group.
    5. **Inside cards/rows** (padding, copy to controls): **16px**, less than the gap between cards.
    6. **Horizontal gaps between buttons and tags**: **8px**.
    7. **Between basic elements** (icon to label, etc.): **6px**.
  - Result: 24, 32, 24, 16, 8, 6, a monotonic tightening from the outside in. It is easy to scan and the relationships are clear (a section's label sits closer to its cards than to the next section).

- **Decisions & trade-offs**
  - 24 vs 30px wrapper: 30 feels airier, 24 fits the 8-grid. Either is fine if it's applied consistently.
  - Pushing some elements to the right edge to spread information out is a stylistic choice. It works if everything else follows the system.
  - Use Figma Auto Layout (or flex/grid `gap` in code) so the spacing rules are enforced, not hand-nudged.

- **Rules of thumb / checklist**
  - Every gap is a multiple of 4/8. No 13px or 7px.
  - Inner spacing must be smaller than outer spacing. If two things are equally spaced from everything, they will read as unrelated.
  - Headings sit closer to what they label than to what came before.
  - Keep a minimum of ~6px between neighbours and keep tap targets apart.

- **Failure modes**: random spacing values, cramped edges (no wrapper padding), equal spacing everywhere (flat hierarchy, no grouping), and so much whitespace that groups fall apart.

- **Relevance to Sam**
  - Encode these values as **spacing tokens** (`space-1=4, 2=8, 3=12, 4=16, 6=24, 8=32`) shared by Tereka, Riselist and Trameter. Lint against values outside the scale.
  - Tereka's cups list maps directly: 24px screen padding, 32px between "This month" and "Savings goals" sections, 24px from header to cards, 16px card padding, 8px between chips. That gives a calm, scannable money screen on Android.

## Kole Jain — Every UI/UX Concept Explained in Under 10 Minutes (https://www.youtube.com/watch?v=EcbgbKtOELY)
**A fast tour of UI fundamentals: signifiers, hierarchy by contrast, whitespace and a 4pt grid, one typeface, purposeful colour, depth in light and dark mode, sized icons, complete component states, and feedback for every action.**

- **Signifiers & affordances**: a container around two of three items says they're related. A filled container on one says it's selected and you can toggle. Greyed text says inactive. Users understand all of this **without instructions** because the UI signals what it affords. Common signifiers include press states, active-nav highlights, hover states and tooltips.

- **Hierarchy = contrast** in size, position and colour. Example: a ride/trip card that reads like a spreadsheet row. Fix:
  - Image on top (colour, scannable).
  - The most important item large, bold and first (as Uber does) so it doesn't blend with the time and date, which go smaller below.
  - **Price top-right and coloured** (blue), because being different draws the eye.
  - Origin to destination shown with **icons and a connecting line** instead of "from/to" words.
  - Not an exact science, and several layouts can be right. The constants are: important near the top, bigger or more colourful means more important, and use imagery where possible.

- **Grids & whitespace**
  - Grids are guidelines, not law. Custom landing pages often ignore columns. Grids help most on **structured, repeating content** (galleries, blogs) and for responsive behaviour: **12 columns desktop, 8 tablet, 4 mobile**.
  - Whitespace matters more than strict grids. Hero example: **32px between every item**, with tighter spacing to group items that belong together (announcement plus headline, headline plus subtext). Grouping is a form of hierarchy too.
  - The **4-point grid** isn't magic. It works because values **halve cleanly**, which keeps things consistent.

- **Typography**
  - "Design is mostly text". You rarely need **more than one typeface**. Pick a good sans and stop agonising.
  - Make large headings look professional by tightening **letter-spacing by about -2% to -3%** and setting **line-height to 110-120%**.
  - Size count: marketing pages use **no more than ~6 font sizes** (wide range). **Dashboards rarely go above 24px** because density is higher and the range shrinks.

- **Colour**
  - Start from **one primary (brand) colour**. Lighten it for backgrounds and darken it for text. That's already half a **colour ramp**, which is how big companies build chips, states and charts.
  - Let colour "find you" through purpose: announcement bar, input focus, a green "new" chip. **Semantic colours**: blue for trust, red for danger or urgency, yellow for warning, green for success. Use colour for meaning, not decoration.

- **Dark mode & depth**
  - Dark mode: light borders are too contrasty, so lower them. Shadows don't read, so show **elevation with lighter surfaces** (cards lighter than the background). Desaturate and darken bright chips, and invert chip text for hierarchy. Deep purples, reds and greens work as dark bases too, not only navy and grey.
  - Light mode shadows: most are too strong. **Lower the opacity and increase the blur**. Cards need subtle shadows, and floating layers (popovers) need stronger ones. Inner plus outer shadows give tactile raised buttons. If the shadow is the first thing you notice, it's wrong.

- **Icons & buttons**
  - Icons are usually too big. **Size icons to the text line-height** (e.g. 24px line-height gives a 24px icon) and tighten the text.
  - Sidebar links are **ghost buttons** (no background until hover). Ghost buttons pair well as the secondary CTA next to a filled primary.
  - Button padding rule of thumb: **horizontal padding about 2x the vertical padding**.

- **Feedback & states**: every user action needs a response.
  - Buttons need at least **4 states: default, hover, active/pressed, disabled**, plus **loading** (spinner) when needed.
  - Inputs need **focus**, **error** (red border plus message) and sometimes **warning** states for optional issues.
  - System feedback: spinners while fetching, success messages on completion, motion on scroll or swipe.
  - **Micro-interactions** confirm outcomes, not just presses. A copy button that only changes on hover and press leaves the user unsure anything was copied. A small "Copied" chip that slides up confirms it.

- **Overlays on images**: a full-screen dark overlay kills the photo. Use a **linear gradient** from transparent to a readable background behind the text. Optionally add a **progressive blur** over the gradient for a modern look.

- **Failure modes**: data-dump cards with no hierarchy, decorative colour that hides semantic meaning, harsh shadows, oversized icons, buttons with no pressed or loading state (users double-submit), copy actions with no confirmation, unreadable text over images.

- **Relevance to Sam**
  - **Trameter search results and booking cards**: photo on top, destination large, price top-right in the accent colour, route shown with icons and a line. Give the booking "Pay" button a loading state and disable double-submit. Use gradient overlays on destination hero photos.
  - **Tereka**: amounts are the hero, so make them large and high-contrast. Use green, yellow and red semantically for on-track, near-limit and overspent, and never decoratively. Dark mode needs elevation by lighter surfaces. Treat 24px as the max size for dense dashboards, except the hero balance.
  - **Drive Button**: hover, pressed, loading and success states, plus a micro-interaction confirming that the booking panel opened.

## Jakob Nielsen (NN/g) — Usability Testing w. 5 Users: Information Foraging, video 3 of 3 (https://www.youtube.com/watch?v=bo1j0kDY-Yo)
**Test with about 5 users, fix what you found, then test the new version. Like a fox leaving a depleted patch, move on to richer ground instead of hunting every last problem in one design.**

- **Mental model (information foraging)**: people look for information the way predators hunt. A fox chooses the patch with more rabbits (4 vs 2). Once it has eaten 3 and only 1 is left, the richer patch (2) is the better bet, and field biologists observe exactly this. Usability testing is foraging for design flaws, and the yield per extra user in the same version falls quickly.
- **Mechanism / why iterate rather than test big**
  - After ~5 users per round, the returns diminish. Stop and redesign.
  - Version 2 is a **richer patch** for three reasons:
    1. Removing the showstoppers lets users **get deeper** into the UI, which exposes new, more interesting problems that were hidden behind the blockers.
    2. **Fixes may not work**, and v2 testing verifies them.
    3. **Fixes can create new problems** elsewhere, and v2 testing catches them.
  - Problems you missed in v1 and didn't fix **carry over into v2** and can still be found. Unlike rabbits, usability bugs follow you to the next patch, so stopping early loses almost nothing.
- **Decisions & trade-offs**: one 15-user study finds more problems in one design but leaves no budget to confirm fixes. Three rounds of 5 users (test, fix, retest) find more total problems and validate the fixes. (note: the 5-user guideline is for qualitative, formative testing of one user group. Quantitative benchmarks, A/B tests and multiple distinct personas need more participants.)
- **Rules of thumb**
  - Small (~5), frequent, iterative tests. Budget for several rounds, not one big one.
  - After each round, fix the severe issues first, then retest.
  - Always retest fixes. Don't assume a change worked.
- **Failure modes**: trying to find every issue in v1 ("hunting to extinction"), shipping fixes without retesting, treating one test as final.
- **Relevance to Sam**: for Tereka, run hallway tests with 5 Lagos users on real mid-range Android phones (budget-setting, first cup, adding an expense). Fix, then test 5 more on v2. Do the same for the Trameter booking flow and the Drive Button on a real blog. This is cheap, fast and suits a small team.

## Don Norman (NN/g interview) — The Term "UX" (https://www.youtube.com/watch?v=9BdtGjoIN4E)
**"User experience" means the whole experience of a product or service, from discovery to purchase to unboxing to telling a friend. It is not just the screens of an app or website.**

- **Origin**: Norman coined the term at Apple and set up the "User Experience Architect's Office". He saw that the computer experience was weak across the whole journey, not only in the software:
  - first discovering it, seeing it in the store, buying it;
  - a box too big to fit in the car;
  - opening it at home and feeling scared to set it up;
  - even moments far from the product, like **describing it to someone else**.
  - Apple was already good, and the goal was to make it better.
- **His complaint**: the term is now badly misused. People call themselves UX designers because they design websites or apps, and they think the experience is just that device. UX is **the whole system**: the service, the product, and how people experience it in their lives.
- **Mental model**: design the end-to-end journey across every touchpoint, digital and physical, before and after use. (This matches Spool's journey map in this group.)
- **Rules of thumb**
  - Map the full journey: awareness, evaluation, purchase, onboarding, use, support, and recommendation. Find the scary "unboxing" moments.
  - Remember that word of mouth is part of the experience. Design what users can easily say about you.
- **Failure mode**: polishing the UI while the support, delivery, onboarding or payment experience stays broken.
- **Relevance to Sam**
  - For Trameter, the experience includes the confirmation email, the voucher on arrival, the supplier at the meeting point and refunds, not just the booking screens.
  - For Tereka, it includes how a user first hears about it, a frightening first signup ("will they take my money?"), trust signals, and what they tell friends.
  - For Riselist, it includes creator payouts and brand reporting.

