# Module 08 — Projet : Application de Gestion de Projets (Angular Avancé)

## Description du projet

Vous allez construire une **application de gestion de projets** en Angular 17+ qui communique avec l'API Spring Boot du Module 06. Ce projet intègre toutes les techniques avancées : NgRx pour l'état global, Reactive Forms pour les formulaires complexes, Angular Router avec guards d'authentification, et intercepteurs HTTP pour le JWT.

### Fonctionnalités

- Authentification (login / logout) avec JWT
- Dashboard avec statistiques
- CRUD complet des projets (liste, détail, création, édition, suppression)
- CRUD des tâches au sein d'un projet
- Assignation de membres aux projets
- Filtres, tri et pagination
- Gestion des droits (admin / chef de projet / développeur)

---

## Architecture NgRx du projet

```
store/
├── auth/
│   ├── auth.actions.ts      ← Login, Logout, RefreshToken
│   ├── auth.reducer.ts      ← User, token, isAuthenticated
│   ├── auth.selectors.ts    ← selectCurrentUser, selectIsAdmin
│   └── auth.effects.ts      ← Appels API login, stockage token
├── projects/
│   ├── project.actions.ts
│   ├── project.reducer.ts
│   ├── project.selectors.ts
│   └── project.effects.ts
└── tasks/
    ├── task.actions.ts
    ├── task.reducer.ts
    ├── task.selectors.ts
    └── task.effects.ts
```

---

## Étape 1 — Initialisation et dépendances

```bash
ng new project-manager --standalone --routing --style=scss --strict
cd project-manager

# NgRx
ng add @ngrx/store@latest
ng add @ngrx/effects@latest
ng add @ngrx/store-devtools@latest

# Autres dépendances
npm install @angular/material @angular/cdk
npm install date-fns  # manipulation de dates
```

---

## Étape 2 — Modèles de données

```typescript
// src/app/models/auth.model.ts

export interface LoginRequest {
  email: string;
  motDePasse: string;
}

export interface AuthResponse {
  token: string;
  tokenType: 'Bearer';
  expiresIn: number;   // secondes
  user: UserProfile;
}

export interface UserProfile {
  id: number;
  nom: string;
  prenom: string;
  email: string;
  role: 'ADMIN' | 'CHEF_PROJET' | 'DEVELOPPEUR';
  avatar?: string;
}
```

```typescript
// src/app/models/project.model.ts

export type ProjectStatus = 'PLANIFIE' | 'EN_COURS' | 'EN_PAUSE' | 'TERMINE' | 'ANNULE';

export interface Project {
  id: number;
  nom: string;
  description: string;
  statut: ProjectStatus;
  dateDebut: string;       // ISO 8601
  dateFin: string;         // ISO 8601
  budget: number;
  chefProjetId: number;
  membreIds: number[];
  createdAt: string;
  updatedAt: string;
}

export interface CreateProjectDto {
  nom: string;
  description: string;
  statut: ProjectStatus;
  dateDebut: string;
  dateFin: string;
  budget: number;
  chefProjetId: number;
  membreIds: number[];
}

export type UpdateProjectDto = Partial<CreateProjectDto>;

export interface ProjectFilters {
  statut?: ProjectStatus;
  chefProjetId?: number;
  search?: string;
  page: number;
  size: number;
  sort: 'nom' | 'dateDebut' | 'statut';
  direction: 'asc' | 'desc';
}
```

```typescript
// src/app/models/task.model.ts

export type TaskStatus   = 'A_FAIRE' | 'EN_COURS' | 'EN_REVUE' | 'TERMINEE';
export type TaskPriority = 'BASSE' | 'MOYENNE' | 'HAUTE' | 'CRITIQUE';

export interface Task {
  id: number;
  titre: string;
  description: string;
  statut: TaskStatus;
  priorite: TaskPriority;
  projetId: number;
  assigneeId: number | null;
  dateEcheance: string;
  estimationHeures: number;
  heuresReelles: number;
  tags: string[];
}
```

---

## Étape 3 — Services HTTP

```typescript
// src/app/services/auth.service.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, Observable, tap, catchError, throwError } from 'rxjs';
import { Router } from '@angular/router';
import { environment } from '../../environments/environment';
import { AuthResponse, LoginRequest, UserProfile } from '../models/auth.model';

@Injectable({ providedIn: 'root' })
export class AuthService {

  private readonly TOKEN_KEY = 'pm_jwt_token';
  private readonly USER_KEY  = 'pm_user';
  private readonly apiUrl    = `${environment.apiUrl}/auth`;

  private http   = inject(HttpClient);
  private router = inject(Router);

  // État de l'authentification
  private currentUser$ = new BehaviorSubject<UserProfile | null>(
    this.loadUserFromStorage()
  );

  // Observables publics
  user$             = this.currentUser$.asObservable();
  isAuthenticated$  = this.currentUser$.pipe(map(user => user !== null));

  login(credentials: LoginRequest): Observable<AuthResponse> {
    return this.http.post<AuthResponse>(`${this.apiUrl}/login`, credentials).pipe(
      tap(response => {
        this.storeToken(response.token);
        this.storeUser(response.user);
        this.currentUser$.next(response.user);
      }),
      catchError(err => {
        const msg = err.status === 401
          ? 'Email ou mot de passe incorrect'
          : 'Erreur de connexion';
        return throwError(() => new Error(msg));
      })
    );
  }

  logout(): void {
    localStorage.removeItem(this.TOKEN_KEY);
    localStorage.removeItem(this.USER_KEY);
    this.currentUser$.next(null);
    this.router.navigate(['/login']);
  }

  getToken(): string | null {
    return localStorage.getItem(this.TOKEN_KEY);
  }

  getCurrentUser(): UserProfile | null {
    return this.currentUser$.value;
  }

  hasRole(role: string): boolean {
    return this.currentUser$.value?.role === role;
  }

  isAdmin(): boolean {
    return this.hasRole('ADMIN');
  }

  refreshToken(): Observable<string> {
    return this.http.post<{ token: string }>(
      `${this.apiUrl}/refresh`,
      { token: this.getToken() }
    ).pipe(
      tap(response => this.storeToken(response.token)),
      map(response => response.token)
    );
  }

  private storeToken(token: string): void {
    localStorage.setItem(this.TOKEN_KEY, token);
  }

  private storeUser(user: UserProfile): void {
    localStorage.setItem(this.USER_KEY, JSON.stringify(user));
  }

  private loadUserFromStorage(): UserProfile | null {
    try {
      const data = localStorage.getItem(this.USER_KEY);
      return data ? JSON.parse(data) : null;
    } catch { return null; }
  }
}
```

```typescript
// src/app/services/project.service.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../environments/environment';
import {
  Project, CreateProjectDto, UpdateProjectDto,
  ProjectFilters
} from '../models/project.model';

export interface PagedResponse<T> {
  content: T[];
  totalElements: number;
  totalPages: number;
  page: number;
  size: number;
}

@Injectable({ providedIn: 'root' })
export class ProjectService {

  private http   = inject(HttpClient);
  private apiUrl = `${environment.apiUrl}/projets`;

  getAll(filters: ProjectFilters): Observable<PagedResponse<Project>> {
    let params = new HttpParams()
      .set('page',  filters.page.toString())
      .set('size',  filters.size.toString())
      .set('sort',  `${filters.sort},${filters.direction}`);

    if (filters.statut)       params = params.set('statut', filters.statut);
    if (filters.search)       params = params.set('q', filters.search);
    if (filters.chefProjetId) params = params.set('chefProjetId', filters.chefProjetId.toString());

    return this.http.get<PagedResponse<Project>>(this.apiUrl, { params });
  }

  getById(id: number): Observable<Project> {
    return this.http.get<Project>(`${this.apiUrl}/${id}`);
  }

  create(dto: CreateProjectDto): Observable<Project> {
    return this.http.post<Project>(this.apiUrl, dto);
  }

  update(id: number, dto: UpdateProjectDto): Observable<Project> {
    return this.http.put<Project>(`${this.apiUrl}/${id}`, dto);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }

  getStats(): Observable<ProjectStats> {
    return this.http.get<ProjectStats>(`${this.apiUrl}/stats`);
  }
}
```

---

## Étape 4 — NgRx Store complet : Auth

```typescript
// src/app/store/auth/auth.actions.ts
import { createAction, props } from '@ngrx/store';
import { AuthResponse, LoginRequest, UserProfile } from '../../models/auth.model';

export const login = createAction(
  '[Login Page] Login',
  props<{ credentials: LoginRequest }>()
);

export const loginSuccess = createAction(
  '[Auth API] Login Success',
  props<{ response: AuthResponse }>()
);

export const loginFailure = createAction(
  '[Auth API] Login Failure',
  props<{ error: string }>()
);

export const logout = createAction('[Nav Bar] Logout');

export const refreshToken = createAction('[Auth] Refresh Token');

export const refreshTokenSuccess = createAction(
  '[Auth API] Refresh Token Success',
  props<{ token: string }>()
);

export const loadUserFromStorage = createAction(
  '[App Init] Load User From Storage',
  props<{ user: UserProfile; token: string }>()
);
```

```typescript
// src/app/store/auth/auth.reducer.ts
import { createReducer, on } from '@ngrx/store';
import * as AuthActions from './auth.actions';
import { UserProfile } from '../../models/auth.model';

export interface AuthState {
  user:            UserProfile | null;
  token:           string | null;
  isLoading:       boolean;
  error:           string | null;
  isAuthenticated: boolean;
}

export const initialAuthState: AuthState = {
  user:            null,
  token:           null,
  isLoading:       false,
  error:           null,
  isAuthenticated: false
};

export const authReducer = createReducer(
  initialAuthState,

  on(AuthActions.login, state => ({
    ...state, isLoading: true, error: null
  })),

  on(AuthActions.loginSuccess, (state, { response }) => ({
    ...state,
    user:            response.user,
    token:           response.token,
    isAuthenticated: true,
    isLoading:       false,
    error:           null
  })),

  on(AuthActions.loginFailure, (state, { error }) => ({
    ...state,
    isLoading:       false,
    error,
    isAuthenticated: false
  })),

  on(AuthActions.logout, () => ({ ...initialAuthState })),

  on(AuthActions.refreshTokenSuccess, (state, { token }) => ({
    ...state, token
  })),

  on(AuthActions.loadUserFromStorage, (state, { user, token }) => ({
    ...state,
    user,
    token,
    isAuthenticated: true
  }))
);
```

```typescript
// src/app/store/auth/auth.selectors.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { AuthState } from './auth.reducer';

export const selectAuthState = createFeatureSelector<AuthState>('auth');

export const selectCurrentUser    = createSelector(selectAuthState, s => s.user);
export const selectIsAuthenticated = createSelector(selectAuthState, s => s.isAuthenticated);
export const selectAuthToken      = createSelector(selectAuthState, s => s.token);
export const selectAuthLoading    = createSelector(selectAuthState, s => s.isLoading);
export const selectAuthError      = createSelector(selectAuthState, s => s.error);

export const selectIsAdmin = createSelector(
  selectCurrentUser,
  user => user?.role === 'ADMIN'
);

export const selectIsChefProjet = createSelector(
  selectCurrentUser,
  user => user?.role === 'CHEF_PROJET' || user?.role === 'ADMIN'
);
```

```typescript
// src/app/store/auth/auth.effects.ts
import { Injectable, inject } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { Router } from '@angular/router';
import { switchMap, map, catchError, tap } from 'rxjs/operators';
import { of } from 'rxjs';
import * as AuthActions from './auth.actions';
import { AuthService } from '../../services/auth.service';

@Injectable()
export class AuthEffects {

  private actions$ = inject(Actions);
  private authService = inject(AuthService);
  private router = inject(Router);

  /**
   * Appel API de connexion
   */
  login$ = createEffect(() =>
    this.actions$.pipe(
      ofType(AuthActions.login),
      switchMap(({ credentials }) =>
        this.authService.login(credentials).pipe(
          map(response => AuthActions.loginSuccess({ response })),
          catchError(err => of(AuthActions.loginFailure({ error: err.message })))
        )
      )
    )
  );

  /**
   * Après connexion réussie : rediriger vers le dashboard
   */
  loginRedirect$ = createEffect(() =>
    this.actions$.pipe(
      ofType(AuthActions.loginSuccess),
      tap(() => this.router.navigate(['/dashboard']))
    ),
    { dispatch: false }
  );

  /**
   * Déconnexion
   */
  logout$ = createEffect(() =>
    this.actions$.pipe(
      ofType(AuthActions.logout),
      tap(() => {
        localStorage.removeItem('pm_jwt_token');
        localStorage.removeItem('pm_user');
        this.router.navigate(['/login']);
      })
    ),
    { dispatch: false }
  );
}
```

---

## Étape 5 — Composant de Login

```typescript
// src/app/features/auth/login/login.component.ts
import { Component, inject, OnDestroy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ReactiveFormsModule, FormBuilder, Validators } from '@angular/forms';
import { RouterModule } from '@angular/router';
import { Store } from '@ngrx/store';
import { Subject, takeUntil } from 'rxjs';
import * as AuthActions from '../../../store/auth/auth.actions';
import * as AuthSelectors from '../../../store/auth/auth.selectors';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, RouterModule],
  template: `
    <div class="login-container">
      <div class="login-card">
        <h1>Connexion</h1>
        <p class="subtitle">Gestion de Projets</p>

        <!-- Message d'erreur NgRx -->
        <div class="alert error" *ngIf="error$ | async as err">
          {{ err }}
        </div>

        <form [formGroup]="form" (ngSubmit)="onSubmit()" novalidate>

          <div class="form-group">
            <label for="email">Email</label>
            <input
              id="email"
              type="email"
              formControlName="email"
              placeholder="votre@email.com"
              autocomplete="email"
              [class.invalid]="emailCtrl.invalid && emailCtrl.touched">
            <div class="error-msg" *ngIf="emailCtrl.invalid && emailCtrl.touched">
              <span *ngIf="emailCtrl.errors?.['required']">Email obligatoire</span>
              <span *ngIf="emailCtrl.errors?.['email']">Format invalide</span>
            </div>
          </div>

          <div class="form-group">
            <label for="password">Mot de passe</label>
            <div class="password-wrapper">
              <input
                id="password"
                [type]="showPassword ? 'text' : 'password'"
                formControlName="motDePasse"
                placeholder="••••••••"
                autocomplete="current-password"
                [class.invalid]="passwordCtrl.invalid && passwordCtrl.touched">
              <button
                type="button"
                class="toggle-password"
                (click)="showPassword = !showPassword">
                {{ showPassword ? '🙈' : '👁️' }}
              </button>
            </div>
            <div class="error-msg" *ngIf="passwordCtrl.invalid && passwordCtrl.touched">
              Mot de passe obligatoire
            </div>
          </div>

          <button
            type="submit"
            class="btn-primary"
            [disabled]="form.invalid || (isLoading$ | async)">
            <span *ngIf="!(isLoading$ | async)">Se connecter</span>
            <span *ngIf="isLoading$ | async">Connexion...</span>
          </button>
        </form>
      </div>
    </div>
  `,
  styleUrls: ['./login.component.scss']
})
export class LoginComponent {

  private fb    = inject(FormBuilder);
  private store = inject(Store);

  showPassword = false;

  // Sélecteurs du store
  isLoading$ = this.store.select(AuthSelectors.selectAuthLoading);
  error$     = this.store.select(AuthSelectors.selectAuthError);

  form = this.fb.group({
    email:      ['', [Validators.required, Validators.email]],
    motDePasse: ['', Validators.required]
  });

  get emailCtrl()    { return this.form.get('email')!; }
  get passwordCtrl() { return this.form.get('motDePasse')!; }

  onSubmit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    // Dispatcher l'action NgRx : l'effet gérera l'appel HTTP
    this.store.dispatch(AuthActions.login({
      credentials: {
        email:      this.form.value.email!,
        motDePasse: this.form.value.motDePasse!
      }
    }));
  }
}
```

---

## Étape 6 — Formulaire de Projet (Reactive Forms avancé)

```typescript
// src/app/features/projects/project-form/project-form.component.ts
import { Component, OnInit, inject } from '@angular/core';
import { CommonModule } from '@angular/common';
import {
  ReactiveFormsModule, FormBuilder, Validators,
  AbstractControl, ValidationErrors
} from '@angular/forms';
import { ActivatedRoute, Router, RouterModule } from '@angular/router';
import { Store } from '@ngrx/store';
import { Observable, map, startWith, combineLatest } from 'rxjs';
import { takeUntilDestroyed, toSignal } from '@angular/core/rxjs-interop';
import * as ProjectActions from '../../../store/projects/project.actions';
import * as ProjectSelectors from '../../../store/projects/project.selectors';
import { HasUnsavedChanges } from '../../../guards/unsaved-changes.guard';
import { UserService } from '../../../services/user.service';
import { ProjectStatus } from '../../../models/project.model';

@Component({
  selector: 'app-project-form',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, RouterModule],
  templateUrl: './project-form.component.html',
  styleUrls: ['./project-form.component.scss']
})
export class ProjectFormComponent implements OnInit, HasUnsavedChanges {

  private fb          = inject(FormBuilder);
  private store       = inject(Store);
  private route       = inject(ActivatedRoute);
  private router      = inject(Router);
  private userService = inject(UserService);

  isEditMode  = false;
  projectId?: number;
  isLoading$  = this.store.select(ProjectSelectors.selectIsLoading);

  // Liste des membres disponibles pour l'assignation
  availableUsers$ = this.userService.getAll();

  // Statuts possibles
  readonly statuts: ProjectStatus[] = [
    'PLANIFIE', 'EN_COURS', 'EN_PAUSE', 'TERMINE', 'ANNULE'
  ];

  readonly statutLabels: Record<ProjectStatus, string> = {
    PLANIFIE: 'Planifié',
    EN_COURS: 'En cours',
    EN_PAUSE: 'En pause',
    TERMINE: 'Terminé',
    ANNULE: 'Annulé'
  };

  // Formulaire principal
  form = this.fb.group({
    nom:         ['', [Validators.required, Validators.minLength(3), Validators.maxLength(100)]],
    description: ['', [Validators.required, Validators.maxLength(2000)]],
    statut:      ['PLANIFIE' as ProjectStatus, Validators.required],
    dateDebut:   ['', Validators.required],
    dateFin:     ['', Validators.required],
    budget:      [null as number | null, [Validators.required, Validators.min(0)]],
    chefProjetId: [null as number | null, Validators.required],
    membreIds:   [[] as number[]],
    tags:        this.fb.array([])  // FormArray de tags
  }, {
    validators: [this.dateRangeValidator]  // Validator de groupe
  });

  // Validator : dateDebut doit être avant dateFin
  dateRangeValidator(group: AbstractControl): ValidationErrors | null {
    const debut = group.get('dateDebut')?.value;
    const fin   = group.get('dateFin')?.value;
    if (!debut || !fin) return null;
    return new Date(debut) < new Date(fin) ? null : { invalidDateRange: true };
  }

  // Getters pour simplifier l'accès dans le template
  get nomCtrl()         { return this.form.get('nom')!; }
  get descriptionCtrl() { return this.form.get('description')!; }
  get dateDebutCtrl()   { return this.form.get('dateDebut')!; }
  get dateFinCtrl()     { return this.form.get('dateFin')!; }
  get budgetCtrl()      { return this.form.get('budget')!; }
  get chefProjetCtrl()  { return this.form.get('chefProjetId')!; }
  get tagsArray()       { return this.form.get('tags') as any; }

  // Calcul du budget journalier (computed à partir des valeurs du formulaire)
  budgetJournalier$ = this.form.valueChanges.pipe(
    startWith(this.form.value),
    map(values => {
      if (!values.budget || !values.dateDebut || !values.dateFin) return null;
      const debut = new Date(values.dateDebut);
      const fin   = new Date(values.dateFin);
      const jours = Math.ceil((fin.getTime() - debut.getTime()) / (1000 * 3600 * 24));
      return jours > 0 ? (values.budget / jours).toFixed(2) : null;
    })
  );

  ngOnInit(): void {
    this.projectId = this.route.snapshot.params['id']
      ? Number(this.route.snapshot.params['id'])
      : undefined;

    this.isEditMode = !!this.projectId;

    if (this.isEditMode && this.projectId) {
      this.store.dispatch(ProjectActions.loadProject({ id: this.projectId }));

      // Pré-remplir le formulaire avec les données existantes
      this.store.select(ProjectSelectors.selectSelectedProject)
        .pipe(takeUntilDestroyed())
        .subscribe(project => {
          if (project) {
            this.form.patchValue({
              nom:          project.nom,
              description:  project.description,
              statut:       project.statut,
              dateDebut:    project.dateDebut.substring(0, 10),
              dateFin:      project.dateFin.substring(0, 10),
              budget:       project.budget,
              chefProjetId: project.chefProjetId,
              membreIds:    project.membreIds
            });
          }
        });
    }
  }

  // Requis par HasUnsavedChanges guard
  hasUnsavedChanges(): boolean {
    return this.form.dirty;
  }

  ajouterTag(): void {
    this.tagsArray.push(this.fb.control('', Validators.required));
  }

  supprimerTag(index: number): void {
    this.tagsArray.removeAt(index);
  }

  toggleMembre(userId: number): void {
    const current: number[] = this.form.get('membreIds')!.value || [];
    const updated = current.includes(userId)
      ? current.filter(id => id !== userId)
      : [...current, userId];
    this.form.patchValue({ membreIds: updated });
    this.form.markAsDirty();
  }

  isMembreSelected(userId: number): boolean {
    const membres: number[] = this.form.get('membreIds')!.value || [];
    return membres.includes(userId);
  }

  onSubmit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    const formData = this.form.getRawValue();

    if (this.isEditMode && this.projectId) {
      this.store.dispatch(ProjectActions.updateProject({
        id:      this.projectId,
        changes: formData as any
      }));
    } else {
      this.store.dispatch(ProjectActions.createProject({
        project: formData as any
      }));
    }
  }

  onCancel(): void {
    if (this.form.dirty && !confirm('Annuler les modifications ?')) return;
    this.router.navigate(['/projects']);
  }
}
```

```html
<!-- project-form.component.html -->
<div class="page-container">
  <header class="page-header">
    <h1>{{ isEditMode ? 'Modifier le projet' : 'Nouveau projet' }}</h1>
    <nav class="breadcrumb">
      <a routerLink="/projects">Projets</a>
      <span>›</span>
      <span>{{ isEditMode ? 'Modifier' : 'Créer' }}</span>
    </nav>
  </header>

  <div *ngIf="isLoading$ | async" class="loading-overlay">
    <div class="spinner"></div>
  </div>

  <form [formGroup]="form" (ngSubmit)="onSubmit()" novalidate class="project-form">

    <!-- Section : Informations générales -->
    <section class="form-section">
      <h2>Informations générales</h2>

      <div class="form-row">
        <!-- Nom du projet -->
        <div class="form-group full-width">
          <label for="nom">Nom du projet *</label>
          <input
            id="nom"
            type="text"
            formControlName="nom"
            placeholder="Ex: Refonte du portail client"
            [class.invalid]="nomCtrl.invalid && nomCtrl.touched">
          <span class="char-count">{{ nomCtrl.value?.length || 0 }}/100</span>
          <div class="errors" *ngIf="nomCtrl.invalid && nomCtrl.touched">
            <p *ngIf="nomCtrl.errors?.['required']">Le nom est obligatoire.</p>
            <p *ngIf="nomCtrl.errors?.['minlength']">Minimum 3 caractères.</p>
            <p *ngIf="nomCtrl.errors?.['maxlength']">Maximum 100 caractères.</p>
          </div>
        </div>

        <!-- Description -->
        <div class="form-group full-width">
          <label for="description">Description *</label>
          <textarea
            id="description"
            formControlName="description"
            rows="4"
            placeholder="Décrivez les objectifs et le périmètre du projet..."
            [class.invalid]="descriptionCtrl.invalid && descriptionCtrl.touched">
          </textarea>
          <div class="errors" *ngIf="descriptionCtrl.invalid && descriptionCtrl.touched">
            <p *ngIf="descriptionCtrl.errors?.['required']">La description est obligatoire.</p>
            <p *ngIf="descriptionCtrl.errors?.['maxlength']">Maximum 2000 caractères.</p>
          </div>
        </div>

        <!-- Statut -->
        <div class="form-group">
          <label for="statut">Statut *</label>
          <select id="statut" formControlName="statut">
            <option *ngFor="let s of statuts" [value]="s">
              {{ statutLabels[s] }}
            </option>
          </select>
        </div>

        <!-- Budget -->
        <div class="form-group">
          <label for="budget">Budget (€) *</label>
          <input
            id="budget"
            type="number"
            formControlName="budget"
            min="0"
            step="1000"
            placeholder="50000"
            [class.invalid]="budgetCtrl.invalid && budgetCtrl.touched">
          <div class="errors" *ngIf="budgetCtrl.invalid && budgetCtrl.touched">
            <p *ngIf="budgetCtrl.errors?.['required']">Le budget est obligatoire.</p>
            <p *ngIf="budgetCtrl.errors?.['min']">Le budget doit être positif.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Section : Dates -->
    <section class="form-section">
      <h2>Planning</h2>

      <div class="form-row">
        <div class="form-group">
          <label for="dateDebut">Date de début *</label>
          <input
            id="dateDebut"
            type="date"
            formControlName="dateDebut"
            [class.invalid]="dateDebutCtrl.invalid && dateDebutCtrl.touched">
          <div class="errors" *ngIf="dateDebutCtrl.invalid && dateDebutCtrl.touched">
            <p *ngIf="dateDebutCtrl.errors?.['required']">Date de début obligatoire.</p>
          </div>
        </div>

        <div class="form-group">
          <label for="dateFin">Date de fin *</label>
          <input
            id="dateFin"
            type="date"
            formControlName="dateFin"
            [class.invalid]="dateFinCtrl.invalid && dateFinCtrl.touched">
          <div class="errors" *ngIf="dateFinCtrl.invalid && dateFinCtrl.touched">
            <p *ngIf="dateFinCtrl.errors?.['required']">Date de fin obligatoire.</p>
          </div>
        </div>

        <!-- Calcul dynamique du budget journalier -->
        <div class="form-group" *ngIf="budgetJournalier$ | async as bj">
          <label>Budget journalier estimé</label>
          <div class="computed-value">{{ bj }} € / jour</div>
        </div>
      </div>

      <!-- Erreur de cohérence des dates -->
      <div class="error-group" *ngIf="form.errors?.['invalidDateRange'] && form.touched">
        La date de début doit être antérieure à la date de fin.
      </div>
    </section>

    <!-- Section : Équipe -->
    <section class="form-section">
      <h2>Équipe projet</h2>

      <!-- Chef de projet -->
      <div class="form-group">
        <label for="chefProjet">Chef de projet *</label>
        <select
          id="chefProjet"
          formControlName="chefProjetId"
          [class.invalid]="chefProjetCtrl.invalid && chefProjetCtrl.touched">
          <option value="">-- Sélectionner --</option>
          <option
            *ngFor="let user of availableUsers$ | async"
            [value]="user.id">
            {{ user.prenom }} {{ user.nom }} ({{ user.role }})
          </option>
        </select>
        <div class="errors" *ngIf="chefProjetCtrl.invalid && chefProjetCtrl.touched">
          Veuillez désigner un chef de projet.
        </div>
      </div>

      <!-- Membres du projet (sélection multiple) -->
      <div class="form-group">
        <label>Membres de l'équipe</label>
        <div class="membres-grid">
          <div
            *ngFor="let user of availableUsers$ | async"
            class="membre-card"
            [class.selected]="isMembreSelected(user.id)"
            (click)="toggleMembre(user.id)">
            <span class="membre-avatar">{{ user.prenom[0] }}{{ user.nom[0] }}</span>
            <span class="membre-nom">{{ user.prenom }} {{ user.nom }}</span>
            <span class="membre-role">{{ user.role }}</span>
            <span class="check-icon" *ngIf="isMembreSelected(user.id)">✓</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Section : Tags (FormArray) -->
    <section class="form-section">
      <h2>Tags</h2>
      <div formArrayName="tags">
        <div
          *ngFor="let tagCtrl of tagsArray.controls; let i = index"
          class="tag-row">
          <input
            [formControlName]="i"
            placeholder="Ex: frontend, urgent, phase-2">
          <button type="button" (click)="supprimerTag(i)">✕</button>
        </div>
      </div>
      <button type="button" class="btn-secondary" (click)="ajouterTag()">
        + Ajouter un tag
      </button>
    </section>

    <!-- Actions -->
    <div class="form-actions">
      <button
        type="submit"
        class="btn-primary"
        [disabled]="form.invalid || form.pending || (isLoading$ | async)">
        {{ isEditMode ? 'Enregistrer les modifications' : 'Créer le projet' }}
      </button>
      <button type="button" class="btn-secondary" (click)="onCancel()">
        Annuler
      </button>

      <!-- Indicateur d'état du formulaire -->
      <span class="form-status" [class.valid]="form.valid" [class.invalid]="form.invalid">
        {{ form.valid ? '✓ Formulaire valide' : '⚠ Compléter les champs obligatoires' }}
      </span>
    </div>
  </form>
</div>
```

---

## Étape 7 — Liste des projets avec NgRx

```typescript
// src/app/features/projects/project-list/project-list.component.ts
import { Component, OnInit, inject, signal, computed } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { FormsModule } from '@angular/forms';
import { Store } from '@ngrx/store';
import { toSignal } from '@angular/core/rxjs-interop';
import * as ProjectActions from '../../../store/projects/project.actions';
import * as ProjectSelectors from '../../../store/projects/project.selectors';
import * as AuthSelectors from '../../../store/auth/auth.selectors';
import { ProjectFilters, ProjectStatus } from '../../../models/project.model';

@Component({
  selector: 'app-project-list',
  standalone: true,
  imports: [CommonModule, RouterModule, FormsModule],
  templateUrl: './project-list.component.html',
  styleUrls: ['./project-list.component.scss']
})
export class ProjectListComponent implements OnInit {

  private store = inject(Store);

  // Observables du store (convertis en Signals pour le template)
  projects   = toSignal(this.store.select(ProjectSelectors.selectAllProjects), { initialValue: [] });
  isLoading  = toSignal(this.store.select(ProjectSelectors.selectIsLoading), { initialValue: false });
  error      = toSignal(this.store.select(ProjectSelectors.selectError), { initialValue: null });
  totalCount = toSignal(this.store.select(ProjectSelectors.selectTotalCount), { initialValue: 0 });
  isAdmin    = toSignal(this.store.select(AuthSelectors.selectIsAdmin), { initialValue: false });

  // Filtres locaux (Signals)
  searchTerm       = signal('');
  selectedStatut   = signal<ProjectStatus | ''>('');
  currentPage      = signal(1);
  pageSize         = signal(10);
  sortField        = signal<'nom' | 'dateDebut' | 'statut'>('nom');
  sortDirection    = signal<'asc' | 'desc'>('asc');

  // Nombre de pages (signal dérivé)
  totalPages = computed(() => Math.ceil(this.totalCount() / this.pageSize()));

  // Labels des statuts
  readonly statutColors: Record<ProjectStatus, string> = {
    PLANIFIE: '#3498db',
    EN_COURS: '#27ae60',
    EN_PAUSE: '#f39c12',
    TERMINE:  '#95a5a6',
    ANNULE:   '#e74c3c'
  };

  ngOnInit(): void {
    this.charger();
  }

  charger(): void {
    const filters: ProjectFilters = {
      search:    this.searchTerm() || undefined,
      statut:    this.selectedStatut() as ProjectStatus || undefined,
      page:      this.currentPage() - 1, // Spring Boot 0-indexed
      size:      this.pageSize(),
      sort:      this.sortField(),
      direction: this.sortDirection()
    };
    this.store.dispatch(ProjectActions.loadProjects({ filters }));
  }

  onSearch(term: string): void {
    this.searchTerm.set(term);
    this.currentPage.set(1);
    this.charger();
  }

  onFilterStatut(statut: ProjectStatus | ''): void {
    this.selectedStatut.set(statut);
    this.currentPage.set(1);
    this.charger();
  }

  onSort(field: 'nom' | 'dateDebut' | 'statut'): void {
    if (this.sortField() === field) {
      this.sortDirection.update(d => d === 'asc' ? 'desc' : 'asc');
    } else {
      this.sortField.set(field);
      this.sortDirection.set('asc');
    }
    this.charger();
  }

  goToPage(page: number): void {
    if (page < 1 || page > this.totalPages()) return;
    this.currentPage.set(page);
    this.charger();
  }

  deleteProject(id: number, nom: string): void {
    if (!confirm(`Supprimer le projet "${nom}" ? Cette action est irréversible.`)) return;
    this.store.dispatch(ProjectActions.deleteProject({ id }));
  }

  trackById(index: number, project: any): number {
    return project.id;
  }
}
```

---

## Étape 8 — Configuration principale

```typescript
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from './guards/auth.guard';
import { adminGuard } from './guards/admin.guard';
import { unsavedChangesGuard } from './guards/unsaved-changes.guard';

export const routes: Routes = [
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },

  {
    path: 'login',
    loadComponent: () => import('./features/auth/login/login.component')
      .then(m => m.LoginComponent)
  },

  {
    path: 'dashboard',
    loadComponent: () => import('./features/dashboard/dashboard.component')
      .then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },

  {
    path: 'projects',
    canActivate: [authGuard],
    children: [
      {
        path: '',
        loadComponent: () => import('./features/projects/project-list/project-list.component')
          .then(m => m.ProjectListComponent)
      },
      {
        path: 'new',
        loadComponent: () => import('./features/projects/project-form/project-form.component')
          .then(m => m.ProjectFormComponent),
        canDeactivate: [unsavedChangesGuard]
      },
      {
        path: ':id',
        loadComponent: () => import('./features/projects/project-detail/project-detail.component')
          .then(m => m.ProjectDetailComponent)
      },
      {
        path: ':id/edit',
        loadComponent: () => import('./features/projects/project-form/project-form.component')
          .then(m => m.ProjectFormComponent),
        canDeactivate: [unsavedChangesGuard]
      }
    ]
  },

  {
    path: 'users',
    canActivate: [authGuard, adminGuard],
    loadChildren: () => import('./features/users/users.routes').then(m => m.USER_ROUTES)
  },

  { path: '**', redirectTo: '/dashboard' }
];
```

```typescript
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter, withPreloading, PreloadAllModules } from '@angular/router';
import { provideStore } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';
import { provideStoreDevtools } from '@ngrx/store-devtools';
import { isDevMode } from '@angular/core';

import { AppComponent } from './app/app.component';
import { routes } from './app/app.routes';

import { authReducer }    from './app/store/auth/auth.reducer';
import { projectReducer } from './app/store/projects/project.reducer';
import { taskReducer }    from './app/store/tasks/task.reducer';

import { AuthEffects }    from './app/store/auth/auth.effects';
import { ProjectEffects } from './app/store/projects/project.effects';
import { TaskEffects }    from './app/store/tasks/task.effects';

import { jwtInterceptor }     from './app/interceptors/jwt.interceptor';
import { loadingInterceptor } from './app/interceptors/loading.interceptor';
import { errorInterceptor }   from './app/interceptors/error.interceptor';
import { loggingInterceptor } from './app/interceptors/logging.interceptor';

bootstrapApplication(AppComponent, {
  providers: [
    // Routeur avec préchargement
    provideRouter(routes, withPreloading(PreloadAllModules)),

    // HTTP Client avec intercepteurs (ordre important)
    provideHttpClient(
      withInterceptors([
        loggingInterceptor,   // Log toutes les requêtes
        jwtInterceptor,       // Ajoute le token Bearer
        loadingInterceptor,   // Affiche/masque le spinner
        errorInterceptor      // Gestion centralisée des erreurs
      ])
    ),

    // NgRx Store
    provideStore({
      auth:     authReducer,
      projects: projectReducer,
      tasks:    taskReducer
    }),

    // NgRx Effects
    provideEffects([AuthEffects, ProjectEffects, TaskEffects]),

    // Redux DevTools (dev uniquement)
    provideStoreDevtools({
      maxAge:  50,
      logOnly: !isDevMode()
    })
  ]
});
```

---

## Étape 9 — AppComponent avec layout

```typescript
// src/app/app.component.ts
import { Component, inject } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { Store } from '@ngrx/store';
import { toSignal } from '@angular/core/rxjs-interop';
import * as AuthActions from './store/auth/auth.actions';
import * as AuthSelectors from './store/auth/auth.selectors';
import { LoadingService } from './services/loading.service';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, RouterModule],
  template: `
    <!-- Barre de chargement globale -->
    <div class="loading-bar" [class.visible]="isLoading()"></div>

    @if (isAuthenticated()) {
      <!-- Layout authentifié -->
      <div class="app-layout">

        <!-- Sidebar de navigation -->
        <aside class="sidebar">
          <div class="logo">
            <span>PM</span> Project Manager
          </div>

          <nav class="nav-menu">
            <a routerLink="/dashboard" routerLinkActive="active">
              📊 Dashboard
            </a>
            <a routerLink="/projects" routerLinkActive="active">
              📁 Projets
            </a>
            @if (isAdmin()) {
              <a routerLink="/users" routerLinkActive="active">
                👥 Utilisateurs
              </a>
            }
          </nav>

          <!-- Profil utilisateur -->
          <div class="user-info" *ngIf="currentUser() as user">
            <span class="avatar">{{ user.prenom[0] }}{{ user.nom[0] }}</span>
            <div>
              <strong>{{ user.prenom }} {{ user.nom }}</strong>
              <small>{{ user.role }}</small>
            </div>
            <button class="logout-btn" (click)="logout()">Déconnexion</button>
          </div>
        </aside>

        <!-- Contenu principal -->
        <main class="main-content">
          <router-outlet></router-outlet>
        </main>
      </div>
    } @else {
      <!-- Layout non authentifié -->
      <router-outlet></router-outlet>
    }
  `,
  styleUrls: ['./app.component.scss']
})
export class AppComponent {

  private store          = inject(Store);
  private loadingService = inject(LoadingService);

  // Signals dérivés du store NgRx
  isAuthenticated = toSignal(this.store.select(AuthSelectors.selectIsAuthenticated), { initialValue: false });
  currentUser     = toSignal(this.store.select(AuthSelectors.selectCurrentUser), { initialValue: null });
  isAdmin         = toSignal(this.store.select(AuthSelectors.selectIsAdmin), { initialValue: false });
  isLoading       = toSignal(this.loadingService.isLoading$, { initialValue: false });

  logout(): void {
    this.store.dispatch(AuthActions.logout());
  }
}
```

---

## Récapitulatif des concepts avancés mis en pratique

| Concept                        | Implémentation dans le projet                               |
|--------------------------------|-------------------------------------------------------------|
| NgRx Store                     | État centralisé : auth, projects, tasks                     |
| NgRx Actions                   | Login, Logout, LoadProjects, CreateProject, DeleteProject   |
| NgRx Reducers                  | Fonctions pures pour auth et projects                       |
| NgRx Selectors                 | selectAllProjects, selectIsAdmin, selectSelectedProject     |
| NgRx Effects                   | Appels HTTP, redirections après succès                      |
| Redux DevTools                 | Debug en développement                                      |
| Reactive Forms + FormBuilder   | Formulaire de projet avec validators                        |
| Validators personnalisés       | dateRangeValidator, passwordStrengthValidator               |
| FormArray                      | Tags dynamiques, liste de membres                           |
| valueChanges$                  | Calcul dynamique du budget journalier                       |
| Angular Signals                | searchTerm, selectedStatut, currentPage (état local)        |
| toSignal() / toObservable()    | Conversion Observables NgRx ↔ Signals                       |
| Angular Router + Lazy Loading  | Chargement des modules à la demande                         |
| Route Guards                   | authGuard, adminGuard, unsavedChangesGuard                  |
| JWT Interceptor                | Token Bearer automatique sur chaque requête                 |
| Loading Interceptor            | Spinner global                                              |
| Error Interceptor              | Gestion centralisée des erreurs HTTP                        |
| Logging Interceptor            | Log des requêtes en développement                           |
| ChangeDetectionStrategy.OnPush | Performance sur les composants avec async pipe              |
| takeUntilDestroyed()           | Nettoyage des subscriptions sans boilerplate                |

## Pour aller plus loin

1. Ajouter des tests unitaires pour les reducers (fonctions pures = très testables)
2. Implémenter `@ngrx/component-store` pour l'état local des formulaires complexes
3. Ajouter un système de notifications en temps réel via WebSocket
4. Implémenter la pagination virtuelle avec `cdk/virtual-scrolling`
5. Ajouter des animations de transition entre les routes
6. Internationalisation (i18n) avec `@angular/localize`
