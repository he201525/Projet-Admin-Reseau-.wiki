# Bind

## Installation Bind

Pour le choix de notre DNS nous avons décidé d'utiliser bind car c'est le serveur que nous avons vu au cour.<br>
Pour installer bind, nous avons taper la commande:<br>
`$ apt-get install bind9`<br>

Ensuite, dans le fichier **named.conf.local**, qui se trouve dans **/etc/bind** nous spécifions la zone avec laquelle on travaille : 
`$TTL 604800     ; 1 semaine<br>
$ORIGIN wt18.ephec-ti.be.<br>
@       IN SOA  ns.wt18.ephec-ti.be. admin.wt18.ephec-ti.be. (<br>
                                2013020905 ;serial<br>
                                3600       ; refresh (1 hour)<br>
                                3000       ; retry (50 minutes)<br>
                                4619200    ; expire (7 weeks 4 days 11 hours 6 minutes 40 seconds)<br>
                                604800     ; minimum (1 week)<br>
                                )<br>

@               IN      NS      ns.wt18.ephec-ti.be.`

