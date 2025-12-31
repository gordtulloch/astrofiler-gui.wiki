# Chapter 8: Field Mappings

Field Mappings allow you to standardize FITS header values (and optionally update files on disk and reorganize the repository) so your catalog stays consistent.

Open **Tools → Field Mappings...**.

## What a Mapping Is

A mapping is:

- **Card**: the FITS keyword (e.g., `TELESCOP`, `INSTRUME`, `FILTER`, `OBJECT`)
- **Current**: a value to match (or empty for a default mapping)
- **Replace**: the standardized value you want

Example use cases:

- Normalize telescope names: “Seestar”, “SEESTAR S50”, “S50” → “SEESTAR”
- Fix missing/unknown filter values
- Standardize object names for better grouping

## Options

Mappings can be applied to:

- FITS headers on disk
- Database records
- Repository folder structure (when telescope/instrument mappings change)

## When to Use Mappings

- Before a big import (so new files are named correctly)
- After a device/software change that altered FITS header values
- Any time the catalog shows fragmentation due to inconsistent metadata
