# Nextcloud MCP Server: 98% RAM Reduction

## Zusammenfassung

Ein Docker-Container für Nextcloud-Integration verbrauchte über Tage hinweg kontinuierlich RAM, bis der Server bei 7 GB stehen blieb. Statt das Symptom (Speicherlimit setzen) zu bekämpfen, führte ich eine systematische Root-Cause-Analyse durch und verlagerte den Index auf persistenten Speicher.

| Vorher | Nachher |
|--------|---------|
| 7 GB RAM, unbegrenztes Wachstum | ~120 MB, stabil |
| OOM-Kill alle 4–6 Stunden | Gesunder Container |
| Unbekannte Ursache | Dokumentierter Fix |

---

## Problem

Der Nextcloud-MCP-Server (eine HTTP-Bridge für Nextcloud-APIs) wurde im Docker-Container auf einem Debian-Server betrieben. Beobachtung über mehrere Tage:

- RAM startete bei ~200 MB
- Wuchs kontinuierlich auf **7 GB**
- Docker killte den Prozess (OOM, exit 137)
- Nach Neustart begann der Zyklus von vorne

---

## Analyse: 5-Why Root-Cause

**Warum 1:** Warum steigt der Speicher?
→ Vier gleichzeitige Speicher-Leaks: Vector-Queue, PyMuPDF, Session-Leak, HTTPX-Pool.

**Warum 2:** Warum werden die Leaks nicht aufgeräumt?
→ OOM-Kill (SIGKILL) lässt kein Python-Cleanup zu — `finally`-Blöcke werden nie ausgeführt.

**Warum 3:** Warum findet der GC den Müll nicht?
→ CPython 3.12 ohne `MALLOC_ARENA_MAX` → Speicherfragmentation, nicht echte Objekte.

**Warum 4:** Warum läuft der Scanner überhaupt?
→ Der Server baut einen **In-Memory-Qdrant-Vector-Index** für semantische Suche — obwohl nur Kalender/Deck/Todos genutzt wurden.

**Warum 5:** Warum ist der Index im RAM?
→ Default-Konfiguration `QDRANT_LOCATION=:memory:` — nie auf Platte umgestellt.

---

## Lösung

| Schritt | Aktion |
|---------|--------|
| 1 | `QDRANT_LOCATION=/data/qdrant` als Env-Variable setzen |
| 2 | Docker-Volume `./qdrant_data:/data/qdrant` mounten |
| 3 | Container redeployen mit 2 GB Memory-Limit |
| 4 | `restart: always` setzen (statt `on-failure:5`) |
| 5 | Täglicher Cron-Restart 03:00 Uhr als zusätzliche Sicherheit |

---

## Ergebnis

- **Speicherverbrauch:** 7 GB → ~120 MB (konstant)
- **Stabilität:** Kein OOM-Kill mehr seit Umstellung
- **Index-Persistenz:** Überlebt Container-Neustarts
- **Monitoring:** Docker-Healthcheck auf funktionierenden Endpunkt umgestellt

---

## Lessons Learned

1. **Symptom-Bekämpfung reicht nicht.** Ein Memory-Limit verhindert den Crash, löst aber nicht das Problem.
2. **Default-Konfigurationen sind gefährlich.** `:memory:` klingt harmlos, frisst aber bei laufendem Scanner alles.
3. **Forensik vor Fix.** Ohne den Code zu lesen (`vector/scanner.py`, `qdrant_client.py`) wäre der Fehler nie verstanden worden.
4. **Dokumentation zahlt sich aus.** Die RCA-Files auf dem Server ermöglichen jetzt jeden Follow-up-Fix.

---

*Durchgeführt am 16. Juni 2026 · Pascal Thommen*
