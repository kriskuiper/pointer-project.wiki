
CSV omzetten naar JSON --> is namelijk beter qua performance.
JSON wordt namelijk gelijk imported als een soort module en indien 't uit een CSV zou moeten worden gehaald, moest 't met een fetch en dat duurt langer.


In scripts; custom pre-build files (e.g. csv2json)
In lib; bestand om middels fs de json ook weg te kunnen schrijven in een nieuw bestand

in je package.json je script, en binnen dev een commando toevoegen waarmee je 'm uit kan voeren.
Eerst bestandsrechten fixen met `chmod +x <filepath vanuit root>`.


Gedaan;  raw-csv-to-json
1. npm run data (voer script uit dat data ophaalt en wegschrijft)
2. pregenerate (voer eerst npm run data uit voordat je npm run generate doet zodat de data beschikbaar is in public)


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
