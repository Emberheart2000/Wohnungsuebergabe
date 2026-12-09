# RaumScan – Web-Version (ohne Xcode)

Die ganze App steckt in **einer Datei: `index.html`**. Sie läuft in Safari auf dem iPhone (iOS 16.4 oder neuer empfohlen) und in Chrome auf Android.

## 1. Online stellen (einmalig, ca. 2 Minuten)
Kamera und Bewegungssensoren gibt der Browser nur auf Seiten mit **https://** frei. Lokal geöffnet (`file://`) funktioniert es nicht.

**Am einfachsten: Netlify Drop (kostenlos, ohne Konto)**
1. Leg `index.html` in einen leeren Ordner, z. B. `raumscan`.
2. Öffne am Computer https://app.netlify.com/drop und zieh den Ordner auf die Seite.
3. Du bekommst eine Adresse wie `https://zufallsname.netlify.app`. Ohne Konto bleibt sie nur eine Stunde online. Mit einem kostenlosen Konto bleibt sie dauerhaft.

**Alternative: GitHub Pages**
Neues Repository anlegen → `index.html` hochladen → *Settings › Pages › Branch: main* → nach etwa einer Minute ist die Seite unter `https://<name>.github.io/<repo>/` erreichbar.

Jeder andere Webspace mit HTTPS funktioniert genauso.

## 2. Auf dem iPhone
1. Öffne die Adresse in **Safari**.
2. Optional: *Teilen › Zum Home-Bildschirm*. Dann startet RaumScan im Vollbild wie eine App.
3. Tippe auf **Kamera & Bewegungssensoren freigeben** und erlaube beides.
4. Einmalig das **Sichtfeld prüfen** (Zahnrad): Richte das Fadenkreuz auf eine Raumecke und dreh das Handy langsam. Die Marker müssen mit dem Raum mitwandern. Laufen sie schneller als das Kamerabild, verringerst du den Wert. Laufen sie langsamer, erhöhst du ihn. Wenn dein iPhone mehrere Kameras anbietet, wähl dort die Hauptkamera (1×) aus.

Die Bedienung ist dieselbe wie in der iOS-App: orangen Marker anpeilen, still halten, und das Foto wird automatisch ausgelöst. ↩︎ wiederholt das letzte Foto, über **Ansehen** öffnest du die Kugelansicht.

## Unterschiede zur Xcode-Version
| | iOS-App (ARKit) | Web-Version |
|---|---|---|
| Ausrichtung | ARKit (Kamera + Sensoren) | Gyroskop/Kompass des Browsers |
| Warnung „zu weit vom Startpunkt“ | ja | **nein** – der Browser kennt die Position nicht |
| Sichtfeld | automatisch aus den Kameradaten | **einmal einstellen** (Zahnrad) |
| Fotoauflösung | volle Fotoauflösung (12 MP+) | **Videoauflösung**, meist 1920 × 1440 bis 4K |
| Speicherort | Dateien-App | im Browser. Sichern über **ZIP** oder **Teilen** (z. B. „Bilder sichern“ für Fotos) |
| Vibration beim Auslösen | ja | Ton stattdessen (Safari kann nicht vibrieren) |

- Die `metadata.json` im ZIP hat dasselbe Format wie bei der iOS-App (Gier-, Nick- und Rollwinkel, Sichtfeld) und eignet sich ebenso für PTGui oder Hugin.
- Die Kugelansicht lädt three.js aus dem Netz. Zum Scannen selbst brauchst du keine Verbindung, nachdem die Seite einmal geladen ist.
- **Wichtig:** Safari kann Website-Daten löschen, wenn du die Seite mehrere Wochen nicht öffnest. Sicher deine Scans deshalb zeitnah als ZIP. Als Web-App auf dem Home-Bildschirm ist das Risiko geringer.
- Die Stellschrauben (`alignTolerance`, `maxRoll`, `holdDuration` …) findest du oben im Skript im Objekt `P`.
