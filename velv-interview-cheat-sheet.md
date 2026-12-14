# Interview Cheat Sheet (Pitch & Q&A)

> Teleprompter-style sheet for quick reading during the screening call.

---

## 1. Intro Pitch (Read or Paraphrase)

### 1. Intro
> Hi António! Nice to meet you. Let me give you a quick overview of my background.
>
> I'm a **Senior/Lead Backend & Full-Stack Engineer (Java, Spring Boot, Cloud Systems)** with over **15 years** of experience, and over the past year I've also been actively building **AI automation, LLM, RAG, and multi-agent systems**.

### 2. Odnoklassniki (Lead on High-Load API Platform)
> My high-load journey started at **Odnoklassniki**, one of Europe's largest social networks with **40 million daily active users**.
>
> I worked as a **Lead Developer on the core Java Game API platform** during a period of rapid growth, scaling it to serve **140 million users** and **10,000 third-party apps**.
>
> One of my strongest and highest-impact projects for the platform was a **Smart Notification Engine** for app-to-user messages.
>
> I designed and delivered an engine that enabled targeted notification delivery and **dynamically adjusted sending limits based on user engagement** - which greatly reduced unwanted spam and **boosted notification CTR by 40%**.

### 3. Wargaming / InData Labs (AI/ML Data Engineering + Self-Serve Billing)
> After that, at **Wargaming (InData Labs)**, I spent over 7 years as a **Staff Engineer and Team Lead**, working at the intersection of **backend engineering, Big Data, and AI/ML**.
>
> I led backend teams on **AWS** building high-load data pipelines that processed massive datasets, fed them into **ML services**, and exposed APIs for our products - such as **InfluencEye**, an ML-powered influencer discovery platform for **Instagram and TikTok**.
>
> On the business side, I **personally initiated and led the shift from manual contracts to a self-serve card-based payment model** - which drove strong revenue growth, made the platform **profitable**, and funded its further expansion.

### 4. REDCap Cloud / Pfizer (Data Pipelines + K8s + BI)
> Then for over 4 years, I worked at **REDCap Cloud**, a certified platform for clinical trials.
>
> The platform was expecting massive data scale from **Pfizer** - around **500 million records** across **thousands of clinical trials** - so I led the architecture of a new **BI and reporting platform** powered by **ClickHouse, Apache Superset, and Kubernetes**.
>
> I built a high-throughput pipeline (PostgreSQL, Kafka Connect, Debezium CDC) that **ingests and denormalizes data in real time**, integrates with our **main platform's authorization**, and enforces strict **role-based access** so each user only sees the reports they are allowed to access.
>
> We also focused heavily on **data accuracy, regulatory compliance** (for data access and storage), and building a **fault-tolerant system** - helping clinical teams analyze trial results fast and make critical decisions on whether a drug moves forward.

### 5. Softgreat / Lorefue (Full-Stack + Production AI)
> More recently at **Softgreat**, I shifted into production AI engineering and full-stack architecture, leading the development of **Lorefue** - a single-tenant B2B GenAI and GenBI platform for logistics companies.
>
> We built a **role-based web portal and Agentic Workspace** (TypeScript/React UI, FastAPI, Keycloak SSO) that connects CRM, ERP, and corporate documents via **LangGraph and MCP**, with strict Pre-Retrieval RBAC, PII protection, and automated evals.

### 6. Closer (E2E Ownership + AI-Driven Development)
> My core strength is **full end-to-end ownership** - from system design and frontend-backend API contracts to cloud deployment and production metrics.
>
> Since **Java, Spring Boot, and full-stack web development** are where my hands are deeply trained, I feel super comfortable and fast on these projects - while also bringing hands-on experience in **AI automation, RAG, and multi-agent systems** if your clients ever need it.
>
> On top of that, I practice **AI-Driven Development** using tools like **Claude Code** and **Google Antigravity** - not just for fast coding, but building structured **agentic workflows, shared team skills, and automated documentation** to deliver reliably at high speed, with proactive and clear communication across the team.

---

## 2. Quick Skeleton (Keywords Only)
1. **Intro:** 15+ yrs Java/Spring Boot/Cloud Systems/Full-Stack + 1 yr AI/LLM/RAG/Agents.
2. **OK.RU:** Lead on Java Game API (40M DAU, 140M users, 10K apps) -> Smart Notification Engine (dynamic limits by user engagement, **+40% CTR**).
3. **Wargaming (7+ yrs):** AI/ML & Big Data teams on AWS -> *InfluencEye* (IG/TikTok) -> led shift to self-serve card payments (**profitable & growing**).
4. **REDCap / Pfizer (4+ yrs):** 500M records, thousands of trials, ClickHouse + Superset + K8s, real-time CDC + RBAC, data accuracy, compliance & fault-tolerant system.
5. **Softgreat / Lorefue (2026):** React/TS portal + Keycloak SSO + FastAPI/LangGraph/MCP + Pre-Retrieval RBAC & evals.
6. **Closer:** Full E2E ownership + **AI-Driven Development** (Claude Code, Google Antigravity, agentic workflows, shared skills) + proactive team communication.

---

## 3. Quick Answers to Likely Questions

**Why Python/AI recently if this role is Java/Spring?**
> Java and Spring are my 12+ year core foundation (OK.RU, Wargaming, REDCap Cloud). In 2026 I added Python for AI orchestration on Lorefue, while still designing cloud backends, REST APIs, and full-stack web portals. Switching back to a Java/Spring codebase is effortless for me.

**What is your experience with React / Angular?**
> My main strength is backend and systems architecture, though I regularly collaborate with frontend teams on API contracts, state/auth flows (Keycloak/JWT), and build full-stack web UIs in TypeScript/React when needed. I'm comfortable reading and contributing across both frontend and backend.

**How do you handle B2B contracting?**
> I work 100% dedicated in the WET/CET timezone and contract via my EU-registered partner company in Poland (EU VAT) under a standard B2B subcontracting agreement.

---

## 4. Questions to Ask at the End

1. *"Could you tell me a bit more about the end client's e-commerce platform - is this a greenfield build, a cloud migration, or scaling an existing Java/Spring system?"*
2. *"How is the team structured - is it a managed squad or Team Extension directly inside the client's engineering team, and is the frontend on React or Angular?"*
3. *"What does the rest of the interview process look like (technical round with the team or directly with the client) and what is the target start date?"*
