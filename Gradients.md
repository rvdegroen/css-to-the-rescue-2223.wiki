# Inhoud

# Over deze workshop

In deze workshop hebben wij het gehad over verschillende gradients. In totaal zijn er 6, maar er zijn 3 belangrijke, waar ik het over ga hebben en waar wij ht over hebben gehad.

# Gradients

## Basis code

De basis code die wij steeds hebben gebruikt is als volgt (voor het positioneren van een kubus in het midden van de pagina):

```

body {
	min-height:100dvh;
	margin:0;

	display:grid;
	place-content:center;
}

div {
	width:80vmin;
	aspect-ratio:2;

	background-color:silver;

```

Voor elke gradient hebben wij de basis code bovenaan de CSS staan. Dit vormt de basis voor de rest.

## Linear gradient

Bij een linear gradient kan je de volgende dingen doen:

- Maken van een gradient
- Twee kleuren strak op elkaar laten staan
- Strak op elkaar overlopen qua kleur

## Radial gradient

Bij een radial gradient kan je de volgende dingen doen:

- Boogjes maken

## Conic gradient

# Reflectie

Ik vond de workshop over de gradients interessant en ik heb nieuwe dingen gezien, waarvan ik niet eens wist dat dit kon met gradients.

# Dump

basic:

body {
min-height: 100%;
margin:0;
display:grid;
place-content:center;
}

div {
width:10em;
aspect-ratio:1;
background:red;
}

1. linear gradient

2. radial gradient

background-image:
radial-gradient(
/_ eerst eitje, als je zegt circle, dan wordt ie circle _/
cirle,
cirle at 25% 25%,
deeppink 50%,
dodgerblue 0)

3. conic-gradient:

background-image:

conic-gradient(
// middle punt:
at 25% 25%,
// from is interessant standaard 0 deg, of vanaf 30 deg beginnen:
from 30deg at 25% 6em,
// ruitjes
from 45deg at 50% 50%,

     deeppink 25%,
     dodgerblue 0 50%,
     deeppink 0 75%,
     dodgerblue 0

)

voor schaakboord:
background-size: 2em 2em;

je lijntjes kunnen soms niet anti-aliasing ? > kan je met procentjes eraf en erbij op doen.
met cal kan dit ook:

- NACHT GRADIENT

background-image:
linear-gradient:

---

- section voor de helemaal eromheen
  , 3 divjes voor de verschillende muren

section {
position: relative;
width: 20em;
aspect-ratio:1;

    background-color:silver;
    display:grid;
    // in het midden van het veld
    place-content:center;
    // zet items in midden van een celletje
    place-items:center;

}

div {
position: absolute;
widht: 4em;
aspect-ratio:1;
bg-color:red;
}

------ isometrisch

https://statics.teams.cdn.office.net/evergreen-assets/safelinks/1/atp-safelinks.html

- links
- wahtever tompkins
- bekijken: https://www.youtube.com/watch?v=63ZFh6T_iXc
- transformy: 45 deg of x? voor de section
- 3 divs, voor verschillende walls
- 16/2
- 130, 45 deg over de x, 90 deg over de y

--
svg filters:

-
