# Chapter 6: Smart Telescope Processing

AstroFiler can connect directly to supported smart/remote telescope systems so you can browse and download FITS files into your workflow without manual file copying.

Access: **Images → Download**.

This chapter is focused on the user workflow. Device- and protocol-specific details are available in the archived reference guides.

## Supported Systems (v1.2.0)

Support level and protocol depends on the system:

- **SEESTAR**: SMB/CIFS (stable)
- **StellarMate**: SMB/CIFS (stable)
- **DWARF**: FTP (experimental)
- **iTelescope**: remote download workflow

## Before You Start

### Network and Access

- Your computer must be able to reach the telescope/device on the network.
- For SMB/CIFS devices, SMB must be allowed on your network (typically TCP port 445).
- For FTP devices, the configured FTP port must be reachable.

### Repository Settings

Smart telescope downloads are most effective when:

- **Repository Path** is configured (Tools → Configuration)
- Field Mappings exist for common inconsistencies (Chapter 8)

## Download Workflow (GUI)

1. Open the **Images** view.
2. Click **Download**.
3. Choose the appropriate device type / protocol.
4. Enter connection details:
	- Hostname or IP
	- Username / password (if required)
	- Share name (SMB) or remote folder (FTP), depending on device
5. Connect and browse the remote folders.
6. Select the folder(s) or files you want.
7. Choose any available options (for example, selective download rules).
8. Start the download and monitor progress.

After the download completes, AstroFiler registers the downloaded files so they appear in the Images catalog.

## Selective Download (Recommended)

Some systems produce large volumes of intermediate files. When your workflow supports it, prefer selective download.

Example pattern (SEESTAR): download only “_sub” products when those are the frames you intend to archive/stack.

## Header Enhancement

Some smart telescope ecosystems encode target/session metadata in folder names and filenames rather than clean FITS headers.

AstroFiler can enhance headers during download so downstream processing and cataloging works correctly. Typical enhancements include:

- Setting `OBJECT` from folder structure
- Standardizing `TELESCOP` / `INSTRUME`
- Adding/normalizing basic metadata when missing

If your downloaded files show unexpected object names (for example, “Unknown”), review Chapter 8 (Field Mappings).

## “Delete on Host” Safety

Where supported, AstroFiler may offer a “delete on host” mode.

Important safety behavior:

- AstroFiler uses multiple confirmations before enabling deletion.
- Deletion is intended to occur only after successful local processing/registration.
- If an error occurs mid-operation, AstroFiler should preserve data and report what happened.

## Troubleshooting

### Cannot Connect

- Verify the device is powered on and connected to the same network.
- Prefer using the device’s mDNS hostname when available (e.g., `seestar.local`, `stellarmate.local`).
- If mDNS does not resolve, use the IP address from your router’s client list.
- Ensure firewall rules allow SMB/FTP.

### Download Works but Catalog Looks Wrong

- Check whether object names/filters are missing or inconsistent in FITS headers.
- Add or refine Field Mappings (Chapter 8).
- Re-run session generation after a large import (Chapter 5).

## Reference

This chapter is derived from:

- `docs/Archive/Smart Telescope Guide.md`
- `docs/Archive/iTelescope_Integration.md`
