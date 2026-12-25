# Ehita Workspace Core’i peale

Alusta väikseimast komponendist, mis päris probleemi lahendab. Töövahendite arvestuseks võib **moodul** anda tiimile privaatse laenutusvaate. **Integratsioon** võib lugeda olemasolevat laosüsteemi. **Rakendus** võib olla eraldi siseveeb või kliendileht. **Teenus** saab teha pidevat taustatööd ja **lisandmoodul** laiendab Core’i enda võimalusi. Alustamiseks pole kõiki viit vaja. Core ja paketid töötavad sinu hallatavas paigalduses; Osaühing X ei majuta seda sinu eest.

| Mida vajad? | Mida ehitada? |
| --- | --- |
| Privaatne töövaade Workspace’i sees | **Moodul:** töövoo kasutajaliides ja äriloogika. |
| Korduvkasutatav ühendus välise API-ga | **Integratsioon:** määratud toimingud ning nende sisend ja väljund. |
| Eraldi veebileht, vorm või veebiserver | **Rakendus:** staatiline sait või hallatud Node’i veebiprotsess. |
| Ajastatud või pidev taustatöö | **Teenus:** integratsiooni leping `service: true` või pideva Node’i töö korral `runtime.background: true`. Eraldi `kind: "service"` ei ole. |
| Core’i enda funktsiooni laiendus | **Lisandmoodul ehk Add-on:** `kind: "addon"`. Core lubab ainult nimeliselt toetatud funktsioone. See ei laadi suvalist Core’i koodi ega paigalda Home Assistanti Pythoni integratsioone. |

## Kaustast paigaldatava paketini

```text
my-workspace-packages/
  modules/example-counter/
    manifest.json
    README.md
    ui/index.html
    server/data.mjs
  integrations/example-service/
    manifest.json
    README.md
    CHANGELOG.md
    api/
    server/actions.mjs
  applications/example-static/
    manifest.json
    README.md
    public/index.html
```

`manifest.json` ütleb Core’ile, mida pakett vajab. Lisa püsiv väiketähtedega `id`, `kind`, `version` ja `environment` massiiv (kui seadeid pole, kasuta `[]`). Integratsioonil on lisaks püsiv nimeruumiga `integration_id`. README-s kirjelda eesmärki, paigaldust ja üht kontrollsammu. Integratsiooni puhul hoia alles ka `CHANGELOG.md` ning kirjelda kaustas `api/` lubatud toiminguid, sisendit, tulemust, vigu, vajalikku ühendust ja võimalikke kõrvalmõjusid. Need dokumenteerimisreeglid ei anna paketi koodile õigusi. `.mjs` toimib ESM-ina ilma eraldi `package.json`-ita; ESM-i kasutamisel `.js` failis deklareeri see `package.json`-is. npm-sõltuvustega lisa repositooriumisse lukufail.

Failide täpne koosseis sõltub manifestist. Staatiline rakendus vajab näiteks lubatud sisukaustas `index.html`-i, mitte npm-i ehitust. Mooduli API on määratud ulatusega liides, mitte mooduli andmete avaldamise viis. Üksnes `api/`, `cron/` või `automation/` kausta lisamine ei loo API otspunkti, tööajastust ega sündmuse tellimust. Kui dokumenteerid teenuse piiranguid, lisa paketi nimi, ühik, arvestusperiood, kontrollimise kuupäev ja ametlik allikas. Mõõtmiseta väärtus pole null.

## Paigalda, katseta ja uuenda Core’i muutmata

1. Lisa Core’i GitHubi repositoorium, ZIP või toetatud võrguallikas ning paigalda pakett Library kaudu. Core kopeerib paketi püsivasse andmehoidlasse; lähtefailide muutmine ei uuenda juba paigaldatud koopiat.
2. Proovi üht väikest töövoogu testandmetega. Kontrolli ka keelatud ligipääsu ja puuduvaid seadistusi. Paigalda ainult usaldatud pakette: korrektne manifest ei tõesta koodi ohutust.
3. Hoia paketi ID muutumatuna, tõsta versiooni ja vaata uuendus üle. Uus võimekus või teenuseühendus võib vajada eraldi kinnitust. Ära kirjuta salajasi väärtusi manifesti, README-sse, repositooriumisse ega logidesse.

Edasi: [loo moodul](/et/docs/create-module), [loo integratsioon](/et/docs/create-integration), [loo rakendus](/et/docs/create-application) või [ühenda olemasolevad paketid](/et/docs/connect-packages).

**Arenduseelvaade:** [Paketi laienduste juhend](/et/docs/package-extensions) näitab, kuhu panna `read/`, `sidebar/` ja kaustapõhine lugemis-API. Avaldatud Core’i jaoks kasuta ülaltoodud õpetusi; arendusversioonil on täiendavad failide tuvastamise reeglid.

[Paketitüüpide käsiraamat](/et/docs/package-types) võrdleb kõiki viit tüüpi. [Add-on’i laienduskohtade juhend](/et/docs/addon-extension-points) selgitab, mis kuulub Core’i põhivaadetesse ja mis jääb paketi enda lehele.

Enne paketi jagamist vaata [testimise ja tõrkeotsingu juhendit](/et/docs/test-package).

[Paketi API dokumentatsiooni juhend](/et/docs/package-api) tutvustab kavandatud kompaktset `api.yaml` HTTP API kirjeldusformaati.
