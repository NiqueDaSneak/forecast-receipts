# Pre-Registration Protocol — Seasonal Atlantic Hurricane Forecast Scorecard

| Field | Value |
|---|---|
| Document | `preregistration-v0.2.3.md` |
| Protocol version | **0.2.3** (archiving decision + spot-check clarifications; pre-lock; becomes **1.0.0** at lock) |
| Supersedes | `preregistration-v0.2.2.md` (0.2.2; left unchanged on disk) |
| Status | **Archiving decision + spot-check clarifications (2026-12-06), pre-lock.** Dom decided there will be no Internet Archive / Wayback snapshots. Remaining unknowns are `TODO-VERIFY` items with fallbacks (Appendix C). Not yet locked. |
| Drafted | 2026-12-06 (America/New_York) |
| Lock instant | **2027-04-01T00:00:00Z** = **2027-03-31 20:00 EDT** (UTC−4; US daylight time begins 2027-03-14) |
| CSU 2027 dates | Qualitative 2027 discussion **Thu 2026-12-10**; first full 2027 outlook **Thu 2027-04-08** (stated in CSU's 2026-11 verification report). The lock is **7 days before** CSU's April outlook. |
| Owner | Dom Clemmer |
| File hash | The SHA-256 of this file is in `preregistration-v0.2.3.sha256` (a file cannot contain its own hash). |
| Companion docs | `/workspace/science/cs1-credibility-audit.md` (source audit for every factual claim here) |

**Conventions used in this document**

- `MUST`, `MUST NOT`, `SHOULD`, `MAY` are used as in RFC 2119.
- `[D-n]` marks a rule fixed by decision *n* in the Decisions record (§0). The values are approved and frozen; code them as parameters read from `config/protocol.yaml`.
- `TODO-VERIFY` marks a URL, date, or data-access detail I could not confirm. Do not hard-code these; each has a fallback in Appendix C.
- `(derived)` marks a number I computed myself (not quoted from a source).
- All times are UTC unless labelled. All ACE values are in units of 10⁴ kt².
- Years are Atlantic seasons (calendar year of the season).

---

## 0. DECISIONS RECORD

All eight decisions from the v0.1.0-draft open-decision list were approved by Dom on **2026-12-06**. Decisions 1–7 were approved as recommended. Decision 8 was approved **with a revision**. Body text refers to them as `[D-n]`. There are no open decisions left in this document. Remaining unknowns are `TODO-VERIFY` items (Appendix C), each with a fallback rule.

| # | Decision | Approved value | Approved on | Approved by | Notes |
|---|---|---|---|---|---|
| D-1 | Subtropical storms (`SS`) in ACE and counts | **Count them.** `STATUS_SET = {TS, SS, HU}`. Sensitivity: `{TS, HU}`. | 2026-12-06 | Dom | As recommended. |
| D-2 | Headline target and regional targets | **Full-basin Atlantic ACE is the only headline.** Caribbean box 16.0–24.0°N, 86.0–64.0°W and Hispaniola box 17.0–21.0°N, 75.0–68.0°W are **exploratory only**. | 2026-12-06 | Dom | As recommended. |
| D-3 | MDR box (SST and shear) | **10–20°N, 85–20°W.** | 2026-12-06 | Dom | As recommended. |
| D-4 | Climatology baseline | **Primary: expanding mean 1951..prior year.** Secondary: running prior-10-year mean. | 2026-12-06 | Dom | As recommended. |
| D-5 | Regression baseline predictors | **Jan–Feb mean Niño-3.4 anomaly + Jan–Feb mean MDR SST anomaly** (ERSSTv5, 1991–2020 base). "Atlantic SST" means the MDR box of D-3. | 2026-12-06 | Dom | As recommended, definitions unchanged from v0.1.0. |
| D-6 | Primary metric transform | **sqrt(ACE).** `ln(ACE+1)` is a sensitivity. | 2026-12-06 | Dom | As recommended. |
| D-7 | Tercile cutoffs | **Prior-years-only (1951..Y−1) cutoffs, same for every forecaster.** NOAA is also scored against its own published cutoffs as a labelled extra. | 2026-12-06 | Dom | As recommended. |
| D-8 | Conditions-track dynamical benchmark | **REVISED.** Benchmark = (a) **NMME March-initialised run** + (b) the **latest ECMWF SEAS6 run publicly released before 2027-04-01 00:00 UTC** (likely the 16 March initialisation). SEAS5 is retired after January 2027 and its 1 March run does not reach ASO. SEAS5 hindcasts MAY be used for historical benchmarking with that caveat. April-1 initialisations are shown only as **"information-advantaged reference"**. | 2026-12-06 | Dom | Replaces the v0.1.0 default (SEAS5/C3S/NMME with the latest run before the cutoff). See §9 for the verified release facts, the coverage rule and fallbacks. |

---

## 1. Purpose, scope, framing, versioning

### 1.1 Purpose
1.1.1 Publish a public, machine-readable, reproducible scorecard of **April-issued** (and, separately, late-May/early-June-issued) seasonal Atlantic hurricane forecasts against fixed, pre-registered baselines, with honest uncertainty ranges.
1.1.2 Provide a hashed, timestamped **pre-registration ledger** for 2027 forecasts, including our own.

### 1.2 Framing (MUST appear on the public page)
1.2.1 This is a **transparency product**, not the first verification of seasonal hurricane forecasts. Cross-group skill scoring already exists: TSR reports MSSS skill of TSR, CSU and NOAA public outlooks from 2003; CSU publishes yearly verification reports; Klotzbach et al. 2019 (TCRR) compares agencies (audit §3).
1.2.2 Public copy MUST NOT use "first", "only", or "novel" about verification. Allowed claim: "an open, pre-registered, reproducible cross-group scorecard with fixed rules and uncertainty ranges."
1.2.3 Scope: Atlantic basin seasonal activity. This is **not** a landfall, loss, or parametric-trigger forecast verification (see §10).
1.2.4 Naming: "ACE" in this document always means Accumulated Cyclone Energy. The Ai2 Climate Emulator is always written as "Ai2-ACE2" to avoid the name clash (audit §1 item 6).

### 1.3 Versioning
1.3.1 Semantic versions `MAJOR.MINOR.PATCH`. The locked protocol is `1.0.0`.
1.3.2 The protocol file's SHA-256 (of the exact UTF-8 bytes, LF line endings) is recorded in `ledger/protocol-hashes.jsonl` at each version.
1.3.3 At lock, the following MUST be hashed and timestamped together (§8.4): this protocol, the scoring code commit, `config/protocol.yaml` (all `[D-n]` values as in §0), `data/manifest.yaml` (pinned data hashes), and the group/track definitions.

1.3.4 Version 0.2.3 is the current specification for the data build (0.2.2 plus the archiving decision and spot-check clarifications). Between 0.2.3 and lock, a change is allowed only under §1.4.2 (dated, hashed, in the changelog), and any change to a definition used by the data build (§2, §3, §6, §7) requires a new version number and a re-run of Appendix B tests.

### 1.4 Amendment policy
1.4.1 Every amendment MUST be dated and get a new version number. The new file hash, the hash of the previous version, and a plain-language reason go in `CHANGELOG.md` (public) and in `ledger/protocol-hashes.jsonl`.
1.4.2 **Before lock:** any change is allowed, with a changelog entry.
1.4.3 **After lock:** amendments MAY only **add** things: new secondary or exploratory analyses, new labelled sensitivity tables, new entrants, bug fixes that are reported with before-and-after results. They MUST NOT change the primary target, primary metric, primary baseline, groups, tracks, bootstrap settings, ranking rule, or the 2027 headline years.
1.4.4 A post-lock bug fix that changes any primary number MUST publish the pre-fix and post-fix results side by side and keep the pre-fix result visible.
1.4.5 Analyses added after lock MUST be labelled `post-hoc` everywhere they appear.

---

## 2. Targets

### 2.1 Primary target: basin Atlantic ACE
2.1.1 **Source records:** HURDAT2 Atlantic data lines (§3.1).
2.1.2 **Formula.** For season *Y*:

```
ACE_Y = 1e-4 * Σ_{storms s assigned to Y} Σ_{records r of s} [ include(r) * V_r^2 ]
include(r) = 1 if  r.time ∈ {0000, 0600, 1200, 1800} UTC
               and r.status ∈ STATUS_SET
               and V_r ≥ 34
             else 0
STATUS_SET = {"TS", "SS", "HU"}          # [D-1]; sensitivity: {"TS","HU"}
V_r = maximum sustained wind (kt), HURDAT2 column 7
```

2.1.3 HURDAT2 status codes (from the NHC HURDAT2 format document, verified): `TD` (<34 kt tropical), `TS` (34–63 kt), `HU` (≥64 kt), `EX` extratropical, `SD` subtropical depression (<34 kt), `SS` subtropical storm (≥34 kt), `LO` low, `WV` tropical wave, `DB` disturbance. Only `TS`, `SS` [D-1] and `HU` count. `EX`, `TD`, `SD`, `LO`, `WV` and `DB` MUST NOT count, whatever the wind speed.
2.1.4 Non-synoptic records (for example landfall records `L` at 1530 UTC, or intensity peaks `I`) MUST be excluded from ACE. They ARE used for counts (§2.2).
2.1.5 Wind value `-99` or `-999` = missing: exclude the record and log a warning. A missing wind at a synoptic time while the status is TS/SS/HU MUST fail the "data completeness" test unless whitelisted in `data/exceptions.yaml`.
2.1.6 **Season assignment (A-2).** Config key `ace.season_assignment`, values `storm_id` | `record_year`, **default `storm_id`**.
  - **`storm_id` (primary, headline):** each storm (HURDAT2 header ID `ALnnYYYY`) is assigned to the year `YYYY` in its ID. The storm's **entire** included ACE, including records after 31 December, counts to that season.
  - **`record_year` (labelled sensitivity only):** each included record counts to the calendar year of its HURDAT2 `YYYYMMDD` date field. This MUST NOT be used in the headline, any ranking, or any primary-analysis table. Every table that uses it MUST be labelled "sensitivity: record_year season assignment".
  On the candidate vintage, the two rules differ in **only four years**, caused by two storms that cross 31 December: Alice (AL161954) and Zeta (AL312005). See the table in §2.1.8.
  **Scoring truth (ruling 1):** every forecaster, CSU included, is scored against this `storm_id` series. An issuer's own "observed" column (CSU workbooks use `record_year`, e.g. 2005 = 245.33) MUST NEVER be used as the verifying value.
2.1.7 Compute in float64. Round to 0.1 only for public display. Fixtures and tests use the unrounded value (multiples of 0.0001, typically 0.0025).
2.1.8 **Test fixtures (derived),** computed by me from candidate vintage `hurdat2-1851-2025-092326.txt` (SHA-256 `75202780ce56c8458f16fbef5fb8a026b99b00878dbb95c458211b3e6ef125b4`, downloaded 2026-12-06), under **`storm_id`** (the v0.2.0 table used `record_year` for 2005, which was a bug; 2005 is **250.13**, not 245.3):

| Season | ACE {TS,SS,HU}, exact | display (1 d.p.) | ACE {TS,HU}, exact |
|---|---|---|---|
| 1993 | 38.415 | 38.4 | 38.415 |
| 2005 | 250.1275 (**250.13**) | 250.1 | 247.975 |
| 2020 | 180.3725 | 180.4 | 178.1225 |
| 2023 | 148.21 | 148.2 | 145.22 |
| 2024 | 161.5825 | 161.6 | 158.325 |
| 2025 | 130.7725 (**130.77**) | 130.8 | 129.85 |

The implementation MUST reproduce the exact column to ±0.0001 on that file. (Script: `/workspace/science/data-check/ace_check.py`, default `--assignment storm_id`.)

**Years that differ between `storm_id` and `record_year`** (the only such years in this vintage):

| Season | storm_id (primary) | record_year (sensitivity) | Crossing contribution |
|---|---|---|---|
| 1954 | 110.88 | 104.40 | Alice (AL161954): 1.68 in calendar 1954 + **6.48** in calendar 1955; total 8.16, all assigned to 1954 under `storm_id`. |
| 1955 | 158.17 | 164.65 | The same 6.48 of Alice. |
| 2005 | 250.1275 (250.13) | 245.3325 (245.33) | Zeta (AL312005): 1.47 in calendar 2005 + **4.795** in calendar 2006; total 6.265, all assigned to 2005 under `storm_id`. |
| 2006 | 78.535 | 83.330 | The same 4.795 of Zeta. |

No other season in 1851–2025 differs under the two rules on this vintage.

2.1.9 **Full-season target, including pre-season storms (ruling 2).** The predictand for season *Y* is the **full-season** ACE of §2.1.2: every storm whose ID year is *Y*, including storms that occur before 1 June and storms that occur before the forecast's issue date. CSU's 2016–2023 verification tables include those pre-season storms; this protocol does too. Already-occurred ACE of season *Y* is part of the target. It is **not** an input to any baseline (§6.0).

### 2.2 Secondary targets: counts
2.2.1 `NS` (named storms) = number of storms assigned to *Y* with **any** record (synoptic or not) having status ∈ STATUS_SET and V ≥ 34.
2.2.2 `H` (hurricanes) = number of storms with any record having status `HU`.
2.2.3 `MH` (major hurricanes) = number of storms with any record having status `HU` and V ≥ 96.
2.2.4 Counts are scored with Tier 1 point metrics only (MAE, and MAE skill vs climatology on the raw count), never in the primary analysis.

### 2.3 Exploratory target: Greater Antilles box ACE [D-2]
2.3.1 `ACE_GA_Y` = the §2.1.2 formula restricted to records whose position is inside the box:

```
in_box(r) = (16.0 <= lat_r < 24.0) and (-86.0 <= lon_r < -64.0)     # degrees N, degrees E (W negative); half-open [min, max), §2.5
Sensitivity sub-box "HISP": (17.0 <= lat_r < 21.0) and (-75.0 <= lon_r < -68.0)
```

2.3.2 Positions are parsed from HURDAT2 `28.0N` / `94.8W` strings: N is positive, W is negative. Box membership follows §2.5.
2.3.3 This target is **EXPLORATORY**. It MUST NOT appear in a headline, ranking, or marketing claim. It is a basin-ACE subset and **not** a landfall or exposure metric. Storms are counted only at 6-hourly positions, so a fast storm can cross the box with zero or one record.
2.3.4 Forecasters are invited, not required, to submit it. Baselines: expanding-mean climatology of `ACE_GA` and persistence.

### 2.4 Conditions track (targets our ocean model will predict)
All are seasonal means over **August–October (ASO)**, computed as the mean of the three monthly means.

| ID | Variable | Definition | Verifying dataset (pinned by version + file SHA-256) |
|---|---|---|---|
| C1 | ASO Niño-3.4 anomaly (°C) | Area-mean SST anomaly over 5°S–5°N, 170°W–120°W | **Primary:** ERSSTv5 (NOAA NCEI; https://www.ncei.noaa.gov/products/extended-reconstructed-sst). The CPC ONI (https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt) MAY be used directly as the ASO value. Cross-check: CPC monthly indices file https://www.cpc.ncep.noaa.gov/data/indices/sstoi.indices (dataset basis TODO-VERIFY). |
| C1r | ASO **relative** Niño-3.4 (°C) | CPC Relative ONI (RONI) for the ASO season | CPC https://www.cpc.ncep.noaa.gov/data/indices/RONI.ascii.txt (columns `SEAS YR ANOM`; verified to exist). CPC's RONI construction method: TODO-VERIFY before coding any recomputation. **Use the file value; do not recompute.** |
| C2 | ASO MDR SST anomaly (°C) | Area-mean SST anomaly over the MDR box [D-3], **ocean cells only**, under the §2.5 rule (half-open box, cell centre inside, `cos(lat)` weights, no partial-cell weighting) | ERSSTv5 (as C1). Sensitivity: NOAA OISST v2.1 (https://www.ncei.noaa.gov/products/optimum-interpolation-sst). |
| C3 | ASO MDR vertical wind shear (m/s) | `|V200 − V850|`, where V is the ASO-mean horizontal wind vector (from monthly means), area-mean over the MDR box [D-3] under the §2.5 rule (half-open box, cell centre inside, `cos(lat)` weights, ocean and land, no partial-cell weighting). Shear is computed from **seasonal-mean winds** (magnitude of the mean vector difference), not as the mean of instantaneous shear. | ERA5 monthly means on pressure levels (Copernicus CDS: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels-monthly-means). Record whether each month came from final ERA5 or preliminary ERA5T. |

2.4.1 The anomaly base period for C1/C2 is **1991–2020** (this matches CPC's current practice for ONI: TODO-VERIFY). It is fixed at lock and is used only to define the verifying value. Forecasts MUST be submitted as anomalies against the same base.
2.4.2 The conditions track is scored separately from the hurricane track (§9). It MUST NOT be combined into one cross-track score.
2.4.3 **Secondary Aug–Sep (AS) variants** C1-AS, C1r-AS, C2-AS, C3-AS: identical definitions with months {8, 9}. They exist because some benchmark runs do not reach October (§9.4). Schema keys: `cond_*_as`.
2.4.4 A season definition (ASO or AS) is fixed per comparison table; ASO and AS rows MUST NOT share a ranking (§9.4.3).

### 2.5 Spatial-box rule (A-1)
This rule applies to every lat/lon box in this protocol: the MDR [D-3], the Greater Antilles box, the Hispaniola sub-box [D-2], and (for a uniform code path) the Niño-3.4 box of C1.
2.5.1 Every box is a half-open interval **`[lat_min, lat_max) × [lon_min, lon_max)`**, with longitude in degrees east (west negative). A point is inside iff `lat_min <= lat < lat_max` and `lon_min <= lon < lon_max`. A point that lies exactly on the maximum latitude or maximum longitude is **outside**.
2.5.2 **Gridded fields** (ERSSTv5, OISST, ERA5, NMME, SEAS6, C3S, and any other grid): a cell is inside iff **its centre** is inside the interval. There is **no partial-cell area weighting**. A cell whose centre is inside is counted in full, even if some of its area lies outside the box; a cell whose centre is outside is excluded entirely, even if some of its area lies inside.
2.5.3 **Spatial means** use `cos(lat)` area weights at the cell centre (or at the HURDAT2 position, for point data). For SST (C2 and the regression predictor X2), only **ocean** cells whose centre is in the box are used. For shear (C3), ocean and land cells whose centre is in the box are both used (§9.7).
2.5.4 Box coordinates are those in `config/protocol.yaml` (`regions.*`). The MDR is `[10, 20) °N × [−85, −20) °E`.

---

## 3. Data

### 3.1 HURDAT2 (observations)
3.1.1 Source directory: https://www.nhc.noaa.gov/data/hurdat/ (verified). Format document: https://www.nhc.noaa.gov/data/hurdat/hurdat2-format-atl-1851-2021.pdf (verified).
3.1.2 Vintages are dated files. Atlantic files seen on 2026-12-06 include `hurdat2-1851-2025-02272026.txt`, `hurdat2-1851-2025-091226.txt` and `hurdat2-1851-2025-092326.txt` (newest). **No vintage includes 2026 yet.**
3.1.3 **Pinning procedure:**
  1. Download the newest Atlantic vintage on the pin date into `data/raw/hurdat2/<original_filename>`. Do not rename it.
  2. Compute `sha256sum`.
  3. Record it in `data/manifest.yaml`:
     ```yaml
     hurdat2:
       filename: hurdat2-1851-2025-092326.txt      # candidate as of 2026-12-06
       source_url: https://www.nhc.noaa.gov/data/hurdat/hurdat2-1851-2025-092326.txt
       sha256: "75202780ce56c8458f16fbef5fb8a026b99b00878dbb95c458211b3e6ef125b4"  # candidate; re-check at lock
       retrieved_at_utc: "2026-12-06T00:00:00Z"   # replace with actual retrieval time
       pinned_for_protocol_version: "1.0.0"
       pinned_hash_at_lock: "<FILL AT LOCK>"
     ```
  4. The scoring code MUST refuse to run if the file hash does not match the manifest.
3.1.4 Every published score MUST state the HURDAT2 vintage filename and hash it used.
3.1.5 **Vintage-stability sensitivity:** recompute the primary analysis on the oldest Atlantic vintage in the NHC directory that covers 1993–(Y−1) and report any rank changes (§7.7).

### 3.2 2026 provisional observations
3.2.1 Until a HURDAT2 vintage including 2026 exists, the 2026 values come from **NHC operational best tracks (ATCF b-decks)**: https://ftp.nhc.noaa.gov/atcf/btk/ (verified; files `bal012026.dat` … `bal102026.dat` seen on 2026-12-06). Archive copies go in `data/raw/atcf/2026/` with SHA-256 values in the manifest.
3.2.2 **Provisional ACE rule (A-3).**
  - Use **only numbered-storm b-decks** (Atlantic files `balNNYYYY.dat` with storm number NN = 01–49). **Invest b-decks (`bal9xYYYY.dat`, numbers 90–99) are skipped** and MUST NOT contribute to ACE or counts, whatever their typ or wind.
  - Apply the same inclusion rule as HURDAT2 (§2.1.2): only records with typ in STATUS_SET `{TS, SS, HU}` (the ATCF typ labels equivalent to those HURDAT2 statuses) **and** V ≥ 34 kt **and** at synoptic times 00/06/12/18 UTC. Any other typ (`TD`, `EX`, `SD`, `LO`, `WV`, `DB`, and any other ATCF typ) is excluded, whatever the wind.
  - B-decks have several lines per time (one per wind-radii threshold), so **deduplicate on (storm ID, datetime)** before summing. Season assignment follows §2.1.6 (`storm_id`; the year in the ATCF storm ID).
  - The data build (commit 605e15a) computed **provisional 2026 ACE = 19.53**. Use 19.53 as the provisional observed ACE until a later b-deck archive or HURDAT2 vintage supersedes it under §3.2.5. Tests MUST reproduce 19.53 from the pinned b-deck files to ±0.005.
3.2.3 Cross-check values, not used for scoring: CSU 2026 verification table "20 thru 11/19"; Yale Climate Connections 19.5 (audit §2). The built value 19.53 is within 0.03 of 19.5. If a later recomputation from the pinned b-decks differs from 19.53 by more than 2.0, open an issue before publishing.
3.2.4 Every 2026 value MUST carry `provisional: true`. The 2026 data are labelled "provisional (NHC operational best track)" in every table.
3.2.5 **Re-score rule:** when NHC publishes the first Atlantic HURDAT2 vintage that includes 2026:
  1. Pin it (§3.1.3) as a new manifest entry. Do not overwrite the old one.
  2. Re-run every analysis.
  3. Publish both versions. The HURDAT2-based result becomes the headline, and the provisional result stays visible.
  4. If any pairwise rank separation (§7.8) changes, put a changelog entry on the public page.
  5. This is a pre-registered data update, **not** a protocol amendment.

### 3.3 Forecast archive (real-time, as issued)
3.3.1 Sources:

| Issuer | Products | Archive URL | Status |
|---|---|---|---|
| CSU (Colorado State University TMP) | April, June, July, August forecasts; December qualitative discussions | https://tropical.colostate.edu/archive.html | Listing shows April forecasts from 1996 onward. **First issued April ACE is 2007.** The 1996–2005 April PDFs are scans with no ACE (NTC and other parameters only) and MUST NOT be treated as ACE forecasts. CSU Group A ACE sample = 2007–2026 (n=20). 2026 April = 2026-04-09 (PDF-printed date; CSU 2026-11.pdf). |
| TSR (Tropical Storm Risk) | Monthly forecasts (Dec–Aug) | https://www.tropicalstormrisk.com/forecasts.html (page verified to exist) | Start year of public April forecasts: **TODO-VERIFY**. The TSR Supplementary doc says Atlantic forecasts were "instigated in 1998" and assesses public forecasts for 2003–2022. |
| NOAA CPC | Late-May outlook; August update | https://www.cpc.ncep.noaa.gov/products/outlooks/hurricane.shtml ; per-year pages follow `.../hurricane{YYYY}/May/hurricane.shtml` (verified for 2025 and 2026) | Build archive: May outlooks 1999–2026. **NOAA ACE ranges start in 2002.** Earlier outlooks without an ACE range are archived but are not scored on ACE. |
| BSC/CSU Seasonal Hurricane Predictions platform | Aggregated forecasts | https://seasonalhurricanepredictions.bsc.es/about/platform | Source for finding other entrants only. Every forecast scored MUST trace back to the issuer's own publication. |

3.3.2 **Per-forecast archive record** (`archive/forecasts/{issuer}/{season}-{issue_date}.json`). The schema is **§3.6**, not the 2027 ledger schema in §8.2. `track` is `"R"`.
3.3.3 Values MUST be transcribed **as issued**. Rounding, re-scaling, or "% of median" conversions happen in code, never in the archive record.
  - CSU April 2026 ACE is the **point 90** only. No CSU range is recorded for 2026. A previously cited 49–141 range is **unverified** and MUST NOT appear in any archive record, scoring input, worked example, or test fixture (changelog E.3).
  - NOAA ACE ranges given as "% of median" are converted with the median **stated in that outlook** (2026: 96.7 = 1951–2020 median, verified on the CPC Background page), stored in `noaa_median_ref` with `derived_median: false`.
  - **Missing-median fallback (ruling 4):** if that year's NOAA outlook states no numeric median, set `noaa_median_ref` to the HURDAT2 `storm_id` median ACE over NOAA's **stated base period** for that outlook (`numpy.median` of the integer-or-float season values; if the period has an even count, the mean of the two central values). Set `derived_median: true`. This fallback MAY be used only for the labelled "NOAA-category (ACE-only)" extra (§7.2.2). It MUST NOT change the primary metric or any other Tier 1/Tier 2 headline number.
  - **Coverage ranges (ruling 5):** if an issuer states a coverage *range* (for example NOAA 2008, 60–70%), the coverage used in Tier 2 is the **midpoint** (2008 → 65%). The archive record stores `coverage_lo`, `coverage_hi`, and `coverage` (the midpoint) when a single coverage applies to every variable.
  - **Per-variable coverage (v0.2.3):** when a NOAA outlook (or any issuer) states **different** probabilities or historical frequencies for different ranges, record coverage **per variable** (`targets.<var>.coverage`, and `coverage_by_variable`). Use each variable's own coverage in Tier 2. If a variable has no stated coverage, that variable is **Tier 1 only** (no derived distribution, no CRPS/QS7). Example, verified in the 2002 May outlook HTML: "the historical record also indicates that 85% of comparable seasons featured 6-8 hurricanes, and 70% featured 2-3 major hurricanes." Record `h` coverage = 0.85 and `mh` coverage = 0.70. That outlook's ACE range (95–135% of the median) has no stated coverage, so 2002 ACE is Tier 1 only. A single stated coverage that applies to every range (for example "70% probability for each range") is copied onto every variable that has a range.
  - **Tier 1 point for a range-only forecast** is the midpoint of the converted range. If the issuer also states a point, Tier 1 uses the stated point.
3.3.4 **Method-change flags** (array `method_change_flags` on every archive record from the flag year onward; the leaderboard MUST show the flags, and per-epoch scores MUST be reported):

| Flag ID | Issuer | Effective | Description | Source |
|---|---|---|---|---|
| CSU-2019-SD | CSU | 2019 April | Statistical-dynamical models used from April 2019 | audit §4.1 |
| CSU-2026-AI2ACE2 | CSU | 2026 April | Ai2-ACE2 (Ai2 Climate Emulator) shear guidance included | audit §1 item 6; CSU April 2026 |
| NOAA-2026-RONI | NOAA | 2026-02-01 | Moved to Relative ONI | audit §4.1 |
| TSR-2022-LEAD | TSR | 2022 | Founding lead (Saunders) retired April 2022 | TSR Supplementary.pdf |

Further flags MAY be added after lock (add-only) when they are found in an issuer's documentation.

### 3.4 Predictor and conditions data
3.4.1 Every input file is listed in `data/manifest.yaml` with `source_url`, `version`, `retrieved_at_utc`, `sha256`, and, for Track H, `vintage_class ∈ {real_time, reconstructed}` (see §6.5).
3.4.2 Dataset landing pages (verified to exist): ERSSTv5 https://www.ncei.noaa.gov/products/extended-reconstructed-sst ; OISST v2.1 https://www.ncei.noaa.gov/products/optimum-interpolation-sst ; ERA5 monthly pressure levels https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels-monthly-means ; CPC indices directory https://www.cpc.ncep.noaa.gov/data/indices/ . Exact file paths and access APIs: **TODO-VERIFY** at implementation, then pin.

### 3.5 Repository layout (normative)
```
config/protocol.yaml            # every [D-n] value + all constants in this doc
data/manifest.yaml              # pinned inputs + hashes
data/exceptions.yaml            # documented data exceptions (E-n, §6.5)
data/raw/...                    # immutable downloads
archive/track-r/records/{issuer}/...     # Track R as-issued records (§3.3 / §3.6)
archive/track-r/source_hashes.csv        # SHA-256 of every archived source copy (§3.7)
archive/track-r/sources/...              # local copies, or pointers into data/raw/
hindcast/{forecaster}/...                # Track H reconstructed records
benchmarks/{BM-id}/run-manifest.yaml     # §9.6 run range, init date, release evidence, hashes
impact/                                  # Appendix D (non-scored); never imported by scoring
ledger/2027/entries/*.json               # §8 entries (also committed to the public ledger repo, §3.7)
ledger/2027/ledger.jsonl
ledger/protocol-hashes.jsonl
ledger/source_hashes.csv                 # copy of the hash register, timestamped in the public ledger repo
obs/basin.csv                   # season,ace,ns,h,mh,ace_ga,ace_hisp,hurdat2_file,hurdat2_sha256,provisional
results/{protocol_version}/{obs_vintage}/...
CHANGELOG.md
```

---

### 3.6 Archive-record schema (ruling 6)
This schema is for `archive/forecasts/{issuer}/{season}-{issue_date}.json` only. It is **not** the 2027 ledger schema of §8.2. Dates: **the date printed on the PDF (or on the NOAA outlook page) is authoritative** (ruling 9). The issuer's archive-listing date is a secondary field.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "scorecard/archive-record/1.0.0",
  "type": "object",
  "required": ["schema_version","issuer","season","group","track","issue_date",
               "issue_time_utc","issue_time_precision","source_url",
               "archived_copy_sha256","wayback_url","date_mismatch","targets"],
  "additionalProperties": true,
  "properties": {
    "schema_version": {"const": "1.0.0"},
    "issuer": {"type": "string"},
    "season": {"type": "integer"},
    "group": {"enum": ["A", "B", null]},
    "track": {"const": "R"},
    "issue_date": {"type": "string", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}$",
                   "description": "PDF-printed (or outlook-page) date, authoritative"},
    "issue_time_utc": {"type": "string", "format": "date-time",
                       "description": "00:00:00Z on issue_date"},
    "issue_time_precision": {"const": "day"},
    "listing_date": {"type": ["string","null"], "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}$",
                     "description": "Date on the issuer's archive listing, secondary only"},
    "date_mismatch": {"type": "boolean"},
    "date_flags": {"type": "array", "items": {"enum": ["listing_vs_pdf", "june_pdf_april_date"]}},
    "date_mismatch_reason": {"type": ["string","null"]},
    "june_april_date_iso": {"type": ["string","null"], "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}$",
                            "description": "April date printed in a June CSU PDF, when it differs from the April PDF"},
    "source_url": {"type": "string"},
    "archived_copy_path": {"type": ["string","null"]},
    "archived_copy_sha256": {"type": "string", "pattern": "^[0-9a-f]{64}$"},
    "wayback_url": {"type": "null",
                    "description": "Retained for compatibility with v0.2.2 records. MUST be JSON null permanently. No Internet Archive snapshots."},
    "retrieved_at_utc": {"type": ["string","null"], "format": "date-time"},
    "transcribed_by": {"type": ["string","null"]},
    "verified_by": {"type": ["string","null"],
                    "description": "Attribution of the check. Automated values MUST be labelled, e.g. 'chief-scientist-bot (automated)'."},
    "human_verified_by": {"type": ["string","null"],
                          "description": "Second-person human check against the source PDF/HTML. Null if none."},
    "transcription_notes": {"type": ["string","null"]},
    "noaa_median_ref": {"type": ["number","null"]},
    "derived_median": {"type": "boolean", "default": false},
    "coverage_lo": {"type": ["number","null"]},
    "coverage_hi": {"type": ["number","null"]},
    "coverage": {"type": ["number","null"]},
    "coverage_by_variable": {"type": ["object","null"]},
    "targets": {"type": "object"}
  }
}
```

**Normative construction rules:**
- A-1. `issue_time_utc` is `{issue_date}T00:00:00Z`. `issue_time_precision` is always `"day"` for PDF/outlook archives.
- A-2. `listing_date` is the date shown on the issuer's listing page (for CSU: tropical.colostate.edu/archive.html). It MUST NOT be used to assign the issue-date group, the information cutoff, or `lead_advantage_days`. If there is no listing date, store `null`.
- A-3. **`date_mismatch` is not defined solely as listing_date ≠ issue_date.** That definition fails for June 2017 and June 2024, where the listing date equals this issue's PDF-printed date, but a date printed *inside* the PDF for an earlier issue disagrees with that earlier issue's own PDF. `date_mismatch` is `true` if **either** kind below holds. When it is true, the record MUST also store `date_flags`, `date_mismatch_reason`, and the dates involved. Grouping and `issue_time_utc` always use **this issue's own** PDF-printed date.

  **Kind L (`listing_vs_pdf`):** `listing_date` is not null and differs from this record's PDF-printed `issue_date`.
  - CSU April 2009: listing 2009-04-07, PDF 2009-04-09.
  - CSU April 2015: listing 2015-04-04, PDF 2015-04-09.

  **Kind P (`june_pdf_april_date`):** this issue's PDF prints a date for an earlier issue of the same season that differs from that earlier issue's own PDF-printed `issue_date`. This can be true when `listing_date == issue_date`. Store the date printed here in `june_april_date_iso`. Kind P does not change the June issue date or group.
  - CSU June 2017: listing_date = issue_date = 2017-06-01, but this PDF prints the April issue as 2017-04-14; the April PDF itself prints 2017-04-06.
  - CSU June 2024: listing_date = issue_date = 2024-06-11, but this PDF prints the April issue as 2024-04-13; the April PDF itself prints 2024-04-04.

  These four CSU cases MUST be flagged: April 2009 (kind L), April 2015 (kind L), June 2017 (kind P), June 2024 (kind P). Facts taken from the Track R archive records and README at `/workspace/science/archive/track-r/` (spot-check bundle).

- A-4. **No Internet Archive / Wayback snapshots** (Dom's decision, 2026-12-06). The field `wayback_url` is **retained in the schema for compatibility** with v0.2.2 records and MUST be JSON `null` in every record, permanently. A non-null value is a validation failure. Archiving is defined in §3.7.
- A-5. **`verified_by` and `human_verified_by`.** `verified_by` may name an automated check, but the value MUST be labelled as automated, for example `chief-scientist-bot (automated)` or `tools/build_csu_archive.py (automated)`. A string without that label is a validation failure if the check was automated. `human_verified_by` is a separate, nullable field for a second-person human check against the source PDF or HTML. Automated `verified_by` does not substitute for `human_verified_by`. Records with `human_verified_by: null` remain scorable.
- A-6. Group assignment (§4) uses `issue_time_utc` from this issue's PDF-printed date.

### 3.7 Archiving and the public ledger repo (Dom's decision, 2026-12-06)
There are **no** Internet Archive or Wayback snapshots, of forecast pages, commit pages, or benchmark product pages.
3.7.1 **Local copy + hash.** Every archived source file is stored locally (`data/raw/` and/or `archive/track-r/sources/`). Its SHA-256 is recorded in the archive or benchmark record **and** in `archive/track-r/source_hashes.csv` (columns as in the existing register: `issuer,season,product,issue_date,source_url,archived_copy_path,sha256,size_bytes,sha256_matches_file`). The scorer MUST refuse a record whose file hash does not match both the record and the CSV.
3.7.2 **Timestamp anchor.** The public timestamp is a **separate GitHub repository on Dom's account, ledger only** (not the full science workspace or the large raw PDFs/grids). That repo holds ledger entries, `protocol-hashes.jsonl`, `source_hashes.csv` (and benchmark run-manifest hashes), `LOCK.txt`, and OpenTimestamps `.ots` files. Archive JSON records MAY also be committed; the binaries themselves stay local. A hash is timestamped when the CSV (or manifest) line is in a pushed git commit and that commit (or `LOCK.txt`) has an OpenTimestamps attestation (§8.4).
3.7.3 **Release-before-lock evidence** for CSU/NOAA/TSR archives and for SEAS6/NMME/C3S benchmark runs is this bundle, and only this bundle: (a) a local copy, (b) its SHA-256 in `source_hashes.csv` and in the record or `benchmarks/<id>/run-manifest.yaml`, (c) a commit of that hash to the public ledger repo, (d) an OpenTimestamps attestation of that commit or of `LOCK.txt`. `retrieved_at_utc` and the commit / OTS attested time MUST both be ≤ `2027-04-01T00:00:00Z` for the run to count as released before lock. A provider FTP "Last modified" value MAY be stored as supporting evidence; it is not sufficient on its own. A Wayback URL is never evidence.
3.7.4 The ledger-repo URL is still to be created (TV-9). The lock is blocked until the repo exists and the hash register has been committed and stamped.

---

## 4. Issue-date groups
4.1 Every forecast gets exactly one group, based on `issue_time_utc` constructed from the **PDF-printed date** (§3.6), at day precision:

| Group | Window (inclusive start, exclusive end, UTC) | Typical members |
|---|---|---|
| **A** (early April) | `[Y-04-01T00:00Z, Y-04-16T00:00Z)` | CSU April, TSR April, our ocean model, Track H baselines with cutoff `Y-04-01T00:00Z` |
| **B** (late May – early June) | `[Y-05-15T00:00Z, Y-06-16T00:00Z)` | NOAA May outlook, CSU early June, TSR late May/June |

4.2 Exception for pre-registered ledger entries: an entry committed before the lock with `information_cutoff_utc ≤ 2027-04-01T00:00Z` is assigned to **Group A**, even though its issue time is before the window opens. This is what lets our forecasts lock early.
4.3 Forecasts outside both windows are archived but not ranked (`group: null`). Examples: December outlooks, CSU July and August, NOAA August.
4.4 **Rankings and skill comparisons are only made within a group.** No cross-group ranking or chart ordering is allowed. A lead-time chart MAY show both groups side by side, labelled.
4.5 Within Group A, each entry reports `lead_advantage_days = issue_date − Y-04-01`. CSU's 2027 April release (announced in CSU 2026-11.pdf for Thu 2027-04-08) has about 7 more days of information than our locked entry. This is disclosed and not adjusted for. The lock instant (2027-04-01T00:00Z) was chosen to fall before that release.
4.6 NOAA's May outlook is **never** a Group A forecast.

---

## 5. Tracks
5.1 **Track R (real-time archive):** only forecasts actually published before the season, transcribed as issued (§3.3), plus §8 ledger entries.
5.2 **Track H (reconstructed hindcast, 1993–2026):** forecasts produced now by re-running a method with an as-of cutoff (§6.5). This includes all baselines and our model's hindcasts.
5.3 Track R and Track H MUST NOT appear in the same ranking table, the same skill bar chart, or the same headline sentence.
5.4 Every table, chart, CSV and JSON result carries `track` and `group` fields. Every chart title includes "Real-time (as issued)" or "Reconstructed hindcast".
5.5 Baselines MAY appear in a Track R table **only as reference rows** labelled "baseline (reconstructed)". They are the skill reference, not ranked entrants.
5.6 Track R sample sizes (ruling 8): **CSU April ACE (Group A) = 2007–2026, n=20.** CSU issued April outlooks from 1996, but the 1996–2005 PDFs have no ACE and are not in the ACE comparison. NOAA ACE ranges start in 2002 (Group B). TSR start year: TODO-VERIFY (TV-1). The page MUST show the n for every entry. Do not describe the CSU April ACE sample as 31 seasons, or as Group A 1996–2026, anywhere on the page or in a table caption.

---

## 6. Baselines (all Track H, refit every year on prior years only)

Notation: target year *Y*, observed values `O_t` for t < Y from the pinned HURDAT2 vintage. 2026 uses the provisional value when Y = 2027.

6.0 **No in-season ACE in baseline inputs (ruling 2).** A baseline forecast for year *Y*, at either group cutoff, MUST NOT use any ACE (or storm counts) from season *Y* that was already observed before the issue date or cutoff `T_c`. Pre-season storms of year *Y* are part of the **target** (§2.1.9) and are not inputs. Persistence uses only `O_{Y-1}`. Climatology and the regression use only seasons `t < Y`. In particular, a Group B (June) baseline MUST NOT add May storms of year *Y* onto a forecast of the remainder.

### 6.1 Climatology — primary reference [D-4]
```
CLIM_EXP(Y)  = mean(O_t for t in 1951..Y-1)              # primary
CLIM_R10(Y)  = mean(O_t for t in Y-10..Y-1)              # sensitivity (TSR-style running 10-yr); POINT-ONLY, Tier 1 only (ruling 7)
CLIM_OPREF   = 1991–2020 mean ACE as published by CSU (123)   # labelled "operational reference", NEVER a skill reference for Y ≤ 2020
```
6.1.1 **CLIM_R10 is point-only and is scored in Tier 1 only.** It has no defined distribution and MUST NOT appear in any Tier 2 (CRPS/QS7) table or as a distributional reference.
6.1.2 Distributional form for **CLIM_EXP** (Tier 1 category and Tier 2 scores): the empirical distribution of `sqrt(O_t)`, t ∈ 1951..Y−1. Quantiles use `numpy.quantile(method="linear")`. This form does not apply to CLIM_R10.

### 6.2 Persistence
`PERS(Y) = O_{Y-1}`. Distribution: Normal on the sqrt scale, μ = sqrt(O_{Y−1}), σ = SD of `sqrt(O_t) − sqrt(O_{t−1})` over t ∈ 1952..Y−1 (`ddof=1`). This is the SD of past persistence errors themselves, so it is not divided by √2.

### 6.3 NOAA-style two-predictor regression [D-5]
6.3.1 Predictors, fixed now and never reselected:
  - `X1(Y)` = mean of the **January and February** Niño-3.4 SST anomalies in year Y (ERSSTv5, 1991–2020 base).
  - `X2(Y)` = mean of the **January and February** MDR SST anomalies in year Y (ERSSTv5, box per [D-3], under the §2.5 rule, ocean-only).
  - Sensitivity (labelled "information-advantaged"): February–March means, which need the March data published after April 1.
6.3.2 Model: `sqrt(O_t) = β0 + β1·X1(t) + β2·X2(t) + ε_t`, OLS, fitted on t ∈ 1951..Y−1.
6.3.3 Forecast: `μ = β̂·x(Y)`; point ACE = `max(μ,0)^2`. Distribution: Normal(μ, σ_pred) on the sqrt scale, where σ_pred is the standard OLS prediction SE (`s·sqrt(1 + x'(X'X)^{-1}x)`).
6.3.4 Refit every year Y ∈ 1993..2027 using only t < Y. Predictor choice, transforms and the training start (1951) are fixed. No stepwise selection or tuning on any year.
6.3.5 The real-time 2027 regression forecast is computed from data retrieved before the lock and written to the ledger (§8) as forecaster `baseline-regression`.
6.3.6 This is "NOAA-style" only in having two environmental predictors. It is **not** NOAA's operational model. Hu et al. 2026 (NOAA CPC) use June wind shear and MDR SST selected over 1982–2024, which an April forecast cannot use. The page MUST say this.

### 6.4 Our ocean model (plug-in, §9)
In Track H it MUST use the same cutoff and vintage rules, and be trained with leave-future-out: any training, predictor selection, hyper-parameter tuning or early stopping for year Y uses only data with valid time before `Y-04-01T00:00Z`. Otherwise every year gets `in_sample: true` and the model is not ranked.

### 6.5 Data-as-of rules and documented exceptions
6.5.1 Information cutoff `T_c(Y)`: Group A = `Y-04-01T00:00Z`. Group B = `Y-06-01T00:00Z`.
6.5.2 An input value is allowed only if its **valid time** is < T_c **and** it would have been **published** before T_c. Monthly means are assumed published on the 8th day of the following month unless the manifest records an actual date (so a February mean is allowed for Group A, a March mean is not).
6.5.3 Where the real-time vintage of a dataset is not archived, the current pinned vintage is used with `vintage_class: reconstructed`, under these exceptions (in `data/exceptions.yaml`, each displayed on the page):
  - **E-1:** Training targets (HURDAT2) come from the pinned modern vintage, not the vintage available in year Y. Post-hoc reanalysis of past storms is therefore visible to hindcasts.
  - **E-2:** ERSSTv5 values for past months are the current version, not the version available then. Later SST versions and revisions are visible.
  - **E-3:** The ERA5 used for conditions verification is the final product. In real time only ERA5T may have existed.
  - **E-4:** The 1991–2020 anomaly base period includes years after Y for Y ≤ 2020. This affects only the anomaly offset, not ranks within one predictor, but it is disclosed.
6.5.4 No exception may involve the **target-year** predictand or any value with valid time ≥ T_c.
6.5.5 A written leakage checklist (`docs/leakage-checklist.md`) MUST be completed and hashed at lock. Automated test: for each Y, perturbing any input with valid time ≥ T_c(Y) MUST leave the Track H forecast for Y unchanged.

---

## 7. Scoring

Notation: years `S` = scored seasons for the comparison, `n = |S|`. Square-root transform `g(x) = sqrt(x)` [D-6]. Forecaster f, reference r. Point forecast `F_y`, observation `O_y`.
`O_y` is always our `storm_id` ACE (§2.1.6, ruling 1), including provisional 19.53 for 2026 until HURDAT2 supersedes it. An issuer's "observed" column is never the verifying value.

### 7.1 PRIMARY metric (one only)
**MAE skill score on sqrt(ACE) against expanding-mean climatology, Group A, Track R and Track H reported separately:**
```
L_f(y)   = | g(F_y) − g(O_y) |
L_c(y)   = | g(CLIM_EXP(y)) − g(O_y) |
MAE_f    = (1/n) Σ_{y∈S} L_f(y)
SS_MAE,g = 1 − Σ_{y∈S} L_f(y) / Σ_{y∈S} L_c(y)
```
This primary metric is **unchanged** by the strongest-baseline display rule of §7.10.
- **Primary CSU comparison (ruling 8, Track R, Group A, ACE):** CSU April ACE forecasts for **2007–2026 inclusive (n=20)**, scored with this SS_MAE,g against **expanding-mean climatology**, with the paired moving-block bootstrap of §7.5. 2026 is included as provisional, with the pre-registered exclusion sensitivity (§7.7 item 1). CSU April outlooks for 1996–2005 have no ACE and are not in this comparison. The page MUST say outright that with n=20 the uncertainty ranges will be wide, and MUST include the §7.9 disclaimer.
- **Baseline hindcasts (Track H) for 1993–2026** are a **separate table**. They MUST NOT be mixed with the CSU Track R comparison (§5.3).
- For other forecasters: all years in their Group A (or B) record for which they issued the scored target, including 2026 (provisional) when present. For 2027 real-time: the 2027 entry is reported as a single-season result and folded into the multi-year score only in a separate table after 2027 observations exist.
- Log alternative [D-6], sensitivity only: `g(x) = ln(x + 1)`. Reason it isn't primary: ln is unstable near zero and over-weights extreme quiet seasons, so one year like 2026 could dominate.
- For a range-only forecast, `F_y` is the range midpoint (ruling 5, §3.3.3).

### 7.2 Tier 1 secondary metrics (as issued)
| ID | Metric | Formula |
|---|---|---|
| T1-a | MAE skill, raw ACE | §7.1 with g(x) = x |
| T1-b | MSE skill (MSSS), raw ACE | `1 − Σ(F−O)² / Σ(C−O)²` with C = CLIM_EXP. Also vs CLIM_R10 for comparability with TSR |
| T1-c | Spearman rank correlation | `scipy.stats.spearmanr(F_S, O_S)`, bootstrap CI per §7.5 |
| T1-d | Tercile RPS and RPSS | Thresholds `τ1(Y), τ2(Y)` = 1/3 and 2/3 quantiles (`numpy.quantile`, linear) of `O_t`, t ∈ 1951..Y−1 [D-7]. Forecast probs `p=(p_below,p_near,p_above)`, observed one-hot o. `RPS = ½ Σ_{k=1}^{2} (P_k − O_k)²` with cumulative P, O. RPSS vs climatology probs (1/3,1/3,1/3). |
| T1-e | Brier score per category | `BS_k = (1/n) Σ (p_k − o_k)²` for k ∈ {below, above} |
| T1-f | Counts MAE / MAE skill | NS, H, MH, raw counts vs count climatology (expanding mean) |

7.2.1 T1-d and T1-e apply only to forecasters that **issue** category probabilities (NOAA, TSR, ledger entrants, baselines). No probabilities are invented for Tier 1.
7.2.2 NOAA's own categories are additionally scored [D-7] against NOAA's published thresholds for that year (2026: below 73.0, above 126.1, from the CPC Background page). This is an **ACE-only proxy** labelled "NOAA-category (ACE-only)", because NOAA's classes also combine storm counts. Thresholds per year are stored in the archive record (pre-2026 values: TODO-VERIFY per outlook, TV-3). When a "% of median" threshold is converted with a fallback median, the row is flagged `derived_median` (ruling 4) and remains in this labelled extra only.

### 7.3 Tier 2 (derived distributions, labelled `derived: true`)
7.3.1 **Point + stated central range:** when the issuer states a range `[Lo, Hi]`, treat it as a central interval of a Normal on the sqrt scale, with coverage *c* taken **for that variable** (§3.3.3). If a single coverage applies to every range, use it for every variable. If the issuer states a coverage *range*, use the midpoint (ruling 5; NOAA 2008 60–70% → c = 0.65). If the issuer labels the range as about 70% and states no other figure, default c = 0.70. **If that variable has no stated coverage, do not apply this rule; the variable is Tier 1 only.**
```
z = Φ^{-1}((1 + c)/2)
μ = g(point)        (if no point: μ = (g(Lo)+g(Hi))/2)
σ = (g(Hi) − g(Lo)) / (2 z)
```
This rule applies only when a range was actually issued and a coverage is available for that variable. It is **not** used for CSU April 2026, which is point-only (§3.3.3).
7.3.2 **NOAA ranges** (% of median): `Lo = lo% × noaa_median_ref`, `Hi = hi% × noaa_median_ref`, with `noaa_median_ref` as in §3.3.3 (stated, or `derived_median` fallback). Coverage is **per variable** as in 7.3.1 and §3.3.3. `μ = (g(Lo)+g(Hi))/2`. A variable with a range but no coverage is omitted from Tier 2.
7.3.3 **Point-only, no range (ruling 3), including CSU.** The derived distribution is a Normal on the sqrt scale, centred on the point:
```
μ(Y) = g(F_Y)
e_t  = g(F_t) − g(O_t)          for prior scored seasons t of this same forecaster, group and track, t < Y
σ(Y) = RMSE({e_t})              if N_prior ≥ 5     (expanding window, prior seasons only)
     = SD({g(O_u) : u = 1951..Y-1}, ddof=1)        otherwise
```
RMSE is `sqrt(mean(e_t²))`. The climatological-SD fallback uses the same `storm_id` observations as the rest of the protocol. Every such entry is labelled `derived: true`. A point-only forecaster with fewer than 5 prior seasons is still scored in Tier 2, using the fallback σ.
7.3.4 **Quantile submissions (ledger):** used directly, with no derivation.
7.3.5 Scores:
```
CRPS_Normal(μ,σ;x) = σ [ z(2Φ(z) − 1) + 2φ(z) − 1/√π ],  z = (x − μ)/σ,  x = g(O)
QS7 = (1/7) Σ_{τ∈T} 2·ρ_τ(x − q_τ),  ρ_τ(u) = u(τ − 1{u<0}),  T = {.05,.10,.25,.50,.75,.90,.95}
```
QS7 is the **common Tier 2 metric** for all distributional entrants (for Normal-derived entries, q_τ = μ + σΦ⁻¹(τ)). CRPS is reported for Normal-derived and distributional-baseline entries only. CLIM_R10 is excluded (§6.1.1). Skill: `1 − ΣQS7_f / ΣQS7_clim` against CLIM_EXP's distribution (§6.1.2).
7.3.6 *Worked example (derived, point-only rule):* point F = 90, μ = √90 = 9.4868329805. Prior sqrt-scale errors (fixture, 5 seasons) `{1, −1, 2, −2, 0}` → σ = √2 = 1.4142135624. Provisional obs O = 19.53 → x = 4.4192759588, z = −3.5833039341, CRPS = 4.2697908433, QS7 = 3.9188703826 (sqrt units). Tests MUST reproduce these to 1e-6. This example does **not** use any CSU range.
7.3.7 Tier 2 is never a headline and is always labelled "derived from point/range forecasts using a pre-registered conversion".

### 7.4 Reliability and sharpness (probabilistic entries only)
- Coverage of the central 50% and 90% intervals (empirical vs nominal), with binomial 95% CIs (Wilson).
- PIT values `Φ((x−μ)/σ)`, or interpolated from quantiles, shown as a histogram with 5 bins.
- Tercile reliability: pooled over years, 3 probability bins `[0,0.2), [0.2,0.5), [0.5,1]`, with counts shown.
- Sharpness: mean width of the 90% interval on the sqrt scale.
- With n = 20 for the CSU April ACE comparison, and n ≤ 34 for Track H baselines, these are descriptive only. No test statistic is headlined.

### 7.5 Uncertainty: paired moving-block bootstrap
7.5.1 The bootstrap is applied to **paired loss differences** `d(y) = L_f(y) − L_r(y)` on the common years S_fr (both present), ordered by year.
7.5.2 Settings: block length `ℓ = 3` (sensitivity ℓ ∈ {1, 5}); `B = 10000`; RNG `numpy.random.default_rng(20270401)`; one generator per (comparison, metric), created in the sorted order of (f, r, metric) so results reproduce.
7.5.3 Resampling: draw `ceil(n/ℓ)` block starts uniformly from `{0, …, n−ℓ}` (non-circular), concatenate the blocks, and truncate to n. Apply the same year indices to f and r (paired).
7.5.4 Statistics per replicate: `mean(d*)`, and for skill scores `1 − ΣL_f*/ΣL_r*`.
7.5.5 CI: percentile 2.5% and 97.5% of the B replicates. Report the point estimate, the CI and n.
7.5.6 Gaps: if a forecaster lacks some years, use only S_fr. Never impute.

### 7.6 Minimum sample
An entrant appears in a multi-year ranking only with n ≥ 10 Group A seasons in that track. Otherwise it is listed as "insufficient record" with per-year scores.

### 7.7 Sensitivity analyses (pre-registered; all reported, none replace the headline)
1. Without 2026.
2. Without the top-3 errors: for each forecaster, drop the 3 seasons with the largest `L_f(y)` and recompute against climatology on the same reduced years.
3. Leave-one-year-out: range of SS_MAE,g.
4. log transform [D-6].
5. CLIM_R10 as the reference.
6. ACE with STATUS_SET = {TS, HU} [D-1].
7. Block length 1 and 5.
8. Oldest available HURDAT2 vintage (§3.1.5).
9. Per-epoch, split at each method-change flag (§3.3.4).
10. 2026 from HURDAT2 vs provisional (once available).
11. Season assignment `record_year` instead of `storm_id` (A-2). Labelled sensitivity only. This changes only 1954, 1955, 2005 and 2006 on the candidate vintage; within the 1993–2026 headline window it changes 2005 and 2006.
12. **CSU April 2016 issued column (labelled sensitivity).** The headline uses the printed total including pre-season Hurricane Alex, ACE 93, under §2.1.9. This sensitivity instead scores CSU April 2016 on the issued April column ACE of **90**, leaving the rest of the 2007–2026 window unchanged. The table MUST be labelled "sensitivity: CSU 2016 issued April column (90), not total including Alex (93)".

### 7.8 Ranking rule
7.8.1 For each pair (f, g) in the same group and track, f **beats** g if the 95% CI of `mean(L_f − L_g)` on S_fg (primary loss) lies entirely below 0.
7.8.2 Displayed rank of f = `1 + #{g : g beats f}`. Ties are allowed, and many are expected.
7.8.3 Entries are sorted by displayed rank, then by point SS_MAE,g. Sorting within a tie is cosmetic and the page MUST say so.
7.8.4 "Skilful vs climatology" may be claimed only if the 95% CI of `mean(L_f − L_c)` lies entirely below 0. "Skilful vs climatology" is not the same as `beats_best_baseline` (§7.10).

### 7.9 Small-sample disclaimer (verbatim on every leaderboard view, and on the primary CSU comparison)
> "The headline CSU April ACE comparison uses 20 seasons (2007–2026). Reconstructed baselines use at most 34. Seasonal activity varies hugely from year to year, and one unusual season (such as the record-quiet 2026, scored here from provisional data) can move the results a lot. With a sample this small the uncertainty ranges will be wide. Rankings shown as tied are statistically indistinguishable at the 95% level. Most differences between forecasters are not meaningful. This scorecard measures basin-wide activity, not landfalls or losses."

### 7.10 Skill vs the strongest baseline (additive; primary metric unchanged)
Every leaderboard entry MUST also display skill against the **strongest baseline** over the **same** scored window *S*, and a boolean `beats_best_baseline`.
```
B*(S) = argmax_{b ∈ B} SS_MAE,g(b, S)
        (equivalently: argmin_b MAE_g(b, S))
B     = {CLIM_EXP, CLIM_R10, PERS, regression} that have a point forecast for every year in S
SS_vs_best(f, S) = 1 − Σ_{y∈S} L_f(y) / Σ_{y∈S} L_{B*}(y)
beats_best_baseline(f, S) = true  iff the 95% percentile CI of mean(L_f − L_{B*})
                            over S, from the §7.5 bootstrap, lies entirely below 0
```
Tie-break for B*: lower MAE (already implied), then lexicographic id order `clim-r10`, `regression`, `persistence`, `clim-exp`.
Display, for every entry: the id of B*(S), SS_vs_best, the CI on the loss difference, and `beats_best_baseline`. If f is itself B*, SS_vs_best is 0 and `beats_best_baseline` is false.
The **primary metric remains SS_MAE,g vs CLIM_EXP** (§7.1). This section does not change that, and does not change rankings under §7.8 (rankings stay pairwise on primary loss). B*(S) is re-derived mechanically for each window; it is not hard-coded. On the Track H 1993–2025 window measured in the data build, CLIM_R10 was strongest (see changelog E.3). That observation is why this display was added, and is **not** a reason to change the primary reference.

---

## 8. 2027 pre-registration ledger

### 8.1 What is locked
At or before lock: protocol v1.0.0, `config/protocol.yaml`, `data/manifest.yaml`, the scoring-code commit, and the 2027 entries of `ours-*` and all `baseline-*` forecasters. External forecasters' entries are added when they are published (archive records, `track: "R"`), timestamped independently (§8.5).

### 8.2 Entry schema (JSON Schema, draft 2020-12)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "scorecard/ledger-entry/1.0.0",
  "type": "object",
  "required": ["schema_version","entry_id","protocol_version","track","group","season",
               "forecaster","model","issue_time_utc","information_cutoff_utc",
               "targets","provenance","derived","prev_entry_sha256"],
  "additionalProperties": false,
  "properties": {
    "schema_version": {"const": "1.0.0"},
    "entry_id": {"type": "string", "pattern": "^[a-z0-9-]+_[0-9]{4}_[AB]_[0-9]{8}T[0-9]{6}Z$"},
    "protocol_version": {"type": "string"},
    "track": {"enum": ["R", "H"]},
    "group": {"enum": ["A", "B", null]},
    "season": {"type": "integer", "minimum": 1993},
    "forecaster": {
      "type": "object", "required": ["id","name","kind"], "additionalProperties": false,
      "properties": {
        "id": {"type": "string", "pattern": "^[a-z0-9-]+$"},
        "name": {"type": "string"},
        "kind": {"enum": ["external", "ours", "baseline", "benchmark"]}
      }
    },
    "model": {
      "type": "object", "required": ["name","version"], "additionalProperties": false,
      "properties": {
        "name": {"type": "string"},
        "version": {"type": "string"},
        "code_repo_url": {"type": ["string","null"]},
        "code_commit_sha": {"type": ["string","null"], "pattern": "^[0-9a-f]{40}$"},
        "method_change_flags": {"type": "array", "items": {"type": "string"}},
        "in_sample": {"type": "boolean", "default": false}
      }
    },
    "issue_time_utc": {"type": "string", "format": "date-time"},
    "issue_time_precision": {"enum": ["second", "day"], "default": "second"},
    "information_cutoff_utc": {"type": "string", "format": "date-time"},
    "targets": {
      "type": "object", "required": ["ace"], "additionalProperties": false,
      "properties": {
        "ace":     {"$ref": "#/$defs/continuous"},
        "ns":      {"$ref": "#/$defs/count"},
        "h":       {"$ref": "#/$defs/count"},
        "mh":      {"$ref": "#/$defs/count"},
        "ace_ga":  {"$ref": "#/$defs/continuous"},
        "ace_hisp":{"$ref": "#/$defs/continuous"},
        "cond_nino34_aso":  {"$ref": "#/$defs/continuous"},
        "cond_rnino34_aso": {"$ref": "#/$defs/continuous"},
        "cond_mdr_sst_aso": {"$ref": "#/$defs/continuous"},
        "cond_mdr_shear_aso": {"$ref": "#/$defs/continuous"},
        "cond_nino34_as":  {"$ref": "#/$defs/continuous"},
        "cond_rnino34_as": {"$ref": "#/$defs/continuous"},
        "cond_mdr_sst_as": {"$ref": "#/$defs/continuous"},
        "cond_mdr_shear_as": {"$ref": "#/$defs/continuous"}
      }
    },
    "provenance": {
      "type": "object", "additionalProperties": false,
      "required": ["source_url","archived_copy_sha256","wayback_url"],
      "properties": {
        "source_url": {"type": ["string","null"]},
        "archived_copy_path": {"type": ["string","null"]},
        "archived_copy_sha256": {"type": ["string","null"], "pattern": "^[0-9a-f]{64}$"},
        "wayback_url": {"type": "null"},
        "retrieved_at_utc": {"type": ["string","null"], "format": "date-time"},
        "transcribed_by": {"type": ["string","null"]},
        "verified_by": {"type": ["string","null"]},
        "human_verified_by": {"type": ["string","null"]},
        "transcription_notes": {"type": ["string","null"]},
        "noaa_median_ref": {"type": ["number","null"]}
      }
    },
    "derived": {"type": "boolean"},
    "prev_entry_sha256": {"type": ["string","null"], "pattern": "^[0-9a-f]{64}$"},
    "entry_sha256": {"type": "string", "pattern": "^[0-9a-f]{64}$"}
  },
  "$defs": {
    "continuous": {
      "type": "object", "additionalProperties": false,
      "properties": {
        "units": {"type": "string"},
        "point": {"type": ["number","null"]},
        "range": {"type": ["object","null"], "additionalProperties": false,
                  "properties": {"lo": {"type":"number"}, "hi": {"type":"number"},
                                 "coverage": {"type":"number", "exclusiveMinimum":0, "exclusiveMaximum":1},
                                 "as_percent_of": {"type": ["number","null"]}}},
        "quantiles": {"type": ["object","null"], "additionalProperties": false,
                      "required": ["q05","q10","q25","q50","q75","q90","q95"],
                      "properties": {"q05":{"type":"number"},"q10":{"type":"number"},"q25":{"type":"number"},
                                     "q50":{"type":"number"},"q75":{"type":"number"},"q90":{"type":"number"},
                                     "q95":{"type":"number"}}},
        "tercile_probs": {"type": ["object","null"], "additionalProperties": false,
                          "required": ["below","near","above"],
                          "properties": {"below":{"type":"number","minimum":0,"maximum":1},
                                         "near":{"type":"number","minimum":0,"maximum":1},
                                         "above":{"type":"number","minimum":0,"maximum":1}}},
        "tercile_threshold_rule": {"enum": ["prior-years-1951", "issuer-stated", null]}
      }
    },
    "count": {
      "type": "object", "additionalProperties": false,
      "properties": {"point": {"type": ["integer","number","null"]},
                     "range": {"type": ["object","null"]}}
    }
  }
}
```
**Validation rules beyond the schema (MUST be tested):**
- V-1: quantiles strictly non-decreasing, q05 ≤ … ≤ q95. ACE quantiles ≥ 0.
- V-2: `|below + near + above − 1| ≤ 0.005`. Renormalise only if the issuer's figures sum to 0.99–1.01 because of rounding, and log a note.
- V-3: `ours-*` and `baseline-*` 2027 entries MUST have `ace.quantiles` and `ace.tercile_probs` (with `tercile_threshold_rule: "prior-years-1951"`), `code_commit_sha`, `track: "R"`, `group: "A"`, and `information_cutoff_utc ≤ 2027-04-01T00:00:00Z`.
- V-4: `units` for ACE is `"1e4 kt^2"`. Conditions units are `"degC"` or `"m s-1"`.
- V-6: `kind: "benchmark"` entries are produced by our code from archived benchmark files; they MUST carry `provenance.archived_copy_sha256` of the source file and `model.version` = system name + initialisation date.
- V-5: `entry_id = {forecaster.id}_{season}_{group}_{issue_time as YYYYMMDDTHHMMSSZ}`.
- V-7: `provenance.wayback_url` MUST be JSON `null` (§3.7). A non-null value fails validation.
- V-8: if `provenance.verified_by` names an automated check, the string MUST include `(automated)` (§3.6 A-5).


### 8.3 Hashing
8.3.1 Canonical JSON: **RFC 8785 JSON Canonicalization Scheme** (https://www.rfc-editor.org/rfc/rfc8785, verified), UTF-8.
8.3.2 `entry_sha256 = SHA-256( JCS( entry without the "entry_sha256" key ) )`, lowercase hex.
8.3.3 Chain: `prev_entry_sha256` = `entry_sha256` of the previous line in `ledger/2027/ledger.jsonl` (`null` for the first). Each line of `ledger.jsonl` is the JCS form of one complete entry. The file is append-only, and the scorer MUST verify the whole chain before scoring.

### 8.4 Git commit and OpenTimestamps
8.4.1 Commit the entries, protocol hashes, `source_hashes.csv`, and `LOCK.txt` to the **public ledger repository** (§3.7): a separate GitHub repo on Dom's account, ledger only. Repo URL: TODO (TV-9). Do not use Internet Archive snapshots as supporting evidence.
8.4.2 Run `ots stamp` (OpenTimestamps client: https://github.com/opentimestamps/opentimestamps-client, verified; project site https://opentimestamps.org/, verified) on: `ledger/2027/ledger.jsonl`, `ledger/protocol-hashes.jsonl`, `ledger/source_hashes.csv`, and a file `LOCK.txt` containing the git commit SHA and the SHA-256 values of all locked files. Commit the `.ots` files to the same ledger repo.
8.4.3 **Timing rule:** stamping MUST be done by **2027-03-30T00:00:00Z** so the Bitcoin attestation (`ots upgrade` / `ots verify`) can confirm a block time ≤ the lock instant. An entry counts as pre-registered only if `ots verify` shows an attested time ≤ 2027-04-01T00:00:00Z. Supporting evidence is the public ledger-repo commit and the OpenTimestamps attestation only.
8.4.4 Once stamped, an entry may never be edited. A correction is a new entry with `model.version` bumped, and only entries attested before the lock count as pre-registered.

### 8.5 Independent archiving of external releases
8.5.1 On each release day, within 24 h of publication, for every external forecast in scope: download the original file(s) to the local archive; record SHA-256 in the §3.6 record and in `source_hashes.csv`; commit the hash register (and the record) to the public ledger repo; `ots stamp`. `wayback_url` MUST be null (§3.7). No Internet Archive submission is made.
8.5.2 Calendar (CSU dates from CSU 2026-11.pdf, verified):
  - **CSU qualitative 2027 discussion: Thu 2026-12-10** (upcoming; announced in CSU 2026-11.pdf). Archive it (qualitative, not scored).
  - TSR December/April 2027 forecasts: dates TODO-VERIFY.
  - **CSU first full 2027 outlook: Thu 2027-04-08** (Group A; confirmed in CSU 2026-11.pdf; the lock is 7 days earlier).
  - NOAA 2027 May outlook: date TODO-VERIFY (Group B).
  - CSU June 2027 update: date to be announced in CSU's April 2027 forecast (Group B if in window).

---

## 9. Plug-in slot: our ocean model and the conditions-track benchmark

### 9.1 Submission rules
9.1.1 Our model enters as forecaster `ours-<modelname>`, `kind: "ours"`. It MUST submit through the same ledger (§8) under the same rules and gets no special treatment. Hindcasts go to Track H, the 2027 forecast to Track R.
9.1.2 Hurricane track: it submits ACE quantiles and tercile probabilities, and optionally counts and Greater Antilles / Hispaniola ACE.
9.1.3 Conditions track: it submits C1, C1r, C2, C3 (ASO, §2.4) and the secondary Aug–Sep variants C1-AS, C1r-AS, C2-AS, C3-AS, each as the seven quantiles of §8.2.
9.1.4 Leave-future-out training is required (§6.4). Training data and cutoff are declared in `model.version` metadata.

### 9.2 Scoring against baselines
For each conditions target, MAE and QS7 skill (§7.3.5) against: (a) prior-years-only climatology of that variable (rule 9.2.1); (b) persistence of the latest complete monthly anomaly before `T_c`; (c) the dynamical benchmarks of §9.3.
9.2.1 Climatology for conditions variables = mean of the verifying values over `1981..Y−1` (prior years only), computed from the same verifying dataset (ERSSTv5 for C1/C2, ERA5 for C3). Start year 1981 is fixed now.
9.2.2 Conditions scores are never combined with hurricane scores (§2.4.2). Group A cutoff `T_c = Y-04-01T00:00Z` applies.

### 9.3 Dynamical benchmark systems (D-8)
| ID | System | Role | Notes |
|---|---|---|---|
| BM-NMME | NMME multi-model ensemble and its single models, **March initialisation** | Primary benchmark for C1, C1r, C2 | SST variable `tmpsfc` (CPC NMME3 manual §1.2). The CPC variable list has **no 200/850 hPa winds**, so NMME is **not** used for C3 unless winds are found in the archive (TODO-VERIFY TV-7). Hindcast climatology period 1991–2020, per the CPC manual. |
| BM-SEAS6 | ECMWF SEAS6, **latest run with a public release before 2027-04-01T00:00Z** (likely 16 March init; SEAS6 initialises on the 1st and 16th) | Primary benchmark for C1, C1r, C2, C3 | Eligible only under rules 9.4 and 9.5. |
| BM-C3S | C3S non-ECMWF systems (for example UK Met Office, Météo-France, DWD, CMCC, NCEP, JMA, ECCC) | Optional secondary benchmark, mainly for C3 | System list and ASO coverage: TODO-VERIFY TV-6. |
| BM-SEAS5-H | ECMWF SEAS5 hindcasts and past real-time runs | **Historical benchmarking only**, Track H, labelled | SEAS5 is retired after January 2027 and its 1 March run covers March–September, so it cannot give ASO. It MAY be used for Aug–Sep (AS) variants from the March start, or for the quarterly 13-month "extended" runs (for example the February start) if those are available in the hindcast archive (TODO-VERIFY TV-6). |
| BM-ADV | Any April-1 initialisation (NMME, SEAS6, C3S) | **"Information-advantaged reference"** | Shown only in a separate, labelled table or row group. Never ranked against Group A entries. |

### 9.4 Coverage (ASO-eligibility) rule
9.4.1 A benchmark run is **ASO-eligible** iff its output contains monthly-mean fields for **August, September and October** of the target year (for C3, also u and v at 200 and 850 hPa for those months).
9.4.2 ASO-eligible runs are scored on the ASO targets. Runs that reach August and September but not the whole of October are scored on the **AS** targets (Aug–Sep mean) and labelled "AS only". Runs that do not reach September are not scored.
9.4.3 A comparison table only contains forecasters scored on the same season definition (all ASO or all AS). Our model submits both, so it can be compared on either.
9.4.4 Known concern (derived from the sources in §9.5): a 7-month run started 1 March ends 30 September, and a 7-month run started 16 March ends about 16 October. Such runs do not cover October. SEAS6 "annual-range" runs (13 months, monthly) would cover ASO. The CPC NMME public files seen on 2026-12-06 list six target months per initialisation. So the March NMME and SEAS6 runs may only qualify for the **AS** variant. This is why AS targets exist (§2.4.3). The actual range of each run MUST be checked from the downloaded file and recorded in `benchmarks/<id>/run-manifest.yaml`.

### 9.5 Verified release facts (checked 2026-12-06; sources are public pages)
| Item | Finding | Source |
|---|---|---|
| C3S real-time data release | **ECMWF contribution: 6th of each month, 12:00 UTC. All other systems: 10th, 12:00 UTC.** Graphical products: 10th, 12:00 UTC. Forecasts cover "at least six months". | https://climate.copernicus.eu/seasonal-forecasts ; https://confluence.ecmwf.int/pages/viewpage.action?pageId=554162256 ; ECMWF forum reply of 5 Jan 2026: https://forum.ecmwf.int/t/ecmwf-seasonal-forecasts-init-2026-01-are-not-on-cds/14574 |
| C3S hindcasts | Published at least one month before the real-time forecast they are relevant for. Hindcast period "1993-2016*" for the systems shown in the training slide. | https://climate.copernicus.eu/sites/default/files/custom-uploads/ClimSA-training/20250613_EduardoPenabad_ClimSAtraining.pdf |
| C3S nominal start dates | Some systems' "March" nominal start contains members initialised in February (for example NCEP uses 10, 15, 20, 25 Feb). The nominal date is not the true initialisation date. | https://confluence.ecmwf.int/pages/viewpage.action?pageId=554162256 |
| NMME real-time lag | CPC pipeline ingests model data on days 1–7 (ECMWF component days 6–7) and runs the monthly driver on the **7th at 08:00 UTC**. CPC FTP file listing for 2026 shows posting on 8 Apr, 7 May, 11 Jun, 8 Jul, 7 Aug, 7 Oct and 8 Nov (listing time zone not stated). Expected March 2027 availability ≈ 7–11 March 2027 *(derived)*. | https://ftp.cpc.ncep.noaa.gov/CPC/ID/NMME3/USER_MANUAL.html ; https://ftp.cpc.ncep.noaa.gov/International/nmme/monthly_nmme_forecast_in_cpt_format/ |
| NMME members and variables | CanESM5, CFSv2, GEM5.2_NEMO, NASA_GEOS5v2, NCAR_CCSM4, NCAR_CESM1, ECMWF (25 members), SFS beta, GFDL_SPEAR (optional). Variables: tmp2m, prate, tmpsfc (SST), tmax, tmin, z200. Climatology 1991–2020. | CPC NMME3 manual §1.1–1.3 (URL above) |
| SEAS6 design | 101 real-time members; initialised on the **1st and 16th** of each month; seasonal range hindcasts 33 members twice monthly, 1993–2025; annual-range runs monthly (33 members, 13 months; 24 months in May and November); new MARS streams `sfmd`/`shmd`; all output GRIB2. | https://events.ecmwf.int/event/524/contributions/6606/attachments/3864/6606/How%20big%20will%20the%20El%20Nino%20this%20year%20be.pdf |
| SEAS6 operational status | **Not confirmed operational.** ECMWF slides: re-forecasts from Q3 2026, real-time production and a parallel run from Q4 2026, "declaration of operational status TBC", "switch off SEAS5 TBC". A second ECMWF deck says first SEAS6 forecast targeted late Q3 2026, operational declaration expected Q4 2026, and **final SEAS5 forecast in January 2027**. I found no public confirmation, as of 2026-12-06, that SEAS6 is operational or served on C3S. | same Stockdale deck; https://events.ecmwf.int/event/524/contributions/6111/attachments/3689/6234/UEF2026_ECMWF%20updates.pdf |
| SEAS6 public release lag | **Not found.** No page states when SEAS6 real-time data become public (C3S, MARS or ECMWF open data). | TODO-VERIFY TV-6 |
| SEAS5 extended range | SEAS5 products extend to 13 months once per quarter (production from February 2026). | https://forum.ecmwf.int/t/seas5-extended-installation-and-delivery-options/14635 |

### 9.6 Benchmark selection rule and fallbacks (D-8)
9.6.1 A run counts as **publicly released before lock** only if it satisfies the §3.7.3 bundle: a local copy, SHA-256 in `source_hashes.csv` and in `benchmarks/<id>/run-manifest.yaml`, a commit of that hash to the public ledger repo, and an OpenTimestamps attestation, with `retrieved_at_utc` and the attested commit time both ≤ `2027-04-01T00:00:00Z`. A Wayback snapshot is not evidence and MUST NOT be required or stored (except as a permanently null `wayback_url`). A provider FTP "Last modified" value MAY be recorded as supporting detail; it is not sufficient on its own.
9.6.2 **BM-NMME:** use the run initialised 1 March 2027 (the March IC). Download it as soon as available. It MUST satisfy §9.6.1 before the lock, or it is dropped from the real-time (Track R) benchmark.
9.6.3 **BM-SEAS6:** choose the run with the **latest initialisation time** among SEAS6 runs that satisfy 9.6.1 and 9.4. If the 16 March run has no §3.7.3 evidence before the lock, use the 1 March run if it does. If no SEAS6 run qualifies, BM-SEAS6 is reported as "not available at lock" and **not substituted** by SEAS5.
9.6.4 SEAS6 hindcasts (1993–2025) are Track H. They only become benchmark material when published. Before then, historical benchmarking uses BM-SEAS5-H, with the caveats in 9.8.
9.6.5 If a benchmark is skipped under 9.6.2–9.6.3, the skip and its reason are written to the public changelog and shown on the page.
9.6.6 April-1 initialisations (BM-ADV) are fetched after the lock and shown as "information-advantaged reference" only.

### 9.7 MDR shear benchmark: skill computed by us
Dynamical systems do not publish ASO MDR shear skill. We compute it ourselves, the same way for every system and for our own model's hindcasts.
Inputs: monthly-mean `u` and `v` at 200 and 850 hPa for Aug, Sep, Oct, per ensemble member, per hindcast year `y`; verification = ERA5 monthly means (§2.4 C3, final ERA5). Use the AS variant (Aug, Sep) when a system is not ASO-eligible (§9.4).
1. **Shear per member.** For each member m and month k: area-mean under the §2.5 rule (half-open MDR box [D-3], cell centre inside, `cos(lat)` weights, no partial-cell area weighting; ocean and land both counted) of `du = u200 − u850` and `dv = v200 − v850`. Seasonal mean: `DU_m(y) = mean_k du`, `DV_m(y) = mean_k dv`. `S_m(y) = sqrt(DU_m² + DV_m²)` (m/s). Same for ERA5 → `O(y)`.
2. **Ensemble mean** `E(y) = (1/M) Σ_m S_m(y)`.
3. **Anomalies with leave-one-year-out climatology.** `Ec(y) = E(y) − mean_{k≠y} E(k)`, `Oc(y) = O(y) − mean_{k≠y} O(k)`, `S'_m(y) = S_m(y) − mean_{k≠y} E(k)` (the member anomalies use the same model climatology). The years used are the common hindcast years of the system with ERA5 (for SEAS6: 1993–2025).
4. **Anomaly correlation:** `ACC = Pearson(Ec(y), Oc(y))` over the common years. CI: paired moving-block bootstrap on the (Ec, Oc) pairs, block length 3, B=10000, seed 20270401 (§7.5 settings), percentile 95% CI.
5. **Fair ensemble CRPS** per year, in the anomaly space: `CRPS_f(y) = (1/M) Σ_m |S'_m(y) − Oc(y)| − (1/(2M(M−1))) Σ_{i≠j} |S'_i(y) − S'_j(y)|`. Skill reference: the leave-one-year-out observed climatology ensemble `{Oc_k(y) : k ≠ y}` where `Oc_k(y) = O(k) − mean_{j≠y} O(j)`, scored with the same formula (M = n−1). `CRPSS = 1 − Σ_y CRPS_f(y) / Σ_y CRPS_clim(y)`. CRPSS CI by the same block bootstrap.
6. Report ACC, CRPS, CRPSS, n, number of members, system, init date, season definition (ASO or AS), and the ERA5 version/vintage class.
7. The same function is applied to our model's leave-future-out hindcasts, with one change: our model's climatology uses prior years only (`1981..y−1`, §9.2.1) for the headline. The leave-one-year-out result for our model is reported as a labelled sensitivity so that the dynamical benchmark and our model are compared on both climatology rules.
8. Disclosure printed with every shear table: leave-one-year-out climatology uses years after `y`, so dynamical-benchmark scores are mildly optimistic compared with a real-time forecast. Analogous ACC/CRPS for C1, C1r, C2 use the same steps with the corresponding verifying value from §2.4 and the system's SST output (`tmpsfc` for NMME).

### 9.8 Historical benchmarking with SEAS5 (caveats)
9.8.1 SEAS5 hindcasts and past real-time runs MAY be used for Track H historical benchmarks of C1, C1r, C2, C3 under the §9.4 coverage rule. In practice from a 1 March start they reach September only, so they are "AS only".
9.8.2 Caveats printed with every SEAS5 row: (1) SEAS5 is retired after January 2027 (ECMWF slides, §9.5), so it will have no 2027 entry; (2) hindcast years (1993–2016 in the C3S archive, per the C3S training slide) and real-time years (2017 on) differ in ensemble size and in how initial conditions were produced; (3) hindcast skill is not real-time skill.
9.8.3 SEAS5 historical rows are never mixed into a ranking with BM-NMME or BM-SEAS6 rows for 2027.

### 9.9 Interpretation rule
Conditions skill MUST NOT be presented as hurricane skill. The page states that better ASO conditions forecasts do not guarantee better ACE forecasts.

---

## 10. Known limitations (MUST be on the page)
10.1 **Basin ACE is not landfall or loss.** NOAA says its outlook is not a landfall forecast. 2026 had one hurricane (Isaias) and it made US landfall (audit §2). Insurers and parametric buyers (for example CCRIF) need exposure-relevant metrics. The Greater Antilles ACE is only a first, exploratory step, and Haiti alone sees too few hurricanes per year to score. How CCRIF defines its triggers: not verified.
10.2 **Small sample:** the primary CSU April ACE comparison is **n=20** (2007–2026), not 31. Track H baselines use 1993–2026 (n≤34, with 2026 provisional). The series is autocorrelated and heavy-tailed. Uncertainty ranges will be wide. Most rank gaps will not be significant (§7.8).
10.3 **Observation revisions:** HURDAT2 is revised over time and 2026 is provisional (§3.2). Scores are tied to a pinned vintage.
10.4 **Reanalysis and SST vintages:** hindcast predictors use modern data versions (exceptions E-1 to E-4). Track H is therefore optimistic relative to real time.
10.5 **Unequal information:** Group A entries span about 15 days of information. CSU's April 8 release has about a week more data than our April 1 entries. This is disclosed, not corrected.
10.6 **Derived distributions:** Tier 2 converts point forecasts and ranges with an assumption the issuer did not make.
10.7 **Method changes:** issuers changed methods (CSU 2019, CSU 2026, NOAA 2026), so long-run averages mix different systems.
10.8 **Regression baseline ≠ NOAA's model** (§6.3.6).
10.9 **The expanding 1951-onward mean is a relatively weak reference.** Activity has been higher since about 1995, and on the Track H 1993–2025 window the running 10-year mean beat it (changelog E.3). The primary reference is nonetheless kept as pre-registered. Skill vs the strongest baseline is shown alongside (§7.10).

---

## Appendix A. `config/protocol.yaml` defaults (to be locked)
```yaml
protocol_version: "1.0.0"
lock_instant_utc: "2027-04-01T00:00:00Z"
spec_version: "0.2.3"
ace:
  status_set: ["TS", "SS", "HU"]          # D-1
  synoptic_hours: ["0000", "0600", "1200", "1800"]
  min_wind_kt: 34
  scale: 1.0e-4
  season_assignment: storm_id             # A-2; allowed: storm_id | record_year (sensitivity only)
counts: {mh_min_wind_kt: 96}
regions:                                  # A-1: all boxes half-open [min, max)
  greater_antilles: {lat: [16.0, 24.0], lon: [-86.0, -64.0]}   # D-2
  hispaniola:       {lat: [17.0, 21.0], lon: [-75.0, -68.0]}
  mdr:              {lat: [10.0, 20.0], lon: [-85.0, -20.0]}   # D-3
  nino34:           {lat: [-5.0, 5.0],  lon: [-170.0, -120.0]}
  interval: half_open                     # [min, max) in lat and lon
  grid_membership: cell_centre            # no partial-cell area weighting
  spatial_weights: cos_lat
provisional:
  atcf_include: numbered_storms_only      # A-3; skip bal9x invest decks
  atcf_invest_numbers: [90, 91, 92, 93, 94, 95, 96, 97, 98, 99]
  ace_2026: 19.53                         # as built, commit 605e15a
conditions: {season_months: [8, 9, 10], season_months_secondary_as: [8, 9], anomaly_base: [1991, 2020], shear_levels_hpa: [200, 850], climatology_start_year: 1981}
groups:
  A: {start: "04-01T00:00:00Z", end: "04-16T00:00:00Z", cutoff: "04-01T00:00:00Z"}
  B: {start: "05-15T00:00:00Z", end: "06-16T00:00:00Z", cutoff: "06-01T00:00:00Z"}
baselines:
  climatology_primary: {type: expanding_mean, start_year: 1951}    # D-4
  climatology_sensitivity: {type: running_mean, window: 10, point_only: true, tiers: [1]}   # ruling 7
  persistence: {lag: 1}
  regression: {predictors: [nino34_JF, mdr_sst_JF], dataset: ERSSTv5, transform: sqrt, train_start: 1951}  # D-5
  no_in_season_ace: true                                                   # ruling 2
monthly_publication_lag_days: 8
archive:
  issue_time: midnight_utc_of_pdf_printed_date                             # rulings 6, 9
  listing_date: secondary
  date_mismatch_must_flag:
    "2009-04": listing_vs_pdf      # listing 2009-04-07 vs PDF 2009-04-09
    "2015-04": listing_vs_pdf      # listing 2015-04-04 vs PDF 2015-04-09
    "2017-06": june_pdf_april_date # listing == issue 2017-06-01; PDF prints April as 2017-04-14 vs April PDF 2017-04-06
    "2024-06": june_pdf_april_date # listing == issue 2024-06-11; PDF prints April as 2024-04-13 vs April PDF 2024-04-04
  wayback_url: must_be_null
  no_internet_archive: true
  verified_by_automated_suffix: "(automated)"
  human_verified_by_nullable: true
  hash_register: archive/track-r/source_hashes.csv
  timestamp_anchor: public_ledger_github_repo_ots
scoring:
  verifying_series: storm_id                                               # ruling 1
  primary: {metric: mae_skill, transform: sqrt, reference: climatology_primary, group: A}   # D-6
  primary_csu_comparison: {issuer: CSU, group: A, target: ace, years: [2007, 2026], n: 20, include_2026_provisional: true}
  terciles: {rule: prior-years-1951}                                                       # D-7
  tier1_range_only_point: midpoint                                         # ruling 5
  coverage_range: midpoint                                                 # ruling 5; e.g. 0.60-0.70 -> 0.65
  coverage_per_variable: true                                              # v0.2.3; missing coverage => Tier 1 only
  noaa_missing_median: {method: hurdat2_median_over_stated_base, flag: derived_median}  # ruling 4
  csu_2016_sensitivity: {headline_ace: 93, issued_april_column_ace: 90}
  tier2: {range_coverage_default: 0.70, quantile_levels: [0.05,0.10,0.25,0.50,0.75,0.90,0.95],
          point_only: {sigma: expanding_rmse_sqrt, min_prior_years: 5, fallback: climatological_sd_sqrt}}
  bootstrap: {type: moving_block, block_length: 3, block_length_sensitivity: [1, 5], B: 10000, seed: 20270401, ci: [0.025, 0.975]}
  min_seasons_for_ranking: 10
  strongest_baseline: {metric: primary, window: same_as_entry, beats_flag: ci95_excludes_zero}
hindcast_years: [1993, 2026]
conditions_benchmark:                                           # D-8 (revised)
  primary: [BM-NMME-March-IC, BM-SEAS6-latest-public-before-lock]
  historical_only: [BM-SEAS5-H]
  information_advantaged_reference: [april-1-inits]
  release_evidence_required_before: "2027-04-01T00:00:00Z"
  coverage_rule: aso_else_as_else_not_scored
  shear_skill: {acc: pearson, crps: fair_ensemble, climatology: leave_one_year_out, verification: ERA5_final}
impact:                                                         # Appendix D, non-scored
  damaging_percentile: 0.75
  label_thresholds: {calm_lt: 0.20, dangerous_ge: 0.40}
  logistic: {C: 1.0, gauss_hermite_nodes: 32}
```

## Appendix B. Required automated tests (minimum)
1. ACE fixtures (§2.1.8) reproduced to ±0.0001 on the candidate vintage under `storm_id` (2005 = 250.1275, 2025 = 130.7725).
2. Synoptic-only filter: an injected 1530 UTC `L` record changes counts if eligible, but never ACE.
3. Status filter: an `EX` record at 80 kt contributes 0.
4. Manifest hash mismatch → hard failure.
5. Leakage perturbation test (§6.5.5) for every Track H forecaster and year.
6. Baseline refit uses only t < Y (assert the max training year = Y−1).
7. Tier 2 worked example (§7.3.6) reproduced to 1e-6. Point-only σ: expanding prior-season RMSE on the sqrt scale when N_prior ≥ 5; otherwise the prior-years climatological SD of sqrt(ACE). The retired 49–141 CSU range MUST NOT appear in any test fixture.
8. Bootstrap determinism: same seed → identical CIs. Block resampling indices are paired.
9. Ledger: JCS hash reproducible; chain verification fails on any byte edit; schema and V-1 to V-5 enforced.
10. No result file mixes `track` values. No ranking mixes `group` values.
11. (T-11) Scoring package does not import `impact` (Appendix D.6).
12. (T-12) Impact label is deterministic and monotone in `q50` (Appendix D.6).
13. (T-13) Impact label boundary cases (Appendix D.6).
14. (T-14) Shear benchmark: on synthetic data where the ensemble mean equals the observations, ACC = 1 and fair CRPS ≤ climatology CRPS; leave-one-year-out anomalies sum to zero over years.
15. (T-15) Coverage rule: a run lacking October is routed to AS, a run lacking September is rejected (§9.4).
16. (T-16) Benchmark selection: given mock run manifests, the latest-init run whose §3.7.3 evidence (local copy, SHA-256 in `source_hashes.csv` and the manifest, ledger-repo commit, OpenTimestamps attestation ≤ lock) is complete is chosen; a Wayback URL is ignored and is not evidence; with no such evidence the benchmark is reported "not available at lock" (§9.6).
17. (T-17, A-2) Season assignment: `storm_id` vs `record_year` differ only in 1954, 1955, 2005 and 2006 on the candidate vintage, with the exact values in §2.1.8. Default is `storm_id`. A post-31-Dec record of Alice (1955-01-01, HU, 70 kt) counts toward 1954 under `storm_id` and toward 1955 under `record_year`.
18. (T-18, A-1) Half-open boxes: a point or cell centre at `lat = lat_max` or `lon = lon_max` is outside; a centre at `lat = lat_min` or `lon = lon_min` is inside. A cell whose centre is inside and a corner is outside is counted in full (weight `cos(lat_centre)` only; no partial-area factor).
19. (T-19, A-3) Provisional ACE: invest b-decks `bal9x` are skipped; a numbered-storm record with typ `TD` or `EX` at ≥34 kt contributes 0; only TS/SS/HU at 00/06/12/18 UTC count. With the pinned 2026 b-deck files, ACE = 19.53 ± 0.005.
20. (T-20, ruling 1) Scoring uses `storm_id` truth only. A mock CSU "observed" column of 245.33 for 2005 is ignored; the loss uses 250.1275. `record_year` appears only in the labelled sensitivity.
21. (T-21, ruling 2) Full-season target includes pre-season storms. A baseline for year Y (Group A or B) does not ingest any season-Y ACE with valid time before the issue date or cutoff (a May Y storm is in O_Y but not in the June baseline's inputs).
22. (T-22, ruling 3) No archive record, scorer input, or fixture contains a CSU 2026 ACE range of 49–141. CSU 2026 is scored as point-only under §7.3.3.
23. (T-23, ruling 4) When `noaa_median_ref` is missing, the fallback is the HURDAT2 `storm_id` median over NOAA's stated base period and `derived_median` is true; the primary metric is unchanged.
24. (T-24, ruling 5) A coverage range 60–70% becomes coverage = 0.65. A range-only forecast with converted ACE range [Lo, Hi] has Tier 1 point (Lo+Hi)/2.
25. (T-25, §3.6 A-3) Archive records validate against §3.6. `date_mismatch` is true for all four named CSU cases, including the two where `listing_date == issue_date`: April 2009 and April 2015 have `date_flags: [listing_vs_pdf]`; June 2017 (`june_april_date_iso: 2017-04-14`) and June 2024 (`june_april_date_iso: 2024-04-13`) have `date_flags: [june_pdf_april_date]`. A definition that is only `listing_date != issue_date` MUST fail this test for the June cases.
26. (T-26, ruling 7) CLIM_R10 is absent from every Tier 2 table and has no derived distribution.
27. (T-27, ruling 8) The primary CSU ACE comparison window is 2007–2026 (n=20). April 1996–2005 records are not scored on ACE. The Track H 1993–2026 baseline table is a separate artefact and does not share a ranking with Track R CSU.
28. (T-28, §7.10) Over a fixture window where CLIM_R10 has the lowest primary MAE, B* is `clim-r10`. `beats_best_baseline` is true only when the 95% CI of mean(L_f − L_{B*}) lies entirely below 0. The primary metric of each entry remains SS_MAE,g vs CLIM_EXP.
29. (T-29, §3.7) `wayback_url` is present in the schema for compatibility, is a required field, and MUST be JSON `null`. A record or ledger entry with a missing or non-null `wayback_url` fails validation. No test or scorer path may require or fetch an Internet Archive snapshot.
30. (T-30, §3.3.3 / §7.3) Per-variable coverage: a fixture outlook with hurricane-range coverage 0.85, major-hurricane coverage 0.70, and no ACE coverage scores H and MH in Tier 2 with those coverages and scores ACE in Tier 1 only.
31. (T-31, §7.7 item 12) The CSU April 2016 labelled sensitivity uses point 90; the headline primary comparison uses 93. The other 19 seasons of 2007–2026 are unchanged in both tables.
32. (T-32, §3.6 A-5) An automated `verified_by` value without the label `(automated)` fails validation. `human_verified_by` is a separate field and may be null when `verified_by` is `chief-scientist-bot (automated)`.

## Appendix C. TODO-VERIFY register (remaining items)
Each item has a **fallback rule** so the data build can proceed. Do not hard-code the unverified value; resolve before lock and record the answer in `data/manifest.yaml`.

| ID | Item | Fallback if unresolved at lock |
|---|---|---|
| TV-1 | TSR public April-forecast archive: start year and stable URLs | TSR enters Track R only for years with an archived copy that has a verified issue date. |
| TV-2 | NOAA CPC May outlook archive: start year and URL pattern before 2025 | NOAA enters Track R only for years with a verified archived page. |
| TV-3 | NOAA category thresholds and `noaa_median_ref` as stated in each year's outlook | Skip the "NOAA own cutoffs" extra (§7.2.2) for that year. |
| TV-4 | CPC RONI construction method; CPC ONI anomaly base-period practice; data basis of `sstoi.indices` | Use file values as published; no recomputation of RONI. State base period 1991–2020 only for our own ERSSTv5 anomalies. |
| TV-5 | Exact file paths and APIs for ERSSTv5, OISST v2.1, ERA5 monthly pressure levels | Pin whatever files are used by SHA-256; no build proceeds without a manifest entry. |
| TV-6 | **SEAS6:** whether it is declared operational; real-time public release lag and channel (C3S, MARS, open data); whether the 16 March run can be retrieved, hashed, and committed to the ledger repo before lock; range (7-month vs annual-range) of each run. **C3S:** which systems and hindcast periods reach ASO from a March start. **SEAS5:** whether the 13-month quarterly runs are in the hindcast archive. | Rule 9.6 / §3.7.3: use only runs with local copy + hash + ledger-repo commit + OTS before the lock; if none, report BM-SEAS6 as "not available at lock" (no SEAS5 substitution); rule 9.4: AS-only scoring where October is missing. No Wayback evidence. |
| TV-7 | **NMME:** the number of target months and lead range in the files used for a March IC (CPC CPT-format files list six target months); whether u/v at 200/850 hPa exist in any NMME archive; hindcast/real-time archive availability. IRI Data Library now requires sign-in (checked 2026-12-06). | NMME is used for C1/C1r/C2 only (and AS if October is missing); the shear benchmark uses SEAS6/C3S only. |
| TV-8 | TSR and NOAA 2027 release dates; CSU June 2027 update date (announced in CSU's April 2027 forecast) | Archive on the day found; group by actual issue time (§4). |
| TV-9 | URL of the public GitHub ledger repo (separate repo on Dom's account, ledger only, §3.7) | Lock is blocked until the repo exists and `source_hashes.csv` has been committed and OpenTimestamps-stamped. |
| TV-10 | That CSU's statistical-dynamical change took effect with the April 2019 forecast (audit §4.1) | Keep flag `CSU-2019-SD` with note "effective year per audit; confirm in the 2019 PDF". |
| TV-11 | Time zone of CPC FTP "Last modified" values (§9.5) | Use only as supporting evidence; our own `retrieved_at_utc` is the primary timestamp. |

## Appendix D. Public impact language (NON-SCORED)

**Status: product copy only. It is not part of the scientific protocol and never enters any score, ranking, leaderboard, or ledger entry.** Everything marked **PC** (product choice) is a product decision made by Dom/Ambition, not a scientific result.

### D.1 Rules that apply to all of Appendix D
D.1.1 Labels (`Calm`, `Watchful`, `Dangerous`) are **derived mechanically** from a **locked** probabilistic forecast (a §8 entry that exists in `ledger.jsonl` with a verified OpenTimestamps attestation ≤ lock). No human may set or override a label.
D.1.2 Labels MUST NOT be used as scoring input, as a forecast target, or in any Tier 1/Tier 2 metric. The scoring package MUST NOT import the impact module (automated test T-11, Appendix B).
D.1.3 The impact code lives in `impact/label.py` and `impact/config.yaml`, hashed and timestamped with the lock (§1.3.3). Changing thresholds after lock is a **post-hoc** product change (§1.4.5) and the previous labels stay visible.
D.1.4 The label always ships with its numeric probability and the climatological base rate. A label is never shown alone.

### D.2 Definition of a "damaging season" for the Hispaniola region (PC-1)
```
ACE_HISP_Y  = Hispaniola-box ACE of §2.3.1 (box 17.0 <= lat < 21.0, -75.0 <= lon < -68.0)
theta_Y     = numpy.quantile( [ACE_HISP_t for t in 1951..Y-1], 0.75, method="linear" )
damaging_Y  = 1  if ACE_HISP_Y >= theta_Y  else 0
```
That is, a damaging season is one in the **top quarter** of seasons by storm energy inside the Hispaniola box, measured against prior years only.
Context (derived by me from HURDAT2 vintage `hurdat2-1851-2025-092326.txt`, 1951–2025; script `/workspace/science/data-check/hisp_check.py`):
- ACE_HISP > 0 in 60% of seasons; 75th percentile = 1.87 (×10⁴ kt²); ACE_HISP ≥ 2.0 in 24% (18 of 75) of seasons.
- Examples: 2016 = 7.23, 2008 = 3.81, 2004 = 2.19, **2012 = 0.85** (below the threshold, although Sandy crossed Haiti), 2025 = 0.00.
- Correlation of sqrt(ACE_HISP) with sqrt(basin ACE) over 1951–2025 = 0.47. So basin forecasts carry only modest information about the Hispaniola box. Expect probabilities to stay close to the base rate in most years.
- Limits: ACE is counted only at 6-hourly positions, so fast storms can cross the box with few records. ACE_HISP is storm energy in a box, **not** rainfall, flooding, landfall, damage or loss.

### D.3 Probability of a damaging season, derived mechanically (PC-2)
Input: the locked ledger entry's `targets.ace.quantiles` (q05, q50, q95).
1. **Training labels:** for forecast year `Y`, compute `theta_Y` (D.2) and set `D_t = 1 if ACE_HISP_t >= theta_Y else 0` for `t in 1951..Y-1` (one fixed threshold for all training years).
2. **Fit:** logistic regression of `D_t` on `x_t = sqrt(ACE_t)` (basin ACE, pinned HURDAT2; 2026 provisional value for Y=2027), `t in 1951..Y-1`. `sklearn.linear_model.LogisticRegression(penalty="l2", C=1.0, solver="lbfgs", max_iter=1000)` on the standardised `x_t` (training mean `m`, SD `s`, `ddof=0`).
3. **Forecast distribution of x:** Normal with `mu = sqrt(q50)`, `sigma = (sqrt(q95) − sqrt(q05)) / (2 × 1.644854)`. Values below 0 are clipped to 0.
4. **Probability:** `P = Σ_j w_j · logistic(b0 + b1·(x_j − m)/s)` over 32-node Gauss–Hermite quadrature of Normal(mu, sigma²) (`numpy.polynomial.hermite_e.hermegauss`, nodes clipped to ≥0). Round to 3 decimals.
5. Base rate shown with the label: `base_rate_Y = mean(D_t)`, `t in 1951..Y-1` (≈ 0.25 by construction).
6. The forecaster used for public labels is fixed at lock in `impact/config.yaml` (default: the ledger entry of `ours-<modelname>`; baseline `baseline-regression` shown as a cross-check).

### D.4 Label thresholds (PC-3)
| Label | Rule on P (probability of a damaging season) | Plain meaning |
|---|---|---|
| **Calm** | `P < 0.20` | Chance of a damaging season is below the long-run base rate (about 25%). |
| **Watchful** | `0.20 <= P < 0.40` | Chance is near the base rate or modestly above it. |
| **Dangerous** | `P >= 0.40` | Chance is clearly above the base rate (at least about 1.6 times). |

The numbers 0.20 and 0.40 are **product choices**, not scientific results. They are config values, not tuned on any outcome.

### D.5 Required copy rules
- "Calm" MUST NOT be worded as "safe". Required line: "Calm means below-average odds, not zero risk. It only takes one storm."
- The region MUST be named "Hispaniola region (17–21°N, 75–68°W)" and described as "storm energy inside this box". "Haiti" may be used in a headline only with the phrase "Haiti and the Dominican Republic region".
- Required disclaimer: "This is an experimental, non-scored summary derived from a pre-registered basin-wide forecast. It is not a landfall, rainfall or loss forecast."
- After the season, the page MAY show the realised `ACE_HISP` and the label next to each other. No hit-rate or skill statement about the labels is published without a separate pre-registered evaluation.

### D.6 Required tests (Appendix B, T-11 to T-13)
T-11 Scoring package does not import `impact`. T-12 Label is a deterministic function of (locked entry, pinned HURDAT2, config). Monotone: raising `q50` with other quantiles shifted equally never lowers P. T-13 Boundary cases: P = 0.20 → Watchful, P = 0.40 → Dangerous.


## Appendix E. Changelog

### E.4 v0.2.2 → v0.2.3 (2026-12-06) — archiving decision + spot-check clarifications; pre-lock
The v0.2.2 file is left unchanged. Date-mismatch facts are from the Track R archive records and README at `/workspace/science/archive/track-r/`. The 2002 per-variable coverage wording was checked in `archive/track-r/sources/noaa/2002-May-hurricane.html`.

| # | Change | Section |
|---|---|---|
| 1 | **No Internet Archive / Wayback snapshots** (Dom's decision, 2026-12-06). Archiving is a local copy of each source, SHA-256 in `source_hashes.csv` and in the record, and a timestamp on the public GitHub ledger repo (separate repo on Dom's account, ledger only) via git commit + OpenTimestamps. `wayback_url` is retained in the schema for compatibility and MUST be JSON `null` permanently. Benchmark release-before-lock evidence (SEAS6/NMME/C3S) uses the same bundle, not a Wayback snapshot. | §3.6 A-4, §3.7, §8.4, §8.5.1, §9.6.1, App. A, T-16, T-29, TV-6, TV-9 |
| 2 | **Fixed the §3.6 A-3 contradiction.** `date_mismatch` is no longer only `listing_date ≠ issue_date`. Kind L (`listing_vs_pdf`) covers April 2009 (listing 7 Apr vs PDF 9 Apr) and April 2015 (listing 4 Apr vs PDF 9 Apr). Kind P (`june_pdf_april_date`) covers June 2017 and June 2024, where listing date equals this issue's PDF date, but the June PDF prints an April date (14 Apr 2017 / 13 Apr 2024) that differs from the April PDF (6 Apr 2017 / 4 Apr 2024). | §3.6 A-3, T-25 |
| 3 | **NOAA per-variable coverage.** Different stated probabilities per range are recorded and used per variable (2002: 85% for 6–8 hurricanes, 70% for 2–3 majors, verified in the outlook HTML). A variable with no stated coverage is Tier 1 only (2002 ACE). | §3.3.3, §7.3.1–7.3.2, T-30 |
| 4 | **Labelled sensitivity:** CSU April 2016 scored on the issued April column (ACE 90) instead of the headline total including January's Alex (93). | §7.7 item 12, T-31 |
| 5 | **`verified_by` vs `human_verified_by`.** Automated checks MUST be labelled, for example `chief-scientist-bot (automated)`. `human_verified_by` is a separate nullable field. | §3.6 A-5, §8.2, T-32 |


### E.3 v0.2.1 → v0.2.2 (2026-12-06) — clarifications from the data build, step 2; pre-lock
Source: Ambition step 2, commits `326bb7d`, `c46608c`, `fd8953d`. The v0.2.1 file is left unchanged. Build facts used here: CSU first issued April ACE in 2007 (1996–2005 April PDFs have no ACE); NOAA ACE ranges start in 2002; Track H baseline sqrt-MAE skill vs expanding climatology, 1993–2025: clim-r10 +0.087, regression +0.052, persistence −0.041.

| # | Change | Section |
|---|---|---|
| 1 | **Ruling 1.** Every forecaster, CSU included, is scored against our `storm_id` truth. CSU's own "observed" column is never the verifying value. `record_year` remains a labelled sensitivity. | §2.1.6, §7 intro, T-20 |
| 2 | **Ruling 2.** The target is full-season ACE, including pre-season storms. Baselines MUST NOT use ACE observed before the issue date or cutoff. | §2.1.9, §6.0, T-21 |
| 3 | **Ruling 3.** Removed every operational mention of a CSU 2026 ACE range of 49–141. That figure came from the earlier audit and **could not be confirmed in the April 2026 PDF text**; it is unverified and MUST NOT be used. CSU 2026 is point-only (ACE 90). New point-only Tier 2 rule: Normal on sqrt(ACE), centred on the point; σ = the forecaster's prior-seasons-only expanding RMSE on the sqrt scale (min 5 seasons), else the prior-years climatological SD of sqrt(ACE). Labelled derived. Worked example replaced. | §3.3.3, §7.3, T-7, T-22 |
| 4 | **Ruling 4.** If NOAA states no numeric median, use the HURDAT2 `storm_id` median over NOAA's stated base period and flag `derived_median`. This affects only the labelled NOAA-own-cutoffs extra. | §3.3.3, §7.2.2, T-23 |
| 5 | **Ruling 5.** Coverage ranges use the midpoint (NOAA 2008 60–70% → 65%). Tier 1 point for a range-only forecast is the range midpoint. | §3.3.3, §7.1, §7.3.1, T-24 |
| 6 | **Ruling 6.** New archive-record schema in §3.6. `issue_time_utc` is 00:00 UTC of the PDF-printed date, `precision=day`. `listing_date` is secondary. `date_mismatch`, `source_url`, `archived_copy_sha256`, and nullable `wayback_url` and `verified_by`. The §3.3.2 → §8.2 cross-reference is fixed; §8.2 remains the 2027 ledger schema. Wayback snapshots stay null until Dom approves. | §3.3.2, §3.6, §8.5.1, T-25 |
| 7 | **Ruling 7.** CLIM_R10 is point-only and Tier 1 only; it has no distribution and is excluded from Tier 2. | §6.1.1, T-26 |
| 8 | **Ruling 8.** Primary CSU comparison restated: CSU April ACE **2007–2026 (n=20)** vs expanding climatology, sqrt-MAE skill, paired moving-block bootstrap §7.5, 2026 provisional included with exclusion sensitivity. Baseline hindcasts 1993–2026 are a separate table. Small-sample disclaimer updated. Every mention of "31 seasons" or "Group A 1996–2026" as the CSU ACE sample is removed. | §3.3.1, §5.6, §7.1, §7.9, §10.2, T-27 |
| 9 | **Ruling 9.** PDF-printed dates are authoritative. Listing dates are secondary. The four mismatches (Apr 2009, Apr 2015, Jun 2017, Jun 2024) MUST be flagged. | §3.6, §4.1, T-25 |
| 10 | **Additive, after seeing hindcast results; primary not switched.** Every leaderboard entry MUST also display skill vs the strongest baseline over the same window (B* = the baseline with the best primary-metric score on that window; currently clim-r10 on the 1993–2025 Track H window) and a boolean `beats_best_baseline` (true only if the 95% CI on the loss difference excludes 0 and lies below 0). The primary metric remains SS_MAE,g vs expanding climatology. This was added after observing Track H 1993–2025 skills vs expanding climatology of clim-r10 +0.087, regression +0.052, persistence −0.041. Those numbers suggest the 1951-onward mean is a weak reference because activity shifted around 1995, and a reviewer will say the primary baseline is too easy. Changing the primary now, after seeing results, would be the result-driven switching that pre-registration exists to stop. So the primary is kept, and the strongest-baseline comparison is shown alongside. | §7.10, §10.9, T-28 |


### E.2 v0.2.0 → v0.2.1 (2026-12-06) — clarifications from the data build; pre-lock
Source: Ambition step 1, commit `605e15a`. The v0.2.0 file is left unchanged.

| # | Change | Section |
|---|---|---|
| 1 | **A-2.** Season assignment is `storm_id` (default): a storm's entire ACE, including records after 31 Dec, counts to the year in its HURDAT2 ID. `record_year` is a labelled sensitivity only (`ace.season_assignment`). | §2.1.6, App. A, §7.7 item 11 |
| 2 | **A-2 fixture fix.** 2005 ACE under `storm_id` is **250.1275 (250.13)**, not 245.3 (that was `record_year`). 2025 remains 130.7725, displayed 130.8 (130.77). Both-way values listed for the only differing years: 1954/1955 (Alice, 6.48 in calendar 1955) and 2005/2006 (Zeta, 4.795 in calendar 2006). Test tolerance tightened to ±0.0001. `ace_check.py` now supports both assignments and defaults to `storm_id`. | §2.1.8, App. B T-1 and T-17 |
| 3 | **A-1.** All lat/lon boxes (MDR, Greater Antilles, Hispaniola; Niño-3.4 for a uniform code path) are half-open `[min, max)` in lat and lon. A gridded cell is inside iff its centre is in the interval. No partial-cell area weighting. Spatial means use `cos(lat)` weights. | §2.5, §2.3, C2/C3, §9.7, App. A, App. B T-18 |
| 4 | **A-3.** Provisional season ACE from ATCF b-decks uses only numbered-storm decks; invest decks (`bal9x`) are skipped; inclusion is the same TS/SS/HU, ≥34 kt, 00/06/12/18 UTC rule as HURDAT2. Provisional 2026 ACE = **19.53** as built. | §3.2.2, App. A, App. B T-19 |
| 5 | Version bumped to 0.2.1. Status: clarifications from the build; pre-lock. | header, §1.3.4 |

### E.1 v0.1.0 → v0.2.0 (2026-12-06)

| # | Change | Section |
|---|---|---|
| 1 | Version set to 0.2.0, status FROZEN for the data build; lock instant restated with Eastern equivalent; CSU 2027 dates (Dec 10 2026, Apr 8 2027) and lock note added. | header, §4.5, §8.5.2 |
| 2 | "Open decisions for Dom" section removed and replaced by the **Decisions record** (all 8 approved 2026-12-06). `[OPEN-n]` markers became `[D-n]`. Decisions 1–7 unchanged from the v0.1.0 recommended defaults. | §0, whole document |
| 3 | **Decision 8 revised.** The benchmark is now NMME March IC + latest SEAS6 run publicly released before lock. SEAS5 is historical only. April-1 inits are an "information-advantaged reference". | §0, §9.3, §9.6, App. A |
| 4 | Verified release-lag facts and sources added for C3S, NMME and SEAS6 (SEAS6 not confirmed operational; its public lag not found). | §9.5 |
| 5 | New **coverage rule** and **Aug–Sep (AS)** secondary conditions targets, because 7-month runs from 1 or 16 March do not reach October. | §2.4.3–2.4.4, §9.4, schema |
| 6 | **MDR shear benchmark skill defined** (our computation: ASO shear magnitude, ensemble mean ACC, fair-ensemble CRPS vs ERA5, leave-one-year-out climatology). NMME is excluded from shear unless winds are found. | §9.7 |
| 7 | Conditions climatology fixed (`1981..Y−1`, prior years only). | §9.2.1 |
| 8 | Schema: `kind: benchmark` added; `cond_*_as` keys added; validation rule V-6. | §8.2 |
| 9 | Repository layout: `benchmarks/` and `impact/` added. | §3.5 |
| 10 | Non-scored **Appendix D, Public impact language** (Calm / Watchful / Dangerous) added. | App. D |
| 11 | TODO-VERIFY register rewritten with a fallback for each item (TV-6, TV-7, TV-11 new; TV-5 and TV-10 kept). | App. C |
| 12 | Tests T-11 to T-16 added. | App. B |
| 13 | Unchanged: targets and ACE definition (§2.1–2.3), data pinning (§3.1–3.2), groups (§4), tracks (§5), baselines (§6), scoring and bootstrap (§7), ledger and hashing (§8), limitations (§10). | — |

