• Auteur(s) : Amqrane Sofiane HE202525

• Date : 14-01-26

• Usage des IAGs : Oui pour mettre au propre (reformulation, aucune génération d'idée pour le troubleshooting n'a été fait !) 

<img width="872" height="187" alt="image" src="https://github.com/user-attachments/assets/99da6655-82a6-42bd-a62a-d2c6fa9cafdb" />


# 1. Bug Report

Dans un premier temps, je démarre le serveur DHCP : 

<img width="945" height="357" alt="image" src="https://github.com/user-attachments/assets/68bfd95c-6dc8-4802-83ca-e4b4d48d9dee" />
 

Je vérifie ensuite que le service DHCP est bien actif et qu’il écoute sur le bon port :

<img width="945" height="285" alt="image" src="https://github.com/user-attachments/assets/02be812a-30ec-4232-b357-552c375c7d2e" />


Je démarre ensuite le resolver ainsi que le SOA à l’aide de la commande suivante (à exécuter sur les deux machines) :

<img width="469" height="64" alt="image" src="https://github.com/user-attachments/assets/df49e874-7b5f-4c85-a3b9-390623f146f3" />


Je lance ensuite le service web :
 
<img width="945" height="529" alt="image" src="https://github.com/user-attachments/assets/42313e55-49e8-48fa-a8b4-95bec240a1a7" />


Je constate alors que le port 8000 n’est pas approprié, car son utilisation oblige à le préciser manuellement dans l’URL pour accéder à la page web.

Je démarre également le service mail :
 
<img width="945" height="458" alt="image" src="https://github.com/user-attachments/assets/50ab3afc-4539-40f8-8f21-4fb9ea4707a2" />


# 2. Collecte des symptômes

Ip a :

Je vérifie que le directeur obtient bien une adresse IP via le DHCP :
 
<img width="945" height="355" alt="image" src="https://github.com/user-attachments/assets/b276e18e-7159-4148-9add-b49735467acf" />


Je vérifie ensuite que l’accès à Internet fonctionne correctement :
 
<img width="945" height="473" alt="image" src="https://github.com/user-attachments/assets/711c2ffc-2e83-48d2-993f-5306109b9869" />

<img width="945" height="104" alt="image" src="https://github.com/user-attachments/assets/e9af701c-80fd-4d54-b373-64d352eb97bb" />


Je teste également l’accès au domaine woodytoys.lab :
 
<img width="945" height="234" alt="image" src="https://github.com/user-attachments/assets/b4a5c9cc-a4f0-4ea7-8d01-e455577200ea" />


Je m’assure qu’aucune erreur n’est présente au niveau du statut DNS :
 
<img width="945" height="620" alt="image" src="https://github.com/user-attachments/assets/14901faa-8a36-4915-89a0-28a0a0d85021" />


Je vérifie que l’accès au site fonctionne correctement :
 
<img width="701" height="40" alt="image" src="https://github.com/user-attachments/assets/2e48c2d9-b220-4d13-b539-abb9a20c40ed" />

<img width="945" height="674" alt="image" src="https://github.com/user-attachments/assets/35d683a9-f98e-4b8d-8a27-a61daecfd2ea" />


Cependant, lorsque j’accède à :
 
<img width="681" height="40" alt="image" src="https://github.com/user-attachments/assets/359367e5-ca8e-4ad7-afb5-0e1f62bfb969" />


Je suis redirigé vers :

<img width="945" height="678" alt="image" src="https://github.com/user-attachments/assets/5d7712ce-549b-4645-9a6a-5fddf4404693" />


Le problème observé est donc que l’URL renvoie vers la même page que www.woodytoys.lab !

# 3. Identification et description du problème

Donc ici quand je mets links http://blog.woodytoys.lab:8000/ cela renvoi bien sur la bonne page :
 
<img width="945" height="184" alt="image" src="https://github.com/user-attachments/assets/1663fc25-6403-4518-a523-dc134deabc65" />


Le problème provient donc de la configuration du serveur woodytoys.lab dans le fichier de configuration du site.
Cette situation n’est pas adaptée côté client, car l’utilisateur ne devrait pas avoir à préciser :8000 dans l’URL.

# 4. Proposition de solution

Pour corriger ce comportement, il est nécessaire de modifier le fichier de configuration du site afin de ne plus avoir à préciser le port dans l’URL : 
- On va dans /etc/apache2/sites-available/blog-woodytoys-lab.conf

<img width="945" height="630" alt="image" src="https://github.com/user-attachments/assets/c304b4d8-bba3-43b2-b7e1-a8d1a45cc8dd" />


- Et on modifie le port 8000 par 80 

Après modification, lorsque j’accède à l’URL suivante :

<img width="945" height="321" alt="image" src="https://github.com/user-attachments/assets/90000c8e-fc06-4aa3-9668-d77a54a3ecbb" />

 
La page du blog s’affiche désormais correctement.