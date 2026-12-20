---
name: release
description: Release einer neuen Theme-Version - ThemeVersion in header.desktop erhöhen, taggen, Archiv bauen, manuell auf store.kde.org hochladen. Nutzen bei "release", "neue Version veröffentlichen", "Version erhöhen und taggen".
---

# Release

1. Prüfen: auf `main`, `git status` ohne offene Änderungen an getrackten Dateien, `git pull --ff-only`.
2. Neue Version bestimmen: aktuelle `ThemeVersion` aus `header.desktop`, Vorschlag ist die nächste Minor-Version (1.0 → 1.1). Änderungen seit dem letzten Tag zeigen (`git log <letzter-tag>..HEAD --oneline`). Gibt es keine, abbrechen.
3. Release-Notes auf Englisch entwerfen, knapp und für Nutzer formuliert (kein Commit-Jargon), nur nicht-leere Abschnitte, im folgenden Format:
   ```
   Release <version>

   **Features**
   - ...

   **Fixes**
   - ...
   ```
   Die erste Zeile ist der Tag-Betreff, der Rest wird zum Text des GitHub-Releases (und des Store-Changelogs).
4. Den User Version, Notes, Commit, Tag und Push bestätigen lassen.
5. `ThemeVersion` in `header.desktop` setzen.
6. Committen und taggen (Tag = Version, ohne `v`; Commit ohne Attribution):
   ```bash
   git add header.desktop
   git commit -m "Release <version>"
   git tag -a <version> -F - <<'EOF'
   <Notes aus Schritt 3>
   EOF
   git push --atomic origin main <version>
   ```
7. Die GitHub Action (`.github/workflows/release.yml`) baut das Archiv und legt das Release mit den Notes aus der Tag-Nachricht an. Abwarten und laden:
   ```bash
   gh run watch $(gh run list --workflow release.yml --branch <version> --limit 1 --json databaseId -q '.[0].databaseId') --exit-status
   gh release download <version> --dir ../modern-mail-header-<version>
   ```
   Der Run erscheint erst einige Sekunden nach dem Push. Das Archiv heißt immer `modern-mail-header.tar.gz` (ohne Version): KDE ordnet beim Update die neue Datei über den Dateinamen der alten zu, bei anderem Namen scheitert das Update in Discover.
8. Upload macht der User manuell. Archivpfad und Changelog-Text (die Notes aus Schritt 3) ausgeben:
   store.kde.org → Produkt → Edit → Files: Archiv unter demselben Dateinamen hochladen, Datei-Version eintragen, alte Datei archivieren oder löschen. Zusätzlich beim Produkt selbst die Version setzen (daran erkennt KDE das Update); Changelog ergänzen.
