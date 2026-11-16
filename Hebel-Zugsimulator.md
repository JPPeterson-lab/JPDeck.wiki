# Hebel für Zugsimulatoren / Levers for train simulators

*Seit v0.10.0. English below.*

Eine Kachel vom Typ **Hebel** (`lever`) öffnet bis zu vier große senkrechte Schieberegler, z. B. Fahrhebel, Zugbremse, Lokbremse und dynamische Bremse. Viele Spiele kennen diese Hebel nur als Tasten: jeder Druck rückt den Hebel eine Stufe weiter. Das JPDeck merkt sich, wo der Hebel im Spiel steht, und schickt beim Schieben so viele Tastendrücke, bis das Spiel zum Regler passt. Für Sie fühlt es sich an wie eine Achse.

## Bedienung
- **Ziehen** bewegt den Regler, Antippen nicht (kein Sprung beim Greifen). Mehrere Regler gehen gleichzeitig mit mehreren Fingern.
- Beim Loslassen rastet der Regler auf die nächste Stufe ein; die Rastmarken zeigen die Stufen (bis 20 Stufen).
- Die **gelbe Marke** zeigt, wo der Hebel im Spiel gerade steht, solange die Tastendrücke noch laufen. Oben rechts steht dann „Spiel folgt …“.
- **Abgleich:** Ganz auf 0 % oder 100 % geschoben, kommen drei Drücke mehr als nötig. Damit steht der Hebel im Spiel sicher am Anschlag, auch wenn vorher ein Druck verloren ging oder Sie im Spiel selbst eine Taste gedrückt haben.
- **„Alle auf 0“** (vor jeder Fahrt): Das JPDeck nimmt an, alle Hebel stehen oben, und fährt sie ganz nach unten.
- **Tempo:** schnell, normal oder langsam (Haltezeit und Pause je Druck). Verschluckt das Spiel Drücke, auf „langsam“ stellen.
- Das Spielfenster muss den Fokus haben, sonst kommen die Tasten woanders an.

## Vorlage Derail Valley
| Hebel | hoch | runter |
|---|---|---|
| Gas | T | G |
| Zugbremse | U | J |
| Lokbremse | I | K |
| Dyn. Bremse | O | L |

Jeder Hebel hat 10 Stufen. Braucht ein Hebel im Spiel mehr oder weniger Drücke von 0 auf 100 %, im Editor „Eigene Hebel“ wählen und die Stufen anpassen (am einfachsten im Spiel zählen, wie oft man die Taste drücken muss).

## Eigene Hebel
Im Editor: Aktion „Hebel“, Vorlage „Eigene Hebel“, bis zu vier Zeilen mit Name, Taste hoch, Taste runter, Stufen (1–50). Tasten wie bei Tastenkombinationen, z. B. `t`, `f5`, `pageup`, `shift+a`. Intern steht das als `Name=hoch/runter/stufen;…` in der Kachel, z. B. `Gas=t/g/10;Zugbremse=u/j/10`.

---

## English
A tile of type **lever** opens up to four large vertical sliders (throttle, brakes). Many games only know these levers as keys, one notch per press. The JPDeck remembers the in-game position and sends key presses until it matches the slider, so it feels like an axis.

- **Drag** to move a slider, tapping does nothing. Several sliders at once with several fingers. Sliders snap to the nearest notch on release.
- The **yellow mark** shows the in-game position while presses are still being sent.
- **Resync:** at 0 % or 100 % three extra presses are sent so the in-game lever surely reaches the end stop. **"Alle auf 0"** (before each run) assumes all levers are at the top and runs them fully down.
- **Tempo:** fast, normal or slow. Use slow if the game drops presses. The game window must have focus.
- **Derail Valley preset:** throttle T/G, train brake U/J, independent brake I/K, dynamic brake O/L, 10 notches each. Adjust notches with "Eigene Hebel" in the editor.
- **Custom levers:** name, key up, key down, notches (1–50); stored as `Name=up/down/notches;…`.
