# Icons und automatischer Profilwechsel / Icons and automatic profile switch

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Icons
Im [Editor](https://jppeterson-lab.github.io/DeckPad/editor.html) bei einer Kachel **Symbol wählen** (Emoji) oder **Bild laden …** (PNG, JPG, SVG). Der Editor rechnet das Bild auf 32–80 px um (RGB565 mit Transparenz) und lädt es beim Speichern ins Gerät (`/icons/<id>.bin`, bis 96 × 96 px). Icons gelten für alle Profile; im Profil steht nur die Icon-ID (`"icon": "e1f50a-48"`). Mit Text darunter besser 48 px oder kleiner. Die Bilder liegen zur Anzeige im PSRAM; viele große Icons belasten die gleiche Bandbreite wie das Display.

### Automatischer Profilwechsel
Einschalten unter **Einstellungen → Automatischer Profilwechsel** (Standard: aus; das Gerät merkt sich die Einstellung).

**Helfer auf dem PC** (Windows, nichts zu installieren):
1. [`DeckPad-Helper.exe`](https://jppeterson-lab.github.io/DeckPad/DeckPad-Helper.exe) herunterladen und doppelklicken. Die Datei ist nicht signiert, Windows zeigt SmartScreen: **Weitere Informationen → Trotzdem ausführen**.
2. Das Fenster zeigt „DeckPad verbunden“ mit dem COM-Port und dem Vordergrundprogramm. Schließen versteckt es im Infobereich, **Beenden** beendet den Helfer.
3. Im Profil das Feld **Programm** setzen (Name aus dem Task-Manager, z. B. `bambu-studio.exe`; Groß-/Kleinschreibung und `.exe` sind egal).

**Optionen** (im Helfer-Fenster, beide standardmäßig **aus**): *Mit Windows starten (im Hintergrund)* legt einen Autostart-Eintrag für den aktuellen Benutzer an (`--tray`, startet unsichtbar); ohne Haken läuft der Helfer nur, wenn Sie ihn starten. *Beenden, wenn das DeckPad getrennt wird* beendet ihn beim Abziehen des Kabels.

**Verhalten:** Der Helfer meldet das Programm im Vordergrund (`ACTIVE chrome.exe`). Das DeckPad wählt das Profil mit passendem Programm, sonst **Standard**. Das Display zeigt in den Einstellungen, ob der Helfer erkannt wird. Der Helfer sendet nur den Programmnamen und liest keine Fensterinhalte.

**COM-Port:** Er gehört immer nur einem Programm. Der Helfer gibt ihn frei, solange ein Fenster mit „DeckPad Editor“ im Titel im Vordergrund ist. Bleibt der Editor verbunden, hilft **Trennen**.

**Fehlersuche:** Das Ereignisfenster des Helfers zeigt „Verbunden mit dem DeckPad an COMx“. Zeigt das DeckPad „kein Helfer erkannt“: läuft der Helfer, ist der Editor getrennt, ist das Kabel am USB-Port?

### Tasten am PC ausführen (ohne USB-Tastatur)
Zweiter Schalter: **Einstellungen → Tasten am PC ausführen** (Standard: aus). Das Board schickt jede Aktion als `DO <typ> <angabe>` (Typen `media`, `keys`, `text`, `run`) über den COM-Port; der Helfer führt sie aus (`SendInput`, Programmstart). Ohne laufenden Helfer passiert nichts (das Display zeigt den Helferstatus, das Log „PC-Helfer nicht erkannt“). Nützlich für Boards, die keine USB-Tastatur sein können (z. B. ESP32-P4), und als Ausweichweg. Der Helfer führt alles aus, was das angeschlossene DeckPad schickt: nur selbst eingesteckte Geräte verwenden. Tastenkürzel: Buchstaben und Ziffern folgen dem Layout des PCs (`DECK_KEY_LAYOUT`).

---

## English---

## English

### Icons
In the [editor](https://jppeterson-lab.github.io/DeckPad/editor.html) choose **Symbol wählen** (emoji) or **Bild laden …** (PNG, JPG, SVG) for a tile. The editor converts the image to 32–80 px (RGB565 with transparency) and uploads it on save (`/icons/<id>.bin`, up to 96 × 96 px). Icons are shared by all profiles; the profile only stores the icon id (`"icon": "e1f50a-48"`). With text underneath prefer 48 px or smaller. Images live in PSRAM while displayed; many large icons load the same bandwidth as the display.

### Automatic profile switch
Enable it under **settings → Automatischer Profilwechsel** (default: off; the device remembers it).

**Helper on the PC** (Windows, nothing to install):
1. Download [`DeckPad-Helper.exe`](https://jppeterson-lab.github.io/DeckPad/DeckPad-Helper.exe) and double-click it. The file is unsigned, so Windows shows SmartScreen: **More info → Run anyway**.
2. The window shows "DeckPad verbunden" with the COM port and the foreground program. Closing it hides it in the tray, **Beenden** quits the helper.
3. Set the profile's **Programm** field (name from Task Manager, e.g. `bambu-studio.exe`; case and `.exe` do not matter).

**Options** (in the helper window, both **off** by default): *Mit Windows starten (im Hintergrund)* adds an autostart entry for the current user (`--tray`, starts hidden); without the tick the helper only runs when you start it. *Beenden, wenn das DeckPad getrennt wird* quits it when the cable is pulled.

**Behaviour:** the helper reports the foreground program (`ACTIVE chrome.exe`). The DeckPad picks the profile with the matching program, otherwise **Standard**. The settings screen shows whether the helper is detected. The helper only sends the program name and reads no window contents.

**COM port:** it can belong to one program only. The helper releases it while a window with "DeckPad Editor" in the title is in the foreground. If the editor stays connected, use **Trennen**.

**Troubleshooting:** the helper's event list shows "Verbunden mit dem DeckPad an COMx". If the DeckPad shows "kein Helfer erkannt": is the helper running, is the editor disconnected, is the cable in the USB port?

### Run keys on the PC (without a USB keyboard)
Second switch: **settings → Tasten am PC ausführen** (default: off). The board sends every action as `DO <type> <spec>` (types `media`, `keys`, `text`, `run`) over the COM port; the helper performs it (`SendInput`, Programmstart). Without a running helper nothing happens (the display shows the helper status, the log says "PC-Helfer nicht erkannt"). Useful for boards that cannot be a USB keyboard (e.g. ESP32-P4) and as a fallback. The helper executes everything the connected DeckPad sends: only use devices you plugged in yourself. Shortcuts: letters and digits follow the PC's layout (`DECK_KEY_LAYOUT`).
