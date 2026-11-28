# Weza POS and Invoice

**Product:** Weza's own point of sale and invoicing platform for Kenyan small businesses: dukas, cafés, restaurants, service providers and entertainment venues.
**Status:** live with businesses. Every merge to the main branch deploys to them, so every change goes through the full test suite first.
**Role:** product, architecture and build.

[Back to portfolio](../README.md)

---

## What it does

It started as invoicing and grew into a full business system on the same foundation.

- **Invoicing:** set up the business, logo and brand colour, products and services, then create branded invoices that render to PDF. Or just tell the AI assistant what to bill.
- **Point of sale:** till sales, receipts, payment methods, cash-up.
- **Inventory:** stock, batch and expiry tracking with first-expiry-first-out, write-offs, reorder suggestions, purchasing and suppliers.
- **Restaurant tools:** tables and orders, a kitchen display, recipes with units of measure, and food cost.
- **Accounting:** chart of accounts, journal postings, expenses, supplier payments and financial statements.
- **Promotions and reports.**
- **WhatsApp:** business owners can ask questions and raise sales or expenses over WhatsApp, including by voice note or a photo of a receipt.
- **Optional modules** such as an entertainment-venue module, switched on per business and invisible to everyone else.

## The AI assistant

Owners can type "Invoice the Kijiji site for 10 bags of cement" in English, Kiswahili or Sheng. The assistant looks up the saved customer and products, drafts the invoice, and shows it for review. It creates nothing until the user taps Confirm, and it asks a question rather than guessing when something is unclear.

The assistant never sees which business it's working for. That comes from the signed-in session on the server, and it is only given the tools the current user is allowed to use.

**We test it like a product, not a demo.** The AI's wording changes every run, so we built an evaluation suite that checks what must always hold, runs each of 50 scenarios 5 times, and reports a pass rate. It found 7 real problems, and the fixes took the pass rate from **79% to 92%**, with zero permission or prompt-injection failures. Full write-up, scenarios and results: [ai-invoice-assistant-evals](https://github.com/weza-designs/ai-invoice-assistant-evals).

## Decisions that matter

- **Money is whole cents**, never decimals, and the server decides every price, tax amount, total and receipt number. Amounts sent by the browser are never trusted.
- **Invoice numbers are sequential per business, with no gaps and no duplicates**, even when two people create invoices at the same moment.
- **Financial records are never deleted,** only voided, and every create, edit, send and void is logged.
- **Every feature can be switched on or off** per plan by Weza, and per staff member by the business owner. The server enforces it, not just the screen.
- **Works on phone, tablet and desktop.**

## How it's built

- **Laravel (PHP)** with React and TypeScript (Inertia), PostgreSQL and Redis.
- **Each business's data is separated twice:** in the application and by PostgreSQL row-level security. CI fails if any business table is missing its database-level protection.
- **AI:** Claude through tool-use (structured function calls, not free text), a smaller model by default with escalation to a larger one on failure, rate limits and capped costs.
- **Core logic in small, testable action classes,** thin controllers, and a hard limit of 400 lines per file.

## How we know it works

- **About 1,540 automated tests** (Pest), including money calculations, business isolation and numbering under concurrency.
- **CI on every change:** formatting, static analysis, the full test suite, database migrations run forwards **and** rolled back on a fresh database, TypeScript checks, a production build, and dependency security audits.
- **Deploys only the tested commit:** the deploy step asks the host to deploy exactly the commit that passed.
- The AI is stubbed in normal tests, so CI never depends on, or pays for, a live model. The evaluation suite runs separately, on demand.

---

*Customer data is private. This page describes the product, not any customer.*
