[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ PodPanel

![PodPanel: PodPanel: episodi dentro, riassunti-parole-capitoli fuori](docs/screenshot-podpanel-it.png)

![Demo PodPanel: registra, trascrizione e capitoli, cruscotto, cerca — passo passo](docs/demo-podpanel-it.gif)

Web app, **pannello riassuntivo per i tuoi podcast locali**: importa audio, detta o incolla la trascrizione, ottieni riassunto automatico, parole chiave, capitoli, export SRT/VTT, ricerca full-text e statistiche. Tutti i dati restano sul tuo dispositivo (localStorage). Gira su **Mac, PC, iOS e Android** — qualsiasi browser moderno, installabile come app. ★ BoduareLabs ©.

## Funzioni

- 🎙 Episodi: import audio (ri-collega per riascoltare), registrazione live, dettatura browser o incolla testo
- ✨ Riassunto automatico (estrattivo, offline), parole chiave, capitoli da ogni trascrizione
- 📄 Export one-click: SRT, VTT, Markdown
- 🔍 Ricerca full-text in titoli e trascrizioni, con contesto
- 📊 Cruscotto: conteggi, minuti, grafico per mese, parole top
- 🌐 5 lingue in-app (IT/EN/ES/FR/DE), zero dipendenze, funziona offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-PodPanel.git
cd BoduareLabs-PodPanel
```

1. Apri `index.html` in un browser (oppure `python3 server.py` poi http://localhost:8080).
2. Su iPhone/Android: Condividi → Aggiungi a Home per l’app installabile.
3. Aggiungi un episodio (+ Nuovo): allega audio, detta o incolla la trascrizione, salva.

## Privacy

Tutto resta sul tuo dispositivo (localStorage). La dettatura usa il riconoscimento vocale integrato del browser dove disponibile.

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
