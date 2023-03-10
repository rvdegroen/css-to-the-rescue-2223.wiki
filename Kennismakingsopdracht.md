# Inhoud

- [Inhoud](#inhoud)
- [Over deze opdracht](#over-deze-opdracht)
- [Wat is :has?](#wat-is--has-)
- [Ideeën voor deze opdracht](#idee-n-voor-deze-opdracht)
- [De uitwerking van de opdracht](#de-uitwerking-van-de-opdracht)
- [Wat ging goed?](#wat-ging-goed-)
- [Wat ging minder goed?](#wat-ging-minder-goed-)
- [Eindreflectie van deze opdracht](#eindreflectie-van-deze-opdracht)

# Over deze opdracht

Bij deze opdracht is de klas verdeeld in groepjes, afhankelijk van welke broche of button je hebt gepakt uit het hoedje van Vasilis. Ik zat samen in het groepje met Whitney, Laurens en Nina.

Elk groepje heeft een CSS onderwerp toegewezen gekregen. Ons groepje heeft het onderwerp `:has` toegewezen gekregen. Je mag hier van alles mee maken of bedenken, maar je mag geen Javascript gebruiken. Het doel is om kennis te maken met je onderwerp. De volgende dag gaan we deze opdracht presenteren.

# Wat is :has?

De `:has` selector kan bijvoorbeeld kijken of een element in een andere element zit en al deze elementen selecteren.

De `:has` selector kan ook kijken of een bepaalde input valid of selected is.

# Ideeën voor deze opdracht

Voor deze opdracht heb ik verschillende ideeën gehad:

1. Iets maken met een form: een soort quiz over mezelf om mensen kennis met mij te laten maken. Als het antwoord valid is, dan wordt de tekst kleur groen.

2. Een form, waarbij je verschillende keuzes hebt voor een "environemnt" (denk aan forest, space etc.). Als je erop 1 klikt, dan veranderd de achtergrond in illustraties die iets te maken hebben met je selectie (bij forest krijg je bijvoorbeeld afbeeldingen van bomen te zien).

3. Bepaalde secties van de pagina dezelfde styling geven.

4. Accesibility toepassen, door alle linkjes (`<a><a/>`) met een afbeelding een alt. text te geven.

5. Soort memory kaartjes laten zien met weetjes over mezelf. Als je erover hovert dan flipt de kaart met het weetje over mezelf en veranderd de achtergrondkleur in mijn lievelingskleur.

6. Form met light mode of dark mode.

## Mijn keuze

Ik heb uiteindelijk gekozen voor een combinatie van mijn eerste en vijfde idee. Ik wil dus kaartjes maken met weetjes over mezelf op de achterkant. Vervolgens wil ik een form laten zien met een quiz over mezelf, waarin mensen dus kunnen testen of ze iets van de kaartjes zijn opgestoken.

Als ik nog tijd over heb wil ik misschien nog een dark mode maken (idee 6).

# De uitwerking van de opdracht

[Hier kan je mijn gedployde link vinden voor deze opdracht](https://css-experiment.vercel.app/) en hieronder kan je screenshots vinden van de uitwerking (het is ook responsive):

1. Ik ben allereerst gaan werken aan de kaartjes. Dit heeft verder niks met `:has` te maken, maar vond ik wel cool om te weten hoe je dit moest maken.

[[/images/exp1.png]]

2. Vervolgens heb ik mijn form gemaakt. In het begin wilde ik `:has` gebruiken om te kijken of het antwoord klopt, maar dat kan niet met deze selector, omdat de pagina niet wordt geüpdate, wanneer je een input intypt. Ik heb dit opgelost door een pattern met regex te gebruiken.

[[/images/exp2.png]]

3. Ik wilde als laatst een dark-mode toevoegen, als ik hier tijd voor had. Ik heb hier uiteindelijk onvoldoende tijd voor gekregen en heb ik in plaats van een dark-mode, een dikke vette zwarte broder om mijn html gedaan als je op de checkbox drukt.

[[/images/exp3.png]]

# Wat ging goed?

Een aantal dingen gingen goed tijdens dit experiment in relatie tot `:has`:

1. De eerste section in de body selecteren met `:has`.
2. De tweede sectie selecteren die een p bevat met `:has`.
3. Een checkbox checken of deze geselecteerd is met `:has`.

# Wat ging minder goed?

Een aantal dingen gingen ook minder goed tijdens dit experiment in relatie tot `:has`.

1. Proberen om de value van de input te checken bij een form met `:has`.
2. Een "actual" dark-mode maken met `:has` i.v.m. geen genoeg tijd.

# Eindreflectie van deze opdracht

Ik vond deze opdracht in het begin lastig, omdat ik niet wist wat ik met `:has` moest maken. Toen heb ik dus `:has` moeten opzoeken en ben ik tijdens het zoeken op ideeën gekomen, waardoor het interessanter werd. Paar dingen gingen niet zo goed, zoals ik hierboven heb geschreven. Ik heb er toen te veel tijd aan besteed aan iets dat eigenlijk helemaal niet werkt, maar daar leer je ook wel van. Ik heb hiervoor nooit van `:has` gehoord, dus ik vond deze opdracht wel leerzaam.
