# Bind

## Installation Bind

Pour le choix de notre DNS nous avons décidé d'utiliser bind car c'est le serveur que nous avons vu au cour.<br>
Pour installer bind, nous avons taper la commande:<br>
`$ apt-get install bind9`<br>

Ensuite, dans le fichier **named.conf.local**, qui se trouve dans **/etc/bind** nous spécifions la zone avec laquelle on travaille : 
`$TTL    604800`
`@       IN      SOA     ns.wt18.ephec-ti.be. admin.wt18.ephec-ti.be. (`
                              `2         ; Serial`
                         `604800         ; Refresh`
                          `86400         ; Retry`
                        `2419200         ; Expire`
                         `604800 )       ; Negative Cache TTL`
`;`
`@       IN      NS      ns.wt18.ephec-ti.be.`
`ns      IN      A       51.77.245.43`
`www     IN      A       51.77.245.43`
`b2b     IN      A       51.77.245.43`
`intranet IN     A       51.77.245.43`

