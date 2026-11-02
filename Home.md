# JPDeck Wiki

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

JPDeck (bis v0.6.1 „DeckPad“) ist ein **Stream-Deck-artiges Touch-Pad** auf dem Waveshare ESP32-S3-Touch-LCD-7B (7", 1024×600). Kacheln auf dem Display lösen am Windows-PC Lautstärke, Medientasten und Tastenkombinationen aus. Für den PC ist das Board eine **Tastatur plus ein COM-Port**. Tasten und Einstellungen sind in **Profilen** abgelegt, pro Programm eines. Zusätzlich gibt es einen Taschenrechner und einen Küchentimer mit Stoppuhr. Das Projekt ist ein **ESP-IDF-Projekt** (Arduino-ESP32 als Komponente), ohne WLAN und ohne OTA.

| Seite | Inhalt |
|---|---|
| [Hardware](Hardware) | Board, die zwei USB-Buchsen, USB/CAN-Umschaltung, Speicher |
| [Inbetriebnahme](Inbetriebnahme) | Web-Installer, erster Test am PC, Bedienung |
| [Profile](Profile) | Profile, Kacheln, Aktionen, Tastennamen, JSON-Format |
| [3D-Navigation](3D-Navigation) | Touch-Fläche wie eine Space Mouse (Drehen, Schwenken, Zoomen, Rollen), Streifen für Scrollen und Zeitleiste |
| [Live-Werte und Ruhezustand](Live-Werte-und-Ruhezustand) | Lautstärke, Mikrofon, CPU auf Kacheln; Display dimmen oder ausschalten; schneller Programmstart |
| [Icons und Auto-Profilwechsel](Auto-Profilwechsel) | Icons auf Kacheln, Helfer für den automatischen Profilwechsel |
| [USB und CDC](USB-und-CDC) | wie sich das Board am PC anmeldet, COM-Befehle |
| [Diagnose und Fehlersuche](Diagnose-und-Fehlersuche) | PC erkennt nichts, Tasten reagieren nicht, Speicher |
| [Entwicklung](Entwicklung) | Projektstruktur, PicoPixel-Export, Partitionen, Release-Ablauf |

---

## English

JPDeck (called "DeckPad" until v0.6.1) is a **Stream-Deck-style touch pad** on the Waveshare ESP32-S3-Touch-LCD-7B (7", 1024×600). Tiles on the display trigger volume, media keys and key combinations on the Windows PC. To the PC the board is a **keyboard plus a COM port**. Keys and settings are stored in **profiles**, one per program. There is also a calculator and a kitchen timer with stopwatch. The project is an **ESP-IDF project** (Arduino-ESP32 as a component), with no Wi-Fi and no OTA.

| Page | Content |
|---|---|
| [Hardware](Hardware) | board, the two USB ports, USB/CAN switch, storage |
| [Getting started](Inbetriebnahme) | web installer, first test on the PC, operation |
| [Profiles](Profile) | profiles, tiles, actions, key names, JSON format |
| [3D navigation](3D-Navigation) | touch surface like a Space Mouse (orbit, pan, zoom, roll), strips for scrolling and timeline |
| [Live values and idle state](Live-Werte-und-Ruhezustand) | volume, microphone, CPU on tiles; dim or switch off the display; fast program launch |
| [Icons and auto switch](Auto-Profilwechsel) | icons on tiles, helper for the automatic profile switch |
| [USB and CDC](USB-und-CDC) | how the board enumerates on the PC, COM commands |
| [Troubleshooting](Diagnose-und-Fehlersuche) | PC detects nothing, keys do not react, memory |
| [Development](Entwicklung) | project structure, PicoPixel export, partitions, release routine |
