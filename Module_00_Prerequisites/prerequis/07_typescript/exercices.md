# Exercices — TypeScript

> **Prérequis** : Avoir lu [cours.md](./cours.md) + Node.js installé
> **Comment tester** : `tsc exercice.ts && node exercice.js` ou utiliser [TypeScript Playground](https://www.typescriptlang.org/play)

---

## Exercice 1 — Typer des Fonctions Existantes

**Objectif** : Convertir du code JavaScript en TypeScript typé.

Convertissez ces fonctions JavaScript en TypeScript avec un typage strict :

```javascript
// À convertir en TypeScript :

function calculerRemise(prix, pourcentage) {
    if (pourcentage < 0 || pourcentage > 100) {
        throw new Error("Pourcentage invalide");
    }
    return prix * (1 - pourcentage / 100);
}

function filtrerParVille(utilisateurs, ville) {
    return utilisateurs.filter(u => u.ville === ville);
}

function grouperParStatut(commandes) {
    return commandes.reduce((groupes, commande) => {
        const statut = commande.statut;
        if (!groupes[statut]) groupes[statut] = [];
        groupes[statut].push(commande);
        return groupes;
    }, {});
}
```

**Attendu :**
- Définir les interfaces nécessaires (`Utilisateur`, `Commande`)
- Typer tous les paramètres et valeurs de retour
- Utiliser les types littéraux pour le statut de commande

<details>
<summary>Solution</summary>

```typescript
interface Utilisateur {
    id: number;
    nom: string;
    email: string;
    ville: string;
}

type StatutCommande = "EN_ATTENTE" | "LIVREE" | "ANNULEE" | "EXPEDIEE";

interface Commande {
    id: number;
    utilisateurId: number;
    montant: number;
    statut: StatutCommande;
}

function calculerRemise(prix: number, pourcentage: number): number {
    if (pourcentage < 0 || pourcentage > 100) {
        throw new Error(`Pourcentage invalide : ${pourcentage}`);
    }
    return prix * (1 - pourcentage / 100);
}

function filtrerParVille(utilisateurs: Utilisateur[], ville: string): Utilisateur[] {
    return utilisateurs.filter(u => u.ville === ville);
}

function grouperParStatut(commandes: Commande[]): Record<StatutCommande, Commande[]> {
    return commandes.reduce((groupes, commande) => {
        const statut = commande.statut;
        if (!groupes[statut]) groupes[statut] = [];
        groupes[statut].push(commande);
        return groupes;
    }, {} as Record<StatutCommande, Commande[]>);
}

// Tests
const utilisateurs: Utilisateur[] = [
    { id: 1, nom: "Alice", email: "alice@ex.com", ville: "Paris" },
    { id: 2, nom: "Bob",   email: "bob@ex.com",   ville: "Lyon" },
    { id: 3, nom: "Claire",email: "claire@ex.com", ville: "Paris" }
];

console.log(calculerRemise(100, 20));             // 80
console.log(filtrerParVille(utilisateurs, "Paris").map(u => u.nom)); // ["Alice", "Claire"]

const commandes: Commande[] = [
    { id: 1, utilisateurId: 1, montant: 89.99, statut: "LIVREE" },
    { id: 2, utilisateurId: 1, montant: 299.99, statut: "EN_ATTENTE" },
    { id: 3, utilisateurId: 2, montant: 49.99, statut: "LIVREE" }
];
console.log(grouperParStatut(commandes));
```
</details>

---

## Exercice 2 — Interfaces et Types Utilitaires

**Objectif** : Modéliser un domaine métier avec des interfaces et utiliser les utility types.

Modélisez un système de bibliothèque :

```typescript
// Créez les interfaces pour :
// - Livre (id, titre, auteur, annee, genre, disponible)
// - Membre (id, nom, email, dateInscription, livresEmpruntes: id[])
// - Emprunt (id, livreId, membreId, dateEmprunt, dateRetourPrevu, dateRetourEffectif?)

// Puis créez des types dérivés avec les utility types :
// - NouveauLivre : Livre sans id
// - MiseAJourLivre : toutes les propriétés de Livre optionnelles sauf id
// - LivrePublic : seulement titre, auteur, annee, genre
// - MembreSansEmprunts : Membre sans livresEmpruntes
```

<details>
<summary>Solution</summary>

```typescript
type Genre = "Roman" | "Science-Fiction" | "Histoire" | "Technique" | "Philosophie";

interface Livre {
    id: number;
    titre: string;
    auteur: string;
    annee: number;
    genre: Genre;
    disponible: boolean;
}

interface Membre {
    id: number;
    nom: string;
    email: string;
    dateInscription: Date;
    livresEmpruntes: number[];
}

interface Emprunt {
    id: number;
    livreId: number;
    membreId: number;
    dateEmprunt: Date;
    dateRetourPrevu: Date;
    dateRetourEffectif?: Date; // optionnel : null si pas encore rendu
}

// Types dérivés
type NouveauLivre = Omit<Livre, "id">;
type MiseAJourLivre = Pick<Livre, "id"> & Partial<Omit<Livre, "id">>;
type LivrePublic = Pick<Livre, "titre" | "auteur" | "annee" | "genre">;
type MembreSansEmprunts = Omit<Membre, "livresEmpruntes">;

// Test des types
const nouveauLivre: NouveauLivre = {
    titre: "Clean Code",
    auteur: "Robert C. Martin",
    annee: 2008,
    genre: "Technique",
    disponible: true
};

const misaAJour: MiseAJourLivre = {
    id: 1,
    disponible: false  // Seul ce champ change
};

const livrePublic: LivrePublic = {
    titre: "Clean Code",
    auteur: "Robert C. Martin",
    annee: 2008,
    genre: "Technique"
    // pas de id ni disponible
};

console.log(nouveauLivre);
console.log(misaAJour);
console.log(livrePublic);
```
</details>

---

## Exercice 3 — Classe Générique

**Objectif** : Écrire et utiliser une classe générique.

Implémentez une classe générique `Depot<T>` (dépôt/repository) qui peut stocker n'importe quel type d'objet ayant un `id: number`.

```typescript
// Interface de contrainte
interface Identifiable {
    id: number;
}

class Depot<T extends Identifiable> {
    // 1. sauvegarder(item: T): void — ajoute ou met à jour
    // 2. trouverParId(id: number): T | undefined
    // 3. trouverTous(): T[]
    // 4. supprimer(id: number): boolean — retourne true si supprimé
    // 5. compter(): number
    // 6. filtrer(predicat: (item: T) => boolean): T[]
}
```

Testez avec `Utilisateur` et `Produit`.

<details>
<summary>Solution</summary>

```typescript
interface Identifiable {
    id: number;
}

class Depot<T extends Identifiable> {
    private stockage: Map<number, T> = new Map();

    sauvegarder(item: T): void {
        this.stockage.set(item.id, item);
    }

    trouverParId(id: number): T | undefined {
        return this.stockage.get(id);
    }

    trouverTous(): T[] {
        return Array.from(this.stockage.values());
    }

    supprimer(id: number): boolean {
        return this.stockage.delete(id);
    }

    compter(): number {
        return this.stockage.size;
    }

    filtrer(predicat: (item: T) => boolean): T[] {
        return this.trouverTous().filter(predicat);
    }
}

// Test avec Utilisateur
interface Utilisateur extends Identifiable {
    nom: string;
    email: string;
    ville: string;
}

const depotUtilisateurs = new Depot<Utilisateur>();
depotUtilisateurs.sauvegarder({ id: 1, nom: "Alice", email: "alice@ex.com", ville: "Paris" });
depotUtilisateurs.sauvegarder({ id: 2, nom: "Bob",   email: "bob@ex.com",   ville: "Lyon" });
depotUtilisateurs.sauvegarder({ id: 3, nom: "Claire",email: "claire@ex.com",ville: "Paris" });

console.log(depotUtilisateurs.trouverParId(2));   // Bob
console.log(depotUtilisateurs.compter());          // 3
console.log(depotUtilisateurs.filtrer(u => u.ville === "Paris").map(u => u.nom)); // ["Alice", "Claire"]

// Test avec Produit
interface Produit extends Identifiable {
    nom: string;
    prix: number;
    stock: number;
}

const depotProduits = new Depot<Produit>();
depotProduits.sauvegarder({ id: 1, nom: "Clavier", prix: 89.99, stock: 15 });
depotProduits.sauvegarder({ id: 2, nom: "Souris",  prix: 49.99, stock: 0 });

const enStock = depotProduits.filtrer(p => p.stock > 0);
console.log(enStock.map(p => p.nom)); // ["Clavier"]
```
</details>

---

## Exercice 4 — API de Réponse Typée

**Objectif** : Utiliser les génériques pour modéliser des réponses HTTP typées, comme on le ferait en Angular avec `HttpClient`.

```typescript
// Créer un type ApiReponse<T> générique représentant :
// - En cas de succès : { success: true, data: T, message?: string }
// - En cas d'erreur  : { success: false, erreur: string, code: number }

// Créer une fonction simulant un appel API :
// async function appelApi<T>(url: string): Promise<ApiReponse<T>>

// Tester avec :
// - Récupérer un utilisateur par son id
// - Récupérer une liste de produits
// - Simuler une erreur 404
```

<details>
<summary>Solution</summary>

```typescript
interface ApiSucces<T> {
    success: true;
    data: T;
    message?: string;
}

interface ApiErreur {
    success: false;
    erreur: string;
    code: number;
}

type ApiReponse<T> = ApiSucces<T> | ApiErreur;

interface Utilisateur {
    id: number;
    nom: string;
    email: string;
}

interface Produit {
    id: number;
    nom: string;
    prix: number;
}

// Simulation de données
const utilisateurs: Utilisateur[] = [
    { id: 1, nom: "Alice", email: "alice@ex.com" },
    { id: 2, nom: "Bob",   email: "bob@ex.com" }
];
const produits: Produit[] = [
    { id: 1, nom: "Clavier", prix: 89.99 },
    { id: 2, nom: "Souris",  prix: 49.99 }
];

async function appelApi<T>(url: string): Promise<ApiReponse<T>> {
    // Simulation de latence réseau
    await new Promise(resolve => setTimeout(resolve, 50));

    if (url.startsWith("/api/utilisateurs/")) {
        const id = parseInt(url.split("/").pop()!);
        const utilisateur = utilisateurs.find(u => u.id === id) as T | undefined;
        if (!utilisateur) return { success: false, erreur: "Utilisateur non trouvé", code: 404 };
        return { success: true, data: utilisateur, message: "OK" };
    }

    if (url === "/api/produits") {
        return { success: true, data: produits as unknown as T };
    }

    return { success: false, erreur: "Route inconnue", code: 404 };
}

// Utilisation avec discrimination de types
async function main() {
    const repUtilisateur = await appelApi<Utilisateur>("/api/utilisateurs/1");
    if (repUtilisateur.success) {
        console.log("Utilisateur :", repUtilisateur.data.nom); // TypeScript sait que data est Utilisateur
    } else {
        console.error("Erreur", repUtilisateur.code, ":", repUtilisateur.erreur);
    }

    const repInconnu = await appelApi<Utilisateur>("/api/utilisateurs/99");
    if (!repInconnu.success) {
        console.error("Erreur", repInconnu.code, ":", repInconnu.erreur); // 404
    }

    const repProduits = await appelApi<Produit[]>("/api/produits");
    if (repProduits.success) {
        repProduits.data.forEach(p => console.log(`${p.nom} : ${p.prix}€`));
    }
}

main();
```
</details>
