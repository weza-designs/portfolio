# Weza Designs

**Software that Kenyan businesses run on every day.** We build custom platforms for businesses and our own SaaS products, with M-Pesa, Pesapal, WhatsApp and KRA eTIMS built in. Based in Mombasa.

This repository is our public portfolio. Client code stays private, and clients are named only with their permission. Each page explains what we built, how it is built, and how we know it works.

### Quality at a glance

| ~9,500 | 316 | 79% → 92% | 0 |
|:---:|:---:|:---:|:---:|
| automated tests across our products | written test cases in Qase for Weza HR | AI assistant pass rate, before and after | permission or prompt-injection failures |

---

## Selected work

| Project | What it is | Status |
|---|---|---|
| [Active Circle](projects/wellness-centre-platform.md) | Four apps on one backend for a multi-facility wellness centre: staff system, member app, member website and gym-floor TV. M-Pesa and card payments, QR door access, bookings, loyalty | In build, ahead of plan |
| [Weza HR](projects/weza-hr.md) | Multi-company HR and operations: location-checked clock-in, shifts, leave, payroll, contracts with e-signing, checklists | In daily use by Second Cup |
| [Weza POS and Invoice](projects/weza-pos.md) | Point of sale, invoicing, inventory, restaurant tools and accounting, with an AI assistant in English, Kiswahili and Sheng | Live with businesses |
| [Turtle Rewards](projects/turtle-rewards.md) | Loyalty on WhatsApp with no app to download, for shops, malls and brands | 5,000+ customers on the earlier version, now on version 3 |
| [Travel4Purpose](projects/travel-trip-hub.md) | A trip app for confirmed travellers plus a back office for staff and partner organisations | Feature-complete |
| [Testing an AI assistant](https://github.com/weza-designs/ai-invoice-assistant-evals) | How we measure an AI whose answers change every time: 79% to 92% pass rate | Public, with scenarios and results |

### Also built

| Project | What it is |
|---|---|
| **Eye Scribe** | Practice management for opticians: customers, prescriptions, invoicing, inventory and a storefront, each practice on its own web address |
| **Pinned** | A shared family calendar: everyone's week on one page in half-hour slots, printable for the fridge, synced to phone calendars |
| **Weza Root** | Private member directories for cultural, faith and diaspora communities, with strict privacy controls |
| **Weza Lens** | Photograph a food label and get a health score, allergen alerts and a nutrition chat |
| **Event registration** | Registration and online payment for a regional convention, with an admin portal for organisers |

---

## How we build

Every system is built to be dependable from day one. In short:

- **Each business's data is kept separate**, checked by the application and enforced again by the database itself.
- **Money is handled to the cent.** Amounts are whole numbers in the smallest unit, the server calculates every total, and payments are only marked paid when the provider confirms them.
- **Thousands of automated tests** run on every change, including browser tests that click through the real app, linked to written test cases in Qase so gaps are visible. Nothing goes live unless they pass.
- **Written specifications first.** Every screen, rule and error message is written down before it is built, and the build is checked against it.

More detail: [How we build](HOW-WE-BUILD.md).

## Stack

TypeScript (Next.js, NestJS, React), PHP (Laravel), Python (Django), Dart (Flutter), PostgreSQL, Redis. Payments and messaging through M-Pesa Daraja, Pesapal, WhatsApp Business and Resend. Hosting chosen per project, including Kenya-based servers where data protection requires it.

---

**Founder & Lead Engineer:** Kush Manek · [LinkedIn](https://www.linkedin.com/in/kushmanek) · [hello@wezadesigns.com](mailto:hello@wezadesigns.com)
