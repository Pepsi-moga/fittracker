# FitTracker – iPhone-Web-App (PWA)

Diese Version läuft direkt in Safari auf dem iPhone und kann zum Home-Bildschirm hinzugefügt werden.

## Installation
1. Lade `FitTracker_iPhone_WebApp.zip` herunter und entpacke sie.
2. Lade den kompletten Inhalt in einen HTTPS-Webhosting-Dienst hoch (z. B. GitHub Pages). Eine PWA lässt sich nicht zuverlässig durch Öffnen einer lokalen HTML-Datei installieren; Service Worker und Installierbarkeit benötigen HTTPS (localhost ist die Ausnahme).
3. Öffne die veröffentlichte HTTPS-Adresse in Safari auf dem iPhone.
4. Tippe auf Teilen → **Zum Home-Bildschirm** → **Hinzufügen**.
5. Starte FitTracker über das neue Symbol. Nach dem ersten Laden kann die App dank Service Worker auch offline geöffnet werden.

## Hosting mit GitHub Pages nur am iPhone (Kurzfassung)
1. In Safari `github.com` öffnen, anmelden oder kostenloses Konto erstellen.
2. Neues öffentliches Repository erstellen, z. B. `fittracker`.
3. Im Repository **Add file → Upload files** wählen und alle Dateien aus diesem Ordner hochladen (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png).
4. **Settings → Pages** öffnen. Bei Build and deployment `Deploy from a branch` wählen, Branch `main`, Folder `/ (root)`, dann Save.
5. Warten, bis GitHub Pages die HTTPS-Adresse anzeigt. Diese auf dem iPhone in Safari öffnen und zum Home-Bildschirm hinzufügen.

## Funktionen
- Trainingsplan und eigene Übungen
- Mahlzeiten, Kalorien und Makros
- Protein-Zielrechner
- Gewichtsverlauf mit Diagramm
- Supplement-Tracker
- lokale Profile und JSON-Backup/Import
- Offline-Nutzung nach erstem erfolgreichen Laden

## Datenschutz und Grenzen
Alle Daten werden lokal im Browser-Speicher dieses Geräts gespeichert. Es gibt keinen Server-Login, keine Cloud-Synchronisierung und keine Passwortauthentifizierung. Browserdaten nicht löschen, wenn du deine Einträge behalten möchtest. Exportiere regelmäßig ein Backup. Beispiel-Trainingsplan und Nährwerte sind anpassbar; Ziele sind allgemeine Schätzungen und keine medizinische Beratung.

## Hinweis zur Technik
Diese iPhone-Web-App verwendet HTML/CSS/JavaScript statt C++, da iOS-Web-Apps im Browser laufen. Der zuvor erstellte C++-Kern kann in dieser Browser-Version nicht direkt ausgeführt werden. Für eine reine Browser-App ist JavaScript die passende Technologie.
