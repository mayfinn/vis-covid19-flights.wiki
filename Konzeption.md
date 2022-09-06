## First Approach
Für unsere ersten Projektideen haben wir zu Beginn die Methode des Brainstormings verwendet, um innerhalb der Gruppe möglichst viele potenzielle Ideen zu generieren. Die COVID-19 Pandemie stellte sich dabei als wiederkehrender Bestandteil dieses Prozesses heraus und bildete folglich den Fokuspunkt unseres Projekts. Um mehrere Datenquellen zu kombinieren entschieden wir uns zunächst für Pendlerdaten zwischen den einzelnen Bundesländern in Deutschland. Ein erster skizzenhafter Entwurf sah wie folgt aus:\

![image](https://user-images.githubusercontent.com/56262612/188333597-e4d6e933-0e2e-4ac8-a243-3ce7c2a9dab9.png)

Aufgrund von unzureichenden Daten mussten wir uns jedoch von dieser Projektidee entfernen. Mit dem Ziel, eine Quelle zu finden, die übereinstimmend mit den COVID-19 Datensatz über Daten in kurzen Zeitintervallen verfügt, entschieden wir uns letztendlich für Flugverkehrsdaten. 


## Tasks

In unserem Projekt sollen visuelle Manipulationen Datenmanipulationen implementiert werden, die die Darstellung der 3 Aspekte "COVID-19 Fallzahlen", "Flugverhalten" und "COVID-19 Events" in einem Chord Diagramm eindeutiger veranschaulichen soll. Da die Übersichtlichkeit und das Cluttering unseres Diagramms ein schwerwiegendes Problem darstellt, werden Data und Visual Manipulations implementiert.

**Data Manipulation**\
Durch die allgemein hohe Informationsdichte unseres Projekts, wird eine hohe Übersichtlichkeit im Chord Diagramm behindert. Wir verwenden eine Timeline zum Filtern der Daten, um abhängig vom ausgewählten Zeitpunkt gesonderte Nodes und dessen Arcs darzustellen. So soll nur das Flugverhalten der Länder zu einem bestimmten Zeitpunkt bzw. Kalenderwoche angezeigt werden, das durch den Regulator einer Timeline bestimmt wird.

**Visual Manipulation**\
Trotz der Filterung einzelner Kalenderwochen, wird eine Summe von 30 Ländern innerhalb des Chord Diagramms zugleich angezeigt. Interessieren sich Betrachter:innen nur für das Flugverhalten gewisser Länder, kann so das Auffassen der Daten durch die mangelnde Übersichtlichkeit erschwert werden. Mit der Implementierung vom Hovering, können bestimmte Länder ausgewählt werden, dessen Verbindungen durch das Verblassen anderer nodes hervorgehoben werden. 



## Visualisation Design



- warum nur europa?
- warum flüge?
- warum chord diagramm?

![image](https://user-images.githubusercontent.com/56262612/188515235-4150f985-dc5d-438b-a247-c2b0f144f55e.png)

Erste Skizze zur Visualisierung

- Wie wurde die Farbauswahl getroffen?
