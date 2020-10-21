# Debriefing

## Korte samenvatting

De Volkskrant heeft ons gevraagd een dataset van het RDW over parkeerdata door te spitten, te kijken naar interessante observaties en daarvan een datavisualisatie te maken. De journalisten van de Volkskrant zouden daar dan eventueel een krantenartikel over kunnen schrijven, mits de datavisualisatie interessante ingevingen met zich meebrengt. Ik wil onderzoek gaan doen naar prijsverschillen tussen de parkeergelegenheden binnen en buiten de randstad, en wil daarbij locatie, tarieven per minuut, betaalmethodes van klanten en openingstijden betrekken om zo hopelijk een compleet en interessante visualisatie te kunnen maken.

## Opdrachtgever

De opdrachtgever is _De_ Volkskrant. De Volkskrant is een van de grootste kranten in Nederland. Met ruim 300.000 lezers, waarvan ongeveer 200.000 fysiek de krant op de deurmat krijgen, hebben ze een erg groot publiek. Ze noemen zichzelf een objectieve krant, en hebben sinds het begin van de coronacrisis een grote toename aan bezoekers aan hun website gezien. Die 300.000 lezers waren namelijk een half jaar geleden nog 250.000.

## Opdracht

De Volkskrant heeft een lijst met 37 datasets over parkeerdata in Nederland van het RDW gegeven om door te spitten en interessante observaties uit te halen. De taak dus om uit te zoeken welke datasets interessant lijken, die op te schonen en bruikbaar te maken voor een datavisualisatie. Dit ga ik doen met functional programming patterns die stuk voor stuk alle data klaarmaken voor gebruik.

## Oplevering

- Een product dat de data van het RDW opschoont, organiseert en daarmee dus bruikbaar maakt.
- Deze wiki, met de voortgang, gebruikte functional patterns, leermomenten, en andere zaken die hierbij passen.

## Onderzoek

Voordat ik de data op kan schonen, moet ik eerst kijken naar welke data beschikbaar is. De data omvat namelijk veel aspecten op het gebied van parkeren, van locaties van parkeerplaatsen tot welke betaalmethode is gebruikt om te betalen voor de parkeerplek. Er is ook veel informatie over de tarieven die worden gehanteerd, en dat lijkt mij zelf erg interessant.

### Onderzoeksvraag

Hoe groot is het verschil in prijstarief voor parkeergelegenheden binnen en buiten de randstad?

### Deelvragen

- Wat zijn de tarieven van alle parkeergelegenheden, per minuut?
- Zijn de gebruikte betaalmethodes op een manier te categoriseren met andere data, zoals exploitant, locatie en/of minuuttarief?
- Waar bevinden parkeergelegenheden zich in Nederland?
- Wanneer zijn de parkeergelegenheden open?
