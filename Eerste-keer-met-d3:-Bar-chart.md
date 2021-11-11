Ik heb met behulp van een [filmpje](https://www.youtube.com/watch?v=NlBt-7PuaLk&t=320s) van Curran Kelleher, mijn eerste bar-chart gemaakt. Het enige probleem was dat hij in het filmpje gebruik maakte van VizHub.com. Dit zorgde ervoor dat ik niet direct alles werkend kreeg lokaal in vsCode.
Ik wist dat hij gebruik maakte van rollup en had dit ook geïnstalleerd. Vervolgens had ik hetgene wat Curran in zijn config file had staan , gekopieerd.
```
npm i rollup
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