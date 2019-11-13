Op deze pagina vind je onderzoek en uitleg over:

* **Data inladen**
* **Data manipuleren**

Voordat je de data kan manipuleren moet je deze inladen in javacsript. Dit kan je handmatig doen, maar ook met een functie. 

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

## data manipuleren
