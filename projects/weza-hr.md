# Weza HR

**Product:** Weza's own HR and operations platform, licensed to companies rather than custom-built for each one.
**First client:** Second Cup, a Kenyan café chain with about 60 staff, using it every day since November 2026.
**Role:** product, architecture and build.

[Back to portfolio](../README.md)

---

## What it does

Each company gets its own web address and its own staff, roles and settings, all on one shared platform.

**For staff:** clock in and out (location-checked), see their schedule, request leave, read payslips, sign their contract, and complete shift checklists.

**For supervisors and managers:** rosters and shifts, approvals, attendance, checklists, and day-to-day team operations.

**For owners and HR:** payroll runs, contracts and certificates, goals, training, warnings and feedback, dashboards and reports.

**For Weza (platform admin):** company accounts, subscription billing through Pesapal, and a support mode where every action inside a client's data is logged and can be exported for that client.

## Decisions that matter

- **Roles are data, not code.** The owner can create roles like "Kitchen Head", rename or retire any role, and edit permissions screen by screen, with no developer involved. Per-person overrides sit on top.
- **Payroll calculates, people pay.** The platform works out pay, and an admin marks a run as paid once staff have been paid outside the system. No automatic payouts, by design.
- **Contracts are signed properly:** typed full name, time, IP address, device, and a fingerprint of the exact document version shown, stored as a record that can't be changed.
- **Financial and legal records are never deleted.** They are replaced by a new version or voided, keeping the history.
- **Money is stored as whole cents**, never as decimals, in the database, the API and every calculation.
- **Kenya Data Protection Act:** staff ID numbers, contracts and payroll are personal data, so there's a documented legal basis, bounded retention, a process for access and deletion requests, and no personal data in logs.

## How it's built

- **Backend:** NestJS (TypeScript), PostgreSQL with Prisma, Redis-backed background jobs.
- **Frontend:** Next.js.
- **Company isolation in two layers:** one central piece of code scopes every query to the signed-in user's company, and the database enforces the same rule underneath. There's an automated test that deliberately tries to read another company's data and expects to fail.
- **Designed for integration:** a versioned, documented API with per-integration keys and signed webhooks is part of the design, so other systems (such as a gym platform) can read staff and shift data when that work is scheduled.

## How we know it works

- **About 1,850 API tests and 43 Playwright browser test files**, run before every commit by one script that runs exactly what CI runs.
- **CI** checks formatting, lint, types, the dependency security audit, that the database schema matches its migrations, the full test suite, and then starts the built app to confirm it actually boots. It also reports the date boundary between company time and server time, a classic source of payroll and attendance bugs.
- **Test cases in Qase:** 316 written test cases in 15 suites, each with steps, expected results, priority and severity. The 274 automated ones are linked one-to-one to their Playwright tests, and CI reports the 263 cases in the main browser suite to Qase. A pass that only happened on a retry is marked flaky rather than clean, and the build fails if any test has no matching case.
- **Coverage gaps are written down:** 42 manual cases cover what the browser suite can't, such as clock-in on a real phone inside and outside the geofence, contract PDFs on iPhone Safari, and camera uploads.
- **Reviewing the tests themselves:** writing the cases meant reading every test against the spec. That found nine tests that could pass without checking anything, two tests that would fail for three hours a day because they compare against UTC instead of Nairobi time, and a QR fallback that staff were told to use but couldn't reach. Each was logged as a bug report with steps, severity and evidence.
- **Three written audits:** security, code quality and financial integrity, each run cold by a fresh reviewer, with findings tracked to closure.
- **Mutation-tested features:** new protections are tested by deliberately removing them and confirming a test fails.

![Weza HR test runs in Qase, each reporting 263 automated cases](../assets/qase-weza-hr-test-runs.png)

*Weza HR test runs in Qase. Pushes, pull requests and nightly runs report their results automatically.*

## First week of real use

After a week at Second Cup, the manager reported five problems. Four were bugs and one was a missing feature, and all five were fixed within days. One example: "people can't clock in, it says they're not at the location". The cause was that the location check ignored the phone's own accuracy estimate, so some phones always looked further away than they were. It hit the same people every day, because accuracy depends on the handset. Each fix came with a write-up of symptom, cause and fix, so the same class of bug doesn't come back.

---

*Client code and data are private. The client is named with their permission.*
