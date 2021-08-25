## VA-123: VA-järjestelmän pitäisi huomauttaa, jos avustushaku on merkattu muutoshakukelpoiseksi,  mutta muutoshakemuksen vaatimia kenttiä puuttuu

#### VA-123-1:
1. Mene https://testi.virkailija.valtionavustukset.oph.fi/admin/form-editor/?avustushaku=430
2. Kopioi uuden hakemuksen pohjaksi
3. Aseta asianumero
4. Klikkaa HAKULOMAKE tabi auki
5. Totea että lomakkeella ei ole muutoshakukelvottumuus varoituksia
6. Poista yhteyshenkilö tekstikenttä ja paina tallenna
7. totea että muutoshakukelvottomuus banneri tuli esiin
8. klikkaa banneri auki
9. totea että listassa on puuttuvan kentän id (applicant-name)

#### VA-123-2:
1. Mene https://testi.virkailija.valtionavustukset.oph.fi/admin/form-editor/?avustushaku=430
2. Klikkaa HAKULOMAKE tabi auki
3. Selaile lomaketta ja totea että kenttien yläotsikon oikealla puolella on kyseisen kentän tunniste, joka on sama kuin jsonissa.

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
- Hiljennetty alpn-api-1.1.3.v20160715.jar, koska konsensuksen mukaan haavoittuvuus on implementaatiossa, ei API:ssa
- Poistettu clj-ssh:n depsu jsch.agentproxy.usocket-nc
- Otettu testeissä käyttöön maksatuspalveu "Handi" SFTP-palvelin, jotta saadaan testattua, ettei maksupalautteen hakeminen hajoa depsujen päivityksessä.

## VA-66 Muutospäätösprosessi: Sisältomuutos

#### Valmistautuminen demoon eli avustushaun luonti ja hakemuksen hyväksyminen

- Kopioi uusi avustushaku pohjasta ja : https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=417
- Julkaise avustushaku täyttämällä seuraavat tiedot
  - Asianumero: `4/20`
  - Hakuaika: `1.1.2021 00.00` - `31.12.2021 23.59`
  - Tila: `Julkaistu`
- Mene `Hakulomake` tabille
  - Avaa haku uuteen välilehteen `Linkki hakuun suomeksi` linkistä

- Aloita hakemuksen täyttäminen omalla sähköpostiosoitteella
- Anna Y-tunnukseksi `2447229-9`
- Täytä hakemus seuraavilla tiedoilla
  - Hakijan virallinen sähköpostiosoite: `<oma sähköpostiosoitte>`
  - Yhteyshenkilö: `<oma nimi>`
  - Puhelinnumero: `091234567`
  - Postiosoite: `Yliopistonkatu 4`
  - Postinumero: `00100`
  - Postitoimipaikka: `Helsinki`
  - Maakunta: `Uusimaa`
  - Omistajatyyppi: `Liiketaloudellisin perustein toimia yhtiö`
  - Asiointikieli: `Suomi`
  - Allekirjoituksen omaava henkilö: `<oma nimi>` ja `<oma sähköposti>`
  - Tilinumero IBAN-muodossa: `FI95 6682 9530 0087 65`
  - Pankin BIC/SWIFT-koodi: `OKOYFIHH`
  - Hankkeen nimi: `Testihanke`
  - Onko kyseessä yhteishanke? `Ei`
  - Hanke pähkinänkuoressa: `Testataan sisältömuutoksen hakemista`
  - Tavoitteet: `Ei tavoitteita`
  - Suunniteltu painopisteiden mukainen toiminta: `Ei suunnitelmia`
  - Toimenpiteet tulosten ja tuotosten levittämiseksi: `Ei toimenpiteitä`
  - Miten hanketta arvioidaan? `Ei arvioida`
  - Suunniteltu alkamisaika: `1.9.2021`
  - Suunniteltu päättymisaika: `31.12.2021`
  - Onko kustannukset ilmoitettu arvonlisäverollisina? `Kyllä`
  - Henkilöstömenot: Selite: `Palkat`, Yhteensä €: `100000`
  - Omarahoitus: `20000`
- Lähetä hakemus käsiteltäväksi
- Sulje avustushaku
  - Palaa takaisin virkailijan näkymään haun tiedot välilehdelle
  - Muuta hakuajan loppu menneisyyteen esim. `30.1.2021 23.59`
- Hyväksy hakemus
  - Siirry hakemusten arviointi välilehdelle
  - Aseta `_ valtionavustus` hakemuksen valmistelijaksi
  - Valitse talousarvio-osiosta `Menokohtainen erittely`
  - Valitse hakemuksen tilaksi `Hyväksytty`
- Ratkaise avustushaku
  - Siirry haun tiedot välilehdelle
  - Aseta avustushaun tilaksi `Ratkaistu`
- Lähetä päätös
  - Siirry päätös välilehdelle
  - Klikkaa sivun lopusta `Lähetä 1 päätöstä` ja sitten `Vahvista lähetys`

#### The sisältömuutos demo

- Mene muutoshakusivulle (löytyy mailista)
  - Valitse `Haen muutosta hankkeen sisältöön tai toteutustapaan`
  - Kuvaile muutokset `Muutetaan kaikki`
  - Lähetä muutoshakemus käsiteltäväksi
- Palaa hakemusten arviointiin
  - Mene muutoshakemukset välilehdelle
  - Huomaa uusi muutoshakemus
  - Valitse `Hyväksytään`
  - Kuvaa hyväksytyt muutokset: `Muutokset hankkeen sisältöön tai toteutustapaan hyväksytään  hakemuksen mukaisesti.`
  - Lisää vakioperustelu suomeksi
  - Klikkaa Esikatsele päätösdokumentti
    - Huomaa, että virkailijan kirjaamat hyväksytyt muutokset löytyvät päätökseltä
  - Klikkaa `Tee päätös ja lähetä hakijalle`
  - Klikkaa vielä linkistä lopullinen päätösdokumentti auki



## VA-66-2: hakija tekee sisaltomuutoshakemuksen
1. Tee muutoshakukelpoinen hakemus
2. Mene muutoshakemukseen
3. Nayta etta muutoshakemussivulla on hae muutos sisaltoon checkbox
4. paina checkbox
5. tayta perustelut
6. klikkaa laheta muutohakemus nappainta
7. totea etta kaikki sujui kuin rasvattu

## VA-66-4, VA-66-5:

(tee ensin muutoshakemus, esim. kohdan VA-66-2 mukaan)

1. Mene hakemuksien arviointiin ja etsi hakemus jolle teit muutoshakemuksen
2. Mene Muutoshakemukset-välilehdelle, hyväksy tehty hakemus ja lisää perustelut
3. Klikkaa "Esikatsele päätösdokumentti" ja totea, että Asia-kohdassa lukee "Muutoshakemus hankesuunnitelman sisältöön tai toteutustapaan"
4. Totea, että Hyväksytyt muutokset -kohdassa lukee "Haettu muutos hankkeen sisältöön tai toteutustapaan" (VA-66-5)
5. Klikkaa "Tee päätös ja lähetä hakijalle"
6. Avaa päätösdokumentti ja totea, että myös hakijalle näkyvässä päätöksessä lukee Asia-kohdassa "Muutoshakemus hankesuunnitelman sisältöön tai toteutustapaan" ja hyväksytyt muutokset -kohdassa lukee "Haettu muutos hankkeen sisältöön tai toteutustapaan" (VA-66-5)

## VA-66-7 ja VA-66-10:

Lisätty tietokantaan not null muutoshakemuksen `haen_sisaltomuutosta` ja `haen_kayttoajan_pidennystä` -sarakkeisiin sillä niiden pitäisi olla aina booleaneja. Lisätty myös samanlainen check constraint sisältömuutokselle kuin käyttöajan pidennykselle (kun haetaan sisältömuutosta, perustelu ei voi olla null)