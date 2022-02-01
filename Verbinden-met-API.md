Na lang te twijfelen heb ik ervoor gekozen om verder te gaan met de code die ik vorig jaar al had geschreven. Toen heb ik RDW API opgehaald en gekeken naar de set `betaalmogelijkheden`. Ik vond het interessant en wilde kijken wat de meest gebruikte methodes waren in Nederland. Ik heb zeker ook nog wel aanpassingen en toevoegingen moeten doen.

### Functie om dataset te kunnen ophalen
```javascript
// onderstaande code is gemaakt met behulp van Nathan Bommezijn

// Fetching data van RDW
//link naar de datasets
const endpoints = [
    'https://opendata.rdw.nl/resource/r3rs-ibz5.json',
    'https://opendata.rdw.nl/resource/2uc2-nnv3.json',

];
let selectedColumn = 'paymentmethod';

export async function getDataSet(url) {

    try {
        const data = d3.json(url);
        console.log(data)
        return await data

    } catch (err) {
        console.log(err)

    }

}


```
