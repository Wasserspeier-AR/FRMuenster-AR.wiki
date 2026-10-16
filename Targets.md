## Allgemeine Anmerkung

MindAR verwendet eine monolithische `.mind` Target-Datei. Die Bilder werden mit dem [MindAR Image Targets Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile) kompiliert und werden in der hochgelandenen Reihenfolge abgespeichert. Sie sind in kompilierter Form nur in dieser Reihenfolge abrufbar (0-indiziert, also `0, 1, 2, 3, ...`). 

Der Compiler trainiert dann auf verschieden skalierten Versionen der Bilder. Eine Möglichkeit, das zu beeinflussen gibt es nicht.
Im Laufe der Entwicklung haben wir festgestellt, dass es MindAR manchmal schwer fällt, ein Target zu finden und zu erfassen. Gründe können sein, die generelle Untauglichkeit der Fläche, Wetterverhältnisse beim Scannen oder Kameramodell.

Um dem entgegenzuwirken, verwenden wir mehrere Marker-Bilder für ein Target. Das Target hat also mehrere Möglichkeiten erkannt zu werden.
Bei solchen Multi-Targets müssen Varianten beim Kompilieren zusammen gruppiert eingefügt werden. Platzhalter (`blank.png`) müssen dann ebenfalls in Gruppen der selben Menge eingefügt werden.

> Die Gesamtmenge der hochgeladenen Bilder entspricht $t \times m$, mit $t$= Menge der Targets und $m$ = Menge der Marker pro Target.
>
> Also: **1MpT** → $18 \times 1 = 18$; **2MpT** → $18 \times 2 = 36$; **3MpT** → $18 \times 3 = 54$, ...

> [!IMPORTANT]
> Die Reihenfolge der Targets ist arbiträr, muss aber mit der Reihenfolge in `targetlist.toml` (siehe [[Konfiguration]]) übereinstimmen.

## Hinzufügen

### Markerfoto(s) aufnehmen

- 1x aus der Nähe, ca. 1m Entfernung
- 1x aus der Ferne, ca 2-3m Entfernung (nur bei 2 Markern pro Target)
- Speichere das Foto unter `.master/markers/` als Master-Datei

### Target-Datei kompilieren

1. Öffne den [MindAR Image Targets Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile).
2. Navigiere im Projekt zu `.master/markers/`
3. Ziehe **einzeln** die Master-Dateien **in Reihenfolge** in das Upload-Feld. Wenn (noch) kein Markerbild existiert, verwende `blank.png` als Platzhalter. Beachte die [Hinweise](#Allgemeine-Anmerkungen). 
4. Klicke auf `Start` zum Kompilieren
5. Überprüfe für jedes Bild, dass spätestens auf höheren Skalen Features gefunden wurden (rote Kreise vorhanden sind). Je mehr, desto besser.
6. Stimmt das Ergebnis, downloade die Datei und speichere sie unter `public/targets/`.

---

<img height="600" alt="In diesem Beispiel kompilieren wir die Multi-Marker-Datei `0-17_2mpt.mind`." src="https://github.com/user-attachments/assets/4c1554d6-a794-437d-9bd0-323e33c6017a" /><br>
In diesem Beispiel kompilieren wir die Multi-Marker-Datei `0-17_2mpt.mind`.

<img height="300" alt="Bild 1 sollte auf dieser Skala gut getrackt werden können." src="https://github.com/user-attachments/assets/7baf28f8-39df-42c1-8568-82b53745b10b" /><br>
Bild 1 (interner Index 0) sollte auf Skala 8 gut getrackt werden können.

### Content-Foto(s) bearbeiten

1. Speichere das originale Foto unter `.master/markers` als Master-Datei
2. Gehe in ein beliebiges Bildbearbeitungsprogramm und importiere das Master-Foto
3. Schneide das Foto so zu, dass es **max. 1600x1600 Pixel** groß ist
4. Exportiere als: **JPEG (`.jpg`)** und **AVIF (`.avif`)**
5. Speichere beide Versionen unter `src/assets/markers`

> [!NOTE]
> AVIFs sind im Vergleich zu JPEGs deutlich kleiner und sind daher ressourcensparender. Die JPEGs werden als Fallback verwendet, falls der Browser AVIFs nicht unterstützt.

### Modell hinzufügen / bearbeiten

Siehe [[3D‐Modelle]].

### Konfiguration anpassen

> `src/app/`

Für Näheres siehe [[Konfiguration]].

1. Aktualisiere ggf. `config.toml`
2. Ergänze oder bearbeite den entsprechenden Eintrag in `targetlist.toml`

## Bearbeiten

Siehe entsprechende Schritte in [Hinzufügen](#Hinzufügen).