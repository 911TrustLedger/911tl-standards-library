# CAD Vendor Schemas

## Overview
CAD (Computer Aided Dispatch) systems are where the real normalization problem lives.
Every vendor implements their own data model, code tables, and export formats.
This is the layer BELOW the NENA standards — the proprietary implementation.

## Target Vendors

| Vendor | Product | Market Share | Data Access |
|---|---|---|---|
| Motorola Solutions | PremierOne CAD | Large | API docs, some public |
| Tyler Technologies | New World CAD | Large | API docs |
| Hexagon / Intergraph | CAD | Large | Limited public |
| CentralSquare | CAD | Large | Limited public |
| Tritech (now Motorola) | CAD | Medium | Legacy, limited |
| Console Works | Varies | Medium | |
| Caliber (now Tyler) | CAD | Medium | Legacy |

## What We Need From Each
1. **Incident type code tables** — the full list of call type codes and descriptions
2. **Disposition code tables** — outcome codes and descriptions
3. **Unit status code tables** — status codes used in CAD and radio
4. **Field/schema definitions** — what data elements are captured per incident
5. **Export formats** — how data comes out of the system (CSV, XML, JSON)

## Data Collection Strategy
1. Public API documentation (developer portals)
2. Public records requests to agencies for their code tables (these are public records)
3. Academic datasets (some universities have anonymized CAD data)
4. Direct agency partnerships (Caleb / Alabama — founding partner)
5. Vendor partnerships (eventual commercial relationship)

## Known Public Sources
- NIBRS (FBI National Incident Based Reporting System) — includes nature of call codes
- NEMSIS (National EMS Information System) — EMS incident data standard
- NFIRS (National Fire Incident Reporting System) — fire incident codes
- Local agency open data portals (many publish CAD data publicly)

## NEMSIS — Priority Item
NEMSIS (National EMS Information System) is the national EMS data standard.
Built on FHIR concepts. Maintained by NHTSA.
Contains standardized EMS incident type codes, procedure codes, impression codes.
This is a direct bridge between CAD dispatch and FHIR.
URL: https://nemsis.org/
