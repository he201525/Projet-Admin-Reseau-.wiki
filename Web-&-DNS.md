# Web & DNS
## Etape 1: <br>

**Avant de commencer, il est important de mettre en place les outils utiles à la réalisation du projet. Il faut (entre autre) :**<br>
*  Créer un repository Github (héberger les fichier de configuration)<br>
*  Créer un Wiki et penser à sa structure<br>
*  Convenir du moyen de communication du groupe<br>
*  Décider du support de rédaction du rapport (LatEx, Office, **Google Docs**,..)<br>
*  Répartir les responsabilités <br>
*  Désigner un responsable pour chaque mission: Web & DNS, Mail et VoIP.<br>
_Le responsable ne doit pas produire seul, mais c'est lui qui doit s'assurer que chacun réalise ce à quoi il s'est engagé et que les consignes sont respectées ainsi que les délais_


## Délivrables attendus
**A la fin de cette mission, il nous faillait :**<br>
1. Faire une courte démo au professeur pour montrer ce qui est implémentée.
1. Remettre 4 rapports imprimé pour le jour j.  
* Rapport Client, reformulant ses besoins et en justifiant la solution proposée (choix logiciels et des options de configuration) mais en language simplifié<br>
* Rapport Technique comprenant nos choix logiciels et des options de configuration plus tout ce qui touche au projet dans un language informatique. <br>
* Rapport Sécurité expliquant ce qui a été mis en place pour un maximum de sécurité<br>
* Rapport Schéma contenant le schéma réseau WoodyToys _(liens entre les services, addressage IP)_ et le schéma prototype _(répartition des containers sur les VPS)_<br>
1. Avoir mis sur GitHub les fichiers de configurations (commenté !) nécéssaire pour déployer facilement le réseau sur un ou plusieurs VPS supportant Docker _(Dockerfile et fichier de config spécifique aux services)_
_(Facultatif)_ 
1. Avoir mis sur DockerHub les images spécifiques que nous avions éventuellement développés
1. Avoir documenté la procédure d'installation (et toute informations intéréssantes) sur le Wiki du repository

### A la fin du projet
1. Défendre l'ensemble de votre infrastructure lors de l'examen
1. Remettre les rapports synthétisant les rapports intermédiaires remis au cours du semestre.
1. Avoir l'ensemble de la configuration disponible sur le repo GitHub/DockerHub
1. Avoir finalisé la documentation sur le Wiki du repository GitHub
1. Avoir complété les schémas réseaux avec l'ensemble des services déployés
1. Description des rapports attendus
1. Dans le petit rapport (2-3 pages max) devront figurer :

## Cahier des charges : Reformulation de la demande du client
* Traduction des besoins du client en langage informatique
* Proposition de solution techniques et comparaison éventuelle des alternatives possibles
* Choix et justification de la solution
* Rapport sur ce qui à été déployer (solution à moitié/totalement déployée, problèmes,...)
* Le rapport est à destination du client, donc ne pas abusé des termes techniques

# Critères d'évaluation pour la démo
## Critères minimaux
*  Le site www.wtX.ephec-ti.be est joignable depuis internet
*  Le site b2b.wtX.ephec-ti.be est joignable depuis internet et différent du site précédent.
*  Le serveur responsable du site B2B sait contacter le service de base de donnée nécéssaire à son fonctionnement
*  Le site intranet.wtX.ephec-ti.be est joignable depuis le poste d'un employé, mais pas depuis internet
*  Les postes employés ont accès à l'intranet et à Internet.
## Critères avancés
*  L'accès internet des employés est protégé par un Proxy
*  Le proxy filtre les requêtes Web des employés
*  Le proxy nécessite que les employés s'authentifient avant d'aller sur internet
*  Les site web sont protégés par un Reverse Proxy qui filtre les requêtes
*  Les services réseaux directement joignable depuis internet sont isolés dans une DMZ
*  Une solution de Firewall à été mise en place
*  Une solution de Firewall à été mise en place et à été validée
*  Les étudiants ont proposé et déployé d'autres éléments techniques conformes à la demande du client et justifiés
 ...