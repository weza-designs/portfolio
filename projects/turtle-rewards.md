# Turtle Rewards

**Product:** Weza's loyalty platform for Kenya, for independent shops, shopping malls and consumer brands.
**Traction:** the earlier version reached 5,000+ customers earning points across partner businesses, with no marketing budget, and was a Top 10 finalist at the GITEX startup competition in Morocco in 2025.
**Status:** version 3, a ground-up rebuild, is in progress.
**Role:** founder, product, architecture and build.

[Back to portfolio](../README.md)

---

## The idea

**Nobody in Kenya downloads a loyalty app.** So there isn't one. Shoppers give their phone number at the till, and everything else (points, progress, rewards, offers) comes to them on WhatsApp. One account works across every participating shop.

| Who | What they get |
|---|---|
| **Shoppers** | One rewards programme across many shops, on WhatsApp |
| **Shops** | Customers who come back, and a warning when regulars stop coming |
| **Malls** | Their own branded programme that fills quiet floors and quiet hours, and shows where people actually spend in the building |
| **Brands** | A way to reach the right shoppers and prove a campaign worked |

Three rules shape everything:
- **A brand never sees an individual customer,** only numbers like "4,200 people match, 240 bought".
- **A shop can only message people who have shopped there.** Joining a mall programme doesn't give every tenant your number.
- **Every shop sets its own rewards.** A mall runs its own rules alongside, but never sets a tenant's points rate.

## Why version 3

The earlier version proved the business, but its safeguards were guidelines rather than enforced rules, and under delivery pressure guidelines get skipped. Version 3 is rebuilt on one principle: **if it matters, it's an automated gate, and a gate doesn't bend.**

## How it's built

- **Backend:** Django (Python) with strict type checking. **Screens:** Next.js and React. **Data:** PostgreSQL, with Redis for background jobs.
- **One door to the points ledger.** Exactly one function can create a points entry, and nothing else is allowed to.
- **Every query is scoped to a business,** enforced by four separate mechanisms, each covering a blind spot of the one above it.
- **Anything that moves value needs an idempotency key,** so a retried request can never award or redeem twice.
- **Slow outside calls never happen while a person is waiting.** WhatsApp messages and similar calls are queued.
- **A written rules engine** for points, multipliers and stacking, with worked examples, and a Kenya Data Protection Act section covering consent, retention and erasure.

## How we know it works

- **About 1,600 automated tests** (pytest) and Playwright browser journeys, with traces saved from any journey that fails.
- **The checks are tested too.** Each automated gate has a "prover" that deliberately breaks the thing the gate protects and confirms the gate catches it. A check that passes whether or not the protection exists isn't a check.
- **CI proves the database roles aren't over-privileged,** checks that the latest code is the version actually deployed, and **rehearses restoring a backup**, then proves the rehearsal would have failed if the restore were broken.
- **Secret scanning** on every change, and no file over 400 lines.

---

*Source code is private. This page describes the product and how it is built.*
