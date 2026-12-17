# Fares Mohamed

Full-stack MERN engineer in Cairo. I build production systems end to end: multi-tenant SaaS, ERPs, and bilingual (EN/AR) web products. React and Next.js on the front, Node.js and MongoDB behind it. Three years of production MERN work, coding since 2022, mostly solo, from the first database index to the nginx config that serves it.

- Eleven systems shipped, each with a written case study at [fares-dev.tech](https://fares-dev.tech)
- I run what I ship: my own VPS, Docker containers, nginx, SSL, GitHub Actions
- B.Sc. Information & Communications Technology, New Cairo Technological University (July 2026)
- Remote from Cairo, Egypt · fares.dev.m@gmail.com

## Selected work

Every row opens a case study with the problem, the approach and the trade-offs.

| Project | What it is | Stack | Case study |
| --- | --- | --- | --- |
| **DentOS** | Multi-tenant dental clinic SaaS: 22 backend modules, 336 backend tests, 21 E2E journeys | Next.js, Node, MongoDB | [Overview](https://fares-dev.tech/work/dentos) |
| **FLOW Logistics** | Container shipping ERP: routes, voyages, 1,360+ bookings, $2.4M freight tracked, 7 report types | Next.js 15, Express, MongoDB | [Overview](https://fares-dev.tech/work/logistics-saas) |
| **NVOCC Export Console** | Export desk for the same line: quotations with margins, 5 gated steps to the bill of lading | Next.js, Express, MongoDB | [Overview](https://fares-dev.tech/work/nvocc-system) |
| **Multi-tenant ERP** | 500K+ invoices a month across 100+ workspaces, plus an offline single-tenant edition | Next.js, Express, MongoDB | [Overview](https://fares-dev.tech/work/multi-tenant-erp) |
| **Aqarnna** | Arabic real-estate marketplace: 50K+ users, 16 search filters, EasyKash subscriptions, Telegram approvals | Next.js, Node, MongoDB | [Overview](https://fares-dev.tech/work/aqarnna) |
| **E-commerce store** | Arabic RTL storefront, 5K+ monthly users, 3K+ orders a month, full refund lifecycle | React, Express, MongoDB, Stripe | [Overview](https://fares-dev.tech/work/ecommerce-platform) |
| **Aamana Classroom** | Arabic admin dashboard for an online classroom: classes, Stripe plans, a pending-payment queue | Next.js, Node, MongoDB | [Overview](https://fares-dev.tech/work/classroom-dashboard) |
| **One to One** | Bilingual EN/AR field-trial site where every section is edited from a custom CMS | Next.js, Node, MongoDB | [Overview](https://fares-dev.tech/work/one-to-one-cms) |
| **Sand Valley** | Arabic Flutter app for a seed supplier, and the CMS that feeds it | Flutter, Express, MongoDB | [Overview](https://fares-dev.tech/work/sand-valley-app) |
| **Green Desert** | Bilingual variety catalog and CMS for a seed distributor | Next.js, Node, MongoDB | [Overview](https://fares-dev.tech/work/green-desert-cms) |
| **Valley Seeds** | Bilingual EN/AR site and CMS with Meta Pixel lead tracking | Next.js, Node, MongoDB | [Overview](https://fares-dev.tech/work/valley-seeds-cms) |

Also delivered, in client repos that stay private: Rock Bridge (corporate site and admin for a Saudi import/export company, shipped solo in a week), MultiFaith (backend for a government-affiliated support platform), LectureBrain (AI study platform, frontend).

## Beyond the code

- **I run the servers.** One VPS with a Docker container per app behind nginx and SSL, a MongoDB Atlas cluster, deploys from GitHub Actions over SSH. Not a tutorial setup: it serves live clinics.
- **I audit what I build.** DentOS shipped with a code-grounded production-readiness audit, not a checklist: 336 backend tests and 21 Playwright journeys green, tenant isolation proven by direct-ID access attempts, an append-only audit log that cannot be switched off by plan.
- **AI where it does real work.** DentOS has Dentora, an assistant that answers only through scoped tool calls: services, bookings, revenue, top services. Tools run inside the clinic's tenant scope, patient health data is excluded by construction, and every question lands in the audit log.
- **I watch production.** The DentOS operator console samples request volume, 4xx/5xx errors, rate-limit trips and failed-login clusters every 60 seconds.

## Stack

**Frontend** React, Next.js (App Router), TypeScript, Tailwind CSS, Redux, Vite, Chart.js, Arabic RTL and EN/AR interfaces
**Backend** Node.js, Express 5, REST, JWT, multi-tenant architecture, RBAC, Socket.IO, webhooks
**Data** MongoDB and Mongoose, aggregation pipelines, indexes, TTL caching
**Testing** Vitest, Playwright
**Ops** Docker, nginx, SSL, GitHub Actions, VPS, Vercel
**Integrations** Stripe, EasyKash, Cloudinary, Pusher, Telegram Bot API, Meta Pixel, Gemini behind a provider adapter
**Mobile** Flutter, one shipped app with its CMS

---

[fares-dev.tech](https://fares-dev.tech) · [LinkedIn](https://linkedin.com/in/fares-mohamed-dev) · fares.dev.m@gmail.com
