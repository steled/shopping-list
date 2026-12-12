# CLAUDE.md — Arbeitsregeln für dieses Repository

## Pflichtschritte bei jeder Feature-Implementierung

Nach **jeder** Änderung an Go-Code, Templates oder statischen Assets sind folgende Schritte **automatisch und ohne gesonderte Aufforderung** durchzuführen:

### 1. Tests ausführen

```bash
go test ./...
```

Alle Tests müssen grün sein, bevor die Arbeit als abgeschlossen gilt. Schlägt ein Test fehl, ist zuerst die Ursache zu beheben — kein Überspringen.

### 2. Security-Analyse

Nach jeder Änderung, die neue Endpunkte, Authentifizierung, Cookie-Handling, Template-Rendering, Datenbankzugriffe oder externe Abhängigkeiten berührt, ist eine Security-Review mit `/security-review` durchzuführen.

Konkrete Auslöser (nicht abschließend):
- Neue HTTP-Handler oder Middleware
- Änderungen an `internal/auth/`
- Neue oder geänderte SQL-Queries
- Neue JavaScript-Dateien oder Template-Änderungen
- Neue Umgebungsvariablen mit sicherheitsrelevantem Inhalt
- Neue externe Abhängigkeiten (Go-Module, JS-Bibliotheken)

### 3. Design-Review (bei Frontend-Änderungen)

Nach jeder Änderung an CSS, Templates oder JavaScript ist folgende Checkliste zu prüfen:

- [ ] **Touch-Targets**: Alle Buttons/Links ≥ 2.75rem (44px) Mindestgröße auf Mobile?
- [ ] **Focus-Styles**: `focus-visible`-Indikator auf allen interaktiven Elementen vorhanden?
- [ ] **Kontrast**: Text gegen Hintergrund mind. WCAG AA (4.5:1) — auch im Dark Mode?
- [ ] **Keine Inline-Styles**: Ausschließlich CSS-Klassen, kein `style="…"` in Templates?
- [ ] **Schriftgrößen**: Mindestens 0.875rem (14px) für UI-Text?
- [ ] **Icons**: SVG bevorzugen gegenüber Emojis für interaktive Elemente — außer bei bereits etablierten Emoji-Icons (z. B. Theme-Toggle 🌙/☀️, Cart-Icon 🛒), deren Fortführung Konsistenz mit dem Bestand schafft?
- [ ] **Dark Mode**: Neue Komponenten in beiden Themes geprüft?
- [ ] **Reduzierte Bewegung**: Animationen respektieren `prefers-reduced-motion`?
- [ ] **Neue CSS-Utilities**: Als Klassen in `style.css` angelegt, nicht als One-off-Inline-Styles?

Konkrete Auslöser (nicht abschließend):
- Neue oder geänderte CSS-Klassen/Variablen
- Neue interaktive Elemente (Buttons, Inputs, Links)
- Änderungen am Layout oder der Typografie
- Neue Template-Komponenten

### 4. Visuelle/interaktive Tests (bei Frontend-Änderungen)

Nach jeder Änderung an Templates, CSS oder JavaScript sind die neuen bzw. geänderten Interaktionen tatsächlich auszuführen — nicht nur Code zu lesen, `go test` laufen zu lassen oder API-Endpunkte per `curl` zu prüfen. Die Aufgabe gilt erst als abgeschlossen, wenn diese Szenarien tatsächlich durchlaufen wurden, nicht schon nach reiner Code-Fertigstellung.

- **Bevorzugt: automatisiert im Browser** mit Playwright (Python). In dieser Dev-Umgebung ist es installiert unter `~/.venvs/playwright` (Chromium headless, Systembibliotheken via `playwright install-deps`). Ablauf:
  1. Dev-Server mit **eigener Wegwerf-Datenbank** im Scratchpad starten, nie gegen echte Daten: `APP_PASSWORD=test APP_SESSION_SECRET=$(openssl rand -hex 32) DATABASE_PATH=<scratchpad>/test.db APP_ADDR=127.0.0.1:8099 go run .`
  2. Testdaten über die API anlegen, dann ein Skript mit `~/.venvs/playwright/bin/python` ausführen, das die aus dem Diff abgeleiteten Szenarien durchklickt und je Schritt das erwartete Ergebnis prüft.
  3. Immer mitprüfen: Browser-Konsole (`console`/`pageerror`) ohne Fehler, Screenshots in Hell **und** Dunkel sowie bei 375px Breite (selbst ansehen, Layoutfehler finden Asserts nicht), gerenderter Kontrast ≥ 4.5:1, Touch-Targets ≥ 44px, kein horizontales Scrollen, Tastatur-Fokus.
  4. Bei zufallsabhängigem Verhalten (z. B. Wochenend-Rotation) mehrere Läufe mit frischer Datenbank.
- **Steht keine Automatisierung zur Verfügung** (z. B. in einer anderen Umgebung ohne `~/.venvs/playwright`): Dev-Server starten (`APP_PASSWORD=... APP_SESSION_SECRET=$(openssl rand -hex 32) go run .`) und dem Nutzer eine **konkrete, auf die gerade hinzugefügte/geänderte Funktion zugeschnittene** Liste von Testszenarien vorgeben — Schritt für Schritt, mit erwartetem Ergebnis je Punkt. Keine generische/wiederverwendete Standard-Checkliste — die Szenarien müssen jedes Mal neu aus dem tatsächlichen Diff abgeleitet werden (z. B. bei einem Drag&Drop-Feature: konkret das Ziehen, Loslassen, den Randfall beschreiben, nicht nur "UI testen").
- Rückmeldungen aus diesen Tests (Bugs, unerwartetes Verhalten) sind vor Abschluss der Aufgabe zu beheben, nicht nur zu notieren.

Konkrete Auslöser: identisch zu Abschnitt 3 (neue/geänderte CSS-Klassen, neue interaktive Elemente, Layout-/Typografie-Änderungen, neue Template-Komponenten).

### 5. Dokumentation aktualisieren

`README.md` ist zu aktualisieren, wenn sich folgendes ändert:

| Änderung | README-Abschnitt |
|----------|-----------------|
| Neue/geänderte Umgebungsvariable | **Environment Variables** |
| Neuer/geänderter API-Endpunkt | **API Reference** |
| Neuer GitHub-Actions-Workflow | **CI/CD** |
| Neue Feature-Funktionalität | **Features** |
| Neue externe Abhängigkeit | **Tech Stack** |

---

## Projektkonventionen

### Commit-Format

Dieses Projekt verwendet [Conventional Commits](https://www.conventionalcommits.org/). Jeder Commit, der Code, Image oder Chart ändert (Pfade siehe `.github/workflows/auto-release.yaml`), erzeugt ein Release; der Prefix bestimmt die Stufe. Reine Doku-, Test- oder Workflow-Änderungen erzeugen keins.

| Prefix | Auswirkung |
|--------|-----------|
| `feat:` | Minor-Release |
| `feat!:` / `BREAKING CHANGE` in der ersten Zeile | Major-Release |
| alle anderen, auch `chore(deps):` | Patch-Release |

### Code-Stil

- **Go**: Kein unnötiger Kommentar-Overhead. Kommentare nur wenn das *Warum* nicht offensichtlich ist.
- **SQL**: Ausschließlich parametrisierte Queries (`?`-Platzhalter) — niemals String-Konkatenation.
- **JavaScript**: Kein `eval()`, kein `innerHTML` mit nicht-escapten Benutzerdaten. Für Benutzerdaten `textContent` oder die `esc()`-Hilfsfunktion verwenden.
- **Templates**: Go's `html/template`-Paket wird verwendet — kein `template.HTML`-Cast ohne explizite Begründung.

### Sicherheitsregeln (nicht verhandelbar)

- Session-Cookies: immer `HttpOnly: true`, `SameSite: Lax`, `Secure: a.secureCookies || r.TLS != nil`
- Passwörter: ausschließlich bcrypt (`bcrypt.DefaultCost` oder höher)
- Session-Signatur: HMAC-SHA256, konstanter Zeitvergleich (`hmac.Equal`)
- `APP_SESSION_SECRET` muss mindestens 32 Zeichen haben (wird beim Start geprüft)
- CSP ist `default-src 'self'` — keine CDN-Whitelist ohne Bundling + explizite Begründung
- Neue externe JS-Bibliotheken: lokal in `static/` bundeln, Version in `static/<lib>.version` tracken

### Abhängigkeiten (JS-Bibliotheken)

Neue JavaScript-Bibliotheken werden **nicht** per CDN eingebunden, sondern:
1. In `static/<lib>.min.js` abgelegt
2. Version in `static/<lib>.version` festgehalten (für Renovate-Tracking)
3. Renovate `customManagers`-Eintrag in `renovate.json` ergänzen
4. GitHub Action nach dem Muster `.github/workflows/update-sortable.yml` erstellen

### Datenbankmigrationen

Schemaänderungen ausschließlich über die `migrate()`-Funktion in `internal/database/database.go`. Keine destruktiven Migrationen ohne explizite Bestätigung durch den Nutzer.

---

## Projektstruktur (Übersicht)

```
.
├── main.go                        # Einstiegspunkt, HTTP-Routing, Middleware
├── internal/
│   ├── auth/auth.go               # Session-Cookie, HMAC-Signatur, bcrypt
│   ├── database/database.go       # SQLite-Zugriff, alle SQL-Queries
│   └── handlers/handlers.go       # HTTP-Handler (Login, API, Templates)
├── templates/
│   ├── base.html                  # Basis-Layout (Header, Footer, Theme-Script-Ref)
│   ├── index.html                 # Einkaufsliste (referenziert /static/app.js)
│   └── login.html                 # Login-Formular
├── static/
│   ├── style.css                  # Styling
│   ├── app.js                     # Einkaufslisten-Logik (ausgelagert aus index.html)
│   ├── theme.js                   # Dark-Mode-Toggle (ausgelagert aus base.html)
│   ├── sortable.min.js            # SortableJS (lokal gebundelt)
│   └── sortable.version           # SortableJS-Version (Renovate-Ziel)
├── helm/shopping-list/            # Helm-Chart für Kubernetes
├── docker/Dockerfile              # Multi-Stage-Build
└── .github/workflows/             # CI/CD-Workflows
```

---

## Sicherheits-Checkliste für neue HTTP-Endpunkte

Bei jedem neuen Endpunkt prüfen:

- [ ] Authentifizierung: `h.RequireAuth(...)` gewrappt?
- [ ] Input-Validierung: Alle Felder validiert, Strings getrimmt?
- [ ] SQL: Parametrisierte Query, kein String-Formatting?
- [ ] Response: Korrekte HTTP-Statuscodes (201, 204, 400, 401, 404, 500)?
- [ ] Error-Handling: Kein Stack-Trace oder interne Details in der Response?
- [ ] Methode korrekt: GET für lesend, POST/PUT/PATCH/DELETE für schreibend?
