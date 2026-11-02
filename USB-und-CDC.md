# USB und CDC / USB and CDC

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Wie sich das Board anmeldet
Der native USB-Port meldet ein **Composite-Gerät** (Hersteller „JPPeterson-lab“, Produkt „JPDeck“) mit:
- **HID-Tastatur** (Tasten und Modifier),
- **HID Consumer Control** (Lautstärke, Play/Pause, …),
- **HID-Maus** (seit v0.8.0, für die [3D-Navigation](3D-Navigation): Bewegung, Mausrad, fünf Tasten),
- **CDC** (virtueller COM-Port, in Windows unter *Anschlüsse (COM & LPT)*).

Der Treiber `usbser` bringt Windows 10/11 mit. Voraussetzung ist, dass IO5 des IO-Expanders auf USB steht (siehe [Hardware](Hardware)).

### COM-Befehle
Zeilenbasiert, Abschluss mit Enter (`\n` oder `\r\n`), Groß-/Kleinschreibung egal, Baudrate egal.

| Befehl | Antwort |
|---|---|
| `PING` | `PONG` |
| `VER` | `JPDECK <Version>` |
| `LIST` | eine JSON-Zeile mit allen Profilen und dem aktiven |
| `GET <id>` | das Profil als eine JSON-Zeile |
| `PUT <id> <json>` | Profil anlegen/überschreiben → `OK` oder `ERR <Grund>` |
| `DEL <id>` | Profil löschen (das letzte bleibt) → `OK` / `ERR …` |
| `USE <id>` | Profil auf dem Gerät aktivieren → `OK` / `ERR …` |
| `QUICK <id1> … <id5>` | Tasten P1–P5 belegen (`-` = frei) → `OK`; `LIST` liefert die Belegung als `quick` |
| `TIME <Unix-Sekunden UTC>` | Uhrzeit setzen → `OK` |
| `DO <typ> <angabe>` (Gerät → PC) | im Modus „Tasten am PC ausführen“: Aktion für den Helfer |
| `IDLE <sekunden> <helligkeit>` | Display-Ruhezustand: Sekunden bis zum Abdunkeln (0 = nie), Helligkeit in % (0 = ganz aus bis zum Antippen) → `OK`; `LIST` liefert `idle` |
| `LIVE vol=45 mute=0 mic=1 cpu=23 ram=61` (PC → Gerät) | Messwerte des Helfers, einmal pro Sekunde, ohne Antwort |
| `ACTIVE <programm.exe>` | Vordergrundprogramm melden (PC-Helfer) → `OK` / `OK aus` |
| `ICONBEGIN <id> <w> <h>` / `ICONDATA <base64>` / `ICONEND` | Icon hochladen (je `OK`/`ERR …`) |
| `ICONLIST` / `ICONGET <id>` / `ICONDEL <id>` | Icons auflisten, lesen (`ICON <w> <h> <base64>`), löschen |
| `REDRAW` | ganzes Display neu zeichnen → `OK` |
| `PANEL` | Display-Ansteuerung (Panel-DMA) neu starten → `OK` |
| `STATUS` | eine Zeile: Version, Laufzeit, Speicher, Flush-Zeiten |
| `LOG` | die letzten 64 Ereignisse, eingerahmt von `--- LOG Anfang ---` / `--- LOG Ende ---` |

Andere Eingaben beantwortet das Gerät nicht. Weitere Befehle werden in `src/app/host_commands.cpp` mit `usbCdcRegister()` angemeldet.

Das Gerät schickt von sich aus nur bei Kacheln vom Typ `host` etwas: `ACTION <spec>`.

### Debug-Ausgabe
`Serial` liegt nicht auf dem COM-Port der Verbindung zum PC, sondern auf dem UART-Port (115200). Der Port zum PC heißt im Code `DeckSerial`.

---

## English

### How the board enumerates
The native USB port reports a **composite device** (manufacturer "JPPeterson-lab", product "JPDeck") with:
- **HID keyboard** (keys and modifiers),
- **HID Consumer Control** (volume, play/pause, …),
- **HID mouse** (since v0.8.0, for the [3D navigation](3D-Navigation): movement, wheel, five buttons),
- **CDC** (virtual COM port, under *Ports (COM & LPT)* in Windows).

The `usbser` driver ships with Windows 10/11. It requires IO5 of the IO expander to be set to USB (see [Hardware](Hardware)).

### COM commands
Line based, terminated with Enter (`\n` or `\r\n`), case-insensitive, baud rate irrelevant.

| Command | Reply |
|---|---|
| `PING` | `PONG` |
| `VER` | `JPDECK <version>` |
| `LIST` | one JSON line with all profiles and the active one |
| `GET <id>` | the profile as one JSON line |
| `PUT <id> <json>` | create/overwrite a profile → `OK` or `ERR <reason>` |
| `DEL <id>` | delete a profile (the last one stays) → `OK` / `ERR …` |
| `USE <id>` | activate a profile on the device → `OK` / `ERR …` |
| `QUICK <id1> … <id5>` | assign keys P1–P5 (`-` = free) → `OK`; `LIST` returns the assignment as `quick` |
| `TIME <unix seconds UTC>` | set the time → `OK` |
| `DO <type> <spec>` (device → PC) | in "run keys on the PC" mode: action for the helper |
| `IDLE <seconds> <brightness>` | display idle state: seconds until dimming (0 = never), brightness in % (0 = fully off until touched) → `OK`; `LIST` returns `idle` |
| `LIVE vol=45 mute=0 mic=1 cpu=23 ram=61` (PC → device) | readings from the helper, once per second, no reply |
| `ACTIVE <program.exe>` | report foreground program (PC helper) → `OK` / `OK aus` |
| `ICONBEGIN <id> <w> <h>` / `ICONDATA <base64>` / `ICONEND` | upload an icon (each `OK`/`ERR …`) |
| `ICONLIST` / `ICONGET <id>` / `ICONDEL <id>` | list, read (`ICON <w> <h> <base64>`), delete icons |
| `REDRAW` | redraw the whole display → `OK` |
| `PANEL` | restart the display drive (panel DMA) → `OK` |
| `STATUS` | one line: version, uptime, memory, flush times |
| `LOG` | the last 64 events, framed by `--- LOG Anfang ---` / `--- LOG Ende ---` |

Other input is not answered. More commands are registered in `src/app/host_commands.cpp` with `usbCdcRegister()`.

The device only sends on its own for tiles of type `host`: `ACTION <spec>`.

### Debug output
`Serial` is not the COM port to the PC but the UART port (115200). The port to the PC is called `DeckSerial` in the code.
