# Inkling for Mac: downloads and updates

Inkling turns your own handwriting into a real font for your Mac. You write a set of characters, and Inkling builds a font you can install and use in other apps. Your handwriting is processed on your device. Inkling for Mac is a one-time purchase.

## Download

Get the latest version from the **[latest release](https://github.com/1dotaidev/inkling-releases/releases/latest)**. Download the `Inkling-<version>.dmg` file listed under Assets.

## System requirements

- A Mac running macOS 14.0 (Sonoma) or later.

## Install

1. Open the downloaded `.dmg`.
2. Drag **Inkling** into your **Applications** folder.
3. Open Inkling from Applications. The first time, macOS may ask you to confirm that you want to open an app downloaded from the internet. Choose **Open**.

## Updates

Inkling updates itself with [Sparkle](https://sparkle-project.org). It checks for new versions automatically, and you can check any time from the Inkling menu (**Check for Updates…**). The app reads its update feed from this repository's `appcast.xml` (served at `https://1dotaidev.github.io/inkling-releases/appcast.xml`).

`minimum-version.json` is served next to the appcast. It names the oldest build still supported, so a version with a serious problem can be replaced. A value of `"minimumBuild": 0` means no version is blocked.

## What is in this repository

This repository holds binary releases and the update feed only. Inkling is closed-source, paid software. The demo is free. A licence key is required to unlock export and install. There is no app source code here.

The Privacy Policy and Terms of Use are not hosted in this repository. You can read them inside the app.

## Verify your download

Each release's notes list the SHA-256 checksum of the DMG. To check your download, run this in Terminal:

```sh
shasum -a 256 ~/Downloads/Inkling-<version>.dmg
```

The output should match the checksum in the release notes.

## Support

Questions or problems? Open an [issue](https://github.com/1dotaidev/inkling-releases/issues), or email **[PLACEHOLDER] support@inkling.app** (placeholder address, to be replaced with the real support contact).
