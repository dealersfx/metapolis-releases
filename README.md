# METApolis Photo Lab — Windows Downloads

**Developed by DealersFX**

This is the official **public distribution repository** for **METApolis Photo Lab for Windows**. It is intended for **installer downloads, version announcements, third-party notices and corresponding source archives, and signed update metadata**.

## Download

**[Download the latest METApolis Photo Lab for Windows](https://github.com/dealersfx/metapolis-releases/releases/latest)**

On the latest release page, expand **Assets** if necessary and select `METApolis_Photo_Lab_v<version>_Setup.exe`. Install that version directly on Windows x64; there is no need to install an older version first or update through intermediate versions.

The latest release page automatically follows the current published GitHub release. As of 31 December 2026, the latest published version is **v1.0.4** (10 December 2026). Its installer size and SHA-256 match the published signed update manifest.

Already using METApolis Photo Lab? You can also update from within the application. Close the application and back up your catalog and originals before upgrading.

[Browse all previous releases](https://github.com/dealersfx/metapolis-releases/releases). A public release may be downloaded by anyone; possession of an installer does not imply exclusive access.

## Updates

All users share **one release channel** (no separate beta channel). The application can check the following stable location for newer versions:

`https://raw.githubusercontent.com/dealersfx/metapolis-releases/main/latest.json`

The application checks the Ed25519 signature before trusting the release URL, and checks the installer SHA-256 and size before installing an update. Existing installations can check for newer signed updates; new users can install the latest release directly. Future releases must publish and verify the installer asset **before** updating this signed manifest.

Updates are optional. Editing works offline, and optional AI is not required for manual editing.

## Privacy and source code

- **The proprietary application source code is maintained separately and privately.** Applicable third-party source archives, license notices and library replacement instructions for the unchanged editor libraries are available on the [v1.0.3 release page](https://github.com/dealersfx/metapolis-releases/releases/tag/v1.0.3). Matching AI notices and source materials are available on the [v1.0.4 release page](https://github.com/dealersfx/metapolis-releases/releases/tag/v1.0.4).
- Release-signing private keys, proprietary project sources, sample RAW photos, catalogs, layers, masks, presets and user data **must never be committed here**.
- The application's photo catalog and edits remain on the user's device and are not uploaded through update checking.
- GitHub Releases assets hosted here are public, even if the application source code remains private.
- The update manifest is signed with Ed25519. This is not the same as Windows Authenticode signing of the installer; Windows may show an unsigned-app warning.

## Release procedure

See [RELEASE_PROCESS.md](RELEASE_PROCESS.md) for the publisher's checklist, including the Windows test/approval gate and the requirement to publish the signed manifest **last**.

## Rights

METApolis Photo Lab is distributed without charge and may be used for personal and professional photographic work under the installation terms. The proprietary application is not released under an open-source license. Third-party components retain their respective licenses and the rights granted by those licenses. See the [editor third-party sources and notices](https://github.com/dealersfx/metapolis-releases/releases/download/v1.0.3/METApolis_v1.0.3_Third_Party_Sources_and_Notices.zip) and [v1.0.4 AI sources and notices](https://github.com/dealersfx/metapolis-releases/releases/download/v1.0.4/METApolis_v1.0.4_AI_Sources_and_Notices.zip).
