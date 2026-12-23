# vntrs.ch

Website der VNTRS GmbH, Basel. Reines HTML/CSS: kein Webflow, kein Build-Schritt, kein JavaScript, keine Cookies, keine Tracker und keine externen Anfragen (die Schrift Poppins ist selbst gehostet).

## Struktur

```
index.html              Startseite
impressum/index.html    /impressum/
datenschutz/index.html  /datenschutz/
404.html                Fehlerseite
assets/css/site.css     Gesamtes Styling (Farben als CSS-Variablen in :root)
assets/fonts/           Poppins 300/400/500/700 (SIL Open Font License, siehe OFL.txt)
assets/img/             Logo
favicon-32.png, apple-touch-icon.png
robots.txt, sitemap.xml
```

Die Adressen `/impressum` und `/datenschutz` bleiben dieselben wie bisher. Die gängigen statischen Hosts (Netlify, Cloudflare Pages, GitHub Pages, Vercel) leiten `/impressum` automatisch auf `/impressum/` weiter.

## Farben

| Variable       | Wert      | Verwendung                        |
|----------------|-----------|-----------------------------------|
| `--navy`       | `#010021` | Hintergrund (bisherige Hauptfarbe) |
| `--white`      | `#ffffff` | Text, Logo                        |
| `--orange`     | `#fc9c43` | Akzent: Hover und Fokus           |

## Lokal ansehen

```bash
python3 -m http.server 8080
```

Dann http://localhost:8080 öffnen.

## Veröffentlichen

Den Ordner als statische Seite deployen, zum Beispiel über Cloudflare Pages, Netlify oder GitHub Pages, ohne Build-Befehl und mit dem Wurzelverzeichnis als Ausgabeordner. Danach die DNS-Einträge von `www.vntrs.ch` vom Webflow-Hosting auf den neuen Host umstellen.
