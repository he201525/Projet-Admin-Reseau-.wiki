# Bind

## Installation Bind

Pour le choix de notre DNS nous avons décidé d'utiliser bind, car nous pensons que c'est un des meileurs serveur pour nortre dns.<br>
Pour installer bind, nous avons taper la commande:<br>
`$ apt-get install bind9`<br>

Ensuite, dans le fichier **named.conf.local**, qui se trouve dans **/etc/bind** nous spécifions la zone avec laquelle on travaille, voici le lien de notre fichier de zone :  
[fichier de zone](Projet-Admin-Reseau-/DNS/db.wt18.ephec-ti.be)<br>

N'oubliez pas de redémarrer votre serveur pour enregistrer vos modifications : <br>
`$ /etc/init.d/bind9 restart`<br>

Sur base de l'image Bind - Docker créée par sameersbn, invoquée par la commande : 
`docker pull sameersbn/bind`

On lance le container bind grâce à :<br>
`docker run --name bind -d -p 53:53/tcp -p 53:53/udp -v /srv/docker/dns/:/data/ sameersbn/bind`

      

