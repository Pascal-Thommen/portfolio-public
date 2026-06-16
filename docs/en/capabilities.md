# Capabilities

## Server-Infrastruktur

| Bereich | Stack | Erfahrung |
|---------|-------|-----------|
| **Betriebssystem** | Debian 13 (Trixie), AlmaLinux 9 | Produktiv seit 2026 |
| **Container-Orchestrierung** | Docker Compose, s6-overlay | 7+ Services parallel |
| **Netzwerk** | Cloudflare Tunnel, WireGuard/Mesh-VPN | Sichere Öffentlichkeit ohne Portfreigabe |
| **Monitoring** | earlyoom, Docker Healthchecks, Watchdog-Cronjobs | OOM-Prävention, Status-Reporting |

### Infrastruktur-Stack

```
Physischer Server (Debian 13)
├── Docker Compose
│   ├── Nextcloud (Self-Hosted Cloud)
│   ├── Odoo ERP (Familienbetrieb)
│   ├── Stalwart Mailserver (Evaluation)
│   ├── Portainer (Container-Management)
│   └── Hermes Gateway (AI-Supervision)
├── Cloudflare Tunnel (Externer Zugriff)
└── WireGuard Mesh-VPN (Server ↔ Workstation)
```

---

## Cloud & Self-Hosting

| Dienst | Zweck | Status |
|--------|-------|--------|
| **Nextcloud** | Dokumente, Kalender, Aufgaben, Chat | Produktiv |
| **Odoo 18** | ERP für Familienbetrieb | Produktiv |
| **Stalwart** | Self-Hosted Mailserver | Evaluation |
| **Portainer** | Container-UI und Logs | Produktiv |

### Warum Self-Hosting?

- **Kontrolle:** Kein Vendor-Lock-in, keine überraschenden Preisänderungen
- **Datenschutz:** Daten bleiben auf eigener Infrastruktur
- **Lernen:** Jeder Dienst ist verstanden, nicht nur konfiguriert

---

## AI-Automation

| Komponente | Funktion | Stack |
|------------|----------|-------|
| **Hermes Agent** | Proaktives Task-Management, Server-Steuerung | AlmaLinux, Docker, Telegram-Bot |
| **MCP-Server** | Nextcloud-Integration (Kalender, Deck, Talk, Notes) | Python, Docker |
| **Orchestrierung** | Multi-Agent Projekte, Skills-System | Kanban-Workflows, Cronjobs |
| **Modelle** | gemini-3-flash (lokal), kimi-k2.6 (Cloud) | Ollama, API |

### Key Features

- **Proaktiv, nicht reaktiv:** Hermes präsentiert Status und schlägt Aufgaben vor — statt auf Befehle zu warten
- **Dokumentiert:** Jede Entscheidung und jeder Fix wird in `/docs` persistiert
- **Skalierbar:** Skills-System für wiederverwendbare Workflows (z.B. GitHub-PR-Workflow, Server-Hardening)

---

## Methodische Stärken

- **5-Why Root-Cause-Analyse:** Systematisches Aufspüren von Ursachen statt Symptom-Bekämpfung
- **Dokumentation als Code:** Änderungen dokumentieren, bevor sie deployt werden
- **Pragmatismus:** Technisch faszinierende Lösungen (z.B. NixOS) werden verworfen, wenn sie die Produktivität behindern
