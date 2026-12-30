<div align="center">

# Charles **Nathaniel** Togle

```text
software engineer @ parallel distribution · full stack · infrastructure · open to select freelance
```

[![Portfolio](https://img.shields.io/badge/↗_portfolio-6digits.dev-18a87a?style=flat-square)](https://6digits.dev)
[![LinkedIn](https://img.shields.io/badge/↗_linkedin-charles--nathaniel--togle-18a87a?style=flat-square)](https://www.linkedin.com/in/charles-nathaniel-togle-09858b350)
[![Email](https://img.shields.io/badge/↗_email-charles3togle@gmail.com-18a87a?style=flat-square)](mailto:charles3togle@gmail.com)

<br>

![~90% video-search cost cut](https://img.shields.io/badge/~90%25_video--search_cost_cut-0F6E56?style=flat-square)
![44% Node.js heap reclaimed](https://img.shields.io/badge/44%25_Node.js_heap_reclaimed-0F6E56?style=flat-square)
![460K+ records migrated](https://img.shields.io/badge/460K%2B_records_migrated-0F6E56?style=flat-square)
![5 FTEs automated](https://img.shields.io/badge/5_FTEs_automated-0F6E56?style=flat-square)
![1.16 GWA · Dean's Lister](https://img.shields.io/badge/1.16_GWA_%C2%B7_Dean%27s_Lister-0F6E56?style=flat-square)

</div>

---

`// the story`

In March 2024, I was afraid my work would be sloppy and wouldn't work.

**I was right.**

It was sloppy. It broke. I didn't know what I was doing half the time.

But I kept rebuilding, learning, and trying again. Eventually, things started working, and I've been improving ever since.

That pattern followed me into professional work.

While working with a production CRM containing **460K+ records**, I was afraid the system I'd built wasn't good enough.

**I was right again.**

It worked, but when a senior engineer audited it, he found holes in my database design. Instead of defending it or getting discouraged, I rebuilt it.

I created a local copy of the production schema and data, designed a new schema around his feedback and proper database principles, then wrote SQL migration scripts to **deduplicate, clean, transform, and migrate the data**.

I tested the migration locally until it passed, then ran it against production.

**460K+ records migrated. No data loss. No downtime.**

That's probably the biggest lesson I've learned as an engineer:

**Your first solution doesn't have to be good. You just have to be willing to find out why it isn't — and build the next one better.**

Since then, I've shipped production AI search on AWS, debugged live Node.js memory leaks, automated work equivalent to roughly **5 FTEs**, won campus and national hackathons, and led real client projects — all while keeping a **1.16 GWA** in college.

I like building things that survive outside the demo.

---

`// experience`

### Software Engineer — [Parallel Distribution](https://paralleldistribution.com) · [ParallelOS](https://parallelos.com/)

**Nov 2026 – Present · Makati City, Philippines**

* Cut video-search cost by **~90%** (`~$3K/month` baseline) while matching accuracy (**86.5% vs 87.0% top-5** on **1,786 blind-test videos**) by leading the replacement of TwelveLabs Marengo with a Qwen-based search on Tinker and AWS.
* Reduced production Node.js server crashes and **reclaimed 44% of the heap** by using heap snapshots to trace and fix two memory leaks across **685 orphaned event readers**.
* Delivered **same-day access** to on-site AI agent workstations for an international client by resolving Tailscale and VPN conflicts and training their team on agent skills and model selection.

### Lead Developer — [SIC App, University of Makati](https://github.com/UMak-SIC/sic-app)

**Sep 2026 – Present · Makati City, Philippines**

* Handled **100–200 event registrations** in a single day by building a Postgres-backed ticket email queue with job leases, idempotency keys, retries, and provider failover.
* Automated PR checks and separated production, staging, and dev by building GitHub Actions CI on **throwaway Neon database branches** with matching Vercel deployments.
* Cut check-in wait from **5–10 minutes in line to ~5 seconds** per student by building emailed QR passes, server-side ticket verification, and attendance tracking.

### Full Stack Developer (Freelance) — [Katada Transportation Services](https://katada-van-rentals.vercel.app/)

**Jul – Aug 2026 · Pasay City, Philippines**

* Removed the client's **₱1,000/month platform fee** by delivering a rental platform covering bookings, fleet, payments, KPI dashboards, and CSV financial reports using React, TypeScript, and Supabase.
* Automated toll estimates by building a geocoded dataset of **97 Philippine toll plazas**, matched against each booking's route.
* Stopped double-bookings during concurrent requests by replacing check-then-insert logic with a **PostgreSQL exclusion constraint** and **atomic PL/pgSQL payment RPCs**.

### Dev Specialist — [Centervert](https://centervert.com)

**Sep 2025 – Apr 2026 · Greenville, SC (Remote)**

* Automated **5 FTEs' worth** of manual data entry via a Supabase Edge Function intake pipeline and increased lead intake by **30–40/day** via the GoHighLevel API.
* Migrated **460K+ records** to a senior-approved Supabase/PostgreSQL schema, now the CRM's source of truth.
* Generated **$1K–$2K in per-request billing** through a Next.js and Stripe change-request-to-invoice pipeline, while maintaining production systems across **AWS (S3, CloudFront, Route 53, Lightsail, RDS)**, Nginx, and Linux servers.

---

`// recognition`

* **Nov 2026 — [Blockchain Campus Conference 2026 (UMak × Binance Hackathon)](https://blockhub.academy/activities/bcc-2026-umak-binance-hackathon): Champion** — Built [HeronPay](https://github.com/Jerothegreat/BlockchainCampus), an offline-first NFC campus payment app and stall POS settling batches onto BNB Smart Chain Testnet via Fastify, IndexedDB, and Solidity.
* **Oct 2026 — InfoTechnOlympics 2026 Hackathon: Champion, Best Prototype & Best Presenter** — Swept all three awards out of 7 teams in 5 hours with a LangChain retrieval chatbot for TBL Hub.
* **Jul 2026 — eGovHackathon 2026: Top 10 Finalist** — Built [eHANDA](https://e-handa.vercel.app/) ([source](https://github.com/Jerothegreat/eGovPHHackaton2026)), a post-disaster household needs-assessment integration for eGovPH.
* **Nov 2024 & Nov 2025 — InfoTechnOlympics Java Speed Coding: 2× Champion** — Back-to-back 1st place against 10–15 competing pairs under timed algorithmic constraints.

---

`// selected work`

| Project | What it does | Stack |
|---|---|---|
| [**Budgie**](https://budgie-finances.app) | Personal finance management system for Filipinos forecasting monthly spend from PSA household data *(in progress)* | Python · FastAPI · statsmodels · React Native · Expo · SQLite · Supabase |
| [**HeronPay**](https://github.com/Jerothegreat/BlockchainCampus) | Offline-first NFC campus payment app and stall POS settling batches onto BNB Smart Chain Testnet | React PWA · Web NFC · Dexie · Fastify · SQLite · viem · Solidity |
| [**CCIS Centralized Portal**](https://ccis-rose.vercel.app) | Student council portal with QR attendance passes, transparency records, and RLS-enforced admin | React · Supabase · Realtime · GSAP |
| [**HomeServer Lite + NginxConf**](https://github.com/CharlesTogle/HomeServer-Lite) | Private file cloud behind Nginx, private BIND DNS, and Tailscale, firewalled to the tailnet | Fastify · Nginx · BIND · Tailscale · UFW |
| [**UMak Link**](https://umak-link-web.vercel.app/) | University lost-and-found for web & mobile using Gemini photo classification and Postgres similarity search | Ionic React · Next.js · Fastify · Gemini · Cloud Run |
| [**HopeHub**](https://hope-hub-fitness.vercel.app/) | Multitenant PE platform with gated lectures, resumable timed quizzes, and automatic PFT classification | React · PostgreSQL · Supabase · Recharts |

> More projects, case studies, and technical details → [6digits.dev](https://6digits.dev)

---

`// stack`

### frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)

### backend & data

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=flat-square&logo=neon&logoColor=black)

### mobile

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

### cloud & systems

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)

<sub>**AWS:** S3 · CloudFront · RDS · Route53 · Lightsail · ECS · Fargate · ELB · EC2 · **Testing:** Vitest · Playwright</sub>

### agentic development

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-000000?style=flat-square)
![Antigravity](https://img.shields.io/badge/Antigravity-0066CC?style=flat-square)
![OpenCode](https://img.shields.io/badge/OpenCode-18a87a?style=flat-square)

---

`// what i care about`

```text
production > demos
systems > isolated features
shipping > perfect plans
understanding > blindly generating
```

I'm particularly interested in:

* full-stack systems
* backend architecture
* database design
* infrastructure & deployment
* developer tooling
* application security
* agentic software development

---

`// currently`

💼 Software Engineer at **[Parallel Distribution](https://paralleldistribution.com)** ([ParallelOS](https://parallelos.com/)) · Open to select freelance & consulting  
🎓 BS Computer Science — University of Makati (**1.16 GWA**, Dean's List 1st–4th Year, Expected 2027)  
🛠 Building **[Budgie](https://budgie-finances.app)** & leading **[UMak SIC App](https://github.com/UMak-SIC/sic-app)**  
🧠 Going deeper on AI search systems, cloud infrastructure, and application security

---

<div align="center">

### Afraid.

# **Did it anyway.**

[6digits.dev](https://6digits.dev)

</div>
