# Projektplan: Project Crawler

Dieser Plan zerlegt den Aufbau des Crawlers in einzeln umsetzbare Issues.
Ein Issue = ein Branch = ein Pull Request.

## Ausgangslage

Das Repository enthält bisher nur ein `README.md` und einen CI-Workflow, dessen
Test-Schritt noch ein `echo` ist. Es gibt keinen Anwendungscode.

## Annahmen

Diese Annahmen liegen dem Plan zugrunde. Wenn eine davon nicht stimmt, bitte im
jeweiligen Issue korrigieren, bevor es umgesetzt wird.

- Node.js ≥ 20, ES Modules, kein TypeScript im ersten Schritt.
- Nur öffentliche HTTP(S)-Seiten, `robots.txt` wird respektiert.
- Ausgabe als JSONL (eine Zeile pro gecrawlter Seite), keine Datenbank.
- Dedupe im Speicher, mit steckbarer Schnittstelle für spätere Persistenz.
- Tests mit dem eingebauten `node:test`, keine zusätzlichen Test-Frameworks.
- Ein Prozess, keine verteilte Architektur, kein Browser-Rendering.

## Meilensteine

| Meilenstein | Inhalt | Issues |
| --- | --- | --- |
| M0 Fundament | Projektgerüst, CI, Konfiguration | CRAWL-01 – CRAWL-03 |
| M1 Netzwerk | Fetch-Client, robots.txt | CRAWL-04 – CRAWL-05 |
| M2 Frontier | URL-Normalisierung, Queue, Politesse | CRAWL-06 – CRAWL-08 |
| M3 Parsing | HTML-Parser, Seitenextraktion | CRAWL-09 – CRAWL-10 |
| M4 Engine | Zusammenspiel zum lauffähigen Crawl | CRAWL-11 |
| M5 Ausgabe | Ergebnis-Schema und JSONL-Senke | CRAWL-12 |
| M6 Betrieb | Logs/Statistik, CLI und Resume | CRAWL-13 – CRAWL-14 |
| M7 Abschluss | Testinfrastruktur, Dokumentation | CRAWL-15 – CRAWL-16 |

## Issue-Übersicht

| ID | Titel | MS | Abhängig von | Größe |
| --- | --- | --- | --- | --- |
| CRAWL-01 | Projektgerüst und Skripte | M0 | – | S |
| CRAWL-02 | CI auf echte Tests umstellen | M0 | 01 | S |
| CRAWL-03 | Konfiguration und Laufzeitoptionen | M0 | 01 | S |
| CRAWL-04 | HTTP-Fetch-Client mit Retries | M1 | 03 | M |
| CRAWL-05 | robots.txt respektieren | M1 | 04 | M |
| CRAWL-06 | URL-Normalisierung und Scope-Regeln | M2 | 03 | M |
| CRAWL-07 | Frontier mit Dedupe-Store | M2 | 06 | M |
| CRAWL-08 | Politesse: Rate-Limit und Parallelität | M2 | 04, 07 | S |
| CRAWL-09 | HTML-Parser und Link-Extraktion | M3 | 03 | M |
| CRAWL-10 | Seitenextraktion und Datenschema | M3 | 09 | S |
| CRAWL-11 | Crawl-Engine | M4 | 05, 07, 08, 09 | L |
| CRAWL-12 | JSONL-Ergebnis-Senke | M5 | 10 | S |
| CRAWL-13 | Logging und Laufzeit-Statistik | M6 | 11 | S |
| CRAWL-14 | CLI und Resume | M6 | 11, 12 | M |
| CRAWL-15 | Testinfrastruktur und Fixtures | M7 | 01 | M |
| CRAWL-16 | Dokumentation und Nutzungsbeispiele | M7 | 14 | S |

Abhängigkeitsgraph (Mermaid, wird auf GitHub gerendert):

```mermaid
graph LR
  01 --> 02
  01 --> 03
  03 --> 04
  04 --> 05
  03 --> 06
  06 --> 07
  04 --> 08
  07 --> 08
  03 --> 09
  09 --> 10
  05 --> 11
  07 --> 11
  08 --> 11
  09 --> 11
  10 --> 12
  11 --> 13
  11 --> 14
  12 --> 14
  01 --> 15
  14 --> 16
```

---

## CRAWL-01 — Projektgerüst und Skripte

**Ziel:** Ein installierbares Node-Projekt, in dem Code, Tests und Skripte einen
festen Platz haben.

**Aufgaben**

- `package.json` mit `"type": "module"`, `engines.node` und Skripten
  (`start`, `test`, `lint`).
- Verzeichnisse `src/`, `test/`, `test/fixtures/`.
- `.gitignore` (u. a. `node_modules/`, `out/`), `.editorconfig`.
- Ein Platzhalter-Einstiegspunkt, der sauber startet und beendet.

**Akzeptanzkriterien**

- `npm install` und `npm test` laufen ohne Fehler durch.
- `node src/index.js --help` endet mit Exit-Code 0.

**Abhängigkeiten:** keine · **Labels:** `area:setup`, `size:S`

---

## CRAWL-02 — CI auf echte Tests umstellen

**Ziel:** Der CI-Job prüft tatsächlich etwas, statt `echo` auszugeben.

**Aufgaben**

- `echo "Tests would run here"` im Workflow durch `npm ci` und `npm test` ersetzen.
- Node-Version über `actions/setup-node` festlegen (passend zu `engines.node`).
- Cache für den npm-Cache aktivieren.

**Akzeptanzkriterien**

- Ein absichtlich fehlschlagender Test lässt den Workflow rot werden.
- Der Runner `instabox-medium` bleibt erhalten.

**Abhängigkeiten:** CRAWL-01 · **Labels:** `area:ci`, `size:S`

---

## CRAWL-03 — Konfiguration und Laufzeitoptionen

**Ziel:** Eine zentrale, validierte Konfiguration statt verstreuter Konstanten.

**Aufgaben**

- `src/config.js` mit Defaults (User-Agent, Timeout, Parallelität, Tiefe,
  maximale Seitenzahl, Ausgabepfad).
- Validierung mit klaren Fehlermeldungen bei ungültigen Werten.
- Überschreibbarkeit per Optionsobjekt (für die CLI in CRAWL-14).

**Akzeptanzkriterien**

- Ungültige Werte (z. B. Timeout ≤ 0) führen zu einer verständlichen Fehlermeldung.
- Defaults sind an einer Stelle dokumentiert und getestet.

**Abhängigkeiten:** CRAWL-01 · **Labels:** `area:setup`, `size:S`

---

## CRAWL-04 — HTTP-Fetch-Client mit Retries

**Ziel:** Zuverlässige HTTP-Abrufe mit klaren Fehlerfällen.

**Aufgaben**

- Fetch mit Timeout, maximaler Body-Größe und konfigurierbarem User-Agent.
- Retry mit exponentiellem Backoff nur bei temporären Fehlern (5xx, 429,
  Netzwerkfehler), nicht bei 4xx.
- Ergebnisobjekt mit Status, Headern, Body und Dauer.
- Fehlerklassifizierung: `timeout`, `network`, `http`, `too-large`.

**Akzeptanzkriterien**

- Tests decken Erfolg, Timeout, 404 und wiederholbaren 503 ab.
- Ein Retry-Sturm wird durch eine Obergrenze verhindert.

**Abhängigkeiten:** CRAWL-03 · **Labels:** `area:network`, `size:M`

---

## CRAWL-05 — robots.txt respektieren

**Ziel:** Der Crawler hält sich an die Regeln der Zielseiten.

**Aufgaben**

- `robots.txt` pro Host laden und auswerten (`Disallow`, `Allow`, `Crawl-delay`).
- Pro Host cachen, Fehlerfälle (404, 5xx, Timeout) definiert behandeln.
- Prüfung zentral vor jedem Abruf, nicht im Parser.

**Akzeptanzkriterien**

- Gesperrte Pfade werden nicht abgerufen, erlaubte Ausnahmen funktionieren.
- Ein Host ohne `robots.txt` wird gecrawlt; bei 5xx gilt die dokumentierte Regel.

**Abhängigkeiten:** CRAWL-04 · **Labels:** `area:network`, `area:compliance`, `size:M`

---

## CRAWL-06 — URL-Normalisierung und Scope-Regeln

**Ziel:** Jede Seite hat genau eine Identität, und der Crawl bleibt im erlaubten
Bereich.

**Aufgaben**

- Normalisierung: Host kleinschreiben, Standardports entfernen, Fragmente
  verwerfen, Trailing Slash vereinheitlichen, relative URLs auflösen.
- Scope-Regeln: gleicher Host, optional Pfad-Präfix, `http`/`https`-Handling.
- Ausschluss von `mailto:`, `javascript:`, Datei-Endungen (konfigurierbar).

**Akzeptanzkriterien**

- Eine Tabelle von Eingabe-/Erwartungspaaren ist getestet.
- Zwei Schreibweisen derselben URL ergeben denselben Schlüssel.

**Abhängigkeiten:** CRAWL-03 · **Labels:** `area:frontier`, `size:M`

---

## CRAWL-07 — Frontier mit Dedupe-Store

**Ziel:** Eine Warteschlange, die jede URL genau einmal ausliefert.

**Aufgaben**

- `Frontier`-Klasse mit `add(url, depth)`, `take()`, `size()`.
- Dedupe-Store als kleine Schnittstelle (`has`, `add`, `export`, `import`) mit
  In-Memory-Implementierung.
- Tiefe pro Eintrag mitführen, damit CRAWL-11 Limits ziehen kann.

**Akzeptanzkriterien**

- Doppelte `add`-Aufrufe erzeugen keinen zweiten Eintrag.
- Reihenfolge und Tiefe sind per Test abgesichert.

**Abhängigkeiten:** CRAWL-06 · **Labels:** `area:frontier`, `size:M`

---

## CRAWL-08 — Politesse: Rate-Limit und Parallelität

**Ziel:** Der Crawler belastet Zielserver nicht übermäßig.

**Aufgaben**

- Maximale Parallelität (global) über eine einfache Semaphore begrenzen.
- Mindestabstand pro Host, `Crawl-delay` aus `robots.txt` berücksichtigen.
- `Retry-After` bei 429/503 respektieren.

**Akzeptanzkriterien**

- Zwei gleichzeitige Anfragen an denselben Host halten den Mindestabstand ein.
- Die globale Parallelität wird nie überschritten.

**Abhängigkeiten:** CRAWL-04, CRAWL-07 · **Labels:** `area:frontier`, `size:S`

---

## CRAWL-09 — HTML-Parser und Link-Extraktion

**Ziel:** Aus einer HTML-Seite die relevanten Links und Metadaten gewinnen.

**Aufgaben**

- Parser-Abhängigkeit festlegen (Vorschlag: `cheerio`) und nur HTML verarbeiten.
- Links unter Beachtung von `<base href>`, `rel="nofollow"` und
  `<meta name="robots" content="noindex, nofollow">` extrahieren.
- `<link rel="canonical">` auslesen.

**Akzeptanzkriterien**

- Fixtures decken relative Links, `<base>`, `nofollow` und fehlerhaftes HTML ab.
- Nicht-HTML-Antworten werden ohne Absturz übersprungen.

**Abhängigkeiten:** CRAWL-03 · **Labels:** `area:parse`, `size:M`

---

## CRAWL-10 — Seitenextraktion und Datenschema

**Ziel:** Ein stabiles, dokumentiertes Ergebnisobjekt pro Seite.

**Aufgaben**

- Felder: `url`, `finalUrl`, `status`, `contentType`, `title`,
  `metaDescription`, `lang`, `textLength`, `linksFound`, `depth`, `fetchedAt`.
- Normalisierung von Leerraum und Zeichensatz.
- Schema im Code zentral definieren, damit CRAWL-12 es nur noch schreibt.

**Akzeptanzkriterien**

- Jedes Feld hat einen Test mit einer Fixture-Seite.
- Fehlende Felder sind `null`, nicht `undefined`.

**Abhängigkeiten:** CRAWL-09 · **Labels:** `area:parse`, `size:S`

---

## CRAWL-11 — Crawl-Engine

**Ziel:** Der erste durchgängig lauffähige Crawl.

**Aufgaben**

- Schleife: `take()` → robots-Prüfung → Fetch → Parse → Links normalisieren →
  `add()`.
- Abbruchbedingungen: maximale Seiten, maximale Tiefe, leere Frontier,
  Laufzeitlimit.
- Sauberes Beenden bei `SIGINT` (laufende Anfragen abschließen oder abbrechen).

**Akzeptanzkriterien**

- Ein Crawl gegen den Fixture-Server (CRAWL-15) besucht jede Seite genau einmal.
- Limits werden exakt eingehalten, auch bei zyklisch verlinkten Seiten.

**Abhängigkeiten:** CRAWL-05, CRAWL-07, CRAWL-08, CRAWL-09 ·
**Labels:** `area:engine`, `size:L`

---

## CRAWL-12 — JSONL-Ergebnis-Senke

**Ziel:** Ergebnisse streamen statt im Speicher sammeln.

**Aufgaben**

- `JsonlSink`, der pro Seite eine Zeile schreibt, inklusive Fehlerzeilen.
- Zieldatei anlegen, Verzeichnisse erstellen, Datei sauber schließen.
- Defekte Einträge dürfen den Lauf nicht abbrechen.

**Akzeptanzkriterien**

- Ausgabe lässt sich zeilenweise mit `JSON.parse` einlesen.
- Ein Lauf mit 3 Seiten erzeugt 3 Zeilen.

**Abhängigkeiten:** CRAWL-10 · **Labels:** `area:output`, `size:S`

---

## CRAWL-13 — Logging und Laufzeit-Statistik

**Ziel:** Ein Lauf ist nachvollziehbar und auswertbar.

**Aufgaben**

- Strukturierte Logzeilen (Level, Ereignis, URL, Dauer) auf stderr.
- Zähler: gefetcht, übersprungen, Fehler, Bytes, Dauer.
- Abschlussbericht und Exit-Codes (`0` ok, `1` Fehler, `2` Konfigurationsfehler).

**Akzeptanzkriterien**

- Ein Lauf mit einem Fehler endet mit Exit-Code `1` und nennt die URL.
- Der Abschlussbericht enthält alle Zähler.

**Abhängigkeiten:** CRAWL-11 · **Labels:** `area:observability`, `size:S`

---

## CRAWL-14 — CLI und Resume

**Ziel:** Der Crawler ist ohne Codeänderung bedienbar.

**Aufgaben**

- Argumente: `--url`, `--out`, `--depth`, `--max-pages`, `--concurrency`,
  `--delay`, `--user-agent`, `--config <datei>`, `--help`.
- Parameter mit CRAWL-03 verbinden, `--help` aus den Optionen generieren.
- Optionaler State-Dump (Frontier + Dedupe) und `--resume` zum Fortsetzen.

**Akzeptanzkriterien**

- `--help` listet alle Optionen mit Defaults.
- Ein unterbrochener Lauf lässt sich mit `--resume` ohne Doppelabrufe fortsetzen.

**Abhängigkeiten:** CRAWL-11, CRAWL-12 · **Labels:** `area:cli`, `size:M`

---

## CRAWL-15 — Testinfrastruktur und Fixtures

**Ziel:** Tests laufen offline und deterministisch.

**Aufgaben**

- Lokaler HTTP-Fixture-Server (Port 0, echtes HTTP) mit Seiten für Erfolg,
  Redirect, 404, 500, robots.txt und Zyklus.
- Hilfsfunktionen zum Starten/Stoppen im Test.
- Ein E2E-Smoke-Test über die CLI gegen diesen Server.

**Akzeptanzkriterien**

- `npm test` benötigt kein Netzwerk.
- Der E2E-Test prüft Ausgabedatei und Exit-Code.

**Abhängigkeiten:** CRAWL-01 · **Labels:** `area:testing`, `size:M`

---

## CRAWL-16 — Dokumentation und Nutzungsbeispiele

**Ziel:** Neue Nutzer kommen ohne Rückfragen zum ersten Crawl.

**Aufgaben**

- README: Installation, Schnellstart, Optionsreferenz, Beispielausgabe.
- Hinweis auf `docs/PLAN.md` und die Issue-Struktur.
- Kurzer Abschnitt zu Grenzen (kein JS-Rendering, keine Verteilung).

**Akzeptanzkriterien**

- Ein Beispielbefehl aus dem README läuft nach `npm install` durch.
- Alle Optionen aus CRAWL-14 sind dokumentiert.

**Abhängigkeiten:** CRAWL-14 · **Labels:** `area:docs`, `size:S`

---

## Arbeitsweise

- **Labels:** `area:*` (setup, ci, network, frontier, parse, engine, output,
  observability, cli, testing, docs), `size:S|M|L`, `type:feature|chore`.
- **Branches:** `feat/CRAWL-xx-kurzbeschreibung`, Basis ist `master`.
- **Definition of Done:** Code + Tests grün in der CI, Akzeptanzkriterien des
  Issues erfüllt, Dokumentation angepasst, falls sich Verhalten ändert.
- **Reihenfolge:** Issues eines Meilensteins können parallel laufen, sobald ihre
  Abhängigkeiten gemerged sind. Kritischer Pfad ist
  CRAWL-01 → 03 → 04/06/09 → 07/08 → 11 → 12 → 14 → 16.

## Offene Fragen

1. Soll der Crawler zusätzlich Volltext speichern oder nur Metadaten?
2. Wird eine persistente Frontier (Datei/DB) für große Läufe gebraucht?
3. Gibt es Zielseiten oder Domains, die als Test- und Demo-Ziel dienen sollen?
