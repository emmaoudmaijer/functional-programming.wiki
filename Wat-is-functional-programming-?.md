## Functional programming volgens bronnen:

Functioneel programmeren is een heel populair onderwerp geworden in de JavaScript-wereld. Functioneel programmeren is het proces van het bouwen van software door het samenstellen van pure functies, het vermijden van gedeelde status, veranderlijke gegevens en bijwerkingen. 

Functioneel programmeren is niet perse noodzakelijk, want je kan ook dingen in meerdere functies zetten, dat werkt ook gewoon, maar het is wel netter, beter te begrijpen en het scheelt je tijd. Functionele code is vaak beknopter, voorspelbaarder en gemakkelijker te testen dan objectgeoriënteerde code, maar je moet er wel bekend mee zijn, anders kan functionele code ook een stuk dichter lijken. 

Het lastige deel is om het onbekende vocabulaire te snappen en te gebruiken. Je hebt:
- **Pure functies:** Niet afhankelijk en wijzigt geen states buiten de scope. Dit houdt in dat een pure functie altijd hetzelfde resultaat retourneert bij dezelfde parameters. De uitvoering ervan is niet afhankelijk van de status van het systeem.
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
- **Function composition:** Wiskundigconcept waarmee je twee of meer functies kunt combineren tot een nieuwe functie. Een sleutel tot function composition is het hebben van functies die configureerbaar zijn. Een configureerbare functie moet 1 invoerargument en 1 uitvoerwaarde hebben.

- **Avoid shared state:** Shared state is elke variabele, object of geheugenruimte die bestaat in een gedeeld bereik. Wanneer je shared state vermijdt, verandert de timing en volgorde van functieaanroepen het resultaat van het aanroepen van de functie niet. Met pure functions, krijg je altijd dezelfde uitvoer. Dit maakt functieaanroepen volledig onafhankelijk van andere functieaanroepen.

## Voor en nadelen:

### Nadelen:
- Er is geen efficiënte vocabulaire voor functionele talen. Puur functionele vocabulaires werken langzamer dan de hashtabellen.
- Functioneel programmeren is niet geschikt voor algoritmen in grafieken (vanwege traag werk).

### Voordelen:
- Functioneel programmeren is bekend om zijn abstracties op hoog niveau die een groot aantal details van dergelijke routinematige handelingen verbergen, zoals itereren. Dit maakt de code korter met als gevolg een kleiner aantal fouten dat kan worden verbeterd.
- Kleinere taal. In plaats van een unieke beschrijving van een object met bewerkingen in de vorm van methoden te maken, zijn er bij functioneel programmeren verschillende basistaalprimitieven die van binnen goed zijn geoptimaliseerd.
- Vanwege de taal en de structuurflexibiliteit, kan je de taal dichter bij het probleem brengen. 
- Werken met functionele talen zorgt voor nauwkeurig en snel schrijven van codes, vergemakkelijkt testen en debuggen. Je werkt met programma's op hoog niveau.

## async/await
Een async-functie kan een 'await' bevatten die de uitvoering van de async-functie pauzeert en wacht op de doorgegeven Promise en vervolgens de uitvoering van de async-functie hervat en terug geeft als de opgeloste waarde.

Await is alleen geldig in async-functies. Als je het buiten de scope van een async-functie gebruikt, krijg je een error.

```
async function f() {
  return 1;
}
```
Het woord 'async' voor een functie betekent één eenvoudig ding: een functie retourneert altijd een belofte. Andere waarden worden automatisch verpakt in een opgeloste belofte.

## Promise
Het Promise (belofte) object wordt gebruikt voor uitgestelde en asynchrone berekeningen. Een Promise is in één van deze toestanden:

- **Pending:** initiële toestand, niet vervuld (fulfilled) of verworpen (rejected).
- **Fulfilled:** Successvolle uitvoering
- **Rejected:** Afgewezen.
- **Settled:** De Promise is vervuld (fulfilled) of afgewezen (rejected), maar niet 
afwachtend (pending).

```
var p = new Promise( function(resolve,reject){
    // ..
} );
```

Promises kunnen aan elkaar worden vastgemaakt (chained), waarmee een reeks van asychronoon te voltooien stappen gepland kan worden. Een Promise is een belofte, het is een toekomstige waarde. 

Bron: https://www.modernways.be/myap/it/page/programming/js/JS%20-%20Promises.html

## Hoe zie ik functional programming?

Ik begrijp zeker het principe van functional programming, maar vind het soms wel lastig. Ik ben vaak al heel blij als iets werkt ookal is het niet altijd de meest nette manier om iets te doen. Ik vind wel dat je functional programming eerst echt goed moet snappen om er mee aan de slag te gaan, aangezien het voor mij bijvoorbeeld niet echt sneller werkt om alles in 1 functie te stoppen terwijl ik niet snap hoe dat moet. Ik ben wel erg gemotiveerd om het te gaan leren begrijpen want ik denk dat als ik het helemaal onder de knie heb het me dan wel veel tijd kan gaan schelen en mijn code voor de buitenwereld misschien ook beter te begrijpen is.