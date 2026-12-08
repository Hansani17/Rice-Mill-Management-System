# Project: Rice Mill Management System (IS 3920)

Bilingual (Sinhala/English) cloud web app for ONE user, a small rice mill owner. Digitises purchasing,
production, sales, delivery, credit and payroll, with AI-assisted alerts. Used on a phone during deliveries.

## Stack
- Web: Next.js (App Router) + React + TypeScript strict + next-intl (`si`, `en`) -> `apps/web`
- API: NestJS + TypeScript + Prisma -> `apps/api`
- DB: PostgreSQL (schema: `apps/api/prisma/schema.prisma`, explained in @docs/db-schema.md)
- Auth: JWT, hashed passwords (argon2/bcrypt), rate limiting, DTO validation (class-validator or Zod)
- AI: LLM API, server-side only. Scheduled jobs for price/stock alerts
- Cloud: AWS (hosting, managed Postgres, backups)

## Commands  (ASSUMED pnpm monorepo - adjust to the real setup)
- Install: `pnpm install`
- Dev: `pnpm --filter api dev` / `pnpm --filter web dev`
- Test one file: `pnpm --filter api test path/to/file`
- Before saying "done": `pnpm lint && pnpm typecheck && pnpm test`
- New migration: `pnpm --filter api prisma migrate dev --name <name>`

## Modules (code lives in `apps/api/src/<module>/`)
M1 procurement (partners, paddy purchases, paddy stock) · M2 production (batches, rice stock, yield) ·
M3 sales/orders/delivery · M4 finance/payroll · M5 AI intelligence · M6 reports/dashboard

## Business rules (non-negotiable)
- The SERVER calculates every figure (stock, yield, balances, margins, salary). The LLM only EXPLAINS
  numbers we pass it. Never let the LLM compute or invent figures.
- LLM API keys and calls stay on the server. Never in the browser.
- Assistant tools are READ-ONLY. No write tools for the LLM.
- Money, kg and prices use `Decimal`. Never `number`/float arithmetic for money.
- Price per kg is saved on EVERY purchase, sale line and by-product sale. Never derive it later.
- Financial records are never deleted: void with `isVoid` + `voidReason`, and write an `audit_log` row.
- Balance and payment status are computed from payments. Settled history is never erased.
- A part payment is allocated to the oldest unpaid purchase/sale first.
- `Payment` has exactly one of `paddyPurchaseId` / `riceSaleId` / `byProductSaleId` set.
- A business partner can be both supplier and customer (one record, two flags).
- Salary: full basic if days worked >= 25, else basic / daysInMonth * daysWorked; + bonus - advances.
- Stock = batches/purchases/adjustments/sales; pending orders RESERVE stock.
- Timestamps stored in UTC. Display in Asia/Colombo in the UI layer only.

## i18n
- No hardcoded UI strings. Add keys to BOTH `messages/si.json` and `messages/en.json`.
- Alerts, summaries and AI answers are produced in Sinhala or English by user language setting.
- Sinhala text must render correctly in PDFs (use a Sinhala-capable font).

## Conventions
- API: one Nest module per domain, thin controllers, logic in services, DTO validation on every input.
- Return DTOs, not raw Prisma rows. Errors via Nest exceptions with a stable `code`.
- Components are function components with named exports. Mobile-first layout.
- Prefer small, focused commits (one task each). Follow the pattern of existing modules.

## Never
- Edit files in `prisma/migrations/` by hand; generate new migrations.
- Add a dependency without asking first.
- Commit `.env*`, secrets, or API keys. Never log tokens or password hashes.
- Hard-delete financial rows, or bend/skip/delete tests to make them pass.
- Do work outside the current task in `docs/specs/<module>/implementation.md`.

## Workflow
Explore -> plan -> spec -> tasks -> build one task -> verify -> commit -> `/clear`.
Specs live in `docs/specs/<module>/{spec.md,design.md,implementation.md}`.
Resume prompt: "Read spec.md and implementation.md, then do the next unchecked task."

## References
@docs/db-schema.md @docs/architecture.md
