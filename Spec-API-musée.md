# Spécification de l'API par US

## US1 #1

Objectifs : Bandeau header (voir maquette) + Affichage infos pratiques (météo + musée ouvert/fermé)

### Modèle du domaine : 

Pas de modèle (API météo, Horaires d'ouvertures musée géré côté client)

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Théo|Admin|affiche la page d'accueil|géré par ApiPlatform| /| GET /api/musee|

## US2 #2

Objectifs : affiche la carte avec marqueur sur les navires du bassin

### Modèle du domaine :

<div align="center" style="margin-top: 20px"><img src="images/modeleUS2.png" /></div>

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Hugo|Admin|affiche la page d'accueil|géré par ApiPlatform| /| GET /api/navires|

## US 3 #3

Objectifs : Affiche les informations et les photos d'un bateau

### Modèle du domaine :

<div align="center" style="margin-top: 20px"><img src="images/modeleUS3.png" /></div>

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Matis|Admin|Affiche les informations et les photos d'un bateau|géré par ApiPlatform|/boats/{?id}| GET /api/navire/{id}|

## US 4 #4

Objectifs : Affiche la météo pour les 3 prochains jours

### Modèle du domaine :

Pas de modèle (API météo)

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Gaël|Admin|Affiche la météo pour les 3 prochains jours|géré par ApiPlatform|/weather| GET /api/meteo/{?id}|

## US 5 #5

Objectifs : Affichage de la navbar en bas de page fonctionnelle

### Modèle du domaine :

API non utilisé

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|
|Matis|Admin|Affichage de la navbar en bas de toutes les pages|géré par ApiPlatform|*|

## US 6 #6

Objectifs : Affichage de la liste des bateaux du musee

### Modèle du domaine :

<div align="center" style="margin-top: 20px"><img src="images/modeleUS6.png" /></div>

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Ingrid|Admin|Creation de la page affichant la liste des bateaux|géré par ApiPlatform|/boats| GET /api/boats|

## US 7 #7

Objectifs : Affichage des témoignages des bateaux dans la page de details d'un bateau

### Modèle du domaine :

<div align="center" style="margin-top: 20px"><img src="images/modeleUS7.png" /></div>

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Théo|Admin|Création du composant React affichant la liste des bateaux|géré par ApiPlatform|/boats/{id}| GET /api/boats/{id}|

## US 8 #8

Objectifs : Affichage des différentes tranches horaires des bateaux dans la page de planning d'un bateau

### Modèle du domaine :

<div align="center" style="margin-top: 20px"><img src="images/modeleUS8.png" /></div>

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Louis|Admin|Création du composant React affichant la liste réservations pour chaque bateaux|géré par ApiPlatform|/boats/{id}/schedule|GET /api/boats/{id}|

## US 10

Objectifs : Affichage de la galerie de photos des bateaux du musée

### Modèle du domaine :

<div align="center" style="margin-top: 20px"><img src="images/modeleUS10.png" /></div>

### Spec api

|dev|Rôle|Description route|nom contrôleur|nom route|url route|
|---|:---:|:---:|:---:|:---:|---:|
|Théo|Admin|Affichage de la galerie de photos|géré par ApiPlatform|/picture_gallery|GET /api/boats|