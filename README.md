# Gestion de salle de sport

Application web de gestion des adhérents, des abonnements, des coachs, des cours collectifs et des présences. Projet individuel réalisé par **Mohamed Bouray** dans le cadre du module **Programmation Web Dynamique**, sujet n° 60.

## Fonctionnalités

| Espace | Fonctionnalités |
| --- | --- |
| **Administrateur** | Gestion des membres, des coachs, des cours, du planning, des réservations, des tarifs, des abonnements et des paiements de démonstration. Suivi des entrées et des sorties, validation des propositions de cours et configuration du site public. |
| **Coach** | Consultation des cours et du planning, gestion des disponibilités, proposition de cours et pointage des participants. |
| **Membre** | Consultation du catalogue et du planning, suivi des abonnements, paiement simulé, réservation ou annulation d’une séance et consultation de l’historique. |

La réservation nécessite un abonnement valide et compatible avec le cours, ainsi qu’une place disponible. Le pointage à l’entrée de la salle et la validation de la présence à un cours sont enregistrés séparément. Laravel Scheduler clôture automatiquement les séances terminées. Les horaires sont stockés en UTC et affichés dans le fuseau `Africa/Casablanca`.

## Architecture

| Élément | Technologies et rôle |
| --- | --- |
| `frontend/` | Interface React avec Vite et Tailwind CSS. |
| `backend/` | API REST Laravel, authentification avec Sanctum, règles métier et migrations MySQL. |
| `docker-compose.yml` | Services de développement et exécution des tâches planifiées. |
| `docker-compose.test.yml` | Environnement de test isolé avec sa propre base MySQL. |

## Installation locale

**Prérequis** — Git, Docker et Docker Compose v2. Exécuter les commandes depuis la racine du dépôt, où se trouve `docker-compose.yml`.

Pour une première installation, copier les fichiers de configuration manquants :

```bash
test -f .env || cp .env.example .env
test -f backend/.env || cp backend/.env.example backend/.env
test -f frontend/.env || cp frontend/.env.example frontend/.env
```

Renseigner deux mots de passe distincts pour `DB_PASSWORD` et `MYSQL_ROOT_PASSWORD` dans le `.env` de la racine. Préparer ensuite l’application :

```bash
mkdir -p backend/storage/framework/{cache/data,sessions,views} \
  backend/storage/logs backend/bootstrap/cache

docker compose up -d --wait db
docker compose run --rm --no-deps backend composer install --no-scripts
docker compose run --rm --no-deps backend php artisan key:generate
docker compose run --rm --no-deps backend php artisan migrate
docker compose run --rm --no-deps backend php artisan storage:link
docker compose up -d --build
```

Sur une installation existante, conserver la valeur de `APP_KEY` et le lien `backend/public/storage` s’ils sont déjà configurés.

| Service | Adresse locale |
| --- | --- |
| Interface React | <http://localhost:3000> |
| API Laravel | <http://localhost:8001> |
| MySQL | `127.0.0.1:3308` |

## Données de démonstration

Sur une base locale neuve, définir `GYM_DEMO_PASSWORD` dans `backend/.env` avec un mot de passe de 8 à 72 octets, puis charger les données :

```bash
docker compose exec backend php artisan db:seed
```

| Rôle | Compte de démonstration |
| --- | --- |
| Administrateur | `admin@gmail.com` |
| Coach | `coach.nora@example.test` |
| Membre | `member01@example.test` |

Ces comptes utilisent le mot de passe local défini dans `GYM_DEMO_PASSWORD`. Pour la démonstration, l’administrateur attribue un abonnement, le membre simule son paiement, puis l’administrateur active l’abonnement. Le membre peut alors réserver une séance. Le coach enregistre la présence lorsque le pointage est ouvert.

## Courriels

La configuration locale par défaut (`MAIL_MAILER=log`) écrit les messages dans les logs Laravel. Le lien de vérification d’un nouveau compte se trouve dans `backend/storage/logs/laravel.log`.

Pour envoyer les courriels via Resend, définir `MAIL_MAILER=resend`, `RESEND_API_KEY` et une adresse `MAIL_FROM_ADDRESS` autorisée dans `backend/.env`. Recharger la configuration avec `docker compose exec backend php artisan config:clear`. Garder les fichiers `.env` renseignés et les clés hors du dépôt Git.

## Tests et audits

Les tests Laravel utilisent une base MySQL dédiée, `academic_db_test`. Installer d’abord les dépendances du backend, puis lancer la suite isolée :

```bash
docker compose -f docker-compose.test.yml run --rm backend-test
docker compose -f docker-compose.test.yml down
```

Avec les services de développement démarrés, exécuter les vérifications suivantes :

```bash
docker compose exec frontend node --test tests/gymDates.test.js
docker compose exec frontend npm run build
docker compose exec backend php artisan schedule:list
docker compose exec frontend npm audit
docker compose exec backend composer audit --locked
```

Pour lancer l’audit Composer directement depuis la racine du dépôt, utiliser `composer --working-dir=backend audit --locked`. Le manifeste `composer.json` et le fichier `composer.lock` se trouvent dans `backend/`.