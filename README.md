# Bewegte Pause

Eine kleine Web-App für kurze Bewegungspausen am Schreibtisch. Sie stellt jeden Tag zufällig einen Übungsplan zusammen und führt mit Timer, Signaltönen und Bildern durch die Übungen.

## Funktionen

- **Drei Stufen:** Original (15 Minuten), Intensiv (20 Minuten) und Albtraum (30 Minuten)
- **Plan in Phasen:** Ankommen, Beweglichkeit oben, Beweglichkeit Hüfte und Beine, Kräftigung, Dehnen, Abschluss
- **Abwechslung:** Übungen, die lange nicht dran waren, werden bevorzugt. Mit „Neu würfeln“ gibt es einen anderen Plan.
- **Ausrüstung:** Bodenmatte und Gymnastikband lassen sich an- und abwählen.
- **Timer:** 10 Sekunden Vorlauf, Countdown-Töne und Signal zum Seitenwechsel. Pause, Zurück und Überspringen sind jederzeit möglich.
- **Fortschritt:** Tage am Stück und Anzahl der Pausen. Gespeichert wird nur im Browser (localStorage).
- 107 Übungen mit Bild, Anleitung und Tipp

## Benutzung

Keine Installation und kein Build nötig. `index.html` im Browser öffnen oder den Ordner über einen beliebigen Webserver ausliefern. Die Bilder liegen in `img/`.

Lokal zum Beispiel so:

```sh
python3 -m http.server 8000
```

Danach http://localhost:8000 öffnen.

Mit GitHub Pages lässt sich die App direkt aus diesem Repository veröffentlichen (Settings → Pages → Branch `main`, Ordner `/`).
