# Hardware

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

| Bauteil | Details |
|---|---|
| Board | Waveshare ESP32-S3-Touch-LCD-7B: ESP32-S3, 16 MB Flash, 8 MB PSRAM (OPI) |
| Display | 7", 1024×600, 16-Bit-RGB |
| Touch | GT911, I²C |
| Backlight | PWM über den IO-Expander (I²C-Adresse 0x24) |

### Die zwei USB-C-Buchsen
- **UART:** USB-Seriell-Wandler (CH343) an UART0. Hier wird **geflasht**, und hier erscheint die **Debug-Ausgabe** (`Serial`, 115200).
- **USB:** der native USB-Port des ESP32-S3 an GPIO19 (D−) und GPIO20 (D+). Das ist die Verbindung zum PC: Tastatur plus COM-Port.

Beide Buchsen können gleichzeitig am PC hängen. Das Board wird über die jeweils angesteckte Buchse versorgt.

### USB und CAN teilen sich GPIO19/20
Auf dem Board hängen USB und der CAN-Transceiver an denselben Pins. **IO5 des IO-Expanders** schaltet um (Header `io_extension.h`: `0` = USB, `1` = CAN). Die RGB-Panel-Pins überschneiden sich nicht mit GPIO19/20.

Der Expander-Treiber merkt sich alle Ausgänge und schreibt sie bei jedem Zugriff komplett. Wird IO5 nie gesetzt, ist er nach dem Start `1` (CAN) und der native USB-Port bleibt tot. Das DeckPad setzt IO5 deshalb in `usbDeviceInit()` auf `DECK_USB_SELECT_LEVEL` (`src/app/app_config.h`). **Folge: CAN ist im DeckPad nicht nutzbar.** Die Polarität ist am Gerät noch nicht bestätigt; erkennt der PC nichts, den Wert auf `1` stellen.

### Speicher

| Bereich | Größe | Inhalt |
|---|---|---|
| `nvs` | 24 KB | Systemdaten |
| `factory` | 4 MB | Firmware, kein OTA |
| `coredump` | 64 KB | Absturzprotokoll |
| `storage` (LittleFS) | 11,9 MB | Profile, später Icons |
| PSRAM | 8 MB | Framebuffer 1,2 MB, LVGL-Pool 192 KB |

---

## English

| Part | Details |
|---|---|
| Board | Waveshare ESP32-S3-Touch-LCD-7B: ESP32-S3, 16 MB flash, 8 MB PSRAM (OPI) |
| Display | 7", 1024×600, 16-bit RGB |
| Touch | GT911, I²C |
| Backlight | PWM via the IO expander (I²C address 0x24) |

### The two USB-C ports
- **UART:** USB-serial bridge (CH343) on UART0. This is where you **flash** and where the **debug output** appears (`Serial`, 115200).
- **USB:** the ESP32-S3's native USB on GPIO19 (D−) and GPIO20 (D+). This is the link to the PC: keyboard plus COM port.

Both ports can be connected to the PC at the same time.

### USB and CAN share GPIO19/20
On the board USB and the CAN transceiver sit on the same pins. **IO5 of the IO expander** switches them (header `io_extension.h`: `0` = USB, `1` = CAN). The RGB panel pins do not overlap with GPIO19/20.

The expander driver remembers all outputs and rewrites them completely on every access. If IO5 is never set it is `1` (CAN) after start-up and the native USB port stays dead. The DeckPad therefore sets IO5 in `usbDeviceInit()` to `DECK_USB_SELECT_LEVEL` (`src/app/app_config.h`). **Consequence: CAN cannot be used with the DeckPad.** The polarity is not yet confirmed on the device; if the PC detects nothing, set the value to `1`.

### Storage

| Area | Size | Content |
|---|---|---|
| `nvs` | 24 KB | system data |
| `factory` | 4 MB | firmware, no OTA |
| `coredump` | 64 KB | crash dump |
| `storage` (LittleFS) | 11.9 MB | profiles, later icons |
| PSRAM | 8 MB | framebuffer 1.2 MB, LVGL pool 192 KB |
