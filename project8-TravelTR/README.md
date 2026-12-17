# ✈️ Travel TR

**Travel TR** est une application web full-stack de réservation de voyages : catalogue de destinations avec recherche et filtres, pages de détails, comptes utilisateurs et gestion des réservations. L'interface est en français et s'adapte aux ordinateurs, tablettes et téléphones.

> **Projet académique / démonstration :** les destinations, prix, dates et adresses sont fictifs. Aucun paiement réel n'est géré.
<img width="1312" height="916" alt="Capture d&#39;écran 2026-12-17 225150" src="https://github.com/user-attachments/assets/6a8bcd86-eb84-4c67-add8-c21aac8ccfe4" />


---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Technologies](#technologies)
- [Architecture](#architecture)
- [Installation](#installation)
- [Configuration](#configuration)
- [Lancer l'application](#lancer-lapplication)
- [Tests](#tests)
- [Sécurité](#sécurité)
- [Captures d'écran](#captures-décran)
- [API REST](#api-rest)
- [Pistes d'amélioration](#pistes-damélioration)
- [Auteure](#auteure)
- [Crédits](#crédits)

## Fonctionnalités

| Page | Description |
|---|---|
| **Accueil** | Recherche rapide, destinations à la une, catégories de voyages et offres par budget |
| **Destinations** | Catalogue filtrable par **pays**, **budget** et **type de voyage**, recherche textuelle, tri (popularité, prix, note, nom). Les filtres sont conservés dans l'URL, donc les recherches sont partageables |
| **Détails d'une destination** | Galerie photos, description, points forts, activités, dates de départ, places restantes et prix |
| **Réservation** | Processus en **trois étapes** : destination, date de départ, voyageurs, avec récapitulatif et total calculé en temps réel |
| **Mes réservations** | Liste des réservations, modification (voyageurs, remarques) et annulation selon les règles |
| **Connexion / Inscription** | Validation côté client **et** côté serveur, messages d'erreur en français |
| **Mon profil** | Modification du nom, de l'e-mail, du téléphone et du mot de passe |
| **À propos / Contact** | Présentation du projet et formulaire de contact enregistré en base de données |
| **Page 404** | Page personnalisée pour les URL inconnues |

### Règles de réservation (appliquées par l'API)

- Réservation possible jusqu'à **3 jours** avant le départ, dans la limite des places disponibles.
- Une seule réservation active par utilisateur et par départ.
- Modification possible jusqu'à **7 jours** avant le départ.
- Annulation en ligne possible jusqu'à **48 heures** avant le départ ; les places annulées sont remises en vente.
- Entre 1 et 9 voyageurs par réservation.

> **Paiement :** aucune passerelle de paiement n'est intégrée. Les réservations restent « En attente » et « Non payée ».

## Technologies

**Frontend**
- [Angular](https://angular.dev) : composants standalone, signals, formulaires réactifs, routes en lazy loading, guards, interceptor HTTP
- RxJS, TypeScript, SCSS
- Tests unitaires avec Vitest

**Backend**
- [Node.js](https://nodejs.org) et [Express 5](https://expressjs.com)
- [SQLite](https://sqlite.org) via le module intégré `node:sqlite` (requêtes préparées, transactions)
- [Argon2id](https://github.com/ranisalt/node-argon2) pour le hachage des mots de passe
- [Zod](https://zod.dev) pour la validation des données
- `helmet` (en-têtes de sécurité, CSP) et `express-rate-limit` (limitation de débit)
- Tests d'API avec `node:test` et `supertest`

**Tests de bout en bout :** `puppeteer-core` avec Chrome en mode headless.

## Architecture

```text
Travel-Tr/
├── backend/                     # API REST Express
│   ├── src/
│   │   ├── app.js               # Configuration Express, sécurité, routes
│   │   ├── server.js            # Point d'entrée du serveur
│   │   ├── config.js            # Configuration par variables d'environnement
│   │   ├── db/                  # Schéma SQL, connexion, données de démonstration
│   │   ├── middleware/          # Sessions, CSRF, validation, limitation de débit, erreurs
│   │   ├── routes/              # auth, users, destinations, reservations, contact
│   │   ├── utils/               # Hachage, jetons, erreurs HTTP
│   │   └── validation/          # Schémas Zod
│   ├── test/                    # Tests de l'API
│   └── .env.example
├── frontend/                    # Application Angular
│   └── src/app/
│       ├── core/                # Modèles, services, guards, interceptors, configuration
│       ├── shared/              # Composants réutilisables, validateurs, directives
│       ├── layout/              # En-tête et pied de page
│       └── features/            # Pages de l'application
├── e2e/                         # Tests de bout en bout (Chrome headless)
└── docs/                        # Captures d'écran et documentation de sécurité
```

En développement, Angular (`ng serve`, port 4200) redirige les appels `/api` vers le backend (port 3000) grâce à `proxy.conf.json`. En production, le backend sert aussi l'application Angular compilée depuis la **même origine**, ce qui simplifie la gestion des cookies et du CSRF.

### Modèle de données

`users` · `sessions` · `destinations` · `activities` · `trips` (départs) · `reservations` · `contact_messages`

Une destination possède plusieurs départs ; une réservation relie un utilisateur à un départ. Les contraintes (`UNIQUE`, `CHECK`, clés étrangères) garantissent la cohérence des données même en cas d'erreur dans le code.

## Installation

**Prérequis :** Node.js **22.22.3 ou plus** (22.x), **24.15.0 ou plus** (24.x) ou 26+, et npm.

```bash
git clone https://github.com/takwaabdellaoui0-coder/Travel-Tr.git
cd Travel-Tr
npm run install:all
```

## Configuration

Copiez le fichier d'exemple vers `backend/.env`.

**Windows (CMD) :**

```cmd
copy backend\.env.example backend\.env
```

**macOS / Linux :**

```bash
cp backend/.env.example backend/.env
```

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `NODE_ENV` | `development`, `production` ou `test` | `development` |
| `PORT` | Port de l'API | `3000` |
| `DATABASE_PATH` | Fichier de la base SQLite | `data/travel-tr.sqlite` |
| `CORS_ORIGINS` | Origines autorisées si le frontend est hébergé séparément | vide = même origine |
| `COOKIE_SECURE` | Cookies réservés au HTTPS | `true` en production |
| `SESSION_TTL_HOURS` | Durée de vie d'une session | `168` (7 jours) |
| `TRUST_PROXY` | Nombre de proxys inverses de confiance | `0` |

Aucune clé secrète à fournir : les jetons de session et CSRF sont générés aléatoirement. La base de données et le catalogue de démonstration sont créés automatiquement au premier démarrage.

> ⚠️ Ne commitez jamais le fichier `.env`. Tout ce qui est intégré au frontend Angular est public : n'y placez aucun secret.

## Lancer l'application

### Développement (deux terminaux)

**Terminal 1 : API**

```bash
npm run dev:api
```

**Terminal 2 : Angular**

```bash
npm run dev:web
```

- Frontend : http://localhost:4200
- API : http://localhost:3000

### Production

```bash
npm run build
NODE_ENV=production COOKIE_SECURE=true npm start
```

Sous Windows CMD, définissez les variables d'environnement séparément avant `npm start`. Pour un vrai déploiement, utilisez HTTPS avec un reverse proxy (Nginx, Caddy) et configurez `TRUST_PROXY`.

### Réinitialiser la base de démonstration

```bash
npm --prefix backend run seed -- --reset
```

## Tests

```bash
npm test            # tests de l'API (37) et tests unitaires Angular (13)
npm run test:e2e    # tests de bout en bout
```

Les tests de bout en bout nécessitent Chrome (chemin défini par `CHROME_PATH`), l'API lancée sur le port 3000 et le build d'Angular.

## Sécurité

Le détail est dans [`docs/SECURITE.md`](docs/SECURITE.md). En résumé :

- **Mots de passe** hachés avec **Argon2id** (paramètres recommandés par l'OWASP), jamais stockés en clair
- **Sessions côté serveur** : cookie `HttpOnly`, `SameSite=Lax`, `Secure` en production ; seul le hachage SHA-256 du jeton est stocké en base
- **Protection CSRF** par double soumission (`XSRF-TOKEN` / `X-XSRF-TOKEN`), intégrée à Angular
- **Anti force brute** : 10 tentatives de connexion par 15 minutes et par couple IP + e-mail ; limites aussi sur l'inscription, le contact et le changement de mot de passe
- **Pas d'énumération de comptes** à la connexion : même message et temps de réponse comparable
- **Contrôle d'accès** : chaque réservation est filtrée par utilisateur (protection contre les IDOR)
- **Transactions** : le décompte des places est atomique, donc pas de sur-réservation
- **Validation** des entrées avec Zod, **requêtes SQL préparées** et listes blanches pour les tris
- **En-têtes de sécurité** (`helmet`) et **Content Security Policy**
- **Erreurs génériques** côté client : aucune trace de pile ni erreur SQL exposée

## Captures d'écran

| Accueil | Destinations |
|---|---|
| <img src="docs/screenshots/01-accueil.png" alt="Page d'accueil" width="420"> | <img src="docs/screenshots/02-destinations.png" alt="Catalogue des destinations" width="420"> |

| Détails d'une destination | Connexion |
|---|---|
| <img src="docs/screenshots/03-detail.png" alt="Détails d'une destination" width="420"> | <img src="docs/screenshots/04-connexion.png" alt="Page de connexion" width="420"> |

| Réservation | Mes réservations |
|---|---|
| <img src="docs/screenshots/06-reservation.png" alt="Page de réservation" width="420"> | <img src="docs/screenshots/07-mes-reservations.png" alt="Mes réservations" width="420"> |

**Version mobile**

<img src="docs/screenshots/11-mobile-accueil.png" alt="Accueil sur mobile" width="260">

## API REST

Toutes les routes sont préfixées par `/api`. Les requêtes qui modifient des données nécessitent l'en-tête `X-XSRF-TOKEN`.

| Méthode | Route | Accès | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Créer un compte |
| `POST` | `/auth/login` | Public | Se connecter |
| `POST` | `/auth/logout` | Public | Se déconnecter |
| `GET` | `/auth/me` | Public | Utilisateur connecté (ou `null`) |
| `GET` / `PUT` | `/users/me` | Connecté | Consulter ou modifier le profil |
| `PUT` | `/users/me/password` | Connecté | Changer le mot de passe |
| `GET` | `/destinations` | Public | Liste (`q`, `country`, `type`, `budget`, `sort`, `featured`) |
| `GET` | `/destinations/filters` | Public | Options de filtres disponibles |
| `GET` | `/destinations/:slug` | Public | Détails, activités et départs |
| `GET` | `/reservations` | Connecté | Mes réservations |
| `GET` | `/reservations/rules` | Connecté | Règles de réservation |
| `GET` | `/reservations/:id` | Propriétaire | Détails d'une réservation |
| `POST` | `/reservations` | Connecté | Créer une réservation |
| `PATCH` | `/reservations/:id` | Propriétaire | Modifier une réservation |
| `POST` | `/reservations/:id/cancel` | Propriétaire | Annuler une réservation |
| `POST` | `/contact` | Public | Envoyer un message |

## Pistes d'amélioration

- Intégration d'un vrai paiement en ligne
- Notifications par e-mail (confirmation, annulation)
- Pipeline CI/CD (tests automatiques à chaque commit)
## captures
<img width="1265" height="917" alt="Capture d&#39;écran 2026-12-17 225128" src="https://github.com/user-attachments/assets/c979f8b5-093c-4b31-9f37-70c76642c294" />
<img width="1467" height="912" alt="Capture d&#39;écran 2026-12-17 225051" src="https://github.com/user-attachments/assets/964416ab-113a-4354-9da7-0407c4e42494" />
<img width="1317" height="917" alt="Capture d&#39;écran 2026-12-17 225033" src="https://github.com/user-attachments/assets/bdb0dc28-5b76-4d60-a30a-5fde388129a8" />

