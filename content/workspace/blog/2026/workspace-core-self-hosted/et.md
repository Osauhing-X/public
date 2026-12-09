# Workspace Core: isemajutatud tööplatvorm sinu enda taristus

![Workspace Core ühendab rakendused, moodulid, integratsioonid ja andmed](https://raw.githubusercontent.com/Osauhing-X/public/www/content/workspace/blog/2026/workspace-core-self-hosted/cover.png)

Workspace Core on isemajutatav paketiplatvorm ettevõttele, kes soovib hoida töövahendite käitamise ja püsivad andmed enda arvutis, NAS-is või serveris. Core paigaldatakse Dockeriga ning selle haldusliides koondab rakendused, moodulid, integratsioonid, taustatööd ja seadistused ühte kohta.

<div class="css _radius _padding grid gap" style="margin-block: 1.5rem;">
  <div class="flex _wrap _space gap _2"><span class="css _color _dark">WORKSPACE CORE</span><strong>Üks kohalik runtime, sinu valitud paketid</strong></div>
  <p>Core haldab pakettide paigaldamist ja käitamist. Ettevõtte tegelik funktsionaalsus tuleb eraldi rakendustest, moodulitest ning integratsioonidest, mida saab lisada vastavalt tööprotsessile.</p>
</div>

## Mida isemajutamine siin tähendab?

Core töötab Dockerit toetavas keskkonnas ja säilitab oma seadistused ning pakettide andmed püsivas `core-data` volumes. Haldusliides avaneb vaikimisi kohalikul pordil 3000. Avalik domeen, avatud tulemüüriport või reverse proxy ei ole kohaliku kasutuse alustamiseks kohustuslik.

See ei tähenda, et iga paigaldatud rakendus saaks automaatselt eraldi konteineri. Node-rakendused töötavad Core’i hallatavate protsessidena ja staatilisi rakendusi teenindab Core’i failiserver. Tundmatu kood ei muutu pelgalt paigaldamisega turvaliseks — paigalda ainult allikaid, mida usaldad.

## Rakendus, moodul ja integratsioon

Workspace’i paketimudel jagab vastutuse kolmeks:

| Pakett | Mille eest vastutab? | Näide |
| --- | --- | --- |
| **Rakendus** | Iseseisev hallatav Node-rakendus või staatiline veeb | Website või kohandatud HTML-rakendus |
| **Moodul** | Konkreetne töövahend, mis võib liituda ühilduva rakendusega | Calendar, Customers CRM või Routes |
| **Integratsioon** | Serveripoolne ühendus välise süsteemiga | GitHub, Resend, Stripe või Cloudflare |

Selline eristus aitab hoida tööriista rolli arusaadavana. Moodul ei muutu automaatselt avalikuks veebileheks ja integratsioon ei anna paketile õigusi, mida selle manifest ega keskkond pole deklareerinud.

## Paketid sinu allikast või ametlikust kataloogist

Pakette saab ühendada kohalikust või NAS-i kaustast, GitHubi hoidlast ja litsentsitud ametlikust kataloogist. Core kontrollib manifesti, kopeerib valitud paketi enda püsivasse andmeruumi ning hoiab allikad eraldatud keskkonnagruppides.

Ametliku kataloogi ligipääs seotakse Core’i muutumatu paigalduse ID, administraatori e-posti ja Workspace tokeniga. Õiguse saab aktiveerida kuupõhise või valitud kestusega ligipääsuna. Core ei saa OUX-i, Extaasi ega GitHubi privaatvõtit: kataloogiteenus kontrollib õigust serveris ja väljastab lubatud ametliku haru.

## Haldus, tööjärjekord ja automatsioonid

Core’i vaated on jaotatud eesmärgi järgi:

- **Portal** annab paigalduse ülevaate;
- **Library** koondab allikad, integratsioonid, moodulid ja rakendused;
- **Work** sisaldab ajastusi, automatsioone ning aktiivseid või ebaõnnestunud töid;
- **System** koondab seaded, keskkonnagrupid ja käivitussündmused.

Täielikus käitusrežiimis võib Core hallata püsivaid rakendusprotsesse ja taustagraafikuid. Piiratud `request-only` režiimis jäävad pakettide cron-tööd ning rakendusprotsessid välja lülitatuks. Kasutajaliides näitab aktiivset piirangut, et majutuskeskkonna võimekust ei esitletaks suuremana, kui see tegelikult on.

Automatsioonide vaade võimaldab salvestatud töövooge käivitada, kuid paketi päästiku kirjeldus ei ühenda veel automaatselt kõiki teenusesündmusi. Järelevalveta sündmuspõhist protsessi ei tohiks kasutada enne, kui konkreetne sündmuse allikas ja edastustee on päriselt teostatud ning testitud.

## Uuendused jäävad administraatori kontrolli alla

Allika värskendamine võib näidata uut paketiversiooni, kuid ei paigalda seda automaatselt. Administraator saab muudatuse enne rakendamist üle vaadata. Core’i enda konteineri uuendamisel säilib püsiv `core-data` volume; volume teadlik kustutamine eemaldab ka kohalikud andmed.

See kontrollitud mudel sobib ettevõttele, kes soovib vältida nähtamatuid automaatmuudatusi ning siduda uuendamise oma testimise, varunduse ja hooldusaknaga.

## Kellele Workspace Core sobib?

Workspace Core on mõistlik valik, kui:

- ettevõttel on Dockerit toetav arvuti, NAS või server;
- töövahendeid soovitakse lisada moodulite ja integratsioonidena;
- kohalik haldus ning kontrollitud paketiuuendused on olulised;
- meeskond on valmis vastutama HTTPS-i, varukoopiate ja usaldatud pakettide valiku eest.

Core ei asenda head juurutuspraktikat. Avaliku rakenduse autentimine, domeen, TLS, varukoopiad ja väliste teenuste kontod tuleb seadistada vastavalt päris kasutusjuhule.

## Alusta kontrollitud paigaldusest

Paigalda Core ametliku Docker Compose’i failiga, loo esimesel avamisel kohalik administraatori parool ning lisa seejärel ainult vajalik paketiallikas. Enne pärisandmete kasutamist kontrolli taastamist, ligipääse, logisid ja kogu klienditeekonda algusest lõpuni.

- [Workspace Core’i paigaldusjuhend](/et/docs/getting-started)
- [Workspace Core’i ülevaade](/et/docs/workspace-core)
- [Pakettide ühendamine](/et/docs/connect-packages)
- [Vaata Workspace Core’i pakkumist](https://extaas.com/et/store)
