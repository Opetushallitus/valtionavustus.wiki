# Demoamatta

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


#### VA-40-789 Vakioperustelut

* Mene https://testi.virkailija.valtionavustukset.oph.fi/avustushaku/367/hakemus/1195/muutoshakemukset/
* Valitse valinta "Hyväksytään" ja sen jälkeen paina "Lisää vakioperustelu" linkkiä
  * Tekstikenttään täydentyy hyväksymisen vakioperustelu
* Valitse valinta "Hylätään" ja sen jälkeen paina "Lisää vakioperustelu" linkkiä
  * Tekstikenttään täydentyy hylkäämisen vakioperustelu
* Valitse valinta "Hyväksytään muutettuna" ja sen jälkeen paina "Lisää vakioperustelu" linkkiä
  * Tekstikenttään sama vakioperustelu kuin ilman muutoksia hyväksynnälle
