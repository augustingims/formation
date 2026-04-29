# Exercices — SQL

> **Prérequis** : Avoir lu [cours.md](./cours.md)
> **Comment tester** : Utilisez PostgreSQL, MySQL, ou un outil en ligne comme [sqlfiddle.com](http://sqlfiddle.com)

---

## Données de départ

Exécutez ce script pour créer la base de données d'exercices :

```sql
-- Nettoyage
DROP TABLE IF EXISTS lignes_commande CASCADE;
DROP TABLE IF EXISTS commandes CASCADE;
DROP TABLE IF EXISTS produits CASCADE;
DROP TABLE IF EXISTS categories CASCADE;
DROP TABLE IF EXISTS utilisateurs CASCADE;

-- Table utilisateurs
CREATE TABLE utilisateurs (
    id         SERIAL PRIMARY KEY,
    nom        VARCHAR(100) NOT NULL,
    email      VARCHAR(255) NOT NULL UNIQUE,
    age        INT,
    ville      VARCHAR(100),
    actif      BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Table categories
CREATE TABLE categories (
    id      SERIAL PRIMARY KEY,
    libelle VARCHAR(100) NOT NULL
);

-- Table produits
CREATE TABLE produits (
    id           SERIAL PRIMARY KEY,
    nom          VARCHAR(200) NOT NULL,
    prix         DECIMAL(8,2) NOT NULL,
    stock        INT DEFAULT 0,
    categorie_id INT REFERENCES categories(id)
);

-- Table commandes
CREATE TABLE commandes (
    id              SERIAL PRIMARY KEY,
    utilisateur_id  INT NOT NULL REFERENCES utilisateurs(id),
    statut          VARCHAR(50) DEFAULT 'EN_ATTENTE',
    date_commande   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Table lignes_commande
CREATE TABLE lignes_commande (
    id          SERIAL PRIMARY KEY,
    commande_id INT NOT NULL REFERENCES commandes(id),
    produit_id  INT NOT NULL REFERENCES produits(id),
    quantite    INT NOT NULL CHECK (quantite > 0),
    prix_unitaire DECIMAL(8,2) NOT NULL
);

-- Données : utilisateurs
INSERT INTO utilisateurs (nom, email, age, ville) VALUES
    ('Alice Dupont',   'alice@exemple.com',   28, 'Paris'),
    ('Bob Martin',     'bob@exemple.com',     35, 'Lyon'),
    ('Claire Petit',   'claire@exemple.com',  22, 'Paris'),
    ('David Leroy',    'david@exemple.com',   41, 'Marseille'),
    ('Emma Bernard',   'emma@exemple.com',    31, 'Lyon'),
    ('Félix Roux',     'felix@exemple.com',   27, 'Paris'),
    ('Grace Simon',    'grace@exemple.com',   NULL, 'Toulouse'),
    ('Hugo Blanc',     'hugo@exemple.com',    29, 'Bordeaux');

-- Données : catégories
INSERT INTO categories (libelle) VALUES
    ('Informatique'), ('Livres'), ('Vêtements'), ('Mobilier');

-- Données : produits
INSERT INTO produits (nom, prix, stock, categorie_id) VALUES
    ('Clavier mécanique',    89.99,  15, 1),
    ('Souris ergonomique',   49.99,  30, 1),
    ('Écran 27 pouces',     299.99,   8, 1),
    ('Casque audio',         79.99,  12, 1),
    ('Clean Code',           35.00,  20, 2),
    ('Effective Java',       45.00,  12, 2),
    ('Design Patterns',      55.00,   6, 2),
    ('T-shirt développeur',  25.00,  50, 3),
    ('Hoodie Java',          45.00,  25, 3),
    ('Chaise de bureau',    299.99,   5, 4);

-- Données : commandes
INSERT INTO commandes (utilisateur_id, statut) VALUES
    (1, 'LIVREE'),
    (1, 'EN_ATTENTE'),
    (2, 'LIVREE'),
    (3, 'ANNULEE'),
    (4, 'LIVREE'),
    (5, 'LIVREE'),
    (1, 'LIVREE');

-- Données : lignes de commande
INSERT INTO lignes_commande (commande_id, produit_id, quantite, prix_unitaire) VALUES
    (1, 1, 1,  89.99),  -- Alice commande 1 clavier
    (1, 2, 2,  49.99),  -- Alice commande 2 souris
    (2, 3, 1, 299.99),  -- Alice commande 1 écran
    (3, 5, 1,  35.00),  -- Bob commande Clean Code
    (3, 6, 1,  45.00),  -- Bob commande Effective Java
    (5, 4, 1,  79.99),  -- David commande casque
    (5, 8, 3,  25.00),  -- David commande 3 t-shirts
    (6, 7, 1,  55.00),  -- Emma commande Design Patterns
    (6, 9, 1,  45.00),  -- Emma commande Hoodie
    (7, 10, 1, 299.99); -- Alice commande chaise
```

---

## Exercice 1 — Requêtes SELECT de base

Répondez aux questions suivantes avec des requêtes SQL :

**1.1** — Affichez le nom, l'email et la ville de tous les utilisateurs actifs, triés par nom alphabétiquement.

**1.2** — Affichez tous les produits dont le stock est inférieur à 10, triés par stock croissant.

**1.3** — Affichez les utilisateurs de Paris et Lyon, triés par ville puis par nom.

**1.4** — Affichez les produits dont le prix est entre 40€ et 100€, triés par prix décroissant.

**1.5** — Affichez les 3 produits les plus chers.

<details>
<summary>Solutions</summary>

```sql
-- 1.1
SELECT nom, email, ville FROM utilisateurs
WHERE actif = TRUE
ORDER BY nom ASC;

-- 1.2
SELECT nom, prix, stock FROM produits
WHERE stock < 10
ORDER BY stock ASC;

-- 1.3
SELECT nom, ville FROM utilisateurs
WHERE ville IN ('Paris', 'Lyon')
ORDER BY ville, nom;

-- 1.4
SELECT nom, prix FROM produits
WHERE prix BETWEEN 40 AND 100
ORDER BY prix DESC;

-- 1.5
SELECT nom, prix FROM produits
ORDER BY prix DESC
LIMIT 3;
```
</details>

---

## Exercice 2 — Agrégations et GROUP BY

**2.1** — Comptez le nombre d'utilisateurs par ville, triés du plus grand au plus petit.

**2.2** — Calculez le prix moyen, minimum et maximum par catégorie (utilisez une jointure avec la table `categories`).

**2.3** — Affichez uniquement les catégories qui ont au moins 3 produits.

**2.4** — Calculez la valeur totale du stock (prix × stock) par catégorie.

<details>
<summary>Solutions</summary>

```sql
-- 2.1
SELECT ville, COUNT(*) AS nb_utilisateurs
FROM utilisateurs
GROUP BY ville
ORDER BY nb_utilisateurs DESC;

-- 2.2
SELECT
    c.libelle            AS categorie,
    ROUND(AVG(p.prix),2) AS prix_moyen,
    MIN(p.prix)          AS prix_min,
    MAX(p.prix)          AS prix_max
FROM categories c
INNER JOIN produits p ON c.id = p.categorie_id
GROUP BY c.id, c.libelle
ORDER BY prix_moyen DESC;

-- 2.3
SELECT c.libelle, COUNT(p.id) AS nb_produits
FROM categories c
INNER JOIN produits p ON c.id = p.categorie_id
GROUP BY c.id, c.libelle
HAVING COUNT(p.id) >= 3;

-- 2.4
SELECT
    c.libelle,
    SUM(p.prix * p.stock) AS valeur_stock_totale
FROM categories c
INNER JOIN produits p ON c.id = p.categorie_id
GROUP BY c.id, c.libelle
ORDER BY valeur_stock_totale DESC;
```
</details>

---

## Exercice 3 — Jointures

**3.1** — Affichez le nom de chaque utilisateur avec le nombre de commandes qu'il a passées. Incluez les utilisateurs sans commandes (afficher 0 dans ce cas).

**3.2** — Affichez les commandes livrées avec : nom du client, date de commande, et la liste des produits (nom + quantité + prix unitaire).

**3.3** — Calculez le montant total de chaque commande livrée.

**3.4** — Affichez le chiffre d'affaires total par client (uniquement les commandes livrées), triés du plus grand au plus petit.

<details>
<summary>Solutions</summary>

```sql
-- 3.1
SELECT
    u.nom,
    COUNT(c.id) AS nb_commandes
FROM utilisateurs u
LEFT JOIN commandes c ON u.id = c.utilisateur_id
GROUP BY u.id, u.nom
ORDER BY nb_commandes DESC;

-- 3.2
SELECT
    u.nom           AS client,
    c.date_commande,
    p.nom           AS produit,
    lc.quantite,
    lc.prix_unitaire
FROM utilisateurs u
INNER JOIN commandes       c  ON u.id = c.utilisateur_id
INNER JOIN lignes_commande lc ON c.id = lc.commande_id
INNER JOIN produits        p  ON p.id = lc.produit_id
WHERE c.statut = 'LIVREE'
ORDER BY u.nom, c.id;

-- 3.3
SELECT
    c.id                                AS commande_id,
    u.nom                               AS client,
    c.statut,
    SUM(lc.quantite * lc.prix_unitaire) AS total
FROM commandes c
INNER JOIN utilisateurs    u  ON u.id = c.utilisateur_id
INNER JOIN lignes_commande lc ON c.id = lc.commande_id
WHERE c.statut = 'LIVREE'
GROUP BY c.id, u.nom, c.statut
ORDER BY total DESC;

-- 3.4
SELECT
    u.nom                                          AS client,
    COUNT(DISTINCT c.id)                           AS nb_commandes,
    SUM(lc.quantite * lc.prix_unitaire)            AS chiffre_affaires
FROM utilisateurs u
INNER JOIN commandes       c  ON u.id = c.utilisateur_id
INNER JOIN lignes_commande lc ON c.id = lc.commande_id
WHERE c.statut = 'LIVREE'
GROUP BY u.id, u.nom
ORDER BY chiffre_affaires DESC;
```
</details>

---

## Exercice 4 — INSERT, UPDATE, DELETE

**4.1** — Insérez un nouvel utilisateur : Sophie Moreau, sophie@exemple.com, 33 ans, Nantes.

**4.2** — Mettez à jour le stock du produit "Clavier mécanique" : réduire de 3 unités.

**4.3** — Désactivez (`actif = FALSE`) tous les utilisateurs qui n'ont passé aucune commande.

**4.4** — Supprimez les commandes annulées et leurs lignes de commande associées.

<details>
<summary>Solutions</summary>

```sql
-- 4.1
INSERT INTO utilisateurs (nom, email, age, ville)
VALUES ('Sophie Moreau', 'sophie@exemple.com', 33, 'Nantes');

-- 4.2
UPDATE produits
SET stock = stock - 3
WHERE nom = 'Clavier mécanique';

-- 4.3 (avec sous-requête)
UPDATE utilisateurs
SET actif = FALSE
WHERE id NOT IN (SELECT DISTINCT utilisateur_id FROM commandes);

-- 4.4 (l'ordre est important à cause des clés étrangères)
DELETE FROM lignes_commande
WHERE commande_id IN (SELECT id FROM commandes WHERE statut = 'ANNULEE');

DELETE FROM commandes WHERE statut = 'ANNULEE';
```
</details>

---

## Exercice 5 — Requête Complète (Rapport)

Créez un rapport de synthèse complet avec une seule requête qui affiche :
- La ville
- Le nombre de clients actifs dans cette ville
- Le nombre total de commandes livrées depuis cette ville
- Le chiffre d'affaires total (commandes livrées) des clients de cette ville
- Le montant moyen par commande
- Triés par chiffre d'affaires décroissant
- Uniquement les villes avec au moins 1 commande livrée

<details>
<summary>Solution</summary>

```sql
SELECT
    u.ville,
    COUNT(DISTINCT u.id)                             AS nb_clients_actifs,
    COUNT(DISTINCT c.id)                             AS nb_commandes_livrees,
    SUM(lc.quantite * lc.prix_unitaire)              AS ca_total,
    ROUND(AVG(sous_commande.total_commande), 2)      AS montant_moyen
FROM utilisateurs u
INNER JOIN commandes c ON u.id = c.utilisateur_id AND c.statut = 'LIVREE'
INNER JOIN lignes_commande lc ON c.id = lc.commande_id
INNER JOIN (
    SELECT commande_id, SUM(quantite * prix_unitaire) AS total_commande
    FROM lignes_commande
    GROUP BY commande_id
) AS sous_commande ON sous_commande.commande_id = c.id
WHERE u.actif = TRUE
GROUP BY u.ville
HAVING COUNT(DISTINCT c.id) >= 1
ORDER BY ca_total DESC;
```
</details>
