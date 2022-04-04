# US1 (Théo) #1
## Première partie de la page d'accueil de l'application

Avec une image du musée en en-tête et la partie information pratique contenant la météo du jour ainsi que l'état du musée (ouvert/fermé) 

- L'API de la météo est récupérée depuis un site externe et implémentée dans la page via une requête à cette API

- Puis les horaires du musée sont gérées côtés client afin d'afficher si le musée est ouvert ou non

```js
    let renderState;      /* Variable contenant l'état du musée à afficher */
    let stateColor;       /* Variable contenant la couleur de l'état */
    let renderReOpening;  /* Variable contenant l'heure de réouvertuve du musée pendant la pause de midi */

    let currentDate = new Date(); /* Récupération de la date courante de l'utilisateur */

    /* Si on est lundi le musée affiche 'fermé' en rouge */
    if (currentDate.getDay() == 1)
    {
        renderState = "fermé";
        stateColor = {color: 'red'};
    }
    else
    {
        /* Si on est samedi les horaires sont de 13h30 à 17h30 */
        if (currentDate.getDay() == 6 && currentDate.getHours() >= 13 && currentDate.getHours() <= 18 )
        {
            if (currentDate.getHours() == 13 && currentDate.getMinutes() < 30 || currentDate.getHours() == 18 && currentDate.getMinutes() > 30)
            {
                renderState = "fermé";
                stateColor = {color: 'red'};
            }
            else
            {
                renderState = "ouvert";
                stateColor = {color: 'green'};
            }
        }
        else
        {
            /* Si on est de mardi, mercredi, jeudi vendredi ou dimanche les horaires sont de 10h à 12h30 puis 13h30 à 17h30 */
            if (currentDate.getHours() >= 10 && currentDate.getHours() <= 18)
            {
                /* À la pause de midi on affiche l'heure de réouverture du musée */
                if (currentDate.getHours() == 12 && currentDate.getMinutes() > 30 || currentDate.getHours() == 13 && currentDate.getMinutes() < 30)
                {
                    renderState = "fermé";
                    stateColor = {color: 'red'};
                    renderReOpening = "(Ouvre à 13h30)";
                }
                else if (currentDate.getHours() == 17 && currentDate.getMinutes() > 30)
                {
                    renderState = "fermé";
                    stateColor = {color: 'red'};
                }
                else
                {
                    renderState = "ouvert";
                    stateColor = {color: 'green'};
                }
            }
            else
            {
                renderState = "fermé";
                stateColor = {color: 'red'};
            }
        }
    }

```

# US2 (Hugo) #2
## Affichage de la carte des bateaux

Une fonctionnalité qui permet d'afficher la carte de la rochelle, il ya un zoom sur le musée maritime ainsi que l'emplacement des bateaux, on peut cliquer dessus pour afficher une courte description, savoir si il est ouvert ainsi qu'un lien sur le titre de bateau pour arriver à la page de celui-ci.

# US3 (Matis) #3
## Affichage des informations d'un bateau (Description, historique et caractéristiques)

Une fonctionnalité permet d'afficher dans la pages la Description, l'historique, et les caractéristiques d'un bateau choisis et récupérer dans l'api.

Les éléments sont découpés en plusieurs composant par rapport aux informations qu'ils décrivent.

les informations récupérerés de l'api sont données en props dans les différents composants afin de les récupérés dedans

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

# US6 (Ingrid) #6
## Création de la page de la liste des bateaux

Tous les bateaux du musée, contenus dans l'api, sont listés dans la page.
Chaque bateau est représenté par une "carte bateau" affichant l'image et le nom du bateau en question.
L'image et le nom de chaque bateau sont récupérés depuis l'api et affichés avec react.
Sur chaque carte se trouve un bouton "détails" amenant à la page de détails du bateau en question.
La page contient une entête, un composant contenant toutes les cartes et le menu bas (la navbar de l'US3).

# US8 (Louis) #8
## Création de la page des réservations des bateaux

Tous les tranches horaires d'un bateau, contenus dans l'api, sont listés dans la page. il y a un nombre de personnes max qui peut monter dans le bateaux que l'on gère avec le nombre de réservations enregistré selon l'horaire. Cet US n'a pas pu être terminé par manque de temps et de soucis technique. L'affichage est prêt ils nous suffit juste de le remplir avec l'API. Nous pouvons y accéder avec la route /boats/{id}/schedule