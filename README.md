# WiFi-Challenge Lab 2.1

## a) Tututstuminen harjoitusympäristöön

Latasin WiFi Challenge Lab 2.1 -virtuaalikoneen ja ajoin sen VirtualBoxissa. Harjoitusympäristö sisälsi valmiiksi konfiguroidut työkalut, simuloidut langattomat verkot sekä ohjeet harjoitusten suorittamiseen. Tässä en ole käyttänyt fyysisiä WiFi-adaptereia, vaan kaikki työkalut toimivat virtuaalisen harjoitusverkon sisällä.



<img width="889" height="843" alt="image" src="https://github.com/user-attachments/assets/45c9682a-ce24-4228-ae39-ecef573967f1" />


Tehtävä 1

![challenge1](https://github.com/user-attachments/assets/d7470176-d431-4d26-808e-89fbd5bbd708)

Tehtävä 2

![challege2](https://github.com/user-attachments/assets/d8e27457-b8af-41f3-82e8-1b145ad64847)



Tällä tavalla jatkoin tehtävien tekoa, eli kirjoittin terminaaliin vaadittavat komennot, jonka jälkeen sain vastauksen "FLAG" kohtaan ja siirryin seuraavaan tehtävään. 



## b) Mitä opin ja mitkä asiat yllättivät

**Mitä opin:**
- Langattoman verkon liikenne on huomattavasti helpommin tarkasteltavissa kuin olin aiemmin ymmärtänyt.
- WEP-salaus on käytännössä hyödytön ja voidaan murtaa todella nopeasti.
- WPA2 on selvästi turvallisempi, mutta jos salasana on heikko sekin ei ole lopuksi kovin turvallinen.
- Harjoitusympäristö osoitti konkreettisesti, miten hyökkäykset toimivat askel askeleelta.

**Mikä yllätti:**
- Suurin yllätys oli se, kuinka helposti langattoman verkon liikennettä voidaan tarkkailla ilman fyysistä kosketusta verkkoon.
- WEP-verkon murto kävi huomattavasti nopeammin kuin kuvittelin, jopa muutamassa minuutissa.
- Myös se yllätti, miten paljon lisätietoa verkon nimestä, kanavasta ja laitteiden MAC-osoitteista sai pelkästään skannaamalla verkkoja.
- Harjoitus sai minut ymmärtämään, että monet hyökkäystekniikat ovat automaattisoituja, jossa käyttäjät ei tarvitse olla niin sanotusti "hakkeri", vaan työkalut tekevät lähes kaiken itse.


## c) Miten suhtautumiseni WLANin turvallisuuteen muuttui

Harjoituksen jälkeen suhtautumiseni WLANin turvallisuuteen muuttui huomattavasti kriittisemmäksi. Aiemmin ajattelin, että pelkkä salasanan asettaminen riittää, mutta nyt ymmärrän, että salasanan täytyy olla vahva. Myös suojauksen täytyy olla vähintään WPA2, mieluiten WPA3. Muun muassa oman verkon suojausta kannattaa tarkkailla säännöllisesti, myöskään vierasverkkoja ei kannata käyttää luottamuksellisissa asioissa.

Harjoitus havainnollistaa, että WLAN ei ole "turvallinen oletuksena", vaan se on helppo kohde, jos suojaukset ovat huonot. Tämä lisäsi ymmärrystä siitä, miksi oikein asennettu kotiverkko on tärkeä.



Tehtävässä käytetyt sivustot:
- https://lab.wifichallenge.com/challenges
- Luento materiaali

