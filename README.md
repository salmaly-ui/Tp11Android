# Localisation App - Android

## Description

**Localisation App** est une application Android permettant de récupérer la latitude et la longitude du téléphone en temps réel et d'envoyer ces données à un serveur PHP pour stockage dans une base de données MySQL/MariaDB.  
Elle affiche également le statut de l'envoi.

---

## Fonctionnalités

- Récupération des coordonnées GPS en temps réel
- Affichage de la latitude et de la longitude
- Envoi automatique des coordonnées au serveur
- Affichage du statut d'envoi
- Permissions gérées pour Android 6.0+ (`ACCESS_FINE_LOCATION` et `ACCESS_COARSE_LOCATION`)
- Design simple et moderne avec Material Style

---

## Prérequis

- Android Studio 2022 ou supérieur
- Android SDK minimum API 21 (Lollipop)
- Émulateur ou appareil Android avec GPS
- Serveur local (XAMPP, WAMP) pour PHP et MySQL/MariaDB
- Connexion Wi-Fi entre l'appareil et le serveur

---

## Installation

### 1. Cloner le projet

```bash
git clone <URL_DE_VOTRE_PROJET>
```

### 2. Ouvrir dans Android Studio

- Fichier → Ouvrir → Sélectionner le dossier du projet

### 3. Vérifier les permissions

`AndroidManifest.xml` doit contenir :

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

### 4. Vérifier l'URL du serveur

Dans `MainActivity.java`, modifier :

```java
private String insertUrl = "http://<IP_DE_VOTRE_PC>/localisation/createPosition.php";
```

> `<IP_DE_VOTRE_PC>` = IP locale de votre PC sur le réseau Wi-Fi

### 5. Créer la base de données et la table

```sql
CREATE DATABASE localisation;

USE localisation;

CREATE TABLE position (
    id INT AUTO_INCREMENT PRIMARY KEY,
    latitude DOUBLE NOT NULL,
    longitude DOUBLE NOT NULL,
    date_position DATETIME NOT NULL,
    imei VARCHAR(50) NOT NULL
);
```

### 6. Lancer le serveur PHP

- XAMPP/WAMP → démarrer Apache + MySQL

### 7. Exécuter l'application

- Appareil ou émulateur connecté au même réseau Wi-Fi
- Lancer `MainActivity`
- Accepter les permissions de localisation

---

## Structure du projet

```
projet-localisation/
│
├── app/src/main/java/projet/fst/ma/localisationapp/
│   └── MainActivity.java
│
├── app/src/main/res/layout/
│   └── activity_main.xml
│
├── app/src/main/AndroidManifest.xml
│
└── server/
    ├── createPosition.php
    └── PositionService.php
```

---

## Fonctionnement

1. L'app récupère automatiquement les coordonnées GPS toutes les **10 secondes** ou tous les **10 mètres**.
2. Les coordonnées sont affichées dans l'interface (`tvLatitude`, `tvLongitude`).
3. Les données sont envoyées via **POST HTTP** à `createPosition.php`.
4. Le serveur enregistre les données dans la table `position`.
5. Le statut d'envoi s'affiche (`Envoyé ✔` ou `Erreur`).

---
## Demonstration video



https://github.com/user-attachments/assets/70395dbd-d7f7-4454-996d-9a3567cacb39


## Dépendances

- **Volley** — requêtes HTTP
- **AndroidX AppCompat** — compatibilité ascendante
- **Material Components** — style et UI moderne

---

## Notes

- Assurez-vous que l'appareil Android et le serveur PHP sont sur le **même réseau Wi-Fi**.
- Vérifiez les **permissions de localisation** sur l'appareil (Paramètres → Applications).
- Vérifiez l'**IP et le port Apache** dans la variable `insertUrl`.

---

## 👤 Auteur

- **Étudiant :** SALMA LAOUY
- **Filiere :** 3ème année CLE informatique ENS MARRAKECH 
- **Date :** 2025/2026
