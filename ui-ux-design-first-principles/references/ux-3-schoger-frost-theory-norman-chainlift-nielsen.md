# ux-3 — cross-cutting principles

1. **Polish is a sum of small, learnable tactics, not talent.** Refactor section by section, and expect many small fixes (alignment, colour, weight) to unlock one big layout win, such as removing borders and reclaiming space. *(Schoger, Little Details; Refactoring UI)*
2. **Build hierarchy with size, weight, colour, space and position together, never size alone.** Emphasise values over labels. Labels and headings that act as labels go small, bold, uppercase and soft. *(Schoger ×3)*
3. **Constrain every choice with scales and tokens:** a type scale (12–14–16–18–20–24–30–36…), a spacing scale, ~3 text greys, 9–10 shades per hue, one radius, one icon set, a 4–5 step shadow scale. Constraint prevents drift (e.g. dozens of near-identical colours in Facebook's CSS). *(Schoger; Chainlift)*
4. **Spacing encodes relationships:** the stronger the relation, the smaller the gap (within group < between groups < between sections). Assign values per relational pair from a scale, and correct optically for text bounding boxes. Start with too much white space and remove it. *(Chainlift; Schoger, Refactoring UI)*
5. **Never put grey text on colour.** Hand-pick a lighter, less saturated version of the background hue, or rotate the hue toward a brighter neighbour (blue→cyan). On bright fills (yellow), use dark same-hue text. Tint all greys warm or cool to match the brand. *(Schoger ×3)*
6. **Depth comes from overlap, shadow and lightness (lighter = closer).** Use two-part shadows (tight ambient + soft directional), offset downward and kept subtle. Dark mode is not inversion: surfaces keep "raised = lighter" and only foreground text and icons invert. *(Schoger, Refactoring UI; Think Like a Visual Designer)*
7. **Action hierarchy beats semantic colour:** one solid primary, a secondary outline or soft tint, a tertiary text link. Use a red primary only in a destructive confirmation step. Badges and repeated row buttons get soft tinted fills. *(Schoger, Little Details; Refactoring UI)*
8. **Prefer space, background tints and alignment over borders.** Align text to invisible guides, merge stats with actions, and drop labels when data is self-describing (a price, a URL). *(Schoger ×3)*
9. **Data display:** right-align numbers and money, use tabular figures (`tnum`), zebra rows instead of grid lines, and merge secondary columns into lighter sub-text. Use fixed-ratio, cover-cropped card images. *(Schoger, Refactoring UI)*
10. **Content first, real content always.** Let content drive layout, sketch several layouts cheaply before committing, and test patterns with real and extreme content. Lorem ipsum hides relationship and spacing errors. *(Schoger, Visual Designer; Frost; Chainlift)*
11. **Design systems, not pages:** atoms → molecules → organisms → templates → pages, designed concurrently. Pages stress-test patterns, and a fix belongs at the atomic level. Build "tiny Bootstraps" tailored to your product, with a shared vocabulary and lineage (where each pattern is used). *(Frost)*
12. **Start with an interface inventory** (screenshot every button and input variant) to expose inconsistency, build shared names and win buy-in. Design and code in parallel, with low-fi first ("ideas are meant to be ugly"). *(Frost)*
13. **Emotion is functional:** pleasant things work better. Positive affect gives breadth-first, creative coping, while anxiety narrows thinking into brittle depth-first focus. Design at three levels: visceral (looks), behavioural (feels in control) and reflective (meaning/identity). *(Norman, TED)*
14. **Make state visible through form:** visibility of system status is Nielsen heuristic #1 and holds across devices and voice. Norman's tilting teapot signals "finished" by posture. *(Nielsen, Heuristic Evaluation; Norman)*
15. **Minimalism is a means, not an aesthetic.** Removing controls overloads the remaining ones with hidden gestures. "Good design communicates what is necessary", minimal UIs demand more polish, and form and function are one. *(Design Theory on Rams)*
16. **Use progressive disclosure for composers and filters:** show a compact input, reveal options on focus, but keep the one highest-value shortcut visible. *(Schoger, Little Details)*
17. **Test qualitatively in small, frequent rounds:** ~5 users per round, and split a budget of 20 into 4 iterations × 5. Go as low as 2 users when your team changes designs cheaply, and higher when change is slow or insight skill is low. Large n is only for metrics, card sorts and eyetracking. *(Nielsen, 5 Users videos)*
18. **Heuristic evaluation is the cheap first pass:** check every flow against the 10 heuristics with several independent evaluators. If you deliberately break one, user-test heavily. *(Nielsen)*
19. **Inputs and forms:** size widths to expected content, 40–48px tall, subtly tinted (not disabled-looking). Keep text labels when adding icons, replace browser-default controls with on-brand ones, and put the submit button at the end of the reading path. *(Schoger, Refactoring UI)*
20. **Keep icons subordinate to text:** keep them small (≤ ~40px for icon-font icons) and lighter in colour than adjacent text, because their heavier strokes read darker. *(Schoger ×3)*

---

## Steve Schoger — The Little Details of UI Design (Laracon Online) (https://www.youtube.com/watch?v=EjEYTRD-W-M)
**Polish is not one leap; it is dozens of small, learnable decisions about colour, type, space, depth and hierarchy, and many small fixes add up to one big layout win.**

Format: a live "refactor" of a cluttered Bootstrap-style social app ("SneakedIn": top bar, left nav, activity panel, feed, right sidebar), section by section.

- **Mental models / first principles**
  - Developers can recognise good design but lack the steps to get there, so they lean on component frameworks (Bootstrap). Those are fine for prototypes but cap polish. Polished UI reads as more trustworthy and gives users more confidence. That is an emotional/business payoff, not just decoration.
  - Hierarchy comes from **size, weight and colour together**, not just size. Labels support values; they should not compete with them.
  - **Constrain choices**: type scale, spacing scale, 3 text greys, one icon set, one corner radius. Systems beat eyeballing every value.
  - **Compound effect**: once size/weight/colour/alignment carry the hierarchy, borders, dividers and section titles become unnecessary. Removing them reclaims space, so the panel gets *more* breathing room yet *less* height.
- **Mechanisms (concrete)**
  - **HSL over hex/RGB**: hue 0–360°, saturation and lightness in %. Pure hue = S100 L50. Note that design tools (Sketch, Adobe, Chrome devtools) show HSB pickers, where "brightness" ≠ lightness (only one white point in the top-left corner).
  - **Tinting a grey with brand colour**: keep the grey's lightness, swap in the brand hue, add a little saturation (~22% in his example). You get a hint of teal in a dark header without using the full brand colour, which you save for primary actions.
  - **Inputs in a coloured header**: darken the input toward the background (10–20% opacity drop or hand-picked). That "glues" it to the bar and frees **white for the focus state**. Same for header icons, so white can be the hover state.
  - **Corner radius**: be consistent everywhere. 4–6px unless going fully rounded. Echo the logo's shape where you can.
  - **Type scale** (classic print scale, tweaked): 12, 14, 16, 18, 20 (not 21), 24, 30 (added), 36, then multiples of 12. Treat it as a starting point and trust your eyes.
  - **Spacing scale**: derive from the type scale (about half as many values). Use the same padding (20px) on every panel.
  - **Text colour**: three greys are enough (primary dark, secondary, tertiary for metadata). On a coloured background, grey text looks muddy. Instead use white at reduced opacity (20–30% less) or hand-pick a colour **closer to the background hue** (more saturated), which reads as "glow" rather than mud.
  - If accessible text still feels weak, **increase weight before size**. A very subtle text shadow can add pop on coloured blocks.
  - **Shadows**: offset them vertically (a light source from above), and keep them soft (he brought opacity down to ~8%). Over-heavy shadows are the classic beginner mistake.
  - **Line height**: 16px body at 1.5. Tighten it as font size grows.
  - **Icons beside text** look darker because their strokes are heavier, so make them a lighter colour than the adjacent text (GitHub, Shopify, Google do this).
  - **All-caps labels**: smaller, lighter, plus letter-spacing, because uppercase lacks varied letter shapes.
  - **Off-white page background** (~2% darkness) makes white panels pop and brings out subtle shadows.
  - **Tint all greys** (text, borders, backgrounds) with a hue. Use more saturation as greys get darker (a curve, not a constant). For cool brand colours (blue/purple/green) tint toward blue; for warm (red/orange/yellow) tint toward yellow-brown. Results aren't guaranteed, so experiment.
- **Decisions & trade-offs**
  - **Brand colour on the header vs elsewhere**: full brand colour on the top bar stood out too much and used up the colour he wanted for a key section (gamification stats). Spend bold colour where attention matters most.
  - **Button hierarchy over semantic colours**: Bootstrap's success/danger/info colours wreck hierarchy (a red "deactivate" outshouts the primary). Use solid brand colour for the primary, outline/white for secondary, and a text link for tertiary. Aim for one primary per page. A red primary is fine only in a dedicated destructive confirmation step (modal).
  - **Links**: in link-heavy UIs use dark, bold text rather than blue underlined links (YouTube, Medium, Airbnb). Still reads as clickable, and it's more legible.
  - **Semantic h1 vs visual size**: an h1 can be visually small. Don't let semantics dictate a huge headline that steals focus.
  - **Borders vs spacing**: dividing content with extra space is cleaner than borders. For single-line nav links, tighten space instead.
  - **Panels**: use cards to make content pop. Remove the card from secondary areas (the nav) so they recede.
  - **Font choice**: sans-serif for UI. From Google Fonts, filter to popular families with ~8 weights. Paid services (Typekit, Hoefler, ~$10/mo) give better choices. Fonts aren't swappable 1:1, since size and weight metrics differ, so re-tune after switching. (He chose Proxima Nova.)
- **Rules of thumb / checklist**
  - Emphasise the **value**, not the label (Coinbase, Spotify, MessageBird pricing). Rewrite label/value pairs as human sentences ("Your profile is 40% complete").
  - Put related info near its subject (profile completion under the username, to nudge clicks).
  - **Align text** to an invisible guide (indent the post body to line up with the username, not the avatar edge). It instantly looks "10x better."
  - Merge **stats + actions** into one row of icon+count (Twitter, YouTube, SoundCloud). It saves vertical space and removes a heavy footer.
  - **Progressive disclosure** for composers: show a compact input and reveal options and submit on focus. Keep one high-value shortcut (image icon) visible, like Twitter.
  - Input on a white card: give it a tinted background and no border; on focus, use white with a darker border. Let placeholder text replace a redundant section title.
  - A cramped "Add" button becomes an icon + tooltip. A big "View all" button becomes a text link in the panel's top-right corner.
  - A dropdown avatar needs a caret (sets expectations) and space around it. Space alone draws attention.
  - Group long vertical nav into logical sections with small, light, uppercase, letter-spaced headings (Stripe docs, Spotify). Show the active state with a brand-coloured icon plus bolder, darker text.
  - Use one consistent icon set (outline *or* filled). Never mix sets from places like the Noun Project. He recommends Heroicons, Zondicons, Material.
  - Inspiration: Dribbble's colour search shows palettes in real UI context.
- **Failure modes**: too many greys ("50 shades"), oversized h1s, heavy shadows, blue links everywhere, borders everywhere, mixed icon styles, semantic button colours, grey text on colour, decorative Google fonts in UI.
- **For Sam**: Tereka dashboards should show big money values with small, light labels and three text greys. Use one bold brand colour reserved for the primary CTA, and a destructive action ("delete plan") only as a red confirm step. Trameter result cards: icon+count rows, aligned text, space instead of borders. The Drive Button widget sits inside third-party blogs, so tint its greys to the brand and keep shadows soft (~8%) so it looks native but trustworthy. Use progressive disclosure for the search box (expand filters on focus).

## Brad Frost — Atomic Design (An Event Apart Austin 2015) (https://www.youtube.com/watch?v=W-h1FtNYim4)
**Stop designing pages; design a custom system of components (atoms → molecules → organisms → templates → pages), and change your team workflow so design and code evolve together.**

- **Mental models / first principles**
  - The "page" metaphor comes from print. With endless viewports and input methods, a page is just one instance of a system. Making separate comps per device (iPhone, iPad, MacBook) doesn't scale and wastes designer time.
  - Off-the-shelf frameworks (Bootstrap, Foundation) give you a system but impose sameness ("everyone in jumpsuits"). They ship unused code (performance cost), may not cover your needs anyway, and force their vocabulary on you ("Jumbotron"). Dave Rupert's shorthand is **"tiny Bootstraps for every client"**: a bespoke system tailored to your product.
  - Benefits of a pattern library: consistency, easier testing (a11y, perf, usability), a **shared vocabulary** across disciplines ("the utility bar" means one thing), a reference, and a foundation that can evolve.
  - Typical libraries fail because they're treated as a side project (die under deadline), show patterns without context, are hidden from non-designers, get made only after launch, and are "loose sprays of modules." Atomic design is a deliberate way to build them.
- **Mechanisms: the five stages** (concurrent, a mental model, not a waterfall)
  1. **Atoms**: indivisible elements, useless alone: label, input, button. Also colour palette, font stacks, animation defaults, icons, avatars, spinners.
  2. **Molecules**: simple functional groups. Label + input + button = search form. Now the label defines the input and the button submits.
  3. **Organisms**: complex sections made of molecules/atoms acting as a unit: header (logo + nav + search), footer, product grid, Instagram's photo card (avatar, username, photo, actions, likes, comments). That is the core of the product.
  4. **Templates**: organisms placed in a layout, showing the **content skeleton**: hero image widths, headline character lengths. This tells content editors and CMS teams the constraints.
  5. **Pages**: templates filled with real, representative content. This is what clients approve, but crucially it **stress-tests the patterns**. If real content breaks things, fix it at the atom/molecule level. Pages also show template *variations* (different hero, an "account hacked" alert banner).
  - Design whole and parts at the same time. Don't make buttons in isolation and hope they cohere.
  - **Pattern Lab** (his open-source tool) implements this with Mustache includes (`{{> atoms-thumb}}`), Russian-doll nesting. Change a pattern once and every instance updates. Default JSON data gets overridden per page (separating structure from content). **Pseudo-patterns** let flags like `userIsAdmin: true` toggle extra controls without duplicate comps. **"ish."** viewport resizer (random small-ish/medium-ish widths, "disco mode") shows that device-width breakpoints (320/480/768/1024) are meaningless; design for every width. **Annotations** live beside the code. **Lineage** shows which patterns a pattern contains and where it's used, so you know what to retest after a change.
- **Workflow (the hard part is people)**
  - Kill the waterfall: a 200-page IA PDF, then visual comps v1…v17 "finalfinal.psd", then thrown over the wall to devs. Sell **access to content across devices**, not paintings (Dan Mall).
  - **Interface inventory**: screenshot every unique button, form field, icon, image type and table across the product into one shared deck, done by everyone who touches the product. It exposes inconsistency (his bank had dozens of button styles; Etsy's were deliberate), scopes refactoring, starts the shared vocabulary ("main button" vs "primary button" vs the class name), and wins exec buy-in (put the button page on the CEO's desk). Stylify Me can auto-extract colours and fonts from a URL as a starting point.
  - **Low-fi first**: "ideas are meant to be ugly." Use pattern-level sketches (a "featured area", "list of stories", "grid") and content-priority wireframes (what content, in what order) rather than high-fidelity wireframes.
  - **Style tiles / element collages** instead of full comps: explore colour, type pairings (numbered options) and texture, then style one high-profile organism (the header) to check "does this feel on-brand?". These are direction checks, not approvals.
  - **Dev as prep chef**: start coding on day one with known needs (newsletter signup, search, comments, contact form, pull quotes, **ad slots**). Don't pretend ads won't exist.
  - Build in the browser alongside design. Make small change requests ("grey line around article") in code, not new comps. On TechCrunch ~90% of the Photoshop work was never shown to the client; it was a design↔dev thinking tool. Partially done components are fine *if* the client follows along.
  - Collaboration and communication matter more than what you call the process (agile or not) or which deliverables you produce.
- **Rules of thumb**
  - Use your own team's names for levels if "atoms/molecules" doesn't land. The vocabulary is what matters.
  - Always test patterns with real content and extreme content (long names, missing images).
  - Show context: every pattern should say where it's used.
  - Plan patterns for likely future needs (e.g. video) before they're urgent.
- **Gotchas**: pattern libraries as a separate project die; designing for named device widths; lorem ipsum hiding content problems; frameworks dictating naming. (Note: 2015 tooling such as Photoshop comps and Pattern Lab/Mustache has largely been replaced by Figma components, Storybook and React/Vue component libraries and design tokens, but the methodology holds.)
- **For Sam**: build one shared component system across Trameter (search bar, result card, price atom, date-picker molecule, booking-step organism), the Drive Button widget and Tereka. Run an interface inventory of the current Trameter booking flow first. Use Storybook-style "pages" with real Nigerian content (long names, ₦ amounts with many digits, slow images) to stress-test Tereka cards. Use pseudo-pattern flags for logged-in/admin/creator states in Riselist.

## Steve Schoger — Refactoring UI (CSS Day 2019) (https://www.youtube.com/watch?v=7Z9rrryIOC4)
**"Tactics, not talent": a fictional flight-booking site (hero search form, results table, deal cards, newsletter, footer) refactored with repeatable techniques for contrast, space, depth, tables and colour.**

Very relevant to Trameter: the example *is* a travel booking UI.

- **Mental models / first principles**
  - Most UI ugliness comes from a handful of repeated mistakes (cramped space, grey-on-colour, browser defaults, borders everywhere, heavy icons, unlabelled hierarchy). Each has a mechanical fix.
  - **Constrained palette**: 9–10 shades per hue, picked once. CSS Stats on Facebook showed dozens of near-identical greys, reds and blues. Constraint prevents drift. (He uses the Tailwind default palette after stealing a hue pair from Dribbble, Land-book or SiteInspire.)
  - **Depth model**: lighter = closer, bigger shadow = closer. Elevation is a deliberate z-axis scale.
- **Mechanisms**
  - **Text over photos**: photos have uncontrolled light/dark areas. Fixes: pick an image with negative space; add a semi-transparent dark (or white) overlay; lower contrast/brightness; or **colourise**. In Figma: desaturate to 0, add a solid brand-colour fill with **Multiply** blend, then tune opacity. Duotone (Shapefactory) maps two colours to highlights/lowlights (Spotify look). CSS blend modes work too (note: browser support has improved a lot since 2019).
  - **Softer text on colour**: grey looks off, opacity looks washed out. Hand-pick a colour from the background: in HSB move toward top-left (lighter, less saturated). Better still, **rotate the hue toward a perceptually brighter neighbour** (blue → cyan) to lighten while keeping intensity. Perceived brightness (luminance) differs per hue at equal HSL lightness: yellow is brightest, blue darkest, and it's non-linear. The same trick makes richer gradients.
  - **White space method**: start with *too much* space and remove it, rather than adding until it stops looking bad. Adding stops too early. Lack of white space is the #1 developer mistake.
  - **Inputs**: size width to expected content length (it signals how long the answer should be). Height 40–48px total. A subtle off-white fill distinguishes inputs on white, but not so grey they look disabled. Add supporting icons but **keep the text labels** (icons aren't obvious, and removing labels hurts accessibility). Soften solid icons' colour to balance their heavier area. Replace browser-default radios/checkboxes/select arrows with custom, on-brand ones; it's an easy polish win.
  - Put the submit button at the end of the reading path (aligned bottom-right, below the last field) so eyes don't zig-zag. Match button height to inputs, and add a search icon.
  - **Bright-colour buttons (yellow/green)**: white text can't reach contrast, so invert. Use dark text of the same hue (dark yellow/orange), not black.
  - **Borderless grouping**: a grey box behind checkboxes groups them without a border.
  - **Three ways to add depth**: (1) overlap, e.g. the search card straddling hero and body with a negative margin; (2) shadows; (3) colour, with the raised element lighter than the background (off-white page).
  - **Shadow system**: about 5 elevations: small (buttons, inputs) → dropdowns/small panels → large panels → modals (largest). **Two-part shadows**: ambient (tight, dark, small offset, small blur) + direct light (larger, softer, bigger y-offset and blur). At higher elevation make the direct shadow subtler and use negative spread.
  - **Tables**: left-align text; **right-align numbers and money** (and sometimes dates) so decimals line up. Use `font-feature-settings: "tnum"` for tabular figures. Prefer zebra striping to grid borders. Column headings act as labels, so make them small, bold, uppercase, soft colour. "Think outside the database": merge secondary columns into a primary cell with smaller/lighter text, add images (airline logos). For a column of repeated "Book now" buttons, a heavy colour column draws the eye, so use soft tinted-background buttons (light fill, dark same-hue text). Text links: brand colour plus a trailing chevron instead of an underline.
  - **Cards with mixed image ratios**: fixed-ratio container, `background-size: cover` (today `object-fit: cover`). Cards don't need explicit buttons (Airbnb, YouTube); the whole card is clickable.
  - **Drop labels when data is self-describing**: "$1,295" is obviously a price, "vacationspots.com" a website. That frees you to emphasise what matters (price > source).
  - **Badges/pills** for status ("Only 5 left", green deal tags): light tinted background plus dark text of the same hue. That's more accessible than white on red.
  - **Section separation on long pages**: change background colour per section (brand colour for newsletter, darker footer). Optional SVG patterns (Hero Patterns). Split tall sections into columns to use horizontal space.
  - **Big footers** are catch-all nav. Give groups small uppercase labels. Borders are OK where they *connect* things (a top border tying the legal row together, a faint 1px white low-opacity line under the nav).
  - **Navbars needn't be bars**: links directly on the hero breathe better.
  - **Tinted greys**: blue for cool, yellow/brown for warm (Basecamp uses a blue primary with warm greys). Increase saturation at the light and dark ends to keep the temperature consistent, or extremes look washed out.
  - **Fonts**: system font stack is great for app UI; use custom fonts for marketing. Discover them via devtools on inspiring sites, then go to the foundry (Hoefler, Commercial Type, Hanken). He swapped San Francisco for a Hanken face.
- **Decisions & trade-offs**
  - Red brand + red alerts: keep red for severity. Use mostly white/grey with the brand colour only on actions; tone down where needed.
  - Placeholder vs value: placeholder lighter (still accessible), typed value in the normal dark text colour.
  - Designers should learn CSS basics to know what's possible and to talk to devs.
- **Checklist**: check every text colour with a contrast tool (he uses the Contrast menu-bar app). One primary per area. Use a consistent elevation scale. Right-align numbers plus tnum. Pick input widths by expected length. Don't remove labels for icons.
- **For Sam**: Trameter's search hero should use a colourised/overlaid destination photo and a floating search card overlapping the hero (overlap + large shadow + lighter surface). Results: right-aligned tabular prices, merged secondary info (stops, duration) in lighter small text, soft "Book" buttons, scarcity pills ("2 rooms left") as tinted badges. Tereka: right-aligned tnum ₦ amounts in budget tables, zebra rows, small uppercase column labels. The Riselist site: alternate section backgrounds, a big structured footer.

## Steve Schoger — How to Think Like a Visual Designer (StreamACon 2019) (https://www.youtube.com/watch?v=hlI6xGfBjkQ)
**Start from the content, explore several layouts before committing, express personality through a few levers (illustration, font, colour, radius), and build hierarchy from size, colour, weight, space and position, not size alone.**

Case study: redesigning the marketing site for Tuple (a remote pair-programming app), starting from a client Google Doc and a "dev-designed" Bootstrap version.

- **Mental models / first principles**
  - **Content first**: content is design. Let the content (hero + CTA, demo video, key features, Twitter testimonials) decide the layout and elements, not the reverse. Doing so makes storytelling easier.
  - **Explore more than one layout**: developers tend to centre everything (headline, features, testimonials). Instead, sketch alternatives (left-aligned, side-by-side text+visual, flipped, stacked) on paper first. Cheap exploration, no over-investing. Land-book has examples of every arrangement.
  - **Personality levers**: illustration/imagery, font (serif = formal/conservative, rounded = playful, neutral sans = clean), colour (pick *one* brand colour for all CTAs; Tailwind's palette as a constrained base), corner radius (none = serious, small = neutral, full = playful; he chose "heavily rounded"). Add small, non-offensive hints of personality, e.g. colour half of a headline that breaks naturally to stress key words.
  - **Hierarchy isn't only top-to-bottom**: you can associate elements left-to-right. Balance with size + space + colour. If you shrink something, raise it back with bold colour.
- **Mechanisms**
  - **Break the grid**: let the hero illustration overflow and overlap text or the page container. Devs over-rely on the grid; small overlaps feel designed. No illustrator? Hire one via Dribbble (a few hundred dollars) or use unDraw (MIT-licensed, recolourable).
  - **Fonts**: find via devtools on inspiring sites, then go to the foundry's catalogue. Fonts aren't interchangeable (a "bold" in one may need to be semibold in another). Re-tune size and weight on swap.
  - **Headline/subhead contrast**: use colour too (Tailwind gray-900 headline, gray-700 subhead) and weight for emphasis.
  - **Element-level space**: devs now give layouts room but still cram buttons and inputs. Make the hero input tall. It looks aggressive alone but right in context.
  - **Flat depth**: lighter = closer, darker = further. An inset input on white gets an off-white fill (gray-100) and a gray-300 border. There is a fine line between clickable and disabled.
  - **Demo video**: a full-width inline video dominates but is only supporting content. Shrink it to a click target that opens a modal. Use a hand-picked screenshot (finding a frame where the face looks good takes time), the same corner radius as buttons (consistency = a clickability cue), a stylised play icon in the corner (not over the face), a shadow, and set it on a bold brand-colour band with the text beside it. Overlap the image out of the band with negative margins. Shrink the title; proximity already tells you it's the title.
  - **Feature grids**: don't blow up app icon packs (Font Awesome) 3–4× their intended size, since they lack detail; ~40px max. Left-align any text longer than 2–3 lines (centre only headlines and short blurbs). Use lighter supporting text. Consider duotone icon sets drawn for marketing.
  - **Group features by theme** (performance/tech vs workflow/experience). Push the client to add section intros, then vary layouts per section: stacked features beside a visual (photo, illustration, product screenshot), or **testimonials as filler content**.
  - **Testimonial styling**: strip platform (Twitter) styling, use your font and size, italicise for a conversational tone, make oversized coloured quotation marks a visual element tucked behind the text, add a real photo (more authority), name, title and org logo, plus a small Twitter icon linking to the source for legitimacy. Use a shadow instead of a border.
  - **Testimonial grid**: use an even number (multiples are easier to lay out). Equalise heights (flex column + flex-grow) rather than ragged cards. Replace boxed cards with one quadrant border.
  - **Alternate section backgrounds** (white → brand indigo → off-white → white → indigo) to pace scrolling. End on a dark footer for "a sense of completion".
- **Dark UI rule (important)**: dark mode is *not* a simple inversion.
  - **Background/surface elements keep the same depth logic**: the elevated element must still be the *lightest* surface and the deepest the darkest. So borders that were lighter-than-surface in the light theme become *darker* in the dark theme.
  - **Foreground elements (text, icons) do invert**: text becomes lightest, and secondary icons sit just slightly lighter than the background.
  - User-uploaded avatars clash unpredictably with coloured backgrounds, so add a thin white ring to separate them.
- **Failure modes**: centring everything; size as the only hierarchy tool; huge inline videos; blown-up icon-font icons; raw embedded tweets; ragged card heights; naïvely inverted dark mode; grey text on colour (sample the background and move it lighter/less saturated instead).
- **For Sam**: write real content for the Riselist and Tereka landing pages *before* layout. Use one brand colour for every CTA. Use creator testimonials restyled with photos and logos. Alternate section bands and end on a dark footer. For Tereka's dark mode, keep "raised = lighter" for cards rather than inverting. Trameter destination imagery can overlap the search container for depth. Present product demos as a click-to-modal thumbnail, not an autoplay full-width embed (also better for Nigerian mobile data costs).

## Design Theory — Minimalism is Getting Absurd: Updating Dieter Rams' 10 Principles (https://www.youtube.com/watch?v=p5InhRf2JrU)
**Rams' 10 principles are a starting point, not scripture. Applied as a surface aesthetic ("strip everything"), minimalism produces products that look simple but are hard to use. Rams' real edge was systems thinking about how design shapes life.**

An industrial-design channel critiquing the principles one by one. It's an opinion piece, so treat it as provocation, not doctrine. A sponsor segment (Shapr3D) was skipped.

- **Mental models / first principles**
  - Rams wrote the principles for *students* at a mid-century German appliance maker (Braun) and intended them to be updated. Principles should be simple, understandable *and concrete*. Rams' are the first two but too broad to be concrete.
  - **Form and function are one**: appearance guides interaction, and emotional response is part of usability. Even the most logical design falls flat without emotional resonance. (This links to Don Norman's emotional design in this same group.)
- **Principle-by-principle critique**
  - **"Honest"**: design inherently directs attention toward positives and away from flaws (like sunglasses flattering a face). Material imitation can be good: acetate imitating tortoiseshell saves an endangered turtle. Splitting a hard drive's surfaces makes it look thinner. A Braun calculator sells for ~$50 against a ~$4 Staples one. It isn't 10× better functionally; you pay for the feeling of precision and order. Pitching ideas also relies on "paper lies like hell" renders. Takeaway: people want enchantment, not just honesty. (Note for UI: perceived-value polish is legitimate, but deceptive patterns that mislead users about cost or consequences are a different, unethical thing.)
  - **"As little design as possible"** is the most misread. Failure mode: strip controls, and the remaining ones get overloaded (two buttons doing 10 things via long-press and tap rituals), so the device needs a manual. Also uncomfortable chairs, laptops without ports, the "hockey-puck" mouse (aesthetics over usability). "Shoving everything under the bed." **Complexity can clarify; less is sometimes just less.** Minimalism's original aim was easing use by limiting options, but it became an aesthetic statement. Perfect minimal execution is expensive (every detail under a spotlight), which is why Apple feels premium. Ironically Amazon Basics may be closer to the Bauhaus goal of accessible, useful goods. Proposed rewrite: **"Good design communicates what is necessary."**
  - **"Environmentally friendly"**: "less but better" is *eco-efficiency* (less harm), a band-aid. *Eco-effectiveness* (Cradle to Cradle) means doing more good, e.g. compostable mycelium packaging. Rewrite: **"Good design is regenerative."**
  - **"Long-lasting"**: broadly agreed, but self-expression through fashion is ancient (150,000-year-old shell jewellery), so help people consume responsibly rather than deny the need.
  - **"Thorough down to the last detail"**: chance and happy accidents are part of creativity (a misplaced sketch line becomes the answer). Generative and AI tools have a life of their own. Design is like gardening: guide, don't control every leaf.
  - **"Unobtrusive"**: right for *tools* (an extension of the body), wrong for expressive products (PS5, high heels).
  - **"Understandable"**: his favourite, but learning curves can be a feature (puzzle watches, instruments) because mastery is pleasurable.
  - **"Useful"**: depends on whose need. The Juicy Salif is useless as a juicer but useful as a conversation piece. A Lamborghini is useless to a parent on the school run.
  - **"Innovative"**: not mandatory; many Braun designs are still good unchanged.
  - **"Aesthetic"**: fine but vague.
- **The real lesson**: Rams was a **systems thinker**. A shelf or toaster was part of a vision of how people live (egalitarian, humane). A viewer's synthesis: good design respects the whole system, including designers, engineers, factory workers, end users and the planet.
- **Rules of thumb for interface designers**
  - Don't remove controls to look clean if it forces hidden gestures or multi-function buttons. Count the interactions the user needs, not the visible elements.
  - Minimal UIs need *more* polish, not less, because every pixel shows.
  - Match expressiveness to product type: a tool should be unobtrusive; a lifestyle/brand product can be expressive.
  - A learning curve is OK only when mastery itself is the reward (games, pro tools), not in a utility flow like payments.
- **For Sam**: Tereka is a *tool* for an anxious task (money), so default to unobtrusive and understandable, but keep warmth and emotional resonance. Don't hide key actions behind gestures to look minimal. Riselist (creator marketing) can be more expressive and maximalist-leaning, especially for a Gen Z creator audience. For Trameter booking, "communicates what is necessary" is a better test than "as little as possible": price breakdowns, cancellation terms and visa info are necessary complexity.

## Don Norman — The three ways that good design makes you happy (TED 2003, posted 2009) (https://www.youtube.com/watch?v=RlQEoJaLQRA)
**Emotion is part of how products work: attractive, pleasant things actually work better because positive affect changes how people think. Design operates at three levels: visceral, behavioural and reflective.**

- **Mental models / first principles**
  - The usability pioneer's turn to beauty: critics said that following Norman would make everything usable but ugly. His answer is a theory in which usability, beauty and meaning all matter. Example: the Global chef's knife is beautiful to look at (visceral), balanced and razor sharp so it feels in control (behavioural), and has stories you tell about it (reflective). It hits all three.
  - **Affect changes cognition**:
    - *Fear/anxiety* produces **depth-first** processing: narrow focus, no distraction. A plank on the ground is easy to walk; the same plank 300 ft up paralyses you. Anxiety helps you meet deadlines but kills creative problem solving.
    - *Positive affect* (Alice Isen's experiment): students given a small box of candy before a "two strings" insight puzzle solved it, while the anxious "this is an IQ test" group mostly couldn't. Happiness releases dopamine in the prefrontal cortex, producing **breadth-first**, out-of-the-box thinking. That's why brainstorming bans criticism and plays games.
    - Design implication: **pleasant things work better**. Relaxed, happy users tolerate and work around minor problems ("I'll figure it out"); anxious users get tunnel vision and fail at things they could otherwise do. (This is the root of the "aesthetic-usability effect" in Laws of UX.)
- **Mechanisms: the three levels of processing**
  1. **Visceral**: fast, biological, subconscious reactions to appearance: liking bright colours (co-evolved with fruit), symmetry, smiling faces; disliking bitter tastes, loud noise, scolding voices, frowns. In design: typefaces, colour (red = hot/exciting), shape. Examples: the 1963 Jaguar (unreliable but loved, in MoMA); designer water bottles bought and kept for the bottle, not the water.
  2. **Behavioural**: skilled, automatic, mostly subconscious use. This is about **feeling in control**: usability, understanding, plus feel and heft (knife balance, sports car on a demanding curve, the sensual Kohler waterfall shower).
  3. **Reflective**: the conscious "little voice" that judges, interprets and builds self-image. Products for identity and status (Hummer owners love the attention; an expensive watch that impresses; a green car bought for one's values despite cost). It has no direct control of the senses or muscles but shapes meaning and memory.
  - **Levels can conflict, and design can use that**: a rollercoaster pits visceral fear against reflective "it's safe". But if the ride looked rusty, reflection couldn't win, so visual quality signals safety.
  - **Emotion is for acting**: cognition understands the world; emotion judges good/bad, safe/dangerous and prepares the body to act. Products can "communicate" like emotions do. The Ronnefeldt tilting teapot: lay it on its back to steep, tilt it to partially cover the leaves, stand it upright when done (tea held above the water line). The upright position also **signals the waiter** that you've finished. State is visible in the object's posture (good feedback/signifier design).
- **Delight in small details**: Google's results paginator stretched the logo ("Gooooogle") with one "o" per page, which is noticed subconsciously and quietly pleasant. Hiroshi Ishii's ping-pong table projected water and fish that scatter where the ball lands; it's not better ping-pong, just fun. A MINI Cooper review: "lots of faults; buy it anyway, it's so much fun". Jake Cress's chair with a claw that "lost its ball" shows that people readily accept a story.
- **Rules of thumb**
  - Audit any product at all three levels: Does it look good on first glance? Does it feel in control in use? Does using or owning it say something the user is proud of?
  - Reduce anxiety in high-stakes flows (anxious users become narrow and brittle). Add delight where stakes are low.
  - Small, playful touches can be subtle and still raise satisfaction.
  - Make an object's state visible from its form or position (the teapot as a signal).
- **Failure modes**: "usable but ugly" products lose at the visceral and reflective levels. Pure fun (the ping-pong fish) can undercut function. Choose where play belongs.
- **For Sam**: Tereka handles money, a fear-laden domain, so reduce anxiety (calm colours, reassuring copy, no scolding red for overspending; Norman notes we viscerally dislike scolding voices) so users think breadth-first and stay engaged. Reflective: make users feel like "someone who has their money organised". Trameter booking: anxiety peaks at payment, so trust signals and polish there matter most (the rusty-rollercoaster logic). Add Google-paginator-style micro-delight in low-stakes places (empty states, search loading).

## Chainlift — The Secret Science of Perfect Spacing (https://www.youtube.com/watch?v=9ElrcTtAxzA)
**Spacing encodes relationships: the stronger two elements are related, the closer they sit. Choose values from a preset scale per relational pair rather than eyeballing, and optically correct for text bounding boxes.**

Short video. The end is a plug for their LiftKit (Webflow) framework/agency, which I skipped beyond the method.

- **Mental models / first principles**
  - **Three "laws" of spacing** (as presented):
    1. Every element on screen relates to every other element, if only by sharing a viewport.
    2. Relationships vary in strength, and that variation *is* the information hierarchy.
    3. Stronger relationship → less space between elements. (This is the Gestalt law of proximity applied systematically.)
  - **Content changes the relationships**: in a lorem-ipsum weather card, heading+subheading look strongest. With real content, the heading ("Sunny, 72°") relates to the weather icon, while the subheading is just the city. So the icon moves left beside the heading and grows. **Always space with real content.**
- **Mechanisms**
  - **Optical correction for text padding**: mathematically equal top and left padding looks top-heavy because the text bounding box (line-height) includes empty space above the cap height/glyphs. Subtract that difference (bounding-box height minus rendered glyph height) from the top padding so the text appears to slide exactly into the corner. Perceived symmetry ≠ numeric symmetry. (CSS now has `text-box-trim` / `text-box-edge` to trim this leading; note: browser support was still rolling out in 2024–25.)
  - **Process for a document/page** (employee-handbook example):
    1. Colour-code the type levels to see the hierarchy.
    2. Walk the page in **relational pairs** (title→subtitle, subtitle→paragraph, paragraph→next section heading).
    3. For each pair, decide relative strength, e.g. the subtitle belongs more to the title than to the paragraph.
    4. Assign a preset from the spacing scale: strongest pair XS, next pair must be clearly larger (skip a step to M), and a new section L. Rule: space A (between sections) > B > C (within a group).
    5. **Apply the margin to the larger text element** of the pair (consistent ownership of space).
    6. Skip scale steps at the small end for clear contrast. At the large end the scale is exponential, so adjacent steps already differ enough.
  - Remaining fixes: padding inside tabs and table cells from the same scale.
  - "Eyeball, but with parameters": the scale gives creative freedom while preventing bad values.
- **Decisions & trade-offs**: use an existing scale/framework (fast, learn in a day), DIY your own (math is not hard, a few days of practice, harder to support), or hire help. Avoid frameworks that need a whole course to learn.
- **Rules of thumb / checklist**
  - Heading to its paragraph: about 1× the heading height (up to ~1.25×). Much farther and they stop looking connected.
  - Subheading sits closer to what it labels than to the preceding element.
  - Gap between sections > gap between groups > gap within groups. Make the differences obvious, not 2px.
  - Inside cards, trim top padding optically. Check card corners with real glyphs.
  - Weakly related items (a heading vs sidebar nav) need distance *and* visual dissimilarity.
- **Failure modes**: spacing with lorem ipsum; equal spacing everywhere (flattens hierarchy); numerically "correct" but optically off padding; eyeballing arbitrary values.
- **For Sam**: in Tereka cards ("Rent cup: ₦150,000 of ₦200,000"), keep label+amount tight and cards apart from each other. In Trameter result cards, group price+per-night tightly and separate them from hotel name/location. In the Drive Button widget, trim text-box padding so the button looks crisp inside blog layouts. Build an exponential spacing token scale (e.g. 4, 8, 12, 16, 24, 32, 48, 64) shared across all products.

## Jakob Nielsen (NN/g) — Usability Testing w. 5 Users: Design Process (video 1 of 3) (https://www.youtube.com/watch?v=RhgUirqki50)
**Each additional test user shows you mostly what earlier users already showed you, so spend your participant budget on many small rounds (≈5 users) with redesigns in between, not one big study.**

- **Mental model (diminishing returns)**: user 1 shows you everything fresh. User 2 overlaps a lot with user 1 but adds new things. Users 3 and 4 add progressively less. By user 5 there's little new and the sessions get boring. Beyond 5 you mostly re-watch known problems.
- **Mechanism / budget split**: with a budget of 20 participants, run **4 iterations × 5 users** (test → fix → test the new version) rather than 20 users on one version. A single big round finds slightly more problems in v1. Iterating raises final UX quality far more, and quality is the point (and the profit).
- **When to use more users**: (a) **quantitative usability studies** that produce metrics (task time, success rate) need large n for statistical significance. The goal there is a *better number*, not better insight. (b) **Card sorting** and some **eyetracking** studies also need larger samples. For standard qualitative testing aimed at improving the design, less per round is more.
- **Related (video 3 of 3, Information Foraging, which appears in the same folder but is outside my assigned list, so only briefly)**: like a fox leaving a depleted patch for a richer one, stop hunting the last problems in v1 and move to v2. Fixing showstoppers lets users go deeper and reveals new problems. A "fix" may not work or may cause new issues, which the next round catches. Any problem missed in v1 is still there in v2 to be found.
- **Rules of thumb**
  - Default to 5 users per round, then iterate. Plan the cadence as test, redesign, retest.
  - Don't confuse qualitative testing (find problems) with quantitative benchmarking (measure). Size them differently.
- **Gotchas**: one giant study per project; using 5-user results as statistics ("3 of 5 = 60% fail" is not a reliable metric). (Note: the 5-user rule assumes a fairly homogeneous user group; test ~5 per distinct segment.)
- **For Sam**: for Tereka, run 5 Nigerian users per round on cheap prototypes (Figma or the live app), fix, and repeat weekly. Separate segments (e.g. salaried vs informal-income users) need their own ~5. For Trameter's booking flow, do 3–4 rounds before investing in A/B tests, which are the quantitative large-n tool.

## Jakob Nielsen (NN/g) — Usability Testing w. 5 Users: ROI Criteria (video 2 of 3) (https://www.youtube.com/watch?v=U23Bz5_eHII)
**Five is the average optimum. Adjust it based on two factors: how good you are at turning observations into insights, and how fast your team can turn recommendations into a new design.**

- **Criterion 1: insight skill.** Experienced facilitators with solid methodology, in a domain where user behaviour is easy to interpret, can use **fewer** users. Newer researchers, weak method, or behaviour that's hard to read (complex/expert domains) call for **more** users to make a recommendation solid enough to act on.
- **Criterion 2: team velocity / cost of change.** Slow organisations (heavy sign-off, long implementation before something is testable) mean each recommendation must be near-certain, so use **more** users (10–20). Fast teams (paper prototypes, "try it, and if it fails try something else in a few days") can test with as few as **2** users per round and iterate very rapidly for high ROI.
- **Why not 1 user**: you fall victim to idiosyncratic behaviour and random events. Two users already let you compare and generalise.
- **Range**: 2 to 20 depending on context. Across all projects the average recommendation remains 5.
- **Rule of thumb**: the cheaper it is to change the design, the fewer users per round and the more rounds you should run.
- **For Sam**: a solo AI-assisted builder can change things in hours, which is the fast-team case. Run 2–3 user rounds on Tereka and the Drive Button often, and reserve 5+ for decisions that are expensive to reverse (payment flow, onboarding architecture, Trameter supplier booking steps).

## Jakob Nielsen (NN/g) — Heuristic Evaluation of User Interfaces (https://www.youtube.com/watch?v=6Bw0n6Jvwxk)
**Heuristic evaluation means judging a design against broad, durable usability principles (Nielsen's 10 heuristics) to find flaws without users. It is cheap, and it complements testing rather than replacing it.**

- **What it is**: evaluators inspect the UI and flag violations of known principles. "Heuristic" = rule of thumb: broad, applies to nearly every UI, with very rare exceptions. **Don't bet your design is the exception**. If you intentionally violate a top-10 heuristic, do extensive user testing before launch.
- **Example, Heuristic #1: Visibility of system status.** Users should always be able to tell what the system is doing and what state it's in, without guessing or remembering. Show the state and give timely feedback. This applies equally to mainframes, PCs, phones, smartwatches, games, enterprise apps and consumer sites. For voice/auditory UIs, "visibility" means status is easily available and noticeable via sound or speech.
- **Why durable**: the 10 heuristics have been unchanged for 25+ years (published 1994) because they're grounded in basic human behaviour rather than specific tech, so Nielsen expects them to hold for future interfaces too.
- **The full 10** (from NN/g, listed for completeness since the video only names #1): 1 visibility of system status; 2 match between system and real world; 3 user control and freedom (undo, exits); 4 consistency and standards; 5 error prevention; 6 recognition rather than recall; 7 flexibility and efficiency of use (accelerators); 8 aesthetic and minimalist design; 9 help users recognise, diagnose and recover from errors; 10 help and documentation.
- **Practice notes** (standard NN/g method, beyond the short video): use 3–5 independent evaluators who each review alone and then merge findings (a single evaluator finds only a fraction of the issues), and rate severity.
- **For Sam**: run a 10-heuristic pass on every Tereka and Trameter flow before user testing. #1: show sync and payment status, and booking confirmation states clearly. #3: undo for deleted budget items. #5: prevent invalid dates in search. #6: show recent searches and destinations instead of making users recall them. #9: plain-language errors from supplier APIs (never raw RateHawk/Viator error codes). An AI agent can do a first heuristic pass on screenshots, but treat it as one evaluator among several.
