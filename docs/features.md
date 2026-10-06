# Technical Specifications & Data Privacy — FilePerch by JE Horizon

## Architectural Principles

1. **Local-First Execution:** All business logic, calculation engines, and file operations execute directly on the local machine.
2. **Zero Telemetry:** The application does not include third-party tracking pixels, behavioural analytics, or background telemetry beacons.
3. **Storage Isolation:** Application data is stored in the user's isolated local app directory using secure local storage (SQLite with atomic write transactions, Windows DPAPI encryption).
4. **Resilient Offline Operation:** Full functionality remains accessible without an active internet connection.

## Key Feature Matrix

### Rapid search of local filenames and keywords without cloud indexing.

Operates entirely within local process memory and writes directly to local storage.
### Inspect full path hierarchies and metadata before taking action.

Operates entirely within local process memory and writes directly to local storage.
### Visual storage treemaps to pinpoint disk space utilization.

Operates entirely within local process memory and writes directly to local storage.
### Inspect cleanup candidates safely without unprompted deletions.

Operates entirely within local process memory and writes directly to local storage.
### Zero background telemetry or cloud file uploads.

Operates entirely within local process memory and writes directly to local storage.


## Security & Integrity

- **Database Engine:** Embedded SQLite with Write-Ahead Logging (WAL) and foreign-key constraints.
- **Data Boundaries:** Zero customer data is uploaded to remote servers during regular usage.
