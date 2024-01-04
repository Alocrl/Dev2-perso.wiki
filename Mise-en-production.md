Afin de mettre de mettre en production ma calculatrice en ligne de commande, j'ai utilisé pyinstaller avec des logs adéquats afin d'avoir un package qui contient le nécessaire pour utiliser mon application et des logs en cas de problèmes.

## PyInstaller
PyInstaller est un module Python qui permet de convertir un script ou un programme Python en un exécutable, simplifiant ainsi la distribution et l'exécution sur diverses plates-formes telles que Linux et Windows. Il automatise également la gestion des dépendances, prenant en charge les packages Python et leurs versions.

Pour comprendre le fonctionnement de PyInstaller, on peut commencer par expliquer les commandes nécessaires pour transformer un projet en un exécutable, tout en détaillant les paramètres disponibles. Ensuite, il est utile d'expliquer les fichiers générés par PyInstaller lors de son exécution, soulignant comment il consolide toutes les dépendances requises dans un unique fichier exécutable.

Tout d'abord, il faut installer ou mettre à jour pyinstaller grâce à la commande `pip install --upgrade pyinstaller`. Après cela, il suffit de faire la commande `pyinstaller calculator_CLI.py`.  Cette commande va créer un exécutable du fichier calculator_CLI.py dans un dossier Dist/calculator_CLI.exe.

Les principaux paramètres que l'on peut mettre à cette commande sont:

*    --onefile: consolide tous les fichiers nécessaires à l'exécution de l'exécutable dans un seul fichier, simplifiant ainsi le transport de l'application.

*    --windowed: lance l'exécutable sans ouvrir une console visuelle, ce qui est particulièrement utile pour les applications dotées d'une interface graphique.

*    --icon: permet d'ajouter une icône personnalisable à l'exécutable, offrant une personnalisation visuelle lors de l'utilisation de l'application.
*    --add-data: Pour inclure des fichiers de données supplémentaires ou répertoires contenant des fichiers de données à ajouter à l'application. La valeur de l'argument doit être sous la forme de "source:dest_dir", où source est le chemin du fichier (ou du répertoire) à collecter, dest_dir est le répertoire de destination par rapport au répertoire principal de l'application, et les deux chemins sont séparés par un deux-points. Pour placer un fichier dans le répertoire principal de l'application, on utilise "." comme dest_dir. Cette option peut être utilisée plusieurs fois. 

voici un exemple un peu lourd mais qui comprends tous les paramètres repris ci-dessus: 

pyinstaller --onefile --windowed --icon=mon_icone.ico --add-data "source:./dest_dir" mon_script.py

Lors de l'exécution de la commande `pyinstaller calculator_CLI.py`, plusieurs fichiers et dossiers sont générés pour faciliter le processus de création de l'exécutable. Parmi eux, trois éléments principaux se distinguent :

* Premièrement, le dossier build est créé pour servir d'espace de travail temporaire pendant la génération de l'exécutable. Il contient des fichiers intermédiaires et est principalement utilisé par pyinstaller pendant le processus de construction.

* Deuxièmement, le dossier dist est généré pour stocker l'exécutable final qui a été créé. C'est dans ce répertoire que l'on trouvera le fichier exécutable autonome prêt à être distribué et exécuté sur différentes plateformes.

* Troisièmement, un fichier portant le nom du fichier transformé en exécutable, suivi de l'extension .spec, est également créé. Ce fichier contient tous les paramètres et les configurations que pyinstaller a suivis pour générer l'exécutable. Il offre une visibilité sur les détails de la configuration utilisée lors du processus de conversion.

## Les logs

Afin de configurer des logs adéquats, nous pouvons utiliser le package logging.

Le module logging est une bibliothèque intégrée de Python qui fournit des fonctionnalités de logging flexibles et puissantes. L'objectif principal de ce module est de permettre l'enregistrement d'informations pertinentes lors de l'exécution d'une application, ce qui peut être utile pour le débogage, la surveillance et l'analyse des performances.

Pour configurer cela, j'ai employé la commande logging.basicConfig() en spécifiant plusieurs paramètres dans mon projet. Voici comment j'ai utilisé la commande : `logging.basicConfig(filename='calculator.log', encoding='utf-8', level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s : %(message)s', datefmt='%m/%d/%Y %I:%M:%S %p')`


* filename='calculator.log' : Spécifie le chemin du fichier dans lequel les journaux seront enregistrés.
* encoding='utf-8' : Définit l'encodage du fichier journal pour assurer une gestion appropriée des caractères spéciaux.
* level=logging.DEBUG: Fixe le niveau de gravité des messages enregistrés dans les logs. Ici, j'ai choisi le niveau DEBUG, ce qui signifie que seuls les messages ayant un niveau DEBUG ou supérieur seront enregistrés.
* format='%(asctime)s %(levelname)s : %(message)s': Ce paramètre détermine le format dans lequel les logs seront enregistrés. Dans mon cas, j'ai choisi d'inclure le timestamp (asctime), le niveau de gravité du message (levelname), et le message lui-même.
* datefmt='%m/%d/%Y %I:%M:%S %p' : Ce paramètre spécifie le format de la date et de l'heure qui seront inclus dans les logs.

Comme mentionné précédemment avec le paramètre level=logging.DEBUG, nos logs peuvent présenter divers niveaux de gravité. Il en existe cinq: debug, info, warning, error et critical. Chacun de ces niveaux offre des informations spécifiques, comme décrit ci-dessous :

* DEBUG : Fournit des informations détaillées, généralement utiles uniquement lors du diagnostic d'un problème.

* INFO : Confirme que tout fonctionne comme prévu, offrant des informations sur le bon déroulement du programme.

* WARNING : Indique qu'une situation inattendue s'est produite ou signale la possibilité d'un problème dans un futur proche, comme par exemple un avertissement de "faible espace disque". Le logiciel continue de fonctionner normalement malgré cette indication.

* ERROR : Révèle un problème plus sérieux, indiquant que le logiciel n'a pas pu accomplir une tâche prévue.

* CRITICAL : Signale une erreur critique, suggérant que le programme lui-même pourrait être dans l'incapacité de continuer à fonctionner. Ce niveau est réservé aux situations extrêmement graves.

Dans mon programme j'ai installer des logs à ma classe "Calculator", j'ai utiliser beaucoup de logs de debug pour signifier que le calcul s'est bien effectué et montre le résultat, les logs d'info indique si on est bien entré/sorti dela calculette et les logs d'erreur sont utiliser lorsqu'un calcul a généré une erreur.

 