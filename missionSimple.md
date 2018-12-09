# Créer une mission simple

Nous allons créer une mission avec le strict minimum pour expliquer les concepts principaux. Ensuite nous montrerons comment étoffer la mission en question.

Il s'agira d'une mission "mono-joueur", mettant en jeu deux avions adverses.

## Préparatif

- Ouvrir l'éditeur de mission
- choisir le type de mission (Single), et le terrain (avec "terrain preset") : Lapido summer
- sauver la mission dans le dossier 
     ~~~~~
       \1C Game Studios\IL-2 Sturmovik Battle of Stalingrad\data\Missions
     ~~~~~
     (ou dans un sous dossier)

## Création de l'avion du joueur

Choisir l'avion du joueur, par exemple un Yak 1s69. Le poser où on veut. Maintenant, il faut : 

- cliquer dessus pour faire apparaître ses propriétés. Si nécessaire, on peut le faire avec un clic droit, puis choisir "properties". 
- rendre dynamique l'avion en question, en cliquant sur le bouton `Create Linked Entity`. Sinon, ce sera en gros un élément de décors.
- choisir son altitude de départ. Si on veut qu'il soit en vol, régler l'altitude (en mètre) : 1000. C'est la valeur "Y" de la position. 
- cliquer sur le petit ">" à droite du nom de l'avion dans les propriétés, pour accéder aux propriétés avancées.
- dans celles-ci: 
  - modifier "AI" pour que ce soit "Player": l'avion devient celui du joueur
  - choisir la nationalité de l'avion (Russe)
  - à droite, on voit un onglet blanc avec marqué "On Parking". Le régler à "In air" (sinon, il commencera par terre, nonobstant l'altitude donnée plus haut).

Nous avons maintenant un avion russe, pilotable, en vol.

*normalement, on lui donnerait un plan de vol pour faire fonctionner le pilote automatique, mais ça, on va voir comment faire avec son adversaire*

## Avion adverse

- prendre un avion adverse, par exemple un bf109f2
- le poser, lui donner une altitude
- orientez-le ! ça peut se faire en modifiant "AY", et en donnant le cap en degrés; ou plus souvent en zoomant jusqu'à ce qu'un petit carré rouge apparaisse. Il permet d'orienter interactivement l'avion. On peut aussi maintenir la touche contrôle enfoncée. Pour bien voir l'orientation, le mieux est de travailler en mode "camera" (![le bouton avec une flèche vers le bas](/FAFGOgier/wiki/blob/master/images/toggleCamera.png))
- faites-en une **entité liée**
- réglez son AI, sa nationalité, et choisissez comme départ "In air"

## Donnons un waypoint à l'avion adverse

Sans but, un avion tourne en rond indéfiniment. Nous allons donc donner un but à notre adversaire.

L'idée (très importante dans l'éditeur de missions), c'est qu'un waypoint, une fois activé, est une commande qui demande à l'avion de rejoindre un point donné. Une fois que ce waypoint est atteint, l'avion va aller vers le waypoint suivant.

On peut rapidement donner un waypoint à un avion. Il suffit 
- de sélectionner l'avion
- de garder la touche shift enfoncée
- et ensuite de cliquer à l'endroit où l'on veut poser le waypoint.
- si on continue, on va poser un second waypoint, relié au premier par une flèche rouge.

Les deux waypoints devraient plus ou moins ressembler à l'image ci-dessous (sans le "mission begin" ni le "timer" que je vais expliquer).

(![deux waypoints](/FAFGOgier/wiki/blob/master/images/wp.png))

Si on lance la mission, l'avion ne suivra pas les waypoints. Pourquoi ? parce qu'un waypoint est un ordre, et que le système ne sais pas quel ordre est actif. 

Du coup, on va activer le premier waypoint en début de mission:

- on pose d'abord un "Translator: Mission begin", qui est activé au début de la mission. On peut en avoir plusieurs sur une carte si c'est plus pratique
- logiquement, il faudrait que ce "Mission begin" active le premier waypoint. Mais il faut un peu de temps pour que les avions apparaissent vraiment sur la carte. Du coup, pour éviter de donner des ordres à des machines qui ne sont pas encore là, on laisse un petit temps d'attente entre le début de la mission et l'activation du waypoint, en posant un `Trigger: Timer`, fixé à 2 secondes.
- les flèches rouges servent à donner l'ordre des événements (entre autres). Ce sont des liens "target". On peut en poser facilement en sélectionnant l'événement de départ, puis en pressant sur `shift-t`. Le curseur de la souris se transforme, et il ne reste plus qu'à cliquer sur la cible.
- reliez ainsi le "Mission Begin" au "Timer", puis le "Timer" au premier waypoint
- le second waypoint est déjà relié au premier : quand on atteint le premier waypoint, le second waypoint devient le nouvel objectif.

Ces liens rouges sont des liens "targets". Ils ont des utilisations multiples selon les éléments qu'ils relient.

- vous remarquez que les waypoints ont été automatiquement reliés à l'avion adverse par des flèches vertes. Ce sont des liens "objet", qu'on peut mettre en place de la même manière que les liens "targets", mais en pressant `shift-o` au lieu de `shift-t`. Les liens objets désignent souvent l'objet auquel on donne un ordre. Par exemple, l'ordre `cover`, qui ordonne à un avion d'en couvrir un autre, prend comme objet l'avion d'escorte, et comme target l'avion à escorter.

Sauvegardez et lancez la mission (ou non) : l'avion adverse prend le cap que vous avez demandé, mais n'est pas très agressif quand vous l'approchez.

## Régler l'agressivité d'un avion lors de ses déplacements

Dans notre cas, l'avion adverse cherche d'abord à rejoindre son waypoint; il n'agresse que si on l'attaque. C'est à cause du réglage du waypoint. Pour changer cela, il faut cliquer sur chaque waypoint (double-clic) pour ouvrir les propriétés avancées.

Dans celles-ci, on va choisir :

- priority : **low** 
- et changer la vitesse, tant qu'on y est.

**priority** peut prendre les valeurs
- high : le véhicule cherche à tout prix à se diriger vers son waypoint; il ne se défend même pas ;
- medium : le véhicule se défend, mais ne se détourne pas de sa route pour attaquer (valeur par défaut)
- low : le véhicule attaque s'il voit un ennemi

En pratique, si on a réglé un waypoint, qu'on le sélectionne et qu'on crée les waypoints suivants en utilisant shift-clic, ceux-ci reprennent les réglages faits sur le waypoint sélectionné.

Voilà, nous avons une première mission de combat aérien. Fonctionnelle, mais pas passionnante.

