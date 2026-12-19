# Sample Instrument Studio

Programm, mit dem sich aus eigenen Audiodateien ein spielbares virtuelles Instrument bauen lässt: Samples laden,
zuschneiden und bearbeiten (Time-Stretch, Tonhöhe, Umkehren, Fades), Spuren übereinanderlegen, mit internen und
fremden Effekten versehen, auf der Tastatur in Zonen oder als Drumset verteilen und als VST3 oder eigenständige App
exportieren.

Es läuft als **Standalone**-Studio und als **VST3**-Plugin in der DAW; dazu kommt jeder interne Effekt als eigenes VST3.
Das Handbuch (`docs/Handbuch.html`) öffnet sich im Programm mit F1. Änderungen stehen in [CHANGELOG.md](CHANGELOG.md).

## Bauen

C++20 mit [JUCE 8](https://juce.com), das CMake automatisch lädt. Nötig sind CMake ≥ 3.22, Git und

- **Windows:** Visual Studio 2022 oder neuer bzw. die Build Tools mit „Desktopentwicklung mit C++“
- **macOS:** Xcode ≥ 15

Unter Windows mit dem Skript, das die Compiler-Umgebung selbst einrichtet:

```powershell
.\build.ps1                    # Standalone, Debug
.\build.ps1 -Run               # bauen und starten
.\build.ps1 -Config Release    # alle Formate
```

Oder mit CMake (unter Windows in der Developer PowerShell):

```
cmake --preset ninja-debug
cmake --build --preset standalone-debug
ctest --preset debug
```

Ein vorhandener JUCE-Checkout lässt sich mit `-DSIS_JUCE_PATH=…` angeben.

## Aufbau

```
Source/Model/     Datenmodell und Projektdateien (.sisp)
Source/Audio/     Sampler-Engine, Wiedergabe, Bounce
Source/DSP/       interne Effekte
Source/Effects/   Effekte als eigenständige Plugins
Source/Export/    Export als VST3 und als App
Source/UI/        Oberfläche
tests/            Tests ohne Fenster und Audiogerät
```

Die Version steht nur in `project(... VERSION x.y.z)` in `CMakeLists.txt`.

## Lizenz

Copyright © 2026 WiskundeKnobbel (Philippe Nix)

Sample Instrument Studio steht unter der **GNU Affero General Public License v3.0** (siehe [LICENSE](LICENSE)). Das passt
zu JUCE, das ohne kommerzielle Lizenz nur unter AGPLv3 verwendet werden darf. Die mitgelieferten IBM-Plex-Schriften
stehen unter der SIL Open Font License (`assets/fonts/OFL.txt`).
