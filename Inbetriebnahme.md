# Inbetriebnahme / Getting started

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Installieren (Web-Installer)
1. <https://jppeterson-lab.github.io/DeckPad/> in **Chrome oder Edge** öffnen.
2. Das Board über die Buchse **„UART“** anschließen. Die Buchse **„USB“** (nativ) muss dabei **frei** sein, sonst bricht die Installation ab.
3. **Installieren** klicken, im Fenster den Port **„USB-Enhanced-SERIAL CH343“** wählen. „Gerät löschen“ nur ankreuzen, wenn auch gespeicherte Profile und Icons gelöscht werden sollen (ohne den Haken ist es ein Update).
4. Danach das Kabel der Buchse **„USB“** mit dem PC verbinden. Windows richtet **Tastatur** und **COM-Port** beim ersten Mal selbst ein.

> **Selbst bauen** ist möglich, setzt aber gute Kenntnisse im ESP32-Umfeld voraus; siehe [Entwicklung](Entwicklung). Das Projekt ist komplett auf ESP-IDF umgestellt, die frühere Arduino-IDE-Variante gibt es nicht mehr.

### Erster Test
1. **Lauter / Leiser** antippen: die Windows-Lautstärke ändert sich.
2. **Strg+Shift+M** antippen: die Kombination geht an das Fenster im Vordergrund.
3. Den [Editor](https://jppeterson-lab.github.io/DeckPad/editor.html) öffnen und mit dem Board verbinden; dort lassen sich Profile anlegen (siehe [Profile](Profile)).

### Bedienung
- **Zahnrad** → Einstellungen: Helligkeit und Design (gelten für alle Profile), Profil-Roller, Schalter für Auto-Profilwechsel und „Tasten am PC ausführen“. **Home** zurück zum Deck.
- **Rechner-Symbol** / **Uhr-Symbol** in den Einstellungen: Taschenrechner, Timer und Stoppuhr.
- **Pfeile** unten auf dem Deck: voriges / nächstes Profil.

---

## English

### Install (web installer)
1. Open <https://jppeterson-lab.github.io/DeckPad/> in **Chrome or Edge**.
2. Connect the board via the **"UART"** port. The **"USB"** (native) port must be **free**, otherwise the installation aborts.
3. Click **Install**, choose the port **"USB-Enhanced-SERIAL CH343"** in the dialog. Only tick "erase device" if saved profiles and icons should be deleted too (without it this is an update).
4. Afterwards connect the cable of the **"USB"** port to the PC. Windows sets up the **keyboard** and **COM port** by itself the first time.

> **Building it yourself** is possible but requires good knowledge of the ESP32 world; see [Development](Entwicklung). The project is fully on ESP-IDF now; the former Arduino IDE variant is gone.

### First test
1. Tap **Lauter / Leiser** (volume up/down): the Windows volume changes.
2. Tap **Strg+Shift+M**: the combination goes to the foreground window.
3. Open the [editor](https://jppeterson-lab.github.io/DeckPad/editor.html) and connect to the board; profiles are created there (see [Profiles](Profile)).

### Operation
- **Gear** → settings: brightness and theme (apply to all profiles), profile roller, switches for auto profile switch and "run keys on the PC". **Home** returns to the deck.
- **Calculator icon** / **clock icon** in the settings: calculator, timer and stopwatch.
- **Arrows** at the bottom of the deck: previous / next profile.
