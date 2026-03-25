# Healthcare OS Reference Architecture — Constitution

## Preamble

This constitution establishes the foundational principles, governance structure, and interoperability contracts for the Healthcare OS Reference Architecture. Its purpose is to enable **payer systems** and **provider systems** to operate as a coherent, composable ecosystem—where both autonomous agents and human operators can participate reliably through well-defined data contracts.

The healthcare system is a network of interdependent organizations—payers, providers, clearinghouses, registries, and regulators—each operating their own systems. Today, integration between these systems is fragile, bespoke, and opaque. This architecture treats **data as the primary integration surface** and **contracts as the unit of trust**, so that any participant—human or agent—can understand what a system does, what it expects, and what it produces.

---

## Article I — Core Principles

### §1.1 Data-First Interoperability

All systems shall be defined by their **data inputs and data outputs**. Implementation details are private; data contracts are public. A system's value is measured by the reliability and clarity of the data it produces—not by the technology behind it.

### §1.2 Contract-Driven Integration

Every boundary between systems shall be governed by a **formal contract** specifying:

| Contract Element        | Description                                                        |
|-------------------------|--------------------------------------------------------------------|
| **Schema**              | The structure and types of data exchanged (FHIR, X12, custom)     |
| **Semantics**           | The meaning of each field, including code systems and value sets   |
| **Cardinality**         | Required vs. optional fields, multiplicity                         |
| **Timing**              | SLAs for availability, freshness, and latency                      |
| **Error protocol**      | How failures, rejections, and exceptions are communicated          |
| **Versioning**          | How contracts evolve without breaking existing consumers           |

### §1.3 Agent–Human Equivalence

Contracts shall make **no distinction** between a human operator and an autonomous agent as a consumer or producer. If a human can call a system and interpret its output, an agent must be able to do the same—and vice versa. This requires:

- Machine-readable schemas (JSON Schema, FHIR StructureDefinitions, X12 implementation guides)
- Human-readable documentation co-located with every contract
- Deterministic behavior: same inputs → same outputs, regardless of caller

### §1.4 System-as-Inventory-Entry

Every system—whether payer-side or provider-side—shall be registered in a **system inventory** with a canonical entry containing:

| Inventory Field           | Description                                                        |
|---------------------------|--------------------------------------------------------------------|
| **System ID**             | Unique, stable identifier                                          |
| **System Name**           | Human-readable name                                                |
| **Domain**                | `payer` or `provider`                                              |
| **Primary Responsibility**| One-sentence statement of what the system does                     |
| **Inputs**                | List of data contracts consumed (with references)                  |
| **Outputs**               | List of data contracts produced (with references)                  |
| **Upstream Dependencies** | Systems whose outputs this system requires                         |
| **Downstream Consumers**  | Systems that depend on this system's outputs                       |
| **Owner**                 | Organization or team accountable for the system                    |
| **Standards**             | Applicable standards (HL7 FHIR, X12, NCPDP, ICD-10, CPT, etc.)   |

### §1.5 Separation of Concerns

Systems shall be classified by **responsibility**, not by vendor or deployment. A single vendor product that performs claims adjudication and member enrollment is inventoried as **two logical systems** with two separate contract sets. Conversely, multiple microservices that collectively fulfill one responsibility are inventoried as **one logical system**.

---

## Article II — System Domains

The architecture recognizes two primary domains. Each domain has its own inventory document:

| Domain       | Document                                      | Scope                                                        |
|--------------|-----------------------------------------------|--------------------------------------------------------------|
| **Payer**    | [payer_systems.md](./payer_systems.md)        | Health plans, insurers, PBMs, TPAs, Medicaid/Medicare MAOs   |
| **Provider** | [provider_systems.md](./provider_systems.md)  | Hospitals, clinics, physician practices, labs, pharmacies     |

Cross-domain interactions (e.g., prior authorization, claims submission, eligibility verification) are defined by **shared contracts** referenced from both inventories. Neither domain "owns" a cross-domain contract; both must agree on it.

---

## Article III — Data Contract Specification

### §3.1 Contract Structure

Every data contract shall be documented with the following structure:

```yaml
contract:
  id: "CTR-001"
  name: "Eligibility Verification Request"
  version: "2.0.0"
  standard: "X12 270"
  direction: "provider → payer"
  schema_ref: "./schemas/eligibility-270.schema.json"
  
  fields:
    - name: "subscriber_id"
      type: "string"
      required: true
      description: "Member's unique identifier on the payer's system"
    - name: "service_type_codes"
      type: "array<code>"
      required: true
      code_system: "X12 Service Type Codes"
      description: "Types of service being queried"
    # ... additional fields
  
  sla:
    response_time: "≤ 2 seconds (real-time) | ≤ 24 hours (batch)"
    availability: "99.9%"
  
  error_handling:
    - code: "MEMBER_NOT_FOUND"
      description: "Subscriber ID does not match any active member"
    - code: "SERVICE_NOT_COVERED"
      description: "Requested service type is not in the member's benefit plan"
  
  versioning:
    strategy: "semantic"
    breaking_changes: "New major version; old version supported for 12 months"
```

### §3.2 Standard Alignment

Contracts shall align with established healthcare standards wherever applicable:

| Standard   | Use Case                                          |
|------------|---------------------------------------------------|
| HL7 FHIR   | Clinical data exchange, patient records, CDS Hooks |
| X12 EDI    | Claims (837), eligibility (270/271), remittance (835), prior auth (278) |
| NCPDP      | Pharmacy claims and eligibility                    |
| ICD-10     | Diagnosis coding                                   |
| CPT / HCPCS| Procedure coding                                   |
| SNOMED CT  | Clinical terminology                               |
| LOINC      | Laboratory and clinical observations               |
| RxNorm     | Medication terminology                             |

Where no standard exists, contracts shall use JSON Schema with explicit semantic annotations.

### §3.3 Contract Lifecycle

```
DRAFT → PUBLISHED → DEPRECATED → RETIRED
```

- **DRAFT**: Under development; not for production use.
- **PUBLISHED**: Active, versioned, and supported. Breaking changes require a new major version.
- **DEPRECATED**: Superseded by a newer version. A sunset date is announced. Consumers must migrate.
- **RETIRED**: No longer supported. Calls will be rejected.

---

## Article IV — Inventory Governance

### §4.1 Completeness

Every system that produces or consumes data across a domain boundary **must** appear in the inventory. Shadow systems and undocumented integrations violate this constitution.

### §4.2 Accuracy

Inventory entries must reflect the **current** state of the system. When a system's inputs, outputs, or responsibilities change, the inventory must be updated **before** the change is deployed.

### §4.3 Traceability

Every data element that crosses a system boundary must be traceable from **origin to destination**. Given any output field of any system, it must be possible to identify which upstream system(s) and field(s) contributed to its value.

### §4.4 Review Cadence

The inventory shall be reviewed at minimum **quarterly** to ensure entries are current, contracts are honored, and deprecated systems are on a retirement path.

---

## Article V — Agent Interoperability

### §5.1 Agent Capabilities

An agent operating within this architecture may:

- **Discover** systems and contracts via the inventory
- **Invoke** any system for which it holds appropriate credentials and meets the contract's preconditions
- **Produce** outputs conforming to a published contract
- **Chain** operations across systems using contract-defined inputs and outputs
- **Report** errors using contract-defined error protocols

### §5.2 Agent Constraints

An agent shall:

- Never bypass a contract (e.g., accessing a system's internal database directly)
- Never assume contract terms not explicitly documented
- Always include provenance metadata indicating it is an agent (not a human) for auditability
- Respect SLAs and rate limits defined in contracts
- Fail gracefully and report errors through contract-defined channels

### §5.3 Human Override

Humans retain the authority to:

- Override any agent decision where clinical judgment or regulatory discretion is required
- Suspend an agent's access to a system
- Amend contracts that agents depend on (with appropriate versioning and notice)

---

## Article VI — Cross-Domain Contracts

The following are recognized cross-domain interaction patterns. Each is governed by a paired set of contracts (one per direction):

| Interaction               | Direction           | Request Contract | Response Contract |
|---------------------------|---------------------|------------------|-------------------|
| Eligibility Verification  | Provider → Payer    | X12 270          | X12 271           |
| Claims Submission         | Provider → Payer    | X12 837          | X12 999/277       |
| Remittance Advice         | Payer → Provider    | X12 835          | —                 |
| Prior Authorization       | Provider → Payer    | X12 278 / FHIR   | X12 278 / FHIR   |
| Referral                  | Provider → Provider | FHIR Referral    | FHIR Referral     |
| Clinical Data Exchange    | Bidirectional       | FHIR Bundle      | FHIR Bundle       |
| Formulary / Benefit Check | Provider → Payer    | NCPDP / FHIR     | NCPDP / FHIR     |
| Member Attribution        | Payer → Provider    | Custom / FHIR    | Custom / FHIR    |

---

## Article VII — Amendments

This constitution may be amended by consensus of architecture stakeholders. Amendments must:

1. Be proposed in writing with rationale
2. Include an impact assessment on existing systems and contracts
3. Provide a migration path for any affected inventory entries
4. Be versioned and recorded in the repository history

---

## Appendix A — Companion Documents

| Document                                         | Purpose                                            |
|--------------------------------------------------|----------------------------------------------------|
| [payer_systems.md](./payer_systems.md)           | Inventory of payer-domain systems                  |
| [provider_systems.md](./provider_systems.md)     | Inventory of provider-domain systems               |

---

*Version 1.0.0 — Ratified 2026-03-25*
