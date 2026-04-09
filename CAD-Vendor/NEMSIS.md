# NEMSIS — National EMS Information System

## Overview
NEMSIS is the national EMS data standard maintained by NHTSA and operated by the University of Utah.
Current version: v3.5.1 (Critical Patch 6)
Publicly available at: https://nemsis.org/

## Why NEMSIS is Critical for 911TL

NEMSIS is the most mature standardized data model sitting at the intersection of 911 dispatch and healthcare:
- Ties directly to CAD dispatch (eDispatch section captures the 911 CAD incident number)
- Captures clinical patient data in a standardized way
- Already maps toward FHIR concepts (v3 built with HL7 alignment in mind)
- **Publicly available research dataset** — 30M+ EMS activations from 49 states
- XSD schemas are publicly downloadable — machine-readable source material

## NEMSIS Patient Care Report (PCR) Structure

The core document is the PatientCareReport (PCR). Sections:

| Section | Element Prefix | Content |
|---|---|---|
| Record | eRecord | PCR metadata, software, timestamps |
| Response | eResponse | Agency, incident number, unit info, type of service |
| Dispatch | eDispatch | CAD complaint, dispatch priority, EMD codes |
| Times | eTimes | PSAP call time, dispatch, en route, on scene, transport, destination |
| Patient | ePatient | Demographics, name, DOB, gender, address |
| Payment | ePayment | Insurance, billing info |
| Scene | eScene | Location, number of patients, MCI flag |
| Situation | eSituation | Chief complaint, primary/secondary impression |
| History | eHistory | Medical history, medications, allergies |
| Physical Exam | eExam | Body systems assessment |
| Vitals | eVitals | BP, HR, SpO2, GCS, pain scale, temp |
| Cardiac Arrest | eArrest | Arrest data, CPR, AED |
| Labs | eLabs | Lab values |
| Airway | eAirway | Airway management |
| Procedures | eProcedures | Interventions, response to treatment |
| Medications | eMedications | Drugs administered, route, dose, response |
| Protocols | eProtocols | Protocols used |
| Injury | eInjury | Injury cause (ICD-10), mechanism |
| Disposition | eDisposition | Patient/unit/crew/transport disposition |
| Narrative | eNarrative | Free text narrative |
| Device | eDevice | Monitor/device data |
| Crew | eCrew | Crew members, certification levels |

## Key Fields for 911TL Mapping

### Dispatch Bridge (CAD ↔ NEMSIS)
- `eResponse.03` — Incident Number (assigned by 911 CAD system) ← **THIS IS THE LINK**
- `eResponse.04` — EMS Response Number (internal EMS unit ID)
- `eDispatch.01` — Complaint Reported by Dispatch
- `eDispatch.02` — EMD Performed (yes/no)
- `eDispatch.03` — EMD Card Number
- `eDispatch.05` — Dispatch Priority

### Times (Critical for incident timeline)
- `eTimes.01` — PSAP Call Date/Time ← matches NENA i3
- `eTimes.03` — Unit Notified by Dispatch
- `eTimes.05` — Arrived at Scene
- `eTimes.07` — Arrived at Patient
- `eTimes.09` — Unit Left Scene
- `eTimes.11` — Arrived at Destination
- `eTimes.12` — Transfer of Patient Care
- `eTimes.13` — Unit Back in Service

### Disposition (v3.5.0 restructured into 4 elements)
- `eDisposition.27` — Unit Disposition (Patient Contact Made / No Patient Contact / Cancelled)
- `eDisposition.28` — Patient Evaluation/Care (Evaluated and Care Provided / Refused Care / etc.)
- `eDisposition.29` — Crew Disposition
- `eDisposition.30` — Transport Disposition (Transport by This Unit / Another Unit / No Transport)
- `eDisposition.31` — Reason for Refusal/Release

### Situation (maps to NENA Incident Type)
- `eSituation.07` — Chief Complaint (free text)
- `eSituation.09` — Primary Symptom
- `eSituation.11` — Provider's Primary Impression (SNOMED CT codes)
- `eSituation.12` — Provider's Secondary Impression

## Standardized Code Systems Used in NEMSIS
NEMSIS uses established medical code systems — this is the FHIR bridge:
- **SNOMED CT** — clinical impressions, procedures
- **ICD-10** — injury cause, diagnosis
- **RxNorm** — medications
- **LOINC** — vital signs, lab values

These are the same code systems FHIR R4 uses. NEMSIS is already partially FHIR-compatible at the semantic level.

## Public Data Access
NEMSIS publishes annual research datasets:
- 2024 Public-Release Research Dataset available by request
- 30M+ EMS activations, 49 states
- Anonymized patient data
- **This is the training data for 911TL disposition normalization**

Request at: https://nemsis.org/

## Documents to Collect
| Document | URL | Status |
|---|---|---|
| NEMSIS v3.5.1 Data Dictionary | https://nemsis.org/technical-resources/version-3/version-3-data-dictionaries/ | 🔲 |
| NEMSIS v3.5.1 XSD Schemas | https://nemsis.org/technical-resources/version-3/version-3-resources/ | 🔲 |
| NEMSIS CAD Dataset Data Dictionary | https://nemsis.org/technical-resources/version-3/version-3-data-dictionaries/ | 🔲 |
| Extended Data Definitions v3.5.0 | https://nemsis.org/media/nemsis_v3/release-3.5.0/DataDictionary/ | 🔲 |
