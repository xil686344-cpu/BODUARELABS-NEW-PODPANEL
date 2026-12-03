[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ PodPanel

![PodPanel: PodPanel: episodios dentro, resumen-palabras-capitulos fuera](docs/screenshot-podpanel-es.png)

![Demo PodPanel: graba, transcripción y capítulos, panel, busca — paso a paso](docs/demo-podpanel-es.gif)

Web app, tu **panel de resumen para pódcasts locales**: importa audio, dicta o pega la transcripción, obtén resumen automático, palabras clave, capítulos, exportación SRT/VTT, búsqueda de texto y estadísticas. Todo queda en tu dispositivo (localStorage). Funciona en **Mac, PC, iOS y Android** — cualquier navegador moderno, instalable como app. ★ BoduareLabs ©.

## Funciones

- 🎙 Episodios: importa audio (re-enlaza para escuchar), grabación en vivo, dictado del navegador o pega texto
- ✨ Resumen automático (extractivo, sin conexión), palabras clave, capítulos de cada transcripción
- 📄 Exporta en un clic: SRT, VTT, Markdown
- 🔍 Búsqueda de texto en títulos y transcripciones, con contexto
- 📊 Panel: conteos, minutos, gráfico por mes, palabras top
- 🌐 5 idiomas en la app (IT/EN/ES/FR/DE), cero dependencias, sin conexión

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-PodPanel.git
cd BoduareLabs-PodPanel
```

1. Abre `index.html` en un navegador (o `python3 server.py` y http://localhost:8080).
2. En iPhone/Android: Compartir → Añadir a inicio para la app instalable.
3. Añade un episodio (+ Nuevo): adjunta audio, dicta o pega la transcripción, guarda.

## Privacidad

Todo queda en tu dispositivo (localStorage). El dictado usa el reconocimiento de voz integrado del navegador donde esté disponible. La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
