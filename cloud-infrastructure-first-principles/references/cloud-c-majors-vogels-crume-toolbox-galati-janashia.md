# cloud-c — cross-cutting principles

1. **Resilience over perfection; failure is constant.** Distributed systems are always partly broken; an all-green dashboard means weak tooling. Invest in quality as far as it changes business outcomes, and spend the rest on detection and recovery. (Majors, *Engineering Large Systems*)
2. **Engineering time is zero-sum: guardrails beat staging.** Staging can't reproduce real data, users, concurrency or the long tail. Keep it light; put the effort into feature flags, canaries, fast rollback and prod observability. (Majors, *Large Systems*)
3. **Deploy lead time is the master metric.** Aim for merge-to-prod in ≤15 minutes, automatic and predictable. Slow, manual, batched deploys spiral into bigger diffs, lost ownership, more outages and (her estimate) roughly double the headcount for each order-of-magnitude slowdown. (Majors, *CD back in CI/CD*)
4. **One engineer, one change, one deploy; then go look.** After every ship, check three things: did it do what I meant, is it working, does anything else look weird? Every engineer should be able to deploy, roll back and debug their own code in prod. (Majors, both talks)
5. **Progressive delivery.** Roll out to about 1%, then 10%, then 100% with automated checks. Shadow-diff rewrites. Keep a constant synthetic load to prove headroom. Be most paranoid near the storage layer, where mistakes are permanent. (Majors, *Large Systems*)
6. **Changes must be small, reversible and additive.** Use expand-then-contract schemas, add API fields rather than changing existing ones, keep forward and backward compatibility so services deploy independently. (Majors, *CD*; Galati, *Well-Architected*)
7. **Everything as code; no click-ops.** IaC for infrastructure, managed config stores for settings, pipelines for change. This removes fat-finger errors and makes "new region in minutes" a config change. (Galati, *Well-Architected*; Nana, *GitHub Actions*)
8. **Cost is a non-functional requirement, alongside security.** Every engineering decision is a buying decision. In pay-per-use clouds, cost also stands in for carbon. (Vogels, *Frugal Architect*)
9. **Align the cost dimension with the revenue dimension.** Know what you earn on (orders, bookings) and make sure the dominant cost scales on the same axis. Never sell flat or unlimited plans on top of metered upstream costs; the MiFi company died that way. (Vogels)
10. **Make the meter visible.** Attribute cost per request, per feature and per app with tags or separate accounts, and give engineers billing visibility. A visible meter changes behaviour, like the hallway energy meter story. Unit cost should fall over time. (Vogels; Galati)
11. **Tier your system and build kill switches the business controls.** Tier 1 (checkout/booking) gets maximum redundancy (≥3 AZs). Lower tiers get less and can be throttled or switched off when cost or load spikes. (Vogels)
12. **Stable systems are cheap systems.** Throwing hardware at instability inflates cost. Fix root causes like GC pauses or cache locality, and paying a little more in the right place (NVMe cache, ZGC) can save far more. (Vogels / Swetel, Nubank)
13. **Taking on technical/economic debt to learn is fine if you plan to repay it.** Lambda launched on wasteful T2 isolation, then Firecracker paid off the debt. Build evolvable architectures so internals can be swapped without customers noticing. (Vogels)
14. **Utilisation target ~50–80%; right-size continuously; profile regularly.** Idle capacity is waste. Profilers find surprises, such as an "exceptional" path that ran 99% of the time. Prefer ARM/Graviton and managed services. (Galati; Vogels)
15. **Secure configuration is most of cloud security.** Remove defaults. Enforce least privilege and actively revoke access (privilege creep). Allow no shared admin accounts; use just-in-time elevation with audit logs. Monitor both hosts and network, segment by trust zone, and automate patching. (Crume, *Top 5 Misconfigurations*)
16. **Credentials are the #1 cloud attack path.** Require MFA everywhere, prefer passkeys/FIDO2, use workload identity/OIDC instead of long-lived keys, keep secrets in a manager, and pin CI actions to SHAs. (Crume; Galati; Nana + 2026 notes)
17. **Don't adopt Kubernetes for prestige.** It is powerful (HPA, bin-packing, RBAC, CRDs/operators, Helm) but costs weeks to months of setup and expert debugging, and it is close to a one-way door. Small teams should use managed container platforms and go to managed/autopilot K8s only when there is a concrete need. (DevOps Toolbox)
18. **Anticipate failure offline and learn from every incident.** Run "what if dependency X dies" tabletop exercises, automate recovery so the app resumes by itself, and write blameless COE/postmortems with action items. Never repeat a mistake. (Galati; Majors)
19. **Small, fast, cheap models over giant ones when they suffice; AI predicts, humans decide.** Keep a human in the loop and feed false positives back into retraining. (Vogels, Thorn and radiology demos)

## Charity Majors (Honeycomb) — Engineering Large Systems When You're Not Google or Facebook (https://www.youtube.com/watch?v=DfAwKS1NShs)
**Everyone tests in production whether they admit it or not; spend finite engineering effort on safe deploys, fast detection and rollback rather than on making staging look like prod.**

- **Mental models / first principles**
  - "Test before prod" vs "test in prod" is a false choice. You do both; the real constraint is a finite budget of engineering time, and it is zero-sum: every hour spent hardening staging is an hour not spent on guardrails, detection and rollback.
  - The goal is resilience, not zero failure. In a distributed system many partial-failure states exist all the time; a dashboard that is "all green" mostly means the tooling cannot see the failures. Invest in quality only as far as it makes a business difference, accept the rest.
  - Architecture has moved from a LAMP stack (failures mostly *known unknowns* that you add checks for) to systems that behave like a national power grid: some faults are hyper-local (one tree on one street), some only show up in aggregate patterns (every bolt from one batch rusting fast). Most pages in a healthy org should be *unknown unknowns*; anything known should be fixed and automated away.
  - Distributed systems have a very long thin tail of one-in-a-million events (several bugs aligning). Staging will essentially never catch them.
  - Every deploy (this build × this environment × these hosts) is itself an experiment you cannot run beforehand. Deploy scripts are production code.
- **Mechanisms**
  - Staging is "a glorified laptop": no real data (security/logistics stop you mirroring it), no real users, no real concurrency. Useful, but sharply diminishing returns.
  - Gold standard for pre-prod realism is capture-and-replay of production traffic with tunable concurrency; only feasible for some components and scales.
  - Canary progression: robots watch a small slice (her Facebook example: ~1% of users in one region), then 10%, then 100%, promoted programmatically. Even a crude canary (deploy to 10% of hosts, wait 5 minutes, deploy rest) is a big win over all-at-once.
  - Shadow/dark traffic for rewrites: a proxy forks each request to old and new implementations, returns the trusted response, diffs the outputs; later flip which one answers and keep diffing. Service meshes (Linkerd, Istio) support traffic mirroring.
  - Constant synthetic load: some teams run ~20% artificial load against production permanently, which guarantees 20% headroom (switch it off in an emergency) and continuously proves the system works.
  - Cited research: roughly 80% of caught bugs come from ~20% of tests, so piling on more pre-prod tests has fast-shrinking value.
- **Decisions & trade-offs**
  - Test pre-prod: known unknowns, the failure modes you already know (think of monitoring checks as "unit tests for operations").
  - Test in prod: behaviour (A/B tests), real load, edge cases tied to one customer/node/query, the unique deploy combination, canaries.
  - Be more paranoid the closer you are to the storage layer: data mistakes are permanent and can kill the business; there capture/replay and shadowing earn their cost.
  - Prefer buying mature tooling (feature flags, observability) over building it; talent is scarcer than money.
  - If you can run a simple stack (a few servers, a monolith), do that; don't go microservices because it's fashionable.
- **Rules of thumb / checklist**
  - Stop trying to keep staging in sync with prod.
  - Use feature flags to separate deploy from release.
  - After every ship, go look at it in prod: did the intended thing happen, does anything else look odd? Make this muscle memory instead of "ship and wait to be paged".
  - Every engineer who can commit should be able to deploy their own code, roll it back to a known-good state, and debug it in prod before escalating.
  - Everyone should know what "normal" looks like on the dashboards, or they cannot recognise abnormal.
  - Users should not notice your failures.
  - Ask ops questions in software-engineer interviews to signal those skills are expected.
  - Need to break results down by build ID / host / customer: requires high-cardinality observability.
- **Failure modes & gotchas**
  - In most companies over ~50 people, deploys cause nearly all outages, yet release engineering is chronically underinvested.
  - Big companies still deploying all artefacts to every host at once go down often.
  - Staging environments are rarely monitored properly, so they don't even give the signal people think.
  - Engineers afraid to touch production: the fix is lots more tooling plus repeated exposure.
- **Relevance to Sam**
  - For Trameter APIs and supplier integrations (Viator, RateHawk, Coras), a lightweight staging plus strong prod guardrails beats an expensive staging clone; supplier sandboxes never behave like production anyway.
  - Put new Drive Button widget versions behind flags and canary them to a few publisher sites/a percentage of page views before global rollout via the CDN; keep the previous bundle hot for instant rollback.
  - For supplier adapter rewrites, run new and old side by side and diff results (shadow mode) before switching.
  - Be most cautious with bookings/payments data (Tereka money data too): use migrations with backups and replay; that is where mistakes are permanent.
  - Tag every event with build ID so a regression can be pinned to a deploy within minutes.
  - Note: the canary/feature-flag tooling gap she complains about (c. 2018) is largely filled now: Argo Rollouts, Flagger, LaunchDarkly/Unleash/OpenFeature, cloud-native traffic shifting.

## Charity Majors (SVDevOps meetup) — Putting the CD back in CI/CD (https://www.youtube.com/watch?v=B-ctJnFNaiw)
**Most teams do CI but not CD; automatically shipping every merge to production within ~15 minutes is the single highest-leverage practice, because deploy lead time drives a self-reinforcing loop of team size, outages and burnout.**

- **Mental models / first principles**
  - CI (tests run automatically after merge) was only ever meant as the prelude to CD: every merged change is automatically deployed to production with no human in the loop. Most orgs that say "we do CI/CD" stop at CI.
  - The target metric is lead time from writing code to it running in prod: about 15 minutes or less, and *predictable*. Short enough that the author has not paged the context out of their head; predictable enough that "merge, then go look at it" becomes reflex.
  - Unshipped code "ages like milk, not wine". Long lead time → bigger diffs → slower reviews → more context switching → waiting on each other → manual deploys → batched changes. Once 30 people's changes ship together, ownership is gone: either interrupt all 30 or bisect afterwards.
  - "One engineer, one diff, one deploy" keeps ownership clear. Your job is not done until you have watched users use your code in prod.
  - Her (explicitly un-rigorous, experience-based) rule: if N engineers suffice with ≤15-min deploys, you need ~2N when deploys take hours, ~4N for days, ~8N for weeks. It is a feedback loop, so cost grows roughly exponentially: you start needing dedicated SRE, build/release teams, more managers, narrower specialist teams.
  - Example: Honeycomb ran a storage engine, query planner, UI, SRE, security and a dedicated-tenancy product with ~8 engineers for two years; she estimates weeks-long deploys would have needed 60–80.
  - Learning rate: a team shipping in 15 minutes does ~2,000–3,000 deploys a year; a monthly-release team does ~12. The former learns orders of magnitude faster.
  - The human response to fear is to slow down and add process; 15 years of data (DORA reports, *Accelerate* by Forsgren/Humble/Kim) say speed is safety. Expect short-term wobble for 6–12 months of transition, then large gains.
- **Mechanisms**
  - After deploy, ask three questions: did it do what I meant, is it working as intended, does anything else look weird? The third cannot be automated; it is how you find unknown unknowns, and your gut gets trained over time.
  - Instrument code while writing it, with an eye to how "future you" in 15 minutes will verify it.
  - Honeycomb's actual CD: CircleCI on merge builds, runs tests, uploads the artefact to S3; production nodes poll and pull the new artefact. A cron + bash script she wrote, in prod 4.5 years.
  - She prefers **pull-based** deploys at scale: each node verifies it fully received the artefact, retries itself, and nodes can stagger naturally. Push deploys should not be manual. Argo / Spinnaker were suggested in Q&A as pull/GitOps-style tools.
- **Decisions & trade-offs**
  - Coordinated changes across services: keep diffs small and make every change forward- and backward-compatible (e.g. server supports old and new API versions simultaneously; no breaking changes). CD forces this discipline, which you should have anyway.
  - Regulated / embedded / robotics environments: same goal, adapted, e.g. continuously deploy to an internal environment so engineers still get the fast cadence.
  - Microservices vs monolith: the operational cost of many services pushed teams back toward the middle; the right answer depends on the people and the org's history.
  - CD and observability are coupled: with long lead times, real-time insight seems unnecessary; once you ship fast you need to ask your production data arbitrary questions.
- **Rules of thumb / checklist**
  - Measure the four DORA metrics: deploy frequency, lead time, change failure rate, time to restore.
  - Every merge deploys automatically; no manual triggers, no human gates, no batching.
  - Each deploy contains one engineer's merge.
  - Senior engineers: don't wait for permission; start small.
  - Leaders' one job: close the gap between what the team knows it should do and what it does.
  - Make the case to executives with data, not intuition.
- **Failure modes & gotchas**
  - Manual deploys and human approval steps lead inevitably to batching, then to lost ownership and slow incident attribution.
  - Bugs found months later are found by someone else, harder to reproduce, often by users; ~80% of bugs (her claim) can be caught by the author watching their own change go live.
  - Teams without CD burn out and lose their best engineers; friction wears people down, not shipping.
  - Vendor risk: she cites Travis CI degrading after acquisition, a reminder to keep pipeline definitions portable.
- **Relevance to Sam**
  - For a tiny team, CD is the force multiplier: GitHub Actions on merge to main → build container → push to registry → deploy automatically (Cloud Run / ECS / Fly / a GitOps controller pulls it). Target <15 minutes main-to-prod for Trameter APIs, Tereka and Riselist sites.
  - Supplier integrations (Viator, RateHawk) change schemas: version your own API contracts and keep changes backward compatible so the widget, backend and data pipelines can deploy independently.
  - For the Drive Button widget served from a CDN, use immutable, versioned bundles plus a small loader pointing at the current version: deploy = flip pointer, rollback = flip back.
  - Pair CD with build-ID-tagged telemetry (OpenTelemetry) so you can watch each change land.
  - Note: by 2026 "GitOps" pull-based CD (Argo CD, Flux) is mainstream for Kubernetes; for non-K8s stacks, managed platforms provide the pull-style rollout for you. DORA added a fifth metric (reliability) and later reports discuss rework rate.

## Werner Vogels (AWS) — AWS re:Invent 2023 Keynote: The Frugal Architect (https://www.youtube.com/watch?v=UTRBVPvzt9w)
**Treat cost (and sustainability, for which cost is a proxy) as a first-class non-functional requirement: design so cost grows along the same dimension as revenue, meter it per request/feature, build business-controlled knobs to dial it, and keep optimising.**

- **Mental models / first principles**
  - Hardware constraints once forced frugal creativity (pre-cloud Amazon kept ~15% capacity over forecast peak; a viral "1,000 Wiis at 11:00" post caused a self-inflicted traffic spike and limited what the business could try before Black Friday). Cloud removed the constraints and the pendulum swung to "speed above all", losing the art of architecting for cost. Self-imposed constraints can bring the creativity back.
  - Non-functional requirements: security, compliance and accessibility are non-negotiable; performance, availability etc. are trade-offs; add **cost** and **sustainability** with equal weight. "Every engineering decision is a buying decision."
  - Cost tracks resources consumed, so in pay-per-use clouds cost is a reasonable proxy for carbon.
  - His "Frugal Architect" laws, grouped as Design / Measure / Optimise (thefrugalarchitect.com): make cost a non-functional requirement; align cost with revenue (systems that last align cost to business); architecting is a series of trade-offs; unobserved systems lead to unknown costs; cost-aware architectures implement cost controls; cost optimisation is incremental; unchallenged success leads to assumptions ("we've always done it this way").
- **Mechanisms & examples**
  - **Cost-following pricing**: S3 launched planning to charge for storage and transfer, then discovered request count was a third real cost driver and added it. Lesson: for anything new you can't predict usage; observe resource use per operation and react.
  - DynamoDB: eventually-consistent read hits one replica, strongly consistent read needs a quorum (about twice the work), so priced at half. Price/cost mirrors mechanism.
  - **Align cost with revenue**: Amazon's revenue dimension is orders per minute; infra cost must scale on that same dimension and benefit from economies of scale so margin widens. Counter-example: a MiFi startup sold an "unlimited" plan over a wholesale telco it paid per GB; users streamed video, cost scaled on a dimension revenue didn't, company died.
  - **Lambda / Firecracker as deliberate debt**: launched on T2 instances (smallest VM giving hard isolation per account) knowing it was wasteful: some VMs nearly idle, others swamped by thousands of synchronous invocations, no fine-grained placement. They took on "technical and economic debt" to learn usage, ran a parallel greenfield effort, then paid it off with Firecracker microVMs on KVM (fast boot, tiny isolation boundary, safe multi-tenancy, hotspot management). Customers were migrated transparently and got faster, more predictable performance; Firecracker also enabled Fargate.
  - **Evolvable architecture**: S3 analogy, from single-engine Cessna to a fleet of jets refuelled mid-air with passengers moved between planes unnoticed. Design so internals can be swapped without customer impact.
  - **PBS case**: on-prem streaming collapsed on Sesame Street's 40th anniversary (2009). Lift-and-shift onto OpsWorks with time-based scaling was still inefficient; re-architecting (stream from S3 + CloudFront, containers on ECS/Fargate) cut streaming cost ~80%. Lift-and-shift of an inefficient system stays inefficient.
  - **Nubank (Cat Swetel)**: Pix instant payments (10-second latency requirement from the central bank) outgrew card transactions within ~a year, destabilising 1,000+ Clojure microservices while cost scrutiny rose. Hypothesis: much cost came from throwing hardware at instability, so stabilise and cost follows. Changes: ZGC instead of G1 for services with long stop-the-world pauses (more RAM, same steady state, far lower max pause); Datomic (on DynamoDB, with in-memory + ElastiCache) suffered poor data locality, so instead of more RAM they cached on local NVMe disks, saving ~$3,500 for every $1 spent in one flow; each business unit got an "AWS cost champion" and leaders were expected to understand the infra. Results: high-severity incident time down an order of magnitude, P99 latency vs SLA down 92%, cost stabilised. Stable systems are efficient systems.
  - **Measure**: Amsterdam houses in the 1970s oil crisis: identical houses used ~1/3 less energy when the meter was in the hallway instead of the basement. Visible meters change behaviour. Compute cost per request per microservice (simplest: cost over period ÷ requests), aggregate transitive cost for a whole page (Amazon home page fans out to hundreds of services), relate each feature's cost to its conversion contribution. Cost per request should fall over time. Latency-conversion experiments (e.g. P99 from 1.7s to 1.6s) tell you when further spend stops paying.
  - **Cost controls / tiering**: decompose the app into tiers. Amazon tier 1: search, browse, cart, checkout (and reviews, promoted from tier 2 after it was found that customers stop buying without them). Tier 2: recommendations, personalisation. Tier 3: bestseller lists. Spend resilience accordingly: tier 1 across ≥3 AZs, tier 2 maybe 2 AZs, tier 3 can be down 5 minutes. Build switches/dials (turn off, throttle, disable prefetch, show less detail) and put them in the business's hands.
  - **Optimise**: kill digital waste (PBS turned off a series watched twice a month), shut dev environments at night, right-size, move to Graviton (ARM), don't ship 5 MB images the browser shrinks, question 8K streaming. Profile continuously: a flame graph showed 8% GC and an unexpected network/exception hotspot; the code treated a case as exceptional that actually occurred ~99% of the time; replacing exception handling with if/else cut that share from 42% to 27%.
  - Language choice: cites Pereira et al. energy study showing Python/Ruby roughly 50x the energy of C++/Rust; Firecracker and much of S3 are Rust. Operating cost dwarfs build cost over a system's life. (note: the multiplier is workload-dependent and from microbenchmarks; for I/O-bound API glue the language rarely dominates cost. Treat it as a reason to profile hot paths, not a blanket rewrite mandate.)
  - Second half (AI): "good old-fashioned" ML still matters; small, fast, cheap models are what hospitals can run on every scan. His hobby hemorrhage detector: Kaggle CT dataset (~700k labelled images), S3, 70/15/15 split, SageMaker fine-tune, endpoint, then SMS alert to the neurologist (who prefers a 3 a.m. false positive to a miss). Thorn: trained CSAM classifier on-prem at legally authorised sites, debugged pipelines on benign data in EC2/EKS first, distributed the model via ECR, user-submitted false positives feed retraining, human makes the final call. "AI predicts, professionals decide."
- **Decisions & trade-offs**
  - It's fine to launch on wasteful infrastructure to learn, if you explicitly log it as debt with a repayment plan; interest compounds.
  - Spend on resilience by tier, not uniformly.
  - Paying more (RAM for ZGC, NVMe) can lower total cost if it removes instability.
- **Rules of thumb / checklist**
  - At day one, write down the revenue dimension and make sure the dominant cost scales on it.
  - Tag every resource by application; build a per-request and per-feature cost dashboard everyone sees.
  - Define tiers and the knobs for each; agree with the business who turns them.
  - Schedule regular profiling and waste hunts; expect cost per unit to drop over time.
  - Challenge platform/language habits periodically.
- **Failure modes & gotchas**
  - Unlimited plans over metered upstream costs (MiFi death).
  - Lift-and-shift without re-architecture (PBS).
  - Scaling hardware to mask instability (Nubank).
  - Exception paths that become the common path.
- **Relevance to Sam**
  - Trameter: supplier API calls, LLM tokens and map/geo lookups are the real cost drivers; revenue is per booking/commission. Cache supplier search results, meter cost per search and per booking, and alert when cost-per-booking drifts. Never offer "unlimited" partner/API tiers priced flat over metered LLM or supplier costs.
  - Drive Button: per-page-view cost must be tiny relative to the commission per booking it drives; serve static bundles and precomputed button data from a CDN and run LLM injection offline/batch, not per view.
  - Tier Trameter: booking/checkout and payment webhooks = tier 1 (multi-AZ, idempotent); search/recommendations = tier 2; blog widgets, trending lists = tier 3 with kill switches.
  - Tereka (free product) and Riselist: cost must stay near zero per user; scale-to-zero serverless/containers, ARM instances, small models rather than big LLMs where a classifier suffices.
  - Note: myApplications and CloudWatch Application Signals are AWS-specific features announced in 2023; CodeWhisperer has since been folded into Amazon Q Developer.

## Jeff Crume (IBM Technology) — Top 5 Cloud Misconfigurations (https://www.youtube.com/watch?v=nwjROTpVpQQ)
**A system is only as secure as its configuration: most cloud breaches come from defaults left on, excess privilege, blind spots, flat networks, unpatched software and weak credentials, not from exotic attacks.**

- **Mental models / first principles**
  - IBM's 2023 Cost of a Data Breach report ranks cloud misconfiguration as the #3 breach cause, behind phishing and stolen credentials. The list follows the NSA/CISA joint advisory on top misconfigurations (2023).
  - Hardening = taking a system that ships "soft" (configured for easy setup) and removing or changing everything not needed in production.
  - "You can't secure what you can't see": visibility precedes protection.
- **Mechanisms (the five + bonus)**
  1. **Dangerous defaults**: default admin credentials (admin/admin) that are publicly documented; default services left on (e.g. Telnet on a web server you never use; remove, don't just disable); default parameters like self-signed certificates meant only for bring-up.
  2. **Poor separation of user vs admin privilege**: least privilege; *privilege creep* happens because orgs add rights on role change but never remove them. Removing promptly matters more than granting carefully. Regular users shouldn't change system config or install software. Shared super-user passwords destroy accountability (no one can prove who did what). Fix: Privileged Access Management: admins authenticate to the PAM, check out credentials for a time-bounded session, check them back in; every action is attributable and access is just-in-time.
  3. **Insufficient internal network monitoring**: host-based monitoring tells you *which* machines are infected but not how it got in or where it spreads; network-based monitoring shows entry and lateral movement but not per-host impact. You need both.
  4. **Insufficient segmentation**: flat networks are efficient but let one compromise spread everywhere. Insert firewalls/segments by zones of trust: separate sensitive systems, IT vs OT/IoT, guest networks.
  5. **Poor patch management**: all software has bugs, some are security bugs; unpatched software accumulates published, known vulnerabilities, and patch release itself tells attackers where to look. End-of-life software gets no patches at all. Prefer automated patching; otherwise a fixed patch cycle. Cover OS, apps and often-forgotten firmware. Low-sensitivity systems still matter: they're pivot points into sensitive ones.
  - **Bonus, credential hygiene**: IBM X-Force 2023 cloud report: over 35% of cloud incidents used valid compromised credentials. Length beats complexity (at least 15 characters, passphrases). Better: MFA (know/have/are). Best: passwordless FIDO2/passkeys, where a private key stays on the device and is never transmitted, so it can't be phished or sniffed; device + biometric + key gives several factors in one gesture.
- **Decisions & trade-offs**
  - Flat network = simplicity and speed vs blast radius; segment by trust zone.
  - Manual vs automated patching: automation wins on speed; manual needs a strict calendar.
  - Password complexity rules add user confusion without much added strength; push length and MFA instead.
- **Rules of thumb / checklist**
  - Change/remove every default credential, service and cert before go-live.
  - Grant least privilege; review and revoke access on role change; no shared admin accounts; use just-in-time elevation with audit logs.
  - Monitor hosts and network flows.
  - Segment by trust; sensitive data in its own zone.
  - Automate patching including base images and firmware; upgrade off end-of-life versions.
  - MFA everywhere; passkeys where possible.
- **Failure modes & gotchas**
  - Legacy services nobody remembers running.
  - Privilege that only ever grows.
  - Shared root passwords: no attribution after an incident.
  - Low-value boxes used as stepping stones.
  - Firmware never patched.
- **Relevance to Sam (cloud translation of the talk's on-prem examples)**
  - Defaults: no public S3/GCS buckets, no 0.0.0.0/0 on database or SSH ports, managed databases on private subnets only, rotate any default dashboard/admin passwords (e.g. Metabase, n8n, Grafana you self-host).
  - Least privilege: separate IAM roles per service (supplier-sync job can read its secret and write its bucket, nothing else); no long-lived access keys in CI; use GitHub Actions OIDC federation to the cloud instead; organisation-level MFA/passkeys for the cloud console, GitHub, Cloudflare and domain registrar (the registrar and DNS are tier-0 for the Drive Button CDN).
  - PAM equivalent for a small team: break-glass admin role with just-in-time elevation (AWS IAM Identity Center / GCP PAM), audit logs (CloudTrail / Cloud Audit Logs) kept on.
  - Monitoring: VPC flow logs + a threat detection service (GuardDuty / Security Command Center) + app logs.
  - Segmentation: separate accounts/projects for prod vs dev, and for Trameter vs Tereka (Tereka handles personal money data) vs Riselist.
  - Patching: rebuild container images on a schedule (Renovate/Dependabot + base-image refresh) and scan them in CI; prefer managed services so the provider patches the OS.
  - Secrets: supplier API keys (Viator, RateHawk) in a secrets manager, never in repos or Docker images.

## DevOps Toolbox — Do You Actually NEED Kubernetes? (https://www.youtube.com/watch?v=67fsLJd9Xn8)
**Kubernetes is a genuinely powerful "brain" for scheduling, scaling and governing containers, but it carries weeks-to-months of setup and a steep skills and debugging cost; adopt it for real reasons, not CV/FOMO, because migration is close to one-way.**

- **Mental models / first principles**
  - The problem orchestration solves: pre-2013 SaaS ran one big server, then several plus a load balancer, all sized and wired by hand. Sizing is hard: too big wastes money, too small chokes on the first spike. The author's war story: as the sole junior ops engineer at a 10-person ad-tech startup, a huge client landed with 24 hours' notice; he manually added servers, scaled every load balancer and froze every scale-down rule, and survived by luck.
  - Kubernetes = a central control loop that provisions/removes nodes, bin-packs pods (usually one app container each) onto nodes by available capacity, spreads replicas so a dying node doesn't take the app down, and deprovisions idle nodes (a cost lever in the cloud). It integrates with open-source and cloud-managed load balancers.
  - Time to add capacity drops from hours to minutes, but a production-ready platform takes weeks to months, and hiring/upskilling is slow.
- **Mechanisms (demo on minikube)**
  - **metrics-server**: add-on present in nearly every production cluster; feeds CPU/memory to autoscalers.
  - **Deployment** wraps pods and is the scalable unit; **Service** is the stable endpoint/load balancer in front of the replicas.
  - **Requests vs limits**: requests guarantee the scheduler reserves that much for the pod; limits cap it so it doesn't starve neighbours.
  - `kubectl port-forward` tunnels a local port to a service for debugging.
  - **HorizontalPodAutoscaler**: `kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10`. Under a BusyBox load loop it scaled 1→2→4 replicas (measured CPU reached ~177% because utilisation is relative to requests across pods). Scale-up is fast; scale-down deliberately slow: load hit zero after ~2 minutes but it took the ~5-minute stabilisation window to shrink back to 1. VPA exists for vertical sizing.
  - **Helm**: package manager for K8s ("apt/brew for clusters"); charts carry best-practice defaults. Example: installing Valkey (the Linux Foundation fork created after Redis moved to source-available licensing in 2024) gave a primary + replica out of the box.
  - **RBAC**: Role (e.g. pod-reader allowed get/list pods) + RoleBinding to a user; `kubectl auth can-i` checks permissions; the user gets Forbidden on services.
  - **Extensibility**: CustomResourceDefinitions let you add your own object kinds; nothing happens until you write a **controller** (operator) that reconciles them. The CNCF landscape is the vast ecosystem built on this.
  - k3s: lightweight distribution used at the edge (e.g. in thousands of Chick-fil-A restaurants).
  - Tooling: K9s terminal UI for clusters.
- **Decisions & trade-offs**
  - Pros: elastic autoscaling, bin-packing efficiency, self-healing, uniform RBAC, huge ecosystem, runs on-prem/cloud/edge, portable skill.
  - Cons: big migration and operations cost; incidents need experts. His example: a pod crash-loop whose root cause was a node-scaling rule misconfiguration unrelated to the app, pod, deployment or cluster, taking hours to trace.
  - Social trap: engineers want it on their CV, leaders copy peers, "the monster feeds itself". Ask: right reasons? worth the migration? alternatives evaluated? expert consulted? Once in, you rarely come back.
  - (note: the video promises "alternatives" but barely covers them. In late 2026 the realistic alternatives for small teams are managed container platforms: Google Cloud Run, AWS App Runner/ECS Fargate, Azure Container Apps, Fly.io, Render/Railway; plus serverless functions. They give autoscaling, rolling deploys and scale-to-zero without operating a control plane. If you do need K8s, use a managed control plane, preferably an "autopilot" mode (GKE Autopilot, EKS Auto Mode).)
- **Rules of thumb / checklist**
  - Always set requests and limits; without requests the HPA and scheduler can't reason.
  - Run metrics-server before relying on autoscaling.
  - Prefer vetted Helm charts over hand-written manifests for standard infra (but pin versions and review values).
  - Use RBAC with least privilege from day one.
  - Expect scale-down lag; size min replicas for baseline load.
  - Containers are the common foundation regardless of orchestrator: invest in good images first.
- **Failure modes & gotchas**
  - Root causes far from symptoms (node autoscaler rules surfacing as pod failures).
  - Adopting K8s for prestige, then being stuck with its operational load.
  - Freezing scale-down manually during a crisis then forgetting it (cost leak).
  - CRDs without controllers do nothing.
- **Relevance to Sam**
  - Trameter/Tereka/Riselist at current scale: do NOT run Kubernetes. Containerise each service and deploy to a managed container platform (Cloud Run / ECS Fargate / Container Apps) with autoscaling and scale-to-zero; use managed Postgres, managed queues and object storage. That covers the "24-hour notice big client" scenario (e.g. a large publisher adopting the Drive Button) without a cluster.
  - Revisit K8s only when you have many services with steady load where bin-packing saves real money, need GPU scheduling for self-hosted models, multi-cloud/on-prem portability, or custom operators; and then with a managed autopilot control plane, GitOps (Argo CD/Flux), and someone who owns it.
  - Concepts still transfer: requests/limits ≈ container CPU/memory settings; HPA ≈ concurrency-based autoscaling; RBAC ≈ IAM least privilege.

## Daniel Galati (Be A Better Dev) — 6 Pillars of the AWS Well-Architected Framework (https://www.youtube.com/watch?v=5odtVlORq_w)
**The Well-Architected Framework is a checklist of six lenses (operational excellence, performance efficiency, reliability, cost optimisation, sustainability, security); the presenter (an ex-Amazon engineer) adds practical commentary on which advice is dogma and which is essential.**

- **Mental models / first principles**
  - The pillars are lenses to review a design against, not a sequence. Many items overlap (cost ↔ sustainability ↔ performance efficiency all reduce to "don't pay for idle capacity").
  - Manual change is the main source of avoidable error; codifying operations removes "fat finger" risk and makes environments reproducible.
- **Mechanisms, pillar by pillar**
  1. **Operational excellence** (run, monitor, continuously improve)
     - Operations as code: never change infra or config by hand in the console; use IaC (CloudFormation, CDK, Terraform) and managed config (SSM Parameter Store, AppConfig).
     - Frequent, small, reversible changes through a CI/CD pipeline with unit, integration and functional tests; hide features behind flags.
     - Reversibility is hardest for DB schemas and API contracts: add new fields/parameters rather than changing the meaning or format of existing ones.
     - Anticipate failure: before an incident, walk through "if dependency X goes down, what state is the app in and what do I do?" (known unknowns). For unknown unknowns, preparation and calm under pressure.
     - Learn from mistakes: Amazon's COE (Correction of Error) doc: timeline, analysis of what and why, action items for the failing service and its dependencies. Not a punishment; reading other teams' COEs is a great learning source. The failure is repeating a mistake, not making one.
  2. **Performance efficiency**
     - Let teams pick the right tool for their use case; don't block for politics.
     - Serverless: AWS pushes it; he disagrees with "always serverless": use it where it fits, since it handles efficiency for you but is bad at some workloads.
     - "Go global in minutes": with IaC, adding a region/stack is a config change; done by hand it's a project.
  3. **Reliability**
     - Automatic failure recovery: like EC2 auto-recovery replacing a dead machine, your app should resume by itself once a failed dependency comes back. Any manual recovery step is a candidate for automation.
     - Scale horizontally (more smaller instances) rather than vertically (bigger box), which hits a cost/size ceiling.
     - Stop guessing capacity: start small and upgrade; use right-sizing recommenders (Compute Optimizer, Lambda Power Tuning) after observing real behaviour; know whether you're CPU-, memory- or network-bound.
  4. **Cost optimisation**
     - Cloud financial management: someone accountable for the bill, and give engineers billing visibility so they own their service's cost.
     - Measure efficiency: target ~50–80% utilisation (CPU/memory/disk); 10% utilisation means ~90% of spend wasted; alarm above 80% and scale.
     - Attribute spend: tags at minimum; better, separate AWS accounts per app/use case under AWS Organizations, which also isolates security blast radius. Maybe overkill for very small orgs, worth it once growing.
  5. **Sustainability** (newest pillar, added 2021): maximise utilisation (or use serverless), adopt efficient hardware (Graviton ARM: less power, better price-performance, unless you depend on x86), prefer managed services.
  6. **Security**
     - One foundational identity provider/SSO for people *and* service-to-service identity; services should only call others they are authorised to. Bonus: explicit service permissions document dependencies, which helps capacity planning for peaks (a free-for-all mesh can't be capacity-planned).
     - Security at every layer: network up to application and between services.
     - Encrypt in transit and at rest (KMS makes it easy); never store passwords/sensitive data in plaintext.
- **Decisions & trade-offs**
  - Serverless vs provisioned: serverless removes utilisation management but has limits (cold starts, duration caps, cost at sustained high load); choose per workload.
  - Tags vs separate accounts: tags are cheap but leaky; accounts give hard cost and security boundaries at the price of more admin.
  - Horizontal scaling requires stateless app tiers; databases often still scale vertically first.
- **Rules of thumb / checklist**
  - Zero console click-ops in prod; everything via IaC and pipeline.
  - Additive, backward-compatible schema/API changes only; expand-then-contract.
  - Run a "what if X fails" tabletop for each dependency.
  - Write a COE/postmortem with action items for every customer-impacting incident.
  - Keep utilisation 50–80%; alarm at 80%.
  - Separate accounts/projects per app and per environment.
  - Workload identity for service-to-service calls; encrypt everything.
- **Failure modes & gotchas**
  - Recovery that needs a human after the dependency heals.
  - Breaking clients by changing an existing field's format.
  - Engineers blind to cost, so no ownership.
  - Overprovisioned instances at 10% CPU.
- **Relevance to Sam**
  - Use this as the design-review checklist for any Trameter/Tereka/Riselist service before launch (the framework also has a Serverless and a SaaS "lens"; note: AWS has since added further lenses, including generative-AI guidance, worth checking for LLM features).
  - Supplier adapters: on supplier outage, return cached/degraded results and auto-resume when the supplier recovers (circuit breaker), no manual restart.
  - Separate cloud accounts/projects: trameter-prod, trameter-dev, tereka-prod, riselist-prod; per-product cost visibility falls out for free.
  - Public API for the Drive Button / partners: version it and only add fields.
  - IaC (Terraform/OpenTofu or CDK/Pulumi) from day one makes "go global in minutes" real when Trameter needs an EU or US region near users/suppliers.

## Nana Janashia (TechWorld with Nana) — GitHub Actions Tutorial: Basic Concepts and CI/CD Pipeline with Docker (https://www.youtube.com/watch?v=R8_veQiYBjI)
**GitHub Actions is an event-driven automation platform for any repository workflow (CI/CD is just the most common one); workflows are YAML files of jobs on fresh runners composed of reusable versioned actions and shell steps.**

- **Mental models / first principles**
  - Problem: maintainers drown in repetitive tasks (triage issues, label, assign, try to reproduce, review PRs, build, test, write release notes, bump versions). Anything that happens in or to a repo is an **event**; you attach automated responses.
  - Vocabulary: **event** (push, pull_request, issues opened, new contributor, external integrations' events) → triggers a **workflow** (YAML in `.github/workflows/`) → made of **jobs** → each a list of **steps**, each either an **action** (`uses:`) or a shell command (`run:`).
  - Why it beats a standalone CI server like Jenkins for most teams: lives next to the code, no separate server to maintain, and toolchains are provisioned declaratively (e.g. "give me Java 8 and Docker") instead of installing and configuring plugins. Aimed at developers, so a team need not have a dedicated DevOps person to keep the pipeline alive.
- **Mechanisms**
  - Template gallery under the repo's Actions tab: deployment, CI per language/tool combo (Java+Gradle, Java+Maven…), publishing, and repo-automation (greet first-time contributors, label issues). Start from a template and adapt.
  - Workflow anatomy (Java/Gradle example): `name`; `on: push`/`pull_request` to master; `jobs.build.runs-on: ubuntu-latest`; steps: `actions/checkout@vN`, `actions/setup-java@vN` with version, `run: chmod +x gradlew`, `run: ./gradlew build`. All steps in a job share one environment.
  - Actions are just GitHub repos with an `action.yml`, versioned by tag; the official ones live under github.com/actions; the Marketplace holds community ones; inputs via `with:`.
  - Execution: GitHub-hosted runners (Ubuntu, Windows, macOS). **Each job gets a fresh VM**; jobs run **in parallel by default**; use `needs: build` to sequence (e.g. publish only after build succeeds).
  - **Matrix strategy**: `strategy.matrix.os: [ubuntu-latest, windows-latest, macos-latest]` and `runs-on: ${{ matrix.os }}` runs the same job on all three in parallel; also for multiple language versions.
  - Docker CI: either `run: |` multi-line (docker login/build/tag/push; Docker is preinstalled on Ubuntu runners) or a Marketplace build-and-push action with inputs for registry (docker.io), image name, credentials. Credentials go in repo **Settings → Secrets** and are referenced as `${{ secrets.NAME }}`, never in the YAML. The action she used tags images with the branch name by default (overridable).
  - Logs per step show the exact command executed; post-job cleanup is automatic.
- **Decisions & trade-offs**
  - `run:` commands vs marketplace actions: actions save boilerplate but are third-party code running with your secrets.
  - Hosted runners: zero maintenance, clean environment each job; self-hosted runners exist for special hardware/networks or cost at scale.
  - Matrix builds multiply minutes; only matrix what you actually ship to.
- **Rules of thumb / checklist**
  - Run CI on PRs to main and on push to main.
  - Put secrets in GitHub Secrets (or better, environments with required reviewers / OIDC to cloud).
  - Use `needs:` to gate publish/deploy on build+test.
  - Start from templates, then trim.
- **Failure modes & gotchas (plus 2026 notes)**
  - (note: the tutorial is ~2022 and dated in places.) Use `main` not `master`; current major versions of checkout/setup-* actions; Java 8 is long past mainstream.
  - (note: security gotchas the video skips.) Pin third-party actions to a full commit SHA, not a mutable tag: the March 2025 `tj-actions/changed-files` compromise retagged versions to dump CI secrets into logs. Set `permissions:` to least privilege for `GITHUB_TOKEN`. Be careful with `pull_request_target` on public repos. Prefer **OIDC federation** to AWS/GCP/Azure over storing long-lived cloud keys as secrets. For Docker Hub use an access token, not the account password.
  - (note: prefer Docker's official `docker/login-action` + `docker/build-push-action` with Buildx and layer caching (`cache-from: type=gha`), tag images with the git SHA (immutable) rather than only branch names, and scan images (Trivy/Grype) and generate SBOM/provenance in the pipeline.)
  - Docker Hub free tier limits private repos and pull rates; cloud-native registries (GHCR, ECR, Artifact Registry) sit closer to where you deploy.
- **Relevance to Sam**
  - A baseline pipeline for every Trameter/Tereka/Riselist repo on GitHub (Biodun-ml account): on PR, lint + test + build image; on merge to main, build once, tag with SHA, push to GHCR/Artifact Registry/ECR, deploy automatically to the managed container platform (closing the CD gap Charity Majors describes), then a smoke test and auto-rollback on failure.
  - Use `paths:` filters in a monorepo so the Drive Button widget, API and data-pipeline jobs only run when their code changes; deploy widget bundles to the CDN with versioned filenames.
  - Use scheduled workflows (`on: schedule`) for light data jobs (e.g. nightly supplier catalogue refresh, GeoNames diffs) only if they fit runner limits (jobs cap at 6 hours on hosted runners); heavier pipelines belong on cloud batch/jobs.
  - Repo automation (issue labelling, release notes, dependency PRs via Dependabot/Renovate) saves founder time across three products.

