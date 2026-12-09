# Core’i seadistused, hooldus ja uuendused

Hommikune aruanne jäi saatmata. Kas põhjus on aegunud ühendus, peatatud ajastus või ebaõnnestunud töö? Vali vaade, mis näitab, mis juhtus, enne kui midagi uuesti käivitad.

## Kust alustada?

| Mida tahad teha? | Kust vaadata? |
| --- | --- |
| Vaadata paigalduse seadeid ja väljalaskeinfot | **System → Settings** ja **System → Processes** |
| Haldada Workspace’i kasutajaid ja ligipääse | **System → Users** (LDAP lisandmooduliga **Users and groups**) |
| Vaadata või määrata paketi seadistust | Paketi **Settings**, **Configuration** või **Environment**, olenevalt paketi liigist |
| Uurida ajastust või konkreetse töö tulemust | **Work → Cron** või **Jobs** |
| Uurida Core’i või ühe rakenduse tõrget | **System → Processes** või paketi enda **Logs** |

## Kas keskkonnaväärtus on individuaalne või jagatud?

**System → Environments** eristab **Individual** ja **Group** vaateid. **Individual** näitab paigaldatud pakettide deklareeritud võtmeid. **Group** seob valitud võtmed ühe grupile kuuluva väärtusega. See on mõistlik näiteks siis, kui kaks rakendust kasutavad sama testteenust. Katse- ja tootmiskonto võtmeid ära samasse gruppi pane. Grupi eemaldamine taastab võtmete individuaalsed väärtused.

Samas lehes olev **Saved source settings** on eraldi allikaseadete vaade. Ühise nimega allikad või võtmed ei saa automaatselt üksteise väärtusi. Vaata enne muutmist, millist paketti, allikat ja ühendust see mõjutab. Töötavad rakendused ei käivitu väärtuse salvestamisel automaatselt uuesti.

**Reveal** on eraldi toiming: salvestatud väärtuse vaatamiseks kinnitab kohalik administraator parooli. Tavaredaktor ei kuva olemasolevat saladust. Ära jaga kuvatõmmist avatud väärtustega ega lisa keskkonnamuutujate faili Giti või vestlusse.

## Kui taustatöö ei toimunud

1. **Cron** näitab ajastust ja viimast tulemust. Kontrolli, kas ajastus on peatatud, ühendus kinnitatud ja pakett valmis.
2. **Jobs** näitab ootel, aktiivseid ja ebaõnnestunud töid. Uusi edukaid töid ei jäeta sinna ajalooks. Kui töö võis juba midagi saata või muuta, kontrolli tulemust enne kordamist.
3. **Automations** ilmub vastava laiendusega ega ole sama mis Cron. Salvestatud töövoo võib käivitada käsitsi; ettevalmistatud, pausil sündmusetellimus ei registreeri webhook'i ega käivita samme. Piiratud **request-only** režiimis ei käivitu pakettide Cron-tööd ega eraldi rakenduseprotsessid.

## Kolm eri uuendust

- **Allika värskendamine** kontrollib hoidlat või muud pakiallikat. See ei asenda paigaldatud koopiat.
- **Paketi uuendamine** vahetab välja valitud paigaldatud paketi versiooni. Vaata sõltuvusi ja kontrolli pärast uuendust üht päris toimingut.
- **Core’i uuendamine** käib sinu juurutuskeskkonnas. Varunda esmalt püsivad andmed ja juurutusseadistus. Jäta käituskeskkonnale vähemalt 45 sekundit plaaniliseks lõpetamiseks: Core ootab jälgitavaid töid kuni 30 sekundit ja annab HTTP-ühendustele kuni viis sekundit. See ei taga pika töö lõpetamist.

Dockeriga vaata uuendamise ja taastamise samme [paigaldusjuhendist](/et/docs/getting-started). Kui probleem on hoopis teenuse võtmes või õigustes, jätka [integratsioonide seadistamisega](/et/docs/integrations-guide).
