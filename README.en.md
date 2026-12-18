<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-dark.png">
  <img src="docs/brand/logo-light.png" alt="GatuVault" width="120">
</picture>

# GatuVault

**Collaborative personal finance, organized by context.**

[**gatuvault.gatunado.com.br**](https://gatuvault.gatunado.com.br) · [🇧🇷 Português](README.md) · 🇺🇸 English

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Nuxt 4](https://img.shields.io/badge/Nuxt-4-00DC82?logo=nuxt&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-claude.ai%20%7C%20ChatGPT-black)
![Status](https://img.shields.io/badge/status-in%20production-success)

</div>

> This repository is a **showcase** for GatuVault. The source code is private; this page covers the product, the architecture and the main engineering decisions.

---

![GatuVault home page](docs/screenshots/landing.png)

## What it is

GatuVault organizes money into **vaults**: isolated, shareable spaces (home, a trip, personal, a project) where you record expenses, income and investments. Each vault has its own balances, categories, credit cards and members, with permissions set per person.

It is not a bank or an account aggregator. It is a tool for recording and organizing finances **together**, with a partner, family or group.

It is a complete SaaS running in production: sign-up, paid subscriptions, transactional email, an admin panel and an integration with AI assistants.

The product is in Brazilian Portuguese and English; prices are in BRL.

## Features

| | |
|---|---|
| 🗂️ **Vaults by context** | Each area of life kept apart, with instant switching between vaults |
| 👥 **Collaboration with permissions** | Invite by link; view, create, edit and delete permissions per member |
| 💸 **Transactions** | Expenses, income and investments, with installments, filters and attachments (receipts) |
| 🔁 **Recurring entries** | Set up once, created automatically on the due date |
| 💳 **Credit cards and statements** | Closing and due dates, one statement per cycle, payments recorded |
| 📈 **Projection** | Future balance including recurring, overdue and upcoming entries |
| 🎯 **Budgets** | Monthly or per-project targets, tracked by category |
| ⚖️ **Expense splitting** | Who paid, who owes what, and settling up between members; a shared fund |
| 📬 **Weekly digest** | A Monday email with what is due this week and what is overdue |
| 🤖 **AI connection (MCP)** | Check balances and record transactions by chatting with Claude or ChatGPT |
| 🌐 **Bilingual** | Portuguese and English |
| 🛠️ **Admin panel** | Users, plans editable without a deploy, subscriptions, audit log and system health |

![Features](docs/screenshots/features.png)

## Architecture

Two decoupled applications, each with its own repository, pipeline and server.

```mermaid
flowchart LR
    U([Browser]) -->|HTTPS| F
    AI([Claude / ChatGPT]) -->|MCP + OAuth 2.1| A

    subgraph Front["Front-end server"]
        F[Nuxt 4 / Nitro<br/>SPA + /api proxy]
    end

    subgraph Back["API server"]
        A[ASP.NET Core 10<br/>Clean Architecture]
        W[Background services<br/>recurring entries · weekly digest]
    end

    F -->|server-to-server proxy| A
    A --> DB[(PostgreSQL)]
    W --> DB
    A --> S3[(Object Storage<br/>attachments)]
    A --> ST[Stripe<br/>subscriptions]
    A --> RS[Resend<br/>email]
    ST -.->|webhooks| A
```

- **No business logic in the front-end.** It renders and handles the experience; every decision lives in the API.
- **Same-origin session.** The browser only talks to the app's domain; Nitro forwards `/api` to the API on another server and rewrites the session cookie to the app's domain. No CORS, no third-party cookies.
- **Clean Architecture API** in four layers: `Domain → Application → Infrastructure → API`. One explicit use case per operation, validation with FluentValidation, repositories behind interfaces.

### Domain model (simplified)

```mermaid
erDiagram
    USER ||--o{ VAULT_MEMBER : joins
    VAULT ||--o{ VAULT_MEMBER : has
    VAULT ||--o{ TRANSACTION : contains
    VAULT ||--o{ CATEGORY : defines
    VAULT ||--o{ CREDIT_CARD : owns
    CREDIT_CARD ||--o{ INVOICE : closes
    TRANSACTION }o--|| CATEGORY : "classified by"
    TRANSACTION ||--o{ TRANSACTION_SPLIT : "split into"
    TRANSACTION ||--o{ ATTACHMENT : has
    VAULT ||--o{ BUDGET : plans
    USER ||--o| SUBSCRIPTION : holds
    SUBSCRIPTION }o--|| PLAN : "of"
```

## Stack

**Back-end:** .NET 10 · ASP.NET Core · Entity Framework Core 10 · PostgreSQL (Npgsql) · FluentValidation · BCrypt · JWT · Stripe.net · Resend · AWS SDK (S3) · ModelContextProtocol · xUnit + Moq

**Front-end:** Nuxt 4 · Vue 3 · TypeScript · Tailwind CSS 4 · shadcn-vue (Reka UI) · TanStack Query · Pinia · Zod · @nuxtjs/i18n · Vitest + Testing Library

**Infrastructure:** Docker · GitHub Actions · GitHub Container Registry · Caddy (automatic HTTPS) · Oracle Cloud

## Engineering highlights

**Security**
- Short-lived JWT access token and opaque refresh token with **rotation**, in `HttpOnly` + `Secure` + `SameSite` cookies.
- Passwords hashed with BCrypt; single-use invite tokens that expire.
- Per-vault authorization in every use case: owner or member, with the exact permission the operation needs.
- Rate limiting on sensitive endpoints (authentication, OAuth, MCP).
- Email authenticated with SPF, DKIM and DMARC.
- LGPD (Brazil's data protection law): terms and privacy policy, cookie consent, and self-service account deletion.

**Payments**
- Recurring subscriptions with Stripe Checkout and the Customer Portal; subscription state is kept in sync by **webhooks**.
- Plans and limits live in the database and can be edited from the admin panel, with no deploy.

**AI over MCP (Model Context Protocol)**
- An MCP server built into the API, with read tools (vaults, balances, projection, spending by category, statements, settle-up) and write tools (create a transaction, installments, a recurring entry, mark as paid). No tool deletes data.
- Two ways to connect: a **personal token** (Claude Code, Cursor, VS Code) and **OAuth 2.1** with the "Connect" button in claude.ai and ChatGPT.
- The user picks read and write scopes and can revoke access at any time.

**Quality and delivery**
- More than **550 automated tests** in the API (unit and integration) and a component test suite in the front-end.
- Zero lint and type errors in the front-end, checked in CI.
- CI/CD with GitHub Actions: build and test, Docker image pushed to GHCR, deploy over SSH (`docker compose pull && up`). Builds run in CI because the servers are small.
- EF Core migrations applied when the API starts.

## Screens

| Home | Pricing |
|---|---|
| ![Home](docs/screenshots/landing.png) | ![Pricing](docs/screenshots/pricing.png) |

<!-- SCREENSHOTS-AREA-LOGADA -->

## Plans

There is a **free** plan, and paid plans start at **R$ 9.90/month**. Every plan includes every feature; what changes is the number of vaults, members, invite links and the attachment storage. Current prices at [gatuvault.gatunado.com.br/pricing](https://gatuvault.gatunado.com.br/pricing).

## About the code

GatuVault's source code is private because it is a commercial product. If you are a recruiter or are evaluating my work, I am happy to walk you through the code and the decisions behind it: just get in touch.

---

<div align="center">

Built by [Ronan Flor](https://github.com/Laurindo70) · a **GatuNado** product

<sub>© 2026 GatuNado. All rights reserved.</sub>

</div>
