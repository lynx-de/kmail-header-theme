# TODO

12. `style.css`: Beim Drucken langer Mails kommt im Chromium-Test nur die erste Seite heraus (Zeile 22 von 120), vermutlich wegen `height: 100%` und `overflow: auto` an `#kmailContent`; in KMail prüfen, ggf. `@media print`-Regel ergänzen.
13. `badges.html`: `" spf=pass"`, `" dkim=pass"` und `" dmarc=pass"` werden im ganzen `Authentication-Results`-Header gesucht, auch in vom Absender beeinflussbaren Werten. Prüfung auf `"; spf=pass"` wäre enger; vorher mit echten Headern des Mailservers abgleichen.
14. `style.css`: `.k-auth > span` und `.k-muted` sind nicht auf `.k-mail-header` begrenzt (treffen auch HTML-Mails).
