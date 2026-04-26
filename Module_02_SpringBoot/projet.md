# Module 02 — Projet : API REST Gestion d'une Librairie

> **Objectif** : Construire une API REST complète pour gérer une librairie en appliquant tous les concepts du cours.  
> **Durée estimée** : 1 journée  
> **Technologies** : Spring Boot 3.2, Spring Data JPA, Lombok, MapStruct, PostgreSQL/H2, Validation

---

## Table des matières

1. [Présentation du projet](#1-présentation-du-projet)
2. [Structure du projet](#2-structure-du-projet)
3. [Configuration Maven (pom.xml)](#3-configuration-maven-pomxml)
4. [Configuration application.yml](#4-configuration-applicationyml)
5. [Entités JPA](#5-entités-jpa)
6. [Repositories](#6-repositories)
7. [DTOs](#7-dtos)
8. [Mappers MapStruct](#8-mappers-mapstruct)
9. [Services](#9-services)
10. [Contrôleurs REST](#10-contrôleurs-rest)
11. [Gestion des exceptions](#11-gestion-des-exceptions)
12. [Tests](#12-tests)
13. [Collection Postman / Curl](#13-collection-postman--curl)

---

## 1. Présentation du projet

### Contexte fonctionnel

Vous développez l'API backend d'une librairie en ligne. L'API doit permettre de gérer :

- **Les livres (Book)** : titre, ISBN, prix, description, date de publication, stock
- **Les auteurs (Author)** : nom, prénom, biographie, nationalité
- **Les catégories (Category)** : nom, description

### Relations entre entités

```
Category (1) ←──────── (N) Book (N) ────────→ (N) Author
                                                    
Un livre appartient à    Un livre peut avoir
une seule catégorie      plusieurs auteurs
(ManyToOne)              (ManyToMany)
```

### Endpoints API à implémenter

| Méthode | URL | Description |
|---------|-----|-------------|
| GET | /api/v1/books | Liste paginée des livres |
| GET | /api/v1/books/{id} | Détail d'un livre |
| GET | /api/v1/books/isbn/{isbn} | Recherche par ISBN |
| GET | /api/v1/books/search?title= | Recherche par titre |
| POST | /api/v1/books | Créer un livre |
| PUT | /api/v1/books/{id} | Modifier un livre |
| DELETE | /api/v1/books/{id} | Supprimer un livre |
| GET | /api/v1/authors | Liste des auteurs |
| GET | /api/v1/authors/{id} | Détail d'un auteur |
| GET | /api/v1/authors/{id}/books | Livres d'un auteur |
| POST | /api/v1/authors | Créer un auteur |
| PUT | /api/v1/authors/{id} | Modifier un auteur |
| DELETE | /api/v1/authors/{id} | Supprimer un auteur |
| GET | /api/v1/categories | Liste des catégories |
| POST | /api/v1/categories | Créer une catégorie |
| PUT | /api/v1/categories/{id} | Modifier une catégorie |
| DELETE | /api/v1/categories/{id} | Supprimer une catégorie |

---

## 2. Structure du projet

```
library-api/
├── src/main/java/com/allianz/library/
│   ├── LibraryApiApplication.java
│   ├── config/
│   │   └── OpenApiConfig.java
│   ├── controller/
│   │   ├── BookController.java
│   │   ├── AuthorController.java
│   │   └── CategoryController.java
│   ├── service/
│   │   ├── BookService.java
│   │   ├── AuthorService.java
│   │   ├── CategoryService.java
│   │   └── impl/
│   │       ├── BookServiceImpl.java
│   │       ├── AuthorServiceImpl.java
│   │       └── CategoryServiceImpl.java
│   ├── repository/
│   │   ├── BookRepository.java
│   │   ├── AuthorRepository.java
│   │   └── CategoryRepository.java
│   ├── entity/
│   │   ├── BookEntity.java
│   │   ├── AuthorEntity.java
│   │   └── CategoryEntity.java
│   ├── dto/
│   │   ├── book/
│   │   │   ├── BookRequestDTO.java
│   │   │   └── BookResponseDTO.java
│   │   ├── author/
│   │   │   ├── AuthorRequestDTO.java
│   │   │   └── AuthorResponseDTO.java
│   │   └── category/
│   │       ├── CategoryRequestDTO.java
│   │       └── CategoryResponseDTO.java
│   ├── mapper/
│   │   ├── BookMapper.java
│   │   ├── AuthorMapper.java
│   │   └── CategoryMapper.java
│   └── exception/
│       ├── ResourceNotFoundException.java
│       ├── IsbnAlreadyExistsException.java
│       └── GlobalExceptionHandler.java
└── src/main/resources/
    ├── application.yml
    └── application-dev.yml
```

---

## 3. Configuration Maven (pom.xml)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
        <relativePath/>
    </parent>

    <groupId>com.allianz</groupId>
    <artifactId>library-api</artifactId>
    <version>1.0.0</version>
    <name>library-api</name>
    <description>API de gestion d'une librairie</description>

    <properties>
        <java.version>17</java.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
        <lombok.version>1.18.30</lombok.version>
    </properties>

    <dependencies>
        <!-- Spring Web : REST API + Tomcat embarqué -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Data JPA : Hibernate + Spring Data -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- Validation : @NotBlank, @Email, @Size... -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <!-- Actuator : health, info, metrics -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!-- PostgreSQL : driver BDD en production -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- H2 : base en mémoire pour le développement -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Lombok : code boilerplate -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- MapStruct : mapping automatique Entity <-> DTO -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${mapstruct.version}</version>
        </dependency>

        <!-- SpringDoc : documentation Swagger -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.3.0</version>
        </dependency>

        <!-- Tests -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                            <version>${lombok.version}</version>
                        </path>
                        <path>
                            <groupId>org.mapstruct</groupId>
                            <artifactId>mapstruct-processor</artifactId>
                            <version>${mapstruct.version}</version>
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
</project>
```

---

## 4. Configuration application.yml

```yaml
# application.yml (profil par défaut = dev via configuration ci-dessous)
spring:
  application:
    name: library-api
  profiles:
    active: dev

server:
  port: 8080

springdoc:
  api-docs:
    path: /api-docs
  swagger-ui:
    path: /swagger-ui.html

management:
  endpoints:
    web:
      exposure:
        include: health,info
```

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:h2:mem:librarydb;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password:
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

logging:
  level:
    com.allianz.library: DEBUG
    org.hibernate.SQL: DEBUG
```

---

## 5. Entités JPA

### 5.1 `CategoryEntity.java`

```java
package com.allianz.library.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

/**
 * Entité représentant une catégorie de livres.
 * Relation : Une catégorie contient plusieurs livres (OneToMany).
 */
@Entity
@Table(
    name = "categories",
    uniqueConstraints = @UniqueConstraint(name = "uk_category_name", columnNames = "name")
)
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = "books")
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class CategoryEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    // @Column : précise le nom de la colonne, qu'elle est non-nullable, avec une longueur max
    @Column(name = "name", nullable = false, length = 100, unique = true)
    private String name;

    // nullable = true par défaut, length = 255 par défaut pour String
    @Column(name = "description", columnDefinition = "TEXT")
    private String description;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    // Une catégorie possède plusieurs livres
    // mappedBy = "category" : le côté possédant (owning side) est BookEntity.category
    // cascade = ALL : toutes les opérations se propagent aux livres
    // orphanRemoval = false : on ne supprime pas les livres si la catégorie est supprimée
    @OneToMany(mappedBy = "category", fetch = FetchType.LAZY)
    @Builder.Default
    private List<BookEntity> books = new ArrayList<>();
}
```

### 5.2 `AuthorEntity.java`

```java
package com.allianz.library.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.Set;

/**
 * Entité représentant un auteur.
 * Relation ManyToMany avec BookEntity (côté inverse - mappedBy).
 */
@Entity
@Table(name = "authors")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = "books")
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class AuthorEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    @Column(name = "first_name", nullable = false, length = 100)
    private String firstName;

    @Column(name = "last_name", nullable = false, length = 100)
    private String lastName;

    @Column(name = "biography", columnDefinition = "TEXT")
    private String biography;

    @Column(name = "nationality", length = 100)
    private String nationality;

    @Column(name = "birth_date")
    private LocalDate birthDate;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    // Côté INVERSE de la relation ManyToMany.
    // mappedBy = "authors" désigne le champ dans BookEntity qui est le owning side.
    // Modifications faites ici ne seront PAS persistées (car côté inverse).
    @ManyToMany(mappedBy = "authors", fetch = FetchType.LAZY)
    @Builder.Default
    private Set<BookEntity> books = new HashSet<>();
}
```

### 5.3 `BookEntity.java`

```java
package com.allianz.library.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.Set;

/**
 * Entité principale représentant un livre.
 *
 * Relations :
 *  - ManyToOne vers CategoryEntity (plusieurs livres dans une catégorie)
 *  - ManyToMany vers AuthorEntity (plusieurs auteurs pour un livre)
 */
@Entity
@Table(
    name = "books",
    uniqueConstraints = @UniqueConstraint(name = "uk_book_isbn", columnNames = "isbn"),
    indexes = {
        @Index(name = "idx_book_category", columnList = "category_id"),
        @Index(name = "idx_book_title", columnList = "title")
    }
)
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = {"category", "authors"})
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class BookEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    @Column(name = "title", nullable = false, length = 500)
    private String title;

    // ISBN : identifiant unique du livre (13 chiffres)
    @Column(name = "isbn", nullable = false, unique = true, length = 20)
    private String isbn;

    @Column(name = "description", columnDefinition = "TEXT")
    private String description;

    // precision = chiffres significatifs totaux, scale = chiffres après la virgule
    @Column(name = "price", nullable = false, precision = 10, scale = 2)
    private BigDecimal price;

    @Column(name = "stock_quantity", nullable = false)
    private Integer stockQuantity = 0;

    @Column(name = "publication_date")
    private LocalDate publicationDate;

    @Column(name = "language", length = 50)
    private String language = "Français";

    @Column(name = "page_count")
    private Integer pageCount;

    // Stocke la valeur de l'enum en String ("AVAILABLE", "OUT_OF_STOCK", "DISCONTINUED")
    // Alternative à EnumType.ORDINAL (qui stockerait 0, 1, 2 — fragile si on réordonne)
    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 30)
    private BookStatus status = BookStatus.AVAILABLE;

    // ── Relation ManyToOne vers Category ──────────────────────────────────────
    // FetchType.LAZY : le département N'EST PAS chargé automatiquement
    // Il est chargé uniquement quand on appelle book.getCategory()
    // TOUJOURS utiliser LAZY pour les @ManyToOne pour éviter les surprises de performance
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(
        name = "category_id",                          // Nom de la colonne FK dans la table books
        referencedColumnName = "id",                   // Colonne référencée dans categories
        foreignKey = @ForeignKey(name = "fk_book_category")
    )
    private CategoryEntity category;

    // ── Relation ManyToMany vers Author ───────────────────────────────────────
    // BookEntity est le OWNING SIDE car il définit @JoinTable
    // La table de jointure s'appelle "book_authors"
    @ManyToMany(
        cascade = {CascadeType.PERSIST, CascadeType.MERGE},
        fetch = FetchType.LAZY
    )
    @JoinTable(
        name = "book_authors",                         // Nom de la table de jointure
        joinColumns = @JoinColumn(
            name = "book_id",                          // FK vers books dans la table de jointure
            foreignKey = @ForeignKey(name = "fk_bookauthor_book")
        ),
        inverseJoinColumns = @JoinColumn(
            name = "author_id",                        // FK vers authors dans la table de jointure
            foreignKey = @ForeignKey(name = "fk_bookauthor_author")
        )
    )
    @Builder.Default
    private Set<AuthorEntity> authors = new HashSet<>();

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    // ── Méthodes utilitaires pour la relation ManyToMany ──────────────────────
    // Toujours gérer les deux côtés de la relation bidirectionnelle

    public void addAuthor(AuthorEntity author) {
        this.authors.add(author);
        author.getBooks().add(this);
    }

    public void removeAuthor(AuthorEntity author) {
        this.authors.remove(author);
        author.getBooks().remove(this);
    }

    public enum BookStatus {
        AVAILABLE,       // Disponible en stock
        OUT_OF_STOCK,    // Épuisé temporairement
        DISCONTINUED     // Plus commercialisé
    }
}
```

---

## 6. Repositories

### 6.1 `CategoryRepository.java`

```java
package com.allianz.library.repository;

import com.allianz.library.entity.CategoryEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface CategoryRepository extends JpaRepository<CategoryEntity, Long> {

    // Spring Data génère : SELECT * FROM categories WHERE name = ?
    Optional<CategoryEntity> findByNameIgnoreCase(String name);

    // Spring Data génère : SELECT COUNT(*) > 0 FROM categories WHERE name = ?
    boolean existsByNameIgnoreCase(String name);
}
```

### 6.2 `AuthorRepository.java`

```java
package com.allianz.library.repository;

import com.allianz.library.entity.AuthorEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface AuthorRepository extends JpaRepository<AuthorEntity, Long> {

    // Recherche par nom ou prénom (insensible à la casse)
    List<AuthorEntity> findByLastNameContainingIgnoreCaseOrFirstNameContainingIgnoreCase(
        String lastName, String firstName);

    // Recherche paginée
    Page<AuthorEntity> findByNationality(String nationality, Pageable pageable);

    // JPQL avec JOIN FETCH pour éviter le problème N+1
    // (Charge les auteurs et leurs livres en une seule requête SQL)
    @Query("SELECT DISTINCT a FROM AuthorEntity a LEFT JOIN FETCH a.books WHERE a.id = :id")
    java.util.Optional<AuthorEntity> findByIdWithBooks(@Param("id") Long id);
}
```

### 6.3 `BookRepository.java`

```java
package com.allianz.library.repository;

import com.allianz.library.entity.BookEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@Repository
public interface BookRepository extends JpaRepository<BookEntity, Long> {

    Optional<BookEntity> findByIsbn(String isbn);

    boolean existsByIsbn(String isbn);

    // Recherche paginée par titre (LIKE %title%)
    Page<BookEntity> findByTitleContainingIgnoreCase(String title, Pageable pageable);

    // Recherche par catégorie
    Page<BookEntity> findByCategoryId(Long categoryId, Pageable pageable);

    // Recherche par plage de prix
    List<BookEntity> findByPriceBetweenOrderByPriceAsc(BigDecimal min, BigDecimal max);

    // Livres disponibles avec stock > 0
    @Query("SELECT b FROM BookEntity b WHERE b.status = 'AVAILABLE' AND b.stockQuantity > 0")
    Page<BookEntity> findAvailableBooks(Pageable pageable);

    // Livres d'un auteur spécifique (JPQL avec JOIN)
    @Query("SELECT b FROM BookEntity b JOIN b.authors a WHERE a.id = :authorId")
    List<BookEntity> findByAuthorId(@Param("authorId") Long authorId);

    // Mise à jour du stock avec @Modifying + @Transactional
    @Modifying
    @Transactional
    @Query("UPDATE BookEntity b SET b.stockQuantity = b.stockQuantity + :quantity WHERE b.id = :id")
    int addStock(@Param("id") Long bookId, @Param("quantity") int quantity);

    // Requête SQL native pour les statistiques
    @Query(value = """
        SELECT c.name as categoryName, COUNT(b.id) as bookCount, AVG(b.price) as avgPrice
        FROM books b
        JOIN categories c ON b.category_id = c.id
        GROUP BY c.name
        ORDER BY bookCount DESC
        """, nativeQuery = true)
    List<Object[]> getStatsByCategory();
}
```

---

## 7. DTOs

### 7.1 DTOs pour Category

```java
package com.allianz.library.dto.category;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.*;

// DTO de création/mise à jour
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class CategoryRequestDTO {

    @NotBlank(message = "Le nom de la catégorie est obligatoire")
    @Size(min = 2, max = 100, message = "Le nom doit avoir entre 2 et 100 caractères")
    private String name;

    @Size(max = 2000, message = "La description ne peut pas dépasser 2000 caractères")
    private String description;
}
```

```java
package com.allianz.library.dto.category;

import lombok.*;
import java.time.LocalDateTime;

// DTO de réponse
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class CategoryResponseDTO {
    private Long id;
    private String name;
    private String description;
    private int bookCount; // Nombre de livres dans la catégorie
    private LocalDateTime createdAt;
}
```

### 7.2 DTOs pour Author

```java
package com.allianz.library.dto.author;

import jakarta.validation.constraints.*;
import lombok.*;
import java.time.LocalDate;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AuthorRequestDTO {

    @NotBlank(message = "Le prénom est obligatoire")
    @Size(min = 2, max = 100)
    private String firstName;

    @NotBlank(message = "Le nom est obligatoire")
    @Size(min = 2, max = 100)
    private String lastName;

    @Size(max = 5000, message = "La biographie ne peut pas dépasser 5000 caractères")
    private String biography;

    @Size(max = 100)
    private String nationality;

    @Past(message = "La date de naissance doit être dans le passé")
    private LocalDate birthDate;
}
```

```java
package com.allianz.library.dto.author;

import lombok.*;
import java.time.LocalDate;
import java.time.LocalDateTime;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AuthorResponseDTO {
    private Long id;
    private String firstName;
    private String lastName;
    private String fullName;      // firstName + " " + lastName
    private String biography;
    private String nationality;
    private LocalDate birthDate;
    private int bookCount;
    private LocalDateTime createdAt;
}
```

### 7.3 DTOs pour Book

```java
package com.allianz.library.dto.book;

import jakarta.validation.constraints.*;
import lombok.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Set;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class BookRequestDTO {

    @NotBlank(message = "Le titre est obligatoire")
    @Size(min = 1, max = 500)
    private String title;

    @NotBlank(message = "L'ISBN est obligatoire")
    @Pattern(
        regexp = "^(?:ISBN(?:-1[03])?:? )?(?=[0-9X]{10}$|(?=(?:[0-9]+[- ]){3})[- 0-9X]{13}$|97[89][0-9]{10}$|(?=(?:[0-9]+[- ]){4})[- 0-9]{17}$)(?:97[89][- ]?)?[0-9]{1,5}[- ]?[0-9]+[- ]?[0-9]+[- ]?[0-9X]$",
        message = "Format ISBN invalide"
    )
    private String isbn;

    @Size(max = 10000)
    private String description;

    @NotNull(message = "Le prix est obligatoire")
    @DecimalMin(value = "0.01", message = "Le prix doit être positif")
    @DecimalMax(value = "9999.99")
    private BigDecimal price;

    @Min(value = 0, message = "Le stock ne peut pas être négatif")
    private Integer stockQuantity = 0;

    @PastOrPresent(message = "La date de publication ne peut pas être dans le futur")
    private LocalDate publicationDate;

    @Size(max = 50)
    private String language;

    @Min(1)
    private Integer pageCount;

    // ID de la catégorie (résolution dans le service)
    private Long categoryId;

    // IDs des auteurs (résolution dans le service)
    @NotEmpty(message = "Au moins un auteur est obligatoire")
    private Set<Long> authorIds;
}
```

```java
package com.allianz.library.dto.book;

import lombok.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class BookResponseDTO {
    private Long id;
    private String title;
    private String isbn;
    private String description;
    private BigDecimal price;
    private Integer stockQuantity;
    private LocalDate publicationDate;
    private String language;
    private Integer pageCount;
    private String status;
    private String categoryName;    // Champ dénormalisé depuis CategoryEntity
    private Long categoryId;
    private List<AuthorSummaryDTO> authors; // Résumé des auteurs (pas les livres de l'auteur)
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class AuthorSummaryDTO {
        private Long id;
        private String firstName;
        private String lastName;
    }
}
```

---

## 8. Mappers MapStruct

### 8.1 `CategoryMapper.java`

```java
package com.allianz.library.mapper;

import com.allianz.library.dto.category.CategoryRequestDTO;
import com.allianz.library.dto.category.CategoryResponseDTO;
import com.allianz.library.entity.CategoryEntity;
import org.mapstruct.*;

import java.util.List;

@Mapper(componentModel = "spring")
public interface CategoryMapper {

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "books", ignore = true)
    CategoryEntity toEntity(CategoryRequestDTO dto);

    // Expression MapStruct pour calculer le nombre de livres
    @Mapping(target = "bookCount", expression = "java(entity.getBooks() != null ? entity.getBooks().size() : 0)")
    CategoryResponseDTO toResponseDTO(CategoryEntity entity);

    List<CategoryResponseDTO> toResponseDTOList(List<CategoryEntity> entities);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "books", ignore = true)
    void updateEntityFromDTO(CategoryRequestDTO dto, @MappingTarget CategoryEntity entity);
}
```

### 8.2 `AuthorMapper.java`

```java
package com.allianz.library.mapper;

import com.allianz.library.dto.author.AuthorRequestDTO;
import com.allianz.library.dto.author.AuthorResponseDTO;
import com.allianz.library.entity.AuthorEntity;
import org.mapstruct.*;

import java.util.List;

@Mapper(componentModel = "spring")
public interface AuthorMapper {

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "books", ignore = true)
    AuthorEntity toEntity(AuthorRequestDTO dto);

    @Mapping(target = "fullName", expression = "java(entity.getFirstName() + \" \" + entity.getLastName())")
    @Mapping(target = "bookCount", expression = "java(entity.getBooks() != null ? entity.getBooks().size() : 0)")
    AuthorResponseDTO toResponseDTO(AuthorEntity entity);

    List<AuthorResponseDTO> toResponseDTOList(List<AuthorEntity> entities);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "books", ignore = true)
    void updateEntityFromDTO(AuthorRequestDTO dto, @MappingTarget AuthorEntity entity);
}
```

### 8.3 `BookMapper.java`

```java
package com.allianz.library.mapper;

import com.allianz.library.dto.book.BookRequestDTO;
import com.allianz.library.dto.book.BookResponseDTO;
import com.allianz.library.entity.AuthorEntity;
import com.allianz.library.entity.BookEntity;
import org.mapstruct.*;

import java.util.List;
import java.util.Set;

@Mapper(componentModel = "spring")
public interface BookMapper {

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "category", ignore = true)   // Résolu dans le service
    @Mapping(target = "authors", ignore = true)    // Résolu dans le service
    @Mapping(target = "status", constant = "AVAILABLE")
    BookEntity toEntity(BookRequestDTO dto);

    @Mapping(source = "category.name", target = "categoryName")
    @Mapping(source = "category.id", target = "categoryId")
    @Mapping(source = "status", target = "status", qualifiedByName = "enumToString")
    @Mapping(source = "authors", target = "authors")
    BookResponseDTO toResponseDTO(BookEntity entity);

    List<BookResponseDTO> toResponseDTOList(List<BookEntity> entities);

    // Mapping AuthorEntity → AuthorSummaryDTO (classe interne)
    @Mapping(source = "id", target = "id")
    @Mapping(source = "firstName", target = "firstName")
    @Mapping(source = "lastName", target = "lastName")
    BookResponseDTO.AuthorSummaryDTO toAuthorSummaryDTO(AuthorEntity author);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    @Mapping(target = "updatedAt", ignore = true)
    @Mapping(target = "category", ignore = true)
    @Mapping(target = "authors", ignore = true)
    @Mapping(target = "status", ignore = true)
    void updateEntityFromDTO(BookRequestDTO dto, @MappingTarget BookEntity entity);

    @Named("enumToString")
    default String enumToString(BookEntity.BookStatus status) {
        return status != null ? status.name() : null;
    }
}
```

---

## 9. Services

### 9.1 `BookService.java` et `BookServiceImpl.java`

```java
package com.allianz.library.service;

import com.allianz.library.dto.book.BookRequestDTO;
import com.allianz.library.dto.book.BookResponseDTO;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface BookService {
    BookResponseDTO create(BookRequestDTO dto);
    BookResponseDTO findById(Long id);
    BookResponseDTO findByIsbn(String isbn);
    Page<BookResponseDTO> findAll(Pageable pageable);
    Page<BookResponseDTO> searchByTitle(String title, Pageable pageable);
    BookResponseDTO update(Long id, BookRequestDTO dto);
    void delete(Long id);
    BookResponseDTO addStock(Long id, int quantity);
}
```

```java
package com.allianz.library.service.impl;

import com.allianz.library.dto.book.BookRequestDTO;
import com.allianz.library.dto.book.BookResponseDTO;
import com.allianz.library.entity.AuthorEntity;
import com.allianz.library.entity.BookEntity;
import com.allianz.library.entity.CategoryEntity;
import com.allianz.library.exception.IsbnAlreadyExistsException;
import com.allianz.library.exception.ResourceNotFoundException;
import com.allianz.library.mapper.BookMapper;
import com.allianz.library.repository.AuthorRepository;
import com.allianz.library.repository.BookRepository;
import com.allianz.library.repository.CategoryRepository;
import com.allianz.library.service.BookService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Set;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional(readOnly = true) // Par défaut : toutes les méthodes en lecture seule
public class BookServiceImpl implements BookService {

    private final BookRepository bookRepository;
    private final AuthorRepository authorRepository;
    private final CategoryRepository categoryRepository;
    private final BookMapper bookMapper;

    @Override
    @Transactional // Surcharge : écriture autorisée
    public BookResponseDTO create(BookRequestDTO dto) {
        log.debug("Création du livre avec isbn={}", dto.getIsbn());

        // Vérification ISBN unique
        if (bookRepository.existsByIsbn(dto.getIsbn())) {
            throw new IsbnAlreadyExistsException("ISBN déjà existant : " + dto.getIsbn());
        }

        // Conversion DTO → Entity (sans les associations)
        BookEntity book = bookMapper.toEntity(dto);

        // Résolution de la catégorie
        if (dto.getCategoryId() != null) {
            CategoryEntity category = categoryRepository.findById(dto.getCategoryId())
                .orElseThrow(() -> new ResourceNotFoundException("Catégorie", dto.getCategoryId()));
            book.setCategory(category);
        }

        // Résolution des auteurs (plusieurs)
        if (dto.getAuthorIds() != null && !dto.getAuthorIds().isEmpty()) {
            Set<AuthorEntity> authors = dto.getAuthorIds().stream()
                .map(authorId -> authorRepository.findById(authorId)
                    .orElseThrow(() -> new ResourceNotFoundException("Auteur", authorId)))
                .collect(Collectors.toSet());
            book.setAuthors(authors);
        }

        BookEntity saved = bookRepository.save(book);
        log.info("Livre créé : id={}, isbn={}, titre={}", saved.getId(), saved.getIsbn(), saved.getTitle());
        return bookMapper.toResponseDTO(saved);
    }

    @Override
    public BookResponseDTO findById(Long id) {
        BookEntity book = bookRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Livre", id));
        return bookMapper.toResponseDTO(book);
    }

    @Override
    public BookResponseDTO findByIsbn(String isbn) {
        BookEntity book = bookRepository.findByIsbn(isbn)
            .orElseThrow(() -> new ResourceNotFoundException("Livre avec ISBN " + isbn));
        return bookMapper.toResponseDTO(book);
    }

    @Override
    public Page<BookResponseDTO> findAll(Pageable pageable) {
        return bookRepository.findAll(pageable).map(bookMapper::toResponseDTO);
    }

    @Override
    public Page<BookResponseDTO> searchByTitle(String title, Pageable pageable) {
        return bookRepository.findByTitleContainingIgnoreCase(title, pageable)
            .map(bookMapper::toResponseDTO);
    }

    @Override
    @Transactional
    public BookResponseDTO update(Long id, BookRequestDTO dto) {
        log.debug("Mise à jour du livre id={}", id);

        BookEntity book = bookRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Livre", id));

        // Vérification ISBN unique (si changé)
        if (!book.getIsbn().equals(dto.getIsbn()) && bookRepository.existsByIsbn(dto.getIsbn())) {
            throw new IsbnAlreadyExistsException("ISBN déjà utilisé : " + dto.getIsbn());
        }

        // Mise à jour des champs simples via MapStruct
        bookMapper.updateEntityFromDTO(dto, book);

        // Mise à jour de la catégorie
        if (dto.getCategoryId() != null) {
            CategoryEntity category = categoryRepository.findById(dto.getCategoryId())
                .orElseThrow(() -> new ResourceNotFoundException("Catégorie", dto.getCategoryId()));
            book.setCategory(category);
        }

        // Remplacement complet des auteurs
        if (dto.getAuthorIds() != null) {
            // Supprimer les anciens auteurs
            book.getAuthors().forEach(author -> author.getBooks().remove(book));
            book.getAuthors().clear();

            // Ajouter les nouveaux
            dto.getAuthorIds().forEach(authorId -> {
                AuthorEntity author = authorRepository.findById(authorId)
                    .orElseThrow(() -> new ResourceNotFoundException("Auteur", authorId));
                book.addAuthor(author);
            });
        }

        log.info("Livre mis à jour : id={}", id);
        return bookMapper.toResponseDTO(book);
    }

    @Override
    @Transactional
    public void delete(Long id) {
        if (!bookRepository.existsById(id)) {
            throw new ResourceNotFoundException("Livre", id);
        }
        bookRepository.deleteById(id);
        log.info("Livre supprimé : id={}", id);
    }

    @Override
    @Transactional
    public BookResponseDTO addStock(Long id, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("La quantité doit être positive");
        }
        int updated = bookRepository.addStock(id, quantity);
        if (updated == 0) {
            throw new ResourceNotFoundException("Livre", id);
        }
        return findById(id);
    }
}
```

---

## 10. Contrôleurs REST

### 10.1 `BookController.java`

```java
package com.allianz.library.controller;

import com.allianz.library.dto.book.BookRequestDTO;
import com.allianz.library.dto.book.BookResponseDTO;
import com.allianz.library.service.BookService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Min;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/books")
@RequiredArgsConstructor
@Slf4j
@Tag(name = "Books", description = "Gestion du catalogue de livres")
public class BookController {

    private final BookService bookService;

    @Operation(summary = "Lister tous les livres avec pagination")
    @GetMapping
    public ResponseEntity<Page<BookResponseDTO>> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size,
            @RequestParam(defaultValue = "title") String sortBy,
            @RequestParam(defaultValue = "asc") String direction) {

        Sort sort = Sort.by(direction.equalsIgnoreCase("desc")
            ? Sort.Direction.DESC : Sort.Direction.ASC, sortBy);

        return ResponseEntity.ok(bookService.findAll(PageRequest.of(page, size, sort)));
    }

    @Operation(summary = "Rechercher des livres par titre")
    @GetMapping("/search")
    public ResponseEntity<Page<BookResponseDTO>> search(
            @RequestParam String title,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        return ResponseEntity.ok(bookService.searchByTitle(title, PageRequest.of(page, size)));
    }

    @Operation(summary = "Récupérer un livre par son ID")
    @GetMapping("/{id}")
    public ResponseEntity<BookResponseDTO> getById(@PathVariable Long id) {
        return ResponseEntity.ok(bookService.findById(id));
    }

    @Operation(summary = "Récupérer un livre par son ISBN")
    @GetMapping("/isbn/{isbn}")
    public ResponseEntity<BookResponseDTO> getByIsbn(@PathVariable String isbn) {
        return ResponseEntity.ok(bookService.findByIsbn(isbn));
    }

    @Operation(summary = "Créer un nouveau livre")
    @PostMapping
    public ResponseEntity<BookResponseDTO> create(@Valid @RequestBody BookRequestDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(bookService.create(dto));
    }

    @Operation(summary = "Mettre à jour un livre")
    @PutMapping("/{id}")
    public ResponseEntity<BookResponseDTO> update(
            @PathVariable Long id,
            @Valid @RequestBody BookRequestDTO dto) {
        return ResponseEntity.ok(bookService.update(id, dto));
    }

    @Operation(summary = "Supprimer un livre")
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        bookService.delete(id);
        return ResponseEntity.noContent().build();
    }

    @Operation(summary = "Ajouter du stock")
    @PatchMapping("/{id}/stock")
    public ResponseEntity<BookResponseDTO> addStock(
            @PathVariable Long id,
            @RequestParam @Min(1) int quantity) {
        return ResponseEntity.ok(bookService.addStock(id, quantity));
    }
}
```

### 10.2 `CategoryController.java`

```java
package com.allianz.library.controller;

import com.allianz.library.dto.category.CategoryRequestDTO;
import com.allianz.library.dto.category.CategoryResponseDTO;
import com.allianz.library.service.CategoryService;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/v1/categories")
@RequiredArgsConstructor
@Tag(name = "Categories", description = "Gestion des catégories de livres")
public class CategoryController {

    private final CategoryService categoryService;

    @GetMapping
    public ResponseEntity<List<CategoryResponseDTO>> getAll() {
        return ResponseEntity.ok(categoryService.findAll());
    }

    @GetMapping("/{id}")
    public ResponseEntity<CategoryResponseDTO> getById(@PathVariable Long id) {
        return ResponseEntity.ok(categoryService.findById(id));
    }

    @PostMapping
    public ResponseEntity<CategoryResponseDTO> create(@Valid @RequestBody CategoryRequestDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(categoryService.create(dto));
    }

    @PutMapping("/{id}")
    public ResponseEntity<CategoryResponseDTO> update(
            @PathVariable Long id,
            @Valid @RequestBody CategoryRequestDTO dto) {
        return ResponseEntity.ok(categoryService.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        categoryService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 10.3 `AuthorController.java`

```java
package com.allianz.library.controller;

import com.allianz.library.dto.author.AuthorRequestDTO;
import com.allianz.library.dto.author.AuthorResponseDTO;
import com.allianz.library.dto.book.BookResponseDTO;
import com.allianz.library.service.AuthorService;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/v1/authors")
@RequiredArgsConstructor
@Tag(name = "Authors", description = "Gestion des auteurs")
public class AuthorController {

    private final AuthorService authorService;

    @GetMapping
    public ResponseEntity<Page<AuthorResponseDTO>> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        return ResponseEntity.ok(authorService.findAll(PageRequest.of(page, size)));
    }

    @GetMapping("/{id}")
    public ResponseEntity<AuthorResponseDTO> getById(@PathVariable Long id) {
        return ResponseEntity.ok(authorService.findById(id));
    }

    @GetMapping("/{id}/books")
    public ResponseEntity<List<BookResponseDTO>> getBooksByAuthor(@PathVariable Long id) {
        return ResponseEntity.ok(authorService.findBooksByAuthorId(id));
    }

    @PostMapping
    public ResponseEntity<AuthorResponseDTO> create(@Valid @RequestBody AuthorRequestDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(authorService.create(dto));
    }

    @PutMapping("/{id}")
    public ResponseEntity<AuthorResponseDTO> update(
            @PathVariable Long id,
            @Valid @RequestBody AuthorRequestDTO dto) {
        return ResponseEntity.ok(authorService.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        authorService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## 11. Gestion des exceptions

### 11.1 Exceptions custom

```java
package com.allianz.library.exception;

// Exception générique pour les ressources non trouvées
public class ResourceNotFoundException extends RuntimeException {

    public ResourceNotFoundException(String resourceName, Long id) {
        super(String.format("%s introuvable avec l'id : %d", resourceName, id));
    }

    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

```java
package com.allianz.library.exception;

public class IsbnAlreadyExistsException extends RuntimeException {
    public IsbnAlreadyExistsException(String message) {
        super(message);
    }
}
```

### 11.2 `GlobalExceptionHandler.java`

```java
package com.allianz.library.exception;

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

@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        log.warn("Ressource non trouvée : {}", ex.getMessage());
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        detail.setTitle("Ressource introuvable");
        detail.setType(URI.create("/errors/not-found"));
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(IsbnAlreadyExistsException.class)
    public ProblemDetail handleIsbnConflict(IsbnAlreadyExistsException ex) {
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
        detail.setTitle("Conflit ISBN");
        detail.setType(URI.create("/errors/conflict"));
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> fieldErrors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach(error -> {
            String field = ((FieldError) error).getField();
            String message = error.getDefaultMessage();
            fieldErrors.put(field, message);
        });

        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.UNPROCESSABLE_ENTITY, "Données de la requête invalides");
        detail.setTitle("Erreur de validation");
        detail.setType(URI.create("/errors/validation"));
        detail.setProperty("errors", fieldErrors);
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ProblemDetail handleIllegalArgument(IllegalArgumentException ex) {
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, ex.getMessage());
        detail.setTitle("Requête invalide");
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleGeneric(Exception ex) {
        log.error("Erreur interne non gérée", ex);
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR, "Une erreur interne s'est produite. Contactez le support.");
        detail.setTitle("Erreur interne");
        detail.setType(URI.create("/errors/internal"));
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }
}
```

---

## 12. Tests

### 12.1 Test du service avec Mockito

```java
package com.allianz.library.service.impl;

import com.allianz.library.dto.book.BookRequestDTO;
import com.allianz.library.dto.book.BookResponseDTO;
import com.allianz.library.entity.BookEntity;
import com.allianz.library.exception.IsbnAlreadyExistsException;
import com.allianz.library.exception.ResourceNotFoundException;
import com.allianz.library.mapper.BookMapper;
import com.allianz.library.repository.AuthorRepository;
import com.allianz.library.repository.BookRepository;
import com.allianz.library.repository.CategoryRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;
import java.util.Set;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Tests unitaires de BookServiceImpl")
class BookServiceImplTest {

    @Mock
    private BookRepository bookRepository;
    @Mock
    private AuthorRepository authorRepository;
    @Mock
    private CategoryRepository categoryRepository;
    @Mock
    private BookMapper bookMapper;

    @InjectMocks
    private BookServiceImpl bookService;

    private BookRequestDTO requestDTO;
    private BookEntity bookEntity;
    private BookResponseDTO responseDTO;

    @BeforeEach
    void setUp() {
        requestDTO = BookRequestDTO.builder()
            .title("Le Petit Prince")
            .isbn("9782070612758")
            .price(new BigDecimal("12.99"))
            .stockQuantity(50)
            .authorIds(Set.of(1L))
            .build();

        bookEntity = BookEntity.builder()
            .id(1L)
            .title("Le Petit Prince")
            .isbn("9782070612758")
            .price(new BigDecimal("12.99"))
            .status(BookEntity.BookStatus.AVAILABLE)
            .build();

        responseDTO = BookResponseDTO.builder()
            .id(1L)
            .title("Le Petit Prince")
            .isbn("9782070612758")
            .price(new BigDecimal("12.99"))
            .build();
    }

    @Test
    @DisplayName("Doit créer un livre avec succès")
    void shouldCreateBookSuccessfully() {
        when(bookRepository.existsByIsbn("9782070612758")).thenReturn(false);
        when(bookMapper.toEntity(requestDTO)).thenReturn(bookEntity);
        when(authorRepository.findById(1L)).thenReturn(Optional.of(new com.allianz.library.entity.AuthorEntity()));
        when(bookRepository.save(any(BookEntity.class))).thenReturn(bookEntity);
        when(bookMapper.toResponseDTO(bookEntity)).thenReturn(responseDTO);

        BookResponseDTO result = bookService.create(requestDTO);

        assertThat(result).isNotNull();
        assertThat(result.getId()).isEqualTo(1L);
        assertThat(result.getTitle()).isEqualTo("Le Petit Prince");

        verify(bookRepository).save(any(BookEntity.class));
        verify(bookRepository).existsByIsbn("9782070612758");
    }

    @Test
    @DisplayName("Doit lever IsbnAlreadyExistsException si l'ISBN existe déjà")
    void shouldThrowExceptionWhenIsbnExists() {
        when(bookRepository.existsByIsbn("9782070612758")).thenReturn(true);

        assertThatThrownBy(() -> bookService.create(requestDTO))
            .isInstanceOf(IsbnAlreadyExistsException.class)
            .hasMessageContaining("9782070612758");

        verify(bookRepository, never()).save(any());
    }

    @Test
    @DisplayName("Doit lever ResourceNotFoundException si le livre n'existe pas")
    void shouldThrowExceptionWhenBookNotFound() {
        when(bookRepository.findById(999L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> bookService.findById(999L))
            .isInstanceOf(ResourceNotFoundException.class);
    }
}
```

---

## 13. Collection Postman / Curl

### Créer une catégorie

```bash
curl -X POST http://localhost:8080/api/v1/categories \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Littérature française",
    "description": "Romans et nouvelles de la littérature française"
  }'
```

### Créer un auteur

```bash
curl -X POST http://localhost:8080/api/v1/authors \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Antoine",
    "lastName": "de Saint-Exupéry",
    "nationality": "Française",
    "birthDate": "1900-06-29",
    "biography": "Écrivain, poète et aviateur français."
  }'
```

### Créer un livre

```bash
curl -X POST http://localhost:8080/api/v1/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Le Petit Prince",
    "isbn": "9782070612758",
    "description": "Un conte poétique et philosophique",
    "price": 12.99,
    "stockQuantity": 100,
    "publicationDate": "1943-04-06",
    "language": "Français",
    "pageCount": 96,
    "categoryId": 1,
    "authorIds": [1]
  }'
```

### Lister les livres avec pagination

```bash
curl "http://localhost:8080/api/v1/books?page=0&size=5&sortBy=title&direction=asc"
```

### Rechercher par titre

```bash
curl "http://localhost:8080/api/v1/books/search?title=prince&page=0&size=10"
```

### Mettre à jour le stock

```bash
curl -X PATCH "http://localhost:8080/api/v1/books/1/stock?quantity=50"
```

### Supprimer un livre

```bash
curl -X DELETE http://localhost:8080/api/v1/books/1
```

---

## Points de vérification (Definition of Done)

Avant de considérer le projet terminé, vérifiez que :

- [ ] L'application démarre sans erreur (`mvn spring-boot:run`)
- [ ] La console H2 est accessible : `http://localhost:8080/h2-console`
- [ ] Swagger UI est accessible : `http://localhost:8080/swagger-ui.html`
- [ ] Le CRUD complet fonctionne pour Books, Authors, Categories
- [ ] Les relations ManyToMany (Book ↔ Author) fonctionnent correctement
- [ ] Les erreurs de validation retournent un 422 avec les détails des champs
- [ ] Un ISBN en doublon retourne un 409 Conflict
- [ ] Un ID inexistant retourne un 404 Not Found
- [ ] La pagination fonctionne correctement (page, size, sort)
- [ ] Les DTOs ne contiennent pas de données sensibles ou inutiles
- [ ] Les tests unitaires passent (`mvn test`)
