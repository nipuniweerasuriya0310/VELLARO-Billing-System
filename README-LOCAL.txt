VELLARO BILLING SYSTEM – LOCAL VERSION
======================================

This is the LOCAL / DEVICE-SEPARATE version requested.

DATA STORAGE
------------
- Bills are stored in the browser's Local Storage on the current device/browser.
- No Firebase, cloud database, online account, or automatic synchronization is used.
- Bills created on a desktop will NOT automatically appear on a phone.
- Each device/browser maintains its own separate bill history.
- Clearing browser site data may permanently remove locally stored bills. Export/backup your data before clearing browser data or changing devices.

RUNNING THE SYSTEM
------------------
1. Extract this ZIP file.
2. Open the Billing-System folder.
3. Open index.html in a modern browser (Chrome recommended).
4. On a phone, open the hosted website URL in Chrome/Safari. For easiest mobile access, host these static files on a service such as GitHub Pages.
5. Use the same browser on that device to retain its local bill history.

IMPORTANT
---------
- This version retains the existing application and invoice structure and adds mobile usability refinements.
- PNG export uses the existing html2canvas CDN script, so an internet connection is required when downloading PNG unless that library is bundled locally.
- Print / Save PDF uses the browser's print function.
- Product names and default prices are configured in js/app.js.
- This package is not a cloud-synced version.

BACKUP
------
The current app stores its data under the browser Local Storage key: vellaroBills
and dashboard reset information under: vellaroDashboardResetBills.
To back up, use browser developer tools to export these values, or make a backup feature before moving devices.
