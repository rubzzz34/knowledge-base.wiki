# VM qui se met à consommer subitement de la RAM

La VM perd la connexion à l'hyperviseur il se pose un des cas suivants
* VMTools inactif
* mémoire physique qui est en conso quasi maximum
* selon la mémoire physique allouée, il se peut que l'ESX se mette à réclamer de la mémoire par gonflage du ballon

La VM sur la console peut donner des valeurs farfelues

![image](https://github.com/rubzzz34/knowledge-base/assets/49754582/f7aa7a56-e154-41ab-91c9-d41cc7638467)


***

Premiere étape on vérifie l'état du vmx. 
* un test rapide consiste à tenter "Réservation de toute la mémoire" > si impossible
1. Dé-enregistrer la VM, d'abord localiser le Datastore
2. Ré-enregistrer la VM
3. On vérifie que la réservation peut se réaliser.

* pour info, le fait d'enlever de l'inventaire et remettre recrée le fichier vmx. cf. capture ci-dessous avec à gauche l'original a droite le nouveau

![image](https://github.com/rubzzz34/knowledge-base/assets/49754582/aaafbc5b-a407-4f0d-be85-42375d00718b)

