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

| Data Element | NENA EIDO | CAD (vendor) | NEMSIS | FHIR R4 | 911TL Canonical |
|---|---|---|---|---|---|
| Disposition code | ⚠️ registry lists common codes, not enforced | ⚠️ every vendor/agency different | ✅ eDisposition.27-31 (structured, standardized in v3.5) | ✅ Encounter.disposition (SNOMED) | `disposition.code` |
| Disposition text | ✅ | ✅ | ✅ | ✅ | `disposition.description` |
| Disposition timestamp | ✅ | ✅ | ✅ eTimes series | ✅ | `disposition.timestamp` |
| Units on scene | ✅ DispatchData | ✅ | ✅ eScene.06 | ❌ | `disposition.units_on_scene` |
| Patient transported | ❌ | ⚠️ | ✅ eDisposition.30 | ✅ | `disposition.patient_transported` |
| Transport destination | ❌ | ⚠️ | ✅ eDisposition.05 | ✅ Encounter.hospitalization | `disposition.transport_destination` |
| Patient evaluation/care | ❌ | ⚠️ | ✅ eDisposition.28 | ⚠️ | `disposition.patient_care` |
| Refusal reason | ❌ | ⚠️ | ✅ eDisposition.31 | ❌ | `disposition.refusal_reason` |

**Normalization gaps:** CAD disposition codes remain the core problem — NEMSIS has actually SOLVED this for EMS. The v3.5.0 standard restructured disposition into 4 clean structured elements using standardized value sets. The gap is: CAD systems (police/fire/general) have no equivalent standardization. NEMSIS shows what the 911TL canonical schema should look like — it's the template.

**Key insight:** NEMSIS disposition codes + FHIR Encounter.disposition (SNOMED) = the canonical target. Map all CAD codes to this.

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

## Domain 8: Incident Timeline (NEMSIS-Derived)

NEMSIS defines the most complete standardized timeline for an emergency event. This should be the template for 911TL's canonical time domain.

| Time Element | NEMSIS | NENA EIDO | CAD (vendor) | 911TL Canonical |
|---|---|---|---|---|
| PSAP Call Received | ✅ eTimes.01 | ✅ | ✅ | `timeline.psap_call` |
| Unit Notified/Dispatched | ✅ eTimes.03 | ✅ | ✅ | `timeline.dispatched` |
| En Route | ✅ eTimes.04 | ✅ | ✅ | `timeline.enroute` |
| Arrived at Scene | ✅ eTimes.05 | ✅ | ✅ | `timeline.onscene` |
| Arrived at Patient | ✅ eTimes.07 | ❌ | ⚠️ | `timeline.patient_contact` |
| Left Scene | ✅ eTimes.09 | ✅ | ✅ | `timeline.left_scene` |
| Arrived at Destination | ✅ eTimes.11 | ❌ | ⚠️ | `timeline.at_destination` |
| Transfer of Care | ✅ eTimes.12 | ❌ | ❌ | `timeline.transfer_of_care` |
| Unit Back in Service | ✅ eTimes.13 | ✅ | ✅ | `timeline.back_in_service` |

**Note:** The timestamp chain PSAP call → dispatch → en route → on scene → patient contact → left scene → destination → transfer → back in service is the foundational audit trail 911TL needs to cryptographically seal.

---

## Summary: Normalization Problem Size (Updated)

| Domain | Fields to Normalize | Complexity | Priority | Key Insight |
|---|---|---|---|---|
| Disposition / Outcome | ~15 fields, thousands of CAD codes | 🔴 Critical | 1 | NEMSIS v3.5 solved this for EMS — use as template |
| Incident Type | ~5 fields, thousands of type codes | 🔴 Critical | 2 | NEMSIS eSituation uses SNOMED — target for all |
| Resource / Unit Status | ~10 fields, hundreds of status codes | 🔴 Critical | 3 | Ten-codes vs plain language vs vendor codes |
| Timeline / Timestamps | ~10 timestamps | 🟢 Lower | 4 | NEMSIS eTimes is the template — well standardized |
| Call / Caller | ~10 fields, relatively contained | 🟡 Medium | 5 | NENA i3 is the authority |
| Patient / Person | ~15 fields, defer largely to NEMSIS/FHIR | 🟡 Medium | 6 | NEMSIS + FHIR R4 together cover this well |
| Location | ~8 fields, mostly standardized | 🟢 Lower | 7 | PIDF-LO + FHIR Location resource |
| Agency / Jurisdiction | ~5 fields, relatively contained | 🟢 Lower | 8 | Agency identifier approach is consistent |

## Next Steps

1. Pull all standards documents into respective folders
2. Extract complete field/element lists from each standard
3. Feed to LLM for proposed canonical schema generation
4. Identify founding partners to validate and govern proposed schema
5. Gather real CAD data exports to validate normalization logic
