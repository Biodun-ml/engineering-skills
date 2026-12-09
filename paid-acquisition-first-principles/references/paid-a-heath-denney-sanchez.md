# paid-a — cross-cutting principles

1. **Optimise for the real business event, never a proxy.** Meta finds exactly what you ask for. Clickers aren't buyers. Use the Sales or Leads objective *and* a matching performance goal. A Leads objective with a "landing page views" goal behaves like a traffic campaign. (Heath, Beginners 2026; Denney: start with a purchase-optimised campaign even as a brand-new brand.)
2. **Optimise for value when conversions differ in worth.** Pass the value via pixel and CAPI and choose "maximise value". You pay a higher CPA for more high-value outcomes. (Heath, Beginners 2026)
3. **About 50 optimisation events per ad set per week is the learning threshold.** Only the optimised event counts. Max ad sets = (weekly budget ÷ CPA) ÷ 50, rounded down, minimum 1. (Heath, Structure 2027)
4. **Consolidate before you fragment.** Low budgets get one campaign and one ad set for the best-selling offer. Add campaigns or geos only as scaling unlocks budget. Consolidated data usually beats tailored messaging. (Heath, Structure 2027; Denney, lean tier)
5. **Creative is the main lever and now acts as targeting.** Post-Andromeda delivery is personalised, so diverse formats, styles and personas let Meta match ads to people. Aim for 20+ distinct ads per ad set over time. (Heath, Structure; Denney: "9/10 times it's a creative problem")
6. **Andromeda merges near-identical ads.** Test big concept differences inside the ad set. Use Meta's Creative Testing tool, which forces spend and splits delivery, for fine variants like hooks, overlays and colours. (Heath, New Way to Test)
7. **Judge tests on cost per conversion, not engagement.** If Meta silently changes the test metric to engagement, your budget or duration is too small for confidence. Extend it instead. (Heath, New Way to Test)
8. **Testing structure should scale with spend.**
   - Under ~$15k/mo: one Advantage+ sales campaign with about 10 creatives, mostly statics.
   - $30–50k/mo: a separate testing campaign (one ad set per concept, 3–6 creatives, $100–200/day, ABO) that feeds winners into the scaling campaign.
   - $1M+/mo: the same structure with 10–20+ tests/week and cost caps.
   (Denney)
9. **Separate testing from scaling once affordable.** Unproven ads can crash a working campaign. (Denney; Heath allows a separate testing ad set only at high volume, e.g. about 200 conversions/week)
10. **Statics first to learn messaging cheaply, then put winning messages into video.** Static archetypes: benefit call-out, us-vs-them, headline, ugly ad, testimonial. (Denney)
11. **The first 3 seconds decide performance.** Re-hooking a proven video (1–2 bodies × about 10 hooks) is the cheapest way to get more from it. Always pair a written hook with a visual or editing pattern-interrupt. Never open straight into the testimonial. (Heath, New Way to Test; Sanchez)
12. **Weekly cadence beats a perfect stack.** Ship a sustainable rhythm, e.g. 2 concepts × 2 written hooks × 2 visual hooks per week (Sanchez), or "a couple of new ads regularly" (Heath's diet analogy). Don't wait for 20 creatives before launching.
13. **Persona hooks:** test a broad universal opener against persona- or benefit-specific openers. Andromeda routes each to matching buyers. (Sanchez; Heath: Meta's AI copy variants are tailored to inferred personas)
14. **Native, human, non-ad-looking content wins in 2026.** Yapper/talking-head, car chats, storytime, evergreen trend formats. Avoid ChatGPT-generic scripts. The edge is in untested ideas taken from organic TikTok. (Sanchez)
15. **Creator infrastructure is a moat.** Long-term creator roster, scripts plus ad-lib freedom, whitelisting / partnership ads through creator handles, a creator-swap test once a concept wins, and a hook database of everything tested. (Sanchez; Heath recommends partnership ads after the basics)
16. **Accept Meta's AI enhancements by default, but act as the filter.** Turn off auto-translate if you can't fulfil in that language. Turn off text-in-media rewrites when exact claims matter. Reject AI images that misrepresent the product or person. (Heath, Beginners)
17. **Measurement gaps distort decisions.** Pixel-only tracking misses about 20–40% of conversions and can't see recurring or later revenue. Use CAPI/server-side events and send back adjusted or LTV values. (Heath, both sponsor-adjacent segments; principle valid regardless of vendor)
18. **Hygiene that can't be undone:** set ad account time zone and currency correctly at creation. Declare Special Ad Categories (finance, housing, employment, politics) or risk losing the account. Use daily budgets over lifetime budgets for flexibility. Don't hand-narrow geo to "rich areas". (Heath, Beginners)

**For Trameter specifically:** a single Advantage+ Sales campaign optimising for booking *value* (commission margin sent server-side via CAPI from Viator/RateHawk confirmations). Geo-split Nigeria/West Africa from UK/US/EU only once volume allows. Run a statics-first launch, then a creator-led yapper/WhatsApp-chat hook pipeline powered by the Riselist creator bench and partnership ads. Test hooks with the Creative Testing tool and judge everything on cost per booking. Tereka likely falls under the Financial Products special ad category.

---

## Ben Heath — The BEST Facebook Ads Tutorial For Beginners in 2026 (https://www.youtube.com/watch?v=dAJyqo6wnq4)
**Tell Meta exactly the business outcome you want (lead or sale), measure it well, and get out of the algorithm's way. Most beginner errors come from optimising for a proxy like clicks or reach.**

- **Mental models / first principles**
  - Meta's delivery system is *literal*: it optimises for exactly the event you name. Ask for link clicks and it finds people who click. Clickers are a different population from buyers. The objective and the performance goal together are the actual instruction to the machine. Everything else is just a hint.
  - Price is set by an auction (supply and demand from advertisers). Cheap inventory is cheap because other advertisers don't want it. "Reservation" buying guarantees lower CPMs by putting you on lower-quality people and placements. Use Auction.
  - Targeting has two tiers: **Controls** (hard limits on location, minimum age, language, excluded custom audiences) and **Suggest an audience** (soft hints on age, gender, interests, custom audiences, which Meta can go beyond). In 2026 targeting is mostly about giving direction. The creative and the conversion signal do the real targeting.
  - Account hierarchy: Business Manager / Business Portfolio holds the Page, the Instagram professional account and the ad account. A campaign holds ad sets, which hold ads. The campaign sets objective, budget type and bid strategy. The ad set sets conversion location, performance goal, audience and placements. The ad sets identity, creative, copy, destination and tracking.
- **Mechanisms**
  - Six objectives: Awareness, Traffic, Engagement, Leads, Sales, App promotion. About 90% of advertisers should use Leads or Sales. Choose Sales if the purchase happens on-site and is tracked. Choose Leads if conversion happens later (a call, a quote).
  - Awareness only pays off with large budgets and long time horizons. The exception is high-ticket expertise brands running an "omnipresent" content approach.
  - Use Traffic only when you cannot track the downstream conversion (for example, the visitor goes to a third-party site you can't instrument). If you do, **exclude Audience Network**, because without a conversion signal Meta spends on the cheapest, junkiest placements.
  - Budget: Campaign budget (CBO) moves money toward the best ad set automatically. Use ad-set budget when you need manual control. Prefer **daily** to lifetime budgets: lifetime spend is lumpy across the flight, and when a fixed-length campaign ends you have to restart and go back through learning. Daily budgets are easier to scale.
  - Bid strategy: "Highest volume" is the default and the recommendation. Cost-per-result goals and bid caps are advanced.
  - Performance goal: "Maximise number of conversions" when every conversion is worth the same. "Maximise **value** of conversions" when values differ (his example: a $200 service vs a $5,000 service, or e-commerce baskets). That requires sending the value with the pixel / CAPI event. You accept a higher cost per result in exchange for more high-value conversions.
  - Optimise for the deepest event that still produces enough volume for Meta to learn. Purchase is best. Fall back to Add to Cart if purchases are too few.
  - Special Ad Categories (finance, credit, employment, housing, social issues / politics) must be declared. Targeting gets restricted, and failing to declare risks having the **whole ad account** disabled, not just the ad.
  - Location: target where customers actually are. Don't narrow to a "rich city" by hand, because Meta will concentrate spend there anyway. Local service businesses should untick "reach people interested in this location". Meta claims it lowers cost per result (~6.7% in his demo), but those leads can't be served.
  - Placements: leave all placements on (Advantage+ placements) for Leads/Sales objectives.
  - Creative: square (1:1) feeds and vertical (9:16) Stories/Reels carry most impressions. Horizontal barely matters. Upload a native asset for each ratio, or rely on Meta's AI expansion.
  - Copy formula, shown with a working ad: call out the audience/problem → agitate → feature + benefit → scarcity/urgency → CTA, all in 2–3 sentences. Up to 5 primary texts and 5 headlines per ad. Meta assigns variants to AI-inferred personas.
  - Advantage+ creative enhancements (overlays, music, text swaps, flex media, animation, AI image variants): accept by default but **act as the filter**. Turn off translation if you can't fulfil in other languages. Turn off text-in-media rewrites when the message must be exact. Reject AI images that misrepresent the product or the person. AI variants work best on product shots and worst when a specific human must appear.
  - CTA button: pick the one that describes the literal next step (Learn more / Book / Get quote / Shop now).
  - Browser add-ons (WhatsApp, call, IG DM) are off by default. He prefers a single path to one action, but notes WhatsApp is dominant in some regions and worth testing.
  - Conversion location for Leads can be website, instant form, Messenger, IG, WhatsApp or calls. Meta can test website + instant form together and route each user to whichever they're likelier to convert on.
  - Ad review takes about 30 minutes, longer for first ads.
- **Decisions & trade-offs**
  - Lead form vs website: forms are lower friction but produce lower-quality leads (implied). Website needs the pixel and a landing page.
  - Existing post vs new ad: new ads give full flexibility and a stronger CTA. Existing posts carry over social proof but have limited options.
  - Strict interest targeting ("further limit reach") usually hurts now. Prefer broad + hints.
  - Brand-safety and inventory filters usually reduce performance. Only big brands should accept that cost.
- **Rules of thumb**
  - Start with a budget you could lose without real damage, but large enough that it "stings" so you stay engaged. There's no universal right number ($10/day to $5k/day).
  - Get the ad account's time zone and currency right on creation, because they are hard to change later.
  - Start with 1 campaign / 1 ad set / 1 ad with multiple text and image variants, then add complexity.
  - Pixel + Conversions API before spending. Check the dataset ID at the ad level. Add UTMs if you cross-check in GA.
- **Failure modes**
  - A correct objective ruined by a wrong performance goal (Leads objective but "maximise landing page views") will behave like a traffic campaign.
  - An undeclared special category leads to account disablement.
  - AI image variants replacing the founder's face on a "work with me" offer, or AI text inventing claims ("5 minutes daily") that the product doesn't deliver.
- **Relevance to Sam**
  - **Trameter:** Use the **Sales** objective with **value optimisation**. Bookings for tours and hotels vary hugely in value, and so does commission. Send `value` (ideally commission margin, not gross booking value) on Purchase via the pixel **and** server-side CAPI from the booking backend. Viator/RateHawk checkout may happen off-site. If you can't see the purchase, you're forced into Traffic, so you must exclude Audience Network and build a server-side postback that sends a booking confirmation as a CAPI Purchase event. Low-volume destinations may need to optimise for a higher-funnel event (search/checkout-initiated) until purchase volume is enough. Turn **off** auto-translate on creative if supply pages aren't localised. For Nigerian traffic, test click-to-WhatsApp as a conversion location for concierge/high-value trips. Set the ad account currency deliberately (USD for global spend vs NGN), because it can't be changed later.
  - **Tereka:** a personal-finance product probably falls under Meta's "Financial products and services" special category. Declare it, expect restricted targeting, and lean on creative to find the audience.

## Ben Heath — The BEST Facebook Ad Campaign Structure For 2027 (New Data) (https://www.youtube.com/watch?v=_9viSgy23N8)
**Consolidate until each ad set can reach about 50 optimisation events per week. Then fill the few ad sets with 20+ varied creatives, so Andromeda's personalised delivery has options to match to each person.**

- **Mental models / first principles**
  - The ad set is the **optimisation unit**. Meta tests hundreds of variables (person, time, placement, location) to find more of your chosen event. It can only learn when that ad set sees enough of *that exact event*. The gap between a fully optimised ad set and a starved one is "massive".
  - Target is **50+ conversions/week per ad set**, counting only the event the ad set optimises for. Add-to-carts don't count toward a purchase-optimised ad set. 35/week is much better than 8/week even if you never reach 50. ROAS at 70 purchases/week is typically much better than at 7.
  - Post-**Andromeda** (Meta's 2025 retrieval/ranking overhaul), delivery is personalised per user. An ad that converts only 3% of the audience still adds conversions, because Meta shows it only to that 3%. Creative diversity therefore acts as targeting.
- **Mechanisms**
  - **Max live ad sets = (weekly budget ÷ average CPA) ÷ 50.** Round down, minimum 1.
    - $1,000/wk at $20 CPA gives 50 conversions, which is **1 ad set**.
    - $4,000/wk at $40 CPA gives 100 conversions, which is **2 ad sets**.
    - $500/wk at $20 gives 0.5, so 1 ad set. 1.3 also means 1.
  - If you don't know your CPA, use a conservative (pessimistic) industry figure. If you do, use the account-wide average, never a cherry-picked 3-day best.
  - Campaigns: one per offer or product range (t-shirts vs hats, service A vs service B). The ad-set budget formula comes *first*. If it says 1, run **one campaign for your best-selling or most profitable thing only**. Expand to other offers once scaling unlocks budget (e.g. $3,000/wk at $20 allows 3 ad sets, so you can add 2 new campaigns).
  - If you have extra ad-set capacity but no other offers, the options are:
    - a separate **testing ad set**, which forces spend onto new creatives and protects delivery of proven ones (only sensible when the main ad set already does, say, 200 conversions/week), or
    - a **geo split**, for markets with very different CPMs or creative response (his example: India vs US) or different local branches.
  - Never split if the formula says you can't afford it. Data consolidation beats tailored messaging.
  - Ads per ad set: "lots", **20+**. 40–50 is fine. The old "max 6 ads per ad set" rule is obsolete since Andromeda.
  - Mix formats and styles: statics (simple and text-heavy), carousels, video. Within video: UGC, founder-led, animated explainer, client testimonial, product demo.
  - **One creative per ad** (don't bundle several assets into one ad unit), so you can read performance by hook or style and iterate.
- **Decisions & trade-offs**
  - Fragmentation buys control and tailored messaging but costs optimisation signal. He says the net cost almost always outweighs the benefit below the threshold.
  - Many ads with a small budget means slow learning per ad. He says accept it, because results still improve.
  - The main known con is that new ads added to a mature ad set may get no spend. He points to a newer Meta feature that guarantees spend on new ads without disrupting delivery, covered in another video. (note: probably the creative-testing tool inside Ads Manager, which reserves a share of budget for new creatives; see onFwSud9C2Y below.)
- **Rules of thumb**
  - Launch with whatever ads you have (he started his community with one phone-shot video), then build to 20+ over weeks.
  - Low spend on an ad doesn't mean it failed. It may be serving a niche very well.
  - Run the formula again whenever budget or CPA changes. Structure should follow economics.
  - Experienced advertisers should test consolidation even if they're sceptical. Habits from the pre-2020 era (one ad per ad set, many interest-split ad sets) now underperform.
- **Failure modes**
  - Spreading under $1k/week across many campaigns produces 3–6 conversions each. Results are noise, decisions get made on flukes, and you end up judging by engagement proxies instead of conversions.
  - Clients insisting on "advertise everything" from day one.
  - Undercounting conversions: blocked tracking loses about 20–40% of events, which leads to killing ads that work and raising CPA (sponsor segment for a third-party attribution tool, skipped, but the underlying point is valid: CAPI / server-side matters).
- **Relevance to Sam**
  - **Trameter:** Apply the formula honestly. At typical tour/activity CPAs (say $15–40 per booking) and a modest budget, Trameter likely gets **one Sales campaign, one broad ad set** at first. Don't split by destination or by supplier (Viator vs RateHawk) until purchase volume supports it. Start with the single highest-converting or highest-commission product line (for example, top city experiences) and add hotels as a second campaign only after scaling. If bookings are too sparse for 50/week, optimise a higher-funnel event that does reach volume (checkout-initiated / search-with-dates), but value-weight it. Creative diversity matters a lot for travel: destination B-roll, creator UGC, carousels of tours with prices, founder/"how Trameter works" explainers, review statics. Geo split is one of the few justified exceptions. **Nigeria/West Africa vs UK/US/EU source markets** have very different CPMs and creative response, so separate them once budget allows (Nigerian CPMs are far lower, so conversions there could hit 50/week cheaply, while purchasing power differs).
  - **Tereka:** one campaign, one ad set, many creatives (Pidgin/English, founder, statics about money "cups"), optimising for sign-ups.

## Ben Heath — The NEW WAY To Test Facebook Ads (Post Andromeda) (https://www.youtube.com/watch?v=onFwSud9C2Y)
**Andromeda groups near-identical ads and lets only one into the auction. Use big creative differences for exploration, and Meta's built-in Creative Testing tool for fine-grained tests (hooks, overlays, colours) that Andromeda would otherwise suppress.**

- **Mental models / first principles**
  - Since Andromeda, Meta treats ads that look visually similar as one "concept". If five ads are small variants, Meta picks one for the auction and the others never get a fair test.
  - Meta does this on purpose: diverse creative reaches different people and fights fatigue. The side effect is that classic iterative testing (same image, new overlay text) silently breaks.
  - Small differences still matter commercially. Overlay text or a hook can swing performance a lot, because it decides whether anyone pays attention. So "just guess the small stuff" is unprofessional.
  - Two-phase testing:
    - **Phase 1, big swings**: image vs video, UGC vs polished vs founder vs demo. These are visually different, so Andromeda tests them naturally inside one ad set.
    - **Phase 2, refinement**: hooks, overlays, background, colour vs B&W, price banner. These need the testing tool, because "the winning happens in the detail".
- **Mechanisms (Creative Testing tool, ad level in Ads Manager)**
  - Compare 2–5 ad versions. It guarantees delivery to the new test ads and **keeps delivery split**: separate audience groups see A vs B, so the comparison is clean.
  - Set the share of the ad set or campaign budget given to the test, and the duration (default 7 days, extendable).
  - **Change the comparison metric**: the default can be cost per post engagement. Switch it to cost per lead or purchase.
  - If Meta auto-switches the recommended metric to engagement after you set budget and duration, that's a hidden warning that you won't get enough conversions for confidence. Raise the budget, lengthen the test, or both.
  - After the test Meta usually shifts spend to the winner, but check this and pause the losers manually. Delivery then returns to normal.
  - **Hook method**: produce 1–2 full video bodies, then record about 10 hooks each (new first ~3 s line or visual), giving about 20 ads. Test hooks with the tool, then put the winning hook into the main ad set next to *very different* concepts.
  - Same-length videos that differ only in the first seconds get merged by Andromeda (not always, but often), which is why the tool is needed.
- **Decisions & trade-offs**
  - Tool vs plain ad set: for very different ads, the plain ad set is fine (delivery overlaps, but that may perform better). Use the tool when you need a strict A/B or near-identical variants.
  - Budget for the test vs main delivery: a larger test share gives a faster answer but risks short-term efficiency.
- **Rules of thumb**
  - Treat creative production like a diet: a schedule you can sustain beats the perfect "20 totally different creatives". Launching with 4 distinct concepts plus a few variants is fine. Adding a couple of new ads regularly compounds.
  - Re-hooking a proven video is the most time-efficient way to get more mileage from it. Don't abandon the hook method because of Andromeda myths.
- **Failure modes**
  - Leaving the metric as engagement leads to declaring a "winner" that doesn't sell.
  - Advertisers getting overwhelmed by the 20+ creatives advice and producing nothing.
  - Under-reporting: in the sponsor segment he says Meta missed £58k of £96k revenue on recurring-billing products, because Meta only sees the first transaction (sponsor plug skipped, but the lesson stands: send LTV/renewal events back server-side).
- **Relevance to Sam**
  - **Trameter:**
    - *Phase 1 concepts* to test as distinct ads in one ad set: destination video (UGC creator on a tour), static price-card ("Lagos to Zanzibar, 4 tours from $X"), carousel of experiences, "how Trameter/Drive Button works" explainer, review/testimonial static.
    - *Phase 2* with the testing tool: price shown vs hidden, naira vs USD pricing for Nigerian audiences, hook lines ("You can visit 12 countries visa-free on a Nigerian passport"), which plugs into the Passport Ladder idea.
    - Always compare on cost per **booking** (or value), not CTR.
    - For low Nigerian budgets, watch for Meta switching the metric to engagement and extend the test rather than call it early.
    - Bookings with later add-ons, repeat trips or cancellations mean Meta's view of value is wrong. Send adjusted or cancelled values server-side via CAPI.
  - **Tereka:** hook-test a single founder explainer with 10 hooks (Pidgin vs English, "Where did your salary go?") using the tool.

## Dara Denney — How to Test Facebook Ads Creatives at Every Budget (2026) (https://www.youtube.com/watch?v=7knQyPYLmfo)
**Creative testing structure should scale with spend. Under $15k/mo it's one consolidated campaign. From $30–50k/mo it's a separate testing campaign that feeds a "winners" scaling campaign. At $1M+/mo the structure stays the same, but test volume, team and refinement rise.** (note: recorded in 2025 and retitled 2026. She refers to "Advantage+ Shopping Campaigns (ASC)". Through 2025 Meta merged ASC into the unified "Advantage+ sales campaign", so the label is dated but the logic holds.)

- **Mental models / first principles**
  - There is no single right structure. The right one depends on budget, because budget decides how many conversions each unit gets and how much isolation you can afford.
  - Creative is the biggest lever on Meta. "9 times out of 10" a failing account has a creative problem, not a structure problem.
  - Keep testing separate from scaling once you can afford it. Unproven ads dropped into a working campaign can crash its performance. She has seen performance "tank" many times after adding a test.
  - A testing mindset, curious about why customers convert, matters more than any single setup.
  - Merchandising is creative too. Testing different product naming, bundles and which products to lead with is where many of her recent wins came from.
- **Mechanisms by tier (e-commerce)**
  - **Lean, about $5–15k/month or less**
    - **One** Sales campaign optimising for Purchase, as an ASC / Advantage+ sales campaign. Never start with Traffic, Engagement or ATC. The algorithm only needs to know the real goal.
    - About **10 creatives** at launch, mostly **statics**, because they're cheap and fast and give messaging learnings that later go into video.
    - Static types: benefit call-out, us-vs-them, headline, "ugly" ad, testimonial. Include any proven organic TikTok/Reels video or existing UGC/founder video.
    - Add 1–2 new creatives per week. Only turn ads off if they miss CPA *and* the algorithm is spending heavily on them.
    - ASC is chosen because it's the most consolidated (exits learning at low budgets), fits more creatives in one unit, and needs no audience or retargeting tinkering. Ideal for solo operators.
  - **Growth, about $1k/day / $30–50k/month**
    - Two core campaigns: keep the ASC as the **scaling campaign**, and add a **manual creative-testing campaign**.
    - **One ad set per test concept**, 3–6 creatives each (3 on tighter budgets, 6–7 with more). About **$100–200/ad set/day**.
    - She prefers ABO (ad-set budgets) in testing to force spend and get a read within a few days. CBO also works (media-buyer choice). Some 6–7 figure brands run a single-campaign method instead.
    - Variations in a test should be **big swings in messaging**, not small tweaks. For video, test different hooks and **different video lengths**.
    - Winners get **duplicated into the ASC**, which becomes a "campaign of winners".
    - Growth comes from both horizontal scaling (more ad sets/campaigns) and vertical scaling (budget increases).
  - **Scale, more than $1M/month**
    - Still usually **one** testing campaign, even at $5M/mo. Agencies that demand their own testing campaign do it for reporting, not performance.
    - Mostly ABO. Often **cost caps** on testing, because target CPA is well known and new creative must beat a strong incumbent library.
    - Tests launch at about **$200/day for ~7 days or until ~$1,000 spent**. Kill early if clearly failing, scale early if clearly winning.
    - The difference is **volume (10–20+ tests/week)** and refinement. Variants become finer (closer tweaks) while new concepts become bigger bets: celebrities, larger influencers, high-production founder ads.
    - The **team composition** changes most.
- **Decisions & trade-offs**
  - ASC-only: simple and consolidated, but hard to isolate which creative won and why.
  - Separate testing campaign: clean reads and protects scaling, but needs budget so each test ad set gets enough conversions.
  - ABO vs CBO in testing: ABO gives fast, forced reads. CBO is more efficient but may starve new concepts.
  - Cost caps: protect efficiency at scale but limit learning and volume. Use them only when the CPA target is reliable.
- **Rules of thumb**
  - Find messaging with statics first, then invest in video.
  - Don't abandon a format just because you haven't found a winner yet. Fix the creative before changing the structure.
  - If an approach keeps stalling, try a different testing structure. Several work.
- **Failure modes**
  - Adding tests to a performing campaign tanks it.
  - Agency-driven campaign sprawl.
  - Testing tiny tweaks too early. Small tweaks are for scale-stage refinement. Early on, take big messaging swings.
  - (note: this partly contrasts with Ben Heath's post-Andromeda advice to keep tests inside one ad set and use the Creative Testing tool. Both agree consolidation comes first at low spend. Her separate testing campaign is for $30k+/mo.)
- **Relevance to Sam**
  - **Trameter:** At launch budgets (very likely under $15k/mo), run **one Advantage+ sales campaign** optimising for booking (value), with about 10 creatives, mostly statics: "us vs them" (Trameter vs searching 5 sites), benefit call-outs (free cancellation, instant confirmation), testimonial statics, "ugly" screenshot-style ads of the Drive Button in a blog. Reuse proven organic travel TikToks from Riselist creators as UGC ads.
  - The "merchandising as creative" insight maps directly onto **bundling tours** (e.g. "3-day Zanzibar: dhow + spice tour + Stone Town, one price") and onto how experiences are named or categorised (connects to the cuisine-categorisation work).
  - Move to a testing + winners structure only at about $30k/mo. For Nigerian naira budgets, the lean tier is the reality.
  - **Tereka:** lean tier, statics-first (money tips, us-vs-them vs spreadsheets/notebooks), one campaign optimising for sign-up.

## Savannah Sanchez (The Social Savannah, via Motion) — 15+ Proven UGC Ad Hooks That Are Working Right Now (https://www.youtube.com/watch?v=76KH-GZZ5w4)
**The first 3 seconds decide everything. Build a library of hooks proven across many accounts, run a weekly cadence of concepts × written hooks × visual hooks, and keep it human and organic-looking: "yapper" UGC, creators' own words, whitelisting.**

- **Mental models / first principles**
  - Mid-2026 paid social rewards content that **doesn't feel like an ad**. The "yapper" format is UGC rebranded: talking to camera, little B-roll, minimal effects, like a friend's recommendation.
  - The commonest mistake is a creator who **jumps straight into the testimonial** without a scroll-stopping open. You need a written hook plus a visual or editing pattern-interrupt in the first 3 s, then the testimonial and value props.
  - **Follow the data across accounts**: a hook that wins for one client is retested on others. Only hooks that win across several brands make her "proven" shortlist.
  - Since Andromeda, **persona-specific hooks** matter. Different openers pull in different buyer segments, and Meta routes each to matching people.
  - Counter-trend for 2026: anti-AI sameness. Many ads now look alike because everyone asks ChatGPT for the same 10 formats. The edge comes from testing **unproven, outlandish** ideas taken from organic TikTok.
- **Mechanisms**
  - **Production model**: a stable roster of about 40 in-house creators and 10 editors. Each client gets up to 12 new ads per week. Long-term creators receive a script *plus* "ad-lib about X" freedom. New creators get a full script (trust has to be built first).
  - **Creator whitelisting / partnership ads**: running ads through the creator's handle as well as the brand page. She says it works even better in 2026.
  - **Inspiration sources**: Motion reports across ~50 client accounts (including ads from other agencies), Meta Ad Library, Foreplay swipe files, TikTok Creative Center "Top Ads" (filter by industry), organic TikTok trends, paid "chronically online" TikTok interns who save scroll-stopping organic posts weekly, DTC Twitter, LinkedIn.
  - **Hook database**: a per-client log of the hook tested each week, linked to the ad, a master list of every hook ever tested, and a shortlist of proven top performers for onboarding new clients.
  - **Hook catalogue (proven as of late June 2026)**:
    - setting yapper (e.g. talking while running)
    - "Oh my god, what is that?" (pulling the product from a bush)
    - "Just found out about X" self-skit (one creator plays both roles)
    - spin-the-bottle choosing the day's activity
    - "Mission: find the perfect X… complete" with a magnifier effect
    - "Everything in moderation except X" with an object grabbed into frame by editing
    - "The happiness entering my body after X"
    - huge bold on-screen text, or handwritten post-it/paper text
    - quick outfit-change transitions on a clap or swipe
    - text-message exchange ("you were in my dream…") from an *evergreen* TikTok trend
    - "X entered the chat / problem left the chat"
    - storytime "As I've gotten older I've realised…"
    - "I exercised my free will a few days ago" followed by the doorbell and package arrival
    - car chats (cars "crushing it", ideally with some B-roll cut in)
    - swipe-through product options removed by an editing trick
  - **Weekly testing framework for brands under ~$100k/mo**: 2 overarching concepts per week. Each gets **2 written-hook variants** (on-screen text in the first 3 s) **× 2 visual-hook variants**. More budget allows 5–10 hook variants.
  - **Creator-swap test**: once a concept wins, re-shoot it with another creator (same format, hook and edit style) to get more scale or find the best-performing face.
  - **Persona hook test**: broad, universal opener vs specific persona/benefit opener (her coffee client: "craving cold brew… thought we were saving money" vs "You can't make good cold brew at home? Challenge accepted", aimed at coffee snobs, coffee-shop replacers and novelty seekers).
- **Decisions & trade-offs**
  - Strict single-variable testing is impractical in paid social, because it needs too many variants. Test at the concept or creator level, holding the format roughly constant.
  - Scripted vs ad-lib: scripts give control. Ad-lib gives authenticity but needs a trusted creator relationship.
  - Trend-jacking: use only evergreen trend formats. Moment-specific trends date fast.
- **Rules of thumb**
  - Always combine a strong written hook with an eye-catching edit in the first frame.
  - Never repeat a hook blindly. Check the database first.
  - Pull inspiration weekly from organic TikTok, not just ad libraries.
- **Failure modes**: testimonial-first openings, ChatGPT-generic scripts that look like everyone else's, one hook variant per concept (a great concept dies because of a weak hook).
- **Relevance to Sam**
  - **Trameter:** Travel lends itself to yapper/storytime and car-chat formats. Examples:
    - "As I've gotten older I've realised trips are better than things…" leading into a Trameter-booked experience
    - "Just found out you can book a Zanzibar dhow trip in naira"
    - "Lagos traffic entered the chat… beach day in Ilashe left the chat"
    - the doorbell gag becomes a booking-confirmation ping on WhatsApp
    - text-exchange hooks styled as WhatsApp chats ("Where are we going for December?"), which are native in Nigeria
  - **Riselist** already gives access to a creator roster. Build a long-term in-house creator bench (Savannah's model) and run **partnership ads** through Nigerian travel creators' handles.
  - **Drive Button blogger partners** could double as whitelisted creators: their posts plus Trameter's bookable link.
  - Keep a **hook database** (sheet: hook, persona, concept, creator, CPA/ROAS) and run 2 concepts × 2 written × 2 visual hooks weekly. Persona hooks for travel: "Detty December planners", Japa-curious visa-free travellers (Passport Ladder), honeymooners, solo female travellers.
  - Mine TikTok Creative Center filtered by Travel, plus organic Nigerian TikTok (consider interns, matching Sam's preference for proactive systems).
  - **Tereka:** yapper/storytime ("As I've gotten older I've realised salary isn't the problem…"), "salary entered the chat / end-of-month broke left the chat", Pidgin text-exchange hooks.

