# Live-Werte, Ruhezustand und schneller Programmstart / Live values, idle state and fast launch

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Live-Werte auf Kacheln
Der [Windows-Helfer](Auto-Profilwechsel) meldet jede Sekunde Messwerte des PCs. Eine Kachel kann einen davon **unter ihrer Beschriftung** anzeigen, ohne ihre Aktion zu verlieren. Im Editor: Kachel wählen, **Live-Wert vom PC (optional)**.

| Live-Wert | Anzeige | Rot, wenn |
|---|---|---|
| `vol` | Lautstärke in % oder „Stumm“ | Wiedergabe stumm |
| `mute` | „Ton an“ / „Ton aus“ | Wiedergabe stumm |
| `mic` | „Mikro an“ / „Mikro aus“ | Mikrofon stumm |
| `cpu` | CPU-Last in % | ab 90 % |
| `ram` | Arbeitsspeicher-Last in % | ab 90 % |

Ohne laufenden Helfer (oder ohne Mikrofon/Lautsprecher) steht „--“ da. Die Vorlagen „Stumm mit Lautstärke-Anzeige“, „Mikrofon-Taste mit Anzeige“, „CPU-Last“ und „Arbeitsspeicher“ im Editor setzen es gleich mit. Die Kachel zeigt nur an, was gerade ist; zum Umschalten bleibt ihre Aktion (z. B. die Medientaste „Stumm“). Gemessen wird das Standardgerät für Wiedergabe und Aufnahme.

### Display im Ruhezustand
Im Editor, Bereich **Display im Ruhezustand** (links unter der Schnellwahl):
- **Abdunkeln nach:** Nie, 15 s, 30 s, 1, 2, 5, 10, 30 Minuten oder 1 Stunde ohne Antippen.
- **Dann:** auf 3 bis 50 % dimmen oder das Display **ganz ausschalten** (bis zum nächsten Antippen).

Das **erste Antippen** weckt das Display und löst **keine Taste** aus. Läuft der Küchentimer ab, weckt der Alarm das Display und hält es hell. Standard: Nie. Die Einstellung gilt für das ganze Gerät.

### Programme schneller starten
Läuft der Helfer, startet die Aktion **Programm, Datei oder Link** das Ziel **sofort** über den Helfer, statt wie bisher Win+R zu tippen (das brauchte rund eine Sekunde). Der Helfer versteht Programmnamen (`notepad`), Pfade (auch mit Leerzeichen), Ordner, Internetadressen und Programme mit Argumenten (`notepad datei.txt`). Ohne Helfer bleibt der alte Weg über den Windows-Dialog.

---

## English

### Live values on tiles
The [Windows helper](Auto-Profilwechsel) reports readings from the PC every second. A tile can show one of them **below its label** without losing its action. In the editor: select the tile, **Live-Wert vom PC (optional)**.

| Live value | Shows | Red when |
|---|---|---|
| `vol` | volume in % or "Stumm" | playback muted |
| `mute` | "Ton an" / "Ton aus" | playback muted |
| `mic` | "Mikro an" / "Mikro aus" | microphone muted |
| `cpu` | CPU load in % | 90 % or more |
| `ram` | memory load in % | 90 % or more |

Without a running helper (or without microphone/speakers) it shows "--". The editor templates "Stumm mit Lautstärke-Anzeige", "Mikrofon-Taste mit Anzeige", "CPU-Last" and "Arbeitsspeicher" set it up right away. The tile only displays the current state; to toggle, its action stays (e.g. the media key "Stumm"). The default device for playback and recording is measured.

### Display idle state
In the editor, section **Display im Ruhezustand** (left, below the quick select):
- **Abdunkeln nach:** never, 15 s, 30 s, 1, 2, 5, 10, 30 minutes or 1 hour without touch.
- **Dann:** dim to 3 to 50 % or switch the display **fully off** (until the next touch).

The **first touch** wakes the display and triggers **no key**. If the kitchen timer runs out, the alarm wakes the display and keeps it bright. Default: never. The setting applies to the whole device.

### Launch programs faster
While the helper runs, the action **Programm, Datei oder Link** starts the target **immediately** through the helper instead of typing Win+R (which took about a second). The helper understands program names (`notepad`), paths (also with spaces), folders, web addresses and programs with arguments (`notepad file.txt`). Without the helper the old route through the Windows dialog stays.
