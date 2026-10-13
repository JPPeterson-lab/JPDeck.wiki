# Entwicklung / Development

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Aufbau

| Pfad | Inhalt |
|---|---|
| `Deckpad.ino` | Einstieg, Reihenfolge des Starts |
| `src/hardware/` | RGB-Panel, GT911, I²C, IO-Expander (aus dem WetterCubePlus XL), `backlight.*` |
| `src/display/` | LVGL-Anbindung mit Teilrendering |
| `src/usb/` | `usb_device.*` (HID + CDC, IO5-Umschaltung), `usb_cdc.*` (Befehlstabelle) |
| `src/app/` | `profiles.*` (Dateien), `deck_actions.*` (Aktionen), `deck_ui.*` (Kacheln, Einstellungen), `navigation.*`, `calculator.cpp`, `timer_screen.cpp` |
| `src/ui/` | **PicoPixel-Export**, nicht von Hand ändern |
| `partitions.csv`, `build_opt.h` | Partitionstabelle, Compiler-Schalter |
| `tools/` | `deploy_ui.sh`, `bump_version.sh`, `deploy_editor.sh`; `tools/editor/` der Profil-Editor |
| `docs/` | GitHub Pages: `index.html` ist eine Kopie des Editors |

Regel: `usb/` kennt keine Kacheln; `deck_ui.cpp` kennt kein USB.

### PicoPixel
Export nach `src/ui/`, danach `./tools/deploy_ui.sh`. Das Skript patcht den Export für die Arduino-IDE und prüft, dass alle vom Code benutzten Objekte noch da sind (u. a. `containergrid`, `rollerprofile`, `labellightchangevalue`, `buttoncalc`, `buttonclock`). Die Kacheln selbst entstehen im Code in `containergrid`; dort in PicoPixel nichts hineinsetzen.

### Bauen mit ESP-IDF (Hauptweg, für Erfahrene)
ESP-IDF 5.5.x unter `~/esp/esp-idf-v5.5.5`, dann `cd platforms/idf && bash build.sh flash <UART-Port>`. Release für den Web-Installer: `bash tools/prepare_release.sh` (baut, führt das Image zusammen und schreibt `docs/manifest.json`), danach committen und pushen. Beim Flashen darf der native USB-Port nicht an einem anderen Rechner hängen. Der Arduino-IDE-Build wird mittelfristig aufgegeben.

### Bauen mit arduino-cli (Notlösung)
```bash
arduino-cli compile --fqbn "esp32:esp32:esp32s3:PSRAM=opi,FlashSize=16M,FlashMode=qio,PartitionScheme=custom,USBMode=default,CDCOnBoot=default" .
```
Nach einer Änderung an `build_opt.h` den Build-Ordner leeren, sonst bleiben alte Objekte aus der Bibliothek im Zwischenspeicher.

### Neue Aktion hinzufügen
Typ in `deck_actions.h` ergänzen, Namen in `TYPE_NAMES`, Ausführung in `execute()`, Prüfung in `deckActionValid()`. UI und Profile brauchen keine Änderung.

### Neuen CDC-Befehl hinzufügen
In `src/usb/usb_cdc.cpp` eine Funktion schreiben und in `CMDS[]` eintragen. Zeilenlänge `CDC_LINE_MAX` für größere Nachrichten anheben (der Empfangspuffer hat 8 KB).

### Release-Ablauf
Nach Änderungen am Editor `bash tools/deploy_editor.sh` (Pages-Kopie). `bash tools/bump_version.sh <alt> <neu>`, `CHANGELOG.md` und `CHANGELOG.en.md` ergänzen, DEVLOG-Eintrag, kompilieren, committen.

---

## English

### Structure

| Path | Content |
|---|---|
| `Deckpad.ino` | entry point, start-up order |
| `src/hardware/` | RGB panel, GT911, I²C, IO expander (from the WetterCubePlus XL), `backlight.*` |
| `src/display/` | LVGL port with partial rendering |
| `src/usb/` | `usb_device.*` (HID + CDC, IO5 switch), `usb_cdc.*` (command table) |
| `src/app/` | `profiles.*` (files), `deck_actions.*` (actions), `deck_ui.*` (tiles, settings), `navigation.*`, `calculator.cpp`, `timer_screen.cpp` |
| `src/ui/` | **PicoPixel export**, do not edit by hand |
| `partitions.csv`, `build_opt.h` | partition table, compiler switches |
| `tools/` | `deploy_ui.sh`, `bump_version.sh`, `deploy_editor.sh`; `tools/editor/` the profile editor |
| `docs/` | GitHub Pages: `index.html` is a copy of the editor |

Rule: `usb/` knows nothing about tiles; `deck_ui.cpp` knows nothing about USB.

### PicoPixel
Export to `src/ui/`, then `./tools/deploy_ui.sh`. The script patches the export for the Arduino IDE and checks that all objects used by the code are still there (among others `containergrid`, `rollerprofile`, `labellightchangevalue`, `buttoncalc`, `buttonclock`). The tiles themselves are created in code inside `containergrid`; do not put anything into it in PicoPixel.

### Building with ESP-IDF (main path, for experienced users)
ESP-IDF 5.5.x in `~/esp/esp-idf-v5.5.5`, then `cd platforms/idf && bash build.sh flash <UART port>`. Release for the web installer: `bash tools/prepare_release.sh` (builds, merges the image and writes `docs/manifest.json`), then commit and push. While flashing the native USB port must not be connected to another computer. The Arduino IDE build will be dropped in the medium term.

### Building with arduino-cli (fallback)
See the command above. After changing `build_opt.h`, empty the build folder, otherwise old library objects stay in the cache.

### Adding an action
Add the type in `deck_actions.h`, the name in `TYPE_NAMES`, the execution in `execute()` and the check in `deckActionValid()`. UI and profiles need no change.

### Adding a CDC command
Write a function in `src/usb/usb_cdc.cpp` and add it to `CMDS[]`. Raise `CDC_LINE_MAX` for larger messages (the receive buffer is 8 KB).

### Release routine
After editor changes `bash tools/deploy_editor.sh` (Pages copy). `bash tools/bump_version.sh <old> <new>`, extend `CHANGELOG.md` and `CHANGELOG.en.md`, add a DEVLOG entry, compile, commit.
