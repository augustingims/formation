# Module 03 — Spring Data JPA, Flyway & Liquibase

> **Niveau** : Senior Fullstack Java/Angular  
> **Durée estimée** : 3 jours  
> **Prérequis** : Module 02 Spring Boot complété, SQL de base, notions de transactions

---

## Table des matières

1. [Objectifs pédagogiques](#1-objectifs-pédagogiques)
2. [JPA et Hibernate : concepts fondamentaux](#2-jpa-et-hibernate--concepts-fondamentaux)
3. [Cycle de vie des entités JPA](#3-cycle-de-vie-des-entités-jpa)
4. [Annotations de mapping JPA](#4-annotations-de-mapping-jpa)
5. [Relations entre entités](#5-relations-entre-entités)
6. [Spring Data JPA Repository](#6-spring-data-jpa-repository)
7. [Pagination et tri](#7-pagination-et-tri)
8. [Projections et interfaces](#8-projections-et-interfaces)
9. [Specifications (critères dynamiques)](#9-specifications-critères-dynamiques)
10. [Transactions](#10-transactions)
11. [Flyway : migrations de base de données](#11-flyway--migrations-de-base-de-données)
12. [Liquibase : alternative à Flyway](#12-liquibase--alternative-à-flyway)
13. [Validation des données](#13-validation-des-données)
14. [Gestion globale des exceptions](#14-gestion-globale-des-exceptions)
15. [Bonnes pratiques et patterns](#15-bonnes-pratiques-et-patterns)
16. [Exercices pratiques](#16-exercices-pratiques)

---

## 1. Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

- Comprendre le rôle de JPA, Hibernate et Spring Data dans l'accès aux données
- Maîtriser toutes les annotations JPA de mapping (entités, colonnes, relations)
- Expliquer et gérer le cycle de vie des entités JPA
- Utiliser Spring Data JPA pour créer des requêtes sans écrire de SQL
- Écrire des requêtes JPQL et SQL natives avec `@Query`
- Implémenter la pagination, le tri et les projections
- Configurer et utiliser Flyway pour les migrations de schéma
- Configurer et utiliser Liquibase comme alternative à Flyway
- Valider les données avec les annotations Bean Validation
- Centraliser la gestion des exceptions avec `@ControllerAdvice`
- Appliquer les bonnes pratiques pour éviter les problèmes N+1 et de performance

---

## 2. JPA et Hibernate : concepts fondamentaux

### 2.1 La chaîne de persistance Java

```
Votre code Java
      │
      ▼
   JPA API             ← Spécification (javax.persistence / jakarta.persistence)
      │                  Définit les contrats : EntityManager, @Entity, @Query...
      ▼
  Hibernate            ← Implémentation (la plus populaire)
      │                  Traduit les opérations JPA en SQL
      ▼
  JDBC API             ← API bas niveau Java pour les SGBD
      │
      ▼
Driver JDBC            ← Spécifique au SGBD (PostgreSQL, MySQL, Oracle...)
      │
      ▼
Base de données        ← PostgreSQL, MySQL, Oracle, H2...
```

**JPA** (Jakarta Persistence API) : spécification standard Java pour la persistance des objets.  
**Hibernate** : l'implémentation de référence de JPA utilisée par Spring Boot par défaut.  
**Spring Data JPA** : couche d'abstraction au-dessus de JPA/Hibernate qui simplifie encore plus l'accès aux données.

### 2.2 L'EntityManager

L'`EntityManager` est le composant central de JPA. C'est lui qui :
- Gère le contexte de persistance (cache de premier niveau)
- Exécute les opérations CRUD
- Gère les transactions
- Détecte les changements (dirty checking)

```java
// Usage direct de l'EntityManager (rarement nécessaire avec Spring Data)
@Repository
public class EmployeeCustomRepository {

    @PersistenceContext // Injecte l'EntityManager géré par Spring
    private EntityManager entityManager;

    public List<EmployeeEntity> findByCriteria(String firstName, String department) {
        // CriteriaBuilder : construction de requêtes typées (alternative à @Query)
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<EmployeeEntity> query = cb.createQuery(EmployeeEntity.class);
        Root<EmployeeEntity> root = query.from(EmployeeEntity.class);

        List<Predicate> predicates = new ArrayList<>();
        if (firstName != null) {
            predicates.add(cb.like(cb.lower(root.get("firstName")), "%" + firstName.toLowerCase() + "%"));
        }
        if (department != null) {
            predicates.add(cb.equal(root.get("department").get("name"), department));
        }

        query.where(predicates.toArray(new Predicate[0]));
        return entityManager.createQuery(query).getResultList();
    }
}
```

### 2.3 Contexte de persistance (Persistence Context)

Le contexte de persistance est un **cache de premier niveau** maintenu par l'`EntityManager` (ou la `Session` Hibernate). C'est un espace mémoire où vivent les entités "managed" (gérées).

**Comportement clé** :
1. Quand vous récupérez une entité (`findById`), elle entre dans le contexte
2. Toute modification de cette entité est **détectée automatiquement** (dirty checking)
3. À la fin de la transaction, Hibernate génère les `UPDATE` nécessaires sans appel explicite à `save()`

```java
@Transactional
public void updateSalary(Long id, BigDecimal newSalary) {
    EmployeeEntity employee = repository.findById(id)
        .orElseThrow(() -> new NotFoundException("Employé " + id));

    employee.setSalary(newSalary); // Modification de l'entité managed

    // PAS BESOIN de repository.save(employee) !
    // Hibernate détecte le changement et génère :
    // UPDATE employees SET salary = ? WHERE id = ?
    // automatiquement à la fin de la transaction
}
```

---

## 3. Cycle de vie des entités JPA

### 3.1 Les quatre états

```
                     new EmployeeEntity()
                             │
                             ▼
                    ┌─────────────────┐
                    │    TRANSIENT    │  L'objet existe en Java mais pas en BDD
                    │  (New / Detached│  Spring ne le connaît pas
                    │  après clear)   │
                    └────────┬────────┘
                             │ persist() / save()
                             ▼
                    ┌─────────────────┐
                    │    MANAGED      │  Spring Data JPA : repository.save() sur un nouvel objet
                    │  (Persistent)   │  Hibernate synchronise avec la BDD à la fin de la transaction
                    └────────┬────────┘
                   /         │         \
    remove()      /          │          \ detach() / clear() / close session
                 /           │           \
                ▼            │            ▼
    ┌────────────────┐       │   ┌─────────────────┐
    │    REMOVED     │       │   │    DETACHED     │  Existe en BDD mais plus géré
    │                │       │   │                 │  par le contexte de persistance
    └────────────────┘       │   └────────┬────────┘
                             │            │ merge() / save() sur objet existant
                             │            │
                             └────────────┘
```

### 3.2 Démonstration pratique

```java
@Service
@Transactional
public class EmployeeLifecycleDemo {

    private final EmployeeRepository repository;
    private final EntityManager em;

    public void demonstrateLifecycle() {

        // ── ÉTAT 1 : TRANSIENT ────────────────────────────────────────────────
        EmployeeEntity emp = new EmployeeEntity();
        emp.setFirstName("Jean");
        emp.setLastName("Dupont");
        emp.setEmail("jean.dupont@allianz.com");
        // emp n'est pas encore géré par JPA, pas en BDD
        System.out.println("Transient : " + emp.getId()); // null

        // ── ÉTAT 2 : MANAGED ─────────────────────────────────────────────────
        EmployeeEntity managed = repository.save(emp);
        // emp est maintenant dans le contexte de persistance
        // L'INSERT est planifié (ou exécuté selon le flush mode)
        System.out.println("Managed : " + managed.getId()); // 1 (généré par la BDD)

        // Modification sans save() explicite → détectée par dirty checking
        managed.setSalary(new BigDecimal("50000"));
        // À la fin de la transaction : UPDATE employees SET salary=50000 WHERE id=1

        // ── ÉTAT 3 : DETACHED ────────────────────────────────────────────────
        em.detach(managed);
        managed.setSalary(new BigDecimal("60000")); // Modification non tracée !

        // Pour re-persister :
        EmployeeEntity reattached = repository.save(managed); // merge() en interne
        // Génère : UPDATE employees SET salary=60000 WHERE id=1

        // ── ÉTAT 4 : REMOVED ─────────────────────────────────────────────────
        repository.delete(reattached);
        // Génère : DELETE FROM employees WHERE id=1
    }
}
```

---

## 4. Annotations de mapping JPA

### 4.1 `@Entity` et `@Table`

```java
@Entity // OBLIGATOIRE : marque la classe comme entité JPA
@Table(
    name = "employees",                 // Nom de la table SQL (défaut : nom de la classe)
    schema = "hr",                      // Schéma PostgreSQL (optionnel)
    catalog = "mydb",                   // Catalogue/Database (MySQL/SQL Server)
    uniqueConstraints = {
        @UniqueConstraint(
            name = "uk_emp_email",      // Nom explicite de la contrainte (bonne pratique)
            columnNames = {"email"}     // Colonnes impliquées
        ),
        @UniqueConstraint(
            name = "uk_emp_phone_dept",
            columnNames = {"phone", "department_id"} // Contrainte composite
        )
    },
    indexes = {
        @Index(name = "idx_emp_lastname", columnList = "last_name"),
        @Index(name = "idx_emp_dept", columnList = "department_id, status")
    }
)
public class EmployeeEntity { ... }
```

### 4.2 `@Id` et `@GeneratedValue`

```java
// Stratégie IDENTITY : recommandée pour PostgreSQL avec BIGSERIAL
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

// Stratégie SEQUENCE : plus performante pour les insertions en batch
@Id
@GeneratedValue(
    strategy = GenerationType.SEQUENCE,
    generator = "employee_seq"
)
@SequenceGenerator(
    name = "employee_seq",
    sequenceName = "employees_id_seq",    // Nom de la séquence en BDD
    allocationSize = 50                    // Réserve 50 IDs en mémoire (réduit les appels BDD)
)
private Long id;

// UUID (identifiant universel unique)
@Id
@GeneratedValue(strategy = GenerationType.UUID)
@Column(name = "id", updatable = false, nullable = false, columnDefinition = "UUID")
private UUID id;

// Clé naturelle (pas de génération automatique)
@Id
@Column(name = "employee_code", length = 10)
private String employeeCode; // Ex: "EMP-00042"
```

**Comparaison des stratégies :**

| Stratégie | SGBD | Performance INSERT | Performance SELECT | Portabilité |
|-----------|------|-------------------|-------------------|-------------|
| IDENTITY | PostgreSQL, MySQL | Bonne | Excellente | Moyenne |
| SEQUENCE | PostgreSQL, Oracle | Excellente (batch) | Excellente | Haute |
| TABLE | Tous | Mauvaise | Excellente | Totale |
| UUID | Tous | Bonne | Moindre (index) | Totale |

### 4.3 `@Column` en détail

```java
@Column(
    name = "email",                    // Nom de la colonne (défaut : nom du champ)
    nullable = false,                  // NOT NULL constraint
    unique = true,                     // UNIQUE constraint (préférer @UniqueConstraint sur @Table)
    length = 255,                      // Longueur VARCHAR (ignoré pour les types numériques)
    precision = 10,                    // Précision pour DECIMAL/NUMERIC (chiffres significatifs)
    scale = 2,                         // Echelle pour DECIMAL/NUMERIC (après la virgule)
    insertable = true,                 // Inclus dans les INSERT (true par défaut)
    updatable = false,                 // Exclu des UPDATE (utile pour created_at)
    columnDefinition = "VARCHAR(255) DEFAULT 'active'", // DDL custom (non portable)
    table = ""                         // Pour les héritages avec @SecondaryTable
)
private String email;
```

**Cas pratiques :**

```java
// Texte long (TEXT en PostgreSQL)
@Column(columnDefinition = "TEXT")
private String description;

// JSON (PostgreSQL spécifique)
@Column(columnDefinition = "jsonb")
private String metadata;

// Timestamp avec timezone
@Column(columnDefinition = "TIMESTAMP WITH TIME ZONE")
private ZonedDateTime createdAt;

// Champ calculé (non mappé sur une colonne)
@Transient // Ignoré par JPA, calculé en Java
private String fullName;

public String getFullName() {
    return firstName + " " + lastName;
}
```

### 4.4 `@CreationTimestamp` et `@UpdateTimestamp`

```java
// Option 1 : Annotations Hibernate (simples et directes)
@CreationTimestamp
@Column(name = "created_at", updatable = false, nullable = false)
private LocalDateTime createdAt;

@UpdateTimestamp
@Column(name = "updated_at", nullable = false)
private LocalDateTime updatedAt;

// Option 2 : JPA standard avec @PrePersist et @PreUpdate
@Column(name = "created_at", updatable = false, nullable = false)
private LocalDateTime createdAt;

@Column(name = "updated_at", nullable = false)
private LocalDateTime updatedAt;

@PrePersist // Appelé juste avant le premier INSERT
protected void onCreate() {
    this.createdAt = LocalDateTime.now();
    this.updatedAt = LocalDateTime.now();
}

@PreUpdate // Appelé juste avant chaque UPDATE
protected void onUpdate() {
    this.updatedAt = LocalDateTime.now();
}
```

**Comparaison :**

| Approche | Standard JPA | Annotation Hibernate | Spring Data Auditing |
|----------|-------------|---------------------|---------------------|
| `@CreationTimestamp` | Non | Oui | Non |
| `@PrePersist/@PreUpdate` | Oui | Non | Non |
| `@CreatedDate/@LastModifiedDate` | Non | Non | Oui (Spring Data) |

**Option 3 : Spring Data Auditing (la plus élégante)**

```java
// Dans la classe principale ou une classe @Configuration
@EnableJpaAuditing // Active l'audit Spring Data
@SpringBootApplication
public class Application { ... }

// Dans l'entité
@Entity
@EntityListeners(AuditingEntityListener.class) // Écoute les événements JPA
public class EmployeeEntity {

    @CreatedDate
    @Column(updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(nullable = false)
    private LocalDateTime updatedAt;

    @CreatedBy
    @Column(updatable = false, length = 100)
    private String createdBy;     // Nécessite AuditorAware<String>

    @LastModifiedBy
    @Column(length = 100)
    private String updatedBy;     // Nécessite AuditorAware<String>
}

// Configuration pour capturer l'utilisateur connecté
@Component
public class AuditorAwareImpl implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {
        return Optional.ofNullable(
            SecurityContextHolder.getContext()
                .getAuthentication()
                .getName()
        );
    }
}
```

### 4.5 `@Enumerated`

```java
// MAUVAISE PRATIQUE : EnumType.ORDINAL
// Stocke l'index numérique (0, 1, 2...)
// FRAGILE : si vous réordonnez l'enum, les données existantes deviennent incohérentes
@Enumerated(EnumType.ORDINAL) // EVITER
private Status status; // 0=ACTIVE, 1=INACTIVE → si on insère PENDING entre, 1=PENDING, 2=INACTIVE !

// BONNE PRATIQUE : EnumType.STRING
// Stocke la valeur textuelle ("ACTIVE", "INACTIVE")
// Stable même si l'enum change d'ordre
@Enumerated(EnumType.STRING)
@Column(name = "status", nullable = false, length = 30)
private Status status;

public enum Status {
    ACTIVE,
    INACTIVE,
    ON_LEAVE,
    TERMINATED
}
```

---

## 5. Relations entre entités

### 5.1 FetchType : LAZY vs EAGER

**FetchType.LAZY** (chargement différé) :
- La donnée liée N'EST PAS chargée lors du chargement de l'entité principale
- Elle est chargée uniquement quand vous y accédez (`employee.getDepartment()`)
- **Recommandé par défaut** pour toutes les relations (surtout les collections)

**FetchType.EAGER** (chargement immédiat) :
- La donnée liée EST chargée en même temps que l'entité principale
- Génère des JOIN SQL automatiques
- Peut causer des problèmes de performance si la donnée liée est volumineuse

```java
// Comportements par défaut JPA (MÉMORISER)
@ManyToOne  → EAGER par défaut (mais mettre LAZY explicitement)
@OneToOne   → EAGER par défaut (mais mettre LAZY explicitement)
@OneToMany  → LAZY par défaut
@ManyToMany → LAZY par défaut
```

**Règle d'or** : Toujours utiliser `FetchType.LAZY` explicitement et charger les données nécessaires via des JOIN FETCH dans vos requêtes.

### 5.2 Le problème N+1

Le problème N+1 est le piège de performance le plus courant avec JPA.

```java
// PROBLÈME N+1 : situation où N requêtes supplémentaires sont générées
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.EAGER) // EAGER = danger !
    private Customer customer;
}

// Dans le service :
List<Order> orders = orderRepository.findAll(); // 1 requête SELECT * FROM orders

// Pour chaque order, Hibernate charge le customer lazily ou eagerly :
// SELECT * FROM customers WHERE id = 1   (requête 2)
// SELECT * FROM customers WHERE id = 2   (requête 3)
// SELECT * FROM customers WHERE id = 3   (requête 4)
// ... N requêtes pour N commandes → N+1 queries total !
```

**Solutions :**

```java
// Solution 1 : JOIN FETCH dans @Query (JPQL)
@Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.status = :status")
List<Order> findByStatusWithCustomer(@Param("status") OrderStatus status);

// Solution 2 : @EntityGraph (Spring Data)
@EntityGraph(attributePaths = {"customer", "orderItems"})
List<Order> findAll(); // Chargera customer et orderItems en une seule requête

// Solution 3 : Projection (ne charger que les champs nécessaires)
interface OrderSummary {
    Long getId();
    String getCustomerName(); // Projection : Spring Data résout customer.name
    BigDecimal getTotal();
}
List<OrderSummary> findAllProjectedBy();

// Solution 4 : Hibernate batch fetching (application.yml)
// spring.jpa.properties.hibernate.default_batch_fetch_size=20
// Regroupe les N requêtes en ceil(N/20) requêtes avec IN (id1, id2, ...)
```

### 5.3 `@OneToMany` et `@ManyToOne`

```java
// ── Entité "parent" (One) ────────────────────────────────────────────────────
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // mappedBy = nom du champ @ManyToOne dans l'entité enfant
    // cascade = quelles opérations se propagent aux enfants
    // orphanRemoval = supprimer les enfants qui n'ont plus de parent
    @OneToMany(
        mappedBy = "department",
        cascade = CascadeType.ALL,
        orphanRemoval = true,
        fetch = FetchType.LAZY
    )
    private List<Employee> employees = new ArrayList<>();

    // Méthodes utilitaires pour maintenir la cohérence bidirectionnelle
    public void addEmployee(Employee emp) {
        employees.add(emp);
        emp.setDepartment(this);  // Important : maintenir les deux côtés !
    }

    public void removeEmployee(Employee emp) {
        employees.remove(emp);
        emp.setDepartment(null);
    }
}

// ── Entité "enfant" (Many) ───────────────────────────────────────────────────
@Entity
public class Employee {

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(
        name = "department_id",              // Nom de la colonne FK
        referencedColumnName = "id",         // PK dans la table parent (optionnel si "id")
        nullable = false,
        foreignKey = @ForeignKey(name = "fk_employee_department")
    )
    private Department department;
}
```

**Types de cascade :**

| CascadeType | Effet |
|-------------|-------|
| PERSIST | Persiste les entités liées lors du `persist()` |
| MERGE | Synchronise les entités liées lors du `merge()` |
| REMOVE | Supprime les entités liées lors du `remove()` |
| REFRESH | Rafraîchit les entités liées depuis la BDD |
| DETACH | Détache les entités liées du contexte |
| ALL | Tous les cascades ci-dessus |

**Recommandation** : Utilisez `CascadeType.ALL` uniquement pour les agrégats (entités qui n'ont pas de sens sans le parent). Évitez-le pour les associations "légères".

### 5.4 `@ManyToMany`

```java
@Entity
public class Student {

    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
        name = "student_course",            // Table de jointure
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id"),
        uniqueConstraints = @UniqueConstraint(
            name = "uk_student_course",
            columnNames = {"student_id", "course_id"}
        )
    )
    private Set<Course> courses = new HashSet<>();

    // Méthodes utilitaires
    public void enrollIn(Course course) {
        this.courses.add(course);
        course.getStudents().add(this);
    }

    public void withdrawFrom(Course course) {
        this.courses.remove(course);
        course.getStudents().remove(this);
    }
}

@Entity
public class Course {

    @ManyToMany(mappedBy = "courses") // Côté INVERSE : ne pas définir @JoinTable ici
    private Set<Student> students = new HashSet<>();
}
```

**Quand utiliser Set vs List pour @ManyToMany ?**
- Toujours `Set` pour `@ManyToMany` : évite les doublons et les problèmes de suppression Hibernate
- `List` acceptable pour `@OneToMany` si l'ordre est important

### 5.5 `@OneToOne`

```java
@Entity
public class User {

    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(
        name = "profile_id",               // FK dans la table users
        referencedColumnName = "id",
        unique = true                       // OneToOne : la FK doit être unique
    )
    private UserProfile profile;
}

@Entity
public class UserProfile {

    @OneToOne(mappedBy = "profile")        // Côté inverse (ne définit pas la FK)
    private User user;
}
```

### 5.6 `@Embedded` et `@Embeddable`

Permettent d'encapsuler un groupe de colonnes dans un objet Java sans créer une table dédiée.

```java
// L'objet embarqué (pas d'@Entity, pas de table propre)
@Embeddable
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Address {
    @Column(name = "street", length = 200)
    private String street;

    @Column(name = "city", length = 100)
    private String city;

    @Column(name = "postal_code", length = 10)
    private String postalCode;

    @Column(name = "country", length = 100)
    private String country;
}

// L'entité qui embarque Address
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Address est "embarquée" dans la table employees
    // Les colonnes street, city, postal_code, country seront dans la table employees
    @Embedded
    private Address homeAddress;

    // Si on embarque le même type deux fois, on doit surcharger les noms de colonnes
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street", column = @Column(name = "work_street")),
        @AttributeOverride(name = "city", column = @Column(name = "work_city")),
        @AttributeOverride(name = "postalCode", column = @Column(name = "work_postal_code")),
        @AttributeOverride(name = "country", column = @Column(name = "work_country"))
    })
    private Address workAddress;
}
```

### 5.7 `@Inheritance` : stratégies d'héritage

JPA offre trois stratégies pour mapper une hiérarchie de classes Java en tables SQL.

**Stratégie 1 : SINGLE_TABLE (une seule table pour toute la hiérarchie)**

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "vehicle_type", discriminatorType = DiscriminatorType.STRING)
@DiscriminatorValue("VEHICLE")
public abstract class Vehicle {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String brand;
    private String model;
}

@Entity
@DiscriminatorValue("CAR")
public class Car extends Vehicle {
    private int numberOfDoors;
}

@Entity
@DiscriminatorValue("TRUCK")
public class Truck extends Vehicle {
    private double payload; // Charge utile en tonnes
}
```

Table résultante :
```sql
CREATE TABLE vehicles (
    id BIGINT PRIMARY KEY,
    vehicle_type VARCHAR(31),  -- discriminator
    brand VARCHAR(255),
    model VARCHAR(255),
    number_of_doors INT,       -- NULL pour les trucks
    payload DOUBLE,            -- NULL pour les cars
    -- ...
);
```

Avantages : une seule table, pas de JOIN, requêtes polymorphiques simples.  
Inconvénients : colonnes NULL (perte d'intégrité référentielle), table encombrée.

**Stratégie 2 : JOINED (table par classe dans la hiérarchie)**

```java
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
@Table(name = "vehicles")
public abstract class Vehicle {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String brand;
}

@Entity
@Table(name = "cars")
@PrimaryKeyJoinColumn(name = "vehicle_id") // FK vers vehicles.id
public class Car extends Vehicle {
    private int numberOfDoors;
}
```

Avantages : schéma normalisé, intégrité référentielle totale.  
Inconvénients : JOIN requis pour les requêtes polymorphiques (lent pour les grosses hiérarchies).

**Stratégie 3 : TABLE_PER_CLASS (table par classe concrète)**

```java
@Entity
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
public abstract class Vehicle {
    @Id
    @GeneratedValue(strategy = GenerationType.TABLE) // SEQUENCE ou TABLE obligatoire
    private Long id;
    private String brand;
}

@Entity
@Table(name = "cars")
public class Car extends Vehicle {
    private int numberOfDoors;
    // La table cars aura : id, brand (hérité), number_of_doors
}
```

Avantages : pas de JOIN, tables normalisées.  
Inconvénients : les champs hérités sont dupliqués dans chaque table, requêtes polymorphiques utilisent UNION ALL.

**Recommandation** : Préférez `SINGLE_TABLE` pour les hiérarchies peu profondes, `JOINED` pour les hiérarchies avec beaucoup d'attributs spécifiques.

---

## 6. Spring Data JPA Repository

### 6.1 Hiérarchie des interfaces

```
Repository<T, ID>                    ← Interface marqueur (vide)
    │
CrudRepository<T, ID>                ← CRUD basique
    ├── save(S entity)
    ├── findById(ID id)
    ├── existsById(ID id)
    ├── findAll()
    ├── deleteById(ID id)
    └── count()
    │
PagingAndSortingRepository<T, ID>   ← + Pagination et tri
    ├── findAll(Pageable pageable)
    └── findAll(Sort sort)
    │
JpaRepository<T, ID>                 ← + Méthodes spécifiques JPA
    ├── getById(ID id)               ← Référence lazy (ne charge pas immédiatement)
    ├── getOne(ID id)                ← Deprecated, équivalent de getById
    ├── findAll(Example<S> example)  ← Query by Example
    ├── flush()                      ← Force la synchronisation avec la BDD
    ├── saveAndFlush()
    ├── saveAll(Iterable)
    └── deleteAllInBatch()           ← DELETE en une seule requête SQL
```

### 6.2 Query Methods : conventions de nommage

Spring Data analyse le nom de la méthode et génère automatiquement le JPQL correspondant.

```java
public interface EmployeeRepository extends JpaRepository<EmployeeEntity, Long> {

    // ── find...By ──────────────────────────────────────────────────────────
    Optional<EmployeeEntity> findByEmail(String email);
    // → SELECT e FROM Employee e WHERE e.email = ?

    List<EmployeeEntity> findByLastName(String lastName);
    // → SELECT e FROM Employee e WHERE e.lastName = ?

    // ── Comparaisons ──────────────────────────────────────────────────────
    List<EmployeeEntity> findBySalaryGreaterThan(BigDecimal salary);
    // → WHERE e.salary > ?

    List<EmployeeEntity> findBySalaryBetween(BigDecimal min, BigDecimal max);
    // → WHERE e.salary BETWEEN ? AND ?

    List<EmployeeEntity> findByHireDateAfter(LocalDate date);
    // → WHERE e.hireDate > ?

    List<EmployeeEntity> findBySalaryLessThanEqual(BigDecimal max);
    // → WHERE e.salary <= ?

    // ── String operations ──────────────────────────────────────────────────
    List<EmployeeEntity> findByFirstNameContaining(String text);
    // → WHERE e.firstName LIKE '%text%'

    List<EmployeeEntity> findByLastNameStartingWith(String prefix);
    // → WHERE e.lastName LIKE 'prefix%'

    List<EmployeeEntity> findByEmailEndingWith(String suffix);
    // → WHERE e.email LIKE '%suffix'

    List<EmployeeEntity> findByFirstNameIgnoreCase(String firstName);
    // → WHERE LOWER(e.firstName) = LOWER(?)

    List<EmployeeEntity> findByFirstNameContainingIgnoreCase(String text);
    // → WHERE LOWER(e.firstName) LIKE LOWER('%text%')

    // ── Booléens ────────────────────────────────────────────────────────────
    List<EmployeeEntity> findByActiveTrue();
    // → WHERE e.active = true

    List<EmployeeEntity> findByActiveFalse();
    // → WHERE e.active = false

    // ── Null checks ─────────────────────────────────────────────────────────
    List<EmployeeEntity> findByDepartmentIsNull();
    // → WHERE e.department IS NULL

    List<EmployeeEntity> findByManagerIsNotNull();
    // → WHERE e.manager IS NOT NULL

    // ── Collections / IN ────────────────────────────────────────────────────
    List<EmployeeEntity> findByStatusIn(List<EmployeeStatus> statuses);
    // → WHERE e.status IN (?, ?, ?)

    List<EmployeeEntity> findByIdNotIn(List<Long> ids);
    // → WHERE e.id NOT IN (?, ?, ?)

    // ── Relations imbriquées ─────────────────────────────────────────────────
    List<EmployeeEntity> findByDepartmentName(String deptName);
    // → WHERE e.department.name = ?  (JOIN automatique)

    List<EmployeeEntity> findByDepartmentNameAndStatus(String deptName, EmployeeStatus status);
    // → WHERE e.department.name = ? AND e.status = ?

    // ── Opérateurs logiques ──────────────────────────────────────────────────
    List<EmployeeEntity> findByFirstNameOrLastName(String firstName, String lastName);
    // → WHERE e.firstName = ? OR e.lastName = ?

    // ── Tri ─────────────────────────────────────────────────────────────────
    List<EmployeeEntity> findByDepartmentIdOrderBySalaryDesc(Long deptId);
    // → WHERE e.department.id = ? ORDER BY e.salary DESC

    // ── Limite ──────────────────────────────────────────────────────────────
    Optional<EmployeeEntity> findFirstByDepartmentIdOrderBySalaryDesc(Long deptId);
    // → SELECT TOP 1 ... WHERE ... ORDER BY salary DESC  (le mieux payé)

    List<EmployeeEntity> findTop5BySalaryGreaterThanOrderBySalaryDesc(BigDecimal min);
    // → SELECT TOP 5 ... WHERE salary > ? ORDER BY salary DESC

    // ── count, exists, delete ────────────────────────────────────────────────
    long countByStatus(EmployeeStatus status);
    // → SELECT COUNT(*) FROM employees WHERE status = ?

    boolean existsByEmailAndStatus(String email, EmployeeStatus status);

    long deleteByStatus(EmployeeStatus status);
    // → DELETE FROM employees WHERE status = ?
}
```

### 6.3 `@Query` : requêtes personnalisées

```java
// JPQL : orienté objet (noms de classes Java, pas noms de tables SQL)
@Query("SELECT e FROM EmployeeEntity e WHERE e.salary > :minSalary AND e.status = 'ACTIVE'")
List<EmployeeEntity> findActiveHighEarners(@Param("minSalary") BigDecimal minSalary);

// JPQL avec JOIN FETCH (évite N+1)
@Query("SELECT DISTINCT e FROM EmployeeEntity e LEFT JOIN FETCH e.department WHERE e.status = :status")
List<EmployeeEntity> findByStatusWithDepartment(@Param("status") EmployeeStatus status);

// JPQL avec projection de résultat partiel
@Query("SELECT e.id, e.firstName, e.lastName, e.email FROM EmployeeEntity e WHERE e.department.id = :deptId")
List<Object[]> findNamesByDepartment(@Param("deptId") Long departmentId);

// JPQL avec pagination
@Query("SELECT e FROM EmployeeEntity e WHERE e.department.id = :deptId ORDER BY e.lastName")
Page<EmployeeEntity> findByDepartment(@Param("deptId") Long deptId, Pageable pageable);

// SQL natif (nativeQuery = true)
// Utilisation : requêtes complexes, fonctions spécifiques au SGBD
@Query(
    value = """
        SELECT e.*, d.name as dept_name
        FROM employees e
        LEFT JOIN departments d ON e.department_id = d.id
        WHERE e.salary BETWEEN :min AND :max
        ORDER BY e.salary DESC
        """,
    nativeQuery = true
)
List<EmployeeEntity> findBySalaryRangeNative(
    @Param("min") BigDecimal min,
    @Param("max") BigDecimal max
);

// @Modifying : OBLIGATOIRE pour UPDATE et DELETE
@Modifying
@Transactional
@Query("UPDATE EmployeeEntity e SET e.salary = e.salary * :multiplier WHERE e.department.id = :deptId")
int raiseSalaryForDepartment(
    @Param("deptId") Long departmentId,
    @Param("multiplier") BigDecimal multiplier
);

// DELETE avec @Modifying
@Modifying
@Transactional
@Query("DELETE FROM EmployeeEntity e WHERE e.status = 'TERMINATED' AND e.updatedAt < :cutoff")
int deleteOldTerminatedEmployees(@Param("cutoff") LocalDateTime cutoffDate);
```

---

## 7. Pagination et tri

### 7.1 `Pageable` et `PageRequest`

```java
// Créer un objet Pageable
Pageable pageable = PageRequest.of(
    0,                          // Page (commence à 0)
    20,                         // Taille de la page
    Sort.by("lastName").ascending()  // Tri
);

// Tri multi-colonnes
Pageable pageable = PageRequest.of(0, 20,
    Sort.by(Sort.Direction.DESC, "salary")
        .and(Sort.by(Sort.Direction.ASC, "lastName"))
);

// Dans le repository
Page<EmployeeEntity> page = employeeRepository.findAll(pageable);

// Page<T> contient :
// - getContent()          : List<T> des éléments de la page courante
// - getTotalElements()    : nombre total d'éléments
// - getTotalPages()       : nombre total de pages
// - getNumber()           : numéro de la page courante (0-indexé)
// - getSize()             : taille de la page
// - isFirst()             : est-ce la première page ?
// - isLast()              : est-ce la dernière page ?
// - hasNext()             : y a-t-il une page suivante ?
// - hasPrevious()         : y a-t-il une page précédente ?
```

### 7.2 Dans un contrôleur

```java
@GetMapping
public ResponseEntity<Page<EmployeeResponseDTO>> getAll(
        // Paramètres de pagination depuis la requête HTTP
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "id") String sortBy,
        @RequestParam(defaultValue = "asc") String direction) {

    // Validation : éviter les abus (taille excessive)
    size = Math.min(size, 100); // Maximum 100 éléments par page

    Sort sort = direction.equalsIgnoreCase("desc")
        ? Sort.by(sortBy).descending()
        : Sort.by(sortBy).ascending();

    Pageable pageable = PageRequest.of(page, size, sort);
    Page<EmployeeResponseDTO> result = employeeService.findAll(pageable);

    return ResponseEntity.ok(result);
}

// Alternative avec Pageable directement dans les paramètres (Spring Data Web)
// Nécessite @EnableSpringDataWebSupport dans la configuration
@GetMapping
public ResponseEntity<Page<EmployeeResponseDTO>> getAll(Pageable pageable) {
    // URL : /employees?page=0&size=20&sort=lastName,desc&sort=firstName,asc
    return ResponseEntity.ok(employeeService.findAll(pageable));
}
```

### 7.3 Réponse JSON paginée

```json
{
  "content": [
    { "id": 1, "firstName": "Jean", "lastName": "Dupont" },
    { "id": 2, "firstName": "Marie", "lastName": "Martin" }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 20,
    "sort": {
      "sorted": true,
      "unsorted": false,
      "empty": false
    }
  },
  "totalElements": 150,
  "totalPages": 8,
  "last": false,
  "first": true,
  "size": 20,
  "number": 0,
  "numberOfElements": 20,
  "empty": false
}
```

---

## 8. Projections et interfaces

Les projections permettent de ne charger que les champs nécessaires, évitant de charger des objets complets.

### 8.1 Interface Projection (close projection)

```java
// Interface de projection : Spring Data crée un proxy qui implémente ces méthodes
public interface EmployeeSummary {
    Long getId();
    String getFirstName();
    String getLastName();
    String getEmail();
    // Spring Data peut résoudre les relations imbriquées :
    DepartmentInfo getDepartment();

    interface DepartmentInfo {
        Long getId();
        String getName();
    }
}

// Dans le repository
List<EmployeeSummary> findByDepartmentId(Long deptId);
Page<EmployeeSummary> findByStatus(EmployeeStatus status, Pageable pageable);
```

### 8.2 Projection avec calculs (open projection)

```java
public interface EmployeeFullName {
    Long getId();
    String getFirstName();
    String getLastName();

    // @Value avec SpEL : expression calculée à partir des données
    @Value("#{target.firstName + ' ' + target.lastName}")
    String getFullName();

    @Value("#{target.salary != null ? target.salary.multiply(T(java.math.BigDecimal).valueOf(0.7)) : null}")
    BigDecimal getNetSalary(); // Salaire estimé après 30% de charges
}
```

### 8.3 Projection par classe DTO (DTO Projection)

```java
// Classe DTO avec constructeur (plus performant que l'interface)
public record EmployeeSummaryDTO(Long id, String firstName, String lastName, String departmentName) {}

// JPQL : projection de constructeur
@Query("SELECT new com.allianz.employee.dto.EmployeeSummaryDTO(e.id, e.firstName, e.lastName, d.name) " +
       "FROM EmployeeEntity e LEFT JOIN e.department d WHERE e.status = 'ACTIVE'")
List<EmployeeSummaryDTO> findActiveSummaries();
```

---

## 9. Specifications (critères dynamiques)

Les `Specifications` permettent de construire des requêtes dynamiques avec des critères variables.

### 9.1 Configuration

```java
// Le repository doit étendre JpaSpecificationExecutor
@Repository
public interface EmployeeRepository extends JpaRepository<EmployeeEntity, Long>,
                                             JpaSpecificationExecutor<EmployeeEntity> {
}
```

### 9.2 Création de Specifications

```java
package com.allianz.employee.specification;

import com.allianz.employee.entity.EmployeeEntity;
import org.springframework.data.jpa.domain.Specification;

public class EmployeeSpecifications {

    // Méthodes statiques retournant des Specification<EmployeeEntity>

    public static Specification<EmployeeEntity> hasFirstName(String firstName) {
        return (root, query, criteriaBuilder) -> {
            if (firstName == null || firstName.isBlank()) {
                return criteriaBuilder.conjunction(); // Pas de filtre
            }
            return criteriaBuilder.like(
                criteriaBuilder.lower(root.get("firstName")),
                "%" + firstName.toLowerCase() + "%"
            );
        };
    }

    public static Specification<EmployeeEntity> hasDepartmentName(String departmentName) {
        return (root, query, criteriaBuilder) -> {
            if (departmentName == null) return criteriaBuilder.conjunction();
            // Nécessite un JOIN implicite
            return criteriaBuilder.equal(root.get("department").get("name"), departmentName);
        };
    }

    public static Specification<EmployeeEntity> hasSalaryBetween(BigDecimal min, BigDecimal max) {
        return (root, query, criteriaBuilder) -> {
            if (min == null && max == null) return criteriaBuilder.conjunction();
            if (min == null) return criteriaBuilder.lessThanOrEqualTo(root.get("salary"), max);
            if (max == null) return criteriaBuilder.greaterThanOrEqualTo(root.get("salary"), min);
            return criteriaBuilder.between(root.get("salary"), min, max);
        };
    }

    public static Specification<EmployeeEntity> hasStatus(EmployeeEntity.EmployeeStatus status) {
        return (root, query, criteriaBuilder) -> {
            if (status == null) return criteriaBuilder.conjunction();
            return criteriaBuilder.equal(root.get("status"), status);
        };
    }
}
```

### 9.3 Utilisation dans le service

```java
@Service
@RequiredArgsConstructor
public class EmployeeSearchService {

    private final EmployeeRepository repository;

    public Page<EmployeeEntity> search(EmployeeSearchCriteria criteria, Pageable pageable) {
        // Composition de Specifications avec Specification.where() + .and() + .or()
        Specification<EmployeeEntity> spec = Specification
            .where(EmployeeSpecifications.hasFirstName(criteria.getFirstName()))
            .and(EmployeeSpecifications.hasDepartmentName(criteria.getDepartmentName()))
            .and(EmployeeSpecifications.hasSalaryBetween(criteria.getMinSalary(), criteria.getMaxSalary()))
            .and(EmployeeSpecifications.hasStatus(criteria.getStatus()));

        return repository.findAll(spec, pageable);
    }
}
```

---

## 10. Transactions

### 10.1 `@Transactional` en profondeur

```java
@Transactional(
    // Comportement si la méthode est appelée depuis un contexte transactionnel existant
    propagation = Propagation.REQUIRED,       // Défaut : réutilise la transaction existante ou en crée une

    // Niveau d'isolation : comment les transactions voient les modifications des autres
    isolation = Isolation.READ_COMMITTED,     // Défaut dans la plupart des SGBD

    // Timeout en secondes (-1 = pas de limite)
    timeout = 30,

    // Si true : transaction en lecture seule (optimisation Hibernate + BDD)
    readOnly = false,

    // Exceptions qui déclenchent un ROLLBACK (par défaut : RuntimeException)
    rollbackFor = {Exception.class},

    // Exceptions qui NE déclenchent PAS de rollback
    noRollbackFor = {BusinessValidationException.class}
)
```

### 10.2 Propagation des transactions

```
Propagation.REQUIRED (défaut)
  Si une transaction existe → s'y joint
  Sinon → en crée une nouvelle

Propagation.REQUIRES_NEW
  Toujours crée une nouvelle transaction
  Suspend la transaction existante
  → Utile pour les logs, audit (doit persister même si la transaction principale échoue)

Propagation.SUPPORTS
  S'il y a une transaction → s'y joint
  Sinon → s'exécute sans transaction

Propagation.NOT_SUPPORTED
  S'exécute toujours sans transaction
  Suspend la transaction existante si elle existe

Propagation.MANDATORY
  Une transaction existante EST OBLIGATOIRE
  Lève TransactionRequiredException si aucune transaction

Propagation.NEVER
  Ne doit PAS être appelé dans une transaction
  Lève IllegalTransactionStateException si une transaction existe

Propagation.NESTED
  Crée un savepoint dans la transaction existante
  En cas d'erreur → rollback jusqu'au savepoint (pas de rollback total)
```

### 10.3 Niveaux d'isolation

```
READ_UNCOMMITTED : Lecture des données non committées (dirty reads possibles)
READ_COMMITTED   : Lit uniquement les données committées (défaut PostgreSQL/Oracle)
REPEATABLE_READ  : Même lecture dans la même transaction = mêmes résultats
SERIALIZABLE     : Isolation totale, transactions séquentielles (très lent)
```

### 10.4 Exemple pratique

```java
@Service
@Slf4j
public class TransferService {

    @Autowired
    private AccountRepository accountRepository;

    @Autowired
    private AuditLogRepository auditLogRepository;

    @Autowired
    private TransferService self; // Pour appeler une méthode avec propagation différente

    @Transactional // REQUIRED : transaction principale
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        Account from = accountRepository.findById(fromId)
            .orElseThrow(() -> new AccountNotFoundException(fromId));
        Account to = accountRepository.findById(toId)
            .orElseThrow(() -> new AccountNotFoundException(toId));

        if (from.getBalance().compareTo(amount) < 0) {
            throw new InsufficientFundsException("Solde insuffisant");
        }

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        // L'audit log doit être persisté même si le virement échoue
        // → utilise REQUIRES_NEW pour avoir sa propre transaction indépendante
        self.logTransfer(fromId, toId, amount); // Appel via le proxy Spring
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logTransfer(Long fromId, Long toId, BigDecimal amount) {
        AuditLog log = AuditLog.builder()
            .action("TRANSFER")
            .details(String.format("De %d vers %d : %.2f€", fromId, toId, amount))
            .timestamp(LocalDateTime.now())
            .build();
        auditLogRepository.save(log);
    }
}
```

**Piège courant** : `@Transactional` ne fonctionne PAS quand vous appelez la méthode depuis la même classe (`this.method()`). Spring utilise des proxies AOP : les annotations transactionnelles ne sont activées que pour les appels venant de l'extérieur de la classe.

---

## 11. Flyway : migrations de base de données

### 11.1 Pourquoi des migrations ?

Sans outil de migration, chaque développeur et chaque environnement (dev/test/prod) peut avoir un schéma différent. Les migrations versionnent le schéma comme on versionne le code source.

**Problèmes résolus :**
- Synchronisation du schéma entre tous les développeurs
- Déploiements reproductibles en prod
- Historique complet des changements de schéma
- Rollback possible en cas de problème

### 11.2 Dépendance Maven

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>

<!-- Pour PostgreSQL avec Flyway 9+ -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

### 11.3 Configuration Flyway

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration            # Dossier des scripts SQL
    baseline-on-migrate: true                    # Si la BDD existe déjà avec des tables
    baseline-version: 0                          # Version de départ pour baseline
    validate-on-migrate: true                    # Valide les checksums avant migration
    out-of-order: false                          # Interdit les migrations hors ordre
    table: flyway_schema_history                 # Nom de la table de suivi
  jpa:
    hibernate:
      ddl-auto: validate                         # Flyway gère le schéma, pas Hibernate
```

### 11.4 Convention de nommage des scripts

```
Format : V{version}__{description}.sql
         │               │
         │               └── Description avec underscores (pas d'espaces)
         └── Numéro de version (peut être 1, 1.1, 2, 20240115)

Exemples :
V1__create_initial_schema.sql
V2__add_employees_table.sql
V2.1__add_department_to_employees.sql
V3__create_indexes.sql
V20240115__add_salary_column.sql
```

```
src/main/resources/
└── db/
    └── migration/
        ├── V1__create_initial_schema.sql
        ├── V2__create_employees_table.sql
        ├── V3__add_department_table.sql
        ├── V4__add_indexes.sql
        └── V5__insert_reference_data.sql
```

### 11.5 Scripts de migration complets

**V1__create_initial_schema.sql**
```sql
-- Création des tables de base

-- Table des départements
CREATE TABLE departments (
    id          BIGSERIAL       PRIMARY KEY,
    name        VARCHAR(100)    NOT NULL UNIQUE,
    description TEXT,
    created_at  TIMESTAMP       NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMP       NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE departments IS 'Départements de l''entreprise';
COMMENT ON COLUMN departments.id IS 'Identifiant unique du département';
```

**V2__create_employees_table.sql**
```sql
-- Table des employés avec FK vers departments
CREATE TABLE employees (
    id              BIGSERIAL       PRIMARY KEY,
    first_name      VARCHAR(100)    NOT NULL,
    last_name       VARCHAR(100)    NOT NULL,
    email           VARCHAR(255)    NOT NULL UNIQUE,
    phone           VARCHAR(20),
    salary          DECIMAL(15, 2),
    hire_date       DATE            NOT NULL,
    status          VARCHAR(20)     NOT NULL DEFAULT 'ACTIVE',
    department_id   BIGINT          REFERENCES departments(id),
    created_at      TIMESTAMP       NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP       NOT NULL DEFAULT NOW(),

    CONSTRAINT ck_employee_status   CHECK (status IN ('ACTIVE', 'INACTIVE', 'ON_LEAVE', 'TERMINATED')),
    CONSTRAINT ck_employee_salary   CHECK (salary IS NULL OR salary >= 0)
);

-- Index pour les recherches fréquentes
CREATE INDEX idx_emp_last_name     ON employees(last_name);
CREATE INDEX idx_emp_department    ON employees(department_id);
CREATE INDEX idx_emp_status        ON employees(status);
CREATE INDEX idx_emp_email         ON employees(email);

COMMENT ON TABLE employees IS 'Employés de l''entreprise';
```

**V3__insert_reference_data.sql**
```sql
-- Données de référence pour les départements
INSERT INTO departments (name, description) VALUES
    ('Informatique',    'Direction des systèmes d''information'),
    ('Ressources Humaines', 'Gestion des ressources humaines'),
    ('Finance',         'Direction financière et comptabilité'),
    ('Commercial',      'Équipes de vente et développement commercial'),
    ('Marketing',       'Marketing et communication');
```

**V4__add_projects_table.sql**
```sql
-- Nouvelle table projets
CREATE TABLE projects (
    id          BIGSERIAL       PRIMARY KEY,
    name        VARCHAR(200)    NOT NULL,
    code        VARCHAR(20)     NOT NULL UNIQUE,
    start_date  DATE,
    end_date    DATE,
    budget      DECIMAL(15, 2),
    status      VARCHAR(30)     NOT NULL DEFAULT 'PLANNED',
    created_at  TIMESTAMP       NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMP       NOT NULL DEFAULT NOW(),

    CONSTRAINT ck_project_status    CHECK (status IN ('PLANNED', 'IN_PROGRESS', 'ON_HOLD', 'COMPLETED', 'CANCELLED')),
    CONSTRAINT ck_project_dates     CHECK (end_date IS NULL OR end_date >= start_date)
);

-- Table de jointure employé-projet
CREATE TABLE employee_project (
    employee_id     BIGINT      NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    project_id      BIGINT      NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    role            VARCHAR(100),
    assigned_at     TIMESTAMP   NOT NULL DEFAULT NOW(),

    PRIMARY KEY (employee_id, project_id)
);
```

**V5__add_columns_employees.sql**
```sql
-- Ajout de colonnes à la table existante
ALTER TABLE employees
    ADD COLUMN IF NOT EXISTS manager_id     BIGINT REFERENCES employees(id),
    ADD COLUMN IF NOT EXISTS birth_date     DATE,
    ADD COLUMN IF NOT EXISTS job_title      VARCHAR(200);

-- Ajout d'un index sur la nouvelle colonne
CREATE INDEX idx_emp_manager ON employees(manager_id) WHERE manager_id IS NOT NULL;
```

### 11.6 Migration de rollback (Undo)

Flyway Community ne supporte pas les rollbacks automatiques (fonctionnalité Pro). La pratique recommandée est d'écrire une migration de correction :

```sql
-- V6__rollback_v5_changes.sql (si besoin d'annuler V5)
ALTER TABLE employees
    DROP COLUMN IF EXISTS manager_id,
    DROP COLUMN IF EXISTS birth_date,
    DROP COLUMN IF EXISTS job_title;
```

### 11.7 Migrations reproductibles (R__)

Pour les objets qui se recréent entièrement (vues, fonctions, procédures stockées) :

```sql
-- R__create_employee_view.sql
-- Fichier reproductible (R__) : re-exécuté si le contenu change
-- Le nom n'a pas de numéro de version

CREATE OR REPLACE VIEW v_active_employees AS
SELECT
    e.id,
    e.first_name || ' ' || e.last_name AS full_name,
    e.email,
    e.salary,
    d.name AS department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE e.status = 'ACTIVE';
```

---

## 12. Liquibase : alternative à Flyway

### 12.1 Concepts Liquibase

Liquibase fonctionne différemment de Flyway :
- Les migrations sont définies dans des **changelogs** (XML, YAML, JSON ou SQL)
- Chaque changement est un **changeset** (identifié par author + id)
- La table de suivi s'appelle `databasechangelog`
- Support natif des rollbacks automatiques pour de nombreuses opérations

### 12.2 Dépendance Maven

```xml
<dependency>
    <groupId>org.liquibase</groupId>
    <artifactId>liquibase-core</artifactId>
</dependency>
```

### 12.3 Configuration

```yaml
spring:
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.xml
    default-schema: public
  jpa:
    hibernate:
      ddl-auto: validate
```

### 12.4 Fichier master changelog

```xml
<!-- db/changelog/db.changelog-master.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
                        https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.20.xsd">

    <!-- Inclusion des changelogs dans l'ordre -->
    <include file="db/changelog/changes/001-create-departments.xml"/>
    <include file="db/changelog/changes/002-create-employees.xml"/>
    <include file="db/changelog/changes/003-reference-data.xml"/>

</databaseChangeLog>
```

### 12.5 Exemples de changelogs

**001-create-departments.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog" ...>

    <changeSet id="001" author="dev-team">
        <comment>Création de la table departments</comment>

        <createTable tableName="departments">
            <column name="id" type="BIGINT" autoIncrement="true">
                <constraints primaryKey="true" nullable="false"/>
            </column>
            <column name="name" type="VARCHAR(100)">
                <constraints nullable="false" unique="true"/>
            </column>
            <column name="description" type="TEXT"/>
            <column name="created_at" type="TIMESTAMP" defaultValueDate="NOW()">
                <constraints nullable="false"/>
            </column>
            <column name="updated_at" type="TIMESTAMP" defaultValueDate="NOW()">
                <constraints nullable="false"/>
            </column>
        </createTable>

        <!-- Rollback automatique : Liquibase sait comment annuler createTable -->
        <!-- <rollback><dropTable tableName="departments"/></rollback> -->
        <!-- → Généré automatiquement par Liquibase -->
    </changeSet>

</databaseChangeLog>
```

**002-create-employees.xml**
```xml
<databaseChangeLog ...>

    <changeSet id="002-create-employees" author="dev-team">
        <createTable tableName="employees">
            <column name="id" type="BIGINT" autoIncrement="true">
                <constraints primaryKey="true" nullable="false"/>
            </column>
            <column name="first_name" type="VARCHAR(100)">
                <constraints nullable="false"/>
            </column>
            <column name="last_name" type="VARCHAR(100)">
                <constraints nullable="false"/>
            </column>
            <column name="email" type="VARCHAR(255)">
                <constraints nullable="false" unique="true" uniqueConstraintName="uk_emp_email"/>
            </column>
            <column name="salary" type="DECIMAL(15,2)"/>
            <column name="hire_date" type="DATE">
                <constraints nullable="false"/>
            </column>
            <column name="status" type="VARCHAR(20)" defaultValue="ACTIVE">
                <constraints nullable="false"/>
            </column>
            <column name="department_id" type="BIGINT"/>
            <column name="created_at" type="TIMESTAMP" defaultValueDate="NOW()">
                <constraints nullable="false"/>
            </column>
            <column name="updated_at" type="TIMESTAMP" defaultValueDate="NOW()">
                <constraints nullable="false"/>
            </column>
        </createTable>

        <!-- FK vers departments -->
        <addForeignKeyConstraint
            baseTableName="employees"
            baseColumnNames="department_id"
            referencedTableName="departments"
            referencedColumnNames="id"
            constraintName="fk_emp_dept"
            onDelete="SET NULL"/>

        <!-- Index -->
        <createIndex tableName="employees" indexName="idx_emp_lastname">
            <column name="last_name"/>
        </createIndex>
    </changeSet>

    <!-- Ajout d'une colonne dans un changeset séparé -->
    <changeSet id="002-add-phone-column" author="dev-team">
        <addColumn tableName="employees">
            <column name="phone" type="VARCHAR(20)"/>
        </addColumn>
    </changeSet>

</databaseChangeLog>
```

**003-reference-data.xml**
```xml
<databaseChangeLog ...>

    <changeSet id="003-insert-departments" author="dev-team" runOnChange="false">
        <comment>Données de référence des départements</comment>

        <insert tableName="departments">
            <column name="name" value="Informatique"/>
            <column name="description" value="Direction des systèmes d''information"/>
        </insert>
        <insert tableName="departments">
            <column name="name" value="Finance"/>
        </insert>

        <!-- Rollback : supprimer les données insérées -->
        <rollback>
            <delete tableName="departments">
                <where>name IN ('Informatique', 'Finance')</where>
            </delete>
        </rollback>
    </changeSet>

</databaseChangeLog>
```

### 12.6 Liquibase vs Flyway : comparaison

| Critère | Flyway | Liquibase |
|---------|--------|-----------|
| Format des scripts | SQL uniquement | XML, YAML, JSON, SQL |
| Rollback | Manuel (nouvelle migration) | Automatique pour la plupart des opérations |
| Différences de SGBD | Script par SGBD | Abstraction (un seul changelog) |
| Courbe d'apprentissage | Simple | Plus complexe |
| Performance | Très rapide | Bonne |
| Support Spring Boot | Natif | Natif |
| Community vs Pro | Rollback = Pro | Rollback = Community |
| Popularité | Très populaire | Très populaire |
| Checksum | Empêche la modification | Configurable |
| Préconditions | Non | Oui (changeset conditionnel) |

**Recommandation** : Pour les nouveaux projets simples → Flyway. Pour les projets multi-SGBD ou nécessitant des rollbacks automatiques → Liquibase.

---

## 13. Validation des données

### 13.1 Annotations Bean Validation

```java
import jakarta.validation.constraints.*;

public class EmployeeRequestDTO {

    // ── Presence ──────────────────────────────────────────────────────────
    @NotNull(message = "L'ID ne peut pas être null")
    private Long id;

    @NotBlank(message = "Le prénom est obligatoire")  // Non null ET non vide ET pas que des espaces
    private String firstName;

    @NotEmpty(message = "La liste ne peut pas être vide") // Non null ET non vide
    private List<String> tags;

    // ── Taille ────────────────────────────────────────────────────────────
    @Size(min = 2, max = 100, message = "Doit avoir entre 2 et 100 caractères")
    private String lastName;

    @Size(min = 3, max = 50)
    private String username;

    // ── Numérique ─────────────────────────────────────────────────────────
    @Min(value = 18, message = "L'âge minimum est 18 ans")
    @Max(value = 150, message = "L'âge maximum est 150 ans")
    private Integer age;

    @DecimalMin(value = "1000.00", inclusive = true, message = "Salaire minimum : 1000€")
    @DecimalMax(value = "999999.99", message = "Salaire maximum : 999 999,99€")
    private BigDecimal salary;

    @Positive(message = "La quantité doit être positive")
    private Integer quantity;

    @PositiveOrZero
    private Integer stock;

    @Negative
    private Integer debit; // Doit être négatif

    // ── Dates ─────────────────────────────────────────────────────────────
    @Past(message = "La date de naissance doit être dans le passé")
    private LocalDate birthDate;

    @PastOrPresent
    private LocalDate hireDate;

    @Future(message = "La date d'expiration doit être dans le futur")
    private LocalDate expirationDate;

    @FutureOrPresent
    private LocalDateTime scheduledAt;

    // ── Format ────────────────────────────────────────────────────────────
    @Email(message = "Format d'email invalide")
    private String email;

    @Pattern(
        regexp = "^\\+?[1-9]\\d{1,14}$",
        message = "Format de téléphone invalide (E.164)"
    )
    private String phone;

    @Pattern(regexp = "^[A-Z]{2}[0-9]{11}$", message = "Format IBAN invalide")
    private String iban;

    // ── Booléen ───────────────────────────────────────────────────────────
    @AssertTrue(message = "Les conditions d'utilisation doivent être acceptées")
    private Boolean termsAccepted;

    @AssertFalse
    private Boolean blocked;
}
```

### 13.2 Validation imbriquée et de collections

```java
public class OrderRequestDTO {

    @Valid // OBLIGATOIRE pour valider les objets imbriqués
    @NotNull
    private CustomerDTO customer;

    @Valid // OBLIGATOIRE pour valider chaque élément de la liste
    @NotEmpty(message = "La commande doit contenir au moins un article")
    private List<OrderItemDTO> items;

    public static class OrderItemDTO {
        @NotNull
        private Long productId;

        @Min(1)
        private Integer quantity;

        @DecimalMin("0.01")
        private BigDecimal unitPrice;
    }
}
```

### 13.3 Contrainte custom

```java
// 1. Définition de l'annotation
@Target({ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = FrenchPhoneValidator.class)
@Documented
public @interface FrenchPhone {
    String message() default "Numéro de téléphone français invalide";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// 2. Implémentation du validator
public class FrenchPhoneValidator implements ConstraintValidator<FrenchPhone, String> {

    private static final Pattern FRENCH_PHONE = Pattern.compile(
        "^(\\+33|0033|0)[1-9](\\d{2}){4}$"
    );

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null || value.isBlank()) return true; // @NotBlank gère le cas null/vide
        return FRENCH_PHONE.matcher(value.replaceAll("\\s", "")).matches();
    }
}

// 3. Utilisation
public class PersonDTO {
    @FrenchPhone
    private String phone;
}
```

### 13.4 Validation dans les contrôleurs

```java
@PostMapping
public ResponseEntity<EmployeeResponseDTO> create(
        @Valid @RequestBody EmployeeRequestDTO dto,
        BindingResult result) { // Optionnel : récupérer les erreurs manuellement

    if (result.hasErrors()) {
        // Gestion manuelle des erreurs
        List<String> errors = result.getFieldErrors().stream()
            .map(e -> e.getField() + ": " + e.getDefaultMessage())
            .toList();
        // ...
    }

    return ResponseEntity.status(HttpStatus.CREATED).body(employeeService.create(dto));
}

// Plus simple : sans BindingResult, Spring lève MethodArgumentNotValidException
// qui est capturée par @ExceptionHandler dans GlobalExceptionHandler
@PostMapping
public ResponseEntity<EmployeeResponseDTO> create(@Valid @RequestBody EmployeeRequestDTO dto) {
    return ResponseEntity.status(HttpStatus.CREATED).body(employeeService.create(dto));
}
```

---

## 14. Gestion globale des exceptions

### 14.1 Hiérarchie des exceptions

```
Throwable
├── Error (problèmes JVM - ne pas catcher)
│   └── OutOfMemoryError, StackOverflowError
└── Exception
    ├── Checked Exception (à gérer obligatoirement)
    │   ├── IOException
    │   ├── SQLException
    │   └── ParseException
    └── RuntimeException (non-checked, se propagent naturellement)
        ├── NullPointerException
        ├── IllegalArgumentException
        ├── IllegalStateException
        └── DataAccessException (Spring)
            ├── EmptyResultDataAccessException
            ├── DataIntegrityViolationException
            └── TransientDataAccessException
```

### 14.2 `@ControllerAdvice` et `@ExceptionHandler`

```java
@RestControllerAdvice // = @ControllerAdvice + @ResponseBody
@Slf4j
@Order(Ordered.HIGHEST_PRECEDENCE) // Priorité si plusieurs ControllerAdvice
public class GlobalExceptionHandler {

    // ── 400 Bad Request ────────────────────────────────────────────────────
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ProblemDetail handleUnreadableBody(HttpMessageNotReadableException ex) {
        return ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST,
            "Le corps de la requête ne peut pas être lu. Vérifiez le format JSON."
        );
    }

    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ProblemDetail handleTypeMismatch(MethodArgumentTypeMismatchException ex) {
        String message = String.format(
            "Le paramètre '%s' avec la valeur '%s' ne peut pas être converti en %s",
            ex.getName(), ex.getValue(),
            ex.getRequiredType() != null ? ex.getRequiredType().getSimpleName() : "type attendu"
        );
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, message);
    }

    // ── 404 Not Found ─────────────────────────────────────────────────────
    @ExceptionHandler(EntityNotFoundException.class)
    public ProblemDetail handleEntityNotFound(EntityNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(NoResourceFoundException.class)
    public ProblemDetail handleNoResourceFound(NoResourceFoundException ex) {
        return ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND,
            "Endpoint introuvable : " + ex.getResourcePath()
        );
    }

    // ── 405 Method Not Allowed ────────────────────────────────────────────
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    public ProblemDetail handleMethodNotSupported(HttpRequestMethodNotSupportedException ex) {
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.METHOD_NOT_ALLOWED,
            "Méthode HTTP non supportée : " + ex.getMethod()
        );
        detail.setProperty("supported_methods", ex.getSupportedHttpMethods());
        return detail;
    }

    // ── 409 Conflict ─────────────────────────────────────────────────────
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ProblemDetail handleDataIntegrity(DataIntegrityViolationException ex) {
        log.warn("Violation d'intégrité : {}", ex.getMostSpecificCause().getMessage());
        return ProblemDetail.forStatusAndDetail(
            HttpStatus.CONFLICT,
            "Violation d'une contrainte d'intégrité. Vérifiez les données envoyées."
        );
    }

    // ── 422 Unprocessable Entity ──────────────────────────────────────────
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        Map<String, List<String>> fieldErrors = new HashMap<>();

        ex.getBindingResult().getFieldErrors().forEach(fe -> {
            fieldErrors.computeIfAbsent(fe.getField(), k -> new ArrayList<>())
                .add(fe.getDefaultMessage());
        });

        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.UNPROCESSABLE_ENTITY, "Erreurs de validation des données");
        detail.setTitle("Données invalides");
        detail.setProperty("field_errors", fieldErrors);
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public ProblemDetail handleConstraintViolation(ConstraintViolationException ex) {
        Map<String, String> violations = new HashMap<>();
        ex.getConstraintViolations().forEach(cv ->
            violations.put(cv.getPropertyPath().toString(), cv.getMessage())
        );

        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.UNPROCESSABLE_ENTITY, "Violations de contraintes");
        detail.setProperty("violations", violations);
        return detail;
    }

    // ── 500 Internal Server Error ─────────────────────────────────────────
    @ExceptionHandler(Exception.class)
    public ProblemDetail handleGeneric(Exception ex, HttpServletRequest request) {
        log.error("Erreur inattendue sur {} {}", request.getMethod(), request.getRequestURI(), ex);
        return ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "Une erreur inattendue s'est produite. Référence : " + UUID.randomUUID()
        );
    }
}
```

---

## 15. Bonnes pratiques et patterns

### 15.1 Éviter le problème N+1

```java
// MAUVAIS : N+1 query
@Query("SELECT e FROM Employee e")  // Charge les employés mais PAS les départements
List<Employee> findAll();

// Dans le service :
List<Employee> employees = repository.findAll();
employees.forEach(e -> {
    System.out.println(e.getDepartment().getName()); // BOOM : 1 requête par employé !
});

// BON : JOIN FETCH
@Query("SELECT e FROM Employee e LEFT JOIN FETCH e.department")
List<Employee> findAllWithDepartment();

// BON : @EntityGraph
@EntityGraph(attributePaths = {"department", "projects"})
@Override
List<Employee> findAll();

// BON : Batch size dans les properties
// hibernate.default_batch_fetch_size=20
// → Hibernate génère : SELECT * FROM departments WHERE id IN (1, 2, 3, ..., 20)
```

### 15.2 Transactions readOnly

```java
@Service
public class EmployeeQueryService {

    // TOUJOURS utiliser @Transactional(readOnly = true) pour les lectures
    // Avantages :
    // 1. Hibernate n'effectue PAS le dirty checking (pas de snapshot en mémoire)
    // 2. Le SGBD peut optimiser (répliques en lecture, skip de verrous)
    // 3. Protection contre les modifications accidentelles
    @Transactional(readOnly = true)
    public Page<EmployeeResponseDTO> findAll(Pageable pageable) { ... }

    @Transactional(readOnly = true)
    public EmployeeResponseDTO findById(Long id) { ... }

    // Modifier : @Transactional sans readOnly
    @Transactional
    public EmployeeResponseDTO create(EmployeeRequestDTO dto) { ... }
}
```

### 15.3 Utiliser les DTOs dans les requêtes

```java
// MAUVAIS : Charger toute l'entité pour juste afficher le nom
@Query("SELECT e FROM Employee e WHERE e.department.id = :id")
List<Employee> findByDepartment(@Param("id") Long id); // Charge TOUS les champs

// BON : Projection, ne charger que ce dont on a besoin
public record EmployeeNameDTO(Long id, String firstName, String lastName) {}

@Query("SELECT new com.allianz.dto.EmployeeNameDTO(e.id, e.firstName, e.lastName) " +
       "FROM Employee e WHERE e.department.id = :id")
List<EmployeeNameDTO> findNamesByDepartment(@Param("id") Long id);
```

### 15.4 Gestion des relations bidirectionnelles

```java
@Entity
public class Department {
    @OneToMany(mappedBy = "department", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Employee> employees = new ArrayList<>();

    // TOUJOURS créer des méthodes helper pour maintenir la cohérence
    public void addEmployee(Employee employee) {
        employees.add(employee);
        employee.setDepartment(this); // Maintenir le côté enfant
    }

    public void removeEmployee(Employee employee) {
        employees.remove(employee);
        employee.setDepartment(null); // Maintenir le côté enfant
    }
}
```

### 15.5 Éviter les `@Column(unique = true)` implicites

```java
// MAUVAIS : Spring génère une contrainte sans nom explicite
@Column(unique = true)
private String email;
// → Contrainte nommée automatiquement par Hibernate/BDD → difficile à identifier dans les logs

// BON : Nommer explicitement les contraintes
@Table(uniqueConstraints = @UniqueConstraint(name = "uk_employee_email", columnNames = "email"))
@Entity
public class Employee {
    @Column(nullable = false, length = 255) // Pas de unique = true ici
    private String email;
}
```

---

## 16. Exercices pratiques

### Exercice 1 — Cycle de vie JPA (45 min)

1. Créer un projet simple avec JPA + H2
2. Créer une entité `Product` avec tous les états
3. Écrire un test qui démontre les 4 états : TRANSIENT → MANAGED → DETACHED → REMOVED
4. Vérifier le dirty checking : modifier une entité sans `save()` et observer l'UPDATE généré

### Exercice 2 — Relations JPA (2h)

1. Créer les entités : `Customer`, `Order`, `OrderItem`, `Product`
2. Relations :
   - Customer 1 → N Order (OneToMany)
   - Order 1 → N OrderItem (OneToMany)
   - OrderItem N → 1 Product (ManyToOne)
3. Vérifier avec H2 console que les tables sont créées correctement
4. Créer une commande avec plusieurs articles
5. Observer les requêtes SQL générées avec `show-sql: true`

### Exercice 3 — Spring Data JPA (1h30)

1. Créer des query methods pour :
   - Trouver les commandes d'un client par email
   - Trouver les commandes dont le total est supérieur à un montant
   - Trouver les produits dont le stock est inférieur à un seuil
2. Écrire une `@Query` JPQL avec JOIN FETCH pour éviter N+1
3. Implémenter la pagination sur la liste des commandes

### Exercice 4 — Flyway (1h30)

1. Ajouter Flyway au projet
2. Configurer `ddl-auto: validate`
3. Créer V1__schema.sql avec toutes les tables
4. Créer V2__reference_data.sql avec des données initiales
5. Ajouter une colonne via V3__add_column.sql
6. Vérifier la table `flyway_schema_history`

### Exercice 5 — Validation et Exceptions (1h)

1. Ajouter des contraintes de validation sur tous les DTOs
2. Créer un `GlobalExceptionHandler` complet
3. Tester tous les cas d'erreur avec Postman :
   - Champs manquants → 422
   - Email en doublon → 409
   - ID inexistant → 404
   - Requête mal formée → 400

### Exercice 6 — Specifications (1h30)

1. Implémenter une recherche avancée de produits avec critères dynamiques :
   - Nom (LIKE)
   - Plage de prix
   - Catégorie
   - Disponibilité en stock
2. Tous les critères sont optionnels
3. Résultat paginé et trié

---

## Ressources complémentaires

- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Hibernate ORM User Guide](https://hibernate.org/orm/documentation/6.4/)
- [Flyway Documentation](https://documentation.red-gate.com/flyway)
- [Liquibase Documentation](https://docs.liquibase.com/)
- [Jakarta Bean Validation](https://jakarta.ee/specifications/bean-validation/3.0/)
- [Vlad Mihalcea - Blog sur JPA/Hibernate](https://vladmihalcea.com/)
- [Baeldung - Spring Data JPA](https://www.baeldung.com/the-persistence-layer-with-spring-data-jpa)
