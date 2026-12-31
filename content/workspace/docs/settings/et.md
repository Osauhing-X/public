# Core’i seadistused, hooldus ja uuendused

Hommikune aruanne jäi saatmata. Kas põhjus on aegunud ühendus, peatatud ajastus või ebaõnnestunud töö? Vali vaade, mis näitab, mis juhtus, enne kui midagi uuesti käivitad.

## Kust alustada?

| Mida tahad teha? | Kust vaadata? |
| --- | --- |
| Vaadata paigalduse seadeid ja väljalaskeinfot | **System → Settings** ja **System → Processes** |
| Haldada Workspace’i kasutajaid ja ligipääse | **System → Users** (LDAP lisandmooduliga **Users and groups**) |
| Vaadata või määrata paketi seadistust | Paketi **Settings**, **Configuration** või **Environment**, olenevalt paketi liigist |
| Uurida ajastust või konkreetse töö tulemust | Välja antud vaates **Work → Cron** või **Jobs**. Arenduseelvaates teenuse **Settings → Scheduled tasks** ning **System → Logs**. |
| Uurida Core’i või ühe rakenduse tõrget | **System → Processes**, paketi enda **Logs** või arenduseelvaates **System → Logs** |

## Kas keskkonnaväärtus on individuaalne või jagatud?

**System → Environments** eristab **Individual** ja **Group** vaateid. **Individual** näitab paigaldatud pakettide deklareeritud võtmeid. **Group** seob valitud võtmed ühe grupile kuuluva väärtusega. See on mõistlik näiteks siis, kui kaks rakendust kasutavad sama testteenust. Katse- ja tootmiskonto võtmeid ära samasse gruppi pane. Grupi eemaldamine taastab võtmete individuaalsed väärtused.

Ühise nimega allikad või võtmed ei saa automaatselt üksteise väärtusi. Vaata enne muutmist, millist paketti ja ühendust see mõjutab. Töötavad rakendused ei käivitu väärtuse salvestamisel automaatselt uuesti. Environmenti linkgrupp jagab valitud võtmete väärtust ega ole sama mis arenduseelvaate Library paketiandmete grupp.

**Reveal** on eraldi toiming: salvestatud väärtuse vaatamiseks kinnitab kohalik administraator parooli. Tavaredaktor ei kuva olemasolevat saladust. Ära jaga kuvatõmmist avatud väärtustega ega lisa keskkonnamuutujate faili Giti või vestlusse.

## Kui taustatöö ei toimunud

1. Välja antud kasutajaliideses näitab **Cron** ajastusi ja viimaseid tulemusi ning **Jobs** ootel, aktiivseid ja ebaõnnestunud töid. **Arenduseelvaates** kuulub ajastus vastava teenuse **Settings → Scheduled tasks** jaotisse, kui see on saadaval; **System → Logs** koondab säilitatud tegevused, diagnostika ja aktiivse järjekorra. Eraldi üldist Cron-redaktorit enam ei ole.
2. Kontrolli, kas ajastus on peatatud, ühendus kinnitatud ja pakett valmis. Kui töö võis juba midagi saata või muuta, kontrolli tulemust enne kordamist. Logivaates näitavad aktiivne järjekord ja säilitatud tegevuskirjed eri asju.
3. **Automations** ilmub vastava laiendusega ega ole sama mis ajastatud töö. Salvestatud töövoo võib käivitada käsitsi; ettevalmistatud, pausil sündmusetellimus ei registreeri webhook'i ega käivita samme. Piiratud **request-only** režiimis ei käivitu pakettide ajastatud tööd ega eraldi rakenduseprotsessid.

## Kolm eri uuendust

- **Allika värskendamine** kontrollib hoidlat või muud pakiallikat. See ei asenda paigaldatud koopiat.
- **Paketi uuendamine** vahetab välja valitud paigaldatud paketi versiooni. Vaata sõltuvusi ja kontrolli pärast uuendust üht päris toimingut.
- **Core’i uuendamine** käib sinu juurutuskeskkonnas. Varunda esmalt püsivad andmed ja juurutusseadistus. Jäta käituskeskkonnale vähemalt 45 sekundit plaaniliseks lõpetamiseks: Core ootab jälgitavaid töid kuni 30 sekundit ja annab HTTP-ühendustele kuni viis sekundit. See ei taga pika töö lõpetamist.

Dockeriga vaata uuendamise ja taastamise samme [paigaldusjuhendist](/et/docs/getting-started). Kui probleem on hoopis teenuse võtmes või õigustes, jätka [integratsioonide seadistamisega](/et/docs/integrations-guide).
