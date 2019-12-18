# Data Cleaning
CSV omzetten naar JSON --> is namelijk beter qua performance.
JSON wordt namelijk gelijk imported als een soort module en indien 't uit een CSV zou moeten worden gehaald, moest 't met een fetch en dat duurt langer.


In scripts; custom pre-build files (e.g. csv2json)
In lib; bestand om middels fs de json ook weg te kunnen schrijven in een nieuw bestand

in je package.json je script, en binnen dev een commando toevoegen waarmee je 'm uit kan voeren.
Eerst bestandsrechten fixen met `chmod +x <filepath vanuit root>`.


Gedaan;  raw-csv-to-json
1. npm run data (voer script uit dat data ophaalt en wegschrijft)
2. pregenerate (voer eerst npm run data uit voordat je npm run generate doet zodat de data beschikbaar is in public)

