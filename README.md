# MatchPress

> Find newsletter partners for cross-promotion and write the outreach in minutes.

**Status:** Prototype (UI, March 2026) · **Stack:** Next.js, TypeScript, Tailwind CSS, shadcn/ui

## About

MatchPress (working name: Newsletter Matchmaker) helps newsletter creators find, evaluate and contact other newsletters for cross-promotion. A creator signs in, sees partners that fit their audience and topic, and drafts a partnership message from a template or with AI help. This repository is the clickable product prototype: every screen is built, with sample data in place of a live backend.

## Features

- **Partner matches:** recommended newsletters by category and audience, with search and filters.
- **AI message generator:** outreach drafts for cross-promotion, joint content or a simple subscriber swap, from templates or a custom brief.
- **Dashboard:** recent partnership opportunities and activity at a glance.
- **Pricing:** Free and Pro plans with a Pro trial.
- **Admin panel:** manage users, matches and platform analytics.
- **Sign-in** screen and a responsive sidebar layout.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js (App Router), React, TypeScript |
| UI | Tailwind CSS, shadcn/ui (Radix UI), lucide-react |
| Forms | react-hook-form, zod |

## Getting started

Requires Node.js 18 or newer and pnpm (npm also works).

```bash
git clone https://github.com/prashant-software-developer/app-matchpress.git
cd app-matchpress
pnpm install
pnpm dev        # http://localhost:3000
```

Other scripts: `pnpm build`, `pnpm start`, `pnpm lint`.

## Project structure

```text
app/            layout and the single entry page
components/     dashboard, match recommendations, message generator, pricing, admin panel, login, sidebar
components/ui/  shadcn/ui primitives
hooks/  lib/    shared hooks and helpers
```

## Next steps

Connect real newsletter data (for example via newsletter platform APIs), add authentication and a database, and call an LLM from the message generator.

## License

MIT, see [LICENSE](LICENSE).

---

<sub>Built by [Prashant Kumar Singh](https://prashantworks.com) · [GitHub](https://github.com/prashant-software-developer) · [LinkedIn](https://www.linkedin.com/in/prashant-product-engineer)</sub>
