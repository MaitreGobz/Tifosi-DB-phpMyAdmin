# README — Projet BDD **Tifosi**

**Tifosi-DB-phpMyAdmin** est un petit projet pédagogique de base de données réalisé avec **MySQL 8** et **phpMyAdmin**.

Ce dépôt contient **3 scripts SQL** :

- **`tifosi.sql`** — crée la **base**, les **tables** et **l’utilisateur** `tifosi@localhost` (avec ses droits).
- **`tifosi_data_test.sql`** — insère les **données de test**.
- **`tifosi_backup.sql`** — **sauvegarde complète** (structure + données) et crée aussi l’**utilisateur**.

## Prérequis

- **MySQL 8.x** (InnoDB, `utf8mb4` recommandé)
- Accès **phpMyAdmin** _ou_ ligne de commande `mysql`
- Un compte avec droits suffisants pour créer/écrire dans la base (ex. `root` ou un utilisateur avec `CREATE`, `INSERT`, etc.)

## Installation rapide (phpMyAdmin)

1.  **Importer le schéma**  
    Page d’accueil → **Importer** → choisir **`tifosi.sql`** → **Exécuter**.
2.  **Charger les données de test**  
    Sélectionner la base **`tifosi`** → **Importer** → **`tifosi_data_test.sql`** → **Exécuter**.
3.  **(Option) Restaurer depuis le backup**  
    Page d’accueil → **Importer** → **`tifosi_backup.sql`** → **Exécuter**.
