# UC2 data-feasibility memo: Ice-cream sales, weather and holidays

Client: Valdena Gelato Shop (fictional, northern Italy). As-of date: 2026-10-15. Discovery output generated 2026-12-02.

## 1. Executive summary

**The use case is feasible with conditions, but not yet ready to profile: one must need (N2) is only partly met and the other two (N1, N3) depend on an access request and a paid licence.** Each of the five sources is rated feasible with conditions. None is rated plain feasible and none is rated not feasible.

- **N2 (product-code mapping) is the weakest must need.** No old-to-new mapping table exists (wiki `product_codes_2024`). `internal.sales.products` holds current codes only, so it is not a mapping. Retail Operations must build and sign off a name-based mapping. If they cannot, the analysis falls back to shop-total or category level across the 2024-04-01 code change.
- **N1 (daily sales) has a 35-day hole inside the history window.** Wiki `till_migration_2024` says there are no rows for 2024-02-05 to 2024-03-10. Those days are missing, not zero. The catalog shows continuous coverage from 2022-01-01, and the wiki, which is more specific, takes precedence. The table is classed confidential and needs an access request to Retail Operations. Units, VAT and zero-day handling are undefined.
- **N3 (daily maximum temperature) has a licence blocker that a purchase resolves.** The Open-Meteo free tier is non-commercial only (https://open-meteo.com/en/terms). The client register says 'production' use is approved, and the provider's terms contradict it. A paid plan and Legal confirmation are needed. The shop's city is unknown, and Milan was used as an assumption.
- **The should needs are usable with fixes.** N4 (holidays) is covered by the Nager.Date API for national holidays. Its licence for the hosted data is unconfirmed, and the full holiday lists have not been checked. N5 (opening days and events) is partly met. `internal.store.calendar` shows about 1,500 rows against about 1,744 expected days, and its fields are undocumented.
- **Note on the discovery rationale.** It refers to "the four must needs (N1, N2, N3)". The use-case spec has three must needs, so this memo treats the "four" as a wording error.

## 2. Need coverage

| need id | need | priority | status | best source(s) | gap |
|---|---|---|---|---|---|
| N1 | Daily ice-cream sales by product | must | met with conditions | internal.sales.daily_by_product | Access must be requested from Retail Operations. 2024-02-05 to 2024-03-10 is missing (not zero). units_sold, VAT and zero-day handling are undefined. |
| N2 | Mapping of product codes before and after the 2024 code change | must | partially met | internal.sales.products, internal.sales.daily_by_product | No old-to-new mapping exists. sales.products has current codes only and name matching is ambiguous. Retail Operations must author and sign off a mapping, or the analysis falls back to shop-total or category level across 2024-04-01. |
| N3 | Daily maximum temperature | must | met with conditions | api.open_meteo_archive | Production use needs a paid plan and Legal confirmation. Shop location is unknown (Milan assumed). Completeness over the full windows is unverified. |
| N4 | Public holidays in Italy | should | met with conditions | api.nager_public_holidays | National holidays only. The full list needs checking against an official calendar. Legal must confirm the licence for the hosted data. |
| N5 | Shop opening days and local events | should | partially met | internal.store.calendar | Undocumented fields. About 1,500 rows against about 1,744 expected days. Values for the 2024 till gap are unknown. Completeness and definitions are unverified. |

## 3. Source assessments

All five sources are rated feasible with conditions. They are ordered by the priority of the needs they serve.

### internal.sales.daily_by_product
Internal till-system table with units sold and revenue in euros per product per day, about 310k rows. The catalog gives coverage from 2022-01-01 with no end date, daily refresh and last refresh 2026-10-14. It has no location column. Owner: Retail Operations. Serves N1, and is the sales side of N2.

**Verdict: feasible with conditions.** It is the only internal daily sales table and the only candidate for N1. It does not satisfy N2 by itself.

Key flags:
- ACC-RESTRICTED (major): `auth_required=true`, classification confidential, request process 'Request to Retail Operations' (catalog entry `sales.daily_by_product`).
- GOV-CATALOG-WIKI-CONFLICT (major): the catalog shows continuous coverage. Wiki `till_migration_2024` (last edited 2024-03-12) says there are no rows for 2024-02-05 to 2024-03-10 and to treat them as missing, not zero.
- DQ-SEMANTIC-ENCODING (major): wiki `product_codes_2024` (edited 2024-04-02) says codes ending in "L" were replaced from 2024-04-01. The meaning of the suffix is not in the catalog. Rows from 2024-03-11 to 2024-03-31 may still carry old codes. This is inferred, not confirmed.
- INT-JOIN-KEY-MISMATCH (major): `product_code` was re-keyed on 2024-04-01 and no mapping table exists. Product-level history is split at the change.

Conditions:
- Request access from Retail Operations and get approval for this analysis.
- Treat 2024-02-05 to 2024-03-10 as missing. Exclude those days from fitting and do not impute zero.
- Until the N2 mapping exists, use shop-total or category-level daily sales across the break. Flag or split product series at 2024-04-01.
- Retail Operations to confirm the definition of units_sold (scoops, tubs or kg), whether revenue_eur includes VAT, whether returns, voids and discounts are included, and whether zero-sale or closed days are stored as zero rows or are absent.
- After access is granted, check row-level completeness of the recent window (2025-06-01 to 2026-03-31) and look for other gaps. Late loads and restatements are unverified.

### api.open_meteo_archive
Open-Meteo's historical weather API returns gridded reanalysis weather for any latitude and longitude. The daily variable `temperature_2m_max` (°C) answers N3. It answered for 2023-06-01 to 03 and 2026-03-29 to 31 with Milan coordinates and timezone Europe/Rome. Licence: CC BY 4.0 for API data, with free access restricted to non-commercial use. Owner: Open-Meteo. No start or end date and no refresh cadence are documented.

**Verdict: feasible with conditions.** It is the only candidate for N3. The licence is a blocker as written, and a paid plan resolves it.

Key flags:
- LIC-NONCOMMERCIAL (blocker): the terms say 'You may only use the free API services for non-commercial purposes'. Commercial products are listed as commercial use, and commercial use is not allowed on the Free plan and is allowed on paid plans (https://open-meteo.com/en/terms).
- LIC-MIXED (major): the licence page lists upstream sources with different licences (CC-BY, CC-BY-SA, C3S and others) under the CC BY 4.0 API data licence.
- GOV-CATALOG-WIKI-CONFLICT (major): the client register says `not_required_open_data` and approved purposes 'prototyping, production'. The provider's terms, read 2026-12-02, restrict the free tier. The register entry is undated. The more specific provider terms take precedence.
- COV-GEO-MISMATCH (major): no source names the shop's city. The probes used Milan (45.46, 9.19). The API returned a grid-cell centre at 45.448154, 9.169279 and 138 m. Reanalysis can differ from real conditions in lake or mountain areas.
- FRS-METADATA-DATE-MISLEADING (minor): the Last-Modified headers (2026-12-02) describe the licence and terms pages, not the data period. The only evidence of data lag is that 2026-03-31 was available on 2026-12-02.

Conditions:
- Legal to confirm that production use needs a paid plan (Standard or above), and the shop to buy it. The free tier is fine only for prototyping.
- The shop to give its real location so coordinates can be justified. Use timezone Europe/Rome.
- Clear the register's default hourly parameter and request `daily=temperature_2m_max` only. The default query otherwise merges in hourly UTC variables.
- Include the attribution ('Weather data by Open-Meteo.com' with a link), the licence link and a statement of changes.
- Verify completeness across 2023-06-01 to 2026-03-31. Only 3 days at each end were probed.
- Optionally compare with a nearby weather station, because this is a grid product and the provider gives no accuracy warranty.

### internal.sales.products
Static product master, about 64 rows with product_code, product_name and category. It holds current codes only. Refresh is 'on change' and last_refreshed is 2025-03-31. Owner: Retail Operations. It was proposed for N2.

**Verdict: feasible with conditions, as a supporting input only.** It is not the N2 mapping. It has no old-code column, no link and no effective date (catalog entry and wiki `product_codes_2024`). It is the target-side list for a name-based match.

Key flags:
- ACC-RESTRICTED (major): `auth_required=true`, process 'Open to analytics roles'. In practice a low-effort role check.
- INT-JOIN-KEY-MISMATCH (major): old L-suffix codes in history sales rows have no counterpart here.
- FRS-METADATA-DATE-MISLEADING (minor): last_refreshed 2025-03-31 is before the end of the history window and the whole recent window, and the catalog export of 2026-10-14 still shows it. It is unclear whether later additions or drops are missing, or whether 'on change' simply means nothing changed.

Conditions:
- Use only as the target-side list for a name-based match.
- Retail Operations to build and sign off an explicit old-to-new mapping, resolve non-unique names, and store it as a reviewed table.
- Check that product_name is unique and that discontinued codes sold in the history window are included.

### api.nager_public_holidays
Public REST API returning national public holidays for one country and one year, one JSON record per holiday. Probed for IT for 2023 to 2026: all returned HTTP 200, with 13 records (2023 to 2025) or 14 (2026). Licence: MIT (repository). Owner: nager.at. Serves N4.

**Verdict: feasible with conditions.** It covers both windows, at daily grain, with no credentials. Easter dates checked out.

Key flag:
- LIC-ATTRIBUTION (minor): the MIT licence (https://github.com/nager/Nager.Date/blob/main/LICENSE) requires the copyright notice 'Copyright (c) 2016 nager.at' and the permission notice in copies or substantial portions.

Conditions:
- Legal to confirm that the MIT licence, which covers the repository software, also covers the hosted API's data for commercial use. The hosted terms page at nagerholidays.com was refused (DOMAIN_NOT_ALLOWLISTED), so commercial use stays unknown. This memo does not look for another route.
- Fetch all four years (country=IT) and check the full lists against an official Italian calendar. Only the first three records per year were visible. 2026 has 14 records against 13 in other years, for a reason not established.
- Do not use the `fixed` flag. It is false even for New Year's Day.
- Pin or monitor the `/api/v3/` endpoint, because the README now shows `/api/v4/`. Alternatively store the extracted holidays as a static table.
- Coverage is national only (global=true, counties=null). Local patron-saint days, ponti and school holidays are not in the visible output.

### internal.store.calendar
Internal daily table with one row per calendar_date, an `is_open` flag and an optional free-text `event_name`. The catalog states coverage from 2022-01-01 with no end date, weekly refresh (last refreshed 2026-10-10) and about 1,500 rows. Owner: Store Operations. Serves N5. The whole record is catalog-based and no wiki page documents the table.

**Verdict: feasible with conditions.** It is the only internal source for opening days and local events. N5 is a should need, so the gaps do not block the use case.

Key flags:
- ACC-RESTRICTED (major): `auth_required=true`, process 'Open to analytics roles'. Low effort.
- DQ-UNDOCUMENTED-SCHEMA (major): `wiki_backlinks` is empty. `is_open` ('Whether the shop was open') and `event_name` ('Local event that day, if any') have no stated definition, fill-in process or vocabulary. It is not known whether `is_open` is populated for the 2024-02-05 to 2024-03-10 till gap.

Conditions:
- Store Operations to define `is_open` (planned or actual opening, closures, weather or holiday closures) and how `event_name` is filled in.
- Verify row completeness over both windows. About 1,500 rows against about 1,744 days implies up to about 240 days may be missing. Confirm the latest calendar_date.
- Confirm what `is_open` holds for 2024-02-05 to 2024-03-10. A shop that was open but had no recorded sales must not be read as closed.
- Normalise `event_name` and confirm that null means 'no event' and not unknown.

## 4. Red-flag register

| source_id | code | severity | evidence | raised by |
|---|---|---|---|---|
| internal.sales.daily_by_product | ACC-RESTRICTED | major | auth_required=true, classification confidential, request to Retail Operations (catalog entry sales.daily_by_product) | rule |
| internal.sales.daily_by_product | GOV-CATALOG-WIKI-CONFLICT | major | Catalog says continuous coverage. Wiki till_migration_2024 (edited 2024-03-12) says no rows 2024-02-05 to 2024-03-10 (35 days), treat as missing. Wiki wins. | judgement |
| internal.sales.daily_by_product | DQ-SEMANTIC-ENCODING | major | Wiki product_codes_2024 (edited 2024-04-02): codes ending in L replaced from 2024-04-01. Suffix meaning not in catalog. 2024-03-11 to 03-31 rows may carry old codes (inferred). | judgement |
| internal.sales.daily_by_product | INT-JOIN-KEY-MISMATCH | major | product_code re-keyed 2024-04-01. Wiki: no mapping table exists. | judgement |
| api.open_meteo_archive | LIC-NONCOMMERCIAL | blocker | Terms page: free API for non-commercial use only. Commercial use allowed on paid plans only. Resolvable by subscription. | rule |
| api.open_meteo_archive | LIC-MIXED | major | Licence page lists upstream sources (CC-BY, CC-BY-SA, C3S and others) beneath CC BY 4.0. | rule |
| api.open_meteo_archive | GOV-CATALOG-WIKI-CONFLICT | major | Register: not_required_open_data, purposes prototyping and production (undated). Provider terms (read 2026-12-02) restrict free tier. Terms win. | judgement |
| api.open_meteo_archive | COV-GEO-MISMATCH | major | No source names shop city. Milan assumed. Grid cell centre 45.448154, 9.169279 at 138 m. | judgement |
| api.open_meteo_archive | FRS-METADATA-DATE-MISLEADING | minor | Last-Modified 2026-12-02 describes terms and licence pages, not data period. No documented date range or cadence. | judgement |
| internal.sales.products | ACC-RESTRICTED | major | auth_required=true, process 'Open to analytics roles'. | rule |
| internal.sales.products | INT-JOIN-KEY-MISMATCH | major | Current codes only. No old-code or effective-date column. Old L-suffix codes have no counterpart. | judgement |
| internal.sales.products | FRS-METADATA-DATE-MISLEADING | minor | last_refreshed 2025-03-31, before the end of the history window and the whole recent window. | judgement |
| api.nager_public_holidays | LIC-ATTRIBUTION | minor | MIT licence requires copyright and permission notice (github.com/nager/Nager.Date LICENSE). | judgement |
| internal.store.calendar | ACC-RESTRICTED | major | auth_required=true, process 'Open to analytics roles'. | rule |
| internal.store.calendar | DQ-UNDOCUMENTED-SCHEMA | major | wiki_backlinks empty. is_open and event_name undefined. Unknown whether is_open is filled for the 2024 till gap. | judgement |

## 5. Conditions and owners

| condition | source(s) | who can resolve it | blocking which need |
|---|---|---|---|
| Access request and approval for confidential sales table | internal.sales.daily_by_product | Retail Operations | N1 (and N2 sales side) |
| Treat 2024-02-05 to 2024-03-10 as missing, not zero | internal.sales.daily_by_product | Analytics team | N1 (modelling rule, not blocking) |
| Build and sign off old-to-new product-code mapping, or agree fallback to shop-total or category level | internal.sales.products, internal.sales.daily_by_product | Retail Operations (build and sign-off), Analytics team (name matching) | N2 (must) |
| Define units_sold, VAT treatment, returns, voids, discounts and zero-sale or closed-day storage | internal.sales.daily_by_product | Retail Operations | N1 |
| Check completeness of the recent window and look for other gaps | internal.sales.daily_by_product | Analytics team, after access | N1 |
| Confirm paid Open-Meteo plan is needed for production, and buy it | api.open_meteo_archive | Legal, Valdena Gelato Shop | N3 (must) |
| Provide the real shop location | api.open_meteo_archive | Valdena Gelato Shop | N3 |
| Set query to daily=temperature_2m_max only. Add attribution and licence statement. Check completeness for 2023-06-01 to 2026-03-31. | api.open_meteo_archive | Analytics team | N3 |
| Confirm the licence covers hosted holiday data for commercial use | api.nager_public_holidays | Legal | N4 |
| Fetch all four years and check against an official calendar. Decide v3 or v4, or store a static table. | api.nager_public_holidays | Analytics team | N4 |
| Define is_open and event_name. Confirm what is_open holds for the 2024 till gap. | internal.store.calendar | Store Operations | N5 |
| Verify row completeness (about 1,500 rows against about 1,744 days). Normalise event_name. | internal.store.calendar | Store Operations, Analytics team | N5 |
| Check product_name is unique and discontinued codes are present | internal.sales.products | Retail Operations, Analytics team | N2 |

## 6. Recommended next steps

1. **Raise the access request** to Retail Operations for `internal.sales.daily_by_product`. State the purpose (weather and holiday effect on sales). Request role access to `internal.sales.products` and `internal.store.calendar` at the same time (analytics roles).
2. **Ask Retail Operations to author the old-to-new code mapping** (N2) and sign it off, or to confirm that it cannot be done. Take the fallback decision (shop-total or category level across 2024-04-01) as soon as they answer.
3. **Send Legal two questions.** Does production use of Open-Meteo need a paid plan? Does the MIT licence cover the Nager.Date hosted data for commercial use? Record that the Nager terms page was refused by the allowlist and that its commercial use is unknown.
4. **Ask the shop for its real location** and record the choice and its justification as an assumption in `decisions.md`. Milan is the placeholder used in probing.
5. **Ask Retail Operations and Store Operations for the field definitions** listed in section 5.
6. **Decide on the Open-Meteo plan** before any production use. The free tier is acceptable for prototyping only.
7. **Profile first, once access is granted and the gate is passed:**
   1. `internal.sales.daily_by_product`: row counts per day across both windows. Confirm the 35-day gap, check for other gaps, and look at which codes appear from 2024-03-11 to 2024-03-31.
   2. `internal.store.calendar`: row counts against calendar days, the latest calendar_date, and `is_open` over 2024-02-05 to 2024-03-10.
   3. `api.open_meteo_archive`: full daily completeness for 2023-06-01 to 2026-03-31 at the chosen location.
   4. `api.nager_public_holidays`: full IT lists for 2023 to 2026, checked against an official calendar. Explain the 14th record in 2026.
   5. `internal.sales.products`: name uniqueness and coverage of discontinued codes.

## 7. Open questions for the human reviewer

1. What is the shop's real city or coordinates? If it is not Milan, is a lake or mountain location in play that makes the grid-cell reanalysis a poor proxy?
2. Will Valdena buy a paid Open-Meteo plan for production? If not, is the project limited to prototyping?
3. Can Retail Operations build the old-to-new product-code mapping within the project, and who signs it off? If not, do you accept shop-total or category-level analysis across 2024-04-01?
4. Do the 2024-03-11 to 2024-03-31 rows carry old or new codes? And what does the "L" suffix mean?
5. What do units_sold and revenue_eur mean (units, VAT, returns, voids, discounts), and are closed or zero-sale days stored as rows?
6. Is `internal.sales.products` (last refreshed 2025-03-31) still current, or are products missing that were added or dropped after that date?
7. Does Legal accept the MIT licence as covering the Nager.Date hosted data, given the terms page could not be read? Or should the holidays be built from an official calendar?
8. Why does 2026 have 14 Italian holiday records against 13 in other years?
9. Is `internal.store.calendar` really missing about 240 days, and was the shop open during the 2024 till gap?
10. The register entry for Open-Meteo is undated and approves production use against the provider's terms. Should the register be corrected, and who owns it?
11. The discovery rationale says "four must needs" but the spec lists three. Should that statement be corrected in the record?

---

## Human review gate

Draft generated by the discovery agents for UC2 on 2026-12-02T14:54:03Z (model claude-code:claude-sonnet-5-5). It is a draft for review, not a decision.

Before any profiling or pipeline work, the reviewer confirms:

- [ ] Each verdict is supported by the evidence cited
- [ ] Every licence was read at its source, and the attribution text is recorded
- [ ] Access requests for the feasible-with-conditions sources are raised with the named owners
- [ ] Consent and purpose limits are understood, and the target population is filtered accordingly

**Blocker flags on sources not rejected (resolve or justify):**

- api.open_meteo_archive: LIC-NONCOMMERCIAL

**Open questions:**

1. What is the shop's real city or coordinates, and is it in a lake or mountain area where grid-cell reanalysis may be a poor proxy? (Milan is only a placeholder assumption.)
2. Will Valdena buy a paid Open-Meteo plan for production use, or is the project limited to prototyping on the free tier?
3. Can Retail Operations build and sign off the old-to-new product-code mapping (N2) within the project? If not, do you accept shop-total or category-level analysis across 2024-04-01?
4. Do sales rows from 2024-03-11 to 2024-03-31 carry old or new product codes, and what does the 'L' suffix mean?
5. What do units_sold and revenue_eur mean (unit type, VAT, returns, voids, discounts), and are closed or zero-sale days stored as zero rows or absent?
6. Is internal.sales.products (last refreshed 2025-03-31) still current, or are products added or dropped after that date missing?
7. Does Legal accept the MIT licence as covering the Nager.Date hosted data for commercial use, given the hosted terms page was refused (DOMAIN_NOT_ALLOWLISTED), or should holidays be taken from an official Italian calendar?
8. Why does 2026 have 14 Italian holiday records against 13 in other years?
9. Is internal.store.calendar missing about 240 days (about 1,500 rows against about 1,744), and what does is_open hold for the 2024-02-05 to 2024-03-10 till gap?
10. The Open-Meteo register entry is undated and approves production use, which conflicts with the provider's terms. Should the register be corrected, and who owns it?
11. The discovery rationale refers to 'four must needs (N1, N2, N3)' but the spec lists three. Should that statement be corrected?

Reviewer: ____________________   Date: __________   Decision: proceed / proceed with conditions / stop
