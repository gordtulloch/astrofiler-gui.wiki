# Chapter 2: FITS Files Primer

FITS (Flexible Image Transport System) is the standard file format used in astronomy for storing images and related metadata.

AstroFiler uses FITS headers as its source of truth for:

- Naming files (object, telescope, instrument, filter, exposure, binning, temperature)
- Filing images into a consistent repository structure
- Grouping images into sessions
- Matching calibration frames (bias/dark/flat) to light sessions

## FITS Basics

A FITS file typically contains:

- One or more HDUs (Header/Data Units)
- A header: a list of keyword/value pairs (cards)
- Image data: usually a 2D array for a single-frame image

AstroFiler primarily reads the primary HDU and/or the first image HDU.

## FITS Header Keywords AstroFiler Cares About

The exact headers present depend on your capture software and telescope system, but AstroFiler commonly uses:

- `OBJECT`: target name (e.g., M31, NGC7000)
- `IMAGETYP` / `FRAME`: frame type (Light/Dark/Bias/Flat)
- `TELESCOP`: telescope name/model
- `INSTRUME`: camera name/model
- `FILTER`: filter name (L/R/G/B/Ha/OIII/SII, etc.)
- `EXPTIME`: exposure time in seconds
- `DATE-OBS`: capture start time
- `XBINNING`, `YBINNING`: binning factors
- `CCD-TEMP` (or equivalent): sensor temperature
- `GAIN`, `OFFSET` (if provided)

If a keyword is missing or contains inconsistent values, AstroFiler can standardize it using Field Mappings (see Chapter 8).

## Frames: Light, Dark, Bias, Flat

- **Light**: your sky exposure.
- **Dark**: same exposure time and temperature as lights; used to subtract thermal signal.
- **Bias**: shortest possible exposure; used to capture read noise/offset.
- **Flat**: illumination correction; must match optical path and filter.

AstroFiler’s session matching generally expects:

- Bias: match telescope/imager/binning (and often gain/offset)
- Dark: bias criteria + exposure time + temperature within tolerance
- Flat: bias criteria + filter

## XISF Note

AstroFiler can import XISF by converting it to FITS during import.

- UI: Images → **Load New**
- CLI: `python commands/LoadRepo.py`

For deeper details see the archived reference: `docs/Archive/XISF Processing.md`.
