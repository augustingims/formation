# Module Prérequis 04 — SQL

> **Durée estimée** : 3 heures | **SGBD utilisé** : PostgreSQL (compatible MySQL)

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Créer et modifier des tables avec des contraintes
- Insérer, modifier et supprimer des données
- Écrire des requêtes SELECT avec filtrage, tri et limitation
- Utiliser les jointures (INNER JOIN, LEFT JOIN)
- Grouper des données avec GROUP BY et HAVING
- Utiliser les fonctions d'agrégation (COUNT, SUM, AVG, MIN, MAX)

---

## 1. Introduction au Modèle Relationnel

Une base de données relationnelle organise les données en **tables** (comme des tableurs). Chaque table a des **colonnes** (attributs) et des **lignes** (enregistrements).

```
Table : utilisateurs
┌────┬──────────────┬───────────────────────┬──────────┐
│ id │ nom          │ email                 │ ville    │
├────┼──────────────┼───────────────────────┼──────────┤
│  1 │ Alice Dupont │ alice@exemple.com      │ Paris    │
│  2 │ Bob Martin   │ bob@exemple.com        │ Lyon     │
│  3 │ Claire Petit │ claire@exemple.com     │ Paris    │
└────┴──────────────┴───────────────────────┴──────────┘

Table : commandes
┌────┬───────────────┬─────────┬────────────┐
│ id │ utilisateur_id│ montant │ statut     │
├────┼───────────────┼─────────┼────────────┤
│  1 │             1 │   89.99 │ LIVREE     │
│  2 │             1 │  299.99 │ EN_ATTENTE │
│  3 │             2 │   49.99 │ LIVREE     │
└────┴───────────────┴─────────┴────────────┘
```

Les tables sont reliées entre elles par des **clés étrangères** (foreign keys). Ici, `commandes.utilisateur_id` fait référence à `utilisateurs.id`.

---

## 2. DDL — Créer et Modifier les Tables

DDL (Data Definition Language) : les commandes qui définissent la structure.

### CREATE TABLE

```sql
-- Créer une table simple
CREATE TABLE utilisateurs (
    id          SERIAL PRIMARY KEY,          -- Auto-incrémenté (PostgreSQL)
    -- ou : id BIGINT PRIMARY KEY AUTO_INCREMENT  (MySQL)
    nom         VARCHAR(100)  NOT NULL,
    email       VARCHAR(255)  NOT NULL UNIQUE,
    age         INT           CHECK (age >= 0 AND age <= 150),
    ville       VARCHAR(100)  DEFAULT 'Inconnue',
    actif       BOOLEAN       DEFAULT TRUE,
    created_at  TIMESTAMP     DEFAULT CURRENT_TIMESTAMP
);

-- Créer une table avec clé étrangère
CREATE TABLE commandes (
    id              SERIAL PRIMARY KEY,
    utilisateur_id  INT           NOT NULL,
    montant         DECIMAL(10,2) NOT NULL CHECK (montant > 0),
    statut          VARCHAR(50)   DEFAULT 'EN_ATTENTE',
    date_commande   TIMESTAMP     DEFAULT CURRENT_TIMESTAMP,

    -- Contrainte de clé étrangère
    CONSTRAINT fk_commandes_utilisateurs
        FOREIGN KEY (utilisateur_id)
        REFERENCES utilisateurs(id)
        ON DELETE CASCADE   -- Supprime les commandes si l'utilisateur est supprimé
        ON UPDATE CASCADE
);
```

### Les Types de Données Courants

| Type | Description | Exemple |
|------|-------------|---------|
| `INT` / `BIGINT` | Entier | `42`, `-10` |
| `DECIMAL(10,2)` | Nombre décimal précis | `89.99` |
| `VARCHAR(n)` | Chaîne de longueur variable | `'Alice'` |
| `TEXT` | Chaîne longue sans limite | Description |
| `BOOLEAN` | Vrai/Faux | `TRUE`, `FALSE` |
| `DATE` | Date uniquement | `'2026-04-27'` |
| `TIMESTAMP` | Date et heure | `'2026-04-27 14:30:00'` |
| `SERIAL` (PG) | Entier auto-incrémenté | 1, 2, 3... |

### Modifier une Table (ALTER TABLE)

```sql
-- Ajouter une colonne
ALTER TABLE utilisateurs ADD COLUMN telephone VARCHAR(20);

-- Supprimer une colonne
ALTER TABLE utilisateurs DROP COLUMN telephone;

-- Renommer une colonne
ALTER TABLE utilisateurs RENAME COLUMN nom TO nom_complet;

-- Modifier le type d'une colonne
ALTER TABLE utilisateurs ALTER COLUMN nom TYPE VARCHAR(200);

-- Ajouter une contrainte
ALTER TABLE utilisateurs ADD CONSTRAINT chk_age CHECK (age >= 18);

-- Supprimer une contrainte
ALTER TABLE utilisateurs DROP CONSTRAINT chk_age;

-- Ajouter un index (accélère les recherches)
CREATE INDEX idx_utilisateurs_email ON utilisateurs(email);
CREATE INDEX idx_commandes_utilisateur ON commandes(utilisateur_id);
```

### Supprimer une Table

```sql
-- Supprimer une table (et ses données)
DROP TABLE utilisateurs;

-- Supprimer seulement si elle existe (évite l'erreur)
DROP TABLE IF EXISTS utilisateurs;

-- Supprimer en cascade (et les tables qui en dépendent)
DROP TABLE utilisateurs CASCADE;

-- Vider une table sans la supprimer
TRUNCATE TABLE utilisateurs;
```

---

## 3. DML — Manipuler les Données

DML (Data Manipulation Language) : les commandes qui manipulent les données.

### INSERT

```sql
-- Insérer une seule ligne
INSERT INTO utilisateurs (nom, email, ville)
VALUES ('Alice Dupont', 'alice@exemple.com', 'Paris');

-- Insérer plusieurs lignes en une seule requête (plus performant)
INSERT INTO utilisateurs (nom, email, ville, age) VALUES
    ('Bob Martin',   'bob@exemple.com',   'Lyon',      32),
    ('Claire Petit', 'claire@exemple.com', 'Marseille', 28),
    ('David Leroy',  'david@exemple.com',  'Paris',     41),
    ('Emma Bernard', 'emma@exemple.com',   'Toulouse',  25);

-- Insérer et récupérer l'id généré (PostgreSQL)
INSERT INTO utilisateurs (nom, email) VALUES ('Félix', 'felix@exemple.com')
RETURNING id;
```

### UPDATE

```sql
-- Mettre à jour une ou plusieurs lignes
UPDATE utilisateurs
SET ville = 'Bordeaux'
WHERE id = 3;

-- Mettre à jour plusieurs colonnes
UPDATE utilisateurs
SET ville = 'Lyon', actif = FALSE
WHERE age > 40;

-- Mettre à jour avec une expression
UPDATE commandes
SET montant = montant * 1.10  -- Augmenter de 10%
WHERE statut = 'EN_ATTENTE';

-- ATTENTION : UPDATE sans WHERE modifie TOUTES les lignes !
-- Toujours tester avec SELECT avant UPDATE :
SELECT * FROM utilisateurs WHERE age > 40; -- Vérifier d'abord
UPDATE utilisateurs SET actif = FALSE WHERE age > 40; -- Puis modifier
```

### DELETE

```sql
-- Supprimer une ligne spécifique
DELETE FROM utilisateurs WHERE id = 5;

-- Supprimer selon une condition
DELETE FROM utilisateurs WHERE actif = FALSE;

-- ATTENTION : DELETE sans WHERE supprime TOUT !
DELETE FROM utilisateurs; -- DANGER : vide la table !

-- Bonne pratique : tester avec SELECT d'abord
SELECT COUNT(*) FROM utilisateurs WHERE actif = FALSE; -- Combien ?
DELETE FROM utilisateurs WHERE actif = FALSE;          -- Puis supprimer
```

---

## 4. SELECT — Lire les Données

### Requêtes de base

```sql
-- Sélectionner toutes les colonnes
SELECT * FROM utilisateurs;

-- Sélectionner des colonnes spécifiques
SELECT id, nom, email FROM utilisateurs;

-- Renommer les colonnes dans le résultat (alias)
SELECT
    nom   AS "Nom complet",
    email AS "Adresse email",
    ville AS "Ville de résidence"
FROM utilisateurs;

-- Supprimer les doublons
SELECT DISTINCT ville FROM utilisateurs;

-- Expressions calculées
SELECT
    nom,
    UPPER(nom) AS nom_majuscules,
    LENGTH(email) AS longueur_email,
    CURRENT_DATE AS aujourd_hui
FROM utilisateurs;
```

### Filtrer avec WHERE

```sql
-- Égalité / Inégalité
SELECT * FROM utilisateurs WHERE ville = 'Paris';
SELECT * FROM utilisateurs WHERE age <> 25;  -- différent de 25

-- Comparaisons numériques
SELECT * FROM utilisateurs WHERE age >= 30;
SELECT * FROM utilisateurs WHERE montant BETWEEN 50 AND 200;

-- Plusieurs valeurs possibles
SELECT * FROM utilisateurs WHERE ville IN ('Paris', 'Lyon', 'Marseille');
SELECT * FROM utilisateurs WHERE ville NOT IN ('Toulouse');

-- Valeurs nulles
SELECT * FROM utilisateurs WHERE age IS NULL;
SELECT * FROM utilisateurs WHERE telephone IS NOT NULL;

-- Recherche de texte avec LIKE
SELECT * FROM utilisateurs WHERE nom LIKE 'A%';     -- commence par A
SELECT * FROM utilisateurs WHERE nom LIKE '%martin%'; -- contient "martin"
SELECT * FROM utilisateurs WHERE email LIKE '%.com'; -- finit par .com
-- % = n'importe quels caractères, _ = exactement un caractère

-- Conditions combinées
SELECT * FROM utilisateurs
WHERE ville = 'Paris' AND age >= 18 AND actif = TRUE;

SELECT * FROM utilisateurs
WHERE ville = 'Paris' OR ville = 'Lyon';

SELECT * FROM utilisateurs
WHERE NOT (ville = 'Toulouse');
```

### Trier avec ORDER BY

```sql
-- Trier par ordre alphabétique croissant
SELECT * FROM utilisateurs ORDER BY nom ASC;

-- Trier par ordre décroissant
SELECT * FROM commandes ORDER BY montant DESC;

-- Trier sur plusieurs colonnes
SELECT * FROM utilisateurs ORDER BY ville ASC, nom ASC;

-- Trier avec un alias
SELECT nom, LENGTH(nom) AS longueur
FROM utilisateurs
ORDER BY longueur DESC;
```

### Limiter les résultats

```sql
-- Les 5 premières lignes
SELECT * FROM utilisateurs LIMIT 5;

-- Pagination : 10 lignes par page, page 3
-- OFFSET saute les N premières lignes
SELECT * FROM utilisateurs
ORDER BY id
LIMIT 10 OFFSET 20;  -- Saute les 20 premières, retourne les 10 suivantes

-- Calcul de l'OFFSET : (numéro_page - 1) * taille_page
-- Page 1 : OFFSET 0, Page 2 : OFFSET 10, Page 3 : OFFSET 20
```

---

## 5. Fonctions d'Agrégation

Les fonctions d'agrégation calculent une valeur à partir de **plusieurs lignes**.

```sql
-- COUNT : compter les lignes
SELECT COUNT(*) AS total_utilisateurs FROM utilisateurs;
SELECT COUNT(age) AS utilisateurs_avec_age FROM utilisateurs; -- ignore les NULL
SELECT COUNT(DISTINCT ville) AS nb_villes FROM utilisateurs;

-- SUM : somme
SELECT SUM(montant) AS total_commandes FROM commandes;

-- AVG : moyenne
SELECT AVG(montant) AS montant_moyen FROM commandes;
SELECT ROUND(AVG(age), 1) AS age_moyen FROM utilisateurs;

-- MIN / MAX
SELECT MIN(montant) AS plus_petite FROM commandes;
SELECT MAX(montant) AS plus_grande FROM commandes;

-- Combiner plusieurs agrégations
SELECT
    COUNT(*)              AS nb_commandes,
    SUM(montant)          AS total,
    ROUND(AVG(montant),2) AS moyenne,
    MIN(montant)          AS minimum,
    MAX(montant)          AS maximum
FROM commandes
WHERE statut = 'LIVREE';
```

---

## 6. GROUP BY et HAVING

`GROUP BY` regroupe les lignes ayant la même valeur dans une colonne.

```sql
-- Nombre d'utilisateurs par ville
SELECT
    ville,
    COUNT(*) AS nb_utilisateurs
FROM utilisateurs
GROUP BY ville
ORDER BY nb_utilisateurs DESC;

-- Chiffre d'affaires par statut de commande
SELECT
    statut,
    COUNT(*)              AS nb_commandes,
    SUM(montant)          AS total,
    ROUND(AVG(montant),2) AS montant_moyen
FROM commandes
GROUP BY statut;

-- HAVING : filtrer les GROUPES (pas les lignes individuelles)
-- WHERE filtre avant le groupement, HAVING filtre après
SELECT
    ville,
    COUNT(*) AS nb_utilisateurs
FROM utilisateurs
GROUP BY ville
HAVING COUNT(*) >= 2         -- Seulement les villes avec 2+ utilisateurs
ORDER BY nb_utilisateurs DESC;

-- Utilisateurs ayant commandé plus de 200€ au total
SELECT
    utilisateur_id,
    COUNT(*)     AS nb_commandes,
    SUM(montant) AS total_depense
FROM commandes
GROUP BY utilisateur_id
HAVING SUM(montant) > 200
ORDER BY total_depense DESC;
```

---

## 7. Les Jointures (JOIN)

Les jointures permettent de **combiner des données de plusieurs tables**.

### INNER JOIN — Correspondance dans les deux tables

Retourne uniquement les lignes qui ont une correspondance dans les **deux** tables.

```sql
-- Utilisateurs et leurs commandes
SELECT
    u.nom           AS client,
    u.email,
    c.id            AS commande_id,
    c.montant,
    c.statut
FROM utilisateurs u
INNER JOIN commandes c ON u.id = c.utilisateur_id;

-- Résultat : uniquement les utilisateurs QUI ONT des commandes
-- Alice apparaît si elle a des commandes, sinon elle n'apparaît pas
```

### LEFT JOIN — Toutes les lignes de la table gauche

Retourne **toutes les lignes** de la table de gauche, et les correspondances de droite (NULL si pas de correspondance).

```sql
-- Tous les utilisateurs, même sans commande
SELECT
    u.nom                           AS client,
    COUNT(c.id)                     AS nb_commandes,
    COALESCE(SUM(c.montant), 0)     AS total_depense
FROM utilisateurs u
LEFT JOIN commandes c ON u.id = c.utilisateur_id
GROUP BY u.id, u.nom
ORDER BY total_depense DESC;

-- Les utilisateurs SANS commande (NULL côté commandes)
SELECT u.nom
FROM utilisateurs u
LEFT JOIN commandes c ON u.id = c.utilisateur_id
WHERE c.id IS NULL;
```

### Jointures multiples

```sql
-- Schema plus complet
-- utilisateurs → commandes → lignes_commande → produits

SELECT
    u.nom           AS client,
    c.id            AS commande_id,
    p.nom           AS produit,
    lc.quantite,
    p.prix,
    ROUND(lc.quantite * p.prix, 2) AS sous_total
FROM utilisateurs u
INNER JOIN commandes       c  ON u.id = c.utilisateur_id
INNER JOIN lignes_commande lc ON c.id = lc.commande_id
INNER JOIN produits        p  ON p.id = lc.produit_id
WHERE c.statut = 'LIVREE'
ORDER BY u.nom, c.id;
```

---

## 8. Sous-requêtes

Une sous-requête est une requête imbriquée dans une autre requête.

```sql
-- Utilisateurs dont le montant de commande dépasse la moyenne
SELECT nom, email
FROM utilisateurs
WHERE id IN (
    SELECT utilisateur_id
    FROM commandes
    WHERE montant > (SELECT AVG(montant) FROM commandes)
);

-- Les 3 clients les plus dépensiers
SELECT nom, email
FROM utilisateurs
WHERE id IN (
    SELECT utilisateur_id
    FROM commandes
    GROUP BY utilisateur_id
    ORDER BY SUM(montant) DESC
    LIMIT 3
);
```

---

## 9. Fonctions Utiles

```sql
-- Fonctions de chaîne
SELECT UPPER('alice');          -- ALICE
SELECT LOWER('ALICE');          -- alice
SELECT LENGTH('Alice');         -- 5
SELECT TRIM('  Alice  ');       -- 'Alice'
SELECT SUBSTRING('Alice' FROM 1 FOR 3);  -- Ali
SELECT CONCAT(nom, ' - ', email) FROM utilisateurs;

-- Fonctions numériques
SELECT ROUND(3.14159, 2);       -- 3.14
SELECT CEIL(3.2);               -- 4
SELECT FLOOR(3.9);              -- 3
SELECT ABS(-42);                -- 42
SELECT MOD(10, 3);              -- 1

-- Fonctions de date
SELECT CURRENT_DATE;            -- 2026-04-27
SELECT CURRENT_TIMESTAMP;       -- 2026-04-27 14:30:00
SELECT EXTRACT(YEAR FROM created_at) FROM utilisateurs;
SELECT DATE_PART('month', created_at) FROM utilisateurs;
SELECT AGE(date_naissance) FROM utilisateurs;  -- Durée depuis la naissance

-- Valeur par défaut si NULL
SELECT COALESCE(telephone, 'Non renseigné') FROM utilisateurs;
SELECT COALESCE(SUM(montant), 0) FROM commandes WHERE statut = 'ANNULEE';

-- Condition dans le SELECT (CASE)
SELECT
    nom,
    CASE
        WHEN age < 18 THEN 'Mineur'
        WHEN age < 65 THEN 'Adulte'
        ELSE 'Senior'
    END AS tranche_age
FROM utilisateurs;
```

---

## Récapitulatif des Commandes

```sql
-- Structure de base d'une requête SELECT
SELECT colonne1, colonne2, fonction(colonne3) AS alias
FROM table_principale
INNER JOIN autre_table ON condition_jointure
WHERE condition_filtre
GROUP BY colonnes_de_regroupement
HAVING condition_sur_groupes
ORDER BY colonne ASC/DESC
LIMIT n OFFSET m;
```

| Clause | Rôle | S'exécute |
|--------|------|-----------|
| `FROM` | Table source | En 1er |
| `JOIN` | Jointure | En 2ème |
| `WHERE` | Filtre les lignes | En 3ème |
| `GROUP BY` | Regroupe | En 4ème |
| `HAVING` | Filtre les groupes | En 5ème |
| `SELECT` | Calcule les colonnes | En 6ème |
| `ORDER BY` | Trie | En 7ème |
| `LIMIT` | Limite | En dernier |

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
