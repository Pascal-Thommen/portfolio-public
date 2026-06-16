# AI-Powered Dokumentation: Dokumentation als Code mit Hermes Agent

## Zusammenfassung

Die gesamte Infrastruktur- und Projektdokumentation wurde auf ein **Dokumentation-as-Code**-Modell umgestellt: Markdown-Quelldateien in einem Git-Repository, automatisch gebaut und deployed via MkDocs Material. Der entscheidende Unterschied: Ein AI-Agent (Hermes) übernimmt nicht nur das Schreiben, sondern auch das **Aktualisieren, Verlinken und Reviewen** der Dokumentation als laufenden Prozess.

|| Vorher | Nachher |
||--------|---------|
|| Dokumentation in Notizen/Dateien verteilt | Zentralisiertes Git-Repo, versioniert |
|| Manuelle Updates vergessen | AI-gesteuerte Updates bei Änderungen |
|| Keine Verlinkung zwischen Seiten | Automatische Querverweise via MkDocs |
|| Formatierung inkonsistent | Einheitliches Markdown-Schema |

---

## Problem

Die Dokumentation der IT-Infrastruktur war fragmentiert:

- **Nextcloud Notes:** Kurznotizen, aber keine Struktur
- **Markdown-Dateien auf dem Server:** Sichtbar via `cat`, aber nicht durchsuchbar
- **Docker-Compose-Files:** Selbsterklärend, aber ohne Kontext
- **Journal-Einträge:** Chronologisch, aber schwer auffindbar

Das Ergebnis: Wissensinseln, die bei einem Systemausfall oder einer Neuinstallation nur mühsam wiederhergestellt werden konnten.

---

## Analyse: Warum Dokumentation scheitert

| Problem | Ursache |
|---------|---------|
| **Nicht aktuell** | Änderungen werden nicht nachgezogen — "Ich dokumentiere später" |
| **Nicht auffindbar** | Jeder speichert, wo er will — Server, Laptop, Cloud |
| **Nicht konsistent** | Jeder hat eigenes Format — manche nutzen Listen, manche Fließtext |
| **Nicht reviewt** | Keiner liest die Dokumentation von jemand anderem |

---

## Lösung: Dokumentation-as-Code

### Architektur

| Komponente | Technologie | Zweck |
|------------|-----------|-------|
| **Quelldateien** | Markdown | Menschlich lesbar, git-fähig |
| **Build-System** | MkDocs Material | Statische Site-Generierung |
| **Hosting** | GitHub Pages | Kostenlos, automatisch bei Push |
| **AI-Agent** | Hermes (kimi-k2.6) | Schreiben, Review, Aktualisierung |
| **Versionierung** | Git | Rollback, Diffs, Blame |

### Der AI-gesteuerte Workflow

```
1. Änderung im System (z.B. neuer Docker-Container)
   ↓
2. Hermes erkennt Änderung via Docker-Event oder Cron-Scan
   ↓
3. Hermes liest bestehende Dokumentation (Nextcloud Notes → Markdown)
   ↓
4. Hermes generiert Update-Vorschlag (neue Sektion, aktualisierte Ports)
   ↓
5. Menschliches Review (Pull Request oder direktes Commit)
   ↓
6. MkDocs baut und deployed automatisch
```

---

## Hermes als Dokumentations-Agent

### Automatisierte Aufgaben

| Aufgabe | Frequenz | Output |
|---------|----------|--------|
| Docker-Compose-Scanner | Täglich | Liste aller Container mit Ports, Images, Volumes |
| Journal-Aggregation | Wöchentlich | Zusammenfassung der Woche aus Nextcloud Notes |
| Link-Checker | Bei Build | Tote Links in der Dokumentation identifizieren |
| Format-Linter | Bei Commit | Einheitliche Markdown-Formatierung |
| Fallstudien-Generator | Bei Abschluss | Strukturierte Case-Study aus Projekt-Notes |

### Beispiel: Fallstudien-Generator

Eine erfolgreiche Problemlösung (z.B. Nextcloud-MCP-Memory-Leak) wird von Hermes automatisch in das Fallstudien-Format überführt:

1. **Zusammenfassung** aus dem Journal extrahiert
2. **Problem** beschrieben mit Ausgangsmetriken
3. **Analyse** als 5-Why-Kette aufbereitet
4. **Lösung** als nummerierte Schritte
5. **Ergebnis** mit Vorher/Nachher-Vergleich
6. **Lessons Learned** aus den Journal-Kommentaren

---

## Ergebnis

- **Dokumentations-Deckung:** 100% der produktiven Services sind dokumentiert
- **Aktualisierungs-Intervall:** Durchschnittlich 2 Tage nach einer Änderung
- **Suchbarkeit:** Volltextsuche über alle Seiten via MkDocs
- **Zeitersparnis:** ~5h/Woche manuelles Dokumentieren → ~30 Minuten Review
- **Wiederverwendung:** Lösungen aus Fallstudien werden bei ähnlichen Problemen referenziert

---

## Lessons Learned

1. **Dokumentation muss wie Code behandelt werden.** Git-Versionierung, Reviews, Builds — alles, was für Software gilt, gilt auch für Docs.
2. **AI ist der ideale Dokumentations-Assistent.** Hermes hat kein Problem mit "langweiligen" Aufgaben wie dem Nachführen von Listen oder dem Prüfen von Links.
3. **Menschliches Review bleibt essenziell.** Hermes schlägt vor, der Mensch bestätigt — die Kombination von AI-Geschwindigkeit und menschlichem Urteilsvermögen funktioniert.
4. **MkDocs Material ist das perfekte Frontend.** Schön, schnell, suchbar — und alles aus reinem Markdown.

---

*Durchgeführt laufend seit Mai 2026 · Pascal Thommen*
