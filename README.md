---
title: "1.2 Numpy Vs Python"
description: "Comprends pourquoi on utilise NumPy plutôt que Python natif pour analyser des données, grâce à la vectorisation des opérations."
show_toc: true
---

## Introduction

Dans cette ressource, tu vas découvrir pourquoi on n'utilise pas directement la librairie Python standard pour faire de l'analyse de données. Tu as peut-être déjà remarqué que manipuler des données avec Python pur peut devenir rapidement fastidieux et lent lorsque les volumes augmentent. C'est là que NumPy entre en jeu, offrant des performances nettement supérieures et une syntaxe adaptée aux opérations sur des ensembles de données.

## Objectifs

- ✅ Comprendre pourquoi NumPy plutôt que Python pour analyser les données
- ✅ Comprendre la vectorisation des opérations
- ✅ Coder des missions identiques en NumPy et en Python
- ✅ Mesurer et comparer les performances entre Python et NumPy

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.1 Numpy : Introduction"](https://simplonco.github.io/data-1-1-numpy-introduction/)

## Connaissances théoriques

### NumPy, une sous-couche de Pandas

En effet, tu découvres aujourd'hui **NumPy**, puis **Pandas** dans quelques jours. Ces deux librairies sont très liées, car NumPy est une sous-couche de Pandas. Ce qui veut dire que, lorsque tu utiliseras la librairie Pandas, tu rencontreras beaucoup de similitudes avec NumPy.

L'écosystème Python pour la data science peut être vu comme une pile de technologies complémentaires :

1. **NumPy** : Le socle fondamental, fournissant les structures de données optimisées (ndarray) et les opérations mathématiques vectorisées
2. **Pandas** : Construit sur NumPy, ajoute des structures de données plus riches (DataFrame, Series) et des fonctionnalités spécifiques à l'analyse de données
3. **Matplotlib/Seaborn** : Pour la visualisation, s'appuie sur NumPy et Pandas
4. **SciPy** : Pour des calculs scientifiques avancés, utilise NumPy comme base
5. **Scikit-learn** : Pour le machine learning, s'appuie sur toutes les couches précédentes

![](images/ecosysteme-python-data-science.png)

Source : Jake VanderPlas, conférence PyCon 2017

Cette architecture en couches permet à chaque bibliothèque de se concentrer sur ce qu'elle fait le mieux, tout en réutilisant les fonctionnalités des couches inférieures. Par exemple, un DataFrame Pandas stocke ses données dans des tableaux NumPy, ce qui lui permet de bénéficier des optimisations de NumPy tout en ajoutant ses propres fonctionnalités.

Mais aujourd'hui, concentrons-nous sur les différences entre Python et NumPy, en ce qui concerne l'analyse de données.

### La vectorisation des opérations

En Python natif, lorsqu'on souhaite manipuler des données dans un tableau (une liste de listes), on utilise généralement des boucles pour parcourir les éléments un par un. Prenons un exemple simple :

```python
# On a ici une liste, qui contient plusieurs listes, avec à chaque fois 4 éléments dans ses sous-listes.
data_list = [
             [0, 1, 2, 3],
             [10, 11, 12, 13],
             [20, 21, 22, 23],
             [30, 31, 32, 33],
             [40, 41, 42, 43]
]

# On crée une liste vide, qui récupérera toutes les valeurs du tableau data_list
selection = []

# Une première boucle pour itérer sur les sous-listes
for row in data_list:
  # Une boucle imbriquée pour rentrer à l'intérieur de chacune des sous-listes
  for i in row:
    # On ajoute chaque valeur à notre liste vide.
    selection.append(i)

print(sum(selection))  # Résultat: 430
```

Ce processus fonctionne très bien pour de petits ensembles de données. Cependant, quand on se retrouve avec un très grand tableau (comme une base de données réelle), cette approche peut prendre énormément de temps.

Regardons comment accomplir la même tâche avec NumPy :

```python
# On importe notre librairie NumPy
import numpy as np

# On convertit notre liste de listes (Python) en tableau NumPy (ndarray)
# pour pouvoir utiliser les fonctions et méthodes de NumPy
data_np = np.array(data_list)

# On calcule la somme de tous les éléments du tableau en une seule opération
result = np.sum(data_np)
print(result)  # Résultat: 430
```

Avec NumPy, la somme est calculée en une seule opération, sans avoir besoin de boucles explicites. C'est ce qu'on appelle la **vectorisation**.

### Pourquoi la vectorisation est plus rapide ?

Car Python, avec son système de boucle, fonctionne comme si on réalisait des opérations en **série**, donc les unes après les autres. Pour chaque élément du tableau, Python doit :

1. Récupérer l'élément
2. Effectuer l'opération
3. Stocker le résultat
4. Passer à l'élément suivant

C'est pour pallier cette lourdeur qu'intervient NumPy !

En effet, NumPy, plutôt que de faire des opérations en série (donc des boucles) pour manipuler des données, utilise la **vectorisation** des opérations. Ceci permet de réaliser des opérations non plus en série, mais en **parallèle**.

Comme on peut le voir dans le schéma ci-dessous :

![](images/operations-serie-vs-parallele.png)

Cette différence fondamentale s'explique par plusieurs facteurs :

1. **Code optimisé en C** : Les opérations NumPy sont implémentées en C, beaucoup plus rapide que Python pour les calculs
2. **Mémoire contiguë** : Les tableaux NumPy stockent les données de manière contiguë en mémoire, contrairement aux listes Python
3. **Opérations SIMD** : NumPy utilise des instructions SIMD (Single Instruction, Multiple Data) du processeur quand c'est possible
4. **Moins de vérifications dynamiques** : Les tableaux NumPy étant homogènes (tous les éléments du même type), NumPy évite les vérifications de type à chaque opération

Pour illustrer cette différence de performance, comparons le temps d'exécution pour une opération simple sur un grand tableau :

```python
import time
import numpy as np

# Création d'un grand ensemble de données
size = 10_000_000
data_list = list(range(size))  # Liste Python
data_np = np.array(data_list)  # Tableau NumPy

# Version Python (avec boucle)
start_time = time.time()
result_py = 0
for x in data_list:
    result_py += x
python_time = time.time() - start_time
print(f"Python: {python_time:.6f} secondes")

# Version NumPy (vectorisée)
start_time = time.time()
result_np = np.sum(data_np)
numpy_time = time.time() - start_time
print(f"NumPy: {numpy_time:.6f} secondes")

# Comparaison
print(f"NumPy est {python_time / numpy_time:.1f} fois plus rapide!")
```

Sur un ordinateur typique, NumPy peut être entre 10 et 100 fois plus rapide pour cette opération simple !

### Opérations vectorisées : exemples concrets

Voyons quelques exemples concrets d'opérations vectorisées avec NumPy versus Python natif.

#### Exemple 1 : Élévation au carré de chaque élément

```python
# Python natif
def square_python(data):
    result = []
    for x in data:
        result.append(x ** 2)
    return result

# NumPy vectorisé
def square_numpy(data):
    return data ** 2

# Comparaison
data = list(range(1000))
data_np = np.array(data)

# Mesure du temps Python
start = time.time()
result_py = square_python(data)
time_py = time.time() - start

# Mesure du temps NumPy
start = time.time()
result_np = square_numpy(data_np)
time_np = time.time() - start

print(f"Python: {time_py:.6f} secondes")
print(f"NumPy: {time_np:.6f} secondes")
print(f"NumPy est {time_py / time_np:.1f} fois plus rapide")
```

#### Exemple 2 : Filtrage de données

```python
# Python natif
def filter_python(data, threshold):
    result = []
    for x in data:
        if x > threshold:
            result.append(x)
    return result

# NumPy vectorisé
def filter_numpy(data, threshold):
    return data[data > threshold]

# Données aléatoires
data = [np.random.random() for _ in range(1000000)]
data_np = np.array(data)
threshold = 0.5

# Mesure du temps Python
start = time.time()
result_py = filter_python(data, threshold)
time_py = time.time() - start

# Mesure du temps NumPy
start = time.time()
result_np = filter_numpy(data_np, threshold)
time_np = time.time() - start

print(f"Python: {time_py:.6f} secondes")
print(f"NumPy: {time_np:.6f} secondes")
print(f"NumPy est {time_py / time_np:.1f} fois plus rapide")
```

#### Exemple 3 : Opérations sur matrices

```python
# Multiplier chaque élément d'une matrice par 2

# Python natif
def multiply_by_2_python(matrix):
    result = []
    for row in matrix:
        new_row = []
        for item in row:
            new_row.append(item * 2)
        result.append(new_row)
    return result

# NumPy vectorisé
def multiply_by_2_numpy(matrix):
    return matrix * 2

# Matrice 100x100
python_matrix = [[i + j for i in range(100)] for j in range(100)]
numpy_matrix = np.array(python_matrix)

# Mesure du temps Python
start = time.time()
result_py = multiply_by_2_python(python_matrix)
time_py = time.time() - start

# Mesure du temps NumPy
start = time.time()
result_np = multiply_by_2_numpy(numpy_matrix)
time_np = time.time() - start

print(f"Python: {time_py:.6f} secondes")
print(f"NumPy: {time_np:.6f} secondes")
print(f"NumPy est {time_py / time_np:.1f} fois plus rapide")
```

### Comparaison de performances Python vs NumPy

Pour bien comprendre l'impact de la vectorisation sur les performances, réalisons quelques benchmarks plus détaillés.

#### Benchmark 1 : Addition de vecteurs

Comparons l'addition élément par élément de deux vecteurs :

```python
import numpy as np
import time

def add_python(a, b):
    result = []
    for i in range(len(a)):
        result.append(a[i] + b[i])
    return result

def add_numpy(a, b):
    return a + b

# Tailles croissantes
sizes = [1000, 10000, 100000, 1000000, 10000000]
python_times = []
numpy_times = []

for size in sizes:
    # Génération de données
    a_py = list(range(size))
    b_py = list(range(size))
    a_np = np.array(a_py)
    b_np = np.array(b_py)

    # Mesure Python
    start = time.time()
    result_py = add_python(a_py, b_py)
    py_time = time.time() - start
    python_times.append(py_time)

    # Mesure NumPy
    start = time.time()
    result_np = add_numpy(a_np, b_np)
    np_time = time.time() - start
    numpy_times.append(np_time)

    print(f"Taille {size}:")
    print(f"  Python: {py_time:.6f} secondes")
    print(f"  NumPy: {np_time:.6f} secondes")
    print(f"  Ratio: NumPy est {py_time/np_time:.1f}x plus rapide")
```

#### Benchmark 2 : Multiplication matricielle

Comparons la multiplication de matrices :

```python
def matrix_multiply_python(A, B):
    n = len(A)
    m = len(B[0])
    p = len(B)
    C = [[0 for _ in range(m)] for _ in range(n)]

    for i in range(n):
        for j in range(m):
            for k in range(p):
                C[i][j] += A[i][k] * B[k][j]
    return C

def matrix_multiply_numpy(A, B):
    return A @ B  # On utilise @ pour la multiplication matricielle

# Tailles des matrices
sizes = [10, 50, 100, 200, 500]
python_times = []
numpy_times = []

for size in sizes:
    # Création de matrices carrées size x size
    A_py = [[np.random.random() for _ in range(size)] for _ in range(size)]
    B_py = [[np.random.random() for _ in range(size)] for _ in range(size)]
    A_np = np.array(A_py)
    B_np = np.array(B_py)

    # Mesure Python
    start = time.time()
    result_py = matrix_multiply_python(A_py, B_py)
    py_time = time.time() - start
    python_times.append(py_time)

    # Mesure NumPy
    start = time.time()
    result_np = matrix_multiply_numpy(A_np, B_np)
    np_time = time.time() - start
    numpy_times.append(np_time)

    print(f"Matrices {size}x{size}:")
    print(f"  Python: {py_time:.6f} secondes")
    print(f"  NumPy: {np_time:.6f} secondes")
    print(f"  Ratio: NumPy est {py_time/np_time:.1f}x plus rapide")
```

Pour les grandes matrices, NumPy peut être des centaines, voire des milliers de fois plus rapide !

### Cas d'utilisation avancés

La vectorisation ne se limite pas aux opérations arithmétiques simples. Voici quelques cas d'utilisation plus avancés où NumPy brille particulièrement :

#### Analyse statistique

```python
# Générer des données aléatoires suivant une loi normale
data = np.random.normal(loc=0, scale=1, size=1000000)

# Calculer plusieurs statistiques en une fois
mean = np.mean(data)
median = np.median(data)
std_dev = np.std(data)
min_val = np.min(data)
max_val = np.max(data)
percentiles = np.percentile(data, [25, 50, 75])

print(f"Moyenne: {mean:.4f}")
print(f"Médiane: {median:.4f}")
print(f"Écart-type: {std_dev:.4f}")
print(f"Min: {min_val:.4f}")
print(f"Max: {max_val:.4f}")
print(f"Quartiles: {percentiles}")
```

#### Traitement d'images

```python
# Créer une matrice 100x100 simulant une image en niveaux de gris
image = np.random.randint(0, 256, size=(100, 100), dtype=np.uint8)

# Appliquer un flou (moyenne mobile 3x3) - en Python pur, cela nécessiterait
# plusieurs boucles imbriquées
# En NumPy, on peut utiliser la convolution:
kernel = np.ones((3, 3)) / 9  # Noyau de convolution pour le flou moyen
# Cette opération serait complexe à écrire en Python pur
# Et requerrait au moins 3 boucles imbriquées
```

#### Finance quantitative

```python
# Simuler 1000 chemins de prix d'actions sur 252 jours (1 an de trading)
n_paths = 1000
n_days = 252
daily_returns = np.random.normal(loc=0.0001, scale=0.01, size=(n_days, n_paths))

# Convertir les rendements en prix (commençant à 100)
price_paths = 100 * np.cumprod(1 + daily_returns, axis=0)

# Calculer la Value-at-Risk à 95%
var_95 = np.percentile(price_paths[-1, :], 5)
print(f"VaR à 95% : {100 - var_95:.2f}%")
```

Dans la prochaine ressource, tu vas découvrir un autre gros avantage de NumPy par rapport à Python : la syntaxe pour sélectionner les données !

## Challenge

Crée une copie du notebook ci-après et réalise les missions qui s'y trouvent : [02\. Numpy Vs\. Python](https://colab.research.google.com/github/simplonco/data-1-2-numpy-vs-python/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

As you could see in the resource, one of the great strengths of NumPy are the vectorized operations. NumPy will not perform loops to do calculations, but rather perform operations in parallel.  
You can look at it this way:

* Python --> loop --> serial (actions one after the other)
* NumPy --> vectorized operation --> in parallel (actions next to each other)

### Mission 1

Considering the object below, we want to calculate the sum for each row.  
That is, return the sum of `12 + 5`, then `8 + 32` etc...  
Find a way to return the sums of the 4 rows in a list, coding in Python. You must have 4 values in this list.

```python
my_list = [
           [12,5],
           [8,32],
           [25,6],
           [7,14]
]
```

Now do the same thing, but this time coding in NumPy.  
Hint: you must first convert `my_list` to ndarray.

### Mission 2

Find a way to return the sums of the 2 columns in a list, by coding in Python. You must have 2 values in this list.

```python
my_list = [
           [12,5],
           [8,32],
           [25,6],
           [7,14]
]
```

Now do the same thing, but coding this time in NumPy.  
This time you have to propose 2 different solutions, coding in NumPy each time.

### Mission 3

This time, you will have to return the sum of all the elements included in the object below, coding in Python.

```python
my_list = [
           [12,5],
           [8,32],
           [25,6],
           [7,14]
]
```

As you might expect, you'll have to do this by coding in NumPy.  
You can propose only one solution. There is a very simple one, and a very effective one too.

### Mission 4

Find a way to calculate the following statistical indicators using NumPy functions on the array below.

- mode
- median
- average
- the range (the difference between max and min)
- standard deviation
- variance
- the different quantiles

```python
array = [5, 34, 74, 65, 98, 81, 34, 61, 9, 4, 27, 42, 42, 78, 34, 59, 56, 82, 55, 63]
```

### Critères de réussite

* Les exercices ont été correctement codés
* Chaque exercice comprend des commentaires expliquant ta démarche
* Les tests de performance montrent clairement la différence entre Python et NumPy

---

[Voir la solution](solution){:.alert-info}
