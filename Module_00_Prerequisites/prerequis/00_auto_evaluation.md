# Auto-évaluation des Prérequis

> **Durée estimée** : 45 minutes | **Objectif** : Identifier vos lacunes avant de commencer

---

## Comment utiliser ce fichier

1. Répondez à chaque question **sans aide extérieure** (pas de Google, pas de documentation)
2. Notez votre réponse ou cochez votre niveau de confiance
3. Consultez la **grille de correction** en bas de ce fichier
4. Suivez les **recommandations** pour savoir quels modules réviser

---

## Domaine 1 — Programmation de Base

### Q1. Qu'affiche ce code ?
```javascript
let x = 5;
let y = 3;
console.log(x > y ? "A" : "B");
```
Votre réponse : ______

### Q2. Qu'affiche ce code ?
```javascript
function calculer(a, b) {
  return a * 2 + b;
}
console.log(calculer(3, 4));
```
Votre réponse : ______

### Q3. Qu'affiche cette boucle ?
```javascript
let resultat = 0;
for (let i = 1; i <= 4; i++) {
  resultat += i;
}
console.log(resultat);
```
Votre réponse : ______

### Q4. Quelle est la valeur de `fruits[2]` ?
```javascript
const fruits = ["pomme", "banane", "cerise", "datte"];
```
Votre réponse : ______

### Q5. Qu'affiche ce code ?
```javascript
const personne = { nom: "Alice", age: 25 };
personne.age = 26;
console.log(personne.nom + " a " + personne.age + " ans");
```
Votre réponse : ______

---

## Domaine 2 — HTML / CSS

### Q6. Quelle balise HTML est utilisée pour créer un lien hypertexte ?
Votre réponse : ______

### Q7. Quelle est la différence entre `<div>` et `<span>` ?
Votre réponse : ______

### Q8. Que fait cette règle CSS ?
```css
.conteneur {
  display: flex;
  justify-content: center;
}
```
Votre réponse : ______

### Q9. Comment appliquer un style CSS uniquement sur les écrans de moins de 768px de large ?
Votre réponse : ______

### Q10. Quelle propriété CSS contrôle l'espace **entre** la bordure et le contenu d'un élément ?
Votre réponse : ______

---

## Domaine 3 — JavaScript

### Q11. Quelle est la différence entre `let` et `const` ?
Votre réponse : ______

### Q12. Qu'affiche ce code ?
```javascript
const nombres = [1, 2, 3, 4, 5];
const doubles = nombres.map(n => n * 2);
console.log(doubles);
```
Votre réponse : ______

### Q13. Comment sélectionner l'élément HTML avec l'id `"monBouton"` en JavaScript ?
Votre réponse : ______

### Q14. Qu'est-ce qu'une Promise en JavaScript ? Donnez un exemple d'utilisation.
Votre réponse : ______

### Q15. Qu'affiche ce code ?
```javascript
async function saluer() {
  return "Bonjour !";
}
saluer().then(msg => console.log(msg));
```
Votre réponse : ______

---

## Domaine 4 — SQL

### Q16. Écrivez une requête pour récupérer tous les utilisateurs dont la ville est "Paris".
Table : `utilisateurs` (colonnes : `id`, `nom`, `email`, `ville`)

Votre réponse : ______

### Q17. Quelle est la différence entre `INNER JOIN` et `LEFT JOIN` ?
Votre réponse : ______

### Q18. Qu'affiche cette requête ?
```sql
SELECT ville, COUNT(*) AS nb
FROM utilisateurs
GROUP BY ville
ORDER BY nb DESC;
```
Votre réponse : ______

### Q19. Comment insérer un nouvel utilisateur dans la table `utilisateurs` ?
Votre réponse : ______

### Q20. Qu'est-ce que la clause `HAVING` ? En quoi diffère-t-elle de `WHERE` ?
Votre réponse : ______

---

## Domaine 5 — Terminal / Ligne de commande

### Q21. Quelle commande affiche le répertoire courant ?
Votre réponse : ______

### Q22. Comment créer un dossier `mon-projet` et y accéder en une suite de commandes ?
Votre réponse : ______

### Q23. Quelle commande permet de chercher le mot "erreur" dans tous les fichiers `.log` du répertoire courant ?
Votre réponse : ______

### Q24. Que fait cette commande ?
```bash
ls -la | grep ".java"
```
Votre réponse : ______

### Q25. Comment afficher les 20 dernières lignes d'un fichier `app.log` en temps réel ?
Votre réponse : ______

---

---

## Domaine 6 — Java Bases

### Q26. Quelle est la différence entre `int` et `Integer` en Java ?
Votre réponse : ______

### Q27. Qu'affiche ce code Java ?
```java
int a = 10, b = 3;
System.out.println(a / b);
System.out.println((double) a / b);
```
Votre réponse : ______

### Q28. Comment créer une liste dynamique de chaînes en Java et y ajouter "Alice" ?
Votre réponse : ______

### Q29. Quelle est la différence entre `==` et `.equals()` pour comparer deux `String` en Java ?
Votre réponse : ______

### Q30. Qu'affiche ce code Java ?
```java
String s = "Formation Java";
System.out.println(s.substring(0, 9).toUpperCase());
```
Votre réponse : ______

---

## Domaine 7 — TypeScript

### Q31. Quelle est la différence principale entre TypeScript et JavaScript ?
Votre réponse : ______

### Q32. Qu'est-ce qu'une `interface` en TypeScript ? Donnez un exemple.
Votre réponse : ______

### Q33. Qu'affiche ce code TypeScript, et pourquoi ?
```typescript
function saluer(nom: string, titre?: string): string {
    return titre ? `Bonjour ${titre} ${nom}` : `Bonjour ${nom}`;
}
console.log(saluer("Alice"));
console.log(saluer("Bob", "Dr."));
```
Votre réponse : ______

### Q34. À quoi sert `Partial<T>` ? Donnez un cas d'usage.
Votre réponse : ______

### Q35. Quelle est la différence entre `unknown` et `any` en TypeScript ?
Votre réponse : ______

---

## Domaine 8 — Programmation Orientée Objet

### Q36. Citez les 4 piliers de la POO et donnez une phrase de définition pour chacun.
Votre réponse : ______

### Q37. Quelle est la différence entre une classe abstraite et une interface ?
Votre réponse : ______

### Q38. Qu'est-ce que le polymorphisme ? Donnez un exemple concret.
Votre réponse : ______

### Q39. Qu'est-ce que le principe SRP (Single Responsibility Principle) ?
Votre réponse : ______

### Q40. Quelle est la différence entre héritage et composition ? Quand préférer la composition ?
Votre réponse : ______

---

## Grille de Correction

### Domaine 1 — Programmation de Base

| Question | Réponse attendue |
|----------|-----------------|
| Q1 | `A` (car 5 > 3 est vrai, l'opérateur ternaire retourne "A") |
| Q2 | `10` (3 × 2 + 4 = 10) |
| Q3 | `10` (1+2+3+4 = 10) |
| Q4 | `"cerise"` (les tableaux commencent à l'index 0) |
| Q5 | `Alice a 26 ans` |

### Domaine 2 — HTML / CSS

| Question | Réponse attendue |
|----------|-----------------|
| Q6 | `<a href="...">` |
| Q7 | `<div>` est un élément de bloc (prend toute la largeur), `<span>` est un élément inline (dans le flux du texte) |
| Q8 | Centre les éléments enfants horizontalement dans le conteneur flex |
| Q9 | `@media (max-width: 768px) { ... }` |
| Q10 | `padding` |

### Domaine 3 — JavaScript

| Question | Réponse attendue |
|----------|-----------------|
| Q11 | `let` peut être réassigné, `const` ne peut pas être réassigné (mais ses propriétés restent mutables pour les objets) |
| Q12 | `[2, 4, 6, 8, 10]` |
| Q13 | `document.getElementById("monBouton")` ou `document.querySelector("#monBouton")` |
| Q14 | Un objet représentant une opération asynchrone future, avec les états pending/fulfilled/rejected. Ex: `fetch(url).then(r => r.json())` |
| Q15 | `Bonjour !` (une fonction async retourne toujours une Promise, `.then()` récupère la valeur résolue) |

### Domaine 4 — SQL

| Question | Réponse attendue |
|----------|-----------------|
| Q16 | `SELECT * FROM utilisateurs WHERE ville = 'Paris';` |
| Q17 | `INNER JOIN` retourne uniquement les lignes qui ont une correspondance dans les deux tables. `LEFT JOIN` retourne toutes les lignes de la table gauche, même sans correspondance (NULL pour les colonnes de droite) |
| Q18 | Le nombre d'utilisateurs par ville, trié du plus grand au plus petit |
| Q19 | `INSERT INTO utilisateurs (nom, email, ville) VALUES ('Nom', 'email@exemple.com', 'Ville');` |
| Q20 | `HAVING` filtre les groupes après un `GROUP BY` (sur des valeurs agrégées), `WHERE` filtre les lignes avant le regroupement |

### Domaine 5 — Terminal

| Question | Réponse attendue |
|----------|-----------------|
| Q21 | `pwd` |
| Q22 | `mkdir mon-projet && cd mon-projet` |
| Q23 | `grep -r "erreur" *.log` ou `grep "erreur" *.log` |
| Q24 | Liste tous les fichiers du répertoire courant (format détaillé, y compris cachés) et filtre ceux contenant ".java" |
| Q25 | `tail -f -n 20 app.log` |

---

### Domaine 6 — Java Bases

| Question | Réponse attendue |
|----------|-----------------|
| Q26 | `int` est un type primitif (stocké directement), `Integer` est un objet wrapper (peut être null, a des méthodes). Java convertit automatiquement entre les deux (autoboxing/unboxing) |
| Q27 | `3` (division entière), puis `3.3333...` (cast en double avant la division) |
| Q28 | `List<String> liste = new ArrayList<>(); liste.add("Alice");` |
| Q29 | `==` compare les références (adresses mémoire) et retourne souvent `false` même pour des chaînes égales. `.equals()` compare le contenu des chaînes (à toujours utiliser) |
| Q30 | `FORMATION` (substring(0,9) extrait "Formation", toUpperCase() le met en majuscules) |

### Domaine 7 — TypeScript

| Question | Réponse attendue |
|----------|-----------------|
| Q31 | TypeScript est un sur-ensemble de JavaScript qui ajoute un système de types statique. Les erreurs de type sont détectées à la compilation, pas à l'exécution. TypeScript est transpilé en JavaScript |
| Q32 | Une interface définit la forme (contrat) d'un objet. Ex: `interface User { id: number; nom: string; }` |
| Q33 | `Bonjour Alice` puis `Bonjour Dr. Bob` — `titre` est optionnel (`?`), si absent l'opérateur ternaire retourne la forme simple |
| Q34 | `Partial<T>` rend toutes les propriétés d'un type optionnelles. Utile pour les mises à jour partielles : `function update(id: number, data: Partial<User>)` |
| Q35 | `any` désactive totalement la vérification de types (dangereux). `unknown` force à vérifier le type avant de l'utiliser (sûr) |

### Domaine 8 — POO

| Question | Réponse attendue |
|----------|-----------------|
| Q36 | **Encapsulation** : regrouper données + méthodes, protéger l'état interne. **Héritage** : une classe hérite des attributs/méthodes d'une autre. **Polymorphisme** : même interface, comportements différents selon le type réel. **Abstraction** : masquer la complexité derrière une interface claire |
| Q37 | Classe abstraite : peut avoir des attributs, méthodes concrètes, une seule par héritage. Interface : uniquement des contrats (méthodes), une classe peut en implémenter plusieurs. Interface = "peut faire X", Classe abstraite = "est un X avec du code commun" |
| Q38 | Même code peut traiter des objets de types différents via un type parent commun. Ex: `List<Animal> animaux` peut contenir `Chien` et `Chat`, et `animal.sePresenter()` appelle la bonne version |
| Q39 | Une classe ne doit avoir qu'une seule raison de changer = une seule responsabilité. Ex: une classe `UserService` ne doit pas gérer aussi l'envoi d'emails |
| Q40 | Héritage = "est-un" (Chien EST un Animal). Composition = "a-un" (Voiture A UN moteur). Préférer la composition : moins de couplage, plus flexible, évite la hiérarchie rigide |

---

## Recommandations

Comptez votre score par domaine (1 point par bonne réponse, 5 points max par domaine) :

| Score | Recommandation |
|-------|---------------|
| **5/5** | Vous maîtrisez ce domaine. Vous pouvez passer directement au Module 01. |
| **3-4/5** | Quelques lacunes. Parcourez le `cours.md` en diagonale, faites les exercices avancés. |
| **1-2/5** | Bases fragiles. Lisez le `cours.md` en entier et faites tous les exercices. |
| **0/5** | Ce domaine vous est inconnu. Prenez le temps de bien étudier le module avant de continuer. |

### Modules à réviser en priorité

| Domaine | Module |
|---------|--------|
| Programmation de Base | [01_programmation_base/cours.md](./01_programmation_base/cours.md) |
| HTML / CSS | [02_html_css/cours.md](./02_html_css/cours.md) |
| JavaScript | [03_javascript/cours.md](./03_javascript/cours.md) |
| SQL | [04_sql/cours.md](./04_sql/cours.md) |
| Terminal | [05_terminal/cours.md](./05_terminal/cours.md) |
| Java Bases | [06_java_base/cours.md](./06_java_base/cours.md) |
| TypeScript | [07_typescript/cours.md](./07_typescript/cours.md) |
| POO | [08_poo/cours.md](./08_poo/cours.md) |

---

**Une fois tous les modules nécessaires révisés**, retournez au [Module 00 — cours principal](../cours.md).
