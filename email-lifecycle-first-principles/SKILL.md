---
name: email-lifecycle-first-principles
description: Email and WhatsApp lifecycle playbook from 12 videos (Chase Dimond, Val Geisler, Max Sturtevant, Nicolas Olaya, Ashley Faus, Exit Five, WANotifier). Use for any welcome, abandonment, onboarding, post-booking, win-back, launch, deliverability or WhatsApp API work.
---

# Email and lifecycle marketing from first principles

This skill turns 12 videos into working judgment for owned messaging: email and WhatsApp
flows, onboarding, segmentation, launches and deliverability. `references/` (when present)
holds detailed notes for every video, each credited to its teacher.

Use it whenever a message goes to a known person, even if "lifecycle" isn't said: a booking
confirmation, a "you left this trip" nudge, blogger onboarding, a holiday sale, a WhatsApp
broadcast, a sunset of cold subscribers, or "why are our emails going to spam?".

**How to use it**
1. Follow the programme procedure (section 1) for any new flow, sequence or campaign.
2. Run the relevant checklists (section 3) against the plan, the copy or the ESP/BSP setup.
3. For depth use `references/` (`INDEX.md` lists every video by line; or `grep -n -i`). Each
   section ends with a "Relevance to Sam" note (Trameter: travel booking on Viator/RateHawk
   supply, the Drive Button puts bookable trips in blog articles; Tereka: a free Nigerian money
   planner). Those notes and "(note: …)" lines are helper additions, not the speaker's words.
   If `references/` is missing, clone `Biodun-ml/engineering-skills` (private) for the folder.
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Platform rules date quickly: Gmail/Yahoo/Outlook bulk-sender rules, Meta WhatsApp pricing,
   template categories and messaging limits all changed in 2024–26 (section 8 has the late-2026
   state). Check current docs before quoting a price, limit or requirement.
6. **Trameter first.** For any Trameter task go straight to section 6 (trip lifecycle, Drive
   Button partners) and section 8, then pull patterns from sections 1–5. Tereka is section 7.

---

## 1. Programme procedure

1. **Decide whether lifecycle is worth it here.** It pays where there is a real multi-step path
   to higher lifetime value (repeat trips, cross-sell, inviting others). A single product at a
   single price needs little beyond the core flows. Confirm product-market fit first.
   *(Ashley Faus)*
2. **Map the behavioural events, not the calendar.** List the events you can actually capture
   (viewed item, chose date, started checkout, paid, trip date, replied) and verify each one
   fires. A flow named "abandoned cart" triggered by "checkout started" silently loses the
   biggest segment. *(Max Sturtevant — cart/checkout; Sturtevant — browse)*
3. **Build flows before campaigns.** Dimond's core trio first: welcome (non-buyers) →
   checkout abandonment → post-purchase; then cart, browse, winback/sunset. Ship a plain
   two-email version now and iterate. *(Chase Dimond — Course)* For Trameter the booking
   confirmation and pre-trip messages are day-zero infrastructure, not a later flow.
4. **Prefer "wait until X happens" triggers to fixed-day timers,** and run always-on 365-day
   programmes instead of monthly themes. *(Sue Cho — Monarch; Jonathan — Seamless.AI, Exit Five)*
5. **Write a one-page brief per flow:** trigger event; entry and exit filters (exit on
   conversion and on any deeper step); channel per step; timing; one job and one CTA per
   message; incentive step (if any); sender name; the leading metric and the hard metric.
6. **Find where intent peaks in the data and put the ask there,** even if it feels early.
   Check the audience's device mix before choosing the surface. *(Sue Cho — Monarch referral)*
7. **Set up deliverability before the first send:** dedicated authenticated sending domain,
   one-click unsubscribe, warm-up plan, engaged default segment (section 2, Deliverability).
   *(Nicolas Olaya; Max Sturtevant)*
8. **Layer the campaign calendar on top:** 2–5 campaigns a week, segmented so no one gets all
   of them, planned 2–4 weeks ahead, rotating content types. *(Chase Dimond — Course)*
9. **Measure downstream outcomes, not clicks alone:** revenue or bookings per flow, repeat
   purchase rate, owned-channel share of revenue (reference ~20–30%, range 15–40%), and
   replies categorised for feedback emails. Run A/B tests inside flows and wait for
   significance. *(Chase Dimond — Gumroad; Val Geisler — Loop; Exit Five panel; Sturtevant —
   browse, in-flow tests)* Prove incrementality with a holdout (section 8).
10. **Revisit sequences regularly;** old onboarding goes stale. *(Val Geisler — Dinner Party)*

---

## 2. Principles that recur across the teachers

### Owned channels and the lifecycle mindset
- **Social is rented; email (and in Nigeria, WhatsApp) is owned:** you hold the behaviour
  data, which matters more as privacy changes mask ad data. *(Chase Dimond — Gumroad)*
- **Lifecycle is the whole journey across every channel,** not email on a funnel. Buyers move
  like kids on a playground, so design for re-entry anywhere; keep handoffs invisible.
  *(Ashley Faus)*
- **Make people feel seen and heard at each real moment;** engagement (clicks, replies,
  logins) is the north star for retention and inbox placement at once, repeat purchase rate
  the hard metric. *(Val Geisler — Loop; Olaya; Sturtevant)*
- **Support tickets are your content roadmap; upsell only with new value** (over-selling is
  the "40-ounce steak" mistake: mistrust, then churn). *(Ashley Faus; Seamless.AI)*

### Onboarding and welcome
- **Sequence like a dinner party, one job per email:** welcome (personal, not "Welcome to
  [Brand]") → appetiser (value, a result for them) → main course (product, third, framed as
  outcomes) → side dishes (deep value; long can work, test it) → dessert (a bonus to act,
  e.g. referral rewards) → return invite (cheap trial extension for non-converters).
  *(Val Geisler — Dinner Party)*
- **Relevance, not low frequency, stops you bothering people.** Under-emailing a trial (2–4
  emails over 14–30 days) makes users forget you. *(Geisler — Dinner Party)*
- **Ecommerce welcome, 4 emails:** incentive + intro → why us → social proof → founder "ask
  us anything". Ask a question from a named person: replies help deliverability, click-votes
  become profile properties. *(Chase Dimond — Course; Val Geisler — Loop)*

### Abandonment
- **Three rungs, three flows: browse → cart → checkout.** Deeper = higher intent and yield. A
  person sits only in the deepest flow; exit on deeper events and on purchase. More people
  abandon carts than checkouts, so a missing cart flow is often the biggest leak.
  *(Sturtevant — both videos; Dimond — Course)*
- **Cart/checkout timing:** +30 min, +1 day, +1 day, +1 day, then exit. Pattern: designed
  reminder with dynamic item block and objection handling → plain text from a named person
  ("looks like life got busy") → designed with incentive at top → plain-text last call. Hold
  any discount until email 3. *(Max Sturtevant — cart/checkout)*
- **Browse timing:** first email at +1 hour (not 10 minutes, not a day), then daily for 3 more.
  Always show alternatives beside the viewed item; cap re-entry at 30 days; exclude anyone who
  added to cart in the last ~7 days. *(Max Sturtevant — browse)*
- **Turn "smart sending" off for abandonment flows,** or a same-day campaign recipient who
  abandons gets nothing. Deep-link every button to the exact step, and never duplicate a flow
  without swapping its dynamic links. *(Sturtevant — both)* "Ship simple": a 2-email checkout
  flow converted ~10% then ~5% of recipients in 30 days. *(Chase Dimond — Course)*

### Post-purchase, returns and winback
- **Split post-purchase into moments:** pre-delivery (educate, prevent regret; marketing asks
  feel like bothering here), post-delivery/use (care, other uses, review after use),
  long-term (referral/loyalty only after experience). *(Val Geisler — Loop)*
- **"Use it while you wait" education cut returns and support tickets;** time the review
  request for after use (one brand: ~21 days). *(Chase Dimond — Course)*
- **Returns and cancellations continue the relationship:** use the reason to suggest an
  alternative; send proactive "known issue" notes to everyone who bought an affected item,
  ideally on delivery day; thank a second purchase differently. *(Geisler — Loop)*
- **Winback incentives stay small:** trial extensions, not big giveaways. VIPs want
  exclusivity (early access, founder access, limited drops), not deeper discounts.
  *(Geisler — Dinner Party; Dimond — Gumroad)*

### Segmentation
- **RFM (recency, frequency, monetary) is the organising model;** add engaged-in-X-days,
  geography, past purchasers of specific items, and an engagement-based VIP tier for people
  who click, reply and browse a lot but buy rarely. *(Chase Dimond — Course; Gumroad)*
- **Clicks are a silent survey.** Tag every category/destination tile so a click writes an
  interest property; behaviour beats stated preference. Store votes, replies, return reasons
  as properties and reuse them. *(Dimond — Gumroad; Geisler — Loop)*

### Campaigns, launches and peaks
- **Under-sending is self-inflicted;** frequency is fine when segmented. *(Dimond — Gumroad)*
- **Hype before launch; launch day is too late.** Build in public, announce the date a week
  out, a launch-only SMS/WhatsApp list, calendar reminder, hard deadline, per-channel codes
  for attribution. ~80% of one $80–85k/24h launch was pre-launch work. *(Dimond — Gumroad)*
- **Compress during peaks:** ~1 campaign/day in the peak week; cut abandonment delays from
  ~2–4h / 12–24h / 24–48h to ~15–60 min / ~12h / ~24h; match pop-up offers to the live sale;
  cool off discounts for weeks afterwards. *(Dimond — Gumroad)*
- **Offer an "opt out of the sale emails but stay subscribed" email before peaks.** It still
  drives sales, drew 25+ grateful replies for one brand, and cuts complaints.
  *(Val Geisler — Loop)*
- **Swap generic giveaways for brand-to-brand code swaps.** *(Chase Dimond — Course)*
- **Smaller levers from the notes:** benchmark discounts against 2–3 chosen competitors;
  "problem meets solution" emails in the customer's own words; ask post-purchase reviewers to
  comment on a live ad post so proof sits on the ad and lowers CAC. *(Dimond — both)*

### Plain text, replies and feedback
- **Plain text from a named person is a deliberate pattern interrupt:** it feels human, loads
  fast, places better and converts in abandonment sequences. Everlane pattern: designed
  launch Thursday, plain-text "in case you missed it" Sunday. *(Geisler — Loop; Sturtevant;
  Olaya on placement)*
- **Feedback loop:** a plain "how is it going?" email at day 3–4 after enabling a feature,
  with structured questions, replies routed to a human's inbox. Customer.io's beta email
  drew 20–30 replies a week for 18 months. Measure categorised replies, not clicks.
  *(Naomi — Customer.io, Exit Five)*
- **Silence is not satisfaction.** Weekly users drifting to monthly around month three, or
  repeated billing-page visits, warn of churn. *(Exit Five panel; Geisler — Loop)*

### Deliverability
- **Delivered ≠ inboxed.** Measure placement: seed test monthly (GlockApps; spam <5% good,
  >20–30% crisis; inbox 60–80%+), Google Postmaster weekly, per-mailbox-provider reports.
  Pair seed tests with Postmaster; seeds don't reflect real recipients' history.
  *(Nicolas Olaya; Max Sturtevant)*
- **Sender reputation is a domain credit score;** below a threshold it hurts placement for
  *everyone*, including best customers. *(Olaya)* In Sturtevant's audits technical setup is
  rarely the cause; engagement and sending patterns usually are. *(Sturtevant)*
- **Authenticate on a dedicated sending domain:** SPF + DKIM + DMARC (DMARC is the usual gap).
  *(Olaya; Sturtevant)* Gmail/Yahoo (2024) also require one-click unsubscribe (RFC 8058)
  for bulk senders, honoured within 2 days; Outlook (May 2025) mandates SPF/DKIM/DMARC and
  only recommends a visible unsubscribe link. *(reviewer correction; section 8)*
- **Thresholds:** spam complaints target <0.1%, hard ceiling 0.3% (Olaya said 3%; Google's
  limit is 0.3%); bounces <2%; unsubscribes <0.3% (rising = fatigue). Sturtevant is stricter on
  complaints: ~0.001% ideal, trouble from ~0.05%. Gmail's one-click button lifted one account's
  unsubscribes from ~0.30% to ~0.47%. *(Olaya, corrected; Sturtevant)*
- **Default to an engaged segment:** clicked or non-Apple-privacy opened in 180 days, OR site
  activity / checkout / order in 90 days, AND consented. Mail most often to the 30-day
  engaged; 3–6-month inactives ~weekly; 90–180+ days → sunset. Expand to the full list about
  monthly so re-openers return. *(Olaya; Sturtevant)*
- **Clean monthly, sunset first:** suppress hard bounces and complainers, then unengaged
  (0 real opens in 180 days AND ≥10 emails received AND 0 clicks, site activity, orders)
  after a 2–3 email re-engagement. *(Nicolas Olaya)*
- **Warm up new domains, ESPs and dormant lists** over 2–6 weeks: start with the most engaged
  (~500–1,000), send several times a week, widen when ~60% opens hold over several sends,
  accept dips, avoid spikes, keep ≥2 campaigns/week once warm. *(Sturtevant; Olaya)*
- **Content is a deliverability lever:** "would a friend send this to a friend?" subject
  lines, no habitual SALE/FREE/caps, compressed images, plain-text mix, ask people to reply
  and to add you to contacts / move you to Primary. *(Sturtevant; Olaya)*
- **Opens are unreliable after Apple MPP;** judge on clicks, site activity, orders, replies.

### WhatsApp
- **WhatsApp is a permissioned conversation, not a broadcast channel,** and quality is the
  throttle: blocks and reports lower the quality rating, freeze limits, or get the number
  banned "overnight". *(HubSpot; Ram — WANotifier)*
- **Economics:** business-initiated messages must use an approved template, billed per
  delivered message by category and country (per-message pricing since 1 July 2025).
  Marketing costs most; utility (user-triggered, transactional) and authentication much less.
  A customer's inbound message opens a 24-hour window for free-form replies. Total cost = Meta
  fees + BSP fee. Meta silently caps marketing templates per user; mislabelled promos get
  recategorised. *(Ram; HubSpot note)* Free-utility-in-window has ended (Oct 2026; section 8).
- **Limits and access:** 250 recipients/24h to start; verification (or 2,000 good-quality
  delivered in 30 days) unlocks 2,000, then one tier up when you use half your limit in 7
  days at good quality. Needs a registered business, owned site + privacy policy, a number, a
  Meta billing card, a BSP or Cloud API. *(Ram; reviewer update: limits per portfolio)*
- **Start small, then layer:** Business app (free, 256-contact broadcasts, no bots) to test →
  API → greeting/away/STOP-START → keyword replies → rule bots → drips → Flows (in-chat forms)
  → integrations. Automate acknowledgement and routing; humans close. *(HubSpot; Ram)*
- **Grow an opted-in list through entry points:** click-to-WhatsApp ads, QR codes with
  prefilled text, site widget, bio/signature links, keyword lead magnets, referral QR.
  Explicit opt-in, STOP as easy as START, no cold outreach. *(HubSpot; Ram)*
- **Ops:** reply within 5–10 minutes, label chats, track cost per conversion, fallback values
  for variables, auto-unsubscribe repeated failures; "98% open" is a vendor stat. *(HubSpot; Ram)*

---

## 3. Checklists

**Any new flow**
- [ ] Trigger event verified as firing; exits on conversion and deeper steps; re-entry cap.
- [ ] One job and one CTA per message; deep links to the exact step with a fallback URL.
- [ ] A plain-text step from a named person; replies go to a human; clicks tagged.
- [ ] Smart sending off for abandonment; complaints/unsubscribes watched per send.
- [ ] Owner metric set: bookings/revenue per recipient, replies, repeat rate.

**Deliverability (before first send, then monthly)**
- [ ] Dedicated sending subdomain; SPF, DKIM, DMARC (p=none with reports → quarantine/reject).
- [ ] One-click unsubscribe header; honoured within 2 days.
- [ ] Address validation or double opt-in at capture; bounces <2%.
- [ ] Warm-up plan for any new domain, ESP or dormant list.
- [ ] Default engaged segment excludes Apple privacy opens.
- [ ] Monthly: seed test, sunset flow run, suppression of bounces/complainers/unengaged.
- [ ] Weekly: Postmaster spam rate <0.1% (never 0.3%), compliance status, per-provider drops.

**WhatsApp**
- [ ] Business verified; display name approved; STOP/START automation live.
- [ ] Each template correctly categorised; utility messages invite a reply to open the window
      (free-form replies; first 1,000 service messages/number/month free since Oct 2026).
- [ ] Any AI agent is business-specific (general-purpose assistants barred since Jan 2026).
- [ ] Fallback values for every variable; send windows when the audience is active.
- [ ] Human handover path; response-time target; labels.
- [ ] Marketing templates segmented and sparse; quality rating watched weekly.

**Launch or peak**
- [ ] Hype weeks ahead; waitlist on email + WhatsApp; per-channel codes; warm-up done.
- [ ] Abandonment delays compressed; widget offer matches the sale; opt-out email; cool-off.

---

## 4. Failure modes to hunt for in reviews

- Batch-and-blast, or importing a cold list and sending to it at once; returning from dormancy
  with a blast.
- Abandonment triggered by the wrong event; duplicated flows with wrong dynamic links; one
  person in several abandonment flows at once.
- Discount in the first recovery message (trains abandonment, burns margin); 12-email chains.
- Review or referral ask before the customer has experienced the product.
- Judging health by delivery rate or Apple-inflated opens.
- WhatsApp without opt-in; promos sent as "utility"; bots with no human handover.
- An AI support agent that can state prices: it needs live data, guardrails and a daily
  reviewer (Seamless.AI's deflects ~55% of tickets with a full-time owner). *(Exit Five)*
- Crediting a flow with every booking its ESP attributes (opens/clicks within days) when no
  holdout shows the lift is real. *(reviewer)*
- A test or wrong-segment send reaching the whole list: no send-to-all without a second
  person's check and a seed send. *(reviewer; see HBO Max case)*

---

## 5. Where the teachers disagree, and how to resolve it

- **Daily abandonment vs fatigue** (Sturtevant: daily wins, US DTC; Faus: over-selling).
  Daily for 3–4 days only on deep-intent flows, complaints watched; fewer for browse/WhatsApp.
- **Designed vs plain** (Dimond: designed for e-commerce; Geisler, Sturtevant: alternate).
  Keep templates; plain text for relationship, resend and last-call moments.
- **Image-only emails** (Sturtevant: fine; notes: accessibility, images-off, filtering). Live
  text for the key message and CTA, alt text, compressed images.
- **Who counts as engaged** (Sturtevant: 90-day opens; Olaya: clicks, site, orders, no Apple
  opens). Use Olaya's definition on any Apple-heavy list.
- **Unsubscribes** (Sturtevant: barely hurt; Olaya: heavy Gmail-button use is negative). Make
  them easy, far better than complaints, but a rising rate means fatigue.
- **Campaigns vs always-on** (Dimond: 2–5/week; Exit Five: stop thinking in campaigns).
  Always-on flows carry the relationship; campaigns are segmented extras.

---

## 6. Applying this to Trameter

Travel is transactional per booking but relational across trips, so the lifecycle value is
in rebook and cross-sell (tour → hotel → next destination), not more email. *(Faus)* For
Nigerian travellers run WhatsApp as the primary live channel and email as the system of
record (vouchers, receipts); global travellers lean on email. *(notes' "For Sam" sections,
building on HubSpot and Ram)*

**Ground rules**
- Fetch live price and availability from Viator/RateHawk at send time in every recovery or
  deal message, or say "price may have changed". Never let a bot or model quote prices.
- Real urgency ("4 spots left on Saturday", "free cancellation until X") replaces fake
  discounts; commission margins are thin, so prefer free-cancellation highlights, flexible
  dates or a small credit over percentage codes.
- Keep the referring blogger's attribution on every recovery link and code.
- Separate subdomains for transactional and marketing mail, so a marketing dip never delays a
  voucher. Separate WhatsApp numbers for travellers and Drive Button partners keep quality
  ratings and templates apart, but they share the portfolio's messaging limit (reviewer).
  *(Olaya and Ram notes)*
- Show the total price including taxes and fees in hotel deal messages (US FTC fees rule
  covers short-term lodging since May 2025; EU/UK rules are similar). *(reviewer)*
- Nigerian realities: mostly mobile Android, so check device mix before choosing a surface;
  validate typo domains (gmial.com, yahoo.con); keep emails and media light for data costs;
  naira pricing and payment options answered up front; short voice notes from a named person
  build trust on high-ticket trips; NDPA 2023 (with the GAID, in force since 19 Sept 2025)
  needs a lawful basis and easy opt-out for behavioural messages.

**Trameter trip-lifecycle programme**

| Stage | Trigger | Email | WhatsApp |
|---|---|---|---|
| Inspire (welcome) | Sign-up or "save this trip" | Dinner-party arc: hey from a named person + "where's the next trip you're dreaming of?" click-to-vote → destination value → how booking with Trameter works → guides → limited incentive → come-back | Welcome + one inspiration message only if opted in |
| Browse abandonment | Viewed tour/hotel, identified, +1 h | Viewed item with live price + similar tours in the same city; email 2 answers FAQs (cancellation, inclusions, pickup); late plain-text step | 1–2 messages max, marketing template |
| Date-selected ("cart") | Chose date/participants, +30 min | Reminder → plain text "Sam from Trameter" → value lever → last call; exit on checkout/booking | One template with exact tour, deep link back |
| Checkout abandonment | Entered traveller details, +30 min | Same pattern, checkout deep link, trust signals | Utility-style nudge where policy allows |
| Booking confirmation | Paid | Voucher, receipt (system of record); Gmail reservation markup if registered | Utility template + voucher PDF inviting a reply ("reply 1 for pickup details") to open the 24 h service window |
| Pre-trip (regret window) | Booked, weeks out | Anticipation: what to bring, meeting point, weather, visa/entry, local tips; transfer only as help; proactive "known issue" notes | Pickup reminder 24 h and 2–3 h before |
| In-trip | Trip date | Support contact | Live help line; bot for FAQs, humans for changes |
| Post-trip | After activity date | Review request after use; photos | Review ask, then "where next" |
| Rebook / referral | Post-trip, segment by interest | Cross-sell hotel or next destination; referral after experience | Sparse, segmented last-minute deals |
| Sunset | 90–180+ days unengaged | 2–3 email re-engagement, then suppress | Stop marketing templates |

Test a share ask right after booking, when intent may peak (adapted from Sue Cho's trial-day-1
referral finding; verify with Trameter's own data). Use a WhatsApp Flow "plan my trip" form
(destination, dates, group, budget) behind click-to-WhatsApp ads and hand big trips to a
human. *(Ram)* The ad opens a free window of up to 7 days, so do the qualifying and quoting
inside it. *(reviewer)*
Peaks (Detty December, Easter, Sallah, long weekends, AFCON, concerts, Valentine's getaways):
announce collections weeks early, waitlist on WhatsApp + email, warm up first, compress
abandonment timing, send the "opt out of the sale" email, and give each channel and each
blogger its own code so partners see their contribution. *(Dimond; Geisler)* Track owned
channels' share of booking revenue against the ~20–30% reference. Audit GetYourGuide, Viator,
Booking.com, Wakanow and Travelstart by booking with them. *(Geisler)*

**Capture is the bottleneck.** Blog readers arriving through a Drive Button are anonymous, so
add "send me this trip" / "save for later" (email or WhatsApp) to the widget; without it,
browse flows cannot exist. Put the top support questions on the widget too. *(Sturtevant
browse notes; Faus)*

**Drive Button partner onboarding and activation (bloggers)**

Partners are relational and expansion-heavy (more articles, placements, tiers), so they
deserve their own lifecycle and owner. Few, high-value messages: plain text from Sam or Pere,
reply-driven, warm by default. *(Faus; Olaya and Sturtevant notes)*

1. **Welcome (day 0):** "hey" from a person, short founder video (WhatsApp video or voice
   note for Nigerian partners), one question: "which article should we light up first?"
2. **Appetiser (day 1–2):** how travel blogs earn from bookable content; which posts convert.
3. **Main course (wait until signed up without install):** install the widget. One CTA.
4. **"How is it going?" (day 3–4 after install):** three structured questions, replies to
   Sam's inbox, categorised for the roadmap; early partners are a beta. *(Naomi — Customer.io)*
5. **Side dishes:** linking playbook, SEO and booking tips; live onboarding calls while the
   base is small. *(Seamless.AI live training)*
6. **Dessert:** bonus or early feature for referring a blogger; onboard other writers at the
   same publication. *(Geisler; Seamless.AI expansion play)* **7. Return invite** for
   partners who never installed.
8. **Ongoing:** "top partner" tier with early features, performance summaries, partner
   WhatsApp channel in Nigeria and email globally. Logins and installs are churn signals;
   repeated payout checks without growth may precede widget removal. *(Dimond; Geisler notes)*

---

## 7. Tereka (secondary)

Free single-product planner, closer to transactional: put effort into activation and habit,
not upsell. *(Faus)* Authenticate and warm the domain from launch; free sign-ups decay fast,
so build the sunset flow early. Welcome as a dinner party (quick money win → how cups work →
guides → challenge → come-back for those who never set up cups). Abandonment = "started a
plan, didn't finish": remind them exactly where they stopped. Test a share prompt right after
the first cup is set up. A WhatsApp opt-in for low-frequency, utility-style "fill your cups"
pay-day reminders is likely the strongest Nigerian retention lever; heavy marketing templates
would hurt quality fast. (Reviewer: a reminder is utility only if the user set it up; a
generic nudge is recategorised and priced as marketing.) Engagement (logins, cups updated) is
the north star. *(Geisler; Dimond; Sue Cho; HubSpot and Ram notes)* YouTube channel: lead
magnet in email 1, a plain-text email weekly, write email first, then scripts. *(Dimond)*

---

## 8. Not covered by the sources, but know this (reviewer additions, late 2026)

Not from the videos; checked against platform docs in Dec 2026. Re-check before quoting.

- **Mailbox enforcement.** Gmail ramped enforcement from Nov 2025: non-compliant bulk mail is
  rejected, not just filtered; at ≥0.3% spam rate mitigation is off until 7 days below it.
  Postmaster Tools has a compliance-status page. Outlook.com (>5k/day) rejects mail failing
  SPF, DKIM or DMARC (≥p=none, aligned) since 5 May 2025. BIMI logos need DMARC enforcement
  plus a mark certificate: a later trust layer, not a launch task.
- **Inbox AI reads first.** Gmail Gemini summaries, Apple Mail categories and summaries, and
  Gmail's "Manage subscriptions" (one-tap unsubscribe) mean the point goes in the subject and
  first line, and low-value senders are one tap from gone.
- **Two stacks.** Transactional (Postmark, Amazon SES, Resend) apart from lifecycle (Klaviyo,
  Customer.io, Brevo, Loops), each on its own subdomain; Brevo or SES are cheap starts.
- **Incrementality.** Keep a 5–10% random holdout per major flow and compare bookings per
  person; ESP "attributed revenue" credits anyone who opened or clicked and over-counts.
  Fire events from the backend (booking created, supplier confirmed), not only pixels.
- **LLM copy, live facts.** Generated personalisation is fine for words; prices, availability,
  cancellation terms and dates are rendered from live supplier data at send time.
- **WhatsApp, late 2026** (Meta docs): from 1 Oct 2026 utility inside the 24 h window is
  charged; service replies free for 1,000 per number per month; a click-to-WhatsApp ad opens a
  free window of up to 7 days for all categories. Nigeria has its own rate line. Limits are
  per business portfolio (250 → 2k → 10k → 100k → unlimited). Since 15 Jan 2026
  general-purpose AI assistants are barred from the API; a bot scoped to Trameter bookings is
  fine. Meta's own "Business Agent" is billed per token (July 2026).
- **Law.** Nigeria: NDPA 2023 plus GAID (in force 19 Sept 2025): consent must be asked for,
  not implied by a privacy notice. EU/UK abandonment emails need consent or soft opt-in; US
  CAN-SPAM needs an address and working opt-out. Nigerian SMS needs registered sender IDs and
  hits DND filters; pair SMS OTPs with WhatsApp authentication templates.
- **Travel extras.** Wallet passes for vouchers, Gmail reservation markup (needs Google
  sign-off), calendar files on confirmation, push for app users; always show total prices.

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Airbnb — abandoned-search emails that suggest where to go (2026).** Many guests are still
dreaming, with no fixed destination or dates. Airbnb trained a transformer on each user's
bookings, views and searches (plus seasonality) to predict cities and regions, and used it in
search autosuggest and in abandoned-search emails that show listings from predicted areas. A/B
tests showed significant booking gains, strongest where English is not the main language.
**Lesson:** a browse-abandonment email for a vague traveller should widen to likely
destinations, not just repeat the one page viewed; Trameter can start with "same city, similar
tours" and grow into destination prediction. Source: [Recommending Travel Destinations to Help Users Explore](https://airbnb.tech/?p=733)

**Airbnb — one platform for promotional and transactional messages (2021).** Nearly 50 billion
messages a year across email, SMS and push. Its OMNI platform split audience, workflow,
rendering and delivery services and set a sub-30-second delivery target; a stated lesson was to
isolate spiky promotional traffic and build content governance in from day one. **Lesson:**
keep vouchers and confirmations on a path that a holiday blast cannot slow down (section 6
ground rules). Source: [Airbnb's Promotions and Communications Platform](https://medium.com/airbnb-engineering/airbnbs-promotions-and-communications-platform-6266f1ffe2bd)

**KLM — first airline on a verified WhatsApp Business account (2017).** KLM sent booking
confirmations, check-in notices, boarding passes and flight-status updates on WhatsApp and
answered questions in 10 languages, 24/7. **Lesson:** the travel use cases that earn a place in
a personal inbox are utility first (confirmation, check-in, status); Trameter's WhatsApp should
earn trust with vouchers and pickup reminders before any deal message. Source: [KLM claims airline first with WhatsApp Business Platform](https://www.phocuswire.com/KLM-claims-airline-first-with-WhatsApp-Business-Platform)

**LATAM Airlines — WhatsApp for customers who stopped reading email (2025).** From June to
September 2025 LATAM sent personalised offers (destination, days to trip, miles balance) via
the Marketing Messages API to high-value and lapsed customers who no longer responded to email
or push. Meta's self-reported results versus email: 7x click-through, 12x reservations, 5x ROI.
**Lesson:** use WhatsApp marketing for the segment email has lost, personalised by trip
context, not as a second copy of every campaign. Source: [LATAM Airlines Group success story](https://whatsappbusiness.com/resources/success-stories/latam-airlines-1/)

**Capitec Bank (South Africa) — conversational banking with a clean human handover (2025).**
Balances, statements, fraud alerts, card stops and loan offers run on WhatsApp; complex cases
go to a consultant who gets the full chat history first. Over April–October 2025 (self-reported)
half of all customer conversations were on WhatsApp, first-contact resolution reached 77%, and
a 37% larger client base was served without major staffing changes. **Lesson:** automate the
routine, hand over with context; Tereka's reminders and Trameter's trip help should follow the
same split. Source: [Capitec Bank success story](https://whatsappbusiness.com/resources/success-stories/capitec-bank/)

**Duolingo — a bandit that picks which reminder to send (2020).** The same reminder repeated
loses its effect. Duolingo's "recovering difference softmax" bandit scores each template
against eligible alternatives and penalises recent repeats. In a two-week A/B test daily active
users rose 0.5% and new-user day-1 retention 2.2%. **Lesson:** rotate copy in recurring
reminders (pre-trip nudges, Tereka pay-day prompts) and judge by retention, not opens. Source: [A Sleeping, Recovering Bandit Algorithm for Optimizing Recurring Notifications (KDD 2020)](https://research.duolingo.com/papers/yancey.kdd20.pdf)

**HBO Max — "Integration Test Email #1" (failure, 2021).** On 18 June 2021 an empty test
template ("This template is used by integration tests only") went to part of the subscriber
list. HBO Max apologised publicly and blamed an intern; the humour saved the brand, but the
process gap was real. **Lesson:** test lists must be physically separate from production
audiences, and any send to a full list needs a second check (section 4). Source: [HBO Max emailed a mysterious integration test to all subscribers](https://www.bleepingcomputer.com/news/technology/hbo-max-emailed-a-mysterious-integration-test-to-all-subscribers/)

## 9. Where to look in `references/`

| Need | File (see INDEX.md) |
|---|---|
| Core flows and campaign calendar (Dimond course), launch hype, click-tagging, VIPs, peak timing (Dimond/Gumroad), retention moments, plain text, opt-out email (Geisler/Loop), Dinner Party onboarding (Geisler/MicroConf), deliverability layers and hygiene (Olaya), seed tests and warm-up (Sturtevant) | `email-a-dimond-geisler-olaya-sturtevant.md` |
| Lifecycle scope and the playground model (Faus), always-on triggers, Monarch referral timing, AI support agent, feedback emails (Exit Five panel), cart/checkout flow, browse flow (Sturtevant), WhatsApp basics and entry points (HubSpot), WhatsApp API pricing, limits, templates, bots, Flows, travel playbook (Ram/WANotifier) | `email-b-pluginfm-panel-sturtevant-marketing-ram.md` |
