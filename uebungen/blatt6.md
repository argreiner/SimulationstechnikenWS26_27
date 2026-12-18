---
layout: default
title: "Übung 6: Der Biegebalken mit Hermite'schen Basisfunktionen"
nav_order: 26
parent: Übungen
---

<script type="text/javascript" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
</script>

# Der Biegebalken mit Hermite'schen Basisfunktionen


<figure>
  <img src="Biegebalken.png" alt="Biegebalken">
  <figcaption align="center">Abbildung 1:Schematische Darstellung eines Biegebalkens.
  </figcaption>
</figure>

Ziel dieser Aufgabe ist es, die Auslenkung eines Biegebalkens mithilfe der
Finite-Elemente-Methode (FEM) zu berechnen und darzustellen. Anschließend soll
die berechnete Auslenkung mit der analytischen Lösung verglichen werden.

Betrachtet wird der in der Abbildung dargestellte eindimensionale Biegebalken
mit rechteckigem Querschnitt. Der Balken ist an beiden Enden fest eingespannt
und wird durch eine konstante Streckenlast belastet.
Für den Balken gelten die folgenden Parameter: $$L=1m$$, $$E=210GPa$$, $$b=10mm$$ uns
$$h=22.9mm$$, sowie die konstante Streckenlast $$q(x)$$. Für das
Flächenträgheitsmoment gilt

$$ I=\frac{bh^3}{12} $$

Die Durchbiegung des Balkens wird durch die Euler-Bernoulli-Balkengleichung 

$$\fraq{\text{d}^2}{\text{d}x^2}\left(EI \fraq{\text{d}^2 u(x,y)}{\text{d}x^2}\right)=q(x)$$

beschrieben.

## Teilaufgabe 1
Bestimmen Sie die analytische Lösung $$u(x)$$ für den in der Abbildung
gegebenen Biegebalken und einer Streckenlast $q=1000N/m$.  Leiten Sie dazu
zunächst die notwendigen Randbedingungen aus der Festlagerung an beiden Enden
des Balkens her. Tipp: Nutzen Sie Integration zur Bestimmung der analytischen
Lösung.
## Teilaufgabe 2
Diskretisieren Sie den Biegebalken in dolfinx mit $$n = 100$$ eindimensionalen
Elementen und kubischen Hermite-Basisfunktionen. Dazu definieren Sie zunächst
das Hermite-Element basix.ufl.element(basix.ElementFamily.Hermite,
basix.CellType.interval, degree = 3) und erstellen ihren Funktionenraum auf
diesen Elementen. Implementieren Sie die Randbedingungen und geben Sie die
Freiheitsgrade des linken und rechten Rands aus. Formulieren Sie die schwache
Form der Differentialgleichung und implementieren Sie das Randwertproblem.
## Teilaufgabe 3
Stellen Sie die numerisch berechnete Durchbiegung $$u(x)$$ gemeinsam mit der
analytischen Lösung grafisch dar. Bedenken Sie, dass der Lösungsvektor der
numerischen Lösung $$u(x)$$ und $$u′(x)$$ enthält. Vergleichen Sie die beiden
Lösungen und bestimmen Sie den Fehler der numerischen Lösung.
## Teilaufgabe 4
Vorgegeben sei die Auslenkung $$u(x)=x^2(l-x)^2$$. Wie lautet die zugehörige
Streckenlast $$q(x)$$. Überprüfen Sie das Ergebnis durch eine FE-Rechnung und
stellen sie die FE-Lösung graphish im Vergleich zur geforderten Durchbiegung
$$u(x)=x^2(l-x)^2$$ dar. 

## Abgabe 11.1.2027, 0000h
