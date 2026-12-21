# Green Deal Navigator — Android app

An unofficial, plain-language guide to every EU Green Deal law, proposal, strategy and withdrawn file, with a textiles section, a compliance calendar and a "What's new" log.

## Install on your phone

1. On your Android phone, open this repository's **Releases** page and tap **GreenDealNavigator.apk** under "latest".
2. Open the downloaded file. If Android asks, allow your browser to install unknown apps.
3. Open **Green Deal** and allow notifications to hear about new developments.

## How it stays up to date

- `data.json` (with `items-1.json` and `items-2.json`) holds all the content. A daily scheduled check updates them.
- The app downloads the newest `data.json` every time it opens and keeps a copy for offline use.
- About every 6 hours the app checks in the background and notifies you when the update log has new entries.
- Pushing changes to the app code rebuilds the APK automatically (GitHub Actions → Releases). Data-only updates don't need a rebuild.

## Notes

- The signing key in `app/navigator.keystore` is committed (base64, in `app/navigator.keystore.b64`) so that every build can install over the previous one. It is only for this personal sideloaded app; use a private key kept in GitHub Secrets before publishing to Google Play.
- Status and dates are compiled from public EU sources. Always check the official text on EUR-Lex before relying on an obligation.
