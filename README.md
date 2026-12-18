# Antibiotic of Choice — releases

Android build of the Antibiotic of Choice decision tool for doctors who prescribe antibiotics.
This repository holds the published APK and this README only. Source, guideline data and signing keys live elsewhere.

## Download

Fixed link, always the latest build:

https://github.com/sis-labs-eg/abx-app/releases/latest/download/Antibiotic-of-Choice.apk

The asset keeps this exact name in every release, so the link above never changes.

## Install

1. Open the link on the phone and download the file.
2. Allow "install unknown apps" for the browser when Android asks.
3. Install. Updates install over the previous version because every build is signed with the same key
   (SHA-256 `1c9b0184a95b7bd5e83c25624a37854011ee8efe96243849eb78dde788db9f8c`).

Requires Android 6.0 or later.

## What is inside

- Eight bacterial infections plus candidaemia, PJP, severe influenza, HSV/VZV encephalitis and febrile neutropenia.
- Every card carries the guideline name and edition it came from.
- Patient weight, age, sex, creatinine, allergy, sepsis and resistance risk feed the dose and the renal band.
- Several infection sources can be selected for one patient.
- Anything not covered prints no agent and no dose, and says "review source".
- Guideline data and notices update from a separate data repository without installing a new build.

## Updates without a new install

Guideline names, editions, links and notices are read at launch from
`https://raw.githubusercontent.com/sis-labs-eg/abx-data/main/manifest.json` and `notices.json`.
If the network is unavailable the copy bundled inside the app is used.

## Status

Prototype for review only. Not for clinical use. Every dose is transcribed from a guideline table or a
product label, but none of it has been signed off for clinical use.
