# NIST CSF 2.0 Readiness Assessment & Risk Register (Fictional Clinic)

A cybersecurity GRC (Governance, Risk, and Compliance) portfolio project assessing a fictional 18-person outpatient clinic against **25 NIST Cybersecurity Framework (CSF) 2.0** controls[cite: 12].

> **Disclaimer:** *Greenfield Family Clinic* is a fictional scenario created for portfolio and educational purposes. All projected residual risk scores and risk reductions assume the recommended controls are implemented and have **not** been tested in a live environment.

---

## Project Overview

| Attribute | Details |
| :--- | :--- |
| **Organization** | Greenfield Family Clinic (18 staff, 1 outpatient location, 1 part-time IT contractor) |
| **Core Systems** | Cloud Electronic Health Records (EHR) platform (HTTPS enabled) + On-premise Office File Server (scanned patient records) |
| **Framework** | NIST CSF 2.0 (25 controls across Govern, Identify, Protect, Detect, Respond, and Recover) |
| **Scoring Model** | Likelihood (1–5) × Impact (1–5) = Risk Score (1–25) |
| **Overall Posture** | **HIGH RISK** — critical gaps in authentication, network segmentation, and server patching |

---

## Readiness Scorecard (25 Controls Assessed)

| Control Status | Count | % of Total | Interpretation |
| :--- | :---: | :---: | :--- |
| **Met** | 0 | 0% | Control is fully implemented and operating effectively |
| **Partial** | 10 | 40% | Control exists in part but leaves significant security gaps |
| **Missing** | 15 | 60% | Control is absent; requires immediate policy or technical rollout |
| **Total** | **25** | **100%** | Complete 25-control baseline across all 6 NIST CSF 2.0 functions |

---

## Projected Risk Reduction Summary

| Risk Metric | Inherent (Current) | Projected Residual* | Projected Change |
| :--- | :---: | :---: | :---: |
| **Average Risk Score (1–25)** | 17.0 | 7.4 | **−56%** |
| **Critical / High Risks (Score ≥ 15)** | 18 | 0 | 18 projected below High |

*\*Assumes all planned controls are implemented; not verified through live testing.*

---

## Top 5 Immediate Priorities (0–30 Days)

| Priority | Control ID | Gap Identified | Recommended Quick-Win Action |
| :---: | :--- | :--- | :--- |
| **P1** | `PR.AA-03` | No MFA on cloud EHR platform | Enable MFA across all 18 staff accounts on the cloud EHR system immediately. |
| **P2** | `PR.IR-01` | Shared guest & staff Wi-Fi network | Isolate guest Wi-Fi onto a separate VLAN blocked from the internal file server. |
| **P3** | `PR.PS-02` | File server unpatched for 8 months | Apply critical OS security patches and establish a monthly maintenance window. |
| **P4** | `PR.AA-01` | Shared reception login & delayed offboarding | Issue individual reception logins and enforce a mandatory offboarding checklist. |
| **P5** | `PR.DS-01` / `PR.DS-11` | Unencrypted laptops & same-room backups | Enable BitLocker/FileVault on all laptops and deploy encrypted off-site cloud backups. |

---

## Key Gaps Identified Across CSF Functions

- **Govern (`GV`)** — No formal leadership risk objectives, written security policy, RACI/accountability matrix, or vendor security vetting (e.g., SOC 2 reviews).
- **Identify (`ID`)** — Outdated hardware inventory, no software/cloud inventory (shadow IT blind spots), and no recurring vulnerability scanning or formal risk ranking[cite: 13].
- **Protect (`PR`)** — Missing EHR MFA, shared reception accounts, unencrypted laptops, same-room untested backups, an 8-month patch lag on the file server, and flat Wi-Fi[cite: 13, 14].
- **Detect (`DE`)** — No firewall intrusion/DNS monitoring, unmonitored antivirus alerts, and no centralized log retention or review process.
- **Respond & Recover (`RS` / `RC`)** — No written incident response playbook, breach notification procedures, or tested disaster recovery plan (RTO/RPO)[cite: 15].

---

## Repository Contents

```text
├── README.md
├── Hardik_NIST_CSF_Risk_Register_Full.pdf   # Executive Summary + full 25-control Risk Register
└── (add your .xlsx workbook here if uploading it)
