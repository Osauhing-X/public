# Lisa Workspace’i paketile juhend, külgriba ja API

> **Core’i arenduseelvaade.** Selle lehe kaustastruktuur ja näited on mõeldud arendusversioonile, mitte praegu avaldatud Core’i image’ile. Avaldatud versioonis alusta [mooduli õpetusest](/et/docs/create-module) ja [manifestis deklareeritud toimingute näidetest](/et/docs/connect-packages). Katseta neid täiendusi eraldi Core’i paigalduses.

Võta aluseks mooduliõpetuse privaatne loendur. Jäta alles selle manifest, põhivaade ja salvestatud olek. Lisa abi vahekaart, juhend ja lugemis-API, mis tagastab ainult loenduri praeguse väärtuse. Kõik kolm laiendust on valikulised: võid kasutada ka ainult üht kausta.

```text
modules/example-counter/
  manifest.json
  README.md
  server/data.mjs
  ui/index.html
  read/start.md
  sidebar/counter-help/index.html
  sidebar/counter-help/tab.json
  api/count/index.mjs
  api/count/output.md
```

## Vali sisule õige koht

| Mida lisad? | Kuhu see läheb? |
| --- | --- |
| Vaade, milles põhitöö käib | Manifesti `ui.document`, kui paketil on Core’is põhivaade. Moodulil määrab `ui.tab_label` `#custom-view` lingi sildi. Kui põhivaadet pole, jätab Core lingi kuvamata. |
| Abi, filtrid või abistav loend | `sidebar/<tab>/index.html`. Core lisab eraldi vahekaardi selle paketi infolehe külgribale. |
| Paigaldus- või kasutusjuhend | Markdown, PDF või DOCX kaustas `read/`. Leitud juhendid ilmuvad **Information** jaotises. Toetatud on ka juurkausta, `docs/` ja API juhendid. |
| Paketi koodist arvutatud lugemistulemus | `api/<endpoint>/index.mjs` või sobiv `index.js`; samasse kausta võib lisada vastuse kirjelduse `output.md`. |

**Mooduli** põhitoimingud jäta põhivaatesse, külgribale pane abitoimingud. **Integratsiooni** ja **teenuse** juhendid sobivad seadistuse ja piirangute kirjeldamiseks; võtmeid kasutavad toimingud deklareeri eraldi, kindlate õigustega. **Rakenduse** avalikud veebifailid hoia veebijuures. Need Core’i kaustad pane manifesti kõrvale, avalikust veebijuurest välja. `api/` lisamine ei anna staatilise lehe brauserikoodile serveri võtmeid ega ava avalikku API-t. **Lisandmooduli** puhul kasuta neid kaustu ainult seal, kus Core’i funktsioon neid toetab: kausta lisamine ei registreeri uut Core’i võimekust.

## Kavandatud: töölauavidinad ja ajastatud tööd

`widgets/` ja `cron/` on kavandatud valikuliste kaustadena kõigi viie paketitüübi (moodul, integratsioon, teenus, rakendus ja lisandmoodul) jaoks. Kumbki asub **konkreetse paketi juurkaustas**, faili `manifest.json` kõrval, mitte paketiallika ühises juurkaustas. Staatilise rakenduse puhul jäävad mõlemad kaustad avalikust veebijuurest välja.

| Kaust | Milleks see on mõeldud? |
| --- | --- |
| `widgets/` | Vidinad, mida kasutaja saab lisada oma `/portal`-i töölauale. Näiteks tellimuste mooduli vidin kuvab kasutajale nähtavate avatud tellimuste arvu. Paketi paigaldamine ei lisa vidinat automaatselt kõigile kasutajatele. |
| `cron/` | Paketi ajastatud tööd. Näiteks integratsioon võiks värskendada laoseisu kord tunnis. Ajastatud töö käib taustal, mitte töölaual, ega vaja avatud brauserit. |

**Veel kasutusele võtmata.** Kausta lisamine üksi ei registreeri vidinat, ei käivita tööd ega anna ligipääsu andmetele. Failivorming, ajastuse seadistamine ja õiguste täpne leping täpsustuvad enne toe avaldamist. Praegune Core toetab juba kindlatel tingimustel manifesti `cron` väljal deklareeritud töid. Need töötavad edasi samamoodi: kavandatud muudatus puudutab ühist paketikausta, mitte ajastamist ennast. Vt ka [paketi struktuuri juhendit](/et/docs/package-structure).

## Lisa külgribale vahekaart ja paketile juhend

Salvesta JSON faili `sidebar/counter-help/tab.json` ja HTML faili `sidebar/counter-help/index.html`.

```json
{"label":"Counter help"}
```

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Counter help</title>
<main>
  <h1>Counter help</h1>
  <p>Use Add one in the main view. Each installation keeps its own count.</p>
</main>
</html>
```

Ava paigaldatud loendur kohaliku administraatorina. **Counter help** avaneb viitega `#aside:counter-help`. See ei ole loenduri põhivaate link. Külgriba enda loob Core, sinu sisu kuvatakse eraldatud raamis. Ära lisa oma raami teist külgriba ega jäta põhitööks vajalikku ainsat nuppu vahekaardi sisse. Kui vahekaart vajab põhivaate hetkeseisu, küsi see avamisel: Core võib sulgemisel vahekaardi raami eemaldada.

Failis `read/start.md` kirjelda loenduri kasutamist ja lisa Markdowni link tekstiga **Loenduri vastus** ja suhtelise sihiga `../api/count/output.md`. Suhteline link teisele leitud dokumendile avaneb paketi infolehel. Juhendi otseviide paketilehelt on `#document:read%2Fstart.md`. Kui Core sihtdokumenti ei leidnud, jääb link tekstiks. Hoia juhendid kuni kaheksa kaustataset kausta `read/` all ja väldi suuri manuseid.

## Lisa loendurile lugemis-API

Otspunkti tunnus on 1–63 märki ja algab väiketähe või numbriga. Järgnevad märgid võivad olla ka side- või alakriipsud. Core eelistab faili `index.mjs` ja otsib selle puudumisel faili `index.js`. Ekspordi vaikefunktsioon ning tagasta JSON-iga ühilduv tulemus. Selle näite puhul ei pea moodul lisama manifesti `api` kirjet. Deklareeritud toimingutel ja reserveeritud `files` ning `crud` radadel on eesõigus. Mooduli 30 toimingu piir arvestab nii deklareeritud kui ka automaatselt leitud toiminguid.

```js
// api/count/index.mjs
export default function count({ payload }) {
  const value = payload.state?.count;
  return { count: Number.isSafeInteger(value) && value >= 0 ? value : 0 };
}
```

Salvesta faili `api/count/output.md`:

```md
# Count

Returns the current count for this installation. A new counter starts at zero.

Example: `{"count":3}`. The action does not change the count.
```

Töötleja tagastab ainult väikese osa sihtpaigalduse olekust. Töötlejal pole teenuse võtmeid ja see ei muuda olekut. Vaata jaotisest **Information → API endpoints** paigaldatud eksemplari täpset aadressi. Sisselogitud kohalik administraator saab seda proovida testpaigalduse Core’i lehe brauserikonsoolis:

```js
// Run from the signed-in Core page in your own test installation.
const instance = 'REPLACE_WITH_INSTALLED_INSTANCE_ID';
const response = await fetch('/@_packages/' + encodeURIComponent(instance) + '/api/count', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({})
});
if (!response.ok) throw new Error('Count request failed: ' + response.status);
console.log(await response.json());
```

Brauseris peab juba olema kehtiv kohaliku administraatori sessioon. See on Core’i haldusliides, mitte välise veebilehe avalik API. POST-päringu keha peab olema JSON-objekt ja alla 64 000 baidi. Kasuta paigaldatud eksemplari ID-d, mitte manifestis olevat paketi ID-d.

## Loe loendurit teisest moodulist

Lisa järgmine väli **tarbija** manifesti, mitte loenduri manifesti:

```json
{"modules":[{"id":"example-counter","actions":["count"]}]}
```

Vali tarbija seadistuses **Module API connections** alt konkreetne loenduri paigaldus ja kinnita toiming `count`. Mõlemad moodulid peavad olema töövalmis ja toetatud allikakontekstis. Ühe paigalduse luba ei laiene teistele. Tarbija eraldatud raamis:

```js
// Call this from the consuming module's sandboxed UI, with a unique request ID.
function readCount(id) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      window.removeEventListener('message', receive);
      reject(new Error('Count request timed out'));
    }, 10000);

    function receive(event) {
      const reply = event.data;
      if (event.source !== parent || reply?.type !== 'workspace:response' ||
          reply.id !== id) return;
      clearTimeout(timer);
      window.removeEventListener('message', receive);
      if (reply.status !== 200) return reject(new Error('Count request failed'));
      resolve(reply.result.result.count);
    }

    window.addEventListener('message', receive);
    parent.postMessage({
      type: 'workspace:request', id, method: 'POST', resource: 'module-api',
      body: { module: 'example-counter', action: 'count', payload: {} }
    }, '*');
  });
}
```

Kutsu näiteks asünkroonses funktsioonis `await readCount(++sequence)`, kus `sequence` on sama raami päringute ühine loendur. Kuva tulemus tekstina. Ära pane raami koodi paroole, sessiooniküpsiseid ega rakenduse võtmeid. Vastuse kuulaja kontrollib saatnud raami ja päringu tunnust.

**Faililuba on eraldi.** Toimingu `count` luba ei anna tarbijale vaikimisi failide lugemisõigust. Kui seda on vaja, luba sihtmoodulis lisaks kinnitatud ühendusele **Settings → Data access**. See annab lugemisõiguse sihtmooduli `data/` alale, mitte kirjutusõigust ega ligipääsu paigaldatud koodile või privaatsele olekule. Faili allalaadimiseks asenda silla päringus `payload` väljaga `files: { path: 'report.csv', download: true }`; eduka vastuse baidid asuvad väljal `event.data.result.bytes`. Kasuta suhtelist rada. Lülita faililuba välja, kui ühendus peab lubama ainult toiminguid.

## Katseta paigaldatud koopiat

1. Paigalda või uuenda arenduspakett testandmetega. Ava **Information**, järgi juhendis olevat linki ning kontrolli, et **API endpoints** kuvab toimingu `count` vastuse kirjelduse.
2. Ava ja sule **Counter help** klaviatuuriga. Proovi kitsast ja laia vaadet, heledat ja tumedat teemat ning kontrolli, et loendurit saab kasutada ka suletud külgribaga.
3. Suurenda loendurit ja kontrolli, kas API tagastab uue väärtuse. Teise paigalduse väärtus peab jääma eraldi. Tarbija päring peab enne loa andmist ja pärast eemaldamist ebaõnnestuma. Kui katsetad faile, kontrolli, et **Data access** väljalülitamine peatab faililugemise, kuid kinnitatud `count` toiming töötab edasi.
4. Staatilise rakenduse puhul kontrolli, et paigaldatud `api/`, `read/` ja `sidebar/` jäävad avalikust veebijuurest välja. Vaata paigaldatud koopiat ka pärast uuendust, eriti varem imporditud veebilehtede puhul.

Vaata ka: [paketi struktuur](/et/docs/package-structure), [loo integratsioon](/et/docs/create-integration), [loo rakendus](/et/docs/create-application), [ühenda paketid](/et/docs/connect-packages).

[Paketitüüpide käsiraamat](/et/docs/package-types) võrdleb kõiki viit tüüpi. [Add-on’i laienduskohtade juhend](/et/docs/addon-extension-points) selgitab, mis kuulub Core’i põhivaadetesse ja mis jääb paketi enda lehele.

Enne paketi jagamist vaata [testimise ja tõrkeotsingu juhendit](/et/docs/test-package).
