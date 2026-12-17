# Online Store

## 1. Présentation du projet

Online Store est une application web développée avec Java et Spring Boot. Elle permet de gérer les produits d'un magasin en ligne à travers une interface simple et facile à utiliser.

L'application permet d'effectuer les opérations CRUD : Create, Read, Update et Delete.

## 2. Objectifs du projet

- Afficher la liste des produits.
- Ajouter de nouveaux produits.
- Modifier les informations des produits.
- Supprimer des produits.
- Valider les données saisies dans les formulaires.

## 3. Technologies utilisées

- **Java** : langage de programmation.
- **Spring Boot** : framework pour le développement de l'application web.
- **Thymeleaf** : moteur de templates pour les pages HTML.
- **HTML** : structure des pages web.
- **CSS** : mise en forme et design.
- **Maven** : gestion des dépendances du projet.

## 4. Fonctionnalités principales

### Create – Ajouter un produit
Permet d'ajouter un produit avec son code, son nom, son prix, sa quantité et son image.

### Read – Afficher les produits
Permet de consulter la liste des produits disponibles.

### Update – Modifier un produit
Permet de modifier les informations d'un produit existant.

### Delete – Supprimer un produit
Permet de supprimer un produit de la liste.

## 5. Structure du projet

```text
onlinestore/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/onlinestore/
│       │       ├── models/
│       │       ├── controllers/
│       │       └── OnlinestoreApplication.java
│       └── resources/
│           ├── templates/
│           ├── static/
│           │   ├── css/
│           │   └── images/
│           └── application.properties
├── pom.xml
└── README.md
```

## 6. Installation et exécution

1. Télécharger ou cloner le projet.
2. Ouvrir le projet dans IntelliJ IDEA ou Eclipse.
3. Attendre le chargement des dépendances Maven.
4. Exécuter la classe `OnlinestoreApplication.java`.
5. Ouvrir le navigateur et accéder à :

```text
http://localhost:8080
```

## 7. Stockage des données

Les produits sont stockés dans une liste `ArrayList` en mémoire. Aucune base de données n'est utilisée dans cette version du projet.

## 8. Auteur

**Projet :** Online Store  
**Technologie principale :** Java / Spring Boot

---
