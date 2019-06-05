# mail

## Installation mail

Pour notre service mail, nous avons décidé d'utiliser postfix car il est le serveur de courriel par défaut dans plusieurs systèmes de type UNIX. De plus, postfix permet de gérer presque tous les cas d'une utilisation professionnelle.<br>
Nous avons aussi decidé d'utiliser dovecot. Dovecot est un serveur de réception de courriel. Il prend en charge la majorité des formats de boites à lettres : mbox ou Maildir. Cette section explique comment le paramétrer pour en faire un serveur IMAP ou POP3.<br>
Nous avons créé un Dockerfile pour le serveur mail.<br>
Dans le Dockerfile, nous avons procédé de manière suivante :<br>
1. Version de l'OS.
1. Installation des outils nécessaire.
1. Copie des fichiers de config postfix.
1. Copie des fichiers de config dovecot.
1. Port utilisé.