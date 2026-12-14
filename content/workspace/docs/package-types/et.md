# Workspace’i paketitüübid ja manifest

Vali tüüp selle järgi, **kes paketti kasutab ja kus töö toimub**. Näiteks töövahendite laenutuses teeb töötaja broneeringu moodulis, laoseis tuleb integratsioonist ja kliendi kalender võib olla eraldi rakendus. Regulaarne sünkroonimine võib olla teenus. Add-on on vajalik siis, kui lisanduma peab Core’i enda võimalus.

| Tüüp | Millal valida | Manifesti põhitunnus |
| --- | --- | --- |
| **Moodul** (Module) | Töövaade ja äriloogika Workspace’i sees | `kind: "module"` |
| **Integratsioon** (Integration) | Korduvkasutatav ühendus või toiming, mida teine pakett kutsub | `kind: "integration"` ja püsiv `integration_id` |
| **Rakendus** (Application) | Oma veebileht, veebirakendus või HTTP-protsess | `kind: "application"` ja sobiv `runtime` |
| **Teenus** (Service) | Ajastatud või pidev taustatöö, mille jaoks ei ole vaja eraldi veebivaadet | Integratsiooni leping: `service: true` või Node’i `runtime.background: true` |
| **Add-on** | Core’i enda toetatud funktsioon või süsteemiühendus | `kind: "addon"`; natiivsel funktsioonil Core’i toetatud `core_features` või muu sellele funktsioonile ette nähtud ühendus |

## Mis on kõigil pakettidel ühine?

- **Identiteet.** Manifestis on püsiv `id`, `kind`, `version` ja `environment` (tühi massiiv, kui seadeid pole). Lisa loetav nimi ja README, mis ütleb, mida pakett teeb, kuidas see paigaldada ning kuidas tulemust kontrollida. Paketi ID ei ole paigaldatud eksemplari ID.
- **Õigused.** Manifest kirjeldab, mida pakett taotleb. Vajalikud ühendused, kontod ja ligipääsud kinnitatakse eraldi. README, kausta nimi, ikoon või kehtiv manifest ei anna õigusi.
- **Paigaldus ja uuendus.** Core kasutab paigaldatud koopiat. Faili muutmine lähtehoidlas ei uuenda paigaldust; tõsta versiooni ja kontrolli uuendust eraldi.
- **Versioon.** Allolevad tüübitunnused kirjeldavad avaldatud Core’i põhikäitumist. Uue `read/`, paketipõhise `sidebar/` ja automaatselt leitud `api/<endpoint>/` näited on eraldi [arenduseelvaate juhendis](/et/docs/package-extensions). Ära eelda, et eelvaate näide töötab iga avaldatud image’iga.

## 1. Moodul: töövaade Workspace’i sees

**Kasuta, kui** inimene teeb igapäevast tööd Core’is: laenutab töövahendi, vaatab oma ülesandeid või parandab laoarvestust.

**Oskab:** avada eraldatud HTML-vaate (`ui.document`), kasutada oma andmetöötlejat (`ui.data`) ja hoida paigalduspõhist olekut. Moodul saab pakkuda teisele moodulile valitud lugemistoimingut (`api`) või kasutada seotud integratsiooni toimingut. Mõlemal juhul tuleb kirjeldada vajalik ulatus ning valida sobiv paigaldus.

**Piir:** tavapärane moodul pole eraldi HTTP-server. Ära eelda, et brauserikood pääseb teise paketi olekule, failidele või võtmetele ligi. Kahe paigalduse seaded ja andmed võivad erineda.

**Alusta:** [loo esimene moodul](/et/docs/create-module) ja [ühenda see teise paketiga](/et/docs/connect-packages).

## 2. Integratsioon: üks ühendus ja kindlad toimingud

**Kasuta, kui** mitu paketti vajavad sama ühendust, näiteks lao API päringut või e-kirja saatmist.

**Oskab:** deklareerida `actions` koos töötlejatega, kasutada seadistatud teenusekontot ja tagastada kokkulepitud tulemuse. `integration_id` on püsiv nimeruumiga tunnus. Tarbija deklareerib vajaliku toimingu ning administraator valib konkreetse ühenduse, kui toiming seda nõuab. Kirjelda toimingu sisendit, väljundit ja kõrvalmõjusid.

**Piir:** ligipääs ühele toimingule ei anna ligipääsu kogu teenusele. Võti jääb teenuseühenduse serveripoolele. Funktsioon „saada teade” kuulub siia; töövaade „kellele ja millal saata” võib kuuluda moodulisse.

**Alusta:** [loo väike integratsioon](/et/docs/create-integration).

## 3. Rakendus: oma veebipind

**Kasuta, kui** vajad eraldi siseveebi, kliendivormi või veebirakendust. Näiteks avalik töövahendite broneerimisleht, mille kõrval on töötajatele privaatne moodul.

**Oskab:** serveerida valmis HTML-i (`runtime.type: "static"`), käitada hallatud Node’i serverit (`"node"`) või kasutada toetatud seadistuses Dockerit (`"container"`). Rakendus deklareerib `runtime.port`; konteineril on ka `runtime.container_port`. Node’i rakendus võib deklareerida ja kasutada toetatud serveripoolset integratsioonilüüsi. Vali teadlikult Core’i sisemine või eraldi pordiga avamine.

**Piir:** Core’i tavaline Compose’i paigaldus ei luba Dockeri rakendusi vaikimisi. Selleks on vaja eraldi seadistatud Linuxi käituskeskkonda ja rakenduste Dockeri mootorit. Staatiline sait ja praegune Dockeri rakenduse leping ei saa Node’i rakenduse Core’i integratsioonivõimekust. Avalik veebijuur ei ole dokumentide, API töötlejate ega saladuste hoidla. Manifest ei ava automaatselt domeeni, tulemüüri ega hosti porti.

**Alusta:** [loo veebileht või -rakendus](/et/docs/create-application).

## 4. Teenus: töö, mis ei vaja avatud vaadet

**Kasuta, kui** töö peab käima ka siis, kui keegi Workspace’i ei vaata. Näiteks värskenda laoseisu regulaarselt või jälgi mõõteseadme pidevat andmevoogu.

**Oskab:** teha kindla intervalliga töö `cron` kaudu või käitada pidevat protsessi. Pideva teenuse puhul on manifestis `kind: "integration"` ja `runtime: {"type":"node","background":true,"command":["node","server/worker.mjs"]}`. Lisa töötleja ning vajadusel logide ja taaskäivituse reeglid. Ajastatud teenuse saab eraldi teenusena liigitada `service: true` abil, ilma püsiprotsessi käivitamata. Hoia lugemine ja kirjutamine korduskindlana seal, kus katkestus võib põhjustada uue katse.

**Piir:** `kind: "service"` ei ole manifesti väärtus. `service: true` üksi ei käivita tööd; töö tuleb deklareerida. Kui midagi peab juhtuma ainult kasutaja nupuvajutusel, piisab tavaliselt integratsiooni toimingust. Kui vajad vaid üht perioodilist päringut, eelista ajastust pidevale protsessile.

## 5. Add-on: Core’i enda võimalus

**Kasuta, kui** funktsioon peab ilmuma Core’i enda navigeerimisse või muutma toetatud osa Core’i käitumisest. Näiteks Automations annab Core’i menüüsse ühise **Work → Automations** vaate; konkreetse töövoo plokk võib seevastu tulla tavalisest moodulist või integratsioonist.

**Oskab:** pakkuda oma halduslehte ja dokumente ning aktiveerida sellise natiivse funktsiooni, mille Core juba tunneb. Näiteks `core_features: ["automations"]` seob toetatud funktsiooni installeeritud ja lubatud Add-on’iga. Mõned ametlikud süsteemiühendused nõuavad lisaks kindlat paketitunnust ja kontrollitud allikat.

**Piir:** Add-on ei saa manifestist määrata suvalist kohta Core’i päises, teise paketi lehel või süsteemiseadetes. Ta ei asenda Core’i komponente ega saa õigust käivitada seal oma skripti. Kui vajalikku laienduskohta pole, tuleb see esmalt Core’is lisada või lahendada vajadus eraldi mooduli või rakendusena.

**Edasi:** [Add-on’i laienduskohad ja praktiline näide](/et/docs/addon-extension-points).

Enne paketi jagamist vaata [testimise ja tõrkeotsingu juhendit](/et/docs/test-package).
