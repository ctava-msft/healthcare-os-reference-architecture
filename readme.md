# Healthcare OS Reference Architecture

A contract-driven reference architecture for healthcare payer and provider system interoperability — designed so that agents and humans can operate as equal participants through well-defined data contracts.

## Documents

| Document | Description |
|---|---|
| [constitution.md](./constitution.md) | Governing principles: data-first interoperability, contract-driven integration, agent–human equivalence, and system inventory standards |
| [payer_systems.md](./payer_systems.md) | Inventory of 10 payer-domain systems (enrollment, claims adjudication, PBM, utilization management, etc.) with inputs, outputs, and contracts |
| [provider_systems.md](./provider_systems.md) | Inventory of 12 provider-domain systems (EHR, billing, LIS, pharmacy, scheduling, etc.) with inputs, outputs, and contracts |

## Core Ideas

- **Every system is an inventory entry** with a defined responsibility, inputs, outputs, and standards
- **Data contracts are the integration surface** — schema, semantics, SLAs, error handling, and versioning
- **Agents and humans are interchangeable** at every contract boundary
- **Cross-domain contracts** (eligibility, claims, prior auth, remittance) are jointly owned by payer and provider domains

## Standards

The architecture builds on established healthcare standards including HL7 FHIR, X12 EDI (270/271, 837, 835, 278), NCPDP, ICD-10, CPT/HCPCS, SNOMED CT, LOINC, and RxNorm.

## License

This project is licensed under the [MIT License](./LICENSE).
