# NEMSIS XSD Schemas

## Status

The canonical NEMSIS XSD zip is at:
`https://nemsis.org/media/nemsis_v3/release-3.5.1/XSDs/NEMSIS_XSDs.zip`

This directory contains **reference reconstructions** of the highest-priority XSD files,
built from the NEMSIS public API documentation and data dictionary.
They are annotated with 911TL mapping notes.

**To get the official files:** Download the zip from nemsis.org and extract here.

## Files in This Directory

| File | Description | 911TL Priority |
|---|---|---|
| `eDisposition_v3.xsd` | Disposition outcome elements (v3.5.0 restructured) | 🔴 Critical |
| `eTimes_v3.xsd` | Incident timestamp chain (PSAP → transfer of care) | 🔴 Critical |
| `eResponse_v3.xsd` | Unit response + CAD incident number linkage | 🔴 Critical |
| `eDispatch_v3.xsd` | Dispatch complaint, EMD card, priority | 🔴 Critical |

## Full NEMSIS XSD File List (to collect)

### EMS Dataset (PCR)
```
EMSDataSet_v3.xsd      — Root schema, imports all sections
eRecord_v3.xsd         — Record metadata
eResponse_v3.xsd       — Agency, CAD incident number, unit type ← PRIORITY
eDispatch_v3.xsd       — Complaint, EMD card, priority ← PRIORITY
eTimes_v3.xsd          — Complete timestamp chain ← PRIORITY
ePatient_v3.xsd        — Patient demographics
ePayment_v3.xsd        — Insurance/billing
eScene_v3.xsd          — Scene location, patient count, MCI
eSituation_v3.xsd      — Chief complaint, clinical impressions ← PRIORITY
eHistory_v3.xsd        — Medical history, medications, allergies
eExam_v3.xsd           — Physical exam
eVitals_v3.xsd         — Vital signs
eCardiacArrest_v3.xsd  — Cardiac arrest data
eLabs_v3.xsd           — Lab values
eAirway_v3.xsd         — Airway management
eProcedures_v3.xsd     — Interventions performed
eMedications_v3.xsd    — Drugs administered
eProtocols_v3.xsd      — Protocols used
eInjury_v3.xsd         — Injury cause (ICD-10)
eDisposition_v3.xsd    — Patient/unit/crew/transport disposition ← PRIORITY
eNarrative_v3.xsd      — Free text narrative
eDevice_v3.xsd         — Monitor/device data
eCrew_v3.xsd           — Crew members
```

### DEM Dataset (Agency Demographics)
```
DEMDataSet_v3.xsd
dAgency_v3.xsd
dConfiguration_v3.xsd
dContact_v3.xsd
dCustom_v3.xsd
dDevice_v3.xsd
dFacility_v3.xsd
dLocation_v3.xsd
dPersonnel_v3.xsd
dVehicle_v3.xsd
```

### Common Types
```
commonTypes_v3.xsd     — Shared simple types used across all schemas
```

## Key 911TL Observations from Schema Analysis

### 1. The CAD Linkage
`eResponse.03` (Incident Number) = the CAD incident number.
This is the join key: `CAD record ←→ NEMSIS PCR ←→ FHIR Encounter`

### 2. Disposition is Now Well-Structured (for EMS)
v3.5.0 restructured eDisposition.12 (one field, 22 codes) into:
- `eDisposition.27` — Unit Disposition (4 values)
- `eDisposition.28` — Patient Evaluation/Care (7 values)
- `eDisposition.29` — Crew Disposition (4 values)
- `eDisposition.30` — Transport Disposition (6 values)

This is the template for 911TL's canonical disposition model.
Police and fire CAD disposition codes need to map to an equivalent structure.

### 3. Incident Type Has Two Layers
- `eDispatch.01` — Free text complaint as reported by dispatch (from CAD)
- `eDispatch.03` — EMD card number (standardized IF EMD is used)
- `eSituation.11` — Provider's primary clinical impression (SNOMED CT)

The gap: agencies without EMD have no standardized incident type code.
The 911TL normalization task: map free-text complaints + vendor codes → canonical taxonomy.

### 4. Priority Has a Standard (IF EMD)
`eDispatch.04` uses Priority Dispatch levels (Echo/Delta/Charlie/Bravo/Alpha/Omega).
Agencies without EMD use numeric priorities (1-5, 1-3, etc.) — no standard.

### 5. NEMSIS Uses Medical Code Standards
SNOMED CT, ICD-10, RxNorm, LOINC — same systems as FHIR R4.
The NEMSIS → FHIR bridge is partially built at the semantic level already.
