# 🥦 LivraGo

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/namousaymane/Livrago)
![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?logo=django&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-DB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

> **[🇫🇷 Version Française ci-dessous](#-version-française)**

**LivraGo** is a comprehensive e-delivery platform developed as a Projet de Fin d'Année (PFA). It connects customers, delivery partners, and administrators through a robust web interface. The solution features real-time order processing, smart geolocation, and a dedicated dashboard for logistics management.

## 🚀 Key Features

### 🛒 Customer Interface
* **Dynamic Catalog:** Browse products by categories (Fruits, Bakery, etc.) with filtering.
* **Smart Checkout:** Address geolocation via **Google Maps API** and delivery slot scheduling.
* **Order Tracking:** Real-time status updates (Preparation -> Shipping -> Delivered).
* **Profile Management:** Edit personal info and view order history.

### 🛵 Delivery Partner Portal
* **Dashboard:** View earnings and delivery stats.
* **Mission Control:** Accept or decline delivery requests in real-time.
* **Navigation:** Integrated map for delivery routes.

### 🛡️ Admin Dashboard
* **Global Overview:** KPI cards for Total Orders, Revenue, and Active Deliveries.
* **CRUD Operations:** Full management of Products, Users, and Orders.
* **Logistics:** Assign orders to specific drivers manually if needed.

## 🛠 Tech Stack

* **Backend:** Django 6.0 (Python).
* **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript (AJAX).
* **Database:** MySQL.
* **APIs:** Google Maps (Javascript API, Places, Geocoding).

## 📦 Installation

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/namousaymane/Livrago.git](https://github.com/namousaymane/Livrago.git)
    cd livrago
    ```

2.  **Setup Virtual Environment**
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Database Configuration**
    Ensure MySQL is running. Update the `DATABASES` section in `settings.py` with your MySQL credentials, or use the default SQLite for quick testing.

5.  **Environment Variables**
    Create a `.env` file at the root:
    ```env
    DEBUG=True
    SECRET_KEY=your_secret_key
    GOOGLE_MAPS_API_KEY=your_google_cloud_api_key
    DB_NAME=livrago_db
    DB_USER=root
    DB_PASSWORD=your_password
    ```

6.  **Run the Project**
    ```bash
    python manage.py migrate
    python manage.py runserver
    ```

---

<a name="-version-française"></a>
# 🇫🇷 Version Française

**LivraGo** est une plateforme complète de e-livraison réalisée dans le cadre d'un Projet de Fin d'Année (PFA). Elle connecte clients, livreurs et administrateurs via une interface web performante. La solution intègre le traitement des commandes en temps réel, la géolocalisation intelligente et un tableau de bord dédié à la logistique.

## 🚀 Fonctionnalités Clés

### 🛒 Espace Client
* **Catalogue Dynamique :** Navigation par catégories (Fruits, Boulangerie, etc.) avec filtrage.
* **Checkout Intelligent :** Géolocalisation de l'adresse via **Google Maps API** et choix du créneau horaire de livraison.
* **Suivi de Commande :** Mises à jour en temps réel (En préparation -> En livraison -> Livré).
* **Gestion de Profil :** Modification des informations et historique des commandes.

### 🛵 Espace Livreur
* **Tableau de Bord :** Visualisation des gains et statistiques de livraison.
* **Gestion des Missions :** Accepter ou décliner les propositions de livraison en temps réel.
* **Navigation :** Carte intégrée pour les itinéraires.

### 🛡️ Espace Administrateur
* **Vue Globale :** Indicateurs clés (KPI) pour les Commandes Totales, Revenus et Livraisons en cours.
* **Opérations CRUD :** Gestion complète des Produits, Utilisateurs et Commandes.
* **Logistique :** Attribution manuelle des commandes aux livreurs si nécessaire.

## 🛠 Stack Technique

* **Backend :** Django 6.0 (Python).
* **Frontend :** HTML5, CSS3, Bootstrap 5, JavaScript (AJAX).
* **Base de Données :** MySQL.
* **APIs :** Google Maps (Javascript API, Places, Geocoding).

## 📦 Installation

1.  **Cloner le dépôt**
    ```bash
    git clone [https://github.com/namousaymane/Livrago.git](https://github.com/namousaymane/Livrago.git)
    cd livrago
    ```

2.  **Configurer l'environnement**
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  **Installer les dépendances**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configuration Base de Données**
    Assurez-vous que MySQL est lancé. Mettez à jour la section `DATABASES` dans `settings.py` avec vos identifiants, ou utilisez SQLite par défaut pour tester rapidement.

5.  **Variables d'environnement**
    Créez un fichier `.env` à la racine :
    ```env
    DEBUG=True
    SECRET_KEY=votre_secret_key
    GOOGLE_MAPS_API_KEY=votre_cle_api_google
    DB_NAME=livrago_db
    DB_USER=root
    DB_PASSWORD=votre_mot_de_passe
    ```

6.  **Lancer le projet**
    ```bash
    python manage.py migrate
    python manage.py runserver
    ```
