## Hinzufügen

> `.master/models/`

1. Modell scannen und als Master-Datei abspeichern (oder bestehende Master-Datei bearbeiten)
2. Optimieren (bspw. in [Blender](#In-Blender-Bearbeiten))
3. Optimierte Version unter `public/models/` einfügen oder ggf. überschreiben
4. Ggf. in `src/app/targetlist.toml` dem jeweiligen Target hinzufügen:

```toml
[[target]]
model = "02_dog.glb"
```
Siehe [[Konfiguration]].

## In Blender bearbeiten

### 1. Öffne neue Szene in Blender und - falls vorhanden - lösche Licht, Kamera und Würfel

Oben rechts -> markieren -> Rechtsklick -> `Löschen`

<img width="495" height="264" alt="image" src="https://github.com/user-attachments/assets/1ef4c501-15ec-4d44-97d1-28c6233df17b" />

### 2. Importiere die Datei (ggf. die Master-Datei)

Datei im Dialog auswählen -> `glTF 2.0 importieren`.

<img width="511" height="557" alt="image" src="https://github.com/user-attachments/assets/caa96bbf-b63c-4341-9027-0cd101786755" />

### 3. Modell zentrieren und nach vorne ausrichten

[Steuerung in Blender](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/navigation.html)

#### Modell zentrieren

`Umschalt+S` -> `Auswahl an Cursor (8)`

<img height="400" alt="image" src="https://github.com/user-attachments/assets/1ff37376-5456-4c57-b5b2-75d929816c17" />
<img height="400" alt="image" src="https://github.com/user-attachments/assets/345aeac1-d507-4aa5-80b9-d98830fa901a" />

#### Modell noch vorne ausrichten

Oben rechts beim Gimbal auf das `Z` klicken. Die Kamera ist jetzt in Draufsicht.

<img width="266" height="254" alt="image" src="https://github.com/user-attachments/assets/e04ad8f2-acb8-4b17-bd96-dbcb41238682" />
<img height="254" alt="image" src="https://github.com/user-attachments/assets/4bb8aaf9-ecea-4a96-8343-6cc4287c4134" />

`R` -> mit der Maus ungefähr gerade nach unten ausrichten

<img width="384" height="355" alt="image" src="https://github.com/user-attachments/assets/93a23f24-b0b9-4473-9d2a-d18e6e4d9ade"/>

### 4. Säubern und Optimieren

`Tabulator` -> Oben links steht jetzt Bearbeitungsmodus. Das Modell leuchtet orange.

> [!TIP]
> Immer wenn das Modell schwarz wird, ist es nicht mehr ausgewählt. Drücke `A`, um alles wieder auszuwählen.

1. `Masche` > `Aufräumen` > `Delete Loose`
2. `A`, um alle auszufwählen; `Masche` > `Aufräumen` > `Zusammenführen nach Entfernung`
3. `Masche` > `Aufräumen` > `Entfernung begrenzen`; Dieser Schritt ist einer der Mächtigsten und kann mehrfach wiederholt werden, solange sich die Form nicht zu sehr verändert. Empfehlung: 1-3 Mal je nach Modell.
4. `A`, um alle auszufwählen; `Umschalt+N`
5. Falls alle Stricke reißen und die Datei deutlich zu groß ist, kann man versuchen: `Masche` > `Aufräumen` > `Decimate Geometry` und dann unten links im `Decimate Geometry`-Popup vorsichtig die Ratio runterdrehen. Das ist aber ziemlich destruktiv und nur mit Bedacht zu verwenden. Immer einen Vorher-Nachher-Vergleich mit dem Original machen.

> [!NOTE]
> Durchschnittlich sind die Dateien optimiert 1-3MB, es gibt aber Ausreißer die deutlich drunter oder deutlich drüber liegen können. In jedem Fall ist mit einer Reduzierung von 1/3-2/3 im Vergleich zum Original zu rechnen.

<img height="550" alt="image" src="https://github.com/user-attachments/assets/59128fbf-127e-40a0-92fa-b40c035c4242" />

### 5. Datei abspeichern

Oben links -> Datei > Exportieren > glTF 2.0 -> Ort auswählen -> Export glTF 2.0 (mit Format `glTF Binary (.glb)`)

> [!IMPORTANT]
> Speichere die optimierte Version nicht als Master-Datei ab (also unter `.master/models/`! Sie gehört in `public/models/`.