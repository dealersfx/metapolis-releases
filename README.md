# METApolis Photo Lab — Windows Downloads

**Developed by DealersFX**

This is the official **public distribution repository** for **METApolis Photo Lab for Windows**. It is intended for **installer downloads, version announcements, third-party notices and corresponding source archives, and signed update metadata**.

> **Release status:** **v1.0.3 is published** as a public Windows release. The installer size and SHA-256 match the Ed25519-signed update manifest.

## Download

Download [METApolis Photo Lab v1.0.3 for Windows](https://github.com/dealersfx/metapolis-releases/releases/download/v1.0.3/METApolis_Photo_Lab_v1.0.3_Setup.exe), or browse [all releases](https://github.com/dealersfx/metapolis-releases/releases). A public release may be downloaded by anyone; possession of an installer does not imply exclusive access.

## Updates

All users share **one release channel** (no separate beta channel). The application can check the following stable location for newer versions:

`https://raw.githubusercontent.com/dealersfx/metapolis-releases/main/latest.json`

**The signed manifest is now published.** The application checks the Ed25519 signature before trusting the release URL, and checks the installer SHA-256 and size before installing an update. Installed v1.0.3 copies are current; earlier supported versions can check for the signed update. Future releases must publish the installer asset **before** updating this signed manifest.

Updates are optional. Editing works offline, and optional AI is not required for manual editing.

## Privacy and source code

- **The proprietary application source code is maintained separately and privately.** Applicable third-party source archives, license notices and library replacement instructions are available on the [v1.0.3 release page](https://github.com/dealersfx/metapolis-releases/releases/tag/v1.0.3).
- Release-signing private keys, project sources, sample RAW photos, catalogs, layers, masks, presets and user data **must never be committed here**.
- The application's photo catalog and edits remain on the user's device and are not uploaded through update checking.
- GitHub Releases assets hosted here are public, even if the application source code remains private.
- The update manifest is signed with Ed25519. This is not the same as Windows Authenticode signing of the installer; Windows may show an unsigned-app warning.

## Release procedure

See [RELEASE_PROCESS.md](RELEASE_PROCESS.md) for the publisher's checklist, including the Windows test/approval gate and the requirement to publish the signed manifest **last**.

## Rights

METApolis Photo Lab is distributed without charge and may be used for personal and professional photographic work under the installation terms. The proprietary application is not released under an open-source license. Third-party components retain their respective licenses and the rights granted by those licenses. See the [third-party sources and notices](https://github.com/dealersfx/metapolis-releases/releases/download/v1.0.3/METApolis_v1.0.3_Third_Party_Sources_and_Notices.zip).
