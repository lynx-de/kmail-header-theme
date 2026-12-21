# TODO

1. `README.md` und `Readme.md` liegen beide im Repo (fast identisch, Unterschied: eine Leerzeile). Auf case-insensitiven Dateisystemen kollidieren sie und beide landen im Release-Archiv; `Readme.md` entfernen.
2. `htmlmessagepart.html` enthält Platzhaltertext (`afasdfsaff…`, `adsfasdf…`).
3. `X-Spam-Flag: Yes` wird nicht erkannt (nur `YES`/`yes`).
4. `.icon`-Regeln in `style.css` sind nicht auf `.k-mail-header` begrenzt und treffen auch HTML-Mails.
5. README-Fälschungshinweis nennt nur `Authentication-Results`, nicht `X-Spam-*`/`X-Virus-*`.
6. Status-Badges zeigen nur Icons ohne Textalternative (Screenreader); `X-Spam-Score` wird geladen, aber nicht verwendet.
7. `style.css`: `.subject` ist nicht auf `.k-mail-header` begrenzt (trifft auch HTML-Mails); `font-family: "Sans Serif"` hat keinen generischen Fallback `sans-serif`.
