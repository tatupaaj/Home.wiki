# Vaatimusmäärittely

## Johdatus

Tilaaja on tilannut suunnittelun järjestelmään, jolla sähköistetään opinnäytetyön arviointi prosessi.


### Palvelukuvaus

Asiakkaille pitää tehdä mahdolliseksi, että he voivat tehdä arvioinnin sähköisesti. Asiakas kirjautuu palveluun ja lomake tulee näkyviin. Siihen hän naputtelee arvoinnin ja painaa nappia, jolla se lähettää arvoinnin tietokantaan ja opinnäytetyötä tekevälle tulee asioon näkyviin saatu arvosana. Näin tekevät kaikki arvostelevat henkilöt, jonka jälkeen siitä tulee yhteenveto opiskelijalle ja pääarvioijille.

### Vaatimusmäärittelytyön tilaaja

Karo

### Vaatimusmäärittelyn toimittaja

Tatu Paajanen

## Asiakastarina

Opiskelija

Opiskelija on saanut työnsä siihen vaiheeseen, että se pitäisi arvioida. Opiskelija ilmoittaa tästä koulutusvastaavalle, joka ilmoittaa ohjaajille ja vertaiselle, että nyt olisi arvioinnin aika. Opiskelija käy arvioimassa oman työnsä. Jonkin aja kuluttua opiskelijalle ilmestyy asioon arvosanat. Sen jälkeen opiskelija jää oottamaan lopullisia arvosanoja.
* [Profiili As1 WillIsHere](https://github.com/tatupaaj/Home/wiki/Herra-WilisHere)
* [Profiili AS2 Töttöröö](https://github.com/tatupaaj/Home/wiki/Opiskelija2)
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
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Opiskelioille, yrittäjälle ja ohjaajille pitää tulla omat lomakkeet. | 
| REQ002 | Lomakkeen lähettämisestä täytyy tulla vahvistusviesti sähköpostiin. |  
| REQ003 | Opiskelijalle pitää tulla asioon numerot muiden lomakkeiden arvioinneista. |
| REQ004 | Toisen/olemassa olemattomilla tunnuksilla ei voi kirjautua järjestelmään | 
| REQ005 | Järjestelmään kirjaudutaan asio tunnuksilla |
| REQ006 | 30 minuuttia epäaktiivisena oleva käyttäjä kirjataan automaattisesti ulos |
| REQ007 | Virheen tultaessa on näytölle tultava vihreilmoitus |
| REQ008 | Lomakkeiden käyttäminen tulee olla helppoa |
| REQ009 | Tekstin pitää olla selkeellä fontilla kirjoitettuna |
| REQ010 | Fontin koko pitää olla niin iso että siitä saa helposti selvää |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00 | Sisään kirjautumisessa ei saa mennä 2 sekunttia pitempään. |  
| REQ01 | Järjestelmän pitää pystyä käsittelemään x määrän käyttäjiä. |
| REQ02 | Lomaketietojen pitää toimia yleisimillä selaimilla | 
| REQ03 | Kielivaihtoehtoina suomi, ruotsi, englanti |
| REQ04 | päivitystoimenpiteet eivät saa katkaista palvelun toimintaa | 


### Suorituskyky? (Performance)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00 | Pitää olla ruuhkanhallinta kunnossa |
| REQ01 | Kirjautumiseen ei saa mennä 2s pidempään |



### Tietoturva?
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00 | Yrittäjän salasana tulee koululta | 
| REQ01 | Opiskelijat käyttävät koulun ilmoittamiaan käyttäjätietoja, sisään kirjautumiseen | 


## Palvelu MockUp-prototyyppi

[Mockup](https://www.fluidui.com/editor/live/livePreview/cF9iZTVaWE5YVksxRW1oaEhCb3ZTOERwU1pVSDNHSDNSQg==)


## Tärkeimmät tunnistetut ominaisuudet (Features)

Käyttää hyväkseen valmiita järjestelmiä kuten asio, jossa opiskelija näkee arvosanansa.

| Ominaisuus | Prioriteetti | 
| :-: | :-: |
| [Ominaisuus 1](https://github.com/tatupaaj/Home/wiki/Arviointi-lomake) | Tärkee |
| [Ominaisuus 2](https://github.com/tatupaaj/Home/wiki/Turvallinen-sis%C3%A4%C3%A4nkirjautuminen) | Tärkee |
| [Ominaisuus 3](https://github.com/tatupaaj/Home/wiki/Tietojen-v%C3%A4liaikainen-tallentaminen) | Matala |


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TES01 | [Lomaketietojen testaus](https://github.com/tatupaaj/Home/wiki/Lomaketietojen-testaus) | 
| TES02 | [Oikea keskiarvo](https://github.com/tatupaaj/Home/wiki/Oikea-keskiarvo) |  
| TES03 | [Toimivuus eri selaimella](https://github.com/tatupaaj/Home/wiki/Toimivuus-eri-selaimella) |  
| TES04 | [Kirjautuu 2s sisään](https://github.com/tatupaaj/Home/wiki/Kirjautuu-2s-sis%C3%A4%C3%A4n) | 
| TES05 | [Kielet kunnossa](https://github.com/tatupaaj/Home/wiki/Kielet-kunnossa) | 

