# Workspace v2: üks Core, sinu valitud töövahendid

Workspace v2 on ise majutatav paketiplatvorm. Käivita Core Dockerit toetaval arvutil, NAS-il või serveril. Core haldab paigaldusi, seadistusi, rakenduste protsesse ja taustatööd; ärifunktsioonid tulevad paigaldatud pakettidest.

<<<<<<< HEAD
## Paketitüübid

| Osa | Otstarve | Näide |
| --- | --- | --- |
| Rakendus | Iseseisev hallatav Node-rakendus või staatiline HTML-veebileht | Website, kohandatud HTML-veeb |
| Moodul | Kindla töö jaoks mõeldud töövahend, mis paigaldatakse ja avatakse eraldi | Routes, Calendar, Customers CRM |
| Integratsioon | Serveripoolne ühendus deklareeritud toimingute ja võtmetega | GitHub, Resend, Stripe, Cloudflare |
| Teenus | Hallatav taustaprotsess ilma eraldi veebiliideseta | Ajastatud taustatöö |

Paigalda moodul Discovery kaudu ja ava see **Library → Modules** alt. Rakendus saab kuvada seotud moodulite loendi koos linkidega nende lehtedele.
=======
## Ehitusplokid

| Osa | Otstarve | Näide |
| --- | --- | --- |
| Rakendus | Iseseisev hallatav Node-rakendus või staatiline HTML-veebileht | Kohandatud Node-rakendus või HTML-veeb |
| Moodul | Kindla töö jaoks mõeldud töövahend, mis paigaldatakse ja avatakse eraldi | Calendar, Customers CRM |
| Integratsioon | Serveripoolne ühendus deklareeritud toimingute ja võtmetega | GitHub, Resend, Stripe, Cloudflare |
| Teenus | Pakett, mis on selgesõnaliselt määratud taustatööks ilma eraldi rakenduse kasutajaliideseta | Kohandatud taustatöötleja |

Paigalda moodul vaates **Packages → Discovery** ja ava see **Library → Modules** alt. Rakendus saab kuvada seotud moodulite loendi koos linkidega nende lehtedele.

## Päis ja navigeerimine

Ülariba vasakpoolne ruudustikunupp avab **Collectioni**, kust saab liikuda lubatud Workspace’i, Library, Worki ja Systemi vaadetesse. Grupid jaotuvad ekraanilaiuse järgi veergudesse. **Starred** asub Collectioni Workspace’i grupis.

Lehe kerimisel jääb ülariba all olev navigatsioon ekraani ülaserva. Kuni 1000 px laiuses vaates asuvad **Preferences**, **Notifications**, **Account** ja **Menu** alumisel ribal. Preferencesi ligipääsetavuse valikud salvestatakse ainult samas brauseris; need ei muuda serveri õigusi ega teise seadme eelistusi. Popover’i saab sulgeda ristist või klahviga Escape.

Website Application, Contact Form, Forms Surveys ja Routes eemaldati infrastruktuuripaki kataloogist 09.11.2026. Need ei ole enam selle paki paigaldatavad näited. Core toetab endiselt kohandatud rakendusi; sobiva veebilahenduse kood tuleb eraldi lisada.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e

## Millest alustada?

1. [Paigalda Core](/et/docs/getting-started).
<<<<<<< HEAD
2. Lisa pakettide allikas vaates **Library → Packages → Source**.
3. Leia pakett **Discovery** vaates ja vaata enne paigaldamist üle selle nõuded.
=======
2. Lisa pakettide allikas **Packages → Source** vaates.
3. Seadista nõutud integratsioonid ja paigalda rakendus või moodul.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e
4. Kontrolli valmisolekut, tegelikku sisu ja vigade käsitlemist.
5. Avalda alles pärast autentimise, HTTPS-i ja varukoopiate kontrollimist.

Core’i haldus on privaatne. Avalik rakendus vastutab oma autentimise eest; domeeni lisamine ei loo kasutajakontosid.

## Paigaldus ja kliendikonto

Kui konto sidumine on paigalduses aktiveeritud, ava **Integrations → Extaas Connect → Configuration** ja vali **Connect account**. Võrdle enne kinnitamist koodi [OUX Iseteeninduses](https://iseteenindus.oux.ee/et/account) kuvatava koodiga. Arved leiad samuti Iseteenindusest.
<<<<<<< HEAD
=======

Kontoga sidumine ja tasuline kasutusõigus on eraldi kontrollid. Kontoga ühendamine üksi ei anna tasulist ligipääsu. Uut maksearvestust on 27.10.2026 kontrollitud Stripe’i testrežiimis: brauseris tasutud ökosüsteemi tellimus, osaline ja täielik tagastus, järgmise kuu arve ning lõpetamine. Kontrollitud on ka sama tellimuse taasaktiveerimine enne perioodi lõppu ilma uue liitumistasuta. Tootmise ostuvoog, tootmise kasutusõiguste väljastamine ja RTSP to ONVIF-i uus klient ei ole veel valmis. Ära käsitle testitud komponente juba kasutatava müügiteenusena; senised tasutud perioodid peavad üleminekul säilima.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e

Paigaldatud koopia säilib allika eemaldamisel. Uuendamiseks ühenda allikas uuesti. Paigalduse või püsivate andmete eemaldamine on eraldi toiming.

## Praeguse teostuse piirid

Node-rakendused töötavad Core’i konteineris hallatavate protsessidena. Staatilisi rakendusi teenindab Core’i failiserver ilma keskkonnasaladuste või Application-tokenita. Kumbki režiim ei loo igale rakendusele eraldi Docker-konteinerit. Paketitoimingud kasutavad piiratud alamprotsesse. Need kontrollid ei muuda tundmatut koodi automaatselt turvaliseks. Paigalda ainult usaldatud koodi.

Navigeerimine on jaotatud eesmärgi järgi:

- **Portal** (`/portal`): paigalduse ülevaade.
- **Library** (`/library/package`, `/library/applications`, `/library/modules`, `/library/integrations`, `/library/services`): allikad ja paketid.
- **Work** (`/work/cron`, `/work/automations`, `/work/jobs`): ajastused, töövoogude koostamine ning aktiivsed ja ebaõnnestunud tööd.
- **System** (`/system/settings`, `/system/environments`, `/system/logs`): haldus, keskkonnagrupid ja käivitussündmused.

Jobs näitab aktiivseid ja ootel töid ning säilitab vead; edukas töö kaob pärast lõpetamist. Automations käivitab praegu salvestatud töövooge kasutaja algatusel. Paketi päästikukirjeldus ei ühenda veel teenuse sündmusi automaatselt. Järelevalveta sündmuspõhisele töövoole ei tohi toetuda enne, kui sündmuse allikas ja edastustee on teostatud ning kontrollitud.
<<<<<<< HEAD
=======

Sündmuste mustandeid toetavas Core’i versioonis ava töövoo algussamm ja vali **Start this workflow** alt käsitsi käivitus või paigaldatud paketi sündmus. Sündmuse valikud ja seadistusväljad tulevad paketist, mitte vabalt sisestatud koodist. Algussammu vahetamine säilitab selle külge ühendatud harud. Näiteks Resend 1.1.9 kirjeldab kirja avamise, ebaõnnestumise ja kontaktide muutumise sündmusi.

**Event draft · inactive** tähendab mitteaktiivset mustandit. Salvestamine ei loo webhook’i, ei anna ligipääsu võtmetele ega aktiveeri automaatkäivitust. Mustand säilitab valitud paketi versiooni; paketi keelamise või versioonimuutuse korral tuleb valik uuesti kontrollida. Käsitsi testimiseks vali **Manually — press Run**. Päris automaatkäivituseks on endiselt vaja eraldi kontrollitud sündmuse vastuvõttu ja kinnitatud seost töövooga.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e

Workspace on aktiivses arenduses. Kontrolli oma töövoog enne päris kasutust; paigaldamine üksi ei tõenda iga funktsiooni toimimist.

## Automaatikaplokkide seis — kontrollitud 27.10.2026

Ploki kirjeldus, teostatud käsitleja ja live-paigaldus on eri asjad. Kataloogi uus versioon ei uuenda paigaldatud koopiat automaatselt. See ülevaade kirjeldab testitud lähtekoodi, mitte iga kliendi paigalduse valmisolekut.

- Booking 0.1.8: ootel päringute lävend, vastuvõtu avamine/peatamine, uue või tühistatud päringu sündmusekirjeldus ning päringu andmete lugemise toiming. Andmete toiming leiab läbipaistmatu viite järgi ainult selle mooduli enda päringu; see ei vali oletuslikult viimast päringut ega saada kirja.
- Rent 0.1.6: päringute loendamine staatuse järgi, ootel päringute lävend, vastuvõtu avamine/peatamine ning uue, tagasi lükatud, lõpetatud või tühistatud päringu sündmusevalikud.
- Resend 1.1.10: päevase/kuise allesjäänud mahu lugemine ja vähese mahu tingimus. Mõõtmine hõlmab kogu konto saatmist ja vastuvõttu. Puuduva või piiramata mõõtmise korral samm peatub; tasuta paketi limiiti ei oletata.

Tingimused ja toimingud on testitud käsitsi käivitatava töövoo jaoks. Booking/Rent sündmuste eraldajad on testitud, kuid Core’i automaatne olekumuutuste edastus pole ühendatud. Päästikukirjeldus ei ole aktiivne automaatika. Resendi webhook’i kontrolli ettevalmistus ei registreeri teenuses webhook’i.

Uuemas Core’i lähtekoodis on pausil sündmustellimuse ettevalmistamine. See ei käivita töövoogu ega registreeri webhook’i; live-kasutajaliidese kontroll ja sündmuste vastuvõtu ühendamine on pooleli. Nendele osadele ei saa veel rajada järelevalveta klienditeenust.

## Pakettide infolehed ja varasemate sammude väärtused

Uuendatud lähtekood eemaldab Applicationi seadistusest Service connections vormi. Senised salvestatud ühendused ja õiguste kontrollid säilivad. Applicationi ja Integrationi vahelehed kasutavad SVG-ikoone; tehnilised lähtekoodi- ja käivitusseaded asuvad suletava Advanced valiku all. Muudatusi kontrolliti kohalikus brauseri näidispaigalduses arvuti- ja telefonilaiusel, mitte kõigis paigaldatud pakettides ega live-keskkonnas.

Paigaldatud automaatikaplokk saab kirjeldada tagastatavaid väärtusi. Tekstiseadetes lisab **Add a value from an earlier step** viite, näiteks `{{customer_email}}`. Väärtus jääb harus järgnevatele sammudele kättesaadavaks; sama nimega hilisem väärtus asendab eelmise. Puuduv väärtus peatab sammu. Suvalist koodi ei käivitata ja keskkonnasaladustele automaatset ligipääsu ei anta. Tegemist on lihtsa väärtuste kogumiga, mitte iga sammu eraldi ajaloolise koopiaga.

Broneeringust või maksest kirja saatmine ning päringust Kanbani ülesande loomine on kavandatud töövood, kuid nende täielikud saatmis- ja salvestusadapterid ning automaatne sündmuste edastus pole veel kontrollitud. Väljundite kirjeldamine ja töötav päringuandmete toiming ei tähenda nende töövoogude valmimist.

## Tellimused ja keskkonnaseadete jaotus — lähtekoodi uuendus 28.10.2026

Iseteeninduse uus lähtekood ühendab Teenused ja Workspace’i valikuks **Tellimused**. Ühel lehel on teenuseperioodid, püsimaksed ja seotud paigaldused. Lõppenud tellimusi saab näha ajaloo filtriga; teadmata perioodi ja maksega tegelemist vajavad kirjed jäävad ülevaatamiseks nähtavaks. Filter muudab kuvamist ega anna kasutusõigust. Vaadet kontrolliti sünteetiliste andmetega arvuti- ja telefonibrauseris; Iseteenindus 0.1.53 on nüüd paigaldatud, kuid tootmise maksevoo aktiveerimine on veel pooleli.

Core’i keskkonnatabel jaotab seaded võtme eesliite järgi, näiteks Stripe, Supabase ja Discord, ning kuvab võtit deklareerivate unikaalsete paigaldatud manifestide arvu. Sama paketi mitu ühendusprofiili loetakse üheks. Visuaalsed alajaotused ei loo uusi võtmegruppe, liiguta seadeid ega muuda parooli või saladuse avamise õigusi.

[Järgmine: Core’i paigaldamine](/et/docs/getting-started)

## Poe ja tellimuste seis — kontrollitud 29.10.2026

Extaas 0.1.37 kuvab kahte hinnakaarti: kogu ökosüsteem 100 €/kuu koos uue tellimuse 40 € liitumistasuga ning ühe valitud seotud Workspace’i või HA paigalduse teenuseperiood 1 €/päev, vähemalt 10 päeva. Need on lõpphinnad. Päevapaketi kaardil ei ole enam GitHubi paigaldusjuhendi linki. Osta.ee tooted ilmuvad ainult siis, kui tooteid on päriselt saadaval.

Iseteenindus 0.1.56 on paigaldatud. Server reserveerib koha juba omaniku nõusoleku ajal ning piirab konto aktiivsete seotud paigalduste arvu sajaga ka samaaegsete ootel kinnituste korral. Sama aktiivse paigalduse uuesti sidumine ei kuluta teist kohta. Kolme kalendrikuu aegumisel on testid, kuid automaatne aegumine pole sisse lülitatud: puuduvad kontrollitud tootmise makseandmete lugeja ja ajastus. Testmakse ei anna tootmise kasutusõigust ega õigusta ühenduse automaatset eemaldamist.

Stripe’i integratsioon 0.1.7 ja OUX · Tellimused 0.2.1 on paigaldatud. Aruanne on veel kontoga ühendamata ning kuvab seadistusteadet. Sandbox’i konto lugemisõiguse kinnitus, konto valik ja tegelike testkirjetega võrdlus on lõpetamata. Tootmise ostuvoog ja kasutusõiguse jõustamine pole valmis.

## Core’i ühenduste üleviimine paigaldatud — 29.10.2026

Core’i väljalase `06a4a61` on paigaldatud. OUX licensed GitHubi Supabase, Stripe, Resend ja Discord on aktiivsed; sama identiteediga vanad koopiad on välja lülitatud. Olemasolevad võtmeväärtused jäid muutmata. OUX-i Supabase’i konto säilis oma profiilis ning teise konto tarbijad kasutavad eraldi nimelist profiili koos vastava keepalive-ajastusega. Communicationi Supabase’i Auth-kontaktide ja Stripe’i kliendikontaktide lugemisõigused kinnitati eraldi. Kõik viis rakendust olid järelkontrollis terved ja avalikud domeenid vastasid HTTP 200-ga. See ei kinnita veel tootmise ostuvoo ega automaatse ühenduste aegumise valmimist; Communicationi kontaktipäringud läbisid live-vaate kontrolli ilma allikavigadeta; ajastatud käivituste kontroll jätkub.

## Discovery ja Connect — 29.10.2026

Library moodulite, integratsioonide ja rakenduste lehed haldavad nüüd paigaldatud koopiaid. Saadaolevaid pakette leia Storage → Discovery alt, kus on otsing ning paketiliigi ja ühendatud allika filtrid. Paketi ülevaatamine ei paigalda seda. Eri allikate koopiad jäävad eraldi nähtavaks; aktiveerimispiirangud takistavad sama teenuseidentiteedi konfliktsete koopiate samaaegset käivitamist. Allika eemaldamine ei kustuta paigaldatud koopiaid.

Extaas.com 0.1.37 avaldab Connecti tutvustuse /et/connect ja /en/connect all (/@/connect kasutab saidi keelevalikut). Aadressid /@_connect/official ja /@_connect/partner tagastavad kontrollitud allikate metaandmeid ainult seadistatud ühenduste korral. Praegu vastavad need JSON 503-ga, sest asendav avalik repo ja kinnitatud Discordi tarbijaühendus on lõpetamata; kättesaamatu nimekiri ei ole edukas tühi nimekiri. Privaatset repot ei esitleta avalikult allalaaditavana.

HA X ühine paketitugi ja Emaili päringupostkast on arenduses. Need lehed ning API ettevalmistused ei kinnita eri hostide vahelist paigaldust, automaatset webhook-töötlust ega tootmise maksevoo valmimist.
