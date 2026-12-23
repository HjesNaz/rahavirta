# Desire Less – Kuluta vähemmän

Oman talouden sovellus, joka toimii suoraan selaimessa ja asentuu puhelimen kotinäytölle kuin tavallinen sovellus.

**Tietosi pysyvät omassa puhelimessasi.** Sovelluksessa ei ole käyttäjätiliä, palvelinta, mainoksia eikä seurantaa. Tuodut tiedostot luetaan laitteella, eikä mitään lähetetä minnekään. Kaikki tarvittava (fontit, PDF-lukija) on mukana tässä kansiossa, joten sovellus toimii myös ilman nettiä. Ainoa poikkeus on valinnainen valuuttakurssien haku, joka on oletuksena pois päältä.

## Mitä sovellus tekee

- Tuo tiliotteet CSV-tiedostoina mistä tahansa pankista (OP, Nordea, Danske, S-Pankki, Aktia, Säästöpankki, POP, Oma SP, Handelsbanken, Ålandsbanken, Revolut…). Jos tiedostoa ei tunnisteta, sovellus pyytää valitsemaan sarakkeet.
- Tuo sijoitustapahtumat ja omistukset mistä tahansa välittäjästä tai rahastoyhtiöstä, sekä 9A-luovutusvoittoraportin.
- Lukee OmaVeron tapahtumat, verotuspäätöksen, esitäytetyn veroilmoituksen, verokortin ja palkkakuitit (PDF).
- Kassavirta, kulutus luokittain, budjetti ja "voit käyttää tänään" -summa, laina, tavoitteet, osingot ja osinkokalenteri, myyntivoitot ja veroarvio, varallisuusennuste.
- Pikalisäys (+-nappi): menot, tulot, osingot, ostot ja myynnit. Myöhemmin tuotu tiliote tunnistaa samat kirjaukset, joten mitään ei lasketa kahteen kertaan.
- Tapahtumien ja omistusten muokkaus, viisi väriteemaa, päivä- ja yötila, PIN-lukitus, salasanalla suojattu varmuuskopio.
- Suomi ja englanti.
- Näyttää tulevat laskut ennen palkkapäivää ja huomaa uudet tilaukset ja hinnankorotukset
- Kuukausikooste, nettovarallisuuden kehitys sekä asunto, auto ja muut velat
- Harkintalista: ostos odottaa ennen päätöstä
- Androidissa tiliotteen voi jakaa suoraan asennettuun sovellukseen (Jaa → Desire Less). Tiedosto ei lähde puhelimesta.
- Tilien saldo päivittyy tuotujen tiliotteiden mukana
- Vuosikooste ja yrittäjän sivu (tulos, kulut ja paljonko siirtää veroihin)

## Julkaisu GitHub Pagesiin

1. Luo GitHubissa uusi repositorio, esimerkiksi `desire-less`.
2. Valitse **Add file → Upload files** ja raahaa tämän kansion **sisältö** (ei itse kansiota) sivulle. Mukana pitää olla myös piilotiedosto `.nojekyll`. Jos selain ei näytä sitä, voit luoda sen GitHubissa: **Add file → Create new file**, nimeksi `.nojekyll`, sisältö tyhjä.
3. Paina **Commit changes**.
4. Avaa **Settings → Pages**. Valitse **Source: Deploy from a branch**, haaraksi `main` ja kansioksi `/ (root)`, ja paina **Save**.
5. Hetken päästä sovellus on osoitteessa `https://<käyttäjänimi>.github.io/desire-less/`.

Komentoriviltä sama onnistuu näin:

```bash
cd desire-less
git init -b main
git add .
git commit -m "Desire Less"
git remote add origin https://github.com/<käyttäjänimi>/desire-less.git
git push -u origin main
```

Sen jälkeen ota Pages käyttöön kohdan 4 mukaisesti.

## Asennus puhelimeen

- **Android (Chrome):** avaa sovelluksen osoite, paina valikosta **Asenna sovellus** tai **Lisää aloitusnäyttöön**. Sovellus aukeaa omaan ikkunaansa ja toimii ilman nettiä. Kuvaketta pitkään painamalla saat pikavalinnan **Lisää meno**.
- **iPhone (Safari):** jaa-painike → **Lisää Koti-valikkoon**.

Kaikki tiedot tallentuvat kyseisen selaimen omaan tallennustilaan kyseisellä laitteella. Jos vaihdat puhelinta tai selainta, siirrä tiedot varmuuskopiolla (Tuonti-sivun lopussa).

## Päivittäminen

Korvaa tiedostot uusilla versioilla ja tee commit. Sovellus hakee uuden version, kun se avataan seuraavan kerran netin ollessa päällä. Tiedot säilyvät, koska ne ovat laitteella eivätkä repositoriossa.

## Tiedostot

| Tiedosto | Mitä |
|---|---|
| `index.html` | Koko sovellus |
| `manifest.webmanifest` | Asennettavuus: nimi, kuvakkeet, värit |
| `sw.js` | Service worker, joka tallentaa sovelluksen omat tiedostot välimuistiin offline-käyttöä varten. Se ei lähetä mitään. |
| `fonts/` | Fontit (SIL Open Font License 1.1, ks. `fonts/LICENSE-fonts.txt`) |
| `lib/` | PDF-lukija pdf.js 3.11.174 (Apache License 2.0, ks. `lib/LICENSE-pdfjs.txt`) |
| `icons/` | Sovelluksen kuvakkeet |
| `.nojekyll` | Kertoo GitHub Pagesille, että tiedostot julkaistaan sellaisinaan |

## Huomioita

- Claude-arvio ja viikoittainen osinkotarkistus toimivat vain Claude-sovelluksessa. Tässä versiossa ne on piilotettu, eikä sovellus ota yhteyttä mihinkään palveluun.
- **Valuuttakurssit (valinnainen):** Asetuksista voi kytkeä päälle Euroopan keskuspankin päivittäisten kurssien haun Frankfurter-palvelusta (frankfurter.dev). Pyynnössä ei lähetetä mitään käyttäjän tietoja. Kursseilla päivitetään ulkomaisten omistusten euroarvo ja muunnetaan keskihinta ostopäivän kurssilla.
- Verolaskelmat ovat arvioita, eivätkä ne ole sijoitus-, vero- tai oikeudellista neuvontaa.

## Lisenssi

Sovelluksen oma koodi: © HjesNaz Games (Tmi Johannes Ollila). Kolmannen osapuolen osien lisenssit ovat kansioissa `fonts/` ja `lib/`.

---

### In English

Desire Less is a personal finance app that runs entirely in the browser and installs to the phone's home screen. All data stays on the device: no account, no server, no ads, no tracking, and it works offline. To publish it, upload the contents of this folder to a GitHub repository and enable **Settings → Pages → Deploy from a branch → main / root**.
