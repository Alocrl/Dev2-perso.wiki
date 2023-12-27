Nom: CHARLIER

Prénom: Aloïs

Date: 27/12/2023

Classe: 2TL2


### **Outils utilisés**:

1. **Ifconfig:** La commande ifconfig affiche les informations sur les interfaces réseau de votre système, y compris les adresses IP, les adresses MAC, et d'autres paramètres. Cela peut être utile pour vérifier si l'interface réseau de votre machine a l'adresse IP correcte et si elle est en état de fonctionnement.


2. **Ping:** La commande ping est utilisée pour vérifier la connectivité entre l'hôte local et une adresse IP distante. Dans le contexte du dépannage DNS, ping peut être utilisé pour vérifier si une machine distante est accessible via son adresse IP ou si l'hôte à accès à internet. Ping utilise l'adresse IP directe, pas le nom de domaine.

4. **Wireshark:**
Cette application permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans les protocoles applicatifs. Mon Utilisation : J'ai utiliser wireshark pour analyser les informations que fessait passer le serveur DHCP au client1 et remarquer qu'il y a pas l'adresse IP du serveur DNS. 

![wireshark](https://github.com/Alocrl/Dev2-perso/assets/146443967/55f2d85b-b79a-4659-8f23-c5c2e362c853)


## **Situation 1**

### **Collecte des symptômes:** 
Après avoir lancé la simulation et activé les services DHCP, DNS et mail, je procède à un test de connectivité du client 1 vers le serveur mail pour voir s'il sait le joindre. Le ping fonctionne donc je me connecte à l'utilisateur grâce à mutt. Je remarque que je suis bien connecté à la boite mail et que je sais lire les mails reçu mais lorsque j'essaie d'envoyer un mail, le mail ne s'envoit pas.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/30450b45-1780-4501-9a34-4be8a679c013)

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/a93b2afa-cca4-45db-9ed0-7b85315fd198)


Afin de comprendre pourquoi, je lance une trame wireshark et je recommence l'opération. Je constate lors de l'analyse de la trame qu'il y a une réponse 554 (transaction failed) lors de la réception du message et que l'accès est refusé.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/cb22f72a-f2a6-42b2-8b37-4fcda3861dd9)

### **Description du problème:**
Le problème découle d'une incapacité à envoyer des courriers électroniques depuis le client vers le serveur mail. Bien que la connexion au serveur soit établie avec succès, l'envoi de courriels échoue, comme indiqué par la réponse 554 (transaction failed) observée lors de l'analyse des trames avec Wireshark. De plus, l'accès est refusé, suggérant un problème lié au protocole SMTP.

### **Proposition de solution:**
Comme le client sait se connecter à ses mails et les lire et grâce à la trame wireshark, je conclu que le problème vient du protocole SMTP. Je vais donc vérifier la configuration dans le serveur mail dans le fichier /etc/postfix/main.cf. Je remarque alors que l'addresse du réseau du main n'est pas bonne. Je la remplace par le bonne adresse et je relance le postfix grâce à la commande postfix reload. Après cela, je retourne sur le post du client et lorsque je renvoie un mail, celui ci s'envoie bien et le destinataire le réceptionne.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/f94e3737-5241-444b-90fb-710508af9485)

## **Situation 2**

### **Collecte des symptômes:** 

### **Description du problème:**

### **Proposition de solution:**



