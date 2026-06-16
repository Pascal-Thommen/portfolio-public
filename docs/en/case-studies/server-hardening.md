# Server Hardening: OOM Prevention

## Kontext

Physischer Debian-Server, Host für Docker-Container (Nextcloud, Odoo, Mailserver, Automation). Nach einem Nextcloud-MCP-Server-Crash (7 GB RAM-Verbrauch) wurde systematisch die gesamte Server-Architektur gehärtet.

---

## Durchgeführte Massnahmen

| # | Massnahme | Warum |
|---|-----------|-------|
| 1 | Docker Memory-Limit 2 GB + `restart: always` | Verhindert Runaway-Prozesse, stellt sicher, dass Container nach Crash/Reboot laufen |
| 2 | `earlyoom` installiert & konfiguriert | Killt Prozesse **bevor** der Kernel OOM greift — defensiv statt aggressiv |
| 3 | Sleep/Hibernate deaktiviert | Server soll nie schlafen — gemaskte systemd-Targets |
| 4 | Docker-Healthchecks | Frühwarnung bei Container-Problemen |
| 5 | Systematische RCA-Dokumentation | Jede Änderung mit 5-Why-Begründung in `/docs` |

---

## earlyoom-Konfiguration

```bash
# /etc/default/earlyoom
EARLYOOM_ARGS="-m 10 -s 5 -r 3600 --prefer '(nextcloud-mcp|python3)' --avoid '(netbird|sshd|dockerd)'"
```

| Parameter | Bedeutung |
|-----------|-----------|
| `-m 10` | Aktion bei <10% freiem RAM |
| `-s 5` | Aktion bei <5% freiem Swap |
| `--prefer` | Bevorzugt Killen von nextcloud-mcp/python3 |
| `--avoid` | Schont Netbird, SSH, Docker-Daemon |

---

## Lessons Learned

- **Infrastruktur ist kein Hobby-Projekt.** Server-Grade Disziplin erforderlich — jede Änderung dokumentiert.
- **`earlyoom` ist unterschätzt.** Es killt defensiv, der Kernel killt aggressiv. Die 10-Sekunden-Reaktionszeit kann entscheidend sein.
- **Sleep auf Servern ist tödlich.** Ein schlafender Server ist ein nicht erreichbarer Server.
- **`restart: always` statt `on-failure:5`.** Nach 5 Crashes wäre der Container dauerhaft tot — nicht akzeptabel für produktive Services.

---

*Durchgeführt Juni 2026 · Pascal Thommen*
