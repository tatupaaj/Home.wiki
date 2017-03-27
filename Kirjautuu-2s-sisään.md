### Testitapaus ID  : TCID4

  * Testitapauksen suunnittelija: Tatu
  * Testitapauksen hyväksyjä: Pöllö
  * Luontipvm : 27.03.2017

### Päivityshistoria

* versio 1.1 - 21.03.2017 - Pöllö - Jotain on tullut tehtyä.

### Testin kuvaus

Sivujen täytyy kirjautua 2s järjestelmään sisään

### Testin tavoite

2s kirjautuminen

### Linkit

  * Vaatimus:  REQ01 - Kirjautumiseen ei saa mennä 2s pidempään.   
  

### Alkutilanne (Pre-state): 

Sivuille pitää pystyä kirjautumaan

### Testiaskeleet (Test Steps)

Lomakkeen käyttäminen

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Avataan selain | Selain aukeaa |
| 2. Mennään arviointisivuille | sivut aukeaa |
| 3. Kirjaudutaan sivuille | kirjautuu sivulle |
| 4. Seurataan kuinka kauan menee sisään kirjautumisessa | Aikaa menee 2s |


### Huomioitava testin aikana

 * Pitää kokeilla eri selaimilla.

### Testin lopputilanne (End-State)

 - Kirjautumiseen 2s aikaa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS pysytty 2s aikarajassa.

FAIL 2s aikaraja ylitetty.