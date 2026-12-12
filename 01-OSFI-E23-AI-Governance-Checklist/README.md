# OSFI E-23 & Enterprise Banking AI/Data Stage-Gate Checklist

**Purpose:** A practical stage-gate checklist used by Technical Program Managers to align **Azure Databricks** engineering deliverables with **Canadian Banking Risk, Privacy, Audit, and OSFI E-23 (Model Risk Management)** requirements before production release.

---

## Gate 1: Data Ingestion & Privacy Readiness (Bronze -> Silver)
- **Data Residency Verified:** All Azure Data Lake Storage (ADLS Gen2) and Databricks workspaces are provisioned strictly within **Canada Central / Canada East** Azure regions.
- **Network Isolation:** Virtual Network (VNet) injection and Private Endpoints are enabled; zero public internet exposure for data planes.
- **PII & Sensitive Data Discovery:** Automated tagging applied in **Unity Catalog** for customer PII (SIN, account numbers, names, addresses).
- **Dynamic Data Masking:** Column-level masking and row-level security policies enforced via **Microsoft Entra ID (RBAC)** so non-production and unauthorized users cannot view raw PII.
- **Data Lineage Captured:** End-to-end automated lineage verified in Unity Catalog from source ingestion to Silver tables.

## Gate 2: Model & AI Development Controls (Gold -> Sandbox)
- **Model Inventory Registration:** AI/ML model or RAG agent registered in **Unity Catalog Model Registry** with assigned business owner, risk tier, and version history.
- **Training Data Auditability:** Exact Delta Lake table versions (Time Travel snapshots) used for training or RAG indexing are logged and reproducible.
- **Bias & Drift Testing:** Model validation metrics documented and reviewed independently by Model Risk Management (MRM) per **OSFI E-23** standards.
- **GenAI Guardrails & Hallucination Controls:** Retrieval-Augmented Generation (RAG) prompts restricted to approved, cited knowledge bases with fallback responses when confidence is low.

## Gate 3: Production Cutover, FinOps & Ongoing Monitoring
- **Audit Logging Enabled:** Azure Diagnostic Logs and Databricks Unity Catalog audit logs streaming to the bank’s central SIEM (e.g., Microsoft Sentinel).
- **FinOps & Compute Guardrails:** Cluster policies enforce auto-termination (15–30 mins), maximum DBU caps, and budget alerts in Azure Cost Management.
- **Human-in-the-Loop (HITL) Escalation:** Clear operational runbook defining when AI outputs require manual analyst/compliance officer review.
- **Executive & Risk Sign-Off:** Formal sign-off obtained from InfoSec, Enterprise Data Governance, Privacy Office, and Business Sponsor.

