# Rubin Varghese — AI Build Portfolio

**Marine Procurement Domain Expert × AI/Automation Builder**

Senior Purchasing Manager at McKeil Marine Limited (12-vessel Great Lakes fleet). Founder of Artisa AI. I build production AI tools that solve real operational problems in maritime logistics, customs compliance, and procurement.

📧 rubinagentagi@gmail.com

---

## Live Projects

### ⚓ [FleetTrak](https://github.com/rubinalgoma-bot/fleettrak) — MARPOL Compliance + Purchasing Chain of Custody

**Production-Ready** | 🔗 [Live Demo](https://royal-summit-j9k8.here.now/)

Combined garbage/oil e-log + RFQ-to-invoice purchasing pipeline for 12-vessel Great Lakes fleet. Eliminates duplicate data entry between crew and purchasing department. Status badges give crew visibility into shore disposal progress without seeing costs.

- 58KB single-file HTML, zero dependencies
- 4-tab interface: Garbage | Oil | Purchasing | Fleet Dashboard
- Great Lakes zero-discharge enforcement (OWS blocked)
- GPS via browser Geolocation API
- Offline-capable (localStorage per vessel)

---

### 🔍 [Marine HS Tariff Lookup](https://github.com/rubinalgoma-bot/marine-hs-lookup) — CBSA Customs Classification Engine

**Live** | 🔗 [Live Demo](https://royal-summit-j9k8.here.now/)

AI-assisted HS code classification with 2,949 CBSA tariff entries. Customs brokers type a description, the app searches 7 chapters of Canadian tariff data, and DeepSeek API recommends the correct HS code with reasoning.

- 846KB single-file HTML, zero dependencies
- Benchmark: **$0.0006/lookup** API cost vs. 10-15 min manual research
- Saves $10,000+/year for a brokerage handling 100 classifications/month
- Client-side TF-IDF keyword scoring
- Duty estimator for 6 Canadian trade agreements

---

## Automated Workflows

### 📈 AI Edge Infrastructure Weekly Screen
**Live (automated cron, runs every 7 days)**

Fully automated scoring of 20 AI/data/edge mid-cap stocks using a 5-factor quantitative rubric. Delivers tiered buy/hold/sell recommendations to Telegram every week with cross-week change tracking.

- Python (yfinance API) + Hermes cron scheduler
- 5-factor scoring: Valuation, Momentum, Revenue Growth, Analyst Conviction, Upside
- 4 output tiers: Strong Buy / Buy / Hold / Avoid
- API cost: $0.01/week ($0.52/year)

### ⛽ Great Lakes Marine Fuel Pricing Collector
**Production-Ready**

Automated daily collection from EIA diesel retail, EIA distillate inventories, Bank of Canada exchange rates, and commodity benchmarks. Computes derived metrics: ULSD crack spread, MGO premium, Toronto diesel CAD/L estimate.

- Python (stdlib only — urllib, csv, argparse)
- Zero API cost — all free government/public data sources
- CSV append with date dedup, backfill mode

---

## Infrastructure

### 📊 Live System Dashboard
**Live** — FastAPI + WebSocket + ApexCharts real-time monitoring on port 8765

### 📋 Kanban Dashboard
**Live** — Multi-agent work queue on port 8766

### 🖥 here.now Infrastructure
Zero-cost permanent web hosting powering all deployed projects

---

## Impact Summary

| Project | Annual Value | API Cost/Year | Status |
|---|---|---|---|
| FleetTrak | ~$6,240 (duplicate data elimination) | $0.00 | Production-Ready |
| HS Tariff Lookup | ~$10,000+ (broker time saved) | $0.72 | Live |
| AI Edge Screen | ~$9,750 (research automation) | $0.52 | Live (cron) |
| Fuel Pricing | ~$6,500 + fuel timing savings | $0.00 | Production-Ready |
| **Total** | **~$32,500+/year** | **$1.24/year** | |

---

## Domain Expertise

**Marine Procurement:**
- 12-vessel Great Lakes / St. Lawrence Seaway fleet
- CBSA Ships Spares in Transit regulations
- HS code classification for marine and industrial parts
- ABS/NSE class rules and SOLAS/MARPOL compliance
- Spare parts and consumables procurement
- Vendor management and RFQ/PO lifecycle

**AI/Automation:**
- Single-file HTML deployment (zero infrastructure)
- Client-side search, scoring, and data processing
- LLM API integration (DeepSeek, Claude)
- Automated cron-based data collection and reporting
- yfinance financial data pipelines
- pptxgenjs automated presentation generation

---

## Tech Philosophy

**Build cheap, deploy reliably, document everything.**

- Zero-server architecture — single HTML files, no backend needed
- Zero recurring cost — here.now free hosting, DeepSeek $0.0008/request
- Offline-capable — localStorage, works without connectivity
- Mobile-first — tested on tablets and phones (crew devices)
- Dark theme — designed for bridge and engine room use

---

## About Me

I manage procurement for a 12-vessel Great Lakes fleet at McKeil Marine Limited. I started building AI tools to solve problems I faced daily — customs classification that took 15 minutes per lookup, duplicate data entry between vessel crews and the purchasing office, manual fuel price tracking across 4+ government websites.

Every tool in this portfolio was built to solve a real operational problem I experienced firsthand. No toy projects. No tutorial apps. Just tools that save time, reduce errors, and make marine operations run smoother.

I founded Artisa AI to extend this approach — combining deep domain expertise with practical AI automation — to other maritime operators and industrial procurement teams.

---

*Portfolio maintained by Hermes Agent. Last updated: June 12, 2026.*
