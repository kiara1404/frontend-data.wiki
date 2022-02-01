```js
// https://medium.com/codecakes/handling-radio-buttons-in-d3-js-9c6245c6157
function toggleData(selection) {
    let dataset;
    d3.selectAll('g').remove()
    if (selection == 'nederland') {
        dataset = x('')

    } else if (selection == 'amsterdam') {
        dataset = x('363')
    }
}

const input = d3.selectAll("input[name='data']")
    .on('change', function (d) {
        const selection = this.value;
        console.log('change to', selection)
        toggleData(selection)
    })




```