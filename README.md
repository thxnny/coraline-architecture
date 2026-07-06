# Internal Web Application — Infrastructure Design

Internal, **VPN-only** web app on AWS: a web frontend, an API, and background
orchestration (Apache Airflow / MWAA) connecting to internal and external data
sources. This document covers the architecture, how environments are structured,
and how code ships — with the reasoning behind each decision.

## Contents

1. [Architecture](#1-architecture)
2. [Environments](#2-environments)
3. [CI/CD](#3-cicd)

---

## 1. Architecture

<img src="docs/images/architecture.svg?v=2" alt="AWS network architecture" width="100%" />

### Overview

Users reach the app **only through a VPN** — there is no public endpoint. Traffic
lands on an **internal ALB**, which routes to the **Frontend** and **API**
(ECS Fargate / EC2) in private subnets. **MWAA** runs background/ETL workflows.
State lives in **RDS PostgreSQL** in a dedicated database subnet. Everything
outbound is egress-only through NAT (public/AWS services) or the VPN gateway (on-prem).

### Key decisions

- **Internal-only, VPN access (no public endpoint).** It's an internal tool, so the
  ALB is `internal` and users enter via a VPN. Nothing is exposed to the internet —
  smaller attack surface, simpler than locking down a public endpoint.
- **No CloudFront / CDN.** A CDN buys edge caching, DDoS absorption, and edge WAF —
  none of which apply to a VPN-only internal app. TLS is terminated on the ALB (ACM).
- **Flexible VPN ingress — AWS Client VPN *or* a WireGuard bastion.** Client VPN is
  fully managed; a WireGuard EC2 bastion is cheaper and faster to run. Either drops
  the user inside the VPC to reach the internal ALB; pick per budget/ops preference.
- **ECS Fargate / EC2 for compute.** Managed containers — no cluster to patch. EC2
  launch type stays available if we need custom instances or cost tuning.
- **MWAA instead of self-hosted Airflow.** AWS runs the scheduler/workers/metadata DB;
  we just push DAGs to S3. Removes the biggest operational burden of Airflow.
- **RDS PostgreSQL (Multi-AZ) in a database subnet.** `publicly_accessible = false`,
  no internet route; only the app SG can reach it on 5432.
- **AWS services via NAT egress (VPC endpoints optional).** ECS reaches S3, ECR,
  Secrets Manager, and CloudWatch through the **NAT Gateway** with an outbound SG —
  no endpoints required.
- **Monitoring is CloudWatch-native.** App + ALB **logs**, **metrics** and dashboards
  (Container Insights for ECS/RDS), and **ALB target-group health checks** that drain
  and replace unhealthy tasks — one integrated stack, nothing extra to run.
  - *Alternative:* self-host an **open-source stack** (Prometheus + Grafana, Loki,
    ELK / OpenSearch) for richer dashboards and vendor portability — but that comes
    with a **management trade-off**
- **Alerting via SNS — email primary, chat optional.** CloudWatch alarms publish to an
  **SNS** topic that sends to **email** (the primary channel); **Slack / MS Teams** can
  be added optionally (via AWS Chatbot) without changing the alarms.
- **DNS via Route 53 or Cloudflare.** Depends on the provider already in use and cost;
  either resolves the internal hostname to the ALB's private IP.
- **External connectivity split into three cases:** ① **public / SaaS** via NAT →
  internet, ② **on-prem** via VPN GW / Direct Connect, ③ **another cloud** via
  VPN / cloud interconnect. Each has a different, explicit path.
- **Least-privilege security groups.** `user(VPN) → alb_sg → app_sg → rds_sg`, each
  hop allowing only the previous SG; private subnets are egress-only.

## 2. Environments

<img src="docs/images/environments.svg?v=2" alt="Environment topology" width="100%" />

### Overview

One Terraform codebase provisions **three isolated AWS accounts** (dev / staging /
prod). Each env is a thin folder that composes shared modules, keeps its own state,
and assume-roles into its own account.

### Key decisions

- **One codebase — `modules/` + `envs/{dev,staging,prod}`.** Modules are written once;
  each env folder just supplies variables. No copy-paste drift between environments.
- **Three separate AWS accounts.** Hard isolation of blast radius, billing, and IAM —
  a mistake in dev can't touch prod. Each env folder uses its own **profile** and
  assume-roles into its account.
- **State per account (one S3 tfstate bucket each).** State stays in the same account
  as the resources it describes — no shared/central state bucket to become a single
  point of access.
- **Manual apply after human review — no infra pipeline.** Infra changes are
  high-blast-radius and infrequent; an engineer runs `plan` → review → `apply`. A
  human reading the plan is safer than auto-applying network/IAM/data changes.
- **Per-environment sizing.** Dev = single-AZ, **desired count = 1** to reduce cost;
  prod = Multi-AZ, **desired count ≥ 2** for availability. Same code, different vars.

## 3. CI/CD

<img src="docs/images/cicd-pipeline.svg?v=2" alt="CI/CD pipeline" width="100%" />

### Overview

Four small GitHub Actions files: one **CI** (validation) and three **per-env deploys**.
Code is promoted by branch — `dev` → `staging` → `main` — and production ships from a
**git tag on `main`**.

### Key decisions

- **Four small workflow files** (`ci.yml`, `deploy-dev.yml`, `deploy-staging.yml`,
  `deploy-prod.yml`). Each is short and single-purpose, so a reviewer sees exactly
  what a given trigger does at a glance.
- **CI validates only — no ECR push.** On a PR/push, CI runs lint · test · build ·
  security scan to prove the code is good. It publishes **nothing** — building an
  image and pushing it is a delivery step, not an integration step.
- **Build & push to ECR only on deploy (merge), never on an open PR.** Avoids
  wasteful builds and keeps ECR clean of throwaway PR images.
- **Each deploy = build → push ECR → trigger ECS.** "Trigger ECS" registers a new
  **task definition** with the new image tag and calls `update-service` — ECS pulls
  the image and rolling-replaces the tasks. Rollback = re-point to the previous
  task-def revision (revisions are retained).
- **Image tag strategy — commit SHA for dev/staging, git tag for prod.** SHAs give
  precise traceability per merge; the prod tag (`vX.Y.Z`) is a named, revertible
  release marker.
- **Branch-based promotion.** Merge `dev` → `staging` → `main`, then create a **tag on
  `main`** to deploy production — a clear, reviewable path with a human gate before prod.
