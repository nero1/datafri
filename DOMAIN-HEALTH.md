# DatAfri Health Domain Protocol

**Version:** 0.1
**Revision:** 1
**Status:** Draft, open for community review
**License:** Creative Commons Attribution 4.0
**Depends on:** DatAfri Base Protocol v0.1
**Repository:** https://github.com/nero1/datafri

---

## Abstract

DatAfri Health is a domain protocol extending DatAfri Base with structures for community health observations, point-of-entry screenings, outbreak intelligence signals, and clinical referrals. It is designed for the realities of African public health deployment: community health workers operating offline for days, point-of-entry screenings at land and air borders, ministry-level aggregation, and situation reporting to international partners.

The protocol is structurally compatible with HL7 FHIR R4 (v4.0.1) and the WHO AFRO Integrated Disease Surveillance and Response Technical Guidelines Third Edition (WHO/AF/WHE/CPI/05, 2019). Records produced under this protocol can be mapped to either standard through documented field correspondences.

---

## Scope

This protocol defines payload structures for four record types:

- **Health Observation** — a single health event at the point of care or community level.
- **Screening Record** — a point-of-entry or community screening event.
- **Outbreak Signal** — an aggregate signal indicating possible outbreak activity.
- **Referral** — a structured handoff from one care setting to another.

This protocol does not define payloads for clinical electronic medical records intended for hospital EMR systems. Those use cases are better served by direct FHIR R4 implementation, to which DatAfri Health provides documented mapping.

---

## Reference implementations

| Application | Description | URL |
|---|---|---|
| Asibi | Offline-first community health worker triage PWA | asibi.vercel.app |
| BorderHealth | Point-of-entry health screening | borderhealth.vercel.app |
| EpiRadar | Outbreak intelligence dashboard | epiradar.vercel.app |
| EpiSitRep AI | AI-assisted situation report generator | episitrepai.vercel.app |

All four are in advanced development with core architectures operational. They form a complete pipeline from point-of-care capture through border screening, aggregated outbreak intelligence, and automated international-format reporting.

---

## Domain version

Records produced under this specification declare `domain_version: "0.1"` in the envelope.

---

## Common payload conventions

### Location representation

```json
{
  "location": {
    "country": "NG",
    "admin_1": "Kano",
    "admin_2": "Kano Municipal",
    "admin_3": "Fagge",
    "coordinates": {
      "lat": 12.0022,
      "lon": 8.5919,
      "accuracy_m": 50
    },
    "generalized": false
  }
}
```

`country` — ISO 3166-1 alpha-2. Required.
`admin_1` — state, region, province. Required when known.
`admin_2` — LGA, district. Optional.
`admin_3` — ward, sub-county. Optional.
`coordinates` — optional. When present, `accuracy_m` declares the accuracy radius in metres.
`generalized` — boolean. True if coordinates have been deliberately degraded. When true, the privacy block MUST include a `location_generalized` minimization entry.

### Subject representation

```json
{
  "subject": {
    "demographic_id": "asibi-subj-xkp8m4n1",
    "age_band": "5-14",
    "sex": "F",
    "preferred_language": "ha"
  }
}
```

`demographic_id` — an opaque pseudonym scoped to the originating source. MUST be generated as a random UUID or HMAC-based pseudonym per the base protocol's demographic ID security requirements. MUST NOT be a plain hash of any real identifier. This allows linking records about the same subject within one system without exposing identity across systems.

**Cross-system linkage risk.** An aggregator receiving records from multiple sources will see different demographic_ids for the same patient. While these cannot be directly linked, an aggregator with access to auxiliary data (timestamps, locations, complaint patterns) could potentially re-identify subjects through inference. When records from multiple sources are aggregated for purposes other than longitudinal direct care, the `cross_source_pseudonym_replaced` minimization transformation MUST be applied before sharing.

`age_band` — standard WHO bands: `under_1`, `1-4`, `5-14`, `15-24`, `25-49`, `50-64`, `65_plus`. Exact ages are not stored to minimize re-identification risk.

`sex` — one of: `M`, `F`, `intersex`, `unknown`. Records biological sex for clinical purposes.

`preferred_language` — ISO 639-1 or ISO 639-3 code. Standard codes for major African languages: `ha` (Hausa), `yo` (Yoruba), `ig` (Igbo), `sw` (Swahili), `am` (Amharic), `wo` (Wolof), `zu` (Zulu).

When a record is non-personal or aggregate, the entire `subject` field is omitted. The privacy block's `subject_present` MUST be false when the subject field is absent.

### Time representation

Timestamps in payloads are Unix epoch seconds. When local time matters for clinical interpretation, an additional `local_time_iso` field carries ISO 8601 local time with timezone offset. Example: `"local_time_iso": "2024-05-22T14:30:00+01:00"`.

### Climate context source attestation

Climate context blocks are producer-attested. There is no cryptographic verification that the data matches a named source. For research-grade use, the record's integrity block MUST cover the payload (which includes the climate context) to establish that the producing system attested to this specific context at signing time. Consumers requiring stronger guarantees SHOULD independently verify a sample against the named source.

---

## Record type 1: Health Observation

### Domain identifier

Domain `health`, `payload.type: "observation"`, `domain_version: "0.1"`.

### Payload structure

```json
{
  "payload": {
    "type": "observation",
    "domain_version": "0.1",
    "observed_at": 1716381600,
    "local_time_iso": "2024-05-22T14:00:00+01:00",
    "observer_role": "chw",
    "subject": {
      "demographic_id": "asibi-subj-xkp8m4n1",
      "age_band": "5-14",
      "sex": "F",
      "preferred_language": "ha"
    },
    "location": {
      "country": "NG",
      "admin_1": "Kano",
      "admin_2": "Kano Municipal",
      "admin_3": "Fagge",
      "generalized": false
    },
    "presenting_complaints": ["fever", "headache", "chills"],
    "vital_signs": {
      "temperature_c": 39.2,
      "respiratory_rate": 22
    },
    "suspected_conditions": [
      {
        "code": "malaria",
        "icd11": "1F40",
        "confidence": "probable"
      }
    ],
    "triage_outcome": "refer_clinic",
    "climate_context": {
      "ambient_temperature_c": 38,
      "rainfall_24h_mm": 0,
      "relative_humidity_pct": 22,
      "heat_index_c": 41,
      "season": "harmattan",
      "flood_alert_active": false,
      "source": "open-meteo",
      "fetched_at": 1716381545,
      "backfilled": false
    },
    "actions_taken": ["ors_provided", "referral_issued"],
    "notes": ""
  }
}
```

### Field definitions

`type` — `"observation"`.

`domain_version` — `"0.1"`. Allows payload versioning independent of the base spec.

`observed_at` — Unix epoch seconds of the observation event. May differ from `envelope.created_at` if entered retrospectively.

`local_time_iso` — ISO 8601 with timezone offset. Strongly recommended for clinical accuracy.

`observer_role` — one of: `chw`, `nurse`, `clinician`, `screener`, `self_report`, `community_volunteer`, `lab_technician`.

`subject` — follows the common subject representation. Omitted for aggregate observations.

`location` — follows the common location representation.

`presenting_complaints` — array of complaint code strings. Common values: `fever`, `headache`, `chills`, `cough`, `difficulty_breathing`, `diarrhoea`, `vomiting`, `rash`, `joint_pain`, `fatigue`, `jaundice`, `convulsions`, `bleeding`, `abdominal_pain`.

`vital_signs` — optional object. Standard fields: `temperature_c`, `respiratory_rate`, `pulse`, `blood_pressure_systolic`, `blood_pressure_diastolic`, `oxygen_saturation`, `weight_kg`, `muac_cm` (mid-upper arm circumference for malnutrition screening). All numeric, SI units. Include only fields with actual measured values.

`suspected_conditions` — array. Each entry: `code` (string), optional `icd11` (ICD-11 string), `confidence` (one of `possible`, `probable`, `confirmed`).

`triage_outcome` — one of: `self_care`, `monitor`, `refer_clinic`, `refer_emergency`, `refer_lab`, `isolated`, `no_action`.

`climate_context` — see below.

`actions_taken` — array. Common values: `ors_provided`, `referral_issued`, `health_education_given`, `medication_dispensed`, `sample_collected`, `isolation_advised`, `contact_tracing_initiated`.

`notes` — free text. Subject to the same privacy classification as the rest of the payload.

### Climate context block

```json
"climate_context": {
  "ambient_temperature_c": 38,
  "rainfall_24h_mm": 0,
  "relative_humidity_pct": 22,
  "heat_index_c": 41,
  "season": "harmattan",
  "flood_alert_active": false,
  "source": "open-meteo",
  "fetched_at": 1716381545,
  "backfilled": false
}
```

`ambient_temperature_c` — ambient air temperature in Celsius.
`rainfall_24h_mm` — accumulated rainfall over preceding 24 hours in millimetres.
`relative_humidity_pct` — relative humidity 0-100.
`heat_index_c` — perceived temperature accounting for humidity.
`season` — locally appropriate seasonal label. Common values for West Africa: `harmattan`, `dry`, `wet`, `early_rains`, `late_rains`.
`flood_alert_active` — boolean. Whether a flood alert is current at the observation location.
`source` — data provider identifier. Required. Examples: `open-meteo`, `nasa_power`, `national_met_service`.
`fetched_at` — Unix epoch seconds when the climate data was retrieved.
`backfilled` — boolean. `false` if fetched at creation time; `true` if populated retroactively after the observation was made offline.

**Online behavior:** When the device has connectivity at observation creation time, the implementation queries a climate API (Open-Meteo is recommended: free, no registration, global coverage) and attaches the result. `backfilled` is set to false. The API call adds approximately 200ms in connected mode.

**Offline behavior:** When the device is offline, the `climate_context` field is omitted entirely. The observation is saved and synced normally. Record creation is never blocked by a missing climate API response.

**Retroactive backfill:** Because every record stores `observed_at` as an exact Unix timestamp and a precise location, climate context can be backfilled accurately after connectivity returns. Open-Meteo's historical API accepts any past timestamp and location and returns the conditions at that specific moment. Historical weather data is deterministic: the same query always returns the same result, making retroactive enrichment as accurate as live enrichment.

Implementations SHOULD include a background sync job that:
1. On reconnect, queries for all local observations missing `climate_context`.
2. Calls the historical API for each, using `observed_at` and the observation's location.
3. Adds the `climate_context` block with `backfilled: true`.
4. Increments the envelope version and updates `content_hash` and `modified_at`.
5. Pushes the enriched record through normal sync.

The `backfilled` flag is important for consumers. Research systems may want to filter or weight records differently based on whether climate context was captured live or retroactively.

**Why this matters.** The climate-attributable disease burden in Africa is systematically underquantified because community health observations and environmental conditions at the time of observation are rarely co-captured. DatAfri Health makes this linkage structural at no extra effort for the health worker, whether or not they were connected at the time.

### IDSR mapping

| DatAfri Health field | IDSR equivalent |
|---|---|
| `observed_at` | Date of onset |
| `subject.age_band` | Age (banded) |
| `subject.sex` | Sex |
| `location.country` | Country |
| `location.admin_1` | Province/Region |
| `location.admin_2` | District |
| `location.admin_3` | Sub-district/Community |
| `suspected_conditions[0].code` | Suspected disease/condition |
| `suspected_conditions[0].confidence` | Classification (suspected/probable/confirmed) |
| `vital_signs.temperature_c` | Fever indicator (>38°C) |
| `triage_outcome` | Action taken |
| `observer_role` | Reporting source type |

### FHIR R4 mapping summary

| DatAfri structure | FHIR R4 resource |
|---|---|
| Subject block | `Patient` (synthesized) |
| `suspected_conditions` entries | `Condition` resources |
| `vital_signs` fields | `Observation` resources |
| `triage_outcome` | `Encounter.hospitalization.dischargeDisposition` |
| `actions_taken` | `Procedure` resources |
| `location` | `Location` resource |

Full field-level mapping tables: forthcoming in `DOMAIN-HEALTH-FHIR-MAPPING.md`.

---

## Record type 2: Screening Record

### Domain identifier

Domain `health`, `payload.type: "screening"`, `domain_version: "0.1"`.

### Payload structure

```json
{
  "payload": {
    "type": "screening",
    "domain_version": "0.1",
    "screened_at": 1716382200,
    "screener_role": "border_health_officer",
    "screening_site": {
      "site_id": "poe-seme-01",
      "site_name": "Seme Border Post",
      "site_type": "land_border",
      "country": "NG",
      "admin_1": "Lagos"
    },
    "subject": {
      "demographic_id": "borderhealth-subj-r7t2p9q4",
      "age_band": "25-49",
      "sex": "M",
      "preferred_language": "yo"
    },
    "origin_location": {
      "country": "BJ",
      "admin_1": "Ouémé"
    },
    "transit_locations": ["BJ"],
    "screening_protocol": "nigeria_poe_health_v2",
    "indicators_checked": [
      {
        "indicator": "fever",
        "method": "infrared_thermometer",
        "result": "positive",
        "value": 38.5
      },
      {
        "indicator": "respiratory_symptoms",
        "method": "observation",
        "result": "negative"
      },
      {
        "indicator": "yellow_fever_vaccination",
        "method": "document_check",
        "result": "documented"
      }
    ],
    "screening_outcome": "secondary_screening",
    "follow_up_referral_id": null,
    "notes": ""
  }
}
```

### Field definitions

`type` — `"screening"`.

`screened_at` — Unix epoch seconds.

`screener_role` — one of: `border_health_officer`, `ngo_screener`, `airport_health_unit`, `seaport_health_officer`, `school_health_officer`, `community_volunteer`.

`screening_site` — structured site identifier. `site_type` values: `land_border`, `airport`, `seaport`, `school`, `gathering`, `community_outreach`.

`subject` — common subject representation. Demographic ID security rules apply.

`origin_location` — where the subject is arriving from. Used for travel-history risk assessment.

`transit_locations` — ISO 3166-1 alpha-2 array of transit countries. Important for epidemiological risk mapping across borders.

`screening_protocol` — identifies the protocol applied. Allows multiple coexisting protocols to be distinguished in aggregated data.

`indicators_checked` — array of indicator objects. Each: `indicator` (symptom or condition), `method` (assessment method), `result` (one of `positive`, `negative`, `inconclusive`, `documented`, `not_documented`, `not_checked`), optional `value` for quantitative results.

`screening_outcome` — one of: `cleared`, `secondary_screening`, `quarantine`, `referred_facility`, `denied_entry`, `voluntary_isolation`.

`follow_up_referral_id` — DatAfri ID of linked Referral. Null until one is created.

---

## Record type 3: Outbreak Signal

### Domain identifier

Domain `health`, `payload.type: "outbreak_signal"`, `domain_version: "0.1"`.

### Payload structure

```json
{
  "payload": {
    "type": "outbreak_signal",
    "domain_version": "0.1",
    "signal_type": "case_count_threshold",
    "detected_at": 1716384000,
    "period_start": 1715900000,
    "period_end": 1716384000,
    "location": {
      "country": "NG",
      "admin_1": "Kano",
      "admin_2": "Kano Municipal",
      "generalized": false
    },
    "condition": {
      "code": "cholera",
      "icd11": "1A00"
    },
    "metrics": {
      "case_count": 47,
      "baseline_weekly_avg": 8,
      "standard_deviations_above_baseline": 3.1,
      "threshold_type": "weekly_avg_3sd",
      "threshold_exceeded": true
    },
    "climate_correlation": {
      "ambient_temperature_c_avg": 31,
      "rainfall_7d_mm": 142,
      "season": "early_rains",
      "correlation_note": "Case spike follows first significant rainfall of the season.",
      "backfilled_record_pct": 0
    },
    "contributing_record_count": 47,
    "contributing_sources": ["asibi", "borderhealth"],
    "alert_level": "amber",
    "actions_recommended": [
      "notify_lga_health_officer",
      "water_quality_check_immediate"
    ],
    "confidence": "high",
    "generated_by": "epiradar"
  }
}
```

### Field definitions

`type` — `"outbreak_signal"`.

`signal_type` — one of: `case_count_threshold`, `cluster_detected`, `unusual_pattern`, `lab_confirmation`, `external_alert`, `environmental_trigger`, `media_report`.

`detected_at` — Unix epoch seconds when signal was generated.

`period_start` and `period_end` — time window the signal applies to.

`location` — common location representation. May omit lower admin levels when the signal applies to a broader area.

`condition` — may be omitted for non-specific signals.

`metrics` — quantitative basis. Standard fields: `case_count`, `baseline_weekly_avg`, `standard_deviations_above_baseline`, `threshold_type`, `threshold_exceeded`. Implementations may include additional fields.

`climate_correlation` — optional aggregate climate context for the outbreak period. `backfilled_record_pct` states what percentage of the contributing observations had backfilled (rather than live) climate context, providing a quality indicator for downstream climate-health analyses.

`contributing_record_count` — number of underlying records feeding this signal.

`contributing_sources` — array of source identifiers that contributed records.

`alert_level` — one of: `green` (informational), `amber` (investigate), `red` (active outbreak, respond), `purple` (high mortality or pandemic potential, escalate immediately).

`confidence` — one of: `low`, `medium`, `high`, `confirmed`.

`generated_by` — application or system identifier.

Outbreak Signal records are almost always produced with `subject_present: false`.

---

## Record type 4: Referral

### Domain identifier

Domain `health`, `payload.type: "referral"`, `domain_version: "0.1"`.

### Payload structure

```json
{
  "payload": {
    "type": "referral",
    "domain_version": "0.1",
    "referred_at": 1716382000,
    "referring_role": "chw",
    "referring_site": {
      "site_id": "asibi-kano-7f3a9b2c",
      "site_type": "community",
      "country": "NG",
      "admin_1": "Kano",
      "admin_2": "Kano Municipal",
      "admin_3": "Fagge"
    },
    "receiving_facility": {
      "facility_id": "kano-phc-fagge-01",
      "facility_name": "Fagge Ward Primary Health Centre",
      "facility_type": "primary_health_center",
      "country": "NG",
      "admin_1": "Kano",
      "admin_2": "Kano Municipal"
    },
    "subject": {
      "demographic_id": "asibi-subj-xkp8m4n1",
      "age_band": "5-14",
      "sex": "F",
      "preferred_language": "ha"
    },
    "linked_observation_id": "datafri-health-asibi-kano-7f3a9b2c-1716381600-a1b2c3d4",
    "reason": "suspected_malaria_with_fever",
    "urgency": "urgent",
    "summary": "12-year-old female. Fever 39.2C, headache, chills. Suspected malaria. ORS administered. Transport arranged.",
    "actions_requested": ["rdt_malaria", "blood_smear", "treat_if_confirmed"],
    "transport_arranged": true,
    "receipt_acknowledged_at": null,
    "receipt_acknowledged_by": null
  }
}
```

### Field definitions

`type` — `"referral"`.

`referred_at` — Unix epoch seconds.

`referring_role` — role of the issuing person.

`referring_site` — origin site identifier.

`receiving_facility` — destination facility with enough detail to match at the receiving end.

`subject` — common subject representation. Demographic ID should match any linked observation for longitudinal linkage within the same source system.

`linked_observation_id` — DatAfri ID of the originating observation. Strongly recommended when one exists.

`reason` — structured reason code. Implementers should document their code vocabulary.

`urgency` — one of: `routine`, `urgent`, `emergency`.

`summary` — free text for the receiving clinician. Concise and clinically actionable.

`actions_requested` — array of action code strings.

`transport_arranged` — boolean.

`receipt_acknowledged_at` — null until the receiving facility confirms. Updated by the receiving system through a standard sync envelope version increment.

`receipt_acknowledged_by` — system or user ID of the acknowledging party.

### Referral sync note

When the receiving facility acknowledges, it modifies this record's `receipt_acknowledged_at` and `receipt_acknowledged_by` and increments its vector clock entry. The deletion-wins rule applies: if consent is revoked on the patient's record while a referral is in flight, the referral record is also deleted.

---

## Privacy defaults by record type

| Record type | Default classification | Default subject_present | Minimum scope |
|---|---|---|---|
| Observation (personal) | `sensitive_personal` | true | `direct_care` |
| Observation (aggregate) | `internal` | false | `aggregation` |
| Screening | `sensitive_personal` | true | `direct_care`, `public_health_reporting` |
| Outbreak Signal | `internal` | false | `aggregation`, `alerts` |
| Referral | `medical` | true | `direct_care` |

Records concerning subjects under 18 use `minor` classification regardless of defaults.

`cross_border_transfer` is never a default. MUST be explicitly granted.

`commercial_use` is never a default. MUST be explicitly granted by the subject.

`research` requires explicit consent or a documented ethical review board waiver.

---

## Climate-health linkage strategy

The protocol creates an end-to-end chain of climate context across the surveillance pipeline:

**Point of care (Observation):** Individual cases linked to ambient conditions at time of observation, either live (when connected) or retroactively via historical API backfill. The `backfilled` flag distinguishes the two.

**Aggregated intelligence (Outbreak Signal):** The `climate_correlation` block documents environmental conditions during the outbreak period. `backfilled_record_pct` indicates what proportion of underlying observations had retroactively filled climate data, providing a data quality signal for downstream analysis.

**Reporting layer (EpiSitRep AI):** Situation reports generated from Outbreak Signals carry the climate correlation narrative automatically.

This chain requires no extra effort from health workers or screeners at any point. The enrichment is structural.

---

## Validation

A DatAfri Health record is valid if and only if:

- It is a valid DatAfri Base record.
- `envelope.id` uses domain `health`.
- `payload.type` is one of: `observation`, `screening`, `outbreak_signal`, `referral`.
- `payload.domain_version` is present and declares a valid DatAfri Health version.
- All required fields for the declared type are present.
- All enumerated values use defined or documented extension values.
- When `subject` is present, privacy `subject_present` is `true`.
- When `subject` is absent, privacy `subject_present` is `false`.
- When `classification` is `minor`, `subject.age_band` is one of `under_1`, `1-4`, `5-14`, or `subject` is absent (aggregate records about populations including minors).
- When `granted_by` is `legal_basis`, `legal_basis_reference` is present and non-null.
- When `climate_context` is present, `source` and `fetched_at` are present.
- Demographic IDs do not begin with a real identifier pattern (name, phone format, NIN format). Implementations SHOULD enforce this at record creation time.

---

## Conformance declaration

Systems conformant with DatAfri Health MUST maintain a `DATAFRI-CONFORMANCE.md` file stating:

- Which record types are implemented (producer, consumer, or both).
- Which optional fields are populated.
- Whether climate context is populated live, retroactively, or both.
- What coding vocabularies are used for complaints, conditions, and actions.
- Which standard mappings are supported (FHIR, IDSR).
- Base protocol conformance level (Level 1 or Level 2).
- Conflict auto-resolution policy if Level 2.
- Deletion certificate store mechanism.

---

## Companion documents (forthcoming)

- `DOMAIN-HEALTH-CODES.md` — complaint, action, and condition code vocabularies with ICD-11 cross-references.
- `DOMAIN-HEALTH-FHIR-MAPPING.md` — detailed field-by-field FHIR R4 mapping tables.
- `DOMAIN-HEALTH-IDSR-MAPPING.md` — detailed IDSR Third Edition mapping tables.

---

## References

- DatAfri Base Protocol v0.1.
- WHO AFRO. *IDSR Technical Guidelines, Third Edition*. WHO/AF/WHE/CPI/05. Brazzaville: WHO AFRO, 2019.
- HL7 International. *FHIR Release 4 (v4.0.1)*. October 2019. https://hl7.org/fhir/R4/
- WHO. *ICD-11*. 2022.
- African Union. *Malabo Convention*. Adopted 27 June 2014, entered into force 8 June 2023.
- ISO 639. *Codes for the representation of names of languages*.
- Open-Meteo. *Free Weather API*. https://open-meteo.com

---

## Changelog

**v0.1** — Initial public draft. Full adversarial audit pass incorporated before public release.

Key additions from audit:
- `domain_version` added to all payloads.
- `backfilled` flag added to climate context block.
- `backfilled_record_pct` added to Outbreak Signal climate correlation.
- Cross-system demographic ID linkage risk documented and `cross_source_pseudonym_replaced` minimization required for multi-source aggregation.
- Demographic ID security requirements explicitly inherited from base layer.
- Climate context source attestation limitations documented.
- Referral deletion propagation semantics noted.
- Validation rule requiring `legal_basis_reference` when applicable.
- Validation rule requiring `source` and `fetched_at` when climate context present.
