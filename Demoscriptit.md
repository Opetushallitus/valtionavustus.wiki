## VA-123: VA-järjestelmän pitäisi huomauttaa, jos avustushaku on merkattu muutoshakukelpoiseksi,  mutta muutoshakemuksen vaatimia kenttiä puuttuu

#### VA-123-1:
1. Mene https://testi.virkailija.valtionavustukset.oph.fi/admin/haku-editor/?avustushaku=430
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
- Hiljennetty alpn-api-1.1.3.v20160715.jar, koska haavoittuvuus on implementaatiossa, ei API:ssa
- Poistettu clj-ssh:n depsu jsch.agentproxy.usocket-nc
- Otettu testeissä käyttöön maksatuspalveu "Handi" SFTP-palvelin, jotta saadaan testattua, ettei maksupalautteen hakeminen hajoa depsujen päivityksessä.