Voici le [code](https://github.com/Alocrl/Dev2-perso/blob/main/bulletin.py) de mon projet afin de valider la compétence analyse-3. J'y ai ajouté une petite synthèse concernant la matière théorique des spécification.

## **Pré/post**

La programmation par contrat intègre les concepts de préconditions (pré) et de postconditions (post). Cette approche consiste à définir clairement le comportement d'une fonction en spécifiant les conditions préalables nécessaires à son exécution (pré) et les résultats attendus après son exécution (post). Les préconditions incluent l'état anticipé de l'objet lui-même (utilisant le mot-clé self) et, pour les autres paramètres, les types requis, avec des spécifications sur l'état attendu pour les objets de type "Object".

Concernant les postconditions, il est essentiel de détailler toutes les actions potentielles de la fonction. Les quatre cas typiques auxquels il faut      penser sont les suivants:

   *    Indiquer toute modification de l'état de l'objet (via le self) ou d'autres objets.

   *    Préciser le résultat renvoyé par la fonction, le cas échéant.

   *    Informer si la fonction modifie un fichier, y écrit, etc.

   *    Identifier les exceptions possibles et expliquer leurs causes éventuelles.

Exemples :

   Précondition : La fonction de manipulation de liste s'attend à recevoir une liste non vide comme argument.

   Postcondition : Après l'exécution de la fonction de tri, la liste doit être ordonnée de manière croissante.

## **Le self**

Le mot-clé self est utilisé en tant que paramètre dans les méthodes d'une classe dans le but de récupérer l'état de l'objet. Cela permet de manipuler cet état afin d'effectuer des opérations spécifiques.

## **Les exceptions**

Une exception est un signal émis par un programme pour indiquer la survenue d'une erreur ou d'un problème. Pour générer une exception, on utilise la syntaxe "raise ValueError("Message d'erreur")". Normalement, lorsqu'une exception est déclenchée, le programme s'arrête et informe l'utilisateur du problème.

Cependant, pour éviter une interruption brusque du programme, on peut intercepter le signal avec un bloc "try:" et "except ValueError:". En pratique, le code à l'intérieur du bloc "try:" s'exécutera en cas de signal émis par "raise ValueError("Message d'erreur")", et le programme vérifiera si une clause "except" correspond au type d'exception (dans ce cas, "ValueError"). Si les types correspondent, le code à l'intérieur du bloc "except" sera exécuté, puis le programme reprendra son exécution normale après le bloc "except".