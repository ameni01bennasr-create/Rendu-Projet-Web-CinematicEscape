# 🎬 The Cinematic Escape - Projet E-Commerce Laravel

## 📌 Présentation
Ce projet est réalisé dans le cadre du module **Programmation Web 2 (DS2)** à l'ESSECT Montfleury. 
Il s'agit d'une plateforme de vente de services cinématographiques personnalisés, transformant les souvenirs et objectifs des utilisateurs en récits visuels immersifs (esthétique Anime/Studio Ghibli).

## 🛠️ Stack Technique
- **Framework :** Laravel 10/11
- **Base de données :** MySQL (XAMPP/WAMP)
- **Frontend :** Blade & Tailwind CSS / Bootstrap
- **Architecture :** MVC (Model-View-Controller)

## 📋 Fonctionnalités implémentées (Cahier des charges)
- [x] **Authentification complète** (Middleware, Sessions, Profil).
- [x] **Catalogue dynamique** : Recherche et filtrage par styles cinématographiques.
- [x] **Gestion du Panier** : Ajout et modification de services personnalisés.
- [x] **Commandes** : Tunnel d'achat et historique des expériences commandées.
- [x] **Évaluations** : Système de feedback sur les créations.

## 🚀 Installation
1. `git clone [URL_DU_DEPOT]`
2. `composer install`
3. `cp .env.example .env` (Configuration de la DB)
4. `php artisan key:generate`
5. `php artisan migrate --seed`
