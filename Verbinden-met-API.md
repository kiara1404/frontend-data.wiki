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
### 

```js
// functie voor het filteren van de data
function filterData(dataArray, column){
    return dataArray.map(item => item[column])
};
```
Hier heb ik dus de column 'Betaalmogelijkheden' opgehaald. Alleen hier werd ik niet heel veel wijzer van omdat er erg veel verschillende data in stond. Ik heb een functie geschreven waaruit je het aantal verschillende unieke waardes terugkrijgt:

```javascript
// functie die zoekt naar unieke waardes in een array
function uniqueValues(dataArray){
   // een lege nieuwe array waarin de unieke waardes gestopt worden
    let uniqueArray = [];
   // 
    dataArray.map(item => {
        if (uniqueArray.indexOf(item) == -1) {
            uniqueArray.push(item);
        }
    })
return uniqueArray
}
```
Dit is de functie maar deze moet nog wel aangeroepen worden. Dat zie je al terug in de code hiervoor maar ik zal het nog een keer laten zien:

```javascript
// hier wordt de functie die naar unieke waardes zoekt aangeroepen en de unieke waardes komen in de console
        const uniquePaymentValues = uniqueValues(paymentMethodArray)
        console.log(uniquePaymentValues)
```

En deze staat binnen de scope van de getDataSet() functie.
Hierdoor ben ik erachter gekomen dat er 20 verschillende unieke waardes zijn. Deze moeten echter nog wel gecleand worden want er staat bijvoorbeeld ```coins``` en ```cash``` terwijl deze op hetzelfde neerkomen. 
Ook staat er ```creditcard``` en ```visa```.  

### Cleanen van alle data
Voor alle betaalmogelijkheden die hierboven uit zijn gekomen heb ik dezelfde soort functies geschreven als hieronder: 
```js
// returns Visa, Mastercard etc. als creditcard
export function cleanCreditcard(dataArray) {
    // lege array
    let cleanedCreditcardArray = [];
    //kijkt welke antwoorden visa bevat en vervangt dedze met creditcard
    dataArray.forEach(item => {
        if (item.includes('visa')) {
            item = 'creditcard';
            cleanedCreditcardArray.push(item);
        }
        //kijkt welke antwoorden mastercard bevat en vervangt deze met creditcard
        else if (item.includes('mastercard')) {
            item = 'creditcard';
            cleanedCreditcardArray.push(item);
        }
        //kijkt welke antwoorden diners club bevat en vervangt deze met creditcard
        else if (item.includes('diners club' && "diner's club")) {
            item = 'creditcard';
            cleanedCreditcardArray.push(item);
        }
        else if (item.includes('amex')) {
            item = 'creditcard';
            cleanedCreditcardArray.push(item);
        }
        // de rest van de gegevens moeten ook in de nieuwe array meegenomen worden.
        else {
            cleanedCreditcardArray.push(item)
        }
    })
    return cleanedCreditcardArray;
}
```

### Omzetten naar aantallen
Ik had alles erg mooi opgeschoond maar ik kon geen bar chart maken met allemaal losse waardes. Dit zorgde ervoor dat ik een manier moest vinden om de totale hoeveelheid per betaalmogelijkheid in een aparte array te zetten. 
//bron: https://stackoverflow.com/questions/5667888/counting-the-occurrences-frequency-of-array-elements
//functie om te de frequentie van waardes in een array te checken
export function countedValues(dataArray) {
    let t = dataArray.reduce(function (acc, curr) {
        return acc[curr] ? ++acc[curr] : acc[curr] = 1, acc
    }, {});

    return t
}


### Mergen van dataset

// ik wil dat 'naam' en 'aantal' als keys in een object gepusht worden  in de nieuwe array
export function mergeData(dataArray) {
    let p = []
    Object.keys(dataArray).forEach(function (key) {
        // console.log(key, dataArray[key]);
        p.push({ betaalmethode: key, hoeveelheid: dataArray[key] })
        // return p
    });

    return p
}