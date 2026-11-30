PWA V6 - vorkonfigurierte Produktionsdaten

Repository:
https://github.com/Anett-Strauss/Dienst_Urlaubsplanung_HBG_Silberstrasse.git

Erwartete GitHub-Pages-URL / SPA Redirect-URI:
https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/

Microsoft Entra Application (Client) ID:
0cc72668-ae9a-4563-914a-a52c30426fb7
Tenant / Authority: consumers
Graph Scope: Files.ReadWrite.AppFolder
Cloud-Datei: urlaubsplaner-state.json

WICHTIG
1. In Entra unter Authentication muss https://anett-strauss.github.io/Dienst_Urlaubsplanung_HBG_Silberstrasse/ als Single-page application Redirect URI registriert sein.
2. Das Paket verwendet keine Client-Secrets.
3. Auf allen Geräten dasselbe private Microsoft-Konto verwenden.
4. Vor Updates/Jahreswechsel JSON-Gesamtsicherung erstellen.
5. Nach Upload GitHub Actions / Pages Deployment auf erfolgreichen Status prüfen.
