# Diagnose und Fehlersuche / Troubleshooting

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Über den COM-Port liefern `STATUS` (eine Zeile) und `LOG` (letzte 64 Ereignisse) Diagnosewerte. Die Debug-Ausgabe kommt auf dem **UART-Port** (115200), alle 10 s mit einer `[Diag]`-Zeile. Beim Start stehen dort Zeilen wie `[USB] IO5 = 0`, `[Profile] 2 Profile, aktiv: Standard` und `[Mem] SRAM frei … | PSRAM frei …`.

| Streifen bleiben nach „Display neu zeichnen“ | Im Editor **„Panel neu starten“** klicken (`PANEL`): startet die Display-Ansteuerung neu. Das Gerät macht das nach jedem Flash-Schreibzugriff auch selbst |
| Streifen / zerrissene Zeilen am linken Rand: **Test** | Im Editor **„Display neu zeichnen“** klicken (oder `REDRAW`). Weg: der Bildinhalt war gestört, die Ursache liegt beim Schreiben/Zeichnen. Bleibt er: die Panel-Ansteuerung ist gestört. Flash-Schreibzugriffe (Profil/Icon speichern) setzen die Ansteuerung kurz aus, danach zeichnet das Gerät automatisch neu |
| Streifen / zerrissene Zeilen am linken Rand | PSRAM-Bandbreite (wie im WetterCubePlus XL). Diagnose: `STATUS` und `LOG` über den COM-Port bzw. die `[Diag]`-Zeilen auf dem UART-Port ansehen: lange Flush-Zeiten (`max=`) und `[Flash]`-Zeilen zur selben Zeit sind der Verdacht |
| Der PC erkennt das Board nicht | Ist der **USB**-Port (nativ) angeschlossen, nicht nur der UART-Port? In den Arduino-Einstellungen *USB Mode: USB-OTG (TinyUSB)* und *USB CDC On Boot: Disabled* prüfen. Der Port am PC heißt „USB-Seriell-Gerät“ (Hersteller JPPeterson-lab); „USB-Enhanced-SERIAL CH343“ ist der UART-Port |
| Editor: „Keine Antwort vom Gerät“ | Meist wurde der UART-Port gewählt (er antwortet nie). Der Editor zeigt nur Espressif-Ports (nativer USB-Port); er erklärt den UART-Port, wenn man ihn über „Alle Ports anzeigen“ wählt. Außerdem: kein anderes Programm darf den COM-Port offen haben. An der Portkonfiguration in Windows muss nichts eingestellt werden (virtueller Port, Baudrate egal) |
| Windows meldet „USB-Gerät nicht erkannt“ | anderes Kabel (Datenkabel, nicht nur Laden), anderer Port |
| Kacheln leuchten, aber nichts passiert am PC | Im Log steht „PC meldet sich nicht als verbunden“: USB-Verbindung siehe oben. Tasten, die ein Programm nicht kennt, tun nichts (z. B. Strg+Shift+M ohne Teams) |
| Tasten kommen verzögert oder doppelt | Fokus auf dem richtigen Fenster? Das Board sendet an das Fenster im Vordergrund |
| `[Profile] LittleFS-Partition 'storage' nicht verfügbar` | falsche Partitionstabelle. *Partition Scheme: Custom* wählen, damit die `partitions.csv` verwendet wird. Das Gerät läuft mit einem Notprofil im RAM (Lauter, Leiser, Strg+Shift+M) |
| Ein Profil fehlt in der Liste | die Datei ist kein gültiges JSON. Defekte Dateien werden übersprungen |
| Uhr zeigt `--:--` | die Uhrzeit kommt später vom PC; derzeit noch nicht gesetzt |
| Der Rechner öffnet sich nicht | im Log `[Rechner] zu wenig Speicher`: LVGL-Pool ist knapp (192 KB, `build_opt.h`) |
| Absturz | das Gerät schreibt ein Coredump in die Partition `coredump` |

---

## English

Over the COM port `STATUS` (one line) and `LOG` (last 64 events) return diagnostic values. The debug output comes on the **UART port** (115200), with a `[Diag]` line every 10 s. At start-up it shows lines such as `[USB] IO5 = 0`, `[Profile] 2 Profile, aktiv: Standard` and `[Mem] SRAM frei … | PSRAM frei …`.

| Streaks stay after "Display neu zeichnen" | Click **"Panel neu starten"** in the editor (`PANEL`): restarts the display drive. The device also does this itself after every flash write |
| Streaks / torn lines at the left edge: **test** | Click **"Display neu zeichnen"** in the editor (or `REDRAW`). Gone: the image content was disturbed, the cause is in writing/drawing. Stays: the panel drive is disturbed. Flash writes (saving a profile/icon) pause the drive briefly; afterwards the device redraws automatically |
| Streaks / torn lines at the left edge | PSRAM bandwidth (as in the WetterCubePlus XL). Diagnosis: look at `STATUS` and `LOG` over the COM port or the `[Diag]` lines on the UART port: long flush times (`max=`) and `[Flash]` lines at the same time are the suspects |
| The PC does not detect the board | Is the **USB** (native) port connected, not just the UART port? Check *USB Mode: USB-OTG (TinyUSB)* and *USB CDC On Boot: Disabled* in the Arduino settings. On the PC the port is called "USB Serial Device" (manufacturer JPPeterson-lab); "USB-Enhanced-SERIAL CH343" is the UART port |
| Editor: "Keine Antwort vom Gerät" (no reply) | Usually the UART port was chosen (it never answers). The editor lists only Espressif ports (native USB port) and explains the UART port if chosen via "Alle Ports anzeigen". Also: no other program may have the COM port open. Nothing has to be configured in the Windows port settings (virtual port, baud rate irrelevant) |
| Windows reports "USB device not recognized" | another cable (data cable, not charge-only), another port |
| Tiles light up but nothing happens on the PC | The log says "PC meldet sich nicht als verbunden": see USB connection above. Keys that a program does not know do nothing (e.g. Ctrl+Shift+M without Teams) |
| Keys arrive late or twice | Is the focus on the right window? The board sends to the foreground window |
| `[Profile] LittleFS-Partition 'storage' nicht verfügbar` | wrong partition table. Choose *Partition Scheme: Custom* so that `partitions.csv` is used. The device runs with an emergency profile in RAM (volume up/down, Ctrl+Shift+M) |
| A profile is missing from the list | the file is not valid JSON. Broken files are skipped |
| Clock shows `--:--` | the time will come from the PC later; not yet set |
| The calculator does not open | the log shows `[Rechner] zu wenig Speicher`: the LVGL pool is tight (192 KB, `build_opt.h`) |
| Crash | the device writes a core dump to the `coredump` partition |
