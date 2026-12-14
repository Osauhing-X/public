# Add-on: kuhu ja kuidas Core’i funktsiooni lisada?

Add-on on eraldi paigaldatav pakett. Sellel võib olla oma haldusleht **Library → Addons** all. Kui lisand peab ilmuma ka väljapoole oma lehte, peab Core seda kohta ja funktsiooni juba toetama. Vahe on oluline: paketi külgriba vahekaart ning kogu Workspace’i menüüsse ilmuv link on kaks eri asja.

## Vali laiendus selle järgi, kus sisu peab ilmuma

| Soovitud koht või tulemus | Kasutatav lahendus |
| --- | --- |
| Add-on’i enda seadistus, logid või juhend | Kasuta selle paigalduse lehte **Library → Addons → View**. Kirjelda seadistus ja õigused paketi README-s; ära loo selle jaoks uut süsteemiseadete lehte. |
| Abi või filtrid ühe paketi lehe külgribal | Kasuta arendusversioonis paketi enda `sidebar/<tab>/index.html`. Vahekaart avaneb ainult selle paketi lehel. See ei vaja natiivset Add-on’i funktsiooni. Vaata [paketi laienduste näidet](/et/docs/package-extensions). |
| Korduvkasutatav plokk automaatika koostajas | Kasuta toetatud mooduli või integratsiooni automaatikaplokki. Add-on annab Core’ile koostaja; eraldi pakett annab sellele oma valdkonna toimingu. |
| Sisu oma veebirakenduse kindlas osas | Kui rakendus toetab sisuimporti, kasuta [kokkulepitud importi](/et/docs/connect-packages). Paigutuse otsustab rakendus oma impordikohas, mitte Add-on Core’i menüüs. |
| Uus ühine menüüpunkt, süsteemiseadete vahekaart või Core’i käitumine | Kasuta Core’is juba rakendatud natiivset funktsiooni. Kui vajalikku kohta ei ole, lisa esmalt tugi Core’i. |

`ui.tab_label` nimetab mooduli enda põhivaate lingi. See ei muuda paketi külgriba vahekaardi nime ega registreeri kogu süsteemi menüüpunkti. `contributes` ei anna õigust asendada Core’ile kuuluvat aadressi või sisestada HTML-i süsteemi haldusvaatesse.

## Näide: kuidas Automations ilmub Work-menüüsse

[Ametliku Automations Add-on’i manifestis](https://github.com/Osauhing-X/workspace_public_bundles/blob/workflow/addons/automations/manifest.json) on muu hulgas:

```json
{
  "kind": "addon",
  "core_features": ["automations"],
  "runtime": { "type": "none" }
}
```

See on arendusharu manifesti väljavõte, mitte uue Add-on’i paigaldusnäidis ega kinnitus, et see versioon on avaldatud.

1. Core teab juba tunnust `automations`, selle vaadet ja kohta **Work → Automations**. Manifestis ei valita menüü asukohta. Vaadet teenindab Core, mitte eraldi veebiserver Add-on’i sees.
2. Administraator paigaldab sobiva ametliku Add-on’i ja lubab selle. Core arvestab paigalduse valmisolekut ning võimalikke litsentsipiiranguid. Paigaldatud, kuid keelatud või mittetöökorras pakett ei lülita funktsiooni sisse.
3. Lubatud funktsiooni korral lisab Core vastava navigeerimiskirje. Kui omanik keelab või eemaldab Add-on’i, kaob selle funktsiooni kirje. Kui mitu aktiivset paketti nõuavad sama natiivset tunnust, jäetakse konfliktne funktsioon välja, mitte ei valita juhuslikku paketti.
4. Sama tunnuse kopeerimine teise paketti ei loo uut vaadet ega asenda ametliku paketi allika kontrolli. Core’i teadaolevate `core_features` tunnuste hulgas on `automations`, `mcp` ja `preferences`. Tunnuse olemasolu validaatoris ei tähenda, et vastav pakett on igas image’is kaasas või selles paigalduses saadaval.

## Kui vajalikku laienduskohta veel pole

Näiteks tahad lisada **System → Settings** alla hoolduse vahekaardi. Täna ei saa seda teha, kirjutades manifesti soovitud elemendi aadressi või CSS-selektori. Tee vahekaart kas oma paketi halduslehele või lisa Core’i esmaselt toetatud laienduskoht:

1. **Määra asukoht ja nähtavus.** Millise lehe millises osas sisu kuvatakse? Kas seda näeb ainult kohalik administraator või ka kindla õigusega kasutaja?
2. **Määra sisu leping.** Milliseid andmeid Core kuvab või millist toimingut lubab? Kirjelda, kes andmeid loeb ja muudab. Ära anna paketile üldist ligipääsu Core’i DOM-ile, kasutajasessioonile ega saladustele.
3. **Seo koht konkreetse funktsiooniga.** Core omab asukohta, õiguste kontrolli ja natiivset kujundust. Add-on deklareerib toetatud võimekuse. Uus manifestiväli või tunnus on kasutatav alles siis, kui Core seda valideerib ja vastavas kohas rakendab.
4. **Katseta sisse- ja väljalülitamist.** Kontrolli tühja vaadet ilma Add-on’ita, paigaldatud kuid keelatud olekut, lubatud olekut, sobimatu kasutaja päringut ning keelamist ja eemaldamist. Liigu klaviatuuriga ja proovi kitsast vaadet. Kontrolli ka aadressi otse avades: peidetud menüüpunkt üksi ei ole õiguste kontroll.

Kui eesmärk on oma töövaade, vali kõigepealt [moodul](/et/docs/package-types). Kui vajad kindla paketi lehel väikest abivaadet, alusta [paketi külgribast](/et/docs/package-extensions). Natiivne Add-on sobib siis, kui funktsioon kuulub päriselt Core’i ühisesse kasutajaliidesesse või käitusse.

Enne paketi jagamist vaata [testimise ja tõrkeotsingu juhendit](/et/docs/test-package).
