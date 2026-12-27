# GSM Incentive Calculator - Shared V2

An offline-first incentive calculator for GSM/SSM users. This build is intentionally separate from the personal V1 app and uses a new Android application ID and a new local-storage key, so it will not overwrite the personal app or its saved data.

## Features
- Incentive-only calculator: no salary, THP, BPJS, cooperative, or payroll fields
- Unlimited stores per month
- Editable store code, store name, target, actual sales, and SSM portion
- Achievement calculated automatically as actual / target
- Monthly periods, month rename/delete, and history
- JSON backup export/import
- Offline storage on each device

## Calculation rules (retained from GSM V1)
- Below 90% achievement: 0%
- 90% to below 100%: 0.08%
- 100% to below 110%: 0.12%
- 110% to below 120%: 0.20%
- 120% and above: 0.22%
- SM incentive = actual sales / 1.1 x applicable tier rate
- GSM/SSM gross incentive = SM incentive x SSM portion
- Saving = 10% of GSM/SSM gross incentive
- Net GSM/SSM incentive = 90% of gross incentive

## Build Android APK with GitHub Actions
1. Upload this project folder's contents to a new GitHub repository (keep `.github/workflows/android-apk.yml`).
2. Open the repository's Actions tab.
3. Select **Build Android APK** and click **Run workflow** (or push to `main`).
4. Open the completed workflow run and download the `gsm-incentive-calculator-debug-apk` artifact.
5. Extract the artifact ZIP and install `app-debug.apk` on Android devices.

The Android package ID is `com.footlocker.gsm.incentivecalculator`, separate from the personal V1 package.

## Local web preview
Open `index.html` in a browser. For full offline/PWA behavior, serve the folder from localhost or HTTPS.
