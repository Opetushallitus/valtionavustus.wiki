### VA-265

VA-koodienhallinta on näkyvissä vain pääkäyttäjälle eli TA-tilejä voi hallinoida vain pääkäyttäjänä.

TA-tilin muokkaus
* Mene TA-tilien hallintaan: https://testi.virkailija.valtionavustukset.oph.fi/admin-ui/va-code-values/ta-tilit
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
  * Kaikki listan lopussa, joilta puuttuu nimi ja vuosiluku on migratoituja.
  * Näitä TA-tilejä ei voi muokata.

TA-tilien käyttö
* Mene https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=557
* Scrollaa TA-tili osioon
  * Huomaa että listassa on TA-tilien hallinnasta tutut TA-tilit
  * Huomaa että migroituja TA-tilejä ei voi valita 
  * Lisää talousarviotili `VA-265 Demotili 1`
    * Valitse koulutusaste Esiopetus, lisää toinen koulutusaste ja lähetä Varhaiskasvatus
  * Lisää uusi talousarviotili plussasta
    * Huomaa, että `VA-265 Demotili 1` löytyy listasta, mutta ei ole valittavissa, koska on jo valittu
    * Lisää `VA-265 Demotili 2` ja sille koulutusaste Perusopetus
* Julkaise avustushaku
* Hyppää hakemusten arviointiin: https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/557/hakemus/1444/arviointi/
  * Huomaa, että TA-tili valikossa on valittavissa aiemmin lisätyt TA-tili/koulutusaste parit