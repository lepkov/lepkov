# Andrew Lepkov — Senior DevOps / Platform Engineer

**AWS · GCP · Kubernetes (CKA) · Terraform · GitOps · Observability as Code**

10+ years in IT infrastructure, 5+ in cloud-native DevOps and platform engineering on AWS and GCP.
I build internal developer platforms, IaC and CI/CD that cut deploy time and cloud cost —
and I run multi-agent AI engineering workflows — a Multica orchestrator dispatching
Hermes, Claude Code, Codex and Antigravity agents on GPT, Claude, DeepSeek and Gemini
models (model-routed via OmniRoute/MCP) — **without giving up engineering control**:
agents draft in isolated branches/worktrees, and code review, CI gates, linting,
secret scanning and human merge approval stay mandatory.

## Selected results

- **GCP Terraform platform** — 16 independent stacks delivered in 3 weeks instead of the planned 2 months; parent/child GitLab CI pipelines, least-privilege service accounts, FinOps labeling
- **QA / internal developer platform (AWS EKS, CDK)** — 99.99% SLA, −30% infrastructure cost (Kubecost), 100+ parallel tests, warm-standby disaster recovery (Velero, S3, Aurora)
- **Perimeter security as code** — Cloudflare/AWS WAF in Terraform across 12 DNS zones / ~171 records; L7 DDoS attack of 4.25M requests absorbed, 0 security incidents
- **Observability as Code** — 100% of monitoring in Terraform: 13 Grafana dashboards, 13 alert rule groups (VictoriaMetrics, Loki, Tempo, OpenTelemetry)
- **CI/CD standardization** — deploy time 90 → 50 minutes (−44%), −30% CI cost, 1,500+ lines of duplicated pipeline code removed across 20+ repositories
- **Developer onboarding 8× faster** — containerized local dev stack (Docker Compose + GitHub Codespaces) as a paved path

## Open source

- **9 merged PRs** to [OmniRoute](https://github.com/cheaper-inference/OmniRoute) (AI gateway) — translator, SSE/stream recovery, combo routing and provider fixes; several more PRs open upstream in OmniRoute and [hermes-agent](https://github.com/NousResearch/hermes-agent)

## Multi-agent workflow

My daily development runs as a small agent fleet under human control: Multica orchestrates tasks across Hermes, Claude Code, Codex and Antigravity agents — research and implementation are separate stages (Kanban DAG: research first, then implementation), each agent works on its own branch/worktree and routes model calls (GPT, Claude, DeepSeek, Gemini) through OmniRoute/MCP. Nothing merges itself into main: lint, tests, secret scanning (gitleaks) and my review gate every change — the same discipline I apply to production IaC.

## Featured projects

- [**ThermalMonitor**](https://github.com/lepkov/ThermalMonitor) — vibecoded Windows hardware monitor (PowerShell + LibreHardwareMonitor) with Telegram alerts, JSON-schema config, PSScriptAnalyzer linting and secret-free `.env.example` config
- [**eks-github-runners-infra**](https://github.com/lepkov/eks-github-runners-infra) — AWS CDK (TypeScript) reference infrastructure: private EKS with GitHub Actions self-hosted runners (ARC), Healenium/Selenium Grid, Aurora PostgreSQL, Argo CD GitOps, Kyverno/Istio/Kubecost behind feature flags, every version pinned
- [**TerraformLabs**](https://github.com/lepkov/TerraformLabs) — step-by-step AWS/Terraform labs: setup → networking/VPC → EC2 & SSH
- [**linux_scripts**](https://github.com/lepkov/linux_scripts) — daily-driver Linux administration and automation scripts
- [**windows_scripts**](https://github.com/lepkov/windows_scripts) — PowerShell administration and automation scripts

## Core stack

| Area | Tools |
|---|---|
| Cloud & CloudOps | AWS (EKS, Aurora, Lambda, VPC, IAM, KMS), GCP (Compute Engine, GCS, IAP), Cloudflare, FinOps (Kubecost) |
| Containers & GitOps | Kubernetes (CKA), Amazon EKS, Docker, Helm, Argo CD, Flux CD, Velero |
| IaC & configuration | Terraform (multi-root, remote state), AWS CDK, CloudFormation, Ansible (roles, Galaxy, Vault, lint) |
| CI/CD & DevSecOps | GitHub Actions (reusable/composite), GitLab CI/CD (parent/child), SonarQube, Snyk, OPA, Kyverno |
| Observability & SRE | Grafana as Code, Prometheus, VictoriaMetrics, Loki, Tempo, OpenTelemetry, Grafana Alloy/Faro, Datadog |
| Security & edge | Cloudflare/AWS WAF, L7 DDoS protection, OWASP Top 10, IAM least privilege, TLS/HSTS, VPC, Route 53 |
| Multi-agent AI engineering | Multica orchestration of Hermes, Claude Code, Codex, Antigravity agents; model routing via OmniRoute + MCP servers (GitLab, GCP, Cloudflare, Grafana, Jira); GPT, Claude, DeepSeek, Gemini models — with human review and CI gates |

## Certifications

- **Certified Kubernetes Administrator (CKA)** — Linux Foundation, 2025
- AWS Certified Solutions Architect – Associate, 2022
- AI Literacy Program — EPAM Systems, 2024

## Contact

- LinkedIn: [linkedin.com/in/andrew-lepkov](https://www.linkedin.com/in/andrew-lepkov/)
- Telegram: [@lepkov](https://t.me/lepkov)
- Email: andrew.lepkov@gmail.com

Languages: English (B2+), Russian (native). Remote, UTC+5.
