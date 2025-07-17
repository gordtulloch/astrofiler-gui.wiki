## 📖 User Guide

### Prerequisites

- Python 3.8 or higher
- FITS files to manage

### Getting Started

1. **Install Astrofiler**  

A. **Clone the repository:**
   ```bash
   git clone https://github.com/gordtulloch/astrofiler-gui
   cd astrofiler-gui
   ```

B. **Set up Virtual Environment and Install dependencies (first run only):**

   ```bash
   # In Linux/Mac:
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```  
   ```bash
   # In Windows:
   python -m venv .venv
   .venv/Scripts/Activate
   pip install -r requirements.txt
   ```
C. **Run the application:**
   ```bash
   # Linux/Mac (using virtual environment):
   .venv/bin/python astrofiler.py
   
   # Windows (using virtual environment):
   .venv\Scripts\python astrofiler.py
   
   # Or activate environment first:
   source .venv/bin/activate  # Linux/Mac
   .venv\Scripts\activate     # Windows
   python astrofiler.py
   ```  

2. **Load Repository**: Use the Config tab to set your FITS file directories. 

**Source Path**: Where new files to be added to the repository are located
**Repository Path**: Where all repository files are moved to

3. **Scan Files**: In the Images tab, click "Load Repo" to scan and catalog your files. You can also rescan your repo using the "Sync Repo" button, clear the Repo (does not delete files) with the "Clear Repo" button (which you can then reload with "Sync Repo") or refresh the list.  

4. **Create Sessions**: In the Sessions tab click on Update Lights and Update Calibrations to create session sets for light and calibration settings. These tie together all images taken in one session and link the most recently updated calibration files to the lights so they can be treated as one unit for processing. Click on Assign Calibration to assign calibration frames to light sessions. Double click on a session to pop up a download dialog that allows you to create a folder of lights and associated calibration frames that can easily be loaded into image processing software like Siril. 

5. **Open Files**: If you have specified an external FITS file viewer (I Like the ASIFitsView program from the ASIStudio product, free from ASI at https://www.zwoastro.com/software/) if you double-click any image it will be opened in that viewer.

### Main Interface

The application features a tabbed interface with six main sections:

#### 🖼️ **Images Tab**
- **Tree View**: Hierarchical display of your FITS files organized by:
  - Object name
  - Filter type
  - Individual files with metadata
- **Columns**: Date, Object, Filter, Exposure, Filename
- **Actions**:
  - **Refresh**: Reload the database and update the view
  - **Double-click**: Open files in your configured external viewer
- **Features**: Collapsible tree structure for easy navigation

#### ⚙️ **Config Tab**
- **Repository Settings**:
  - Set the root directory for FITS file scanning
  - Configure recursive scanning options
- **External Tools**:
  - Configure your preferred FITS file viewer
  - Browse and select executable applications
- **Database Management**:
  - Load Repository: Scan and catalog files
  - Sync Repository: Update existing catalog
  - Update Sessions: Refresh Session groupings

#### � **Session Tab**
- **Session Management**: View and manage automatically created Session groups
- **Light Sessions**: Update and organize light frame Sessions by object
- **Calibration Sessions**: Group bias, dark, and flat calibration files
- **Session Operations**:
  - **Update Lights**: Create sessions for unassigned light frames
  - **Update Calibrations**: Group calibration frames by type and date
  - **Link Sessions**: Automatically link calibration sessions to light sessions
  - **Clear Sessions**: Remove all session records (files remain unassigned)
- **Progress Tracking**: Real-time progress with cancellation support
- **Session Details**: View session IDs, objects, dates, and master calibration assignments

#### �🔄 **Merge/Rename Tab**
- **Session Merging**: Combine related image sessions or rename all sessions of a particular object
- **File Renaming**: Option to update filenames on disk (default: enabled)

#### � **Duplicates Tab**
- **Duplicate Detection**: Automatically identify files with identical content
- **Hash-Based Analysis**: Uses SHA-256 hashing for accurate duplicate detection
- **Hierarchical Display**: View duplicate groups with individual file details
- **Safe Deletion**: Remove duplicate files while preserving the earliest copy
- **Batch Management**: Process all duplicate groups with one action

#### �📋 **Log Tab**
- **Activity Monitoring**: View real-time application logs
- **Error Tracking**: Monitor and troubleshoot issues
- **Log Management**: Clear logs when needed
- **Debugging**: Detailed operation tracking

#### ℹ️ **About Tab**
- **Application Information**: Version and credits
- **Documentation**: Quick reference and help
- **Contact**: Support and contribution information

### Duplicate Management

#### Detecting Duplicates

1. **Automatic Detection**: File hashes are calculated during repository loading
2. **Manual Refresh**: Use the "Refresh Duplicates" button in the Duplicates tab
3. **Hash-Based Comparison**: SHA-256 hashes ensure accurate duplicate detection

#### Managing Duplicates

1. **View Duplicates**: Navigate to the **Duplicates** tab
2. **Review Groups**: Expand duplicate groups to see individual files
3. **Safe Deletion**: Click "Delete Duplicate Files" to remove extras
4. **Preservation**: The earliest file (by date) is always kept

#### Duplicate Detection Features

- **Content-Based**: Uses file content hashing, not just filenames
- **Batch Processing**: Process all duplicate groups simultaneously
- **Confirmation Dialog**: Requires explicit user confirmation before deletion
- **Progress Feedback**: Shows number of files that can be removed
- **Error Handling**: Graceful handling of file system errors

### Command Line Processing

In the commands folder there are the following command line utilities:
- **LoadRepo.py** - load the repository from the incoming folder
- **CreateSessions.py** - process any files that do not have sessions applied
- **LinkSessions.py** - link lights to calibration files 

These files can be loaded into crontab (Linux) or Task Scheduler (Windows) to automatically register new images in the repository, combine them into sessions and link the appropriate calibration files. 

For example, to run LoadRepo.py daily at 10am when imaging operations are complete via cron, do the following in Linux:

`crontab -e`

`0 10 * * * /home/user/astrofiler-gui/.venv/bin/python /home/user/astrofiler-gui/commands/LoadRepo.py`

**Complete Workflow Example:**
```bash
# Load repository at 10:00 AM  
0 10 * * * /home/user/astrofiler-gui/.venv/bin/python /home/user/astrofiler-gui/commands/LoadRepo.py

# Create sessions at 10:30 AM (after files are loaded)
30 10 * * * /home/user/astrofiler-gui/.venv/bin/python /home/user/astrofiler-gui/commands/CreateSessions.py

# Link sessions at 11:00 AM (after sessions are created)
0 11 * * * /home/user/astrofiler-gui/.venv/bin/python /home/user/astrofiler-gui/commands/LinkSessions.py
```

**LoadRepo.py Usage:**
```bash
# Basic usage (loads from source to repository as configured in astrofiler.ini)
python commands/LoadRepo.py

# Verbose output
python commands/LoadRepo.py -v

# Sync mode (register files without moving them)
python commands/LoadRepo.py -n

# Override source folder
python commands/LoadRepo.py -s /path/to/incoming/fits/files

# Use custom configuration file
python commands/LoadRepo.py -c /path/to/custom.ini
```

**CreateSessions.py Usage:**
```bash
# Create both light and calibration sessions
python commands/CreateSessions.py

# Verbose output
python commands/CreateSessions.py -v

# Only create light sessions
python commands/CreateSessions.py -l

# Only create calibration sessions
python commands/CreateSessions.py -C
```

**LinkSessions.py Usage:**
```bash
# Link calibration sessions to light sessions
python commands/LinkSessions.py

# Verbose output
python commands/LinkSessions.py -v

# Custom config file
python commands/LinkSessions.py -c /path/to/config.ini
```
