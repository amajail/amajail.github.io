# Content — Projects

## Page title
Projects

## Note for Claude Code
Each project renders as a card with: title, client context, description, tech stack tags, and an optional highlight badge.

---

### Agent Management Platform
**Client: Big Four company (confidential) · CloudX · 2024–2025**
badge: [Featured]

An enterprise platform for managing AI agents that perform Retrieval-Augmented Generation (RAG),
consuming MCP tools and OpenAPI plugins. Built to scale across multiple business units
with full enterprise integration.

Highlights:
- RAG pipeline orchestration with MCP and OpenAPI plugin consumption
- Real-time agent status via SignalR
- Multi-team delivery across 5 teams in 4 countries
- Secure identity management with Microsoft Entra
- Event-driven architecture with Azure Service Bus

Stack: React · PostgreSQL · Azure Cosmos DB · AKS · Azure Functions · Service Bus ·
App Configuration · SignalR · Terraform · GitHub Actions · Microsoft Entra

---

### Enterprise Tax Platform
**Client: Big Four company (confidential) · Cognizant Softvision · 2022–2024**

A large-scale tax management platform for a global firm. Microservices architecture
with full Azure integration, Power BI reporting, and security hardening via SonarQube.

Highlights:
- SAFe PI planning across multicultural teams
- Redis caching for high-performance data access
- SonarQube security and code quality enforcement
- Power BI integration for executive reporting

Stack: .NET · REST APIs · Azure Functions · Service Bus · Redis · SQL · Power BI · SonarQube

---

### University Enterprise Platform
**Client: UADE · 2009–2020**

Long-running platform serving 20,000+ users. Evolved from a .NET monolith to an
Azure-hosted, scalable system with CI/CD automation, payment integration, and high-concurrency handling.

Highlights:
- Scaled to handle large concurrent user loads on Azure
- Automated CI/CD with Jenkins pipelines
- Oracle PL/SQL: procedures, packages, functions
- Payment gateway integration

Stack: .NET 4.8 · Oracle (PL/SQL) · Azure · Jenkins · REST APIs

---

---

## Personal projects

Three sibling apps that share one design system (`@amajail/ui`) and one tooling layer
(`amajail/dev-kit` — a common privacy scanner and git guard, so a rule written once is
enforced in all of them).

All three deployments sit behind GitHub auth because they hold real financial data, so
they carry a deployment note rather than a live link.

---

### my-finances
**Personal project · 2026** · repo: https://github.com/amajail/my-finances.adrimajail.com

Investment portfolio tracker for Argentine and US brokers. Clean/DDD architecture on Azure
Functions, with an MCP server that lets the portfolio be read and maintained conversationally.

Highlights:
- MCP server exposing audited read/write portfolio tools
- Domain layer of immutable, validated entities and value objects
- Scheduled weekday price refresh via timer-triggered function
- Per-instrument scaling for fixed income quoted per 100 nominales

Stack: Node · Azure Functions · Azure Table Storage · MCP · Astro · Tailwind v4 · Jest

---

### my-afip
**Personal project · 2025–2026** · repo: https://github.com/amajail/my-afip

Electronic invoicing automation against AFIP, the Argentine tax authority. Ingests crypto
exchange orders and issues the corresponding invoices through AFIP web services, unattended.

Highlights:
- AFIP WSFE electronic invoicing with certificate-based authentication
- Weekly unattended invoicing run on GitHub Actions
- Exchange ingestion pinned to a local run — cloud provider IPs are blocked
- Transient upstream failures no longer consume an order number

Stack: Node · Azure Functions · AFIP WSFE · Astro · Tailwind v4 · GitHub Actions

---

### my-expenses
**Personal project · 2026** · private repo and deployment

Expense analyser for Argentine bank and card statements. Parses PDFs from two banks into a
single ledger, then reports on it — built around the awkward realities of real statement layouts.

Highlights:
- PDF parsers verified against real statement layouts, not synthetic samples
- Content-hash primary key doubles as idempotent import deduplication
- Instalment tracking that keeps six identical monthly rows distinct
- Card payments excluded from totals so purchases are not double-counted

Stack: Python · FastAPI · pdfplumber · Azure Table Storage · Astro · Tailwind v4 · Chart.js

---

## Note
Add screenshots when available. Live links are deliberately omitted for the personal
projects: all three sit behind GitHub auth, and my-finances sets `noindex, nofollow`.
