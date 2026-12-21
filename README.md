# Modern Mail Header for Kmail

This is a modern Mail header for Kmail. It should fit on any colour schema and should also fits well with light and darkmode colours.

![darkmode.png](darkmode.png)



![lightmode.png](lightmode.png)



Look at your home directory unter `~/.local/share/messageviewer/themes` and copy this theme in an sub folder.

The header shows SPF, DKIM and DMARC results as written by your mail server into the `Authentication-Results` header. The theme does not verify anything itself: the results are only trustworthy if your mail server removes foreign `Authentication-Results` headers or adds its own on top, otherwise a sender can forge them.

This mail header theme uses fontawesome 7 free

