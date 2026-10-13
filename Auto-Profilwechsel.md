# Icons und automatischer Profilwechsel / Icons and automatic profile switch

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Icons
Im [Editor](https://jppeterson-lab.github.io/DeckPad/editor.html) bei einer Kachel **Symbol wählen** (Emoji) oder **Bild laden …** (PNG, JPG, SVG). Der Editor rechnet das Bild auf 32–80 px um (RGB565 mit Transparenz) und lädt es beim Speichern ins Gerät (`/icons/<id>.bin`, bis 96 × 96 px). Icons gelten für alle Profile; im Profil steht nur die Icon-ID (`"icon": "e1f50a-48"`). Mit Text darunter besser 48 px oder kleiner. Die Bilder liegen zur Anzeige im PSRAM; viele große Icons belasten die gleiche Bandbreite wie das Display.

### Automatischer Profilwechsel
Einschalten unter **Einstellungen → Automatischer Profilwechsel** (Standard: aus; das Gerät merkt sich die Einstellung).

**Helfer auf dem PC** (Windows, nichts zu installieren):
1. [`deckpad-helper.ps1`](https://jppeterson-lab.github.io/DeckPad/deckpad-helper.ps1) und [`start-helper.cmd`](https://jppeterson-lab.github.io/DeckPad/start-helper.cmd) in einen Ordner speichern (Rechtsklick → *Link speichern unter*; bei Warnungen: Dateieigenschaften → *Zulassen*).
2. `start-helper.cmd` doppelklicken. Autostart: Verknüpfung in den Ordner `shell:startup`.
3. Im Profil das Feld **Programm** setzen (Name aus dem Task-Manager, z. B. `bambu-studio.exe`; Groß-/Kleinschreibung und `.exe` sind egal).

**Verhalten:** Der Helfer meldet das Programm im Vordergrund (`ACTIVE chrome.exe`). Das DeckPad wählt das Profil mit passendem Programm, sonst **Standard**. Das Display zeigt in den Einstellungen, ob der Helfer erkannt wird. Der Helfer sendet nur den Programmnamen und liest keine Fensterinhalte.

**COM-Port:** Er gehört immer nur einem Programm. Der Helfer gibt ihn frei, solange ein Fenster mit „DeckPad Editor“ im Titel im Vordergrund ist. Bleibt der Editor verbunden, hilft **Trennen**.

**Fehlersuche:** Der Helfer zeigt (im sichtbaren Start mit `powershell -ExecutionPolicy Bypass -File deckpad-helper.ps1`) „Verbunden mit DeckPad an COMx“. Zeigt das DeckPad „kein Helfer erkannt“: läuft der Helfer, ist der Editor getrennt, ist das Kabel am USB-Port?

### Tasten am PC ausführen (ohne USB-Tastatur)
Zweiter Schalter: **Einstellungen → Tasten am PC ausführen** (Standard: aus). Das Board schickt jede Aktion als `DO <typ> <angabe>` (Typen `media`, `keys`, `text`, `run`) über den COM-Port; der Helfer führt sie aus (`SendInput`, `Start-Process`). Ohne laufenden Helfer passiert nichts (das Display zeigt den Helferstatus, das Log „PC-Helfer nicht erkannt“). Nützlich für Boards, die keine USB-Tastatur sein können (z. B. ESP32-P4), und als Ausweichweg. Der Helfer führt alles aus, was das angeschlossene DeckPad schickt: nur selbst eingesteckte Geräte verwenden. Tastenkürzel: Buchstaben und Ziffern folgen dem Layout des PCs (`DECK_KEY_LAYOUT`).

---

## English---

## English

### Icons
In the [editor](https://jppeterson-lab.github.io/DeckPad/editor.html) choose **Symbol wählen** (emoji) or **Bild laden …** (PNG, JPG, SVG) for a tile. The editor converts the image to 32–80 px (RGB565 with transparency) and uploads it on save (`/icons/<id>.bin`, up to 96 × 96 px). Icons are shared by all profiles; the profile only stores the icon id (`"icon": "e1f50a-48"`). With text underneath prefer 48 px or smaller. Images live in PSRAM while displayed; many large icons load the same bandwidth as the display.

### Automatic profile switch
Enable it under **settings → Automatischer Profilwechsel** (default: off; the device remembers it).

**Helper on the PC** (Windows, nothing to install):
1. Save [`deckpad-helper.ps1`](https://jppeterson-lab.github.io/DeckPad/deckpad-helper.ps1) and [`start-helper.cmd`](https://jppeterson-lab.github.io/DeckPad/start-helper.cmd) into a folder (right-click → *Save link as*; on warnings: file properties → *Unblock*).
2. Double-click `start-helper.cmd`. Autostart: shortcut in the folder `shell:startup`.
3. Set the profile's **Programm** field (name from Task Manager, e.g. `bambu-studio.exe`; case and `.exe` do not matter).

**Behaviour:** the helper reports the foreground program (`ACTIVE chrome.exe`). The DeckPad picks the profile with the matching program, otherwise **Standard**. The settings screen shows whether the helper is detected. The helper only sends the program name and reads no window contents.

**COM port:** it can belong to one program only. The helper releases it while a window with "DeckPad Editor" in the title is in the foreground. If the editor stays connected, use **Trennen**.

**Troubleshooting:** the helper prints "Verbunden mit DeckPad an COMx" (visible start with `powershell -ExecutionPolicy Bypass -File deckpad-helper.ps1`). If the DeckPad shows "kein Helfer erkannt": is the helper running, is the editor disconnected, is the cable in the USB port?

### Run keys on the PC (without a USB keyboard)
Second switch: **settings → Tasten am PC ausführen** (default: off). The board sends every action as `DO <type> <spec>` (types `media`, `keys`, `text`, `run`) over the COM port; the helper performs it (`SendInput`, `Start-Process`). Without a running helper nothing happens (the display shows the helper status, the log says "PC-Helfer nicht erkannt"). Useful for boards that cannot be a USB keyboard (e.g. ESP32-P4) and as a fallback. The helper executes everything the connected DeckPad sends: only use devices you plugged in yourself. Shortcuts: letters and digits follow the PC's layout (`DECK_KEY_LAYOUT`).
