### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Tatu
  * Testitapauksen hyväksyjä: Pöllö
  * Luontipvm : 21.03.2017

### Päivityshistoria

* versio 1.1 - 21.03.2017 - Pöllö - Jotain on tullut tehtyä.

### Testin kuvaus

1: Laitetaan opiskelija kirjautumaan palveluun ja katsotaan lataako se oikean lomakkeen. 

2: Laitetaan ohjaaja kirjautumaan palveluun ja katsotaan lataako se oikean lomakkeen. 

### Testin tavoite

1: Tarkistetaan lommakkeessa on oikeat kysymykset.

2: jotain

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

1: Lomakkeet on tehty valmiiksi jotta niitä voidaan testata.

2: Kirjautuminen tehty onnistuneesti.

### Testiaskeleet (Test Steps)

Lomakkeen käyttäminen

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjautuminen | Kirjautuu palveluun onnistuneesti |
| 2. Oikea lomake tulee näkyviin | Oikea lomake tulee näkyviin |
| 3. Lähettää lomakkeen ja kirjautuu ulos palvelusta | Onnistuu kirjautumaan ulos |


### Huomioitava testin aikana

 * *Huomioi:* jotain 
 * *Huomioi:* Lomakketta ei tarvitse lähettää vielä

### Testin lopputilanne (End-State)

 - Sisään ja ulos kirjaantuminen onnistui

 - Oikea lomake on onnistuttu täyttämään

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Oikea lomake tuli näkyviin.

FAIL Väärä lomake tuli näkyviin.