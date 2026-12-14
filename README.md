# AUREVIA — Institutional Wealth Management & Advisory Platform

> **Case Study & Architecture Overview** | Built during my Full-Stack Developer Internship  
> **Live Portal:** [aurevia-ten.vercel.app](https://aurevia-ten.vercel.app/) *(or `aureviawealth.co.in`)*  
> **Role:** Sole Full-Stack Engineer (Frontend, Backend, AI Pipelines, DevOps)

> [!NOTE]
> **IP & Confidentiality Notice:** This repository is a **technical case study** documenting the architecture, engineering decisions, and measurable outcomes of the AUREVIA platform. Proprietary source code remains private to Aurevia Wealth Advisory.

---

## 1. Executive Summary

**AUREVIA** is an institutional-grade digital wealth management, CRM, and portfolio advisory ecosystem built for High-Net-Worth Individuals (HNWIs), Ultra-HNWIs, Family Offices, and Non-Resident Indians (NRIs) under AMFI registration (`ARN-368767`).

I architected and built the entire platform end-to-end—spanning **41,700+ lines of code** across **23 Next.js pages**, **36 internal API endpoints**, and **6 external service integrations**.

### Key Outcomes & Metrics
| Metric | Value |
| :--- | :--- |
| **Codebase Scale** | **41,763 LOC** across **87 files** (`34,587` TypeScript/React + `7,176` Python/HTML) |
| **API Architecture** | **36 internal endpoints** (28 FastAPI + 8 Next.js Route Handlers) + **6 external APIs** |
| **Cached Market Latency** | **< 15 ms** (multi-tier in-memory + Edge ISR caching) |
| **Playbook Recalculation** | **< 50 ms** (deterministic 11-stage financial math engine) |
| **CAS PDF Parsing** | **< 500 ms** (in-memory decryption + PII scrubbing across **45+ Indian AMCs**) |
| **QA Verification** | **100% pass rate** across all 4 HNW portfolio restructuring scenarios |

---

## 2. System Architecture

The platform is split into a **Next.js 16 (App Router)** frontend/edge layer and an asynchronous **FastAPI (Python)** backend backed by **MongoDB (Motor)**, **Anthropic Claude 3.5 Sonnet**, and **Google Gemini AI**.

```mermaid
flowchart TD
    subgraph CLIENT["Public Portal & Operations Terminals (Next.js 16 + TypeScript + Tailwind v4)"]
        PUB["Public Umbrella Portal\n(EVI Gauge, AMFI Screener, Calculators, Blog)"]
        FUN["4-Step Investor Onboarding Funnel\n(/funnel)"]
        RM["RM Operations Terminal\n(/dashboard)"]
        ADM["Super Admin Governance Console\n(/admin)"]
    end

    subgraph EDGE["Next.js Server Route Handlers (/api/*)"]
        E1["/api/market-indices & /api/stock-quote\n(30s In-Memory + Edge Cache)"]
        E2["/api/market-evi\n(4-Pillar Equity Valuation Index)"]
        E3["/api/calendar/feed.ics\n(Live NSE/BSE Holiday Sync)"]
    end

    subgraph BACKEND["FastAPI Async Engine (Python 3.11+ / Motor)"]
        B1["Auth & RBAC (/api/auth)\nJWT HS256"]
        B2["Leads CRM & Vault (/api/leads)\nWeighted Scoring + BackgroundTasks"]
        B3["11-Stage Playbook Engine (/api/playbooks)\nDeterministic Math + QA Gate"]
        B4["CAS PDF Parser (/api/documents)\nIn-Memory Decryption + PII Scrubbing"]
        B5["Editorial Blog Studio (/api/blogs)\nAI Visual Synthesis"]
    end

    subgraph EXTERNAL["Data & AI Services"]
        DB[(MongoDB Atlas)]
        AI["Claude 3.5 Sonnet & Gemini AI"]
        AMFI["AMFI API (api.mfapi.in)"]
        YF["Yahoo Finance API"]
        RES["Resend Email API"]
        GD["Google Drive Client Vault"]
    end

    PUB --> EDGE
    EDGE --> YF
    PUB --> AMFI
    FUN --> B2
    RM --> B2 & B3 & B4 & B5
    ADM --> B1 & B2
    B1 & B2 & B3 & B4 & B5 --> DB
    B3 & B5 --> AI
    B2 --> RES & GD
```

---

## 3. Core Engineering Modules

### A. 11-Stage Institutional Portfolio Playbook Generator
Relationship Managers can generate a bespoke, client-ready **10-page Portfolio Playbook** (printable A4 HTML/PDF) combining deterministic financial mathematics with AI-synthesized practitioner prose.
- **9-Dimension Portfolio Diagnostic:** Scores Concentration Risk, TER Drag, Tax Drag, Sector Overlap, Volatility Match, and Liquidity.
- **Keep / Trim / Exit Directives:** Automated restructuring calls with tax-harvesting guardrails and Kelly-inspired position sizing.
- **10-Year Wealth Projections:** Compares Conservative (11%), Optimistic (15%), and Fixed Deposit (6.5%) compounding.
- **Resilient Fallback:** Executes in **~2–5s** with Claude/Gemini AI, or **< 100ms** using deterministic practitioner templates if AI keys are unavailable.

### B. Privacy-First CAS (Consolidated Account Statement) PDF Parser
- **In-Memory Decryption:** Unlocks password-protected CAMS and KFintech PDFs using client PAN/DOB without writing sensitive files to disk.
- **PII Scrubbing:** Automatically redacts PAN numbers, bank account numbers, phone numbers, and emails via regex before returning sanitized payloads.
- **TER Fee-Leakage Analytics:** Recognizes **45+ Indian AMCs** across **8 SEBI mutual fund categories**, calculating exact annual and 10-year compounded commission drag (Regular vs. Direct plans).

### C. Autonomous 4-Pillar Equity Valuation Index (EVI™) & Live Market Intelligence
- **EVI™ Engine:** Computes market valuation posture (*Aggressively Invest*, *Neutral*, *Book Partial Profits*) using P/E, P/B, 10-Year G-Sec Yield Gap, and Market Cap-to-GDP.
- **AMFI Mutual Fund Screener:** Integrates with `api.mfapi.in` to compute 1M, 6M, 1Y, 3Y, and 5Y CAGR on the fly, backed by a 30-minute in-memory `Map` cache and Next.js ISR.

### D. Enterprise CRM, Lead Scoring & RBAC Governance
- **4-Step Onboarding Funnel:** Autosaves partial answers (`POST /api/leads/partial`), computes weighted lead scores, and assigns **Tiers A–D** in real time.
- **Non-Blocking Notifications:** Uses FastAPI `BackgroundTasks` to dispatch client confirmations and RM alerts via **Resend** without adding latency to the HTTP response.
- **3-Tier RBAC:** Strict JWT (`HS256`) role separation between **Relationship Managers (`/dashboard`)** and **Super Administrators (`/admin`)**, complete with approval queues, global lead reassignment, and terminal session locking.

---

## 4. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript 5 (strict), Tailwind CSS v4, Framer Motion, Recharts, Lenis |
| **Backend** | Python 3.11+, FastAPI, Pydantic, Motor (Async MongoDB), PyPDF, Passlib/JWT |
| **AI & APIs** | Anthropic Claude 3.5 Sonnet, Google Gemini AI, AMFI (`api.mfapi.in`), Yahoo Finance, Resend, Google Drive API |

---

## 5. Screenshots & Demo

> *Add your screenshots and screen recordings here before publishing:*

- **Public Homepage & Live EVI™ Gauge:** `![Homepage & EVI](./assets/homepage-evi.png)`
- **4-Step Investor Onboarding Funnel:** `![Onboarding Funnel](./assets/funnel.png)`
- **RM Operations Terminal (Kanban & Client 360°):** `![RM Dashboard](./assets/rm-dashboard.png)`
- **CAS PDF Parser & Fee-Leakage Report:** `![CAS Parser](./assets/cas-parser.png)`
- **10-Page Institutional Portfolio Playbook:** `![Portfolio Playbook](./assets/playbook.png)`
- **Super Admin Governance Console:** `![Admin Console](./assets/admin-console.png)`
