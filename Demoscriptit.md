# VA-66: Sisaltomuutos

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