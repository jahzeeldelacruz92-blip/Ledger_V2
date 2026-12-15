# Pinance (Personal Finance) for iPhone and iPad

This folder is a mobile PWA build of the personal finance tracker. It keeps the same transaction, database, tracking, budget, accounts, savings, records, KPI, import, and export features. The mobile build adds iOS home-screen metadata, safe-area spacing, a horizontally scrollable bottom navigation bar, labeled two-column cards for most tables on narrow screens, with readable horizontally scrollable tables for Tracking and Budget, and offline caching.

## Install on iPhone or iPad

1. Publish the contents of this folder to a static HTTPS host. The host must serve `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder from the same directory.
2. On the iPhone/iPad, open the HTTPS address in Safari.
3. Tap **Share**, choose **Add to Home Screen**, then tap **Add**.

The app saves data in that browser's local storage. Admin profiles keep transactions, budgets, accounts, savings, and Records in separate local datasets; exports include only the currently open profile. The active profile name and currency stay visible in the header. The global Undo button reverses saved data changes, including imports, during the current session. Database filters include From, To, and Category; account names use distinct colors. It does not synchronize to the desktop copy or Google Sheets automatically. The app password is a local screen lock and does not encrypt the stored finance data.

All Amount fields accept addition and subtraction expressions such as `1+1` or `1,000-250`; the result is calculated when you leave the field and saved as a number.

## Notes

- This is an installable web app, not a signed native iOS `.ipa` package. Native iOS builds require Apple signing credentials and Apple build tooling.
- The app currently includes all existing tracker features; it does not connect to a Google account.
- For backup or transfer, use the Excel export/import features in Admin.
