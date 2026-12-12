# Install and verify RelayForge

Use the [latest stable release](https://github.com/dapp2549/RelayForge/releases/latest) for Windows x64. Read its notes before you install. The examples below use [RelayForge 0.3.0](https://github.com/dapp2549/RelayForge/releases/tag/v0.3.0). For a different version, use the installer, checksums, and instructions from that version's release page.

**Already on 0.2.2?** [Back up your data before upgrading to 0.3.0](#upgrade-from-022-to-030). The in-app updater cannot perform this upgrade.

## First install

1. Under **Assets**, download the Windows x64 installer and checksum file from the same release. For 0.3.0, these are `RelayForge-0.3.0-win-x64.exe` and `SHA256SUMS.txt`. Save them in the same folder.
2. [Check the installer](#check-the-installer) before opening it.
3. If the checksum matches, run the installer under your own Windows account. Review any Windows security prompts. **The 0.3.0 installer has no Windows Authenticode publisher signature.** Do not disable SmartScreen or antivirus protection to install it.
4. Open RelayForge, choose **Register Project**, and review the workspace permissions. Start with **Normal Access**.

GitHub's **Source code** archives do not contain the app. Avoid installers from issue attachments, third-party mirrors, or development builds.

## Check the installer

Open PowerShell in the folder where you saved both files. For 0.3.0, run:

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\RelayForge-0.3.0-win-x64.exe').Hash
Get-Content -LiteralPath '.\SHA256SUMS.txt'
```

Compare the first result with the checksum beside the **exact installer filename** in the second result. All 64 characters must match, ignoring capitalization. If the file is missing from the list or the values differ, **do not run the installer**. Download both files again from the [official releases](https://github.com/dapp2549/RelayForge/releases). If they still differ, [contact support](../SUPPORT.md).

A matching checksum tells you that the file matches the published bytes. It does not verify a Windows publisher's identity.

## Upgrade from 0.2.2 to 0.3.0

The 0.2.2 updater requires the same database format. Version 0.3.0 uses database schema 16, so this upgrade requires the installer.

1. Let running Tasks and file operations finish or stop them safely. Close RelayForge.
2. Back up your [RelayForge application data](data-and-privacy.md) and keep that copy separate. A copy of your project folder alone does not include RelayForge's Task history. If you are unsure what to back up, [ask for help](../SUPPORT.md) before continuing.
3. Download the installer and `SHA256SUMS.txt` from the [0.3.0 release](https://github.com/dapp2549/RelayForge/releases/tag/v0.3.0). [Check the installer](#check-the-installer), then run it directly with RelayForge closed.
4. Reopen RelayForge and check that your workspaces and Task history are present.

**To return to 0.2.2**, restore the backup you made before the upgrade. Reinstalling the older app alone does not restore the earlier database. If you have no backup, preserve the current data and [contact support](../SUPPORT.md) before trying to downgrade.

## How in-app updates work

The updater reads published stable GitHub releases. It verifies the Ed25519 signature in `relayforge-update.sig` against the update manifest (`relayforge-update.json`) using a public key built into RelayForge. It also checks the installer's size and SHA-256. This verifies the update metadata, not the Windows publisher's identity.

You do not need to download these two update files for a manual install. Some updates require a previously trusted version of RelayForge. If an update fails a signature, compatibility, or rollback check, do not bypass it. Read the release notes for the supported upgrade path and back up your application data before updating.

## Privacy and support

This repository distributes installers and documentation, not the application source. For help, see [Support](../SUPPORT.md). Report suspected vulnerabilities [privately](../SECURITY.md). Keep credentials, raw crash dumps, and private project files out of public issues.
