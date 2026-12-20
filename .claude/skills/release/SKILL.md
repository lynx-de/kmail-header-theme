---
name: release
description: Release einer neuen Theme-Version - ThemeVersion in header.desktop erhöhen, taggen, Archiv bauen, manuell auf store.kde.org hochladen. Nutzen bei "release", "neue Version veröffentlichen", "Version erhöhen und taggen".
---

# Release

1. Prüfen: auf `main`, `git status` ohne offene Änderungen an getrackten Dateien, `git pull --ff-only`.
2. Neue Version bestimmen: aktuelle `ThemeVersion` aus `header.desktop`, Vorschlag ist die nächste Minor-Version (1.0 → 1.1). Änderungen seit dem letzten Tag zeigen (`git log <letzter-tag>..HEAD --oneline`). Gibt es keine, abbrechen.
3. Den User Version, Commit, Tag und Push bestätigen lassen.
4. `ThemeVersion` in `header.desktop` setzen.
5. Committen und taggen (Tag = Version, ohne `v`; Commit ohne Attribution):
   ```bash
   git add header.desktop
   git commit -m "Release <version>"
   git tag -a <version> -m "Release <version>"
   git push --atomic origin main <version>
   ```
6. Archiv baut die GitHub Action (`.github/workflows/release.yml`) und hängt es ans Release. Abwarten und laden:
   ```bash
   gh run watch $(gh run list --workflow release.yml --branch <version> --limit 1 --json databaseId -q '.[0].databaseId') --exit-status
   gh release download <version> --dir ..
   ```
   Der Run erscheint erst einige Sekunden nach dem Push.
7. Upload macht der User manuell. Archivpfad und Changelog-Text (aus Schritt 2, für Nutzer formuliert) ausgeben:
   store.kde.org → Produkt → Edit → Files: Archiv hochladen, Version eintragen, alte Datei archivieren; Changelog als Update anlegen.
