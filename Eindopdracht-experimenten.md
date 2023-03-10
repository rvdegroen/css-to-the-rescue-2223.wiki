# Inhoud

- [Over deze pagina](#over-deze-pagina)
- [Over mijn eindopdracht](#over-mijn-eindopdracht)
- [Experiment 1: het gras](#experiment-1--het-gras)
- [Experiment 2: Kleuren](#experiment-2--kleuren)
- [Verder](#verder)

# Over deze pagina

Op deze pagina zal ik al mijn experimenten van het modulair bedieningspaneel (mijn huidige eindopdracht) toelichten.

# Over mijn eindopdracht

Voordat ik mijn experimenten ga toelichten, zal ik nog even laten zien wat ik in gedachten heb voor mijn eindopdracht:

Voor mijn eindopdracht wik ik een isometrisch veld maken met een huisje en boompjes, die geanimeerd worden. Alles dat klikbaar is, kan je lezen op de volgende afbeelding:

[[/images/house.png]]

# Experiment 1: het gras

Mijn eerste experiment was het maken van gras in week 3 (ik ben toen van opdracht veranderd). Al mijn gras experimenten kan je vinden in de experimenten map van de root folder van de repository, vervolgens ga je naar de "grass" map.

[[/images/grass-experiment1.png]]

Voor het maken van gras heb ik 4 experimentjes gedaan. Ik zal alles toelichten in de volgorde hoe ik te werk ben gegaan.

## Experiment 1.1

Voor het eerste experiment wilde ik hetzelfde doen als wat ik bij de workshop "vormpjes maken" heb geleerd, dus: voor elke "muur" heb ik een element nodig, daarom heen een container en vervolgens positioneer ik deze. Het is mij toen gelukt om mijn eigen gras te maken.

Daarna wilde ik de muren van mijn huisje erop bouwen, alleen lukte dit mij niet. De muur van het huisje bleef onder het gras en ik wist niet waarom. Ik heb o.a. `z-index` gebruikt, geprobeerd om de volgorde van mijn `html` aan te passen, ik heb ook geprobeerd om de volgorde van mijn `css` aan te passen, maar dit hielp allemaal niet. Ik had vrijdag het feedback gesprek, dus wilde ik voor dit gesprek alternatieven zoeken om het gras anders te maken.

Bij experiment 4 kan je lezen hoe ik experiment 1 uiteindelijk heb kunnen "fixen".

Map van de repository waar dit experiment zich in bevindt:

[[/images/grass-experiment2.png]]

Screenshot van het resultaat:

[[/images/grass-experiment6.png]]

## Experiment 1.2

Het doel van dit experiment was om te zoeken naar een alternatief voor het maken van mijn grasveld. Ik heb van Sanne de tip gekregen om te kijken naar Jhey Tompkins en de volgende tutorial te volgen: https://www.youtube.com/watch?v=63ZFh6T_iXc. Op basis van deze tutorial heb ik experiment 2 gemaakt.

Ik vond deze manier heel interessant en handig, omdat je alleen maar de height en de width hoeft te veranderen en je hebt al een blokje die je kan gebruiken. Verder vond ik deze methode iets te ingewikkeld, omdat ik niet altijd de code begreep. Het was best wel ingewikkeld, maar wel te volgen. Om deze reden had deze methode niet helemaal mijn voorkeur, maar deze manier is zeker een optie die ik zou kunnen gebruiken, mits ik het helemaal snap.

Map van de repository waar dit experiment zich in bevindt:

[[/images/grass-experiment5.png]]

Screenshot van het resultaat:

[[/images/grass-experiment9.png]]

## Experiment 1.3

Voor dit experiment heb ik de volgende codepen als inspiratie gebruikt: https://codepen.io/littleginger/pen/avWEGN?editors=1100. Ik zag dat deze persoon geen ` transform-style: preserve-3d` heeft gebruikt en maar 1 element met een `:before` en `:after`.

Ik heb hier mijn eigen grasje van gemaakt. Ik vond dit een interessante manier om een soort van isometrisch veld te maken. Ik vind het wel iets te schuins staan, maar het idee om een `:before` en een `:after` te gebruiken, vond ik handig, want dan hoef je minder `html` elementen te gebruiken. Ik denk dat mocht er iets mis gaan met mijn opdracht en het lukt mij niet helemaal, dan zal deze manier zeker mijn voorkeur hebben.

Ik vind het veld wat minder mooi, vandaar dat deze manier momenteel niet mijn voorkeur heeft.

Map van de repository waar dit experiment zich in bevindt:

[[/images/grass-experiment4.png]]

Screenshot van het resultaat:

[[/images/grass-experiment8.png]]

## Experiment 1.4

Voor dit laatse experiment heb ik geprobeerd om mijn eerste experiment te fixen. Ik heb dit gefixed door het volgende uit de main to "commenten", waardoor de roze muur nu wel boven het gras uit komt:

```

 aspect-ratio: 1;
  transform-style: preserve-3d;

```

Map van de repository waar dit experiment zich in bevindt:

[[/images/grass-experiment3.png]]

Screenshot van het resultaat:

[[/images/grass-experiment7.png]]

Uiteindelijk is dit het experiment waarop ik verder ben gaan bouwen.

# Experiment 2: Kleuren

Tijdens het bouwen van mijn huisje, vond ik de kleuren steeds minder worden en wilde ik deze veranderen. Ik heb toen eerst in Figma verschillende kleuren geprobeerd om te kijken welke ik het leukst vond.

[[/images/kleuren-huis.png]]

Versie 1 is hoe ik eerst de kleuren had bedacht, alleen vond ik deze kleuren niet zo mooi op mijn laptop (wel op mijn computer thuis).

Voor versie 2 wilde ik kijken hoe een donker dak zou staan met een wit-achtig huis. Ik wilde niet helemaal wit gebruiken, omdat een wit huis in de zon, vaak nog een bepaalde gloed heeft. Ik heb hier een paarse gloed gebruikt wat ik opzich wel leuk vond staan.

Voor versie 3 wilde ik het roze huisje niet loslaten en heb ik een andere roze kleur gebruikt met een donker dak, alleen vond ik de roze kleur niks.

Uiteindelijk heb ik voor versie 2 gekozen, vanwege alle genoemde redenen.

# Verder

Ik heb meerdere kleine experimenten gedaan, die eigenlijk te veel zijn om dit allemaal uit te leggen. Ik heb daarom besloten om verder te verwijzen naar de eindopdracht pagina, waarin ik verder alles uitleg.
