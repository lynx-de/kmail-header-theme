# TODO

1. `README.md` und `Readme.md` liegen beide im Repo (fast identisch, Unterschied: eine Leerzeile). Auf case-insensitiven Dateisystemen kollidieren sie und beide landen im Release-Archiv; `Readme.md` entfernen.
2. `htmlmessagepart.html` enthält Platzhaltertext (`afasdfsaff…`, `adsfasdf…`).
3. Virusscan-Badge (`header.html`): `X-Virus-Scanned` ohne Urteil (z. B. `amavisd-new at host`) wird rot angezeigt; "Clear" überstimmt `X-Virus-Status: Infected`; `Unclean` zählt als clean.
4. `X-Spam-Flag: Yes` wird nicht erkannt (nur `YES`/`yes`).
5. `.icon`-Regeln in `style.css` sind nicht auf `.k-mail-header` begrenzt und treffen auch HTML-Mails.
6. README-Fälschungshinweis nennt nur `Authentication-Results`, nicht `X-Spam-*`/`X-Virus-*`.
7. Status-Badges zeigen nur Icons ohne Textalternative (Screenreader); `X-Spam-Score` wird geladen, aber nicht verwendet.
