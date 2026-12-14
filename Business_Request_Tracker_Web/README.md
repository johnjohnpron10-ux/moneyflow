# Business Request Tracker Web App

## Start
1. Extract the ZIP file.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox).
3. Click **New Request** to enter records.

No installation, server, account, or internet connection is required for core functionality.

## Included request types
- Policy Not Available
- Cancellation
- Refund
- Bank Endorsement (all 20 operational fields)

## Features
- Dynamic request entry form
- Search / Update across request types
- Duplicate detection within the same request type
- Separate category views and dashboard
- Remarks / Comments fields
- Excel-compatible multi-worksheet export
- JSON backup and restore
- Responsive desktop and mobile layout

## Data storage and limitations
Records are saved in browser Local Storage on the device and browser where the app is opened. They do not automatically synchronize across devices or browsers. Do not clear browser site data unless you have exported a JSON backup. Use **Settings & Backup** to download a backup regularly.

This is a standalone client-side app. It does not currently provide user accounts, multi-user collaboration, cloud synchronization, or automatic Power Automate triggers. For those capabilities, a shared backend or Microsoft-hosted data source would be required.

## Excel export
Use **Export to Excel** to download an Excel-compatible `.xls` workbook with separate worksheets. The exported workbook can be opened in Microsoft Excel. JSON backup is recommended for restoring records into this app.
