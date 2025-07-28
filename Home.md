![Astrofile icon](/astrofiler.ico) 

# AstroFiler

**A comprehensive astronomical image file management tool**

[![Python3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://python.org)
[![PySide6](https://img.shields.io/badge/GUI-PySide6-green.svg)](https://doc.qt.io/qtforpython/)
[![AstroPy](https://img.shields.io/badge/astronomy-AstroPy-orange.svg)](https://www.astropy.org/)

AstroFiler is a powerful Python application designed for astronomers and astrophotographers to efficiently manage, organize, and catalog their FITS image files. With an intuitive graphical interface, it provides tools for batch processing, file organization, metadata extraction, and session analysis.

**NOTE**: DO NOT USE THIS ALPHA VERSION ON PRODUCTION DATA. For testing I created two folders REPOSITORY.incoming.test and REPOSITORY.test so I could copy data into the incoming folder and run the Load Repo function, which copies data to the Repository.  You can then easily see the result. Load Repo does a lot of work so it runs at about 100gb/hr of FITS data. Alternatively you can specify an existing repository and Sync Data, which is much faster and makes no changes to the data.

## ✨ Features

### 🗂️ **File Management**
- **Repository Scanning**: Recursively scan directories for FITS files, rename to a descriptive name, and move into a centralized repository
- **Batch Processing**: Process multiple files with progress tracking
- **File Organization**: Automatically organize files based on metadata
- **Object Merging**: Merge and rename objects across the repository with automatic file and header updates
- **Duplicate Detection**: SHA-256 hash-based duplicate file identification
- **Duplicate Management**: Safely remove duplicate files while preserving one copy
- **Command Line Utilities**: Critical functions exposed as command line utilities to facilitate use of scripts and crontab

### 📊 **Metadata & Analysis**
- **FITS Header Extraction**: Automatically extract and catalog metadata
- **Object Identification**: Track astronomical targets and sessions
- **Date/Time Analysis**: Organize by objects, observation dates, instruments, and cameras
- **File Integrity**: SHA-256 hashing for duplicate detection and verification
### 🛠️ **Tools & Integration**
- **External Viewer Support**: Launch your favorite FITS viewer directly from Astrofile

### 📈 **Session Management**
- **Session Detection**: Automatically group lights and calibration images
- **Session Operations**: Create, update, and clear session groupings
- **Session Linking**: Automatically link calibration sessions to light sessions
- **Session Export**: Export Lights and Calibration files ready for SIRIL processing

## 🆕 Recent Updates

### Enhanced Merge/Rename Functionality
- **FITS Header Updates**: When files are renamed, OBJECT headers are automatically updated to match
- **Directory Structure Management**: Files are moved to correct directory hierarchy based on new object names
- **Comprehensive Error Handling**: Detailed logging and error reporting for all merge operations
- **Audit Trail**: FITS headers include comments documenting changes made by Astrofiler

### Advanced Session Matching
- **Session-Level Metadata**: Enhanced database schema with equipment and acquisition settings
- **Sophisticated Calibration Matching**: Matches calibration frames based on telescope, instrument, binning, gain, offset, exposure, temperature, and filter
- **Temperature Tolerance**: Dark frame matching includes ±5°C CCD temperature tolerance

### Streamlined Session Management
- **One-Click Regeneration**: Consolidated "Regenerate" button performs complete session rebuild
- **Multi-Phase Progress**: Real-time progress tracking across all session operations
- **Session Checkout**: Export sessions to external processing tools with symbolic links and ready-to-use scripts
- **Non-Destructive Operations**: All session management preserves original files



