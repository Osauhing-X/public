# Paketi API dokumentatsioon

**Arenduseelvaade.** `api.yaml` failiformaat on kasutuselevõtul. API automaatseks kuvamiseks on vajalik seda toetav Core’i versioon.

Rakenduse (Application), mooduli (Module), integratsiooni (Integration), teenuse (Service) või lisandmooduli (Addon) kausta saab lisada valikulise `api.yaml` faili `manifest.json` kõrvale. Valikuline fail kirjeldab olemasolevaid HTTP API otspunkte, et teistel arendajatel oleks lihtsam oma pakette sellega siduda. Fail ei ole paketi paigaldamiseks ega toimimiseks kohustuslik. Core kuvab faili olemasolul paketi detailvaates eraldi **API** jaotise. Kui faili pole, ei kuvata ka jaotist.

## Näide

```yaml
/api/orders:
  GET:
    description: Get orders
    respond:
      - id: int4
        status: done | wait | query
  POST:
    description: Create an order
    headers:
      Content-Type: application/json
    body:
      product:
        type: string
      quantity: int4
    respond:
      success: true | false
      id: int4

/api/update:
  POST:
    description: Update branch
    body:
      branch: live | dev
      group:
        type: int8
      force: true | false
    respond:
      success: true | false
      id: int4
```

Näites olevad otspunktid on illustratiivsed, mitte Workspace’i sisseehitatud API-d.

## Faili struktuur

| Väli | Tähendus |
| --- | --- |
| Path | API otspunkti aadress, nt `/api/orders`. |
| Method | HTTP meetod: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` jne. |
| `description` | Mida toiming teeb. |
| `headers` | Valikuline: ainult vajalikud päringu päised. Salajasi väärtusi ei lisata. |
| `body` | Valikuline: päringu sisendandmed. Sisendita päringul jäta välja. |
| `respond` | Oodatav väljund, sealhulgas objektid ja nimekirjad. |

Väljade nimed määrab arendaja ise. `type: string` või tuntud andmetüübi lühivorm, nt `id: int4`, kirjeldab nõutud vormingut. Märk `|` eraldab kindlaid lubatud väärtusi, näiteks `branch: live | dev` või `success: true | false`. Need on Workspace’i kokkulepped YAML-i peal, mitte YAML-i enda enum-tüübid. Andmetüübid peavad vastama päriselt edastatavate andmete vormingule, eriti suurte täisarvude puhul.

## Tundlikud päised

Päised võivad päringuti erineda. Kirjelda vajalikku päist ilma selle tegelikku väärtust avaldamata.

```yaml
headers:
  Authorization:
    type: string
    secret: true
```

Kavandatud `secret: true` märgend tähistab tundlikku välja ega päri salvestatud saladust. Ära lisa faili päris tokeneid, API-võtmeid, paroole, privaatseid andmeid ega Environmenti väärtusi.

## API jaotis Core’is

API jaotis kuvab lugemiseks meetodid, aadressid, kirjeldused, deklareeritud päised ja sisendi ning oodatavad väljundid. Pakettide API-d on mõeldud Workspace’i sisesteks ühendusteks. Väliseks ligipääsuks tuleb luua vastav Applicationi liides või seadistada konkreetsele otspunktile tunnel koos vajaliku autentimise ja ligipääsukontrolliga. Fail ei loo otspunkte, ei käivita päringuid, ei aktiveeri pakette ega anna ligipääsuõigusi. Tegeliku toimimise määravad serveri töötlejad ja kinnitatud ühendused. Sisemist moodulitevahelist liidest ei tohi kirjeldada avaliku HTTP API-na.

Vaata lisaks [paketi struktuuri](/et/docs/package-structure) ja [YAML-i spetsifikatsiooni](https://yaml.org/spec/1.2.2/).
