# mbox-decoder

**Deutsch** · [English](#english)

**Live ausprobieren / Try it live: https://rebuhnette.github.io/mbox-decoder/**

Ein kleines Browser-Tool, um mehrere `.mbox`-Exporte (z. B. aus Apple Mail) nach einem Schlagwort zu durchsuchen und die passenden E-Mails direkt in einer Vorschau zu lesen. Alles läuft lokal im Browser, es wird nichts hochgeladen.

![Startansicht](docs/screenshot-start.png)

![Trefferliste und Vorschau](docs/screenshot-results.png)

## Benutzung

1. Die Seite unter https://rebuhnette.github.io/mbox-decoder/ öffnen, oder `index.html` herunterladen und per Doppelklick im Browser öffnen (keine Installation, kein Server).
2. In Apple Mail die Postfächer markieren und über **Postfach → Postfach exportieren …** als `.mbox`-Ordner sichern.
3. Die `.mbox`-Ordner oder -Dateien (auch mehrere auf einmal oder einen ganzen Ordner mit Exporten) ins Fenster ziehen.
4. Schlagwort eingeben: links erscheinen die Treffer mit Fundstelle, rechts die vollständige Mail.

## Funktionen

- Mehrere Postfächer gleichzeitig, einzeln ein-/ausblendbar
- Suche über alles oder gezielt in Betreff, Absender/Empfänger oder Text; mehrere Wörter = alle müssen vorkommen, `"Anführungszeichen"` = Phrase
- Treffer farbig markiert, Vorschau springt zur ersten Fundstelle
- Textansicht und Original-HTML-Ansicht (externe Inhalte werden nicht geladen)
- Anhänge werden mit Name und Größe angezeigt
- Große Dateien werden in Stücken eingelesen (mit Fortschrittsanzeige)
- Unterstützt Umlaute und gängige Zeichensätze, Base64/Quoted-Printable und verschachtelte Multipart-Mails; auch `.eml`-Dateien
- Oberfläche auf Deutsch und Englisch (Umschalter oben rechts, folgt zunächst der Browsersprache)
- Tastatur: `↑`/`↓` blättert durch die Treffer, `/` springt ins Suchfeld

## Geschwindigkeit

Gemessen mit künstlich erzeugten Mailboxen (reiner Text, ca. 2 KB pro Mail) in Chromium (Headless, Cloud-Rechner). Auf einem aktuellen Mac sollte es ähnlich bis schneller sein.

| Mails | Dateigröße | Einlesen | Suche (1 Wort / Phrase) | Arbeitsspeicher |
|------:|-----------:|---------:|------------------------:|----------------:|
| 1.000 | 2 MB | 0,3 s | ca. 0,02 / 0,07 s | ca. 16 MB |
| 10.000 | 20 MB | 0,6 s | ca. 0,05 / 0,08 s | ca. 120 MB |
| 50.000 | 100 MB | 3 s | ca. 0,15 / 0,17 s | ca. 600 MB |

Faustregel: Einlesen etwa 30 MB pro Sekunde, Arbeitsspeicher etwa das Sechsfache der Dateigröße. Die Suche läuft über alles im Speicher und ist dadurch praktisch sofort da (unter 0,2 s). Reale Mails mit HTML und Anhängen sind größer, 1 GB Export dauert also eher eine halbe Minute und braucht mehrere GB Speicher. Bei sehr großen Archiven die Exporte besser nach Postfach oder Jahr aufteilen.

## Hinweise

- Anhänge können nicht heruntergeladen werden, nur angezeigt.
- Die Beispiel-Mails („Beispiel laden“) und die Screenshots sind frei erfunden; Personen, Organisationen und Ereignisse existieren nicht.
- Läuft in aktuellen Versionen von Chrome, Safari und Firefox. Ordner-Drag-and-drop funktioniert am besten in Chrome und Safari.

---

## English

A small browser tool to search several `.mbox` exports (e.g. from Apple Mail) for a keyword and read the matching emails in a preview pane. Everything runs locally in your browser; nothing is uploaded.

![Start screen](docs/screenshot-start.png)

![Results list and preview](docs/screenshot-results.png)

### Usage

1. Open https://rebuhnette.github.io/mbox-decoder/, or download `index.html` and double-click it to open it in your browser (no install, no server).
2. In Apple Mail, select the mailboxes and choose **Mailbox → Export Mailbox …** to save them as `.mbox` folders.
3. Drag the `.mbox` folders or files (several at once, or a whole folder of exports) into the window.
4. Type a keyword: matches with a snippet appear on the left, the full message on the right.

### Features

- Several mailboxes at once, each can be shown or hidden
- Search everywhere or only in subject, sender/recipient or text; several words = all must match, `"quotes"` = phrase
- Matches are highlighted, the preview scrolls to the first one
- Text view and original HTML view (external content is not loaded)
- Attachments are listed with name and size
- Large files are read in chunks (with a progress indicator)
- Handles umlauts and common charsets, Base64/Quoted-Printable and nested multipart messages; `.eml` files work too
- Interface in German and English (toggle at the top right, defaults to the browser language)
- Keyboard: `↑`/`↓` to move through matches, `/` to focus the search box

### Performance

Measured with synthetic mailboxes (plain text, about 2 KB per email) in headless Chromium on a cloud machine. A current Mac should be similar or faster.

| Emails | File size | Loading | Search (1 word / phrase) | Memory |
|-------:|----------:|--------:|-------------------------:|-------:|
| 1,000 | 2 MB | 0.3 s | about 0.02 / 0.07 s | about 16 MB |
| 10,000 | 20 MB | 0.6 s | about 0.05 / 0.08 s | about 120 MB |
| 50,000 | 100 MB | 3 s | about 0.15 / 0.17 s | about 600 MB |

Rule of thumb: loading runs at roughly 30 MB per second, memory use is about six times the file size. Search runs over everything in memory, so results appear almost instantly (under 0.2 s). Real emails with HTML and attachments are bigger: a 1 GB export takes about half a minute and needs several GB of memory. For very large archives, split the exports by mailbox or year.

### Notes

- Attachments can be listed but not downloaded.
- The example emails (“Load example”) and the screenshots are entirely fictional; the people, organisations and events do not exist.
- Works in current versions of Chrome, Safari and Firefox. Dropping folders works best in Chrome and Safari.

---

Lizenz / License: [MIT](LICENSE)
