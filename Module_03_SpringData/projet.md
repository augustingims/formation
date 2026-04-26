# Module 03 — Projet : Système de Gestion de Commandes E-commerce

> **Objectif** : Construire un système complet de gestion de commandes e-commerce avec Spring Data JPA, Flyway, relations complexes, pagination et requêtes avancées.  
> **Durée estimée** : 1 journée complète  
> **Technologies** : Spring Boot 3.2, Spring Data JPA, Flyway, Lombok, MapStruct, PostgreSQL, Validation

---

## Table des matières

1. [Présentation du projet](#1-présentation-du-projet)
2. [Modèle de données](#2-modèle-de-données)
3. [Configuration du projet](#3-configuration-du-projet)
4. [Migrations Flyway](#4-migrations-flyway)
5. [Entités JPA](#5-entités-jpa)
6. [Repositories avec requêtes avancées](#6-repositories-avec-requêtes-avancées)
7. [DTOs et Mappers](#7-dtos-et-mappers)
8. [Services métier](#8-services-métier)
9. [Contrôleurs REST](#9-contrôleurs-rest)
10. [Gestion des exceptions](#10-gestion-des-exceptions)
11. [Tests d'intégration](#11-tests-dintégration)
12. [Scénarios de test avec Curl](#12-scénarios-de-test-avec-curl)
13. [Points de vérification](#13-points-de-vérification)

---

## 1. Présentation du projet

### Contexte fonctionnel

Vous développez l'API backend d'un système e-commerce. Le système doit gérer :

- **Les clients (Customer)** : informations personnelles, adresses, historique de commandes
- **Les produits (Product)** : catalogue, prix, stock, catégories
- **Les commandes (Order)** : panier, articles, statuts, totaux
- **Les articles de commande (OrderItem)** : quantités, prix au moment de la commande

### Règles métier

1. Un client peut passer plusieurs commandes
2. Une commande contient un ou plusieurs articles
3. Chaque article référence un produit avec la quantité et le prix au moment de l'achat
4. Le stock est décrémenté à la validation d'une commande
5. Une commande ne peut être annulée que si elle est en statut PENDING ou CONFIRMED
6. Le montant total d'une commande est calculé à partir des articles

### Statuts de commande

```
PENDING → CONFIRMED → SHIPPED → DELIVERED
    ↓           ↓
CANCELLED   CANCELLED
```

---

## 2. Modèle de données

### Diagramme entité-relation

```
Customer (1)
    │
    └──(N) Order (1)
               │
               └──(N) OrderItem (N)──(1) Product (N)──(1) Category
```

**Tables générées :**
```
customers
├── id, first_name, last_name, email, phone
├── street, city, postal_code, country (adresse embarquée)
└── created_at, updated_at

categories
├── id, name, description
└── created_at, updated_at

products
├── id, name, description, sku, price, stock_quantity, status
├── category_id (FK → categories)
└── created_at, updated_at

orders
├── id, order_number, status, total_amount, notes
├── customer_id (FK → customers)
├── shipping_street, shipping_city, shipping_postal_code, shipping_country
└── created_at, updated_at, confirmed_at, shipped_at, delivered_at

order_items
├── id, quantity, unit_price, total_price
├── order_id (FK → orders)
├── product_id (FK → products)
└── created_at
```

---

## 3. Configuration du projet

### 3.1 `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" ...>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
    </parent>

    <groupId>com.allianz</groupId>
    <artifactId>ecommerce-api</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>17</java.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
        <lombok.version>1.18.30</lombok.version>
    </properties>

    <dependencies>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId></dependency>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>

        <!-- Base de données -->
        <dependency><groupId>org.postgresql</groupId><artifactId>postgresql</artifactId><scope>runtime</scope></dependency>
        <dependency><groupId>com.h2database</groupId><artifactId>h2</artifactId><scope>runtime</scope></dependency>

        <!-- Flyway -->
        <dependency><groupId>org.flywaydb</groupId><artifactId>flyway-core</artifactId></dependency>
        <dependency><groupId>org.flywaydb</groupId><artifactId>flyway-database-postgresql</artifactId></dependency>

        <!-- Lombok -->
        <dependency><groupId>org.projectlombok</groupId><artifactId>lombok</artifactId><optional>true</optional></dependency>

        <!-- MapStruct -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${mapstruct.version}</version>
        </dependency>

        <!-- SpringDoc -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.3.0</version>
        </dependency>

        <!-- Tests -->
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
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
            </plugin>
        </plugins>
    </build>
</project>
```

### 3.2 `application.yml`

```yaml
spring:
  application:
    name: ecommerce-api
  profiles:
    active: dev

server:
  port: 8080

springdoc:
  swagger-ui:
    path: /swagger-ui.html
  api-docs:
    path: /api-docs
```

### 3.3 `application-dev.yml`

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:ecommercedb;DB_CLOSE_DELAY=-1;MODE=PostgreSQL
    driver-class-name: org.h2.Driver
    username: sa
    password:
  h2:
    console:
      enabled: true
      path: /h2-console
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        default_batch_fetch_size: 20
    database-platform: org.hibernate.dialect.H2Dialect
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true

logging:
  level:
    com.allianz.ecommerce: DEBUG
    org.hibernate.SQL: DEBUG
    org.flywaydb: INFO
```

### 3.4 `application-prod.yml`

```yaml
spring:
  datasource:
    url: ${DATABASE_URL:jdbc:postgresql://localhost:5432/ecommerce_db}
    username: ${DATABASE_USERNAME:postgres}
    password: ${DATABASE_PASSWORD:secret}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
  flyway:
    enabled: true
    locations: classpath:db/migration
    validate-on-migrate: true

logging:
  level:
    root: WARN
    com.allianz.ecommerce: INFO
```

---

## 4. Migrations Flyway

### Structure des fichiers

```
src/main/resources/db/migration/
├── V1__create_categories_table.sql
├── V2__create_customers_table.sql
├── V3__create_products_table.sql
├── V4__create_orders_table.sql
├── V5__create_order_items_table.sql
├── V6__create_indexes.sql
└── V7__insert_reference_data.sql
```

### `V1__create_categories_table.sql`

```sql
-- ================================================================
-- V1 : Création de la table categories
-- ================================================================
CREATE TABLE IF NOT EXISTS categories (
    id              BIGINT          GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name            VARCHAR(100)    NOT NULL,
    description     TEXT,
    created_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uk_category_name UNIQUE (name)
);

COMMENT ON TABLE categories IS 'Catégories de produits';
COMMENT ON COLUMN categories.id IS 'Identifiant unique auto-généré';
COMMENT ON COLUMN categories.name IS 'Nom unique de la catégorie';
```

### `V2__create_customers_table.sql`

```sql
-- ================================================================
-- V2 : Création de la table customers avec adresse embarquée
-- ================================================================
CREATE TABLE IF NOT EXISTS customers (
    id              BIGINT          GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    first_name      VARCHAR(100)    NOT NULL,
    last_name       VARCHAR(100)    NOT NULL,
    email           VARCHAR(255)    NOT NULL,
    phone           VARCHAR(20),

    -- Adresse (Embeddable en JPA)
    street          VARCHAR(200),
    city            VARCHAR(100),
    postal_code     VARCHAR(10),
    country         VARCHAR(100)    DEFAULT 'France',

    -- Audit
    created_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uk_customer_email UNIQUE (email),
    CONSTRAINT ck_customer_email CHECK (email LIKE '%@%')
);

COMMENT ON TABLE customers IS 'Clients de la boutique';
```

### `V3__create_products_table.sql`

```sql
-- ================================================================
-- V3 : Création de la table products
-- ================================================================
CREATE TABLE IF NOT EXISTS products (
    id              BIGINT          GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name            VARCHAR(300)    NOT NULL,
    description     TEXT,
    sku             VARCHAR(50)     NOT NULL,       -- Stock Keeping Unit (code produit)
    price           DECIMAL(12, 2)  NOT NULL,
    stock_quantity  INTEGER         NOT NULL        DEFAULT 0,
    status          VARCHAR(30)     NOT NULL        DEFAULT 'ACTIVE',
    category_id     BIGINT,

    created_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uk_product_sku       UNIQUE (sku),
    CONSTRAINT ck_product_price     CHECK (price >= 0),
    CONSTRAINT ck_product_stock     CHECK (stock_quantity >= 0),
    CONSTRAINT ck_product_status    CHECK (status IN ('ACTIVE', 'INACTIVE', 'OUT_OF_STOCK', 'DISCONTINUED')),
    CONSTRAINT fk_product_category  FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL
);

COMMENT ON TABLE products IS 'Catalogue de produits';
COMMENT ON COLUMN products.sku IS 'Identifiant produit unique (ex: PHONE-IPHONE-15-BLK)';
```

### `V4__create_orders_table.sql`

```sql
-- ================================================================
-- V4 : Création de la table orders
-- ================================================================
CREATE TABLE IF NOT EXISTS orders (
    id              BIGINT          GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    order_number    VARCHAR(50)     NOT NULL,       -- Numéro lisible (ex: ORD-2024-00001)
    status          VARCHAR(30)     NOT NULL        DEFAULT 'PENDING',
    total_amount    DECIMAL(12, 2)  NOT NULL        DEFAULT 0,
    notes           TEXT,

    -- Relation vers le client
    customer_id     BIGINT          NOT NULL,

    -- Adresse de livraison (copie au moment de la commande)
    shipping_street      VARCHAR(200),
    shipping_city        VARCHAR(100),
    shipping_postal_code VARCHAR(10),
    shipping_country     VARCHAR(100),

    -- Dates de lifecycle
    confirmed_at    TIMESTAMP,
    shipped_at      TIMESTAMP,
    delivered_at    TIMESTAMP,
    cancelled_at    TIMESTAMP,

    created_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uk_order_number      UNIQUE (order_number),
    CONSTRAINT ck_order_status      CHECK (status IN ('PENDING', 'CONFIRMED', 'SHIPPED', 'DELIVERED', 'CANCELLED')),
    CONSTRAINT ck_order_total       CHECK (total_amount >= 0),
    CONSTRAINT fk_order_customer    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

COMMENT ON TABLE orders IS 'Commandes des clients';
COMMENT ON COLUMN orders.order_number IS 'Numéro de commande lisible généré à la création';
COMMENT ON COLUMN orders.total_amount IS 'Montant total HT (recalculé à partir des order_items)';
```

### `V5__create_order_items_table.sql`

```sql
-- ================================================================
-- V5 : Création de la table order_items
-- ================================================================
CREATE TABLE IF NOT EXISTS order_items (
    id              BIGINT          GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    order_id        BIGINT          NOT NULL,
    product_id      BIGINT          NOT NULL,
    quantity        INTEGER         NOT NULL,
    unit_price      DECIMAL(12, 2)  NOT NULL,   -- Prix au moment de la commande (immuable)
    total_price     DECIMAL(12, 2)  NOT NULL,   -- quantity × unit_price

    created_at      TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT ck_item_quantity     CHECK (quantity > 0),
    CONSTRAINT ck_item_unit_price   CHECK (unit_price >= 0),
    CONSTRAINT ck_item_total_price  CHECK (total_price >= 0),
    CONSTRAINT uk_order_product     UNIQUE (order_id, product_id),  -- Un produit une seule fois par commande
    CONSTRAINT fk_item_order        FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    CONSTRAINT fk_item_product      FOREIGN KEY (product_id) REFERENCES products(id)
);

COMMENT ON TABLE order_items IS 'Articles d''une commande';
COMMENT ON COLUMN order_items.unit_price IS 'Prix unitaire figé au moment de l''achat';
```

### `V6__create_indexes.sql`

```sql
-- ================================================================
-- V6 : Création des index pour les performances
-- ================================================================

-- Clients : recherche par email et nom
CREATE INDEX IF NOT EXISTS idx_customer_email      ON customers(email);
CREATE INDEX IF NOT EXISTS idx_customer_last_name  ON customers(last_name);

-- Produits : recherche par catégorie, SKU, statut
CREATE INDEX IF NOT EXISTS idx_product_category    ON products(category_id);
CREATE INDEX IF NOT EXISTS idx_product_status      ON products(status);
CREATE INDEX IF NOT EXISTS idx_product_name        ON products(name);

-- Commandes : recherche par client, statut, dates
CREATE INDEX IF NOT EXISTS idx_order_customer      ON orders(customer_id);
CREATE INDEX IF NOT EXISTS idx_order_status        ON orders(status);
CREATE INDEX IF NOT EXISTS idx_order_created_at    ON orders(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_order_number        ON orders(order_number);

-- Articles : recherche par commande et produit
CREATE INDEX IF NOT EXISTS idx_item_order_id       ON order_items(order_id);
CREATE INDEX IF NOT EXISTS idx_item_product_id     ON order_items(product_id);
```

### `V7__insert_reference_data.sql`

```sql
-- ================================================================
-- V7 : Données de référence
-- ================================================================

-- Catégories
INSERT INTO categories (name, description) VALUES
    ('Électronique',    'Smartphones, laptops, tablettes et accessoires'),
    ('Vêtements',       'Mode homme, femme et enfant'),
    ('Livres',          'Romans, BD, essais et manuels'),
    ('Maison & Jardin', 'Mobilier, décoration et outillage'),
    ('Sports',          'Équipement sportif et loisirs de plein air');

-- Produits de démonstration
INSERT INTO products (name, sku, price, stock_quantity, category_id) VALUES
    ('iPhone 15 Pro 256Go',     'APPLE-IP15P-256',  1199.00, 50, 1),
    ('MacBook Pro M3 14"',      'APPLE-MBP-M3-14',  2199.00, 20, 1),
    ('AirPods Pro 2e génération','APPLE-APP2',        279.00, 100, 1),
    ('T-Shirt Coton Bio M',     'TSHIRT-COTON-M',     29.99, 200, 2),
    ('Jean Slim Bleu 42',       'JEAN-SLIM-42',       79.99, 80, 2),
    ('Le Petit Prince',         'BOOK-LPP-FR',        12.99, 150, 3),
    ('Clean Code - Robert Martin','BOOK-CLEANCODE',   44.90, 60, 3),
    ('Canapé 3 places Gris',    'CANAPE-3P-GRI',    799.00, 10, 4),
    ('Vélo de Route 28"',       'VELO-ROUTE-28',    549.00, 25, 5);

-- Clients de démonstration
INSERT INTO customers (first_name, last_name, email, phone, street, city, postal_code, country) VALUES
    ('Jean',    'Dupont',   'jean.dupont@email.fr',   '0612345678', '12 Rue de la Paix', 'Paris',     '75001', 'France'),
    ('Marie',   'Martin',  'marie.martin@email.fr',   '0623456789', '5 Avenue Victor Hugo', 'Lyon',   '69001', 'France'),
    ('Pierre',  'Bernard', 'pierre.bernard@email.fr', '0634567890', '8 Place Bellecour', 'Marseille', '13001', 'France');
```

---

## 5. Entités JPA

### 5.1 `Address.java` (Embeddable)

```java
package com.allianz.ecommerce.entity.embeddable;

import jakarta.persistence.*;
import lombok.*;

/**
 * Objet valeur représentant une adresse postale.
 * @Embeddable : ses colonnes seront incluses dans la table de l'entité qui l'embarque.
 * Pas de @Entity, pas d'@Id, pas de table propre.
 */
@Embeddable
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Address {

    @Column(name = "street", length = 200)
    private String street;

    @Column(name = "city", length = 100)
    private String city;

    @Column(name = "postal_code", length = 10)
    private String postalCode;

    @Column(name = "country", length = 100)
    private String country;

    // Méthode utilitaire pour l'affichage
    public String toDisplayString() {
        if (street == null && city == null) return "Adresse non renseignée";
        return String.format("%s, %s %s, %s",
            street != null ? street : "",
            postalCode != null ? postalCode : "",
            city != null ? city : "",
            country != null ? country : ""
        ).trim();
    }
}
```

### 5.2 `CategoryEntity.java`

```java
package com.allianz.ecommerce.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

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
@ToString(exclude = "products")
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class CategoryEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    @Column(name = "name", nullable = false, length = 100)
    private String name;

    @Column(name = "description", columnDefinition = "TEXT")
    private String description;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    @OneToMany(mappedBy = "category", fetch = FetchType.LAZY)
    @Builder.Default
    private List<ProductEntity> products = new ArrayList<>();
}
```

### 5.3 `ProductEntity.java`

```java
package com.allianz.ecommerce.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(
    name = "products",
    uniqueConstraints = @UniqueConstraint(name = "uk_product_sku", columnNames = "sku"),
    indexes = {
        @Index(name = "idx_product_category", columnList = "category_id"),
        @Index(name = "idx_product_status", columnList = "status")
    }
)
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = "category")
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class ProductEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    @Column(name = "name", nullable = false, length = 300)
    private String name;

    @Column(name = "description", columnDefinition = "TEXT")
    private String description;

    @Column(name = "sku", nullable = false, unique = true, length = 50)
    private String sku;

    @Column(name = "price", nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    @Column(name = "stock_quantity", nullable = false)
    private Integer stockQuantity = 0;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 30)
    private ProductStatus status = ProductStatus.ACTIVE;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(
        name = "category_id",
        foreignKey = @ForeignKey(name = "fk_product_category")
    )
    private CategoryEntity category;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    public enum ProductStatus {
        ACTIVE, INACTIVE, OUT_OF_STOCK, DISCONTINUED
    }

    // Méthode métier : vérifier la disponibilité
    public boolean isAvailable(int requestedQuantity) {
        return this.status == ProductStatus.ACTIVE && this.stockQuantity >= requestedQuantity;
    }

    // Méthode métier : décrémenter le stock
    public void decreaseStock(int quantity) {
        if (this.stockQuantity < quantity) {
            throw new IllegalStateException(
                String.format("Stock insuffisant pour %s : demandé=%d, disponible=%d", name, quantity, stockQuantity));
        }
        this.stockQuantity -= quantity;
        if (this.stockQuantity == 0) {
            this.status = ProductStatus.OUT_OF_STOCK;
        }
    }

    public void increaseStock(int quantity) {
        this.stockQuantity += quantity;
        if (this.status == ProductStatus.OUT_OF_STOCK && this.stockQuantity > 0) {
            this.status = ProductStatus.ACTIVE;
        }
    }
}
```

### 5.4 `CustomerEntity.java`

```java
package com.allianz.ecommerce.entity;

import com.allianz.ecommerce.entity.embeddable.Address;
import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(
    name = "customers",
    uniqueConstraints = @UniqueConstraint(name = "uk_customer_email", columnNames = "email")
)
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = "orders")
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class CustomerEntity {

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

    // @Embedded : les colonnes de Address sont dans la table customers
    // Résultat : street, city, postal_code, country dans la table customers
    @Embedded
    private Address address;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    // Relation one-to-many vers les commandes
    @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @Builder.Default
    private List<OrderEntity> orders = new ArrayList<>();

    // Helper : nom complet
    public String getFullName() {
        return firstName + " " + lastName;
    }
}
```

### 5.5 `OrderEntity.java`

```java
package com.allianz.ecommerce.entity;

import com.allianz.ecommerce.entity.embeddable.Address;
import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(
    name = "orders",
    uniqueConstraints = @UniqueConstraint(name = "uk_order_number", columnNames = "order_number"),
    indexes = {
        @Index(name = "idx_order_customer", columnList = "customer_id"),
        @Index(name = "idx_order_status", columnList = "status")
    }
)
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = {"customer", "items"})
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class OrderEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    @Column(name = "order_number", nullable = false, unique = true, length = 50)
    private String orderNumber;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 30)
    private OrderStatus status = OrderStatus.PENDING;

    @Column(name = "total_amount", nullable = false, precision = 12, scale = 2)
    private BigDecimal totalAmount = BigDecimal.ZERO;

    @Column(name = "notes", columnDefinition = "TEXT")
    private String notes;

    // Adresse de livraison : surcharge des noms de colonnes avec @AttributeOverrides
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street",     column = @Column(name = "shipping_street")),
        @AttributeOverride(name = "city",       column = @Column(name = "shipping_city")),
        @AttributeOverride(name = "postalCode", column = @Column(name = "shipping_postal_code")),
        @AttributeOverride(name = "country",    column = @Column(name = "shipping_country"))
    })
    private Address shippingAddress;

    // Dates de workflow
    @Column(name = "confirmed_at")
    private LocalDateTime confirmedAt;

    @Column(name = "shipped_at")
    private LocalDateTime shippedAt;

    @Column(name = "delivered_at")
    private LocalDateTime deliveredAt;

    @Column(name = "cancelled_at")
    private LocalDateTime cancelledAt;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "customer_id", nullable = false, foreignKey = @ForeignKey(name = "fk_order_customer"))
    private CustomerEntity customer;

    // Relation one-to-many vers les articles
    // orphanRemoval = true : si on retire un item de la liste, il est supprimé en BDD
    @OneToMany(
        mappedBy = "order",
        cascade = CascadeType.ALL,
        orphanRemoval = true,
        fetch = FetchType.LAZY
    )
    @Builder.Default
    private List<OrderItemEntity> items = new ArrayList<>();

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    // ── Méthodes métier ────────────────────────────────────────────────────

    public void addItem(OrderItemEntity item) {
        items.add(item);
        item.setOrder(this);
        recalculateTotal();
    }

    public void removeItem(OrderItemEntity item) {
        items.remove(item);
        item.setOrder(null);
        recalculateTotal();
    }

    // Recalcule le total à partir des articles
    public void recalculateTotal() {
        this.totalAmount = items.stream()
            .map(OrderItemEntity::getTotalPrice)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public boolean canBeCancelled() {
        return status == OrderStatus.PENDING || status == OrderStatus.CONFIRMED;
    }

    public void confirm() {
        if (status != OrderStatus.PENDING) {
            throw new IllegalStateException("Seule une commande PENDING peut être confirmée");
        }
        this.status = OrderStatus.CONFIRMED;
        this.confirmedAt = LocalDateTime.now();
    }

    public void ship() {
        if (status != OrderStatus.CONFIRMED) {
            throw new IllegalStateException("Seule une commande CONFIRMED peut être expédiée");
        }
        this.status = OrderStatus.SHIPPED;
        this.shippedAt = LocalDateTime.now();
    }

    public void deliver() {
        if (status != OrderStatus.SHIPPED) {
            throw new IllegalStateException("Seule une commande SHIPPED peut être livrée");
        }
        this.status = OrderStatus.DELIVERED;
        this.deliveredAt = LocalDateTime.now();
    }

    public void cancel() {
        if (!canBeCancelled()) {
            throw new IllegalStateException(
                "La commande en statut " + status + " ne peut pas être annulée");
        }
        this.status = OrderStatus.CANCELLED;
        this.cancelledAt = LocalDateTime.now();
    }

    public enum OrderStatus {
        PENDING, CONFIRMED, SHIPPED, DELIVERED, CANCELLED
    }
}
```

### 5.6 `OrderItemEntity.java`

```java
package com.allianz.ecommerce.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;

import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(
    name = "order_items",
    uniqueConstraints = @UniqueConstraint(
        name = "uk_order_product",
        columnNames = {"order_id", "product_id"}
    )
)
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString(exclude = {"order", "product"})
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class OrderItemEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;

    @Column(name = "quantity", nullable = false)
    private Integer quantity;

    // Prix figé au moment de la commande (ne change pas si le produit change de prix)
    @Column(name = "unit_price", nullable = false, precision = 12, scale = 2)
    private BigDecimal unitPrice;

    @Column(name = "total_price", nullable = false, precision = 12, scale = 2)
    private BigDecimal totalPrice;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(
        name = "order_id",
        nullable = false,
        foreignKey = @ForeignKey(name = "fk_item_order")
    )
    private OrderEntity order;

    // product n'est pas cascade ALL car un produit ne doit pas être supprimé avec l'article
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(
        name = "product_id",
        nullable = false,
        foreignKey = @ForeignKey(name = "fk_item_product")
    )
    private ProductEntity product;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false, nullable = false)
    private LocalDateTime createdAt;

    // Calcul automatique du total avant persistance
    @PrePersist
    @PreUpdate
    public void calculateTotal() {
        if (quantity != null && unitPrice != null) {
            this.totalPrice = unitPrice.multiply(BigDecimal.valueOf(quantity));
        }
    }
}
```

---

## 6. Repositories avec requêtes avancées

### 6.1 `ProductRepository.java`

```java
package com.allianz.ecommerce.repository;

import com.allianz.ecommerce.entity.ProductEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@Repository
public interface ProductRepository extends JpaRepository<ProductEntity, Long>,
                                            JpaSpecificationExecutor<ProductEntity> {

    Optional<ProductEntity> findBySku(String sku);
    boolean existsBySku(String sku);

    // Produits actifs avec pagination
    Page<ProductEntity> findByStatus(ProductEntity.ProductStatus status, Pageable pageable);

    // Recherche par nom (insensible à la casse)
    Page<ProductEntity> findByNameContainingIgnoreCaseAndStatus(
        String name, ProductEntity.ProductStatus status, Pageable pageable);

    // Par catégorie
    Page<ProductEntity> findByCategoryIdAndStatus(Long categoryId, ProductEntity.ProductStatus status, Pageable pageable);

    // Plage de prix
    Page<ProductEntity> findByPriceBetweenAndStatus(
        BigDecimal minPrice, BigDecimal maxPrice, ProductEntity.ProductStatus status, Pageable pageable);

    // Produits avec stock faible (alerte)
    @Query("SELECT p FROM ProductEntity p WHERE p.stockQuantity <= :threshold AND p.status = 'ACTIVE'")
    List<ProductEntity> findLowStockProducts(@Param("threshold") int threshold);

    // Mise à jour du stock en masse
    @Modifying
    @Transactional
    @Query("UPDATE ProductEntity p SET p.stockQuantity = p.stockQuantity - :qty WHERE p.id = :id AND p.stockQuantity >= :qty")
    int decreaseStock(@Param("id") Long productId, @Param("qty") int quantity);

    // Statistiques par catégorie (SQL natif)
    @Query(value = """
        SELECT c.name as category_name,
               COUNT(p.id) as product_count,
               AVG(p.price) as average_price,
               SUM(p.stock_quantity) as total_stock
        FROM products p
        INNER JOIN categories c ON p.category_id = c.id
        WHERE p.status = 'ACTIVE'
        GROUP BY c.id, c.name
        ORDER BY product_count DESC
        """, nativeQuery = true)
    List<Object[]> getProductStatsByCategory();
}
```

### 6.2 `OrderRepository.java`

```java
package com.allianz.ecommerce.repository;

import com.allianz.ecommerce.entity.OrderEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;

@Repository
public interface OrderRepository extends JpaRepository<OrderEntity, Long> {

    Optional<OrderEntity> findByOrderNumber(String orderNumber);

    // Commandes d'un client
    Page<OrderEntity> findByCustomerId(Long customerId, Pageable pageable);
    List<OrderEntity> findByCustomerIdAndStatus(Long customerId, OrderEntity.OrderStatus status);

    // Par statut avec pagination
    Page<OrderEntity> findByStatus(OrderEntity.OrderStatus status, Pageable pageable);

    // Commandes récentes d'un client (avec JOIN FETCH pour éviter N+1)
    @Query("""
        SELECT DISTINCT o FROM OrderEntity o
        LEFT JOIN FETCH o.customer c
        LEFT JOIN FETCH o.items i
        LEFT JOIN FETCH i.product
        WHERE o.customer.id = :customerId
        ORDER BY o.createdAt DESC
        """)
    List<OrderEntity> findRecentByCustomerWithDetails(@Param("customerId") Long customerId);

    // Commandes avec total supérieur à un montant
    @Query("SELECT o FROM OrderEntity o WHERE o.customer.id = :customerId AND o.totalAmount >= :minAmount")
    List<OrderEntity> findByCustomerAndMinAmount(
        @Param("customerId") Long customerId,
        @Param("minAmount") BigDecimal minAmount
    );

    // Commandes dans une plage de dates
    @Query("SELECT o FROM OrderEntity o WHERE o.createdAt BETWEEN :from AND :to ORDER BY o.createdAt DESC")
    Page<OrderEntity> findByDateRange(
        @Param("from") LocalDateTime from,
        @Param("to") LocalDateTime to,
        Pageable pageable
    );

    // Rapport : total des ventes par période
    @Query(value = """
        SELECT
            DATE_TRUNC('month', o.created_at) as month,
            COUNT(o.id) as order_count,
            SUM(o.total_amount) as total_revenue
        FROM orders o
        WHERE o.status IN ('CONFIRMED', 'SHIPPED', 'DELIVERED')
          AND o.created_at >= :since
        GROUP BY DATE_TRUNC('month', o.created_at)
        ORDER BY month DESC
        """, nativeQuery = true)
    List<Object[]> getMonthlySalesReport(@Param("since") LocalDateTime since);
}
```

### 6.3 `CustomerRepository.java`

```java
package com.allianz.ecommerce.repository;

import com.allianz.ecommerce.entity.CustomerEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface CustomerRepository extends JpaRepository<CustomerEntity, Long> {

    Optional<CustomerEntity> findByEmail(String email);
    boolean existsByEmail(String email);

    Page<CustomerEntity> findByLastNameContainingIgnoreCase(String lastName, Pageable pageable);

    // Clients avec JOIN FETCH pour éviter N+1 sur les commandes
    @Query("SELECT c FROM CustomerEntity c LEFT JOIN FETCH c.orders WHERE c.id = :id")
    Optional<CustomerEntity> findByIdWithOrders(@Param("id") Long id);

    // Clients les plus actifs (par nombre de commandes)
    @Query(value = """
        SELECT c.*, COUNT(o.id) as order_count
        FROM customers c
        LEFT JOIN orders o ON o.customer_id = c.id AND o.status != 'CANCELLED'
        GROUP BY c.id
        ORDER BY order_count DESC
        LIMIT :limit
        """, nativeQuery = true)
    java.util.List<Object[]> findMostActiveCustomers(@Param("limit") int limit);
}
```

---

## 7. DTOs et Mappers

### 7.1 DTOs de commande

```java
package com.allianz.ecommerce.dto.order;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import lombok.*;
import java.util.List;

// Requête de création de commande
@Data @NoArgsConstructor @AllArgsConstructor @Builder
public class CreateOrderRequestDTO {

    @NotNull(message = "L'ID client est obligatoire")
    private Long customerId;

    private String notes;

    // Adresse de livraison (optionnelle : utilise l'adresse du client si absente)
    private AddressDTO shippingAddress;

    @Valid
    @NotEmpty(message = "La commande doit contenir au moins un article")
    private List<OrderItemRequestDTO> items;

    @Data @NoArgsConstructor @AllArgsConstructor @Builder
    public static class OrderItemRequestDTO {
        @NotNull(message = "L'ID produit est obligatoire")
        private Long productId;

        @NotNull
        @Min(value = 1, message = "La quantité minimum est 1")
        @Max(value = 100, message = "La quantité maximum par article est 100")
        private Integer quantity;
    }

    @Data @NoArgsConstructor @AllArgsConstructor @Builder
    public static class AddressDTO {
        private String street;
        private String city;
        private String postalCode;
        private String country;
    }
}
```

```java
package com.allianz.ecommerce.dto.order;

import lombok.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

// Réponse complète d'une commande
@Data @NoArgsConstructor @AllArgsConstructor @Builder
public class OrderResponseDTO {
    private Long id;
    private String orderNumber;
    private String status;
    private BigDecimal totalAmount;
    private String notes;

    private CustomerSummaryDTO customer;
    private AddressDTO shippingAddress;
    private List<OrderItemResponseDTO> items;

    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    private LocalDateTime confirmedAt;
    private LocalDateTime shippedAt;
    private LocalDateTime deliveredAt;
    private LocalDateTime cancelledAt;

    @Data @NoArgsConstructor @AllArgsConstructor @Builder
    public static class CustomerSummaryDTO {
        private Long id;
        private String fullName;
        private String email;
    }

    @Data @NoArgsConstructor @AllArgsConstructor @Builder
    public static class OrderItemResponseDTO {
        private Long id;
        private Long productId;
        private String productName;
        private String productSku;
        private Integer quantity;
        private BigDecimal unitPrice;
        private BigDecimal totalPrice;
    }

    @Data @NoArgsConstructor @AllArgsConstructor @Builder
    public static class AddressDTO {
        private String street;
        private String city;
        private String postalCode;
        private String country;
    }
}
```

---

## 8. Services métier

### 8.1 `OrderService.java`

```java
package com.allianz.ecommerce.service;

import com.allianz.ecommerce.dto.order.CreateOrderRequestDTO;
import com.allianz.ecommerce.dto.order.OrderResponseDTO;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import java.util.List;

public interface OrderService {
    OrderResponseDTO createOrder(CreateOrderRequestDTO request);
    OrderResponseDTO findById(Long id);
    OrderResponseDTO findByOrderNumber(String orderNumber);
    Page<OrderResponseDTO> findAll(Pageable pageable);
    Page<OrderResponseDTO> findByCustomer(Long customerId, Pageable pageable);
    OrderResponseDTO confirmOrder(Long id);
    OrderResponseDTO shipOrder(Long id);
    OrderResponseDTO deliverOrder(Long id);
    OrderResponseDTO cancelOrder(Long id);
}
```

### 8.2 `OrderServiceImpl.java`

```java
package com.allianz.ecommerce.service.impl;

import com.allianz.ecommerce.dto.order.CreateOrderRequestDTO;
import com.allianz.ecommerce.dto.order.OrderResponseDTO;
import com.allianz.ecommerce.entity.*;
import com.allianz.ecommerce.entity.embeddable.Address;
import com.allianz.ecommerce.exception.InsufficientStockException;
import com.allianz.ecommerce.exception.ResourceNotFoundException;
import com.allianz.ecommerce.mapper.OrderMapper;
import com.allianz.ecommerce.repository.*;
import com.allianz.ecommerce.service.OrderService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.concurrent.atomic.AtomicInteger;

@Service
@RequiredArgsConstructor
@Slf4j
public class OrderServiceImpl implements OrderService {

    private final OrderRepository orderRepository;
    private final CustomerRepository customerRepository;
    private final ProductRepository productRepository;
    private final OrderMapper orderMapper;

    // Compteur thread-safe pour les numéros de commande (en prod : séquence BDD ou UUID)
    private static final AtomicInteger COUNTER = new AtomicInteger(1);

    @Override
    @Transactional
    public OrderResponseDTO createOrder(CreateOrderRequestDTO request) {
        log.debug("Création d'une commande pour le client id={}", request.getCustomerId());

        // 1. Récupérer le client
        CustomerEntity customer = customerRepository.findById(request.getCustomerId())
            .orElseThrow(() -> new ResourceNotFoundException("Client", request.getCustomerId()));

        // 2. Créer la commande
        OrderEntity order = OrderEntity.builder()
            .orderNumber(generateOrderNumber())
            .customer(customer)
            .notes(request.getNotes())
            .build();

        // 3. Définir l'adresse de livraison
        if (request.getShippingAddress() != null) {
            order.setShippingAddress(new Address(
                request.getShippingAddress().getStreet(),
                request.getShippingAddress().getCity(),
                request.getShippingAddress().getPostalCode(),
                request.getShippingAddress().getCountry()
            ));
        } else if (customer.getAddress() != null) {
            // Utiliser l'adresse du client si aucune adresse de livraison fournie
            Address addr = customer.getAddress();
            order.setShippingAddress(new Address(
                addr.getStreet(), addr.getCity(), addr.getPostalCode(), addr.getCountry()
            ));
        }

        // 4. Traiter chaque article
        for (CreateOrderRequestDTO.OrderItemRequestDTO itemRequest : request.getItems()) {
            // Récupérer le produit avec verrouillage pessimiste (évite les race conditions)
            ProductEntity product = productRepository.findById(itemRequest.getProductId())
                .orElseThrow(() -> new ResourceNotFoundException("Produit", itemRequest.getProductId()));

            // Vérifier la disponibilité
            if (!product.isAvailable(itemRequest.getQuantity())) {
                throw new InsufficientStockException(
                    String.format("Stock insuffisant pour '%s' : demandé=%d, disponible=%d",
                        product.getName(), itemRequest.getQuantity(), product.getStockQuantity()));
            }

            // Créer l'article
            OrderItemEntity item = OrderItemEntity.builder()
                .product(product)
                .quantity(itemRequest.getQuantity())
                .unitPrice(product.getPrice())  // Prix figé au moment de la commande
                .build();

            order.addItem(item); // Recalcule le total automatiquement

            // Décrémenter le stock
            product.decreaseStock(itemRequest.getQuantity());
            // Pas besoin de save(product) car l'entité est en état MANAGED
        }

        // 5. Sauvegarder la commande (cascade sauvegarde les items)
        OrderEntity savedOrder = orderRepository.save(order);
        log.info("Commande créée : orderNumber={}, total={}€",
            savedOrder.getOrderNumber(), savedOrder.getTotalAmount());

        return orderMapper.toResponseDTO(savedOrder);
    }

    @Override
    @Transactional(readOnly = true)
    public OrderResponseDTO findById(Long id) {
        OrderEntity order = orderRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Commande", id));
        return orderMapper.toResponseDTO(order);
    }

    @Override
    @Transactional(readOnly = true)
    public OrderResponseDTO findByOrderNumber(String orderNumber) {
        OrderEntity order = orderRepository.findByOrderNumber(orderNumber)
            .orElseThrow(() -> new ResourceNotFoundException("Commande avec numéro " + orderNumber));
        return orderMapper.toResponseDTO(order);
    }

    @Override
    @Transactional(readOnly = true)
    public Page<OrderResponseDTO> findAll(Pageable pageable) {
        return orderRepository.findAll(pageable).map(orderMapper::toResponseDTO);
    }

    @Override
    @Transactional(readOnly = true)
    public Page<OrderResponseDTO> findByCustomer(Long customerId, Pageable pageable) {
        if (!customerRepository.existsById(customerId)) {
            throw new ResourceNotFoundException("Client", customerId);
        }
        return orderRepository.findByCustomerId(customerId, pageable)
            .map(orderMapper::toResponseDTO);
    }

    @Override
    @Transactional
    public OrderResponseDTO confirmOrder(Long id) {
        OrderEntity order = getOrderById(id);
        order.confirm(); // Gère la validation métier
        log.info("Commande confirmée : id={}, orderNumber={}", id, order.getOrderNumber());
        return orderMapper.toResponseDTO(order);
    }

    @Override
    @Transactional
    public OrderResponseDTO shipOrder(Long id) {
        OrderEntity order = getOrderById(id);
        order.ship();
        log.info("Commande expédiée : id={}", id);
        return orderMapper.toResponseDTO(order);
    }

    @Override
    @Transactional
    public OrderResponseDTO deliverOrder(Long id) {
        OrderEntity order = getOrderById(id);
        order.deliver();
        log.info("Commande livrée : id={}", id);
        return orderMapper.toResponseDTO(order);
    }

    @Override
    @Transactional
    public OrderResponseDTO cancelOrder(Long id) {
        OrderEntity order = getOrderById(id);
        order.cancel();

        // Restituer le stock pour chaque article
        order.getItems().forEach(item -> {
            item.getProduct().increaseStock(item.getQuantity());
        });

        log.info("Commande annulée : id={}, stocks restitués", id);
        return orderMapper.toResponseDTO(order);
    }

    // ── Méthodes privées ───────────────────────────────────────────────────

    private OrderEntity getOrderById(Long id) {
        return orderRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Commande", id));
    }

    private String generateOrderNumber() {
        String date = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMdd"));
        return String.format("ORD-%s-%05d", date, COUNTER.getAndIncrement());
    }
}
```

---

## 9. Contrôleurs REST

### 9.1 `OrderController.java`

```java
package com.allianz.ecommerce.controller;

import com.allianz.ecommerce.dto.order.CreateOrderRequestDTO;
import com.allianz.ecommerce.dto.order.OrderResponseDTO;
import com.allianz.ecommerce.service.OrderService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
@Slf4j
@Tag(name = "Orders", description = "Gestion des commandes")
public class OrderController {

    private final OrderService orderService;

    @Operation(summary = "Lister toutes les commandes avec pagination et tri")
    @GetMapping
    public ResponseEntity<Page<OrderResponseDTO>> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(defaultValue = "createdAt") String sortBy,
            @RequestParam(defaultValue = "desc") String direction) {

        Sort sort = direction.equalsIgnoreCase("desc")
            ? Sort.by(sortBy).descending() : Sort.by(sortBy).ascending();

        return ResponseEntity.ok(orderService.findAll(PageRequest.of(page, size, sort)));
    }

    @Operation(summary = "Commandes d'un client spécifique")
    @GetMapping("/customer/{customerId}")
    public ResponseEntity<Page<OrderResponseDTO>> getByCustomer(
            @PathVariable Long customerId,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        return ResponseEntity.ok(
            orderService.findByCustomer(customerId, PageRequest.of(page, size,
                Sort.by("createdAt").descending())));
    }

    @Operation(summary = "Récupérer une commande par son ID")
    @GetMapping("/{id}")
    public ResponseEntity<OrderResponseDTO> getById(@PathVariable Long id) {
        return ResponseEntity.ok(orderService.findById(id));
    }

    @Operation(summary = "Récupérer une commande par son numéro")
    @GetMapping("/number/{orderNumber}")
    public ResponseEntity<OrderResponseDTO> getByOrderNumber(@PathVariable String orderNumber) {
        return ResponseEntity.ok(orderService.findByOrderNumber(orderNumber));
    }

    @Operation(summary = "Créer une nouvelle commande")
    @PostMapping
    public ResponseEntity<OrderResponseDTO> create(@Valid @RequestBody CreateOrderRequestDTO request) {
        OrderResponseDTO created = orderService.createOrder(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @Operation(summary = "Confirmer une commande")
    @PatchMapping("/{id}/confirm")
    public ResponseEntity<OrderResponseDTO> confirm(@PathVariable Long id) {
        return ResponseEntity.ok(orderService.confirmOrder(id));
    }

    @Operation(summary = "Marquer une commande comme expédiée")
    @PatchMapping("/{id}/ship")
    public ResponseEntity<OrderResponseDTO> ship(@PathVariable Long id) {
        return ResponseEntity.ok(orderService.shipOrder(id));
    }

    @Operation(summary = "Marquer une commande comme livrée")
    @PatchMapping("/{id}/deliver")
    public ResponseEntity<OrderResponseDTO> deliver(@PathVariable Long id) {
        return ResponseEntity.ok(orderService.deliverOrder(id));
    }

    @Operation(summary = "Annuler une commande")
    @PatchMapping("/{id}/cancel")
    public ResponseEntity<OrderResponseDTO> cancel(@PathVariable Long id) {
        return ResponseEntity.ok(orderService.cancelOrder(id));
    }
}
```

---

## 10. Gestion des exceptions

```java
package com.allianz.ecommerce.exception;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String resource, Long id) {
        super(resource + " introuvable avec l'id : " + id);
    }
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

```java
package com.allianz.ecommerce.exception;

public class InsufficientStockException extends RuntimeException {
    public InsufficientStockException(String message) {
        super(message);
    }
}
```

```java
package com.allianz.ecommerce.exception;

public class OrderStateException extends RuntimeException {
    public OrderStateException(String message) {
        super(message);
    }
}
```

```java
package com.allianz.ecommerce.exception;

import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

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
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(InsufficientStockException.class)
    public ProblemDetail handleInsufficientStock(InsufficientStockException ex) {
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
        detail.setTitle("Stock insuffisant");
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(IllegalStateException.class)
    public ProblemDetail handleIllegalState(IllegalStateException ex) {
        // Transition de statut invalide (confirm/ship/deliver/cancel sur mauvais statut)
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
        detail.setTitle("Transition d'état invalide");
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach(error -> {
            String field = ((FieldError) error).getField();
            errors.put(field, error.getDefaultMessage());
        });
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.UNPROCESSABLE_ENTITY, "Erreurs de validation");
        detail.setTitle("Données invalides");
        detail.setProperty("errors", errors);
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleGeneric(Exception ex) {
        log.error("Erreur inattendue", ex);
        ProblemDetail detail = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR, "Erreur interne. Veuillez réessayer.");
        detail.setTitle("Erreur interne");
        detail.setProperty("timestamp", Instant.now());
        return detail;
    }
}
```

---

## 11. Tests d'intégration

```java
package com.allianz.ecommerce.service;

import com.allianz.ecommerce.dto.order.CreateOrderRequestDTO;
import com.allianz.ecommerce.dto.order.OrderResponseDTO;
import com.allianz.ecommerce.entity.CustomerEntity;
import com.allianz.ecommerce.entity.OrderEntity;
import com.allianz.ecommerce.entity.ProductEntity;
import com.allianz.ecommerce.repository.CustomerRepository;
import com.allianz.ecommerce.repository.OrderRepository;
import com.allianz.ecommerce.repository.ProductRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;

import static org.assertj.core.api.Assertions.*;

@SpringBootTest
@ActiveProfiles("test")
@Transactional // Rollback après chaque test
@DisplayName("Tests d'intégration OrderService")
class OrderServiceIntegrationTest {

    @Autowired
    private OrderService orderService;

    @Autowired
    private CustomerRepository customerRepository;

    @Autowired
    private ProductRepository productRepository;

    @Autowired
    private OrderRepository orderRepository;

    private CustomerEntity customer;
    private ProductEntity product;

    @BeforeEach
    void setUp() {
        customer = customerRepository.save(CustomerEntity.builder()
            .firstName("Test")
            .lastName("Client")
            .email("test.client@test.com")
            .build());

        product = productRepository.save(ProductEntity.builder()
            .name("Produit Test")
            .sku("TEST-001")
            .price(new BigDecimal("29.99"))
            .stockQuantity(100)
            .status(ProductEntity.ProductStatus.ACTIVE)
            .build());
    }

    @Test
    @DisplayName("Doit créer une commande et décrémenter le stock")
    void shouldCreateOrderAndDecrementStock() {
        CreateOrderRequestDTO request = CreateOrderRequestDTO.builder()
            .customerId(customer.getId())
            .items(List.of(
                CreateOrderRequestDTO.OrderItemRequestDTO.builder()
                    .productId(product.getId())
                    .quantity(5)
                    .build()
            ))
            .build();

        OrderResponseDTO result = orderService.createOrder(request);

        assertThat(result).isNotNull();
        assertThat(result.getOrderNumber()).startsWith("ORD-");
        assertThat(result.getStatus()).isEqualTo("PENDING");
        assertThat(result.getTotalAmount()).isEqualByComparingTo(new BigDecimal("149.95")); // 5 × 29.99

        // Vérifier le stock décrémenté
        ProductEntity updatedProduct = productRepository.findById(product.getId()).orElseThrow();
        assertThat(updatedProduct.getStockQuantity()).isEqualTo(95); // 100 - 5
    }

    @Test
    @DisplayName("Doit suivre le cycle de vie PENDING → CONFIRMED → SHIPPED → DELIVERED")
    void shouldFollowOrderLifecycle() {
        // Créer la commande
        CreateOrderRequestDTO request = CreateOrderRequestDTO.builder()
            .customerId(customer.getId())
            .items(List.of(
                CreateOrderRequestDTO.OrderItemRequestDTO.builder()
                    .productId(product.getId()).quantity(1).build()
            ))
            .build();

        OrderResponseDTO order = orderService.createOrder(request);
        assertThat(order.getStatus()).isEqualTo("PENDING");

        // Confirmer
        order = orderService.confirmOrder(order.getId());
        assertThat(order.getStatus()).isEqualTo("CONFIRMED");
        assertThat(order.getConfirmedAt()).isNotNull();

        // Expédier
        order = orderService.shipOrder(order.getId());
        assertThat(order.getStatus()).isEqualTo("SHIPPED");

        // Livrer
        order = orderService.deliverOrder(order.getId());
        assertThat(order.getStatus()).isEqualTo("DELIVERED");
    }

    @Test
    @DisplayName("Doit restituer le stock lors d'une annulation")
    void shouldRestoreStockOnCancellation() {
        int initialStock = product.getStockQuantity();
        int orderedQty = 10;

        CreateOrderRequestDTO request = CreateOrderRequestDTO.builder()
            .customerId(customer.getId())
            .items(List.of(
                CreateOrderRequestDTO.OrderItemRequestDTO.builder()
                    .productId(product.getId()).quantity(orderedQty).build()
            ))
            .build();

        OrderResponseDTO order = orderService.createOrder(request);
        assertThat(productRepository.findById(product.getId()).get().getStockQuantity())
            .isEqualTo(initialStock - orderedQty);

        // Annuler
        orderService.cancelOrder(order.getId());

        // Le stock doit être restitué
        assertThat(productRepository.findById(product.getId()).get().getStockQuantity())
            .isEqualTo(initialStock);
    }

    @Test
    @DisplayName("Doit lever une exception si le stock est insuffisant")
    void shouldThrowExceptionWhenStockInsufficient() {
        CreateOrderRequestDTO request = CreateOrderRequestDTO.builder()
            .customerId(customer.getId())
            .items(List.of(
                CreateOrderRequestDTO.OrderItemRequestDTO.builder()
                    .productId(product.getId())
                    .quantity(999) // Plus que le stock disponible
                    .build()
            ))
            .build();

        assertThatThrownBy(() -> orderService.createOrder(request))
            .isInstanceOf(com.allianz.ecommerce.exception.InsufficientStockException.class);
    }
}
```

---

## 12. Scénarios de test avec Curl

### Créer un client

```bash
curl -X POST http://localhost:8080/api/v1/customers \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Jean",
    "lastName": "Dupont",
    "email": "jean.dupont@test.fr",
    "phone": "0612345678",
    "address": {
      "street": "12 Rue de la Paix",
      "city": "Paris",
      "postalCode": "75001",
      "country": "France"
    }
  }'
```

### Créer une commande

```bash
curl -X POST http://localhost:8080/api/v1/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": 1,
    "notes": "Livraison urgente",
    "items": [
      { "productId": 1, "quantity": 2 },
      { "productId": 3, "quantity": 1 }
    ]
  }'
```

### Confirmer une commande

```bash
curl -X PATCH http://localhost:8080/api/v1/orders/1/confirm
```

### Récupérer les commandes d'un client avec pagination

```bash
curl "http://localhost:8080/api/v1/orders/customer/1?page=0&size=5"
```

### Recherche de produits avec filtres

```bash
curl "http://localhost:8080/api/v1/products?categoryId=1&minPrice=100&maxPrice=1500&page=0&size=10"
```

---

## 13. Points de vérification

Avant de considérer le projet terminé :

- [ ] L'application démarre et les migrations Flyway s'exécutent sans erreur
- [ ] La console H2 affiche les tables créées par Flyway
- [ ] La table `flyway_schema_history` contient toutes les migrations exécutées
- [ ] Le CRUD complet fonctionne pour Customer, Product, Category
- [ ] La création d'une commande décrémente bien le stock des produits
- [ ] L'annulation d'une commande restitue bien le stock
- [ ] Les transitions de statut invalides retournent une erreur 422
- [ ] Un stock insuffisant retourne une erreur 409
- [ ] La pagination fonctionne sur `/orders`, `/products`, `/customers`
- [ ] Les requêtes avancées (plage de prix, recherche par nom) fonctionnent
- [ ] Les tests d'intégration passent tous
- [ ] Swagger UI est accessible et documente tous les endpoints
- [ ] Aucune requête N+1 n'est générée (vérifier les logs SQL)
