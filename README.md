# John Company 2E – Spielführer (PWA)

Vollständiger, offline-fähiger Regelbegleiter für **John Company Second Edition** als Progressive Web App.

## 📱 Features

- **Vollständiger Spielführer** – alle 9 Phasen Schritt für Schritt
- **Offline-Betrieb** – nach der ersten Ladung kein Internet mehr nötig (echter PWA-Service-Worker)
- **iOS & Android Homescreen** – als App installierbar
- **Dunkelmodus** 🌙/☀️ – Einstellung wird gespeichert
- **Swipe-Gesten** – links/rechts wischen navigiert zwischen Schritten
- **Indien-Ereignis-Assistent** – interaktiver Schritt-für-Schritt-Guide für Phase VII
- **Setup-Guide** – Szenarien erklärt, Aufbau-Checklisten
- **Schnellreferenz** – Erfolgstest, Verhandlungen, Schlusswertung jederzeit abrufbar
- **Querverweise** – interaktive Akkordeons für verwandte Regeln
- **Errata eingearbeitet** – alle offiziellen Korrekturen mit Badge markiert
- **Session-Wiederherstellung** – beim erneuten Öffnen an der letzten Stelle weiterarbeiten

## 📂 Dateien für GitHub Pages

| Datei | Beschreibung |
|-------|--------------|
| `index.html` | Die komplette App (Single File) |
| `manifest.json` | PWA-Manifest (Icons, Name, Farben) |
| `sw.js` | Service Worker für Offline-Betrieb |
| `icon.png` | App-Icon 180×180 (iOS Touch Icon) |
| `icon-192.png` | App-Icon 192×192 (Android/Chrome) |
| `icon-512.png` | App-Icon 512×512 (Splash Screen) |

## 🚀 Deployment auf GitHub Pages

1. Neues Repository auf GitHub erstellen
2. Alle 6 Dateien in den **root-Ordner** des Repositories hochladen
3. In den Repository-Einstellungen: **Settings → Pages → Source: main branch / root**
4. Nach ca. 1–2 Minuten ist die App unter `https://DEINNAME.github.io/REPONAME/` erreichbar
5. Auf dem iPhone: Safari öffnen → Teilen-Menü → **„Zum Home-Bildschirm"** → App erscheint wie eine native App

## 🔧 Einmalige Erstinstallation (iOS)

1. URL in **Safari** öffnen (kein Chrome/Firefox – nur Safari unterstützt PWA-Installation auf iOS)
2. Teilen-Symbol (□↑) antippen
3. **„Zum Home-Bildschirm hinzufügen"** wählen
4. Die App erscheint mit dem Anker-Icon auf dem Homescreen
5. Beim nächsten Start läuft alles offline

## ✅ Was wurde verbessert (diese Version)

### PWA / Offline
- ✅ `manifest.json` mit korrekten Icons, Name, Farben, Orientation
- ✅ `sw.js` Service Worker mit Cache-First-Strategie + Stale-While-Revalidate
- ✅ `<link rel="manifest">` und `theme-color` Meta-Tag in index.html
- ✅ Update-Banner wenn neuer Service Worker verfügbar
- ✅ Automatischer Reload nach SW-Aktivierung

### Aufzählungen & Struktur (Punkt 5)
- ✅ Ruhestand: Reihenfolgeregeln als strukturierte Liste
- ✅ Prestige-Karten: Kartentypen ausführlicher erklärt mit allen Details
- ✅ Parlament: Abstimmungsregeln als strukturierte Liste statt Fließtext
- ✅ Ergebnis der Abstimmung als Bullet-Liste statt Infoboxen

### Errata (Punkt 6)
- ✅ PM-Abstimmung beim Deregulierungsgesetz: Hinweis mit ERRATA-Badge prominent
- ✅ Regionsverlust: Hinweis zu Auftragsschließung je Ereignistyp (ERRATA-Badge)
- ✅ Alle bereits eingearbeiteten Errata bleiben erhalten

### Querverweise (Punkt 9)
- ✅ Vorsitz: Akkordeon „Schulden & Vermögen" mit Links zu Phase VI
- ✅ Parlament: Akkordeon „Querverweise – verwandte Mechanismen"
- ✅ Regionsverlust: Errata-Hinweis direkt im Regel-Querverweis-Box

## 🎮 Szenarien

| Szenario | Spieler | Toggles |
|----------|---------|---------|
| 1710 (Einsteiger) | 2–6 | alle aus |
| 1758 (Mittel) | 2–6 | je nach Verlauf |
| 1813 (Fortgeschrittene) | 5–6 | Deregulierung AN |
| Lang 1710 | 2–6 | Deregulierung AN |

## 📖 Lizenz

Das Spiel John Company Second Edition ist © Cole Wehrle / Wehrlegig Games.  
Diese App ist ein inoffizieller Regelbegleiter für den privaten Gebrauch.

## 🍎 Überarbeitung nach Apple HIG / WWDC (Version 3)

- **Vollbild auf dem iPhone:** Status-Leiste `black-translucent`, Safe Areas (Notch, Home-Indikator) für Kopfleiste, Tab-Leiste, Sheets und Startbildschirm
- **Typografie:** SF (System) für Bedienelemente, New York (`ui-serif`) für Überschriften; **Dynamic Type** über `-apple-system-body`; keine Texte unter 11 pt
- **Navigation:** Tab-Leiste mit SF-Symbol-ähnlichen Linien-Icons statt Emojis, 49 pt hoch, Material-Blur; Zurück/Weiter am Kartenende; schwebender Button entfernt (Phasen-Sprung in der Kopfleiste)
- **Bedienung:** alle Tipp-Ziele ≥ 44 pt, gefüllte Buttons in Satzschreibweise, Sheets mit Griff und Wischen zum Schließen, Kantenwischen (System-Geste) löst keine Navigation aus
- **Erscheinungsbild:** „Automatisch / Hell / Dunkel“ – folgt standardmäßig dem iPhone
- **Barrierefreiheit:** Rollen/ARIA für Tabs und Akkordeons, Fokusring, `prefers-reduced-motion`
- **PWA:** App-Icons (180/192/512 px) wurden ergänzt, Manifest mit `id`/`scope`, Service Worker v3 (HTML netzwerk-zuerst, Assets cache-zuerst)
- **Fehlerbehebung:** Der Phasen-Sprung-Button war außerhalb des Spielführers sichtbar – jetzt korrekt ausgeblendet

### Version 3.1
- Original-Icons (Cover-Motiv) eingebunden und auf 180/192/512 px skaliert; Akzentfarben an Cover-Rot und Gold angepasst
- iOS-Startbildschirme (`splash/`, 11 iPhone-Größen) – bitte den Ordner mit hochladen
- Abgleich mit dem Regelheft (Aug. 2023): Erfolgstest-Referenz korrigiert (Ermattung wirkt nur beim Personalabbau), Erfolgschancen, Dividendenkosten und Drei-Sturm-Regel ergänzt

### Version 3.2 – Abgleich mit Regelheft und Errata (21.08.2023)
Korrigiert bzw. ergänzt: Ehegatten-Rabatte, Prestige-Karten (nehmen oder abwerfen), Vorsitzwahl (3 von 5 Anteilen), Schuldenaufnahme, Kommandanten-Ernennung, Handel treiben, Einsatz (Stärke der Region, Zielwahl, Beuteverteilung), Gouverneur/General-Gouverneur, Parlament (Abstimmungsablauf, Politikwahl, Ablehnung), Schlusswertung (Macht-Belohnung inkl. Machtleiste und Gleichstandsregeln), Firmen (Bankett-Strategie, Übernahme, Anrüchige Firmen), Einheimische Krisen (Rebellion/Invasion, Reiche, Imperiale Ambition), Kettenreaktion/Schreiberverlust, Phase III in Runde 1.

### Version 3.3
- Sturmwürfel: bis zu **4 Ereignisse** wählbar (Zahl auf dem Würfel 1–4)
- **📜 Historischer Hintergrund** bei jedem Spielführer-Schritt und jedem Ereignis in Indien (ausklappbar); in den Einstellungen unter „Anzeige“ ein-/ausschaltbar

### Version 3.4
- Neue Referenz-Tabs **🧭 Aufbau** (Aufbau 1–13, Familien-Aufbaukarten, Szenarien, Draft-Variante, Cash Flow, begrenzte Materialien, Firmen-Urkunde) und **🤖 Solo & 2er** (Krone, Knopf, Schwierigkeit, KI-Karten, Gefallen). Das Handbuch der Krone selbst ist nicht enthalten.
- **iPad/Tablet:** seitliche Navigation (ab 768 px), größere Schrift, zentrierte Lesespalte
- Farbgestaltung an das Cover angepasst (Karmesin, Gold, Pergament; Dunkelmodus mit Gold-Akzent)
- Fehler behoben: Literatur-Tab lag außerhalb der Referenz; dunkle Karten im hellen Modus; Akkordeon-Pfeile; Würfeltabelle
