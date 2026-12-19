# JKWD Konzepte (intern)

Verschlüsselte, passwortgeschützte Konzeptseiten (Stand Dezember 2026).

- `index.html`: Hauptseite mit allen Konzepten und der Freigabe-Übersicht (Master-Passwort)
- je Konzept eine eigene Seite mit eigenem Passwort, z. B. `konzept-gug.html`
- Inhalte AES-256 verschlüsselt, Entschlüsselung erst im Browser
- `robots.txt` und `noindex`: Suchmaschinen ausgesperrt
- `.nojekyll`: GitHub Pages liefert die Dateien unverändert aus

## Veröffentlichen mit GitHub Pages
1. Alle Dateien dieses Ordners in ein Repository hochladen
2. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save
3. Optional: eigene Domain (z. B. intern.jkwdgroup.com) unter Custom domain eintragen

Passwörter stehen nicht in diesem Repository.
