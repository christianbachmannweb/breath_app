# SimpleBreath – Design Spec

**Ziel:** Eine minimalistische Atemübungs-App zur Stressreduktion für iOS.

**Stand:** 2026-05-30

---

## Screens

### 1. Hauptscreen
- App-Name oben (SF Pro)
- Zahnrad-Icon oben rechts → öffnet Einstellungen
- Großer Start-Button in der Mitte
- Hintergrund: schwarz `#000000`

### 2. Atemscreen
- Animierter Kreis in der Mitte
  - Dehnt sich aus → einatmen
  - Zieht sich zusammen → ausatmen
- Text unter dem Kreis: aktuelle Anweisung ("Einatmen", "Ausatmen", "Seufzer")
- Stopp-Button unten
- Abbruch: Bestätigung "Wirklich abbrechen?" → zurück zum Hauptscreen
- Ende: sanfte Abschluss-Animation (Kreis verblasst)

### 3. Einstellungen-Screen
- Dauer (Schieberegler, Standard: 5 Minuten)
- Vibration an/aus (Toggle, Standard: an)
- Atemrhythmus: Einatemzeit + Ausatemzeit (Standard: 4 + 6 Sekunden)
- Einstellungen werden beim Verlassen automatisch gespeichert

---

## Ablauf der Atemübung

1. Nutzer tippt Start
2. **2× Psychologischer Seufzer**
   - Doppeltes Einatmen durch die Nase
   - Langes Ausatmen durch den Mund
3. **Atemroutine** (~10 Runden, je nach eingestellter Dauer)
   - 4 Sekunden einatmen (Standard)
   - 6 Sekunden ausatmen (Standard)
4. Sanfte Abschluss-Animation

---

## Haptik (Taptic Engine)

| Vibration | Bedeutung |
|-----------|-----------|
| 1× kurz   | Einatmen  |
| 2× kurz   | Ausatmen  |
| 1× lang   | Seufzer   |

---

## Design-System

| Element | Wert |
|---------|------|
| Hintergrund | `#000000` |
| Karten / Elemente | `#1A1A1A` |
| Akzentfarbe | `#F0C000` (Gold) |
| Text primär | Weiß |
| Text sekundär | Weiß 70% / 38% Transparenz |
| Schrift | SF Pro (iOS Systemschrift) |

---

## Datenspeicherung

- `UserDefaults` für Einstellungen (Dauer, Vibration, Atemrhythmus)
- Einstellungen bleiben beim nächsten App-Start erhalten

---

## Plattform

- iOS zuerst
- Apple Watch (WatchKit) als späterer Schritt – nicht Teil dieses Plans
