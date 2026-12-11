# Rezepte – Link-Sammler als Android-App (PWA)

Kleine Web-App, die du auf dem Handy installierst. Sie erscheint im **Teilen-Menü** von Instagram (und jeder anderen App). Ein Tipp darauf speichert den Link in deiner Liste.

Die Daten bleiben **nur auf deinem Handy** (im Browserspeicher der App). Es gibt keinen Server und keine Registrierung.

## Dateien

- `index.html`: die ganze App
- `manifest.webmanifest`: Name, Icon und Teilen-Funktion (Share Target)
- `sw.js`: Service Worker (macht die App installierbar und offlinefähig)
- `icon-192.png`, `icon-512.png`: App-Icons

## Einrichten mit GitHub Pages (kostenlos, HTTPS)

Android braucht HTTPS, damit die App im Teilen-Menü erscheint. GitHub Pages liefert das gratis.

1. Auf GitHub ein neues **öffentliches** Repository anlegen, z. B. `rezepte`.
2. Alle fünf Dateien hochladen (**Add file → Upload files**), direkt in den Hauptordner.
3. **Settings → Pages**: Source „Deploy from a branch", Branch `main`, Ordner `/ (root)`, speichern.
4. Nach ca. 1 Minute ist die App erreichbar unter `https://DEIN-NAME.github.io/rezepte/`.
5. Diese Adresse in **Chrome auf dem Handy** öffnen und im Menü (⋮) **„App installieren"** wählen.
6. In Instagram bei einem Rezept auf **Teilen** tippen und **Rezepte** wählen. Falls die App nicht sofort in der Liste steht, einmal auf „Mehr" tippen.

## Hinweise

- Instagram liefert nur den Link, keinen Titel. Der Titel heißt zunächst „Rezept von instagram.com". Über **Bearbeiten** kannst du Titel, Tags und Notiz ergänzen.
- Tracking-Anhänge wie `igsh=` werden aus dem Link entfernt. Doppelte Links werden erkannt.
- Der Browserspeicher kann geleert werden, wenn du Chrome-Daten löschst. Nutze deshalb ab und zu **Sichern (Export)** unten in der App. Die Datei lässt sich mit **Wiederherstellen** wieder laden.
- Wer die Adresse kennt, sieht nur die leere App. Deine Links liegen nicht auf GitHub, sondern nur auf deinem Gerät.
