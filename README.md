<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-dark.png">
  <img src="docs/brand/logo-light.png" alt="GatuVault" width="120">
</picture>

# GatuVault

**Controle financeiro colaborativo, organizado por contexto.**

[**gatuvault.gatunado.com.br**](https://gatuvault.gatunado.com.br) · 🇧🇷 Português · [🇺🇸 English](README.en.md)

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Nuxt 4](https://img.shields.io/badge/Nuxt-4-00DC82?logo=nuxt&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-claude.ai%20%7C%20ChatGPT-black)
![Status](https://img.shields.io/badge/status-em%20produção-success)

</div>

> Este repositório é uma **vitrine** do GatuVault. O código-fonte é privado; aqui estão o produto, a arquitetura e as principais decisões de engenharia.

---

![Página inicial do GatuVault](docs/screenshots/landing.png)

## O que é

O GatuVault organiza as finanças em **vaults**: espaços isolados e compartilháveis (casa, viagem, pessoal, um projeto) onde se registram despesas, receitas e investimentos. Cada vault tem seus próprios saldos, categorias, cartões e colaboradores, com permissões definidas por pessoa.

Não é banco nem agregador de contas: é uma ferramenta de registro e organização, feita para ser usada **em conjunto**, com parceiro, família ou grupo.

É um SaaS completo e em produção: cadastro, assinatura paga, e-mails transacionais, painel administrativo e integração com assistentes de IA.

## Funcionalidades

| | |
|---|---|
| 🗂️ **Vaults por contexto** | Cada área da vida isolada, com troca instantânea entre vaults |
| 👥 **Colaboração com permissões** | Convite por link; permissões de ver, lançar, editar e excluir por membro |
| 💸 **Lançamentos** | Despesa, receita e investimento, com parcelamento, filtros e anexos (comprovantes) |
| 🔁 **Recorrentes** | Cadastrados uma vez e gerados automaticamente na data |
| 💳 **Cartões e faturas** | Ciclo de fechamento e vencimento, fatura por ciclo e pagamento registrado |
| 📈 **Projeção** | Saldo futuro considerando recorrências, vencidos e a vencer |
| 🎯 **Orçamentos** | Metas mensais ou por projeto, com consumo por categoria |
| ⚖️ **Divisão e acerto** | Quem pagou, quanto cada um deve e acerto entre membros; caixa comum |
| 📬 **Resumo semanal** | E-mail de segunda com o que vence na semana e o que está atrasado |
| 🤖 **Conexão com IA (MCP)** | Consultar saldos e registrar lançamentos conversando com o Claude ou o ChatGPT |
| 🌐 **Bilíngue** | Português e inglês |
| 🛠️ **Painel administrativo** | Usuários, planos editáveis sem deploy, assinaturas, auditoria e saúde do sistema |

![Funcionalidades](docs/screenshots/features.png)

## Arquitetura

Duas aplicações desacopladas, cada uma com seu repositório, pipeline e servidor.

```mermaid
flowchart LR
    U([Navegador]) -->|HTTPS| F
    AI([Claude / ChatGPT]) -->|MCP + OAuth 2.1| A

    subgraph Front["Servidor do front"]
        F[Nuxt 4 / Nitro<br/>SPA + proxy /api]
    end

    subgraph Back["Servidor da API"]
        A[ASP.NET Core 10<br/>Clean Architecture]
        W[Serviços em segundo plano<br/>recorrências · resumo semanal]
    end

    F -->|proxy server-to-server| A
    A --> DB[(PostgreSQL)]
    W --> DB
    A --> S3[(Object Storage<br/>anexos)]
    A --> ST[Stripe<br/>assinaturas]
    A --> RS[Resend<br/>e-mail]
    ST -.->|webhooks| A
```

- **O front não tem regra de negócio.** Ele renderiza e cuida da experiência; tudo o que é decisão vive na API.
- **Sessão same-origin.** O navegador só fala com o domínio do app; o Nitro repassa `/api` para a API em outro servidor e reescreve o cookie de sessão para o domínio do app. Resultado: sem CORS e sem cookie de terceiros.
- **API em Clean Architecture**, em quatro camadas: `Domain → Application → Infrastructure → API`. Casos de uso explícitos (um por operação), validação com FluentValidation e repositórios atrás de interfaces.

### Modelo de domínio (simplificado)

```mermaid
erDiagram
    USER ||--o{ VAULT_MEMBER : participa
    VAULT ||--o{ VAULT_MEMBER : tem
    VAULT ||--o{ TRANSACTION : contem
    VAULT ||--o{ CATEGORY : define
    VAULT ||--o{ CREDIT_CARD : possui
    CREDIT_CARD ||--o{ INVOICE : fecha
    TRANSACTION }o--|| CATEGORY : classifica
    TRANSACTION ||--o{ TRANSACTION_SPLIT : divide
    TRANSACTION ||--o{ ATTACHMENT : anexa
    VAULT ||--o{ BUDGET : planeja
    USER ||--o| SUBSCRIPTION : assina
    SUBSCRIPTION }o--|| PLAN : de
```

## Stack

**Back-end:** .NET 10 · ASP.NET Core · Entity Framework Core 10 · PostgreSQL (Npgsql) · FluentValidation · BCrypt · JWT · Stripe.net · Resend · AWS SDK (S3) · ModelContextProtocol · xUnit + Moq

**Front-end:** Nuxt 4 · Vue 3 · TypeScript · Tailwind CSS 4 · shadcn-vue (Reka UI) · TanStack Query · Pinia · Zod · @nuxtjs/i18n · Vitest + Testing Library

**Infra:** Docker · GitHub Actions · GitHub Container Registry · Caddy (HTTPS automático) · Oracle Cloud

## Destaques de engenharia

**Segurança**
- Access token JWT de curta duração e refresh token opaco com **rotação**, em cookies `HttpOnly` + `Secure` + `SameSite`.
- Senhas com BCrypt; tokens de convite de uso único e com expiração.
- Autorização por vault em cada caso de uso: dono ou membro, e com a permissão exata para a operação.
- Rate limiting nos endpoints sensíveis (autenticação, OAuth, MCP).
- E-mail autenticado com SPF, DKIM e DMARC.
- LGPD: termos e política de privacidade, consentimento de cookies e exclusão de conta pelo próprio usuário.

**Pagamentos**
- Assinatura recorrente com Stripe Checkout e Portal do Cliente; o estado da assinatura é mantido por **webhooks**.
- Planos e limites definidos no banco e editáveis pelo painel admin, sem novo deploy.

**IA via MCP (Model Context Protocol)**
- Servidor MCP embutido na API, com ferramentas de leitura (vaults, saldos, projeção, gastos por categoria, faturas, acerto) e de escrita (criar lançamento, parcelado, recorrente, dar baixa). Nenhuma ferramenta apaga dados.
- Duas formas de conectar: **token pessoal** (Claude Code, Cursor, VS Code) e **OAuth 2.1** com o botão "Conectar" no claude.ai e no ChatGPT.
- Escopos de leitura e escrita escolhidos pelo usuário, e revogação a qualquer momento.

**Qualidade e entrega**
- Mais de **550 testes automatizados** na API (unidade e integração) e suíte de componentes no front.
- Lint e typecheck zerados no front, verificados no CI.
- CI/CD com GitHub Actions: build e testes, imagem Docker publicada no GHCR e deploy por SSH (`docker compose pull && up`). O build roda no CI porque os servidores são pequenos.
- Migrações do EF Core aplicadas na subida da API.

## Telas

| Página inicial | Planos |
|---|---|
| ![Página inicial](docs/screenshots/landing.png) | ![Planos](docs/screenshots/pricing.png) |

<!-- SCREENSHOTS-AREA-LOGADA -->

## Planos

Há um plano **gratuito** e planos pagos a partir de **R$ 9,90/mês**. Todos incluem todas as funcionalidades; o que muda é o número de vaults, colaboradores, links de convite e o espaço para anexos. Valores atuais em [gatuvault.gatunado.com.br/pricing](https://gatuvault.gatunado.com.br/pricing).

## Sobre o código

O código do GatuVault é privado por ser um produto comercial. Se você é recrutador ou está avaliando meu trabalho, posso mostrar o código e explicar as decisões em uma conversa: é só me chamar.

---

<div align="center">

Feito por [Ronan Flor](https://github.com/Laurindo70) · um produto **GatuNado**

<sub>© 2026 GatuNado. Todos os direitos reservados.</sub>

</div>
