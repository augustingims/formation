# Module Prérequis 07 — TypeScript

> **Durée estimée** : 3 heures | **Version** : TypeScript 5.x | **Niveau** : Débutant (connaître JavaScript)
> **Prérequis** : Module 03 (JavaScript)

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Comprendre pourquoi TypeScript existe et ce qu'il apporte
- Typer des variables, paramètres de fonctions et valeurs de retour
- Utiliser les interfaces et les types personnalisés
- Travailler avec les classes TypeScript
- Utiliser les génériques de base
- Comprendre les types utilitaires courants (`Partial`, `Required`, `Pick`, `Omit`)

---

## 1. Pourquoi TypeScript ?

JavaScript est **dynamiquement typé** : une variable peut changer de type à tout moment. Cela facilite les erreurs qui ne se détectent qu'à l'exécution.

```javascript
// JavaScript : aucune erreur à l'écriture
function calculerTTC(prix) {
    return prix * 1.20;
}
calculerTTC("89.99"); // "89.9989.9989.99..." — bug silencieux !
calculerTTC(undefined); // NaN — bug silencieux !
```

TypeScript ajoute un **système de types statique** : les erreurs sont détectées à la compilation, avant même d'exécuter le code.

```typescript
// TypeScript : erreur détectée immédiatement
function calculerTTC(prix: number): number {
    return prix * 1.20;
}
calculerTTC("89.99"); // ERREUR de compilation : Argument of type 'string' is not assignable to parameter of type 'number'
calculerTTC(89.99);   // OK : 107.988
```

TypeScript est un **sur-ensemble de JavaScript** : tout code JavaScript valide est du TypeScript valide. TypeScript est compilé (transpilé) vers JavaScript.

---

## 2. Installation et Compilation

```bash
# Installer TypeScript globalement
npm install -g typescript

# Vérifier la version
tsc --version

# Compiler un fichier
tsc fichier.ts
# Produit : fichier.js

# Compiler en mode watch (recompile à chaque sauvegarde)
tsc --watch fichier.ts

# Initialiser un projet TypeScript
tsc --init
# Crée : tsconfig.json
```

### tsconfig.json minimal

```json
{
  "compilerOptions": {
    "target": "ES2022",         // Version JavaScript cible
    "module": "ESNext",          // Système de modules
    "strict": true,              // Active toutes les vérifications strictes
    "outDir": "./dist",          // Dossier de sortie
    "rootDir": "./src",          // Dossier source
    "esModuleInterop": true      // Compatibilité imports
  }
}
```

---

## 3. Les Types de Base

```typescript
// Types primitifs
let age: number = 25;
let nom: string = "Alice";
let estActif: boolean = true;

// Null et Undefined
let valeurNull: null = null;
let valeurUndef: undefined = undefined;

// Any : désactive la vérification de type (à éviter)
let nimporte: any = 42;
nimporte = "texte";   // Pas d'erreur
nimporte = true;      // Pas d'erreur

// Unknown : type sûr pour les valeurs inconnues
let inconnu: unknown = fetchData();
if (typeof inconnu === "string") {
    console.log(inconnu.toUpperCase()); // TypeScript sait que c'est une string ici
}

// Never : pour les fonctions qui ne retournent jamais
function echouer(message: string): never {
    throw new Error(message);
}

// Void : pour les fonctions sans valeur de retour
function afficher(message: string): void {
    console.log(message);
    // pas de return
}
```

### Inférence de type

TypeScript déduit souvent le type automatiquement :

```typescript
let compteur = 0;        // TypeScript infère : number
let prenom = "Alice";    // TypeScript infère : string
let actif = true;        // TypeScript infère : boolean

const PI = 3.14159;      // TypeScript infère : 3.14159 (type littéral)

// La plupart du temps, l'annotation de type est superflue pour les variables simples
// Utile pour : paramètres de fonctions, valeurs de retour, déclarations complexes
```

---

## 4. Types Complexes

### Tableaux

```typescript
// Notation avec crochets
let notes: number[] = [18, 14, 12, 16];
let prenoms: string[] = ["Alice", "Bob", "Claire"];

// Notation générique
let notes: Array<number> = [18, 14, 12];

// Tableau de types mixtes : tuple (longueur et types fixes)
let coordonnees: [number, number] = [48.8566, 2.3522]; // latitude, longitude
let entree: [string, number] = ["Alice", 25];
console.log(entree[0]); // "Alice"
console.log(entree[1]); // 25
```

### Union de types

```typescript
// Une variable peut avoir plusieurs types possibles
let identifiant: number | string;
identifiant = 42;       // OK
identifiant = "abc123"; // OK
identifiant = true;     // ERREUR

// Fonction acceptant plusieurs types
function formaterIdentifiant(id: number | string): string {
    if (typeof id === "number") {
        return `ID-${id.toString().padStart(5, '0')}`; // ID-00042
    }
    return id.toUpperCase(); // ABC123
}

// Types nullables
let email: string | null = null;
email = "alice@exemple.com"; // OK
```

### Types littéraux

```typescript
// Restreindre les valeurs possibles
type Direction = "nord" | "sud" | "est" | "ouest";
type Statut = "EN_ATTENTE" | "LIVREE" | "ANNULEE";
type Note = 1 | 2 | 3 | 4 | 5;

let direction: Direction = "nord"; // OK
direction = "haut"; // ERREUR : "haut" n'est pas assignable à Direction

function expédier(statut: Statut): void {
    console.log("Statut :", statut);
}
expédier("LIVREE");    // OK
expédier("INCONNU");  // ERREUR
```

---

## 5. Interfaces

Les interfaces définissent la **forme** d'un objet : ses propriétés et leurs types.

```typescript
// Définir une interface
interface Utilisateur {
    id: number;
    nom: string;
    email: string;
    age?: number;          // Propriété optionnelle (?)
    readonly createdAt: Date; // Propriété en lecture seule
}

// Utiliser l'interface
const alice: Utilisateur = {
    id: 1,
    nom: "Alice Dupont",
    email: "alice@exemple.com",
    createdAt: new Date()
};

// alice.createdAt = new Date(); // ERREUR : propriété readonly

// Interface avec méthodes
interface Calculable {
    calculerTotal(): number;
    appliquerRemise(pct: number): void;
}

// Étendre une interface
interface Admin extends Utilisateur {
    role: "ADMIN" | "SUPER_ADMIN";
    permissions: string[];
}

const admin: Admin = {
    id: 1,
    nom: "Bob",
    email: "bob@exemple.com",
    createdAt: new Date(),
    role: "ADMIN",
    permissions: ["LIRE", "ECRIRE", "SUPPRIMER"]
};
```

### Interface vs Type

```typescript
// interface : pour décrire la forme d'un objet, extensible
interface Produit {
    nom: string;
    prix: number;
}

// type : plus flexible, peut représenter n'importe quel type
type PrixOuTexte = number | string;
type ProduitAvecId = Produit & { id: number }; // Intersection

// Les deux sont souvent interchangeables pour les objets
// Convention Angular/TypeScript : interface pour les objets, type pour les unions/alias
```

---

## 6. Fonctions Typées

```typescript
// Typage complet
function additionner(a: number, b: number): number {
    return a + b;
}

// Paramètre optionnel
function saluer(nom: string, titre?: string): string {
    if (titre) return `Bonjour, ${titre} ${nom}`;
    return `Bonjour, ${nom}`;
}
saluer("Alice");           // "Bonjour, Alice"
saluer("Alice", "Dr.");    // "Bonjour, Dr. Alice"

// Valeur par défaut
function creerUtilisateur(nom: string, role: string = "USER"): object {
    return { nom, role };
}

// Rest parameters
function somme(...nombres: number[]): number {
    return nombres.reduce((acc, n) => acc + n, 0);
}
somme(1, 2, 3, 4, 5); // 15

// Type d'une fonction
type Operation = (a: number, b: number) => number;

const multiplier: Operation = (a, b) => a * b;
const diviser: Operation = (a, b) => a / b;

// Surcharge de fonctions (overloading)
function traiter(valeur: string): string;
function traiter(valeur: number): number;
function traiter(valeur: string | number): string | number {
    if (typeof valeur === "string") return valeur.toUpperCase();
    return valeur * 2;
}
```

---

## 7. Classes TypeScript

```typescript
class Produit {
    // Propriétés typées
    private readonly id: number;
    private nom: string;
    private prix: number;
    protected stock: number;

    // Constructeur
    constructor(id: number, nom: string, prix: number, stock: number = 0) {
        this.id = id;
        this.nom = nom;
        this.prix = prix;
        this.stock = stock;
    }

    // Getters / Setters
    get nomProduit(): string {
        return this.nom;
    }

    set nomProduit(valeur: string) {
        if (valeur.length < 2) throw new Error("Nom trop court");
        this.nom = valeur;
    }

    get prixTTC(): number {
        return this.prix * 1.20;
    }

    // Méthodes
    appliquerRemise(pct: number): void {
        this.prix = this.prix * (1 - pct / 100);
    }

    toString(): string {
        return `Produit[id=${this.id}, nom=${this.nom}, prix=${this.prix.toFixed(2)}€]`;
    }
}

// Raccourci constructeur (parameter properties)
class ProduitConcis {
    constructor(
        private readonly id: number,
        private nom: string,
        public prix: number
    ) {}
}

// Utilisation
const clavier = new Produit(1, "Clavier mécanique", 89.99, 15);
console.log(clavier.nomProduit);   // "Clavier mécanique"
console.log(clavier.prixTTC);      // 107.988
clavier.appliquerRemise(10);
console.log(clavier.toString());
```

### Héritage

```typescript
class ProduitNumerique extends Produit {
    private licenceKey: string;

    constructor(id: number, nom: string, prix: number, licenceKey: string) {
        super(id, nom, prix, 999); // Appel du constructeur parent
        this.licenceKey = licenceKey;
    }

    // Surcharger une méthode
    override toString(): string {
        return `${super.toString()}, licence=${this.licenceKey}`;
    }

    genererLicence(): string {
        return `LIC-${this.licenceKey}-${Date.now()}`;
    }
}

const logiciel = new ProduitNumerique(2, "IDE Pro", 149, "JAVA");
console.log(logiciel.genererLicence());
```

---

## 8. Génériques

Les génériques permettent d'écrire du code **réutilisable pour plusieurs types**.

```typescript
// Fonction générique : fonctionne avec n'importe quel type
function premier<T>(tableau: T[]): T | undefined {
    return tableau[0];
}

premier([1, 2, 3]);           // number
premier(["a", "b", "c"]);     // string
premier([true, false]);       // boolean

// Interface générique
interface Reponse<T> {
    data: T;
    status: number;
    message: string;
}

const repUtilisateur: Reponse<Utilisateur> = {
    data: { id: 1, nom: "Alice", email: "alice@exemple.com", createdAt: new Date() },
    status: 200,
    message: "OK"
};

const repListe: Reponse<Utilisateur[]> = {
    data: [],
    status: 200,
    message: "OK"
};

// Classe générique : conteneur typé
class File<T> {
    private elements: T[] = [];

    enfiler(element: T): void {
        this.elements.push(element);
    }

    defiler(): T | undefined {
        return this.elements.shift();
    }

    get taille(): number {
        return this.elements.length;
    }
}

const fileNombres = new File<number>();
fileNombres.enfiler(1);
fileNombres.enfiler(2);
console.log(fileNombres.defiler()); // 1
```

---

## 9. Types Utilitaires (Utility Types)

TypeScript fournit des types utilitaires intégrés très utilisés en Angular.

```typescript
interface Utilisateur {
    id: number;
    nom: string;
    email: string;
    age: number;
    ville: string;
}

// Partial<T> : toutes les propriétés deviennent optionnelles
type MiseAJourUtilisateur = Partial<Utilisateur>;
// { id?: number, nom?: string, email?: string, ... }

function mettreAJour(id: number, donnees: Partial<Utilisateur>): void {
    // donnees peut ne contenir que les champs modifiés
}
mettreAJour(1, { ville: "Lyon" }); // OK — seule la ville est modifiée

// Required<T> : toutes les propriétés deviennent requises
type UtilisateurComplet = Required<Utilisateur>;

// Readonly<T> : toutes les propriétés deviennent en lecture seule
type UtilisateurImmuable = Readonly<Utilisateur>;

// Pick<T, K> : sélectionner certaines propriétés
type UtilisateurPublic = Pick<Utilisateur, "id" | "nom">;
// { id: number, nom: string }

// Omit<T, K> : exclure certaines propriétés
type UtilisateurSansId = Omit<Utilisateur, "id">;
// { nom: string, email: string, age: number, ville: string }

type NouvelUtilisateur = Omit<Utilisateur, "id">; // Pour la création (pas encore d'id)

// Record<K, V> : créer un objet avec des clés et valeurs typées
type ScoresParMatiere = Record<string, number>;
const scores: ScoresParMatiere = {
    Java: 18,
    Angular: 15,
    SQL: 12
};

// Exclude<T, U> : exclure des types d'une union
type StatutActif = Exclude<"EN_ATTENTE" | "LIVREE" | "ANNULEE", "ANNULEE">;
// "EN_ATTENTE" | "LIVREE"
```

---

## 10. Modules TypeScript

```typescript
// ============ types/utilisateur.ts ============
export interface Utilisateur {
    id: number;
    nom: string;
    email: string;
}

export type Role = "ADMIN" | "USER" | "MODERATEUR";

// ============ services/utilisateur.service.ts ============
import { Utilisateur, Role } from '../types/utilisateur';

export class UtilisateurService {
    private utilisateurs: Utilisateur[] = [];

    ajouter(utilisateur: Utilisateur): void {
        this.utilisateurs.push(utilisateur);
    }

    trouverParId(id: number): Utilisateur | undefined {
        return this.utilisateurs.find(u => u.id === id);
    }
}

// Export par défaut
export default UtilisateurService;

// ============ app.ts ============
import UtilisateurService from './services/utilisateur.service';
import { Utilisateur } from './types/utilisateur';

const service = new UtilisateurService();
service.ajouter({ id: 1, nom: "Alice", email: "alice@exemple.com" });
```

---

## Récapitulatif — JavaScript vs TypeScript

```typescript
// JavaScript                         TypeScript
let age = 25;                      // let age: number = 25;
function f(a, b) { return a+b; }   // function f(a: number, b: number): number { return a+b; }
const obj = { nom: "Alice" };      // const obj: { nom: string } = { nom: "Alice" };
                                   // ou : interface Obj { nom: string }

// Avantages TypeScript :
// ✓ Erreurs détectées à la compilation (pas à l'exécution)
// ✓ Autocomplétion intelligente dans l'IDE
// ✓ Refactoring plus sûr (renommer, déplacer...)
// ✓ Documentation intégrée dans le code
// ✓ Indispensable pour Angular
```

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
