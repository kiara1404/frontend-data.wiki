Om na het oefenen met het fimpje van Curran, een eigen graph te maken was erg lastig. Ik heb in eerste instantie gewoon geprobeerd mijn eigen data in te laden en het voorbeeld dat ik had gemaakt, zo te laten als dat het was. Dit werkte natuurlijk niet.

Ik moest dus verschillende dingen aanpassen: 

#### SVG moest vooral langer worden, anders kon de chart niet helemaal goed getekend worden.

```js
svg
    .attr('width', 900)
    .attr('height', 820)
```

#### Ticks aanpassen
```js
    g.append('g').attr('class', 'axis').call((d3.axisLeft(xScale)).ticks(20));
    g.append('g').attr('class', 'axis').call(d3.axisBottom(yScale))
        .attr('transform', `translate(0, ${innerHeight})`);
// door ${innerHeight} hier te gebruiken, zorgt ervoor dat de x-as aan de onderkant getekend word.
```

### render() 
Ik had in eerste instantie alles van d3 in de render functie gezet. Dit zag er zo uit:
```js
    getDataSet(endpoints[0])
        .then((data) => {
            if (areacode) { data = data.filter(stad => stad.areamanagerid == areacode) }

            console.log(data)

            data = filterData(data, selectedColumn)
            data = allDataToLowerCase(data)
            data = cleanCreditcard(data)
            data = cleanPin(data)
            data = cleanCash(data)
            data = cleanChip(data)
            data = cleanEverythingElse(data)
            data = countedValues(data)
            data = mergeData(data)

            return data

        })

        .then(data => render(... hier kwam alles van d3)


        })
```