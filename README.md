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

## Veröffentlichen (GitHub Pages)

1. **Pages einschalten:** Settings → Pages → *Build and deployment* → Source: **Deploy from a branch**, Branch: **main**, Ordner **/ (root)** → Save. Nach etwa einer Minute ist die Seite unter `https://melihvatansever.github.io/vntrs/` erreichbar. Bei einem privaten Repository braucht GitHub Pages einen bezahlten Plan (GitHub Pro).
2. **Domain verifizieren (empfohlen):** Profil → Settings → Pages → *Add a domain* → `vntrs.ch`. Den angezeigten TXT-Eintrag beim DNS-Anbieter anlegen. Das verhindert, dass jemand anders die Domain auf GitHub Pages übernimmt.
3. **DNS umstellen** (beim DNS-Anbieter von vntrs.ch, die bisherigen Webflow-Einträge ersetzen):
   - `www` → **CNAME** `melihvatansever.github.io`
   - `@` (vntrs.ch ohne www), damit es auf www weiterleitet:
     - **A** `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     - **AAAA** `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
4. **Custom Domain eintragen:** Settings → Pages → *Custom domain*: `www.vntrs.ch` → Save. GitHub legt dabei eine Datei `CNAME` im Repository an. Sobald das Zertifikat bereit ist, **Enforce HTTPS** aktivieren.
5. Das Webflow-Hosting kündigen.

Schritt 4 erst nach Schritt 3 ausführen. Sonst leitet die `github.io`-Adresse schon auf www.vntrs.ch weiter, wo noch die alte Webflow-Seite läuft.

`.nojekyll` sorgt dafür, dass GitHub die Dateien unverändert ausliefert. Die Seiten verlinken relativ, deshalb funktionieren sie unter `github.io/vntrs/` und unter `www.vntrs.ch` gleichermassen.
