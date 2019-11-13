## Dag 1 - Maandag - Beginnen met d3 en onderzoeken.

Vandaag ben ik de hele dag bezig geweest met het leren kennen van d3. Ik had nog nooit met d3 gewerkt en was benieuwd of ik het snel zou begrijpen. Na de uitleg over d3 zelf in de les, ben ik zelf begonnen met het volgens van tutorials en zelf aan de slag gegaan met het maken van een SVG. Ik had wel al is eerder met een canvas gewerkt maar nog nooit met SVG. Al snel begreep ik dat het ook heel makkelijk was om een SVG te maken dus dat ging redelijk snel.  Na het aanmaken van een SVG ga je verder met javascript om je svg uit te werken. Dit vond ik iets lastiger en begreep ik ook niet gelijk helemaal na 1 tutorial dus ben ik er meer gaan kijken. Toen ik d3 een beetje begon te begrijpen ben ik maar een begin gaan maken met mijn datavisualisatie. 

## Dag 2 - Dinsdag - feedback verwerken en concept aanpassen. d3 verder werken

## Dag 3 - Woensdag - Nieuwe sparql query, d3 verder werken, concept iets aangepast

### Nieuwe sparql query
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cat ?catLabel (COUNT(?cho) AS ?choCount) 
WHERE {
  # geef subtypes van ruilmiddelen
  <https://hdl.handle.net/20.500.11840/termmaster12591> skos:narrower/skos:narrower ?cat .
  ?cat skos:prefLabel ?catLabel .

  # geef de subcategorieen van ruilmiddelen
  ?cat skos:narrower* ?type .

  # geef objecten bij de onderliggende types
  ?cho edm:object ?type . 
  
} GROUP BY ?cat ?catLabel
```
## Dag 4 - Donderdag - d3, data cleaning fake data vervangen door echte.
## Dag 5 - Vrijdag - Eindoplevering