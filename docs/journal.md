# System-Journal

Changelog aller signifikanten Änderungen an Infrastruktur, Anwendungen und Experimenten. Jeder Eintrag folgt dem Format: **Datum · Kategorie · Titel** mit Beschreibung und dokumentiertem Ergebnis.

---

## Juni 2026

### 16. Juni 2026 · Infrastruktur · Nextcloud MCP-Server: 98% RAM-Reduktion

**Beschreibung:**
Der Nextcloud-MCP-Server (Docker-Container) verbrauchte kontinuierlich RAM bis zu 7 GB und wurde per OOM-Kill terminiert. Statt eines Symptom-Fixes (Memory-Limit) wurde eine systematische Root-Cause-Analyse durchgeführt: Der In-Memory-Qdrant-Vector-Index (`:memory:`) war die Ursache — er wurde nie auf persistenten Speicher umgestellt.

**Ergebnis:**
- Speicherverbrauch: 7 GB → ~120 MB (stabil)
- Kein OOM-Kill mehr seit Umstellung
- Index persistiert über Container-Neustarts hinweg
- Docker-Healthcheck auf funktionierenden Endpunkt umgestellt

**Links:** [Fallstudie → Fallstudien / Nextcloud MCP Fix](case-studies/nextcloud-mcp-fix.md)

---

### 15. Juni 2026 · Infrastruktur · Server-Hardening: OOM-Prävention & Stabilität

**Beschreibung:**
Nach dem Nextcloud-MCP-Crash wurde die gesamte Server-Architektur (physischer Debian-Host, Docker-Container für Nextcloud/Odoo/Mailserver) systematisch gehärtet. Massnahmen: Docker Memory-Limits, `earlyoom`-Konfiguration (killt defensiv vor Kernel-OOM), Sleep/Hibernate deaktiviert, Docker-Healthchecks und systematische RCA-Dokumentation.

**Ergebnis:**
- `earlyoom` reagiert bei <10% RAM (statt Kernel-OOM)
- Container-Restart-Policy auf `always` (statt `on-failure:5`)
- Schlafende Server eliminiert (gemaskte systemd-Targets)
- Jede Änderung mit 5-Why-Begründung dokumentiert

**Links:** [Fallstudie → Fallstudien / Server Hardening](case-studies/server-hardening.md)

---

### 12. Juni 2026 · Infrastruktur · OS-Entscheidung: NixOS → AlmaLinux/Debian

**Beschreibung:**
Systematische Evaluation von vier Linux-Distributionen (NixOS, Fedora, AlmaLinux, Debian) für Workstation und Server. NixOS wurde wegen steiler Lernkurve und geringer Paketverfügbarkeit verworfen; Fedora durch AlmaLinux ersetzt (10 Jahre Support vs. 13 Monate). Debian 13 als Server-Basis gewählt.

**Ergebnis:**
- AlmaLinux auf Workstation: Hermes Agent, Ollama, Telegram-Bot stabil
- Debian 13 auf Server: Nextcloud, Odoo, Stalwart, Portainer produktiv
- Pragmatismus schlägt technische Faszination — schnellere Iterationen

**Links:** [Fallstudie → Fallstudien / OS Decision](case-studies/os-decision.md)

---

### 10. Juni 2026 · Anwendung · AI-Automation: Hermes Agent vollständig deployed

**Beschreibung:**
Hermes, ein proaktiver AI-Assistent, wurde auf zwei Systemen (AlmaLinux-Workstation und Debian-Server) vollständig deployed. Integration von 8 Nextcloud-Services (Tasks, Deck, Talk, Notes, Contacts, Cookbook, Tables, News) plus Cron-Automation (DNS-Watchdog, Status-Reports, Container-Restarts).

**Ergebnis:**
- 50+ verwaltete Tasks/Monat
- 8 Nextcloud-Services integriert
- Proaktives Task-Management statt reaktiver Befehlseingabe
- Skills-System für wiederverwendbare Workflows etabliert

**Links:** [Fallstudie → Fallstudien / AI Automation](case-studies/hermes-agent.md)

---

### 05. Juni 2026 · Anwendung · Import Calculator: v3 mit AI-Integration

**Beschreibung:**
Der Importkosten-Kalkulator wurde in drei Iterationen entwickelt: v1 (Python/Streamlit, Single-Product), v2 (React/Vite/Tailwind, Multi-Product mit Distribution Engine), v3 (Hermes-Integration + AI-gestützte Dokumentation). Kernproblem: Verteilung gemeinsamer Kosten (Fracht, Zoll, Inlandstransport) auf mehrere Produkte.

**Ergebnis:**
- Kalkulationszeit: 5–10 min manuell → <1 min automatisch
- 3 Verteilungsmethoden (Kaufpreis, Mengeneinheit, Stückzahl)
- Ergebnisse fliessen automatisch in Nextcloud Notes/Deck ein
- Distribution Engine als isolierte, testbare TypeScript-Funktion

**Links:** [Fallstudie → Fallstudien / Import Calculator](case-studies/import-calculator.md)

---

## Mai 2026

### 28. Mai 2026 · Experiment · Portfolio-Website auf MkDocs Material

**Beschreibung:**
Migration der persönlichen Dokumentation von verteilten Markdown-Dateien zu einer strukturierten Portfolio-Website auf MkDocs Material. Ziel: Nachweise, Fallstudien und Methodik in einem durchsuchbaren, versionierten Format verfügbar machen.

**Ergebnis:**
- Volltextsuche über alle Dokumente
- Navigation-Tabs und responsive Design
- Automatisierte Veröffentlichung via CI/CD
- Portfolio-Leitfaden als Living Document etabliert

**Links:** [Portfolio-Leitfaden](portfolio-leitfaden.md)
