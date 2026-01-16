# 📱 Mini application de gestion de contact Téléphonique

Une application Android de gestion de contacts développée avec **Jetpack Compose** et **Kotlin**.

![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)

## 🚀 Fonctionnalités

-  **Gestion complète** des contacts (CRUD)
-  **Recherche** par nom, prénom, téléphone, email
-  **Stockage persistant** des données
-  **Interface moderne** avec Material Design 3
-  **Navigation fluide** entre écrans

## 📸 Aperçu

*(Capture d'ecran momentanement indisponible)*

## 🛠️ Installation

1. **Clonez le projet** :
```bash
git clone https://github.com/sorel-stack/Application_gestion_contact_minimal.git
```
2. **Ouvrez dans Android Studio**

3. **Configurez l'émulateur ou un appareil physique**

Compilez et exécutez

## Structures du projet
```
app/src/main/java/com/example/minicarnettelephonique/
├── MainActivity.kt
├── screens/                 # Écrans de l'application
│   ├── ContactListScreen.kt
│   └── AddEditContactScreen.kt
├── navigation/              # Gestion de la navigation
│   └── NavGraph.kt
├── viewmodel/               # Logique métier
│   └── ContactViewModel.kt
├── data/                    # Accès aux données
│   └── ContactsRepository.kt
├── model/                   # Modèles de données
│   └── Contact.kt
└── components/              # Composants réutilisables
    └── DeleteConfirmationDialog.kt
```

## 🏗️ Architecture

L'application utilise l'architecture MVVM (Model-View-ViewModel) :

**Model :** Données et accès (Repository + DataStore)

**View :** Interface utilisateur (Jetpack Compose)

**ViewModel :** Logique métier et gestion d'état

## 💻 Technologies utilisées

**Kotlin** - Langage principal

**Jetpack Compose** - Interface utilisateur

**Navigation Compose**- Navigation entre écrans

**ViewModel** - Gestion du cycle de vie

**DataStore** - Persistance des données

**Coroutines** - Programmation asynchrone

**Material Design 3** - Design système

## 🤝 Contribution

Toutes contributions sont les bienvenues !

Fork le projet

Créez une branche (git checkout -b feature/AmazingFeature)

Commitez vos changements (git commit -m 'Add AmazingFeature')

Poussez la branche (git push origin feature/AmazingFeature)

Ouvrez une Pull Request

## 📄 Licence
Distribué sous licence MIT. Voir LICENSE pour plus d'informations.

## 👤 Auteurs

GitHub: @patrick-thadeus01 , @debutanteCarelle , @sorel-stack , @manuelladjuikom-create 

⭐ N'oubliez pas de mettre une étoile si vous aimez ce projet !

