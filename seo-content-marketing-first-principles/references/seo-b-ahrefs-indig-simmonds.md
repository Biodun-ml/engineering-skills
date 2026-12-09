# seo-b — cross-cutting principles

1. SEO is the foundation of AEO/GEO, not a casualty of it: live retrieval pulls from pages that rank, so classic ranking, crawlability and authority remain prerequisites — but the ranking-to-citation link is weakening (AIO citations from Google top 10 fell from ~76% to ~38%; ChatGPT overlaps Google top 10 only ~8-10%). [Ahrefs AEO course; Indig in Ahrefs GEO video]
2. Query fan-out changes the unit of optimisation from keyword to topic: one prompt becomes ~9-28 synthetic sub-queries (travel itineraries are the textbook case), so cover the whole topic with atomic, self-contained sections. Fan-out queries are a map of sub-topics, not a keyword list. [Ahrefs AEO course; Simmonds/Dreamdata]
3. AI visibility is probabilistic share-of-voice, not a rank; it rises with consensus (many consistent mentions), freshness and authority. Measure mentions, citations, impressions and share of voice over repeated prompts. [Ahrefs AEO course]
4. Third-party brand mentions are the strongest lever: branded web mentions out-correlate backlinks/DR for AIO visibility, mentions on highly linked pages even more, and YouTube mentions correlate most with ChatGPT/AI visibility. LLMs weight how often and where you appear. [Ahrefs AEO course; Indig/Marketing Meeting; Linehan in Ahrefs GEO video]
5. Each AI surface has different source biases (AIO: authority sites, YouTube, Reddit; ChatGPT: publishers/high-DR editorial; Perplexity: closest to Google; AI Mode: YouTube, Quora, social) — only ~14% overlap in top cited domains, so prioritise by volume (Google AI + ChatGPT) and tailor mention targets per surface. [Ahrefs AEO course]
6. Distribution is now both brand-building and AI evidence-making: create once, distribute for a "launch year" into the places fan-out gathers evidence (Reddit, YouTube, LinkedIn, press, review sites, creator content). Creation is cost; distribution is return. [Simmonds/Profound; Simmonds/Dreamdata]
7. Cited-content formats: listicles (~44% of cited pages), X-vs-Y comparisons, alternatives pages (a different intent: someone churning wants several options), persona-specific comparisons ("X alternative for <persona>"), and original data. Length is irrelevant; usefulness and structure matter. [Ahrefs AEO course; Simmonds/Dreamdata; Toth in Ahrefs GEO video]
8. Write for humans in a machine-chunkable way: BLUF answer-first sections, atomic H2s that stand alone, entity-rich specifics, short declarative sentences, descriptive (not clever) headings, TOC/key takeaways/FAQs. [Ahrefs AEO course; Indig/Marketing Meeting]
9. Freshness is a real signal: AI-cited content is ~25-26% fresher than SERP results and most of ChatGPT's top-cited pages were refreshed within 30 days; refresh substantively (not date-bumping), starting with "sleeper pages" that still have backlinks. [Ahrefs AEO course; Linehan]
10. Fill every factual gap about your brand with specific official content (FAQ with numbers, dates, policies): models prefer specific fiction over vague truth, and some (Gemini, Perplexity) repeated planted misinformation ~37-39% of the time. Monitor and correct. [Ahrefs AEO course]
11. Trust is the core of AI-era search UX: users pick sources by brand trust plus answer fit, and validate high-stakes AI answers on Reddit, YouTube and Wikipedia. Visible expertise, reviews, longevity and policies are ranking-and-conversion assets. [Indig/Marketing Meeting]
12. Know your model: integrators (you make the content) win with content+links; aggregators (inventory/UGC makes the pages) win with technical/product SEO, programmatic entity pages, internal linking and growth loops whose marginal page cost is ~0. Validate SEO as a channel before scaling, and give programmatic pages unique data to avoid thin-content failure. [Indig/Omniscient]
13. When table stakes are democratised (same tools, same briefs, same AI writers), competition happens in a ~5% margin: proprietary data, SME review, tools/calculators and distinctive POV are the advantage; without one you have a disadvantage. Ask "do we deserve to be cited?" [Indig/Omniscient; Allsopp in Ahrefs GEO video; Simmonds/Dreamdata]
14. Discover prompts from real conversations (sales calls, support chats, Reddit) analysed with an LLM; prompts are ~5x longer and situational, so keyword tools under-represent them. Also measure demand on video platforms (YouTube views can dwarf keyword volume). [Indig in Ahrefs GEO video; Simmonds/Profound; Indig/Marketing Meeting]
15. AI-proof click keywords are tools and transactions (calculator, checker, planner, generator, finder, template); informational queries the AI fully answers are mention plays, not click plays. [Ahrefs AEO course]
16. Technical AI-readiness: allow GPTBot/OAI-SearchBot/ClaudeBot/Google-Extended in robots.txt (watch CDN defaults), server-side render because ChatGPT's crawler doesn't execute JS, keep pages fast for live retrieval, redirect hallucinated 404 URLs; llms.txt and schema are low-priority/unproven for AI. [Ahrefs AEO course]
17. Measure with three imperfect lenses together: AI referral channel (undercounts), AI bot logs (retrieval-bot hits flag citation candidates), and self-reported "how did you hear about us" with AI options; AI traffic is small (~0.25%) but converts far higher (Ahrefs ~23x). Expect buyers to shortlist in AI and arrive via branded search. [Ahrefs AEO course; Simmonds/Dreamdata]
18. Community platforms reward genuine participation only: named employee accounts, claim the branded subreddit, 4E content (Educate, Engage, Entertain, Empower), no links until you've earned standing; brand pages are dying versus individuals. [Simmonds/Profound; Simmonds/Dreamdata; Indig/Marketing Meeting]
19. Under every tactic: build a better business and talk to customers (even 10 interviews); GEO ultimately reflects how the world talks about you. [Ahrefs GEO video; Indig/Marketing Meeting]

## Ahrefs (Samo) — Complete AI SEO Course for Beginners: Learn AEO in 86 Minutes (https://www.youtube.com/watch?v=uza9GX0E2mw)
**AEO is SEO plus a mention game: AI answers are probabilistic syntheses built from training data and live retrieval, so you win by being consistently mentioned across the sources AI reads, fresh, crawlable and easy to chunk.**

- Mental models / first principles:
  - Two information sources: (1) training data (static, refreshed roughly every ~6 months; you get "baked in" by being widely mentioned), (2) real-time retrieval / RAG (the model searches via APIs, reads pages, synthesises). Retrieval is where classic SEO still pays: rank and you are in the candidate pool.
  - Search went from 1 query -> 1 SERP, to many queries -> 1 SERP, to 1 prompt -> many sub-queries ("query fan-out"). Example the teacher used is literally travel: "plan a 5-day Japan trip in November" fans out to "best neighbourhoods in Tokyo", "Kyoto November weather", "is the JR Pass worth it". Average prompt triggers ~9-11 fan-outs (up to 28); a deep-research run did 420 searches for one shopping question. Implication: topical completeness beats one-page-one-keyword.
  - Fan-out queries are synthetic, inconsistent and >95% have zero search volume. Treat them as a window into which sub-topics the model thinks matter, not a keyword list.
  - Citations are probabilistic (temperature + layered probabilities). Talk about "visibility/share of voice" not "rank". Ask the same prompt five times, get different brand mixes.
  - What raises probability: consensus (many sources saying the same consistent thing about you), freshness (AI-cited content ~25.7% fresher than organic SERP results), authority.
  - Three visibility states: cited+linked, mentioned-not-linked (word of mouth at scale, feeds training associations, e.g. "Tesla -> EVs"), invisible.
- Mechanisms (numbers as given, Ahrefs data, late 2025):
  - AI Overview present cuts #1 CTR by ~58%. ChatGPT ~900M weekly users, ~12% of Google's query volume; AI referral traffic grew ~9.7x YoY but is still ~0.25% of a typical site's traffic; Google sends ~210x more than all top AI platforms combined.
  - Ahrefs: AI search 0.5% of traffic but 12.1% of signups (~23x organic conversion rate). Vercel ~10% conversion from AI; Tally calls AI its biggest acquisition channel. Self-reported attribution ~3% of conversions.
  - Platform divergence: only 7 of the top-50 cited domains overlap across AIO, ChatGPT and Perplexity (14%). AIO favours authoritative/YMYL sites, YouTube (~5.6% of AIO citations), Reddit. ChatGPT favours publishers/media (median DR of top-cited pages ~90; licensing deals), only ~8-10% overlap with Google top 10. Perplexity most Google-aligned (~28.6% from top 10). AI Mode vs AIO: 86% semantically similar answers but only 13.7% citation overlap; AI Mode's top source is YouTube, and it cites Quora/Facebook/Instagram far more.
  - Share of AIO citations from Google top 10: was 76%, a newer study says ~38%; ~14% of cited pages are outside the top 100. Link between rankings and citations is weakening.
  - Only ~28% of mentions carry a link (Perplexity 51.6%, AI Mode 36.8%, ChatGPT 26.9%, AIO 10.7%), but volume-weighted, linked mentions sit on high-traffic queries (Perplexity: links in ~78% of impressions).
  - Correlates of AIO visibility across 75k brands: branded web mentions r=0.664 (beats backlinks, DR, referring domains); mentions on highly linked pages ~0.7; YouTube mentions r=0.737 with ChatGPT visibility (strongest factor; GPT-4 reportedly trained on 1M+ hours of YouTube transcripts).
  - Content that gets cited: word count correlation ~0.04 (irrelevant); 53.4% of cited pages <1,000 words; ChatGPT's top-cited pages: 89.7% updated in the current year, 76% refreshed within 30 days; 43.8% of cited pages are listicles (best/top/vs/review/alternatives). Original data and X-vs-Y pages also over-index.
  - ~45% of AIO citations change when an AIO refreshes, which happens roughly every 2 days.
  - Writing rules: BLUF (answer first in each section; LLMs, like F-pattern readers, weight starts/ends), atomic sections (each H2 makes sense alone because chunking boundaries are unknown), entity-rich (name products, places, people), short declarative sentences.
  - Name your frameworks with your brand ("<Brand> X Matrix") and distribute widely, or the model absorbs the idea uncredited.
  - Brand gap analysis: map entities (brand, sub-brands, products, proprietary metrics, people) -> attributes they should own -> audit mentions/citations/impressions/share of voice -> bucket gaps into six: visibility, narrative, topic, format, web-mentions, demand -> act via Fix / Build / Influence.
  - Keyword vetting "BID": Business potential, Intent (match SERP type), Difficulty (RD/DR of top 10). Then an AI filter: if the AI answer fully satisfies, don't chase the click, chase the mention. AIO appears on ~21% of keywords, ~58% of question queries, ~46% of 7+ word queries; 99.9% of AIO-triggering keywords are informational.
  - AI-proof click keywords: tools and actions (calculator, checker, generator, planner, finder, template, maker) and transactional intent.
  - Mention tiers: T1 third-party editorial (review sites, listicles, YouTube reviews) – hardest, most valuable; T2 UGC/community (Reddit, Quora, forums) – answer genuinely, never spam; T3 owned properties (YouTube, podcast, LinkedIn, sister domains). Target high-RD listicles that omit you even before AI cites them (Content Explorer: title:best -yourbrand).
  - YouTube: aim for "search hits" not viral hits; keyword in title (creativity goes in the thumbnail), real description with keyword early, timestamps/chapters (rank as Google key moments), say the keyword aloud (Google parses audio), match ranking format.
  - Technical: check robots.txt for GPTBot, OAI-SearchBot, ClaudeBot, Google-Extended (~5.9% of 140M sites block GPTBot; Cloudflare's managed robots.txt option can add AI blocks by default). ChatGPT's crawler does not render JS; Gemini/Copilot do -> server-side render. Speed matters more for live retrieval (slow pages dropped before scoring). Clean heading hierarchy. Schema: mixed evidence, keep for SEO. llms.txt: no major provider confirmed using it; low priority. Redirect hallucinated URLs (AI assistants send 404 visits 2.87x more than Google; ~1% of ChatGPT clicks).
  - Measurement: (1) AI referral channel in GA4 (custom channel group with regex for chatgpt.com, perplexity, gemini.google.com, copilot.microsoft.com, claude.ai, deepseek.com) – undercounts (some apps/links strip referrer, Grok passes none); (2) bot logs – training bots (GPTBot, Google-Extended) vs retrieval bots (ChatGPT-User, OAI-SearchBot); repeated retrieval hits = citation candidates; (3) "how did you hear about us" with AI options. Monthly share-of-voice check, quarterly competitor audit.
- Decisions & trade-offs:
  - Prioritise Google AI features + ChatGPT (volume); Perplexity is easiest if you already rank. ChatGPT visibility leans on editorial/publisher mentions more than your own rankings; AIO leans on YouTube/Reddit.
  - Informational keywords AI fully answers: low click value, still worth it for mention/brand. Tools/transactional: still worth classic SEO.
  - Refresh "sleeper pages" (declining traffic but strong backlinks) before writing new ones; if it never had links, refreshing won't help.
- Rules of thumb / checklist (week one): robots.txt audit (5 min) -> AI channel in analytics + attribution question -> meaningfully refresh top 5-10 pages -> brand gap baseline -> top 10 mention targets.
- Failure modes & gotchas:
  - Fake-date refreshes (Google detects; must change substance).
  - Ahrefs planted a fake luxury brand with contradictory facts on a blog, Reddit and Medium: Gemini and Perplexity repeated the fiction in ~37-39% of answers; ChatGPT <7% and cited the official FAQ 84% of the time. Lesson: AI prefers specific fiction over vague truth, so fill every factual gap with specific official content (FAQ with numbers/dates) and monitor.
  - Mentions silently disappear when listicles are refreshed; audit and re-pitch.
  - (note: most stats are Ahrefs' own and correlational; Ahrefs sells Brand Radar, so treat tool steps as one option among Semrush/Profound/Peec etc. "GPT-4 trained on 1M hours of YouTube" is press-reported, not confirmed by OpenAI.)
- Relevance to Sam:
  - Trameter: travel itineraries are the canonical fan-out case. Programmatic destination/activity pages (from Viator/RateHawk + GeoNames) should be built per fan-out sub-topic (neighbourhoods to stay, weather by month, transit passes, things to do with kids, price ranges) and be atomic, entity-rich (named places, operators, prices, durations), BLUF, server-rendered (ChatGPT can't run JS — critical if the site is a React SPA), and refreshed constantly (prices/availability give natural real freshness). Listicles ("best tours in Lagos", "X vs Y safari") over-index in citations. Get Trameter named on Tier-1 travel listicles, Reddit travel threads and YouTube; name proprietary concepts ("Trameter Passport Ladder"). Add GA4 AI channel + "how did you hear" in booking flow. Build a specific official FAQ to stop hallucination about Trameter. Tools (visa checker, trip cost calculator, itinerary planner) are AI-resistant click keywords.
  - Drive Button partners: bloggers' informational traffic is the most exposed to AIO (-58% CTR at #1); advise partners to refresh posts, add listicle/compare formats, fix robots/JS, and pursue YouTube. Being cited still sends highly pre-qualified visitors, which is good for the booking buttons.
  - Tereka: calculator/planner keywords ("budget calculator Nigeria", "savings planner") are the AI-proof click space; publish specific, dated naira facts so AI repeats accurate numbers.

## Kevin Indig (with Itir Eraslan, The Marketing Meeting) — SEO in the AI Era: What Marketers Need to Know (https://www.youtube.com/watch?v=eepyi-NYFiM)
**The SEO recipe hasn't changed (trust, usefulness, findability); AI raises the premium on trust and on being mentioned positively in many places, because LLMs weight what appears often and where.**

- Mental models / first principles:
  - Four eras: spammy/hacky (pre-2008) -> penalties for stuffing and aggressive links (~2008) -> refined, SERP features, clear feedback (~2016-2022) -> AI era (~2023+): answers in the SERP plus fragmentation (ChatGPT, Amazon, TikTok, Pinterest all act as search).
  - DOJ antitrust disclosures showed Google used clicks/user behaviour for far longer than SEOs believed: "soft" UX factors were always in the recipe. Ingredients stable, frosting changes; because SEO is incremental, details still matter.
  - Trust is the core ingredient in AI-answer UX. In Indig's usability study (people recorded using Google's AI answers), users pick sources by (a) do I trust this brand and (b) does it answer my question. For high-stakes queries they validate AI answers on Reddit, YouTube, Wikipedia and forums, which is why those platforms gain traffic while most publishers lose it.
  - LLMs decide based on frequency and location of mentions in their training data. So the job is to be present on as many reputable sites as possible, positively, without spam.
  - Prompts are longer and more specific than keywords, so users can express exact needs; content must be hyper-targeted to specific problems. Nobody (not even LLM vendors, cleanly) has prompt data, so the substitute is deep customer understanding.
  - Reddit's appeal: perceived human, unbiased answers, enforced by community "antibodies" (karma, mods, spam culture). Brands flooding Reddit erodes that; Reddit pushing human verification.
- Mechanisms:
  - LLM visibility levers: (1) earned media/PR, even small local press, any positively framed mention; (2) hyper-specific content mapped to real customer problems; (3) presence on validation platforms (Reddit, YouTube, LinkedIn) in a measured way.
  - PR should shift from product-update announcements to storytelling and data (original numbers are more citable).
  - On-page UX that helps both humans and LLMs: table of contents, key takeaways, summaries, FAQs; descriptive (not clever) headings because engines map heading-to-paragraph relationships; high-contrast text (no grey fonts); no intrusive pop-ups/ads; assume everyone skims.
  - Technical basics still matter because bots ≠ humans: internal links inside body copy (not just nav), mobile version (Google crawls mobile-first only), titles/meta, speed (matters less than people think).
  - E-commerce: Google's new shopping feed of product cards elevates product pages over category pages. Product-page priorities: multiple angles + on-person shots + video; then price, shipping time, warranty/returns; then reviews and FAQs (wash temperature, water resistance, lifespan) — FAQs help conversion and help LLMs learn product attributes. Conversion boosts: social login, fewer checkout steps, BNPL. A well-sold product makes users tolerate checkout friction; doubt makes friction fatal.
  - AI product photography: good for variations (colours, contexts, worn vs flat) but still needs one real high-quality base shot.
- Decisions & trade-offs:
  - Small local businesses: priority is critical facts (menu, hours, photos, founder story, community) and local trust, not a blog. Venture-scale marketplaces/SaaS: scaled content targeting search terms is worth it.
  - Content can earn business without ranking: Indig's own site is not SEO-optimised; clients come via word of mouth/LinkedIn and use his newsletter (~19k subs) as the second/third-touch validation of how he thinks.
  - Storytelling headings vs descriptive headings: choose descriptive for search/LLM.
  - Ads in ChatGPT: he expected tests (Altman preferring affiliate commissions); (note: as of late 2026 OpenAI has begun testing ads in ChatGPT and has shopping/checkout integrations, so commerce placement inside assistants is now a real channel.)
- Rules of thumb (his top three for every marketer):
  1. Talk to customers — even 10 interviews reveal problems, current workarounds, budget sensitivity, where they shop, which competitors they compare. Performance marketing made marketers lazy about this.
  2. Balance performance and brand; memorability and positioning still matter.
  3. Stand out non-gimmickily; be remembered positively and consistently with who you are.
- Failure modes & gotchas:
  - E-commerce sins: too little detail (missing the attribute the buyer cares about, e.g. sustainability) and poor imagery/no video — the online equivalent of a cluttered shop.
  - Spammy Reddit/forum seeding backfires; the platform's value is its anti-promo culture.
  - Hacks like naming a business "Barber Near You" are a symptom, not a strategy.
- Relevance to Sam:
  - Trameter: travel is high-stakes (money, safety, visas), so users validate AI answers on Reddit/YouTube/TripAdvisor-type sources; Trameter needs a trust layer (real reviews, operator credentials, clear cancellation/refund policy, local expert bylines) visible on every activity/hotel page. Treat activity pages like product pages: multiple real photos, price, duration, cancellation, what's included, FAQs (dress code, kids, accessibility, pickup) — both CRO and LLM attribute learning. Earned media (even Nigerian/African travel press, local newspapers) and data-led PR ("most booked experiences in Lagos 2026") feed LLM frequency. Interview 10 travellers and 10 bloggers before scaling content.
  - Drive Button partners: their blogs are exactly the "trusted human validation" layer; encourage descriptive headings, key-takeaway boxes and FAQ blocks, which also give natural slots for booking buttons.
  - Tereka: money is high-stakes; trust signals (who built it, how data is handled, real users) and presence in Nigerian personal-finance communities (Nairaland, X, WhatsApp groups) beat a blog alone.

## Kevin Indig (with Alex Birkett, Omniscient Office Hours) — Building SEO Growth Loops (https://www.youtube.com/watch?v=XS3-xPgR1Fs)
**Decide first whether you are an integrator (you make the content) or an aggregator (users/inventory make it); that choice decides team structure, what matters (content+links vs technical/product SEO), and whether a self-reinforcing SEO growth loop is possible.**

- Mental models / first principles:
  - Integrator vs aggregator (borrowed from Ben Thompson's Aggregation Theory). Integrator (Disney, Atlassian's content hubs, HubSpot's blog): owns the whole customer relationship, must produce every page itself, no scale effects in content creation -> content marketing and link building dominate; SEO sits in marketing as a centre of excellence. Aggregator (G2, Facebook, marketplaces): captures demand with great UX and sets rules for supply; content comes from inventory or users -> technical SEO, templates, internal linking and product decisions dominate; SEO lives in product, often one SEO lead orchestrating many contributors.
  - SEO growth loop: a self-reinforcing system where output of one step feeds the next. G2 example: seed reviews (initially literally paid for at conferences — a scrappy cold-start fix) -> expose review pages to Google -> pages rank and bring traffic -> a fraction of visitors write reviews -> new vendor, comparison and category pages are generated -> more ranking. Marginal cost per new review/page ~0.
  - Companies often plateau on one model then add the other: Atlassian marketplace, Shopify theme/app stores, Figma community marketplace, HubSpot app directory/community.
  - Not every product can loop; non-loop SEO can still compound via reinvestment (HubSpot: SEO revenue funds more content; brand makes guest contributors want to write for you; links accumulate so each new page ranks cheaper). You must get more efficient, because growth gets harder with scale.
  - As table stakes (Ahrefs/Semrush data, Clearscope/Surfer briefs, AI writers, freelancers rehashing the top 10) are democratised, competition happens in a ~5% margin; without a competitive advantage you have a disadvantage.
- Mechanisms:
  - Finding your first loop: walk through every step of the user journey in your product and list the entities users encounter; build indexable (often programmatic) pages for entities that match real search intent. Instacart: stores, products, categories and locations ("grocery delivery in Chicago") with FAQ and other schema. Trello: public boards/cards surfaced in Google (roadmaps, celebrity recipes).
  - Google reserves a mix of SERP slots for different site types (review sites, publishers/affiliates, vendors) per keyword; first identify which player type you are and which slots you can realistically win.
  - Aggregators win via internal linking scale; competitors who only compare backlinks miss this.
  - Differentiation levers: self-created editorial content on top of UGC, publishing frequency, depth, proprietary/first-party data (Shopify product data, own surveys), interactive tools/lead-gen calculators that can rank for the same keyword as an article, subject-matter-expert review of content (cheaper than SME-written).
- Decisions & trade-offs:
  - Aggregator plays are harder to start (chicken-and-egg, need an MVP product + indexation before any signal) but scale faster and higher. Integrator plays validate faster (spin up a content hub, test conversion even with paid traffic to landing pages).
  - Validate SEO as a material channel before heavy investment.
  - Product-led SEO is ~99% an aggregator play.
  - Technical SEO: modest impact for integrators; every technical decision multiplies for aggregators.
  - Integrator-first then aggregator often easier: users and domain authority built first make UGC/directory pages viable; directory-first often produces thin duplicate pages and burns engineering.
- Rules of thumb / checklist:
  - A content strategy is not a keyword list; for each target ask why you deserve to displace incumbents, given their existing advantages.
  - "Best-in-class" means more than covering what the top 10 cover.
  - Map entities -> intent -> template -> internal linking -> schema -> UGC/inventory feedback into new pages.
  - Draw on other disciplines (economics, systems thinking, biology); SEO is mostly giving recommendations to devs, designers and writers.
- Failure modes & gotchas:
  - Shallow programmatic/directory pages with duplicate content waste engineering and fail to rank.
  - Copy-the-SERP briefs produce content indistinguishable from incumbents.
  - Plateauing on one playbook without asking whether the other model is available.
  - (note: 2022-era talk; since then Google's helpful-content and scaled-content-abuse policies (2024) punish thin programmatic pages harder, and AI answers absorb much informational traffic, which makes the proprietary-data and UGC moat arguments stronger, not weaker.)
- Relevance to Sam:
  - Trameter is structurally an aggregator: inventory from Viator/RateHawk plus GeoNames gives entities (destinations, cities, neighbourhoods, POIs, activity types, operators, hotels, cuisine categories, transit terminals). Programmatic pages per entity and per entity-combination ("food tours in Lekki", "day trips from Accra") are the loop's surface — but each needs unique value (own data: prices over time, booking popularity, availability by month, real reviews, Trameter-written local notes) to avoid thin-content penalties and supplier-duplicate copy (Viator descriptions are syndicated to thousands of sites). Close the loop with UGC: post-trip reviews/photos create fresh content and new comparison pages. Drive Button adds a second loop: more partner blogs -> more embedded bookable links and brand mentions -> more bookings/data -> better recommendations -> more partners. SEO belongs in product/engineering for Trameter, with Sam as the orchestrating lead. Validate with a small set of destination pages before mass generation.
  - Tereka is closer to an integrator early; a later aggregator angle could be anonymised user-generated budget templates ("monthly budget for a Lagos NYSC corps member") if users opt in.

## Ross Simmonds (Foundation Marketing, at Profound) — Content Distribution in the Age of AI (https://www.youtube.com/watch?v=VXxFJAg7YJw)
**Put the marketing back into content marketing: Research -> Create -> Distribute -> Optimize, with research driven by what AI engines actually cite (YouTube, Reddit, LinkedIn) rather than by keyword volume alone; create once, distribute forever.**

- Mental models / first principles:
  - Google has become a destination that answers on-page; it optimises for shareholder value, not your traffic. Simmonds argued from ~2018 that distribution beyond your own site was necessary; AI citations to Reddit/YouTube/Quora/LinkedIn have vindicated that.
  - "AI content never works" is a myth: his team's analysis of CNET's disclosed AI-written finance articles (the 2023 scandal where errors forced CNET to pause) found they still drew millions of annual visits, ~2,400 backlinks and ~$1.3M/yr in equivalent traffic value. Lesson he draws: value and execution matter more than authorship method. (note: the CNET episode also shows the real risk: factual errors in YMYL content triggered a public correction and reputational damage — human expert review is non-negotiable for money/safety topics.)
  - Audiences don't care if content is AI-assisted; they care if it's valuable (AI-generated history YouTube channels with 27k–230k subs).
  - Keyword volume underestimates demand that lives on other platforms: "propagating lavender" showed ~500–850 monthly searches, but YouTube videos on it had ~455k views. Research across platforms, not just in keyword tools.
- Mechanisms:
  - Research: keyword, audience, community, SERP, backlink, social-share research; use ChatGPT for competitive tables (positioning, tone, price, audience) and to digest reports/PDFs; then use human "taste" by browsing YouTube/communities directly. Use AI-visibility tools (Profound) to see which domains get cited for your prompts.
  - Data point: B2B review sites (G2, Capterra, TrustRadius, Software Advice) losing traffic while Reddit overtook them on bottom-of-funnel SaaS queries (tracked since 2024); review sites were <2% (~1.5%) of AI citations despite large spend. YouTube and LinkedIn show up increasingly in AIO citations -> invest in YouTube and executive LinkedIn articles/newsletters.
  - Creation: blog still matters (CNET, Bankrate); but go multi-format. AI stack for small teams: ChatGPT for thumbnails and scripts, HeyGen + ElevenLabs avatar/voice, Descript for dubbing into Mandarin/Spanish/French etc., RunwayML image-to-video, Midjourney + Canva bulk-create (spreadsheet import of quotes/handles to batch-produce social graphics). Alternative: fund creators to make videos targeting the prompts where YouTube is cited (HubSpot does this).
  - Reddit blueprint: claim/co-moderate the branded subreddit (ask mods), secure u/brand (Reddit helps trademark holders reclaim dead accounts), run a named employee account ("Ross from Foundation"; examples Sonos, Next Insurance). Content mix: Educate, Engage, Entertain, Empower. Links allowed, but not in your first days. Ask mods before distributing into subreddits.
  - Distribution: turn every asset into micro-assets (podcast -> clips, blog posts, LinkedIn posts; his podcast hit ~100k downloads this way). Go where the audience already is (Hacker News, Reddit for technical buyers) and learn each channel's norms first. Tools that auto-repurpose exist (he names one).
  - Quick win: install the Reddit pixel and run Reddit retargeting, because people make bottom-funnel decisions there.
  - Future: agentic AI will execute purchases (e.g. "find me courtside tickets") end to end.
- Decisions & trade-offs:
  - Shift budget from declining review directories toward Reddit, YouTube and LinkedIn presence, guided by citation data.
  - Build in-house video vs fund external creators; small teams can use AI avatars/dubbing but quality/authenticity trade-off (his own avatar demo looked only roughly like him).
- Rules of thumb:
  - Create once, distribute forever; keep promoting and amplifying old winners.
  - Research where the audience consumes, then reverse-engineer content for that channel.
  - Don't drop links into communities before earning standing; he admits ~18 Reddit bans.
- Failure modes & gotchas:
  - Spending heavily on assets (review sites) whose traffic and AI-citation share are collapsing.
  - Treating "content" as blog only.
  - Synthetic presenters and AI SDR spam will erode trust industry-wide; (note: undisclosed AI personas can also breach platform rules and, in some jurisdictions, consumer-protection/advertising disclosure rules.)
- Relevance to Sam:
  - Trameter: travel demand lives heavily on YouTube/TikTok/Instagram, so measure demand by video views not only keyword volume (e.g. "things to do in Zanzibar" views vs searches). Build a YouTube destination-guide channel (or fund African travel creators — Riselist's creator network can supply them) targeting prompts where AI cites YouTube; dub into French/Portuguese/Swahili for Francophone/Lusophone Africa. Run Trameter's Reddit presence (r/travel, r/solotravel, r/Nigeria, r/Africa, destination subs) with a named staff account and 4E content; retarget Reddit travel-planners with a pixel. Repackage each destination page into WhatsApp-channel posts, LinkedIn, X and short video. Agentic booking is coming: Trameter's inventory/APIs should be machine-readable so AI agents can book through it.
  - Drive Button: bloggers are the "creators who make content on your behalf"; offer them repurposing help so their posts (and embedded buttons) travel further.
  - Tereka: YouTube/TikTok explainers in Pidgin/Yoruba via dubbing; presence on Nairaland and r/Nigeria finance threads.

## Ross Simmonds (with Steffen Hedebrandt, Dreamdata) — The New Rules of Content Distribution in the AI Era (https://www.youtube.com/watch?v=vfuHv5ZTqMY)
**Creation is the cost, distribution is the return: LLMs build answers from evidence scattered across Reddit, YouTube, LinkedIn, press and review sites, so distributing your stories into those places is now both brand-building and AI visibility.**

- Mental models / first principles:
  - Distribution recoups the investment already sunk into a content asset. Think "launch year", not launch day; marketers are online 365 days, so a quarterly report should be amplified every week of the quarter.
  - Google is a destination optimising for shareholder value: it wants attention on Google properties (AIO, ads, YouTube, Gemini). The old inbound loop (TOFU blog -> visit -> cookie -> remarketing) is broken because the answer is given on Google; you get only impressions in Search Console. Since Google owns YouTube and its AI cites it, YouTube is the rational investment.
  - Query fan-out as evidence gathering: for "best CRM for an AI-first agency", the model generates many variants (best/top/highest-rated x qualifiers x case studies) and scores brands against unbiased evidence: review sites, press releases, UGC, TikTok/Reels, LinkedIn posts, Reddit threads. Memory personalises fan-out (it silently adds "team of 5 salespeople"), so answers differ per user. Distribution = manufacturing evidence.
  - Foundation analysed 300k+ citations on bottom-of-funnel prompts: Reddit, YouTube, off-site guest posts and LinkedIn articles — the places they had distributed to since ~2017 — are primary influencers of BOFU answers.
  - Behavioural shift: buyers shortlist in ChatGPT/Claude, then go to Google only for branded/navigational search. Generic TOFU/MOFU paid search is "dead"; branded and competitor-name queries still work.
  - Feeds: more noise; viral formats are copied within hours (used to be weeks); company pages are dying versus individuals; each platform's algorithm shifts (LinkedIn pushed vertical video, then graphics/articles outperformed).
  - AI amplifies whoever uses it: bad marketer + AI = bad work faster. Mediocre is now bad because everyone can produce mediocre. Your edge is taste and cross-domain thinking; allocate human energy (read outside your field, study D2C to bring tactics to B2B).
- Mechanisms:
  - Atomise one asset: each chart in a report -> LinkedIn post, phone-shot short video with the graphic behind you, X thread, long-form YouTube walkthrough, expert-reaction interview series chopped into Reels/TikTok, LinkedIn articles per chart all linking back.
  - Website "layer one" pages: industry/ICP pages, comparison pages (X vs Y) and alternatives pages, which serve a different mindset (someone trying to churn wants several options, not a head-to-head). Layer two: distribution (webinars, YouTube). Layer three: own a category in buyers' minds so you are the only answer.
  - Earned/owned media matter more: press-wire syndication (Dreamdata now buys wires; ~200 pickups of mixed quality still add brand+topic co-occurrence and LLMs treat press releases as trusted), review sites kept up to date after feature launches, creator reviews.
  - Reverse-engineer excellence: sort a subreddit by Top (all time) to find content-market fit; take a 5-year-old hit's structure and rebuild it for today ("humans don't change, technology does"), then give it back to that subreddit. Use VidIQ for YouTube patterns; study which competitor/analyst pages earned the most backlinks (e.g. interactive tools) and build a better one. Remix, don't steal.
  - Social craft: scroll-stopping; avoid the generic AI-image look (people tag it "AI slop" and reach drops) — hire an AI-fluent human designer. Text hook = first 2-3 lines before "see more", open a curiosity gap and then actually close it. Video hook = establish credibility in first ~8 seconds ("I spent 10 weeks studying X's algorithm update"), because you are not a celebrity. Hyper-niche callouts ("agency owner and a dad?") self-select the audience and train the ad algorithm; AI makes many micro-variants feasible.
  - He runs bots scanning X/LinkedIn for formats and hooks currently going viral.
  - Framework: Research (what good looks like, which channels, AI-citation gaps via Profound/AirOps/Scrunch/Semrush/Ahrefs) -> Create (4 Es: Educate, Engage, Entertain, Empower — empower = case studies celebrating your ICP, "top 20" roundups) -> Distribute (repackage via AI/automation to LinkedIn, Threads, Bluesky, email; get the whole team sharing) -> Optimize (attribute revenue, shift budget to what works) -> back to Research.
- Decisions & trade-offs:
  - Channel choice from first principles: where are your people, does the channel drive revenue? If yes, bet: hire one empowered person with tools and autonomy to master one channel (or run exec/employee advocacy) rather than spreading thin.
  - Attribution is messy; accept correlation (distribution up -> leads/revenue up) and use multi-touch tools, rather than abandoning unattributable channels.
- Rules of thumb:
  - Every asset: how does it stop the scroll, and for whom?
  - Have a hypothesis before each piece; measure; design the next experiment. Impress customers, not your boss ("checkbox marketing").
  - Use AI to train your brain (curricula, accountability), not drain it; post publicly, since personal brand is hard for AI to replace.
- Failure modes & gotchas:
  - Publishing then forgetting; launch-day thinking.
  - Copying celebrity video formats without credibility.
  - Generic AI visuals and clickbait hooks without payoff lose reach.
  - Communities flooded with agents answering as humans reduce trust.
  - (note: the press-wire tactic works for co-occurrence but low-quality syndication carries little link value and can look spammy; treat it as supplementary to real earned coverage.)
- Relevance to Sam:
  - Trameter: build alternatives/compare pages for travellers ("GetYourGuide alternatives for Africa", "Viator vs local operators in Zanzibar", "Lagos vs Accra for a weekend") and partner-facing pages ("affiliate alternatives for travel bloggers", "Drive Button vs Stay22 / standard affiliate links") — the alternatives mindset is exactly a blogger churning from a weak affiliate tool. Atomise every destination dataset (e.g. "most-booked experiences in West Africa 2026") into LinkedIn charts, X threads, WhatsApp Channel posts and Reels; run it for a "launch year". Seed evidence where fan-out looks: Reddit, YouTube, LinkedIn articles from Sam and founders, African travel press, press wires for launches (Nigerian outlets like TechCabal/Techpoint and travel trade press). Personal accounts (Sam, team) beat the Trameter page. Use 8-second credibility hooks in creator videos. Expect users to shortlist in ChatGPT then search "Trameter" — protect branded SERP.
  - Tereka: "empower" content (celebrating real users' savings wins), Reddit/Nairaland top-post reverse-engineering for money topics, comparison pages vs other Nigerian budgeting apps.

## Ahrefs (host Sam Oh, with Kevin Indig, Louise Linehan, Steve Toth, Glen Allsopp, and a technical SEO) — Top SEO Experts Build Me an AI Search Strategy (GEO) (https://www.youtube.com/watch?v=RwKKLnyXCig)
**Five practitioners' single best GEO tip converge on: mine real customer conversations for prompts, get mentioned on YouTube and listicles, write persona-specific comparisons, ask whether you deserve to appear — and ultimately build a better business.**

- Mental models / first principles:
  - Prompts average ~5x the length of classic keywords; people describe their situation, so keyword tools miss the context. (Indig)
  - AI answers are a representation of what the world (the web) says; if a best-known brand is missing from "best CRM", that looks wrong to the model too. Ask honestly: do we deserve to be cited, and what do we add to the conversation? (Allsopp)
  - LLM memory personalises answers, so content written for a specific user type supports the model's reasoning for that user. (Toth)
  - Long-term GEO rewards what users always wanted: trustworthy brands, products and content. "Build a better business" sits under every tactic.
- Mechanisms:
  - Prompt discovery: feed sales-call transcripts (also Zoom, support emails, live chat, Reddit) into an LLM and ask market-research questions (what do customers care about, fears/uncertainties/doubts, objections) to surface topics keyword research can't. (Indig)
  - For AIO/AI Mode: ranking organically is a prerequisite; then web mentions across publishers, social, review sites, UGC, plus your own content giving the model an answer to lean on. Listicle inclusion "works right now", including spammy tactics, but its shelf life is unknown. (Indig)
  - YouTube: Ahrefs study (Linehan) — YouTube mentions are the strongest correlate of AI visibility, followed by YouTube mention impressions (views of videos mentioning you); YouTube is the most cited domain in AI Mode and AIO. Act via sponsorships, collaborations, own videos. Fresh content: in a 17M-citation study AI-cited content was ~26% fresher than SERP results; publish and refresh, and build third-party mentions.
  - Persona comparisons (Toth): beyond "A vs B", write "A alternatives for <persona>" (e.g. "QuickBooks alternative for graphic designers") emphasising the strengths that persona values; earns both mentions and citations. New entrants: piggy-back on giants with three-way comparisons (A vs B vs you); find where competitors buy sponsored placements (Ahrefs' sponsored-link filter) and buy on the same pages so you co-occur with them; accept it's a long game of associating your brand with known entities across all properties.
  - Reddit (Allsopp): find Reddit threads ranking in Google for your normal keywords and participate naturally where it fits; use a visibility tool to find topics where competitors are mentioned and you aren't, then create content there.
- Decisions & trade-offs:
  - Grey-hat listicle/sponsored placement: works short-term, risky and impermanent; pair with genuine product strength.
  - Don't chase visibility on queries where you wouldn't credibly belong; niche down.
- Rules of thumb:
  - Source prompts from real conversations, not keyword tools alone.
  - Be on YouTube (mentioned by others, not only your channel).
  - Persona x alternative x comparison content matrix.
  - Refresh content regularly.
- Failure modes & gotchas:
  - Pure keyword thinking misses the long, situational prompts.
  - Over-reliance on spam tactics that may be devalued suddenly. (note: paid "sponsored" listicle placements should carry rel="sponsored"; undisclosed paid inclusion risks Google link-spam action and FTC/ASA-style disclosure issues; several AI vendors also say they down-weight self-promotional listicles.)
  - Video is short and partly promotional for Ahrefs' Brand Radar; correlations are not causation.
- Relevance to Sam:
  - Trameter: mine customer-support chats, WhatsApp enquiries and Drive Button partner calls with an LLM to discover real travel prompts ("safe solo trip for a Nigerian woman with a green passport", "weekend in Accra under ₦500k with kids"). Build persona x destination x alternative pages ("Zanzibar tours for honeymooners", "Viator alternatives for African travellers", "Cape Town vs Zanzibar for Nigerians needing visas"). Three-way comparisons put Trameter next to GetYourGuide/Viator/Booking. Get mentioned in African travel creators' YouTube videos (sponsorship via Riselist's creator network). Ask the "do we deserve to appear?" question per destination: only push where Trameter has real inventory and unique data.
  - Drive Button: persona comparisons for bloggers ("monetisation tools for African travel bloggers") and three-way "affiliate widget" comparisons.
  - Tereka: "<competitor> alternative for NYSC corps members / freelancers paid in dollars" pages.

