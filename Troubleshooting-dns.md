< Troobleshooting dns 1>

•	Auteur(s) : Amqrane Sofiane HE202525

•	Date : 26-11-25

•	Usage des IAGs : /

# 1. Bug Report

J’ai démarré le serveur dhcp avec la commande dhcpd -cf /etc/dhcp/dhcpd.conf 

Ensuite j’ai veifié que c’était bien allumé en faisant un ping 8.8.8.8 et vérifier que j’ai bien une adresse ip avec la commande : ip a
 
<img width="945" height="523" alt="image" src="https://github.com/user-attachments/assets/62f0a228-181d-4a54-9073-c0cee3f809a4" />


Ensuite j’ai démarré le resolver avec la commande : service named start

J’ai ensuite fait une requête dns avec la commande dig @ip + domaine (dig @192.168.0.2 www.ephec.be)
 
<img width="944" height="577" alt="image" src="https://github.com/user-attachments/assets/2e48e77e-a5e9-47a1-bcd5-d9b7cb2bfd72" />

Je constate qu’il y a une erreur de status (status : REFUSED) et que ma requête dig n’a pas de réponse. 

Et on voit dans le WARNING qu’il y a un souci avec la récursion.

# 2. Collecte des symptômes

J’ai donc commencé par lancer une capture wireshark entre le client « direction » et le switch. J’ai refait un dig pour capter la trace.
 
<img width="943" height="225" alt="image" src="https://github.com/user-attachments/assets/5ceff806-aba5-460d-a2af-39b1a61fba77" />

<img width="943" height="473" alt="image" src="https://github.com/user-attachments/assets/da6f306a-8a47-4539-ada0-4d13f1c772b4" />

On constate que la réponse Dns est refusée surement à cause d’une erreur de récursivité.

Ensuite, j’ai vérifié avec netstat si mon service dhcp est actif avec la commande : netstat -nltpu
 
On voit bien que mon service est actif et qu’il écoute sur le port 67 (udp)

<img width="945" height="543" alt="image" src="https://github.com/user-attachments/assets/df52eebf-0af6-4111-afa4-4d2d13015054" />

J’ai également vérifié sur le resolver avec la même commande :  

<img width="945" height="600" alt="image" src="https://github.com/user-attachments/assets/732c4760-5cca-4180-a302-409986e183e4" />

Mon service named est bien actif également (écoute sur le port 53) donc : Pas de soucis à ce niveau-là 

# 3. Identification et description du problème

J’ai été vérifier le fichier de configuration named.conf (cat etc/bind/named.conf)
 
<img width="944" height="559" alt="image" src="https://github.com/user-attachments/assets/a9f6d39f-5d5e-4a42-9501-a7ee699c43d3" />

On voit qu’il y a un souci avec l’ip du allow-recursion : le réseau globale c’est 192.168.0.0 mais l’ip mis ici est 192.168.1.0

# 4. Proposition de solution

Je modifie donc l’ip en ouvrant le fichier de configuration (nano etc/bind/named.conf) :
 
<img width="945" height="559" alt="image" src="https://github.com/user-attachments/assets/ce102070-13cb-4cdb-a9fc-8e73bf4b149b" />

Après je restart le service named en faisant : service named restart et je refais un dig pour vérifier si ma requête dns fonctionne :  

<img width="945" height="742" alt="image" src="https://github.com/user-attachments/assets/64a7d3f4-3aae-42fc-bd34-03e38e25ab84" />

La requête dns a fonctionné, mon resolverfonctionne bien correctement.



