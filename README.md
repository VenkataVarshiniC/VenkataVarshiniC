# Venkata Varshini Chilukamarri

### Business Analyst · Data Analyst · Technology Consulting

I'm finishing an M.S. in Information Systems and Artificial Intelligence at the University of Maryland's Robert H. Smith School of Business (December 2026). I like projects that start with a vague business question and end with a decision someone could act on, along with the assumptions behind it and what the data can't tell us.

I'm based in College Park, Maryland, and open to relocating anywhere in the US.

[Portfolio](https://varshini-dev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/venkata-varshini-chilukamarri-62b1782b7/) · [Email](mailto:venkatavarshinic@gmail.com)

---

## What I work on

| Business analysis | Data analysis | Consulting |
| --- | --- | --- |
| Requirements, user stories, acceptance criteria | SQL in PostgreSQL and DuckDB | Breaking down open-ended client questions |
| Process maps and as-is/to-be workflows | Power BI and Tableau reporting | Competitor and market benchmarking |
| RAID logs, UAT, traceability | Data quality checks and reconciliation | Scenario models and business cases |

---

## Projects

| Project | Good fit for | In short |
| --- | --- | --- |
| [LedgerGuard: BNPL risk and profitability](https://github.com/VenkataVarshiniC/BNPL-project) ([live demo](https://frontend-orcin-ten-74.vercel.app/)) | Business Analyst | Full set of BA documents behind a recommendation |
| [PULSE: release investigation](https://github.com/VenkataVarshiniC/pulse-ecosystem-release-forensics) | Data Analyst, Business Analyst | PostgreSQL, dbt and Power BI pipeline with clear evidence rules |
| [Transaction Failure Intelligence](https://github.com/VenkataVarshiniC/transaction-failure-intelligence) | Business Analyst, Data Analyst | Process map, SQL root-cause work, recommendations |
| [NYC 311 Service Intelligence](https://github.com/VenkataVarshiniC/NYC-311-Service-Intelligence) | Data Analyst | Real public data and SQL-to-Tableau checks |

### LedgerGuard: BNPL risk and profitability

A Buy Now, Pay Later lender approves too many loans that default. How far can it tighten approvals before it gives up too much volume?

- On a synthetic portfolio of 5,000 customers and 42,000 transactions, a credit-score cutoff loses a projected $141,629.
- A break-even policy turns that into a projected $7,588 profit, a $149,217 swing, with approvals down 10.75 percentage points.
- The 75% approval floor I set can't be met without losing money, so the analysis points to risk-based pricing as the next thing to test.
- Documents: a PRD with 22 requirements, 15 user stories across 7 epics, and a RAID log. Testing: 40 unit tests and 10 UAT checks.
- My first version had four defects, among them a baseline nobody would actually use and a model scored on its own training rows. Fixing them shrank the headline number each time.

Python, scikit-learn, FastAPI, React. Every figure is a projection on synthetic data.

### PULSE: release investigation

After a software library ships a release, what can public data tell us about what happened in the projects that depend on it, and what stays unknown?

- Collected GitHub and PyPI records for 2 releases across 8 downstream repositories, with content hashes so every source can be traced.
- Of 40 findings, 38 are UNKNOWN, 2 are bounded negatives and none are positive. When the evidence is missing, the report says so.
- 30 dbt models on PostgreSQL. 46 metric outputs came out identical when replayed across 2 snapshots.
- A Power BI report with 6 pages, 50 visuals and 35 measures, plus a 7-screen FastAPI and React app.
- GitHub Actions runs the Python tests on every change.

Python, PostgreSQL, dbt, Power BI, FastAPI, React.

### Transaction Failure Intelligence

Where do a digital bank's transactions fail, why, and which failures are worth trying to recover?

- 180,000 simulated transactions with a 5.93% failure rate, analyzed through 36 SQL questions and a 10-stage lifecycle map.
- 21.6% of customers account for 73.6% of failed value. Risk is only 4th by number of failure events but 1st by dollars.
- One failure reason I had planned to monitor by hand turned out to recover 91.76% of the time, so I moved it to automatic retry.
- Nine recommendations, each with an owner, effort estimate and KPI.

SQL, DuckDB, Python. All data is simulated.

### NYC 311 Service Intelligence

When and where do homelessness-related 311 reports happen in New York City, and do the published dashboards match the source data?

- Cleaned and checked 73,130 official 2023 service requests with Python and 6 SQL analyses. 16,414 requests had no ZIP code, and I say so in the results.
- 128 of 128 comparable measures matched between the SQL output and my Tableau workbooks. Where the two used different definitions, I labeled the difference.

Python, DuckDB, SQL, Tableau.

---

## Other analysis

- [The AI Adoption Paradox](https://github.com/VenkataVarshiniC/AI-Paradox) uses a synthetic panel of 1,500 companies to compare six models. Process redesign and executive alignment explain about 58% of modeled ROI variance.
- [The Trust Gap](https://github.com/VenkataVarshiniC/AI-Human-trust) looks at a public Kaggle dataset of 1,000 human and AI interactions and where people over-trust AI answers.

---

## Skills

**Analysis and reporting:** SQL (PostgreSQL, DuckDB), Python (pandas, scikit-learn), Excel, Power BI, Tableau, dbt
**Business analysis:** requirements gathering, user stories, acceptance criteria, process mapping, stakeholder analysis, UAT, RAID logs, business cases
**Also used:** FastAPI, React, TypeScript, Git and GitHub, Docker
**From coursework:** A/B testing, Figma

---

## Experience and education

- Global Consultant Associate, ITA Group client engagement, University of Maryland
- Systems Analyst, Web Traits capstone, University of Maryland
- Impact Consultant and Team Lead, Impact Consulting Fellowship, University of Maryland
- Teaching Assistant, Systems Analysis and Business Process Modeling, University of Maryland
- M.S. Information Systems and Artificial Intelligence, University of Maryland (December 2026)
- B.Tech Information Technology, Keshav Memorial Institute of Technology (May 2025)
- XR Club at Maryland, first place at the XR Hackathon, and the Deloitte and Maryland DOT case competition

---

## Get in touch

I'm looking for Business Analyst, Data Analyst and Technology Consulting roles. If you'd like to talk, email works best.

[Portfolio](https://varshini-dev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/venkata-varshini-chilukamarri-62b1782b7/) · [Email](mailto:venkatavarshinic@gmail.com)
