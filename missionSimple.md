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
- orientez-le ! ça peut se faire en modifiant "AY", et en donnant le cap en degrés; ou plus souvent en zoomant jusqu'à ce qu'un petit carré rouge apparaisse. Il permet d'orienter interactivement l'avion. On peut aussi maintenir la touche contrôle enfoncée. Pour bien voir l'orientation, le mieux est de travailler en mode "camera" (![le bouton avec une flèche vers le bas](/FAFGOgier/wiki/blob/master/images/toggleCamera.png)  
