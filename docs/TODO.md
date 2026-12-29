# TODO

12. `style.css`: Beim Drucken langer Mails kommt im Chromium-Test nur die erste Seite heraus (Zeile 22 von 120), vermutlich wegen `height: 100%` und `overflow: auto` an `#kmailContent`; in KMail prüfen, ggf. `@media print`-Regel ergänzen.
13. `badges.html`: `" spf=pass"`, `" dkim=pass"` und `" dmarc=pass"` werden im ganzen `Authentication-Results`-Header gesucht, auch in vom Absender beeinflussbaren Werten. Prüfung auf `"; spf=pass"` wäre enger; vorher mit echten Headern des Mailservers abgleichen.
14. `style.css`: `.k-auth > span` und `.k-muted` sind nicht auf `.k-mail-header` begrenzt (treffen auch HTML-Mails).
15. `htmlmessagepart.html`: wird laut DOM von KMail offenbar nicht verwendet (die angezeigte Hinweisbox hat ein Icon-`div`, das in der Datei fehlt); in KMail prüfen und ggf. entfernen.
16. `style.css`: `.k-auth-pass`, `.k-auth-fail`, auskommentierte `.k-spam`/`.k-virus`/`.k-auth > span`-Regeln werden nicht mehr verwendet; entfernen.
17. `badges.html`: Header ohne Leerzeichen nach `;` (Microsoft: `header.d=contoso.com;dmarc=pass`) werden durch `cut:";"` verklebt; DKIM und DMARC zeigen dann keine Domain, SPF den verklebten Text.
18. `badges.html`: `X-Virus-Flag: no` und `X-GMX-Antivirus: 0 (no virus found)` werden nicht ausgewertet; im lokalen Mailbestand haben rund 220 Mails nur `X-Virus-Flag` und zeigen daher „unbekannt“. Klären, welcher Server die Header setzt, dann ggf. auswerten.
19. `badges.html`: Bei mehreren `X-Virus-Scanned`-Headern liefert KMail offenbar nur den ersten; steht dort ein Gateway (z. B. `by bsmtpd at …`), geht das ClamAV-Ergebnis des zweiten verloren.
20. `badges.html`: Ein sehr langer `X-Spam-Score` (vom Absender gesetzt, vom Mailserver nicht überschrieben) lässt das Spam-Badge über viele Zeilen wachsen; besteht der Wert nur aus `+`/Klammern, steht dort nur „Score“ ohne Zahl.
