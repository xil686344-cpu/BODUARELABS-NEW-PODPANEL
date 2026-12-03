**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ PodPanel

![PodPanel: PodPanel: episodes in, summaries-keywords-chapters out](docs/screenshot-podpanel-en.png)

![PodPanel demo: record, transcript and chapters, dashboard, search — step by step](docs/demo-podpanel-en.gif)

Web app, your **summary dashboard for local podcasts**: import audio, dictate or paste the transcript, get automatic summary, keywords, chapters, SRT/VTT export, full-text search and stats. All data stays on your device (localStorage). Runs on **Mac, PC, iOS and Android** — any modern browser, installable as an app. ★ BoduareLabs ©.

## Features

- 🎙 Episodes: audio import (re-link to listen), live recording, browser dictation or paste text
- ✨ Automatic summary (extractive, offline), keywords, chapters from any transcript
- 📄 One-click export: SRT, VTT, Markdown
- 🔍 Full-text search across titles and transcripts with context
- 📊 Dashboard: episode counts, minutes, per-month chart, top keywords
- 🌐 5 languages in-app (IT/EN/ES/FR/DE), zero dependencies, works offline

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-PodPanel.git
cd BoduareLabs-PodPanel
```

1. Open `index.html` in any browser (or `python3 server.py` then http://localhost:8080).
2. On iPhone/Android: Share → Add to Home Screen for the installable app.
3. Add an episode (+ New): attach audio, dictate or paste the transcript, save.

## Privacy

Everything stays on your device (localStorage). Dictation uses your browser’s built-in speech recognition where available. Internal docs are in Italian.

## Monterey on Mac Pro 2013 (Trashcan): TIPS and WORKAROUNDS

Written for this Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-core Xeon, 64 GB RAM, dual AMD FirePro D500 — running macOS Monterey (12.x)**, the last official macOS for this machine. Catalina is still supported: below are extra notes for Monterey.

- **Browser**: on Monterey use up-to-date Chrome or Firefox (Safari 16 is fine for basics; mic and dictation work best on Chrome). Everything runs locally: open `index.html` or run `python3 server.py 808X`, then http://localhost:808X.
- **Microphone**: grant it to the browser in System Settings → Privacy & Security; dictation uses the browser's built-in voice.
- **Installable and offline**: on iPhone/Android Share → Add to Home; on Mac/PC it works as an offline page. No account, no cloud.
- **WORKAROUND ports**: if the port is busy change it (`python3 server.py 8085`) or quit the other app — the Trashcan Pack uses 8081–8098.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
