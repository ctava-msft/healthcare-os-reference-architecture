# Payer Systems — Inventory

> This document is governed by the [Healthcare OS Constitution](./constitution.md). Every system listed here must conform to the inventory schema defined in Article I §1.4 and the contract specification in Article III.

---

## Overview

Payer-domain systems are operated by health plans, insurers, pharmacy benefit managers (PBMs), third-party administrators (TPAs), and government program administrators (Medicare, Medicaid). Their collective responsibility is to **manage benefit plans, process claims, authorize services, and ensure financial settlement** between payers and providers.

---

## System Inventory

### 1. Member Enrollment & Eligibility

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-001`                                                                                     |
| **System Name**          | Member Enrollment & Eligibility System                                                        |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Maintain the authoritative roster of enrolled members, their coverage periods, and benefit plan assignments. |
| **Owner**                | Enrollment Operations                                                                         |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P001-I1 | Enrollment Application       | Member / Employer / Exchange | X12 834        | New enrollment, termination, or change transactions     |
| CTR-P001-I2 | Eligibility Inquiry          | Provider Systems        | X12 270        | Real-time eligibility verification requests             |
| CTR-P001-I3 | CMS Enrollment File          | CMS                     | Custom / X12   | Medicare Advantage or Medicaid managed care enrollment  |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P001-O1 | Eligibility Response         | Provider Systems        | X12 271        | Member eligibility, benefit summary, copay/coinsurance  |
| CTR-P001-O2 | Member Roster                | Internal Payer Systems  | Internal       | Current active member file with demographics and plan   |
| CTR-P001-O3 | Enrollment Confirmation      | Employer / Exchange     | X12 834        | Confirmation of enrollment transaction                  |

---

### 2. Benefit Configuration

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-002`                                                                                     |
| **System Name**          | Benefit Configuration & Plan Management System                                                |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Define and maintain benefit plan structures including covered services, cost-sharing rules, networks, formularies, and accumulator thresholds. |
| **Owner**                | Product / Actuarial                                                                           |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P002-I1 | Plan Design Specification    | Product Team            | Internal       | Benefit design parameters, copay/coinsurance schedules  |
| CTR-P002-I2 | Regulatory Mandates          | Compliance / CMS        | Internal       | Mandatory benefit requirements (ACA EHBs, state mandates) |
| CTR-P002-I3 | Network Configuration        | Network Management (PAY-008) | Internal   | Provider network tier assignments                       |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P002-O1 | Benefit Rules                | Claims Adjudication (PAY-003) | Internal  | Machine-readable benefit rules for adjudication engine  |
| CTR-P002-O2 | Formulary                    | Pharmacy Benefit (PAY-006) | NCPDP / FHIR | Covered drug list with tier and prior auth rules        |
| CTR-P002-O3 | Member Benefit Summary       | Member Portal / Provider | FHIR Coverage  | Summary of benefits and coverage for a specific member  |

---

### 3. Claims Adjudication

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-003`                                                                                     |
| **System Name**          | Claims Adjudication Engine                                                                    |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Receive, validate, price, and adjudicate healthcare claims against benefit rules, resulting in paid, denied, or pended determinations. |
| **Owner**                | Claims Operations                                                                             |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P003-I1 | Professional Claim           | Provider / Clearinghouse | X12 837P      | Professional (CMS-1500) claims                          |
| CTR-P003-I2 | Institutional Claim          | Provider / Clearinghouse | X12 837I      | Institutional (UB-04) claims                            |
| CTR-P003-I3 | Dental Claim                 | Provider / Clearinghouse | X12 837D      | Dental claims                                           |
| CTR-P003-I4 | Member Eligibility           | Enrollment (PAY-001)    | Internal       | Active member and benefit plan at date of service       |
| CTR-P003-I5 | Benefit Rules                | Benefit Config (PAY-002) | Internal      | Adjudication rules, fee schedules, edits               |
| CTR-P003-I6 | Prior Auth Decisions         | Utilization Mgmt (PAY-004) | Internal    | Approved/denied authorization references               |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P003-O1 | Claim Acknowledgment         | Provider / Clearinghouse | X12 999/277   | Receipt confirmation and initial validation status      |
| CTR-P003-O2 | Remittance Advice            | Provider / Clearinghouse | X12 835       | Payment detail: paid amounts, adjustments, denials      |
| CTR-P003-O3 | Explanation of Benefits      | Member                  | Custom / FHIR  | Member-facing summary of claim processing               |
| CTR-P003-O4 | Claims Data Feed             | Data Warehouse (PAY-009) | Internal      | Adjudicated claims for analytics and reporting          |

---

### 4. Utilization Management / Prior Authorization

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-004`                                                                                     |
| **System Name**          | Utilization Management System                                                                 |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Evaluate prior authorization requests, concurrent reviews, and retrospective reviews to determine medical necessity and appropriateness of services. |
| **Owner**                | Medical Management / Clinical Operations                                                      |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P004-I1 | Prior Auth Request           | Provider Systems        | X12 278 / FHIR | Service authorization request with clinical justification |
| CTR-P004-I2 | Clinical Guidelines          | Medical Policy          | Internal       | Evidence-based medical necessity criteria               |
| CTR-P004-I3 | Member Clinical History      | Claims / Care Mgmt     | Internal / FHIR | Relevant claims history and care management notes       |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P004-O1 | Auth Decision Response       | Provider Systems        | X12 278 / FHIR | Approved, denied, or pended with reason and auth number |
| CTR-P004-O2 | Auth Reference               | Claims Adjudication (PAY-003) | Internal  | Approved auth for claims matching                       |
| CTR-P004-O3 | UM Activity Report           | Regulatory / Quality    | Internal       | Utilization review statistics and turnaround metrics    |

---

### 5. Payment & Financial Settlement

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-005`                                                                                     |
| **System Name**          | Payment & Financial Settlement System                                                         |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Execute financial transactions: provider payments (EFT/check), member reimbursements, capitation payments, and reconciliation. |
| **Owner**                | Finance / Treasury                                                                            |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P005-I1 | Payment Instructions         | Claims Adjudication (PAY-003) | Internal  | Approved payment amounts per claim and provider         |
| CTR-P005-I2 | Capitation Schedule          | Benefit Config (PAY-002) | Internal      | Per-member-per-month capitation rates by provider       |
| CTR-P005-I3 | Banking Details              | Provider Directory (PAY-008) | Internal  | Provider EFT routing information                        |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P005-O1 | EFT / Check Payment          | Provider                | NACHA / Check  | Actual funds transfer to provider                       |
| CTR-P005-O2 | Remittance Advice            | Provider Systems        | X12 835        | Electronic remittance paired with payment               |
| CTR-P005-O3 | Financial Ledger Entries     | General Ledger          | Internal       | Accounting entries for claims reserves and payments     |

---

### 6. Pharmacy Benefit Management

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-006`                                                                                     |
| **System Name**          | Pharmacy Benefit Management System                                                            |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Adjudicate pharmacy claims at point of sale, manage formularies, enforce step therapy and quantity limits, and process pharmacy prior authorizations. |
| **Owner**                | Pharmacy Operations / PBM                                                                     |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P006-I1 | Pharmacy Claim               | Pharmacy                | NCPDP D.0      | Real-time point-of-sale pharmacy claim                  |
| CTR-P006-I2 | Formulary Configuration      | Benefit Config (PAY-002) | Internal      | Drug tier, prior auth, step therapy, quantity rules     |
| CTR-P006-I3 | Member Eligibility           | Enrollment (PAY-001)    | Internal       | Active pharmacy benefit coverage                        |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P006-O1 | POS Adjudication Response    | Pharmacy                | NCPDP D.0      | Real-time paid/denied with member cost-share            |
| CTR-P006-O2 | Pharmacy Claims Feed         | Data Warehouse (PAY-009) | Internal      | Adjudicated pharmacy claims for reporting               |
| CTR-P006-O3 | Formulary Publication        | Providers / Members     | FHIR / NCPDP   | Published formulary for electronic prescribing          |

---

### 7. Care Management & Population Health

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-007`                                                                                     |
| **System Name**          | Care Management & Population Health Platform                                                  |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Identify at-risk members, coordinate care programs, manage disease management and wellness initiatives, and track care gaps. |
| **Owner**                | Clinical Programs / Population Health                                                         |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P007-I1 | Claims & Utilization Data    | Claims / Pharmacy (PAY-003, PAY-006) | Internal | Aggregated claims for risk stratification          |
| CTR-P007-I2 | Clinical Data (ADT, CCD)     | Provider Systems        | FHIR / HL7v2   | Admit/discharge/transfer notifications, care summaries  |
| CTR-P007-I3 | HEDIS / Quality Measures     | Quality (PAY-010)       | Internal       | Care gap identification and measure specifications      |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P007-O1 | Care Plan                    | Provider / Member       | FHIR CarePlan  | Coordinated care plan with goals and interventions      |
| CTR-P007-O2 | Member Outreach Tasks        | Member Engagement       | Internal       | Outreach campaigns, appointment reminders               |
| CTR-P007-O3 | Risk Scores                  | Underwriting / Finance  | Internal       | HCC risk adjustment scores per member                   |

---

### 8. Provider Network Management

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-008`                                                                                     |
| **System Name**          | Provider Network Management System                                                            |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Maintain the provider directory, manage credentialing, contract terms, fee schedules, and network tier assignments. |
| **Owner**                | Network Operations / Contracting                                                              |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P008-I1 | Provider Application         | Provider                | CAQH / Custom  | Credentialing application and supporting documents      |
| CTR-P008-I2 | Contract Terms               | Contracting Team        | Internal       | Negotiated fee schedules, value-based arrangements      |
| CTR-P008-I3 | NPI / PECOS Data             | CMS / NPPES             | CMS Flat File  | National provider identifier registry updates           |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P008-O1 | Provider Directory           | Members / Providers     | FHIR / NDH     | Searchable directory of in-network providers            |
| CTR-P008-O2 | Fee Schedule                 | Claims Adjudication (PAY-003) | Internal  | Contracted rates by procedure and provider              |
| CTR-P008-O3 | Network Status               | Benefit Config (PAY-002) | Internal      | Provider network participation and tier                 |

---

### 9. Data Warehouse & Analytics

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-009`                                                                                     |
| **System Name**          | Enterprise Data Warehouse & Analytics Platform                                                |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Aggregate data from all payer systems to support reporting, analytics, actuarial analysis, regulatory filings, and machine learning models. |
| **Owner**                | Data & Analytics                                                                              |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P009-I1 | Claims Data Feed             | Claims Adjudication (PAY-003) | Internal  | Adjudicated medical claims                              |
| CTR-P009-I2 | Pharmacy Claims Feed         | Pharmacy Benefit (PAY-006) | Internal     | Adjudicated pharmacy claims                             |
| CTR-P009-I3 | Enrollment Data              | Enrollment (PAY-001)    | Internal       | Member demographics, coverage periods, plan assignments |
| CTR-P009-I4 | Provider Data                | Network Mgmt (PAY-008)  | Internal       | Provider attributes, network, specialties               |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P009-O1 | Regulatory Reports           | CMS / State Regulators  | Custom         | MLR, HEDIS, risk adjustment submissions                 |
| CTR-P009-O2 | Analytic Data Sets           | Internal Teams / Agents | Internal       | Curated datasets for actuarial, clinical, and operational analysis |
| CTR-P009-O3 | Dashboard Metrics            | Leadership / Operations | Internal       | KPIs: claims turnaround, denial rates, cost trends      |

---

### 10. Quality & Regulatory Compliance

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PAY-010`                                                                                     |
| **System Name**          | Quality & Regulatory Compliance System                                                        |
| **Domain**               | Payer                                                                                         |
| **Primary Responsibility** | Track quality measures (HEDIS, Stars, CAHPS), ensure regulatory compliance (ACA, HIPAA, state mandates), and manage audit responses. |
| **Owner**                | Quality / Compliance                                                                          |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P010-I1 | Claims & Clinical Data       | Data Warehouse (PAY-009) | Internal      | Data required for quality measure calculation           |
| CTR-P010-I2 | Regulatory Updates           | CMS / State Agencies    | External       | New rules, measure specifications, reporting deadlines  |
| CTR-P010-I3 | Member Satisfaction Data     | Surveys (CAHPS)         | External       | Member experience survey results                        |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-P010-O1 | Quality Measure Results      | CMS / NCQA / State      | HEDIS / Custom | Calculated quality measure scores and submissions       |
| CTR-P010-O2 | Care Gap Alerts              | Care Management (PAY-007) | Internal     | Members missing recommended services                    |
| CTR-P010-O3 | Compliance Status Dashboard  | Leadership              | Internal       | Regulatory compliance status and risk areas             |

---

## Dependency Map

```
                     ┌──────────────┐
                     │  PAY-010     │
                     │  Quality &   │
                     │  Compliance  │
                     └──────┬───────┘
                            │
                     ┌──────▼───────┐
                     │  PAY-009     │
                     │  Data        │◄──────────────────────────────┐
                     │  Warehouse   │                               │
                     └──┬───┬───┬───┘                               │
                        │   │   │                                   │
           ┌────────────┘   │   └────────────┐                      │
           ▼                ▼                ▼                      │
   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐             │
   │  PAY-003     │ │  PAY-006     │ │  PAY-001     │             │
   │  Claims      │ │  Pharmacy    │ │  Enrollment  │             │
   │  Adjudication│ │  Benefit     │ │  & Eligibility│            │
   └──┬───┬───┬───┘ └──────┬───────┘ └──────┬───────┘            │
      │   │   │             │                │                     │
      │   │   │     ┌───────┘                │                     │
      │   │   ▼     ▼                        │                     │
      │   │ ┌──────────────┐                 │                     │
      │   │ │  PAY-002     │◄────────────────┘                     │
      │   │ │  Benefit     │                                       │
      │   │ │  Config      │◄──────────────────────────────┐       │
      │   │ └──────────────┘                               │       │
      │   │                                                │       │
      │   ▼                                         ┌──────┴───────┘
      │ ┌──────────────┐                            │
      │ │  PAY-004     │                     ┌──────────────┐
      │ │  Utilization │                     │  PAY-008     │
      │ │  Management  │                     │  Provider    │
      │ └──────────────┘                     │  Network     │
      │                                      └──────────────┘
      ▼
┌──────────────┐      ┌──────────────┐
│  PAY-005     │      │  PAY-007     │
│  Payment &   │      │  Care        │
│  Financial   │      │  Management  │
└──────────────┘      └──────────────┘
```

---

## Cross-Domain Contracts (Payer Side)

These contracts define the payer's interface with provider-domain systems. See [provider_systems.md](./provider_systems.md) for the provider perspective.

| Contract    | Direction        | Payer System            | Standard    |
|-------------|------------------|-------------------------|-------------|
| Eligibility | Responds to 270  | Enrollment (PAY-001)    | X12 270/271 |
| Claims      | Receives 837     | Claims (PAY-003)        | X12 837     |
| Remittance  | Sends 835        | Payment (PAY-005)       | X12 835     |
| Prior Auth  | Responds to 278  | Util Mgmt (PAY-004)     | X12 278 / FHIR |
| Formulary   | Publishes        | PBM (PAY-006)           | NCPDP / FHIR |
| Directory   | Publishes        | Network (PAY-008)       | FHIR / NDH  |

---

*Governed by [constitution.md](./constitution.md) — Version 1.0.0*
