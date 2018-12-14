# Hébergement de missions
Quelques conseils (appris dans la souffrance)

## Emplacement des missions
Pas trop de surprise: le dossier dans lequel on place une mission est important:

- Missions pour les missions offline
- MultiPlayer\Cooperative pour les coops
- MultiPlayer\DogFight pour les dogfights

Sinon, le serveur ne comprend pas. On peut cependant utiliser des sous dossier pour tout classer (mais voir ci-dessous).


## Chargez et sauvez les missions que vous récupérez !

Quand on récupère une missions, il est très fortement conseillé de la copier vers sa destination finale, puis de 
lancer l'éditeur de missions, de la charger puis de la sauvegarder.

C'est important pour deux raisons:
- il semble que les fichiers msbin, lors de certaines mises à jour, deviennent obsolètes. L'opération permet de les recréer
- ensuite, le contenu du fichier .list dépend du dossier dans lequel se trouve la mission. En la sauvegardant, le fichier .list est mis à jour.

Il faut éviter de **renommer** le dossier qui contient une mission après avoir sauvegardé celle-ci (sinon, refaire le cycle chargement dans l'éditeur/sauvegarde).
 