### VA-265

VA-koodienhallinta on näkyvissä vain pääkäyttäjälle eli TA-tilejä voi hallinoida vain pääkäyttäjänä.

TA-tilin muokkaus
* Mene TA-tilien hallintaan: https://testi.virkailija.valtionavustukset.oph.fi/admin-ui/va-code-values/ta-tilit
  * Huomaa, että alimmaisena on migroituja TA-tilejä olemassaolevista avustushauista. Näitä TA-tilejä ei voi muokata.
  * Luo TA-tili esim. tiedoilla 2022, 11.22.33.44., muokkaustesti, 1000
    * Uusi TA-tili on listan ylimpänä
  * Huomaa, että uuden TA-tilin poistonappi on aktiivinen
    * TA-tilin voi poistaa, jos se ei ole käytössä yhdessäkään avustushaussa
  * Klikkaa kynäikonia uuden TA-tilin oikealla puolella
    * Muokkaa vähän kaikkia kenttiä esim. 2023, 22.33.44.55., muokattu, 12000
    * Klikkaa tallennusikonia
  * TA-tilin muutokset on nyt tallennettu


Wanhat TA-tilit on migroitu TA-tileiksi koodienhallintaan
* Mene sivulle: https://testi.virkailija.valtionavustukset.oph.fi/admin-ui/va-code-values/ta-tilit
* Totea, että vanhoja TA-tilejä on populoitunut listaukseen (kaikki jolta puuttuu nimi ja vuosiluku on vanhoja ja migratoituja)

TA-tilien käyttö
* Mene https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=557
* Scrollaa TA-tili osioon
  * Huomaa että listassa on TA-tilien hallinnasta tutut TA-tilit
  * Huomaa että niitä ei voi valita kuten sovittu
 