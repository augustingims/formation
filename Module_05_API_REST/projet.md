# Module 05 — Projet : Plateforme de Gestion de Projets

---

## Présentation du projet

Vous allez développer une **API REST complète pour une plateforme de gestion de projets** similaire à Jira ou Trello. Ce projet met en pratique tous les concepts du Module 05 :

- API REST respectant tous les principes REST
- Documentation Swagger/OpenAPI complète
- Validation sur tous les DTOs avec Jakarta Validation
- Contraintes personnalisées
- MapStruct pour tous les mappings
- GlobalExceptionHandler avec réponses JSON standardisées
- Logging professionnel avec Logback et MDC

---

## Objectifs pédagogiques du projet

1. Concevoir une API REST avec des relations entre ressources (sous-ressources).
2. Documenter chaque endpoint avec OpenAPI (tags, opérations, réponses, sécurité).
3. Mapper des objets complexes avec MapStruct (objets imbriqués, listes, @AfterMapping).
4. Appliquer des validations avancées incluant des contraintes personnalisées.
5. Centraliser la gestion des erreurs avec un `@RestControllerAdvice` complet.
6. Mettre en place un logging structuré avec MDC.

---

## Domaine métier

### Entités principales

```
User (Utilisateur)
 ├── id, firstName, lastName, email, password, role
 ├── Peut être CHEF_PROJET, DEVELOPPEUR, ou ADMIN
 └── Participe à des projets

Project (Projet)
 ├── id, name, description, status, startDate, endDate
 ├── Appartient à un chef de projet (owner)
 ├── A plusieurs membres (membres de l'équipe)
 └── Contient des tâches

Task (Tâche)
 ├── id, title, description, status, priority, dueDate
 ├── Appartient à un projet
 ├── Assignée à un utilisateur
 └── A des commentaires

Comment (Commentaire)
 ├── id, content, createdAt, updatedAt
 ├── Appartient à une tâche
 └── Écrit par un utilisateur
```

---

## Spécifications fonctionnelles

### Règles métier

1. Un projet est créé par un chef de projet ou admin.
2. Seul le créateur du projet ou un admin peut modifier/supprimer un projet.
3. N'importe quel membre du projet peut créer des tâches dans ce projet.
4. Une tâche peut être assignée à n'importe quel membre du projet.
5. N'importe quel membre du projet peut commenter une tâche.
6. Un utilisateur ne peut modifier que ses propres commentaires.

### API des ressources

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| `POST` | `/api/auth/register` | S'inscrire | Public |
| `POST` | `/api/auth/login` | Se connecter | Public |
| `GET` | `/api/v1/users/me` | Profil personnel | Authentifié |
| `GET` | `/api/v1/projects` | Mes projets | Authentifié |
| `POST` | `/api/v1/projects` | Créer un projet | CHEF_PROJET, ADMIN |
| `GET` | `/api/v1/projects/{id}` | Détail d'un projet | Membre du projet |
| `PUT` | `/api/v1/projects/{id}` | Modifier un projet | Créateur, ADMIN |
| `DELETE` | `/api/v1/projects/{id}` | Supprimer un projet | Créateur, ADMIN |
| `POST` | `/api/v1/projects/{id}/members` | Ajouter un membre | Créateur, ADMIN |
| `DELETE` | `/api/v1/projects/{id}/members/{userId}` | Retirer un membre | Créateur, ADMIN |
| `GET` | `/api/v1/projects/{id}/tasks` | Tâches d'un projet | Membre |
| `POST` | `/api/v1/projects/{id}/tasks` | Créer une tâche | Membre |
| `GET` | `/api/v1/tasks/{id}` | Détail d'une tâche | Membre du projet |
| `PUT` | `/api/v1/tasks/{id}` | Modifier une tâche | Membre assigné, Créateur, ADMIN |
| `PATCH` | `/api/v1/tasks/{id}/status` | Changer le statut | Membre assigné |
| `DELETE` | `/api/v1/tasks/{id}` | Supprimer une tâche | Créateur projet, ADMIN |
| `GET` | `/api/v1/tasks/{id}/comments` | Commentaires d'une tâche | Membre |
| `POST` | `/api/v1/tasks/{id}/comments` | Ajouter un commentaire | Membre |
| `PUT` | `/api/v1/tasks/{id}/comments/{commentId}` | Modifier commentaire | Auteur |
| `DELETE` | `/api/v1/tasks/{id}/comments/{commentId}` | Supprimer commentaire | Auteur, ADMIN |
| `GET` | `/api/v1/admin/users` | Tous les utilisateurs | ADMIN |
| `GET` | `/api/v1/admin/projects` | Tous les projets | ADMIN |

---

## Architecture du projet

```
project-manager/
├── src/
│   └── main/
│       ├── java/com/formation/projectmanager/
│       │   ├── ProjectManagerApplication.java
│       │   ├── config/
│       │   │   ├── SecurityConfig.java
│       │   │   └── OpenApiConfig.java
│       │   ├── controller/
│       │   │   ├── AuthController.java
│       │   │   ├── ProjectController.java
│       │   │   ├── TaskController.java
│       │   │   ├── CommentController.java
│       │   │   ├── UserController.java
│       │   │   └── AdminController.java
│       │   ├── dto/
│       │   │   ├── project/
│       │   │   │   ├── ProjectCreateRequest.java
│       │   │   │   ├── ProjectUpdateRequest.java
│       │   │   │   └── ProjectResponse.java
│       │   │   ├── task/
│       │   │   │   ├── TaskCreateRequest.java
│       │   │   │   ├── TaskUpdateRequest.java
│       │   │   │   ├── TaskStatusUpdateRequest.java
│       │   │   │   └── TaskResponse.java
│       │   │   ├── comment/
│       │   │   │   ├── CommentCreateRequest.java
│       │   │   │   ├── CommentUpdateRequest.java
│       │   │   │   └── CommentResponse.java
│       │   │   └── user/
│       │   │       └── UserResponse.java
│       │   ├── exception/
│       │   │   ├── GlobalExceptionHandler.java
│       │   │   ├── ResourceNotFoundException.java
│       │   │   ├── DuplicateResourceException.java
│       │   │   └── BusinessRuleException.java
│       │   ├── filter/
│       │   │   ├── JwtAuthenticationFilter.java
│       │   │   └── MdcLoggingFilter.java
│       │   ├── mapper/
│       │   │   ├── ProjectMapper.java
│       │   │   ├── TaskMapper.java
│       │   │   ├── CommentMapper.java
│       │   │   └── UserMapper.java
│       │   ├── model/
│       │   │   ├── User.java
│       │   │   ├── Role.java
│       │   │   ├── Project.java
│       │   │   ├── ProjectStatus.java
│       │   │   ├── Task.java
│       │   │   ├── TaskStatus.java
│       │   │   ├── TaskPriority.java
│       │   │   └── Comment.java
│       │   ├── repository/
│       │   │   ├── UserRepository.java
│       │   │   ├── ProjectRepository.java
│       │   │   ├── TaskRepository.java
│       │   │   └── CommentRepository.java
│       │   ├── service/
│       │   │   ├── AuthService.java
│       │   │   ├── JwtService.java
│       │   │   ├── UserDetailsServiceImpl.java
│       │   │   ├── ProjectService.java
│       │   │   ├── TaskService.java
│       │   │   └── CommentService.java
│       │   └── validation/
│       │       ├── UniqueEmail.java
│       │       ├── UniqueEmailValidator.java
│       │       ├── ValidProjectDates.java
│       │       └── ValidProjectDatesValidator.java
│       └── resources/
│           ├── application.yml
│           ├── application-dev.yml
│           ├── application-prod.yml
│           ├── logback-spring.xml
│           └── data.sql
└── pom.xml
```

---

## Modèles de données complets

### Entité Project

```java
package com.formation.projectmanager.model;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "projects")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Project {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String name;

    @Column(length = 5000)
    private String description;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    @Builder.Default
    private ProjectStatus status = ProjectStatus.PLANIFIE;

    @Column(nullable = false)
    private LocalDate startDate;

    private LocalDate endDate;

    // Créateur/propriétaire du projet
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "owner_id", nullable = false)
    private User owner;

    // Membres de l'équipe projet
    // @ManyToMany : relation plusieurs-à-plusieurs
    // Un utilisateur peut être membre de plusieurs projets
    // Un projet peut avoir plusieurs membres
    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(
            name = "project_members",                         // Table de jointure
            joinColumns = @JoinColumn(name = "project_id"),  // FK vers Project
            inverseJoinColumns = @JoinColumn(name = "user_id") // FK vers User
    )
    @Builder.Default
    private List<User> members = new ArrayList<>();

    // Tâches du projet
    @OneToMany(mappedBy = "project", cascade = CascadeType.ALL, orphanRemoval = true)
    @Builder.Default
    private List<Task> tasks = new ArrayList<>();

    @CreationTimestamp
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    private LocalDateTime updatedAt;

    // Méthodes de commodité pour gérer la relation bidirectionnelle
    public void addMember(User user) {
        members.add(user);
    }

    public void removeMember(User user) {
        members.remove(user);
    }

    public boolean hasMember(User user) {
        return owner.getId().equals(user.getId()) ||
               members.stream().anyMatch(m -> m.getId().equals(user.getId()));
    }
}
```

### Entité Task

```java
package com.formation.projectmanager.model;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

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

    @Column(nullable = false, length = 200)
    private String title;

    @Column(length = 5000)
    private String description;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    @Builder.Default
    private TaskStatus status = TaskStatus.A_FAIRE;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    @Builder.Default
    private TaskPriority priority = TaskPriority.MOYENNE;

    private LocalDate dueDate;

    // Estimé en heures
    private Integer estimatedHours;

    // Projet auquel appartient cette tâche
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "project_id", nullable = false)
    private Project project;

    // Utilisateur assigné à cette tâche (peut être null)
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "assignee_id")
    private User assignee;

    // Créateur de la tâche
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "creator_id", nullable = false)
    private User creator;

    @OneToMany(mappedBy = "task", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("createdAt DESC")
    @Builder.Default
    private List<Comment> comments = new ArrayList<>();

    @CreationTimestamp
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    private LocalDateTime updatedAt;
}
```

### Entité Comment

```java
package com.formation.projectmanager.model;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDateTime;

@Entity
@Table(name = "comments")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Comment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 10000)
    private String content;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "task_id", nullable = false)
    private Task task;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "author_id", nullable = false)
    private User author;

    @CreationTimestamp
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    private LocalDateTime updatedAt;
}
```

### Enums

```java
// ProjectStatus.java
public enum ProjectStatus {
    PLANIFIE,      // Projet planifié mais pas encore démarré
    EN_COURS,      // Projet en cours de développement
    EN_PAUSE,      // Projet temporairement suspendu
    TERMINE,       // Projet terminé avec succès
    ANNULE         // Projet annulé
}

// TaskStatus.java
public enum TaskStatus {
    A_FAIRE,       // Tâche créée mais pas commencée
    EN_COURS,      // Développeur travaille dessus
    EN_REVUE,      // Code review en cours
    TESTE,         // Tests en cours
    TERMINEE,      // Tâche terminée
    BLOQUEE        // Tâche bloquée (dépendance, problème)
}

// TaskPriority.java
public enum TaskPriority {
    CRITIQUE,  // Bloque tout, à traiter immédiatement
    HAUTE,     // Urgente
    MOYENNE,   // Normale
    BASSE      // Peut attendre
}

// Role.java
public enum Role {
    DEVELOPPEUR,
    CHEF_PROJET,
    ADMIN
}
```

---

## DTOs complets

### ProjectCreateRequest avec validation avancée

```java
package com.formation.projectmanager.dto.project;

import com.formation.projectmanager.validation.ValidProjectDates;
import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.*;
import lombok.*;

import java.time.LocalDate;

/**
 * DTO pour la création d'un projet.
 *
 * @ValidProjectDates : contrainte personnalisée au niveau de la classe
 *                      Vérifie que endDate > startDate.
 */
@ValidProjectDates // Contrainte personnalisée cross-field
@Schema(name = "ProjectCreateRequest", description = "Données pour créer un nouveau projet")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ProjectCreateRequest {

    @Schema(description = "Nom du projet", example = "Refonte portail client", minLength = 3, maxLength = 200)
    @NotBlank(message = "Le nom du projet est obligatoire")
    @Size(min = 3, max = 200, message = "Le nom doit contenir entre 3 et 200 caractères")
    private String name;

    @Schema(description = "Description détaillée du projet")
    @Size(max = 5000, message = "La description ne peut pas dépasser 5000 caractères")
    private String description;

    @Schema(description = "Date de début du projet", example = "2024-01-15")
    @NotNull(message = "La date de début est obligatoire")
    @FutureOrPresent(message = "La date de début doit être aujourd'hui ou dans le futur")
    private LocalDate startDate;

    @Schema(description = "Date de fin prévue (doit être après la date de début)")
    @Future(message = "La date de fin doit être dans le futur")
    private LocalDate endDate;
}
```

### ProjectResponse

```java
package com.formation.projectmanager.dto.project;

import com.formation.projectmanager.model.ProjectStatus;
import io.swagger.v3.oas.annotations.media.Schema;
import lombok.*;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;

@Schema(name = "ProjectResponse", description = "Données d'un projet retournées par l'API")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ProjectResponse {

    @Schema(description = "Identifiant unique du projet", example = "1")
    private Long id;

    private String name;
    private String description;
    private ProjectStatus status;
    private LocalDate startDate;
    private LocalDate endDate;

    @Schema(description = "Nombre de tâches dans le projet")
    private int taskCount;

    @Schema(description = "Nombre de tâches terminées")
    private int completedTaskCount;

    @Schema(description = "Propriétaire/créateur du projet")
    private UserSummary owner;

    @Schema(description = "Liste des membres de l'équipe")
    private List<UserSummary> members;

    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    // DTO imbriqué pour éviter les infos sensibles de l'utilisateur
    @Data
    @Builder
    @NoArgsConstructor
    @AllArgsConstructor
    public static class UserSummary {
        private Long id;
        private String firstName;
        private String lastName;
        private String email;
        private String role;
    }
}
```

### TaskCreateRequest

```java
package com.formation.projectmanager.dto.task;

import com.formation.projectmanager.model.TaskPriority;
import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.*;
import lombok.*;

import java.time.LocalDate;

@Schema(name = "TaskCreateRequest")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class TaskCreateRequest {

    @NotBlank(message = "Le titre de la tâche est obligatoire")
    @Size(min = 3, max = 200)
    private String title;

    @Size(max = 5000)
    private String description;

    private TaskPriority priority;

    @Future(message = "La date d'échéance doit être dans le futur")
    private LocalDate dueDate;

    @Min(value = 1, message = "L'estimation doit être d'au moins 1 heure")
    @Max(value = 1000, message = "L'estimation ne peut pas dépasser 1000 heures")
    private Integer estimatedHours;

    // ID de l'utilisateur assigné (optionnel à la création)
    private Long assigneeId;
}
```

### TaskStatusUpdateRequest

```java
package com.formation.projectmanager.dto.task;

import com.formation.projectmanager.model.TaskStatus;
import jakarta.validation.constraints.NotNull;
import lombok.*;

/**
 * DTO minimal pour une mise à jour PATCH du statut uniquement.
 * Utilisé avec PATCH /tasks/{id}/status
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
public class TaskStatusUpdateRequest {

    @NotNull(message = "Le nouveau statut est obligatoire")
    private TaskStatus status;
}
```

### CommentCreateRequest

```java
package com.formation.projectmanager.dto.comment;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.*;

@Schema(name = "CommentCreateRequest")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class CommentCreateRequest {

    @NotBlank(message = "Le contenu du commentaire est obligatoire")
    @Size(min = 1, max = 10000, message = "Le commentaire ne peut pas dépasser 10000 caractères")
    private String content;
}
```

---

## Contraintes personnalisées

### Contrainte @ValidProjectDates (cross-field)

Cette contrainte vérifie que la date de fin est après la date de début. Elle s'applique au niveau de la **classe** (pas d'un seul champ), car elle a besoin de deux champs en même temps.

```java
// ValidProjectDates.java
package com.formation.projectmanager.validation;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;

@Documented
@Constraint(validatedBy = ValidProjectDatesValidator.class)
@Target({ElementType.TYPE})             // S'applique à la classe entière
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidProjectDates {

    String message() default "La date de fin doit être postérieure à la date de début";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
// ValidProjectDatesValidator.java
package com.formation.projectmanager.validation;

import com.formation.projectmanager.dto.project.ProjectCreateRequest;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

/**
 * Valide que endDate > startDate dans ProjectCreateRequest.
 * Appliquée au niveau de la classe entière (Type-level validation).
 */
public class ValidProjectDatesValidator
        implements ConstraintValidator<ValidProjectDates, ProjectCreateRequest> {

    @Override
    public boolean isValid(ProjectCreateRequest request, ConstraintValidatorContext context) {
        // Si l'une des dates est null, les contraintes @NotNull/@Future géreront cela
        if (request.getStartDate() == null || request.getEndDate() == null) {
            return true;
        }

        boolean isValid = request.getEndDate().isAfter(request.getStartDate());

        if (!isValid) {
            // Personnaliser le message et l'associer au champ endDate
            context.disableDefaultConstraintViolation();
            context.buildConstraintViolationWithTemplate(
                    "La date de fin (" + request.getEndDate() +
                    ") doit être après la date de début (" + request.getStartDate() + ")"
            )
            .addPropertyNode("endDate")  // Associer l'erreur au champ endDate
            .addConstraintViolation();
        }

        return isValid;
    }
}
```

---

## Repositories avec requêtes personnalisées

### ProjectRepository

```java
package com.formation.projectmanager.repository;

import com.formation.projectmanager.model.Project;
import com.formation.projectmanager.model.ProjectStatus;
import com.formation.projectmanager.model.User;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface ProjectRepository extends JpaRepository<Project, Long> {

    // Projets dont l'utilisateur est le créateur
    List<Project> findByOwner(User owner);

    // Projets dont l'utilisateur est membre
    @Query("SELECT p FROM Project p JOIN p.members m WHERE m = :user")
    List<Project> findByMember(@Param("user") User user);

    // Tous les projets de l'utilisateur (créateur OU membre)
    @Query("SELECT DISTINCT p FROM Project p LEFT JOIN p.members m " +
           "WHERE p.owner = :user OR m = :user")
    List<Project> findAllProjectsForUser(@Param("user") User user);

    // Projets par statut avec pagination
    Page<Project> findByStatus(ProjectStatus status, Pageable pageable);

    // Recherche par nom (insensible à la casse)
    List<Project> findByNameContainingIgnoreCase(String name);

    // Vérifier qu'un utilisateur est membre ou propriétaire d'un projet
    @Query("SELECT COUNT(p) > 0 FROM Project p LEFT JOIN p.members m " +
           "WHERE p.id = :projectId AND (p.owner.id = :userId OR m.id = :userId)")
    boolean isUserMemberOrOwner(@Param("projectId") Long projectId, @Param("userId") Long userId);
}
```

### TaskRepository

```java
package com.formation.projectmanager.repository;

import com.formation.projectmanager.model.*;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.time.LocalDate;
import java.util.List;

@Repository
public interface TaskRepository extends JpaRepository<Task, Long> {

    List<Task> findByProject(Project project);

    List<Task> findByProjectAndStatus(Project project, TaskStatus status);

    List<Task> findByAssignee(User assignee);

    // Tâches d'un projet avec pagination et tri
    Page<Task> findByProject(Project project, Pageable pageable);

    // Tâches en retard (dueDate passée et pas terminées)
    @Query("SELECT t FROM Task t WHERE t.dueDate < :today " +
           "AND t.status NOT IN ('TERMINEE', 'ANNULEE')")
    List<Task> findOverdueTasks(@Param("today") LocalDate today);

    // Statistiques : nombre de tâches par statut pour un projet
    @Query("SELECT t.status, COUNT(t) FROM Task t WHERE t.project = :project GROUP BY t.status")
    List<Object[]> countByStatusForProject(@Param("project") Project project);

    // Tâches d'un projet filtrées par priorité
    List<Task> findByProjectAndPriorityOrderByDueDateAsc(Project project, TaskPriority priority);
}
```

---

## Mappers MapStruct complets

### ProjectMapper

```java
package com.formation.projectmanager.mapper;

import com.formation.projectmanager.dto.project.ProjectCreateRequest;
import com.formation.projectmanager.dto.project.ProjectResponse;
import com.formation.projectmanager.model.Project;
import com.formation.projectmanager.model.User;
import org.mapstruct.*;

import java.util.List;

@Mapper(
        componentModel = "spring",
        uses = {UserMapper.class},  // Utilise UserMapper pour mapper les membres
        unmappedTargetPolicy = ReportingPolicy.WARN
)
public interface ProjectMapper {

    /**
     * Mappe une entité Project vers ProjectResponse.
     * Les champs complexes (taskCount, completedTaskCount) sont calculés dans @AfterMapping.
     */
    @Mapping(target = "taskCount", ignore = true)           // Calculé dans @AfterMapping
    @Mapping(target = "completedTaskCount", ignore = true)  // Calculé dans @AfterMapping
    @Mapping(source = "owner", target = "owner")            // UserMapper.toUserSummary() sera appelé
    @Mapping(source = "members", target = "members")
    ProjectResponse toDto(Project project);

    /**
     * Calcule les statistiques des tâches après le mapping de base.
     */
    @AfterMapping
    default void calculateTaskStats(Project project, @MappingTarget ProjectResponse dto) {
        if (project.getTasks() != null) {
            dto.setTaskCount(project.getTasks().size());
            long completedCount = project.getTasks().stream()
                    .filter(t -> t.getStatus().name().equals("TERMINEE"))
                    .count();
            dto.setCompletedTaskCount((int) completedCount);
        }
    }

    /**
     * Mappe un DTO de création vers une entité.
     * Ignore les champs gérés par la couche service.
     */
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "owner", ignore = true)           // Assigné dans le service
    @Mapping(target = "members", ignore = true)         // Vide par défaut
    @Mapping(target = "tasks", ignore = true)           // Vide par défaut
    @Mapping(target = "status", ignore = true)          // PLANIFIE par défaut
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    Project toEntity(ProjectCreateRequest request);

    List<ProjectResponse> toDtoList(List<Project> projects);

    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "owner", ignore = true)
    @Mapping(target = "members", ignore = true)
    @Mapping(target = "tasks", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    void updateProjectFromRequest(ProjectUpdateRequest request, @MappingTarget Project project);
}
```

### TaskMapper

```java
package com.formation.projectmanager.mapper;

import com.formation.projectmanager.dto.task.TaskCreateRequest;
import com.formation.projectmanager.dto.task.TaskResponse;
import com.formation.projectmanager.dto.task.TaskUpdateRequest;
import com.formation.projectmanager.model.Task;
import org.mapstruct.*;

import java.util.List;

@Mapper(componentModel = "spring", uses = {UserMapper.class})
public interface TaskMapper {

    @Mapping(source = "project.id", target = "projectId")
    @Mapping(source = "project.name", target = "projectName")
    @Mapping(source = "assignee", target = "assignee")          // UserMapper appelé
    @Mapping(source = "creator", target = "creator")
    @Mapping(source = "comments", target = "commentCount",
             expression = "java(task.getComments() != null ? task.getComments().size() : 0)")
    TaskResponse toDto(Task task);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "project", ignore = true)     // Assigné dans le service
    @Mapping(target = "assignee", ignore = true)    // Assigné dans le service (via assigneeId)
    @Mapping(target = "creator", ignore = true)     // Utilisateur connecté
    @Mapping(target = "comments", ignore = true)
    @Mapping(target = "status", ignore = true)      // A_FAIRE par défaut
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    Task toEntity(TaskCreateRequest request);

    List<TaskResponse> toDtoList(List<Task> tasks);

    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "project", ignore = true)
    @Mapping(target = "creator", ignore = true)
    @Mapping(target = "comments", ignore = true)
    @Mapping(target = "assignee", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    void updateTaskFromRequest(TaskUpdateRequest request, @MappingTarget Task task);
}
```

### UserMapper

```java
package com.formation.projectmanager.mapper;

import com.formation.projectmanager.dto.project.ProjectResponse;
import com.formation.projectmanager.model.User;
import org.mapstruct.Mapper;
import org.mapstruct.Mapping;

@Mapper(componentModel = "spring")
public interface UserMapper {

    /**
     * Mappe un User vers le UserSummary imbriqué dans ProjectResponse.
     * Converti la valeur de l'enum Role en String.
     */
    @Mapping(target = "role", expression = "java(user.getRole().name())")
    ProjectResponse.UserSummary toUserSummary(User user);
}
```

---

## Service ProjectService complet

```java
package com.formation.projectmanager.service;

import com.formation.projectmanager.dto.project.ProjectCreateRequest;
import com.formation.projectmanager.dto.project.ProjectResponse;
import com.formation.projectmanager.dto.project.ProjectUpdateRequest;
import com.formation.projectmanager.exception.BusinessRuleException;
import com.formation.projectmanager.exception.ResourceNotFoundException;
import com.formation.projectmanager.mapper.ProjectMapper;
import com.formation.projectmanager.model.Project;
import com.formation.projectmanager.model.ProjectStatus;
import com.formation.projectmanager.model.User;
import com.formation.projectmanager.repository.ProjectRepository;
import com.formation.projectmanager.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class ProjectService {

    private final ProjectRepository projectRepository;
    private final UserRepository userRepository;
    private final ProjectMapper projectMapper;

    public ProjectResponse createProject(ProjectCreateRequest request) {
        User currentUser = getCurrentUser();
        log.info("Création d'un nouveau projet '{}' par {}", request.getName(), currentUser.getEmail());

        Project project = projectMapper.toEntity(request);
        project.setOwner(currentUser);

        Project saved = projectRepository.save(project);
        log.debug("Projet créé avec ID : {}", saved.getId());

        return projectMapper.toDto(saved);
    }

    @Transactional(readOnly = true)
    public List<ProjectResponse> getMyProjects() {
        User currentUser = getCurrentUser();
        List<Project> projects = projectRepository.findAllProjectsForUser(currentUser);
        log.debug("Récupération de {} projets pour {}", projects.size(), currentUser.getEmail());
        return projectMapper.toDtoList(projects);
    }

    @Transactional(readOnly = true)
    public ProjectResponse getProjectById(Long id) {
        User currentUser = getCurrentUser();
        Project project = findProjectOrThrow(id);

        // Vérifier que l'utilisateur a accès au projet
        if (!project.hasMember(currentUser) && !isAdmin(currentUser)) {
            throw new BusinessRuleException("Vous n'êtes pas membre de ce projet");
        }

        return projectMapper.toDto(project);
    }

    public ProjectResponse updateProject(Long id, ProjectUpdateRequest request) {
        User currentUser = getCurrentUser();
        Project project = findProjectOrThrow(id);

        // Seul le propriétaire ou un admin peut modifier le projet
        if (!project.getOwner().getId().equals(currentUser.getId()) && !isAdmin(currentUser)) {
            throw new BusinessRuleException("Seul le créateur du projet peut le modifier");
        }

        projectMapper.updateProjectFromRequest(request, project);
        Project updated = projectRepository.save(project);

        log.info("Projet {} mis à jour par {}", id, currentUser.getEmail());
        return projectMapper.toDto(updated);
    }

    public void deleteProject(Long id) {
        User currentUser = getCurrentUser();
        Project project = findProjectOrThrow(id);

        if (!project.getOwner().getId().equals(currentUser.getId()) && !isAdmin(currentUser)) {
            throw new BusinessRuleException("Seul le créateur du projet peut le supprimer");
        }

        // Vérifier qu'il n'y a pas de tâches en cours avant suppression
        long activeTasks = project.getTasks().stream()
                .filter(t -> t.getStatus() == com.formation.projectmanager.model.TaskStatus.EN_COURS)
                .count();

        if (activeTasks > 0) {
            throw new BusinessRuleException(
                "Impossible de supprimer : " + activeTasks + " tâche(s) en cours dans ce projet"
            );
        }

        projectRepository.delete(project);
        log.info("Projet {} supprimé par {}", id, currentUser.getEmail());
    }

    public ProjectResponse addMember(Long projectId, Long userId) {
        User currentUser = getCurrentUser();
        Project project = findProjectOrThrow(projectId);

        if (!project.getOwner().getId().equals(currentUser.getId()) && !isAdmin(currentUser)) {
            throw new BusinessRuleException("Seul le créateur peut ajouter des membres");
        }

        User newMember = userRepository.findById(userId)
                .orElseThrow(() -> new ResourceNotFoundException("Utilisateur non trouvé : " + userId));

        if (project.hasMember(newMember)) {
            throw new BusinessRuleException("Cet utilisateur est déjà membre du projet");
        }

        project.addMember(newMember);
        projectRepository.save(project);

        log.info("Utilisateur {} ajouté au projet {}", newMember.getEmail(), project.getName());
        return projectMapper.toDto(project);
    }

    public ProjectResponse removeMember(Long projectId, Long userId) {
        User currentUser = getCurrentUser();
        Project project = findProjectOrThrow(projectId);

        if (!project.getOwner().getId().equals(currentUser.getId()) && !isAdmin(currentUser)) {
            throw new BusinessRuleException("Seul le créateur peut retirer des membres");
        }

        if (project.getOwner().getId().equals(userId)) {
            throw new BusinessRuleException("Impossible de retirer le créateur du projet");
        }

        User memberToRemove = userRepository.findById(userId)
                .orElseThrow(() -> new ResourceNotFoundException("Utilisateur non trouvé : " + userId));

        project.removeMember(memberToRemove);
        projectRepository.save(project);

        log.info("Utilisateur {} retiré du projet {}", memberToRemove.getEmail(), project.getName());
        return projectMapper.toDto(project);
    }

    // ── Méthodes utilitaires ────────────────────────────────────────────────────

    private Project findProjectOrThrow(Long id) {
        return projectRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Projet non trouvé avec l'ID : " + id));
    }

    private User getCurrentUser() {
        return (User) SecurityContextHolder.getContext().getAuthentication().getPrincipal();
    }

    private boolean isAdmin(User user) {
        return user.getRole().name().equals("ADMIN");
    }
}
```

---

## Controller ProjectController avec documentation Swagger complète

```java
package com.formation.projectmanager.controller;

import com.formation.projectmanager.dto.project.ProjectCreateRequest;
import com.formation.projectmanager.dto.project.ProjectResponse;
import com.formation.projectmanager.dto.project.ProjectUpdateRequest;
import com.formation.projectmanager.service.ProjectService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import io.swagger.v3.oas.annotations.security.SecurityRequirement;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/v1/projects")
@Tag(name = "Projets", description = "Gestion des projets de l'équipe")
@SecurityRequirement(name = "bearerAuth")
@RequiredArgsConstructor
public class ProjectController {

    private final ProjectService projectService;

    @GetMapping
    @Operation(
            summary = "Lister mes projets",
            description = "Retourne tous les projets dont l'utilisateur connecté est créateur ou membre"
    )
    @ApiResponses({
            @ApiResponse(responseCode = "200", description = "Projets récupérés avec succès"),
            @ApiResponse(responseCode = "401", description = "Non authentifié",
                    content = @Content(schema = @Schema(ref = "#/components/schemas/ErrorResponse")))
    })
    public ResponseEntity<List<ProjectResponse>> getMyProjects() {
        return ResponseEntity.ok(projectService.getMyProjects());
    }

    @GetMapping("/{id}")
    @Operation(summary = "Récupérer un projet par son ID")
    @ApiResponses({
            @ApiResponse(responseCode = "200", description = "Projet trouvé"),
            @ApiResponse(responseCode = "403", description = "Vous n'êtes pas membre de ce projet"),
            @ApiResponse(responseCode = "404", description = "Projet non trouvé")
    })
    public ResponseEntity<ProjectResponse> getProjectById(
            @Parameter(description = "ID du projet", required = true, example = "1")
            @PathVariable Long id
    ) {
        return ResponseEntity.ok(projectService.getProjectById(id));
    }

    @PostMapping
    @PreAuthorize("hasAnyRole('CHEF_PROJET', 'ADMIN')")
    @Operation(
            summary = "Créer un nouveau projet",
            description = "Crée un projet. Réservé aux chefs de projet et administrateurs."
    )
    @ApiResponses({
            @ApiResponse(responseCode = "201", description = "Projet créé avec succès"),
            @ApiResponse(responseCode = "400", description = "Données de requête invalides"),
            @ApiResponse(responseCode = "403", description = "Rôle CHEF_PROJET ou ADMIN requis")
    })
    public ResponseEntity<ProjectResponse> createProject(
            @RequestBody @Valid ProjectCreateRequest request
    ) {
        ProjectResponse created = projectService.createProject(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @PutMapping("/{id}")
    @Operation(summary = "Modifier un projet", description = "Réservé au créateur ou à un admin")
    public ResponseEntity<ProjectResponse> updateProject(
            @PathVariable Long id,
            @RequestBody @Valid ProjectUpdateRequest request
    ) {
        return ResponseEntity.ok(projectService.updateProject(id, request));
    }

    @DeleteMapping("/{id}")
    @Operation(summary = "Supprimer un projet")
    @ApiResponse(responseCode = "204", description = "Projet supprimé avec succès")
    public ResponseEntity<Void> deleteProject(@PathVariable Long id) {
        projectService.deleteProject(id);
        return ResponseEntity.noContent().build();
    }

    @PostMapping("/{id}/members")
    @Operation(summary = "Ajouter un membre au projet")
    public ResponseEntity<ProjectResponse> addMember(
            @PathVariable Long id,
            @Parameter(description = "ID de l'utilisateur à ajouter")
            @RequestParam Long userId
    ) {
        return ResponseEntity.ok(projectService.addMember(id, userId));
    }

    @DeleteMapping("/{id}/members/{userId}")
    @Operation(summary = "Retirer un membre du projet")
    public ResponseEntity<ProjectResponse> removeMember(
            @PathVariable Long id,
            @PathVariable Long userId
    ) {
        return ResponseEntity.ok(projectService.removeMember(id, userId));
    }
}
```

---

## GlobalExceptionHandler enrichi

```java
package com.formation.projectmanager.exception;

import jakarta.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(
            ResourceNotFoundException ex, HttpServletRequest req) {
        log.warn("Ressource introuvable : {}", ex.getMessage());
        return ResponseEntity.status(404)
                .body(build(404, "Not Found", ex.getMessage(), req.getRequestURI()));
    }

    @ExceptionHandler(BusinessRuleException.class)
    public ResponseEntity<ErrorResponse> handleBusinessRule(
            BusinessRuleException ex, HttpServletRequest req) {
        log.warn("Règle métier violée : {}", ex.getMessage());
        return ResponseEntity.status(422)
                .body(build(422, "Unprocessable Entity", ex.getMessage(), req.getRequestURI()));
    }

    @ExceptionHandler(DuplicateResourceException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(
            DuplicateResourceException ex, HttpServletRequest req) {
        return ResponseEntity.status(409)
                .body(build(409, "Conflict", ex.getMessage(), req.getRequestURI()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
            MethodArgumentNotValidException ex, HttpServletRequest req) {

        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach(e -> {
            if (e instanceof FieldError fe) {
                errors.put(fe.getField(), fe.getDefaultMessage());
            } else {
                errors.put(e.getObjectName(), e.getDefaultMessage());
            }
        });

        log.debug("Erreurs de validation : {}", errors);

        return ResponseEntity.badRequest()
                .body(ErrorResponse.builder()
                        .timestamp(LocalDateTime.now())
                        .status(400)
                        .error("Bad Request")
                        .message("La validation a échoué. Vérifiez les champs.")
                        .path(req.getRequestURI())
                        .validationErrors(errors)
                        .build());
    }

    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ErrorResponse> handleTypeMismatch(
            MethodArgumentTypeMismatchException ex, HttpServletRequest req) {
        String msg = String.format("Paramètre '%s' invalide. Valeur '%s' non convertible.",
                ex.getName(), ex.getValue());
        return ResponseEntity.badRequest().body(build(400, "Bad Request", msg, req.getRequestURI()));
    }

    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponse> handleAccessDenied(
            AccessDeniedException ex, HttpServletRequest req) {
        log.warn("Accès refusé à : {}", req.getRequestURI());
        return ResponseEntity.status(403)
                .body(build(403, "Forbidden", "Droits insuffisants pour cette ressource.", req.getRequestURI()));
    }

    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ErrorResponse> handleBadCredentials(
            BadCredentialsException ex, HttpServletRequest req) {
        log.warn("Tentative de connexion échouée depuis : {}", req.getRemoteAddr());
        return ResponseEntity.status(401)
                .body(build(401, "Unauthorized", "Email ou mot de passe incorrect.", req.getRequestURI()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneric(
            Exception ex, HttpServletRequest req) {
        log.error("Erreur interne : {} pour {}", ex.getMessage(), req.getRequestURI(), ex);
        return ResponseEntity.status(500)
                .body(build(500, "Internal Server Error",
                        "Une erreur interne inattendue s'est produite.", req.getRequestURI()));
    }

    private ErrorResponse build(int status, String error, String message, String path) {
        return ErrorResponse.builder()
                .timestamp(LocalDateTime.now())
                .status(status)
                .error(error)
                .message(message)
                .path(path)
                .build();
    }
}
```

---

## Données de test

```sql
-- src/main/resources/data.sql

-- Mot de passe : "password123" pour tous les utilisateurs
INSERT INTO users (first_name, last_name, email, password, role, enabled, created_at) VALUES
    ('Alice', 'Martin', 'alice@example.com',
     '$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.',
     'CHEF_PROJET', true, NOW()),
    ('Bob', 'Dupont', 'bob@example.com',
     '$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.',
     'DEVELOPPEUR', true, NOW()),
    ('Charlie', 'Bernard', 'charlie@example.com',
     '$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.',
     'DEVELOPPEUR', true, NOW()),
    ('Admin', 'System', 'admin@example.com',
     '$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.',
     'ADMIN', true, NOW());

INSERT INTO projects (name, description, status, start_date, end_date, owner_id, created_at) VALUES
    ('Refonte portail client',
     'Migration du portail client vers une architecture microservices avec Angular/Spring Boot',
     'EN_COURS', '2024-01-15', '2024-06-30', 1, NOW()),
    ('Application mobile RH',
     'Développement d''une app mobile pour la gestion des congés et notes de frais',
     'PLANIFIE', '2024-03-01', '2024-12-31', 1, NOW());

-- Alice est propriétaire du projet 1, Bob et Charlie en sont membres
INSERT INTO project_members (project_id, user_id) VALUES (1, 2), (1, 3);

INSERT INTO tasks (title, description, status, priority, due_date, project_id, assignee_id, creator_id, created_at) VALUES
    ('Analyse des besoins', 'Recueillir et documenter les exigences fonctionnelles', 'TERMINEE', 'HAUTE', '2024-02-01', 1, 1, 1, NOW()),
    ('Architecture backend', 'Définir l''architecture microservices', 'TERMINEE', 'CRITIQUE', '2024-02-15', 1, 2, 1, NOW()),
    ('Mise en place CI/CD', 'Configurer GitLab CI/CD et Docker', 'EN_COURS', 'HAUTE', '2024-03-31', 1, 2, 1, NOW()),
    ('Développement API REST', 'Implémenter les endpoints REST avec Spring Boot', 'EN_COURS', 'CRITIQUE', '2024-04-30', 1, 3, 1, NOW()),
    ('Tests unitaires', 'Atteindre 80% de couverture avec JUnit et Mockito', 'A_FAIRE', 'MOYENNE', '2024-05-15', 1, 3, 1, NOW());

INSERT INTO comments (content, task_id, author_id, created_at) VALUES
    ('J''ai terminé l''analyse. Le document est disponible sur Confluence.', 1, 1, NOW()),
    ('Bonne documentation ! J''ai quelques questions sur la partie authentification.', 1, 2, NOW()),
    ('L''architecture est validée par l''équipe d''architecture.', 2, 2, NOW());
```

---

## Scénarios de tests avec curl

### Flux complet de test

```bash
#!/bin/bash
BASE_URL="http://localhost:8080"

# 1. Connexion chef de projet
echo "=== LOGIN ALICE (CHEF_PROJET) ==="
TOKEN=$(curl -s -X POST $BASE_URL/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"password123"}' \
  | jq -r '.access_token')
echo "Token: $TOKEN"

# 2. Lister mes projets
echo -e "\n=== MES PROJETS ==="
curl -s -X GET $BASE_URL/api/v1/projects \
  -H "Authorization: Bearer $TOKEN" | jq

# 3. Créer un nouveau projet
echo -e "\n=== CRÉER UN PROJET ==="
curl -s -X POST $BASE_URL/api/v1/projects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Nouveau projet de formation",
    "description": "Projet créé pendant la formation fullstack",
    "startDate": "2024-03-01",
    "endDate": "2024-09-30"
  }' | jq

# 4. Connexion développeur
echo -e "\n=== LOGIN BOB (DEVELOPPEUR) ==="
TOKEN_BOB=$(curl -s -X POST $BASE_URL/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"bob@example.com","password":"password123"}' \
  | jq -r '.access_token')

# 5. Bob essaie de créer un projet (doit échouer - rôle insuffisant)
echo -e "\n=== BOB CRÉE UN PROJET (doit retourner 403) ==="
curl -s -X POST $BASE_URL/api/v1/projects \
  -H "Authorization: Bearer $TOKEN_BOB" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test", "startDate": "2024-05-01"}' | jq

# 6. Bob crée une tâche dans le projet 1 (dont il est membre)
echo -e "\n=== BOB CRÉE UNE TÂCHE ==="
curl -s -X POST $BASE_URL/api/v1/projects/1/tasks \
  -H "Authorization: Bearer $TOKEN_BOB" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Implémenter le module de logging",
    "description": "Configurer Logback avec MDC",
    "priority": "MOYENNE",
    "dueDate": "2024-05-30",
    "estimatedHours": 8,
    "assigneeId": 2
  }' | jq

# 7. Valider les erreurs de validation
echo -e "\n=== TEST VALIDATION (endDate avant startDate) ==="
curl -s -X POST $BASE_URL/api/v1/projects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test",
    "startDate": "2024-12-31",
    "endDate": "2024-01-01"
  }' | jq
```

---

## Barème d'évaluation

| Critère | Points |
|---------|--------|
| Modèles de données corrects avec relations JPA | 10 pts |
| API REST avec URIs propres et codes HTTP corrects | 15 pts |
| Documentation Swagger complète (tags, opérations, réponses) | 15 pts |
| MapStruct pour tous les mappings (entités ↔ DTOs) | 20 pts |
| Validation Jakarta sur tous les DTOs | 15 pts |
| Contrainte personnalisée @ValidProjectDates | 10 pts |
| GlobalExceptionHandler complet et cohérent | 10 pts |
| Logging Logback avec MDC | 5 pts |
| **Total** | **100 pts** |

---

## Extensions optionnelles (pour aller plus loin)

1. **Pagination** : Ajouter `Pageable` sur les endpoints de liste (`/projects`, `/tasks`).
2. **Recherche** : Endpoint `GET /projects/search?q=...` avec Spring Data Specifications ou QueryDSL.
3. **Notifications** : Système de notification par email quand une tâche est assignée (Spring Mail + Async).
4. **Export** : Endpoint `GET /projects/{id}/export` qui génère un CSV ou PDF (Apache POI, iText).
5. **Statistiques** : Dashboard avec statistiques par projet (`GET /projects/{id}/stats`).
6. **Tests d'intégration** : Tests avec `@SpringBootTest`, `MockMvc` et `@WithMockUser`.

---

*Ce projet est l'aboutissement du Module 05. Il prépare directement au Module 06 : Tests et qualité logicielle.*
