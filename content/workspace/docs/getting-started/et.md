# Paigalda Workspace Core ja proovi üht töövoogu

Alusta ühest kohast, kus täna tehakse sama tööd kaks korda. Näiteks kui kontor kopeerib e-poe tellimusi lao tabelisse, ei pea katseks e-poodi ega tabelit kohe välja vahetama. Paigalda Core, lisa üks usaldatud pakett ja proovi kõigepealt ühe näidistellimusega.

**Sa vajad:** Dockerit koos Compose’iga, püsivat kettaruumi ja ligipääsu seadmele, kus Core töötab. Domeeni ega OUX-i kontot kohalikuks alustamiseks vaja ei ole. Sina valid seadme ning haldad paigaldust, uuendusi ja varukoopiaid.

## 1. Vali, kus Core töötab

| Kui tahad… | Alusta siit |
| --- | --- |
| Proovida enda arvutis | Docker Desktop Windowsis või macOS-is, või Docker Engine koos Compose’iga Linuxis. Ava Core esialgu samast arvutist. |
| Hoida Core’i kogu aeg töös | Kasuta Dockerit toetavat serverit või NAS-i, millel on piisavalt kettaruumi. Proxmoxi puhul võib Docker töötada näiteks Linuxi virtuaalmasinas. |
| Kasutada Coolifyd või muud konteinerihaldurit | Kasuta Core’i avaldatud tõmmist, suuna vajalik port ja määra püsiv salvestus konteineri teele `/data`. Compose’i fail ei ole eraldi nõutav, kui haldur teeb samaväärse seadistuse. |

## 2. Käivita Docker Compose’iga

1. Salvesta [docker-compose.yml](https://raw.githubusercontent.com/Osauhing-X/public/www/assets/downloads/workspace/docker-compose.yml) eraldi kausta. See kasutab tõmmist `ghcr.io/osauhing-x/workspace-core:latest` ning püsivat köidet `core-data`, mis on ühendatud konteineri teele `/data`.
2. Kui teed ainult kohalikku katset, muuda failis pordiseos `"3000:3000"` kujule `"127.0.0.1:3000:3000"`. Siis pääseb Core’ile ligi ainult Dockeri hostist. Teisest seadmest testimiseks kasuta hosti kohtvõrgu aadressi ja piira ligipääs usaldatud võrguga. Ära ava Core’i haldusporti internetti.
3. Ava terminal selles kaustas ja käivita:

```sh
docker compose pull
docker compose up -d
docker compose ps
```

Ava samas seadmes `http://localhost:3000`. Kui Core töötab teises masinas, tähendab `localhost` sinu enda arvutit, mitte serverit. Kasuta selle asemel Dockeri hosti kohtvõrgu aadressi ja suunatud porti.

## 3. Loo kohalik omanikukonto

Esimesel avamisel vali **Create the owner account** ning sisesta e-posti aadress ja parool (vähemalt 12 märki). Autentimisrakendusega kaheastmelise kinnituse saad lisada kohe või hiljem. See on sinu Core’i kohalik konto, mitte OUX Iseteeninduse konto.

Kui leht ei avane, vaata esmalt, kas `docker compose ps` näitab teenust käivitatuna. Seejärel kontrolli logisid käsuga `docker compose logs --tail=80 core`. Kui port 3000 on hostis kasutusel, muuda pordiseose vasakut numbrit ja kasuta brauseris uut porti; konteineri sisemine port jääb 3000.

## 4. Proovi üht paketti ja kontrolli tulemust

1. Ava **Library → Packages**. Lisa sobiv allikas, näiteks GitHubi hoidla või ZIP, ja vaata üle paketi kirjeldus ning nõuded. Core’i käivitamiseks ei pea tasulist kataloogi kasutama.
2. Vali pakett ning paigalda see. Kui see vajab ühendust või keskkonnamuutujat, järgi konkreetse paketi juhiseid. Ära lisa päris kliendiandmeid ega tootmise võtmeid enne, kui test töötab.
3. Ava paigaldatud pakett Library vastava tüübi alt. Tee üks terviklik proov: näiteks sisesta näidistellimus ja vaata, kas see jõuab õigesse töövaatesse.
4. Kui midagi jäi pooleli, ava esmalt **System → Logs** ja vaata seejärel paketi enda logisid. Vanemas versioonis võivad need vaated olla **Work → Jobs** või **System → Processes**. Roheline käivitusolek üksi ei näita, et andmed jõudsid õigesse kohta.

## Enne kui võtad selle igapäevasesse kasutusse

Varunda `/data` sisu ja juurutuse seadistus ning proovi taastamist eraldi testpaigaldises. Ära muuda kasutusel oleva Compose’i projekti nime või köidet juhuslikult: Core võib siis käivituda uue tühja köitega. **Ära kasuta uuendamisel `docker compose down -v`**: see eemaldab Compose’i nimetatud köited.

## Kui uuendad olemasolevat paigaldust

Pärast varundamist ja aktiivsete tööde kontrolli käivita olemasolevas Compose’i kaustas järgmised käsud:

```sh
docker compose pull
docker compose up -d --timeout 45
docker compose ps
```

Ava Core uuesti, kontrolli üht olulist töövoogu ning vaata, kas ajastused ja rakendused töötavad. Hoia eelmine tõmmise digest ja uuenduseelne varukoopia alles. Üksnes vana tõmmise käivitamine ei pruugi taastada uuendusega muudetud andmeid.

Edasi: [seaded, varundamine ja uuendamine](/et/docs/settings) · [teenuste ühendamine](/et/docs/integrations-guide) · [ainult vajaliku rakenduse avaldamine](/et/docs/landing-page).

[Tagasi: Workspace Core’i ülevaade](/et/docs/workspace-core)
