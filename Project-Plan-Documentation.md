## Basic Info

Project in the module

**Visualisation (VI)** \
Media Informatics Master \
Summer term 2022

TH Köln, \
Campus Gummersbach \
Germany

**Team**
- [Lining Bao](https://github.com/Libao1): lining.bao@smail.th-koeln.de // MATRKLNR
- [Finn Nils Gedrath](https://github.com/finnge): MATRKLNR
- [Leonard Pelzer](https://github.com/leo-3108): MATRKLNR

**Project Title** \
Flugverhalten während der Corona Pandemie
PROJECT URL


## Background and Motivation

## Related Work (?)

## First Approaches
![image](https://user-images.githubusercontent.com/56262612/188333597-e4d6e933-0e2e-4ac8-a243-3ce7c2a9dab9.png)

Erste Skizze zur Visualisierung

## Project Objectives and Goals
_Provide the primary questions you are trying to answer with your visualisation._
_What would you like to learn and accomplish? List the benefits._

Wie hat die COVID-19 Pandemie das europäische Flugverhalten beeinflusst? Das Ziel unseres Projektes ist es, den Zusammenhang zwischen der Höhe der COVID-19 Fallzahlen, einflussreichen COVID-19 Events und der Flugzahlen durch unsere Visualisierung dazustellen. Bereits aufgezeichnete Daten sollen folglich durch die visuelle Darstellung analysiert und mit den Betrachter:innen kommuniziert werden. Mit interaktiven Elementen streben wir zudem an, die Entwicklung der Daten durch Storytelling zu anschaulich und interessant vermitteln.

Mit dem Projekt möchten wir die Learnings aus dem Modul **Visualisation** vertiefen und erweitern. Erlernte Design Prinzipien und Kriterien sollen in einem selbstständigen Projekt angewandt werden und..
Des Weiteren soll auch die Fähigkeit angeeignet werden, mehrere Daten und Visualisierungen in einer Darstellung miteinander zu vereinen.

## Tasks
_Describe in detail which data manipulations (sort, filter,..) and visual_
_manipulations (zoom, selection,...) you would want to implement and how these_
support the goals. _

In unserem Projekt sollen visuelle Manipulationen Datenmanipulationen implementiert werden, die die Darstellung der 3 Aspekte "COVID-19 Fallzahlen", "Flugverhalten" und "COVID-19 Events" in einem Chord Diagramm eindeutiger veranschaulichen soll.

**Data Manipulation**
Durch die allgemein hohe Informationsdichte unseres Projekts, wird eine hohe Übersichtlichkeit im Chord Diagramm behindert. Wir verwenden eine Timeline zum Filtern der Daten, um abhängig vom ausgewählten Zeitpunkt gesonderte Nodes und dessen Arcs darzustellen. So soll nur das Flugverhalten der Länder zu einem bestimmten Zeitpunkt bzw. Kalenderwoche angezeigt werden, das durch den Regulator einer Timeline bestimmt wird.

**Visual Manipulation**
Trotz der Filterung einzelner Kalenderwochen, wird eine Summe von 30 Ländern innerhalb des Chord Diagramms zugleich angezeigt. Interessieren sich Betrachter:innen nur für das Flugverhalten gewisser Länder, kann so das Auffassen der Daten durch die mangelnde Übersichtlichkeit erschwert werden. Mit der Implementierung vom Hovering, können bestimmte Länder ausgewählt werden, dessen Verbindungen durch das Verblassen anderer nodes hervorgehoben werden. 

## Data
_From where and how are you collecting your data? If appropriate, provide a link_
_to your data sources. _

Alle Quellen für die verwendeten Daten stammen aus dem Internet. Die Quellen wurden nach sorgfältiger Recherche mit möglichen Alternativdaten verglichen und für unseren Projektkontext abgewägt.
- Wieso haben wir uns für wöchentliche Daten entschieden? Wieso nur für Europa? Flug & COVID mussten passen
- [COVID-19 Data](https://www.ecdc.europa.eu/en/publications-data/data-daily-new-cases-covid-19-eueea-country) “Data on the daily number of new reported COVID-19 cases and deaths by EU/EEA country”\
Seit Beginn der Coronavirus-Pandemie hat das Epidemie-Informations-Team des ECDC die Zahl der COVID-19-Fälle und -Todesfälle auf der Grundlage von Berichten der Gesundheitsbehörden weltweit erfasst.

- [Flugverhalten (EU & EWR)](https://zenodo.org/record/6603766#.YqGzvi-23RZ): “Crowdsourced air traffic data from The OpenSky Network 2020”\
Die Daten in diesem Datensatz wurden aus dem vollständigen OpenSky-Datensatz abgeleitet und bereinigt, um die Entwicklung des Luftverkehrs während der COVID-19-Pandemie zu veranschaulichen. Sie umfassen alle Flüge, die von den mehr als 2500 Mitgliedern des Netzwerks seit dem 1. Januar 2019 beobachtet wurden.




## Data Processing // HELP ⚠️
_Do you expect to do substantial data cleanup? What quantities do you plan to_
_derive from your data? How would data processing be implemented?_

## Visualisation Design

## Must-Have Features
Das zentrale Feature in unserem Projekt war insbesondere die visuelle Darstellung des Flugverhaltens der EU- und EUW-Länder in Zusammenhang mit der COVID-19 Pandemie. Die visuelle Darstellung besteht aus drei separaten Bausteinen Diese Bausteine werden jeweils als individuelle Features implementiert:  
- **Die Darstellung des Flugverhaltens während der COVID-19 Pandemie aller EU- und EUW-Länder**\
Das Flugverhalten der Länder soll durch ein Chord Diagramm visualisiert werden. Für eine erhöhte Übersichtlichkeit, sollte den einzelnen Ländern individuelle Farbtöne zugewiesen werden. Weitere Features wurde in [Tasks](https://github.com/finnge/vis-covid19-flights/wiki/Project-Plan-Documentation#tasks) erläutert.
- **Die Darstellung der COVID-19 Fallzahlen in den jeweiligen Ländern**\
Für die Darstellung der COVID-19 Fallzahlen sollen Balkendiagramme um das Chord Diagramm platziert werden. Ein Balken entspricht hierbei einem Land. Zudem sollen horizontale Gitternetzlinien zur besseren Orientierung implementiert werden.
- **Eine Timeline, die zur Navigation zwischen den Zeiträumen dient**\
Eine Timeline mit einem Range Slider stellt das letzte Must-Have Feature dar. Das Zeitintervall der Timeline spiegelt die Dauer der COVID-19 Pandemie wider und beinhaltet relevante Events während der Pandemie. Mit dem Slider sollen die Kalenderwochen interaktiv ausgewählt werden können, um so den das Chord-Diagramm des Flugverkehrs für einen bestimmten Zeitraum anzeigen lassen zu können.


## Optional Features
Ein Onboarding ist für unseren Projektkontext sinnvoll aber optional. Das Onboarding kann potenziell dabei helfen, ein komplexes Chord Diagramm mit mehreren Elementen schneller und besser zu verstehen. Dies würde durch eine interaktive Anleitung, die den Betrachter:innen Schritt für Schritt durch alle implementierten Elemente leitet und erklärt, realisiert werden. \
(+ Tooltip beim Hovern)
In Anbetracht der begrenzten Zeit ist sollte der Scope des Projekts festgelegt werden. 
.
.
.

## Project Schedule
_Make sure that you plan your work so that you can avoid a big_
_rush right before the final project deadline, and delegate different_
_modules and responsibilities among your team members. Write_
_your schedule in terms of weekly deadlines._


![image](https://user-images.githubusercontent.com/56262612/188328061-083639c4-7db4-4fe9-91d8-4ab8db78180b.png)




## Implementation details // HELP ⚠️
_List what tools/frameworks you used to implement your interactive_
_visualisation. List the difficulties you encountered. List which of_
_the desired features are implemented and which are missing._

## Work Breakdown Structure
_(e.g. matrix) with a statement which project member did which_
_part of the structure to what extend._

|   | Lining Bao | Finn Gedrath | Leonard Pelzer |
| ------------- | ------------- |  ------------- |  ------------- |
| Datenquellen suchen | Content Cell  |  Content Cell  |  Content Cell  |
| Visualisierung skizzieren | Content Cell  |  Content Cell  |  Content Cell  |
| Daten aggregieren | Content Cell  |  Content Cell  |  Content Cell  |
| Definition der Farbgebung und Skalen | Content Cell  |  Content Cell  |  Content Cell  |
| Implementation Chord Diagram  | Content Cell  |  Content Cell  |  Content Cell  |
| Implementation Balkendiagramm | Content Cell  |  Content Cell  |  Content Cell  |
| Implementation Timeline | Content Cell  |  Content Cell  |  Content Cell  |


---
Umfang: ~3-4 pages of text, ~5-6 pages of sketches and images with explanation
To-Dos: 
- [ ] Bilder & Skizzen hinzufügen und erklären
- [ ] Notion checken: was fehlt 
- [ ] mehr begründen