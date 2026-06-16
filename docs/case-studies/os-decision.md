# OS-Entscheidung: NixOS → AlmaLinux/Debian

## Zusammenfassung

Eine systematische Evaluation von vier Linux-Distributionen für zwei unterschiedliche Anwendungsfälle (Workstation und Server). Die Entscheidung priorisierte Pragmatismus und langfristige Stabilität über technische Faszination.

| System | Entscheidung | Status |
|--------|-------------|--------|
| **NixOS** | Verworfen | Zu steile Lernkurve, geringe Paketverfügbarkeit |
| **Fedora** | Verworfen (Workstation) | Zwischenstation, später durch AlmaLinux ersetzt |
| **AlmaLinux** | ✅ Workstation | RHEL-Kompatibilität, 10 Jahre Support |
| **Debian 13** | ✅ Server | Stabilität, beste headless-Erfahrung |

---

## Evaluationskriterien

| Kriterium | Gewichtung | Begründung |
|-----------|-----------|------------|
| **Paketverfügbarkeit** | Hoch | Hermes Agent, Ollama, Cloudflare-Warp müssen laufen |
| **Lernkurve** | Mittel | Zeit für IT-Projekte, nicht für OS-Konfiguration |
| **Support-Zyklus** | Hoch | LTS für Produktion, keine halbjährlichen Migrationen |
| **Headless-Freundlichkeit** | Server-spezifisch | Keine GUI nötig, SSH + Docker reichen |
| **Community/Dokumentation** | Mittel | Stack Overflow, offizielle Docs, Enterprise-Support |

---

## NixOS: Die deklarative Faszination

### Was funktioniert

- **Reproduzierbarkeit:** `configuration.nix` beschreibt den gesamten Systemzustand
- **Rollback:** Jede Änderung ist atomar und umkehrbar
- **Isolierte Umgebungen:** `nix-shell` für temporäre Tool-Sammlungen

### Was nicht funktioniert (im Produktivalltag)

| Problem | Auswirkung |
|---------|-----------|
| Cloudflare Warp | Kein offizielles Paket, manuelle Installation komplex |
| Hermes Agent | Docker-Container laufen, aber native Integration erschwert |
| Paketverfügbarkeit | Deutlich geringer als Fedora/Debian |
| Partition-Limit | Nur 225 GB zugewiesen — NixOS-Store frisst Platz |

### Fazit

NixOS bleibt als **Referenz für deklarative Konfiguration** im Kopf — aber nicht auf der Hardware. Für Experimente: VMs oder USB-Stick. Für Produktion: AlmaLinux/Debian.

---

## Fedora: Die moderne Zwischenstation

### Was funktioniert

- **Aktuelle Treiber:** Beste Hardware-Unterstützung für HP Laptop (Touch, WLAN)
- **Moderner Kernel:** Kein Snap-Zwang wie Ubuntu
- **Red Hat Nähe:** Gute Vorbereitung auf Enterprise-Umgebungen

### Warum ersetzt durch AlmaLinux

| Fedora | AlmaLinux |
|--------|-----------|
| 13 Monate Support-Zyklus | 10 Jahre Support |
| Bleeding-Edge | Stabil, Enterprise-getestet |
| Frequent Upgrades | "Install once, update carefully" |
| Gut für Entwickler | Besser für produktive Workstations |

---

## AlmaLinux: Die Workstation-Lösung

### Warum AlmaLinux?

- **RHEL-Kompatibilität** ohne Subscription-Kosten
- **Hermes Agent** läuft stabil (Ollama, Telegram-Bot)
- **TTS:** de-DE-KatjaNeural, es-ES-ElviraNeural
- **Nextcloud-Integration** via CalDAV/Deck voll funktional

---

## Debian 13 (Trixie): Die Server-Lösung

### Warum Debian?

- **Stabilität:** Besser für headless Server als Fedora
- **Docker-Compose-Ökosystem:** Nextcloud, Odoo, Stalwart, Portainer
- **Cloud-native Stack:** Etablierte Pakete, konsistente Updates
- **Odoo-Liebe:** Odoo bevorzugt Debian/Ubuntu-Basis

### Laufende Services

| Service | Status |
|---------|--------|
| Nextcloud (Self-Hosted Cloud) | Produktiv |
| Odoo ERP | Produktiv |
| Stalwart Mailserver | Evaluation |
| Portainer | Produktiv |
| Hermes Gateway | Produktiv |

---

## Das Schlüsselergebnis

> **"Der richtige Stack ist der, der dich nicht behindert."**

| Anwendungsfall | Distribution | Begründung |
|----------------|-------------|------------|
| **Workstation** | AlmaLinux | Innovation am Laptop, stabile Basis |
| **Server** | Debian 13 | Ruhe haben, nie wieder OS-Wechseln |
| **Experimente** | NixOS (VM/USB) | Deklarative Konfiguration ausprobieren |
| **Vermeiden** | Fedora (Server) | Release-Zyklus zu schnell |

---

## Lessons Learned

1. **Manchmal ist ein bewährtes System besser als ein technisch überlegenes, das zu viel Zeit frisst.**
2. **Spezialisierung auf die jeweilige Aufgabe:** Innovation am Laptop, Stabilität am Server.
3. **Konsistenz in der Logik (RPM vs. DEB) — aber keine Dogmen.**
4. **Testen vor Produktion:** NixOS wurde auf echter Hardware getestet, bevor die Entscheidung fiel.

---

*Stand Juni 2026 · Pascal Thommen*
