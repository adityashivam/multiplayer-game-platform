# Platform scale plan

Living plan for growing the Kaboom platform into a production game platform while learning the system design behind each step. Update the progress tracker and decision log as steps complete.

- **Started:** 2026-11-13
- **Status:** Step 0 (target architecture) not started
- **Related:** [Architecture review](https://claude.ai/artifact/8EeCPyWPiPWxMrX95UTd6T) (private page), [AGENTS.md](../../AGENTS.md), [game SDK guide](../game-sdk.md)

## Goals

1. **Build** the platform into a product that serves millions of users with lakhs (hundreds of thousands) of concurrent game rooms.
2. **Learn** system design for real-time multiplayer platforms by understanding each part before and while building it.
3. **Learn to run it:** the operations side of a platform for millions, hands-on: containers (Docker), orchestration (Kubernetes), infrastructure as code, CI/CD, observability, load testing, reliability practice (SLOs, alerting, incident handling), and cost control.
4. **Stay portable:** be able to move to another cloud provider quickly if price, reliability, policy or region needs change. See [Portability](#portability).

## Requirements

| Area | Requirement |
|------|-------------|
| Gameplay feel | Smooth on good connections; still playable on weak, slow, high-ping, jittery, or switching networks (Wi-Fi to 4G, brief drops). |
| Scale | Millions of users, lakhs of concurrent rooms, multiple regions, no single point of failure, deploys without dropping matches. |
| Game types | Real-time multiplayer, turn-based multiplayer, solo games; catalog with a trending section. |
| Social | Accounts, profiles, friends, presence, chat, voice calls, leaderboards, random matchmaking, invites, notifications. |
| Clients | Web now, mobile app later, sharing the same backend APIs. |
| Efficiency and cost | Low CPU, memory, and bandwidth per room and per player; infrastructure cost that grows slower than usage; idle capacity scaled down. Tracked as cost per 1,000 concurrent players and per 1,000 concurrent rooms. |
| Quality | No compromise on architecture or coding standards: Clean Architecture base and [AGENTS.md](../../AGENTS.md) rules, tests, observability, security. |
| Learning | Each step teaches its concept, trade-offs, and how large platforms solve it. Operations tools are learned by using them on this project, from a laptop up to production; see the [learning map](#learning-map). |

## Principles

- **Design for the target, build in stages.** The target architecture is designed up front for full scale. Implementation grows step by step, with each step production-quality and no rewrites between steps.
- **Game servers are separate from day one**, because they scale by CPU and room count. Platform services (identity, social, catalog, matchmaking) start as one modular service and split only when load or team size requires it.
- **Keep what works.** The authoritative simulation, input pipeline, prediction, and interpolation stay; most work is around them.
- **Measure, don't guess.** Capacity numbers come from load tests and probes, not assumptions.
- **Efficiency and cost are design inputs, not a final phase.** Every step states its effect on CPU, memory, bandwidth, and monthly cost. Prefer the cheapest design that meets the requirements: optimize per-room cost before adding servers, pay only for capacity in use, and choose managed services only where they cost less than running the equivalent.
- **One step at a time.** Each step is explained, built, verified, and committed before the next one starts.
- **Meet each tool when the project needs it.** Docker, Kubernetes, Terraform and the rest each enter at the step whose problem they solve, so the reason for the tool is learned along with its use.
- **Local first, cloud when load requires it.** Docker Compose and a local Kubernetes cluster (kind or k3d) teach the same concepts at no cost. Paid cloud clusters come only when measured load or a production need justifies their monthly cost (A3).
- **Portable by default.** Use a cloud service only when it speaks an open protocol that other providers also offer (Kubernetes, PostgreSQL, Redis, the S3 API, OIDC). Provider-specific services need a decision log entry with an adapter and an exit plan. Proven by a local cluster in CI on every change and a provider exit drill (Step 23a).

## Working method

Each step follows the same loop:

1. **Learn:** what problem the step solves, how large platforms solve it, alternatives and trade-offs.
2. **Design:** the specific change for this codebase, with a diagram when it helps.
3. **Build:** implement it following AGENTS.md.
4. **Verify:** tests, browser or network checks where relevant, and the step's effect on CPU, memory, bandwidth, and cost.
5. **Record:** update the progress tracker and decision log below, then commit.

The owner says **"next"** to move to the following step. No step starts early.

## Working assumptions

Change these here if they turn out wrong; every design decision that depends on them should cite them.

| ID | Assumption |
|----|------------|
| A1 | Size for worst case: real-time games at 60 Hz, 2–4 players per room. |
| A2 | India first, designed so more regions can be added without redesign. |
| A3 | Start low-cost and scale with usage. |
| A4 | Third-party developer games are a future goal, so sandboxing is part of the design. |
| A5 | "Millions of users" means registered users; concurrent peak is sized separately in Step 0. |
| A6 | Production runs on AWS, starting in ap-south-1 (Mumbai). Render keeps hosting the current app until the move. |

## Roadmap

This is a draft order. Step 0 produces the target architecture and may reorder or refine later steps. Steps with a letter (such as 4a) were added after the first draft, so existing step numbers stay stable.

### Step 0: Target architecture

- **0. Target architecture and capacity model:** full-system diagram, subsystem diagrams (game fleet, netcode, matchmaking, social, voice, data/events, mobile), capacity math (servers, bandwidth, memory per room), cost model (monthly cost at 1k, 10k, 100k, and 1 lakh concurrent rooms, and cost per 1,000 concurrent players), key trade-offs.

### Phase 1: Harden the current server

- **1. Crash isolation and input validation:** guard every socket handler, isolate failing rooms, add process-level error handling.
- **2. Secure room identity:** cryptographic room ids, server-issued rooms only, room caps.
- **3. Abuse limits and backpressure:** per-socket rate limits, message size limits, slow-client handling.
- **4. Health, readiness, and graceful shutdown:** draining deploys that let matches finish.
- **4a. Containers with Docker:** a multi-stage Dockerfile (small image, non-root user, health check), Docker Compose for the local stack, image layers and caching. Measure image size, startup time and memory per container. The same image runs on a laptop, in CI and in production.
- **5. CI and code quality gates:** GitHub Actions, lint, JSDoc type checking, build and test on every change, and build, scan and publish the Docker image to a registry. A boundary test, like `tests/platform-boundaries.test.js`, keeps cloud SDK imports inside adapter modules.
- **6. TypeScript foundation:** strict `tsconfig`, type checking in CI, build/run pipeline for server and browser bundles, migrate shared contracts (`public/platform/shared/`) first, then modules as they are touched.
- **7. Observability basics:** structured logs, metrics (rooms, sockets, tick time, dropped steps), error reporting. Run Prometheus and Grafana in Docker Compose to learn the three pillars: logs, metrics and traces.

### Phase 2: Network resilience

- **8. Protocol versioning and resync:** version handshake, explicit keyframe requests.
- **9. Input redundancy and adaptive buffering:** survive packet loss and jitter without visible stalls.
- **10. Bandwidth efficiency:** schema ids, quantization, batched inputs, interest management.
- **11. Network condition lab:** repeatable loss, jitter, latency, and handoff scenarios in tests.
- **12. Unreliable transport:** WebTransport or WebRTC data channels with WebSocket fallback.
- **13. Reconnect and mobile handoff:** fast session resume across network changes and app backgrounding.

### Phase 3: Identity and data

- **14. Accounts and authentication:** guest and registered accounts, tokens shared by web and mobile.
- **15. Primary database:** Postgres, migrations, data access boundaries.
- **16. Profiles and persistent settings:** move preferences from localStorage to accounts.

### Phase 4: Scale out game servers

- **16a. Kubernetes fundamentals:** a local cluster (kind or k3d); Pods, Deployments, Services, Ingress, ConfigMaps and Secrets; liveness and readiness probes wired to Step 4; resource requests and limits; rolling updates and rollbacks. Run the platform service, a game server, Postgres and Redis in the cluster.
- **16b. Infrastructure as code and environments:** Helm or Kustomize for Kubernetes manifests, Terraform (or OpenTofu) for cloud resources, and separate dev, staging and production environments built from the same code. Starts with AWS account foundations before the first paid resource: no root-user access keys, MFA, IAM roles, budget alarms, and resource tags for cost tracking.
- **17. Room directory:** which server owns each room (Redis).
- **18. Room allocation service:** create rooms on the least-loaded server.
- **19. Gateway routing:** route each connection to the owning server with signed join tickets.
- **20. Multi-core sharding:** rooms spread across worker threads or processes.
- **21. Load testing and capacity limits:** measured rooms per core and per server, and the resulting cost per 1,000 concurrent rooms and players.
- **22. Autoscaling and zero-downtime deploys:** add and drain servers safely. Kubernetes Horizontal Pod Autoscaler for platform services; Agones fleets, allocation and fleet autoscaling for game servers, because a game server holding live matches cannot be stopped like a stateless web pod.
- **22a. Continuous delivery:** every merge deploys to staging automatically; production is promoted from staging with GitOps (Argo CD) or a gated pipeline, with canary releases and one-step rollback.
- **23. Multi-region placement:** latency probes and region selection.
- **23a. Provider exit drill:** rebuild staging on a second provider from code, images and backups only, run the load test there, measure the time to switch, then tear it down. Repeat once per phase to keep the exit path working.

### Phase 5: Social platform

- **24. Presence:** who is online and in which game.
- **25. Friends and invites.**
- **26. Chat and moderation:** real-time messaging, history, reporting, blocking.
- **27. Matchmaking:** queues by game, region, and skill rating.
- **28. Leaderboards:** global, friends, and seasonal rankings.
- **29. Notifications:** in-app and push.
- **30. Voice at scale:** TURN per region, group voice through an SFU.
- **31. Events pipeline and trending:** gameplay analytics events feeding the trending section.

### Phase 6: Platform and clients

- **32. Asset delivery:** CDN, immutable versioned assets, asset size budgets.
- **33. Versioned SDK and game manifests:** one manifest per game, discovered builds.
- **34. Sandboxed game runtime:** isolated iframe runtime with an SDK bridge.
- **35. Solo games:** offline-capable play, progress saving, score validation.
- **36. Mobile app:** packaging, push notifications, app lifecycle handling.

### Phase 7: Production operations

- **37. Security review and hardening.**
- **38. Backups, disaster recovery, incident response.** Keep one backup copy outside the main cloud provider, in a format any provider can restore (PostgreSQL dumps and write-ahead logs, S3-compatible objects).
- **38a. Reliability practice:** service level objectives (SLOs) and error budgets, alerts on user-facing symptoms, on-call runbooks, blameless postmortems, and chaos drills (kill a node or a region during a load test and watch the platform recover).
- **39. Cost monitoring and optimization:** cost dashboards and budget alerts. Cost is designed in from Step 0; this step adds ongoing tracking.

## Learning map

Where each topic is learned. A topic usually returns in later steps at larger scale.

| Topic | Steps |
|-------|-------|
| System design: requirements, capacity math, trade-offs | 0, then every step's Learn and Design |
| Real-time netcode: prediction, buffering, transports | 8–13 |
| Docker and container images | 4a, 5 |
| Kubernetes: workloads, networking, probes, rollouts | 16a, 20, 22 |
| Game server orchestration (Agones) | 18, 22 |
| Infrastructure as code and environments (Terraform, Helm) | 16b, 23 |
| CI/CD and GitOps | 5, 22a |
| Databases, caching, messaging (Postgres, Redis, NATS) | 15, 17, 24–31 |
| Load balancing, gateways, multi-region | 19, 23, 30 |
| Observability: logs, metrics, traces, dashboards | 7, 21, 38a |
| Load testing and capacity planning | 21 |
| Security | 1–3, 14, 34, 37 |
| Reliability: SLOs, alerting, incidents, chaos | 4, 38, 38a |
| Cost engineering | 0, 21, 39 |
| Portability and multi-cloud | 5, 16b, 23a, 38 |

## AWS mapping

Production runs on AWS (A6). Build with portable tools (Docker, Kubernetes, Terraform, Postgres, Redis) and run them on AWS managed services, so each concept is learned once and works elsewhere, while the AWS side is learned too. Step 0 confirms each choice with the cost model.

| Need | AWS service | Steps |
|------|-------------|-------|
| Container registry | Amazon ECR | 5 |
| Logs, metrics, traces | OpenTelemetry into Prometheus, Grafana and a log store run on the cluster; CloudWatch only for AWS infrastructure metrics | 7, 38a |
| Secrets | AWS Secrets Manager behind External Secrets Operator, so pods read plain Kubernetes Secrets; IAM roles for service accounts | 14, 16b |
| PostgreSQL | Amazon RDS for PostgreSQL (Aurora if needed later) | 15 |
| Network | VPC, private and public subnets, security groups | 16b |
| Kubernetes | Amazon EKS with EC2 worker nodes; kind or k3d locally first | 16a, 16b, 22 |
| Infrastructure as code | Terraform with the AWS provider, state in S3 | 16b |
| Redis | Amazon ElastiCache | 17, 24, 28 |
| Game server fleet | Agones on EKS (not Amazon GameLift, which runs only on AWS) | 18, 22 |
| Load balancing | Network Load Balancer for game traffic, Application Load Balancer for HTTP | 19 |
| Regions and DNS | ap-south-1 (Mumbai) first, ap-south-2 (Hyderabad) next; latency-based routing at a DNS host outside AWS (see Portability) | 23 |
| Voice relay | coturn on EC2 in each region; LiveKit on EKS | 30 |
| Push notifications | Firebase Cloud Messaging and Apple Push Notification service called directly through a notification adapter (not Amazon SNS) | 29, 36 |
| Event stream and analytics | NATS on EKS (Amazon MSK if Kafka is needed), raw events in S3, ClickHouse | 31 |
| Game assets | Amazon CloudFront in front of S3 | 32 |
| Backups and recovery | RDS automated snapshots, AWS Backup, cross-region S3 copies | 38 |
| Cost control | AWS Budgets, Cost Explorer, cost allocation tags, Savings Plans; Spot instances only for capacity that can be interrupted | 0, 21, 39 |

Fixed monthly costs to watch, because they run even with no players: each EKS cluster's control plane, NAT gateways, load balancers, and idle RDS and ElastiCache instances. This is why Kubernetes is learned on a local cluster first and the first AWS environment is kept small. Check current AWS pricing in Step 0.

## Portability

Goal 4: move to another provider quickly. Step 0 sets the target, for example stateless services moved within hours and the whole platform within a day, with at most a few minutes of data lost. The exit drill (Step 23a) measures it.

**What makes a move slow, and the answer to each**

| Layer | What locks you in | How the plan avoids it |
|-------|-------------------|------------------------|
| Application code | Cloud SDK calls spread through the code | Ports and adapters (already the project's Clean Architecture): storage, secrets, notifications and email sit behind interfaces, with one adapter per provider. A boundary test keeps cloud SDK imports inside adapters (Step 5). |
| Runtime | Provider-specific compute (Lambda, ECS, GameLift) | Everything runs as containers on standard Kubernetes; game servers on Agones, which runs on any Kubernetes cluster. |
| Kubernetes manifests | Provider annotations mixed into app manifests | One base for all providers plus a thin overlay per provider (Kustomize or Helm values): `local`, `aws`, and any future one. Standard APIs only: Gateway API, cert-manager, external-dns, External Secrets Operator. |
| Infrastructure | Terraform written directly against one provider | Terraform modules with provider-neutral inputs and outputs (`cluster`, `database`, `cache`, `object_store`, `dns`); each provider gets its own implementation of the same interface. |
| Data | Proprietary databases (DynamoDB, Aurora-only features, Cognito user pools) | Open engines only: PostgreSQL, Redis-compatible caches, NATS, ClickHouse, S3-compatible storage. Redis is treated as rebuildable, never the only copy. |
| Identity | A provider's login service that cannot export password hashes | The platform issues its own tokens (OIDC standard), and password hashes live in our PostgreSQL. |
| Data volume | Terabytes take days to copy, and egress is billed | Continuous PostgreSQL logical replication to the new provider before the switch, S3 sync for assets, an off-provider backup copy (Step 38). |
| DNS | Nameserver changes take up to two days to spread | DNS at a provider-neutral host with short TTLs, so switching is a record change. |
| Observability | Dashboards and alerts built only in CloudWatch | OpenTelemetry, Prometheus and Grafana move with the cluster. |
| CI/CD | Pipelines tied to one cloud | GitHub Actions builds images; Argo CD deploys from Git to whichever cluster is registered. |

**What it costs.** Running NATS, Agones and observability ourselves is more operations work than a provider's managed equivalent, and a few convenient services (GameLift, DynamoDB, Cognito, SQS, SNS, Lambda) are off the table. This is a deliberate trade for the ability to leave, and for learning the underlying systems (Goal 3).

**How it stays true.** CI runs the full stack on a local kind cluster with the same manifests on every change, which proves nothing depends on AWS. The exit drill (Step 23a) rebuilds staging on a second provider once per phase.

## Progress tracker

| Step | Status | Commit | Notes |
|------|--------|--------|-------|
| 0. Target architecture | Not started | | |

Add a row when a step starts. Status values: Not started, In progress, Done.

## Decision log

Record each significant decision: date, decision, alternatives considered, reason, and which assumption it depends on.

| Date | Decision | Alternatives | Reason |
|------|----------|--------------|--------|
| 2026-11-13 | Local default server port 3100 | Keep 3000 | Avoid collision with another local project; hosts set `PORT`. |
| 2026-11-14 | Node.js for platform services (accounts, social, chat, catalog, matchmaking API, leaderboards) | Go, Java/Kotlin, Elixir | I/O-bound work suits Node; same language as web and mobile clients; large ecosystem; a rewrite costs months for little gain. |
| 2026-11-14 | Node.js for authoritative game servers, pending Step 21 measurements | Rewrite in Go or Rust | Client prediction and server authority run the same rule code from `public/games/<game>/shared/`; a second-language server would duplicate rules and lose tested netcode. One local Riftball probe recorded p95 0.57 ms simulation per tick, so CPU cost must be measured (A1). |
| 2026-11-14 | Escape hatch for simulation cost: Rust compiled to WebAssembly for hot simulation code, shared by browser and server | Full server rewrite | Keeps one source of truth for game rules while reaching native speed. Used only if Step 21 shows simulation CPU is the cost driver after JavaScript optimizations. |
| 2026-11-14 | Use proven infrastructure: PostgreSQL, Redis, NATS (Kafka/Redpanda if needed), ClickHouse (later), LiveKit + coturn for voice, Kubernetes + Agones (later) for the game fleet, a CDN for assets | Build equivalents in-house | Each is a mature, purpose-built tool; building them would dominate the project (A3). |
| 2026-11-14 | Adopt TypeScript (strict), migrating gradually | Keep JavaScript with JSDoc and `tsc --checkJs` | Owner decision for long-term safety at platform scale and with more contributors. Toolchain set up in Step 6; modules migrate as they are touched, shared contracts first. |
| 2026-12-07 | Learn and run the operations stack on this project: Docker from Step 4a, local Kubernetes (kind or k3d) from Step 16a, Terraform and staged environments from Step 16b, continuous delivery in Step 22a, reliability practice in Step 38a | Stay on a managed platform (Render) throughout; move straight to a paid managed Kubernetes cluster | Owner goal to learn running a platform for millions end to end. Local clusters teach the same Kubernetes concepts at no cost; a paid cluster has a fixed monthly cost not justified at current load (A3). |
| 2026-12-07 | Production hosting on AWS, starting in ap-south-1 (Mumbai) | Stay on Render; Google Cloud; Azure; low-cost VPS providers | Owner choice. AWS has Indian regions (Mumbai, Hyderabad) and managed versions of the planned stack (EKS, RDS, ElastiCache, CloudFront). Running portable tools on its managed services keeps the skills transferable and lock-in low (A2, A3, A6). |
| 2026-12-07 | Portable by default: open-protocol services only, adapters for anything provider-specific, a local-cluster check in CI and a provider exit drill (Step 23a). This picks Agones over Amazon GameLift, our own tokens over Amazon Cognito, FCM and APNs over Amazon SNS, and DNS hosted outside AWS | Use AWS-native services freely and accept lock-in | Owner goal to switch providers quickly if needed. Costs more operations work, which also serves the learning goal (Goal 3). |

## Open questions

- Concurrent peak users target (affects Step 0 sizing; see A5).
- Monthly AWS budget limit (affects every paid step; see A3).
- When to move production from Render to AWS (decided in Step 0).
- Production Kubernetes on AWS: Amazon EKS or k3s on EC2 (decided in Step 16b with the cost model from Step 0).
- Portability target: how fast a full move must be, and how much data loss is acceptable (set in Step 0, measured in Step 23a).
- Which provider-neutral DNS host, and which second provider the exit drill uses (decided in Step 23a).
- Mobile app technology: wrapped web app or native shell (affects Step 36).
- Simulation language: stay in TypeScript or move hot simulation code to Rust/WebAssembly (decided by Step 21 load-test results).
- Unreliable transport server: Node, or a small Go gateway if Node's WebTransport support is not production-ready (decided in Step 12).
