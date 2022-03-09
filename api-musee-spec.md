# Spécification de l'API par US

## US1

Objectifs : Bandeau header (voir maquette) + Affichage infos pratiques (météo + musée ouvert/fermé)

### Modèle du domaine

figure ModèleDuDomaine de l'US1

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|--- |--- |--- |--- |--- |--- |--- |
|Théo|Admin|affiche la page d'accueil|géré par ApiPlatform| /| GET /api/musee|

## US2

Objectifs : affiche la carte avec marqueur sur les navires du bassin

### Modèle du domaine

figure ModèleDuDomaine de l'US2

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|--- |--- |--- |--- |--- |--- |--- |
|Hugo|Admin|affiche la page d'accueil|géré par ApiPlatform| /| GET /api/navires|
