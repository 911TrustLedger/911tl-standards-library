# 911TL Standards Library

A curated repository of public safety data standards relevant to the 911 Trust Ledger (911TL) interoperability and normalization project.

## Purpose

911TL is building a semantic normalization layer for emergency response data — the protocol that translates between disparate CAD systems, NG9-1-1 standards, EMS/patient data, and healthcare interoperability frameworks.

This repository collects the source standards that define the data structures 911TL must normalize across. It is the raw material for building the 911TL canonical schema and field mapping matrix.

## Repository Structure

```
911tl-standards-library/
├── NENA/               # NENA i3, EIDO, and NG9-1-1 standards
├── OASIS-EDXL/         # Emergency Data Exchange Language family
├── P25/                # Project 25 / APCO-25 digital radio standards
├── FHIR/               # HL7 FHIR R4 emergency-relevant resources
├── NIEM/               # National Information Exchange Model
├── CAD-Vendor/         # Public CAD vendor schemas and data dictionaries
└── MATRIX/             # Field mapping matrix — the core work product
```

## Standards Inventory

### NENA (National Emergency Number Association)
| Document | Version | Status | Notes |
|---|---|---|---|
| NENA-STA-010.3b | 2021 | ✅ Located | i3 Standard — core NG9-1-1 architecture, 660pp |
| NENA-STA-021.1a | 2022 | ✅ Located | EIDO — Emergency Incident Data Object |
| NENA-STA-024.1.1 | 2025 | ✅ Located | EIDO Conveyance standard |
| NENA-STA-004.2 | 2024 | ✅ Located | CLDXF — Civic Location Data Exchange Format |

### OASIS / EDXL (Emergency Data Exchange Language)
| Document | Version | Status | Notes |
|---|---|---|---|
| EDXL-DE | 2.0 | ✅ Located | Distribution Element — message routing wrapper |
| EDXL-CAP | 1.2 | ✅ Located | Common Alerting Protocol — public alerts |
| EDXL-RM | 1.0 | ✅ Located | Resource Messaging — equipment/personnel requests |
| EDXL-TEP | 1.1 | ✅ Located | Tracking of Emergency Patients |
| EDXL-HAVE | 2.0 | ✅ Located | Hospital Availability Exchange |
| EDXL-SitRep | 1.0 | ✅ Located | Situation Reporting |

### HL7 / FHIR
| Document | Version | Status | Notes |
|---|---|---|---|
| FHIR R4 Core | 4.0.1 | 🔲 To collect | Focus: Encounter, Patient, Location, Observation, Procedure |
| EDXL-TEP ↔ HL7 v2.7.1 | 1.0 | ✅ Located | Existing bidirectional transform spec — gaps to FHIR R4 |

### P25 / APCO
| Document | Version | Status | Notes |
|---|---|---|---|
| TIA-102 Series | Current | 🔲 To collect | P25 interface standards — unit status, dispatch events |

### NIEM (National Information Exchange Model)
| Document | Version | Status | Notes |
|---|---|---|---|
| NIEM Justice Domain | 5.x | 🔲 To collect | Person, Vehicle, Location types used in EIDO |
| NIEM Emergency Management | 5.x | 🔲 To collect | |

### CAD Vendor Schemas
| Vendor | Document | Status | Notes |
|---|---|---|---|
| Various | Public API/data dictionaries | 🔲 To collect | Motorola PremierOne, Tyler New World, Tritech, etc. |

## The Core Problem

Every standard above defines the **envelope** — field names, message structure, required vs. optional elements. None of them standardize the **semantic contents** — the code values, taxonomies, and vocabularies that populate those fields.

Examples:
- EIDO defines a `dispositionCode` field. It does not define what the codes mean.
- Every CAD vendor, every agency, implements their own disposition codes.
- `GOA`, `GONEPRIOR`, `GNA`, `Gone on Arrival`, `10-90` all mean the same thing.

911TL solves this by building a canonical normalized schema — a Rosetta Stone — that every system translates through.

## The Matrix

See `MATRIX/field-mapping.md` for the cross-standard field mapping work product.

The matrix maps:
- **Rows**: Semantic data domains (Incident Identity, Location, Caller, Disposition, Resource, Patient, etc.)
- **Columns**: Each standard's field name(s) for that domain
- **Gaps**: Fields that exist in some standards but not others
- **Conflicts**: Fields where standards use different semantics for the same concept

## Contributing

This is a 911TL Foundation working document. Standards documents should be added as PDFs or links. Do not commit copyrighted documents that are not publicly available — note the source and access method instead.

## License

Repository structure and original work product (matrix, schema drafts) © 911 Trust Ledger Foundation.
Referenced standards are the property of their respective standards bodies (NENA, OASIS, HL7, TIA, NIEM).
