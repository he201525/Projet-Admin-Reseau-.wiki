# VoIP
## Installation VoIP

Pour notre serveur VoIP, nous avons décidé d'utiliser Asterisk car il comprend un nombre très élevé de fonctions permettant l'intégration complète pour répondre à la majorité des besoins en téléphonie.<br>
Nous avons créé un Dockerfile pour Asterisk.<br>
Dans le Dockerfile, nous avons procédé de manière suivante :<br>
1. Version de l'OS.
1. Installation des outils nécessaire.
1. Ajout des fichiers de configs dans le fichier source racine.
1. Port utilisé.