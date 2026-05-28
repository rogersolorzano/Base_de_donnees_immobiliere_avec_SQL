# Base de données immobilière avec SQL

## Description
Ce projet consiste à concevoir, créer et exploiter une base de données relationnelle spécifique au secteur immobilier. Il s’agit d’organiser les données, stocker les informations pertinentes et interroger la base pour extraire des insights utiles.

## Objectifs
Modéliser les données immobilières (biens, clients, transactions, etc.) via un schéma relationnel.
Créer les tables et les contraintes dans un SGBD SQL.
Effectuer des requêtes pour répondre à des cas pratiques métiers : recherche de biens, suivi des ventes, statistiques.
Utiliser SQL pour manipuler, interroger et mettre à jour les données efficacement.

## Instructions pour reproduire la base
Importer le script SQL de création de la base (create_database.sql) dans votre SGBD (MySQL, PostgreSQL, etc.).
Exécuter les scripts d’insertion des données (insert_data.sql).
Lancer les requêtes d’exemple fournies dans le dossier /queries pour tester la base.
Adapter ou étendre les requêtes selon votre besoin.

## Outils utilisés
SGBD relationnel au choix : MySQL, PostgreSQL, SQLite…
Outil client SQL (MySQL Workbench, PgAdmin, DBeaver).
Script SQL (.sql) pour la création, insertion et interrogation.

## Résultats techniques
Schéma complet de la base de données immobilière avec tables, clés primaires et étrangères.
Scripts SQL fonctionnels pour la mise en place et la manipulation des données.
Requêtes démontrant la capacité à extraire des informations pertinentes (ex. biens disponibles, historique des ventes).
Documentation expliquant la logique de la modélisation et des requêtes.

## Exemples SQL
### Exemple de création de table
```sql
-- Création de la table des biens immobiliers
CREATE TABLE biens (
    id_bien INT PRIMARY KEY,
    adresse VARCHAR(255) NOT NULL,
    surface INT,
    prix DECIMAL(12,2),
    type_bien VARCHAR(50),
    statut VARCHAR(20) -- Ex : 'disponible', 'vendu'
);
Exemple 
```
### Exemple de requête SQL
```sql
-- Sélectionner les biens disponibles avec une surface supérieure à 50 m² triés par prix croissant
SELECT 
    adresse, surface, prix, type_bien
FROM 
    biens
WHERE 
    statut = 'disponible' AND surface > 50
ORDER BY 
    prix ASC;
```
### Explications :

La table biens stocke les informations essentielles sur chaque bien : adresse, surface, prix, type et statut.
La requête filtre les biens disponibles avec une surface supérieure à 50 m².
Les résultats sont ordonnés du bien le moins cher au plus cher, facilitant ainsi la recherche pour un acheteur potentiel.
Cet exemple montre la simplicité mais aussi la puissance du langage SQL pour gérer et interroger une base immobilière.    
