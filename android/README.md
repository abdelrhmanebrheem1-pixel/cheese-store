# CHEESE Android app

This Android project wraps the live CHEESE storefront at https://cheese-store.mafiareal6.workers.dev/ in a WebView. Store data and checkout remain on the existing Cloudflare Worker + D1 backend.

- App name: CHEESE | تشيز
- Application ID: `com.abdelrhmanebrheem.cheese`
- Version: `1.0.0` (versionCode 1)
- Minimum Android: 6.0 (API 23)
- Target SDK: 35

## Build a Google Play upload bundle

A signed Android App Bundle (.aab) is required for Play Console. The GitHub Actions workflow at **Actions → Build CHEESE Android App Bundle → Run workflow** builds it and publishes it as an Actions artifact.

Before running it, create an upload keystore and add these four repository Actions secrets under **Settings → Secrets and variables → Actions**:

1. `ANDROID_KEYSTORE_BASE64`: base64 encoding of the .jks file (keep the original keystore safely backed up).
2. `ANDROID_KEYSTORE_PASSWORD`: keystore password.
3. `ANDROID_KEY_ALIAS`: key alias.
4. `ANDROID_KEY_PASSWORD`: key password.

Never commit the keystore or passwords to the repository. Keep the same upload key for future updates. After a successful workflow, open its run, download **CHEESE-release-AAB**, and upload `app-release.aab` to the Play Console internal-testing release.

## Important Play review note

This is currently a WebView-based companion app for the live store, not a fully native shopping app. Google Play may reject apps that provide limited functionality or merely duplicate a website. Review the current Play policies and consider adding genuinely useful app-specific functionality before production release.
