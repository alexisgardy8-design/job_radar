# Job Radar — daily job matching based on your CV

![Next.js](https://img.shields.io/badge/Next.js-15-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres-3ecf8e)

Job Radar **finds new job offers every morning, scores them against your CV and emails you the best
ones**, with the link to apply. Each user has an account, uploads a CV and sets their own filters.

| Step | What happens |
|---|---|
| **Collect** | Offers come from web search, public job APIs, career sites and optional email alerts |
| **Score** | An AI model compares each new offer with the CV |
| **Deliver** | The best offers are emailed, and the top 10 appear on the home page |

> Job boards are never scraped: the app only uses search engines, public APIs and emails that the user
> chooses to forward.

---

## Contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Sources](#sources)
- [Data kept](#data-kept)
- [Security](#security)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Design choices and limitations](#design-choices-and-limitations)

## What it does

- **Multi-user accounts** with verified email, password reset and optional two-factor authentication.
- **CV reading and scoring** with Google Gemini, in batches of 5 offers to respect the free quota.
- **No duplicates**: offers already scored are remembered as hashes.
- **Daily scan** at 06:00 UTC with Vercel Cron, plus up to 3 manual scans per day.
- **Sector search** on the career sites of large French companies, for example in banking and insurance.

## Quick start

```bash
git clone https://github.com/alexisgardy8-design/job_radar.git
cd job_radar
npm install

npm run dev          # local server
npm run typecheck    # TypeScript check
```

The app needs a Supabase project and the environment variables listed in [Configuration](#configuration).
**The SQL schema of the database is not included in this repository**, so a fresh clone does not run
without recreating it.

## Architecture

```mermaid
flowchart LR
    CRON[Vercel Cron<br/>06:00 UTC] --> SC[Scanner]
    UI[Next.js app] --> SC
    SRC[Web search, job APIs,<br/>career sites, email alerts] --> SC
    SC --> F[Remove known offers<br/>and apply filters]
    F --> AI[AI scoring<br/>against the CV]
    AI --> MAIL[Email with the<br/>best offers]
    AI --> DB[(Supabase<br/>top 10 matches)]
    DB --> UI
```

## Sources

| Source | Access |
|---|---|
| **Web search** | Tavily API; finds offers indexed from job boards and career sites |
| **France Travail, Adzuna** | Public APIs, optional |
| **Career sites** | Public APIs of Greenhouse, Lever, SmartRecruiters and Workday |
| **Email alerts** | Optional Gmail script (`scripts/gmail-forwarder.gs`) |

## Data kept

| Table | Content | Kept for |
|---|---|---|
| `profiles` | CV text, filters, sources, email preference | As long as the account exists |
| `matches` | 10 best matches | 30 days |
| `seen_jobs` | Hash of offers already scored, without title or link | 60 days |
| `user_private` | Last scan date, hashed Gmail token, hashed 2FA backup codes | As long as the account exists |
| `usage` | Daily quota counters | 7 days |

Collected offers stay in memory during the scan. Only the best ones are stored.

## Security

- **Accounts**: Supabase Auth handles password hashing, email verification, rate limits and revocable sessions.
- **Two-factor authentication**: when enabled, it is required by the middleware, the server and the database.
- **Row Level Security**: users can only read and change their own profile and matches.
- **Sign-up allowlist**, checked by a database trigger.
- **Sensitive actions** ask for the password again.
- **Quotas per account** on scans, forwarded emails and test emails.

## Configuration

Set these variables in a local `.env` file, which Git ignores, or in the Vercel project settings.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` · `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase project |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side access to the database |
| `GOOGLE_GENERATIVE_AI_API_KEY` | CV reading and scoring |
| `TAVILY_API_KEY` | Web search |
| `SMTP_USER` · `SMTP_PASS` | Sending emails |
| `CRON_SECRET` | Protects the daily scan |
| `NEXT_PUBLIC_SITE_URL` | Public address of the app |
| `FRANCE_TRAVAIL_CLIENT_ID` · `FRANCE_TRAVAIL_CLIENT_SECRET` | Optional source |
| `ADZUNA_APP_ID` · `ADZUNA_APP_KEY` | Optional source |

In Supabase, also enable email confirmation and TOTP, set the site URL, and add `/auth/confirm` to the
redirect URLs.

## Project structure

```text
app/              pages, server actions and API routes
├── api/cron/     daily scan of all accounts
├── api/ingest/   offers received by email
├── login/ · reset/ · settings/
└── page.tsx      the 10 best matches
lib/
├── scanner.ts    collection → filtering → scoring → email
├── sources.ts    one class per job source
├── ai.ts         CV reading and scoring
├── auth.ts       current user and 2FA level
├── repos.ts      database access
└── mailer.ts     personalised email
middleware.ts     session refresh and access control
vercel.json       daily schedule
```

## Design choices and limitations

Choices a reviewer is likely to ask about:

- **Minimal data.** Offers are not archived, and those already seen are kept only as hashes.
- **Free tiers first.** Batches and spaced calls keep the AI usage within the free quota.
- **Privacy of the free AI plan.** With Gemini's free plan, Google may use the submitted data, including
  CVs, to improve its products. A paid plan is preferable for real users.
- **Shared search quota.** The monthly Tavily quota is shared by all accounts.
- **No automated tests yet**, only a type check.

---

*Personal project by Alexis Gardy. Not affiliated with the job boards or companies mentioned.*
