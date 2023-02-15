# Inhoud

# Handige linkjes

- smashingmagazine.com

# Notes dump / losse notes

color spaces: hoeveel kleuren een bepaalde scherm of systeem aan kan.

Verschillende color spaces:

- hsl (voor schermen)
- srgb
- rgb (voor papier)
- adobe colors (in adobe kan je dat instellen op srgb)
- p3 (safari ondersteunt)

je kan checken op: www.css.land./lch

altijd:

- lch waarde EN rgb waarde

# Color functions

1. stel je wilt papaya whip en hot pink wilt mixen? Css kan dit voor je doen:

- kan met color-mix function

```

color-mix( [set resulting color space in hsl/rgb], [base color] [percentage] , [into blend color] )

// blend color is hoeveel percentage van 1 kleur in de andere kleur zit


```

# Color contrast

1. Met color contrast kan je checken of de contrast hoog genoeg is

```
// je geeft zelf de kleuren mee, waaruit ie kan kiezen, dat is voor de vs

color-contrast([based on this color] vs , [this color])

```
