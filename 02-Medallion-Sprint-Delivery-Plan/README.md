# Medallion Architecture Sprint Delivery Plan & RAID Log

**Program:** Legacy Core Banking Data Migration to Azure Databricks Lakehouse  
**Delivery Methodology:** Hybrid Agile (2-Week Sprints + Banking Stage-Gate Governance)  
**Author:** Senior Technical Program Manager | PMP®

---

## 1. Program Overview & Delivery Approach
Migrating legacy banking datasets (e.g., Commercial Lending, Retail Deposits, or Transaction History) onto a cloud lakehouse fails when teams treat it purely as an IT lift-and-shift. This delivery framework structures execution across **6 Sprints (12 Weeks)** using **Databricks Medallion Architecture (Bronze -> Silver -> Gold)**, embedding security, data quality, and business validation into every sprint.

---

## 2. 12-Week Medallion Sprint Roadmap

| Sprint & Timeline | Medallion Layer | Key Engineering & Governance Deliverables | Definition of Done (DoD) & Gate Sign-Off |
| :--- | :--- | :--- | :--- |
| **Sprint 1** (Weeks 1–2) | **Foundation & Security** | Provision Azure Databricks workspace (VNet-injected), ADLS Gen2 containers, Microsoft Entra ID RBAC groups, and Unity Catalog metastore in **Canada Central**. | InfoSec penetration/network boundary sign-off; cluster auto-termination & FinOps policies active. |
| **Sprint 2** (Weeks 3–4) | **Bronze Layer** *(Raw Ingestion)* | Build automated ingestion pipelines (Lakeflow / Azure Data Factory) pulling raw tables from legacy on-prem SQL/mainframe into Delta Lake Bronze tables. | 100% row-count reconciliation against source systems; automated schema drift alerts configured. |
| **Sprint 3** (Weeks 5–6) | **Silver Layer** *(Cleansing & Privacy)* | Apply deduplication, null handling, standardization, and **Unity Catalog column-level PII masking** (SIN, account numbers, customer names). | Privacy Office verifies masked PII views; automated data lineage graph validated in Unity Catalog. |
| **Sprint 4** (Weeks 7–8) | **Silver Layer** *(Integration & QA)* | Join customer, account, and transaction entities; implement automated data quality expectations (quarantine bad records without breaking pipelines). | Data Steward approves data quality thresholds (>99.8% accuracy); zero critical defects in UAT. |
| **Sprint 5** (Weeks 9–10) | **Gold Layer** *(Business & AI Ready)* | Build aggregated, business-domain Gold star schemas for **Power BI regulatory dashboards** and feature tables for downstream AI/ML models. | Business Sponsor signs off on KPI calculations matching legacy regulatory reports. |
| **Sprint 6** (Weeks 11–12) | **Cutover & Hypercare** | Parallel run comparison (Legacy vs. Gold), production cutover, SIEM audit log verification, and handover to L2 Data Ops support. | Formal Operational Readiness Review (ORR) & **OSFI Governance Gate** approval; legacy batch jobs decommissioned. |

---

## 3. Banking Cloud Migration RAID Log (Executive Sample)

| ID | Category | Description | Impact | Mitigation / Action Plan | Owner | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R-01** | **Risk** | Upstream legacy mainframe extracts contain undocumented schema changes or corrupted date formats. | **High** (Delays Silver transformations) | Implement schema evolution rules in Bronze and automated data quality quarantine tables in Sprint 2; run weekly source-system profiling. | Lead Data Engineer / PM | **Mitigated** |
| **R-02** | **Risk** | InfoSec / Privacy sign-off delays UAT access to production-like customer data. | **High** (Stalls Sprint 4 UAT) | Shift-left privacy review in Sprint 1; use synthetic data for Sprints 2–3 and enforce Unity Catalog dynamic PII masking prior to UAT. | Technical PM & Privacy Lead | **Active** |
| **A-01** | **Assumption** | All Azure and Databricks services will be deployed strictly within **Canada Central** to satisfy Canadian data residency requirements. | **Medium** | Verified in Azure Policy guardrails during Sprint 1 infrastructure setup. | Cloud Architect | **Validated** |
| **I-01** | **Issue** | Unoptimized all-purpose clusters left running overnight during Sprint 2 testing caused a 22% spike in DBU burn rate. | **Medium** (Budget variance) | Enforced mandatory 15-minute auto-termination cluster policy and migrated scheduled runs to lower-cost Job Compute. | Technical PM | **Closed** |
| **D-01** | **Dependency** | Enterprise firewall & ExpressRoute rules must be opened between on-prem data center and Azure Private Endpoints before Sprint 2 ingestion. | **High** (Critical path blocker) | Submitted firewall change requests 3 weeks ahead in Sprint 0; tracked daily on Network Engineering standup. | Technical PM & Network Lead | **Resolved** |

---

## 4. Key Sprint Metrics Tracked by the PM
* **Pipeline Reliability Rate:** Percentage of scheduled Bronze/Silver/Gold jobs completing within SLA window.
* **Data Reconciliation Variance:** Record count and financial balance variance between legacy source and Gold tables (Target: `0.00%`).
* **FinOps Unit Cost:** DBU spend per terabyte processed vs. baseline sprint forecast.
* **Governance Coverage:** Percentage of Gold tables with complete Unity Catalog lineage, owner tags, and RBAC policies.
