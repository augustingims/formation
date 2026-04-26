# Module 05 — Conception d'API REST : OpenAPI, MapStruct, Validation & Exception Handling

---

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

1. Expliquer et appliquer les 6 contraintes REST dans la conception d'une API.
2. Concevoir des URIs propres et cohérentes suivant les conventions REST.
3. Utiliser correctement les codes de statut HTTP et les méthodes HTTP.
4. Documenter une API avec OpenAPI / Swagger (springdoc-openapi).
5. Utiliser MapStruct pour mapper les entités JPA vers les DTOs (et vice-versa).
6. Valider les entrées utilisateur avec Jakarta Validation et créer des contraintes personnalisées.
7. Implémenter un gestionnaire d'exceptions global (`@RestControllerAdvice`) avec des réponses JSON standardisées.
8. Configurer Logback pour un logging professionnel avec différents niveaux et appenders.

---

## 1. Principes REST

### 1.1 Définition

REST (Representational State Transfer) est un style architectural pour les systèmes distribués, défini par Roy Fielding dans sa thèse de doctorat en 2000. Une API est dite RESTful lorsqu'elle respecte les 6 contraintes suivantes.

---

### 1.2 Les 6 contraintes REST

#### Contrainte 1 : Client-Server (Client-Serveur)

Le client et le serveur sont des entités séparées qui communiquent via une interface uniforme.

**Principe :** Séparation des responsabilités.
- Le **serveur** gère les données, la logique métier, la persistance.
- Le **client** gère l'interface utilisateur et l'expérience utilisateur.

**Avantage :** Chaque partie peut évoluer indépendamment. On peut remplacer Angular par React sans toucher au backend.

#### Contrainte 2 : Stateless (Sans état)

Chaque requête du client vers le serveur doit contenir toutes les informations nécessaires à son traitement. Le serveur ne stocke aucun contexte de session entre les requêtes.

**Ce que ça signifie :**
- Pas de `HttpSession` côté serveur.
- Le token d'authentification est envoyé dans chaque requête.
- Chaque requête est indépendante et autonome.

**Avantage :** Scalabilité horizontale facile. N'importe quelle instance du serveur peut traiter n'importe quelle requête.

```
Mauvais (stateful) :
POST /login → Server stocke session_id=abc123
GET /dashboard → Server cherche session_id=abc123 → OK

Bon (stateless) :
POST /login → Reçoit JWT
GET /dashboard → Envoie JWT dans le header Authorization → Server valide JWT, OK
```

#### Contrainte 3 : Cacheable (Mise en cache)

Les réponses doivent indiquer si elles peuvent être mises en cache par le client ou un intermédiaire (proxy, CDN).

```java
// Spring : configurer les en-têtes de cache
@GetMapping("/products/{id}")
public ResponseEntity<ProductResponse> getProduct(@PathVariable Long id) {
    ProductResponse product = productService.findById(id);
    return ResponseEntity.ok()
            // La réponse peut être mise en cache pendant 5 minutes
            .cacheControl(CacheControl.maxAge(5, TimeUnit.MINUTES))
            .body(product);
}
```

#### Contrainte 4 : Uniform Interface (Interface uniforme)

C'est la contrainte centrale de REST. Elle implique 4 sous-contraintes :

- **Identification des ressources** : Chaque ressource a une URI unique.
- **Manipulation des ressources via des représentations** : Le client manipule les ressources via leurs représentations JSON/XML.
- **Messages auto-descriptifs** : Chaque message contient assez d'informations pour être traité (Content-Type, méthode HTTP...).
- **HATEOAS** : L'API fournit des liens vers les actions disponibles.

#### Contrainte 5 : Layered System (Système en couches)

L'architecture peut être organisée en couches (load balancer, cache, gateway, serveur d'application). Le client ne sait pas à quelle couche il parle.

#### Contrainte 6 : Code on Demand (Optionnel)

Le serveur peut envoyer du code exécutable au client (ex: JavaScript). C'est la seule contrainte optionnelle.

---

### 1.3 Ressources et URIs — Bonnes pratiques

#### Les ressources sont des noms, pas des verbes

```
MAUVAIS :
GET /getUsers              ← verbe dans l'URI
POST /createUser           ← verbe dans l'URI
DELETE /deleteUser/5       ← verbe dans l'URI

BON :
GET /users                 ← liste des utilisateurs
POST /users                ← créer un utilisateur
GET /users/5               ← un utilisateur spécifique
PUT /users/5               ← remplacer un utilisateur
PATCH /users/5             ← modifier partiellement
DELETE /users/5            ← supprimer un utilisateur
```

#### Nommage des URIs

```
Règles :
✓ Utiliser des noms au pluriel : /users, /products, /orders
✓ Minuscules uniquement : /user-profiles (pas /UserProfiles)
✓ Tirets pour les espaces : /user-profiles (pas /user_profiles)
✓ Pas de fichiers d'extension : /users/5 (pas /users/5.json)

Sous-ressources (relations) :
GET /users/5/orders          ← les commandes de l'utilisateur 5
GET /users/5/orders/12       ← la commande 12 de l'utilisateur 5
POST /users/5/orders         ← créer une commande pour l'utilisateur 5
DELETE /users/5/orders/12    ← supprimer la commande 12

Filtrage, tri, pagination (query params, pas dans le chemin) :
GET /products?category=electronics&minPrice=100&maxPrice=500
GET /users?sort=lastName,asc&sort=firstName,asc
GET /orders?page=0&size=20&sort=createdAt,desc
```

---

### 1.4 Méthodes HTTP et leur sémantique

| Méthode | Sémantique | Idempotent | Safe | Corps |
|---------|------------|------------|------|-------|
| `GET` | Lire une ressource | Oui | Oui | Non |
| `POST` | Créer une ressource | Non | Non | Oui |
| `PUT` | Remplacer une ressource (complète) | Oui | Non | Oui |
| `PATCH` | Modifier partiellement une ressource | Non | Non | Oui |
| `DELETE` | Supprimer une ressource | Oui | Non | Non |
| `HEAD` | Comme GET mais sans le corps de réponse | Oui | Oui | Non |
| `OPTIONS` | Lister les méthodes disponibles (CORS pre-flight) | Oui | Oui | Non |

**Idempotent** : Appeler la méthode N fois donne le même résultat qu'une seule fois.
**Safe** : La méthode ne modifie pas l'état du serveur.

```
PUT vs PATCH :

PUT /users/5 { "firstName": "Jean", "lastName": "Dupont", "email": "jean@test.com" }
→ Remplace TOUT l'utilisateur (envoyer tous les champs)

PATCH /users/5 { "firstName": "Jean-Pierre" }
→ Modifie UNIQUEMENT le prénom (les autres champs sont inchangés)
```

---

### 1.5 Codes de statut HTTP

#### 2xx — Succès

| Code | Nom | Utilisation |
|------|-----|-------------|
| `200 OK` | Succès | GET, PUT, PATCH, DELETE (avec corps) |
| `201 Created` | Créé | POST réussi. Inclure `Location` header |
| `204 No Content` | Pas de contenu | DELETE, PUT/PATCH sans corps de réponse |

#### 4xx — Erreur client

| Code | Nom | Utilisation |
|------|-----|-------------|
| `400 Bad Request` | Mauvaise requête | Validation échouée, JSON malformé |
| `401 Unauthorized` | Non authentifié | Token manquant ou invalide |
| `403 Forbidden` | Interdit | Authentifié mais pas autorisé |
| `404 Not Found` | Non trouvé | Ressource inexistante |
| `409 Conflict` | Conflit | Email déjà utilisé, doublon |
| `422 Unprocessable Entity` | Non traitable | Validation sémantique échouée |

#### 5xx — Erreur serveur

| Code | Nom | Utilisation |
|------|-----|-------------|
| `500 Internal Server Error` | Erreur interne | Exception non gérée |
| `503 Service Unavailable` | Service indisponible | Serveur surchargé ou en maintenance |

```java
// Exemples d'utilisation dans Spring
return ResponseEntity.ok(resource);                            // 200
return ResponseEntity.status(HttpStatus.CREATED).body(dto);   // 201
return ResponseEntity.noContent().build();                     // 204
return ResponseEntity.notFound().build();                      // 404
return ResponseEntity.badRequest().body(errorDetails);        // 400
return ResponseEntity.status(HttpStatus.CONFLICT).body(...);  // 409
```

---

### 1.6 HATEOAS (Hypermedia As The Engine Of Application State)

HATEOAS est une contrainte REST qui stipule que les réponses API doivent inclure des liens vers les actions disponibles. Le client n'a pas besoin de connaître les URLs à l'avance.

```json
// Réponse HATEOAS pour un utilisateur
{
  "id": 5,
  "firstName": "Alice",
  "lastName": "Martin",
  "_links": {
    "self": { "href": "/api/v1/users/5" },
    "update": { "href": "/api/v1/users/5", "method": "PUT" },
    "delete": { "href": "/api/v1/users/5", "method": "DELETE" },
    "orders": { "href": "/api/v1/users/5/orders" }
  }
}
```

```java
// Avec Spring HATEOAS
// dependency: spring-boot-starter-hateoas
@GetMapping("/{id}")
public EntityModel<UserResponse> getUser(@PathVariable Long id) {
    UserResponse user = userService.findById(id);
    return EntityModel.of(user,
            linkTo(methodOn(UserController.class).getUser(id)).withSelfRel(),
            linkTo(methodOn(UserController.class).getAllUsers()).withRel("users")
    );
}
```

---

### 1.7 Versioning d'API

Inévitablement, une API évolue et des changements incompatibles (breaking changes) sont nécessaires. Le versioning permet de maintenir la compatibilité.

#### Option 1 : Versioning par URL (recommandé)

```
/api/v1/users
/api/v2/users    ← nouvelle version avec changements incompatibles
```

Avantages : Simple, visible, lisible dans les logs.
Inconvénient : URI moins "propre" selon les puristes.

#### Option 2 : Versioning par en-tête (Header)

```
GET /api/users
Accept: application/vnd.myapi.v2+json
```

#### Option 3 : Versioning par paramètre de requête

```
GET /api/users?version=2
```

```java
// Implémentation du versioning par URL
@RestController
@RequestMapping("/api/v1/users")
public class UserControllerV1 { ... }

@RestController
@RequestMapping("/api/v2/users")
public class UserControllerV2 { ... }
```

---

### 1.8 Format de réponse cohérent

Définir un wrapper de réponse uniforme pour toutes les réponses API :

```java
package com.formation.api.dto;

import com.fasterxml.jackson.annotation.JsonInclude;
import lombok.*;

import java.time.LocalDateTime;

/**
 * Wrapper de réponse API standardisé.
 * Toutes les réponses de l'API utilisent ce format.
 *
 * @JsonInclude(NON_NULL) : les champs null ne sont pas inclus dans le JSON
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ApiResponse<T> {

    @Builder.Default
    private boolean success = true;

    private String message;

    private T data;           // La donnée principale (peut être null en cas d'erreur)

    private Object errors;    // Les erreurs de validation (peut être null en cas de succès)

    @Builder.Default
    private LocalDateTime timestamp = LocalDateTime.now();

    // Factory methods pour créer des réponses facilement
    public static <T> ApiResponse<T> success(T data) {
        return ApiResponse.<T>builder()
                .success(true)
                .data(data)
                .build();
    }

    public static <T> ApiResponse<T> success(T data, String message) {
        return ApiResponse.<T>builder()
                .success(true)
                .data(data)
                .message(message)
                .build();
    }

    public static <T> ApiResponse<T> error(String message) {
        return ApiResponse.<T>builder()
                .success(false)
                .message(message)
                .build();
    }

    public static <T> ApiResponse<T> error(String message, Object errors) {
        return ApiResponse.<T>builder()
                .success(false)
                .message(message)
                .errors(errors)
                .build();
    }
}
```

```json
// Réponse réussie
{
  "success": true,
  "data": {
    "id": 1,
    "firstName": "Alice"
  },
  "timestamp": "2024-01-15T10:30:00"
}

// Réponse d'erreur
{
  "success": false,
  "message": "Validation échouée",
  "errors": {
    "email": "Format d'email invalide",
    "password": "Le mot de passe doit contenir au moins 8 caractères"
  },
  "timestamp": "2024-01-15T10:30:00"
}
```

---

## 2. OpenAPI / Swagger

### 2.1 Qu'est-ce qu'OpenAPI ?

OpenAPI (anciennement Swagger) est une **spécification standard** pour décrire les API REST. Elle permet de :
- Générer automatiquement une documentation interactive.
- Générer des clients API dans différents langages.
- Tester les endpoints directement depuis le navigateur.

### 2.2 Dépendance Maven

```xml
<!-- springdoc-openapi - génère la doc Swagger automatiquement -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

Après ajout de cette dépendance, l'interface Swagger est disponible à :
- `http://localhost:8080/swagger-ui.html`
- `http://localhost:8080/swagger-ui/index.html`
- Le fichier JSON OpenAPI : `http://localhost:8080/v3/api-docs`

### 2.3 Configuration globale de l'API

```java
package com.formation.api.config;

import io.swagger.v3.oas.annotations.OpenAPIDefinition;
import io.swagger.v3.oas.annotations.enums.SecuritySchemeIn;
import io.swagger.v3.oas.annotations.enums.SecuritySchemeType;
import io.swagger.v3.oas.annotations.info.Contact;
import io.swagger.v3.oas.annotations.info.Info;
import io.swagger.v3.oas.annotations.info.License;
import io.swagger.v3.oas.annotations.security.SecurityScheme;
import io.swagger.v3.oas.annotations.servers.Server;
import org.springframework.context.annotation.Configuration;

/**
 * Configuration globale de la documentation OpenAPI.
 *
 * @OpenAPIDefinition : définit les métadonnées de l'API (titre, version, description)
 *                      et les serveurs disponibles.
 *
 * @SecurityScheme : définit un schéma de sécurité global réutilisable dans toute l'API.
 *                   Ici, on définit l'authentification JWT Bearer.
 */
@Configuration
@OpenAPIDefinition(
        info = @Info(
                title = "Formation API",
                version = "v1.0",
                description = "API REST de la plateforme de formation fullstack Java/Angular",
                contact = @Contact(
                        name = "Équipe Formation",
                        email = "formation@example.com",
                        url = "https://formation.example.com"
                ),
                license = @License(
                        name = "Apache 2.0",
                        url = "https://www.apache.org/licenses/LICENSE-2.0"
                )
        ),
        servers = {
                @Server(url = "http://localhost:8080", description = "Serveur de développement"),
                @Server(url = "https://api.formation.com", description = "Serveur de production")
        }
)
@SecurityScheme(
        name = "bearerAuth",           // Nom du schéma (référencé dans les controllers)
        description = "JWT Bearer Token. Entrez le token sans le préfixe 'Bearer '",
        scheme = "bearer",             // Schéma HTTP : bearer
        type = SecuritySchemeType.HTTP,// Type : HTTP (vs apiKey, oauth2...)
        bearerFormat = "JWT",          // Format : JWT
        in = SecuritySchemeIn.HEADER   // Le token est dans le header HTTP
)
public class OpenApiConfig {
    // La classe est vide : la configuration est portée par les annotations
}
```

### 2.4 Annotations sur les Controllers

```java
package com.formation.api.controller;

import com.formation.api.dto.UserCreateRequest;
import com.formation.api.dto.UserResponse;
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
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

/**
 * @Tag : regroupe les endpoints sous un label dans l'interface Swagger.
 *        name = nom du groupe, description = description affichée.
 *
 * @SecurityRequirement : indique que tous les endpoints de ce controller
 *                         nécessitent le schéma "bearerAuth" défini dans OpenApiConfig.
 */
@RestController
@RequestMapping("/api/v1/users")
@Tag(name = "Utilisateurs", description = "Endpoints de gestion des utilisateurs")
@SecurityRequirement(name = "bearerAuth") // Toute la classe nécessite un JWT
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    /**
     * @Operation : décrit l'opération (l'endpoint).
     *   summary  = résumé court affiché dans la liste des endpoints
     *   description = description longue affichée quand on déplie l'endpoint
     *
     * @ApiResponses : liste des codes de réponse possibles.
     * @ApiResponse  : décrit un code de réponse spécifique.
     *   responseCode = le code HTTP (String)
     *   description  = description de ce cas
     *   content      = le format du corps de réponse (schema)
     */
    @GetMapping
    @Operation(
            summary = "Lister tous les utilisateurs",
            description = "Retourne la liste complète des utilisateurs. Réservé aux administrateurs."
    )
    @ApiResponses({
            @ApiResponse(
                    responseCode = "200",
                    description = "Liste récupérée avec succès",
                    content = @Content(schema = @Schema(implementation = UserResponse.class))
            ),
            @ApiResponse(
                    responseCode = "401",
                    description = "Non authentifié",
                    content = @Content(schema = @Schema(implementation = ErrorResponse.class))
            ),
            @ApiResponse(
                    responseCode = "403",
                    description = "Accès refusé - rôle ADMIN requis",
                    content = @Content(schema = @Schema(implementation = ErrorResponse.class))
            )
    })
    public ResponseEntity<List<UserResponse>> getAllUsers() {
        return ResponseEntity.ok(userService.findAll());
    }

    @GetMapping("/{id}")
    @Operation(summary = "Récupérer un utilisateur par son ID")
    @ApiResponses({
            @ApiResponse(responseCode = "200", description = "Utilisateur trouvé"),
            @ApiResponse(responseCode = "404", description = "Utilisateur non trouvé")
    })
    public ResponseEntity<UserResponse> getUserById(
            /**
             * @Parameter : décrit un paramètre de la méthode dans Swagger.
             *   description = description du paramètre
             *   required    = si le paramètre est obligatoire
             *   example     = valeur d'exemple affichée dans Swagger
             */
            @Parameter(description = "Identifiant unique de l'utilisateur", required = true, example = "1")
            @PathVariable Long id
    ) {
        return ResponseEntity.ok(userService.findById(id));
    }

    @PostMapping
    @Operation(
            summary = "Créer un nouvel utilisateur",
            description = "Crée un nouvel utilisateur avec le rôle USER par défaut."
    )
    public ResponseEntity<UserResponse> createUser(
            @Parameter(description = "Données du nouvel utilisateur")
            @RequestBody @Valid UserCreateRequest request
    ) {
        UserResponse created = userService.create(request);
        return ResponseEntity
                .status(201)
                .header("Location", "/api/v1/users/" + created.getId())
                .body(created);
    }
}
```

### 2.5 Annotations sur les modèles (DTOs)

```java
package com.formation.api.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.*;
import lombok.*;

/**
 * @Schema sur la classe : description générale du DTO dans Swagger.
 * @Schema sur les champs : description, exemple, contraintes affichées dans la doc.
 */
@Schema(
        name = "UserCreateRequest",
        description = "DTO pour la création d'un utilisateur"
)
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class UserCreateRequest {

    @Schema(
            description = "Prénom de l'utilisateur",
            example = "Jean",
            requiredMode = Schema.RequiredMode.REQUIRED,
            minLength = 2,
            maxLength = 50
    )
    @NotBlank(message = "Le prénom est obligatoire")
    @Size(min = 2, max = 50)
    private String firstName;

    @Schema(description = "Nom de famille", example = "Dupont", requiredMode = Schema.RequiredMode.REQUIRED)
    @NotBlank(message = "Le nom est obligatoire")
    private String lastName;

    @Schema(description = "Adresse email unique", example = "jean.dupont@example.com")
    @Email
    @NotBlank
    private String email;

    @Schema(
            description = "Mot de passe (minimum 8 caractères, doit contenir au moins un chiffre)",
            example = "Password123!",
            minLength = 8
    )
    @NotBlank
    @Size(min = 8)
    @Pattern(
            regexp = "^(?=.*[0-9])(?=.*[a-zA-Z]).{8,}$",
            message = "Le mot de passe doit contenir au moins une lettre et un chiffre"
    )
    private String password;
}
```

### 2.6 Configuration application.yml pour SpringDoc

```yaml
springdoc:
  api-docs:
    path: /v3/api-docs        # Chemin du fichier JSON OpenAPI
    enabled: true
  swagger-ui:
    path: /swagger-ui.html   # Chemin de l'interface Swagger
    enabled: true
    operations-sorter: method # Trier les opérations par méthode HTTP
    tags-sorter: alpha        # Trier les tags alphabétiquement
    display-request-duration: true  # Afficher la durée des requêtes
    try-it-out-enabled: true  # Permettre les tests depuis Swagger
  show-actuator: false        # Ne pas afficher les endpoints actuator dans Swagger
  packages-to-scan: com.formation  # Scanner uniquement ce package
```

---

## 3. MapStruct

### 3.1 Pourquoi MapStruct ?

Dans une architecture en couches (Controller → Service → Repository), on ne doit jamais exposer directement les entités JPA dans les réponses API car :

1. Cela crée un couplage fort entre la couche API et la couche persistance.
2. Cela peut exposer des données sensibles (mots de passe hashés, etc.).
3. Les relations JPA peuvent provoquer des boucles infinies lors de la sérialisation JSON.
4. Les changements de structure de la base de données impacteraient directement l'API.

**MapStruct** génère automatiquement le code de mapping entre entités et DTOs à la compilation.

### 3.2 Dépendances Maven

```xml
<!-- MapStruct -->
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version>
</dependency>

<!-- Plugin Maven pour générer le code MapStruct -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>1.5.5.Final</version>
            </path>
            <!-- Lombok doit être avant MapStruct dans la liste -->
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok-mapstruct-binding</artifactId>
                <version>0.2.0</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

### 3.3 Mapper simple

```java
package com.formation.api.mapper;

import com.formation.api.dto.EmployeeResponse;
import com.formation.api.model.Employee;
import org.mapstruct.Mapper;
import org.mapstruct.Mapping;
import org.mapstruct.MappingTarget;

import java.util.List;

/**
 * Interface de mapping entre Employee (entité) et EmployeeResponse (DTO).
 *
 * @Mapper(componentModel = "spring") :
 *   - Indique à MapStruct de générer un mapper.
 *   - componentModel = "spring" : l'implémentation générée sera un bean Spring (@Component).
 *     Vous pourrez l'injecter via @Autowired ou dans un constructeur.
 *
 * MapStruct génère l'implémentation à la COMPILATION dans target/generated-sources/
 */
@Mapper(componentModel = "spring")
public interface EmployeeMapper {

    /**
     * Convertit une entité Employee en DTO EmployeeResponse.
     *
     * Si les noms des propriétés correspondent, MapStruct mappe automatiquement.
     * Sinon, utilisez @Mapping pour les cas spéciaux.
     *
     * @Mapping(source, target) :
     *   source = propriété de l'objet SOURCE (Employee)
     *   target = propriété de l'objet CIBLE (EmployeeResponse)
     */
    @Mapping(source = "department.name", target = "departmentName")  // Mapping imbriqué
    @Mapping(source = "firstName", target = "fullName",
             expression = "java(employee.getFirstName() + ' ' + employee.getLastName())")
    EmployeeResponse toDto(Employee employee);

    /**
     * Convertit un DTO EmployeeCreateRequest en entité Employee.
     * Ignore les champs qui ne doivent pas être mappés depuis le DTO.
     *
     * @Mapping(target = "...", ignore = true) : ignorer ce champ lors du mapping
     */
    @Mapping(target = "id", ignore = true)           // L'ID est généré par la DB
    @Mapping(target = "createdAt", ignore = true)    // Géré par @PrePersist
    @Mapping(target = "department", ignore = true)   // Mappé séparément dans le service
    Employee toEntity(EmployeeCreateRequest request);

    /**
     * Mappe une liste d'entités vers une liste de DTOs.
     * MapStruct génère automatiquement la boucle.
     * Utilise la méthode toDto() définie ci-dessus pour chaque élément.
     */
    List<EmployeeResponse> toDtoList(List<Employee> employees);

    /**
     * Met à jour une entité existante à partir d'un DTO.
     * Utile pour les opérations PUT/PATCH.
     *
     * @MappingTarget : indique que ce paramètre est la CIBLE de la mise à jour.
     *                  L'entité est modifiée en place, pas recréée.
     */
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    void updateEntityFromDto(EmployeeUpdateRequest request, @MappingTarget Employee employee);
}
```

### 3.4 Mapper avec @AfterMapping

```java
@Mapper(componentModel = "spring")
public abstract class OrderMapper {

    // Injection possible dans les mappers abstraits
    @Autowired
    protected ProductService productService;

    @Mapping(target = "totalAmount", ignore = true) // Calculé dans @AfterMapping
    @Mapping(source = "customer.email", target = "customerEmail")
    public abstract OrderResponse toDto(Order order);

    /**
     * @AfterMapping : appelé APRÈS que MapStruct a fini le mapping de base.
     * Permet d'effectuer des traitements personnalisés sur le résultat.
     *
     * @MappingTarget : la référence à l'objet résultant (déjà partiellement mappé).
     */
    @AfterMapping
    protected void calculateTotalAmount(Order order, @MappingTarget OrderResponse dto) {
        // Calcule le montant total après le mapping des lignes de commande
        BigDecimal total = order.getOrderLines().stream()
                .map(line -> line.getUnitPrice().multiply(BigDecimal.valueOf(line.getQuantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
        dto.setTotalAmount(total);
    }
}
```

### 3.5 Mapper avec objets imbriqués

```java
// Entités
@Entity
public class Address {
    private String street;
    private String city;
    private String zipCode;
    private String country;
}

@Entity
public class Customer {
    private Long id;
    private String firstName;
    private String lastName;
    @ManyToOne
    private Address address;
}

// DTOs
public record AddressDto(String street, String city, String zipCode, String country) {}

public record CustomerResponse(
    Long id,
    String firstName,
    String lastName,
    AddressDto address  // Objet imbriqué mappé automatiquement
) {}

// Mapper - MapStruct mappe automatiquement les objets imbriqués
// si un mapper pour le type imbriqué est disponible (via uses)
@Mapper(componentModel = "spring", uses = {AddressMapper.class})
public interface CustomerMapper {
    CustomerResponse toDto(Customer customer);
}

@Mapper(componentModel = "spring")
public interface AddressMapper {
    AddressDto toDto(Address address);
}
```

### 3.6 Exemple complet — EmployeeMapper

```java
package com.formation.api.mapper;

import com.formation.api.dto.employee.EmployeeCreateRequest;
import com.formation.api.dto.employee.EmployeeResponse;
import com.formation.api.dto.employee.EmployeeUpdateRequest;
import com.formation.api.model.Department;
import com.formation.api.model.Employee;
import org.mapstruct.*;

import java.util.List;

@Mapper(
        componentModel = "spring",
        // unmappedTargetPolicy : que faire si un champ de la cible n'est pas mappé ?
        // WARN = avertissement à la compilation (utile en dev)
        // ERROR = erreur de compilation (strict)
        // IGNORE = ignorer silencieusement
        unmappedTargetPolicy = ReportingPolicy.WARN,
        // nullValueMappingStrategy : que faire si la source est null ?
        // RETURN_NULL = retourner null (défaut)
        // RETURN_DEFAULT = retourner un objet vide
        nullValueMappingStrategy = NullValueMappingStrategy.RETURN_NULL
)
public interface EmployeeMapper {

    @Mapping(source = "department.name", target = "departmentName")
    @Mapping(source = "department.id", target = "departmentId")
    EmployeeResponse toDto(Employee employee);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "department", ignore = true) // Géré dans le service
    Employee toEntity(EmployeeCreateRequest request);

    // NullValuePropertyMappingStrategy.IGNORE : si la propriété source est null,
    // ne pas écraser la valeur existante dans la cible (utile pour PATCH)
    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "department", ignore = true)
    void updateEmployeeFromRequest(EmployeeUpdateRequest request, @MappingTarget Employee employee);

    List<EmployeeResponse> toDtoList(List<Employee> employees);
}
```

---

## 4. Validation (Jakarta Validation)

### 4.1 Dépendance

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

### 4.2 @Valid dans les Controllers

```java
@PostMapping
public ResponseEntity<UserResponse> createUser(
        @RequestBody @Valid UserCreateRequest request  // @Valid active la validation
) {
    // Si @Valid échoue, MethodArgumentNotValidException est lancée automatiquement
    // et traitée par le GlobalExceptionHandler
    return ResponseEntity.status(201).body(userService.create(request));
}

// Pour les paramètres de chemin et de requête, utiliser @Validated sur la classe
@RestController
@Validated // Active la validation sur les @PathVariable et @RequestParam
public class ProductController {

    @GetMapping("/{id}")
    public ResponseEntity<ProductResponse> getProduct(
            @PathVariable @Positive(message = "L'ID doit être positif") Long id
    ) { ... }
}
```

### 4.3 Annotations de validation standards

```java
public class ProductCreateRequest {

    // @NotNull : la valeur ne peut pas être null (mais peut être vide pour une String)
    @NotNull(message = "Le nom est obligatoire")
    private String name;

    // @NotBlank : la String ne peut pas être null, vide ("") ou composée uniquement d'espaces
    // C'est la contrainte la plus stricte pour les Strings
    @NotBlank(message = "La description est obligatoire")
    private String description;

    // @NotEmpty : la collection/String/tableau ne peut pas être null ou vide
    // Pour les collections, utilisez @NotEmpty
    @NotEmpty(message = "Au moins une catégorie est requise")
    private List<String> categories;

    // @Size(min, max) : contrainte sur la longueur d'une String ou d'une collection
    @Size(min = 3, max = 100, message = "Le nom doit contenir entre 3 et 100 caractères")
    private String name;

    // @Min et @Max : valeurs numériques minimum et maximum
    @Min(value = 0, message = "Le prix ne peut pas être négatif")
    @Max(value = 999999, message = "Le prix est trop élevé")
    private BigDecimal price;

    // @Positive : le nombre doit être strictement positif (> 0)
    @Positive(message = "Le stock doit être positif")
    private int stockQuantity;

    // @PositiveOrZero : le nombre doit être positif ou égal à zéro (>= 0)
    @PositiveOrZero
    private int minimumStock;

    // @Email : valide le format d'une adresse email
    @Email(message = "L'adresse email du fournisseur est invalide")
    private String supplierEmail;

    // @Pattern : valide avec une expression régulière
    @Pattern(
            regexp = "^[A-Z]{2}[0-9]{6}$",
            message = "Le code produit doit être au format XX999999 (2 lettres + 6 chiffres)"
    )
    private String productCode;

    // @Future : la date doit être dans le futur
    @Future(message = "La date d'expiration doit être dans le futur")
    private LocalDate expirationDate;

    // @Past : la date doit être dans le passé
    @Past(message = "La date de fabrication doit être dans le passé")
    private LocalDate manufacturingDate;

    // @FutureOrPresent : la date doit être dans le futur ou aujourd'hui
    @FutureOrPresent
    private LocalDateTime availableFrom;

    // @DecimalMin et @DecimalMax : pour les BigDecimal avec précision
    @DecimalMin(value = "0.0", inclusive = false, message = "Le prix doit être supérieur à 0")
    @DecimalMax(value = "99999.99")
    private BigDecimal price;
}
```

### 4.4 Validation de groupes

Les groupes permettent d'appliquer des règles différentes selon le contexte (création vs mise à jour) :

```java
// Définir les interfaces de groupes
public interface OnCreate {}
public interface OnUpdate {}

// Utiliser les groupes dans le DTO
public class UserRequest {

    // Requis uniquement à la création (pas lors d'une mise à jour partielle)
    @NotBlank(groups = OnCreate.class)
    private String email;

    // Requis uniquement à la mise à jour
    @NotNull(groups = OnUpdate.class)
    private Long id;

    // Requis dans les deux cas
    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    private String firstName;
}

// Dans le Controller, utiliser @Validated avec le groupe
@PostMapping
public ResponseEntity<UserResponse> createUser(
        @RequestBody @Validated(OnCreate.class) UserRequest request
) { ... }

@PutMapping("/{id}")
public ResponseEntity<UserResponse> updateUser(
        @PathVariable Long id,
        @RequestBody @Validated(OnUpdate.class) UserRequest request
) { ... }
```

### 4.5 Contrainte personnalisée

Exemple : valider que l'email est unique en base de données.

#### Étape 1 : Créer l'annotation

```java
package com.formation.api.validation;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;

/**
 * Annotation de contrainte personnalisée pour vérifier l'unicité de l'email.
 *
 * @Constraint(validatedBy) : pointe vers la classe qui contient la logique de validation
 * @Target : sur quels éléments Java cette annotation peut être appliquée
 * @Retention : quand cette annotation est disponible (RUNTIME pour la validation)
 * @Documented : incluse dans la Javadoc
 */
@Documented
@Constraint(validatedBy = UniqueEmailValidator.class)
@Target({ElementType.FIELD, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface UniqueEmail {

    // message() est requis par la spec Jakarta Validation
    String message() default "Cet email est déjà utilisé";

    // groups() et payload() sont requis par la spec Jakarta Validation
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

#### Étape 2 : Implémenter le Validator

```java
package com.formation.api.validation;

import com.formation.api.repository.UserRepository;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;

/**
 * Implémentation de la logique de validation pour @UniqueEmail.
 *
 * ConstraintValidator<A, T> :
 *   A = l'annotation de contrainte (@UniqueEmail)
 *   T = le type de la valeur à valider (String ici)
 *
 * @Component : permet l'injection de beans Spring (UserRepository)
 */
@Component
@RequiredArgsConstructor
public class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {

    private final UserRepository userRepository;

    /**
     * Initialise le validator. Peut lire les attributs de l'annotation.
     * @param annotation l'annotation @UniqueEmail
     */
    @Override
    public void initialize(UniqueEmail annotation) {
        // On pourrait lire des attributs de l'annotation ici si nécessaire
    }

    /**
     * Effectue la validation.
     *
     * @param email   l'email à valider
     * @param context le contexte (permet de personnaliser le message d'erreur)
     * @return true si l'email est unique, false sinon
     */
    @Override
    public boolean isValid(String email, ConstraintValidatorContext context) {
        // Cas null géré par @NotNull/@NotBlank, on laisse passer ici
        if (email == null || email.isEmpty()) {
            return true;
        }

        boolean emailExists = userRepository.existsByEmail(email);

        if (emailExists) {
            // Optionnel : personnaliser le message d'erreur dynamiquement
            context.disableDefaultConstraintViolation();
            context.buildConstraintViolationWithTemplate(
                    "L'email '" + email + "' est déjà associé à un compte"
            ).addConstraintViolation();
        }

        return !emailExists;
    }
}
```

#### Étape 3 : Utiliser l'annotation

```java
public class RegisterRequest {

    @Email(message = "Format d'email invalide")
    @NotBlank(message = "L'email est obligatoire")
    @UniqueEmail  // Notre contrainte personnalisée
    private String email;

    // ...
}
```

---

## 5. GlobalExceptionHandler — Analyse complète

### 5.1 @ControllerAdvice vs @RestControllerAdvice

- `@ControllerAdvice` : intercepte les exceptions de tous les controllers. Doit retourner un `ModelAndView` ou `ResponseEntity`.
- `@RestControllerAdvice` : `@ControllerAdvice` + `@ResponseBody`. Retourne directement des objets sérialisés en JSON. C'est ce qu'on utilise pour les API REST.

### 5.2 Classe ErrorResponse

```java
package com.formation.api.exception;

import com.fasterxml.jackson.annotation.JsonFormat;
import com.fasterxml.jackson.annotation.JsonInclude;
import lombok.*;

import java.time.LocalDateTime;
import java.util.Map;

/**
 * DTO standardisé pour les réponses d'erreur de l'API.
 * Tous les endpoints retournent ce format en cas d'erreur.
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL) // Les champs null ne sont pas inclus dans le JSON
public class ErrorResponse {

    // Horodatage de l'erreur
    @Builder.Default
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss")
    private LocalDateTime timestamp = LocalDateTime.now();

    // Code de statut HTTP (ex: 404)
    private int status;

    // Libellé de l'erreur (ex: "Not Found")
    private String error;

    // Message d'erreur lisible par l'humain
    private String message;

    // Chemin de la requête qui a causé l'erreur
    private String path;

    // Map des erreurs de validation (champ → message d'erreur)
    // Null pour les erreurs autres que de validation
    private Map<String, String> validationErrors;
}
```

### 5.3 GlobalExceptionHandler complet

```java
package com.formation.api.exception;

import jakarta.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.authentication.DisabledException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

import java.util.HashMap;
import java.util.Map;

/**
 * Gestionnaire global d'exceptions pour l'API REST.
 *
 * @RestControllerAdvice : équivalent de @ControllerAdvice + @ResponseBody.
 *                         Intercepte les exceptions de tous les @RestController.
 *                         Retourne automatiquement du JSON.
 *
 * @Slf4j (Lombok) : injecte un Logger SLF4J. Permet d'utiliser log.info(), log.error(), etc.
 */
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // =========================================================
    //  EXCEPTIONS MÉTIER
    // =========================================================

    /**
     * Gère ResourceNotFoundException : ressource introuvable.
     * Retourne 404 Not Found.
     *
     * @ExceptionHandler : Spring appelle cette méthode quand une
     *                     ResourceNotFoundException est lancée depuis un Controller.
     */
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request
    ) {
        // Log au niveau WARN : ce n'est pas critique, mais utile pour le debugging
        log.warn("Ressource non trouvée : {} pour la requête : {}", ex.getMessage(), request.getRequestURI());

        ErrorResponse errorResponse = ErrorResponse.builder()
                .status(HttpStatus.NOT_FOUND.value())  // 404
                .error("Not Found")
                .message(ex.getMessage())
                .path(request.getRequestURI())         // URL de la requête
                .build();

        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(errorResponse);
    }

    /**
     * Gère DuplicateResourceException : tentative de créer une ressource dupliquée.
     * Retourne 409 Conflict.
     */
    @ExceptionHandler(DuplicateResourceException.class)
    public ResponseEntity<ErrorResponse> handleDuplicateResource(
            DuplicateResourceException ex,
            HttpServletRequest request
    ) {
        log.warn("Conflit de ressource : {}", ex.getMessage());

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(ErrorResponse.builder()
                        .status(409)
                        .error("Conflict")
                        .message(ex.getMessage())
                        .path(request.getRequestURI())
                        .build());
    }

    // =========================================================
    //  EXCEPTIONS DE VALIDATION
    // =========================================================

    /**
     * Gère MethodArgumentNotValidException : validation Jakarta (@Valid) échouée.
     * Lancée quand un @RequestBody annoté @Valid a des contraintes non respectées.
     * Retourne 400 Bad Request avec le détail de chaque erreur par champ.
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationErrors(
            MethodArgumentNotValidException ex,
            HttpServletRequest request
    ) {
        // Extraire toutes les erreurs de validation par champ
        Map<String, String> validationErrors = new HashMap<>();

        // getBindingResult().getAllErrors() retourne toutes les erreurs de validation
        ex.getBindingResult().getAllErrors().forEach(error -> {
            // FieldError est un sous-type de ObjectError pour les erreurs de champ spécifique
            if (error instanceof FieldError fieldError) {
                // getField() = nom du champ (ex: "email")
                // getDefaultMessage() = message d'erreur (ex: "Format d'email invalide")
                validationErrors.put(fieldError.getField(), fieldError.getDefaultMessage());
            } else {
                // Erreur au niveau de l'objet (pas d'un champ spécifique)
                validationErrors.put(error.getObjectName(), error.getDefaultMessage());
            }
        });

        log.debug("Erreurs de validation : {}", validationErrors);

        ErrorResponse errorResponse = ErrorResponse.builder()
                .status(400)
                .error("Bad Request")
                .message("La requête contient des données invalides")
                .path(request.getRequestURI())
                .validationErrors(validationErrors)  // Détail des erreurs par champ
                .build();

        return ResponseEntity.badRequest().body(errorResponse);
    }

    /**
     * Gère MissingServletRequestParameterException.
     * Lancée quand un @RequestParam required=true est absent.
     */
    @ExceptionHandler(MissingServletRequestParameterException.class)
    public ResponseEntity<ErrorResponse> handleMissingRequestParam(
            MissingServletRequestParameterException ex,
            HttpServletRequest request
    ) {
        return ResponseEntity.badRequest()
                .body(ErrorResponse.builder()
                        .status(400)
                        .error("Bad Request")
                        .message("Paramètre requis manquant : " + ex.getParameterName())
                        .path(request.getRequestURI())
                        .build());
    }

    /**
     * Gère MethodArgumentTypeMismatchException.
     * Lancée quand un @PathVariable ou @RequestParam a un type incorrect.
     * Ex: GET /users/abc alors que l'ID est un Long.
     */
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ErrorResponse> handleTypeMismatch(
            MethodArgumentTypeMismatchException ex,
            HttpServletRequest request
    ) {
        String message = String.format(
                "Le paramètre '%s' avec la valeur '%s' n'est pas du type attendu. Type requis : %s",
                ex.getName(),
                ex.getValue(),
                ex.getRequiredType() != null ? ex.getRequiredType().getSimpleName() : "inconnu"
        );

        return ResponseEntity.badRequest()
                .body(ErrorResponse.builder()
                        .status(400)
                        .error("Bad Request")
                        .message(message)
                        .path(request.getRequestURI())
                        .build());
    }

    // =========================================================
    //  EXCEPTIONS DE SÉCURITÉ
    // =========================================================

    /**
     * Gère BadCredentialsException : email/mot de passe incorrect.
     * Retourne 401 Unauthorized.
     *
     * Note : ne pas indiquer LEQUEL (email ou mot de passe) est incorrect
     * pour des raisons de sécurité (énumération d'utilisateurs).
     */
    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ErrorResponse> handleBadCredentials(
            BadCredentialsException ex,
            HttpServletRequest request
    ) {
        log.warn("Tentative de connexion échouée depuis : {}", request.getRemoteAddr());

        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body(ErrorResponse.builder()
                        .status(401)
                        .error("Unauthorized")
                        .message("Email ou mot de passe incorrect")
                        .path(request.getRequestURI())
                        .build());
    }

    /**
     * Gère DisabledException : compte utilisateur désactivé.
     * Retourne 401 Unauthorized.
     */
    @ExceptionHandler(DisabledException.class)
    public ResponseEntity<ErrorResponse> handleDisabledAccount(
            DisabledException ex,
            HttpServletRequest request
    ) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body(ErrorResponse.builder()
                        .status(401)
                        .error("Unauthorized")
                        .message("Ce compte a été désactivé. Contactez l'administrateur.")
                        .path(request.getRequestURI())
                        .build());
    }

    /**
     * Gère AccessDeniedException : utilisateur authentifié sans les droits nécessaires.
     * Retourne 403 Forbidden.
     *
     * Note : Spring Security lève cette exception pour les violations @PreAuthorize.
     * Elle est aussi gérée par CustomAccessDeniedHandler pour les requêtes non-Spring MVC,
     * mais ce handler la capture pour les méthodes annotées @PreAuthorize.
     */
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponse> handleAccessDenied(
            AccessDeniedException ex,
            HttpServletRequest request
    ) {
        log.warn("Accès refusé à {} pour l'utilisateur {}", request.getRequestURI(),
                // Récupère le nom de l'utilisateur connecté si disponible
                SecurityContextHolder.getContext().getAuthentication() != null
                        ? SecurityContextHolder.getContext().getAuthentication().getName()
                        : "anonyme");

        return ResponseEntity.status(HttpStatus.FORBIDDEN)
                .body(ErrorResponse.builder()
                        .status(403)
                        .error("Forbidden")
                        .message("Vous n'avez pas les droits pour accéder à cette ressource")
                        .path(request.getRequestURI())
                        .build());
    }

    // =========================================================
    //  EXCEPTION GÉNÉRIQUE (dernier recours)
    // =========================================================

    /**
     * Gère toutes les exceptions non capturées par les handlers spécifiques.
     * Retourne 500 Internal Server Error.
     *
     * IMPORTANT : ne jamais exposer les détails techniques de l'exception
     * dans la réponse en production (risque de sécurité).
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(
            Exception ex,
            HttpServletRequest request
    ) {
        // Log au niveau ERROR avec la stack trace complète
        log.error("Erreur interne inattendue pour la requête {} : {}",
                request.getRequestURI(), ex.getMessage(), ex);

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ErrorResponse.builder()
                        .status(500)
                        .error("Internal Server Error")
                        // Message générique en prod, pas les détails de l'exception
                        .message("Une erreur interne inattendue s'est produite. Veuillez réessayer plus tard.")
                        .path(request.getRequestURI())
                        .build());
    }
}
```

---

## 6. Logback — Configuration avancée

### 6.1 Niveaux de log

| Niveau | Usage | Exemples |
|--------|-------|---------|
| `TRACE` | Très détaillé, debugging fin | Entrée/sortie de chaque méthode |
| `DEBUG` | Informations de debugging | Valeur d'une variable, résultat d'une requête DB |
| `INFO` | Événements importants du cycle de vie | Démarrage, connexion d'un utilisateur, création d'une ressource |
| `WARN` | Situations anormales mais récupérables | Ressource non trouvée, tentative de connexion échouée |
| `ERROR` | Erreurs critiques | Exception non gérée, connexion DB perdue |

**Hiérarchie :** TRACE < DEBUG < INFO < WARN < ERROR

Si le niveau configuré est `INFO`, les messages DEBUG et TRACE ne seront pas affichés.

### 6.2 @Slf4j (Lombok)

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

@Service
@Slf4j // Génère : private static final Logger log = LoggerFactory.getLogger(MyService.class);
public class ProductService {

    public ProductResponse createProduct(ProductCreateRequest request) {
        log.debug("Création du produit avec les données : {}", request);

        Product product = productMapper.toEntity(request);
        product = productRepository.save(product);

        log.info("Produit créé avec succès - ID : {}, Nom : {}", product.getId(), product.getName());

        return productMapper.toDto(product);
    }

    public void deleteProduct(Long id) {
        if (!productRepository.existsById(id)) {
            log.warn("Tentative de suppression d'un produit inexistant - ID : {}", id);
            throw new ResourceNotFoundException("Produit non trouvé : " + id);
        }
        productRepository.deleteById(id);
        log.info("Produit supprimé - ID : {}", id);
    }

    // Avec paramètres (plus performant que la concaténation de String)
    // Le message n'est construit QUE si le niveau debug est activé
    public void processProducts() {
        log.debug("Début du traitement des produits");
        // ...
        log.debug("Produits traités : {} en {} ms", count, duration);
    }
}
```

### 6.3 Configuration logback-spring.xml

```xml
<!-- src/main/resources/logback-spring.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Propriétés réutilisables -->
    <property name="LOG_DIR" value="logs"/>
    <property name="APP_NAME" value="formation-api"/>

    <!-- ══════════════════════════════════════════════════════════════ -->
    <!-- APPENDERS                                                       -->
    <!-- ══════════════════════════════════════════════════════════════ -->

    <!--
        Appender Console : affiche les logs dans la console (stdout).
        PatternLayout : format du message de log.

        %d{HH:mm:ss.SSS} : heure
        %-5level          : niveau de log aligné sur 5 caractères
        %logger{36}       : nom du logger (classe) tronqué à 36 caractères
        %X{requestId}     : valeur MDC pour l'ID de requête
        %msg              : le message de log
        %n                : saut de ligne
    -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>
                %d{HH:mm:ss.SSS} %highlight(%-5level) %cyan(%logger{36}) [%X{requestId:-NO_ID}] - %msg%n
            </pattern>
        </encoder>
    </appender>

    <!--
        Appender Fichier : écrit les logs dans un fichier.
        Utile en dev pour consulter les logs sans être connecté à la console.
    -->
    <appender name="FILE" class="ch.qos.logback.core.FileAppender">
        <file>${LOG_DIR}/${APP_NAME}.log</file>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level %logger{50} [%X{requestId:-NO_ID}] - %msg%n</pattern>
        </encoder>
    </appender>

    <!--
        Appender RollingFile : comme FileAppender mais avec rotation automatique.
        Évite que le fichier de log grossisse indéfiniment.
        Configure pour :
        - Créer un nouveau fichier chaque jour
        - Compresser les anciens fichiers en .gz
        - Garder 30 jours d'historique
        - Maximum 100MB par fichier, 1GB total
    -->
    <appender name="ROLLING_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_DIR}/${APP_NAME}-current.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!-- Nom des fichiers archivés (un par jour, compressé en .gz) -->
            <fileNamePattern>${LOG_DIR}/archived/${APP_NAME}-%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <!-- Politique de taille : rotation si le fichier dépasse 50MB -->
            <timeBasedFileNamingAndTriggeringPolicy
                    class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <maxFileSize>50MB</maxFileSize>
            </timeBasedFileNamingAndTriggeringPolicy>
            <!-- Garder 30 jours d'historique -->
            <maxHistory>30</maxHistory>
            <!-- Taille totale maximale de tous les fichiers archivés -->
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{50} [%X{requestId}] - %msg%n</pattern>
        </encoder>
    </appender>

    <!--
        Appender asynchrone : améliore les performances en décalant l'écriture des logs.
        Le thread appelant n'est pas bloqué par l'I/O du logging.
    -->
    <appender name="ASYNC_ROLLING" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="ROLLING_FILE"/>
        <queueSize>512</queueSize>    <!-- Taille de la file d'attente -->
        <discardingThreshold>0</discardingThreshold> <!-- 0 = ne jamais jeter des logs -->
        <includeCallerData>false</includeCallerData>
    </appender>

    <!-- ══════════════════════════════════════════════════════════════ -->
    <!-- LOGGERS SPÉCIFIQUES                                             -->
    <!-- ══════════════════════════════════════════════════════════════ -->

    <!-- Notre application : niveau DEBUG en développement -->
    <logger name="com.formation" level="DEBUG" additivity="false">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="ASYNC_ROLLING"/>
    </logger>

    <!-- Spring Security : INFO en dev, WARN en prod -->
    <logger name="org.springframework.security" level="INFO" additivity="false">
        <appender-ref ref="CONSOLE"/>
    </logger>

    <!-- Hibernate SQL : afficher les requêtes SQL en dev uniquement -->
    <springProfile name="dev">
        <logger name="org.hibernate.SQL" level="DEBUG" additivity="false">
            <appender-ref ref="CONSOLE"/>
        </logger>
        <!-- Afficher les valeurs des paramètres des requêtes SQL -->
        <logger name="org.hibernate.type.descriptor.sql.BasicBinder" level="TRACE" additivity="false">
            <appender-ref ref="CONSOLE"/>
        </logger>
    </springProfile>

    <!-- ══════════════════════════════════════════════════════════════ -->
    <!-- ROOT LOGGER (tout le reste)                                    -->
    <!-- ══════════════════════════════════════════════════════════════ -->

    <!-- Profil développement : INFO sur la console -->
    <springProfile name="dev">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>

    <!-- Profil production : WARN uniquement dans les fichiers (pas de console) -->
    <springProfile name="prod">
        <root level="WARN">
            <appender-ref ref="ASYNC_ROLLING"/>
        </root>
    </springProfile>

    <!-- Par défaut (si aucun profil n'est actif) -->
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>

</configuration>
```

### 6.4 MDC (Mapped Diagnostic Context)

Le MDC permet d'ajouter des informations contextuelles (ex: ID de requête, email de l'utilisateur) à tous les logs d'une requête HTTP, sans les passer en paramètre partout.

```java
package com.formation.api.filter;

import jakarta.servlet.*;
import jakarta.servlet.http.HttpServletRequest;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.util.UUID;

/**
 * Filtre qui ajoute un ID unique à chaque requête HTTP dans le MDC.
 * Cet ID apparaîtra dans tous les logs de la requête grâce à %X{requestId} dans Logback.
 */
@Component
public class MdcLoggingFilter implements Filter {

    private static final String REQUEST_ID_KEY = "requestId";
    private static final String USER_EMAIL_KEY = "userEmail";

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest httpRequest = (HttpServletRequest) request;

        try {
            // Générer un UUID unique pour cette requête
            String requestId = UUID.randomUUID().toString().substring(0, 8);
            MDC.put(REQUEST_ID_KEY, requestId);

            // Optionnel : ajouter l'email de l'utilisateur connecté
            if (SecurityContextHolder.getContext().getAuthentication() != null
                    && SecurityContextHolder.getContext().getAuthentication().isAuthenticated()) {
                MDC.put(USER_EMAIL_KEY,
                        SecurityContextHolder.getContext().getAuthentication().getName());
            }

            chain.doFilter(request, response);

        } finally {
            // CRUCIAL : toujours nettoyer le MDC après la requête
            // pour éviter les fuites entre requêtes (threads recyclés)
            MDC.remove(REQUEST_ID_KEY);
            MDC.remove(USER_EMAIL_KEY);
        }
    }
}
```

Avec ce filtre, tous les logs d'une requête contiendront le même `requestId` :

```
10:30:15.123 INFO  c.f.api.service.UserService [a3f2b1c4] - Création utilisateur : alice@example.com
10:30:15.245 DEBUG c.f.api.repository.UserRepository [a3f2b1c4] - INSERT INTO users ...
10:30:15.312 INFO  c.f.api.service.JwtService [a3f2b1c4] - Token généré pour alice@example.com
```

---

## 7. Résumé des bonnes pratiques

### Checklist API REST

- Les URIs utilisent des noms au pluriel en minuscules.
- Les codes de statut HTTP sont correctement utilisés (201 pour création, 204 pour suppression, etc.).
- Les erreurs retournent un JSON structuré avec un format cohérent.
- Tous les endpoints sont documentés avec OpenAPI/Swagger.
- Tous les DTOs d'entrée sont validés avec Jakarta Validation.
- Les entités JPA ne sont jamais exposées directement dans les réponses.
- MapStruct est utilisé pour tous les mappings entité↔DTO.
- Un GlobalExceptionHandler centralise la gestion des erreurs.
- Le logging est configuré avec Logback et les niveaux appropriés.
- Le MDC est utilisé pour tracer les requêtes dans les logs.

---

*Ce cours couvre les fondations d'une API REST professionnelle. La prochaine étape est le projet pratique du module.*
