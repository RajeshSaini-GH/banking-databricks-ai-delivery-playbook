# Loyalty Program Data Ingestion & Personalized Promotions Pipeline

**Use Case:** Enterprise Banking Loyalty Modernization & Next-Best-Offer Activation  
**Platform:** Microsoft Azure (ADLS Gen2, Entra ID) + Azure Databricks (Delta Lake, Unity Catalog)  
**Owner:** Senior Technical Program Manager | PMP® | SAFe® SPC

---

## 1. Business Context & Program Objective
Drawing from real-world experience modernizing tier-1 banking loyalty ecosystems (**SCENE cloud/Data Lake integration** and **retail cash rewards platforms**), this blueprint demonstrates how a Technical Program Manager governs the end-to-end data lifecycle—from raw partner/transaction ingestion to privacy-compliant, promotion-ready customer segments.

**Business Outcome:** Reduce campaign data preparation cycles from multi-week batch handoffs to automated daily/near-real-time Medallion pipelines while enforcing strict Canadian privacy and consent controls.

---

## 2. End-to-End Loyalty Medallion Architecture
```mermaid
flowchart LR
    A[Partner POS & Card Transactions] -->|Batch / API Ingestion| B[ADLS Gen2 Raw Landing]
    C[CRM Consent & Member Profile] -->|Encrypted Sync| B
    B -->|Bronze: Raw Append + Schema Check| D[Databricks Bronze Tables]
    D -->|Silver: Dedupe, Consent Filter & PII Masking| E[Databricks Silver Tables]
    E -->|Gold: Member 360 & Offer Propensity| F[Databricks Gold Feature Store]
    G[Unity Catalog: RBAC, Lineage & Masking] <--> D
    G <--> E
    G <--> F
    F -->|Governed Segment Push| H[Campaign / Promotion Engine]
    F -->|Executive ROI| I[Power BI Campaign Dashboard]

    style G fill:#1f4e78,stroke:#ffffff,stroke-width:2px,color:#ffffff
    style F fill:#d9534f,stroke:#ffffff,stroke-width:2px,color:#ffffff
```

---

## 3. Medallion Sprint Breakdown & Governance Gates

| Layer | Engineering Scope | PM Governance & Privacy Gate |
| :--- | :--- | :--- |
| **Bronze** *(Retrieval & Ingestion)* | Ingest raw loyalty accrual/redemption events, card transactions, and partner feeds into Delta Lake. | Source-to-target record reconciliation; dead-letter quarantine for malformed partner payloads. |
| **Silver** *(Cleansing & Consent)* | Resolve member identities across channels; enforce `marketing_opt_out` filtering; mask PII (`Name`, `Email`, `Account_ID`) via **Unity Catalog**. | Privacy & InfoSec sign-off verifying marketing teams only access tokenized `Member_ID` keys. |
| **Gold** *(Promotion Readiness)* | Aggregate 30/60/90-day spend velocity, category affinity, and point balances into `gold_promotion_eligibility` tables. | Business Sponsor & Finance sign-off on offer eligibility rules, liability accruals, and KPI definitions. |

---

## 4. Paired Program KPIs (Value + Control)
* **Campaign Speed-to-Market:** Cut audience segmentation lead time from 10+ business days to automated daily refreshes.
* **Promotion Redemption Lift:** Track incremental spend and point redemption across targeted cohorts vs. holdout control groups.
* **Privacy & Consent Integrity:** `100%` suppression of opted-out profiles prior to Gold layer promotion activation.
* **Financial & Point Reconciliation:** `0.00%` variance between loyalty point liabilities and General Ledger posting records.

### Live Databricks SQL & Visualization Proof
![Loyalty Promotions SQL Output](./Gold-Loyalty-Promotions-SQL-Output_T.JPG)
![Loyalty Promotions Chart](./Gold-Loyalty-Promotions-SQL-Output_V.JPG)

