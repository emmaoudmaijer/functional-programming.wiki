## Wat is D3 precies?

>D3 (Data-Driven Documents or D3.js) is a JavaScript library for visualizing data using web standards. D3 helps you bring data to life using SVG, Canvas and HTML. D3 combines powerful visualization and interaction techniques with a data-driven approach to DOM manipulation, giving you the full capabilities of modern browsers and the freedom to design the right visual interface for your data.

## Installeren en opzet:

Include d3 in html:
```js
<script src="https://d3js.org/d3.v5.min.js"></script>
```
Voor npm:
```js
npm install d3
```
## Wat is SVG?

**SVG** staat voor *Scalable Vector Graphics*. Grafische formaten als jpg en gif werken met pixels, deze afbeeldingen bestaan dus uit punten. Als je deze plaatjes/afbeeldingen dan vergroot begin je deze pixels heel duidelijk te zien. Het plaatje wordt dan korrelig. 

SVG afbeeldingen worden op een andere manier samengesteld. De afbeeldingen worden niet als puntjes in het geheugen opgeslagen maar er wordt gekeken naar de lijnen waaruit de tekening is opgebouwd. Als je dan een afbeelding vergroot komen deze punten verder uit elkaar te liggen en wordt er gewoon een nieuwe lijn tussen de punten getrokken. Je hebt dan alsnog een hele scherpe foto.

### Voorbeelden:
Eerst maak je een div (mag ook wat anders zijn), dit element geef je een class
```js
<body>
  <div id="drawing"></div>
</body>
```
Vervolgens maak je in javascript een svg aan binnen dat zelfde element:
```js
var draw = SVG('drawing').size(300, 300)
var rect = draw.rect(100, 100).attr({ fill: '#f06' })
```
Hierna kun je aan de slag met je svg.

Je kunt je svg ook maken met alleen html:
```js
<svg  xmlns="http://www.w3.org/2000/svg"
      xmlns:xlink="http://www.w3.org/1999/xlink">
    <rect x="10" y="10" height="100" width="100"
          style="stroke:#ff0000; fill: #0000ff"/>
</svg>
```
Zo komt die er dan uit te zien:
![svg](images/svg.png)

## Canvas en SVG
### Verschillen
**Svg:**
- Html elementen, kun je genereren met javascript api's
- Svg is xml based, elementen die kunnen genest zijn in andere elementen
- Volgorde bij svg maakt uit
- Svg voor schalen

**canvas:**
- Raster
- Canvas kun je maken met javascript
- Canvas voor simpelere dingen


## Eigen voorbeelden:
### Lijn boven bar chart maken
```js
line = chart.append('line')
		.attr('id', 'limit')
		.attr('x1', 0)
		.attr('y1', y)
		.attr('x2', width)
		.attr('y2', y)
```
**Css:**
```
line#limit {
	stroke: White;
	stroke-width: 3;
	stroke-dasharray: 3 6;
  }
```
Bron: 
- http://www.cagrimmett.com/til/2016/04/26/responsive-d3-bar-chart.html
- https://bl.ocks.org/EmbraceLife/677054c8f535c77ddd95485523d97fcd
## Bar chart opzet

## Data invoegen in d3:

**fake data**:
```js
const data = [
	{
	  categorie: 'Ijzergeld',
	  value: 234,
	  color: '#000000'
	},
	{
	  categorie: 'Kralengeld',
	  value: 50,
	  color: '#00a2ee'
	},
	{
	  categorie: 'Stofgeld',
	  value: 131,
	  color: '#fbcb39'
	},
	{
	  categorie: 'Verengeld',
	  value: 3,
	  color: '#007bc8'
	},
	{
	  categorie: 'Stenen geld',
	  value: 1,
	  color: '#65cedb'
	},
	{
	  categorie: 'Geldsnoeren',
	  value: 126,
	  color: '#65cedb'
	  },
	  {
	  categorie: 'Schelpengeld',
	  value: 165,
	  color: '#65cedb'
	  }
  ];
  ```
  Dit is mijn fake data voor de datavisualisatie. Nu nog deze data vervangen met echte data uit sparql.

**sparql data toevoegen in d3**:

```js
function Ruilmiddelperland() {
	fetch(url +"?query="+ encodeURIComponent(query) + "&format=json")
		.then(data => data.json())
		.then(json => {
			const newResults = json.results.bindings
				.map(result => {
					return {
						category: result.catLabel.value,
						value: Number(result.choCount.value)
					}
				})

			bouwViz(newResults)
		})
}
```
