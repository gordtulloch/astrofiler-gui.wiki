# Chapter 4: Image Operations

The **Images** view is where you browse the catalog, import data, download from supported telescope sources, and perform file-level operations.

AstroFiler’s philosophy is “database as catalog, repository as source of truth”. Most operations either:

- Import new files into the repository and register them in the database, or
- Re-scan what is already in the repository and reconcile the database.

## Images View Layout

At the top of the view you will typically see:

- **Regenerate**: rebuild the database catalog from the repository
- **Load New**: import new files from the Source Path into the repository
- **Download**: open the smart telescope download dialog

And controls for:

- **Search**: filters by object name
- **Sort by**: Object / Date / Filter
- **Show**: Light Frames Only / All Frames / Calibration Frames Only
- **Show Deleted**: include files marked deleted in the database

The main tree lists parent group rows (Object/Date/Filter depending on sort mode) and child rows (individual files).

## Importing New Files (Load New)

Use **Load New** when you have new data arriving in your Source Path.

Typical import pipeline:

1. Scan the Source Path for supported files
2. Convert XISF to FITS if needed
3. Read FITS headers and normalize key metadata
4. Rename files to a descriptive, metadata-driven name
5. Move files into the repository folder structure
6. Register/update database entries

If you plan to apply header standardization rules (Field Mappings), it is best to configure them before a large import so filenames and folders are consistent from the start.

See:

- Chapter 2: FITS keywords and frame types
- Chapter 8: Field Mappings

## Rebuilding the Catalog (Regenerate)

Use **Regenerate** when:

- You already have files in the repository and want AstroFiler to (re)discover them
- You restored files from backup and want the database updated
- You suspect the database is out of sync with the repository

In this mode, AstroFiler should *not* rename or move files. It scans and registers what exists.

## Browsing and Viewing Files

### Double-click to View

Double-click a file row to open it in the configured external FITS viewer.

### Right-click Context Menu

Right-click a file row (child item) for:

- **View**: open in external viewer
- **Delete**: mark as deleted

Important: in the current GUI implementation, **Delete** performs a *soft-delete*:

- The file is marked as deleted in the database.
- The file remains on disk.
- The file is hidden from view unless **Show Deleted** is checked.

## Local vs Cloud Indicators

The file list includes:

- A **Local** icon when the file exists on disk.
- A **Cloud** icon when the database record has a cloud URL (`fitsFileCloudURL`).

Cloud URLs are managed via Cloud Sync (Chapter 7).

## Notes on Compression

AstroFiler supports FITS *internal* compression for compatibility with common astrophotography tools.

Reference: `docs/Archive/COMPRESSION_STRATEGY.md`.
