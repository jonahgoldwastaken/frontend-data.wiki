# Concept

## Data-onderzoek

Met de support group zijn we gaan kijken naar wat er allemaal in de data zit. De datasets bevatten namelijk veel data, waar je veel verschillende invalshoeken uit kan halen. Mijn doel is om met dit onderzoek te gaan kijken naar wat echt interessant is om verder door te spitten en hopelijk een interessant verhaal uit te halen.

Waar ik me gelijk op stortte waren de tariefdelen. Tariefdelen zijn letterlijk delen van het tarief van een parkeergarage. Denk aan de prijsveranderingen wanneer je langer parkeert op de parkeerplaats. Met deze dataset kan je bijvoorbeeld heel goed inzien wat de prijsverschillen zijn in de verschillende gebieden in Nederland.

Deze dataset kan goed gekoppeld worden met andere datasets als: betaalmethodes, tijdvakken (dat zijn tijdvakken waarin bepaalde tarieven van toepassing zijn), specificaties parkeergebied (hoeveelheid plekken en oplaadpunten), locatie parkeergebied en gebiedsbeheerder. Deze datasets haken allemaal direct of indirect in op de tariefdelen. De betaalmethodes kunnen vertellen over bij welke prijs welke betaalmethodes gebruikt worden. De tijdvakken bieden heel veel context in wanneer bepaalde prijzen gehanteerd worden, de specificaties laten zien of de prijs een correlatie heeft met de hoeveelheid parkeerplekken, op bepaalde plaatsen kunnen hogere prijzen worden opgelegd en sommige gebiedsbeheerders kunnen hogere tarieven stellen dan anderen.

Ik denk dat het erg interessant is om op die tarieven in te gaan, maar er is ook interessante data over openingstijden te vinden. Misschien dat ik daar ook wat over kan vinden.

## Mogelijke invalshoeken

- Populariteit parkeerplekken m.b.t. tariefprijs en capaciteit.
- Rol oplaadpunten in tariefprijs.
- Waar zijn parkeerplaatsen het duurst?
- Hoeveel geld ben je kwijt voor parkeren in het centrumgebied, vergeleken met parkeren in de buurt van de ring?
- Hoe erg ondersteunen de parkeergarages de 24-uurs economie?

## Hoofdvraag

Hoe erg ondersteunen parkeergarages de 24-uurs economie in Amsterdam?

### Onderzoeksvragen

- Hoeveel parkeergarages zijn 24 uur open?
- Wat is de gemiddelde sluitingstijd van de parkeergarages?
- Veranderen parkeergarages hun prijzen 's nachts, en hoe?
- Bij hoeveel parkeergarages kan je 24 uur per dag uitrijden?
- Waar zitten de meeste garages die 24 uur toegankelijk zijn?

## Gebruikte datasets

- [Data laat zien of de uitgangen van de parkeergarages 24 uur toegankelijk zijn.](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-OPEN/figd-gux7)
- [Data die laat zien vanaf en tot welk uur de parkeergarage inrijdbaar is op welke dagen.](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-TOEGANG/edv8-qiyg)
- [Data die laat zien van hoe laat tot hoe laat de parkeergarages open zijn.](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-TOEGANG/edv8-qiyg)
- [Data die alle delen van een tarief per gebiedsbeheerder tonen.](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg)
- [Data die de gebieden een naam geeft](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED/adw6-9hsg)
- [Data die de gebiedsbeheerder-codes koppelt aan de naam van de gebiedsbeheerer](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIEDSBEHEERDER/2uc2-nnv3)
- [Geometriedata over de parkeerplaatsen, laat zien waar ze zich bevinden](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7)
- [Adresdata van de gebiedsbeheerders en in-uitgangen van parkeerplaatsen](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKEERADRES/ygq4-hh5q)

Wat ik eigenlijk nog wilde onderzoeken is waar de meeste faciliteiten in de stad liggen die profiteren van parkeergarages met 24 uur toegang en/of uitrijd-mogelijkheid. Dit kon ik niet zo een-twee in een formaat vinden die ik kan combineren met mijn huidige dataset.

## Feedback 28 oktober

Op 28 oktober heb ik feedback gekregen van een van mijn klasgenoten. Deze feedback een extra dataset die ik eventueel mee zou kunnen nemen. Ik ga deze dataset doorzoeken, en als het me bevalt zet ik hem onderaan de lijst hierboven.

De docenten hebben daarnaast ook een hele hoop algemene feedback gegeven. De punten de ze geven zijn niet allemaal toepasbaar voor mij, maar dit zijn de feedback punten die ik zeker meeneem in mijn proces:

- [ ] Duidelijk maken wat de variabelen zijn die ik ga gebruiken per deelvraag.
- [x] Data dat nog ontbreekt ook duidelijk aangeven.
- [x] Maak aannames op basis van de onderzoeksvragen.
- [ ] Leg de data uit die ik gebruik.
- [ ] Zet nog meer links in de README naar de wiki.
- [ ] Proces dataverwerking goed laten zien.
- [ ] Brainstorm nog verder uitwerken??? (Dit ga ik terugkoppelen met docent en vul ik later aan of haal ik weg).
- [ ] Stakeholders in de debriefing!!!
- [ ] JSON structuur laten zien -> Ga ik doen met diagrammen.

## Aannames onderzoeksvragen

- Er zijn veel parkeergarages waar je 24 uur per dag uit kan rijden, iets minder veel waar je 24 uur per dag in kan rijden.
- Ik denk dat de gemiddelde sluitingstijd van een parkeergarage zo'n 12 uur 's nachts zal zijn.
- Ik denk dat parkeergarages 's nachts niet hun tarieven veranderen.
- Ik denk dat je bij alle parkeergarages binnen de ring 24 uur per dag uit kan rijden.
- Rond de zuidas, en richting het IJ (Centraal Station).

## Gebruikte variabelen

**Hoeveel parkeergarages zijn 24 uur open?**:

- ExitPossibleAllDay van de dataset [Parking open](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-OPEN/figd-gux7). Getal die 1 is als je 24 uur per dag uit kan rijden, anders 0.
- AreaId, van dezelfde dataset en [Geometrie-data](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7), zodat ik deze data kan koppelen aan locaties.
-
