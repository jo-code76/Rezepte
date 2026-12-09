# Rezepte

Private Rezeptsammlung als Web-App (PWA) fürs iPhone: Liste mit Suche, Kategorie-Filter und Favoriten, Rezeptseiten mit Mengen-Faktor und Teilen-Knopf. Funktioniert nach dem ersten Öffnen auch offline.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `rezepte`. Es muss **öffentlich** sein, damit GitHub Pages kostenlos funktioniert.
2. Im leeren Repository auf **„uploading an existing file“** klicken und den **Inhalt** dieses Ordners hineinziehen (`index.html`, `recipes.json`, `manifest.webmanifest`, `sw.js`, `README.md` und den Ordner `icons`). Mit **„Commit changes“** bestätigen.
3. **Settings → Pages**: unter „Build and deployment“ als Source **„Deploy from a branch“** wählen, Branch **main** und Ordner **/ (root)**, dann **Save**.
4. Nach ein bis zwei Minuten ist die App erreichbar unter
   `https://DEIN-NAME.github.io/rezepte/`

## Aufs iPhone holen

Die Adresse in **Safari** öffnen → **Teilen** → **Zum Home-Bildschirm**. Die App startet dann im Vollbild mit eigenem Symbol.

## Rezepte aktualisieren

Alle Rezepte stehen in `recipes.json`. Für neue oder geänderte Rezepte:

1. Neue `recipes.json` von Claude holen.
2. Im Repository **Add file → Upload files**, die Datei hineinziehen (sie ersetzt die alte) und **Commit changes**.
3. Beim nächsten Öffnen der App mit Internet sind die Änderungen da.

## Hinweise

- Das Repository ist öffentlich: Wer die Adresse kennt, kann die Rezepte sehen.
- Favoriten werden auf jedem Gerät einzeln gespeichert.
- Ohne Internet zeigt die App die zuletzt geladenen Rezepte.
