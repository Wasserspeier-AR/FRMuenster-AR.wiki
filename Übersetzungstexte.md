Sämtliche zu übersetzende Texte befinden sich in 

> `src/locales/de.json`, `src/locales/en.json`

## Struktur

Die Felder in der Datei folgen dem Schema: `seite.element[.unterelement[.targetid]]`, wobei `[...]` nicht bei allen Elementen existieren. Sie entsprechen den `data-i18n`- und `data-i18n-attr`-Attributen des jeweiligen HTML-Elements im Code:

```html
<span data-i18n="app.back-button"></span>
<span data-i18n-attr="aria-label:app.close-button"></span>
```

## Bearbeiten

- Passe die Felder an, bspw. `"index.start": "So funktioniert's"` ⇒ `"index.start": "So geht's"`
- Du kannst dabei einige Sonderzeichen verwenden:

|Zeichen     |Wirkung              |
|------------|---------------------|
|`\"`        |literales `"`        |
|`\n`        |neue Zeile           |
|`*text*`    |_kursiv_             |
|`**text**`  |**fett**             |
|`***text***`|_**fett und kursiv**_|
