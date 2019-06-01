# Mission 2 : Mise en place d'une infrastructure Mail
## Cahier des charges
L’entreprise disposant d’un nom de domaine, souhaite proposer une boîte mail à l’ensemble de ses employés.<br> 
Chaque employé doit donc disposer d’une adresse mail. En plus de cela, l’entreprise souhaite également créer des adresses mail de service génériques (contact@, b2b@ par exemple), qui seront redirigées au besoin vers le ou les employés responsables du service en question.<br> 
Les employés doivent pouvoir consulter leur courrier électronique et en envoyer à l’aide d’un client mail classique (i.e. pas webmail) depuis l’entreprise, mais ils doivent également être en mesure d’utiliser leur mail en déplacement ou à domicile.<br> 

## Prototype à produire
Il vous est demandé de proposer une architecture permettant la mise en place du service mail décrit ci-dessus. Vous ferez un prototype de démonstration de cette architecture dans votre réseau VPS, en utilisant comme nom de domaine de base wtX18.ephec-ti.be, avec X le numéro de votre groupe.<br>

## Délivrables attendues
**A la fin de cette mission de deux semaines, vous devrez :**<br>

1. faire une courte démo au professeur pour montrer ce que vous avez implémenté,
1. remettre rapport PDF à destination du client, reformulant les besoins du client et justifiant la solution proposée (choix des logiciels et des options de configuration),
1. avoir mis sur Github les fichiers de configuration (convenablement commentés) nécessaires pour déployer facilement le réseau sur un ou plusieurs VPS supportant Docker (Dockerfile et fichiers de configs spécifiques aux services),<br>
(facultatif : Avoir mis sur DockerHub les images spécifiques que vous auriez éventuellement développées),
1. avoir documenté la procédure d’installation (et toute autre information jugée intéressante) sur le Wiki de la page Github de votre groupe<br>
1. fournir un schéma physique (répartition des containers sur les VPS) et un schéma logique (liens entre les services, addressage IP) de votre réseau.<br>
**A la fin du projet, vous devrez :**

* défendre l’ensemble de votre infrastructure lors de l’examen,
* remettre un rapport synthétisant les rapports intermédiaires remis au cours du semestre,
* avoir l’ensemble de votre configuration disponible sur votre repository Github/DockerHub,
* avoir finalisé votre documentation sur le wiki du repository Github,
* avoir complété vos schémas réseaux avec l’ensemble des services déployés.
## Description du rapport attendu
Dans votre petit rapport (2-3 pages maximum) devront figurer les éléments suivants :<br>
— Cahier des charges : Reformulation de la demande du client<br>
— Traduction des besoins du client en langage informatique (ex : Le client veut stocker 1000 photos => si photos de 1Mo, besoin d’1Go d’espace de stockage, backup à prévoir, etc.)<br>
— Proposition de solutions techniques et comparaison éventuelle des alternatives possibles (ex : Stockage des photos dans le cloud, stockage sur disque dur, stockage sur NAS avec backup dans le cloud, ...)<br>
— Choix et justification de la solution (ex : stockage cloud moins cher + pas de couts de maintenance et garantie en cas de crash)<br>
— Rapport sur ce qui a été déployé (solution à moitié/totalement déployée, problèmes rencontrés, etc. )<br>
Ce rapport est à destination du client, donc attention à utiliser les termes techniques à bon escient !<br>

## Critères d’évaluation pour la démo de la seconde mission
Lors de la démo, le professeur se basera sur deux séries de critères : <br>
1. La première constitue les critères minimaux pour remplir la mission
1. La seconde constitue les critères plus avancés, pour les étudiants qui ont voulu pousser plus loin la configuration (dans le cadre de la demande du client, toujours).


## Critères minimaux
— Les employés disposent d’une adresse professionnelle<br>
— Un employé peut envoyer un mail depuis un client mail à l’intérieur de l’entreprise en utilisant son adresse professionnelle<br>
— Un employé peut consulter les courriers reçus sur son adresse professionnelle depuis l’entreprise<br>
— Un employé peut envoyer un mail depuis son domicile en utilisant son adresse professionnelle<br>
— Un employé peut consulter les courriers reçus sur son adresse professionnelle depuis son domicile<br>
— Il existe au moins une adresse générique (contact@wtX.ephec-ti.be) qui redirige le courrier reçu vers une adresse d’un employé<br>

## Critères avancés
— Les emplacements des serveurs mails sont choisis en tenant compte de la sécurité (DMZ ou autre)<br>
— Des mécanismes de proxy ont été utilisés<br>
— Le relai SMTP ne relaye que les mails des employés<br>
— Un portail Webmail a été mis en place<br>
— Des filtres anti-spam ont été déployés<br>
— ...

