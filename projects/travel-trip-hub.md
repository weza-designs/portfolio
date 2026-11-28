# Travel4Purpose: traveller trip hub

**Client:** Travel4Purpose, an impact travel company running group trips.
**Status:** feature-complete, with final checks against the production cloud services before launch.
**Role:** design, architecture and build.

[Back to portfolio](../README.md)

---

## What it is

A trip app for people who have already booked, and a back office for the staff and partner organisations who run the trips.

**Travellers never create an account.** They open a link for their trip, type a shared PIN and tap their own name. That one decision shapes the whole security design: documents are locked to one traveller rather than one login, the PIN is long, hashed and rate-limited, and the audit log carries real weight.

**The platform never touches money.** Staff upload a payment link and mark payments received by hand. Nothing claims to know that money arrived, and an automated check fails the build if any wording in the app suggests otherwise.

## What it does

**Traveller app, 11 screens:** trip dashboard with a live countdown and journey track, itinerary (works offline), payments, document vault, preparation checklist, impact, live trip updates, refer a friend, post-trip reflection, and about. Installable on a phone.

**Back office, 13 screens:** trips and trip content, travellers and their access link, the document vault, operations (status, payment milestones, journey track), reflections, partner providers, users and roles, communications, terms and privacy, the audit log, and branding.

## How it's built

- **Next.js and TypeScript** on Vercel, **PostgreSQL** (Neon, EU/UK region), Drizzle, Better Auth for staff sign-in, Cloudflare R2 for documents (private, with short-lived links), Resend for email, Sentry with personal data stripped.
- **Every organisation's data is separated by the database itself**, not by application code remembering to filter. Every permission is checked twice, by the app and by the database, and a test fails if any permission is only checked once.
- **Built single-company today, ready for many:** every record carries its organisation from day one.

## How we know it works

Tests prove claims, not just code paths. A few of them:

| Claim | How it was shown |
|---|---|
| One traveller can't reach another's passport | Tried directly, from a real session, using the PIN both travellers share |
| Turning off a partner's document access really removes it | The same staff member, still holding the same permission, then sees an empty list |
| A passport's storage location can't be read by the app at all | The app's database role can't read that column. One database function is the only way in, and it re-checks whose file it is |
| Payment marks can't be forged | Who marked a payment is written by the database, not by the request |
| New terms apply immediately | A traveller already in the middle of a session is stopped on their very next click |
| Published terms and the audit log can't be rewritten | Edits and deletions are refused by the database, even for an administrator who can read the log |
| Accessible | Automated WCAG 2.1 AA checks on 54 page views at two screen sizes, run against the real signed-in app |

- **580+ automated tests,** many written by deliberately breaking the product first and checking that a test went red.
- **CI guards** block raw database access outside the data layer, hard-coded currency symbols, and any table that doesn't declare how it is isolated.
- **Testing found a serious bug before launch:** one database statement could delete a whole trip, with both travellers, their passports and the access link. It was fixed, and the kind of database policy that allowed it is now refused automatically.

---

*Client code is private. This page describes the work, shared with the client's permission.*
