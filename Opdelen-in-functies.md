### Het opzetten van de schaalverdeling
```js
function setupScales(data) {
    xScale
        .domain([0, d3.max(data, xValue)])
        .range([innerWidth, 0]);

    yScale
        .domain(data.map(yValue))
        .range([innerHeight, 0])
        .padding(0.2);
}

```

### Het tekenen van de bars

```js
function drawBars(data) {
    const g = svg.append('g')
        .attr('transform',
            `translate(${margin.left}, ${margin.top})`
        );

    // maakt nog een keer nieuwe groep aan met line en text
    g.append('g').attr('class', 'axis').call((d3.axisLeft(xScale)).ticks(20));
    g.append('g').attr('class', 'axis').call(d3.axisBottom(yScale))
        .attr('transform', `translate(0,${innerHeight})`);

    g.selectAll('rect')
        .data(data)
        .enter()
        .append('rect') // maakt de bars aan
        .style('fill', "rgb(102, 102, 255)") // geeft een andere kleur aan de bars
        .attr('y', d => xScale(xValue(d)) - 100)
        // plaatsing in de grafiek (waar op de y-as)
        .attr('height', d => innerHeight - xScale(d.hoeveelheid))
        //   .attr('height', d => yScale(yValue(d))) // width van één bar
        .attr('width', yScale.bandwidth()) // height van één bar
        .attr('x', d => { return yScale(d.betaalmethode) })
        .attr('class', 'bar')
        .on('mousemove', function (event, d) {
            tooltip
                .style('display', 'inline-block')
                .style('left', event.pageX - 50 + 'px')
                .style('top', event.pageY - 120 + 'px')
                .html('<p> hoeveelheid:' + d.hoeveelheid + '</p>')
        })
        .on('mouseout', function (d) {
            console.log('out')
            tooltip.style('display', 'none')
        })
        .transition() // <---- Here is the transition
        .duration(1000) // 2 seconds
        .attr('y', d => xScale(xValue(d)))
        .delay(function (d, i) {
            return i * - 70
                ;
        })
        .attr('x', d => { return yScale(d.betaalmethode) })
        .ease(d3.easeExpIn);

}
```
### Aanroepen van de functies
Na al het cleanen van de data wordt die terug gestuurd en die data wordt meegestuurd om de bar chart te maken. Hieronder het specifieke stuk die dat doet
```js
        .then(data => {
            setupScales(data)
            drawBars(data)


        })
```