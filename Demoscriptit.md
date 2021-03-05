# Demoamatta

### [VA-40](https://jira.csc.fi/browse/VA-40) Muutospäätösprosessi

#### Avustushaun luonti ja hakemuksen käsittely

* Kopioi avustushaku 360 uuden avustushaun pohjaksi
  * Mene https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=360
  * Klikkaa "Kopioi uuden pohjaksi" linkkiä "Haun tiedot" välilehdellä
* Laita avustushaku julkaisukuntoon
  * Anna avustushaulle asianumero: `40/2021`
  * Anna haulle nimi: `VA-40 avustushaku demo`
  * Muuta hakuajaksi `1.1.2021 0.00` - `31.12.2021 23.59`
  * VA-40-17: Mene päätös-välilehdelle
    * Aseta hankkeen alkamispäiväksi 01.01.1969
    * Aseta hankkeen päättymispäiväksi 01.01.4200
* Muuta avustushaun tilaksi `Julkaistu`
* Siirrytään hakemukselle
  * Mene "Hakulomake" välilehdelle
  * Avaa hakulomake uuteen välilehteen "Linkki hakuun" otsikon alta "Suomeksi" linkistä

* Annan oma sähköpostiosoitteesi ja paina "Luo uusi hakemus"
* Avaa hakemus sähköpostiisi saapuvasta linkistä
* Täytä hakemus
  * Hakijan tiedot -osio
    * Anna Y-tunnukseksi `2447229-9`
    * Vaihda Hakijan virallinen sähköpostisooite kenttään oma sähköpostisi
    * Täytä "Yhteyshenkilö" ja "Puhelinumero" kenttiin omat tietosi
    * Valitse "Omistajatyyppi" kohtaan `Liiketaloudellisin perustein toimiva yhtiö`
    * Valitse "Maakunta" pudotusvalikosta `Uusimaa`
    * Täytä "Allekirjoitusoikeuden omaava henkilö" ja "Sähköposti" kenttiin omat tietosi
    * Täytä "Tilinumero IBAN-muodossa" kenttään `FI95 6682 9530 0087 65` ja "Pankin BIC/SWIFT-koodi" kenttään `OKOYFIHH`
    * Täytä "Opiskelijamäärä, nuorten oppimäärä" kenttään `0`
    * Täytä "Opiskelijamäärä, aikuisten oppimäärä" kenttään `10`
  * Hankkeen tiedot -osio
    * Täytä "Hankkeen nimi" kenttään `Testihanke jatkoajan hakuun`
    * Valitse "Mitä kieliryhmiä hankkeen toiminta koskee?" kohtaan Suomi ja Ruotsi
  * Hankesuunnitelma -osio
    * Valitse "Valitse avustuskohteet, joihin toiminta kohdistuu" kohdassa `Opetuksen lisääminen`
    * Täytä "Tavoite" kenttään `Tavoitteena on lisätä opetusta`
    * Täytä "Toiminta" kenttään `Toiminta on opetuksen lisäämistä`
    * Täytä "Budjetti" kenttään `Kyllähän budjettia voisi olla enemmän`
    * Täytä "Hankkeen vaikutukset/vaikuttavuus" kenttään `Opetus vaikuttaa lisääntyneen`
    * Täytä "Hankkeen alkamisaika" kenttään `1.6.2021`
    * Täytä "Hankkeen päättymisaika" kenttään `31.12.2021`
  * Talousarvio -osio
    * Valitse "Onko kustannukset ilmoitettu arvonlisäverollisina?" kohtaan `Kyllä`
    * Täytä "Henkilöstömenot 1" kohtaan selitteeksi `Palkat` ja summaksi `10000`
    * Täytä "Omarahoitus" kohtaan `2000`
  * Paina "Lähetä käsiteltäväksi" painiketta sivun yläreunassa
* Palaa virkailijan näkymään
  * Muuta avustushaun päättymisaika menneisyyteen: `3.1.2021 klo 0.00`
* Siirry "Hakemusten arviointi" -osioon sivun ylälaidasta
  * Valitse hakemukselle valmistelijaksi `_ valtionavustus`
  * Avaa hakemus arviointinäkymässä
  * Valitse "Hakemuksen tila" kohtaan `Hyväksytty`
  * Täytä "Perustelut hakijalle suomeksi" kenttään `Hyvältä kuulostaa`
  * Täytä "Menot yhteensä" kenttään `10000`
* Palaa "Hakujen hallinta" -osioon sivun ylälaidasta
  * Aseta avustushaku tilaan `Ratkaistu`
  * Siirry "Päätös" välilehdelle
  * Scrollaa sivun loppuun ja lähetä pöötks painamalla "Lähetä 1 päätöstä" ja "Vahvista lähetys"

#### The Muutospäätösprosessi

* Yhteyshenkilön tietojen muutos
  * Siirry päätösmailin linkillä muutoshakemukselle
  * Muuta yhteyshenkilön tietoja (pidä sähköposti validina esim. etunimi.sukunimi+foobar@reaktor.com)
  * Paina sivun ylälaidasta "Tallenna muutokset"
  * Päivitä sivu ja huomaa, että puhelinnumero on päivittynyt
  * Hakemusten arviointi sivulla näkyy myös päivitetyt tiedot
* Jatkoajan hakeminen
  * Valitse "Haen pidennystä avustuksen käyttöajalle"
     * VA-40-17: Huomioi, että Voimassaoleva päättymisaika" - kentässä lukee 01.01.4200
  * Täytä "Uusi päättymisäaika" kenttään `31.05.2022`
  * Täytä "Perustelut" kenttään `Huonolta näyttää kyllä tämä meidän tahti`
  * Paina sivun ylälaidasta "Lähetä käsiteltäväksi"
  * Huomaa lähetetty muutoshakemus sivulla "MUUTOSHAKEMUS pp.kk.vvvv - ODOTTAA KÄSITTELYÄ"
  * Siirry virkailijan hakemusten arviointi näkymään
    * Huomaa yksi (1) uusi muutoshakemus hakemuksella sekä listassa että välilehdellä
* Hylkääminen
  * Avaa muutoshakemus virkailijan näkymässä
     * VA-40-17: Huomioi, että "Voimassaoleva päättymisaika" - kentässä lukee "01.01.4200"
  * Valitse vaihtoehto `Hylätään`
  * Klikkaa "Lisää vakioperustelu" linkkiä
  * Esikatsele päätösdokumentti painamalla "Esikatsele päätösdokumentti"
  * Sulje esikatselu
  * Paina "Tee päätös ja lähetä hakijalle"
  * Huomaa teksti "Päätöstä ei ole vielä lähetetty hakijalle"
    * Päivitä sivu
    * Teksti on nyt "Päätös lähetetty hakijalle ..."
  * Hakijan näkymässä muutoshakemus näkyy hylättynä
  * Hakija on saanut sähköpostin päätöksestä
* Hyväksyntä
  * Tee uusi muutoshakemus tiedoilla `31.01.2022` ja `edes kuukausi lisäaikaa pliis` 
    * Huomaa, että molemmat muutoshakemukset näkyvät hakijan näkymässä
  * Valitse vaihtoehto `Hyväksytään`
  * Klikkaa "Lisää vakioperustelu" linkkiä
  * VA-40-17: Klikkaa "esikatsele päätösdokumentti-linkkiä"
     * Huomioi, että kentässä "vanha päättymisaika" lukee "01.01.4200"
     * Sulje esikatselu
  * Paina "Tee päätös ja lähetä hakijalle"
  * Hakijan näkymässä muutoshakemus näkyy sekä uusi hyväksytty päätös että edellinen hylätty
  * VA-40-17: Hakijan näkymässä näkyy "Vanha päättymisaika" kentässä "01.01.4200"
  * Hakija on saanut sähköpostin päätöksestä
* Hyväksyntä muutoksin (VA-40-11)
    * Tee uusi muutoshakemus tiedoilla `31.1.2022` ja `edes kuukausi lisäaikaa pliis` 
    * Valitse vaihtoehto `Hyväksytään muutettuna`
    * Klikkaa "Lisää vakioperustelu" linkkiä
    * Klikkaa datepickeriä ja valitse päättymispäiväksi jokin päivä tulevaisuudesta
    * Klikkaa "esikatsele päätösdokumentti"
       * Totea, että kohdassa "hyväksytty muutos" on syöttämäsi päättymispäivä 
       * Totea, että kohdassa "päätös" lukee "Opetushallitus hyväksyy hakemuksen alla olevin muutoksin."
       * Klikkaa "sulje" oikeasta ylälaidasta
    * Klikkaa "Tee päätös ja lähetä hakijalle"
        * Totea, että sivun oikeassa ylälaidassa lukee "Hyväksytty muutettuna"
    * Klikkaa auki päätösdokumentin linkki
        * Totea, että sivulla lukee "Opetushallitus hyväksyy hakemuksen alla olevin muutoksin." sekä valitsemasi päättymispäivä.
    * Totea, että päätöksestä tuli hakijalle sähköposti
    * Klikkaa auki sähköpostin muutoshakemuksen linkki
        * Totea, että aiemman muutoshakemuksen status on "hyväksytty muutettuna"
        * Totea, että kohdassa "hyväksytty muutos" lukee syöttämäsi päättymispäivä 

#### VA-40-4 (Virkailija: Välilehden korostus käsittelemättömästä muutoshakemuksesta):
* Avaa virkailijan käyttöliittymästä, joku käsitelty hakemus hakemus käsitelväksi
* Totea että muutoshaku välilehteä ei ole korostettu
* Mene hakijan käyttöliittymästä muutoshaku sivulle.
* Klikkaa "Haen pidennystä avustuksen käyttöajalle" checkboxia
* Aseta uusi päättymisaika
* Kirjoita perusteluihin jotain
* Paina "Lähetä käsiteltäväksi"
* Avaa virkailijan käyttöliittymästä hakemus käsitelväksi
* Totea että muutoshaku välilehti on korostettu

#### VA-40-5 (s.postin validointi):
* Mene muutoshaku sivulle.
* muuta sähköpostikentän sisältö (mutta pidä s.posti validina)
* Totea että lähetysnäppäin on vihreä
* kirjoita epävalidi email
* Totea että kenttä on punainen ja lähetysnäppäin on epäaktiivinen
* muiden kenttien muuttaminen ei poista s.posti kentän punaisuutta tai tee lähetysnäppäintä aktiiviseksi
* s.postin korjaaminen poistaa kentän punaisuuden ja tekee lähetysnäppäimestä taas aktiivisen

#### VA-40-6 (Tallentaminen näyttää 5 sekuntia "Muutokset tallennettu" tekstiä):
* Mene hakijan käyttöliittymästä muutoshaku sivulle.
* Klikkaa "Haen pidennystä avustuksen käyttöajalle" checkboxia
* Aseta uusi päättymisaika
* Kirjoita perusteluihin jotain
* Paina "Lähetä käsiteltäväksi"
* Totea, että nappulan oikealla puolella lukee "Muutokset tallennettu" viiden sekunnin ajan
* Toimii myös Firefoxilla!!!


#### VA-40-789 Vakioperustelut

* Mene https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/367/hakemus/1195/muutoshakemukset/
* Valitse valinta "Hyväksytään" ja sen jälkeen paina "Lisää vakioperustelu" linkkiä
  * Tekstikenttään täydentyy hyväksymisen vakioperustelu
* Valitse valinta "Hylätään" ja sen jälkeen paina "Lisää vakioperustelu" linkkiä
  * Tekstikenttään täydentyy hylkäämisen vakioperustelu
* Valitse valinta "Hyväksytään muutettuna" ja sen jälkeen paina "Lisää vakioperustelu" linkkiä
  * Tekstikenttään sama vakioperustelu kuin ilman muutoksia hyväksynnälle


#### VA-40-24: Lähetä päätössähköposti uudelleen ei huomio muutoshakemusta

* Tsekkaa testi: https://github.com/Opetushallitus/valtionavustus/blob/1f860b805543396b48ac14c93624b662c97cc1d9/test/va-spec.test.ts#L628-L667
  * tldr: jos muutoshakemussivulla vaihdettu yhteyshenkilön osoite, sitä käytetään hakemuksen yhteyshenkilön sähköpostin (`primary-email`) sijaan
* Aja testit ja valitse joku muutoshakukelpoinen testeissä generoitu hakemusmuutoshakemuskäliin
* Vaihda yhteyshenkilön osoite muutoshakemuskälissä
* Käy lähettämässä päätökset uudelleen Hakujen Hallinta -> Päätös välilehdeltä
* Maili tulee muutoshakemuskälin mukaiseen osoitteeseen alkuperäisen hakulomakkeen yhteyshenkilön sijaan
  * Huomaa että myös tämä menee myös "Hakijan virallinen sähköpostiosoite" kentässä olevaan mailiin