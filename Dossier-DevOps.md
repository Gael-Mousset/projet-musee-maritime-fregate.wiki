# Explication mise en oeuvre DevOps

Rédaction d'un fichier `READme.md` expliquant comment démarrer le projet (voir fichier à la racine du projet)

## Mise en place d'une règle de nommage pour les commits :

[Règle de nommage](https://forge.iut-larochelle.fr/tjamard/2021-2022-info2-dw-projet-musee-maritime-fregate/-/wikis/R%C3%A8gle-de-nommage)

## Mise en place d'une Milestone `Main Sprint` contenant toutes les Issues du projet relatives aux différentes User Story :

[Milestone Main Sprint](https://forge.iut-larochelle.fr/tjamard/2021-2022-info2-dw-projet-musee-maritime-fregate/-/milestones/1#tab-issues)

Cela nous servait à la gestion du projet

## Mise en place d'une pipeline d'intégration continue via sonar :

[Lien Sonar](https://forge-sonar.iut-larochelle.fr/dashboard?id=2021-2022-INFO2-DW-Projet-Musee-Maritime-Fregate)

[Pipeline](https://forge.iut-larochelle.fr/tjamard/2021-2022-info2-dw-projet-musee-maritime-fregate/-/pipelines)

Cette pipeline avait pour but de nous avertir des différentes erreurs de développement que nous faisions lorsque nous mettions à jour le projet sur la branche principale  

## Utilisation d'une stack `Docker` contenant 4 services essentiels au projet :

- un serveur web `NGINX` afin d'avoir accès en local au projet depuis un navigateur
- un conteneur `PHP` afin de réaliser la partie back-end avec `Symfony` et `API Platform`
- un conteneur `MySQL` qui contiendra notre base de données pour le projet
- un conteneur `React` afin de réaliser la partie front-end du projet