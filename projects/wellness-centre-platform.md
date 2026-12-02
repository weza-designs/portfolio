# Active Circle: wellness centre platform

**Client:** Active Circle, a multi-facility wellness centre in Kenya (gym and CrossFit, classes, personal training and more).
**Role:** design, architecture and build, with Weza as tech lead across three parallel workstreams.
**Status:** in build on a 16-week plan, running ahead of schedule.

[Back to portfolio](../README.md)

---

## The problem

The centre was moving off an overseas gym system and wanted one platform for the whole business, built around how it actually works in Kenya: M-Pesa payments, family memberships, corporate staff memberships, installments, and front-desk realities like a member arriving with a new phone. Members' data had to stay in Kenya.

## What we're building

One backend serving four front ends:

| App | For | What it does |
|---|---|---|
| **Staff system** (web) | Front desk, coaches, managers, finance, admin, and corporate clients' contacts | Check-in and sales, a full member view, schedules, coaching, payments, refunds, reports and settings, each screen shown according to the person's role |
| **Member app** (Android and iOS) | Members, parents, external trainers | QR check-in, class booking, workouts and personal records, payments, loyalty, guest passes, family accounts |
| **Member website** | Members and the public | Pricing, sign-up, day passes, account and billing |
| **Gym-floor TV** | The gym floor | Workout of the day, who has checked in, live leaderboard. Read-only, signed in with its own device key |

Behind them: memberships with freezes and installments, family and corporate accounts, class and personal-training bookings, loyalty points, gift cards, guest passes, trainer earnings, receipts, and an import of the centre's existing member, billing and attendance history.

## Doors and payments

- **QR door access** through ZKTeco access control. One function decides every entry (member QR, day pass, guest, trainer, front-desk override, offline mode), so there is never a second, inconsistent answer to "may this person come in?"
- QR codes are fetched fresh every time and never stored, and every manual override needs a written reason.
- **Payments:** M-Pesa STK Push, card through Pesapal hosted checkout (card details never touch our servers), and pay at the counter.
- The server calculates every amount. A payment is marked paid only by the provider's verified confirmation, and each M-Pesa receipt is processed exactly once.
- Every balance (credit, loyalty, gift cards, trainer earnings) changes through one ledger function that refuses duplicates, so a double tap or a retry can never charge or credit twice.
- Refunds are separate records with approval. The person who requests a refund can never approve it.

## How it's built

- **Backend:** NestJS (TypeScript) and PostgreSQL, one module per business area, with module boundaries checked automatically.
- **Web:** two Next.js apps. **Mobile:** Flutter.
- **Contract first:** every endpoint is defined once, and typed clients for the web and mobile apps are generated from it. If the published contract drifts from the code, the build fails. Screens are built against a mock server before the real endpoint exists, which is what lets three workstreams run in parallel.
- **Branch-aware from day one:** there's one branch today, but every record carries its branch and the database enforces it, so a second branch is a configuration change rather than a rebuild.
- **Hosted in Kenya** to meet the Kenya Data Protection Act's rules on moving personal data abroad, with error tracking also self-hosted in Kenya.
- **Sign-in:** members use their phone number and a one-time code (WhatsApp first, SMS as fallback). Staff with sensitive permissions use two-factor sign-in. Sessions can be revoked within minutes, not at token expiry.

## How we know it works

- **About 1,800 automated tests:** unit tests, backend end-to-end tests against a real PostgreSQL database, Playwright browser tests for both web apps, and Flutter tests for the member app.
- **Every change runs through CI:** build, lint, type checks, all tests, database migration checks, a dependency security audit, a secret scan, and automatic checks for unsafe database queries, unsafe HTML, and permissions that don't exist in the permission list.
- **Every endpoint has a test proving the wrong user is refused**, not just that the right user is let in.
- **Permissions fail closed:** a route that doesn't declare a permission is refused.
- **Audit log:** every change records who, what, when, before and after, in the same database transaction, and log entries are hash-chained so tampering can be detected.
- **Tested on a real low-end phone:** the member app is checked on a low-end Android reference phone before Flutter upgrades. Two sessions found three bugs the automated tests missed (a signature pad that lost strokes while the page scrolled, a phone-number field clipped at large text sizes, and wrong wording about which channel sent the sign-in code). Each fix came with a test that reproduces that phone's screen size.

## How the work is organised

A written build playbook splits the work into three streams (backend and payments, staff app, member apps), each with its own prompts, acceptance checks and calendar. Every feature has a written card covering its rules, edge cases and acceptance tests, and every screen has a written spec with its exact wording. Anything that touches money, doors, sign-in or personal data is reviewed line by line before it merges.

---

*Client code is private. This page describes the work, shared with the client's permission.*
