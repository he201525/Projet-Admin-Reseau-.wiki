# Bind

## Installation Bind

Pour notre serveur DNS, nous avons décidé d'utiliser bind car c'est un des serveur les plus utilisé. Et donc plus facile pour trouver de la documentation sur le sujet. De plus, c'est un des services les plus sécurisé au monde.<br>
Nous avons créé un Dockerfile pour bind.<br>
Dans le Dockerfile, nous avons procédé de manière suivante :<br>
1. Version de l'OS.
1. Installation des outils nécessaire.
1. Copie des configurations dans les bons root
1. Port utilisé.