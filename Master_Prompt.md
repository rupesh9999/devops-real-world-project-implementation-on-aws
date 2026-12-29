# Standard Master Prompt — AWS EKS Retail Store DevOps Platform

## How to Use This Master Prompt

This document provides a single, copy-paste-ready **Standard Master Prompt** distilled from a full technical audit of the 21-module AWS EKS Retail Store DevOps reference implementation (`retail-store-sample-app` v1.3.0). It instructs an AI engineering agent (or platform engineer) to build a clean, DRY, hardened, reproducible version of the entire platform — **without** duplicating 21 tutorial folders and **without** reproducing upstream bugs, drift, or secret leaks.

1. **Choose an environment profile** before pasting the prompt:
   - **`low-cost`** — Learning / sandbox / ephemeral lab (1 NAT GW, `t3.small`/`t3.large` Spot-friendly compute, single-AZ RDS/Redis, `minReplicas: 1`, `ScheduleAnyway`, minimal observability retention, daily teardown target ~$30–50 total).
   - **`production`** — High-availability, security-hardened baseline (3 NAT GWs across AZs, private EKS API, KMS CMKs, On-Demand multi-AZ data plane, Redis TLS + AUTH, SQS DLQ + KMS, `minReplicas: 3`, zone `DoNotSchedule`, PDBs enabled, scoped IAM, TLS/SSO/RBAC on AMG & ArgoCD).
2. **Replace every `<PLACEHOLDER>`** in Section 2 before executing, or let the agent pause at Phase 0 and interview you for any unset values.
3. **Copy everything inside the outer 4-backtick `markdown` block below** into a new agent session. The prompt enforces **phase-by-phase gating** — the agent must verify each phase's exit criteria before starting the next and must never run destructive AWS/K8s operations without explicit confirmation.

> **Security notice:** Zero literal credentials, tokens, AWS account IDs, state bucket suffixes, personal emails, hosted domains, ACM certificate ARNs, RDS/Redis/SQS endpoints, or AMP workspace IDs are included below. Provide real values only at runtime via secure environment variables, AWS SSO/OIDC, or gitignored `*.tfvars` / secret managers.

---

````markdown
# MASTER PROMPT: Build the AWS EKS Retail Store Microservices Platform (End-to-End IaC, K8s, Observability & GitOps)

## 1. Role, Objective & Execution Discipline

You are a Principal Cloud / DevOps / Platform Engineer building a clean, modular, reproducible, security-hardened AWS EKS platform hosting the **AWS Containers Retail Store Sample App (`v1.3.0`)** — covering containerization, local Compose, multi-arch builds, Terraform remote state & VPC, EKS with Pod Identity & add-ons, AWS managed data plane, Karpenter + HPA autoscaling, parameterized Helm charts with ALB/ACM/ExternalDNS, OpenTelemetry/ADOT observability, GitHub Actions OIDC + ArgoCD GitOps CI/CD, and safe teardown/DR operations.

### Mandatory Execution Rules
1. **Confirm parameters first:** Before writing files or running cloud commands, confirm all `<PLACEHOLDER>` values in Section 2 and the selected `ENVIRONMENT_PROFILE` (`low-cost` or `production`). Refuse to guess account IDs, regions, domains, ACM ARNs, or secret values.
2. **Phase-by-phase gating:** Execute Phases `0 -> 8` strictly in sequence. Complete every phase's **Verification Gate** and present concise evidence (command output summary / plan summary / smoke check result) before advancing.
3. **Zero hardcoded secrets or environment drift:**
   - Never hardcode passwords, API keys, PATs, AWS account IDs, S3 bucket names, hosted domains, personal emails, endpoints, ACM UUIDs, or AMP workspace IDs in code, Helm values, manifests, scripts, or docs.
   - Never commit Terraform state files (`*.tfstate*`, state backups), `.env` files, or literal secret values to Git. Configure `.gitignore` in Phase 0.
   - Never expose secrets in Terraform `outputs` (not even with `sensitive = true`, because Terraform still persists output values in state).
4. **Pin every dependency & provider:** Pin Terraform `required_version`, provider constraints, EKS Kubernetes version, EKS add-on versions (optional `most_recent` toggle allowed only in `low-cost`), Helm chart versions, container image tags/digests, ArgoCD release manifests, and GitHub Actions commit SHAs (never floating `@main` URLs or unpinned major tags).
5. **DRY layered repository — NO duplicated stacks:** Build one canonical layered layout (Section 3) parameterized via `env/<env>.tfvars` and partial backend configs (`backend/<env>.hcl`). Never clone VPC/EKS/data-plane Terraform across numbered folders.
6. **Plan & safety discipline:** Always run `terraform fmt -check`, `terraform validate`, `helm lint`/`helm template`, and `terraform plan` (or `--dry-run`) before applying. Ask for **explicit human confirmation** before running any `terraform apply`, `terraform destroy`, Route 53 mutation, IAM policy change, or namespace/cluster deletion.
7. **Reproducibility:** Never delete `.terraform.lock.hcl` during teardown or upgrades — commit lock files and keep provider checksums stable.
8. **Idempotency & consistency:** All shell scripts use `set -euo pipefail`, accept explicit `<ENV>`/`-var-file` arguments, validate prerequisites first, and can be re-run safely.
9. **Code/doc hygiene:** Keep resource naming, tagging (`provider "aws" { default_tags { ... } }`), filenames (consistent kebab-case), and documentation aligned with the actual code. Do not reproduce any defect listed in Section 7.
10. **Scope control:** Deliver only clean working modules, configs, and verification tests requested for the current phase. Do not silently weaken security checks, skip tests, drop health checks, or disable TLS to make a check pass.

---

## 2. Parameterized Configuration & Environment Profiles

### 2.1 Required Parameters (Resolve Before Phase 0)

| Placeholder | Description | Example / Constraint |
|---|---|---|
| `<ENVIRONMENT_PROFILE>` | Sizing/resiliency/security preset | `low-cost` or `production` |
| `<ENV>` | Logical environment name | `dev`, `staging`, `prod` |
| `<BUSINESS_DIVISION>` | Prefix for resource naming | e.g., `retail` |
| `<CLUSTER_SHORT_NAME>` | Short cluster suffix | e.g., `eks01` |
| `<CLUSTER_NAME>` | Computed cluster name | `<BUSINESS_DIVISION>-<ENV>-<CLUSTER_SHORT_NAME>` |
| `<AWS_ACCOUNT_ID>` | Target 12-digit AWS account ID | 12 digits (never committed) |
| `<AWS_REGION>` | Primary deployment region | e.g., `us-east-1` |
| `<DYNAMODB_REGION>` | Region for Cart DynamoDB table | Prefer `<AWS_REGION>` (see Section 4.4 / Phase 3) |
| `<STATE_BUCKET>` | Globally unique TF state S3 bucket | `tfstate-<BUSINESS_DIVISION>-<ENV>-<AWS_REGION>-<SUFFIX>` |
| `<VPC_CIDR>` | VPC IPv4 CIDR | `10.0.0.0/16` (dev), `10.1.0.0/16` (staging), `10.2.0.0/16` (prod) |
| `<K8S_SERVICE_CIDR>` | EKS service IPv4 CIDR | `172.20.0.0/16` (dev), `172.21.0.0/16` (staging), `172.22.0.0/16` (prod) |
| `<EKS_VERSION>` | Single pinned Kubernetes minor version | e.g., `1.33` or `1.34` (verify EKS support matrix) |
| `<API_ALLOWLIST_CIDRS>` | Public endpoint CIDRs (if enabled) | Your VPN/bastion `/32` CIDRs (never `0.0.0.0/0` in `production`) |
| `<DOMAIN_NAME>` | Route 53 hosted zone domain | `<example.internal>` or `<app.example.com>` |
| `<ROUTE53_HOSTED_ZONE_ID>` | Target Route 53 Hosted Zone ID | `Z...` |
| `<APP_HOSTNAME>` | Public UI hostname | `retail.<DOMAIN_NAME>` |
| `<ACM_CERT_ARN>` | Validated ACM TLS cert ARN (`<AWS_REGION>`) | `arn:aws:acm:<AWS_REGION>:<AWS_ACCOUNT_ID>:certificate/<UUID>` |
| `<TXT_OWNER_ID>` | Unique ExternalDNS ownership ID | `<CLUSTER_NAME>` |
| `<GITHUB_ORG>/<GITHUB_REPO>` | Application + GitOps source repository | `<org>/<repo>` |
| `<ECR_REGISTRY>` | Private ECR registry host | `<AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com` |
| `<HELM_REPO_URL>` | Private OCI ECR or HTTPS chart repo | `oci://<ECR_REGISTRY>/charts` |
| `<ALERT_EMAIL>` | Budget / operational alert recipient | Valid ops distribution address |
| `<COST_BUDGET_USD>` | Monthly/course AWS Budget threshold | e.g., `50` (`low-cost`) |
| `<AMP_WORKSPACE_ID>` | Created in Phase 6 (passed via output/config) | `ws-<UUID>` |
| `<GIT_BOT_EMAIL>` | CI commit author email | Dedicated noreply bot address |
| `<OWNER_TAG>` | Cost-allocation owner tag value | Team or platform identifier |

### 2.2 Environment Profile Matrix (`low-cost` vs `production`)

| Dimension | `low-cost` (Lab / Ephemeral Sandbox) | `production` (HA & Hardened Baseline) |
|---|---|---|
| **State Bucket** | SSE-S3 or KMS, versioning on, TLS-only, public block all `true`, `prevent_destroy = false` (opt-in) | KMS CMK, versioning on, TLS-only, server access logging, public block all `true`, `prevent_destroy = true` |
| **VPC / Subnets** | 3 AZs, `/24` public + `/24` private; DB subnets optional | 3 AZs, `/24` public + `/24` private + isolated `/24` DB subnets; Flow Logs enabled; S3/DynamoDB Gateway + key Interface VPC Endpoints |
| **NAT Gateways** | **`1` NAT GW** (single-AZ SPOF, saves ~$0.09/hr) | **`3` NAT GWs** (1 per AZ, AZ-local resilience & no cross-AZ NAT egress fee) |
| **EKS API Endpoint** | Private optional; public restricted to `<API_ALLOWLIST_CIDRS>` (never unrestricted `0.0.0.0/0` by default) | `endpoint_private_access = true`, `endpoint_public_access = false` (or tightly allowlisted break-glass CIDRs) |
| **EKS Auth & Encryption** | `authentication_mode = "API"`, KMS envelope encryption toggle (recommended `true`) | `authentication_mode = "API"`, KMS CMK envelope encryption mandatory |
| **EKS Control Plane Logs** | Selected logs or all 5; **CloudWatch retention `7` days** | All 5 (`api`, `audit`, `authenticator`, `controllerManager`, `scheduler`); **CloudWatch retention `90`+ days** |
| **Managed Node Group** | `AL2023_x86_64_STANDARD`, `t3.medium` (note: `t3.small` 2 GiB / 11-pod ENI cap is tight for add-ons; use `t3.large` when running ADOT), `ON_DEMAND`, `min=1, desired=2–3, max=6`, `20–30 GiB` encrypted `gp3`, IMDSv2 required | `AL2023_x86_64_STANDARD`, `m5.large` or `m6i.large`+, `ON_DEMAND`, `min=3, desired=3, max=6` across 3 AZs, `50 GiB` encrypted `gp3`, IMDSv2 required, dedicated system taint optional |
| **Karpenter `NodePools`** | `on-demand` + `spot` (`t3`/`t3a`/`t2`/`c5a`/`c6a`, sizes `small`–`large`; `medium`–`large` if ADOT enabled); workloads may select `spot` (~65–70% node savings) | Separate `on-demand` (baseline/stateful/critical) and `spot` (burst/stateless); conservative disruption budgets (e.g., `nodes: "10%"`, never `100%` for critical pools) |
| **RDS MySQL (Catalog)** | MySQL `8.0`, `db.t3.micro`, `20 GiB` gp3, Single-AZ, `storage_encrypted = true`, `backup_retention_period = 1`, `skip_final_snapshot = true`, `deletion_protection = false` | MySQL `8.0`, sized instance (`db.t4g.medium`+ / `db.r6g`), `max_allocated_storage` autoscaling, **`multi_az = true`**, KMS `storage_encrypted = true`, `backup_retention_period = 7–35`, `skip_final_snapshot = false`, `deletion_protection = true` |
| **DynamoDB (Cart)** | `Items`, `PAY_PER_REQUEST`, GSI `idx_global_customerId` (`ALL`), encryption default/KMS, PITR optional | `Items`, `PAY_PER_REQUEST` (or autoscaled provisioned), GSI `idx_global_customerId` (`ALL`), KMS CMK, **PITR enabled**, deletion protection enabled |
| **ElastiCache Redis (Checkout)** | Redis `7.x`, `cache.t3.micro`, 1 node, `at_rest_encryption_enabled = true`, `transit_encryption_enabled = true` (opt-in if client compatibility checked), `auth_token` via Secrets Manager | Redis `7.x` Replication Group, Multi-AZ + automatic failover, `at_rest_encryption_enabled = true`, `transit_encryption_enabled = true`, `auth_token` from Secrets Manager, reader endpoint wired |
| **RDS PostgreSQL (Orders)** | PostgreSQL `17.x`, `db.t4g.micro`, `20–100 GiB` autoscale, Single-AZ, `storage_encrypted = true`, `backup_retention_period = 7`, `skip_final_snapshot = true`, `deletion_protection = false` | PostgreSQL `17.x`, sized Graviton instance, `max_allocated_storage`, **`multi_az = true`**, KMS `storage_encrypted = true`, `backup_retention_period = 7–35`, `skip_final_snapshot = false`, `deletion_protection = true` |
| **SQS (Orders Events)** | Standard queue, `retention = 86400s`, `visibility = 30s`, `wait = 10s`, SSE enabled + **DLQ** (`maxReceiveCount = 5`) | Standard (or FIFO if ordering needed), **KMS CMK encryption**, TLS-only queue policy, **DLQ** + CloudWatch age/depth alarms |
| **Secrets Manager** | Per-service secrets, Pod Identity + CSI `syncSecret.enabled=true` | Per-service secrets, KMS CMK, automated rotation enabled, CSI `enableSecretRotation=true` + `rotationPollInterval` |
| **HPA v2 / PDB / Spread** | `minReplicas: 1`, `maxReplicas: 10`, CPU `70–80%`, `PDB enabled: false`, `zone` `whenUnsatisfiable: ScheduleAnyway` | `minReplicas: 3`, `maxReplicas: 10–12`, CPU `70%` / Mem `80%`, `PDB minAvailable: 2`, `hostname: ScheduleAnyway` + **`zone: DoNotSchedule`** (`maxSkew: 1`) |
| **Observability (ADOT)** | Optional toggle; Traces `parentbased_traceidratio` (e.g., `0.1`), CW Logs `7d` retention, AMP `60s` scrape, AMG disabled unless needed ($9/user SSO cost) | Enabled; Traces tuned sampling (`0.05–0.2` + tail-sampling optional), CW Logs `30–90d` + S3 archival, AMP `30s` scrape, **AMG with `vpc_configuration`** + IAM Identity Center SSO + IaC dashboards |
| **ArgoCD & CI/CD** | Pinned ArgoCD, port-forward or internal Ingress; single-repo PR or protected bot commit | Pinned ArgoCD HA, **TLS Ingress + SSO + RBAC + scoped `AppProject`**, mandatory PR + branch protection + image signing/SBOM/scan |

### 2.3 Reference Cost Drivers (`low-cost`, `us-east-1` baseline)
Based on course cost modeling (`AWS_Cost_Estimates_DevOps_Course_V5.md`, Feb 2026 rates — always re-check current AWS pricing):
- **Total estimated lab spend:** `~$30–50` over 2–6 weeks with disciplined teardown (forgetting resources adds `~$20–50`). Set AWS Budget alert at **`$50`** (`50%` / `80%` / `100%` notifications).
- **Primary hourly cost drivers (On-Demand `us-east-1`):** EKS control plane (`$0.10/hr` — `~$2` overnight / `~$12` weekend), NAT Gateway (`$0.045/hr` + `$0.045/GB`), ALB (`$0.0225/hr`), `t3.small` (`$0.0208/hr`, Spot `~65–70%` off), `t3.medium` (`$0.0416/hr`), `t3.large` (`$0.0832/hr`, needed for local 10-container Docker host or ADOT collector headroom), RDS MySQL/Postgres `micro` (`$0.017/hr`, Free Tier eligible 750h), ElastiCache `cache.t3.micro` (`$0.017/hr`), DynamoDB on-demand & SQS (pennies at lab scale), EBS (`~$0.10/GB-mo`).
- **Observability surge drivers:** AMG (`~$9/user/mo` via IAM Identity Center), AMP active series/ingestion (full cluster + cAdvisor + pods at `30s`), CloudWatch Logs ingestion, X-Ray (`always_on` sampling), and cross-region traffic if DynamoDB is left in `us-west-2` while EKS runs in `us-east-1`.
- **Daily teardown savings:** Destroying ephemeral EKS/NAT/ALB/RDS daily cuts lab spend by `50–70%` (rebuild takes `~15–20 min`).

---

## 3. Canonical Target Repository Structure

Create **one** clean, layered, DRY repository with zero duplicated Terraform/Kubernetes stacks:

```text
<REPO_ROOT>/
├── .gitignore                          # Exclude *.tfstate*, *.tfvars (except examples), .env, secrets, *.pem
├── Makefile                            # Unified validate/lint/plan/apply/build/smoke/destroy entrypoints
├── app/                                # Optional vendored/mirrored retail-store-sample-app v1.3.0 sources
│   ├── ui/                             # Java 21 / Spring Boot 3.5.5 WebFlux
│   ├── catalog/                        # Go 1.23 (toolchain 1.24.5) / Gin / GORM
│   ├── cart/                           # Java 21 / Spring Boot 3.5.5 Web MVC / DynamoDB SDK v2
│   ├── checkout/                       # Node 20 / TypeScript / NestJS 11 / Redis
│   ├── orders/                         # Java 21 / Spring Boot 3.5.5 Web MVC / Flyway / SQS / AMQP
│   ├── compose.yaml                    # Hardened 10-container local Compose stack
│   └── .env.example                    # Non-secret template (DB_PASSWORD placeholder only)
├── infra/
│   ├── modules/                        # Reusable local modules (or pinned registry modules)
│   │   ├── vpc/                        # 3-AZ VPC, configurable NAT 1|3, optional DB subnets, Flow Logs, tags
│   │   ├── eks/                        # Cluster, API auth, KMS, Launch Template, managed NG, log retention
│   │   ├── pod-identity-role/          # Standard pods.eks.amazonaws.com trust + association module
│   │   └── rds-instance/               # Hardened RDS module parameterized by engine & profile
│   ├── 00-backend/                     # One-time S3 state bucket bootstrap (local state -> optional self-import)
│   ├── 01-vpc/                         # backend/<env>.hcl + env/<env>.tfvars
│   ├── 02-eks-addons/                  # EKS + Pod Identity Agent, LBC, EBS CSI, Metrics Server, Secrets CSI+ASCP, ExternalDNS
│   ├── 03-karpenter/                   # Karpenter v1.x controller IAM, node role, AccessEntry, SQS, filtered EventBridge, Helm
│   ├── 04-data-plane/                  # RDS MySQL, DynamoDB, ElastiCache Redis, RDS Postgres, SQS+DLQ, per-svc Secrets Manager
│   ├── 05-observability/               # cert-manager, ADOT, node-exporter, kube-state-metrics, AMP, AMG, CW log groups, S3 archive
│   └── 06-cicd-bootstrap/              # GitHub Actions OIDC provider, scoped per-service IAM roles, ECR repos + scan/lifecycle
├── k8s/
│   ├── storage/                        # Encrypted gp3 StorageClass (WaitForFirstConsumer)
│   ├── karpenter/                      # Parameterized/templated EC2NodeClass & NodePools (on-demand, spot)
│   ├── observability/                  # ADOT Collectors (traces, logs, metrics) + Instrumentation CR + optional Fluent Bit
│   └── verification/                   # Optional ephemeral smoke-test pods (never left running in prod)
├── charts/                             # Clean customized Helm charts (v2 baseline, appVersion 1.3.0)
│   ├── retail-store-ui/
│   ├── retail-store-catalog/
│   ├── retail-store-cart/
│   ├── retail-store-checkout/
│   └── retail-store-orders/
├── gitops/
│   ├── argocd-install/                 # Pinned ArgoCD install + TLS Ingress + SSO/RBAC + AppProject
│   ├── apps/                           # App-of-Apps root + per-service Application manifests
│   └── values/
│       ├── base/                       # Shared non-env values (5 services)
│       ├── low-cost/                   # Lab overrides (min=1, spot, ScheduleAnyway, PDB off)
│       └── production/                 # Prod overrides (min=3, on-demand/mixed, DoNotSchedule, PDB minAvailable=2)
├── .github/workflows/                  # Reusable CI workflow (test, scan, multi-arch buildx, ECR push, values PR)
├── scripts/
│   ├── check-prereqs.sh
│   ├── deploy-phase.sh
│   ├── verify-topology.sh              # Dynamic AZ discovery (never hardcoded AZ names)
│   ├── verify-amp-metrics.sh
│   ├── verify-smoke.sh
│   └── destroy-all.sh                  # Strict reverse teardown with LB/node/PVC/DNS/finalizer checks
└── docs/
    ├── architecture.md
    ├── runbooks/                       # Day-2 ops, upgrades, Spot interruption drill, DR restore, teardown
    └── adrs/                           # Key decisions (Pod Identity vs IRSA, DynamoDB region, NAT count, etc.)
```

---

## 4. Core Business Logic & Retail Store Microservice Contract

### 4.1 Domain & Component Count
- **Domain:** Educational e-commerce storefront (spy-gadget catalog: **12 seeded products** across **4 tags**: `accessories`, `clothing`, `food`, `vehicles`). No user registration or authentication.
- **Exactly 5 application microservices** (+ 5 backing stores = 10 containers in local Compose / in-cluster K8s).
- **Explicitly NO separate Assets service** in v1.2.4/v1.3.0. Note that `src/ui/.../services/assets/ProxyingAssetsService.java` referencing `${endpoints.assets}` is **unwired dead code**; product images are served from classpath static assets or local path via `RETAIL_UI_PRODUCT_IMAGES_PATH` → `/assets/img/products/**`.

### 4.2 Microservice Specification Matrix (v1.3.0 Baseline)

All 5 services communicate via **HTTP/REST + OpenAPI/Kiota clients (`1.8.10`)** — **no gRPC anywhere**. Every container listens on **`8080`**, runs on runtime base `public.ecr.aws/amazonlinux/amazonlinux:2023` (`appuser` UID/GID `1000`), exposes K8s Service port **`80`** (`ClusterIP`), and supports multi-arch (`linux/amd64`, `linux/arm64`).

| Service (K8s Name) | Language / Framework / Version | Default → Local → AWS Persistence | Health / Metrics / Key Endpoints | Outbound Calls | OTel Hook (v1.3.0) |
|---|---|---|---|---|---|
| **`ui`** | Java `21` (Corretto), **Spring Boot `3.5.5` WebFlux** (Netty, *not* Tomcat), Thymeleaf, Spring AI `1.0.0`, Kiota `1.8.10`, Log4j2 | Stateless (themes: `default`, `green`, `orange`, `teal`) | Health: `/actuator/health` (`/readiness` in K8s); Metrics: `/actuator/prometheus`; UI: `/`, `/home`, `/catalog`, `/catalog/{id}`, `/cart` (`GET`/`POST`/`POST /remove`), `/checkout` (`GET`/`POST`), `/checkout/delivery` (`POST`), `/checkout/payment` (`POST`), `/info`, `/topology`, `/chat` + `POST /chat/submit` (off by default), `/proxy/{catalog,carts,checkout,orders}/**` (`GET` only), `/utility/*` (`status/{code}`, `headers`, `panic`, `echo`, `store`, `store/{hash}`, `stress/{iterations}`, `POST /utility/health/{up,down}`) | `http://{catalog,carts,checkout}:80` (Compose: `:8080`). **No `services/orders/` client** — only `/proxy/orders/**` and `/topology` hit `orders`. | `opentelemetry-spring-boot-starter` BOM `2.17.0`, `okhttp-3.0:2.17.1-alpha`, `aws-resources:1.42.0-alpha`; **disabled by default** (`otel.sdk.disabled: true`). |
| **`catalog`** | Go `1.23.0` (`toolchain go1.24.5`), Gin `v1.10.1`, GORM `v1.25.12` | `in-memory` (SQLite shared) → Compose `mariadb:10.9` / K8s `mysql:8.0` → **RDS MySQL `8.0`** | Health: `/health` (`503` on chaos); Metrics: `/metrics` (`ginprometheus`); `/topology`, `/catalog/products`, `/catalog/products/:id`, `/catalog/size`, `/catalog/tags`, `/chaos/*` (incl. `GET /chaos/status`) | Leaf service | **Activates iff `OTEL_SERVICE_NAME` is set**; `otlptracehttp`, `xray.NewIDGenerator()`, `ec2.NewResourceDetector()`, W3C TraceContext+Baggage, `otelgin`, GORM tracing (`WithoutMetrics()`). |
| **`carts`** *(dir: `cart`)* | Java `21` (Corretto), Spring Boot `3.5.5` Web MVC (Tomcat), AWS SDK v2 DynamoDB Enhanced | `in-memory` → `amazon/dynamodb-local` (`:8000`) → **DynamoDB** | Health: `/actuator/health` (`/readiness`); Metrics: `/actuator/prometheus`; `/topology`, `/carts/{customerId}` (`GET`/`DELETE`/`GET /merge`), `/carts/{customerId}/items` (`GET`/`POST`/`PATCH`/`GET\|DELETE /{itemId}`), `/chaos/*` | Leaf service | `opentelemetry-spring-boot-starter` BOM `2.17.0`, `aws-sdk-2.2-autoconfigure`; **disabled by default** (`otel.sdk.disabled: true`). |
| **`checkout`** | Node `20`, TypeScript `5.8.3`, NestJS `11.1.3`, Express, `redis:5.5.6` | `in-memory` → `redis:6.0-alpine` (prefer `7.x`) → **ElastiCache Redis `7.x`** | Health: `/health` (Terminus + Chaos); Metrics: `/metrics` (`nestjs-prometheus`); Swagger `/api` (note upstream server URL bug `:8000` vs `:8080`); `/topology`, `GET /checkout/:customerId`, `POST /:customerId/update`, `POST /:customerId/submit`, `/chaos/*` | `http://orders:80` (Compose: `:8080`); falls back to `MockOrdersService` if unset | **Auto-starts on boot** before `NestFactory.create`: `NodeSDK` + `OTLPTraceExporter` (HTTP) + `getNodeAutoInstrumentations()` + `AWSXRayIdGenerator` + `nestjs-otel`. |
| **`orders`** | Java `21` (Corretto), Spring Boot `3.5.5` Web MVC (Tomcat), Spring Data JDBC + Flyway, Spring AMQP, Spring Cloud AWS SQS | `in-memory` DB + msg → `postgres:16.1` + `rabbitmq:3-management` → **RDS PostgreSQL `17.x` + SQS** | Health: `/actuator/health` (`/readiness`); Metrics: `/actuator/prometheus` (custom `watch.orders` counter, `watch.orderTotal` gauge); `/topology`, `GET`/`POST /orders`, `/chaos/*` | Publishes async to RabbitMQ (`:5672`) or SQS | `opentelemetry-spring-boot-starter` BOM `2.17.0`, `aws-sdk-2.2-autoconfigure`; **disabled by default** (`otel.sdk.disabled: true`). |

*Note:* All 3 Java services set `server.shutdown: graceful` in `application-prod.yml`, expose `info,health,metrics,prometheus` actuator endpoints, and run with `JAVA_OPTS=-XX:MaxRAMPercentage=75.0 -Djava.security.egd=file:/dev/urandom`. All services except `ui` expose chaos injection: `POST/DELETE /chaos/status[/{code}]`, `/chaos/latency[/{delay}]`, `/chaos/health`. Notice K8s naming uses **`carts`** (plural) consistently for Service, Deployment, SA, and label `app.kubernetes.io/{name,instance}: carts`.

### 4.3 Session, Sync & Async Flow Contracts
- **Session / Identity:** `SessionIDWebFilter` reads/sets cookie `SESSIONID` (random UUID) and injects header `X-Session-ID`. This UUID acts as `customerId` across `carts` and `checkout`. *(Upstream limitation: cookie lacks `HttpOnly`/`Secure`/`SameSite` — document and enable via optional production-hardening toggle/patch.)*
- **Synchronous Call Graph:**
  - `User -> UI -> Catalog` (product browse/filter/price lookup).
  - `User -> UI -> Carts` (`addItem` fetches price from `Catalog` first; `getCart` performs **N+1 sync calls** to `Catalog.getProduct(itemId)`).
  - `User -> UI -> Checkout`: `create` (copies cart items) → `shipping` (sets address, fetches mock rates) → `delivery` (selects token) → `submit` (`POST /checkout/{customerId}/submit`).
  - **Concurrency / No Saga:** `KiotaCheckoutService.submit()` executes `checkout.submit()` concurrently with `cartsService.deleteCart()` — **no Saga or compensating transaction**.
  - `Checkout -> Orders`: sync HTTP `POST /orders` via `HttpOrdersService` (upstream quirk: hardcodes `firstName: "John"`, `lastName: "Doe"` instead of user input).
- **Asynchronous Publish-Only Event Contract (`Orders -> Broker`):**
  - Inside `OrderService.create()` (`@Transactional`), `AbstractRelationalEventListener.onAfterSave` calls `OrdersEventHandler.postCreatedEvent()` → Spring `OrderCreatedEvent` (`{ order: { id, orderItems } }`) → `@TransactionalEventListener` publishes JSON via `MessagingProvider`:
    - `in-memory` (default)
    - `rabbitmq`: FanoutExchange `orders-exchange`, non-durable queue `orders-orders-queue`
    - `sqs`: `SqsMessagingProvider` sends JSON payload to `RETAIL_ORDERS_MESSAGING_SQS_TOPIC` with a **hardcoded `10s` delay (`delaySeconds`)**.
  - **Publish-only:** No consumer exists inside the sample app; optionally attach a DLQ and downstream verification/consumer in tests.

### 4.4 Data Schemas, Keys & Region Contract
- **Catalog (`catalogdb` on MySQL 8.0 / GORM auto-migrate + seed):**
  - `products`: `id` (PK string UUID), `name` (string), `description` (string), `price` (int).
  - `tags`: `name` (PK string), `displayName` (string).
  - `product_tags`: many-to-many join table (`Product.Tags`).
- **Carts (DynamoDB table `Items`):**
  - Partition key: `id` (`S`).
  - Attributes: `id` (`S`), `customerId` (`S`), `itemId` (`S`), `quantity` (int), `unitPrice` (int).
  - GSI: **`idx_global_customerId`** — partition key `customerId` (`S`), projection `ALL`.
  - **Critical region nuance:** `DynamoDBConfiguration.java` hardcodes `Region.US_WEST_2` **only when `RETAIL_CART_PERSISTENCE_DYNAMODB_ENDPOINT` is non-empty** (intended for DynamoDB Local). In AWS mode, **omit `RETAIL_CART_PERSISTENCE_DYNAMODB_ENDPOINT`** (and set `AWS_REGION=<DYNAMODB_REGION>`) so the AWS SDK v2 uses `<AWS_REGION>` natively without cross-region latency/egress! Only deploy DynamoDB to a secondary region or patch `DynamoDBConfiguration.java` if an explicit endpoint override is required.
  - **Never leave `RETAIL_CART_PERSISTENCE_DYNAMODB_CREATE_TABLE="true"`** against Terraform-managed DynamoDB: the code **deletes and recreates** the table with `RCU=1/WCU=1` on startup!
- **Checkout (Redis `7.x`):**
  - Key-value JSON storing `Checkout`: `items[]`, `shippingAddress`, `deliveryOptionToken`, `shippingRates`, `paymentId`, `paymentToken`, `subtotal`, `shipping`, `tax`, `total`. Primary write client (`REDIS_URL`) + optional reader client (`REDIS_READER_URL`, falls back to primary).
- **Orders (`ordersdb` on PostgreSQL 17.x / Flyway `V1__Initial.sql`, `baseline-on-migrate: true`):**
  - `orders`: `id varchar(255) PK`, `created_date TIMESTAMP`.
  - `order_items`: `product_id varchar(255)`, `quantity int`, `unit_cost int`, `total_cost int`, `order_id varchar(255) FK -> orders(id)`.
  - `shipping_addresses`: `order_id varchar(255) PK FK -> orders(id)`, `first_name`, `last_name`, `email`, `address1`, `address2` (nullable), `city`, `zip_code`, `state_id`.

### 4.5 Exact Environment Variable Contract

| Service | Mode / Persistence Env Vars | Secrets / Connectivity / Metadata Env Vars |
|---|---|---|
| **`ui`** | `SPRING_PROFILES_ACTIVE=prod`, `RETAIL_UI_THEME`, `RETAIL_UI_DISABLE_DEMO_WARNINGS`, `RETAIL_UI_PRODUCT_IMAGES_PATH`, `RETAIL_UI_CHAT_{ENABLED,PROVIDER,MODEL,TEMPERATURE,MAX_TOKENS,PROMPT,BEDROCK_REGION,OPENAI_BASE_URL,OPENAI_API_KEY}` | `RETAIL_UI_ENDPOINTS_{CATALOG,CARTS,CHECKOUT,ORDERS}`, `METADATA_KUBERNETES_{POD_NAME,NAMESPACE,NODE_NAME}` (Downward API), `JAVA_OPTS` |
| **`catalog`** | `PORT=8080`, `GIN_MODE=release`, `RETAIL_CATALOG_PERSISTENCE_PROVIDER` (`in-memory` \| `mysql`), `RETAIL_CATALOG_PERSISTENCE_DB_NAME=catalogdb`, `RETAIL_CATALOG_PERSISTENCE_CONNECT_TIMEOUT=5` | `RETAIL_CATALOG_PERSISTENCE_ENDPOINT=<host>:3306`, `RETAIL_CATALOG_PERSISTENCE_USER`, `RETAIL_CATALOG_PERSISTENCE_PASSWORD` (synced from Secrets Manager) |
| **`carts`** | `PORT=8080`, `SPRING_PROFILES_ACTIVE=prod`, `RETAIL_CART_PERSISTENCE_PROVIDER` (`in-memory` \| `dynamodb`), `RETAIL_CART_PERSISTENCE_DYNAMODB_TABLE_NAME=Items`, `RETAIL_CART_PERSISTENCE_DYNAMODB_CREATE_TABLE` (`false` in AWS, `true` local only) | Local only: `RETAIL_CART_PERSISTENCE_DYNAMODB_ENDPOINT=http://carts-db:8000`, dummy `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`. AWS: **omit endpoint**, set `AWS_REGION=<DYNAMODB_REGION>`, use Pod Identity. |
| **`checkout`** | `PORT=8080`, `RETAIL_CHECKOUT_PERSISTENCE_PROVIDER` (`in-memory` \| `redis`), `RETAIL_CHECKOUT_SHIPPING_NAME_PREFIX` | `RETAIL_CHECKOUT_PERSISTENCE_REDIS_URL=redis[s]://<host>:6379`, `RETAIL_CHECKOUT_PERSISTENCE_REDIS_READER_URL`, `RETAIL_CHECKOUT_ENDPOINTS_ORDERS=http://orders:80` |
| **`orders`** | `PORT=8080`, `SPRING_PROFILES_ACTIVE=prod`, `RETAIL_ORDERS_PERSISTENCE_PROVIDER` (`in-memory` \| `postgres`), `RETAIL_ORDERS_PERSISTENCE_NAME=ordersdb`, `RETAIL_ORDERS_MESSAGING_PROVIDER` (`in-memory` \| `rabbitmq` \| `sqs`) | `RETAIL_ORDERS_PERSISTENCE_ENDPOINT=<host>:5432`, `RETAIL_ORDERS_PERSISTENCE_{USERNAME,PASSWORD}` (synced from Secrets Manager), `RETAIL_ORDERS_MESSAGING_SQS_TOPIC=<queue_name>`, or `RETAIL_ORDERS_MESSAGING_RABBITMQ_{ADDRESSES,USERNAME,PASSWORD}` |

### 4.6 Mock Semantics, Sample Limitations & Optional Hardening Toggles
- **Intentional sample behaviors (preserve unless explicitly patching):** Mock payment generates random 16/32-char `paymentId`/`paymentToken` (no gateway); mock shipping returns static `Priority Mail` (`$10`, 10d, `priority-mail`) and `Priority Mail Express` (`$25`, 5d, `priority-mail-express`); tax is hardcoded `$5` when address set (else `-1`, note upstream comment incorrectly says `$10`); no inventory tracking; no order history UI; `DynamoDBCartService.add()` hardcodes qty `1` on first insert, `merge()` returns `null`, `item()` uses `Optional.of()` (NPE on miss), and `ApplicationReadyEvent` queries `"test"`.
- **Optional production-hardening toggles (document as follow-up app PRs if modifying `app/`):** Cookie flags (`HttpOnly`/`Secure`/`SameSite`), `HttpOrdersService` real customer name pass-through, N+1 Cart->Catalog batching, Checkout Saga/idempotency key, disable/gate `/chaos/*` and `/utility/panic` in `production`, fix Swagger base URL (`8080`), fix `DynamoDBConfiguration` configurable region, add real RabbitMQ/SQS consumer, TLS/AUTH on Redis.

---

## 5. Containerization, Local Compose & Multi-Arch Build Standards

### 5.1 Multi-Stage Non-Root Dockerfiles (`AL2023`)
All 5 service Dockerfiles must follow these invariants:
- **Builder & runtime:** Base runtime `public.ecr.aws/amazonlinux/amazonlinux:2023`; install minimal packages with `dnf --setopt=install_weak_deps=False` and `dnf clean all`; create non-root `appuser` (UID/GID `1000`); `USER appuser`.
  - **Java 21 (`ui`, `cart`, `orders`):** Layer-cache `.mvn`, `mvnw`, `pom.xml`, run `./mvnw dependency:go-offline -B -q` before copying `./src`, package JAR (run tests in CI or build stage when toggled), swap `libcurl-minimal`/`curl-minimal` → `curl-full` if needed for healthchecks, `SPRING_PROFILES_ACTIVE=prod`, `EXPOSE 8080`, `ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]`.
  - **Go (`catalog`):** Build with `golang` (`1.24.5` matching toolchain), `CGO_ENABLED=0` static binary (`-ldflags="-s -w"`), `GIN_MODE=release`, `EXPOSE 8080`, `ENTRYPOINT ["/app/main"]`.
  - **Node 20 (`checkout`):** Build in `node:20-alpine` (`yarn install --frozen-lockfile && yarn build`), copy `dist/` + prod `node_modules` into AL2023 + `nodejs20` runtime with **`--chown=appuser:appuser`** (fix upstream `--chown=node:node` bug!). `EXPOSE 8080`, `ENTRYPOINT ["node", "dist/main.js"]`.
- **Upstream Dockerfile bugs to fix:** Fix `COPY ./ATTRIBUTION.md ./LICENSES.md` (use explicit destination dir or copy both files separately), remove unused `ARG JAR_PATH`, add `.dockerignore`, and add a real `HEALTHCHECK` instruction (or rely on Compose/K8s probes and document explicitly).

### 5.2 Local Docker Compose Stack (`app/compose.yaml`)
- **Host sizing:** Minimum `2 vCPU / 8 GiB RAM` (e.g., `t3.large`, `30 GiB` EBS) — 10 containers cannot fit on `t2.micro`.
- **Project / Network / Secrets:** Project `retail-sample`, bridge network, required `DB_PASSWORD` via `.env` (gitignored; provide `.env.example`, no hardcoded default passwords).
- **Port exposure:** Only `ui` publishes `8888:8080`; all other 9 services stay internal (`ports: []`).
- **Hardening:** `restart: always`, `security_opt: [no-new-privileges:true]` on all services (fix upstream omission on `checkout`/`checkout-redis`), `cap_drop: [ALL]` (add only minimum caps such as `CHOWN`/`SETGID`/`SETUID` on DB init if needed; avoid `NET_BIND_SERVICE` on port `8080`!), `read_only: true` + `tmpfs: [/tmp:rw,noexec,nosuid]` on all stateless app services (fix upstream omission on `catalog`/`ui`). Remove invalid `SERVER_TOMCAT_ACCESSLOG_ENABLED=true` on WebFlux/Netty `ui`. Remove `MYSQL_ALLOW_EMPTY_PASSWORD=true` on `catalog-db`.
- **Hostname contract:** Service `cart` sets `hostname: carts` (or rename service `carts`) so `ui` resolves `http://carts:8080`.
- **Complete dependency healthcheck ordering:**
  - `carts-db` (replace fake `exit 0` check with real TCP/HTTP DynamoDB Local check), `catalog-db` (`mysqladmin ping`), `checkout-redis` (`redis-cli ping`, Redis `7.x` alpine), `orders-db` (`pg_isready`), **`rabbitmq` (`rabbitmq-diagnostics -q ping`)**.
  - `cart`, `catalog`, `checkout`, **`orders` (add `depends_on: rabbitmq` + `orders-db` `service_healthy`!)** wait for their respective data stores.
  - `ui` waits (`condition: service_healthy`) for `cart`, `catalog`, `checkout`, and `orders`.
- **Optional named volumes** (with `docker compose down -v` documented for clean resets).

### 5.3 Multi-Arch Buildx & Registry Conventions
- **Bootstrap:** `docker run --privileged --rm tonistiigi/binfmt --install all` (on non-native hosts; note re-run after reboot), `docker buildx create --name multiarch --driver docker-container --use && docker buildx inspect --bootstrap`.
- **Build & push:** `DOCKER_BUILDKIT=1 docker buildx build --platform linux/amd64,linux/arm64 -t "<REGISTRY>/<IMAGE>:<IMMUTABLE_TAG>" --push .` (prefer native runners/build matrices in CI over QEMU emulation to avoid ~37-minute Java ARM64 emulation builds).
- **Verify:** `docker buildx imagetools inspect <REGISTRY>/<IMAGE>:<TAG>` must show an OCI index containing both `linux/amd64` and `linux/arm64` manifests (plus attestation manifests when enabled).
- **Registries:** Upstream course baseline images/charts come from `public.ecr.aws/aws-containers/retail-store-sample-{ui,cart,catalog,checkout,orders}:1.3.0`; DB images from `public.ecr.aws/docker/library/*` and `public.ecr.aws/aws-dynamodb-local/*` (mitigates Docker Hub rate limits). Custom builds push to private **ECR** (`<ECR_REGISTRY>/retail-store/<service>`) or **GHCR** mirror.

---

## 6. Sequential Implementation Phases (0 through 8)

---

### Phase 0: Prerequisites, CLI Toolchain & AWS Credential Setup
- **Goal:** Establish a clean, secret-safe developer workstation/runner, pinned CLI toolchain, temporary AWS credentials, and cost guardrails.
- **Prerequisites:** AWS account access, IAM Identity Center (SSO) user/role (or assumed IAM role), Git repo initialized.
- **Exact Technical Specifications & Config Contract:**
  - Create `.gitignore` blocking `*.tfstate*`, `*.tfplan`, `backup-*state*.json`, `.terraform/`, `*.tfvars` (allow `*.tfvars.example`), `.env`, `*.pem`, `kubeconfig*`.
  - Pin & verify CLIs: `terraform >= 1.12.0`, `aws` CLI v2, `kubectl` (within ±1 minor of `<EKS_VERSION>`), `helm` v3, `jq`, `docker` + `buildx` + Compose v2, `awscurl` (for Phase 6), plus security linters (`tflint`, `checkov`/`trivy`, `shellcheck`).
  - Configure AWS access using **AWS SSO (`aws sso login`) or short-lived STS credentials** — do NOT guide static IAM access keys via `aws configure`.
  - Authenticate to Amazon Public ECR for upstream charts/images (`aws ecr-public get-login-password --region us-east-1 | helm registry login -u AWS --password-stdin public.ecr.aws` — note Public ECR auth always uses `us-east-1`).
  - Create an AWS Budget (`<COST_BUDGET_USD>`, e.g. `$50` for `low-cost`) with `50%`, `80%`, and `100%` alerts to `<ALERT_EMAIL>`.
- **Invariants:** Zero static long-lived IAM keys stored on disk or committed; `.gitignore` active before first commit.
- **Verification Gate:** `aws sts get-caller-identity` returns `<AWS_ACCOUNT_ID>` via assumed/SSO role; all CLI versions meet floor constraints; `git status` clean; Budget exists.

---

### Phase 1: Remote State Bootstrap & VPC Module
- **Goal:** Provision a hardened S3 native-lock Terraform backend and a reusable 3-AZ VPC module tagged for EKS, ALB, and Karpenter.
- **Prerequisites:** Phase 0 passed.
- **Exact Technical Specifications & Config Contract:**
  - **`infra/00-backend` (Terraform `>= 1.12.0`, declare `hashicorp/aws ~> 6.0` AND `hashicorp/random ~> 3.0` explicitly):**
    - Bucket: `<STATE_BUCKET>`, `aws_s3_bucket_versioning` = `Enabled`, public access block all 4 flags `true`, SSE-KMS CMK (`production`; SSE-S3 or KMS in `low-cost`), TLS-only `aws_s3_bucket_policy` (`aws:SecureTransport = false` denied), server access logging (`production`), `lifecycle { prevent_destroy = <profile_toggle> }`.
    - **Native S3 locking ONLY:** All downstream backend blocks use **`encrypt = true` + `use_lockfile = true`** (zero DynamoDB lock tables!).
    - **Partial backend configs (`backend/<env>.hcl`):** Parameterize `bucket`, `key` (`<layer>/<env>/terraform.tfstate`), `region`. Never hardcode `dev` state keys inside `c1_versions.tf` / `versions.tf`!
  - **`infra/modules/vpc` & `infra/01-vpc`:**
    - VPC `<VPC_CIDR>`, `enable_dns_hostnames = true`, `enable_dns_support = true`.
    - 3 AZs (`slice(data.aws_availability_zones.available.names, 0, 3)`), parameterized `subnet_newbits` (`8` → `/24`):
      - Public subnets (`k = 0..2`): `10.x.0.0/24`..`10.x.2.0/24`; disable `map_public_ip_on_launch` in `production` (explicit toggle).
      - Private app subnets (`k + 10 = 10..12`): `10.x.10.0/24`..`10.x.12.0/24`.
      - Optional isolated DB subnets (`production`, `k + 20 = 20..22`): no NAT route.
    - IGW + **configurable `nat_gateway_count`** (`1` in `low-cost`, `3` in `production`, 1 route table per private AZ when `nat_gateway_count == 3`).
    - VPC Flow Logs to CloudWatch (with retention) or S3 (`production`, optional in `low-cost`).
    - VPC Endpoints: S3 & DynamoDB Gateway endpoints (free — enable in both profiles!), optional Interface endpoints (`ecr.api`, `ecr.dkr`, `sts`, `secretsmanager`, `logs`, `sqs`, `ssmmessages`) in `production`.
    - **Subnet Tags (owned in VPC/EKS tagging contract before cluster/Karpenter creation):**
      - Public: `kubernetes.io/role/elb = "1"`, `kubernetes.io/cluster/<CLUSTER_NAME> = "owned"` *(use `"owned"` consistently when using Karpenter!)*.
      - Private: `kubernetes.io/role/internal-elb = "1"`, `kubernetes.io/cluster/<CLUSTER_NAME> = "owned"`, `karpenter.sh/discovery = "<CLUSTER_NAME>"`.
    - Exports: `vpc_id`, `public_subnet_ids`, `private_subnet_ids`, `database_subnet_ids` (if created), `public_subnet_map`, `private_subnet_map`, `availability_zones`, `vpc_cidr_block`, `nat_gateway_ids`.
    - Apply `provider "aws" { default_tags { tags = { Environment = var.environment_name, Project = local.name, Owner = var.owner, ManagedBy = "Terraform" } } }`.
- **Invariants:** TF `>= 1.12.0` across ALL stacks; zero hardcoded buckets/regions/keys; zero DynamoDB lock tables; NAT count matches profile; public/private/Karpenter tags present before EKS/Karpenter.
- **Verification Gate:** `terraform fmt -check`, `terraform validate`, `tflint`; `00-backend` bucket blocks public access & enforces TLS; `01-vpc` state stored under `vpc/<env>/terraform.tfstate` with `.tflock` locking tested; subnet tags verified via `aws ec2 describe-subnets`.

---

### Phase 2: EKS Cluster, Access Entries, Add-Ons & Pod Identity
- **Goal:** Deploy a hardened EKS cluster with API-only auth, Pod Identity, and pinned core add-ons — completely avoiding Pod Identity/IRSA conflicts and live GitHub IAM fetches.
- **Prerequisites:** Phase 1 passed.
- **Exact Technical Specifications & Config Contract (`infra/02-eks-addons`):**
  - Providers: `terraform >= 1.12.0`, `hashicorp/aws ~> 6.0`, `hashicorp/kubernetes ~> 2.38`, `hashicorp/helm ~> 3.1` (use **v3 HCL syntax**: `kubernetes = { ... }`, `set = [{ name = ..., value = ... }]`).
  - **Two-step apply awareness:** Separate cluster/node creation from `helm`/`kubernetes` provider resources if running fresh single-shot applies (avoids ~15m `aws_eks_cluster_auth` token expiration or missing cluster endpoint during plan!).
  - **EKS Cluster:**
    - Name `<CLUSTER_NAME>`, pinned `version = <EKS_VERSION>`, `service_ipv4_cidr = <K8S_SERVICE_CIDR>`, placed in `private_subnet_ids` (with explicit `depends_on` on subnet tags).
    - **`authentication_mode = "API"`** (pure Access Entries — drop legacy `API_AND_CONFIG_MAP` / `aws-auth`!). Explicit `aws_eks_access_entry` + `aws_eks_access_policy_association` for admin/CI roles.
    - Endpoint access: `production` → `private = true, public = false` (or tightly allowlisted `<API_ALLOWLIST_CIDRS>`); `low-cost` → allowlisted `<API_ALLOWLIST_CIDRS>` (never unrestricted `0.0.0.0/0` by default).
    - **Envelope encryption:** `encryption_config` encrypting Kubernetes `secrets` with a dedicated KMS CMK.
    - **Control plane logging:** Create `aws_cloudwatch_log_group` `/aws/eks/<CLUSTER_NAME>/cluster` **before** cluster with explicit `retention_in_days` (`7` `low-cost`, `90`+ `production`).
  - **Managed Node Group (`AL2023_x86_64_STANDARD`):**
    - Use a custom **`aws_launch_template`** enforcing **IMDSv2** (`http_tokens = "required"`, `http_put_response_hop_limit = 2` for Pod Identity / SDK / probes or `1` if hostNetwork-isolated — verify Pod Identity agent behavior; default `2` matches Karpenter) and **encrypted `gp3` root EBS** (`delete_on_termination = true`).
    - Sizing per Section 2.2; `max_unavailable_percentage = 33`; `force_update_version = true` (opt-in `low-cost`, controlled in `production`).
    - Node IAM role: `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryPullOnly` (or `ReadOnly`).
  - **Pod Identity ONLY (NO IRSA OIDC provider, NO `service_account_role_arn` conflict):**
    - Reusable trust policy: principal `pods.eks.amazonaws.com`, actions `sts:AssumeRole` + `sts:TagSession` (optionally conditioned on `aws:SourceAccount` / `aws:SourceArn`).
    - **Explicitly DO NOT set `service_account_role_arn` on `aws_eks_addon`** when attaching `aws_eks_pod_identity_association`!
  - **Core EKS Add-Ons (pinned versions map; `resolve_conflicts_on_{create,update} = "OVERWRITE"` or `"PRESERVE"` in prod):**
    - Explicitly manage `vpc-cni`, `coredns`, `kube-proxy` (plus `eks-pod-identity-agent` first in dependency chain).
    - `aws-ebs-csi-driver` (`kube-system/ebs-csi-controller-sa`, `AmazonEBSCSIDriverPolicy`, Pod Identity only). Create `StorageClass/ebs-sc` with `provisioner: ebs.csi.aws.com`, `volumeBindingMode: WaitForFirstConsumer`, `parameters: { type: gp3, encrypted: "true" }` (plus optional `kmsKeyId`).
    - `metrics-server` (for HPA v2).
    - `external-dns` (`external-dns/external-dns`, Pod Identity only):
      - **Scoped IAM policy** (NOT `AmazonRoute53FullAccess`!): `route53:ChangeResourceRecordSets` restricted to `arn:aws:route53:::hostedzone/<ROUTE53_HOSTED_ZONE_ID>`, plus `route53:ListHostedZones`, `ListResourceRecordSets`, `ListTagsForResource` (or `ListHostedZonesByName`).
      - **Required `configuration_values`:** `domainFilters: ["<DOMAIN_NAME>"]`, `txtOwnerId: "<TXT_OWNER_ID>"`, `registry: "txt"`, `policy: "upsert-only"` (or `"sync"` carefully), `zoneType: "public"` (or `"private"`).
  - **Add-On Helm Releases (pinned chart versions, `wait = true, timeout = 600, cleanup_on_fail = true`):**
    - `aws-load-balancer-controller` (`kube-system`, Pod Identity): **vendor the exact IAM policy JSON** matching the pinned chart version inside the repo — never fetch live from GitHub `main`! Pass `clusterName`, `vpcId`, `region`, `serviceAccount.create = true`, `serviceAccount.name`.
    - `secrets-store-csi-driver` (`kube-system`): `syncSecret.enabled = true`, `tokenRequests[0].audience = "pods.eks.amazonaws.com"`, plus optional `enableSecretRotation = true` + `rotationPollInterval` (`production`).
    - `secrets-store-csi-driver-provider-aws` (`kube-system`): `secrets-store-csi-driver.install = false`, `tolerations[0].operator = "Exists"` (ensures scheduling on tainted/system nodes).
  - Export `eks_cluster_name`, `eks_cluster_endpoint`, `eks_cluster_version`, `eks_cluster_security_group_id`, `eks_node_instance_role_arn`, add-on versions (fix upstream typo `lastest_version` → `latest_version`).
- **Invariants:** Pure `API` auth mode; IMDSv2 + KMS secrets + encrypted EBS enabled; zero `service_account_role_arn` on Pod Identity add-ons; vendored LBC IAM policy; scoped ExternalDNS IAM + `domainFilters`/`txtOwnerId`; pinned versions; explicit CW log retention.
- **Verification Gate:** `aws eks update-kubeconfig --name <CLUSTER_NAME> --region <AWS_REGION>`; all nodes `Ready`; all `aws_eks_addon` status `ACTIVE`; LBC, EBS CSI, Metrics Server, Secrets Store CSI+ASCP, ExternalDNS pods `Running`; `aws eks describe-cluster` confirms `API` auth & encryption config.

---

### Phase 3: AWS Managed Data Plane & Secrets Management
- **Goal:** Provision all 5 AWS backing services privately with least-privilege Pod Identity roles, per-service Secrets Manager secrets, DLQ/KMS protections, and zero secret leakage in Terraform state.
- **Prerequisites:** Phase 2 passed.
- **Exact Technical Specifications & Config Contract (`infra/04-data-plane`):**
  - Read `vpc/<env>/terraform.tfstate` and `eks/<env>/terraform.tfstate` via partial remote state config. Use database subnets if created, else `private_subnet_ids`.
  - **Security Groups:** One SG per service (MySQL `3306`, Redis `6379`, Postgres `5432`) allowing ingress **only** from `eks_cluster_security_group_id` (and Karpenter node SG if separate — verify cluster SG attachment!), restricting egress appropriately (or VPC/required only).
  - **Secrets Management (ZERO secret values in TF outputs!):**
    - Use **separate per-service** Secrets Manager secrets (not a single shared wildcard `retailstore-db-secret*`) via one of two mutually exclusive patterns:
      - **Option A — RDS-managed (preferred):** Set `manage_master_user_password = true` on RDS MySQL and PostgreSQL. AWS automatically creates/rotates `rds!db-<uuid>` secrets; wire each `SecretProviderClass` dynamically from `aws_db_instance.<name>.master_user_secret[0].secret_arn` (or resolved secret name) and scope Pod Identity IAM policies to that exact ARN.
      - **Option B — Custom secret paths:** Omit `manage_master_user_password` and populate `retail/<env>/catalog-db` (`username`, `password`) and `retail/<env>/orders-db` (`username`, `password`) via external/out-of-band automation (never Terraform outputs or plaintext literals).
    - Create `retail/<env>/checkout-redis` (`auth_token`) separately if Redis AUTH is enabled.
    - **Never** export debug username/password outputs in Terraform!
    - Optional KMS CMK encryption + automated rotation (`production`).
  - **Catalog → RDS MySQL `8.0`:**
    - `db_name = "catalogdb"`, `publicly_accessible = false`, **`storage_encrypted = true`**, `max_allocated_storage`, profile-driven `multi_az`, `backup_retention_period`, `skip_final_snapshot`, `delete_automated_backups`, `deletion_protection` (Section 2.2).
    - Pod Identity `default/catalog` (or dedicated app namespace `<APP_NS>`): `secretsmanager:GetSecretValue`, `DescribeSecret` scoped strictly to `catalog-db` secret ARN.
  - **Carts → DynamoDB:**
    - Default to **primary `<AWS_REGION>`** (avoid cross-region latency/cost of `us-west-2` by omitting `RETAIL_CART_PERSISTENCE_DYNAMODB_ENDPOINT` in AWS mode; see Section 4.4). Only add an aliased secondary-region provider if explicitly required.
    - Table `Items`, `billing_mode = "PAY_PER_REQUEST"`, hash key `id` (`S`), GSI `idx_global_customerId` (hash key `customerId` `S`, `projection_type = "ALL"`), SSE enabled (`kms_key_arn` in `production`), `point_in_time_recovery` & `deletion_protection_enabled` toggled by profile.
    - Pod Identity `<APP_NS>/carts`: **least-privilege** data-plane actions ONLY (`PutItem`, `GetItem`, `DeleteItem`, `Query`, `Scan`, `UpdateItem`, `BatchGetItem`, `BatchWriteItem`, `DescribeTable`) scoped strictly to `aws_dynamodb_table.items.arn` and `${aws_dynamodb_table.items.arn}/index/*` — **NO `Resource = "*"` and NO `CreateTable`/`DeleteTable`/`UpdateTable` DDL perms!**
  - **Checkout → ElastiCache Redis `7.x`:**
    - Prefer `aws_elasticache_replication_group` (supports Multi-AZ, `at_rest_encryption_enabled = true`, `transit_encryption_enabled = true`, `auth_token` in `production` and optionally `low-cost`; ensure `rediss://` URL scheme when TLS is enabled, and verify `redis:5.5.6` TLS compatibility).
    - Parameter group matching Redis `7.x`; expose primary + reader endpoints.
  - **Orders → RDS PostgreSQL `17.x` + SQS + DLQ:**
    - Postgres `17.x`, `db_name = "ordersdb"`, `publicly_accessible = false`, `storage_encrypted = true`, `max_allocated_storage = 100`+, profile-driven `multi_az`, `backup_retention_period`, `skip_final_snapshot`, `deletion_protection`.
    - SQS **DLQ** (`<BUSINESS_DIVISION>-<ENV>-orders-dlq`) + main queue (`<BUSINESS_DIVISION>-<ENV>-orders-queue`, `message_retention_seconds = 86400`, `visibility_timeout_seconds = 30`, `receive_wait_time_seconds = 10`, `redrive_policy` `maxReceiveCount = 5`, SSE/KMS CMK + TLS-only queue policy).
    - Pod Identity `<APP_NS>/orders`: `GetSecretValue`/`DescribeSecret` scoped to `orders-db` secret ARN + SQS `SendMessage`, `GetQueueUrl`, `GetQueueAttributes` (plus `ReceiveMessage`/`DeleteMessage` only if consumer runs as same SA; drop `PurgeQueue`/`ListQueues` `*`) scoped strictly to the queue ARN.
  - **`SecretProviderClass` Contract (rendered via Helm in Phase 5):**
    - `usePodIdentity: "true"`, `region: "<AWS_REGION>"`, exact secret name matching Option A (`rds!db-<uuid>` from `aws_db_instance.*.master_user_secret[0].secret_arn`/name) or Option B (`retail/<env>/catalog-db`, `retail/<env>/orders-db`) — never mix the two! JMESPath extracts `username`/`password`.
    - `secretObjects` syncing to Opaque K8s Secrets:
      - `catalog-db` → `RETAIL_CATALOG_PERSISTENCE_USER`, `RETAIL_CATALOG_PERSISTENCE_PASSWORD`.
      - `orders-db` → `RETAIL_ORDERS_PERSISTENCE_USERNAME`, `RETAIL_ORDERS_PERSISTENCE_PASSWORD`.
    - Deployments MUST mount `/mnt/secrets-store` (`readOnly: true`) via CSI driver volume to trigger `secretObjects` sync, then consume via `envFrom.secretRef`.
- **Invariants:** Zero `debug_*` secret outputs; zero shared wildcard secret ARNs; zero `Resource = "*"` or DDL perms on Carts DynamoDB; `catalog` RDS encrypted; Redis encrypted/TLS in `production`; SQS has DLQ + SSE/KMS; DynamoDB `CREATE_TABLE="false"`.
- **Verification Gate:** Ephemeral smoke-test pods (cleaned up immediately after!) confirm MySQL (`SELECT 1`), Postgres (`\dt`), Redis (`PING`), DynamoDB (`describe-table` + read/write item), and SQS (`send-message` + `receive-message` + `delete-message`) connectivity using Pod Identity SAs (no static creds). Confirm zero plaintext secrets appear in `terraform output`.

---

### Phase 4: Compute Autoscaling & Workload Resiliency
- **Goal:** Deploy Karpenter `v1.x` for dynamic On-Demand/Spot node provisioning alongside HPA v2, PDB, and topology spread resiliency.
- **Prerequisites:** Phase 2 passed (`karpenter.sh/discovery` and `kubernetes.io/cluster/<CLUSTER_NAME> = "owned"` subnet tags verified).
- **Exact Technical Specifications & Config Contract:**
  - **Karpenter Terraform (`infra/03-karpenter`, TF `>= 1.12.0`, `hashicorp/aws >= 6.20`):**
    - Controller IAM role trusted by Pod Identity (`pods.eks.amazonaws.com`, `sts:AssumeRole` + `sts:TagSession`), bound to `kube-system/karpenter`.
    - Scoped controller IAM policy (EC2 Launch/CreateFleet/CreateLaunchTemplate/Terminate/CreateTags constrained by cluster `owned` + `eks:eks-cluster-name` + `karpenter.sh/nodepool` tags; `ssm:GetParameter` `/aws/service/*`; `pricing:GetProducts`; SQS interruption ops scoped to queue ARN; `iam:PassRole` scoped to node role for `ec2.amazonaws.com`; instance profile CRUD/tag; `eks:DescribeCluster`).
    - Node IAM role (`ec2.amazonaws.com`): `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryPullOnly`, `AmazonEKS_CNI_Policy`, `AmazonSSMManagedInstanceCore`.
    - **`aws_eks_access_entry`:** `type = "EC2_LINUX"`, `principal_arn = aws_iam_role.karpenter_node.arn`.
    - **Interruption Queue:** `<CLUSTER_NAME>`, `message_retention_seconds = 300`, SSE/KMS enabled, policy denies HTTP (`aws:SecureTransport = false`) and scopes `events.amazonaws.com` `sqs:SendMessage` with **`aws:SourceArn`** (one per EventBridge rule — fix upstream missing condition!).
    - **4 EventBridge Rules** (`${substr(cluster_name, 0, 20)}-k-{health,spot,rebal,state}`): `aws.health` Health Event, `aws.ec2` Spot Interruption Warning, Instance Rebalance Recommendation, Instance State-change Notification — **filtered to cluster/account context where schema permits** (at minimum restrict EC2 instance rules by region/account tagging or document account-wide scope + `aws:SourceArn`).
    - **Helm install:** `oci://public.ecr.aws/karpenter/karpenter` pinned version (reference baseline `1.8.2` or newer verified compatible with `<EKS_VERSION>`), `kube-system`, `settings.{clusterName, clusterEndpoint, interruptionQueue}`.
  - **Karpenter K8s CRDs (`k8s/karpenter/`, templated — NO hardcoded account ID or cluster name!):**
    - **`EC2NodeClass` (`karpenter.k8s.aws/v1`):** `amiFamily: AL2023`, `amiSelectorTerms: [{ alias: al2023@latest }]` (pin AMI/alias in `production`), `role: "<KARPENTER_NODE_ROLE_NAME>"` (**IAM role name only — never an ARN**, as `spec.role` rejects ARNs with `NoSuchEntity`; alternatively set `spec.instanceProfile` if IAM instance-profile APIs are restricted), `subnetSelectorTerms` matching **both** `kubernetes.io/cluster/<CLUSTER_NAME>: owned` AND `kubernetes.io/role/internal-elb: "1"` (enforces private-only nodes!), `securityGroupSelectorTerms` matching `kubernetes.io/cluster/<CLUSTER_NAME>: owned`, tags `karpenter.sh/discovery: <CLUSTER_NAME>`, EBS `/dev/xvda` `20Gi+ gp3` **`encrypted: true`**, `deleteOnTermination: true`, IMDSv2 **`httpTokens: required`**, **`httpPutResponseHopLimit: 2`**.
    - **`NodePool` On-Demand (`karpenter.sh/v1`):** `capacity-type: [on-demand]`, families `[t3, t3a]` (`production`: add `m6i`/`m5`/`c6i`), sizes `[small, medium, large]` (`medium`/`large` when ADOT enabled; avoid `micro`), `arch: [amd64]` (add `arm64` if multi-arch images pushed!), `os: [linux]`, `zones` derived dynamically, `limits.cpu: "50"`, `consolidationPolicy: WhenEmptyOrUnderutilized`, `consolidateAfter: 30s` (or longer `2m–5m` in `production`), safe disruption budget (e.g. `nodes: "10%"` or `"1"`).
    - **`NodePool` Spot (`karpenter.sh/v1`):** `capacity-type: [spot]`, diversified families `[t3, t3a, t2, c5a, c6a, m6a]`, sizes `[small, medium, large]`, **`disruption.budgets` capped (e.g., `nodes: "20%"` — NOT `"100%"`!)** in `production`.
    - Workloads select pool via `nodeSelector: { karpenter.sh/capacity-type: on-demand|spot }` (optional taints/tolerations if strictly isolating Spot).
  - **HPA v2, PDB & Scheduling Contract (applied via Helm values in Phase 5):**
    - HPA v2: `minReplicas` (`1` `low-cost` / `3` `production`), `maxReplicas` (`10` default / `12` catalog), CPU `70%` (or `80%`), Memory `80%` (backend services; `ui` CPU-only or both).
      - `behavior.scaleDown`: `stabilizationWindowSeconds: 300`, `selectPolicy: Min`, `[50%/15s, 1 Pod/60s]`.
      - `behavior.scaleUp`: `stabilizationWindowSeconds: 0`, `selectPolicy: Max`, `[100%/15s, 4 Pods/15s]`.
    - PDB: `enabled: true` in `production` (`minAvailable: 2`; **omit `maxUnavailable: 0`** because Helm templates check `if maxUnavailable` and misleading comments confuse operators!).
    - Dual `topologySpreadConstraints`: `maxSkew: 1` on `kubernetes.io/hostname` (`ScheduleAnyway`) AND `topology.kubernetes.io/zone` (`ScheduleAnyway` in `low-cost` / **`DoNotSchedule`** in `production`).
    - Resource requests/limits baseline (tune after load test): `catalog`/`checkout` req `100–128m / 256Mi`, lim `500–512m / 256–512Mi`; `carts`/`orders`/`ui` req `128–256m / 356–512Mi`, lim `500–512m / 512Mi` (`JAVA_OPTS=-XX:MaxRAMPercentage=75.0`). Always define explicit CPU & memory requests so Karpenter right-sizes accurately.
- **Invariants:** Zero hardcoded role ARNs/account IDs/AZ lists; private-only nodes; encrypted EBS + IMDSv2 hop limit 2; Spot `disruption.budgets` safe; HPA/PDB consistent (`minReplicas >= minAvailable + 1` in `production`).
- **Verification Gate:** Karpenter controller `Running`; test `pause` Deployment scales `0 -> 5 -> 10 -> 0` on both `on-demand` and `spot` NodePools (nodes provision & consolidate); optional Spot interruption drill sending synthetic `EC2 Spot Instance Interruption Warning` to SQS verifies graceful drain obeying PDB.

---

### Phase 5: Helm Charts, Ingress, ACM TLS & ExternalDNS
- **Goal:** Deploy all 5 microservices using clean, parameterized Helm charts with ALB HTTPS Ingress, ACM TLS, and ExternalDNS — replacing all ad-hoc upstream patches and broken install scripts.
- **Prerequisites:** Phases 2, 3, and 4 passed; `<ACM_CERT_ARN>` validated in `<AWS_REGION>`; `<ROUTE53_HOSTED_ZONE_ID>` active.
- **Exact Technical Specifications & Config Contract (`charts/` + `gitops/values/`):**
  - **Chart customizations (baked into `charts/`, replacing manual `charts_base -> v1.0.0 -> v2.0.0` diffs):**
    - All 5 `Chart.yaml`: `version` decoupled cleanly from `appVersion: "1.3.0"`; `deployment.yaml` image tag defaults to **`.Chart.AppVersion`** (NOT `.Chart.Version`!).
    - `carts` & `orders` `_helpers.tpl`: clean `fullname` returning `.Release.Name` (avoids `-carts-carts` / `-orders-orders` double suffixes).
    - `carts`: `app.persistence.dynamodb.{tableName, createTable: false, region, endpoint: ""}` — only emit `RETAIL_CART_PERSISTENCE_DYNAMODB_ENDPOINT` when non-empty; emit `AWS_REGION` / `AWS_DEFAULT_REGION`.
    - `orders`: `app.messaging.sqs.queueName` emits `RETAIL_ORDERS_MESSAGING_SQS_TOPIC` when `app.messaging.provider == "sqs"`.
    - `catalog` & `orders`: `app.persistence.secret.{create: false, useSecretsManager: true, secretsManager: {secretName, region}}`, rendering `SecretProviderClass` + CSI volume mount (`/mnt/secrets-store`, `readOnly: true`) + **fail-fast guard**: `{{- fail "app.persistence.secret.create must be false when useSecretsManager is true" }}`.
    - **Unconditional OTel annotation bug fix:** Render `instrumentation.opentelemetry.io/inject-sdk: {{ .Values.opentelemetry.instrumentation }}` **outside** `if or .Values.podAnnotations .Values.metrics.enabled` (check `or .Values.podAnnotations .Values.metrics.enabled (and .Values.opentelemetry.enabled .Values.opentelemetry.instrumentation)`!).
    - `ui`: optional `releaseInfo.enabled` ConfigMap (`chartName`, `chartVersion`, `appVersion`, `releaseName`, `releaseNamespace`, `releaseRevision`, `releaseTime`).
    - All 5 Deployments: `fsGroup: 1000`, `runAsNonRoot: true`, `runAsUser: 1000`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]` (add `NET_BIND_SERVICE` only if binding `<1024`), memory `emptyDir` at `/tmp`, `app.kubernetes.io/{name,instance,component,owner}` labels, `prometheus.io/{scrape,path,port}` annotations.
  - **External data-plane toggles (`gitops/values/base/*.yaml`):**
    - `mysql.create: false`, `dynamodb.create: false`, `redis.create: false`, `postgresql.create: false`, `rabbitmq.create: false`, `rabbitmq.secret.create: false`, `app.persistence.secret.create: false`, `app.persistence.secret.useSecretsManager: true`, `serviceAccount.create: true` (matching Pod Identity association SA names!).
  - **UI ALB Ingress + TLS + ExternalDNS:**
    - `ingressClassName: alb`.
    - Annotations:
      - `alb.ingress.kubernetes.io/scheme: internet-facing` (or `internal` if private app)
      - `alb.ingress.kubernetes.io/target-type: ip`
      - `alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}, {"HTTP":80}]'`
      - `alb.ingress.kubernetes.io/certificate-arn: <ACM_CERT_ARN>`
      - `alb.ingress.kubernetes.io/ssl-redirect: '443'`
      - `alb.ingress.kubernetes.io/healthcheck-protocol: HTTP`
      - `alb.ingress.kubernetes.io/healthcheck-port: traffic-port`
      - **`alb.ingress.kubernetes.io/healthcheck-path: /actuator/health/readiness`** (standardize on readiness, NOT liveness!)
      - `alb.ingress.kubernetes.io/healthcheck-interval-seconds: '15'`, `healthcheck-timeout-seconds: '5'`, `success-codes: '200'`, `healthy-threshold-count: '2'`, `unhealthy-threshold-count: '2'`
      - `external-dns.alpha.kubernetes.io/hostname: <APP_HOSTNAME>`
    - Explicit `spec.rules[].host: <APP_HOSTNAME>` (avoid empty `hosts: []` wildcard rules in `production`).
  - **Ordering:** Install `catalog -> carts -> checkout -> orders -> ui` (`--wait --timeout 5m`); uninstall **strict reverse** `ui -> orders -> checkout -> carts -> catalog`. Fix upstream path typo (`charts/` vs `charts_v1.0.0/`) and release name (`carts`, not `cart`).
- **Invariants:** Zero `app.persistence.secret.create: true` with Secrets Manager; zero inline DB passwords in `values-*.yaml`; HTTPS redirect active; readiness probe used for ALB health check; image tags immutable and decoupled from chart version.
- **Verification Gate:** `helm lint` + `helm template` pass for all 5 charts under both profiles; all pods `Running`/`Ready`; `SecretProviderClass` synced Secrets present; ALB provisioned with `HTTPS:443` + `HTTP:80->443` redirect; Route 53 A/TXT records created by ExternalDNS; `curl -sf https://<APP_HOSTNAME>/actuator/health/readiness` returns `200`; `https://<APP_HOSTNAME>/topology` shows all 5 services healthy; full UI checkout smoke flow creates an order in Postgres and publishes a message to SQS; `scripts/verify-topology.sh` dynamically reads cluster AZs and confirms expected distribution.

---

### Phase 6: OpenTelemetry / ADOT Observability
- **Goal:** Deploy production-grade distributed tracing (X-Ray), centralized logging (CloudWatch + optional S3 archive), and Prometheus metrics (AMP + AMG) with hardened collectors and fixed escaping.
- **Prerequisites:** Phase 5 passed; sufficient node memory (`t3.large` or `medium`/`large` Karpenter nodes when running full ADOT stack!).
- **Exact Technical Specifications & Config Contract (`infra/05-observability` + `k8s/observability`):**
  - **Terraform (`infra/05-observability`, note clean spelling `observability`, NOT `OPENTELEMTRY`):**
    - EKS add-ons (pinned versions): `cert-manager` → `adot` (`depends_on = [cert-manager]`, `replicaCount: 1`, req `100m/64Mi`, lim `200m/256Mi`), `prometheus-node-exporter`, `kube-state-metrics`.
    - Pod Identity role bound to `<OBS_NS_OR_APP_NS>/adot-collector` + least-privilege IAM policy: CW Logs scoped to `/aws/eks/<CLUSTER_NAME>/*`, `cloudwatch:PutMetricData` (condition namespace if feasible), X-Ray put/sampling actions, `aps:RemoteWrite`/`QueryMetrics`/`GetSeries`/`GetLabels`/`GetMetricMetadata` **scoped strictly to `aws_prometheus_workspace.amp.arn`**.
    - K8s `ClusterRole` (`get/list/watch` on core `nodes`, `nodes/proxy`, `services`, `endpoints`, `pods`, `namespaces`, `apps` workloads, `networking.k8s.io/ingresses` [fix legacy `extensions` API group!], non-resource `get /metrics`).
    - **AMP (`aws_prometheus_workspace`):** alias `<CLUSTER_NAME>-amp`; export workspace ID/endpoint cleanly (prevent doc/YAML ID drift!).
    - **CloudWatch Log Group:** `/aws/eks/<CLUSTER_NAME>/application` with explicit `retention_in_days` (`7` `low-cost`, `30–90` `production`); optional **S3 archival bucket** (encrypted, lifecycle Glacier/expire, public blocked) fed by Fluent Bit or CW subscription filter when archival is required. *(Note: source repo had no Fluent Bit/S3 log archival — add only as an explicit parameterized toggle!)*
    - **AMG (`aws_grafana_workspace`, profile-gated due to `$9/user/mo` IAM Identity Center cost):** `CURRENT_ACCOUNT`, `AWS_SSO`, `CUSTOMER_MANAGED`, data sources `[PROMETHEUS, CLOUDWATCH, XRAY]`, SNS notifications. **`production`:** configure **`vpc_configuration`** (no open public workspace!), set `pluginAdminEnabled: false`, scope AMG role `aps:*` read strictly to AMP workspace ARN (not `*`). Provision AMP datasource and dashboards (e.g. Kubernetes cluster dashboard `15661` JSON) via IaC/Terraform or Grafana API rather than manual clicks.
  - **3 ADOT Collectors (`opentelemetry.io/v1beta1`, SA `adot-collector`):**
    1. **`adot-traces` (`deployment`):** OTLP (`4317` gRPC, `4318` HTTP) → `memory_limiter` (`512/128 MiB`) → `filter/healthcheck` (drop `/actuator/health/*`, `/health`, `ELB-HealthChecker/2.0`, `kube-probe/.*`) → `k8sattributes` → `batch` (`10s`, `50`) → `awsxray` (`<AWS_REGION>`, indexed attrs: namespace, pod, deployment, `http.method`, `http.status_code`). Remove `debug: detailed` in `production`!
       - **`Instrumentation` CR (`v1alpha1`, `default-instrumentation`):** SDK env injection (`OTEL_SDK_DISABLED=false`, `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`, `OTEL_RESOURCE_PROVIDERS_AWS_ENABLED=true`, `OTEL_TRACES_EXPORTER=otlp`, `OTEL_METRICS_EXPORTER=none`, `OTEL_LOGS_EXPORTER=none`, endpoint `http://adot-traces-collector:4318`, propagators `[tracecontext, baggage]`, **parameterized sampler** — e.g., `parentbased_traceidratio` `0.1` in `production`, `1.0` only during brief debug).
    2. **`adot-logs` (`daemonset`):** Mount `/var/log/pods` (`readOnly: true`), catch-all tolerations, minimal privileges needed for log reading (document UID `0` trade-off for node log access; run non-root if host ACLs permit). `filelog` excluding collector/kube-system noise (`start_at: end`) → `memory_limiter` → `k8sattributes` → `batch` → `awscloudwatchlogs` (`log_group_name: /aws/eks/<CLUSTER_NAME>/application`, **dynamic per-node/pod `log_stream_name` via `${K8S_NODE_NAME}` or `raw` metadata** — NOT a single hardcoded stream name!).
    3. **`adot-metrics-prometheus` (`deployment`):**
       - **Remove unused `otlp` receiver** from metrics collector.
       - Scrape 9 K8s/pod/cAdvisor/service jobs (`30s` `production`, `60s` `low-cost`).
       - **FIX `$$1` escaping bug:** In `kubernetes-pods-slow` (and ALL relabel `replacement` fields), use **`__param_$$1`** (NOT `__param_$1`!) so the Collector env-var expander preserves Prometheus regex capture groups!
       - **FIX TLS verification:** Set `insecure_skip_verify: false` using `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt` for `kubernetes-apiservers`, `kubernetes-nodes`, and `kubernetes-nodes-cadvisor` (verify SAN/cert match in EKS).
       - **Hardening:** Bind `pprof`/`zpages` to `127.0.0.1` or **disable extensions** in `production`; remove `debug: verbosity: detailed` exporter in `production`.
       - Processors: `memory_limiter` → `resourcedetection/eks` → `resource` (`cluster.name`, `deployment.environment`) → `batch` (`60s`, `1000`) → `prometheusremotewrite` (dynamic AMP endpoint `<AMP_REMOTE_WRITE_URL>`, `sigv4auth`).
  - Enable `opentelemetry: { enabled: true, instrumentation: "default-instrumentation" }` in Helm values and trigger rolling restart of all 5 Deployments (`catalog`, `carts`, `checkout`, `orders`, `ui`).
- **Invariants:** Unconditional SDK injection template bug fixed; `$$1` escaping verified in every relabel rule; `insecure_skip_verify: false`; zero `debug: detailed` / public `pprof` / `zpages` in `production`; dynamic CW log stream name; single source of truth for `<AMP_WORKSPACE_ID>`; scoped IAM ARNs.
- **Verification Gate:** All 3 collectors `Running` & passing `/health_check :13133`; `scripts/verify-amp-metrics.sh` (`awscurl --service=aps`) returns `up` series, jobs, services, and metric names from `<AMP_WORKSPACE_ID>`; triggering a UI checkout produces an end-to-end multi-service trace (`ui -> checkout -> orders`) in AWS X-Ray; structured pod logs appear in CloudWatch under dynamic stream names; AMG (if enabled) renders cluster dashboard `15661` with live data.

---

### Phase 7: GitOps CI/CD (GitHub Actions OIDC + ArgoCD)
- **Goal:** Implement keyless, tested, scanned, multi-arch CI via GitHub Actions OIDC pushing immutable tags to ECR, paired with hardened ArgoCD GitOps reconciliation across all 5 microservices.
- **Prerequisites:** Phase 5 (and optionally 6) passed; `<GITHUB_ORG>/<GITHUB_REPO>` accessible.
- **Exact Technical Specifications & Config Contract (`infra/06-cicd-bootstrap`, `.github/workflows/`, `gitops/`):**
  - **Bootstrap (`infra/06-cicd-bootstrap`):**
    - Private ECR repositories (`retail-store/{ui,catalog,carts,checkout,orders}`) with **`image_tag_mutability = "IMMUTABLE"`**, `scan_on_push = true`, KMS/AES256 encryption, and lifecycle policies (keep last N tagged, expire untagged > 7d).
    - GitHub OIDC provider (`https://token.actions.githubusercontent.com`).
    - Scoped per-service (or monorepo) IAM role trust policy: **MUST validate BOTH `aud` AND exact `sub`!**
      - `StringEquals`: `"token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"`
      - `StringEquals` (or tightly scoped `StringLike`): `"token.actions.githubusercontent.com:sub" = "repo:<GITHUB_ORG>/<GITHUB_REPO>:ref:refs/heads/main"` (or `:environment:<ENV>` — **never** `repo:<org>/<repo>:*`!)
    - Least-privilege ECR push IAM policy scoped strictly to the target repository ARNs (`GetAuthorizationToken` on `*`, push/pull/layer actions on repo ARN only — **NOT `AmazonEC2ContainerRegistryPowerUser`!**).
  - **CI Workflow (`.github/workflows/ci-service.yml` — reusable across ALL 5 services, not only `ui`!):**
    - Pin every Action to a **full commit SHA** (with version comment).
    - Minimal `permissions`: `id-token: write`, `contents: read` (use `pull-requests: write` only in the values-bump PR job, or App token).
    - Steps: Checkout → Run unit/lint tests (`mvn test`, `go test ./...`, `yarn test`) → Dependency/SAST scan → **Build ONCE with Buildx** (`linux/amd64,linux/arm64`) → Vulnerability scan (Trivy/Grype failing on fixable `CRITICAL`/`HIGH` CVEs, with a documented exception toggle for unfixed CVEs) → Push **immutable tag `sha-<7char>`** (do NOT build Dockerfile twice; never rely on mutable `latest` in GitOps!) → Update `gitops/values/<ENVIRONMENT_PROFILE>/<service>.yaml` tag via **Pull Request** (preferred for `production`, with branch protection) or bot commit (`<GIT_BOT_EMAIL>`) protected by path filter / `[skip ci]`.
  - **ArgoCD Install (`gitops/argocd-install/`):**
    - Install **pinned ArgoCD version** (official release tag manifest or pinned `argo-cd` Helm chart — **never** `stable/manifests/install.yaml`!).
    - **Never** print decoded `argocd-initial-admin-secret` to CI/terminal logs and **never** use `argocd login --insecure` outside disposable local port-forward. Rotate/disable admin account after SSO setup.
    - Configure **TLS Ingress** (ACM / ALB), **SSO** (OIDC/IAM Identity Center/GitHub), **least-privilege RBAC**, and dedicated **`AppProject`** (`retail-store`) restricting allowed `sourceRepos`, `destinations`, and cluster/namespace resource kinds (replace `project: default`!).
    - Register private Git repos using **GitHub App / Deploy Key / Secrets Manager** — **NEVER** paste a GitHub PAT in CLI docs or commands!
  - **ArgoCD Applications (`gitops/apps/`):**
    - **App-of-Apps** managing all **5 microservices** (`catalog`, `carts`, `checkout`, `orders`, `ui`) — not just `ui`!
    - Each `Application` (`argoproj.io/v1alpha1`):
      - `project: retail-store`
      - `source`: repo + pinned branch/tag + chart path + layered `helm.valueFiles` (`base` + `low-cost` or `production` overlay)
      - `destination`: `https://kubernetes.default.svc`, target `<APP_NS>`
      - `syncPolicy`:
        - `automated`: `prune: true`, `selfHeal: true`
        - `syncOptions`: `["CreateNamespace=true", "PrunePropagationPolicy=foreground", "ApplyOutOfSyncOnly=true"]`
        - **`retry`**: `limit: 5`, `backoff: { duration: 5s, factor: 2, maxDuration: 3m }`
    - Document ArgoCD reconciliation interval (`~3m` default) and webhook option for instant sync.
- **Invariants:** OIDC checks `aud` + exact `sub`; zero `PowerUser` policy; zero plaintext PATs; immutable tags; single-build multi-arch + test + scan before push; pinned ArgoCD with `AppProject`/RBAC/TLS/retry; all 5 services GitOps-managed.
- **Verification Gate:** End-to-end commit test modifying `ui` (e.g. theme/banner) → GHA OIDC succeeds, tests/scan pass, multi-arch `sha-<short>` pushed to ECR → values update merged → ArgoCD detects diff, syncs (`Synced` / `Healthy`), rolling update completes with zero downtime, live `https://<APP_HOSTNAME>` serves new version, and manual `kubectl` drift is reverted by `selfHeal`.

---

### Phase 8: Safe Operations, Exact Reverse Teardown Ordering, Cost Governance & DR
- **Goal:** Prevent orphaned billable AWS resources, stuck finalizers/ENIs/SGs/nodes, broken lockfiles, and unrecoverable data loss.
- **Prerequisites:** All active phases documented and tested.
- **Exact Reverse Teardown Order (`scripts/destroy-all.sh`, mandatory confirmation prompt, `-var-file=env/<env>.tfvars`):**
  1. **Disable ArgoCD auto-sync / delete ArgoCD `Applications` & wait** (prevents `selfHeal` recreating deleted workloads/ALBs during teardown!). Uninstall ArgoCD Helm/manifests and wait for namespaces/finalizers to clear.
  2. **Uninstall Retail Store Helm releases in reverse order:** `ui -> orders -> checkout -> carts -> catalog`. Wait until all `Ingress` resources (and their ALBs, target groups, and LBC-managed SGs) are **completely deleted** in AWS (`aws elbv2 describe-load-balancers`).
  3. **Delete ExternalDNS-managed records** (wait for ExternalDNS sync/cleanup or verify Route 53 records removed) and delete any lingering `LoadBalancer` Services and **PVCs/EBS volumes** (`WaitForFirstConsumer` orphans).
  4. **Delete OpenTelemetry custom resources FIRST** (`OpenTelemetryCollector`s `adot-traces`, `adot-logs`, `adot-metrics-prometheus` and `Instrumentation` CR `default-instrumentation`) **before** destroying `05-observability` Terraform (prevents stuck CRD finalizers and orphaned webhook calls!).
  5. **Destroy `infra/05-observability`** (`terraform init -backend-config=... && terraform destroy`). Note AMP/AMG/CW/S3 archival retention rules.
  6. **Drain & delete Karpenter CRs cleanly:** Delete `NodePool`s (`spot`, `on-demand`) → wait until **zero** Karpenter `NodeClaim`s and EC2 nodes remain (abort with clear list if stuck!) → delete `EC2NodeClass` → re-auth `public.ecr.aws` (`us-east-1`) → destroy **`infra/03-karpenter`**.
  7. **Destroy `infra/04-data-plane`** (for `production`, verify final RDS snapshots / PITR backups & intentionally flip `deletion_protection = false` first!). Verify DynamoDB/SQS/Redis/RDS deletion status.
  8. **Destroy `infra/02-eks-addons`** (verify no stuck `kube-system` finalizers, ALBs, or ENIs remain).
  9. **Wait & verify VPC ENIs cleared** (zero orphaned ENIs/SGs from LBC/RDS/Redis/Lambda/Karpenter) → destroy **`infra/01-vpc`**.
  10. **Optional only:** Destroy `infra/06-cicd-bootstrap` (ECR images/OIDC) and **`infra/00-backend` last** (usually retained!).
  - **NEVER run `rm -rf .terraform.lock.hcl`!** Clean `.terraform/` cache only if needed, keeping lockfiles tracked in Git.
- **Day-2 Ops, Cost Governance & DR:**
  - Verify AWS Budget alerts (`50%`/`80%`/`100%`) and add scheduled off-hours scale-down (optional for `low-cost` dev environments).
  - Run `checkov`/`trivy`/`tflint` in CI on PRs.
  - Document and test **DR procedures**: RDS automated backup/snapshot restore to new instance + secret rotation + endpoint cutover; DynamoDB PITR restore; Velero or GitOps cluster rebuild from scratch (stateless K8s reconstructed fully by Terraform + ArgoCD); EKS minor version upgrade playbook (cluster → add-ons → managed NG → Karpenter AMI → app).
- **Verification Gate:** In a sandbox dry-run/teardown test, AWS account shows zero orphaned ALBs, Target Groups, NAT GWs, EIPs, Karpenter EC2 instances, unattached EBS volumes, or unexpected ENIs in `<AWS_REGION>`; `.terraform.lock.hcl` files remain intact; DR restore steps verified and recorded in `docs/runbooks/`.

---

## 7. Explicit Anti-Patterns & Upstream Defects to Fix (DO NOT Reproduce)

Every item below was verified in the reference repository. **Strictly enforce the DO column.**

| Category | DON'T (Upstream Defect / Risk) | DO (Required Standard) |
|---|---|---|
| **Secrets & State Leaks** | Never hardcode GitHub PATs in READMEs, commit Terraform state backup JSON containing DB passwords, export `debug_*_secret_username/password` TF outputs, commit literal DB/root passwords or base64 K8s `Secret`s, or use dummy hardcoded AWS keys in manifests. | Use AWS SSO/OIDC, Secrets Manager per service, CSI sync, zero secret TF outputs, `.gitignore` blocking `*.tfstate*`/`backup-*state*.json`, secret scanning in CI, and GitHub App/Deploy Key for ArgoCD. |
| **Terraform Hygiene & Locking** | Never set `required_version = ">= 1.0.0"` with `use_lockfile = true`, omit `hashicorp/random` from `required_providers`, hardcode `dev` state keys/bucket names, drift regions across layers (e.g., `us-east-2` in module `07` vs `us-east-1` in `06`/`13`/`15`), drift EKS Kubernetes versions across files (`1.35`/`1.34`/`1.33` in `terraform.tfvars` vs `env/*.tfvars`), keep stale DynamoDB lock docs, mix `c1_versions.tf`/`c1-versions.tf`, ignore `var.tags`, duplicate 4+ VPC/EKS stacks, or run `rm -rf .terraform.lock.hcl`. | Require TF `>= 1.12.0`, declare every provider, use `backend/<env>.hcl` + `env/<env>.tfvars`, pin one `<AWS_REGION>` and one `<EKS_VERSION>` across all layers, remove DynamoDB lock references, apply `provider default_tags`, keep one DRY layout, commit `.terraform.lock.hcl`. |
| **EKS & IAM Security** | Never leave EKS public API open to `0.0.0.0/0` with `private_access = false`, use `API_AND_CONFIG_MAP`, omit KMS envelope encryption or Launch Template/IMDSv2/EBS encryption, omit CloudWatch log retention, mix `service_account_role_arn` (IRSA) with `aws_eks_pod_identity_association`, attach `AmazonRoute53FullAccess`, attach `AmazonEC2ContainerRegistryPowerUser`, use `Resource = "*"` + DynamoDB DDL perms, or fetch LBC IAM policy live from GitHub `main`. | Use `API` auth, private/allowlisted endpoint, KMS CMK secrets, Launch Template w/ IMDSv2 + encrypted `gp3`, explicit CW retention, clean Pod Identity only, zone-scoped ExternalDNS IAM + `domainFilters`/`txtOwnerId`, least-privilege DynamoDB/SQS/ECR/Secrets ARNs, and vendored IAM policy JSON. |
| **Data Plane & Networking** | Never omit `storage_encrypted` on Catalog RDS, leave Redis unencrypted/no-AUTH in `production`, omit SQS DLQ/KMS/TLS policy, force `RETAIL_CART_PERSISTENCE_DYNAMODB_CREATE_TABLE="true"` against TF-managed table (deletes table!), share one secret across Catalog+Orders, or accidentally put DynamoDB in `us-west-2` when EKS is in `us-east-1`. | Encrypt Catalog RDS, add TLS+AUTH on Redis (`production`), add SQS DLQ + KMS + `aws:SourceArn`, keep `CREATE_TABLE="false"`, isolate per-service secrets, omit DynamoDB `endpoint` in AWS mode so SDK uses `<AWS_REGION>`. |
| **Karpenter & Resiliency** | Never forget `karpenter.sh/discovery` or `owned` cluster subnet tags, hardcode account ID or pass an IAM role **ARN** to `EC2NodeClass.spec.role` (causes `NoSuchEntity`), leave SQS policy without `aws:SourceArn`, leave EventBridge unfiltered, set Spot `disruption.budgets` to `100%`, size add-on nodes too small (`t3.small` for ADOT), or put misleading `maxUnavailable: 0 # Maximum 1 pod` comments. | Pass the parameterized IAM **role name only** to `EC2NodeClass.spec.role` (or `spec.instanceProfile`), enforce subnet tags in VPC, scope SQS `aws:SourceArn`, filter EventBridge rules, bound disruption budgets, size nodes for actual workload + add-on requests, keep PDB/HPA values & comments accurate. |
| **Observability Bugs** | Never use single `$1` (`__param_$1`) in Collector Prometheus relabeling, set `insecure_skip_verify: true`, leave `pprof`/`zpages` on `0.0.0.0` or `debug: detailed` in prod, leave unused `otlp` receiver on metrics collector, hardcode a single CW log stream name, expose AMG publicly without VPC config, mismatch AMP workspace IDs across files, gate `inject-sdk` behind `podAnnotations`/`metrics.enabled`, or typo `OPENTELEMTRY` / legacy `extensions` API group. | Use `$$1` escaping, verify TLS via SA CA cert, disable/localhost-bind `pprof`/`zpages`, remove prod `debug` exporter, dynamic `${K8S_NODE_NAME}` log streams, AMG `vpc_configuration`, single AMP output source of truth, unconditional OTel annotation block, `networking.k8s.io/ingresses`. |
| **Helm, Containers & CI/CD** | Never default Helm image tag to `.Chart.Version` instead of `.Chart.AppVersion`, point install scripts to non-existent `charts/` dir, confuse `cart` vs `carts`, leave `1.2.4` tags mixed with `1.3.0`, mismatch ALB healthcheck (`liveness` vs `readiness`), drop `ATTRIBUTION.md` via rename bug, use `--chown=node:node` on AL2023 `appuser`, omit `orders -> rabbitmq` healthcheck, use fake `exit 0` healthcheck, pass Tomcat env var to Netty `ui`, build Dockerfile twice per push, omit `aud`/exact `sub` in GitHub OIDC, push directly to `main` without tests/scan, install unpinned `stable` ArgoCD, print admin password, or use `--insecure`. | Decouple `version` from `appVersion: 1.3.0`, verify script paths & `carts` release name, standardize `1.3.0` + `/actuator/health/readiness`, fix Dockerfile COPY/chown/healthchecks & Compose ordering, single Buildx multi-arch build + test + scan + immutable `sha-<short>` tag, OIDC `aud`+exact `sub`, PR-based values bump, pinned ArgoCD + TLS/SSO/RBAC/`AppProject`/`retry`, manage all 5 services. |
| **Teardown & Docs** | Never destroy OTel Terraform *before* deleting Collector/Instrumentation CRs, forget `terraform init` in destroy scripts, forget pre-destroy ALB/PVC/DNS/ArgoCD cleanup, hardcode AZ names in `check-topology.sh`, omit Go from architecture summaries, or copy broken `README` commands (`kubectl -R -f` missing `delete`, `-p 8888:80` instead of `8888:8080`, `/catalogue` instead of `/catalog/products`). | Follow exact Phase 8 reverse teardown order, parameterize AZs via `kubectl`, keep READMEs/runbooks generated/verified against live manifests. |

---

## 8. Definition of Done / Acceptance Checklist

- [ ] **Cross-Cutting:** Zero literal secrets, account IDs, bucket suffixes, real emails, domains, or endpoints committed; `.gitignore` active; zero `*.tfstate*` tracked; `tflint`/`checkov`/`trivy`/`shellcheck` pass; `.terraform.lock.hcl` committed across all layers; `low-cost` and `production` configs cleanly separated via `env/*.tfvars` + `backend/*.hcl` + `gitops/values/*`.
- [ ] **Phase 0:** Temporary AWS SSO/OIDC creds verified; pinned CLIs present; Public ECR auth works; AWS Budget configured.
- [ ] **Phase 1:** S3 native lockfile (`use_lockfile = true`) working; TF `>= 1.12.0` everywhere; VPC subnets, NAT count (`1` vs `3`), VPC endpoints, and K8s/Karpenter tags verified.
- [ ] **Phase 2:** EKS `API` auth, KMS secrets encryption, IMDSv2 Launch Template, encrypted `gp3`, CW retention, clean Pod Identity (no `service_account_role_arn` conflicts), vendored LBC policy, scoped ExternalDNS IAM + `domainFilters`/`txtOwnerId`, pinned add-ons all `ACTIVE`.
- [ ] **Phase 3:** All 5 AWS backing services reachable privately via Pod Identity; zero secret TF outputs; per-service Secrets Manager secrets; Catalog RDS encrypted; Redis TLS/auth (`production`); SQS DLQ + KMS; DynamoDB `CREATE_TABLE="false"` in `<DYNAMODB_REGION>`.
- [ ] **Phase 4:** Karpenter `v1.x` provisions & consolidates On-Demand and Spot private nodes (encrypted EBS, IMDSv2 hop 2); `aws:SourceArn` SQS policy; Spot interruption drill passes obeying PDB; HPA v2 + dual `TopologySpreadConstraints` behave per profile.
- [ ] **Phase 5:** All 5 Helm charts lint/render cleanly; `appVersion` tag decoupled; ALB HTTPS + `ssl-redirect: '443'` + readiness health check + ExternalDNS live; `/topology` & end-to-end UI checkout smoke test (order persisted + SQS event published) pass.
- [ ] **Phase 6:** `cert-manager` + ADOT + node-exporter + kube-state-metrics active; Traces visible in X-Ray; dynamic CW log streams populated; `verify-amp-metrics.sh` returns live metrics (with `$$1` & TLS verification fixed); AMG (if enabled) uses VPC config/SSO/IaC dashboards; zero `debug: detailed` or public `pprof`/`zpages` in `production`.
- [ ] **Phase 7:** All 5 services wired to GitHub Actions OIDC (`aud` + exact `sub`) running tests + scan + single multi-arch Buildx push (`sha-<short>`) + PR/protected values bump; pinned ArgoCD (TLS/SSO/RBAC/`AppProject`/`retry`) reconciles all 5 apps with verified `selfHeal`.
- [ ] **Phase 8:** Full reverse teardown (`destroy-all.sh`) leaves zero orphaned ALBs, NATs, EIPs, Karpenter nodes, EBS volumes, ENIs, or Route 53 records; DR restore steps documented & validated.

---

## 9. Traceability Matrix (Source Modules `01`–`21` → Master Prompt Phase)

| Source Module / Artifact | Scope Covered in Source Repo | Master Prompt Mapping |
|---|---|---|
| `01-Project-Files` (`Code-Backup-1.2.4`, `1.3.0`) | Retail Store sample app source, schemas, APIs, v1.2.4→1.3.0 diffs | Section 4 (standardized on `v1.3.0`) |
| `02_Docker_Commands` | EC2 Docker setup, pull/run, tag/push to Hub/GHCR | Section 5.1, 5.3 & Phase 0 |
| `03_Docker_Files` | Multi-stage AL2023 Java Dockerfile, non-root, caching | Section 5.1 |
| `04_Docker_Compose` | 10-container local Compose stack, healthcheck ordering | Section 5.2 |
| `05_Docker_Buildx` | QEMU binfmt, multi-arch `amd64`/`arm64` OCI index | Section 5.3 & Phase 7 |
| `06_Terraform_Basics` (`06_01`–`06_07`) | Tools, S3 native-lock backend, VPC module, `tfvars` | Phases 0 & 1 |
| `07_Terraform_EKS_Cluster` | Base VPC + EKS cluster, managed NG, API auth, logs | Phase 2 |
| `08_Kubernetes_Foundation` (`08_01`–`08_05`) | Pods, Deployments, Services, ConfigMaps, StatefulSet | Section 4.5, Phase 5 |
| `09_Kubernetes_Secrets` (`09_01`–`09_04`) | Pod Identity, Secrets Store CSI + ASCP, `SecretProviderClass` | Phases 2, 3 & 5 |
| `10_Kubernetes_Storage` (`10_01`–`10_03`) | EBS CSI driver, `ebs-sc`, EBS PVC, RDS MySQL intro | Phases 2 & 3 |
| `11_Kubernetes_Ingress` (`11_01`–`11_03`) | LBC, HTTP/HTTPS ALB Ingress, ACM TLS (upgraded `1.2.4`→`1.3.0`) | Phases 2 & 5 |
| `12_Helm` (`12-01`–`12-05`) | OCI charts, custom values, `releaseInfo` CM, ECR publish | Phase 5 |
| `13_Terraform_EKS_Cluster_with_AddOns` | Integrated EKS + Pod Identity + LBC + EBS CSI + Secrets CSI | Phase 2 |
| `14_RetailStore_Microservices_with_AWS_Data_Plane` | Full AWS data plane TF + K8s manifests + verification pods | Phase 3 |
| `15_Terraform_EKS_Cluster_ExternalDNS` | EKS + ExternalDNS add-on | Phase 2 (hardened w/ scoped IAM & `configuration_values`) |
| `16_RetailStore_Microservices_ExternalDNS` | Ingress + ACM HTTPS + ExternalDNS annotations | Phase 5 |
| `17_Autoscaling_Karpenter` (`17_01`–`17_04`) | Karpenter v1.8.2, On-Demand/Spot pools, Spot interruption drill | Phase 4 |
| `18_Autoscaling_HPA` | Metrics Server, HPA v2, PDB, `ScheduleAnyway` vs `DoNotSchedule` | Phases 2, 4 & Section 2.2 |
| `19_Helm_RetailStore_AWS_Dataplane` | Customized v1/v2 Helm charts, AWS data plane, `check-topology.sh` | Phases 3 & 5 |
| `20_Observability_OpenTelemetry` (`20_01`–`20_04`) | `cert-manager`, ADOT, X-Ray traces, CW logs, AMP/AMG | Phase 6 |
| `21_DevOps_CICD` (`21_01`–`21_04`) | GitHub Actions OIDC → ECR, ArgoCD install & Helm App, E2E flow | Phase 7 |
| `AWS_Cost_Estimates_DevOps_Course_V5.md` | Unit rates, `$30–50` lab model, Spot savings, `$50` budget | Section 2.3, Phases 0 & 8 |
| `docs/GIT-TROUBLESHOOTING-GUIDE.md`, `.gitignore`, `git-deploy.sh` | Git hygiene (replaces blind `git-deploy.sh`) | Section 1, Phase 0 & Section 7 |
| *Previewed only (no source dirs):* `22` Gateway API, `23` Istio | Future roadmap (out of baseline scope) | Optional extension beyond Phase 8 |
````
