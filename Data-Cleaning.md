# CSV to JSON
We hebben ervoor gekozen om de dataset(s) eerst om te zetten naar JSON om zo de performance te verbeteren.

## Waarom?
JSON wordt nu namelijk gelijk imported als een soort module en indien 't uit een CSV zou moeten worden gehaald, moest dit met een fetch gebeuren en dat duurt langer. Gezien de grootte van de dataset (12k lines) was dit de betere keuze.

## Waar?
* **scripts/raw-csv-to-json.js** 
* **lib/clean-data.js** 
* **lib/clean-dutch-data.js** 
* **lib/write-json.js** 
* **package.json** 

## Wat?
### clean-data.js


```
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

```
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
```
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
Hiermee voer je de custom pre-build files uit; de datacleaning van beide datasets en het wegschrijven.

```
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

### Hoe?
1. npm run data (voer script uit dat data ophaalt en wegschrijft)
2. pregenerate (voer eerst npm run data uit voordat je npm run generate doet zodat de data beschikbaar is in public)
package.json: mention je script binnen dev en geef het commando aan waarmee je 'm uit kan voeren.


### Special dingen?
Fix eerst dat je bestandsrechten hebt om dit uit te mogen voeren; doe dit met `chmod +x <filepath vanuit root>`.
  

## Prebuild
Wegschrijven van csv naar json
--> mappen bedrijvendata
--> mappen dutchdata
(code snippets?) input--wat we ermee doen--output

(## iets over chartsjs dat ik daarna naar technische opzet yeet)




## Bronnen
### ChartsJS
https://www.chartjs.org/docs/latest/

Vue-chartsjs
https://vue-chartjs.org/guide/
https://github.com/apertureless/vue-chartjs/blob/develop/types/components.d.ts

Vue-chartsjs in nuxt gebruiken
https://github.com/nuxt/nuxt.js/blob/dev/examples/vue-chartjs/components/bar-chart.js

Forked; chartsjs
https://codepen.io/deannabosschert/pen/VwYBEvO

Forked; chartsjs in vue gebruiken
https://codepen.io/deannabosschert/pen/Bayqyxb

Forked; chartsjs zonder rotating x-axis-labels
https://codepen.io/deannabosschert/details/VwYBEvO
+ https://github.com/chartjs/Chart.js/issues/2827

Forked; draw horizontal line through canvas
https://codepen.io/deannabosschert/pen/OJPavrg
gebruikt; addPlugin
https://codepen.io/bragamonte/pen/PepjWz
https://stackoverflow.com/questions/5068216/placing-text-label-along-a-line-on-a-canvas
dotted line; https://jsfiddle.net/y908kv0h/
https://stackoverflow.com/questions/53646391/vue-chart-js-simple-dot-line-on-bar-chart

JSFiddle; poging voor datalabels on top of charts
https://jsfiddle.net/4mxhogmd/1/

Plugins;
https://www.chartjs.org/docs/latest/developers/plugins.html
https://www.npmjs.com/package/chartjs-plugin-datalabels

https://github.com/chartjs/chartjs-plugin-annotation (niet gelukt)
https://github.com/apertureless/vue-chartjs/issues/86
https://github.com/apertureless/vue-chartjs/issues/86

Datalabels:
https://github.com/chartjs/Chart.js/issues/3466
https://github.com/chartjs/chartjs-plugin-datalabels/issues/44
https://emn178.github.io/chartjs-plugin-labels/
https://stackoverflow.com/questions/42817560/chartjs-horizontal-chart-display-legend-on-each-bar

Update;
https://stackoverflow.com/questions/43728332/vue-chart-js-chart-is-not-updating-when-data-is-changing
https://www.chartjs.org/docs/latest/developers/updates.html

Truncate bedrijfsnamen;
https://medium.com/@DylanAttal/truncate-a-string-in-javascript-41f33171d5a8

Space between stacks in chart
https://www.highcharts.com/forum/viewtopic.php?t=41546

Styling
https://stackoverflow.com/questions/5577364/make-the-first-character-uppercase-in-css
https://github.com/chartjs/Chart.js/issues/4842


copy;
https://flaviocopes.com/how-to-uppercase-first-letter-javascript/

### Oude meuk
#### D3
https://levelup.gitconnected.com/d3-js-and-vue-js-7a6a721eb79f
https://www.sitepoint.com/vue-d3-data-visualization-intro/

#### Vue only
https://github.com/djaxho/pure-vue-chart?ref=madewithvuejs.com
https://madewithvuejs.com/charts

Onderzoek charts:
https://datavizcatalogue.com/methods/multiset_barchart.html
