# Loo oma esimene Workspace’i moodul

Ehita midagi, mida saad kahe minutiga proovida: ühe paigalduse privaatne loendur. Vajuta **Add one**, laadi leht uuesti ning number peab alles olema. Paigalda teine koopia ja see peab algama nullist. Sama lugemise, kontrolli ja kirjutamise loogikaga saad hiljem arvestada näiteks töövahendite ülevaatusi või tööjärjekorra seisu, ilma et kasutajaliides pääseks andmefailidele otse ligi.

## Kolm faili ja README

Loo `modules/example-counter/` kausta `README.md`, `manifest.json`, `server/data.mjs` ja `ui/index.html`. Sõltuvusi ega välist teenust pole vaja. `.mjs` tõttu käsitleb Node’i käituskeskkond töötlejat ES-moodulina ning siin pole eraldi `package.json`-i vaja. Vaata ka [paketi struktuuri](/et/docs/package-structure).

### manifest.json

```json
{
  "schema_version": 2,
  "id": "example-counter",
  "kind": "module",
  "version": "1.0.0",
  "name": "Example Counter",
  "description": "A private counter using Core-owned instance persistence.",
  "environment": [],
  "runtime": {
    "type": "none"
  },
  "ui": {
    "document": "ui/index.html",
    "data": {
      "entry": "server/data.mjs",
      "export": "manage"
    }
  },
  "cron": []
}
```

### server/data.mjs

```js
export function manage({ payload }) {
  const count = Number.isSafeInteger(payload.state?.count) ? payload.state.count : 0;
  if (payload.operation === 'read') return { result: { count } };
  if (payload.operation !== 'write' || payload.body?.action !== 'increment') {
    throw new Error('Unsupported counter operation.');
  }
  if (count >= 1000000) throw new Error('Counter limit reached.');
  const state = { count: count + 1 };
  return { state, result: state };
}
```

### ui/index.html

```html
<!doctype html>
<html lang="en"><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Example Counter</title>
<h1>Example Counter</h1><p id="value" role="status">Loading…</p>
<button id="increment" type="button" disabled>Add one</button>
<script>
let sequence = 0;
const waiting = new Map();
function request(method, body) {
  return new Promise((resolve, reject) => {
    const id = ++sequence;
    const timer = setTimeout(() => {
      waiting.delete(id); reject(new Error('Result not confirmed. Reload before retrying.'));
    }, 45000);
    waiting.set(id, { resolve, reject, timer });
    parent.postMessage({ type: 'workspace:request', id, method, body }, '*');
  });
}
addEventListener('message', event => {
  if (event.source !== parent || event.data?.type !== 'workspace:response') return;
  const pending = waiting.get(event.data.id);
  if (!pending) return;
  waiting.delete(event.data.id); clearTimeout(pending.timer);
  if (event.data.status >= 400) pending.reject(new Error(event.data.result?.error || 'Failed'));
  else pending.resolve(event.data.result);
});
const button = document.getElementById('increment');
const value = document.getElementById('value');
function display(result) { value.textContent = String(result.count); }
button.onclick = async () => {
  button.disabled = true;
  try { display(await request('POST', { action: 'increment' })); button.disabled = false; }
  catch (error) { value.textContent = error.message; }
};
request('GET').then(result => { display(result); button.disabled = false; })
  .catch(error => { value.textContent = error.message; });
</script></html>
```

## Kuidas päring kohale jõuab?

1. Kasutajaliides töötab eraldatud päritoluga iframe’is. See saadab ülemisele raamile tunnusega `workspace:request` sõnumi ja kontrollib, et vastav `workspace:response` tuli samalt raamilt. `*` on siin eraldatud päritoluga raami tõttu; see ei tähenda, et tohib aktsepteerida suvalist saatjat või sõnumisse saladusi lisada.
2. Core kontrollib ligipääsu ning kutsub deklareeritud andmetöötlejat. Töötleja saab toimingu, sisendi ja paigalduse olemasoleva oleku. Sisendi sobivuse kontroll on paketi ülesanne. Brauser ei saa ligipääsu failisüsteemile ega administraatori küpsistele.
3. Lugemine tagastab ainult `{result}`. Kirjutus võib tagastada `{state, result}` ning Core salvestab oleku revisjoni kontrollides. Aegunud kirjutuspäringu järel laadi vaade uuesti ja kontrolli tulemust enne kordamist.

## Veendu, et näide töötab

- Paigalda pakett **Library → Modules** kaudu. Ava moodul, vajuta nuppu ning laadi leht uuesti.
- Paigalda teine koopia ja veendu, et selle loendur on eraldi. Keelatud toiming ei tohi kumbagi väärtust muuta.
- Proovi klaviatuuri ja kitsast vaadet. Core joondab eeldatud sisuala keskele, kuid paindlik paigutus jääb mooduli tööks. Kalender või töölaud võib teadlikult valida `ui.content_width: "full"`.

Edasi: [ühenda teine moodul või kasuta integratsiooni piiratud toimingut](/et/docs/connect-packages).

**Järgmine samm arenduseelvaates:** [Lisa sellele loendurile privaatne lugemis-API, juhend ja külgriba vahekaart](/et/docs/package-extensions). Näide loeb sama salvestatud väärtust, andmata tarbijale selle muutmise õigust.
