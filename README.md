# Venkata Varshini Chilukamarri

### Business Analyst · Data Analyst · Technology Consulting

I turn ambiguous business problems into documented requirements, SQL-backed analysis, and recommendations that can be traced back to evidence. My projects pair a business question with a stated decision, the assumptions behind it, and the limits of what the data can support.

**M.S. Information Systems and Artificial Intelligence**, Robert H. Smith School of Business, University of Maryland (December 2026)
Based in College Park, Maryland. Open to relocation across the United States.

[Portfolio](https://varshini-dev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/venkata-varshini-chilukamarri-62b1782b7/) · [Email](mailto:venkatavarshinic@gmail.com)

---

## What I do

| Business analysis | Data analysis | Consulting |
| --- | --- | --- |
| Requirements, user stories, acceptance criteria | SQL analysis in PostgreSQL and DuckDB | Structuring ambiguous client questions |
| Process maps, as-is and to-be workflows | Power BI and Tableau reporting | Market and competitor benchmarking |
| RAID logs, UAT, requirements traceability | Data quality checks and reconciliation | Scenario modeling and business cases |

---

## Featured projects

| Project | Role fit | What it shows |
| --- | --- | --- |
| [**LedgerGuard**: BNPL risk and profitability](https://github.com/VenkataVarshiniC/BNPL-project) ([live demo](https://frontend-orcin-ten-74.vercel.app/)) | Business Analyst | Full BA paper trail and a decision with a stated cost |
| [**PULSE**: release investigation](https://github.com/VenkataVarshiniC/pulse-ecosystem-release-forensics) | Data Analyst, Business Analyst | Governed analytics pipeline with explicit evidence rules |
| [**Transaction Failure Intelligence**](https://github.com/VenkataVarshiniC/transaction-failure-intelligence) | Business Analyst, Data Analyst | Process map, SQL root-cause analysis, recommendations |
| [**NYC 311 Service Intelligence**](https://github.com/VenkataVarshiniC/NYC-311-Service-Intelligence) | Data Analyst | Real public data, SQL-to-Tableau reconciliation |

### LedgerGuard: BNPL risk and profitability (Jul to Sep 2026)

**Question:** how can a Buy Now, Pay Later lender stop losing money on its book without cutting approvals too far?

- Compared underwriting policies on a synthetic portfolio of 5,000 customers and 42,000 transactions. A credit-score baseline loses a projected $141,629.
- Recommended a break-even policy projected at a $7,588 profit, a $149,217 improvement, at a 10.75-point drop in approval rate.
- Showed that the 75% approval floor cannot be met profitably, which points to risk-based pricing as the next lever.
- Wrote a PRD with 22 requirements, 15 user stories, 7 epics, and a RAID log, and ran 40 unit tests and 10 UAT checks.
- Corrected four defects in my first version, including a straw-man baseline and in-sample scoring. Each correction made the headline smaller.

`Python` `scikit-learn` `FastAPI` `React` · All figures are projections on synthetic data.

### PULSE: dependency release investigation (2026)

**Question:** what public evidence shows what happened downstream after a software release, and what stays unknown?

- Collected GitHub and PyPI evidence for 2 release cases across 8 downstream repositories, keeping content hashes and source provenance.
- Published 40 findings: 38 UNKNOWN, 2 bounded negatives, and 0 positives. Missing evidence is reported, not filled in.
- Built 30 dbt models on PostgreSQL and replayed 46 metric outputs identically across 2 governed snapshots.
- Delivered a Power BI report (6 pages, 50 visuals, 35 measures) and a 7-screen FastAPI and React interface.
- Continuous integration runs the Python test suite on every change.

`Python` `PostgreSQL` `dbt` `Power BI` `FastAPI` `React`

### Transaction Failure Intelligence (2026)

**Question:** where do digital-bank transactions fail, why, and which failures are worth recovering?

- Analyzed 180,000 simulated transactions (a 5.93% failure rate) with 36 SQL business questions, and mapped a 10-stage transaction lifecycle.
- Found that 21.6% of customers account for 73.6% of failed value, and that Risk ranks 4th by event count but 1st by dollar value.
- Used observed recovery rates to reclassify one failure reason that the design had marked "monitor manually".
- Produced 9 prioritized recommendations, each with an owner, effort, and KPI.

`SQL` `DuckDB` `Python` · Simulated data throughout.

### NYC 311 Service Intelligence (2026)

**Question:** when and where do homelessness-related 311 reports occur in New York City, and do the dashboards match the source data?

- Validated 73,130 official 2023 service requests with Python quality checks and 6 SQL analyses, and disclosed 16,414 requests with missing ZIP codes.
- Matched 128 of 128 comparable measures between the SQL results and the published Tableau workbooks, with differing definitions labeled.

`Python` `DuckDB` `SQL` `Tableau`

---

## Other analysis

- [**The AI Adoption Paradox**](https://github.com/VenkataVarshiniC/AI-Paradox): a synthetic panel of 1,500 companies used to compare six models and explain ROI drivers. Process redesign and executive alignment explain about 58% of modeled ROI variance. Synthetic data, labeled as such.
- [**The Trust Gap**](https://github.com/VenkataVarshiniC/AI-Human-trust): analysis of a public Kaggle dataset of 1,000 human-AI interactions, covering trust, over-trust, and governance risk.

---

## Skills

**Analysis and reporting:** SQL (PostgreSQL, DuckDB), Python (pandas, scikit-learn), Excel, Power BI, Tableau, dbt
**Business analysis:** requirements elicitation, user stories, acceptance criteria, process mapping, stakeholder analysis, UAT, RAID logs, business cases
**Also used:** FastAPI, React, TypeScript, Git and GitHub, Docker
**From coursework:** A/B testing, Figma

---

## Experience and education

- **Global Consultant Associate**, ITA Group client engagement, University of Maryland (2026)
- **Systems Analyst**, Web Traits capstone, University of Maryland (2026)
- **Impact Consultant and Team Lead**, Impact Consulting Fellowship, University of Maryland (2026)
- **Teaching Assistant**, Systems Analysis and Business Process Modeling, University of Maryland (2026)
- **M.S. Information Systems and Artificial Intelligence**, University of Maryland, Robert H. Smith School of Business (December 2026)
- **B.Tech Information Technology**, Keshav Memorial Institute of Technology (May 2025)
- XR Club, University of Maryland · First place, XR Hackathon · Participant, Deloitte and Maryland Department of Transportation case competition

---

## Let's connect

I am looking for Business Analyst, Data Analyst, and Technology Consulting roles where clear requirements, careful analysis, and honest reporting of what the evidence supports matter.

[Portfolio](https://varshini-dev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/venkata-varshini-chilukamarri-62b1782b7/) · [Email](mailto:venkatavarshinic@gmail.com)
