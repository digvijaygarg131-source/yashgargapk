# Mary Kom Paint (Hapur) — Android App

Official e-commerce and bulk order Android app for **Mary Kom Paint (Hapur)** with All-India delivery, Litre / Bucket / Drum quantity options, COD & Paytm checkout, and direct owner dispatch to **Nitin Garg (9627439000)**.

## Direct APK Download

- **Direct Debug APK Download:** [Download MaryKomPaint-debug.apk](https://github.com/digvijaygarg131-source/devgargapk/releases/latest/download/MaryKomPaint-debug.apk)
- **All Releases:** [GitHub Releases](https://github.com/digvijaygarg131-source/devgargapk/releases)
- **Automated Builds:** [GitHub Actions](https://github.com/digvijaygarg131-source/devgargapk/actions)

## Automated GitHub Actions Workflow

Every push to `main` or `master` (or any `v*` tag, or manual trigger in the **Actions** tab) automatically:
1. Restores `debug.keystore` and `app/google-services.json` (from repo files, optional GitHub Secrets `DEBUG_KEYSTORE_BASE64` / `GOOGLE_SERVICES_JSON`, or CI build defaults).
2. Runs `./gradlew assembleDebug`.
3. Uploads `MaryKomPaint-debug.apk` as a workflow artifact and publishes it to the **Latest Release** for direct phone installation.

> **Note for Google Sign-In on GitHub-built APKs:** AI Studio omits `app/google-services.json` and `debug.keystore.base64` when pushing to GitHub. To enable live Firebase & Google Sign-In in APKs built by GitHub Actions, add `GOOGLE_SERVICES_JSON` and `DEBUG_KEYSTORE_BASE64` under **Settings → Secrets and variables → Actions** in this repository.
