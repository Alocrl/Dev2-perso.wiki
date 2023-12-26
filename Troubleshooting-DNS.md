### **Outils utilisés:**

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
Après avoir lancé la simulation et activé les services DHCP et DNS, nous procédons à un test de connectivité Internet avec le client1. Pour cela, nous utilisons la commande ping avec l'adresse IP 8.8.8.8. Une fois cette étape réussie, nous entreprenons un second test de connectivité en utilisant la commande ping avec une URL (www.google.com), ce qui oblige le client à passer par le serveur DNS pour vérifier son bon fonctionnement. Malheureusement, ce dernier test échoue, indiquant un problème lié au DNS.

![ping 8888](https://github.com/Alocrl/Dev2-perso/assets/146443967/fa171e59-2bc1-4160-b7ac-1d141f41a70a)

![ping google fail](https://github.com/Alocrl/Dev2-perso/assets/146443967/723a0266-b570-41cb-8e2e-e053ed9923ff)



Afin de déterminer à quel serveur DNS le client1 est connecté, nous examinons le fichier /etc/resolv.conf. Une observation attentive révèle qu'aucun serveur DNS n'a été attribué, suggérant que le serveur DHCP n'a pas fourni cette information.

### **Description du problème:**
Dans le but d'analyser le problème relatif au DNS, une approche consiste à recourir à Wireshark afin de vérifier si le serveur DHCP transmet toutes les informations réseau nécessaires lorsqu'un client sollicite une adresse IP, notamment l'adresse IP du serveur DNS. Pour ce faire, il est impératif de lancer une capture du réseau à l'aide de Wireshark et de renouveler la demande d'adresse IP auprès du serveur DHCP en utilisant la commande dhclient -r ensuite dhclient. Suite à cette démarche, l'analyse des données capturées avec Wireshark révèle de manière manifeste que le serveur DHCP ne transmet aucune information relative au DNS.

![wireshark dhcp](https://github.com/Alocrl/Dev2-perso/assets/146443967/02d2ef0c-0c83-4b05-add8-e4f0a235940a)


### **Proposition de solution:**
Pour résoudre ce problème où le serveur DHCP ne transmet pas l'IP du serveur DNS du réseau, il suffit d'ajouter la ligne suivante : option domain-name-servers 192.168.0.1; dans le fichier etc/dhcp/dhcpd.conf, au niveau des informations fournies par le serveur. Cette petite ligne de code permet de dire que l’IP du serveur DNS sur le réseau est 192.168.0.1. Après cela, nous avons rdémarrer la machine dhcp et effectué un nouveau ping depuis le client-1 vers www.google.com et celui ci a abouti.

![ping google reussi](https://github.com/Alocrl/Dev2-perso/assets/146443967/60cab6ca-2599-41e2-918a-da5fc114e946)


## **Situation 2**

### **Collecte des symptômes:** 

Après le démarrage de la simulation et des services DHCP, DNS, et SOA, j'ai procédé à un test rapide avec le client-1 pour confirmer sa connexion à Internet et vérifier le bon fonctionnement du serveur DNS en utilisant la commande ping avec l'adresse IP www.google.com. Par la suite, le client a signalé une difficulté d'accès au site intranet de l'entreprise. Afin de vérifier cette situation, j'ai effectué un ping vers le site www.formation.lab, et il semble qu'il y ait effectivement un problème de résolution pour cette URL spécifique.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/bea98d74-e596-42fa-a5bf-69b5f581f661)

Pour examiner plus en détail les réponses du DNS, j'ai lancé une capture Wireshark sur le réseau et renouvelé le ping pour analyser les réponses du DNS. Suite à cette opération, il est devenu évident que le DNS ne renvoie pas du tout l'adresse IP du serveur contenant l'intranet, mais plutôt quelque chose de complètement différent.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/75d6ced2-9804-49ee-892a-ad808c8912f5)

On peut aussi le voir avec la commande nslookup www.formation.lab que le serveru DNS ne répond pas avec l’adresse IP du server www de l’intranet.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/b2030e0c-c730-4a8a-8eb5-ee731b6f1c73)

### **Description du problème:**
Nous pouvons constater ici que le DNS ne nous répond pas du tout avec la bonne adresse IP, comme s'il n'avait pas été configuré pour la zone formation.lab. Une zone qui devrait renvoyer la requête vers le SOA qui dira quel adresse IP répondre.

### **Proposition de solution:**
Pour résoudre ce souci, on va devoir modifier la configuration du serveur DNS pour lui ajouter la zone formation.lab qui va rediriger la requête vers le serveur SOA, afin que celui-ci puisse bien traiter la demande et rendre la bonne adresse IP demandée. Le fichier à modifier est le etc/bind/named.conf, et nous devons y rajouter ce bout de code qui va indiquer que toute requête vers cette zone sera redirigée vers le SOA qui est en 192.168.0.2 : 

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/ab292179-4263-47b2-aab2-215b3203ba6d)

Une fois fait cela, on peut relancer le serveur DNS avec la commande named -g, pour ensuite refaire un ping avec le client vers l’intranet : 

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/f35a29b6-c2a3-47ee-a25e-fd1401c49ec7)

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/4deb7166-ac34-42d1-96ab-591e595e58f3)

On peut donc réanalyser la requête avec Wireshrark, et on peut donc voir que le DNS répond bel et bien avec l’IP de sur serveur www de l’intranet. 

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/9b7efb7f-13fd-48f2-a23e-de49d17ad4b8)

## **Situation 3**