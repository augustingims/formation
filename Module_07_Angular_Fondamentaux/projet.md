# Module 07 — Projet : Application Todo List (Angular Fondamentaux)

## Description du projet

Vous allez construire une **application de gestion de tâches (Todo App)** complète en Angular 17+ standalone. Ce projet met en pratique tous les fondamentaux du module : composants, services, data binding, communication entre composants et RxJS.

### Fonctionnalités attendues

- Afficher une liste de tâches
- Ajouter une nouvelle tâche
- Marquer une tâche comme complétée / non-complétée
- Supprimer une tâche
- Filtrer les tâches (Toutes / Actives / Complétées)
- Compteur de tâches restantes
- Vider toutes les tâches complétées
- Persistance dans le `localStorage`

---

## Architecture du projet

```
src/app/
├── models/
│   └── todo.model.ts               ← Interface et types
├── services/
│   └── todo.service.ts             ← Logique métier + BehaviorSubject
├── components/
│   ├── todo-header/
│   │   ├── todo-header.component.ts
│   │   └── todo-header.component.html
│   ├── todo-list/
│   │   ├── todo-list.component.ts
│   │   └── todo-list.component.html
│   ├── todo-item/
│   │   ├── todo-item.component.ts
│   │   └── todo-item.component.html
│   └── todo-footer/
│       ├── todo-footer.component.ts
│       └── todo-footer.component.html
├── pipes/
│   └── filter-todos.pipe.ts        ← Pipe de filtrage
├── app.component.ts
└── app.component.html
```

---

## Étape 1 — Initialisation du projet

```bash
ng new todo-app --standalone --routing=false --style=scss --strict
cd todo-app
ng serve --open
```

---

## Étape 2 — Modèle de données

```typescript
// src/app/models/todo.model.ts

export type FilterType = 'all' | 'active' | 'completed';

export interface Todo {
  id: string;          // UUID généré
  title: string;       // Texte de la tâche
  completed: boolean;  // État de la tâche
  createdAt: Date;     // Date de création
  priority: 'low' | 'medium' | 'high'; // Priorité
}

// Type pour la création (sans id ni createdAt)
export type CreateTodoDto = Omit<Todo, 'id' | 'createdAt'>;
```

---

## Étape 3 — Le Service TodoService

Le service est le cœur de l'application. Il gère l'état global via `BehaviorSubject` et la persistance dans le `localStorage`.

```typescript
// src/app/services/todo.service.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable, combineLatest, map } from 'rxjs';
import { Todo, CreateTodoDto, FilterType } from '../models/todo.model';

@Injectable({
  providedIn: 'root'
})
export class TodoService {

  private readonly STORAGE_KEY = 'todo-app-v1';

  // --- État privé (BehaviorSubject) ---
  private todos$ = new BehaviorSubject<Todo[]>(this.loadFromStorage());
  private filter$ = new BehaviorSubject<FilterType>('all');

  // --- Observables publics (lecture seule) ---

  /**
   * Liste filtrée des tâches selon le filtre actif
   * Utilise combineLatest pour réagir aux changements de tâches ET de filtre
   */
  filteredTodos$: Observable<Todo[]> = combineLatest([
    this.todos$,
    this.filter$
  ]).pipe(
    map(([todos, filter]) => {
      switch (filter) {
        case 'active':    return todos.filter(t => !t.completed);
        case 'completed': return todos.filter(t => t.completed);
        default:          return todos;
      }
    })
  );

  /**
   * Nombre de tâches actives (non complétées)
   */
  activeCount$: Observable<number> = this.todos$.pipe(
    map(todos => todos.filter(t => !t.completed).length)
  );

  /**
   * Nombre total de tâches complétées
   */
  completedCount$: Observable<number> = this.todos$.pipe(
    map(todos => todos.filter(t => t.completed).length)
  );

  /**
   * Filtre actuellement actif
   */
  currentFilter$: Observable<FilterType> = this.filter$.asObservable();

  /**
   * True si toutes les tâches sont complétées
   */
  allCompleted$: Observable<boolean> = this.todos$.pipe(
    map(todos => todos.length > 0 && todos.every(t => t.completed))
  );

  // --- Actions (méthodes publiques) ---

  /**
   * Ajouter une nouvelle tâche
   */
  addTodo(dto: CreateTodoDto): void {
    const newTodo: Todo = {
      ...dto,
      id: this.generateId(),
      createdAt: new Date()
    };

    const current = this.todos$.value;
    this.updateTodos([...current, newTodo]);
  }

  /**
   * Basculer l'état complété d'une tâche
   */
  toggleTodo(id: string): void {
    const updated = this.todos$.value.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    );
    this.updateTodos(updated);
  }

  /**
   * Mettre à jour le titre d'une tâche
   */
  updateTodoTitle(id: string, title: string): void {
    if (!title.trim()) {
      this.deleteTodo(id); // Supprime si titre vide
      return;
    }
    const updated = this.todos$.value.map(todo =>
      todo.id === id ? { ...todo, title: title.trim() } : todo
    );
    this.updateTodos(updated);
  }

  /**
   * Supprimer une tâche
   */
  deleteTodo(id: string): void {
    const filtered = this.todos$.value.filter(t => t.id !== id);
    this.updateTodos(filtered);
  }

  /**
   * Supprimer toutes les tâches complétées
   */
  clearCompleted(): void {
    const active = this.todos$.value.filter(t => !t.completed);
    this.updateTodos(active);
  }

  /**
   * Basculer TOUTES les tâches (tout compléter / tout décompléter)
   */
  toggleAll(): void {
    const allCompleted = this.todos$.value.every(t => t.completed);
    const updated = this.todos$.value.map(todo => ({
      ...todo,
      completed: !allCompleted
    }));
    this.updateTodos(updated);
  }

  /**
   * Changer le filtre actif
   */
  setFilter(filter: FilterType): void {
    this.filter$.next(filter);
  }

  // --- Méthodes privées ---

  /**
   * Met à jour le BehaviorSubject ET sauvegarde dans localStorage
   */
  private updateTodos(todos: Todo[]): void {
    this.todos$.next(todos);
    this.saveToStorage(todos);
  }

  /**
   * Sauvegarde dans localStorage (sérialisation JSON)
   */
  private saveToStorage(todos: Todo[]): void {
    try {
      localStorage.setItem(this.STORAGE_KEY, JSON.stringify(todos));
    } catch (e) {
      console.warn('Impossible de sauvegarder dans localStorage:', e);
    }
  }

  /**
   * Charge depuis localStorage (désérialisation + reconversion des dates)
   */
  private loadFromStorage(): Todo[] {
    try {
      const data = localStorage.getItem(this.STORAGE_KEY);
      if (!data) return this.getDefaultTodos();

      // Reconversion des strings ISO en objets Date
      const todos: Todo[] = JSON.parse(data);
      return todos.map(todo => ({
        ...todo,
        createdAt: new Date(todo.createdAt)
      }));
    } catch (e) {
      console.warn('Erreur de lecture localStorage:', e);
      return this.getDefaultTodos();
    }
  }

  /**
   * Données de démonstration pour le premier lancement
   */
  private getDefaultTodos(): Todo[] {
    return [
      {
        id: this.generateId(),
        title: 'Apprendre Angular 17',
        completed: true,
        createdAt: new Date(),
        priority: 'high'
      },
      {
        id: this.generateId(),
        title: 'Maîtriser RxJS',
        completed: false,
        createdAt: new Date(),
        priority: 'high'
      },
      {
        id: this.generateId(),
        title: 'Créer une Todo App',
        completed: false,
        createdAt: new Date(),
        priority: 'medium'
      }
    ];
  }

  /**
   * Génère un identifiant unique simple
   */
  private generateId(): string {
    return Date.now().toString(36) + Math.random().toString(36).substring(2);
  }
}
```

---

## Étape 4 — Pipe de filtrage

```typescript
// src/app/pipes/filter-todos.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';
import { Todo } from '../models/todo.model';

/**
 * Pipe pur pour filtrer les tâches par texte de recherche
 * Utilisé dans le template : todos | filterTodos:searchTerm
 */
@Pipe({
  name: 'filterTodos',
  standalone: true,
  pure: true  // Recalculé seulement si les références changent
})
export class FilterTodosPipe implements PipeTransform {
  transform(todos: Todo[] | null, searchTerm: string): Todo[] {
    if (!todos) return [];
    if (!searchTerm.trim()) return todos;

    const term = searchTerm.toLowerCase().trim();
    return todos.filter(todo =>
      todo.title.toLowerCase().includes(term)
    );
  }
}
```

---

## Étape 5 — Composant Header (Ajout de tâches)

```typescript
// src/app/components/todo-header/todo-header.component.ts
import {
  Component, Output, EventEmitter,
  ViewChild, ElementRef
} from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { CreateTodoDto } from '../../models/todo.model';

@Component({
  selector: 'app-todo-header',
  standalone: true,
  imports: [CommonModule, FormsModule],
  templateUrl: './todo-header.component.html'
})
export class TodoHeaderComponent {

  // Données du formulaire (two-way binding)
  newTitle = '';
  newPriority: 'low' | 'medium' | 'high' = 'medium';

  // Référence à l'input pour le focus automatique
  @ViewChild('titleInput') titleInput!: ElementRef<HTMLInputElement>;

  // Événement émis vers le composant parent
  @Output() todoAdded = new EventEmitter<CreateTodoDto>();

  /**
   * Soumission du formulaire d'ajout
   */
  onSubmit(): void {
    const title = this.newTitle.trim();
    if (!title) return; // Validation : titre requis

    // Émission de l'événement vers le parent
    this.todoAdded.emit({
      title,
      completed: false,
      priority: this.newPriority
    });

    // Réinitialisation du formulaire
    this.newTitle = '';
    this.newPriority = 'medium';

    // Redonner le focus au champ de saisie
    this.titleInput.nativeElement.focus();
  }

  /**
   * Validation à la frappe (Entrée pour valider, Escape pour annuler)
   */
  onKeydown(event: KeyboardEvent): void {
    if (event.key === 'Enter') {
      this.onSubmit();
    } else if (event.key === 'Escape') {
      this.newTitle = '';
    }
  }
}
```

```html
<!-- src/app/components/todo-header/todo-header.component.html -->
<header class="todo-header">
  <h1 class="title">
    <span class="icon">✓</span> Todo App
  </h1>

  <div class="add-form">
    <!-- Champ de saisie principal avec two-way binding -->
    <input
      #titleInput
      class="new-todo-input"
      type="text"
      [(ngModel)]="newTitle"
      (keydown)="onKeydown($event)"
      placeholder="Que devez-vous faire ?"
      autofocus>

    <!-- Sélecteur de priorité -->
    <select class="priority-select" [(ngModel)]="newPriority">
      <option value="low">Basse</option>
      <option value="medium">Moyenne</option>
      <option value="high">Haute</option>
    </select>

    <!-- Bouton d'ajout -->
    <button
      class="add-btn"
      (click)="onSubmit()"
      [disabled]="!newTitle.trim()">
      Ajouter
    </button>
  </div>

  <!-- Validation visuelle -->
  <p class="hint" *ngIf="newTitle.trim()">
    Appuyez sur <kbd>Entrée</kbd> pour ajouter
  </p>
</header>
```

---

## Étape 6 — Composant TodoItem (Un élément de la liste)

```typescript
// src/app/components/todo-item/todo-item.component.ts
import {
  Component, Input, Output, EventEmitter,
  OnInit, ViewChild, ElementRef
} from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { Todo } from '../../models/todo.model';

@Component({
  selector: 'app-todo-item',
  standalone: true,
  imports: [CommonModule, FormsModule],
  templateUrl: './todo-item.component.html'
})
export class TodoItemComponent {

  // Données reçues du parent
  @Input({ required: true }) todo!: Todo;

  // Événements émis vers le parent
  @Output() toggled   = new EventEmitter<string>();
  @Output() deleted   = new EventEmitter<string>();
  @Output() titleChanged = new EventEmitter<{ id: string; title: string }>();

  // État d'édition local
  isEditing = false;
  editTitle = '';

  @ViewChild('editInput') editInput!: ElementRef<HTMLInputElement>;

  /**
   * Couleur selon la priorité
   */
  get priorityColor(): string {
    const colors = {
      high: '#e74c3c',
      medium: '#f39c12',
      low: '#27ae60'
    };
    return colors[this.todo.priority];
  }

  /**
   * Bascule l'état complété
   */
  onToggle(): void {
    this.toggled.emit(this.todo.id);
  }

  /**
   * Supprime la tâche
   */
  onDelete(): void {
    this.deleted.emit(this.todo.id);
  }

  /**
   * Active le mode édition
   */
  startEditing(): void {
    this.isEditing = true;
    this.editTitle = this.todo.title;

    // Focus sur le champ d'édition (après rendu Angular)
    setTimeout(() => this.editInput?.nativeElement.focus(), 0);
  }

  /**
   * Valide les modifications
   */
  confirmEdit(): void {
    if (!this.isEditing) return;
    this.titleChanged.emit({ id: this.todo.id, title: this.editTitle });
    this.isEditing = false;
  }

  /**
   * Annule les modifications
   */
  cancelEdit(): void {
    this.isEditing = false;
    this.editTitle = '';
  }

  /**
   * Gestion clavier en mode édition
   */
  onEditKeydown(event: KeyboardEvent): void {
    if (event.key === 'Enter') this.confirmEdit();
    if (event.key === 'Escape') this.cancelEdit();
  }
}
```

```html
<!-- src/app/components/todo-item/todo-item.component.html -->
<li
  class="todo-item"
  [class.completed]="todo.completed"
  [class.editing]="isEditing">

  <!-- Mode affichage (par défaut) -->
  <div class="view" *ngIf="!isEditing">

    <!-- Indicateur de priorité -->
    <span
      class="priority-dot"
      [style.background-color]="priorityColor"
      [title]="'Priorité : ' + todo.priority">
    </span>

    <!-- Checkbox de complétion -->
    <input
      type="checkbox"
      class="toggle"
      [checked]="todo.completed"
      (change)="onToggle()">

    <!-- Titre de la tâche (double-clic pour éditer) -->
    <label
      class="todo-title"
      [class.line-through]="todo.completed"
      (dblclick)="startEditing()">
      {{ todo.title }}
    </label>

    <!-- Date de création -->
    <small class="created-at">
      {{ todo.createdAt | date:'dd/MM HH:mm' }}
    </small>

    <!-- Bouton de suppression -->
    <button
      class="destroy"
      (click)="onDelete()"
      title="Supprimer">
      ✕
    </button>
  </div>

  <!-- Mode édition (double-clic sur le titre) -->
  <div class="edit-mode" *ngIf="isEditing">
    <input
      #editInput
      class="edit-input"
      type="text"
      [(ngModel)]="editTitle"
      (blur)="confirmEdit()"
      (keydown)="onEditKeydown($event)">
    <button class="save-btn" (click)="confirmEdit()">Sauvegarder</button>
    <button class="cancel-btn" (click)="cancelEdit()">Annuler</button>
  </div>
</li>
```

---

## Étape 7 — Composant TodoList (Liste complète)

```typescript
// src/app/components/todo-list/todo-list.component.ts
import { Component, Input, Output, EventEmitter } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { Todo } from '../../models/todo.model';
import { TodoItemComponent } from '../todo-item/todo-item.component';
import { FilterTodosPipe } from '../../pipes/filter-todos.pipe';

@Component({
  selector: 'app-todo-list',
  standalone: true,
  imports: [CommonModule, FormsModule, TodoItemComponent, FilterTodosPipe],
  templateUrl: './todo-list.component.html'
})
export class TodoListComponent {

  // Données reçues du parent (AppComponent)
  @Input() todos: Todo[] | null = [];
  @Input() allCompleted = false;

  // Événements émis vers le parent
  @Output() todoToggled      = new EventEmitter<string>();
  @Output() todoDeleted      = new EventEmitter<string>();
  @Output() todoTitleChanged = new EventEmitter<{ id: string; title: string }>();
  @Output() toggleAll        = new EventEmitter<void>();

  // Recherche locale dans la liste
  searchTerm = '';

  /**
   * TrackBy pour optimiser le rendu de *ngFor
   * Angular ne recrée pas les éléments non modifiés
   */
  trackByTodoId(index: number, todo: Todo): string {
    return todo.id;
  }

  onToggleAll(): void {
    this.toggleAll.emit();
  }
}
```

```html
<!-- src/app/components/todo-list/todo-list.component.html -->
<section class="todo-list-section">

  <!-- Barre d'outils de la liste -->
  <div class="list-toolbar" *ngIf="todos && todos.length > 0">

    <!-- Bouton "Tout compléter / Tout décompléter" -->
    <button
      class="toggle-all-btn"
      [class.all-completed]="allCompleted"
      (click)="onToggleAll()"
      [title]="allCompleted ? 'Tout décompléter' : 'Tout compléter'">
      {{ allCompleted ? '▼' : '▽' }}
    </button>

    <!-- Recherche dans la liste -->
    <input
      class="search-input"
      type="text"
      [(ngModel)]="searchTerm"
      placeholder="Rechercher dans les tâches..."
      [class.active]="searchTerm">

    <!-- Compteur de résultats de recherche -->
    <span class="search-count" *ngIf="searchTerm">
      {{ (todos | filterTodos:searchTerm).length }} résultat(s)
    </span>
  </div>

  <!-- Liste des tâches -->
  <ul class="todo-list" *ngIf="todos && todos.length > 0; else emptyState">
    <app-todo-item
      *ngFor="let todo of todos | filterTodos:searchTerm; trackBy: trackByTodoId"
      [todo]="todo"
      (toggled)="todoToggled.emit($event)"
      (deleted)="todoDeleted.emit($event)"
      (titleChanged)="todoTitleChanged.emit($event)">
    </app-todo-item>
  </ul>

  <!-- État vide -->
  <ng-template #emptyState>
    <div class="empty-state">
      <span class="empty-icon">📝</span>
      <p>Aucune tâche à afficher</p>
      <small>Ajoutez votre première tâche ci-dessus !</small>
    </div>
  </ng-template>

  <!-- Message si recherche sans résultat -->
  <div
    class="no-results"
    *ngIf="todos && todos.length > 0 && (todos | filterTodos:searchTerm).length === 0">
    Aucune tâche ne correspond à "{{ searchTerm }}"
  </div>
</section>
```

---

## Étape 8 — Composant TodoFooter (Filtres et statistiques)

```typescript
// src/app/components/todo-footer/todo-footer.component.ts
import { Component, Input, Output, EventEmitter } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FilterType } from '../../models/todo.model';

@Component({
  selector: 'app-todo-footer',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './todo-footer.component.html'
})
export class TodoFooterComponent {

  // Données reçues du parent
  @Input() activeCount   = 0;
  @Input() completedCount = 0;
  @Input() currentFilter: FilterType = 'all';

  // Événements émis vers le parent
  @Output() filterChanged   = new EventEmitter<FilterType>();
  @Output() clearCompleted  = new EventEmitter<void>();

  // Définition des filtres disponibles
  readonly filters: Array<{ value: FilterType; label: string; icon: string }> = [
    { value: 'all',       label: 'Toutes',    icon: '📋' },
    { value: 'active',    label: 'Actives',   icon: '⏳' },
    { value: 'completed', label: 'Terminées', icon: '✅' }
  ];

  get totalCount(): number {
    return this.activeCount + this.completedCount;
  }

  setFilter(filter: FilterType): void {
    this.filterChanged.emit(filter);
  }

  onClearCompleted(): void {
    if (this.completedCount > 0) {
      this.clearCompleted.emit();
    }
  }
}
```

```html
<!-- src/app/components/todo-footer/todo-footer.component.html -->
<footer class="todo-footer" *ngIf="totalCount > 0">

  <!-- Compteur de tâches restantes -->
  <span class="todo-count">
    <strong>{{ activeCount }}</strong>
    {{ activeCount === 1 ? 'tâche restante' : 'tâches restantes' }}
    <small>/ {{ totalCount }} au total</small>
  </span>

  <!-- Filtres de navigation -->
  <ul class="filters">
    <li *ngFor="let filter of filters">
      <button
        class="filter-btn"
        [class.active]="currentFilter === filter.value"
        (click)="setFilter(filter.value)">
        {{ filter.icon }} {{ filter.label }}
      </button>
    </li>
  </ul>

  <!-- Bouton "Vider les terminées" -->
  <button
    class="clear-completed"
    [class.has-completed]="completedCount > 0"
    [disabled]="completedCount === 0"
    (click)="onClearCompleted()">
    Vider terminées ({{ completedCount }})
  </button>
</footer>
```

---

## Étape 9 — Composant racine AppComponent

```typescript
// src/app/app.component.ts
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { TodoService } from './services/todo.service';
import { TodoHeaderComponent } from './components/todo-header/todo-header.component';
import { TodoListComponent } from './components/todo-list/todo-list.component';
import { TodoFooterComponent } from './components/todo-footer/todo-footer.component';
import { CreateTodoDto, FilterType } from './models/todo.model';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [
    CommonModule,
    TodoHeaderComponent,
    TodoListComponent,
    TodoFooterComponent
  ],
  template: `
    <div class="app-container">
      <!-- Header : ajout de tâches -->
      <app-todo-header
        (todoAdded)="onTodoAdded($event)">
      </app-todo-header>

      <!-- Liste principale : affichage et interactions -->
      <app-todo-list
        [todos]="todoService.filteredTodos$ | async"
        [allCompleted]="(todoService.allCompleted$ | async) ?? false"
        (todoToggled)="todoService.toggleTodo($event)"
        (todoDeleted)="todoService.deleteTodo($event)"
        (todoTitleChanged)="onTitleChanged($event)"
        (toggleAll)="todoService.toggleAll()">
      </app-todo-list>

      <!-- Footer : filtres et statistiques -->
      <app-todo-footer
        [activeCount]="(todoService.activeCount$ | async) ?? 0"
        [completedCount]="(todoService.completedCount$ | async) ?? 0"
        [currentFilter]="(todoService.currentFilter$ | async) ?? 'all'"
        (filterChanged)="todoService.setFilter($event)"
        (clearCompleted)="todoService.clearCompleted()">
      </app-todo-footer>

      <!-- Indicateur de sauvegarde -->
      <div class="save-indicator" [class.visible]="saveIndicatorVisible">
        ✓ Sauvegardé
      </div>
    </div>
  `,
  styleUrls: ['./app.component.scss']
})
export class AppComponent {

  saveIndicatorVisible = false;
  private saveTimer: any;

  constructor(public todoService: TodoService) {}

  onTodoAdded(dto: CreateTodoDto): void {
    this.todoService.addTodo(dto);
    this.showSaveIndicator();
  }

  onTitleChanged(event: { id: string; title: string }): void {
    this.todoService.updateTodoTitle(event.id, event.title);
    this.showSaveIndicator();
  }

  private showSaveIndicator(): void {
    this.saveIndicatorVisible = true;
    clearTimeout(this.saveTimer);
    this.saveTimer = setTimeout(() => {
      this.saveIndicatorVisible = false;
    }, 2000);
  }
}
```

---

## Étape 10 — Styles SCSS

```scss
// src/app/app.component.scss

// Variables
$primary-color: #3498db;
$success-color: #27ae60;
$danger-color: #e74c3c;
$text-color: #2c3e50;
$muted-color: #95a5a6;
$bg-color: #ecf0f1;
$card-bg: #ffffff;
$border-color: #dce1e7;

// Réinitialisation de base
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: $bg-color;
  min-height: 100vh;
  padding: 2rem 1rem;
}

.app-container {
  max-width: 680px;
  margin: 0 auto;

  // Header
  .todo-header {
    background: $card-bg;
    border-radius: 12px 12px 0 0;
    padding: 2rem;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);

    .title {
      font-size: 2.5rem;
      color: $primary-color;
      text-align: center;
      margin-bottom: 1.5rem;
      font-weight: 300;
    }

    .add-form {
      display: flex;
      gap: 0.5rem;

      .new-todo-input {
        flex: 1;
        padding: 0.75rem 1rem;
        border: 2px solid $border-color;
        border-radius: 8px;
        font-size: 1rem;
        transition: border-color 0.2s;

        &:focus {
          outline: none;
          border-color: $primary-color;
        }
      }

      .priority-select {
        padding: 0.75rem;
        border: 2px solid $border-color;
        border-radius: 8px;
        background: white;
        cursor: pointer;
      }

      .add-btn {
        padding: 0.75rem 1.5rem;
        background: $primary-color;
        color: white;
        border: none;
        border-radius: 8px;
        font-size: 1rem;
        cursor: pointer;
        transition: background 0.2s, transform 0.1s;

        &:hover:not(:disabled) { background: darken($primary-color, 10%); }
        &:active:not(:disabled) { transform: scale(0.98); }
        &:disabled { opacity: 0.5; cursor: not-allowed; }
      }
    }

    .hint {
      text-align: center;
      color: $muted-color;
      font-size: 0.85rem;
      margin-top: 0.5rem;
    }
  }

  // Liste des tâches
  .todo-list-section {
    background: $card-bg;
    box-shadow: 0 2px 10px rgba(0,0,0,0.05);

    .list-toolbar {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      padding: 0.75rem 1rem;
      border-bottom: 1px solid $border-color;

      .toggle-all-btn {
        background: none;
        border: none;
        font-size: 1.2rem;
        cursor: pointer;
        color: $muted-color;
        &.all-completed { color: $success-color; }
      }

      .search-input {
        flex: 1;
        padding: 0.5rem 0.75rem;
        border: 1px solid $border-color;
        border-radius: 20px;
        font-size: 0.9rem;
        transition: all 0.2s;

        &.active {
          border-color: $primary-color;
          box-shadow: 0 0 0 3px rgba($primary-color, 0.1);
        }
      }
    }

    .todo-list {
      list-style: none;
    }
  }

  // Item de tâche
  .todo-item {
    display: flex;
    align-items: center;
    padding: 1rem 1.5rem;
    border-bottom: 1px solid lighten($border-color, 5%);
    transition: background 0.15s;

    &:hover { background: lighten($bg-color, 5%); }
    &.completed .todo-title { text-decoration: line-through; color: $muted-color; }

    .view {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      width: 100%;
    }

    .priority-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .toggle {
      width: 20px;
      height: 20px;
      cursor: pointer;
    }

    .todo-title {
      flex: 1;
      font-size: 1rem;
      cursor: text;

      &:hover { color: $primary-color; }
    }

    .created-at {
      color: $muted-color;
      font-size: 0.8rem;
    }

    .destroy {
      background: none;
      border: none;
      color: $danger-color;
      cursor: pointer;
      font-size: 1.1rem;
      opacity: 0;
      transition: opacity 0.2s;
      padding: 0.25rem;
    }

    &:hover .destroy { opacity: 1; }

    .edit-mode {
      display: flex;
      gap: 0.5rem;
      width: 100%;

      .edit-input {
        flex: 1;
        padding: 0.5rem;
        border: 2px solid $primary-color;
        border-radius: 4px;
        font-size: 1rem;
      }

      .save-btn, .cancel-btn {
        padding: 0.5rem 0.75rem;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        font-size: 0.85rem;
      }
      .save-btn { background: $success-color; color: white; }
      .cancel-btn { background: $muted-color; color: white; }
    }
  }

  // Footer
  .todo-footer {
    background: $card-bg;
    border-radius: 0 0 12px 12px;
    padding: 1rem 1.5rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 0.75rem;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);
    border-top: 1px solid $border-color;

    .todo-count {
      color: $muted-color;
      font-size: 0.9rem;

      strong { color: $text-color; }
    }

    .filters {
      display: flex;
      list-style: none;
      gap: 0.25rem;

      .filter-btn {
        padding: 0.4rem 0.8rem;
        background: none;
        border: 1px solid transparent;
        border-radius: 6px;
        cursor: pointer;
        font-size: 0.85rem;
        color: $text-color;
        transition: all 0.2s;

        &:hover { border-color: $primary-color; }
        &.active {
          border-color: $primary-color;
          color: $primary-color;
          background: lighten($primary-color, 45%);
          font-weight: 600;
        }
      }
    }

    .clear-completed {
      background: none;
      border: 1px solid $border-color;
      border-radius: 6px;
      padding: 0.4rem 0.8rem;
      font-size: 0.85rem;
      color: $muted-color;
      cursor: pointer;
      transition: all 0.2s;

      &.has-completed {
        color: $danger-color;
        border-color: $danger-color;
        &:hover { background: lighten($danger-color, 40%); }
      }
      &:disabled { opacity: 0.4; cursor: not-allowed; }
    }
  }

  // Indicateur de sauvegarde
  .save-indicator {
    text-align: center;
    color: $success-color;
    font-size: 0.85rem;
    padding: 0.5rem;
    opacity: 0;
    transition: opacity 0.3s;

    &.visible { opacity: 1; }
  }
}
```

---

## Récapitulatif des concepts mis en pratique

| Concept Angular                    | Où dans le projet                                    |
|------------------------------------|------------------------------------------------------|
| `@Component` standalone            | Tous les composants                                  |
| Interpolation `{{ }}`              | Affichage du titre, compteurs, dates                 |
| Property Binding `[prop]`          | `[todo]`, `[disabled]`, `[checked]`, `[class.*]`     |
| Event Binding `(event)`            | `(click)`, `(keydown)`, `(change)`, `(blur)`         |
| Two-way Binding `[(ngModel)]`      | `TodoHeaderComponent`, champ de recherche            |
| `@Input()` / `@Output()`           | Communication parent ↔ enfant dans tous les composants|
| `EventEmitter`                     | `todoAdded`, `toggled`, `deleted`, `filterChanged`   |
| `*ngFor` avec `trackBy`            | `TodoListComponent`                                  |
| `*ngIf` avec `else`                | États vide, mode édition                             |
| `@ViewChild`                       | Focus automatique sur les inputs                     |
| Lifecycle hooks                    | `ngOnInit` (service init), `ngOnDestroy` (cleanup)   |
| Pipe personnalisé (`FilterTodos`)  | Recherche en temps réel dans la liste                |
| Pipe `async`                       | `filteredTodos$ \| async` dans `AppComponent`        |
| `BehaviorSubject`                  | État global dans `TodoService`                       |
| `combineLatest`                    | Calcul de `filteredTodos$`                           |
| `map`                              | Transformation des données dans les observables      |
| `@Injectable({ providedIn: 'root' })` | `TodoService` singleton                          |
| `localStorage`                     | Persistance des données entre sessions               |

## Pour aller plus loin

1. Ajouter des animations Angular (`@angular/animations`) sur l'ajout/suppression
2. Remplacer `localStorage` par un appel HTTP à une API Spring Boot
3. Ajouter un drag & drop pour réorganiser les tâches (CDK DragDrop)
4. Implémenter les tests unitaires avec Jest / Karma
5. Migrer vers NgRx pour la gestion d'état (préparation du Module 08)
