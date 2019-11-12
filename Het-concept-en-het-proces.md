Tijdens het project bij functional programming ben ik bezig geweest met maken van een datavisualisatie voor het nationaal museum van wereldculturen [NMWC](https://www.afrikamuseum.nl/nl/themas/onze-collectie-1?gclid=Cj0KCQjw6eTtBRDdARIsANZWjYaDdzuJw6gfUXT65gssgV_yT2V9FASpszgdB04drYlTOWh2ZV4CmXQaAhKsEALw_wcB). 

Eerst begon ik om te gaan kijken wat een interessant onderwerp was om een datavisualisatie over te gaan maken. 
verschillende ideeen die in me op kwamen:
* Vervoersmiddelen uit de collectie
* Genezingstradities wereldwijd
* Ruilmiddelen

Eigenlijk leek mij de ruilmiddelen het meest interessantst om iets mee te gaan doen. De collectie van de ruilmiddelen bevat bijna 7000 objecten en is best wel belangrijk in de geschiedenis van handel. In traditionele samenlevingen was 'geld' niet het algemeen geldige waardemiddel, dat het in de moderne economie is. Men gebruikte voor verschillende doeleinden verschillende ruilmiddelen. Het lijkt me interessant om door middel van een datavisualisatie te laten zien waar de ruilmiddelen het meest voor kwamen.

Vervolgens heb ik een onderwerp gekozen welke mij het meest interessants lijkt om uit te werken. Hiervan ben ik verschillende versies van gaan schetsen. 
![schets concept](images/schetsen.png)
![schets concept](images/schets.png)

### Het concept:

### Features


### Welke data heb ik daar voor nodig om mijn idee uit te gaan werken?

Nadat ik mijn concept voor de datavisualisatie had bepaald, begon ik met nadenken over welke data ik nodig heb voor het concept en hoe ik dit kon gaan ophalen uit sparql. Ik had in ieder geval nodig:
* Alle ruilmiddelen
* Alle categorieën binnen de ruilmiddelen.

Vervolgens moest ik gaan kijken hoe ik de data kon gaan ophalen.

#### Hoe ga ik deze data ophalen?
![data uit sparql](images/sparql.png)
Door middel van deze query heb ik data opgehaald uit SPARQL. 
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# Deze query haalt de volgende onderliggende herkomst-dingen op onder term "geografische herkomst"
# en telt hoeveel objecten daaraan gekoppeld zijn.
# Dat levert dus heet aantal objecten per continent op.

# Je kunt hiermee een interface bouwen, die "termmaster2" steeds vervangt door de herkomstSuper van je vorige query en daardoor inzoomt.
# Deze truc kun je ook uithalen met categorie en subcategorie onder edm:object!

# Deze query filtert bovendien op object soort "ruilmiddelen"

SELECT ?herkomstSuper ?herkomstSuperLabel (COUNT(?cho) AS ?choCount) 
WHERE {
  # geef ruilmiddelen
  <https://hdl.handle.net/20.500.11840/termmaster12591> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .

  # geef de continenten
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?herkomstSuper .
  ?herkomstSuper skos:prefLabel ?herkomstSuperLabel .

  # geef per continent de onderliggende geografische termen
  ?herkomstSuper skos:narrower* ?herkomstSub .
  ?herkomstSub skos:prefLabel ?herkomstSubLabel .

  # geef objecten bij de onderliggende geografische termen
  ?cho dct:spatial ?herkomstSub .
  ?cho edm:object ?type . 
  
} GROUP BY ?herkomstSuper ?herkomstSuperLabel
```
### Uitwerking

 ![](images/collectiehomepage.png)
De datavisualisatie

 ![](images/collectiehome.png)

 Om meer te weten over wat ik per dag heb gedaan zie: 
 * [Week 1](https://github.com/emmaoudmaijer/functional-programming/wiki/Week1-Functional-programming)
 * [Week 2](https://github.com/emmaoudmaijer/functional-programming/wiki/Week2-Functional-programming)