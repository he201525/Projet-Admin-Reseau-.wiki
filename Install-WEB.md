# Apache

## Installation Apache

Pour notre serveur web, nous avons décidé d'utiliser Apache car c'est un des serveur les plus utilisé. Et donc plus facile pour trouver de la documentation sur le sujet.<br>
Nous avons créé un Dockerfile pour apache.<br>
Dans le Dockerfile, nous avons procédé de manière suivante :<br>
1. Version de l'OS.
1. Installation des outils nécessaire.
1. Création d'un lien logique entre les configurations et le dossier sites-enabled.
1. Création du dossier source racine pour notre site.
1. Copie des fichiers html dans le fichier source racine.
1. Port utilisé.