# Nachweise

Konkrete Ergebnisse — keine Behauptungen.

---

## Performance-Optimierung

### Nextcloud MCP-Server: 98% RAM-Reduktion

| Vorher | Nachher | Verbesserung |
|--------|---------|--------------|
| 7 GB RAM, unbegrenztes Wachstum | ~120 MB, konstant | **98% Reduktion** |
| OOM-Kill alle 4–6 Stunden | Kein OOM seit Umstellung | Stabil |
| Unbekannte Ursache | Dokumentierter Fix in `/docs` | Wiederholbar |

**[Details → Fallstudie](case-studies/nextcloud-mcp-fix.md)**

---

## Infrastruktur-Stabilität

### Server-Hardening: OOM-Prävention

| Massnahme | Effekt |
|-----------|--------|
| `earlyoom` installiert | Killt defensiv bei <10% RAM, bevor Kernel-OOM greift |
| Docker Memory-Limits | 2 GB pro Container, verhindert Runaway-Prozesse |
| `restart: always` | Automatischer Neustart nach Crash oder Reboot |
| Sleep/Hibernate deaktiviert | Server läuft 24/7, keine Unterbrechung |

**[Details → Fallstudie](case-studies/server-hardening.md)**

---

## AI-Automation

### Hermes Agent: Proaktives Task-Management

| Kennzahl | Wert |
|----------|------|
| Verwaltete Tasks/Monat | 50+ |
| Automatisierte Cronjobs | DNS-Watchdog, Status-Reports |
| Integrierte Nextcloud-Services | Tasks, Deck, Talk, Notes, Contacts, Cookbook |
| MCP-Server | Nextcloud Admin (Port 8002, intern) |

**[Details → Fallstudie](case-studies/hermes-agent.md)**

---

## Technische Entscheidungen

### OS-Wahl: NixOS → AlmaLinux/Debian

| Option | Entscheidung | Begründung |
|--------|-------------|------------|
| NixOS (deklarativ) | ❌ Verworfen | Paketverfügbarkeit gering, Lernkurve steil, Produktivität leidet |
| Fedora (Workstation) | ❌ Verworfen | Release-Zyklus zu schnell für Server, später durch AlmaLinux ersetzt |
| AlmaLinux (Laptop) | ✅ Aktiv | RHEL-Kompatibilität, 10 Jahre Support, Hermes + Ollama stabil |
| Debian 13 (Server) | ✅ Aktiv | Stabilität, bessere headless-Erfahrung, Docker-Compose-Ökosystem |

**[Details → Fallstudie](case-studies/os-decision.md)**

---

## Tools & Anwendungen

### Import Calculator: Multi-Produkt-Kostenverteilung

| Kennzahl | v1 | v2 | v3 |
|----------|-----|-----|-----|
| Produkte pro Kalkulation | 1 | 10+ | 10+ |
| Verteilungsmethoden | Keine | 3 | 3 |
| UI-Reaktivität | Langsam | Sofort | Sofort |
| Integration Nextcloud | Keine | Keine | Notes + Deck |
| Kalkulationszeit | 5–10 min manuell | <1 min automatisch | <1 min + AI-Doku |

**[Details → Fallstudie](case-studies/import-calculator.md)**

---

## Zusammenfassung

| Bereich | Nachweis |
|---------|----------|
| **Performance** | 98% RAM-Reduktion via Root-Cause-Analyse |
| **Stabilität** | 24/7 Server mit OOM-Prävention |
| **Automation** | 50+ Tasks/Monat via AI-Agent |
| **Entscheidungsfindung** | Pragmatische OS-Wahl basierend auf Evaluation |
| **Anwendungsentwicklung** | Import-Tool mit Multi-Produkt-Logik und AI-Integration |
