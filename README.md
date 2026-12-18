# SHERY X AI for Android

SHERY X AI is an Android app package with the app ID `com.sheryxai.app`. This repository contains the rebranded APK, the anime hacker-style S×A app icon, installation notes, and release information.

## Download

Get the latest APK from [GitHub Releases](https://github.com/sheryyyxkhan/SHERY-X-AI/releases/latest), or download the checked-in file at [`releases/SHERY_X_AI-v3.6.apk`](releases/SHERY_X_AI-v3.6.apk).

## Install

See [Installation](docs/installation.md) before installing. The APK is signed with a new key and has a new package ID, so it installs as a separate app from the original package.

## What is in this repository

- `releases/` — the signed Android APK distributed by this repository.
- `assets/` — the 512×512 app icon and full-size anime hacker logo artwork.
- `docs/` — installation and model compatibility notes.

The original Android source project was not provided. This repository therefore does not contain a complete Android Studio project or a reproducible build pipeline.

## Custom models

A custom-model picker or Hugging Face downloader is not included in this APK. See [Model compatibility](docs/model-compatibility.md) for the requested DAN-L3-R1-8B link and the current file/runtime constraints.

## Releases and community

Use [GitHub Releases](https://github.com/sheryyyxkhan/SHERY-X-AI/releases) for APK downloads and [Issues](https://github.com/sheryyyxkhan/SHERY-X-AI/issues) for bugs and requests.

## Integrity

The release directory includes `SHA256SUMS.txt`. Verify the APK hash before installing if you have a checksum utility available.
