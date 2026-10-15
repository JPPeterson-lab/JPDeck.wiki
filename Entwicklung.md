# Entwicklung / Development

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Aufbau

| Pfad | Inhalt |
|---|---|
| `main/main.cpp` | Einstieg, Reihenfolge des Starts |
| `src/hardware/` | RGB-Panel, GT911, I²C, IO-Expander (aus dem WetterCubePlus XL), `backlight.*` |
| `src/display/` | LVGL-Anbindung mit Teilrendering |
| `src/usb/` | `usb_device_idf.cpp` (esp_tinyusb: HID + CDC, IO5-Umschaltung), `usb_cdc.*` (Befehlstabelle), `keyboard_layouts.h` |
| `src/app/` | `profiles.*` (Dateien), `deck_actions.*` (Aktionen), `deck_ui.*` (Kacheln, Einstellungen), `navigation.*`, `calculator.cpp`, `timer_screen.cpp`, `icons.*`, `host_commands.*`, `settings_extras.*` |
| `src/ui/` | **PicoPixel-Export**, nicht von Hand ändern |
| `CMakeLists.txt`, `sdkconfig.defaults`, `partitions.csv`, `conf/lv_conf.h` | Projekt, Konfiguration (flash-sicherer Display-Treiber, PSRAM 120 MHz), Partitionen, LVGL |
| `build.sh`, `tools/` | Bauen/Flashen; `prepare_release.sh`, `deploy_ui.sh`, `deploy_editor.sh`, `bump_version.sh`, `editor/`, `helper-app/` (Windows-Helfer in C#), `build_helper.sh` |
| `docs/` | GitHub Pages: Web-Installer (`index.html`), Editor (`editor.html`), Helfer, Firmware-Image |

Regel: `usb/` kennt keine Kacheln; `deck_ui.cpp` kennt kein USB.

### Bauen (für Erfahrene)
ESP-IDF 5.5.x unter `~/esp/esp-idf-v5.5.5`, dann `bash build.sh flash <UART-Port>`. Beim Flashen darf der native USB-Port nicht an einem anderen Rechner hängen. Nach Änderungen an `sdkconfig.defaults`: `bash build.sh clean`. Arduino-ESP32 3.3, LVGL 8.4 und ArduinoJson 7 kommen über den Komponentenmanager (`main/idf_component.yml`).

### PicoPixel
Export nach `src/ui/`, danach `./tools/deploy_ui.sh`. Das Skript benennt die Bilder in `.inc` um (sonst doppelt übersetzt), schaltet die Screen-Überblendung ab und prüft, dass alle vom Code benutzten Objekte noch da sind (u. a. `containergrid`, `rollerprofile`, `labellightchangevalue`, `buttoncalc`, `buttonclock`). Die Kacheln selbst entstehen im Code in `containergrid`.

### Neue Aktion hinzufügen
Typ in `deck_actions.h` ergänzen, Namen in `TYPE_NAMES`, Ausführung in `execute()`, Prüfung in `deckActionValid()`. UI und Profile brauchen keine Änderung.

### Neuen CDC-Befehl hinzufügen
In `src/app/host_commands.cpp` eine Funktion schreiben und mit `usbCdcRegister()` anmelden. Zeilenlänge `CDC_LINE_MAX` in `src/usb/usb_cdc.cpp` für größere Nachrichten anheben.

### Release (Web-Installer)
`bash tools/bump_version.sh <alt> <neu>`, `CHANGELOG.md` und `CHANGELOG.en.md` ergänzen, DEVLOG-Eintrag, dann `bash tools/prepare_release.sh` (baut, führt das Image zusammen, schreibt `docs/manifest.json`), nach Änderungen am Editor `bash tools/deploy_editor.sh`, committen und pushen.

---

## English

### Structure

| Path | Content |
|---|---|
| `main/main.cpp` | entry point, start-up order |
| `src/hardware/` | RGB panel, GT911, I²C, IO expander (from the WetterCubePlus XL), `backlight.*` |
| `src/display/` | LVGL port with partial rendering |
| `src/usb/` | `usb_device_idf.cpp` (esp_tinyusb: HID + CDC, IO5 switch), `usb_cdc.*` (command table), `keyboard_layouts.h` |
| `src/app/` | `profiles.*` (files), `deck_actions.*` (actions), `deck_ui.*` (tiles, settings), `navigation.*`, `calculator.cpp`, `timer_screen.cpp`, `icons.*`, `host_commands.*`, `settings_extras.*` |
| `src/ui/` | **PicoPixel export**, do not edit by hand |
| `CMakeLists.txt`, `sdkconfig.defaults`, `partitions.csv`, `conf/lv_conf.h` | project, configuration (flash-safe display driver, PSRAM 120 MHz), partitions, LVGL |
| `build.sh`, `tools/` | build/flash; `prepare_release.sh`, `deploy_ui.sh`, `deploy_editor.sh`, `bump_version.sh`, `editor/`, `helper-app/` (Windows-Helfer in C#), `build_helper.sh` |
| `docs/` | GitHub Pages: web installer (`index.html`), editor (`editor.html`), helper, firmware image |

Rule: `usb/` knows nothing about tiles; `deck_ui.cpp` knows nothing about USB.

### Building (for experienced users)
ESP-IDF 5.5.x in `~/esp/esp-idf-v5.5.5`, then `bash build.sh flash <UART port>`. While flashing the native USB port must not be connected to another computer. After changing `sdkconfig.defaults`: `bash build.sh clean`. Arduino-ESP32 3.3, LVGL 8.4 and ArduinoJson 7 come through the component manager (`main/idf_component.yml`).

### PicoPixel
Export to `src/ui/`, then `./tools/deploy_ui.sh`. The script renames images to `.inc` (otherwise compiled twice), disables the screen fade and checks that all objects used by the code are still there (among others `containergrid`, `rollerprofile`, `labellightchangevalue`, `buttoncalc`, `buttonclock`). The tiles themselves are created in code inside `containergrid`.

### Adding an action
Add the type in `deck_actions.h`, the name in `TYPE_NAMES`, the execution in `execute()` and the check in `deckActionValid()`. UI and profiles need no change.

### Adding a CDC command
Write a function in `src/app/host_commands.cpp` and register it with `usbCdcRegister()`. Raise `CDC_LINE_MAX` in `src/usb/usb_cdc.cpp` for larger messages.

### Release (web installer)
`bash tools/bump_version.sh <old> <new>`, extend `CHANGELOG.md` and `CHANGELOG.en.md`, add a DEVLOG entry, then `bash tools/prepare_release.sh` (builds, merges the image, writes `docs/manifest.json`), after editor changes `bash tools/deploy_editor.sh`, commit and push.
