# AI Automation: Hermes Agent

## Zusammenfassung

Hermes ist ein proaktiver AI-Assistent, der Task-Management und Server-Operationen automatisiert. Statt auf Befehle zu warten, präsentiert Hermes den aktuellen Status und schlägt konkrete Aufgaben vor — ein Paradigmenwechsel von reaktiv zu proaktiv.

| Kennzahl | Wert |
|----------|------|
| Verwaltete Tasks/Monat | 50+ |
| Integrierte Nextcloud-Services | 8 (Tasks, Deck, Talk, Notes, Contacts, Cookbook, Tables, News) |
| Cronjobs | DNS-Watchdog, Status-Reports, regelmässige Updates |
| MCP-Server | Nextcloud Admin (Port 8002, intern) |

---

## Architektur

Hermes läuft auf **zwei Systemen**:

| System | Rolle | Stack |
|--------|-------|-------|
| **Workstation** (AlmaLinux) | Telegram-Bot, persönlicher Sekretär | Docker, Ollama, Telegram-API |
| **Server** (Debian 13) | Gateway, Cronjobs, Watchdogs | s6-overlay Supervision, Docker-Compose |

### AI-Modelle

| Modell | Verwendung | Provider |
|--------|-----------|----------|
| gemini-3-flash | Lokale Inferenz, schnelle Tasks | Ollama (lokal) |
| kimi-k2.6 | Komplexe Analysen, Vision | Cloud-API |

---

## Integrationen

### Nextcloud-Ökosystem

- **Tasks/CalDAV:** Primäre Todo-Quelle — alle Aufgaben synchronisiert
- **Deck:** Kanban-Boards für Multi-Agent Projekte
- **Talk:** Chat-Integration für Status-Updates
- **Notes:** Dokumentation pro Projekt
- **Contacts:** Addressbuch-Verwaltung
- **Cookbook:** Rezept-Sammlung (persönlich)
- **Tables:** Strukturierte Daten
- **News:** RSS/Atom-Feed-Monitoring

### Cron-Automation

| Job | Intervall | Funktion |
|-----|-----------|----------|
| DNS-Watchdog | Alle 10 Minuten | Überwacht Domain-Erreichbarkeit |
| Status-Report | Täglich | Zusammenfassung offener Tasks |
| Container-Restart | Täglich 03:00 Uhr | Nextcloud-MCP-Server Neustart |

---

## Key Features

- **Proaktiv, nicht reaktiv:** "Hier ist dein Status — was soll ich erledigen?" statt "Was willst du tun?"
- **Skills-System:** Wiederverwendbare Workflows (z.B. GitHub-PR-Workflow, Server-Hardening)
- **Kanban-Orchestrierung:** Multi-Agent Projekte mit strukturiertem Fortschritt
- **Dokumentation als Nebenprodukt:** Jede Entscheidung wird in `/docs` persistiert

---

## Vergleich: NixOS vs. AlmaLinux/Debian

| Aspekt | NixOS | AlmaLinux/Debian |
|--------|-------|-----------------|
| Installation Hermes | Unverhältnismässiger Aufwand | Trivial (Docker-Container) |
| Paketverfügbarkeit | Gering | Hoch |
| Lernkurve | Steil | Moderat |
| Produktivität | Leidet | Stabil |

**Ergebnis:** Pragmatismus schlägt technische Faszination. AlmaLinux/Debian ermöglichen schnellere Iterationen.

---

## Lessons Learned

1. **AI ist kein Ersatz für Struktur.** Hermes funktioniert, weil Nextcloud als zentrale Datenquelle dient — nicht weil die AI "alles weiß".
2. **Proaktivität erfordert Kontext.** Ohne CalDAV, Deck und Notes hätte Hermes nichts zu präsentieren.
3. **Skills skalieren besser als Prompts.** Ein dokumentierter Workflow wird wiederverwendet — ein guter Prompt wird vergessen.

---

*Stand Juni 2026 · Pascal Thommen*
