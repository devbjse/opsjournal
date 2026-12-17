<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/img/logo-wortmarke.svg">
  <img src="site/assets/img/logo-wortmarke-hell.svg" alt="opsjournal" height="48">
</picture>

# opsjournal
…(dein bisheriger Text bleibt unverändert)…
# opsjournal.de

Quellcode meiner persönlichen Webseite [opsjournal.de](https://opsjournal.de).
Dort dokumentiere ich Projekte aus meinem Homelab, das ich während meiner
Umschulung zum Fachinformatiker für Systemintegration aufbaue.

## Aufbau

- **Statisches HTML** mit [Bootstrap 5.3](https://getbootstrap.com/), lokal eingebunden (kein CDN)
- **nginx** (`nginx:alpine`) liefert die Seite aus, ein vorgeschalteter Reverse Proxy übernimmt TLS
- **Server Side Includes (SSI):** Kopf, Navigation und Footer liegen nur einmal in `site/partials/`
  und werden von nginx in jede Seite eingesetzt
- **Kein eigenes JavaScript, keine Cookies, kein Tracking**, keine Inhalte von fremden Servern
- `tools/` – lokale Hilfsmittel, werden nicht ausgeliefert (z. B. `roadmap-editor.html` zum Pflegen der Roadmap)

## Ordner

```
nginx/default.conf   nginx-Konfiguration (SSI, Sicherheitsheader, Fehlerseite, Log ohne IP)
site/                alles, was ausgeliefert wird
├── partials/        Kopf und Footer (nur per SSI erreichbar)
├── projekte/        eine Seite je Projekt
└── assets/          CSS, JavaScript von Bootstrap, Bilder
```

## Sicherheit und Datenschutz

- Sicherheitsheader inklusive Content-Security-Policy (nur Inhalte der eigenen Domain, keine Inline-Styles)
- Zugriffslog ohne IP-Adresse und ohne User-Agent
- `server_tokens off`, Bausteine und Fehlerseite nicht direkt abrufbar
- Alle Projektbeschreibungen sind anonymisiert: keine echten Adressen, Hostnamen oder Zugangsdaten

## Lokal ansehen

Die Seiten brauchen nginx, weil erst nginx die SSI-Bausteine einsetzt.
Per Doppelklick geöffnet fehlen Navigation und Footer. Mit Docker:

```sh
docker run --rm -p 8080:80 \
  -v "$PWD/site:/usr/share/nginx/html:ro" \
  -v "$PWD/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro" \
  nginx:alpine
```

Danach im Browser `http://localhost:8080` öffnen.
