# Apache

## installation Apache

Pour notre serveur web, nous avons décidé d'utiliser Apache car c'est un des serveur les plus utilisé.
Pour installer Apache, nous avons tapé ces commandes:
$ sudo apt-get update
$ sudo apt-get install apache2

Ensuite, dans le fichier /etc/apache2/apache2.conf
En-bas du fichier, ajoutez une directive ServerName, pointant vers votre nom de domaine principal.
==> ServerName wt18.ephec-ti.be

Une fois terminé, vous pouvez voir si il y a une erreur de syntaxe en tapant la commande : 
$ sudo apache2ctl configtest

Pour finir, relancez le serveur pour implenter les modifications : 
$ sudo systemctl restart apache2

## installation mySql et php

Comme pour Apache, pour télécharger mySql et php il vous faudra utilisé la commande : 
$ sudo apt-get install mysql-server
$ sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql

N'oubliez pas de relancez le serveur pour implenter les modifications.

