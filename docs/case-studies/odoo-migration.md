# ERP-Evaluierung: Odoo vs. ERPNext für Parag Import GmbH

## Zusammenfassung

Bei der Suche nach einem ERP-System für die Parag Import GmbH (Asunción) wurden die beiden führenden Open-Source-Lösungen **Odoo und ERPNext** systematisch evaluiert. Die Entscheidung fiel auf Odoo — nicht wegen des größeren Ökosystems, sondern wegen besserer Anpassbarkeit an paraguayische Steuervorschriften und einer aktiveren lokalen Community.

|| Odoo | ERPNext |
||------|---------|
|| Steuervorschriften: Paraguay (modulares Steuer-Framework) | Globale Voreinstellungen, manuelles Customizing |
|| Lokale Community: Aktive lokale Partner | Hauptsächlich Online-Support |
|| Modulare Architektur: Apps nach Bedarf aktivierbar | Monolithischer Ansatz |

---

## Problem

Die Parag Import GmbH importiert Güter aus Europa und Asien nach Paraguay. Die bestehende Buchhaltung war ein Gemisch aus manuellen Listen und überalterter Software:

- Kein zentralisiertes Artikel- oder Lagermanagement
- Steuerliche Compliance mit paraguayischem Abgaben- und Steuerablauf manuell nachgehalten
- Kein Kundenbeziehungsmanagement (CRM) — Vertrieb auf WhatsApp verteilt
- Keine Kalkulation der Importkosten über verschiedene Produktkategorien

---

## Evaluationskriterien

| Kriterium | Gewichtung | Begründung |
|-----------|-----------|------------|
| **Steuerliche Compliance** | Sehr hoch | Paraguayische Steuervorschriften müssen abgedeckt werden |
| **Lokalisierung** | Hoch | Spanisch-Oberfläche, lokale Rechnungsformate |
| **Modularität** | Mittel | Nur benötigte Funktionen aktivieren |
| **Self-Hosting** | Mittel | Keine Cloud-Abhängigkeit, eigene Datenhoheit |
| **Community / Support** | Mittel | Lokale Hilfe für kritische Prozesse |

---

## Odoo: Die modulare Wahl

### Was überzeugte

- **Lokales Steuer-Modul:** Ein paraguayischer Partner bot ein fertiges Steuer-Add-on für Odoo 17 an
- **Modulare Aktivierung:** Nur `Accounting`, `Inventory`, `CRM`, `Purchase` aktiviert — kein überladenes System
- **Docker-Ready:** Offizielles Odoo-Image plus PostgreSQL — identisch zum bestehenden Server-Stack
- **Import-Kalkulator:** Eigene Python-Erweiterung zur Multi-Produkt-Kostenverteilung integriert

### Was geprüft wurde

| Aspekt | Ergebnis |
|--------|----------|
| Docker-Setup | Odoo + PostgreSQL + Nginx-Reverse-Proxy, stabil |
| Multi-Datenbank | Produktiv- und Test-DB getrennt |
| Backup-Strategie | `pg_dump` + Dateisystem-Backup der Odoo-Datei-Store |
| Update-Pfad | Minor-Updates via Docker-Image-Tag, Major via Test-DB |

---

## ERPNext: Die Alternative

### Was geprüft wurde

- **Installation:** Docker-Compose verfügbar, aber Setup komplexer als Odoo
- **Steuer-Modul:** Kein paraguayisches Modul verfügbar — Customizing von Grund auf nötig
- **UI:** Moderner als Odoo, aber für Endanwender weniger vertraut
- **Community:** Stark in Indien/Südostasien, kaum Präsenz in Lateinamerika

### Warum verworfen

|| ERPNext | Odoo |
|---------|------|
| Paraguay-Steuer | Fehlend | Verfügbar |
| Lokaler Partner | Keiner | Verfügbar |
| Einarbeitung | Länger | Kürzer (vertraute UI) |
| Docker-Stabilität | Geringer getestet | Produktiv bestätigt |

---

## Lösung

| Schritt | Aktion |
|---------|--------|
| 1 | Docker-basierte Odoo-Installation auf Debian-Server |
| 2 | PostgreSQL als Datenbank-Backend, dedizierte Odoo-DB |
| 3 | Parag-Import-Kalkulator als Odoo-Modul integriert |
| 4 | Steuer-Modul paraguayischer Partner aktiviert |
| 5 | Nginx als Reverse-Proxy mit Cloudflare-Tunnel |
| 6 | Tägliche Backups via Cron + `pg_dump` |

---

## Ergebnis

- **Einarbeitung:** 2 Wochen bis erster produktiver Einkaufsvorgang
- **Stabilität:** 99,9% Uptime seit Installation (Docker-basiert)
- **Import-Kosten:** Kalkulation von Container-Kosten auf einzelne Produkte automatisiert
- **Steuerliche Compliance:** Automatisierte Rechnungsstellung mit paraguayischen Steuerangaben

---

## Lessons Learned

1. **Lokalisierung schlägt globale Standardlösung.** Ein ERP ohne Steuer-Compliance ist wertlos — Odoo gewann durch das paraguayische Modul.
2. **Community vor Features.** Eine aktive lokale Community ist wichtiger als eine technisch überlegene, aber isolierte Lösung.
3. **Docker vereinheitlicht.** Odoo, ERPNext und alle anderen Services laufen im gleichen Docker-Stack — einheitliches Backup, einheitliches Monitoring.
4. **Modularität zahlt sich aus.** Nur die Module aktivieren, die gebraucht werden — vermeidet überladene Oberflächen.

---

*Durchgeführt im Mai 2026 · Pascal Thommen*
