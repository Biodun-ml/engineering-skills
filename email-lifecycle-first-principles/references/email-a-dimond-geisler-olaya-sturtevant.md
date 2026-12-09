# email-a — cross-cutting principles

1. **Flows before campaigns.** Build the behaviour-triggered core first — welcome (non-buyers), abandonment (browse → cart → checkout, deeper = higher yield), post-purchase — then add campaigns. Converters exit pre-purchase flows immediately. *(Chase Dimond — Email Marketing Course; Chase Dimond — Gumroad interview)*
2. **Owned channel, first-party data.** Social rents attention; email (and in Nigeria, WhatsApp) owns the relationship and the behavioural data. Healthy e-commerce reference: ~20–30% of revenue from owned channels. *(Chase Dimond — Gumroad)*
3. **Clicks are a silent survey.** Tag links/tiles (destinations, categories) so every click writes an interest property; behaviour beats stated preference. Store votes, replies and return reasons as properties and reflect them back. *(Chase Dimond — Gumroad; Val Geisler — Loop)*
4. **One job per email, sequenced like a dinner party:** welcome → value → product → more value → bonus to act → return invite. Value before pitch; non-generic subject lines; one CTA. *(Val Geisler — Dinner Party Strategy)*
5. **Split post-purchase into moments:** pre-delivery (educate, prevent regret), post-delivery/use (care, other uses, review after use), long-term (referral/loyalty only after experience). For travel: post-booking/pre-trip, in-trip, post-trip. *(Val Geisler — Loop; Chase Dimond — Course, 21-day review timing)*
6. **Make people feel seen and heard.** Send from a named person, ask a question in the welcome email, use plain text as a deliberate pattern interrupt; replies build loyalty *and* deliverability. *(Val Geisler — Loop; Max Sturtevant; Nicolas Olaya)*
7. **Letting people step back makes money.** "Opt out of the sale emails but stay subscribed" emails before peaks drive sales and grateful replies, and cut complaints. *(Val Geisler — Loop)*
8. **Engagement is the north star for both retention and inbox placement.** Repeat purchase rate is the hard metric; clicks, replies, logins are the leading ones. Repeated billing-page visits signal churn. *(Val Geisler — Loop; Max Sturtevant; Nicolas Olaya)*
9. **Frequency is fine when it's segmented.** 2–5 campaigns/week, rotating content types, spread across segments so no one gets all; engagement-tiered frequency (30-day engaged most often; 3–6-month inactives ~weekly; 90–180+ days → sunset). *(Chase Dimond — both; Nicolas Olaya)*
10. **Hype before the launch, compress during the peak.** Build in public, announce dates, waitlist (SMS/WhatsApp), calendar reminder, hard deadline; per-channel codes for attribution. During peaks, roughly halve abandonment delays and update pop-up offers; cool off discounts afterwards. *(Chase Dimond — Gumroad)*
11. **Delivered ≠ inboxed.** Measure placement (seed tests monthly, Google Postmaster weekly, per-mailbox-provider metrics) rather than delivery rate. *(Nicolas Olaya; Max Sturtevant)*
12. **Authenticate on a dedicated sending domain:** SPF + DKIM + DMARC (DMARC most often missing), plus one-click unsubscribe — mandatory for bulk senders at Gmail/Yahoo/Outlook. *(Nicolas Olaya; Max Sturtevant; note added re one-click unsubscribe)*
13. **Clean monthly, sunset first.** Suppress hard bounces/complainers and long-term unengaged (exclude Apple privacy opens; require no clicks/site activity/orders) after a 2–3 email re-engagement. A smaller engaged list beats a big dead one, because low reputation hurts delivery to everyone. *(Nicolas Olaya; Chase Dimond — Course)*
14. **Warm up and stay consistent.** New domain, new ESP, or returning from dormancy: start with the most engaged (~500–1,000), send several times a week, widen when engagement holds (~60% opens on several sends), accept dips. Avoid volume spikes; send ≥2/week once warm. *(Max Sturtevant; Nicolas Olaya)*
15. **Thresholds to watch:** spam complaints target <0.1%, hard ceiling 0.3% (Google); bounces <2%; unsubscribes <0.3% (rising = fatigue); seed-test spam placement <5% good, >20–30% crisis. *(Nicolas Olaya; Max Sturtevant; corrected per Google bulk-sender guidance)*
16. **Content is a deliverability lever.** Friend-to-friend subject lines (avoid habitual SALE/FREE/caps), compressed images, plain-text mix, ask subscribers to add you to contacts / move you to Primary, ask for replies. *(Max Sturtevant; Nicolas Olaya)*
17. **Opens are unreliable after Apple MPP.** Segment and judge by clicks, site activity, bookings and replies; treat open-rate benchmarks from older talks as inflated or obsolete. *(Chase Dimond — both, outdated; Nicolas Olaya)*
18. **Returns/cancellations continue the relationship.** Use the reason to suggest an alternative; send proactive "known issue" notes to everyone who bought an item with a common problem. *(Val Geisler — Loop)*
19. **Incentives: exclusivity over discounts for VIPs; small, cheap sweeteners for win-back.** Engagement-based VIP tiers; trial extensions instead of big giveaways; cross-brand code swaps instead of generic giveaways. *(Chase Dimond — Gumroad & Course; Val Geisler — Dinner Party)*
20. **Ship simple, then iterate.** A plain two-email abandonment flow beats nothing; revisit sequences that are years old; test long vs short and designed vs plain. *(Chase Dimond — Course; Val Geisler — Dinner Party)*

**Trameter takeaway in one line:** Authenticated, warmed, engagement-segmented email from day one; booking-abandonment and trip-lifecycle flows (pre-trip education → in-trip help on WhatsApp → post-trip review and rebook) first; a dinner-party onboarding for Drive Button bloggers; click-tagged destinations to build interest profiles; and Nigerian realities (Gmail/Yahoo typos, data-light emails, WhatsApp quality ratings) built in.

---

## Chase Dimond — Email Marketing Course for Beginners (Email Marketing Explained) (https://www.youtube.com/watch?v=GuIFQwMsJgs)
**Core idea in one line:** Build the three behaviour-triggered flows first (welcome, abandonment, post-purchase), then layer a varied, segmented campaign calendar on top, and protect deliverability by never blasting the whole list.

- **Mental models / first principles**
  - Three email types, kept distinct: *campaign* = one-off send to a group; *flow* = automation fired every time a behaviour occurs; *transactional* = automated post-purchase service mail (order/shipping confirmation), usually sent from the store platform, not the ESP.
  - The funnel narrows at every step (home → category → product → add to cart → start checkout → buy). Each drop-off point is a different intent level and deserves its own recovery email: browse abandonment (viewed product only), cart abandonment (added to cart), checkout abandonment (started checkout). The deeper the drop-off, the higher the intent and the higher the recovery yield.
  - Flows compound because they fire forever without new work; campaigns are where you vary content and spend list attention.
  - A converter must exit pre-purchase flows immediately and move into the post-purchase flow (flow exit / branch on "placed order").
- **Mechanisms**
  - *Welcome series (non-buyers), 4 emails* (example: Magic Spoon cereal): (1) welcome, thanks, deliver the pop-up incentive (e.g. 10% off), brand intro, soft CTA; (2) brand story and "why us over competitors" — a comparison graphic vs unnamed competitors (3g vs 21g net carbs); (3) social proof — reviews, press logos, endorsements, retail footprint, best sellers, harder CTA; (4) community/founders — founder photo, "ask us anything" reply-to-founder CTA, follow on social. Sets tone and gets the reader used to hearing from you.
  - *Abandoned checkout, 2 emails*: (1) reminder of items left + trust (reviews), dynamic product block, deep link straight back into checkout; (2) same dynamic block plus brand/quality education. Benchmarks from one client over 30 days: email 1 ~51% open, ~20% click, ~10% of *recipients* purchased, $59.2k revenue; email 2 ~41% open, ~13% click, ~5% placed order; ~3,000–3,500 recipients total generated ~$83k. Message: ship something simple now, iterate later.
  - *Post-purchase, 3 emails* (weighted blanket brand): (1) genuine thanks plus "how to use it while you wait" — three use cases; this cut returns and support tickets; (2) review request incentivised by a prize draw, asking for photo/video/comment *on a Facebook ad post* so the social proof lives on the ad and lowered CAC; (3) sent ~21 days after order (enough time to use the product): founder check-in, review on third-party review sites (because buyers of $100–500 items research there), follow on social.
  - *Campaigns*: 2–5 per week, segmented so no single person gets all of them; plan 2–4 weeks ahead. Rotate content buckets: launches, influencer/celebrity, holidays (1–2 usable per month), promos (e.g. tiered scarcity: BOGO only 20 codes, 30% off 25 codes, 12% off 30 codes), education/blog repurposing, giveaways, bundles ("build your own bundle"), gifting, current events (fast-turn sends after a final/match result).
  - *Segmentation*: engaged-in-last-X-days, VIPs, gender, geography, past purchasers of specific products; RFM (recency, frequency, monetary) as the organising model.
  - *List cleaning*: removes deadweight that harms account health and that you pay for (ESPs bill per profile).
  - *Giveaway hack*: replace generic giveaways (attract freebie-seekers) with brand-to-brand cross-promotion exchanging discount codes — gets new-audience reach but with direct-response intent.
- **Decisions & trade-offs**
  - Giveaways: reach vs list quality. Prize must be relevant to what you sell or you acquire the wrong list.
  - More campaigns = more revenue only if segmented; volume to the whole list burns deliverability.
  - Education emails matter more for high-AOV or habit-forming products (reduce returns, buyer's remorse).
- **Rules of thumb**
  - Set up welcome → abandoned checkout → post-purchase before anything else.
  - Deep-link recovery CTAs to the exact step they left; use dynamic product blocks.
  - Send review requests only after the customer has had time to use the product.
  - Historical open-rate guide: ≥20% healthy, 10–20% room to improve, <10% you are in deliverability trouble.
- **Failure modes / gotchas**
  - Batch-and-blast to the full list → spam placement.
  - Same message type over and over (sale after sale) → fatigue.
  - (note: talk is 2021–22. Apple Mail Privacy Protection makes opens unreliable — segment on clicks, site activity and purchases instead; he acknowledges this. AMP for email never got broad adoption — Gmail/Yahoo/Mail.ru only, sender registration needed — so treat interactive AMP carousels as niche in 2026. Gmail/Yahoo bulk-sender rules from 2024 now make authentication and one-click unsubscribe mandatory, which this talk predates.)
- **Relevance to Sam**
  - Trameter maps cleanly: browse abandonment = viewed a tour/hotel; cart abandonment = selected date/room; checkout abandonment = entered traveller details. Build the checkout-abandonment email first with a deep link back into the RateHawk/Viator booking step and a dynamic block (photo, date, price, rating). Travel prices/availability change, so the email should re-fetch live price at send time or state "price may have changed".
  - Post-purchase for travel = pre-trip education (what to bring, meeting point, how to use the voucher) — the "use it while you wait" email that cuts support tickets — then a review request timed *after* the trip date, not after booking date.
  - Welcome series for travellers who arrive via a Drive Button on a blog: email 2 "why book through us", email 3 social proof, email 4 a founder/reply-to email works well for a young brand.
  - Campaign buckets translate: holidays/long weekends (Nigerian public holidays, Detty December, Easter, Sallah), current events (AFCON, concerts), gifting (couples' getaways for Valentine's).
  - Cross-promotion hack fits Drive Button partners: co-branded offers with bloggers/brands instead of generic giveaways.
  - In Nigeria, mirror the critical transactional and abandonment messages on WhatsApp (higher read rates), but keep email as the system of record.
  - Tereka: a 4-email welcome (why, story, proof, founder) is directly reusable; "abandonment" = started setting up cups but did not finish.

## Chase Dimond (interviewed by Gumroad) — How to Use Email to Drive Revenue with Chase Dimond (https://www.youtube.com/watch?v=sUW_PhmT-UY)
**Core idea in one line:** Social is rented traffic; email is the owned, data-rich conversion channel — so build hype before launch, tag clicks to learn intent, treat engagement as a VIP signal, and compress automations during peak sale windows.

- **Mental models / first principles**
  - *Owned vs rented land*: social drives traffic, email converts and nurtures. Email wins because you know each person's behaviour (pages viewed, cart, spend, last click) and can hit "right person, right time, right message" at scale. With iOS 14.5 and privacy changes masking top-of-funnel data, zero- and first-party data becomes the asset.
  - Low campaign frequency is a self-inflicted wound: with 15–35% campaign open rates, a subscriber sent three emails may see only one. Marketers under-send because they project their own inbox annoyance.
  - Good marketing rescues a decent product; a great product with bad marketing is never found. Launch earlier, collect real feedback, and reuse the customer's own words in copy.
  - Clicks are more truthful than stated preferences — behaviour is a silent survey.
- **Mechanisms**
  - *Launch case study* (92-page Black Friday PDF): ~$80–85k in 24 hours, ~273 sales at ~$374 (50% off $749). ~80% of success was pre-launch work: built in public from August (asked "would you pay for this?", teased screenshots for weeks), announced the date a week out, a launch-only SMS list (~300–400 people), "50% off for 24h, never again", a calendar-invite link so people got a notification at go-live. Per-channel codes for attribution: email 71 first-day sales, Twitter 28, SMS 19, Instagram 12, affiliates 10+4, YouTube 3, calendar invite 2, Facebook/LinkedIn 2 each. Overall ~60–70% of revenue from email, including later sends at smaller discounts.
  - *Click-tagging for segmentation*: tag every nav link and category tile in emails (e.g. 9 best-selling T-shirt categories in the welcome series) so a click auto-assigns an interest; then send that interest's products (e.g. "men's favourites under $30, cheapest first").
  - *Engagement VIPs*: alongside spend-based VIPs, create a tier for people who open/click/reply/browse a lot but buy rarely. Reward with exclusivity (early access, founder access, limited drops) rather than deeper discounts — exclusivity motivates VIPs more than price.
  - *Problem-meets-solution email*: name the pain in customer language, show how the product removes it, picture the life after, add an offer. Customers often reveal unexpected use cases that open new segments.
  - *Benchmarks*: a healthy store gets ~20–30% of revenue from email (range 15–40%; higher for ad-restricted categories).
  - *Core trio*: welcome for non-buyers (answer "what's in it for me", deliver promised incentive), abandoned checkout (several emails, dynamic product), customer thank-you (gratitude, reduce remorse, how to use). Campaigns 2–5/week.
  - *Peak-season mechanics*: in the week around Black Friday/Cyber Monday, send ~1 campaign/day; tease VIPs early. Halve abandoned-cart delays — normally ~2–4h / 12–24h / 24–48h; during the sale ~15–60 min / ~12h / ~24h — otherwise the best-offer email lands after the sale ends. Update pop-up offers to match the live promotion (don't show 10% when the sale is 30%). After the peak, cool off discounts for weeks and switch to stories, education, feedback requests.
  - Benchmark discounts against 2–3 chosen competitors — too generous leaves money; too stingy loses the sale.
  - *Minimal creator setup*: deliver the lead magnet in email 1, then 1–2 emails introducing paid offers; post-purchase sequence for feedback/reviews/cross-sell (he has ~1,500–1,600 buyers but ~2,500–2,600 copies sold — repeat buyers come via email). One campaign/week is fine; resend winners; plain text is fine. Write as email first, then repurpose into threads, posts and video scripts.
- **Decisions & trade-offs**
  - Higher frequency raises unsubscribes somewhat; accepted during peak because customers expect it and absence leaves money behind.
  - Designed vs plain-text: designed for e-commerce brands; plain text for personal/creator brands.
  - Promotions tab: not ideal but not fatal — most commercial mail lives there.
- **Rules of thumb**
  - Give each channel its own code to measure attribution.
  - Hype before launch; the launch day is too late to start marketing.
  - Flow emails exit on conversion.
  - Follow a few benchmarks closely rather than everyone loosely.
- **Failure modes / gotchas**
  - Ignoring buyers after the purchase; buyers become repeat customers, affiliates, referrers, clients.
  - Batch-and-blast with no segmentation is the fastest route to spam.
  - Stale automations during peaks (slow timing, outdated offer).
  - (note: 2021 interview. Apple MPP has now been widely adopted, so opens are inflated across most Apple users — he expected limited impact; in 2026 use clicks/conversions. AMP-in-email and in-email checkout never became mainstream. Calendar-snack-style invite tools still work but be wary of spam complaints from unsolicited ICS files.)
- **Relevance to Sam**
  - Trameter: the "hype before launch" pattern suits seasonal drops — e.g. a Detty December / Easter getaway collection announced weeks early, waitlist on WhatsApp (Nigeria's equivalent of his SMS list) plus email, a calendar reminder, and a hard deadline. Use per-channel codes (email, WhatsApp, Instagram, each Drive Button blogger) for attribution — this also gives blogger partners proof of their contribution.
  - Click-tagging is ideal for travel: tag destination/activity-type tiles in the welcome email (beach, safari, city breaks, food tours; Lagos, Zanzibar, Dubai, Accra) to build interest profiles without a survey; then feed browse-abandonment and inspiration campaigns.
  - Engagement VIPs → early access to limited deals/new destinations; for Drive Button bloggers, "top partner" tier with early features rather than higher commission alone.
  - Peak-period compression applies to travel flash sales and holiday booking rushes; for live inventory, the abandoned-booking timing should be short anyway because prices/availability move.
  - Target: track what share of Trameter booking revenue comes from owned channels (email + WhatsApp); 20–30% is the e-commerce reference.
  - Tereka: launch-hype plus email-first content repurposing (email → LinkedIn/TikTok script) is directly usable; engagement-based tiers fit a free product with no spend data.

## Val Geisler (interviewed by Loop) — Retention Email Tactics and Strategies with Val Geisler (https://www.youtube.com/watch?v=ALT-pcEF3WE)
**Core idea in one line:** Retention is earned by making customers feel seen and heard at each real journey moment — split post-purchase into pre-delivery, post-delivery and long-term use, invite replies, and even help people disengage — because engagement is both the retention signal and the deliverability signal.

- **Mental models / first principles**
  - Thought experiment from her SaaS days: "if we switched off all acquisition, how would we grow recurring revenue?" Forces focus on onboarding and relationship with existing customers. You cannot retain someone you never properly welcomed.
  - Why retention matters more now: rising CAC, privacy changes limiting ad targeting (good for consumers, bad for brands), and a pandemic wave of new online buyers to keep.
  - "Subscription" is a cadence, not "monthly": quarterly, seasonal, annual. Decide from repeat-purchase data (how often loyal customers rebuy) plus what customers actually ask for. Pilot with your most loyal customers as a beta.
  - North star: *engagement with the brand* (click-throughs, SMS replies, account logins) as the soft leading indicator; *repeat purchase rate* as the hard metric.
  - Everyone wants to feel seen and heard — brands that reflect back what a customer said/clicked create switching cost.
  - Retention is a mindset across email, CS, product and website, not one person's job (though one person may own reporting).
- **Mechanisms**
  - *Churn leading indicator (SaaS)*: visiting the billing page more than once in ~30 days without changing anything → flag as churn risk.
  - *Second/third purchase thank-you*: different copy from the first ("thanks *again*"); ask for the review on the second purchase, never before the product arrives.
  - *Opt-out-of-the-sale email*: before Black Friday (and Mother's/Father's Day) send 1–2 emails previewing the deals and offering a single CTA — opt out of the promo emails but stay subscribed. Every send still produced sales (people clicked the logo and shopped), and one brand got 25+ grateful replies the same day; repliers become loyal.
  - *Question in the welcome email*: deliver the promised code, then ask a question — from a named person, not the brand. Can be off-topic (office debate: best snack?) — either reply (conversation + deliverability) or a click-to-vote multiple choice that becomes a profile property you reference later ("we know you're team PB&J").
  - *Plain text as a pattern interrupt*: rare in e-commerce, so it feels human and loads instantly. Everlane pattern: designed launch email on Thursday, two-paragraph plain-text "in case you missed it, here's what people are saying, few left" on Sunday. Hedges against people who missed the first format.
  - *Three post-purchase flows* (not one): (1) post-purchase/pre-delivery — education to prepare for arrival (Brooklinen: how to wash sheets for softness, expect a smell; yoga mat: air it out first) to prevent regret; (2) post-delivery — other ways to use it, care, review request once used; (3) long-term usage — referral/loyalty asks only after they've experienced the product (not a "give $20, get $20" pop-up on the confirmation page).
  - Transactional emails are perceived differently; marketing asks during pre-delivery feel like bothering, education does not.
  - *Returns as a continuation*: on return initiation, use the return reason to suggest an alternative or offer a consult (virtual stylist). Proactive fit email (Outdoor Voices): to everyone who bought a known-to-run-small item, shortly after delivery, plain text: "this runs small, sizing up helps, free exchanges" — ideally on delivery day.
  - Research competitors' retention by *buying their product* and experiencing their post-purchase emails/SMS; reallygoodemails.com for examples.
- **Decisions & trade-offs**
  - Designed vs plain text: keep templates but deliberately use plain text for relationship and resend moments; luxury/logo-driven brands are an exception.
  - Pushing subscriptions hard vs optional (Olipop is hands-off, which makes it more appealing).
  - Dedicated retention hire vs retention baked into email/CS roles — depends on org size and whether subscription is strategic.
- **Rules of thumb**
  - Send engagement asks from a person.
  - Every email does not need a purchase CTA; relationship emails still generate revenue.
  - Ask for reviews after use; ask for referrals after experience.
  - Store every click/vote/return reason as a profile property and reuse it.
- **Failure modes / gotchas**
  - Subscriptions that oversupply (customers forced to pause/skip repeatedly) → bad experience and churn.
  - Relying only on receipts in the pre-delivery gap → buyer's remorse as the charge shows but the product hasn't come.
  - Sending the helpful fit email too late (after the return was already started).
  - (note: her claim that engagement from other recipients keeps your mail in less-active inboxes is a simplification; mailbox providers weigh both domain-level and per-recipient engagement. Sending persistently to non-engagers still hurts — sunset them.)
- **Relevance to Sam**
  - Trameter's equivalent of the three post-purchase flows is the trip lifecycle: (1) post-booking/pre-trip — voucher, meeting point, what to pack, weather, visa/entry reminders, local tips, "add an airport transfer" only as help; (2) in-trip — day-of reminders, support contact, WhatsApp for real-time; (3) post-trip — review request after the activity date, then rebook/referral. The pre-trip gap between paying (often weeks ahead) and travelling is exactly her "pre-delivery regret window" — fill it with anticipation content.
  - Proactive "known issue" messages map to travel: activities that often run late, require ID, or have a strict dress code — message everyone booked on that product.
  - Cancellations/refunds: use the reason to suggest an alternative date/activity rather than ending the relationship.
  - Welcome email question: "Where's the next trip you're dreaming of?" (click-to-vote destinations) → profile property for inspiration campaigns; send from a named person.
  - Opt-out-of-promo emails suit Detty December / holiday sale bursts and lower complaint rates.
  - Drive Button partners: track partner engagement (dashboard logins, widget installs) as the leading churn indicator; a partner checking payouts repeatedly without growth may be about to remove the widget.
  - Buy from competitors (GetYourGuide, Viator, Booking.com, Wakanow, Travelstart) to audit their lifecycle messages.
  - Tereka: engagement (logins, cups updated) is the north star; reply-to questions in onboarding help both insight and deliverability.

## Val Geisler (MicroConf, Rob Walling channel) — The Dinner Party Strategy: A SaaS Customer Onboarding Framework (https://www.youtube.com/watch?v=hI9Msr4ZVAo)
**Core idea in one line:** Structure an onboarding (or any) sequence like hosting a dinner party — welcome, appetiser (value), main course (product), side dishes (more value), dessert (bonus to act), return invitation (win-back) — giving each email one job.

- **Mental models / first principles**
  - Most SaaS companies under-email during the trial: her audit examples got 2–4 emails across a 14–30 day trial; one paid tool sent so little she forgot she was subscribed (and nearly forgot to cancel — silence breeds churn or forgotten accounts).
  - "Not bothering people" comes from relevance, not low frequency.
  - No universal right answer; email is a testing medium, and onboarding sequences go stale — revisit any written years ago.
  - A metaphor gives each email a job, which also limits distractions in each one.
- **Mechanisms (the six courses)**
  1. *Welcome*: personal and casual. Avoid "Welcome to [Brand]" — the most common subject line, so anything else stands out. Example: Drift's "just saying hey" with a low-production founder video.
  2. *Appetiser — value first*: help the customer get a result (a proposal tool explaining templates, the reason people buy). About the customer, lightly tied to product.
  3. *Main course — product*: 100% product-focused (third email, not first), still framed around customer outcomes, not a feature dump.
  4. *Side dishes — more value*: deep content (CoSchedule's long free e-book/mini-course email). Long emails can work — test.
  5. *Dessert — a bonus to act* near trial end: e.g. referral program that rewards extra free time for referrals → incentive plus virality.
  6. *Return invite*: onboarding continues after a non-conversion. Short "come back" email, e.g. a trial extension — cheap because the person hasn't paid anyway.
  - *Avoid spam/neglect*: be useful, be personal, limit distractions — one destination (example email had two links to the same place).
- **Decisions & trade-offs**
  - Value-before-product ordering builds trust but delays the pitch; product email comes third.
  - Incentive at the end (dessert) vs upfront: save the sweetener for the conversion moment.
  - Win-back offer size: trial extensions cost little; avoid big giveaways to non-converters.
- **Rules of thumb**
  - One job per email, one primary CTA.
  - Non-generic subject lines; send from a person.
  - The same arc works for retention, promotion and win-back campaigns, not just onboarding.
  - Test long vs short.
- **Failure modes / gotchas**
  - Under-communicating in trial or first paid month → users forget you.
  - Blog-link-only newsletters as the whole program.
  - Set-and-forget sequences.
  - (note: short 2018-era talk; framework is evergreen. "GIF" aside is small talk.)
- **Relevance to Sam**
  - Drive Button partner onboarding (bloggers) is a near-perfect fit: welcome (founder video from Sam/Pere, plain "hey") → appetiser (how top travel blogs earn from bookable content; which article types convert) → main course (install the widget, see the first buttons on your post) → side dishes (playbook: best destinations/activities to link, SEO + booking tips) → dessert (bonus commission or early feature for referring another blogger) → return invite for partners who signed up but never installed.
  - Traveller "inspire → plan" journey can follow the same arc: welcome → destination inspiration → how booking with Trameter works → itineraries/guides → limited-time incentive → come-back email for lapsed browsers.
  - In Nigeria, the welcome video or voice note can go out on WhatsApp too; keep file sizes small for data costs.
  - Tereka: onboarding as dinner party — welcome, quick money win, how cups work, deeper guides, bonus (template/challenge), come-back nudge for those who never set up cups.

## Nicolas Olaya (Laya Consulting) — The Complete Email Deliverability Guide for 2026 (https://www.youtube.com/watch?v=Eo0DCIn57oc)
**Core idea in one line:** Inbox placement, not "delivered", is what makes money; it rests on six layers — understand the metric, authenticate (SPF/DKIM/DMARC), clean the list monthly, send content that earns positive engagement, segment and ramp volume carefully, and monitor weekly/monthly.

- **Mental models / first principles**
  - *Delivery rate ≠ deliverability.* Delivery rate = not bounced (e.g. 9,800/10,000 = 98%). Deliverability = share that reaches the inbox. Accepted mail can still be filtered to spam where nobody sees it. If 15% of 10k go to spam at $1/recipient, that's ~$1,500 lost per send, compounding across flows and campaigns.
  - *Sender reputation = credit score for your domain*, built from recipient behaviour (opens, clicks, replies vs ignores, deletes-unread, spam complaints) plus bounces.
  - Once reputation falls below a threshold it degrades placement for *all* recipients, including your best customers — so deadweight on the list harms the whole program.
  - Lists decay continuously (address changes, discount-only sign-ups, lost interest). A smaller engaged list beats a larger unengaged one in both placement and revenue.
  - 2026 context: Gmail and Outlook tightened filtering and thresholds over the past year; brands fine 12 months ago are seeing drops.
- **Mechanisms**
  - *Authentication (mandatory)*: SPF (which servers may send for your domain), DKIM (cryptographic signature proving integrity), DMARC (ties them together and tells receivers to none/quarantine/reject on failure). Use a dedicated sending domain. Check in ~5 minutes with easydmarc.com or MXToolbox; a DMARC record with no enforcing policy is a minor gap he tolerates.
  - *Monthly list hygiene — two suppression segments*: (a) hard bounces + anyone who marked spam; (b) unengaged: opened 0 times in last 180 days (excluding Apple privacy opens) AND received ≥10 emails in that window AND clicked 0 AND no site activity AND no orders — tune windows (90 vs 180) to send frequency. Before suppressing, run a 2–3 email sunset/re-engagement flow ("want to stay? here's a reason").
  - *Engagement signals*: positive = opens, clicks, replies, add-to-contacts, moving from Promotions to Primary. Negative = repeated ignoring, deleting unread, spam marks, and (big in 2026) heavy use of Gmail's top-of-message unsubscribe link.
  - *Content levers*: clear relevant subject lines; avoid habitual spammy words/all caps ("free", "act now"); compress images (TinyPNG); mix in plain-text personal-note emails (lighter, better placement); send a campaign asking people to add you to contacts / move you to Primary.
  - *Sending practices*: most frequent sends only to an engaged segment (e.g. clicked/opened in 30 days); 3–6 month inactives ~once a week; 90–180+ days inactive → re-engage, sunset or suppress. His engaged-segment definition: clicked or (non-Apple-privacy) opened in 180 days OR site activity / checkout started / order in 90 days, AND consented.
  - *Volume ramping*: avoid sudden spikes (20k/week → 100k/day looks suspicious). Before Black Friday or on a new domain, warm up over 2–6 weeks starting with the most engaged and widening gradually.
  - *Monitoring*: Google Postmaster Tools weekly (spam rate, domain/IP reputation); ESP deliverability-by-mailbox-provider reports (e.g. Klaviyo) to spot provider-specific drops (Gmail falling while Yahoo flat = Gmail reputation issue). Thresholds: spam complaints keep <0.1%; bounce >2% → clean; rising unsubscribes → fatigue/over-sending. Monthly calendar check (~10 min).
- **Decisions & trade-offs**
  - Shrinking the list deliberately loses reach but protects placement for everyone; always offer a last-chance re-engagement first.
  - Reach (send to all) vs reputation (send to engaged) — tier frequency by engagement rather than all-or-nothing.
  - Spam-trigger words: fine occasionally, harmful as a habit.
- **Rules of thumb / checklist**
  1. Measure inbox placement, not delivery. 2. SPF + DKIM + DMARC on a dedicated sending domain. 3. Suppress hard bounces/complainers and unengaged monthly after a sunset flow. 4. Content that earns replies/clicks; light emails; plain text in the mix. 5. Engagement-tiered frequency; warm up before spikes. 6. Postmaster + per-provider metrics weekly/monthly.
- **Failure modes / gotchas**
  - Silent decline: brands don't notice until revenue has already leaked.
  - Excluding Apple privacy opens matters, or unengaged segments are hidden by fake opens.
  - (note: he says a spam rate of "3% or higher" is serious — Google's published bulk-sender limit is 0.3%, with 0.1% as the target; treat 0.3% as the hard ceiling. His "95% inbox / 15% spam" example numbers don't add up — read as 85/15. Gmail/Yahoo (2024) and Microsoft Outlook (2025) bulk-sender rules also require one-click unsubscribe (RFC 8058) and DMARC alignment for senders of ~5k+/day; he doesn't mention one-click unsubscribe as a requirement.)
- **Relevance to Sam**
  - Trameter must send from a dedicated, authenticated subdomain (e.g. separate subdomains for transactional booking mail vs marketing) so a marketing reputation dip never delays booking confirmations and vouchers. Set DMARC, start at p=none with reporting, move to quarantine/reject.
  - Booking confirmations and pre-trip mails are high-engagement and protect reputation; inspiration newsletters to cold lists are the risk. Keep marketing frequency tiered by engagement; warm up before seasonal pushes (Detty December, Easter, summer).
  - Nigeria specifics: many Nigerian users are on Gmail (and still Yahoo); typo domains (gmial.com, yahoo.con) and abandoned addresses are common → validate at capture (double opt-in or real-time verification) to keep bounces <2%. Data costs make image-heavy emails worse — compress and favour light/plain-text formats.
  - WhatsApp has its own "deliverability": Meta quality ratings and messaging limits drop with blocks/reports, so the same engaged-only, consented, low-frequency discipline applies there.
  - Drive Button partner emails (few, high-value) should be plain text from a person — highest placement.
  - Tereka: authenticate the domain from day one; free-tool sign-ups decay fast, so build the sunset flow early.

## Max Sturtevant — Beginner's Guide to Email Deliverability in 2026 (Ecommerce Email Marketing) (https://www.youtube.com/watch?v=xKfScRoMtz8)
**Core idea in one line:** Before blaming strategy for falling results, measure inbox placement with seed tests; fix it through a "domain credit score" of technical setup, consistent warmed-up volume, and engagement — sending mostly to people who opened in the last 90 days.

- **Mental models / first principles**
  - Many brands misdiagnose a deliverability problem as a strategy problem because they never check placement.
  - Mailbox providers protect their users' experience: the question they ask is "do recipients want this?" Sudden volume from a dormant or brand-new domain looks like a spammer.
  - *Domain credit score* = technical setup + sending patterns (volume, consistency, timing) + engagement (opens, clicks, replies, complaints). Technical setup is rarely the actual cause in his audits; engagement and patterns usually are.
  - Gmail's heuristic for promotions: "would a friend send this to a friend?" — "SALE", "free trial", "buy now" in subject/preview push you to Promotions/spam.
  - Replies are a strong positive signal and can move you from Promotions to Primary.
- **Mechanisms**
  - *2026 shifts he sees*: smarter Promotions-tab filtering in Gmail (lower revenue than Primary); more sensitive trigger words; engagement as the dominant factor; Gmail's one-click unsubscribe button (visible even without opening) raised Gmail unsubscribe rates from ~0.30% to ~0.47% (+50%) on one account, while other providers sat ~0.26%.
  - *Placement testing*: GlockApps seed test monthly. Example result: 51% inbox, 11% tabs, 30.9% spam = a real problem. Targets: spam <5%, inbox 60–80%+; >20–30% spam = serious. Also shows blocklists, per-filter verdicts, per-region and per-provider breakdown (e.g. US 55% inbox / 40% spam).
  - *Technical*: ESPs (Klaviyo, Omnisend) flag missing sender requirements; usually DMARC is the missing piece — a small DNS TXT record. CNAME/TXT for SPF/DKIM are typically generated by the ESP.
  - *Warming playbook* (two cases: recovering from spam, or new domain/ESP):
    - Case 1: brand with 50k past-buyer profiles, never sent campaigns. Started at ~1,000 recipients (opened in last 30 days), ~30% opens then doubled; sent several times a week (consistency matters); stepped 1k → 2k → 1k → 2k → 3k, accepting dips (40%, 23%) each time the list widened and tightening segmentation when needed; month two 10k–20k recipients at ~27–43% opens, campaigns earning ~$7–16k; core engaged base of ~4–5k grew to 10k+. Now 60%+ opens, 14–15k opens per campaign.
    - Case 2: Mailchimp → Klaviyo migration — started with people who opened multiple emails in the last 14 days, sent daily, and scaled to hundreds of thousands within a month because engagement held.
    - Expansion trigger: ~60% opens on several sends in a row → widen the list.
    - After warming: keep automations (welcome, abandonment) firing for steady engaged volume; send ≥2 campaigns/week; going dormant erodes reputation.
  - *Engagement optimisation*: (1) better, more fun content (memes, retro-UI designs, comic emails), occasional exclusive offers but not constant promos; (2) default segment = consented AND opened ≥1 in last 90 days (optionally OR active on site / ordered in 90 days). Expand to the full list ~once a month (and for big events like Black Friday) so new openers re-enter the engaged segment.
  - *His thresholds*: opens >50% on the engaged segment; clicks ≥0.5% (fine if >0.1%); unsubscribes <0.3%; spam complaints ~0.001% ideal, trouble at ≥0.05%.
- **Decisions & trade-offs**
  - Warming costs short-term revenue (smaller sends) for long-term placement.
  - Aggressive vs conservative ramp: let engagement data decide pace; migrated engaged lists can ramp fast, cold or dormant lists slowly.
  - Monthly full-list sends recapture re-engagers but risk complaints — keep them infrequent.
- **Rules of thumb**
  - Seed-test monthly; track spam-placement trend.
  - Default every campaign to the 90-day engaged segment.
  - Never return from dormancy or start a new domain with a big blast.
  - Avoid "SALE"/"FREE" style subject and preview text as a habit.
- **Failure modes / gotchas**
  - Inconsistent, bursty sending; long dormancy.
  - Over-promoting → unsubscribes and complaints.
  - (note: the Promotions tab isn't new — Gmail added tabs in 2013; what has changed is classification and features. His "unsubscribes don't affect deliverability" is roughly true (they're far better than complaints) but Gmail's one-click unsubscribe is now a bulk-sender *requirement* and must be honoured within 2 days. Open-rate targets like 50–60% are inflated by Apple Mail Privacy Protection; he defines engaged segments by opens, so for Apple-heavy lists add click/site/order criteria as Olaya does. Seed-list tests (GlockApps) approximate placement and don't reflect individual recipients' engagement history — pair them with Google Postmaster Tools.)
- **Relevance to Sam**
  - Trameter launching email from a new domain must warm up: start with the most engaged (recent bookers, people who just signed up via Drive Button blogs), a few hundred to ~1,000 per send, several sends a week, scale on high engagement. Never import a large cold list (e.g. old leads or scraped/partner lists) and blast it.
  - Keep the welcome, booking-confirmation and abandonment flows live from day one — they provide steady, high-engagement volume that builds reputation.
  - Subject lines for travel deals should read like a friend's note ("Your Zanzibar dates are still open") rather than "SALE 40% OFF HOTELS" to stay out of Promotions.
  - Ask for replies (e.g. "reply with where you're travelling next") — replies lift placement and give zero-party data.
  - Drive Button partner lists are small and personal: plain text, reply-driven, essentially warm by default.
  - Tereka: same warming approach at launch; monthly seed test; 90-day engaged segment as default.

