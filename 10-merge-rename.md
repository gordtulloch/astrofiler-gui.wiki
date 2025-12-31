# Chapter 10: Merge / Rename Functions

AstroFiler includes a merge tool to consolidate object names.

Open **Tools → Merge Objects...** (or switch to the Merge view).

## What Merge Does

- Changes database records from one object name to another.
- Optionally renames/moves files on disk.
- Optionally updates FITS headers to reflect the new object name.

## Recommended Workflow

1. Use **Preview Changes** first.
2. Decide whether to rename/move files on disk.
3. Execute merge.

Common use cases:

- Consolidate variations: “M 31”, “M31”, “Andromeda” → “M31”
- Fix typos or inconsistent naming
