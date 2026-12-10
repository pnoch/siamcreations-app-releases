# Siamcreations app releases

This repository is an **artifact bucket**, not a source repository.

Do not add application source, workflows, CI secrets, keystores or credentials.
Source and CI live in their own repositories; the Siamcreations console signs a
prebuilt APK and uploads it here.

## Layout

Each app has its own release tag, so apps never compete for one `android-latest`
tag:

- `omnihub-android-latest` — OmniHub
- `app-siamcreations-console-android-latest` — Siamcreations console
- `<full-package-slug>-android-latest` — every additional app

Each release carries:

- the APK
- `android-latest.json`, the updater manifest for that app

The console's publisher checks every target's live manifest, verifies the
versionCode and signer, then uploads the new APK and manifest to the matching
tag. Publishing is a deliberate, typed confirmation.

OmniHub's primary release is `omnihub-android-latest` here. While installed
builds still read the legacy `pnoch/omnihub-releases` manifest, each OmniHub
publish also updates that legacy release. Remove the mirror once an OmniHub
update has moved the in-app updater URL to this repository.
