# email-b — cross-cutting principles

1. **Lifecycle is the whole human journey, not email on a funnel.** Prospect -> customer -> grown customer across email, in-app, ads, docs, WhatsApp and humans; internal handoffs must be invisible to the customer. (Ashley Faus / Freemius; echoed by Seamless.AI on Exit Five)
2. **Buyers move like kids on a playground, not down a funnel.** They jump between reviews, docs, competitors and product use; touch counts vary wildly, so design for re-entry at any point rather than a fixed path. (Faus)
3. **Lifecycle effort pays only where there is a real multi-step path to higher lifetime value.** Single-price transactional offers need little; relational, multi-product or multi-stakeholder ones need a dedicated owner. (Faus)
4. **Always-on and behaviour-triggered beats campaigns and fixed-day timers.** Use "wait until X happens" conditions (first account sync, dates chosen) and 365-day programmes instead of monthly themes. (Sue Cho / Monarch, Jonathan / Seamless.AI on Exit Five)
5. **Place the ask where the data says intent peaks, even if it is earlier than intuition.** Monarch's referral ask on trial day 1 after activation gave +64% shares, +50% referred paid subs, ~$0.5M ARR; check device mix before choosing the surface. Timing and placement beat incentive type. (Sue Cho)
6. **Separate abandonment flows by depth: browse -> cart -> checkout.** One person sits in the deepest flow only; exit filters on deeper events and on purchase; cap browse re-entry (~30 days). Verify the trigger metric, not the flow name. (Max Sturtevant, both videos)
7. **Speed then gentle escalation.** First message within 30-60 minutes, then about daily; reminder -> FAQ/social proof -> incentive (step 3) -> personal last call. No long 12-email chains. (Sturtevant)
8. **Plain-text emails from a named person convert and gather feedback.** Use them in abandonment sequences and as "reply to me" onboarding/beta check-ins; measure replies, not clicks; route replies to a human who feeds product. (Sturtevant; Naomi / Customer.io)
9. **Do not let frequency-suppression settings kill your highest-intent sends.** Turn "smart sending" off for abandonment flows; but watch complaint/unsubscribe rates because frequency fatigue is real. (Sturtevant; Faus on over-selling)
10. **Only upsell when there is new value for the customer.** Pushing more of the same erodes trust and causes churn (the oversized-portion analogy). (Faus)
11. **Support and education are lifecycle levers.** Tickets reveal content needs and adoption blockers; an AI support agent can deflect ~55% of tickets but needs a full-time owner and guardrails (never let it invent prices); live training reduces the month-3 engagement drop. (Seamless.AI; Faus)
12. **WhatsApp is a permissioned conversation channel with a reputation throttle.** Explicit opt-in, easy STOP, segmentation and relevance keep the quality rating and messaging limits healthy; blocks/reports can freeze or ban the number. (HubSpot; Ram / WANotifier)
13. **Know WhatsApp's economics: template categories + 24-hour service window.** Marketing templates cost most, utility and authentication much less, user-initiated service replies are free; design utility messages that invite replies. Budget = Meta per-message fees + platform fee. (Ram / WANotifier; HubSpot)
14. **Start WhatsApp small, then layer.** Business app (free, 256-contact broadcasts) for testing -> API via a partner for automation; first automations: greeting, away/delay notices, keyword replies, then bots, drips, Flows, integrations. Automate acknowledgement, let humans close. (HubSpot; Ram)
15. **Entry points that build an opted-in WhatsApp list:** click-to-WhatsApp ads, QR codes with prefilled text, site widget, bio/signature links, lead magnets by keyword, referral QR. (HubSpot; Ram)
16. **Travel-specific WhatsApp journey:** inquiry bot -> quote/consultant -> confirmation with vouchers -> pre-trip reminders -> on-trip support -> post-trip review and loyalty -> last-minute deal broadcasts. (Ram / WANotifier industry module)
17. **Feedback loops are cheap at any scale.** A single plain "how is it going?" email at day 3-4 after feature enablement or beta yields steady roadmap input; beta labels invite candour, big launches cause silent churn. (Naomi / Customer.io)

**For Sam (summary):** Trameter's lifecycle should be event-driven (viewed tour -> chose date -> started checkout -> booked -> trip date -> post-trip), run primarily on WhatsApp for Nigerian travellers with email as the record of truth, use live supplier prices/availability in every recovery message, avoid discount-led recovery given thin commission margins, preserve blogger attribution on recovered bookings, and treat Drive Button partners as a separate relational lifecycle with plain-text check-ins and their own channel/number.

---

## Ashley Faus (Head of Lifecycle Marketing, Atlassian) on Freemius plugin.FM — Lifecycle Marketing 101: Build, Scale, and Retain (https://www.youtube.com/watch?v=C5jRbtCRZLs)
**Lifecycle marketing is owning the whole human journey from prospect to expanded customer across every channel, not "email bolted onto a funnel"; it earns its keep only when there is a real, multi-step way to raise lifetime value.**

- **Mental models / first principles**
  - Definition: a lifecycle marketer thinks holistically about prospect -> lead -> customer -> grown customer (higher LTV). In big orgs the pieces are scattered across growth (upsell), demand gen (acquisition), product marketing, customer success (onboarding/adoption). Lifecycle is the umbrella, so roles, tools and metrics must be explicit to avoid duplicate or competing work.
  - Not just email. At Atlassian the lifecycle team also runs content syndication, paid ads with the digital team, gated vs ungated content, and in-product messaging for upgrades and feature adoption. An email-ops / Marketo specialist is a different, narrower job.
  - Prerequisite: product-market fit and a clear go-to-market motion (product-led, sales-led, partner/ecosystem-led, event-led). Product-led does not mean "the product sells itself"; it means the product and its channels let it spread fast (Canva, Jira/Confluence: useful solo, better when you invite the team). Sales-led fits tools that only work when the whole org adopts them (Salesforce, HubSpot).
  - PMF warning signal: if every deal needs custom pricing, exceptions, contract redlining, you lack PMF or picked the wrong GTM motion.
  - Transactional vs relational: a single product at a single price point (or FMCG-style "10% off, happy birthday") is transactional; lifecycle marketing matters most when there is a relationship and several ways to grow value.
  - "Playground" model replaces the linear funnel / looping journey: buyers bounce between stations (search, reviews, docs, competitors, product use) unpredictably. Nobody wakes up "in the consideration phase". Touch counts vary wildly (2 vs 45), so do not over-trust averages.
  - Internal handoffs (marketing -> sales -> CS -> support) must be invisible to the customer; they are one human, not a "prospect" then a "user".
  - Marketing owns all four Ps (product, price, place, promotion), not just promotion.

- **Mechanisms**
  - Use product-usage data and support signals to spot new problems; repeated unmet needs become input for new features/products. Example from Duarte: $1,000-ish in-person workshops; attendees kept asking for slides/follow-up, so they built an e-course that worked three ways: post-workshop value-add, standalone product at a lower price, and upsell tool ("bring your whole team to an on-site").
  - Documentation/support content moves earlier in the journey: "how hard is this to roll out?" is an acquisition question, so SEO-optimise docs and feed common adoption hurdles back into buy-intent content.
  - Content split by intent: buy-intent content -> content marketing / lifecycle; use-intent content -> product marketing + support/docs. Rule: deep product knowledge -> PMM; story, channel, asset type, syndication and media/budget mix -> lifecycle.
  - Match narrative x format x channel x audience; some narratives do not fit some formats, some formats do not fit some channels.
  - Expansion levers: feature gates vs user limits as the upgrade trigger; decide jointly with product and CS. Choose whether the next step is "more of this product" or "a different product".
  - Upgrade-from-use is not top-of-funnel: an existing user upgrading needs education/enablement on premium features, not awareness messaging.

- **Decisions & trade-offs**
  - When to hire a lifecycle marketer: when there is an obvious, multi-step path to increase LTV that needs trust-building, storytelling, or inviting others. If upgrades are a simple in-product feature gate (her example: Shield, LinkedIn analytics), product marketing + support is enough.
  - Small teams: PMM and lifecycle are usually the generalist hires; PMM brings audience/market/competitive intelligence, lifecycle brings channels, narratives, asset types, paid/owned/earned mix. They must work as one.
  - Email volume tension: email marketers want more sends because some fraction always converts; customers want fewer. Over-selling the same base without new value (her "40-ounce steak" restaurant-portion analogy) breeds mistrust and churn.

- **Rules of thumb**
  - Confirm PMF and GTM motion before building lifecycle programmes.
  - Get very close to support/CS; their tickets are your content and segmentation roadmap.
  - Only contact customers with an upsell when there is genuine new value for them.
  - Segment on all signals (site, product, social, docs viewed), not only email clicks, but accept that interests shift and some ignored messages later become wanted.

- **Failure modes & gotchas**
  - Treating lifecycle as "email on top of the funnel" shrinks scope and collaboration.
  - Linear handoffs that the customer feels ("I did my job, they signed up").
  - Upsell pressure without value -> customers feel tricked -> churn.
  - Humans are fickle: someone opts out of a topic, then later wants exactly that feature after a peer mentions it. Segmentation can never be perfect; do not over-prune.

- **Relevance to Sam**
  - Trameter: travel is mostly transactional per booking, but the relationship spans many trips, so the lifecycle value is in rebook and cross-sell (tour -> hotel via RateHawk -> next destination), not in more emails. Design the trip lifecycle as a playground: a traveller may jump from a blog article (Drive Button) to reviews to WhatsApp to checkout; make the handoffs (blog partner -> Trameter -> supplier confirmation -> support) invisible. Use support tickets and booking questions ("is pickup included?", "can I cancel?") as pre-booking content placed on the widget and in browse-abandonment messages. Sending only relevant destination/category content (segment by what they browsed and booked) cuts fatigue. For Drive Button bloggers, partner lifecycle is relational and expansion-heavy (more articles, more placements, higher commission tiers), so it justifies a dedicated lifecycle owner more than consumer email does. Over-mailing travellers who booked once with unrelated promos is the "40-ounce steak" mistake.
  - Tereka: free single-product planner is closer to transactional; lifecycle effort should go into activation and habit (use-intent content), not upsell.

## Exit Five live panel (host Dan; Sue Cho of Monarch Money, Jonathan of Seamless.AI, Naomi of Customer.io) — Lifecycle Marketing: What Is It & How to Do It Right? (https://www.youtube.com/watch?v=P6Nkkj0pjSI)
**Stop running customer engagement as monthly campaigns; run always-on, behaviour-triggered programmes, put asks at the moment data says intent peaks (even before purchase), and use plain reply-to emails as a feedback loop.**

- **Mental models / first principles**
  - Campaign mindset ("this month: G2 reviews, next month: case studies") resets every few weeks; a 365-day, behaviour-driven, multi-channel programme (email, in-app, SMS, live training, personal outreach) compounds.
  - Intuition about timing is often wrong; ask the data. Monarch assumed people refer only after they are paid and committed; analysis showed referrals peak during trial, especially day one.
  - Shared goals stop the "throw it over the fence to CS" pattern. Seamless.AI's marketing team (12 people, incl. customer education and product marketing) is compensated on net new revenue, net revenue retention (NRR) and profitability, so it owns retention too.
  - Engagement decays: first-month engagement is near-total, then weekly users drift into monthly users (a churn warning) around month three unless you keep delivering value.
  - At scale the CEO-to-customer feedback loop breaks into tickets and "telephone"; lifecycle touchpoints can rebuild it cheaply.

- **Mechanisms**
  - **Monarch referral-in-trial (Sue Cho, team of one):** events stream via Segment into Customer.io. Trigger: free trial started -> "wait until" condition listening for a first financial-account sync (an activation signal) -> check no referral already shared -> show in-app message. Hypothesis predicted 20% lift; actual +64% referral shares in trial and +50% paid subscribers via referral. Phase 2: noticed ~80% of trial starts were on web/desktop (they push web sign-up to Stripe to avoid Apple/Google app-store fees), so extended the in-app message to web: +16% relative lift in shares, +20% referrals redeemed, ~$0.5M incremental ARR. Secondary finding: users who send a referral in trial convert to paid more often (public commitment effect).
  - Incentive type mattered less than placement/marketing: switching reward from in-app credit to gift cards gave little lift; timing and how the programme is marketed drove it.
  - Measurement: Customer.io -> Amplitude funnels (message delivered -> referral shared within a 7-day window); data team runs stats (Statsig, Bayesian sizing), waiting for significance.
  - **Seamless.AI:** ~1M users, 18k paying orgs. Built an AI support agent (Voiceflow + Customer.io for in-app/email) trained on ~3,000 hours of videos/articles/knowledge base; ~7,380 conversations handled; ~55% ticket deflection. A full-time AI engineer reviews daily Q&A, fixes prompts/answers, keeps guardrails (people constantly try to get it to invent pricing). Humans handle escalations.
  - Live training as marketing: ~4 live sessions per week, ~4,982 customers trained; open to anyone (new, old, unpaid); topics go beyond product (sales/marketing strategy, guest speakers). Must itself be marketed in-app, via CSMs and automation. Amplitude detects friction (rage-clicking, repeated filter use) -> cohort -> offer live training in-product.
  - Expansion play: market to people at existing customer organisations who are not yet on the platform, with messaging different from net-new prospects; +32% NRR on growth accounts in 2025. Results: cancellation cases down ~24% YoY, auto-renewal removals down ~19.9%.
  - **Customer.io (Naomi):** feature-onboarding flow triggered when an admin enables the MCP server: email at +25 minutes with setup guide; later a plain-text "how is it going?" email at day 3-4 asking structured questions; all replies go to her inbox, not a ticket queue. Replies revealed demand for write/create capabilities (server launched read-only), which shaped the roadmap. Beta-feature email for the new email editor yields 20-30 replies/week for 18 months.
  - Success metric for feedback emails is replies categorised (feature requests, praise, confusion), not clicks.

- **Decisions & trade-offs**
  - Time-based sequences vs behavioural "wait until" triggers: behaviour wins because it fires on readiness.
  - AI agent: big deflection and better experience, but it is not set-and-forget; budget a person to train and guard it. Some customers just want a human; offer both.
  - Live education is unscalable (needs headcount) but moves retention; worth it when churn risk is high.
  - Beta labels invite candid feedback; after a big launch, unhappy users churn silently.

- **Rules of thumb**
  - Find when the desired action happens organically (referral, upgrade) and place the ask there; then test it.
  - Check which device/platform the audience actually uses before choosing the channel for a message.
  - Measure downstream outcomes (paid conversions, ARR, NRR), not just the click/share.
  - Plain-text, from-a-person, reply-to-me emails for feedback; route replies to a human.
  - Use friction signals to trigger help, not just promos.

- **Failure modes & gotchas**
  - Dumping new users into the product with only tooltips -> ticket flood and drop-off.
  - Letting an AI support bot answer pricing or make things up; needs guardrails and daily review.
  - Assuming silence means satisfaction.
  - Marketing winning while CS loses (or vice versa) when goals are not shared.

- **Relevance to Sam**
  - Trameter: test a referral/share ask at the moment intent peaks — right after booking confirmation (and possibly mid-planning, when a traveller is sharing an itinerary with travel companions), not weeks after the trip. Use "wait until" triggers on real signals (viewed 3 tours in one city, added dates, started checkout) instead of fixed-day sequences for inspire/plan/abandonment flows. Check device mix: Nigerian traffic is overwhelmingly mobile Android, so in-app/web prompts and WhatsApp outrank desktop email. An AI trip-support agent (cancellation, pickup, voucher questions) can deflect tickets but needs guardrails on prices/availability, which must come live from Viator/RateHawk, never from the model. For Drive Button partners, copy Naomi's loop: after a blogger installs the widget, send a plain "how is it going?" email/WhatsApp with 3 questions and route replies to Sam; treat it like a beta. Copy Seamless's expansion play by onboarding other writers at the same publication. Live onboarding calls/webinars for bloggers can work while the partner base is small.
  - Tereka: test a share/referral prompt right after the first budget "cup" is set up (activation), not after weeks of use.

## Max Sturtevant — How to Build a High Converting Abandoned Cart and Checkout Flow [Updated for 2026] (https://www.youtube.com/watch?v=fSXLkDEb0Fk)
**Run two separate flows (added-to-cart and checkout-started) with four tight emails over ~3 days, alternating designed and plain-text "from a person" emails, holding the discount until email 3, with exit filters and smart-sending off.**

- **Mental models / first principles**
  - About 70% of add-to-carts are abandoned (his stat; broadly in line with Baymard's ~70% average). These are near-sales you have already paid ads to acquire; doing nothing after they leave wastes that spend.
  - Cart abandonment and checkout abandonment are different events at different depths. More people abandon carts than checkouts, so a missing cart flow is usually the biggest leak. He says ~80% of the 7-9 figure brands he audits get this wrong (e.g. a flow named "abandoned cart" actually triggered by "checkout started").
  - People abandon for a reason (distraction, price, doubt, questions). The sequence must address likely objections in order, from lightest touch to strongest incentive.
  - Recency decays fast: the longer you wait, the colder the shopper and the more likely they buy from a competitor. In his tests higher frequency (daily) beat sparser schedules for abandonment.

- **Mechanisms (Klaviyo + Shopify, but transferable)**
  - Triggers: "Added to Cart" (Shopify added-to-cart metric from Klaviyo's newer Shopify integration; if missing, disconnect and reconnect the integration) and "Checkout Started". In one account the cart flow made ~$10k/30 days vs ~$7.6k from checkout.
  - Timing: email 1 at +30 min, email 2 at +1 day, email 3 at +1 day, email 4 at +1 day, then exit.
  - Email 1 (designed/graphic): reminder, dynamic block showing exact item(s) left, "return to cart" button, short product education, objection handling (e.g. reframing price per night), risk-reversal icons, support link. No discount yet (exception: a first-order discount for non-buyers only).
  - Email 2 (plain text, from founder/named person): "looks like life got busy" tone, light social proof, support offer, finish-order link. Shows up like a personal message in Gmail; among the highest converters. Long-form FAQ-style text is an A/B variant for products needing education.
  - Email 3 (designed): discount at the top with urgency, dynamic block, social proof/testimonial, FAQ or how-it-works infographic.
  - Email 4 (plain text from founder): discount expires tonight, urgency, offer help.
  - Pattern: graphic, text, graphic, text; discount introduced at email 3. No 12-email sequences: regular campaigns (3-4/week) also pull people back.
  - Flow settings: allow re-entry; profile filters that eject a person when they start checkout, place an order, or add to cart again since flow start (so they get the newest cart and no post-purchase nagging); checkout flow filter = placed order zero times. Turn OFF "smart sending" (skips anyone emailed in last 16h) for these flows, otherwise a campaign recipient who abandons the same day gets nothing.
  - Dynamic blocks differ by flow: checkout flow uses the checkout-URL property; cart flow uses a different cart link. Never just duplicate the cart flow into checkout without swapping dynamic blocks and links. Every button must use the dynamic link back to the cart/checkout.
  - Build: start from platform templates (they prewire dynamic product blocks); design in Figma, slice into images, keep slices small for load time; switch template to "text only" for plain-text emails.

- **Decisions & trade-offs**
  - Discount or not: early discounts train shoppers to abandon and burn margin; delay to email 3 or limit to non-buyers.
  - Same content in both flows saves time; slight variation avoids someone seeing identical emails a month apart.
  - Image-only emails: he claims they are fine in 2026 and big brands use them. (note: all-image emails still carry accessibility costs (screen readers, alt text), images-off rendering problems and a small deliverability risk with poor text-to-image ratios; include live text for key message/CTA and alt text.)
  - SMS can be added on the yes-path when the brand has SMS consent.

- **Rules of thumb / checklist**
  - Verify the trigger metric, not the flow name.
  - Two flows, two triggers, correct dynamic links.
  - First email within ~30 minutes.
  - Exit filters on order placed / deeper funnel step.
  - Smart sending off for abandonment flows.
  - Named-sender plain-text emails in the mix.
  - Copy what works for other brands; do not reinvent layouts.

- **Failure modes & gotchas**
  - Mislabelled triggers silently losing the biggest segment.
  - Missing added-to-cart metric due to old integration.
  - Duplicated flows with wrong dynamic properties sending broken links.
  - Smart sending suppressing high-intent emails.
  - (note: "daily emails always win" is his agency's observation, largely US DTC; watch complaint/unsubscribe rates per send; Gmail/Yahoo bulk-sender rules since 2024 require complaint rates under 0.3%, ideally under 0.1%, plus one-click unsubscribe.)

- **Relevance to Sam**
  - Trameter: map the e-commerce funnel onto travel: "viewed activity" (browse) -> "selected date/participants" (cart equivalent) -> "started checkout/entered traveller details" (checkout). Build separate flows for the date-selected and checkout-started stages, with exit filters on booking-made and deeper-step events. Travel has a hard clock: the trip date and live availability. So message 1 should go fast (30-60 min), use live price/availability from Viator/RateHawk at send time (never a cached price; prices and availability change), and the urgency is real ("only 4 spots left on Saturday", "free cancellation until X") rather than a fake discount. Travel objections to answer: cancellation policy, what's included, pickup/meeting point, safety, reviews, payment in naira/card acceptance. For Nigerian users, mirror the sequence on WhatsApp (utility/marketing template with the exact tour and a deep link back to checkout) since many will not open email quickly; use a named person ("Sam from Trameter") for the plain-text step. Commission margins on tours are thin, so prefer non-discount incentives (free cancellation reminder, flexible date) over percentage codes. If the user arrived via a Drive Button on a partner blog, keep attribution on the recovery link so the blogger still gets credit; this protects partner trust.
  - Tereka: abandonment logic maps to "started setting up a plan but did not finish" -> quick reminder with exactly where they stopped.

## Max Sturtevant — How to Create a High-Converting Browse Abandonment Flow in Klaviyo (https://www.youtube.com/watch?v=rn5hKrswboc)
**Browse abandonment targets known visitors who viewed a product but went no further; send a 4-email sequence starting 1 hour after the view, with exits to deeper flows, alternatives shown alongside the viewed item, and a discount only at email 3.**

- **Mental models / first principles**
  - The abandonment ladder has distinct rungs: site/browse (viewed product) -> cart -> checkout. Each needs its own flow so the message matches intent depth; a person should sit in only one at a time (the deepest).
  - Browse intent is weaker than cart intent: the visitor may simply not have liked the item. So the email both returns them to the item and offers alternatives.
  - Goal is to guide them back to "buy" without triggering sales resistance; escalate gently.
  - Volume reality: in one store, ~200 identifiable product viewers in a day; only visitors you can identify (known email/cookie) are reachable.

- **Mechanisms**
  - Trigger: "Viewed Product" metric (fix a missing metric by disconnecting/reconnecting the Shopify integration; custom sites need a developer to send the event).
  - Profile filters: checkout started zero times since flow start; placed order zero times since flow start; not in this flow in the last 30 days (avoid re-blasting someone who views many products); and the one Klaviyo's template misses: added to cart zero times since flow start, or safer, in the last ~7 days (people can add to cart from a collection page without viewing the product page, so they could otherwise be in both flows at once).
  - Timing: email 1 at +1 hour (not 10 minutes, they may still be browsing; not a day, interest fades), then +1 day, +1 day, +1 day.
  - Email 1 (designed): dynamic block of the viewed item (image, name, price, link), social proof (testimonials), and a product feed of other items/bestsellers.
  - Email 2 (designed): mention they looked, show item, answer FAQs plus social proof; urgency copy like "popular right now".
  - Email 3 (designed): discount (percent, amount, or free gift depending on margins) at the top, viewed item, plus other products in case they want to use the code elsewhere.
  - Email 4 (plain text, from founder/named person): personal reminder of the discount plus brand story.
  - Subject/preview examples: "Do you see something you liked?" + preview text ending in an ellipsis ("we held this for you for now..."); header copy "your order is ready to go" works because it frames the purchase as a yes away.
  - Dynamic links: use the event URL variable with a default fallback (e.g. homepage) if the event data is missing; personalise with first name where safe.
  - Smart sending OFF for all abandonment emails (Klaviyo default skips profiles emailed in the last 12-16 hours; a campaign click that leads to a product view would otherwise get suppressed).
  - Image-sliced designs: each slice needs its own link (bestsellers slice -> collection, product slice -> product).
  - A/B test inside the flow, e.g. showing vs hiding price in the dynamic block (hiding may increase clicks).

- **Decisions & trade-offs**
  - Template vs custom: platform templates are fast and prewire dynamic blocks but have gaps (missing filter); always audit filters.
  - Discount at step 3 depends on margins; free gift or amount-off are alternatives.
  - Price shown vs hidden is a test, not a rule.

- **Rules of thumb**
  - One person, one abandonment flow at a time; deeper stage wins.
  - 30-day re-entry cap for browse to avoid spamming frequent browsers.
  - Always include alternatives in browse emails.
  - Plain text from a real name as a late step.

- **Failure modes & gotchas**
  - Broken or missing view event -> flow silently sends nothing.
  - Missing add-to-cart exclusion -> double messaging.
  - Smart sending suppressing high-intent sends.
  - One big image with a single link makes all CTAs go to one place.
  - (note: a 4-email browse sequence with daily sends is aggressive for low-intent signals; watch unsubscribe/complaint rates, and in the EU/UK ensure consent for tracking-based emails; under Nigeria's NDPA 2023 behavioural marketing also needs a lawful basis and easy opt-out.)

- **Relevance to Sam**
  - Trameter: browse abandonment is the core flow for a discovery product. Trigger on "viewed activity/hotel page" for identified users (logged in, or email/WhatsApp captured earlier), wait ~1 hour, then send the viewed tour with live price and a strip of similar tours in the same city (the visitor may not have liked that specific one). Exit on dates selected (cart equivalent), checkout started or booked. Cap re-entry (e.g. once per destination per 30 days) because travel research involves many views. In email 2, answer travel FAQs (cancellation, what's included, pickup). Replace a discount at step 3 with a value lever that fits thin commission margins (free cancellation highlight, best-price note, or a small Trameter credit). For WhatsApp in Nigeria, compress to 1-2 messages max; many unsolicited template messages get the number blocked/reported, which hurts quality rating. For Drive Button traffic: the blog reader often is anonymous, so capture email/WhatsApp in the widget (e.g. "send me this trip" / "save for later") to make browse flows possible at all; credit the referring blogger on recovered bookings.
  - Tereka: little direct relevance; the "viewed but did not act" idea maps to "opened a savings goal template but never saved it".

## HubSpot Marketing — How to Use WhatsApp Marketing for Your Business (https://www.youtube.com/watch?v=VbUcW4BLDTs)
**WhatsApp is a conversation channel, not a broadcast channel: start on the free Business app, grow an opted-in list through click-to-WhatsApp entry points, keep messages human, and graduate to the API (via a provider) when you need automation and scale.**

- **Mental models / first principles**
  - Scale and attention: ~3B monthly users; the video cites a 98% open rate vs ~20% for email, and that 77% of customers expect an immediate response when they contact a company. (note: 98% open is a widely repeated vendor stat, not a measured benchmark; "read" on WhatsApp still does not mean conversion. Treat as directional.)
  - You are invited into a personal space; every message reads like one-to-one texting, which builds trust but makes intrusion costly (block/report).
  - Consent is existential: message only people who gave their number or explicitly opted in. Frequent reports can get the number restricted or banned "overnight".

- **Mechanisms**
  - Two products: **WhatsApp Business app** (free; business profile, greeting/away messages, quick replies, labels, catalog) for solo/small teams; **WhatsApp Business Platform / API** (via a provider such as Twilio, 360dialog, Zoko) for automation, CRM integration (e.g. HubSpot), bulk messaging to opted-in lists, Flows, analytics.
  - Setup checklist (app): dedicated business number; logo, consistent name, who-you-help description, hours, location; greeting message; quick replies for FAQs; away message; Meta Verified badge where available; labels (hot lead, customer, support).
  - Six list-growth entry points: (1) click-to-WhatsApp ads on Facebook/Instagram (Ads Manager: leads objective, conversion location = WhatsApp, link the number); (2) QR codes with prefilled message on signage, receipts, packaging; (3) website chat widget ("talk to a real human"); (4) WhatsApp link in Instagram bio, YouTube descriptions, email signature; (5) lead magnet ("message CHECKLIST and we'll send it"), giveaways entered by messaging; (6) referral via a shareable QR screenshot.
  - Content: casual, helpful; short voice notes (<30 seconds) for rapport/complex explanations; natural-light photos, short demo videos, PDFs, catalog items over polished assets. Status updates work like Stories to everyone who saved your number. Shareable content gets forwarded = organic growth.
  - Sales/service in one thread: answer, send photo/video, recommend, close; catalog as a mini store; personal abandoned-cart follow-up ("still thinking about it?").
  - WhatsApp Flows (API): structured in-chat forms for order status, issue submission, recommendations, bookings.
  - Metrics: open/read, response time (target 5-10 minutes; auto-reply to set expectations when busy), chat-to-purchase rate (via labels), CSAT ("was this helpful?").
  - Ads inside WhatsApp (announced mid-2025): Status ads in the Updates tab, promoted Channels in the explore/directory, paid Channel subscriptions; targeting on broad signals (location, language, interests), not chat content; never in private chats.

- **Decisions & trade-offs**
  - App vs API: app is free and fast but manual and capped (broadcast lists only reach people who saved your number, and are limited in size); API costs money (per-message template pricing) and needs a provider/tech, but enables automation, CRM sync and scale.
  - Automation vs human: automate acknowledgement and routing; humans close. Too much bot defeats why people chose WhatsApp.
  - Segment rather than blast: new-customer welcome, VIP offers, order updates for recent buyers.

- **Rules of thumb**
  - Pick one entry point and ship it this week.
  - Ask: what would I say if they stood in front of me?
  - Reply within minutes; label every conversation.
  - Never treat WhatsApp like email blasts.

- **Failure modes & gotchas**
  - Messaging without opt-in -> reports -> restriction/ban.
  - Same promo to 500 people.
  - Over-reliance on bots.
  - (note: as of 2025-26 Meta bills the Business Platform per delivered template message by category (marketing, utility, authentication), not the older 24-hour conversation model; utility templates sent inside an open customer-service window are free and service replies are free. Marketing template costs vary by country, and Nigeria rates are relatively low but not trivial at scale. Meta also applies per-user marketing-message frequency caps, so not all marketing templates get delivered. Meta Verified availability varies by country.)

- **Relevance to Sam**
  - Trameter: for Nigerian travellers WhatsApp is the primary lifecycle channel, with email as record-of-truth (vouchers, receipts). Use the API (Cloud API via a provider) for utility templates: booking confirmation with voucher PDF, pre-trip reminders (pickup time/meeting point map pin 24h before), in-trip help line, post-trip review ask; these are utility messages, cheaper and more welcome than marketing. Keep marketing templates (inspiration, deals) sparse and segmented by destination interest. Entry points: click-to-WhatsApp ads for destination campaigns, a "send this trip to my WhatsApp" option inside the Drive Button widget (consent capture plus browse-abandonment fuel), QR codes at events (Starting Out-type youth events) and on partner blogs. Human handover for questions (visa, pickup, refunds) is essential; a bot can do status and FAQs. Short voice notes from a named Trameter person fit Nigerian buyer habits for high-ticket trips. Status/Channels can carry weekly deals. For Drive Button bloggers, a WhatsApp community or channel for partners (new features, earnings tips) plus 1:1 onboarding chats is natural in Nigeria; global partners will prefer email.
  - Tereka: a WhatsApp opt-in for weekly "check your cups" reminders is likely the strongest retention lever in Nigeria; keep them utility-like and low frequency.

## Ram (founder, WANotifier) — WhatsApp Marketing & Automation Course for Businesses (2026) (https://www.youtube.com/watch?v=s0FnWlrAgWQ)
**The WhatsApp Business API is a permissioned, pay-per-template channel whose sending capacity is governed by user reactions; build it as opt-in lists + approved templates + event-triggered utility messages + bots/drips + human inbox, then map it to each stage of the customer journey.**

(Vendor course; strip the WANotifier-specific clicks and the mechanics apply to any Meta Business Solution Provider.)

- **Mental models / first principles**
  - WhatsApp campaigns run inside a feedback loop: you send, users react (reply, ignore, block, report), and those reactions determine whether you may keep sending at scale. Quality is the throttle, unlike email where volume is mostly your choice.
  - Messages land in the same screen as friends and family, so they feel one-to-one; that is the source of the high engagement (he cites 90%+ opens vs 15-25% for email) and of the high penalty for irrelevance.
  - Real-time two-way replies remove friction and move customers to conversion faster than forms/landing pages.

- **Mechanisms**
  - **App vs API:** Business app is free but broadcasts are capped at 256 contacts per list and there are no bots, analytics or integrations. The API suits high volume, multi-agent teams, automation and CRM/web/store integration; not worth it for a few hundred messages a month. API access only via an official Meta partner.
  - **Requirements:** a number that can receive a verification code (new, or migrate the Business-app number via QR); a legally registered business with government documents; a live website you own, with a privacy policy; a payment card on the Meta billing account (India additionally needs GST).
  - **Pricing:** per message, by template category and recipient country code. Business-initiated conversations must start with an approved template. Categories: marketing (most expensive), utility (transactional, triggered by user action: account created, order confirmed), authentication (OTPs, priced near utility). Inbound customer messages are free and open a 24-hour customer-service window where free-form replies are free. Total cost = Meta fees + platform/BSP subscription.
  - **Messaging limits:** start at 250 business-initiated recipients per rolling 24h until business verification and display-name approval, then 2,000/day; then 10k, 100k, unlimited. Upgrade trigger: message more than half your current limit in unique users within 7 days and pass the quality check.
  - **Opt-in:** explicit opt-in via forms, website checkboxes, or a keyword like START in chat; equally easy opt-out via STOP/UNSUBSCRIBE keyword automation. No cold outreach.
  - **Blue tick / verified badge:** free if you qualify as a notable brand (around five press links, search popularity).
  - **Campaign build:** import contacts (CSV/API), tag, custom attributes, smart segments -> create template (header text/media/carousel/limited-time offer; body with {{1}},{{2}} variables plus sample values for review; footer; buttons: call, URL, copy offer code, flow) -> approval in roughly 30 min to 48 h -> campaign: pick segment with include/exclude tags, schedule, map variables with fallback values -> advanced settings: retry failed sends, auto-unsubscribe after delivery failures.
  - **Campaign types:** promotional (launch, flash sale, seasonal); lead nurturing (one-off follow-up or drip); re-engagement (abandoned cart, win-back "we miss you"); post-purchase (cross-sell/upsell, reorder reminders, feedback).
  - **Automation layers:** basic (greeting on first contact or after long gap, delayed-response notice, out-of-office, STOP/START handling) -> keyword auto-replies (price, hours, support) -> rule-based chatbots (trigger nodes such as "new message outside an active window" or text matches; action/condition nodes) -> drip sequences (start on list add, tag change or attribute condition; stop condition; intervals; send windows) -> integrations (native plugins e.g. WooCommerce order status and abandoned cart, Zapier/Pabbly, REST API and webhooks).
  - **Click-to-WhatsApp ads:** Meta Ads Manager, leads objective, conversion location WhatsApp, prebuilt welcome message or template, optionally a WhatsApp Flow form; auto-capture leads into a list with a default tag; then bot qualifies, drip nurtures, humans close in the inbox.
  - **WhatsApp Flows:** native multi-screen forms inside the chat (lead gen, booking, purchase intent) built in JSON or the drag-and-drop playground; sent in templates, bots, or 1:1 chats; avoids drop-off from leaving to a website.
  - **Shared team inbox:** round-robin assignment, quick replies, read-receipt toggle, unread-email alerts, number masking for agents.
  - **Analytics:** delivery, read, click per template and button; flow responses; automation trigger logs; bot sessions; drip completion; API cost reports.
  - **Travel & hospitality playbook (from the industry module):** inquiry bot collecting destination, dates, group size, budget -> instant quote or handover to a consultant; booking confirmations with itinerary, tickets, vouchers as documents; pre-trip reminders (check-in, documents, weather, local rules); on-trip support with bot for FAQs and humans for changes; post-trip reviews, photo galleries, loyalty offers, new packages; broadcasts for last-minute deals and destination launches. Other industries add cash-on-delivery order verification (cuts return-to-origin losses), appointment reminders a day and a few hours before, and long-cycle drip nurture.

- **Decisions & trade-offs**
  - Marketing vs utility template: utility is far cheaper and better tolerated but must be genuinely transactional and user-triggered; mislabelled promos get recategorised by Meta.
  - Bot vs human: bots for 24/7 FAQs and qualification; humans for personalised requests.
  - Start small: one use case (e.g. order confirmations + cart reminder, or CTWA + qualifying bot), then layer drips, keywords, Flows.

- **Rules of thumb**
  - Fallback values for every variable.
  - Auto-unsubscribe numbers that repeatedly fail delivery.
  - Schedule for when the audience is active; limit frequency.
  - Track cost per conversion, not just reads.

- **Failure modes & gotchas**
  - Blocks/reports -> quality rating drops -> limits frozen, number restricted or banned.
  - Missing business registration or owned website blocks API access entirely.
  - Healthcare: avoid diagnostic details and prescription-drug promotion (policy-restricted). Similar care for financial products.
  - (note: Meta moved to per-message pricing on 1 July 2025 and since then counts limits differently; check current Meta docs for limit tiers, which have been changing at business-portfolio level, and for the per-user marketing-message cap that silently drops some marketing templates. The "blue tick" for businesses is now handled under Meta Verified/official business account and criteria have shifted; verify before promising it. Open-rate claims of 90%+ are vendor figures.)

- **Relevance to Sam**
  - Trameter: this is the operating manual for the Nigerian trip lifecycle. Requirements check: Trameter needs a registered entity, an owned website with privacy policy, and a Meta billing card; choose a BSP (or Meta Cloud API directly, since Sam can build). Map templates to the lifecycle: utility = booking confirmation + voucher PDF, payment receipt, pickup reminder 24h and 2-3h before, itinerary change alerts; marketing = inspiration, browse/cart abandonment, post-trip "where next", last-minute deals; authentication = OTP login. Use a WhatsApp Flow inside the chat for "plan my trip" (destination, dates, group, budget) to qualify leads from click-to-WhatsApp ads and blog traffic, then hand high-value trips to a human. Use the customer-service window: when a traveller messages first (e.g. replies to a voucher), follow-ups inside 24h cost nothing, so design templates that invite replies ("reply 1 for pickup details"). Start at the 250/day tier: get business verification done early before any campaign. Set STOP/START automation from day one. For Drive Button partners, a separate number or channel for partner ops (payout notices, new-feature drips, performance summaries) keeps traveller and partner quality ratings separate.
  - Tereka: utility-style reminders (pay day "fill your cups") are cheap and welcome; heavy marketing templates would hurt quality fast.

