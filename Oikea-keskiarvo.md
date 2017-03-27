### Testitapaus ID  : TCID2

  * Testitapauksen suunnittelija: Tatu
  * Testitapauksen hyväksyjä: Pöllö
  * Luontipvm : 27.03.2017

### Päivityshistoria

* versio 1.1 - 21.03.2017 - Pöllö - Jotain on tullut tehtyä.

### Testin kuvaus

Testataan, antaako järjestelmä oikean keskiarvosanan.

### Testin tavoite

Saada oikea keskiarvosana annettujen tietojen perusteella.


### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

Lomakke ja laskenta metodi on tehty valmiiksi jotta niitä voidaan testata.

### Testiaskeleet (Test Steps)

Lomakkeen käyttäminen

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjautuminen | Kirjautuu palveluun onnistuneesti |
| 2. Oikea lomake tulee näkyviin | Oikea lomake tulee näkyviin |
| 3. Annetaan samoja arvosanoja | keskiarvosanoiksi tulee 5; 4,5; 3; 3,5; 3 |
| 4. Lähettää lomakkeen ja kirjautuu ulos palvelusta | Onnistuu kirjautumaan ulos |


### Huomioitava testin aikana

 * Pitää kokeilla eri lomakkella, jotta kaikki lomakkeet saavat oikeat keskiarvosanat.

### Testin lopputilanne (End-State)

 - Keskiarvosana on saatu muodostettua

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Oikeat keskiarvosanat tuli näkyviin.

FAIL Väärät keskiarvosanat tuli näkyviin.