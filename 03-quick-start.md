# Chapter 3: AstroFiler Quick Start

This chapter walks through a typical “first successful run” using the GUI.

## Before You Start: Installation

AstroFiler is a Python application. The recommended approach is to use the platform install scripts in the `install/` folder, which set up Python (if needed), create a virtual environment, install dependencies from `requirements.txt`, and create launchers.  NOTE: Windows users can use the SETUP.EXE program to do this - click [here](https://github.com/gordtulloch/astrofiler-gui/releases/download/V1.2.0/setup.zip) to download. Unzip the file and run SETUP.EXE. Users who wish to install with SETUP.EXE still need Git for future updates!

For all other platforms you must install git (see [www.git.org](https://git-scm.com/)) and from a command line run the following to copy the Python code to your computer from a command line (e.g. Powershell in Windows, bash in Linux, zsh on Mac):


```bash
git clone https://www.git.com/gordtulloch/astrofiler-gui.git
```

Then change into the install directory for example:
```
cd astrofiler-gui 
```

Once you have done that please see platform specific instructions below.

### Windows

**Option 1: PowerShell (recommended)**

```powershell
# Optional: Run PowerShell as Administrator
.\install\install.ps1
```

**Option 2: Command Prompt**

```cmd
install\install.bat
```

### Linux

```bash
chmod +x install/install.sh
./install/install.sh
```

### macOS

```bash
chmod +x install/install_macos.sh
./install/install_macos.sh
```

### Manual Installation (all platforms)

Use this if the install scripts are not suitable for your system.

1. Install Python 3.8+.
2. Create a virtual environment:

	```bash
	python -m venv .venv
	```

3. Activate the virtual environment:

	- Windows:

	  ```cmd
	  .venv\Scripts\activate
	  ```

	- Linux/macOS:

	  ```bash
	  source .venv/bin/activate
	  ```

4. Install dependencies:

	```bash
	pip install -r requirements.txt
	```

5. Launch AstroFiler:

	```bash
	python astrofiler.py
	```

Note: The platform launchers created by the install scripts may include an auto-update step when AstroFiler starts (for git-based installs).

## 1) Configure Paths

Open **Tools → Configuration** and set:

- **Source Path**: where new files arrive
- **Repository Path**: where AstroFiler will organize files
- Optional: **FITS Viewer** and **Siril CLI** paths

Click **Save Settings**.

## 2) Import Files

Go to **Images**.

- **Load New**: imports from Source Path, extracts FITS metadata, renames files, and moves them into the Repository. Note that using incoming paths like D:\ is fine and will import all FITS files on D: only. This is a great way to scan for FITS files on disks!
- **Regenerate**: re-scans the Repository and rebuilds the database catalog (does not move files).

Tip: If you already have a repository folder structure created by Astrofiler, start with **Regenerate**.

## 3) Verify in Images

In **Images**, use:

- Search box to filter by object
- Sort by Object/Date/Filter
- “Show” filter to view light-only vs calibration-only

Double-click a file to open it in your external FITS viewer (if configured).

## 4) Create Sessions

Go to **Sessions** and click **Regenerate**. This performs a full rebuild:

1. Create/update light sessions
2. Create/update calibration sessions
3. Link matching calibrations to light sessions

## 5) Optional Next Steps

- Standardize metadata with **Tools → Field Mappings** (Chapter 8)
- Remove duplicates (Chapter 9)
- Merge/rename object names (Chapter 10)
- Use automation via CLI (Chapter 11)
