### — FinanVault

Baseado na arquitetura do back-end em Node.js, TypeScript, Fastify, Prisma e MongoDB[cite: 10]:

```markdown
# FinanVault — API e Sistema de Gestão Financeira Pessoal *(Em Desenvolvimento)*

Sistema web auto-hospedado (*self-hosted*) de gestão financeira pessoal, projetado com foco em segurança, integridade transacional e agilidade no lançamento de contas, transferências e faturas de cartão de crédito.

> 🚧 **Status do Projeto:** Back-end MVP implementado e validado em TypeScript (`strict`). Front-end em React + Vite + Tailwind (PWA) planejado para a próxima etapa.

## Destaques Técnicos e Arquitetura

- **Segurança em Camadas:** Hashing de senha e PIN com **Argon2**, autenticação via **JWT armazenado em Cookies `HttpOnly`** com expiração curta (15 min) e validação rigorosa de payloads/parâmetros com **Zod**.
- **Integridade Transacional (ACID) em NoSQL:** MongoDB 4.4 configurado em modo **Replica Set (`rs0`)** via Docker Compose para viabilizar transações atômicas (`prisma.$transaction`) no **Prisma ORM** — garantindo consistência entre saldos de contas, transferências e faturas.
- **Motor de Cartões e Parcelamento Automático:** Cálculo automático do mês de faturamento com base no dia de fechamento (`closingDay`), gerando parcelas vinculadas às faturas futuras (criadas sob demanda via `upsert`) e agrupadas por `UUID`.
- **Restrição Real de Infraestrutura:** Container configurado com `mongo:4.4` para compatibilidade com processadores sem suporte a instruções AVX em ambiente de Home Server Linux.

## Stack Tecnológica

- **Back-end:** Node.js, TypeScript (`strict`), Fastify 5 (`@fastify/jwt`, `@fastify/cookie`, `@fastify/cors`)
- **Banco de Dados & ORM:** MongoDB 4.4 (Replica Set), Prisma ORM 6
- **Segurança & Validação:** Argon2, Zod 4
- **Infraestrutura:** Docker, Docker Compose, Ubuntu Server, Tailscale VPN
- **Front-end *(planejado)*:** React, Vite, TypeScript, Tailwind CSS, PWA

## Endpoints Implementados

- **Autenticação (`/api/auth`):** `GET /status`, `POST /setup`, `POST /login`, `POST /unlock-pin`, `POST /logout`, `GET /me`
- **Contas (`/api/accounts`):** `GET /` (listagem + saldo consolidado), `POST /` (`WALLET`, `CHECKING`, `SAVINGS`, `INVESTMENT`)
- **Movimentações (`/api/transactions`):** `GET /` (filtro por mês/ano e totais ignorando transferências), `POST /` (`INCOME`, `EXPENSE`, `TRANSFER` com atualização atômica de saldos)
- **Cartões e Faturas (`/api/cards`):** `GET /`, `POST /`, `GET /:id/invoices`, `POST /:id/purchases` (à vista ou parcelado em até 48x), `POST /invoices/:invoiceId/pay` (pagamento atômico)

## Como Executar Localmente

1. Suba o container do MongoDB (Replica Set):
   ```bash
   docker compose up -d