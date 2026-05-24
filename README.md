# NumberBook - Gestionnaire de Répertoire 
**Auteur :** Zaynab Bellafrikh (4IIR-G2)  
**Institution :** EMSI - École Marocaine des Sciences de l'Ingénieur

## Description
NumberBook est une application Android conçue pour faciliter la gestion et la sauvegarde de vos contacts. Elle permet de centraliser vos contacts locaux sur un serveur distant (Cloud) et d'effectuer des recherches globales au sein de votre base de données en ligne.

## Fonctionnalités principales
- Importation des contacts : Récupération sécurisée des noms et numéros de téléphone stockés localement sur l'appareil.
- Synchronisation Cloud : Sauvegarde groupée des contacts locaux vers une base de données MySQL via une API REST.
- Recherche en ligne : Moteur de recherche permettant de trouver des contacts sur le serveur par nom ou par numéro de téléphone.
- Interface Dynamique : Affichage fluide des résultats via un RecyclerView optimisé.

## Architecture et Technologies
Le projet suit les standards modernes du développement Android :
- Langage : Java
- Réseau : Retrofit 2 pour les appels API REST.
- Sérialisation : GSON pour la conversion des données JSON.
- UI Components : RecyclerView, Material Design Components, ConstraintLayout.
- Permissions : Gestion dynamique des autorisations Android (READ_CONTACTS).

## Structure du Projet
Le code source est organisé selon une architecture claire :
- data/model : Contient les entités de données (Contact, ApiResponse).
- data/remote : Gère la configuration réseau et les interfaces API (RetrofitClient, ContactApi).
- ui/contactlist : Regroupe la logique de présentation (MainActivity, ContactAdapter).

## Prérequis
- Android Studio Jellyfish ou version ultérieure.
- SDK Android 24 minimum (Android 7.0 Nougat).
- Un serveur local (WAMP/XAMPP) pour héberger l'API PHP et la base de données MySQL.

## Installation et Configuration
1. Clonage du projet :
   Importez le projet dans Android Studio.

2. Configuration du Serveur :
   Assurez-vous que vos scripts PHP sont accessibles. Par défaut, l'application pointe vers :
   http://10.0.2.2/numberbook-api/api/ (Adresse standard pour l'émulateur Android vers l'hôte local).

3. Dépendances :
   Le projet utilise Gradle pour la gestion des dépendances. Effectuez une synchronisation Gradle pour installer Retrofit et les autres bibliothèques nécessaires.

## Utilisation
1. Lancez l'application sur un terminal ou un émulateur.
2. Utilisez le bouton "Importer mes contacts" pour charger votre répertoire local.
3. Cliquez sur "Sauvegarder en ligne" pour synchroniser vos données avec le serveur.
4. Saisissez un mot-clé dans le champ de recherche pour interroger la base de données distante.



https://github.com/user-attachments/assets/eab950ec-5d40-4524-a867-2121355929bf

