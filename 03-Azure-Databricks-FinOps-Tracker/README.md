# Azure Databricks Cloud FinOps & DBU Cost-Governance Framework

**Program:** Enterprise Banking Data & AI Modernization (Azure Databricks)  
**Owner:** Senior Technical Program Manager | PMP®  
**Objective:** Establish proactive FinOps guardrails, sprint-level DBU burn tracking, and Azure compute governance to prevent cloud cost overruns across banking delivery teams.

---

## 1. Executive FinOps Governance Strategy
In enterprise banking programs, unmonitored cloud compute is one of the fastest ways to blow through a multi-million-dollar capital budget. Unlike traditional on-premise servers with fixed depreciation, **Azure Databricks** bills dynamically across two layers:
1. **Databricks Units (DBUs):** Processing capability per hour based on workload tier (Jobs Compute, All-Purpose Compute, SQL Warehouses, Serverless).
2. **Underlying Azure Infrastructure:** Virtual Machines (VMs), ADLS Gen2 storage, and VNet/Private Link bandwidth.

As a Technical Program Manager, I enforce **FinOps by Design** from Sprint 1 rather than reacting to CFO/VP escalations at quarter-end.

---

## 2. Mandatory Cluster & Compute Guardrails (Enforced via Cluster Policies)

| Control Area | Engineering Policy Enforced | Cost-Saving & Governance Impact |
| :--- | :--- | :--- |
| **Auto-Termination** | Mandatory **15-minute** inactivity timeout on all interactive/All-Purpose clusters; **10-minute** timeout on SQL Warehouses. | Eliminates idle overnight and weekend VM/DBU burn (saves ~30–40% in dev/UAT). |
| **Workload Segregation** | Strict separation between **All-Purpose Compute** (interactive dev only) and **Jobs Compute** (automated Bronze/Silver/Gold pipelines). | Jobs Compute costs roughly **50–60% less per DBU** than All-Purpose Compute. |
| **Autoscaling Bounds** | Min/Max worker node caps enforced per environment (e.g., Dev: `1–2 workers`, UAT: `2–4 workers`, Prod: `2–8 workers`). | Prevents runaway queries from spinning up oversized VM clusters. |
| **Serverless & Photon** | Enable **Serverless Compute** for bursty SQL BI queries and **Photon** acceleration only where benchmarked to cut runtime >25%. | Pays strictly per second of active query execution without cluster spin-up lag. |
| **Mandatory Cost Tagging** | Every cluster and storage container requires `CostCenter`, `ProgramID`, `Environment`, and `Owner` tags via Azure Policy. | Enables 100% chargeback/showback accuracy for Finance and Executive Sponsors. |

---

## 3. Sample Sprint DBU & Azure Cost Tracker (CAD $)

| Sprint / Phase | Workload Type | Planned Budget (CAD) | Actual Spend (CAD) | Variance (%) | FinOps Action / Commentary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** *(Infra & Setup)* | Workspace Provisioning & VNet | $4,500 | $4,200 | **-6.7%** | On track; Azure Private Endpoints & Unity Catalog configured. |
| **Sprint 2** *(Bronze Ingestion)* | All-Purpose + Jobs Compute | $12,000 | $14,640 | **+22.0%** | **Alert Triggered:** Dev cluster left running over weekend. Enforced 15-min auto-termination policy. |
| **Sprint 3** *(Silver Cleansing)* | Jobs Compute + ADLS Storage | $15,000 | $13,800 | **-8.0%** | Migrated all scheduled ETL jobs from All-Purpose to Jobs Compute; recovered Sprint 2 variance. |
| **Sprint 4** *(Gold & BI)* | Serverless SQL + Jobs Compute | $18,000 | $17,100 | **-5.0%** | Serverless SQL prevented idle warehouse charges during UAT business sign-offs. |
| **Sprint 5** *(GenAI RAG Pilot)* | Vector Search + Model Serving | $14,000 | $13,550 | **-3.2%** | Implemented token limits and scale-to-zero endpoints for non-prod AI testing. |
| **Total To Date** | **Cumulative Program Spend** | **$63,500** | **$63,290** | **-0.3%** | **Program tracking $210 under cumulative baseline budget.** |

---

## 4. Weekly PM FinOps Review Cadence
* **Daily Automated Alerts:** Azure Cost Management budget alerts configured at **50%, 75%, and 90%** of monthly sprint allocation routed directly to the PM and Lead Cloud Architect.
* **Weekly Engineering Standup Check (10 Mins):** Review Databricks System Tables (`system.billing.usage`) to identify top 3 most expensive queries or unoptimized pipelines.
* **Monthly Steering Committee Reporting:** Present unit-cost metrics (e.g., *Cost per 1M records processed* or *Cost per active BI user*) alongside delivery milestones.

