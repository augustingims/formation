# Programme de Formation Fullstack Java / Angular Senior

> **Version** : 2.0 | **Dernière mise à jour** : Avril 2026 | **Durée totale estimée** : ~180 heures

---

## Description du Programme

Ce programme de formation a été conçu pour former des développeurs fullstack **Java / Angular** à un niveau **senior**, capables de concevoir, développer, tester, sécuriser et déployer des applications d'entreprise modernes et robustes.

La formation couvre l'intégralité du cycle de vie d'une application : de l'architecture technique à la mise en production, en passant par les tests automatisés, la sécurité, la qualité du code et les pratiques DevOps.

Chaque module est structuré de manière progressive et s'appuie sur des exemples concrets tirés de situations réelles en entreprise (secteur bancaire, assurance, retail, etc.).

---

## Objectifs Globaux

A l'issue de cette formation, le participant sera capable de :

- Maîtriser **Java 17** et ses nouveautés (Records, Sealed Classes, Pattern Matching, etc.)
- Concevoir et développer des **API REST** robustes avec **Spring Boot**
- Sécuriser une application avec **Spring Security** (JWT, OAuth2)
- Gérer la persistance avec **Spring Data JPA** et **Hibernate**
- Développer des interfaces modernes et réactives avec **Angular 21**
- Gérer l'état de l'application avec **NgRx** et les **Signals Angular**
- Écrire des tests unitaires, d'intégration et end-to-end de qualité
- Utiliser les outils DevOps : Git, Docker, Jenkins, SonarQube
- Appliquer les bonnes pratiques : SOLID, Clean Code, DDD, TDD, CI/CD

---

## Tableau Récapitulatif des Modules

| N° | Titre du Module | Durée estimée | Niveau | Fichier |
|----|----------------|--------------|--------|---------|
| 00 | Prérequis et Environnement de Développement | 8h | Débutant | [Module_00_Prerequisites/cours.md](./Module_00_Prerequisites/cours.md) |
| 01 | Java 17 - Fondamentaux et Nouveautés | 20h | Intermédiaire | [Module_01_Java17/cours.md](./Module_01_Java17/cours.md) |
| 02 | Spring Boot - Développement d'API REST | 18h | Intermédiaire | [Module_02_SpringBoot/cours.md](./Module_02_SpringBoot/cours.md) |
| 03 | Spring Security - Authentification et Autorisation | 12h | Avancé | [Module_03_SpringSecurity/cours.md](./Module_03_SpringSecurity/cours.md) |
| 04 | Spring Data JPA & Hibernate | 14h | Intermédiaire | [Module_04_SpringDataJPA/cours.md](./Module_04_SpringDataJPA/cours.md) |
| 05 | Tests en Java - JUnit, Mockito, Testcontainers | 12h | Avancé | [Module_05_Tests/cours.md](./Module_05_Tests/cours.md) |
| 06 | Angular 21 - Fondamentaux | 16h | Intermédiaire | [Module_06_Angular/cours.md](./Module_06_Angular/cours.md) |
| 07 | Angular Avancé - NgRx, Signals, RxJS | 14h | Avancé | [Module_07_AngularAvance/cours.md](./Module_07_AngularAvance/cours.md) |
| 08 | Angular Forms, Router et Interceptors | 10h | Avancé | [Module_08_AngularForms/cours.md](./Module_08_AngularForms/cours.md) |
| 09 | Tests Angular - Karma, Jest, Cypress, Playwright | 10h | Avancé | [Module_09_TestsAngular/cours.md](./Module_09_TestsAngular/cours.md) |
| 10 | Architecture et Bonnes Pratiques | 8h | Expert | [Module_10_Architecture/cours.md](./Module_10_Architecture/cours.md) |
| 11 | DevOps - Git, Docker, Jenkins, SonarQube | 12h | Avancé | [Module_11_DevOps/cours.md](./Module_11_DevOps/cours.md) |
| 12 | Projet Fil Rouge - Partie Backend | 20h | Expert | [Module_12_ProjetBackend/cours.md](./Module_12_ProjetBackend/cours.md) |
| 13 | Projet Fil Rouge - Partie Frontend | 16h | Expert | [Module_13_ProjetFrontend/cours.md](./Module_13_ProjetFrontend/cours.md) |

---

## Stack Technique Complète

### Frontend

| Technologie | Version | Usage |
|-------------|---------|-------|
| **Angular** | 21.x | Framework frontend principal |
| **Bootstrap** | 5.x | Framework CSS responsive |
| **RxJS** | 7.x | Programmation réactive (Observables) |
| **NgRx** | 18.x | Gestion d'état (Store, Effects, Selectors) |
| **Angular Signals** | 21.x | Réactivité fine-grained |
| **Angular Forms** | 21.x | Formulaires réactifs et template-driven |
| **Angular Router** | 21.x | Navigation SPA, guards, resolvers |
| **Interceptors HTTP** | 21.x | Gestion centralisée des requêtes HTTP |
| **Angular Material** | 21.x | Composants UI Material Design |
| **Cypress** | 13.x | Tests end-to-end |
| **Playwright** | 1.x | Tests end-to-end cross-browser |

### Backend

| Technologie | Version | Usage |
|-------------|---------|-------|
| **Java** | 17 LTS | Langage principal |
| **Spring Boot** | 3.x | Framework applicatif |
| **Spring Web** | 3.x | API REST, contrôleurs HTTP |
| **Spring Security** | 6.x | Authentification, autorisation, JWT |
| **Spring Data JPA** | 3.x | Abstraction de la persistance |
| **Hibernate** | 6.x | ORM (Object-Relational Mapping) |
| **JUnit** | 5.x | Tests unitaires |
| **Mockito** | 5.x | Mocking pour les tests |
| **Lombok** | 1.18.x | Réduction du boilerplate Java |
| **OpenAPI/Swagger** | 3.x | Documentation des API |
| **MapStruct** | 1.5.x | Mapping entre DTO et entités |
| **Flyway / Liquibase** | 9.x / 4.x | Migration de base de données |
| **javax.validation** | 3.x | Validation des données (Bean Validation) |
| **Global Exception Handler** | - | Gestion centralisée des erreurs |
| **Logback** | 1.4.x | Logging structuré |
| **Testcontainers** | 1.19.x | Tests d'intégration avec Docker |

### DevOps & Outils

| Technologie | Usage |
|-------------|-------|
| **Git** | Gestion de version |
| **Gitflow** | Workflow de branches |
| **GitLab / GitHub** | Hébergement du code et CI/CD |
| **Jenkins** | Pipeline CI/CD |
| **Docker** | Conteneurisation des applications |
| **Docker Compose** | Orchestration locale multi-conteneurs |
| **SonarQube** | Analyse statique de la qualité du code |
| **Maven** | Build et gestion des dépendances Java |
| **npm / Angular CLI** | Build et gestion des dépendances Angular |
| **Postman** | Test et documentation des API REST |
| **IntelliJ IDEA** | IDE principal Backend |
| **VS Code** | IDE principal Frontend |

---

## Prérequis d'Entrée

Avant de commencer ce programme, le participant doit avoir :

### Connaissances Techniques Minimales
- **Programmation de base** : Avoir déjà écrit des programmes dans n'importe quel langage (Java, Python, JavaScript...)
- **HTML/CSS** : Connaître les balises HTML de base et les propriétés CSS fondamentales
- **JavaScript** : Comprendre les variables, fonctions, boucles, conditions
- **SQL** : Savoir écrire des requêtes SELECT, INSERT, UPDATE, DELETE de base
- **Terminal / Ligne de commande** : Savoir naviguer dans les dossiers, lancer des commandes basiques

### Environnement Requis
- **Ordinateur** avec au minimum 8 Go de RAM (16 Go recommandé)
- **Connexion Internet** stable
- **Droits administrateur** sur la machine pour installer les outils

### Recommandations
- Avoir une expérience de développement d'au moins 6 mois à 1 an
- Avoir déjà utilisé un IDE (Eclipse, IntelliJ, VS Code, etc.)
- Avoir une notion de la programmation orientée objet

---

## Comment Utiliser Ce Programme

### Parcours Recommandé

```
Module 00 (Prérequis)
        ↓
Module 01 (Java 17)  →  Module 01 Projet
        ↓
Module 02 (Spring Boot)  →  Module 02 Projet
        ↓
Module 03 (Spring Security)
        ↓
Module 04 (Spring Data JPA)
        ↓
Module 05 (Tests Java)
        ↓
Module 06 (Angular Fondamentaux)
        ↓
Module 07 (Angular Avancé)
        ↓
Module 08 (Angular Forms/Router)
        ↓
Module 09 (Tests Angular)
        ↓
Module 10 (Architecture)
        ↓
Module 11 (DevOps)
        ↓
Module 12 (Projet Backend)  →  Module 13 (Projet Frontend)
```

### Pour Chaque Module

1. **Lire le cours** (`cours.md`) du début à la fin une première fois
2. **Reproduire les exemples** de code dans votre IDE
3. **Expérimenter** : modifier les exemples, casser le code pour comprendre les erreurs
4. **Réaliser les exercices pratiques** à la fin de chaque section
5. **Réaliser le projet** (`projet.md`) associé au module
6. **Réviser** les points difficiles avant de passer au module suivant

### Convention de Nommage des Fichiers

```
FORMATION/
├── README.md                          ← Ce fichier (index général)
├── Module_00_Prerequisites/
│   ├── cours.md                       ← Cours théorique + exemples
│   └── exercices/                     ← Dossier exercices (à créer)
├── Module_01_Java17/
│   ├── cours.md                       ← Cours théorique + exemples
│   ├── projet.md                      ← Projet pratique
│   └── src/                           ← Code source des exercices
├── Module_02_SpringBoot/
│   ├── cours.md
│   ├── projet.md
│   └── src/
...
```

---

## Structure d'un Module

Chaque module suit la même structure pédagogique :

### 1. Objectifs Pédagogiques
- Liste des compétences acquises à l'issue du module
- Niveau requis et niveau atteint
- Durée estimée

### 2. Concepts Théoriques
- Explication progressive du concept
- Diagrammes et schémas (en ASCII art ou Mermaid)
- Analogies et cas d'usage réels

### 3. Exemples de Code
- Exemples complets et fonctionnels
- Commentaires détaillés ligne par ligne
- Bonnes pratiques intégrées

### 4. Exercices Pratiques
- Exercices graduels (débutant → avancé)
- Instructions précises
- Critères de réussite

### 5. Projet Pratique (modules sélectionnés)
- Cahier des charges
- Architecture suggérée
- Code de démarrage
- Critères d'évaluation

---

## Bonnes Pratiques Transversales

Ces bonnes pratiques s'appliquent à **tous les modules** :

### Qualité du Code

#### Principes SOLID
- **S**ingle Responsibility : Une classe = une responsabilité
- **O**pen/Closed : Ouvert à l'extension, fermé à la modification
- **L**iskov Substitution : Les sous-classes doivent être substituables
- **I**nterface Segregation : Préférer plusieurs interfaces spécifiques
- **D**ependency Inversion : Dépendre des abstractions, pas des implémentations

#### Clean Code (Robert C. Martin)
- Noms de variables et méthodes **expressifs** et en anglais
- Méthodes courtes (max 20 lignes)
- Pas de commentaires inutiles (le code doit se lire comme de la prose)
- Zéro duplication (DRY : Don't Repeat Yourself)
- Gestion d'erreurs séparée de la logique métier

#### Conventions Java
```java
// Classes : PascalCase
public class UserService { }

// Méthodes et variables : camelCase
public String getUserById(Long userId) { }

// Constantes : UPPER_SNAKE_CASE
public static final int MAX_RETRY_COUNT = 3;

// Packages : lowercase
package com.formation.backend.service;
```

#### Conventions Angular/TypeScript
```typescript
// Composants : PascalCase
export class UserListComponent { }

// Fichiers : kebab-case
// user-list.component.ts

// Variables/méthodes : camelCase
getUserById(id: number): Observable<User> { }

// Constantes : UPPER_SNAKE_CASE
const MAX_PAGE_SIZE = 50;

// Interfaces : PascalCase avec préfixe I optionnel
interface User { }
interface IUserRepository { }
```

### Gestion de Version avec Git

#### Messages de commit (Conventional Commits)
```
feat: ajout de l'authentification JWT
fix: correction du calcul de la TVA
docs: mise à jour du README
refactor: extraction de la logique de validation
test: ajout des tests unitaires UserService
chore: mise à jour des dépendances Maven
```

#### Workflow Gitflow
```
main          ─────●──────────────────────●── (production)
                   │                      │
develop       ─────●──●──●──●──●──●──────●── (intégration)
                      │        │
feature/xxx        ───●────────●              (fonctionnalités)
hotfix/xxx                         ───●───    (correctifs urgents)
```

### Architecture Applicative

#### Séparation des couches (Layered Architecture)
```
┌─────────────────────────────────┐
│     Présentation (Angular)       │  ← Composants, Services HTTP
├─────────────────────────────────┤
│     API REST (Spring Web)        │  ← Controllers, DTOs
├─────────────────────────────────┤
│     Logique Métier (Service)     │  ← Services, Business Rules
├─────────────────────────────────┤
│     Persistance (Spring Data)    │  ← Repositories, Entités
├─────────────────────────────────┤
│     Base de Données              │  ← PostgreSQL, H2
└─────────────────────────────────┘
```

#### DTO Pattern (Data Transfer Object)
- Ne jamais exposer directement les entités JPA dans l'API
- Utiliser des DTO pour les requêtes (Request) et les réponses (Response)
- MapStruct pour automatiser la conversion Entité ↔ DTO

### Sécurité

- Ne jamais stocker de mots de passe en clair (BCrypt obligatoire)
- Valider toutes les entrées utilisateur (côté serveur ET client)
- Utiliser HTTPS en production
- Ne jamais commettre de secrets (API keys, passwords) dans Git
- Utiliser un fichier `.gitignore` et des variables d'environnement

### Tests

#### Pyramide des tests
```
        /\
       /  \
      / E2E \       ← Peu nombreux, lents (Cypress, Playwright)
     /────────\
    /Integration\   ← Moyennement nombreux (Testcontainers, @SpringBootTest)
   /────────────\
  /  Unit Tests  \  ← Nombreux, rapides (JUnit, Mockito, Jasmine)
 /────────────────\
```

#### Règle des tests (AAA)
```java
@Test
void shouldReturnUserById() {
    // ARRANGE - Préparer les données
    User expectedUser = new User(1L, "Alice", "alice@example.com");
    when(userRepository.findById(1L)).thenReturn(Optional.of(expectedUser));

    // ACT - Exécuter l'action
    User result = userService.getUserById(1L);

    // ASSERT - Vérifier le résultat
    assertThat(result.getName()).isEqualTo("Alice");
}
```

---

## Ressources Complémentaires

### Documentation Officielle
- [Java 17 Documentation](https://docs.oracle.com/en/java/javase/17/)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Angular Documentation](https://angular.dev/)
- [NgRx Documentation](https://ngrx.io/docs)
- [Docker Documentation](https://docs.docker.com/)

### Livres Recommandés
- "Clean Code" - Robert C. Martin
- "Effective Java" - Joshua Bloch
- "Spring Boot in Action" - Craig Walls
- "Angular Development with TypeScript" - Yakov Fain

### Communautés
- [Stack Overflow](https://stackoverflow.com)
- [Baeldung](https://www.baeldung.com) (Java/Spring)
- [Angular Blog](https://blog.angular.io/)
- [Dev.to](https://dev.to)

---

*Programme conçu pour une montée en compétences progressive et professionnelle. Bonne formation !*
