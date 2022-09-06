
## Data

Alle Quellen für die verwendeten Daten stammen aus dem Internet. Die Quellen wurden nach sorgfältiger Recherche mit möglichen Alternativdaten verglichen und für unseren Projektkontext abgewägt. Der entscheidende Punkt war vor allem die Bereitstellung der wöchentlichen Flugverkehrsdaten innerhalb der EU/EWR Länder. So kann die Entwicklung der COVID-19 Pandemie und ihre Auswirkungen auf den Flugverkehr in kleinen Zeitabständen repräsentativ dargestellt werden.

- [COVID-19 Data](https://www.ecdc.europa.eu/en/publications-data/data-daily-new-cases-covid-19-eueea-country) “Data on the daily number of new reported COVID-19 cases and deaths by EU/EEA country”\
Seit Beginn der Coronavirus-Pandemie hat das Epidemie-Informations-Team des ECDC die Zahl der COVID-19-Fälle und -Todesfälle auf der Grundlage von Berichten der Gesundheitsbehörden weltweit erfasst.

- [Flugverhalten (EU & EWR)](https://zenodo.org/record/6603766#.YqGzvi-23RZ): “Crowdsourced air traffic data from The OpenSky Network 2020”\
Die Daten in diesem Datensatz wurden aus dem vollständigen OpenSky-Datensatz abgeleitet und bereinigt, um die Entwicklung des Luftverkehrs während der COVID-19-Pandemie zu veranschaulichen. Sie umfassen alle Flüge, die von den mehr als 2500 Mitgliedern des Netzwerks seit dem 1. Januar 2019 beobachtet wurden.




## Data Processing // HELP ⚠️
_Do you expect to do substantial data cleanup? What quantities do you plan to_
_derive from your data? How would data processing be implemented?_

- 18gb -> wenige kb
- datenquelle hatte jeden flug weltweit -> musste gekürzt werden, aggregiert, zusammengepackt -> js komprimiert
- 18gb konnten nicht in arbeitsspeicher, sondern über streams gemacht werden
- halbe stunde mind.

- corona daten kleiner 
- problem: zu wenige daten/gemeldete fälle. über mehrere tage keine, die dann anchgeholt wurden

- kürzung der länder 
- weltweit -> zusammenfassung von kontinenten -> eruopa -> eu + co

