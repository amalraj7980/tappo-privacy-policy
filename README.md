# Tappo Privacy Policy (GitHub Pages)

Static privacy policy site for **Tappo – Daily Expense Tracker** (`com.amalraj.tappo`) for Google Play Console / App Store privacy URL.

This repository is separate from the Tappo app project. It does not modify that project.

## Public URL (use in Play Console)

After GitHub Pages is enabled:

**https://amalraj7980.github.io/tappo-privacy-policy/tappo/privacy-policy/**

Root URL redirects to the same page:

**https://amalraj7980.github.io/tappo-privacy-policy/**

## Local preview

```bash
cd tappo-privacy-policy
python3 -m http.server 8080
```

Open http://127.0.0.1:8080/tappo/privacy-policy/

## Deploy to GitHub Pages

1. This folder is pushed to `https://github.com/amalraj7980/tappo-privacy-policy.git`.
2. In the repository on GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
3. Wait 1–2 minutes, then verify the public HTTPS URL loads without login.
4. Paste the privacy policy URL into Google Play Console → App content → Privacy policy.

## Brand assets

App icons were copied from Tappo Android resources:

- `assets/tappo-icon.png` — launcher icon (header + Open Graph)
- `assets/tappo-logo-round.png` / `favicon.png` — round launcher icon
- `assets/tappo-splash-logo.png` — splash mark
- `assets/tappo-brand.png` — wordmark

Colors match Tappo theme tokens (`#000000` background, `#50C8BE` accent).

## Contact email

The published policy lists **careermateai.support@gmail.com**, the support address configured in the Tappo app.

## Verified against Tappo source (summary)

| Topic | Finding |
| --- | --- |
| Accounts | None — no sign-in / Tappo cloud account |
| Primary storage | Local SQLite (`tappo.sqlite`) |
| Cloud sync | Not implemented |
| Backups | User-initiated JSON export/share/restore only |
| Analytics SDKs | None in `package.json` (no Firebase/Sentry/etc.) |
| Crash reporting SDKs | None in current dependencies |
| Notifications | Local daily reminders and budget alerts |
| Microphone | `RECORD_AUDIO` for optional Android voice entry via the system speech recognizer |
| Widget | Local spending summary on the home screen |
| Overlay | Optional Android floating quick add (`SYSTEM_ALERT_WINDOW`) |
| App lock | Device Face ID / biometrics / passcode; Tappo does not store biometric templates |
| Purchases | Current 1.0.0 build does not complete store billing |
| Ads | No ad SDKs in current dependencies |
| Android backup | `android:allowBackup="false"` |

## Structure

```
tappo-privacy-policy/
  index.html                      # redirects to nested policy
  404.html
  site.css
  site.js
  favicon.png
  assets/
  tappo/privacy-policy/
    index.html                    # canonical privacy policy page
  README.md
```
