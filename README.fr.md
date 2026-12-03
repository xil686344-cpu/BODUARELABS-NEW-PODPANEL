[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ PodPanel

![PodPanel: PodPanel : épisodes dedans, résumés-mots-chapitres dehors](docs/screenshot-podpanel-fr.png)

![Démo PodPanel : enregistrez, transcription et chapitres, tableau, cherchez — pas à pas](docs/demo-podpanel-fr.gif)

Web app, ton **panneau récapitulatif pour podcasts locaux** : importe l’audio, dicte ou colle la transcription, obtiens résumé auto, mots-clés, chapitres, export SRT/VTT, recherche plein texte et stats. Tout reste sur ton appareil (localStorage). Tourne sur **Mac, PC, iOS et Android** — tout navigateur moderne, installable comme app. ★ BoduareLabs ©.

## Fonctionnalités

- 🎙 Épisodes : importe l’audio (re-lie pour réécouter), enregistrement live, dictée navigateur ou colle le texte
- ✨ Résumé auto (extractif, hors-ligne), mots-clés, chapitres de chaque transcription
- 📄 Export en un clic : SRT, VTT, Markdown
- 🔍 Recherche plein texte dans titres et transcriptions, avec contexte
- 📊 Tableau : compteurs, minutes, graphique par mois, mots top
- 🌐 5 langues dans l’app (IT/EN/ES/FR/DE), zéro dépendance, hors-ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-PodPanel.git
cd BoduareLabs-PodPanel
```

1. Ouvre `index.html` dans un navigateur (ou `python3 server.py` puis http://localhost:8080).
2. Sur iPhone/Android : Partager → Ajouter à l’écran d’accueil pour l’app installable.
3. Ajoute un épisode (+ Nouveau) : joins l’audio, dicte ou colle la transcription, enregistre.

## Confidentialité

Tout reste sur ton appareil (localStorage). La dictée utilise la reconnaissance vocale intégrée du navigateur quand disponible. La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
