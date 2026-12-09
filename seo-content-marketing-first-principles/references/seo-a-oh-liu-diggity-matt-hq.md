# seo-a — cross-cutting principles

1. **The SERP is the spec.** Google the query and read the top results' content Type, Format and Angle before writing or templating anything. Never rank a product page for an informational SERP, or the reverse. [Ahrefs/Sam Oh; Diggity derives the pSEO data schema from the top result]
2. **Choose topics by traffic potential × business value × winnability, not volume.** Score business value 0–3. Discount for zero-click and AI answers. [Ahrefs; Rob Liu: check conversion before volume]
3. **Pick fights you can win.** Compete where your DR is near at least one top-10 page, where top pages miss the intent, or where your topical authority is stronger: a niche site beats giants. [Ahrefs; Diggity's KD ≤ 20 + low-DR SERP filter]
4. **Programmatic SEO = head term + modifier × a dataset × one template.** It works only when each page carries data competitors lack: derived metrics, not swapped city names. [Rob Liu; Diggity]
5. **Publish only modifiers with real demand.** ContactOut's 100M random-name pages never indexed; demand-filtered pages did. Indexing is a budget earned by authority and spent on quality. [Rob Liu]
6. **Prune ruthlessly.** About 70% of pSEO pages got zero traffic; noindex or 301 them, and judge templates by conversions, not sessions. [Rob Liu]
7. **Hub-and-spoke internal linking plus sitemaps is the indexing engine at scale.** Parent hubs link down, children link up, and siblings cross-link. [Diggity; Rob Liu; Ahrefs site structure]
8. **Depth means solving the query, not word count.** No keyword stuffing, no density targets, no minimum lengths. A page ranks for around 1,000 related keywords, so optimise for the topic. [Ahrefs]
9. **Links come from relationships and value exchange.** Use sniper-style personalised outreach structured as subject → why them → why you (proof) → ask + value → conversation opener. Offer outdated-stat fixes, unique data and unlinked-mention reclamation. Never buy bulk links. [Ahrefs; Rob Liu; Travel Tractions]
10. **Relevance beats raw authority for links.** A local journalist, a hotel partner page or a niche travel blogger often beats a $3–5k tier-1 press placement. [Ahrefs link-quality attributes; Travel Tractions]
11. **Data pages are link magnets.** Original or aggregated data (comparisons, stats) earns citations organically; Diggity's client got around 800 referring domains from about 500 pages. [Diggity; Ahrefs SEO-stats outreach]
12. **E-E-A-T is shown through entities.** Use named authors, first-hand media, exhaustive topical coverage and growing branded search. Faceless generic or AI text is discounted. [Travel Tractions]
13. **Freshness is trust in travel.** Closed venues and 404s erode rankings. Audit at least yearly and refresh high-value pages monthly or quarterly. [Travel Tractions]
14. **Target booking-intent formats.** "N-day <city> itinerary", "packages" and "<activity> in <city>" beat "guide to <destination>". [Travel Tractions]
15. **Map content to the travel micro-moments: dream → plan → book → experience.** Each moment needs its own page type and CTA. [LinkBuilding HQ]
16. **The conversion trust stack:** mobile speed (Google indexes mobile-first), transparent price breakdowns, reviews, rich visuals, several payment and contact options (WhatsApp included), and replies within 30 minutes. Benchmark: ~2% conversion for travel enquiries. [Travel Tractions; LinkBuilding HQ]
17. **Technical hygiene protects everything.** Check for leftover noindex after migrations, robots.txt Disallow mistakes, missing canonicals or redirects, and orphan pages. Run weekly automated audits. [Ahrefs]
18. **Scaled thin content is now a policy violation, not just a weak tactic.** Google's 2024 scaled-content-abuse and doorway policies target city-swap and LLM-rewrite pages. Uniqueness must be substantive. [note on Rob Liu and Diggity]

**For Trameter, in one paragraph:** Build demand-filtered "<activity> in <city>", "things to do in <city>", "N-day <city> itinerary", "hotels near <landmark>" and "<A> to <B> transport" families. Draw the modifiers from GeoNames, filtered by search demand and bookable Viator/RateHawk inventory. Make each page unique with derived data: GTFS logistics, price and seasonality ranges, cuisine tags, visa access. Wire them in a GeoNames admin hierarchy of hubs. Attach partner bloggers as the experience layer (E-E-A-T), and use original data pages to earn links and recruit Drive Button partners. Prune zero-traffic pages and measure bookings per template.

---

## Sam Oh (Ahrefs) — Complete SEO Course for Beginners: Learn to Rank #1 in Google (https://www.youtube.com/watch?v=xsVTqzratPs)
**Core idea in one line: pick topics by traffic potential x business value x winnability, match the intent Google already shows, then earn relevant links through relationships, and keep the site crawlable.**

- **Mental models / first principles**
  - A search engine is a library of copied pages: crawlers start from seed URLs, follow links, store pages in an index; a ranking algorithm (hundreds of signals, 500–600 tweaks a year) orders results. If you are not crawlable/indexable, nothing else matters.
  - Why SEO over other channels: traffic is free per click, it is steady (demand for a query is roughly constant month to month, unlike social/email spikes that fade), and it reaches people at the moment they are actively looking.
  - Three fundamental ranking levers: backlinks (votes from other sites; Ahrefs found clear correlation between unique referring domains and organic traffic), search intent (Google already reveals what it thinks searchers want via the current top 10), and content depth (cover the subtopics a searcher needs; depth is not length).
  - A top page ranks for ~1,000 other keywords on average (Ahrefs study of 3M keywords), so you are optimising for a topic, not a string.
  - Link building redefined: building relationships with relevant site owners who will link because your content improves theirs — relationships, relevance, value exchange.

- **Mechanisms**
  - Keyword checklist (5 points): search volume; traffic potential (what the #1 page actually gets across all its keywords; volume misleads e.g. "kilometers to miles" ~478k/mo but ~80% zero-click because of Google's calculator); business potential scored 0–3 (3 = product is the natural answer, 2 = can recommend product inside content, 1 = relevant audience only, 0 = skip); can you match intent; can you rank.
  - The 3 Cs of intent from the SERP: content Type (blog, video, product, category, landing/tool), Format (how-to, listicle, opinion, tool), Angle (hook such as freshness/current year, "for beginners", "deals"). Mixed SERPs (category pages + listicles) need a judgement call; a video in results means a second slot is available via YouTube.
  - Idea generation: seed keywords → phrase-match report → volume filter (e.g. ≥300/mo) → modifiers as intent filters ("best/top/vs/review" = commercial listicles; "how/what/why/guide" = informational). Use broad seeds with modifier filters. Then mine organic competitors' top pages (traffic share by domain) to find keywords that never contain your seeds.
  - Ranking-difficulty self-check: do some top pages fail intent (a weakness signal, e.g. broad pages ranking for a narrow need like "...for small cars")? Can I get more quality referring domains than them? Is my DR in a similar range to at least one top page? Am I as topically authoritative (a DR42 plumbing site outranks giants for "how to unclog a toilet")? More yeses = better odds.
  - Writing the page: open the top 3 pages that match the dominant intent (exclude outliers), note common subtopics, structure and audience level; run a page-level content gap (keywords ≥2 of 3 competitors rank for) to find subtopics and audience language.
  - On-page: keyword in title when natural (variant fine); short descriptive slug; meta description for CTR only (Google rewrote ~63% in a 192k-page study); internal links to/from related pages (find via `site:domain topic`); images: descriptive filename, alt text, compression; readability (short paragraphs, descriptive subheads, ~grade-6 reading level); OG tags; schema for rich results.
  - Links: create (directories, comments, profiles — easy, weak), buy (~$353 average in their 250-site survey; against guidelines, penalty risk), earn (outreach, being a journalist source, organic). Quality attributes: relevance (page and domain), authority (PageRank flows; fewer outbound links on a strong page = more passed), anchor text (natural mix; keyword-rich anchors at scale = link scheme), rel (nofollow/ugc/sponsored are hints since 2019; prefer followed), placement (editorial in-body > footer).
  - Process: prospect (wide, messy list) → vet (visit, check relevance and a healthy organic-traffic curve; a cliff suggests a penalty) → outreach. Find ~10x as many vetted targets as posts you can write.
  - Tactics: journalist-source platforms (reply fast, keep it short, lead with credentials, prefer requests seeking multiple sources, follow instructions; filter emails); guest posting (find via `intitle:"write for us" + niche`, or a content database filtered by DR 10–30 for beginners, sorted by number of authors); skyscraper (improve a heavily linked piece, pitch its linkers).
  - Outreach email anatomy: subject (accurate + curiosity, e.g. "New data: ..."), intro (why you are writing to them specifically), qualification/justification (why you, with proof), pitch (ask + value proposition for them), one-line conversation opener. Example: an outdated-stat pitch ("that 93% stat is 14 years old; newer data says 68%") won 27 links without directly asking.
  - Technical basics: watch for leftover `noindex` after a redesign/migration; robots.txt (`User-agent`, `Disallow`; one per subdomain; `Disallow: /` blocks everything); XML sitemaps (submit in Search Console, reference in robots.txt); 301 redirects to consolidate old/duplicate URLs; canonical tags (a hint Google may override, e.g. it prefers HTTPS); logical hierarchy with internal links; caching and image compression; weekly automated audits for broken internal links, orphan pages, duplicates, redirect chains.

- **Decisions & trade-offs**
  - Search volume vs traffic potential: prioritise traffic potential; a low-volume keyword can be worth it if the topic page captures many long-tail variants, and vice versa (e.g. "keyword cannibalization" 150 volume but <100 traffic potential).
  - Content you cannot sell from (business value 1) still builds topical authority and internal-link sources, but comes last.
  - Shotgun vs sniper outreach: sniper (tight criteria, personalised) — shotgun burns relationships and yields junk links.
  - Ask for the link now vs start a relationship: often a no-ask "thank you / I featured you" email earns recognition that pays off later.
  - Only do outreach for your best, genuinely link-worthy assets; commodity explainers rarely earn links.

- **Rules of thumb / checklist**
  - Google the keyword first; never decide on metrics alone.
  - Depth = fully solving the query (a 185-word page can win "how to turn off iPhone 12"; a 628-word tool page gets ~130k visits/mo).
  - No exact-match stuffing, no keyword-count targets, no minimum word counts.
  - Compete where your DR is in range of at least one top-10 page, or where you have stronger topical authority.
  - After any redesign/migration: check noindex, robots.txt, redirects, canonicals.

- **Failure modes & gotchas**
  - Agency migrates a dev site and leaves `noindex` on → site drops out of Google.
  - Ranking a product page for an informational SERP (or a blog post for a shopping SERP) fails regardless of quality.
  - Templated mass outreach with "Hey there", no proofreading and three follow-ups in 30 minutes produced two irrelevant links and zero traffic.
  - Linking from/guest posting on sites with a traffic cliff can associate you with a penalised domain.
  - (note: this course is from about 2020–21. HARO became Connectively (2023), was shut down in late 2024, and was later relaunched under Featured.com. Today's journalist-source options include Qwoted, Featured, Source of Sources and HARO in its relaunched form. Rel attributes, canonical and noindex guidance are still valid. It predates AI Overviews/AI Mode, which have since cut click-through on informational queries a lot, so "traffic potential" must now discount for zero-click and AI answers. The page-speed advice is now framed as Core Web Vitals, with INP replacing FID in 2024.)

- **Relevance to Sam**
  - Trameter: run every destination/activity keyword through the 3 Cs. "Things to do in Lisbon" SERPs are listicles/guides plus Google's own things-to-do module, while "Lisbon food tour" leans to Viator/GetYourGuide product/category pages. Programmatic activity pages should target the second kind; editorial guides (or partners' blogs) target the first. Score business potential 3 = bookable activity/hotel query, 2 = "best X in Y" where Drive-Button-style booking cards fit, 1 = "is Lagos safe / visa for Z".
  - Topical authority beats DR: a Trameter subsection focused on one region (e.g. West Africa experiences, where OTAs are thin) can outrank big OTAs sooner than going broad.
  - Content-gap and "missing subtopics" pitches are a ready-made Drive Button partner-acquisition hook: show a travel blogger which "best X for Y" posts they lack and offer Trameter data (prices, availability, ratings from Viator/RateHawk) — a value exchange, like the golf-balls pitch.
  - Original data (e.g. aggregated tour price or availability stats by city from supplier feeds) is the best link bait for travel journalists and bloggers; the outdated-stat pitch pattern works for them.
  - Partner blogs: Drive Button pages must keep their intent fit (listicle/guide). Injected widgets should not bloat speed or create crawlable duplicate links; booking links should be `rel="sponsored"`/nofollow to keep partners safe.
  - Technical: programmatic pages need sitemaps, canonicals and noindex hygiene from day one.
  - Tereka: target informational Nigerian money queries ("how to budget salary in Nigeria") with business value 2 where the planner is the natural tool; a free calculator/tool page can rank with few words.

## Rob Liu (Athena VC / ContactOut) — How to Get $1 Million Web Traffic per Month Using Programmatic SEO (https://www.youtube.com/watch?v=fHkXF9VdXTU)
**Core idea in one line: programmatic SEO is head-term x modifier pages built from a proprietary or bought dataset, made unique with derived analysis. Only pages for modifiers people actually search get indexed and earn traffic, so prune the rest.**

- **Mental models / first principles**
  - The keyword = key term + modifier (ContactOut: "<person> email"; Canva: "<type> templates"; Airbnb: "vacation rentals <place>"). One template x a long list of real modifiers = millions of pages.
  - Check conversion before volume: Airbnb reportedly does not chase "New York hotels" because it converts poorly for them. Volume without buying intent is vanity (e.g. "Katy Perry email" draws traffic but does not convert for a B2B tool).
  - At millions of pages, per-keyword difficulty matters less: you will not win head terms (sites with millions of pages rarely rank for "email finder"; RocketReach buys ads), so play breadth on the long tail. For a site of hundreds or a few thousand pages, difficulty still matters.
  - Uniqueness and value are not optional: duplicated/scraped pages either do not rank, or rank and then bounce users back to Google, which drops them.
  - Indexing is a budget earned through authority (links, domain age, user engagement signals) and spent on page quality. The more low-value pages you have indexed, the harder new pages are to get in.

- **Mechanisms**
  - Modifier discovery: (1) generate candidates combinatorially (e.g. top ~100k first names x top ~100k last names), then run them through a keyword tool for volume; (2) scrape popularity proxies (LinkedIn follower counts); (3) look at which pages on big directories/social networks get the most organic traffic (Ahrefs top pages on LinkedIn, Crunchbase, Indeed, White Pages, Yelp etc.); (4) copy competitors' modifiers.
  - Use a tool's "phrase match" volume (all keywords containing the key term) rather than Google Keyword Planner's exact-term number. ContactOut: "email" ~37M/mo, Canva "template" ~17M/mo.
  - Data acquisition: buy pre-scraped datasets (Bright Data, Coresignal, Zyte-style vendors; a few thousand to six figures), commission custom scrapes, or use open data (Kaggle, WHOIS, flight data, court/medical/voter records).
  - Make pages unique with derived data, not reworded scrapes: LLM-written summaries of a profile; personality/skill scores; salary estimates by title/location/company; org charts inferred from titles (ZoomInfo); tech-stack inferred from job ads. Example of transformation: turn podcast/YouTube transcripts into articles with an LLM, then have a human review them.
  - Indexing: submit sitemaps in large batches (they did ~0.5–1M at a time; ~7.8M indexed); hub/directory pages linking to every leaf; related-entity cross-links between leaves; external backlinks as the main driver.
  - Link building at scale: an offshore outreach team (Philippines/Eastern Europe/South Africa, ~$600–1,000/month each; 4 people), trained on Ahrefs/Backlinko material, target ~10 links/person/month, ~50 personalised emails/day, tracked in a sheet (~800 links over years). Tactics: competitors' linkers, free product for reviews, brand-mention reclamation (unlinked mentions), cross-promotion swaps (only with real sites that get traffic, not PBNs).
  - Monitoring: about 70%+ of released pages got zero traffic. Use analytics and server logs to find dead pages, then noindex them or 301 them to new candidates to save index budget. Track signup/paid conversion per keyword cluster and keep refining modifiers toward buying intent.

- **Decisions & trade-offs**
  - Breadth (millions of pages, ignore KD) vs depth (fewer pages, care about KD): it depends on your scale and authority.
  - Buying data (fast, costly, licence/legal risk) vs scraping yourself (cheap, slow, brittle).
  - LLM rewriting is cheap scale but needs human review and real added value. Pure paraphrase is not uniqueness.
  - Link swaps: pragmatic, and he thinks direct reciprocal links are mostly fine. Risk rises if partners are link networks.

- **Rules of thumb / checklist**
  - Release in batches and only for modifiers with measured search demand; watch the indexing rate before scaling up.
  - Every leaf page must be reachable via internal hubs and appear in sitemaps.
  - Add at least one data element per page that no competitor has.
  - Measure conversion per page type, not just sessions; prune quarterly.

- **Failure modes & gotchas**
  - Incident: after ~1M pages indexed well, they released ~100M pages of random names, and essentially none got indexed. Fix: restrict to modifiers with search volume (famous people, popular companies, "McKinsey email pattern") so the indexing rate recovered.
  - High traffic, low revenue pages (celebrity emails) inflate vanity metrics.
  - He floats paying micro-workers to visit and bookmark pages to aid indexing. He admits it is unproven. (note: treat that as a manipulative signal; don't do it. It is also unlikely to work.)
  - (note: Google's March 2024 core update and "scaled content abuse" spam policy target mass-generated pages with little value, AI-written or not. Thin LLM rewrites of transcripts or scraped profiles are now high-risk, and publishing derivative articles from others' transcripts raises copyright issues. Scraping LinkedIn and personal contact data also raises privacy and ToS issues. Treat the ContactOut model as a case study, not a template, especially under GDPR/NDPA.)

- **Relevance to Sam**
  - Trameter's pSEO keyword grammar maps directly: "things to do in <city>", "<activity> in <city>" (food tour, safari, boat trip), "hotels near <landmark/station/airport>", "<city> to <city> ferry/bus", "day trips from <city>". GeoNames gives the modifier universe (millions of places). Viator/RateHawk inventory and GeoNames population or feature class are the demand filter. Only publish places that have (a) search demand and (b) bookable inventory. A Lagos page with 3 tours beats 50k empty hamlet pages. This is ContactOut's 100M-page lesson applied to travel.
  - Uniqueness through derived data Sam already has: distance and transit from GTFS terminals ("how to get there"), price ranges and seasonality from supplier feeds, cuisine categorisation for food experiences, visa or passport access from the travel-access database, review-aggregate summaries. This is the "personality graph and salary estimate" equivalent, and it is defensible against Viator's own pages.
  - Hub-and-spoke internal linking: country → region → city → activity type → product, plus "nearby places / similar experiences" cross-links (his related-people widget).
  - Measure bookings per template, not sessions. Prune zero-traffic place pages after 3–6 months with noindex, or a 301 to the parent region.
  - Partner acquisition for Drive Button: his "brand-mention reclamation" and "competitors' linkers" lists double as prospect lists of travel bloggers who already write about destinations Trameter serves. A Lagos-based outreach team is cost-competitive with his Philippines model.
  - Tereka: a modest pSEO play ("<salary amount> budget breakdown Nigeria", "cost of living in <Nigerian city>") with derived numbers, only for modifiers with demand.

## Matt Diggity (The Search Initiative) — Programmatic SEO: Step-by-Step Case Study (https://www.youtube.com/watch?v=4DgWUgtZGqQ)
**Core idea in one line: find a low-difficulty head-term + modifier keyword set, learn the data fields the SERP expects, build one template fed by a dataset, and wire hubs/silos and sitemaps so all pages get crawled.**

- **Mental models / first principles**
  - pSEO = traditional SEO's goal (lots of useful pages matching intent), reached faster by generating pages from a template and a dataset; uniqueness comes from the data, not from writers.
  - Case: a B2B supply-chain software client (~$4k/month plans) ranked only for its brand name. One programmatic build gave ~500 pages, top-10 keywords went from 0 to ~1,900, sessions rose ~37–40%, and ~800 referring domains came in organically (including high-DR tech domains). Data pages attract citations.
  - Proven pSEO patterns: Realtor.com (~19k "houses for sale in <city>"), NerdWallet cost-of-living city-vs-city comparisons, Nomad List city data pages, Zapier integration pages, Wise currency conversion (~44k pages, ~8M visits/mo per Ahrefs), G2 "A vs B", TripAdvisor "best hotels in <place>".
  - Pros: scale, fast topical authority (cover every entity in a category), link magnet. Cons: complex templates need a developer; garbage in, garbage out; automation misses nuanced, hand-tuned opportunities (custom internal links, per-page angles).

- **Mechanisms**
  - Keyword set: in a keyword tool, query the head term (e.g. "vegan restaurant"), filter KD ≤ 20 and SERPs where low-DR (~30) sites rank → reveals a family like "best vegan restaurants in <city>". Head term = constant part; modifier = variable part; secondary modifiers narrow to audiences ("things to do in Chicago for couples").
  - Intent → data schema: Google the top result and list the fields it shows (for restaurants: name, address, phone, URL, short description). Those fields become your data requirements.
  - Data sources: Google Dataset Search, Kaggle (judge quality by downloads/usability score), data.gov (~300k datasets).
  - No-code build: Google Sheet with tabs for keyword data (volumes), raw dataset, and output (slug, title tag, H1, meta description, body). Body sentences are assembled by spreadsheet formulas (an LLM writes the formulas). Import into WordPress with WP All Import to create one post per row from a template.
  - Make it rank-ready: add enough template copy and graphics, pull in third-party review feeds, and inject as much per-row unique data as possible (his "movers in Brighton vs Bristol" example differs only in city name — he shows it ranks, but that's the floor, not the goal).
  - Internal linking matters more than in hand-built SEO: silo by hierarchy (continent hub → country pages, children link up to parent), built programmatically; auto-generated XML sitemap (Rank Math) submitted in Search Console.

- **Decisions & trade-offs**
  - Simple sheet + plugin (cheap, fast, shallow pages) vs custom dev build (G2-style comparisons, richer UX, costlier).
  - Low-KD keyword families first, so automation can win without heavy links; expand to harder families after authority builds.
  - Template sameness vs uniqueness: the more fields vary per page, the safer and better it ranks.

- **Rules of thumb / checklist**
  - Validate a family: ≥ dozens of modifiers, low KD, weak sites in the top 10, consistent SERP intent across modifiers.
  - Build data schema from the SERP before buying or scraping data.
  - Every generated page: unique slug, title, H1, meta from keyword; parent hub link; listed in sitemap.
  - Check data quality before generating; one bad column multiplies into thousands of bad pages.

- **Failure modes & gotchas**
  - Bad data → thousands of wrong or embarrassing pages at once.
  - Over-automation hides hand-tunable wins.
  - (note: his "life expectancy" demo pages are deliberately thin. Since the 2024 core and spam updates, city-name-swap pages with filler and a review widget risk "scaled content abuse" or doorway-page classification. Doorway pages, meaning near-identical pages per city that funnel to one destination, are an explicit Google spam policy, so per-page data must change the substance. Also, "~800 free links" is a best-case story from an agency selling services; do not assume it's typical.)

- **Relevance to Sam**
  - His travel example is literally Trameter's grammar: "things to do in <city> (for couples/families/on a budget)", plus "best hotels in <place>" (TripAdvisor). Use his KD ≤ 20 + low-DR-SERP filter to pick which Trameter page families to launch first. Likely winners: underserved African and secondary cities, and niche activity × city combinations. Avoid "things to do in Paris", where TripAdvisor/Viator/Lonely Planet dominate.
  - Derive the page schema from the SERP: for "<activity> in <city>" Google shows price, duration, rating, reviews, cancellation policy, meeting point. Viator/RateHawk feeds supply these, and GeoNames/GTFS add location context. Add schema.org (Product/Offer/AggregateRating, TouristAttraction, LodgingBusiness) so rich results surface.
  - Silo structure: continent → country → region → city → activity/hotel pages, built from the GeoNames admin hierarchy (admin1/admin2 codes). He calls this the single most important lever at scale.
  - A NerdWallet-style "<city A> vs <city B>" or Nomad List-style city data page (cost, safety, visa from the travel-access DB, transit) is a link magnet for bloggers. Drive Button partners can then embed or cite it.
  - Do not ship thin city-swap pages; a doorway-page penalty on the main domain would hurt the brand partners see.
  - Tereka: "cost of living in <Nigerian city>" or "<salary> after tax Nigeria" data pages via the same sheet-to-CMS pipeline.

## Matt (Travel Tractions) — SEO for Travel Agencies: The Complete 2026 Strategy to Get Direct Bookings (https://www.youtube.com/watch?v=0jhv-HgOPEk)
**Core idea in one line: travel sites win by proving E-E-A-T with first-hand media and named experts, targeting bookable-intent keywords (itineraries/packages, not "guides"), and turning traffic into fast, multi-channel enquiries.**

- **Mental models / first principles**
  - In 2026, search is spread across Google, AI answer engines and social: social content is indexed and people search through scrolling, so "SEO" now means being visible wherever travel is researched.
  - E-E-A-T as the operating model. Experience: first-hand photos/video and first-person writing. Expertise: exhaustive coverage of a destination (weather, packing, sights, hotels, activities). Authority: being the entity people seek out, shown by growing branded search. Trust: endorsements and links from reputable, relevant sites.
  - Content should be attached to an entity: a named author (founder, sales agent, editor) with a strong About page, so Google and answer engines can attribute the knowledge. Faceless generic and AI text is discounted.
  - Branded search volume is a signal of authority: you want people searching for you, not only finding you by keywords.
  - Freshness is trust: travel content decays (post-COVID closures, dead restaurants, 404s). Stale facts read as untrustworthy to users and algorithms.

- **Mechanisms**
  - Keyword choice: queries are getting longer and more specific. Write about your USPs (luxury, affordability, response speed) in many phrasings. Map distinct pages to distinct commercial terms ("luxury <destination> holiday" vs "package" vs "tour").
  - Itineraries over guides: "guide to Costa Rica" has little volume and no buying intent; "3-day / 7-day / 2-week Costa Rica itinerary" has much more volume and closer intent; "packages" are strong commercial terms for agencies.
  - Content upkeep: monthly or quarterly refreshes; a full content audit at least yearly (worst case every 3 years). Re-iterating a page (re-doing the experience, adding new angles) improves quality.
  - Local SEO: a Google Business Profile with the right category (travel agency / tour operator) and keywords in the description. Website semantics feed the profile's understanding. GBP posts are not worth the time. Review count is the key lever: benchmark the review counts of competitors in the map pack for your keywords; keywords inside reviews help a bit.
  - Mobile: more than 30% of bookings (and most research) happen on mobile. Google indexes mobile-first, so text hidden on mobile is invisible to it. Walk your own booking funnel on a phone, keep the price visible, avoid 5–10 MB images.
  - Links: top-tier newspaper placements cost roughly $3–5k and moved the needle less than local or partner links. Better: hotel partner pages, local journalists covering the area, local city guides, travel bloggers and influencers you host on trips. Never buy bulk Fiverr links; his agency often has to clean up after them.
  - Blog assets: itineraries, packing lists, weather, maps, city tours, all mixing images, video and text for different learning styles.
  - Measurement: set up GA goals/events and a domain-level Search Console property. Use GSC queries/impressions for keyword research and to find underperforming or quickly-bounced pages to fix.
  - Conversion: ~2% enquiry/booking conversion is a decent benchmark for agency/tour sites. Choose form length by lead quality: a long qualifying form vs a quick chat/chatbot. Reply within ~30 minutes or lose the booking. Offer WhatsApp, email and call prominently; clear, working CTAs.

- **Decisions & trade-offs**
  - Long qualifying form (fewer, better leads) vs instant chat (more volume, faster). Pick based on sales capacity.
  - Expensive tier-1 press vs local and partner links: the second gives more ROI per dollar.
  - Breadth of destination knowledge (expertise) vs commercial pages: you need both. Informational content builds the entity, and commercial pages capture bookings.

- **Rules of thumb / checklist**
  - Every article has a named, credible author and original media.
  - Prefer "X-day itinerary", "packages", "tours" keywords over "guide".
  - Audit content yearly; fix 404s and closed venues.
  - GBP: correct category, keyworded description, a review-request habit. Beat competitors' review counts.
  - Test the mobile booking path monthly.
  - Target ~2% conversion and <30-minute response times.

- **Failure modes & gotchas**
  - Agencies writing "ultimate guide" content that ranks for nothing and sells nothing.
  - Outdated listings and broken pages eroding trust.
  - Clients starting campaigns with no Search Console/Analytics, so there is no baseline.
  - Cheap bulk links that need costly cleanup.
  - (note: "bounce back to Google hurts rankings" is plausible — Google's leaked docs and the DOJ trial showed click/NavBoost signals exist — but "bounce rate" as a GA metric is not a direct ranking factor. GA4 replaced bounce with engagement rate. Also, Google does not use "E-E-A-T" as a single algorithm score; it is a quality-rater framework that the signals approximate. He also mentions paying to get onto sites, which is fine only with rel="sponsored" disclosure.)

- **Relevance to Sam**
  - Trameter: build E-E-A-T on programmatic pages by attaching named local experts or partner bloggers as authors or reviewers of city and activity pages, and by embedding partner bloggers' first-hand photos and tips. The Drive Button network is an E-E-A-T asset: bloggers provide experience, and Trameter provides inventory and structured data.
  - Keyword family priority for Trameter: "<N>-day <city> itinerary" pages, which can be programmatically assembled from Viator activities and GeoNames/GTFS logistics, and then human-checked. These beat "guide to <city>" for both volume and intent, and give natural Drive Button insertion points on partner blogs.
  - Freshness is a structural advantage: supplier feeds mean prices and availability are always current. Show "updated <date>", auto-remove closed products and 301 them, avoiding the decay he describes.
  - Branded search for Trameter will be tiny at first. Partner bloggers mentioning "book via Trameter" builds both brand queries and links.
  - Nigerian lens: WhatsApp-first enquiry CTAs and click-to-WhatsApp, fast mobile pages that are light on data cost (no heavy images or video autoplay), naira pricing, and a GBP for Trameter's Lagos office if it serves local travellers. Response time under 30 minutes on WhatsApp matters a lot in Nigeria.
  - Partner blogs: advise Drive Button bloggers on a yearly content audit. Sell the Drive Button as part of the fix, since a refreshed post with live bookable cards and current prices is fresher content.
  - Tereka: author entity matters for YMYL (money) topics. Content should carry a named, qualified author (Sam's FMVA credential) and an About page.

## LinkBuilding HQ — Travel SEO | How to Do SEO for Travel Websites (https://www.youtube.com/watch?v=rYezfucKPz4)
**Core idea in one line: travel intent is huge and fragmented, so win on relevance to a specific moment (dream, plan, book, experience) and remove purchase anxiety with speed, transparency, reviews and visuals.** (A short stylised video, about 6k characters, with thin substance. Notes are scaled down accordingly.)

- **Mental models / first principles**
  - Travel intent is very broad (road trips, solo, family, camping/glamping, hiking, staycations...), so almost anything travel-related competes with you. Differentiation must come from relevance to a narrow segment and moment, not from covering "travel".
  - The traveller's core fear is a costly bad experience and clickbait they cannot tell apart from real offers. SEO pages must reduce uncertainty about what they will get and what it costs.
  - Google's travel "micro-moments" framework: four phases — dreaming, planning, booking, experiencing (in-trip "what's next nearby"). Map content and page types to each.

- **Mechanisms**
  - Technical/UX trust stack: fast load, mobile-first (everything happens on thumbs), schema markup, several payment options, transparent cost breakdowns (what's included), and visible reviews (no reviews = suspicion).
  - Reviews: work actively to get them (incentives, follow-ups, appreciation campaigns) and make leaving one effortless.
  - Visuals: video, photos, diagrams, charts, maps. They let the user picture themselves there, which drives conversion.
  - On-page basics: strong titles/headings, meta descriptions for CTR, descriptive image filenames and alt text, internal and outbound links. Intensive keyword research, continuous content.
  - Off-page: backlinks as votes and referral traffic. Influencer programmes (free trips, reviews, paid deals) are called the most important digital-travel lever "if done right".

- **Decisions & trade-offs**
  - Which micro-moment to own: dreaming content (inspiration, high volume, low intent) vs booking pages (low volume, high intent) vs in-trip (mobile, local, "near me"). Each needs a different page type.
  - Influencer spend is worthwhile only with audience fit. (It gives no detail on vetting.)

- **Rules of thumb / checklist**
  - Every bookable page: price breakdown, inclusions, reviews, rich media, multiple payment methods, mobile speed, schema.
  - Make review collection a system, not a favour.
  - (note: Google's "150 micro-moments a day" figure and the micro-moments framing date from around 2015–2017 Think with Google material. The four-phase model still works, but in late 2026 the dreaming and planning phases have shifted a lot toward AI assistants, TikTok/Instagram search and AI Overviews. Incentivised reviews must follow platform rules: Google and FTC rules forbid buying positive reviews or gating, and Trustpilot/Tripadvisor have their own policies.)

- **Relevance to Sam**
  - Trameter: build a page-type map to the four moments. Dreaming = destination/inspiration pages and partner blog posts, which is where the Drive Button lives. Planning = itineraries, "<city> to <city>" transport (GTFS), visa/passport pages. Booking = activity/hotel product pages with Viator/RateHawk prices, inclusions, cancellation terms and review aggregates. Experiencing = mobile "things to do near me / today in <city>" pages using GeoNames proximity.
  - The Drive Button's job is to turn a dreaming-moment pageview into a booking-moment click. Its cards should show exactly the trust elements listed here: price, what's included, rating/review count, image.
  - Nigerian lens: multiple payment options means naira cards, bank transfer, USSD and Paystack/Flutterwave alongside international cards. A transparent cost breakdown matters even more with FX volatility (show NGN and USD).
  - Tereka: the trust stack (transparency, reviews/testimonials, speed on low-end Android) applies directly to a free money app's landing pages.

