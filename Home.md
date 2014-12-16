TODOs:

+ Wenn möglich, nicht logarithmisch skalieren. Idealerweise wird per min/max-Werte die Skalierung dynamisch festgestellt und angewendet. _(Raffael)_
+ Wie wird der Informationsverlust für nicht anonyme Knoten berechnet? (Idealerweise werden so viele Tupel suppressed bis die Transformation anonym ist, auch wenn die Anzahl über der definierten Schrank liegen würde)
+ Informationsverlust für Heurakles in Prozent vom Optimum darstellen (Finde minimum und maximum aller anonymen Transformationen via DFS) _(Johanna)_
+ Recherchiere neue Datensets bzw. Datensets, die für Flash zu groß sind, aber bei Heurakles benutzt werden können. (Bspw. um graduell zu untersuchen, wie sich die Laufzeit verändert mit der Anzahl der Quasi-Identifikatoren) _(Helmut)_