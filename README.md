# ReservationFaculte — Gestion des réservations universitaires

Application web complète de gestion et de réservation des salles de cours et laboratoires universitaires (**User Story Jira `RES-5` : Réserver une salle ou un laboratoire libre**), conçue de zéro avec **Laravel 12**, **React 18**, **TypeScript**, **Inertia.js**, **Tailwind CSS** et **SQLite**.

---

## Table des matières

1. [Fonctionnalités principales](#fonctionnalités-principales)
2. [Règles métier critiques](#règles-métier-critiques)
3. [Architecture technique](#architecture-technique)
4. [Prérequis](#prérequis)
5. [Installation sur Windows (PowerShell)](#installation-sur-windows-powershell)
6. [Configuration et initialisation](#configuration-et-initialisation)
7. [Création d'un compte administrateur](#création-dun-compte-administrateur)
8. [Démarrage de l'application](#démarrage-de-lapplication)
9. [Tests automatisés et vérifications](#tests-automatisés-et-vérifications)
10. [Build de production](#build-de-production)

---

## Fonctionnalités principales

### Authentification et rôles
- Inscription, connexion, déconnexion, confirmation de mot de passe et réinitialisation de mot de passe.
- Gestion sécurisée des sessions et contrôle d'accès par rôles (Policies + Middleware dédié) :
  - **Administrateur (`admin`)** : gestion des salles, laboratoires et validation/rejet des réservations.
  - **Utilisateur (`user` — Étudiant ou Enseignant)** : recherche de disponibilités, soumission, suivi et annulation de ses propres réservations.

### Recherche de disponibilités et réservation (Utilisateur)
- Filtrage dynamique des salles et laboratoires actifs par **type** (`room` / `lab`), **bâtiment**, **capacité minimale** et **mot-clé** (nom, code, description, équipements).
- Filtrage temps réel par **date**, **heure de début** et **heure de fin** directement calculé sur les enregistrements réels en base de données.
- Soumission de demande avec motif obligatoire (statut initial `pending`).
- Suivi complet de l'historique personnel et annulation des réservations éligibles (`pending` ou `approved` à venir).

### Tableau de bord et gestion (Administrateur)
- Statistiques en temps réel : total salles, total laboratoires, espaces actifs, réservations en attente, approuvées, rejetées, annulées et activité récente.
- Création, modification, activation/désactivation des espaces (bâtiment, étage/localisation, capacité, description, équipements) et consultation de l'historique par espace.
- Traitement des demandes de réservation : recherche/filtrage, approbation avec revérification de conflit, rejet et ajout de note administrative.

---

## Règles métier critiques

- **Intervalles semi-ouverts `[start_time, end_time)`** :
  - Deux créneaux adjacents (ex. `09:00–10:00` et `10:00–11:00`) sont **autorisés**.
  - Tout chevauchement strict (`existing_start < requested_end AND existing_end > requested_start`) est **rejeté** avec un message d'erreur explicite en français.
  - `start_time` doit être strictement antérieur à `end_time`.
- **Statuts de réservation** :
  - `pending` (En attente) et `approved` (Approuvée) **bloquent** le créneau horaire.
  - `rejected` (Rejetée) et `canceled` (Annulée) **libèrent** le créneau horaire.
- **Protection contre les doubles réservations (concurrence)** :
  - Validation côté serveur (Form Requests + `ReservationService`).
  - Transactions SQL (`DB::transaction`) combinées à un verrouillage atomique (`Cache::lock` par espace/date et `lockForUpdate`) lors de la création et lors de l'approbation par un administrateur.

---

## Architecture technique

| Couche | Technologies |
| :--- | :--- |
| **Backend** | PHP 8.2+ (compatible 8.4), Laravel 12, Eloquent ORM, Form Requests, Policies |
| **Frontend** | React 18, TypeScript, Inertia.js 2, Tailwind CSS 4, Lucide React, Ziggy |
| **Base de données** | SQLite (développement local et tests automatisés) |
| **Outils de build** | Composer 2, Node.js 22.12+, npm, Vite 7 |
| **Tests** | PHPUnit 11 (tests unitaires et tests fonctionnels Feature) |

---

## Prérequis

- **PHP** `8.2` à `8.4` avec les extensions suivantes activées : `pdo_sqlite`, `sqlite3`, `mbstring`, `openssl`, `xml`, `ctype`, `curl`, `zip`, `fileinfo`, `bcmath`, `intl`.
- **Composer** `2.x`.
- **Node.js** `22.12+` et **npm** `10+`.
- **Git** `2.x`.

---

## Installation sur Windows (PowerShell)

### 1. Installer PHP (source officielle)
Via **Winget** (ou depuis le site officiel [windows.php.net/download](https://windows.php.net/download/)) :

```powershell
winget install PHP.PHP.8.4
```

Vérifier l'installation et les extensions requises :

```powershell
php -v
php -m
```

> Assurez-vous que `extension=pdo_sqlite`, `extension=sqlite3`, `extension=mbstring`, `extension=openssl`, `extension=curl`, `extension=zip` et `extension=fileinfo` sont décommentées dans votre fichier `php.ini`.

### 2. Installer Composer
Télécharger et exécuter l'installateur officiel depuis [getcomposer.org/download](https://getcomposer.org/download/) ou via Winget :

```powershell
winget install Composer.Composer
composer --version
```

### 3. Installer Node.js (22.12+)
Via Winget ou depuis [nodejs.org](https://nodejs.org/) :

```powershell
winget install OpenJS.NodeJS.LTS
node -v
npm -v
```

### 4. Préparer l'espace de travail

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\source\ReservationFaculte"
Set-Location "$env:USERPROFILE\source\ReservationFaculte"
Get-Location
```

---

## Configuration et initialisation

Depuis la racine du projet :

```powershell
# 1. Installer les dépendances PHP
composer install

# 2. Copier le fichier d'environnement
Copy-Item .env.example .env

# 3. Générer la clé d'application Laravel
php artisan key:generate

# 4. Initialiser le fichier de base de données SQLite (s'il n'existe pas)
if (!(Test-Path "database\database.sqlite")) { New-Item -ItemType File -Path "database\database.sqlite" | Out-Null }

# 5. Exécuter les migrations et insérer les espaces de démonstration fictifs
php artisan migrate --seed

# 6. Installer les dépendances frontend et compiler les assets
npm ci
npm run build
```

> **Sécurité :** Aucun compte administrateur avec mot de passe codé en dur n'est créé par les seeders. Utilisez la commande dédiée ci-dessous.

---

## Création d'un compte administrateur

Créez un administrateur de manière sécurisée et interactive via la commande Artisan :

```powershell
php artisan app:create-admin
```

La commande vous demandera le nom complet, l'adresse e-mail, le département (optionnel) et un mot de passe sécurisé (avec confirmation).

---

## Démarrage de l'application

### Mode développement (serveur Laravel + Vite HMR)

Ouvrez deux terminaux PowerShell à la racine du projet :

```powershell
# Terminal 1 — Serveur backend Laravel
php artisan serve
```

```powershell
# Terminal 2 — Serveur de développement Vite
npm run dev
```

L'application est ensuite accessible sur : **http://127.0.0.1:8000**

### Mode production locale (après `npm run build`)

```powershell
php artisan serve
```

---

## Tests automatisés et vérifications

### Suite de tests backend (PHPUnit)

```powershell
php artisan test
```

Pour un affichage détaillé par scénario :

```powershell
php artisan test --testdox
```

### Vérification TypeScript

```powershell
npm run typecheck
```

---

## Build de production

```powershell
npm ci
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache
```
