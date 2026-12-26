# HebrewSubtitleDownloader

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

## Building

Projects are in `HebrewSubtitleDownloader/`, `SubsCenterOrg/`, `Sratim/` and `SratimUtils/` under `trunk/`. Target framework is .NET Framework 4.7.2; references point to the MediaPortal 1.39 assemblies and `SubtitleDownloader.dll`.

## Origin and licence

See `NOTICE.md`.

<!-- final-verification-screenshots -->
## Screenshots

Curated screenshots from the MediaPortal 1.39 end-to-end verification (HebrewSubtitleDownloader, x64, seeded test data):

| Skin | View | Screenshot |
| --- | --- | --- |
| Apollo | Main window | ![HebrewSubtitleDownloader – Apollo – Main window](docs/screenshots/x64-Apollo-main-01.png) |
| Apollo | Interaction state | ![HebrewSubtitleDownloader – Apollo – Interaction state](docs/screenshots/x64-Apollo-interact-02.png) |
| Ares | Main window | ![HebrewSubtitleDownloader – Ares – Main window](docs/screenshots/x64-Ares-main-01.png) |
| Ares | Interaction state | ![HebrewSubtitleDownloader – Ares – Interaction state](docs/screenshots/x64-Ares-interact-02.png) |
