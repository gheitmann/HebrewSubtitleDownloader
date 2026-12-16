# Origin and licence

This repository contains a MediaPortal 1.39 port of **HebrewSubtitleDownloader** by yoavain, originally hosted at https://code.google.com/archive/p/hebrewsubtitledownloader/.

No licence file was present in the archived source tree; all rights remain with the original author.

Changes for this port:
- target framework .NET Framework 4.7.2 and MediaPortal 1.39 references
- `CompatibleVersion` updated to 1.39.0.0 in plugin and provider assemblies
- SVN versioning build events disabled and assembly versions set to 2.7.1.999
- SubtitleDownloader.dll 3.0.14.0 included in the MPE1 because the clean 1.39 target lacks that host dependency
- clean MPE1 manifest with `InstallFiles` Sections

The original source is otherwise unchanged except for build/port compatibility changes.
