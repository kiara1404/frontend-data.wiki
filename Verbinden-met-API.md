```javascript 
// Fetching data van DRW
const endpoint = 'https://opendata.rdw.nl/resource/r3rs-ibz5.json'; // link naar de dataset
const selectedColumn = 'paymentmethod';


getData(endpoint)
    .then(data => {
        // er wordt door de dataset geloopt en alle betaalmogelijkheden komen in de console log doordat de filterfunctie wordt aangeroepen
        const paymentMethodArray = filterData(data, selectedColumn);
        console.log(paymentMethodArray);
        // hier wordt de functie die naar unieke waardes zoekt aangeroepen en de unieke waardes komen in de console
        const uniquePaymentValues = uniqueValues(paymentMethodArray)
        console.log(uniquePaymentValues)
    })

async function getData(url){
    const response = await fetch(url);
    const data = await response.json();
    return data;
}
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

En deze staat binnen de scope van de getData() functie.
Hierdoor ben ik erachter gekomen dat er 20 verschillende unieke waardes zijn. Deze moeten echter nog wel gecleand worden want er staat bijvoorbeeld ```coins``` en ```cash``` terwijl deze op hetzelfde neerkomen. 
Ook staat er ```creditcard``` en ```visa```.  