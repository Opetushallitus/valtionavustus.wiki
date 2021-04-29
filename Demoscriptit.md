# VA-41 Muutospäätösprosessi: budjettimuutoksen haku


## Budjettimuutoksia tukevan haun luominen

TODO

## Hakulomakkeen täyttäminen ja hakemuksen hyväksyminen

   * Mene sivulle: https://testi.virkailija.valtionavustukset.oph.fi/admin/form-editor/?avustushaku=385
   * Klikkaa "Linkki hakuun suomeksi" (https://testi.valtionavustukset.oph.fi/avustushaku/385/?lang=fi)
   * Syötä sähköpostiosoitteesi
   * Lue sähköpostisi ja klikkaa "Pääset täyttämään ja muokkaamaan avustushakemusta tästä linkistä"
   * Syötä:
      * y-tunnus 2050864-5 ja klikkaa "Hae"
      * _Yhteyshenkilö_-kohtaan oma nimesi
      * _Puhelinumero_-kohtaan 1234567890
      * Klikkaa _Omistajatyyppi_-kohdasta _Kunta/Kuntayhtymä_
      * Valitse maakunnaksi Ahvenanmaa
      * Syötä kohtaan Allekirjoitusoikeuden omaava henkilö "minä" ja sähköpostiksi oma mailiosoitteesi
      * Syötä tilinumeroksi "FI49 5000 9420 0287 30" ja BIC-koodiksi NDEAFIHH
      * Syötä nuorten ja aikuisten oppimääräksi 10
      * Syötä hankkeen nimeksi "Budunvaihtohanke"
      * Syötä kieliryhmäksi "Suomi"
      * Syötä avustuskohteeksi "Opetuksen lisääminen"
      * Syötä tavoitteeksi "Budun vaihtaminen"
      * Syötä toiminnaksi "diibadaaba"
      * Syötä budjetiksi "iso"
      * Syötä Hankkeen vaikutukset kohtaan "mitätön"
      * Syötä hankkeen alkamis- ja päättymispäiväksi "1.1.1969"
      * Klikkaa ALV-kohtaan "kyllä"
      * Syötä henkilöstömenoihin "palkat" sekä 10 (€)
      * Syötä omarahoitus 2 (€)
      * Klikkaa oikeasta yläkulmasta "lähetä käsiteltäväksi"
   * Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=385
   * Vaihda hakuajan päättymispäiväksi 1.1.1969
   * Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/385/
   * Klikkaa naaman kuvaa hankkeessa "budunvaihtohanke"
   * Valitse listasta valmistelijaksi _valtionavustus ja sulje modal ikonista X
   * Valitse Hakemuksen tilaksi "Hyväksytty"
   * Klikkaa alempaa eritelty budjetti ja täytä menoluokat kommentteineen uusilla arvoilla
   * Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=385
   * Aseta tilaksi "ratkaistu"
   * Klikkaa päätös-välilehteä
   * Klikkaa sivun alalaidasta "Lähetä 1 päätöstä" ja vahvista lähetys
   * Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/385/ ja klikkaa hakemus auki
   * Mene Seuranta-välilehdelle ja näytä, että myönnetty ja OPH:n hyväksymä budjetti ovat samat tässä vaiheessa

## Budjettimuutoksen hakeminen

1. Avaa päätössähköposti (VA-41-2) ja huomaa, että sähköpostissa kerrotaan mahdollisuudesta hakea muutosta hankkeen talouden käyttösuunnitelmaan
2. Avaa sähköpostissa oleva linkki muutoshakemukseen
3. Valitse "Haen pidennystä avustuksen käyttöajalle" (VA-41-13)
   * Syötä "uusi päättymisaika" - kenttään "13.04.2030"
   * Syötä "perustelut" - kenttään "kesälomat tulossa"
3. Valitse "Haen muutosta hankkeen talouden käyttösuunnitelmaan"
4. Huomaa, että taulukossa näkyvät voimassaolevan talousarvion menorivit (VA-41-4)
5. Huomaa, että täytettäviin kenttiin on esitäytetty olemassa olevat menoluokat (VA-41-5)
6. Huomaa, että perustelukenttä on pakollinen eikä budjettimuutospyyntöä voi lähettää ilman perusteluja. Täytä perustelulaatikkoon perustelut. (VA-41-3)
7. Muuta menoluokan arvoa. Huomaa, että summa vaihtuu, virheviesti näkyy ja lähetysnappi ei toimi, kun summa ei enää täsmää alkuperäistä. (VA-41-7)
8. Vaihda menoluokituksia:
   * Syötä kenttään "Henkilöstömenot" 8 (€)
   * Syötä kenttään "Muut menot" 2 (€)
   * Syötä muihin menoluokkiin 0 (€)
   * Syötä kenttään "perustelut": "Osa palkoista käytetäänkin tuplajuuston ostamiseen"
   * Klikkaa oikeasta yläkulmasta "lähetä käsiteltäväksi"
   * Totea, että jatkoajan hakeminen ja budjettimuutoksen hakeminen on näkyvillä ylimmässä (viimeisimmässä) muutoshakemuksessa (VA-41-13 & VA-41-14).
   * Totea, ettei muutoshakemusta ole enää mahdollista tehdä (VA-41-14)

## Budjettimuutoksen hyväksyminen
1. Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/385/
1. Klikkaa auki "Budunvaihtohanke"
1. Klikkaa Muutoshakemukset-välilehdelle
1. Klikkaa perustelu ja lähetä hyväksyntä
1. Klikkaa "Seuranta"-välilehdelle ja näytä, että OPH:n hyväksymä
1. Klikkaa oikeasta yläkulmasta välilehteä "muutoshakemukset"
1. Totea, että muutoshakemus on hyväksytty, eikä "henkilöstömenot" - kenttä (10€) ole yliviivattu, vaikka budjetti muuttui (VA-41-21)