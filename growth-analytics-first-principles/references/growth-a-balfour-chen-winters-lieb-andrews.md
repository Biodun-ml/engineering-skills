# growth-a — cross-cutting principles

1. **Retention is the foundation; check it before any top-of-funnel work.** Poor retention makes acquisition spend a treadmill; better retention raises LTV, affordable CAC, viral touchpoints and upgrade odds at once. (Balfour, Optimizing Retention; Lieb, How To Keep Your Users)
2. **Judge retention by curve shape: does it flatten?** A curve that trends to zero is a PMF problem, not an optimisation problem; a low but flat curve (Google Photos at 20–40% weekly) beats a high decaying one. Holy grail: curves that flatten then rise and newer cohorts beating older ones. (Lieb; Balfour)
3. **Define cohort, active action and period honestly.** Action = the behaviour that proves value (Uber completed ride, Photos full-screen view), not app open or "is paying"; period = intended usage frequency (daily social, weekly utility, quarterly travel). Widening periods or counting notification clicks (Google+ red bell) fakes retention. (Lieb)
4. **Build cohort tables yourself from raw events before trusting a tool.** Tools may show rolling/unbounded retention or mix cohorts. Triangle (rows = cohort, columns = age, diagonals = calendar periods), normalised %, line chart per cohort, and layer cake by origin cohort. (Lieb; Andrews)
5. **Track revenue cohorts alongside user cohorts.** Net dollar retention can exceed 100% through expansion; cumulative revenue per customer x gross margin gives LTV; compare to CAC for the payback month. Treat truncated, undiscounted, ad-spend-only versions as approximations. (Andrews; Balfour on net negative churn)
6. **Segment every curve before diagnosing.** Acquisition source, persona, device, country, work vs free email: a bad blended curve is often one bad segment (paid users, Gen Z for Photos), meaning an acquisition-fit fix, not a product fix. (Balfour, Sidekick; Lieb, Google Photos)
7. **Split retention into phases with different levers.** New-user (reach core value fast), mid-term (habit), long-term (repeat value often), resurrection (dormant users). Onboarding changes shift the whole curve because early opinions stick. (Balfour)
8. **Pair quantitative indicators with qualitative "why".** Compare healthy vs unhealthy users on first-session actions, then ask them directly (Sidekick "why only one email?"; Grubhub "it's expensive" meant restaurant minimums). Data says what, conversations say why. (Balfour; Winters, Finding Growth)
9. **Reduce friction and remove concepts rather than adding features.** Pinterest removed passwords, made age/gender optional, hid boards/descriptions for the first 30 days; ask only for data that enables first value (topic picker). Contextual education is allowed. (Winters, both talks)
10. **Habit/retention loops need channels, so balance permissions against friction.** Trigger -> action via channel -> reward (LinkedIn profile-views email). Ask for push/email permission during onboarding despite the friction. (Balfour)
11. **Message like a personal assistant; every send has a cost.** Reinforce value users already found rather than teaching features; per-user ranking of templates, send-time, and frequency (from four a day to one a month); measure usage lift net of unsubscribes and app deletions; subject lines and CTAs matter, design barely does. (Winters, Finding Growth and Evolution of Growth Teams)
12. **Network products die without a dense atomic network.** Know the minimum simultaneous users for value (Zoom 2–3, Slack 5–10, Tinder hundreds per campus), launch narrow and dense, then replicate network by network; measure "zeros" (sessions where the network failed). (Chen, Cold Start)
13. **Find and over-serve the hard side.** Supply/creators/drivers are picky and ~10x costlier to acquire (Uber $200–500 driver vs ~$20 rider); build controls for them (Tinder swipe throttling). Do unscalable, manual seeding first (Tinder party, Reddit fake posts/"Flintstoning", LinkedIn mid-tier invites). (Chen)
14. **Liquidity thresholds are measurable.** Grubhub conversion jumped from ~12% to 20%+ once a search returned more than ~55 restaurants, which then directed supply sales by neighbourhood. Plot conversion vs options shown. (Winters, Finding Growth; ties to Chen's atomic network)
15. **Grow on existing platforms and programmatic pages built from your own data.** Airbnb on Craigslist, Facebook on .edu email; Pinterest topic pages from global repin data (0 to ~20% of Google traffic in a year) and Grubhub neighbourhood x cuisine pages from supply data; choose pages from internal search queries cross-checked with external volume. (Chen; Winters, Finding Growth)
16. **Network quality and density beat raw size.** Airbnb beat the bigger, better-funded Wimdu in Europe through denser inventory and a global traveller network; local networks (Uber) can be lost city by city. (Chen)
17. **Growth teams change the product, start on one fast-cycle neglected problem, and follow the traffic.** Pinterest's signup gate on SEO board pages gave +50% in two days with no drop in activation; landing pages, email and referrals iterate fast, SEO and onboarding slowly. (Winters, Evolution of Growth Teams)
18. **Set absolute goals that ladder to the company goal.** Percentages hide base rates (a 1,000% lift on ~100 users), rates let teams game numerator vs denominator, experiment counts starve infrastructure (Pinterest's 9-month email system rebuild). Same lesson: never pay growth people by revenue share or a single metric. (Winters; Balfour, Become Elite)
19. **Fundamentals over tactics.** Data analysis, forward-looking quantitative models, user psychology and storytelling outlast channel hacks; build a forward model (cohorts x acquisition) before choosing channels. (Balfour, Become Elite)

---

## Brian Balfour (CXL LIVE 2016) — Optimizing Retention: The Silent Killer and King of Growth (https://www.youtube.com/watch?v=3b3cyclNDUY)
**Retention is the base of the whole growth model: fix the shape of the retention curve before spending on the top of the funnel.**

- **Mental models / first principles**
  - Retention is what separates the top 1% of products from the rest (he cites Andrew Chen's chart: top-10 Android apps hold users far above the next tier).
  - "Silent killer": a stacked-cohort chart of weekly actives looks like growth early on even when every cohort decays to zero; growth then plateaus once new cohorts only replace lost users. You only see it if you project the cohorts forward.
  - With a curve that flattens, the same acquisition volume per period compounds into rising actives. With expanding revenue cohorts (net negative churn, e.g. Salesforce, New Relic, HubSpot) revenue curves go exponential.
  - Retention moves every other funnel lever: higher retention -> higher LTV -> can afford higher CAC (outbid competitors on paid); more time retained -> more viral touchpoints (Dropbox folder shares) -> lower blended CAC; more time -> more chances to upgrade freemium users -> shorter payback.
  - A curve that trends to zero is a product/market-fit problem, not an optimisation problem. A flattening curve is the best quantitative PMF signal.

- **Mechanisms**
  - Convert cohort tables (triangle grids) into retention curves: % of cohort still active vs. time since signup. Judge by whether the tail flattens.
  - Four parts of retention, each optimised differently:
    1. New-user (day 1 / week 1 / month 1, depending on natural use frequency): get users to the core value fast (the "aha").
    2. Mid-term: build a habit around that core value (rewire behaviour; understanding the product is not enough).
    3. Long-term: have users experience the core value as often as possible, and keep investing in the habit.
    4. Resurrection: re-engaging dormant/lost users (often ignored).
  - For each part: segment further, find quantitative differences between healthy (retained) and unhealthy (churned) users, then ask the "why" qualitatively one to one.
  - Retention/habit loops: trigger (time, location, peer action like "your friend joined") -> action delivered through a channel (email, push, social, in-app) -> reward (message, photo, ego, curiosity). Channels need permissions gathered up front.

- **Case study: HubSpot Sidekick (email tracking plugin)**
  - Problem: after fast growth, curves shifted down per cohort and trended toward zero over ~12–18 months.
  - Step 1, segment every way possible (source, landing page, tech/email client, persona, first-session actions). Corporate-email signups retained higher early and decayed slower than free-mail (Gmail/Yahoo/Hotmail) signups.
  - Diagnosis: unhealthy users sent only one email on day 1, even though the product required nothing further after install. Personal-looking emails asking "why only one email?" got hundreds of replies; the biggest bucket was "didn't have time to figure it out".
  - ~14–15 experiments over a month on the post-install landing page all failed. Re-examining data showed the real confusion: they installed an email tool and were dropped into a web app. ~68 more experiments followed.
  - What worked: (1) separate onboarding per persona (sales vs marketing etc.) with matching value prop; (2) nudge free-mail signups to use a work email (work context retains better); (3) tested education medium: video won for Sidekick but not for other products; (4) accidental finding: users who got blog content in the first days retained better, so it became a programme. Result: curves shifted up ~10–15 points, worth hundreds of thousands of users in a year.

- **Decisions & trade-offs**
  - Permissions vs friction in onboarding: asking for push/email permission adds friction before first value, but without the channel you cannot run the habit loops that drive mid/long-term retention. Do not go fully frictionless at the cost of channels.
  - A bad aggregate curve may be an acquisition-mix problem (e.g. paid users decaying to zero while others flatten), so fix targeting rather than product.

- **Rules of thumb**
  - Look at retention first when advising any company; top-of-funnel work is wasted without it.
  - Segment the curve as many ways as the tooling allows (Mixpanel/Amplitude make it easy).
  - Improvements to the first-day/first-week experience tend to lift the entire curve, because users form opinions early and rarely revise them; mature growth teams spend most time on onboarding.
  - Order habits deliberately (LinkedIn: first profile completion, later endorsements).
  - Medium of education is product-specific; test it.

- **Failure modes / gotchas**
  - Reading only the early part of a stacked cohort chart and assuming you are growing.
  - Treating "improve retention" as one vague goal instead of picking the part of the curve.
  - Optimising the wrong step for a month because the context mismatch (email product -> web app) was not visible in data; qualitative input found it.

- **LinkedIn loop examples**: mid-term trigger "you got X profile views this month" (ego) -> email -> complete profile -> more views (also feeds SEO, i.e. it is a growth loop too). Long-term: "X endorsed you" -> endorse others -> reciprocal endorsements.

- **Relevance to Sam**
  - Tereka: payday is a natural trigger (monthly/biweekly). Plot cohort curves at the payday cadence, not daily; the aha should land in the first pay cycle (first plan made and money allocated). Ask for WhatsApp/push permission during onboarding since payday reminders are the habit channel.
  - Trameter Drive Button: segment blogger retention by acquisition source, niche, and whether a first button went live in week 1; segment reader conversion by blog. Free-mail vs business-domain is a cheap quality signal for bloggers and Riselist brands too.
  - Riselist: two-sided, so track separate cohort curves for brands (repeat campaigns, revenue cohorts aiming for net expansion) and creators (repeat jobs).
  - Analytics engineering: build a cohort table model (user_id, cohort_period, activity_period, active flag, revenue) that can be sliced by any first-touch or first-session attribute; event design must capture first-session actions to find the "one email" style leading indicator.

## Brian Balfour (WMD 2016, Reforge) — How to (actually) become elite at growth (https://www.youtube.com/watch?v=7ehZn-Ma1Ow)
**Growth skill is not a pile of channel hacks; it is four fundamentals (data analysis, forward-looking models, user psychology, storytelling) mastered deeply, plus career choices that compound.**

This is a career/craft talk rather than a technical one; substance is lighter, so notes are shorter.

- **Mental models / first principles**
  - The industry is "addicted" to tips, hacks and tactics. Tactics are prescriptions: fine occasionally, but they never fix the underlying problem, and by definition they are not new approaches. Most value (company and personal) comes from solving unsolved problems. Spend ~80% of effort on fundamentals, not tactics.
  - The four growth fundamentals (a 2x2 of quantitative/qualitative x understand/apply):
    - Data analysis: extract meaning from what users have done.
    - Forward-looking quantitative models: turn analysis into decisions (should we do X? will channel Z matter? is retention good enough to sustain growth 3–6 months out? how to allocate resources).
    - User psychology: motivations behind the user's problem and value.
    - Storytelling: put that psychology into features, copy, landing pages, emails.
  - Fundamentals are channel-independent; SEO, Facebook ads, virality tricks change, fundamentals let you adapt.

- **Career lessons (five of seven he had)**
  1. Accomplishments over credentials. Google found college pedigree did not predict success and dropped it from screening; public work (GitHub, Medium, Dribbble, SlideShare) is now the evidence.
  2. Keep one foot in the known and one in the unknown. All-known work is boring and leads to obsolescence; all-unknown work produces frustration and no progress. Fast learners relate new material to what they already know. (His first PM job: told he was doing terribly because every project was fully unknown.)
  3. "T-shape" correctly understood: continually master the basics and go deep in one thing. Resumes listing ten channels after two years usually mean "okay at many, excellent at none". Depth forces you into problems with no Googleable answer, value rises exponentially with depth (fewer peers), and learning one thing deeply teaches you how to learn the next. Going deep takes roughly 1–2 focused years, and is a hypothesis you can revise, not a 10-year commitment.
  4. Choose high-impact, low-popularity work (messy, hard, important). Low/low goes to interns; high-popularity/low-impact are "glamour" projects; high/high are crowded so individual impact is diluted. Example: rebuilding sales comp for a 300-person sales team and instrumenting Salesforce to track it all. Payoffs: you learn most, become the rare expert, and gain visibility.
  5. Build and be a platform. His blog was the one item in his yearly 80/20 review for ~6 years: it got him his first job, his VCs (a ~$5M raise), and Reforge's launch (one email to subscribers funded the company for two years). Platforms make opportunities come to you, create leverage, and build a personal brand. Pick the medium that fits you (writing for him).

- **Decisions & trade-offs (Q&A)**
  - Early founder: be an expert in something first (Airbnb/Stripe/Facebook founders were deep in design/engineering), then become a generalist by necessity; when hiring for growth, hire someone deep in one thing over a generalist, ideally in your target channel.
  - Hiring: screen for "horizontal values" (voracious learner, impact focus), then judge output via mini projects or extending past work, not interview answers. His two best HubSpot performers interviewed badly and had no elite college.
  - Pay growth marketers base salary (plus performance bonus), never revenue share: metric-tied pay pushes over-optimisation of one number at the expense of harder-to-quantify impact. Hire people already intrinsically impact-driven.
  - Coaches over mentors: a coach cannot play for you; they give unbiased opinions and ask good questions.
  - HubSpot Sales: grew from 6 to ~100 people; product from thousands to hundreds of thousands of users; ~$0 to $10M in ~18 months. He frames his job as hiring and training.

- **Rules of thumb**
  - Ask yearly: which 20% of activities created 80% of value?
  - Build forward-looking models before committing resources; analysis alone is not decision-making.
  - Watch for when you drift to either end of the known/unknown spectrum and correct.

- **Failure modes**
  - Chasing the latest algorithm change; becoming obsolete by staying in safe skills; picking easy courses to protect a metric (his GPA anecdote = optimising a proxy).
  - Metric-tied incentives produce teams that over-optimise one number (a Goodhart warning that applies to growth teams too).

- **Relevance to Sam**
  - Matches Sam's engineering-growth goal: go deep (data/AI engineering) while keeping fundamentals current; prefer messy high-impact work like the GeoNames master location dataset or a Trameter tracking plan, which nobody wants but everything depends on.
  - "Be a platform": Sam already has Biodun's View, the YouTube channel and LinkedIn; publishing build notes on Drive Button / Tereka is the leverage play (Tereka launch list, Riselist creator supply).
  - For each product, build a forward-looking growth model (cohort retention x acquisition per period -> projected actives / bookings / revenue) before choosing channels.
  - Riselist incentives: be careful with creator/brand payouts tied to a single metric (views) since it invites gaming; balance with quality signals.

## Andrew Chen (Talks at Google, 2022) — The Cold Start Problem: How to Start and Scale Network Effects (https://www.youtube.com/watch?v=TSnYO34b3TA)
**A networked product is worthless until a dense enough "atomic network" exists; win small dense networks one by one (hard side first), then copy them.**

- **Mental models / first principles**
  - Network effect, via AT&T's Theodore Vail: a phone with nobody on the other end is useless; value grows with connections. Swap "phone" for chat app, dating app, workplace doc tool and the same holds: features do not matter if the right people are not there at the same time.
  - The cold start problem is the other side of that coin: with no users, the product has no value and dies.
  - Uber's term "a zero": opening the app and seeing no cars. Any session where the network fails to deliver (no match, no listing, no coworker) is a zero, and zeros cause churn to a competitor where the people are.
  - Five-stage framework from the book: (1) Cold start (build atomic networks), (2) Tipping point (create new atomic networks on demand: 2nd, 5th, 10th), (3) Escape velocity (professionalise growth, amplify network effects), (4) Hitting the ceiling (spam, trolls, misuse, overcrowding: Dropbox used for pirated films in the Philippines; Slack in a 20,000-person org; too many YouTube videos), (5) The moat (defensibility vs. new entrants).
  - Network quality/density beats raw size (contradicts naive Metcalfe's law / first-mover thinking).

- **Mechanisms**
  - **Atomic network**: the minimum number of people, connected and active at the same time doing the same thing, for the product to be valuable. Zoom: 2–3. Slack: ~5–10 on a team. Tinder: hundreds in a locality (you swipe dozens a day). Uber/Airbnb: hundreds of drivers/listings per city. Have at least a hypothesis of this threshold.
  - **Easy side vs hard side**: easy side (viewers, buyers, riders) does little work; hard side (creators, sellers, drivers, hosts, organisers) has livelihood tied to the product and is very picky about earnings and tools. Uber paid roughly $200–500 to acquire a driver vs ~$20 for a rider: about a 10x value gap. Build specific features for the hard side.
  - **Tinder**: swiping lets the most desirable members (the hard side, skewed to women) throttle how many matches they get (10/week or 500/week), fixing the old dating-site problem of inboxes flooded with thousands of messages. Cold start: features were right from v1 but texting friends failed (stigma, too few people). Fix: sponsored a popular student's party at USC, bussed attendees, required showing an installed Tinder to the bouncer; ~500 highly connected Greek-system students; next day people used the app to find people they had seen. Then repeated school by school, prioritising Southern schools with strong Greek systems (top-down via top fraternities/sororities), then spilled into LA, then NYC/SF. It is a network of hyperlocal networks that can be won or lost one at a time.
  - **Slack**: born from the failed game Glitch (tens of millions raised); team cut to ~6–7, replaced their IRC tooling with something searchable, non-technical friendly, configurable per company. Proved the atomic network on themselves, then friends' companies, then onboarded teams one at a time from a waitlist instead of a TechCrunch blast.
  - **LinkedIn** (Reid Hoffman): seed the middle of the professional hierarchy (successful but still hustling, e.g. Mark Pincus while starting Zynga), not the top (Bill Gates-level people do not need it) or entry-level (little to offer). Employees manually invited address books; invite-only for the first week.
  - **Reddit "Flintstoning"**: hard side = posters. Founders created fake accounts, posted manually, then wrote scripts scraping headlines (CNN, Digg) to fill the homepage; ran for months until one day they forgot the script and the page was full anyway. Human-in-the-loop bootstrapping, removed once the community takes over. Pairs with Paul Graham's "Do things that don't scale" (recruit users manually).
  - **Invites** (Gmail, Clubhouse): still work. Benefits: infra readiness; FOMO/status; above all each invitee arrives already connected to one person (if the atomic threshold is 5 connections, you start 20% of the way), and invites replicate an atomic network inside the same community. Clubhouse gave invites weekly to its top 25% most active users.
  - **Grow on an existing platform**: Facebook on .edu emails, LinkedIn on work email, Yelp/Zillow on Google SEO, apps on Apple's ecosystem, Airbnb by cross-posting listings to Craigslist. Airbnb also seeded supply around events like SXSW (all guests in one place at one time) and staff used the product with credits.
  - **"Come for the tool, stay for the network"** and subsidies are further playbook moves; turning a non-network product into a networked one (Word -> real-time collaborative docs -> e-signature layers) is a major upgrade path.

- **Decisions & trade-offs**
  - Launch narrow and dense vs broad blast: large companies pushing a new app to their huge audience produce many unconnected users and the network never coalesces (why incumbents struggle to clone TikTok/Clubhouse).
  - Global vs local network effects: Airbnb's network is global (US travellers going to Europe), which let it beat Wimdu (Rocket Internet clone, ~$90M funding, more staff, claimed more European inventory) within a couple of years. Uber's is city-local: winning SF does not help in London, so a city can be lost to a local rival. Slack building cross-company connections extends network reach.
  - Pick tactics by product type (social -> campuses/invites; B2B -> team-by-team).

- **Rules of thumb**
  - State your atomic network size and measure zeros (sessions where the user found nothing/no one).
  - Find and over-serve the hard side; budget acquisition per side separately.
  - Manual and unscalable is expected for the first ~100 users/customers.
  - Expand to adjacent networks where existing users already want to go.

- **Failure modes**
  - "All the right features, wrong network" (Tinder v1); quitting at that point would have been the mistake.
  - Ceiling problems at scale: spam, misuse, overcrowding; need moderation/curation features.
  - (note: the Web3/NFT section reflects the 2021–22 hype; most NFT projects lost their value as he predicted "most won't be valued", and Clubhouse faded after its invite-driven spike, a reminder that invites accelerate but do not create retention.)

- **Relevance to Sam**
  - Trameter Drive Button is a two-sided loop: bloggers (hard side: picky about revenue share, page speed, editorial control) and readers/bookers (easy side). Atomic network = one blogger niche/destination cluster with enough traffic that buttons produce bookings. Win one niche (e.g. Lagos/West Africa travel bloggers or one destination) densely, then copy. A "zero" = a button rendered with no bookable inventory for that place; track it.
  - Trameter inventory: grow on existing platforms (Viator/RateHawk supply; bloggers' SEO traffic) as Airbnb did on Craigslist.
  - Riselist: creators are the hard side for supply quality, but brands pay, so both can be hard; Flintstoning (Sam's team hand-matching creators and brands) is right at the start. Atomic network = one vertical (e.g. Nigerian beauty brands + 20–50 creators in that niche).
  - Tereka is single-player at first: "come for the tool, stay for the network" could apply later (shared household/ajo/esusu savings circles, partner budgets) where invites arrive pre-connected.
  - Event design: log match/no-match outcomes (zeros), side of network on every event, and inviter_id on signups to measure invite-chain density.

## Casey Winters (StartCon) — The evolution of growth teams & data-driven decision making (https://www.youtube.com/watch?v=3grIjWc-dug)
**A growth team scales a product that already has PMF by changing the product itself; it starts on one neglected, fast-feedback problem, then grows into funnel sub-teams with absolute goals and real infrastructure.**

- **Mental models / first principles**
  - Purpose: scale usage of a product that already has PMF, and build the playbook for doing so. No PMF -> no growth team; work on the product.
  - Three growth drivers, layered:
    1. Growth product/engineering: measurable and durable (a 5% conversion lift keeps paying for years), "free" in that it scales with engineering/design rather than ad spend. In the fastest-growing companies this is the biggest driver.
    2. Performance marketing: equally measurable, but scales with budget, not people.
    3. Brand/campaign marketing: hard to measure in short cycles, goes stale, needs new stories.
  - Why growth teams instead of marketing: marketers know SEO and virality work but lack product-roadmap access; PMs prioritise "make it better" over growth; lending a rotational engineer to marketing fails (engineers feel like the B-team, marketers lack PM skill to direct them).
  - Division of labour at maturity: core product creates or improves value; growth connects as many people as possible to the existing value.

- **Mechanisms**
  - **Starting a team**: pick one neglected problem (easy to own because nobody works on it), scoring high impact, low effort, high success odds, and short iteration cycle. Find it in data.
  - Good starting areas: logged-out experience/landing pages; email and notifications (outside core product, third-party tooling, fast to test); referrals (K-factor). Harder starts despite potential: SEO (months before Google rewards changes; you can be fired before returns arrive) and onboarding (slow to tell real activation from a short-term bump).
  - Team: engineer + designer required; PM/analyst/data scientist usual; 2–4 people; must sit together, not with their functional groups.
  - **Pinterest "Project Giftwrap"**: Casey queried Redshift on joining. Found millions of monthly Google visits to user-created board pages converting below 1% to signup, while all past conversion tests had targeted the low-traffic homepage. Clue from an earlier test: opening a previously blocked page to search engines reduced signups, i.e. the login gate was driving signups. Changes: (1) click on a pin from Google -> "sign up to see where this came from" blocker; (2) match what crawlers saw: show 25 pins then a signup modal instead of infinite scroll. Goal was +15%; result +50% signup conversion from two days of work, with no drop in search traffic and no drop in activation of the new signups. This "kinked every graph" and earned the team resources.
  - **Adolescent team**: sub-teams per funnel stage: traffic acquisition, landing conversion, activation, retention, resurrection, referral, upsell/monetisation. Which exist depends on product: at Grubhub ~85% of signups ordered the same day, so conversion and activation were one problem; at Pinterest they were distinct (especially after forced signup). Each sub-team gets its own PM/design/eng/analyst, sits together, and the whole growth team regroups to share learnings across stages.
  - Carve out product real estate to avoid turf wars (Pinterest: logged-out experience = growth; home feed = core product).
  - **Infrastructure, not only experiments — Pinterest email rebuild**: social notifications (follows, repins) fired uncontrolled; new personalised emails (more pins for your board) outperformed them but depended on data jobs taking 24+ hours, with no coordination, so users got back-to-back emails. They spent ~9 months rebuilding without experimenting: log per-user email history; rank every template per user by predicted open/click likelihood; give each user an availability window based on past open/click times; send the top-ranked template, at a per-user frequency from about four per day to one per month. Result: immediate step change, hundreds of thousands of extra returning users. Required a leap of faith.
  - **Mature team (100+ people, e.g. Uber, Facebook)**: no reserved swimlane; attacks anything preventing people reaching core value. Adds qual/quant researchers, marketers, ops per sub-team. Full-team meetings maybe quarterly, so invest in async: at Pinterest any meeting with more than two people sent notes to the whole company so interested engineers elsewhere could learn.
  - **Pinterest radical simplification**: qual research showed new users drowned in concepts. Growth team listed the essential concepts (e.g. pins are links to other sites), removed everything else for the first 30 days (collaborative boards, conversations), reintroduced later. Step change in activation.

- **Decisions & trade-offs: goal setting**
  - Use absolute goals that ladder up to the company goal (e.g. number of activated users), and own the forecast of those metrics.
  - Not percentage goals: they hide the base rate. A virality experiment grew a behaviour 1,000% but only ~100 people did it, so no business impact.
  - Not rate goals: ambiguous (absolute vs relative points), and with different teams owning numerator and denominator, the activation team gets punished when acquisition adds more marginal users. You want the most active users, not the best ratio.
  - Not experiment-count goals: they starve infrastructure work like the email rebuild.

- **Rules of thumb**
  - Follow the traffic: optimise pages that already receive volume (SEO landing pages) before the homepage.
  - Mine past failed/odd experiments for mechanisms.
  - Check guardrails after a conversion win: downstream activation quality and acquisition channel health.
  - Short iteration cycles first to earn credibility, then take on long infra bets.

- **Failure modes**
  - Pinterest set non-absolute goals for a while (his admitted mistake).
  - Uncoordinated notification systems spam users and depress engagement.
  - Too many concepts at onboarding hide core value.
  - (note: aggressive signup walls on SEO traffic can now conflict with Google's guidance on cloaking/intrusive interstitials and with user trust; Pinterest's approach was tuned to show crawlers and users the same thing. Test carefully today.)

- **Relevance to Sam**
  - Trameter: SEO pages (destination/location pages from the GeoNames master dataset) and blogger articles carrying Drive Buttons are the "board pages"; measure conversion per landing page type, not the homepage. Goal should be absolute bookings (or booked travellers), not button CTR.
  - Tereka: build a notification/email/WhatsApp system early with per-user frequency caps, template ranking, and send-time tuned around payday; avoid separate features each firing their own reminders. Strip onboarding to the one concept that matters (allocate this paycheque into cups) for the first month.
  - Riselist: as a small team, "growth" is product+ops together; pick one neglected, fast-cycle problem (e.g. brand brief -> creator shortlist turnaround).
  - Analytics engineering: log each message sent (template, channel, time) with open/click/return outcomes; this table is what makes per-user ranking possible later. Define activated-user counts as the shared absolute metric.

## Casey Winters (Drift Hypergrowth 2017) — Finding Growth: Lessons From Pinterest & Grubhub (https://www.youtube.com/watch?v=P0K3y1OU_Mg)
**Retention comes from removing friction in the core product and messaging like a personal assistant; scalable acquisition comes from programmatic SEO pages built from your own UGC or supply data.**

- **Mental models / first principles**
  - Retention gains come more from reducing friction in the core product than from adding features. Features requested by existing customers often hurt new users who are still learning the basics.
  - Use both data (what users do) and qualitative research, e.g. phone calls (why they do it).
  - Get users to value "as fast as possible, but not faster": ask only what you need to deliver value; remove everything else.
  - Message users like their personal assistant, not like a marketer. People do not hate email; they hate useless email.
  - Every email/notification has a cost: unsubscribes lose LTV; a disliked push can trigger an app delete (LTV to zero). Net effect must be positive.

- **Mechanisms & case studies**
  - **Grubhub selection threshold**: in Boston, order conversion hovered ~12% when an address search showed up to ~50 restaurants, and jumped above 20% beyond ~55. Showing more options than people believe deliver to them roughly doubles conversion and frequency. This turned into a sales targeting rule: get every neighbourhood (North End, Brookline, Allston...) above 55 results; sales knew where new restaurant signups added most value. (This is a quantified "atomic network"/liquidity threshold.)
  - **Grubhub fees**: user calls said "it's expensive" although Grubhub charged users nothing; they meant restaurant minimums ($15–20) and delivery fees made it a luxury. Grubhub asked restaurants to trial lower minimums/fees for a couple of weeks with an opt-back guarantee; a mid-ranked Chicago Costa Rican restaurant became #1 in Chicago; that case study persuaded others; minimums/fees fell steadily.
  - **Pinterest onboarding**: low-intent product. Without interest data, new users got a popular feed that suited Midwestern moms but made men or coastal women think "not for me". Added a topic picker requiring 5 picks (necessary data). Removed everything else over time: email prefilled from Android account, name read from device, password dropped (device presence is a better security signal), age and gender optional. Most Android users could enter by just picking topics.
  - **Pinterest feed decluttering**: user tests showed new users distracted by pin descriptions, "X pinned to board Y" (they did not know what a board was or who X was). Removing them packed more images per screen, raising the odds of finding something to repin, hence retention. Pure deletion work.
  - **Contextual education**: rejects "if a design needs education it is bad design". Tooltips (scroll to see more; tap a pin for closer look; pulsing Save button) raised activation.
  - **Programmatic SEO from UGC (Pinterest)**: user boards ranked but reflected one person's view. Built topic pages that look like boards but aggregate the most-repinned content across the community (~200M users), e.g. a James Turrell page. These earned more traffic and converted better to signups and actives than board pages. Topic selection: take internal search queries, run them through Google's AdWords Keyword Planner, keep those with Google volume, manually check page relevance, then launch. Went from 0 to ~20% of Pinterest's Google traffic in a year.
  - **Programmatic SEO from supply data (Grubhub)**: page for every neighbourhood/zip/college x cuisine combo (e.g. "Nob Hill Chinese") listing restaurants delivering there, with the address entry box (the key success action) at the top. Mostly ranked #1 for geo food-delivery terms. Not content marketing: it is aggregated supply data at scale.
  - **Email: reinforce found value, do not teach**: first Pinterest emails were education ("create a board", "download the app"); more people unsubscribed from the download-app email than downloaded the app. Switching to "you signed up for home decor; here is what is trending in home decor" produced large retention gains.
  - **Send time and volume per user**: send when the user historically opens (Wednesday 10am, not Thursday 5pm), built in-house for 200M+ users; "exponential" gains. Some users received thousands of emails a week and, when phoned, wanted to keep them (dopamine of others liking their taste); others get upset at more than one a month. So personalise frequency.
  - **Prove with manual tests first**: Grubhub's co-founder refused a personalised email system. Casey surveyed users in Boston, SF, Chicago (wanted: new restaurants, deals); with no deals, hand-picked five new restaurants per metro and emailed the whole city list untargeted; thousands of orders followed. That justified ExactTarget with a ~60-step process targeting restaurants that deliver to each user's address.
  - **What moves email metrics**: subject lines and CTAs matter a lot (one Pinterest engineer tested ~4,500 subject lines -> hundreds of thousands of extra weekly actives); design barely matters (3-month redesign of every email: no metric impact).

- **Decisions & trade-offs**
  - Ask for data at signup only when it enables first value (topics yes; age/gender no).
  - Supply acquisition should be targeted by where it crosses a demand-side conversion threshold.
  - Price/fee friction can sit with the supply side; the marketplace can run guaranteed trials to change supplier behaviour.
  - Evaluate each email/notification on net usage lift minus unsubscribes/app deletes.

- **Rules of thumb**
  - Plot conversion vs number of options shown; look for a step.
  - Phone users regularly.
  - SEO page candidates = internal search queries x external search volume, human-checked.
  - Spend test effort on subject lines and CTAs, not email design.

- **Failure modes**
  - Educational onboarding emails that cause more unsubscribes than the desired action.
  - Popular-content default feed that alienates non-median users.
  - Treating notifications as zero-risk.
  - (note: Google's 2022–2024 helpful-content and "scaled content abuse" policies punish thin programmatic pages; the Grubhub/Pinterest pattern still works only when each page carries unique, genuinely useful aggregated data. Gmail/Yahoo bulk-sender rules since 2024 also require one-click unsubscribe and low spam rates, so high-volume sends to unengaged users are riskier now.)

- **Relevance to Sam**
  - Trameter: programmatic pages per destination x activity (e.g. "Lagos boat tours", "things to do in Zanzibar") built from Viator/RateHawk supply plus the GeoNames/OSM master data, with the search/book box on top; choose page set from internal search logs cross-checked against keyword volume. Measure the liquidity threshold: booking conversion vs number of bookable options per destination, then direct supplier integration effort to destinations just under it.
  - Drive Button: bloggers' articles are UGC landing pages; reinforce value to bloggers with "your buttons earned X this week" emails rather than feature education.
  - Tereka: minimal signup (phone number only, then first plan); contextual tips in the cups screen; payday emails/WhatsApp should reinforce found value ("you kept N in your savings cup this month") and be timed per user's payday and open history; measure opt-outs against return visits.
  - Riselist: brand-side "selection threshold" (how many suitable creators a brand sees before booking); phone calls with brands and creators to find friction like Grubhub's fees.

## David Lieb (Y Combinator Startup School) — How To Keep Your Users (https://www.youtube.com/watch?v=VNxBZ7ka5J0)
**Cohort retention is the most quantitative answer to "did we make something people want"; the only thing that matters is whether curves flatten, and you must define cohort, active action and period honestly.**

(Teacher: David Lieb, YC group partner; founder of Bump, which pivoted into a photo app that became the basis of Google Photos, where he worked ~10 years.)

- **Mental models / first principles**
  - Track groups of new users (cohorts) separately over time instead of the blended user base; blends hide decay.
  - Flatness beats height. Product A may retain 75% at week 3 yet trend to zero; product B may lose 80% early but flatten at 20%. B is the business. Flat curves let users accumulate; non-flat curves leave you on an acquisition treadmill. Non-flattening curves = you have not made something people want.
  - Google Photos: weekly curves dropped fast but flattened at 20–40% (by country/device). Six weeks after launch that gave him confidence they could reach ~20% of humanity; four years later it passed 1B users.
  - Holy grail: curves that flatten and then rise (retained users use more over time), with each new cohort better than the last.

- **Mechanisms: three definitions**
  1. **Cohort**: usually by first-use week or month; later slice by country/region, acquisition channel, device, customer type.
  2. **Active action**: not "opened app"; pick the action most correlated with real value. Examples: Instagram "viewed 3+ posts" (filters open-and-leave), Uber "completed a ride", Google Photos "viewed a photo full screen". Rubric: imagine sitting next to a customer; whatever you would watch for to judge "they are using it as intended" is the action.
  3. **Period**: match intended usage frequency. Social/entertainment daily; utilities (Photos, Uber) weekly; travel (Airbnb, 3–4 trips/year) quarterly or even semi-annual/annual.
  - **Triangle chart**: rows = cohort, columns = periods since start; each user counted once per period regardless of frequency. Values can go up or down but never exceed initial size. Diagonals = one calendar period (summing a diagonal gives that month's actives). Normalise by cohort size for %; read across rows (cohort decay) and down columns (are newer cohorts better?). Best viewed as a line chart, one line per cohort.
  - **Layer cake**: shift rows to absolute calendar time and stack; total actives per month, coloured by origin cohort. Thick old-cohort layers under a rising top line is the chart you want.

- **Ways to fool yourself (he made all of them)**
  - **Period too long**: Bump's weekly curves were bad; before investor meetings they widened to monthly, then quarterly, and convinced themselves quarterly usage was fine. Longer periods mechanically produce higher, flatter curves.
  - **Action too easy**: notification-driven opens inflate actives. Google+ once counted a user active when they clicked the red Google+ notification bell visible inside Gmail and other Google products: big DAU, fake retention.
  - **"Paying" as the action**: users stop using before they stop paying (unused Netflix subscription). Use paying AND performed core action.
  - **Single-point retention claims**: "80% week-over-week" with no stated numerator/denominator or trend is meaningless; ask for weeks 2, 3, 4 and shape.
  - **Trusting analytics tools blindly**: some show rolling retention or "returned at any point by date X" (unbounded retention) instead of strict per-period retention, or do not separate cohorts as assumed. Build the curves yourself from logs with a script or spreadsheet first, then reconcile with the tool.
  - He also admits answering a top VC's cohort question vaguely during his Series A pitch, then Googling it afterwards.

- **How to improve curves**
  1. Improve the product: new use cases, latency, simpler flows; shows up as later cohorts flattening higher and sooner.
  2. Acquire better-fit users: a Google marketing push to Gen Z brought many young users to Photos whose cohorts retained badly; young people have fewer memories and reminisce less. Mismatch between audience and product purpose. Often the easiest lever.
  3. Slice cohorts to find which segments are flat and which are not, then target.
  4. Improve onboarding/activation: especially B2B, teach how the tool fits the workflow (what they did yesterday vs what changes today). Often cheapest.
  5. Network effects: each new user improves the product for others, so cohorts improve as density grows.

- **Rules of thumb**
  - Refresh cohort charts weekly or biweekly, not daily.
  - Always state period, action, and cohort definition alongside any retention number.
  - Curves say whether you are on track, not what to change; talk to users for the why.

- **Relevance to Sam**
  - Trameter: travel is low frequency, so quarterly/semi-annual booking retention is honest for travellers, but Drive Button bloggers should be measured weekly or monthly on "published an article with a live button" or "button earned a click", not logins. Readers are mostly one-off; measure blog-level retention instead.
  - Tereka: natural period = pay cycle (monthly for most Nigerian salary earners). Action = "allocated this pay into cups" or "logged a spend against a cup", not app open. Beware the push-notification inflation trap: payday reminders will spike opens.
  - Riselist: brand cohorts by first campaign month; action = launched a campaign in the period (quarterly may be honest for brands). Pair "paying" with "active".
  - Analytics engineering: implement strict-period cohort SQL in dbt/DuckDB from raw events (cohort_date, period_index, distinct users with core_action) and a layer-cake view; reconcile with PostHog/Mixpanel outputs; make cohort/action/period parameters explicit in the model, not hidden.

## Eric Andrews — Customer Retention & Cohort Analysis: How VCs Calculate Customer Retention (https://www.youtube.com/watch?v=OwCATJh4lNg)
**Build one cohort table of customers and one of revenue; from them derive logo retention, net dollar retention, cumulative revenue per customer, gross-margin LTV and CAC payback month.**

A spreadsheet walkthrough (finance/VC lens). Short but useful as the arithmetic backbone.

- **Mental models / first principles**
  - Cohort tables are the standard (and, he argues, only reliable) way to see retention; investors ask for them early. They work for subscription and non-subscription businesses alike (non-subscription businesses otherwise struggle to define churn).
  - Customer quality varies by acquisition period, so cohorts must be kept separate rather than averaged.
  - Revenue retention matters more than headcount retention because customers buy more or less over time.

- **Mechanisms (worked example: SaaS, $50/month, month-to-month billing)**
  - **Customer cohort table**: row = first-purchase month; month 0 = first purchase; each later column = how many of that original group purchased in month n. Example April cohort: 21 at month 0, 21 at month 1, 20 at month 2, 18 at month 3; always referenced back to the original 21.
  - **Diagonal = calendar month**: April's total purchasers are not 21 but the sum along April's diagonal across cohorts (85 in his example).
  - **Retention %**: divide each cell by the cohort's month-0 count (anchor column with an absolute reference, `$D`). January cohort of 35: ~86% at month 2, 26% still purchasing at month 12. Cohorts differ: July held 91% vs January 74% at the same age, maybe due to different marketing or an event bringing a stickier profile.
  - Upper-right triangle is empty because those months are in the future.
  - **Net revenue by cohort / Net dollar retention (NDR/NRR)**: same table with revenue instead of counts, divided by month-0 revenue. Can exceed 100% via expansion revenue (upsell, add-ons) even with flat customer counts; best SaaS companies sometimes exceed ~150%. Over 100% is not a bug.
  - **Cumulative lifetime revenue per cohort**: running sum across months. January cohort: $1,750 in month 0, $3,500 after two months, ~$14,000 by month 11.
  - **Per-customer cumulative revenue**: divide by cohort size: ~$406 per January customer after 12 months (an average across churned and retained customers).
  - **LTV = cumulative revenue per customer x gross margin** (gross margin = revenue minus direct product cost; excludes marketing and overhead). At 65% margin, $50 -> ~$33 gross profit per month; ~$264 by month 12.
  - **CAC vs LTV / payback**: CAC = acquisition spend per new first-time customer, here $115. Cumulative gross profit per customer: ~$33, $65, $95, $123 by months 1–4, so payback around the 4th purchase; ~$264 by month 12, about 2.3x CAC in year one. Use this to set the maximum affordable CAC.

- **Decisions & trade-offs**
  - Logo retention vs revenue retention: track both; revenue tells the business story, logos tell product fit.
  - Data source: SQL from your DB by a data person, Excel, or tools (he mentions Google Analytics cohorts). (note: Universal Analytics was shut down in 2023–24; GA4 has cohort exploration, but product analytics tools or a warehouse model are more reliable.)

- **Rules of thumb**
  - Always compare cohorts at the same age (same column).
  - Target LTV as a multiple of CAC and know the payback month.
  - Expansion revenue is the lever that makes revenue cohorts rise rather than decay.

- **Gotchas / corrections**
  - (note: his LTV is truncated at observed months (12) and undiscounted; real LTV needs either a fitted retention curve to extrapolate or a horizon cap, plus discounting. Using only ad spend as CAC understates cost; fully loaded CAC includes sales/marketing salaries and tools. Mixing customer counts with "purchased in month n" means non-subscription cohorts measure repeat purchase, so define the period carefully, as David Lieb warns.)
  - (note: averages hide the distribution; segment LTV by channel before raising CAC caps.)
  - Minor transcript inconsistency: he says 35 then 36 customers for the January cohort.

- **Relevance to Sam**
  - Trameter: booking cohorts by first-booking month (or quarter, given travel frequency) with commission revenue cohorts; LTV = cumulative commission x contribution margin net of supplier and payment costs; compute payback per acquisition channel, including blogger revenue share for Drive Button-sourced customers.
  - Tereka is free, so revenue NDR does not apply yet; build the same tables with "active planners" and later any monetisation (partner referrals, premium). Use the table to prove retention before any paid acquisition in naira.
  - Riselist: brand revenue cohorts with expansion (bigger repeat campaigns) are the key investor metric; aim for NDR > 100%.
  - Sam's FMVA/BIDA background fits: build these as SQL models (cohort_counts, cohort_revenue, cumulative_ltv, payback_month) feeding a dashboard, not only spreadsheets.
