# Module 10 — Tests Frontend : Cypress & Playwright

> **Programme** : Formation Fullstack Java / Angular Senior  
> **Niveau** : Intermédiaire → Senior  
> **Durée estimée** : 2 jours (16 heures)  
> **Prérequis** : Modules 07, 08, 09 (Angular complet)

---

## Objectifs pédagogiques

À l'issue de ce module, le stagiaire sera capable de :

1. Mettre en place un environnement de **tests unitaires Angular** avec `TestBed`
2. Tester des **composants Angular** avec leurs inputs, outputs et dépendances
3. Tester des **services Angular** avec `HttpClientTestingModule`
4. Écrire des **tests E2E complets avec Cypress** couvrant les parcours critiques
5. Utiliser les **bonnes pratiques Cypress** (data-cy, Page Object Model, fixtures, commands)
6. Implémenter des **tests cross-browser avec Playwright**
7. Mocker les **appels API** dans les tests E2E
8. Construire une **stratégie de tests cohérente** (pyramide des tests)
9. Mesurer et améliorer la **couverture de code** avec Istanbul/nyc
10. Appliquer les **tests de régression visuelle** par comparaison de screenshots

---

## Partie 1 — Tests unitaires Angular

### 1.1 Introduction au TestBed

`TestBed` est l'utilitaire principal fourni par Angular pour tester les composants, services et pipes dans un environnement proche de l'application réelle.

```typescript
// Exemple minimal — test d'un composant
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HelloComponent } from './hello.component';

describe('HelloComponent', () => {
  let component: HelloComponent;
  let fixture: ComponentFixture<HelloComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [HelloComponent],
      // imports, providers si nécessaire
    }).compileComponents();

    fixture = TestBed.createComponent(HelloComponent);
    component = fixture.componentInstance;
    fixture.detectChanges(); // équivalent au ngOnInit
  });

  it('devrait créer le composant', () => {
    expect(component).toBeTruthy();
  });

  it('devrait afficher le titre', () => {
    component.title = 'Bienvenue';
    fixture.detectChanges();
    const compiled = fixture.nativeElement as HTMLElement;
    expect(compiled.querySelector('h1')?.textContent).toContain('Bienvenue');
  });
});
```

### 1.2 ComponentFixture et accès au DOM

`ComponentFixture<T>` est le wrapper du composant sous test. Il donne accès à l'instance du composant, au DOM natif, et à l'`DebugElement`.

```typescript
import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { DebugElement } from '@angular/core';
import { ReactiveFormsModule } from '@angular/forms';
import { LoginComponent } from './login.component';

describe('LoginComponent', () => {
  let component: LoginComponent;
  let fixture: ComponentFixture<LoginComponent>;
  let de: DebugElement;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [LoginComponent],
      imports: [ReactiveFormsModule]
    }).compileComponents();

    fixture = TestBed.createComponent(LoginComponent);
    component = fixture.componentInstance;
    de = fixture.debugElement;
    fixture.detectChanges();
  });

  // Sélection d'éléments DOM
  it('devrait avoir un champ email', () => {
    const emailInput = de.query(By.css('input[formControlName="email"]'));
    expect(emailInput).toBeTruthy();
  });

  // Test d'interaction utilisateur
  it('devrait valider le formulaire avec des données correctes', () => {
    component.form.setValue({
      email: 'user@example.com',
      password: 'password123'
    });
    fixture.detectChanges();
    expect(component.form.valid).toBeTrue();
  });

  // Test du bouton désactivé
  it('devrait désactiver le bouton si le formulaire est invalide', () => {
    const btn = de.query(By.css('button[type="submit"]'));
    expect(btn.nativeElement.disabled).toBeTrue();
  });

  // Test de l'output (EventEmitter)
  it('devrait émettre un événement login à la soumission', fakeAsync(() => {
    let emittedValue: any;
    component.loginSuccess.subscribe((val: any) => emittedValue = val);

    component.form.setValue({
      email: 'user@example.com',
      password: 'password123'
    });
    de.query(By.css('form')).triggerEventHandler('ngSubmit', null);
    tick();

    expect(emittedValue).toBeTruthy();
  }));
});
```

### 1.3 Test d'un composant avec dépendances (Spy)

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Router } from '@angular/router';
import { of, throwError } from 'rxjs';
import { LoginComponent } from './login.component';
import { AuthService } from '../services/auth.service';

describe('LoginComponent (avec dépendances)', () => {
  let component: LoginComponent;
  let fixture: ComponentFixture<LoginComponent>;
  let authServiceSpy: jasmine.SpyObj<AuthService>;
  let routerSpy: jasmine.SpyObj<Router>;

  beforeEach(async () => {
    // Créer des spies pour les dépendances
    authServiceSpy = jasmine.createSpyObj('AuthService', ['login']);
    routerSpy = jasmine.createSpyObj('Router', ['navigate']);

    await TestBed.configureTestingModule({
      declarations: [LoginComponent],
      imports: [ReactiveFormsModule],
      providers: [
        { provide: AuthService, useValue: authServiceSpy },
        { provide: Router, useValue: routerSpy }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(LoginComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('devrait naviguer vers /dashboard après connexion réussie', fakeAsync(() => {
    // Configurer le spy pour retourner un observable de succès
    authServiceSpy.login.and.returnValue(of({ token: 'abc123', user: { id: 1 } }));

    component.form.setValue({ email: 'user@test.com', password: 'pass123' });
    component.onSubmit();
    tick(); // Résoudre les observables asynchrones

    expect(authServiceSpy.login).toHaveBeenCalledWith('user@test.com', 'pass123');
    expect(routerSpy.navigate).toHaveBeenCalledWith(['/dashboard']);
  }));

  it('devrait afficher un message d\'erreur en cas d\'échec', fakeAsync(() => {
    authServiceSpy.login.and.returnValue(
      throwError(() => ({ status: 401, error: { message: 'Identifiants invalides' } }))
    );

    component.form.setValue({ email: 'wrong@test.com', password: 'wrong' });
    component.onSubmit();
    tick();
    fixture.detectChanges();

    expect(component.errorMessage).toBe('Identifiants invalides');
    const errorEl = fixture.debugElement.query(By.css('.error-message'));
    expect(errorEl.nativeElement.textContent).toContain('Identifiants invalides');
  }));
});
```

### 1.4 Test d'un service avec HttpClientTestingModule

```typescript
import { TestBed } from '@angular/core/testing';
import {
  HttpClientTestingModule,
  HttpTestingController
} from '@angular/common/http/testing';
import { UserService } from './user.service';
import { User } from '../models/user.model';

describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  const mockUsers: User[] = [
    { id: 1, firstName: 'Alice', lastName: 'Martin', email: 'alice@test.com', role: 'USER', status: 'ACTIF', createdAt: '2024-01-01' },
    { id: 2, firstName: 'Bob',   lastName: 'Dupont', email: 'bob@test.com',   role: 'ADMIN', status: 'ACTIF', createdAt: '2024-01-02' }
  ];

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    // Vérifier qu'il n'y a pas de requêtes en attente
    httpMock.verify();
  });

  describe('getAll()', () => {
    it('devrait retourner la liste des utilisateurs', () => {
      const mockPage = {
        content: mockUsers,
        totalElements: 2,
        totalPages: 1,
        size: 10,
        number: 0
      };

      service.getAll().subscribe(page => {
        expect(page.content.length).toBe(2);
        expect(page.content).toEqual(mockUsers);
      });

      const req = httpMock.expectOne('/api/users');
      expect(req.request.method).toBe('GET');
      req.flush(mockPage);
    });

    it('devrait passer les paramètres de pagination', () => {
      service.getAll({ page: 2, size: 20, sort: 'name,asc' }).subscribe();

      const req = httpMock.expectOne(r =>
        r.url === '/api/users' &&
        r.params.get('page') === '2' &&
        r.params.get('size') === '20' &&
        r.params.get('sort') === 'name,asc'
      );
      expect(req.request.method).toBe('GET');
      req.flush({ content: [], totalElements: 0, totalPages: 0, size: 20, number: 2 });
    });
  });

  describe('create()', () => {
    it('devrait créer un utilisateur et retourner l\'utilisateur créé', () => {
      const newUser: Partial<User> = { firstName: 'Charlie', email: 'charlie@test.com' };
      const createdUser: User = { id: 3, ...newUser, lastName: '', role: 'USER', status: 'EN_ATTENTE', createdAt: '2024-01-03' } as User;

      service.create(newUser).subscribe(user => {
        expect(user.id).toBe(3);
        expect(user.firstName).toBe('Charlie');
      });

      const req = httpMock.expectOne('/api/users');
      expect(req.request.method).toBe('POST');
      expect(req.request.body).toEqual(newUser);
      req.flush(createdUser);
    });
  });

  describe('delete()', () => {
    it('devrait effectuer une requête DELETE', () => {
      service.delete(1).subscribe();

      const req = httpMock.expectOne('/api/users/1');
      expect(req.request.method).toBe('DELETE');
      req.flush(null);
    });

    it('devrait gérer une erreur 404', () => {
      service.delete(999).subscribe({
        error: err => expect(err.status).toBe(404)
      });

      const req = httpMock.expectOne('/api/users/999');
      req.flush('Not Found', { status: 404, statusText: 'Not Found' });
    });
  });
});
```

### 1.5 Test de pipes personnalisés

```typescript
// status-label.pipe.spec.ts
import { StatusLabelPipe } from './status-label.pipe';

describe('StatusLabelPipe', () => {
  let pipe: StatusLabelPipe;

  beforeEach(() => {
    pipe = new StatusLabelPipe();
  });

  it('devrait créer une instance', () => {
    expect(pipe).toBeTruthy();
  });

  it('devrait retourner "Actif" pour "ACTIF"', () => {
    expect(pipe.transform('ACTIF')).toBe('Actif');
  });

  it('devrait retourner "Inactif" pour "INACTIF"', () => {
    expect(pipe.transform('INACTIF')).toBe('Inactif');
  });

  it('devrait retourner la valeur d\'origine si le statut est inconnu', () => {
    expect(pipe.transform('UNKNOWN' as any)).toBe('UNKNOWN');
  });

  it('devrait gérer les valeurs null/undefined', () => {
    expect(pipe.transform(null as any)).toBe('');
    expect(pipe.transform(undefined as any)).toBe('');
  });
});
```

### 1.6 Test de guards et resolvers

```typescript
// auth.guard.spec.ts
import { TestBed } from '@angular/core/testing';
import { Router } from '@angular/router';
import { AuthGuard } from './auth.guard';
import { AuthService } from '../services/auth.service';

describe('AuthGuard', () => {
  let guard: AuthGuard;
  let authServiceSpy: jasmine.SpyObj<AuthService>;
  let routerSpy: jasmine.SpyObj<Router>;

  beforeEach(() => {
    authServiceSpy = jasmine.createSpyObj('AuthService', ['isAuthenticated']);
    routerSpy = jasmine.createSpyObj('Router', ['navigate', 'parseUrl', 'createUrlTree']);

    TestBed.configureTestingModule({
      providers: [
        AuthGuard,
        { provide: AuthService, useValue: authServiceSpy },
        { provide: Router, useValue: routerSpy }
      ]
    });
    guard = TestBed.inject(AuthGuard);
  });

  it('devrait autoriser l\'accès si l\'utilisateur est authentifié', () => {
    authServiceSpy.isAuthenticated.and.returnValue(true);
    expect(guard.canActivate({} as any, {} as any)).toBeTrue();
  });

  it('devrait rediriger vers /login si l\'utilisateur n\'est pas authentifié', () => {
    authServiceSpy.isAuthenticated.and.returnValue(false);
    guard.canActivate({} as any, {} as any);
    expect(routerSpy.navigate).toHaveBeenCalledWith(['/login']);
  });
});
```

---

## Partie 2 — Cypress (Tests E2E)

### 2.1 Installation et configuration

```bash
# Installation
npm install --save-dev cypress

# Lancer Cypress pour la première fois (génère la config)
npx cypress open

# Ou lancer en mode headless (CI/CD)
npx cypress run
```

#### Structure Cypress générée

```
cypress/
├── e2e/                    # Tests E2E (anciennement integration/)
│   ├── auth/
│   │   ├── login.cy.ts
│   │   └── logout.cy.ts
│   ├── users/
│   │   ├── users-list.cy.ts
│   │   └── user-crud.cy.ts
│   └── dashboard.cy.ts
├── fixtures/               # Données de test statiques (JSON)
│   ├── users.json
│   ├── user-single.json
│   └── auth-response.json
├── support/
│   ├── commands.ts         # Commandes Cypress personnalisées
│   ├── e2e.ts              # Point d'entrée global
│   └── index.d.ts          # Typage TypeScript des commandes
└── cypress.config.ts
```

#### `cypress.config.ts` — Configuration

```typescript
import { defineConfig } from 'cypress';

export default defineConfig({
  e2e: {
    baseUrl: 'http://localhost:4200',
    viewportWidth: 1280,
    viewportHeight: 720,
    defaultCommandTimeout: 8000,
    requestTimeout: 10000,
    responseTimeout: 10000,
    video: false,             // Désactiver les vidéos en local
    screenshotOnRunFailure: true,
    retries: {
      runMode: 2,             // 2 essais en mode CI
      openMode: 0
    },
    env: {
      apiUrl: 'http://localhost:8080/api',
      testUserEmail: 'test@example.com',
      testUserPassword: 'TestPass123!'
    },
    specPattern: 'cypress/e2e/**/*.cy.{ts,tsx}',
    supportFile: 'cypress/support/e2e.ts',
    setupNodeEvents(on, config) {
      // Plugins (coverage, reporters, etc.)
      return config;
    }
  },
  component: {
    devServer: {
      framework: 'angular',
      bundler: 'webpack'
    },
    specPattern: '**/*.cy.ts'
  }
});
```

---

### 2.2 Commandes Cypress essentielles

#### Navigation et sélection

```typescript
// Naviguer vers une URL
cy.visit('/login');
cy.visit('/users?page=2&size=20');

// Sélectionner par CSS
cy.get('input[type="email"]').type('user@test.com');
cy.get('.submit-btn').click();
cy.get('table tbody tr').should('have.length.greaterThan', 0);

// Sélectionner par data-cy (recommandé — insensible aux changements de style)
cy.get('[data-cy="login-email"]').type('admin@test.com');
cy.get('[data-cy="login-password"]').type('password123');
cy.get('[data-cy="login-submit"]').click();

// Trouver par texte
cy.contains('Tableau de bord').click();
cy.contains('h1', 'Gestion des utilisateurs').should('be.visible');

// Contenu de la page
cy.url().should('include', '/dashboard');
cy.title().should('eq', 'Admin Dashboard');
```

#### Assertions Cypress

```typescript
// Visibilité et existence
cy.get('[data-cy="user-table"]').should('be.visible');
cy.get('[data-cy="error-message"]').should('not.exist');
cy.get('button[type="submit"]').should('be.disabled');
cy.get('input[name="email"]').should('be.enabled');

// Texte et valeurs
cy.get('[data-cy="user-count"]').should('contain', '42');
cy.get('input[data-cy="email-field"]').should('have.value', 'user@test.com');
cy.get('[data-cy="status-badge"]').should('have.text', 'ACTIF');

// Classes CSS
cy.get('.alert-success').should('have.class', 'show');
cy.get('button').should('not.have.class', 'disabled');

// Attributs
cy.get('[data-cy="avatar"]').should('have.attr', 'src').and('include', 'avatar.png');

// Nombre d'éléments
cy.get('table tbody tr').should('have.length', 10);
cy.get('.notification-badge').should('have.length.at.least', 1);
```

#### Interactions

```typescript
// Remplir des champs
cy.get('[data-cy="first-name"]').clear().type('Jean');
cy.get('[data-cy="role-select"]').select('ADMIN');
cy.get('[data-cy="accept-terms"]').check();
cy.get('[data-cy="newsletter"]').uncheck();

// Clicks variés
cy.get('[data-cy="menu-toggle"]').click();
cy.get('[data-cy="delete-btn"]').dblclick();
cy.get('[data-cy="item-1"]').rightclick();

// Actions sur des éléments spécifiques dans une liste
cy.get('table tbody tr').eq(0).find('[data-cy="edit-btn"]').click();
cy.get('table tbody tr').contains('Alice Martin').parent().find('[data-cy="delete-btn"]').click();

// Upload de fichier
cy.get('input[type="file"]').selectFile('cypress/fixtures/avatar.png');

// Drag and drop
cy.get('[data-cy="task-1"]').drag('[data-cy="column-done"]');
```

---

### 2.3 Interception des appels API

L'interception est la fonctionnalité la plus puissante de Cypress : elle permet de contrôler les réponses réseau.

```typescript
// login.cy.ts
describe('Authentification', () => {

  beforeEach(() => {
    // Fixture : données statiques
    cy.fixture('auth-response.json').as('authData');
  });

  it('devrait se connecter avec des identifiants valides', () => {
    // Intercepter l'appel API de login
    cy.intercept('POST', '/api/auth/login', {
      statusCode: 200,
      body: {
        token: 'eyJhbGciOiJIUzI1NiJ9...',
        user: { id: 1, firstName: 'Alice', role: 'ADMIN' }
      }
    }).as('loginRequest');

    cy.visit('/login');
    cy.get('[data-cy="email"]').type('alice@test.com');
    cy.get('[data-cy="password"]').type('SecurePass123!');
    cy.get('[data-cy="login-btn"]').click();

    // Attendre la requête et vérifier
    cy.wait('@loginRequest').then(interception => {
      expect(interception.request.body.email).to.eq('alice@test.com');
    });

    // Vérifier la navigation post-login
    cy.url().should('include', '/dashboard');
    cy.get('[data-cy="welcome-message"]').should('contain', 'Alice');
  });

  it('devrait afficher une erreur pour des identifiants invalides', () => {
    cy.intercept('POST', '/api/auth/login', {
      statusCode: 401,
      body: { message: 'Email ou mot de passe incorrect' }
    }).as('loginFailed');

    cy.visit('/login');
    cy.get('[data-cy="email"]').type('wrong@test.com');
    cy.get('[data-cy="password"]').type('wrongpassword');
    cy.get('[data-cy="login-btn"]').click();

    cy.wait('@loginFailed');
    cy.get('[data-cy="error-alert"]')
      .should('be.visible')
      .and('contain', 'Email ou mot de passe incorrect');
    cy.url().should('include', '/login');
  });

  it('devrait afficher un loader pendant la requête', () => {
    cy.intercept('POST', '/api/auth/login', (req) => {
      req.reply((res) => {
        res.delay = 1000; // Simuler une latence réseau
        res.send({ statusCode: 200, body: { token: 'token123' } });
      });
    }).as('slowLogin');

    cy.visit('/login');
    cy.get('[data-cy="email"]').type('user@test.com');
    cy.get('[data-cy="password"]').type('password');
    cy.get('[data-cy="login-btn"]').click();

    // Vérifier le spinner pendant le chargement
    cy.get('[data-cy="login-spinner"]').should('be.visible');
    cy.wait('@slowLogin');
    cy.get('[data-cy="login-spinner"]').should('not.exist');
  });
});
```

#### Interception avec fixture

```json
// cypress/fixtures/users.json
{
  "content": [
    { "id": 1, "firstName": "Alice", "lastName": "Martin", "email": "alice@test.com", "role": "ADMIN", "status": "ACTIF" },
    { "id": 2, "firstName": "Bob", "lastName": "Dupont",  "email": "bob@test.com",   "role": "USER",  "status": "ACTIF" },
    { "id": 3, "firstName": "Carol","lastName": "Durand", "email": "carol@test.com",  "role": "VIEWER","status": "INACTIF" }
  ],
  "totalElements": 3,
  "totalPages": 1,
  "size": 10,
  "number": 0
}
```

```typescript
// users-list.cy.ts
describe('Liste des utilisateurs', () => {

  beforeEach(() => {
    // Connexion via commande personnalisée
    cy.login('admin@test.com', 'AdminPass123!');

    // Intercepter le chargement des utilisateurs
    cy.intercept('GET', '/api/users*', { fixture: 'users.json' }).as('getUsers');

    cy.visit('/users');
    cy.wait('@getUsers');
  });

  it('devrait afficher la liste des utilisateurs', () => {
    cy.get('table tbody tr').should('have.length', 3);
    cy.get('table tbody tr').first().should('contain', 'Alice Martin');
  });

  it('devrait filtrer les utilisateurs par nom', () => {
    cy.intercept('GET', '/api/users?search=Bob*', {
      fixture: 'users-filtered.json'
    }).as('searchUsers');

    cy.get('[data-cy="search-input"]').type('Bob');
    cy.wait('@searchUsers');

    cy.get('table tbody tr').should('have.length', 1);
    cy.get('table tbody tr').first().should('contain', 'Bob Dupont');
  });

  it('devrait ouvrir le formulaire de création', () => {
    cy.get('[data-cy="create-user-btn"]').click();
    cy.get('mat-dialog-container').should('be.visible');
    cy.get('[data-cy="dialog-title"]').should('contain', 'Nouvel utilisateur');
  });
});
```

---

### 2.4 Commandes personnalisées Cypress

```typescript
// cypress/support/commands.ts
declare global {
  namespace Cypress {
    interface Chainable {
      login(email: string, password: string): Chainable<void>;
      loginByApi(email: string, password: string): Chainable<void>;
      createUser(userData: Partial<User>): Chainable<User>;
      deleteUserByEmail(email: string): Chainable<void>;
      waitForLoading(): Chainable<void>;
      closeSnackbar(): Chainable<void>;
    }
  }
}

// Connexion via l'interface
Cypress.Commands.add('login', (email: string, password: string) => {
  cy.visit('/login');
  cy.get('[data-cy="email"]').type(email);
  cy.get('[data-cy="password"]').type(password, { log: false });
  cy.get('[data-cy="login-btn"]').click();
  cy.url().should('include', '/dashboard');
});

// Connexion directement via API (plus rapide — contourne l'UI)
Cypress.Commands.add('loginByApi', (email: string, password: string) => {
  cy.request('POST', `${Cypress.env('apiUrl')}/auth/login`, { email, password })
    .then(response => {
      window.localStorage.setItem('auth_token', response.body.token);
      window.localStorage.setItem('current_user', JSON.stringify(response.body.user));
    });
  cy.visit('/dashboard');
});

// Créer un utilisateur via l'API
Cypress.Commands.add('createUser', (userData) => {
  const token = window.localStorage.getItem('auth_token');
  cy.request({
    method: 'POST',
    url: `${Cypress.env('apiUrl')}/users`,
    headers: { Authorization: `Bearer ${token}` },
    body: userData
  }).its('body');
});

// Attendre la fin du chargement
Cypress.Commands.add('waitForLoading', () => {
  cy.get('[data-cy="loading-spinner"]').should('not.exist');
  cy.get('[data-cy="skeleton-loader"]').should('not.exist');
});

// Fermer un snackbar Material
Cypress.Commands.add('closeSnackbar', () => {
  cy.get('mat-snack-bar-container button').click();
});
```

---

### 2.5 Page Object Model avec Cypress

```typescript
// cypress/support/page-objects/login.page.ts
export class LoginPage {
  visit()                          { return cy.visit('/login'); }
  getEmailInput()                  { return cy.get('[data-cy="login-email"]'); }
  getPasswordInput()               { return cy.get('[data-cy="login-password"]'); }
  getSubmitBtn()                   { return cy.get('[data-cy="login-submit"]'); }
  getErrorAlert()                  { return cy.get('[data-cy="login-error"]'); }
  getSpinner()                     { return cy.get('[data-cy="login-spinner"]'); }

  fillEmail(email: string)         { return this.getEmailInput().clear().type(email); }
  fillPassword(password: string)   { return this.getPasswordInput().type(password, { log: false }); }
  submit()                         { return this.getSubmitBtn().click(); }

  login(email: string, password: string) {
    this.fillEmail(email);
    this.fillPassword(password);
    this.submit();
  }
}

// cypress/support/page-objects/users.page.ts
export class UsersPage {
  visit()                     { return cy.visit('/users'); }
  getTable()                  { return cy.get('[data-cy="users-table"]'); }
  getRows()                   { return cy.get('[data-cy="user-row"]'); }
  getCreateBtn()              { return cy.get('[data-cy="create-user-btn"]'); }
  getSearchInput()            { return cy.get('[data-cy="search-input"]'); }
  getDeleteBtn(row: number)   { return cy.get(`[data-cy="delete-btn-${row}"]`); }
  getEditBtn(row: number)     { return cy.get(`[data-cy="edit-btn-${row}"]`); }
  getPaginationInfo()         { return cy.get('[data-cy="pagination-info"]'); }

  search(term: string) {
    this.getSearchInput().clear().type(term);
    return this;
  }
}

// Utilisation dans un test
import { LoginPage } from '../support/page-objects/login.page';
import { UsersPage } from '../support/page-objects/users.page';

const loginPage = new LoginPage();
const usersPage = new UsersPage();

describe('Gestion des utilisateurs (POM)', () => {
  before(() => {
    loginPage.visit();
    loginPage.login('admin@test.com', 'AdminPass!');
  });

  it('devrait afficher le tableau des utilisateurs', () => {
    usersPage.visit();
    usersPage.getTable().should('be.visible');
    usersPage.getRows().should('have.length.greaterThan', 0);
  });
});
```

---

### 2.6 Test d'un flux CRUD complet

```typescript
// cypress/e2e/users/user-crud.cy.ts
describe('CRUD Utilisateurs', () => {
  const testUser = {
    firstName: 'TestUser',
    lastName: 'Cypress',
    email: `cypress-${Date.now()}@test.com`,
    role: 'USER'
  };

  before(() => {
    cy.loginByApi(Cypress.env('testUserEmail'), Cypress.env('testUserPassword'));
  });

  it('devrait créer un nouvel utilisateur', () => {
    cy.intercept('POST', '/api/users', (req) => {
      req.reply({ statusCode: 201, body: { id: 99, ...req.body } });
    }).as('createUser');

    cy.intercept('GET', '/api/users*').as('reloadUsers');

    cy.visit('/users');
    cy.get('[data-cy="create-user-btn"]').click();

    // Remplir le formulaire dans la dialog
    cy.get('mat-dialog-container').within(() => {
      cy.get('[data-cy="first-name"]').type(testUser.firstName);
      cy.get('[data-cy="last-name"]').type(testUser.lastName);
      cy.get('[data-cy="email"]').type(testUser.email);
      cy.get('[data-cy="role-select"]').click();
    });

    cy.get('.mat-option').contains('Utilisateur').click();

    cy.get('mat-dialog-container').within(() => {
      cy.get('[data-cy="save-btn"]').click();
    });

    cy.wait('@createUser').its('request.body').should('include', {
      firstName: testUser.firstName,
      email: testUser.email
    });

    // Vérifier le snackbar de succès
    cy.get('mat-snack-bar-container')
      .should('be.visible')
      .and('contain', 'créé');
  });

  it('devrait modifier un utilisateur', () => {
    cy.intercept('PUT', '/api/users/*', { statusCode: 200, body: {} }).as('updateUser');

    cy.visit('/users');
    cy.get('[data-cy="edit-btn-1"]').click();

    cy.get('mat-dialog-container').within(() => {
      cy.get('[data-cy="first-name"]').clear().type('Modifié');
      cy.get('[data-cy="save-btn"]').click();
    });

    cy.wait('@updateUser');
    cy.get('mat-snack-bar-container').should('contain', 'modifié');
  });

  it('devrait supprimer un utilisateur avec confirmation', () => {
    cy.intercept('DELETE', '/api/users/1', { statusCode: 204 }).as('deleteUser');

    cy.visit('/users');
    cy.get('[data-cy="delete-btn-1"]').click();

    // Boîte de confirmation
    cy.get('mat-dialog-container').within(() => {
      cy.get('[data-cy="confirm-delete-btn"]').click();
    });

    cy.wait('@deleteUser');
    cy.get('mat-snack-bar-container').should('contain', 'supprimé');
  });

  it('devrait annuler la suppression', () => {
    cy.visit('/users');
    cy.get('[data-cy="delete-btn-1"]').click();

    cy.get('mat-dialog-container').within(() => {
      cy.get('[data-cy="cancel-btn"]').click();
    });

    cy.get('mat-dialog-container').should('not.exist');
    cy.url().should('include', '/users');
  });
});
```

---

### 2.7 Cypress Component Testing

```typescript
// user-card.component.cy.ts (co-localisé avec le composant)
import { mount } from 'cypress/angular';
import { UserCardComponent } from './user-card.component';
import { User } from '../models/user.model';

const mockUser: User = {
  id: 1, firstName: 'Alice', lastName: 'Martin',
  email: 'alice@test.com', role: 'ADMIN', status: 'ACTIF', createdAt: '2024-01-01'
};

describe('UserCardComponent', () => {
  it('devrait afficher les informations de l\'utilisateur', () => {
    mount(UserCardComponent, {
      componentProperties: { user: mockUser }
    });

    cy.get('[data-cy="user-name"]').should('contain', 'Alice Martin');
    cy.get('[data-cy="user-email"]').should('contain', 'alice@test.com');
    cy.get('[data-cy="user-status"]').should('have.class', 'status-actif');
  });

  it('devrait émettre l\'événement delete au clic sur supprimer', () => {
    const onDelete = cy.stub().as('onDelete');

    mount(UserCardComponent, {
      componentProperties: {
        user: mockUser,
        delete: { emit: onDelete } as any
      }
    });

    cy.get('[data-cy="delete-btn"]').click();
    cy.get('@onDelete').should('have.been.calledWith', mockUser.id);
  });
});
```

---

## Partie 3 — Playwright

### 3.1 Installation et configuration

```bash
# Installation interactive (choisir navigateurs, TypeScript)
npm init playwright@latest

# Ou installation manuelle
npm install --save-dev @playwright/test
npx playwright install  # Télécharge Chromium, Firefox, WebKit
```

#### `playwright.config.ts`

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e-playwright',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['html', { outputFolder: 'playwright-report' }],
    ['list']
  ],

  use: {
    baseURL: 'http://localhost:4200',
    trace: 'on-first-retry',        // Capture les traces pour debug
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    actionTimeout: 8_000,
    navigationTimeout: 30_000,
  },

  projects: [
    // Tests authentification (setup pour les autres)
    { name: 'setup', testMatch: /.*\.setup\.ts/ },

    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
      dependencies: ['setup']
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
      dependencies: ['setup']
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
      dependencies: ['setup']
    },
    {
      name: 'mobile-chrome',
      use: { ...devices['Pixel 5'] },
      dependencies: ['setup']
    },
    {
      name: 'mobile-safari',
      use: { ...devices['iPhone 12'] },
      dependencies: ['setup']
    }
  ],

  webServer: {
    command: 'npm start',
    url: 'http://localhost:4200',
    reuseExistingServer: !process.env.CI,
  }
});
```

---

### 3.2 API Playwright — Guide complet

```typescript
// e2e-playwright/auth/login.spec.ts
import { test, expect, Page } from '@playwright/test';

test.describe('Authentification', () => {

  test('connexion réussie', async ({ page }) => {
    // Navigation
    await page.goto('/login');

    // Sélection par role (recommandé pour l'accessibilité)
    await page.getByRole('textbox', { name: 'Email' }).fill('admin@test.com');
    await page.getByRole('textbox', { name: 'Mot de passe' }).fill('AdminPass123!');
    await page.getByRole('button', { name: 'Se connecter' }).click();

    // Assertions
    await expect(page).toHaveURL(/dashboard/);
    await expect(page.getByRole('heading', { name: 'Tableau de bord' })).toBeVisible();
  });

  test('affiche une erreur pour identifiants incorrects', async ({ page }) => {
    // Mock de l'API
    await page.route('/api/auth/login', async route => {
      await route.fulfill({
        status: 401,
        contentType: 'application/json',
        body: JSON.stringify({ message: 'Identifiants invalides' })
      });
    });

    await page.goto('/login');
    await page.getByTestId('login-email').fill('wrong@test.com');
    await page.getByTestId('login-password').fill('wrongpass');
    await page.getByTestId('login-submit').click();

    await expect(page.getByText('Identifiants invalides')).toBeVisible();
    await expect(page).toHaveURL(/login/);
  });
});
```

#### Sélecteurs Playwright

```typescript
// Par rôle ARIA (recommandé — le plus robuste)
page.getByRole('button', { name: 'Enregistrer' })
page.getByRole('textbox', { name: 'Email' })
page.getByRole('checkbox', { name: 'Accepter les conditions' })
page.getByRole('link', { name: 'Tableau de bord' })
page.getByRole('row', { name: 'Alice Martin' })

// Par data-testid
page.getByTestId('submit-btn')
page.getByTestId('user-table')

// Par texte
page.getByText('Bienvenue, Alice')
page.getByText(/Utilisateurs \(\d+\)/)  // Regex

// Par label (pour les champs de formulaire)
page.getByLabel('Prénom')
page.getByLabel('Rôle')

// Par placeholder
page.getByPlaceholder('Rechercher un utilisateur...')

// CSS (fallback)
page.locator('.mat-table tbody tr')
page.locator('[data-cy="user-row"]')

// Combinaisons
page.getByRole('row').filter({ hasText: 'Alice' })
page.locator('mat-dialog-container').getByRole('button', { name: 'Confirmer' })
```

#### Mock des API avec Playwright

```typescript
// users.spec.ts
import { test, expect } from '@playwright/test';
import usersFixture from '../fixtures/users.json';

test.describe('Liste des utilisateurs', () => {

  test.beforeEach(async ({ page }) => {
    // Intercepter avant la navigation
    await page.route('**/api/users**', async route => {
      const url = new URL(route.request().url());
      const search = url.searchParams.get('search');

      if (search) {
        const filtered = {
          ...usersFixture,
          content: usersFixture.content.filter(u =>
            u.firstName.toLowerCase().includes(search.toLowerCase())
          )
        };
        await route.fulfill({ json: filtered });
      } else {
        await route.fulfill({ json: usersFixture });
      }
    });

    await page.goto('/users');
  });

  test('affiche tous les utilisateurs', async ({ page }) => {
    await expect(page.locator('[data-cy="user-row"]')).toHaveCount(3);
  });

  test('filtre les utilisateurs', async ({ page }) => {
    await page.getByPlaceholder('Rechercher...').fill('Alice');
    await expect(page.locator('[data-cy="user-row"]')).toHaveCount(1);
    await expect(page.getByText('Alice Martin')).toBeVisible();
  });

  test('intercepte et vérifie la requête de suppression', async ({ page }) => {
    let deleteRequestBody: any;

    await page.route('**/api/users/1', async route => {
      if (route.request().method() === 'DELETE') {
        deleteRequestBody = route.request().postData();
        await route.fulfill({ status: 204 });
      } else {
        await route.continue();
      }
    });

    await page.getByTestId('delete-btn-1').click();
    await page.getByRole('button', { name: 'Confirmer' }).click();

    await expect(page.locator('mat-snack-bar-container')).toContainText('supprimé');
  });
});
```

#### Page Object Model Playwright

```typescript
// e2e-playwright/pages/login.page.ts
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitBtn: Locator;
  readonly errorAlert: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput    = page.getByRole('textbox', { name: 'Email' });
    this.passwordInput = page.getByRole('textbox', { name: 'Mot de passe' });
    this.submitBtn     = page.getByRole('button', { name: 'Se connecter' });
    this.errorAlert    = page.getByRole('alert');
  }

  async navigate(): Promise<void> {
    await this.page.goto('/login');
  }

  async login(email: string, password: string): Promise<void> {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitBtn.click();
  }

  async getErrorMessage(): Promise<string | null> {
    return this.errorAlert.textContent();
  }
}
```

---

### 3.3 Playwright — Setup d'authentification global

```typescript
// e2e-playwright/auth.setup.ts
import { test as setup, expect } from '@playwright/test';
import path from 'path';

const authFile = path.join(__dirname, '../.playwright/auth/admin.json');

setup('authenticate as admin', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('admin@test.com');
  await page.getByLabel('Mot de passe').fill('AdminPass123!');
  await page.getByRole('button', { name: 'Se connecter' }).click();

  await expect(page).toHaveURL(/dashboard/);

  // Sauvegarder l'état d'authentification (cookies + localStorage)
  await page.context().storageState({ path: authFile });
});
```

```typescript
// playwright.config.ts — Utiliser le state sauvegardé
{
  name: 'chromium',
  use: {
    ...devices['Desktop Chrome'],
    storageState: '.playwright/auth/admin.json'  // Réutiliser la session
  },
  dependencies: ['setup']
}
```

---

### 3.4 Tests de régression visuelle (Screenshot comparison)

```typescript
// visual.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Régression visuelle', () => {

  test('dashboard ressemble au screenshot de référence', async ({ page }) => {
    await page.goto('/dashboard');
    await page.waitForLoadState('networkidle');

    // Cacher les éléments dynamiques (dates, compteurs)
    await page.evaluate(() => {
      document.querySelectorAll('[data-dynamic]').forEach(el => {
        (el as HTMLElement).style.visibility = 'hidden';
      });
    });

    await expect(page).toHaveScreenshot('dashboard.png', {
      threshold: 0.1,          // 10% de tolérance aux pixels
      maxDiffPixels: 100,
      fullPage: true
    });
  });

  test('dialog utilisateur ressemble au screenshot', async ({ page }) => {
    await page.goto('/users');
    await page.getByTestId('create-user-btn').click();
    await expect(page.locator('mat-dialog-container')).toBeVisible();

    await expect(page.locator('mat-dialog-container')).toHaveScreenshot('user-dialog.png');
  });
});
```

---

### 3.5 Cypress vs Playwright — Comparaison objective

| Critère | Cypress | Playwright |
|---------|---------|-----------|
| **Navigateurs supportés** | Chrome, Firefox, Edge | Chrome, Firefox, Safari, Edge, Mobile |
| **API** | jQuery-like (chainable) | Promise/async-await |
| **Vitesse** | Bonne | Excellente (parallèle natif) |
| **Débogage** | Time-travel, UI excellente | Trace viewer, inspector |
| **Component Testing** | Oui (beta → stable) | Expérimental |
| **Network mocking** | cy.intercept() puissant | page.route() complet |
| **Accessibilité** | Basique | Excellente (getByRole) |
| **Cross-browser** | Limité (pas Safari) | Excellent (WebKit) |
| **CI/CD** | Très bien intégré | Excellent |
| **Courbe d'apprentissage** | Facile | Modérée |
| **Rapports** | Dashboard Cypress | HTML, Allure, JUnit |

**Recommandation** :
- **Cypress** : Équipe débutante E2E, projets Angular majoritairement Chrome/Firefox
- **Playwright** : Tests cross-browser critiques (Safari/Mobile), forte parallélisation CI, projets mature

---

## Partie 4 — Stratégie de tests frontend

### 4.1 La pyramide des tests

```
           /\
          /  \    Tests E2E (Cypress/Playwright)
         /    \   Moins nombreux, plus lents, plus coûteux
        /------\
       /        \   Tests d'intégration (TestBed + HTTP mock)
      /          \  Couvrent les flux et intégrations
     /------------\
    /              \   Tests unitaires (Jasmine/Jest)
   /                \  Nombreux, rapides, bas niveau
  /------------------\
```

### 4.2 Ce qu'il FAUT tester

| Type | Quoi tester |
|------|------------|
| **Unitaire** | Pipes, services, validateurs, formatters, logique métier pure |
| **Composant** | Rendu conditionnel, inputs/outputs, formulaires |
| **Service** | Appels HTTP, transformations de données, gestion d'erreurs |
| **E2E** | Parcours critiques : login, création, édition, suppression |

### 4.3 Ce qu'il NE FAUT PAS tester

- Les API Angular (TestBed lui-même)
- Les composants tiers (Angular Material, Bootstrap)
- La configuration de l'application
- Les styles CSS purs

### 4.4 Coverage avec Istanbul

```bash
# Lancer les tests avec coverage
ng test --code-coverage

# Configuration dans angular.json
"test": {
  "options": {
    "codeCoverage": true,
    "codeCoverageExclude": [
      "src/app/**/*.module.ts",
      "src/app/**/*.model.ts",
      "src/environments/**"
    ]
  }
}
```

#### Configuration minimale (karma.conf.js / jest.config.js)

```javascript
// karma.conf.js
coverageReporter: {
  type: 'html',
  dir: 'coverage/',
  subdir: '.',
  check: {
    global: {
      statements: 70,
      branches: 60,
      functions: 70,
      lines: 70
    }
  }
}
```

### 4.5 Intégration CI/CD (GitHub Actions)

```yaml
# .github/workflows/test-frontend.yml
name: Frontend Tests

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: ng test --watch=false --code-coverage --browsers=ChromeHeadless
      - uses: codecov/codecov-action@v3

  cypress-e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: cypress-io/github-action@v6
        with:
          start: npm start
          wait-on: 'http://localhost:4200'
          browser: chrome

  playwright-e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Ressources et références

- [Angular Testing Guide](https://angular.io/guide/testing)
- [Cypress Documentation](https://docs.cypress.io)
- [Cypress Best Practices](https://docs.cypress.io/guides/references/best-practices)
- [Playwright Documentation](https://playwright.dev)
- [Testing Library Angular](https://testing-library.com/docs/angular-testing-library/intro/)
- [Istanbul Coverage](https://istanbul.js.org/)
- [Jasmine Framework](https://jasmine.github.io/)
