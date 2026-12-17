# SafeNet 🛡️

**SafeNet** est une application mobile communautaire à vocation éducative, destinée aux adolescents. Elle vise à réunir les échanges sociaux, le partage de connaissances et des outils de bien-être numérique dans un environnement intégrant des fonctionnalités de signalement et de modération.

## 🎯 Objectifs

- Favoriser les échanges et la collaboration entre adolescents.
- Encourager le partage de ressources et de connaissances.
- Proposer des activités d'apprentissage interactives.
- Renforcer la sécurité des interactions grâce au signalement et à la modération.
- Sensibiliser les utilisateurs à une gestion équilibrée du temps d'écran.

## ✨ Fonctionnalités

### Espace utilisateur

- Création de compte, connexion et gestion du profil.
- Publication de contenus sous forme de textes et d'images.
- Interactions avec les publications : likes et commentaires.
- Recherche d'utilisateurs et gestion des relations d'amitié.
- Création et participation à des groupes thématiques.
- Échanges et discussions au sein des groupes.
- Consultation et partage de ressources éducatives.
- Création et participation à des quiz interactifs.
- Suivi et limitation du temps d'utilisation de l'application.
- Signalement de publications ou de profils.

### Espace administrateur

- Tableau de bord d'administration.
- Gestion et recherche des utilisateurs.
- Modération des publications.
- Consultation et traitement des signalements.

## 🛠️ Technologies utilisées

| Domaine | Technologies |
|---|---|
| Application mobile | Flutter, Dart |
| Interface utilisateur | Material Design 3 |
| Authentification | Firebase Authentication |
| Base de données | Cloud Firestore |
| Stockage multimédia | Firebase Storage |
| Environnement de développement | Visual Studio Code |

## 🏗️ Architecture et organisation

L'application mobile est développée avec Flutter. Les services Firebase assurent les principales fonctions backend : authentification, stockage des données et gestion des fichiers multimédias.

Le code est organisé par responsabilités :

- `Models/` : structures des données manipulées par l'application.
- `Services/` : opérations liées à Firebase et traitements métier.
- `Controllers/` : logique applicative et interactions entre les composants.
- `View/` : écrans et interfaces graphiques.

Cloud Firestore utilise une organisation en collections et documents pour gérer notamment les utilisateurs, publications, relations d'amitié, groupes, messages, quiz, notifications et signalements.

## 🚀 Installation

### Prérequis

- Flutter SDK installé.
- Dart SDK (fourni avec Flutter).
- Android Studio ou Visual Studio Code.
- Un émulateur Android ou un appareil Android.
- Un projet Firebase configuré pour l'application.

### 1. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd SafeNet
```

### 2. Installer les dépendances

```bash
flutter pub get
```

### 3. Configurer Firebase

Configurez votre propre projet Firebase pour l'application :

1. Activez Firebase Authentication avec les méthodes de connexion utilisées par le projet.
2. Créez et configurez Cloud Firestore.
3. Activez Firebase Storage si le stockage des images est utilisé.
4. Ajoutez les fichiers de configuration Firebase correspondant à votre application Android (et aux autres plateformes prises en charge).

Consultez la documentation officielle de FlutterFire pour générer la configuration adaptée à votre projet.

### 4. Lancer l'application

Vérifiez que votre appareil ou émulateur est détecté :

```bash
flutter devices
```

Puis lancez l'application :

```bash
flutter run
```

## 🔐 Sécurité et confidentialité

SafeNet intègre des mécanismes de signalement et de modération afin de contribuer à un environnement communautaire plus sûr.

Avant de publier le dépôt :

- Ne partagez aucun fichier contenant des clés privées ou des identifiants Firebase sensibles.
- Vérifiez les règles de sécurité de Cloud Firestore et Firebase Storage.
- N'intégrez pas de secrets directement dans le code source.
- Vérifiez que les autorisations d'accès aux données correspondent aux rôles des utilisateurs.

## 👥 Équipe

Projet réalisé par :

- Takwa Abdellaoui
- Eya Ben Jabber

## 📌 Contexte du projet

Projet académique réalisé dans le cadre de la formation en Développement des Systèmes d'Information (DSI).

---

*SafeNet — Un espace communautaire pour apprendre, échanger et interagir de manière plus responsable.*
