## VA-141-6-2: Taloustarkasta loppuselvitys -ilmoitus taloustarkastajalle

### Valmistelu

Valmistelu

1. Kopioi uusi avustushaku pohjasta: https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=417
1. Julkaise avustushaku täyttämällä tiedot
1. Asianumero: 66/2021
1. Hakuaika: 1.1.2021 00.00 - 31.12.2022 23.59
1. Tila: Julkaistu
1. Mene hakulomake tabille ja avaa haku uuteen välilehteen "Linkki hakuun" linkistä
1. Aloita hakemuksen täyttäminen omalla sähköpostiosoitteella
1. Anna Y-tunnukseksi 2447229-9
1. Täytä hakemus
1. Hakijan virallinen sähköpostiosoite: <oma maili>
1. Yhteyshenkilö: <oma nimi>
1. Puhelinnumero: 09123457
1. Postiosoite: Yliopistonkatu 4
1. Postinumero: 00100
1. Postitoimipaikka: Helsinki
1. Maakunta: Uusimaa
1. Omistajatyyppi: Liiketaloudellisin perustein toimia yhtiö
1. Asiointikieli: Suomi
1. Allekirjoituksen omaava henkilö: <oma nimi> ja <oma sähköposti>
1. Tilinumero IBAN-muodossa: FI95 6682 9530 0087 65
1. Pankin BIC/SWIFT-koodi: OKOYFIHH
1. Hankkeen nimi: Talousarviohanke
1. Onko kyseessä yhteishanke? Ei
1. Hanke pähkinänkuoressa: Testataan talousarvion tarkastamista
1. Tavoitteet: Ei tavoitteita
1. Suunniteltu painopisteiden mukainen toiminta: Ei suunnitelmia
1. Toimenpiteet tulosten ja tuotosten levittämiseksi: Ei toimenpiteitä
1. Miten hanketta arvioidaan? Ei arvioida
1. Suunniteltu alkamisaika: 1.9.2021
1. Suunniteltu päättymisaika: 31.12.2021
1. Onko kustannukset ilmoitettu arvonlisäverollisina? Kyllä
1. Henkilöstömenot: Selite: Palkat, Yhteensä €: 100000
1. Omarahoitus: 20000
1. Lähetä hakemus käsiteltäväksi
1. Palaa takaisin virkailijan näkymään haun tiedot välilehdelle
1. Muuta hakuajan loppu menneisyyteen esim. 1.1.2021 23.59
1. Siirry hakemusten arviointi välilehdelle
1. Ukota "_ valtionavustus" hakemuksen valmistelijaksi
1. Siirry takaisin haun tiedot välilehdelle
1. Aseta avustushaun tilaksi Ratkaistu
1. Siirry päätös välilehdelle ja scrollaa sivun loppuun
1. Klikkaa sivun lopusta Lähetä 1 päätöstä ja sitten Vahvista lähetys

### Itse demo:

1. Mene "loppuselvitys" - tabille
1. Klikkaa "lähetä loppuselvityspyynnöt"
1. Lue sähköpostisi ja klikkaa siinä olevaa linkkiä ("loppuselvityslomake löytyy osoitteesta ....")
1. Täytä kaikkiin pakollisiin kenttiin (joissa tähti *) teksti "en osaa sanoa"
1. Valitse tuotokset -> muu tuotos
1. Syötä joku PDF-tiedosto kohtaan "kirjanpidon pääkirjaote"
1. Valitse "Hankkeesta/toiminnasta on esitetty ehdotuksia OPH:n hyvien käytäntöjen portaaliin." -> "Ei"
1. Klikkaa "lähetä käsiteltäväksi"
1. Mene admin-kälissä "Hakemusten arviointi" -> "Talousarviohanke" -> "loppuselvitys"
1. Syötä kohtaan "asiatarkastus" teksti "joo tosi asiallista" ja klikkaa "hyväksy asiatarkastus"-nappia
1. scrollaa sivun loppuun ja klikkaa "hyväksy taloustarkastus ja lähetä viesti"
1. scrollaa sivun loppuun ja totea, että (VA-141-6-2)
   1. Laatikossa lukee "Taloustarkastettu ja lähetetty hakijalle"
   1. Lähetyshetki on tämä hetki
   1. Lähettäjän nimi on "_ valtionavustus" (eli etunimi + sukunimi)


## OPHY-372: VA-järjestelmä ei saa lähettää selvityslomakkeita virkailijalle
Yleistä katselmoijalle: VA lähetti selkeästi tarkoituksella selvityslomakkeet BCC:nä virkailijalle,
ja tälle oli testit joten oli toivottu ominaisuus. Muutettu niin, että lomakkeita ei lähetetä virkailijalle piiloviitteenä.
Ominaisuus `dont-send-loppuselvityspyynto-to-virkailija`-feature-flagin takana.

## VA-142: Mahdollista osiokohtainen hyväksyntä muutoshakemuksessa

#### VA-142-5 Päätösdokkari
* Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/447/hakemus/1284/muutoshakemukset/
* Valitse päätökset eri muutoksille
* Klikkaa **Esikatsele päätösdokumentti**
* Huomaa uusi käli per Haettu muutos esim Budjetti ja sen alla päätös budjettiin
* Ihailtuasi uutta käliä klikkaa **Sulje**
* Scrollaa ylös ja valitse aikaisempi **Muutoshakemus 1.10.2021**
* Klikkaa Päätösdokumentti: alla olevaa päätösdokumentti linkkiä
* Huomaa päätöksen samat tyylimuutokset kuin esikatselussa
* Voit vertailla päätöksen tyylejä muutoshakemus tabin sisällön kanssa, hieman erilaiset

#### VA-142-3 Virkailijan käli
Yleistä katselmoijalle
* Käännetty useita filuja typescriptiksi omissa commiteissa, jotta muutosten teko olisi helpompaa. Tyypitykset yritetty löytää clojure apin rajapintojen schemoista.
* Vanhat testit kopioitu `legacy.` prefixillä uusiin tiedostoihin, ideana ollut varmistaa ettei vanha toiminnallisuus ole mennyt rikki ja samalla säilyttää selkeämpi git historia originaali filuissa
* `?muutoshakemus-osiokohtainen-hyvaksynta=false` url parametrilla pystyy forcettamaan testissä ja lokaalisti osiokohtaisen päälle `=true` tai pois `=false`

Demo
* Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/447/hakemus/1284/muutoshakemukset/
* Klikkaa ensimmäiseen muutoshakemukseen 1.10.2021
* Huomaa että uusi käyttöpäivä on hyväksytty, mutta budjetti hylätty ja sisältö hyväksytty muutettuna
* Klikkaa uuteen muutoshakemukseen 4.10.2021
* Huomaa joka osiolle on oma hyväksyntä
* Esikatselu ei tee mitään (siitä on oma taski)
* Klikkaa "Sisältö ja toteutustapa" osiossa "Hyväksytään muutettuna" ja huomaa ilmestynä keltainen ohjeteksti boksi


#### VA-142-6 Hakijalle lähtevän mailin muutos
* Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=432
* Klikkaa "kopio uuden pohjaksi"
* Syötä:
   * Asianumero: 340/2015
   * Haun nimi: Osiokohtainen hyväksyntä
   * Hakuaika: eilen
   * Tila: Julkaistu
* Klikkaa "hakulomake"
* Klikkaa "linkki hakuun -> suomeksi"
* Syötä sähköpostiosoitteesi ja klikkaa "luo uusi hakemus"
* Klikkaa sähköpostissa saamaasi linkkiä
* Syötä Y-tunnus: 2050864-5 ja klikkaa "hae"
* Syötä:
   * hakijan virallinen sähköpostiosoite: sinun email-osoite
   * yhteyshenkilö: Teppo Testaaja
   * puh.no: 123456789
   * omistajatyyppi: Kunta
   * maakunta: ahvenanmaa
   * allekirjoitusoikeuden omaava henkilö: "minä"
   * sähköposti: sun mailiosoite
   * IBAN: FI95 6682 9530 0087 65
   * BIC: OKOYFIHH
   * Nuorten määrä: 1
   * Aikuisten määrä: 1
   * Hankkeen nimi: Takinkääntöhanke
   * Mitä kieliryhmiä: suomi
   * Valitse avustuskohteet: opetuksen lisääminen
   * Tavoite: Hakea muutoksia hankkeeseen
   * Toiminta: Muutoksien hakeminen hankkeeseen
   * Budjetti: Niin paljon kun liikenee
   * Hankkeen vaikutukset: Virkailijoiden työllistäminen
   * Hankkeen alkamisaika: tänään
   * Hankkeen päättymisaika: 14.7.2044
   * Onko kustannukset ilmoitettu arvonlisäverollisina: Kyllä
   * Henkilöstömenot: liksat / 100
   * Matkamenot: taksit / 500
   * Omarahoitus: 120
* Klikkaa "lähetä käsiteltäväksi"
* Mene sivulle https://testi.virkailija.valtionavustukset.oph.fi/
* Syötä "avustushaku"-hakukenttään "osiokohtainen hyväksyntä"
* Klikkaa hakua "osiokohtainen hyväksyntä"
* Syötä hakuajan päättymispäivä menneisyyteen.
* Klikkaa "hakemusten arvionti"
* Ukota Takinkääntöhanke, valmistelija: "_ valtionavustus". Sulje klikkaamalla X
* Klikkaa hakemuksen tila: "hyväksytty"
* Klikkaa talousarvio: "menokohtainen erittely"
* Klikkaa hakujen hallinta
* Klikkaa Tila: "ratkaistu"
* Klikkaa päätös -> "lähetä 1 päätöstä" -> "vahvista lähetys"
* Klikkaa saamastasi päätösmailista muutoshakemuksen linkkiä
* Syötä:
   * Haen muutosta hankkeen sisältöön: Tehdään vielä enemmän muutoshakemuksia
   * Haen pidennystä avustuksen käyttöaikaan: käyttöpäivä: tulevaisuuteen, perustelut: "Oon just lähdössä lomille lomps"
   * Budjetti: Henkilöstömenot "550", Matkamenot "50", Perustelut: "Mennäänkin dösällä"
* Klikkaa "Lähetä käsiteltäväksi"
* Mene sivulle: https://testi.virkailija.valtionavustukset.oph.fi/admin/
* Klikkaa "hakemusten arviointi"
* Klikkaa "takinkääntöhanke"
* Klikkaa "muutoshakemukset"
* Syötä:
   * Kuvaa hyväksytyt muutokset: "kaikki hyväksytään"
   * Perustelut: "Tosi hyvältä kuulostaa"
* Klikkaa "tee päätös ja lähetä hakijalle"
* Totea, että saamasi päätössähköposti on allaolevan kaltainen (VA-142-6):
![email VA-142-6](images/VA-142-6.png)

#### VA-142-4 Hakijan käli

- Avaa yllä olevasta mailista löytyvästä linkistä muutoshakemus
- Huomaa päätöksen tyylimuutokset
- Huomaa että osioissa omat hyväksymistilat

## OPHY-182: SNYK / OWASP automaattinen haavoittuvuuksien skannaus

#### OPHY-182-1

Lisätty Jenkinsiin uusi job joka tekee haavoittuvuuksien skannauksen Clojure-projektien riippuvuuksille automaattisesti kerran päivässä sekä kun masteriin lisätään uutta.

#### OPHY-182-2 (soresu-form)

Päivitetty seuraavat riippuvuudet uudempiin versioihin: commons-io, Bouncy Castle, guava, postgresql, compojure-api, pantomime, postgresql, cheshire, jackson, clj-yaml, ring-swagger-ui

#### OPHY-182-3 (va-admin-ui)

- Päivitetty haavoittuvuuksia sisältäneet riippuvuudet uudempiin versioihin: react, react-dom, clojurescript, jackson
- Hiljennetty väärä positiivinen CVE-2020-8910 google closure library -kirjastossa ja ei meihin vaikuttava CVE-2020-8908 closure compiler unshaded -kirjastossa

#### OPHY-182-5 (va-hakija)

- Päivitetty haavoittuvuuksia sisältäneet riippuvuudet uudempiin versioihin: commons-compress, tika-core, tika-parsers
- Hiljennetty kuukaudeksi Jdom2 CVE-2021-33813, josta uusi versio korjauksella ei ole vielä julkaistu

#### OPHY-182-6 (va-virkailija)

- Päivitetty haavoittuvuuksia sisältäneet riippuvuudet uudempiin versioihin: clj-ssh (fork), http4j:n riippuvuudet, xmlgraphics-commons, batik*, clj-pdf, 
- Hiljennetty alpn-api-1.1.3.v20160715.jar, koska haavoittuvuus on implementaatiossa, ei API:ssa
- Poistettu clj-ssh:n depsu jsch.agentproxy.usocket-nc
- Otettu testeissä käyttöön maksatuspalveu "Handi" SFTP-palvelin, jotta saadaan testattua, ettei maksupalautteen hakeminen hajoa depsujen päivityksessä.
