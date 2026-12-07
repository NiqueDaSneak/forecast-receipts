# Changelog

This is the public history of the pre-registration protocol. Each version is a frozen file in `protocol/`. The SHA-256 of that file, the hash of the previous version, and a short reason are also recorded in `ledger/protocol-hashes.jsonl`. Dates below are 2026-12-06 (UTC date; the drafts were written in America/New_York).

## 0.1.0 (2026-12-06) — initial draft

The first written protocol (`0.1.0-draft`). It defines the scorecard's targets, data rules, issue-date groups, tracks, baselines, scoring, and the 2027 ledger, and it lists eight open decisions still to be resolved before lock.

## 0.2.0 (2026-12-06) — frozen for the data build

Supersedes 0.1.0. The eight decisions are recorded as approved. Decisions 1-7 stay the recommended defaults from the draft. Decision 8 is revised: the conditions-track benchmark is the NMME March initialisation plus the latest SEAS6 run that is publicly released before lock; SEAS5 is historical only; April initialisations are shown only as an information-advantaged reference.

This version also adds verified release-lag notes for C3S, NMME and SEAS6, a coverage rule and August-September conditions targets (because some seven-month runs never reach October), a fixed climatology window for conditions, a public-impact language appendix, and tests T-11 to T-16. The ACE definition, data pinning, groups, tracks, baselines, scoring and ledger rules are otherwise unchanged.

## 0.2.1 (2026-12-06) — clarifications from the data build

Supersedes 0.2.0, which is left unchanged. Season assignment for headline scoring is `storm_id`: a storm's entire ACE, including records after 31 December, counts to the year in its HURDAT2 identifier. Assignment by calendar year of each record is kept only as a labelled sensitivity. The 2005 fixture under `storm_id` is 250.13, not 245.3 (that figure was the sensitivity value). All latitude/longitude boxes are half-open, a grid cell is inside only if its centre is inside, and spatial means use cosine-latitude weights. Provisional-season ACE from ATCF b-decks uses numbered storms only; invest decks are skipped.

## 0.2.2 (2026-12-06) — clarifications from step 2 of the data build

Supersedes 0.2.1, which is left unchanged. Every forecaster, CSU included, is scored against the `storm_id` truth series; an issuer's own "observed" column is never the verifying value. The predictand is full-season ACE, including pre-season storms, and baselines must not use ACE already observed in the target year. An unverified CSU 2026 ACE range of 49-141 is removed; CSU 2026 is point-only, and a point-only Tier 2 rule is defined. If NOAA states no numeric median, the HURDAT2 median over NOAA's stated base period is used and flagged. Coverage ranges use the midpoint. A formal archive-record schema is added: the issue time is 00:00 UTC of the PDF-printed date. The running 10-year climatology is point-only and is not used in Tier 2. The primary CSU April ACE comparison is 2007-2026 (20 seasons), not a 31-season window. PDF-printed dates are authoritative; four date mismatches must be flagged. Skill versus the strongest baseline is reported alongside the primary metric (skill versus expanding climatology), which is not switched after seeing hindcast results.

## 0.2.3 (2026-12-06) — archiving decision and spot-check clarifications

Supersedes 0.2.2, which is left unchanged. There are no Internet Archive or Wayback snapshots. A source is archived by a local copy, its SHA-256 in this public ledger, and (later) an OpenTimestamps attestation of the ledger commit. The `wayback_url` field remains in the schema and must stay empty (JSON null).

`date_mismatch` is split into two kinds: listing date versus PDF date (April 2009 and April 2015), and a June PDF that prints an April date different from that year's April PDF (June 2017 and June 2024). NOAA 2002 records coverage separately by variable (85% for hurricanes, 70% for major hurricanes); ACE in that year has no stated coverage and is Tier 1 only. CSU April 2016 may also be scored, as a labelled sensitivity, on the issued April column (ACE 90) instead of the headline total of 93 that includes January's Hurricane Alex. Automated `verified_by` values must be labelled as automated; `human_verified_by` is a separate field and may be empty.
