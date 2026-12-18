# Pinance mobile web app

Open `index.html` from an HTTPS host for the installable mobile web app experience. On iPhone/iPad, open the hosted site in Safari and use Share → Add to Home Screen.

## Data and profiles

The app stores profile data locally in the current browser. Each profile has its own transactions, budgets, accounts, savings, categories, and Records. Excel export/import applies only to the active profile. The active profile and currency remain visible in the header. The Undo button reverses saved changes during the current session.

## Excel source workbook

In Admin, choose **Create / save Excel source** once per profile. Pinance creates a password-protected `.xlsx` workbook with the same data sheets as Excel export plus profile and refresh details. Its password is the current Pinance password.

For each refresh, choose **Refresh from saved file**. Some browsers can retain a selected file handle, but embedded browsers such as the ChatGPT in-app browser may ask you to select and authorize the workbook on every refresh. Pinance cannot override that browser permission policy. iPhone/iPad Safari also requires selecting the workbook each time and may download the refreshed workbook for you to save over the source.

File access is local to each browser/device and does not sync with the workbook. A device with existing profile data and no refresh history asks whether to load the selected workbook or merge it with local data. Conflicting edits resolve to the newer saved snapshot. Each profile needs its own source workbook. If you change the Pinance password, the next refresh can re-encrypt the source workbook with the new password.
