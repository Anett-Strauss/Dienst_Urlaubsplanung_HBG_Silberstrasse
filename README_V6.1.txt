PWA V6.1 - MSAL Browser 5 Redirect Bridge

Client-ID: 0cc72668-ae9a-4563-914a-a52c30426fb7
Authority: consumers
App URL: https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/
Einzige produktive SPA Redirect-URI: https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/redirect.html
Graph: Files.ReadWrite.AppFolder (delegiert)

EN TRA AENDERUNG VOR DEM TEST
1. App registration > Authentication.
2. Platform Single-page application.
3. Exakt https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/redirect.html als Redirect URI eintragen.
4. Alte Root-URI https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/ kann nach erfolgreich abgeschlossenem Test entfernt werden.
5. redirect.html darf nicht mit Cross-Origin-Opener-Policy ausgeliefert und nicht durch einen Service Worker gecacht werden. GitHub Pages setzt standardmaessig keinen COOP-Header; sw.js schliesst redirect.html vom Cache aus.

ANMELDEFLUSS
index.html -> loginPopup -> Microsoft consumers endpoint -> redirect.html -> broadcastResponseToMainFrame -> index.html -> Graph App Folder.

HINWEIS
Die Bridge importiert den exakt gepinnten Redirect-Bridge-Export aus @azure/msal-browser 5.19.0. Fuer maximale Supply-Chain-Haertung sollte das Modul spaeter lokal gebuendelt und von derselben GitHub-Pages-Origin ausgeliefert werden.
