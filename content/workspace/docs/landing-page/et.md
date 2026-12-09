# Avalda veebirakendus, mitte Core’i haldus

Kas tahad näidata oma ettevõtte kodulehte, võtta vastu päringuid või avada kliendile oma tellimuse seisu? Avalik aadress kuulub **rakendusele**. [Workspace Core](/et/docs/workspace-core) käitab seda sinu seadmes või sinu valitud majutuses; Osaühing X ei majuta sinu rakendust automaatselt. Core’i haldus hoia esimesel katsel sisevõrgus.

## Alusta ühest lehest

Vali üks tulemus, mida külastaja peab saama: näiteks lugeda hooldusteenuse tingimusi ja leida kontakt. Kui leht koosneb HTML-ist, CSS-ist, JavaScriptist ja piltidest, piisab staatilisest rakendusest. Selle paketis on `manifest.json`, `runtime.type: "static"`, dokumendikataloog (nt `public`) ning selle juurfail `index.html`. Core ei käivita staatilise paketi paigaldamisel npm-i ega koosta lähtekoodi. Kui kasutad raamistikku, lisa paketti valmis ehituse failid või vali sobiv käitamisviis. Vaata [rakenduse loomise juhendit](/et/docs/create-application).

Kui klient peab saatma vormi või vaatama enda andmeid, on lisaks vaja serveripoolset töötlust ja sobivaid ühendusi. **Rakendus** annab lehe ja kliendile ligipääsu, **moodul** saab salvestada päringu ja halduri tööjärjekorra ning **integratsioon** saadab vajadusel teenuse kaudu kinnituse. **Taustateenus** sobib pikalt töötavaks eraldiseisvaks protsessiks; **addon** laiendab Core’i enda võimalusi, näiteks võrguühenduse seadistamisel. Ükski neist ei pea olema esimese kodulehe kohustuslik osa. Website’i ja Routesi sidumine on ühe sobiva paketikombinatsiooni võimalus, mitte avaldamise eeltingimus.

## Käivita ja kontrolli kohapeal

Lisa usaldatud paketi allikas **Library → Packages** kaudu. Paigalda see **Library → Applications** alt ja ava paigaldatud koopia. Käivita rakendus, kui see veel ei tööta. Ava juurleht ja üks alamleht ning kontrolli, et stiil, pildid ja keelevalik laevad ka värskendamisel. Kui käivitamine nurjub, alusta rakenduse vahekaardilt **Logs**.

Eraldi pordiga rakenduse Core’is töötamine ei tähenda, et port on Dockerist või internetist kättesaadav. Vaata **Settings → Access & network** alt rakenduse tegelikku porti. Otse konteineriväliseks ligipääsuks on vaja vastavat pordikaardistust või sama võrgu proksit; ära ava testiks kogu rakenduste pordivahemikku.

## Seo avalik aadress alles siis, kui leht töötab

Näide: külastaja avab `www.example.com`, sina haldad Core’i eraldi sisevõrgu aadressil. Kasuta täpset hostinime, mitte URL-i koos protokolli või teega.

- **Core’i kaudu suunamine:** säilita proksis või tunnelis külastaja algne hostinimi. Core seob täpse registreeritud hostinime eraldi pordiga rakendusega. Praeguses Core’is ilmub rakenduse **Settings → Access & network → Domains** väli, kui Cloudflare Connector addon on paigaldatud. Addoni paigaldamine üksi ei loo toimivat tunnelit ega DNS-kirjet.
- **Otse rakendusele suunamine:** kui sinu proksi jõuab rakenduse pordini, võib HTTPS-i lõpetav proksi saata liikluse otse sinna. Sel juhul ei tee Core’i domeeniside suunamist. Konteineri või hosti võrgutee peab selleks juba toimima.

Avalik nimi vajab toimivat DNS-i ja HTTPS-i. Core’i sisselogimine ei kaitse automaatselt eraldi pordi ega avaliku hostinime taga olevat rakendust. Kui rakendus vajab kliendikontosid, seadista ja testi nende õigused rakenduses endas. Hoia võtmed serveris, mitte brauserisse saadetavas failis.

## Viimane kontroll enne lingi jagamist

- Ava avalik nimi privaatses aknas, võimalusel teise internetiühenduse kaudu. Kontrolli, et näed rakendust, mitte Core’i haldust.
- Ava otse üks alamleht, värskenda seda ja proovi vigast aadressi. Veendu, et keelevalik, failid ja veateade töötavad.
- Proovi põhitoimingut nii õnnestumise kui ka katkestuse korral. Vaata, kas see salvestus päriselt ja kas külastajale kuvatav teade vastab tulemusele.

Kui leht võtab vastu päringuid, jätka [kliendi töövoo kontrolliga](/et/docs/customer-workflows).
