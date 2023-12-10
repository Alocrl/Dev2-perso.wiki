Voici la page wiki dédiée à la présentation du TP9 qui consiste à faire des tests unitaires sur la classe Fraction du TP7.

Vous trouverez ici:
1. [La classe Fraction](https://github.com/Alocrl/Dev2-perso/blob/main/TP9/classFraction.py) 
2. [L'excel contenant les test effectués](https://github.com/Alocrl/Dev2-perso/blob/main/TP9/test_tp9.xlsx)
3. [Les tests de la classe Fraction](https://github.com/Alocrl/Dev2-perso/blob/main/TP9/test_classFraction.py)

Explication du code coverage:

Le code coverage est la quantitée de code couvert par les tests unitaires, il peut s'effectuer sur un fichier ou sur un projet entier. Le pourcentage indiqué par ce test ne représente que le pourcentage de ligne par lequel le code est passé au moins une fois donc, un code coverage de 100% ne veut pas forcément dire que le code est totalement testé et qu'il n'y a pas de bug. Pour savoir si notre code fonctionne, nous devons effectuer des test unitaires dans tous les cas possible et prévoir les bugs. 

Dans la cadre de ce projet ci, je n'ai un code coverage que de 51% car je ne test que les méthodes obligatoires, le reste des pourcentages est les autres méthodes et ce qui est exécuté dans le _"if __name__ == "__main__":"_ qui se lance uniquement si on exécute ce propre fichier. Nous pouvons facilement distinguer quelle partie du code est couverte par la code coverage grâce à un bande de couleur qui si situe à gauche de l'écran, si la bande est verte alors, le code est couvert si elle est rouge, il ne l'est pas. 