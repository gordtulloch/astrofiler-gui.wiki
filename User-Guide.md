## 📖 User Guide

### Prerequisites

- Python 3.8 or higher
- FITS files to manage

### Getting Started

1. **Install Astrofiler**  

A. **Clon**Important Notes:**
- This operation cannot be undone - always backup your data first
- FITS headers are only modified when files are actually renamed on disk
- The operation will create new directory structures as needed
- Progress is shown for large operations and can be cancelled if needed

#### 📅 **Sessions Tab**

The Sessions tab provides session management functionality for organizing your FITS files into logical observing sessions and linking them with appropriate calibration frames.

**Key Features:**
- **Session Organization**: View all observing sessions grouped by object name
- **Hierarchical Display**: Sessions organized by object with linked calibration frames shown
- **Session Regeneration**: One-click regeneration of all session data
- **Session Checkout**: Create symbolic links for processing in external tools like Siril
- **Comprehensive Progress Tracking**: Real-time feedback for all operations

**How to Use:**

1. **View Sessions**: The Sessions tab displays a hierarchical tree view of all observing sessions:
   - **Top Level**: Object names (e.g., "Andromeda", "M42", "Bias", "Dark", "Flat")
   - **Session Level**: Individual observing sessions with date, telescope, and instrument
   - **Calibration Links**: Shows linked bias, dark, and flat sessions for light sessions

2. **Regenerate Sessions**: Click the "Regenerate" button to completely rebuild all session data:
   - **Step 1**: Clears all existing session records (preserves FITS files)
   - **Step 2**: Creates new light sessions by grouping files by object and date
   - **Step 3**: Creates new calibration sessions for bias, dark, and flat frames
   - **Step 4**: Links calibration sessions to appropriate light sessions
   - **Progress Tracking**: Shows detailed progress for each step with cancellation support

3. **Session Checkout**: Right-click on any session to "Check out" for external processing:
   - Creates a directory structure compatible with Siril and other processing tools
   - Generates symbolic links to original files (preserves originals)
   - Creates separate folders for lights, darks, flats, and bias frames
   - Includes all linked calibration frames for the session
   - Generates a basic Siril processing script

**What Happens During Regeneration:**

**Step 1 - Clear Existing Sessions (0-25%):**
- Removes all session records from the database
- Clears session assignments from FITS files
- Does NOT delete actual FITS files

**Step 2 - Create Light Sessions (25-50%):**
- Groups light frames by object name and observation date
- Creates session records with telescope, instrument, and acquisition metadata
- Shows progress with current file being processed

**Step 3 - Create Calibration Sessions (50-75%):**
- Groups bias, dark, and flat frames by type, equipment, and settings
- Creates calibration session records with matching criteria
- Processes each calibration file type separately

**Step 4 - Link Sessions (75-100%):**
- Links calibration sessions to light sessions based on equipment compatibility
- **Bias Linking**: Matches telescope, instrument, binning, gain, and offset
- **Dark Linking**: Adds exposure time and CCD temperature matching (±5°C tolerance)
- **Flat Linking**: Adds filter matching for accurate color calibration

**Session Checkout Features:**

**Directory Structure Created:**
```
{ObjectName}_{Date}/
├── lights/          # Light frames for the session
├── darks/           # Linked dark frames
├── flats/           # Linked flat frames  
├── bias/            # Linked bias frames
├── process/         # Working directory for processing
└── process.ssf      # Generated Siril script
```

**Generated Siril Script:**
- Automatic conversion commands for all frame types
- Calibration frame stacking with appropriate rejection
- Light frame calibration using master calibration frames
- Registration and stacking workflow for final image

**Benefits:**
- **Non-Destructive**: Original files remain untouched via symbolic links
- **Tool Compatibility**: Works with Siril, PixInsight, and other processing software
- **Complete Workflow**: Includes all necessary calibration frames automatically
- **Ready to Process**: Directory structure and script ready for immediate use

**Important Notes:**
- Session regeneration can be cancelled at any time during processing
- The checkout feature creates symbolic links (may require admin rights on Windows)
- Progress is shown for all operations with detailed status information
- Session data is cached for improved performance - regeneration clears this cache
- All operations preserve original FITS files and only modify session groupings

#### 🔄 **Duplicates Tab**epository:**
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

#### 🔄 **Merge/Rename Tab**

The Merge/Rename tab allows you to merge object names in your repository, combining related image sessions or correcting object naming inconsistencies.

**Key Features:**
- **Object Merging**: Combine all files and sessions with one object name into another
- **Database Updates**: Updates all database records with the new object name
- **File Renaming**: Optionally rename and move files on disk to match the new object name
- **FITS Header Updates**: When files are renamed, automatically updates the OBJECT header in FITS files
- **Directory Structure Management**: Moves files to correct directory structure based on new object name
- **Comprehensive Logging**: Detailed operation tracking and error reporting

**How to Use:**

1. **Enter Object Names**: 
   - **From**: Current object name in the database
   - **To**: New object name to merge into

2. **Choose File Handling**:
   - **Change filenames (checked)**: Renames files on disk and updates FITS headers
   - **Change filenames (unchecked)**: Only updates database records

3. **Execute Merge**: Click "Execute Merge" to start the operation

**What Happens During Merge:**

**Database Updates (always performed):**
- All files with the "From" object name are updated to the "To" object name
- All sessions with the "From" object name are updated to the "To" object name

**File Operations (when "Change filenames" is enabled):**
- Files are renamed using the new object name
- Files are moved to the correct directory structure: `{repo}/Light/{NewObject}/{Telescope}/{Instrument}/{Date}/`
- FITS headers are opened and the OBJECT field is updated to match the new name
- Comments are added to FITS headers indicating the change was made via Astrofiler

**Results Display:**
- Shows number of database records updated
- Shows number of files renamed on disk
- Shows number of files moved to new directory structure
- Shows number of FITS headers updated
- Lists any errors encountered during the operation

**Example Use Cases:**
- Correcting typos in object names (e.g., "M31" → "Andromeda")
- Standardizing object naming (e.g., "NGC 7635" → "BubbleNebula")
- Combining separate sessions for the same object taken on different nights

**Important Notes:**
- This operation cannot be undone - always backup your data first
- FITS headers are only modified when files are actually renamed on disk
- The operation will create new directory structures as needed
- Progress is shown for large operations and can be cancelled if needed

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
