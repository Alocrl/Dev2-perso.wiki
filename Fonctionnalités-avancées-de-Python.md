## Les générateurs

### Qu'est ce qu'un générateur?

Un générateur constitue une méthode de gestion efficace de vastes ensembles de données en programmation, en évitant un gaspillage inutile de mémoire. Lorsqu'un générateur est invoqué, il génère les éléments de manière séquentielle grâce à une logique interne, éliminant ainsi la nécessité de stocker intégralement les données en mémoire. Un exemple courant de générateur est l'utilisation de l'expression range(), qui produit graduellement des nombres selon des paramètres prédéfinis (début, pas, fin), permettant de créer une séquence étendue sans saturer la mémoire.

### Qu'est ce que le yield?

Une approche plus sophistiquée dans l'utilisation des générateurs repose sur l'utilisation du mot-clé '_yield_'. Ce mécanisme permet de créer des fonctions génératrices, indiquant au programme de renvoyer un élément à la fois. Par exemple, si l'objectif est de générer une liste de nombres multiples de 7, au lieu de conserver toute la liste en mémoire, une fonction génératrice peut être mise en œuvre pour produire les nombres un par un jusqu'à une limite déterminée. Cette méthode évite une surcharge inutile de la mémoire, car la fonction génératrice génère uniquement un nombre à la fois, éliminant ainsi la nécessité de stocker l'ensemble dans une liste potentiellement longue.

Voici un exemple de code pour qui utilise yield pour créer des carrés parfait:

``` python
def generate_perfect_squares(start, limit):
    for x in range(start, limit):
        if int(x**0.5)**2 == x:
            yield x

for square in generate_perfect_squares(1, 20):
    print(square)
```
 
## Les lambdas

### Qu'est-ce qu'une lambda?

Une fonction lambda, est une fonction anonyme définie à l'aide du mot-clé '_lambda_'. Contrairement aux fonctions déclarées avec def, les lambdas sont généralement utilisées pour des opérations simples et ponctuelles. Elles sont souvent employées lorsqu'une fonction temporaire est nécessaire, et leur syntaxe concise les rend idéales pour des expressions courtes.

### Syntaxe et utilisation

La syntaxe de base d'une lambda est la suivante : lambda arguments : expression. Les lambdas peuvent prendre n'importe quel nombre d'arguments, mais l'expression doit être une seule. Elles sont souvent utilisées en conjonction avec des fonctions comme map(), filter(), et sorted() pour effectuer des opérations sur des collections de données de manière concise.

Voici un exemple d'utilisation d'une lambda avec map() pour doubler chaque élément d'une liste :

``` python
numbers = [1, 2, 3, 4, 5]
doubled_numbers = list(map(lambda x: x * 2, numbers))
print(doubled_numbers)
```
