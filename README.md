# Type mee met SVG

Een workshop voor frontendstudenten. Samen typen we stap voor stap een digitale kerstkaart in SVG, met niets anders dan een HTML-bestand en een browser. Op de kaart staan een zon, kerstballen, bergen, een boom en een kerstwens. De presentatie is gemaakt met [jPress](https://github.com/ju5tu5/jPress).

Open `index.html` in een browser. De code op de slides is aan te passen en het resultaat verandert direct mee. Na herladen staat alles weer zoals het was.

## Meedoen

Studenten maken een nieuw bestand `kerstkaart.html` en nemen de begincode van slide 3 over. Bij elke stap typen ze de nieuwe code erbij. Wie vastloopt, vindt de complete code op de slide "De hele kaart".

## Programma

| Onderdeel  | Wat we doen                                       | Techniek                                  | Minuten |
| ---------- | ------------------------------------------------- | ----------------------------------------- | ------: |
| Intro      | De kaart bekijken en het HTML-bestand klaarzetten | `fill`, `stroke` en `stroke-width` in CSS |       4 |
| Stap 1     | Zon, kerstballen en een kader met ronde hoekjes   | `circle`, `line`, `rect` en `rx`          |       8 |
| Stap 2     | De hele kaart in beeld brengen                    | `viewBox`                                 |       5 |
| Stap 3     | Twee bergen                                       | `polygon`                                 |       4 |
| Stap 4     | Een boom                                          | `path` met `M`, `L` en `V`                |       6 |
| Stap 5     | Streepjes op de berg en stipjes in de zon         | `pattern` in `defs`                       |       7 |
| Stap 6     | Een kerstwens                                     | `text`                                    |       3 |
| Afsluiting | De hele kaart en ideeën om verder te gaan         |                                           |       2 |

Dat is 39 minuten. In een workshop van drie kwartier blijven er dus 6 over voor vragen en typefouten.

Wie sneller klaar is, kan verder met de kerstbonus: een cadeau met een strikje, getekend met kromme lijnen (`C` in een `path`).

## Na de workshop

De laatste twee slides zijn om zelf mee verder te gaan:

- **Maak er jouw eigen kaart van:** ideeën om mee te beginnen, zoals een piek op de boom, en uitdagingen, zoals sneeuw, animatie en een dark mode.
- **Verder lezen in de kerstvakantie:** uitleg per onderdeel op MDN en een paar tutorials en artikelen, allemaal in het Engels.

## Licence

[GPL-3.0](LICENSE). The libraries in `assets/vendor` have their own, permissive licences (mostly MIT). Keep [`LICENSES.txt`](assets/vendor/LICENSES.txt) with them when you share a presentation.
