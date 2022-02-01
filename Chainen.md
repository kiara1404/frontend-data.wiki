### Chainen van alle opschoon functies

Onderstaande functie werd op deze manier geschreven omdat ik de data wilde updaten in de bar chart en al zoveel data opgeschoond had. Dit was de snelste en makkelijkste manier. 

```js
// Vincent heeft mij geholpen met functie x
function x(areacode) {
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

        .then(data => {
            setupScales(data)
            drawBars(data)


        })
}
x('');

```