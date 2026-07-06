# Internal Web Application — Infrastructure Design

Internal, **VPN-only** web app on AWS: a web frontend, an API, and background
orchestration (Apache Airflow / MWAA) connecting to internal and external data
sources.

## Contents

1. [Architecture](#1-architecture)
2. [Environments](#2-environments)
3. [CI/CD](#3-cicd)

---

## 1. Architecture

<img src="docs/images/architecture.svg?v=2" alt="AWS network architecture" width="100%" />

- **VPN-only, no public endpoint** — users reach the **internal ALB** through a VPN
  (AWS Client VPN or a WireGuard bastion). DNS via Route 53 / Cloudflare.
- **Private app subnets** — Frontend + API on **ECS Fargate / EC2** behind the ALB;
  **MWAA** for background / ETL. No public IPs.
- **Database subnet** — **RDS PostgreSQL** (Multi-AZ), `publicly_accessible = false`.
- **AWS services** — S3, ECR, Secrets Manager, CloudWatch reached via **NAT egress**
  (outbound SG allows 443); VPC endpoints optional.
- **External connectivity — 3 cases:** ① public / SaaS via **NAT**, ② on-prem via
  **VPN GW / Direct Connect**, ③ another cloud via **VPN / interconnect**.
- **Security** — least-privilege SG chain `user(VPN) → alb → app → rds`; private
  subnets are egress-only.

## 2. Environments

<img src="docs/images/environments.svg?v=2" alt="Environment topology" width="100%" />

- **One Terraform codebase** — `modules/` + `envs/{dev,staging,prod}`.
- **Three AWS accounts** — dev / staging / prod, fully isolated; each env folder
  assume-roles into its own account (own profile).
- **State per account** — one **S3 tfstate** bucket in each account (3 total).
- **Manual apply** — an engineer runs `plan` / `apply` after human review — no infra
  pipeline (infra changes are high blast-radius).
- **Sizing** — dev = single-AZ, desired count 1 (cost); prod = Multi-AZ, desired ≥ 2 (HA).

## 3. CI/CD

<img src="docs/images/cicd-pipeline.svg?v=2" alt="CI/CD pipeline" width="100%" />

- **Four GitHub Actions files** — `ci.yml` + `deploy-dev.yml` / `deploy-staging.yml`
  / `deploy-prod.yml`.
- **CI validates only** — lint · test · build · security scan on PR/push; **no ECR push**.
- **Each deploy = build → push ECR → trigger ECS** (register a new task definition →
  `update-service`). Image tag = **commit SHA** (dev/staging), **git tag** (prod).
- **Promote by merge** — `dev` → `staging` → `main`; create a **tag on `main`** to
  deploy production.
