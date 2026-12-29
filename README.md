# Modern Mail Header for Kmail

This is a modern Mail header for Kmail. It should fit on any colour schema and should also fits well with light and darkmode colours.

![darkmode.png](darkmode.png)



![lightmode.png](lightmode.png)



Look at your home directory unter `~/.local/share/messageviewer/themes` and copy this theme in an sub folder.

The header shows the SPF, DKIM and DMARC results from the `Authentication-Results` header, the spam flag from `X-Spam-Flag` (with the score from `X-Spam-Score`, if present) and the virus scan result from `X-Virus-Status` or `X-Virus-Scanned` (only if it contains a verdict such as `Clear (ClamAV …)`). Passed SPF, DKIM and DMARC badges also name the domain (`smtp.mailfrom`, `header.d` or `header.i`, `header.from`); if the value is ambiguous (quotes, several DKIM results with different outcomes), only the check mark is shown. The virus scan badge names the scanner if it is known (ClamAV, Sophos, amavisd-new). The theme does not verify anything itself: the results are only trustworthy if your mail server removes or overwrites these headers on incoming mail, otherwise a sender can forge them (for example a "clean" virus scan).

KMail shows the header and the mail in the same document. An HTML mail can therefore still hide, change, cover or imitate the badges with its own HTML and CSS. Treat them as a hint, not as a guarantee.

The badge texts are available in English and German (`i18n/`) and follow the language of KMail.

This mail header theme uses fontawesome 7 free

