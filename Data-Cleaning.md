The dataset had to be converted to JSON to be able to use in the project. We decided to do this pre-build so it would improve performance. In the rest of this chapter we dive into what the raw data looked like, how we cleaned it and how the data looks like when being implemented in the front-end.

## TL;DR
Writing CSV to JSON using a .csv file and a pre-build script.

## Input (bulletized)
* Dataset in .csv with means for the Netherlands, based on a self-configured dataset using the Pointer numbers.
* Dataset in .csv format with raw data about the healthcare institutions, provided by Pointer

### Dutch mean numbers in CSV
![input_dutch-stats](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579700237655_Screenshot+2020-01-22+at+14.37.11.png?bordered)

### Raw Pointer data
![input_pointer-raw](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579700277209_Screenshot+2020-01-22+at+14.37.51.png?bordered)

## Output (bulletized)
* Dataset in .json met data afkomstig uit de jaarrekeningen van zorginstellingen, waarbij de data is gecleaned + formatted en gegroepeerd per bedrijf.
* Dataset in .json met data over de gemiddelden in Nederland (gebaseerd op bovenstaande dataset), gegroepeerd per jaar.

### Raw dutch mean numbers CSV in JSON
![output_dutch-stats](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579700996076_Screenshot+2020-01-22+at+14.48.45.png)

### Raw Pointer data
![output_pointer-raw](https://paper-attachments.dropbox.com/s_C971A688E8A39C85BBC3DE7CFB90F17FA52D1569EC3590FBC3DA223C87ECB019_1579701043601_Screenshot+2020-01-22+at+14.50.35.png)

## Why clean and write the data to JSON pre-build?
Mostly because of performance. This way we don't have to load, parse and clean the data on runtime. The only thing we have to do during runtime is loading the cleaned JSON as a module asynchronously (so it doesn't interfere with the page load) using a computed prop. After that we set the `rawCompanies` in the store in a mounted hook on the index page so it's available all over the application client-side.

One thing we could probably do better here is that we use something like JSON server to use as an API for this project. This way we can post to the api on build-time and leverage the API on runtime which is much faster than constantly loading the module, since the input has to wait for the data being loaded. Right now we fix this with a loading state in the autocomplete.

```js
// ....
computed: {
  // ....
  async rawCompanies() {
    const module = await import('~/static/data/pointer-raw')

    return module.default
  },
  // ...
}

// In mounted
async mounted() {
  if (!this.careCompanies) {
    this.$store.commit(SET_CARECOMPANIES, { careCompanies: await this.rawCompanies })
  }
},
```

## How do you do this?
### Rewriting CSV to JSON
For rewriting CSV to JSON we use two `lib` functions: `lib/raw-csv-to-json.js` and `lib/write-json.js`:

#### raw-csv-to-json
```js
// Run it as a node executable
#!/usr/bin/env node

// We can't use d3.json since it uses fetch, which is only available client side,
// this, being a pre-build running script can't leverage client side methods.
const csv = require('csvtojson')
const writeJson = require('../lib/write-json')
const cleanData = require('../lib/clean-data')
const cleanDutchData = require('../lib/clean-dutch-data')

rawCsvToJson()

async function rawCsvToJson() {
  // Paths to csv files from package.json
  const csvFilePaths = [
    './data/pointer-raw.csv',
    './data/dutch-stats.csv'
  ]

  // Convert the csv to json, return a promise we can catch with
  // Promise.all
  const jsonPromises = csvFilePaths.map(async (filePath) => {
    const json = csv().fromFile(filePath)

    return json
  })

  const [rawJson, dutchJson] = await Promise.all(jsonPromises)
  
  // Write the json files to `/src/static/data`
  writeJson('pointer-raw', cleanData(rawJson))
  writeJson('dutch-stats', cleanDutchData(dutchJson))
}
```

### write-json
This lib function writes JSON data to specific files on the users filesystem. In this case always to `src/static/data`

```js
const { promisify } = require('util')
const mkdir = promisify(require('mkdirp'))
const writeFile = promisify(require('fs').writeFile)
const path = require('path')

module.exports = async (name, data) => {
  // Create a filePath for the json to being written to
  const dir = path.join(__dirname, `../src/static/data/${name}`)
  const filePath = path.join(dir, 'index.json')

  // Create the directory and write the contents (data) to the index.json file
  return mkdir(dir)
    .then(() => writeFile(filePath, JSON.stringify(data), 'utf-8'))
    // Be nice with a console.log
    .then(() => console.log(`Written JSON for Pointer data in ${name} map <3`))
    .catch(console.error)
}
```

### clean-data
The raw data has to be cleaned, therefore we created a clean-data function:

module.exports = (data) => {
  return data
    .map(item => ({
      /*
        We are very defensive here, constantly checking if a certain property is truthy before running it
        through a function so we don't get *Cannot read property x of undefined* or similar errors.
      */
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
    // For performance reasons we make an object out of the array so we don't have to loop through it constantly
    // when wanting to access a specific object.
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
        // We need the numbers of every year so a user can select a name and then a year to get the data
        // of that specific year.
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

      // Check if a certain key is a caretype so we can add that to the caretypes array.
      const currentKeyIsCare = key === 'geestelijkegezondheidszorg' ||
        key === 'gehandicaptenzorg' ||
        key === 'thuiszorg'

      if (currentKeyIsCare && isValidValue(value)) {
        careTypes.push(key)
      }

      return careTypes
    }, [])
}

// Check if the value is not of a negative kind like "no"
function isValidValue(value) {
  return Boolean(value !== 'na' && value !== 'no' && value !== 'nee')
}
```

* **lib/clean-data.js** 
* **lib/clean-dutch-data.js** 
* **lib/write-json.js** 
* **scripts/raw-csv-to-json.js** 
* **package.json**

### clean-dutch-data
Also the dutch data needs some cleaning since it kinda has to follow the same format as the Pointer data, therefore we created a `clean-dutch-data` function, the only thing it needs to do is convert the array to an object so we can access specific properties like dutchData['2017']:

```js
module.exports = (data) => {
  return data.reduce((cleanedData, currentItem) => {
    cleanedData[currentItem.jaar] = currentItem

    delete cleanedData[currentItem.jaar].jaar

    return cleanedData
  }, {})
}
```

## How do you run and automate all of this pre-build?
1. Fix the file permissions using `chmod` on the `raw-csv-to-json` file
```bash
chmod +x path/to/raw-csv-to-json
```
2. Add a script to your package.json so you can run your custom function with `npm run data`
```json
"scripts": {
  "data": "./scripts/raw-csv-to-json.js"
}
```
3. Use a pre- script to run npm run data before a certain other script
Package.json allows you to write pre<name> scripts that run before another script (or post<name> if you want to run it after your script). Since our live version needs the latest cleaned data we decided to hook `npm run data` to `pregenerate`. Every time `npm run generate` gets run, `npm run data` gets run first:

```json
"scripts": {
  "pregenerate": "npm run data"
}
```

Now, since npm run generate is our build-script, the data gets cleaned and written to their respective json files beforehand.
