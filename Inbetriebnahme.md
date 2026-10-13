# Inbetriebnahme / Getting started

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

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
