---
name: visual-design-typography-first-principles
description: Visual design and typography playbook from 29 talks (Hische, Carter, Frere-Jones, Vignelli, Haviv, Bierut, Scher, Spiekermann, Albers via Horstman, Lupton). Use for any UI, landing page, logo, palette, font choice, thumbnail, cover, slide or social post, even if "design" isn't said.
---

# Visual design and typography from first principles

This skill turns 29 talks and lectures into working judgment for designing products and visuals that
look made by one careful hand. It builds from the smallest unit up: line and shape, then letterforms,
then typography, colour, layout, and finally logos and identity systems. `references/` (when present)
holds detailed notes for every video, each credited to its teacher.

Use it whenever something will be looked at: a product screen, landing page, embedded widget, logo,
palette or design tokens, font choice, thumbnail, book cover, slide, social post, chart colours, map.

**How to use it**
1. For any visual you make or are shown, run the design review (section 1) before calling it done.
2. For a specific job, follow the matching procedure in section 4 (choose type, build a palette, design
   a logo or identity).
3. For depth use `references/` (`INDEX.md` lists every video with its line number; or
   `grep -n -i "keyword" references/*.md`). "(note: …)" lines and "For Sam" notes are helper additions,
   not the speaker's words. Sam's products: Trameter (travel discovery/booking; the Drive Button widget
   injected into travel blogs), Tereka (mobile-first money planner for Nigerians), Riselist (TikTok
   creator agency), plus thumbnails, covers and posts. If `references/` is missing, clone the private repo
   `Biodun-ml/engineering-skills` (folder `visual-design-typography-first-principles/references/`).
   Section 9 holds reviewer additions the talks do not cover: check it for anything web/app-technical.
4. Explain the *why*, credit the teacher, and name parts precisely ("open the aperture, raise the
   x-height"), never "make it cleaner". Aim for world-class: never downgrade for budget; where a cost
   matters (a font licence, a custom wordmark), say what it buys.

---

## 1. Design review: run this on any visual

Go big picture to detail. Hische: diagnose "what bothers me overall?" before "this C bothers me".

1. **Job.** Is this piece for *reading* or for *stopping*? Roughly 80–90% of type should be functional;
   hard-to-read, expressive type is only for short pieces whose job is to arrest (1–3 words). *(Chris Do
   — Masterclass)*
2. **Leverage point.** What is seen first? Does anything compete with it? One focal point for a cover,
   thumbnail or hero; ranked focal points only for multi-story pages. *(Satori — LIFT; Gareth David —
   Hierarchy)*
3. **Three reads.** Can you name the primary, secondary and tertiary reads? Squint or blur: the order in
   which blobs appear should match the intended reading order. Check which cue actually wins: value can
   beat size, overlap can beat colour, sharp focus beats nearness. *(Chris Do; Gareth David)*
4. **Greyscale test.** Convert to greyscale. If two hues share a value the design goes flat and the
   hierarchy collapses. Text contrast meets AA (section 3). *(Keung — Elements; Horstman)*
5. **Grouping.** More space between groups than within; group with space first, rules second, boxes
   last. *(TipTut; Futur 10 rules; Gareth David — Line)*
6. **Alignment and grid.** One main alignment axis; edges of images and columns are lines too, so align
   them. Any grid break is deliberate and against an established grid. *(Futur; Adobe; Satori)*
7. **Type.** One family (two at most, from different classifications); size steps decisive (about 2×
   between a headline and its body; in dense app UI use a modular scale and add weight/colour contrast,
   see section 6); weight steps skip one; correct leading, measure and tracking for size (section 3).
   No distorted, squeezed or fake-oblique type. *(Vignelli; Futur)*
8. **Cohesion.** Does everything look drawn by one hand at one time? Icons share the type's stroke
   weight and curves; illustrations share one style ("cousins, not siblings"). *(Hische; Bierut —
   WalkNYC; Keung; Spiekermann)*
9. **Noise.** Does each element add clarity or noise? Count fonts, colours and focal points; remove
   decoration that does no job. *(Satori)*
10. **Transferability.** Shrink to thumbnail or favicon size; place on dark and light grounds; move
    across mobile, print and motion. "A design that only works in its ideal mock-up is not a solution,
    it's a problem." *(Satori; Draplin; Haviv)*
11. **Misreads and offence.** Show it to fresh eyes. Does it accidentally read as something rude,
    offensive or as a different word? Assign "critique ruiner" lenses (one reviewer hunts only for one
    thing). *(Hische — Config)*
12. **Label-to-control mapping.** In forms and ballots, every label maps unambiguously to its control.
    The Palm Beach butterfly ballot shows layout errors have real consequences. *(Bierut — Indaba)*

---

## 2. Principles, from the smallest unit up

### 2.1 Seeing: line, shape, gestalt, contrast, optics
- **Contrast is the engine of everything.** Emphasis, hierarchy and variety are all contrast: size,
  weight, value, texture, density. Whatever contrasts most with its surroundings is seen first, whether
  or not it is biggest. *(Chris Do; Gareth David — Hierarchy; Keung — Principles)*
- **People see relationships, not parts.** Proximity is the simplest, strongest grouping tool, usually
  stronger than colour similarity. Similarity forms a pattern; then one anomaly gets the eye (one only).
  Continuation, closure and figure/ground let a mark say more with less, but only with crisp silhouettes
  and a viewer who can complete the shape. *(TipTut — Gestalt)*
- **Line and shape carry character.** Thin line reads elegant, thick strong; straight is order, wavy
  relaxed or chaotic; edges and gaps imply lines, so align them. Geometric shapes read structure,
  organic natural; logos are usually abstract shapes. Every element has visual weight: draw the central
  axis to check balance. *(Gareth David — Line; Keung — Elements, Principles)*
- **Negative space is the silence between notes.** Consolidate information in one area rather than
  scattering it into empty space; generous margins make busy imagery readable. *(Keung; Chris Do)*
- **Optical beats mathematical.** Thin joins where strokes meet (bowl of a, shoulders of n and r); lean
  long strokes that rise above the x-height back or they look like they fall forward; round letters
  overshoot the baseline and cap height to look equal. Geometric faces look geometric only because they
  are not. Perfectly grid-snapped, regular shapes are the tell of engineer-made type. Break consistency
  deliberately to *look* consistent. *(Hische — both talks; Nieves note)*
- **Softness reads as print.** Slightly rounded outer corners feel warm and vintage, sharp feels
  technological; never round internal joins. *(Hische)*

### 2.2 Letterforms: anatomy and building for size and medium
- **Name the parts.** Baseline, x-height, cap height, ascender, descender, stem, bowl, counter,
  aperture, shoulder, terminal, serif, stress/contrast. "Taller x-height, open aperture, low contrast"
  is an actionable spec. *(Nieves — Anatomy, with standard additions)*
- **Small and screen text is its own optical size.** Vision is non-linear across sizes: small sizes want
  wider letters, higher x-height, looser spacing, enlarged details and open apertures, each changed a
  little. 6 pt on paper and ~12 px on screen need the same treatment. Use "Text", "Micro" or "Caption"
  cuts or the `opsz` axis; Display cuts only for big headlines. *(Frere-Jones — Text and Type: Mallory
  MicroPlus)*
- **Tiny text and huge distant signs need the same fixes**: heavier, wider spacing, lower thick–thin
  contrast, bigger x-height. Both are hostile reading conditions. *(Carter — Yale Street)*
- **Design for the worst real rendering condition.** Bell Centennial got ink traps (notches at joins
  that ink spread fills) and opened apertures for phone-book newsprint; Verdana and Georgia were drawn
  pixel-first for coarse screens. Hinting only clarifies what is already there; the base design must
  suit the medium. Fashion can undo function: CBS News 36 opened spacing for TV bloom but closed
  apertures for style, a step backwards. *(Carter — TED; Frere-Jones)*
- **Uniform faces fail small.** Helvetica's letters are designed to look alike; tight spacing and closed
  apertures look great in headlines and are "deadly" at text size (c smears into o, I into l). Distinct,
  open forms win small. Thin weights only at large sizes; go a touch heavier on screen, since the "even
  grey" texture designers love is bad for readers. *(Carter; Frere-Jones; Spiekermann)*
- **Non-language strings need built-in distinctiveness.** Prices, codes, tickers and IDs give the reader
  no context to rescue a smudge. Enlarge each glyph's unique feature, push look-alikes apart (3/6/8/9,
  1/l/I, 0/O, rn/m). His *Retina* typeface (for WSJ stock listings, not Apple's display) gave the paper
  11% more text, and an ~80-year-old reader no longer needed glasses. *(Frere-Jones — 99U)*
- **Constraints, not compromises.** A design that only answers a passing technical limit self-obsoletes
  unless it is also good to look at (Charter, Verdana). Ligatures and alternates are drawn, not glued;
  never set blackletter in all caps. *(Carter — TED, Indaba)*

### 2.3 Typography: choosing, sizing, spacing, setting
- **Function first, then voice.** Type must work before it tells a story; illegibility is valid only as
  a deliberate answer. Then ask: classic or new? serif or sans? *(Segall — Flux)* Serifs now signal
  tradition and stability, sans modern and versatile; display faces are for headings only. *(DesignSpo)*
- **Restraint.** One family until mastered, two at most; never pair two faces from the same
  classification (similar-but-different reads as a mistake). Pair compatible x-heights and proportions
  with contrasting structure. Vignelli argued ~4 faces suffice; Segall keeps ~25. *(Vignelli; Futur 10
  rules; Nieves; Segall)*
- **Decisive steps.** Double (or halve) size between levels, 3–4× for drama; skip a weight (light to
  bold, never regular to medium). 14 vs 16 looks accidental. *(Futur 10 rules)*
- **Spacing scales inversely with size.** Headlines: line-height ~1.0–1.1, tracking tightened ~1–2 px.
  Body: line-height ~1.5, tracking slightly looser at small sizes. Software default leading (~120–125%)
  fits no size well. *(DesignSpo)*
- **Build a type system, not one-off styles**: 2–3 heading levels, body, button, label. Design the
  largest first and step down (smaller, lighter, more spaced). Buttons are the exception: bolder than
  body plus a little tracking. Labels: smaller and lower contrast than body. *(DesignSpo)*
- **Set it properly.** Left-aligned, ragged right when in doubt; watch the rag's shape. No forced
  justification in narrow columns or on the web without hyphenation (rivers). Avoid widows and orphans.
  One space after full stops. Use either first-line indent or paragraph space, never both (book
  convention: indent, none after headings). Don't park elements in corners. *(Futur 10 rules, with
  notes)*
- **On small screens typeface and colour are the brand.** There is no room for logos; one distinctive
  face plus one colour identifies the app. System fonts make you look like the platform. *(Spiekermann)*
- **Avoid badly made free look-alikes and fonts chosen by their name.** Many free fonts fail spacing
  and kerning, and popular ones put you in a sea of copies; "tech font" searches give every tech company
  the same face. Source and cut matter (Hische prefers Neue Haas Grotesk among Helveticas). *(Segall;
  Hische — Config)* (Reviewer: "free" is not the problem; well-made open-source families exist, see
  section 9. The problem is poor drawing and ubiquity.)
- **Train the eye by naming feelings.** Page through a catalogue, screenshot what you like, tag each with
  a feeling word, then find the shared traits (width, weight, spacing, roundness, edge softness): "Song
  Exploder your intuition". Brand weight depends on the company: where the value is "nothing gets in
  your way", the brand should be near-invisible. *(Hische — Lenny's)*

### 2.4 Colour
- **Colour is relative.** The same green looks darker on yellow and lighter on blue; colour even changes
  perceived size and depth. Judge every colour in its real context, at real size, next to its real
  neighbours. *(Horstman on Albers)*
- **Value before hue.** Ordering greys is easy, hues hard; check lightness first, then hue and
  saturation. Value contrast, not hue contrast, gives legibility and depth. *(Horstman; Keung)*
- **Feeling before hue.** Low saturation + soft contrast = calm, trust; high saturation + strong
  contrast = energy. Then pick hue. *(Satori — Colour)*
- **One base, a harmony, one accent.** Base = majority colour from research; build a harmony
  (monochrome, analogous, complementary, triadic, split); one contrasting accent for action and focal
  points. Tame clashes by shifting value and saturation (vivid red/green → soft pink + dark muted
  green). *(Satori)*
- **Differentiate from the category**, or lean in on purpose (Snapchat's yellow among blue social apps).
  Colour is often a brand's strongest equity: blur it and it should still be recognisable. *(Satori;
  Hische)*
- **Say how colours work** (value gap, temperature, interval), not that they "look good"; distrust
  default taste *(Horstman)*. Colour psychology is weak evidence: A/B test your own product *(Satori note)*.
- **Accessibility**: AA is 4.5:1 for body text and 3:1 for large text and UI components; AAA is 7:1.
  Never rely on colour alone. *(notes on Satori and DesignSpo; WCAG)*

### 2.5 Layout: grids, composition, flow
- **Grids are invisible infrastructure you own.** Related margins (e.g. 72 pt top/sides, 96 pt
  bottom), 12–18 pt gutters, hang lines, baseline grid in leading multiples (14 → 28 pt); spans encode
  importance. Grids are like underwear: use them, don't show them (Chris Do, quoting Vignelli). A grid
  doesn't replace contrast. *(Adobe; Satori; Chris Do)*
- **Pick the grid for the content**: column, modular (cards; vary module size for featured items),
  manuscript (books), compound (listings + details). Web: 12 columns, 4/8 px spacing. Golden ratio is
  one optional proportion, not a law. *(Satori; DesignSpo)*
- **LIFT**: one Leverage point; Internal rhythm (consistent spacing builds trust, one deliberate
  disruption re-engages); Friction only in defined zones, like seasoning; Transferability across sizes
  and formats. Pace the eye: punch → slow → pause, as on Apple pages. *(Satori — Layout)*
- **Products are stories.** Design the path and the reveal; three choices feel comfortable (choice
  architecture); labyrinth (one path) for onboarding and checkout, maze for exploration with
  orientation. *(Lupton)*
- **Remove conflict in money and booking flows**: mentor the user, show wait times and position, offer
  grace windows (MOO's 59 minutes to fix errors). Add conflict only on purpose (warnings, behaviour
  change). No fake scarcity or subscription traps. *(Lupton)*
- **In diagrams and maps every visible element must be true.** Vignelli's square Central Park cost the
  whole subway map trust; go geographically accurate or fully diagrammatic. *(Vignelli)*

### 2.6 Logos, identity and brand
- **A logo identifies; it does not explain.** It is the full stop, not the sentence; a flag that says
  nothing yet holds everything. Meaning is poured in by years of consistent use. *(Haviv — Futur, TEDx;
  Chermayeff via Chris Do)* Identification beats image: Heller kept its name the same size on every box,
  cropped on small ones, rather than shrinking it to fit. *(Vignelli)*
- **Three tests: appropriate** (right feeling, not a description), **distinctive** (doodle test: can
  someone sketch it after one or two looks?), **simple** (survives at favicon size, embroidered, cut in
  metal). The craft is the tension between distinctive and simple. *(Haviv)*
- **The silhouette is the asset.** A strong one takes any treatment; a mark that depends on gradients or
  3D dies with the trend. Keep the logo fixed and flex everything around it. *(Haviv)*
- **Abstract when the name explains the business.** Avoid clichés (human figures, coins). Run trademark
  searches early; simple forms are increasingly taken, but you only need to own the silhouette within
  your industry. *(Haviv)*
- **Find the idea inside the givens.** Clark's L lifts the A; MAD's squares and circles come from
  Columbus Circle. Start from name, site, history and archive. *(Bierut)*
- **Identity = a small kernel plus rules.** The Media Lab's 7×7 grid gave every group an ownable mark
  that still says "one lab"; 40,000 meaningless variants were noise. Target's humble bullseye let
  decades of agencies build on it. "The only thing wrong with it is nobody will think I'm clever" often
  means it is right. Consistency builds heft: Scher's Public Theater lost it when the look changed every
  season. *(Bierut — Google; Scher)*
- **Find and protect equity.** List what is recognised (colour, shape, weight, width, distinctive
  letters); refresh by keeping strengths and fixing the rest. Timelessness is long use plus no
  critiquable detail and no trend gimmicks (gratuitous ligatures, slice cuts, trendy ink traps, extreme
  contrast). *(Hische — Config; Draplin)*
- **Design scale-specific versions.** Small lockups get less thick/thin contrast, more spacing,
  sometimes higher x-height; side by side they differ, at their sizes they look the same. *(Hische —
  Config)*
- **A logo is not the brand.** Give a small "wardrobe" of recombinable assets so easy that a
  non-designer with taste can't misuse them. Old with new is a voice (Saks script cut into 64 tiles;
  blackletter saying "Refresh thy homepage"). *(Hische — Lenny's; Bierut — Indaba)*
- **Fit brand spend to stage.** Good-enough before product–market fit; refresh at expansion, before
  physical spend, or when copycats appear. *(Hische — Lenny's)*

### 2.7 Process, critique and getting work accepted
- **Immerse before drawing**: industry, competitors, mission, who they want to become; meet the
  decision-maker early. *(Haviv)*
- **Pencil first, computer second.** Build from primitives with equal divisions and shared angles, keep
  shapes live, duplicate before destructive edits, test tiny and reversed at every step. *(Draplin)*
- **Present a range with rationale**, safe → adventurous (Draplin shows 7–8); only options you could
  live with (Haviv); cluster into 2–3 categories, stop at ~99.8% (Hische). Show it in context. Sketch on
  paper, prototype on the real device, then code (Spiekermann).
- **"It's never love at first sight."** Move talk from like/dislike to function; pre-empt "it reminds me
  of…"; expect stakeholder nibbling ("a subtle arrow") and return to the function test. *(Haviv)*
- **Rejection is data.** Stop at the third board and ask "you don't like this, do you? Why?" Steer taste
  to objective criteria ("all your competitors are blue: differentiate or fit in?"). Drop a square-peg
  idea rather than selling it for seven meetings. *(Bierut)*
- **Serious play; break things deliberately.** When your style becomes expected, move on; the sketch
  takes minutes, selling it a year *(Scher)*. Break things to learn what each rule protects; keep a
  swipe file of answers before you have questions *(Frere-Jones — 99U; Carter — Indaba)*.

---

## 3. Concrete defaults

Teacher = stated in a talk. Reviewer = added in the notes as standard practice; treat as defaults.

| Setting | Default | Source |
|---|---|---|
| Root/body size on screen | 16 px root, rem/em units; test UI text at 12–14 px on low-end devices | DesignSpo (browser default 16 px); Sam notes |
| Body line-height | ~1.5 | Teacher: DesignSpo |
| Headline line-height | ~1.0–1.1 | Teacher: DesignSpo |
| Tracking | tighten large headlines ~1–2 px (≈ −0.01 to −0.03 em, so it scales); loosen small text slightly; buttons +0.01–0.02 em | Teacher: DesignSpo; em values reviewer/Sam note |
| Measure | ~45–75 characters per line | Reviewer note on Adobe (teacher only says avoid too long/short) |
| Size steps | 2× between levels, 3–4× for drama | Teacher: Futur |
| Type scale ratios | 1.2–1.25 per step for dense app UI, 1.333+ for marketing/editorial; jump 2–3 steps between levels that must read as different | Reviewer note on Futur |
| Weight steps | skip one weight | Teacher: Futur |
| Families | one, max two from different classifications | Teacher: Vignelli, Futur |
| Contrast | AA 4.5:1 body, 3:1 large text (≥24 px regular / ~19 px bold) and UI; AAA 7:1 | Reviewer notes (WCAG) |
| Spacing | 4/8 px scale; 12-column web grid | DesignSpo (4 px rule, 12 cols) |
| Gutters / margins | 12–18 pt gutters; related margins, heavier bottom | Teacher: Adobe |

---

## 4. Procedures and checklists

**Choose type for a product**
- [ ] Write the voice: classic (established, trusted) or new (fresh)? serif or sans? *(Segall)*
- [ ] Shortlist from curated or proven sources, not free look-alikes or fonts picked by name.
- [ ] Text face: open apertures, large x-height, generous spacing, low-to-moderate contrast, a
      Text/Micro optical size or `opsz` if available. Test "Il1", "rn/m", "c/o". *(Frere-Jones)*
- [ ] Figures: distinct 3/6/8/9 and 0/O, tabular figures for columns of numbers. *(Frere-Jones; Carter)*
- [ ] Glyph coverage (reviewer): ₦ (U+20A6) and other currency signs, Yoruba/Igbo/Hausa dot-below and
      tone marks (ẹ ọ ṣ ẹ́ ọ̀, ƙ ɗ ɓ), and Latin Extended for place names. Never subset these away.
- [ ] Set a real paragraph and real numbers at real size on the worst real screen before committing.
      *(Segall; Carter; Spiekermann)*
- [ ] Display face (optional) only for headings; pair by contrasting classification with compatible
      x-height.
- [ ] Define tokens: H1–H3, body, button, label with size, weight, line-height, tracking. Subset and
      self-host web fonts.

**Build a palette**
- [ ] Feeling words for the viewer, personality words for the design. *(Satori)*
- [ ] Decide saturation and contrast level from the feeling, then a base hue that fits or deliberately
      diverges from the category.
- [ ] Build a harmony around the base; reserve one contrasting accent for primary actions.
- [ ] Make semantic states (success, warning, error) differ in *value*, not only hue. *(Horstman)*
- [ ] Test every colour on every surface it sits on (light, dark, tinted cards), in a fixed layout so
      colour is the only variable. *(Horstman — Homage to the Square method)*
- [ ] Greyscale test; contrast check against AA; check cultural meaning for the audience.
- [ ] Ship as global swatches or design tokens so changes propagate. *(Satori)* Build ramps in OKLCH
      and define a dark theme as its own set of values, not an inversion (section 9, reviewer).

**Design a logo or identity**
- [ ] Immerse: goals, competitors' visual landscape, equity worth keeping, real uses (avatar, app icon,
      favicon, widget, merch, signage). *(Haviv; Hische)*
- [ ] Write the name out in upper, lower and script; note associations; look for the move inside the
      givens. *(Draplin; Bierut)*
- [ ] Pencil thumbnails, many; pin them up, look again next morning. *(Draplin; Haviv)*
- [ ] Build from primitives; equal divisions; shared angles; optical corrections. *(Draplin; Hische)*
- [ ] Solid black silhouette at 16 px and 512 px before any colour or gradient. *(Haviv, per Sam note)*
- [ ] Three tests (appropriate, distinctive, simple) + doodle test + misread test + cliché test +
      trademark search. *(Haviv; Hische)*
- [ ] Small-size lockup, reversed version, symbol alone, stacked and sub-brand lockups.
- [ ] Define the kernel and rules (grid, colour, type, how sub-products extend it); keep the mark fixed,
      flex everything around it. *(Bierut; Haviv)*
- [ ] Present 2–3 clustered directions you could live with, each in real context, safe → adventurous,
      with rationale. Keep master vectors versioned (no auto-traced JPEGs). *(Hische — Config)*

---

## 5. Failure modes to hunt for

- Grid-snapped letters and icons with no optical correction; display faces (tight grotesks, Bodoni,
  thin weights) for body or UI; default ~125% leading everywhere; two faces of one classification;
  14 vs 16 px or regular vs medium as "hierarchy".
- Competing focal points; scattered text over busy backgrounds; corners; grids broken before set.
- Equal-value hues carrying meaning; grey-on-grey text; colour as the only signal; untested dark mode.
- Logos judged on a white artboard; detail that vanishes small; gradient dependence; trend gimmicks;
  endless variants; a new look every season; half-true maps. Fake scarcity, shaming errors, traps.

---

## 6. Where teachers disagree, and how to resolve it

- **Fixed mark vs flexible identity.** Haviv distrusts fluid logos; Bierut (Media Lab), Carter (Walker
  typeface-as-identity) and Spiekermann (RBMA posters ignoring brand rules) embrace variation. Resolve:
  fix the kernel and silhouette; variation follows one rule set so every "costume" reads as one identity.
- **Testing.** Haviv and Vignelli reject consumer testing of logos; Hische tests for misreads with fresh
  eyes; the Satori note says A/B test your own product. Resolve: never test marks for liking; always
  test for misreads, legibility and offence; A/B test UI behaviour.
- **Classic canon vs distinctiveness.** Vignelli (~4 faces, Helvetica among them), Segall (~25) and the
  Futur list favour workhorses; Hische and Spiekermann warn common fonts make you indistinguishable, and
  Carter and Frere-Jones show Helvetica fails small. Resolve: a text-tuned workhorse for UI; distinctiveness
  in the wordmark, display face or a customised cut; Helvetica-style grotesks for display only.
- **Rules vs rule-breaking.** Futur and Vignelli prescribe; Scher, Chris Do ("following every rule
  produces boring work") and Satori (friction) push back. Resolve: master and apply the rules to the
  functional 80–90%; break them in defined zones, on purpose, against an established system.
- **Legibility vs expression.** Hische: legibility is non-negotiable for new brands; Victore's posters
  (via Chris Do) must be deciphered. Resolve: illegibility only where the job is stopping, in short
  pieces, never for critical information.
- **Colour wheel vs perception.** Satori builds palettes from wheel harmonies and psychology; Albers
  sets the wheel aside for perception in context. Resolve: use harmonies to generate candidates, then
  decide by value and context tests.
- **Decisive 2× steps vs product type scales.** Futur's 2× is for a headline over its body, posters and
  thumbnails. A dashboard with five levels at 2× each is absurd (16 → 256). Resolve (reviewer): in app
  UI use a 1.2–1.25 scale and make levels decisive by combining size with weight and colour/value; keep
  the 2–4× jump for heroes, covers and thumbnails.
- **Brand face vs system font.** Spiekermann: system fonts make you look like the platform; but native
  system fonts give Dynamic Type and zero load cost. Resolve (reviewer): brand face for headings,
  numbers and marketing, and for native body text only if it honours OS text scaling.
- **Justification and indents.** Futur: never force-justify, avoid indents; the notes add that books
  justify with hyphenation and indent. Resolve by medium: web rags right; books may justify.

---

## 7. Applying this to Sam's work

- **Tereka** (cheap Android, bright sun, second-language readers): screen-first text face with open
  apertures, distinct tabular figures and a real ₦; one primary read per screen (safe-to-spend), then
  categories, then details; calm low-saturation base, one action colour, states differing in value;
  grace windows in money flows; survey Nigerian fintech colours before fitting or diverging.
- **Trameter**: references, prices, times and diacritic-heavy place names need disambiguated glyphs and
  full coverage; compound grid for listings plus details; maps accurate or fully diagrammatic.
- **Drive Button**: design the tiny version first; its own containing surface so colour stays stable on
  unknown blogs (Albers' white border); win by value contrast, not size; bold, slightly tracked label.
- **Riselist**: one typographic voice across site, invoices and TikTok end cards; "new" display face
  plus workhorse body; campaign creative varies, the core stays fixed.
- **Thumbnails, covers, social**: one leverage point, 3–4× size jump, heavy letters that survive feed
  size; series systems (fixed band and type, vary image or colour); CMYK from the start for print.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Google — a logo rebuilt for tiny screens and slow networks (2015).** A brand drawn for one desktop page
now had to work on watches, phones and voice. Google redrew the wordmark as simple geometric forms, added
a compact "G" given extra weight and optical correction for small sizes, a custom face (Product Sans) and
animated dots for listening/thinking states. A full-colour SVG variant is 305 bytes versus ~14,000 for the
old logo, so low-bandwidth users no longer got a text stand-in. **Lesson:** design the small version and
the slow connection first (sections 2.2, 2.6); for Tereka and the Drive Button, the mark must survive
16 px and cheap data. Source: [Evolving the Google identity](https://design.google/library/evolving-google-identity/)

**Slack — eleven colours and a precise angle nobody could reproduce (2019).** The old hash mark used 11
colours, had to sit at an exact rotation, looked bad on anything but white, and teams had drawn their own
versions, so app buttons matched neither the logo nor each other. Slack simplified the palette and rebuilt
the mark so it scales and works "in many more places". **Lesson:** a mark that is easy to get wrong will be
got wrong; ship a simple kernel plus a reversed and one-colour version (section 4, logo checklist).
Source: [Say hello, new logo](https://slack.com/blog/news/say-hello-new-logo)

**Uber — two rebrands in two years (2016 failure, 2018 fix).** The 2016 abstract "bits and atoms" app
icon confused riders and drivers: cars showed the word "Uber" while the app showed a symbol that did not
match, a real problem where many users could not read. In September 2018 Wolff Olins and MCKL replaced it
with a sentence-case wordmark (easier to read, misspellings easier to catch), dropped the icon for the
wordmark on black, and drew Uber Move, a face based on legible road-sign types such as Highway Gothic and
DIN. **Lesson:** identity is for identification in the real context (car windscreen, app grid), not for
an abstract story (section 1 item 10, section 2.6). Source: [Uber has a new brand (again)](https://www.fastcompany.com/90235065/uber-has-a-new-brand-again)

**Gap — a logo pulled after about a week (2010).** Gap swapped its white-on-navy blue-box logo for a wordmark with a
small blue square over the "p". After a public outcry Gap first defended it, then offered to
crowdsource a design, then reverted to the blue box across all channels, with its president
admitting "we did not go about this in the right way". **Lesson:** list the equity before changing
anything (section 2.6) and never throw away a recognised shape for a generic one; crowdsourcing a mark
after the fact does not rescue it. Source: [Gap reverts to classic logo after outcry](https://money.cnn.com/2010/10/12/news/companies/gap_logo/index.htm)

**MTN — evolving an African brand while keeping its colour (2022).** In only its second overhaul since
1994, MTN Group moved from white, yellow and red lettering to a flat black MTN in an oval, for a
"modern, simple, bold, and digitally dynamic" identity aimed at young users and its shift from telecoms
to tech. It built on the yellow it has owned since its 2004 changes. **Lesson:** refresh by keeping the strongest
equity (colour) and fixing the rest; for Tereka, pick one ownable colour early and hold it for years.
Source: [MTN Group brand evolution](https://www.mtn.com/mtn-group-underlines-its-role-as-a-driver-of-africas-progress-through-brand-evolution/)

**Airbnb — a custom typeface after several that "never felt distinctly us" (2018).** Airbnb worked with
Dalton Maag on Cereal: six weights (Light to Black) for brand, product UI and print. Its design lead
noted that if small UI type "is too light the type can almost completely disappear", so the Book weight
was tuned between light and heavy. **Lesson:** a brand face must first pass the small-UI legibility test
(sections 2.2, 4); distinctiveness is the second job. Source: [Airbnb Cereal](https://airbnb.design/cereal/introduction);
[Dezeen](https://www.dezeen.com/2018/05/16/airbnb-new-scaleable-typeface-dalton-maag-design/)

**Netflix and IBM — custom faces that pay for themselves (2017–2018).** Netflix replaced Gotham with
Netflix Sans (Dalton Maag), saying it saves "millions of dollars a year" as foundries moved to
impression-based licensing. IBM replaced Helvetica Neue, reported at over $1 million a year in licences,
with Plex (Sans, Serif, Mono, Condensed; open apertures for small sizes), released under the SIL Open Font
License in 2017–18. **Lesson:** check how a font licence scales with page views and apps before you
grow; a well-made open-source family (section 9) avoids the bill entirely. Sources: [Engadget on Netflix Sans](https://www.engadget.com/2018/03/21/netflix-custom-typeface-netflix-sans/);
[AIGA Eye on Design on IBM Plex](https://eyeondesign.aiga.org/ibms-custom-corporate-typeface-is-now-available-for-anyone-to-use/)

## 8. Where to look in `references/`

| Need | File (see INDEX.md) |
|---|---|
| Hische ×2 (seeing, optical correction, refresh, equity), Satori colour and layout/LIFT, TipTut gestalt, Draplin logo process, Carter TED (Bell Centennial, Verdana/Georgia), Chris Do masterclass, Adobe grids | `vis-1-hische-graphics-tiptut-draplin-carter-do.md` |
| Haviv ×2 (logo criteria, silhouette, clients), Vignelli (canon, systems, subway map), Horstman on Albers (colour relativity), Scher (serious play), Frere-Jones ×2 (Retina, optical sizes for screen), Gareth David hierarchy, Nieves anatomy, Futur 10 type rules | `vis-2-haviv-massimo-horstman-scher-frerejones-david.md` |
| Bierut ×2 (kernel identities, Media Lab, Saks, ballot), Carter Indaba (Mantinia, Walker, Yale Street), Spiekermann (type as brand on screens), Lupton (storytelling, flows), Keung ×2 (principles, elements, value test), DesignSpo (type variables, systems), Segall (choosing fonts), Gareth David line | `vis-3-bierut-carter-spiekermann-lupton-keung-designspo.md` |

---

## 9. Not covered by the sources, but know this (reviewer additions, late 2026)

Not from the talks; never credit these to a teacher.
- **Accessibility is more than 4.5:1.** WCAG 2.2 AA is the working legal baseline (the EU Accessibility
  Act has applied since June 2025). Also: text reflows at 320 px wide and survives 200% zoom and OS font
  scaling; targets ≥24×24 CSS px (platform guides: 44 pt iOS, 48 dp Android); visible focus; no meaning
  in colour alone. WCAG 3 / APCA are still drafts: useful as a sanity check for dark mode, not a target.
  For money amounts read in Lagos sun on cheap screens, aim for AAA (7:1), not AA.
- **Colour in code.** Build ramps (50–950) in OKLCH so equal steps look equal in lightness (Tailwind v4's
  default palette is OKLCH); map primitives to semantic tokens (surface, text, border, accent, danger) and
  ship them in the W3C Design Tokens (DTCG) format via Figma variables or Style Dictionary.
- **Dark mode is a second design.** Off-black surfaces, elevation shown by lighter surfaces not shadows,
  desaturated accents, slightly lighter weight or looser tracking for light-on-dark text. Re-run contrast
  and the greyscale test in both themes.
- **Web type mechanics.** WOFF2 variable fonts (`wght`, `opsz`); preload the one critical file; matched
  fallback metrics (`size-adjust`, `ascent-override`, or next/font / Fontaine) so swapping causes no
  layout shift; `font-variant-numeric: tabular-nums` for amounts; `text-wrap: balance` for headings and
  `pretty` for body; `clamp()` for fluid sizes; `lang` set so hyphenation and diacritics behave. Budget
  ~100 KB of font for Nigerian mobile data.
- **Proven open-source faces** (verify ₦ and diacritics in each before choosing): Inter 4 (has `opsz`),
  IBM Plex, Source Sans/Serif 4, Atkinson Hyperlegible Next (built for distinct look-alike glyphs), Geist,
  Noto for script coverage. Use them as workhorses; put distinctiveness in the wordmark or display face.
- **Icons and motion.** One icon set (Lucide, Phosphor or Material Symbols) with stroke matched to text
  weight. Motion is hierarchy too: 150–300 ms, ease-out for entrances, honour `prefers-reduced-motion`.
- **App icons now ship as layers.** iOS 26 icons (Icon Composer) render in default, dark, tinted and
  clear modes; Android uses adaptive plus themed monochrome icons. Deliver the mark as separable layers
  plus a one-colour version; Haviv's silhouette test is exactly what survives these treatments.
- **AI-generated visuals.** Fine for moodboards and exploration; rebuild any mark by hand in vector,
  because purely AI-generated work has weak copyright protection (US Copyright Office, 2025) and tends
  toward the category average. Still run the trademark search.
- **Validate with behaviour, not taste.** Five-user task tests catch most layout and label problems;
  A/B test UI changes with real metrics. For charts use the `dataviz` skill.
