# Forecast receipts

This repository is the public hash-and-timestamp ledger for the 2027 seasonal Atlantic hurricane forecast scorecard. It holds SHA-256 hashes (and, later, OpenTimestamps attestations) of the pre-registration protocol and of the source files behind the real-time forecast archive, so anyone can check that those files have not been quietly changed.

## What this is (and is not)

This is a transparency product. It is not a claim to be the first, only, or novel verification of seasonal hurricane forecasts. Cross-group skill scoring already exists: Tropical Storm Risk reports skill of TSR, CSU and NOAA public outlooks; CSU publishes yearly verification reports; and Klotzbach et al. 2019 compares agencies. What this project is building is an open, pre-registered, reproducible cross-group scorecard with fixed rules and uncertainty ranges.

The scorecard covers Atlantic basin seasonal activity, measured as Accumulated Cyclone Energy (ACE). It is not a landfall, loss, or parametric-trigger forecast verification.

## What is in this repository

- `protocol/` — the full text of protocol versions 0.1.0, 0.2.0, 0.2.1, 0.2.2 and 0.2.3 (UTF-8, LF line endings). SHA-256 hashes of those exact bytes are recorded in `ledger/protocol-hashes.jsonl`.
- `CHANGELOG.md` — the same version history in plain language.
- `ledger/source_hashes.csv` — SHA-256 hashes of the 70 Track R (real-time, as-issued) CSU and NOAA source files, with the source URL and the time each file was retrieved. The original PDFs and HTML pages are kept privately; they are not in this repository.
- `archive/forecasts/` — the 70 transcribed archive records (JSON). These are the public transcripts, not the binaries.

Scoring code, configuration, data grids, and the original source files stay in a private workspace. This ledger repository is hashes, protocol text, and records only.

## No Wayback snapshots

There are no Internet Archive or Wayback Machine snapshots of forecast pages in this project. A source is archived by keeping a local copy, recording its SHA-256 here, committing that hash to this public repository, and (later) timestamping the commit with OpenTimestamps.

## How to verify a file hash

To check a protocol file:

```
sha256sum protocol/preregistration-v0.2.3.md
```

Compare the result with the `file_sha256` field for that version in `ledger/protocol-hashes.jsonl`. Each line also records `prev_sha256`, the hash of the previous version, so the chain can be walked back to 0.1.0.

To check a source file you have independently downloaded, compute its SHA-256 and compare it with the matching row in `ledger/source_hashes.csv`.

## How to verify with OpenTimestamps

OpenTimestamps anchors a file's hash in the Bitcoin blockchain, which gives an independent "not later than" time. The client is documented at https://opentimestamps.org/ and https://github.com/opentimestamps/opentimestamps-client.

Once `.ots` proof files are added to this repository (they are not in this initial commit), you can verify a ledger file like this:

```
ots verify ledger/protocol-hashes.jsonl.ots
ots verify ledger/source_hashes.csv.ots
```

A pre-registered 2027 forecast entry will count only if `ots verify` shows an attested time at or before 2027-04-01T00:00:00Z. Those 2027 ledger entries, `LOCK.txt`, and the `.ots` proofs will be added in later commits, before the lock. They are not part of this commit.

This repository: https://github.com/NiqueDaSneak/forecast-receipts

Maintained by Dom Clemmer.
