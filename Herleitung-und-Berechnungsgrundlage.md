## Grundlagen
Das Programm basiert grundsätzlich auf der Wärmeleitungsgleichung.
Eine einfache Schreibweise der Gleichung ist:

```math
\frac{\partial T}{\partial t} - \alpha \cdot \Delta T = 0
```

Das ganze kann für die Berechnung der Wärmebrücken nocheinmal vereinfacht werden, da bei den Wärmebrücken nach ISO 10211 keine zeitliche Veränderung betrachtet wird. Das System wird so betrachtet, als würden die Randbedingungen "unendlich" lange unverändert anliegen. Somit kann die Formel vereinfacht werden zu:
```math
q-\alpha \cdot \Delta T = 0
```
oder
```math
q = \alpha \cdot \Delta T
```
dabei ist, <br>
$q$: Wärmestrom <br>
$\alpha$: Bauteileigenschaft aus Wärmeleitfähigkeit, Dichte und der spezifischen Wärmekapazität <br>
$\Delta T$: Temperaturdifferenz <br>

Mit dieser Formel kann die Temperaturdifferenz zwischen zwei Punkten nachgewiesen werden, wenn der Wärmestrom bekannt ist. Alternativ kann der Wärmestrom nachgewiesen werden, wenn die Temperaturdifferenz bekannt ist. Da bei Wärmebrücken immer die Randbedingungen auf der Innen- sowie der Außenseite bekannt sind, kann der Wärmestrom und die Bauteiltemperatur bestimmt werden.

## Herleitung
Die Herleitung wird an nachfolgenden Beispielen erklärt, die nach und nach komplexer werden. 

### Beispiel 1
Annahmen und Erleichterungen: Es wird ohne Übergangswiderstände gerechnet. Das Bauteil ist ein homogenes Bauteil und hat an allen Stellen die gleichen Eigenschaften, so dass es vereinfacht mit 2 Punkten dargestellt wird, die miteinander verbunden sind. Jeder Punkt stellt einen Punkt des Bauteils dar und kann eine bestimmte Temperatur annehmen. Die Verbindungen zwischen den Punkten ist die Bauteileigenschaft, über die Energie zwischen den Punkten übertragen wird. <br>
Aussehen tut das sehr vereinfachte System so: 
<br><br>
p1 --- p2 
<br><br>

Für die zwei Punkte ergeben sich folgende Gleichungen:<br>
```math 
q_1 = \alpha \cdot(T_2 - T_1)
```
```math 
q_2 = \alpha \cdot(T_1 - T_2)
```
Der Wärmestrom ($q_1$) am Punkt 1 wird berechnet, indem der Temperaturunterschied zwischen Punkt p2 und Punkt p1 im Zusammenhang mit dem Faktor $\alpha$ berechnet wird. Für den Punkt 2 wird das ganze umgekehrt betrachtet, da aus Sicht des Punktes Zwei der Temperaturunterschied von p1 zu p2 betrachtet wird. Ein positiver Wärmestrom $q$ bedeutet dass Wärme von einem Punkt "wegfließt". Ein negativer Wärmestrom $q$ bedeutet, dass ein Punkt "Wärme erhält". Ist Punkt 1 wärmer als Punkt 2 "strömt" Wärme von p1 zu p2, so dass der Wärmestrom $q_1$ ein positives Ergebnis und $q_2$ ein gleichgroßes negatives Ergebnis erhält.<br>

Für die weitere Berechnung werden die Gleichungen in der Matrizenschreibweise geschrieben. Die Matrixschreibweise vereinfacht die zwei Gleichungen zu einer und ermöglicht es uns bei komplexeren System weitere Gleichungen mit aufzunehmen: <br>
```math
\begin{Bmatrix} q_1 \\ q_2 \end{Bmatrix} = \alpha \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_1 \\ T_2 \end{Bmatrix}
```
Berechnungsbeispiel:<br>
Wird am Punkt p1 eine Temperatur von 20 °C, am Punkt p2 eine Temperatur von 0 °C und für das Bauteil eine erfundene Eigenschaft $\alpha = 1$ Watt/Kelvin angesetzt ergibt sich für $q_1$ ein Wärmestrom von 20 Watt und für $q_2$ -20 Watt. 


### Beispiel 2
Annahmen und Erleichterungen: Es wird ohne Übergangswiderstände gerechnet. Das Bauteil ist ein homogenes Bauteil und hat an allen Stellen die gleichen Eigenschaften. Diesmal wird das Bauteil mit 3 Punkten dargestellt, die miteinander verbunden sind. <br>
Aussehen tut das sehr vereinfachte System so: 
<br><br>
p1 --- p2 --- p3
<br><br>

Für die drei Punkte ergeben sich folgende Gleichungen:<br>
```math
\begin{Bmatrix} q_1 \\ q_2 \end{Bmatrix} = \alpha \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_1 \\ T_2 \end{Bmatrix}
```
```math
\begin{Bmatrix} q_2 \\ q_3 \end{Bmatrix} = \alpha \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_2 \\ T_3 \end{Bmatrix}
```

Für jedes Punktepaar, welches eine Verbindung besitzt, kann eine Matrix aufgestellt werden. Da beide Verbindungen in diesem Beispiel gleich lange sind, muss kein Faktor vor $\alpha$ angesetzt werden um eine höhere oder geringere Beziehung der Eigenschaften über eine bestimmte Verbindung zu betrachten.<br>
Diese zwei Gleichungen können wieder zu einer vereinfacht werden: <br>
```math
\begin{Bmatrix} q_1 \\ q_2 \\ q_3 \end{Bmatrix} = 
\alpha \cdot
\begin{bmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{bmatrix} \cdot
\begin{Bmatrix} T_1 \\ T_2 \\ T_3 \end{Bmatrix}
```
In der dargestellten Gleichung kann jede Temperatung an jedem Punkt bestimmt werden. Wichtig hierfür ist zu wissen, dass am mittleren Punkt p2 der Wärmestrom $q_2$ 0 ist. Das kann deshalb angenommen werden, da der Punkt die Wärme von dem einen Punkt zum nächsten nur weitergibt und selbst keine Wärme erzeugt. Erhält p1 eine Temperatur von 20 °C und p3 eine von 0 °C und wird wieder angenommen dass $\alpha = 1$ ist, ergibt sich für p2 eine Temperatur von 10 °C, was vollkommen Sinn ergibt, da dieser Punkt zwischen den zwei anderen liegt.

### Beispiel 3
Annahmen und Erleichterungen: Es wird ohne Übergangswiderstände gerechnet. Das Bauteil ist ein homogenes Bauteil und hat an allen Stellen die gleichen Eigenschaften. Diesmal wird das Bauteil aus 6 Punkten dargestellt, die miteinander verbunden sind. In diesem Beispiel wird das ganze um eine Dimension erweitert, so dass nun die 2-Dimensionale Berechnung beginnt.<br>
Aussehen tut das vereinfachte System so: 
<br><br>
<pre>
p4 --- p5 --- p6<br>
|      |      |<br>
|      |      |<br>
p1 --- p2 --- p3
</pre><br>
Das ganze sieht etwas komplizierter aus, jedoch sind beim genauen hinschauen immer nur zwei Punkte miteinander verbunden. p2 und p5 sind zwar 3 mal verbunden, was im vorherigen Beispiel auch kein Problem war, als p2 zwei mal verbunden war. <br>
Für den Anfang betrachten wir mal nur die Punkte p1, p2, p4 und p5:
```math
\begin{Bmatrix} q_1 \\ q_2 \end{Bmatrix} = \alpha \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_1 \\ T_2 \end{Bmatrix}
```
```math
\begin{Bmatrix} q_1 \\ q_4 \end{Bmatrix} = \alpha \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_1 \\ T_4 \end{Bmatrix}
```
```math
\begin{Bmatrix} q_4 \\ q_5 \end{Bmatrix} = \alpha \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_4 \\ T_5 \end{Bmatrix}
```
```math
\begin{Bmatrix} q_2 \\ q_5 \end{Bmatrix} = \alpha \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_2 \\ T_5 \end{Bmatrix}
```
Auch hier können die Matrizen wieder zusammengefasst werden zu:
```math
\begin{Bmatrix} q_1 \\ q_2 \\ q_4 \\ q_5 \end{Bmatrix} = 
\alpha \cdot
\begin{bmatrix} 2 & -1 & -1 & 0 \\ -1 & 2 & 0 & -1 \\ -1 & 0 & 2 & -1 \\ 0 & -1 & -1 & 2 \end{bmatrix} \cdot
\begin{Bmatrix} T_1 \\ T_2 \\ T_4 \\ T_5 \end{Bmatrix}
```
Die dargestellte Gleichung beschreibt nun die Beziehung des viereckigen Elements mit den Punkten p1, p2, p4 und p5. Für das Element p2, p3, p5 und p6 kann diese Gleichung ebenfalls dargestellt werden. Anschließend können auch beide Gleichungen der Elemente kombiniert werden. <br>
```math
\begin{Bmatrix} q_2 \\ q_3 \\ q_5 \\ q_6 \end{Bmatrix} = 
\alpha \cdot
\begin{bmatrix} 2 & -1 & -1 & 0 \\ -1 & 2 & 0 & -1 \\ -1 & 0 & 2 & -1 \\ 0 & -1 & -1 & 2 \end{bmatrix} \cdot
\begin{Bmatrix} T_2 \\ T_4 \\ T_5 \\ T_6 \end{Bmatrix}
```
```math
\begin{Bmatrix} q_1 \\ q_2 \\ q_3 \\ q_4 \\ q_5 \\ q_6 \end{Bmatrix} = 
\alpha \cdot
\begin{bmatrix} 2 & -1 & 0 & -1 & 0 & 0 \\ -1 & 4 & -1 & 0 & -2 & 0 \\ 0 & -1 & 2 & 0 & 0 & -1 \\ 
-1 & 0 & 0 & 2 & -1 & 0 \\ 0 & -2 & 0 & -1 & 4 & -1 \\ 0 & 0 & -1 & 0 & -1 & 2 \end{bmatrix} \cdot
\begin{Bmatrix} T_1 \\ T_2 \\ T_3 \\ T_4 \\ T_5 \\ T_6 \end{Bmatrix}
```
Die Gleichung die wir hier sehen ist die globale Matrix für das aufgestellte System. Wichtig zu wissen, es handelt sich hierbei noch nicht um die Finite-Elemente-Methode (FEM), sondern um die Finite-Differenzen-Methode (FDM). Wie das System jetzt dargestellt ist, liefern beide das gleiche Ergebnis. Das funktioniert jedoch nur solange die Punkte alle untereinander im rechten Winkel zueinander stehen. Wir sind also limitiert auf Quadrate und Rechtecke. Eine rautenförmiges Element kann mit dem FDM nicht dargestellt werden. Für eine korrekte Anwendung als FEM, müsste für ein viereckiges Element nun mit dem Jacobi-Verfahren weitergearbeitet werden. <br>
Da ich nicht wusste wie ich dieses Verfahren implementieren kann, habe ich meine Berechnung auf Dreiecken anstelle von Vierecken basiert. Bei Dreiecken besteht das Problem der Verzerrung nicht. Es müssen nur die Längen der einzelnen Verbindungen korrekt betrachtet werden und schon nutzt man die Finite-Elemente-Methode. 

### Beispiel 4
Annahmen und Erleichterungen: Es wird ohne Übergangswiderstände gerechnet. Das Bauteil ist ein homogenes Bauteil und hat an allen Stellen die gleichen Eigenschaften. Die Punkte aus dem letzten Beispiel werden nun anders und zwar in Dreiecke aufgeteilt. Ab jetzt spielt die Länge der Verbindungen eine Rolle.<br>
Aussehen tut das vereinfachte System so: 
<br><br>
<pre>
p4 --- p5 --- p6<br>
|  \   |  \   |<br>
|    \ |    \ |<br>
p1 --- p2 --- p3
</pre><br>
Betrachten wir zuerst das dreieckige Element p1, p2, p4:<br>
```math
\begin{Bmatrix} q_1 \\ q_2 \end{Bmatrix} = \frac{\alpha}{L_{12}} \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_1 \\ T_2 \end{Bmatrix}
```
```math
\begin{Bmatrix} q_2 \\ q_4 \end{Bmatrix} = \frac{\alpha}{L_{24}} \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_2 \\ T_4 \end{Bmatrix}
```
```math
\begin{Bmatrix} q_4 \\ q_1 \end{Bmatrix} = \frac{\alpha}{L_{41}} \cdot\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} \cdot\begin{Bmatrix} T_4 \\ T_1 \end{Bmatrix}
```

```math
\begin{Bmatrix} q_1 \\ q_2 \\ q_4 \end{Bmatrix} =
\begin{bmatrix}
\frac{\alpha}{L_{12}}+\frac{\alpha}{L_{41}} & -\frac{\alpha}{L_{12}} & -\frac{\alpha}{L_{41}} \\
-\frac{\alpha}{L_{12}} & \frac{\alpha}{L_{12}}+\frac{\alpha}{L_{24}} & -\frac{\alpha}{L_{24}} \\
-\frac{\alpha}{L_{41}} & -\frac{\alpha}{L_{24}} & \frac{\alpha}{L_{41}}+\frac{\alpha}{L_{24}}
\end{bmatrix}
\cdot
\begin{Bmatrix} T_1 \\ T_2 \\ T_4 \end{Bmatrix}
```

Da nun nicht mehr alle Längen gleich sind, werden die Längen zwischen den einzelnen Punkten nun in die Matrix geschrieben. $\alpha$ kann nun entweder mit in die Matrix geschrieben werden oder weiterhin ausgeklammert sein. Da in meinem Programm die Werte beim Erstellen der Elemente direkt miteinander verrechnet werden, schreibe ich alles in der Matrix. <br>
Nun ist die Matrix für ein Element aufgestellt. Würden wir die Matrix nun für die weiteren Elemente aufstellen und zusammenfügen ergibt sich eine große Matrix, die Github leider nicht darstellen kann:
```math
\begin{Bmatrix} q_1 \\ q_2 \\ q_3 \\ q_4 \\ q_5 \\ q_6 \end{Bmatrix} = 
\begin{bmatrix} 
\frac{\alpha}{L_{12}}+\frac{\alpha}{L_{14}} & -\frac{\alpha}{L_{12}} & 0 & -\frac{\alpha}{L_{14}} & 0 & 0 \\
-\frac{\alpha}{L_{12}} & \frac{\alpha}{L_{12}}+\frac{\alpha}{L_{23}}+\frac{\alpha}{L_{24}}+\frac{\alpha}{L_{25}} & -\frac{\alpha}{L_{23}} & -\frac{\alpha}{L_{24}} & -\frac{\alpha}{L_{25}} & 0 \\
0 & -\frac{\alpha}{L_{23}} & \frac{\alpha}{L_{23}}+\frac{\alpha}{L_{35}}+\frac{\alpha}{L_{36}} & 0 & -\frac{\alpha}{L_{35}} & -\frac{\alpha}{L_{36}} \\
-\frac{\alpha}{L_{14}} & -\frac{\alpha}{L_{24}} & 0 & \frac{\alpha}{L_{14}}+\frac{\alpha}{L_{24}}+\frac{\alpha}{L_{45}} & -\frac{\alpha}{L_{45}} & 0 \\
0 & -\frac{\alpha}{L_{25}} & -\frac{\alpha}{L_{35}} & -\frac{\alpha}{L_{45}} & \frac{\alpha}{L_{25}}+\frac{\alpha}{L_{35}}+\frac{\alpha}{L_{45}}+\frac{\alpha}{L_{56}} & -\frac{\alpha}{L_{56}} \\
0 & 0 & -\frac{\alpha}{L_{36}} & 0 & -\frac{\alpha}{L_{56}} & \frac{\alpha}{L_{36}}+\frac{\alpha}{L_{56}}
\end{bmatrix}
\cdot
\begin{Bmatrix} T_1 \\ T_2 \\ T_3 \\ T_4 \\ T_5 \\ T_6 \end{Bmatrix}
```
Daher hier ein Foto der Gleichung: <br>
<img width="1105" height="211" alt="grafik" src="https://github.com/user-attachments/assets/75d30c6d-3594-4d50-992b-ca77b45010fd" />

Zu erkennen ist, dass die Matrix immer die Dimension der Anzahl der Punkte annimmt. In unserem Beispiel waren es 6, aber in tatsächlichen Wärmebrücken können es mehrere 10.000 Punkte sein. Die Matrix wird dementsprechend groß und komplex. Beim genauen hinschauen ist jedoch zu erkennen, dass es viele Nullen in der Matrix gibt. Diese sind immer an Stellen, an denen ein Punkt nicht mit einem benachbarten Punkt verbunden ist. Da ein Punkt typischerweise nur mit 2-6 Nachbarn verbunden ist, sind pro Reihe der Matrix nicht 10.000 Werte eingetragen, sondern nur 1-7 die für uns relevant sind! Das erleichert uns das Leben und die Berechnung enorm. Zum Zeitpunkt als ich das Program geschrieben habe, wusste ich noch nicht, dass so eine Matrix Sparse-Matrix oder dünnbesetzte Matrix heißt und habe meine eigene Logik dazu geschrieben. Sie funktioniert und ist für mich logisch, jedoch weiß ich nicht ob sie den allgemeinen mathematischen Berechnungsgrundlagen von dünnbesetzten Matrizen folgt.