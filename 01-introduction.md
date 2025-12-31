# Chapter 1: Introduction

AstroFiler is an astronomical image file management tool for FITS-based workflows. It helps you import imaging data, extract metadata from FITS headers, rename and organize files into a consistent repository structure, and track everything in a local database so you can search, group, and process your data reliably.

This manual targets AstroFiler v1.2.0 (development). If you are using a different version, some menus or options may differ.

## What AstroFiler Manages

AstroFiler is built around a few core ideas:

- **Incoming source folder**: Where new files arrive (camera downloads, telescope downloads, etc.).
- **Repository**: The organized storage location managed by AstroFiler.
- **Database**: A local catalog (SQLite) used for fast searching, grouping, and tracking metadata (sessions, cloud URLs, hashes, quality metrics, etc.).
- **FITS metadata**: AstroFiler relies on FITS header keywords (such as `OBJECT`, `TELESCOP`, `INSTRUME`, `FILTER`, `EXPTIME`) to name and file images.

AstroFiler supports FITS files and can also import XISF files by converting them to FITS during import (see Chapter 2).

## Typical Workflow

A common end-to-end workflow looks like this:

1. Configure your **Source Path** and **Repository Path**.
2. Bring files into the repository:
   - Use **Load New** (moves and organizes new files), or
   - Use **Regenerate** / sync tools if you already have an organized repository.
3. Review files in **Images**.
4. Generate and manage observation groupings in **Sessions**.
5. Optionally:
   - Apply **Field Mappings** to standardize metadata.
   - Remove **Duplicates**.
   - Merge/rename object names in **Merge Objects**.
   - Use Cloud Sync and/or command line automation.

## GUI Overview

AstroFiler’s main window exposes:

- **View** menu:
  - Images
  - Sessions
  - Statistics
  - Log
- **Tools** menu:
  - Field Mappings
  - Cloud Sync
  - Merge Objects
  - Duplicates
  - Configuration
- **Help** menu:
  - Wiki (online help)
  - About

The most common daily work happens in the **Images** and **Sessions** views.

## Safety and Data Integrity

AstroFiler can move/rename files and can also modify FITS headers (depending on your configuration and actions). Before using it on irreplaceable data:

- Test with a small sample dataset.
- Ensure you have backups.
- Decide whether you want AstroFiler to write header changes back to disk (Configuration → “Save Modified Headers”).

## Where to Go Next

- If you are new to FITS metadata, read [Chapter 2](https://github.com/gordtulloch/astrofiler-gui/wiki/02-fits-files-primer).
- If you want to get running quickly, jump to [Chapter 3](https://github.com/gordtulloch/astrofiler-gui/wiki/03-quick-start).
