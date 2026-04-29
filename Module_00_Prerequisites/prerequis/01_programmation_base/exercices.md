# Exercices — Programmation de Base

> **Prérequis** : Avoir lu [cours.md](./cours.md)
> **Comment tester** : Créez un fichier `.js` et exécutez-le avec `node fichier.js`

---

## Exercice 1 — FizzBuzz (Classique)

**Objectif** : Maîtriser les boucles et les conditions.

Écrivez un programme qui affiche les nombres de 1 à 100, **sauf** :
- Si le nombre est divisible par 3, affichez `"Fizz"` à la place
- Si le nombre est divisible par 5, affichez `"Buzz"` à la place
- Si le nombre est divisible par 3 ET par 5, affichez `"FizzBuzz"` à la place

**Résultat attendu (extrait) :**
```
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
...
```

<details>
<summary>Solution</summary>

```javascript
for (let i = 1; i <= 100; i++) {
  if (i % 3 === 0 && i % 5 === 0) {
    console.log("FizzBuzz");
  } else if (i % 3 === 0) {
    console.log("Fizz");
  } else if (i % 5 === 0) {
    console.log("Buzz");
  } else {
    console.log(i);
  }
}
```
</details>

---

## Exercice 2 — Calculateur Simple

**Objectif** : Créer et utiliser des fonctions.

Créez une fonction `calculer(a, operation, b)` qui :
- Additionne si `operation` vaut `"+"`
- Soustrait si `operation` vaut `"-"`
- Multiplie si `operation` vaut `"*"`
- Divise si `operation` vaut `"/"` (gérez le cas de la division par zéro)
- Retourne une erreur pour toute autre opération

**Tests à passer :**
```javascript
console.log(calculer(10, "+", 5));   // 15
console.log(calculer(10, "-", 3));   // 7
console.log(calculer(4, "*", 6));    // 24
console.log(calculer(10, "/", 2));   // 5
console.log(calculer(10, "/", 0));   // "Erreur : division par zéro"
console.log(calculer(10, "%", 3));   // "Opération non supportée : %"
```

<details>
<summary>Solution</summary>

```javascript
function calculer(a, operation, b) {
  switch (operation) {
    case "+": return a + b;
    case "-": return a - b;
    case "*": return a * b;
    case "/":
      if (b === 0) return "Erreur : division par zéro";
      return a / b;
    default:
      return `Opération non supportée : ${operation}`;
  }
}
```
</details>

---

## Exercice 3 — Manipulation de Tableaux

**Objectif** : Utiliser les méthodes de tableau (map, filter, reduce).

Partez de ce tableau :
```javascript
const etudiants = [
  { nom: "Alice", note: 18 },
  { nom: "Bob", note: 9 },
  { nom: "Claire", note: 14 },
  { nom: "David", note: 7 },
  { nom: "Emma", note: 16 },
  { nom: "Félix", note: 11 }
];
```

Réalisez les opérations suivantes **sans modifier le tableau original** :

1. Affichez uniquement les noms des étudiants admis (note ≥ 10)
2. Calculez la moyenne de la classe
3. Affichez les noms des étudiants avec leur mention : TB (≥16), B (≥14), P (≥10), F (<10)
4. Triez les étudiants par note décroissante

**Résultats attendus :**
```
1. Admis : ["Alice", "Claire", "Emma", "Félix"]
2. Moyenne : 12.50
3. Mentions : [{nom:"Alice",mention:"TB"}, {nom:"Bob",mention:"F"}, ...]
4. Triés : [{nom:"Alice",note:18}, {nom:"Emma",note:16}, ...]
```

<details>
<summary>Solution</summary>

```javascript
// 1. Admis
const admis = etudiants
  .filter(e => e.note >= 10)
  .map(e => e.nom);
console.log("Admis :", admis);

// 2. Moyenne
const moyenne = etudiants.reduce((acc, e) => acc + e.note, 0) / etudiants.length;
console.log(`Moyenne : ${moyenne.toFixed(2)}`);

// 3. Mentions
const mentions = etudiants.map(e => ({
  nom: e.nom,
  mention: e.note >= 16 ? "TB" : e.note >= 14 ? "B" : e.note >= 10 ? "P" : "F"
}));
console.log("Mentions :", mentions);

// 4. Tri décroissant
const tries = [...etudiants].sort((a, b) => b.note - a.note);
console.log("Triés :", tries);
```
</details>

---

## Exercice 4 — Gestion d'un Panier

**Objectif** : Combiner objets, tableaux et fonctions.

Créez un objet `panier` avec les fonctionnalités suivantes :

```javascript
const panier = {
  articles: [],

  // Ajouter un article { nom, prix, quantite }
  ajouter(article) { /* ... */ },

  // Supprimer un article par son nom
  supprimer(nom) { /* ... */ },

  // Calculer le total (prix * quantite pour chaque article)
  total() { /* ... */ },

  // Afficher le contenu du panier
  afficher() { /* ... */ }
};
```

**Tests à passer :**
```javascript
panier.ajouter({ nom: "Clavier", prix: 89.99, quantite: 1 });
panier.ajouter({ nom: "Souris", prix: 49.99, quantite: 2 });
panier.ajouter({ nom: "Écran", prix: 299.99, quantite: 1 });
panier.afficher();
// Clavier x1 : 89.99€
// Souris x2 : 99.98€
// Écran x1 : 299.99€

console.log("Total :", panier.total()); // 489.96

panier.supprimer("Souris");
console.log("Après suppression :", panier.articles.length); // 2
```

<details>
<summary>Solution</summary>

```javascript
const panier = {
  articles: [],

  ajouter(article) {
    this.articles.push(article);
  },

  supprimer(nom) {
    this.articles = this.articles.filter(a => a.nom !== nom);
  },

  total() {
    return this.articles
      .reduce((acc, a) => acc + a.prix * a.quantite, 0)
      .toFixed(2);
  },

  afficher() {
    this.articles.forEach(a => {
      const sousTotal = (a.prix * a.quantite).toFixed(2);
      console.log(`${a.nom} x${a.quantite} : ${sousTotal}€`);
    });
  }
};
```
</details>

---

## Exercice 5 — Nombre Premier

**Objectif** : Logique algorithmique avec boucles et conditions.

Écrivez une fonction `estPremier(n)` qui retourne `true` si `n` est un nombre premier, `false` sinon.

Un nombre premier est un entier > 1 qui n'est divisible que par 1 et par lui-même.

Puis utilisez cette fonction pour afficher tous les nombres premiers entre 1 et 50.

**Résultat attendu :**
```
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47
```

<details>
<summary>Solution</summary>

```javascript
function estPremier(n) {
  if (n <= 1) return false;
  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) return false;
  }
  return true;
}

const premiers = [];
for (let i = 1; i <= 50; i++) {
  if (estPremier(i)) premiers.push(i);
}
console.log(premiers.join(" "));
```
</details>

---

## Exercice 6 (Avancé) — Jeu de Devinette

**Objectif** : Combiner toutes les notions dans un mini-programme.

Simulez un jeu de devinette où l'ordinateur "pense" à un nombre entre 1 et 100, et le joueur a 7 tentatives pour le trouver. Puisque nous ne pouvons pas avoir d'entrée utilisateur dans Node.js sans librairie, **simulez** les tentatives avec un tableau de propositions.

```javascript
function jouer(nombreSecret, propositions) {
  // Le joueur a un nombre limité de tentatives
  // Après chaque proposition, indiquer "trop petit", "trop grand" ou "gagné !"
  // Si toutes les tentatives sont épuisées : "Perdu ! Le nombre était X"
}

// Test : le nombre secret est 42
jouer(42, [50, 25, 37, 44, 40, 42]);
// Tentative 1 : 50 → trop grand
// Tentative 2 : 25 → trop petit
// Tentative 3 : 37 → trop petit
// Tentative 4 : 44 → trop grand
// Tentative 5 : 40 → trop petit
// Tentative 6 : 42 → Gagné en 6 tentatives !

jouer(42, [10, 20, 30, 40, 50, 60, 70]);
// ... (7 tentatives ratées)
// Perdu ! Le nombre était 42
```

<details>
<summary>Solution</summary>

```javascript
function jouer(nombreSecret, propositions) {
  const maxTentatives = 7;
  for (let i = 0; i < Math.min(propositions.length, maxTentatives); i++) {
    const p = propositions[i];
    if (p === nombreSecret) {
      console.log(`Tentative ${i + 1} : ${p} → Gagné en ${i + 1} tentative(s) !`);
      return;
    }
    const indice = p < nombreSecret ? "trop petit" : "trop grand";
    console.log(`Tentative ${i + 1} : ${p} → ${indice}`);
  }
  console.log(`Perdu ! Le nombre était ${nombreSecret}`);
}
```
</details>
