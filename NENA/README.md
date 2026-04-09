# NENA Standards

## Documents to Collect

| Document | Version | URL / Access | Status |
|---|---|---|---|
| NENA-STA-010.3b | 2021 | https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/nena-sta-010.3b-2021_i3_stan.pdf | 🔲 Download |
| NENA-STA-021.1a | 2022 | https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/nena-sta-021.1a_eido_json_20.pdf | 🔲 Download |
| NENA-STA-024.1.1 | 2025 | https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/NENA-STA-024.1.1-2025_EIDO_C.pdf | 🔲 Download |
| NENA-STA-004.2 | 2024 | https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/NENA-STA-004.2-2024_CLDXF_20.pdf | 🔲 Download |

## GitHub Repos (machine-readable schemas)

| Repo | Content | URL |
|---|---|---|
| NENA911/Logging-Service | Logging Service YAML | https://github.com/NENA911/Logging-Service |
| NENA911/EIDO-JSON | EIDO OpenAPI schema | https://github.com/NENA911/EIDO-JSON |
| NENA911/EIDO-Conveyance-Incident-Data-API | EIDO Conveyance API | https://github.com/NENA911/EIDO-Conveyance-Incident-Data-API |
| NENA911/WebSocket-Subscribe-Notify | WebSocket subscribe/notify | https://github.com/NENA911/WebSocket-Subscribe-Notify |

## Key Data Elements (from initial research)

### EIDO Data Components
- EIDO Header (IncidentTrackingIdentifier, version, timestamps)
- Agent Data (who handled the call)
- Agency Data (owning agency)
- Incident Data (type, status, location, narrative)
- Call Data (call ID, answer time, callback numbers, media type)
- Dispatch Data (resources assigned, incident type)
- Disposition Data ⚠️ outcome codes NOT standardized
- Person Data (caller/subject — maps to NIEM PersonType)
- Vehicle Data
- Location Data (PIDF-LO civic and geo)
- Emergency Resource Data (units, status)
- Notes Data (free text)
- Additional Data
- Alarms and Sensors

### Known Semantic Gaps
- Disposition codes: standard requires them, does not define them
- Incident type codes: IANA registry exists, adoption inconsistent
- Unit status codes: registry exists, local customization rampant
- Priority levels: no standard at all
