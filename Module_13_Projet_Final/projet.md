# Module 13 — Projet Final : HRConnect
## Plateforme de Gestion des Ressources Humaines

---

## Objectifs pédagogiques

Ce projet final mobilise **l'ensemble des compétences** acquises durant la formation :

| Compétence | Module source |
|---|---|
| Java 17 (Records, Streams, Optional) | Module 01 |
| Spring Boot, Lombok, MapStruct | Module 02 |
| Spring Data JPA, Flyway, Validation | Module 03 |
| Spring Security, JWT | Module 04 |
| API REST, OpenAPI, GlobalExceptionHandler | Module 05 |
| JUnit 5, Mockito, Testcontainers | Module 06 |
| Angular 21, RxJS, Services, HttpClient | Module 07 |
| NgRx/Signals, Reactive Forms, Router, Interceptors | Module 08 |
| Bootstrap 5, Angular Material | Module 09 |
| Cypress E2E | Module 10 |
| Git, Gitflow | Module 11 |
| Docker, Docker Compose, Jenkins, SonarQube | Module 12 |

---

## Architecture technique

```
┌─────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │ Jenkins  │  │SonarQube │  │  Nginx   │  │  Pg DB │  │
│  │  CI/CD   │  │ Quality  │  │  Proxy   │  │  5432  │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘  │
└─────────────────────────────────────────────────────────┘
         │                              │
┌────────▼──────┐              ┌────────▼──────┐
│   FRONTEND    │   HTTP/JSON  │   BACKEND     │
│  Angular 21   │◄────────────►│  Spring Boot  │
│  Port 4200    │              │  Port 8080    │
└───────────────┘              └───────────────┘
```

---

## Section 1 : Modèle de données

### Diagramme ERD (ASCII)

```
USERS                    ROLES
─────────                ─────────
id (PK)        ┌────────►id (PK)
username       │         name (ENUM: ADMIN, RH, MANAGER, EMPLOYEE)
email          │
password       │    USER_ROLES (jointure)
role_id ───────┘    ─────────────
                    user_id (FK)
                    role_id (FK)

DEPARTMENTS              EMPLOYEES
───────────              ──────────
id (PK)         ┌───────►id (PK)
name            │        first_name
description     │        last_name
manager_id ─────┤        email (UNIQUE)
                │        phone
                │        hire_date
                │        department_id (FK)──► DEPARTMENTS
                │        position
                │        manager_id (FK) ──► EMPLOYEES (self-ref)
                │        salary
                └──────  status (ENUM: ACTIVE, INACTIVE, ON_LEAVE)

LEAVE_REQUESTS           PERFORMANCE_REVIEWS
──────────────           ───────────────────
id (PK)                  id (PK)
employee_id (FK)         employee_id (FK)
start_date               reviewer_id (FK)
end_date                 review_period
type (ENUM)              score (1-5)
status (ENUM)            comments
reason                   created_at
approved_by (FK)
created_at
```

---

## Section 2 : Backend Spring Boot

### 2.1 Structure des packages

```
src/main/java/com/hrconnect/
├── HrConnectApplication.java
├── config/
│   ├── SecurityConfig.java
│   ├── OpenApiConfig.java
│   └── MapStructConfig.java
├── entity/
│   ├── Employee.java
│   ├── Department.java
│   ├── LeaveRequest.java
│   ├── PerformanceReview.java
│   └── User.java
├── enums/
│   ├── EmployeeStatus.java
│   ├── LeaveType.java
│   └── LeaveStatus.java
├── dto/
│   ├── employee/
│   │   ├── EmployeeDTO.java
│   │   ├── EmployeeCreateDTO.java
│   │   └── EmployeeUpdateDTO.java
│   ├── auth/
│   │   ├── LoginRequest.java
│   │   └── AuthResponse.java
│   └── common/
│       └── ApiResponse.java
├── mapper/
│   ├── EmployeeMapper.java
│   └── LeaveRequestMapper.java
├── repository/
│   ├── EmployeeRepository.java
│   ├── DepartmentRepository.java
│   └── LeaveRequestRepository.java
├── service/
│   ├── EmployeeService.java
│   ├── impl/EmployeeServiceImpl.java
│   ├── LeaveRequestService.java
│   └── impl/LeaveRequestServiceImpl.java
├── controller/
│   ├── AuthController.java
│   ├── EmployeeController.java
│   └── LeaveRequestController.java
├── security/
│   ├── JwtService.java
│   ├── JwtAuthenticationFilter.java
│   └── UserDetailsServiceImpl.java
└── exception/
    ├── ResourceNotFoundException.java
    ├── BusinessException.java
    └── GlobalExceptionHandler.java
```

### 2.2 Entité Employee (code complet annoté)

```java
package com.hrconnect.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;
import com.hrconnect.enums.EmployeeStatus;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;

@Entity                          // Marque la classe comme entité JPA → table en base
@Table(name = "employees",       // Nom explicite de la table (bonne pratique)
    uniqueConstraints = {
        @UniqueConstraint(columnNames = "email", name = "uk_employee_email")
    })
@Getter                          // Lombok : génère tous les getters
@Setter                          // Lombok : génère tous les setters
@NoArgsConstructor               // Lombok : constructeur sans argument (requis par JPA)
@AllArgsConstructor              // Lombok : constructeur avec tous les arguments
@Builder                         // Lombok : pattern Builder (Employee.builder().firstName("John").build())
@ToString(exclude = {"manager", "subordinates", "leaveRequests"}) // Évite les boucles infinies
@EqualsAndHashCode(of = "id")    // Basé uniquement sur l'id pour éviter les problèmes avec les proxies Hibernate
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // Auto-increment PostgreSQL (SERIAL)
    private Long id;

    @Column(name = "first_name",
            nullable = false,    // Contrainte NOT NULL en base
            length = 50)         // VARCHAR(50)
    private String firstName;

    @Column(name = "last_name", nullable = false, length = 50)
    private String lastName;

    @Column(unique = true,       // Contrainte UNIQUE en base
            nullable = false,
            length = 100)
    private String email;

    @Column(length = 20)
    private String phone;

    @Column(name = "hire_date", nullable = false)
    private LocalDate hireDate;

    @ManyToOne(fetch = FetchType.LAZY)  // LAZY : ne charge pas le département sauf si accédé (évite N+1)
    @JoinColumn(name = "department_id", // Nom de la colonne FK
                foreignKey = @ForeignKey(name = "fk_employee_department"))
    private Department department;

    @Column(nullable = false, length = 100)
    private String position;

    // Auto-référence : un employé peut avoir un manager qui est aussi un Employee
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "manager_id",
                foreignKey = @ForeignKey(name = "fk_employee_manager"))
    private Employee manager;

    // Liste des subordonnés (relation inverse de manager)
    @OneToMany(mappedBy = "manager", // "manager" = nom du champ dans Employee (côté propriétaire)
               fetch = FetchType.LAZY,
               cascade = CascadeType.NONE) // Ne pas cascader : supprimer un manager ne supprime pas ses employés
    private List<Employee> subordinates;

    @Column(precision = 10, scale = 2) // DECIMAL(10,2) pour les montants
    private BigDecimal salary;

    @Enumerated(EnumType.STRING)  // Stocke "ACTIVE" en base (pas 0/1) → plus lisible et résistant aux reordering
    @Column(nullable = false, length = 20)
    private EmployeeStatus status = EmployeeStatus.ACTIVE;

    // Auditing automatique : rempli par Hibernate à la création
    @CreationTimestamp
    @Column(name = "created_at", updatable = false) // updatable=false : jamais mis à jour après création
    private LocalDateTime createdAt;

    // Auditing automatique : mis à jour à chaque modification
    @UpdateTimestamp
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    // Relation inverse : les demandes de congé de cet employé
    @OneToMany(mappedBy = "employee",
               fetch = FetchType.LAZY,
               cascade = CascadeType.ALL,      // Supprimer l'employé supprime ses demandes
               orphanRemoval = true)           // Si retiré de la liste → supprimé en base
    private List<LeaveRequest> leaveRequests;

    // Méthode utilitaire : nom complet
    public String getFullName() {
        return firstName + " " + lastName;
    }
}
```

### 2.3 Entité LeaveRequest

```java
@Entity
@Table(name = "leave_requests")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class LeaveRequest {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false) // optional=false → NOT NULL + optimisation SQL
    @JoinColumn(name = "employee_id", nullable = false,
                foreignKey = @ForeignKey(name = "fk_leave_employee"))
    private Employee employee;

    @Column(name = "start_date", nullable = false)
    private LocalDate startDate;

    @Column(name = "end_date", nullable = false)
    private LocalDate endDate;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 30)
    private LeaveType type; // ANNUAL, SICK, MATERNITY, PATERNITY, UNPAID

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private LeaveStatus status = LeaveStatus.PENDING; // PENDING, APPROVED, REJECTED, CANCELLED

    @Column(length = 500)
    private String reason;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "approved_by",
                foreignKey = @ForeignKey(name = "fk_leave_approver"))
    private Employee approvedBy;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    // Méthode métier : calcule le nombre de jours ouvrables
    public long getWorkingDays() {
        return startDate.datesUntil(endDate.plusDays(1))
            .filter(d -> d.getDayOfWeek().getValue() < 6) // Exclut samedi (6) et dimanche (7)
            .count();
    }
}
```

### 2.4 DTOs et MapStruct

```java
// DTO de lecture (réponse API)
public record EmployeeDTO(
    Long id,
    String firstName,
    String lastName,
    String email,
    String phone,
    LocalDate hireDate,
    String departmentName,
    String position,
    String managerName,
    BigDecimal salary,
    String status,
    LocalDateTime createdAt
) {}

// DTO de création (corps de la requête POST)
public record EmployeeCreateDTO(
    @NotBlank(message = "Le prénom est obligatoire")
    @Size(max = 50, message = "Le prénom ne peut pas dépasser 50 caractères")
    String firstName,

    @NotBlank(message = "Le nom est obligatoire")
    @Size(max = 50)
    String lastName,

    @NotBlank @Email(message = "Format d'email invalide")
    String email,

    @Pattern(regexp = "^[+]?[0-9]{10,15}$", message = "Format de téléphone invalide")
    String phone,

    @NotNull(message = "La date d'embauche est obligatoire")
    @PastOrPresent(message = "La date d'embauche ne peut pas être dans le futur")
    LocalDate hireDate,

    @NotNull Long departmentId,
    @NotBlank String position,
    Long managerId, // Optionnel
    @PositiveOrZero BigDecimal salary
) {}

// MapStruct Mapper
@Mapper(componentModel = "spring",   // Enregistré comme bean Spring (@Component)
        unmappedTargetPolicy = ReportingPolicy.IGNORE) // Ignore les champs non mappés
public interface EmployeeMapper {

    // Spring injectera automatiquement DepartmentRepository pour la conversion d'ID en entité
    @Mapping(source = "department.name", target = "departmentName") // Champ imbriqué
    @Mapping(source = "manager",
             target = "managerName",
             qualifiedByName = "managerToName")   // Méthode de mapping nommée
    EmployeeDTO toDTO(Employee employee);

    List<EmployeeDTO> toDTOList(List<Employee> employees);

    // Pour la création : ignore les champs gérés par le système
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "leaveRequests", ignore = true)
    @Mapping(target = "subordinates", ignore = true)
    @Mapping(target = "status", constant = "ACTIVE")         // Valeur constante
    @Mapping(target = "department", ignore = true)           // Géré dans le service
    @Mapping(target = "manager", ignore = true)
    Employee toEntity(EmployeeCreateDTO dto);

    // Méthode nommée pour mapper un manager en son nom complet
    @Named("managerToName")
    default String managerToName(Employee manager) {
        return manager != null ? manager.getFullName() : null;
    }
}
```

### 2.5 Repository avec requêtes personnalisées

```java
@Repository
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    // Query method par convention de nommage
    Optional<Employee> findByEmail(String email);

    // Vérification d'existence (plus efficace que findBy + isPresent)
    boolean existsByEmail(String email);

    // Recherche par département avec pagination
    Page<Employee> findByDepartmentId(Long departmentId, Pageable pageable);

    // Recherche par statut
    List<Employee> findByStatus(EmployeeStatus status);

    // Recherche par manager
    List<Employee> findByManagerId(Long managerId);

    // JPQL : recherche full-text sur prénom, nom, email
    @Query("""
        SELECT e FROM Employee e
        WHERE LOWER(e.firstName) LIKE LOWER(CONCAT('%', :search, '%'))
           OR LOWER(e.lastName)  LIKE LOWER(CONCAT('%', :search, '%'))
           OR LOWER(e.email)     LIKE LOWER(CONCAT('%', :search, '%'))
        ORDER BY e.lastName, e.firstName
        """)
    Page<Employee> searchEmployees(@Param("search") String search, Pageable pageable);

    // JPQL avec JOIN FETCH pour éviter le problème N+1
    @Query("""
        SELECT e FROM Employee e
        LEFT JOIN FETCH e.department d
        LEFT JOIN FETCH e.manager m
        WHERE e.id = :id
        """)
    Optional<Employee> findByIdWithDetails(@Param("id") Long id);

    // Statistiques : nombre d'employés par département
    @Query("""
        SELECT d.name, COUNT(e)
        FROM Employee e
        JOIN e.department d
        GROUP BY d.name
        ORDER BY COUNT(e) DESC
        """)
    List<Object[]> countByDepartment();

    // Requête de mise à jour groupée (sans charger toutes les entités)
    @Modifying                    // Indique que c'est une requête d'écriture
    @Transactional                // Requiert une transaction active
    @Query("UPDATE Employee e SET e.status = :status WHERE e.department.id = :deptId")
    int updateStatusByDepartment(@Param("status") EmployeeStatus status,
                                  @Param("deptId") Long departmentId);
}
```

### 2.6 Service

```java
public interface EmployeeService {
    EmployeeDTO findById(Long id);
    Page<EmployeeDTO> findAll(Pageable pageable);
    Page<EmployeeDTO> search(String query, Pageable pageable);
    EmployeeDTO create(EmployeeCreateDTO dto);
    EmployeeDTO update(Long id, EmployeeUpdateDTO dto);
    void delete(Long id);
    List<EmployeeDTO> findByDepartment(Long departmentId);
}

@Service
@RequiredArgsConstructor  // Lombok : injecte par constructeur (meilleure pratique vs @Autowired)
@Slf4j                    // Lombok : injecte un logger SLF4J → log.info(), log.error(), etc.
@Transactional(readOnly = true) // Par défaut, toutes les méthodes sont en lecture seule (optimisation)
public class EmployeeServiceImpl implements EmployeeService {

    private final EmployeeRepository employeeRepository;
    private final DepartmentRepository departmentRepository;
    private final EmployeeMapper employeeMapper;

    @Override
    public EmployeeDTO findById(Long id) {
        log.debug("Recherche de l'employé avec l'id : {}", id);
        // findByIdWithDetails charge le département et le manager en une seule requête SQL (JOIN FETCH)
        return employeeRepository.findByIdWithDetails(id)
            .map(employeeMapper::toDTO)
            // Si absent → lance ResourceNotFoundException → capturée par GlobalExceptionHandler → 404
            .orElseThrow(() -> new ResourceNotFoundException("Employé", "id", id));
    }

    @Override
    public Page<EmployeeDTO> findAll(Pageable pageable) {
        return employeeRepository.findAll(pageable)
            .map(employeeMapper::toDTO);
    }

    @Override
    @Transactional  // Override : cette méthode est en lecture/écriture
    public EmployeeDTO create(EmployeeCreateDTO dto) {
        log.info("Création d'un nouvel employé : {}", dto.email());

        // Règle métier : email unique
        if (employeeRepository.existsByEmail(dto.email())) {
            throw new BusinessException("Un employé avec l'email " + dto.email() + " existe déjà");
        }

        Employee employee = employeeMapper.toEntity(dto);

        // Résolution de l'entité département (l'ID → entité)
        Department department = departmentRepository.findById(dto.departmentId())
            .orElseThrow(() -> new ResourceNotFoundException("Département", "id", dto.departmentId()));
        employee.setDepartment(department);

        // Résolution du manager (optionnel)
        if (dto.managerId() != null) {
            Employee manager = employeeRepository.findById(dto.managerId())
                .orElseThrow(() -> new ResourceNotFoundException("Manager", "id", dto.managerId()));
            employee.setManager(manager);
        }

        Employee saved = employeeRepository.save(employee);
        log.info("Employé créé avec succès, id : {}", saved.getId());
        return employeeMapper.toDTO(saved);
    }

    @Override
    @Transactional
    public void delete(Long id) {
        Employee employee = employeeRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Employé", "id", id));

        // Règle métier : ne pas supprimer un manager actif
        if (!employee.getSubordinates().isEmpty()) {
            throw new BusinessException(
                "Impossible de supprimer un manager ayant des subordonnés actifs. " +
                "Réassignez d'abord leurs " + employee.getSubordinates().size() + " subordonné(s)."
            );
        }

        employeeRepository.delete(employee);
        log.info("Employé id={} supprimé", id);
    }
}
```

### 2.7 Controller REST

```java
@RestController
@RequestMapping("/api/v1/employees")
@RequiredArgsConstructor
@Slf4j
@Tag(name = "Employees", description = "API de gestion des employés")   // Swagger : groupe les endpoints
public class EmployeeController {

    private final EmployeeService employeeService;

    @GetMapping
    @PreAuthorize("hasAnyRole('ADMIN', 'RH', 'MANAGER')")  // Sécurité : liste accessible aux RH et managers
    @Operation(summary = "Liste paginée des employés",
               description = "Retourne les employés paginés et triables")
    @ApiResponse(responseCode = "200", description = "Liste retournée avec succès")
    public ResponseEntity<Page<EmployeeDTO>> findAll(
        @PageableDefault(size = 20, sort = "lastName") Pageable pageable) {
        return ResponseEntity.ok(employeeService.findAll(pageable));
    }

    @GetMapping("/{id}")
    @PreAuthorize("hasAnyRole('ADMIN', 'RH', 'MANAGER') or @securityService.isCurrentUser(#id)")
    @Operation(summary = "Détail d'un employé")
    @ApiResponse(responseCode = "404", description = "Employé non trouvé")
    public ResponseEntity<EmployeeDTO> findById(
        @PathVariable @Positive Long id) {
        return ResponseEntity.ok(employeeService.findById(id));
    }

    @GetMapping("/search")
    @PreAuthorize("hasAnyRole('ADMIN', 'RH')")
    public ResponseEntity<Page<EmployeeDTO>> search(
        @RequestParam @NotBlank String q,
        @PageableDefault(size = 20) Pageable pageable) {
        return ResponseEntity.ok(employeeService.search(q, pageable));
    }

    @PostMapping
    @PreAuthorize("hasRole('RH')")         // Seul le RH peut créer un employé
    @ResponseStatus(HttpStatus.CREATED)    // Retourne 201 Created
    @Operation(summary = "Créer un employé")
    @ApiResponse(responseCode = "201", description = "Employé créé")
    @ApiResponse(responseCode = "400", description = "Données invalides")
    @ApiResponse(responseCode = "409", description = "Email déjà utilisé")
    public ResponseEntity<EmployeeDTO> create(
        @RequestBody @Valid EmployeeCreateDTO dto) {  // @Valid déclenche la validation Bean Validation
        EmployeeDTO created = employeeService.create(dto);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(created.id())
            .toUri();
        return ResponseEntity.created(location).body(created); // Header Location + 201
    }

    @PutMapping("/{id}")
    @PreAuthorize("hasRole('RH')")
    public ResponseEntity<EmployeeDTO> update(
        @PathVariable @Positive Long id,
        @RequestBody @Valid EmployeeUpdateDTO dto) {
        return ResponseEntity.ok(employeeService.update(id, dto));
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")      // Seul l'admin peut supprimer
    @ResponseStatus(HttpStatus.NO_CONTENT) // 204 No Content
    public ResponseEntity<Void> delete(@PathVariable @Positive Long id) {
        employeeService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 2.8 GlobalExceptionHandler

```java
@RestControllerAdvice  // = @ControllerAdvice + @ResponseBody → réponses JSON automatiques
@Slf4j
public class GlobalExceptionHandler {

    // Classe de réponse d'erreur standard
    record ErrorResponse(
        LocalDateTime timestamp,
        int status,
        String error,
        String message,
        String path
    ) {
        static ErrorResponse of(HttpStatus status, String message, HttpServletRequest request) {
            return new ErrorResponse(
                LocalDateTime.now(), status.value(),
                status.getReasonPhrase(), message, request.getRequestURI()
            );
        }
    }

    // 404 : ressource non trouvée
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(
        ResourceNotFoundException ex, HttpServletRequest request) {
        log.warn("Ressource non trouvée : {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ErrorResponse.of(HttpStatus.NOT_FOUND, ex.getMessage(), request));
    }

    // 409 : règle métier violée
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusiness(
        BusinessException ex, HttpServletRequest request) {
        log.warn("Règle métier violée : {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(ErrorResponse.of(HttpStatus.CONFLICT, ex.getMessage(), request));
    }

    // 400 : validation échouée (@Valid)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidation(
        MethodArgumentNotValidException ex, HttpServletRequest request) {
        // Collecte tous les messages d'erreur par champ
        Map<String, String> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                fe -> Objects.requireNonNullElse(fe.getDefaultMessage(), "Valeur invalide"),
                (first, second) -> first // En cas de doublon, garder le premier
            ));

        return ResponseEntity.badRequest().body(Map.of(
            "timestamp", LocalDateTime.now(),
            "status", 400,
            "error", "Validation échouée",
            "fieldErrors", fieldErrors,
            "path", request.getRequestURI()
        ));
    }

    // 403 : accès refusé
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponse> handleAccessDenied(
        AccessDeniedException ex, HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
            .body(ErrorResponse.of(HttpStatus.FORBIDDEN,
                "Vous n'avez pas les droits pour effectuer cette action", request));
    }

    // 500 : erreur inattendue (filet de sécurité)
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneric(
        Exception ex, HttpServletRequest request) {
        log.error("Erreur inattendue", ex); // Log complet avec stack trace
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ErrorResponse.of(HttpStatus.INTERNAL_SERVER_ERROR,
                "Une erreur inattendue s'est produite. Veuillez contacter le support.", request));
    }
}
```

### 2.9 Migrations Flyway

```sql
-- V1__create_tables.sql
CREATE TABLE departments (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(500),
    manager_id  BIGINT,  -- FK ajoutée après création de employees
    created_at  TIMESTAMP DEFAULT NOW()
);

CREATE TABLE employees (
    id            BIGSERIAL PRIMARY KEY,
    first_name    VARCHAR(50)  NOT NULL,
    last_name     VARCHAR(50)  NOT NULL,
    email         VARCHAR(100) NOT NULL,
    phone         VARCHAR(20),
    hire_date     DATE NOT NULL,
    department_id BIGINT REFERENCES departments(id) ON DELETE SET NULL,
    position      VARCHAR(100) NOT NULL,
    manager_id    BIGINT REFERENCES employees(id) ON DELETE SET NULL,
    salary        DECIMAL(10, 2),
    status        VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at    TIMESTAMP DEFAULT NOW(),
    updated_at    TIMESTAMP DEFAULT NOW(),
    CONSTRAINT uk_employee_email UNIQUE (email),
    CONSTRAINT chk_employee_status CHECK (status IN ('ACTIVE', 'INACTIVE', 'ON_LEAVE'))
);

-- Ajout de la FK circulaire departments → employees
ALTER TABLE departments
    ADD CONSTRAINT fk_dept_manager FOREIGN KEY (manager_id) REFERENCES employees(id);

CREATE TABLE leave_requests (
    id           BIGSERIAL PRIMARY KEY,
    employee_id  BIGINT NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    start_date   DATE NOT NULL,
    end_date     DATE NOT NULL,
    type         VARCHAR(30) NOT NULL,
    status       VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    reason       VARCHAR(500),
    approved_by  BIGINT REFERENCES employees(id),
    created_at   TIMESTAMP DEFAULT NOW(),
    CONSTRAINT chk_leave_dates CHECK (end_date >= start_date),
    CONSTRAINT chk_leave_type   CHECK (type IN ('ANNUAL','SICK','MATERNITY','PATERNITY','UNPAID')),
    CONSTRAINT chk_leave_status CHECK (status IN ('PENDING','APPROVED','REJECTED','CANCELLED'))
);

-- Index pour les requêtes fréquentes
CREATE INDEX idx_employee_department ON employees(department_id);
CREATE INDEX idx_employee_manager    ON employees(manager_id);
CREATE INDEX idx_employee_status     ON employees(status);
CREATE INDEX idx_leave_employee      ON leave_requests(employee_id);
CREATE INDEX idx_leave_status        ON leave_requests(status);
```

```sql
-- V2__insert_test_data.sql
INSERT INTO departments (name, description) VALUES
    ('Engineering',  'Département technique'),
    ('RH',           'Ressources Humaines'),
    ('Finance',      'Direction financière'),
    ('Marketing',    'Marketing et communication');

INSERT INTO employees (first_name, last_name, email, phone, hire_date, department_id, position, salary, status)
VALUES
    ('Alice',  'Martin',  'alice.martin@hrconnect.com',  '0601010101', '2020-01-15', 1, 'Lead Developer', 65000, 'ACTIVE'),
    ('Bob',    'Dupont',  'bob.dupont@hrconnect.com',    '0602020202', '2019-03-01', 2, 'RH Manager',     55000, 'ACTIVE'),
    ('Claire', 'Petit',   'claire.petit@hrconnect.com',  '0603030303', '2021-06-01', 1, 'Developer',      48000, 'ACTIVE');

-- Mise à jour des managers de département
UPDATE departments SET manager_id = (SELECT id FROM employees WHERE email = 'alice.martin@hrconnect.com')
WHERE name = 'Engineering';
```

### 2.10 Tests Backend

```java
// Test unitaire du service
@ExtendWith(MockitoExtension.class)
class EmployeeServiceImplTest {

    @Mock  private EmployeeRepository employeeRepository;
    @Mock  private DepartmentRepository departmentRepository;
    @Mock  private EmployeeMapper employeeMapper;
    @InjectMocks private EmployeeServiceImpl employeeService;

    @Test
    @DisplayName("findById : retourne un DTO quand l'employé existe")
    void findById_whenEmployeeExists_returnsDTO() {
        // GIVEN
        Employee employee = Employee.builder().id(1L).firstName("Alice").build();
        EmployeeDTO dto = new EmployeeDTO(1L, "Alice", "Martin", "a@b.com",
            null, LocalDate.now(), "Engineering", "Dev", null, null, "ACTIVE", null);

        given(employeeRepository.findByIdWithDetails(1L)).willReturn(Optional.of(employee));
        given(employeeMapper.toDTO(employee)).willReturn(dto);

        // WHEN
        EmployeeDTO result = employeeService.findById(1L);

        // THEN
        assertThat(result).isNotNull();
        assertThat(result.firstName()).isEqualTo("Alice");
        verify(employeeRepository).findByIdWithDetails(1L);
    }

    @Test
    @DisplayName("findById : lance ResourceNotFoundException quand l'employé est absent")
    void findById_whenNotFound_throwsResourceNotFoundException() {
        given(employeeRepository.findByIdWithDetails(99L)).willReturn(Optional.empty());

        assertThatThrownBy(() -> employeeService.findById(99L))
            .isInstanceOf(ResourceNotFoundException.class)
            .hasMessageContaining("Employé");
    }

    @Test
    @DisplayName("create : lève BusinessException si l'email existe déjà")
    void create_whenEmailExists_throwsBusinessException() {
        EmployeeCreateDTO dto = new EmployeeCreateDTO(
            "Alice", "Martin", "alice@test.com", null,
            LocalDate.now(), 1L, "Dev", null, null);

        given(employeeRepository.existsByEmail("alice@test.com")).willReturn(true);

        assertThatThrownBy(() -> employeeService.create(dto))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("existe déjà");

        verify(employeeRepository, never()).save(any()); // save() ne doit JAMAIS être appelé
    }
}

// Test d'intégration avec Testcontainers
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class EmployeeIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
        .withDatabaseName("hrconnect_test")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource  // Injecte dynamiquement l'URL de la base de test dans le contexte Spring
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url",      postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired private TestRestTemplate restTemplate;
    @Autowired private EmployeeRepository employeeRepository;

    @Test
    void createEmployee_thenRetrieve_success() {
        EmployeeCreateDTO dto = new EmployeeCreateDTO(
            "Test", "User", "test.user@integration.com", null,
            LocalDate.of(2024, 1, 1), 1L, "Developer", null, BigDecimal.valueOf(50000));

        ResponseEntity<EmployeeDTO> response = restTemplate.postForEntity(
            "/api/v1/employees", dto, EmployeeDTO.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().email()).isEqualTo("test.user@integration.com");
    }
}
```

---

## Section 3 : Frontend Angular

### 3.1 Structure du projet Angular

```
src/app/
├── core/
│   ├── guards/
│   │   └── auth.guard.ts
│   ├── interceptors/
│   │   ├── jwt.interceptor.ts
│   │   └── error.interceptor.ts
│   ├── services/
│   │   └── auth.service.ts
│   └── models/
│       └── auth.model.ts
├── features/
│   ├── employees/
│   │   ├── employee-list/
│   │   ├── employee-form/
│   │   ├── employee-detail/
│   │   ├── employee.service.ts
│   │   ├── employee.model.ts
│   │   └── store/  (NgRx)
│   │       ├── employee.actions.ts
│   │       ├── employee.reducer.ts
│   │       ├── employee.selectors.ts
│   │       └── employee.effects.ts
│   ├── leaves/
│   └── dashboard/
├── shared/
│   ├── components/
│   │   ├── confirm-dialog/
│   │   └── data-table/
│   └── pipes/
└── app.routes.ts
```

### 3.2 NgRx Store — Employees

```typescript
// employee.actions.ts
import { createAction, props } from '@ngrx/store';
import { Employee, EmployeeCreateDTO } from '../employee.model';
import { PageResponse } from '../../../core/models/page.model';

// Charger la liste
export const loadEmployees = createAction(
  '[Employee List] Load Employees',
  props<{ page: number; size: number; search?: string }>()
);
export const loadEmployeesSuccess = createAction(
  '[Employee API] Load Employees Success',
  props<{ data: PageResponse<Employee> }>()
);
export const loadEmployeesFailure = createAction(
  '[Employee API] Load Employees Failure',
  props<{ error: string }>()
);

// Créer un employé
export const createEmployee = createAction(
  '[Employee Form] Create Employee',
  props<{ dto: EmployeeCreateDTO }>()
);
export const createEmployeeSuccess = createAction(
  '[Employee API] Create Employee Success',
  props<{ employee: Employee }>()
);
export const createEmployeeFailure = createAction(
  '[Employee API] Create Employee Failure',
  props<{ error: string }>()
);

// Supprimer
export const deleteEmployee = createAction(
  '[Employee List] Delete Employee',
  props<{ id: number }>()
);

// employee.reducer.ts
export interface EmployeeState {
  employees: Employee[];
  totalElements: number;
  loading: boolean;
  error: string | null;
  selectedEmployee: Employee | null;
}

const initialState: EmployeeState = {
  employees: [],
  totalElements: 0,
  loading: false,
  error: null,
  selectedEmployee: null
};

export const employeeReducer = createReducer(
  initialState,
  on(loadEmployees, state => ({ ...state, loading: true, error: null })),
  on(loadEmployeesSuccess, (state, { data }) => ({
    ...state,
    loading: false,
    employees: data.content,
    totalElements: data.totalElements
  })),
  on(loadEmployeesFailure, (state, { error }) => ({
    ...state, loading: false, error
  })),
  on(createEmployeeSuccess, (state, { employee }) => ({
    ...state,
    employees: [employee, ...state.employees],
    totalElements: state.totalElements + 1
  }))
);

// employee.effects.ts
@Injectable()
export class EmployeeEffects {
  loadEmployees$ = createEffect(() =>
    this.actions$.pipe(
      ofType(loadEmployees),
      switchMap(({ page, size, search }) =>     // switchMap annule la requête précédente si nouvelle action
        this.employeeService.findAll(page, size, search).pipe(
          map(data => loadEmployeesSuccess({ data })),
          catchError(error => of(loadEmployeesFailure({ error: error.message })))
        )
      )
    )
  );

  createEmployee$ = createEffect(() =>
    this.actions$.pipe(
      ofType(createEmployee),
      exhaustMap(({ dto }) =>                   // exhaustMap ignore les nouvelles actions pendant le traitement
        this.employeeService.create(dto).pipe(
          tap(() => this.snackBar.open('Employé créé avec succès', 'Fermer', { duration: 3000 })),
          map(employee => createEmployeeSuccess({ employee })),
          catchError(error => of(createEmployeeFailure({ error: error.message })))
        )
      )
    )
  );

  constructor(
    private actions$: Actions,
    private employeeService: EmployeeService,
    private snackBar: MatSnackBar
  ) {}
}
```

### 3.3 Component Liste avec Angular Material

```typescript
@Component({
  selector: 'app-employee-list',
  standalone: true,
  imports: [
    CommonModule, MatTableModule, MatSortModule, MatPaginatorModule,
    MatButtonModule, MatIconModule, MatInputModule, MatFormFieldModule,
    ReactiveFormsModule, RouterLink
  ],
  template: `
    <mat-card>
      <mat-card-header>
        <mat-card-title>Employés</mat-card-title>
        <span class="spacer"></span>
        <button mat-raised-button color="primary" routerLink="/employees/new">
          <mat-icon>add</mat-icon> Nouvel employé
        </button>
      </mat-card-header>
      <mat-card-content>
        <!-- Barre de recherche réactive -->
        <mat-form-field appearance="outline" class="search-field">
          <mat-label>Rechercher</mat-label>
          <input matInput [formControl]="searchControl" placeholder="Nom, email...">
          <mat-icon matSuffix>search</mat-icon>
        </mat-form-field>

        <!-- Spinner de chargement -->
        @if (loading$ | async) {
          <mat-progress-bar mode="indeterminate"></mat-progress-bar>
        }

        <!-- Table Material -->
        <table mat-table [dataSource]="employees$ | async" matSort>

          <ng-container matColumnDef="name">
            <th mat-header-cell *matHeaderCellDef mat-sort-header>Nom</th>
            <td mat-cell *matCellDef="let emp">{{ emp.firstName }} {{ emp.lastName }}</td>
          </ng-container>

          <ng-container matColumnDef="email">
            <th mat-header-cell *matHeaderCellDef>Email</th>
            <td mat-cell *matCellDef="let emp">{{ emp.email }}</td>
          </ng-container>

          <ng-container matColumnDef="department">
            <th mat-header-cell *matHeaderCellDef>Département</th>
            <td mat-cell *matCellDef="let emp">{{ emp.departmentName }}</td>
          </ng-container>

          <ng-container matColumnDef="status">
            <th mat-header-cell *matHeaderCellDef>Statut</th>
            <td mat-cell *matCellDef="let emp">
              <span [class]="'badge badge-' + emp.status.toLowerCase()">{{ emp.status }}</span>
            </td>
          </ng-container>

          <ng-container matColumnDef="actions">
            <th mat-header-cell *matHeaderCellDef>Actions</th>
            <td mat-cell *matCellDef="let emp">
              <button mat-icon-button [routerLink]="['/employees', emp.id]" matTooltip="Voir">
                <mat-icon>visibility</mat-icon>
              </button>
              <button mat-icon-button [routerLink]="['/employees', emp.id, 'edit']" matTooltip="Modifier">
                <mat-icon>edit</mat-icon>
              </button>
              <button mat-icon-button color="warn" (click)="onDelete(emp)" matTooltip="Supprimer">
                <mat-icon>delete</mat-icon>
              </button>
            </td>
          </ng-container>

          <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
          <tr mat-row *matRowDef="let row; columns: displayedColumns;"></tr>
        </table>

        <mat-paginator [length]="totalElements$ | async"
                       [pageSize]="20"
                       [pageSizeOptions]="[10, 20, 50]">
        </mat-paginator>
      </mat-card-content>
    </mat-card>
  `
})
export class EmployeeListComponent implements OnInit, OnDestroy {

  displayedColumns = ['name', 'email', 'department', 'status', 'actions'];
  searchControl = new FormControl('');

  // Sélecteurs NgRx → observables
  employees$    = this.store.select(selectEmployees);
  loading$      = this.store.select(selectEmployeesLoading);
  totalElements$ = this.store.select(selectTotalElements);

  private destroy$ = new Subject<void>();

  constructor(
    private store: Store,
    private dialog: MatDialog
  ) {}

  ngOnInit(): void {
    // Chargement initial
    this.store.dispatch(loadEmployees({ page: 0, size: 20 }));

    // Recherche avec debounce → évite une requête par frappe
    this.searchControl.valueChanges.pipe(
      debounceTime(300),               // Attend 300ms d'inactivité
      distinctUntilChanged(),          // N'émet que si la valeur a changé
      takeUntil(this.destroy$)         // Se désabonne à la destruction du composant
    ).subscribe(search => {
      this.store.dispatch(loadEmployees({ page: 0, size: 20, search: search ?? '' }));
    });
  }

  onDelete(employee: Employee): void {
    const ref = this.dialog.open(ConfirmDialogComponent, {
      data: { message: `Supprimer ${employee.firstName} ${employee.lastName} ?` }
    });
    ref.afterClosed().pipe(
      filter(confirmed => confirmed),   // Filtre : agir uniquement si confirmé
      takeUntil(this.destroy$)
    ).subscribe(() => {
      this.store.dispatch(deleteEmployee({ id: employee.id }));
    });
  }

  ngOnDestroy(): void {
    this.destroy$.next();     // Signal de destruction pour takeUntil
    this.destroy$.complete(); // Libère les ressources du Subject
  }
}
```

### 3.4 Intercepteur JWT

```typescript
// jwt.interceptor.ts
export const jwtInterceptor: HttpInterceptorFn = (req, next) => {
  const authService = inject(AuthService);
  const token = authService.getToken();

  // N'ajoute le token que si on a un token ET qu'on appelle notre API
  if (token && req.url.startsWith(environment.apiUrl)) {
    req = req.clone({
      setHeaders: {
        Authorization: `Bearer ${token}`
        // Le token JWT permet au serveur d'identifier l'utilisateur sans session
      }
    });
  }

  return next(req);
};

// error.interceptor.ts
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  const snackBar = inject(MatSnackBar);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      switch (error.status) {
        case 401: // Non authentifié → rediriger vers login
          router.navigate(['/auth/login']);
          break;
        case 403: // Accès interdit
          snackBar.open('Accès non autorisé', 'Fermer', { duration: 4000 });
          router.navigate(['/forbidden']);
          break;
        case 0: // Pas de réseau
          snackBar.open('Impossible de contacter le serveur', 'Réessayer', { duration: 5000 });
          break;
        default:
          const message = error.error?.message || 'Une erreur est survenue';
          snackBar.open(message, 'Fermer', { duration: 4000 });
      }
      return throwError(() => error); // Propage l'erreur pour que les composants puissent y réagir
    })
  );
};
```

---

## Section 4 : Infrastructure

### 4.1 Dockerfile Backend (multi-stage)

```dockerfile
# ─── STAGE 1 : Build ───────────────────────────────────────────────────────────
# Image Maven avec JDK 17 pour compiler l'application
FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /app

# Copier uniquement le pom.xml d'abord → Docker cache cette layer
# Si seul le code change (pas les dépendances), Maven ne re-télécharge rien
COPY pom.xml .
RUN mvn dependency:go-offline -B   # Télécharge toutes les dépendances (-B = batch mode, sans interaction)

# Copier le code source APRÈS les dépendances (invalidation du cache optimisée)
COPY src ./src

# Compiler et créer le JAR (-DskipTests : les tests sont faits dans le pipeline CI)
RUN mvn package -DskipTests -B

# ─── STAGE 2 : Run ─────────────────────────────────────────────────────────────
# Image JRE légère (pas besoin du JDK complet en production)
FROM eclipse-temurin:17-jre-alpine

# Utilisateur non-root pour la sécurité (bonne pratique)
RUN addgroup -S hrconnect && adduser -S hrconnect -G hrconnect
USER hrconnect

WORKDIR /app

# Copier uniquement le JAR depuis le stage builder
COPY --from=builder /app/target/*.jar app.jar

# Port exposé (documentation, pas de publication automatique)
EXPOSE 8080

# Point d'entrée : lance le JAR Java
# -XX:+UseContainerSupport : adapte la JVM aux limites mémoire du container
ENTRYPOINT ["java", "-XX:+UseContainerSupport", "-XX:MaxRAMPercentage=75.0", "-jar", "app.jar"]
```

### 4.2 Dockerfile Frontend + nginx.conf

```dockerfile
# ─── STAGE 1 : Build Angular ───────────────────────────────────────────────────
FROM node:20-alpine AS builder

WORKDIR /app

# Copier package.json en premier pour le cache npm
COPY package*.json ./
RUN npm ci --legacy-peer-deps   # npm ci = installation reproductible depuis package-lock.json

COPY . .

# Build production optimisé (tree-shaking, minification, hash de fichiers)
RUN npm run build -- --configuration=production

# ─── STAGE 2 : Serve avec Nginx ────────────────────────────────────────────────
FROM nginx:1.25-alpine

# Copier les fichiers buildés dans le répertoire web de Nginx
COPY --from=builder /app/dist/hrconnect/browser /usr/share/nginx/html

# Configuration Nginx personnalisée
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
```

```nginx
# nginx.conf — Configuration pour Angular SPA
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Compression gzip pour les performances
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;

    # Headers de sécurité
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
    add_header X-XSS-Protection "1; mode=block";

    # Proxy vers le backend Spring Boot
    location /api/ {
        proxy_pass http://backend:8080;     # "backend" = nom du service dans docker-compose
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # SPA fallback : toutes les routes inconnues → index.html (Angular Router gère)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache statique pour les assets Angular (hashés → peuvent être mis en cache longtemps)
    location ~* \.(js|css|png|jpg|ico|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 4.3 Docker Compose complet

```yaml
# docker-compose.yml
version: '3.9'

services:
  # ── Base de données PostgreSQL ────────────────────────────────────────────────
  postgres:
    image: postgres:15-alpine
    container_name: hrconnect-postgres
    environment:
      POSTGRES_DB: hrconnect
      POSTGRES_USER: ${DB_USERNAME:-hrconnect}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-hrconnect123}
    volumes:
      - postgres_data:/var/lib/postgresql/data  # Volume nommé : persistance des données
    networks:
      - backend-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U hrconnect"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ── Backend Spring Boot ────────────────────────────────────────────────────────
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: hrconnect-backend
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/hrconnect
      SPRING_DATASOURCE_USERNAME: ${DB_USERNAME:-hrconnect}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD:-hrconnect123}
      JWT_SECRET: ${JWT_SECRET:-changeme_in_production_use_256bit_key}
      SPRING_PROFILES_ACTIVE: docker
    depends_on:
      postgres:
        condition: service_healthy    # Attend que PostgreSQL soit prêt avant de démarrer
    networks:
      - backend-net
      - frontend-net
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    restart: unless-stopped

  # ── Frontend Angular ────────────────────────────────────────────────────────────
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: hrconnect-frontend
    ports:
      - "80:80"                       # Seul service exposé à l'extérieur
    depends_on:
      backend:
        condition: service_healthy
    networks:
      - frontend-net
    restart: unless-stopped

  # ── SonarQube (analyse qualité) ────────────────────────────────────────────────
  sonarqube:
    image: sonarqube:10-community
    container_name: hrconnect-sonarqube
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://postgres:5432/sonarqube
      SONAR_JDBC_USERNAME: ${DB_USERNAME:-hrconnect}
      SONAR_JDBC_PASSWORD: ${DB_PASSWORD:-hrconnect123}
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_logs:/opt/sonarqube/logs
    ports:
      - "9000:9000"
    networks:
      - backend-net
    depends_on:
      - postgres
    profiles:
      - tools                          # docker-compose --profile tools up pour l'activer

volumes:
  postgres_data:
  sonarqube_data:
  sonarqube_logs:

networks:
  backend-net:    # Réseau isolé backend (postgres ↔ backend ↔ sonarqube)
  frontend-net:   # Réseau frontend (backend ↔ frontend/nginx)
```

### 4.4 Jenkinsfile CI/CD

```groovy
pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        IMAGE_BACKEND   = "${DOCKER_REGISTRY}/hrconnect-backend"
        IMAGE_FRONTEND  = "${DOCKER_REGISTRY}/hrconnect-frontend"
        IMAGE_TAG       = "${env.BUILD_NUMBER}"
        SONAR_URL       = 'http://sonarqube:9000'
    }

    tools {
        maven 'Maven 3.9'
        nodejs 'Node 20'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo "Branch: ${env.BRANCH_NAME} | Build: ${env.BUILD_NUMBER}"
            }
        }

        stage('Tests Backend') {
            steps {
                dir('backend') {
                    sh 'mvn test -B'
                }
            }
            post {
                always {
                    junit 'backend/target/surefire-reports/*.xml'     // Rapport JUnit dans Jenkins
                    jacoco(execPattern: 'backend/target/jacoco.exec')  // Rapport de couverture
                }
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests -B'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {    // 'SonarQube' = nom de la config Jenkins
                    dir('backend') {
                        sh 'mvn sonar:sonar -B'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true  // Échoue le build si Quality Gate KO
                }
            }
        }

        stage('Tests Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm test -- --watch=false --browsers=ChromeHeadless'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm run build -- --configuration=production'
                }
            }
        }

        stage('Docker Build & Push') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-registry-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh "docker login ${DOCKER_REGISTRY} -u ${DOCKER_USER} -p ${DOCKER_PASS}"
                    sh "docker build -t ${IMAGE_BACKEND}:${IMAGE_TAG} ./backend"
                    sh "docker build -t ${IMAGE_FRONTEND}:${IMAGE_TAG} ./frontend"
                    sh "docker push ${IMAGE_BACKEND}:${IMAGE_TAG}"
                    sh "docker push ${IMAGE_FRONTEND}:${IMAGE_TAG}"
                }
            }
        }

        stage('Deploy to Staging') {
            when { branch 'develop' }
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'staging-ssh-key',
                    keyFileVariable: 'SSH_KEY'
                )]) {
                    sh """
                        ssh -i ${SSH_KEY} -o StrictHostKeyChecking=no deploy@staging.hrconnect.com \\
                        'export IMAGE_TAG=${IMAGE_TAG} && \\
                         docker-compose pull && \\
                         docker-compose up -d --remove-orphans'
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Build ${env.BUILD_NUMBER} réussi !"
            // Notification Slack/Teams possible ici
        }
        failure {
            echo "Build ${env.BUILD_NUMBER} échoué."
        }
        always {
            cleanWs()  // Nettoyage de l'espace de travail Jenkins
        }
    }
}
```

---

## Section 5 : Tests Cypress E2E

```typescript
// cypress/e2e/employees.cy.ts
describe('Gestion des Employés', () => {

  beforeEach(() => {
    // Commande personnalisée : login JWT automatique
    cy.login('admin@hrconnect.com', 'password123');
    cy.visit('/employees');
  });

  it('affiche la liste des employés', () => {
    cy.intercept('GET', '/api/v1/employees*', { fixture: 'employees.json' }).as('getEmployees');
    cy.wait('@getEmployees');

    cy.get('[data-cy="employee-table"]').should('be.visible');
    cy.get('[data-cy="employee-row"]').should('have.length.greaterThan', 0);
  });

  it('crée un nouvel employé', () => {
    cy.intercept('POST', '/api/v1/employees', { statusCode: 201, fixture: 'new-employee.json' }).as('createEmployee');

    cy.get('[data-cy="btn-new-employee"]').click();
    cy.url().should('include', '/employees/new');

    cy.get('[data-cy="input-firstname"]').type('Marie');
    cy.get('[data-cy="input-lastname"]').type('Curie');
    cy.get('[data-cy="input-email"]').type('marie.curie@hrconnect.com');
    cy.get('[data-cy="select-department"]').click();
    cy.get('mat-option').contains('Engineering').click();
    cy.get('[data-cy="input-position"]').type('Senior Developer');

    cy.get('[data-cy="btn-submit"]').click();
    cy.wait('@createEmployee');

    cy.get('[data-cy="snackbar"]').should('contain', 'Employé créé avec succès');
    cy.url().should('include', '/employees');
  });

  it('affiche une erreur si l\'email est invalide', () => {
    cy.get('[data-cy="btn-new-employee"]').click();
    cy.get('[data-cy="input-email"]').type('email-invalide');
    cy.get('[data-cy="input-firstname"]').click(); // Déclenche la validation

    cy.get('[data-cy="error-email"]').should('contain', 'Format d\'email invalide');
    cy.get('[data-cy="btn-submit"]').should('be.disabled');
  });
});

// cypress/support/commands.ts
Cypress.Commands.add('login', (email: string, password: string) => {
  cy.request('POST', '/api/v1/auth/login', { email, password })
    .then(response => {
      localStorage.setItem('access_token', response.body.token);
    });
});
```

---

## Section 6 : Checklist de livraison

### Backend
- [ ] Toutes les entités JPA créées avec annotations complètes
- [ ] Migrations Flyway V1 à V3 fonctionnelles
- [ ] CRUD complet pour Employee, Department, LeaveRequest
- [ ] Spring Security JWT opérationnel (register, login, refresh)
- [ ] Rôles ADMIN, RH, MANAGER, EMPLOYEE configurés
- [ ] GlobalExceptionHandler couvre tous les cas d'erreur
- [ ] Documentation OpenAPI complète (Swagger UI accessible)
- [ ] Tests unitaires avec couverture > 80% (rapport JaCoCo)
- [ ] Tests d'intégration avec Testcontainers PostgreSQL

### Frontend
- [ ] Authentification (login/logout, stockage JWT, refresh)
- [ ] Guard protège les routes nécessitant une authentification
- [ ] JWT Interceptor ajoute le token à chaque requête
- [ ] Error Interceptor gère les 401/403/500
- [ ] NgRx store configuré pour les employés
- [ ] Liste avec tri, pagination, recherche
- [ ] Formulaire création/édition avec validation
- [ ] Responsive design (mobile + desktop)

### DevOps
- [ ] Dockerfile backend multi-stage fonctionnel
- [ ] Dockerfile frontend + Nginx SPA routing fonctionnel
- [ ] docker-compose.yml démarre tous les services
- [ ] Jenkinsfile avec tous les stages CI/CD
- [ ] SonarQube Quality Gate configurée

---

## Grille d'évaluation

| Critère | Points |
|---|---|
| Modèle de données et migrations Flyway | 10 |
| API REST (conventions, codes HTTP, pagination) | 15 |
| Spring Security JWT + rôles | 15 |
| Qualité du code (clean code, SOLID, pas de code dupliqué) | 10 |
| Tests unitaires (Mockito, couverture > 80%) | 15 |
| Tests d'intégration (Testcontainers) | 10 |
| Frontend Angular (NgRx, Reactive Forms, Interceptors) | 15 |
| DevOps (Docker, docker-compose, pipeline Jenkins) | 10 |
| **Total** | **100** |
