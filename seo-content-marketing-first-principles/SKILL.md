---
name: seo-content-marketing-first-principles
description: SEO, AI-search (AEO/GEO) and content-distribution playbook from 11 videos (Ahrefs/Sam Oh, Kevin Indig, Ross Simmonds, Rob Liu, Matt Diggity, Travel Tractions). Use for any keyword, landing page, programmatic page set, AI visibility, link, content or distribution decision, e.g. Trameter.
---

# SEO and content marketing from first principles

Working judgment from 11 videos for being found in classic search and AI answer engines (AI Overviews, AI Mode,
ChatGPT, Perplexity): procedure, principles, checklists and plays for Trameter (travel booking on Viator/RateHawk
supply, plus the Drive Button that injects bookable trips into travel blogs), then Tereka. Use it whenever someone
needs to be found (pages, page reviews, programmatic sets, AI citations, links, PR, Reddit/YouTube, repurposing).

**How to use it**
1. Follow the programme procedure (section 1) for any new site, page family or campaign.
2. Run the relevant checklists (section 3) against the plan, page, template or site.
3. For depth use `references/` (`INDEX.md` lists every video with line numbers; or `grep -n -i "keyword"
   references/*.md`). "(note: …)" lines and "Relevance to Sam"/"For Trameter" parts are helper additions, not the
   speaker's words. If missing, clone the private repo `Biodun-ml/engineering-skills` (same folder name).
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Most numbers are vendor studies (Ahrefs sells Brand Radar; Diggity sells agency services) and correlational, and
   AI search shifts monthly: treat figures as direction, re-check before promising results, and follow every
   "(note: …)" correction.

---

## 1. Programme procedure (organic discovery plan)

1. **Decide which model you are.** Integrator (you write every page: content + links win) or aggregator (inventory
   or users make the pages: templates, internal linking, technical SEO and growth loops win). This sets who owns SEO
   (marketing vs product) and what to build first. *(Kevin Indig — growth loops)*
2. **Validate SEO as a channel before scaling.** Ship a small set of pages, or a content hub tested with paid
   traffic, and check conversion. Do not generate a million pages first. *(Indig — growth loops; Rob Liu)*
3. **Discover demand in three places.** Keyword tools (phrase-match volume, competitors' top pages); real
   conversations (sales calls, support chats, WhatsApp, Reddit) fed to an LLM asking for fears, objections and
   situations; and video platforms, where demand can dwarf keyword volume (Simmonds: ~500–850 searches vs ~455k
   YouTube views for one topic). *(Sam Oh — Ahrefs; Indig in Ahrefs GEO video; Ross Simmonds — Profound)*
4. **Score every topic** on traffic potential (what the #1 page gets across all its keywords, discounted for
   zero-click and AI answers), business value 0–3, intent match and winnability. Then apply the AI filter: if an AI
   answer fully satisfies the query, chase the *mention*, not the click. *(Sam Oh; Ahrefs AEO course "BID")*
5. **Google the query and write the brief from the SERP.** Record Type, Format, Angle (the 3 Cs), the subtopics the
   top 3 matching pages share, the data fields the top result shows, and the fan-out subtopics an assistant would
   research. *(Sam Oh; Diggity; Ahrefs AEO)*
6. **Answer "why do we deserve to rank or be cited?"** per target. Without proprietary data, a tool, expert review
   or a distinct point of view, you have a disadvantage, because table stakes are now the same for everyone.
   *(Indig; Glen Allsopp in Ahrefs GEO video)*
7. **Build** (section 2 rules), with technical hygiene and AI-crawler access from day one.
8. **Distribute for a launch year, not a launch day.** Atomise each asset into the places AI fan-out gathers
   evidence: Reddit, YouTube, LinkedIn, press, review sites, creators. *(Simmonds — Dreamdata)*
9. **Measure with several lenses:** Search Console impressions/queries, conversions per page template (not
   sessions), an AI-referral channel in GA4, AI bot logs, a "how did you hear about us?" field with AI options, and
   a monthly share-of-voice check over repeated prompts. *(Ahrefs AEO; Rob Liu; Travel Tractions)*
10. **Optimise and prune.** Refresh "sleeper pages" that still hold backlinks, noindex or 301 pages with no traffic,
    shift effort to the templates and channels that convert. Then go back to research. *(Ahrefs AEO; Rob Liu;
    Simmonds)*

**Brief template (one per page or template):** query family and modifier list; 3 Cs; must-cover subtopics and
fan-out questions; data fields per page and where each comes from; the unique element no competitor has;
author/reviewer entity; CTA per micro-moment; internal links (parent, children, siblings); schema; freshness owner
and refresh cadence; success metric (bookings or signups per template); a written hypothesis *(Simmonds)*, judged
after 3–6 months of a batch release (helper rule built on Rob Liu's batch-and-prune practice).

---

## 2. Principles that recur across the teachers

### Choosing topics
- **Traffic potential beats volume.** A top page ranks for ~1,000 related keywords, so you optimise for a topic, not
  a string; and volume misleads on zero-click queries. *(Sam Oh)*
- **Business value 0–3:** 3 = product is the natural answer, 2 = recommendable inside the content, 1 = audience
  only (builds authority, comes last), 0 = skip. *(Sam Oh)* Check conversion before volume: Airbnb reportedly skips
  "New York hotels" because it converts poorly for them. *(Rob Liu)*
- **Pick fights you can win.** Compete where your DR is near at least one top-10 page, where top pages miss the
  intent, or where your topical authority is stronger (a DR42 plumbing site beats giants for "how to unclog a
  toilet"). For pSEO launch families, filter KD ≤ 20 and SERPs with low-DR (~30) sites. *(Sam Oh; Matt Diggity)*
- **AI-proof click keywords are tools and transactions:** calculator, checker, planner, generator, finder, template.
  AIO appears on ~21% of keywords, ~58% of questions, and 99.9% of AIO-triggering keywords are informational.
  *(Ahrefs AEO)*

### Intent and on-page
- **The SERP is the spec.** A product page never ranks for an informational SERP, or the reverse, however good it
  is. A video in the results means a second slot via YouTube. *(Sam Oh)*
- **Depth means solving the query, not length.** A 185-word page can win; no keyword stuffing, density targets or
  minimum word counts. Word count barely correlates with AI citation (~0.04); 53.4% of cited pages are under 1,000
  words. *(Sam Oh; Ahrefs AEO)*
- **On-page basics:** keyword in title when natural, short slug, meta description for CTR only (Google rewrote
  ~63%), internal links in body copy, descriptive image filenames and alt text, compressed images, ~grade-6
  readability, schema for rich results. *(Sam Oh; Indig — Marketing Meeting)*
- **Write for humans in a chunkable way:** BLUF in every section, atomic H2s, descriptive not clever headings,
  entity-rich specifics (places, operators, prices), short declarative sentences, TOC, key takeaways, FAQs,
  high-contrast text, no intrusive pop-ups. *(Ahrefs AEO; Indig — Marketing Meeting)*
- **Treat bookable pages as product pages:** several real photos and video, price, time, returns or cancellation,
  then reviews and FAQs that answer the attribute buyers care about. FAQs help conversion and teach LLMs your
  attributes. AI imagery needs one real base shot. *(Indig — Marketing Meeting)*

### Links and mentions
- **Links come from relationships and value exchange.** Prospect wide, vet (relevance, healthy traffic curve; a
  cliff hints at a penalty), sniper outreach; ~10x more targets than you can serve. *(Sam Oh; Travel Tractions)*
- **Outreach anatomy:** subject (accurate + curiosity, "New data: …") → why them → why you (proof) → ask + value
  for them → one-line opener. The outdated-stat pitch won 27 links without directly asking. *(Sam Oh)*
- **Relevance beats raw authority.** Tier-1 newspaper placements (~$3–5k) moved the needle less than hotel-partner
  pages, local journalists, city guides and hosted bloggers. *(Travel Tractions)*
- **Data pages are link magnets.** Diggity's ~500-page build drew ~800 referring domains organically (note: a best
  case from an agency, not typical). *(Diggity)*
- **Mentions now out-correlate links for AI visibility:** branded web mentions r=0.664 (beats backlinks and DR),
  mentions on highly linked pages ~0.7, YouTube mentions r=0.737 with ChatGPT visibility. Only ~28% of AI mentions
  carry a link. *(Ahrefs AEO; Louise Linehan in Ahrefs GEO video)*
- **Mention tiers:** T1 third-party editorial (listicles, review sites, YouTube reviews), T2 community (Reddit,
  Quora, forums; answer genuinely), T3 owned (your YouTube, podcast, LinkedIn). Target high-RD "best X" listicles
  that omit you; listicle refreshes silently drop you, so audit quarterly and re-pitch. *(Ahrefs AEO)*
- **PR carries stories and original numbers, not product updates.** On journalist-source platforms (note: Cision
  shut HARO in late 2024; Featured.com bought and relaunched it in April 2025; Qwoted and Source of Sources also
  work) reply fast, short, credentials first. *(Sam Oh; Indig)*
- **Know the SERP's slot mix.** Google reserves slots per keyword for review sites, publishers/affiliates and
  vendors; identify which player type you are and which slots you can realistically win. *(Indig — growth loops)*

### Technical basics
- **If you are not crawlable and indexable, nothing else matters.** After any migration check leftover noindex,
  robots.txt Disallow, redirects, canonicals; run weekly audits for broken links, orphans, duplicates, redirect
  chains. *(Sam Oh)*
- **Mobile-first indexing:** content missing from the mobile version is invisible to Google (tabs and accordions
  still count); 30%+ of bookings are mobile; avoid 5–10 MB images; CWV use INP. *(Travel Tractions; Sam Oh + note)*
- **AI-readiness:** allow GPTBot, OAI-SearchBot, ClaudeBot, Google-Extended (check CDN defaults such as Cloudflare's
  managed robots.txt); server-side render, because ChatGPT's crawler does not run JS; keep pages fast for live
  retrieval; redirect hallucinated 404 URLs (AI assistants send 404 visits 2.87x more than Google). llms.txt is
  unconfirmed and low priority; keep schema for SEO. *(Ahrefs AEO)* (reviewer note: Google-Extended is a token, not
  a crawler; AIO/AI Mode use Googlebot. Also allow ChatGPT-User, Claude-SearchBot and PerplexityBot.)
- **Local:** a Google Business Profile with the right category and keyworded description; review count is the
  lever, so benchmark map-pack competitors' counts; GBP posts are not worth the time. *(Travel Tractions)*

### Programmatic SEO (under Google's 2024 spam policies)
- **pSEO = head term + modifier × dataset × one template.** Uniqueness comes from the data, not writers. Proven
  patterns: Wise currency pages, NerdWallet city-vs-city, Nomad List, Zapier integrations, TripAdvisor "best hotels
  in <place>". *(Rob Liu; Diggity)*
- **Publish only modifiers with real demand.** ContactOut's ~100M random-name pages never indexed; demand-filtered
  pages did (~7.8M indexed). Indexing is a budget earned by authority and spent on quality. *(Rob Liu)*
- **Derive the data schema from the SERP** before buying or scraping, and check data quality first: one bad column
  becomes thousands of bad pages. *(Diggity)*
- **Add at least one data element per page no competitor has:** derived metrics, not reworded scrapes or swapped
  city names. Google's March 2024 scaled-content-abuse policy and its older doorway-page policy target city-swap and
  LLM-rewrite pages, AI-written or not. *(Rob Liu; Diggity; notes on both)*
- **Hub-and-spoke linking plus sitemaps is the indexing engine.** Hubs link down, children link up, siblings
  cross-link; submit sitemaps in batches. Aggregators win on internal linking scale that backlink-only competitors
  miss. *(Diggity; Rob Liu; Indig)*
- **Prune ruthlessly:** ~70% of released pages got zero traffic. Noindex or 301 them; judge templates by
  conversions. *(Rob Liu)*
- **Build growth loops where possible:** entities in the user journey → indexable pages → traffic → users add
  reviews/content → new pages, at marginal cost ~0 (G2 seeded reviews by paying for them at conferences). *(Indig —
  growth loops)*

### AI answer engines (AEO/GEO)
- **Two ways in:** training data (refreshed roughly every ~6 months; you get "baked in" by being widely mentioned)
  and live retrieval (the model searches, reads pages, synthesises; ranking puts you in the candidate pool). Three
  states: cited and linked, mentioned without a link, invisible. *(Ahrefs AEO)*
- **SEO is the foundation, but the link is weakening.** Retrieval pulls from ranking pages, yet AIO citations from
  Google's top 10 fell from ~76% to ~38%, and ChatGPT overlaps Google's top 10 only ~8–10%. *(Ahrefs AEO; Indig in
  Ahrefs GEO video)*
- **Query fan-out makes the topic the unit.** One prompt becomes ~9–11 sub-queries (up to 28); the textbook case is
  a trip plan ("5-day Japan trip in November" → neighbourhoods, weather, rail pass). Over 95% of fan-outs have zero
  volume: treat them as a subtopic map. Memory personalises fan-out (it silently adds the user's context), so
  persona-specific pages support the model's reasoning for that user. *(Ahrefs AEO; Simmonds — Dreamdata; Toth)*
- **Brand gap analysis:** map entities (brand, products, proprietary metrics, people) → attributes each should own
  → audit mentions, citations and share of voice → bucket gaps (visibility, narrative, topic, format, web mentions,
  demand) → Fix / Build / Influence. *(Ahrefs AEO)*
- **Visibility is probabilistic share of voice,** raised by consensus, freshness (cited content ~25–26% fresher; 76%
  of ChatGPT's top-cited pages refreshed within 30 days) and authority. ~45% of AIO citations change at each
  refresh. *(Ahrefs AEO; Linehan)*
- **Each surface has its own sources:** AIO favours authority sites, YouTube, Reddit; ChatGPT favours high-DR
  publishers; Perplexity is closest to Google; AI Mode leans on YouTube, Quora and social. Only ~14% of top cited
  domains overlap. Prioritise Google AI + ChatGPT by volume. *(Ahrefs AEO)*
- **Cited formats:** listicles (~44% of cited pages), X-vs-Y, alternatives pages (a churning buyer wants several
  options), persona comparisons ("X alternative for <persona>"), original data. New entrants piggy-back with
  three-way comparisons. *(Ahrefs AEO; Simmonds; Steve Toth in Ahrefs GEO video)*
- **Fill every factual gap about your brand.** Models prefer specific fiction over vague truth: Gemini and
  Perplexity repeated planted misinformation ~37–39% of the time, while ChatGPT cited the official FAQ 84% of the
  time. Publish a specific FAQ with numbers, dates and policies; monitor. *(Ahrefs AEO)*
- **AI traffic is small but converts:** ~0.25% of typical traffic (late-2025 figure); Ahrefs saw 0.5% of traffic
  give 12.1% of signups. Buyers shortlist in AI, then arrive via branded search, so protect your branded SERP;
  generic top-funnel paid search is weak, branded and competitor-name paid search still work. *(Ahrefs AEO;
  Simmonds — Dreamdata)*
- **Trust decides the click.** Users pick sources by brand trust plus answer fit, and validate high-stakes answers
  on Reddit, YouTube and Wikipedia. *(Indig — Marketing Meeting)*

### Content and distribution
- **Research → Create → Distribute → Optimize, then back to research.** Create with the 4 Es (Educate, Engage,
  Entertain, Empower: celebrate your customers). *(Simmonds)*
- **Creation is the cost, distribution is the return.** Atomise each asset: every chart becomes a LinkedIn post,
  short video, X thread, long YouTube walkthrough. Individuals beat company pages. *(Simmonds — Dreamdata)*
- **Reverse-engineer excellence:** sort a subreddit by Top (all time), rebuild a five-year-old hit for today, give
  it back to that community. Remix, don't steal. *(Simmonds)*
- **Hooks:** text = first 2–3 lines open then close a curiosity gap; video = credibility in ~8 seconds; generic AI
  visuals get tagged "slop". *(Simmonds)*
- **Community rules:** named employee accounts, claim the branded subreddit, ask mods before posting, no links until
  you have standing (Simmonds admits ~18 Reddit bans). Join Reddit threads that already rank in Google for your
  keywords; run Reddit-pixel retargeting for bottom-funnel deciders. *(Simmonds; Indig; Allsopp)*
- **YouTube for search hits, not viral hits:** keyword in title, creativity in thumbnail, keyword early in
  description and said aloud, chapters. *(Ahrefs AEO)*

### Travel E-E-A-T and conversion
- **Show E-E-A-T through entities:** named authors with strong About pages, first-hand photos and first-person
  writing, exhaustive destination coverage, growing branded search. Faceless generic or AI text is discounted.
  (note: E-E-A-T is a rater framework, not one score.) *(Travel Tractions)*
- **Target booking-intent formats:** "N-day <city> itinerary", "packages", "<activity> in <city>" beat "guide to
  <destination>" for volume and intent. *(Travel Tractions)*
- **Map pages to micro-moments:** dream → plan → book → experience, each with its own page type and CTA. (note:
  dreaming and planning have shifted toward AI assistants and TikTok/Instagram search.) *(LinkBuilding HQ)*
- **Freshness is trust:** closed venues and 404s erode rankings. Refresh high-value pages monthly or quarterly; full
  audit yearly. Refresh substance, never just the date. *(Travel Tractions; Ahrefs AEO)*
- **Conversion trust stack:** mobile speed, price breakdown and inclusions, visible reviews, rich visuals, several
  payment and contact options incl. WhatsApp, replies within ~30 min; ~2% enquiry benchmark. *(Travel Tractions;
  LinkBuilding HQ)*

---

## 3. Checklists

**Topic or keyword**
- [ ] Googled; 3 Cs recorded; intent matches the page type you can build.
- [ ] Traffic potential, business value 0–3, winnability scored; AI-answer filter applied.
- [ ] "Why do we deserve this?" answered with a concrete unique element.

**Page**
- [ ] BLUF sections, atomic descriptive H2s, entities named, FAQ with specific facts.
- [ ] Named author or reviewer; real photos; updated date reflecting a real change.
- [ ] Price, inclusions, reviews, cancellation, CTA for the micro-moment; WhatsApp option.
- [ ] Internal links in body (parent, siblings); schema; server-rendered; light on mobile.

**Programmatic template**
- [ ] Modifiers filtered by measured demand (and, for commerce, by available inventory).
- [ ] Data schema from the SERP; data quality checked before generation.
- [ ] Each page has data that changes the substance; no city-swap filler.
- [ ] Hub-and-spoke links; batch sitemaps; indexing rate watched before scaling.
- [ ] Conversions tracked per template; pruning rule scheduled.

**Technical and AI readiness**
- [ ] No stray noindex; robots.txt allows Googlebot and AI bots; canonicals and 301s set.
- [ ] Weekly audit: broken links, orphans, duplicates, redirect chains.
- [ ] GA4 AI channel regex (also catch `utm_source=chatgpt.com`); bot logs split training vs retrieval bots;
      "how did you hear"; Search Console's Generative AI report (AIO + AI Mode) checked monthly.
- [ ] Hallucinated URLs redirected; official brand FAQ live.
- [ ] Distribution: hypothesis written, asset atomised per channel, launch-year calendar, named people post.

---

## 4. Failure modes to hunt for

- Writing "ultimate guide to <destination>" pages that rank for nothing and sell nothing.
- Choosing by volume alone (ignoring zero-click and AI answers); page type that fights the SERP's intent.
- Mass city-swap or LLM-paraphrase pages; modifiers nobody searches; no pruning; templates judged by sessions.
- Leftover noindex after a migration; a JS-only SPA that ChatGPT cannot read; AI bots blocked by a CDN default.
- Bulk, bought or keyword-anchor links; shotgun "Hey there" outreach; Rob Liu's paid-visitors idea.
- Fake-date refreshes; stale prices, closed venues, 404s; Reddit spam; undisclosed paid listicle placements.
- Publish-and-forget; content treated as blog only; no Search Console or analytics baseline at the start.
- Buying, sentiment-conditioned or gated reviews (reviewer note: G2's paid conference reviews are history, not a
  template; the US FTC's 2024 review rule and Google's review policies prohibit these).

---

## 5. Where the teachers disagree, and how to resolve it

- **Ignore keyword difficulty vs respect it.** Rob Liu ignores KD at millions of pages; Diggity and Sam Oh filter on
  it. Resolve: at hundreds or thousands of pages, difficulty still matters; launch on low-KD families and expand as
  authority grows.
- **Google vs everywhere else.** Sam Oh centres Google; Simmonds says Google is a destination that keeps attention
  and argues for YouTube, Reddit, LinkedIn. Resolve: Google still sends ~210x more traffic than AI platforms
  combined (Ahrefs), so keep SEO as the base and use distribution to build the mentions AI rewards.
- **Directory first vs content first.** Indig says integrator-first then aggregator is often easier, because
  directory-first produces thin pages; Rob Liu and Diggity go straight to pSEO. Resolve: go aggregator only when
  each page has unique data and real demand, and validate on a small batch.
- **Paid listicles and press wires.** Indig and Toth say listicle placement works now; Dreamdata (Hedebrandt, with
  Simmonds) buys wires for co-occurrence. Notes flag shelf-life, disclosure, down-weighting, low link value.
  Resolve: earn inclusion first; anything paid is supplementary and disclosed (rel="sponsored").
- **AI-written content.** Simmonds says value beats authorship method; Travel Tractions says generic AI text is
  discounted. Resolve: AI drafts plus first-hand data, a named author and expert review; never unreviewed on money
  or safety topics.

---

## 6. Applying this to Trameter

Trameter is structurally an **aggregator**: Viator and RateHawk inventory plus GeoNames supply the entities, so SEO
belongs in product and engineering, with Sam orchestrating. Travellers are customers; bloggers and publishers are
partners. *(Indig)*

**Order of play (reviewer decision rule):** (1) technical and AI readiness plus measurement baseline; (2) Drive
Button partner acquisition, because partners' existing traffic and trust are the fastest route to bookings and
mentions; (3) a 50–200 page pilot of one programmatic family in underserved African cities, judged on bookings;
(4) data-led PR and creator mentions; (5) scale only the families that convert.

### 6.1 Programmatic destination and activity pages
1. **Entity map.** Country, region, city, neighbourhood, POI, activity type, operator, hotel, cuisine, transit
   terminal. Silo continent → country → region → city → activity/hotel from GeoNames admin1/admin2 codes, plus
   "nearby places" and "similar experiences" cross-links.
2. **Keyword grammar.** "<activity> in <city>", "things to do in <city> (for couples / families / on a budget)",
   "N-day <city> itinerary", "hotels near <landmark/airport>", "<A> to <B> ferry/bus", "day trips from <city>",
   "<city A> vs <city B>".
3. **Demand + inventory gate.** Publish a place only with measured demand *and* bookable inventory: a Lagos page
   with three tours beats 50k empty hamlet pages (ContactOut's 100M-page lesson). *(Rob Liu)*
4. **Pick launch families** with KD ≤ 20 and weak top-10 sites: underserved African and secondary cities, niche
   activity × city. Avoid "things to do in Paris". *(Diggity)*
5. **Match intent.** "Things to do in <city>" SERPs are listicles plus Google's own module, so serve them with
   editorial or partner content; "<city> food tour" leans to product and category pages, so serve it with
   programmatic activity pages. *(Sam Oh)*
6. **Schema from the SERP:** price, duration, rating, reviews, cancellation, meeting point, plus schema.org
   Product/Offer/AggregateRating, TouristAttraction, LodgingBusiness. (reviewer note: only some types earn rich
   results; Google limited FAQ rich results to authoritative gov/health sites in 2023, so FAQ markup is for
   machines, not SERP real estate.)
7. **Unique data per page (quality gate).** Viator descriptions are syndicated to thousands of sites, so supplier
   copy is never the unique part. Add: GTFS "how to get there", price ranges and seasonality from feeds,
   availability by month, cuisine tags, visa or passport access from the travel-access database, review summaries,
   local notes. Block a page from publishing if it lacks them.
8. **Experience layer.** Attach named local experts or Drive Button partner bloggers as authors or reviewers; embed
   their first-hand photos and tips. *(Travel Tractions)*
9. **Freshness as a built-in edge.** Feeds keep prices current: show "updated <date>" only on real change,
   auto-remove closed products and 301 them to the parent.
10. **Itineraries.** Assemble "N-day <city> itinerary" pages from Viator activities and GeoNames/GTFS logistics,
    then human-check them; build each around fan-out subtopics (where to stay, weather by month, transit passes,
    with kids, price ranges).
11. **Release and prune.** Batch release, watch indexing, measure bookings per template; after 3–6 months noindex
    zero-traffic pages or 301 them to the parent region.
12. **Close the loop.** Post-trip reviews and photos create fresh content and new comparison pages. *(Indig)*

### 6.2 AI search visibility plan
- **Week one** *(Ahrefs AEO)*: robots.txt audit for AI bots; confirm server-side rendering (critical if the site is
  a React SPA); GA4 AI channel; "how did you hear about us?" with AI options in the booking flow; refresh the top
  5–10 pages; brand-gap baseline; top 10 mention targets. (Reviewer add: open Search Console's Generative AI
  performance report for AIO/AI Mode clicks per page.)
- **Official facts page:** a specific Trameter FAQ (what it sells, supply partners, payment, cancellation and refund
  policy, support hours, numbers and dates) so models stop guessing.
- **Prompt map:** mine support chats, WhatsApp enquiries and partner calls with an LLM for real prompts ("safe solo
  trip for a Nigerian woman with a green passport", "weekend in Accra under ₦500k with kids"). Build persona ×
  destination × alternative pages: "Zanzibar tours for honeymooners", "Viator alternatives for African travellers",
  "Cape Town vs Zanzibar for Nigerians needing visas". *(Indig; Toth)*
- **Formats:** "best tours in <city>" listicles, X-vs-Y safaris, three-way comparisons that put Trameter next to
  Viator/GetYourGuide/Booking. *(Ahrefs; Toth)*
- **Mentions:** get named on high-RD travel listicles, in genuine Reddit travel threads (r/travel, r/solotravel,
  r/Nigeria, r/Africa, destination subs) via a named staff account, in African travel creators' YouTube videos
  (Riselist's creator network can supply them), and in Nigerian and African tech and travel press (TechCabal,
  Techpoint). Founders' LinkedIn beats the company page. *(Simmonds; Linehan)*
- **Data-led PR:** "most-booked experiences in West Africa 2026" or tour price stats by city; atomise into LinkedIn
  charts, X threads, WhatsApp Channel posts and Reels for a launch year; use the outdated-stat pitch with
  journalists. *(Indig; Simmonds; Sam Oh)*
- **Also:** brand frameworks ("Trameter Passport Ladder"); build AI-proof click tools (visa checker, trip-cost
  calculator, itinerary planner); share of voice monthly, competitors quarterly. *(Ahrefs AEO; Simmonds)*

### 6.3 Traveller acquisition and conversion
- Build a page-type map per micro-moment: dream (inspiration, partner blogs, Drive Button), plan (itineraries,
  transport, visa pages), book (activity/hotel pages), experience (mobile "things to do near me / today in <city>"
  from GeoNames proximity). *(LinkBuilding HQ)*
- Nigerian realities: click-to-WhatsApp CTAs, replies under 30 minutes; data-light pages; NGN and USD side by side;
  naira cards, bank transfer, USSD, Paystack/Flutterwave plus international cards; GBP for a Lagos office.
- Interview 10 travellers and 10 bloggers before scaling content *(Indig)*. Measure demand by video views too;
  dub creator content into French, Portuguese and Swahili. *(Simmonds)*

### 6.4 Drive Button: partner acquisition and keeping partners' traffic
- **Partner acquisition as value exchange.** Run a content gap on a blogger's site and offer Trameter data (prices,
  availability, ratings) for the "best X for Y" posts they lack. Use competitors' linkers and unlinked-mention lists
  as prospect lists. *(Sam Oh; Rob Liu)*
- **Partner-facing pages:** "monetisation tools for African travel bloggers", "Drive Button vs Stay22 / standard
  affiliate links", alternatives pages for bloggers leaving a weak affiliate tool. *(Simmonds; Toth)*
- **Protect partners' SEO:** booking links `rel="sponsored"`/nofollow; widgets light and fast, no crawlable
  duplicate links; the post keeps its listicle or guide intent fit. *(Sam Oh)*
- **Help them survive AI Overviews** (−58% CTR at #1 when an AIO shows): refresh posts substantively, add listicle
  and comparison formats, descriptive headings, key-takeaway and FAQ blocks (natural button slots), check robots and
  JS rendering, start YouTube. Pitch the button as part of a yearly content audit: live prices make the post
  fresher. *(Ahrefs AEO; Indig; Travel Tractions)*
- **Second growth loop:** more partner blogs → more "book via Trameter" links and mentions → branded search, bookings,
  data → better recommendations → more partners; offer repurposing help. *(Indig; Simmonds)*

---

## 7. Tereka (short)

Integrator early. Target calculator and planner keywords ("budget calculator Nigeria", "<salary> after tax Nigeria")
as AI-proof clicks; a small pSEO set ("cost of living in <Nigerian city>") only for modifiers with demand and real
derived numbers. Money is YMYL: named qualified author (Sam's FMVA), About page, data-handling policy, dated naira
facts so AI repeats accurate numbers, human review of every claim. Be present in Nairaland, r/Nigeria, X and
WhatsApp groups; run "empower" stories of real users; write "<competitor> alternative for NYSC corps members /
dollar-paid freelancers" pages. Landing pages must be fast on low-end Android. *(Ahrefs AEO; Travel Tractions;
Simmonds; Toth; LinkBuilding HQ)*

---

## Not covered by the sources, but know this (reviewer additions, late 2026)

Not from the videos; checked against public sources in December 2026. Re-verify before promising anything.
- **Booking is moving inside the assistants.** Expedia and Booking.com launched apps in ChatGPT (Oct 2025); OpenAI
  opened app submissions (Dec 2025). Google AI Mode added hotel booking for US users (Aug 2026; Booking.com,
  Expedia, Marriott, Hilton and others stay merchant of record); Google's UCP checkout protocol has a lodging
  waitlist. For Trameter: being cited is the near-term play; meanwhile keep inventory, prices and cancellation terms
  machine-readable (API or MCP server) so an agent integration is cheap later. Niche African inventory is where a
  small player can be the answer.
- **Ads inside AI answers.** ChatGPT has tested labelled ads since Feb 2026 on Free and Go plans (US, then UK,
  Mexico, Brazil, Japan, South Korea by Aug 2026); Google shows ads in AI Overviews and AI Mode. Not yet a Nigerian
  lever; organic citation is.
- **Measurement changed.** Search Console's Generative AI report (June 2026) gives AIO and AI Mode clicks,
  impressions and CTR. Google dropped the `num=100` parameter in Sept 2025, cutting reported impressions and rank
  tracker coverage: do not read that drop as lost demand. AI-visibility tools sample prompts: trend lines only.
- **Site-reputation abuse (2024 policy)** targets third-party pages hosted on a strong site to borrow its ranking.
  Drive Button stays a widget inside the blogger's own post; never ship Trameter-written pages onto partner domains.
- **Crawler control is a default now.** Since July 2025 Cloudflare blocks AI crawlers by default on new domains
  (with pay-per-crawl); check the setting for Trameter and partners behind Cloudflare.
- **Email is the owned channel AI cannot take.** Gmail and Yahoo (Feb 2024) and Microsoft Outlook (May 2025) require
  bulk senders to have SPF, DKIM, DMARC, one-click unsubscribe and a spam rate under 0.3%. In Nigeria pair email
  with opt-in WhatsApp (Meta moved WhatsApp Business to per-message pricing in July 2025; budget per template).
- **Social is a search engine.** Young travellers dream and plan in TikTok and Instagram search; captions, on-screen
  text and spoken keywords are the title tags. Riselist creator videos naming Trameter are reach and AI evidence.
- **Paid as a test bench.** Small Google (Performance Max, AI Max for Search) and Meta (Advantage+,
  click-to-WhatsApp) budgets test a page family's conversion before you generate thousands of pages.
- **Privacy.** Pixels and retargeting on Nigerian traffic fall under the NDPA 2023; EEA traffic needs Google
  Consent Mode v2. Load the privacy skill before adding a pixel.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Booking.com — owning the customer to escape Google's toll (2025).** Paying Google per booking is the OTA tax.
Booking Holdings reports its 2025 B2C direct mix in the mid-60% range, app room nights in the mid-50% range, and
marketing at 4.4% of gross bookings; Genius loyalty members have a "meaningfully higher" direct booking rate. It also calls LLMs
"new top-of-funnel entry points" and partners with OpenAI and Google. **Lesson:** measure direct and app share
from day one; for Trameter, WhatsApp opt-ins, accounts and Drive Button repeat users are the direct channel.
Source: [Booking Holdings Q4 2025 prepared remarks](https://s201.q4cdn.com/865305287/files/doc_financials/2025/q4/Q4-25-Prepared-Remarks-for-Website.pdf)

**Airbnb — brand and PR over paid search, then a partial return (2020–2026).** Cutting marketing during Covid
barely dented traffic; Airbnb made the cut permanent, said nearly 90% of traffic was direct, and credited over
half a million press articles a year. By 2026 filings show paid and search spend growing again (sales and
marketing 24% to 28% of revenue, 2024–2026). **Lesson:** earned media compounds, but "direct" partly reflects how
traffic is counted; keep a measured paid test budget. Sources: [Marketing Week](https://www.marketingweek.com/airbnb-cfo-performance-brand/),
[Skift 2026](https://skift.com/2026/08/17/airbnb-has-quietly-rebuilt-the-marketing-engine-it-was-famous-for-cutting/)

**Expedia — paid blogger links and a visibility crash (2014, failure).** After allegations that Expedia ran paid
links with travel bloggers, Searchmetrics showed about a 25% loss of Google visibility in January 2014, and shares
fell 5.9% in pre-market trading; the cause was never confirmed by Google. **Lesson:** this is the exact risk in
Drive Button: every partner booking link is `rel="sponsored"`, never a followed paid link.
Sources: [Search Engine Land](https://searchengineland.com/expedia-loses-25-of-their-search-visibility-in-google-possibly-over-unnatural-links-182113),
[Skift](https://skift.com/2014/01/21/did-google-spank-expedia-for-operating-a-paid-links-scheme-with-bloggers)

**Causal vs Exceljet — the AI "SEO heist" (2023, failure).** Causal generated AI articles on every topic in a
competitor's sitemap; estimated weekly traffic went from under 10k (May 2022) to over 600k (Oct 2023). After the
agency boasted publicly in Nov 2023, it fell to about 190k by mid-December (manual action suspected, unconfirmed).
**Lesson:** pages without unique data are rented traffic; Trameter's programmatic gate (demand + inventory + own
data) exists to avoid this. Source: [Business Insider](https://businessinsider.in/tech/news/inside-the-first-seo-heist-of-the-ai-era/amp_articleshow/106125062.cms)

**Nomadic Matt — a top travel blog after the helpful-content update (2024).** One of the best-known travel blogs
reported search traffic down 50%, with some peers near zero, while a forum-based site (Rick Steves) grew and Bing
traffic rose about 40%. He urged creators to diversify into video, social, podcasts and community. **Lesson:**
Drive Button partners' Google traffic is fragile; pitch the button with a refresh and multi-channel plan, and
recruit bloggers with owned audiences, not just rankings. Source: [Nomadic Matt](https://www.nomadicmatt.com/travel-blogs/ai-search-creators/)

**Travelstart (South Africa) — optimising for revenue, not bookings (2024).** Its Google Ads bid on booking counts
and could not see booking value. It switched to value-based bidding (ROAS) with Floodlight revenue tracking and
route-level campaigns (e.g. Johannesburg–Cape Town), reporting +50% revenue per booking and +27% revenue YoY
(Google-published case, so vendor-friendly). **Lesson:** judge templates and campaigns on booking value per page
family, not sessions or booking counts. Source: [Think with Google](https://business.google.com/en-all/think/measurement/performance-marketing-south-africa-ai-marketing-travelstart/)

**Duolingo — native TikTok over brand polish (2021–22).** A junior social hire ran the owl as a meme-native
character, and the account grew from about 50k followers (Sept 2021) to over 2 million (Jan 2022). **Lesson:**
on social search, fluency in the platform's native format beats production value; Riselist creators should own
Trameter's TikTok voice. Source: [Marketplace](https://www.marketplace.org/story/2022/01/17/the-creative-force-behind-a-viral-corporate-tiktok-account)

**Hopper — product-led instead of search ads (2023).** Skift reported Hopper does not list on search platforms or
pay per booking like Booking and Expedia, relying on its app and direct channels (while still unprofitable).
**Lesson:** a distinctive tool (price prediction) can be the acquisition channel; Trameter's visa checker and
trip-cost planner are its version. Source: [Skift](https://skift.com/2023/06/09/hoppers-rise-in-travel-comes-without-playing-the-search-engine-marketing-game)

---

## 8. Where to look in `references/`

| File | What it covers |
|---|---|
| `seo-a-oh-liu-diggity-matt-hq.md` | Sam Oh/Ahrefs full SEO course (keyword checklist, 3 Cs, on-page, link building, outreach email, technical basics); Rob Liu programmatic SEO at ContactOut scale (modifiers, data, indexing budget, pruning); Matt Diggity pSEO case study (KD filter, SERP-derived schema, sheet-to-WordPress, silos); Travel Tractions travel-agency SEO (E-E-A-T, itineraries, freshness, GBP, mobile, ~2% conversion); LinkBuilding HQ travel SEO (micro-moments, trust stack) |
| `seo-b-ahrefs-indig-simmonds.md` | Ahrefs AEO course (fan-out, platform citation sources, mention correlations, writing rules, AI bots, measurement); Kevin Indig on SEO in the AI era (trust, validation platforms, product pages) and on growth loops (integrator vs aggregator); Ross Simmonds ×2 on distribution (Research-Create-Distribute-Optimize, Reddit, YouTube, atomising, launch year); Ahrefs expert GEO panel (prompt mining, YouTube, persona comparisons, "deserve to be cited") |
| `INDEX.md` | Every video with line numbers |
