# Module 08 — Angular Avancé

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Utiliser Angular Signals pour la réactivité sans RxJS
- Architecturer une application avec NgRx (Store, Actions, Reducers, Selectors, Effects)
- Construire des formulaires complexes avec Reactive Forms, validators personnalisés et FormArray
- Configurer un routeur Angular complet avec guards, lazy loading et routes imbriquées
- Implémenter des intercepteurs HTTP pour JWT, logging, loading et gestion des erreurs
- Appliquer les bonnes pratiques Angular avancées pour des applications en production

---

## 1. Angular Signals (Angular 16+)

### 1.1 Introduction aux Signals

Les Signals sont une nouvelle primitive de réactivité introduite en Angular 16. Ils offrent une alternative plus simple et plus performante à RxJS pour la gestion d'état local.

**Différence clé :**
- **RxJS** : programmation réactive par flux (streams) — adapté aux événements asynchrones, transformations complexes
- **Signals** : valeurs réactives synchrones — adapté à l'état de composant, valeurs dérivées

### 1.2 `signal()` — Signal de base

```typescript
import { Component, signal, computed, effect } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-counter',
  standalone: true,
  imports: [CommonModule],
  template: `
    <h2>Compteur : {{ compteur() }}</h2>
    <p>Double : {{ double() }}</p>
    <p>Message : {{ message() }}</p>
    <button (click)="incrementer()">+1</button>
    <button (click)="decrementer()">-1</button>
    <button (click)="reinitialiser()">Reset</button>
  `
})
export class CounterComponent {

  // signal() : crée un signal avec une valeur initiale
  compteur = signal(0);

  // computed() : signal dérivé d'autres signals
  // Recalculé automatiquement quand compteur() change
  double = computed(() => this.compteur() * 2);

  // Signal conditionnel
  message = computed(() => {
    const val = this.compteur();
    if (val === 0) return 'Zéro';
    if (val > 0) return `Positif : ${val}`;
    return `Négatif : ${val}`;
  });

  constructor() {
    // effect() : déclenché à chaque changement des signals lus à l'intérieur
    effect(() => {
      console.log(`Compteur mis à jour : ${this.compteur()}`);
      // Note : les effets s'exécutent dans le contexte d'injection Angular
    });
  }

  incrementer(): void {
    // Méthode 1 : update() — reçoit la valeur actuelle
    this.compteur.update(val => val + 1);
  }

  decrementer(): void {
    this.compteur.update(val => val - 1);
  }

  reinitialiser(): void {
    // Méthode 2 : set() — définit directement la valeur
    this.compteur.set(0);
  }
}
```

### 1.3 Signals avec des objets

```typescript
import { signal, computed } from '@angular/core';

interface User {
  id: number;
  nom: string;
  email: string;
  age: number;
}

@Component({ ... })
export class UserFormComponent {

  // Signal avec un objet
  user = signal<User>({
    id: 1,
    nom: 'Alice',
    email: 'alice@example.com',
    age: 30
  });

  // Signal avec un tableau
  items = signal<string[]>([]);

  // Computed à partir d'un signal objet
  nomComplet = computed(() => `${this.user().nom} <${this.user().email}>`);
  estMajeur  = computed(() => this.user().age >= 18);

  updateNom(nom: string): void {
    // Pour les objets, utiliser update() avec spread operator
    this.user.update(u => ({ ...u, nom }));
  }

  ajouterItem(item: string): void {
    // Pour les tableaux : ne PAS muter, créer un nouveau tableau
    this.items.update(list => [...list, item]);
  }

  supprimerItem(index: number): void {
    this.items.update(list => list.filter((_, i) => i !== index));
  }
}
```

### 1.4 `toSignal()` et `toObservable()` — Interopérabilité

```typescript
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
import { signal, computed } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { inject } from '@angular/core';

@Component({
  selector: 'app-users',
  standalone: true,
  template: `
    <!-- Utilisation d'un signal converti depuis Observable -->
    @if (users()) {
      @for (user of users()!; track user.id) {
        <li>{{ user.nom }}</li>
      }
    } @else {
      <p>Chargement...</p>
    }
  `
})
export class UsersComponent {

  private http = inject(HttpClient);

  // Conversion Observable → Signal
  // Le composant n'a plus besoin de gérer subscribe/unsubscribe
  users = toSignal(
    this.http.get<User[]>('/api/users'),
    { initialValue: null }
  );

  // Signal local
  searchTerm = signal('');

  // Conversion Signal → Observable (pour les opérateurs RxJS)
  searchTerm$ = toObservable(this.searchTerm);

  constructor() {
    // Utiliser les opérateurs RxJS sur un signal converti
    this.searchTerm$.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(term => this.http.get<User[]>(`/api/users?q=${term}`))
    ).subscribe(results => console.log(results));
  }
}
```

### 1.5 Exemple complet — Formulaire de recherche avec Signals

```typescript
// product-search.component.ts
import {
  Component, signal, computed, effect, inject
} from '@angular/core';
import { FormsModule } from '@angular/forms';
import { CommonModule } from '@angular/common';
import { HttpClient } from '@angular/common/http';
import { toSignal } from '@angular/core/rxjs-interop';
import { switchMap, debounceTime } from 'rxjs/operators';
import { toObservable } from '@angular/core/rxjs-interop';

interface Product {
  id: number;
  nom: string;
  prix: number;
  categorie: string;
}

@Component({
  selector: 'app-product-search',
  standalone: true,
  imports: [CommonModule, FormsModule],
  template: `
    <input
      [(ngModel)]="searchTerm"
      placeholder="Rechercher un produit...">

    <select [(ngModel)]="selectedCategorie">
      <option value="">Toutes catégories</option>
      @for (cat of categories(); track cat) {
        <option [value]="cat">{{ cat }}</option>
      }
    </select>

    <p>{{ filteredProducts().length }} produit(s) trouvé(s)</p>

    @for (product of filteredProducts(); track product.id) {
      <div class="product-card">
        <h3>{{ product.nom }}</h3>
        <p>{{ product.prix | currency:'EUR' }}</p>
      </div>
    } @empty {
      <p>Aucun produit trouvé.</p>
    }
  `
})
export class ProductSearchComponent {

  private http = inject(HttpClient);

  // Signals d'état
  searchTerm        = signal('');
  selectedCategorie = signal('');

  // Chargement des produits depuis l'API
  allProducts = toSignal(
    this.http.get<Product[]>('/api/products'),
    { initialValue: [] as Product[] }
  );

  // Catégories extraites dynamiquement des produits
  categories = computed(() => {
    const unique = new Set(this.allProducts().map(p => p.categorie));
    return Array.from(unique).sort();
  });

  // Filtrage combiné : texte + catégorie
  filteredProducts = computed(() => {
    const term = this.searchTerm().toLowerCase();
    const cat  = this.selectedCategorie();
    return this.allProducts().filter(p => {
      const matchTerm = !term || p.nom.toLowerCase().includes(term);
      const matchCat  = !cat  || p.categorie === cat;
      return matchTerm && matchCat;
    });
  });

  constructor() {
    // Log automatique à chaque changement des filtres
    effect(() => {
      console.log(
        `Filtre: "${this.searchTerm()}" | Catégorie: "${this.selectedCategorie()}"`,
        `→ ${this.filteredProducts().length} résultats`
      );
    });
  }
}
```

### 1.6 Signals vs RxJS — Quand utiliser lequel ?

| Cas d'usage                                      | Recommandation        |
|--------------------------------------------------|-----------------------|
| État local d'un composant (compteur, toggle)     | Signals               |
| Valeurs dérivées synchrones                      | `computed()`          |
| Effets secondaires simples (log, localStorage)   | `effect()`            |
| Appels HTTP (asynchrone)                         | RxJS + `toSignal()`   |
| Opérateurs complexes (debounce, retry, combine)  | RxJS                  |
| WebSocket, événements en temps réel              | RxJS                  |
| État partagé entre composants                    | NgRx ou Service+BehaviorSubject |
| Formulaires réactifs                             | RxJS (valueChanges$)  |

---

## 2. NgRx — State Management

### 2.1 Concepts fondamentaux

NgRx est basé sur le pattern Redux adapté à Angular. Il impose un flux de données unidirectionnel.

```
[Component] --dispatch(Action)--> [Store]
                                     |
                               [Reducer]
                               (calcule le nouvel état)
                                     |
                               [New State]
                                     |
         [Component] <--select(Selector)-- [Store]
                                     |
                               [Effect]
                               (side effects asynchrones)
                               → appels HTTP, navigation...
```

**Pourquoi NgRx ?**
- État prévisible et traçable (chaque changement est loggué)
- Debugging avec Redux DevTools
- Separation of concerns strict (UI vs logique métier)
- Testabilité maximale (reducers = fonctions pures)
- Partage d'état entre composants sans prop drilling

### 2.2 Installation et configuration

```bash
ng add @ngrx/store@latest
ng add @ngrx/effects@latest
ng add @ngrx/store-devtools@latest
ng add @ngrx/component-store@latest  # optionnel
```

```typescript
// main.ts — Configuration (mode standalone)
import { bootstrapApplication } from '@angular/platform-browser';
import { provideStore } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';
import { provideStoreDevtools } from '@ngrx/store-devtools';
import { AppComponent } from './app/app.component';
import { productReducer } from './app/store/product/product.reducer';
import { ProductEffects } from './app/store/product/product.effects';

bootstrapApplication(AppComponent, {
  providers: [
    // Enregistrement des reducers
    provideStore({
      products: productReducer,
      auth: authReducer
    }),
    // Enregistrement des effets
    provideEffects([ProductEffects, AuthEffects]),
    // Devtools (développement uniquement)
    provideStoreDevtools({
      maxAge: 50,         // Conserve les 50 dernières actions
      logOnly: false,     // true en production
      autoPause: true
    })
  ]
});
```

### 2.3 State — Définition de l'état

```typescript
// src/app/store/product/product.state.ts

export interface Product {
  id: number;
  nom: string;
  prix: number;
  stock: number;
  categorie: string;
}

// Interface de l'état du feature "products"
export interface ProductState {
  items: Product[];           // Liste des produits
  selectedId: number | null;  // Produit sélectionné
  isLoading: boolean;         // Chargement en cours
  error: string | null;       // Message d'erreur
  totalCount: number;         // Nombre total (pagination)
  page: number;               // Page actuelle
}

// État initial
export const initialProductState: ProductState = {
  items: [],
  selectedId: null,
  isLoading: false,
  error: null,
  totalCount: 0,
  page: 1
};
```

### 2.4 Actions — Définir les actions

```typescript
// src/app/store/product/product.actions.ts
import { createAction, props } from '@ngrx/store';
import { Product } from './product.state';

// Conventions de nommage : [Feature] Description
// Trois actions typiques par opération CRUD : Load / Success / Failure

// --- LOAD ALL ---
export const loadProducts = createAction(
  '[Product List] Load Products',
  props<{ page: number; pageSize: number }>()
);

export const loadProductsSuccess = createAction(
  '[Product API] Load Products Success',
  props<{ products: Product[]; total: number }>()
);

export const loadProductsFailure = createAction(
  '[Product API] Load Products Failure',
  props<{ error: string }>()
);

// --- LOAD ONE ---
export const loadProduct = createAction(
  '[Product Detail] Load Product',
  props<{ id: number }>()
);

export const loadProductSuccess = createAction(
  '[Product API] Load Product Success',
  props<{ product: Product }>()
);

// --- CREATE ---
export const createProduct = createAction(
  '[Product Form] Create Product',
  props<{ product: Omit<Product, 'id'> }>()
);

export const createProductSuccess = createAction(
  '[Product API] Create Product Success',
  props<{ product: Product }>()
);

export const createProductFailure = createAction(
  '[Product API] Create Product Failure',
  props<{ error: string }>()
);

// --- UPDATE ---
export const updateProduct = createAction(
  '[Product Form] Update Product',
  props<{ id: number; changes: Partial<Product> }>()
);

export const updateProductSuccess = createAction(
  '[Product API] Update Product Success',
  props<{ product: Product }>()
);

// --- DELETE ---
export const deleteProduct = createAction(
  '[Product List] Delete Product',
  props<{ id: number }>()
);

export const deleteProductSuccess = createAction(
  '[Product API] Delete Product Success',
  props<{ id: number }>()
);

// --- SÉLECTION ---
export const selectProduct = createAction(
  '[Product List] Select Product',
  props<{ id: number | null }>()
);
```

### 2.5 Reducers — Fonctions pures de mise à jour d'état

```typescript
// src/app/store/product/product.reducer.ts
import { createReducer, on } from '@ngrx/store';
import * as ProductActions from './product.actions';
import { ProductState, initialProductState } from './product.state';

/**
 * Le reducer est une FONCTION PURE :
 * - Pas d'effets secondaires (pas d'appels HTTP)
 * - Ne modifie JAMAIS l'état existant (immutabilité)
 * - Retourne TOUJOURS un nouvel objet d'état
 */
export const productReducer = createReducer(
  initialProductState,

  // Chargement en cours
  on(ProductActions.loadProducts, (state, { page }) => ({
    ...state,
    isLoading: true,
    error: null,
    page
  })),

  // Chargement réussi
  on(ProductActions.loadProductsSuccess, (state, { products, total }) => ({
    ...state,
    items: products,
    totalCount: total,
    isLoading: false,
    error: null
  })),

  // Chargement échoué
  on(ProductActions.loadProductsFailure, (state, { error }) => ({
    ...state,
    isLoading: false,
    error
  })),

  // Ajout d'un produit
  on(ProductActions.createProductSuccess, (state, { product }) => ({
    ...state,
    items: [...state.items, product],
    totalCount: state.totalCount + 1
  })),

  // Mise à jour d'un produit
  on(ProductActions.updateProductSuccess, (state, { product }) => ({
    ...state,
    items: state.items.map(p => p.id === product.id ? product : p)
  })),

  // Suppression d'un produit
  on(ProductActions.deleteProductSuccess, (state, { id }) => ({
    ...state,
    items: state.items.filter(p => p.id !== id),
    totalCount: state.totalCount - 1,
    // Désélectionner si c'était le produit sélectionné
    selectedId: state.selectedId === id ? null : state.selectedId
  })),

  // Sélection d'un produit
  on(ProductActions.selectProduct, (state, { id }) => ({
    ...state,
    selectedId: id
  }))
);
```

### 2.6 Selectors — Requêtes sur l'état

```typescript
// src/app/store/product/product.selectors.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { ProductState } from './product.state';

// Sélecteur de feature (racine)
export const selectProductState = createFeatureSelector<ProductState>('products');

// Sélecteurs dérivés (mémoïsés automatiquement)
export const selectAllProducts = createSelector(
  selectProductState,
  state => state.items
);

export const selectIsLoading = createSelector(
  selectProductState,
  state => state.isLoading
);

export const selectError = createSelector(
  selectProductState,
  state => state.error
);

export const selectSelectedId = createSelector(
  selectProductState,
  state => state.selectedId
);

export const selectTotalCount = createSelector(
  selectProductState,
  state => state.totalCount
);

// Sélecteur composé : produit sélectionné
export const selectSelectedProduct = createSelector(
  selectAllProducts,
  selectSelectedId,
  (products, selectedId) => products.find(p => p.id === selectedId) ?? null
);

// Sélecteur avec paramètre : chercher par ID
export const selectProductById = (id: number) => createSelector(
  selectAllProducts,
  products => products.find(p => p.id === id) ?? null
);

// Sélecteur calculé : statistiques
export const selectProductStats = createSelector(
  selectAllProducts,
  products => ({
    total: products.length,
    enStock: products.filter(p => p.stock > 0).length,
    prixMoyen: products.length > 0
      ? products.reduce((acc, p) => acc + p.prix, 0) / products.length
      : 0
  })
);
```

### 2.7 Effects — Effets asynchrones

```typescript
// src/app/store/product/product.effects.ts
import { Injectable, inject } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { Router } from '@angular/router';
import {
  switchMap, map, catchError, tap, mergeMap, exhaustMap
} from 'rxjs/operators';
import { of } from 'rxjs';
import * as ProductActions from './product.actions';
import { ProductService } from '../../services/product.service';

@Injectable()
export class ProductEffects {

  private actions$ = inject(Actions);
  private productService = inject(ProductService);
  private router = inject(Router);

  /**
   * Chargement de tous les produits
   * switchMap : annule la requête précédente si une nouvelle arrive
   */
  loadProducts$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.loadProducts),
      switchMap(({ page, pageSize }) =>
        this.productService.getAll(page, pageSize).pipe(
          map(response => ProductActions.loadProductsSuccess({
            products: response.data,
            total: response.total
          })),
          catchError(error => of(ProductActions.loadProductsFailure({
            error: error.message || 'Erreur lors du chargement'
          })))
        )
      )
    )
  );

  /**
   * Création d'un produit
   * exhaustMap : ignore les nouvelles actions pendant qu'une est en cours
   * (évite la double soumission)
   */
  createProduct$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.createProduct),
      exhaustMap(({ product }) =>
        this.productService.create(product).pipe(
          map(created => ProductActions.createProductSuccess({ product: created })),
          catchError(error => of(ProductActions.createProductFailure({
            error: error.message
          })))
        )
      )
    )
  );

  /**
   * Après création réussie : naviguer vers la liste
   * { dispatch: false } : cet effet ne dispatche pas d'action
   */
  navigateAfterCreate$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.createProductSuccess),
      tap(() => this.router.navigate(['/products']))
    ),
    { dispatch: false }
  );

  /**
   * Mise à jour d'un produit
   * mergeMap : exécute toutes les requêtes en parallèle
   */
  updateProduct$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.updateProduct),
      mergeMap(({ id, changes }) =>
        this.productService.update(id, changes).pipe(
          map(product => ProductActions.updateProductSuccess({ product })),
          catchError(error => of(ProductActions.loadProductsFailure({
            error: error.message
          })))
        )
      )
    )
  );

  /**
   * Suppression d'un produit
   */
  deleteProduct$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.deleteProduct),
      mergeMap(({ id }) =>
        this.productService.delete(id).pipe(
          map(() => ProductActions.deleteProductSuccess({ id })),
          catchError(error => of(ProductActions.loadProductsFailure({
            error: error.message
          })))
        )
      )
    )
  );
}
```

### 2.8 Utilisation du Store dans un composant

```typescript
// product-list.component.ts
import { Component, OnInit, inject } from '@angular/core';
import { CommonModule } from '@angular/common';
import { Store } from '@ngrx/store';
import { Observable } from 'rxjs';
import * as ProductActions from '../../store/product/product.actions';
import * as ProductSelectors from '../../store/product/product.selectors';
import { Product } from '../../store/product/product.state';

@Component({
  selector: 'app-product-list',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div *ngIf="isLoading$ | async" class="spinner">Chargement...</div>
    <div *ngIf="error$ | async as err" class="error">{{ err }}</div>

    <div class="stats" *ngIf="stats$ | async as stats">
      Total: {{ stats.total }} | En stock: {{ stats.enStock }}
      | Prix moyen: {{ stats.prixMoyen | currency:'EUR' }}
    </div>

    <ul>
      <li *ngFor="let product of products$ | async; trackBy: trackById">
        <span>{{ product.nom }}</span>
        <span>{{ product.prix | currency:'EUR' }}</span>
        <button (click)="select(product.id)">Voir</button>
        <button (click)="delete(product.id)">Supprimer</button>
      </li>
    </ul>
  `
})
export class ProductListComponent implements OnInit {

  private store = inject(Store);

  // Sélecteurs : observables dérivés du store
  products$  = this.store.select(ProductSelectors.selectAllProducts);
  isLoading$ = this.store.select(ProductSelectors.selectIsLoading);
  error$     = this.store.select(ProductSelectors.selectError);
  stats$     = this.store.select(ProductSelectors.selectProductStats);

  ngOnInit(): void {
    // Dispatcher une action pour charger les données
    this.store.dispatch(ProductActions.loadProducts({ page: 1, pageSize: 20 }));
  }

  select(id: number): void {
    this.store.dispatch(ProductActions.selectProduct({ id }));
  }

  delete(id: number): void {
    if (confirm('Confirmer la suppression ?')) {
      this.store.dispatch(ProductActions.deleteProduct({ id }));
    }
  }

  trackById(index: number, product: Product): number {
    return product.id;
  }
}
```

---

## 3. Angular Reactive Forms

### 3.1 Les blocs fondamentaux

```typescript
import {
  FormControl, FormGroup, FormBuilder,
  FormArray, Validators, AbstractControl,
  ValidationErrors, AsyncValidatorFn
} from '@angular/forms';

// FormControl : un seul champ
const emailControl = new FormControl('', [
  Validators.required,
  Validators.email,
  Validators.minLength(5)
]);

// Accès à l'état
console.log(emailControl.value);        // valeur actuelle
console.log(emailControl.valid);        // true si valide
console.log(emailControl.invalid);      // true si invalide
console.log(emailControl.touched);      // true si l'utilisateur a interagi
console.log(emailControl.dirty);        // true si la valeur a changé
console.log(emailControl.errors);       // { required: true } ou null
console.log(emailControl.status);       // 'VALID' | 'INVALID' | 'PENDING' | 'DISABLED'
```

### 3.2 FormGroup et FormBuilder

```typescript
// registration.component.ts
import { Component, inject, OnInit } from '@angular/core';
import { ReactiveFormsModule, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-registration',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule],
  templateUrl: './registration.component.html'
})
export class RegistrationComponent implements OnInit {

  private fb = inject(FormBuilder);

  // FormGroup avec FormBuilder (syntaxe abrégée recommandée)
  form: FormGroup = this.fb.group({
    // [valeurInitiale, validatorsSync, validatorsAsync]
    nom:     ['', [Validators.required, Validators.minLength(2), Validators.maxLength(50)]],
    prenom:  ['', [Validators.required, Validators.minLength(2)]],
    email:   ['', [Validators.required, Validators.email], [this.emailExisteValidator()]],
    motDePasse: this.fb.group({
      password:        ['', [Validators.required, Validators.minLength(8), this.passwordStrengthValidator]],
      passwordConfirm: ['', Validators.required]
    }, { validators: this.passwordMatchValidator }),
    age:    [null, [Validators.required, Validators.min(18), Validators.max(120)]],
    role:   ['user', Validators.required],
    cgv:    [false, Validators.requiredTrue],  // doit être true
    adresses: this.fb.array([])               // FormArray vide
  });

  // Accès simplifié aux contrôles (getter)
  get nomControl()      { return this.form.get('nom')!; }
  get emailControl()    { return this.form.get('email')!; }
  get passwordControl() { return this.form.get('motDePasse.password')!; }
  get adressesArray()   { return this.form.get('adresses') as FormArray; }

  ngOnInit(): void {
    // Écouter les changements de valeur
    this.form.get('email')!.valueChanges.subscribe(value => {
      console.log('Email changed:', value);
    });

    // Écouter les changements de statut
    this.form.statusChanges.subscribe(status => {
      console.log('Statut du formulaire:', status); // VALID | INVALID | PENDING
    });
  }

  // Validator synchrone personnalisé (password fort)
  passwordStrengthValidator(control: AbstractControl): ValidationErrors | null {
    const value: string = control.value || '';
    const hasUpper   = /[A-Z]/.test(value);
    const hasLower   = /[a-z]/.test(value);
    const hasNumber  = /\d/.test(value);
    const hasSpecial = /[!@#$%^&*]/.test(value);

    if (hasUpper && hasLower && hasNumber && hasSpecial) return null;

    return {
      passwordStrength: {
        hasUpper, hasLower, hasNumber, hasSpecial
      }
    };
  }

  // Validator de groupe (comparaison de deux champs)
  passwordMatchValidator(group: AbstractControl): ValidationErrors | null {
    const password = group.get('password')?.value;
    const confirm  = group.get('passwordConfirm')?.value;
    return password === confirm ? null : { passwordMismatch: true };
  }

  // Validator asynchrone (vérification serveur)
  emailExisteValidator(): AsyncValidatorFn {
    const userService = inject(UserService);  // ou this.userService si injecté dans le composant
    return (control: AbstractControl) => {
      if (!control.value) return of(null);
      return userService.checkEmailExists(control.value).pipe(
        map(exists => exists ? { emailExists: true } : null),
        catchError(() => of(null))  // En cas d'erreur serveur, pas de blocage
      );
    };
  }

  // Ajouter une adresse au FormArray
  ajouterAdresse(): void {
    const adresseGroup = this.fb.group({
      rue:   ['', Validators.required],
      ville: ['', Validators.required],
      cp:    ['', [Validators.required, Validators.pattern(/^\d{5}$/)]],
      pays:  ['France']
    });
    this.adressesArray.push(adresseGroup);
  }

  supprimerAdresse(index: number): void {
    this.adressesArray.removeAt(index);
  }

  onSubmit(): void {
    if (this.form.invalid) {
      // Marquer tous les champs comme touchés pour afficher les erreurs
      this.form.markAllAsTouched();
      return;
    }

    console.log('Formulaire soumis :', this.form.value);
    console.log('Valeur brute (disabled inclus) :', this.form.getRawValue());
  }

  onReset(): void {
    this.form.reset({
      nom: '',
      role: 'user',
      cgv: false
    });
  }

  // patchValue() : mise à jour partielle (utile pour l'édition)
  chargerUtilisateur(user: any): void {
    this.form.patchValue({
      nom: user.nom,
      email: user.email
      // Les autres champs conservent leur valeur actuelle
    });
  }
}
```

### 3.3 Template Reactive Forms avec affichage des erreurs

```html
<!-- registration.component.html -->
<form [formGroup]="form" (ngSubmit)="onSubmit()" novalidate>

  <!-- Nom -->
  <div class="form-group" [class.has-error]="nomControl.invalid && nomControl.touched">
    <label for="nom">Nom *</label>
    <input id="nom" type="text" formControlName="nom" placeholder="Votre nom">

    <!-- Affichage conditionnel des erreurs -->
    <div class="errors" *ngIf="nomControl.invalid && nomControl.touched">
      <span *ngIf="nomControl.errors?.['required']">Le nom est obligatoire.</span>
      <span *ngIf="nomControl.errors?.['minlength']">
        Minimum {{ nomControl.errors?.['minlength'].requiredLength }} caractères.
      </span>
      <span *ngIf="nomControl.errors?.['maxlength']">
        Maximum {{ nomControl.errors?.['maxlength'].requiredLength }} caractères.
      </span>
    </div>
  </div>

  <!-- Email avec validation asynchrone -->
  <div class="form-group">
    <label for="email">Email *</label>
    <input id="email" type="email" formControlName="email" placeholder="email@example.com">
    <span class="loading" *ngIf="emailControl.status === 'PENDING'">Vérification...</span>
    <div class="errors" *ngIf="emailControl.invalid && emailControl.touched">
      <span *ngIf="emailControl.errors?.['required']">L'email est obligatoire.</span>
      <span *ngIf="emailControl.errors?.['email']">Format d'email invalide.</span>
      <span *ngIf="emailControl.errors?.['emailExists']">Cet email est déjà utilisé.</span>
    </div>
  </div>

  <!-- Groupe mot de passe -->
  <div formGroupName="motDePasse">
    <div class="form-group">
      <label for="password">Mot de passe *</label>
      <input id="password" type="password" formControlName="password">
      <div class="errors" *ngIf="passwordControl.invalid && passwordControl.touched">
        <span *ngIf="passwordControl.errors?.['required']">Obligatoire.</span>
        <span *ngIf="passwordControl.errors?.['minlength']">Minimum 8 caractères.</span>
        <div *ngIf="passwordControl.errors?.['passwordStrength'] as strength">
          <span *ngIf="!strength.hasUpper">Doit contenir une majuscule.</span>
          <span *ngIf="!strength.hasNumber">Doit contenir un chiffre.</span>
          <span *ngIf="!strength.hasSpecial">Doit contenir un caractère spécial.</span>
        </div>
      </div>
    </div>

    <div class="form-group">
      <label for="passwordConfirm">Confirmer *</label>
      <input id="passwordConfirm" type="password" formControlName="passwordConfirm">
      <div class="errors" *ngIf="form.get('motDePasse')?.errors?.['passwordMismatch']
                                  && form.get('motDePasse.passwordConfirm')?.touched">
        Les mots de passe ne correspondent pas.
      </div>
    </div>
  </div>

  <!-- FormArray d'adresses -->
  <div formArrayName="adresses">
    <h3>Adresses</h3>
    <button type="button" (click)="ajouterAdresse()">+ Ajouter une adresse</button>

    <div *ngFor="let adresse of adressesArray.controls; let i = index"
         [formGroupName]="i"
         class="adresse-group">
      <h4>Adresse {{ i + 1 }}</h4>
      <input formControlName="rue"   placeholder="Rue">
      <input formControlName="ville" placeholder="Ville">
      <input formControlName="cp"    placeholder="Code postal">
      <input formControlName="pays"  placeholder="Pays">
      <button type="button" (click)="supprimerAdresse(i)">Supprimer</button>
    </div>
  </div>

  <!-- CGV -->
  <div class="form-group">
    <label>
      <input type="checkbox" formControlName="cgv">
      J'accepte les conditions générales *
    </label>
    <div class="errors" *ngIf="form.get('cgv')?.errors?.['required'] && form.get('cgv')?.touched">
      Vous devez accepter les conditions générales.
    </div>
  </div>

  <!-- Boutons -->
  <div class="form-actions">
    <button type="submit" [disabled]="form.invalid || form.pending">
      {{ form.pending ? 'Vérification...' : 'S\'inscrire' }}
    </button>
    <button type="button" (click)="onReset()">Réinitialiser</button>
  </div>

  <!-- Statut global du formulaire (debug) -->
  <pre class="debug">{{ form.value | json }}</pre>
</form>
```

---

## 4. Angular Router

### 4.1 Configuration des routes

```typescript
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from './guards/auth.guard';
import { adminGuard } from './guards/admin.guard';
import { unsavedChangesGuard } from './guards/unsaved-changes.guard';
import { productResolver } from './resolvers/product.resolver';

export const routes: Routes = [
  // Redirection par défaut
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },

  // Route publique
  { path: 'login', loadComponent: () =>
    import('./features/auth/login/login.component').then(m => m.LoginComponent)
  },

  // Routes protégées par guard
  {
    path: 'dashboard',
    loadComponent: () => import('./features/dashboard/dashboard.component').then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },

  // Module chargé paresseusement (lazy loading)
  {
    path: 'products',
    loadChildren: () => import('./features/products/products.routes').then(m => m.PRODUCT_ROUTES),
    canActivate: [authGuard]
  },

  // Route avec paramètre
  {
    path: 'users/:id',
    loadComponent: () => import('./features/users/user-detail/user-detail.component').then(m => m.UserDetailComponent),
    canActivate: [authGuard],
    resolve: { user: productResolver }  // Pré-chargement des données
  },

  // Route réservée admin
  {
    path: 'admin',
    loadChildren: () => import('./features/admin/admin.routes').then(m => m.ADMIN_ROUTES),
    canActivate: [authGuard, adminGuard]
  },

  // Page 404
  { path: '**', loadComponent: () =>
    import('./shared/not-found/not-found.component').then(m => m.NotFoundComponent)
  }
];
```

```typescript
// src/app/features/products/products.routes.ts
import { Routes } from '@angular/router';
import { unsavedChangesGuard } from '../../guards/unsaved-changes.guard';

export const PRODUCT_ROUTES: Routes = [
  {
    path: '',
    loadComponent: () => import('./product-list/product-list.component').then(m => m.ProductListComponent)
  },
  {
    path: 'new',
    loadComponent: () => import('./product-form/product-form.component').then(m => m.ProductFormComponent),
    canDeactivate: [unsavedChangesGuard]  // Confirmation avant de quitter
  },
  {
    path: ':id',
    loadComponent: () => import('./product-detail/product-detail.component').then(m => m.ProductDetailComponent)
  },
  {
    path: ':id/edit',
    loadComponent: () => import('./product-form/product-form.component').then(m => m.ProductFormComponent),
    canDeactivate: [unsavedChangesGuard]
  }
];
```

### 4.2 Guards fonctionnels (Angular 15+)

```typescript
// src/app/guards/auth.guard.ts
import { inject } from '@angular/core';
import { Router, CanActivateFn } from '@angular/router';
import { AuthService } from '../services/auth.service';
import { map, take } from 'rxjs/operators';

/**
 * Guard fonctionnel : redirige vers /login si non authentifié
 */
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  return authService.isAuthenticated$.pipe(
    take(1),
    map(isAuthenticated => {
      if (isAuthenticated) return true;

      // Sauvegarder l'URL demandée pour redirection après login
      router.navigate(['/login'], {
        queryParams: { returnUrl: state.url }
      });
      return false;
    })
  );
};

// src/app/guards/admin.guard.ts
export const adminGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.hasRole('admin')) return true;

  router.navigate(['/forbidden']);
  return false;
};

// src/app/guards/unsaved-changes.guard.ts
import { CanDeactivateFn } from '@angular/router';

export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (component) => {
  if (component.hasUnsavedChanges()) {
    return confirm('Des modifications non sauvegardées seront perdues. Continuer ?');
  }
  return true;
};
```

### 4.3 Navigation et paramètres de route

```typescript
// product-detail.component.ts
import { Component, OnInit, inject } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { switchMap } from 'rxjs/operators';

@Component({
  selector: 'app-product-detail',
  standalone: true,
  template: `
    <div *ngIf="product">
      <h1>{{ product.nom }}</h1>
      <button (click)="editer()">Éditer</button>
      <button (click)="retour()">Retour</button>
    </div>
  `
})
export class ProductDetailComponent implements OnInit {

  private route  = inject(ActivatedRoute);
  private router = inject(Router);
  product: any;

  ngOnInit(): void {
    // Paramètre de route : /products/42
    this.route.params.subscribe(params => {
      const id = Number(params['id']);
      this.chargerProduit(id);
    });

    // Paramètre de requête : /products?sort=prix&order=asc
    this.route.queryParams.subscribe(qp => {
      console.log('Sort:', qp['sort'], 'Order:', qp['order']);
    });

    // Snapshot (valeur au moment du chargement, sans Observable)
    const idSnapshot = this.route.snapshot.paramMap.get('id');
    console.log('ID snapshot:', idSnapshot);

    // Données du resolver
    this.route.data.subscribe(data => {
      this.product = data['product']; // Clé définie dans routes
    });
  }

  editer(): void {
    // Navigation programmatique
    this.router.navigate(['..', 'edit'], { relativeTo: this.route });
    // équivalent à : /products/:id/edit
  }

  retour(): void {
    this.router.navigate(['/products'], {
      queryParams: { page: 1 }  // Ajouter des paramètres de requête
    });
  }
}
```

```html
<!-- Navigation dans les templates -->
<a [routerLink]="['/products']">Tous les produits</a>
<a [routerLink]="['/products', product.id]">{{ product.nom }}</a>
<a
  [routerLink]="['/products', product.id, 'edit']"
  [queryParams]="{ returnUrl: '/products' }"
  routerLinkActive="active"
  [routerLinkActiveOptions]="{ exact: true }">
  Éditer
</a>

<!-- router-outlet dans le template principal -->
<nav>
  <a routerLink="/dashboard">Dashboard</a>
  <a routerLink="/products">Produits</a>
</nav>
<router-outlet></router-outlet>
```

---

## 5. HTTP Interceptors

### 5.1 Intercepteur JWT — Ajout du token d'authentification

```typescript
// src/app/interceptors/jwt.interceptor.ts
import { HttpInterceptorFn, HttpRequest, HttpHandlerFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from '../services/auth.service';
import { Router } from '@angular/router';
import { catchError, switchMap, throwError } from 'rxjs';

/**
 * Intercepteur JWT fonctionnel (Angular 15+)
 * Ajoute automatiquement le token Bearer à chaque requête API
 */
export const jwtInterceptor: HttpInterceptorFn = (
  req: HttpRequest<unknown>,
  next: HttpHandlerFn
) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  // Ne pas intercepter les URLs publiques
  const publicUrls = ['/api/auth/login', '/api/auth/register', '/api/public'];
  if (publicUrls.some(url => req.url.includes(url))) {
    return next(req);
  }

  const token = authService.getToken();

  if (!token) {
    return next(req);
  }

  // Cloner la requête et ajouter le header Authorization
  const authReq = req.clone({
    setHeaders: {
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json',
      'Accept': 'application/json'
    }
  });

  return next(authReq).pipe(
    catchError(error => {
      if (error.status === 401) {
        // Token expiré : tenter de rafraîchir
        return authService.refreshToken().pipe(
          switchMap(newToken => {
            const retryReq = req.clone({
              setHeaders: { Authorization: `Bearer ${newToken}` }
            });
            return next(retryReq);
          }),
          catchError(() => {
            // Refresh échoué : déconnecter et rediriger
            authService.logout();
            router.navigate(['/login']);
            return throwError(() => error);
          })
        );
      }
      return throwError(() => error);
    })
  );
};
```

### 5.2 Intercepteur de Loading — Spinner global

```typescript
// src/app/interceptors/loading.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { finalize } from 'rxjs/operators';
import { LoadingService } from '../services/loading.service';

/**
 * Affiche un spinner pendant les requêtes HTTP
 */
export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loadingService = inject(LoadingService);

  // Ne pas afficher le spinner pour les requêtes silencieuses
  const isSilent = req.headers.has('X-Silent-Request');
  if (isSilent) return next(req);

  loadingService.show();

  return next(req).pipe(
    finalize(() => loadingService.hide())
  );
};

// src/app/services/loading.service.ts
@Injectable({ providedIn: 'root' })
export class LoadingService {
  private requestCount = 0;
  private loading$ = new BehaviorSubject<boolean>(false);

  readonly isLoading$ = this.loading$.asObservable();

  show(): void {
    this.requestCount++;
    this.loading$.next(true);
  }

  hide(): void {
    this.requestCount = Math.max(0, this.requestCount - 1);
    if (this.requestCount === 0) {
      this.loading$.next(false);
    }
  }
}
```

### 5.3 Intercepteur de gestion des erreurs

```typescript
// src/app/interceptors/error.interceptor.ts
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, throwError } from 'rxjs';
import { Router } from '@angular/router';
import { NotificationService } from '../services/notification.service';

/**
 * Gestion centralisée des erreurs HTTP
 */
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  const notif  = inject(NotificationService);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      let message = 'Une erreur est survenue. Veuillez réessayer.';

      switch (error.status) {
        case 0:
          message = 'Connexion au serveur impossible. Vérifiez votre connexion.';
          break;
        case 400:
          // Erreur de validation : le backend retourne souvent un message précis
          message = error.error?.message || 'Données invalides.';
          break;
        case 401:
          // Géré par jwtInterceptor
          break;
        case 403:
          message = 'Accès refusé. Vous n\'avez pas les permissions nécessaires.';
          router.navigate(['/forbidden']);
          break;
        case 404:
          message = 'La ressource demandée est introuvable.';
          break;
        case 409:
          message = error.error?.message || 'Conflit de données.';
          break;
        case 422:
          // Erreurs de validation (Spring Boot / Jakarta Validation)
          const violations = error.error?.violations;
          if (violations) {
            message = violations.map((v: any) => `${v.field}: ${v.message}`).join('\n');
          }
          break;
        case 500:
          message = 'Erreur serveur interne. Veuillez contacter le support.';
          break;
        case 503:
          message = 'Service temporairement indisponible. Réessayez plus tard.';
          break;
      }

      if (error.status !== 401) {
        notif.showError(message);
      }

      console.error(`[HTTP Error] ${error.status} ${req.url}:`, error);

      // Retransmettre l'erreur pour que les composants puissent aussi la gérer
      return throwError(() => ({
        status: error.status,
        message,
        originalError: error
      }));
    })
  );
};
```

### 5.4 Intercepteur de Logging

```typescript
// src/app/interceptors/logging.interceptor.ts
import { HttpInterceptorFn, HttpResponse } from '@angular/common/http';
import { tap } from 'rxjs/operators';

/**
 * Log détaillé de chaque requête/réponse HTTP
 * À désactiver en production
 */
export const loggingInterceptor: HttpInterceptorFn = (req, next) => {
  const startTime = Date.now();

  console.group(`[HTTP] ${req.method} ${req.url}`);
  console.log('Headers:', req.headers.keys());
  if (req.body) console.log('Body:', req.body);

  return next(req).pipe(
    tap({
      next: (event) => {
        if (event instanceof HttpResponse) {
          const duration = Date.now() - startTime;
          console.log(`✓ ${event.status} (${duration}ms)`, event.body);
          console.groupEnd();
        }
      },
      error: (error) => {
        const duration = Date.now() - startTime;
        console.error(`✗ ${error.status} (${duration}ms)`, error.error);
        console.groupEnd();
      }
    })
  );
};
```

### 5.5 Enregistrement des intercepteurs

```typescript
// main.ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { jwtInterceptor } from './app/interceptors/jwt.interceptor';
import { loadingInterceptor } from './app/interceptors/loading.interceptor';
import { errorInterceptor } from './app/interceptors/error.interceptor';
import { loggingInterceptor } from './app/interceptors/logging.interceptor';
import { isDevMode } from '@angular/core';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(
      withInterceptors([
        // L'ordre est important : les intercepteurs s'exécutent dans cet ordre
        loggingInterceptor,    // 1er : log la requête avant tout
        jwtInterceptor,        // 2ème : ajoute le token
        loadingInterceptor,    // 3ème : affiche le spinner
        errorInterceptor       // 4ème : gère les erreurs
      ])
    )
  ]
});
```

---

## 6. Bonnes pratiques Angular avancé

### 6.1 Performance

```typescript
// Stratégie OnPush pour les composants "purs"
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  // Angular ne vérifie ce composant que si :
  // 1. Une référence d'@Input change
  // 2. Un événement interne est déclenché
  // 3. Un Observable marqué async émet
})
export class PerformantComponent { }

// Utiliser le pipe async plutôt que subscribe dans les composants
// Mauvais :
export class MauvaisComponent implements OnInit {
  data: User[] = [];
  ngOnInit() { this.service.getAll().subscribe(d => this.data = d); }
}

// Bon :
export class BonComponent {
  data$ = this.service.getAll();  // Observable directement exposé
}
// Template : <li *ngFor="let u of data$ | async">{{ u.nom }}</li>
```

### 6.2 Organisation du code

```
src/app/
├── core/           ← Services singleton, intercepteurs, guards globaux
│   ├── services/   ← AuthService, NotificationService, LoadingService
│   ├── interceptors/
│   └── guards/
├── shared/         ← Composants/directives/pipes réutilisables
│   ├── components/ ← ButtonComponent, SpinnerComponent, ModalComponent
│   ├── directives/ ← HighlightDirective, AutoFocusDirective
│   └── pipes/      ← TruncatePipe, FilterPipe
├── features/       ← Modules fonctionnels (lazy loaded)
│   ├── products/
│   ├── users/
│   └── dashboard/
├── store/          ← NgRx (si utilisé)
│   ├── app.state.ts
│   └── products/
│       ├── product.actions.ts
│       ├── product.reducer.ts
│       ├── product.selectors.ts
│       └── product.effects.ts
└── models/         ← Interfaces TypeScript
    ├── user.model.ts
    └── product.model.ts
```

### 6.3 Résumé des choix techniques

| Besoin                          | Solution recommandée                              |
|---------------------------------|---------------------------------------------------|
| État local d'un composant       | Signals (`signal()`, `computed()`)                |
| État partagé simple             | Service + `BehaviorSubject`                       |
| État global complexe            | NgRx (Store, Actions, Reducers, Selectors, Effects)|
| Formulaires simples             | Template-driven (FormsModule + ngModel)           |
| Formulaires complexes           | Reactive Forms (FormBuilder, Validators, FormArray)|
| Appels HTTP                     | HttpClient + Interceptors                         |
| Navigation                      | Angular Router + Lazy Loading + Guards            |
| Authentification                | JWT Interceptor + AuthGuard                       |
| Performance                     | OnPush, trackBy, async pipe, lazy loading         |
