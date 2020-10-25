# Oefenen met survey data

Voor het introductie-vak Datavisualisatie heeft de gehele cluster een enquête ingevuld met veel verschillende vragen. Deze vragen bieden allemaal verschillende antwooren, en daarbij dus veel mogelijkheden om mee te oefenen voor data-verwerking en Functional Programming.

De dataset bevat vragen als lievelingskleur, hoeveelheid ooms en tantes, huisdieren, stress-niveau, favoriete film, lievelingsdrug en gesproken talen

## Voordat ik begin met de oefening

Voordat ik startte met de oefning dinsdag, heb ik eerst alle CSV data, zoals dat heet, omgevormd naar een JSON bestand. Ik was al bekend met het verwerken van CSV data, en heb hiervoor mijn eigen [parser](https://github.com/theonejonahgold/csv-parser) geschreven om dit snel om te kunnen zetten. CSV staat trouwens voor **C**omma-**S**eparated **V**alues. Het is een bestandstype waarin de data in een tabel staat, waarvan de kolommen worden gescheiden met een komma, of punt-komma wat in dit geval zo is.

Nu ik dit voor elkaar heb gekregen, kunnen we aan de slag.

## Doel van de oefening

Het doel van deze oefening is voor mij om een set aan functies te hebben geschreven die toe te passen zijn op de data van het RDW. Ik ben al zeer bekend met het Functional Programming paradigma, en zal voornamelijk leren hoe ik de patronen toe kan passen i.p.v. inhoudelijk ga leren hoe je FP-code schrijft in JavaScript.

## Oefenen met talen

Uit deze enorme grabbelbak aan vragen trek ik dus de vraag gesproken talen. Dit vind ik een goed beginpunt omdat het mijn Functional-Programming skills weer wat opfrist. Die kliekjes staan al een tijdje in de vriezer, en moeten even opgewarmd worden.

De code schrijven gaat mij eigenlijk wel makkelijker af dan ik had gedacht. Ik heb de code [in een middag geschreven](https://github.com/theonejonahgold/functional-programming/commit/dd4c97497d0c3ad7ca7a9026f1220398f2e9e405), en hiermee al veel stappen bereikt. De stappen zijn namelijk:

1. Kies alleen de gesproken talen uit alle data-objecten, zodat ik een array krijg met alle antwoorden op alleen die vraag.
2. Aangezien de antwoorden alleen strings zijn, en niet strings met individuële talen, splits ik deze strings op bepaalde waardes waarop mijn mede-studenten en ik onze gesproken talen in ons antwoord hebben opgedeeld door middel van een RegEx die kijkt naar puntkomma, komma, punt en spaties (\s). Ik ben achter deze waardes gekomen door stapsgewijs de code uit te voeren totdat ik alle talen netjes per persoon in een array heb.
3. Tijdens de test voor de functie hiervoor kwam ik erachter dat sommige mensen talen afgekort hebben ingevuld, die verander ik naar de volle variant met deze functie, die de ingevulde talen pakt, kijkt of de property met dezelfde naam een waarde heeft, en die dan terugstuurt. De test wordt gedaan op een variabele genaamd shortenedValues, die ik helaas heb moeten hardcoden aangezien 1 iemand "Engels" als "ENG" heeft geschreven, wat niet de standaard ("EN") is. Daarnaast zijn alle packages die ik hiervoor heb onderzocht in het Engels, en dit is allemaal in het Nederlands.
4. Ik kijk met deze functie of de taal wel echt eeen valide taal is. Ik kijk of de string geen lege string of een nummer is (want mensen dachten soms dat "2" ook een taal is) en daarna of de waarde van de string terugkomt in mijn hardcoded "validValues" array. Ik heb de filtering in een losse functie gezet, maar heb deze [later](https://github.com/theonejonahgold/functional-programming/commit/381e410ac5a1975fbf447df778d53f2e3212a72c) weer terug in de hoofdfunctie zelf gezet. Ik heb bij die commit ook tevens documentatie voor alle functies toegevoegd met [TSDoc](https://github.com/microsoft/tsdoc), de TypeScript variant van [JSDoc](https://jsdoc.app/about-getting-started.html). Dit zijn allebei documentatie-standaarden die werken op basis van comments. [Nog later](https://github.com/theonejonahgold/functional-programming/commit/4dada7aa2625cca499bf0cc71abc31cf087687f5) heb ik nog wat extra talen uit validValues weggehaald.
5. Hierna geef ik de talen een hoofdletter, is wel zo netjes natuurlijk.
6. In [deze](https://github.com/theonejonahgold/functional-programming/commit/c2bda68bd7cb2854dd2c2157dced86fa7886e605) commit voeg ik een functie toe die de talen op alfabetische volgorde sorteert, zodat de antwoorden nog netter worden weergegeven.

<!-- TODO: Nieuwe functie voor uitvinden hoeveelheid instances van gesproken taal? -->

## Momentje van rust en reflectie

Nadat ik deze code had geschreven, heb ik mij een dag gefocust op de documentatie en de opzet van mijn repository zodat ik een paar handelingen niet meer handmatig hoef uit te voeren (zoals het compileren van TypeScript en het opnieuw opstarten van Node).

Door de dag heen heb ik na kunnen denken over de organisatie van mijn code, en wilde ik eigenlijk al van start gaan met de data van het RDW. Ik zat me daar heel erg op te focussen, maar kwam tijdens de standup erachter dat we voor nu nog niet met de API hoeven te gaan sleutelen (thanks Gijs 😊).

Ik ga me dus focussen op het "algemeniseren", zoals ik dat noem, van mijn code. Dit doe ik om het uiteindelijk verder toe te kunnen passen op de oefen-data, en uiteindelijk dan op de RDW data.

## Refactor

De codestructuur die ik wil aanpakken heb ik van het voorbeeld dat [Danny](https://github.com/cmda-tt/course-20-21/blob/master/examples/functional-patterns/readme.md) hier heeft uitgelicht. Dat is dus een hoofdmap met daarin een "utilities", "helpers" en "modules" map.

### [Utilities](https://github.com/theonejonahgold/functional-programming/tree/main/src/utilities)

Hierin heb ik de functies neergezet die los van hun functie om de talen te verwerken getrokken konden worden. Dit zijn dus functies die in principe overal inzetbaar, en uitbreidbaar zijn.

### [Helpers](https://github.com/theonejonahgold/functional-programming/tree/main/src/helpers)

Hier heb ik de spullen die nodig zijn voor specifieke use cases neergezet, denk aan de "validValues" array of het object "shortenedLanguages", die heb ik dan ook verwerkt in twee van de utility functions, en alvast deze twee waardes in verwerkt zodat ik dat niet handmatig hoef te doen. Een *helping* hand if you will.

### [Modules](https://github.com/theonejonahgold/functional-programming/tree/main/src/modules)

Hier komt de uiteindelijke verwerking van de data terecht. De modules bevatten functional chains die de data omzetten naar wat het moet wezen. Met nog een kleine [tip van Laurens](bericht_laurens.jpg) heb ik nog wat aanpassingen gemaakt om een dataset-functie [nog abstracter](https://github.com/theonejonahgold/functional-programming/blob/main/src/utilities/data.ts) te maken. Misschien moet de naam van de functie nog wel even veranderd worden. 🤔

Al met al is deze refactor dus erg goed geslaagd. Ik heb functional chaining, projectorganisatie en pure functions toegepast om de code-base consistent te krijgen. Nu nog de TSDoc weer toevoegen, maar dat is bijzaak. Op naar de volgende kolom!

## Huisdieren

De huisdieren-kolom is ontzettend uitdagend, want de kolom bevat erg veel edge cases. De vraag was om de huisdieren te onderscheiden met een puntkomma, en het type huisdier en de naam te onderscheiden met een dubbele punt. Niemand heeft zich echter aan deze structuur gehouden.

De antwoorden zijn zo willekeurig, dat het bijna onmogelijk is om een consistente stijl hieruit te krijgen. De mogelijkheid is er echter wel, dus het is een leuke uitdaging voor mij. De edge cases zijn onder andere:

- Alleen soort huisdier opgegeven
- Hoeveelheid van soort huisdier bij verschillende ouders, met het aantal erbij.
- Geen scheidingstekens tussen huisdieren.
- Huisdiernamen voor het soort.
- huisdiernamen achter het soort.
- verschillende scheidingstekens tussen namen, soorten en huisdieren.

Het is dus duidelijk dat ik eerst de type huisdieren uit de strings moet halen, en de aantallen moet kunnen aantonen.

Ik schrijf dit proces pas achteraf, dus heb veel tijd lopen verdoen met het uitvinden van de manier om de data te verwerken, voordat ik de data überhaupt heb doorgespit.

### Bouwstenen verwerken

Allereerst probeerde ik de functions die ik al had geschreven toe te passen op de data. Ik wilde kijken hoe ver ik zou komen. Deze tactiek was van korte duur, want het enige wat ik voor elkaar kreeg was dat ik de antwoorden kan opsplitsen in dirty strings die nog verder opgeschoond moeten worden. Ik kon nog net tuples maken met de soorten en aantallen per antwoord, maar dat was dan ook met soorten die niet opgeschoond waren, en grotendeels dus niet klopten.

Ik moest dus verder gaan met het schrijven van nieuwe functies, maar merkte dat de chain die ik tot nu had geschreven heel erg leek op de chain voor de talenkolom. Het lijkt me dus handiger om individuële chains te schrijven die algemeen in te zetten zijn, zodat ik met deze chains andere kolommen uit de survey data op kan frissen ook.

Tijdens het implementeren van de al bestaande functies besefte ik me ook dat de term "modules", die worden gebruikt om functions te "composeren" (het samenvoegen van functies om functionaliteiten uit te breiden), helemaal verkeerd had. Ik kende de structuur ook nog niet voor het vak, zoals ik heirboven heb uitgelicht, dus ga ik de code omzetten in compositions of function pipes die data door meerdere functies heen sturen.

### Modules refactoren

Ik ben dus aan de slag gegaan met het refactoren van mijn modules. Het is een hele uitdaging om uit te vogelen hoe ik een structuur opzet die de kolommen zo prepareert dat ik daarna functies erop los kan laten. Het is wel erg interessant om te zien hoe ik niet rekening hield met de mogelijkheid om ook andere kolommen te verwerken met mijn eigen huidige code-structuur.

Wat ik voor nu dus wil maken voor alle kolommen is een pipe die:

1. De juiste kolom kiesbaar stelt voor de dataset
2. De rijen uit de kolom split op bepaalde karakters
3. De strings waar ik niets aan heb wegfilterd uit de gesplitte string.

Dit is gelukt. Ik heb nu netjes twee modules, "objectArray" en "stringArray" met daarin respectievelijk function compositions voor arrays met objecten en arrays met strings. Ik heb de tuple-code weggehaald, omdat het niet meer pastte in de huidige code-structuur. Ik ga nu een structuur uitwerken waarin de data uiteindelijk verwerkt moet worden, zodat ik weet waar ik naartoe werk.

### Diagrammen

Ik heb in een diagram-tool genaamd Diagrams (erg origineel) deze digrammen gemaakt. Dit zal me flink op weg helpen met het schrijven van de code.

![Diagram met omschrijving data voor verwerking](docs/data.png)
> Diagram omschrijft wat de ruwe data bevat

![Diagram met omschrijving edge cases data](docs/edge_cases.png)
> Diagram omschrijft edge cases

![Diagram met omschrijving eindresultaat data](docs/eindresultaat.png)
> Diagram omschrijft hoe de verwerkte data eruit ziet.

![Diagram met omschrijving flow dataverwerking](docs/flow.png)
> Diagram omschrijft de workflow van de datavewerking.

### Van diagram naar realiteit
