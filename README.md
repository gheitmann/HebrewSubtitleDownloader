# HebrewSubtitleDownloader

## Original project

- Original repository: https://code.google.com/archive/p/hebrewsubtitledownloader/
- Original author(s): yoavain
- Licence: No licence file in the archived source; all rights remain with the original author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Hebrew subtitle provider plugin for SubCentral on MediaPortal 1.39 (x86 and x64). It registers the SubsCenterOrg and Sratim subtitle downloaders for SubCentral.

## Package

`dist/HebrewSubtitleDownloader_Titan.mpe1` (366,174 bytes, 6 files) installs:

- `HebrewSubtitleDownloader.dll` to `Plugins\Windows`
- `SubtitleDownloader.dll` 3.0.14.0 to `Plugins\Windows`
- `SubsCenterOrg.dll`, `Sratim.dll`, `SratimUtils.dll` and `SubsCenterOrg.xml` to `SubtitleDownloaders\` under the MediaPortal base folder

Install from MediaPortal Configuration via *Extensions -> File -> Install package*. SubCentral is the host for the subtitle downloader modules.

## Status

- Builds against MediaPortal 1.39 for x64 and x86 (MSBuild): 0 errors for HebrewSubtitleDownloader, Sratim, SubsCenterOrg and SratimUtils.
- Assemblies version 2.7.1.999; `CompatibleVersion("1.39.0.0")` in the plugin and provider assemblies.
- MPE1 static preflight: PASS (6 package files; one weak-named `Utils` version difference accepted with note).
- Portable client smoke x64: PASS; plugin loaded from `Plugins\Windows` as version 2.7.1.999.
- Portable client smoke x86: PASS.
- Provider modules loaded in a 1.39 x64 probe: `Sratim.SratimDownloader`, `SubsCenterOrg.SubsCenterOrgDownloader` and their configuration types resolve against `SubtitleDownloader.dll` 3.0.14.0.
- Not tested: live subtitle downloads from subscenter.org / sratim sites (no provider account/network validation performed).

## Screenshots

No screenshots are published for this repository. HebrewSubtitleDownloader is a
SubCentral subtitle provider without its own skin window; its window is a stub
that shows "Missing or invalid file" and owns no layout controls. Its provider
feature is verified through the installed SubCentral provider search
(`mp-tools/audit/manifests/hebrewsubtitledownloader.json`), not through a
screenshot.

## Building

Projects are in `HebrewSubtitleDownloader/`, `SubsCenterOrg/`, `Sratim/` and `SratimUtils/` under `trunk/`. Target framework is .NET Framework 4.7.2; references point to the MediaPortal 1.39 assemblies and `SubtitleDownloader.dll`.

## Origin and licence

See `NOTICE.md`.
