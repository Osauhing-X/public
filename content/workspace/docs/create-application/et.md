# Loo Workspace’i peale veebileht või -rakendus

Vali lihtsaim käitusviis. Hinnakiri, tooteleht või abileht võib olla tavaline HTML. Kui klient peab sisse logima, vormiandmeid salvestama või integratsioonist andmeid küsima, vajad serveripoolset lahendust. Mõlemad töötavad sinu Core’i paigalduses.

## Variant A: staatiline HTML

Loo `applications/example-static/` kausta `README.md`, `manifest.json` ja `public/index.html`. HTML võib alguses olla nii väike: `<!doctype html><meta charset="utf-8"><title>Minu leht</title><h1>Minu leht</h1>`. Kohaliku katse manifest:

```json
{"schema_version":2,"id":"example-static","kind":"application","version":"1.0.0","name":"Example Static","environment":[],"exposure":{"mode":"port"},"runtime":{"type":"static","port":4180,"document_root":"public","healthcheck":{"path":"/"}},"cron":[]}
```

Node’i käivitusfaili, npm-i paigaldust ega ehituskäsku pole vaja. Core serveerib `runtime.document_root` kaustast toetatud avalikke faile. Kaustas peab olema `index.html`. Pane sinna ainult külastajatele mõeldud failid. Kaustasisu loendit ja tundmatuid failivorminguid ei serveerita, kuid see pole põhjus hoida privaatseid faile avalikus kaustas. Core’i aadressi alamteel toimimiseks kasuta näiteks `./assets/site.css`, mitte `/assets/site.css`. Staatiline rakendus ei saa keskkonnasaladusi ega serveripoolse integratsioonivõtme õigust.

## Variant B: hallatud Node’i protsess

Loo `applications/example-site/` kausta `README.md` ja allolevad failid. Näitel pole npm-sõltuvusi ning see ei loo sisselogimist ega andmehoidlat.

### manifest.json

```json
{
  "schema_version": 2,
  "id": "example-site",
  "kind": "application",
  "version": "1.0.0",
  "name": "Example Site",
  "description": "A minimal dedicated-port Node website.",
  "exposure": {
    "mode": "port"
  },
  "environment": [],
  "runtime": {
    "type": "node",
    "command": [
      "node",
      "server/index.mjs"
    ],
    "port": 4180,
    "restart": "on-failure",
    "healthcheck": {
      "path": "/health"
    }
  },
  "cron": []
}
```

### server/index.mjs

```js
import { createServer } from 'node:http';
const port = Number(process.env.PORT);
if (!Number.isInteger(port)) throw new Error('Core must supply PORT.');
createServer((request, response) => {
  if (request.url === '/health') {
    response.writeHead(200, { 'Content-Type': 'text/plain' }); return response.end('ok');
  }
  if (request.method !== 'GET' || request.url !== '/') {
    response.writeHead(404); return response.end('Not found');
  }
  response.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
  response.end('<!doctype html><title>Example Site</title><h1>Hello from Workspace</h1>');
}).listen(port, process.env.HOST || '127.0.0.1');
```

Kasuta rakendusele antud `HOST`-i ja `PORT`-i. Manifesti port on esialgne soov: teine paigaldus võib saada teise vaba pordi. Node’i rakendusele antakse ka paigalduse andmete jaoks `APPLICATION_DATA_PATH` ning deklareeritud seadete jaoks `APPLICATION_SETTINGS`. Piiratud integratsioonikõne puhul jäta saadud `CORE_URL` ja `CORE_APPLICATION_TOKEN` serverikoodi; vaata [pakettide ühendamist](/et/docs/connect-packages). Raamistikku kasutades hoia ehitatud sisu paketi sees, Node’i käivitusfail paketi suhtelisel teel ning vajadusel lisa lukufail ja manifesti npm-i või Node’i argumentidega käskude loendid.

## Katseta kohalikult enne avaldamist

1. Paigalda **Library → Applications** kaudu. Käivita rakendus, kontrolli Open linki ja tervisekontrolli, lae pilt või CSS ja proovi ka taaskäivitust.
2. `internal` režiim kasutab autentimisega Core’i aadressi, mitte eraldi avalikku majutust; katseta rakendust sellel teel. `port` režiim lubab otseühenduse, kui host seda lubab. Manifest ei loo DNS-kirjet, pordikaardistust ega tulemüürireeglit.
3. Kui vajad avalikku lehte, jätka [veebilehe avaldamise juhendiga](/et/docs/landing-page) ja testi täpsel domeenil väljalogitud kasutajana. Töötav tervisekontroll ei tõenda veel õiguste korrektsust. Rakendust käitab Core; ära eelda igale rakendusele eraldi Dockeri konteinerit.

Vaata ka [pakettide struktuuri](/et/docs/package-structure).

**Arenduseelvaade:** Core’i `api/`, `sidebar/` ja `read/` pane manifesti kõrvale, staatilise veebijuure alt välja. [Paketi laienduste juhend](/et/docs/package-extensions) selgitab, mis vahe on Core’i paketi liidesel ja avaliku veebilehe failidel.
