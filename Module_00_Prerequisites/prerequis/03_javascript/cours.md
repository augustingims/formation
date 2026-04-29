# Module Prérequis 03 — JavaScript (DOM et Asynchrone)

> **Durée estimée** : 3 heures | **Niveau** : Débutant-Intermédiaire
> **Prérequis** : Module 01 (Programmation de base) + Module 02 (HTML/CSS)

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Manipuler le DOM (sélectionner, créer, modifier des éléments HTML)
- Réagir aux événements utilisateur (clic, saisie, soumission...)
- Effectuer des appels HTTP avec `fetch` et gérer les réponses JSON
- Utiliser `async/await` pour écrire du code asynchrone lisible
- Stocker des données dans le `localStorage`

---

## 1. Le DOM — Document Object Model

Le DOM est la **représentation en mémoire** de votre page HTML. JavaScript peut lire et modifier cette représentation pour changer ce que l'utilisateur voit, sans recharger la page.

```
Document
└── html
    ├── head
    │   └── title
    └── body
        ├── header
        │   └── h1 "Mon Site"
        └── main
            ├── h2 "Articles"
            └── ul
                ├── li "Premier article"
                └── li "Second article"
```

---

## 2. Sélectionner des Éléments

```javascript
// querySelector : retourne le PREMIER élément correspondant
const titre = document.querySelector("h1");
const premierBouton = document.querySelector("button");
const elemParId = document.querySelector("#mon-id");
const elemParClasse = document.querySelector(".ma-classe");

// querySelectorAll : retourne TOUS les éléments (NodeList)
const tousBoutons = document.querySelectorAll("button");
const toutesCartes = document.querySelectorAll(".carte");

// Parcourir une NodeList
tousBoutons.forEach(bouton => {
  console.log(bouton.textContent);
});

// Méthodes historiques (encore utilisées)
const elem = document.getElementById("mon-id");       // un seul
const elems = document.getElementsByClassName("btn"); // tous
const tags = document.getElementsByTagName("p");      // tous les <p>
```

---

## 3. Lire et Modifier des Éléments

```javascript
const titre = document.querySelector("h1");

// Lire le contenu
console.log(titre.textContent);  // Texte brut (sans HTML)
console.log(titre.innerHTML);    // Contenu HTML inclus

// Modifier le contenu
titre.textContent = "Nouveau titre";
titre.innerHTML = "Titre <em>en italique</em>";

// Lire et modifier des attributs
const lien = document.querySelector("a");
console.log(lien.getAttribute("href"));
lien.setAttribute("href", "https://exemple.com");
lien.removeAttribute("target");

// Propriétés directes des inputs
const input = document.querySelector("input");
console.log(input.value);       // Valeur saisie
console.log(input.checked);     // Cochée ou non (checkbox)
input.value = "Nouvelle valeur";
input.disabled = true;
input.focus();
```

### Modifier les classes CSS

```javascript
const carte = document.querySelector(".carte");

// Ajouter / Supprimer / Toggle une classe
carte.classList.add("active");
carte.classList.remove("active");
carte.classList.toggle("active");     // Ajoute si absent, supprime si présent

// Vérifier l'existence d'une classe
if (carte.classList.contains("active")) {
  console.log("La carte est active");
}

// Remplacer une classe
carte.classList.replace("ancienne-classe", "nouvelle-classe");
```

### Modifier les styles en ligne

```javascript
const element = document.querySelector(".boite");

// Modifier directement les styles inline
element.style.color = "red";
element.style.backgroundColor = "#f5f5f5";
element.style.fontSize = "20px";
element.style.display = "none";   // Cacher
element.style.display = "";       // Restaurer (supprimer l'inline)
```

---

## 4. Créer et Insérer des Éléments

```javascript
// Créer un nouvel élément
const nouvelleCarte = document.createElement("div");
nouvelleCarte.classList.add("carte");
nouvelleCarte.innerHTML = `
  <h2>Nouveau produit</h2>
  <p>Description du produit.</p>
  <button class="btn-panier">Ajouter</button>
`;

// Insérer dans le DOM
const conteneur = document.querySelector("#liste-produits");
conteneur.appendChild(nouvelleCarte);         // À la fin
conteneur.prepend(nouvelleCarte);             // Au début
conteneur.insertBefore(nouvelleCarte, refElem); // Avant un élément de référence

// Méthode moderne (recommandée)
conteneur.append(nouvelleCarte);   // Accepte nœuds ET chaînes
conteneur.insertAdjacentHTML("beforeend", "<li>Nouveau</li>");
// Positions : "beforebegin", "afterbegin", "beforeend", "afterend"

// Cloner un élément existant
const modele = document.querySelector(".carte-modele");
const copie = modele.cloneNode(true); // true = copie profonde (avec les enfants)
conteneur.append(copie);

// Supprimer un élément
const elemASupprimer = document.querySelector(".a-supprimer");
elemASupprimer.remove();
```

---

## 5. Événements

Les événements permettent de **réagir aux actions de l'utilisateur** (clic, saisie, survol...).

### addEventListener

```javascript
const bouton = document.querySelector("#mon-bouton");

// Syntaxe : element.addEventListener(événement, fonction)
bouton.addEventListener("click", function(event) {
  console.log("Bouton cliqué !");
  console.log("Élément ciblé :", event.target);
});

// Avec une fonction fléchée
bouton.addEventListener("click", (event) => {
  console.log("Cliqué !");
});

// Supprimer un écouteur d'événements (nécessite une référence à la fonction)
function handleClick() { console.log("Cliqué"); }
bouton.addEventListener("click", handleClick);
bouton.removeEventListener("click", handleClick);
```

### Événements courants

```javascript
// Souris
element.addEventListener("click", handler);        // Clic
element.addEventListener("dblclick", handler);      // Double-clic
element.addEventListener("mouseenter", handler);    // Survol (entrée)
element.addEventListener("mouseleave", handler);    // Fin de survol
element.addEventListener("contextmenu", handler);   // Clic droit

// Clavier
document.addEventListener("keydown", (e) => {
  console.log("Touche :", e.key, "Code :", e.code);
  if (e.key === "Escape") fermerModal();
  if (e.ctrlKey && e.key === "s") sauvegarder();
});
document.addEventListener("keyup", handler);

// Formulaires
const form = document.querySelector("form");
form.addEventListener("submit", (e) => {
  e.preventDefault(); // Empêcher le rechargement de la page
  const nom = document.querySelector("#nom").value;
  console.log("Formulaire soumis, nom :", nom);
});

const input = document.querySelector("input");
input.addEventListener("input", (e) => {
  console.log("Valeur en temps réel :", e.target.value);
});
input.addEventListener("change", handler);  // Au changement de focus
input.addEventListener("focus", handler);   // Quand l'input prend le focus
input.addEventListener("blur", handler);    // Quand l'input perd le focus

// Fenêtre et document
window.addEventListener("load", () => console.log("Page chargée"));
document.addEventListener("DOMContentLoaded", () => console.log("DOM prêt"));
window.addEventListener("resize", () => console.log("Fenêtre redimensionnée"));
window.addEventListener("scroll", () => console.log("Défilement"));
```

### Délégation d'événements

Technique pour gérer les événements sur des éléments dynamiques :

```javascript
// Au lieu d'ajouter un écouteur sur chaque bouton...
const liste = document.querySelector("#liste");

liste.addEventListener("click", (event) => {
  // Vérifier si l'élément cliqué (ou son parent) est un bouton de suppression
  const btnSupprimer = event.target.closest(".btn-supprimer");
  if (btnSupprimer) {
    const article = btnSupprimer.closest(".article");
    article.remove();
  }
});
```

---

## 6. Fetch API — Appels HTTP

`fetch` permet de **communiquer avec un serveur** (API REST) sans recharger la page.

### GET — Récupérer des données

```javascript
// Syntaxe de base avec .then()/.catch()
fetch("https://jsonplaceholder.typicode.com/users")
  .then(response => {
    if (!response.ok) {
      throw new Error(`Erreur HTTP : ${response.status}`);
    }
    return response.json(); // Transformer la réponse en objet JS
  })
  .then(utilisateurs => {
    console.log("Utilisateurs :", utilisateurs);
  })
  .catch(erreur => {
    console.error("Erreur :", erreur.message);
  });

// Syntaxe moderne avec async/await (recommandée)
async function chargerUtilisateurs() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");

    if (!response.ok) {
      throw new Error(`Erreur HTTP : ${response.status}`);
    }

    const utilisateurs = await response.json();
    console.log("Utilisateurs :", utilisateurs);
    return utilisateurs;

  } catch (erreur) {
    console.error("Erreur :", erreur.message);
  }
}

chargerUtilisateurs();
```

### POST — Envoyer des données

```javascript
async function creerUtilisateur(utilisateur) {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": "Bearer mon-token"
      },
      body: JSON.stringify(utilisateur)
    });

    if (!response.ok) {
      throw new Error(`Erreur : ${response.status}`);
    }

    const created = await response.json();
    console.log("Créé :", created);
    return created;

  } catch (erreur) {
    console.error(erreur.message);
  }
}

creerUtilisateur({ nom: "Alice", email: "alice@exemple.com" });
```

### PUT et DELETE

```javascript
// PUT — Mettre à jour
async function mettreAJourUtilisateur(id, donnees) {
  const response = await fetch(`/api/utilisateurs/${id}`, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(donnees)
  });
  return response.json();
}

// DELETE — Supprimer
async function supprimerUtilisateur(id) {
  const response = await fetch(`/api/utilisateurs/${id}`, {
    method: "DELETE"
  });
  return response.ok; // true si succès
}
```

### Appels parallèles avec Promise.all

```javascript
async function chargerTableauDeBord() {
  try {
    // Lancer les deux appels en parallèle (plus rapide !)
    const [utilisateurs, produits] = await Promise.all([
      fetch("/api/utilisateurs").then(r => r.json()),
      fetch("/api/produits").then(r => r.json())
    ]);

    console.log("Utilisateurs :", utilisateurs.length);
    console.log("Produits :", produits.length);

  } catch (erreur) {
    console.error(erreur);
  }
}
```

---

## 7. JSON

JSON (JavaScript Object Notation) est le **format d'échange de données** standard entre frontend et backend.

```javascript
// Objet JavaScript → JSON (pour l'envoi)
const utilisateur = { nom: "Alice", age: 25, roles: ["admin", "user"] };
const json = JSON.stringify(utilisateur);
console.log(json);
// '{"nom":"Alice","age":25,"roles":["admin","user"]}'

// JSON → Objet JavaScript (pour la réception)
const json = '{"nom":"Alice","age":25}';
const obj = JSON.parse(json);
console.log(obj.nom); // "Alice"

// JSON.stringify avec indentation (pour l'affichage)
console.log(JSON.stringify(utilisateur, null, 2));
// {
//   "nom": "Alice",
//   "age": 25,
//   "roles": ["admin", "user"]
// }

// Erreur de parsing
try {
  JSON.parse("texte invalide");
} catch (e) {
  console.error("JSON invalide :", e.message);
}
```

---

## 8. localStorage

`localStorage` permet de **persister des données** dans le navigateur (même après fermeture).

```javascript
// Stocker une valeur simple
localStorage.setItem("theme", "dark");
localStorage.setItem("langue", "fr");

// Lire une valeur
const theme = localStorage.getItem("theme"); // "dark"
const inconnu = localStorage.getItem("absent"); // null

// Supprimer une valeur
localStorage.removeItem("theme");

// Tout vider
localStorage.clear();

// Stocker un objet (doit être sérialisé en JSON)
const prefs = { theme: "dark", langue: "fr", notifications: true };
localStorage.setItem("preferences", JSON.stringify(prefs));

// Lire un objet
const prefsStockees = JSON.parse(localStorage.getItem("preferences") || "{}");
console.log(prefsStockees.theme); // "dark"

// Stocker un tableau
const historique = ["page1", "page2", "page3"];
localStorage.setItem("historique", JSON.stringify(historique));
const histStocker = JSON.parse(localStorage.getItem("historique") || "[]");
```

---

## 9. Exemple Complet : Liste de Tâches

Ce mini-exemple combine DOM, événements, localStorage et JSON.

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Todo List</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; max-width: 500px; margin: 40px auto; padding: 0 20px; }
    h1 { margin-bottom: 20px; }
    .ajout { display: flex; gap: 8px; margin-bottom: 20px; }
    .ajout input { flex: 1; padding: 8px 12px; border: 2px solid #ddd; border-radius: 6px; font-size: 1rem; }
    .ajout button { padding: 8px 16px; background: #2196F3; color: white; border: none; border-radius: 6px; cursor: pointer; }
    .tache { display: flex; align-items: center; gap: 12px; padding: 12px; border-bottom: 1px solid #eee; }
    .tache.faite span { text-decoration: line-through; color: #999; }
    .tache span { flex: 1; }
    .btn-sup { background: none; border: none; color: #f44336; cursor: pointer; font-size: 1.2rem; }
  </style>
</head>
<body>
  <h1>Mes tâches</h1>
  <div class="ajout">
    <input type="text" id="nouvellesTache" placeholder="Ajouter une tâche...">
    <button id="btnAjouter">Ajouter</button>
  </div>
  <div id="listeTaches"></div>

  <script>
    // Charger les tâches depuis localStorage
    let taches = JSON.parse(localStorage.getItem("taches") || "[]");

    function sauvegarder() {
      localStorage.setItem("taches", JSON.stringify(taches));
    }

    function afficherTaches() {
      const liste = document.querySelector("#listeTaches");
      liste.innerHTML = "";

      taches.forEach((tache, index) => {
        const div = document.createElement("div");
        div.className = `tache ${tache.faite ? "faite" : ""}`;
        div.innerHTML = `
          <input type="checkbox" ${tache.faite ? "checked" : ""} data-index="${index}">
          <span>${tache.texte}</span>
          <button class="btn-sup" data-index="${index}">✕</button>
        `;
        liste.append(div);
      });
    }

    function ajouterTache() {
      const input = document.querySelector("#nouvellesTache");
      const texte = input.value.trim();
      if (!texte) return;

      taches.push({ texte, faite: false });
      sauvegarder();
      afficherTaches();
      input.value = "";
      input.focus();
    }

    // Événement : ajouter une tâche
    document.querySelector("#btnAjouter").addEventListener("click", ajouterTache);
    document.querySelector("#nouvellesTache").addEventListener("keydown", (e) => {
      if (e.key === "Enter") ajouterTache();
    });

    // Délégation d'événements : cocher / supprimer
    document.querySelector("#listeTaches").addEventListener("click", (e) => {
      const index = parseInt(e.target.dataset.index);

      if (e.target.type === "checkbox") {
        taches[index].faite = e.target.checked;
        sauvegarder();
        afficherTaches();
      }

      if (e.target.classList.contains("btn-sup")) {
        taches.splice(index, 1);
        sauvegarder();
        afficherTaches();
      }
    });

    // Affichage initial
    afficherTaches();
  </script>
</body>
</html>
```

---

## Récapitulatif

| Concept | Code clé |
|---------|---------|
| Sélectionner | `document.querySelector(".classe")` |
| Modifier le texte | `element.textContent = "..."` |
| Modifier les classes | `element.classList.add/remove/toggle("classe")` |
| Créer un élément | `document.createElement("div")` |
| Insérer | `parent.append(enfant)` |
| Écouter un événement | `element.addEventListener("click", handler)` |
| Appel HTTP GET | `const data = await fetch(url).then(r => r.json())` |
| Appel HTTP POST | `fetch(url, { method:"POST", body: JSON.stringify(data) })` |
| Stocker localement | `localStorage.setItem("clé", JSON.stringify(valeur))` |
| Lire localement | `JSON.parse(localStorage.getItem("clé") \|\| "null")` |

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
