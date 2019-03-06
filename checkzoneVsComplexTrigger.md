# CheckZone et ComplexTrigger

Il existe deux triggers pour détecter l'entrée ou la sortie d'avions (ou d'autres véhicules) dans une zone. 
Le trigger **CheckZone** et le trigger **ComplexTrigger**.

Comme leurs noms l'indiquent, le trigger **CompleTrigger** est un peu plus complexe ; il permet de détecter beaucoup d'autres événements, comme par exemple le tir d'un Flare.

## En multi-joueur

Le trigger **CheckZone** ne fonctionne pas correctement *sur le serveur inclus dans le jeu.* En tout cas pas en mode dogfight (il faut revérifier en mode coop, rien n'est sûr). Sur la version 3.011 du jeu, on voit que les avions du joueur ne sont pas correctement détectés ; les avions IA, quant à eux, sont biens gérés par **CheckZone**.

En utilisant le serveur dédié externe **DServer**, en revanche, le trigger **CheckZone** fonctionne normalement. Notez  qu'on peu très bien lancer **DServer** sur la même machine que le jeu lui-même. Les seuls problèmes sont que :

* il faut avoir demandé un login et un mot de passe pour avoir un compte spécifique pour DServer. C'est gratuit et accordé automatiquement.
* il y a des petits problèmes d'interaction entre DServer et le trackir. En gros, si on lance à la fois le jeu et DServer sur la même machine, il faut que le jeu tourne au moment où on lance DServer, sinon, il capture les informations du trackir, et celui-ci ne fonctionne pas.


Jusqu'à récemment, seul le "ComplexTrigger" fonctionnait en multi. Après essai, il semble que "CheckZone" fonctionne maintenant en dog et en coop.

