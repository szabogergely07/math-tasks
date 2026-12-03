# Mathe-Abenteuer

Ein deutsches Mathe-Webspiel für Kinder mit:

- Addition und Subtraktion von 0 bis 100
- Multiplikation von 0 bis 10
- Extra-Option: nur Einmaleins mit 2, 3, 4, 5 und 10
- Schnellrechner - Malrechnen mit 20 Aufgaben in 45 Sekunden (Faktoren nur 2 bis 9)
- mehreren Fragetypen
- Punkten, Sternen und Abschlussnote wie in Österreich
- zentral gespeichertem Verlauf über Google Apps Script

## Aktuelle Speicherung

Die App verwendet dein Google Apps Script als zentrale Speicherung.

Verwendete URL:

`https://script.google.com/macros/s/AKfycbwe7EfDb5hjQDzgPmZ-Tj_lLHp2xBBv0y9UpfL5Cw-fRdrkmcJ2G66ynULFlyfnmmQGtw/exec`

## Wichtig für das Apps Script

Die App nutzt:

- `GET` zum Laden des Verlaufs
- `POST` zum Speichern eines Ergebnisses
- `POST` mit `{ "action": "clear", "password": "schule" }` zum Löschen

## Neuer Spielmodus

**Schnellrechner - Malrechnen**

- 20 Malaufgaben
- 45 Sekunden Zeit
- Note 1 im Schnellrechner gibt es nur bei höchstens 1 Fehler
- nach Ablauf der Zeit wird sofort ausgewertet
- im Schnellrechner werden Faktoren nur von `2` bis `9` verwendet (ohne `1` und `10`)

## Duplikate im Verlauf

Der Doppelspeicher-Bug wurde im Frontend abgesichert.

Zusätzlich kannst du einmalig im Apps Script diese Funktion ausführen, um bereits vorhandene Duplikate zu entfernen:

```javascript
function dedupeStoredResults() {
  const STORAGE_KEY = 'math_results_v1';
  const raw = PropertiesService.getScriptProperties().getProperty(STORAGE_KEY);
  const parsed = raw ? JSON.parse(raw) : [];
  const seen = new Set();
  const deduped = parsed.filter((entry) => {
    const key = entry.id || `${entry.name}|${entry.modeLabel}|${entry.score}|${entry.date}`;
    if (seen.has(key)) return false;
    seen.add(key);
    return true;
  });
  PropertiesService.getScriptProperties().setProperty(STORAGE_KEY, JSON.stringify(deduped));
}
```

## Dateien

- `index.html` – Struktur der App
- `styles.css` – Design und Layout
- `script.js` – Spiellogik und Google-Apps-Script-Anbindung

## OpenSpec für Änderungen

OpenSpec verwaltet Änderungsvorschläge unter `openspec/changes/` und
Spezifikationen unter `openspec/specs/`. Die OpenHands-Skills sind im Repository
enthalten. Mit `/openspec-propose` startest du dort einen Änderungsvorschlag.

Für die OpenSpec-CLI brauchst du Node.js ab 22.20.0 und npm. Die
OpenHands-Skills rufen `openspec` direkt auf. Deshalb reicht der einmalige
`npx`-Aufruf nicht: Er stellt die CLI nur für diesen einen Befehl bereit.

Installiere die festgelegte Version einmalig im Benutzerbereich (ohne
Administratorrechte) und ergänze den npm-Bin-Ordner in der `PATH` der
OpenHands-Agent-Umgebung:

```bash
npm install --global --prefix "$HOME/.local" @fission-ai/openspec@2.2.0
export PATH="$HOME/.local/bin:$PATH"
openspec --version
openspec list --json
```

Die Version muss `2.2.0` ausgeben. Der `export` gilt nur für die aktuelle
Shell. Damit OpenHands-Skills `openspec` in ihren Terminal-Aufrufen finden,
muss `~/.local/bin` in der `PATH` des Agenten enthalten sein. In einer
flüchtigen Agent-Umgebung installiere die CLI zu Beginn jeder Sitzung oder
führe alle OpenSpec-Befehle gemeinsam in derselben Shell mit
`npm exec --yes --package=@fission-ai/openspec@2.2.0 --call '…'` aus.

Danach im Projektverzeichnis vor dem ersten Änderungsvorschlag prüfen:

```bash
openspec context --json
openspec list --json
```

`context` und `list` müssen einen Projekt-Root unter `openspec/` anzeigen.
Starte anschließend `/openspec-propose` oder `/openspec-apply-change` in
OpenHands. Bei Rückfragen pausiert der Agent und fragt hier im Chat; er setzt
seine Arbeit nach deiner Antwort fort.

OpenSpec ist ein Entwicklungswerkzeug. Das Spiel braucht weiterhin keinen Build-Schritt.

## GitHub Pages

GitHub Pages kann weiter für das Frontend verwendet werden.
