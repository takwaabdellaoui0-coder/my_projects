# BlueGuard 🌊

**BlueGuard** est une application Android dédiée aux plages tunisiennes. Elle permet de consulter les conditions maritimes, d'explorer les plages par gouvernorat et de suivre les informations utiles avant une sortie à la mer.

## Fonctionnalités

- Consultation d'un catalogue de plages tunisiennes classées par gouvernorat.
- Affichage des détails d'une plage et des conditions maritimes.
- Consultation des données de vagues, de vent et de température de la mer.
- Évaluation indicative des conditions de mer à l'aide d'un indice visuel.
- Authentification des utilisateurs avec Firebase Authentication.
- Signalement citoyen de situations observées sur les plages.
- Assistant conversationnel basé sur Google Gemini.
- Stockage local et mise en cache des données avec Room.

## Technologies utilisées

- **Langage :** Kotlin
- **Interface :** Jetpack Compose, Material 3
- **Architecture :** séparation Data / Domain / UI, MVVM
- **Injection de dépendances :** Hilt
- **Base de données locale :** Room
- **Backend et authentification :** Firebase Authentication, Cloud Firestore
- **API météo marine :** Open-Meteo Marine et Forecast APIs
- **IA :** Google Gemini
- **Réseau :** Retrofit

## Architecture

Le projet adopte une organisation en couches :

- `data/` : sources de données locales et distantes, DTO et repositories.
- `domain/` : modèles métier, logique d'évaluation et use cases.
- `ui/` : écrans Jetpack Compose, ViewModels et états d'interface.
- `di/` : configuration de l'injection de dépendances avec Hilt.

## Prérequis

- Android Studio
- JDK compatible avec la configuration Gradle du projet
- Android SDK 35
- Un appareil ou émulateur Android avec Android 7.0 (API 24) ou supérieur
- Un projet Firebase configuré pour Android
- Une clé Google Gemini pour activer les fonctionnalités IA connectées

## Installation

1. Clonez le dépôt :

   ```bash
   git clone <URL_DU_DEPOT>
   ```

2. Ouvrez le projet `BlueGuard` dans Android Studio.
3. Configurez Firebase en ajoutant votre propre fichier `google-services.json` dans le dossier `app/`.
4. Créez ou complétez le fichier `local.properties` à la racine du projet avec vos paramètres locaux :

   ```properties
   sdk.dir=<CHEMIN_VERS_ANDROID_SDK>
   GEMINI_API_KEY=<VOTRE_CLE_GEMINI>
   GEMINI_MODEL=gemini-3.5-flash-lite
   ```

5. Synchronisez Gradle, puis lancez l'application depuis Android Studio.

Sous Windows, vous pouvez également compiler l'application avec :

```bash
gradlew.bat assembleDebug
```

Sous macOS ou Linux :

```bash
./gradlew assembleDebug
```

## Sources et limites des données

- Les conditions maritimes et météorologiques proviennent des services Open-Meteo.
- Le catalogue intégré représente une sélection de plages et ne constitue pas un inventaire officiel exhaustif.
- Les coordonnées et l'indice de conditions de mer sont indicatifs et doivent être interprétés avec prudence.
- Les données météorologiques ne permettent pas de confirmer à elles seules la qualité de l'eau, la présence de méduses ou l'état des équipements.
- Les signalements et les analyses IA sont des informations complémentaires, et non une garantie de sécurité pour la baignade.

## Configuration Firebase et clés API

Consultez `FIREBASE_SETUP.md` pour les étapes de configuration Firebase et des règles Firestore.

**Important :** ne publiez jamais `local.properties`, `google-services.json`, des clés API ou des identifiants Firebase privés dans un dépôt public. Utilisez vos propres identifiants et vérifiez le `.gitignore` avant le premier push.

## Statut

Projet Android en développement.

## Auteur

Développé dans le cadre d'un projet académique.
