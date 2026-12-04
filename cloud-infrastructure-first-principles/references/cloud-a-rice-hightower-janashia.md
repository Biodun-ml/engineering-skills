# cloud-a — cross-cutting principles

1. **A container is a process, not a machine.** Namespaces restrict what it sees, a changed root gives it its own filesystem, cgroups cap what it uses. Debug OOM kills, PID limits and "missing" files with that model. [Rice — Containers From Scratch]
2. **Containers share the host kernel; VMs don't.** Containers are fine for your own trusted services. For untrusted or multi-tenant code, use VM or microVM isolation (Firecracker/gVisor/Kata). [Rice; Nana — Docker Crash Course]
3. **Always declare resource requests and limits.** Docker and Kubernetes set no memory or PID cap by default. Limits stop one noisy app taking down a node and make capacity simple arithmetic: replicas × limit. [Rice; Hightower — K8s for SysAdmins]
4. **The image is the contract between app and infrastructure** (the "FedEx box"). Package code, runtime and dependencies once, and any platform can run it: PaaS, serverless containers, VM, Kubernetes. [Hightower — K8s for SysAdmins; Hightower — Why is K8s everywhere; Nana — Docker]
5. **Containerise from day one; don't adopt Kubernetes from day one.** With two servers or no customers, use Cloud Run, Heroku or a similar PaaS. Kubernetes earns its cost at fleet scale, with mixed workloads (services plus batch), and when you need its extensibility. [Hightower — Why is K8s everywhere]
6. **Declare desired state and reconcile it continuously.** Controllers compare desired with actual state and repair the gap; they combine watches with periodic resync to catch missed events. Use the same pattern for supplier catalogue syncs. [Hightower — K8s for SysAdmins; Nana — What is K8s]
7. **The "no SSH" bar.** If nobody could log into a server, deploys, migrations, logs, certificates and config would all need an API or CI path. Design for that. [Hightower — K8s for SysAdmins]
8. **Units of compute are ephemeral and addressed by name.** Pods and containers die and come back with new IPs, so reach them through stable Services/DNS. Keep services stateless and put state in managed stores. [Nana — What is K8s; Hightower — K8s for SysAdmins]
9. **Stateful is fine only if storage is decoupled from the node.** Use network or cloud disks, not host paths, and know exactly which files and devices the datastore needs. A small team should still prefer a managed DB. [Hightower — K8s for SysAdmins; Rice Q&A]
10. **Kubernetes DR covers cluster state (etcd), not your data.** Back up etcd, or let a managed control plane handle it. Back up databases and volumes separately. Run an odd-sized quorum (3+) for an HA control plane. [Nana — What is K8s]
11. **Config and secrets are injected at run time, never baked into images.** The same image is promoted dev → staging → prod. Enable encryption at rest or use an external secret manager, because Kubernetes Secrets are only base64. [Hightower — K8s for SysAdmins; Nana — Docker]
12. **Pin versions.** Use explicit image tags (digests in prod), never `latest`. Build multi-arch images when dev machines (arm64) differ from servers (amd64). [Nana — Docker]
13. **Make images small and reproducible.** Build only real dependencies (static binaries can ship `FROM scratch`), use multi-stage builds, order layers for cache hits, run as non-root, and scan images for CVEs in CI. [Hightower — K8s for SysAdmins; Rice; Nana — Docker]
14. **One-off operations (migrations, seeds, backfills) run as scheduled jobs** using the release image, with resource limits and an audit trail. No hand-run scripts on jump boxes. [Hightower — K8s for SysAdmins]
15. **Pipeline shape:** commit → CI builds and tests → image pushed to a private registry tagged by git SHA → deploy pulls that exact image → health-checked rolling update. A CI pipeline is worth having even when you work solo. [Nana — Docker; Hightower — both]
16. **Bin-packing is where orchestration pays.** Hand-placed fleets often run under 5% utilisation; schedulers raise it by placing differently shaped workloads together. On managed serverless you pay per use instead. [Hightower — K8s for SysAdmins; Why is K8s everywhere]
17. **Choose infra dependencies for governance as well as features.** Licence changes (Terraform → BSL, with OpenTofu as the fork) are a real risk. Foundation-backed projects outlive single vendors. Check maintainer bus factor. [Hightower — Why is K8s everywhere]
18. **Tightly coupled helpers go in one unit; loosely coupled components scale separately.** Examples: a sidecar proxy for TLS goes with the app, while the DB stays separate. Put cross-cutting concerns (TLS, certs) in platform tooling such as cert-manager or managed certs, not in app code. [Hightower — K8s for SysAdmins; Nana — What is K8s]

## Liz Rice — Containers From Scratch (GOTO 2018) (https://www.youtube.com/watch?v=8fi7uSYlOdc)
**A container is just a Linux process with a restricted view (namespaces), a different root filesystem (chroot/pivot_root), and resource limits (cgroups); there is no "container" object in the kernel.**

- Mental models / first principles:
  - Three kernel features make a container: **namespaces** limit what a process can *see*; **changing root** limits which part of the filesystem it sees; **control groups (cgroups)** limit what it can *use* (memory, CPU, I/O, process count).
  - From the host, a containerised process is an ordinary process with a high PID; from inside it is PID 1. Same process, two views.
  - A container image is essentially a packed filesystem. "Running an image" = unpack that filesystem somewhere on the host and make it the process's root.
  - Containers share the host kernel. That is why they start fast and are light, and also why their isolation is weaker than a VM's.
- Mechanisms (demo built in ~60 lines of Go, repo "containers-from-scratch"):
  - Namespaces are created via clone flags when spawning the child process: UTS (only the hostname), PID, mount (`CLONE_NEWNS` — historically the first namespace, hence the generic name), plus network, user and IPC namespaces (about half a dozen, kernel-version dependent).
  - Chicken-and-egg: you cannot set the hostname before the namespace exists (it is created at clone time) nor after (the command is already running). Fix: the program re-executes itself via `/proc/self/exe` with a `child` argument; the child, already inside the new namespaces, sets hostname, chroots, mounts, then execs the user command. Real runtimes (runc) use the same re-exec pattern.
  - `ps` reads `/proc`, not the kernel directly. A new PID namespace alone still shows host processes until you chroot and mount a fresh `proc` pseudo-filesystem inside the container.
  - Under systemd, mounts are recursively shared by default; you must unshare/make mounts private or container mounts leak into the host mount table.
  - cgroups are configured through a pseudo-filesystem (`/sys/fs/cgroup/...`). Docker creates a cgroup directory per container ID; `docker run --memory 10m` simply writes ~10 MB into `memory.limit_in_bytes`. Adding a process = writing its PID into `cgroup.procs`; children inherit membership.
  - Demo: `pids.max = 20`, then a fork bomb inside the container is capped at 20 processes while the host stays responsive.
  - (note: the talk uses cgroup v1 paths; by 2026 almost all distros and managed Kubernetes run cgroup v2 with a unified hierarchy — files like `memory.max`, `pids.max` under a single tree. Same idea, different file names.)
- Decisions & trade-offs:
  - **Containers vs VMs:** containers share one kernel, so a kernel exploit can escape to neighbours. For untrusted multi-tenant code (running other people's code), put tenants in separate VMs (or microVM sandboxes like Firecracker/gVisor/Kata — note: these matured after 2018 and are the modern answer).
  - **Databases in containers:** fine — Postgres in a container is still a Linux process. The real question is storage: state must live on persistent storage that survives the container and, in a cluster, can follow the container to another node.
  - **Docker-in-Docker:** avoid unless truly needed; it requires `--privileged`, which is root with all capabilities on the host.
- Rules of thumb:
  - Docker sets no memory or PID limit by default; always set resource limits explicitly (in Kubernetes: requests/limits).
  - Scan images for known CVEs (she mentions a scanner; note: today Trivy, Grype, Docker Scout, plus signed images/SBOMs are standard).
  - Runtimes like the JVM may read the host's total memory rather than the cgroup limit and over-allocate (note: modern JVMs, Node, Go are container-aware; older runtimes and some native libraries are not — check, or set heap limits explicitly).
- Failure modes / gotchas: fork bombs without `pids.max`; mount leakage without unshare; privileged containers; noisy neighbours without cgroup limits; shared-kernel escape.
- Relevance to Sam:
  - When a Trameter pipeline container gets OOM-killed, it is the cgroup memory limit firing, not the machine — reason about it as "process + limit". Set memory limits a bit above measured peak for chunked GeoNames/OSM jobs; know that pandas/Polars may see host RAM, so size chunks against the container limit.
  - Supplier-integration workers (Viator, RateHawk) and the Drive Button API can share hosts safely as containers because it is all Sam's own trusted code. If Trameter ever runs *user- or creator-supplied* code (e.g. custom widget scripts), sandbox it in microVMs, not plain containers.
  - Never run CI with privileged Docker-in-Docker if a rootless builder (BuildKit rootless, Kaniko-style, or the CI provider's builder) will do.
  - Postgres for Tereka can run in a container in dev; in production prefer a managed database so storage, backups and failover are someone else's job.

## Kelsey Hightower — Kubernetes for SysAdmins (PuppetConf, ~2016) (https://www.youtube.com/watch?v=HlAXp0-M6SY)
**Treat the data centre as one computer: declare desired state against an API, let a scheduler bin-pack workloads onto anonymous machines, and let control loops keep reality matching the declaration — no SSH required.**

- Mental models / first principles:
  - "Datacenter as a computer" (Google): you don't log into CPU cores, so stop logging into servers. Thought experiment he poses: if SSH were removed forever, how would you run the system? Every operational need (deploy, migrate, logs, certs, config) must then have an API path.
  - Kubernetes is **a framework for building platforms**, not a finished product with a UI for everything. You extend it to fit your infrastructure.
  - The key change is the **contract** between app and infrastructure: apps are decoupled from nodes; there is no "this app lives on server X" inventory. Nodes are just pools of CPU/RAM. Whether the nodes are bare metal, VMware, OpenStack or cloud is irrelevant if the agent (kubelet) runs there.
  - FedEx analogy: the container image is the standard box. Once you ship in a box, the platform can promise delivery regardless of language (Ruby, Java, Go).
  - Separate two ideas people conflate: the **packaging format** (image) and the **runtime** (process execution). Build tools and run tools need not be the same.
  - Most apps are not special: start, bind to a port, take traffic, do something with data.
- Mechanisms:
  - Desired state goes to the API server; nothing runs yet. Node agents **watch** the API (no 30-second polling) and report status back continuously.
  - **Scheduler = Tetris / bin-packing.** Workloads come in different shapes; the scheduler places them to use resources efficiently, and finished batch jobs return capacity. Typical hand-automated fleets sit under ~5% utilisation — automation without scheduling wastes money.
  - **Pods** = co-scheduled containers sharing an IP and volumes, started/stopped atomically (feels like a small VM). Put tightly coupled things in one pod (app + TLS-terminating nginx sidecar); keep loosely coupled things (database) separate so they scale independently.
  - **Replication controller / Deployment** = cluster-wide process manager. Declare N copies; if a node dies, replacements are placed elsewhere. This differs from scripted automation because it reads *current state* to decide the next action.
  - **Config & secrets** live in the cluster, not baked into images. Secrets can be injected as env vars or mounted on a temporary (tmpfs) filesystem that lives and dies with the pod.
  - **Services** give stable DNS names (e.g. `mysql`) and auto-update load-balancer backends as pods come and go; unhealthy endpoints are removed.
  - **Jobs** run one-off tasks (DB migrations, seed data) through the same scheduler, with resource limits and an audit trail — no jump boxes.
  - **Rolling updates** change the image in the declaration; the controller replaces instances while keeping capacity within policy (demo: 10 replicas, allowing 9–11 during rollout), only killing old ones after new ones are healthy.
  - **Custom resources + controllers**: he defines a `Certificate` type; a controller (kube-cert-manager) watches for it, solves the Let's Encrypt DNS-01 challenge via Cloud DNS, and writes the cert into a Secret. Deleting the Secret causes the reconciliation loop (~30 s) to recreate it. An nginx sidecar loads the cert from a mounted secret and proxies to the Rails app on localhost:3000 — HTTPS added without touching the dev team's container.
- Decisions & trade-offs:
  - **Stateful workloads are fine** if storage is decoupled from the node (cloud persistent disk, NFS, iSCSI) so the pod can be unmounted and remounted elsewhere. HostPath storage = data loss when the node dies. Most "containers can't do state" failures come from not knowing exactly which files/devices the datastore needs.
  - Image builds: Ruby/Python images pull an entire OS (~1 GB for a ~100 KB app) because people don't know their real dependencies. A statically linked Go binary can ship in an image with no base at all (`FROM scratch`).
  - Don't run config management (Puppet) inside containers; use it, if at all, to *generate* config that is stored in Kubernetes.
  - Legacy stacks with licences or vendors that forbid automation: Kubernetes cannot fix those.
- Rules of thumb:
  - Always set CPU/memory requests and limits — you cannot play Tetris without knowing block sizes. Limits make capacity a calculation (10 replicas × 1 GB = 10 GB) and stop one busy app taking down a node.
  - Centralise logs; use API-based `logs`/`exec` for ad-hoc debugging, never SSH.
  - Inject secrets by reference; never bake them into images or configs.
  - Run migrations as Jobs with the same image version as the app.
  - Distributed controllers should combine watches with periodic reconciliation to catch missed events.
- Failure modes / gotchas: no resource limits → noisy app kills the server; host-local storage → lost data on node failure; DNS-based demos and Let's Encrypt production rate limits; giant base images.
- (note: this talk predates several changes. ReplicationControllers are replaced by Deployments/ReplicaSets; kube-cert-manager was superseded by **cert-manager**; Docker as runtime was replaced by containerd/CRI-O (dockershim removed in 1.24); Ingress is being succeeded by the **Gateway API**; Secrets are only base64 by default — enable encryption at rest or use an external secret manager.)
- Relevance to Sam:
  - The "no SSH" test is a good design bar for Trameter even without Kubernetes: deploys, migrations, backfills and log access should all be API/CI-driven and repeatable.
  - The controller pattern (declare desired state, reconcile continuously) is exactly how to think about supplier syncs: "Viator catalogue in our DB should equal Viator's", reconciled on a loop, idempotent, self-healing.
  - Sidecar idea maps onto managed platforms too: TLS, auth and caching belong at the edge/proxy (CDN, load balancer, managed certificates), not inside every service.
  - Run DB migrations for Tereka/Trameter as one-off jobs in CI/CD with the release image, not by hand.
  - For a small team, get these properties (declarative deploys, health-checked rolling updates, managed certs, service discovery) from a managed container platform (Cloud Run, ECS Fargate, Fly, Render) first; adopt Kubernetes when you need its extensibility or many services.

## Kelsey Hightower (interviewed on The Secret Sauce / OpenSauced) — Why is Kubernetes everywhere? (~2024) (https://www.youtube.com/watch?v=MQbkN99eBD8)
**Kubernetes is 20 years of ops practice (scripts, config management, scheduling) bundled into one API; it pays off at fleet scale and with diverse workloads — with no customers, ship a container to the simplest managed runtime instead.**

(Mostly a career/open-source conversation; the cloud-engineering substance is concentrated in the first third and the licensing section.)

- Mental models / first principles:
  - Kubernetes = "the system you would build yourself given enough time and expertise." The goal is always just getting software to customers via servers. With **two servers you do not need Kubernetes**; the problem it solves is the thousand-server problem: which machine runs what, and what happens when one disappears.
  - It packages three long-standing practices: package the app in a standard abstraction (container), **active scheduling** (place work on the node with free CPU/RAM), and **metadata/declarative description** handed to a system that acts on it.
  - History as reasoning: config management (Puppet/Chef/Ansible) proved automation; Docker proved the packaging abstraction but only on one machine; Kubernetes added the missing multi-machine layer, drawing on Google's Borg/Omega experience. Mesos (from the same lineage of cluster-efficiency papers — e.g. raising utilisation from single digits to ~50%) lost because it demanded too much explanation and offered too many ways to do things (Marathon for web apps, Hadoop/Spark frameworks).
  - CoreOS's earlier bet: etcd (inspired by Google's Chubby — a key-value store for config and name lookup), a container-only Linux distro, and Fleet scheduling on systemd. Kubernetes superseded Fleet; Hightower hedged by contributing to Kubernetes early to verify it himself.
  - Kubernetes "won" because it rode Docker's success (it did not make containers successful), had heavyweight backers, an early practitioner-led community (KubeCon before vendors arrived), and **well-designed extensible APIs** so anyone could build on it without negotiating with core maintainers — it became more like Linux than like a single vendor's product.
- Decisions & trade-offs:
  - **New startup, no customers → don't start with Kubernetes.** Use Heroku, Cloud Run, or similar: package, deploy, get a URL. Reach for Kubernetes when you have a diversity of workloads (long-running services + batch jobs) and scale that justifies it; managed Kubernetes reduces but doesn't remove the overhead.
  - **Do containerise from day one**: a container image gives optionality — it can later run on a VM, Heroku-style PaaS, serverless (with some work), or Kubernetes. Normalise how code ships.
  - **Some practices are worth adopting even when solo** because they become industry standards whose cost of avoiding exceeds their complexity: CI/CD pipelines (they capture decisions in automation and onboard the second engineer for free), HTTPS.
  - Engineering fundamentals: go *down* the stack until you hit hardware (CPU, memory, GPU, how your code actually runs on servers), then *up* until you reach the people using the product (UX, productivity).
- Open-source dependency risk (directly relevant to infra choices):
  - Licence changes happen when VC-backed or public companies need revenue (HashiCorp relicensed Terraform/Vault in 2023 to BSL; Red Hat restricted RHEL source). Forks appear (OpenTofu, OpenBao); the community must actually fund/maintain the fork for years. (note: as of 2026 HashiCorp is part of IBM; OpenTofu is a CNCF/Linux Foundation project and a credible Terraform alternative.)
  - Foundations (Linux Foundation/CNCF/Apache) provide sustainability that outlives a single maintainer or company; that is a reason to prefer foundation-governed infra dependencies.
  - Project-health signals: issues = interest, PRs = adoption, contributions from outside the founding company = real ecosystem; low activity can mean "finished" (Vim) rather than dead — check time-to-close and maintainer bus factor (Vim's maintainer died; Neovim existing in parallel saved users).
  - "Open" AI model licences (e.g. Llama's large-user threshold) carry commercial restrictions; read them before building on them.
- On AI: writing code is the last step of engineering after understanding the problem and designing the solution; AI may give more time for design. LLM enthusiasm reveals that existing software has poor APIs and walled-garden data — a travel planner that books a flight then builds a concert itinerary is the kind of workflow users want, blocked by apps not exposing data.
- Rules of thumb:
  - Two servers → no orchestrator. No customers → simplest PaaS. Always → container image + CI pipeline + HTTPS.
  - Pick infra dependencies with foundation governance or a clear fork path; watch licences.
  - Judge a technology by whether it solves real problems you have, not by hype.
- Relevance to Sam:
  - Trameter's Drive Button API, supplier adapters, Tereka and Riselist's site should each be a container image built by CI and deployed to a managed runtime (Cloud Run / ECS Fargate / Fly / Render / Vercel for frontends). That keeps the Kubernetes door open without paying its cost now.
  - Kubernetes becomes justified for Trameter when there are many services plus heavy mixed batch work (GeoNames/OSM rebuilds, GTFS ingestion, matching jobs, ML inference) that benefit from bin-packing on shared nodes — and someone can own the platform.
  - Prefer OpenTofu or a Terraform version whose licence you accept for IaC; keep IaC portable.
  - The "AI exposes bad APIs" point is a product thesis for Trameter: an agent-friendly, data-exposing booking API (and MCP-style interfaces) is a differentiator.

## Nana Janashia (TechWorld with Nana) — What is Kubernetes | Kubernetes explained in 15 mins (https://www.youtube.com/watch?v=VnvRFRk_51k)
**Kubernetes is a container orchestrator: a control plane (API server, scheduler, controller manager, etcd) keeps a fleet of worker nodes running the declared number of pods, reachable through stable Services.**

- Mental models / first principles:
  - Why it exists: microservices made containers the natural unit for small independent apps; apps grew to hundreds or thousands of containers across environments; hand-written scripts to manage that become unworkable. An orchestrator promises three things: **high availability** (no downtime), **scalability** (performance under load), **disaster recovery** (restore to latest state after data/server loss).
  - The virtual cluster network makes many nodes behave like one big machine with the summed resources.
  - Everything is **declarative**: you state desired outcome; the controller manager compares desired vs actual and acts (want 2 replicas, see 1 → create another).
- Mechanisms (architecture):
  - **Control plane ("master") node(s):** API server = the single entry point for all clients (kubectl, dashboard UI, scripts/API); controller manager = watches cluster state and repairs (restarts dead containers, replaces pods); scheduler = places pods on worker nodes by requested resources and current node load; **etcd** = key-value store holding all config and status — cluster backup/restore is done from etcd snapshots.
  - **Worker nodes:** run kubelet (the agent that talks to the control plane and runs workloads) plus a container runtime; they do the real work and are usually larger than control-plane nodes.
  - **Pod:** smallest unit you configure; a wrapper around one (usually) or several containers (main app + helper/sidecar). Typically one pod per app component: DB, message broker, Node/Java server each in their own pod. Each pod gets its own cluster IP. Containers that die inside a pod are restarted automatically.
  - **Pods are ephemeral**: a recreated pod gets a new IP, so callers must not use pod IPs. A **Service** gives a permanent IP/DNS name and load-balances across the pods behind it; its lifecycle is independent of the pods.
  - **Deployment:** a blueprint for pods — replica count, image, env vars, ports — submitted as YAML or JSON to the API server.
- Decisions & trade-offs:
  - Control plane is small but critical: lose it and you lose control of the cluster. Production needs multiple control-plane nodes (she says at least two; note: in practice etcd needs an odd quorum, so **three** control-plane/etcd members is the real minimum for HA; with managed Kubernetes — EKS, GKE, AKS — the provider runs and backs up the control plane for you).
  - Worker sizing: workers carry the load; size them for the pods they'll host.
- Rules of thumb:
  - Never address pods by IP; always go through Services (DNS names).
  - One app component per pod; only add containers to a pod for tightly coupled helpers.
  - Back up etcd (or rely on the managed provider) — it *is* the cluster.
  - Declarative config in version control is the interface; avoid imperative one-off changes.
- Gotchas / outdated points:
  - (note: "master/slave" terminology is now "control plane / worker node".)
  - (note: Docker as the node runtime was removed in Kubernetes 1.24 (2022); nodes run containerd or CRI-O. Docker-built images still run fine because they are OCI images.)
  - (note: Kubernetes' "disaster recovery" covers cluster state, not your application data. Persistent volume and database backups are separate responsibilities.)
  - Running a database as a plain pod is easy; running it safely needs StatefulSets, persistent volumes and backups — a managed DB is usually the better choice for a small team.
- Relevance to Sam:
  - This is the vocabulary to evaluate any managed platform: Cloud Run "revisions/services", ECS "tasks/services", and Kubernetes "pods/deployments/services" are the same ideas (replicated stateless units behind a stable address with health-based replacement).
  - For Trameter, the architecture question is whether the control-plane burden is worth it. Managed Kubernetes removes control-plane ops but still leaves node upgrades, networking, ingress, autoscaling and security policy to the team. With few services, a serverless-container platform gives HA/scaling/self-healing for far less work.
  - Whatever platform: design Trameter services to be stateless and ephemeral (state in Postgres/Redis/object storage), reachable by name, configured declaratively — then moving to Kubernetes later is mechanical.

## Nana Janashia (TechWorld with Nana) — Docker Crash Course for Absolute Beginners [NEW] (~2023) (https://www.youtube.com/watch?v=pg19Z8LL06w)
**Docker replaces "install guide + artifact" with one self-describing package (image = code + runtime + dependencies + config) that runs identically on any host with a container engine.**

- Mental models / first principles:
  - **Problem before containers (dev):** every developer installs Postgres, Redis, a message broker, etc. directly on their OS, with OS-specific steps, many manual config commands and high error rates — repeated per service, per developer. Running two versions of one service side by side is painful.
  - **Problem before containers (deploy):** dev hands ops an artifact (e.g. a JAR) plus a written install/config checklist; ops installs runtime and dependencies on the server. Failure sources: manual errors, conflicting library versions between services on one host, and dev/ops miscommunication (a forgotten step leads to back-and-forth).
  - **Containers fix both** by packaging the environment with the app. Ops installs the container runtime once, then every service — yours or third-party — runs with the same command.
  - **Image vs container:** image = the versioned artifact (OS userland layer + language runtime like Node/JRE + your code + env vars/files/dirs). Container = a running instance of an image. One image can back many containers (scale-out).
  - **Docker vs VM:** an OS = kernel (talks to hardware) + application layer. A VM virtualises both (own kernel); Docker virtualises only the application layer and shares the host kernel. Consequences: images are MBs vs VM images in GBs; containers start in milliseconds vs minutes; but a Linux image can't directly use a Windows/macOS kernel — Docker Desktop runs a lightweight Linux VM via a hypervisor to supply one.
- Mechanisms:
  - Docker Desktop bundles the **engine** (daemon), a **CLI client**, and a GUI client.
  - **Registries and repositories:** a registry is the storage service (Docker Hub, AWS ECR, Google/Azure registries, Nexus); inside it, each application gets a repository holding its tagged versions. Docker Hub is the default public registry; "Docker Official Images" are reviewed by a Docker team with upstream maintainers and security people.
  - **Tags** version images; `latest` is just whatever was last built/pushed when no tag is given.
  - Core commands: `docker pull name:tag`; `docker run` (pulls automatically if missing; **creates a new container every time**); `-d` detached; `docker logs <id|name>`; `docker ps` / `ps -a` (stopped containers persist until removed); `docker stop` / `docker start` (restart an existing container); `--name` for readable names.
  - **Port binding:** containers live on an isolated Docker network; `-p HOST:CONTAINER` (e.g. `-p 9000:80` for nginx) exposes a container port on the host. Convention: use the same port on both sides (3306:3306 for MySQL).
  - **Dockerfile walk-through (Node app):** `FROM node:19-alpine` (base image = slim Linux + runtime); `COPY package.json /app/` and `COPY src /app/` (trailing slash makes Docker create the dir); `WORKDIR /app`; `RUN npm install` (RUN executes commands at build time); `CMD ["node","server.js"]` (the process started at run time). Build with `docker build -t node-app:1.0 .`; run with `docker run -d -p 3000:3000 node-app:1.0`.
  - **Big-picture flow:** dev runs dependencies (e.g. MongoDB) as containers locally → commit to Git → CI (e.g. Jenkins) builds the app and the image → pushes to a **private** registry → deploy step on a dev server pulls your image from the private registry and public images (MongoDB) from Docker Hub → containers configured to talk to each other → testers use the dev environment.
- Decisions & trade-offs:
  - Pin a specific image tag rather than relying on `latest` (reproducibility). (note: for production go further and pin by **digest** (`image@sha256:...`), since tags are mutable.)
  - Public registry for shared/open images; private registry (ECR, Artifact Registry, GHCR private) for company images.
  - Docker vs VM: Docker for density, speed, portability of Linux workloads; VMs when you need a different kernel/OS or stronger isolation.
- Rules of thumb / improvements the crash course skips (my additions, standard practice in 2026):
  - Order Dockerfile layers for caching: copy `package.json`/lockfile and install deps *before* copying source, so code edits don't re-run `npm install`. Her example copies source first, which busts the cache on every change. Use `npm ci` with a lockfile.
  - Use multi-stage builds and slim/distroless bases; add `.dockerignore`; run as a non-root `USER`; use exec-form `CMD` so the app receives SIGTERM for graceful shutdown.
  - Don't bake secrets or environment-specific config into images; pass via env/secret manager at run time so the same image promotes dev → staging → prod.
  - `docker run` accumulates stopped containers; use `--rm` for throwaway runs and prune periodically.
  - Use Docker Compose (mentioned only as further learning) to declare a multi-container local stack.
  - (note: `node:19` is an odd-numbered, end-of-life Node release; use the current LTS. Jenkins is still common but GitHub Actions/GitLab CI are the default for small teams.)
- Failure modes / gotchas: forgetting `-p` so the service is unreachable; confusing image with container; containers piling up; Linux images on Mac/Windows needing Docker Desktop's VM; Apple Silicon (arm64) vs amd64 image mismatches (note: build multi-arch images with `buildx` if devs use M-series Macs and servers are x86).
- Relevance to Sam:
  - Give every Trameter service (Drive Button API, supplier adapters for Viator/RateHawk/Coras, location-matching workers) a Dockerfile and a Compose file with Postgres/PostGIS and Redis, so a new contributor runs the stack with one command and the dev environment equals prod.
  - CI (GitHub Actions on the Biodun-ml repos) should build, scan and push images to a private registry tagged with the git SHA, then deploy that exact image to staging and promote it to production.
  - Pipelines that crunch GeoNames/OSM can run as container jobs with pinned Python/GDAL versions — ending "works on my laptop" drift, a real risk with geospatial native libraries.
  - Tereka and Riselist: same pattern, even if hosted on a PaaS — the image is the portable contract.

