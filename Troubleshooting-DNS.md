Nom: CHARLIER

Prénom: Aloïs

Date: 27/12/2023

Classe: 2TL2


### **Outils utilisés**:

1. **Ifconfig:** La commande ifconfig affiche les informations sur les interfaces réseau de votre système, y compris les adresses IP, les adresses MAC, et d'autres paramètres. Cela peut être utile pour vérifier si l'interface réseau de votre machine a l'adresse IP correcte et si elle est en état de fonctionnement.

![ifconfig](https://github.com/Alocrl/Dev2-perso/assets/146443967/db575037-9efd-4e3b-9c38-ae59e84c14b9)


2. **Ping:** La commande ping est utilisée pour vérifier la connectivité entre l'hôte local et une adresse IP distante. Dans le contexte du dépannage DNS, ping peut être utilisé pour vérifier si une machine distante est accessible via son adresse IP ou si l'hôte à accès à internet. Ping utilise l'adresse IP directe, pas le nom de domaine.

![ping google reussi](https://github.com/Alocrl/Dev2-perso/assets/146443967/b0ef455b-6c7c-4da0-9826-919b57e6bbda)


3. **Dig:**
La commande dig permet d'interroger les serveurs DNS pour obtenir des informations sur les enregistrements DNS d'un domaine spécifique. Cela peut être très utile pour diagnostiquer des problèmes liés à la résolution de noms.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/6cc89078-d0b9-4759-bd8e-6f7fec89c89f)

4. **Wireshark:**
Cette application permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans les protocoles applicatifs. Mon Utilisation : J'ai utiliser wireshark pour analyser les informations que fessait passer le serveur DHCP au client1 et remarquer qu'il y a pas l'adresse IP du serveur DNS. 

![wireshark](https://github.com/Alocrl/Dev2-perso/assets/146443967/55f2d85b-b79a-4659-8f23-c5c2e362c853)


## **Situation 1**

### **Collecte des symptômes:** 
Après avoir lancé la simulation et activé les services DHCP et DNS, je procède à un test de connectivité Internet avec le client1. Pour cela, j'utilise la commande ping avec l'adresse IP 8.8.8.8. Une fois cette étape réussie, j'entreprends un second test de connectivité en utilisant la commande ping avec une URL (www.google.com), ce qui oblige le client à passer par le serveur DNS pour vérifier son bon fonctionnement. Malheureusement, ce dernier test échoue, indiquant un problème lié au DNS.

![ping 8888](https://github.com/Alocrl/Dev2-perso/assets/146443967/fa171e59-2bc1-4160-b7ac-1d141f41a70a)

![ping google fail](https://github.com/Alocrl/Dev2-perso/assets/146443967/723a0266-b570-41cb-8e2e-e053ed9923ff)



Afin de déterminer à quel serveur DNS le client1 est connecté, j'examine le fichier /etc/resolv.conf. Une observation attentive révèle qu'aucun serveur DNS n'a été attribué, suggérant que le serveur DHCP n'a pas fourni cette information.

### **Description du problème:**
Dans le but d'analyser le problème relatif au DNS, une approche consiste à recourir à Wireshark afin de vérifier si le serveur DHCP transmet toutes les informations réseau nécessaires lorsqu'un client sollicite une adresse IP, notamment l'adresse IP du serveur DNS. Pour ce faire, il est impératif de lancer une capture du réseau à l'aide de Wireshark et de renouveler la demande d'adresse IP auprès du serveur DHCP en utilisant la commande dhclient -r ensuite dhclient. Suite à cette démarche, l'analyse des données capturées avec Wireshark révèle de manière manifeste que le serveur DHCP ne transmet aucune information relative au DNS.

![wireshark dhcp](https://github.com/Alocrl/Dev2-perso/assets/146443967/02d2ef0c-0c83-4b05-add8-e4f0a235940a)


### **Proposition de solution:**
Pour résoudre ce problème où le serveur DHCP ne transmet pas l'IP du serveur DNS du réseau, il suffit d'ajouter la ligne suivante : option domain-name-servers 192.168.0.1; dans le fichier etc/dhcp/dhcpd.conf, au niveau des informations fournies par le serveur. Cette petite ligne de code permet de dire que l’IP du serveur DNS sur le réseau est 192.168.0.1. Après cela, nous avons rdémarrer la machine dhcp et effectué un nouveau ping depuis le client-1 vers www.google.com et celui ci a abouti.

![ping google reussi](https://github.com/Alocrl/Dev2-perso/assets/146443967/60cab6ca-2599-41e2-918a-da5fc114e946)


## **Situation 2**

### **Collecte des symptômes:** 

Après le démarrage de la simulation et des services DHCP, DNS, et SOA, j'ai procédé à un test rapide avec le client1 pour confirmer sa connexion à Internet et vérifier le bon fonctionnement du serveur DNS en utilisant la commande ping avec l'adresse IP www.google.com. Par la suite, le client a signalé une difficulté d'accès au site intranet de l'entreprise. Afin de vérifier cette situation, j'ai effectué un ping vers le site www.formation.lab, et il semble qu'il y ait effectivement un problème de résolution pour cette URL spécifique.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/bea98d74-e596-42fa-a5bf-69b5f581f661)

Afin d'approfondir l'analyse des réponses DNS, j'ai initié une capture Wireshark sur le réseau et répété le ping pour scruter les réponses du DNS. Cette démarche a clairement révélé que le DNS ne renvoyait pas l'adresse IP du serveur hébergeant l'intranet, mais plutôt une information totalement différente.
![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/75d6ced2-9804-49ee-892a-ad808c8912f5)

On peut aussi le voir avec la commande nslookup www.formation.lab que le serveru DNS ne répond pas avec l’adresse IP du server www de l’intranet.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/b2030e0c-c730-4a8a-8eb5-ee731b6f1c73)

### **Description du problème:**
Il est évident dans cette observation que le DNS ne fournit pas l'adresse IP correcte, donnant l'impression qu'il n'est pas configuré pour la zone formation.lab. En théorie, cette zone devrait aiguiller la requête vers le SOA, qui détermine quelle adresse IP doit être renvoyée en réponse. Cependant, le comportement actuel du DNS suggère qu'il peut y avoir une configuration incorrecte ou une absence de liaison adéquate entre le serveur DNS et la zone SOA pour la résolution de noms dans la zone formation.lab.

### **Proposition de solution:**
Afin de remédier à ce problème, il est nécessaire de modifier la configuration du serveur DNS pour inclure la zone formation.lab. Cela permettra de diriger les requêtes vers le serveur SOA, assurant ainsi un traitement adéquat de la demande et la fourniture de la bonne adresse IP sollicitée. La modification doit être apportée dans le fichier etc/bind/named.conf, en ajoutant le code suivant qui spécifie que toute requête vers cette zone doit être redirigée vers le SOA, dont l'adresse est 192.168.0.2 :

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/ab292179-4263-47b2-aab2-215b3203ba6d)

Une fois fait cela, on peut relancer le serveur DNS avec la commande named -g, pour ensuite refaire un ping avec le client vers l’intranet. On remarque alors que la connexion se passe bien et on peut le vérifier aussi avec la commande nslookup qui nous renvoie bien avec l'adresse IP du serveur www. 

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/f35a29b6-c2a3-47ee-a25e-fd1401c49ec7)

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/4deb7166-ac34-42d1-96ab-591e595e58f3)

Ainsi, nous pouvons réexaminer la requête à l'aide de Wireshark, ce qui nous permet de constater que le DNS répond correctement avec l'adresse IP du serveur www de l'intranet. Cette observation confirme que la modification apportée à la configuration du serveur DNS, notamment l'ajout de la zone formation.lab redirigeant les requêtes vers le serveur SOA, a réglé le problème.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/9b7efb7f-13fd-48f2-a23e-de49d17ad4b8)

## **Situation 3**

### **Collecte des symptômes:** 
Suite au démarrage de la simulation et à l'activation des services DHCP et DNS, lors de la tentative de mise en route du serveur SOA, il est apparu que la zone formation.lab n'a pas pu s'initialiser correctement. Ce constat suggère un problème potentiel lié à la configuration ou au fonctionnement du serveur SOA dans le contexte de la zone formation.lab.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/4e684494-0463-4e26-99ff-7ca7d575d501)

### **Description du problème:**
Suite à cela, j'ai examiné le fichier contenant la zone dans etc/bind/formation.lab. Après analyse, j'ai remarqué quelques petites erreurs. La première était l'abscence de point à la fin du domaine. Ce point est crucial pour indiquer à la zone que le domaine est terminé. La deuxième erreur était à la ligne @ IN MX 10 mail, il est important de préciser le nom complet du domaine donc, la ligne doit être modifiée par ceci: @ IN MX 10 mail.formation.lab..

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/0ea36dc5-e8a5-455a-81b1-1c288a500355)

### **Proposition de solution:**
Lorsque l'on modifie ces derniers point dans le fichier, on peut relancer le SOA grâce à la commande named -g et on peut s'appercevoir qu'il démarre correctement.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/a818df95-ace3-4c9b-9b56-272785a5257b)


On peut aussi vérifier grâce à la commande nslookup effectuée sur le client et grâce à un ping pour vérifier la connectivité.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/8df0b963-26ec-45ed-947e-6ac8ef804142)

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/5b7c2332-59df-4af3-9698-9586127dd1c1)

