# B2B Ad-Intent to Revenue Pipeline (Closed-Loop Growth Engineering)

An end-to-end, $0/month serverless B2B Growth Engineering & RevOps pipeline that turns live Google Ads buying signals into enriched, AI-scored prospects, Marketo-ready JSON payloads, and server-side GA4 offline conversion events.

🔗 **Live Executive Dashboard (Looker Studio):** [View Dark-Mode Dashboard](https://datastudio.google.com/s/khLRU12NSF0)

---

## Executive Summary & Business Impact

Modern B2B growth teams waste hours manually researching advertisers and pushing unverified leads into CRMs. This project automates the entire workflow from **Ad-Intent Discovery** to **Offline Attribution**:

| Metric | Result |
| :--- | :--- |
| **Infrastructure Cost** | **$0 / month** (100% browser-based serverless stack) |
| **Execution Speed** | Cut manual research & outreach drafting from **~90 min → <30 sec** |
| **Active Ads Analyzed** | **303 active ads** across 10 B2B SaaS/Tech companies (4 IL, 6 US) |
| **Lead Qualification** | **83.3 / 100 Avg ICP Score** (80% Hot, 10% Warm, 10% Cold) |
| **CRM Hygiene** | **100% dirty data blocked** from CRM sync via AI Guardrail |
| **Live Stack Status** | **8 of 9 tools live & verified** (Salesforce CRM module code-ready) |

---

## End-to-End Architecture

```text
[1] B2B Buying Signals (Google Ads Transparency Center - IL / US)
            │
            ▼
[2] Operational Database & State Machine (Google Sheets - Columns A–T)
            │
            ▼
[3] Serverless Orchestration (Google Apps Script + Script Properties)
            ├── Layer 1: Abstract API V2 (Firmographic Enrichment)
            ├── Layer 2: Gemini API Fallback (Waterfall when Layer 1 misses)
            ├── Batch Processing (5 rows/call to optimize RPM rate limits)
            └── Auto Model-Fallback (Resilience against HTTP 429 & 503)
            │
            ▼
[4] AI Qualification & Guardrail (ICP Score, Tier, Target Role, Cold Email)
            │
            ├──► [5] Executive BI (Looker Studio Dark-Mode Dashboard)
            ├──► [6] Marketing Automation (Marketo REST API Schema → Webhook.site)
            ├──► [7] Offline Attribution (GA4 Measurement Protocol → qualify_lead)
            └──► [8] Enterprise CRM (Salesforce REST API v66.0 — OAuth 2.0 Ready)
