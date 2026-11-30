PWA V6.2 - gehaertete Produktionsversion

App: https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/
SPA Redirect-URI: https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/redirect.html
Post-Logout: https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/
Client-ID: 0cc72668-ae9a-4563-914a-a52c30426fb7
Authority: consumers
Graph: Files.ReadWrite.AppFolder
MSAL: 5.19.0 lokal aus offiziellem npm-Paket @azure/msal-browser

Haertung:
- Hauptbibliothek und Redirect Bridge lokal unter /vendor
- Keine CDN-Abhaengigkeit im Anmeldefluss
- postLogoutRedirectUri zeigt auf App-Root
- MSAL-Cache sessionStorage
- Service Worker loescht nur eigene hbg-urlaubsplaner-Caches
- index.html-Fallback nur fuer Navigationen
- redirect.html und Bridge-JS werden nicht durch den Service Worker gecacht
- CSP-Meta-Policy ergaenzt
- SHA256SUMS.txt zur Integritaetskontrolle

Vor Freigabe:
- Entra SPA URI exakt auf redirect.html
- redirect.html ohne COOP-Header
- Login, Logout, Graph Sync und Zwei-Geraete-Test
