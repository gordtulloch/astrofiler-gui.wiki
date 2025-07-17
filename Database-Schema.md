## Database Schema

```sql
-- FITS File Catalog
fitsFile:
- fitsFileId (Primary Key)
- fitsFileName (Text)
- fitsFileObject (Text) 
- fitsFileFilter (Text)
- fitsFileExpTime (Text)
- fitsFileDate (Date)
- fitsFileType (Text)
- fitsFileHash (Text) -- SHA-256 hash for duplicate detection
- fitsFileTelescop (Text)
- fitsFileInstrument (Text)
- fitsFileCCDTemp (Text)
- fitsFileXBinning (Text)
- fitsFileYBinning (Text)
- fitsFileSession (Text)

-- Session Management
fitsSession:
- fitsSessionId (Primary Key)
- fitsSessionObjectName (Text)
- fitsSessionDate (Date)
- fitsSessionTelescope (Text)
- fitsSessionImager (Text)
- fitsBiasSession (Text) - Biases matched to this light session
- fitsDarkSession (Text) - Darks matched to this light session
- fitsFlatSession (Text) - Flats matched to this light session
```
