# SimpleBreath – 8-Phasen-Workflow

Dieser Workflow beschreibt wie wir gemeinsam Features bauen.
Jede Phase hat ein klares Ziel und ein klares Ende.

---

## Phase 0: Setup

**Ziel:** Projekt ist lauffähig, Kontext ist dokumentiert.

- Xcode-Projekt erstellen
- CLAUDE.md anlegen (wer bin ich, was baut diese App)
- `git init` ausführen
- `.workflow/` Ordner anlegen

---

## Phase 1: Brainstorm

**Ziel:** Alle Ideen auf den Tisch, ohne zu bewerten.

- Was soll dieses Feature können?
- Welche Varianten gibt es?
- Was sind mögliche Probleme?

**Output:** `.workflow/01-brainstorm.md`

---

## Phase 2: Align (Grill Me)

**Ziel:** Annahmen und Lücken klären, bevor Code geschrieben wird.

- Claude stellt gezielte Fragen
- Unklare Anforderungen werden präzisiert
- Entscheidungen werden getroffen

**Output:** `.workflow/02-align.md`

---

## Phase 3: Plan (Vertical Slice)

**Ziel:** Einen konkreten, umsetzbaren Plan erstellen.

- Eine Sache auf einmal – kein Big Bang
- Vertical Slice: von UI bis Logik, komplett fertig
- Klare Reihenfolge der Implementierungsschritte

**Output:** `.workflow/03-plan.md`

---

## Phase 4: Implement

**Ziel:** Den Plan umsetzen – Schritt für Schritt.

- Nach `/clear` starten (frischer Kontext)
- Eine Funktion nach der anderen
- Kein Code ohne Erklärung

---

## Phase 5: Test

**Ziel:** Das Feature auf echtem Gerät prüfen.

- Auf iPhone testen
- Fehler dokumentieren
- Zurück zu Phase 4 wenn nötig

---

## Phase 6: Recap

**Ziel:** Verstehen was wir gebaut haben.

- Was haben wir implementiert?
- Welche Swift-Konzepte haben wir verwendet?
- Diagramm anfordern (optional)

> Diesen Schritt nicht skippen – hier lernst du am meisten.

---

## Phase 7: Refactor

**Ziel:** Code sauber machen, ohne das Verhalten zu ändern.

- Kleinste sinnvolle Schritte
- Jeden Refactor verstehen bevor du ihn machst
- Tests (falls vorhanden) laufen lassen

---

## Phase 8: Commit + Aufräumen

**Ziel:** Sauberer Abschluss des Features.

- `git add` + `git commit` mit aussagekräftiger Nachricht
- `.workflow/` Dateien löschen
- Bereit für das nächste Feature

---

## 5 Goldene Regeln

1. **`/clear` zwischen den Phasen** – frischer Kontext verhindert Verwechslungen
2. **Kontext unter 100k halten** – bei langen Sessions neu starten
3. **Vertical Slicing** – eine Sache komplett fertig, dann die nächste
4. **`.workflow/` am Ende löschen** – kein veralteter Kontext
5. **Recap nicht skippen** – du lernst dabei am meisten
