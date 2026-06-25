# KEG-OS – PROJECT STANDARDS

Version: 1.0

---

# Ziel

Alle Komponenten von KEG-OS folgen denselben Regeln.
Dadurch bleibt das gesamte System auch nach Jahren übersichtlich,
wartbar und für andere nachvollziehbar.

---

# 1. Sprache

Dokumentation:
→ Deutsch

Kommentare im Code:
→ Englisch

Variablen:
→ Englisch

Dateinamen:
→ ENGLISH_UPPERCASE oder snake_case

---

# 2. Markdown

Alle Dokumentationen werden als Markdown (*.md) gespeichert.

Jedes Dokument besitzt:

# Titel

## Zweck

## Inhalt

## Beispiele

## Änderungen

---

# 3. Ordnerstruktur

Neue Dateien werden niemals ungeordnet abgelegt.

Jede Datei besitzt einen festen Speicherort.

---

# 4. Versionssystem

Versionen:

0.x.x = Entwicklung

1.x.x = Erste stabile Version

2.x.x = Größere Erweiterungen

---

# 5. Dokumentation

Jede neue Funktion erhält:

- Beschreibung
- Zweck
- Beispiel
- Screenshots (falls sinnvoll)
- spätere Bedienungsanleitung

---

# 6. Änderungen

Jede Änderung wird zusätzlich im CHANGELOG.md dokumentiert.

---

# 7. Backups

Nach jeder größeren Arbeitssitzung:

✓ GitHub Push

✓ Lokales Backup

✓ Externe Sicherung

---

# 8. KI-Regel

Keine Komponente wird entwickelt,
ohne vorher dokumentiert zu werden.

---

# 9. Qualität

Lieber eine perfekte Lösung
als fünf halbfertige.
