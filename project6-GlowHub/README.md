# Glow Hub ✨

**Glow Hub** est une plateforme web de bien-être qui centralise le suivi de la nutrition, de l'activité physique et du bien-être mental. Elle propose également un coach IA et un tableau de bord permettant de suivre l'évolution des habitudes.

Le projet a été conçu autour d'une **architecture orientée services (SOA)** : les domaines métier sont répartis en microservices indépendants qui communiquent entre eux avec **gRPC et Protocol Buffers**.

## Fonctionnalités principales

- Tableau de bord regroupant les indicateurs de bien-être.
- Création et suivi de programmes nutritionnels.
- Journalisation des repas et analyse nutritionnelle.
- Création de programmes d'entraînement et suivi des séances.
- Suivi de l'humeur et accès à des exercices de bien-être mental.
- Coach IA avec recommandations et synthèses personnalisées.
- Historique et suivi de la progression.
- Notifications utilisateur.
- Authentification avec Firebase Authentication.

## Technologies utilisées

### Frontend
- React
- JavaScript
- Vite
- React Router
- Firebase Authentication

### Backend
- Node.js
- Express.js
- API Gateway REST
- Microservices gRPC
- Protocol Buffers (`.proto`)
- Firebase Admin SDK
- Cloud Firestore
- Google Gemini API

## Architecture

Le navigateur communique avec une **API Gateway** via REST. La Gateway vérifie le jeton Firebase et transmet les requêtes aux microservices internes via gRPC.

| Composant | Responsabilité | Port par défaut |
|---|---|---:|
| Frontend React + Vite | Interface utilisateur | 5173 |
| API Gateway Express | Point d'entrée REST et authentification | 3000 |
| Nutrition | Programmes et journal alimentaire | 50051 |
| Fitness | Programmes et suivi des entraînements | 50052 |
| Mental Wellness | Humeur et exercices de bien-être | 50053 |
| AI Coach | Assistant IA et recommandations | 50054 |
| Notifications | Notifications utilisateur | 50055 |

Les contrats de communication entre services sont définis dans les fichiers Protocol Buffers du dossier `backend/proto/`.

## Prérequis

- Node.js 18 ou supérieur (Node.js 20 LTS recommandé)
- npm
- Un projet Firebase avec Authentication (e-mail/mot de passe) et Cloud Firestore activés
- Une clé API Google Gemini pour activer les fonctionnalités IA

## Installation et lancement

### 1. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd glow-hub
```

### 2. Configurer Firebase

- Créez un projet dans la console Firebase.
- Activez la méthode de connexion **E-mail / mot de passe**.
- Créez la base Cloud Firestore.
- Créez un compte de service et conservez le fichier JSON privé localement.
- Configurez le fichier d'identifiants Firebase selon les variables de `backend/.env.example`.
- Ajoutez la configuration Firebase Web dans `frontend/.env`, en vous basant sur `frontend/.env.example`.

### 3. Configurer et lancer le backend

```bash
cd backend
npm install
```

Créez un fichier `.env` à partir de `.env.example`, puis renseignez les variables Firebase et Gemini avec vos propres valeurs.

Lancez la Gateway et les microservices :

```bash
npm start
```

La Gateway est disponible par défaut sur `http://localhost:3000`.

### 4. Configurer et lancer le frontend

Dans un autre terminal :

```bash
cd frontend
npm install
npm run dev
```

## Vérification

Vous pouvez vérifier que la Gateway fonctionne avec :

```bash
curl http://localhost:3000/api/health
```

Les routes applicatives nécessitent un jeton d'authentification Firebase valide.

## Sécurité

- Ne publiez jamais les fichiers `.env`, les clés API Gemini ou les clés privées de comptes de service Firebase.
- Ne publiez jamais de fichier `service-account.json` ou tout autre fichier contenant une clé privée.
- Utilisez les fichiers `.env.example` uniquement avec des valeurs fictives ou des placeholders.
- Vérifiez les règles Firestore et les variables d'environnement avant tout déploiement.

## Statut

Projet web full-stack réalisé dans le cadre d'un projet académique autour de l'architecture orientée services.

## Auteur

Développé dans le cadre d'un projet académique.
