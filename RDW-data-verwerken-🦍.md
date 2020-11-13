# RDW Data verwerken

## Huidige data-structuur

Ik heb een diagram gemaakt met de data-structuur hoe ik het straks in ga laden. De pijltjes geven aan waar ik relaties tussen de verschillende datasets kan leggen. De variabelen die in de diagram staan zijn niet alle variabelen die ik binnenkrijg, maar de variabelen die ik ga gebruiken die ik [hier heb uitgelicht](https://github.com/theonejonahgold/functional-programming/wiki/Concept-🦧#gebruikte-variabelen).

![Datasets voordat ik ze heb verwerkt](docs/rdw_before.png)

> [Open de afbeelding](docs/rdw_before.png)

Zoals je ziet kan ik onderlinge verbinden maken tussen alle datasets. De bedoeling is dan ook dat ik alle data die te combineren valt combineer tot een structuur die ik kan gebruiken voor data-visualisaties.

## Verwerkte data-structuur

De data-structuur waarin ik de datasets wil omvormen is een array met daarin alle gebiedsbeheerders die parkeergebieden exploiteren in Amsterdam, opgemaakt in objecten. Elk object bevat een id, beschrijving, tariefdelen die de gebiedsbeheerder hanteert en de parkeergebieden die de beheerder exploiteert.

Elk tariefdeel is een object met een hoeveelheid in euro's, stapgrootte in minuten en een datum waarop het tarief is ingegaan en uitgegaan (als deze niet meer in gebruik is).

De parkeergebieden zijn objecten met een id, beschrijving, gebruiksdoel, een coördinaten-object, een array met veranderingen in het "24-uur uitrijden"-beleid van het gebied en openingstijden per dag opgedeeld in arrays die ook aangeven wanneer de openingstijden in en uit zijn gegaan. 

![Data-structuur waarin ik de data omvorm, zoals hiervoor beschreven](docs/rdw_after.png)

> [Open de afbeelding](docs/rdw_after.png)

## De data verwerken

Voordat ik begin met het daadwerkelijk verwerken van de data, maak ik een flow voor het verwerken van de data. Deze flow zal me een steuntje in de rug geven, zodat ik niet telkens hoef te nadenken welke stappen ik hoef te zetten, of in ieder geval de belangrijkste stappen.

![Flow van het verwerken van de RDW data](docs/rdw_flow.png)

> [Open de afbeelding](docs/rdw_flow.png)

De eerste paar stappen waren nog best simpel. Het verkrijgen en verwerken van de data die ik binnenkrijg van het RDW is zeker niet ingewikkeld. Het enige wat wel aan me begint te knagen is TypeScript. Ik krijg steeds meer onnodige errors, waardoor ik er meer tijd aan moet besteden wat zonde is van mijn tijd.

Wat ik ook begin door te krijgen is dat de manier waarop ik mijn functies nu schrijf, in de ES6 Arrow Function format, niet echt leesbaar is. Vooral met TypeScript. Daarom neem ik de tijd om alles over te zetten naar de traditionele function syntax. Mijn code wordt er[ een stuk schoner door](https://github.com/theonejonahgold/functional-programming/commit/08bb5f7474f5a4188e5163a707fa512623767223).

### TypeScript refactor naar JavaScript

Na de gehele maandagochtend van week 3 besteedt te hebben met het proberen te fixen van een TypeScript error, heb ik besloten om er een einde aan te maken en [alles over te zetten naar JavaScript](https://github.com/theonejonahgold/functional-programming/commit/461bc6e24b5bf4a1b9029e7a881339177289bce5). Het is het niet meer waard om TypeScript te gebruiken als het me zo erg tegenzit, dus het is terug naar het oude vertrouwde ECMAScript.

### Smooth sailing

Met een extra avondje om de verloren tijd in te halen, heb ik de RDW data verwerkt. De code hiervan kan je [hier](https://github.com/theonejonahgold/functional-programming/tree/0c808180f6af56d7483848d8f9de7724510417cf) vinden. Nadat ik alles in JS over had gezet, was het programmeren bijna moeiteloos. Het is jammer dat ik zoveel tijd ben kwijtgeraakt omdat ik TS gebruikte, maar ik ben blij dat ik hierachter ben gekomen.

### Incomplete data

Veel data is niet compleet, en dat heb ik eigenlijk gelaten zoals het is. De data zelf is verder erg schoon, en grotendeels consistent. Wanneer de data niet compleet is, laat ik dat zien door een onmogelijke waarde mee te geven, zoals Infinity voor de coördinaten van een parkeergebied en bepaalde string-waardes die expliciet vertellen dat een data-punt niet is ingevuld. Zo hoop ik het duidelijk te maken met D3 wanneer iets dus niet bestaat in een dataset.

Als allerlaatste heb ik het project omgezet zodat ik D3 kan gaan gebruiken in een HTML bestand, dus nu is het alleen nog het concept verder uitwerken en het in D3 zetten. Dit proces kan je [hier vinden](https://github.com/theonejonahgold/frontend-data/wiki/Datavisualisatie-maken).

### Toch niet zo smooth sailen

Ik merkte bij het maken van de data-visualisatie dat ik echt teveel data inlaadde en dat wel **heel** veel data incompleet is. Ik moet dus heel wat data-verwerking weghalen en minder data inladen. Het was een leuke oefening om de data verwerkt te krijgen, maar het is tijd om de data echt bruikbaar te maken voor de dataset.

De dataset mistte heel veel belangrijke informatie. De parking open dataset was bijvoorbeeld bijna helemaal leeg rondom Amsterdam. De capacity is ook nergens te bekennen. De OpeningHours blijken voornamelijk in de beschrijving verwerkt te zitten, waardoor ik iets moet verzinnen om de data daaruit te halen.

Ik ga alleen de data filteren op of het geldige locaties heeft of niet. Dit doe ik omdat ik in mijn applicatie de gebruiker de keuze wil geven om de parkeergebieden zonder openingstijden te laten zien op de grafiek of niet. Anders wordt het beeld te vertekend.

Hieronder vindt je de nieuwe diagrammen voor het verwerken van de data:

![Datasets voordat ik ze heb verwerkt](docs/rdw_before_v2.png)

> [Open de afbeelding](docs/rdw_before_v2.png)

![De verwerkte dataset](docs/rdw_after_v2.png)

> [Open de afbeelding](docs/rdw_after_v2.png)

![De flow die de data doorloopt om verwerkt te worden](docs/rdw_flow_v2.png)

> [Open de afbeelding](docs/rdw_flow_v2.png)

### Wat gebeurt er met de ongeldige data?

De data met niet-bestaande locaties wordt weggefilterd, voor de rest laat ik de data filteren met variabelen in de chart website.