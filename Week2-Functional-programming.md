## Dag 1 - Maandag - Beginnen met d3 en onderzoeken.

Vandaag ben ik de hele dag bezig geweest met het leren kennen van d3. Ik had nog nooit met d3 gewerkt en was benieuwd of ik het snel zou begrijpen. Na de uitleg over d3 zelf in de les, ben ik zelf begonnen met het volgens van tutorials en zelf aan de slag gegaan met het maken van een SVG. Ik had wel al is eerder met een canvas gewerkt maar nog nooit met SVG. Al snel begreep ik dat het ook heel makkelijk was om een SVG te maken dus dat ging redelijk snel.  Na het aanmaken van een SVG ga je verder met javascript om je svg uit te werken. Dit vond ik iets lastiger en begreep ik ook niet gelijk helemaal na 1 tutorial dus ben ik er meer gaan kijken. Toen ik d3 een beetje begon te begrijpen ben ik maar een begin gaan maken met mijn datavisualisatie. Ik ben op zoek gegaan naar een aantal bronnen van d3 die gaan over een bar chart, aangezien ik dat wilde gaan maken. 

Voor mijn d3 onderzoek, klik [hier](https://github.com/emmaoudmaijer/functional-programming/wiki/d3-onderzoek)

## Dag 2 - Dinsdag - feedback verwerken en concept aanpassen. d3 verder werken

Vandaag heb ik de feedback van de check-up van vrijdag proberen te verwerken in mijn project. De feedback die ik had gekregen was:

- Data opschonen kan functioneler, ik had replace gebruikt en elk woordje zelf vervangen, terwijl dit veel sneller/netter kan in 1 functie.
- Concept aanpassen.

Ik begon met kijken hoe ik de data functioneler kon gaan opschonen. Ik heb alles eigenlijk weggehaald en ben op nieuw begonnen met de array die ik wel al had gemaakt van de data. Ik ben op internet gaan kijken naar voorbeelden om data te cleanen en toen kwam ik uit bij map, en deze heb ik toegepast in de enquete.


In de middag ben ik na gaan denken over mijn concept en ben ik deze gaan aanpassen. 
Mijn concept was eerst dat je ruilmiddelen kon zien per continent, en wilde dus ook een bar chart gaan maken waarmee je per continent kan zien hoeveel ruilmiddelen er in de collectie van het nmwc aanwezig zijn. Dit idee vond ik wel leuk, alleen is misschien niet helemaal nuttig om voor de buitenwereld te weten, het is misschien interessanter om een bar chart te maken waarmee je kunt zien uit wat voor soort ruilmiddelen de collectie bestaat en hoeveel er aanwezig zijn per categorie. Ik besloot verder te gaan met dit concept. Dit betekende wel dat ik ook mijn query moest aanpassen. Hier wilde ik morgen mee aan de slag gaan.


## Dag 3 - Woensdag - Nieuwe sparql query, d3 verder werken, concept iets aangepast

Vandaag heb ik een nieuwe sparql query gekregen van Ivo voor de aanpassing van mijn concept. Hiermee haal ik alle subcategorieën op die vallen onder ruilmiddelen. Ik heb voor de subcategorieën gekozen omdat je dan meer informatie krijgt over wat voor ruilmiddelen er zijn en je niet alleen maar het kopje 'geld' ziet, maar ook ziet wat voor geld er dan in de collectie zit. 

### Nieuwe sparql query
```js
`
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cat ?catLabel (COUNT(?cho) AS ?choCount) 
WHERE {
  # geef subtypes van ruilmiddelen
  <https://hdl.handle.net/20.500.11840/termmaster12596> skos:narrower ?cat .
  ?cat skos:prefLabel ?catLabel .

  # geef de subcategorieen van ruilmiddelen
  ?cat skos:narrower* ?type .

  # geef objecten bij de onderliggende types
  ?cho edm:object ?type . 
  
} GROUP BY ?cat ?catLabel
`
```
Nu ik de sparql query had, kon ik aan de slag met het vervangen van de fake data voor de echte data. Dit bleek moeilijker dan gedacht en het lukte totaal niet. Helaas was dit bij meerdere mensen het geval. 

## Dag 4 - Donderdag - d3, data cleaning fake data vervangen door echte.
OP de laatste dag voor de deadline ben ik bezig geweest met het afmaken van mijn wiki en readme en nog steeds met het invoegen van de data in d3. Dit heeft even geduurd en veel tijd gekost, maar is uiteindelijk wel gelukt. Kris heeft me hier een beetje mee geholpen en het me goed duidelijk gemaakt. 




## Dag 5 - Vrijdag - Eindoplevering
----DONE----