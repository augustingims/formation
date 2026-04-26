# Module 04 — Projet : Application Sécurisée de Gestion de Tâches

---

## Présentation du projet

Vous allez développer une **API REST sécurisée de gestion de tâches** (Task Manager) avec les fonctionnalités suivantes :

- Authentification JWT (register, login, refresh token)
- Deux rôles : `USER` et `ADMIN`
- Chaque utilisateur voit et gère uniquement ses propres tâches
- Les administrateurs ont accès à toutes les tâches et peuvent gérer les utilisateurs
- CRUD complet sur les tâches avec sécurité fine-grained

---

## Objectifs pédagogiques du projet

1. Mettre en pratique toute la configuration Spring Security vue en cours.
2. Implémenter le filtre JWT et le service JwtService dans un vrai projet.
3. Gérer les autorisations avec `@PreAuthorize`.
4. Comprendre la différence entre sécurité au niveau endpoint et au niveau méthode.
5. Manipuler le `SecurityContext` pour obtenir l'utilisateur connecté.

---

## Spécifications fonctionnelles

### Rôle USER

| Action | Endpoint | Description |
|--------|----------|-------------|
| S'inscrire | `POST /api/auth/register` | Créer un compte |
| Se connecter | `POST /api/auth/login` | Obtenir un token JWT |
| Voir son profil | `GET /api/users/me` | Profil de l'utilisateur connecté |
| Créer une tâche | `POST /api/tasks` | Créer une tâche (lui appartient) |
| Lister ses tâches | `GET /api/tasks` | Ses tâches uniquement |
| Voir une tâche | `GET /api/tasks/{id}` | Seulement si c'est sa tâche |
| Modifier une tâche | `PUT /api/tasks/{id}` | Seulement si c'est sa tâche |
| Supprimer une tâche | `DELETE /api/tasks/{id}` | Seulement si c'est sa tâche |
| Filtrer par statut | `GET /api/tasks?status=TODO` | Ses tâches filtrées |

### Rôle ADMIN

En plus de tout ce qu'un USER peut faire :

| Action | Endpoint | Description |
|--------|----------|-------------|
| Voir tous les utilisateurs | `GET /api/admin/users` | Liste complète |
| Voir un utilisateur | `GET /api/admin/users/{id}` | Détail d'un utilisateur |
| Changer le rôle | `PUT /api/admin/users/{id}/role` | Promouvoir/rétrograder |
| Désactiver un compte | `PUT /api/admin/users/{id}/disable` | Désactiver un compte |
| Voir toutes les tâches | `GET /api/admin/tasks` | Toutes les tâches |
| Supprimer n'importe quelle tâche | `DELETE /api/admin/tasks/{id}` | Suppression administrative |

---

## Architecture du projet

```
task-manager/
├── src/
│   └── main/
│       ├── java/com/formation/taskmanager/
│       │   ├── TaskManagerApplication.java
│       │   ├── config/
│       │   │   └── SecurityConfig.java
│       │   ├── controller/
│       │   │   ├── AuthController.java
│       │   │   ├── TaskController.java
│       │   │   ├── UserController.java
│       │   │   └── AdminController.java
│       │   ├── dto/
│       │   │   ├── auth/
│       │   │   │   ├── AuthRequest.java
│       │   │   │   ├── RegisterRequest.java
│       │   │   │   └── AuthResponse.java
│       │   │   ├── task/
│       │   │   │   ├── TaskCreateRequest.java
│       │   │   │   ├── TaskUpdateRequest.java
│       │   │   │   └── TaskResponse.java
│       │   │   └── user/
│       │   │       └── UserResponse.java
│       │   ├── exception/
│       │   │   ├── GlobalExceptionHandler.java
│       │   │   ├── ResourceNotFoundException.java
│       │   │   └── UnauthorizedAccessException.java
│       │   ├── filter/
│       │   │   └── JwtAuthenticationFilter.java
│       │   ├── handler/
│       │   │   ├── JwtAuthenticationEntryPoint.java
│       │   │   └── CustomAccessDeniedHandler.java
│       │   ├── model/
│       │   │   ├── User.java
│       │   │   ├── Role.java
│       │   │   ├── Task.java
│       │   │   └── TaskStatus.java
│       │   ├── repository/
│       │   │   ├── UserRepository.java
│       │   │   └── TaskRepository.java
│       │   └── service/
│       │       ├── AuthService.java
│       │       ├── JwtService.java
│       │       ├── TaskService.java
│       │       └── CustomUserDetailsService.java
│       └── resources/
│           ├── application.yml
│           └── data.sql (données de test)
└── pom.xml
```

---

## Configuration Maven (pom.xml)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.formation</groupId>
    <artifactId>task-manager</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>task-manager</name>
    <description>Application de gestion de tâches sécurisée avec Spring Security</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Security -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>

        <!-- Spring Data JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- Validation -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <!-- H2 Database (pour les tests et le développement) -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- PostgreSQL (pour la production) -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- JWT Libraries -->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>0.11.5</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>0.11.5</version>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>0.11.5</version>
            <scope>runtime</scope>
        </dependency>

        <!-- Lombok -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- Tests -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

---

## Configuration application.yml

```yaml
# src/main/resources/application.yml
spring:
  datasource:
    url: jdbc:h2:mem:taskdb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=false
    driver-class-name: org.h2.Driver
    username: sa
    password: ""

  h2:
    console:
      enabled: true
      path: /h2-console

  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        format_sql: true
    database-platform: org.hibernate.dialect.H2Dialect

application:
  security:
    jwt:
      # Clé de 256 bits en Base64 (générer avec : openssl rand -base64 32)
      secret-key: 404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
      expiration: 86400000       # 24 heures
      refresh-token:
        expiration: 604800000    # 7 jours

server:
  port: 8080

logging:
  level:
    com.formation: DEBUG
    org.springframework.security: DEBUG
```

---

## Modèles de données

### Entité User

```java
package com.formation.taskmanager.model;

import jakarta.persistence.*;
import lombok.*;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.time.LocalDateTime;
import java.util.Collection;
import java.util.List;

@Entity
@Table(name = "users")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class User implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String firstName;

    @Column(nullable = false)
    private String lastName;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    @Builder.Default
    private Role role = Role.USER;

    @Column(nullable = false)
    @Builder.Default
    private boolean enabled = true;

    @Column(nullable = false, updatable = false)
    @Builder.Default
    private LocalDateTime createdAt = LocalDateTime.now();

    // Relation One-to-Many : un utilisateur a plusieurs tâches
    // mappedBy = "owner" signifie que la colonne de FK est dans Task.owner
    // cascade = ALL : les opérations (persist, remove...) se propagent aux tâches
    // orphanRemoval = true : supprime les tâches si l'utilisateur est supprimé
    @OneToMany(mappedBy = "owner", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Task> tasks;

    // ── UserDetails ──────────────────────────────────────────────────────────

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
    }

    @Override
    public String getUsername() {
        return email;
    }

    @Override
    public boolean isAccountNonExpired() { return true; }

    @Override
    public boolean isAccountNonLocked() { return true; }

    @Override
    public boolean isCredentialsNonExpired() { return true; }

    @Override
    public boolean isEnabled() { return enabled; }
}
```

### Entité Task

```java
package com.formation.taskmanager.model;

import jakarta.persistence.*;
import lombok.*;

import java.time.LocalDate;
import java.time.LocalDateTime;

/**
 * Entité représentant une tâche dans l'application.
 * Chaque tâche appartient à un utilisateur (le propriétaire).
 */
@Entity
@Table(name = "tasks")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Task {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    @Column(length = 2000)
    private String description;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    @Builder.Default
    private TaskStatus status = TaskStatus.TODO;

    // Priorité de la tâche (1 = basse, 2 = moyenne, 3 = haute)
    @Builder.Default
    private int priority = 1;

    // Date d'échéance
    private LocalDate dueDate;

    @Column(nullable = false, updatable = false)
    @Builder.Default
    private LocalDateTime createdAt = LocalDateTime.now();

    private LocalDateTime updatedAt;

    // Relation Many-to-One : plusieurs tâches appartiennent à un utilisateur
    // @JoinColumn : définit la colonne de clé étrangère dans la table tasks
    // fetch = LAZY : l'utilisateur n'est chargé que si on accède à owner
    // (évite les requêtes N+1)
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User owner;

    // Met à jour la date de modification avant chaque UPDATE
    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }
}
```

### Enum TaskStatus

```java
package com.formation.taskmanager.model;

public enum TaskStatus {
    TODO,        // À faire
    IN_PROGRESS, // En cours
    DONE,        // Terminé
    CANCELLED    // Annulé
}
```

### Enum Role

```java
package com.formation.taskmanager.model;

public enum Role {
    USER,
    ADMIN
}
```

---

## DTOs

### TaskCreateRequest

```java
package com.formation.taskmanager.dto.task;

import com.formation.taskmanager.model.TaskStatus;
import jakarta.validation.constraints.*;
import lombok.*;

import java.time.LocalDate;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class TaskCreateRequest {

    @NotBlank(message = "Le titre est obligatoire")
    @Size(min = 3, max = 100, message = "Le titre doit contenir entre 3 et 100 caractères")
    private String title;

    @Size(max = 2000, message = "La description ne peut pas dépasser 2000 caractères")
    private String description;

    @Min(value = 1, message = "La priorité doit être au moins 1")
    @Max(value = 3, message = "La priorité ne peut pas dépasser 3")
    private int priority;

    @Future(message = "La date d'échéance doit être dans le futur")
    private LocalDate dueDate;
}
```

### TaskUpdateRequest

```java
package com.formation.taskmanager.dto.task;

import com.formation.taskmanager.model.TaskStatus;
import jakarta.validation.constraints.*;
import lombok.*;

import java.time.LocalDate;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class TaskUpdateRequest {

    @Size(min = 3, max = 100, message = "Le titre doit contenir entre 3 et 100 caractères")
    private String title;

    @Size(max = 2000, message = "La description ne peut pas dépasser 2000 caractères")
    private String description;

    private TaskStatus status;

    @Min(1) @Max(3)
    private Integer priority;

    private LocalDate dueDate;
}
```

### TaskResponse

```java
package com.formation.taskmanager.dto.task;

import com.formation.taskmanager.model.TaskStatus;
import lombok.*;

import java.time.LocalDate;
import java.time.LocalDateTime;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class TaskResponse {
    private Long id;
    private String title;
    private String description;
    private TaskStatus status;
    private int priority;
    private LocalDate dueDate;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    private String ownerEmail; // Email du propriétaire
}
```

---

## Repositories

### TaskRepository

```java
package com.formation.taskmanager.repository;

import com.formation.taskmanager.model.Task;
import com.formation.taskmanager.model.TaskStatus;
import com.formation.taskmanager.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface TaskRepository extends JpaRepository<Task, Long> {

    // Trouve toutes les tâches d'un utilisateur
    List<Task> findByOwner(User owner);

    // Trouve les tâches d'un utilisateur filtrées par statut
    List<Task> findByOwnerAndStatus(User owner, TaskStatus status);

    // Trouve les tâches d'un utilisateur triées par priorité décroissante
    List<Task> findByOwnerOrderByPriorityDesc(User owner);

    // Trouve une tâche par id et propriétaire (pour vérifier l'appartenance)
    Optional<Task> findByIdAndOwner(Long id, User owner);

    // Requête JPQL personnalisée pour compter les tâches par statut
    @Query("SELECT COUNT(t) FROM Task t WHERE t.owner = :owner AND t.status = :status")
    long countByOwnerAndStatus(User owner, TaskStatus status);
}
```

---

## Services

### TaskService — Cœur de la logique métier

```java
package com.formation.taskmanager.service;

import com.formation.taskmanager.dto.task.TaskCreateRequest;
import com.formation.taskmanager.dto.task.TaskResponse;
import com.formation.taskmanager.dto.task.TaskUpdateRequest;
import com.formation.taskmanager.exception.ResourceNotFoundException;
import com.formation.taskmanager.exception.UnauthorizedAccessException;
import com.formation.taskmanager.model.Task;
import com.formation.taskmanager.model.TaskStatus;
import com.formation.taskmanager.model.User;
import com.formation.taskmanager.repository.TaskRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional // Toutes les méthodes s'exécutent dans une transaction par défaut
public class TaskService {

    private final TaskRepository taskRepository;

    /**
     * Crée une nouvelle tâche pour l'utilisateur connecté.
     *
     * @param request les données de la tâche à créer
     * @return la tâche créée sous forme de DTO
     */
    public TaskResponse createTask(TaskCreateRequest request) {
        // Récupérer l'utilisateur connecté depuis le SecurityContext
        User currentUser = getCurrentUser();

        log.info("Création d'une tâche '{}' pour l'utilisateur {}", request.getTitle(), currentUser.getEmail());

        // Construire l'entité Task
        Task task = Task.builder()
                .title(request.getTitle())
                .description(request.getDescription())
                .priority(request.getPriority())
                .dueDate(request.getDueDate())
                .status(TaskStatus.TODO)
                .owner(currentUser) // Assigner l'utilisateur connecté comme propriétaire
                .build();

        Task savedTask = taskRepository.save(task);
        log.debug("Tâche créée avec l'ID : {}", savedTask.getId());

        return mapToResponse(savedTask);
    }

    /**
     * Retourne toutes les tâches de l'utilisateur connecté.
     * Si un statut est fourni, filtre les résultats.
     *
     * @param status filtre optionnel par statut
     * @return la liste des tâches
     */
    @Transactional(readOnly = true) // Optimisation : transaction en lecture seule
    public List<TaskResponse> getMyTasks(TaskStatus status) {
        User currentUser = getCurrentUser();

        List<Task> tasks;
        if (status != null) {
            tasks = taskRepository.findByOwnerAndStatus(currentUser, status);
        } else {
            tasks = taskRepository.findByOwner(currentUser);
        }

        log.debug("Récupération de {} tâches pour {}", tasks.size(), currentUser.getEmail());

        return tasks.stream()
                .map(this::mapToResponse)
                .collect(Collectors.toList());
    }

    /**
     * Retourne une tâche par son ID.
     * Vérifie que la tâche appartient bien à l'utilisateur connecté.
     *
     * @param taskId l'identifiant de la tâche
     * @return la tâche si elle appartient à l'utilisateur
     * @throws ResourceNotFoundException si la tâche n'existe pas
     * @throws UnauthorizedAccessException si la tâche appartient à quelqu'un d'autre
     */
    @Transactional(readOnly = true)
    public TaskResponse getTaskById(Long taskId) {
        User currentUser = getCurrentUser();

        Task task = taskRepository.findById(taskId)
                .orElseThrow(() -> new ResourceNotFoundException("Tâche non trouvée avec l'ID : " + taskId));

        // Vérification d'autorisation : l'utilisateur peut-il accéder à cette tâche ?
        if (!task.getOwner().getId().equals(currentUser.getId())) {
            log.warn("Tentative d'accès non autorisée à la tâche {} par {}", taskId, currentUser.getEmail());
            throw new UnauthorizedAccessException("Vous n'avez pas accès à cette tâche");
        }

        return mapToResponse(task);
    }

    /**
     * Met à jour une tâche.
     * Seuls les champs non-null dans la requête sont modifiés (mise à jour partielle).
     *
     * @param taskId  l'identifiant de la tâche
     * @param request les nouvelles données
     * @return la tâche mise à jour
     */
    public TaskResponse updateTask(Long taskId, TaskUpdateRequest request) {
        User currentUser = getCurrentUser();

        // Récupérer la tâche et vérifier l'appartenance
        Task task = taskRepository.findByIdAndOwner(taskId, currentUser)
                .orElseThrow(() -> new ResourceNotFoundException(
                        "Tâche non trouvée avec l'ID : " + taskId + " pour l'utilisateur connecté"
                ));

        // Mise à jour partielle (null-safe)
        if (request.getTitle() != null) {
            task.setTitle(request.getTitle());
        }
        if (request.getDescription() != null) {
            task.setDescription(request.getDescription());
        }
        if (request.getStatus() != null) {
            task.setStatus(request.getStatus());
        }
        if (request.getPriority() != null) {
            task.setPriority(request.getPriority());
        }
        if (request.getDueDate() != null) {
            task.setDueDate(request.getDueDate());
        }

        Task updatedTask = taskRepository.save(task);
        log.info("Tâche {} mise à jour par {}", taskId, currentUser.getEmail());

        return mapToResponse(updatedTask);
    }

    /**
     * Supprime une tâche.
     * L'utilisateur ne peut supprimer que ses propres tâches.
     *
     * @param taskId l'identifiant de la tâche à supprimer
     */
    public void deleteTask(Long taskId) {
        User currentUser = getCurrentUser();

        Task task = taskRepository.findByIdAndOwner(taskId, currentUser)
                .orElseThrow(() -> new ResourceNotFoundException(
                        "Tâche non trouvée ou accès non autorisé"
                ));

        taskRepository.delete(task);
        log.info("Tâche {} supprimée par {}", taskId, currentUser.getEmail());
    }

    /**
     * Retourne toutes les tâches (réservé aux admins).
     * Appelé uniquement si l'utilisateur a le rôle ADMIN (vérifié par @PreAuthorize).
     */
    @Transactional(readOnly = true)
    public List<TaskResponse> getAllTasks() {
        return taskRepository.findAll().stream()
                .map(this::mapToResponse)
                .collect(Collectors.toList());
    }

    // =========================================================
    //  MÉTHODES UTILITAIRES PRIVÉES
    // =========================================================

    /**
     * Récupère l'utilisateur connecté depuis le SecurityContext.
     * Le cast est sûr car notre JwtAuthenticationFilter place toujours
     * un objet User (qui implémente UserDetails) dans l'Authentication.
     *
     * @return l'utilisateur connecté
     */
    private User getCurrentUser() {
        return (User) SecurityContextHolder
                .getContext()
                .getAuthentication()
                .getPrincipal();
    }

    /**
     * Convertit une entité Task en DTO TaskResponse.
     * Évite d'exposer l'entité JPA directement dans les réponses API.
     *
     * @param task l'entité à convertir
     * @return le DTO
     */
    private TaskResponse mapToResponse(Task task) {
        return TaskResponse.builder()
                .id(task.getId())
                .title(task.getTitle())
                .description(task.getDescription())
                .status(task.getStatus())
                .priority(task.getPriority())
                .dueDate(task.getDueDate())
                .createdAt(task.getCreatedAt())
                .updatedAt(task.getUpdatedAt())
                .ownerEmail(task.getOwner().getEmail())
                .build();
    }
}
```

---

## Controllers

### TaskController

```java
package com.formation.taskmanager.controller;

import com.formation.taskmanager.dto.task.TaskCreateRequest;
import com.formation.taskmanager.dto.task.TaskResponse;
import com.formation.taskmanager.dto.task.TaskUpdateRequest;
import com.formation.taskmanager.model.TaskStatus;
import com.formation.taskmanager.service.TaskService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/tasks")
@RequiredArgsConstructor
public class TaskController {

    private final TaskService taskService;

    @PostMapping
    public ResponseEntity<TaskResponse> createTask(
            @RequestBody @Valid TaskCreateRequest request
    ) {
        TaskResponse task = taskService.createTask(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(task);
    }

    @GetMapping
    public ResponseEntity<List<TaskResponse>> getMyTasks(
            // Paramètre de requête optionnel pour filtrer par statut
            // Exemple : GET /api/tasks?status=TODO
            @RequestParam(required = false) TaskStatus status
    ) {
        return ResponseEntity.ok(taskService.getMyTasks(status));
    }

    @GetMapping("/{id}")
    public ResponseEntity<TaskResponse> getTaskById(@PathVariable Long id) {
        return ResponseEntity.ok(taskService.getTaskById(id));
    }

    @PutMapping("/{id}")
    public ResponseEntity<TaskResponse> updateTask(
            @PathVariable Long id,
            @RequestBody @Valid TaskUpdateRequest request
    ) {
        return ResponseEntity.ok(taskService.updateTask(id, request));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteTask(@PathVariable Long id) {
        taskService.deleteTask(id);
        return ResponseEntity.noContent().build();
    }
}
```

### AdminController

```java
package com.formation.taskmanager.controller;

import com.formation.taskmanager.dto.task.TaskResponse;
import com.formation.taskmanager.model.Role;
import com.formation.taskmanager.model.User;
import com.formation.taskmanager.repository.TaskRepository;
import com.formation.taskmanager.repository.UserRepository;
import com.formation.taskmanager.service.TaskService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/admin")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMIN')") // Toute cette classe est réservée aux admins
public class AdminController {

    private final UserRepository userRepository;
    private final TaskService taskService;
    private final TaskRepository taskRepository;

    // ── Gestion des utilisateurs ─────────────────────────────────────────────

    @GetMapping("/users")
    public ResponseEntity<List<User>> getAllUsers() {
        return ResponseEntity.ok(userRepository.findAll());
    }

    @GetMapping("/users/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        return userRepository.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @PutMapping("/users/{id}/role")
    public ResponseEntity<User> changeUserRole(
            @PathVariable Long id,
            @RequestParam Role role
    ) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Utilisateur non trouvé"));
        user.setRole(role);
        userRepository.save(user);
        return ResponseEntity.ok(user);
    }

    @PutMapping("/users/{id}/disable")
    public ResponseEntity<Void> disableUser(@PathVariable Long id) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Utilisateur non trouvé"));
        user.setEnabled(false);
        userRepository.save(user);
        return ResponseEntity.noContent().build();
    }

    // ── Gestion de toutes les tâches ──────────────────────────────────────────

    @GetMapping("/tasks")
    public ResponseEntity<List<TaskResponse>> getAllTasks() {
        return ResponseEntity.ok(taskService.getAllTasks());
    }

    @DeleteMapping("/tasks/{id}")
    public ResponseEntity<Void> deleteAnyTask(@PathVariable Long id) {
        taskRepository.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## Gestion des exceptions

### Exceptions métier

```java
// ResourceNotFoundException.java
package com.formation.taskmanager.exception;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

```java
// UnauthorizedAccessException.java
package com.formation.taskmanager.exception;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.FORBIDDEN)
public class UnauthorizedAccessException extends RuntimeException {
    public UnauthorizedAccessException(String message) {
        super(message);
    }
}
```

### GlobalExceptionHandler

```java
package com.formation.taskmanager.exception;

import jakarta.servlet.http.HttpServletRequest;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    // Format de réponse d'erreur standard
    private record ErrorResponse(
            LocalDateTime timestamp,
            int status,
            String error,
            String message,
            String path
    ) {}

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request
    ) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse(
                        LocalDateTime.now(),
                        404,
                        "Not Found",
                        ex.getMessage(),
                        request.getRequestURI()
                ));
    }

    @ExceptionHandler(UnauthorizedAccessException.class)
    public ResponseEntity<ErrorResponse> handleUnauthorizedAccess(
            UnauthorizedAccessException ex,
            HttpServletRequest request
    ) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
                .body(new ErrorResponse(
                        LocalDateTime.now(),
                        403,
                        "Forbidden",
                        ex.getMessage(),
                        request.getRequestURI()
                ));
    }

    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ErrorResponse> handleBadCredentials(
            BadCredentialsException ex,
            HttpServletRequest request
    ) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body(new ErrorResponse(
                        LocalDateTime.now(),
                        401,
                        "Unauthorized",
                        "Email ou mot de passe incorrect",
                        request.getRequestURI()
                ));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidationErrors(
            MethodArgumentNotValidException ex,
            HttpServletRequest request
    ) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach(error -> {
            String fieldName = ((FieldError) error).getField();
            String errorMessage = error.getDefaultMessage();
            errors.put(fieldName, errorMessage);
        });

        Map<String, Object> response = new HashMap<>();
        response.put("timestamp", LocalDateTime.now());
        response.put("status", 400);
        response.put("error", "Validation Failed");
        response.put("errors", errors);
        response.put("path", request.getRequestURI());

        return ResponseEntity.badRequest().body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(
            Exception ex,
            HttpServletRequest request
    ) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(new ErrorResponse(
                        LocalDateTime.now(),
                        500,
                        "Internal Server Error",
                        "Une erreur inattendue s'est produite",
                        request.getRequestURI()
                ));
    }
}
```

---

## Données de test (data.sql)

```sql
-- src/main/resources/data.sql
-- Mot de passe pour tous les utilisateurs : "password123"
-- Hash BCrypt de "password123" avec strength=10

INSERT INTO users (first_name, last_name, email, password, role, enabled, created_at)
VALUES
    ('Alice', 'Martin', 'alice@example.com',
     '$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.',
     'USER', true, NOW()),
    ('Bob', 'Dupont', 'bob@example.com',
     '$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.',
     'USER', true, NOW()),
    ('Admin', 'System', 'admin@example.com',
     '$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.',
     'ADMIN', true, NOW());

INSERT INTO tasks (title, description, status, priority, due_date, created_at, user_id)
VALUES
    ('Apprendre Spring Security', 'Lire le cours et faire les exercices', 'IN_PROGRESS', 3, '2024-12-31', NOW(), 1),
    ('Implémenter le projet', 'Développer le Task Manager complet', 'TODO', 3, '2024-12-25', NOW(), 1),
    ('Réviser JWT', 'Comprendre la structure d''un JWT', 'DONE', 2, NULL, NOW(), 1),
    ('Setup Angular', 'Créer le projet Angular et configurer le routing', 'TODO', 2, '2024-12-20', NOW(), 2),
    ('Créer le service HTTP', 'Service Angular pour appeler l''API', 'TODO', 1, NULL, NOW(), 2);
```

---

## Tests de l'API avec curl

### 1. S'inscrire

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Jean",
    "lastName": "Dupont",
    "email": "jean@example.com",
    "password": "password123"
  }'
```

**Réponse attendue :**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 2. Se connecter

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice@example.com",
    "password": "password123"
  }'
```

### 3. Créer une tâche (authentifié)

```bash
# Remplacer TOKEN par le access_token reçu à l'étape 2
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "title": "Ma première tâche",
    "description": "Description détaillée",
    "priority": 2,
    "dueDate": "2024-12-31"
  }'
```

### 4. Lister ses tâches

```bash
curl -X GET http://localhost:8080/api/tasks \
  -H "Authorization: Bearer TOKEN"

# Avec filtre par statut
curl -X GET "http://localhost:8080/api/tasks?status=TODO" \
  -H "Authorization: Bearer TOKEN"
```

### 5. Accès admin (avec un compte non-admin → doit retourner 403)

```bash
curl -X GET http://localhost:8080/api/admin/users \
  -H "Authorization: Bearer TOKEN_USER"
# Réponse attendue : 403 Forbidden
```

---

## Barème d'évaluation

| Critère | Points |
|---------|--------|
| Configuration Spring Security correcte (SecurityFilterChain) | 20 pts |
| JwtService complet (generate, validate, extract) | 20 pts |
| JwtAuthenticationFilter fonctionnel | 20 pts |
| Endpoints d'auth (register/login) | 10 pts |
| CRUD tâches avec sécurité propriétaire | 15 pts |
| Endpoints admin avec @PreAuthorize | 10 pts |
| Gestion des erreurs (401, 403, 404) | 5 pts |
| **Total** | **100 pts** |

---

## Critères de réussite

Le projet est considéré réussi si :

1. Un utilisateur peut s'inscrire et recevoir un token JWT.
2. Un utilisateur ne peut pas accéder aux tâches d'un autre utilisateur (renvoie 403 ou 404).
3. Un utilisateur non-admin ne peut pas accéder aux endpoints `/api/admin/**` (renvoie 403).
4. Un token invalide ou expiré renvoie 401.
5. La validation des inputs fonctionne (renvoie 400 avec les erreurs).

---

*Bonne chance ! Ce projet consolide tous les concepts de Spring Security. Prenez le temps de comprendre chaque ligne de code plutôt que de copier-coller.*
