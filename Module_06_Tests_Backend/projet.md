# Module 06 — Projet : Tests Backend de l'API Gestion de Projets

> Formation Fullstack Java / Angular — Niveau Senior

---

## Contexte du projet

Ce projet s'appuie sur l'API REST de **gestion de projets** développée dans le module précédent. L'objectif est d'écrire une suite de tests complète et professionnelle couvrant toutes les couches de l'application.

**Entités du domaine :**
- `Project` : projet avec un titre, une description, un statut, des dates de début/fin
- `Task` : tâche rattachée à un projet, avec un responsable et une priorité
- `Employee` : employé pouvant être assigné à des tâches

**Architecture de l'application :**

```
Controller (REST)
    └── Service (logique métier)
            └── Repository (JPA)
                    └── Base de données (PostgreSQL)
```

**Objectif de couverture de code : 80% minimum**

---

## 1. Structure du projet de tests

```
src/
└── test/
    └── java/
        └── com/company/projectmgmt/
            ├── unit/
            │   ├── service/
            │   │   ├── ProjectServiceTest.java
            │   │   ├── TaskServiceTest.java
            │   │   └── EmployeeServiceTest.java
            │   ├── mapper/
            │   │   ├── ProjectMapperTest.java
            │   │   └── TaskMapperTest.java
            │   └── validator/
            │       └── ProjectValidatorTest.java
            ├── integration/
            │   ├── repository/
            │   │   ├── ProjectRepositoryTest.java
            │   │   └── TaskRepositoryTest.java
            │   └── controller/
            │       ├── ProjectControllerTest.java
            │       └── TaskControllerTest.java
            └── e2e/
                ├── AbstractIntegrationTest.java
                ├── ProjectE2ETest.java
                └── TaskE2ETest.java
```

---

## 2. Configuration Maven — pom.xml (extrait)

```xml
<dependencies>
    <!-- Spring Boot Starter Test : JUnit5, Mockito, AssertJ, MockMvc -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Testcontainers BOM -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers-bom</artifactId>
        <version>1.19.3</version>
        <type>pom</type>
        <scope>import</scope>
    </dependency>

    <!-- Testcontainers core -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Testcontainers JUnit 5 -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Testcontainers PostgreSQL -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <!-- JaCoCo — couverture de code -->
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.11</version>
            <executions>
                <execution>
                    <id>prepare-agent</id>
                    <goals><goal>prepare-agent</goal></goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals><goal>report</goal></goals>
                </execution>
                <execution>
                    <id>check</id>
                    <goals><goal>check</goal></goals>
                    <configuration>
                        <rules>
                            <rule>
                                <element>BUNDLE</element>
                                <limits>
                                    <limit>
                                        <counter>LINE</counter>
                                        <value>COVEREDRATIO</value>
                                        <minimum>0.80</minimum>
                                    </limit>
                                </limits>
                            </rule>
                        </rules>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

---

## 3. Tests Unitaires — Couche Service

### 3.1 ProjectServiceTest.java

Tests unitaires du `ProjectService` avec Mockito. Toutes les dépendances (repository, mapper, validateur) sont mockées.

```java
package com.company.projectmgmt.unit.service;

import com.company.projectmgmt.dto.CreateProjectRequest;
import com.company.projectmgmt.dto.ProjectDTO;
import com.company.projectmgmt.dto.UpdateProjectRequest;
import com.company.projectmgmt.entity.Project;
import com.company.projectmgmt.entity.ProjectStatus;
import com.company.projectmgmt.exception.ProjectNotFoundException;
import com.company.projectmgmt.exception.InvalidProjectStatusTransitionException;
import com.company.projectmgmt.mapper.ProjectMapper;
import com.company.projectmgmt.repository.ProjectRepository;
import com.company.projectmgmt.service.ProjectService;
import org.junit.jupiter.api.*;
import org.junit.jupiter.api.extension.ExtendWith;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.EnumSource;
import org.mockito.*;
import org.mockito.junit.jupiter.MockitoExtension;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.BDDMockito.*;

/**
 * Tests unitaires de ProjectService.
 *
 * Ces tests vérifient la logique métier du service en isolation.
 * Toutes les dépendances sont mockées : ProjectRepository, ProjectMapper.
 *
 * Stratégie de test :
 * - Un test par cas de succès
 * - Un test par cas d'erreur (exception)
 * - Tests paramétrés pour les cas multiples similaires
 */
@ExtendWith(MockitoExtension.class)
@DisplayName("Tests unitaires — ProjectService")
class ProjectServiceTest {

    // ============================================================
    // Dépendances mockées
    // ============================================================

    @Mock
    private ProjectRepository projectRepository;
    // Mock du repository JPA : aucun accès réel à la base de données

    @Mock
    private ProjectMapper projectMapper;
    // Mock du mapper : on contrôle les conversions entité <-> DTO

    // ============================================================
    // Classe testée — les mocks ci-dessus y sont injectés
    // ============================================================

    @InjectMocks
    private ProjectService projectService;
    // Mockito injecte projectRepository et projectMapper dans ProjectService

    // ============================================================
    // Capteur d'arguments
    // ============================================================

    @Captor
    private ArgumentCaptor<Project> projectCaptor;
    // Permet de capturer l'objet Project passé à repository.save()

    // ============================================================
    // Données de test réutilisées
    // ============================================================

    private Project projectEntity;
    private ProjectDTO projectDTO;

    @BeforeEach
    void setUp() {
        // Exécuté avant chaque test — initialise un état propre

        projectEntity = Project.builder()
            .id(1L)
            .title("Migration Cloud")
            .description("Migration de l'infrastructure vers AWS")
            .status(ProjectStatus.IN_PROGRESS)
            .startDate(LocalDate.of(2024, 1, 15))
            .endDate(LocalDate.of(2024, 12, 31))
            .build();

        projectDTO = ProjectDTO.builder()
            .id(1L)
            .title("Migration Cloud")
            .description("Migration de l'infrastructure vers AWS")
            .status("IN_PROGRESS")
            .startDate(LocalDate.of(2024, 1, 15))
            .endDate(LocalDate.of(2024, 12, 31))
            .build();
    }

    // ============================================================
    // Tests de findAll()
    // ============================================================

    @Nested
    @DisplayName("findAll — récupérer tous les projets")
    class FindAll {

        @Test
        @DisplayName("devrait retourner la liste complète des projets")
        void shouldReturnAllProjects() {
            // GIVEN — préparation des données et configuration des mocks
            Project project2 = Project.builder().id(2L).title("Refactoring API").build();
            ProjectDTO dto2 = ProjectDTO.builder().id(2L).title("Refactoring API").build();

            given(projectRepository.findAll()).willReturn(List.of(projectEntity, project2));
            given(projectMapper.toDTO(projectEntity)).willReturn(projectDTO);
            given(projectMapper.toDTO(project2)).willReturn(dto2);

            // WHEN — appel de la méthode testée
            List<ProjectDTO> result = projectService.findAll();

            // THEN — vérification des résultats
            assertThat(result)
                .hasSize(2)
                .extracting(ProjectDTO::getTitle)
                .containsExactly("Migration Cloud", "Refactoring API");

            // Vérification que le repository a bien été appelé
            then(projectRepository).should(times(1)).findAll();
        }

        @Test
        @DisplayName("devrait retourner une liste vide quand il n'y a aucun projet")
        void shouldReturnEmptyList_whenNoProjects() {
            // GIVEN
            given(projectRepository.findAll()).willReturn(List.of());

            // WHEN
            List<ProjectDTO> result = projectService.findAll();

            // THEN
            assertThat(result).isEmpty();
            then(projectRepository).should().findAll();
        }
    }

    // ============================================================
    // Tests de findById()
    // ============================================================

    @Nested
    @DisplayName("findById — récupérer un projet par son ID")
    class FindById {

        @Test
        @DisplayName("devrait retourner le DTO quand le projet existe")
        void shouldReturnProjectDTO_whenProjectExists() {
            // GIVEN
            given(projectRepository.findById(1L)).willReturn(Optional.of(projectEntity));
            given(projectMapper.toDTO(projectEntity)).willReturn(projectDTO);

            // WHEN
            ProjectDTO result = projectService.findById(1L);

            // THEN
            assertThat(result).isNotNull();
            assertThat(result.getId()).isEqualTo(1L);
            assertThat(result.getTitle()).isEqualTo("Migration Cloud");
            assertThat(result.getStatus()).isEqualTo("IN_PROGRESS");
        }

        @Test
        @DisplayName("devrait lever ProjectNotFoundException quand le projet n'existe pas")
        void shouldThrowProjectNotFoundException_whenProjectNotFound() {
            // GIVEN — le repository retourne un Optional vide
            given(projectRepository.findById(999L)).willReturn(Optional.empty());

            // WHEN / THEN — on vérifie le type et le message de l'exception
            assertThatThrownBy(() -> projectService.findById(999L))
                .isInstanceOf(ProjectNotFoundException.class)
                .hasMessage("Projet introuvable avec l'ID : 999");

            // Le mapper ne doit pas être appelé si le projet n'existe pas
            then(projectMapper).shouldHaveNoInteractions();
        }
    }

    // ============================================================
    // Tests de create()
    // ============================================================

    @Nested
    @DisplayName("create — créer un nouveau projet")
    class Create {

        @Test
        @DisplayName("devrait créer un projet avec le statut DRAFT par défaut")
        void shouldCreateProject_withDraftStatusByDefault() {
            // GIVEN
            CreateProjectRequest request = new CreateProjectRequest(
                "Nouveau Projet",
                "Description du projet",
                LocalDate.of(2024, 3, 1),
                LocalDate.of(2024, 9, 30)
            );

            Project unsavedProject = Project.builder()
                .title("Nouveau Projet")
                .status(ProjectStatus.DRAFT)
                .build();

            Project savedProject = Project.builder()
                .id(10L)
                .title("Nouveau Projet")
                .status(ProjectStatus.DRAFT)
                .build();

            ProjectDTO savedDTO = ProjectDTO.builder()
                .id(10L)
                .title("Nouveau Projet")
                .status("DRAFT")
                .build();

            given(projectMapper.toEntity(request)).willReturn(unsavedProject);
            given(projectRepository.save(any(Project.class))).willReturn(savedProject);
            given(projectMapper.toDTO(savedProject)).willReturn(savedDTO);

            // WHEN
            ProjectDTO result = projectService.create(request);

            // THEN — vérification du DTO retourné
            assertThat(result).isNotNull();
            assertThat(result.getId()).isEqualTo(10L);
            assertThat(result.getStatus()).isEqualTo("DRAFT");

            // THEN — vérification que le projet sauvegardé a le bon statut
            then(projectRepository).should().save(projectCaptor.capture());
            Project capturedProject = projectCaptor.getValue();
            assertThat(capturedProject.getStatus()).isEqualTo(ProjectStatus.DRAFT);
        }

        @Test
        @DisplayName("devrait lever une exception si la date de fin est avant la date de début")
        void shouldThrowException_whenEndDateBeforeStartDate() {
            // GIVEN — dates invalides : fin avant le début
            CreateProjectRequest invalidRequest = new CreateProjectRequest(
                "Projet Invalide",
                "Description",
                LocalDate.of(2024, 12, 31),  // début = fin de l'année
                LocalDate.of(2024, 1, 1)      // fin = début de l'année
            );

            // WHEN / THEN
            assertThatThrownBy(() -> projectService.create(invalidRequest))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("La date de fin doit être postérieure à la date de début");

            // Le repository ne doit jamais être appelé
            then(projectRepository).shouldHaveNoInteractions();
        }
    }

    // ============================================================
    // Tests de updateStatus()
    // ============================================================

    @Nested
    @DisplayName("updateStatus — changer le statut d'un projet")
    class UpdateStatus {

        @Test
        @DisplayName("devrait passer de DRAFT à IN_PROGRESS")
        void shouldTransitionFromDraftToInProgress() {
            // GIVEN — projet en statut DRAFT
            projectEntity.setStatus(ProjectStatus.DRAFT);
            given(projectRepository.findById(1L)).willReturn(Optional.of(projectEntity));
            given(projectRepository.save(any(Project.class))).willReturn(projectEntity);
            given(projectMapper.toDTO(projectEntity)).willReturn(projectDTO);

            // WHEN
            projectService.updateStatus(1L, ProjectStatus.IN_PROGRESS);

            // THEN — vérification que le statut a changé
            then(projectRepository).should().save(projectCaptor.capture());
            assertThat(projectCaptor.getValue().getStatus()).isEqualTo(ProjectStatus.IN_PROGRESS);
        }

        @Test
        @DisplayName("devrait lever une exception pour une transition de statut invalide")
        void shouldThrowException_forInvalidStatusTransition() {
            // GIVEN — tentative de passer de COMPLETED à IN_PROGRESS (interdit)
            projectEntity.setStatus(ProjectStatus.COMPLETED);
            given(projectRepository.findById(1L)).willReturn(Optional.of(projectEntity));

            // WHEN / THEN
            assertThatThrownBy(() -> projectService.updateStatus(1L, ProjectStatus.IN_PROGRESS))
                .isInstanceOf(InvalidProjectStatusTransitionException.class);

            // Le save ne doit pas être appelé si la transition est invalide
            then(projectRepository).should(never()).save(any());
        }

        @ParameterizedTest
        @EnumSource(value = ProjectStatus.class, names = {"IN_PROGRESS", "COMPLETED", "CANCELLED"})
        @DisplayName("devrait permettre toutes les transitions valides depuis DRAFT")
        void shouldAllowValidTransitions_fromDraft(ProjectStatus targetStatus) {
            // GIVEN
            projectEntity.setStatus(ProjectStatus.DRAFT);
            given(projectRepository.findById(1L)).willReturn(Optional.of(projectEntity));
            given(projectRepository.save(any(Project.class))).willReturn(projectEntity);
            given(projectMapper.toDTO(any())).willReturn(projectDTO);

            // WHEN / THEN — ne doit pas lever d'exception
            assertThatCode(() -> projectService.updateStatus(1L, targetStatus))
                .doesNotThrowAnyException();
        }
    }

    // ============================================================
    // Tests de delete()
    // ============================================================

    @Nested
    @DisplayName("delete — supprimer un projet")
    class Delete {

        @Test
        @DisplayName("devrait supprimer le projet quand il existe et est en statut DRAFT")
        void shouldDeleteProject_whenDraft() {
            // GIVEN
            projectEntity.setStatus(ProjectStatus.DRAFT);
            given(projectRepository.findById(1L)).willReturn(Optional.of(projectEntity));

            // WHEN — pas d'exception attendue
            assertThatCode(() -> projectService.delete(1L)).doesNotThrowAnyException();

            // THEN
            then(projectRepository).should().delete(projectEntity);
        }

        @Test
        @DisplayName("devrait lever une exception si on tente de supprimer un projet IN_PROGRESS")
        void shouldThrowException_whenDeletingActiveProject() {
            // GIVEN — projet en cours, non supprimable
            projectEntity.setStatus(ProjectStatus.IN_PROGRESS);
            given(projectRepository.findById(1L)).willReturn(Optional.of(projectEntity));

            // WHEN / THEN
            assertThatThrownBy(() -> projectService.delete(1L))
                .isInstanceOf(IllegalStateException.class)
                .hasMessageContaining("Impossible de supprimer un projet en cours");

            then(projectRepository).should(never()).delete(any());
        }
    }
}
```

### 3.2 TaskServiceTest.java

```java
package com.company.projectmgmt.unit.service;

import com.company.projectmgmt.dto.AssignTaskRequest;
import com.company.projectmgmt.dto.CreateTaskRequest;
import com.company.projectmgmt.dto.TaskDTO;
import com.company.projectmgmt.entity.*;
import com.company.projectmgmt.exception.*;
import com.company.projectmgmt.mapper.TaskMapper;
import com.company.projectmgmt.repository.EmployeeRepository;
import com.company.projectmgmt.repository.ProjectRepository;
import com.company.projectmgmt.repository.TaskRepository;
import com.company.projectmgmt.service.TaskService;
import org.junit.jupiter.api.*;
import org.junit.jupiter.api.extension.ExtendWith;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.mockito.*;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.BDDMockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Tests unitaires — TaskService")
class TaskServiceTest {

    @Mock
    private TaskRepository taskRepository;

    @Mock
    private ProjectRepository projectRepository;

    @Mock
    private EmployeeRepository employeeRepository;

    @Mock
    private TaskMapper taskMapper;

    @InjectMocks
    private TaskService taskService;

    @Captor
    private ArgumentCaptor<Task> taskCaptor;

    private Project project;
    private Task task;
    private Employee employee;
    private TaskDTO taskDTO;

    @BeforeEach
    void setUp() {
        project = Project.builder()
            .id(1L)
            .title("Migration Cloud")
            .status(ProjectStatus.IN_PROGRESS)
            .build();

        employee = Employee.builder()
            .id(10L)
            .name("Alice Martin")
            .email("alice@company.com")
            .build();

        task = Task.builder()
            .id(100L)
            .title("Configurer les VPCs")
            .description("Mise en place des Virtual Private Clouds AWS")
            .priority(TaskPriority.HIGH)
            .status(TaskStatus.TODO)
            .project(project)
            .build();

        taskDTO = TaskDTO.builder()
            .id(100L)
            .title("Configurer les VPCs")
            .priority("HIGH")
            .status("TODO")
            .projectId(1L)
            .build();
    }

    @Nested
    @DisplayName("findByProjectId — tâches d'un projet")
    class FindByProjectId {

        @Test
        @DisplayName("devrait retourner toutes les tâches du projet")
        void shouldReturnAllTasksForProject() {
            // GIVEN
            Task task2 = Task.builder().id(101L).title("Configurer S3").build();
            TaskDTO dto2 = TaskDTO.builder().id(101L).title("Configurer S3").build();

            given(projectRepository.existsById(1L)).willReturn(true);
            given(taskRepository.findByProjectId(1L)).willReturn(List.of(task, task2));
            given(taskMapper.toDTO(task)).willReturn(taskDTO);
            given(taskMapper.toDTO(task2)).willReturn(dto2);

            // WHEN
            List<TaskDTO> result = taskService.findByProjectId(1L);

            // THEN
            assertThat(result).hasSize(2);
            assertThat(result).extracting(TaskDTO::getTitle)
                .containsExactlyInAnyOrder("Configurer les VPCs", "Configurer S3");
        }

        @Test
        @DisplayName("devrait lever ProjectNotFoundException si le projet n'existe pas")
        void shouldThrowException_whenProjectDoesNotExist() {
            // GIVEN
            given(projectRepository.existsById(999L)).willReturn(false);

            // WHEN / THEN
            assertThatThrownBy(() -> taskService.findByProjectId(999L))
                .isInstanceOf(ProjectNotFoundException.class);

            then(taskRepository).shouldHaveNoInteractions();
        }
    }

    @Nested
    @DisplayName("create — créer une tâche")
    class CreateTask {

        @Test
        @DisplayName("devrait créer une tâche avec le statut TODO par défaut")
        void shouldCreateTask_withTodoStatusByDefault() {
            // GIVEN
            CreateTaskRequest request = new CreateTaskRequest(
                "Configurer les VPCs",
                "Description détaillée",
                TaskPriority.HIGH,
                1L
            );

            Task unsavedTask = Task.builder().title("Configurer les VPCs").build();
            Task savedTask = task;

            given(projectRepository.findById(1L)).willReturn(Optional.of(project));
            given(taskMapper.toEntity(request)).willReturn(unsavedTask);
            given(taskRepository.save(any(Task.class))).willReturn(savedTask);
            given(taskMapper.toDTO(savedTask)).willReturn(taskDTO);

            // WHEN
            TaskDTO result = taskService.create(request);

            // THEN
            assertThat(result).isNotNull();

            then(taskRepository).should().save(taskCaptor.capture());
            Task captured = taskCaptor.getValue();
            assertThat(captured.getStatus()).isEqualTo(TaskStatus.TODO);
            assertThat(captured.getProject()).isEqualTo(project);
        }

        @Test
        @DisplayName("devrait lever une exception si on crée une tâche sur un projet COMPLETED")
        void shouldThrowException_whenProjectIsCompleted() {
            // GIVEN
            project.setStatus(ProjectStatus.COMPLETED);
            CreateTaskRequest request = new CreateTaskRequest("Tâche", "Desc", TaskPriority.LOW, 1L);

            given(projectRepository.findById(1L)).willReturn(Optional.of(project));

            // WHEN / THEN
            assertThatThrownBy(() -> taskService.create(request))
                .isInstanceOf(IllegalStateException.class)
                .hasMessageContaining("Impossible d'ajouter une tâche à un projet terminé");

            then(taskRepository).shouldHaveNoInteractions();
        }
    }

    @Nested
    @DisplayName("assignTo — assigner une tâche à un employé")
    class AssignTo {

        @Test
        @DisplayName("devrait assigner la tâche à l'employé")
        void shouldAssignTaskToEmployee() {
            // GIVEN
            given(taskRepository.findById(100L)).willReturn(Optional.of(task));
            given(employeeRepository.findById(10L)).willReturn(Optional.of(employee));
            given(taskRepository.save(any(Task.class))).willReturn(task);
            given(taskMapper.toDTO(task)).willReturn(taskDTO);

            AssignTaskRequest request = new AssignTaskRequest(10L);

            // WHEN
            taskService.assignTo(100L, request);

            // THEN — vérification que la tâche a bien l'employé assigné
            then(taskRepository).should().save(taskCaptor.capture());
            assertThat(taskCaptor.getValue().getAssignee()).isEqualTo(employee);
        }

        @Test
        @DisplayName("devrait lever une exception si la tâche est déjà DONE")
        void shouldThrowException_whenTaskIsAlreadyDone() {
            // GIVEN
            task.setStatus(TaskStatus.DONE);
            given(taskRepository.findById(100L)).willReturn(Optional.of(task));

            // WHEN / THEN
            assertThatThrownBy(() -> taskService.assignTo(100L, new AssignTaskRequest(10L)))
                .isInstanceOf(IllegalStateException.class)
                .hasMessageContaining("Impossible de réassigner une tâche terminée");

            then(employeeRepository).shouldHaveNoInteractions();
        }
    }

    @Nested
    @DisplayName("calculateCompletionRate — taux de complétion")
    class CalculateCompletionRate {

        @ParameterizedTest(name = "total={0}, done={1} => rate={2}%")
        @CsvSource({
            "10, 5, 50.0",
            "4, 4, 100.0",
            "3, 0, 0.0",
            "1, 1, 100.0"
        })
        @DisplayName("devrait calculer le taux de complétion correctement")
        void shouldCalculateCorrectCompletionRate(int total, int done, double expectedRate) {
            // GIVEN
            given(taskRepository.countByProjectId(1L)).willReturn((long) total);
            given(taskRepository.countByProjectIdAndStatus(1L, TaskStatus.DONE)).willReturn((long) done);
            given(projectRepository.existsById(1L)).willReturn(true);

            // WHEN
            double rate = taskService.calculateCompletionRate(1L);

            // THEN
            assertThat(rate).isEqualTo(expectedRate);
        }

        @Test
        @DisplayName("devrait retourner 0 si le projet n'a aucune tâche")
        void shouldReturn0_whenProjectHasNoTasks() {
            // GIVEN — division par zéro à éviter !
            given(projectRepository.existsById(1L)).willReturn(true);
            given(taskRepository.countByProjectId(1L)).willReturn(0L);

            // WHEN
            double rate = taskService.calculateCompletionRate(1L);

            // THEN
            assertThat(rate).isZero();
        }
    }
}
```

---

## 4. Tests Unitaires — Couche Mapper

### 4.1 ProjectMapperTest.java

```java
package com.company.projectmgmt.unit.mapper;

import com.company.projectmgmt.dto.CreateProjectRequest;
import com.company.projectmgmt.dto.ProjectDTO;
import com.company.projectmgmt.entity.Project;
import com.company.projectmgmt.entity.ProjectStatus;
import com.company.projectmgmt.mapper.ProjectMapper;
import org.junit.jupiter.api.*;

import java.time.LocalDate;
import java.util.List;

import static org.assertj.core.api.Assertions.*;

/**
 * Tests unitaires du ProjectMapper.
 * Le mapper est une classe pure (pas de dépendances Spring), donc pas besoin
 * de @ExtendWith(MockitoExtension.class).
 */
@DisplayName("Tests unitaires — ProjectMapper")
class ProjectMapperTest {

    // Instanciation directe sans Spring ni Mockito
    private final ProjectMapper mapper = new ProjectMapper();

    @Nested
    @DisplayName("toDTO — conversion entité vers DTO")
    class ToDTO {

        @Test
        @DisplayName("devrait mapper tous les champs correctement")
        void shouldMapAllFields() {
            // GIVEN
            Project entity = Project.builder()
                .id(1L)
                .title("Migration Cloud")
                .description("Description complète du projet")
                .status(ProjectStatus.IN_PROGRESS)
                .startDate(LocalDate.of(2024, 1, 1))
                .endDate(LocalDate.of(2024, 12, 31))
                .build();

            // WHEN
            ProjectDTO dto = mapper.toDTO(entity);

            // THEN — vérification de tous les champs avec assertAll
            assertAll("Mapping ProjectDTO",
                () -> assertThat(dto.getId()).isEqualTo(1L),
                () -> assertThat(dto.getTitle()).isEqualTo("Migration Cloud"),
                () -> assertThat(dto.getDescription()).isEqualTo("Description complète du projet"),
                () -> assertThat(dto.getStatus()).isEqualTo("IN_PROGRESS"),
                () -> assertThat(dto.getStartDate()).isEqualTo(LocalDate.of(2024, 1, 1)),
                () -> assertThat(dto.getEndDate()).isEqualTo(LocalDate.of(2024, 12, 31))
            );
        }

        @Test
        @DisplayName("devrait retourner null si l'entité est null")
        void shouldReturnNull_whenEntityIsNull() {
            assertThat(mapper.toDTO(null)).isNull();
        }

        @Test
        @DisplayName("devrait mapper une liste d'entités en liste de DTO")
        void shouldMapListOfEntities() {
            // GIVEN
            List<Project> entities = List.of(
                Project.builder().id(1L).title("Projet A").status(ProjectStatus.DRAFT).build(),
                Project.builder().id(2L).title("Projet B").status(ProjectStatus.COMPLETED).build()
            );

            // WHEN
            List<ProjectDTO> dtos = mapper.toDTOList(entities);

            // THEN
            assertThat(dtos)
                .hasSize(2)
                .extracting(ProjectDTO::getTitle)
                .containsExactly("Projet A", "Projet B");
        }
    }

    @Nested
    @DisplayName("toEntity — conversion DTO/Request vers entité")
    class ToEntity {

        @Test
        @DisplayName("devrait mapper CreateProjectRequest vers entité sans ID")
        void shouldMapRequestToEntityWithoutId() {
            // GIVEN
            CreateProjectRequest request = new CreateProjectRequest(
                "Nouveau Projet",
                "Description",
                LocalDate.of(2024, 6, 1),
                LocalDate.of(2024, 12, 31)
            );

            // WHEN
            Project entity = mapper.toEntity(request);

            // THEN
            assertThat(entity.getId()).isNull(); // L'ID ne doit pas être défini avant la persistance
            assertThat(entity.getTitle()).isEqualTo("Nouveau Projet");
            assertThat(entity.getStartDate()).isEqualTo(LocalDate.of(2024, 6, 1));
        }
    }
}
```

---

## 5. Tests d'intégration — Couche Controller

### 5.1 ProjectControllerTest.java

```java
package com.company.projectmgmt.integration.controller;

import com.company.projectmgmt.dto.*;
import com.company.projectmgmt.entity.ProjectStatus;
import com.company.projectmgmt.exception.ProjectNotFoundException;
import com.company.projectmgmt.service.ProjectService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import java.time.LocalDate;
import java.util.List;

import static org.mockito.ArgumentMatchers.*;
import static org.mockito.BDDMockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/**
 * Tests de la couche Controller avec @WebMvcTest.
 *
 * @WebMvcTest charge uniquement la couche web :
 * - Controllers, Filters, ControllerAdvice, Converters
 * - PAS les Services, Repositories
 *
 * Le ProjectService est remplacé par un @MockBean (mock Mockito géré par Spring).
 *
 * Ces tests vérifient :
 * - La désérialisation des requêtes HTTP
 * - La validation Bean Validation
 * - La sérialisation des réponses JSON
 * - Les codes HTTP retournés
 * - Les headers de réponse
 * - La gestion des erreurs (@ExceptionHandler)
 */
@WebMvcTest(ProjectController.class)
// @WebMvcTest charge uniquement le controller spécifié, plus léger que @SpringBootTest
@DisplayName("Tests WebMvc — ProjectController")
class ProjectControllerTest {

    @Autowired
    private MockMvc mockMvc;
    // MockMvc permet de simuler des requêtes HTTP sans démarrer de serveur

    @MockBean
    private ProjectService projectService;
    // @MockBean crée un mock Mockito et l'enregistre dans le contexte Spring
    // Remplace le vrai ProjectService dans le contexte d'application

    @Autowired
    private ObjectMapper objectMapper;
    // Pour sérialiser les objets Java en JSON dans les requêtes

    // ----------------------------------------------------------------
    // Données de test
    // ----------------------------------------------------------------

    private ProjectDTO projectDTO;

    @BeforeEach
    void setUp() {
        projectDTO = ProjectDTO.builder()
            .id(1L)
            .title("Migration Cloud")
            .description("Migration vers AWS")
            .status("IN_PROGRESS")
            .startDate(LocalDate.of(2024, 1, 1))
            .endDate(LocalDate.of(2024, 12, 31))
            .build();
    }

    // ================================================================
    // GET /api/projects
    // ================================================================

    @Nested
    @DisplayName("GET /api/projects")
    class GetAllProjects {

        @Test
        @DisplayName("devrait retourner 200 avec la liste de tous les projets")
        void shouldReturn200_withProjectList() throws Exception {
            // GIVEN
            ProjectDTO project2 = ProjectDTO.builder()
                .id(2L).title("Refactoring API").status("DRAFT").build();

            given(projectService.findAll()).willReturn(List.of(projectDTO, project2));

            // WHEN / THEN
            mockMvc.perform(get("/api/projects")
                    .accept(MediaType.APPLICATION_JSON))
                .andDo(print()) // Affiche requête + réponse dans les logs de test
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$").isArray())
                .andExpect(jsonPath("$.length()").value(2))
                .andExpect(jsonPath("$[0].id").value(1))
                .andExpect(jsonPath("$[0].title").value("Migration Cloud"))
                .andExpect(jsonPath("$[0].status").value("IN_PROGRESS"))
                .andExpect(jsonPath("$[1].title").value("Refactoring API"));
        }

        @Test
        @DisplayName("devrait retourner 200 avec une liste vide si aucun projet")
        void shouldReturn200_withEmptyList() throws Exception {
            given(projectService.findAll()).willReturn(List.of());

            mockMvc.perform(get("/api/projects"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$").isArray())
                .andExpect(jsonPath("$.length()").value(0));
        }
    }

    // ================================================================
    // GET /api/projects/{id}
    // ================================================================

    @Nested
    @DisplayName("GET /api/projects/{id}")
    class GetProjectById {

        @Test
        @DisplayName("devrait retourner 200 avec le projet quand il existe")
        void shouldReturn200_whenProjectExists() throws Exception {
            // GIVEN
            given(projectService.findById(1L)).willReturn(projectDTO);

            // WHEN / THEN
            mockMvc.perform(get("/api/projects/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(1))
                .andExpect(jsonPath("$.title").value("Migration Cloud"))
                .andExpect(jsonPath("$.status").value("IN_PROGRESS"));
        }

        @Test
        @DisplayName("devrait retourner 404 quand le projet n'existe pas")
        void shouldReturn404_whenProjectNotFound() throws Exception {
            // GIVEN
            given(projectService.findById(999L))
                .willThrow(new ProjectNotFoundException("Projet introuvable avec l'ID : 999"));

            // WHEN / THEN
            mockMvc.perform(get("/api/projects/999"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.message").value("Projet introuvable avec l'ID : 999"))
                .andExpect(jsonPath("$.timestamp").exists());
        }
    }

    // ================================================================
    // POST /api/projects
    // ================================================================

    @Nested
    @DisplayName("POST /api/projects — créer un projet")
    class CreateProject {

        @Test
        @DisplayName("devrait retourner 201 avec le projet créé et le header Location")
        void shouldReturn201_withCreatedProject() throws Exception {
            // GIVEN
            CreateProjectRequest request = new CreateProjectRequest(
                "Nouveau Projet",
                "Description",
                LocalDate.of(2024, 6, 1),
                LocalDate.of(2024, 12, 31)
            );

            given(projectService.create(any(CreateProjectRequest.class))).willReturn(projectDTO);

            // WHEN / THEN
            mockMvc.perform(post("/api/projects")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isCreated())
                .andExpect(header().string("Location", org.hamcrest.Matchers.containsString("/api/projects/1")))
                .andExpect(jsonPath("$.id").value(1))
                .andExpect(jsonPath("$.title").value("Migration Cloud"));
        }

        @Test
        @DisplayName("devrait retourner 400 si le titre est vide")
        void shouldReturn400_whenTitleIsBlank() throws Exception {
            // GIVEN — titre vide : violation de @NotBlank
            CreateProjectRequest invalidRequest = new CreateProjectRequest(
                "",               // titre vide
                "Description",
                LocalDate.of(2024, 6, 1),
                LocalDate.of(2024, 12, 31)
            );

            // WHEN / THEN
            mockMvc.perform(post("/api/projects")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(invalidRequest)))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errors").isArray());

            // Le service ne doit pas être appelé si la validation échoue
            then(projectService).shouldHaveNoInteractions();
        }

        @Test
        @DisplayName("devrait retourner 400 si la date de fin est dans le passé")
        void shouldReturn400_whenEndDateIsInThePast() throws Exception {
            // GIVEN
            CreateProjectRequest request = new CreateProjectRequest(
                "Projet Passé",
                "Description",
                LocalDate.of(2020, 1, 1),
                LocalDate.of(2020, 6, 1)  // Date dans le passé
            );

            // WHEN / THEN
            mockMvc.perform(post("/api/projects")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isBadRequest());
        }
    }

    // ================================================================
    // PUT /api/projects/{id}
    // ================================================================

    @Nested
    @DisplayName("PUT /api/projects/{id} — modifier un projet")
    class UpdateProject {

        @Test
        @DisplayName("devrait retourner 200 avec le projet modifié")
        void shouldReturn200_withUpdatedProject() throws Exception {
            // GIVEN
            UpdateProjectRequest request = new UpdateProjectRequest(
                "Titre Modifié",
                "Nouvelle description"
            );

            ProjectDTO updatedDTO = ProjectDTO.builder()
                .id(1L).title("Titre Modifié").status("IN_PROGRESS").build();

            given(projectService.update(eq(1L), any(UpdateProjectRequest.class))).willReturn(updatedDTO);

            // WHEN / THEN
            mockMvc.perform(put("/api/projects/1")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Titre Modifié"));
        }
    }

    // ================================================================
    // DELETE /api/projects/{id}
    // ================================================================

    @Nested
    @DisplayName("DELETE /api/projects/{id}")
    class DeleteProject {

        @Test
        @DisplayName("devrait retourner 204 No Content après suppression")
        void shouldReturn204_afterDeletion() throws Exception {
            // GIVEN
            willDoNothing().given(projectService).delete(1L);

            // WHEN / THEN
            mockMvc.perform(delete("/api/projects/1"))
                .andExpect(status().isNoContent());

            then(projectService).should().delete(1L);
        }

        @Test
        @DisplayName("devrait retourner 409 Conflict si le projet a des tâches actives")
        void shouldReturn409_whenProjectHasActiveTasks() throws Exception {
            // GIVEN
            willThrow(new IllegalStateException("Impossible de supprimer un projet en cours"))
                .given(projectService).delete(1L);

            // WHEN / THEN
            mockMvc.perform(delete("/api/projects/1"))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.message").value("Impossible de supprimer un projet en cours"));
        }
    }
}
```

---

## 6. Tests d'intégration — Couche Repository

### 6.1 ProjectRepositoryTest.java

```java
package com.company.projectmgmt.integration.repository;

import com.company.projectmgmt.entity.Project;
import com.company.projectmgmt.entity.ProjectStatus;
import com.company.projectmgmt.repository.ProjectRepository;
import org.junit.jupiter.api.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;

/**
 * Tests d'intégration du ProjectRepository avec @DataJpaTest.
 *
 * @DataJpaTest configure automatiquement :
 * - Une base de données H2 in-memory
 * - Hibernate / Spring Data JPA
 * - Le TestEntityManager pour insérer des données de test
 *
 * Chaque test s'exécute dans une transaction qui est rollbackée à la fin.
 * C'est pourquoi les tests sont indépendants même sans @BeforeEach/deleteAll.
 *
 * Ces tests vérifient :
 * - Les méthodes derived (findByStatus, findByTitleContaining...)
 * - Les requêtes JPQL (@Query)
 * - Les projections
 * - Les comptages et existences
 */
@DataJpaTest
@DisplayName("Tests Repository — ProjectRepository")
class ProjectRepositoryTest {

    @Autowired
    private TestEntityManager entityManager;
    // TestEntityManager : version allégée de EntityManager pour les tests
    // persistAndFlush() : persist + flush vers H2 dans la transaction courante

    @Autowired
    private ProjectRepository projectRepository;

    // Données insérées avant chaque test via TestEntityManager
    private Project draftProject;
    private Project inProgressProject;
    private Project completedProject;

    @BeforeEach
    void setUp() {
        // Insertion de projets de test avec différents statuts

        draftProject = entityManager.persistAndFlush(Project.builder()
            .title("Projet en brouillon")
            .description("Pas encore démarré")
            .status(ProjectStatus.DRAFT)
            .startDate(LocalDate.of(2024, 6, 1))
            .endDate(LocalDate.of(2024, 12, 31))
            .build());

        inProgressProject = entityManager.persistAndFlush(Project.builder()
            .title("Migration Cloud en cours")
            .description("Migration active")
            .status(ProjectStatus.IN_PROGRESS)
            .startDate(LocalDate.of(2024, 1, 1))
            .endDate(LocalDate.of(2024, 12, 31))
            .build());

        completedProject = entityManager.persistAndFlush(Project.builder()
            .title("Refactoring terminé")
            .description("Projet clôturé")
            .status(ProjectStatus.COMPLETED)
            .startDate(LocalDate.of(2023, 1, 1))
            .endDate(LocalDate.of(2023, 12, 31))
            .build());
    }

    @Nested
    @DisplayName("findByStatus — recherche par statut")
    class FindByStatus {

        @Test
        @DisplayName("devrait retourner les projets IN_PROGRESS uniquement")
        void shouldReturnOnlyInProgressProjects() {
            List<Project> result = projectRepository.findByStatus(ProjectStatus.IN_PROGRESS);

            assertThat(result).hasSize(1);
            assertThat(result.get(0).getTitle()).isEqualTo("Migration Cloud en cours");
        }

        @Test
        @DisplayName("devrait retourner tous les projets non-DRAFT")
        void shouldReturnAllNonDraftProjects() {
            List<Project> result = projectRepository.findByStatusNot(ProjectStatus.DRAFT);

            assertThat(result).hasSize(2);
            assertThat(result).noneMatch(p -> p.getStatus() == ProjectStatus.DRAFT);
        }

        @Test
        @DisplayName("devrait retourner tous les projets actifs (DRAFT ou IN_PROGRESS)")
        void shouldReturnActiveProjects() {
            List<Project> result = projectRepository.findByStatusIn(
                List.of(ProjectStatus.DRAFT, ProjectStatus.IN_PROGRESS)
            );

            assertThat(result).hasSize(2);
            assertThat(result).extracting(Project::getStatus)
                .containsExactlyInAnyOrder(ProjectStatus.DRAFT, ProjectStatus.IN_PROGRESS);
        }
    }

    @Nested
    @DisplayName("findByTitleContainingIgnoreCase — recherche full-text")
    class FindByTitle {

        @Test
        @DisplayName("devrait trouver les projets dont le titre contient 'cloud' (insensible à la casse)")
        void shouldFindByTitleIgnoreCase() {
            List<Project> result = projectRepository.findByTitleContainingIgnoreCase("CLOUD");

            assertThat(result).hasSize(1);
            assertThat(result.get(0).getTitle()).isEqualTo("Migration Cloud en cours");
        }

        @Test
        @DisplayName("devrait retourner une liste vide si aucun titre ne correspond")
        void shouldReturnEmpty_whenNoTitleMatches() {
            List<Project> result = projectRepository.findByTitleContainingIgnoreCase("blockchain");

            assertThat(result).isEmpty();
        }
    }

    @Nested
    @DisplayName("Projets en retard — findOverdueProjects")
    class FindOverdueProjects {

        @Test
        @DisplayName("devrait retourner les projets IN_PROGRESS dont la date de fin est dépassée")
        void shouldReturnOverdueProjects() {
            // GIVEN — projet en retard (date de fin dépassée, toujours IN_PROGRESS)
            entityManager.persistAndFlush(Project.builder()
                .title("Projet en retard")
                .status(ProjectStatus.IN_PROGRESS)
                .startDate(LocalDate.of(2022, 1, 1))
                .endDate(LocalDate.of(2022, 12, 31)) // fin dépassée
                .build());

            // WHEN — chercher les projets en retard par rapport à aujourd'hui
            List<Project> overdueProjects = projectRepository.findByStatusAndEndDateBefore(
                ProjectStatus.IN_PROGRESS,
                LocalDate.now()
            );

            // THEN
            assertThat(overdueProjects).hasSize(1);
            assertThat(overdueProjects.get(0).getTitle()).isEqualTo("Projet en retard");
        }
    }

    @Nested
    @DisplayName("Comptages et existences")
    class CountAndExists {

        @Test
        @DisplayName("countByStatus — devrait compter les projets par statut")
        void shouldCountProjectsByStatus() {
            assertThat(projectRepository.countByStatus(ProjectStatus.DRAFT)).isEqualTo(1);
            assertThat(projectRepository.countByStatus(ProjectStatus.IN_PROGRESS)).isEqualTo(1);
            assertThat(projectRepository.countByStatus(ProjectStatus.COMPLETED)).isEqualTo(1);
        }

        @Test
        @DisplayName("existsByTitle — devrait retourner true si le titre existe")
        void existsByTitle_shouldReturnTrue_whenTitleExists() {
            boolean exists = projectRepository.existsByTitle("Migration Cloud en cours");
            assertThat(exists).isTrue();
        }

        @Test
        @DisplayName("existsByTitle — devrait retourner false si le titre n'existe pas")
        void existsByTitle_shouldReturnFalse_whenTitleNotFound() {
            boolean exists = projectRepository.existsByTitle("Titre Inexistant");
            assertThat(exists).isFalse();
        }
    }

    @Nested
    @DisplayName("Opérations de mise à jour")
    class UpdateOperations {

        @Test
        @DisplayName("updateStatus — devrait mettre à jour le statut via @Query JPQL")
        void shouldUpdateStatusViaJPQL() {
            // WHEN — mise à jour directe via JPQL (sans charger l'entité)
            int updated = projectRepository.updateStatus(draftProject.getId(), ProjectStatus.IN_PROGRESS);

            // Flush + clear pour recharger depuis H2
            entityManager.flush();
            entityManager.clear();

            // THEN
            assertThat(updated).isEqualTo(1);
            Optional<Project> reloaded = projectRepository.findById(draftProject.getId());
            assertThat(reloaded).isPresent();
            assertThat(reloaded.get().getStatus()).isEqualTo(ProjectStatus.IN_PROGRESS);
        }
    }
}
```

---

## 7. Tests End-to-End avec Testcontainers

### 7.1 AbstractIntegrationTest.java — base partagée

```java
package com.company.projectmgmt.e2e;

import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Testcontainers;

/**
 * Classe abstraite partagée par tous les tests d'intégration E2E.
 *
 * Utilise le pattern Singleton pour partager un seul container PostgreSQL
 * entre toutes les classes de test qui étendent cette classe.
 * Cela améliore considérablement les performances des tests (démarrage unique du container).
 *
 * @SpringBootTest charge le contexte Spring complet — tous les beans sont réels.
 * @AutoConfigureMockMvc configure MockMvc automatiquement.
 */
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
@Testcontainers
public abstract class AbstractIntegrationTest {

    /**
     * Container PostgreSQL partagé — static + withReuse(true) = une seule instance.
     * Le container démarre une seule fois et est réutilisé par toutes les classes de test.
     */
    static final PostgreSQLContainer<?> POSTGRES;

    static {
        POSTGRES = new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("projectmgmt_test")
            .withUsername("test_user")
            .withPassword("test_password")
            .withReuse(true); // Réutilise le container si il est déjà démarré
        POSTGRES.start();
    }

    /**
     * Configure les propriétés Spring avec les paramètres du container PostgreSQL.
     * Appelé une fois au démarrage du contexte Spring.
     *
     * @DynamicPropertySource permet de lier les propriétés aux valeurs dynamiques
     * du container (URL, port qui varient à chaque démarrage).
     */
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", POSTGRES::getJdbcUrl);
        registry.add("spring.datasource.username", POSTGRES::getUsername);
        registry.add("spring.datasource.password", POSTGRES::getPassword);
        registry.add("spring.jpa.hibernate.ddl-auto", () -> "create-drop");
        registry.add("spring.flyway.enabled", () -> "false");
        registry.add("spring.jpa.show-sql", () -> "true");
    }
}
```

### 7.2 ProjectE2ETest.java — test end-to-end complet

```java
package com.company.projectmgmt.e2e;

import com.company.projectmgmt.dto.*;
import com.company.projectmgmt.entity.ProjectStatus;
import com.company.projectmgmt.repository.ProjectRepository;
import com.company.projectmgmt.repository.TaskRepository;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.MediaType;
import org.springframework.test.annotation.Rollback;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.MvcResult;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDate;

import static org.assertj.core.api.Assertions.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/**
 * Tests End-to-End de l'API Projets.
 *
 * Ces tests utilisent :
 * - Un vrai container PostgreSQL (via AbstractIntegrationTest)
 * - Le contexte Spring complet (tous les beans réels)
 * - MockMvc pour simuler les requêtes HTTP
 *
 * Chaque test est @Transactional et @Rollback(true) pour garantir
 * l'indépendance des tests.
 *
 * Ce que ces tests vérifient que les tests unitaires ne peuvent pas vérifier :
 * - La persistance réelle en base de données PostgreSQL
 * - Les contraintes de la base de données (UNIQUE, NOT NULL, FK...)
 * - Le comportement Hibernate (lazy loading, cascades, etc.)
 * - La chaîne complète : HTTP → Controller → Service → Repository → PostgreSQL
 */
@DisplayName("Tests E2E — API Projets avec PostgreSQL")
@Transactional
class ProjectE2ETest extends AbstractIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private ProjectRepository projectRepository;

    @Autowired
    private TaskRepository taskRepository;

    @BeforeEach
    void cleanDatabase() {
        // Nettoyage avant chaque test pour garantir l'indépendance
        taskRepository.deleteAll();
        projectRepository.deleteAll();
    }

    // ================================================================
    // Flux CRUD complet
    // ================================================================

    @Test
    @DisplayName("Flux CRUD complet — créer, lire, modifier, supprimer un projet")
    void fullCrudFlow_shouldWorkEndToEnd() throws Exception {

        // ---- ÉTAPE 1 : CRÉATION ----
        CreateProjectRequest createRequest = new CreateProjectRequest(
            "Projet E2E Test",
            "Description complète du projet E2E",
            LocalDate.of(2024, 1, 1),
            LocalDate.of(2024, 12, 31)
        );

        // POST /api/projects
        MvcResult createResult = mockMvc.perform(post("/api/projects")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(createRequest)))
            .andDo(print())
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.title").value("Projet E2E Test"))
            .andExpect(jsonPath("$.status").value("DRAFT"))
            .andReturn();

        // Extraire l'ID du projet créé
        String createResponseJson = createResult.getResponse().getContentAsString();
        Long projectId = objectMapper.readTree(createResponseJson).get("id").asLong();
        assertThat(projectId).isPositive();

        // Vérification directe en base de données PostgreSQL
        assertThat(projectRepository.findById(projectId)).isPresent();
        assertThat(projectRepository.findById(projectId).get().getStatus())
            .isEqualTo(ProjectStatus.DRAFT);

        // ---- ÉTAPE 2 : LECTURE ----
        mockMvc.perform(get("/api/projects/" + projectId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(projectId))
            .andExpect(jsonPath("$.title").value("Projet E2E Test"))
            .andExpect(jsonPath("$.status").value("DRAFT"));

        // ---- ÉTAPE 3 : MODIFICATION ----
        UpdateProjectRequest updateRequest = new UpdateProjectRequest(
            "Projet E2E Test Modifié",
            "Description mise à jour"
        );

        mockMvc.perform(put("/api/projects/" + projectId)
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(updateRequest)))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.title").value("Projet E2E Test Modifié"));

        // Vérification en DB que la modification est bien persistée
        assertThat(projectRepository.findById(projectId).get().getTitle())
            .isEqualTo("Projet E2E Test Modifié");

        // ---- ÉTAPE 4 : CHANGEMENT DE STATUT ----
        mockMvc.perform(patch("/api/projects/" + projectId + "/status")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"status\": \"IN_PROGRESS\"}"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.status").value("IN_PROGRESS"));

        // ---- ÉTAPE 5 : SUPPRESSION — doit échouer car IN_PROGRESS ----
        mockMvc.perform(delete("/api/projects/" + projectId))
            .andExpect(status().isConflict());

        // Le projet doit toujours exister
        assertThat(projectRepository.existsById(projectId)).isTrue();
    }

    // ================================================================
    // Tests de contraintes de base de données
    // ================================================================

    @Test
    @DisplayName("devrait lever une erreur si le titre est déjà utilisé (contrainte UNIQUE)")
    void shouldReturnConflict_whenTitleAlreadyExists() throws Exception {
        // GIVEN — créer un premier projet
        CreateProjectRequest firstRequest = new CreateProjectRequest(
            "Titre Unique",
            "Premier projet",
            LocalDate.of(2024, 1, 1),
            LocalDate.of(2024, 12, 31)
        );
        mockMvc.perform(post("/api/projects")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(firstRequest)))
            .andExpect(status().isCreated());

        // WHEN — tenter de créer un second projet avec le même titre
        CreateProjectRequest duplicateRequest = new CreateProjectRequest(
            "Titre Unique",  // même titre
            "Deuxième projet",
            LocalDate.of(2024, 6, 1),
            LocalDate.of(2024, 12, 31)
        );

        // THEN — conflit dû à la contrainte UNIQUE en base PostgreSQL
        mockMvc.perform(post("/api/projects")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(duplicateRequest)))
            .andExpect(status().isConflict());

        // Un seul projet doit exister en base
        assertThat(projectRepository.count()).isEqualTo(1);
    }

    // ================================================================
    // Tests de filtrage et recherche
    // ================================================================

    @Test
    @DisplayName("GET /api/projects?status=IN_PROGRESS — devrait filtrer par statut")
    void shouldFilterProjectsByStatus() throws Exception {
        // GIVEN — insérer plusieurs projets avec différents statuts
        projectRepository.save(Project.builder()
            .title("Projet Draft").status(ProjectStatus.DRAFT)
            .startDate(LocalDate.now()).endDate(LocalDate.now().plusMonths(6)).build());
        projectRepository.save(Project.builder()
            .title("Projet Actif").status(ProjectStatus.IN_PROGRESS)
            .startDate(LocalDate.now()).endDate(LocalDate.now().plusMonths(6)).build());
        projectRepository.save(Project.builder()
            .title("Projet Terminé").status(ProjectStatus.COMPLETED)
            .startDate(LocalDate.now().minusMonths(6)).endDate(LocalDate.now()).build());

        // WHEN / THEN — filtrer uniquement les IN_PROGRESS
        mockMvc.perform(get("/api/projects").param("status", "IN_PROGRESS"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.length()").value(1))
            .andExpect(jsonPath("$[0].title").value("Projet Actif"));
    }

    // ================================================================
    // Tests de pagination
    // ================================================================

    @Test
    @DisplayName("GET /api/projects?page=0&size=2 — devrait paginer les résultats")
    void shouldPaginateResults() throws Exception {
        // GIVEN — créer 5 projets
        for (int i = 1; i <= 5; i++) {
            projectRepository.save(Project.builder()
                .title("Projet " + i)
                .status(ProjectStatus.DRAFT)
                .startDate(LocalDate.now())
                .endDate(LocalDate.now().plusMonths(i))
                .build());
        }

        // WHEN / THEN — première page avec 2 éléments
        mockMvc.perform(get("/api/projects")
                .param("page", "0")
                .param("size", "2"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.content.length()").value(2))
            .andExpect(jsonPath("$.totalElements").value(5))
            .andExpect(jsonPath("$.totalPages").value(3))
            .andExpect(jsonPath("$.first").value(true))
            .andExpect(jsonPath("$.last").value(false));
    }
}
```

---

## 8. Configuration JaCoCo — rapport de couverture

### 8.1 Lancer les tests et générer le rapport

```bash
# Lancer tous les tests + générer le rapport de couverture
mvn clean test jacoco:report

# Le rapport HTML est disponible dans :
# target/site/jacoco/index.html

# Vérifier que le seuil de 80% est atteint (échoue si < 80%)
mvn clean verify
```

### 8.2 Exclure les classes du calcul de couverture

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <configuration>
        <excludes>
            <!-- Exclure les classes de configuration -->
            <exclude>com/company/projectmgmt/config/**</exclude>
            <!-- Exclure les entités JPA (getters/setters Lombok) -->
            <exclude>com/company/projectmgmt/entity/**</exclude>
            <!-- Exclure les DTOs -->
            <exclude>com/company/projectmgmt/dto/**</exclude>
            <!-- Exclure la classe principale -->
            <exclude>com/company/projectmgmt/ProjectMgmtApplication.class</exclude>
        </excludes>
    </configuration>
</plugin>
```

---

## 9. Checklist du projet

Avant de valider votre projet, vérifiez les points suivants :

### Tests unitaires
- [ ] Tous les services ont une classe de test correspondante
- [ ] Chaque méthode publique a au moins un test de succès et un test d'erreur
- [ ] Les mocks sont utilisés correctement (`@Mock`, `@InjectMocks`, `@ExtendWith`)
- [ ] Le pattern Given-When-Then est respecté dans tous les tests
- [ ] Les noms des tests suivent la convention `method_state_expectedBehavior`

### Tests Controller (@WebMvcTest)
- [ ] Tous les endpoints sont testés (GET, POST, PUT, DELETE)
- [ ] Les codes HTTP sont vérifiés (200, 201, 204, 400, 404, 409)
- [ ] La validation Bean Validation est testée (400 pour données invalides)
- [ ] La sérialisation JSON est vérifiée avec `jsonPath`
- [ ] Les headers de réponse sont vérifiés (Location pour les créations)

### Tests Repository (@DataJpaTest)
- [ ] Les méthodes derived sont testées
- [ ] Les requêtes @Query (JPQL) sont testées
- [ ] Les contraintes de base de données sont testées
- [ ] Le `TestEntityManager` est utilisé pour insérer les données de test

### Tests E2E (Testcontainers)
- [ ] Le container PostgreSQL est configuré avec `@DynamicPropertySource`
- [ ] Un flux CRUD complet est testé de bout en bout
- [ ] La persistance réelle en base de données est vérifiée
- [ ] Les tests sont indépendants (`@BeforeEach` nettoie la base)

### Couverture de code
- [ ] `mvn verify` passe (seuil de 80% atteint)
- [ ] Les classes exclues de la couverture sont justifiées
- [ ] Le rapport JaCoCo `target/site/jacoco/index.html` est généré

---

## 10. Commandes utiles

```bash
# Lancer uniquement les tests unitaires (tag "unit")
mvn test -Dgroups=unit

# Lancer uniquement les tests d'intégration
mvn test -Dgroups=integration

# Lancer tous les tests avec le rapport de couverture
mvn clean verify

# Lancer un test spécifique
mvn test -Dtest=ProjectServiceTest

# Lancer une méthode de test spécifique
mvn test -Dtest=ProjectServiceTest#shouldCreateProject_withDraftStatusByDefault

# Générer uniquement le rapport JaCoCo (après mvn test)
mvn jacoco:report

# Vérifier le seuil de couverture
mvn jacoco:check
```

---

*Fin du Projet — Module 06 : Tests Backend Java avec Spring Boot*
