# 911TL Field Mapping Matrix

## Purpose

This matrix maps semantic data domains across all relevant public safety standards to scope the normalization problem for the 911TL canonical schema.

**Reading the matrix:**
- ✅ = Field exists and is defined in this standard
- ⚠️ = Field exists but semantic content (codes/values) is NOT standardized
- ❌ = Field does not exist in this standard
- 🔲 = Not yet researched

**Key insight:** ✅ means the envelope exists. ⚠️ means the real normalization work lives here.

---

## Domain 1: Incident Identity

| Data Element | NENA EIDO | EDXL-DE | EDXL-SitRep | CAD (vendor) | 911TL Canonical |
|---|---|---|---|---|---|
| Incident ID (global) | ✅ IncidentTrackingIdentifier | ✅ IncidentID | ✅ | ⚠️ varies by vendor | `incident.id` |
| Incident ID (local/CAD) | ✅ local agency ID | ❌ | ❌ | ✅ | `incident.local_id` |
| Incident Type | ⚠️ incidentTypeCommon (registry exists, adoption varies) | ❌ | ⚠️ | ⚠️ thousands of codes | `incident.type_code` |
| Incident Type (text) | ✅ | ✅ | ✅ | ✅ | `incident.type_description` |
| Incident Status | ⚠️ incidentStatusCommon | ❌ | ⚠️ | ⚠️ | `incident.status` |
| Priority | ❌ | ❌ | ❌ | ⚠️ varies: 1-5, A-E, custom | `incident.priority` |
| Creation Timestamp | ✅ | ✅ | ✅ | ✅ | `incident.created_at` |
| Last Updated Timestamp | ✅ lastUpdateTimeStamp | ✅ | ✅ | ✅ | `incident.updated_at` |
| Owning Agency | ✅ agencyIdentifier | ✅ | ✅ | ✅ | `incident.agency_id` |

**Normalization gaps:** Incident Type and Priority are the biggest problems. Thousands of CAD codes need mapping to a canonical taxonomy.

---

## Domain 2: Location

| Data Element | NENA EIDO | EDXL-DE | NENA i3 | FHIR R4 | 911TL Canonical |
|---|---|---|---|---|---|
| Civic address | ✅ PIDF-LO | ✅ | ✅ PIDF-LO | ✅ Address resource | `location.civic` |
| Geo coordinates | ✅ lat/long | ✅ GML | ✅ | ✅ | `location.geo` |
| Altitude/floor | ✅ | ⚠️ | ✅ | ✅ | `location.altitude` |
| Location confidence | ✅ | ❌ | ✅ | ⚠️ | `location.confidence` |
| Location method | ✅ | ❌ | ✅ | ❌ | `location.method` |
| Cross street | ✅ CrossStreet type | ❌ | ❌ | ❌ | `location.cross_street` |
| Location type | ⚠️ registry exists | ❌ | ❌ | ❌ | `location.type` |

**Normalization gaps:** Location format is relatively well standardized (PIDF-LO). Main gap is altitude/indoor location and confidence levels.

---

## Domain 3: Call / Caller

| Data Element | NENA EIDO | NENA i3 | EDXL-DE | FHIR R4 | 911TL Canonical |
|---|---|---|---|---|---|
| Call ID | ✅ callIdentifier | ✅ | ❌ | ❌ | `call.id` |
| ANI (caller number) | ✅ | ✅ | ❌ | ❌ | `call.ani` |
| ALI (caller location) | ✅ | ✅ | ❌ | ❌ | `call.ali` |
| Call answer timestamp | ✅ answerDate | ✅ | ❌ | ❌ | `call.answered_at` |
| Call type (voice/text/video) | ✅ | ✅ | ❌ | ❌ | `call.media_type` |
| Call back number | ✅ CallBackData | ✅ | ❌ | ❌ | `call.callback_number` |
| Caller name | ✅ PersonData | ❌ | ❌ | ✅ Patient | `caller.name` |
| Caller role | ⚠️ PersonRole registry | ❌ | ❌ | ❌ | `caller.role` |

**Normalization gaps:** Call data is primarily a NENA domain. FHIR doesn't model the 911 call itself, only the resulting patient encounter.

---

## Domain 4: Disposition / Outcome

| Data Element | NENA EIDO | CAD (vendor) | EDXL-SitRep | FHIR R4 | 911TL Canonical |
|---|---|---|---|---|---|
| Disposition code | ⚠️ registry lists common codes, not enforced | ⚠️ every vendor/agency different | ⚠️ | ✅ Encounter.disposition (SNOMED) | `disposition.code` |
| Disposition text | ✅ | ✅ | ✅ | ✅ | `disposition.description` |
| Disposition timestamp | ✅ | ✅ | ✅ | ✅ | `disposition.timestamp` |
| Units on scene | ✅ DispatchData | ✅ | ❌ | ❌ | `disposition.units_on_scene` |
| Patient transported | ❌ | ⚠️ | ❌ | ✅ | `disposition.patient_transported` |
| Transport destination | ❌ | ⚠️ | ❌ | ✅ Encounter.hospitalization | `disposition.transport_destination` |

**Normalization gaps:** THIS IS THE CORE PROBLEM. Disposition codes are the single largest normalization challenge. Thousands of agency-specific codes that mean the same things. Examples of codes that all mean "Gone on Arrival": GOA, GONEPRIOR, GNA, GONARRIVAL, 10-90, CANCEL-GOA, UTL, UNFOUNDED-GOA.

---

## Domain 5: Dispatch / Resources

| Data Element | NENA EIDO | EDXL-RM | P25 | FHIR R4 | 911TL Canonical |
|---|---|---|---|---|---|
| Unit ID | ✅ EmergencyResourceData | ✅ | ✅ RadioID | ❌ | `resource.unit_id` |
| Unit type | ⚠️ EmergencyResourceType registry | ⚠️ | ❌ | ❌ | `resource.type` |
| Unit status | ⚠️ PrimaryUnitStatus registry | ⚠️ | ⚠️ P25 status codes | ❌ | `resource.status` |
| Dispatch timestamp | ✅ | ✅ | ❌ | ❌ | `resource.dispatched_at` |
| En route timestamp | ✅ | ✅ | ⚠️ | ❌ | `resource.enroute_at` |
| On scene timestamp | ✅ | ✅ | ⚠️ | ❌ | `resource.onscene_at` |
| Clear timestamp | ✅ | ✅ | ⚠️ | ❌ | `resource.cleared_at` |
| Responding agency | ✅ | ✅ | ❌ | ❌ | `resource.agency_id` |

**Normalization gaps:** Unit status codes are a major problem. Ten-codes (10-7, 10-8, etc.), plain language, and vendor-specific codes all represent the same states.

---

## Domain 6: Patient / Person

| Data Element | NENA EIDO | EDXL-TEP | FHIR R4 | NIEM | 911TL Canonical |
|---|---|---|---|---|---|
| Person ID | ✅ NIEM PersonType | ✅ | ✅ Patient.id | ✅ | `person.id` |
| Name | ✅ | ✅ | ✅ | ✅ | `person.name` |
| DOB | ✅ | ✅ | ✅ | ✅ | `person.dob` |
| Gender | ✅ | ✅ | ✅ | ✅ | `person.gender` |
| Chief complaint | ❌ | ✅ | ✅ Condition | ❌ | `patient.chief_complaint` |
| Triage category | ❌ | ✅ | ⚠️ Observation | ❌ | `patient.triage` |
| Vital signs | ❌ | ✅ | ✅ Observation | ❌ | `patient.vitals` |
| Allergies | ❌ | ⚠️ | ✅ AllergyIntolerance | ❌ | `patient.allergies` |
| Medications | ❌ | ⚠️ | ✅ MedicationStatement | ❌ | `patient.medications` |
| Person role in incident | ⚠️ PersonRole registry | ✅ | ❌ | ❌ | `person.role` |

**Normalization gaps:** Patient data is where FHIR and TEP are richest. NENA EIDO is weakest here — by design, it defers to TEP/FHIR for clinical data. The bridge between incident identity and patient identity is a key gap.

---

## Domain 7: Agency / Jurisdiction

| Data Element | NENA EIDO | EDXL-DE | FHIR R4 | 911TL Canonical |
|---|---|---|---|---|
| Agency ID (global) | ✅ FQDN-based | ✅ | ✅ Organization.id | `agency.id` |
| Agency name | ✅ | ✅ | ✅ | `agency.name` |
| Agency type | ⚠️ IANA registry | ⚠️ | ⚠️ | `agency.type` |
| Jurisdiction boundary | ✅ GIS-based | ❌ | ❌ | `agency.jurisdiction` |
| Primary discipline | ⚠️ | ⚠️ | ❌ | `agency.discipline` |

---

## Summary: Normalization Problem Size

| Domain | Fields to Normalize | Complexity | Priority |
|---|---|---|---|
| Disposition / Outcome | ~15 fields, thousands of code values | 🔴 Critical | 1 |
| Incident Type | ~5 fields, thousands of type codes | 🔴 Critical | 2 |
| Resource / Unit Status | ~10 fields, hundreds of status codes | 🔴 Critical | 3 |
| Call / Caller | ~10 fields, relatively contained | 🟡 Medium | 4 |
| Location | ~8 fields, mostly standardized | 🟢 Lower | 5 |
| Patient / Person | ~15 fields, defer largely to FHIR | 🟡 Medium | 6 |
| Agency / Jurisdiction | ~5 fields, relatively contained | 🟢 Lower | 7 |

## Next Steps

1. Pull all standards documents into respective folders
2. Extract complete field/element lists from each standard
3. Feed to LLM for proposed canonical schema generation
4. Identify founding partners to validate and govern proposed schema
5. Gather real CAD data exports to validate normalization logic
