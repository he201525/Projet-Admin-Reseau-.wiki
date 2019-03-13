# Apache

## Installation Apache

Pour notre serveur web, nous avons décidé d'utiliser Apache car c'est un des serveur les plus utilisé. Et donc plus facile pour trouver de la documentation sur le sujet.<br>
Pour installer Apache, nous avons tapé ces commandes:<br>
`$ sudo apt-get update`<br>
`$ sudo apt-get install apache2`<br>

Ensuite, dans le fichier **/etc/apache2/apache2.conf**<br>
En-bas du fichier, ajoutez une directive ServerName, pointant vers votre nom de domaine principal.<br>
==> **ServerName wt18.ephec-ti.be**<br>

Une fois terminé, vous pouvez voir si il y a une erreur de syntaxe en tapant la commande : <br>
`$ sudo apache2ctl configtest`<br>

Pour finir, relancez le serveur pour implenter les modifications : <br>
`$ sudo systemctl restart apache2`<br>

## Installation mySql et php

Comme pour Apache, pour télécharger mySql et php il vous faudra utilisé la commande :<br> 
`$ sudo apt-get install mysql-server`<br>
`$ sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql`<br>

N'oubliez pas de relancez le serveur pour implenter les modifications.

