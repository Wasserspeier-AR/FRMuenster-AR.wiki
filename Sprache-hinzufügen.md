# Sprache hinzufügen

Wir fügen eine Sprache am Beispiel Französisch hinzu:

## 1. Auf allen Unterseiten Button einfügen

> `index.html`, `app.html`, `impressum.html`

1. Suche in der jeweiligen HTML-Datei nach `<nav aria-label="Language / Sprache"...`.
2. Füge in eine neue Zeile (innerhalb von `<nav>...</nav>`) Folgendes ein: `<button type="button" lang="fr" data-lang-switch="fr" aria-label="Français">FR</button>`

Der Code dürfte jetzt in etwa so aussehen:
```html
<nav aria-label="Language / Sprache / Langue" class="select-none mb-4">
  <button type="button" lang="de" data-lang-switch="de" aria-label="Deutsch">DE</button>
  <button type="button" lang="en" data-lang-switch="en" aria-label="English">EN</button>
  <button type="button" lang="fr" data-lang-switch="fr" aria-label="Français">FR</button>
</nav>
```

## 2. Sprachdatei einfügen

> `src/locales/`

1. Dupliziere eine der existierenden Sprachdateien (`de.json`, `en.json`) und nenne sie um in `fr.json`
2. Bearbeite die Datei (beachte die [Sonderzeichen](/Texte-bearbeiten))