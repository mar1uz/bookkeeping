# Bookkeeping

Double-entry bookkeeping for a small Norwegian business: send invoices, register purchases with receipts, and get the ledger, VAT report and financial statements without posting entries by hand.

Inspired by [Fiken](https://fiken.no).

Built with [oss.new](https://oss.new) for [EveryApp](https://github.com/every-app/every-app).

## What it does

The app is a private web application that runs on the person's Cloudflare account, behind their EveryApp Gateway. The Gateway signs people in — this app has no login, session or cookie of its own. Members of the organization share one company set of books.

## Why it exists

To cover the day-to-day books of a small Norwegian company (invoices, bills, VAT, P&L and balance sheet) without a full accounting suite, bank feeds, or payroll.

## Features

- Set the company profile, keep a chart of accounts with standard VAT codes, and lock the books up to a date.
- Keep a shared list of customers and suppliers with what each owes or is owed.
- Issue numbered invoices, share them by link or email, register payments, send reminders and cancel with credit notes.
- Set up recurring invoices that a daily job issues on schedule (once a day at 05:00 UTC).
- Register purchases and bills with a receipt photo or PDF, and mark bills paid.
- See the journal, account ledgers, profit and loss, balance sheet and the two-monthly VAT report, and export them as CSV.

Left out: accounts and sign-in, which your Gateway handles; bank feeds and reconciliation; payroll; tax and VAT filing to the authorities; EHF, eFaktura and KID; projects, time tracking and quotes; the mobile apps; and more than one company per install.

## Architecture and stack

EveryApp + Cloudflare Workers, D1 (SQLite via Drizzle) and an R2 bucket named `files` for receipts. The UI is React, TanStack Router / Start, Tailwind CSS and Base UI (shadcn `base-nova` style).

```mermaid
flowchart LR
  User["Signed-in member"] --> GW["EveryApp Gateway"]
  GW --> App["Bookkeeping Worker"]
  Public["Customer with invoice link"] --> App
  App --> D1["D1 (ledger, contacts, invoices)"]
  App --> R2["R2 files (receipts)"]
  App -.->|"optional invoice email"| Mail["Gateway email"]
```

Public route (no sign-in): `GET /p/:token` — anyone with the unguessable invoice link can read that invoice (`everyapp.config.ts`).

Application routes include:

- `/` home
- `/invoices`, `/invoices/new`, `/invoices/$id`
- `/purchases`, `/purchases/new`, `/purchases/$id` and `GET /api/purchases/$id/receipt`
- `/contacts`, `/contacts/$id`
- `/recurring`, `/recurring/new`, `/recurring/$id`
- `/journal`, `/journal/ledger`, `/journal/new`
- `/reports`, `/settings`
- `/export/$report`, `/print/$id`, `/health`

## Project structure

```
src/routes/              # TanStack Router pages and API routes
src/client/components/   # App shell, invoice/purchase forms, shadcn UI
src/server/              # Server logic
src/serverFunctions/     # Server functions called from the UI
src/db/schema.ts         # Drizzle schema
drizzle/                 # SQL migrations and seed
everyapp.config.ts       # App manifest (D1, R2, email, public routes)
cloudflare.config.ts
checks/                  # Packaged-release checks (authorization, behavior, persistence)
public/icon.svg
```

## Installation

Package manager: **pnpm** `10.34.5` (see `packageManager` in `package.json`).

Install it on your Gateway with `pnpm everyapp install <repository url>`, or from a checkout:

```sh
pnpm install
pnpm dev          # run locally behind a dev Gateway
pnpm test         # Vitest unit tests
pnpm run deploy   # deploy to your Cloudflare account behind your Gateway
```

Other scripts: `pnpm run types:check`, `pnpm run format:check`, `pnpm run db:generate`, `pnpm knip`.

The `checks/` suites run against a packaged release with the oss.new runtime; real email delivery and deployment were not part of them.

## Configuration

There is no `.env.example`. The app needs no secrets or settings to open. It uses a D1 database and an R2 bucket (`files`) for receipts; R2 must be enabled on the Cloudflare account once.

Optional: the Gateway's email capability (`pnpm everyapp configure bookkeeping`) lets the app email invoices and reminders to customers. Without it, share each invoice's link yourself.

## Usage

After `pnpm dev`, the Gateway opens the app as a signed-in test member. From there you can set the company in Settings, add contacts, issue invoices, register purchases, and open Reports.

## Assets

- `public/icon.svg` — app icon used by the EveryApp manifest.

## Limitations

- Amounts are in NOK only.
- The VAT report is computed for you to file; it is not submitted anywhere.
- Recurring invoices are issued once a day at 05:00 UTC.
- A customer opens the invoice link without signing in, so anyone with the link can read that invoice.

## Roadmap

No project-level `TODO` or backlog file was found in this repository. Scope that is explicitly left out is listed under Features above (bank feeds, payroll, EHF / eFaktura / KID, multi-company, native mobile apps, and so on). Treat those as out of scope unless you later add them.

## License

This project is licensed under the [MIT License](LICENSE).
