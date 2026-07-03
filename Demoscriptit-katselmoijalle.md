# DEMOSKRIPTIT SIIRRETTY EDUUNI wikiin / Confluenceen.

# 
OPH-706:
* Piilotettiin "aws-prod" tuotannossa. 
#
VA-359-2 VA-359-3
* Mene https://testi.virkailija.valtionavustukset.oph.fi/admin 
* Huomaa että sivu uudelleen ohjaa https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/
* Mene https://testi.virkailija.valtionavustukset.oph.fi/admin/
* Huomaa että tämäkin toimii
* Huomaa myös sivulla oleva ohjeistus valita avustushaku yllä olevasta listasta
* Totea että avustushakua ei tarvitse enää olla valittuna, että sivusto toimisi
#
* Mene https://testi.virkailija.valtionavustukset.oph.fi/
* Huomaa että sivu uudelleen ohjaa https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/
* Huomaa että avustushakua ei ole valittu ja alasveto valikko ohjeistaa valitsemaan avustushaun
* Mene https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/ ja totea sama
#
* Avaa dev toolsit selaimessa ja laita slow 3g tai vastaava throttlaus päälle
* Mene https://testi.virkailija.valtionavustukset.oph.fi/admin
* Huomaa että sivulle ilmestyy "Ladataan tietoja..." indikaattori
* Totea että tämä sivu näytetään vain jos sivun latauksessa kestää "pitkään" (yli 300ms) kunnes tarvittavat tiedot on ladattu
* Totea että tämä ominaisuus on hakujen hallinta, hakemusten arviointi, koodienhallinta ja haku sivuilla


# VA-296-2

## Avustushaun valmistelu
* Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=578
* Klikkaa "kopio uuden pohjaksi
* Syötä "asianumero": 340/2015
* Syötä "Haun nimi": VA-296 sähköpostit allekirjoittaneille
* Valitse projektiksi "kanankasvatuksen tuki"
* Klikkaa "lainsäädäntö" -> "valtionavustuslaki"
* Valitse "TA-tili" -> 6.6.6.6 ; "koulutusaste" → "poikkeus"
* Valitse "maksumenotili" → "5000" ; "Tositelaji" → "XE"
* Syötä "Määräraha" → 1 ; "arvioitu maksupäivä" → "tänään"
* Syötä "hakuaika" alku kenttään eilinen päivä
* Klikkaa "tila" → julkaistu

## Hakemuksen täyttäminen
* Klikkaa "hakulomake"
* Klikkaa "Linkki hakuun → Suomeksi"
* Syötä sähköpostiosoitteesi
* Klikkaa linkkiä saamastasi sähköpostista
* Syötä
* y-tunnus: 2050864-5
* Hakijan virallinen sähköpostiosoite: [sun sähköpostiosoite]
* Syötä omat yhteystietosi
* Omistajatyyppi: valtio
* Maakunta: ahvenanmaa

* Allek. omaa. hlö: [Sun nimi]
* Sähköposti: [sun email plus-suffiksilla], esim kalle.koodari+eka-nimi-listassa@reaktor.com

* Allek. omaa. hlö: [Sun nimi]
* Sähköposti: [sun email plus-suffiksilla], esim kalle.koodari+toinen-nimi-listassa@reaktor.com

* Tilinumero: FI95 6682 9530 0087 65
* SWIFT: OKOYFIHH
* Opiskelijamäärä: 1
* Haettava euromäärä kokonaislukuna: 1
* Klikkaa "lähetä käsiteltäväksi"

## Hakemusten hyväksyminen
* Mene sivulle: https://testi.virkailija.valtionavustukset.oph.fi/
* Syötä hakuajan viimeinen päivä menneisyyteen
* Klikkaa hakemusten arviointi
* Ukota hakemukselle käyttäjä "_valtionavustus"
* Klikkaa Hakemuksen tila -> Hyväksytty
* Syötä "Hyväksytty (summa)"-kenttään 1

## Päätöksen lähetys
* Mene sivulle: https://testi.virkailija.valtionavustukset.oph.fi/
* Klikkaa "hakujen hallinta"
* Klikkaa "ratkaistu"
* Klikkaa "päätös" → "lähetä 1 päätöstä"

## Toiminnallisuuden toteaminen
* Totea, että päätösten lähettämisen jälkeen lähetä-napin alla olevaan taulukkoon on ilmestynyt antamasi sähköpostit
* Avaa sähköpostisi ja totea, että sähköposti on lähetetty osoitteisiin
  * sun.nimi+eka-nimi-listassa@reaktor.com
  * sun.nimi+toinen-nimi-listassa@reaktor.com