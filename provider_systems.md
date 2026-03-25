# Provider Systems — Inventory

> This document is governed by the [Healthcare OS Constitution](./constitution.md). Every system listed here must conform to the inventory schema defined in Article I §1.4 and the contract specification in Article III.

---

## Overview

Provider-domain systems are operated by hospitals, health systems, physician practices, ambulatory surgery centers, laboratories, imaging centers, pharmacies, and post-acute care facilities. Their collective responsibility is to **deliver clinical care, document encounters, manage orders and results, and submit claims for reimbursement**.

---

## System Inventory

### 1. Electronic Health Record (EHR)

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-001`                                                                                     |
| **System Name**          | Electronic Health Record System                                                               |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Serve as the authoritative clinical record for patient encounters, including documentation, problem lists, medications, allergies, and clinical notes. |
| **Owner**                | Clinical Informatics / CMIO                                                                   |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V001-I1 | Patient Registration         | Registration (PRV-002)  | HL7v2 ADT / FHIR | Demographics, insurance, and encounter creation       |
| CTR-V001-I2 | Lab Results                  | LIS (PRV-005)           | HL7v2 ORU / FHIR | Laboratory result values filed to patient chart       |
| CTR-V001-I3 | Imaging Results              | RIS/PACS (PRV-006)      | HL7v2 ORU / FHIR | Radiology reports and image references               |
| CTR-V001-I4 | External Clinical Data       | HIE / Other Providers   | FHIR / C-CDA    | Continuity of Care Documents, referral summaries      |
| CTR-V001-I5 | Eligibility Response         | Payer (PAY-001)         | X12 271 / FHIR  | Member eligibility and benefit details                |
| CTR-V001-I6 | Prior Auth Decision          | Payer (PAY-004)         | X12 278 / FHIR  | Authorization approval/denial for ordered services    |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V001-O1 | Clinical Documentation       | All Provider Systems    | FHIR / C-CDA   | Progress notes, discharge summaries, H&P              |
| CTR-V001-O2 | Orders                       | CPOE / LIS / RIS       | HL7v2 ORM / FHIR | Medication, lab, imaging, and referral orders        |
| CTR-V001-O3 | Problem List / Diagnoses     | Coding (PRV-004)        | ICD-10 / SNOMED | Active diagnoses for encounter coding                |
| CTR-V001-O4 | CDS Hooks Requests           | CDS Systems             | FHIR CDS Hooks  | Clinical context for decision support                |
| CTR-V001-O5 | ADT Notifications            | Payer (PAY-007) / HIE   | HL7v2 ADT / FHIR | Admit, discharge, transfer events                    |

---

### 2. Patient Registration & Access

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-002`                                                                                     |
| **System Name**          | Patient Registration & Access System                                                          |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Register patients, verify identity, capture demographics and insurance information, and initiate eligibility verification with payers. |
| **Owner**                | Patient Access / Revenue Cycle                                                                |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V002-I1 | Patient Demographics         | Patient / Scheduling    | Manual / FHIR   | Name, DOB, address, contact, insurance card info      |
| CTR-V002-I2 | Eligibility Response         | Payer (PAY-001)         | X12 271         | Confirmed eligibility, copay, deductible status       |
| CTR-V002-I3 | MPI Match Results            | MPI (PRV-011)           | Internal / FHIR | Matched patient identity from master patient index    |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V002-O1 | Patient Record               | EHR (PRV-001)           | HL7v2 ADT / FHIR | Registered patient with encounter, demographics      |
| CTR-V002-O2 | Eligibility Inquiry          | Payer (PAY-001)         | X12 270         | Real-time eligibility check request                   |
| CTR-V002-O3 | Insurance Verification       | Billing (PRV-003)       | Internal        | Verified payer, plan, and member ID for billing       |

---

### 3. Billing & Claims Submission

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-003`                                                                                     |
| **System Name**          | Billing & Claims Submission System                                                            |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Generate and submit claims to payers, manage accounts receivable, post payments from remittance, and handle denials and appeals. |
| **Owner**                | Revenue Cycle Management                                                                      |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V003-I1 | Coded Encounter              | Coding (PRV-004)        | Internal        | Finalized diagnosis and procedure codes for encounter |
| CTR-V003-I2 | Charge Capture               | EHR / Charge Capture    | Internal        | Itemized charges from clinical encounter              |
| CTR-V003-I3 | Insurance Verification       | Registration (PRV-002)  | Internal        | Payer, plan, member ID, and authorization references  |
| CTR-V003-I4 | Remittance Advice            | Payer (PAY-005)         | X12 835         | Payment details, adjustments, and denial reasons      |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V003-O1 | Professional Claim           | Payer (PAY-003) / Clearinghouse | X12 837P | CMS-1500 professional claim submission               |
| CTR-V003-O2 | Institutional Claim          | Payer (PAY-003) / Clearinghouse | X12 837I | UB-04 institutional claim submission                 |
| CTR-V003-O3 | Patient Statement            | Patient                 | Custom          | Balance due after insurance processing                |
| CTR-V003-O4 | Denial / Appeal              | Payer (PAY-003)         | X12 277 / Custom | Appeal with supporting documentation                |
| CTR-V003-O5 | Revenue Data Feed            | Financial Systems       | Internal        | Posted payments, adjustments, AR aging for accounting |

---

### 4. Medical Coding

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-004`                                                                                     |
| **System Name**          | Medical Coding System                                                                         |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Translate clinical documentation into standardized diagnosis (ICD-10) and procedure (CPT/HCPCS) codes for billing and reporting. |
| **Owner**                | Health Information Management (HIM)                                                           |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V004-I1 | Clinical Documentation       | EHR (PRV-001)           | FHIR / C-CDA   | Progress notes, operative reports, discharge summaries|
| CTR-V004-I2 | Problem List / Diagnoses     | EHR (PRV-001)           | ICD-10 / SNOMED | Physician-documented diagnoses                        |
| CTR-V004-I3 | Coding Guidelines            | CMS / AMA               | External        | Official ICD-10-CM, CPT, and HCPCS coding rules      |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V004-O1 | Coded Encounter              | Billing (PRV-003)       | Internal        | Finalized ICD-10 and CPT/HCPCS codes per encounter   |
| CTR-V004-O2 | DRG Assignment               | Billing (PRV-003)       | MS-DRG / APR-DRG | Diagnosis-related group for inpatient encounters     |
| CTR-V004-O3 | Coding Quality Metrics       | HIM Leadership          | Internal        | Coding accuracy, productivity, and query rates        |

---

### 5. Laboratory Information System (LIS)

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-005`                                                                                     |
| **System Name**          | Laboratory Information System                                                                 |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Manage laboratory test orders, specimen tracking, result reporting, and quality control for clinical and reference laboratory operations. |
| **Owner**                | Laboratory / Pathology                                                                        |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V005-I1 | Lab Orders                   | EHR (PRV-001)           | HL7v2 ORM / FHIR | Ordered laboratory tests with clinical context       |
| CTR-V005-I2 | Specimen Information         | Collection / Instrument | Internal        | Specimen identifiers, collection time, source        |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V005-O1 | Lab Results                  | EHR (PRV-001)           | HL7v2 ORU / FHIR | Result values, reference ranges, abnormal flags      |
| CTR-V005-O2 | Reportable Results           | Public Health           | HL7v2 / ELR     | Mandated reportable condition lab results             |
| CTR-V005-O3 | Lab Charges                  | Billing (PRV-003)       | Internal        | Billable lab tests performed                          |

---

### 6. Radiology / Imaging (RIS/PACS)

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-006`                                                                                     |
| **System Name**          | Radiology Information System / PACS                                                           |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Manage imaging orders, schedule studies, store and distribute images (PACS), and deliver radiology reports. |
| **Owner**                | Radiology                                                                                     |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V006-I1 | Imaging Orders               | EHR (PRV-001)           | HL7v2 ORM / FHIR | Ordered imaging studies with clinical indication     |
| CTR-V006-I2 | DICOM Images                 | Modalities              | DICOM           | Acquired images from CT, MRI, X-ray, US, etc.       |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V006-O1 | Radiology Report             | EHR (PRV-001)           | HL7v2 ORU / FHIR | Interpreted radiology report (impression, findings)  |
| CTR-V006-O2 | Image Archive                | Clinicians / External   | DICOM / DICOMweb | Stored images accessible via PACS viewer             |
| CTR-V006-O3 | Imaging Charges              | Billing (PRV-003)       | Internal        | Billable imaging procedures (technical + professional)|

---

### 7. Pharmacy Information System

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-007`                                                                                     |
| **System Name**          | Pharmacy Information System                                                                   |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Process medication orders, manage dispensing workflows, check drug interactions, and submit pharmacy claims to PBMs. |
| **Owner**                | Pharmacy                                                                                      |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V007-I1 | Medication Orders            | EHR (PRV-001)           | HL7v2 ORM / FHIR | Prescribed medications with dosage and frequency     |
| CTR-V007-I2 | Formulary                    | Payer PBM (PAY-006)     | NCPDP / FHIR    | Covered medications, tiers, prior auth requirements  |
| CTR-V007-I3 | Patient Allergies            | EHR (PRV-001)           | FHIR             | Allergy list for interaction checking                |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V007-O1 | Dispensing Record            | EHR (PRV-001)           | FHIR / HL7v2    | Medication dispensed, dose, quantity, time            |
| CTR-V007-O2 | Pharmacy Claim               | Payer PBM (PAY-006)     | NCPDP D.0       | Point-of-sale pharmacy claim                         |
| CTR-V007-O3 | Drug Interaction Alerts      | EHR (PRV-001) / Clinician | Internal      | Flagged drug-drug and drug-allergy interactions      |

---

### 8. Scheduling

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-008`                                                                                     |
| **System Name**          | Scheduling System                                                                             |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Manage appointment scheduling for clinic visits, procedures, and ancillary services including patient self-scheduling and provider templates. |
| **Owner**                | Operations / Patient Access                                                                   |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V008-I1 | Scheduling Request           | Patient / Referral / Portal | FHIR / Custom | Appointment request with preferred time, provider, type |
| CTR-V008-I2 | Provider Templates           | Providers               | Internal        | Available time slots, locations, visit types          |
| CTR-V008-I3 | Referral / Auth Reference    | EHR / Payer             | FHIR / Internal | Referral or authorization tied to scheduled service   |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V008-O1 | Appointment Confirmation     | Patient / EHR           | FHIR / HL7v2 SIU | Confirmed appointment with time, location, provider |
| CTR-V008-O2 | Scheduling Analytics         | Operations              | Internal        | Utilization, no-show rates, wait times                |

---

### 9. Clinical Decision Support (CDS)

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-009`                                                                                     |
| **System Name**          | Clinical Decision Support System                                                              |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Provide evidence-based clinical recommendations, alerts, and order sets at the point of care to improve safety and quality. |
| **Owner**                | Clinical Informatics                                                                          |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V009-I1 | Clinical Context             | EHR (PRV-001)           | FHIR CDS Hooks  | Patient data, current orders, encounter context      |
| CTR-V009-I2 | Knowledge Base               | Clinical Content Vendor | CQL / Internal  | Evidence-based rules, guidelines, order sets          |
| CTR-V009-I3 | Payer Coverage Rules         | Payer (PAY-002/PAY-004) | FHIR / CRD      | Coverage requirements and documentation templates    |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V009-O1 | CDS Recommendations          | EHR (PRV-001) / Clinician | FHIR CDS Hooks | Alerts, suggestions, info cards, proposed orders     |
| CTR-V009-O2 | Documentation Templates      | EHR (PRV-001)           | FHIR Questionnaire | Pre-populated forms for prior auth and compliance   |

---

### 10. Health Information Exchange (HIE) Gateway

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-010`                                                                                     |
| **System Name**          | Health Information Exchange Gateway                                                           |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Facilitate the secure exchange of clinical data with external providers, HIEs, and public health agencies through query-based and push-based exchange models. |
| **Owner**                | IT / Interoperability                                                                         |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V010-I1 | Outbound Clinical Data       | EHR (PRV-001)           | FHIR / C-CDA    | Patient summaries, referral documents for sharing    |
| CTR-V010-I2 | Inbound Queries              | External Providers / HIE | FHIR / IHE XCA | Requests for patient data from authorized parties    |
| CTR-V010-I3 | Consent Directives           | Patient / EHR           | FHIR Consent    | Patient-granted data sharing permissions             |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V010-O1 | Shared Clinical Documents    | External Providers      | FHIR / C-CDA    | Patient data sent to requesting care teams           |
| CTR-V010-O2 | Inbound Clinical Data        | EHR (PRV-001)           | FHIR / C-CDA    | External data retrieved and filed into patient chart |
| CTR-V010-O3 | Public Health Reports        | Public Health Agencies  | HL7v2 / eCR / FHIR | Syndromic surveillance, case reports, immunizations |

---

### 11. Master Patient Index (MPI)

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-011`                                                                                     |
| **System Name**          | Enterprise Master Patient Index                                                               |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Maintain a single, deduplicated patient identity across all provider systems, resolving duplicates and linking records from multiple sources. |
| **Owner**                | HIM / IT                                                                                      |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V011-I1 | Patient Demographics         | Registration (PRV-002) / EHR | HL7v2 ADT / FHIR | Patient identity attributes for matching          |
| CTR-V011-I2 | External Identity Feeds      | HIE (PRV-010)           | FHIR / IHE PIX  | Patient identities from external organizations       |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V011-O1 | Matched Patient Identity     | Registration (PRV-002) / EHR | FHIR / IHE PIX | Canonical patient ID and linked identifiers        |
| CTR-V011-O2 | Duplicate Candidates         | HIM Staff               | Internal        | Potential duplicate records requiring manual review  |

---

### 12. Patient Portal

| Field                    | Value                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------|
| **System ID**            | `PRV-012`                                                                                     |
| **System Name**          | Patient Portal                                                                                |
| **Domain**               | Provider                                                                                      |
| **Primary Responsibility** | Provide patients with secure access to their health records, appointment scheduling, messaging with care teams, and bill payment. |
| **Owner**                | Digital Health / Patient Experience                                                           |

**Inputs:**

| Contract ID | Name                         | Source                  | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V012-I1 | Patient Health Data          | EHR (PRV-001)           | FHIR            | Lab results, medications, visit summaries, notes     |
| CTR-V012-I2 | Appointment Availability     | Scheduling (PRV-008)    | FHIR / Internal | Open appointment slots for self-scheduling           |
| CTR-V012-I3 | Patient Statements           | Billing (PRV-003)       | Internal        | Outstanding balances and payment history              |

**Outputs:**

| Contract ID | Name                         | Consumer                | Standard       | Description                                             |
|-------------|------------------------------|-------------------------|----------------|---------------------------------------------------------|
| CTR-V012-O1 | Patient Messages             | EHR (PRV-001) / Care Team | FHIR / Internal | Patient-initiated messages, symptom reports          |
| CTR-V012-O2 | Scheduling Requests          | Scheduling (PRV-008)    | FHIR / Internal | Patient self-scheduled appointment requests          |
| CTR-V012-O3 | Patient-Reported Data        | EHR (PRV-001)           | FHIR Questionnaire | Completed intake forms, PROMs, consent             |

---

## Dependency Map

```
                              ┌──────────────┐
                              │  PRV-010     │
                              │  HIE         │◄────────────────────┐
                              │  Gateway     │                     │
                              └──────┬───────┘                     │
                                     │                             │
                              ┌──────▼───────┐              ┌─────┴────────┐
                              │  PRV-001     │              │  PRV-011     │
                     ┌───────►│  EHR         │◄────────────►│  MPI         │
                     │        │              │              └──────────────┘
                     │        └─┬──┬──┬──┬───┘
                     │          │  │  │  │
        ┌────────────┘   ┌──────┘  │  │  └──────────┐
        │                │         │  │              │
 ┌──────┴───────┐ ┌──────▼──────┐  │  │  ┌───────────▼──┐
 │  PRV-009     │ │  PRV-005    │  │  │  │  PRV-006     │
 │  CDS         │ │  LIS        │  │  │  │  RIS/PACS    │
 └──────────────┘ └─────────────┘  │  │  └──────────────┘
                                   │  │
                    ┌──────────────┘  └──────────────┐
                    │                                │
             ┌──────▼───────┐                 ┌──────▼───────┐
             │  PRV-007     │                 │  PRV-002     │
             │  Pharmacy    │                 │  Registration│
             └──────────────┘                 └──────┬───────┘
                                                     │
                              ┌──────────────┐       │
                              │  PRV-004     │       │
                              │  Coding      │       │
                              └──────┬───────┘       │
                                     │               │
                              ┌──────▼───────┐       │
                              │  PRV-003     │◄──────┘
                              │  Billing     │
                              └──────────────┘

                ┌──────────────┐         ┌──────────────┐
                │  PRV-008     │         │  PRV-012     │
                │  Scheduling  │◄───────►│  Patient     │
                └──────────────┘         │  Portal      │
                                         └──────────────┘
```

---

## Cross-Domain Contracts (Provider Side)

These contracts define the provider's interface with payer-domain systems. See [payer_systems.md](./payer_systems.md) for the payer perspective.

| Contract    | Direction        | Provider System              | Standard    |
|-------------|------------------|------------------------------|-------------|
| Eligibility | Sends 270        | Registration (PRV-002)       | X12 270/271 |
| Claims      | Sends 837        | Billing (PRV-003)            | X12 837     |
| Remittance  | Receives 835     | Billing (PRV-003)            | X12 835     |
| Prior Auth  | Sends 278        | EHR (PRV-001) / CDS (PRV-009) | X12 278 / FHIR |
| Rx Claims   | Sends NCPDP      | Pharmacy (PRV-007)           | NCPDP D.0   |
| ADT Notify  | Sends ADT        | EHR (PRV-001)                | HL7v2 / FHIR |

---

*Governed by [constitution.md](./constitution.md) — Version 1.0.0*
