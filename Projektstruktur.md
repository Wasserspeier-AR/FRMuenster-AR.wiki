Das Projekt folgt der Struktur eines klassischen Vite-Projekts.

```sh
.
├── .master          # Originale (unoptimierte) Master-Dateien
│   ├── assets
│   │   ├── content
│   │   └── logos
│   ├── markers      # Marker-Fotos, die für die Target-Dateien verwendet wurden
│   └── models       # Originale 3D-Dateien
├── app.html
├── impressum.html
├── index.html
├── LICENSE
├── LICENSE-assets
├── NOTICE.md
├── README.md
├── README-en.md
├── public                           
│   ├── models      # 3D-Modelle
│   ├── targets
│   │   ├── 0-17_1mpt.mind      # Target-Datei (1 Marker pro Target)
│   │   └── 0-17_2mpt.mind      # Target-Datei (2 Marker pro Target)
│   └── Wasserspeier_Karte.pdf
├── src
│   ├── app
│   │   ├── config.toml      # Allgemeine Konfiguration
│   │   ├── targetlist.toml  # Konfiguration der Targets
│   │   ├── config.js        # Konfigurationsverarbeitung
│   │   ├── controls.js      # Control- und Pause-Logik
│   │   ├── gestures.js      # Gesture-Controls
│   │   ├── main.js
│   │   ├── map.js           # Leaflet-Karte
│   │   ├── scene.js         # Szenenaufbau
│   │   ├── ui.js            # Interface-Orchestration
│   │   └── style.css
│   ├── assets
│   │   ├── content
│   │   ├── logos
│   │   └── manual
│   ├── i18n.js      # Übersetzungsskript
│   ├── locales
│   │   ├── de.json  # Deutsche Übersetzung
│   │   └── en.json  # Englische Übersetzung
│   ├── main.js
│   └── style.css
└── vite.config.js
```