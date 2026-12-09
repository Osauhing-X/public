# Kontrolli kliendi töövoogu algusest lõpuni

Klient vajutab „Saada päring“. Lehel kuvatakse linnuke, aga kontori tööjärjekorda ei teki midagi. Kas päring salvestus? Kas kinnituskiri läks teele? Testi neid eraldi: ilus kinnitusekraan ei tõenda kumbagi.

## Näide: hoolduspäring kodulehelt kontorisse

1. **Rakendus** võtab vastu kontaktandmed ja töö kirjelduse. Kuva „Päring vastu võetud“ alles siis, kui salvestamine õnnestus. Lisa kliendile viide, mille alusel saab hiljem sama päringu üles leida.
2. **Moodul** talletab päringu ja näitab seda töötaja tööjärjekorras. Lähtu paigaldatud koopiast, mille selle rakendusega sidusid. Kliendile ei kuvata sisemärkmeid ega teiste inimeste päringuid.
3. **Integratsioon** võib saata teavituse, kui vastav teenus ja toiming on seadistatud. Kontrolli teenuse tulemust eraldi. Kui kiri jäi saatmata, ei tohi süsteem salvestatud päringut kadunuks lugeda ega seda uuesti luua.
4. **Töötaja** võtab päringu töösse ja võtab kliendiga ühendust. Päringu vastuvõtmine ei tähenda veel, et töö on kinnitatud või makstud.

See on võimalik lahendus, mitte Core’is vaikimisi valmis töövoog. Vali ühilduvad paketid või ehita vajalik osa juurde. [Paketid saab kokku siduda](/et/docs/connect-packages) nii, et iga koopia teeb ainult talle lubatud toiminguid. **Taustateenuse** või ajastatud töö võid lisada näiteks järjekorra regulaarseks kontrolliks, mitte ainsaks tõendiks, et vorm salvestas. **Addon** lisab Core’ile platvormivõimekust ega ole selle päringu andmehoidla.

## Tee üks katse, mille jälge saad hiljem jälgida

Ava rakendus privaatses aknas ja saada ainult testandmed, nt märgendiga `TEST-001`. Ava kontori moodul teises seansis. Otsi sama viidet, kontrolli välju ja värskenda mõlemat vaadet. Kontrolli ka kirja teenuse logis või kontrollpostkastis. Kui teenus kinnitab vaid saatmisele vastuvõtmist, ei tähenda see automaatselt, et kiri jõudis kliendi postkasti.

| Proovi | Oodatav tulemus |
| --- | --- |
| Jäta kohustuslik väli täitmata. | Vorm selgitab viga ja säilitab ülejäänud sisendi. Kontorisse ei teki vigast kirjet. |
| Vajuta kaks korda või saada sama päring pärast katkestust uuesti. | Ühe toimingu kohta ei teki kaks kirjet ega kaks kinnitust. Kui brauser ei tea tulemust, kontrolli enne uuesti saatmist kirjet või töö olekut. |
| Keela testkoopias teavituse ühendus. | Salvestatud päring on kontorile ikkagi näha; saatmise viga on eraldi. |
| Vaheta testkliendi kontot või proovi teise testkirje aadressi. | Rakendus ei näita teise kliendi detaile. |
| Tee test enne ja pärast paketi uuendust. | Varem salvestatud päring avaneb ja järgmine test salvestub õigesse koopiasse. |

Kui hiljem lisandub tasumine, testi makseteenuse testkeskkonnas. Brauseri tagasisuunamine ei ole maksetõend. Märgi tellimus tasutuks alles pärast serveris kontrollitud teenuse kinnitust, näiteks allkirjaga makseteadet või kontrollitud päringut makseteenusele. Võrdle ka tellimuse tunnust, summat ja valuutat ning veendu, et kordusteade ei tekita uut kannet.

## Kui tulemus ei klapi

Alusta samast testviitest. Kontrolli, kas rakendus võttis päringu vastu, kas õige moodulikoopia salvestas selle, ning alles siis kas väline toiming õnnestus. Rakenduse **Logs**, **Work → Jobs** taustatöö puhul ja teenuse enda logi vastavad eri küsimustele. Ära lisa logisse võtmeid ega tervet kliendiandmetega vormi. Kui viga on ainult teavituses, paranda seda sammu: kogu päringut pole vaja uuesti saata.

Vaata ka [veebirakenduse avaldamist](/et/docs/landing-page) ja [integratsiooni seadistamist](/et/docs/integrations-guide).
