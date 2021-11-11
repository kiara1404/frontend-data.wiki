Ik heb met behulp van een [filmpje](https://www.youtube.com/watch?v=NlBt-7PuaLk&t=320s) van Curran Kelleher, mijn eerste bar-chart gemaakt. Het enige probleem was dat hij in het filmpje gebruik maakte van VizHub.com. Dit zorgde ervoor dat ik niet direct alles werkend kreeg lokaal in vsCode.
Ik wist dat hij gebruik maakte van rollup en had dit ook geïnstalleerd. Vervolgens had ik hetgene wat Curran in zijn config file had staan , gekopieerd.
```
npm i rollup/plugin-buble
```

#### config file

```js
const buble = require('@rollup/plugin-buble');

export default {
    input: 'index.js',
    external: ["d3", "d3-array", "d3-axis", "d3-brush", "d3-chord", "d3-collection", "d3-color", "d3-contour", "d3-dispatch", "d3-drag", "d3-dsv", "d3-ease", "d3-fetch", "d3-force", "d3-format", "d3-geo", "d3-hierarchy", "d3-interpolate", "d3-path", "d3-polygon", "d3-quadtree", "d3-random", "d3-scale", "d3-scale-chromatic", "d3-selection", "d3-shape", "d3-tile", "d3-time", "d3-time-format", "d3-timer", "d3-transition", "d3-voronoi", "d3-zoom", "react", "react-dom", "react-dropdown-browser", "react-dropdown", "three", "vega", "vega-embed", "vega-lite", "vega-lite-api", "vega-tooltip", "vega-themes", "vizhub-vega-lite-config", "semiotic", "viz.js"],
    output: {
        file: 'bundle.js',
        format: 'iife',
        sourcemap: true,
        globals: { "d3": "d3", "d3-array": "d3", "d3-axis": "d3", "d3-brush": "d3", "d3-chord": "d3", "d3-collection": "d3", "d3-color": "d3", "d3-contour": "d3", "d3-dispatch": "d3", "d3-drag": "d3", "d3-dsv": "d3", "d3-ease": "d3", "d3-fetch": "d3", "d3-force": "d3", "d3-format": "d3", "d3-geo": "d3", "d3-hierarchy": "d3", "d3-interpolate": "d3", "d3-path": "d3", "d3-polygon": "d3", "d3-quadtree": "d3", "d3-random": "d3", "d3-scale": "d3", "d3-scale-chromatic": "d3", "d3-selection": "d3", "d3-shape": "d3", "d3-tile": "d3", "d3-time": "d3", "d3-time-format": "d3", "d3-timer": "d3", "d3-transition": "d3", "d3-voronoi": "d3", "d3-zoom": "d3", "react": "React", "react-dom": "ReactDOM", "react-dropdown-browser": "ReactDropdown", "react-dropdown": "ReactDropdown", "three": "THREE", "vega": "vega", "vega-embed": "vegaEmbed", "vega-lite": "vegaLite", "vega-lite-api": "vl", "vega-tooltip": "vegaTooltip", "vega-themes": "vegaThemes", "vizhub-vega-lite-config": "vizhubVegaLiteConfig", "semiotic": "Semiotic", "viz.js": "Viz" }
    },
    plugins: [buble()]
};
```
Ik wist eigenlijk niet zo goed wat rollup precies deed, het enige wat ik weet is dat er een bundle.js wordt aangemaakt die je aanroept in je htlml volgens een `script` tag. Elke keer dat ik een aanpassing deed in mijn code moest ik onderstaande command invoeren zodat de `bundle.js` aangepast werd naar de meest recente versie in mijn code.
```
npm run build
```
Hierna kreeg ik nog steeds geen data in mijn browser. Toen kwam ik een comment op zijn video tegen, die tegen hetzelfde probleem aanliep. Curran had hierop gereageerd dat dit klopte, omdat de data alleen getoond kon worden wanneer er met een live server gewerkt werd. Hierdoor heb ik 
```
npm i http-server
```

Ik heb daarna ervoor gezord dat de server aanroepen en rollup samen in één command aan te roepen waren met `npm run build`

```json
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "rollup -c && http-server"
  },
```
### Debuggen
Na al dit werk om de chart lokaal te kunnen laten zien, werkte het nog steeds niet. Ik heb toen de volgende dag hulp gevraagd aan [Nathan](https://github.com/bommezijn). Samen hebben we wel bijna twee uur lang zitten debuggen. Uiteindelijk kwamen we erachter dat ik geen width en height had meegegeven in mijn SVG in HTML. dit zorgde ervoor dat de grafiek heel gek weergegeven werd. 

```js
const svg = select('svg')

const width = +svg.attr('width');
const height = +svg.attr('height');

```
Omdat de width en de height later hergebruikt werden in andere functies, kon je deze ook niet direct aanpassen naar de code hieronder. Dit werkte dus niet.
```js
const width = +svg.attr('width', 500);
const height = +svg.attr('height', 600);
```

### Goede code met comments
```js
import { select, csv, scaleLinear, max, scaleBand, axisLeft, axisBottom, extent } from 'd3';

// maak SVG aan
const svg = select('body').append('svg');

// Geef een width en een height mee aan de SVG
svg
    .attr('width', 900)
    .attr('height', 600)

// sla de width en height op in een variabelen
const width = svg.attr('width');
const height = svg.attr('height');

const render = data => {
    const xValue = d => d.population;
    const yValue = d => d.country;

    // geef margins mee zodat de chart mooi gecentreerd is
    const margin = { top: 20, right: 20, bottom: 20, left: 100 };
    const innerWidth = width - margin.left - margin.right;
    console.log(innerWidth)
    const innerHeight = height - margin.top - margin.bottom;

// bepaald de grootte van de x-as en de stappen ertussen
    const xScale = scaleLinear()
        .domain([0, max(data, xValue)]) 
        .range([0, innerWidth]);

// scaleband bepaald de breedte van de bars
    const yScale = scaleBand()
        .domain(data.map(yValue))
        .range([0, innerHeight])
        .padding(0.2);

    // maakt een nieuwe groep aan
    const g = svg.append('g')
        .attr('transform',
            `translate(${margin.left}, ${margin.top})`
        );

    // maakt nog een keer nieuwe groep aan met line en text
    g.append('g').call(axisLeft(yScale));
    g.append('g').call(axisBottom(xScale))
        .attr('transform', `translate(0,${innerHeight})`);

    g.selectAll('rect').data(data)
        .enter().append('rect') // maakt de bars aan
        .style('fill', "rgb(102, 102, 255)") // geeft een andere kleur aan de bars
        .attr('y', d => yScale(yValue(d))) // plaatsing in de grafiek (waar op de y-as)
        .attr('width', d => xScale(xValue(d))) // width van één bar
        .attr('height', yScale.bandwidth()); // height van één bar


};

csv('data.csv').then(data => {
    data.forEach(d => {
        d.population = +d.population * 1000; // maakt een nummerieke waarde van population, werd als string ingeladen
    });
    render(data);
});
```
![bar chart](https://github.com/kiara1404/frontend-data/blob/main/wiki/Screenshot%202021-11-11%20at%2012.28.04.png)

#### Bronnen
Curran Kelleher. (2018, 30 augustus). Making a Bar Chart with D3.js and SVG [Reloaded] [Video]. YouTube. https://www.youtube.com/watch?v=NlBt-7PuaLk&t=320sD. (z.d.).      

Better Documentation for use of exported files · Issue #173 · datavis-tech/vizhub-issue-tracker. GitHub. Geraadpleegd op 11 november 2021, van https://github.com/datavis-tech/vizhub-issue-tracker/issues/173