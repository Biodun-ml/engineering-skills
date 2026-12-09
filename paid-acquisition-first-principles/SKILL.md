---
name: paid-acquisition-first-principles
description: Paid acquisition playbook from 12 videos (Ben Heath, Dara Denney, Savannah Sanchez, Neil Patel, Metics Media, Recast, Luke Austin/CTC, Funnel). Use for any Meta, TikTok or Google ads plan, ad creative or hooks, CAPI tracking, ROAS, budget scaling, incrementality or MMM, even if "ads" isn't said.
---

# Paid acquisition from first principles

This skill turns 12 videos (Meta structure and testing, creative and hooks, Google Search,
incrementality, marketing mix modelling) into working judgment for buying growth profitably and
proving it was incremental. This file holds the playbook, the principles the teachers repeat,
checklists and the Trameter application. `references/` (when present) holds detailed notes for
every video, each credited to its teacher.

Use it whenever money is about to be spent to acquire users or bookings, even if the user
doesn't say "paid": planning a launch, writing an ad brief or hooks, choosing a campaign
structure, setting up pixel/CAPI or Google conversions, reading ROAS, deciding whether to scale,
or asking "did that campaign actually work?".

**How to use it**
1. Follow the launch playbook (section 1) for any new paid programme.
2. Run the checklists (section 3) against the account, brief or measurement plan.
3. For depth use `references/` (`INDEX.md` gives line numbers; or `grep -n -i "keyword"
   references/*.md`). "(note: …)" lines and "Relevance to Sam" parts are helper additions, not
   the speaker's words. Sam's products: Trameter (travel discovery and booking on Viator and
   RateHawk supply, plus the Drive Button widget in travel blogs) first, Tereka (free money
   planner for Nigerians) second. If `references/` is missing, clone `Biodun-ml/engineering-skills`.
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Ad platform features and names change fast (Advantage+ naming, Andromeda behaviour, AI Max,
   testing tools, attribution windows). Check the current interface before prescribing clicks,
   and read section 7 for what changed after the videos.

---

## 1. Launch playbook: plan, brief, test, measure

1. **Write the unit economics first.** Value one conversion at contribution margin, not
   revenue: $100 spend → $200 revenue with $80 COGS is $120 contribution, 1.2x not 2x, only $20
   left after ads. Then allowable CPA, and allowable CPC = CPA × CVR. *(Neil Patel; the CPC
   rearrangement is reviewer arithmetic from his CPA = CPC ÷ CVR)* For Trameter, section 6 Gate 0.
2. **No tracking, no spend.** Install pixel + server-side events (Meta CAPI, TikTok Events API,
   Google enhanced conversions / offline import) and keep campaigns paused until test
   conversions fire. Send a `value` on each purchase so the platform can optimise for value.
   *(Ben Heath — Beginners; Metics Media; note on server-side imports)*
3. **Pick the deepest event that still gets volume.** Sales objective + purchase goal; fall back
   to checkout started or add to cart only if purchases are too few. Never Traffic or Engagement
   unless the conversion truly can't be tracked. *(Heath — Beginners; Dara Denney)*
4. **Size the structure from the formula.** Max ad sets = (weekly budget ÷ average CPA) ÷ 50,
   rounded down, minimum 1. If it says 1, run one campaign for your single best or most
   profitable offer. *(Heath — Structure 2027)*
5. **Launch with what you have, mostly statics.** About 10 creatives, mostly statics (benefit
   call-out, us-vs-them, headline, "ugly" ad, testimonial) plus any proven organic video. Build
   to 20+ distinct ads per ad set over the following weeks. *(Denney; Heath — Structure)*
6. **Run a weekly creative cadence** and a fixed weekly analysis slot before making more
   (sections 2 and 6). *(Sanchez — Motion)*
7. **Judge on cost per conversion or value, never engagement.** Diagnose with thumb-stop vs
   conversion rate, decide with CPA/ROAS on margin. *(Heath — New Way to Test; Evan / Motion)*
8. **Fix after-the-click before raising bids.** Payment options, non-buyer capture, persona
   pages, stage-based remarketing. *(Patel)*
9. **Prove incrementality before you scale a channel hard.** Geo holdout or lift test, read the
   lower bound of the confidence interval, convert it into an incrementality factor, and set
   that channel's platform target from it. *(Recast; Luke Austin — CTC)*
10. **Scale by re-running the formula:** more ad sets, then a separate testing campaign (around
    $30–50k/month), then geo splits or new offers. *(Heath; Denney)*
11. **Log weekly data from day one** so an MMM is possible later: spend by channel, conversions
    and margin, promos, price changes, seasonality, salary weeks. *(Funnel; CTC)*

---

## 2. Principles the teachers keep coming back to

### The machine and the signal
- **The algorithm is literal.** It finds exactly the people who do the event you name;
  clickers are not buyers. Objective + performance goal are the real instruction; a Leads
  objective with a "landing page views" goal behaves like Traffic. *(Heath — Beginners)*
- **Optimise for value when conversions differ in worth.** "Maximise value of conversions" with
  value sent via pixel and CAPI; accept a higher CPA for higher-value outcomes. *(Heath)*
- **50 optimisation events per ad set per week is the learning threshold.** Only the optimised
  event counts. 35/week is far better than 8; ROAS at 70 purchases/week is typically much better
  than at 7. *(Heath — Structure 2027)*
- **Consolidate before you fragment.** Under ~$1k/week spread across many campaigns gives 3–6
  conversions each: noise, flukes, and decisions made on engagement proxies. Data consolidation
  beats tailored messaging. *(Heath — Structure)*
- **Targeting is now a hint.** Use broad + suggestions; keep hard controls only for location,
  minimum age, language and exclusions. Don't hand-narrow geo to "rich areas"; Meta concentrates
  spend there anyway. Leave Advantage+ placements on for Sales/Leads. *(Heath — Beginners)*
- **Measurement gaps distort decisions.** Pixel-only misses conversions (Heath's ~20–40% came in
  a sponsor segment: a vendor claim) and can't see renewals or later value, so you kill ads that
  work. Send adjusted or lifetime values server-side. *(Heath)*

### Creative is the targeting
- **Creative is the main lever.** "9 times out of 10" a failing account has a creative
  problem, not a structure problem. Fix creative before changing structure. *(Denney)*
- **Post-Andromeda, diversity acts as targeting.** Delivery is personalised per user, so an ad
  that converts only 3% of people still adds conversions because Meta shows it to that 3%.
  Aim for 20+ ads per ad set (40–50 is fine); the old "max 6 ads" rule is obsolete. One
  creative per ad so you can read results by hook and style. *(Heath — Structure)*
- **Andromeda merges near-identical ads.** Test big concept differences (image vs video, UGC vs
  founder vs demo) as separate ads in one ad set. Test fine variants (hooks, overlays, colours,
  price banner) with Meta's Creative Testing tool, which forces delivery and splits audiences.
  *(Heath — New Way to Test)*
- **The first frame earns second one.** Many viewers never reach two seconds. Pair a written
  hook with a visual or editing pattern-interrupt; never open straight into the testimonial or
  show the product in frame 1. *(Sanchez: first frame on Motion; hook pairing in hooks talk)*
- **Native beats polished.** Talking-to-camera "yapper" UGC, car chats, storytime, text-message
  exchanges, comment-reply overlays, fake podcast/FaceTime, mixed stills + video. Shoot 9:16
  TikTok-first, reuse on Reels; YouTube in-stream needs 16:9. *(Sanchez)*
- **Sound off by default.** On-screen text for key points only, about 3 words per benefit.
  Avoid worn phrases ("TikTok made me buy it", "game changer"). *(Sanchez — Motion)*
- **Ideas are found, not invented.** Mine TikTok Creative Center Top Ads, Meta Ad Library, swipe
  files and organic TikTok weekly. The 2026 edge is untested ideas from organic, not
  ChatGPT-generic scripts everyone else runs. *(Sanchez)*
- **Persona hooks.** Test a broad universal opener against persona- or benefit-specific openers;
  Andromeda routes each to matching buyers. *(Sanchez; Heath on persona-tailored copy variants)*
- **Statics first, then video.** Statics find the message cheaply; put the winning message into
  video. Merchandising (bundles, product naming, what to lead with) is creative too. *(Denney)*
- **Creator infrastructure is a moat.** Long-term roster (full scripts for new creators, "hook +
  ad-lib" for trusted ones), partnership ads via creator handles, creator-swap tests on winners,
  a hook database; recruit under-10k creators with natural on-camera energy. *(Sanchez)*
- **Accept Meta's AI enhancements by default, but be the filter.** Turn off auto-translate if
  you can't fulfil in that language, text rewrites when claims must be exact, and AI images that
  misrepresent the product or a person. *(Heath — Beginners)*

### Search economics
- **CPA = CPC ÷ CVR.** At $5 CPC, 2.3% CVR → about $217 per customer; 10% → $50. Whoever earns
  most per click can outbid everyone. CVR is the bigger lever than bid tweaks. *(Patel)*
- **Profitable advertisers stack 5–7 post-click factors; failing ones 0–2:** upsell funnels,
  multiple payment options, non-buyer email capture, multi-step checkout with progress bar,
  persona landing pages, behaviour remarketing, video on page, long FAQ/comparison pages,
  testimonials. *(Patel; note: self-reported, correlational survey; test uplifts yourself)*
- **Remove Google's degrees of freedom until you have data.** Search only (no Display/Search
  Partners), AI Max off, auto-apply recommendations off, phrase match, one theme per ad group,
  most specific landing page, negatives from day one, search-terms review twice a week. Start on
  Max Clicks with a CPC cap; move to Max Conversions/tCPA/tROAS once conversions accrue.
  *(Metics Media; "~30+ conversions/month" is a commonly cited rule, not the video's. With
  server-side bookings already firing, starting on Max Conversions is also defensible.)*
- **Judge on margin and long windows.** Track LTV for at least 12 months in B2C; don't kill a
  campaign at 7 days on last click; watch branded-search lift as a sign of unclicked influence.
  *(Patel)*

### Incrementality and measurement
- **Attribution is not causation.** Platforms count conversions after an ad, not because of it.
  Recast's example: Meta $200k + Google $400k + TikTok $100k claimed vs $450k actual. The gap
  grows as the brand grows. *(Recast)*
- **Do the margin maths on incremental revenue.** $10k retargeting, $25k reported at 60% margin
  looks +$5k; if half would have bought anyway it is −$2.5k. *(Recast)*
- **Choose the experiment by trust vs cost.** Platform lift tests: rigorous but the platform
  grades itself. Go-dark before/after: cheap but confounded. Geo tests with synthetic control:
  the practical default, cross-channel, no platform cooperation. *(Recast)*
- **Size tests up front and plan on the lower bound.** Specify KPI, expected iROI, duration and
  budget; a test sized for 3x can't see 1.5x. Use 90+ days (ideally 12 months) of daily revenue
  by region. Freeze promos in test markets. *(Recast)*
- **Test high-spend, high-doubt channels first:** retargeting and branded search are usually
  over-credited (eBay switched off brand search with almost no sales loss). Upper funnel
  (YouTube, CTV, podcasts) is often under-credited. *(Recast; note: for small brands, competitors
  bidding on your name can make brand search genuinely incremental. Test it.)*
- **Inverse geo holdouts cost little.** Switch the channel off in ~3–5 regions for 4–6 weeks and
  reallocate that budget to the rest, so total spend and risk barely move. *(Luke Austin — CTC)*
- **Keep an incrementality-factor ledger.** Factor = iROAS ÷ platform ROAS. Platform target =
  business iROAS target ÷ factor. CTC's US DTC priors: brand search ~0.3, Meta retention ~0.6,
  Google non-brand ~0.75, YouTube ~0.75; his one worked Meta holdout gave ~1.2 (Meta
  under-reported). Rankings can flip after adjustment. *(Austin; note: US DTC priors won't
  transfer to travel or Africa; replace them with your own tests)*
- **Efficiency targets allocate budget.** Spend as much as a channel absorbs at its
  incrementality-adjusted target; MMM gives the starting split. *(Austin)*
- **MMM is aggregate contribution, not attribution.** It models outcomes over time against media,
  seasonality, price, salary weeks, weather, competitors. Uses: channel ROI, rough forecasting,
  pricing. Missing a major driver pushes its effect into media coefficients. *(Funnel; note:
  needs ~2 years of weekly data with spend variation, adstock, saturation and experiment
  calibration; Meridian, Robyn, PyMC-Marketing are the open tools. MASS episode was garbled.)*
- **Measurement maturity ladder:** platform data + first-party revenue → experiments →
  calibrated MMM. Experiments sit at the top for causality; MMM is for planning. *(CTC; Funnel)*

---

## 3. Checklists

**Account hygiene before the first naira or dollar**
- [ ] Ad account time zone and currency set deliberately at creation (hard to change later).
- [ ] Special Ad Category declared where it applies (financial products and services, which
      replaced "Credit" in 2024–25, housing, employment, social issues/politics); failing to
      declare risks the whole account. *(Heath; category name updated by reviewer)*
- [ ] Nigeria: ARCON pre-approval for ads aimed at Nigerians (section 7).
- [ ] Pixel + CAPI live, dataset checked at ad level, UTMs added; value passed on purchase.
- [ ] Daily budgets, not lifetime; Auction, not Reservation; a budget you could lose that still
      stings. *(Heath)*

**Meta structure**
- [ ] Ad-set count from (weekly budget ÷ CPA) ÷ 50, using an honest average CPA.
- [ ] One campaign per offer, starting with the best offer only.
- [ ] Objective and performance goal both point at the real business event.
- [ ] 10+ creatives at launch, 1–2+ new per week, heading to 20+; one creative per ad.
- [ ] If Traffic is unavoidable, Audience Network excluded. *(Heath)*
- [ ] Ads paused only when they miss CPA *and* the algorithm spends heavily on them. *(Denney)*

**Creative brief**
- [ ] Written hook + visual pattern-interrupt in the first frame; product not shown in frame 1.
- [ ] Concept, persona, format, creator, hook logged in the hook database before launch.
- [ ] 9:16 native first; on-screen text for key points; no worn phrases.
- [ ] For high-consideration buys, separate retargeting angles answering price, guarantee,
      quality and testimonial objections. *(Sanchez — Motion)*

**Creative test**
- [ ] Big concept swings in the ad set; fine variants through the Creative Testing tool.
- [ ] Test metric switched to cost per purchase/lead; if Meta flips it to engagement, raise
      budget or extend duration. *(Heath)*
- [ ] Only the hook changes in a hook test; body held fixed; losers paused after. *(Sanchez)*

**Google Search**
- [ ] Created without guidance; Display and Search Partners off; AI Max off; auto-apply off.
- [ ] Phrase match, one theme per ad group, specific landing page per ad group.
- [ ] Negatives from day one; search-terms review twice a week.
- [ ] Real conversions (server-side / offline import of actual bookings with value), not
      thank-you page loads, which double-count. *(Metics; note on late-2026 practice)*

**Incrementality test**
- [ ] Channel chosen for high spend × high doubt.
- [ ] KPI is first-party margin by region, not platform conversions.
- [ ] Power simulated; minimum detectable iROI, duration and spend written down.
- [ ] No promos or other spend changes in test regions during the test.
- [ ] Result read as a confidence interval; factor logged; retest as the brand grows.

---

## 4. Failure modes to hunt for

- Optimising for clicks, landing page views or engagement and calling it performance.
- Many small campaigns, each starved of conversions; "advertise everything" from day one.
- Dropping unproven tests into a working scaling campaign and tanking it. *(Denney)*
- Testing tiny tweaks before big messaging swings; five near-identical ads that Andromeda merges.
- Testimonial-first or product-first openings; one hook per concept, so a good concept dies.
- Launching many tests and never sitting down to analyse which variable moved. *(Sanchez)*
- Producing nothing because "20+ creatives" feels overwhelming; ship 4 concepts. *(Heath)*
- Dashboard tweaking while the landing page converts at ~2%. *(Patel)*
- Spending before checking supplier terms, ARCON approval or the commission maths (section 6).
- ROAS on revenue instead of margin; summing platform-reported revenue.
- Trusting in-platform ROAS for retargeting or branded search; before/after read as causal;
  underpowered tests read as "no effect" *(Recast)*; MMM asked creative-level questions.

---

## 5. Where the teachers disagree, and how to resolve it

- **Testing inside the ad set vs a separate testing campaign.** Heath keeps tests in the main
  ad set with the Creative Testing tool and allows a testing ad set only at about 200
  conversions/week. Denney runs a separate ABO testing campaign at $30–50k/month to protect
  the scaling campaign. Both consolidate at low spend. Resolve by budget: under ~$15k/month one
  Advantage+ sales campaign plus the testing tool; above ~$30k/month add Denney's testing
  campaign feeding a "campaign of winners" (her "ASC" is now the Advantage+ sales campaign).
- **Single-variable testing vs concept-level testing.** The Motion video says change only the
  hook; Sanchez's hooks talk says strict single-variable testing is impractical and tests at
  concept or creator level. Resolve: isolate the hook when re-hooking a proven body (1–2
  bodies × ~10 hooks, Heath); test concepts and creators at concept level otherwise.
- **Hook timing.** "First 3 seconds" (Sanchez's hooks talk, Heath) vs "the first frame matters
  more" (Sanchez on Motion). Treat the first frame as the gate and the first 3 s as the hook.
- **Net-new vs iterations.** Motion: about 6 net-new concepts to 2 hook iterations on winners.
  Hooks talk: 2 concepts × 2 written × 2 visual hooks per week. Both are weekly pipelines; use
  the 2×2×2 grid as the unit and keep most budget for new concepts.
- **WhatsApp add-ons.** Heath prefers one path to one action but says WhatsApp is dominant in
  some regions and worth testing. In Nigeria, test it.
- **Branded search.** eBay says turn it off; the note says small brands with competitors on
  their name may need it. Settle with a geo holdout, not opinion.

---

## 6. Applying this to Trameter (core focus)

Trameter earns a commission on Viator and RateHawk bookings, so every number runs on
**commission margin**, not booking value. A "3x ROAS" on gross booking value at a thin commission
is deeply negative *(Recast notes, For Sam)*. Travellers are the customers; bloggers using the
Drive Button are partners and also a channel to measure.

**Gate 0: can paid pay at all?** *(reviewer arithmetic on Patel's formula)* A $120 tour at 8%
commission earns ~$9.60; at 2% CVR break-even CPC is ~$0.19 on first booking, cheaper than
most travel clicks. Paid prospecting pays only where commission per booking is large (hotels,
multi-day trips, bundles), CVR is high (warm creator traffic, cheap Nigerian CPMs), or repeat
bookings are proven. Run the sum per product line; if it fails, fund the Drive Button,
creators and SEO first. **Read supplier terms too:** Viator's public affiliate terms (Awin) ban
bidding on "Viator", brand-plus-generic and supplier-name terms, PPC straight to viator.com and
ads posing as Viator. Confirm what Trameter's own Viator and RateHawk agreements allow.

**Tracking (week 0)**
- Send a server-side Purchase from the booking confirmation (Viator/RateHawk) via CAPI, TikTok
  Events API and Google offline/enhanced conversions, with `value` = commission net of payment
  fees and refunds. Send cancellations and adjusted values back. *(Heath; Patel; Metics)*
  Reviewer: share one `event_id` between pixel and server events so Meta deduplicates, send
  hashed email/phone for match quality, and only for users who consented (NDPA, GDPR).
- If checkout happens off-site and you can't see the purchase, you are forced into Traffic:
  exclude Audience Network and build the server-side postback before spending more. *(Heath)*
- Too few bookings for 50/week? Optimise a value-weighted higher-funnel event (checkout started,
  search with dates) until purchase volume arrives. *(Heath — Beginners, Structure)*
- Choose ad account currency deliberately: USD for global spend vs NGN. Naira billing on
  Nigerian cards can fail on FX limits, so plan a USD card or reseller. *(Heath; Metics notes)*

**Launch structure**
- One Advantage+ Sales campaign, one broad ad set, optimising for booking value, on the single
  highest-converting or highest-commission line (e.g. top city experiences). Add hotels as a
  second campaign only when the formula allows. Don't split by destination or supplier early.
  *(Heath — Structure; Denney lean tier)*
- First justified split: **Nigeria/West Africa vs UK/US/EU (diaspora and global)**, because
  CPMs and creative response differ sharply. Heath names geo splits as one of the few valid
  reasons to add an ad set. Do it once each side can reach the event threshold.
- Turn off auto-translate unless supply pages are localised. Test click-to-WhatsApp as a
  conversion location for high-value or concierge trips from Nigeria. *(Heath)*
- Google Search: ad groups per destination × product type ("things to do in
  Zanzibar", "Lagos boat tour", "hotels in Victoria Island"), each landing on the matching
  destination or activity page. Unlike local services, use "presence or interest" and target
  origin markets deliberately. Negatives: jobs, free, map, weather, history-only, visa (unless
  sold), plus Viator and supplier names. Hotel Ads and Things-to-do ads need a price/inventory
  feed through an approved integration; as a reseller Trameter may bid against Viator itself
  there, so check eligibility first (reviewer note). *(Metics notes, For Sam)*

**Creative-testing cadence (weekly)**
- Monday: review last week's tests (winning hook, does the body need changing, new top
  spenders), update the hook database (hook, persona, concept, creator, cost per booking,
  commission ROAS). *(Sanchez)*
- Ship 2 concepts × 2 written hooks × 2 visual hooks; keep most new work as net-new concepts.
- Phase 1 concepts as distinct ads: creator on a tour (yapper), static price card, carousel of
  experiences, "how Trameter works" explainer, review static, "ugly" screenshot of the Drive
  Button inside a blog, us-vs-them (Trameter vs searching five sites). *(Heath; Denney notes)*
- Phase 2 with the testing tool: price shown vs hidden, naira vs USD for Nigerian audiences,
  visa-free hook lines tied to the Passport Ladder idea. *(Heath notes)*
- Native Nigerian formats: WhatsApp-styled text exchanges ("Where are we going for
  December?"), "Lagos traffic entered the chat… beach day left the chat", booking confirmation
  as a WhatsApp ping, comment-reply ("how did you book the Lekki to Badagry tour?").
  *(Sanchez notes)*
- Persona hooks: Detty December planners, visa-free/Japa-curious, honeymooners, solo female
  travellers, diaspora visitors. Merchandising as creative: bundles ("3-day Zanzibar: dhow +
  spice tour + Stone Town, one price") and naming. *(Sanchez; Denney notes)*
- Creators: Lagos micro-creators (<10k) for Nigerian travellers; creators in the target market
  for diaspora/global. Run partnership ads through creator handles; Drive Button bloggers double
  as whitelisted creators. Riselist's creator bench can feed this. *(Sanchez notes)*
- High-ticket trips get separate retargeting answering trust: cancellation policy,
  Viator-backed reviews, price vs going direct, naira payment. *(Sanchez — Motion notes)*

**After the click (before raising spend)**
- Payments that fit the buyer: cards + Apple/Google Pay globally; Paystack/Flutterwave, bank
  transfer and USSD in naira. Capture non-bookers by email or WhatsApp ("send me this
  itinerary"), because trips are researched over days or weeks. Persona pages and stage-based
  remarketing (viewed tour → reviews and cancellation; started checkout → price and fees
  reassurance). Use a 12-month LTV window, since travellers rebook. *(Patel notes)*

**Paid vs the Drive Button channel**
- Treat the Drive Button as its own measured channel. The same maths decides both: commission
  per visit = CVR × average commission. Compare it with paid's cost per visit at its
  incrementality-adjusted CVR. *(Patel notes)*
- Measure the button's incrementality with randomised button display per pageview (a true RCT,
  cheaper than geo) or held-out comparable articles. *(Recast notes)*
- Put money into paid when its incrementality-adjusted commission ROAS beats the cost of growing
  the partner network, and into partners when button pages convert better per visit. Re-decide
  as factors come in; don't compare raw platform ROAS against first-party button bookings.

**Incrementality for Trameter**
- Start the factor ledger now with prior guesses: brand search low, retargeting past bookers
  low, Meta/TikTok prospecting and YouTube higher, Drive Button unknown. Example from the notes:
  a 1.3x commission-ROAS target with a 0.3 brand factor means brand search must show ~4.3x
  platform commission-ROAS. *(Austin notes)*
- Geo design: Lagos is too dominant to hold out. Use clusters of other states (FCT, Rivers,
  Oyo…) or diaspora origin countries (UK, US, Canada, Ireland), with inverse holdouts and
  reallocation. Outcome = Trameter's own bookings by traveller location. *(Recast; Austin notes)*
- Early volume makes tests underpowered: size them first, pool weeks, and accept platform lift
  tests before scale. *(Recast notes)*
- MMM is premature until ~1–2 years of weekly multi-channel data. Log now: spend by channel,
  bookings, commission, Drive Button impressions/clicks per partner, promos, FX rate, salary
  weeks, holidays (Detty December, Easter, Sallah), visa news, fare shocks. Expect large
  carryover: a December trip can be shaped by September ads. *(Funnel notes)*

### Tereka (secondary)
Check whether Meta's "Financial products and services" Special Ad Category applies (the notes
assume it does; it is mandatory for US-targeted financial ads, and a free planner aimed at
Nigeria may fall outside it unless it promotes savings, investment or credit). If declared,
expect no age/gender or lookalike targeting. One campaign, one ad set, many creatives (Pidgin
and English, founder, statics about money cups), optimising for activated users, not installs.
Hook-test one founder explainer with ~10 hooks ("Where did your salary go?"); skits, fake
podcast and comment-reply formats suit a free app. Model salary weeks and January budgeting,
and geo-test paid against organic/WhatsApp referrals across states. *(Heath, Sanchez, Funnel,
Recast notes)*

---

## 7. Not covered by the sources, but know this

*Reviewer additions (checked December 2026), not from the videos.*

- **Meta reporting moved.** Meta's "incremental attribution" setting (rolled out 2025) reports
  its own modelled incremental conversions; Seer saw Meta call 87% of conversions incremental
  where GA4 said 67%. Use it as a signal, still graded by Meta. The 7-day and 28-day view
  windows left the Ads Insights API on 12 Jan 2026; rebuild any report that relied on them.
- **Click IDs are fragile.** Safari strips known click IDs (fbclid, gclid) in private
  browsing, Mail and Messages. Keep your own first-party ID and join bookings server-side.
- **Google now automates by default.** AI Max for Search (2025) matches beyond your keywords
  and rewrites assets; Performance Max gained channel reports and negatives; ads appear in AI
  Overviews and AI Mode. Metics' "AI Max off" is right at first; test it later as a lift
  experiment, not on trust.
- **AI assistants are an ad channel.** ChatGPT ads moved from a pilot to a US self-serve beta
  in May 2026 with CPM and CPC bidding plus pixel and Conversions API. Not open to Nigeria;
  for now, being cited in AI answers (seo-content-marketing skill) matters more for Trameter.
- **TikTok mechanics.** Smart+ ≈ Advantage+, Spark Ads ≈ partnership ads, Events API ≈ CAPI.
- **Nigeria-specific rules.** ARCON requires pre-exposure approval of adverts aimed at
  Nigerians, including social and influencer ads (court backed it in April 2025; vetting fees
  were quoted at ₦7,500–₦100,000). Budget ~2 weeks for approval in launch plans. NDPA 2023
  governs sending customer data to ad platforms.
- **Owned channels the funnel depends on.** Non-buyer capture (Patel) means email and WhatsApp.
  Gmail and Yahoo require SPF, DKIM, DMARC, one-click unsubscribe and spam rates under 0.3%
  for bulk senders (Feb 2024), and Outlook followed in 2025. WhatsApp Business moved to
  per-message pricing in July 2025, so marketing templates cost money per send.
- **Fraud and junk inventory.** Network-reported installs and clicks can be invented (Uber
  case below). Prefer platforms with server-side conversions, exclude Audience Network and
  unknown app inventory, and reconcile every platform claim against your own bookings.
- **Payback, not just ROAS.** Track CAC payback months per channel; 14-month payback is a
  financing decision, not a marketing win.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Trivago — buying less traffic on purpose (2018–2019).** Trivago had grown by outbidding rivals
for hotel-search traffic, mostly on Google, and was losing money. It cut and "recalibrated" ad
spend: in Q1 2019 qualified referrals fell 32% and revenue 20%, but ROAS rose from 107.8% to
136.6% and adjusted EBITDA swung from −€21.9M to +€20.9M. **Lesson:** a travel middleman lives
or dies on margin per click; run Gate 0 per product line and cut the clicks that don't pay.
Source: [Trivago profits as it dials down advertising spend (Travolution)](https://www.travolution.com/news/travel-sectors/accommodation/trivago-profits-as-it-dials-down-advertising-spend)

**Airbnb — cutting performance marketing, then quietly rebuilding it (2020–2026).** Airbnb cut
marketing 58% in 2020 and moved to brand; in 2022 its CFO said nearly 90% of traffic was direct.
By 2022 paid search was growing again, and by H1 2026 brand and performance spend rose 32%
against 17% revenue growth. **Lesson:** "direct" traffic can be paid for by earlier brand
spend; judge channels by holdout tests, not by the traffic-source report (section 2,
incrementality). Sources: [Airbnb CFO on brand vs performance (Marketing Week)](https://www.marketingweek.com/airbnb-cfo-performance-brand/);
[Airbnb rebuilt the marketing engine (Skift)](https://skift.com/?p=834765)

**Uber — $100M of app-install ads that did nothing (2017, failure).** After pulling about $15M
of ads over a brand-safety row, Uber saw no drop in sign-ups. Its team found networks reporting
more clicks than they had users and claiming organic installs; Uber then cut about two-thirds
of a ~$150M budget with no loss and sued for ad fraud. **Lesson:** a switch-off is a cheap
incrementality test; reconcile every network's claims with your own bookings before scaling,
and keep Trameter off unknown app and affiliate inventory. Source: [Uber was swindled out of $100m in ad spend (The Hustle)](https://thehustle.co/01072021-uber-ad-spend)

**Procter & Gamble — cutting $200M of digital that was barely seen (2017).** Viewability data
showed an average mobile-feed ad view of 1.7 seconds. P&G cut $200M of digital spend and moved
the money to channels that reached its audience (TV, audio, e-commerce media), reporting no
sales damage. **Lesson:** an impression is not attention; the first-frame rule (section 2)
exists because most views end in under 2 seconds. Source: [P&G says cut digital ad spend by $200 million (Reuters via Yahoo)](https://uk.finance.yahoo.com/news/p-g-says-cut-digital-190534035.html)

**Netflix — geo experiments and quasi-experiments for marketing (2010s–2026).** Netflix
randomises campaigns at the smallest unit where it can buy media (often a TV market), re-draws
cells until they balance, and reads results with difference-in-differences. Its Quasimodo tool
switches ads on and off across markets so each toggle adds a read. **Lesson:** when user-level
tests are impossible, Recast's geo method is how the biggest advertisers do it; Trameter can
toggle spend across Nigerian state clusters or diaspora countries the same way. Source: [How
Netflix measures marketing channels (CMSWire, summarising the Netflix Tech Blog)](https://www.cmswire.com/digital-marketing/how-does-netflix-measure-marketing-channels-a-b-testing-misses/)

**Jumia — cutting paid growth in Africa to survive (2023).** Facing naira and other currency
devaluations, Jumia cut sales and advertising expense 63% year on year and reduced customer
incentives. Orders fell only 4% and GMV 8%, but active customers fell 16% to 2.3M, while losses
shrank sharply. **Lesson:** much bought demand in Nigerian e-commerce was not incremental, but
deep cuts shrink the customer base; for Tereka and Trameter, geo-test before cutting or scaling,
and log FX as a driver. Source: [Jumia reduces losses by over 90% (TechCrunch)](https://techcrunch.com/2024/02/15/jumia-reduces-losses-by-over-90-amid-focus-on-restoring-order-and-gmv-growth)

---

## 8. Where to look in `references/`

| File | What it covers |
|---|---|
| `paid-a-heath-denney-sanchez.md` | Ben Heath ×3 (Meta beginners setup, 2027 campaign structure and the 50-events formula, post-Andromeda testing with the Creative Testing tool), Dara Denney (creative testing by budget tier), Savannah Sanchez (15+ UGC hooks, weekly hook framework, creator roster, hook database) |
| `paid-b-motion-patel-media-recast-austin-funnel.md` | Sanchez on Motion (12 TikTok/Meta formats, thumb-stop vs CVR), Neil Patel (CPA = CPC ÷ CVR, nine post-click factors, margin and LTV), Metics Media (controlled first Google Search campaign), Recast (incrementality, geo tests, synthetic control), Luke Austin/CTC (inverse geo holdouts, incrementality factors), Funnel (MMM explained), MASS Analytics (MMM intro, transcript garbled) |
| `INDEX.md` | Every video with its line number |
