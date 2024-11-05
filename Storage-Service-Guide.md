This guide provides information on choosing between different storage services to manage and store your simulation data in Drone World.

## Storage Options Available
- **Google Cloud Storage**:
  - Great for large-scale storage and high-speed access.
  - Ideal for projects that require scalability and cloud integration.
- **Google Drive Storage:**
  - User-friendly and easy to share files.
  - Good for smaller projects or collaborative sharing.

## Switching Storage Services
You can easily switch between storage services by changing a single line in `airsim_application.py`:

**File Location:**  
`DroneWorld\backend\PythonClient\multirotor\airsim_application.py`

**Modify This Line:**
```
self.storage_service = GCSStorageService()
```

**To switch to Google Drive:**
```
self.storage_service = GoogleDriveStorageService()
```
Save the file and restart your application to apply the change.