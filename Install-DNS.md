# Bind

## Installation Bind

Pour le choix de notre DNS nous avons décidé d'utiliser bind car c'est le serveur que nous avons vu au cour.<br>
Pour installer bind, nous avons taper la commande:<br>
`$ apt-get install bind9`<br>

Ensuite, dans le fichier **named.conf.local**, qui se trouve dans **/etc/bind** nous spécifions la zone avec laquelle on travaille : 
`$TTL    604800<br>
@       IN      SOA     ns.wt18.ephec-ti.be. admin.wt18.ephec-ti.be. (<br>
                              2         ; Serial<br>
                         604800         ; Refresh<br>
                          86400         ; Retry<br>
                        2419200         ; Expire<br>
                         604800 )       ; Negative Cache TTL<br>
;<br>
@       IN      NS      ns.wt18.ephec-ti.be.<br>
ns      IN      A       51.77.245.43<br>
www     IN      A       51.77.245.43<br>
b2b     IN      A       51.77.245.43<br>
intranet IN     A       51.77.245.43`<br>

