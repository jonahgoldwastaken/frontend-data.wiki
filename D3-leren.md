# D3 Leren

## Wat is D3?

[D3](https://d3js.org) is een JavaScript library die je de mogelijkheid geeft om op basis van data documenten aan te passen. Ik heb het nog nooit zelf gebruikt, en ben erg benieuwd wat je er allemaal mee kan. 

## De wonderlijke video's van Curran

Om te beginnen heb ik een van de vele video's van [Curran](https://www.youtube.com/user/currankelleher) gekeken. Hij is een ware D3 guru, en legt in zijn [2018 course](https://www.youtube.com/watch?v=4e3NF8ez95w&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi) uit hoe je van iemand die nog nooit met JS heeft gewerkt een D3 guru wordt, net zoals hem. Ik vind zijn video's echter vrij traag, dus ben na het maken van mijn eigen [D3 Face](https://vizhub.com/theonejonahgold/73220e82cdf2467ab9b0955fda43eb30) aan de slag gegaan met het implementeren van D3 zoals ik het wil gebruiken.

## De wijzerplaat maken.

Aan de hand van mijn schetsen wilde ik alvast beginnen met het maken van een wijzerplaat. Deze wijzerplaat bestaat uit 1 lijnen, met aan het einde van elke lijn een uur. De uren moeten uiteindelijk dynamisch in te stellen zijn, maar voor nu houden we het nog even statisch.

De SVG lines opstellen is nog niet zo heel erg ingewikkeld. Een belangrijke les uit de video van Curran is dat je je code niet moet herhalen, maar leesbaar moet houden, dus ik heb gelijk de berekeningen die vaker voorkomen weggeschreven in een function die ik ook kan aanroepen in andere functies. Nu kan ik dus bijvoorbeeld de uren ook heel makkelijk op plek zijn waar ik ze wil hebben met dezelfde berekeningen.

Over de uren gesproken, dat was nog wel een klein dingetje. Toen ik de teksten er voor het eerst in zetten, wist ik helemaal niet hoe je de tekst kon uitlijnen. Het blijkt namelijk dat je niet met dezelfde CSS attributes dit doet in SVG. Na wat rond gegoogled te hebben kwam op op [text-anchor](http://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/text-anchor) en [alignment-basline](http://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/alignment-baseline). Hiermee kan je de tekst horizontaal en verticaal uitlijnen, en het dus binnen de buitenrand van de SVG houden, mocht je het er recht tegenaan zetten.