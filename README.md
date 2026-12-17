# PowerCompass Pro: Case Study

> A multi-tenant CRM for non-profits, where each organization sets up its own tables, forms and roles. I am the lead developer, at Charvar Networks.

[![Live Product](https://img.shields.io/badge/Live-powercompasspro.com-0066CC?style=flat-square)](https://powercompasspro.com)
[![Beta](https://img.shields.io/badge/Beta-Try%20It-28a745?style=flat-square)](https://powercompasspro.vercel.app/login)
[![Next.js](https://img.shields.io/badge/Next.js-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org/)

**Status:** in beta with real users. Launching January 2027.

---

## The Problem

NACL, a non-profit supporting people with developmental disabilities, was on an older CRM and planned to build its replacement in Microsoft Power Apps. I suggested building a custom product instead. It became PowerCompass Pro.

We set out to fix:

- Manual, repetitive documentation and approvals took staff time and delayed services
- Little visibility into the progress of people served
- A cluttered interface with confusing layouts
- Slow reporting for managers and auditors

---

## Design Screens

Design screens with sample data.

| | |
|---|---|
| ![Cover](screenshots/01_cover.png) | ![Dashboard](screenshots/04_dashboard.png) |
| *PowerCompass Pro* | *Staff dashboard* |
| ![People Served](screenshots/05_people_served.png) | ![Reporting](screenshots/06_reporting_analytics.png) |
| *People Served profile* | *Goal progress and reporting* |
| ![Key Features](screenshots/03_key_features.png) | ![Challenge](screenshots/02_challenge.png) |
| *Core feature set* | *The problem* |

---

## What It Does

**Set up by each organization**
- Its own data forms, page layouts, groups and roles
- Rules for who gets alerted, and when

**People served**
- Profiles with emergency contacts, documents and an About Me section
- Service history by program
- Person-Centered Planning, including Like & Admire and the Relationship Map

**Goals and incidents**
- Goals with mini objectives and progress charts
- Incident reporting

**Reports and daily work**
- Custom reports and dashboards
- Staff home screen with quick links, notes, notifications, course links and an activity calendar

**Sign-in and integrations**
- Microsoft 365 sign-in and multi-factor authentication
- SharePoint links
- Alerts in the app, by email and to Microsoft Teams
- AI assistant (Gemini), behind a feature flag

---

## Technical Architecture

```
Next.js + TypeScript (Vercel)
          |
          |  HTTPS
          v
Supabase: PostgreSQL with row-level security, Auth, Storage
          |
          +-- pg_cron scheduled jobs --> in-app, email and Microsoft Teams alerts
          +-- Microsoft 365 sign-in, SharePoint links
```

PostgreSQL row-level security separates each organization's data inside the database, alongside role-based access.

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Supabase: PostgreSQL, row-level security, Auth, Storage |
| Scheduled alerts | pg_cron |
| Sign-in | Supabase Auth, Microsoft 365, multi-factor authentication |
| Testing | Playwright end-to-end tests |
| CI | GitHub Actions |
| Hosting | Vercel |

---

## My Role

Lead developer.

- Suggested the custom build and made the case for it
- Designed the database schema, row-level security and roles
- Worked with employees and board members through testing rounds: about 95% satisfaction in an internal feedback survey during user testing
- Wrote Playwright end-to-end tests and the scheduled notification jobs
- Main reviewer on 200+ pull requests, and I run production deployments

I design the system, AI coding agents draft code, and I review and test every change before merge.

---

## Beta Program

PowerCompass Pro is inviting non-profit and community-living organizations to join the beta.

👉 **[Try the beta](https://powercompasspro.vercel.app/login)**
👉 **[Visit powercompasspro.com](https://powercompasspro.com)**

---

## Related Projects

- **[Training Portal, Punjab Insurance](https://github.com/AbhayParasharhere/Training_Portal_PI)**: broker training and client management platform (Next.js + Django REST Framework, AWS)
- **[Poster Maker, Punjab Insurance](https://github.com/AbhayParasharhere/Poster-maker-frontend)**: branded social media poster portal (React + Django REST Framework)
