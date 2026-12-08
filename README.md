# Rice Mill Management System with AI-Based Price Alerts and Delivery Planning

A bilingual (Sinhala / English), cloud-based web application that digitises the daily operations of a small
rice mill in Sri Lanka: paddy purchasing, production, sales, delivery, credit and payroll, with AI-assisted
alerts and planning to support the owner's decisions.

> IS 3920 – Individual Project on Business Solutions, Faculty of Information Technology, University of Moratuwa (2026)

## The problem

Small rice mills in Sri Lanka still run on handwritten notebooks. In the mill studied for this project:

- Cash purchases and sales are not recorded.
- Credit is struck off once paid, so the payment history is lost.
- Stock is estimated by counting bags.
- The owner cannot see how much paddy a farmer supplied, what a shop bought before, who owes whom, or how a production batch performed.
- Paddy prices follow government policy and change often, so margins can shrink without being noticed.

The owner is not comfortable with English, so the system must work in Sinhala as well.

## The solution

A responsive web app for the mill owner (the only user), usable on a phone during deliveries.
The server calculates every figure; a large language model only **explains** the numbers (it never computes them).

### Modules

| Module | What it does |
|---|---|
| **M1 Procurement & paddy inventory** | Farmers/suppliers, paddy purchases with price per kg saved on every purchase, price history and trends, low-stock alerts, farmer statements, payable aging |
| **M2 Production & rice inventory** | Parboiled/raw batches, yield analytics and low-yield alerts, production planner, cost per kg of rice, stock and reservation |
| **M3 Sales, orders & delivery** | Orders and stock reservation, credit-limit control, delivery runs with route sequencing, delivery-time payment collection, invoices and delivery notes |
| **M4 Finance & payroll** | Part payments, receivable/payable aging, expenses, daily cash book, salary rules and payslips, audit trail |
| **M5 AI intelligence** | Price-change and margin-squeeze alerts, weekly/monthly summaries, daily brief, read-only business assistant in Sinhala or English |
| **M6 Reports & dashboard** | Owner dashboard, reports with PDF/Excel export, alert centre |

### Key design principles

- Every purchase, sale and payment is recorded, with the **price saved on each transaction**.
- Financial records are **never deleted**: they are voided with a reason and logged in an audit trail.
- Server-side calculations only; the LLM is called from the server and uses read-only tools.
- Full **Sinhala and English** interface, documents and AI explanations.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, next-intl |
| Backend | NestJS (TypeScript), Prisma |
| Database | PostgreSQL |
| Security | JWT authentication, hashed passwords, rate limiting |
| AI | LLM API (server-side only), scheduled jobs for price and stock alerts |
| Cloud | AWS (hosting, managed database, backups) |

## Repository structure

```
apps/
  api/            NestJS API + Prisma schema (apps/api/prisma/schema.prisma)
  web/            Next.js web application
docs/
  architecture.md System architecture
  db-schema.md    Database design (from the EER diagram)
  specs/          Per-module specs (spec.md, design.md, implementation.md)
  meetings/       Mentor/supervisor meeting notes
CLAUDE.md         Project rules for AI coding tools
```

## Getting started

> Setup instructions will be added once the apps are scaffolded (milestone **M0 Setup**).

Planned prerequisites: Node.js LTS, pnpm, PostgreSQL.

```bash
cp .env.example .env      # then fill in the values
pnpm install
```

## Project management

Work is tracked on the GitHub Project board (Backlog → Ready → In Progress → In Review → Done),
with one milestone per module.
