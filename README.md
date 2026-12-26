# ClauseGuard

Finds hidden trap clauses in Turkish contracts and warranty documents. Take a photo, upload a file or paste the text; ClauseGuard flags risky clauses, explains why they matter and suggests what to ask for.

Latest version: **C.1**

The app interface is in Turkish.

## Features

- Reads photos, PDFs, TXT files and pasted text.
- Detects the document type: rental, warranty, subscription, dealership, employment, loan, insurance, gym membership and course enrollment.
- Marks clauses as high risk ("Yüksek risk") or caution ("Dikkat") and shows the legal basis.
- Checks this repository for new versions and shows an update prompt.

## Privacy

Your documents never leave your device. Text recognition and scanning run entirely on your phone or computer, and nothing is uploaded to a server. The app works offline; it only goes online to check GitHub for a new version and to download it when you tap update.

## Install on Android

1. Download the APK file from the [latest release](../../releases/latest).
2. Open it. Android may ask you to allow installs from this source.
3. Tap install.

Requires Android 7.0 or later. An iPhone version is not available yet.

## Disclaimer

ClauseGuard does not provide legal advice. It only looks for known trap patterns and can miss some; an unflagged clause is not necessarily safe. Have a lawyer review important documents before you sign.

## Third-party libraries

Text recognition uses Tesseract and PDF reading uses pdf.js. Their licenses are included in the APK under `assets/uygulama/lib/lisans`.
