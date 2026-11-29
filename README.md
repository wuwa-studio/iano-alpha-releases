# iANO Alpha Releases

Public distribution of **iANO (codename YAYNO)** Alpha side-load builds.

This repository contains **only** published artifacts — the signed Alpha APK and an
update `manifest.json`. The app source code is **private** and is not published here.

## What's here
- `iano-vc<N>-<version>.apk` — signed Alpha build (guest-first; local-first).
- `manifest.json` — version / changelog / download URL / SHA-256 for the in-app updater.

## Install / update
- First install: download the latest APK from **Releases** and open it (Android will ask
  you to allow installing from this source — a system confirmation).
- In-app updates: the Alpha build checks this repo's `manifest.json`, downloads the new
  APK, verifies its **SHA-256 and app signature**, then hands off to the **system installer**
  for your confirmation. Updates are in-place and **preserve all your data** (no uninstall).

## Safety
- No tokens, keys, or credentials are published here.
- The in-app updater is **fail-closed**: any SHA-256 / signature / version check failure
  aborts the update without touching your installed app or data.
- This side-load channel is separate from any future Google Play distribution.
