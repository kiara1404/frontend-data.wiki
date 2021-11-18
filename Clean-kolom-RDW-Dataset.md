```javascript
// returns alle gegevens in kleine letters, dat is netter!
function allDataToLowerCase(dataArray) {
    return dataArray.map(item => item.toLowerCase())
}
```

```javascript
function cleanCreditcard(dataArray){
    // lege array
    let cleanedCreditcardArray = [];
    //kijkt welke antwoorden visa bevat en vervangt dedze met creditcard
    dataArray.forEach(item => {
        if (item.includes('visa')) {
            item = 'creditcard';
            cleanedCreditcardArray.push(item);
        }
        //kijkt welke antwoorden mastercard bevat en vervangt dedze met creditcard
        else if (item.includes('mastercard')) {
            item = 'creditcard';
            cleanedCreditcardArray.push(item);
        }
        //kijkt welke antwoorden diners club bevat en vervangt dedze met creditcard
        else if (item.includes('diners club')) {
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

```javascript
getData(endpoint)
    .then(data => {
        // er wordt door de dataset geloopt en alle betaalmogelijkheden komen in de console log doordat de filterfunctie wordt aangeroepen
        const paymentMethodArray = filterData(data, selectedColumn);
        // hier wordt uiteindelijk de data in de column omgezet naar lowercase
        const toLowerCaseData = allDataToLowerCase(paymentMethodArray);
        const cleanCreditcardData = cleanCreditcard(toLowerCaseData);
        console.log(cleanCreditcardData);
        // hier wordt de functie die naar unieke waardes zoekt aangeroepen en de unieke waardes komen in de console
        const uniquePaymentValues = uniqueValues(toLowerCaseData);
        const cleanPinData = cleanPin(cleanCreditcardData);
        console.log(cleanPinData)
        const cleanChipKnipData = cleanChip(cleanPinData);
      //  console.log(cleanChipKnipData);
        const cleanCashData = cleanCash(cleanChipKnipData);
      //  console.log(cleanCashData);
        const cleanRemainingData = cleanEverythingElse(cleanCashData);
        console.log(cleanRemainingData);
 
    })
```

```js
// bron: https://stackoverflow.com/questions/5667888/counting-the-occurrences-frequency-of-array-elements
const countedData = cleanRemainingData.reduce(function (acc, curr) {
            return acc[curr] ? ++acc[curr] : acc[curr] = 1, acc
        }, {});
        console.log(countedData)
    })
```
![](https://github.com/kiara1404/frontend-data/blob/main/wiki/screenshot-aantallen.png)