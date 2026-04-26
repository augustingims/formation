# Module 11 — Projet : Simulation d'un workflow Gitflow

## Contexte du projet

Vous faites partie d'une équipe de 3 développeurs travaillant sur **TaskManager Pro**, une application fullstack composée d'un backend Spring Boot et d'un frontend Angular. Le projet utilise le modèle Gitflow et GitLab pour la collaboration.

**Stack technique :**
- Backend : Spring Boot 3.x + Java 17 + PostgreSQL
- Frontend : Angular 17 + TypeScript
- Versioning : Git + Gitflow
- Plateforme : GitLab avec CI/CD

---

## Objectifs du projet

- Mettre en place un dépôt Git structuré selon Gitflow
- Créer et gérer des branches `feature`, `release`, `hotfix`
- Simuler une revue de code via Merge Requests GitLab
- Résoudre des conflits de merge
- Configurer un pipeline `.gitlab-ci.yml` de base
- Appliquer les Conventional Commits

---

## Partie 1 : Initialisation du dépôt Gitflow

### Étape 1.1 — Créer et initialiser le projet

```bash
# Créer le répertoire de travail
mkdir taskmanager-pro
cd taskmanager-pro

# Initialiser Git
git init

# Configurer l'identité (si pas déjà global)
git config user.name "Votre Nom"
git config user.email "votre.email@example.com"

# Créer la structure du projet
mkdir -p backend/src/main/java/com/taskmanager
mkdir -p backend/src/test/java/com/taskmanager
mkdir -p frontend/src/app
```

### Étape 1.2 — Premier commit sur main

```bash
# Créer le fichier README
cat > README.md << 'EOF'
# TaskManager Pro

Application fullstack de gestion de tâches.

## Stack
- Backend: Spring Boot 3.x + Java 17
- Frontend: Angular 17
- Base de données: PostgreSQL

## Structure
- `/backend` : Application Spring Boot
- `/frontend` : Application Angular
EOF

# Créer le .gitignore
cat > .gitignore << 'EOF'
# Java / Maven
backend/target/
*.class
*.jar

# Angular / Node
frontend/node_modules/
frontend/dist/
frontend/.angular/

# IDE
.idea/
.vscode/
*.iml

# Secrets
.env
application-local.properties
EOF

# Premier commit
git add .
git commit -m "chore: initialisation du projet TaskManager Pro"

# Créer le remote (remplacer par votre URL GitLab)
git remote add origin https://gitlab.com/votre-groupe/taskmanager-pro.git
git push -u origin main
```

### Étape 1.3 — Créer la branche develop

```bash
# Créer develop depuis main
git switch -c develop
git push -u origin develop

# Vérifier la structure des branches
git branch -a
```

---

## Partie 2 : Développement d'une feature — Backend

### Étape 2.1 — Créer la branche feature

```bash
# S'assurer d'être sur develop
git switch develop
git pull origin develop

# Créer la feature branch
git switch -c feature/TASK-001-api-taches
```

### Étape 2.2 — Implémenter le backend

**Créer l'entité Task :**

```bash
mkdir -p backend/src/main/java/com/taskmanager/entity
cat > backend/src/main/java/com/taskmanager/entity/Task.java << 'EOF'
package com.taskmanager.entity;

import jakarta.persistence.*;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import java.time.LocalDateTime;

@Entity
@Table(name = "tasks")
public class Task {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank(message = "Le titre est obligatoire")
    @Size(max = 100, message = "Le titre ne peut pas dépasser 100 caractères")
    @Column(nullable = false)
    private String title;

    @Size(max = 500)
    private String description;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TaskStatus status = TaskStatus.TODO;

    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }

    // Getters et Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }
    public TaskStatus getStatus() { return status; }
    public void setStatus(TaskStatus status) { this.status = status; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }
}
EOF
```

**Créer l'enum TaskStatus :**

```bash
cat > backend/src/main/java/com/taskmanager/entity/TaskStatus.java << 'EOF'
package com.taskmanager.entity;

public enum TaskStatus {
    TODO,
    IN_PROGRESS,
    DONE,
    CANCELLED
}
EOF
```

**Créer le Repository :**

```bash
mkdir -p backend/src/main/java/com/taskmanager/repository
cat > backend/src/main/java/com/taskmanager/repository/TaskRepository.java << 'EOF'
package com.taskmanager.repository;

import com.taskmanager.entity.Task;
import com.taskmanager.entity.TaskStatus;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public interface TaskRepository extends JpaRepository<Task, Long> {
    List<Task> findByStatus(TaskStatus status);
    List<Task> findByTitleContainingIgnoreCase(String keyword);
}
EOF
```

**Créer le Service :**

```bash
mkdir -p backend/src/main/java/com/taskmanager/service
cat > backend/src/main/java/com/taskmanager/service/TaskService.java << 'EOF'
package com.taskmanager.service;

import com.taskmanager.entity.Task;
import com.taskmanager.entity.TaskStatus;
import com.taskmanager.repository.TaskRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;
import java.util.Optional;

@Service
@Transactional
public class TaskService {

    private final TaskRepository taskRepository;

    public TaskService(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }

    public List<Task> findAll() {
        return taskRepository.findAll();
    }

    public Optional<Task> findById(Long id) {
        return taskRepository.findById(id);
    }

    public Task save(Task task) {
        return taskRepository.save(task);
    }

    public Task update(Long id, Task taskDetails) {
        Task task = taskRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Tâche introuvable: " + id));
        task.setTitle(taskDetails.getTitle());
        task.setDescription(taskDetails.getDescription());
        task.setStatus(taskDetails.getStatus());
        return taskRepository.save(task);
    }

    public void delete(Long id) {
        taskRepository.deleteById(id);
    }

    public List<Task> findByStatus(TaskStatus status) {
        return taskRepository.findByStatus(status);
    }
}
EOF
```

### Étape 2.3 — Commits atomiques

```bash
# Commit 1 : entité
git add backend/src/main/java/com/taskmanager/entity/
git commit -m "feat(task): ajouter l'entité Task avec son enum TaskStatus"

# Commit 2 : repository
git add backend/src/main/java/com/taskmanager/repository/
git commit -m "feat(task): ajouter TaskRepository avec méthodes de recherche"

# Commit 3 : service
git add backend/src/main/java/com/taskmanager/service/
git commit -m "feat(task): implémenter TaskService avec opérations CRUD"
```

### Étape 2.4 — Mettre à jour depuis develop

```bash
# Récupérer les dernières modifications de develop
git fetch origin
git rebase origin/develop

# En cas de conflit lors du rebase
# git status  →  voir les fichiers en conflit
# Résoudre manuellement
# git add fichier-resolu.java
# git rebase --continue
```

### Étape 2.5 — Pousser et créer la Merge Request

```bash
# Pousser la branche
git push -u origin feature/TASK-001-api-taches
```

**Sur GitLab :**
1. Aller dans Merge Requests > New Merge Request
2. Source branch : `feature/TASK-001-api-taches`
3. Target branch : `develop`
4. Titre : `feat(task): implémenter l'API REST des tâches`
5. Description :

```markdown
## Résumé des changements

Cette MR implémente l'API REST complète pour la gestion des tâches.

### Changements
- Entité `Task` avec validation des données
- Enum `TaskStatus` (TODO, IN_PROGRESS, DONE, CANCELLED)
- `TaskRepository` avec Spring Data JPA
- `TaskService` avec opérations CRUD complètes

### Tests effectués
- [ ] Tests unitaires TaskService passants
- [ ] Tests d'intégration avec H2

### Closes
Closes #1

### Checklist
- [x] Code conforme aux conventions du projet
- [x] Tests ajoutés
- [x] Documentation mise à jour
```

---

## Partie 3 : Feature parallèle — Frontend (simulation conflit)

### Étape 3.1 — Deuxième développeur, nouvelle feature

```bash
# Revenir sur develop (depuis une nouvelle session)
git switch develop
git pull origin develop

# Créer la deuxième feature
git switch -c feature/TASK-002-composant-liste-taches
```

### Étape 3.2 — Modifier le même fichier (simulation conflit)

Les deux développeurs modifient `README.md` :

**Développeur 1 (dans feature/TASK-001) :**
```bash
# Ajouter dans README.md
echo "
## API Endpoints
- GET /api/tasks
- POST /api/tasks
- PUT /api/tasks/{id}
- DELETE /api/tasks/{id}" >> README.md
git add README.md
git commit -m "docs: ajouter la documentation des endpoints API"
```

**Développeur 2 (dans feature/TASK-002) :**
```bash
# Modifier différemment README.md
echo "
## Frontend
Application Angular disponible sur http://localhost:4200
Composants disponibles:
- TaskListComponent
- TaskFormComponent" >> README.md
git add README.md
git commit -m "docs: documenter les composants Angular"
```

### Étape 3.3 — Résolution du conflit

```bash
# feature/TASK-001 est mergée en premier dans develop
# Maintenant feature/TASK-002 doit se rebaser

git switch feature/TASK-002-composant-liste-taches
git fetch origin
git rebase origin/develop

# CONFLIT dans README.md !
git status
# both modified: README.md
```

Ouvrir `README.md` et résoudre :
```
<<<<<<< HEAD (develop après merge de TASK-001)
## API Endpoints
- GET /api/tasks
- POST /api/tasks
- PUT /api/tasks/{id}
- DELETE /api/tasks/{id}
=======
## Frontend
Application Angular disponible sur http://localhost:4200
Composants disponibles:
- TaskListComponent
- TaskFormComponent
>>>>>>> feature/TASK-002
```

**Résolution — garder les deux sections :**
```markdown
## API Endpoints
- GET /api/tasks
- POST /api/tasks
- PUT /api/tasks/{id}
- DELETE /api/tasks/{id}

## Frontend
Application Angular disponible sur http://localhost:4200
Composants disponibles :
- TaskListComponent
- TaskFormComponent
```

```bash
git add README.md
git rebase --continue
git push --force-with-lease origin feature/TASK-002-composant-liste-taches
```

---

## Partie 4 : Préparer une Release

### Étape 4.1 — Créer la branche release

```bash
# Toutes les features du sprint sont mergées dans develop
git switch develop
git pull origin develop

# Créer la release
git switch -c release/1.0.0
```

### Étape 4.2 — Bumper les versions

```bash
# Mettre à jour pom.xml (backend)
# Changer: <version>0.0.1-SNAPSHOT</version>
# En:      <version>1.0.0</version>

# Mettre à jour package.json (frontend)
# Changer: "version": "0.0.1"
# En:      "version": "1.0.0"

git add backend/pom.xml frontend/package.json
git commit -m "chore: bump version to 1.0.0"
```

### Étape 4.3 — Corrections sur la release

```bash
# Correction d'un bug mineur découvert en QA
git commit -m "fix(task): corriger la validation du titre vide"

# Mise à jour CHANGELOG
cat > CHANGELOG.md << 'EOF'
# Changelog

## [1.0.0] - 2025-01-15

### Features
- feat(task): implémenter l'API REST des tâches (TASK-001)
- feat(task): ajouter le composant liste des tâches (TASK-002)

### Bug Fixes
- fix(task): corriger la validation du titre vide

### Breaking Changes
- Aucun
EOF

git add CHANGELOG.md
git commit -m "docs: ajouter le CHANGELOG pour la v1.0.0"
```

### Étape 4.4 — Merger et tagger

```bash
# Merger dans main
git switch main
git merge --no-ff release/1.0.0 -m "Merge branch 'release/1.0.0' into main"
git tag -a v1.0.0 -m "Release version 1.0.0 - Première version stable

Fonctionnalités:
- API REST de gestion des tâches
- Interface Angular de liste des tâches"

# Merger dans develop
git switch develop
git merge --no-ff release/1.0.0 -m "Merge branch 'release/1.0.0' into develop"

# Supprimer la branche release
git branch -d release/1.0.0

# Pousser tout
git push origin main develop --tags
git push origin --delete release/1.0.0
```

---

## Partie 5 : Hotfix — Bug critique en production

### Étape 5.1 — Simuler un bug de sécurité

```bash
# Bug signalé : les tâches d'autres utilisateurs sont visibles
git switch main
git switch -c hotfix/TASK-SEC-001-isolation-taches
```

### Étape 5.2 — Corriger le bug

```bash
# Simuler la correction
cat >> backend/src/main/java/com/taskmanager/service/TaskService.java << 'EOF'

    // Correction sécurité: filtrer par utilisateur courant
    public List<Task> findAllForCurrentUser(String username) {
        // TODO: implémentation réelle avec Spring Security
        return taskRepository.findAll();
    }
EOF

git add backend/src/main/java/com/taskmanager/service/TaskService.java
git commit -m "fix(security): corriger l'isolation des tâches par utilisateur

Les tâches d'un utilisateur étaient visibles par tous les autres utilisateurs
connectés. Cette correction ajoute un filtre par l'utilisateur courant.

Fixes #15
SECURITY"
```

### Étape 5.3 — Déployer le hotfix

```bash
# Merger dans main
git switch main
git merge --no-ff hotfix/TASK-SEC-001-isolation-taches
git tag -a v1.0.1 -m "Hotfix v1.0.1 - Correction sécurité isolation des tâches"

# Merger dans develop
git switch develop
git merge --no-ff hotfix/TASK-SEC-001-isolation-taches

# Nettoyage
git branch -d hotfix/TASK-SEC-001-isolation-taches
git push origin main develop --tags
```

---

## Partie 6 : Pipeline CI/CD GitLab basique

### Étape 6.1 — Créer le `.gitlab-ci.yml`

```bash
git switch develop
cat > .gitlab-ci.yml << 'EOF'
image: ubuntu:22.04

stages:
  - validate
  - test
  - build

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"

cache:
  key: "$CI_COMMIT_REF_SLUG"
  paths:
    - .m2/repository
    - frontend/node_modules/

# Validation des conventions de commit
validate-commits:
  stage: validate
  image: node:20-alpine
  script:
    - npm install -g @commitlint/cli @commitlint/config-conventional
    - |
      if [ "$CI_PIPELINE_SOURCE" = "merge_request_event" ]; then
        npx commitlint --from $CI_MERGE_REQUEST_DIFF_BASE_SHA --to HEAD
      fi
  allow_failure: true

# Tests Backend
test-backend:
  stage: test
  image: maven:3.9-eclipse-temurin-17
  script:
    - cd backend
    - mvn test --no-transfer-progress
  artifacts:
    reports:
      junit: backend/target/surefire-reports/TEST-*.xml
    when: always

# Build Backend
build-backend:
  stage: build
  image: maven:3.9-eclipse-temurin-17
  script:
    - cd backend
    - mvn package -DskipTests --no-transfer-progress
  artifacts:
    paths:
      - backend/target/*.jar
    expire_in: 1 day
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_TAG
EOF

git add .gitlab-ci.yml
git commit -m "ci: ajouter le pipeline GitLab CI de base"
git push origin develop
```

---

## Partie 7 : Exercices pratiques

### Exercice 1 — Git Bisect

Un bug a été introduit entre la v1.0.0 et HEAD. Utilisez `git bisect` pour le trouver :

```bash
# Démarrer bisect
git bisect start
git bisect bad HEAD
git bisect good v1.0.0

# Git va vous positionner sur un commit intermédiaire
# Testez et marquez comme good/bad
# Répétez jusqu'à trouver le commit fautif

git bisect reset  # Terminer
```

### Exercice 2 — Récupération de commits perdus

```bash
# Simuler une perte de commit
git switch develop
echo "code important" > important.java
git add important.java
git commit -m "feat: code très important"

# "Accident" : reset hard
git reset --hard HEAD~1

# Récupérer avec reflog
git reflog
# Trouver le SHA du commit perdu
git checkout SHA_PERDU
git switch -c recovery/code-important
```

### Exercice 3 — Squash avant Merge Request

Vous avez une feature avec des commits WIP peu propres :

```bash
git log --oneline feature/TASK-003
# a1b2c3 wip
# d4e5f6 fix typo
# g7h8i9 wip again
# j0k1l2 feat: début implémentation

# Squash en un seul commit propre
git rebase -i HEAD~4
# Modifier pour : pick le premier, fixup les autres
# Résultat : 1 commit propre "feat(task): implémenter la fonctionnalité X"
```

### Exercice 4 — Cherry-pick d'un bugfix

Un bug est corrigé sur `develop` mais doit aussi être appliqué sur `release/1.0.0` :

```bash
# Trouver le SHA du commit de correction sur develop
git log develop --oneline | grep "fix:"
# Exemple: a1b2c3d fix(task): corriger le bug X

# Appliquer sur la release
git switch release/1.0.0
git cherry-pick a1b2c3d
git push origin release/1.0.0
```

---

## Critères d'évaluation

| Critère | Points |
|---------|--------|
| Branches Gitflow correctement créées et nommées | 20 |
| Commits respectant Conventional Commits | 20 |
| Résolution correcte du conflit de merge | 15 |
| Merge Request bien documentée (description, checklist) | 15 |
| Release créée, versionnée et taguée correctement | 15 |
| Hotfix appliqué sur main ET develop | 10 |
| Pipeline `.gitlab-ci.yml` fonctionnel | 5 |
| **Total** | **100** |

---

## Ressources

- Documentation Git : https://git-scm.com/doc
- Conventional Commits : https://www.conventionalcommits.org
- Gitflow original : https://nvie.com/posts/a-successful-git-branching-model/
- GitLab CI/CD : https://docs.gitlab.com/ee/ci/
