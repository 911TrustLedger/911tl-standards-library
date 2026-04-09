# OASIS / EDXL Standards

## Documents to Collect

| Document | Version | URL | Status |
|---|---|---|---|
| EDXL-DE | 2.0 | https://docs.oasis-open.org/emergency/edxl-de/v2.0/ | 🔲 Download |
| EDXL-CAP | 1.2 | https://docs.oasis-open.org/emergency/cap/v1.2/ | 🔲 Download |
| EDXL-RM | 1.0 | https://docs.oasis-open.org/emergency/edxl-rm/v1.0/ | 🔲 Download |
| EDXL-TEP | 1.1 | https://docs.oasis-open.org/emergency/edxl-tep/v1.1/ | 🔲 Download |
| EDXL-HAVE | 2.0 | https://docs.oasis-open.org/emergency/edxl-have/v2.0/ | 🔲 Download |
| EDXL-SitRep | 1.0 | https://docs.oasis-open.org/emergency/edxl-sitrep/v1.0/ | 🔲 Download |
| TEP ↔ HL7 v2.7.1 Transform | 1.0 | https://docs.oasis-open.org/emergency/ | 🔲 Download |

## Standard Summaries

### EDXL-DE (Distribution Element)
Message routing wrapper. Addresses emergency messages by recipient, geography, or agency type.
Primary relevance to 911TL: message routing layer, not data content.

### EDXL-CAP (Common Alerting Protocol)
Public alert/warning messages. Used for WEA (Wireless Emergency Alerts), IPAWS.
Primary relevance to 911TL: alert origination and dissemination, not incident data.

### EDXL-RM (Resource Messaging)
Requesting and providing emergency equipment, supplies, personnel.
Primary relevance to 911TL: resource request/response normalization — maps to dispatch domain.

### EDXL-TEP (Tracking of Emergency Patients)
Patient tracking from first EMS encounter through hospital admission/release.
Primary relevance to 911TL: THE BRIDGE between 911 incident data and healthcare data.
Key gap: TEP ↔ HL7 v2.7 transform exists. TEP ↔ FHIR R4 transform does NOT.

### EDXL-HAVE (Hospital Availability Exchange)
Hospital bed capacity, ED status, staffing, services.
Primary relevance to 911TL: transport destination decisions, mass casualty management.

### EDXL-SitRep (Situation Reporting)
Summary-level situational awareness across jurisdictions.
Primary relevance to 911TL: incident status aggregation across agencies.

## Known Semantic Gaps
- TEP ↔ FHIR R4 bridge does not exist (only HL7 v2.7)
- Resource type codes vary across RM implementations
- Hospital service codes in HAVE not fully standardized
