# How we build

[Back to portfolio](README.md)

Our clients run their businesses on what we build: their tills, their payroll, their front door. So the standard isn't "it works in a demo". It's "it keeps working when real people use it in ways nobody planned for".

---

## 1. Write it down first

Before any code, each project gets written specifications:

- **What each screen shows and does**, including the exact wording of every error message.
- **Every business rule, with its edge cases and acceptance tests.**
- **The data model and the API contract**, which the code must match.
- **A decision log** recording why things are the way they are, and a **gotchas file** recording every real trap we hit, with symptom, cause and fix.

When the code and the spec disagree, the spec wins: either the code is fixed or the spec is deliberately updated. Neither drifts quietly.

## 2. AI agents write code, rules decide what ships

We use AI coding agents to build, working to those specs. That is what lets a small team deliver platforms of this size. But speed is only useful with guardrails, so every project carries a written rulebook the agents must follow, and automated checks that enforce it:

- No invented functions, database fields, endpoints or libraries. If it isn't in the spec, it is flagged, not guessed.
- New libraries only if they're real, actively maintained and widely used, and checked before installing.
- A failing test means the code is wrong. Tests are never weakened to get a build green.
- Anything touching money, sign-in, permissions, door access or personal data is reviewed line by line by a person before it merges.

## 3. Data separation and security

Most of our products serve many businesses from one system, so one business seeing another's data is the worst thing that could happen. We guard against it twice: the application scopes every query, and the database enforces the same boundary underneath with row-level security, connecting as a restricted role that can't bypass it. Tests try to break the boundary on purpose.

On top of that: the server is the only authority on identity, permissions and money, inputs are validated at the edge, sensitive actions are audit-logged, secrets never enter the code, and every change is scanned for leaked credentials and vulnerable dependencies.

## 4. Money

- Stored as whole numbers in the smallest unit (cents), never as decimals.
- Calculated by the server, never trusted from a browser or an app.
- Marked paid only when the payment provider (M-Pesa, Pesapal) confirms it, and each confirmation processed exactly once.
- Moved through one ledger function with duplicate protection, so a double tap or a network retry can't charge or credit twice.
- Never deleted: refunds and voids are their own records with an approval trail.

## 5. Testing

Across our products that's about 9,500 automated tests, run on every change:

- **Unit and integration tests** against a real database, not a mock.
- **Browser tests** (Playwright) that sign in and click through the real app, plus visual regression tests that catch unintended layout changes.
- **Mobile tests** for Flutter apps, and **accessibility checks** against WCAG 2.1 AA.
- **Mutation testing of the safeguards:** we deliberately remove a protection and confirm a test fails. A test that passes either way proves nothing.
- **Written test cases in Qase,** linked to the automated tests that run them, with manual cases for what automation can't cover yet, so coverage gaps are visible rather than assumed.
- **We review the tests, not just the code.** A test that can pass without checking anything is a bug, and we look for them.
- **AI evaluation suites** for AI features, measuring pass rates over repeated runs, because the answers change every time. [See an example](https://github.com/weza-designs/ai-invoice-assistant-evals).

## 6. Release

- **CI on every change:** build, lint, type checks, the full test suite, database migration checks, and security audits.
- **Only tested code deploys.** The deploy step ships exactly the commit that passed.
- **Database changes are checked** forwards and backwards on a fresh database, and against populated data where real customers are live.
- **Backups are restore-tested,** not just taken.

## 7. Kenya-specific by design

M-Pesa (Daraja) and Pesapal payments, WhatsApp as the main channel for customers, Kiswahili and Sheng support, KRA eTIMS, hosting in Kenya where the Kenya Data Protection Act requires it, and each client's data-protection duties (consent, retention, access and deletion requests) designed in from the start.
