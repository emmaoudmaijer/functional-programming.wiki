## Functional programming volgens bronnen:

Functioneel programmeren is een heel populair onderwerp geworden in de JavaScript-wereld. Functioneel programmeren is het proces van het bouwen van software door het samenstellen van pure functies, het vermijden van gedeelde status, veranderlijke gegevens en bijwerkingen. 

Functioneel programmeren is niet perse noodzakelijk, want je kan ook dingen in meerdere functies zetten, dat werkt ook gewoon, maar het is wel netter, beter te begrijpen en het scheelt je tijd. Functionele code is vaak beknopter, voorspelbaarder en gemakkelijker te testen dan objectgeoriënteerde code, maar je moet er wel bekend mee zijn, anders kan functionele code ook een stuk dichter lijken. 

Het lastige deel is om het onbekende vocabulaire te snappen en te gebruiken. Je hebt:
- Pure functies: Niet afhankelijk en wijzigt geen states buiten de scope. Dit houdt in dat een pure functie altijd hetzelfde resultaat retourneert bij dezelfde parameters. De uitvoering ervan is niet afhankelijk van de status van het systeem.
```
var values = {a: 1}

function pureFunction (a) {
   var b = 1

   a = a * b + 2

   return a
}

var c = pureFunction (values.a)
// `values.a` is niet gewijzigd, het is nog steeds 1
```
Hier wijzig je eenvoudig de parameter die binnen het bereik van de functie valt, buiten wordt niets gewijzigd!
- Function composition: Wiskundigconcept waarmee je twee of meer functies kunt combineren tot een nieuwe functie. Een sleutel tot function composition is het hebben van functies die configureerbaar zijn. Een configureerbare functie moet 1 invoerargument en 1 uitvoerwaarde hebben.

- Avoid shared state: Shared state is elke variabele, object of geheugenruimte die bestaat in een gedeeld bereik. Wanneer je shared state vermijdt, verandert de timing en volgorde van functieaanroepen het resultaat van het aanroepen van de functie niet. Met pure functions, krijg je altijd dezelfde uitvoer. Dit maakt functieaanroepen volledig onafhankelijk van andere functieaanroepen.

## Voor en nadelen:

Voordelen:

Nadelen:
- Er is geen efficiënte vocabulaire voor functionele talen. Puur functionele vocabulaires werken langzamer dan de hashtabellen.
- Functioneel programmeren is niet geschikt voor algoritmen in grafieken (vanwege traag werk).

Voordelen:
- Functioneel programmeren is bekend om zijn abstracties op hoog niveau die een groot aantal details van dergelijke routinematige handelingen verbergen, zoals itereren. Dit maakt de code korter met als gevolg een kleiner aantal fouten dat kan worden verbeterd.
- Kleinere taal. In plaats van een unieke beschrijving van een object met bewerkingen in de vorm van methoden te maken, zijn er bij functioneel programmeren verschillende basistaalprimitieven die van binnen goed zijn geoptimaliseerd.
- Vanwege de taal en de structuurflexibiliteit, kan je de taal dichter bij het probleem brengen. 
- Werken met functionele talen zorgt voor nauwkeurig en snel schrijven van codes, vergemakkelijkt testen en debuggen. Je werkt met programma's op hoog niveau.

## Hoe zie ik functional programming?