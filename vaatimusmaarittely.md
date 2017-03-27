# Vaatimusmäärittely

## Johdatus

Tilaaja on tilannut suunnittelun järjestelmään, jolla sähköistetään opinnäytetyön arviointi prosessi.


### Palvelukuvaus

Asiakkaille pitää tehdä mahdolliseksi, että he voivat tehdä arvioinnin sähköisesti. Asiakas kirjautuu palveluun ja lomake tulee näkyviin. Siihen hän naputtelee arvoinnin ja painaa nappia, jolla se lähettää arvoinnin tietokantaan ja opinnäytetyötä tekevälle tulee asioon näkyviin saatu arvosana. Näin tekevät kaikki arvostelevat henkilöt, jonka jälkeen siitä tulee yhteenveto opiskelijalle ja pääarvioijille.

### Vaatimusmäärittelytyön tilaaja

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, 

### Vaatimusmäärittelyn toimittaja

quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

## Asiakastarina

Opiskelija

Opiskelija on saanut työnsä siihen vaiheeseen, että se pitäisi arvioida. Opiskelija ilmoittaa tästä koulutusvastaavalle, joka ilmoittaa ohjaajille ja vertaiselle, että nyt olisi arvioinnin aika. Opiskelija käy arvioimassa oman työnsä. Jonkin aja kuluttua opiskelijalle ilmestyy asioon arvosanat. Sen jälkeen opiskelija jää oottamaan lopullisia arvosanoja.
* [Profiili As1 WillIsHere](https://github.com/tatupaaj/Home/wiki/Herra-WilisHere)
* [Profiili OJ1_1 Kekäläinen](https://github.com/tatupaaj/Home/wiki/Keke-Kek%C3%A4l%C3%A4inen)
* [Profiili OJ1_2 Velhola](https://github.com/tatupaaj/Home/wiki/Dille-Velhola)
* [Profiili Ver1 Giruede](https://github.com/tatupaaj/Home/wiki/Herra-Olli-Giruede)
* [Profiili Yrit1 Pehkonen](https://github.com/tatupaaj/Home/wiki/Profiili-Nalli-Pehkonen)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)


Sidosryhminä on opisekelijat, ohjaajat ja yrittäjät, jotka käyttävät sivuja/palvelua opinnäytetyön arvioimiseen.
* [Sidosryhmä](https://github.com/tatupaaj/Home/blob/master/Untitled%20Diagram.png)

## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/tatupaaj/Home/blob/master/Untitled%20Diagram.png)

## Asiakaspolku (Customer Journey)

![Opiskelija](https://github.com/tatupaaj/Home/blob/master/Polku.png)

![Yrittäjä](https://github.com/tatupaaj/Home/blob/master/Polku%202.png)


## Touchpoint

![](https://github.com/tatupaaj/Home/blob/master/touchpoint.JPG)

## Yleiset käyttötapaukset (General Use Cases)
* [KÄYTTÖTAPAUS1](https://github.com/tatupaaj/Home/wiki/Arvosanojen-antaminen)
* [KÄYTTÖTAPAUS2](https://github.com/tatupaaj/Home/wiki/Sis%C3%A4%C3%A4nkirjautuminen)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Opiskelioille, yrittäjälle ja ohjaajille pitää tulla omat lomakkeet. | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Lomakkeen lähettämisestä täytyy tulla vahvistusviesti sähköpostiin. | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Opiskelijalle pitää tulla asioon numerot muiden lomakkeiden arvioista. | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa |
| REQ006 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ007 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ008 | Vaatimus? | Mikä osa-alue | Kuka vastaa |
| REQ009 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ010 | Vaatimus? | Mikä osa-alue | Kuka vastaa |   


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00 | Sisään kirjautumisessa ei saa mennä 2 sekunttia pitempään. | Asiakas | Kuka | 
| REQ01 | Järjestelmän pitää pystyä käsittelemään x määrän käyttäjiä. | Kuormitettavuus | Kuka | 
| REQ02 | Lomaketietojen pitää toimia joka palvelimella | Käytettävyys | Kuka | 
| REQ03 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ04 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


### Suorituskyky? (Performance)
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00 | Pitää olla ruuhkanhallinta kunnossa | Kuormitettavuus | Kuka | 
| REQ01 | Kirjautumiseen ei saa mennä 2 s pidempään | nopeus | Kuka | 



### Tietoturva?
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00 | Yrittäjän salasana tulee koululta | Tietoturva | Kuka vastaa | 
| REQ01 | Opiskelijat käyttävät koulun ilmoittamiaan käyttäjätietoja, sisään kirjautumiseen | Tietoturva | Kuka vastaa | 


## Palvelu MockUp-prototyyppi

[Mockup](https://www.fluidui.com/editor/live/livePreview/cF9iZTVaWE5YVksxRW1oaEhCb3ZTOERwU1pVSDNHSDNSQg==)


## Tärkeimmät tunnistetut ominaisuudet (Features)

Käyttää hyväkseen valmiita järjestelmiä kuten asio, jossa opiskelija näkee arvosanansa.

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

[Testi1](https://github.com/tatupaaj/Home/wiki/Testi1)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 

