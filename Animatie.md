# Inhoud

# Over deze pagina

Deze pagina is alles wat we hebben besproken tijdens de animation workshop, gegeven door Sanne.

# Handige linkjes

Om te weten hoe een pad werkt, kunnen we de volgende link gebruiken:

- Path segments: https://mavo.io/demos/svgpath/

Om te weten hoe de animation curves lopen op een visuele manier:

- - matthewlein.com/tools/ceasar

# Chaining

Chaining is dat de ene animatie na de andere animatie komt.
Animation 2 is een soort van chain, maar dit is eigenlijk 2 animaties tegelijk.
Animation 3 is dit wel.

## Animation 1: veranderen van kleur

Je hebt ook altijd nodig:

animation-name: kleur
animation-duration:2s;
animation-iteration-count:infinite; (repeating)
animation-direction: alternate; (gaat ie niet gelijk naar rood of blauw)
animation-play=state:paused; (gepauzeerd tijdelijk)

```

div:hover {
    animation-play-state: running

}

@keyframes kleur {
    0% {
        background-color: red;
    }

    100% {
        background-color: blue;
    }
}

```

## Animation 2 draaien en kleur veranderen

Je hebt ook altijd nodig:

div {
animation-name: kleur, draai.
animation-duration:2sm 5s;
animation-iteration-count:infinite; (repeating)
animation-direction: alternate, normal; (gaat ie niet gelijk naar rood of blauw)(draaien)
animation-play=state:paused; (gepauzeerd tijdelijk)
animation-timing-function: linear; (normaal altijd op ease, waardoor ie niet linear door draait)(kan ook cubic-bezier(coords), als dit min is, dan gaat het eerst stukje naar achter, dan vooruit, anticipation in de echte wereld werkt ook zo)
}

```

div:hover {
    animation-play-state: running

}

@keyframes kleur {
    0% {
        background-color: red;
    }

    100% {
        background-color: blue;
    }
}

@ keyframes draai {
    0% {
        transform:rotate(0turn)
    }
    100% {
        transoform:rotate(1turn)
    }
}

```

## Animation 3

Je kan niet 2x een transform property gebruiken. Anders pakt ie de laatste.

```

div:hover {
    animation-play-state: running;

}

@keyframes kleur {
    0% {
        background-color: red;
    }

    100% {
        background-color: blue;
    }
}

@ keyframes draai {
    0% {
        transform:rotate(0turn) translateY(0)
    }
    100% {
        transoform:rotate(1turn) translateY(-200%)
    }
    /* volgorde doet ertoe */
}

```

Met nog een keyframe toevoegen, kan je bepalen dat op 50% van de keyframes, dat ie eerst omhoog gaat en dan pas gaat draaien.

## Nesting

Met het nesten van divjes kan je beter een wrapper eromheen doen voor meer controle, dus dan kan je de buitste divje omhoog animeren.
