# Module 09 — Projet : Tableau de bord Administrateur

> **Programme** : Formation Fullstack Java / Angular Senior  
> **Module** : 09 — Angular UI (Bootstrap 5 & Angular Material)  
> **Durée estimée** : 8 heures  
> **Type** : Projet guidé

---

## Objectif du projet

Construire un **tableau de bord administrateur** complet et responsive en combinant :
- **Angular Material** pour le layout principal (Sidenav, Toolbar, Dialog, Snackbar)
- **Bootstrap 5** pour les tables et les composants de liste
- **Reactive Forms** avec validation visuelle Angular Material
- **Design responsive** mobile-first

L'application permettra de gérer des utilisateurs (CRUD complet) avec un tableau de bord statistique.

---

## Structure du projet

```
admin-dashboard/
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── services/
│   │   │   │   ├── user.service.ts
│   │   │   │   ├── notification.service.ts
│   │   │   │   └── auth.service.ts
│   │   │   ├── models/
│   │   │   │   └── user.model.ts
│   │   │   └── interceptors/
│   │   │       └── auth.interceptor.ts
│   │   ├── shared/
│   │   │   ├── material.module.ts
│   │   │   ├── components/
│   │   │   │   ├── confirm-dialog/
│   │   │   │   └── skeleton-loader/
│   │   │   └── pipes/
│   │   │       └── status-label.pipe.ts
│   │   ├── layout/
│   │   │   ├── app-shell/
│   │   │   │   ├── app-shell.component.ts
│   │   │   │   ├── app-shell.component.html
│   │   │   │   └── app-shell.component.scss
│   │   │   └── sidenav/
│   │   ├── features/
│   │   │   ├── dashboard/
│   │   │   │   ├── dashboard.component.ts
│   │   │   │   └── dashboard.component.html
│   │   │   └── users/
│   │   │       ├── users-list/
│   │   │       ├── user-edit-dialog/
│   │   │       └── users.module.ts
│   │   ├── app.component.ts
│   │   ├── app.module.ts
│   │   └── app-routing.module.ts
│   └── styles.scss
└── angular.json
```

---

## Étape 1 — Initialisation et configuration

### Création du projet

```bash
ng new admin-dashboard --routing --style=scss
cd admin-dashboard

# Installer Bootstrap 5 et Bootstrap Icons
npm install bootstrap bootstrap-icons

# Ajouter Angular Material (interactif : choisir indigo-pink, animations Yes)
ng add @angular/material

# ng-bootstrap pour les composants supplémentaires
npm install @ng-bootstrap/ng-bootstrap
```

### Configuration `angular.json`

```json
"styles": [
  "node_modules/bootstrap/dist/css/bootstrap.min.css",
  "node_modules/bootstrap-icons/font/bootstrap-icons.css",
  "src/styles.scss"
],
"scripts": [
  "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"
]
```

### Styles globaux `styles.scss`

```scss
// Surcharge des variables Bootstrap
$primary:        #6366f1;
$secondary:      #64748b;
$border-radius:  0.5rem;
$font-family-sans-serif: 'Roboto', sans-serif;

@import 'bootstrap/scss/bootstrap';
@import 'bootstrap-icons/font/bootstrap-icons';

// Variables CSS globales
:root {
  --sidebar-width: 260px;
  --toolbar-height: 64px;
  --card-border-radius: 12px;
}

// Reset global
* { box-sizing: border-box; }

body {
  font-family: 'Roboto', sans-serif;
  background-color: #f8fafc;
}

// Utilitaires
.full-width { width: 100%; }
.gap-2 { gap: 0.5rem; }

// Active link sidenav
.active-link {
  background-color: rgba(99, 102, 241, 0.1) !important;
  color: #6366f1 !important;
  border-right: 3px solid #6366f1;
}

.active-link mat-icon { color: #6366f1; }

// Snackbars
.success-snackbar .mdc-snackbar__surface { background: #22c55e !important; }
.error-snackbar   .mdc-snackbar__surface { background: #ef4444 !important; }
.warning-snackbar .mdc-snackbar__surface { background: #f59e0b !important; }

// Toolbar
.mat-toolbar { position: sticky; top: 0; z-index: 100; }

// Skeleton animation
@keyframes shimmer {
  0%   { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

---

## Étape 2 — Modèles et services

### Modèle User

```typescript
// src/app/core/models/user.model.ts
export interface User {
  id: number;
  firstName: string;
  lastName: string;
  email: string;
  role: UserRole;
  status: UserStatus;
  createdAt: string;
  lastLogin?: string;
  avatarUrl?: string;
}

export type UserRole   = 'ADMIN' | 'MANAGER' | 'USER' | 'VIEWER';
export type UserStatus = 'ACTIF' | 'INACTIF' | 'EN_ATTENTE' | 'BANNI';

export interface UserPage {
  content: User[];
  totalElements: number;
  totalPages: number;
  size: number;
  number: number;
}

export interface DashboardStats {
  totalUsers: number;
  activeUsers: number;
  newUsersThisMonth: number;
  adminUsers: number;
}
```

### Service utilisateur

```typescript
// src/app/core/services/user.service.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';
import { User, UserPage, DashboardStats } from '../models/user.model';

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private baseUrl = '/api/users';

  getAll(params?: { page?: number; size?: number; sort?: string; search?: string }): Observable<UserPage> {
    let httpParams = new HttpParams();
    if (params?.page !== undefined) httpParams = httpParams.set('page', params.page);
    if (params?.size !== undefined) httpParams = httpParams.set('size', params.size);
    if (params?.sort)   httpParams = httpParams.set('sort', params.sort);
    if (params?.search) httpParams = httpParams.set('search', params.search);
    return this.http.get<UserPage>(this.baseUrl, { params: httpParams });
  }

  getById(id: number): Observable<User> {
    return this.http.get<User>(`${this.baseUrl}/${id}`);
  }

  create(user: Partial<User>): Observable<User> {
    return this.http.post<User>(this.baseUrl, user);
  }

  update(id: number, user: Partial<User>): Observable<User> {
    return this.http.put<User>(`${this.baseUrl}/${id}`, user);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }

  getStats(): Observable<DashboardStats> {
    return this.http.get<DashboardStats>(`${this.baseUrl}/stats`);
  }
}
```

---

## Étape 3 — Layout principal (AppShell)

### AppShell Component

```typescript
// src/app/layout/app-shell/app-shell.component.ts
import { Component, inject, OnInit } from '@angular/core';
import { BreakpointObserver, Breakpoints } from '@angular/cdk/layout';
import { Router } from '@angular/router';
import { map } from 'rxjs/operators';
import { AuthService } from '../../core/services/auth.service';

@Component({
  selector: 'app-shell',
  templateUrl: './app-shell.component.html',
  styleUrls: ['./app-shell.component.scss']
})
export class AppShellComponent implements OnInit {
  private breakpointObserver = inject(BreakpointObserver);
  private authService = inject(AuthService);
  private router = inject(Router);

  isMobile$ = this.breakpointObserver
    .observe([Breakpoints.Handset])
    .pipe(map(r => r.matches));

  currentUser = this.authService.currentUser;
  notificationCount = 3;

  navItems = [
    { label: 'Tableau de bord', icon: 'dashboard', route: '/dashboard' },
    { label: 'Utilisateurs',    icon: 'people',    route: '/users' },
    { label: 'Rapports',        icon: 'bar_chart', route: '/reports' },
    { label: 'Paramètres',      icon: 'settings',  route: '/settings' }
  ];

  ngOnInit(): void {}

  logout(): void {
    this.authService.logout();
    this.router.navigate(['/login']);
  }
}
```

### Template AppShell

```html
<!-- app-shell.component.html -->
<ng-container *ngIf="isMobile$ | async as isMobile">
  <mat-toolbar color="primary">
    <button mat-icon-button (click)="sidenav.toggle()">
      <mat-icon>{{ sidenav.opened ? 'menu_open' : 'menu' }}</mat-icon>
    </button>

    <span class="ms-2 fw-semibold">Admin Dashboard</span>
    <span class="flex-grow-1"></span>

    <button mat-icon-button matTooltip="Notifications"
            [matBadge]="notificationCount" matBadgeColor="warn" matBadgeSize="small">
      <mat-icon>notifications</mat-icon>
    </button>

    <button mat-icon-button [matMenuTriggerFor]="profileMenu" class="ms-1">
      <mat-icon>account_circle</mat-icon>
    </button>

    <mat-menu #profileMenu="matMenu" xPosition="before">
      <div class="px-3 py-2">
        <p class="mb-0 fw-semibold">{{ currentUser?.name }}</p>
        <small class="text-muted">{{ currentUser?.email }}</small>
      </div>
      <mat-divider></mat-divider>
      <button mat-menu-item routerLink="/profile">
        <mat-icon>person</mat-icon> Mon profil
      </button>
      <button mat-menu-item (click)="logout()">
        <mat-icon>logout</mat-icon> Déconnexion
      </button>
    </mat-menu>
  </mat-toolbar>

  <mat-sidenav-container class="sidenav-container">
    <mat-sidenav #sidenav
                 [mode]="isMobile ? 'over' : 'side'"
                 [opened]="!isMobile"
                 [fixedInViewport]="true"
                 [fixedTopGap]="64"
                 class="app-sidenav">
      <mat-nav-list dense>
        <a *ngFor="let item of navItems"
           mat-list-item
           [routerLink]="item.route"
           routerLinkActive="active-link"
           [routerLinkActiveOptions]="{ exact: item.route === '/dashboard' }">
          <mat-icon matListItemIcon>{{ item.icon }}</mat-icon>
          <span matListItemTitle>{{ item.label }}</span>
        </a>
      </mat-nav-list>
    </mat-sidenav>

    <mat-sidenav-content class="main-content">
      <div class="content-wrapper">
        <router-outlet></router-outlet>
      </div>
    </mat-sidenav-content>
  </mat-sidenav-container>
</ng-container>
```

### Styles AppShell

```scss
// app-shell.component.scss
.sidenav-container {
  height: calc(100vh - 64px);
}

.app-sidenav {
  width: 260px;
  border-right: 1px solid rgba(0, 0, 0, 0.08);
  background: white;
}

.main-content {
  background-color: #f8fafc;
}

.content-wrapper {
  padding: 24px;
  max-width: 1400px;
  margin: 0 auto;

  @media (max-width: 768px) {
    padding: 16px;
  }
}
```

---

## Étape 4 — Tableau de bord (Dashboard)

```typescript
// dashboard.component.ts
import { Component, OnInit, inject } from '@angular/core';
import { UserService } from '../../core/services/user.service';
import { DashboardStats } from '../../core/models/user.model';

@Component({
  selector: 'app-dashboard',
  templateUrl: './dashboard.component.html'
})
export class DashboardComponent implements OnInit {
  private userService = inject(UserService);

  stats: DashboardStats | null = null;
  isLoading = true;

  statCards = [
    { key: 'totalUsers',        label: 'Total utilisateurs', icon: 'people',        color: '#6366f1' },
    { key: 'activeUsers',       label: 'Utilisateurs actifs', icon: 'person_check', color: '#22c55e' },
    { key: 'newUsersThisMonth', label: 'Nouveaux ce mois',   icon: 'person_add',    color: '#f59e0b' },
    { key: 'adminUsers',        label: 'Administrateurs',    icon: 'admin_panel_settings', color: '#ef4444' }
  ];

  ngOnInit(): void {
    this.userService.getStats().subscribe({
      next: stats => {
        this.stats = stats;
        this.isLoading = false;
      }
    });
  }
}
```

```html
<!-- dashboard.component.html -->
<div class="dashboard-header mb-4">
  <h1 class="fs-3 fw-bold mb-1">Tableau de bord</h1>
  <p class="text-muted mb-0">Vue d'ensemble de l'application</p>
</div>

<!-- KPI Cards avec Bootstrap Grid + Material Cards -->
<div class="row g-3 mb-4">
  <div class="col-12 col-sm-6 col-xl-3" *ngFor="let card of statCards">
    <!-- Skeleton pendant le chargement -->
    <div *ngIf="isLoading" class="skeleton-card"></div>

    <!-- Carte réelle -->
    <mat-card *ngIf="!isLoading" class="stat-card h-100" appearance="outlined">
      <mat-card-content class="p-3">
        <div class="d-flex align-items-center justify-content-between">
          <div>
            <p class="text-muted small mb-1">{{ card.label }}</p>
            <h2 class="display-6 fw-bold mb-0" [style.color]="card.color">
              {{ stats?.[card.key] | number }}
            </h2>
          </div>
          <div class="stat-icon" [style.background]="card.color + '20'">
            <mat-icon [style.color]="card.color">{{ card.icon }}</mat-icon>
          </div>
        </div>
      </mat-card-content>
    </mat-card>
  </div>
</div>

<!-- Section principale : table + panel -->
<div class="row g-3">
  <div class="col-12 col-lg-8">
    <mat-card appearance="outlined">
      <mat-card-header>
        <mat-card-title>Derniers utilisateurs</mat-card-title>
        <span class="flex-grow-1"></span>
        <button mat-button color="primary" routerLink="/users">Voir tout</button>
      </mat-card-header>
      <mat-card-content>
        <app-users-table [compact]="true" [limit]="5"></app-users-table>
      </mat-card-content>
    </mat-card>
  </div>

  <div class="col-12 col-lg-4">
    <mat-card appearance="outlined">
      <mat-card-header>
        <mat-card-title>Activité récente</mat-card-title>
      </mat-card-header>
      <mat-card-content>
        <mat-list>
          <mat-list-item *ngFor="let activity of recentActivities">
            <mat-icon matListItemIcon [color]="activity.color">{{ activity.icon }}</mat-icon>
            <span matListItemTitle>{{ activity.message }}</span>
            <span matListItemLine class="text-muted small">{{ activity.time }}</span>
          </mat-list-item>
        </mat-list>
      </mat-card-content>
    </mat-card>
  </div>
</div>
```

---

## Étape 5 — Gestion des utilisateurs

### Formulaire avec Angular Material + Reactive Forms

```typescript
// user-edit-dialog.component.ts
import { Component, Inject, OnInit } from '@angular/core';
import { AbstractControl, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MAT_DIALOG_DATA, MatDialogRef } from '@angular/material/dialog';
import { User } from '../../../core/models/user.model';

@Component({
  selector: 'app-user-edit-dialog',
  templateUrl: './user-edit-dialog.component.html'
})
export class UserEditDialogComponent implements OnInit {
  form!: FormGroup;
  isEdit: boolean;
  hidePassword = true;

  roles = [
    { value: 'ADMIN',   label: 'Administrateur' },
    { value: 'MANAGER', label: 'Manager' },
    { value: 'USER',    label: 'Utilisateur' },
    { value: 'VIEWER',  label: 'Lecteur' }
  ];

  constructor(
    private fb: FormBuilder,
    public dialogRef: MatDialogRef<UserEditDialogComponent>,
    @Inject(MAT_DIALOG_DATA) public data: { user: User | null }
  ) {
    this.isEdit = !!data.user;
  }

  ngOnInit(): void {
    const u = this.data.user;
    this.form = this.fb.group({
      firstName: [u?.firstName ?? '', [Validators.required, Validators.minLength(2), Validators.maxLength(50)]],
      lastName:  [u?.lastName  ?? '', [Validators.required, Validators.minLength(2)]],
      email:     [u?.email     ?? '', [Validators.required, Validators.email]],
      role:      [u?.role      ?? 'USER', Validators.required],
      status:    [u?.status    ?? 'EN_ATTENTE', Validators.required],
      password:  ['', this.isEdit ? [] : [Validators.required, Validators.minLength(8)]]
    });
  }

  get f() { return this.form.controls; }

  getError(field: string): string {
    const control = this.form.get(field);
    if (!control?.invalid || !control.touched) return '';
    if (control.errors?.['required'])  return 'Ce champ est requis.';
    if (control.errors?.['email'])     return 'Format email invalide.';
    if (control.errors?.['minlength']) return `Minimum ${control.errors['minlength'].requiredLength} caractères.`;
    return 'Valeur invalide.';
  }

  save(): void {
    this.form.markAllAsTouched();
    if (this.form.valid) {
      this.dialogRef.close(this.form.value);
    }
  }
}
```

```html
<!-- user-edit-dialog.component.html -->
<h2 mat-dialog-title class="d-flex align-items-center gap-2">
  <mat-icon color="primary">{{ isEdit ? 'edit' : 'person_add' }}</mat-icon>
  {{ isEdit ? 'Modifier l\'utilisateur' : 'Nouvel utilisateur' }}
</h2>

<mat-dialog-content class="pt-2" style="min-width: 500px">
  <form [formGroup]="form" novalidate>
    <!-- Ligne 1 : Prénom / Nom -->
    <div class="row g-3">
      <div class="col-6">
        <mat-form-field appearance="outline" class="full-width">
          <mat-label>Prénom</mat-label>
          <input matInput formControlName="firstName" autocomplete="given-name">
          <mat-error>{{ getError('firstName') }}</mat-error>
        </mat-form-field>
      </div>
      <div class="col-6">
        <mat-form-field appearance="outline" class="full-width">
          <mat-label>Nom</mat-label>
          <input matInput formControlName="lastName" autocomplete="family-name">
          <mat-error>{{ getError('lastName') }}</mat-error>
        </mat-form-field>
      </div>
    </div>

    <!-- Email -->
    <mat-form-field appearance="outline" class="full-width">
      <mat-label>Adresse email</mat-label>
      <input matInput type="email" formControlName="email">
      <mat-icon matSuffix>email</mat-icon>
      <mat-error>{{ getError('email') }}</mat-error>
    </mat-form-field>

    <!-- Ligne 2 : Rôle / Statut -->
    <div class="row g-3">
      <div class="col-6">
        <mat-form-field appearance="outline" class="full-width">
          <mat-label>Rôle</mat-label>
          <mat-select formControlName="role">
            <mat-option *ngFor="let r of roles" [value]="r.value">
              {{ r.label }}
            </mat-option>
          </mat-select>
        </mat-form-field>
      </div>
      <div class="col-6">
        <mat-form-field appearance="outline" class="full-width">
          <mat-label>Statut</mat-label>
          <mat-select formControlName="status">
            <mat-option value="ACTIF">Actif</mat-option>
            <mat-option value="INACTIF">Inactif</mat-option>
            <mat-option value="EN_ATTENTE">En attente</mat-option>
          </mat-select>
        </mat-form-field>
      </div>
    </div>

    <!-- Mot de passe (création seulement) -->
    <mat-form-field *ngIf="!isEdit" appearance="outline" class="full-width">
      <mat-label>Mot de passe</mat-label>
      <input matInput [type]="hidePassword ? 'password' : 'text'" formControlName="password">
      <button mat-icon-button matSuffix (click)="hidePassword = !hidePassword" type="button">
        <mat-icon>{{ hidePassword ? 'visibility_off' : 'visibility' }}</mat-icon>
      </button>
      <mat-hint>Minimum 8 caractères</mat-hint>
      <mat-error>{{ getError('password') }}</mat-error>
    </mat-form-field>
  </form>
</mat-dialog-content>

<mat-dialog-actions align="end" class="pb-3 pe-3">
  <button mat-button mat-dialog-close>Annuler</button>
  <button mat-raised-button color="primary" (click)="save()" [disabled]="form.invalid">
    <mat-icon>{{ isEdit ? 'save' : 'person_add' }}</mat-icon>
    {{ isEdit ? 'Enregistrer' : 'Créer' }}
  </button>
</mat-dialog-actions>
```

---

## Étape 6 — Table Bootstrap responsive

```html
<!-- users-bootstrap-table.component.html -->
<!-- Bootstrap Table (dans le contexte de la liste principale) -->
<div class="card shadow-sm border-0">
  <div class="card-header bg-white d-flex align-items-center justify-content-between py-3">
    <h5 class="mb-0">
      <i class="bi bi-people me-2 text-primary"></i>
      Utilisateurs
      <span class="badge bg-primary ms-2">{{ totalElements }}</span>
    </h5>
    <div class="d-flex gap-2">
      <div class="input-group input-group-sm" style="width: 250px">
        <span class="input-group-text"><i class="bi bi-search"></i></span>
        <input type="text" class="form-control" placeholder="Rechercher..."
               [(ngModel)]="searchTerm" (ngModelChange)="onSearch()">
      </div>
      <button class="btn btn-primary btn-sm" (click)="openCreateDialog()">
        <i class="bi bi-plus-lg me-1"></i>Nouveau
      </button>
    </div>
  </div>

  <!-- Tableau responsive Bootstrap -->
  <div class="table-responsive">
    <table class="table table-hover align-middle mb-0">
      <thead class="table-light">
        <tr>
          <th scope="col" class="ps-3">Utilisateur</th>
          <th scope="col" class="d-none d-md-table-cell">Email</th>
          <th scope="col" class="d-none d-lg-table-cell">Rôle</th>
          <th scope="col">Statut</th>
          <th scope="col" class="d-none d-lg-table-cell">Créé le</th>
          <th scope="col" class="text-end pe-3">Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr *ngIf="isLoading">
          <td colspan="6">
            <div class="skeleton-row" *ngFor="let i of [1,2,3,4,5]">
              <div class="skeleton-cell"></div>
            </div>
          </td>
        </tr>
        <tr *ngFor="let user of users; trackBy: trackById" [hidden]="isLoading">
          <td class="ps-3">
            <div class="d-flex align-items-center gap-3">
              <div class="avatar-circle" [style.background]="getAvatarColor(user)">
                {{ user.firstName[0] }}{{ user.lastName[0] }}
              </div>
              <div>
                <p class="mb-0 fw-semibold">{{ user.firstName }} {{ user.lastName }}</p>
                <small class="text-muted d-md-none">{{ user.email }}</small>
              </div>
            </div>
          </td>
          <td class="d-none d-md-table-cell text-muted">{{ user.email }}</td>
          <td class="d-none d-lg-table-cell">
            <span class="badge text-bg-light border">{{ user.role }}</span>
          </td>
          <td>
            <span class="badge rounded-pill"
                  [ngClass]="{
                    'text-bg-success': user.status === 'ACTIF',
                    'text-bg-warning': user.status === 'EN_ATTENTE',
                    'text-bg-danger':  user.status === 'INACTIF' || user.status === 'BANNI',
                  }">
              <i class="bi bi-circle-fill me-1" style="font-size:0.5rem"></i>
              {{ user.status }}
            </span>
          </td>
          <td class="d-none d-lg-table-cell text-muted small">
            {{ user.createdAt | date:'dd/MM/yyyy' }}
          </td>
          <td class="text-end pe-3">
            <div class="btn-group btn-group-sm">
              <button class="btn btn-outline-primary" (click)="openEditDialog(user)"
                      title="Modifier">
                <i class="bi bi-pencil"></i>
              </button>
              <button class="btn btn-outline-danger" (click)="confirmDelete(user)"
                      title="Supprimer">
                <i class="bi bi-trash"></i>
              </button>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- Footer : pagination Bootstrap -->
  <div class="card-footer bg-white d-flex align-items-center justify-content-between">
    <small class="text-muted">
      Affichage de {{ (currentPage - 1) * pageSize + 1 }}
      à {{ min(currentPage * pageSize, totalElements) }}
      sur {{ totalElements }} résultats
    </small>
    <nav>
      <ul class="pagination pagination-sm mb-0">
        <li class="page-item" [class.disabled]="currentPage === 1">
          <button class="page-link" (click)="goToPage(1)">«</button>
        </li>
        <li class="page-item" [class.disabled]="currentPage === 1">
          <button class="page-link" (click)="goToPage(currentPage - 1)">‹</button>
        </li>
        <li *ngFor="let p of visiblePages" class="page-item"
            [class.active]="p === currentPage">
          <button class="page-link" (click)="goToPage(p)">{{ p }}</button>
        </li>
        <li class="page-item" [class.disabled]="currentPage === totalPages">
          <button class="page-link" (click)="goToPage(currentPage + 1)">›</button>
        </li>
        <li class="page-item" [class.disabled]="currentPage === totalPages">
          <button class="page-link" (click)="goToPage(totalPages)">»</button>
        </li>
      </ul>
    </nav>
  </div>
</div>
```

---

## Checklist de livraison du projet

- [ ] Layout responsive avec Material Sidenav + Toolbar
- [ ] Sidenav en mode `over` sur mobile, `side` sur desktop
- [ ] Tableau de bord avec cartes KPI Bootstrap Grid
- [ ] Table Bootstrap responsive des utilisateurs
- [ ] Filtrage / recherche en temps réel
- [ ] Pagination avec affichage du nombre de résultats
- [ ] Tri des colonnes
- [ ] Dialog Material pour création/édition d'utilisateur
- [ ] Reactive Form avec validation et messages d'erreur Material
- [ ] Confirmation de suppression via MatDialog
- [ ] Notifications MatSnackBar (succès / erreur)
- [ ] Skeleton loading pendant les appels API
- [ ] Responsive complet (mobile / tablette / desktop)
- [ ] Dark mode optionnel
- [ ] Tests unitaires du service UserService

---

## Barème d'évaluation

| Critère | Points |
|---------|--------|
| Layout sidenav responsive | 20 |
| Table Bootstrap + pagination | 20 |
| Formulaire Material + validation | 25 |
| MatDialog + MatSnackBar | 15 |
| Qualité du code (types, injection) | 10 |
| Responsive mobile | 10 |
| **Total** | **100** |
