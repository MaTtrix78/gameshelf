# GameShelf

Application Symfony 7.4 de gestion de boutique de jeux vidéo d'occasion (catalogue public et administration réservée au personnel).

## Prérequis

- PHP 8.2+
- Composer
- MySQL ou MariaDB
- Accès à `packagist.org`, `github.com` et `cdn.jsdelivr.net`

## Installation (Étape 1)

```bash
git clone https://github.com/MaTtrix78/gameshelf.git
cd gameshelf
composer install
```

Créer le fichier `.env.local` à la racine avec l'adresse de votre base de données :

```dotenv
DATABASE_URL="mysql://root:@127.0.0.1:3306/gameshelf?serverVersion=8.0.31&charset=utf8mb4"
```

Créer la base de données puis lancer le serveur :

```bash
php bin/console doctrine:database:create
symfony serve
```

*(Sans le binaire Symfony : `php -S 127.0.0.1:8000 -t public public/index.php`)*
