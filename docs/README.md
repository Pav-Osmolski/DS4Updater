# DS4Updater documentation

[Repository overview](../README.md) · [Release history](../CHANGELOG.md)

## Compatibility and use

DS4Updater supports this fork's numeric DS4Windows releases and schema 1 build
receipts, including the `Runtime` layout introduced in DS4Windows 5.0.81 and
older flat packages. This fork has used its own update sources since DS4Windows
5.0.14. RC4.6.7 still checks upstream and needs one manual app upgrade.

Managed installations use the matching verified Setup EXE. Portable updates
remain in their existing folder and preserve settings, profiles and custom
executable names. The updater verifies repository, release identity, download
ownership, size and SHA-256 before handing off or applying the package.

Quit games before updating. Report updater problems with app and updater versions,
installation type, selected release, the exact error and reproduction steps.
Review logs for personal data first.

## Recover an interrupted portable update

Keep the transaction folder and journal named in the error. If DS4Windows still
opens, retry the update from **Settings → Updates & tools** and let the updater
finish after the app exits. Starting with 2.0.12, the updater can recover a mix of
verified package states by restoring backups or applying a verified newer
package. It keeps the recovery records when it cannot verify the files.

If the app cannot open or the retry fails, back up your settings and profiles,
then extract the full portable ZIP into a separate writable folder. Keep the
original folder and recovery records for diagnosis. Follow the app guide to find
and move your saved settings. [DS4Windows portable recovery](https://pav-osmolski.github.io/DS4Windows/docs/troubleshooting/#a-portable-update-reports-an-interrupted-transaction)

## Build and test

Use Windows with the .NET 8 SDK, from the repository root:

```powershell
dotnet test .\Updater2.Tests\DS4Updater.Tests.csproj -c Release
dotnet publish .\Updater2\DS4Updater.csproj -c Release -r win-x64 --self-contained true /p:Platform=x64 /p:PublishSingleFile=true /p:IncludeNativeLibrariesForSelfExtract=true /p:EnableCompressionInSingleFile=true
```

CI uses pinned package archives to exercise update and rollback behaviour.
Historical upstream packages are used as test fixtures. Changes must keep the
managed and portable handoff compatible with the matching DS4Windows app.

## Release coordination

The release workflow uploads both updater architectures when you publish the
matching `v<updater version>` GitHub release. Publish it before any DS4Windows
release that requires the new updater. DS4Windows and DS4Updater have separate
version numbers. Keep published asset names and bytes tied to their release.
See [the app release process](https://github.com/Pav-Osmolski/DS4Windows/blob/main/docs/release-process.md).

## Historical validation

- [Portable updates, 2.0.5](portable-update-2.0.5-validation.md)
- [Custom portable executable name investigation](2026-09-14-issue99-custom-portable-name.md)

These records describe the source and fixtures tested at the time. Current
release notes live only in [CHANGELOG.md](../CHANGELOG.md).
