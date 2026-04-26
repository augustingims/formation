# Module 06 — Tests Backend Java avec Spring Boot

> Formation Fullstack Java / Angular — Niveau Senior

---

## Objectifs pédagogiques

A l'issue de ce module, vous serez capable de :

- Comprendre et appliquer la philosophie des tests logiciels (pyramide des tests, TDD, BDD)
- Ecrire des tests unitaires robustes avec JUnit 5 et AssertJ
- Utiliser Mockito pour isoler les dépendances dans vos tests
- Tester les couches Controller, Service et Repository d'une application Spring Boot
- Mettre en place des tests d'intégration réalistes avec Testcontainers
- Mesurer et améliorer la couverture de code avec JaCoCo
- Structurer un projet de tests maintenable et lisible

---

## 1. Philosophie des tests

### 1.1 Pourquoi tester ?

Le test logiciel n'est pas une option. Dans un contexte professionnel senior, les tests constituent un investissement qui :

- **Détecte les régressions** : une modification du code peut involontairement casser une fonctionnalité existante. Les tests l'identifient immédiatement.
- **Documente le comportement attendu** : un test bien écrit est une spécification exécutable.
- **Facilite le refactoring** : impossible de refactoriser sereinement sans filet de sécurité.
- **Réduit les bugs en production** : le coût de correction d'un bug en production est 10 à 100 fois supérieur à celui détecté en développement.
- **Accélère l'onboarding** : un nouveau développeur comprend le système en lisant les tests.

### 1.2 La Pyramide des tests

La pyramide des tests, concept introduit par Mike Cohn, définit trois niveaux de tests avec des proportions recommandées :

```
          /\
         /  \
        / E2E\          (peu nombreux, lents, coûteux)
       /------\
      /        \
     /Integration\      (nombre modéré)
    /------------\
   /              \
  /  Unit Tests    \    (très nombreux, rapides, pas chers)
 /------------------\
```

**Niveau 1 — Tests Unitaires (70%)**

- Testent une seule unité de code (classe, méthode) en isolation
- Très rapides (millisecondes)
- Les dépendances sont mockées
- Exemple : tester `EmployeeService.calculateSalary()`

**Niveau 2 — Tests d'Intégration (20%)**

- Testent l'interaction entre plusieurs composants
- Peuvent utiliser une vraie base de données (H2, Testcontainers)
- Plus lents (secondes)
- Exemple : tester que `EmployeeRepository.findByDepartment()` retourne les bons résultats depuis la DB

**Niveau 3 — Tests End-to-End (10%)**

- Testent le système complet depuis l'interface utilisateur jusqu'à la base de données
- Les plus lents et les plus fragiles
- Exemple : Selenium, Playwright, ou des tests REST via RestAssured sur un serveur démarré

### 1.3 Critères FIRST d'un bon test

Un test de qualité doit respecter les critères FIRST :

| Critère | Signification | Description |
|---------|---------------|-------------|
| **F** — Fast | Rapide | Un test unitaire doit s'exécuter en millisecondes. Des tests lents découragent leur exécution fréquente. |
| **I** — Isolated | Isolé | Chaque test doit être indépendant. L'ordre d'exécution ne doit pas avoir d'importance. |
| **R** — Repeatable | Reproductible | Le test doit toujours produire le même résultat, quelle que soit l'environnement (CI/CD, machine locale). |
| **S** — Self-validating | Auto-validant | Le test doit lui-même déterminer s'il passe ou échoue. Pas de vérification manuelle. |
| **T** — Timely | Ecrit au bon moment | Le test doit être écrit avant ou en même temps que le code de production (TDD). |

### 1.4 TDD — Test Driven Development

Le TDD est une discipline de développement dans laquelle on écrit le test AVANT le code de production. Le cycle est :

```
    RED  ──────────────►  GREEN  ──────────────►  REFACTOR
(Ecrire un test       (Ecrire le minimum       (Améliorer le code
 qui échoue)           de code pour que          sans casser les
                        le test passe)            tests)
        ◄──────────────────────────────────────────────
```

**Cycle Red-Green-Refactor détaillé :**

1. **RED** : Ecrire un test qui décrit le comportement voulu. Ce test doit échouer (rouge) car le code n'existe pas encore.
2. **GREEN** : Ecrire le code minimal (parfois trivial) pour faire passer le test. Ne pas sur-implémenter.
3. **REFACTOR** : Améliorer la qualité du code (supprimer la duplication, améliorer le nommage, extraire des méthodes) tout en gardant les tests verts.

**Bénéfices du TDD :**
- Force à réfléchir à l'interface avant l'implémentation
- Garantit une couverture de code élevée naturellement
- Produit un code plus modulaire et testable
- Réduit le débogage

**Exemple de cycle TDD :**

```java
// ETAPE 1 — RED : le test échoue (la méthode n'existe pas)
@Test
void calculateAnnualSalary_withMonthlySalary_shouldMultiplyBy12() {
    Employee employee = new Employee("Alice", 5000.0);
    double annual = employee.calculateAnnualSalary();
    assertEquals(60000.0, annual);
}

// ETAPE 2 — GREEN : implémentation minimale
public double calculateAnnualSalary() {
    return this.monthlySalary * 12;
}

// ETAPE 3 — REFACTOR : on peut maintenant améliorer
// (ici le code est simple, mais dans des cas réels on extrait des constantes, etc.)
public static final int MONTHS_PER_YEAR = 12;

public double calculateAnnualSalary() {
    return this.monthlySalary * MONTHS_PER_YEAR;
}
```

### 1.5 BDD — Behaviour Driven Development

Le BDD étend le TDD en se concentrant sur le comportement observable du système. Il utilise un langage structuré :

- **Given** (Etant donné) : le contexte initial, l'état du système avant l'action
- **When** (Quand) : l'action ou l'événement qui se produit
- **Then** (Alors) : le résultat attendu, ce que l'on vérifie

```java
@Test
@DisplayName("Etant donné un employé actif, quand on le désactive, alors son statut est INACTIVE")
void deactivateEmployee_whenEmployeeIsActive_thenStatusIsInactive() {
    // GIVEN — contexte initial
    Employee employee = new Employee("Bob", EmployeeStatus.ACTIVE);

    // WHEN — action déclenchée
    employee.deactivate();

    // THEN — vérification du résultat
    assertThat(employee.getStatus()).isEqualTo(EmployeeStatus.INACTIVE);
}
```

Le pattern Given-When-Then améliore considérablement la lisibilité des tests et les transforme en documentation vivante.

---

## 2. JUnit 5

JUnit 5 est la fondation de tous les tests Java modernes. Il est composé de trois modules :
- **JUnit Platform** : moteur d'exécution des tests
- **JUnit Jupiter** : nouvelles API de tests (annotations, assertions)
- **JUnit Vintage** : support des tests JUnit 3 et 4

### 2.1 Dépendance Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

`spring-boot-starter-test` inclut automatiquement JUnit 5, Mockito, AssertJ, Hamcrest et MockMvc.

### 2.2 Annotations JUnit 5

#### `@Test`

Marque une méthode comme méthode de test. La méthode doit être `void` et ne pas avoir de paramètres (sauf pour les tests paramétrés).

```java
@Test
void shouldCreateEmployee() {
    Employee employee = new Employee("Alice", "Engineering");
    assertNotNull(employee);
}
```

#### `@BeforeEach`

Exécuté **avant chaque méthode de test** de la classe. Utilisé pour initialiser l'état commun à tous les tests (création d'objets, mise en place des données de test).

```java
@BeforeEach
void setUp() {
    // Cette méthode est appelée avant CHAQUE test
    employee = new Employee("Alice", "Engineering");
    employee.setId(1L);
}
```

#### `@AfterEach`

Exécuté **après chaque méthode de test**. Utilisé pour nettoyer les ressources (fermer des connexions, supprimer des fichiers temporaires).

```java
@AfterEach
void tearDown() {
    // Nettoyage après chaque test
    employee = null;
    // Fermeture de fichiers, connections, etc.
}
```

#### `@BeforeAll`

Exécuté **une seule fois avant tous les tests** de la classe. La méthode doit être `static` (sauf avec `@TestInstance(Lifecycle.PER_CLASS)`). Utile pour des opérations coûteuses (démarrage d'un serveur, chargement d'un fichier volumineux).

```java
@BeforeAll
static void initAll() {
    System.out.println("Démarrage de la suite de tests — exécuté une seule fois");
    // Initialisation d'une ressource coûteuse
}
```

#### `@AfterAll`

Exécuté **une seule fois après tous les tests** de la classe. La méthode doit aussi être `static`.

```java
@AfterAll
static void tearDownAll() {
    System.out.println("Fin de la suite de tests — exécuté une seule fois");
    // Libération des ressources globales
}
```

#### `@DisplayName`

Permet de donner un nom lisible au test ou à la classe de test. Affiché dans les rapports et l'IDE. Peut contenir des espaces, des accents, des emojis.

```java
@Test
@DisplayName("Calcul du salaire annuel — devrait multiplier le salaire mensuel par 12")
void calculateAnnualSalary_shouldMultiplyMonthlySalaryBy12() {
    // ...
}
```

#### `@Disabled`

Désactive un test sans le supprimer. Toujours accompagner d'une raison (ticket, explication). Un test désactivé sans raison est un test mort.

```java
@Test
@Disabled("Bug #4521 — à réactiver une fois le bug corrigé")
void legacyBehaviorTest() {
    // Ce test ne sera pas exécuté
}
```

#### `@ParameterizedTest`

Permet d'exécuter le même test avec plusieurs jeux de données. Remplace avantageusement plusieurs tests identiques avec des valeurs différentes.

**Avec `@ValueSource`** — fournit une liste simple de valeurs :

```java
@ParameterizedTest
@ValueSource(strings = {"Alice", "Bob", "Charlie"})
void shouldAcceptValidName(String name) {
    assertTrue(EmployeeValidator.isValidName(name));
}

@ParameterizedTest
@ValueSource(ints = {1, 5, 10, 100})
void shouldReturnPositiveBonus(int years) {
    double bonus = bonusCalculator.calculate(years);
    assertTrue(bonus > 0);
}
```

**Avec `@CsvSource`** — fournit des paires (ou plus) de valeurs :

```java
@ParameterizedTest
@CsvSource({
    "Alice, Engineering, 5000.0, 60000.0",
    "Bob, Marketing, 4000.0, 48000.0",
    "Charlie, HR, 3500.0, 42000.0"
})
void shouldCalculateAnnualSalary(String name, String dept, double monthly, double expectedAnnual) {
    Employee emp = new Employee(name, dept, monthly);
    assertEquals(expectedAnnual, emp.calculateAnnualSalary());
}
```

**Avec `@MethodSource`** — fournit les données depuis une méthode factory :

```java
@ParameterizedTest
@MethodSource("provideEmployees")
void shouldValidateEmployee(Employee employee, boolean expectedValid) {
    assertEquals(expectedValid, EmployeeValidator.isValid(employee));
}

static Stream<Arguments> provideEmployees() {
    return Stream.of(
        Arguments.of(new Employee("Alice", "Engineering"), true),
        Arguments.of(new Employee("", "Engineering"), false),
        Arguments.of(new Employee(null, "HR"), false)
    );
}
```

#### `@Nested`

Permet de regrouper des tests liés dans une classe interne. Améliore la lisibilité et permet d'exprimer des relations hiérarchiques entre les tests.

```java
@DisplayName("Tests EmployeeService")
class EmployeeServiceTest {

    @Nested
    @DisplayName("Création d'employé")
    class CreateEmployee {

        @Test
        @DisplayName("devrait créer un employé avec des données valides")
        void shouldCreateWithValidData() { /* ... */ }

        @Test
        @DisplayName("devrait lever une exception si le nom est vide")
        void shouldThrowWhenNameIsEmpty() { /* ... */ }
    }

    @Nested
    @DisplayName("Suppression d'employé")
    class DeleteEmployee {

        @Test
        @DisplayName("devrait supprimer un employé existant")
        void shouldDeleteExistingEmployee() { /* ... */ }

        @Test
        @DisplayName("devrait lever une exception si l'employé n'existe pas")
        void shouldThrowWhenEmployeeNotFound() { /* ... */ }
    }
}
```

#### `@Tag`

Permet de catégoriser les tests pour les filtrer lors de l'exécution. Utile pour séparer tests rapides / lents, ou tests par fonctionnalité.

```java
@Tag("unit")
@Tag("employee")
@Test
void fastUnitTest() { /* ... */ }

@Tag("integration")
@Tag("database")
@Test
void slowIntegrationTest() { /* ... */ }
```

Configuration Maven pour exécuter uniquement certains tags :

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <groups>unit</groups>
        <excludedGroups>integration</excludedGroups>
    </configuration>
</plugin>
```

#### `@TestInstance(Lifecycle.PER_CLASS)`

Par défaut, JUnit 5 crée une nouvelle instance de la classe de test pour chaque méthode de test. Avec `PER_CLASS`, une seule instance est créée pour toute la classe. Cela permet d'utiliser `@BeforeAll` et `@AfterAll` sur des méthodes non-statiques.

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class ExpensiveSetupTest {

    private ExpensiveResource resource;

    @BeforeAll
    void initResource() {
        // Pas besoin d'être static avec PER_CLASS
        resource = new ExpensiveResource();
    }

    @AfterAll
    void cleanupResource() {
        resource.close();
    }
}
```

#### `@ExtendWith(MockitoExtension.class)`

Intègre Mockito dans le cycle de vie JUnit 5. Initialise automatiquement les annotations `@Mock`, `@Spy`, `@Captor`, `@InjectMocks`.

```java
@ExtendWith(MockitoExtension.class)
class EmployeeServiceTest {

    @Mock
    private EmployeeRepository employeeRepository;

    @InjectMocks
    private EmployeeService employeeService;

    // Les mocks sont automatiquement initialisés avant chaque test
}
```

### 2.3 Assertions avec JUnit 5

#### Assertions de base

```java
// Egalité
assertEquals(expected, actual);
assertEquals(5000.0, employee.getSalary(), 0.001); // avec delta pour les doubles
assertNotEquals("Bob", employee.getName());

// Booléens
assertTrue(employee.isActive());
assertFalse(employee.isDeleted());

// Nullité
assertNull(employee.getDeletionDate());
assertNotNull(employee.getCreationDate());

// Références
assertSame(obj1, obj2);     // même référence
assertNotSame(obj1, obj2);  // références différentes
```

#### `assertThrows` — vérifier les exceptions

```java
@Test
void shouldThrowExceptionWhenSalaryIsNegative() {
    // assertThrows retourne l'exception pour permettre des vérifications supplémentaires
    IllegalArgumentException exception = assertThrows(
        IllegalArgumentException.class,
        () -> new Employee("Alice", -100.0)
    );

    assertEquals("Le salaire ne peut pas être négatif", exception.getMessage());
}
```

#### `assertAll` — grouper les assertions

Permet d'exécuter toutes les assertions même si l'une échoue. Donne un rapport complet de tous les échecs.

```java
@Test
void shouldReturnCompleteEmployeeDetails() {
    Employee employee = employeeService.findById(1L);

    assertAll("Vérification complète de l'employé",
        () -> assertEquals("Alice", employee.getName()),
        () -> assertEquals("Engineering", employee.getDepartment()),
        () -> assertEquals(5000.0, employee.getSalary()),
        () -> assertNotNull(employee.getCreationDate()),
        () -> assertTrue(employee.isActive())
    );
}
```

#### `assertIterableEquals`

Compare deux collections élément par élément dans l'ordre.

```java
@Test
void shouldReturnEmployeesInAlphabeticalOrder() {
    List<String> expected = Arrays.asList("Alice", "Bob", "Charlie");
    List<String> actual = employeeService.getAllNames();

    assertIterableEquals(expected, actual);
}
```

### 2.4 AssertJ — assertions fluentes

AssertJ est une bibliothèque d'assertions qui propose une API fluente, bien plus lisible que les assertions JUnit de base. Elle est incluse dans `spring-boot-starter-test`.

```java
import static org.assertj.core.api.Assertions.*;

// Assertions de base
assertThat(employee.getName()).isEqualTo("Alice");
assertThat(employee.getSalary()).isGreaterThan(3000.0);
assertThat(employee.isActive()).isTrue();
assertThat(employee.getDeletionDate()).isNull();

// Assertions sur les Strings
assertThat(employee.getEmail())
    .isNotEmpty()
    .contains("@")
    .endsWith(".com")
    .doesNotContain("spam");

// Assertions sur les collections
assertThat(employees)
    .hasSize(3)
    .contains(alice, bob)
    .doesNotContain(charlie)
    .extracting(Employee::getName)
    .containsExactly("Alice", "Bob");

// Assertions sur les exceptions
assertThatThrownBy(() -> employeeService.findById(999L))
    .isInstanceOf(EmployeeNotFoundException.class)
    .hasMessage("Employé non trouvé : 999")
    .hasCauseInstanceOf(RuntimeException.class);

// Assertions sur les types
assertThat(result).isInstanceOf(EmployeeDTO.class);
assertThat(result).isNotInstanceOf(String.class);

// Assertions sur les Optional
assertThat(optional).isPresent();
assertThat(optional).contains(employee);
assertThat(emptyOptional).isEmpty();

// Assertions sur les nombres
assertThat(salary).isBetween(3000.0, 10000.0);
assertThat(count).isPositive();
assertThat(count).isZero();
```

---

## 3. Mockito

### 3.1 Concepts fondamentaux : Mock, Stub, Spy

**Mock** : Un objet simulé qui remplace une dépendance réelle. Par défaut, toutes ses méthodes retournent des valeurs par défaut (0, null, false, liste vide). On peut vérifier que certaines méthodes ont été appelées.

**Stub** : Configuration d'un mock pour retourner une valeur spécifique quand une méthode est appelée. `when(mock.method()).thenReturn(value)` est du stubbing.

**Spy** : Enveloppe un objet réel. Toutes les méthodes utilisent l'implémentation réelle sauf celles qui sont stubbées explicitement.

```
Mock    → 100% simulé, aucune logique réelle
Stub    → configuration du comportement d'un mock
Spy     → objet réel avec possibilité de stubber certaines méthodes
```

### 3.2 Annotations Mockito

#### `@Mock`

Crée un mock complet. Toutes les méthodes retournent des valeurs par défaut. Ne jamais oublier `@ExtendWith(MockitoExtension.class)`.

```java
@ExtendWith(MockitoExtension.class)
class EmployeeServiceTest {

    @Mock
    private EmployeeRepository employeeRepository;  // Mock complet

    @Mock
    private EmailService emailService;  // Mock complet
}
```

#### `@InjectMocks`

Crée une instance de la classe testée et injecte automatiquement les mocks annotés `@Mock` ou `@Spy` dans ses dépendances.

```java
@InjectMocks
private EmployeeService employeeService;
// Mockito va injecter employeeRepository et emailService dans EmployeeService
```

#### `@Spy`

Enveloppe un objet réel. Utile quand on veut tester une classe avec sa vraie logique mais en stubbant seulement certaines méthodes.

```java
@Spy
private EmployeeValidator employeeValidator = new EmployeeValidator();
// Les méthodes non-stubbées utilisent la vraie implémentation
```

#### `@Captor`

Crée un `ArgumentCaptor` pour capturer les arguments passés à un mock lors de la vérification.

```java
@Captor
private ArgumentCaptor<Employee> employeeCaptor;
```

### 3.3 Stubbing — configurer le comportement des mocks

```java
// thenReturn — retourne une valeur
when(employeeRepository.findById(1L))
    .thenReturn(Optional.of(new Employee("Alice")));

// thenThrow — lance une exception
when(employeeRepository.findById(999L))
    .thenThrow(new RuntimeException("Base de données indisponible"));

// thenAnswer — logique dynamique
when(employeeRepository.save(any(Employee.class)))
    .thenAnswer(invocation -> {
        Employee emp = invocation.getArgument(0);
        emp.setId(new Random().nextLong());
        return emp;
    });

// Appels successifs
when(employeeRepository.findById(1L))
    .thenReturn(Optional.of(employee1))   // premier appel
    .thenReturn(Optional.empty())          // deuxième appel
    .thenThrow(new RuntimeException());    // troisième appel

// doReturn — pour les méthodes void ou les Spy
doReturn(employee).when(spyService).findById(1L);
doThrow(new RuntimeException()).when(mock).deleteAll();
doNothing().when(mock).sendEmail(anyString());
```

### 3.4 BDDMockito — style BDD

BDDMockito propose une API `given/willReturn` plus lisible dans le contexte BDD :

```java
import static org.mockito.BDDMockito.*;

// given — remplace when/thenReturn
given(employeeRepository.findById(1L))
    .willReturn(Optional.of(employee));

given(employeeRepository.findAll())
    .willReturn(List.of(alice, bob, charlie));

given(emailService.sendWelcomeEmail(anyString()))
    .willThrow(new EmailException("SMTP indisponible"));

// then — remplace verify
then(employeeRepository).should().save(any(Employee.class));
then(emailService).should(times(1)).sendWelcomeEmail("alice@company.com");
then(auditService).shouldHaveNoInteractions();
```

### 3.5 Vérifications avec `verify`

```java
// Vérifie qu'une méthode a été appelée exactement une fois
verify(employeeRepository).save(employee);

// Vérifie le nombre d'appels
verify(emailService, times(2)).sendEmail(anyString());
verify(auditService, times(0)).log(any());   // jamais appelé
verify(cache, atLeast(1)).invalidate(anyString());
verify(cache, atMost(3)).get(anyString());

// Vérifie qu'aucune interaction n'a eu lieu
verifyNoInteractions(auditService);

// Vérifie que toutes les interactions ont été vérifiées
verifyNoMoreInteractions(employeeRepository);
```

### 3.6 ArgumentMatchers

Permettent de stubber ou vérifier des appels sans connaître la valeur exacte de l'argument.

```java
// Matchers génériques
when(repo.findById(anyLong())).thenReturn(Optional.empty());
when(service.process(any())).thenReturn(result);
when(service.process(any(Employee.class))).thenReturn(result);

// Matchers spécifiques par type
when(repo.findByName(anyString())).thenReturn(List.of());
when(calc.multiply(anyInt(), anyInt())).thenReturn(100);
when(repo.findByIdAndActive(anyLong(), anyBoolean())).thenReturn(Optional.empty());

// Matcher d'égalité exact
when(repo.findById(eq(1L))).thenReturn(Optional.of(alice));

// Matcher personnalisé avec lambda
when(repo.save(argThat(emp -> emp.getSalary() > 5000)))
    .thenReturn(savedEmployee);

// IMPORTANT : si on utilise un matcher, TOUS les arguments doivent être des matchers
verify(service).update(eq(1L), anyString(), eq(true));
// PAS :
// verify(service).update(1L, anyString(), true); // ERREUR de compilation
```

### 3.7 ArgumentCaptor — capturer les arguments

Permet de capturer et inspecter les arguments passés aux mocks, très utile quand on veut vérifier en détail ce qui a été passé.

```java
@Test
void shouldSaveEmployeeWithCorrectData() {
    // GIVEN
    CreateEmployeeRequest request = new CreateEmployeeRequest("Alice", "Engineering", 5000.0);
    ArgumentCaptor<Employee> employeeCaptor = ArgumentCaptor.forClass(Employee.class);

    // WHEN
    employeeService.create(request);

    // THEN — on capture l'argument passé à save()
    verify(employeeRepository).save(employeeCaptor.capture());
    Employee savedEmployee = employeeCaptor.getValue();

    assertThat(savedEmployee.getName()).isEqualTo("Alice");
    assertThat(savedEmployee.getDepartment()).isEqualTo("Engineering");
    assertThat(savedEmployee.getSalary()).isEqualTo(5000.0);
    assertThat(savedEmployee.getCreationDate()).isNotNull();
    assertThat(savedEmployee.isActive()).isTrue();
}
```

### 3.8 Exemple complet — Test de EmployeeService

```java
@ExtendWith(MockitoExtension.class)
@DisplayName("Tests unitaires — EmployeeService")
class EmployeeServiceTest {

    @Mock
    private EmployeeRepository employeeRepository;

    @Mock
    private EmailService emailService;

    @Mock
    private AuditService auditService;

    @InjectMocks
    private EmployeeService employeeService;

    private Employee alice;

    @BeforeEach
    void setUp() {
        alice = Employee.builder()
            .id(1L)
            .name("Alice Dupont")
            .email("alice@company.com")
            .department("Engineering")
            .salary(5000.0)
            .active(true)
            .build();
    }

    @Nested
    @DisplayName("findById")
    class FindById {

        @Test
        @DisplayName("devrait retourner l'employé quand il existe")
        void shouldReturnEmployee_whenExists() {
            // GIVEN
            given(employeeRepository.findById(1L)).willReturn(Optional.of(alice));

            // WHEN
            EmployeeDTO result = employeeService.findById(1L);

            // THEN
            assertThat(result).isNotNull();
            assertThat(result.getName()).isEqualTo("Alice Dupont");
            assertThat(result.getEmail()).isEqualTo("alice@company.com");
        }

        @Test
        @DisplayName("devrait lever EmployeeNotFoundException quand l'employé n'existe pas")
        void shouldThrowException_whenNotFound() {
            // GIVEN
            given(employeeRepository.findById(999L)).willReturn(Optional.empty());

            // WHEN / THEN
            assertThatThrownBy(() -> employeeService.findById(999L))
                .isInstanceOf(EmployeeNotFoundException.class)
                .hasMessage("Employé introuvable avec l'ID : 999");

            then(emailService).shouldHaveNoInteractions();
        }
    }

    @Nested
    @DisplayName("create")
    class CreateEmployee {

        @Test
        @DisplayName("devrait créer l'employé et envoyer un email de bienvenue")
        void shouldCreateEmployee_andSendWelcomeEmail() {
            // GIVEN
            CreateEmployeeRequest request = new CreateEmployeeRequest(
                "Alice Dupont", "alice@company.com", "Engineering", 5000.0
            );
            Employee savedEmployee = alice;
            given(employeeRepository.save(any(Employee.class))).willReturn(savedEmployee);

            // WHEN
            EmployeeDTO result = employeeService.create(request);

            // THEN — vérification du résultat
            assertThat(result).isNotNull();
            assertThat(result.getName()).isEqualTo("Alice Dupont");

            // THEN — vérification des interactions
            ArgumentCaptor<Employee> captor = ArgumentCaptor.forClass(Employee.class);
            then(employeeRepository).should().save(captor.capture());
            Employee capturedEmployee = captor.getValue();
            assertThat(capturedEmployee.getName()).isEqualTo("Alice Dupont");
            assertThat(capturedEmployee.isActive()).isTrue();

            then(emailService).should().sendWelcomeEmail("alice@company.com");
            then(auditService).should().log(eq("EMPLOYEE_CREATED"), anyString());
        }

        @Test
        @DisplayName("devrait lever une exception si l'email est déjà utilisé")
        void shouldThrowException_whenEmailAlreadyExists() {
            // GIVEN
            CreateEmployeeRequest request = new CreateEmployeeRequest(
                "Alice2", "alice@company.com", "HR", 4000.0
            );
            given(employeeRepository.existsByEmail("alice@company.com")).willReturn(true);

            // WHEN / THEN
            assertThatThrownBy(() -> employeeService.create(request))
                .isInstanceOf(DuplicateEmailException.class);

            then(employeeRepository).should(never()).save(any());
            then(emailService).shouldHaveNoInteractions();
        }
    }
}
```

---

## 4. Spring Boot Test

### 4.1 Vue d'ensemble des slices de test

Spring Boot propose des "test slices" qui chargent uniquement la partie du contexte Spring nécessaire pour un type de test donné. Cela rend les tests plus rapides et plus focalisés.

| Annotation | Contexte chargé | Cas d'usage |
|------------|-----------------|-------------|
| `@SpringBootTest` | Contexte complet | Tests d'intégration complète |
| `@WebMvcTest` | Couche Web (Controllers, Filters) | Tests des controllers HTTP |
| `@DataJpaTest` | Couche JPA (Repositories, Entities) | Tests des repositories |
| `@JsonTest` | Sérialisation JSON | Tests des ObjectMapper |
| `@DataMongoTest` | Couche MongoDB | Tests des repositories Mongo |

### 4.2 `@SpringBootTest`

Charge le contexte Spring complet, similaire à démarrer l'application. C'est le test d'intégration le plus complet mais aussi le plus lent.

```java
@SpringBootTest
@AutoConfigureMockMvc
class FullIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private EmployeeRepository employeeRepository;

    @Test
    void shouldReturnAllEmployees() throws Exception {
        mockMvc.perform(get("/api/employees"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON));
    }
}
```

### 4.3 `@WebMvcTest` — tester les controllers

`@WebMvcTest` charge uniquement la couche web (controllers, filtres, sécurité). Les services et repositories doivent être mockés avec `@MockBean`.

```java
@WebMvcTest(EmployeeController.class)
@DisplayName("Tests WebMvc — EmployeeController")
class EmployeeControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private EmployeeService employeeService;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    @DisplayName("GET /api/employees — devrait retourner la liste des employés")
    void getAllEmployees_shouldReturn200WithEmployeeList() throws Exception {
        // GIVEN
        List<EmployeeDTO> employees = List.of(
            new EmployeeDTO(1L, "Alice", "Engineering"),
            new EmployeeDTO(2L, "Bob", "Marketing")
        );
        given(employeeService.findAll()).willReturn(employees);

        // WHEN / THEN
        mockMvc.perform(get("/api/employees")
                .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$").isArray())
            .andExpect(jsonPath("$.length()").value(2))
            .andExpect(jsonPath("$[0].id").value(1))
            .andExpect(jsonPath("$[0].name").value("Alice"))
            .andExpect(jsonPath("$[1].name").value("Bob"))
            .andDo(print()); // Affiche la requête et réponse dans les logs
    }

    @Test
    @DisplayName("GET /api/employees/{id} — devrait retourner 404 si l'employé n'existe pas")
    void getEmployeeById_whenNotFound_shouldReturn404() throws Exception {
        // GIVEN
        given(employeeService.findById(999L))
            .willThrow(new EmployeeNotFoundException("Employé non trouvé : 999"));

        // WHEN / THEN
        mockMvc.perform(get("/api/employees/999"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.message").value("Employé non trouvé : 999"));
    }

    @Test
    @DisplayName("POST /api/employees — devrait créer et retourner 201")
    void createEmployee_withValidData_shouldReturn201() throws Exception {
        // GIVEN
        CreateEmployeeRequest request = new CreateEmployeeRequest("Alice", "alice@company.com", "Engineering", 5000.0);
        EmployeeDTO created = new EmployeeDTO(1L, "Alice", "Engineering");
        given(employeeService.create(any(CreateEmployeeRequest.class))).willReturn(created);

        // WHEN / THEN
        mockMvc.perform(post("/api/employees")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(header().string("Location", containsString("/api/employees/1")))
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.name").value("Alice"));
    }

    @Test
    @DisplayName("POST /api/employees — devrait retourner 400 si les données sont invalides")
    void createEmployee_withInvalidData_shouldReturn400() throws Exception {
        // GIVEN — nom vide (Bean Validation)
        CreateEmployeeRequest invalidRequest = new CreateEmployeeRequest("", null, null, -100.0);

        // WHEN / THEN
        mockMvc.perform(post("/api/employees")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(invalidRequest)))
            .andExpect(status().isBadRequest());
    }

    @Test
    @DisplayName("DELETE /api/employees/{id} — devrait retourner 204")
    void deleteEmployee_shouldReturn204() throws Exception {
        // GIVEN
        doNothing().when(employeeService).delete(1L);

        // WHEN / THEN
        mockMvc.perform(delete("/api/employees/1"))
            .andExpect(status().isNoContent());

        then(employeeService).should().delete(1L);
    }
}
```

### 4.4 Tests avec sécurité Spring Security

```java
@WebMvcTest(EmployeeController.class)
class EmployeeControllerSecurityTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private EmployeeService employeeService;

    @Test
    @DisplayName("devrait retourner 401 si non authentifié")
    void shouldReturn401_whenNotAuthenticated() throws Exception {
        mockMvc.perform(get("/api/employees"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(username = "user", roles = {"USER"})
    @DisplayName("devrait retourner 200 avec un utilisateur authentifié")
    void shouldReturn200_whenAuthenticated() throws Exception {
        given(employeeService.findAll()).willReturn(List.of());

        mockMvc.perform(get("/api/employees"))
            .andExpect(status().isOk());
    }

    @Test
    @WithMockUser(username = "admin", roles = {"ADMIN"})
    @DisplayName("devrait autoriser la suppression pour ADMIN")
    void shouldAllowDelete_forAdminRole() throws Exception {
        mockMvc.perform(delete("/api/employees/1"))
            .andExpect(status().isNoContent());
    }

    @Test
    @WithMockUser(username = "user", roles = {"USER"})
    @DisplayName("devrait refuser la suppression pour USER")
    void shouldDenyDelete_forUserRole() throws Exception {
        mockMvc.perform(delete("/api/employees/1"))
            .andExpect(status().isForbidden());
    }
}
```

### 4.5 `@DataJpaTest` — tester les repositories

`@DataJpaTest` configure une base de données H2 in-memory, configure les entités JPA et les repositories. Parfait pour tester les requêtes JPQL, les méthodes derived et les Specifications.

```java
@DataJpaTest
@DisplayName("Tests Repository — EmployeeRepository")
class EmployeeRepositoryTest {

    @Autowired
    private EmployeeRepository employeeRepository;

    @Autowired
    private TestEntityManager entityManager;

    @BeforeEach
    void setUp() {
        // Insertion de données de test via TestEntityManager
        entityManager.persistAndFlush(Employee.builder()
            .name("Alice Dupont")
            .email("alice@company.com")
            .department("Engineering")
            .salary(5000.0)
            .active(true)
            .build());

        entityManager.persistAndFlush(Employee.builder()
            .name("Bob Martin")
            .email("bob@company.com")
            .department("Marketing")
            .salary(4000.0)
            .active(true)
            .build());

        entityManager.persistAndFlush(Employee.builder()
            .name("Charlie Dupont")
            .email("charlie@company.com")
            .department("Engineering")
            .salary(6000.0)
            .active(false)
            .build());
    }

    @Test
    @DisplayName("findByDepartment — devrait retourner les employés du département")
    void findByDepartment_shouldReturnEmployeesInDepartment() {
        List<Employee> engineers = employeeRepository.findByDepartment("Engineering");

        assertThat(engineers).hasSize(2);
        assertThat(engineers).extracting(Employee::getName)
            .containsExactlyInAnyOrder("Alice Dupont", "Charlie Dupont");
    }

    @Test
    @DisplayName("findByActiveTrue — devrait retourner uniquement les employés actifs")
    void findByActiveTrue_shouldReturnOnlyActiveEmployees() {
        List<Employee> activeEmployees = employeeRepository.findByActiveTrue();

        assertThat(activeEmployees).hasSize(2);
        assertThat(activeEmployees).allMatch(Employee::isActive);
    }

    @Test
    @DisplayName("findByEmailIgnoreCase — devrait trouver l'employé indépendamment de la casse")
    void findByEmailIgnoreCase_shouldBeCaseInsensitive() {
        Optional<Employee> found = employeeRepository.findByEmailIgnoreCase("ALICE@COMPANY.COM");

        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("Alice Dupont");
    }

    @Test
    @DisplayName("findTopSalaryInDepartment — devrait retourner le salaire le plus élevé")
    void findTopSalaryInDepartment_shouldReturnMaxSalary() {
        Optional<Double> topSalary = employeeRepository.findTopSalaryByDepartment("Engineering");

        assertThat(topSalary).isPresent();
        assertThat(topSalary.get()).isEqualTo(6000.0);
    }

    @Test
    @DisplayName("existsByEmail — devrait retourner true si l'email existe")
    void existsByEmail_shouldReturnTrue_whenEmailExists() {
        boolean exists = employeeRepository.existsByEmail("alice@company.com");
        assertThat(exists).isTrue();
    }

    @Test
    @DisplayName("existsByEmail — devrait retourner false si l'email n'existe pas")
    void existsByEmail_shouldReturnFalse_whenEmailDoesNotExist() {
        boolean exists = employeeRepository.existsByEmail("unknown@company.com");
        assertThat(exists).isFalse();
    }

    @Test
    @DisplayName("deleteByDepartment — devrait supprimer tous les employés du département")
    void deleteByDepartment_shouldRemoveAllDepartmentEmployees() {
        employeeRepository.deleteByDepartment("Marketing");
        entityManager.flush();
        entityManager.clear();

        List<Employee> remaining = employeeRepository.findAll();
        assertThat(remaining).hasSize(2);
        assertThat(remaining).noneMatch(e -> e.getDepartment().equals("Marketing"));
    }
}
```

### 4.6 `ObjectMapper` dans les tests

```java
@Autowired
private ObjectMapper objectMapper;

// Sérialiser un objet en JSON
String json = objectMapper.writeValueAsString(employeeDTO);

// Désérialiser du JSON en objet
EmployeeDTO dto = objectMapper.readValue(json, EmployeeDTO.class);

// Dans MockMvc
mockMvc.perform(post("/api/employees")
    .contentType(MediaType.APPLICATION_JSON)
    .content(objectMapper.writeValueAsString(createRequest)));
```

---

## 5. Testcontainers

### 5.1 Concept et motivations

Testcontainers est une bibliothèque Java qui permet de démarrer de vraies bases de données (ou autres services) dans des containers Docker lors des tests. Les avantages sont :

- **Réalisme** : tests avec la vraie base de données de production (PostgreSQL, MySQL, MongoDB...)
- **Isolation** : chaque test démarre avec un container propre
- **Parité dev/prod** : élimine les différences de comportement entre H2 et PostgreSQL
- **Automatisation** : les containers sont démarrés et arrêtés automatiquement

### 5.2 Dépendances Maven

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-bom</artifactId>
            <version>1.19.3</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- Core Testcontainers -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers</artifactId>
        <scope>test</scope>
    </dependency>
    <!-- Support JUnit 5 -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <!-- Module PostgreSQL -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>
    <!-- Driver PostgreSQL (si pas déjà présent) -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### 5.3 Annotations Testcontainers

```java
@Testcontainers           // Active la gestion des containers par JUnit 5
@SpringBootTest           // Charge le contexte Spring complet
class EmployeeIntegrationTest {

    @Container            // Déclare un container géré par Testcontainers
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource    // Configure Spring avec l'URL du container
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.jpa.hibernate.ddl-auto", () -> "create-drop");
    }
}
```

### 5.4 Exemple complet — Test d'intégration avec Testcontainers

```java
@Testcontainers
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
@Transactional
@DisplayName("Tests d'intégration — API Employés avec PostgreSQL")
class EmployeeIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
        .withDatabaseName("employees_test")
        .withUsername("test_user")
        .withPassword("test_password")
        .withInitScript("sql/init-test-data.sql"); // Script d'initialisation optionnel

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.jpa.hibernate.ddl-auto", () -> "create-drop");
        registry.add("spring.flyway.enabled", () -> "false"); // Désactiver Flyway pour les tests
    }

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private EmployeeRepository employeeRepository;

    @Autowired
    private ObjectMapper objectMapper;

    @BeforeEach
    void setUp() {
        employeeRepository.deleteAll();

        employeeRepository.save(Employee.builder()
            .name("Alice Dupont")
            .email("alice@company.com")
            .department("Engineering")
            .salary(5000.0)
            .active(true)
            .build());
    }

    @Test
    @DisplayName("GET /api/employees — devrait retourner les données de la vraie DB")
    void getAllEmployees_shouldReturnRealDatabaseData() throws Exception {
        mockMvc.perform(get("/api/employees"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$").isArray())
            .andExpect(jsonPath("$.length()").value(1))
            .andExpect(jsonPath("$[0].name").value("Alice Dupont"))
            .andExpect(jsonPath("$[0].email").value("alice@company.com"));
    }

    @Test
    @DisplayName("POST /api/employees — devrait persister en base de données réelle")
    void createEmployee_shouldPersistToRealDatabase() throws Exception {
        CreateEmployeeRequest request = new CreateEmployeeRequest(
            "Bob Martin", "bob@company.com", "Marketing", 4000.0
        );

        mockMvc.perform(post("/api/employees")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.name").value("Bob Martin"));

        // Vérification directe en base de données
        assertThat(employeeRepository.findByEmailIgnoreCase("bob@company.com")).isPresent();
        assertThat(employeeRepository.count()).isEqualTo(2);
    }

    @Test
    @DisplayName("Flux complet — créer, lire, modifier, supprimer")
    void fullCrudFlow_shouldWorkEndToEnd() throws Exception {
        // CREATE
        CreateEmployeeRequest createRequest = new CreateEmployeeRequest(
            "Charlie", "charlie@company.com", "HR", 3500.0
        );
        String createResponse = mockMvc.perform(post("/api/employees")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(createRequest)))
            .andExpect(status().isCreated())
            .andReturn().getResponse().getContentAsString();

        Long createdId = objectMapper.readTree(createResponse).get("id").asLong();

        // READ
        mockMvc.perform(get("/api/employees/" + createdId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("Charlie"));

        // UPDATE
        UpdateEmployeeRequest updateRequest = new UpdateEmployeeRequest("Charlie Updated", 4000.0);
        mockMvc.perform(put("/api/employees/" + createdId)
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(updateRequest)))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("Charlie Updated"));

        // DELETE
        mockMvc.perform(delete("/api/employees/" + createdId))
            .andExpect(status().isNoContent());

        // VERIFY DELETED
        mockMvc.perform(get("/api/employees/" + createdId))
            .andExpect(status().isNotFound());
    }
}
```

### 5.5 Optimisation — Réutilisation du container

Démarrer un container Docker pour chaque classe de test est lent. On peut partager un container entre plusieurs classes avec le pattern Singleton :

```java
// Classe abstraite partagée entre tous les tests d'intégration
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
public abstract class AbstractIntegrationTest {

    static final PostgreSQLContainer<?> POSTGRES;

    static {
        POSTGRES = new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("integration_test")
            .withUsername("test")
            .withPassword("test")
            .withReuse(true); // Réutiliser le container entre les tests
        POSTGRES.start();
    }

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", POSTGRES::getJdbcUrl);
        registry.add("spring.datasource.username", POSTGRES::getUsername);
        registry.add("spring.datasource.password", POSTGRES::getPassword);
    }
}

// Classes de test qui étendent la classe abstraite
class EmployeeIntegrationTest extends AbstractIntegrationTest {
    // Hérite de la configuration du container
}

class ProjectIntegrationTest extends AbstractIntegrationTest {
    // Même container réutilisé
}
```

---

## 6. Structure des packages de test

Une structure de packages bien organisée est essentielle pour la maintenabilité.

```
src/
└── test/
    └── java/
        └── com/company/app/
            ├── unit/
            │   ├── service/
            │   │   ├── EmployeeServiceTest.java
            │   │   ├── ProjectServiceTest.java
            │   │   └── TaskServiceTest.java
            │   ├── mapper/
            │   │   ├── EmployeeMapperTest.java
            │   │   └── ProjectMapperTest.java
            │   └── validator/
            │       └── EmployeeValidatorTest.java
            ├── integration/
            │   ├── repository/
            │   │   ├── EmployeeRepositoryTest.java
            │   │   └── ProjectRepositoryTest.java
            │   └── controller/
            │       ├── EmployeeControllerTest.java    (@WebMvcTest)
            │       └── ProjectControllerTest.java
            └── e2e/
                ├── AbstractIntegrationTest.java
                ├── EmployeeE2ETest.java               (Testcontainers)
                └── ProjectE2ETest.java
```

---

## 7. Bonnes pratiques de tests

### 7.1 Conventions de nommage

La convention recommandée : `methodName_stateUnderTest_expectedBehavior`

```java
// BON — nom descriptif et structuré
void findById_whenEmployeeExists_shouldReturnEmployee()
void findById_whenEmployeeNotFound_shouldThrowNotFoundException()
void create_withValidData_shouldSaveAndReturnDTO()
void create_withDuplicateEmail_shouldThrowDuplicateEmailException()
void delete_whenEmployeeHasProjects_shouldThrowConflictException()

// MAUVAIS — trop vague
void testFindById()
void test1()
void shouldWork()
```

Avec `@DisplayName`, on peut écrire des descriptions en français :

```java
@Test
@DisplayName("findById — devrait retourner l'employé quand il existe en base")
void findById_whenExists_shouldReturnEmployee() { /* ... */ }
```

### 7.2 Un seul concept logique par test

Chaque test ne doit valider qu'un seul comportement. Si vous utilisez plusieurs `when/then`, envisagez de diviser le test.

```java
// MAUVAIS — test qui vérifie trop de choses
@Test
void testEmployee() {
    Employee emp = employeeService.create(request);
    assertThat(emp.getName()).isEqualTo("Alice");
    assertThat(emp.isActive()).isTrue();
    verify(emailService).sendWelcomeEmail(anyString());
    verify(auditService).log(anyString(), anyString());
    // ... 10 autres assertions
}

// MIEUX — tests séparés et focalisés
@Test
void create_shouldReturnEmployeeWithCorrectName() { /* ... */ }

@Test
void create_shouldSetEmployeeAsActive() { /* ... */ }

@Test
void create_shouldSendWelcomeEmail() { /* ... */ }
```

### 7.3 Tests indépendants et isolés

- Ne pas utiliser de variables statiques mutables entre les tests
- Utiliser `@BeforeEach` pour initialiser l'état, pas `@BeforeAll`
- Chaque test doit pouvoir s'exécuter seul ou dans n'importe quel ordre

### 7.4 JaCoCo — mesurer la couverture de code

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.11</version>
    <executions>
        <!-- Préparer l'agent JaCoCo -->
        <execution>
            <id>prepare-agent</id>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <!-- Générer le rapport après les tests -->
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals><goal>report</goal></goals>
        </execution>
        <!-- Vérifier le seuil de couverture -->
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
                                <minimum>0.80</minimum> <!-- 80% minimum -->
                            </limit>
                            <limit>
                                <counter>BRANCH</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.75</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Générer le rapport : `mvn test jacoco:report`
Le rapport HTML se trouve dans : `target/site/jacoco/index.html`

### 7.5 Mutation Testing avec PIT

Le mutation testing modifie le code source (mutations) et vérifie que les tests détectent ces modifications. Un test qui ne détecte pas une mutation est un test faible.

```xml
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.15.3</version>
    <dependencies>
        <dependency>
            <groupId>org.pitest</groupId>
            <artifactId>pitest-junit5-plugin</artifactId>
            <version>1.2.1</version>
        </dependency>
    </dependencies>
    <configuration>
        <targetClasses>
            <param>com.company.app.service.*</param>
        </targetClasses>
        <targetTests>
            <param>com.company.app.unit.*</param>
        </targetTests>
        <mutationThreshold>70</mutationThreshold>
    </configuration>
</plugin>
```

Lancer : `mvn test-compile org.pitest:pitest-maven:mutationCoverage`

---

## 8. Résumé et points clés

| Concept | Outil | Annotation principale |
|---------|-------|-----------------------|
| Tests unitaires | JUnit 5 + AssertJ | `@Test`, `@BeforeEach` |
| Isolation des dépendances | Mockito | `@Mock`, `@InjectMocks` |
| Tests Controller | Spring Boot Test | `@WebMvcTest`, `MockMvc` |
| Tests Repository | Spring Boot Test | `@DataJpaTest` |
| Tests d'intégration réalistes | Testcontainers | `@Testcontainers`, `@Container` |
| Couverture de code | JaCoCo | Configuration Maven |
| Mutation Testing | PIT | Configuration Maven |

### Checklist avant de soumettre vos tests

- [ ] Chaque test a un nom descriptif (convention `methodName_state_expected`)
- [ ] Les tests suivent le pattern Given-When-Then
- [ ] Chaque test vérifie un seul comportement
- [ ] Les mocks sont correctement configurés et vérifiés
- [ ] La couverture de code atteint au moins 80%
- [ ] Les tests sont indépendants (pas d'ordre requis)
- [ ] Les tests d'intégration utilisent Testcontainers (pas H2 pour valider le SQL)
- [ ] Les assertions sont précises et significatives (pas de `assertNotNull` seul)

---

*Fin du Module 06 — Tests Backend Java avec Spring Boot*
