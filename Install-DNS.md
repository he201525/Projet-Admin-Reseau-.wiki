# Bind

## Installation Bind

Pour le choix de notre DNS nous avons décidé d'utiliser bind car c'est le serveur que nous avons vu au cour.<br>
Pour installer bind, nous avons taper la commande:<br>
`$ apt-get install bind9`<br>

Ensuite, dans le fichier **named.conf.local**, qui se trouve dans **/etc/bind** nous spécifions la zone avec laquelle on travaille, voici le lien de notre fichier de zone :  
[fichier de zone](Projet-Admin-Reseau-/DNS/db.wt18.ephec-ti.be)<br>

N'oubliez pas de redémarrer votre serveur pour enregistrer vos modifications : <br>
`$ /etc/init.d/bind9 restart`

      

