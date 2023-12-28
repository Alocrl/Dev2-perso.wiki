Nom: CHARLIER

Prénom: Aloïs

Date: 27/12/2023

Classe: 2TL2


### **Outils utilisés**:

1. **Ifconfig:** La commande ifconfig affiche les informations sur les interfaces réseau de votre système, y compris les adresses IP, les adresses MAC, et d'autres paramètres. Cela peut être utile pour vérifier si l'interface réseau de votre machine a l'adresse IP correcte et si elle est en état de fonctionnement. Je l'ai principalement utilisée en début de simulation pour vérifier si le client avait bien une adresse, qu'elle était correcte et pour vérifier les IP des trames wireshark.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/ea60c51f-40a3-4c55-8005-4c5158c36da5)


2. **Ping:** La commande ping est utilisée pour vérifier la connectivité entre l'hôte local et une adresse IP distante. Je l'ai utilisée pour vérifier si l'utilisateur était bien connecté au serveur mail.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/343af534-41d8-439a-b09d-a461fc96ff3b)

3. **Wireshark:**
Cette application permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans les protocoles applicatifs. 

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
Comme le client sait se connecter à ses mails et les lire et grâce à la trame wireshark, je conclu que le problème vient du protocole SMTP. Je vais donc vérifier la configuration dans le serveur mail dans le fichier /etc/postfix/main.cf. Je remarque alors que l'addresse du réseau du main n'est pas bonne. Je la remplace par le bonne adresse (192.168.0.0) et je relance le postfix grâce à la commande postfix reload. Après cela, je retourne sur le post du client et lorsque je renvoie un mail, celui ci s'envoie bien et le destinataire le réceptionne.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/8fa8af84-c596-405f-9658-3838cdce254a)
![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/f9dc62fa-ce11-4a25-8307-e68bdc657405)

## **Situation 2**

### **Collecte des symptômes:** 
Suite à l'activation des services DHCP, DNS, et mail dans le cadre de la simulation, un test de connectivité du client 1 vers le serveur mail est réalisé. Le ping réussit, mais lors de la tentative de connexion à la boîte mail via mutt, une erreur est rencontrée.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/b01bafbe-0ff6-424a-98c9-858e1b5306b7)

Pour une analyse plus approfondie, une capture Wireshark est lancée pendant une nouvelle tentative de connexion avec mutt. Wireshark signale une erreur lors de la connexion à l'INBOX de l'utilisateur et suggère de consulter les logs pour des détails supplémentaires.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/90a9e7b3-e425-44ac-acad-3e3a2e21d4dc)

### **Description du problème:**
Le problème survient lors de la connexion à la boîte mail, indiquant une possible complication avec les protocoles POP3 ou IMAP gérés par Dovecot. L'investigation se poursuit en examinant le fichier de configuration de Dovecot à l'emplacement /etc/dovecot/dovecot.conf pour localiser les logs pertinents.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/2c6f5e53-6759-4a2a-a47e-2ce26e09c11f)

L'analyse des logs révèle que le client rencontre des problèmes de permission lors de la tentative de création de la boîte aux lettres (/etc/mail), alors que la boîte mail est située dans /var/mail.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/80bf5e9d-b77b-4175-93aa-7221aeae9ef7)

### **Proposition de solution:**
Pour résoudre les problèmes de permission, la démarche consiste à ajuster l'emplacement de la boîte mail dans le fichier de configuration de Dovecot, localisé à /etc/dovecot/dovecot.conf. En substituant l'emplacement actuel de la boîte mail /etc/mail par /var/mail, les obstacles liés aux permissions sont surmontés. Cette modification est suivie d'un redémarrage de Dovecot. Après l'application de cette modification, la connexion pour le client1 est établie avec succès. Par la suite, l'envoi d'un courrier électronique au client2 se déroule sans incident, et ce dernier reçoit le message avec succès.

![image](https://github.com/Alocrl/Dev2-perso/assets/146443967/5fa60851-b1e1-4f6c-a8b5-93edc875208d)




