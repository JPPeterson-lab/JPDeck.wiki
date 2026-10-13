# Inbetriebnahme / Getting started

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Empfohlen: Web-Installer
1. <https://jppeterson-lab.github.io/DeckPad/> in **Chrome oder Edge** öffnen.
2. Das Board über die Buchse **„UART“** anschließen. Die Buchse **„USB“** (nativ) muss dabei **frei** sein, sonst bricht die Installation ab.
3. **Installieren** klicken, im Fenster den Port **„USB-Enhanced-SERIAL CH343“** wählen. „Gerät löschen“ nur ankreuzen, wenn auch gespeicherte Profile und Icons gelöscht werden sollen (ohne den Haken ist es ein Update).
4. Danach das Kabel der Buchse **„USB“** mit dem PC verbinden. Windows richtet **Tastatur** und **COM-Port** beim ersten Mal selbst ein.

> **Selbst bauen** (ESP-IDF, `platforms/idf`) ist möglich, setzt aber gute Kenntnisse im ESP32-Umfeld voraus; siehe [Entwicklung](Entwicklung). Das Projekt wechselt mittelfristig von der Arduino IDE auf ESP-IDF; die Arduino-Anleitung unten ist nur noch eine Notlösung.

### Arduino IDE (Notlösung, läuft aus)

### 1. Arduino IDE einstellen
ESP32-Core ≥ 3.3, Bibliotheken **LVGL 8.x** und **ArduinoJson 7.x**, gemeinsame `lv_conf.h` in `Arduino/libraries/` (`LV_COLOR_16_SWAP 0`). Board **ESP32S3 Dev Module**:

| Menü | Wert |
|---|---|
| PSRAM | OPI PSRAM |
| Flash Size / Mode | 16 MB / QIO |
| Partition Scheme | Custom (`partitions.csv` im Sketch-Ordner) |
| USB Mode | **USB-OTG (TinyUSB)** |
| USB CDC On Boot | **Disabled** |

### 2. Flashen
Board mit der Buchse **UART** anschließen, den dortigen Port wählen, hochladen. Beim ersten Start formatiert das Gerät die Datenpartition und legt die Beispielprofile **Standard** und **Bambu Studio** an. Das dauert einen Moment; der Bootscreen zeigt den Fortschritt.

### 3. Mit dem PC verbinden
Zusätzlich die Buchse **USB** (nativ) mit dem Windows-11-PC verbinden. Windows installiert **HID-Tastatur** und **USB-Seriell-Gerät** selbst, ein Treiber ist nicht nötig. Das Deck zeigt oben „PC verbunden“.

### 4. Erster Test
1. **Lauter / Leiser** antippen: die Windows-Lautstärke ändert sich.
2. **Strg+Shift+M** antippen: die Kombination geht an das Fenster im Vordergrund.
3. COM-Port (Geräte-Manager → Anschlüsse) in einem Terminal öffnen, `PING` senden → `PONG`.

### Bedienung
- **Zahnrad** → Einstellungen: Helligkeit, Theme, Profil-Roller. **Home** zurück zum Deck.
- **Rechner-Symbol** / **Uhr-Symbol** in den Einstellungen: Taschenrechner, Timer und Stoppuhr.
- **Pfeile** unten auf dem Deck: voriges / nächstes Profil.

---

## English

### Recommended: web installer
1. Open <https://jppeterson-lab.github.io/DeckPad/> in **Chrome or Edge**.
2. Connect the board via the **"UART"** port. The **"USB"** (native) port must be **free**, otherwise the installation aborts.
3. Click **Install**, choose the port **"USB-Enhanced-SERIAL CH343"** in the dialog. Only tick "erase device" if saved profiles and icons should be deleted too (without it this is an update).
4. Afterwards connect the cable of the **"USB"** port to the PC. Windows sets up the **keyboard** and **COM port** by itself the first time.

> **Building it yourself** (ESP-IDF, `platforms/idf`) is possible but requires good knowledge of the ESP32 world; see [Development](Entwicklung). The project is moving from the Arduino IDE to ESP-IDF in the medium term; the Arduino instructions below are only a fallback.

### Arduino IDE (fallback, being phased out)

### 1. Set up the Arduino IDE
ESP32 core ≥ 3.3, libraries **LVGL 8.x** and **ArduinoJson 7.x**, shared `lv_conf.h` in `Arduino/libraries/` (`LV_COLOR_16_SWAP 0`). Board **ESP32S3 Dev Module** with the values from the table above (PSRAM *OPI*, 16 MB / QIO, partition scheme *Custom*, **USB Mode: USB-OTG (TinyUSB)**, **USB CDC On Boot: Disabled**).

### 2. Flash
Connect the board with the **UART** port, select that port, upload. On first start the device formats the data partition and creates the example profiles **Standard** and **Bambu Studio**. This takes a moment; the boot screen shows progress.

### 3. Connect to the PC
Also connect the **USB** (native) port to the Windows 11 PC. Windows installs the **HID keyboard** and **USB serial device** by itself, no driver needed. The deck shows "PC verbunden" at the top.

### 4. First test
1. Tap **Lauter / Leiser** (volume up/down): the Windows volume changes.
2. Tap **Strg+Shift+M**: the combination goes to the foreground window.
3. Open the COM port (Device Manager → Ports) in a terminal, send `PING` → `PONG`.

### Operation
- **Gear** → settings: brightness, theme, profile roller. **Home** returns to the deck.
- **Calculator icon** / **clock icon** in the settings: calculator, timer and stopwatch.
- **Arrows** at the bottom of the deck: previous / next profile.
