# Mail-Server-Evaluierung: Stalwart vs. Cloud-Lösung

## Zusammenfassung

Die Evaluierung eines Self-Hosted Mail-Servers für die Infrastruktur der Parag Import GmbH führte zur Entscheidung **gegen Stalwart** — nicht wegen technischer Schwäche, sondern wegen des **Betriebsaufwands vs. Nutzen-Verhältnisses**. Statt eines eigenen Mail-Servers wird jetzt ein hybrider Ansatz genutzt: Google Workspace für Business-Mail und ein minimaler SMTP-Relay für System-Alerts.

|| Stalwart (Self-Hosted) | Hybrid (Google Workspace + Relay) |
||------------------------|-----------------------------------|
|| SPF/DKIM/DMARC: Selbst konfiguriert | Von Google übernommen |
|| Spam-Filter: Selbst trainiert | Google-Best-in-Class |
|| Backup-Verantwortung: Eigene | Von Google übernommen |
|| Betriebsaufwand: ~2h/Woche | ~10 Minuten/Monat |

---

## Problem

Die Infrastruktur benötigte einen zuverlässigen Mail-Ausgang für:

- System-Alerts (Server-Monitoring, Docker-Healthchecks)
- Bestellbestätigungen aus dem Odoo-ERP
- Interne Kommunikation der Parag Import GmbH

Die ursprüngliche Idee: Ein vollständig Self-Hosted Mail-Server (Stalwart) für maximale Kontrolle und Datenhoheit.

---

## Analyse: 5-Why Root-Cause

**Warum 1:** Warum einen eigenen Mail-Server?
→ Datenhoheit und Kostenkontrolle — keine Abhängigkeit von Google/Microsoft.

**Warum 2:** Warum ist Datenhoheit bei Mail kritisch?
→ Geschäftskorrespondenz enthält sensible Import-/Lieferantendaten.

**Warum 3:** Warum reicht ein simpler SMTP-Relay nicht?
→ Ein Relay kann empfangen, aber kein vollständiges Mailbox-Management bieten.

**Warum 4:** Warum ist vollständiges Mailbox-Management nötig?
→ Mehrere Mitarbeiter benötigen eigene Adressen, Kalender und Kontakte.

**Warum 5:** Warum ist der Aufwand für Self-Hosting Mail höher als erwartet?
→ Reputation-Management (IP-Warmup), Spam-Filter-Training, DKIM-Rotation, Blacklist-Monitoring — kontinuierlicher Aufwand.

---

## Stalwart: Was funktionierte

### Installation

| Aspekt | Ergebnis |
|--------|----------|
| Docker-Setup | Offizielles Image verfügbar, Compose in 15 Minuten |
| Web-Admin-UI | Modern, übersichtlich |
| Protokolle | IMAP, SMTP, JMAP voll unterstützt |
| Speicher | SQLite oder PostgreSQL als Backend |

### Was gezeigt wurde

- Lokaler Mail-Versand zwischen Containern funktionierte sofort
- Odoo konnte über Stalwart-SMTP Bestellbestätigungen senden
- Webmail-UI war für Endanwender akzeptabel

---

## Stalwart: Was nicht funktionierte

### Externer Mail-Versand

| Problem | Auswirkung |
|---------|-----------|
| IP-Reputation | Frische Hetzner-IP, keine Warmup-Phase — Mails landeten im Spam |
| SPF/DKIM/DMARC | Korrekt konfiguriert, aber ohne IP-Reputation wirkungslos |
| Rückläufer | ~30% der Test-Mails an Gmail/Outlook wurden abgelehnt |
| Reverse-DNS | Hetzner rDNS korrekt gesetzt, aber nicht ausreichend |

### Betriebsaufwand

| Aufwand | Geschätzter Zeitbedarf |
|---------|------------------------|
| IP-Warmup | 4–6 Wochen tägliches Monitoring |
| Spam-Filter-Training | Kontinuierlich |
| DKIM-Schlüssel-Rotation | Quartalsweise |
| Blacklist-Monitoring | Wöchentlich |
| Backup der Mailboxen | Täglich |
| Updates + Security-Patches | Monatlich |

**Gesamtaufwand: ~8–10 Stunden pro Monat** für einen zuverlässigen Self-Hosted-Mail-Service.

---

## Die Entscheidung

|| Kriterium | Stalwart | Google Workspace |
|-----------|---------|----------------|
| Einrichtungszeit | 1 Tag | 1 Stunde |
| Monatlicher Aufwand | 8–10h | ~10 Minuten |
| Kosten | Nur Server-Kosten | ~6 USD/Mitarbeiter |
| Datenhoheit | Maximal | Delegiert (GDPR-konform) |
| Zuverlässigkeit | Abhängig von IP-Reputation | Enterprise-Grade |
| Spam-Filter | Selbst trainiert | Google-Best-in-Class |

**Ergebnis:** Der operative Aufwand übersteigt den Wert der Datenhoheit bei Weitem. Für ein kleines Unternehmen mit 3–5 Mitarbeitern ist der Fokus besser auf dem Kerngeschäft als auf Mail-Server-Betrieb.

---

## Die hybride Lösung

| Komponente | Lösung | Zweck |
|------------|--------|-------|
| **Business-Mail** | Google Workspace | Mitarbeiter-Mail, Kalender, Kontakte |
| **System-Alerts** | Postfix-Docker-Relay | Server-Alerts, Cron-Reports |
| **ERP-Mail** | Odoo-SMTP über Google-SMTP | Bestellbestätigungen, Rechnungen |

---

## Ergebnis

- **Zuverlässigkeit:** 100% Zustellrate seit Umstellung (vs. ~70% mit Stalwart)
- **Zeitersparnis:** ~8h/Monat frei für andere Projekte
- **Kosten:** ~18 USD/Monat für 3 Accounts vs. ~40h Einrichtung + 8h/Monat Opportunity-Cost
- **Datenhoheit:** Geschäftskritische Daten bleiben in Odoo (Self-Hosted), nur Kommunikation externalisiert

---

## Lessons Learned

1. **Self-Hosting ist nicht immer besser.** Die Kosten eines Self-Hosted-Mail-Servers sind nicht monetär, sondern in Zeit und Aufwand.
2. **IP-Reputation ist ein langsamer Prozess.** Eine frische Server-IP ist für Mail praktisch wertlos ohne Wochen des Warmups.
3. **Hybride Lösungen sind pragmatisch.** Nicht alles muss self-hosted sein — die Grenze dort ziehen, wo der Aufwand den Nutzen übersteigt.
4. **Datenhoheit ist kontextabhängig.** Für ERP und Finanzen: Self-Hosted. Für Kommunikation: Enterprise-Cloud ist akzeptabel.

---

*Durchgeführt im April 2026 · Pascal Thommen*
