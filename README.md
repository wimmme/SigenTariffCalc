# Sigen Tariefcalculator

Web-tool om de juiste tariefformule voor de Sigen-app te genereren voor Belgische dynamische energiecontracten. Bestaat uit twee delen:

1. **`scraper.py`** — Python script dat tariefkaart-PDFs van [durfbesparen.be](https://www.durfbesparen.be/energie/tariefkaarten) ophaalt, parseert en wegschrijft naar `tariffs.json`.
2. **`index.html`** — statische webpagina die `tariffs.json` inleest en de Sigen-formule berekent per leverancier × contractmaand × Fluvius-regio.

## Bestanden

| Bestand | Waarvoor |
|---|---|
| `scraper.py` | Maandelijkse update van tariffs.json |
| `tariffs.json` | Data: formules, WKK/GSC, regionale netkosten per maand |
| `index.html` | Calculator UI |

## Lokaal uitproberen

```bash
pip install pdfplumber requests
python scraper.py --supplier engie --since 2025-01 --output tariffs.json
python -m http.server 8000
# open http://localhost:8000/
```

De HTML laadt `tariffs.json` via `fetch()`, dus je hebt een echte HTTP-server nodig — `file://` werkt niet vanwege CORS.

## Deploy op Home Assistant

Aangezien je al een HA-setup met Docker hebt draaien, is de eenvoudigste opzet:

### Optie A — shell_command + www folder

Plaats `scraper.py` ergens onder `/config/` en zet `tariffs.json` in `/config/www/sigen-tarief/` (of `/homeassistant/www/...` afhankelijk van je layout). Dan is het bereikbaar via `https://<ha>/local/sigen-tarief/tariffs.json`.

```yaml
# /config/configuration.yaml
shell_command:
  update_tariffs: 'python3 /config/scripts/scraper.py --output /config/www/sigen-tarief/tariffs.json --since 2025-01'

automation:
  - alias: "Update Sigen tariffs maandelijks"
    trigger:
      - platform: time
        at: "03:30:00"
    condition:
      - condition: template
        value_template: "{{ now().day == 2 }}"  # 2e van de maand
    action:
      - service: shell_command.update_tariffs
```

Plaats `index.html` in dezelfde map en het is bereikbaar via `https://<ha>/local/sigen-tarief/`.

> Let op: je moet `pdfplumber` en `requests` in HA's Python beschikbaar maken. Voor HAOS/Supervised werkt dit niet out-of-the-box — ga dan voor Optie B.

### Optie B — Docker container

Net zoals je `sigenbridge` setup. Compose-snippet:

```yaml
# docker-compose.yml
services:
  sigen-tarief-scraper:
    image: python:3.12-slim
    container_name: sigen-tarief-scraper
    restart: unless-stopped
    volumes:
      - ./scraper.py:/app/scraper.py:ro
      - ./output:/app/output
    working_dir: /app
    environment:
      TZ: Europe/Brussels
    command: >
      sh -c "pip install --no-cache-dir pdfplumber requests &&
             while true; do
               python scraper.py --output /app/output/tariffs.json --since 2025-01 || true;
               sleep 86400;
             done"

  sigen-tarief-web:
    image: nginx:alpine
    container_name: sigen-tarief-web
    restart: unless-stopped
    ports:
      - "8088:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
      - ./output:/usr/share/nginx/html
```

Bereikbaar via `http://<host>:8088/`. De scraper draait elke 24 uur.

### Optie C — GitHub Actions + Pages

Push deze repo naar GitHub. Voeg toe `.github/workflows/scrape.yml`:

```yaml
name: Update tariffs
on:
  schedule:
    - cron: '0 4 2 * *'  # 2e van de maand om 04:00 UTC
  workflow_dispatch:
jobs:
  scrape:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - run: pip install pdfplumber requests
      - run: python scraper.py --since 2025-01 --output tariffs.json
      - run: |
          git config user.name "tariff-bot"
          git config user.email "tariff-bot@users.noreply.github.com"
          git add tariffs.json
          git diff --cached --quiet || git commit -m "Update tariffs $(date +%Y-%m)"
          git push
```

Activeer GitHub Pages voor de repo en je calculator is publiek beschikbaar op `https://<jouw-user>.github.io/<repo>/`.

## Scraper CLI

```bash
python scraper.py [opties]

  --supplier <id>     Beperk tot 1 leverancier (kan meermaals)
  --month YYYY-MM     Beperk tot 1 maand (kan meermaals)
  --since YYYY-MM     Vanaf deze maand (incl)
  --latest            Alleen huidige maand
  --output PATH       Output JSON pad (default: tariffs.json)
  --verbose / -v      Debug logging
```

Voorbeelden:

```bash
# Volledige refresh sinds januari 2025
python scraper.py --since 2025-01

# Alleen huidige maand
python scraper.py --latest

# Specifieke contractmaand verifiëren
python scraper.py --supplier engie --month 2026-02
```

## Andere leveranciers toevoegen

`scraper.py` heeft momenteel alleen een parser voor Engie. Toevoegen vergt:

1. Vind de archief-URL op durfbesparen.be (bv. `/energie/tariefkaarten/X-frank-energie/X-Y-dynamic`) en voeg toe aan `SUPPLIER_ARCHIVES`.
2. Schrijf een `parse_<leverancier>_pdf(text) -> TariffData` functie. Gebruik `parse_engie_pdf` als template; de regex-patronen verschillen per supplier omdat elke tariefkaart een eigen lay-out heeft.
3. Voeg toe aan `PARSERS` dict.

Het is geen automatisch werk omdat elk PDF z'n eigen veldindeling, naamgeving en formule-formaat heeft — een halve dag werk per leverancier, daarna stabiel.

## Bronvermelding

Tariefkaart PDFs komen van [durfbesparen.be](https://www.durfbesparen.be) — een Belgische vergelijkingssite die alle tariefkaarten archiveert sinds 2021. De PDFs zelf zijn de officiële documenten van de leverancier, gehost op AWS S3.

Bij heavy use overweeg een lokale cache te bouwen om de site niet onnodig te belasten.
