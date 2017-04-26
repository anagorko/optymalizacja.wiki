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