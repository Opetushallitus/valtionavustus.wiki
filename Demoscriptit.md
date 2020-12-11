# Demoamatta

### [OPHY-294](https://jira.csc.fi/browse/OPHY-294) Täydennyspyyntö meilit ei lähde

* Ongelma aiheutunut VA-40 liittyvän sähköpostien käsittelyyn tehdyn muutoksen myötä
* Koodattiin olemassaolevalle toiminnallisuudelle testi, jotta ei toiminto ei rikkoudu samalla tavalla uudelleen

Seuraavat hakemukset on fiksattu käsin `submitted` -tilaan, jossa täydennyspyynnön voi lähettää:

- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/27858/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/27915/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/27924/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28022/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28060/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28069/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28099/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28141/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28161/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28186/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28196/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28199/arviointi/

Matti Rannan pyynnöstä korjattiin myös näiden tilat vaikka sähköpostit on onnistuneesti laitettu VA-järjestelmästä eteen päin:

- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28118/arviointi/
- https://virkailija.valtionavustukset.oph.fi/avustushaku/301/hakemus/28119/arviointi/



### [VA-40](https://jira.csc.fi/browse/VA-40) Muutospäätösprosessi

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