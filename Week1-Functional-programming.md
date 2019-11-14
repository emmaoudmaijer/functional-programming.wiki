## Dag 1 - Maandag - Repo opzetten en concept bedenken

Op de eerste dag van het nieuwe project kregen we uitleg over de nieuwe opdracht. De opdracht is het maken van een datavisualisatie waarbij je zelf een concept mag bedenken wat te maken heeft met de collectie van het nationaal museum van wereldculturen. De visualisatie moet over een groot deel van de collectie gaan. Ik was deze dag vanuit huis aan het werk omdat ik ziek was, maar werd goed op de hoogte gehouden door Jennifer over wat we moesten doen. Vanuit huis ben ik begonnen met het maken van mijn repo voor functional programming en heb ik een eerste opzet gemaakt voor mijn wiki. Nadat ik dit had gedaan, ging ik nadenken over mijn concept. Wat zou interessant zijn? Ik vond het lastig, ook omdat ik niet bij de les kon zijn en ik dus niet precies wist waar ik aan toe was. Ik begon met kijken op de site van het NMWC en ging door de collecties heen. Het leek me interessant om iets te doen met vervoer, geneeskunde of ruilmiddelen. Hier waren best veel objecten over te vinden. Ruilmiddelen sprak mij het meest aan omdat ik ook denk dat veel mensen zich hier niet van bewust zijn van hoe dat vroeger ging. Ik besloot mijn concept te houden bij ruilmiddelen. 

## Dag 2 - Dinsdag - Wiki opstarten, schetsen en nadenken over SPARQL

Op de tweede dag van het project begon ik met het maken van schetsen voor mijn concept. Nog steeds vanuit huis aan het werk want ik was nog steeds ziek. Nadat ik een aantal schetsen op papier had ben ik mijn wiki weer gaan updaten zodat ik zo min mogelijk daarmee achter loop. Vervolgens kon ik gaan nadenken over welke data ik uit sparql nodig had voor mijn concept zodat ik dat alvast voor mezelf op een rijtje heb staan. Wat ik sowieso nodig heb is:
* Herkomst
* Objecten (ruilmiddelen)

 Wat leuk is als het gaat lukken (dus optioneel):
 * Jaartal
 * Afbeeldingen
 * Materiaal (voor in de beschrijving)

 Het lijkt me interessant om een map te maken waar je over de hele wereld bolletjes ziet waar je op kan klikken. Die bolletjes staan dan voor elk object/ruilmiddel. Als je hier op klikt dan krijg je een pop up met meer informatie over het ruilmiddel.

 Ook lijkt het me interessant en misschien iets meer haalbaar, om een grafiek te maken met bijvoorbeeld op de x-as jaartallen en op de y-as de aantallen. In het grafiek zie je dan ook bolletjes die objecten voorstellen waar je op kunt klikken voor meer informatie.

 Dat laatste kan ook nog zonder jaartallen, met herkomst. Dan wordt het gewoon een bar chart in plaats van de bolletjes en kun je zien in welk land de meeste ruilmiddelen voorkwamen.

## Dag 3 - Woensdag - Beginnen aan het maken van de datavisualisatie
Op de derde dag ben ik weer naar school gegaan omdat ik niet te veel wilde missen. Ik heb mijn concept voorgelegd bij Ivo en gekeken met hem naar de beste manier om de data op te halen uit sparql. We hebben de naar de sparql query gekeken en deze afgekregen. Deze query haalt de volgende onderliggende herkomst-dingen op onder term "geografische herkomst" en telt hoeveel objecten daaraan gekoppeld zijn. Hiermee heb je dus heet aantal objecten per continent opgehaald. Alles met behulp van deze query:
```js
`
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?herkomstSuper ?herkomstSuperLabel (COUNT(?cho) AS ?choCount) 
WHERE {
  <https://hdl.handle.net/20.500.11840/termmaster12591> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .

  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?herkomstSuper .
  ?herkomstSuper skos:prefLabel ?herkomstSuperLabel .

  ?herkomstSuper skos:narrower* ?herkomstSub .
  ?herkomstSub skos:prefLabel ?herkomstSubLabel .

  ?cho dct:spatial ?herkomstSub .
  ?cho edm:object ?type . 
  
} GROUP BY ?herkomstSuper ?herkomstSuperLabel
`
```
 Je kunt met deze query een interface bouwen, die "termmaster2" steeds vervangt door de herkomstSuper van je vorige query en daardoor inzoomt. Deze query filtert op object soort "ruilmiddelen"

Ik was voor vandaag bang dat ik achter zou lopen door mijn afwezigheid, maar gelukkig heb ik mijn concept nu helemaal op orde en heb ik de juiste query. Aan het eind van de dag ben ik nog begonnen met het opschonen van de data van de enquete. Ik besloot de kolom: wat wil je worden? op te schonen aangezien iedereen daar net wat anders invult terwijl veel hetzelfde betekent.

## Dag 4 - Donderdag - Werken aan het maken van de datavisualisatie

Op de vierde dag van het project ben ik weer bezig geweest met het manipuleren van data. Ik heb de kolom handmatig in de console omgezet tot een array. 

- Uitleg gekregen over promise/ async await
- Uitleg over data inladen uit een csv bestand.
Zie [Data manipulatie]() voor de samenvatting en het onderzoek.

## Dag 5 - Vrijdag - Werken aan het maken van de datavisualisatie

Vandaag hadden we voortgang gesprekken. Dit was om erachter te komen hoever je stond en zodat je een overzicht kreeg van wat je allemaal nog moest doen. Na het gesprek kwam ik erachter dat ik nog best wel veel moest doen en een beetje achter liep. Ik was natuurlijk de hele week ziek geweest en dat merk je dan toch wel. 

De feedback die ik heb gekregen:
- Data opschonen kan functioneler, ik had replace gebruikt en elk woordje zelf vervangen, terwijl dit veel sneller/netter kan in 1 functie.

```js
for(var i=0; i < LijstAntwoorden.length; i++){
	opgeschoondAntwoord = LijstAntwoorden[i];

	//-----General cleanup
	opgeschoondAntwoord = opgeschoondAntwoord.replace('devoloper', 'developer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('weet ik nog niet', 'geen idee');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Zero', 'geen idee');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Moet ik nog uitvinden', 'geen idee');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('gelukkig', 'Gelukkig');

	//-----Full stack developer
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Front/backender', 'full stack developer');

	//-----Front-End Developer
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Frontend developer', 'Front-end developer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('frontend developer', 'Front-end developer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Frontend Developer', 'Front-end developer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Webdeveloper', 'Front-end developer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('front end developer', 'Front-end developer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('webdeveloper', 'Front-end developer');

	//-----UX designer
	opgeschoondAntwoord = opgeschoondAntwoord.replace('ux designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Designer met specialisatie in visual', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Visual designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Visual Designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('visual designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('UX UI Designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Webdesigner', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Visual Interface Designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Ux engineer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('UI Designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Frontend designer', 'UX designer');
	opgeschoondAntwoord = opgeschoondAntwoord.replace('Vormgever', 'UX designer');

	//----Correctie toevoegen aan schone array
	LijstAntwoordenSchoon[i] = opgeschoondAntwoord;
}
```
Dit werkt wel, alleen kan functioneler dus ik ga dat nog even proberen beter aan te passen. 

- Concept nog even een tweede keer bekijken en bespreken met Rik, aangezien het misschien interessanter kan zijn om de ruilmiddelen te laten zien op categorie dan om continent.

### Weekend!