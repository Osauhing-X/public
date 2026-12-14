# Workspace’i paketi testimine ja tõrkeotsing

Enne jagamist paigalda pakett samast ZIP-failist või repositooriumist, mida hakkab kasutama teine inimene. Otse lähtekaustast avatud leht ei näita, mida Core tegelikult paigaldab, kuvab või lubab. Kasuta eraldi testpaigaldust ja prooviandmeid.

Pane kirja Core’i versioon, paketi versioon, allikas ja paigaldatud eksemplari ID. Katseta selle Core’i versiooniga, mida pakett lubab toetada. Kui näide kasutab uusi juhendi-, külgriba- või API-kaustu, märgi see [arenduseelvaateks](/et/docs/package-extensions), kuni sama käitumine on avaldatud versioonis kinnitatud.

## Mida iga paketitüübi puhul kontrollida?

| Tüüp | Kontrolli tulemust | Kontrolli, mis juhtub vea korral |
| --- | --- | --- |
| **Moodul** | [Näidisloenduril](/et/docs/create-module) lisa üks ja laadi leht uuesti. Tulemus peab olema `1`. Värskelt paigaldatud teisel eksemplaril peab olema `0`. | Saada toiming, mida töötleja ei toeta. Päring peab ebaõnnestuma ja loenduri väärtus jääma samaks. |
| **Integratsioon** | Seo õige testkonto ja kutsu üks [deklareeritud toiming](/et/docs/connect-packages). Kontrolli nii edukat vastust kui ka selle andmevälju. | Eemalda ühendus või toimingu luba. Ühendust vajav päring peab arusaadavalt ebaõnnestuma, ilma et vastus avaldaks võtit. |
| **Rakendus** | Ava paigaldatud rakenduse URL. Kontrolli lehte, üht lisafaili ja lehe taaslaadimist tegelikul sisemisel või pordiga aadressil. | Logi välja ja veendu, et sisemine rakendus on kaitstud. Avaliku rakenduse puhul kontrolli, et kättesaadavad on ainult külastajatele mõeldud failid. |
| **Teenus** | Jälgi ühe ajastatud töö käiku või püsiprotsessi käivitumist. Kontrolli nii logi kui ka tekkinud kirjet. | Muuda üks testsõltuvus ajutiselt kättesaamatuks. Taasta see ja vaata, mis juhtub järgmisel käivitusel ning kas sama sisend tekitab duplikaadi. |
| **Add-on** | [Toetatud Core’i funktsiooni](/et/docs/addon-extension-points) puhul kontrolli, et see ilmub õigesse kohta, kui Add-on on paigaldatud ja lubatud. | Keela Add-on testpaigalduses ja vaata, et selle menüükirje kaob. Proovi otseaadressi eraldi kasutajana, kellel puudub ligipääs. |

Kui pakett pakub mitut liiki võimekust, tee läbi kõik sobivad kontrollid.

## Alusta nähtavast sümptomist

| Mida näed? | Mida järgmisena vaadata? |
| --- | --- |
| Lähtekoodis tehtud muudatust pole näha | Vaata paketi valitud allikat ja paigaldatud versiooni. Värskenda vajadusel allikat ja rakenda uuendus õigele eksemplarile. Brauseris lehe laadimine ei paigalda muudetud lähtefaile. |
| Põhivaade või külgriba vahekaart puudub | Põhivaate puhul kontrolli paigaldatud manifesti välja `ui.document`. Eraldi külgriba vahekaardi jaoks kontrolli eelvaates faili `sidebar/<tab>/index.html`. `ui.tab_label` nimetab mooduli põhivaate lingi, kuid ei loo külgriba vahekaarti. Katseta paketi enda lehel. |
| Juhend avaneb, aga suhteline link ei tööta | Kontrolli eelvaates, kas sihtfail on paigaldatud koopias olemas ja **Information** dokumendiloendis nähtav. Vaata failinime suur- ja väiketähti ning arvesta suhtelist rada sellest failist, kus link asub. |
| API töötab administraatoril, aga mitte tarbijal | Kontrolli tarbija deklaratsiooni, valitud pakkuja eksemplari ja konkreetse toimingu luba. Veendu, et mõlemad eksemplarid sobivad selles kontekstis ühendamiseks. Administraatori päring ei tõesta tarbija ligipääsu. |
| Toiming töötab, aga tarbija ei saa faili lugeda | Eelvaates on toimingu- ja failiload eraldi. Kontrolli pakkuja **Settings → Data access** seadet, ühendust ja suhtelist rada kaustas `data/`. Kui tarbija vajab ainult toiminguid, jäta faililuba välja. |
| Rakendus töötab, aga leht või fail annab 404 | Võrdle paigaldatud URL-i ja manifestis määratud veebijuurt. Kui staatiline rakendus asub aadressi alamrajal, kasuta näiteks `./assets/site.css`. Kui rakendus ei käivitu, vaata paketi logi. |

## Katseta ka uuendamist

1. Paigalda eelmine toetatud paketiversioon ja loo üks äratuntav testkirje.
2. Jäta paketi ID samaks, tõsta versiooni ja paigalda uuendus samast allikast. Veendu, et varasem kirje on alles ja uus käitumine töötab.
3. Kontrolli uuesti ühendusi ja keelatud ligipääsu. Kui kasutad eelvaate külgriba, proovi vahekaarte vahetada, sulgeda Escape’iga ja uuesti avada kitsas ning laias vaates. Põhitegevus peab töötama ka suletud külgribaga. Kui jagad avalikku rakendust, kontrolli selle täpset avalikku aadressi väljalogituna.
4. Pane järgmisele testijale kirja sisend, oodatud tulemus, tegelik tulemus ja vahele jäänud kontrollid. Ära jaga logides või ekraanipiltidel võtmeid, küpsiseid ega päris kliendiandmeid.

**Näide testimärkmest:** „Näidisloendur 1.0.0 → 1.1.0, Core [versioon]: A näitas pärast uuendust endiselt 1 ja värske B näitas 0. Valikuline `count`-toiming ebaõnnestus enne loa andmist ja tagastas pärast A sidumist 1. Faililuba ega avaliku rakenduse aadressi ei katsetanud.” Hoia eelvaate ja avaldatud versiooni tulemused eraldi.

Tagasi: [paketi struktuur](/et/docs/package-structure) või [viie paketitüübi võrdlus](/et/docs/package-types).
