## Evaluation

Die Evaluation soll eine retrospektive kritische Beurteilung unseres Projektzwischenstandes sein. Dabei orientieren wir uns an Edward Tuftes Design Prinzipien.

Das erste Prinzip der **Graphical Integrity** befasst sich damit, dass visuelle Darstellung die Wahrheit repräsentieren müssen. Dieses Ziel verfolgen wir, indem die Skalen bei 0 beginnen und alle Graphen und Diagramme unserer Visualisierung beschriften. Jedoch sind die Abstände zwischen den Skalen des Balkendiagramms nicht kontinuierlich physisch proportional zu den veranschaulichten Daten. Durch diese Verzerrung besteht das Risiko, das Diagramm zu misinterpretieren. Von Betrachter:innen wird demnach gefordert, die Labels der horizontalen Gitterlinien durchgehend zu beachten, was eine niedrige Graphical Integrity bedeutet.

![image](https://user-images.githubusercontent.com/56262612/188685373-98a15741-4c78-41b7-9e14-749d660d9953.png)


2. Chartjunk
- gut gelöst durch möglichkeit des hoverns
- durchgehende horizontale linien nötig, um trotz winkel orientierung zu behalten
- evtl gestrichelte linie bei der timeline nicht nötig. punkt als indikator genügt

3. Data Ink ratio geht einher mit chartjunk
- "erase non-data-ink" -> farbe der balkendiagramm an sich keine aussagekraft & lenkt ab aber keine alternative darstellungsmöglichkeit?


4. Data Density
- sehr hoch: Fallzahlen, Ländernamen, Überblick Flugverkehr,Flugverkehr für eine KW, Timeline, (Events), KW, Jahr und das alles über eine Zeitperiode

5. Layering & Separation:
- layering & serparation durch farben & Formen
- Daten der Fallzahlen werden separat ddargestellt als Flugverkehr
- serparation einzelner länder durch quantitative farbauswahl

Visuelle Variablen:
- position: timeline, überblick v. flugverkehr
- Length: verwendet für Balkendiagramm (ordinale Daten) - welcher Balken ist größer = höhere Fallzahl? nicht optimal, da bars nicht aligned sind
- shape: unterschiedliche entitäten sind unterschiedlich geformt -> abgrenzung
- colors: qualitative colors für nominale, qualitative data verwendet. problem: hohe anzahl der farbtöne erweckt assoziationen & grouping
- texture: nope
- orientation: nope
- value: nope

![image](https://user-images.githubusercontent.com/56262612/188597982-732b9dc6-2a83-418f-91e5-931687c9a5e9.png)

