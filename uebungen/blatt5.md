---
layout: default
title: "Übung 5: FE 1D"
nav_order: 25
parent: Übungen
---

<script type="text/javascript" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
</script>

# Lösung der 1D Wärmeleitungsgleichung mit linearen Basisfunktionen (Hütchen)
Ein Rohr werde von einer heissen Flüssigkeit durchströmt, die an der Innenwand
bei $$r=b_1$$ eine Wärmemenge $$q=-\kappa\frac{\partial T}{\partial r}$$ eintrage.
An der Ausswand des Rohres herrsche eine Temeperatur $$T(b_2)=T_0$$.
<figure>
  <img src="{{ site.baseurl }}/figs/Rohr.png" alt="Rohr">
  <figcaption align="center">Abbildung 1: Rohrquerschnitt mit Inneradius $b_1$ 
                             und Aussenradius $b_2$.
  </figcaption>
</figure>

Die stationäre Wärmeleitungsgleichung für die Temeperaturverteilung in der Rohrwand
sei gegeben durch die Laplacegleichung in Zylinderkoordinaten:

$$
\kappa\left(
\frac{1}{r}\frac{\partial}{\partial r} r \frac{\partial}{\partial r}
+\frac{1}{r^2}\frac{\partial^2}{\partial \varphi^2}
+\frac{\partial^2}{\partial z^2}
\right)T(r,\varphi,z) = 0
\tag{5.1}
$$

Aufgrund der Symmetrie nehmen wir an, dass $$T(r,\varphi,z)=T(r)$$ nicht von $$\varphi$$
abhänge und auch nicht von $$z$$. Damit redurziert sich das Problem auf

$$
\frac{\kappa}{r}\frac{\text{d}}{\text{d} r} r \frac{\text{d} T(r)}{\text{d} r}=0
\tag{5.2}
$$

mit den Randbedingungen 

$$
\left.\kappa\frac{\text{d} T(r)}{\text{d} r}\right|_{r=b_1}=-q\text{ und }T(b_2)=T_0
$$

# Aufgaben

1. Geben Sie die analytische Lösung für das Randwerproblem an.
2. Wählen Sie $$b_1=1$$, $$b_2=2$$, $$q=1$$, $$T(b_2)=0$$ und $$\kappa=1$$. 
   Setzen Sie 4 Gitterpunkte auf die Rohrwand (siehe Abb. 2).
   Nehmen Sie 4 lineare Basisfunktionen an. Wie lauten diese? Stellen Sie
   das Gleichungssystem für die Freiheitsgrade auf, arbeiten Sie die
   Randbedingungen ein und lösen Sie die dieses. **Zwischenabgabe bis 14.12. um 0000h**
3. Nutzen Sie nun die Bibliothek *dolfinX* und erhöhen Sie die Zahl der 
   Kollokationspunkte. Geben Sie einen Graphen der Lösung an.

<figure>
  <img src="{{ site.baseurl }}/figs/Rohr2.png" alt="Rohr">
  <figcaption align="center">Abbildung 2: Diskretisierung des Rohrquerschnitts.
  </figcaption>
</figure>

## Abgabe 21.12.2026, 0000h
