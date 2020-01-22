# CSV to JSON
Er is voor gekozen om de dataset(s) om te zetten naar JSON om zo de performance te verbeteren.
Tijdens dit proces is de data gelijk klaar voor gebruik gemaakt middels data cleaning-functions.

***
### TL;DR
Wegschrijven van csv naar json

**INPUT**
* Dataset in .csv met 'ruwe' data over zorginstellingen, aangeleverd door Pointer.
* Dataset in .csv met de gemiddelden voor Nederland, gebaseerd op bovenstaande dataset.

![input_dutch-stats](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579700237655_Screenshot+2020-01-22+at+14.37.11.png?bordered)

![input_pointer-raw](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579700277209_Screenshot+2020-01-22+at+14.37.51.png?bordered)


**OUTPUT**
* Dataset in .json met data afkomstig uit de jaarrekeningen van zorginstellingen, waarbij de data is gecleaned + formatted en gegroepeerd per bedrijf.
* Dataset in .json met data over de gemiddelden in Nederland (gebaseerd op bovenstaande dataset), gegroepeerd per jaar.


![output_pointer-raw](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579700385313_Screenshot+2020-01-22+at+14.39.39.png?bordered)

![output_dutch-stats](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579700392549_Screenshot+2020-01-22+at+14.36.21.png?bordered)
***

## Waarom?
JSON wordt nu namelijk gelijk imported als een soort module en indien 't uit een CSV zou moeten worden gehaald, moest dit met een fetch gebeuren en dat duurt langer. Gezien de grootte van de dataset (12k lines) was dit de betere keuze.

## Waar?
* **lib/clean-data.js** 
* **lib/clean-dutch-data.js** 
* **lib/write-json.js** 
* **scripts/raw-csv-to-json.js** 
* **package.json** 

## Wat?
### clean-data.js
Allereerst wordt de data middels mappen naar boven gehaald en opnieuw gedefinieerd.
Sommige kolomnamen zijn aangepast voor clarity of om binnen onze naming convention te vallen, bijv; personeelskostentotaal naar personeelskosten en perc_loon naar percentageLoon.

Verder wordt alle data omgezet naar lowercase, de items naar keys omgezet en de cijfers (percentages, bijvoorbeeld) omgezet van keys naar numbers.

Middels .reduce groeperen we de jaarverslagen van een bedrijf zodat alle data van een specifiek bedrijf via één object te accessen is. 

```js
module.exports = (data) => {
  return data
    .map(item => ({
      id: item.concerncode && item.concerncode.toLowerCase(),
      naam: item.bedrijfsnaam && item.bedrijfsnaam.toLowerCase(),
      soortenZorg: getCareTypesFromItem(item),
      omzet: convertKeyToNumber(item, 'omzet'),
      omzetPerFte: convertKeyToNumber(item, 'omzet_fte'),
      percentageWinst: convertKeyToNumber(item, 'perc_winst'),
      personeelskosten: convertKeyToNumber(item, 'personeelskostentotaal'),
      percentageLoon: convertKeyToNumber(item, 'perc_loon'),
      plaats: getKeyFromItem(item, 'plaats'),
      winst: convertKeyToNumber(item, 'winst'),
      jaar: getKeyFromItem(item, 'jaar')
    }))
    .reduce((results, currentItem) => {
      const defaultItem = {
        id: currentItem.id,
        naam: currentItem.naam,
        soortenZorg: currentItem.soortenZorg,
        plaatsen: [currentItem.plaats],
        jaarVerslagen: {
          [currentItem.jaar]: currentItem
        }
      }

      const defaultYear = {
        ...currentItem
      }

      const foundCompany = results[currentItem.id]

      if (foundCompany) {
        foundCompany.jaarVerslagen[currentItem.jaar] = defaultYear
        foundCompany.plaatsen.push(currentItem.plaats)

        return results
      }

      results[currentItem.id] = defaultItem

      return results
    }, {})
}

function getKeyFromItem(item, key) {
  const lowerCasedKey = item[key] && item[key].toLowerCase()

  return (lowerCasedKey && isValidValue(lowerCasedKey))
    ? item[key].toLowerCase() : null
}

function convertKeyToNumber(item, key) {
  const itemKey = getKeyFromItem(item, key)

  return Number(itemKey) !== 0 ? Number(itemKey) : null
}

function getCareTypesFromItem(item) {
  return Object.entries(item)
    .reduce((careTypes, [key, value]) => {
      if (typeof value === 'string') {
        value = value.toLowerCase()
      }

      const currentKeyIsCare = key === 'geestelijkegezondheidszorg' ||
        key === 'gehandicaptenzorg' ||
        key === 'thuiszorg'

      if (currentKeyIsCare && isValidValue(value)) {
        careTypes.push(key)
      }

      return careTypes
    }, [])
}

function isValidValue(value) {
  return Boolean(value !== 'na' && value !== 'no' && value !== 'nee')
}
```

### clean-dutch-data.js
Deze dataset was gelukkig niet zo groot en komt voort uit een handmatig samengestelde spreadsheets
Binnen spreadsheets is zijn de gemiddelden van Nederland berekend uit de grote bedrijven-dataset van Pointer, waarbij de niet-kloppende edge cases er met de hand uit zijn gefilterd aangezien hier écht niet dusdanig één lijn in te trekken is om met een complex script op te lossen.

Het liefst hadden wij dit wel gedaan natuurlijk maar dit vereiste menselijk beoordelingsvermogen.

Binnen deze datacleaning wordt simpelweg de csv-file gereturned waarbij de objecten per jaar zijn verdeeld.

```js
module.exports = (data) => {
  return data.reduce((cleanedData, currentItem) => {
    cleanedData[currentItem.jaar] = currentItem

    delete cleanedData[currentItem.jaar].jaar

    return cleanedData
  }, {})
}
```

### write-json.js
Bestand om middels fs de json na de datacleaning weg te kunnen schrijven in een nieuw bestand
Het path wordt bepaald (=destination van de json-file), een mapje aangemaakt, de naming bepaald en een confirmation message voor in de console getoond.

```js
const { promisify } = require('util')
const mkdir = promisify(require('mkdirp'))
const writeFile = promisify(require('fs').writeFile)
const path = require('path')

module.exports = async (name, data) => {
  const dir = path.join(__dirname, `../src/static/data/${name}`)
  const filePath = path.join(dir, 'index.json')

  return mkdir(dir)
    .then(() => writeFile(filePath, JSON.stringify(data), 'utf-8'))
    .then(() => console.log(`Written JSON for Pointer data in ${name} map<3`))
    .catch(console.error)
}
```

### raw-csv-to-json.js
Hiermee voer je de hierboven genoemde custom pre-build files uit; de datacleaning van beide datasets en het wegschrijven hiervan.
Deze worden asynchroon ingeladen en alles wordt weggeschreven naar json zodra beide databestanden clean zijn ingeladen.

```js
#!/usr/bin/env node

const csv = require('csvtojson')
const writeJson = require('../lib/write-json')
const cleanData = require('../lib/clean-data')
const cleanDutchData = require('../lib/clean-dutch-data')

rawCsvToJson()

async function rawCsvToJson() {
  const csvFilePaths = [
    './data/pointer-raw.csv',
    './data/dutch-stats.csv'
  ]

  const jsonPromises = csvFilePaths.map(async (filePath) => {
    const json = await csv().fromFile(filePath)

    return json
  })

  const [rawJson, dutchJson] = await Promise.all(jsonPromises)

  writeJson('pointer-raw', cleanData(rawJson))
  writeJson('dutch-stats', cleanDutchData(dutchJson))
}
```

### package.json
Mention je script binnen dev en geef het commando aan waarmee je 'm uit kan voeren.
```json
   "scripts": {
    "pregenerate": "npm run data",
    "generate": "nuxt generate",
    "data": "./scripts/raw-csv-to-json.js"
  },
  "dependencies": {
    "csvtojson": "^2.0.10",
    "mkdirp": "^0.5.1"
  }
```

## Hoe?
1. npm run data (voer script uit dat data ophaalt en wegschrijft)
2. npm run pregenerate (voer eerst npm run data uit voordat je npm run generate doet zodat de data beschikbaar is in public)
3. (npm run generate om vervolgens een statische site voor production te genereren)

## Sidenotes?
Fix eerst dat je bestandsrechten hebt om het wegschrijven van de files uit te mogen voeren; doe dit met `chmod +x <filepath vanuit root>`.
