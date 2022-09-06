
## Must-Have Features
Das zentrale Feature in unserem Projekt war insbesondere die visuelle Darstellung des Flugverhaltens der EU- und EUW-Länder in Zusammenhang mit der COVID-19 Pandemie. Die visuelle Darstellung besteht aus drei separaten Bausteinen Diese Bausteine werden jeweils als individuelle Features implementiert:  
- **Die Darstellung des Flugverhaltens während der COVID-19 Pandemie aller EU- und EUW-Länder**\
Das Flugverhalten der Länder soll durch ein Chord Diagramm visualisiert werden. Für eine erhöhte Übersichtlichkeit, sollte den einzelnen Ländern individuelle Farbtöne zugewiesen werden. Weitere Features wurde in [Tasks](https://github.com/finnge/vis-covid19-flights/wiki/Project-Plan-Documentation#tasks) erläutert.
- **Die Darstellung der COVID-19 Fallzahlen in den jeweiligen Ländern**\
Für die Darstellung der COVID-19 Fallzahlen sollen Balkendiagramme um das Chord Diagramm platziert werden. Ein Balken entspricht hierbei einem Land. Zudem sollen horizontale Gitternetzlinien zur besseren Orientierung implementiert werden.
- **Eine Timeline, die zur Navigation zwischen den Zeiträumen dient**\
Eine Timeline mit einem Range Slider stellt das letzte Must-Have Feature dar. Das Zeitintervall der Timeline spiegelt die Dauer der COVID-19 Pandemie wider und beinhaltet relevante Events während der Pandemie. Mit dem Slider sollen die Kalenderwochen interaktiv ausgewählt werden können, um so den das Chord-Diagramm des Flugverkehrs für einen bestimmten Zeitraum anzeigen lassen zu können.


## Optional Features
Ein Onboarding ist für unseren Projektkontext sinnvoll aber optional. Das Onboarding kann potenziell dabei helfen, ein komplexes Chord Diagramm mit mehreren Elementen schneller und besser zu verstehen. Dies würde durch eine interaktive Anleitung, die den Betrachter:innen Schritt für Schritt durch alle implementierten Elemente leitet und erklärt, realisiert werden.

![image](https://user-images.githubusercontent.com/56262612/188514233-da02e1e6-935f-4862-a92b-910d8b0ba9fd.png)

Ein weiteres optionales Feature ist die Anzeige eines Tooltips, wenn ein User über ein Land hovert. Im Tooltip kann beispielsweise sowohl das Land, als auch die Infektionszahlen für den Zeitraum ausgeschrieben werden.
Auch ist es sinnvoll, ein Land oder eine Flugverbindung über eine bestimmte Zeitperiode ausgewählt zu lassen. Damit gäbe es die Möglichkeit, sich die Fallzahlen für das ausgewählte Land über mehrere Wochen anzeigen zu lassen. In Anbetracht der begrenzten Zeit ist sollte der Scope des Projekts festgelegt werden und leider von komplexen Vorgängen abgesehen werden. 

## Implementation details // HELP ⚠️
_List what tools/frameworks you used to implement your interactive_
_visualisation. List the difficulties you encountered. List which of_
_the desired features are implemented and which are missing._

- 3 D3 Grafiken/Charts: Timeline, Chord, Balken
- chord diagramm komplexe darstellungen
- effiziente aktualisierung des chord/balkendiagramms
- timeline wird neu geladen wenn die bildschimrgröße sich ändert -> responsiveness
- vanilla js / css sonst keine präprozessoren