# paid-b — cross-cutting principles

1. **Creative is the main lever on Meta/TikTok, and it fatigues.** Run a weekly creative pipeline (about 6 net-new concepts for every 2 hook iterations on winners) and a fixed weekly analysis slot. [Savannah Sanchez / Motion]
2. **Test one variable at a time, and the hook first.** The first frame and the first ~2s decide whether anyone sees the rest. Change only the opening and keep the body fixed to learn anything. [Sanchez / Motion]
3. **Native beats polished.** Make TikTok-style UGC first (9:16, sound-off text, real people, mixed stills and video), then reuse it on Reels/Facebook. YouTube in-stream needs 16:9. [Sanchez]
4. **Diagnose with paired metrics.** Low thumb-stop with high CVR means swap the hook. High thumb-stop with low CVR means fix the body, offer or page. [Evan / Motion]
5. **Cost per customer = CPC ÷ CVR.** Raising conversion from 2% to 8–10% cuts CAC by about 75%, which beats any bid tweak. Whoever earns the most per click can outbid everyone. [Neil Patel]
6. **Engineer what happens after the click.** Use funnels with upsells, local payment options, non-buyer email/WhatsApp capture, persona-specific pages and stage-based remarketing. Profitable advertisers stack 5–7 of these. [Patel]
7. **Measure on contribution margin and long LTV windows, not ROAS over 7–30 days.** Watch branded-search lift as a sign of influence nobody clicked on. [Patel]
8. **Remove Google's degrees of freedom until you have data.** Turn off Display/Search Partners, AI Max and auto-applied recommendations. Start with phrase match, tight themed ad groups and the most specific landing page. Review search terms and add negatives twice a week. [Metics Media]
9. **No tracking, no spend.** Keep campaigns paused until the conversions fire. Optimise to real business outcomes (bookings and their value), not proxies. Prefer server-side or offline conversion imports. [Metics, with my note]
10. **Attribution ≠ causation.** Platforms count conversions that happened after an ad, not because of it. Summed platform revenue can be more than actual revenue. The gap grows as the brand grows. [Recast]
11. **Incrementality needs a control group.** Platform lift tests are rigorous but the platform grades itself. Go-dark tests are cheap but confounded. Geo tests with synthetic controls are the practical default. [Recast; CTC]
12. **Size the test before running it.** Decide the minimum detectable iROI, duration and spend. Then read the confidence interval and plan around its lower bound, not the point estimate. [Recast]
13. **Test high-spend, high-doubt channels first.** Retargeting and branded search are usually over-credited (eBay). Upper-funnel channels like YouTube, CTV and podcasts are often under-credited and may deserve more. [Recast; CTC]
14. **Keep an incrementality-factor ledger per channel.** Platform ROAS target = business iROAS target ÷ factor. CTC's DTC starting priors are brand search ~0.3, Meta retention ~0.6, Google non-brand ~0.75 and YouTube ~0.75. After adjustment, channel rankings can flip. [Luke Austin / CTC]
15. **Inverse geo holdouts cost little.** Withhold the channel in a few regions and reallocate that budget to the rest, so total spend and revenue risk barely move. [CTC]
16. **Let efficiency targets allocate budget.** Spend as much as a channel can absorb at its incrementality-adjusted target. An MMM gives the starting split and is tuned with accumulated test results. [CTC]
17. **MMM is aggregate, privacy-proof contribution modelling.** It covers media, seasonality, price, salary weeks, weather and competitors, and it is good for ROI, forecasting and pricing. It is not attribution, it needs long history, and it should be calibrated with experiments. [Funnel; MASS Analytics (transcript garbled)]
18. **Measurement maturity ladder.** Start with platform data plus first-party revenue, then add experiments, then calibrate an MMM once there is a long history across several channels. Experiments sit at the top for causality, and MMM is for planning. [CTC; Funnel]

**For Trameter specifically:** compute every ROAS on commission, not GMV. Make the Drive Button its own measured channel, using randomised button display or held-out articles. Use origin-market geos (Nigerian state clusters excluding Lagos, plus diaspora countries) for holdouts. Log weekly data now (spend, bookings, commission, FX, holidays, salary weeks) so an MMM is possible later.

---

## Savannah Sanchez (The Social Savannah) on Motion — 12 Winning Ad Formats for TikTok and Meta (Budget Friendly) (https://www.youtube.com/watch?v=hS47--F7290)
**Creative is the targeting: cheap, native-looking, phone-shot formats that win the first frame, tested one variable (the hook) at a time.**

- Mental models / first principles
  - Ad creative fatigues fast, so the real job is a *pipeline* of new hooks and formats every week, not one great ad. Her agency ships hundreds of ads/week across ~50 brands.
  - Attention is earned one second at a time: the thumbnail/first frame earns second 1, which earns second 2, etc. Many viewers never reach 2 seconds, so the first frame matters more than the "first 3 seconds".
  - Ads that look like native content (TikTok-style UGC) beat polished commercials for 18–30s, even on Meta. Design for TikTok first, then repurpose to Reels/Facebook/Pinterest/Snap; YouTube in-stream needs horizontal 16:9 and tolerates more polish.
  - Creative ideas are mostly found, not invented: mine the TikTok Top Ads library / Creative Center and Meta Ad Library of category leaders and top spenders, dissect why something stopped *your* scroll.

- Mechanisms (formats she says were winning mid-2024)
  1. AI custom jingle (made in Suno in ~30s) over b-roll.
  2. Text-message exchange hook: screen-record a real iMessage thread ("this site is 60% off today, send me the link") then cut to the ad. Top Q4 sale format; now also works evergreen.
  3. Photo flip: slideshow of stills, then video. Mixed formats (stills + video + screen recordings + green screen) in one 10–15s ad outperform single-format.
  4. Multiple faces (3+ talents) so more viewers find someone relatable.
  5. Writing hook: physically writing "phone must-haves" on screen/whiteboard, then normal problem–solution/testimonial.
  6. Fake FaceTime: one person filmed twice in two outfits, composited with call UI. Founder-shootable in minutes.
  7. Fake podcast: $20 Amazon mic, laptop, graphic background; fits content people already consume.
  8. Two-person skit: best for undifferentiated products where listing features is boring (protein bar).
  9. TikTok comment-reply overlay ("where is your bag from?"), with animated emojis; still a go-to in month one with a new brand.
  10. Scroll-stopping first frame + cliffhanger: weird/extreme visual and text ("I look insane"), product revealed only at second 2.
  11. "I got dozens of DMs after posting this" curiosity hook, green-screen over own photo.
  12. POV unboxing with very fast cuts; and sticky-note/mirror ads made in under 10 minutes. End frame shows the website URL.
  - Tooling: phone + CapCut is enough; Foreplay to save swipe files; Motion for creative reporting.

- Decisions & trade-offs
  - Creative mix per month: roughly 6 net-new concepts (new talent/format) to 2 new hooks on an existing winner (she calls it ~80/20). Extend winners also by swapping talent (older/different look, same script) or trimming length.
  - Top-of-funnel vs retargeting: for cheap aesthetic products (a t-shirt) hook swaps are enough everywhere; for considered purchases (AOV > ~$100) retargeting needs different angles that answer objections — price/worth, guarantee, quality, press, testimonials.
  - Luxury brands: keep UGC but elevate lighting, setting, talent styling; run it alongside studio brand ads rather than instead.
  - Scripts: word-for-word for new creators; once trust exists, give only the hook (data-chosen by the strategist) plus top value props and let them talk; cut the best 30s from their rambling. AI scripts only as a starting draft; robotic otherwise.

- Rules of thumb / checklist
  - Isolate variables: in an A/B test change only the hook (first ~2s), keep the body identical.
  - Assume sound off: always on-screen text, but only key points (about 3 words per benefit), not word-for-word captions.
  - Her length heuristic: ad length in seconds ~ target age (25–34 → 25–34s; under-18 → ~10s; 40–60 women on Facebook will watch 60s demos). Treat as folk heuristic, not law.
  - Weekly cadence: spend the first days of the week reviewing last week's tests — which hook won, does the body need changing, what are the new top spenders — before making more.
  - Avoid worn phrases: "TikTok made me buy it", "3 reasons why", "obsessed", "game changer".
  - Creator sourcing: under ~10k followers, natural on-camera energy (untrainable), good lighting/setting (trainable); give weekly feedback; UGC creators make the best creative strategists.
  - Motion add-on (Evan): plot thumb-stop ratio vs conversion rate. Low thumb-stop + high CVR = story works, hook fails → brief 2 new versions swapping only the first 3 seconds, borrowing the opening of an ad that's high on both.

- Failure modes & gotchas
  - Launching lots of tests but never sitting down to analyse which variable moved — "spinning wheels".
  - Changing many variables at once, so nothing is learnt.
  - Leading with the product in frame 1 gives away the payoff; leading with value-prop lists for commodity products bores.
  - (note: talk is from June 2024; specific formats will have fatigued by late 2026, but the method — library mining, hook isolation, mixed formats, native look — still holds. Thumb-stop/hook-rate are diagnostic, not success metrics; judge on CPA/ROAS and ideally incrementality.)

- Relevance to Sam
  - Trameter: travel is ideal for these formats — text-exchange hook ("found a Zanzibar boat tour for half what the hotel charges, sending link"), photo-flip of destination stills into a clip, POV "unboxing" an experience day, comment-reply ("how did you book the Lekki to Badagry tour?"). Shoot TikTok-first 9:16, reuse on Reels. For high-ticket trips (hotel nights, multi-day tours) build separate retargeting creative answering trust objections (cancellation policy, Viator-backed reviews, price vs going direct, naira payment). Use the 6:2 net-new:hook-iteration ratio and a weekly analysis day. Lagos micro-creators (<10k) are cheap and native for Nigerian travellers; for diaspora/global travellers, recruit creators in the target market. Travel bloggers in the Drive Button network double as a creative and talent pool — their posts can be whitelisted/Spark ads.
  - Tereka: skit, fake-podcast and comment-reply formats suit a free money app where features are hard to make exciting; Nigerian Pidgin skits are a natural native format.

## Neil Patel (NP Digital) — What Top Google Ads Experts Do That Beginners Don't (https://www.youtube.com/watch?v=HJSzTePCHy4)
**Google Ads profitability is mostly decided after the click: conversion rate and customer value set how much you can afford per click, and correct measurement stops you killing campaigns that pay back later.**

- Mental models / first principles
  - Cost per customer = CPC / conversion rate. At $5 CPC: 2.3% CVR → ~$217 per customer; 10% → $50. Lifting CVR is usually a far bigger lever than shaving CPC or reworking keywords.
  - Whoever can extract the most value per click can bid highest and wins the auction (the "engineered" business outbids the "typical" one with the same traffic). Allowable CPC is a function of LTV, not of ad settings.
  - Customers touch a brand many times (he says 6–20) before buying; last-click credit hides the value of the first click.
  - Platform incentive: Google earns whether or not you profit, so its defaults are not your friend.

- Mechanisms — the nine conversion factors from NP Digital's survey of ~13,000 Google Ads marketers (share of *profitable* advertisers using each)
  1. Multi-step funnels with upsell/cross-sell (59.9%) — raises LTV; psychology: price anchoring to the first purchase.
  2. Multiple payment options (58.2%) — his Ubersuggest saw +18% CVR from adding PayPal, more from Apple/Google Pay.
  3. Email sequences for non-buyers (47.9%) — capture email via exit-intent/lead magnet, nurture.
  4. Multi-step checkout (42.5%) — micro-commitment / commitment escalation; split if >6–8 fields on page one, add a progress bar.
  5. Persona-specific landing pages/copy (35.6%) — separate pages, headlines, testimonials per segment.
  6. Behaviour-segmented remarketing incl. abandoned cart (33.4%).
  7. Video on landing page (26.8%).
  8. Long descriptive pages with comparisons/FAQ (21.5%) for slow deciders.
  9. Influencer content / testimonials (17.7%).
  - Failed campaigns typically had 0–2 factors; profitable ones 5–7.
  - Rollout order (8 weeks): payments + email capture → split checkout + 3–5 phone-shot video testimonials near headline/CTA/payment → persona pages + behaviour remarketing (visited-only → education; started checkout → objection handling; engaged → social proof + urgency) → post-purchase upsells. Claimed result: 2% → 8–12% CVR, CAC $250 → $50–75.

- Decisions & trade-offs
  - Fewer checkout steps is not always better; chunking with progress can lift completion. Test it — it depends on field count and trust.
  - Long page vs short page depends on consideration level; high-consideration buyers need closure (comparisons, FAQ).

- Rules of thumb / measurement
  - Judge on contribution margin, not ROAS: $100 spend → $200 revenue with $80 COGS is $120 contribution, i.e. 1.2x, not 2x.
  - Extend the LTV window: track at least 12 months (B2C), multi-year in B2B; a campaign unprofitable at 30 days can be best at 12 months.
  - Track branded-search lift after ad flights as a signal of unclicked influence.
  - Don't kill campaigns at 7 days on last-click data.

- Failure modes & gotchas
  - Endless dashboard tweaking (headline, bid, audience) while the landing page converts at ~2%.
  - Last-click attribution makes upper-funnel campaigns look like losers.
  - (note: the survey stats are self-reported and correlational — profitable advertisers are also bigger and more mature; uplift claims like "15–25% from payment options" are vendor marketing, test them yourself. "8 out of 10 lose money" is the same survey's self-report. Branded-search lift and LTV windows are good, but the rigorous answer to "did ads cause it" is an incrementality test, see Recast/CTC below. Calling the multi-step effect "sunk cost" is loose psychology.)

- Relevance to Sam
  - Trameter: commissions on Viator/RateHawk are thin (roughly single to low-double-digit % of booking value), so allowable CPC is small unless CVR and repeat rate are high. Priority before scaling Google/Meta spend: (1) payment options that fit the buyer — cards + Apple/Google Pay for global travellers, and Paystack/Flutterwave, bank transfer and USSD for Nigerians paying in naira; (2) email/WhatsApp capture for non-bookers ("send me this itinerary"), since trips are researched over days or weeks; (3) persona pages — Lagos weekenders vs diaspora "Detty December" visitors vs international tourists; (4) remarketing by stage (viewed tour → reviews/cancellation policy; started checkout → price/fees reassurance). Measure on commission contribution margin net of payment fees and refunds, with a 12-month LTV window (travellers rebook), and watch branded search after campaigns. The Drive Button pages are effectively landing pages too — the same CVR math decides whether blogger traffic is worth more than paid.
  - Tereka: free product, so "conversion" is sign-up → activation; the multi-step micro-commitment idea maps to onboarding.

## Metics Media — Google Ads Tutorial 2026: How To Run Google Ads for Beginners (https://www.youtube.com/watch?v=QufRFAXJlOI)
**A controlled first Search campaign: tight structure (campaign → themed ad groups → keywords + ads), manual-ish guardrails instead of Google's automation defaults, and conversion tracking in place before spend.**

- Mental models / first principles
  - Search ads capture existing intent; the structure exists so each query maps to one tight theme, one matching ad and one matching landing page (relevance drives Quality Score/Ad Rank, which lowers what you actually pay below your max bid).
  - Ad Rank = bid × quality; a more relevant ad can outrank a higher bidder and pay less.
  - Google's defaults (guided setup, Display/Search Partner networks, AI Max, auto-applied recommendations, conversion bidding with no data) optimise for Google's spend, not your learning; a beginner should remove degrees of freedom first.
  - Without conversion actions Google can't know what a lead is, so you're buying clicks blind.

- Mechanisms (setup walk-through)
  - Account: "set up an account only" to skip the auto-campaign; introductory credit offers exist (spend X get Y); $50 card authorisation hold.
  - New campaign → "create without guidance" → Search → goal (purchase / sign-up / form submit); leave enhanced conversions on.
  - Bidding: start Maximise Clicks with a max CPC cap (e.g. $10) for data, not the default Maximise Conversions.
  - Untick Display Network and Search Partners. Location: use radius targeting, exclude areas you don't serve; set location option to **Presence** (people in the area), not "presence or interest". Turn **AI Max off**. Skip Google's auto keyword/asset generation.
  - Keyword research: Google the query, read competitor ads (proof points like years in business, free estimate, booking buttons), harvest wording; then Keyword Planner for volume, competition and top-of-page bid range (rough guide only); export to Sheets.
  - One ad group per service/theme. Match types: broad (meaning-based, expands too fast for beginners), **phrase in "quotes"** (recommended start), exact in [brackets] (still includes close variants). Keep the list small.
  - Responsive Search Ad: final URL = most specific page (booking/service/product page); headlines mixing keyword + proof + CTA ("Free Estimate", "Book Online"); up to 4 descriptions; sitelinks; later add assets: business name/logo, callouts, structured snippets, call asset, location asset via Google Business Profile.
  - Budget: enough to buy data; anchor to unit economics (a $200 job → target cost per booking well under $200). Google's estimate example: ~$1.55 CPC.
  - Tracking: Google tag in site `<head>` (WPCode plugin on WordPress); keep the campaign **paused** until tracking works. Three conversion actions: calls from website number, calls from ad call assets, form/booking submit via thank-you page load ("URL contains thank-you").
  - Negative keywords from day one (jobs, hiring, careers, salary, DIY, how-to, tutorial), then review the Search Terms report a couple of times a week and add junk queries as negatives.
  - Recommendations tab: don't blindly apply; turn off auto-apply. Revisit Keyword Planner every few days.

- Decisions & trade-offs
  - Max Clicks gets fast data but optimises for cheap clicks, not buyers; it's a bootstrap stage. Move to Max Conversions / tCPA / tROAS once conversions accrue (commonly cited ~30+ conversions/month).
  - Phrase vs broad: phrase gives control at the cost of reach; broad + smart bidding can work later once conversion data and negatives are solid.
  - Presence vs presence-or-interest: local services want Presence; (for travel the opposite matters — see Sam section).

- Rules of thumb / checklist
  - Pause until tag + conversions test green; clear cache after editing `<head>`.
  - One theme per ad group; landing page matches the ad promise.
  - Search terms review 2×/week early; negatives continuously.
  - Never enable auto-apply recommendations.

- Failure modes & gotchas
  - Leaving Display/Partners on skews data and burns budget.
  - Location "Austin" silently covers a much wider region; check the map.
  - Thank-you-page tracking double-counts on reloads and misses forms that don't redirect. (note: by late 2026 prefer GA4/GTM event tracking with deduplication plus server-side/enhanced conversions and offline conversion imports of *real* bookings or qualified leads; Consent Mode v2 matters for EEA traffic. Optimising to form fills alone teaches Google to find form-fillers, not buyers.)
  - (note: this is a lead-gen local-service tutorial; e-commerce/travel inventory usually leans on Performance Max with feeds and on Hotel Ads/Things-to-do ads, which this video doesn't cover. Keyword Planner bid ranges are loose.)

- Relevance to Sam
  - Trameter: for search, travellers search destination-first ("things to do in Zanzibar", "Lagos boat tour", "hotels in Victoria Island"). Build ad groups per destination × product type, land each on the matching destination/activity page, not the homepage. Targeting option is the reverse of local services: travellers searching *about* a destination are often elsewhere, so "presence or interest" and targeting origin markets (UK/US diaspora for Nigeria, Lagos/Abuja for regional trips) can be right — decide deliberately. Negatives: jobs, visa (unless you sell it), free, map, weather, history-only queries. Track true booking conversions (and their commission value) from the Viator/RateHawk confirmations via server-side/offline import rather than "thank-you page" loads, so smart bidding learns commission value. Look at Google Hotel Ads / free booking links and Things-to-do ads for the RateHawk/Viator inventory. Billing in naira on Nigerian cards can fail on FX limits — plan a USD card or a reseller.
  - Tereka: phrase-match terms like "budget app Nigeria", "how to save money monthly" are cheap tests, but optimise to activated users, not installs.

## Recast — Incrementality Testing: How to Actually Measure Marketing Effectiveness (2026) (https://www.youtube.com/watch?v=XhMbeN7cH34)
**Attribution says who converted after an ad; incrementality says who converted because of it — measure the latter with controlled experiments, usually geo tests with synthetic controls, and plan on the low end of the confidence interval.**

- Mental models / first principles
  - eBay case: it switched off branded search ads that looked hugely profitable; traffic and sales barely moved, because those searchers were already heading to eBay. Saved millions a year. (This is the Blake, Nosko & Tadelis 2014/2015 study.)
  - Platform over-counting: Meta $200k + Google $400k + TikTok $100k = $700k claimed vs $450k actual revenue. Each platform's deterministic attribution asks "did they see/click our ad before converting?", not "did our ad cause it?". Multi-touch attribution shares the same blind spot — it tracks exposure, not causation.
  - Counterfactual problem: you can't observe the world where the ad didn't run, so you need a control group (the drug-trial / placebo logic).
  - Attribution and incrementality agree when a brand is tiny and unknown; they diverge as word of mouth, press and multi-channel spend grow, so dashboards get more misleading exactly as budgets get bigger.

- Mechanisms
  - Worked example: $10k Meta retargeting, platform-reported $25k revenue at 60% margin = $15k gross profit (looks +$5k). If half would have bought anyway, incremental revenue is $12.5k → $7.5k gross profit → actually −$2.5k.
  - Three experiment types:
    1. Platform lift tests (Meta Conversion Lift, Google equivalents): true user-level RCTs, rigorous, but the platform grades its own homework.
    2. Go-dark tests: switch a channel off and compare before/after. Simple but confounded by seasonality, promos, time.
    3. Geo experiments (recommended middle path): change spend in some regions, hold others as control; works across channels, no platform cooperation needed.
  - Matched-market testing (pick a similar city as control) is intuitive but rarely clean. Synthetic control: an algorithm weights several control regions so their blend tracks the test region's pre-period history (a "synthetic New Orleans" from Houston + Charleston + Savannah).
  - Workflow (their GeoLift tool): ≥90 days, ideally 12 months, of daily revenue by region (Shopify/GA4 by state/DMA) → sanity-check → specify intervention (increase spend), KPI, expected *incremental* ROI, duration, budget → tool simulates candidate test-market sets ranked by pre-period fit and statistical power (e.g. +$15k in 3 cities for 4 weeks gives 80% power to detect ≥3x iROI) → run with no other changes in those markets → upload post-period, compare actual vs synthetic counterfactual → incremental revenue, iROI, confidence interval, significance.

- Decisions & trade-offs
  - Choose the method by trust vs cost vs confounding: platform RCT (rigorous, biased referee), go-dark (cheap, confounded), geo (independent, needs geo-level data and enough regions/volume).
  - Power is set up front: a test sized for a 3x effect can't see a 1.5x effect; small true effects give uselessly wide intervals.
  - Increasing spend (scale-up test) vs holding out (go-dark in some geos) — both valid; holdouts cost revenue if the channel works.

- Rules of thumb / checklist
  - First test the channel with high spend *and* high doubt: retargeting, branded search.
  - Freeze promotions and other spend changes in test markets during the test.
  - Read the confidence interval, not just the point estimate; if the lower bound is at or below break-even, be cautious. Plan on the conservative end.
  - Expect surprises in both directions: upper-funnel channels (CTV, YouTube, podcasts, OOH) are often *under*-credited by click attribution and can deserve more budget.

- Failure modes & gotchas
  - Summing platform-reported revenue; trusting in-platform ROAS for retargeting/branded search.
  - Before/after comparisons mistaken for causal evidence.
  - Underpowered tests read as "no effect".
  - (note: Recast sells GeoLift-style tooling; Meta's open-source GeoLift and Google's open-source tools do similar. Branded-search results vary — eBay was a monopoly-strength brand; for small brands, competitors bidding on your name can make brand search genuinely incremental. Test, don't assume.)

- Relevance to Sam
  - Trameter: geo tests are natural for travel because origin markets are geographic. E.g. raise Meta prospecting for a Zanzibar/Ghana tour in some Nigerian states (or UK regions for diaspora) and hold others as control, using daily bookings by traveller origin. The Drive Button channel can be tested the same way: blogger traffic is already a separate channel — compare bookings in markets/articles with buttons vs a holdout of comparable articles without them (or randomise button display per pageview, which is a true RCT and cheaper than geo). Commission margin (not GMV) is the KPI: a 3x "ROAS" on GMV at ~8–10% commission is deeply negative, so incremental ROI must be computed on commission. Low early volume means tests will be underpowered — size them before running and pool weeks; before scale, platform lift tests are acceptable. Watch branded search once the brand is known; and Nigeria's state-level data (Lagos dominates) makes synthetic controls harder — group states into clusters.
  - Tereka: test whether paid installs are incremental to organic/WhatsApp referrals via geo holdouts across states.

## Luke Austin (Common Thread Collective) — Incrementality 101: Everything You Need to Know (https://www.youtube.com/watch?v=DeSdoaLOOoM)
**Run geo-holdout tests to get each channel's incrementality factor (iROAS ÷ platform ROAS), then use those factors to set per-channel platform ROAS targets, re-rank channels, and calibrate the MMM — targets drive budget, not the reverse.**

- Mental models / first principles
  - Measurement hierarchy (bottom → top): surveys/third-party data → platform & multi-touch attribution → marketing mix modelling → experiments. Experiments sit on top because they are designed in advance to isolate one channel at one point in time (causal), whereas MTA/MMM are overlaid on historical data (correlational) and must untangle seasonality, product mix, competitor moves and more.
  - Each channel/tactic has its own gap between platform-reported ROAS and true incremental ROAS; one blended target across channels is therefore wrong.

- Mechanisms
  - Inverse geo-holdout design: pick ~3–5 states (chosen from your revenue data), switch off the channel (here Meta) there for 4–6 weeks; the rest of the country is business-as-usual control. Budget withheld from test states is reallocated to control states, so total spend and business risk barely change.
  - Worked result: holdout in New York, Arizona, Virginia (47 states control). Lost revenue in test states vs counterfactual ≈ $46k (Shopify data); modelled Meta spend there ≈ $16.5k → iROAS ≈ 2.78. Meta's 7-day-click reported ROAS was 2.31 → incrementality factor ≈ 1.2 (Meta *under*-reported). (note: the speaker misstates spend as $165k and the factor as "12.3%" in places; the arithmetic only works as $16.5k and ~120%.)
  - CTC benchmark incrementality factors across their DTC test set (starting points only, vary widely by brand): Meta retention/past purchasers ~60%; Google non-brand ~75%; YouTube ~75%; Google brand ~30% (one example 23%).
  - Target maths: platform ROAS target = blended/iROAS target ÷ incrementality factor. With a 2.5 target and brand search factor 0.23, brand search must show ~10.9 platform ROAS; its reported 5.7 is actually underperforming.
  - Re-ranking example: platform ROAS Google non-brand 3.01 vs Meta acquisition 3.24 (looks equal); after adjustment Google 2.26 vs Meta 3.88 iROAS → shift budget from Google to Meta. Same applies at campaign level.

- Decisions & trade-offs
  - Order of operations: (1) use factors to set channel ROAS targets, (2) use them to analyse performance and reallocate, (3) only then tune an MMM with accumulated geo results.
  - "Efficiency target allocates budget": set e.g. a 1.35 incrementality-adjusted acquisition ROAS for Meta, then spend as much as possible while holding that target; the MMM's monthly split is a starting point that flexes with efficiency.
  - Holdout (lose a little revenue in test geos, but reallocation offsets) vs scale-up tests (spend more in test geos).

- Rules of thumb / checklist
  - Never compare channels on raw platform ROAS; adjust first.
  - Until you have your own reads, use benchmark factors as priors and plan tests to replace them.
  - Retesting over time: factors drift with brand size and mix; build a library of results.
  - Use first-party revenue (Shopify/backend) by geography as the outcome, not platform conversions.

- Failure modes & gotchas
  - Treating historical attribution or MMM alone as causal.
  - High-ROAS brand search and retention campaigns are the most over-credited.
  - (note: a single 4–6 week holdout gives a point-in-time read with a confidence interval the talk doesn't show; check significance and repeat. Benchmarks are from US DTC e-commerce; they won't transfer directly to travel or Africa. "Incrementality factor" is a CTC/Measured term, not a standard statistic.)

- Relevance to Sam
  - Trameter: adopt the "incrementality factor per channel" ledger from day one, even with prior guesses: Google brand search low, Meta retargeting of past bookers low, Meta/TikTok prospecting and YouTube higher, Drive Button blog traffic unknown — test it. Set channel targets on *commission* ROAS: if Trameter needs, say, 1.3x commission-ROAS overall and Google brand's factor is 0.3, brand search must show ~4.3x platform commission-ROAS. Nigeria geo holdouts: Lagos is too dominant to hold out; use clusters of other states (Abuja/FCT, Rivers, Oyo...) or origin countries for diaspora (UK, US, Canada, Ireland) — the inverse holdout with reallocation keeps risk low. Revenue source must be Trameter's own booking records by traveller location, not Meta's pixel.
  - Tereka: same factor logic on cost per *activated* user for Meta vs TikTok vs Google app campaigns.

## Funnel — What is marketing mix modeling? MMM explained in less than 10 minutes (https://www.youtube.com/watch?v=LIQbP8Gv6cQ)
**MMM estimates each driver's contribution to sales from aggregated time-series data (media, seasonality, price, external factors) — privacy-proof and holistic, but a hypothesis generator, not an attribution tool.**

- Mental models / first principles
  - Contribution, not attribution: like rating footballers' share of a win — the scorer isn't necessarily the biggest contributor, and one match tells you little, but seasons of aggregate stats (Moneyball) inform judgement without replacing it.
  - Why now: privacy changes (iOS ATT, cookie loss, consent) mean users drift in and out of tracking; user-level attribution is degrading ("arguably never worked"), so marketers need aggregate methods that don't depend on tracking individuals.

- Mechanisms
  - Model outcome (sales or any conversion) over time against variable groups:
    - Baseline & seasonality (holidays, seasonal patterns).
    - Media: TV, print, outdoor, direct mail, display, search, social, etc.
    - External: pay-day/salary weeks, weather, consumer confidence, competitor activity.
    - Internal: distribution changes, product changes, price changes, sales-process changes, organic content.
  - Fit many candidate models (hundreds/thousands of runs with different weightings) minimising prediction error while maximising "business fit" (plausibility), then select the best representations.
  - Flexible: keep adding variables/initiatives as you learn.
  - Three uses: ROI by channel; forecasting/budget planning (rough, not exact); pricing (how price changes shift outcomes).

- Decisions & trade-offs
  - MMM vs attribution: MMM needs no user tracking and covers offline/organic channels, but needs lots of history and is correlational; attribution is granular and fast but biased and fading.
  - Use MMM outputs to form hypotheses, then test (pairs with geo experiments — see CTC/Recast).

- Rules of thumb
  - List the variables that genuinely matter to *your* business before modelling; missing a major driver (a promo, a price change) mis-assigns its effect to media.
  - Treat forecasts as ranges for planning, not commitments.

- Failure modes & gotchas
  - Expecting MMM to answer user-level or creative-level questions — it can't.
  - Overlooked confounders (salary weeks, weather) get absorbed into media coefficients.
  - (note: this is a light explainer; it skips the core MMM mechanics — adstock/carryover, saturation/diminishing returns curves, multicollinearity between channels that move together, and calibration with experiments. By 2026 the standard open-source tools are Google Meridian (Bayesian, supports experiment priors), Meta Robyn and PyMC-Marketing; calibrating MMM with lift/geo tests is now best practice. MMM needs roughly 2+ years of weekly data or daily data with enough spend variation.)

- Relevance to Sam
  - Trameter: MMM is premature until there's ~1–2 years of weekly spend across several channels with real variation; until then use experiments. But start logging now: weekly spend by channel, bookings and commission, Drive Button impressions/clicks per partner blog, promos, FX rate (naira swings change Nigerian demand and USD prices), Nigerian salary-week timing (end/start of month), public holidays (Detty December, Easter, Sallah), visa-policy news and airline fare shocks. Travel has strong seasonality and long lead times, so adstock/carryover will be large; a December trip may be influenced by September ads. Sam can build a small PyMC-Marketing or Meridian model himself on his laptop once data exists.
  - Tereka: salary-week and January "new year budget" effects are key external variables.

## MASS Analytics — Episode 1: Introduction to MMM (Marketing Mix Modeling Master Classes) (https://www.youtube.com/watch?v=PyFn4C63TRQ)
**Transcript unusable: the stored caption text (~4.9k chars) is a garbled auto-transliteration into Devanagari with repeated "subscribe" noise, so the talk could not be read properly.**

- What is recoverable (low confidence, from fragments): the episode introduces the definition of marketing mix modelling; MMM quantifies the contribution of investment behind each channel, uses that to predict future performance and to optimise budget allocation toward maximum return; mentions sales drivers beyond media (price, distribution, competitors, other factors influencing purchase); hints at diminishing/smaller marginal effects as spend rises; uses a couple of years of data; and trails the next session on carryover ("absorbed"/adstock-type) effects.
- Nothing here adds beyond the Funnel explainer and the (note) above on adstock, saturation and calibration.
- Relevance to Sam: none beyond the Funnel notes; if MMM depth is needed, re-source this series with a proper English transcript.

