# Module 09 — Angular UI : Bootstrap 5 & Angular Material

> **Programme** : Formation Fullstack Java / Angular Senior  
> **Niveau** : Intermédiaire → Senior  
> **Durée estimée** : 2 jours (16 heures)  
> **Prérequis** : Modules 07 et 08 (Angular Fondamentaux & Avancé)

---

## Objectifs pédagogiques

À l'issue de ce module, le stagiaire sera capable de :

1. Intégrer et configurer **Bootstrap 5** dans un projet Angular
2. Exploiter le **système de grille responsive** de Bootstrap pour des mises en page adaptatives
3. Utiliser les **composants Bootstrap essentiels** (Navbar, Cards, Modals, Forms, Tables)
4. Installer et configurer **Angular Material** avec un thème personnalisé
5. Mettre en oeuvre les **composants Material Design** les plus courants dans une application Angular
6. Construire un tableau de bord complet avec **sidenav, toolbar, table triable et paginée**
7. Choisir entre Bootstrap et Angular Material selon le contexte du projet
8. Appliquer les principes du **design responsive** et de l'**expérience utilisateur (UX)**
9. Créer des **animations Angular** fluides et performantes
10. Implémenter des techniques avancées : skeleton loading, dark mode, lazy loading d'images

---

## Partie 1 — Bootstrap 5 avec Angular

### 1.1 Installation et configuration

Bootstrap 5 est un framework CSS/JS front-end. Dans Angular, on l'installe via npm et on le configure dans `angular.json`.

#### Installation

```bash
npm install bootstrap
# Optionnel : icônes Bootstrap
npm install bootstrap-icons
```

#### Configuration dans `angular.json`

Ouvrir `angular.json` et modifier la section `build > options` :

```json
{
  "projects": {
    "mon-app": {
      "architect": {
        "build": {
          "options": {
            "styles": [
              "node_modules/bootstrap/dist/css/bootstrap.min.css",
              "node_modules/bootstrap-icons/font/bootstrap-icons.css",
              "src/styles.scss"
            ],
            "scripts": [
              "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"
            ]
          }
        }
      }
    }
  }
}
```

> **Bonne pratique** : Utiliser `bootstrap/dist/css/bootstrap.min.css` en production. En développement, on peut utiliser la version non minifiée pour faciliter le débogage.

#### Import SCSS (méthode recommandée)

Dans `styles.scss` (permet la personnalisation via variables SCSS) :

```scss
// Personnalisation des variables AVANT l'import
$primary: #0d6efd;
$border-radius: 0.5rem;
$font-family-sans-serif: 'Inter', sans-serif;

// Import Bootstrap
@import 'bootstrap/scss/bootstrap';

// Import des icônes
@import 'bootstrap-icons/font/bootstrap-icons';
```

---

### 1.2 Système de grille Bootstrap

Le système de grille Bootstrap est basé sur **12 colonnes** et utilise **Flexbox**.

#### Structure de base

```html
<div class="container">
  <div class="row">
    <div class="col-md-6 col-lg-4">Colonne 1</div>
    <div class="col-md-6 col-lg-4">Colonne 2</div>
    <div class="col-md-12 col-lg-4">Colonne 3</div>
  </div>
</div>
```

#### Breakpoints Bootstrap 5

| Classe | Breakpoint | Largeur minimale | Appareil cible |
|--------|-----------|-----------------|----------------|
| `col-` (xs) | < 576px | Aucune (default) | Mobiles portrait |
| `col-sm-` | ≥ 576px | 540px container | Mobiles paysage |
| `col-md-` | ≥ 768px | 720px container | Tablettes |
| `col-lg-` | ≥ 992px | 960px container | Desktops |
| `col-xl-` | ≥ 1200px | 1140px container | Grand écran |
| `col-xxl-` | ≥ 1400px | 1320px container | Très grand écran |

#### Containers

```html
<!-- Container responsive (s'adapte aux breakpoints) -->
<div class="container">...</div>

<!-- Container fluide (100% de largeur) -->
<div class="container-fluid">...</div>

<!-- Container responsive jusqu'à un breakpoint -->
<div class="container-lg">...</div>
```

#### Exemple de layout complexe

```html
<div class="container-xl py-4">
  <div class="row g-3">
    <!-- Sidebar -->
    <div class="col-12 col-md-3 col-lg-2">
      <nav class="d-flex flex-column gap-2">
        <a class="btn btn-outline-primary text-start">Tableau de bord</a>
        <a class="btn btn-outline-secondary text-start">Utilisateurs</a>
        <a class="btn btn-outline-secondary text-start">Rapports</a>
      </nav>
    </div>

    <!-- Contenu principal -->
    <div class="col-12 col-md-9 col-lg-10">
      <div class="row g-3">
        <div class="col-12 col-sm-6 col-xl-3" *ngFor="let stat of stats">
          <div class="card shadow-sm">
            <div class="card-body">
              <h5 class="card-title">{{ stat.title }}</h5>
              <p class="card-text fs-3 fw-bold">{{ stat.value }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```

---

### 1.3 Composants Bootstrap essentiels

#### Navbar responsive

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
  <div class="container-fluid">
    <!-- Logo / Marque -->
    <a class="navbar-brand d-flex align-items-center gap-2" routerLink="/">
      <i class="bi bi-layers-fill"></i>
      MonApplication
    </a>

    <!-- Toggle mobile -->
    <button class="navbar-toggler" type="button"
            data-bs-toggle="collapse" data-bs-target="#navMenu">
      <span class="navbar-toggler-icon"></span>
    </button>

    <!-- Menu -->
    <div class="collapse navbar-collapse" id="navMenu">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item">
          <a class="nav-link active" routerLink="/dashboard" routerLinkActive="active">
            Tableau de bord
          </a>
        </li>
        <li class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" data-bs-toggle="dropdown">
            Administration
          </a>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" routerLink="/users">Utilisateurs</a></li>
            <li><a class="dropdown-item" routerLink="/roles">Rôles</a></li>
            <li><hr class="dropdown-divider"></li>
            <li><a class="dropdown-item" routerLink="/settings">Paramètres</a></li>
          </ul>
        </li>
      </ul>
      <!-- Bouton utilisateur -->
      <div class="d-flex align-items-center gap-2">
        <span class="badge bg-success">{{ currentUser?.role }}</span>
        <button class="btn btn-outline-light btn-sm" (click)="logout()">
          <i class="bi bi-box-arrow-right me-1"></i>Déconnexion
        </button>
      </div>
    </div>
  </div>
</nav>
```

#### Cards, Badges, Alerts

```html
<!-- Card avec header, body, footer -->
<div class="card border-0 shadow">
  <div class="card-header bg-white border-bottom">
    <h5 class="mb-0 d-flex align-items-center gap-2">
      <i class="bi bi-people text-primary"></i>
      Utilisateurs actifs
      <span class="badge bg-primary ms-auto">{{ users.length }}</span>
    </h5>
  </div>
  <div class="card-body">
    <p class="card-text text-muted">Dernière mise à jour : {{ lastUpdate | date:'short' }}</p>
  </div>
  <div class="card-footer text-muted small">
    <i class="bi bi-clock me-1"></i>Il y a 5 minutes
  </div>
</div>

<!-- Alerts avec fermeture -->
<div class="alert alert-success alert-dismissible fade show" role="alert">
  <i class="bi bi-check-circle me-2"></i>
  <strong>Succès !</strong> L'opération a été effectuée avec succès.
  <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
</div>

<!-- Badges dans un contexte Angular -->
<span class="badge" [ngClass]="{
  'bg-success': user.status === 'ACTIF',
  'bg-warning text-dark': user.status === 'EN_ATTENTE',
  'bg-danger': user.status === 'INACTIF'
}">
  {{ user.status }}
</span>
```

#### Forms avec validation visuelle

```html
<form [formGroup]="userForm" (ngSubmit)="onSubmit()" novalidate>
  <div class="row g-3">
    <div class="col-md-6">
      <label class="form-label fw-semibold" for="firstName">Prénom</label>
      <input type="text" id="firstName" class="form-control"
             formControlName="firstName"
             [ngClass]="{
               'is-valid': firstName?.valid && firstName?.touched,
               'is-invalid': firstName?.invalid && firstName?.touched
             }"
             placeholder="Jean">
      <div class="valid-feedback">
        <i class="bi bi-check-circle me-1"></i>Prénom valide
      </div>
      <div class="invalid-feedback">
        <span *ngIf="firstName?.errors?.['required']">Le prénom est requis.</span>
        <span *ngIf="firstName?.errors?.['minlength']">
          Minimum {{ firstName?.errors?.['minlength'].requiredLength }} caractères.
        </span>
      </div>
    </div>

    <div class="col-md-6">
      <label class="form-label fw-semibold" for="email">Email</label>
      <div class="input-group">
        <span class="input-group-text"><i class="bi bi-envelope"></i></span>
        <input type="email" id="email" class="form-control"
               formControlName="email"
               [ngClass]="{
                 'is-invalid': email?.invalid && email?.touched
               }">
        <div class="invalid-feedback">Format email invalide.</div>
      </div>
    </div>

    <div class="col-md-6">
      <label class="form-label fw-semibold" for="role">Rôle</label>
      <select id="role" class="form-select" formControlName="role">
        <option value="">-- Choisir un rôle --</option>
        <option *ngFor="let role of roles" [value]="role.id">{{ role.name }}</option>
      </select>
    </div>

    <div class="col-12">
      <button type="submit" class="btn btn-primary"
              [disabled]="userForm.invalid || isSubmitting">
        <span *ngIf="isSubmitting" class="spinner-border spinner-border-sm me-2"></span>
        <i *ngIf="!isSubmitting" class="bi bi-save me-2"></i>
        {{ isSubmitting ? 'Enregistrement...' : 'Enregistrer' }}
      </button>
      <button type="button" class="btn btn-outline-secondary ms-2" (click)="reset()">
        Annuler
      </button>
    </div>
  </div>
</form>
```

#### Tables responsive avec pagination

```html
<div class="table-responsive">
  <table class="table table-striped table-hover align-middle">
    <thead class="table-dark">
      <tr>
        <th scope="col">#</th>
        <th scope="col" (click)="sort('name')" style="cursor:pointer">
          Nom
          <i class="bi" [ngClass]="{
            'bi-sort-up': sortColumn === 'name' && sortDir === 'asc',
            'bi-sort-down': sortColumn === 'name' && sortDir === 'desc',
            'bi-sort': sortColumn !== 'name'
          }"></i>
        </th>
        <th scope="col">Email</th>
        <th scope="col">Statut</th>
        <th scope="col" class="text-end">Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr *ngFor="let user of pagedUsers; trackBy: trackById">
        <td>{{ user.id }}</td>
        <td>
          <div class="d-flex align-items-center gap-2">
            <div class="avatar bg-primary text-white rounded-circle d-flex align-items-center
                        justify-content-center" style="width:32px;height:32px;font-size:14px">
              {{ user.firstName[0] }}{{ user.lastName[0] }}
            </div>
            {{ user.firstName }} {{ user.lastName }}
          </div>
        </td>
        <td>{{ user.email }}</td>
        <td>
          <span class="badge rounded-pill" [ngClass]="getStatusClass(user.status)">
            {{ user.status }}
          </span>
        </td>
        <td class="text-end">
          <div class="btn-group btn-group-sm">
            <button class="btn btn-outline-primary" (click)="editUser(user)">
              <i class="bi bi-pencil"></i>
            </button>
            <button class="btn btn-outline-danger" (click)="deleteUser(user.id)">
              <i class="bi bi-trash"></i>
            </button>
          </div>
        </td>
      </tr>
    </tbody>
  </table>
</div>

<!-- Pagination Bootstrap -->
<nav aria-label="Pagination utilisateurs">
  <ul class="pagination justify-content-center">
    <li class="page-item" [class.disabled]="currentPage === 1">
      <button class="page-link" (click)="goToPage(currentPage - 1)">
        <i class="bi bi-chevron-left"></i>
      </button>
    </li>
    <li class="page-item" *ngFor="let p of pages"
        [class.active]="p === currentPage">
      <button class="page-link" (click)="goToPage(p)">{{ p }}</button>
    </li>
    <li class="page-item" [class.disabled]="currentPage === totalPages">
      <button class="page-link" (click)="goToPage(currentPage + 1)">
        <i class="bi bi-chevron-right"></i>
      </button>
    </li>
  </ul>
</nav>
```

---

### 1.4 ng-bootstrap — Composants Angular natifs

`ng-bootstrap` réimplémente les composants Bootstrap en directives/composants Angular purs, **sans dépendance à bootstrap.js**.

#### Installation

```bash
npm install @ng-bootstrap/ng-bootstrap
```

#### Import dans `app.module.ts`

```typescript
import { NgbModule } from '@ng-bootstrap/ng-bootstrap';

@NgModule({
  imports: [NgbModule]
})
export class AppModule {}
```

#### Ou en standalone (Angular 17+)

```typescript
// app.config.ts
import { provideAnimations } from '@angular/platform-browser/animations';
```

```typescript
// component.ts
import { NgbModal, NgbTooltipModule, NgbAccordionModule } from '@ng-bootstrap/ng-bootstrap';
```

#### Modal ng-bootstrap

```typescript
// user-delete-modal.component.ts
import { Component } from '@angular/core';
import { NgbActiveModal } from '@ng-bootstrap/ng-bootstrap';

@Component({
  selector: 'app-user-delete-modal',
  template: `
    <div class="modal-header">
      <h5 class="modal-title">Confirmer la suppression</h5>
      <button class="btn-close" (click)="modal.dismiss()"></button>
    </div>
    <div class="modal-body">
      <p>Voulez-vous supprimer l'utilisateur <strong>{{ userName }}</strong> ?</p>
      <p class="text-danger small">
        <i class="bi bi-exclamation-triangle me-1"></i>
        Cette action est irréversible.
      </p>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline-secondary" (click)="modal.dismiss()">Annuler</button>
      <button class="btn btn-danger" (click)="modal.close('confirmed')">
        <i class="bi bi-trash me-1"></i>Supprimer
      </button>
    </div>
  `
})
export class UserDeleteModalComponent {
  userName = '';
  constructor(public modal: NgbActiveModal) {}
}
```

```typescript
// users.component.ts
import { NgbModal } from '@ng-bootstrap/ng-bootstrap';

@Component({...})
export class UsersComponent {
  constructor(private modalService: NgbModal) {}

  async deleteUser(user: User): Promise<void> {
    const modalRef = this.modalService.open(UserDeleteModalComponent, {
      centered: true,
      backdrop: 'static'
    });
    modalRef.componentInstance.userName = `${user.firstName} ${user.lastName}`;

    try {
      const result = await modalRef.result;
      if (result === 'confirmed') {
        await this.userService.delete(user.id).toPromise();
        this.loadUsers();
      }
    } catch {
      // Modal fermée sans confirmation
    }
  }
}
```

#### TypeAhead ng-bootstrap

```typescript
import { Component } from '@angular/core';
import { Observable } from 'rxjs';
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs/operators';
import { UserService } from '../services/user.service';

@Component({
  selector: 'app-user-search',
  template: `
    <input type="text" class="form-control"
           [ngbTypeahead]="search"
           [inputFormatter]="formatter"
           [resultFormatter]="formatter"
           (selectItem)="onSelect($event)"
           placeholder="Rechercher un utilisateur..." />
  `
})
export class UserSearchComponent {
  constructor(private userService: UserService) {}

  search = (text$: Observable<string>) =>
    text$.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(term => this.userService.search(term))
    );

  formatter = (user: User) => `${user.firstName} ${user.lastName}`;

  onSelect(event: any): void {
    this.router.navigate(['/users', event.item.id]);
  }
}
```

---

### 1.5 Utilitaires Bootstrap

Bootstrap fournit de nombreuses classes utilitaires CSS.

```html
<!-- Espacements : m-{n} = margin, p-{n} = padding, {0..5 ou auto} -->
<!-- Direction : t=top, b=bottom, s=start, e=end, x=horizontal, y=vertical -->
<div class="mt-3 mb-2 px-4 py-2 ms-auto">Espacement</div>

<!-- Flexbox -->
<div class="d-flex align-items-center justify-content-between flex-wrap gap-2">
  <span>Gauche</span>
  <span>Droite</span>
</div>

<!-- Display responsive -->
<div class="d-none d-md-block">Visible uniquement sur md+</div>
<div class="d-block d-md-none">Visible uniquement en mobile</div>

<!-- Texte -->
<p class="text-primary fw-bold fs-4 text-truncate lh-sm">Texte stylisé</p>

<!-- Couleurs background -->
<div class="bg-primary bg-opacity-10 text-primary p-3 rounded">Bloc coloré</div>

<!-- Shadows et rounded -->
<div class="shadow-sm rounded-3 border p-3">Carte avec ombre</div>
```

---

### 1.6 Ngx-Bootstrap vs Ng-Bootstrap

| Critère | ng-bootstrap | ngx-bootstrap |
|---------|-------------|---------------|
| **Dépendance Bootstrap.js** | Non (Angular pur) | Oui (partielle) |
| **Taille du bundle** | Plus légère | Plus lourde |
| **Composants disponibles** | Essentiel (modal, tooltip, etc.) | Très complet |
| **Compatibilité SSR** | Bonne | Moyenne |
| **Activité communauté** | Active | Active |
| **Recommandation** | Projets Angular modernes | Migration depuis jQuery/Bootstrap |

**Verdict** : Préférer **ng-bootstrap** pour les nouveaux projets Angular.

---

### 1.7 Customisation SCSS et Dark Mode

#### Variables SCSS Bootstrap

```scss
// styles.scss — Surcharger les variables Bootstrap

// Couleurs
$primary: #6366f1;   // Indigo
$secondary: #64748b;
$success: #22c55e;
$danger: #ef4444;
$warning: #f59e0b;
$info: #06b6d4;

// Typographie
$font-family-sans-serif: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
$font-size-base: 0.9375rem;
$headings-font-weight: 600;

// Espacements
$spacer: 1rem;
$border-radius: 0.5rem;
$border-radius-lg: 0.75rem;

// Ombres
$box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1), 0 1px 2px rgba(0, 0, 0, 0.06);
$box-shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);

// Import Bootstrap après les variables
@import 'bootstrap/scss/bootstrap';
```

#### Dark Mode (Bootstrap 5.3+)

```html
<!-- Attribut data-bs-theme sur la balise html ou un conteneur -->
<html data-bs-theme="dark">
```

```typescript
// theme.service.ts
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private darkMode = signal<boolean>(false);

  toggle(): void {
    this.darkMode.update(v => !v);
    document.documentElement.setAttribute(
      'data-bs-theme',
      this.darkMode() ? 'dark' : 'light'
    );
    localStorage.setItem('theme', this.darkMode() ? 'dark' : 'light');
  }

  initialize(): void {
    const saved = localStorage.getItem('theme');
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const isDark = saved === 'dark' || (!saved && prefersDark);
    if (isDark) this.toggle();
  }
}
```

---

## Partie 2 — Angular Material

### 2.1 Installation et configuration

```bash
ng add @angular/material
```

Cette commande interactive :
- Installe `@angular/material` et `@angular/cdk`
- Propose le choix d'un thème
- Configure les animations dans `app.module.ts`
- Importe les polices Google et les icônes Material

#### Thèmes disponibles

| Thème | Description |
|-------|-------------|
| `indigo-pink` | Indigo + Rose (défaut) |
| `deeppurple-amber` | Violet foncé + Ambre |
| `pink-bluegrey` | Rose + Bleu-gris |
| `purple-green` | Violet + Vert |

Dans `styles.scss` :

```scss
@use '@angular/material' as mat;

// Inclure les styles de base
@include mat.core();

// Définir la palette de couleurs
$my-primary: mat.define-palette(mat.$indigo-palette, 600);
$my-accent: mat.define-palette(mat.$pink-palette, A200, A100, A400);
$my-warn: mat.define-palette(mat.$red-palette);

// Créer le thème
$my-theme: mat.define-light-theme((
  color: (
    primary: $my-primary,
    accent: $my-accent,
    warn: $my-warn,
  ),
  typography: mat.define-typography-config(
    $font-family: 'Inter, sans-serif',
    $headline-1: mat.define-typography-level(96px, 96px, 300),
  ),
  density: 0
));

// Appliquer le thème
@include mat.all-component-themes($my-theme);
```

---

### 2.2 Configuration des modules Material

#### Approche modulaire (Angular < 17)

```typescript
// material.module.ts — Module centralisé
import { NgModule } from '@angular/core';
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';
import { MatToolbarModule } from '@angular/material/toolbar';
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatTableModule } from '@angular/material/table';
import { MatSortModule } from '@angular/material/sort';
import { MatPaginatorModule } from '@angular/material/paginator';
import { MatDialogModule } from '@angular/material/dialog';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { MatSelectModule } from '@angular/material/select';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatRadioModule } from '@angular/material/radio';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatNativeDateModule } from '@angular/material/core';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatChipsModule } from '@angular/material/chips';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatTabsModule } from '@angular/material/tabs';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatIconModule } from '@angular/material/icon';
import { MatTooltipModule } from '@angular/material/tooltip';
import { MatMenuModule } from '@angular/material/menu';
import { MatBadgeModule } from '@angular/material/badge';
import { MatListModule } from '@angular/material/list';
import { MatDividerModule } from '@angular/material/divider';

const MATERIAL_MODULES = [
  MatButtonModule, MatCardModule, MatToolbarModule, MatSidenavModule,
  MatTableModule, MatSortModule, MatPaginatorModule, MatDialogModule,
  MatSnackBarModule, MatFormFieldModule, MatInputModule, MatSelectModule,
  MatCheckboxModule, MatRadioModule, MatDatepickerModule, MatNativeDateModule,
  MatProgressBarModule, MatProgressSpinnerModule, MatChipsModule,
  MatAutocompleteModule, MatTabsModule, MatExpansionModule, MatIconModule,
  MatTooltipModule, MatMenuModule, MatBadgeModule, MatListModule, MatDividerModule
];

@NgModule({
  imports: MATERIAL_MODULES,
  exports: MATERIAL_MODULES
})
export class MaterialModule {}
```

---

### 2.3 Composants Material essentiels

#### MatToolbar + MatSidenav — Layout principal

```typescript
// app.component.ts
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss']
})
export class AppComponent {
  isMobile = false;
  sidenavMode: MatDrawerMode = 'side';
  sidenavOpened = true;

  constructor(private breakpointObserver: BreakpointObserver) {
    this.breakpointObserver
      .observe([Breakpoints.Handset])
      .subscribe(result => {
        this.isMobile = result.matches;
        this.sidenavMode = result.matches ? 'over' : 'side';
        this.sidenavOpened = !result.matches;
      });
  }
}
```

```html
<!-- app.component.html -->
<mat-toolbar color="primary" class="toolbar">
  <button mat-icon-button (click)="sidenav.toggle()">
    <mat-icon>menu</mat-icon>
  </button>
  <span class="toolbar-title">MonApp Dashboard</span>
  <span class="toolbar-spacer"></span>

  <!-- Notifications -->
  <button mat-icon-button [matBadge]="notificationCount" matBadgeColor="warn">
    <mat-icon>notifications</mat-icon>
  </button>

  <!-- Menu utilisateur -->
  <button mat-icon-button [matMenuTriggerFor]="userMenu">
    <mat-icon>account_circle</mat-icon>
  </button>
  <mat-menu #userMenu="matMenu">
    <button mat-menu-item routerLink="/profile">
      <mat-icon>person</mat-icon> Mon profil
    </button>
    <button mat-menu-item routerLink="/settings">
      <mat-icon>settings</mat-icon> Paramètres
    </button>
    <mat-divider></mat-divider>
    <button mat-menu-item (click)="logout()">
      <mat-icon>exit_to_app</mat-icon> Déconnexion
    </button>
  </mat-menu>
</mat-toolbar>

<mat-sidenav-container class="sidenav-container">
  <mat-sidenav #sidenav [mode]="sidenavMode" [opened]="sidenavOpened"
               class="app-sidenav">
    <mat-nav-list>
      <h3 mat-subheader>Navigation</h3>
      <a mat-list-item routerLink="/dashboard" routerLinkActive="active-link">
        <mat-icon matListItemIcon>dashboard</mat-icon>
        <span matListItemTitle>Tableau de bord</span>
      </a>
      <a mat-list-item routerLink="/users" routerLinkActive="active-link">
        <mat-icon matListItemIcon>people</mat-icon>
        <span matListItemTitle>Utilisateurs</span>
      </a>
      <a mat-list-item routerLink="/reports" routerLinkActive="active-link">
        <mat-icon matListItemIcon>bar_chart</mat-icon>
        <span matListItemTitle>Rapports</span>
      </a>
      <mat-divider></mat-divider>
      <h3 mat-subheader>Administration</h3>
      <a mat-list-item routerLink="/settings" routerLinkActive="active-link">
        <mat-icon matListItemIcon>settings</mat-icon>
        <span matListItemTitle>Paramètres</span>
      </a>
    </mat-nav-list>
  </mat-sidenav>

  <mat-sidenav-content class="main-content">
    <router-outlet></router-outlet>
  </mat-sidenav-content>
</mat-sidenav-container>
```

#### MatTable avec MatSort et MatPaginator

```typescript
// users-table.component.ts
import { Component, OnInit, ViewChild, AfterViewInit } from '@angular/core';
import { MatTableDataSource } from '@angular/material/table';
import { MatSort } from '@angular/material/sort';
import { MatPaginator } from '@angular/material/paginator';
import { User } from '../models/user.model';
import { UserService } from '../services/user.service';

@Component({
  selector: 'app-users-table',
  templateUrl: './users-table.component.html'
})
export class UsersTableComponent implements OnInit, AfterViewInit {
  displayedColumns = ['id', 'avatar', 'name', 'email', 'role', 'status', 'actions'];
  dataSource = new MatTableDataSource<User>([]);
  isLoading = true;
  filterValue = '';

  @ViewChild(MatSort) sort!: MatSort;
  @ViewChild(MatPaginator) paginator!: MatPaginator;

  constructor(
    private userService: UserService,
    private dialog: MatDialog,
    private snackBar: MatSnackBar
  ) {}

  ngOnInit(): void {
    this.loadUsers();
  }

  ngAfterViewInit(): void {
    this.dataSource.sort = this.sort;
    this.dataSource.paginator = this.paginator;

    // Personnaliser le filtrage
    this.dataSource.filterPredicate = (user: User, filter: string) => {
      const search = filter.toLowerCase();
      return user.firstName.toLowerCase().includes(search)
        || user.lastName.toLowerCase().includes(search)
        || user.email.toLowerCase().includes(search);
    };
  }

  loadUsers(): void {
    this.isLoading = true;
    this.userService.getAll().subscribe({
      next: users => {
        this.dataSource.data = users;
        this.isLoading = false;
      },
      error: () => {
        this.isLoading = false;
        this.snackBar.open('Erreur lors du chargement', 'Fermer', { duration: 3000 });
      }
    });
  }

  applyFilter(event: Event): void {
    this.filterValue = (event.target as HTMLInputElement).value;
    this.dataSource.filter = this.filterValue.trim().toLowerCase();
  }

  openEditDialog(user: User): void {
    const dialogRef = this.dialog.open(UserEditDialogComponent, {
      width: '600px',
      data: { user: { ...user } }
    });
    dialogRef.afterClosed().subscribe(result => {
      if (result) this.loadUsers();
    });
  }

  deleteUser(id: number): void {
    const dialogRef = this.dialog.open(ConfirmDialogComponent, {
      data: { message: 'Confirmer la suppression ?' }
    });
    dialogRef.afterClosed().subscribe(confirmed => {
      if (confirmed) {
        this.userService.delete(id).subscribe(() => {
          this.snackBar.open('Utilisateur supprimé', 'OK', { duration: 2000 });
          this.loadUsers();
        });
      }
    });
  }
}
```

```html
<!-- users-table.component.html -->
<mat-card>
  <mat-card-header>
    <mat-card-title>Gestion des utilisateurs</mat-card-title>
    <mat-card-subtitle>{{ dataSource.data.length }} utilisateurs</mat-card-subtitle>
  </mat-card-header>

  <mat-card-content>
    <!-- Barre de filtrage -->
    <mat-form-field appearance="outline" class="filter-field">
      <mat-label>Rechercher</mat-label>
      <input matInput (keyup)="applyFilter($event)" placeholder="Nom, email...">
      <mat-icon matSuffix>search</mat-icon>
    </mat-form-field>

    <!-- Spinner de chargement -->
    <div *ngIf="isLoading" class="loading-container">
      <mat-progress-spinner mode="indeterminate" diameter="50"></mat-progress-spinner>
    </div>

    <!-- Table Material -->
    <table mat-table [dataSource]="dataSource" matSort class="full-width-table"
           [hidden]="isLoading">
      <!-- Colonne ID -->
      <ng-container matColumnDef="id">
        <th mat-header-cell *matHeaderCellDef mat-sort-header>ID</th>
        <td mat-cell *matCellDef="let user">{{ user.id }}</td>
      </ng-container>

      <!-- Colonne Nom -->
      <ng-container matColumnDef="name">
        <th mat-header-cell *matHeaderCellDef mat-sort-header>Nom</th>
        <td mat-cell *matCellDef="let user">
          {{ user.firstName }} {{ user.lastName }}
        </td>
      </ng-container>

      <!-- Colonne Email -->
      <ng-container matColumnDef="email">
        <th mat-header-cell *matHeaderCellDef mat-sort-header>Email</th>
        <td mat-cell *matCellDef="let user">{{ user.email }}</td>
      </ng-container>

      <!-- Colonne Statut -->
      <ng-container matColumnDef="status">
        <th mat-header-cell *matHeaderCellDef>Statut</th>
        <td mat-cell *matCellDef="let user">
          <mat-chip [color]="user.status === 'ACTIF' ? 'primary' : 'warn'" selected>
            {{ user.status }}
          </mat-chip>
        </td>
      </ng-container>

      <!-- Colonne Actions -->
      <ng-container matColumnDef="actions" stickyEnd>
        <th mat-header-cell *matHeaderCellDef>Actions</th>
        <td mat-cell *matCellDef="let user">
          <button mat-icon-button color="primary" (click)="openEditDialog(user)"
                  matTooltip="Modifier">
            <mat-icon>edit</mat-icon>
          </button>
          <button mat-icon-button color="warn" (click)="deleteUser(user.id)"
                  matTooltip="Supprimer">
            <mat-icon>delete</mat-icon>
          </button>
        </td>
      </ng-container>

      <tr mat-header-row *matHeaderRowDef="displayedColumns; sticky: true"></tr>
      <tr mat-row *matRowDef="let row; columns: displayedColumns;"
          (click)="selectRow(row)"></tr>

      <!-- Ligne vide -->
      <tr class="mat-row" *matNoDataRow>
        <td class="mat-cell" [attr.colspan]="displayedColumns.length" style="text-align:center;padding:20px">
          <mat-icon>search_off</mat-icon>
          Aucun résultat pour "{{ filterValue }}"
        </td>
      </tr>
    </table>

    <mat-paginator [pageSizeOptions]="[10, 25, 50]" [pageSize]="25"
                   showFirstLastButtons aria-label="Paginer les utilisateurs">
    </mat-paginator>
  </mat-card-content>
</mat-card>
```

#### MatDialog — Dialogues modales

```typescript
// user-edit-dialog.component.ts
import { Component, Inject } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MAT_DIALOG_DATA, MatDialogRef } from '@angular/material/dialog';

@Component({
  selector: 'app-user-edit-dialog',
  template: `
    <h2 mat-dialog-title>
      <mat-icon>person_edit</mat-icon>
      {{ data.user.id ? 'Modifier' : 'Créer' }} un utilisateur
    </h2>

    <mat-dialog-content [formGroup]="form">
      <div class="dialog-form-grid">
        <mat-form-field appearance="outline">
          <mat-label>Prénom</mat-label>
          <input matInput formControlName="firstName">
          <mat-error *ngIf="form.get('firstName')?.hasError('required')">
            Requis
          </mat-error>
        </mat-form-field>

        <mat-form-field appearance="outline">
          <mat-label>Nom</mat-label>
          <input matInput formControlName="lastName">
        </mat-form-field>

        <mat-form-field appearance="outline" class="full-width">
          <mat-label>Email</mat-label>
          <input matInput type="email" formControlName="email">
          <mat-icon matSuffix>email</mat-icon>
          <mat-error *ngIf="form.get('email')?.hasError('email')">
            Format invalide
          </mat-error>
        </mat-form-field>

        <mat-form-field appearance="outline">
          <mat-label>Rôle</mat-label>
          <mat-select formControlName="role">
            <mat-option value="ADMIN">Administrateur</mat-option>
            <mat-option value="USER">Utilisateur</mat-option>
            <mat-option value="VIEWER">Lecteur</mat-option>
          </mat-select>
        </mat-form-field>

        <mat-form-field appearance="outline">
          <mat-label>Date de naissance</mat-label>
          <input matInput [matDatepicker]="dp" formControlName="birthDate">
          <mat-datepicker-toggle matSuffix [for]="dp"></mat-datepicker-toggle>
          <mat-datepicker #dp></mat-datepicker>
        </mat-form-field>
      </div>
    </mat-dialog-content>

    <mat-dialog-actions align="end">
      <button mat-button mat-dialog-close>Annuler</button>
      <button mat-raised-button color="primary"
              [disabled]="form.invalid" (click)="save()">
        <mat-icon>save</mat-icon> Enregistrer
      </button>
    </mat-dialog-actions>
  `
})
export class UserEditDialogComponent {
  form: FormGroup;

  constructor(
    private fb: FormBuilder,
    public dialogRef: MatDialogRef<UserEditDialogComponent>,
    @Inject(MAT_DIALOG_DATA) public data: { user: User }
  ) {
    this.form = this.fb.group({
      firstName: [data.user.firstName, [Validators.required, Validators.minLength(2)]],
      lastName: [data.user.lastName, Validators.required],
      email: [data.user.email, [Validators.required, Validators.email]],
      role: [data.user.role, Validators.required],
      birthDate: [data.user.birthDate]
    });
  }

  save(): void {
    if (this.form.valid) {
      this.dialogRef.close({ ...this.data.user, ...this.form.value });
    }
  }
}
```

#### MatSnackBar — Notifications toast

```typescript
// notification.service.ts
import { Injectable } from '@angular/core';
import { MatSnackBar, MatSnackBarConfig } from '@angular/material/snack-bar';

@Injectable({ providedIn: 'root' })
export class NotificationService {
  constructor(private snackBar: MatSnackBar) {}

  success(message: string): void {
    this.show(message, 'success-snackbar');
  }

  error(message: string): void {
    this.show(message, 'error-snackbar', 5000);
  }

  warning(message: string): void {
    this.show(message, 'warning-snackbar', 4000);
  }

  private show(message: string, panelClass: string, duration = 3000): void {
    this.snackBar.open(message, 'Fermer', {
      duration,
      horizontalPosition: 'right',
      verticalPosition: 'top',
      panelClass: [panelClass]
    });
  }
}
```

```scss
// styles.scss — Couleurs des snackbars
.success-snackbar { background: #22c55e; color: white; }
.error-snackbar   { background: #ef4444; color: white; }
.warning-snackbar { background: #f59e0b; color: white; }
```

---

### 2.4 CDK — Component Dev Kit

Le CDK est la couche d'abstraction bas-niveau d'Angular Material.

```typescript
// Drag & Drop — réordonnancement de liste
import { CdkDragDrop, moveItemInArray, transferArrayItem } from '@angular/cdk/drag-drop';

@Component({
  template: `
    <div cdkDropList (cdkDropListDropped)="drop($event)" class="task-list">
      <div *ngFor="let task of tasks" cdkDrag class="task-item">
        <mat-icon cdkDragHandle>drag_indicator</mat-icon>
        {{ task.title }}
      </div>
    </div>
  `
})
export class KanbanComponent {
  tasks = [
    { id: 1, title: 'Tâche 1' },
    { id: 2, title: 'Tâche 2' },
    { id: 3, title: 'Tâche 3' }
  ];

  drop(event: CdkDragDrop<any[]>): void {
    moveItemInArray(this.tasks, event.previousIndex, event.currentIndex);
  }
}
```

#### Virtual Scrolling (CDK)

```typescript
import { ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  template: `
    <!-- Affiche 10000 éléments sans problème de performance -->
    <cdk-virtual-scroll-viewport itemSize="56" class="viewport">
      <div *cdkVirtualFor="let user of users" class="user-row">
        {{ user.name }}
      </div>
    </cdk-virtual-scroll-viewport>
  `,
  styles: [`.viewport { height: 400px; }`]
})
export class VirtualListComponent {
  users = Array.from({ length: 10000 }, (_, i) => ({ name: `User ${i}` }));
}
```

---

## Partie 3 — Design Responsive et UX

### 3.1 BreakpointObserver (Angular CDK)

```typescript
import { BreakpointObserver, Breakpoints } from '@angular/cdk/layout';

@Injectable({ providedIn: 'root' })
export class LayoutService {
  private breakpointObserver = inject(BreakpointObserver);

  isMobile$ = this.breakpointObserver
    .observe([Breakpoints.Handset])
    .pipe(map(result => result.matches));

  isTablet$ = this.breakpointObserver
    .observe([Breakpoints.Tablet])
    .pipe(map(result => result.matches));

  currentBreakpoint$ = this.breakpointObserver
    .observe([Breakpoints.XSmall, Breakpoints.Small, Breakpoints.Medium, Breakpoints.Large])
    .pipe(
      map(result => {
        if (result.breakpoints[Breakpoints.XSmall]) return 'XSmall';
        if (result.breakpoints[Breakpoints.Small]) return 'Small';
        if (result.breakpoints[Breakpoints.Medium]) return 'Medium';
        return 'Large';
      })
    );
}
```

### 3.2 Animations Angular

```typescript
// animations.ts — Définitions réutilisables
import { trigger, state, style, transition, animate, keyframes } from '@angular/animations';

export const fadeInOut = trigger('fadeInOut', [
  transition(':enter', [
    style({ opacity: 0, transform: 'translateY(-10px)' }),
    animate('200ms ease-out', style({ opacity: 1, transform: 'translateY(0)' }))
  ]),
  transition(':leave', [
    animate('150ms ease-in', style({ opacity: 0, transform: 'translateY(-10px)' }))
  ])
]);

export const slideInLeft = trigger('slideInLeft', [
  transition(':enter', [
    style({ transform: 'translateX(-100%)' }),
    animate('300ms cubic-bezier(0.4, 0, 0.2, 1)', style({ transform: 'translateX(0)' }))
  ])
]);

export const expandCollapse = trigger('expandCollapse', [
  state('expanded', style({ height: '*', opacity: 1 })),
  state('collapsed', style({ height: '0px', opacity: 0 })),
  transition('expanded <=> collapsed', animate('300ms ease'))
]);

export const listAnimation = trigger('listAnimation', [
  transition('* <=> *', [
    // Animation sur chaque item de la liste
    query(':enter', [
      style({ opacity: 0, transform: 'translateX(-20px)' }),
      stagger(50, animate('200ms ease-out', style({ opacity: 1, transform: 'none' })))
    ], { optional: true })
  ])
]);
```

### 3.3 Skeleton Loading

```typescript
// skeleton.component.ts
@Component({
  selector: 'app-skeleton',
  template: `
    <div class="skeleton-wrapper" [ngClass]="'skeleton-' + type">
      <div class="skeleton-animated"></div>
    </div>
  `,
  styles: [`
    .skeleton-animated {
      background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
      background-size: 200% 100%;
      animation: shimmer 1.5s infinite;
      border-radius: 4px;
    }
    .skeleton-text .skeleton-animated { height: 16px; margin-bottom: 8px; }
    .skeleton-card .skeleton-animated { height: 200px; }
    .skeleton-avatar .skeleton-animated {
      width: 40px; height: 40px; border-radius: 50%;
    }

    @keyframes shimmer {
      0% { background-position: 200% 0; }
      100% { background-position: -200% 0; }
    }
  `]
})
export class SkeletonComponent {
  @Input() type: 'text' | 'card' | 'avatar' | 'table' = 'text';
}
```

---

## Partie 4 — Bootstrap vs Angular Material : Guide de décision

| Critère | Bootstrap 5 | Angular Material |
|---------|------------|-----------------|
| **Style** | Utilitaire, flexible | Material Design, opinioné |
| **Courbe d'apprentissage** | Faible | Moyenne |
| **Intégration Angular** | Via ng-bootstrap | Native (conçu pour Angular) |
| **Accessibilité** | Bonne | Excellente (ARIA natif) |
| **Thématisation** | Variables SCSS | Theming API (palettes) |
| **Performance** | Import sélectif SCSS | Tree-shaking natif |
| **Communauté** | Très large | Grande (Google) |
| **Idéal pour** | Sites web, portails | Applications entreprise |

### Quand choisir Bootstrap ?
- Migration d'un site web existant
- Équipe avec expérience Bootstrap/CSS
- Design personnalisé sans langage Material
- Projets avec contrainte de temps

### Quand choisir Angular Material ?
- Applications Angular natives (enterprise)
- Respect du Material Design guideline
- Accessibilité importante (WCAG)
- Intégration profonde avec Angular (CDK, animations)

### Peut-on les utiliser ensemble ?
Oui, mais c'est à éviter en production (doublons CSS, conflits de styles). En pratique :
- Utiliser **Material pour les composants** (table, dialog, form)
- Utiliser **Bootstrap pour la grille** uniquement
- Ou choisir l'un des deux et s'y tenir

---

## Ressources et références

- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)
- [ng-bootstrap Components](https://ng-bootstrap.github.io/)
- [Angular Material Components](https://material.angular.io/components)
- [Angular CDK](https://material.angular.io/cdk/)
- [Material Design 3 Guidelines](https://m3.material.io/)
- [Google Material Icons](https://fonts.google.com/icons)
