# Ühenda paketid ilma paroole jagamata

Vali ühendus selle järgi, mida lahendus teeb. Näiteks tahab ladu teada vaba kogust, kontor tahab kontrollida tarnijaühenduse seadistust ning klient näeb ainult avalikuks mõeldud saadavust. Need on kolm eri ülesannet. Ühendus ei anna vaba ligipääsu teise paketi andmetele või seadetele.

| Mida vaja on? | Millist liidest kasutada? |
| --- | --- |
| Moodul loeb teisest moodulist selle lubatud laoseisu | **Module API connections** |
| Mooduli privaatne vaade käivitab integratsiooni toimingu | **Service connections** ja mooduli Core’i sild |
| Node’i rakendus kutsub integratsiooni toimingut | **Service connections** ja serveripoolne rakenduse lüüs |
| Moodul lisab sobiva veebirakenduse lehele sisu | Rakendusega sidumine ja veebirakenduse toetatud sisuimport |

## Moodul loeb teisest moodulist

Avaldatud Core’is kasuta allolevat manifestis deklareeritud toimingut. [Arenduseelvaate juhend](/et/docs/package-extensions) lisab kaustapõhise lugemis-API ja selgitab, millal on vaja eraldi faililuba.

Laomoodul lubab kasutada ainult manifestis kirjeldatud lugemistoimingut:

```json
{"api":[{"id":"stock-count","mode":"read","entry":"api/stock.mjs","export":"stock"}]}
```

```js
// api/stock.mjs
export function stock({ payload }) {
  const count = payload.state?.stock;
  return { available: Number.isSafeInteger(count) && count >= 0 ? count : null };
}
```

Tarbija lisab oma manifesti `"modules": [{"id":"inventory","actions":["stock-count"]}]`. Kohalik administraator valib **Module API connections** alt konkreetse sobiva paigalduse ja kinnitab lugemisõiguse. Mooduli vaade kasutab Core’i silda, mitte suvalist aadressi:

```js
parent.postMessage({
  type: 'workspace:request', id: 1, method: 'POST', resource: 'module-api',
  body: { module: 'inventory', action: 'stock-count', payload: {} }
}, '*');
```

Kontrolli vastuse tunnust ja saatnud raami nii, nagu [mooduli näites](/et/docs/create-module). Mõlemad moodulid peavad olema töövalmis, lubatud ja samast allikarühmast. Core salvestab ka mõlema rakenduse konteksti; mooduli liigutamine muudab loa kehtetuks. Töötleja saab sihtmooduli enda oleku ja tühja keskkonna. Selle liidese kaudu ei kirjutata ega looda avalikku API-t.

## Moodul kasutab integratsiooni

Kasuta integratsiooni paigalduses **API endpoints** all kuvatud kontrollitud aadressi, näiteks `github:your-org/example-service`. Lisa manifesti `"module_service_gateway": 1` ning `integrations[]` alla sõltuvus ainult vajaliku toiminguga. `ui.provider_actions[]` alla lisa näiteks `{"id":"check-connection","integration_id":"github:your-org/example-service","action":"connection-status"}`. Moodul vajab `ui.data` töötlejat. Vali **Service connections** alt õige paigaldatud pakett. Mooduli tavapärase silla POST-päringu keha on `{"action":"provider","operation":"check-connection","payload":{}}`. Andmetöötleja saab `integration-result` vastusest võtta näiteks [integratsiooni näites](/et/docs/create-integration) tagastatud tõeväärtuse. Keeldumine või aegumine ei ole edukas kontroll.

Iga toiming peab lubama vajalikku mooduli ligipääsuviisi. Kui deklaratsioonis kasutatakse Module API fikseeritud lugemissisendeid, peab teenuse toimingul olema `requires_binding: true` ja `module_read: true`; sisendid valitakse manifestis, mitte brauseris. Üldine teenusepäring pole sellega automaatselt lubatud.

## Node’i rakendus kutsub integratsiooni serverist

Lisa rakenduse manifesti kontrollitud aadress ja lubatud toimingud ning vali **Service connections** all õige integratsiooni paigaldus. Avaldaja aadressiga lüüsi jaoks lisa `"integration_gateway": 1`. Saada **rakenduse serverikoodist** JSON-päring aadressile `CORE_URL/@_integrations/call` päistega `Authorization: Bearer <CORE_APPLICATION_TOKEN>` ja `Content-Type: application/json`. Näidiskeha:

```json
{"provider":"github:your-org/example-service","action":"connection-status","payload":{}}
```

Loe `result` välja ainult õnnestunud vastusest. Kasuta Core’i poolt rakenduse keskkonda antud aadressi ja võtit, mitte kliendi sisestatud aadressi või brauserile jagatud võtit. Staatiline rakendus ei saa serveripoolse lüüsi võtit. Toetatud vana nimeruumiga `integration_id` ei möödu õiguste kontrollist ega vali teenusekontot automaatselt.

## Hoia avalik sisu eraldi

Sobiv veebirakendus võib lubada moodulil lehele sisu lisada, näiteks nimega `application_imports` kirje kaudu. Seo moodul konkreetse rakendusega ainult siis, kui see toetab vastavat liidest. Ühilduvusdeklaratsioon ega märgend `[import:booking]` ei loo ise ühendust. Avalik eksport tagastab ainult avaldamiseks mõeldud väljad; kasutaja sisend tuleb kuvamisel turvaliselt tekstina esitada. Ära jaga saladusi, privaatseid kirjeid, sisemärkmeid ega lõpetamata andmeid.

Katseta lubatud ja keelatud toimingut, puuduvat ühendust ning väljalogitud kasutaja vaadet. Paketi, ühendusprofiili või rakenduse konteksti muutus võib vajada uut kinnitust. Hoia pakettide versioonid eraldi.
