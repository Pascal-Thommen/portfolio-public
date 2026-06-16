# Methodology

## 5-Why Root-Cause-Analyse

Die 5-Why-Methode ist ein systematisches Vorgehen, um Probleme bis zu ihrer eigentlichen Ursache zurückzuverfolgen. Statt Symptome zu bekämpfen, wird die **wirkliche Ursache** identifiziert — und dann gelöst.

### Beispiel: Nextcloud MCP-Server Memory-Leak

| Why | Frage | Antwort |
|-----|-------|---------|
| 1 | Warum steigt der Speicher? | Vier gleichzeitige Leaks: Vector-Queue, PyMuPDF, Session-Leak, HTTPX-Pool |
| 2 | Warum werden Leaks nicht aufgeräumt? | OOM-Kill (SIGKILL) lässt kein Python-Cleanup zu |
| 3 | Warum findet GC den Müll nicht? | CPython ohne MALLOC_ARENA_MAX → Speicherfragmentation |
| 4 | Warum läuft der Scanner überhaupt? | In-Memory-Qdrant-Index — obwohl nicht benötigt |
| 5 | Warum ist der Index im RAM? | Default: `QDRANT_LOCATION=:memory:` |

### Regeln

1. **Ehrlich bleiben:** "Ich weiß es nicht" ist eine legitime Antwort — dann recherchieren.
2. **Beweise statt Vermutungen:** Code lesen, Logs analysieren, nicht raten.
3. **Dokumentieren:** Jede Why-Kette wird in `/docs` persistiert.
4. **Fix verifizieren:** Nach der Lösung: Monitoring, ob das Problem wirklich verschwunden ist.

---

## Decision Log

Technische Entscheidungen werden dokumentiert — nicht nur das Ergebnis, sondern auch die **Alternativen und deren Trade-offs**.

### Beispiel: OS-Wahl

| Datum | Entscheidung | Alternativen | Begründung |
|-------|-------------|--------------|------------|
| Jan 2026 | Ubuntu Dualboot | Reines Windows | Erster Linux-Kontakt, Hardware-Treiber |
| Mär 2026 | NixOS (225 GB) | Ubuntu bleiben | Kollegen-Überzeugung, deklarative Faszination |
| Apr 2026 | Fedora (NixOS ersetzt) | NixOS bleiben | Bessere Hardware-Treiber, aktuellerer Kernel |
| Mai 2026 | AlmaLinux (Fedora ersetzt) | Fedora bleiben | Längerer Support, stabiler für Produktion |
| Jun 2026 | Debian 13 (Server) | Fedora Server | Stabilität, bessere headless-Erfahrung |

### Warum ein Decision Log?

- **Rekrutierbar:** Zeigt analytisches Denken + Trade-off-Awareness
- **Reproduzierbar:** Zukünftige Entscheidungen können auf vergangene zurückgreifen
- **Überprüfbar:** "Habe ich damals die richtige Wahl getroffen?"

---

## Dokumentation als Code

Jede Infrastruktur-Änderung wird **vor dem Deploy** dokumentiert:

1. **Problem beschreiben** (Was ist passiert?)
2. **Analyse durchführen** (5-Why)
3. **Lösung entwerfen** (Welche Optionen? Welche Trade-offs?)
4. **Änderung deployen** (Mit Rollback-Plan)
5. **Ergebnis verifizieren** (Monitoring, Metrics)
6. **Dokumentation finalisieren** (In `/docs` oder Git-Repo)

---

*Diese Methodik wird aktiv angewandt — nicht nur dokumentiert.*
