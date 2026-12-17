# PortfolioAI 🚀

**PortfolioAI** est une plateforme web qui facilite la création de portfolios professionnels pour les étudiants et les développeurs. Elle transforme les informations d'un CV et les dépôts GitHub autorisés en un portfolio personnalisable et publiable, tout en laissant à l'utilisateur le contrôle de la validation du contenu.

La plateforme propose également un espace destiné aux entreprises pour rechercher des candidats, consulter leurs portfolios et entrer en contact avec eux.

## 🎯 Objectifs

- Réduire le temps nécessaire à la création d'un portfolio professionnel.
- Valoriser les projets et les compétences présents dans le CV et sur GitHub.
- Adapter la présentation des projets au poste recherché.
- Faciliter la mise en relation entre candidats et entreprises.

## ✨ Fonctionnalités

### Espace utilisateur

- Inscription et connexion.
- Gestion du profil et import de CV (PDF ou Word).
- Connexion à GitHub et sélection des dépôts publics autorisés.
- Analyse des projets, technologies et compétences.
- Génération de descriptions de projets en deux formats : technique et vulgarisé.
- Classement des projets selon le poste ou le domaine visé.
- Personnalisation du portfolio avec six modèles graphiques.
- Édition du contenu, prévisualisation et publication avec lien public.
- Career Assistant : conseils, analyse des compétences à développer et feuille de route d'apprentissage.
- Messagerie et notifications.

### Espace entreprise

- Création et gestion du profil entreprise.
- Recherche de candidats selon le poste, la formation, la localisation et les compétences.
- Consultation des portfolios publiés.
- Ajout de candidats aux favoris et suivi des profils contactés.
- Recruiter Assistant : aide à l'évaluation de profils selon des critères vérifiables et à la rédaction d'offres ou de messages.
- Messagerie avec les candidats et notifications.

## 🧠 Intelligence artificielle

L'API Gemini est utilisée pour assister la rédaction des descriptions de projets et alimenter les assistants Career Assistant et Recruiter Assistant.

Les contenus générés restent modifiables et doivent être relus et validés par l'utilisateur avant la publication du portfolio. L'IA doit s'appuyer sur les informations fournies et ne pas inventer de compétences ou d'expériences.

## 🛠️ Technologies utilisées

| Partie | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Base de données | Firebase Cloud Firestore |
| Authentification | Firebase Authentication |
| Stockage de fichiers | Firebase Storage |
| Traitements serveur | Firebase Cloud Functions |
| IA générative | Google Gemini API |
| Intégration GitHub | GitHub REST API |

## 🏗️ Architecture générale

- **React.js** fournit l'interface utilisateur, l'éditeur et le rendu des portfolios.
- **Node.js / Express.js** gèrent l'API et la logique métier.
- **Firebase Authentication** gère l'authentification.
- **Cloud Firestore** stocke les profils, projets, portfolios, messages et notifications.
- **Firebase Storage** conserve les CV, documents et images.
- **Cloud Functions** exécutent les traitements côté serveur.
- **Gemini API** assiste l'analyse et la génération de contenu.
- **GitHub REST API** permet d'accéder aux dépôts sélectionnés avec l'autorisation de l'utilisateur.

## 🚀 Installation

> Les commandes exactes peuvent varier selon l'organisation du dépôt. Vérifiez les scripts `package.json` du frontend et du backend.

### Prérequis

- Node.js et npm.
- Un projet Firebase.
- Un projet Google AI Studio avec une clé Gemini.
- Un compte GitHub pour tester la connexion aux dépôts.

### 1. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd PortfolioAI
```

### 2. Installer les dépendances

Installez les dépendances dans les dossiers du frontend et du backend :

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

### 3. Configurer les variables d'environnement

Créez les fichiers `.env` nécessaires à partir des fichiers `.env.example` fournis dans le projet, puis renseignez les paramètres Firebase, Gemini et GitHub attendus par l'application.

Configurez également Firebase Authentication, Cloud Firestore et Firebase Storage dans votre propre projet Firebase.

### 4. Démarrer l'application

Depuis les dossiers frontend et backend, utilisez les scripts définis dans leurs `package.json` respectifs. Par exemple, si les scripts `dev` sont disponibles :

```bash
npm run dev
```

Lancez le frontend et le backend dans deux terminaux séparés si le projet utilise deux processus distincts.

## 🔐 Sécurité et confidentialité

- Les utilisateurs accèdent uniquement aux données qui leur sont autorisées.
- L'accès aux dépôts GitHub dépend des autorisations accordées par l'utilisateur.
- Les clés API et secrets doivent rester côté serveur.
- Les règles Firebase Firestore et Storage doivent limiter l'accès aux ressources de chaque utilisateur.
- La publication d'un portfolio nécessite la validation de son contenu par l'utilisateur.

**Ne publiez jamais** de fichier `.env`, de clé API, de jeton GitHub ou de clé privée de compte de service Firebase. Utilisez des valeurs fictives dans les fichiers `.env.example` et vérifiez votre `.gitignore` avant le push sur GitHub.

## 👥 Équipe

Projet réalisé par :

- Amani Jaballi
- Takwa Abedellaoui

**Formation :** Développement des Systèmes d'Information (DSI 31), groupe 1.

## 📌 Méthodologie

Le projet a été organisé selon la méthode Agile Scrum et réparti en deux sprints principaux : l'espace utilisateur et l'espace entreprise.

## 🔮 Perspectives d'amélioration

- Ajouter l'export des portfolios au format PDF.
- Prendre en charge plusieurs langues.
- Enrichir les tableaux de bord statistiques.
- Renforcer les tests automatisés et le déploiement continu.

---

*PortfolioAI — Du CV au portfolio publié.*
