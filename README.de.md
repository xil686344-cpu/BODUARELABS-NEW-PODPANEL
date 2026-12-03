[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ PodPanel

![PodPanel: PodPanel: Episoden rein, Zusammenfassung-Wörter-Kapitel raus](docs/screenshot-podpanel-de.png)

![PodPanel-Demo: aufnehmen, Transkript und Kapitel, Übersicht, suchen — Schritt für Schritt](docs/demo-podpanel-de.gif)

Web-App, dein **Zusammenfassungs-Panel für lokale Podcasts**: Audio importieren, Transkript diktieren oder einfügen, automatische Zusammenfassung, Schlüsselwörter, Kapitel, SRT/VTT-Export, Volltextsuche und Statistik. Alles bleibt auf deinem Gerät (localStorage). Läuft auf **Mac, PC, iOS und Android** — jeder moderne Browser, installierbar als App. ★ BoduareLabs ©.

## Funktionen

- 🎙 Episoden: Audio importieren (erneut verknüpfen zum Anhören), Live-Aufnahme, Browser-Diktat oder Text einfügen
- ✨ Automatische Zusammenfassung (extraktiv, offline), Schlüsselwörter, Kapitel aus jedem Transkript
- 📄 Export per Klick: SRT, VTT, Markdown
- 🔍 Volltextsuche in Titeln und Transkripten, mit Kontext
- 📊 Übersicht: Anzahlen, Minuten, Diagramm pro Monat, Top-Wörter
- 🌐 5 Sprachen in der App (IT/EN/ES/FR/DE), null Abhängigkeiten, offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-PodPanel.git
cd BoduareLabs-PodPanel
```

1. `index.html` in einem Browser öffnen (oder `python3 server.py`, dann http://localhost:8080).
2. Auf iPhone/Android: Teilen → Zum Home-Bildschirm für die installierbare App.
3. Episode hinzufügen (+ Neu): Audio anhängen, diktieren oder Transkript einfügen, speichern.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Das Diktat nutzt die eingebaute Spracherkennung des Browsers, wo verfügbar. Interne Docs sind auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
