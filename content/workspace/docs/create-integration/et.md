# Loo väike Workspace’i integratsioon

Anna ühele ühendusele üks selge ülesanne. Näiteks enne lao API kasutamist loo olekukontroll, mis näitab, kas vajalik seade on üldse olemas. Selles näites ei tehta ühtki välispäringut ega tagastata seadistuse väärtust. Päris teenusepäringu saad järgmise sammuna lisada ja eraldi proovida.

## Deklareeri toiming

Loo `integrations/example-service/` kausta `manifest.json` ja `server/actions.mjs`. Lisa `README.md`, `CHANGELOG.md` ning kirjelda toimingut failis `api/README.md`: sisendvälju pole, väljundis on üks tõeväärtus, toiming ei muuda andmeid ja vajab teadlikult valitud teenuseühendust. Vaata ka [paketi struktuuri](/et/docs/package-structure).

### manifest.json

```json
{
  "schema_version": 2,
  "id": "example-service",
  "integration_id": "com.example.service",
  "kind": "integration",
  "version": "1.0.0",
  "name": "Example Service",
  "description": "A minimal declared server action.",
  "environment": [
    {
      "key": "EXAMPLE_SERVICE_KEY",
      "required": false,
      "secret": true,
      "description": "Optional example credential; never returned to the browser."
    }
  ],
  "actions": [
    {
      "id": "connection-status",
      "requires_binding": true,
      "module_read": true,
      "entry": "server/actions.mjs",
      "export": "connectionStatus"
    }
  ],
  "runtime": {
    "type": "none"
  },
  "cron": []
}
```

### server/actions.mjs

```js
export function connectionStatus({ environment }) {
  return { configured: Boolean(environment.EXAMPLE_SERVICE_KEY) };
}
```

`configured: true` tähendab üksnes seda, et Core andis seadistuse kaasa. See ei kinnita, et võti on õige, API vastab või kontol on vajalikud õigused. Mõlema tulemuse proovimiseks saad näites jätta välja tühjaks või kasutada ühekordset testväärtust.

## Kontrolli aadressi ja vali paigaldatud ühendus

Ava paigaldatud integratsioonis **API endpoints** ning kasuta seal kuvatud täpset aadressi. GitHubi pakett võib näidata `github:your-org/example-service`; Core tuletab avaldaja paigaldatud allikast, mitte paketi `author` väljast. Süsteemi pakett võib näidata `core:workspace/…`. ZIP- või võrguallika avaldaja aadress `domain:…` eeldab domeeni omandi kontrolli; manifesti `domain` väli üksi ei tõenda omandit. Valikuline `api_id` muudab aadressi lõpuosa, mitte olemasoleva paketi ID-d. Vana lepingu kasutamisel hoia vajalik püsiv nimeruumiga `integration_id` alles.

Tarbija deklareerib aadressi ja toimingu `connection-status` ning administraator valib **Service connections** alt konkreetse paigalduse. Aadress ei vali kontot ega anna päranduseks saladusi. Näite toiming nõuab teadlikku sidumist ning lubab mooduli lugemisviisi. Vaata [pakettide ühendamise juhendit](/et/docs/connect-packages).

## Lisa päris teenusepäring

Kasuta dokumenteeritud kindlat teenuse aadressi, kontrolli sisendit, sea ajalimiit, kontrolli vastuse olekut ja tagasta ainult vajalikud väljad. Ära tagasta kogu keskkonda ega jaga seda brauseriga. Enne kirjutava, kulu tekitava või sõnumeid saatva toimingu lisamist otsusta, kus kasutaja kinnitab toimingu ja kuidas korduspäringuid käsitletakse. Proovi sidumata teenust, keelatud toimingut, puuduvat seadet ja edukat kõnet testkontoga.

**Arenduseelvaade:** [Paketi laienduste juhend](/et/docs/package-extensions) näitab, kuidas lisada `read/` kasutusjuhendeid ja paketile oma külgriba vahekaart. Teenuse võtmeid vajava töö jaoks jäta alles ülal kirjeldatud deklareeritud toiming. Kaustapõhine lugemis-API ei asenda piiratud õigustega integratsioonilüüsi.
