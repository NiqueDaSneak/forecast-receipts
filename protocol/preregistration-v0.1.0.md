# Pre-Registration Protocol — Seasonal Atlantic Hurricane Forecast Scorecard

| Field | Value |
|---|---|
| Document | `preregistration-v0.md` |
| Protocol version | **0.1.0-draft** (becomes **1.0.0** at lock) |
| Status | DRAFT. Not locked. Open decisions below must be resolved by Dom before lock. |
| Drafted | 2026-12-06 (America/New_York) |
| Lock instant | **2027-04-01T00:00:00Z** = **2027-03-31 20:00 EDT** (UTC−4; US daylight time begins 2027-03-14) |
| Owner | Dom Clemmer |
| Companion docs | `/workspace/science/cs1-credibility-audit.md` (source audit for every factual claim here) |

**Conventions used in this document**

- `MUST`, `MUST NOT`, `SHOULD`, `MAY` are used as in RFC 2119.
- `[OPEN-n]` marks a rule whose value depends on open decision *n*. The value written in the body is the **recommended default**; code against it, and make it a config parameter.
- `TODO-VERIFY` marks a URL, date, or data-access detail I could not confirm. Do not hard-code these; resolve before lock.
- `(derived)` marks a number I computed myself (not quoted from a source).
- All times are UTC unless labelled. All ACE values are in units of 10⁴ kt².
- Years are Atlantic seasons (calendar year of the season).

---

## 0. OPEN DECISIONS FOR DOM

Each has a recommended default. If Dom doesn't change it, the default is used at lock.

| # | Decision | Recommended default | Why (plain language) |
|---|---|---|---|
| OPEN-1 | Should subtropical storms (HURDAT2 status `SS`) count toward ACE and storm counts? | **Include `SS`** (count `TS`, `SS`, `HU` at ≥34 kt). | NOAA's definition counts all named storms, and subtropical storms get names. Including them changes basin ACE by at most about 6 units in any year from 1993 to 2025 (derived), so excluding them goes in a sensitivity table only. |
| OPEN-2 | Greater Antilles box for the exploratory regional ACE | **16.0°N–24.0°N, 86.0°W–64.0°W**, plus a Hispaniola sub-box **17.0°N–21.0°N, 75.0°W–68.0°W** as a sensitivity. | The box covers Cuba, Jamaica, Hispaniola (Haiti and the Dominican Republic) and Puerto Rico with a small margin. The sub-box is the Haiti-relevant cut. |
| OPEN-3 | MDR (Main Development Region) box for the SST and wind-shear conditions targets | **10°N–20°N, 85°W–20°W** for both SST and shear. | This is the common definition. Different groups use slightly different boxes, so we fix one box now and never tune it afterwards. |
| OPEN-4 | Primary climatology baseline | **Expanding mean of ACE, 1951 through the prior year.** A running mean of the prior 10 years is a sensitivity. | It uses only past data and is the steadiest choice. TSR's running 10-year norm is reported too, so we stay comparable with TSR's published skill. |
| OPEN-5 | Predictors for the NOAA-style regression baseline | **January–February mean anomalies of Niño-3.4 and MDR SST from ERSSTv5.** | March monthly data is not reliably published by April 1, so a February–March predictor would break our own as-of-April-1 rule. |
| OPEN-6 | Transform for the primary metric: square root or log | **sqrt(ACE).** log(ACE) goes in the sensitivity table. | Log blows up near zero (2026 was about 20 and 1983-type years are lower), which over-weights very quiet years. Square root tames big seasons without that problem. |
| OPEN-7 | Tercile (below/near/above) thresholds for category scores | **Prior-years-only thresholds (1951 to the prior year)** for everyone. NOAA's own category forecasts are also scored against NOAA's published thresholds as a labelled extra. | One shared, leakage-free rule is fair to everyone. NOAA's fixed 1951–2020 thresholds use future years for hindcasts before 2020. |
| OPEN-8 | Dynamical-model start dates for the conditions benchmark (SEAS5/C3S/NMME) | **Primary: the latest start date publicly released before April 1** (expected to be the March 1 start; `TODO-VERIFY` release timing). The April start goes in as a labelled "information-advantaged" reference. | The April 1 start of these models is released after our lock date. Benchmarking against it would compare us with a forecast that had more information. |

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
1.3.3 At lock, the following MUST be hashed and timestamped together (§8.4): this protocol, the scoring code commit, `config/protocol.yaml` (all `[OPEN-n]` values resolved), `data/manifest.yaml` (pinned data hashes), and the group/track definitions.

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
STATUS_SET = {"TS", "SS", "HU"}          # [OPEN-1]; sensitivity: {"TS","HU"}
V_r = maximum sustained wind (kt), HURDAT2 column 7
```

2.1.3 HURDAT2 status codes (from the NHC HURDAT2 format document, verified): `TD` (<34 kt tropical), `TS` (34–63 kt), `HU` (≥64 kt), `EX` extratropical, `SD` subtropical depression (<34 kt), `SS` subtropical storm (≥34 kt), `LO` low, `WV` tropical wave, `DB` disturbance. Only `TS`, `SS` [OPEN-1] and `HU` count. `EX`, `TD`, `SD`, `LO`, `WV` and `DB` MUST NOT count, whatever the wind speed.
2.1.4 Non-synoptic records (for example landfall records `L` at 1530 UTC, or intensity peaks `I`) MUST be excluded from ACE. They ARE used for counts (§2.2).
2.1.5 Wind value `-99` or `-999` = missing: exclude the record and log a warning. A missing wind at a synoptic time while the status is TS/SS/HU MUST fail the "data completeness" test unless whitelisted in `data/exceptions.yaml`.
2.1.6 **Season assignment:** each storm (HURDAT2 header ID `ALnnYYYY`) is assigned to the year `YYYY` in its ID. All its records count toward that season, even records after Dec 31.
2.1.7 Compute in float64 and round to 0.1 only for display.
2.1.8 **Test fixtures (derived),** computed by me from candidate vintage `hurdat2-1851-2025-092326.txt` (SHA-256 `75202780ce56c8458f16fbef5fb8a026b99b00878dbb95c458211b3e6ef125b4`, downloaded 2026-12-06):

| Season | ACE, STATUS_SET={TS,SS,HU} | ACE, {TS,HU} |
|---|---|---|
| 1993 | 38.4 | 38.4 |
| 2005 | 245.3 | 243.2 |
| 2020 | 180.4 | 178.1 |
| 2023 | 148.2 | 145.2 |
| 2024 | 161.6 | 158.3 |
| 2025 | 130.8 | 129.8 |

The implementation MUST reproduce these to ±0.05 on that file. (Script: `/workspace/science/data-check/ace_check.py`.)

### 2.2 Secondary targets: counts
2.2.1 `NS` (named storms) = number of storms assigned to *Y* with **any** record (synoptic or not) having status ∈ STATUS_SET and V ≥ 34.
2.2.2 `H` (hurricanes) = number of storms with any record having status `HU`.
2.2.3 `MH` (major hurricanes) = number of storms with any record having status `HU` and V ≥ 96.
2.2.4 Counts are scored with Tier 1 point metrics only (MAE, and MAE skill vs climatology on the raw count), never in the primary analysis.

### 2.3 Exploratory target: Greater Antilles box ACE [OPEN-2]
2.3.1 `ACE_GA_Y` = the §2.1.2 formula restricted to records whose position is inside the box:

```
in_box(r) = (16.0 <= lat_r < 24.0) and (-86.0 <= lon_r < -64.0)     # degrees N, degrees E (W negative)
Sensitivity sub-box "HISP": (17.0 <= lat_r < 21.0) and (-75.0 <= lon_r < -68.0)
```

2.3.2 Positions are parsed from HURDAT2 `28.0N` / `94.8W` strings: N is positive, W is negative.
2.3.3 This target is **EXPLORATORY**. It MUST NOT appear in a headline, ranking, or marketing claim. It is a basin-ACE subset and **not** a landfall or exposure metric. Storms are counted only at 6-hourly positions, so a fast storm can cross the box with zero or one record.
2.3.4 Forecasters are invited, not required, to submit it. Baselines: expanding-mean climatology of `ACE_GA` and persistence.

### 2.4 Conditions track (targets our ocean model will predict)
All are seasonal means over **August–October (ASO)**, computed as the mean of the three monthly means.

| ID | Variable | Definition | Verifying dataset (pinned by version + file SHA-256) |
|---|---|---|---|
| C1 | ASO Niño-3.4 anomaly (°C) | Area-mean SST anomaly over 5°S–5°N, 170°W–120°W | **Primary:** ERSSTv5 (NOAA NCEI; https://www.ncei.noaa.gov/products/extended-reconstructed-sst). The CPC ONI (https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt) MAY be used directly as the ASO value. Cross-check: CPC monthly indices file https://www.cpc.ncep.noaa.gov/data/indices/sstoi.indices (dataset basis TODO-VERIFY). |
| C1r | ASO **relative** Niño-3.4 (°C) | CPC Relative ONI (RONI) for the ASO season | CPC https://www.cpc.ncep.noaa.gov/data/indices/RONI.ascii.txt (columns `SEAS YR ANOM`; verified to exist). CPC's RONI construction method: TODO-VERIFY before coding any recomputation. **Use the file value; do not recompute.** |
| C2 | ASO MDR SST anomaly (°C) | Area-mean SST anomaly over the MDR box [OPEN-3] 10°N–20°N, 85°W–20°W, **ocean points only**, cos(lat)-weighted | ERSSTv5 (as C1). Sensitivity: NOAA OISST v2.1 (https://www.ncei.noaa.gov/products/optimum-interpolation-sst). |
| C3 | ASO MDR vertical wind shear (m/s) | `|V200 − V850|`, where V is the ASO-mean horizontal wind vector (from monthly means), area-mean over the MDR box [OPEN-3], cos(lat)-weighted. Shear is computed from **seasonal-mean winds** (magnitude of the mean vector difference), not as the mean of instantaneous shear. | ERA5 monthly means on pressure levels (Copernicus CDS: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels-monthly-means). Record whether each month came from final ERA5 or preliminary ERA5T. |

2.4.1 The anomaly base period for C1/C2 is **1991–2020** (this matches CPC's current practice for ONI: TODO-VERIFY). It is fixed at lock and is used only to define the verifying value. Forecasts MUST be submitted as anomalies against the same base.
2.4.2 The conditions track is scored separately from the hurricane track (§9). It MUST NOT be combined into one cross-track score.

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
3.2.2 Apply the §2.1 rules to b-deck records. B-decks have several lines per time (one per wind-radii threshold), so **deduplicate on (storm ID, datetime)** before summing. The storm-type field maps to HURDAT2 status codes using the same STATUS_SET.
3.2.3 Cross-check values, not used for scoring: CSU 2026 verification table "20 thru 11/19"; Yale Climate Connections 19.5 (audit §2). If the computed b-deck ACE differs from 19.5 by more than 2.0, open an issue before publishing.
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
| CSU (Colorado State University TMP) | April, June, July, August forecasts; December qualitative discussions | https://tropical.colostate.edu/archive.html | Verified page. Its listing shows **April forecasts from 1996 onward** (1996-04-04 … 2025-04-03). For 1993–1995 the earliest in-season forecasts listed are early June. 2026 April = 2026-04-09 (CSU 2026-11.pdf). |
| TSR (Tropical Storm Risk) | Monthly forecasts (Dec–Aug) | https://www.tropicalstormrisk.com/forecasts.html (page verified to exist) | Start year of public April forecasts: **TODO-VERIFY**. The TSR Supplementary doc says Atlantic forecasts were "instigated in 1998" and assesses public forecasts for 2003–2022. |
| NOAA CPC | Late-May outlook; August update | https://www.cpc.ncep.noaa.gov/products/outlooks/hurricane.shtml ; per-year pages follow `.../hurricane{YYYY}/May/hurricane.shtml` (verified for 2025 and 2026) | Archive start year and URL pattern for earlier years: **TODO-VERIFY**. |
| BSC/CSU Seasonal Hurricane Predictions platform | Aggregated forecasts | https://seasonalhurricanepredictions.bsc.es/about/platform | Source for finding other entrants only. Every forecast scored MUST trace back to the issuer's own publication. |

3.3.2 **Per-forecast archive record** (`archive/forecasts/{issuer}/{season}-{issue_date}.json`, schema in §8.2, with `track: "R"`). Required fields: `source_url`, `issue_date` (as printed by the issuer), `issue_time_utc` (if known, else `null` with `issue_time_precision: "day"`), `archived_copy_path`, `archived_copy_sha256`, `wayback_url` (a Save Page Now snapshot: `https://web.archive.org/save/<source_url>`; record the resulting `web.archive.org/web/<timestamp>/...` URL), `retrieved_at_utc`, transcribed values, `transcription_notes`, and `transcribed_by` with a second-person check `verified_by`.
3.3.3 Values MUST be transcribed **as issued** (for example CSU April 2026 ACE 90, ~70% range 49–141, per the audit). Rounding, re-scaling, or "% of median" conversions happen in code, never in the archive record. NOAA ACE ranges given as "% of median" are converted with the median **stated in that outlook** (2026: 96.7 = 1951–2020 median, verified on CPC Background page), recorded per year in `noaa_median_ref`.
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
config/protocol.yaml            # every [OPEN-n] value + all constants in this doc
data/manifest.yaml              # pinned inputs + hashes
data/exceptions.yaml            # documented data exceptions (E-n, §6.5)
data/raw/...                    # immutable downloads
archive/forecasts/{issuer}/...  # Track R as-issued records (§3.3)
hindcast/{forecaster}/...       # Track H reconstructed records
ledger/2027/entries/*.json      # §8 entries
ledger/2027/ledger.jsonl        # append-only chain
ledger/protocol-hashes.jsonl
obs/basin.csv                   # season,ace,ns,h,mh,ace_ga,ace_hisp,hurdat2_file,hurdat2_sha256,provisional
results/{protocol_version}/{obs_vintage}/...
CHANGELOG.md
```

---

## 4. Issue-date groups
4.1 Every forecast gets exactly one group, based on `issue_time_utc` (or `issue_date` at day precision):

| Group | Window (inclusive start, exclusive end, UTC) | Typical members |
|---|---|---|
| **A** (early April) | `[Y-04-01T00:00Z, Y-04-16T00:00Z)` | CSU April, TSR April, our ocean model, Track H baselines with cutoff `Y-04-01T00:00Z` |
| **B** (late May – early June) | `[Y-05-15T00:00Z, Y-06-16T00:00Z)` | NOAA May outlook, CSU early June, TSR late May/June |

4.2 Exception for pre-registered ledger entries: an entry committed before the lock with `information_cutoff_utc ≤ 2027-04-01T00:00Z` is assigned to **Group A**, even though its issue time is before the window opens. This is what lets our forecasts lock early.
4.3 Forecasts outside both windows are archived but not ranked (`group: null`). Examples: December outlooks, CSU July and August, NOAA August.
4.4 **Rankings and skill comparisons are only made within a group.** No cross-group ranking or chart ordering is allowed. A lead-time chart MAY show both groups side by side, labelled.
4.5 Within Group A, each entry reports `lead_advantage_days = issue_date − Y-04-01`. CSU's 2027 April release (announced in CSU 2026-11.pdf for Thu 2027-04-08) has about 7 more days of information than our locked entry. This is disclosed and not adjusted for.
4.6 NOAA's May outlook is **never** a Group A forecast.

---

## 5. Tracks
5.1 **Track R (real-time archive):** only forecasts actually published before the season, transcribed as issued (§3.3), plus §8 ledger entries.
5.2 **Track H (reconstructed hindcast, 1993–2026):** forecasts produced now by re-running a method with an as-of cutoff (§6.5). This includes all baselines and our model's hindcasts.
5.3 Track R and Track H MUST NOT appear in the same ranking table, the same skill bar chart, or the same headline sentence.
5.4 Every table, chart, CSV and JSON result carries `track` and `group` fields. Every chart title includes "Real-time (as issued)" or "Reconstructed hindcast".
5.5 Baselines MAY appear in a Track R table **only as reference rows** labelled "baseline (reconstructed)". They are the skill reference, not ranked entrants.
5.6 Track R sample sizes: CSU Group A = 1996–2026 (31 seasons, archive listing). TSR and NOAA = TODO-VERIFY start years. The page MUST show the n for every entry.

---

## 6. Baselines (all Track H, refit every year on prior years only)

Notation: target year *Y*, observed values `O_t` for t < Y from the pinned HURDAT2 vintage. 2026 uses the provisional value when Y = 2027.

### 6.1 Climatology — primary reference [OPEN-4]
```
CLIM_EXP(Y)  = mean(O_t for t in 1951..Y-1)              # primary
CLIM_R10(Y)  = mean(O_t for t in Y-10..Y-1)              # sensitivity (TSR-style running 10-yr)
CLIM_OPREF   = 1991–2020 mean ACE as published by CSU (123)   # labelled "operational reference", NEVER a skill reference for Y ≤ 2020
```
Distributional form, for Tier 1 category and Tier 2 scores: the empirical distribution of `sqrt(O_t)`, t ∈ 1951..Y−1. Quantiles use `numpy.quantile(method="linear")`.

### 6.2 Persistence
`PERS(Y) = O_{Y-1}`. Distribution: Normal on the sqrt scale, μ = sqrt(O_{Y−1}), σ = SD of `sqrt(O_t) − sqrt(O_{t−1})` over t ∈ 1952..Y−1 (`ddof=1`). This is the SD of past persistence errors themselves, so it is not divided by √2.

### 6.3 NOAA-style two-predictor regression [OPEN-5]
6.3.1 Predictors, fixed now and never reselected:
  - `X1(Y)` = mean of the **January and February** Niño-3.4 SST anomalies in year Y (ERSSTv5, 1991–2020 base).
  - `X2(Y)` = mean of the **January and February** MDR SST anomalies in year Y (ERSSTv5, box per [OPEN-3], ocean-only, cos-lat weighted).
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

Notation: years `S` = scored seasons for the comparison, `n = |S|`. Square-root transform `g(x) = sqrt(x)` [OPEN-6]. Forecaster f, reference r. Point forecast `F_y`, observation `O_y`.

### 7.1 PRIMARY metric (one only)
**MAE skill score on sqrt(ACE) against expanding-mean climatology, Group A, Track R and Track H reported separately:**
```
L_f(y)   = | g(F_y) − g(O_y) |
L_c(y)   = | g(CLIM_EXP(y)) − g(O_y) |
MAE_f    = (1/n) Σ_{y∈S} L_f(y)
SS_MAE,g = 1 − Σ_{y∈S} L_f(y) / Σ_{y∈S} L_c(y)
```
- Headline years: all years in 1993–2026 for which f has a Group A forecast, **including 2026 (provisional)**. For 2027 real-time: the 2027 entry is reported as a single-season result and folded into the multi-year score only in a separate "1993–2027" table after 2027 observations exist.
- Log alternative [OPEN-6], sensitivity only: `g(x) = ln(x + 1)`. Reason it isn't primary: ln is unstable near zero and over-weights extreme quiet seasons, so one year like 2026 could dominate.

### 7.2 Tier 1 secondary metrics (as issued)
| ID | Metric | Formula |
|---|---|---|
| T1-a | MAE skill, raw ACE | §7.1 with g(x) = x |
| T1-b | MSE skill (MSSS), raw ACE | `1 − Σ(F−O)² / Σ(C−O)²` with C = CLIM_EXP. Also vs CLIM_R10 for comparability with TSR |
| T1-c | Spearman rank correlation | `scipy.stats.spearmanr(F_S, O_S)`, bootstrap CI per §7.5 |
| T1-d | Tercile RPS and RPSS | Thresholds `τ1(Y), τ2(Y)` = 1/3 and 2/3 quantiles (`numpy.quantile`, linear) of `O_t`, t ∈ 1951..Y−1 [OPEN-7]. Forecast probs `p=(p_below,p_near,p_above)`, observed one-hot o. `RPS = ½ Σ_{k=1}^{2} (P_k − O_k)²` with cumulative P, O. RPSS vs climatology probs (1/3,1/3,1/3). |
| T1-e | Brier score per category | `BS_k = (1/n) Σ (p_k − o_k)²` for k ∈ {below, above} |
| T1-f | Counts MAE / MAE skill | NS, H, MH, raw counts vs count climatology (expanding mean) |

7.2.1 T1-d and T1-e apply only to forecasters that **issue** category probabilities (NOAA, TSR, ledger entrants, baselines). No probabilities are invented for Tier 1.
7.2.2 NOAA's own categories are additionally scored [OPEN-7] against NOAA's published thresholds for that year (2026: below 73.0, above 126.1, from the CPC Background page). This is an **ACE-only proxy** labelled "NOAA-category (ACE-only)", because NOAA's classes also combine storm counts. Thresholds per year are stored in the archive record (pre-2026 values: TODO-VERIFY per outlook).

### 7.3 Tier 2 (derived distributions, labelled `derived: true`)
7.3.1 **Point + stated central range (CSU-style):** the stated range `[Lo, Hi]` is the central **70%** interval of a Normal on the sqrt scale:
```
z = Φ^{-1}(0.85) = 1.036433…
μ = g(point)        (if no point: μ = (g(Lo)+g(Hi))/2)
σ = (g(Hi) − g(Lo)) / (2 z)
```
If the issuer states a different coverage, use that coverage instead of 70%.
7.3.2 **NOAA ranges** (% of median): `Lo = lo% × noaa_median_ref`, `Hi = hi% × noaa_median_ref`, treated as the 70% interval (NOAA labels its ranges as ~70%: audit §2). `μ = (g(Lo)+g(Hi))/2`.
7.3.3 **Point only, no range:** σ = RMS of the issuer's own Track R sqrt-scale errors from **prior** seasons, needing at least 10 prior seasons. Otherwise the forecast is not scored in Tier 2.
7.3.4 **Quantile submissions (ledger):** used directly, with no derivation.
7.3.5 Scores:
```
CRPS_Normal(μ,σ;x) = σ [ z(2Φ(z) − 1) + 2φ(z) − 1/√π ],  z = (x − μ)/σ,  x = g(O)
QS7 = (1/7) Σ_{τ∈T} 2·ρ_τ(x − q_τ),  ρ_τ(u) = u(τ − 1{u<0}),  T = {.05,.10,.25,.50,.75,.90,.95}
```
QS7 is the **common Tier 2 metric** for all entrants (for Normal-derived entries, q_τ = μ + σΦ⁻¹(τ)). CRPS is reported for Normal-derived and baseline entries only. Skill: `1 − ΣQS7_f / ΣQS7_clim`.
7.3.6 *Worked example (derived):* CSU April 2026: point 90, range 49–141 → μ = 9.4868, σ = 2.3515. Provisional obs 19.5 → x = 4.4159, z = −2.1565, CRPS = 3.770, QS7 = 3.161 (sqrt units). Use this as a unit test.
7.3.7 Tier 2 is never a headline and is always labelled "derived from point/range forecasts using a pre-registered conversion".

### 7.4 Reliability and sharpness (probabilistic entries only)
- Coverage of the central 50% and 90% intervals (empirical vs nominal), with binomial 95% CIs (Wilson).
- PIT values `Φ((x−μ)/σ)`, or interpolated from quantiles, shown as a histogram with 5 bins.
- Tercile reliability: pooled over years, 3 probability bins `[0,0.2), [0.2,0.5), [0.5,1]`, with counts shown.
- Sharpness: mean width of the 90% interval on the sqrt scale.
- With n ≤ 34 these are descriptive only. No test statistic is headlined.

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
4. log transform [OPEN-6].
5. CLIM_R10 as the reference.
6. ACE with STATUS_SET = {TS, HU} [OPEN-1].
7. Block length 1 and 5.
8. Oldest available HURDAT2 vintage (§3.1.5).
9. Per-epoch, split at each method-change flag (§3.3.4).
10. 2026 from HURDAT2 vs provisional (once available).

### 7.8 Ranking rule
7.8.1 For each pair (f, g) in the same group and track, f **beats** g if the 95% CI of `mean(L_f − L_g)` on S_fg (primary loss) lies entirely below 0.
7.8.2 Displayed rank of f = `1 + #{g : g beats f}`. Ties are allowed, and many are expected.
7.8.3 Entries are sorted by displayed rank, then by point SS_MAE,g. Sorting within a tie is cosmetic and the page MUST say so.
7.8.4 "Skilful vs climatology" may be claimed only if the 95% CI of `mean(L_f − L_c)` lies entirely below 0.

### 7.9 Small-sample disclaimer (verbatim on every leaderboard view)
> "These scores come from at most 34 hurricane seasons, and fewer for most forecasters. Seasonal activity varies hugely from year to year, and one unusual season (such as the record-quiet 2026, scored here from provisional data) can move the results a lot. Rankings shown as tied are statistically indistinguishable at the 95% level. Most differences between forecasters are not meaningful. This scorecard measures basin-wide activity, not landfalls or losses."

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
        "kind": {"enum": ["external", "ours", "baseline"]}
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
        "cond_mdr_shear_aso": {"$ref": "#/$defs/continuous"}
      }
    },
    "provenance": {
      "type": "object", "additionalProperties": false,
      "required": ["source_url","archived_copy_sha256"],
      "properties": {
        "source_url": {"type": ["string","null"]},
        "archived_copy_path": {"type": ["string","null"]},
        "archived_copy_sha256": {"type": ["string","null"], "pattern": "^[0-9a-f]{64}$"},
        "wayback_url": {"type": ["string","null"]},
        "retrieved_at_utc": {"type": ["string","null"], "format": "date-time"},
        "transcribed_by": {"type": ["string","null"]},
        "verified_by": {"type": ["string","null"]},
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
- V-5: `entry_id = {forecaster.id}_{season}_{group}_{issue_time as YYYYMMDDTHHMMSSZ}`.

### 8.3 Hashing
8.3.1 Canonical JSON: **RFC 8785 JSON Canonicalization Scheme** (https://www.rfc-editor.org/rfc/rfc8785, verified), UTF-8.
8.3.2 `entry_sha256 = SHA-256( JCS( entry without the "entry_sha256" key ) )`, lowercase hex.
8.3.3 Chain: `prev_entry_sha256` = `entry_sha256` of the previous line in `ledger/2027/ledger.jsonl` (`null` for the first). Each line of `ledger.jsonl` is the JCS form of one complete entry. The file is append-only, and the scorer MUST verify the whole chain before scoring.

### 8.4 Git commit and OpenTimestamps
8.4.1 Commit the entries, protocol, config, manifest and code. Push to a public remote (repo URL: TODO, to be chosen by Ambition/Dom).
8.4.2 Run `ots stamp` (OpenTimestamps client: https://github.com/opentimestamps/opentimestamps-client, verified; project site https://opentimestamps.org/, verified) on: `ledger/2027/ledger.jsonl`, `ledger/protocol-hashes.jsonl`, and a file `LOCK.txt` containing the git commit SHA and the SHA-256 values of all locked files. Commit the `.ots` files.
8.4.3 **Timing rule:** stamping MUST be done by **2027-03-30T00:00:00Z** so the Bitcoin attestation (`ots upgrade` / `ots verify`) can confirm a block time ≤ the lock instant. An entry counts as pre-registered only if `ots verify` shows an attested time ≤ 2027-04-01T00:00:00Z. Supporting evidence: Wayback snapshot of the public commit page before the lock.
8.4.4 Once stamped, an entry may never be edited. A correction is a new entry with `model.version` bumped, and only entries attested before the lock count as pre-registered.

### 8.5 Independent archiving of external releases
8.5.1 On each release day, within 24 h of publication, for every external forecast in scope: download the original file(s) and record SHA-256; submit to Wayback Save Page Now (`https://web.archive.org/save/<url>`, service verified to exist); commit; `ots stamp`; create the §3.3.2 archive record.
8.5.2 Calendar (CSU dates from CSU 2026-11.pdf, verified):
  - **CSU qualitative 2027 discussion: Thu 2026-12-10.** Archive it (qualitative, not scored).
  - TSR December/April 2027 forecasts: dates TODO-VERIFY.
  - **CSU first full 2027 outlook: Thu 2027-04-08** (Group A).
  - NOAA 2027 May outlook: date TODO-VERIFY (Group B).
  - CSU June 2027 update: date to be announced in CSU's April 2027 forecast (Group B if in window).

---

## 9. Plug-in slot: our ocean model
9.1 Our model enters as forecaster `ours-<modelname>`, `kind: "ours"`. It MUST submit through the same ledger (§8) under the same rules and get no special treatment. Hindcasts go to Track H, the 2027 forecast to Track R.
9.2 Hurricane track: it submits ACE quantiles and tercile probabilities, and optionally counts and Greater Antilles ACE.
9.3 **Conditions track:** it submits C1, C1r, C2 and C3 (§2.4) as quantiles. Scoring: MAE and QS7 skill vs (a) the expanding-mean climatology of each variable, (b) persistence of the latest monthly anomaly before T_c, (c) dynamical benchmarks:
  - ECMWF SEAS5 via the Copernicus C3S seasonal datasets (https://cds.climate.copernicus.eu/datasets/seasonal-monthly-single-levels and `.../seasonal-monthly-pressure-levels`, verified pages), ensemble mean and quantiles.
  - The C3S multi-system ensemble (same datasets). The systems included and their hindcast periods: TODO-VERIFY. Some systems' hindcasts start in 1993 (audit §4.1), so mixed sources MUST be listed per year.
  - NMME (https://www.cpc.ncep.noaa.gov/products/NMME/, verified; data via IRI Data Library https://iridl.ldeo.columbia.edu/SOURCES/.Models/.NMME/, verified to exist). Variable names, models, hindcast/real-time split: TODO-VERIFY.
  - Start date [OPEN-8]: the primary benchmark is the latest initialisation **publicly released before T_c** (expected March 1; release dates TODO-VERIFY). The April-1 initialisation is a labelled "information-advantaged" reference.
  - Dynamical hindcasts are reforecasts, not real-time products, so they are Track H. Real-time archives of these systems go to Track R only for the years when they were really issued and archived (TODO-VERIFY availability).
9.4 Conditions skill MUST NOT be presented as hurricane skill. The page states that better ASO conditions forecasts do not guarantee better ACE forecasts.
9.5 Leave-future-out training is required (§6.4). The training data and its cutoff are declared in `model.version` metadata.

---

## 10. Known limitations (MUST be on the page)
10.1 **Basin ACE is not landfall or loss.** NOAA says its outlook is not a landfall forecast. 2026 had one hurricane (Isaias) and it made US landfall (audit §2). Insurers and parametric buyers (for example CCRIF) need exposure-relevant metrics. The Greater Antilles ACE is only a first, exploratory step, and Haiti alone sees too few hurricanes per year to score. How CCRIF defines its triggers: not verified.
10.2 **Small sample:** n ≤ 34 seasons (CSU Group A real-time: 31), autocorrelated and heavy-tailed. Most rank gaps will not be significant (§7.8).
10.3 **Observation revisions:** HURDAT2 is revised over time and 2026 is provisional (§3.2). Scores are tied to a pinned vintage.
10.4 **Reanalysis and SST vintages:** hindcast predictors use modern data versions (exceptions E-1 to E-4). Track H is therefore optimistic relative to real time.
10.5 **Unequal information:** Group A entries span about 15 days of information. CSU's April 8 release has about a week more data than our April 1 entries. This is disclosed, not corrected.
10.6 **Derived distributions:** Tier 2 converts point forecasts and ranges with an assumption the issuer did not make.
10.7 **Method changes:** issuers changed methods (CSU 2019, CSU 2026, NOAA 2026), so long-run averages mix different systems.
10.8 **Regression baseline ≠ NOAA's model** (§6.3.6).

---

## Appendix A. `config/protocol.yaml` defaults (to be locked)
```yaml
protocol_version: "1.0.0"
lock_instant_utc: "2027-04-01T00:00:00Z"
ace:
  status_set: ["TS", "SS", "HU"]          # OPEN-1
  synoptic_hours: ["0000", "0600", "1200", "1800"]
  min_wind_kt: 34
  scale: 1.0e-4
counts: {mh_min_wind_kt: 96}
regions:
  greater_antilles: {lat: [16.0, 24.0], lon: [-86.0, -64.0]}   # OPEN-2, half-open
  hispaniola:       {lat: [17.0, 21.0], lon: [-75.0, -68.0]}
  mdr:              {lat: [10.0, 20.0], lon: [-85.0, -20.0]}   # OPEN-3
  nino34:           {lat: [-5.0, 5.0],  lon: [-170.0, -120.0]}
conditions: {season_months: [8, 9, 10], anomaly_base: [1991, 2020], shear_levels_hpa: [200, 850]}
groups:
  A: {start: "04-01T00:00:00Z", end: "04-16T00:00:00Z", cutoff: "04-01T00:00:00Z"}
  B: {start: "05-15T00:00:00Z", end: "06-16T00:00:00Z", cutoff: "06-01T00:00:00Z"}
baselines:
  climatology_primary: {type: expanding_mean, start_year: 1951}    # OPEN-4
  climatology_sensitivity: {type: running_mean, window: 10}
  persistence: {lag: 1}
  regression: {predictors: [nino34_JF, mdr_sst_JF], dataset: ERSSTv5, transform: sqrt, train_start: 1951}  # OPEN-5
monthly_publication_lag_days: 8
scoring:
  primary: {metric: mae_skill, transform: sqrt, reference: climatology_primary, group: A}   # OPEN-6
  terciles: {rule: prior-years-1951}                                                       # OPEN-7
  tier2: {range_coverage_default: 0.70, quantile_levels: [0.05,0.10,0.25,0.50,0.75,0.90,0.95], min_prior_years_for_error_sigma: 10}
  bootstrap: {type: moving_block, block_length: 3, block_length_sensitivity: [1, 5], B: 10000, seed: 20270401, ci: [0.025, 0.975]}
  min_seasons_for_ranking: 10
hindcast_years: [1993, 2026]
conditions_benchmark_init: latest_released_before_cutoff        # OPEN-8
```

## Appendix B. Required automated tests (minimum)
1. ACE fixtures (§2.1.8) reproduced to ±0.05 on the candidate vintage.
2. Synoptic-only filter: an injected 1530 UTC `L` record changes counts if eligible, but never ACE.
3. Status filter: an `EX` record at 80 kt contributes 0.
4. Manifest hash mismatch → hard failure.
5. Leakage perturbation test (§6.5.5) for every Track H forecaster and year.
6. Baseline refit uses only t < Y (assert the max training year = Y−1).
7. Tier 2 worked example (§7.3.6) reproduced to 1e-3.
8. Bootstrap determinism: same seed → identical CIs. Block resampling indices are paired.
9. Ledger: JCS hash reproducible; chain verification fails on any byte edit; schema and V-1 to V-5 enforced.
10. No result file mixes `track` values. No ranking mixes `group` values.

## Appendix C. TODO-VERIFY register
| ID | Item |
|---|---|
| TV-1 | TSR public April-forecast archive: start year and stable URLs |
| TV-2 | NOAA CPC May outlook archive: start year and URL pattern before 2025 |
| TV-3 | NOAA category thresholds and `noaa_median_ref` as stated in each year's outlook |
| TV-4 | CPC RONI construction method; CPC ONI/anomaly base-period practice; data basis of `sstoi.indices` |
| TV-5 | Exact file paths and APIs for ERSSTv5, OISST v2.1, ERA5 monthly pressure levels |
| TV-6 | SEAS5/C3S: systems, hindcast periods, initialisation release dates |
| TV-7 | NMME: models, variables, real-time archive availability, release dates |
| TV-8 | TSR and NOAA 2027 release dates |
| TV-9 | Public git remote for the ledger (to be decided) |
| TV-10 | Whether CSU's statistical-dynamical change took effect in April 2019 exactly (stated in audit §4.1; confirm in CSU April 2019 PDF) |
