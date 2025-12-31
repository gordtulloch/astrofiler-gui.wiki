# Chapter 5: Session Management

Sessions are AstroFiler’s way to group related files (lights and calibrations) into observation “units” you can process and manage together.

## Sessions View

The Sessions view displays a tree:

- Object name (parent)
  - One or more sessions (children)

Calibration sessions are typically grouped under:

- Bias
- Dark
- Flat

## Regenerate Sessions

Click **Regenerate** to rebuild sessions. The intent is:

1. Clear existing sessions
2. Create light sessions by grouping light frames
3. Create calibration sessions for bias/dark/flat
4. Link appropriate calibrations to each light session

Matching generally considers telescope, camera, binning, gain/offset (if present), temperature tolerances, filter matching for flats, and date proximity.

## Session Context Menu

Right-click a light session to access operations such as:

- **Check out**: create a working directory with links organized for processing
- **Calibrate**: calibrate light frames using available masters
- **Stack** / **Stack (photometric)**: stack frames and open result in external viewer
- **Regenerate Thumbnail**: regenerate thumbnail from the most recent stack output

Some actions appear only when they are applicable (for example, master-related actions for calibration sessions).

## Auto-Calibration

The **Auto-Calibration** button runs analysis and can create master frames and calibrate sessions using Siril integration.

Reference materials:

- `docs/Archive/Enhanced_Quality_Analysis.md`
- `docs/CHANGE_LOG.md` (v1.2.0)
