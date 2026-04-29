# Module Prérequis 02 — HTML / CSS

> **Durée estimée** : 3 heures | **Niveau** : Débutant

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Structurer une page web avec les balises HTML5 sémantiques
- Créer des formulaires et des tableaux
- Appliquer des styles CSS avec différents types de sélecteurs
- Comprendre le modèle de boîte (box model)
- Créer des mises en page avec Flexbox
- Rendre une page responsive avec les media queries

---

## 1. Structure d'une Page HTML5

HTML (HyperText Markup Language) est le squelette de toute page web. Chaque élément est décrit par des **balises** ouvrantes `<balise>` et fermantes `</balise>`.

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <!-- Métadonnées : pas visibles dans la page -->
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Description de la page pour les moteurs de recherche">
  <title>Titre affiché dans l'onglet du navigateur</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <!-- Contenu visible de la page -->
  <h1>Mon titre principal</h1>
  <p>Un paragraphe de texte.</p>

  <script src="app.js"></script>
</body>
</html>
```

---

## 2. Les Balises Essentielles

### Balises de texte

```html
<!-- Titres (h1 = plus important, h6 = moins important) -->
<h1>Titre de niveau 1</h1>
<h2>Titre de niveau 2</h2>
<h3>Titre de niveau 3</h3>

<!-- Paragraphe -->
<p>Un paragraphe de texte. Le navigateur gère les retours à la ligne.</p>

<!-- Mise en forme du texte -->
<strong>Texte en gras (importance sémantique)</strong>
<em>Texte en italique (emphase)</em>
<span class="highlight">Texte inline sans sémantique particulière</span>

<!-- Retour à la ligne forcé -->
Ligne 1<br>Ligne 2

<!-- Ligne horizontale -->
<hr>

<!-- Lien hypertexte -->
<a href="https://www.exemple.com">Texte du lien</a>
<a href="autre-page.html">Lien interne</a>
<a href="#section-contact">Lien vers une ancre</a>
<a href="mailto:contact@exemple.com">Envoyer un email</a>

<!-- Image -->
<img src="photo.jpg" alt="Description de l'image" width="300">
```

### Balises de structure sémantique

Les balises sémantiques donnent du **sens** à la structure, facilitant l'accessibilité et le référencement.

```html
<body>
  <!-- En-tête de la page -->
  <header>
    <nav>
      <ul>
        <li><a href="#accueil">Accueil</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Contenu principal (unique par page) -->
  <main>
    <!-- Section thématique -->
    <section id="accueil">
      <h1>Bienvenue</h1>

      <!-- Article : contenu autonome (article de blog, produit...) -->
      <article>
        <h2>Mon premier article</h2>
        <p>Contenu de l'article...</p>
      </article>
    </section>

    <!-- Contenu latéral (barre latérale) -->
    <aside>
      <h3>Articles récents</h3>
    </aside>
  </main>

  <!-- Pied de page -->
  <footer>
    <p>&copy; 2026 Mon Site</p>
  </footer>
</body>
```

### Listes

```html
<!-- Liste non ordonnée (à puces) -->
<ul>
  <li>Pomme</li>
  <li>Banane</li>
  <li>Cerise</li>
</ul>

<!-- Liste ordonnée (numérotée) -->
<ol>
  <li>Première étape</li>
  <li>Deuxième étape</li>
  <li>Troisième étape</li>
</ol>

<!-- Liste de définitions -->
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language — Structure des pages web</dd>
  <dt>CSS</dt>
  <dd>Cascading Style Sheets — Mise en forme des pages web</dd>
</dl>
```

---

## 3. Les Formulaires

Les formulaires permettent de collecter des données utilisateur.

```html
<form id="formulaireContact" action="/envoyer" method="POST">

  <!-- Champ texte -->
  <label for="nom">Nom complet :</label>
  <input type="text" id="nom" name="nom" placeholder="ex : Alice Dupont" required>

  <!-- Champ email -->
  <label for="email">Email :</label>
  <input type="email" id="email" name="email" required>

  <!-- Champ mot de passe -->
  <label for="mdp">Mot de passe :</label>
  <input type="password" id="mdp" name="mdp" minlength="8" required>

  <!-- Champ numérique -->
  <label for="age">Âge :</label>
  <input type="number" id="age" name="age" min="18" max="99">

  <!-- Champ date -->
  <label for="naissance">Date de naissance :</label>
  <input type="date" id="naissance" name="naissance">

  <!-- Champ téléphone -->
  <label for="tel">Téléphone :</label>
  <input type="tel" id="tel" name="tel" pattern="[0-9]{10}">

  <!-- Zone de texte multi-lignes -->
  <label for="message">Message :</label>
  <textarea id="message" name="message" rows="5" placeholder="Votre message..."></textarea>

  <!-- Liste déroulante -->
  <label for="pays">Pays :</label>
  <select id="pays" name="pays">
    <option value="">-- Choisissez --</option>
    <option value="fr">France</option>
    <option value="be">Belgique</option>
    <option value="ch">Suisse</option>
  </select>

  <!-- Cases à cocher -->
  <fieldset>
    <legend>Centres d'intérêt :</legend>
    <label><input type="checkbox" name="interets" value="sport"> Sport</label>
    <label><input type="checkbox" name="interets" value="musique"> Musique</label>
    <label><input type="checkbox" name="interets" value="voyage"> Voyage</label>
  </fieldset>

  <!-- Boutons radio -->
  <fieldset>
    <legend>Genre :</legend>
    <label><input type="radio" name="genre" value="h"> Homme</label>
    <label><input type="radio" name="genre" value="f"> Femme</label>
    <label><input type="radio" name="genre" value="a"> Autre</label>
  </fieldset>

  <!-- Boutons -->
  <button type="submit">Envoyer</button>
  <button type="reset">Réinitialiser</button>
  <button type="button" onclick="annuler()">Annuler</button>

</form>
```

---

## 4. Les Tableaux HTML

```html
<table>
  <thead>
    <tr>
      <th>Nom</th>
      <th>Prénom</th>
      <th>Email</th>
      <th>Rôle</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Dupont</td>
      <td>Alice</td>
      <td>alice@exemple.com</td>
      <td>Admin</td>
    </tr>
    <tr>
      <td>Martin</td>
      <td>Bob</td>
      <td>bob@exemple.com</td>
      <td>Utilisateur</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="4">Total : 2 utilisateurs</td>
    </tr>
  </tfoot>
</table>
```

---

## 5. Introduction au CSS

CSS (Cascading Style Sheets) contrôle l'**apparence visuelle** des éléments HTML.

### Manières d'appliquer du CSS

```html
<!-- 1. Fichier externe (recommandé) -->
<link rel="stylesheet" href="styles.css">

<!-- 2. Style interne (dans le <head>) -->
<style>
  p { color: blue; }
</style>

<!-- 3. Style inline (à éviter — difficile à maintenir) -->
<p style="color: red; font-size: 16px;">Texte rouge</p>
```

### Syntaxe CSS

```css
/* Sélecteur { propriété: valeur; } */
h1 {
  color: #333333;
  font-size: 32px;
  font-weight: bold;
  text-align: center;
}
```

---

## 6. Les Sélecteurs CSS

```css
/* Sélecteur de balise — cible tous les éléments de ce type */
p { color: #666; }
h1 { font-size: 2rem; }

/* Sélecteur de classe — cible les éléments avec class="..." */
.carte { background: white; border-radius: 8px; }
.texte-rouge { color: red; }

/* Sélecteur d'identifiant — cible l'élément avec id="..." (unique) */
#menu-principal { position: fixed; top: 0; }

/* Sélecteur descendant — cible les <a> dans un <nav> */
nav a { text-decoration: none; }

/* Sélecteur enfant direct */
ul > li { list-style: none; }

/* Pseudo-classes — états dynamiques */
a:hover { color: blue; text-decoration: underline; }
button:active { transform: scale(0.98); }
input:focus { border-color: #2196F3; outline: none; }
li:first-child { font-weight: bold; }
li:last-child { border-bottom: none; }
li:nth-child(2n) { background: #f5f5f5; } /* éléments pairs */

/* Combinaison de classes */
.btn.btn-primary { background: blue; color: white; }
```

---

## 7. Le Modèle de Boîte (Box Model)

Chaque élément HTML est une **boîte rectangulaire** composée de quatre zones :

```
┌─────────────────────────────────────┐
│              MARGIN                 │  ← Espace extérieur (transparent)
│  ┌───────────────────────────────┐  │
│  │           BORDER              │  │  ← Bordure visible
│  │  ┌─────────────────────────┐  │  │
│  │  │        PADDING          │  │  │  ← Espace intérieur (coloré)
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │     CONTENT       │  │  │  │  ← Contenu (texte, image...)
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

```css
.carte {
  /* Contenu */
  width: 300px;
  height: 200px;

  /* Padding : espace intérieur */
  padding: 16px;           /* tous les côtés */
  padding: 8px 16px;       /* haut/bas gauche/droite */
  padding-top: 20px;

  /* Border : bordure */
  border: 1px solid #ddd;
  border-radius: 8px;      /* coins arrondis */

  /* Margin : espace extérieur */
  margin: 20px;            /* tous les côtés */
  margin: 0 auto;          /* centrer horizontalement */

  /* box-sizing : inclure padding et border dans width/height */
  box-sizing: border-box;  /* recommandé — évite les surprises de taille */
}

/* Reset global recommandé */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

---

## 8. Les Propriétés CSS Fondamentales

```css
/* Couleurs */
.exemple {
  color: #333333;           /* couleur du texte */
  background-color: #f5f5f5;
  background: linear-gradient(135deg, #667eea, #764ba2);

  /* Opacité */
  opacity: 0.8;             /* 0 = invisible, 1 = opaque */
}

/* Typographie */
.texte {
  font-family: 'Segoe UI', Arial, sans-serif;
  font-size: 16px;          /* ou rem (relatif à la racine) */
  font-weight: bold;        /* normal, bold, 100-900 */
  font-style: italic;
  line-height: 1.6;         /* interligne */
  letter-spacing: 0.5px;   /* espacement des lettres */
  text-align: center;       /* left, right, center, justify */
  text-decoration: none;    /* underline, line-through, none */
  text-transform: uppercase; /* uppercase, lowercase, capitalize */
}

/* Dimensions */
.boite {
  width: 300px;
  height: 200px;
  min-width: 100px;
  max-width: 600px;
  min-height: 50px;
}

/* Affichage */
.bloc {    display: block;  }   /* prend toute la largeur */
.inline {  display: inline; }   /* s'adapte au contenu */
.cache {   display: none;   }   /* cache l'élément */
.invisible { visibility: hidden; } /* cache mais conserve l'espace */

/* Position */
.relatif  { position: relative; top: 10px; left: 20px; }
.absolu   { position: absolute; top: 0; right: 0; }
.fixe     { position: fixed; bottom: 20px; right: 20px; }

/* Ombre */
.carte {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  text-shadow: 1px 1px 2px #000;
}
```

---

## 9. Flexbox

Flexbox est la solution moderne pour créer des **mises en page flexibles** et aligner des éléments facilement.

```html
<div class="conteneur">
  <div class="item">A</div>
  <div class="item">B</div>
  <div class="item">C</div>
</div>
```

```css
.conteneur {
  display: flex;

  /* Direction des éléments */
  flex-direction: row;         /* → (défaut) */
  flex-direction: column;      /* ↓ */
  flex-direction: row-reverse; /* ← */

  /* Alignement sur l'axe principal */
  justify-content: flex-start;    /* début */
  justify-content: flex-end;      /* fin */
  justify-content: center;        /* centré */
  justify-content: space-between; /* espace entre les éléments */
  justify-content: space-around;  /* espace autour des éléments */
  justify-content: space-evenly;  /* espaces égaux */

  /* Alignement sur l'axe secondaire */
  align-items: stretch;     /* étirer (défaut) */
  align-items: center;      /* centré */
  align-items: flex-start;  /* aligné en haut */
  align-items: flex-end;    /* aligné en bas */

  /* Retour à la ligne */
  flex-wrap: nowrap;   /* tout sur une ligne (défaut) */
  flex-wrap: wrap;     /* retour à la ligne si nécessaire */

  /* Espacement */
  gap: 16px;           /* espace entre les éléments */
}

/* Sur les enfants */
.item {
  flex: 1;             /* chaque item prend la même place */
  flex-grow: 2;        /* prend 2x plus d'espace que flex: 1 */
  flex-shrink: 0;      /* ne rétrécit pas */
  flex-basis: 200px;   /* taille de base */
  align-self: center;  /* alignement individuel */
}
```

### Exemples pratiques Flexbox

```css
/* Navigation horizontale */
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

/* Centrer un élément (horizontal + vertical) */
.centrer {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

/* Carte avec header, contenu et footer */
.carte {
  display: flex;
  flex-direction: column;
  height: 300px;
}
.carte-contenu {
  flex: 1;  /* prend tout l'espace disponible entre header et footer */
}
```

---

## 10. Media Queries (Responsive Design)

Les media queries permettent d'adapter la mise en page selon la taille de l'écran.

```css
/* Styles par défaut : mobile first (petit écran) */
.grille {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* Tablette (≥ 768px) */
@media (min-width: 768px) {
  .grille {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .grille > * {
    flex: 0 0 calc(50% - 8px); /* 2 colonnes */
  }
}

/* Desktop (≥ 1024px) */
@media (min-width: 1024px) {
  .grille > * {
    flex: 0 0 calc(33.333% - 11px); /* 3 colonnes */
  }
}

/* Grands écrans (≥ 1440px) */
@media (min-width: 1440px) {
  .conteneur-principal {
    max-width: 1400px;
    margin: 0 auto;
  }
}

/* Impression */
@media print {
  nav, footer, .pub { display: none; }
  body { font-size: 12pt; color: black; }
}
```

---

## 11. Variables CSS

Les variables CSS (custom properties) permettent de centraliser les valeurs répétées.

```css
/* Déclaration dans :root (portée globale) */
:root {
  --couleur-primaire: #2196F3;
  --couleur-secondaire: #FF5722;
  --couleur-texte: #333333;
  --couleur-fond: #f5f5f5;
  --espacement-base: 8px;
  --border-radius: 4px;
  --ombre: 0 2px 8px rgba(0, 0, 0, 0.1);
  --transition: all 0.3s ease;
}

/* Utilisation */
.bouton-primaire {
  background-color: var(--couleur-primaire);
  color: white;
  padding: calc(var(--espacement-base) * 1.5) calc(var(--espacement-base) * 3);
  border-radius: var(--border-radius);
  transition: var(--transition);
  box-shadow: var(--ombre);
}

.bouton-primaire:hover {
  background-color: color-mix(in srgb, var(--couleur-primaire) 80%, black);
}
```

---

## Récapitulatif

| Concept | Utilisation |
|---------|------------|
| Balises sémantiques | `<header>`, `<main>`, `<section>`, `<article>`, `<footer>` |
| Formulaires | `<form>`, `<input>`, `<select>`, `<textarea>`, `<button>` |
| Sélecteurs CSS | balise, `.classe`, `#id`, `:hover`, `:focus` |
| Box model | `margin`, `padding`, `border`, `box-sizing: border-box` |
| Flexbox | `display: flex`, `justify-content`, `align-items`, `gap` |
| Responsive | `@media (min-width: 768px) { ... }` |
| Variables | `--ma-variable: valeur;` → `var(--ma-variable)` |

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
