## Allgemeine Anmerkung

MindAR verwendet eine monolithische `.mind` Target-Datei. Die Bilder werden mit dem [MindAR Image Targets Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile) kompiliert. Die Bilder werden in der hochgelandenen Reihenfolge abgespeichert und werden auch nur in dieser Reihenfolge abrufbar (0-indiziert, also `0, 1, 2, 3, ...`). 

Der Compiler trainiert dann auf verschieden skalierten Versionen der Bilder. Eine Möglichkeit, das zu beeinflussen gibt es nicht.
Im Laufe der Entwicklung haben wir festgestellt, dass es MindAR manchmal schwer fällt, ein Target zu finden und zu erfassen. Gründe können sein, die generelle Untauglichkeit der Fläche, Wetter (Licht) beim Scannen oder Kameramodell.

Um dem entgegenzuwirken, verwenden wir mehrere Marker-Bilder für ein Target. Das Target hat also mehrere Möglichkeiten erkannt zu werden.
Bei solchen Multitargets müssen Varianten beim Kompilieren zusammen gruppiert eingefügt werden. Platzhalter (`blank.png`) müssen dann ebenfalls in Gruppen der selben Menge eingefügt werden.

> Die Gesamtmenge der hochgeladenen Bilder entspricht $t \times m$, mit $t$= Menge der Targets und $m$ = Menge der Marker pro Target.
>
> Also: **1MpT** → $18 \times 1 = 18$; **2MpT** → $18 \times 2 = 36$; **3MpT** → $18 \times 3 = 54$, ...

> [!IMPORTANT]
> Die Reihenfolge der Targets ist arbiträr, muss aber mit der Reihenfolge in `targetlist.toml` (siehe [[Konfiguration]]) übereinstimmen.

## Hinzufügen

### Markerfoto(s) aufnehmen

- 1x aus der Nähe, ca. 1m Entfernung
- 1x aus der Ferne, ca 2-3m Entfernung (nur bei 2 Markern pro Target)
- Speichere das originale Foto unter `.master/markers/` als Master-Datei

### Target-Datei kompilieren

1. Öffne den [MindAR Image Targets Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile).
2. Navigiere im Projekt zu `.master/markers/`
3. Ziehe **einzeln** die Master-Dateien **in Reihenfolge** in das Upload-Feld. Wenn (noch) kein Markerbild existiert, verwende `blank.png` als Platzhalter. Beachte die [Hinweise](#Allgemeine-Anmerkungen). 
4. Klicke auf `Start` zum Kompilieren
5. Überprüfe für jedes Bild, dass spätestens auf höheren Skalen Features gefunden wurden (rote Kreise vorhanden sind). Je mehr, desto besser.
6. Stimmt das Ergebnis, downloade die Datei und speichere sie unter `public/targets/`.

### Content-Foto(s) bearbeiten

1. Speichere das originale Foto unter `.master/markers` als Master-Datei
2. Gehe in ein beliebiges Bildbearbeitungsprogramm und importiere das Master-Foto
3. Schneide das Foto so zu, dass es **max. 1600x1600 Pixel** groß ist
4. Exportiere als: **JPEG (`.jpg`)** und **AVIF (`.avif`)**
5. Speichere beide Versionen unter `src/assets/markers`

### Modell hinzufügen / bearbeiten

Siehe [[3D‐Modelle]].

### Konfiguration anpassen

> `src/app/`

Für Näheres siehe [[Konfiguration]].

1. Aktualisiere ggf. `config.toml`
2. Ergänze oder bearbeite den entsprechenden Eintrag in `targetlist.toml`

## Bearbeiten

Siehe entsprechende Schritte in [Hinzufügen](#Hinzufügen).