<div align="center">

<a href="https://daviddevd.github.io/pauloramos.github.io/">
  <img src="./assets/profile-hero.svg" alt="Paulo Ramos — Fullstack Developer · DevOps & Cloud · Applied AI" width="100%" />
</a>

<br />

[![Portfolio PT-BR](https://img.shields.io/badge/PORTFOLIO_PT--BR-0b2f20?style=for-the-badge&logo=nextdotjs&logoColor=cfeee0)](https://daviddevd.github.io/pauloramos.github.io/)
[![Portfolio EN-US](https://img.shields.io/badge/PORTFOLIO_EN--US-11402c?style=for-the-badge&logo=globe&logoColor=6ee7b7)](https://daviddevd.github.io/pauloramos.github.io/en/)
[![Live Prod VDS.NET](https://img.shields.io/badge/LIVE_PROD_VDS.NET-1a5a40?style=for-the-badge&logo=vercel&logoColor=ffffff)](https://vdstelecom.com.br/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0b2f20?style=for-the-badge&logo=linkedin&logoColor=cfeee0)](https://linkedin.com/in/paulo-ramos-b605a9209)
[![Resume EN](https://img.shields.io/badge/RESUME_EN-0d0f0e?style=for-the-badge&logo=adobeacrobatreader&logoColor=6ee7b7)](https://daviddevd.github.io/pauloramos.github.io/resume.pdf)
[![Currículo PT](https://img.shields.io/badge/CURRÍCULO_PT-0d0f0e?style=for-the-badge&logo=adobeacrobatreader&logoColor=cfeee0)](https://daviddevd.github.io/pauloramos.github.io/curriculo.pdf)
[![Email](https://img.shields.io/badge/EMAIL-11402c?style=for-the-badge&logo=gmail&logoColor=f4b966)](mailto:davifd642@gmail.com)

<br />

[![Portfolio CI & Deploy](https://github.com/DavidDevd/pauloramos.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/DavidDevd/pauloramos.github.io/actions/workflows/deploy.yml)
&nbsp;
**Simões Filho, Bahia, Brazil (UTC−3)** · Open to **Fullstack Developer** roles (remote / hybrid) with **DevOps & Cloud** depth

</div>

---

## Evidence Over Claims

I design and build **end-to-end web products, scalable APIs and relational databases**, taking software all the way to production with **Cloud/DevOps automation, container hardening, supply-chain security and observability**.

Every claim on this profile and in my [portfolio](https://daviddevd.github.io/pauloramos.github.io/en/) follows a strict **`verified-only`** policy:
- **Production experience is kept strictly separate from hands-on case studies** — personal labs are never presented as jobs.
- **No invented metrics or arbitrary proficiency bars** — every number and tool maps directly to public source files, CI workflows or live production routes.
- **Known limits and trade-offs stay visible**, including bugs found and documented during my own audits.

<div align="center">
  <img src="./assets/delivery-architecture.svg" alt="End-to-End Delivery Architecture — Fullstack, CI & Supply Chain, Cloud & Infrastructure, Observability & Production" width="100%" />
</div>

---

## Live Production & Industry Experience

### **VDSNET (VDS Telecom)** · Tier 2 Technical Support & Production Web Delivery
*Oct 2024 – Present · Simões Filho, BA, Brazil · Telecom ISP*

- **Live Production Website — [vdstelecom.com.br](https://vdstelecom.com.br/):** Built the ISP's official customer-facing platform with **Next.js App Router, React, TypeScript and Tailwind CSS** — serving residential and corporate fiber customers across Simões Filho, São Caetano and Camaçari with city-segmented plans (`100 MB`–`1 GB`), interactive ZIP coverage flow (`/cobertura`), contextual regional WhatsApp routing, SEO OpenGraph metadata and PWA manifest. *(Private employer repository; publicly verifiable at live production routes.)*
- **Production Operations & Incident Response:** Troubleshooting TCP/IP networks, routers and ONTs/ONUs under real operational pressure — isolating root causes before acting and escalating with structured evidence.

---

## Auditable Case Studies & Production Systems

Five public repositories audited against source code — each documented with architecture diagrams, ADRs, rejected alternatives, trade-offs and failure runbooks — plus the portfolio itself operated as a production delivery system.

| System | Domain | Core Stack | Verified Proof | Case Study |
| :--- | :--- | :--- | :--- | :---: |
| **[FlowStock](https://github.com/DavidDevd/flowstock-public)** | Fullstack SaaS & DevSecOps | `Python` `FastAPI` `React` `TypeScript` `PostgreSQL 17` `Caddy` `Docker` `Trivy` `Syft` | **46 automated tests** (`84.97%` backend coverage), 3-track CI, blocking Trivy `HIGH/CRITICAL` gate, SPDX SBOM, 3 ADRs, RBAC & server-side sessions | [Read Case](https://daviddevd.github.io/pauloramos.github.io/en/projects/flowstock/) |
| **[Evidence-First Portfolio](https://github.com/DavidDevd/pauloramos.github.io)** | Production Web System | `Next.js 15` `React 19` `TypeScript` `Tailwind` `Vitest` `Playwright` `axe-core` `Lighthouse CI` | **7 CI gates** (lint, strict types, format, unit, static build, E2E + WCAG 2.2 AA, Lighthouse), build-once-promote artifact & live commit/run provenance | [Live Site](https://daviddevd.github.io/pauloramos.github.io/) |
| **[Project Korp](https://github.com/DavidDevd/http-server-projeto-korp)** | Platform & Observability | `Go` `NGINX` `Docker Compose` `Ansible` `Prometheus` `Grafana` | Hardened static Go binary (non-root, read-only rootfs), **4/4 healthchecks**, Grafana provisioned as code & verifying Ansible playbook (`up==1`) | [Read Case](https://daviddevd.github.io/pauloramos.github.io/en/projects/projeto-korp/) |
| **[AWS Multi-Env IaC](https://github.com/DavidDevd/Configuracao-de-Infraestrutura-Multi-Ambiente)** | Cloud Infrastructure | `Terraform` `AWS` `VPC` `ALB` `EC2 ASG` `S3` `DynamoDB` `SSM` | **4 reusable modules**, 3 isolated states (`dev`/`staging`/`prod`), encrypted S3 + DynamoDB lock, mandatory IMDSv2 & **SSH-free prod via SSM** | [Read Case](https://daviddevd.github.io/pauloramos.github.io/en/projects/aws-multi-environment-iac/) |
| **[AWS CI/CD Pipeline](https://github.com/DavidDevd/devops.ci.api)** | Keyless Cloud Delivery | `FastAPI` `GitHub Actions` `OIDC` `Docker` `Amazon ECR` `App Runner` | **6 chained jobs**, **0 static AWS keys** (OIDC federation), short-SHA ECR tags & dev `/health` gate before prod · [Companion IaC](https://github.com/DavidDevd/devops.ci.iac) | [Read Case](https://daviddevd.github.io/pauloramos.github.io/en/projects/aws-ci-cd-pipeline/) |
| **[Kubernetes App Stack](https://github.com/DavidDevd/desafio-kubernetes)** | Container Orchestration | `Kubernetes` `Kind` `FastAPI` `PostgreSQL 15` `HPA` | **3-node cluster**, cross-namespace DNS isolation, secret templates excluded from Git, PV/PVC, HPA (`65%` CPU, `1–5` replicas) & documented probe audit | [Read Case](https://daviddevd.github.io/pauloramos.github.io/en/projects/kubernetes-application-stack/) |

<details>
<summary><strong>Additional Public Repositories (Backend, Containers & AI Architecture Specs)</strong></summary>
<br />

- **[Trabalho_Dev_Web_Back-End_UNINTER](https://github.com/DavidDevd/Trabalho_Dev_Web_Back-End_UNINTER)** — Baozi Store REST API built with `Java 21`, `Spring Boot 3.3`, `Spring Data JPA` and `H2` (UNINTER).
- **[devops.ci.iac](https://github.com/DavidDevd/devops.ci.iac)** — Companion `Terraform` infrastructure for `devops.ci.api` (Amazon ECR, IAM OIDC roles & AWS App Runner).
- **[docker-multi-container-api](https://github.com/DavidDevd/docker-multi-container-api)** — Multi-container `Node.js` REST API + `PostgreSQL` Compose stack with isolated networking and persistent volumes.
- **[ai-development-team](https://github.com/DavidDevd/ai-development-team)** — Multi-agent software engineering workflow concept (`CrewAI` / `Python`) defining explicit roles, handoffs and quality gates.

</details>

---

## Engineering Pillars

| `01 // CORE FOCUS` <br /> **Fullstack Engineering** | `02 // DIFFERENTIATOR 01` <br /> **DevOps & Cloud** | `03 // DIFFERENTIATOR 02` <br /> **Applied AI & LLMOps** |
| :--- | :--- | :--- |
| End-to-end web products, accessible interfaces, clean REST APIs and relational persistence. | Reproducible IaC, hardened containers, keyless CI/CD, supply-chain security and production observability. | Practical AI architecture built on deterministic platform foundations under a strict `verified-only` policy. |
| `TypeScript` · `React` · `Next.js` · `Python` · `FastAPI` · `Go` · `Java` · `PostgreSQL` | `AWS` · `Azure` · `Docker` · `Kubernetes` · `Terraform` · `Ansible` · `OIDC` · `Trivy` · `SBOM` · `Prometheus` · `Grafana` | `LLM Agents` · `RAG` · `Guardrails` · `CI Evals` · `LLMOps` *(planned runtime layers clearly marked in case studies)* |

---

## Evidence-Mapped Stack Matrix

Every technology below links directly to where it is proven in public code or live production:

| Layer | Technologies | Verified Evidence |
| :--- | :--- | :--- |
| **Fullstack & Application** | `TypeScript`, `React`, `Next.js`, `Tailwind CSS`, `Python`, `FastAPI`, `Go`, `Java / Spring Boot`, `PostgreSQL` | [vdstelecom.com.br](https://vdstelecom.com.br/) · [FlowStock](https://github.com/DavidDevd/flowstock-public) · [Portfolio](https://github.com/DavidDevd/pauloramos.github.io) · [Korp](https://github.com/DavidDevd/http-server-projeto-korp) · [UNINTER API](https://github.com/DavidDevd/Trabalho_Dev_Web_Back-End_UNINTER) |
| **Cloud & IaC** | `AWS` (VPC, ALB, EC2 ASG, ECR, App Runner, IAM, SSM, CloudWatch), `Terraform`, `Ansible` | [AWS Multi-Env IaC](https://github.com/DavidDevd/Configuracao-de-Infraestrutura-Multi-Ambiente) · [AWS CI/CD](https://github.com/DavidDevd/devops.ci.api) · [CI IaC](https://github.com/DavidDevd/devops.ci.iac) · [Korp](https://github.com/DavidDevd/http-server-projeto-korp) |
| **Containers & Orchestration** | `Docker` (multi-stage, non-root, read-only rootfs), `Docker Compose`, `Kubernetes (Kind, HPA, Probes)` | [FlowStock](https://github.com/DavidDevd/flowstock-public) · [Korp](https://github.com/DavidDevd/http-server-projeto-korp) · [K8s Stack](https://github.com/DavidDevd/desafio-kubernetes) |
| **CI/CD & Supply Chain** | `GitHub Actions`, `OIDC`, `Trivy`, `Syft (SPDX SBOM)`, `Dependabot`, `SHA digest pinning`, `Pytest`, `Vitest`, `Playwright`, `axe-core`, `Lighthouse CI` | [Portfolio](https://github.com/DavidDevd/pauloramos.github.io) · [FlowStock](https://github.com/DavidDevd/flowstock-public) · [AWS CI/CD](https://github.com/DavidDevd/devops.ci.api) |
| **Observability & Operations** | `Prometheus`, `Grafana`, `NGINX`, `Caddy`, `Linux`, `TCP/IP`, Incident Response & Root-Cause Isolation | [Korp](https://github.com/DavidDevd/http-server-projeto-korp) · [FlowStock](https://github.com/DavidDevd/flowstock-public) · VDSNET N2 |

---

## How I Work

1. **Verification is part of shipping** — A deploy only finishes when health, contracts and telemetry confirm the expected state. *"It runs locally"* is never done.
2. **Least privilege by default** — Server-side sessions, RBAC, keyless OIDC instead of static keys, SSH-free production via SSM and non-root / read-only containers.
3. **Production only after proof** — Automated gates at every step: tests before builds, dev health checks before production promotion, build-once-promote artifacts.
4. **Every decision has a written why** — ADRs, rejected alternatives, known trade-offs and failure runbooks versioned right next to the code.

---

## Education

- **Systems Analysis and Development (Associate Degree)** — *UNINTER* *(in progress, expected 07/2027)*
- **DevOps Program** — *Rocketseat* *(completed in 2026)*

---

<div align="center">

### Let's Build Together

Open to **Fullstack Developer** opportunities (with strong **DevOps/Cloud** and **Applied AI** ownership), remote or hybrid.

[**Portfolio (PT-BR)**](https://daviddevd.github.io/pauloramos.github.io/) · [**Portfolio (EN-US)**](https://daviddevd.github.io/pauloramos.github.io/en/) · [**LinkedIn**](https://linkedin.com/in/paulo-ramos-b605a9209) · [**Email**](mailto:davifd642@gmail.com) · [**Resume (EN)**](https://daviddevd.github.io/pauloramos.github.io/resume.pdf) · [**Currículo (PT)**](https://daviddevd.github.io/pauloramos.github.io/curriculo.pdf)

</div>
