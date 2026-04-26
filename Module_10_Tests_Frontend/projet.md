# Module 10 — Projet : Suite de tests Frontend complète

> **Programme** : Formation Fullstack Java / Angular Senior  
> **Module** : 10 — Tests Frontend (Angular TestBed + Cypress + Playwright)  
> **Durée estimée** : 8 heures  
> **Type** : Projet guidé  
> **Prérequis** : Projet du Module 09 (tableau de bord administrateur)

---

## Objectif du projet

Mettre en place une **suite de tests frontend complète** sur le projet du Module 09 (Admin Dashboard) :

1. **Tests unitaires** avec Angular TestBed pour les composants et services
2. **Tests E2E Cypress** pour les parcours critiques (login, CRUD utilisateurs)
3. **Tests cross-browser Playwright** pour la validation multi-navigateurs
4. **Coverage** Istanbul avec seuils minimaux définis

---

## Structure du projet de tests

```
admin-dashboard/
├── src/
│   └── app/
│       ├── core/
│       │   └── services/
│       │       └── user.service.spec.ts          # Tests unitaires service
│       ├── features/
│       │   ├── dashboard/
│       │   │   └── dashboard.component.spec.ts   # Tests composant dashboard
│       │   └── users/
│       │       ├── users-list/
│       │       │   └── users-list.component.spec.ts
│       │       └── user-edit-dialog/
│       │           └── user-edit-dialog.component.spec.ts
│       └── shared/
│           └── pipes/
│               └── status-label.pipe.spec.ts
├── cypress/
│   ├── e2e/
│   │   ├── auth/
│   │   │   ├── login.cy.ts
│   │   │   └── logout.cy.ts
│   │   ├── users/
│   │   │   ├── users-list.cy.ts
│   │   │   └── user-crud.cy.ts
│   │   └── dashboard.cy.ts
│   ├── fixtures/
│   │   ├── auth-success.json
│   │   ├── auth-error.json
│   │   ├── users-page.json
│   │   └── user-single.json
│   └── support/
│       ├── commands.ts
│       └── e2e.ts
├── e2e-playwright/
│   ├── auth/
│   │   └── login.spec.ts
│   ├── users/
│   │   └── users-crud.spec.ts
│   ├── pages/
│   │   ├── login.page.ts
│   │   └── users.page.ts
│   ├── fixtures/
│   │   └── users.json
│   └── auth.setup.ts
├── cypress.config.ts
└── playwright.config.ts
```

---

## Partie 1 — Tests unitaires Angular (TestBed)

### 1.1 Tests du service UserService

```typescript
// src/app/core/services/user.service.spec.ts
import { TestBed } from '@angular/core/testing';
import {
  HttpClientTestingModule,
  HttpTestingController
} from '@angular/common/http/testing';
import { UserService } from './user.service';
import { User, UserPage } from '../models/user.model';

describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  const mockUsers: User[] = [
    {
      id: 1, firstName: 'Alice', lastName: 'Martin',
      email: 'alice@test.com', role: 'ADMIN', status: 'ACTIF',
      createdAt: '2024-01-15T10:00:00Z'
    },
    {
      id: 2, firstName: 'Bob', lastName: 'Dupont',
      email: 'bob@test.com', role: 'USER', status: 'INACTIF',
      createdAt: '2024-02-20T14:30:00Z'
    }
  ];

  const mockPage: UserPage = {
    content: mockUsers,
    totalElements: 2,
    totalPages: 1,
    size: 10,
    number: 0
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });

    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify(); // Pas de requêtes non-interceptées
  });

  // ————————————————————————————————
  // getAll()
  // ————————————————————————————————

  describe('getAll()', () => {
    it('devrait récupérer la liste paginée des utilisateurs', () => {
      service.getAll().subscribe(page => {
        expect(page).toEqual(mockPage);
        expect(page.content.length).toBe(2);
        expect(page.content[0].firstName).toBe('Alice');
      });

      const req = httpMock.expectOne('/api/users');
      expect(req.request.method).toBe('GET');
      req.flush(mockPage);
    });

    it('devrait envoyer les paramètres de pagination', () => {
      service.getAll({ page: 1, size: 20, sort: 'lastName,asc' }).subscribe();

      const req = httpMock.expectOne(r =>
        r.url === '/api/users' &&
        r.params.get('page') === '1' &&
        r.params.get('size') === '20' &&
        r.params.get('sort') === 'lastName,asc'
      );
      req.flush(mockPage);
    });

    it('devrait envoyer le paramètre de recherche', () => {
      service.getAll({ search: 'Alice' }).subscribe();

      const req = httpMock.expectOne(r =>
        r.url === '/api/users' && r.params.get('search') === 'Alice'
      );
      req.flush({ ...mockPage, content: [mockUsers[0]] });
    });

    it('devrait propager une erreur HTTP 500', () => {
      let error: any;

      service.getAll().subscribe({ error: e => (error = e) });

      const req = httpMock.expectOne('/api/users');
      req.flush('Server Error', { status: 500, statusText: 'Internal Server Error' });

      expect(error.status).toBe(500);
    });
  });

  // ————————————————————————————————
  // getById()
  // ————————————————————————————————

  describe('getById()', () => {
    it('devrait récupérer un utilisateur par son ID', () => {
      service.getById(1).subscribe(user => {
        expect(user).toEqual(mockUsers[0]);
        expect(user.id).toBe(1);
      });

      const req = httpMock.expectOne('/api/users/1');
      expect(req.request.method).toBe('GET');
      req.flush(mockUsers[0]);
    });

    it('devrait retourner une erreur 404 pour un ID inexistant', () => {
      let error: any;

      service.getById(999).subscribe({ error: e => (error = e) });

      const req = httpMock.expectOne('/api/users/999');
      req.flush('Not Found', { status: 404, statusText: 'Not Found' });

      expect(error.status).toBe(404);
    });
  });

  // ————————————————————————————————
  // create()
  // ————————————————————————————————

  describe('create()', () => {
    it('devrait créer un utilisateur et retourner l\'entité créée', () => {
      const newUser: Partial<User> = {
        firstName: 'Charlie', lastName: 'Durand',
        email: 'charlie@test.com', role: 'USER'
      };
      const createdUser: User = { id: 3, ...newUser, status: 'EN_ATTENTE', createdAt: '2024-03-01' } as User;

      service.create(newUser).subscribe(user => {
        expect(user.id).toBe(3);
        expect(user.email).toBe('charlie@test.com');
        expect(user.status).toBe('EN_ATTENTE');
      });

      const req = httpMock.expectOne('/api/users');
      expect(req.request.method).toBe('POST');
      expect(req.request.body).toEqual(newUser);
      req.flush(createdUser);
    });

    it('devrait retourner une erreur 409 si l\'email existe déjà', () => {
      let error: any;

      service.create({ email: 'alice@test.com' }).subscribe({ error: e => (error = e) });

      const req = httpMock.expectOne('/api/users');
      req.flush({ message: 'Email already exists' }, { status: 409, statusText: 'Conflict' });

      expect(error.status).toBe(409);
    });
  });

  // ————————————————————————————————
  // update()
  // ————————————————————————————————

  describe('update()', () => {
    it('devrait mettre à jour un utilisateur', () => {
      const updates: Partial<User> = { firstName: 'Alicia', role: 'MANAGER' };
      const updatedUser: User = { ...mockUsers[0], ...updates };

      service.update(1, updates).subscribe(user => {
        expect(user.firstName).toBe('Alicia');
        expect(user.role).toBe('MANAGER');
      });

      const req = httpMock.expectOne('/api/users/1');
      expect(req.request.method).toBe('PUT');
      expect(req.request.body).toEqual(updates);
      req.flush(updatedUser);
    });
  });

  // ————————————————————————————————
  // delete()
  // ————————————————————————————————

  describe('delete()', () => {
    it('devrait supprimer un utilisateur (204 No Content)', () => {
      let completed = false;

      service.delete(1).subscribe({ complete: () => (completed = true) });

      const req = httpMock.expectOne('/api/users/1');
      expect(req.request.method).toBe('DELETE');
      req.flush(null, { status: 204, statusText: 'No Content' });

      expect(completed).toBeTrue();
    });
  });
});
```

---

### 1.2 Tests du composant DashboardComponent

```typescript
// src/app/features/dashboard/dashboard.component.spec.ts
import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { of, throwError } from 'rxjs';
import { NoopAnimationsModule } from '@angular/platform-browser/animations';
import { DashboardComponent } from './dashboard.component';
import { UserService } from '../../core/services/user.service';
import { DashboardStats } from '../../core/models/user.model';

describe('DashboardComponent', () => {
  let component: DashboardComponent;
  let fixture: ComponentFixture<DashboardComponent>;
  let userServiceSpy: jasmine.SpyObj<UserService>;

  const mockStats: DashboardStats = {
    totalUsers: 250,
    activeUsers: 198,
    newUsersThisMonth: 12,
    adminUsers: 5
  };

  beforeEach(async () => {
    userServiceSpy = jasmine.createSpyObj('UserService', ['getStats']);

    await TestBed.configureTestingModule({
      declarations: [DashboardComponent],
      imports: [NoopAnimationsModule],
      providers: [
        { provide: UserService, useValue: userServiceSpy }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    component = fixture.componentInstance;
  });

  describe('Initialisation', () => {
    it('devrait créer le composant', () => {
      userServiceSpy.getStats.and.returnValue(of(mockStats));
      fixture.detectChanges();
      expect(component).toBeTruthy();
    });

    it('devrait appeler getStats() lors de l\'initialisation', () => {
      userServiceSpy.getStats.and.returnValue(of(mockStats));
      fixture.detectChanges();
      expect(userServiceSpy.getStats).toHaveBeenCalledOnce();
    });

    it('devrait afficher un spinner pendant le chargement', () => {
      // Simuler un observable qui ne se complète pas
      userServiceSpy.getStats.and.returnValue(new Observable());
      fixture.detectChanges();

      const spinner = fixture.debugElement.query(By.css('[data-cy="loading-spinner"]'));
      expect(spinner).toBeTruthy();
    });
  });

  describe('Affichage des statistiques', () => {
    beforeEach(() => {
      userServiceSpy.getStats.and.returnValue(of(mockStats));
      fixture.detectChanges();
    });

    it('devrait afficher le total des utilisateurs', () => {
      const totalEl = fixture.debugElement.query(By.css('[data-cy="stat-totalUsers"]'));
      expect(totalEl.nativeElement.textContent).toContain('250');
    });

    it('devrait afficher le nombre d\'utilisateurs actifs', () => {
      const activeEl = fixture.debugElement.query(By.css('[data-cy="stat-activeUsers"]'));
      expect(activeEl.nativeElement.textContent).toContain('198');
    });

    it('devrait masquer le spinner après chargement', () => {
      const spinner = fixture.debugElement.query(By.css('[data-cy="loading-spinner"]'));
      expect(spinner).toBeFalsy();
    });

    it('devrait afficher les 4 cartes KPI', () => {
      const cards = fixture.debugElement.queryAll(By.css('[data-cy^="stat-"]'));
      expect(cards.length).toBe(4);
    });
  });

  describe('Gestion des erreurs', () => {
    it('devrait gérer l\'erreur de chargement gracieusement', fakeAsync(() => {
      userServiceSpy.getStats.and.returnValue(
        throwError(() => new Error('Erreur réseau'))
      );

      fixture.detectChanges();
      tick();
      fixture.detectChanges();

      // Le composant ne devrait pas crasher
      expect(component).toBeTruthy();
      expect(component.isLoading).toBeFalse();

      const errorEl = fixture.debugElement.query(By.css('[data-cy="error-message"]'));
      expect(errorEl).toBeTruthy();
    }));
  });
});
```

---

### 1.3 Tests du formulaire utilisateur

```typescript
// src/app/features/users/user-edit-dialog/user-edit-dialog.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ReactiveFormsModule } from '@angular/forms';
import { MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';
import { NoopAnimationsModule } from '@angular/platform-browser/animations';
import { By } from '@angular/platform-browser';
import { UserEditDialogComponent } from './user-edit-dialog.component';

describe('UserEditDialogComponent', () => {
  let component: UserEditDialogComponent;
  let fixture: ComponentFixture<UserEditDialogComponent>;
  let dialogRefSpy: jasmine.SpyObj<MatDialogRef<UserEditDialogComponent>>;

  const createComponent = (user: any = null) => {
    dialogRefSpy = jasmine.createSpyObj('MatDialogRef', ['close']);

    TestBed.configureTestingModule({
      declarations: [UserEditDialogComponent],
      imports: [ReactiveFormsModule, NoopAnimationsModule, /* MaterialModule */],
      providers: [
        { provide: MatDialogRef, useValue: dialogRefSpy },
        { provide: MAT_DIALOG_DATA, useValue: { user } }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(UserEditDialogComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  };

  describe('Mode création (user = null)', () => {
    beforeEach(() => createComponent(null));

    it('devrait créer le composant en mode création', () => {
      expect(component.isEdit).toBeFalse();
    });

    it('devrait initialiser le formulaire vide', () => {
      expect(component.form.get('firstName')?.value).toBe('');
      expect(component.form.get('email')?.value).toBe('');
      expect(component.form.get('role')?.value).toBe('USER');
    });

    it('devrait afficher le champ mot de passe en mode création', () => {
      const passwordField = fixture.debugElement.query(By.css('[data-cy="password-field"]'));
      expect(passwordField).toBeTruthy();
    });

    it('devrait invalider le formulaire si les champs requis sont vides', () => {
      expect(component.form.valid).toBeFalse();
    });

    it('devrait valider le formulaire avec des données correctes', () => {
      component.form.setValue({
        firstName: 'Jean',
        lastName: 'Dupont',
        email: 'jean@test.com',
        role: 'USER',
        status: 'EN_ATTENTE',
        password: 'SecurePass123!'
      });
      expect(component.form.valid).toBeTrue();
    });

    it('devrait rejeter un email invalide', () => {
      component.form.get('email')?.setValue('not-an-email');
      component.form.get('email')?.markAsTouched();
      expect(component.form.get('email')?.errors?.['email']).toBeTruthy();
    });

    it('devrait fermer le dialog avec les données lors de save()', () => {
      component.form.setValue({
        firstName: 'Jean', lastName: 'Dupont', email: 'jean@test.com',
        role: 'USER', status: 'EN_ATTENTE', password: 'Pass123!'
      });
      component.save();
      expect(dialogRefSpy.close).toHaveBeenCalledWith(component.form.value);
    });

    it('ne devrait pas fermer si le formulaire est invalide', () => {
      component.save();
      expect(dialogRefSpy.close).not.toHaveBeenCalled();
    });
  });

  describe('Mode édition (user existant)', () => {
    const existingUser = {
      id: 1, firstName: 'Alice', lastName: 'Martin',
      email: 'alice@test.com', role: 'ADMIN', status: 'ACTIF', createdAt: '2024-01-01'
    };

    beforeEach(() => createComponent(existingUser));

    it('devrait créer le composant en mode édition', () => {
      expect(component.isEdit).toBeTrue();
    });

    it('devrait pré-remplir le formulaire avec les données existantes', () => {
      expect(component.form.get('firstName')?.value).toBe('Alice');
      expect(component.form.get('email')?.value).toBe('alice@test.com');
      expect(component.form.get('role')?.value).toBe('ADMIN');
    });

    it('ne devrait pas afficher le champ mot de passe en mode édition', () => {
      const passwordField = fixture.debugElement.query(By.css('[data-cy="password-field"]'));
      expect(passwordField).toBeFalsy();
    });

    it('devrait valider le formulaire pré-rempli', () => {
      expect(component.form.valid).toBeTrue();
    });
  });
});
```

---

## Partie 2 — Tests E2E Cypress

### 2.1 Fixtures de données

```json
// cypress/fixtures/auth-success.json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxIiwiZW1haWwiOiJhZG1pbkB0ZXN0LmNvbSIsInJvbGUiOiJBRE1JTiIsImlhdCI6MTcwMDAwMDAwMH0.abc123",
  "user": {
    "id": 1,
    "firstName": "Admin",
    "lastName": "Test",
    "email": "admin@test.com",
    "role": "ADMIN"
  }
}
```

```json
// cypress/fixtures/users-page.json
{
  "content": [
    { "id": 1, "firstName": "Alice",  "lastName": "Martin", "email": "alice@test.com",  "role": "ADMIN",   "status": "ACTIF",      "createdAt": "2024-01-15" },
    { "id": 2, "firstName": "Bob",    "lastName": "Dupont", "email": "bob@test.com",    "role": "MANAGER", "status": "ACTIF",      "createdAt": "2024-02-10" },
    { "id": 3, "firstName": "Carol",  "lastName": "Durand", "email": "carol@test.com",  "role": "USER",    "status": "EN_ATTENTE", "createdAt": "2024-03-05" },
    { "id": 4, "firstName": "David",  "lastName": "Moreau", "email": "david@test.com",  "role": "USER",    "status": "INACTIF",    "createdAt": "2024-03-20" },
    { "id": 5, "firstName": "Emma",   "lastName": "Leroy",  "email": "emma@test.com",   "role": "VIEWER",  "status": "ACTIF",      "createdAt": "2024-04-01" }
  ],
  "totalElements": 5,
  "totalPages": 1,
  "size": 10,
  "number": 0
}
```

### 2.2 Commandes personnalisées

```typescript
// cypress/support/commands.ts
import { User } from '../../src/app/core/models/user.model';

declare global {
  namespace Cypress {
    interface Chainable {
      loginByUI(email: string, password: string): Chainable<void>;
      loginByApi(email: string, password: string): Chainable<void>;
      interceptUsers(fixture?: string): Chainable<void>;
      waitForTableLoad(): Chainable<void>;
      openCreateUserDialog(): Chainable<void>;
      fillUserForm(data: Partial<User & { password: string }>): Chainable<void>;
    }
  }
}

Cypress.Commands.add('loginByUI', (email, password) => {
  cy.intercept('POST', '/api/auth/login', { fixture: 'auth-success.json' }).as('login');
  cy.visit('/login');
  cy.get('[data-cy="login-email"]').type(email);
  cy.get('[data-cy="login-password"]').type(password, { log: false });
  cy.get('[data-cy="login-submit"]').click();
  cy.wait('@login');
  cy.url().should('include', '/dashboard');
});

Cypress.Commands.add('loginByApi', (email, password) => {
  cy.request({
    method: 'POST',
    url: `${Cypress.env('apiUrl')}/auth/login`,
    body: { email, password },
    failOnStatusCode: false
  }).then(resp => {
    if (resp.status === 200) {
      window.localStorage.setItem('auth_token', resp.body.token);
      window.localStorage.setItem('current_user', JSON.stringify(resp.body.user));
    }
  });
  // Fallback : utiliser les fixtures si l'API n'est pas disponible
  cy.fixture('auth-success.json').then(data => {
    window.localStorage.setItem('auth_token', data.token);
    window.localStorage.setItem('current_user', JSON.stringify(data.user));
  });
  cy.visit('/dashboard');
});

Cypress.Commands.add('interceptUsers', (fixture = 'users-page.json') => {
  cy.intercept('GET', '/api/users*', { fixture }).as('getUsers');
});

Cypress.Commands.add('waitForTableLoad', () => {
  cy.get('[data-cy="table-skeleton"]').should('not.exist');
  cy.get('[data-cy="users-table"]').should('be.visible');
});

Cypress.Commands.add('openCreateUserDialog', () => {
  cy.get('[data-cy="create-user-btn"]').click();
  cy.get('mat-dialog-container').should('be.visible');
});

Cypress.Commands.add('fillUserForm', (data) => {
  if (data.firstName) cy.get('[data-cy="form-firstName"]').clear().type(data.firstName);
  if (data.lastName)  cy.get('[data-cy="form-lastName"]').clear().type(data.lastName);
  if (data.email)     cy.get('[data-cy="form-email"]').clear().type(data.email);
  if (data.password)  cy.get('[data-cy="form-password"]').type(data.password, { log: false });
  if (data.role) {
    cy.get('[data-cy="form-role"]').click();
    cy.get('.mat-option').contains(data.role).click();
  }
});
```

### 2.3 Tests de connexion

```typescript
// cypress/e2e/auth/login.cy.ts
describe('Authentification — Login', () => {

  context('Connexion réussie', () => {
    it('devrait se connecter et afficher le dashboard', () => {
      cy.intercept('POST', '/api/auth/login', { fixture: 'auth-success.json' }).as('login');

      cy.visit('/login');
      cy.get('[data-cy="login-email"]').should('be.visible').type('admin@test.com');
      cy.get('[data-cy="login-password"]').type('AdminPass123!', { log: false });
      cy.get('[data-cy="login-submit"]').click();

      cy.wait('@login').its('request.body').should('deep.include', {
        email: 'admin@test.com'
      });

      cy.url().should('include', '/dashboard');
      cy.get('[data-cy="toolbar-user-name"]').should('contain', 'Admin Test');
    });

    it('devrait stocker le token dans localStorage', () => {
      cy.intercept('POST', '/api/auth/login', { fixture: 'auth-success.json' }).as('login');

      cy.visit('/login');
      cy.get('[data-cy="login-email"]').type('admin@test.com');
      cy.get('[data-cy="login-password"]').type('AdminPass123!', { log: false });
      cy.get('[data-cy="login-submit"]').click();
      cy.wait('@login');

      cy.window().its('localStorage').invoke('getItem', 'auth_token').should('not.be.null');
    });
  });

  context('Erreurs de connexion', () => {
    it('devrait afficher une erreur pour identifiants incorrects (401)', () => {
      cy.intercept('POST', '/api/auth/login', {
        statusCode: 401,
        body: { message: 'Email ou mot de passe incorrect' }
      }).as('loginFailed');

      cy.visit('/login');
      cy.get('[data-cy="login-email"]').type('wrong@test.com');
      cy.get('[data-cy="login-password"]').type('wrongpass');
      cy.get('[data-cy="login-submit"]').click();
      cy.wait('@loginFailed');

      cy.get('[data-cy="login-error"]')
        .should('be.visible')
        .and('contain', 'Email ou mot de passe incorrect');
      cy.url().should('include', '/login');
    });

    it('devrait désactiver le bouton si le formulaire est invalide', () => {
      cy.visit('/login');
      cy.get('[data-cy="login-submit"]').should('be.disabled');
      cy.get('[data-cy="login-email"]').type('not-an-email');
      cy.get('[data-cy="login-submit"]').should('be.disabled');
    });

    it('devrait afficher un spinner pendant la requête', () => {
      cy.intercept('POST', '/api/auth/login', (req) => {
        req.reply({ delay: 800, fixture: 'auth-success.json' });
      }).as('slowLogin');

      cy.visit('/login');
      cy.get('[data-cy="login-email"]').type('admin@test.com');
      cy.get('[data-cy="login-password"]').type('AdminPass123!');
      cy.get('[data-cy="login-submit"]').click();

      cy.get('[data-cy="login-spinner"]').should('be.visible');
      cy.wait('@slowLogin');
      cy.get('[data-cy="login-spinner"]').should('not.exist');
    });
  });

  context('Accès non authentifié', () => {
    it('devrait rediriger vers /login si non connecté', () => {
      cy.clearLocalStorage();
      cy.visit('/dashboard');
      cy.url().should('include', '/login');
    });
  });
});
```

### 2.4 Tests CRUD utilisateurs

```typescript
// cypress/e2e/users/user-crud.cy.ts
describe('CRUD Utilisateurs', () => {

  beforeEach(() => {
    cy.loginByApi('admin@test.com', 'AdminPass123!');
    cy.interceptUsers();
    cy.visit('/users');
    cy.wait('@getUsers');
    cy.waitForTableLoad();
  });

  context('Affichage de la liste', () => {
    it('devrait afficher 5 utilisateurs', () => {
      cy.get('[data-cy="user-row"]').should('have.length', 5);
    });

    it('devrait afficher les colonnes attendues', () => {
      cy.get('[data-cy="table-header"]').within(() => {
        cy.contains('Utilisateur').should('be.visible');
        cy.contains('Email').should('be.visible');
        cy.contains('Statut').should('be.visible');
      });
    });

    it('devrait afficher le bon badge de statut pour chaque utilisateur', () => {
      cy.get('[data-cy="user-row"]').first()
        .find('[data-cy="status-badge"]')
        .should('contain', 'ACTIF')
        .and('have.class', 'status-actif');
    });
  });

  context('Recherche / filtrage', () => {
    it('devrait filtrer par nom', () => {
      cy.intercept('GET', '/api/users?search=Alice*', {
        body: {
          content: [{ id: 1, firstName: 'Alice', lastName: 'Martin', email: 'alice@test.com', role: 'ADMIN', status: 'ACTIF', createdAt: '2024-01-15' }],
          totalElements: 1, totalPages: 1, size: 10, number: 0
        }
      }).as('searchAlice');

      cy.get('[data-cy="search-input"]').type('Alice');
      cy.wait('@searchAlice');
      cy.get('[data-cy="user-row"]').should('have.length', 1);
      cy.get('[data-cy="user-row"]').first().should('contain', 'Alice Martin');
    });

    it('devrait afficher un message "Aucun résultat" si la recherche ne retourne rien', () => {
      cy.intercept('GET', '/api/users*', {
        body: { content: [], totalElements: 0, totalPages: 0, size: 10, number: 0 }
      }).as('emptySearch');

      cy.get('[data-cy="search-input"]').type('UtilisateurInexistant12345');
      cy.wait('@emptySearch');
      cy.get('[data-cy="empty-state"]').should('be.visible').and('contain', 'Aucun résultat');
    });
  });

  context('Création d\'un utilisateur', () => {
    it('devrait créer un utilisateur via le formulaire', () => {
      cy.intercept('POST', '/api/users', {
        statusCode: 201,
        body: { id: 10, firstName: 'Nouveau', lastName: 'User', email: 'nouveau@test.com', role: 'USER', status: 'EN_ATTENTE', createdAt: '2024-04-21' }
      }).as('createUser');

      cy.openCreateUserDialog();
      cy.fillUserForm({
        firstName: 'Nouveau',
        lastName: 'User',
        email: 'nouveau@test.com',
        role: 'USER',
        password: 'SecurePass123!'
      });
      cy.get('[data-cy="dialog-save-btn"]').click();

      cy.wait('@createUser').its('request.body').should('include', {
        firstName: 'Nouveau',
        email: 'nouveau@test.com'
      });

      cy.get('mat-snack-bar-container').should('contain', 'créé').and('be.visible');
      cy.get('mat-dialog-container').should('not.exist');
    });

    it('devrait afficher les erreurs de validation', () => {
      cy.openCreateUserDialog();
      cy.get('[data-cy="dialog-save-btn"]').click();

      cy.get('[data-cy="error-firstName"]').should('be.visible').and('contain', 'requis');
      cy.get('[data-cy="error-email"]').should('be.visible').and('contain', 'requis');
    });

    it('devrait fermer la dialog au clic sur Annuler', () => {
      cy.openCreateUserDialog();
      cy.get('[data-cy="dialog-cancel-btn"]').click();
      cy.get('mat-dialog-container').should('not.exist');
    });
  });

  context('Modification d\'un utilisateur', () => {
    it('devrait modifier et sauvegarder un utilisateur', () => {
      cy.intercept('GET', '/api/users/1', {
        body: { id: 1, firstName: 'Alice', lastName: 'Martin', email: 'alice@test.com', role: 'ADMIN', status: 'ACTIF', createdAt: '2024-01-15' }
      }).as('getUser');

      cy.intercept('PUT', '/api/users/1', {
        statusCode: 200,
        body: { id: 1, firstName: 'Alicia', lastName: 'Martin', email: 'alice@test.com', role: 'ADMIN', status: 'ACTIF', createdAt: '2024-01-15' }
      }).as('updateUser');

      cy.get('[data-cy="edit-btn-1"]').click();
      cy.get('mat-dialog-container').should('be.visible');
      cy.get('[data-cy="form-firstName"]').should('have.value', 'Alice');

      cy.get('[data-cy="form-firstName"]').clear().type('Alicia');
      cy.get('[data-cy="dialog-save-btn"]').click();

      cy.wait('@updateUser').its('request.body').should('include', { firstName: 'Alicia' });
      cy.get('mat-snack-bar-container').should('contain', 'modifié');
    });
  });

  context('Suppression d\'un utilisateur', () => {
    it('devrait supprimer un utilisateur après confirmation', () => {
      cy.intercept('DELETE', '/api/users/5', { statusCode: 204 }).as('deleteUser');

      cy.get('[data-cy="delete-btn-5"]').click();

      cy.get('mat-dialog-container').should('be.visible');
      cy.get('[data-cy="confirm-message"]').should('contain', 'Emma Leroy');
      cy.get('[data-cy="confirm-delete-btn"]').click();

      cy.wait('@deleteUser');
      cy.get('mat-snack-bar-container').should('contain', 'supprimé');
    });

    it('devrait annuler la suppression', () => {
      cy.get('[data-cy="delete-btn-5"]').click();
      cy.get('[data-cy="cancel-btn"]').click();
      cy.get('mat-dialog-container').should('not.exist');
    });
  });
});
```

---

## Partie 3 — Tests cross-browser Playwright

### 3.1 Page Objects Playwright

```typescript
// e2e-playwright/pages/login.page.ts
import { Page, Locator, expect } from '@playwright/test';

export class LoginPage {
  private page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitBtn: Locator;
  readonly errorAlert: Locator;
  readonly spinner: Locator;

  constructor(page: Page) {
    this.page          = page;
    this.emailInput    = page.getByTestId('login-email');
    this.passwordInput = page.getByTestId('login-password');
    this.submitBtn     = page.getByTestId('login-submit');
    this.errorAlert    = page.getByTestId('login-error');
    this.spinner       = page.getByTestId('login-spinner');
  }

  async navigate(): Promise<void> {
    await this.page.goto('/login');
    await expect(this.emailInput).toBeVisible();
  }

  async login(email: string, password: string): Promise<void> {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitBtn.click();
  }

  async expectErrorMessage(message: string): Promise<void> {
    await expect(this.errorAlert).toBeVisible();
    await expect(this.errorAlert).toContainText(message);
  }

  async expectRedirectToDashboard(): Promise<void> {
    await this.page.waitForURL(/dashboard/);
  }
}

// e2e-playwright/pages/users.page.ts
import { Page, Locator, expect } from '@playwright/test';

export class UsersPage {
  private page: Page;
  readonly table: Locator;
  readonly rows: Locator;
  readonly searchInput: Locator;
  readonly createBtn: Locator;
  readonly dialog: Locator;

  constructor(page: Page) {
    this.page        = page;
    this.table       = page.getByTestId('users-table');
    this.rows        = page.getByTestId('user-row');
    this.searchInput = page.getByTestId('search-input');
    this.createBtn   = page.getByTestId('create-user-btn');
    this.dialog      = page.locator('mat-dialog-container');
  }

  async navigate(): Promise<void> {
    await this.page.goto('/users');
    await expect(this.table).toBeVisible();
  }

  async search(term: string): Promise<void> {
    await this.searchInput.clear();
    await this.searchInput.fill(term);
  }

  async clickEdit(userId: number): Promise<void> {
    await this.page.getByTestId(`edit-btn-${userId}`).click();
    await expect(this.dialog).toBeVisible();
  }

  async clickDelete(userId: number): Promise<void> {
    await this.page.getByTestId(`delete-btn-${userId}`).click();
  }

  async fillForm(data: { firstName?: string; lastName?: string; email?: string; role?: string; password?: string }): Promise<void> {
    if (data.firstName) await this.page.getByTestId('form-firstName').fill(data.firstName);
    if (data.lastName)  await this.page.getByTestId('form-lastName').fill(data.lastName);
    if (data.email)     await this.page.getByTestId('form-email').fill(data.email);
    if (data.password)  await this.page.getByTestId('form-password').fill(data.password);
    if (data.role) {
      await this.page.getByTestId('form-role').click();
      await this.page.getByRole('option', { name: data.role }).click();
    }
  }

  async saveForm(): Promise<void> {
    await this.page.getByTestId('dialog-save-btn').click();
  }

  async expectRowCount(count: number): Promise<void> {
    await expect(this.rows).toHaveCount(count);
  }
}
```

### 3.2 Tests Playwright cross-browser

```typescript
// e2e-playwright/users/users-crud.spec.ts
import { test, expect } from '@playwright/test';
import { UsersPage } from '../pages/users.page';
import usersFixture from '../fixtures/users.json';

test.describe('Gestion des utilisateurs — Cross-browser', () => {
  let usersPage: UsersPage;

  test.beforeEach(async ({ page }) => {
    // Mock de l'authentification
    await page.addInitScript(() => {
      window.localStorage.setItem('auth_token', 'mock-jwt-token');
      window.localStorage.setItem('current_user', JSON.stringify({
        id: 1, firstName: 'Admin', role: 'ADMIN'
      }));
    });

    // Mock de l'API utilisateurs
    await page.route('**/api/users**', async route => {
      await route.fulfill({ json: usersFixture });
    });

    usersPage = new UsersPage(page);
    await usersPage.navigate();
  });

  test('affiche la liste des utilisateurs dans tous les navigateurs', async ({ page, browserName }) => {
    console.log(`Test sur : ${browserName}`);
    await usersPage.expectRowCount(5);
    await expect(page.getByText('Alice Martin')).toBeVisible();
  });

  test('filtre les utilisateurs par nom', async ({ page }) => {
    await page.route('**/api/users*', async route => {
      const url = new URL(route.request().url());
      const search = url.searchParams.get('search');
      if (search === 'Bob') {
        await route.fulfill({
          json: {
            content: [usersFixture.content.find(u => u.firstName === 'Bob')],
            totalElements: 1, totalPages: 1, size: 10, number: 0
          }
        });
      } else {
        await route.continue();
      }
    });

    await usersPage.search('Bob');
    await usersPage.expectRowCount(1);
    await expect(page.getByText('Bob Dupont')).toBeVisible();
  });

  test('crée un nouvel utilisateur', async ({ page }) => {
    let requestBody: any;

    await page.route('**/api/users', async route => {
      if (route.request().method() === 'POST') {
        requestBody = JSON.parse(route.request().postData() || '{}');
        await route.fulfill({
          status: 201,
          json: { id: 99, ...requestBody, status: 'EN_ATTENTE', createdAt: '2024-04-21' }
        });
      } else {
        await route.continue();
      }
    });

    await usersPage.createBtn.click();
    await expect(usersPage.dialog).toBeVisible();

    await usersPage.fillForm({
      firstName: 'Playwright',
      lastName: 'Test',
      email: 'playwright@test.com',
      password: 'SecurePass123!',
      role: 'Utilisateur'
    });

    await usersPage.saveForm();

    expect(requestBody.firstName).toBe('Playwright');
    expect(requestBody.email).toBe('playwright@test.com');

    await expect(page.locator('mat-snack-bar-container')).toContainText('créé');
  });

  test('responsive — affiche la table sur mobile', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 812 });
    await page.reload();
    await expect(usersPage.table).toBeVisible();
    // Sur mobile, certaines colonnes sont masquées
    await expect(page.locator('th:has-text("Email")')).not.toBeVisible();
  });

  test('test de régression visuelle — liste utilisateurs', async ({ page }) => {
    // Masquer les éléments dynamiques
    await page.evaluate(() => {
      document.querySelectorAll('[data-dynamic="true"]').forEach(el => {
        (el as HTMLElement).style.visibility = 'hidden';
      });
    });

    await expect(page).toHaveScreenshot('users-list.png', {
      maxDiffPixels: 50,
      threshold: 0.05
    });
  });
});
```

---

## Checklist de livraison du projet

### Tests unitaires
- [ ] `UserService` : tests GET, POST, PUT, DELETE + gestion d'erreurs
- [ ] `DashboardComponent` : chargement, affichage stats, gestion erreurs
- [ ] `UserEditDialogComponent` : mode création, mode édition, validation
- [ ] `StatusLabelPipe` : toutes les valeurs possibles
- [ ] `AuthGuard` : accès autorisé et redirection
- [ ] Coverage global >= 70%

### Tests Cypress E2E
- [ ] Login réussi + stockage du token
- [ ] Login échoué + affichage erreur
- [ ] Accès non authentifié → redirection
- [ ] Affichage de la liste des utilisateurs
- [ ] Filtrage / recherche
- [ ] Création avec validation du formulaire
- [ ] Modification d'un utilisateur existant
- [ ] Suppression avec confirmation
- [ ] Annulation de suppression
- [ ] Messages snackbar (succès/erreur)

### Tests Playwright
- [ ] Tests cross-browser (Chrome, Firefox, WebKit)
- [ ] Tests responsive mobile
- [ ] Tests de régression visuelle (screenshots de référence)
- [ ] Setup d'authentification globale

---

## Barème d'évaluation

| Critère | Points |
|---------|--------|
| Tests unitaires services (UserService) | 20 |
| Tests unitaires composants (Dashboard + Dialog) | 25 |
| Tests Cypress (Login + CRUD) | 30 |
| Tests Playwright cross-browser | 15 |
| Coverage >= 70% global | 10 |
| **Total** | **100** |
