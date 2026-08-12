# CST8919 Assignment 2 – Cloud Service Alternatives Report

## CST8919 DevOps - Security and Compliance

**Student Name**: IDRIS JOVIAL SOP NWABO

**Student ID**: 041199877

**Semester**: Spring 2026


---

## Overview

This report maps Azure security services used in CST8919 to their closest **AWS** and **GCP** equivalents, then compares features, security/compliance, pricing, and DevSecOps use.

**Azure services covered:**
- Azure Active Directory (Microsoft Entra ID)
- Azure Monitor & Log Analytics
- Azure Policy
- Defender for Cloud
- Azure Sentinel (Microsoft Sentinel)

---

## Quick Comparison Table

| Azure | AWS Equivalent | GCP Equivalent |
|---|---|---|
| Microsoft Entra ID (Azure AD) | AWS IAM + IAM Identity Center | Cloud Identity + Cloud IAM |
| Azure Monitor & Log Analytics | Amazon CloudWatch | Cloud Monitoring + Cloud Logging |
| Azure Policy | AWS Config | Organization Policy Service |
| Defender for Cloud | GuardDuty + Security Hub | Security Command Center |
| Microsoft Sentinel | Security Lake (+ partner SIEM) | Google Security Operations |

---

## 1. Azure Active Directory (Microsoft Entra ID)

| | Azure | AWS | GCP |
|---|---|---|---|
| **Service** | Microsoft Entra ID | IAM + IAM Identity Center | Cloud Identity + Cloud IAM |
| **Overview** | Cloud identity for SSO, MFA, and access control | IAM manages permissions; Identity Center handles SSO | Cloud Identity manages users; Cloud IAM manages access |
| **Core features** | SSO (OIDC/SAML), MFA, Conditional Access, PIM | Roles/policies, multi-account SSO, temporary credentials | Roles, org hierarchy, Identity-Aware Proxy |
| **Security & compliance** | SOC 2, ISO 27001, PCI DSS, HIPAA, FedRAMP | Same major standards; default-deny IAM model | Same major standards; strong org-level controls |
| **Pricing** | Free tier; P1/P2 for advanced features | IAM/Identity Center free; Cognito charged per users | IAM included; Identity Platform charged per users |
| **DevSecOps** | Managed identities in CI/CD; SSO into GitHub/Azure DevOps | OIDC roles for pipelines (no long-lived keys) | Workload Identity Federation for CI/CD |

---

## 2. Azure Monitor & Log Analytics

| | Azure | AWS | GCP |
|---|---|---|---|
| **Service** | Azure Monitor + Log Analytics | Amazon CloudWatch | Cloud Monitoring + Cloud Logging |
| **Overview** | Collects metrics/logs and alerts; queries with KQL | Metrics, logs, alarms, and Logs Insights queries | Metrics, logs, dashboards, and alerting |
| **Core features** | Diagnostic settings, KQL, alerts, action groups | Logs Insights, metric filters, alarms, dashboards | Log Explorer, sinks to BigQuery, alerting policies |
| **Security & compliance** | Central logs for SOC 2 / ISO / PCI evidence | Pair with CloudTrail for API audit history | Cloud Audit Logs for admin/data access trails |
| **Pricing** | Mainly by log ingestion and retention | Ingestion, storage, and query costs | Log volume and retention beyond free quotas |
| **DevSecOps** | Alerts as code; export logs to Sentinel | Alarms + EventBridge automation | Alert policies + export to SecOps |

*Used in Lab 2 / Assignment 1 for login detection with KQL alerts.*

---

## 3. Azure Policy

| | Azure | AWS | GCP |
|---|---|---|---|
| **Service** | Azure Policy | AWS Config | Organization Policy Service |
| **Overview** | Enforces rules on Azure resources | Checks resource configuration continuously | Sets org-wide configuration constraints |
| **Core features** | Audit/deny rules, initiatives, remediation | Config Rules, conformance packs, history | Org constraints, hierarchy enforcement |
| **Security & compliance** | Maps to CIS, NIST, PCI, ISO baselines | CIS/PCI conformance packs | Supports compliance guardrails at org level |
| **Pricing** | Policy evaluation mostly included | Charged per config items and rule evaluations | Org Policy generally included |
| **DevSecOps** | Policy-as-code in Git; block non-compliant deploys | Fail CI on Config violations | Enforce policies before production apply |

---

## 4. Defender for Cloud

| | Azure | AWS | GCP |
|---|---|---|---|
| **Service** | Microsoft Defender for Cloud | GuardDuty + Security Hub | Security Command Center |
| **Overview** | Cloud security posture and workload protection | Threat detection + finding aggregation | Central security and risk platform |
| **Core features** | Secure score, recommendations, workload plans | Anomaly detection, CIS/PCI checks, vuln scanning | Misconfiguration and threat detection |
| **Security & compliance** | CIS, PCI, NIST, ISO; strong multi-cloud support | Strong inside AWS; partner integrations | Strong inside GCP; Premium/Enterprise tiers |
| **Pricing** | Free basic CSPM; paid plans per resource type | Per data analyzed / findings / scans | Free/limited Standard; paid Premium tiers |
| **DevSecOps** | Block deploys on critical findings; send to Sentinel | EventBridge automation; feed Security Lake | Pub/Sub export; pipeline security gates |

---

## 5. Azure Sentinel (Microsoft Sentinel)

| | Azure | AWS | GCP |
|---|---|---|---|
| **Service** | Microsoft Sentinel | Security Lake (+ partner SIEM) | Google Security Operations |
| **Overview** | Cloud SIEM + SOAR for detection and response | Security data lake; usually needs third-party SIEM | Cloud SIEM with detection and SOAR |
| **Core features** | Connectors, KQL hunting, incidents, Logic Apps playbooks | OCSF data lake, Athena queries, Lambda response | High-volume search, detections, playbooks |
| **Security & compliance** | Supports SOC 2, ISO, PCI, HIPAA monitoring evidence | Open format helps multi-tool compliance workflows | Strong threat intel and incident workflows |
| **Pricing** | Driven by log ingestion volume | Lake storage/query costs + partner SIEM cost | Typically ingest-based packaging |
| **DevSecOps** | Detection-as-code; automated playbooks | EventBridge + Lambda response automation | SOAR playbooks; multi-cloud log ingest |

---

## Narrative Analysis

**Azure** keeps identity, monitoring, policy, posture, and SIEM in one connected platform. That matches what we used in class (App Service → Log Analytics → KQL alerts).

**AWS** splits the same jobs across many services. It is flexible, but you must connect them yourself, and a full SIEM usually means adding a partner tool.

**GCP** is cleaner for org hierarchy and logging, and Google Security Operations gives a real native SIEM.

**Cost tip:** log ingestion is often the biggest bill on all three clouds. Send only useful logs and keep retention under control.

**DevSecOps tip:** use short-lived identities in CI/CD, keep alerts/policies in Git, and turn security findings into pipeline checks—not only dashboards.

---

## References

- Microsoft Learn (Entra ID, Monitor, Policy, Defender for Cloud, Sentinel)
- AWS Docs (IAM, CloudWatch, Config, GuardDuty, Security Hub, Security Lake)
- Google Cloud Docs (Cloud Identity, IAM, Logging/Monitoring, Org Policy, SCC, Security Operations)
