# USB und CDC / USB and CDC

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Wie sich das Board anmeldet
Der native USB-Port meldet ein **Composite-Gerät** (Hersteller „JPPeterson-lab“, Produkt „DeckPad“) mit:
- **HID-Tastatur** (Tasten und Modifier),
- **HID Consumer Control** (Lautstärke, Play/Pause, …),
- **CDC** (virtueller COM-Port, in Windows unter *Anschlüsse (COM & LPT)*).

Der Treiber `usbser` bringt Windows 10/11 mit. Voraussetzung ist, dass IO5 des IO-Expanders auf USB steht (siehe [Hardware](Hardware)).

### COM-Befehle
Zeilenbasiert, Abschluss mit Enter (`\n` oder `\r\n`), Groß-/Kleinschreibung egal, Baudrate egal.

| Befehl | Antwort |
|---|---|
| `PING` | `PONG` |
| `STATUS` | eine Zeile: Version, Laufzeit, Speicher, Flush-Zeiten |
| `LOG` | die letzten 64 Ereignisse |

Andere Eingaben beantwortet das Gerät nicht. Weitere Befehle (Zeit setzen, Profile lesen und schreiben, aktives Programm melden) kommen mit dem nächsten Schritt; die Befehlstabelle steht in `src/usb/usb_cdc.cpp`.

Das Gerät schickt von sich aus nur bei Kacheln vom Typ `host` etwas: `ACTION <spec>`.

### Debug-Ausgabe
`Serial` liegt nicht auf dem COM-Port der Verbindung zum PC, sondern auf dem UART-Port (115200). Der Port zum PC heißt im Code `DeckSerial`.

---

## English

### How the board enumerates
The native USB port reports a **composite device** (manufacturer "JPPeterson-lab", product "DeckPad") with:
- **HID keyboard** (keys and modifiers),
- **HID Consumer Control** (volume, play/pause, …),
- **CDC** (virtual COM port, under *Ports (COM & LPT)* in Windows).

The `usbser` driver ships with Windows 10/11. It requires IO5 of the IO expander to be set to USB (see [Hardware](Hardware)).

### COM commands
Line based, terminated with Enter (`\n` or `\r\n`), case-insensitive, baud rate irrelevant.

| Command | Reply |
|---|---|
| `PING` | `PONG` |
| `STATUS` | one line: version, uptime, memory, flush times |
| `LOG` | the last 64 events |

Other input is not answered. More commands (set time, read and write profiles, report active program) come with the next step; the command table is in `src/usb/usb_cdc.cpp`.

The device only sends on its own for tiles of type `host`: `ACTION <spec>`.

### Debug output
`Serial` is not the COM port to the PC but the UART port (115200). The port to the PC is called `DeckSerial` in the code.
