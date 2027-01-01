# Workspace Core: alus sinu töövoogudele

E-poes on tellimus, laos valmib pakk ja kliendile on vaja öelda, millal see kätte saab. Need ei pea olema kolm ümberkirjutamist. Workspace’i mõte on ühendada juba kasutatavad töövahendid seal, kus nende vahele on jäänud käsitöö.

**Core on vundament. Workspace on tervik:** Core koos sinu lisatud pakettide ja töövoogudega. Core töötab sinu valitud seadmes; Osaühing X ei majuta sinu Core’i paigaldust sinu eest. Core’i käivitamiseks pole vaja osta litsentsi ega tellimust. Ametliku tasulise kataloogi, väliste teenuste või tellitud arenduse tingimused on sellest eraldi.

## Mida eri pakettidega teha saab?

| Tüüp | Milleks see on? | Sama tellimuse näitel |
| --- | --- | --- |
| Integratsioon | Ühendab välise teenuse ja teeb selle toimingud teistele pakettidele kasutatavaks. | Loeb e-poest tellimuse numbri ja read. |
| Moodul | Annab kindla töö jaoks kasutajaliidese Workspace’i sees. | Ladu komplekteerib tellimuse ning kontor näeb kinnitatud seisu. |
| Rakendus | Töötab oma kasutajaliidesega; võib olla staatiline veebileht või käivitatav rakendus. | Klient näeb oma tellimuse kinnitatud seisu eraldi veebivaates. |
| Teenus | Käitab taustaprotsessi ilma eraldi veebivaateta. Manifestis on see taustakäitusega Node-integratsioon. | Töötleb tarnijalt saabunud faili ja talletab impordi tulemuse. |
| Addon | Lisab võimekuse Core’ile endale. | GitHubi addon aitab Core’il ühendatud GitHubi kontoga hoidlaid leida. |

Need on võimalikud lahendused, mitte Core’is valmiskujul olemas olevate funktsioonide loetelu. Sobiv pakett tuleb valida, seadistada või eraldi luua. Alusta näiteks ainult lao ja kontori ühisest vaatepunktist ning lisa kliendivaade siis, kui sisemine töövoog töötab.

## Kust mida leida?

- **Portal**: paigalduse üldseis ja tähelepanu vajavad teemad.
- **Library → Packages**: pakettide leidmine ja paigaldamine; allikaid haldad Sources-vaates. Välja antud kasutajaliideses on paigaldatud paketid leitavad ka tüübi alt: **Applications, Modules, Integrations, Services** või **Addons**.
- Välja antud kasutajaliideses näed ajastusi ning tööde seisu lehtedel **Work → Cron** ja **Work → Jobs**. **Automations** kuvatakse siis, kui vastav addon on kasutusel.
- **System → Settings**, **Environments** ja **Processes**: Core’i seaded, keskkonnaväärtused ja käituse ülevaade.

**Arenduseelvaade:** Lihtsustatud Library külgribal on **Packages**, **Scope**, **Map** ja **Groups**. Ava paigaldatud pakett Packages- või Map-vaatest, et leida selle olemasolevad tüübipõhised seaded **Scope**-vaates. Grupid koondavad pakettide jagatud andmeid ja liikmelisust; Map-vaate virtuaalne cluster või hub on visuaalne rühm, mitte andmehoidla ega ligipääsuluba. **System → Logs** asendab varasemad Cron- ja Jobs-vaated ning koondab tegevused, järjekorra ja diagnostika. Teenuse ajastusi saad seadistada selle **Settings → Scheduled tasks** jaotises, kui teenusel on vastav võimekus. Vaata [seadistuste ja hoolduse juhendit](/et/docs/settings).

Vaated sõltuvad Core’i versioonist, kasutaja õigustest ja paigaldatud addonidest. Allika eemaldamine ei ole sama mis paigaldatud paketi või selle andmete kustutamine. Uuenduste saamiseks peab sobiv allikas olema kättesaadav.

## Kohalik Core, avalik rakendus ja väline teenus on eri asjad

Core’i haldust pole kohaliku proovimise jaoks vaja avaldada. Kui avaldad näiteks kliendi tellimuse vaate, avalda ainult see rakendus. Domeen ei lisa iseenesest autentimist ega piira seda, milliseid andmeid rakendus näitab.

Kohalik majutus ei tähenda, et kõik ühendatud teenused muutuvad kohalikuks. Kui integratsioon saadab e-kirja välise teenuse kaudu, liiguvad vajalikud andmed sellesse teenusesse. Samuti tuleb kasutada ainult usaldatud paketikoodi: pakettide käituse piirangud ei muuda tundmatut koodi automaatselt ohutuks.

**Järgmine samm:** [paigalda Core ja proovi ühe näitega](/et/docs/getting-started). Kui Core on juba olemas, vali [moodul](/et/docs/modules), [ühenda teenus](/et/docs/integrations-guide) või [vaata, kuidas paketid omavahel suhtlevad](/et/docs/connect-packages).
