# SimpleBreath – Plan 1: UI Foundation

> **Hinweis:** Du tippst den Code selbst in Xcode. Claude erklärt jeden Schritt.
> Nach jedem Task: `⌘B` (Build) um Fehler zu prüfen, `⌘R` um auf dem Simulator zu sehen.

**Goal:** Zwei funktionierende Screens (Hauptscreen + Einstellungen) mit Navigation und gespeicherten Einstellungen.

**Architecture:** Drei Schichten – Theme (Farben/Schrift), Settings (Datenspeicherung), Views (UI). Jede Datei hat genau eine Aufgabe.

**Tech Stack:** SwiftUI, AppStorage (UserDefaults-Wrapper von Apple), SF Pro (iOS Systemschrift)

---

## Dateien die wir erstellen

| Datei | Aufgabe |
|-------|---------|
| `Theme.swift` | Farben als benannte Konstanten |
| `BreathSettings.swift` | Einstellungen speichern und laden |
| `MainView.swift` | Hauptscreen (App-Name + Start-Button + Zahnrad) |
| `SettingsView.swift` | Einstellungen-Screen |
| `breath_appApp.swift` | Startpunkt der App (wird angepasst) |
| `ContentView.swift` | Wird gelöscht (Xcode-Standard, brauchen wir nicht) |

Alle Dateien kommen in denselben Ordner wie die bestehende `ContentView.swift`.

---

## Task 1: Theme.swift – Farben definieren

**Warum:** Statt überall `Color(red: 240/255, ...)` zu schreiben, geben wir den Farben Namen. So änderst du eine Farbe an einer Stelle und sie ändert sich überall.

**Datei:** `breath_app/breath_app/breath_app/Theme.swift` (neu erstellen)

- [ ] **Schritt 1: Neue Swift-Datei erstellen**

  In Xcode: Rechtsklick auf den `breath_app`-Ordner im Navigator → **New File** → **Swift File** → Name: `Theme`

- [ ] **Schritt 2: Code eintippen**

```swift
import SwiftUI

// All design tokens in one place — change here, changes everywhere.
enum Theme {
    static let background = Color(red: 0, green: 0, blue: 0)
    static let surface = Color(red: 26/255, green: 26/255, blue: 26/255)
    static let accent = Color(red: 240/255, green: 192/255, blue: 0/255)
    static let textPrimary = Color.white
    static let textSecondary = Color.white.opacity(0.7)
    static let textTertiary = Color.white.opacity(0.38)
}
```

  **Was jede Zeile bedeutet:**
  - `enum Theme` – ein Container für Konstanten. Wir benutzen `enum` statt `struct` damit man kein Objekt davon erstellen kann.
  - `static let` – die Konstante gehört zu `Theme` selbst, nicht zu einer Instanz.
  - `Color(red:green:blue:)` – SwiftUI-Farbe aus RGB-Werten (0–1, nicht 0–255).

- [ ] **Schritt 3: Bauen**

  `⌘B` → keine Fehler erwartet.

- [ ] **Schritt 4: Commit**

  Im Terminal (im Projektordner):
  ```bash
  git add breath_app/breath_app/breath_app/Theme.swift
  git commit -m "feat: add design system Theme"
  ```

---

## Task 2: BreathSettings.swift – Einstellungen speichern

**Warum:** Die App soll sich erinnern was der Nutzer eingestellt hat. `@AppStorage` ist Apples einfacher Weg, kleine Werte dauerhaft zu speichern – ohne Datenbank, ohne extra Code.

**Datei:** `breath_app/breath_app/breath_app/BreathSettings.swift` (neu erstellen)

- [ ] **Schritt 1: Neue Swift-Datei erstellen**

  Rechtsklick → **New File** → **Swift File** → Name: `BreathSettings`

- [ ] **Schritt 2: Code eintippen**

```swift
import SwiftUI

// Stores and loads all user-configurable values using UserDefaults.
class BreathSettings: ObservableObject {
    @AppStorage("duration") var duration: Double = 5.0
    @AppStorage("vibrationOn") var vibrationOn: Bool = true
    @AppStorage("inhaleSeconds") var inhaleSeconds: Double = 4.0
    @AppStorage("exhaleSeconds") var exhaleSeconds: Double = 6.0
}
```

  **Was jede Zeile bedeutet:**
  - `class BreathSettings: ObservableObject` – ein Objekt das SwiftUI benachrichtigt wenn sich ein Wert ändert.
  - `@AppStorage("duration")` – speichert den Wert automatisch unter dem Schlüssel "duration" in UserDefaults. Beim nächsten App-Start ist er noch da.
  - `var duration: Double = 5.0` – Standardwert beim ersten Start (bevor der Nutzer etwas geändert hat).

- [ ] **Schritt 3: Bauen**

  `⌘B` → keine Fehler erwartet.

- [ ] **Schritt 4: Commit**

  ```bash
  git add breath_app/breath_app/breath_app/BreathSettings.swift
  git commit -m "feat: add BreathSettings with AppStorage persistence"
  ```

---

## Task 3: MainView.swift – Hauptscreen

**Warum:** Der erste Screen den der Nutzer sieht. Schwarz, App-Name oben, goldener Start-Button in der Mitte, Zahnrad oben rechts.

**Datei:** `breath_app/breath_app/breath_app/MainView.swift` (neu erstellen)

- [ ] **Schritt 1: Neue Swift-Datei erstellen**

  Rechtsklick → **New File** → **Swift File** → Name: `MainView`

- [ ] **Schritt 2: Code eintippen**

```swift
import SwiftUI

struct MainView: View {
    @StateObject private var settings = BreathSettings()
    @State private var showSettings = false

    var body: some View {
        ZStack {
            // Black background behind everything
            Theme.background.ignoresSafeArea()

            // App title + start button in center
            VStack(spacing: 48) {
                Text("Simple Breath")
                    .font(.system(size: 32, weight: .thin))
                    .foregroundColor(Theme.textPrimary)

                Button(action: {
                    // Phase 2: start breath session here
                }) {
                    Text("Start")
                        .font(.system(size: 20, weight: .regular))
                        .foregroundColor(.black)
                        .frame(width: 160, height: 56)
                        .background(Theme.accent)
                        .clipShape(Capsule())
                }
            }

            // Gear icon pinned to top-right corner
            VStack {
                HStack {
                    Spacer()
                    Button(action: { showSettings = true }) {
                        Image(systemName: "gearshape")
                            .font(.system(size: 22))
                            .foregroundColor(Theme.textSecondary)
                            .padding(20)
                    }
                }
                Spacer()
            }
        }
        .sheet(isPresented: $showSettings) {
            SettingsView(settings: settings)
        }
    }
}

#Preview {
    MainView()
}
```

  **Was die wichtigsten Teile bedeuten:**
  - `@StateObject` – erstellt `BreathSettings` einmal und behält es am Leben solange dieser Screen existiert.
  - `@State private var showSettings` – ein Bool der steuert ob das Einstellungs-Sheet geöffnet ist.
  - `ZStack` – stapelt Views übereinander (Hintergrund → Mitte → Zahnrad oben).
  - `.sheet(isPresented: $showSettings)` – öffnet einen Screen von unten wenn `showSettings` true wird.
  - `$showSettings` – das `$`-Zeichen bedeutet: ich gebe nicht den Wert weiter, sondern eine Verbindung zu ihm (Binding).

- [ ] **Schritt 3: Bauen**

  `⌘B` → Xcode zeigt einen Fehler weil `SettingsView` noch nicht existiert. Das ist normal – kommt im nächsten Task.

- [ ] **Schritt 4: Commit** (nach Task 4, wenn es baut)

  Noch warten.

---

## Task 4: SettingsView.swift – Einstellungen-Screen

**Warum:** Der Screen mit den Schiebereglern. Er bekommt das `BreathSettings`-Objekt übergeben und zeigt/ändert dessen Werte.

**Datei:** `breath_app/breath_app/breath_app/SettingsView.swift` (neu erstellen)

- [ ] **Schritt 1: Neue Swift-Datei erstellen**

  Rechtsklick → **New File** → **Swift File** → Name: `SettingsView`

- [ ] **Schritt 2: Code eintippen**

```swift
import SwiftUI

struct SettingsView: View {
    @ObservedObject var settings: BreathSettings
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        ZStack {
            Theme.background.ignoresSafeArea()

            VStack(alignment: .leading, spacing: 40) {

                // Header row: title + close button
                HStack {
                    Text("Einstellungen")
                        .font(.system(size: 24, weight: .thin))
                        .foregroundColor(Theme.textPrimary)
                    Spacer()
                    Button(action: { dismiss() }) {
                        Image(systemName: "xmark")
                            .foregroundColor(Theme.textSecondary)
                            .padding(8)
                    }
                }
                .padding(.top, 8)

                // Duration slider
                VStack(alignment: .leading, spacing: 8) {
                    Text("Dauer: \(Int(settings.duration)) Minuten")
                        .font(.system(size: 16))
                        .foregroundColor(Theme.textPrimary)
                    Slider(value: $settings.duration, in: 1...15, step: 1)
                        .tint(Theme.accent)
                }

                // Vibration toggle
                HStack {
                    Text("Vibration")
                        .font(.system(size: 16))
                        .foregroundColor(Theme.textPrimary)
                    Spacer()
                    Toggle("", isOn: $settings.vibrationOn)
                        .tint(Theme.accent)
                }

                // Inhale slider
                VStack(alignment: .leading, spacing: 8) {
                    Text("Einatmen: \(Int(settings.inhaleSeconds)) Sekunden")
                        .font(.system(size: 16))
                        .foregroundColor(Theme.textPrimary)
                    Slider(value: $settings.inhaleSeconds, in: 2...8, step: 1)
                        .tint(Theme.accent)
                }

                // Exhale slider
                VStack(alignment: .leading, spacing: 8) {
                    Text("Ausatmen: \(Int(settings.exhaleSeconds)) Sekunden")
                        .font(.system(size: 16))
                        .foregroundColor(Theme.textPrimary)
                    Slider(value: $settings.exhaleSeconds, in: 2...12, step: 1)
                        .tint(Theme.accent)
                }

                Spacer()
            }
            .padding(.horizontal, 24)
        }
    }
}

#Preview {
    SettingsView(settings: BreathSettings())
}
```

  **Was die wichtigsten Teile bedeuten:**
  - `@ObservedObject var settings` – dieses Objekt kommt von außen (von `MainView`). `@ObservedObject` bedeutet: ich beobachte es, ich besitze es nicht.
  - `@Environment(\.dismiss)` – Apples eingebauter Weg um ein Sheet zu schließen.
  - `Slider(value: $settings.duration, in: 1...15, step: 1)` – verbindet den Schieberegler direkt mit dem gespeicherten Wert. Bewegt der Nutzer den Regler → Wert ändert sich → wird sofort gespeichert.
  - `\(Int(settings.duration))` – String-Interpolation: zeigt den Wert im Text an. `Int()` schneidet die Nachkommastellen ab.

- [ ] **Schritt 3: Bauen**

  `⌘B` → jetzt sollte es fehlerfrei bauen.

- [ ] **Schritt 4: Commit**

  ```bash
  git add breath_app/breath_app/breath_app/MainView.swift
  git add breath_app/breath_app/breath_app/SettingsView.swift
  git commit -m "feat: add MainView and SettingsView"
  ```

---

## Task 5: App-Startpunkt anpassen + ContentView löschen

**Warum:** Xcode hat `ContentView` als Startpunkt gesetzt. Wir wollen `MainView`. Außerdem brauchen wir `ContentView` nicht mehr.

**Dateien:**
- Modify: `breath_app/breath_app/breath_app/breath_appApp.swift`
- Delete: `breath_app/breath_app/breath_app/ContentView.swift`

- [ ] **Schritt 1: breath_appApp.swift anpassen**

  Die Datei öffnen. Sie sieht so aus:
  ```swift
  import SwiftUI

  @main
  struct breath_appApp: App {
      var body: some Scene {
          WindowGroup {
              ContentView()   // ← das ändern wir
          }
      }
  }
  ```

  `ContentView()` ersetzen durch `MainView()`:

  ```swift
  import SwiftUI

  @main
  struct breath_appApp: App {
      var body: some Scene {
          WindowGroup {
              MainView()
          }
      }
  }
  ```

  **Was `@main` bedeutet:** Das ist der Einstiegspunkt der App – die eine Stelle wo iOS die App startet.

- [ ] **Schritt 2: ContentView.swift löschen**

  In Xcode: Rechtsklick auf `ContentView.swift` → **Delete** → **Move to Trash**

- [ ] **Schritt 3: Bauen und testen**

  `⌘B` → kein Fehler.
  `⌘R` → App startet im Simulator. Du siehst:
  - Schwarzen Hintergrund
  - "Simple Breath" oben
  - Goldenen Start-Button in der Mitte
  - Zahnrad-Icon oben rechts

  Zahnrad antippen → Einstellungen-Screen öffnet sich von unten.
  Regler bewegen → Werte ändern sich.
  X antippen → schließt sich wieder.

- [ ] **Schritt 4: Commit**

  ```bash
  git add breath_app/breath_app/breath_app/breath_appApp.swift
  git rm breath_app/breath_app/breath_app/ContentView.swift
  git commit -m "feat: wire MainView as app entry point, remove ContentView"
  ```

---

## Fertig – was du jetzt hast

- Zwei funktionierende Screens
- Navigation per Sheet (auf/zu)
- Einstellungen die beim nächsten App-Start noch da sind
- Sauberes Design-System (Farben an einem Ort)

**Nächster Schritt:** Plan 2 – Breath Session (Timer, animierter Kreis, Haptik)
