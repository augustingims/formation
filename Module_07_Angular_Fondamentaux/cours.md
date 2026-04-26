# Module 07 — Angular Fondamentaux

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre l'architecture globale d'une application Angular et le rôle de chaque élément (modules, composants, services, directives, pipes)
- Utiliser Angular CLI pour initialiser, générer et déployer une application
- Maîtriser les quatre formes de data binding : interpolation, property binding, event binding et two-way binding
- Implémenter la communication entre composants via `@Input()` / `@Output()` / `EventEmitter`
- Exploiter les lifecycle hooks pour contrôler précisément le comportement des composants
- Créer et utiliser des directives structurelles et d'attribut, y compris des directives personnalisées
- Construire et chaîner des pipes, y compris des pipes personnalisés
- Développer des services injectables et consommer des APIs REST via `HttpClient`
- Maîtriser les fondamentaux de RxJS : Observables, opérateurs, Subjects, gestion des subscriptions

---

## 1. Architecture Angular

### 1.1 Vue d'ensemble

Angular est un framework front-end développé par Google, écrit en TypeScript. Son architecture repose sur plusieurs concepts fondamentaux qui s'articulent ensemble :

```
Application Angular
│
├── AppModule (ou standalone bootstrap)
│   ├── Components  ← ce que l'utilisateur voit
│   ├── Services    ← logique métier & données
│   ├── Directives  ← comportements sur les éléments DOM
│   ├── Pipes       ← transformation des données dans les templates
│   └── Routes      ← navigation entre les vues
│
└── Modules fonctionnels (Feature Modules)
    ├── UserModule
    ├── ProductModule
    └── SharedModule
```

### 1.2 Les blocs fondamentaux

| Élément     | Rôle                                                                 | Décorateur         |
|-------------|----------------------------------------------------------------------|--------------------|
| Component   | Contrôle une portion de l'écran (vue + logique de présentation)      | `@Component`       |
| Service     | Logique métier réutilisable, accès aux données                       | `@Injectable`      |
| Directive   | Modifie le comportement ou l'apparence d'un élément DOM              | `@Directive`       |
| Pipe        | Transforme des données dans les templates                            | `@Pipe`            |
| Module      | Regroupe et configure des blocs Angular                              | `@NgModule`        |

### 1.3 Angular CLI

Angular CLI (Command Line Interface) est l'outil indispensable pour travailler avec Angular.

**Installation**

```bash
npm install -g @angular/cli
ng version  # vérifie la version installée
```

**Créer un nouveau projet**

```bash
# Projet avec NgModule (mode classique)
ng new mon-projet

# Projet en mode standalone (recommandé Angular 17+)
ng new mon-projet --standalone

# Options utiles
ng new mon-projet \
  --routing \           # génère un fichier de routes
  --style=scss \        # utilise SCSS
  --strict \            # active le mode strict TypeScript
  --standalone          # standalone components par défaut
```

**Générer des éléments**

```bash
# Composant
ng generate component nom-composant
ng g c nom-composant                   # raccourci
ng g c features/users/user-list        # dans un sous-dossier
ng g c user-list --standalone          # composant standalone

# Service
ng generate service nom-service
ng g s services/user                   # dans un sous-dossier

# Module
ng generate module nom-module
ng g m features/users --routing        # avec fichier de routes

# Directive
ng g directive directives/highlight

# Pipe
ng g pipe pipes/truncate

# Guard
ng g guard guards/auth

# Interface
ng g interface models/user

# Enum
ng g enum models/user-role
```

**Commandes de développement et déploiement**

```bash
# Démarrer le serveur de développement
ng serve                     # http://localhost:4200
ng serve --port 4300         # sur un autre port
ng serve --open              # ouvre le navigateur automatiquement
ng serve --ssl               # avec HTTPS

# Compiler l'application
ng build                     # build de développement
ng build --configuration production  # build de production (optimisé)
ng build --output-path dist/mon-app  # dossier de sortie personnalisé

# Tests
ng test                      # tests unitaires avec Karma
ng e2e                       # tests end-to-end

# Lint
ng lint                      # vérification du code
```

### 1.4 Structure d'un projet Angular

```
mon-projet/
├── src/
│   ├── app/
│   │   ├── core/                    # Module cœur (singleton services)
│   │   │   ├── services/
│   │   │   ├── interceptors/
│   │   │   └── guards/
│   │   ├── shared/                  # Module partagé (composants réutilisables)
│   │   │   ├── components/
│   │   │   ├── directives/
│   │   │   └── pipes/
│   │   ├── features/                # Modules fonctionnels
│   │   │   ├── users/
│   │   │   └── products/
│   │   ├── models/                  # Interfaces et types TypeScript
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.scss
│   │   ├── app.module.ts            # (si mode NgModule)
│   │   └── app.routes.ts            # (si mode standalone)
│   ├── assets/                      # Images, fichiers statiques
│   ├── environments/
│   │   ├── environment.ts           # Dev
│   │   └── environment.prod.ts      # Production
│   ├── index.html
│   ├── main.ts
│   └── styles.scss
├── angular.json                     # Configuration Angular CLI
├── tsconfig.json                    # Configuration TypeScript
├── package.json
└── .editorconfig
```

### 1.5 Standalone Components (Angular 14+) vs NgModule

#### Mode NgModule (classique)

```typescript
// user.module.ts
@NgModule({
  declarations: [UserListComponent, UserCardComponent],
  imports: [CommonModule, HttpClientModule],
  exports: [UserListComponent]
})
export class UserModule {}
```

```typescript
// app.module.ts
@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, UserModule],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

#### Mode Standalone (recommandé Angular 17+)

```typescript
// user-list.component.ts
@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [CommonModule, UserCardComponent],  // imports directs
  templateUrl: './user-list.component.html'
})
export class UserListComponent {}
```

```typescript
// main.ts (bootstrap standalone)
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { provideHttpClient } from '@angular/common/http';
import { provideRouter } from '@angular/router';
import { routes } from './app/app.routes';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(),
    provideRouter(routes)
  ]
});
```

**Avantages du mode standalone :**
- Moins de verbosité (pas de NgModule à gérer)
- Tree-shaking plus efficace
- Plus facile à comprendre pour les débutants
- Approche recommandée pour les nouveaux projets Angular 17+

---

## 2. Components

### 2.1 Anatomie d'un composant

Un composant Angular est constitué de trois parties :
1. **La classe TypeScript** : logique et données
2. **Le template HTML** : la vue
3. **Les styles** : CSS/SCSS scopés

```typescript
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  // Sélecteur CSS utilisé dans les templates : <app-user-profile>
  selector: 'app-user-profile',

  // Template inline (pour les petits composants)
  template: `<h1>{{ title }}</h1>`,

  // OU template dans un fichier séparé (recommandé)
  templateUrl: './user-profile.component.html',

  // Styles scoped (n'affectent que CE composant)
  styleUrls: ['./user-profile.component.scss'],

  // Mode standalone : on importe les dépendances directement
  standalone: true,
  imports: [CommonModule],

  // Stratégie de détection de changements (performance)
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserProfileComponent implements OnInit {
  title = 'Profil utilisateur';

  ngOnInit(): void {
    // Initialisation
  }
}
```

**Explication de chaque propriété du décorateur :**

| Propriété          | Type            | Description                                                        |
|--------------------|-----------------|--------------------------------------------------------------------|
| `selector`         | `string`        | Nom de la balise HTML ou sélecteur CSS pour utiliser le composant  |
| `template`         | `string`        | Template HTML inline (mutuellement exclusif avec `templateUrl`)    |
| `templateUrl`      | `string`        | Chemin vers le fichier HTML du template                            |
| `styleUrls`        | `string[]`      | Tableau de chemins vers les fichiers de styles                     |
| `styles`           | `string[]`      | Styles inline (mutuellement exclusif avec `styleUrls`)             |
| `standalone`       | `boolean`       | Si `true`, le composant ne fait pas partie d'un NgModule           |
| `imports`          | `any[]`         | (standalone uniquement) Modules/composants/directives importés     |
| `changeDetection`  | enum            | Stratégie de détection de changements (`Default` ou `OnPush`)      |
| `encapsulation`    | enum            | Encapsulation des styles (`Emulated`, `None`, `ShadowDom`)         |

### 2.2 Data Binding

#### 2.2.1 Interpolation — `{{ expression }}`

Permet d'afficher des valeurs TypeScript dans le template.

```typescript
// composant.ts
export class ExempleComponent {
  prenom = 'Marie';
  age = 30;
  dateNaissance = new Date('1994-05-15');
  isAdmin = true;

  getNomComplet(): string {
    return `${this.prenom} Dupont`;
  }
}
```

```html
<!-- template.html -->
<h1>Bonjour {{ prenom }} !</h1>
<p>Âge : {{ age }}</p>
<p>Date : {{ dateNaissance | date:'dd/MM/yyyy' }}</p>
<p>Nom complet : {{ getNomComplet() }}</p>
<p>Rôle : {{ isAdmin ? 'Administrateur' : 'Utilisateur' }}</p>
```

**Règles d'interpolation :**
- Les expressions doivent être simples (pas d'affectation, pas de `new`)
- Peuvent appeler des méthodes du composant
- Peuvent utiliser des opérateurs ternaires
- Convertissent automatiquement les valeurs en string

#### 2.2.2 Property Binding — `[property]="expression"`

Lie une propriété d'un élément DOM ou d'un composant à une expression TypeScript.

```typescript
export class PropertyBindingComponent {
  imageUrl = 'https://example.com/photo.jpg';
  imageAlt = 'Photo de profil';
  isDisabled = true;
  buttonClass = 'btn-primary';
  inputValue = 'valeur initiale';
}
```

```html
<!-- Propriétés HTML standard -->
<img [src]="imageUrl" [alt]="imageAlt">
<button [disabled]="isDisabled">Envoyer</button>
<input [value]="inputValue">

<!-- Propriétés de composants Angular -->
<app-user-card [user]="currentUser" [isEditable]="canEdit">
</app-user-card>

<!-- Propriétés de classes CSS -->
<div [class]="buttonClass">Bouton</div>
<div [class.active]="isActive" [class.disabled]="isDisabled">Item</div>

<!-- Propriétés de styles -->
<div [style.color]="textColor">Texte coloré</div>
<div [style.font-size.px]="fontSize">Taille dynamique</div>

<!-- Attributs HTML (différent des propriétés DOM) -->
<td [attr.colspan]="colSpan">Cellule</td>
<div [attr.aria-label]="ariaLabel">Accessible</div>
```

**Différence entre `property` et `attribute` :**
- Les **propriétés DOM** (`[src]`, `[value]`) correspondent à l'état actuel de l'élément
- Les **attributs HTML** (`[attr.data-id]`) correspondent aux attributs déclarés dans le HTML initial

#### 2.2.3 Event Binding — `(event)="handler($event)"`

Écoute les événements DOM et appelle des méthodes du composant.

```typescript
export class EventBindingComponent {
  compteur = 0;
  recherche = '';
  coordonnees = { x: 0, y: 0 };

  incrementer(): void {
    this.compteur++;
  }

  onRecherche(event: Event): void {
    const input = event.target as HTMLInputElement;
    this.recherche = input.value;
    console.log('Recherche :', this.recherche);
  }

  onMouseMove(event: MouseEvent): void {
    this.coordonnees = { x: event.clientX, y: event.clientY };
  }

  onKeydown(event: KeyboardEvent): void {
    if (event.key === 'Enter') {
      this.lancerRecherche();
    }
  }

  lancerRecherche(): void {
    console.log('Lancer la recherche :', this.recherche);
  }
}
```

```html
<!-- Événements simples -->
<button (click)="incrementer()">Incrémenter ({{ compteur }})</button>
<button (dblclick)="reinitialiser()">Double-clic pour réinitialiser</button>

<!-- Accès à l'objet $event -->
<input (input)="onRecherche($event)" placeholder="Recherche...">
<div (mousemove)="onMouseMove($event)">Zone souris</div>
<input (keydown)="onKeydown($event)" placeholder="Appuyez sur Entrée">

<!-- Événements de formulaire -->
<form (submit)="onSubmit($event)">
  <input (blur)="onBlur()" (focus)="onFocus()">
  <button type="submit">Valider</button>
</form>

<!-- Événements personnalisés de composants enfants -->
<app-bouton (clicPersonnalise)="onClicPersonnalise($event)">
</app-bouton>
```

#### 2.2.4 Two-way Binding — `[(ngModel)]="property"`

Synchronisation bidirectionnelle entre le template et le composant.

```typescript
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-formulaire',
  standalone: true,
  imports: [FormsModule],  // FormsModule requis pour ngModel
  template: `
    <input [(ngModel)]="prenom" placeholder="Prénom">
    <p>Bonjour, {{ prenom }} !</p>
  `
})
export class FormulaireComponent {
  prenom = 'Marie';
}
```

**Comment ça fonctionne :**
`[(ngModel)]` est du sucre syntaxique pour :
```html
<input [ngModel]="prenom" (ngModelChange)="prenom = $event">
```

> **Note importante :** Pour Angular 14+ standalone, importez `FormsModule` directement dans le composant. Dans un NgModule, importez-le dans le module.

### 2.3 @Input() — Communication Parent vers Enfant

```typescript
// user-card.component.ts (ENFANT)
import { Component, Input, OnChanges, SimpleChanges } from '@angular/core';

export interface User {
  id: number;
  nom: string;
  email: string;
  avatar?: string;
}

@Component({
  selector: 'app-user-card',
  standalone: true,
  template: `
    <div class="card">
      <img [src]="user.avatar || 'default-avatar.png'" [alt]="user.nom">
      <h3>{{ user.nom }}</h3>
      <p>{{ user.email }}</p>
      <span [class.active]="isActive">
        {{ isActive ? 'En ligne' : 'Hors ligne' }}
      </span>
    </div>
  `
})
export class UserCardComponent implements OnChanges {
  // @Input simple
  @Input() user!: User;  // Le ! signifie "je garantis que ce sera défini"

  // @Input avec valeur par défaut
  @Input() isActive = false;

  // @Input avec alias (nom différent dans le template parent)
  @Input('cardTitle') titre = 'Carte utilisateur';

  // @Input requis (Angular 16+)
  @Input({ required: true }) userId!: number;

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['user']) {
      console.log('User changed:', changes['user'].currentValue);
      console.log('Previous value:', changes['user'].previousValue);
      console.log('Is first change:', changes['user'].isFirstChange());
    }
  }
}
```

```html
<!-- parent.component.html (PARENT) -->
<app-user-card
  [user]="selectedUser"
  [isActive]="true"
  [cardTitle]="'Mon titre'"
  [userId]="42">
</app-user-card>

<!-- Itération avec @Input -->
<app-user-card
  *ngFor="let user of users"
  [user]="user"
  [isActive]="user.id === activeUserId">
</app-user-card>
```

### 2.4 @Output() et EventEmitter — Communication Enfant vers Parent

```typescript
// user-card.component.ts (ENFANT)
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-user-card',
  standalone: true,
  template: `
    <div class="card">
      <h3>{{ user.nom }}</h3>
      <button (click)="selectionner()">Sélectionner</button>
      <button (click)="supprimer()">Supprimer</button>
      <button (click)="editer()">Éditer</button>
    </div>
  `
})
export class UserCardComponent {
  @Input() user!: User;

  // Événement simple (pas de données)
  @Output() selectionne = new EventEmitter<void>();

  // Événement avec données
  @Output() supprime = new EventEmitter<number>();

  // Événement avec objet complexe
  @Output() edite = new EventEmitter<User>();

  // Événement avec alias
  @Output('userSelected') selected = new EventEmitter<User>();

  selectionner(): void {
    this.selectionne.emit();           // Émet sans données
  }

  supprimer(): void {
    this.supprime.emit(this.user.id);  // Émet l'ID
  }

  editer(): void {
    this.edite.emit(this.user);        // Émet l'objet complet
  }
}
```

```typescript
// parent.component.ts (PARENT)
@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [UserCardComponent, CommonModule],
  template: `
    <app-user-card
      *ngFor="let user of users"
      [user]="user"
      (selectionne)="onUserSelectionne()"
      (supprime)="onUserSupprime($event)"
      (edite)="onUserEdite($event)">
    </app-user-card>
  `
})
export class UserListComponent {
  users: User[] = [];

  onUserSelectionne(): void {
    console.log('Un utilisateur a été sélectionné');
  }

  onUserSupprime(userId: number): void {
    this.users = this.users.filter(u => u.id !== userId);
  }

  onUserEdite(user: User): void {
    console.log('Éditer :', user);
    // Ouvrir un modal, naviguer vers un formulaire...
  }
}
```

### 2.5 Lifecycle Hooks

Angular appelle des méthodes spéciales à différentes étapes du cycle de vie d'un composant.

```
Création          → ngOnChanges → ngOnInit → ngDoCheck → ngAfterContentInit
                                                        → ngAfterContentChecked
                                                        → ngAfterViewInit
                                                        → ngAfterViewChecked
Mise à jour       → ngOnChanges → ngDoCheck → ngAfterContentChecked → ngAfterViewChecked
Destruction       → ngOnDestroy
```

```typescript
import {
  Component, OnInit, OnChanges, OnDestroy,
  AfterViewInit, DoCheck, SimpleChanges,
  Input, ViewChild, ElementRef
} from '@angular/core';
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

@Component({
  selector: 'app-lifecycle-demo',
  standalone: true,
  template: `
    <div #monDiv>Contenu</div>
    <p>Compteur : {{ compteur }}</p>
  `
})
export class LifecycleDemoComponent implements OnInit, OnChanges, OnDestroy, AfterViewInit, DoCheck {

  @Input() donnee!: string;
  @ViewChild('monDiv') monDiv!: ElementRef;

  compteur = 0;
  private destroy$ = new Subject<void>();

  // Appelé AVANT ngOnInit, à chaque changement d'@Input
  // Reçoit un objet SimpleChanges décrivant les changements
  ngOnChanges(changes: SimpleChanges): void {
    console.log('ngOnChanges:', changes);
    // changes['donnee'].currentValue  = nouvelle valeur
    // changes['donnee'].previousValue = ancienne valeur
    // changes['donnee'].firstChange   = true si premier appel
  }

  // Appelé UNE FOIS après le premier ngOnChanges
  // Idéal pour : appels API, initialisation des données, subscriptions
  ngOnInit(): void {
    console.log('ngOnInit: composant initialisé');

    // Bon endroit pour les appels API
    this.chargerDonnees();

    // Bon endroit pour les subscriptions (avec takeUntil)
    this.monService.data$
      .pipe(takeUntil(this.destroy$))
      .subscribe(data => this.traiter(data));
  }

  // Appelé à chaque cycle de détection de changements
  // ATTENTION : très fréquent, à utiliser avec parcimonie
  ngDoCheck(): void {
    // Détection de changements que Angular ne détecte pas automatiquement
    // (ex: mutation d'un tableau ou objet)
  }

  // Appelé après que la vue du composant (et ses enfants) est initialisée
  // Premier endroit où @ViewChild est disponible
  ngAfterViewInit(): void {
    console.log('ngAfterViewInit: DOM disponible');
    // Maintenant on peut accéder au DOM
    this.monDiv.nativeElement.style.color = 'blue';

    // Initialisation de librairies tiers (charts, maps...)
    this.initierGrafique();
  }

  // Appelé UNE FOIS juste avant ngOnDestroy
  // Indispensable pour : unsubscribe, clearInterval, removeEventListener
  ngOnDestroy(): void {
    console.log('ngOnDestroy: nettoyage');

    // Méthode recommandée : Subject + takeUntil
    this.destroy$.next();
    this.destroy$.complete();

    // Autres nettoyages
    clearInterval(this.intervalId);
    window.removeEventListener('resize', this.onResize);
  }

  private chargerDonnees(): void { /* ... */ }
  private traiter(data: any): void { /* ... */ }
  private initierGrafique(): void { /* ... */ }
  private onResize = () => { /* ... */ };
  private intervalId: any;
}
```

### 2.6 @ViewChild et @ViewChildren

```typescript
import { Component, ViewChild, ViewChildren, QueryList, ElementRef, AfterViewInit } from '@angular/core';
import { InputComponent } from './input.component';

@Component({
  selector: 'app-formulaire',
  template: `
    <input #emailInput type="email" placeholder="Email">
    <input #passwordInput type="password" placeholder="Mot de passe">
    <app-input #prenom [label]="'Prénom'"></app-input>
    <app-input #nom [label]="'Nom'"></app-input>
  `
})
export class FormulaireComponent implements AfterViewInit {

  // Accès à un élément DOM natif
  @ViewChild('emailInput') emailInput!: ElementRef<HTMLInputElement>;

  // Accès à un composant enfant
  @ViewChild('prenom') prenomInput!: InputComponent;

  // Accès à TOUS les composants d'un type
  @ViewChildren(InputComponent) tousLesInputs!: QueryList<InputComponent>;

  // Avec { static: true } : disponible dans ngOnInit (pas seulement ngAfterViewInit)
  @ViewChild('passwordInput', { static: true }) passwordInput!: ElementRef;

  ngAfterViewInit(): void {
    // Focus automatique sur l'email
    this.emailInput.nativeElement.focus();

    // Appel de méthode sur le composant enfant
    this.prenomInput.reset();

    // Itération sur tous les composants
    this.tousLesInputs.forEach(input => input.validate());

    // Observer les changements dans QueryList
    this.tousLesInputs.changes.subscribe(list => {
      console.log('Liste mise à jour:', list.length);
    });
  }
}
```

---

## 3. Directives

### 3.1 Directives Structurelles

Les directives structurelles modifient la structure du DOM (ajout/suppression d'éléments).

#### `*ngIf` — Affichage conditionnel

```html
<!-- Syntaxe simple -->
<div *ngIf="isLoggedIn">Contenu visible si connecté</div>

<!-- Avec else -->
<div *ngIf="isLoggedIn; else loginBlock">
  Bienvenue, {{ user.nom }} !
</div>
<ng-template #loginBlock>
  <p>Veuillez vous connecter.</p>
</ng-template>

<!-- Avec then et else -->
<div *ngIf="isLoading; then loadingBlock; else contentBlock"></div>
<ng-template #loadingBlock><app-spinner></app-spinner></ng-template>
<ng-template #contentBlock><app-content></app-content></ng-template>

<!-- Avec variable locale (as) -->
<div *ngIf="user$ | async as user">
  <h2>{{ user.nom }}</h2>
</div>
```

#### `@if` — Nouvelle syntaxe Angular 17+

```html
@if (isLoggedIn) {
  <div>Bienvenue, {{ user.nom }} !</div>
} @else if (isLoading) {
  <app-spinner></app-spinner>
} @else {
  <p>Veuillez vous connecter.</p>
}
```

#### `*ngFor` — Boucle

```typescript
export class ListeComponent {
  users: User[] = [
    { id: 1, nom: 'Alice', email: 'alice@example.com' },
    { id: 2, nom: 'Bob', email: 'bob@example.com' }
  ];

  // TrackBy : optimisation des performances
  // Angular ne recrée pas les éléments non modifiés
  trackByUserId(index: number, user: User): number {
    return user.id;
  }
}
```

```html
<ul>
  <li *ngFor="let user of users;
              let i = index;
              let isFirst = first;
              let isLast = last;
              let isEven = even;
              let isOdd = odd;
              trackBy: trackByUserId">
    <span [class.premier]="isFirst" [class.dernier]="isLast">
      {{ i + 1 }}. {{ user.nom }}
    </span>
    <span *ngIf="isEven" class="pair">Pair</span>
  </li>
</ul>
```

#### `@for` — Nouvelle syntaxe Angular 17+

```html
@for (user of users; track user.id) {
  <li>{{ user.nom }}</li>
} @empty {
  <li>Aucun utilisateur trouvé.</li>
}
```

#### `*ngSwitch` — Conditions multiples

```html
<div [ngSwitch]="statut">
  <p *ngSwitchCase="'actif'">Compte actif</p>
  <p *ngSwitchCase="'inactif'">Compte inactif</p>
  <p *ngSwitchCase="'suspendu'">Compte suspendu</p>
  <p *ngSwitchDefault>Statut inconnu</p>
</div>
```

#### `@switch` — Nouvelle syntaxe Angular 17+

```html
@switch (statut) {
  @case ('actif') { <p>Compte actif</p> }
  @case ('inactif') { <p>Compte inactif</p> }
  @default { <p>Statut inconnu</p> }
}
```

### 3.2 Directives d'Attribut

#### `[ngClass]` et `[class.*]`

```html
<!-- Objet : { 'nom-classe': condition } -->
<div [ngClass]="{'active': isActive, 'disabled': isDisabled, 'large': isLarge}">
  Contenu
</div>

<!-- Tableau de classes -->
<div [ngClass]="['btn', 'btn-primary', isActive ? 'active' : '']">
  Bouton
</div>

<!-- String simple -->
<div [ngClass]="isActive ? 'active' : 'inactive'">Contenu</div>

<!-- Syntaxe courte : [class.nomClasse] -->
<div [class.active]="isActive" [class.hidden]="!isVisible">
  Contenu
</div>
```

#### `[ngStyle]` et `[style.*]`

```html
<!-- Objet de styles -->
<div [ngStyle]="{'color': textColor, 'font-size': fontSize + 'px', 'background': bgColor}">
  Texte stylé
</div>

<!-- Syntaxe courte -->
<div [style.color]="textColor">Texte coloré</div>
<div [style.font-size.px]="fontSize">Taille dynamique</div>
<div [style.width.%]="progress">Barre de progression</div>
```

### 3.3 Créer une Directive Personnalisée

```typescript
// highlight.directive.ts
import {
  Directive, ElementRef, HostListener,
  Input, Renderer2, OnInit
} from '@angular/core';

@Directive({
  selector: '[appHighlight]',  // Utilisé comme attribut dans le template
  standalone: true
})
export class HighlightDirective implements OnInit {

  // Couleur de surbrillance (valeur de l'attribut lui-même)
  @Input('appHighlight') couleurSurbrillance = 'yellow';

  // Option supplémentaire
  @Input() couleurInitiale = 'transparent';

  constructor(
    private el: ElementRef,
    private renderer: Renderer2  // Préférable à nativeElement pour le SSR
  ) {}

  ngOnInit(): void {
    this.renderer.setStyle(
      this.el.nativeElement,
      'background-color',
      this.couleurInitiale
    );
  }

  @HostListener('mouseenter')
  onMouseEnter(): void {
    this.renderer.setStyle(
      this.el.nativeElement,
      'background-color',
      this.couleurSurbrillance
    );
  }

  @HostListener('mouseleave')
  onMouseLeave(): void {
    this.renderer.setStyle(
      this.el.nativeElement,
      'background-color',
      this.couleurInitiale
    );
  }

  @HostListener('click', ['$event'])
  onClick(event: MouseEvent): void {
    console.log('Élément cliqué :', event.target);
  }
}
```

```html
<!-- Utilisation dans un template -->
<p appHighlight>Survol pour surligner en jaune (défaut)</p>
<p [appHighlight]="'lightblue'">Survol pour surligner en bleu</p>
<p [appHighlight]="'lightgreen'" [couleurInitiale]="'#f0f0f0'">
  Surlignage vert avec fond gris initial
</p>
```

---

## 4. Pipes

### 4.1 Pipes intégrés Angular

```html
<!-- Date -->
<p>{{ today | date }}</p>                           <!-- 15 avr. 2025 -->
<p>{{ today | date:'dd/MM/yyyy' }}</p>              <!-- 15/04/2025 -->
<p>{{ today | date:'fullDate':'':'fr' }}</p>        <!-- mardi 15 avril 2025 -->
<p>{{ today | date:'HH:mm:ss' }}</p>               <!-- 14:30:00 -->

<!-- Texte -->
<p>{{ 'bonjour monde' | uppercase }}</p>            <!-- BONJOUR MONDE -->
<p>{{ 'BONJOUR MONDE' | lowercase }}</p>            <!-- bonjour monde -->
<p>{{ 'bonjour monde' | titlecase }}</p>            <!-- Bonjour Monde -->

<!-- Nombres -->
<p>{{ 1234567.89 | number:'1.2-2' }}</p>           <!-- 1 234 567,89 -->
<p>{{ 0.856 | percent:'1.0-1' }}</p>               <!-- 85,6% -->
<p>{{ 1234.5 | currency:'EUR':'symbol':'1.2-2' }}</p>  <!-- €1 234,50 -->

<!-- Tableau et objet -->
<p>{{ [1, 2, 3, 4, 5] | slice:1:3 }}</p>           <!-- [2, 3] -->
<p>{{ objet | json }}</p>                           <!-- {"cle":"valeur"} -->
<li *ngFor="let entry of objet | keyvalue">
  {{ entry.key }}: {{ entry.value }}
</li>

<!-- Async : désabonnement automatique -->
<div *ngIf="data$ | async as data">{{ data }}</div>
<li *ngFor="let user of users$ | async">{{ user.nom }}</li>
```

### 4.2 Chaînage de Pipes

```html
<!-- Les pipes s'appliquent de gauche à droite -->
<p>{{ 'bonjour' | uppercase | slice:0:3 }}</p>     <!-- BON -->
<p>{{ today | date:'fullDate' | uppercase }}</p>   <!-- MARDI 15 AVRIL 2025 -->
<p>{{ prix | currency:'EUR' | uppercase }}</p>     <!-- €1 234,50 -->
```

### 4.3 Créer un Pipe Personnalisé

```typescript
// truncate.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'truncate',
  pure: true,       // true (défaut) : recalculé seulement si la valeur change
  standalone: true  // Angular 17+ : pipe standalone
})
export class TruncatePipe implements PipeTransform {

  /**
   * @param value    La valeur à transformer
   * @param limite   Nombre max de caractères (défaut: 100)
   * @param suffixe  Suffixe à ajouter (défaut: '...')
   */
  transform(value: string, limite = 100, suffixe = '...'): string {
    if (!value) return '';
    if (value.length <= limite) return value;
    return value.substring(0, limite).trim() + suffixe;
  }
}
```

```typescript
// filter.pipe.ts — Pipe impure (mise à jour à chaque cycle)
@Pipe({
  name: 'filter',
  pure: false  // IMPURE : recalculé à chaque détection de changement
               // ATTENTION : impact sur les performances
})
export class FilterPipe implements PipeTransform {
  transform(items: any[], critere: string): any[] {
    if (!items || !critere) return items;
    return items.filter(item =>
      item.nom.toLowerCase().includes(critere.toLowerCase())
    );
  }
}
```

```html
<!-- Utilisation -->
<p>{{ longTexte | truncate }}</p>
<p>{{ longTexte | truncate:50 }}</p>
<p>{{ longTexte | truncate:50:'— lire la suite' }}</p>

<li *ngFor="let user of users | filter:rechercheTexte">
  {{ user.nom }}
</li>
```

**Pure vs Impure :**
- **Pure** (défaut) : recalculé uniquement quand la référence de la valeur d'entrée change. Très performant.
- **Impure** : recalculé à chaque cycle de détection de changements. Peut détecter les mutations d'objets/tableaux, mais impacte les performances.

---

## 5. Services et Injection de Dépendances

### 5.1 Créer un Service

```typescript
// user.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders, HttpParams } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, map, tap } from 'rxjs/operators';
import { environment } from '../environments/environment';

export interface User {
  id: number;
  nom: string;
  email: string;
  role: 'admin' | 'user';
}

export interface ApiResponse<T> {
  data: T;
  total: number;
  page: number;
}

@Injectable({
  // 'root' : singleton dans toute l'application (recommandé)
  // 'any'  : une instance par module chargé paresseusement
  // Un module spécifique : limité à ce module
  providedIn: 'root'
})
export class UserService {

  private readonly apiUrl = `${environment.apiUrl}/users`;

  constructor(private http: HttpClient) {}

  // GET - Récupérer tous les utilisateurs
  getAll(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl).pipe(
      tap(users => console.log(`${users.length} utilisateurs chargés`)),
      catchError(this.handleError)
    );
  }

  // GET avec paramètres de requête
  search(terme: string, page = 1, pageSize = 10): Observable<ApiResponse<User[]>> {
    const params = new HttpParams()
      .set('q', terme)
      .set('page', page.toString())
      .set('size', pageSize.toString());

    return this.http.get<ApiResponse<User[]>>(this.apiUrl, { params }).pipe(
      catchError(this.handleError)
    );
  }

  // GET par ID
  getById(id: number): Observable<User> {
    return this.http.get<User>(`${this.apiUrl}/${id}`).pipe(
      catchError(this.handleError)
    );
  }

  // POST - Créer un utilisateur
  create(user: Omit<User, 'id'>): Observable<User> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    return this.http.post<User>(this.apiUrl, user, { headers }).pipe(
      tap(newUser => console.log('Utilisateur créé :', newUser)),
      catchError(this.handleError)
    );
  }

  // PUT - Mettre à jour complètement
  update(id: number, user: User): Observable<User> {
    return this.http.put<User>(`${this.apiUrl}/${id}`, user).pipe(
      catchError(this.handleError)
    );
  }

  // PATCH - Mise à jour partielle
  patch(id: number, partialUser: Partial<User>): Observable<User> {
    return this.http.patch<User>(`${this.apiUrl}/${id}`, partialUser).pipe(
      catchError(this.handleError)
    );
  }

  // DELETE
  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`).pipe(
      tap(() => console.log(`Utilisateur ${id} supprimé`)),
      catchError(this.handleError)
    );
  }

  // Gestion centralisée des erreurs HTTP
  private handleError(error: any): Observable<never> {
    let message = 'Une erreur est survenue';

    if (error.status === 404) {
      message = 'Ressource introuvable';
    } else if (error.status === 403) {
      message = 'Accès refusé';
    } else if (error.status === 500) {
      message = 'Erreur serveur interne';
    } else if (error.error?.message) {
      message = error.error.message;
    }

    console.error('Erreur HTTP :', error);
    return throwError(() => new Error(message));
  }
}
```

### 5.2 Utiliser un Service dans un Composant

```typescript
// user-list.component.ts
@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div *ngIf="isLoading">Chargement...</div>
    <div *ngIf="erreur" class="alert-error">{{ erreur }}</div>
    <ul *ngIf="!isLoading">
      <li *ngFor="let user of users">{{ user.nom }}</li>
    </ul>
  `
})
export class UserListComponent implements OnInit, OnDestroy {

  users: User[] = [];
  isLoading = false;
  erreur: string | null = null;
  private destroy$ = new Subject<void>();

  // Injection via le constructeur (méthode classique)
  constructor(private userService: UserService) {}

  // OU injection fonctionnelle (Angular 14+)
  // private userService = inject(UserService);

  ngOnInit(): void {
    this.chargerUtilisateurs();
  }

  chargerUtilisateurs(): void {
    this.isLoading = true;
    this.erreur = null;

    this.userService.getAll().pipe(
      takeUntil(this.destroy$)
    ).subscribe({
      next: (users) => {
        this.users = users;
        this.isLoading = false;
      },
      error: (err) => {
        this.erreur = err.message;
        this.isLoading = false;
      }
    });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

---

## 6. RxJS Fondamentaux

### 6.1 Concepts de base

RxJS (Reactive Extensions for JavaScript) est une bibliothèque de programmation réactive basée sur les Observables.

```
Observable  → Flux de données asynchrones
Observer    → Consommateur du flux (next, error, complete)
Subscription → Connexion entre Observable et Observer
Operator    → Transforme/filtre le flux
Subject     → Observable + Observer (multicast)
```

### 6.2 Créer des Observables

```typescript
import { Observable, of, from, interval, timer, fromEvent } from 'rxjs';

// of() : crée un Observable à partir de valeurs statiques
const nombres$ = of(1, 2, 3, 4, 5);
nombres$.subscribe(n => console.log(n)); // 1, 2, 3, 4, 5

// from() : depuis un tableau, une Promise, un itérable
const tableau$ = from([10, 20, 30]);
const promise$ = from(fetch('/api/data').then(r => r.json()));

// interval() : émet toutes les N millisecondes
const secondes$ = interval(1000); // 0, 1, 2, 3... toutes les secondes

// timer() : délai initial puis intervalles optionnels
const timer$ = timer(2000);          // émet 0 après 2 secondes
const timer2$ = timer(1000, 500);    // 0 après 1s, puis 1, 2, 3... toutes les 500ms

// fromEvent() : depuis un événement DOM
const clics$ = fromEvent(document, 'click');
const keydowns$ = fromEvent<KeyboardEvent>(document, 'keydown');

// Observable personnalisé
const custom$ = new Observable<number>(observer => {
  observer.next(1);
  observer.next(2);

  setTimeout(() => {
    observer.next(3);
    observer.complete(); // Fin du flux
  }, 1000);

  // Fonction de nettoyage (appelée lors du unsubscribe)
  return () => console.log('Nettoyage effectué');
});
```

### 6.3 Opérateurs essentiels

```typescript
import {
  map, filter, switchMap, mergeMap, concatMap, exhaustMap,
  tap, catchError, retry, debounceTime, distinctUntilChanged,
  takeUntil, take, combineLatest, forkJoin, zip
} from 'rxjs/operators';

// map() : transforme chaque valeur
of(1, 2, 3).pipe(
  map(n => n * 2)
).subscribe(console.log); // 2, 4, 6

// filter() : ne laisse passer que les valeurs correspondant au prédicat
of(1, 2, 3, 4, 5).pipe(
  filter(n => n % 2 === 0)
).subscribe(console.log); // 2, 4

// tap() : effets de bord sans modifier le flux
this.userService.getAll().pipe(
  tap(users => console.log('Reçu :', users.length, 'utilisateurs')),
  tap(users => this.isLoading = false)
).subscribe(users => this.users = users);

// switchMap() : annule l'Observable précédent, crée un nouveau
// IDÉAL pour la recherche en temps réel
searchInput.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(terme => this.userService.search(terme))
).subscribe(resultats => this.resultats = resultats);

// mergeMap() : exécute TOUS les Observables en parallèle
// Utile pour des requêtes indépendantes
from([1, 2, 3]).pipe(
  mergeMap(id => this.userService.getById(id))
).subscribe(user => this.users.push(user));

// concatMap() : exécute les Observables EN SÉQUENCE
// Utile quand l'ordre est important
from(listeIds).pipe(
  concatMap(id => this.userService.delete(id))
).subscribe(result => console.log('Supprimé'));

// exhaustMap() : ignore les nouveaux si un Observable est en cours
// Utile pour les formulaires (évite les double-soumissions)
submitButton.clicks.pipe(
  exhaustMap(() => this.userService.create(this.formData))
).subscribe(result => console.log('Créé :', result));
```

### 6.4 Gestion des erreurs

```typescript
import { catchError, retry, retryWhen, delay } from 'rxjs/operators';
import { throwError, of } from 'rxjs';

// catchError : intercepte et gère les erreurs
this.userService.getAll().pipe(
  catchError(error => {
    console.error('Erreur :', error);
    // Option 1 : retourner une valeur de remplacement
    return of([]);
    // Option 2 : re-lancer une erreur transformée
    // return throwError(() => new Error('Impossible de charger les utilisateurs'));
  })
).subscribe(users => this.users = users);

// retry(n) : réessaie N fois avant d'échouer
this.apiService.getData().pipe(
  retry(3),           // 3 tentatives
  catchError(err => of(null))
).subscribe(data => this.data = data);
```

### 6.5 Combinaison d'Observables

```typescript
import { combineLatest, forkJoin, zip } from 'rxjs';

// forkJoin : attend que TOUS les Observables se complètent
// Parfait pour charger des données en parallèle au démarrage
forkJoin({
  users: this.userService.getAll(),
  products: this.productService.getAll(),
  categories: this.categoryService.getAll()
}).subscribe(({ users, products, categories }) => {
  this.users = users;
  this.products = products;
  this.categories = categories;
});

// combineLatest : émet à chaque fois que N'IMPORTE QUEL Observable émet
// Parfait pour combiner des filtres
combineLatest([
  this.searchTerm$,
  this.categoryFilter$,
  this.statusFilter$
]).pipe(
  switchMap(([terme, categorie, statut]) =>
    this.productService.search(terme, categorie, statut)
  )
).subscribe(produits => this.produits = produits);
```

### 6.6 Opérateurs de recherche en temps réel

```typescript
// search.component.ts — Exemple complet de recherche
@Component({
  selector: 'app-search',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule],
  template: `
    <input [formControl]="searchControl" placeholder="Rechercher...">
    <div *ngIf="isSearching">Recherche en cours...</div>
    <ul>
      <li *ngFor="let result of results">{{ result.nom }}</li>
    </ul>
  `
})
export class SearchComponent implements OnInit, OnDestroy {

  searchControl = new FormControl('');
  results: User[] = [];
  isSearching = false;
  private destroy$ = new Subject<void>();

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.searchControl.valueChanges.pipe(
      debounceTime(300),          // Attend 300ms après la dernière frappe
      distinctUntilChanged(),     // N'émet que si la valeur a changé
      tap(() => this.isSearching = true),
      switchMap(terme =>          // Annule la requête précédente
        this.userService.search(terme || '').pipe(
          catchError(() => of([]))  // Gère les erreurs sans interrompre
        )
      ),
      tap(() => this.isSearching = false),
      takeUntil(this.destroy$)
    ).subscribe(results => this.results = results);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### 6.7 Subjects

```typescript
import { Subject, BehaviorSubject, ReplaySubject } from 'rxjs';

// Subject : Observable + Observer, pas de valeur initiale
const subject$ = new Subject<string>();
subject$.subscribe(v => console.log('A:', v));
subject$.subscribe(v => console.log('B:', v));
subject$.next('Bonjour');  // A: Bonjour, B: Bonjour
subject$.next('Monde');    // A: Monde, B: Monde

// BehaviorSubject : garde la DERNIÈRE valeur (valeur initiale requise)
// Parfait pour l'état partagé (utilisateur connecté, thème...)
const userState$ = new BehaviorSubject<User | null>(null);
userState$.next(currentUser);       // Met à jour
const lastValue = userState$.value; // Accès synchrone à la valeur actuelle

// Service d'authentification typique
@Injectable({ providedIn: 'root' })
export class AuthService {
  private currentUser$ = new BehaviorSubject<User | null>(null);

  // Observable pour les composants qui s'abonnent
  user$ = this.currentUser$.asObservable();

  login(credentials: Credentials): Observable<User> {
    return this.http.post<User>('/api/login', credentials).pipe(
      tap(user => this.currentUser$.next(user))
    );
  }

  logout(): void {
    this.currentUser$.next(null);
    localStorage.removeItem('token');
  }

  isLoggedIn(): boolean {
    return this.currentUser$.value !== null;
  }
}

// ReplaySubject : rejoue les N dernières valeurs aux nouveaux abonnés
const replay$ = new ReplaySubject<number>(3); // Conserve les 3 dernières
replay$.next(1);
replay$.next(2);
replay$.next(3);
replay$.next(4);
replay$.subscribe(v => console.log(v)); // Reçoit immédiatement 2, 3, 4
```

### 6.8 Gestion des Subscriptions

```typescript
// MAUVAISE PRATIQUE : fuite mémoire
@Component({ ... })
export class MauvaisComponent implements OnInit {
  ngOnInit(): void {
    // Sans unsubscribe : le composant reste en mémoire !
    this.userService.getAll().subscribe(users => this.users = users);
  }
}

// BONNE PRATIQUE 1 : takeUntil + Subject
@Component({ ... })
export class BonComposant1 implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    this.userService.getAll().pipe(
      takeUntil(this.destroy$)  // Se désabonne automatiquement à la destruction
    ).subscribe(users => this.users = users);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// BONNE PRATIQUE 2 : takeUntilDestroyed (Angular 16+)
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { DestroyRef, inject } from '@angular/core';

@Component({ ... })
export class BonComposant2 implements OnInit {
  private destroyRef = inject(DestroyRef);

  ngOnInit(): void {
    this.userService.getAll().pipe(
      takeUntilDestroyed(this.destroyRef)
    ).subscribe(users => this.users = users);
  }
}

// BONNE PRATIQUE 3 : async pipe (recommandé pour les templates)
@Component({
  template: `
    <!-- Le pipe async gère subscribe ET unsubscribe automatiquement -->
    <ul>
      <li *ngFor="let user of users$ | async">{{ user.nom }}</li>
    </ul>
    <!-- Avec chargement conditionnel -->
    <ng-container *ngIf="user$ | async as user">
      <h1>{{ user.nom }}</h1>
    </ng-container>
  `
})
export class AsyncPipeComposant {
  // On expose l'Observable directement, sans subscribe dans le TypeScript
  users$ = this.userService.getAll();
  user$ = this.authService.user$;

  constructor(
    private userService: UserService,
    private authService: AuthService
  ) {}
}
```

---

## 7. Exercices pratiques

### Exercice 1 — Composant de carte utilisateur

Créez un composant `UserCardComponent` qui :
- Reçoit un objet `User` via `@Input()`
- Affiche le nom, l'email et le rôle
- Émet un événement `@Output() selected` au clic
- Change de couleur au survol (directive ou ngClass)
- Affiche un badge différent selon le rôle (`admin` / `user`)

### Exercice 2 — Liste filtrable

Créez une liste d'utilisateurs avec :
- Champ de recherche avec `[(ngModel)]`
- Filtrage en temps réel avec un pipe personnalisé `FilterPipe`
- Tri par nom avec un bouton
- Indicateur "Aucun résultat" si la liste filtrée est vide
- `trackBy` pour optimiser les performances

### Exercice 3 — Service HTTP et gestion des états

Créez un `ProductService` avec :
- `getAll()`, `getById(id)`, `create()`, `update()`, `delete()`
- Gestion des erreurs avec `catchError`
- Composant qui affiche un spinner pendant le chargement
- Gestion des états : `loading`, `success`, `error`
- `takeUntilDestroyed` pour la gestion des subscriptions

### Exercice 4 — Recherche en temps réel RxJS

Implémentez une barre de recherche qui :
- Utilise `debounceTime(400)` et `distinctUntilChanged()`
- Appelle une API avec `switchMap`
- Gère les erreurs sans interrompre le flux
- Affiche le nombre de résultats

### Exercice 5 — Communication multi-composants

Créez une application avec :
- `ParentComponent` : contient la liste et le formulaire
- `ListComponent` : affiche les items, émet des événements de sélection/suppression
- `FormComponent` : formulaire d'ajout/édition, émet les données
- Un `SharedDataService` avec `BehaviorSubject` pour partager l'état

---

## Résumé et bonnes pratiques

| Bonne pratique                          | Explication                                              |
|-----------------------------------------|----------------------------------------------------------|
| Utiliser `standalone: true`             | Plus simple, moins de verbosité que NgModule             |
| `async` pipe dans les templates         | Gestion automatique des subscriptions                    |
| `takeUntilDestroyed()` pour RxJS        | Nettoyage automatique sans boilerplate                   |
| `TrackBy` dans `*ngFor`                 | Évite de recréer tous les éléments DOM                   |
| `ChangeDetectionStrategy.OnPush`        | Améliore les performances pour les composants purs       |
| `@Input({ required: true })`            | Validation des inputs à la compilation (Angular 16+)     |
| Typer toutes les réponses HTTP          | `http.get<User[]>()` plutôt que `http.get()`             |
| Centraliser la gestion des erreurs      | Un seul endroit dans le service pour `handleError()`     |
| Utiliser `inject()` plutôt que constructeur | Plus flexible, fonctionne en dehors des constructeurs |
| Pure pipes par défaut                   | Meilleures performances que les pipes impures            |
