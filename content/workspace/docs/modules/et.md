# Moodulid: töövahend sinu Workspace’is

Moodul on paigaldatav töövahend, millega tehakse korduvat tööd: näiteks vaadatakse tööde seisu, hallatakse saabunud päringuid või kinnitatakse tellimus enne üleandmist. Need on kasutusnäited, mitte lubadus, et vastav pakett tuleb Core’iga kaasa. Core käitab sinu valitud mooduleid enda paigalduses.

## Moodul, rakendus või integratsioon?

Kujutle, et klient saadab tellimuse ja kontor kinnitab tarneaja. **Application** võib pakkuda kliendile tellimisvormi; **Module** kuvab kontori tööjärjekorda ja lubab tarneaega kinnitada; **Integration** teeb deklareeritud ühenduse, kui näiteks tellimused tuleb lugeda olemasolevast e-poest. **Service** on kasutajaliideseta taustaprotsess (manifestis Node-integratsioon); **Addon** täiendab Core’i võimekust. Töö alustamiseks pole vaja kõiki viit: esmalt vali üks konkreetne töölõik.

## Paigalda ja proovi

1. Ava **Library → Modules**, leia usaldatud allikast moodul ja vaata selle **Requirements** osa.
2. Paigalda moodul. **Installed** tähendab, et koopia on olemas, mitte et kõik nõuded on täidetud või ühendused töötavad.
3. Ava **View**, seejärel vajadusel mooduli **Settings**. Vali deklareeritud ühendused ja täida vajalikud seaded. Kui moodul pakub dokumentatsiooni, vaata selle enda **Readme** ja **Docs** vaateid.
4. Tee üks ohutu proovitöö: näiteks loo testpäring ja kontrolli, kes seda tegelikult näeb. Paigaldatud koopiatel on eraldi konfiguratsioon. Kui tahad kahte koopiat eri eesmärkidel kasutada, kontrolli ka nende andmeallikaid ja õigusi.

## Mis jääb sisemiseks?

Mooduli paigaldamine ei avalda seda veebis ega lisa seda automaatselt kõigile rakendustele. Ühilduv rakendus võib mooduli vaate või deklareeritud toimingu kasutusele võtta eraldi ühenduse ja õiguste kaudu. Mooduli sisemärkmed ei pea kliendivaatesse minema. Mõned moodulid hoiavad seisundit lokaalselt; välist andmebaasi on vaja ainult siis, kui konkreetne pakett seda nõuab.

Kui ehitad ise, loe [mooduli loomist](/et/docs/create-module) ja [pakettide ühendamist](/et/docs/connect-packages). Kui vajad esmalt välist andmeallikat, vaata [integratsioonide viidet](/et/docs/integrations).
