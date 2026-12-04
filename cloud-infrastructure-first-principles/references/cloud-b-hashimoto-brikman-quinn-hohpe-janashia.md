# cloud-b — cross-cutting principles

1. **Code is the source of knowledge and the source of truth.** Executable infra definitions replace "oral tradition" and READMEs that drift out of date. You also get VCS history, blame, PR review and an audit trail for free. (Hashimoto)
2. **Declarative desired state + a reconciling engine** is the only model that stays safe when many people change infra in parallel. Imperative scripts do not compose. (Hashimoto; Brikman on scripts vs CM vs images vs provisioning)
3. **Multi-service, not multi-cloud, is the real reason for a unifying IaC tool.** Use one tool to glue cloud + DNS + CDN + monitoring + paging + GitHub. Avoid deploy-anywhere portability, which forces lowest-common-denominator APIs and ignores physical differences (quotas, TTLs, retry and duplicate semantics, pricing). (Hashimoto; Quinn; Hohpe)
4. **Review the plan, not just the diff.** Put plan output in the PR, apply the *saved* plan (it aborts if reality changed), and treat `-/+` replacements and red `-` lines on stateful resources as stop signs. (Hashimoto; Brikman)
5. **Infra mistakes cost more than app mistakes, so isolate by risk and change rate.** Separate root modules and state for network (changes yearly), data stores, and apps (change daily). Monolithic state is slow, insecure, unreviewable and has a huge blast radius. Don't overdo it either (not 8,000 modules). (Brikman)
6. **Detect drift on a schedule; never auto-apply infra on a timer.** Periodic `plan` plus an alert lets a human decide. Puppet-style convergence is fine for server config, not for DNS or databases. (Brikman)
7. **Treat infra code like software:** small composable modules, layers (generic, then use-case, then root), dependency injection (pass in the VPC), semver tags with release notes, and promotion of the same immutable version from dev to staging to prod. Automated tests run in real accounts across regions. (Brikman)
8. **Be realistic about time to production-grade:** managed service ~weeks; self-run stateless ~2×; self-run stateful ~months; a full architecture ≥6 months. Prefer managed services and avoid running stateful distributed systems yourself unless you must. Small startups should use a PaaS. (Brikman)
9. **Cloud cost is a context problem: there is no API for business insight.** Tools cannot know which spend matters. Bridge finance (allocation, prediction, COGS, R&D tax) and engineering (features, firefighting) with tags and accounts that answer business questions. (Quinn)
10. **The cloudier an architecture is, the cheaper it gets and the harder it is to predict.** Serverless and autoscaling remove idle spend but kill absolute forecasts. Report cost as fixed floor + unit cost × business KPI (per MAU, per booking, per widget impression). There are no useful industry benchmarks. (Quinn)
11. **Some "waste" is insurance.** Keep hot DR when RTO matters: in a regional outage everyone fails over at once and control planes saturate. Don't commit (RIs or Savings Plans) to capacity you are about to retire. Engineer time spent shaving pennies is waste too. (Quinn)
12. **Governance must be a constructive filter, not a gate.** Make the right way the easiest way, or people hoard resources and route around controls. "You pay for what you forget to turn off." (Quinn; Hohpe; Nana)
13. **Self-centring beats guardrails.** Like a conical railway wheel or lane assist, give teams fast feedback (live cost, test results, policy hints) so they correct themselves. Hard guardrails are for emergencies only. A muddy golden path with tall guardrails kills productivity. (Hohpe)
14. **A platform widens the top (speed economics) on a shared base (scale economics).** Test: people built things you did not anticipate. Resist shrinking the top into config-only "Cadillac Cimarron" products. (Hohpe)
15. **Real abstractions introduce domain vocabulary; sane defaults and narrow interfaces are not abstractions.** Build what a cloud provider cannot: offerings in your business language ("PII customer DB" vs "non-PII DB", "ledger database"). Express inherent complexity, remove accidental complexity, and amplify what matters (back-pressure, TTL). (Hohpe)
16. **Abstractions must trace back down and cannot hide physics.** Tag every generated resource with its source construct (like a compiler's line-number table). Latency, cost and quotas leak through (Spolsky), and RPC is not a local call. (Hohpe)
17. **Platform team out of the loop.** Self-service with no human in the deploy path; tickets and portals with a human behind them are the old Ops silo. Split each tool into admin (platform owns) and use (product owns). (Hohpe; Nana)
18. **Platform as a product, built incrementally.** Start from where teams are now, solve the biggest bottleneck first, add requested tools to a catalogue instead of banning them, mandate standardisation only after you have earned trust, and keep iterating with user feedback. (Nana; Brikman on central module teams and self-service catalogues)
19. **Codify the non-infra control planes too** (on-call schedules, dashboards and monitors, GitHub teams and permissions, labels), with "not in code means removed" as the access policy. (Hashimoto)

---

## Mitchell Hashimoto — Infrastructure as Code with Terraform (https://www.youtube.com/watch?v=B4_7rzgr4Cw)
**Treat every API-driven thing you depend on (cloud, DNS, CDN, monitoring, paging, GitHub) as declarative, version-controlled code, then plan, review, and apply.**

- Mental models / first principles
  - The history of ops runs from manual SSH, to personal bash/Python scripts (each operator's "secret sauce"), to virtualisation (many small machines, so automation is required), to cloud (compute, network and storage on demand in milliseconds), to schedulers (Kubernetes, Nomad) that treat a fleet as one pool where apps move all the time. Each step adds capability, and complexity is the price. Today's pain is the cost of power we did not have 10–15 years ago, not proof that something went wrong.
  - Even a "beginner" scalable web stack (CDN, load balancer, horizontally scaled web tier, app tier, database) is many separate cloud objects with relationships between them, much like a database schema. Developers already manage schemas as code, so infrastructure should be managed the same way.
  - Code replaces "oral tradition". Knowing which server does what and who made it should not depend on asking colleagues. A codified repo becomes the *source of knowledge* (readable later, without the author, written when context was freshest) and the *source of truth*: it is executable, so unlike a README it cannot quietly drift out of date.
  - Text gives you decades of dev tooling for free: VCS history, blame, PR review, approvals and audit trail. A click in a console UI leaves almost none of this.
  - Declarative beats imperative at scale. You state the desired end state, and the tool works out create, update or destroy. Hashimoto's view: once many teams change infra in parallel, only a merged desired state plus a reconciling engine stays safe. Step-by-step instructions do not compose.
  - Being "multi-service" matters more than being "multi-cloud". Even single-cloud shops use an outside DNS, CDN, DB-as-a-service, PagerDuty and GitHub. A single tool that can glue those together (for example, feed an instance's dynamic public IP into a DNS record at another vendor) is the real win over CloudFormation.

- Mechanisms
  - Config (HCL, or JSON for machine-generated config; the two can be mixed) = target reality. State file = Terraform's view of current reality. diff = target − state. plan = a human-readable rendering of the diff. apply = makes the diff real. refresh = read-only calls that bring state into line with the world.
  - Plan symbols: `+` create, `-` destroy, `~` update in place (usually no downtime), `-/+` destroy-then-recreate (possible downtime window). The plan also shows *which attribute* forces the replacement.
  - Plans can be saved (binary) and applied later. If reality changed in a way that would alter the plan, apply aborts instead of doing something you did not review. This is the key safety pattern for CI.
  - Values like an instance's public IP show as "known after apply", but references are still checked statically, so a typo'd attribute fails before anything runs.
  - A dependency graph comes from references. Independent resources are created in parallel; dependent ones run in order (instance first, then the DNS record that uses its IP).
  - Providers run as separate plugin processes and talk RPC to core. Core speaks diff/apply/refresh; the provider author only writes CRUD functions for each resource. Anything with an API (even systemd) can become a resource. Private providers are fine. Yelp wrote an internal one that commits a changelog entry to a git repo on every infra change.
  - Modules package a set of resources into a reusable component with inputs and outputs. A whole multi-AZ Consul cluster takes about 5–10 lines to consume.

- Decisions & trade-offs
  - Terraform vs a cloud-native tool (CloudFormation, Deployment Manager): native tools cover only one vendor's resources, which pushes everything else into ad-hoc scripts. Terraform unifies them, at the cost of managing a state file yourself.
  - IaC used only for bootstrap is a trap. Teams that cannot trust the tool to make *ongoing* changes go back to manual console edits. Plan output is what makes ongoing changes trustworthy.

- Rules of thumb
  - Put the plan in the PR and have it reviewed and approved before apply. This replaces the "only two people may press the button" bottleneck (Yelp had exactly two CloudFormation operators before Terraform).
  - Wrap repeated patterns (a new employee, a service, a team) in modules, so onboarding becomes a one-PR change.
  - Treat `-/+` lines in a plan as a red flag for downtime and read the "forces replacement" reason.
  - Codify the "non-infra" control planes too: PagerDuty users, teams and schedules; Datadog dashboards and monitors; GitHub orgs, teams, repo permissions and labels.
  - Strong pattern: anything not in Terraform state gets removed automatically. HashiCorp deleted GitHub collaborators added by hand within hours. Code is the only way in.

- Failure modes & gotchas
  - Dashboards and monitors built by clicking in a UI drift and cannot be reviewed. Metrics producers and dashboard consumers get out of sync.
  - GitHub team sprawl (HashiCorp once had more teams than people could explain) was the first non-infra problem they solved with Terraform.
  - A change to an immutable attribute (such as an AMI) silently means destroy-and-recreate, with knock-on updates (the DNS record changes because the IP changed).
  - (note: the talk is ~2018. Terraform moved to the BUSL licence in Aug 2023. OpenTofu is the MPL-licensed community fork under the Linux Foundation. HashiCorp was acquired by IBM (closed 2025). The core plan/apply model, providers and modules are unchanged. "Terraform Enterprise/Cloud" is now branded HCP Terraform. Provider count is now in the thousands, not ~100.)

- Relevance to Sam
  - Trameter is multi-service by nature: cloud compute, a DNS provider, a CDN for the Drive Button widget, managed Postgres, monitoring/alerting, GitHub, plus secrets for supplier keys (Viator, RateHawk, Coras). Put all of it in one Terraform/OpenTofu repo, so a "clone the stack for staging" request takes one PR, not a week of scripts.
  - Use saved plans in CI (plan on PR, apply the saved plan on merge) so a widget CDN or DNS change cannot surprise production.
  - Codify alerting (on-call, uptime checks on supplier APIs, dashboards) and GitHub access for Trameter, Tereka and Riselist contributors. Use "not in code means removed" for access control.
  - Build small internal modules (e.g. "service = container + DNS + TLS + alarms") so every new microservice or pipeline starts consistent. Watch for `-/+` on databases and load balancers.

## Yevgeniy Brikman (SE Radio ep. 405, host Robert Blumen) — Infrastructure as Code Best Practices (https://www.youtube.com/watch?v=MI7aKSVZmmU)
**Infrastructure code is code: apply modules, layering, dependency injection, versioned releases, code review and tests to it, but isolate it more aggressively, because infra mistakes are far costlier than app bugs.**

- Mental models / first principles
  - There are four IaC tool families, each solving a different layer:
    1. Ad-hoc scripts (bash, Python, Ruby). No structure, no idempotency, and nothing thought out for day-2.
    2. Config management (Chef, Puppet, Ansible, Salt; from ~2008). Idempotent, with conventions, but the tools are complex and often need their own servers (a Chef master).
    3. Images (Docker containers, VM images via Packer). One sealed, versioned artifact that runs the same way on a laptop, in dev and in prod.
    4. Provisioning (Terraform, CloudFormation; Terraform ~2014). Creates the servers, network, load balancers, databases and DNS underneath everything.
    In practice you combine them: Packer image, then a Terraform-provisioned cluster, then Kubernetes/Helm for the containers.
  - Infra is slow to build because it is "yak shaving" (Seth Godin's story): every task pulls in a chain of side tasks, and DevOps tools are young and tightly coupled, so touching one wire drags the rest with it.
  - The cost of failure is the core difference from app code. A bad app deploy is usually harmless and easy to roll back. A bad infra change can wipe the network or delete the company's data. Every practice below follows from that.

- Mechanisms
  - Production-grade build-time estimates (his best case, from scratch):
    - Managed cloud service: about 1–2 weeks.
    - Self-run *stateless* distributed system (e.g. a fleet of Node apps): about 2–4 weeks, roughly double.
    - Self-run *stateful* distributed system (e.g. ELK, which writes to disk): 2–4 months, an order of magnitude more.
    - Whole architecture (VPC, managed services, stateless and stateful systems, wiring, CI/CD, monitoring): at least 6 months. Large companies take 24–36 months.
  - Module layering:
    - Generic modules: a server cluster, a load balancer, firewall rules, IAM.
    - Use-case modules: "how our company runs a microservice" = cluster + LB + DB.
    - Root modules: what you actually `apply` (search service, MySQL, network topology).
  - Example: Gruntwork's Vault modules are split into separate small modules (Vault cluster, LB, security-group rules, IAM permissions). That lets prod run 3 Vault + 3 Consul nodes, while pre-prod co-locates both on one cluster or even one server. A single "super module" would rule that out.
  - Dependency injection: modules take the VPC (and other dependencies) as inputs instead of creating them. The same code can then run in any network, and tests can inject a default or test VPC.
  - Release flow:
    1. PR with review and automated tests.
    2. Merge to main.
    3. Git tag with a semver version, release notes and migration steps.
    4. Consumers pin the version.
    5. Promote the *same immutable tag* dev, then staging, then prod.
    Removing a resource or an input variable counts as a breaking (major) change.

- Decisions & trade-offs
  - Separate root modules and state by change rate and risk. The VPC changes about once a year and the app maybe 20 times a day, so do not put them in one state.
  - Cost of a monolithic Terraform folder:
    - Slow: plans can take 10–20 minutes.
    - Insecure: everyone needs permission for everything.
    - Huge diffs that nobody really reads.
    - Effectively untestable.
    - A typo in an app change can wipe the network.
  - Cost of splitting: more wiring between modules, and new environments are harder to bring up (one module vs 300). Strike a balance and avoid "8,000 modules per environment", just as you would avoid 8,000 microservices.
  - Split infra code for the same *real* reasons as microservices: team autonomy and pace, different tools (Terraform for the K8s cluster, Helm/kubectl for workloads), and blast-radius isolation (an April-fools widget must not share state with payments). Splitting for buzzword reasons is wrong.
  - Org model that works: a central platform team builds tested, compliant (PCI, HIPAA) reusable modules, a "service catalog". Product teams self-serve with them, customise where allowed, and are not bottlenecked. Size the central team to the company:
    - 3-person startup: no microservices; use Heroku-style PaaS, not raw AWS.
    - ~10 people: one person sets up basic modules.
    - 10,000 people: a sizable team.
  - Upgrading shared modules: security patches must go out to everyone ASAP. Minor changes can wait, but teams that fall far behind pay later when an urgent patch lands. With good tests and semver, patch versions can even be pushed automatically. Anything larger is a business decision (tech debt vs features).
  - Do NOT auto-apply Terraform on a timer the way Puppet/Chef converge every 30 minutes. Those tools only change config on an existing box. Terraform changes the boxes, network, DNS and databases, so auto-apply risks a site-down or data loss. Instead run `plan` on a schedule to *detect drift* and alert, and let a human decide whether to codify it or revert it.

- Rules of thumb / checklist
  - Code review standards: are there tests? Are there docs, examples or comments? Leave style to `terraform fmt`, not humans.
  - Review the *plan output*, not just the diff. A red `-` next to a database is a stop sign.
  - Pipeline pattern: a PR posts the plan (e.g. to Slack), someone approves, it applies to dev and is tested, then the same for staging and prod.
  - App rollouts to K8s or ASGs usually need no human gate, because they are uniform and easy to roll back. Infra changes do need one.
  - If plans take minutes or one folder holds ~20k lines, refactor now.

- Failure modes & gotchas
  - Registry and open-source IaC quality is very mixed. Much of it does not work at all, is hard-coded to one use case, or has no docs or tests. Reasons: real integration tests cost cloud money, and authors expect copy-paste-fork, which cuts the update feedback loop. Prefer versioned, tested modules consumed by URL/version over forks.
  - Gruntwork's own long-term maintenance stories:
    - Moving 300k+ lines to Terraform 0.12 took months, because the language broke.
    - Randomised-region tests found that Elasticsearch discovery was hard-coded to us-east-1.
    - Kibana silently rejected one class of TLS certificate without a useful error.
    Lesson: test in multiple regions, and expect long tails of failures nobody could have predicted.
  - (note: the episode is ~2020. Terraform 1.x (since 2021) has a stable language. There is now a built-in `terraform test`, and Terratest is still the Go standard. OpenTofu is the open-source fork after the 2023 licence change. Stacks/Terragrunt help with multi-root wiring. AWS CDK, Pulumi and similar "real language" IaC tools are mainstream alternatives.)

- Relevance to Sam
  - Early stage: lean on managed services (managed Postgres, managed queues, serverless containers such as Cloud Run, ECS Fargate or Fly) to stay in the "weeks" bucket. Run stateful systems yourself (Elasticsearch/OpenSearch for location search, Kafka) only when managed options truly fail, because that costs months. No Kubernetes and no microservice sprawl at Trameter, Tereka or Riselist's current size.
  - Separate state and root modules: network/DNS (rare changes) / data stores (high risk, protect with `prevent_destroy` plus backups) / app services and the Drive Button CDN (frequent changes). Keep Tereka (money data) fully isolated from experimental widgets.
  - Inject dependencies (VPC, DB endpoint, secrets ARN) so the same module runs in staging and prod. Tag module releases and promote the same version through environments.
  - Run a nightly `plan`-only drift check that alerts in Slack/WhatsApp, and never auto-apply.
  - Test infra in a throwaway account or region (Terratest or `terraform test`), especially for supplier-integration networking (egress IP allowlists for Viator, RateHawk and similar).

## Corey Quinn (DevOps Enterprise Summit, IT Revolution) — POST No AWS Bills: Cloud Cost Optimization Without APIs (https://www.youtube.com/watch?v=IWyRBvKAIM0)
**Cloud cost is a business-context and communication problem, not a tooling problem. The "cloudier" (more elastic) an architecture gets, the cheaper it runs but the harder it is to predict in absolute dollars, so express cost as unit cost per business KPI.**

- Mental models / first principles
  - "There is no API for business insight." Cost tools can spot idle instances and recommend Reserved Instances, but they cannot know *which* spend is valuable. An optimisation that is right for one company can be disastrous for another. Context lives in people.
  - The AWS bill answers the wrong questions. It shows spend by service (storage, data transfer), not by business question: dev vs prod, cost per feature or sub-service, cost of goods sold (COGS).
  - Finance cares about *allocation* and *prediction*. Engineering cares about shipping features and fixing broken things. After a game of corporate telephone, "help us allocate and forecast" reaches engineers as "spend less". The two groups need a shared language, much like the dev/ops gap a decade ago.
  - Quinn's thesis: there is a "cloudiness" spectrum, running from data centre to VMs, then autoscaling, then containers/Kubernetes, then serverless. Moving right brings costs closer to usage, with no idle capacity at the serverless end, so it gets *more cost-efficient*. It also gets *less predictable* in absolute terms. A data centre's 3-year cost is known almost to the penny. A serverless bill depends on traffic.
  - Cloudiness lines up with performance. The DORA State of DevOps report (Forsgren) found teams that meet NIST's essential cloud characteristics (on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service) are measurably higher-performing.
  - Lift-and-shift (data-centre VMs moved straight onto cloud VMs) mostly burns money. It only fixes "we are bad at running data centres", and nobody states that as the goal. Treat it as a transitional step, not the end state.

- Mechanisms
  - Serverless lets you trace "the flow of capital" through an app (Simon Wardley's idea). Quinn's newsletter pipeline is many managed pieces, each billed per use, so at scale you can see exactly which step costs what and target it.
  - Unit-economics model to give finance: cost ≈ fixed baseline (always-on things: CI server, shared infra) + variable cost × business driver (e.g. per 1,000 monthly active users). BI can forecast from that even though absolute dollars cannot be promised.
  - Tax angle (US): R&D tax credits can cover pre-production environments. If you cannot separate pre-prod from prod spend with evidence, you either lose the credit or face auditors with guesses.

- Decisions & trade-offs
  - Reserved capacity: the usual tool advice is to buy RIs, but buying commitments on things you are about to turn off "sets money on fire". Commit only on stable baseline usage.
  - DR sites: tools flag idle DR as waste. Quinn says keep a *hot* DR site if recovery must be fast. In a regional outage everyone fails over at once and the control plane saturates, so spinning up capacity can take hours. Capacity you need in a disaster must exist before the disaster. Treat it as insurance.
  - Multi-cloud "single pane of glass" and deploy-anywhere workloads push you onto lowest-common-denominator APIs and make you solve global problems locally. Different workloads or business lines on different clouds is fine. Portability for its own sake is not.
  - Engineer time is also cost. An engineer spending weeks shaving a few hundred dollars off dev spend is waste. Another engineer who saved $10M was still marked down because it was not their assigned work. Agree with the business on what is worth optimising.
  - Cost-percentage SaaS tools are a weak business: a fee of a percentage of the bill on ~$35B of AWS revenue (at the time) gives a TAM of only about $1B, and the cloud providers keep improving their own billing tooling.

- Rules of thumb
  - Governance (cost included) must be a *constructive filter, not an impenetrable gate*. Make the right way the easy way. If provisioning takes four weeks, people hoard instances and never turn them off. Fast self-service plus automatic cleanup beats approval queues.
  - "You are billed for what you forget to turn off." Expect forgotten resources. Use TTLs, tags, and scheduled shutdown of non-prod.
  - Tag and structure accounts so spend can be sliced by environment, product and feature, matching the questions finance actually asks.
  - Report cost as $ per business KPI plus a fixed floor, not as a single absolute forecast.
  - There is no meaningful industry benchmark for cost per MAU. Quinn jokes "32 cents" because real values range from under a penny to millions. Benchmark against your own history.

- Failure modes & gotchas
  - Cost tools push RIs and idle-resource deletion with no context (deleting DR, committing to soon-to-die instances).
  - Finance and engineering talk past each other, and fights start because engineers hear "spend less".
  - Guessed environment splits do not survive an audit.
  - Slow provisioning breeds zombie resources.
  - (note: the talk is ~2019. As of late 2026, AWS (Cost Explorer, Cost Categories, Split Cost Allocation for EKS/ECS, CUR 2.0 / Data Exports, Cost Optimization Hub), GCP and Azure have far better native allocation tools. The FinOps Foundation's FOCUS spec standardises multi-cloud billing data. "FinOps" is now the accepted term despite his objection. Savings Plans have largely replaced RIs for compute. The core message, "context beats tooling; use unit economics", still holds.)

- Relevance to Sam
  - Define unit costs early: Trameter = cost per search, per booking, and per 1,000 Drive Button widget impressions (CDN egress + inference); Tereka = cost per MAU; Riselist = cost per campaign. Each = fixed floor + variable × driver. Use these for investor and grant conversations and for pricing.
  - Tag everything (env, product, component) through IaC from day one, so dev vs prod and Trameter vs Tereka vs Riselist can be split. Use separate cloud accounts or projects per product and environment for clean allocation.
  - Favour serverless and managed, scale-to-zero options (Cloud Run, Lambda, managed Postgres with autoscaling) for spiky workloads like widget traffic and supplier sync jobs. Accept less absolute predictability, and set budget alerts and anomaly detection.
  - Watch the hidden costs that matter for Trameter: data egress (widget assets: put a CDN in front), NAT gateway charges on supplier API calls, and LLM token spend. Track LLM cost per article processed.
  - Don't let cost-cutting tools delete warm standbys for booking-critical paths.

## Gregor Hohpe (DDD Europe 2025) — Platform Engineering is Domain Driven Design (https://www.youtube.com/watch?v=5Ai8UGx7QvQ)
**A real platform widens what people can build on top: speed economics above, scale economics below. Its value comes from abstractions in your own domain language (business + technical), which a cloud provider can never offer, not from hiding settings or adding guardrails.**

- Mental models / first principles
  - "Shift left" has become "pile left". Developers are now expected to be product owner, business analyst, DDD expert, distributed-systems designer, security specialist and operator. Platforms are the industry's answer to that cognitive load, but the word has become buzzword bingo.
  - Economies of scale vs economies of speed. Both produce a "common base layer", but they lead to *opposite* decisions:
    - Scale: reuse lowers cost, so put everything on one base, and anything missing waits for the base to add it.
    - Speed: a lowest-common-denominator base slows everyone down. Prefer smaller, opinionated, nimble pieces, because when 10,000 people depend on an abstraction every change is risky.
  - The pyramid vs the double pyramid. The classic strategy picture is a big base where each product is just a small "cherry" on top. That only works if you can *anticipate everyone's needs*, which you cannot, and you should not want to, because innovation is what you did not anticipate. A platform should be an inverted pyramid sitting on a regular one: scale economics underneath, and a *wide* top with more diversity, not less.
  - Car-industry evidence: BMW went from 3 models (3/5/7 series) to about 30 only because of platform strategy. Shared, expensive engineering (transmissions, emissions control, ABS, EV charging) pays for diversity on top. Cloud works the same way: hyperscalers absorb billion-dollar data centres and global transactional databases, and you rent a server at about $1/hour, living in speed economics.
  - Test for whether something is a platform: has someone built something you did not anticipate? In Singapore's government developer platform (CI/CD), the "best customer", deploying dozens of times a day, was actually using artifact pushes to replicate *data*, not code. Unexpected use = a real platform.
  - The Cadillac Cimarron effect (1980s): GM put every option into a Chevy Cavalier and badged it a Cadillac, and it failed. The temptation is always to shrink the top layer ("can't they just configure it? no-code?"), which slides back into the scale-only pyramid with no differentiation. Resist it.
  - Use dynamic models, not structural ones. Drawn structurally, a platform looks like the old build-vs-run split. Draw the inner and outer loop (build, deploy, observe technical and business feedback) instead. The platform team must *not* be in that loop: it is the axle or grease that makes the loop spin faster. Hohpe's AWS example: when someone deploys a Lambda, nobody at AWS does anything. A ticket, a manual approval or a "self-service portal" with a human behind it is the old model.

- Mechanisms
  - Guardrails vs self-centring. A railway wheel stays on track because its *conical* shape steers it back to centre at 300+ km/h with low friction; the flange is only for emergencies. In car terms, you want *lane assist*, with the guardrail only to stop you going over the cliff. Platforms that spend the budget on tall guardrails and leave a muddy "golden path" kill productivity.
  - Cost is a self-centring example: give teams real-time cost transparency for what they deploy, so they decide when to optimise (ship first the day before launch, optimise later). Hard limits are only for DoS or truly silly mistakes.
  - Naming and abstraction:
    - Name the *emergent property of the whole* ("automobile", "scatter-gather"), not the parts ("piston-crankshaft-gear assembly", "broadcast-aggregate").
    - Watch for leaky names: "gas pedal" on an EV should be "accelerator".
    - "Lambda-SQS-Lambda" as a "solution pattern" is a composition, not an abstraction.
    - An abstraction needs *new vocabulary*. Operating systems gave us files, streams and symlinks instead of disk sectors and packets.
  - Sane defaults are not an abstraction. Cloud settings are not independent of each other: they jointly affect cost and latency. Removing 100 pieces from a 1,000-piece puzzle makes it *harder*, and hiding settings creates an illusion of simplicity until it breaks.
  - RPC as an over-reaching abstraction: a remote call has no shared call stack, has latency and partial failure, and can leave inconsistent state (the eight fallacies of distributed computing). At Google, someone called a method in a loop 1,000 times without knowing it was remote. That kind of thing is why distributed tracing exists.
  - A narrow interface does not mean low cognitive load. Hohpe's examples:
    - A single string parameter that means "a literal, or a filename if it has a magic suffix".
    - Mainframe-era fields overloaded by a leading character.
    - Serverless config as "two integers, one string, and 30 pages of docs" (an innocent integer turns out to be a queue's TTL).
    Hidden runtime behaviour without types is high load. He worked at AWS on making types reflect runtime behaviour.
  - Abstractions should *amplify* what matters by leaving out the rest. For async event-driven systems, amplify back-pressure, TTL and flow control.
  - Trace back from low level to high level, the way compilers keep line-number tables and stack traces. If one "ledger database" is really 3–5 cloud resources plus logging, every resource must be tagged with the platform construct that produced it, so cost, slowness or failure can be traced back.
  - Physical properties do not abstract away (Spolsky's law of leaky abstractions). A "cloud-neutral queue" over SQS, Pub/Sub or Eventarc still differs in availability, pricing, quotas, latency, TTL, and duplicate and retry semantics.

- Decisions & trade-offs
  - Strive for *composability and cohesion*, not capability. Platforms naturally grow by "if only it did X". Capability comes on its own; you must steer against it. Note that AWS quietly stopped boasting "more services than anyone".
  - Narrower is not automatically better. A lean, precise top abstraction comes from deep domain understanding over time. Rushing to narrow just hides more.
  - The aim is intuitive, not simple. Remove accidental complexity and express the inherent complexity (Evans: "tackle" complexity).
  - Calibrate with feedback, not upfront planning ("we blamed reality for not matching the plan").

- Rules of thumb
  - Build what a cloud provider *cannot*: services in your organisation's language that join business and technical domains. Example: two managed DB offerings, "for customer/PII data" (encrypted, governed, audited, pricier) and "no customer data" (cheap). Another: an insurer's "ledger database" (an append-only change history, not "two databases with a pipe").
  - Do not ship "DynamoDB with five settings fixed". That is a less capable DynamoDB.
  - If the platform team is in the deploy loop, treat it as a warning sign.
  - Tag every generated resource back to its platform construct.
  - GenAI does not remove the need for good abstractions and naming. It writes code against them.

- Failure modes & gotchas
  - Infra/ops teams build the scale pyramid while developers expected the speed double-pyramid.
  - Tall guardrails with no paved road.
  - Ticket-driven "self-service".
  - Settings hidden behind sane defaults that then surprise people.
  - Portability layers that ignore physical semantics.
  - Platform resources nobody can trace when the bill or an incident arrives.

- Relevance to Sam
  - Sam's "platform" is small, but the domain-language idea fits well. Define Trameter-specific building blocks: a "supplier connector" (rate limits, retries, idempotent booking calls, credential rotation, sandbox vs live), a "location dataset store" (GeoNames/OSM provenance, versioned Parquet), a "widget asset" (CDN + cache-busting + edge config), and a "money-data store" for Tereka (PII/financial-grade: encryption, audit, backups) vs a "public-content store".
  - Don't wrap a queue or DB in a fake "cloud-neutral" layer. Pick a cloud and use its semantics directly (SQS visibility timeouts and duplicates differ from Pub/Sub).
  - Self-centring cost: show per-service spend to whoever ships (a weekly cost digest per tag) rather than hard blocks. Keep hard budgets and limits only for runaway loops (an LLM or scraper gone wild).
  - Tag every IaC resource with product, component and the module that created it, for traceability.
  - Keep the deploy path human-free: merge triggers build, deploy and observe. No "ask Sam to deploy" step.

## Nana Janashia (TechWorld with Nana) — What is Platform Engineering and how it fits into DevOps and Cloud world (https://www.youtube.com/watch?v=ghzsBm8vOms)
**Platform engineering splits each tool into an *admin* side, which a central team standardises and operates, and a *user* side, which product teams self-serve through an internal developer platform (IDP) built from IaC templates. It works only if it is treated as a product, grown in small steps, and never turned back into a ticket-driven ops silo.**

- Mental models / first principles
  - Evolution:
    1. Separate Dev and Ops: throw the package over the wall. Slow, with each side waiting on the other for servers, pipelines and fixes.
    2. DevOps: one team owns the app *and* its runtime and infra. Fast and flexible, but cognitive load explodes: CI/CD, Terraform, K8s clusters, Helm charts, logging and monitoring, security scans, registries, tool upgrades, on top of the actual business logic.
    3. Scaled out: 10 product teams build 10 different platforms (self-managed K8s here, EKS there, Docker Hub vs ECR). The result is waste, duplicated expert hires, slow starts for new teams, misconfigurations and missing monitoring from half-expert teams, and a central security/compliance team that cannot understand 10 stacks.
  - "You build it, you run it" was coined when runtimes were simpler. Asking an expert frontend engineer to harden a Kubernetes cluster is a poor use of their skills.
  - Every tool has two separable skill sets. The admin side covers provisioning, networking plugins, access, backups, upgrades and plugins. The user side means using it for the job (writing pipelines, deploying manifests). Kubernetes even certifies them separately: CKA for administration, CKAD for application development.
  - The platform team owns the admin side and the non-functional requirements every app shares: VCS, CI/CD, runtime, cloud infra, logging and monitoring, security and compliance scanning. Product teams own correct *use*. This is shared responsibility, not a handover.

- Mechanisms
  - The IDP is preconfigured, secured, backed-up services behind a UI or API, so teams self-provision (e.g. a compliant EKS cluster in minutes) without asking anyone. It is effectively an internal PaaS.
  - Guardrails are delivered as IaC or config-as-code templates (Terraform, Ansible, Pulumi modules) with best practices built in and parameters for each project's needs. Example: a Python pipeline template with Python-specific tests and security scans already wired in. Industry or country-specific compliance scans are on by default in every pipeline.
  - Tool flexibility: if a team wants CircleCI instead of the standard GitLab CI, the platform team helps set it up properly and then adds it to the catalogue for everyone. A tool only one team needs can stay owned and operated by that team. Avoid "this is the only allowed EKS config".

- Decisions & trade-offs
  - The risk is sliding back to the old ops silo: a central team picks one tool, locks its configuration and makes devs file requests. The line between a platform and the old model is self-service plus flexibility.
  - Do not big-bang it. A grand master-plan IDP with every modern feature fails, because teams on outdated stacks face a huge migration with no short-term benefit. Start from where teams are now and move them in steps.
  - Treat the IDP as a product with versions, a roadmap, upgrades, bug fixes, UX work and user feedback (product teams, plus compliance people who need cross-org visibility). It needs DevOps processes itself: GitOps, IaC pipelines for the platform.
  - v1.0 = low-hanging fruit: tools most teams already use (Jenkins/GitLab CI, Kubernetes, Vault), and above all the thing that blocks teams most (e.g. running clusters). Ask teams what hurts. Mandating a switch to standard tools before you have proven value adds work, so save it for v2.
  - Roles: product teams still need DevOps skill (manifests, consuming Terraform modules, extending pipeline templates), just less of it. Platform teams need DevOps or cloud engineers too. Cloud engineers are deep in one provider (migration, hybrid, storage and backup, cost). Platform engineers are broader, building a layer on top of cloud plus non-cloud tools. In small companies the platform engineer often *is* the DevOps role.

- Rules of thumb
  - Separate "operate the tool" from "use the tool" when assigning ownership.
  - Every platform offering should be self-service, codified as a template, parameterised, and secure by default.
  - Measure success by bottlenecks removed for product teams, not by tools standardised.
  - Add new tools to a catalogue instead of banning them.

- Failure modes & gotchas
  - Platform team as gatekeeper (the old ops silo again).
  - A big-bang IDP nobody migrates to.
  - Forced standardisation before trust exists.
  - Taking DevOps engineers out of product teams leaves a vacuum (nobody writes the manifests or pipelines).
  - A platform never iterated after launch.
  - (note: the video is ~2023 and includes a Pulumi sponsor segment and course plugs, which are skipped here. In 2026 common IDP building blocks include Backstage (portal and catalogue), Crossplane or Terraform/OpenTofu modules behind it, Port, Humanitec and Kratix, plus golden-path templates. The CNCF Platforms white paper and the "platform as a product" framing (Team Topologies) are now mainstream. Nana's content is introductory: good on roles and org design, light on mechanics.)

- Relevance to Sam
  - At Sam's scale there is no platform *team*; Claude and Sam are it. The useful version is a tiny "paved road" shared by Trameter, Tereka and Riselist: one GitHub Actions workflow template per language (Python data/ML jobs, TS/Next.js frontends) with tests, linting, dependency and secret scanning, container build and deploy; one Terraform/OpenTofu module per service type; one logging, monitoring and alerting setup; one secrets store.
  - Admin vs user split: keep cluster and DB administration on managed services (the cloud provider is your "platform team"). Don't run Kubernetes yourself. Serverless containers plus managed Postgres cover APIs, the Drive Button backend and pipelines. Reconsider K8s only with many services, multiple teams and real bin-packing or cost needs.
  - Start with the biggest current bottleneck (likely deploy friction and secrets for supplier keys), then grow the template catalogue as new projects (Eko Atunse site, Riselist tooling) reuse it.

