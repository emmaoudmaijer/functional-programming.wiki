Op deze pagina vind je onderzoek en uitleg over:

* **Data inladen**
* **Data cleaning**

Om de data te kunnen opschonen heb ik gekozen voor een slordig antwoordveld uit de enquete. Hier werd gevraagd wat iemand later wilt worden. Dit was een open vraag wat betekend dat je deze natuurlijk op heel veel manieren kunt beantwoorden. Beroepen werden net anders beschreven, je had weet ik niet en geen idee, front-end developer en frondend, designer en ontwerper, noem maar op. Dit wilde ik gelijk trekken en zorgen dat de woorden met de zelfde betekenis hetzelfde werden.

Voordat je de data kan cleanen moet je deze inladen in javacsript. Dit kan je handmatig doen, maar ook met een functie. 

## Data handmatig inladen

Dit is de makkelijkste manier om snel data in te laden en om te zetten naar een array. Als je zoals in mijn geval maar van 1 kolom de waardes wilt omzetten naar een array, kun je deze manier gebruiken. Het is misschien niet de mooiste manier, maar het werkt wel. 

Eerst heb ik in de console alle waardes uit de kolom van de dataset van de enquete in een string gezet en deze in een variabelen gezet:
```
var kolomString = `
//Hiertussen plak je alle waardes van een dataset die je wilt gebruiken.
`
```
Vervolgens zet je deze waardes om naar json in een array.
```
var LijstAntwoorden = kolomString.split("\n");

var LijstAntwoordenSchoon = new Array(); 
```
Nu staat de data in een array, dus kun je verder met het manipuleren/opschonen van de data.

## Data inladen vanuit csv
Je kunt ook data inladen vanuit een csv bestand. Je kunt hier bijvoorbeeld Vizhub bij gebruiken.
Op Vizhub kun je gemakkelijk een csv bestand inladen. Je hoeft deze alleen maar toe te voegen.
![csv](images/csvfile.png)
```
d3.csv('https://vizhub.com/emmaoudmaijer/datasets/dataopschonenberoep.csv')
  .then(data => {
    console.log(data);
  });
```
Na deze stap kun je in Vizhub al gelijk beginnen met het opschonen van je data.

## data cleaning

Als je de data hebt ingeladen en hebt omgezet naar een array kun je gaan beginnen met het opschonen. 
Hiervoor gebruik ik map, die de lijst met antwoorden omzet naar naar een nieuwe array
```js
LijstAntwoorden.map(antwoord => {
  LijstAntwoordenSchoon.push(filterType(antwoord));
});
// Loop over de hele inhoud van de array heen.
//Bron: https://www.freecodecamp.org/news/javascript-map-reduce-and-filter-explained-with-examples/

function filterType(antwoord) {
  return antwoord
    .replace('devoloper', 'developer')
    .replace('weet ik nog niet', 'geen idee')
    .replace('Zero', 'geen idee')
    .replace('Moet ik nog uitvinden', 'geen idee')
    .replace('gelukkig', 'Gelukkig')

  //-----Full stack developer
    .replace('Front/backender', 'full stack developer')

  //-----Front-End Developer
    .replace('Frontend developer', 'Front-end developer')
    .replace('frontend developer', 'Front-end developer')
    .replace('Frontend Developer', 'Front-end developer')
    .replace('Webdeveloper', 'Front-end developer')
    .replace('front end developer', 'Front-end developer')
    .replace('webdeveloper', 'Front-end developer')

  //-----UX designer
    .replace('ux designer', 'UX designer')
    .replace('Designer met specialisatie in visual', 'UX designer')
    .replace('Visual designer', 'UX designer')
    .replace('Visual Designer', 'UX designer')
    .replace('visual designer', 'UX designer')
    .replace('UX UI Designer', 'UX designer')
    .replace('Webdesigner', 'UX designer')
    .replace('Visual Interface Designer', 'UX designer')
    .replace('Ux engineer', 'UX designer')
    .replace('UI Designer', 'UX designer')
    .replace('Frontend designer', 'UX designer')
    .replace('Vormgever', 'UX designer');

};
// Vervang alle losse waardes die verkeerd staan of niet kloppen met de juiste nieuwe waarde.

	// //---Sort array (source: https://www.dyn-web.com/javascript/arrays/sort.php)
	LijstAntwoordenSchoon.sort(function(a,b){
	    if ( a.toLowerCase() < b.toLowerCase() ) {
	        return -1;
	    } else if ( a.toLowerCase() > b.toLowerCase() ) {
	        return 1;
	    } else {
	        return 0;
	    }
	});
// hier zet je de waardes in alfabetische volgorde 

	// //---Output
	console.log(LijstAntwoorden);
	console.log(LijstAntwoordenSchoon);
  // hier log je de oude array, en nieuwe opgeschoonde array terug naar de console
```

In je console krijg je dan nu deze opgeschoonde array terug:
![array](images/opschonen.png)
