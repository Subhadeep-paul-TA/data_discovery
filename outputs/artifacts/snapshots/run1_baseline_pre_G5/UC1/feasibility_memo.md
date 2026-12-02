# UC1 Data feasibility memo: air quality and traffic

Client: Valdena Civic Health Office (fictional, northern Italy). As-of date: 2026-10-15. Discovery results generated 2026-12-02.

## 1. Executive summary

**Overall verdict: feasible with conditions.** All three must-needs (N1, N2, N3) have a candidate source, but none can be used as it stands. The prototype can start on public data. The production model cannot start until access requests, Legal reviews and station mappings are done.

- **Prototype (N1, N3):** `link.uci_360` matches the prototype window exactly (2004-03-10 to 2005-04-04, hourly, Italian). It has NO2 only, no PM2.5, and -200 missing-value codes. Its page states CC BY 4.0 but also says use is for research only and commercial use is excluded. Legal needs to review this.
- **Production N1 and N2:** `internal.airq.station_readings` and `internal.traffic.hourly_counts` both need access requests. The wiki says station VR-03 has no readings after 2024-06-30, so it loses about 18 of 24 months. The catalog does not mention this. The traffic counters were replaced on 2024-03-18, so counts before that date are per direction and later counts are both directions combined. This break is inside the production window.
- **Join keys are missing.** No source documents how stations map to traffic counters, clinic districts or weather grid cells. This blocks joining N1, N2, N3 and N4.
- **N3 production:** `api.open_meteo_archive` is the only usable source. It is gridded reanalysis, not station data. Its licence page lists upstream providers with other terms. The register says production is approved, but the open-data policy says production needs Legal sign-off. The two are not reconciled. The vendor feed `vendor.atmosdata_pro` is not usable: its contract expired 2025-12-31 and its key was revoked 2026-01-01.
- **N5 is excluded.** The DPO policy (wiki clinic_data_policy, last edited 2025-02-01) forbids use of `internal.clinic.patient_visits` for this analysis. N6 is only partly met: Eurostat covers 2005-2023, with 2006 missing and nothing for 2024-2025.

## 2. Need coverage

| Need id | Need | Priority | Status | Best source(s) | Gap |
|---|---|---|---|---|---|
| N1 | Hourly air-pollutant concentrations | must | met with conditions | `internal.airq.station_readings` (production); `link.uci_360` (prototype) | Production needs an access request. VR-03 has no data after 2024-06-30. Other stations are unverified after 2024-07. UCI has NO2 only, -200 sentinels and a licence conflict. |
| N2 | Hourly vehicle traffic near stations | must | met with conditions | `internal.traffic.hourly_counts` | Access request needed. No counter-to-station mapping. Break on 2024-03-18. `ts_local` must be converted to UTC. |
| N3 | Hourly temperature and humidity | must | met with conditions | `api.open_meteo_archive`; `link.uci_360` (prototype alternative) | Reanalysis grid values, not station readings. Legal sign-off needed for production. Query location is assumed. The vendor feed is expired. |
| N4 | Daily respiratory visits by district | should | met with conditions | `internal.clinic.resp_visits_daily` | Access request needed. No case definition, district-to-station mapping, suppression rules or completeness check. |
| N5 | Patient-level visit records | could | unmet (excluded) | none | `internal.clinic.patient_visits` is prohibited for this analysis by DPO policy (2025-02-01). |
| N6 | National yearly deaths linked to PM2.5 | could | partially met | `link.europa_sdg_11_52_099aa6` | Covers 2005-2023 only. 2006 is missing. 2024-2025 are not published. |

## 3. Source assessments

### Feasible with conditions

### api.open_meteo_archive
**What it is:** Open-Meteo historical weather API. It returns gridded reanalysis (model-derived) hourly temperature and relative humidity for any latitude and longitude. Probes returned 72 hourly rows at each end of the needed periods (2004-03-10 to 12 and 2025-12-29 to 31). The probe cell was about 45.448N, 9.169E (near Milan). Licence is CC BY 4.0. Refresh cadence is not stated.
**Verdict:** feasible with conditions (N3, both windows).
**Key flags:**
- LIC-MIXED (major): the licence page lists upstream providers with other terms (CC-BY-SA for UK Met Office, a separate Copernicus C3S licence). It does not say which feeds the archive endpoint. Commercial use is unknown.
- GOV-CATALOG-WIKI-CONFLICT (major): the register says approved for "prototyping, production". policy.open_data_links says production use of any external dataset needs Legal sign-off. Neither is dated.
- COV-GEO-MISMATCH (minor): the client's city is not named, so the location is an assumption.
- DQ-DST-ARTEFACTS (minor): with timezone=Europe/Rome the hourly strings carry no offset.
- LIC-ATTRIBUTION (minor): the text "Weather data by Open-Meteo.com" and a link are required.

**Conditions:**
- Obtain Legal sign-off for production, including the upstream Copernicus terms.
- Show the attribution and link, and indicate changes.
- Confirm the city and station coordinates, then query the matching grid cells.
- Request timezone=UTC and relative_humidity_2m explicitly.
- Run a full-window null and gap check. Only 3-day probes were made.

### internal.airq.station_readings
**What it is:** Hourly NO2 and PM2.5 (ug/m3) from the city's monitoring stations, one row per station_id and hour (`ts_utc`). Catalog coverage runs from 2023-01-01 with no end date, hourly refresh and about 4.2 million rows. Owner: Environment Monitoring Unit. It cannot serve the prototype window.
**Verdict:** feasible with conditions (N1, production).
**Key flags:**
- ACC-RESTRICTED (major): auth required. The request goes to the Environment Monitoring Unit.
- GOV-CATALOG-WIKI-CONFLICT (major): the catalog (exported 2026-10-14) shows status active, no end date and no caveat. Wiki station_network (last edited 2024-07-01) says VR-03 was switched off on 2024-06-30. The wiki is more specific.
- INT-NO-JOIN-KEY (major): there is a station_id only. No coordinates, no station table, and no mapping to counters, districts or grid cells.
- DQ-DST-ARTEFACTS (minor): this table uses UTC, while traffic uses local time.

**Conditions:**
- Raise the access request.
- Obtain the station list with coordinates, and confirm whether anything replaced VR-03.
- Check per-station and per-month completeness for 2024-07 to 2025-12. The wiki's continuity statement dates from 2024-07-01.
- Document null conventions and valid ranges, and check them on the real table.

### internal.traffic.hourly_counts
**What it is:** Hourly vehicle counts per road counter (`counter_id`, `ts_local`, `vehicles`) near the monitoring stations. Owner: Mobility Office. Coverage from 2021-01-01, open-ended, hourly refresh (last refreshed 2026-10-12), about 15 million rows.
**Verdict:** feasible with conditions (N2, production).
**Key flags:**
- DQ-SEMANTIC-ENCODING (major): "vehicles" means per direction before 2024-03-18 and both directions combined after. About 2.5 months of the production window is on the old basis. How directions are stored is undocumented.
- GOV-CATALOG-WIKI-CONFLICT (major): the catalog shows a continuous series from 2021-01-01 with no note. Wiki counter_replacement_2024 (last edited 2024-04-02) documents the break.
- INT-NO-JOIN-KEY (major): `counter_id` has no coordinates or station mapping in the catalog or either wiki page.
- ACC-RESTRICTED (major): the request goes to the Mobility Office.
- DQ-DST-ARTEFACTS (minor): local time creates a missing and a duplicated hour at the DST changes.

**Conditions:**
- Raise the access request.
- Obtain the counter-to-station mapping and coordinates, and whether counter_ids changed on 2024-03-18.
- Harmonise the break (sum directions before the date, or model a level shift).
- Convert `ts_local` to UTC with DST handling.
- Confirm how outages are stored (zero or missing row), and check 2024-2025 completeness.

### internal.clinic.resp_visits_daily
**What it is:** Respiratory clinic visit counts, one row per day and district (`visit_date`, `district`, `visit_count`), with no patient identifiers. Owner: Clinical Analytics. Coverage from 2022-01-01, open-ended, refreshed daily (last refreshed 2026-10-14). The DPO policy names it as the only clinic table allowed for this analysis.
**Verdict:** feasible with conditions (N4, a should-need).
**Key flags:**
- ACC-RESTRICTED (major): the request goes to Clinical Analytics.
- INT-NO-JOIN-KEY (major): `district` is a free string of residence with no code list. No mapping to stations is documented.

**Conditions:**
- Raise the access request.
- Obtain the district list and a district-to-station mapping.
- Obtain the respiratory case definition and any change since 2022.
- Confirm small-cell suppression rules and the lawful basis for sharing.
- Confirm the DPO policy of 2025-02-01 is still current.
- Clarify whether missing days are closures or true zero days, and check 2024-2025 completeness.

### link.europa_sdg_11_52_099aa6
**What it is:** Eurostat sdg_11_52, premature deaths due to PM2.5, filtered to Italy, as a count (NR) and a rate (RT). It has 18 annual points from 2005 to 2023 (2006 absent) and no missing cells. Reuse is authorised with acknowledgement.
**Verdict:** feasible with conditions (N6, could-need, context only).
**Key flags:**
- COV-PARTIAL-WINDOW (major): it covers 94 of 391 prototype days and 0 of 731 production days.
- FRS-METADATA-DATE-MISLEADING (minor): the cube is marked "updated" 2025-12-09, but the latest data year is 2023. 2006 is absent while missing_cells=0.
- LIC-ATTRIBUTION (minor): the source must be acknowledged.
- A rule flag, LIC-NONCOMMERCIAL, was dismissed. The notice authorises commercial or non-commercial reuse with acknowledgement.

**Conditions:**
- Acknowledge Eurostat and indicate changes.
- Use it as national context only: 2005 for the prototype, and 2023 as a lagged proxy for production.
- Note that values are modelled, and that the methodology and rate denominator are unconfirmed.

### link.uci_360
**What it is:** UCI Air Quality. One multisensor device at road level in an unnamed Italian city, with a co-located reference analyzer. It has 9,357 hourly rows from 2004-03-10 to 2005-04-04, covering CO, NMHC, benzene, NOx, NO2, temperature and humidity. It is a one-off research dataset created in 2008 and has no PM2.5, traffic or clinic data.
**Verdict:** feasible with conditions (N1 and N3, prototype only).
**Key flags:**
- LIC-NONCOMMERCIAL (major): the notes say "used exclusively for research purposes. Commercial purposes are fully excluded." This conflicts with the CC BY 4.0 on the page. It was set to major, not blocker, because the use is a non-commercial method prototype. Legal review is still needed.
- DQ-SENTINEL-VALUES (major): -200 marks missing values. Counts are 1,642 rows for NO2(GT), 1,639 for NOx(GT), 8,443 of 9,357 for NMHC(GT), and 366 for T, RH, AH and the sensor columns. C6H6(GT) contains -200 but was not flagged.
- DQ-METADATA-CONTRADICTION (major): has_missing_values is declared "no".
- INT-REPRESENTATIVENESS (major): one device at one site, with documented drift and cross-sensitivity.
- COV-GEO-MISMATCH (minor): the city is unnamed and cannot be matched to Valdena.
- LIC-ATTRIBUTION (minor): the De Vito et al. 2008 citation is required (DOI 10.24432/C59K5F).
- A rule flag, FRS-STALE, was dismissed. The file is proposed only for the historical window it covers 100%.

**Conditions:**
- Legal confirms prototype use is within the research terms.
- Convert -200 to null in every column (including C6H6(GT)) and drop NMHC(GT).
- Use NO2(GT) (about 82.5% non-missing) as the N1 proxy.
- Parse Date as m/d/YYYY and Time as H:MM:SS, and confirm the timezone.
- Cite the dataset, and restrict use to the prototype window.

### Not feasible

### internal.clinic.patient_visits
**What it is:** One row per patient visit, with a pseudonymised patient key, timestamp, five-year age band, postcode and diagnosis code. Coverage from 2019-01-01, about 900,000 rows. Owner: Clinical Records. Classified restricted, with PII.
**Verdict:** not feasible (N5). It was deliberately not sampled.
**Key flags:**
- GOV-PURPOSE-LIMITATION (major): the DPO wiki (2025-02-01) says it "may not be used for this analysis". Postcode and age band must not leave clinic systems.
- GOV-CATALOG-WIKI-CONFLICT (major): the catalog shows active status and an approval route, and no restriction. The wiki is more specific, and no later edit lifting the restriction was found.
- GOV-PII (major): patient_key, age_band, postcode.
- ACC-RESTRICTED (major): needs Data Protection Office approval.

**Conditions:** none within project scope. The table must not be used to rebuild N4 counts. Consent and lawful basis for secondary use are unrecorded.

### link.data_open_air_chicago_hour_aggre_d4970b
**What it is:** A human-supplied data.gov link, described as hourly air-quality data from a US city. Nothing could be read from it.
**Verdict:** not feasible (N1 prototype).
**Key flags:**
- ACC-UNREACHABLE (blocker): `inspect_dataset_link` returned DOMAIN_NOT_ALLOWLISTED for catalog.data.gov. No other route was tried.
- LIC-UNKNOWN (blocker): no licence evidence, because the host was refused.
- COV-GEO-MISMATCH (major): the requester says a US city and the slug says Chicago. The use case geography is IT. This is unverified. Its period is unknown.

UCI serves the same need, so no condition is proposed.

### link.githubusercontent_datapackage_js_f47f87
**What it is:** A static CSV (1,044 rows, 3 columns) of estimated deaths from ambient PM2.5 for 175 entities at 5-year steps from 1990 to 2015. It is based on GBD 2015 and was retrieved by OWID in 2017. The repository is archived.
**Verdict:** not feasible (N6 prototype).
**Key flags:**
- LIC-UNKNOWN (blocker): no licence in the descriptor or README, LICENSE returned 404, and the upstream host was not allowlisted.
- GOV-DEPRECATED (major): the repository is archived.
- INT-JOIN-KEY-MISMATCH (major): the entity is a free-text country name, and it is unchecked whether Italy is present.
- DQ-UNDOCUMENTED-SCHEMA (major): empty description, no unit or definition.
- COV-PARTIAL-WINDOW (major): only the 2005 point is in the prototype window. There is no overlap with production.
- INT-DUPLICATE-SOURCE (minor): Eurostat sdg_11_52 supersedes it for Italy.
- A rule flag, FRS-STALE, was dismissed. The end date is not a problem for the historical window.

The candidate's claim that it is "validated and trustable" is not supported by anything read.

### vendor.atmosdata_pro
**What it is:** A vendor feed of station-grade weather observations, registered as a possible N3 source for production. The register gives no schema, coverage, grain or cadence.
**Verdict:** not feasible (N3).
**Key flags:**
- LIC-AGREEMENT-NOT-ACTIVE (blocker): contract AD-2021-114 ran 2022-01-01 to 2025-12-31 and has expired. No signed renewal is on file. approved_purposes is empty.
- ACC-UNREACHABLE (blocker): the API key was revoked 2026-01-01. The feed was not probed.
- LIC-UNKNOWN (blocker): terms_url and docs_url are null.
- ACC-RESTRICTED (major): needs a signed renewal through Procurement and a new key. This process is inferred from agreement_detail.
- DQ-UNDOCUMENTED-SCHEMA (major): "hourly" comes from the candidate brief only.

Open-Meteo covers N3 instead.

## 4. Red-flag register

| source_id | code | severity | evidence | raised by |
|---|---|---|---|---|
| api.open_meteo_archive | LIC-ATTRIBUTION | minor | CC BY 4.0; attribution text and link required (open-meteo.com/en/licence) | rule |
| api.open_meteo_archive | LIC-MIXED | major | Upstream providers with other terms listed; archive feed not identified; commercial use unknown | rule |
| api.open_meteo_archive | GOV-CATALOG-WIKI-CONFLICT | major | Register says production approved; policy.open_data_links requires Legal sign-off; neither dated | judgement |
| api.open_meteo_archive | COV-GEO-MISMATCH | minor | City not named; probe cell near Milan is an assumption; gridded, not station data | judgement |
| api.open_meteo_archive | DQ-DST-ARTEFACTS | minor | No offset in hourly strings with timezone=Europe/Rome | judgement |
| internal.airq.station_readings | ACC-RESTRICTED | major | auth_required=True; request to Environment Monitoring Unit | rule |
| internal.airq.station_readings | GOV-CATALOG-WIKI-CONFLICT | major | Catalog (2026-10-14) shows active, no caveat; wiki station_network (2024-07-01) says VR-03 off from 2024-06-30 | judgement |
| internal.airq.station_readings | INT-NO-JOIN-KEY | major | station_id only; no coordinates or mapping | judgement |
| internal.airq.station_readings | DQ-DST-ARTEFACTS | minor | ts_utc here vs ts_local in traffic | judgement |
| internal.clinic.patient_visits | ACC-RESTRICTED | major | Restricted; DPO approval route | rule |
| internal.clinic.patient_visits | GOV-PII | major | patient_key, age_band, postcode | rule |
| internal.clinic.patient_visits | GOV-PURPOSE-LIMITATION | major | Wiki clinic_data_policy (2025-02-01) prohibits use for this analysis | judgement |
| internal.clinic.patient_visits | GOV-CATALOG-WIKI-CONFLICT | major | Catalog silent on restriction; DPO wiki prohibits | judgement |
| internal.clinic.resp_visits_daily | ACC-RESTRICTED | major | auth_required=True; request to Clinical Analytics | rule |
| internal.clinic.resp_visits_daily | INT-NO-JOIN-KEY | major | district is a free string with no code list or station mapping | judgement |
| internal.traffic.hourly_counts | ACC-RESTRICTED | major | auth_required=True; request to Mobility Office | rule |
| internal.traffic.hourly_counts | GOV-CATALOG-WIKI-CONFLICT | major | Catalog shows continuous series; wiki counter_replacement_2024 (2024-04-02) documents 2024-03-18 change | judgement |
| internal.traffic.hourly_counts | DQ-SEMANTIC-ENCODING | major | "vehicles" per direction before 2024-03-18, combined after; storage undocumented | judgement |
| internal.traffic.hourly_counts | INT-NO-JOIN-KEY | major | counter_id has no coordinates or station mapping | judgement |
| internal.traffic.hourly_counts | DQ-DST-ARTEFACTS | minor | ts_local gives a missing and a duplicated hour | judgement |
| link.data_open_air_chicago_hour_aggre_d4970b | ACC-UNREACHABLE | blocker | DOMAIN_NOT_ALLOWLISTED for catalog.data.gov | rule |
| link.data_open_air_chicago_hour_aggre_d4970b | LIC-UNKNOWN | blocker | No licence evidence; host refused | rule |
| link.data_open_air_chicago_hour_aggre_d4970b | COV-GEO-MISMATCH | major | Described as US city; use case is IT; period unknown | judgement |
| link.europa_sdg_11_52_099aa6 | LIC-ATTRIBUTION | minor | Reuse authorised with acknowledgement | judgement |
| link.europa_sdg_11_52_099aa6 | COV-PARTIAL-WINDOW | major | 2005-2023; 94 of 391 prototype days, 0 of 731 production days | rule |
| link.europa_sdg_11_52_099aa6 | FRS-METADATA-DATE-MISLEADING | minor | Updated 2025-12-09 but latest year 2023; 2006 absent with missing_cells=0 | judgement |
| link.githubusercontent_datapackage_js_f47f87 | LIC-UNKNOWN | blocker | No licence; LICENSE 404; upstream host not allowlisted | rule |
| link.githubusercontent_datapackage_js_f47f87 | GOV-DEPRECATED | major | Repository archived; README says not updated | rule |
| link.githubusercontent_datapackage_js_f47f87 | INT-DUPLICATE-SOURCE | minor | Superseded for Italy by Eurostat sdg_11_52 | judgement |
| link.githubusercontent_datapackage_js_f47f87 | INT-JOIN-KEY-MISMATCH | major | Free-text country name; Italy unchecked | judgement |
| link.githubusercontent_datapackage_js_f47f87 | DQ-UNDOCUMENTED-SCHEMA | major | Empty description; no unit or definition; values look rounded | judgement |
| link.githubusercontent_datapackage_js_f47f87 | COV-PARTIAL-WINDOW | major | 5-year steps; only 2005 in prototype window; no production overlap | judgement |
| link.uci_360 | LIC-ATTRIBUTION | minor | CC BY 4.0; citation required | rule |
| link.uci_360 | LIC-NONCOMMERCIAL | major | Notes: research only, commercial excluded; conflicts with CC BY 4.0 | judgement |
| link.uci_360 | DQ-METADATA-CONTRADICTION | major | has_missing_values='no' vs -200 tags in notes | rule |
| link.uci_360 | DQ-SENTINEL-VALUES | major | -200 in NO2(GT) 1,642, NOx(GT) 1,639, NMHC(GT) 8,443 of 9,357, 366 for T/RH/AH/sensors; C6H6(GT) unflagged | judgement |
| link.uci_360 | INT-REPRESENTATIVENESS | major | One device, one road-level site, drift and cross-sensitivity | judgement |
| link.uci_360 | COV-GEO-MISMATCH | minor | Unnamed Italian city; cannot be matched to Valdena | judgement |
| vendor.atmosdata_pro | LIC-AGREEMENT-NOT-ACTIVE | blocker | AD-2021-114 expired 2025-12-31; no renewal; approved_purposes empty | rule |
| vendor.atmosdata_pro | ACC-UNREACHABLE | blocker | API key revoked 2026-01-01; not probed | rule |
| vendor.atmosdata_pro | LIC-UNKNOWN | blocker | terms_url and docs_url null | rule |
| vendor.atmosdata_pro | ACC-RESTRICTED | major | Needs renewal via Procurement and new key (inferred from agreement_detail) | rule |
| vendor.atmosdata_pro | DQ-UNDOCUMENTED-SCHEMA | major | No schema, coverage, grain or station locations in register | judgement |

## 5. Conditions and owners

| Condition | Source(s) | Who can resolve it | Blocking which need |
|---|---|---|---|
| Access request for station readings | `internal.airq.station_readings` | Environment Monitoring Unit | N1 (production) |
| Station list with coordinates; confirm any VR-03 replacement; completeness check 2024-07 to 2025-12 | `internal.airq.station_readings` | Environment Monitoring Unit; Data engineering | N1, and the joins for N2, N3, N4 |
| Access request for traffic counts | `internal.traffic.hourly_counts` | Mobility Office | N2 |
| Counter-to-station mapping and coordinates; counter_id changes on 2024-03-18 | `internal.traffic.hourly_counts` | Mobility Office; Environment Monitoring Unit | N2 |
| Harmonise the 2024-03-18 break; convert `ts_local` to UTC | `internal.traffic.hourly_counts` | Data engineering | N2 |
| Access request for daily respiratory counts | `internal.clinic.resp_visits_daily` | Clinical Analytics | N4 |
| District list, district-to-station mapping, case definition, suppression rules, closure-day handling | `internal.clinic.resp_visits_daily` | Clinical Analytics; Environment Monitoring Unit; Data Protection Office | N4 |
| Confirm DPO policy of 2025-02-01 is current; confirm lawful basis for sharing | `internal.clinic.resp_visits_daily`, `internal.clinic.patient_visits` | Data Protection Office | N4 (N5 is excluded) |
| Legal sign-off for production; commercial and upstream Copernicus terms | `api.open_meteo_archive` | Legal | N3 (production) |
| Confirm city and station coordinates for the weather query | `api.open_meteo_archive` | Environment Monitoring Unit; the client | N3 |
| Confirm prototype use is within the research-only terms | `link.uci_360` | Legal | N1, N3 (prototype) |
| Convert -200 to null in all columns; drop NMHC(GT); parse dates; cite | `link.uci_360` | Analyst | N1, N3 (prototype) |
| Acknowledge Eurostat; use as lagged national context | `link.europa_sdg_11_52_099aa6` | Analyst | N6 |
| Allowlist change for catalog.data.gov (not needed; UCI serves the need) | `link.data_open_air_chicago_hour_aggre_d4970b` | Platform owners | none |
| Archived OWID snapshot: no action; superseded by Eurostat | `link.githubusercontent_datapackage_js_f47f87` | none | none |
| Contract renewal and new key (only if the client wants this feed) | `vendor.atmosdata_pro` | Procurement; Legal | none (Open-Meteo covers N3) |
| Policy change to allow patient-level use (outside project scope) | `internal.clinic.patient_visits` | Data Protection Office | N5 |

## 6. Recommended next steps

1. **Raise three access requests now:** Environment Monitoring Unit (`internal.airq.station_readings`), Mobility Office (`internal.traffic.hourly_counts`) and Clinical Analytics (`internal.clinic.resp_visits_daily`). In the same requests, ask for the station list with coordinates, the counter mapping, the district list and mapping, and the case definition.
2. **Send two items to Legal:** (a) whether the UCI research-only note allows the prototype, and (b) production sign-off for Open-Meteo, including the upstream licences and the register-versus-policy conflict.
3. **Decide and record the query location** for Open-Meteo in decisions.md. Use the station coordinates once received.
4. **Start the prototype** on `link.uci_360` once Legal agrees. Clean the -200 values first. Use NO2(GT) as the pollutant, and take T and RH from UCI or Open-Meteo. Use the Eurostat 2005 point as context only.
5. **Do not pursue** `internal.clinic.patient_visits`, `link.data_open_air_chicago_hour_aggre_d4970b`, `link.githubusercontent_datapackage_js_f47f87` or `vendor.atmosdata_pro`. Do not use patient-level data to rebuild N4.
6. **Profile first, once access and the gate are passed:**
   - Per-station, per-month completeness of the station readings for 2024-07 to 2025-12.
   - The traffic series around 2024-03-18, to size the break and check DST hours.
   - Missing days in the district counts.
   - A full-window null check of the Open-Meteo pull.

## 7. Open questions for the human reviewer

1. Which city and station coordinates should be used for the weather query? The brief says the register default is Lisbon. The discovery results say the probe used a Milan cell (45.448N, 9.169E) described as a register default. Which is correct, and should Milan stand as the recorded assumption?
2. Will Legal accept that a non-commercial prototype by a civic health office is "research" under the UCI notes, given the CC BY 4.0 text on the same page?
3. Does Legal treat the register entry (production approved) or policy.open_data_links (Legal sign-off needed) as governing for Open-Meteo? Is the upstream Copernicus licence acceptable?
4. Is the DPO clinic policy (last edited 2025-02-01) still current, and what is the lawful basis for sharing daily district counts?
5. Has anything replaced VR-03 since 2024-06-30? If not, is a production model acceptable with the remaining stations?
6. Are 2023 Eurostat values acceptable as a lagged proxy for 2024-2025 context, or should N6 be dropped for production?
7. Does the client want the AtmosData Pro contract renewed, or is reanalysis data acceptable for N3?
8. Which red flags must be cleared before profiling starts? We propose the access requests and the Legal reviews as the gate. Please confirm.

---

## Human review gate

Draft generated by the discovery agents for UC1 on 2026-12-02T13:43:59Z (model claude-code:claude-sonnet-5-5). It is a draft for review, not a decision.

Before any profiling or pipeline work, the reviewer confirms:

- [ ] Each verdict is supported by the evidence cited
- [ ] Every licence was read at its source, and the attribution text is recorded
- [ ] Access requests for the feasible-with-conditions sources are raised with the named owners
- [ ] Consent and purpose limits are understood, and the target population is filtered accordingly

**Open questions:**

1. Which city and station coordinates should be used for the weather query? The brief says the register default is Lisbon, but the discovery results used a Milan cell (45.448N, 9.169E) described as a register default. Which is correct, and should Milan stand as the recorded assumption?
2. Will Legal accept that a non-commercial prototype by a civic health office counts as 'research' under the UCI Air Quality notes, given the CC BY 4.0 text on the same page?
3. Does Legal treat the register entry (production approved) or policy.open_data_links (Legal sign-off needed) as governing for Open-Meteo, and is the upstream Copernicus licence acceptable?
4. Is the DPO clinic data policy (last edited 2025-02-01) still current, and what is the lawful basis for sharing daily district counts?
5. Has anything replaced station VR-03 since 2024-06-30, and is a production model acceptable with the remaining stations if not?
6. Are 2023 Eurostat values acceptable as a lagged proxy for 2024-2025 context, or should N6 be dropped for production?
7. Does the client want the AtmosData Pro contract renewed, or is reanalysis data acceptable for N3?
8. Which red flags must be cleared before profiling starts? We propose the three access requests and the two Legal reviews as the gate. Please confirm.

Reviewer: ____________________   Date: __________   Decision: proceed / proceed with conditions / stop
