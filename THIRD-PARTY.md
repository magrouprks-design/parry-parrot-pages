# Parry Parrot — Lizenz- und Herkunftsinventar

Stand: Version 3.6.0 (Build 1). Diese Liste erfasst jeden Bestandteil, der mit der
App ausgeliefert wird. Punkte, die sich aus dem Projekt selbst nicht zweifelsfrei
belegen lassen, sind ausdrücklich als **ungeklärt** markiert und müssen vor der
Veröffentlichung bestätigt werden.

---

## 1. Schriftart — Press Start 2P

| | |
|---|---|
| Herkunft | Drittanbieter |
| Autor | Cody Boisclair (The Press Start 2P Project Authors), cody@zone38.net |
| Lizenz | SIL Open Font License, Version 1.1 |
| Lizenzdatei | `legal/OFL-PressStart2P.txt` (Kopie auch unter `fonts/OFL.txt`) |
| Dateien | `fonts/press-start-2p.woff2`, `fonts/press-start-2p-ext.woff2` |
| Bezugsquelle | npm-Paket `@fontsource/press-start-2p` |
| Credit nötig? | Nein — die OFL verlangt keinen sichtbaren Credit, aber die Lizenzdatei muss mitgeliefert werden. Das ist erfüllt. |
| Reserved Font Name | „Press Start 2P" darf nicht als Name einer veränderten Fassung verwendet werden. Die Schrift wird unverändert ausgeliefert. |

## 2. Grafiken

| | |
|---|---|
| Herkunft | Im Rahmen dieses Projekts erzeugt und weiterverarbeitet |
| Umfang | 92 PNG-Dateien in `assets/` (Papageien-Skins, Säulen, Hintergrundebenen, Rahmen, Knöpfe, Icons, Logo, Coins, Partikel-Vorlagen) |
| Verarbeitung | Ausgeschnitten, freigestellt, retuschiert, umgefärbt und auf das 480×854-Raster gesetzt |
| App-Icons | `icons/*` aus `assets/parrot_classic.png` abgeleitet (Goldrahmen, Jade-Ecken, maskable-Variante mit 15,5 % Sicherheitsrand) |
| Lizenz | Eigenes Werk des Projekts |
| **Ungeklärt** | Die Grafiken sind aus generierten Bildvorlagen entstanden. Aus dem Projektstand allein lässt sich nicht belegen, unter welchen Bedingungen die ursprünglichen Vorlagen erzeugt wurden. **Vor der Veröffentlichung bestätigen**, dass für alle Bildquellen die kommerziellen Nutzungsrechte vorliegen. Solange das offen ist, kann hier keine belastbare Rechteaussage getroffen werden. |

## 3. Musik und Klangeffekte

| | |
|---|---|
| Herkunft | Vollständig im Code erzeugt (Web Audio API) |
| Technik | Oszillatoren und gefiltertes Rauschen, live geplant über einen Lookahead-Scheduler |
| Mitgelieferte Audiodateien | **keine** — es gibt keine `.mp3`, `.ogg` oder `.wav` im Release |
| Lizenz | Eigenes Werk des Projekts, keine Fremdsamples |
| Credit nötig? | Nein |

## 4. Programmcode

| | |
|---|---|
| Herkunft | Vollständig im Rahmen dieses Projekts geschrieben |
| Fremdbibliotheken zur Laufzeit | **keine** — kein Framework, keine Engine, kein CDN, kein Polyfill |
| Bausteine | Canvas 2D, Web Audio API, Service Worker, Web Share API, localStorage — alles Browser-Standards, keine Lizenzpflicht |
| Werkzeuge (nicht ausgeliefert) | Python + Pillow für den Build, Playwright für die Tests. Diese Werkzeuge sind nicht Teil des Releases und lösen keine Weitergabepflicht aus. |

## 5. Markenname „Parry Parrot"

| | |
|---|---|
| Verwendung | App-Name, Logo, Store-Eintrag |
| **Ungeklärt** | Es liegt keine Markenrecherche vor. **Vor der Veröffentlichung prüfen**, ob „Parry Parrot" in den Zielmärkten (mindestens EU/DE und US) als Wortmarke in der Klasse für Software/Spiele bereits eingetragen ist. Ohne diese Prüfung lässt sich keine Aussage zur Kollisionsfreiheit treffen. |
| Eigene Anmeldung | Optional und nicht Voraussetzung für eine Veröffentlichung. |

## 6. Was im Release mitgeliefert werden muss

- `legal/OFL-PressStart2P.txt` — Pflicht für die Schrift
- `legal/THIRD-PARTY.md` — diese Liste
- `privacy.html` — Pflicht für beide Stores
- `support.html` — Pflicht für beide Stores (Support-URL)

## 7. Offene Punkte vor der Veröffentlichung

1. **Bildrechte der Grafik-Vorlagen bestätigen** (Abschnitt 2).
2. **Markenrecherche „Parry Parrot"** durchführen (Abschnitt 5).
3. Anbieterangaben in `privacy.html` und `support.html` einsetzen.

Punkte 1 und 2 sind keine technischen Blocker, aber rechtliche Vorbedingungen
für einen Store-Eintrag.
