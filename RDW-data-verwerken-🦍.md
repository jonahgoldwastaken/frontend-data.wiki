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