# Ecodorpen Nieuws

Cloudflare Worker voor [ecodorpen-nieuws.bbss.to](https://ecodorpen-nieuws.bbss.to) (canonieke url). Ook bereikbaar via [ecodorpen-nieuws.ecodorpgezocht.workers.dev](https://ecodorpen-nieuws.ecodorpgezocht.workers.dev).

Nieuws over ecodorpen, kort in het Nederlands, altijd met bron. De site toont het nieuwste bericht uitgelicht, een blok Vandaag (op publicatiedatum, Europe/Amsterdam), landfilters, zoeken, een archief en verdiepingen op een eigen pagina. Er is een RSS-feed op `/rss.xml`.

De Worker heet `ecodorpen-nieuws` en gebruikt de KV-binding `KV`. `TOKEN` is een Worker-geheim; zet die alleen met `npx wrangler secret put TOKEN` en commit hem nooit.

## Pagina's

- `/` — laatste nieuws, uitgelicht item, blok Vandaag, zoeken en landfilters
- `/archief?pagina=N` — archief, gegroepeerd op datum, 25 per pagina
- `/verdieping?url=…` — verdieping bij een bericht
- `/rss.xml` — RSS-feed
- `/robots.txt`, `/sitemap.xml`, `/hero.jpg`

## API

| Method | Path | Auth | Doel |
|---|---|---|---|
| GET | /api/items | – | alle berichten (JSON, nieuwste eerst) |
| POST | /api/items | Bearer | berichten toevoegen (JSON-array of object met `title`, `url`, `source`, `date`, `summary`; optioneel `country`); dubbele urls worden overgeslagen |
| DELETE | /api/items?url=URL | Bearer | bericht (en bijbehorende verdiepingen) verwijderen |
| GET | /api/search?q=TERM | – | zoeken in titel, samenvatting, bron en land |
| GET | /api/today | – | berichten met publicatiedatum vandaag (Europe/Amsterdam) |
| POST | /api/deepdive | – (max. 5 per 10 min per IP) | `{url,title}` → open verdiepingsverzoek |
| GET | /api/deepdive?status=open | Bearer | verzoeken opvragen (`open` of `done`) |
| POST | /api/deepdive/answer | Bearer | `{id,html}` → status `done` |

## Voorbeelden

```bash
# TOKEN alleen lokaal of als Wrangler-geheim, nooit in git
curl -X POST https://ecodorpen-nieuws.bbss.to/api/items \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '[{"title":"Titel","url":"https://voorbeeld.nl/artikel","source":"Bron","date":"2026-11-12","summary":"Korte samenvatting","country":"Nederland"}]'
curl "https://ecodorpen-nieuws.bbss.to/api/search?q=woord"
curl https://ecodorpen-nieuws.bbss.to/api/today
curl -X POST https://ecodorpen-nieuws.bbss.to/api/deepdive \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://voorbeeld.nl/artikel","title":"Titel"}'
curl "https://ecodorpen-nieuws.bbss.to/api/deepdive?status=open" -H "Authorization: Bearer $TOKEN"
curl -X POST https://ecodorpen-nieuws.bbss.to/api/deepdive/answer \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"id":"<id>","html":"<p>Uitleg…</p>"}'
curl -X DELETE "https://ecodorpen-nieuws.bbss.to/api/items?url=https://voorbeeld.nl/artikel" \
  -H "Authorization: Bearer $TOKEN"
```

KV is uiteindelijk consistent; wijzigingen kunnen tot ongeveer 60 seconden duren voordat ze overal zichtbaar zijn.

## Deployen

```bash
npx wrangler secret put TOKEN
npx wrangler deploy
```

De bestaande KV-namespace staat in `wrangler.toml`. Niet opnieuw aanmaken als je dezelfde berichten wilt houden.

## SEO

`/robots.txt` en `/sitemap.xml` wijzen naar https://ecodorpen-nieuws.bbss.to. Pagina's hebben een canonical-link naar die url. De API werkt op beide hosts.
