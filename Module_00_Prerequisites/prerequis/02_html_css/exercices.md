# Exercices — HTML / CSS

> **Prérequis** : Avoir lu [cours.md](./cours.md)
> **Comment tester** : Créez un fichier `.html` et ouvrez-le dans votre navigateur

---

## Exercice 1 — Fiche Profil

**Objectif** : Maîtriser la structure HTML et les styles de base.

Créez une page HTML avec une fiche profil qui contient :
- Un avatar (image ou carré coloré)
- Le nom et le prénom (en titre)
- Une courte biographie (paragraphe)
- Une liste de compétences (liste à puces)
- Des liens vers GitHub et LinkedIn

**Critères visuels :**
- La fiche est centrée horizontalement dans la page
- Largeur maximale de 400px
- Coins arrondis, ombre légère
- Fond blanc sur fond gris clair

**Résultat attendu (structure) :**
```
┌────────────────────────┐
│      [AVATAR]          │
│   Alice Dupont         │
│   Développeuse Web     │
│                        │
│  Compétences :         │
│  • HTML / CSS          │
│  • JavaScript          │
│  • Angular             │
│                        │
│  [GitHub] [LinkedIn]   │
└────────────────────────┘
```

<details>
<summary>Solution</summary>

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Fiche Profil</title>
  <style>
    :root {
      --primaire: #2196F3;
      --texte: #333;
      --fond: #f5f5f5;
      --ombre: 0 4px 12px rgba(0,0,0,0.1);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: var(--fond);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
    }

    .carte {
      background: white;
      border-radius: 12px;
      box-shadow: var(--ombre);
      padding: 32px;
      max-width: 400px;
      width: 100%;
      text-align: center;
    }

    .avatar {
      width: 100px;
      height: 100px;
      border-radius: 50%;
      background: var(--primaire);
      color: white;
      font-size: 2.5rem;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 16px;
    }

    h1 { font-size: 1.5rem; color: var(--texte); }
    .role { color: #888; margin-bottom: 16px; font-size: 0.9rem; }
    .bio { color: #555; line-height: 1.6; margin-bottom: 20px; font-size: 0.95rem; }

    h2 { font-size: 1rem; margin-bottom: 8px; color: var(--texte); }
    ul { list-style: none; margin-bottom: 24px; }
    ul li { padding: 4px 0; color: #555; }
    ul li::before { content: "• "; color: var(--primaire); font-weight: bold; }

    .liens { display: flex; gap: 12px; justify-content: center; }
    .btn {
      padding: 8px 20px;
      border-radius: 6px;
      text-decoration: none;
      font-size: 0.875rem;
      font-weight: 600;
    }
    .btn-primaire { background: var(--primaire); color: white; }
    .btn-secondaire { border: 2px solid var(--primaire); color: var(--primaire); }
    .btn:hover { opacity: 0.85; }
  </style>
</head>
<body>
  <div class="carte">
    <div class="avatar">AD</div>
    <h1>Alice Dupont</h1>
    <p class="role">Développeuse Web Fullstack</p>
    <p class="bio">Passionnée par le développement web, je crée des applications modernes avec Java et Angular.</p>
    <h2>Compétences</h2>
    <ul>
      <li>HTML / CSS</li>
      <li>JavaScript</li>
      <li>Angular</li>
      <li>Java / Spring Boot</li>
    </ul>
    <div class="liens">
      <a href="#" class="btn btn-primaire">GitHub</a>
      <a href="#" class="btn btn-secondaire">LinkedIn</a>
    </div>
  </div>
</body>
</html>
```
</details>

---

## Exercice 2 — Formulaire de Contact

**Objectif** : Créer un formulaire HTML complet et stylisé.

Créez une page avec un formulaire de contact comprenant :
- Nom complet (requis)
- Email (requis, format email)
- Sujet (liste déroulante : Support, Commercial, Autre)
- Message (zone de texte, minimum 20 caractères)
- Bouton "Envoyer" et bouton "Annuler"

**Critères visuels :**
- Labels au-dessus des champs
- Bordure bleue au focus
- Bouton "Envoyer" en bleu, "Annuler" en gris
- Formulaire centré, largeur maximale 500px

<details>
<summary>Solution</summary>

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: #f0f2f5;
      display: flex;
      justify-content: center;
      padding: 40px 20px;
    }
    .formulaire {
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      padding: 40px;
      width: 100%;
      max-width: 500px;
    }
    h1 { font-size: 1.5rem; margin-bottom: 24px; color: #333; }
    .champ { margin-bottom: 20px; }
    label { display: block; margin-bottom: 6px; font-weight: 600; color: #555; font-size: 0.9rem; }
    input, select, textarea {
      width: 100%;
      padding: 10px 14px;
      border: 2px solid #ddd;
      border-radius: 6px;
      font-size: 1rem;
      transition: border-color 0.2s;
      font-family: inherit;
    }
    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: #2196F3;
    }
    textarea { resize: vertical; min-height: 120px; }
    .boutons { display: flex; gap: 12px; justify-content: flex-end; }
    button {
      padding: 10px 24px;
      border-radius: 6px;
      border: none;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
    }
    .btn-envoyer { background: #2196F3; color: white; }
    .btn-envoyer:hover { background: #1976D2; }
    .btn-annuler { background: #e0e0e0; color: #555; }
    .btn-annuler:hover { background: #bdbdbd; }
  </style>
</head>
<body>
  <form class="formulaire">
    <h1>Contactez-nous</h1>
    <div class="champ">
      <label for="nom">Nom complet *</label>
      <input type="text" id="nom" name="nom" placeholder="ex : Alice Dupont" required>
    </div>
    <div class="champ">
      <label for="email">Email *</label>
      <input type="email" id="email" name="email" placeholder="alice@exemple.com" required>
    </div>
    <div class="champ">
      <label for="sujet">Sujet</label>
      <select id="sujet" name="sujet">
        <option value="">-- Choisissez un sujet --</option>
        <option value="support">Support technique</option>
        <option value="commercial">Commercial</option>
        <option value="autre">Autre</option>
      </select>
    </div>
    <div class="champ">
      <label for="message">Message *</label>
      <textarea id="message" name="message" placeholder="Votre message..." minlength="20" required></textarea>
    </div>
    <div class="boutons">
      <button type="reset" class="btn-annuler">Annuler</button>
      <button type="submit" class="btn-envoyer">Envoyer</button>
    </div>
  </form>
</body>
</html>
```
</details>

---

## Exercice 3 — Layout Responsive

**Objectif** : Créer une grille de cartes responsive avec Flexbox.

Créez une page avec un en-tête, une grille de 6 cartes de produits et un pied de page.

**Comportement responsive :**
- Mobile (< 600px) : 1 colonne
- Tablette (600px - 1024px) : 2 colonnes
- Desktop (> 1024px) : 3 colonnes

**Chaque carte contient :**
- Un titre
- Une description courte
- Un prix
- Un bouton "Ajouter au panier"

<details>
<summary>Solution</summary>

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Catalogue Produits</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: 'Segoe UI', Arial, sans-serif; background: #f5f5f5; color: #333; }

    header {
      background: #1a237e;
      color: white;
      padding: 16px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header h1 { font-size: 1.25rem; }

    main { padding: 24px; max-width: 1200px; margin: 0 auto; }

    .grille {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
    }

    .carte {
      background: white;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
      padding: 20px;
      display: flex;
      flex-direction: column;
      flex: 1 1 100%;   /* mobile : 1 colonne */
    }

    @media (min-width: 600px) {
      .carte { flex: 1 1 calc(50% - 10px); } /* tablette : 2 colonnes */
    }
    @media (min-width: 1024px) {
      .carte { flex: 1 1 calc(33.333% - 14px); } /* desktop : 3 colonnes */
    }

    .carte h2 { font-size: 1.1rem; margin-bottom: 8px; }
    .carte p { color: #666; font-size: 0.9rem; flex: 1; margin-bottom: 16px; line-height: 1.5; }
    .prix { font-size: 1.25rem; font-weight: bold; color: #1a237e; margin-bottom: 12px; }
    .btn-panier {
      background: #1a237e;
      color: white;
      border: none;
      padding: 10px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 0.9rem;
    }
    .btn-panier:hover { background: #283593; }

    footer { text-align: center; padding: 24px; color: #888; font-size: 0.875rem; }
  </style>
</head>
<body>
  <header>
    <h1>Boutique Tech</h1>
    <span>🛒 0 article</span>
  </header>

  <main>
    <div class="grille">
      <div class="carte">
        <h2>Clavier Mécanique</h2>
        <p>Switch Cherry MX Red, rétroéclairage RGB, disposition française.</p>
        <div class="prix">89,99 €</div>
        <button class="btn-panier">Ajouter au panier</button>
      </div>
      <div class="carte">
        <h2>Souris Ergonomique</h2>
        <p>Capteur optique 16000 DPI, 7 boutons programmables, sans fil.</p>
        <div class="prix">49,99 €</div>
        <button class="btn-panier">Ajouter au panier</button>
      </div>
      <div class="carte">
        <h2>Écran 27"</h2>
        <p>Résolution 2K, dalle IPS, 144Hz, temps de réponse 1ms.</p>
        <div class="prix">299,99 €</div>
        <button class="btn-panier">Ajouter au panier</button>
      </div>
      <div class="carte">
        <h2>Casque Audio</h2>
        <p>Son surround 7.1, microphone rétractable, circum-auriculaire.</p>
        <div class="prix">79,99 €</div>
        <button class="btn-panier">Ajouter au panier</button>
      </div>
      <div class="carte">
        <h2>Webcam HD</h2>
        <p>1080p 30fps, autofocus, correction automatique de la luminosité.</p>
        <div class="prix">59,99 €</div>
        <button class="btn-panier">Ajouter au panier</button>
      </div>
      <div class="carte">
        <h2>Hub USB-C</h2>
        <p>7 ports : HDMI 4K, USB 3.0 x3, SD card, USB-C PD 100W.</p>
        <div class="prix">39,99 €</div>
        <button class="btn-panier">Ajouter au panier</button>
      </div>
    </div>
  </main>

  <footer>
    <p>&copy; 2026 Boutique Tech — Tous droits réservés</p>
  </footer>
</body>
</html>
```
</details>
