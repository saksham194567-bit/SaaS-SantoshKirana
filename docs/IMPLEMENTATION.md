# Implementation notes

## Phone-only offline flow

- Customer records, transactions, reminders, notifications, and the local password verifier are saved in IndexedDB on the current phone/browser profile.
- The frontend uses a local API adapter and does not request the FastAPI service for Khata operations.
- The password is derived with PBKDF2 and only its salt and verifier are stored locally. The login stays open for 20 minutes after the last app operation and refreshes while the owner uses the app. This protects the app screen; it does not encrypt the IndexedDB database itself.
- Settings can export and restore a JSON backup. Keep that file private; it contains financial records and the password verifier.
- The app also keeps up to 14 daily snapshots in a separate IndexedDB store. It refreshes today's snapshot on app open and after data changes, and Settings can restore the latest snapshot. These on-phone snapshots are removed if the browser's site data is cleared, so keep the downloadable backup too.
- The service worker caches the app shell and same-origin JavaScript/CSS assets, but never caches `/api/` responses. Install once from HTTPS, then reopen offline.
- The daily SMS queue uses customers with positive outstanding balances, opens one SMS draft at a time, and only advances after the owner confirms sending. It does not send automatically or confirm carrier delivery.

## Limits and setup

- The app needs a one-time static HTTPS host before Android Chrome can install it as a PWA. No static host is configured by this repository yet. Once installed, everyday Khata use does not depend on the host or development computer.
- The browser cannot guarantee a scheduled alert while the app is closed or offline. Open Pending reminders at the chosen time to start the SMS queue.
- Local records belong to one browser profile on one phone. They do not sync with the desktop SQLite database or another phone. Existing desktop records need a separate migration before use.
- Clearing site data or uninstalling can erase phone records. Download backups regularly and verify they are kept safely.
- The backup restore operation replaces the current local data with the selected backup.
- PDF export opens the browser print flow. CSV export is generated locally.

## Desktop backend

The FastAPI and SQLite backend remain for the earlier desktop flow. Phone-only mode does not require `backend/.env`, Uvicorn, or a cloud database. Keep backend secrets and its SQLite file private if continuing to use the desktop backend.
