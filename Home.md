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
E['K'] = [ 'K' ]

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

## Zadania

Zaimplementuj analogiczne rozwiązania w Sage:

* problemu separacji punktów na płaszczyźnie (dodatkową wartością jest napisanie kodu tworzącego ilustrację rozwiązania)
* problemu znalezienia największego koła wpisanego w wielokąt (dodatkową wartością jest napisanie kodu tworzącego ilustrację rozwiązania)
* zadania domowego - [http://duch.mimuw.edu.pl/~henrykm/doku.php?id=opt2017_lab3)
