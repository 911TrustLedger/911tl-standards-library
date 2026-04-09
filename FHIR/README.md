# HL7 FHIR R4

## Overview
FHIR (Fast Healthcare Interoperability Resources) R4 is the current HL7 standard for health data exchange.
All content is publicly available at https://hl7.org/fhir/R4/

## Relevance to 911TL
FHIR is the healthcare destination for emergency response data.
Obin (Norway partner) is building FHIR-native — making FHIR the target schema for 911TL's healthcare bridge.

## Priority Resources for 911TL Mapping

| FHIR Resource | Relevance | URL |
|---|---|---|
| Encounter | The clinical encounter — maps to 911 incident | https://hl7.org/fhir/R4/encounter.html |
| Patient | Patient demographics — maps to PersonData | https://hl7.org/fhir/R4/patient.html |
| Location | Physical location — maps to PIDF-LO | https://hl7.org/fhir/R4/location.html |
| Observation | Vital signs, triage — maps to TEP clinical data | https://hl7.org/fhir/R4/observation.html |
| Procedure | Interventions — maps to EMS treatment data | https://hl7.org/fhir/R4/procedure.html |
| Organization | Agency/hospital — maps to AgencyData | https://hl7.org/fhir/R4/organization.html |
| Condition | Diagnosis/complaint — maps to chief complaint | https://hl7.org/fhir/R4/condition.html |
| AllergyIntolerance | Allergies | https://hl7.org/fhir/R4/allergyintolerance.html |
| MedicationStatement | Current medications | https://hl7.org/fhir/R4/medicationstatement.html |
| ServiceRequest | Dispatch/resource request — maps to EDXL-RM | https://hl7.org/fhir/R4/servicerequest.html |

## Key Gap
The TEP ↔ HL7 v2.7.1 bidirectional transform exists (OASIS Committee Note).
The TEP ↔ FHIR R4 transform does NOT exist.
This is a founding contribution opportunity for 911TL.

## Documents to Collect
- FHIR R4 full specification (downloadable package)
- US Core Implementation Guide (US-specific FHIR profiles)
- Emergency Care Data Set (NEMSIS) — EMS data standard built on FHIR concepts
