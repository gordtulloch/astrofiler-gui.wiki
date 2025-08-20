# Development Roadmap for Astrofiler

Updated Development Roadmap for Astrofiler (As of: 8/20/2025)

*V1.0.0*  Basic functions to load and manage repositories, merge objects, create sessions, match sessions for lights and calibrations, and sign out sessions for processing. Released 08/2025.

*V1.1.0*  Auto-calibration of light frames if calibration frames are detected, calibration master frames, SeeStar auto-downloads, handling for specific FITS situations (DWARF III), mapping of fields for defaults/correction. Expected 09/2025.

*V1.2.0*  Checkin function to add processing artifacts to the repo, XISF/TIF/JPG support, sample stacks of objects/thumbnail generation, mosaic support, denoising of sample stacks, email to end user with nightly results, GCS image repository support (auto-archiving and offline storage of calibration frames after master created). Expected 11/2025.

*V1.3.0* Photometry support using Siril photometry functions. Auto-generation of image sequences to generate light curves for specified variable stars in the repo. Expected 01/2026

*V1.4.0* Exoplanet transit support. Auto-generation of light curves for exoplanet observations in repo. Expected 03/2026.


Any feature requests will be considered for slotting into one of these versions. Bug fixes will be minor releases (1.0.1). V1.1.0 expected in early September.