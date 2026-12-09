# gtm-a — cross-cutting principles

1. **Distribution beats product quality alone.** A merely okay product with great distribution wins; plan acquisition, activation, monetisation and retention from day one. (Verna)
2. **Build loops, not funnels.** Each user's action should produce the next user (sharing, referral, word of mouth, "powered by" exposure). For Trameter, the Drive Button is itself a loop: a publisher installs it, readers book, the publisher earns, and the buttons attract more publishers and travellers. (Verna; Poyar on Calendly virality)
3. **AI answer engines and social link suppression are draining SEO and social traffic.** Being embedded inside other people's content and platforms (integrations, partnerships) is now the more defensible way to reach people. (Verna — G2 lost about 80–90%; Grosser on AEO)
4. **GTM is every function that touches a customer or earns a dollar.** Run it as one lifecycle with one segmentation framework, designed like a product journey. (Grosser)
5. **When products converge, the buying experience differentiates.** Make every touchpoint useful even if the prospect doesn't buy (whiteboard discovery, benchmarks, blueprints). Lost prospects often come back years later. (Grosser)
6. **Lead outreach with a free insight about the prospect's own situation.** Peer benchmarks and audits work as outreach, and a free grader tool works as lead generation without giving away the core product. (Grosser — Core Web Vitals benchmarks; Poyar — HubSpot Website Grader, 4M+ sites)
7. **People mostly buy to avoid risk or pain (roughly 80/20).** Upside pitches work on founders; everyone else is protecting targets, brand and career. (Grosser)
8. **Segment by observable attributes that predict revenue and wins.** Start with size x growth potential, then overlays such as business model, traffic and workload type. Treat segmentation as company-wide, and use about three attributes for an ICP. (Grosser; Lenny's three-attribute heuristic)
9. **Layer TAM -> ICP -> persona and size each layer.** Build the ICP from real customer interviews (start with your top 5, 30 minutes each), synthesise it with an LLM using customers' own words, then make it a queryable QA tool everyone uses. (Denhoff and Frost)
10. **Automate legible GTM workflows with agents, keeping a human in the loop.** Shadow your best person, encode the workflow, and track the same KPIs you would for a human. Vercel went from 10 SDRs to 1 plus an agent, at ~6 weeks to build and ~$1k a year to run, with conversion held flat. (Grosser)
11. **Mine raw interactions for why deals were really lost, and treat selling gaps as bugs to fix in weekly sprints.** Reps' stated reasons (for example "price") are often wrong. (Grosser — lost-deal and deal-bot agents)
12. **PLG fits most products at first but has a ceiling, and assisted sales takes long to build.** Add sales or partnership motions before growth stalls. Hire the first seller at about $1M ARR, once you can write the ICP down. (Grosser)
13. **Freemium is a tactic, not a default.** It needs a massive market, value that grows with use, a clear paid upgrade, low cost to serve and ideally virality. Free-to-paid conversion is about 1–5%. (Poyar)
14. **AI inference costs break freemium margins.** Margins fall from about 80–90% to about 30%, so budget free usage as marketing spend (CAC) on purpose. (Verna)
15. **Price as a product.** Align the price metric with where value and cost occur, assign an owner, kill defaults that aren't strategy (Stripe dropped its Billing free trial), move features to self-serve if demand shows it, and test often. Only about 2% of pricing changes hurt growth. (Grosser; Poyar)
16. **Bottoms-up adoption creates internal champions.** It works as paid lead generation and shortens cycles (Expensify, Yesware, Pipefy). For Trameter, this means individual writers at large travel media sites, leading to network deals. (Poyar)
17. **Brand is felt through the product.** "Unlovable" experiences are hot-fixed immediately. Founder and employee social posting plus creators (YouTube, TikTok, Instagram) are cheap, high-leverage channels for B2B as well as B2C. (Verna)
18. **Velocity and proprietary data are moats.** Small AI-native teams with blurred roles ship daily. Platforms can cut off data access, so don't build on borrowed data you can lose. (Verna)

## Jeanne DeWitt Grosser (Lenny's Podcast) — What world-class GTM looks like in 2026 (https://www.youtube.com/watch?v=RmnWHz8HD74)
**GTM is every function that touches a customer or earns a dollar; run it as one integrated, instrumented product (a designed buying journey), increasingly automated with agents built from your best human's workflow.**

- Mental models / first principles
  - Definition: GTM = marketing + sales + technical sales + customer success + support + partnerships. Problem it solves: these functions usually run overlapping-but-different strategies (e.g. different segmentation frameworks), a "Venn diagram strategy". Fix: one lifecycle from first awareness to a high-LTV customer five years in, mapped and orchestrated like product flows.
  - When products converge (AI = ~10 players chasing the same opportunity), differentiation shifts to how the product is brought to market. If products differ only at the margin, the experience of being sold to becomes a buying driver ("GTM as a product").
  - Consumption/usage models made GTM consultative: the first land is a small fraction of eventual value, so sellers must deeply understand what the customer is trying to do. AI amplifies this (buyers know they must change but not how) — forward-deployed engineering as a re-branded, embedded professional service that also feeds generalisable learnings back to product.
  - Buyers mostly buy to avoid pain/risk (quoted round stat: ~80% risk-avoidance vs ~20% upside). "Art of the possible" pitches resonate with other founders; everyone else fears missing targets, losing to competitors, brand damage, and career risk from a bad vendor choice.
  - Segmentation is a company concept, not a GTM one: it should shape what PMs build ("who is this for, where are we trying to win?"). She teaches it to every new hire in week one.
  - Company strategy = product strategy meets GTM strategy; a revenue leader should wear a GM hat (product + pricing strategy).
- Mechanisms
  - GTM engineer (GTME): a technical person who decomposes each GTM workflow and turns the legible, repeatable, mostly deterministic ones into agents. Start with inbound lead handling (most legible), then outbound at the low end (single decision maker), then install-base expansion ("next best action" from usage data). Deep enterprise prospecting (multi-level org charts, business lines) is last to automate.
  - Build method: GTME shadows the top performer (tabs open, LinkedIn, company research, databases), encodes that workflow (deterministic + agentic steps), agent makes the two calls (is the lead qualified? what to say?), does research, drafts; a human reviews and hits send; agent learns from rejections/edits.
  - Vercel result: 10 inbound SDRs -> 1 human QA-ing the agent, 9 moved to outbound. Built by one GTME at ~25–30% time over ~6 weeks. Held lead-to-opportunity conversion flat while cutting touches-to-convert (instant replies vs leads waiting overnight). Run cost ~$1k/year vs >$1M salary. KPIs tracked as for a human SDR: lead->opp conversion, touches, time to convert.
  - Stripe "Project Rosalind" (2017): a "company universe" table — one row per company, columns = sales-relevant attributes (e.g. marketplace -> sell Connect) — feeding ~80% fill-in-the-blank emails. Failed then (false positives); works now with LLMs.
  - Deal/loss bot: dump all call transcripts (Gong), Slack and email into an agent. Lost-deal review re-diagnosed the quarter's biggest loss: rep said "price", agent said never reached the economic buyer and ROI/TCO math wasn't believed (value-demonstration failure). Built in ~2 days. Now runs live, posting nudges into per-customer Slack channels ("no economic buyer yet at this stage"). Weekly: treat selling gaps as "bugs", run sprints to patch objection-handling guides, discovery guides, demos.
  - Experience design: replace the boring discovery quiz with a whiteboarding session where the customer draws their architecture — seller learns the stack/competition, customer leaves with an asset. Give value at every touchpoint even if they don't buy (customers lost often return in a later buying cycle 3–5 years on). Outreach that leads with insight: peer benchmarks of the prospect's own site performance (Core Web Vitals), content on MCP and AEO.
  - Beyond docs: publish opinionated blueprints for specific setups ("best way to do payments for a marketplace"), because you've seen every customer of that type.
  - Segmentation as a 2-axis graph plus overlays. Stripe: size (SMB/mid/enterprise = buying complexity) x growth potential (consumption business: a 200% grower beats an 8% one), then business model (B2B, B2C, platform, marketplace -> different product). Vercel: size, growth, "promote" by observable traffic (CrUX rank; OpenAI is mid-market by headcount but enterprise by traffic), and workload type (e-com vs crypto need different language). Derive segments by asking data science: what observable attributes predict $100k vs $1M spend, and where do we win repeatedly?
  - Pricing as a product: align where customers get value with where you incur cost. Stripe Billing killed its free trial (integration effort itself creates retention, so the trial added no upside). Vercel unbundled a SaaS-like bundle back toward consumption; found ~half of enterprise-SKU buyers were startups, so moved those features to self-serve -> PLG growth.
- Decisions & trade-offs
  - PLG vs sales: PLG fits most products at the outset unless built explicitly for enterprise (e.g. Sierra chasing eight-figure deals). PLG has a ceiling (no one self-serves $1M), and outbound takes long to become predictable, so companies hit walls by adding sales too late. She can't name a $100B PLG-only company.
  - First sales hire: around ~$1M ARR and only once you can write down an ICP; if customers at $1M look nothing alike, it is still an evangelist founder sale. Bring in RevOps (analytical arm of sales) earlier than you think.
  - Build vs buy agents: your own context/workflow is the unlock and building is cheap; buying 20 narrow point tools creates sprawl ("experimental run-rate revenue" — pilots that may not renew).
  - Sales comp: pay-for-performance motivates but locks priorities 12 months ahead; hurts when products launch mid-year.
  - Hiring: mix proven sellers with consulting/banking profiles (analytical, P&L/TCO talk); they cross-teach.
- Rules of thumb
  - Sellers should be indistinguishable from PMs for 10 minutes in front of engineers; best GTM orgs are half revenue, half R&D (turn call volume into roadmap signal, distinguish objection vs market opportunity).
  - Great sellers talk well under half the time; answer a question with a clarifying question; use the 5 Ws before solving.
  - ICP heuristic (Lenny): three narrowing attributes; beyond three is too fine to staff.
  - You can only automate GTM once you have a documented, replicable playbook (~10 people). Sellers spend only ~30–40% of time with customers; agents should push that to ~70%.
  - "Yes is great, no is great, maybe kills you" — a no is data.
- Failure modes
  - AI agent modelled on a 2-year rep inherits junior judgement; 20-year leader would not have sent some replies — the GTME needs sales craft, so first GTMEs came from sales engineering.
  - Reps' self-reported loss reasons (price) are often wrong; inspect raw interactions.
  - Default freemium/free trial "because that's what you do" is not a strategy.
  - Fast shipping cadence leaves GTM teams under-enabled; use agents to find where pitch breaks.
- Relevance to Sam
  - Trameter: treat the Drive Button partner side as a sales/BD motion and the traveller side as PLG/consumer. Build a "publisher universe" table (one row per travel blog: traffic rank, destinations covered, language, monetisation stack, affiliate programs used, CMS) to score and prioritise bloggers — Rosalind for Drive Button. Segment publishers by traffic (promote high-traffic small blogs), content type (destination guides vs itineraries vs reviews) and region (Nigeria/Africa vs global). Lead outreach with insight: "here are the 40 articles on your site where readers could book now, and estimated commission you are leaving on the table" — a free audit that adds value even without a sign-up. Frame the pitch around risk/loss ("your affiliate links are dead/leaking revenue") more than upside. A small Claude-based inbound/outbound agent with human-in-loop is cheap and directly in Sam's skill set; track lead->activated-publisher conversion as the KPI. Publish opinionated blueprints ("how to monetise a Lagos food blog with bookable experiences").
  - Tereka: buyers avoid risk — position around avoiding money mistakes rather than upside; a free product should still have pricing thought through as a product.

## Elena Verna (Product School; Head of Growth, Lovable) — Why Growth Playbooks Are Crumbling and What's Next (https://www.youtube.com/watch?v=Vc6ij1ilhwc)
**A great product is not enough; distribution wins, and as AI kills search and social traffic, distribution must be baked into the product itself as loops, plus velocity, data, brand-felt-in-product, integrations, founder socials and creators.**

- Mental models / first principles
  - Company = product + distribution. Many excellent products died unseen; many mediocre ones hold monopolies via distribution. Product only has to be "okay"; a great one makes distribution easier.
  - Distribution = four questions: how do we acquire, activate, monetise, retain? Winners answer them predictably, sustainably and defensibly, with internal alignment on each strategy.
  - Loops beat funnels: input (new user) -> action -> output that is reinvested as new input. Loops exist in marketing, sales and product, with different lifespans and power; acquisition and retention loops, with monetisation fuelling them.
  - Why PLG became a thing (four shifts): (1) B2B users became buyers (rebellion against top-down tools); (2) channel lifecycles collapsed — a campaign gets maybe a week of relevance vs year-long Coca-Cola campaigns of old; (3) product data became available, so you don't rely on sales anecdotes; (4) roles blurred — PMs need marketing hats, marketers PM hats, everyone an analyst. Consumer companies always did this; PLG shortcut = copy consumer products.
  - AI is now killing the channels: G2 (SEO-driven) saw ~80–90% acquisition decline post-ChatGPT; users ask LLMs instead of searching. Social platforms optimise for time-on-platform and suppress outbound links. So "SEO + SEM + marketing will grow us" no longer works.
  - Vibe coding commoditises simple SaaS: customers rebuild simple functionality themselves (forms, e-signatures, landing pages, scheduling, dashboards). 2x2: complexity x utilisation — complex/high-use is safe; complex/low-use, raise use; simple/high-use is in danger. You end up competing with your own customers (anecdote: an e-signature incumbent threatened legal action against a user who cloned it — a weak way to defend PMF).
- Mechanisms
  - Dropbox: original "give storage, get storage" referral took it to roughly its first $1B with little marketing; today ~60% of acquisition comes from a sharing loop (upload -> share -> recipient signs up).
  - Lovable: word-of-mouth loop — first generation exceeds expectations, users broadcast it. WoM is the best way to start but fizzles; invest heavily in the first ~2 minutes of activation.
  - Freemium as marketing spend: with AI, gross margins drop from 80–90% SaaS levels to ~30% or less, making freemium expensive; Lovable treats free-tier compute (over half its costs) as marketing budget rather than paying Google.
  - Shipping velocity as moat: AI-native employees with blurred roles (engineers launch and market their own features), end-to-end ownership, minimal cross-functional dependencies; ~60–70 people. Tiered launches: tier 1 roughly quarterly, tier 2 weekly, tier 3 daily/hourly.
  - Data/memory as moat and retention: user data held in product is sticky (don't hold customers hostage). Platforms weaponise data access (Salesforce cut Glean's Slack data access).
  - Brand as product function: Lovable had zero brand spend; brand is felt through interactions; internal rule "this is unlovable" triggers immediate hotfix. When software is abundant, people pick tools that make them feel something.
  - Integrations/partnerships: borrow someone else's distribution; first-mover advantage matters and the channel is uncrowded because it is manual work. Watch new platforms (e.g. ChatGPT app store) as possible next distribution shift.
  - Founder/employee socials: CEO went from no following to ~2k+ reactions per post within ~10 months; let everyone post; build in public.
  - Creators: influencer marketing works for B2B too — YouTube especially, TikTok and Instagram also.
- Decisions & trade-offs
  - Word of mouth vs engineered loops: start with WoM, but it is not durable; build structural loops (sharing, UGC, referral).
  - Freemium: reduces friction for attention, but AI inference cost makes it costly — decide consciously, budget it as CAC.
  - Integrations: high leverage but you depend on a platform that can cut you off (Slack/Glean).
  - Big-company legal/brand caution slows employee social; small companies should exploit that gap.
- Rules of thumb
  - Know your explicit acquisition, activation, monetisation and retention strategy; get the whole company aligned on it.
  - Treat your product as a marketing channel: advertise to your users and turn them into your marketers.
  - Try to rebuild your core feature on a vibe-coding tool; if easy, your moat is gone.
  - Take any integration hand offered, early.
- Failure modes
  - Over-reliance on SEO (G2 example) and on outbound links from social.
  - "AI features nobody asked for" roadmaps driven by hype/HIPPO rather than customers.
  - Monetising on commoditised functionality.
  - (note: talk is circa Oct 2025, OpenAI "apps in ChatGPT"; by late 2026 whether LLM app directories became a real distribution channel should be verified; the G2 traffic chart was through early 2025 per speaker.)
- Relevance to Sam
  - Trameter: the Drive Button is itself a distribution loop and integration strategy — Trameter rides bloggers' existing audience instead of fighting dead SEO. Design the loop explicitly: blogger installs -> readers book -> blogger earns commission -> blogger promotes Trameter to peer bloggers (add a partner-referral incentive) and every embedded button carries a subtle "powered by Trameter" that recruits new publishers and travellers. Travellers who book should be invited to share itineraries (sharing loop). Because AI answer engines are eating travel search, being inside the content (and being citable by LLMs) matters more than Trameter's own SEO. Make the first 2 minutes of publisher onboarding magical (paste URL -> instantly see buttons placed on their own article). Treat free usage of the AI pipeline as CAC. Sam's own LinkedIn/YouTube presence (founder socials) and Nigerian travel creators are cheap, high-leverage channels; consider integrations with WordPress/Substack/Ghost as borrowed distribution.
  - Tereka: free product = growth via word-of-mouth and sharing loops (e.g. shareable budget templates via WhatsApp); brand felt in product matters when many free planners exist.

## Kyle Denhoff & Andrew Frost (HubSpot Marketing, "Fieldnotes") — How to Define Your Ideal Customer Profile (ICP) (https://www.youtube.com/watch?v=WOVhHWR5B3E)
**Define who you are for before defining brand or content: layer TAM -> ICP -> persona, build it from customer conversations plus CRM data synthesised by an LLM, then make it a living, queryable QA tool the whole team uses.**

- Mental models / first principles
  - Audience before brand: you can't choose voice, content, channels or positioning without knowing who it is for. In HubSpot's "Loop" playbook the ICP is the foundation of the first ("express") phase.
  - HubSpot survey (300+ marketers): only ~48% have a clear, documented ICP — about half of teams don't know who they're talking to. (Vendor survey; treat as directional.)
  - Three layers: TAM = everyone who could plausibly want the product; ICP = the good-fit company (industry, size, region; where revenue potential is highest) — mostly a B2B concept; persona = the individual decision maker or buying-committee member (marketing director vs head of IT vs head of sales have different jobs, pains and vocabulary — marketers think CPL/ROAS, sellers think quota/pipeline). Know the size of each layer to plan and prioritise.
  - Keeping the customer present in decisions: HubSpot's early CEO brought a teddy bear named after the persona to meetings and asked it for its view. Today's equivalent: an LLM project loaded with persona data that you consult.
- Mechanisms
  - Data inputs: firmographics from CRM (industry, size, location, seniority, job role); sales and support call themes; customer surveys; content performance data (what resonates); and qualitative interviews — the highest-value and easiest start.
  - Zero-data start: pick top 5 customers, ask for 30 minutes each, record/transcribe with consent, feed transcripts plus known demographics to an LLM and ask it to draft the ICP using customers' own words. No customers yet: mine Reddit, LinkedIn, Instagram communities; ask an LLM for market trends and common personas as a hypothesis (then validate).
  - Also load your own product, features, services and pricing so the model can connect offer to audience.
  - Enablement: a shared LLM project per persona ("Growth Gabby": AI-forward, experimental marketing exec) that every marketer uses on every project — "will this resonate with her? how should I position it? which words?" An on-demand focus group. Persona saved into the marketing platform gives automatic QA checks on new content for fit and tone, aligning new and tenured staff.
  - Content "altitude" decision: persona sophistication decides 101 vs 301 depth (Gabby has set up many Facebook pages; she wants advanced paid-ads content).
- Decisions & trade-offs
  - B2B needs ICP + multiple personas (buying committee); B2C leans mostly on persona.
  - A narrower ICP sharpens channels and content but leaves other segments uncovered; covering multiple audiences is fine if deliberate.
  - LLM-synthesised ICPs are fast but only as good as the inputs; synthetic "ask ChatGPT for personas" is a hypothesis, not evidence.
- Rules of thumb
  - Document the ICP; make it something the whole company (marketing, sales, success) can recite.
  - Use customers' verbatim language in positioning and copy.
  - Make the persona a tool in the workflow, not a PDF passed around.
  - Customers usually welcome a call; just ask.
- Failure modes
  - Undocumented ICP -> inconsistent content, mixed tone, wasted spend (ad targeting that misses — the hosts' own pickleball-ad anecdote).
  - Treating an AI focus group as a substitute for real customer contact (note: the hosts imply this; LLM persona checks drift toward generic, so re-ground them with fresh interviews regularly).
  - Heavy HubSpot/CRM product plugging; the method is tool-agnostic.
- Relevance to Sam
  - Trameter is two-sided, so it needs two ICP stacks. Partner side (B2B-ish): TAM = all travel content publishers; ICP = e.g. independent travel blogs with X+ monthly visits, destination/itinerary content in markets Trameter's Viator/RateHawk supply covers well, already monetising via affiliates/ads; personas = solo blogger-owner, editor at a travel media site, agency/network manager (each wants different things: income, reader UX, ops simplicity). Traveller side (B2C): personas by trip type and origin (e.g. Nigerian diaspora planning a Lagos trip, Nigerian outbound leisure traveller to Dubai/Ghana/UK, global traveller reading a destination guide). Run 5 interviews with existing/target bloggers, transcribe, synthesise with Claude in a "Persona" project and use it to QA outreach emails and onboarding copy. Size each layer (how many travel blogs meet the ICP; how much bookable traffic).
  - Tereka: B2C persona work — salaried young Nigerians juggling multiple income streams; use WhatsApp/Reddit-like Nigerian communities (Nairaland, X) as zero-data sources.

## Kyle Poyar (ProductLed Summit; then OpenView) — Pricing for Product Led Growth (https://www.youtube.com/watch?v=bz4BB2d5sSE)
**In a product-led motion the product and pricing page do the selling, so pricing must remove friction: use freemium only when its economics fit, otherwise use free tools or low-priced bottoms-up entry, and test pricing continuously.**

- Mental models / first principles
  - Pricing is the most powerful profit lever (studies comparing EBIT impact of price vs cost vs S&M changes), yet it is a blind spot: in OpenView's benchmark ~55% said no one owns pricing, ~36% it is part of someone's job, only ~9% have dedicated resources.
  - In PLG there is no salesperson to explain value or discount; the website and product communicate value. Confusing or non-value-based pricing slows acquisition. Counter-example: a cable operator's convoluted pricing works only because it had a regional monopoly; you don't.
  - Two pricing routes to frictionless entry: (1) free — trial, freemium, or a free adjacent tool; (2) bottoms-up — individuals buy cheaply and self-serve, seeding a larger company-wide deal.
- Mechanisms
  - Adoption data (OpenView 2018 survey): free trials ~47%, customer referral programs ~29%, product-qualified leads ~8%, freemium only ~17%. Pacific Crest survey: ~73% said freemium drives no new ACV; ~13% under 10%; only ~9% said freemium drives over 25% of new ACV. Freemium is one acquisition tactic, not the default.
  - Freemium economics: free-to-paid conversion is typically low single digits (~1–5%), so 100k payers may need ~10M free users -> requires a massive, usually horizontal, market.
  - Freemium checklist: (1) massive market; (2) product gets more valuable with use (Dropbox files, Slack message archive limit as the upgrade trigger); (3) enough differentiation that free is good enough to engage but paid has clearly more (too bad = no stickiness; too good = no upgrades, a distraction); (4) low cost to serve (little support burden); (5) bonus: virality — free usage exposes non-users (Calendly invitees see the product and sign up).
  - Calendly case: huge TAM across sales, recruiting, founders; free plan limited to one event type; paid unlocks multiple event types, removing Calendly branding, team round-robin, payments.
  - Free tool instead of freemium: HubSpot Website Grader scored sites (performance, mobile, SEO, security, vs competitors) -> natural "want to improve your score?" lead into HubSpot; 4M+ sites graded, later broadened to a marketing grader. Gives value without giving away the core product.
  - Bottoms-up: self-serve purchase with no budget approval or procurement; creates internal champions who sell for you, is paid lead generation into an account, and shortens sales cycles. Expensify: employees download free, push it to finance, decision maker arrives pre-sold, "order takers" not salespeople. Yesware: huge rep-focused blog traffic (articles with 2M+ reads) -> individual reps adopt -> spread in accounts. Pipefy: one process -> more processes, users, advanced features -> six-figure deals.
  - Experimentation: Dropbox went from ~2–3 experiments/month (2012) to ~80/month, driving $100M+ incremental annual revenue, including pricing tests. OpenView survey: only ~2% of pricing changes reduced ARR growth; ~40% raised it by more than 25%.
- Decisions & trade-offs
  - Free trial vs freemium vs free tool vs low-price bottoms-up: freemium needs a huge market and low cost-to-serve; a free tool generates leads with no cannibalisation; bottoms-up suits products an individual can adopt then spread.
  - Free tier generosity: balance engagement vs upgrade incentive; set the paywall at a usage-driven value moment (storage, archive, team features, branding removal).
- Rules of thumb
  - Assign a pricing owner.
  - Make the pricing page instantly clear; value-based metric.
  - Remove product branding as a paid feature only when branding isn't your viral channel (note: Calendly keeps branding on free precisely because it drives virality).
  - Run pricing tests; the downside risk is historically small.
- Failure modes
  - Assuming freemium is mandatory for PLG; freemium too generous or too weak; high-support products giving away free tiers.
  - (note: talk is circa 2019–2020; OpenView closed its fund in 2024, and Kyle Poyar now writes Growth Unhinged. Survey numbers are pre-AI. In 2026, AI inference costs make free tiers far costlier — see Verna — and usage/outcome-based pricing is far more common than seat-based.)
- Relevance to Sam
  - Trameter: the Drive Button partner side is effectively a free product for publishers paid via commission share — classic "free to use, we earn when you earn" — so the freemium checklist matters: huge market (millions of travel posts), value grows with use (more articles enabled = more earnings, a dashboard of clicks/bookings becomes sticky), low cost-to-serve (onboarding must be self-serve, no hand-holding), and built-in virality ("powered by Trameter" on buttons, seen by other bloggers). Build a HubSpot-Grader-style free tool: "Travel Blog Monetisation Grader" — paste your blog URL, get a score of how many posts have bookable intent, dead affiliate links, and estimated missed commission vs peers; it is the top-of-funnel for publisher acquisition. Bottoms-up path: individual writers at bigger travel media sites adopt it on their own posts, then become champions for a network-wide deal with revenue share tiers (higher commission share for high-volume publishers as the paid "upgrade" equivalent). Assign an owner of commission/pricing and A/B test commission splits and payout thresholds (e.g. naira payouts for Nigerian bloggers vs USD for global).
  - Tereka: free money planner — make sure cost-to-serve (AI features, support) stays near zero; monetise later through premium features at a value moment (e.g. multi-account household planning) or partner products; a free "financial health score" tool is a natural Grader-style hook to share on WhatsApp.
