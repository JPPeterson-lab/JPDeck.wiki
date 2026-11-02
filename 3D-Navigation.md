# 3D-Navigation / 3D navigation

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Die 3D-Navigation macht aus dem Display eine **leere Touch-Fläche** für CAD-Programme (Fusion 360, Shapr3D, Bambu Studio, Blender). Sie ersetzt keine echte Space Mouse, ergänzt aber die Maus: Die linke Hand dreht und verschiebt die Ansicht auf dem JPDeck, die rechte Hand arbeitet mit der Maus.

### Einrichten
1. Im Editor eine Kachel anlegen, Aktion **3D-Navigation (Touch-Fläche wie eine Space Mouse)**, das Programm wählen (oder die Vorlage „3D-Navigation“ nehmen), speichern.
2. Die Kachel antippen: die Seite öffnet sich. **Zurück** führt zum Deck.
3. Mauszeiger im CAD-Fenster lassen. Das JPDeck sendet Mausbewegungen an die Stelle, an der der Zeiger steht.

### Bedienung
| Geste | Wirkung |
|---|---|
| 1 Finger ziehen | Ansicht **drehen** (Orbit) |
| 2 Finger ziehen | Ansicht **schwenken** (Pan) |
| 2 Finger auseinander/zusammen | **Zoom** (Mausrad-Rasten) |
| 3 Finger kurz **antippen** | **Alles einpassen** (Ansicht auf das ganze Modell) |
| 3 Finger drehen | nur Blender: Ansicht **rollen** (um die Blickachse) |

Der **erste Kontakt** legt den Nullpunkt fest, egal wo auf der Fläche. Ein einfaches Tippen löst nichts aus (erst nach ca. 8 Pixeln Bewegung wird die Maustaste gedrückt). Die Kreise auf der Fläche zeigen, welche Finger erkannt werden.

**Modus Touchpad:** Die Bewegung des Fingers wird übertragen, wie bei einem Touchpad.
**Modus Joystick:** Die Auslenkung vom Nullpunkt bestimmt die **Geschwindigkeit**, Loslassen stoppt. Das ist dem Verhalten einer Space Mouse am ähnlichsten, man muss nicht absetzen und neu ansetzen.
**Empfindlichkeit** 0,5x bis 4,0x, **Zoom** normal oder umgekehrt. Die Einstellungen gelten für das ganze Gerät.

### Voreinstellungen (Windows)
| Programm | Drehen | Schwenken | Zoom | Feste Ansichten (Tasten auf der Seite) |
|---|---|---|---|---|
| Fusion 360 | Shift + Mitteltaste | Mitteltaste | Mausrad | Einpassen (F6), Home (Pos1) |
| Shapr3D | rechte Taste | Mitteltaste | Mausrad | – |
| Bambu Studio | linke Taste | rechte Taste | Mausrad | Alles (Z), Iso (0), Oben (1), Vorne (3) |
| Blender | Mitteltaste | Shift + Mitteltaste | Mausrad | Alles (Pos1) |

Bitte prüfen: Die Belegungen stammen aus der Dokumentation und aus Nutzerberichten der Hersteller-Foren. Sie lassen sich in diesen Programmen teilweise ändern und können sich je nach Version unterscheiden.
**3 Finger antippen = Alles einpassen:** kurz mit drei Fingern auf die Fläche tippen, ohne sie zu bewegen. Gesendet wird die Taste des Programms: Fusion 360 `F6`, Bambu Studio `Z`, Blender `Pos1`. Für Shapr3D ist noch keine Taste hinterlegt (die Fläche meldet das).
**Rollen (3 Finger drehen):** nur in Blender (Strg+Shift+Ziffernblock 4/6, alle ca. 12 Grad ein Druck). Fusion 360, Shapr3D und Bambu Studio kennen **kein Rollen per Maus**, dort bewirkt Bewegen mit drei Fingern nichts.

**Bambu Studio:** Dort dreht die linke Maustaste die Ansicht, **verschiebt aber ein Objekt, wenn der Zeiger darauf steht**. Den Zeiger vorher auf eine freie Stelle legen.

### Streifen-Seiten
Eine Kachel vom Typ **Streifen** öffnet eine Fläche, auf der **nur eine Richtung zählt**, wie ein großes Scrollrad. Der erste Kontakt ist der Nullpunkt, die Fläche geht also blind. Mit den Tasten **−/+** stellen Sie die Empfindlichkeit ein, **Richtung** kehrt sie um.

| Streifen | Geste | Wirkung am PC |
|---|---|---|
| `scroll` | senkrecht ziehen | Mausrad (Finger nach unten = Inhalt nach unten) |
| `hscroll` | waagerecht ziehen | waagerechtes Mausrad |
| `timeline` | waagerecht ziehen | Pfeil links/rechts, ein Druck je ca. 20 Pixel; mit **2 Fingern** Shift dazu (große Schritte) |
| `zoom` | senkrecht ziehen | Strg + Mausrad (Finger nach oben = hineinzoomen) |

Beispiele: `timeline` für Einzelbilder in Videoschnitt und Playern, `zoom` für Zeitleisten und Bilder.

### Grenzen
- Eine flache Fläche gibt keine Rückmeldung zu Kraft oder Zug; Zoomen läuft über den Fingerabstand und kommt in Rasten des Mausrads an.
- Der Mauszeiger wandert beim Ziehen mit (wie bei jeder Maus-Navigation). Eine echte 6-Achsen-Navigation ohne Zeiger bräuchte das Protokoll des 3Dconnexion-Treibers; sie ist für später geplant und wird, wegen der fremden USB-Kennung, nur als Option für Selbstbauer in Frage kommen.
- Erste Version: Die Gesten sind noch nicht am echten CAD abgestimmt. Empfindlichkeit und Modus helfen beim Anpassen; Rückmeldungen willkommen.

### Technik
Das USB-Gerät bekam einen dritten HID-Bericht (Report-ID 3, Standard-Maus mit fünf Tasten, X, Y, Wheel, AC Pan). Der LVGL-Task wertet alle bis zu fünf Finger des GT911 aus (Abfrage alle 10 ms) und legt Berichte in eine Warteschlange; ein eigener Task sendet sie, ohne LVGL zu blockieren. Modifier (Shift) und Maustaste werden beim Start der Geste gesetzt und beim Absetzen oder Verlassen der Seite sicher freigegeben.

---

## English

The 3D navigation turns the display into an **empty touch surface** for CAD programs (Fusion 360, Shapr3D, Bambu Studio, Blender). It does not replace a real Space Mouse, but complements the mouse: your left hand orbits and pans on the JPDeck, your right hand works with the mouse.

### Setup
1. In the editor create a tile with the action **3D-Navigation (Touch-Fläche wie eine Space Mouse)**, pick the program (or use the template "3D-Navigation"), save.
2. Tap the tile: the page opens. **Zurück** returns to the deck.
3. Keep the mouse pointer inside the CAD window. The JPDeck sends mouse movement to wherever the pointer is.

### Operation
| Gesture | Effect |
|---|---|
| drag 1 finger | **orbit** the view |
| drag 2 fingers | **pan** the view |
| 2 fingers apart/together | **zoom** (mouse wheel notches) |
| **tap** 3 fingers briefly | **fit all** (view the whole model) |
| rotate 3 fingers | Blender only: **roll** the view (around the viewing axis) |

The **first contact** sets the zero point, wherever it lands on the surface. A simple tap does nothing (the mouse button is only pressed after about 8 pixels of movement). The circles on the surface show which fingers are detected.

**Touchpad mode:** the finger movement is transferred as on a touchpad.
**Joystick mode:** the deflection from the zero point sets the **speed**, lifting stops. This is closest to a Space Mouse, no lifting and re-placing needed.
**Sensitivity** 0.5x to 4.0x, **zoom** normal or reversed. The settings apply to the whole device.

### Presets (Windows)
| Program | Orbit | Pan | Zoom | Fixed views (buttons on the page) |
|---|---|---|---|---|
| Fusion 360 | Shift + middle button | middle button | wheel | Fit (F6), Home |
| Shapr3D | right button | middle button | wheel | – |
| Bambu Studio | left button | right button | wheel | All (Z), Iso (0), Top (1), Front (3) |
| Blender | middle button | Shift + middle button | wheel | All (Home) |

Please verify: the mappings come from documentation and vendor forum reports. In some programs they can be changed and may differ between versions.
**Tap 3 fingers = fit all:** tap the surface briefly with three fingers without moving them. The program's key is sent: Fusion 360 `F6`, Bambu Studio `Z`, Blender `Home`. No key is stored for Shapr3D yet (the surface says so).
**Roll (rotate 3 fingers):** Blender only (Ctrl+Shift+numpad 4/6, one press about every 12 degrees). Fusion 360, Shapr3D and Bambu Studio have **no mouse roll**, moving three fingers does nothing there.

**Bambu Studio:** there the left mouse button orbits the view, **but moves an object if the pointer is on it**. Place the pointer on an empty spot first.

### Strip pages
A tile of type **Streifen** (strip) opens a surface where **only one direction counts**, like a big scroll wheel. The first contact is the zero point, so it works blind. The **−/+** buttons set the sensitivity, **Richtung** reverses it.

| Strip | Gesture | Effect on the PC |
|---|---|---|
| `scroll` | drag vertically | mouse wheel (finger down = content down) |
| `hscroll` | drag horizontally | horizontal mouse wheel |
| `timeline` | drag horizontally | arrow left/right, one press per about 20 pixels; **2 fingers** add Shift (big steps) |
| `zoom` | drag vertically | Ctrl + mouse wheel (finger up = zoom in) |

Examples: `timeline` for single frames in video editors and players, `zoom` for timelines and images.

### Limits
- A flat surface gives no force or pull feedback; zoom runs over finger distance and arrives as mouse wheel notches.
- The mouse pointer moves along while dragging (as with any mouse navigation). True 6-axis navigation without a pointer would need the 3Dconnexion driver protocol; it is planned for later and, because of the foreign USB id, will only come as an option for self-builders.
- First version: the gestures are not yet tuned in real CAD. Mode and sensitivity help with adjusting; feedback welcome.

### Technical notes
The USB device gained a third HID report (report id 3, standard mouse with five buttons, X, Y, wheel, AC pan). The LVGL task evaluates all up to five fingers of the GT911 (polled every 10 ms) and puts reports in a queue; a separate task sends them without blocking LVGL. Modifier (Shift) and mouse button are set when a gesture starts and released safely when the fingers lift or the page is left.
