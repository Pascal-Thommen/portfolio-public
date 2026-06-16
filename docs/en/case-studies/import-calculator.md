# Import Calculator: From Prototype to AI Integration

## Zusammenfassung

Ein Importkosten-Kalkulator wurde über drei Versionen von einem Python-Streamlit-Prototyp zu einem React-Tool mit verteilter Kostenlogik und schliesslich zu einer AI-integrierten Anwendung weiterentwickelt. Jede Iteration löste ein spezifisches Problem, das die vorherige Architektur nicht abbilden konnte.

| Version | Stack | Kernproblem gelöst |
|---------|-------|-------------------|
| v1 | Python + Streamlit | Erste Kostenberechnung |
| v2 | React + Vite + Tailwind | Multi-Produkt-Kostenverteilung |
| v3 | React + Vite + Hermes | AI-gestützte Importplanung |

---

## Problem

Importe über mehrere Produkte hinweg erfordern die Verteilung gemeinsamer Kosten (Fracht, Zoll, Inlandstransport) auf einzelne Artikel. Bestehende Tools (Tabellenkalkulation, einfache Online-Rechner) konnten dies nicht automatisiert und fehlerfrei abbilden.

Konkrete Schmerzpunkte:

- Manuelle Verteilung von Frachtkosten auf 10+ Produkte fehleranfällig
- Keine Berücksichtigung verschiedener Verteilungslogiken (Wert, Menge, Mengeneinheit)
- Streamlit-UI zu limitiert für komplexe, tabellarische Eingaben
- Keine Integration mit bestehenden Task- und Dokumentationssystemen

---

## Analyse: 5-Why

**Warum 1:** Warum sind die Berechnungen fehlerhaft?
→ Manuelle Excel-Formeln, keine zentrale Logik, Kopierfehler bei neuen Produkten.

**Warum 2:** Warum wird nicht automatisch verteilt?
→ Streamlit (v1) war als Single-Product-Rechner konzipiert, Multi-Product-Logik nicht vorgesehen.

**Warum 3:** Warum wurde Streamlit gewählt?
→ Schneller Prototyp, aber UI nicht kompositionsfähig für 4 interagierende Tabellen (Products, Freight, Import, Domestic Expenses).

**Warum 4:** Warum fehlt die AI-Integration?
→ Keine Schnittstelle zu Hermes/Nextcloud; Planungsdaten mussten manuell transferiert werden.

**Warum 5:** Warum wurde nicht früher auf React umgestellt?
→ Technische Schuld durch schnellen Prototyp; Weiterentwicklung nur durch Rewrite möglich.

---

## Lösung

| Schritt | Aktion |
|---------|--------|
| v1 → v2 | Rewrite in React + Vite + Tailwind; 4 getrennte Tabellen mit zentraler State-Logik |
| v2 Core | Distribution Engine: Kostenverteilung nach **Kaufpreis**, **Mengeneinheit** oder **Stückzahl** |
| v2 UX | Tabellarische Eingabe, reaktive Berechnung, Export der Ergebnisse |
| v2 → v3 | Hermes-Integration: Kalkulationen als Nextcloud-Notes persistieren, Deck-Cards für Import-Tasks |
| v3 AI | Kalkulationsergebnisse werden automatisch in Projekt-Dokumentation überführt |

### Distribution Engine (v2)

Die zentrale Herausforderung: Wie werden CHF 5'000 Fracht auf 3 Produkte verteilt?

- **Nach Kaufpreis:** Anteil am Warenwert bestimmt Frachtanteil
- **Nach Mengeneinheit:** z.B. kg, m³ — volumetrische oder gewichtsabhängige Logistik
- **Nach Stückzahl:** Gleichverteilung pro Einheit

Diese Logik wurde als pure TypeScript-Funktion isoliert, testbar und unabhängig von der UI.

---

## Ergebnis

| Kennzahl | v1 | v2 | v3 |
|----------|-----|-----|-----|
| Produkte pro Kalkulation | 1 | 10+ | 10+ |
| Verteilungsmethoden | Keine | 3 | 3 |
| UI-Reaktivität | Langsam | Sofort | Sofort |
| Integration Nextcloud | Keine | Keine | Notes + Deck |
| Kalkulationszeit | 5–10 min manuell | <1 min automatisch | <1 min + AI-Doku |

---

## Lessons Learned

1. **Prototypen wachsen nicht automatisch.** Ein Streamlit-Proof-of-Concept war nützlich für erste Validierung, aber nicht für Produktion. Der Rewrite in v2 war notwendig, nicht optional.
2. **Kernlogik zuerst isolieren.** Die Distribution Engine als pure Funktion zu extrahieren ermöglichte Tests und spätere Wiederverwendung — auch in v3.
3. **Tailwind skaliert besser als erwartet.** Die Utility-First-Approche erlaubte konsistente Tabellenlayouts ohne CSS-Overhead.
4. **Integration > Isolation.** v3 zeigte, dass ein Tool erst dann vollständig ist, wenn seine Ergebnisse nahtlos in Workflows (Hermes → Nextcloud Notes/Deck) einfliessen.

---

*Stand Juni 2026 · Pascal Thommen*
