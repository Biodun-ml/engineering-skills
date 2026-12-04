---
name: cloud-infrastructure-first-principles
description: Cloud infrastructure playbook from 17 videos (Liz Rice, Hightower, Hashimoto, Brikman, Corey Quinn, Hohpe, Charity Majors, Vogels, Nana). Use when choosing hosting, containerising, deploying, writing Terraform/CI, weighing Kubernetes, cutting cloud cost or hardening cloud config.
---

# Cloud infrastructure from first principles

Working judgment from 17 videos for choosing, building and running the infrastructure a
product ships on: containers, managed platforms vs Kubernetes, IaC, CI/CD, cost, security and
platform engineering. Use it whenever a product has to run somewhere, even if nobody says
"infrastructure": "where do we host this?", a Dockerfile, a workflow, a broken deploy, a
surprise bill, secrets in a repo, a new region, a pre-launch review.

**How to use it**
1. Follow the working procedure (section 1) for any new service or hosting decision; use the
   decision tree (section 3) for "where should this run".
2. Run the relevant checklists (section 4) against the design, Dockerfile, pipeline or IaC.
3. For depth use `references/` (`INDEX.md` lists every video by line; or `grep -n -i "keyword"
   references/*.md`). Each section ends with a "Relevance to Sam" note on Trameter (travel
   discovery/booking, Viator and RateHawk integrations, the Drive Button blog widget), Tereka (a
   mobile-first money planner for Nigerians) and Riselist (a TikTok creator-marketing agency).
   "(note: …)" lines and Sam notes are helper additions, not the speaker's words. If
   `references/` is missing, clone the private repo `Biodun-ml/engineering-skills` (folder
   `cloud-infrastructure-first-principles/references/`).
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Optimise for a world-class product at its stage, not for anyone's laptop or budget; cost
   is a design requirement (2.5), not a reason to cut corners.
6. Product names, licences and prices in the talks date quickly; check current offerings and
   read the reviewer section before recommending a service or version.

---

## 1. Working procedure: putting a workload into production

1. **Name the workload's shape and tier** (API, spiky widget backend, batch job, stateful
   store). Vogels' Amazon tiers: tier 1 (search, browse, cart, checkout) across ≥3 AZs; tier 2
   (recommendations) maybe 2 AZs; tier 3 (bestseller lists) can be down 5 minutes, with kill
   switches the business controls. Re-tier on evidence: reviews moved up to tier 1 once Amazon
   saw customers stop buying without them. *(Vogels)* Sam mapping (notes): booking, payments,
   money data = tier 1; Trameter search = tier 2; widgets, trending lists = tier 3.
2. **Write down the revenue dimension and the dominant cost driver** before choosing
   anything, and make sure the cost scales on the same axis as revenue. *(Vogels)*
3. **Containerise it.** One image = code + runtime + dependencies; config and secrets injected
   at run time so the same image promotes dev → staging → prod. *(Hightower; Nana — Docker)*
4. **Pick the simplest runtime that fits the stage** (decision tree, section 3). Default to a
   managed container platform plus managed database; Kubernetes only on the triggers listed.
   *(Hightower — Why is K8s everywhere; DevOps Toolbox; Brikman)*
5. **Codify everything in IaC** (Terraform or OpenTofu): cloud, DNS, CDN, monitoring, alerting,
   GitHub access. Separate state by risk and change rate. Tag every resource with product,
   env, component and the module that made it. *(Hashimoto; Brikman; Hohpe; Quinn)*
6. **Build the pipeline before the second feature:** PR → lint, test, build, scan; merge →
   image tagged with git SHA → automatic deploy → smoke test → auto-rollback. Target merge to
   prod in ≤15 minutes with no human gate for app changes. *(Majors — CD; Nana — GitHub Actions)*
7. **Harden the config before go-live** (section 4 security checklist). *(Crume; Galati)*
8. **Ship progressively and go look.** Flags separate deploy from release; canary 1% → 10% →
   100%; after every deploy ask the three questions (section 2.4). *(Majors)*
9. **Meter it:** unit cost visible to whoever ships, budget and anomaly alerts. *(Vogels;
   Quinn; Hohpe)*
10. **Rehearse failure:** "if X dies" tabletops, automatic recovery, blameless postmortems
    with action items. *(Galati; Majors)* Plus a timed restore test (reviewer addition).

---

## 2. Principles that recur across the teachers

### 2.1 Containers and runtimes
- **A container is a process, not a machine:** namespaces restrict what it sees, a changed
  root gives it its own filesystem, cgroups cap what it uses. Read an OOM kill as "the cgroup
  limit fired", not "the server ran out". *(Liz Rice — Containers From Scratch; note: today's
  hosts use cgroup v2, files like `memory.max`)*
- **Containers share the host kernel:** fine for trusted code; untrusted code goes in microVMs
  (Firecracker, gVisor, Kata). Avoid privileged Docker-in-Docker. *(Rice; Nana — Docker)*
- **Always set memory, CPU and PID limits.** Docker and Kubernetes set none by default; a
  20-process `pids.max` stopped a fork bomb in Rice's demo. Limits turn capacity into
  arithmetic (10 replicas × 1 GB = 10 GB) and stop one noisy app killing a node. Some runtimes
  read host RAM instead of the cgroup limit, so set heap limits explicitly. *(Rice; Hightower —
  K8s for SysAdmins; DevOps Toolbox)*
- **The image is the contract** (Hightower's "FedEx box"). Package once and any platform can
  run it: PaaS, serverless containers, VM, Kubernetes. That optionality is why you containerise
  from day one. *(Hightower ×2)*
- **Images: small, pinned, reproducible.** Multi-stage builds, slim/distroless base (a static Go
  binary can ship `FROM scratch`), install dependencies before copying source for cache hits,
  non-root `USER`, exec-form `CMD` so SIGTERM reaches the app, pin tags (digests in prod), never
  `latest`, build multi-arch when dev is arm64 and servers amd64, scan for CVEs in CI.
  *(Hightower: real deps only, `FROM scratch`; Nana: pinned tags, private registry; Rice: CVE
  scans. Layer order, non-root, exec-form CMD, digests and multi-arch are helper notes.)*
- **Stateless, ephemeral, addressed by name;** state in managed stores. Stateful containers
  work only with storage decoupled from the node; still prefer a managed DB. *(Nana; Hightower;
  Rice)*
- **One-off operations run as jobs** with the release image and an audit trail. *(Hightower)*
- **The "no SSH" bar:** if nobody could log into a server, deploys, migrations, logs, certs and
  config would all need an API or CI path. Design for that whatever the platform. *(Hightower)*
- **Declare desired state, reconcile continuously** (watches plus periodic resync to catch
  missed events). *(Hightower; Nana)*
- **Cross-cutting concerns (TLS, certs, proxies) live in the platform or edge, not app code.**
  *(Hightower: a cert controller plus nginx sidecar added HTTPS without touching the app)*

### 2.2 Kubernetes: when it earns its cost
- **Kubernetes solves the thousand-server problem**, not the two-server one: which machine runs
  what, and what happens when one disappears. *(Hightower — Why is K8s everywhere)*
- **Bin-packing is where it pays:** hand-placed fleets often sit under ~5% utilisation;
  schedulers raise it by packing differently shaped workloads (services plus batch) together.
  *(Hightower — K8s for SysAdmins)*
- **It is close to a one-way door** with weeks-to-months of setup and expert-only debugging (a
  pod crash-loop traced, after hours, to a node-scaling rule). Ask: right reasons, worth the
  migration, alternatives evaluated, expert consulted? Not for the CV. *(DevOps Toolbox)*
- **If you adopt it:** managed control plane, preferably autopilot mode (note: GKE Autopilot,
  EKS Auto Mode), GitOps (Argo CD/Flux), RBAC least privilege from day one, metrics-server
  before autoscaling, requests and limits on everything, vetted Helm charts with pinned
  versions, and a named owner. Kubernetes DR covers cluster state (etcd), not your data: back up
  databases and volumes separately; HA control plane = odd etcd quorum of 3 (note: Nana says
  "at least two"). HPA scales down slowly (~5-min window), so size min replicas for baseline.
  *(DevOps Toolbox; Nana; Hightower)*

### 2.3 Infrastructure as code
- **Code is the source of truth,** replacing oral tradition; declarative state plus a
  reconciling engine is the only model safe for parallel changes. *(Hashimoto; Brikman)*
- **Multi-service, not multi-cloud,** is why you want one IaC tool: glue cloud + DNS + CDN +
  monitoring + paging + GitHub. Don't build deploy-anywhere portability layers; they force
  lowest-common-denominator APIs and hide real differences in quotas, TTLs, retry and duplicate
  semantics. Pick a cloud and use its semantics directly. *(Hashimoto; Quinn; Hohpe)*
- **Review the plan, not just the diff.** Post plan output in the PR, apply the *saved* plan
  (it aborts if reality changed), and treat `-/+` (destroy-then-recreate) and red `-` next to a
  database as stop signs; read the "forces replacement" attribute. *(Hashimoto; Brikman)*
- **Isolate state by risk and change rate:** network/DNS (changes yearly), data stores (high
  risk, `prevent_destroy` plus backups), apps (change daily). A monolithic folder means 10–20
  minute plans, everyone needs every permission, unreadable diffs, and an app typo can wipe the
  network. Don't overcorrect into thousands of modules. Refactor when plans take minutes or a
  folder holds ~20k lines. *(Brikman)*
- **Treat modules like software:** generic → use-case ("how we run a service") → root; inject
  dependencies (pass the VPC in); semver tags with release notes; removing a resource or input
  is a major change; promote the *same immutable tag* dev → staging → prod; test in real
  throwaway accounts and more than one region. *(Brikman; note: `terraform test` and Terratest
  are current tools)*
- **Detect drift on a schedule; never auto-apply on a timer.** Nightly `plan` plus an alert, a
  human decides. Puppet-style convergence suits server config, not DNS or databases. *(Brikman)*
- **Codify non-infra control planes** (on-call, monitors, GitHub teams) with "not in code means
  removed" as the access policy. *(Hashimoto)*
- **Choose dependencies for governance:** Terraform moved to BSL in 2023; OpenTofu is the
  foundation-governed fork (note: HashiCorp is now part of IBM). Check bus factor. *(Hightower)*

### 2.4 CI/CD and testing in production
- **Deploy lead time is the master metric:** merge to prod in ≤15 minutes, automatic and
  predictable. Slow deploys cause bigger diffs, batching, lost ownership and more outages.
  Majors' experience-based rule: if N engineers suffice with ≤15-minute deploys, hours need
  ~2N, days ~4N, weeks ~8N. A 15-minute team ships ~2,000–3,000 times a year; a monthly team
  ~12. *(Majors — CD back in CI/CD)*
- **One engineer, one change, one deploy, then go look:** did it do what I meant, is it
  working, does anything else look weird? The third question can't be automated. Every engineer
  should deploy, roll back and debug their own code. *(Majors)*
- **Engineering time is zero-sum: guardrails beat staging.** Staging has no real data, users or
  concurrency ("a glorified laptop") and rarely gets monitored. Keep it light; spend on flags,
  canaries, fast rollback and observability. Test known unknowns before prod; test behaviour,
  real load and the unique deploy combination in prod. *(Majors — Large Systems)*
- **Progressive delivery:** even a crude canary (10% of hosts, wait 5 minutes, then the rest)
  beats all-at-once. Shadow traffic for rewrites: fork requests to old and new, return the
  trusted answer, diff the outputs. Some teams keep ~20% constant synthetic load to prove
  headroom. Be most paranoid near storage, where mistakes are permanent. *(Majors)*
- **Small, reversible, additive changes:** expand-then-contract schemas, add API fields rather
  than changing existing ones, keep forward and backward compatibility so services deploy
  independently. *(Majors; Galati)*
- **Pipeline shape:** CI builds and tests → image tagged by git SHA in a private registry →
  deploy pulls that exact image → health-checked rolling update. Worth it even solo: it onboards
  the second engineer for free. *(Nana — Docker; Hightower)* Majors prefers pull-based deploys
  (nodes or a GitOps controller pull, verify, retry); push deploys must never be manual.
- **Measure DORA:** deploy frequency, lead time, change failure rate, time to restore. Tag
  telemetry with build ID so a regression is pinned to a deploy in minutes. *(Majors; note:
  later DORA reports add reliability and rework rate)*
- **Buy mature flags and observability;** talent is scarcer than money. *(Majors)*

### 2.5 Cost as architecture
- **Cost is a non-functional requirement** alongside security; "every engineering decision is a
  buying decision", and in pay-per-use clouds cost is a fair proxy for carbon. *(Vogels)*
- **Align cost with revenue.** Never sell flat or unlimited plans over metered upstream costs:
  the MiFi startup sold "unlimited" over per-GB wholesale and died. *(Vogels)*
- **There is no API for business insight.** Tools can't know which spend matters; tag and split
  accounts so spend answers finance's questions (env, product, feature, COGS). *(Quinn)*
- **Price on observed cost drivers:** S3 added per-request pricing once requests proved a third
  driver beside storage and transfer. *(Vogels)*
- **Governance is a filter, not a gate:** slow provisioning breeds hoarding; fast self-service
  plus TTLs and auto-cleanup beats approval queues. *(Quinn)*
- **The cloudier, the cheaper and the less predictable.** Serverless removes idle spend but
  kills absolute forecasts, so report cost as fixed floor + unit cost × business KPI. There is
  no useful industry benchmark per MAU; compare against your own history. *(Quinn)*
- **Make the meter visible** (hallway meters cut energy use ~1/3). Cost per request per
  service, then per feature, should fall over time. Prefer self-centring feedback to hard gates;
  keep hard limits for runaway loops. *(Vogels; Hohpe)*
- **Some "waste" is insurance.** Keep hot DR when recovery must be fast, because in a regional
  outage everyone fails over at once and control planes saturate. Don't commit (reservations,
  savings plans) to capacity you're about to retire. Engineer weeks spent shaving pennies are
  waste too. *(Quinn)*
- **Stable systems are cheap systems.** Nubank cut cost by fixing GC pauses (ZGC) and cache
  locality (local NVMe: ~$3,500 saved per $1 in one flow) rather than adding hardware.
  *(Vogels / Cat Swetel)*
- **Lift-and-shift keeps inefficiency** (PBS cut streaming cost ~80% only by re-architecting).
  Wasteful infra to learn is fine if logged as debt with a repayment plan (Lambda before
  Firecracker). *(Vogels; Quinn)*
- **Utilisation 50–80%; alarm at 80%;** 10% utilisation means ~90% of spend wasted. Right-size
  from observed behaviour, prefer ARM/Graviton and managed services, shut non-prod at night,
  profile regularly (an "exceptional" path ran ~99% of the time). *(Galati; Vogels)*

### 2.6 Security configuration
- **Misconfiguration ranked #3 breach cause** (IBM 2023), and over 35% of cloud incidents used
  valid compromised credentials (X-Force 2023). Hardening = removing what ships "soft". *(Crume)*
- **The five plus one:** dangerous defaults (credentials, services, self-signed certs); weak
  user/admin separation and privilege creep (revoking matters more than granting carefully; no
  shared admin accounts; just-in-time elevation with audit); monitor both hosts and network;
  segment by trust zone; automated patching including base images and firmware; credentials
  via MFA, ideally passkeys/FIDO2. *(Crume)*
- **Identity everywhere:** one identity provider for people and services, explicit service
  permissions, encryption in transit and at rest. *(Galati)*
- **CI is an attack surface:** pin actions to commit SHAs (note: the 2025 `tj-actions`
  compromise), least-privilege `GITHUB_TOKEN`, OIDC instead of long-lived keys. *(Nana — GitHub
  Actions notes)* Kubernetes Secrets are only base64. *(Hightower notes)*

### 2.7 Platform engineering
- **A platform widens the top on a shared base:** scale economics below, speed economics above.
  Test: someone built something you didn't anticipate. Resist shrinking the top into
  config-only products (the Cadillac Cimarron). *(Hohpe)*
- **Real abstractions add domain vocabulary;** sane defaults and narrow interfaces are not
  abstractions. Build what a cloud provider can't: "PII customer DB" vs "no-customer-data DB",
  a "ledger database". Not "DynamoDB with five settings fixed". Abstractions can't hide physics
  (latency, quotas, cost) and must trace back: tag each generated resource with its construct.
  *(Hohpe)*
- **Platform team out of the loop:** no human in the deploy path; a ticket or a portal with a
  human behind it is the old ops silo. Split each tool into admin (platform owns) and use
  (product owns). *(Hohpe; Nana — Platform Engineering)*
- **Platform as a product, built incrementally:** fix the biggest bottleneck first, catalogue
  rather than ban tools, standardise only after earning trust; no big-bang IDP. *(Nana)* A
  3-person startup needs a PaaS; at ~10 people one person sets up basic modules. *(Brikman)*

---

## 3. Decision tree: where should this workload run?

Time to production-grade (Brikman's best case): managed ~1–2 weeks; self-run stateless ~2–4
weeks; self-run stateful ~2–4 months; whole architecture ≥6 months. Stay managed by default.

1. **Is it a static frontend or widget bundle?** → CDN with immutable, versioned filenames and a
   small loader that points at the current version: deploy = flip pointer, rollback = flip back.
   *(Majors notes; Nana notes)*
2. **Does it run code you didn't write (users', creators', publishers')?** → microVM sandbox,
   never a plain shared-kernel container. *(Rice)*
3. **Is it a stateful store?** → managed database/queue/object storage. Self-run only with a
   concrete gap, and budget months. *(Brikman; Hightower; Nana)*
4. **Is it a stateless service or API?**
   - *Pre-customer / prototype:* container image → managed container platform or PaaS (note:
     Cloud Run, ECS Fargate, Container Apps, Fly, Render). Scale-to-zero. CI/CD and HTTPS from
     day one. No Kubernetes, no microservice sprawl. *(Hightower; DevOps Toolbox; Brikman)*
   - *Early customers:* same platform, now with IaC, separate prod/dev accounts, canaries,
     flags, multi-AZ for tier 1, unit-cost dashboards. *(Galati; Majors; Vogels)*
   - *Scaling:* move to managed/autopilot Kubernetes only when you have several of: many
     services with steady load where bin-packing saves real money, heavy mixed batch beside
     services, GPU scheduling for self-hosted models, on-prem/multi-environment portability,
     custom operators, and someone to own the platform. *(Hightower; DevOps Toolbox)*
5. **Is it a batch or scheduled job?** → light jobs can run as scheduled CI workflows (hosted
   runners cap jobs at 6 hours); heavier pipelines go to cloud batch/jobs with the release
   image and resource limits. *(Nana — GitHub Actions notes; Hightower)*
6. **Is traffic spiky or unknown?** → serverless/scale-to-zero, accepting less predictable
   absolute cost, with budget alerts. Sustained high load can make serverless costlier; choose
   per workload, not "always serverless". *(Quinn; Galati)*

**Applied to Sam's products** (from the notes' "Relevance to Sam" sections):
- **Drive Button:** bundles and precomputed button data on a CDN; LLM injection offline/batch,
  never per page view, so per-view cost stays tiny against commission per booking. Canary
  widget versions to a few publishers behind flags; keep the previous bundle hot. Widget = tier
  3 with a kill switch; the booking it leads to = tier 1; registrar and DNS are tier-0
  (passkeys). *(Vogels; Majors; Crume notes)*
- **Trameter core:** booking and payment webhooks tier 1 (multi-AZ, idempotent); search tier 2.
  Supplier adapters on a managed container platform, serving cached results on supplier outage
  and resuming automatically; shadow-diff adapter rewrites. Watch egress and NAT charges.
  Kubernetes becomes a question only when many services plus heavy GeoNames/OSM/GTFS/matching
  batch and ML inference would share nodes. *(Galati; Majors; Quinn; Hightower notes)*
- **Tereka:** own prod account, private managed Postgres, encryption, backups, additive
  migrations as jobs; scale-to-zero so cost per MAU stays near zero. **Riselist:** managed
  platform, same paved-road pipeline, cost per campaign as its unit. *(Crume; Brikman; Vogels;
  Quinn notes)*

---

## 4. Checklists

**Container image**
- [ ] Multi-stage, slim base, deps layer before source, `.dockerignore`, non-root, exec-form CMD.
- [ ] Tag by git SHA; prod pinned by digest; multi-arch if needed; CVE scan in CI.
- [ ] No secrets or env-specific config inside; memory/CPU/PID limits set at run time.

**Hosting choice**
- [ ] Tier and revenue dimension written down; dominant cost scales with revenue.
- [ ] Managed platform + managed DB unless a decision-tree trigger says otherwise.
- [ ] If Kubernetes: concrete triggers named, managed/autopilot, owner assigned, data backups
      separate from etcd.

**IaC**
- [ ] Everything (cloud, DNS, CDN, monitors, on-call, GitHub access) in code; no click-ops.
- [ ] State split: network / data / apps; `prevent_destroy` on data stores.
- [ ] Plan posted on PR; saved plan applied; `-/+` and `-` on stateful resources reviewed.
- [ ] Modules versioned and promoted unchanged through envs; nightly drift `plan` with alert.
- [ ] Every resource tagged product / env / component / source module.

**CI/CD**
- [ ] PR: lint, test, build, scan. Merge: build once, push, deploy automatically, smoke test,
      auto-rollback. Merge-to-prod ≤15 min.
- [ ] Actions pinned to SHAs; least-privilege token; OIDC to cloud; secrets never in YAML.
- [ ] Flags for releases; canary or staged rollout; previous version hot for rollback.
- [ ] Migrations additive, run as jobs with the release image; backups before risky ones.
- [ ] Build ID on all telemetry; DORA metrics tracked.

**Security**
- [ ] No public buckets, no 0.0.0.0/0 on DB or SSH ports, DBs on private subnets.
- [ ] One role per service, least privilege, revoked on change; break-glass admin with audit.
- [ ] MFA/passkeys on cloud, GitHub, CDN/DNS and registrar; audit logs on.
- [ ] Separate accounts/projects per product and per env; money data isolated.
- [ ] Automated dependency and base-image refresh; encryption in transit and at rest.

**Cost and reliability**
- [ ] Unit cost per KPI (search, booking, 1,000 widget impressions, MAU, campaign) + floor.
- [ ] Budget and anomaly alerts; non-prod shut down when idle; TTLs on temporary resources.
- [ ] Utilisation 50–80%; commitments only on stable baseline.
- [ ] Tiered redundancy; kill switches owned by the business; hot DR where RTO demands it.
- [ ] "What if X dies" tabletop per dependency; automatic recovery; postmortem template.

---

## 5. Failure modes to hunt for in reviews

- Kubernetes for prestige with two services and no owner; no resource limits; host-path state;
  `latest` tags; secrets baked into images.
- Hand-run migrations or SSH fixes; click-ops drifting from code; one giant Terraform state;
  auto-apply on a timer; unreviewed `-/+` on a database.
- A "cloud-neutral" wrapper over queues or databases that hides their real semantics.
- Manual deploy approvals and batched releases; staging treated as proof of safety; breaking
  API or schema changes instead of additive ones.
- Flat or unlimited pricing over metered LLM, supplier or bandwidth costs; cost tools deleting
  warm standbys; scaling hardware to mask instability; lift-and-shift called "done".
- Long-lived cloud keys in CI; actions on mutable tags; shared admin logins.
- A platform with tall guardrails, a muddy golden path and a human in the deploy loop.

---

## 6. Where teachers disagree, and how to resolve it

- **Serverless everywhere?** AWS and Quinn push towards the "cloudy" end for cost efficiency;
  Galati rejects "always serverless" (cold starts, duration caps, cost at sustained load).
  Resolve per workload: scale-to-zero for spiky or early workloads, provisioned for steady
  heavy load once measured.
- **Staging investment.** Majors says keep staging light; Brikman and Galati want tests and
  promotion through envs. Both hold: promote the same artifact through a cheap pre-prod and
  automated tests for known unknowns, but put the marginal hour into prod guardrails, and be
  strictest near storage.
- **Human gates.** Majors wants none on app deploys; Brikman requires a human approving infra
  plans. Resolve by risk: app rollouts are uniform and reversible, so automate; infra changes
  can delete networks or data, so review the plan.
- **Standardise vs allow choice.** Platform scale pressure says one base for all; Hohpe and Nana
  say a wide top, catalogue additions, and standardise only after earning trust. Pave one road
  for the common case and let teams leave it with ownership.
- **Language cost.** Vogels: Python/Ruby ~50× the energy of C++/Rust (microbenchmark); profile first.

---

## 7. Applying this to Sam's work

- There is no platform team; Claude and Sam are it. Build one paved road shared by Trameter,
  Tereka and Riselist: a GitHub Actions template per language (Python data/ML jobs, TS/Next.js
  frontends), one IaC module per service type ("service = container + DNS + TLS + alarms"),
  one logging/alerting setup, one secrets store. *(Nana; Hashimoto notes)*
- Define Trameter's domain building blocks rather than generic wrappers: a "supplier
  connector" (rate limits, retries, idempotent booking calls, credential rotation, sandbox vs
  live), a "location dataset store" (provenance, versioned Parquet), a "widget asset" (CDN,
  cache-busting), and a "money-data store" for Tereka. *(Hohpe notes)*
- Supplier syncs = idempotent reconciliation loops; use unit costs in pricing, investor and
  grant talks. AI exposes apps with poor APIs, so an agent-friendly booking API is a Trameter
  differentiator. *(Hightower; Quinn notes)*

---

## Not covered by the sources, but know this (reviewer additions, late 2026)

Not from the videos; verify versions before relying on them.
- **AI agents touching infra (including Claude):** plan-only, read-only prod credentials; prod
  `apply`, destroys and migrations need a human approving the saved plan. Deletion protection
  and point-in-time recovery (PITR) on every prod database.
- **Backups are not DR until a restore has worked:** RPO/RTO per tier, backups copied to a
  separate account (immutable/object-lock), a timed restore drill each quarter.
- **State hygiene:** remote state with locking (Terraform ≥1.10 and OpenTofu support S3-native
  `use_lockfile`; DynamoDB locking is deprecated). State holds secrets: encrypt it, restrict
  readers (OpenTofu state encryption; Terraform ephemeral/write-only values).
- **Policy and cost in the PR:** scan IaC and images (Trivy, Checkov, Conftest/OPA) and post the
  cost diff (Infracost) beside the plan.
- **Supply chain is now the main CI risk** (2025 `tj-actions` and npm "Shai-Hulud" attacks):
  SHA-pinned actions kept fresh by Dependabot/Renovate, lockfiles (`npm ci`, `uv sync
  --locked`), a delay before adopting brand-new package versions, signed images with
  SBOM/provenance (cosign, GitHub artifact attestations).
- **Kubernetes churn:** ingress-nginx was retired in March 2026 (use a Gateway API
  implementation); Bitnami ended its free image catalogue in 2025, breaking many pinned charts.
  Mirror base images and charts into your own registry (Docker Hub limits anonymous pulls).
- **Edge first:** CDN + WAF + rate limits + bot rules in front of anything that triggers metered
  work (search calling Viator/RateHawk, LLM endpoints); zero-egress storage (Cloudflare R2)
  suits widget assets; VPC endpoints avoid NAT fees.
- **LLM spend is usually the top variable cost:** managed APIs before self-hosted GPUs; cache,
  use batch APIs for offline work (Drive Button injection), per-feature budgets with hard caps.
  Scale-to-zero databases (Aurora Serverless v2, Neon, Supabase) suit early Tereka/Riselist;
  check cold starts and use a connection pooler.
- **Nigeria:** no hyperscaler region in Nigeria (nearest AWS Cape Town, GCP/Azure
  Johannesburg); measure from Lagos users, since European regions are often as fast because of
  routing; use a CDN with Lagos PoPs. Tereka's personal data falls under the Nigeria Data
  Protection Act 2023: record where it lives and the cross-border transfer basis. Keep a backup
  payment method on cloud accounts; a failed USD card charge can suspend them.
- Per-PR preview environments give much of staging's value cheaply. Instrument with
  OpenTelemetry, SLOs per tier; see the production-ops and api-payments-security skills.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**GitLab — the backups that were never tested (2017).** An engineer rebuilding a broken replica
wiped the primary database's data directory (~300 GB). Every safety net had quietly failed:
pg_dump 9.2 against Postgres 9.6 left the S3 bucket empty, failure emails were rejected, and DB
disk snapshots were off. They restored a 6-hour-old staging snapshot: ~18 hours down, data for
~5,000 projects and ~700 users lost. **Lesson:** a backup only counts once a timed restore has
worked; give one person ownership of it for Tereka and Trameter bookings. Source: [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/)

**AWS S3 — one mistyped input (2017).** A command meant to remove a few servers from a billing
subsystem removed far more, forcing S3's index and placement subsystems in us-east-1 into full
restarts; S3 was down about four hours. AWS made the tool remove capacity slowly and refuse to go
below a subsystem's minimum. **Lesson:** ops tools (and AI agents) need built-in limits on
destructive actions, not just careful operators: `prevent_destroy`, deletion protection, plan
review. Source: [Summary of the Amazon S3 Service Disruption](https://aws.amazon.com/message/41926/)

**Cloudflare — a config file is code too (2025).** A database permissions change made a query
emit duplicate rows, doubling a bot-management feature file past the proxy's 200-feature limit;
the file was regenerated every five minutes and pushed network-wide, and the proxy panicked.
Core traffic failed for about three hours; full recovery took ~5h46m. Fixes: treat internal
config like user input, add more global kill switches. **Lesson:** stage generated data and
config (Drive Button button data, supplier catalogues) like code: validate, canary, keep a kill
switch. Source: [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/)

**Monzo — Kubernetes failure far from the symptom (2017).** A payments deploy began failing; the
cause was an etcd resize two weeks earlier (timeouts left linkerd routing to stale pods) plus a
service scaled to zero the day before, whose empty endpoints crashed linkerd after engineers
restarted every instance at once. About 1.5 hours of failed payments. **Lesson:** this is the
"expert-only debugging" cost of running your own orchestration; keep Trameter on managed
platforms until the triggers in section 3 are real. Source: [Monzo post-mortem](https://community.monzo.com/t/resolved-current-account-payments-may-fail-major-outage-27-10-2017/26296/95)

**Figma — moving to Kubernetes for concrete reasons (2023–24).** Figma left ECS for EKS because
ECS lacked StatefulSets and Helm and made node draining painful. They changed only the
substrate, ran three active clusters per service, and shifted traffic with weighted DNS; it took
under 12 months, and a later CoreDNS incident hit only a third of requests. **Lesson:** adopt
Kubernetes against a written list of gaps, scope the migration narrowly, and cut over by weight
with instant rollback. Source: [How we migrated onto K8s in less than 12 months](https://www.figma.com/blog/migrating-onto-kubernetes/)

**37signals — leaving the cloud for a steady workload (2023–25).** Basecamp/HEY cut a $3.2M/year
cloud bill to $1.3M (only S3 left) with about $700k of Dell hardware, recouped in 2023, and the
same team; moving storage off S3 lifts projected savings past $10M over five years. **Lesson:**
cloud's value is elasticity and speed; once load is large and predictable, cost per unit should
be re-examined. Not a stage Trameter, Tereka or Riselist is at. Source: [Our cloud-exit savings will now top ten million over five years](https://world.hey.com/dhh/our-cloud-exit-savings-will-now-top-10-million-over-five-years-c7d9b5bd)

**Paystack — managed databases still need planned upgrades (Aurora MySQL 2 end of life).**
Lagos-founded Paystack moved 11 production clusters to MySQL 8.0 after a 4–6 week audit, staging
rehearsals, blue-green replication and a CNAME switch with a rollback path. The 3-hour window
took under 2, with zero incidents and over $170k of extended-support fees avoided. **Lesson:** "managed" moves the work, it doesn't remove it;
track engine end-of-life dates for Tereka's Postgres. Source: [How we pulled off a zero incident migration across 11 production databases](https://paystack.com/blog/engineering-design/how-we-pulled-off-a-zero-incident-migration-across-11-production-databases)

**Paystack — on-demand environments instead of one shared staging (2020–21).** With 10 engineers
becoming 29 and one shared dev branch causing conflicts and 20-minute deploys, Paystack let each
engineer spin up an isolated Kubernetes namespace from templates, deployed by GitHub Actions.
Cloud cost rose ~5% (spot instances offset ~30% of that); every developer used it by March 2021.
**Lesson:** cheap disposable environments beat a precious staging copy. Sam's products can get
this from PR previews on a managed platform. Source: [Building on-demand staging environments at Paystack](https://increment.com/containers/on-demand-staging-environments-kubernetes/)

---

## 8. Where to look in `references/`

| File | Covers |
|---|---|
| `cloud-a-rice-hightower-janashia.md` | Liz Rice containers from scratch (namespaces, cgroups, isolation); Hightower Kubernetes for SysAdmins (no-SSH, scheduler, controllers, jobs, sidecars); Hightower "Why is K8s everywhere" (when not to use K8s, licence/governance risk); Nana "What is Kubernetes" (architecture, etcd, DR); Nana Docker crash course (images, registries, Dockerfile, pipeline flow) |
| `cloud-b-hashimoto-brikman-quinn-hohpe-janashia.md` | Hashimoto IaC with Terraform (plan/apply, state, providers, non-infra control planes); Brikman IaC best practices (tool families, build-time estimates, module layering, state isolation, drift, release flow); Quinn cloud cost (unit economics, cloudiness spectrum, DR as insurance); Hohpe platform engineering as DDD (speed vs scale, abstractions, self-centring); Nana platform engineering (admin vs use, IDP as product) |
| `cloud-c-majors-vogels-crume-toolbox-galati-janashia.md` | Majors large systems (testing in prod, canaries, shadow traffic); Majors CD (15-min lead time, team-size rule, DORA); Vogels Frugal Architect (cost as NFR, align with revenue, tiers, Nubank, PBS); Crume top 5 cloud misconfigurations; DevOps Toolbox "Do you need Kubernetes?" (HPA, RBAC, Helm, one-way door); Galati Well-Architected 6 pillars; Nana GitHub Actions (workflows, Docker CI, security notes) |
