# Integratsioonide seadistamine Workspace’is

Alusta ühest kontrollitavast toimingust. Kui kontor tahab näha e-poe tellimuse seisu, on esimene proov ühe testtellimuse lugemine. Kirjade saatmine, tellimuste muutmine ja avalik kliendivaade võivad tulla hiljem eraldi otsustena.

## Seadista ühendus ühele proovile

1. **Vaata tarbija nõudeid.** Ava mooduli või rakenduse **Requirements** või manifest. Tee kindlaks integratsiooni ID, vajalikud toimingud ning see, kas ühendus on nõutav või valikuline.
2. **Leia õige pakett.** Vali usaldatud allikas ja kontrolli paigaldatud integratsiooni enda juhendit. Teenuse nimi üksi ei taga, et see koopia teeb sinu töö jaoks vajaliku päringu.
3. **Määra vajalikud seaded.** Kasuta paketi **Environment** või **Configuration** vaadet. Vali võimalusel eraldi testkonto ja ainult proovi jaoks vajalikud õigused. Kui pakett toetab juba seadistatud ühendusprofiili, vali see kinnitusega võtmeid uuesti jagamata.
4. **Luba ja seo.** Kontrolli integratsiooni valmisolekut. Kui tarbija nõuab eraldi valikut, vali selle seadetes sobiv paigaldatud teenuseühendus ja vajadusel konkreetne profiil.
5. **Proovi tarbija enda vaatest.** Loe ohutu näidiskirje ja võrdle vastust algallikaga. Kui seal on õige tulemus, kontrolli, et mööduva vea või puuduva kirje puhul ei näidataks kliendile vana infot värskena. Alles siis katseta päris töövoogu.

## Millist ühendust on vaja?

| Vajadus | Mida kontrollida? |
| --- | --- |
| Tuua Workspace’i pakette GitHubist | Vali õige hoidla ja haru. Privaatse hoidla puhul kontrolli kirjutamisõigust andmata, kas lugemiseks vajalik ligipääs on olemas. |
| Tuua oma domeenilt liiklus kindlasse rakendusse | Cloudflare’i tunneliühendus või seadistatud pöördproksi on liikluse tee, mitte luba Core’i haldus avalikuks teha. Vaata [veebilehe avaldamise juhendit](/et/docs/landing-page). |
| Kasutada andmebaasi, kirjasaatjat või muud välist API-t | Loe paigaldatud paketi lepingut. Supabase, Resend, Stripe või mõni muu teenus vajab sobivat paketti ja sinu enda teenusekontot; see ei ole üldine Core’i paigaldusnõue. |

## Kui ühendus ei tööta

- **Pakett on paigaldatud, aga pole valmis:** kontrolli nõutud võtmeid, paketi olekut ning täpset ühendust ja profiili. Salvestatud varjatud väärtus ei ole tühi.
- **Test töötab, aga mooduli päring mitte:** kontrolli tarbija deklareeritud toimingut, pakettide allikapiiri ja seda, kas tarbijal on ühendus kinnitatud. Integratsiooni vaates töötav test ei anna teisele paketile ligipääsu.
- **Päring ja tulemus erinevad:** vaata paketi logi ning võrdle testkirjet algteenusega. Lugemistest ei tõenda, et kiri saadeti või makse töödeldi. Muutva toimingu puhul selgita enne kordamist välja, kas esimene katse võis juba õnnestuda.

Ära lisa võtmeid, tokeneid ega webhook'i saladusi avalikku lehte, aadressiribale, Giti ega kuvatõmmisele. Core töötab sinu keskkonnas; kasutatava teenuse kontot, õigusi ja kasutusmahtu haldad sina.

[Integratsioonide viide](/et/docs/integrations) selgitab ID-de ja profiilide erinevust. [Pakettide ühendamise juhend](/et/docs/connect-packages) sobib järgmise sammuna.
