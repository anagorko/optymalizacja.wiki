# Mixed Integer Problems

## Solvery

1. GLPK - [[https://www.gnu.org/software/glpk/]]
2. Gurobi - [[http://www.gurobi.com/downloads/gurobi-optimizer]]

## Format LP

```cplex
Maximize
 obj: x1 + 2 x2 + 3 x3 + x4
Subject To
 c1: - x1 + x2 + x3 + 10 x4 <= 20
 c2: x1 - 3 x2 + x3 <= 30
 c3: x2 - 3.5 x4 = 0
Bounds
 0 <= x1 <= 40
 2 <= x4 <= 3
General
 x4
End
```

## Sudoku

Napisz problem liniowy, pozwalający na rozwiązanie następującej łamigłówki.

```
... ... .2.
.2. ... 5..
..7 ..3 4..

2.. 1.. 34.
64. .8. .59
.95 ..2 ..1

..3 4.. 8..
..9 ... .1.
.1. ... ...
```

## Problem plecakowy

Napisz rozwiązania problemów plecakowych ze strony [KNAPSACK_01](https://people.sc.fsu.edu/~jburkardt/datasets/knapsack_01/knapsack_01.html) i
eksperymentalnie sprawdź czasy rozwiązania.

## Fire Stations

There are six cities in region R. The region must determine where to build fire stations. The region
wants to build the minimum number of fire stations and ensure that at least one fire station is near 15 minutes of each city. The times (in minutes) required to drive between cities are:

```
 From To
 1 2 3 4 5 6
 1 0 10 20 30 30 20
 2 10 0 25 35 20 10
 3 20 25 0 15 30 20
 4 30 35 15 0 15 25
 5 20 20 30 15 0 14
 6 20 10 20 25 14 0
```

## Schmurf game

A player wants to write an optimisation model to set up his best team in the
video game Schmurf. In the game Schmurf, a player has a budget of 1000 coins
to set up a team of as many warriors as they want. Each warrior has a given
strength and a given stamina. There are five different types of warriors whose
characteristics are given in the table below.

```
Type Strength Stamina Price
1 1 10 3
2 3 7 3
3 7 7 6
4 8 7 7
5 10 7 9
```

Formulate as a linear (mixed-)integer optimisation program the following
problems:

1. Buying a team with the highest strength.

2. Buying a team with a total stamina that is as close as possible to twice the
total strength (considering that it is maybe not possible to have a stamina
exactly equal to twice the total strength) and a strength of at least 200.

3. A team will play against opponents lying is seven different rooms. The
team must be split in seven smaller teams with a winning probability in
each room given by a linear function of the number of warriors of each
type. Explain how to create a split in seven teams so as to maximise the
expected number of winning rooms of the whole team.

# Laboratorium 26.04.17

* Jeszcze o problemie pomocniczym
* Problem dualny - przykład
* Rozwiąż problemy dualne do problemów z zadań 1-3 z [laboratorium nr 6](https://www.mimuw.edu.pl/~henrykm/doku.php?id=opt2017_lab6). Mając rozwiązania problemów dualnych wyznacz rozwiązania problemów pierwotnych.
* [Kolejne zadania](https://www.mimuw.edu.pl/~henrykm/doku.php?id=opt2017_lab7)

# Laboratorium 22.03.17

* [Sage Math Cell](http://sagecell.sagemath.org/), alternatywnie `sage -notebook` w linii komend
* [Linear Programming in Sage](http://doc.sagemath.org/html/en/thematic_tutorials/linear_programming.html), pełna dokumentacja [Mixed Integer Linear Programming](http://doc.sagemath.org/html/en/reference/numerical/sage/numerical/mip.html)
* [Problem pokrycia wierzchołkowego](http://duch.mimuw.edu.pl/~henrykm/doku.php?id=opt2017_lab3)

```python
# Dane problemu

V = ['A', 'E', 'H', 'K' ]

E = dict()
E['A'] = [ 'E' ]
E['E'] = [ 'A', 'H' ]
E['H'] = [ 'E', 'K' ]
E['K'] = [ 'H' ]

# Utworzenie problemu

p = MixedIntegerLinearProgram(maximization=False)
var = p.new_variable(binary=True, nonnegative=True)

p.set_objective(sum(var[v] for v in V))

for v1 in V:
    for v2 in E[v1]:
       p.add_constraint(var[v1] + var[v2] >= 1)

# Rozwiązanie problemu

print 'Optymalna wartość funkcji celu = ', p.solve()

for v in V:
    print v, '=', p.get_values(var[v])
```

* [Struktury danych w pythonie](https://docs.python.org/2/tutorial/datastructures.html)
* [2D plotting in Sage](http://doc.sagemath.org/html/en/reference/plotting/sage/plot/plot.html)
* Największe koło wpisane

```python
# Maksymalne koło wpisane

# Dane problemu

W = [ (0.0, 0.2), (0.0, 1.0), (3.0, 2.0), (3.0, 0.0) ]

# Rozwiązanie problemu

p = MixedIntegerLinearProgram()
var = p.new_variable(nonnegative=True) # Zakładamy, że wielokąt jest w pierwszej ćwiartce
 
x, y, r = var['x'], var['y'], var['r']

p.set_objective(r)

# A, B - punkty leżące na brzegu półpłaszczyzny; P - punkt leżący wewnątrz
def add_halfplane_constraint(A, B, P):
    dx = A[0] - B[0]
    dy = A[1] - B[1]
    c = dy * A[0] - dx * A[1]
    
    if -dy * P[0] + dx * P[1] + c < 0:
        dx, dy, c = -dx, -dy, -c
    
    p.add_constraint((-dy * x + dx * y + c) / sqrt(dy*dy + dx*dx) >= r)

for i in range(len(W) - 2):
    add_halfplane_constraint(W[i], W[i+1], W[i+2])

add_halfplane_constraint(W[-2], W[-1], W[0])
add_halfplane_constraint(W[-1], W[0], W[1])

# Rozwiązanie problemu

print 'Optymalna wartość funkcji celu = ', p.solve()
print 'x=', p.get_values(x), ' y=', p.get_values(y), ' r=', p.get_values(r)

# Wizualizacja

W.append(W[0])
circle((p.get_values(x), p.get_values(y)), p.get_values(r)) + list_plot(W, plotjoined=True)

```

## Zadania

Zaimplementuj analogiczne rozwiązania w Sage:

* problemu separacji punktów na płaszczyźnie (dodatkową wartością jest napisanie kodu tworzącego ilustrację rozwiązania)
* [maksymalny zbiór niezależny](http://duch.mimuw.edu.pl/~henrykm/doku.php?id=opt2017_lab3)