Die App-spezifischen Konfigurationsdateien befinden sich unter

> `src/app/`

Sie sind im [TOML](https://toml.io/en/#:~:text=Quick%20Tour)-Format.

## Allgemeine Konfiguration

> `config.toml`

```toml
# Allgemeine Target-Einstellungen
[targets]
file = "targets/0-17_2mpt.mind"  # Target-Datei für MindAR. In diesem Fall Targets 0-17 á 2 Marker -> 18*2=36 Targets
markers_per_target = 2           # Muss `file` entsprechen
scales = [1, 0.7]                # Skalen für die verschiedenen Marker-Bilder*

# MindAR-Einstellungen siehe https://hiukim.github.io/mind-ar-js-doc/quick-start/tracking-config
[scene]
filter_minCF = 0.001
filter_beta = 1000
warmup_tolerance = 5

# Einstellungen für nachträgliches AR-Smoothing
[smoothing]
enabled = true  # true / false
rate_min = 2    # Bewegung, wenn Kamera fast still. Niedriger ist ruhiger
rate_max = 60   # Bewegung bei starker Kameraschwankung -> Schwenk

# Karteneinstellungen
[map]
center = [47.995437, 7.85285]                                   # Kartenzentrum in Koordinaten
pan_bounds = [[47.993437, 7.84985], [47.997437, 7.85585]]       # Kartenränder in Koordinaten
outline_bounds = [[47.995067, 7.851915], [47.99606, 7.853915]]  # Grundriss-Overlay-Ränder in Koordinaten
zoom = { initial = 18, min = 18, max = 20 }                     # Zoom-Daten
basemap = "..."          # Link der benutzten Leaflet-Basemap
attribution = "..."      # Attribution für `basemap`
osm_basemap = "..."      # Link der OpenStreetmap Basemap (wird bei der lokalen Entwicklung verwendet, um Tile-Requests zu reduzieren)
osm_attribution = "..."  # Attribution für `osm_basemap`
```

*Siehe [[Targets]]

## Konfiguration der einzelnen Targets

> `targetlist.toml`

> [!IMPORTANT]
> Die Reihenfolge der Targets ist wichtig. Bei Hinzufügen neuer Targets, füge diese unten an.

```toml
[[target]]
model = "00_unicorn.glb"           # Name des 3D-Modells
content_image = "00_Einhorn.avif"  # Name des Bildes im Info-Popup
coordinates = [47.99538, 7.85242]  # Koordinaten des Wasserspeiers auf der Karte
enabled = true                     # Ob das Target erreichbar ist. Wenn nicht, setze auf `false`.

[[target]]
# ...
```