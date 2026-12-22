# TechCore Intranet

Modernes, responsives Intranet für TechCore – mit Dashboard, Newsfeed, Chat-Oberfläche, Teams, Kalender, Mitarbeitendenverzeichnis, Dateien und Umfragen.

## Starten

1. Node.js (aktuelle LTS-Version) installieren.
2. Im Projektordner `npm install` ausführen.
3. `npm run dev` starten.
4. Für den Produktiv-Build `npm run build` ausführen; das Ergebnis liegt in `dist/`.

## Hinweis zum Datenstand

Diese erste Version ist ein direkt startbarer Frontend-Prototyp. Beiträge, Aufgaben und neue Einträge werden im Browser per localStorage gespeichert und sind daher nicht automatisch zwischen Geräten oder Mitarbeitenden synchronisiert. Für den echten Unternehmensbetrieb müssen Authentifizierung, Rollen/Rechte und eine gemeinsame Datenbank (z. B. Supabase oder eine eigene API) ergänzt und serverseitig abgesichert werden.

## Hosting

Als Vite-Static-Site veröffentlichen. Build-Befehl: `npm run build`. Ausgabeordner: `dist`.