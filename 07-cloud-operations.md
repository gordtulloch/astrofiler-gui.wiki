# Chapter 7: Cloud Operations

AstroFiler includes cloud synchronization features intended to back up your repository and track cloud locations per file.

In v1.2.0, **Google Cloud Storage** is the primary supported cloud backend.

## What Cloud Sync Does (and Does Not Do)

Cloud Sync is designed to:

- Upload repository files to cloud storage
- Optionally download missing files (depending on profile)
- Track cloud URLs in the database (`fitsFileCloudURL`)
- Avoid duplicates using hash-based checks

Cloud Sync is not a replacement for offline backups. Treat it as one layer in a data safety strategy.

## Where Cloud Features Live

- **Tools → Configuration → Cloud Sync tab**: configure bucket/auth/profile
- **Tools → Cloud Sync...**: run Analyze and Sync
- CLI automation: `python commands/CloudSync.py`

## Core Concepts

### Cloud URL Tracking

For every file AstroFiler can track a cloud URL in the database (field: `fitsFileCloudURL`). This enables:

- “Local vs Cloud” status indicators in Images
- Future remote access features

### Directory Structure Preservation

Cloud Sync preserves your repository structure by storing objects under paths that match their repository-relative location.

## Google Cloud Storage Setup (First Time)

This section is adapted from the archived Cloud Services guide.

### 1) Create a Google Cloud Project

1. Open Google Cloud Console.
2. Create a new project (for example, “astrofiler-backup”).

### 2) Enable Cloud Storage API

1. APIs & Services → Library
2. Enable “Cloud Storage API”.

### 3) Create a Bucket

1. Cloud Storage → Buckets → Create
2. Choose a globally unique name (bucket names are global)
3. Choose location and storage class
4. Use uniform access control

### 4) Create a Service Account and Key

1. IAM & Admin → Service Accounts → Create
2. Grant “Storage Object Admin” (or a least-privilege equivalent)
3. Create and download a JSON key file
4. Store the key securely (treat it like a password)

## Configure AstroFiler

Open **Tools → Configuration → Cloud Sync**.

Set:

- **Bucket URL**: bucket name (optionally with `gs://` prefix)
- **Authentication File**: path to the service account JSON key
- **Sync Profile**: Backup or Complete

These values are saved into `astrofiler.ini` and used by both the GUI and CLI.

## Analyze vs Sync

### Analyze

Analyze typically:

1. Lists objects in the bucket
2. Compares them with the local database
3. Updates `fitsFileCloudURL` for matches
4. Optionally identifies duplicates in the bucket (hash grouping)

Use Analyze when:

- You want a report before syncing
- You suspect cloud URLs are missing/out of date
- You want duplicate/storage optimization information

### Sync

Sync performs upload/download operations according to the selected profile.

## Sync Profiles

### Backup (Recommended for Initial Backup)

- One-way upload
- Uploads local files missing from cloud
- Preserves directory structure

### Complete

- Bidirectional behavior
- Uploads files without cloud URLs
- Downloads missing files (depending on implementation details)

## Duplicate Avoidance

AstroFiler’s cloud sync includes hash-based checks (MD5 in cloud metadata) to avoid unnecessary uploads and to detect identical content stored under different names.

## Command-Line Cloud Sync

You can run Cloud Sync non-interactively for automation.

Examples:

```bash
python commands/CloudSync.py                 # use configured profile
python commands/CloudSync.py --analyze       # analysis only
python commands/CloudSync.py -p backup -v    # force backup profile
python commands/CloudSync.py -p complete -y  # force complete profile, auto-confirm
```

Important flags (see `--help` for the authoritative list):

- `-p/--profile`: `backup` or `complete`
- `-a/--analyze`: analyze only
- `-y/--yes`: auto-confirm for scheduled runs
- `-c/--config`: alternate config file

## Reference

This chapter is derived from:

- `docs/Archive/Cloud Services.md`
- `docs/Archive/Command Line.md` (CloudSync section)
- `docs/Archive/Commands_README.md`
