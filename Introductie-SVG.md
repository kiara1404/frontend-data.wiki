### Wat is een SVG?
SVG staat voor **S**calable **V**ector **G**raphics. SVG definieert vector-based graphics in XML format. 
Om verder te kunnen begrijpen wat je met een SVG kan en wat het precies doet is het belangrijk om de nodige kennis van XML te hebben;

### Wat is XML?
XML staat voor Extensible Markup Language. Het wordt gebruikt voor overzetten, ophalen en het exporteren van data. Het is een standaard geworden voor het web. In het kort, het zorgt ervoor dat gestructureerde gegevens in de vorm van platte tekst weergeven kan worden. Met XML worden bijvoorbeeld  elektronische patiënten-dossier gebouwd.

### Eigen SVG schrijven
```html
 <svg width="100" height="100">
        <circle cx="50" cy="50" r="40" stroke="black" stroke-width="2px" fill="grey">
    </svg>
```
Je ziet hierboven verschillende `attributes`:
* cx en cy staan voor de x en y as voor het midden van de cirkel. Wanneer je dit niet meegeeft, staat deze standaard op (0,0)
* r staat voor radius
```html
    <svg width="200" height="200">
        <rect width="200" height="70"></rect>
    </svg>
```
Uit de twee voorbeelden zie je dat ik `circle` en `rect` gebruikt heb. Dit zijn al bestaande vormen die je kan gebruiken bij het maken van een SVG. Hieronder een lijstje van welke shapes er allemaal al zijn:
* Rectangle 
* Circle 
* Ellipse 
* Line 
* Polyline 
* Polygon 
* Path 


### Bronnen
https://www.w3schools.com/graphics/svg_intro.asp    

https://www.qlic.nl/kennisbank/xml/155/    