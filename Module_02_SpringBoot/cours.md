# Module 02 — Spring Boot : Fondamentaux et Architecture

> **Niveau** : Senior Fullstack Java/Angular  
> **Durée estimée** : 3 jours  
> **Prérequis** : Java 17+, Maven/Gradle, notions de REST, bases de données relationnelles

---

## Table des matières

1. [Objectifs pédagogiques](#1-objectifs-pédagogiques)
2. [Écosystème Spring](#2-écosystème-spring)
3. [Création d'un projet avec Spring Initializr](#3-création-dun-projet-avec-spring-initializr)
4. [Structure d'un projet Spring Boot](#4-structure-dun-projet-spring-boot)
5. [Les annotations Spring Boot expliquées](#5-les-annotations-spring-boot-expliquées)
6. [Architecture en couches](#6-architecture-en-couches)
7. [Exemple complet : API de gestion d'employés](#7-exemple-complet--api-de-gestion-demployés)
8. [Configuration application.properties / application.yml](#8-configuration-applicationproperties--applicationyml)
9. [Profils Spring](#9-profils-spring)
10. [Logging avec Logback](#10-logging-avec-logback)
11. [Exercices pratiques](#11-exercices-pratiques)

---

## 1. Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

- Comprendre la différence entre Spring Framework et Spring Boot
- Créer un projet Spring Boot from scratch avec Spring Initializr
- Maîtriser toutes les annotations Spring et leur rôle précis
- Implémenter une architecture en couches (Controller / Service / Repository / Entity)
- Créer une API REST complète avec CRUD
- Utiliser Lombok pour réduire le code boilerplate
- Configurer MapStruct pour la conversion Entity ↔ DTO
- Gérer les profils d'environnement (dev, test, prod)
- Configurer et utiliser Logback pour le logging professionnel

---

## 2. Écosystème Spring

### 2.1 Spring Framework : le socle

Spring Framework est un framework Java open-source créé par Rod Johnson en 2003. Il repose sur deux concepts fondamentaux :

**Inversion of Control (IoC)**  
Au lieu que votre code instancie ses dépendances (`new MonService()`), c'est le conteneur Spring qui les crée et les injecte. Votre code est ainsi découplé.

**Dependency Injection (DI)**  
Mécanisme concret de l'IoC : Spring injecte les dépendances dans vos classes via le constructeur, les setters, ou les champs.

```java
// SANS Spring (couplage fort)
public class OrderService {
    private final PaymentService paymentService = new PaymentService(); // couplage fort
}

// AVEC Spring (couplage faible)
@Service
public class OrderService {
    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) { // injection par constructeur
        this.paymentService = paymentService;
    }
}
```

Le conteneur Spring gère le cycle de vie des **Beans** (instances d'objets gérés par Spring).

### 2.2 Les modules de Spring Framework

| Module | Rôle |
|--------|------|
| Spring Core | IoC Container, DI |
| Spring MVC | Web MVC, REST API |
| Spring Data | Accès aux données (JPA, MongoDB, Redis…) |
| Spring Security | Authentification & Autorisation |
| Spring AOP | Programmation orientée aspects |
| Spring Batch | Traitement par lots |
| Spring Cloud | Microservices, configuration distribuée |
| Spring WebFlux | Programmation réactive |

### 2.3 Spring Boot : la révolution

Spring Boot (lancé en 2014) résout le problème de la **complexité de configuration** de Spring Framework.

**Avant Spring Boot**, il fallait :
- Des centaines de lignes de configuration XML ou Java
- Gérer manuellement les dépendances compatibles
- Configurer un serveur d'application (Tomcat, JBoss…)
- Écrire des fichiers `web.xml`, `applicationContext.xml`, etc.

**Avec Spring Boot** :
- **Auto-configuration** : Spring Boot détecte les librairies dans le classpath et se configure automatiquement
- **Starters** : dépendances groupées et pré-configurées (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`…)
- **Serveur embarqué** : Tomcat/Jetty/Undertow inclus, l'app se lance avec `java -jar`
- **Opinionated defaults** : des choix sensés par défaut que vous pouvez surcharger

```
Spring Framework  =  Les briques de construction
Spring Boot       =  L'usine qui assemble tout automatiquement
```

### 2.4 Comparaison directe

| Critère | Spring Framework | Spring Boot |
|---------|-----------------|-------------|
| Configuration | Manuelle (XML ou Java) | Automatique |
| Serveur | Externe (déploiement WAR) | Embarqué (JAR exécutable) |
| Démarrage projet | Complexe | Rapide (Initializr) |
| Dépendances | Gestion manuelle | Starters pré-configurés |
| Courbe d'apprentissage | Élevée | Modérée |
| Flexibilité | Totale | Très haute (tout est surchargeable) |

---

## 3. Création d'un projet avec Spring Initializr

### 3.1 Via start.spring.io

Rendez-vous sur [https://start.spring.io](https://start.spring.io) et configurez :

```
Project      : Maven
Language     : Java
Spring Boot  : 3.2.x (LTS recommandé)
Group        : com.allianz
Artifact     : employee-api
Name         : employee-api
Description  : API de gestion des employés
Package name : com.allianz.employee
Packaging    : Jar
Java         : 17
```

### 3.2 Dépendances à sélectionner et leur rôle

**Spring Web** (`spring-boot-starter-web`)
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
Inclut : Spring MVC, Jackson (JSON), Tomcat embarqué, validation HTTP.  
Permet de créer des endpoints REST avec `@RestController`.

**Spring Data JPA** (`spring-boot-starter-data-jpa`)
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```
Inclut : Hibernate (implémentation JPA), Spring Data, gestion des transactions.  
Permet d'interagir avec la base de données via des interfaces Repository.

**PostgreSQL Driver**
```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```
Driver JDBC pour PostgreSQL. `scope=runtime` car il n'est pas nécessaire à la compilation.

**H2 Database** (pour les tests)
```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```
Base de données en mémoire, parfaite pour les tests unitaires et d'intégration.

**Lombok**
```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```
Génère le code boilerplate (getters, setters, constructeurs, toString, equals/hashCode) via annotations.  
`optional=true` signifie qu'il n'est pas transmis aux projets dépendants.

**MapStruct**
```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version>
</dependency>
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct-processor</artifactId>
    <version>1.5.5.Final</version>
    <scope>provided</scope>
</dependency>
```
Génère les classes de mapping Entity ↔ DTO à la compilation (zéro réflexion, très performant).

**Spring Boot Validation** (`spring-boot-starter-validation`)
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```
Intègre Hibernate Validator pour les annotations `@NotNull`, `@Size`, `@Email`, etc.

**Spring Boot Actuator** (`spring-boot-starter-actuator`)
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
Expose des endpoints de monitoring : `/actuator/health`, `/actuator/info`, `/actuator/metrics`.

**SpringDoc OpenAPI** (documentation Swagger)
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```
Génère automatiquement la documentation Swagger/OpenAPI accessible sur `/swagger-ui.html`.

### 3.3 Configuration du plugin Maven avec Lombok + MapStruct

Pour que Lombok et MapStruct fonctionnent ensemble, il faut configurer le plugin de compilation :

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.11.0</version>
            <configuration>
                <source>17</source>
                <target>17</target>
                <annotationProcessorPaths>
                    <!-- Lombok DOIT venir avant MapStruct -->
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>${lombok.version}</version>
                    </path>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>1.5.5.Final</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
                <excludes>
                    <exclude>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                    </exclude>
                </excludes>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

## 4. Structure d'un projet Spring Boot

### 4.1 Arborescence standard

```
employee-api/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/allianz/employee/
│   │   │       ├── EmployeeApiApplication.java      ← Point d'entrée
│   │   │       ├── config/
│   │   │       │   ├── OpenApiConfig.java
│   │   │       │   └── WebConfig.java
│   │   │       ├── controller/
│   │   │       │   └── EmployeeController.java      ← Couche web (REST)
│   │   │       ├── service/
│   │   │       │   ├── EmployeeService.java          ← Interface
│   │   │       │   └── impl/
│   │   │       │       └── EmployeeServiceImpl.java  ← Implémentation
│   │   │       ├── repository/
│   │   │       │   └── EmployeeRepository.java       ← Accès données
│   │   │       ├── entity/
│   │   │       │   └── EmployeeEntity.java           ← Modèle BDD
│   │   │       ├── dto/
│   │   │       │   ├── EmployeeRequestDTO.java       ← Entrée API
│   │   │       │   └── EmployeeResponseDTO.java      ← Sortie API
│   │   │       ├── mapper/
│   │   │       │   └── EmployeeMapper.java           ← Conversion Entity ↔ DTO
│   │   │       └── exception/
│   │   │           ├── EmployeeNotFoundException.java
│   │   │           └── GlobalExceptionHandler.java
│   │   └── resources/
│   │       ├── application.yml                       ← Config principale
│   │       ├── application-dev.yml                   ← Config développement
│   │       ├── application-prod.yml                  ← Config production
│   │       └── logback-spring.xml                    ← Config logging
│   └── test/
│       └── java/
│           └── com/allianz/employee/
│               ├── controller/
│               │   └── EmployeeControllerTest.java
│               └── service/
│                   └── EmployeeServiceTest.java
├── pom.xml
└── README.md
```

### 4.2 Convention de nommage des packages

| Package | Contenu | Convention |
|---------|---------|------------|
| `controller` | Classes `@RestController` | `XxxController.java` |
| `service` | Interfaces service | `XxxService.java` |
| `service/impl` | Implémentations service | `XxxServiceImpl.java` |
| `repository` | Interfaces `@Repository` | `XxxRepository.java` |
| `entity` | Classes `@Entity` | `XxxEntity.java` |
| `dto` | Data Transfer Objects | `XxxRequestDTO.java`, `XxxResponseDTO.java` |
| `mapper` | Interfaces MapStruct | `XxxMapper.java` |
| `exception` | Exceptions custom + handler | `XxxException.java`, `GlobalExceptionHandler.java` |
| `config` | Beans de configuration | `XxxConfig.java` |

---

## 5. Les annotations Spring Boot expliquées

### 5.1 `@SpringBootApplication`

```java
@SpringBootApplication
public class EmployeeApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(EmployeeApiApplication.class, args);
    }
}
```

`@SpringBootApplication` est une **annotation composite** qui regroupe trois annotations :

```
@SpringBootApplication
    ├── @Configuration
    │       └── Indique que cette classe définit des Beans Spring (@Bean methods)
    ├── @EnableAutoConfiguration
    │       └── Active l'auto-configuration : Spring Boot lit le classpath et configure
    │           automatiquement Tomcat, Jackson, DataSource, etc.
    └── @ComponentScan
            └── Scanne le package courant ET tous les sous-packages
                pour détecter @Component, @Service, @Repository, @Controller
```

**Paramètres optionnels :**
```java
@SpringBootApplication(
    exclude = {DataSourceAutoConfiguration.class}, // Exclure une auto-config
    scanBasePackages = {"com.allianz", "com.external"} // Scanner d'autres packages
)
```

**Point d'attention** : Placez toujours `EmployeeApiApplication.java` à la racine du package principal (`com.allianz.employee`), jamais dans un sous-package. Sinon, le scan ne couvrira pas toutes vos classes.

---

### 5.2 Annotations Web : `@RestController`, `@Controller`

#### `@Controller`

```java
@Controller
public class PageController {
    @GetMapping("/accueil")
    public String accueil(Model model) {
        model.addAttribute("titre", "Bienvenue");
        return "accueil"; // Retourne le nom du template Thymeleaf
    }
}
```

`@Controller` marque une classe comme contrôleur Spring MVC. Les méthodes retournent généralement le **nom d'une vue** (Thymeleaf, JSP…). C'est `@Component` + logique MVC.

#### `@RestController`

```java
@RestController
public class EmployeeController {
    @GetMapping("/employees")
    public List<EmployeeResponseDTO> getAll() {
        return employeeService.findAll(); // Sérialisé en JSON automatiquement
    }
}
```

`@RestController` = `@Controller` + `@ResponseBody`  
Toutes les méthodes retournent directement des objets sérialisés en JSON (via Jackson).  
C'est l'annotation à utiliser pour **toutes vos API REST**.

---

### 5.3 Annotations de mapping HTTP

#### `@RequestMapping`

```java
@RestController
@RequestMapping("/api/v1/employees") // Préfixe pour toutes les routes du contrôleur
public class EmployeeController {
    // Toutes les routes commenceront par /api/v1/employees
}
```

`@RequestMapping` peut s'appliquer sur une classe (préfixe commun) ou sur une méthode.

```java
// Équivalent complet avec tous les attributs
@RequestMapping(
    value = "/employees",
    method = RequestMethod.GET,
    produces = MediaType.APPLICATION_JSON_VALUE,
    consumes = MediaType.APPLICATION_JSON_VALUE,
    headers = "X-API-VERSION=1"
)
```

#### `@GetMapping` — Récupérer des données

```java
@GetMapping                          // GET /api/v1/employees
public List<EmployeeResponseDTO> getAll() { ... }

@GetMapping("/{id}")                 // GET /api/v1/employees/123
public EmployeeResponseDTO getById(@PathVariable Long id) { ... }

@GetMapping("/search")               // GET /api/v1/employees/search?name=Dupont
public List<EmployeeResponseDTO> search(@RequestParam String name) { ... }
```

#### `@PostMapping` — Créer une ressource

```java
@PostMapping                         // POST /api/v1/employees
@ResponseStatus(HttpStatus.CREATED)  // Retourne 201 Created
public EmployeeResponseDTO create(@Valid @RequestBody EmployeeRequestDTO dto) { ... }
```

#### `@PutMapping` — Remplacer complètement une ressource

```java
@PutMapping("/{id}")                 // PUT /api/v1/employees/123
public EmployeeResponseDTO update(
        @PathVariable Long id,
        @Valid @RequestBody EmployeeRequestDTO dto) { ... }
```

**Règle** : `@PutMapping` remplace TOUTE la ressource. Si vous n'envoyez pas un champ, il devient null.

#### `@PatchMapping` — Mise à jour partielle

```java
@PatchMapping("/{id}/salary")        // PATCH /api/v1/employees/123/salary
public EmployeeResponseDTO updateSalary(
        @PathVariable Long id,
        @RequestBody Map<String, Object> updates) { ... }
```

**Règle** : `@PatchMapping` met à jour uniquement les champs fournis.

#### `@DeleteMapping` — Supprimer une ressource

```java
@DeleteMapping("/{id}")              // DELETE /api/v1/employees/123
@ResponseStatus(HttpStatus.NO_CONTENT) // Retourne 204 No Content
public void delete(@PathVariable Long id) { ... }
```

---

### 5.4 Annotations de stéréotype : `@Service`, `@Repository`, `@Component`

Ces trois annotations dérivent toutes de `@Component`. Elles permettent au scan de composants de Spring de détecter et enregistrer les beans. Leur différence est **sémantique et technique**.

#### `@Component`

```java
@Component
public class EmailValidator {
    public boolean isValid(String email) {
        return email != null && email.contains("@");
    }
}
```

Annotation générique pour tout bean Spring qui n'est ni un service métier, ni un repository, ni un contrôleur. Utilisée pour les utilitaires, validators, helpers.

#### `@Service`

```java
@Service
@Slf4j
public class EmployeeServiceImpl implements EmployeeService {
    // Contient la logique métier
    // Spring crée un seul bean (singleton par défaut)
}
```

Marque une classe comme **service métier**. Sémantiquement, c'est ici que vit la logique applicative. Spring peut y appliquer des aspects (AOP) spécifiques aux services. Supporte nativement `@Transactional`.

#### `@Repository`

```java
@Repository
public interface EmployeeRepository extends JpaRepository<EmployeeEntity, Long> {
    // Spring Data génère l'implémentation automatiquement
}
```

Marque une classe/interface comme **composant d'accès aux données**. Avantage technique majeur : Spring traduit les exceptions JDBC/JPA en `DataAccessException` Spring (hiérarchie unifiée).

**Différences résumées :**

| Annotation | Couche | Rôle | Avantage technique |
|------------|--------|------|--------------------|
| `@Component` | Quelconque | Bean générique | Aucun spécifique |
| `@Service` | Service | Logique métier | AOP, lisibilité |
| `@Repository` | Data Access | Accès BDD | Traduction exceptions |
| `@Controller` | Web | Contrôleur MVC | MVC, vue |
| `@RestController` | Web | API REST | `@ResponseBody` inclus |

---

### 5.5 Injection de dépendances : `@Autowired`, `@Bean`, `@Configuration`

#### `@Autowired`

```java
// 1. Injection par champ (DÉCONSEILLÉE en production)
@Service
public class EmployeeServiceImpl {
    @Autowired // Spring injecte automatiquement le bean EmployeeRepository
    private EmployeeRepository repository;
}

// 2. Injection par setter (rarement utilisée)
@Service
public class EmployeeServiceImpl {
    private EmployeeRepository repository;

    @Autowired
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }
}

// 3. Injection par constructeur (RECOMMANDÉE - implicite avec Lombok @RequiredArgsConstructor)
@Service
@RequiredArgsConstructor // Lombok génère le constructeur avec les champs final
public class EmployeeServiceImpl {
    private final EmployeeRepository repository; // final => injection par constructeur
}
```

**Pourquoi préférer l'injection par constructeur ?**
- Permet l'immutabilité (`final`)
- Facilite les tests unitaires (instanciation sans Spring)
- Détecte les dépendances circulaires à la compilation
- Conforme au principe de substitution de Liskov

#### `@Bean`

```java
@Configuration
public class AppConfig {

    @Bean // Déclare un bean géré par Spring
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }

    @Bean("customRestTemplate")
    public RestTemplate restTemplate() {
        RestTemplate template = new RestTemplate();
        template.setRequestFactory(new HttpComponentsClientHttpRequestFactory());
        return template;
    }
}
```

`@Bean` s'utilise sur des méthodes dans une classe `@Configuration`. Quand Spring démarre, il appelle ces méthodes et enregistre les objets retournés comme beans dans le contexte.

#### `@Configuration`

```java
@Configuration
@EnableWebSecurity // Active Spring Security
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated()
        );
        return http.build();
    }
}
```

`@Configuration` indique que la classe contient des définitions de beans. Toutes les méthodes `@Bean` y sont des méthodes d'usine.

---

### 5.6 Injection de configuration : `@Value`, `@ConfigurationProperties`

#### `@Value`

```java
@Service
public class EmailService {

    @Value("${email.smtp.host}")              // Injecte la valeur de application.yml
    private String smtpHost;

    @Value("${email.smtp.port:587}")          // Valeur par défaut : 587
    private int smtpPort;

    @Value("${app.name:Employee API}")        // Par défaut "Employee API"
    private String appName;

    @Value("#{T(java.lang.Math).PI}")         // SpEL : injecte PI
    private double pi;

    @Value("${app.allowed-origins:*}")
    private String[] allowedOrigins;          // Peut injecter un tableau
}
```

#### `@ConfigurationProperties` (recommandé pour les configurations complexes)

```java
// application.yml
// app:
//   mail:
//     host: smtp.gmail.com
//     port: 587
//     username: contact@allianz.com
//     enabled: true

@Component
@ConfigurationProperties(prefix = "app.mail")
@Data // Lombok : génère getters/setters nécessaires pour le binding
@Validated // Active la validation des propriétés
public class MailProperties {

    @NotBlank
    private String host;

    @Min(1) @Max(65535)
    private int port;

    @Email
    private String username;

    private boolean enabled = true; // valeur par défaut
}
```

**Avantages de `@ConfigurationProperties` vs `@Value`** :
- Regroupe les propriétés liées dans un POJO
- Support de la validation avec `@Validated`
- Auto-complétion dans les IDE
- Refactoring plus facile
- Supporte les listes, maps, objets imbriqués

---

### 5.7 Annotations JPA : Mapping Objet-Relationnel

#### `@Entity` et `@Table`

```java
@Entity // Marque la classe comme entité JPA (table en BDD)
@Table(
    name = "employees",                    // Nom de la table (par défaut : nom de la classe)
    schema = "hr",                         // Schéma BDD
    uniqueConstraints = {
        @UniqueConstraint(
            name = "uk_employee_email",    // Nom de la contrainte
            columnNames = {"email"}        // Colonnes concernées
        )
    },
    indexes = {
        @Index(name = "idx_employee_dept", columnList = "department_id")
    }
)
public class EmployeeEntity { ... }
```

#### `@Id` et `@GeneratedValue`

```java
@Id // Marque le champ comme clé primaire
@GeneratedValue(strategy = GenerationType.IDENTITY)
// IDENTITY     : AUTO_INCREMENT en SQL, délègue au SGBD (MySQL, PostgreSQL avec SERIAL)
// SEQUENCE     : Utilise une séquence BDD (PostgreSQL, Oracle) - plus performant en batch
// TABLE        : Utilise une table dédiée (portable mais lent)
// AUTO         : Spring choisit la stratégie selon le SGBD
// UUID         : Génère un UUID v4
private Long id;

// Avec UUID
@Id
@GeneratedValue(strategy = GenerationType.UUID)
@Column(name = "id", updatable = false, nullable = false)
private UUID id;
```

#### `@Column`

```java
@Column(
    name = "first_name",        // Nom de la colonne en BDD
    nullable = false,           // NOT NULL
    length = 100,               // VARCHAR(100) - ignoré pour Integer, Date...
    unique = false,             // Pas de contrainte UNIQUE ici
    updatable = true,           // Peut être mis à jour (true par défaut)
    insertable = true,          // Inclus dans les INSERT (true par défaut)
    columnDefinition = "VARCHAR(100) DEFAULT 'Inconnu'" // DDL custom
)
private String firstName;
```

#### Relations JPA

**`@ManyToOne` — Plusieurs employés dans un département**

```java
@ManyToOne(fetch = FetchType.LAZY) // Chargé uniquement quand accédé
@JoinColumn(
    name = "department_id",          // Colonne FK dans la table employees
    referencedColumnName = "id",     // Colonne PK dans la table departments
    nullable = false,
    foreignKey = @ForeignKey(name = "fk_employee_department")
)
private DepartmentEntity department;
```

**`@OneToMany` — Un département contient plusieurs employés**

```java
// Dans DepartmentEntity
@OneToMany(
    mappedBy = "department",     // Référence le champ @ManyToOne dans EmployeeEntity
    cascade = CascadeType.ALL,   // Les opérations se propagent aux employés
    orphanRemoval = true,        // Supprime un employé s'il n'est plus dans le département
    fetch = FetchType.LAZY       // Toujours LAZY pour les collections !
)
private List<EmployeeEntity> employees = new ArrayList<>();
```

**`@ManyToMany` — Employés et projets**

```java
// Dans EmployeeEntity
@ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
@JoinTable(
    name = "employee_project",                              // Table de jointure
    joinColumns = @JoinColumn(name = "employee_id"),        // FK vers employees
    inverseJoinColumns = @JoinColumn(name = "project_id")   // FK vers projects
)
private Set<ProjectEntity> projects = new HashSet<>();

// Dans ProjectEntity (côté inverse)
@ManyToMany(mappedBy = "projects")
private Set<EmployeeEntity> employees = new HashSet<>();
```

**`@OneToOne` — Employé et contrat**

```java
// Dans EmployeeEntity
@OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
@JoinColumn(name = "contract_id", referencedColumnName = "id")
private ContractEntity contract;
```

---

### 5.8 Annotations de binding HTTP : `@RequestBody`, `@PathVariable`, `@RequestParam`

#### `@RequestBody`

```java
@PostMapping
public EmployeeResponseDTO create(@Valid @RequestBody EmployeeRequestDTO dto) {
    // Jackson désérialise le JSON du corps de la requête en objet Java
    // @Valid déclenche la validation des contraintes (Bean Validation)
    return employeeService.create(dto);
}
```

Le corps de la requête HTTP est converti automatiquement depuis JSON vers l'objet Java.

#### `@PathVariable`

```java
// Route : GET /api/v1/employees/123
@GetMapping("/{id}")
public EmployeeResponseDTO getById(@PathVariable Long id) { ... }

// Plusieurs variables
// Route : GET /api/v1/departments/5/employees/123
@GetMapping("/departments/{deptId}/employees/{empId}")
public EmployeeResponseDTO getEmployee(
        @PathVariable Long deptId,
        @PathVariable Long empId) { ... }

// Avec nom différent si le paramètre Java ne correspond pas au placeholder
@GetMapping("/{employee-id}")
public EmployeeResponseDTO getById(@PathVariable("employee-id") Long id) { ... }
```

#### `@RequestParam`

```java
// Route : GET /api/v1/employees?name=Dupont&active=true&page=0&size=20
@GetMapping
public Page<EmployeeResponseDTO> search(
        @RequestParam(required = false) String name,           // Optionnel
        @RequestParam(defaultValue = "true") boolean active,   // Valeur par défaut
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size) { ... }
```

#### `@ResponseBody`

Implicite dans `@RestController`. Force la sérialisation JSON de l'objet retourné.

#### `@ResponseStatus`

```java
@ResponseStatus(HttpStatus.CREATED)        // 201 pour les créations
@PostMapping

@ResponseStatus(HttpStatus.NO_CONTENT)     // 204 pour les suppressions
@DeleteMapping("/{id}")

@ResponseStatus(HttpStatus.ACCEPTED)       // 202 pour les traitements asynchrones
@PostMapping("/async-process")
```

---

### 5.9 Logging avec `@Slf4j` (Lombok + Logback)

```java
@RestController
@Slf4j // Lombok génère : private static final Logger log = LoggerFactory.getLogger(EmployeeController.class);
public class EmployeeController {

    @GetMapping("/{id}")
    public EmployeeResponseDTO getById(@PathVariable Long id) {
        log.debug("Récupération de l'employé avec id={}", id);   // Debug : détails techniques

        try {
            EmployeeResponseDTO employee = employeeService.findById(id);
            log.info("Employé trouvé : {}", employee.getEmail());  // Info : événement normal
            return employee;
        } catch (EmployeeNotFoundException e) {
            log.warn("Employé non trouvé pour id={}", id);          // Warn : situation anormale mais gérée
            throw e;
        } catch (Exception e) {
            log.error("Erreur inattendue lors de la récupération de l'employé {}", id, e); // Error + stack trace
            throw e;
        }
    }
}
```

**Niveaux de log (du plus verbeux au moins verbeux) :**

```
TRACE → DEBUG → INFO → WARN → ERROR → FATAL (OFF)
```

**Règle** : En production, le niveau est généralement `INFO` ou `WARN`. En développement, `DEBUG`.

**Important** : Utilisez toujours le pattern `log.debug("Valeur={}", variable)` et jamais `log.debug("Valeur=" + variable)`. La concaténation est évaluée même si le niveau n'est pas actif, le pattern est lazily evaluated.

---

### 5.10 Annotations Lombok

Lombok est un processeur d'annotations Java qui génère du code boilerplate à la compilation.

#### `@Data`

```java
@Data // Génère : @Getter + @Setter + @ToString + @EqualsAndHashCode + @RequiredArgsConstructor
public class EmployeeRequestDTO {
    private String firstName;
    private String lastName;
    private String email;
}
```

**Attention** : N'utilisez PAS `@Data` sur les entités JPA ! Le `@EqualsAndHashCode` généré peut causer des problèmes avec le lazy loading.

#### `@Builder`

```java
@Builder // Génère le pattern Builder
@NoArgsConstructor
@AllArgsConstructor
public class EmployeeResponseDTO {
    private Long id;
    private String firstName;
    private String lastName;
    private String email;
    private BigDecimal salary;
}

// Utilisation
EmployeeResponseDTO dto = EmployeeResponseDTO.builder()
    .id(1L)
    .firstName("Jean")
    .lastName("Dupont")
    .email("jean.dupont@allianz.com")
    .salary(new BigDecimal("45000.00"))
    .build();
```

#### `@NoArgsConstructor`, `@AllArgsConstructor`, `@RequiredArgsConstructor`

```java
@NoArgsConstructor  // Génère : public EmployeeEntity() {}
@AllArgsConstructor // Génère : public EmployeeEntity(Long id, String firstName, ...)
@RequiredArgsConstructor // Génère un constructeur pour tous les champs final ou @NonNull
public class EmployeeEntity { ... }
```

#### `@Getter` et `@Setter`

```java
@Entity
@Getter // Génère getters pour tous les champs
@Setter // Génère setters pour tous les champs
public class EmployeeEntity {
    private Long id;
    private String firstName;

    @Setter(AccessLevel.NONE) // Pas de setter pour ce champ
    private LocalDateTime createdAt;
}
```

#### `@ToString`

```java
@ToString(exclude = {"password", "department"}) // Exclure les champs sensibles ou circulaires
public class EmployeeEntity { ... }
```

#### Combinaison recommandée pour les entités JPA

```java
@Entity
@Table(name = "employees")
@Getter
@Setter
@NoArgsConstructor
@ToString(exclude = {"department", "projects"}) // Évite les boucles infinies
@EqualsAndHashCode(onlyExplicitlyIncluded = true) // Basé uniquement sur l'id
public class EmployeeEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include // Seul l'id est utilisé pour equals/hashCode
    private Long id;

    // ...autres champs
}
```

---

## 6. Architecture en couches

### 6.1 Le flux d'une requête HTTP

```
Client HTTP
    │
    ▼
[Controller]          ← Reçoit la requête HTTP, valide @RequestBody, délègue au Service
    │  RequestDTO
    ▼
[Service]             ← Logique métier, orchestration, transactions
    │  Entity
    ▼
[Repository]          ← Accès BDD via Spring Data JPA
    │
    ▼
[Base de données]     ← PostgreSQL, H2, MySQL...
    │
    ▲
[Repository]          ← Retourne Entity
    │  Entity
    ▲
[Service]             ← Transforme Entity → ResponseDTO (via Mapper)
    │  ResponseDTO
    ▲
[Controller]          ← Retourne ResponseDTO sérialisé en JSON
    │
    ▲
Client HTTP           ← Reçoit le JSON
```

### 6.2 Pourquoi séparer Entity et DTO ?

| Entity | DTO |
|--------|-----|
| Représente la structure BDD | Représente le contrat API |
| Peut avoir des relations JPA | N'a pas de cycle de dépendances |
| Peut contenir des champs sensibles (password) | N'expose que ce dont le client a besoin |
| Lié au schéma de la BDD | Lié au besoin fonctionnel |
| Modifié lors de migrations | Versionneable indépendamment |

---

## 7. Exemple complet : API de gestion d'employés

### 7.1 `EmployeeEntity.java`

```java
package com.allianz.employee.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;

@Entity
@Table(
    name = "employees",
    uniqueConstraints = @UniqueConstraint(name = "uk_emp_email", columnNames = "email")
)
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = "department")
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class EmployeeEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    @Column(name = "first_name", nullable = false, length = 100)
    private String firstName;

    @Column(name = "last_name", nullable = false, length = 100)
    private String lastName;

    @Column(name = "email", nullable = false, unique = true, length = 255)
    private String email;

    @Column(name = "phone", length = 20)
    private String phone;

    @Column(name = "salary", precision = 15, scale = 2)
    private BigDecimal salary;

    @Column(name = "hire_date", nullable = false)
    private LocalDate hireDate;

    @Enumerated(EnumType.STRING) // Stocke "ACTIVE", "INACTIVE" en BDD (pas 0, 1)
    @Column(name = "status", nullable = false, length = 20)
    private EmployeeStatus status = EmployeeStatus.ACTIVE;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id", foreignKey = @ForeignKey(name = "fk_emp_dept"))
    private DepartmentEntity department;

    @CreationTimestamp // Hibernate remplit automatiquement à la création
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp // Hibernate met à jour automatiquement à chaque modification
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    public enum EmployeeStatus {
        ACTIVE, INACTIVE, ON_LEAVE
    }
}
```

### 7.2 `EmployeeRepository.java`

```java
package com.allianz.employee.repository;

import com.allianz.employee.entity.EmployeeEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@Repository
public interface EmployeeRepository extends JpaRepository<EmployeeEntity, Long> {

    // Spring Data génère automatiquement l'implémentation à partir du nom de la méthode

    Optional<EmployeeEntity> findByEmail(String email);

    boolean existsByEmail(String email);

    List<EmployeeEntity> findByLastNameContainingIgnoreCase(String lastName);

    List<EmployeeEntity> findByDepartmentId(Long departmentId);

    List<EmployeeEntity> findBySalaryBetween(BigDecimal min, BigDecimal max);

    Page<EmployeeEntity> findByStatus(EmployeeEntity.EmployeeStatus status, Pageable pageable);

    // JPQL : langage de requête orienté objet (utilise les noms de classes Java, pas les tables)
    @Query("SELECT e FROM EmployeeEntity e WHERE e.department.name = :deptName AND e.status = 'ACTIVE'")
    List<EmployeeEntity> findActiveByDepartmentName(@Param("deptName") String departmentName);

    // SQL natif avec nativeQuery=true
    @Query(value = "SELECT * FROM employees WHERE salary > :threshold ORDER BY salary DESC LIMIT :limit",
           nativeQuery = true)
    List<EmployeeEntity> findTopEarners(@Param("threshold") BigDecimal threshold, @Param("limit") int limit);

    // @Modifying : nécessaire pour UPDATE et DELETE
    // @Transactional : la méthode s'exécute dans une transaction
    @Modifying
    @Transactional
    @Query("UPDATE EmployeeEntity e SET e.status = :status WHERE e.department.id = :deptId")
    int updateStatusByDepartment(@Param("deptId") Long departmentId,
                                  @Param("status") EmployeeEntity.EmployeeStatus status);
}
```

### 7.3 `EmployeeDTO.java`

```java
package com.allianz.employee.dto;

import jakarta.validation.constraints.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;

// DTO pour les requêtes entrantes (POST, PUT)
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class EmployeeRequestDTO {

    @NotBlank(message = "Le prénom est obligatoire")
    @Size(min = 2, max = 100, message = "Le prénom doit avoir entre 2 et 100 caractères")
    private String firstName;

    @NotBlank(message = "Le nom est obligatoire")
    @Size(min = 2, max = 100)
    private String lastName;

    @NotBlank(message = "L'email est obligatoire")
    @Email(message = "Format d'email invalide")
    private String email;

    @Pattern(regexp = "^\\+?[0-9]{10,15}$", message = "Numéro de téléphone invalide")
    private String phone;

    @NotNull(message = "Le salaire est obligatoire")
    @DecimalMin(value = "1000.00", message = "Le salaire minimum est 1000€")
    @DecimalMax(value = "999999.99", message = "Le salaire maximum est 999 999,99€")
    private BigDecimal salary;

    @NotNull(message = "La date d'embauche est obligatoire")
    @PastOrPresent(message = "La date d'embauche ne peut pas être dans le futur")
    private LocalDate hireDate;

    private Long departmentId;
}

// DTO pour les réponses sortantes (GET)
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class EmployeeResponseDTO {

    private Long id;
    private String firstName;
    private String lastName;
    private String email;
    private String phone;
    private BigDecimal salary;
    private LocalDate hireDate;
    private String status;
    private String departmentName;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

### 7.4 `EmployeeMapper.java` (MapStruct)

```java
package com.allianz.employee.mapper;

import com.allianz.employee.dto.EmployeeRequestDTO;
import com.allianz.employee.dto.EmployeeResponseDTO;
import com.allianz.employee.entity.EmployeeEntity;
import org.mapstruct.*;

import java.util.List;

@Mapper(
    componentModel = "spring",         // Génère un bean Spring (@Component)
    nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE // Pour les PATCH
)
public interface EmployeeMapper {

    // Mapping RequestDTO → Entity
    @Mapping(target = "id", ignore = true)              // Jamais depuis le client
    @Mapping(target = "createdAt", ignore = true)       // Géré par Hibernate
    @Mapping(target = "updatedAt", ignore = true)       // Géré par Hibernate
    @Mapping(target = "status", constant = "ACTIVE")    // Valeur par défaut à la création
    @Mapping(target = "department", ignore = true)      // Géré dans le service
    EmployeeEntity toEntity(EmployeeRequestDTO dto);

    // Mapping Entity → ResponseDTO
    @Mapping(source = "department.name", target = "departmentName")  // Champ imbriqué
    @Mapping(source = "status", target = "status", qualifiedByName = "statusToString")
    EmployeeResponseDTO toResponseDTO(EmployeeEntity entity);

    // Mapping d'une liste
    List<EmployeeResponseDTO> toResponseDTOList(List<EmployeeEntity> entities);

    // Mise à jour partielle d'une entité existante (pour PUT)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "status", ignore = true)
    @Mapping(target = "department", ignore = true)
    void updateEntityFromDTO(EmployeeRequestDTO dto, @MappingTarget EmployeeEntity entity);

    // Méthode nommée pour la conversion de l'enum
    @Named("statusToString")
    default String statusToString(EmployeeEntity.EmployeeStatus status) {
        return status != null ? status.name() : null;
    }
}
```

### 7.5 `EmployeeService.java` et `EmployeeServiceImpl.java`

```java
package com.allianz.employee.service;

import com.allianz.employee.dto.EmployeeRequestDTO;
import com.allianz.employee.dto.EmployeeResponseDTO;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface EmployeeService {
    EmployeeResponseDTO create(EmployeeRequestDTO dto);
    EmployeeResponseDTO findById(Long id);
    Page<EmployeeResponseDTO> findAll(Pageable pageable);
    EmployeeResponseDTO update(Long id, EmployeeRequestDTO dto);
    void delete(Long id);
}
```

```java
package com.allianz.employee.service.impl;

import com.allianz.employee.dto.EmployeeRequestDTO;
import com.allianz.employee.dto.EmployeeResponseDTO;
import com.allianz.employee.entity.DepartmentEntity;
import com.allianz.employee.entity.EmployeeEntity;
import com.allianz.employee.exception.EmployeeNotFoundException;
import com.allianz.employee.mapper.EmployeeMapper;
import com.allianz.employee.repository.DepartmentRepository;
import com.allianz.employee.repository.EmployeeRepository;
import com.allianz.employee.service.EmployeeService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor // Lombok : génère le constructeur avec EmployeeRepository, EmployeeMapper, DepartmentRepository
@Slf4j
public class EmployeeServiceImpl implements EmployeeService {

    private final EmployeeRepository employeeRepository;
    private final DepartmentRepository departmentRepository;
    private final EmployeeMapper employeeMapper;

    @Override
    @Transactional // La méthode s'exécute dans une transaction
    public EmployeeResponseDTO create(EmployeeRequestDTO dto) {
        log.debug("Création d'un nouvel employé avec email={}", dto.getEmail());

        // Vérification de l'unicité de l'email
        if (employeeRepository.existsByEmail(dto.getEmail())) {
            throw new EmailAlreadyExistsException("Email déjà utilisé : " + dto.getEmail());
        }

        // Conversion DTO → Entity
        EmployeeEntity employee = employeeMapper.toEntity(dto);

        // Résolution de l'association département
        if (dto.getDepartmentId() != null) {
            DepartmentEntity department = departmentRepository.findById(dto.getDepartmentId())
                .orElseThrow(() -> new DepartmentNotFoundException("Département introuvable : " + dto.getDepartmentId()));
            employee.setDepartment(department);
        }

        // Persistance
        EmployeeEntity saved = employeeRepository.save(employee);
        log.info("Employé créé avec succès : id={}, email={}", saved.getId(), saved.getEmail());

        // Conversion Entity → ResponseDTO
        return employeeMapper.toResponseDTO(saved);
    }

    @Override
    @Transactional(readOnly = true) // Optimise la transaction pour la lecture
    public EmployeeResponseDTO findById(Long id) {
        log.debug("Recherche de l'employé id={}", id);

        EmployeeEntity employee = employeeRepository.findById(id)
            .orElseThrow(() -> new EmployeeNotFoundException("Employé introuvable avec id : " + id));

        return employeeMapper.toResponseDTO(employee);
    }

    @Override
    @Transactional(readOnly = true)
    public Page<EmployeeResponseDTO> findAll(Pageable pageable) {
        log.debug("Récupération de tous les employés, page={}, size={}", pageable.getPageNumber(), pageable.getPageSize());
        return employeeRepository.findAll(pageable)
            .map(employeeMapper::toResponseDTO); // Transforme chaque Entity en DTO
    }

    @Override
    @Transactional
    public EmployeeResponseDTO update(Long id, EmployeeRequestDTO dto) {
        log.debug("Mise à jour de l'employé id={}", id);

        EmployeeEntity employee = employeeRepository.findById(id)
            .orElseThrow(() -> new EmployeeNotFoundException("Employé introuvable : " + id));

        // Mise à jour de l'entité avec les données du DTO (MapStruct)
        employeeMapper.updateEntityFromDTO(dto, employee);

        // Mise à jour du département si fourni
        if (dto.getDepartmentId() != null) {
            DepartmentEntity department = departmentRepository.findById(dto.getDepartmentId())
                .orElseThrow(() -> new DepartmentNotFoundException("Département introuvable"));
            employee.setDepartment(department);
        }

        // Pas besoin d'appeler save() : l'entité est dans le contexte de persistance (managed state)
        // Hibernate détecte les changements et génère l'UPDATE automatiquement
        log.info("Employé mis à jour : id={}", id);
        return employeeMapper.toResponseDTO(employee);
    }

    @Override
    @Transactional
    public void delete(Long id) {
        log.debug("Suppression de l'employé id={}", id);

        if (!employeeRepository.existsById(id)) {
            throw new EmployeeNotFoundException("Employé introuvable : " + id);
        }
        employeeRepository.deleteById(id);
        log.info("Employé supprimé : id={}", id);
    }
}
```

### 7.6 `EmployeeController.java`

```java
package com.allianz.employee.controller;

import com.allianz.employee.dto.EmployeeRequestDTO;
import com.allianz.employee.dto.EmployeeResponseDTO;
import com.allianz.employee.service.EmployeeService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/employees")
@RequiredArgsConstructor
@Slf4j
@Tag(name = "Employees", description = "API de gestion des employés")
public class EmployeeController {

    private final EmployeeService employeeService;

    @Operation(summary = "Récupérer tous les employés avec pagination")
    @ApiResponse(responseCode = "200", description = "Liste des employés")
    @GetMapping
    public ResponseEntity<Page<EmployeeResponseDTO>> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(defaultValue = "id") String sortBy,
            @RequestParam(defaultValue = "asc") String direction) {

        Sort sort = direction.equalsIgnoreCase("desc")
            ? Sort.by(sortBy).descending()
            : Sort.by(sortBy).ascending();

        Pageable pageable = PageRequest.of(page, size, sort);
        Page<EmployeeResponseDTO> employees = employeeService.findAll(pageable);

        return ResponseEntity.ok(employees);
    }

    @Operation(summary = "Récupérer un employé par son ID")
    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponseDTO> getById(
            @Parameter(description = "ID de l'employé") @PathVariable Long id) {
        return ResponseEntity.ok(employeeService.findById(id));
    }

    @Operation(summary = "Créer un nouvel employé")
    @PostMapping
    public ResponseEntity<EmployeeResponseDTO> create(
            @Valid @RequestBody EmployeeRequestDTO dto) {
        EmployeeResponseDTO created = employeeService.create(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @Operation(summary = "Mettre à jour un employé")
    @PutMapping("/{id}")
    public ResponseEntity<EmployeeResponseDTO> update(
            @PathVariable Long id,
            @Valid @RequestBody EmployeeRequestDTO dto) {
        return ResponseEntity.ok(employeeService.update(id, dto));
    }

    @Operation(summary = "Supprimer un employé")
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        employeeService.delete(id);
        return ResponseEntity.noContent().build(); // 204 No Content
    }
}
```

### 7.7 `GlobalExceptionHandler.java`

```java
package com.allianz.employee.exception;

import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.net.URI;
import java.time.Instant;
import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice // Intercepte les exceptions de tous les @RestController
@Slf4j
public class GlobalExceptionHandler {

    // 404 Not Found
    @ExceptionHandler(EmployeeNotFoundException.class)
    public ProblemDetail handleEmployeeNotFound(EmployeeNotFoundException ex) {
        log.warn("Resource not found: {}", ex.getMessage());
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        detail.setTitle("Ressource introuvable");
        detail.setType(URI.create("/errors/not-found"));
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    // 422 Unprocessable Entity : erreurs de validation
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach(error -> {
            String field = ((FieldError) error).getField();
            String message = error.getDefaultMessage();
            errors.put(field, message);
        });

        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.UNPROCESSABLE_ENTITY, "Erreurs de validation");
        detail.setTitle("Données invalides");
        detail.setProperty("errors", errors);
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    // 409 Conflict
    @ExceptionHandler(EmailAlreadyExistsException.class)
    public ProblemDetail handleEmailConflict(EmailAlreadyExistsException ex) {
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
        detail.setTitle("Conflit de données");
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    // 500 Internal Server Error (erreur non gérée)
    @ExceptionHandler(Exception.class)
    public ProblemDetail handleGenericException(Exception ex) {
        log.error("Erreur interne non gérée", ex);
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR, "Une erreur interne s'est produite");
        detail.setTitle("Erreur interne");
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }
}
```

---

## 8. Configuration application.properties / application.yml

### 8.1 Format YAML (recommandé)

Le format YAML est préféré au `.properties` pour sa lisibilité et sa gestion des objets imbriqués.

```yaml
# application.yml — Configuration principale (par défaut)

spring:
  application:
    name: employee-api

  # Configuration de la source de données
  datasource:
    url: jdbc:postgresql://localhost:5432/employee_db
    username: ${DB_USERNAME:postgres}        # Variable d'env, valeur par défaut : postgres
    password: ${DB_PASSWORD:secret}
    driver-class-name: org.postgresql.Driver
    hikari:                                  # Pool de connexions HikariCP
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000

  # JPA / Hibernate
  jpa:
    hibernate:
      ddl-auto: validate                     # Ne modifie pas le schéma (géré par Flyway)
    show-sql: false                          # true en dev seulement
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
        default_batch_fetch_size: 20         # Optimisation N+1
        jdbc:
          batch_size: 50                     # Optimisation des INSERT en batch

  # Jackson (sérialisation JSON)
  jackson:
    serialization:
      write-dates-as-timestamps: false       # ISO 8601 pour les dates
    deserialization:
      fail-on-unknown-properties: false      # Ignore les champs inconnus
    default-property-inclusion: non_null     # N'inclut pas les valeurs null dans le JSON

# Serveur
server:
  port: 8080
  servlet:
    context-path: /                          # Chemin de contexte
  error:
    include-message: always                  # Inclut le message d'erreur dans la réponse

# Actuator
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics         # Endpoints exposés
  endpoint:
    health:
      show-details: when-authorized

# OpenAPI / Swagger
springdoc:
  api-docs:
    path: /api-docs
  swagger-ui:
    path: /swagger-ui.html
    operations-sorter: method

# Logging
logging:
  level:
    root: INFO
    com.allianz.employee: DEBUG
    org.hibernate.SQL: DEBUG                 # Affiche les requêtes SQL
    org.hibernate.type.descriptor.sql: TRACE # Affiche les paramètres des requêtes

# Variables custom de l'application
app:
  security:
    jwt-secret: ${JWT_SECRET:defaultSecretKey}
    jwt-expiration: 86400000               # 24h en millisecondes
  mail:
    host: ${MAIL_HOST:smtp.gmail.com}
    port: 587
    username: ${MAIL_USERNAME:noreply@allianz.com}
```

### 8.2 Configuration H2 (développement rapide)

```yaml
# Pour utiliser H2 en mémoire (tests rapides)
spring:
  datasource:
    url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
    driver-class-name: org.h2.Driver
    username: sa
    password:
  h2:
    console:
      enabled: true                          # Console H2 : http://localhost:8080/h2-console
      path: /h2-console
  jpa:
    hibernate:
      ddl-auto: create-drop                  # Recrée le schéma à chaque démarrage
    database-platform: org.hibernate.dialect.H2Dialect
```

---

## 9. Profils Spring

### 9.1 Concept des profils

Les profils permettent d'avoir des configurations différentes selon l'environnement d'exécution.

### 9.2 Configuration par profil

```
src/main/resources/
├── application.yml           ← Config commune (chargée toujours)
├── application-dev.yml       ← Surcharge pour le profil "dev"
├── application-test.yml      ← Surcharge pour le profil "test"
└── application-prod.yml      ← Surcharge pour le profil "prod"
```

**application-dev.yml**
```yaml
spring:
  datasource:
    url: jdbc:h2:mem:devdb
    driver-class-name: org.h2.Driver
  h2:
    console.enabled: true
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true

logging:
  level:
    com.allianz.employee: DEBUG
    org.hibernate.SQL: DEBUG
```

**application-prod.yml**
```yaml
spring:
  datasource:
    url: ${DATABASE_URL}
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate

logging:
  level:
    root: WARN
    com.allianz.employee: INFO
```

### 9.3 Activation des profils

**Via ligne de commande (recommandé pour la prod) :**
```bash
java -jar employee-api.jar --spring.profiles.active=prod
```

**Via variable d'environnement :**
```bash
export SPRING_PROFILES_ACTIVE=prod
java -jar employee-api.jar
```

**Via application.yml (pour le profil par défaut) :**
```yaml
spring:
  profiles:
    active: dev    # Profil activé par défaut
```

### 9.4 `@Profile` sur des beans

```java
// Ce bean n'est créé QUE si le profil "dev" est actif
@Component
@Profile("dev")
public class DevDataLoader implements ApplicationRunner {

    private final EmployeeRepository employeeRepository;

    @Override
    public void run(ApplicationArguments args) {
        log.info("Chargement des données de développement...");
        // Insérer des données de test
    }
}

// Ce bean n'est PAS créé pour le profil "test"
@Service
@Profile("!test")
public class EmailNotificationService { ... }

// Ce bean est créé pour "dev" OU "staging"
@Component
@Profile({"dev", "staging"})
public class MockPaymentGateway implements PaymentGateway { ... }
```

### 9.5 `@ActiveProfiles` dans les tests

```java
@SpringBootTest
@ActiveProfiles("test") // Active le profil "test" pour ce test
class EmployeeServiceIntegrationTest {

    @Test
    void shouldCreateEmployee() { ... }
}
```

---

## 10. Logging avec Logback

### 10.1 Logback vs Log4j2 vs JUL

Spring Boot utilise **Logback** par défaut via SLF4J (Simple Logging Facade for Java).

SLF4J est une façade : votre code appelle `log.info(...)`, SLF4J délègue à Logback (ou Log4j2 si configuré).

### 10.2 Configuration `logback-spring.xml`

```xml
<!-- src/main/resources/logback-spring.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Propriétés -->
    <property name="LOG_PATH" value="./logs"/>
    <property name="APP_NAME" value="employee-api"/>

    <!-- Appender Console -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- Appender Fichier avec rotation quotidienne -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_PATH}/${APP_NAME}.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}/${APP_NAME}.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <timeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <maxFileSize>10MB</maxFileSize>    <!-- Rotation si > 10MB -->
            </timeBasedFileNamingAndTriggeringPolicy>
            <maxHistory>30</maxHistory>            <!-- Garder 30 jours -->
            <totalSizeCap>1GB</totalSizeCap>       <!-- Max 1GB au total -->
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Appender Erreurs uniquement -->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_PATH}/${APP_NAME}-error.log</file>
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>ERROR</level>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}/${APP_NAME}-error.%d{yyyy-MM-dd}.log.gz</fileNamePattern>
            <maxHistory>90</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Configuration selon le profil Spring -->
    <springProfile name="dev">
        <logger name="com.allianz.employee" level="DEBUG" additivity="false">
            <appender-ref ref="CONSOLE"/>
        </logger>
        <logger name="org.hibernate.SQL" level="DEBUG">
            <appender-ref ref="CONSOLE"/>
        </logger>
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>

    <springProfile name="prod">
        <logger name="com.allianz.employee" level="INFO" additivity="false">
            <appender-ref ref="FILE"/>
            <appender-ref ref="ERROR_FILE"/>
        </logger>
        <root level="WARN">
            <appender-ref ref="FILE"/>
            <appender-ref ref="ERROR_FILE"/>
        </root>
    </springProfile>

</configuration>
```

### 10.3 Bonnes pratiques de logging

```java
@Service
@Slf4j
public class PaymentServiceImpl {

    public PaymentResult process(PaymentRequest request) {
        // Logguer l'entrée de la méthode en DEBUG
        log.debug("Traitement paiement : montant={}, devise={}", request.getAmount(), request.getCurrency());

        try {
            // Logguer les étapes importantes en INFO
            log.info("Paiement initié : orderId={}", request.getOrderId());

            PaymentResult result = externalGateway.charge(request);

            // Succès en INFO
            log.info("Paiement accepté : orderId={}, transactionId={}", request.getOrderId(), result.getTransactionId());
            return result;

        } catch (InsufficientFundsException e) {
            // Erreur métier prévisible en WARN
            log.warn("Fonds insuffisants : orderId={}, montant={}", request.getOrderId(), request.getAmount());
            throw e;

        } catch (GatewayTimeoutException e) {
            // Erreur externe en ERROR avec la stack trace
            log.error("Timeout de la passerelle de paiement : orderId={}", request.getOrderId(), e);
            throw new PaymentException("Échec du paiement", e);
        }
    }
}
```

---

## 11. Exercices pratiques

### Exercice 1 — Démarrage (1h)

1. Créer un projet `task-manager` avec Spring Initializr
2. Dépendances : Web, JPA, H2, Lombok, Validation
3. Créer une entité `TaskEntity` (id, title, description, status, dueDate)
4. Créer le repository, le service et le contrôleur
5. Tester avec Postman ou curl : CRUD complet
6. Valider que `@Valid` fonctionne sur les champs obligatoires

### Exercice 2 — MapStruct (1h30)

1. Ajouter MapStruct au projet
2. Créer `TaskRequestDTO` et `TaskResponseDTO`
3. Créer `TaskMapper` avec MapStruct
4. Modifier le service pour utiliser les DTOs
5. Vérifier que le champ `id` n'est plus modifiable par le client

### Exercice 3 — Profils et configuration (1h)

1. Créer `application-dev.yml` avec H2
2. Créer `application-prod.yml` avec PostgreSQL (si disponible)
3. Créer un `DevDataLoader` avec `@Profile("dev")` qui insère 5 tâches au démarrage
4. Tester le démarrage avec les deux profils

### Exercice 4 — Gestion des exceptions (1h)

1. Créer `TaskNotFoundException`
2. Créer `GlobalExceptionHandler` avec `@RestControllerAdvice`
3. Gérer les erreurs 404, 422, 500
4. Tester les messages d'erreur retournés par l'API

### Exercice 5 — Challenge avancé (2h)

1. Ajouter une entité `CategoryEntity` (OneToMany → Many tasks)
2. Implémenter les endpoints pour les catégories
3. Ajouter la pagination sur `GET /tasks`
4. Configurer Logback pour écrire les logs ERROR dans un fichier séparé
5. Documenter l'API avec SpringDoc/Swagger

---

## Ressources complémentaires

- [Documentation officielle Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Initializr](https://start.spring.io)
- [Lombok documentation](https://projectlombok.org/features/)
- [MapStruct documentation](https://mapstruct.org/documentation/stable/reference/html/)
- [Baeldung Spring Boot tutorials](https://www.baeldung.com/spring-boot)
- [Spring Data JPA documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
