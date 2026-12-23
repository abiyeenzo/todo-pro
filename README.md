# Todo Pro

Liste de tâches en un seul fichier PHP. Pas de base de données ni de dépendance : les tâches sont enregistrées dans un fichier JSON, à côté du script.

## Installation

PHP 8.0 ou plus récent, avec l'extension `mbstring`.

```bash
git clone https://github.com/abiyeenzo/todo-pro
cd todo-pro
php -S localhost:8000
```

Puis ouvrir http://localhost:8000/todo.php. Le dossier doit être accessible en écriture : `todo_data.json` est créé au premier ajout.

## Fonctions

- Tâches avec catégorie, priorité et date limite
- Recherche, filtres et tri sans recharger la page
- Nombre de tâches et progression
- Thème clair ou sombre, mémorisé par un cookie
- Import et export en JSON

La limite est de 1000 tâches (`MAX_TASKS`, en haut du fichier).

## Mise en ligne

Il n'y a pas de comptes : toute personne qui ouvre la page voit et modifie la liste. Sur un serveur public, protégez-la par un mot de passe.

`todo_data.json` ne doit pas être téléchargeable. Le `.htaccess` fourni le bloque sous Apache, à condition que `AllowOverride` l'autorise. Sous Nginx, ajoutez :

```nginx
location = /todo_data.json { deny all; }
```

## Licence

[MIT](LICENSE)
