# Integratsioonid: turvaline ühendus töövahendite vahel

Integratsioon ei ole ainult võtme sisestamise vorm. See määrab, millist teenust võib kasutada ja milliseid serveritoiminguid tarbiv pakett tohib kutsuda. Näiteks tellimuste moodul võib vajada õigust lugeda tellimuse seisu, ilma et ta saaks saata kirju, muuta tooteid või lugeda ühenduse toorvõtit.

## Kolm asja, mida mitte segi ajada

| Mõiste | Mida see tähendab? |
| --- | --- |
| **Integratsiooni ID** | Manifestis olev püsitunnus, mille järgi tarbiv pakett deklareerib vajaliku ühenduse ja toimingud. |
| **Paigaldatud ühendus** | Konkreetne Core’i paigaldatud koopia. Sama integratsiooni kaks koopiat võivad kasutada eri kontosid või eri eesmärki. |
| **Ühendusprofiil** | Toetatud paketi puhul valik juba määratud ühendusseadete taaskasutamiseks. See ei loo teenusekontot ega kopeeri võtmeid tarbijale. |

Kui tarbija vajab kindlat ühendust või profiili, vali ja kinnita see tema seadetes. Sama nimi või ID teises allikas ei anna automaatselt ligipääsu. Kui valitud profiil eemaldatakse või asendatakse, võib tarbija vajada uuesti kinnitamist; ta ei tohiks märkamatult teise konto peale minna.

## Milliseid toiminguid pakett päriselt teeb?

Vaata paigaldatud integratsiooni **Information** vaate dokumente või paketi enda juhendit. Manifest ja juhend ütlevad, millised toimingud vahelülis teostati, milliseid õigusi ja võtmeid need vajavad ning milliseid andmeid tagastatakse. Välisteenuse pikk API-loend ei tähenda, et Workspace’i pakett kõiki neid toiminguid toetab.

Keskkonnatabelis on salvestatud saladus varjatud. Väärtuse muutmise väljal saab sisestada uue väärtuse; juba salvestatud saladuse vaatamine on eraldi kohaliku administraatori toiming. Kui pakett näitab valikulist aruandevaadet, uuenda seda eraldi **Load** või **Refresh** nupuga. Tavalisel lehe avamisel teenuse käitlejat ei käivitata. Aruanne kuvab piiratud andmeid, mitte suvalist HTML-i; teadmata mahtu ei tohiks kuvada nullina. Aruande värskendamine ei ole luba välisteenuses muutusi teha.

Jätka [integratsiooni seadistamisega](/et/docs/integrations-guide) või, kui kirjutad ühenduse ise, vaata [integratsiooni loomise õpetust](/et/docs/create-integration) ja [pakettide ühendamist](/et/docs/connect-packages).
