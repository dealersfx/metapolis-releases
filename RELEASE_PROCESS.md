# METApolis Photo Lab — Release publication checklist

**Distribution:** Public installers, private source code. **Channels:** One.

This repository contains **only** release documentation, signed update metadata (`latest.json`) and approved release assets, including required third-party notices and corresponding source access. Never upload the proprietary application source ZIP, a full project folder, photos, edit catalogs, masks, model weights, private keys or credentials.

## Current distribution

As of 31 December 2026, [v1.0.4](https://github.com/dealersfx/metapolis-releases/releases/tag/v1.0.4) is published (10 December 2026), with a Windows installer and AI sources-and-notices companion. The signed update feed is active. Earlier releases and the v1.0.3 editor third-party source archives and replacement instructions remain available.

New users should install the EXE from the [latest release page](https://github.com/dealersfx/metapolis-releases/releases/latest) directly, without installing older versions first. Existing users may use the application's signed update mechanism. Keep the primary README download link pointing to the latest release page rather than an old version-specific installer.

## Build and acceptance (private source only)

1. Use the verified, consolidated application source and the appropriate reviewed Windows x64 build procedure in the private repository (Python 3.12 x64, PyInstaller and Inno Setup 6). Follow the current private release documentation rather than re-running historical version-specific scripts or workflows.
2. Keep the existing Inno Setup AppId, pinned Ed25519 public key and permanent manifest URL:
   `https://raw.githubusercontent.com/dealersfx/metapolis-releases/main/latest.json`
3. Preserve the existing signing identity. Keep its private key outside Git; do not generate a replacement key for routine updates, upload it to the repository, or transmit it in chat.
4. Run regression tests and Windows acceptance for the exact candidate: startup, real RAW decoding, manual Develop tools, masks and layers, project save/reopen, JPEG/PNG/TIFF exports, offline operation, optional AI and media as applicable. Test clean installation, in-place upgrade and uninstall with user-data preservation. Record any untested areas explicitly rather than claiming universal compatibility.
5. Review the exact bundled dependencies, notices, corresponding-source access and distribution obligations. Preserve applicable earlier source archives and replacement instructions.
6. Do not publish a test-only build with `-AllowUnconfiguredUpdates` as the official installer.

## Publish only after explicit release approval

1. Obtain explicit owner approval of the exact tested installer SHA-256 and reviewed companion assets. Record their sizes and digests.
2. Use the reviewed private release procedure for the intended version. Build and publication are separate; workflows must be manually authorized. Do not re-run a completed publication or create duplicate drafts.
3. Publish the exact approved installer and required companion materials under a new immutable version tag. Preserve all earlier installers and source archives.
4. Verify public accessibility and the exact size and SHA-256 of the uploaded assets. Ensure the intended release is published, not a draft or prerelease, and is the latest official GitHub release.
5. Sign the manifest using the original Ed25519 signing identity. Verify the signature and its exact version, installer URL, size and digest.
6. Commit the signed `latest.json` **last**, after the approved public release assets have been verified. Never edit signed fields by hand or publish an unsigned fallback.
7. Verify the latest release page, manifest and download, and validate the update path from an older supported installation when required. Update dated release information and source links in the README without replacing its stable latest-release download link.

Do not reuse release version numbers or silently replace existing binaries. Documentation-only corrections do not require a new installer, release tag, manifest signature or publication workflow.

## Security and operating notes

- Public GitHub Releases are **downloadable by anyone**. A private source repository remains private.
- Ed25519 manifest signatures authenticate our update feed; file size and SHA-256 protect download integrity. These are **not** Windows Authenticode signatures. The v1.0.4 Windows executable is not Authenticode-signed; do not claim otherwise.
- An already distributed version cannot receive updates if the embedded manifest URL or signing key is changed without a compatible migration process.
- Do not make a public repo private without first moving installed clients to a new reachable update feed.
- Users' photos, edits and settings are stored outside the installation directory and must remain untouched by upgrades and uninstallation.
- Independent clean-PC and uninstall testing for v1.0.4 remain outstanding, as documented in its release notes. The technical distribution review is not a legal certification; see the release notes for model and native dependency provenance limitations.
