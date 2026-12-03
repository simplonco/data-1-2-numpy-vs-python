---
title: "1.2 Numpy Vs Python - Solution"
description: "Comprends pourquoi on utilise NumPy plutôt que Python natif pour analyser des données, grâce à la vectorisation des opérations."
show_toc: true
parent: "1.2 Numpy Vs Python"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-2-numpy-vs-python/blob/main/challenge.ipynb). Ce n'est pas la seule possible, mais elle fonctionne !

Toutes les solutions NumPy supposent que la bibliothèque est importée :

```python
import numpy as np
```

## Mission 1

> Considering the object below, we want to calculate the sum for each row. Find a way to return the sums of the 4 rows in a list, coding in Python. You must have 4 values in this list.

**En Python**

```python
my_list = [
           [12,5],
           [8,32],
           [25,6],
           [7,14]
]

sums = []
for row in my_list:
    # chaque ligne contient 2 nombres : on additionne les deux
    sums.append(row[0] + row[1])

print(sums)
# [17, 40, 31, 21]
```

`sum(row)` aurait aussi fonctionné, et aurait l'avantage de marcher quel que soit le nombre de colonnes.

> Now do the same thing, but this time coding in NumPy.

**En NumPy**

```python
my_array = np.array(my_list)

# Solution 1 : on additionne la colonne 0 et la colonne 1, élément par élément
print((my_array[:, 0] + my_array[:, 1]).tolist())

# Solution 2 : on fait la somme le long de l'axe 1 (à travers les colonnes, donc ligne par ligne)
print(my_array.sum(axis=1).tolist())
# [17, 40, 31, 21]
```

`axis=1` signifie « on réduit l'axe des colonnes » : il reste une valeur par ligne. `.tolist()` convertit le tableau NumPy en liste Python, comme demandé. Avec `list()`, on obtient aussi une liste, mais ses éléments restent des entiers NumPy : `print()` affiche alors `[np.int64(17), np.int64(40), …]` dans les versions récentes de NumPy.

## Mission 2

> Find a way to return the sums of the 2 columns in a list, by coding in Python. You must have 2 values in this list.

**En Python**

```python
my_list = [
           [12,5],
           [8,32],
           [25,6],
           [7,14]
]

sum_col_0 = 0
sum_col_1 = 0
for row in my_list:
    sum_col_0 += row[0]   # premier élément de chaque ligne
    sum_col_1 += row[1]   # second élément de chaque ligne

print([sum_col_0, sum_col_1])
# [52, 57]
```

> Now do the same thing, but coding this time in NumPy. This time you have to propose 2 different solutions, coding in NumPy each time.

**En NumPy**

```python
my_array = np.array(my_list)

# Solution 1 : on sélectionne chaque colonne, puis on en fait la somme
print([int(np.sum(my_array[:, 0])), int(np.sum(my_array[:, 1]))])

# Solution 2 : on fait la somme le long de l'axe 0 (à travers les lignes, donc colonne par colonne)
print(my_array.sum(axis=0).tolist())
# [52, 57]
```

Cette fois, `axis=0` réduit l'axe des lignes : il reste une valeur par colonne.

## Mission 3

> This time, you will have to return the sum of all the elements included in the object below, coding in Python.

**En Python**

```python
my_list = [
           [12,5],
           [8,32],
           [25,6],
           [7,14]
]

total = 0
for row in my_list:
    for value in row:
        total += value

print(total)
# 109
```

> As you might expect, you'll have to do this by coding in NumPy. You can propose only one solution.

**En NumPy**

```python
my_array = np.array(my_list)

print(my_array.sum())
# 109
```

Sans argument `axis`, `sum()` additionne tous les éléments du tableau, quelle que soit sa forme. Il n'y a besoin d'aucune boucle : c'est la vectorisation.

## Mission 4

> Find a way to calculate the following statistical indicators using NumPy functions on the array below: mode, median, average, the range (the difference between max and min), standard deviation, variance, the different quantiles.

```python
array = np.array([5, 34, 74, 65, 98, 81, 34, 61, 9, 4, 27, 42, 42, 78, 34, 59, 56, 82, 55, 63])

# Mode : la valeur la plus fréquente.
# np.unique() renvoie les valeurs distinctes et, avec return_counts=True, leur nombre d'apparitions.
values, counts = np.unique(array, return_counts=True)
mode = values[np.argmax(counts)]
print("mode :", mode)

# Médiane
print("médiane :", np.median(array))

# Moyenne
print("moyenne :", np.mean(array))

# Étendue (range) : max - min
print("étendue :", np.max(array) - np.min(array))

# Écart-type
print("écart-type :", np.std(array))

# Variance
print("variance :", np.var(array))

# Quartiles (quantiles à 25 %, 50 % et 75 %)
print("quartiles :", np.quantile(array, [0.25, 0.5, 0.75]))
```

Résultat :

```
mode : 34
médiane : 55.5
moyenne : 50.15
étendue : 94
écart-type : 26.031279261688233
variance : 677.6274999999998
quartiles : [34.   55.5  67.25]
```

- NumPy n'a pas de fonction `mode()`. La combinaison `np.unique()` + `np.argmax()` donne la valeur qui apparaît le plus souvent (ici 34, présent 3 fois). Si plusieurs valeurs étaient à égalité, `np.argmax()` renverrait la plus petite. La bibliothèque SciPy propose aussi `scipy.stats.mode(array)`.
- Évite d'appeler tes variables `min`, `max` ou `range` : ce sont des fonctions intégrées de Python, que tu ne pourrais plus utiliser ensuite.
- `np.std()` et `np.var()` calculent l'écart-type et la variance « de population » (on divise par n). Pour la version « échantillon » (division par n - 1), ajoute `ddof=1`.
- `np.ptp(array)` (peak to peak) calcule directement l'étendue.
