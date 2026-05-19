# Jelou AI — Revenue Data Analyst Challenge

**Role applied for:** Revenue Data Analyst  
**Company:** [Jelou AI](https://jelou.ai) — Conversational AI platform operating across Latin America (Mexico & Andean region)  
**Deliverables:** Revenue Review presentation (5 slides) + Revenue & CRM Glossary  
**Time constraint:** 90 minutes maximum  
**Outcome:** Process closed — another candidate was selected

---

## The Challenge

Jelou AI operates in multiple regions (Mexico and Andean), with three segments (Builders, SMBs, and Enterprise; minimum Enterprise ACV of US$20K) and two go-to-market motions (direct sales and partner-led). The CRM is HubSpot, complemented by Lusha, Apollo, and Aircall.

At the time of the challenge, reports were generated manually and reactively — no consolidated dashboards, each area leader maintaining their own version of the metrics, and known CRM data hygiene gaps: deals with no stage updates, leads without source, and duplicate contacts.

**The ask from the CRO:** Build the first monthly Revenue Review for the company, based on Q4 2025 data.

**Data provided:**
- 850 leads generated (80% inbound, 20% outbound)
- 180 meetings booked
- 42 SQLs created
- 40 deals closed (5 Enterprise + 35 SMB) → US$2M in new ARR
- Enterprise avg. close cycle: 5.2 months | SMB: 1.8 months
- Open pipeline: US$4M across 100 active opportunities

**Evaluation criteria:** Analytical rigor · Reporting thinking · CRM & HubSpot operations · Communication to non-technical audiences

---

## What I Delivered

### 1. Revenue Review — Q4 2025 (5-slide presentation)

A complete diagnostic of Q4 commercial performance, structured to be used in the weekly Revenue Review meeting. Built around four analytical pillars:

**Slide 01 — CRM & Data Governance**  
Before interpreting the numbers, I established data reliability. I identified 4 critical gaps in HubSpot (deals without stage update, leads without source, duplicate contacts, Enterprise deals with no recent activity) and proposed a 3-pillar governance plan: mandatory properties per object, 5 HubSpot workflow automations, and a 3-phase data cleanup plan (audit → cleanup → maintenance).

**Slide 02 — Sales Funnel Analysis**  
Calculated conversion rates across all funnel stages and identified two anomalies worth flagging to leadership:
- **Lead → Meeting: 21.2%** — identified as the primary bottleneck. Root cause: no ICP scoring, slow speed-to-lead. Proposed fix: lead scoring in Apollo/HubSpot + SLA <1h via Aircall.
- **SQL → Closed: 95.2%** — anomalously high vs. SaaS B2B benchmarks (20–30%). Hypothesis: lost deals are not being registered as Closed-Lost in HubSpot, which inflates the win rate and breaks the forecast.

Enterprise vs SMB breakdown: 5 Enterprise deals (~US$600K ARR, ACV ~US$120K, 5.2-month cycle) vs. 35 SMB deals (~US$1.4M ARR, ACV ~US$40K, 1.8-month cycle).

**Slide 03 — Dashboard Structure & KPIs**  
Designed the dashboard architecture for the Revenue Review: 3 sections (KPI headlines, funnel + pipeline by segment, Revenue Velocity by segment), global filters (region, segment, GTM motion, origin, period), audience guide per role (CRO/CEO, Sales Manager, Marketing, Reps), and usage cadence (weekly, monthly, quarterly).

Revenue Velocity calculated per segment:
- SMB: ~US$737K/month
- Enterprise: ~US$109K/month

**Slide 04 — 3 Recommendations to the CRO**  
Prioritized by urgency and expected impact:
1. **30 days — HIGH:** Attack the Lead → Meeting bottleneck. Expected: +30% conversion = ~54 additional meetings per quarter.
2. **30–60 days — MED:** Standardize SQL criteria with MEDDIC checklist in HubSpot. Expected: forecast accuracy >80%.
3. **60–90 days — MED:** Reduce Enterprise cycle from 5.2 → 4.0 months via automated re-engagement. Expected: +~US$100K additional ARR per quarter.

**Slide 05 — 30/60/90-Day Implementation Roadmap**  
Phased execution plan building each phase on the previous one. Phase 1: clean data + first attack on the bottleneck. Phase 2: standardized qualification + predictable pipeline. Phase 3: reduced Enterprise cycle + full visibility.

Global success KPIs: >90% of deals with complete fields | Forecast accuracy >80% | Enterprise cycle <4.5 months by end of Q2 2026.

---

### 2. Revenue & CRM Glossary (11-page reference document)

A practical alignment document — not an academic reference — built to give Jelou's entire revenue team a shared language across Sales, Marketing, Customer Success, and Finance.

**6 sections covered:**
- SaaS Business Metrics: ARR, MRR, ACV, Churn ARR, NRR — with Jelou-specific examples
- Sales Funnel Metrics: Lead, Inbound/Outbound, Meeting Booked, MQL, SQL, Closed-Won, Win Rate, Pipeline
- Go-To-Market Concepts: GTM, ICP, CRO, SDR, AE, Revenue Velocity, Deal Velocity
- Qualification Methodologies: MEDDIC (with field-by-field breakdown) and BANT — with use case per segment
- CRM & Data Governance: CRM, Data Hygiene, Data Governance, Properties, Workflows, Lead Source
- Tool Stack: HubSpot, Apollo, Lusha, Aircall — role and function of each

> Designed for 4 audiences: sales reps, marketing team, CRO/leadership, and new hires (onboarding base).

---

## Screenshots

**01 — CRM & Data Governance**  
![CRM & Governance](screenshots/01_crm_governance.jpg)

**02 — Sales Funnel Analysis — Q4 2025**  
![Funnel Analysis](screenshots/02_funnel_analysis.jpg)

**03 — Dashboard Structure & KPIs**  
![Dashboard Structure](screenshots/03_dashboard_structure.jpg)

**04 — 3 Recommendations to the CRO**  
![Recommendations](screenshots/04_recommendations_cro.jpg)

**05 — 30/60/90-Day Roadmap**  
![Roadmap](screenshots/05_roadmap_90days.jpg)

---

## Key Analytical Decisions

- **Led with data quality before revenue analysis.** Rather than jumping straight to funnel numbers, I opened with a CRM governance diagnosis. No credible Revenue Review is possible without first establishing that the data is trustworthy.
- **Called out the 95.2% win rate anomaly explicitly.** A common mistake in revenue reporting is presenting high win rates as a success metric. I flagged it as a data quality problem, which reflects real analytical rigor.
- **Used Revenue Velocity to compare segments — not just ARR.** ARR alone gives an incomplete picture. SMB generates 6.8x more revenue velocity than Enterprise despite lower individual ACV, which changes how you prioritize resources.
- **Closed with a phased roadmap, not just recommendations.** Every finding maps to a specific action, owner-ready timeline, and measurable success KPI.

---

## Tools & Context

| Area | Stack |
|------|-------|
| CRM | HubSpot (properties, workflows, deal stages) |
| Prospecting | Apollo, Lusha |
| Voice & Activity | Aircall |
| Qualification frameworks | MEDDIC (Enterprise) · BANT (SMB) |
| Reporting | Power BI (proposed dashboard architecture) |
| Delivery format | PDF presentation + PDF glossary document |

---

## About This Challenge

This was a timed take-home challenge (90 minutes max) for a Revenue Data Analyst role at Jelou AI, a conversational AI company operating across Latin America. The challenge tested analytical rigor, reporting design thinking, HubSpot/CRM knowledge, and the ability to translate complex data into actionable narratives for non-technical audiences (CRO, Sales Manager, Marketing leads).

The process concluded without an offer — another candidate was selected. The deliverables are documented here as part of my public BI & analytics portfolio.

---

## Connect

**Fredys Caballero** · Business Intelligence Analyst · Data Analyst  
[LinkedIn](https://linkedin.com/in/fcaballerosoto) · [GitHub Portfolio](https://github.com/fcaballerodata) · fredyscaballero@gmail.com
