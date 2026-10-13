# Profile und Aktionen / Profiles and actions

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Ein **Profil** gehört zu einem Programm und enthält **eigene Tasten** und **eigene Einstellungen** (Theme hell/dunkel, Helligkeit, Rastergröße). Jedes Profil ist eine Datei `/profiles/<id>.json` auf der Datenpartition. Die ID besteht nur aus `a-z 0-9 - _`.

### JSON-Format

```json
{
  "v": 1,
  "name": "Bambu Studio",
  "exe": "bambu-studio.exe",
  "cols": 5, "rows": 3,
  "settings": { "theme": "dark", "brightness": 70 },
  "tiles": [
    { "label": "Speichern", "color": "#27ae60", "type": "keys", "spec": "ctrl+s" }
  ]
}
```

| Feld | Bedeutung |
|---|---|
| `name` | Anzeigename (Roller, Kopfzeile) |
| `exe` | Programmname für den späteren automatischen Wechsel; derzeit nur gespeichert |
| `cols`, `rows` | Raster, 1–6 Spalten, 1–4 Zeilen (Standard 5 × 3) |
| `settings.theme` | `light` oder `dark` |
| `settings.brightness` | 3–100 |
| `tiles` | zeilenweise von links oben; fehlende Plätze bleiben als dezente leere Fläche stehen |
| `tiles[].label` | Text, `\n` für eine zweite Zeile (Umlaute und ß gehen) |
| `tiles[].color` | `#RRGGBB` |

### Aktionen

| `type` | `spec` | Wirkung |
|---|---|---|
| `none` | – | nur Farbwechsel |
| `media` | `vol_up` `vol_down` `mute` `play_pause` `next` `prev` `stop` `calculator` `browser` `mail` | Medien-/Consumer-Taste |
| `keys` | `ctrl+shift+m`, `alt+f4`, `win+d` … | Tastenkombination |
| `text` | beliebig (bis 95 Zeichen) | wird getippt, deutsches Layout |
| `host` | frei | geht als `ACTION <spec>` über die COM-Schnittstelle an ein PC-Programm |

**Tastennamen für `keys`:** Modifier `ctrl shift alt win altgr` (rechte Seite: `rctrl rshift rwin`); Buchstaben `a`–`z`, Ziffern `0`–`9`, `f1`–`f24`, `enter esc tab space backspace delete insert home end pageup pagedown up down left right printscreen scrolllock pause capslock`. Die Codes sind **physische Tasten** der US-Belegung: `ctrl+shift+m` ist unabhängig vom Windows-Layout dieselbe Taste. Eine ungültige Aktion wird beim Laden zu `none`.

### Profile wechseln
**Roller** in den Einstellungen oder **Pfeil-Tasten** auf dem Deck. Beim Wechsel werden Theme, Helligkeit und Raster des Profils übernommen. Verstellte Helligkeit oder ein gewechseltes Theme speichert das Gerät im aktiven Profil.

### Profile erstellen
Beim ersten Start entstehen **Standard** und **Bambu Studio** als Beispiele. Das Bearbeiten und Übertragen vom PC über die COM-Schnittstelle ist der nächste Entwicklungsschritt.

---

## English

A **profile** belongs to a program and holds **its own keys** and **its own settings** (theme light/dark, brightness, grid size). Each profile is a file `/profiles/<id>.json` on the data partition. The id may only contain `a-z 0-9 - _`.

### JSON format
See the example above.

| Field | Meaning |
|---|---|
| `name` | display name (roller, header) |
| `exe` | program name for the later automatic switch; currently only stored |
| `cols`, `rows` | grid, 1–6 columns, 1–4 rows (default 5 × 3) |
| `settings.theme` | `light` or `dark` |
| `settings.brightness` | 3–100 |
| `tiles` | row by row from the top left; missing slots stay as a faint empty area |
| `tiles[].label` | text, `\n` for a second line (umlauts and ß work) |
| `tiles[].color` | `#RRGGBB` |

### Actions

| `type` | `spec` | Effect |
|---|---|---|
| `none` | – | colour change only |
| `media` | `vol_up` `vol_down` `mute` `play_pause` `next` `prev` `stop` `calculator` `browser` `mail` | media / consumer key |
| `keys` | `ctrl+shift+m`, `alt+f4`, `win+d` … | key combination |
| `text` | anything (up to 95 characters) | typed out, German layout |
| `host` | free | sent as `ACTION <spec>` over the COM port to a PC program |

**Key names for `keys`:** modifiers `ctrl shift alt win altgr` (right side: `rctrl rshift rwin`); letters `a`–`z`, digits `0`–`9`, `f1`–`f24`, `enter esc tab space backspace delete insert home end pageup pagedown up down left right printscreen scrolllock pause capslock`. The codes are **physical keys** of the US layout: `ctrl+shift+m` is the same key regardless of the Windows layout. An invalid action becomes `none` on load.

### Switching profiles
**Roller** in the settings or **arrow keys** on the deck. A switch applies the profile's theme, brightness and grid. Changed brightness or theme is saved to the active profile.

### Creating profiles
On first start **Standard** and **Bambu Studio** are created as examples. Editing and transferring from the PC over the COM port is the next development step.
