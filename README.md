 ### Current Focus:
 ### Cyllene Flow — Dijital Müşteri Asistanı (WhatsApp & CRM SaaS)
**Live:** [cylleneflow.vercel.app](https://cylleneflow.vercel.app/) · **Repository:** Private (Commercial SaaS)

A WhatsApp-first CRM and operations platform built for clinics and service businesses to automate incoming lead qualification, conversation routing, and appointment scheduling.

**Architecture & Engineering Highlights**
- **Messaging & Webhook Pipeline:** Production Meta WhatsApp Cloud API integration managing inbound/outbound webhooks, conversation state, and deterministic AI-to-human handoff (halting automated replies immediately upon live agent intervention).
- **Authentication & Onboarding:** Google Identity Services authentication combined with Meta Embedded Signup flows for client account provisioning.
- **Data & Access Layer:** Relational PostgreSQL schema on Supabase enforced with Row-Level Security (RLS) for CRM records, message histories, and appointment schedules.
- **Frontend & Delivery:** Operations dashboard engineered with React, TypeScript, Vite, and Tailwind CSS, deployed with CI/CD pipelines on Vercel.

**Stack:** `React` · `TypeScript` · `Vite` · `Tailwind CSS` · `Supabase (PostgreSQL / RLS)` · `Vercel` · `Meta WhatsApp Cloud API` · `Google Identity Services`
