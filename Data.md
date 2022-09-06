
## Data

Alle Quellen für die verwendeten Daten stammen aus dem Internet. Die Quellen wurden nach sorgfältiger Recherche mit möglichen Alternativdaten verglichen und für unseren Projektkontext abgewägt. Der entscheidende Punkt war vor allem die Bereitstellung der wöchentlichen Flugverkehrsdaten innerhalb der EU/EWR Länder. So kann die Entwicklung der COVID-19 Pandemie und ihre Auswirkungen auf den Flugverkehr in kleinen Zeitabständen repräsentativ dargestellt werden.

- [COVID-19 Data](https://www.ecdc.europa.eu/en/publications-data/data-daily-new-cases-covid-19-eueea-country) “Data on the daily number of new reported COVID-19 cases and deaths by EU/EEA country”\
Seit Beginn der Coronavirus-Pandemie hat das Epidemie-Informations-Team des ECDC die Zahl der COVID-19-Fälle und -Todesfälle auf der Grundlage von Berichten der Gesundheitsbehörden weltweit erfasst.

- [Flugverhalten (EU & EWR)](https://zenodo.org/record/6603766#.YqGzvi-23RZ): “Crowdsourced air traffic data from The OpenSky Network 2020”\
Die Daten in diesem Datensatz wurden aus dem vollständigen OpenSky-Datensatz abgeleitet und bereinigt, um die Entwicklung des Luftverkehrs während der COVID-19-Pandemie zu veranschaulichen. Sie umfassen alle Flüge, die von den mehr als 2500 Mitgliedern des Netzwerks seit dem 1. Januar 2019 beobachtet wurden.


## Data Processing 

Die Größe des Flugverhaltens-Datensatzes umfasste zu Beginn insgesamt 18GB, da er alle Flüge weltweit beinhaltete. Dieser Datensatz musste für die Implementierung auf wenige KB komprimiert, aggregiert und zusammengepackt in Javascript werden. Des Weiteren konnten die 18GB durch die enorme Größe nicht im Arbeitsspeicher verarbeitet werden, wodurch die Prozedur über Streams verlief und dadurch viel Zeit in Anspruch genommen hat. Die Corona Datensätze waren im Gegenzug deutlich kleiner, da teilweise Fälle über mehrere Tage nicht gemeldet werden. Zudem waren in der CSV der EU für einige Tage negative Werte vorhanden. Da wir davon ausgehen, dass es zurückgezogene Werte sind, haben wir die negativen Werte bei null abgeschnitten.

Auch die Anzahl der Länder mussten aufgrund von zu großer Daten und Visualisierungsschwierigkeiten gekürzt werden. So haben wir uns von der anfänglichen  Integration aller Länder weltweit, zur Zusammenfassung mehrere Kontinente und Begrenzung auf den Kontinent Europa, bis schließlich zum Einbeziehen der EU und EUW Länder bewegt.


