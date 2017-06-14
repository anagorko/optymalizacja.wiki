# 14.06.2017

Głównym tematem dzisiejszych zajęć są projekty. Dla oczekujących zadania *transportowe*.

1. The Versatech Corporation has decided to produce three new
products. Five branch plants now have excess product capacity. The
unit manufacturing cost of the first product would be $31, $29,
$32, $28, and $29 in Plants 1, 2, 3, 4, and 5, respectively. The unit
manufacturing cost of the second product would be $45, $41, $46,
$42, and $43 in Plants 1, 2, 3, 4, and 5, respectively. The unit manufacturing
cost of the third product would be $38, $35, and $40 in
Plants 1, 2, and 3, respectively, whereas Plants 4 and 5 do not have
the capability for producing this product. Sales forecasts indicate
that 600, 1,000, and 800 units of products 1, 2, and 3, respectively,
should be produced per day. Plants 1, 2, 3, 4, and 5 have the capacity
to produce 400, 600, 400, 600, and 1,000 units daily, respectively,
regardless of the product or combination of products involved.
Assume that any plant having the capability and capacity
to produce them can produce any combination of the products in
any quantity.

Management wishes to know how to allocate the new products
to the plants to minimize total manufacturing cost. Obtain an optimal solution.

2. Suppose that England, France, and Spain produce all the
wheat, barley, and oats in the world. The world demand for wheat
requires 125 million acres of land devoted to wheat production.
Similarly, 60 million acres of land are required for barley and 75
million acres of land for oats. The total amount of land available
for these purposes in England, France, and Spain is 70 million
acres, 110 million acres, and 80 million acres, respectively. The
number of hours of labor needed in England, France, and Spain to
produce an acre of wheat is 18, 13, and 16, respectively. The number
of hours of labor needed in England, France, and Spain to produce
an acre of barley is 15, 12, and 12, respectively. The number
of hours of labor needed in England, France, and Spain to produce
an acre of oats is 12, 10, and 16, respectively. The labor cost per
hour in producing wheat is $9.00, $7.20, and $9.90 in England,
France, and Spain, respectively. The labor cost per hour in producing barley is $8.10, $9.00, and $8.40 in England, France, and
Spain, respectively. The labor cost per hour in producing oats is
$6.90, $7.50, and $6.30 in England, France, and Spain, respectively.
The problem is to allocate land use in each country so as to
meet the world food requirement and minimize the total labor cost. Obtain an optimal solution.

# 31.05.2017

* Rozliczenie [[zadań domowych|zadania domowe]].
* Kilka słów o macierzach unimodularnych:

  * Definicja macierzy całkowicie unimodularnej.
  * Jeżeli macierz A problemu liniowego o współczynnikach całkowitych w postaci równościowej jest całkowicie unimodularna, to rozwiązanie optymalne jest całkowitoliczbowe.
  * Macierz incydencji grafu jest unimodularna jedynie jeśli graf jest dwudzielny.

* Uzupełnienie zadań sprzed tygodnia, [zadania dodatkowe](https://www.mimuw.edu.pl/~henrykm/doku.php?id=opt2017_lab10)

# Mixed Integer Problems 24.05.2017

Dodatkowe terminy konsultacji (pokój 5460): 

1. 25.05.2017 (czwartek), 12:15-13:45
1. 1.06.2017 (czwartek), 12:15-13:45 
1. 6.06.2017 (wtorek), 11:15-12:45

## Solvery

1. GLPK - [[https://www.gnu.org/software/glpk/]] (licencja GPL)

Wywołanie `glpsol --lp problem.lp -o rozwiazanie.txt`

2. Gurobi - [[http://www.gurobi.com/downloads/gurobi-optimizer]] (closed source)

Wymaga uzyskania licencji (darmowej do celów edukacyjnych).

3. Można użyć też klasy `MixedIntegerLinearProgram` z Sage'a, która wywołuje zewnętrzny solver (domyślnie GLPK).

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

Rozwiąż poniższą łamigłówkę zapisując odpowiedni problem liniowy.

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

Wygeneruj rozwiązania problemów plecakowych ze strony [KNAPSACK_01](https://people.sc.fsu.edu/~jburkardt/datasets/knapsack_01/knapsack_01.html) 
(do generowania plików `lp` najlepiej zaprząc odpowiedni skrypt). 
Odnotuj czasy rozwiązania.

Przykładowe rozwiązanie pierwszego problemu (GLPK)
```
Problem:    
Rows:       1
Columns:    10 (10 integer, 10 binary)
Non-zeros:  10
Status:     INTEGER OPTIMAL
Objective:  obj = 309 (MAXimum)

   No.   Row name        Activity     Lower bound   Upper bound
------ ------------    ------------- ------------- -------------
     1 r.14                      165                         165 

   No. Column name       Activity     Lower bound   Upper bound
------ ------------    ------------- ------------- -------------
     1 x1           *              1             0             1 
     2 x2           *              1             0             1 
     3 x3           *              1             0             1 
     4 x4           *              1             0             1 
     5 x5           *              0             0             1 
     6 x6           *              1             0             1 
     7 x7           *              0             0             1 
     8 x8           *              0             0             1 
     9 x9           *              0             0             1 
    10 x10          *              0             0             1 

Integer feasibility conditions:

KKT.PE: max.abs.err = 0.00e+00 on row 0
        max.rel.err = 0.00e+00 on row 0
        High quality

KKT.PB: max.abs.err = 0.00e+00 on row 0
        max.rel.err = 0.00e+00 on row 0
        High quality

End of output
```
## Fire Stations

There are six cities in region R. The region must determine where to build fire stations. The region
wants to build the minimum number of fire stations and ensure that at least one fire station is near 15 minutes of each city. The times (in minutes) required to drive between cities are:

```
 From To
   1  2  3  4  5  6
 1 0  10 20 30 30 20
 2 10 0  25 35 20 10
 3 20 25 0  15 30 20
 4 30 35 15 0  15 25
 5 20 20 30 15 0  14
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
1    1        10      3
2    3        7       3
3    7        7       6
4    8        7       7
5    10       7       9
```

Formulate as a linear (mixed-)integer optimisation program the following
problems:

1. Buying a team with the highest strength.

2. Buying a team with a total stamina that is as close as possible to twice the
total strength (considering that it is maybe not possible to have a stamina
exactly equal to twice the total strength) and a strength of at least 200.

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