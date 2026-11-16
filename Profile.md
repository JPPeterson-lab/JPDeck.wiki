# Profile und Aktionen / Profiles and actions

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Ein **Profil** gehört zu einem Programm und enthält **eigene Tasten** (frei im Raster angeordnet) und die Rastergröße. **Design (hell/dunkel) und Helligkeit** gelten für das ganze Gerät und stehen nicht im Profil. Jedes Profil ist eine Datei `/profiles/<id>.json` auf der Datenpartition. Die ID besteht nur aus `a-z 0-9 - _`.

### JSON-Format

```json
{
  "v": 1,
  "name": "Bambu Studio",
  "exe": "bambu-studio.exe",
  "cols": 5, "rows": 3,
  "tiles": [
    { "slot": 0, "label": "Speichern", "color": "#27ae60", "type": "keys", "spec": "ctrl+s" }
  ]
}
```

| Feld | Bedeutung |
|---|---|
| `name` | Anzeigename (Roller, Kopfzeile) |
| `exe` | Programmname für den späteren automatischen Wechsel; derzeit nur gespeichert |
| `cols`, `rows` | Raster, 1–6 Spalten, 1–4 Zeilen (Standard 5 × 3) |
| `tiles` | die Kacheln; jede hat einen `slot` (Platz im Raster, 0 = links oben, zeilenweise). Freie Plätze bleiben als dezente leere Fläche stehen; ohne `slot` (ältere Profile) gilt die Reihenfolge |
| `tiles[].label` | Text, `\n` für eine zweite Zeile (Umlaute und ß gehen) |
| `tiles[].color` | `#RRGGBB` |

### Aktionen

| `type` | `spec` | Wirkung |
|---|---|---|
| `none` | – | nur Farbwechsel |
| `media` | `vol_up` `vol_down` `mute` `play_pause` `next` `prev` `stop` `calculator` `browser` `mail` | Medien-/Consumer-Taste |
| `keys` | `ctrl+shift+m`, `alt+f4`, `win+d` … | Tastenkombination |
| `text` | beliebig (bis 95 Zeichen) | wird getippt, deutsches Layout |
| `run` | `notepad`, `C:\Pfad\x.exe`, `https://…` | startet Programm/Datei/Link (Win+R, Text, Enter) |
| `nav` | `fusion` `shapr3d` `bambu` `blender` | öffnet die [3D-Navigation](3D-Navigation) (Touch-Fläche wie eine Space Mouse) |
| `strip` | `scroll` `hscroll` `timeline` `zoom` | öffnet eine [Streifen-Seite](3D-Navigation#streifen-seiten) (Scrollrad, Zeitleiste) |
| `lever` | `derail` oder `Name=hoch/runter/stufen;…` | öffnet die [Hebel-Seite](Hebel-Zugsimulator) (Zugsimulator) |
| `host` | frei | geht als `ACTION <spec>` über die COM-Schnittstelle an ein PC-Programm |

**Tastennamen für `keys`:** Modifier `ctrl shift alt win altgr` (rechte Seite: `rctrl rshift rwin`); Buchstaben `a`–`z`, Ziffern `0`–`9`, `f1`–`f24`, `enter esc tab space backspace delete insert home end pageup pagedown up down left right printscreen scrolllock pause capslock`. Buchstaben und Ziffern folgen dem **Tastaturlayout des PCs** (`DECK_KEY_LAYOUT` in `app_config.h`, Standard Deutsch): `ctrl+z` ist die Taste mit dem Z. Sonderzeichen wie `!` oder `ß` werden nicht als Kürzel-Taste unterstützt; dafür gibt es `text`. Eine ungültige Aktion wird beim Laden zu `none`.

### Profile wechseln
**Roller** in den Einstellungen oder **Pfeil-Tasten** auf dem Deck. Beim Wechsel werden Tasten und Raster des Profils übernommen. Design und Helligkeit bleiben, wie sie sind (geräteweit).

**Schnelltasten** unter dem Raster (auf jeder Profilseite): **Standard** springt immer auf das Profil `standard`. **P1–P5** springen auf das Profil, das im Editor im Bereich **Schnellwahl am Gerät** zugewiesen wurde (gespeichert geräteweit in `config.json` als `quick`). Nicht belegte Tasten sind blass und tun nichts, das aktive Profil ist blau umrandet. Wird ein zugewiesenes Profil gelöscht, wird die Taste wieder frei.

### Profile erstellen
Beim ersten Start entstehen **Standard** und **Bambu Studio** als Beispiele. Neue Profile entstehen am PC im **JPDeck Editor** (`tools/editor/jpdeck-editor.html`, Chrome oder Edge unter Windows):

1. <https://jppeterson-lab.github.io/JPDeck/editor.html> in Chrome oder Edge öffnen (oder `tools/editor/jpdeck-editor.html` als Datei), **Mit JPDeck verbinden** (USB-Port des Boards, COM-Port darf nirgends sonst offen sein).
2. **Neu** oder **Kopie**, Name eintragen, Raster wählen.
3. Eine **Kachel anklicken**: Beschriftung, **Farbe** (Farbwähler oder Palette), **Aktion**. Die Schnellauswahl füllt gängige Tasten vor. Kacheln lassen sich **ziehen**: auf einen leeren Platz verschiebt, auf eine belegte Kachel tauscht beide.
4. **Auf JPDeck speichern**: das Gerät übernimmt das Profil sofort. **Auf dem Gerät aktivieren** schaltet es um.

Tastenkombination: Modifier ankreuzen, Taste per Tastendruck aufnehmen oder aus der Liste wählen. **Programm starten:** Typ „Programm, Datei oder Link starten“, z. B. `notepad`, `calc`, `C:\Pfad\programm.exe` oder `https://…`; das Gerät drückt Win+R, tippt den Text und bestätigt mit Enter.

Der Editor lässt sich ohne Gerät mit **Demo ohne Gerät** ausprobieren und sichert Profile auch als Datei.

---

## English

A **profile** belongs to a program and holds **its own keys** (arranged freely in the grid) and the grid size. **Theme (light/dark) and brightness** apply to the whole device and are not stored in the profile. Each profile is a file `/profiles/<id>.json` on the data partition. The id may only contain `a-z 0-9 - _`.

### JSON format
See the example above.

| Field | Meaning |
|---|---|
| `name` | display name (roller, header) |
| `exe` | program name for the later automatic switch; currently only stored |
| `cols`, `rows` | grid, 1–6 columns, 1–4 rows (default 5 × 3) |
| `tiles` | the tiles; each has a `slot` (position in the grid, 0 = top left, row by row). Free slots stay as a faint empty area; without `slot` (older profiles) the order applies |
| `tiles[].label` | text, `\n` for a second line (umlauts and ß work) |
| `tiles[].color` | `#RRGGBB` |

### Actions

| `type` | `spec` | Effect |
|---|---|---|
| `none` | – | colour change only |
| `media` | `vol_up` `vol_down` `mute` `play_pause` `next` `prev` `stop` `calculator` `browser` `mail` | media / consumer key |
| `keys` | `ctrl+shift+m`, `alt+f4`, `win+d` … | key combination |
| `text` | anything (up to 95 characters) | typed out, German layout |
| `run` | `notepad`, `C:\path\x.exe`, `https://…` | starts a program/file/link (Win+R, text, Enter) |
| `nav` | `fusion` `shapr3d` `bambu` `blender` | opens the [3D navigation](3D-Navigation) (touch surface like a Space Mouse) |
| `strip` | `scroll` `hscroll` `timeline` `zoom` | opens a [strip page](3D-Navigation#strip-pages) (scroll wheel, timeline) |
| `lever` | `derail` or `Name=up/down/notches;…` | opens the [lever page](Hebel-Zugsimulator) (train simulator) |
| `host` | free | sent as `ACTION <spec>` over the COM port to a PC program |

**Key names for `keys`:** modifiers `ctrl shift alt win altgr` (right side: `rctrl rshift rwin`); letters `a`–`z`, digits `0`–`9`, `f1`–`f24`, `enter esc tab space backspace delete insert home end pageup pagedown up down left right printscreen scrolllock pause capslock`. Letters and digits follow the **PC's keyboard layout** (`DECK_KEY_LAYOUT` in `app_config.h`, default German): `ctrl+z` is the key labelled Z. Special characters such as `!` or `ß` are not supported as shortcut keys; use `text` for them. An invalid action becomes `none` on load.

### Switching profiles
**Roller** in the settings or **arrow keys** on the deck. A switch applies the profile's tiles and grid. Theme and brightness stay as they are (device-wide).

**Quick keys** below the grid (on every profile page): **Standard** always jumps to the profile `standard`. **P1–P5** jump to the profile assigned in the editor under **Schnellwahl am Gerät** (stored device-wide in `config.json` as `quick`). Unassigned keys are dimmed and do nothing, the active profile has a blue outline. If an assigned profile is deleted, the key becomes free again.

### Creating profiles
On first start **Standard** and **Bambu Studio** are created as examples. New profiles are created on the PC in the **JPDeck Editor** (`tools/editor/jpdeck-editor.html`, Chrome or Edge on Windows):

1. Open <https://jppeterson-lab.github.io/JPDeck/editor.html> in Chrome or Edge (or `tools/editor/jpdeck-editor.html` as a file), **Mit JPDeck verbinden** (the board's USB port; the COM port must not be open elsewhere).
2. **Neu** (new) or **Kopie** (copy), enter a name, choose the grid.
3. **Click a tile**: label, **colour** (picker or palette), **action**. The quick-pick fills in common keys. Tiles can be **dragged**: dropping on an empty slot moves, dropping on an occupied tile swaps both.
4. **Auf JPDeck speichern** (save): the device applies the profile immediately. **Auf dem Gerät aktivieren** switches to it.

Key combination: tick the modifiers, capture the key by pressing it or pick it from the list. **Start a program:** type "Programm, Datei oder Link starten", e.g. `notepad`, `calc`, `C:\path\program.exe` or `https://…`; the device presses Win+R, types the text and confirms with Enter.

The editor can be tried without a device via **Demo ohne Gerät** and also backs up profiles as files.
