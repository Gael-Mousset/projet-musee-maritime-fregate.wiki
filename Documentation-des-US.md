# US1 (Théo) #1
## Début de la page d'accueil de l'application

Avec une image du musée en en-tête et la partie information pratique contenant la météo du jour ainsi que l'état du musée (ouvert/fermé) 

# US2 (Hugo) #2
## Affichage de la carte des bateaux

Une fonctionnalité qui permet d'afficher la carte de la rochelle, il ya un zoom sur le musée maritime ainsi que l'emplacement des bateaux, on peut cliquer dessus pour afficher une courte description, savoir si il est ouvert ainsi qu'un lien sur le titre de bateau pour arriver à la page de celui-ci.

# US4 (Gaël) #4
## Affichage de la météo des trois prochains jours

Weather.visualcrossing.com est une api qui fournie des donnée de météo au format json. Grace à elle nous avons pus récupérer les donné météo sur La Rochelle. C'est donnée récupérer, nous les avons utiliser pour qu'elle affiche :
 - une icon représentent la météo
 - la température 

Pour les trois jours qui suive du matin et du midi.  

# US5 (Matis) #5
## Navbar fonctionnelle en bas de toutes les pages

Creation d'une navbar présente sur tout les bas de pages 

Elle possède 4 routes :
- "Accueil" renvoyant vers la page d'accueil avec la route "/"
- "Météo" renvoyant vers la page de consultation de la météo avec la route "/weather"
- "Liste bateau 'la flotte' " renvoyant vers la page contenant tous les bateaux avec la route "/boats"
- "Galerie de photos" renvoyant vers les photos de tous les bateau avec la route "/picture_gallery"

Cette navbar peut aussi se déplier / replier afin de gagner de l'espace sur les pages.