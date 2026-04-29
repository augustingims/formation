# Module Prérequis 01 — Programmation de Base

> **Durée estimée** : 3 heures | **Langage** : JavaScript | **Niveau** : Débutant absolu

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Déclarer et utiliser des variables
- Utiliser les types de données fondamentaux
- Écrire des conditions (if/else, switch)
- Écrire des boucles (for, while)
- Créer et appeler des fonctions
- Manipuler des tableaux et des objets

---

## 1. Les Variables

Une variable est une **boîte nommée** qui stocke une valeur. En JavaScript, il existe trois façons de déclarer une variable.

```javascript
// var : ancienne syntaxe, à éviter
var ancienStyle = "obsolète";

// let : variable dont la valeur peut changer
let age = 25;
age = 26; // OK

// const : constante, la valeur ne peut pas être réassignée
const nom = "Alice";
// nom = "Bob"; // ERREUR !
```

**Règle pratique** : utilisez `const` par défaut. Utilisez `let` uniquement si vous avez besoin de réassigner la variable. N'utilisez jamais `var`.

---

## 2. Les Types de Données

JavaScript possède plusieurs types fondamentaux :

```javascript
// Nombre (number) — entiers et décimaux
const entier = 42;
const decimal = 3.14;
const negatif = -10;

// Chaîne de caractères (string)
const prenom = "Alice";
const ville = 'Paris';           // guillemets simples aussi valides
const phrase = `Bonjour ${prenom}`; // template literal

// Booléen (boolean) — vrai ou faux
const estActif = true;
const estSupprime = false;

// Null — valeur intentionnellement vide
const valeurVide = null;

// Undefined — variable déclarée mais non initialisée
let variable;
console.log(variable); // undefined

// Vérifier le type d'une valeur
console.log(typeof 42);        // "number"
console.log(typeof "Alice");   // "string"
console.log(typeof true);      // "boolean"
console.log(typeof null);      // "object" (particularité historique de JS)
```

### Conversions de types

```javascript
// Convertir en nombre
const texte = "42";
const nombre = Number(texte);   // 42
const nombre2 = parseInt("42px"); // 42 (ignore "px")
const decimal = parseFloat("3.14abc"); // 3.14

// Convertir en chaîne
const n = 100;
const s = String(n);   // "100"
const s2 = n.toString(); // "100"

// Convertir en booléen
Boolean(0);        // false
Boolean("");       // false
Boolean(null);     // false
Boolean(undefined); // false
Boolean(1);        // true
Boolean("hello");  // true
Boolean([]);       // true (tableau vide = truthy !)
```

---

## 3. Les Opérateurs

### Opérateurs arithmétiques

```javascript
console.log(10 + 3);  // 13 — addition
console.log(10 - 3);  // 7  — soustraction
console.log(10 * 3);  // 30 — multiplication
console.log(10 / 3);  // 3.333... — division
console.log(10 % 3);  // 1  — modulo (reste de la division)
console.log(2 ** 10); // 1024 — puissance

// Raccourcis
let x = 10;
x += 5;  // x = x + 5 → 15
x -= 3;  // x = x - 3 → 12
x *= 2;  // x = x * 2 → 24
x++;     // x = x + 1 → 25
x--;     // x = x - 1 → 24
```

### Opérateurs de comparaison

```javascript
console.log(5 == "5");   // true  — égalité faible (convertit les types)
console.log(5 === "5");  // false — égalité stricte (type + valeur)
console.log(5 !== "5");  // true  — différence stricte

console.log(10 > 5);    // true
console.log(10 < 5);    // false
console.log(10 >= 10);  // true
console.log(10 <= 9);   // false

// Toujours utiliser === et !== (jamais == ni !=)
```

### Opérateurs logiques

```javascript
// ET logique : les deux conditions doivent être vraies
console.log(true && true);   // true
console.log(true && false);  // false

// OU logique : au moins une condition doit être vraie
console.log(true || false);  // true
console.log(false || false); // false

// NON logique : inverse la valeur
console.log(!true);   // false
console.log(!false);  // true

// Exemples pratiques
const age = 20;
const aUnCompte = true;

if (age >= 18 && aUnCompte) {
  console.log("Accès autorisé");
}

if (age < 16 || !aUnCompte) {
  console.log("Accès refusé");
}
```

---

## 4. Les Conditions

### if / else if / else

```javascript
const temperature = 22;

if (temperature > 30) {
  console.log("Il fait très chaud !");
} else if (temperature > 20) {
  console.log("Température agréable.");
} else if (temperature > 10) {
  console.log("Il fait un peu frais.");
} else {
  console.log("Il fait froid !");
}
// Résultat : "Température agréable."
```

### Opérateur ternaire

Pour les conditions simples sur une seule ligne :

```javascript
const age = 20;
const statut = age >= 18 ? "majeur" : "mineur";
console.log(statut); // "majeur"

// Équivalent à :
let statut;
if (age >= 18) {
  statut = "majeur";
} else {
  statut = "mineur";
}
```

### switch

Pour tester une variable contre plusieurs valeurs précises :

```javascript
const jour = "lundi";

switch (jour) {
  case "lundi":
  case "mardi":
  case "mercredi":
  case "jeudi":
  case "vendredi":
    console.log("Jour de semaine");
    break;
  case "samedi":
  case "dimanche":
    console.log("Week-end !");
    break;
  default:
    console.log("Jour inconnu");
}
```

---

## 5. Les Boucles

### Boucle for

```javascript
// Syntaxe : for (initialisation; condition; incrément)
for (let i = 0; i < 5; i++) {
  console.log(`Tour ${i}`);
}
// Tour 0, Tour 1, Tour 2, Tour 3, Tour 4

// Compter à l'envers
for (let i = 10; i >= 0; i -= 2) {
  console.log(i); // 10, 8, 6, 4, 2, 0
}

// Calculer la somme de 1 à 100
let somme = 0;
for (let i = 1; i <= 100; i++) {
  somme += i;
}
console.log(somme); // 5050
```

### Boucle while

```javascript
// Tant que la condition est vraie
let compteur = 0;
while (compteur < 5) {
  console.log(`Compteur : ${compteur}`);
  compteur++;
}

// do...while : s'exécute au moins une fois
let tentatives = 0;
do {
  console.log(`Tentative ${tentatives + 1}`);
  tentatives++;
} while (tentatives < 3);
```

### break et continue

```javascript
// break : sortir de la boucle
for (let i = 0; i < 10; i++) {
  if (i === 5) break;
  console.log(i); // 0, 1, 2, 3, 4
}

// continue : passer à l'itération suivante
for (let i = 0; i < 10; i++) {
  if (i % 2 === 0) continue; // ignorer les pairs
  console.log(i); // 1, 3, 5, 7, 9
}
```

---

## 6. Les Fonctions

Une fonction est un **bloc de code réutilisable** qui effectue une tâche précise.

### Déclaration de fonction

```javascript
// Déclaration (hoistée — peut être appelée avant sa définition)
function saluer(prenom) {
  return `Bonjour, ${prenom} !`;
}

console.log(saluer("Alice")); // "Bonjour, Alice !"
console.log(saluer("Bob"));   // "Bonjour, Bob !"
```

### Expression de fonction et fonction fléchée

```javascript
// Expression de fonction
const multiplier = function(a, b) {
  return a * b;
};

// Fonction fléchée (arrow function) — syntaxe moderne
const multiplier = (a, b) => {
  return a * b;
};

// Forme concise (retour implicite)
const multiplier = (a, b) => a * b;

console.log(multiplier(4, 5)); // 20
```

### Paramètres et valeurs par défaut

```javascript
function creerMessage(nom, role = "utilisateur") {
  return `${nom} est connecté en tant que ${role}`;
}

console.log(creerMessage("Alice", "admin")); // "Alice est connecté en tant que admin"
console.log(creerMessage("Bob"));            // "Bob est connecté en tant que utilisateur"
```

### Portée des variables (scope)

```javascript
const globale = "je suis globale"; // accessible partout

function maFonction() {
  const locale = "je suis locale"; // accessible uniquement dans maFonction
  console.log(globale); // OK
  console.log(locale);  // OK
}

maFonction();
// console.log(locale); // ERREUR : locale n'existe pas ici
```

---

## 7. Les Tableaux

Un tableau (array) est une liste ordonnée de valeurs.

```javascript
// Créer un tableau
const fruits = ["pomme", "banane", "cerise"];
const nombres = [1, 2, 3, 4, 5];
const mixte = [42, "texte", true, null]; // peut contenir des types différents

// Accéder aux éléments (index commence à 0)
console.log(fruits[0]); // "pomme"
console.log(fruits[2]); // "cerise"
console.log(fruits[fruits.length - 1]); // "cerise" (dernier élément)

// Modifier un élément
fruits[1] = "mangue";
console.log(fruits); // ["pomme", "mangue", "cerise"]

// Propriété length
console.log(fruits.length); // 3
```

### Méthodes essentielles

```javascript
const fruits = ["pomme", "banane", "cerise"];

// Ajouter / Supprimer
fruits.push("datte");         // Ajoute à la fin → ["pomme", "banane", "cerise", "datte"]
fruits.pop();                  // Supprime le dernier → ["pomme", "banane", "cerise"]
fruits.unshift("abricot");    // Ajoute au début → ["abricot", "pomme", "banane", "cerise"]
fruits.shift();                // Supprime le premier → ["pomme", "banane", "cerise"]

// Rechercher
console.log(fruits.includes("banane")); // true
console.log(fruits.indexOf("cerise"));  // 2 (-1 si non trouvé)

// Transformer
const majuscules = fruits.map(f => f.toUpperCase()); // ["POMME", "BANANE", "CERISE"]
const longs = fruits.filter(f => f.length > 5);      // ["banane", "cerise"]
const total = [1,2,3,4].reduce((acc, n) => acc + n, 0); // 10

// Parcourir
fruits.forEach(fruit => console.log(fruit));

// Trier
const nombres = [3, 1, 4, 1, 5, 9, 2, 6];
nombres.sort((a, b) => a - b); // [1, 1, 2, 3, 4, 5, 6, 9]

// Extraire une partie
const tranche = fruits.slice(0, 2); // ["pomme", "banane"]

// Vérifier
const tousLongs = fruits.every(f => f.length > 3);   // true
const auMoinsUn = fruits.some(f => f.startsWith("b")); // true
```

---

## 8. Les Objets

Un objet regroupe des **propriétés** (données) et des **méthodes** (fonctions) liées à un même concept.

```javascript
// Créer un objet
const utilisateur = {
  id: 1,
  nom: "Alice",
  email: "alice@exemple.com",
  age: 25,
  estActif: true
};

// Accéder aux propriétés
console.log(utilisateur.nom);       // "Alice" (notation pointée)
console.log(utilisateur["email"]);  // "alice@exemple.com" (notation crochets)

// Modifier une propriété
utilisateur.age = 26;

// Ajouter une propriété
utilisateur.ville = "Paris";

// Supprimer une propriété
delete utilisateur.estActif;

// Vérifier l'existence d'une propriété
console.log("nom" in utilisateur);  // true
console.log(utilisateur.hasOwnProperty("age")); // true
```

### Objets avec méthodes

```javascript
const compteur = {
  valeur: 0,

  incrementer() {
    this.valeur++;
  },

  decrementer() {
    this.valeur--;
  },

  afficher() {
    console.log(`Valeur actuelle : ${this.valeur}`);
  }
};

compteur.incrementer();
compteur.incrementer();
compteur.incrementer();
compteur.afficher(); // "Valeur actuelle : 3"
compteur.decrementer();
compteur.afficher(); // "Valeur actuelle : 2"
```

### Parcourir un objet

```javascript
const produit = { nom: "Clavier", prix: 89.99, stock: 15 };

// for...in : parcourir les clés
for (const cle in produit) {
  console.log(`${cle} : ${produit[cle]}`);
}

// Object.keys / values / entries
console.log(Object.keys(produit));    // ["nom", "prix", "stock"]
console.log(Object.values(produit));  // ["Clavier", 89.99, 15]
console.log(Object.entries(produit)); // [["nom","Clavier"], ["prix",89.99], ["stock",15]]
```

---

## 9. Gestion des Erreurs

```javascript
// try/catch : intercepter les erreurs
try {
  const resultat = 10 / 0;
  console.log(resultat); // Infinity (pas d'erreur en JS)

  JSON.parse("texte invalide"); // Lance une SyntaxError
} catch (erreur) {
  console.error("Une erreur est survenue :", erreur.message);
} finally {
  console.log("Ce bloc s'exécute toujours");
}

// Lancer une erreur personnalisée
function diviser(a, b) {
  if (b === 0) {
    throw new Error("Division par zéro impossible");
  }
  return a / b;
}

try {
  console.log(diviser(10, 2));  // 5
  console.log(diviser(10, 0));  // Lance l'erreur
} catch (e) {
  console.error(e.message); // "Division par zéro impossible"
}
```

---

## Récapitulatif

| Concept | Exemple rapide |
|---------|---------------|
| Variable | `const x = 5;` |
| Condition | `if (x > 0) { ... } else { ... }` |
| Boucle | `for (let i = 0; i < 10; i++) { ... }` |
| Fonction | `const f = (a, b) => a + b;` |
| Tableau | `const t = [1, 2, 3]; t.map(n => n * 2);` |
| Objet | `const o = { nom: "Alice" }; o.nom;` |
| Erreur | `try { ... } catch (e) { ... }` |

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
