## Création de l'API

### Se connecter sur le conteneur `php-fpm`
```bash
docker compose exec php-fpm bash 
```

### Se déplacer dans le répertoire `app` dans le conteneur `php-fpm`
```bash
cd /app
```

### Création du projet `sfapi`
```bash
composer create-project symfony/skeleton:"^5.3" sfapi
```

### Se déplacer dans le répertoire `app/sfapi` dans le conteneur `php-fpm`
```bash
cd /app/sfapi
```

### Installation des dépendances
```bash
composer install
```

### Ajoute le support des en-têtes CORS (Cross-Origin Resource Sharing) dans l'application symfony `sfapi`

```bash
cd /app/sfapi
composer req cors
```

Fichier `sfapi/config/nelmio_cors.yaml`

**ATTENTION** : à la valeur la env var `CORS-ALLOW-ORIGIN` qui se trouve dans le fichier `sfapi/.env`

### Bundle pour avoir la commande make :
```bash
composer require symfony/maker-bundle --dev
```

### commande pour avoir les ORM :
```bash
composer require orm
```

Dans le ficher `sfapi/.env` ajouter le lien avec la DB :

```
DATABASE_URL="mysql://api:api@mysql:3306/dbsfapi?serverVersion=8.0"
```

### ajout d'Api-platform :
```bash
composer require api
```

## Création des Entités :

```bash
php bin/console make:entity
```

<div align="center" style="margin-top: 20px"><img src="images/modeleBD.png" /></div>

### Création de la fixture :

```bash
composer require --dev orm-fixtures
```

