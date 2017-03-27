### Testitapaus ID  : TCID5

  * Testitapauksen suunnittelija: Tatu
  * Testitapauksen hyväksyjä: Pöllö
  * Luontipvm : 27.03.2017

### Päivityshistoria

* versio 1.1 - 21.03.2017 - Pöllö - Jotain on tullut tehtyä.

### Testin kuvaus

Sivujen täytyy toimia suomeksi, ruotsiksi ja englanniksi.

### Testin tavoite

Kaikki kielivalinnat toimii ilman kielioppivirheitä.

### Linkit

  * Vaatimus:  REQ03 - Kielivaihtoehtoina suomi, ruotsi, englanti.   
  

### Alkutilanne (Pre-state): 

Sivuille on täytynyt tehdä eri kieli mahdollisuus

### Testiaskeleet (Test Steps)

Lomakkeen käyttäminen

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Avataan selain | Selain aukeaa |
| 2. Mennään arviointisivuille | sivut aukeaa |
| 3. Kirjaudutaan sivuille | kirjautuu sivulle |
| 4. Lomake aukeaa oletus kielellä ja ylhäällä näkyy eri kielivaihtoehdot| sivut näkyvät oletuskielellä |
| 5. Lomakeen kieli vaihdetaan englanniksi tai ruotsiksi| sivut aukevat haluamalle kielelle |
| 6. sivulla ei näy kielioppi virheitä tai muutakaan ikävää| sivut ovat kunnossa |
| 7. kirjaudutaan ulos| onnistuneesti kirjautuu ulos |


### Huomioitava testin aikana

 * Pitää kokeilla eri selaimilla.

### Testin lopputilanne (End-State)

 - Sivut ovat haluamalla kielellä oikein kirjoitettuna.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kun sivut aukeavat ja ovat oikeaoppiset.

FAIL Jos sivut eivät toimi toisella kielellä.