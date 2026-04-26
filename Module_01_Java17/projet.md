# Module 01 - Projet Pratique : Gestionnaire de Bibliothèque en Console

> **Module** : 01 | **Difficulté** : Intermédiaire | **Durée estimée** : 6 à 8 heures

---

## Description du Projet

Vous allez développer un **Gestionnaire de Bibliothèque** en ligne de commande (console) en Java 17. Cette application permettra de gérer un catalogue de livres, des auteurs, et des emprunts par des membres.

Ce projet mobilise **tous les concepts** du Module 01 :
- **Records** pour les modèles de données immuables
- **Sealed Classes** pour les types d'événements
- **Pattern Matching** pour le traitement des événements
- **Switch Expressions** pour la logique de branchement
- **Streams API** pour les recherches et statistiques
- **Optional** pour la gestion des valeurs nullables
- **Generics** pour les composants réutilisables
- **Exceptions personnalisées** pour la gestion des erreurs métier
- **Lambdas et interfaces fonctionnelles** pour les callbacks et filtres
- **Collections** pour le stockage des données

---

## Architecture du Projet

```
bibliotheque/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── formation/
│                   └── bibliotheque/
│                       ├── Main.java                    ← Point d'entrée
│                       ├── model/
│                       │   ├── Auteur.java              ← Record
│                       │   ├── Livre.java               ← Record
│                       │   ├── Membre.java              ← Record
│                       │   ├── Emprunt.java             ← Record
│                       │   └── StatutEmprunt.java       ← Enum
│                       ├── event/
│                       │   └── EvenementBibliotheque.java ← Sealed Interface
│                       ├── exception/
│                       │   ├── BibliothequeException.java
│                       │   ├── LivreNonDisponibleException.java
│                       │   ├── LivreNotFoundException.java
│                       │   ├── MembreNotFoundException.java
│                       │   └── LimiteEmpruntsException.java
│                       ├── repository/
│                       │   ├── Repository.java          ← Interface Générique
│                       │   ├── LivreRepository.java
│                       │   ├── MembreRepository.java
│                       │   └── EmpruntRepository.java
│                       ├── service/
│                       │   ├── LivreService.java
│                       │   ├── MembreService.java
│                       │   └── EmpruntService.java
│                       └── ui/
│                           └── ConsoleUI.java           ← Interface utilisateur
├── pom.xml
└── README.md
```

---

## Spécifications Détaillées

### Modèles de Données

#### Livre
- **ISBN** (String, format : XXX-X-XX-XXXXXX-X) - Identifiant unique
- **Titre** (String, obligatoire, non vide)
- **Auteur** (Auteur, obligatoire)
- **Genre** (String : Roman, Science-Fiction, Policier, Histoire, Technique, etc.)
- **Année de publication** (int, entre 1000 et l'année courante)
- **Nombre d'exemplaires total** (int, >= 1)
- **Nombre d'exemplaires disponibles** (int, entre 0 et total)

#### Auteur
- **ID** (Long, auto-incrémenté)
- **Prénom** (String, obligatoire)
- **Nom** (String, obligatoire)
- **Nationalité** (String, optionnel)
- **Biographie** (String, optionnel, max 1000 caractères)

#### Membre
- **Numéro adhérent** (String, format : MBR-XXXXX) - Identifiant unique
- **Prénom** (String, obligatoire)
- **Nom** (String, obligatoire)
- **Email** (String, obligatoire, format valide)
- **Date d'inscription** (LocalDate)
- **Actif** (boolean, default : true)
- **Limite d'emprunts** (int, default : 3)

#### Emprunt
- **ID** (Long, auto-incrémenté)
- **Livre** (Livre, obligatoire)
- **Membre** (Membre, obligatoire)
- **Date d'emprunt** (LocalDate, default : aujourd'hui)
- **Date de retour prévue** (LocalDate, default : emprunt + 14 jours)
- **Date de retour effective** (LocalDate, nullable)
- **Statut** (StatutEmprunt : EN_COURS, RENDU, EN_RETARD)

### Règles Métier

1. Un livre ne peut être emprunté que si `exemplairesDisponibles > 0`
2. Un membre ne peut pas avoir plus de `limitéEmprunts` emprunts EN_COURS simultanément
3. Un membre inactif ne peut pas emprunter
4. La date de retour prévue = date d'emprunt + 14 jours
5. Un emprunt passe EN_RETARD automatiquement si `dateRetourPrévue < aujourd'hui && statut == EN_COURS`
6. Lors d'un retour, `exemplairesDisponibles` est incrémenté

### Fonctionnalités Requises

#### Gestion des Livres
- Ajouter un livre (avec validation ISBN, titre, auteur)
- Rechercher par titre (partiel, insensible à la casse)
- Rechercher par auteur (nom ou prénom)
- Rechercher par genre
- Lister tous les livres disponibles
- Afficher le détail d'un livre (avec historique des emprunts)

#### Gestion des Membres
- Ajouter un membre
- Désactiver un membre
- Voir les emprunts en cours d'un membre
- Lister les membres avec des emprunts en retard

#### Gestion des Emprunts
- Enregistrer un emprunt
- Enregistrer un retour
- Prolonger un emprunt (+ 7 jours, max 1 prolongation)
- Lister les emprunts en retard
- Historique complet d'un livre

#### Statistiques
- Top 5 des livres les plus empruntés
- Taux d'occupation (emprunts actuels / total exemplaires)
- Membres les plus actifs
- Genre le plus populaire

---

## Code Complet du Projet

### pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.formation</groupId>
    <artifactId>bibliotheque</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- Tests -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.1</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.assertj</groupId>
            <artifactId>assertj-core</artifactId>
            <version>3.24.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.2</version>
            </plugin>
            <!-- Plugin pour exécuter l'application -->
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.1.1</version>
                <configuration>
                    <mainClass>com.formation.bibliotheque.Main</mainClass>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

### Modèles (Records)

```java
// ===== Auteur.java =====
package com.formation.bibliotheque.model;

import java.util.Objects;

/**
 * Représente un auteur de livre.
 * Utilise un Record Java 17 pour l'immutabilité et l'élimination du boilerplate.
 */
public record Auteur(
    Long id,
    String prenom,
    String nom,
    String nationalite,
    String biographie
) {
    // Constructeur compact avec validation
    public Auteur {
        Objects.requireNonNull(id, "L'ID ne peut pas être null");
        if (prenom == null || prenom.isBlank()) {
            throw new IllegalArgumentException("Le prénom de l'auteur est obligatoire");
        }
        if (nom == null || nom.isBlank()) {
            throw new IllegalArgumentException("Le nom de l'auteur est obligatoire");
        }
        if (biographie != null && biographie.length() > 1000) {
            throw new IllegalArgumentException("La biographie ne peut pas dépasser 1000 caractères");
        }
        // Normalisation
        prenom = prenom.trim();
        nom = nom.trim();
    }

    // Constructeur simplifié (sans nationalité ni biographie)
    public Auteur(Long id, String prenom, String nom) {
        this(id, prenom, nom, null, null);
    }

    // Méthode utilitaire : Nom complet
    public String nomComplet() {
        return prenom + " " + nom;
    }

    // Factory method
    public static Auteur creer(Long id, String prenom, String nom) {
        return new Auteur(id, prenom, nom);
    }
}
```

```java
// ===== Livre.java =====
package com.formation.bibliotheque.model;

import java.util.Objects;
import java.time.Year;

/**
 * Représente un livre dans la bibliothèque.
 * Les exemplaires disponibles sont mutables via des méthodes de domaine
 * qui créent une nouvelle instance (pattern immuable).
 */
public record Livre(
    String isbn,
    String titre,
    Auteur auteur,
    String genre,
    int anneePublication,
    int exemplairesTotal,
    int exemplairesDisponibles
) {
    private static final int ANNEE_MINIMUM = 1000;

    // Constructeur compact avec validation
    public Livre {
        // Validation ISBN (format simplifié)
        Objects.requireNonNull(isbn, "L'ISBN est obligatoire");
        if (!isbn.matches("\\d{3}-\\d-\\d{2}-\\d{6}-\\d")) {
            throw new IllegalArgumentException(
                "Format ISBN invalide. Attendu : XXX-X-XX-XXXXXX-X, reçu : " + isbn);
        }

        // Validation titre
        if (titre == null || titre.isBlank()) {
            throw new IllegalArgumentException("Le titre est obligatoire");
        }

        // Validation auteur
        Objects.requireNonNull(auteur, "L'auteur est obligatoire");

        // Validation genre
        if (genre == null || genre.isBlank()) {
            throw new IllegalArgumentException("Le genre est obligatoire");
        }

        // Validation année
        int anneeActuelle = Year.now().getValue();
        if (anneePublication < ANNEE_MINIMUM || anneePublication > anneeActuelle) {
            throw new IllegalArgumentException(
                "Année de publication invalide : " + anneePublication +
                " (doit être entre " + ANNEE_MINIMUM + " et " + anneeActuelle + ")");
        }

        // Validation exemplaires
        if (exemplairesTotal < 1) {
            throw new IllegalArgumentException("Un livre doit avoir au moins 1 exemplaire");
        }
        if (exemplairesDisponibles < 0 || exemplairesDisponibles > exemplairesTotal) {
            throw new IllegalArgumentException(
                "Exemplaires disponibles invalides : " + exemplairesDisponibles);
        }

        // Normalisation
        titre = titre.trim();
        genre = genre.trim();
    }

    // Constructeur simplifié (tous les exemplaires disponibles)
    public Livre(String isbn, String titre, Auteur auteur, String genre, int anneePublication, int exemplaires) {
        this(isbn, titre, auteur, genre, anneePublication, exemplaires, exemplaires);
    }

    // Vérifier la disponibilité
    public boolean estDisponible() {
        return exemplairesDisponibles > 0;
    }

    // Emprunter un exemplaire (retourne un nouveau Livre avec 1 exemplaire en moins)
    // Pattern immutable : ne modifie pas this, crée une nouvelle instance
    public Livre emprunter() {
        if (!estDisponible()) {
            throw new IllegalStateException("Aucun exemplaire disponible pour : " + titre);
        }
        return new Livre(isbn, titre, auteur, genre, anneePublication,
                         exemplairesTotal, exemplairesDisponibles - 1);
    }

    // Retourner un exemplaire (retourne un nouveau Livre avec 1 exemplaire en plus)
    public Livre retourner() {
        if (exemplairesDisponibles >= exemplairesTotal) {
            throw new IllegalStateException("Tous les exemplaires sont déjà disponibles pour : " + titre);
        }
        return new Livre(isbn, titre, auteur, genre, anneePublication,
                         exemplairesTotal, exemplairesDisponibles + 1);
    }

    // Affichage formaté
    public String résumé() {
        return String.format("📚 [%s] \"%s\" de %s (%d) - Genre: %s - Disponibles: %d/%d",
            isbn, titre, auteur.nomComplet(), anneePublication, genre,
            exemplairesDisponibles, exemplairesTotal);
    }
}
```

```java
// ===== Membre.java =====
package com.formation.bibliotheque.model;

import java.time.LocalDate;
import java.util.Objects;
import java.util.regex.Pattern;

/**
 * Représente un membre de la bibliothèque.
 */
public record Membre(
    String numeroAdherent,
    String prenom,
    String nom,
    String email,
    LocalDate dateInscription,
    boolean actif,
    int limiteEmprunts
) {
    // Constantes de validation
    private static final Pattern PATTERN_NUMERO = Pattern.compile("MBR-\\d{5}");
    private static final Pattern PATTERN_EMAIL   = Pattern.compile("^[^@]+@[^@]+\\.[^@]+$");
    private static final int LIMITE_PAR_DEFAUT = 3;
    private static final int LIMITE_MAXIMUM = 10;

    // Constructeur compact
    public Membre {
        Objects.requireNonNull(numeroAdherent, "Le numéro adhérent est obligatoire");
        if (!PATTERN_NUMERO.matcher(numeroAdherent).matches()) {
            throw new IllegalArgumentException(
                "Format numéro adhérent invalide. Attendu : MBR-XXXXX, reçu : " + numeroAdherent);
        }
        if (prenom == null || prenom.isBlank()) {
            throw new IllegalArgumentException("Le prénom est obligatoire");
        }
        if (nom == null || nom.isBlank()) {
            throw new IllegalArgumentException("Le nom est obligatoire");
        }
        if (email == null || !PATTERN_EMAIL.matcher(email).matches()) {
            throw new IllegalArgumentException("Email invalide : " + email);
        }
        Objects.requireNonNull(dateInscription, "La date d'inscription est obligatoire");
        if (limiteEmprunts < 1 || limiteEmprunts > LIMITE_MAXIMUM) {
            throw new IllegalArgumentException(
                "Limite d'emprunts invalide : " + limiteEmprunts +
                " (doit être entre 1 et " + LIMITE_MAXIMUM + ")");
        }

        prenom = prenom.trim();
        nom = nom.trim();
        email = email.toLowerCase().trim();
    }

    // Constructeur simplifié (avec valeurs par défaut)
    public Membre(String numeroAdherent, String prenom, String nom, String email) {
        this(numeroAdherent, prenom, nom, email,
             LocalDate.now(), true, LIMITE_PAR_DEFAUT);
    }

    // Nom complet
    public String nomComplet() {
        return prenom + " " + nom;
    }

    // Désactiver le membre (retourne une nouvelle instance)
    public Membre désactiver() {
        return new Membre(numeroAdherent, prenom, nom, email,
                          dateInscription, false, limiteEmprunts);
    }

    // Affichage formaté
    public String résumé() {
        String statut = actif ? "Actif" : "Inactif";
        return String.format("👤 [%s] %s - %s (%s) - Limite: %d",
            numeroAdherent, nomComplet(), email, statut, limiteEmprunts);
    }
}
```

```java
// ===== StatutEmprunt.java =====
package com.formation.bibliotheque.model;

/**
 * Statut d'un emprunt.
 */
public enum StatutEmprunt {
    EN_COURS("En cours"),
    RENDU("Rendu"),
    EN_RETARD("En retard");

    private final String libellé;

    StatutEmprunt(String libellé) {
        this.libellé = libellé;
    }

    public String getLibellé() { return libellé; }

    @Override
    public String toString() { return libellé; }
}
```

```java
// ===== Emprunt.java =====
package com.formation.bibliotheque.model;

import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.Objects;

/**
 * Représente un emprunt de livre par un membre.
 */
public record Emprunt(
    Long id,
    Livre livre,
    Membre membre,
    LocalDate dateEmprunt,
    LocalDate dateRetourPrévue,
    LocalDate dateRetourEffective,
    StatutEmprunt statut,
    boolean prolongé
) {
    private static final int DURÉE_EMPRUNT_JOURS = 14;
    private static final int DURÉE_PROLONGATION_JOURS = 7;

    // Constructeur compact
    public Emprunt {
        Objects.requireNonNull(id, "L'ID est obligatoire");
        Objects.requireNonNull(livre, "Le livre est obligatoire");
        Objects.requireNonNull(membre, "Le membre est obligatoire");
        Objects.requireNonNull(dateEmprunt, "La date d'emprunt est obligatoire");
        Objects.requireNonNull(dateRetourPrévue, "La date de retour prévue est obligatoire");
        Objects.requireNonNull(statut, "Le statut est obligatoire");

        if (dateRetourPrévue.isBefore(dateEmprunt)) {
            throw new IllegalArgumentException(
                "La date de retour prévue doit être après la date d'emprunt");
        }
    }

    // Constructeur simplifié (nouvel emprunt)
    public Emprunt(Long id, Livre livre, Membre membre) {
        this(id, livre, membre,
             LocalDate.now(),
             LocalDate.now().plusDays(DURÉE_EMPRUNT_JOURS),
             null,
             StatutEmprunt.EN_COURS,
             false);
    }

    // Calculer le statut réel (en tenant compte de la date)
    public StatutEmprunt calculerStatut() {
        if (dateRetourEffective != null) return StatutEmprunt.RENDU;
        if (LocalDate.now().isAfter(dateRetourPrévue)) return StatutEmprunt.EN_RETARD;
        return StatutEmprunt.EN_COURS;
    }

    // Enregistrer le retour
    public Emprunt enregistrerRetour() {
        if (statut == StatutEmprunt.RENDU) {
            throw new IllegalStateException("Cet emprunt est déjà clos");
        }
        return new Emprunt(id, livre, membre, dateEmprunt, dateRetourPrévue,
                           LocalDate.now(), StatutEmprunt.RENDU, prolongé);
    }

    // Prolonger l'emprunt
    public Emprunt prolonger() {
        if (prolongé) {
            throw new IllegalStateException("Cet emprunt a déjà été prolongé");
        }
        if (statut == StatutEmprunt.RENDU) {
            throw new IllegalStateException("Impossible de prolonger un emprunt clos");
        }
        LocalDate nouvelleDate = dateRetourPrévue.plusDays(DURÉE_PROLONGATION_JOURS);
        return new Emprunt(id, livre, membre, dateEmprunt, nouvelleDate,
                           null, StatutEmprunt.EN_COURS, true);
    }

    // Calculer les jours de retard
    public long joursDeRetard() {
        if (calculerStatut() != StatutEmprunt.EN_RETARD) return 0;
        LocalDate dateRef = dateRetourEffective != null ? dateRetourEffective : LocalDate.now();
        return ChronoUnit.DAYS.between(dateRetourPrévue, dateRef);
    }

    // Vérifier si en retard
    public boolean estEnRetard() {
        return calculerStatut() == StatutEmprunt.EN_RETARD;
    }

    // Affichage formaté
    public String résumé() {
        String retour = dateRetourEffective != null
            ? "Retourné le " + dateRetourEffective
            : "Retour prévu le " + dateRetourPrévue;

        String retardInfo = estEnRetard()
            ? String.format(" ⚠️ EN RETARD DE %d JOURS", joursDeRetard())
            : "";

        return String.format("📋 [%d] \"%s\" emprunté par %s le %s - %s%s",
            id, livre.titre(), membre.nomComplet(), dateEmprunt, retour, retardInfo);
    }
}
```

---

### Événements (Sealed Interface)

```java
// ===== EvenementBibliotheque.java =====
package com.formation.bibliotheque.event;

import com.formation.bibliotheque.model.*;
import java.time.LocalDateTime;

/**
 * Hiérarchie scellée des événements de la bibliothèque.
 * Utilise les Sealed Classes de Java 17.
 */
public sealed interface EvenementBibliotheque
    permits EvenementBibliotheque.LivreAjouté,
            EvenementBibliotheque.LivreEmprunté,
            EvenementBibliotheque.LivreRetourné,
            EvenementBibliotheque.MembreInscrit,
            EvenementBibliotheque.MembreDésactivé,
            EvenementBibliotheque.EmpruntProlongé {

    // Propriété commune à tous les événements
    LocalDateTime horodatage();

    // Chaque type d'événement est un Record immuable

    record LivreAjouté(Livre livre, LocalDateTime horodatage)
        implements EvenementBibliotheque {
        public LivreAjouté(Livre livre) {
            this(livre, LocalDateTime.now());
        }
    }

    record LivreEmprunté(Emprunt emprunt, LocalDateTime horodatage)
        implements EvenementBibliotheque {
        public LivreEmprunté(Emprunt emprunt) {
            this(emprunt, LocalDateTime.now());
        }
    }

    record LivreRetourné(Emprunt emprunt, LocalDateTime horodatage)
        implements EvenementBibliotheque {
        public LivreRetourné(Emprunt emprunt) {
            this(emprunt, LocalDateTime.now());
        }
    }

    record MembreInscrit(Membre membre, LocalDateTime horodatage)
        implements EvenementBibliotheque {
        public MembreInscrit(Membre membre) {
            this(membre, LocalDateTime.now());
        }
    }

    record MembreDésactivé(Membre membre, LocalDateTime horodatage)
        implements EvenementBibliotheque {
        public MembreDésactivé(Membre membre) {
            this(membre, LocalDateTime.now());
        }
    }

    record EmpruntProlongé(Emprunt emprunt, LocalDateTime horodatage)
        implements EvenementBibliotheque {
        public EmpruntProlongé(Emprunt emprunt) {
            this(emprunt, LocalDateTime.now());
        }
    }

    // Méthode statique : décrire un événement (utilise Pattern Matching + Switch)
    static String décrire(EvenementBibliotheque événement) {
        return switch (événement) {
            case LivreAjouté e ->
                String.format("[%s] LIVRE AJOUTÉ : \"%s\" (%s)",
                    e.horodatage(), e.livre().titre(), e.livre().isbn());

            case LivreEmprunté e ->
                String.format("[%s] EMPRUNT : \"%s\" par %s",
                    e.horodatage(), e.emprunt().livre().titre(),
                    e.emprunt().membre().nomComplet());

            case LivreRetourné e ->
                String.format("[%s] RETOUR : \"%s\" par %s (retard: %d jours)",
                    e.horodatage(), e.emprunt().livre().titre(),
                    e.emprunt().membre().nomComplet(), e.emprunt().joursDeRetard());

            case MembreInscrit e ->
                String.format("[%s] NOUVEAU MEMBRE : %s (%s)",
                    e.horodatage(), e.membre().nomComplet(), e.membre().email());

            case MembreDésactivé e ->
                String.format("[%s] MEMBRE DÉSACTIVÉ : %s",
                    e.horodatage(), e.membre().nomComplet());

            case EmpruntProlongé e ->
                String.format("[%s] PROLONGATION : \"%s\" par %s → %s",
                    e.horodatage(), e.emprunt().livre().titre(),
                    e.emprunt().membre().nomComplet(), e.emprunt().dateRetourPrévue());
            // Pas de default : le compilateur vérifie l'exhaustivité !
        };
    }
}
```

---

### Exceptions Personnalisées

```java
// ===== BibliothequeException.java =====
package com.formation.bibliotheque.exception;

/**
 * Exception de base pour toutes les erreurs métier de la bibliothèque.
 */
public class BibliothequeException extends RuntimeException {
    private final String code;

    public BibliothequeException(String code, String message) {
        super(message);
        this.code = code;
    }

    public BibliothequeException(String code, String message, Throwable cause) {
        super(message, cause);
        this.code = code;
    }

    public String getCode() { return code; }

    @Override
    public String toString() {
        return "[" + code + "] " + getMessage();
    }
}
```

```java
// ===== LivreNotFoundException.java =====
package com.formation.bibliotheque.exception;

public class LivreNotFoundException extends BibliothequeException {
    public LivreNotFoundException(String isbn) {
        super("LIVRE_NON_TROUVE", "Aucun livre trouvé avec l'ISBN : " + isbn);
    }
}

// ===== LivreNonDisponibleException.java =====
package com.formation.bibliotheque.exception;

public class LivreNonDisponibleException extends BibliothequeException {
    public LivreNonDisponibleException(String titre) {
        super("LIVRE_NON_DISPONIBLE",
              "Le livre \"" + titre + "\" n'a aucun exemplaire disponible");
    }
}

// ===== MembreNotFoundException.java =====
package com.formation.bibliotheque.exception;

public class MembreNotFoundException extends BibliothequeException {
    public MembreNotFoundException(String numeroAdherent) {
        super("MEMBRE_NON_TROUVE",
              "Aucun membre trouvé avec le numéro : " + numeroAdherent);
    }
}

// ===== LimiteEmpruntsException.java =====
package com.formation.bibliotheque.exception;

public class LimiteEmpruntsException extends BibliothequeException {
    public LimiteEmpruntsException(String membreNom, int limite) {
        super("LIMITE_EMPRUNTS_ATTEINTE",
              String.format("Le membre %s a atteint sa limite de %d emprunt(s) simultané(s)",
                            membreNom, limite));
    }
}

// ===== MembreInactifException.java =====
package com.formation.bibliotheque.exception;

public class MembreInactifException extends BibliothequeException {
    public MembreInactifException(String membreNom) {
        super("MEMBRE_INACTIF",
              "Le membre " + membreNom + " est inactif et ne peut pas emprunter");
    }
}
```

---

### Repository Générique (Generics)

```java
// ===== Repository.java =====
package com.formation.bibliotheque.repository;

import java.util.List;
import java.util.Optional;
import java.util.function.Predicate;

/**
 * Interface générique de repository.
 * Utilise les Generics pour être réutilisable.
 * @param <T> Le type d'entité stockée
 * @param <ID> Le type de l'identifiant
 */
public interface Repository<T, ID> {
    // Sauvegarder (créer ou mettre à jour)
    T sauvegarder(T entité);

    // Trouver par identifiant
    Optional<T> trouverParId(ID id);

    // Lister tous les éléments
    List<T> trouverTous();

    // Supprimer par identifiant
    boolean supprimer(ID id);

    // Compter le total
    long compter();

    // Vérifier l'existence
    boolean existe(ID id);

    // Trouver selon un critère générique
    default List<T> trouverParCritère(Predicate<T> critère) {
        return trouverTous().stream()
            .filter(critère)
            .toList();
    }
}
```

```java
// ===== LivreRepository.java =====
package com.formation.bibliotheque.repository;

import com.formation.bibliotheque.model.Livre;
import java.util.*;
import java.util.concurrent.atomic.AtomicLong;
import java.util.stream.Collectors;

/**
 * Repository en mémoire pour les livres.
 * Dans un vrai projet, ceci serait remplacé par Spring Data JPA.
 */
public class LivreRepository implements Repository<Livre, String> {

    // Stockage en mémoire : Map<ISBN, Livre>
    private final Map<String, Livre> stockage = new HashMap<>();

    @Override
    public Livre sauvegarder(Livre livre) {
        stockage.put(livre.isbn(), livre);
        return livre;
    }

    @Override
    public Optional<Livre> trouverParId(String isbn) {
        return Optional.ofNullable(stockage.get(isbn));
    }

    @Override
    public List<Livre> trouverTous() {
        return new ArrayList<>(stockage.values());
    }

    @Override
    public boolean supprimer(String isbn) {
        return stockage.remove(isbn) != null;
    }

    @Override
    public long compter() {
        return stockage.size();
    }

    @Override
    public boolean existe(String isbn) {
        return stockage.containsKey(isbn);
    }

    // Méthodes spécifiques aux livres

    public List<Livre> rechercherParTitre(String motCle) {
        String motCleNormalisé = motCle.toLowerCase().trim();
        return trouverTous().stream()
            .filter(l -> l.titre().toLowerCase().contains(motCleNormalisé))
            .sorted(Comparator.comparing(Livre::titre))
            .toList();
    }

    public List<Livre> rechercherParAuteur(String nomAuteur) {
        String nomNormalisé = nomAuteur.toLowerCase().trim();
        return trouverTous().stream()
            .filter(l -> l.auteur().nomComplet().toLowerCase().contains(nomNormalisé))
            .sorted(Comparator.comparing(Livre::titre))
            .toList();
    }

    public List<Livre> rechercherParGenre(String genre) {
        return trouverTous().stream()
            .filter(l -> l.genre().equalsIgnoreCase(genre.trim()))
            .sorted(Comparator.comparing(Livre::titre))
            .toList();
    }

    public List<Livre> trouverDisponibles() {
        return trouverTous().stream()
            .filter(Livre::estDisponible)
            .sorted(Comparator.comparing(Livre::titre))
            .toList();
    }

    public Map<String, Long> compterParGenre() {
        return trouverTous().stream()
            .collect(Collectors.groupingBy(Livre::genre, Collectors.counting()));
    }
}
```

```java
// ===== MembreRepository.java =====
package com.formation.bibliotheque.repository;

import com.formation.bibliotheque.model.Membre;
import java.util.*;

public class MembreRepository implements Repository<Membre, String> {

    private final Map<String, Membre> stockage = new HashMap<>();

    @Override
    public Membre sauvegarder(Membre membre) {
        stockage.put(membre.numeroAdherent(), membre);
        return membre;
    }

    @Override
    public Optional<Membre> trouverParId(String numeroAdherent) {
        return Optional.ofNullable(stockage.get(numeroAdherent));
    }

    @Override
    public List<Membre> trouverTous() {
        return new ArrayList<>(stockage.values());
    }

    @Override
    public boolean supprimer(String numeroAdherent) {
        return stockage.remove(numeroAdherent) != null;
    }

    @Override
    public long compter() { return stockage.size(); }

    @Override
    public boolean existe(String numeroAdherent) {
        return stockage.containsKey(numeroAdherent);
    }

    public Optional<Membre> trouverParEmail(String email) {
        return trouverTous().stream()
            .filter(m -> m.email().equalsIgnoreCase(email.trim()))
            .findFirst();
    }

    public List<Membre> trouverActifs() {
        return trouverParCritère(Membre::actif);
    }
}
```

```java
// ===== EmpruntRepository.java =====
package com.formation.bibliotheque.repository;

import com.formation.bibliotheque.model.*;
import java.util.*;
import java.util.concurrent.atomic.AtomicLong;

public class EmpruntRepository implements Repository<Emprunt, Long> {

    private final Map<Long, Emprunt> stockage = new HashMap<>();
    private final AtomicLong séquence = new AtomicLong(1);

    // Générer un nouvel ID auto-incrémenté
    public Long prochainId() {
        return séquence.getAndIncrement();
    }

    @Override
    public Emprunt sauvegarder(Emprunt emprunt) {
        stockage.put(emprunt.id(), emprunt);
        return emprunt;
    }

    @Override
    public Optional<Emprunt> trouverParId(Long id) {
        return Optional.ofNullable(stockage.get(id));
    }

    @Override
    public List<Emprunt> trouverTous() {
        return new ArrayList<>(stockage.values());
    }

    @Override
    public boolean supprimer(Long id) {
        return stockage.remove(id) != null;
    }

    @Override
    public long compter() { return stockage.size(); }

    @Override
    public boolean existe(Long id) { return stockage.containsKey(id); }

    // Méthodes spécifiques

    public List<Emprunt> trouverParMembre(String numeroAdherent) {
        return trouverTous().stream()
            .filter(e -> e.membre().numeroAdherent().equals(numeroAdherent))
            .sorted(Comparator.comparing(Emprunt::dateEmprunt).reversed())
            .toList();
    }

    public List<Emprunt> trouverEmpruntsEnCours(String numeroAdherent) {
        return trouverParMembre(numeroAdherent).stream()
            .filter(e -> e.calculerStatut() != StatutEmprunt.RENDU)
            .toList();
    }

    public List<Emprunt> trouverParLivre(String isbn) {
        return trouverTous().stream()
            .filter(e -> e.livre().isbn().equals(isbn))
            .sorted(Comparator.comparing(Emprunt::dateEmprunt).reversed())
            .toList();
    }

    public List<Emprunt> trouverEnRetard() {
        return trouverTous().stream()
            .filter(Emprunt::estEnRetard)
            .sorted(Comparator.comparingLong(Emprunt::joursDeRetard).reversed())
            .toList();
    }

    public long compterEmpruntsActifsParMembre(String numeroAdherent) {
        return trouverEmpruntsEnCours(numeroAdherent).size();
    }
}
```

---

### Services Métier

```java
// ===== EmpruntService.java =====
package com.formation.bibliotheque.service;

import com.formation.bibliotheque.event.EvenementBibliotheque;
import com.formation.bibliotheque.exception.*;
import com.formation.bibliotheque.model.*;
import com.formation.bibliotheque.repository.*;

import java.util.*;
import java.util.function.Consumer;

/**
 * Service principal gérant la logique métier des emprunts.
 * Utilise l'injection de dépendances par constructeur.
 */
public class EmpruntService {

    private final LivreRepository livreRepo;
    private final MembreRepository membreRepo;
    private final EmpruntRepository empruntRepo;

    // Journal des événements (Observer Pattern simplifié)
    private final List<Consumer<EvenementBibliotheque>> observateurs = new ArrayList<>();

    public EmpruntService(LivreRepository livreRepo,
                          MembreRepository membreRepo,
                          EmpruntRepository empruntRepo) {
        this.livreRepo = livreRepo;
        this.membreRepo = membreRepo;
        this.empruntRepo = empruntRepo;
    }

    // Abonner un observateur aux événements
    public void abonner(Consumer<EvenementBibliotheque> observateur) {
        observateurs.add(observateur);
    }

    // Publier un événement à tous les observateurs
    private void publier(EvenementBibliotheque événement) {
        observateurs.forEach(obs -> obs.accept(événement));
    }

    /**
     * Emprunter un livre.
     * @param isbn ISBN du livre
     * @param numeroAdherent Numéro de l'adhérent
     * @return L'emprunt créé
     * @throws LivreNotFoundException si le livre n'existe pas
     * @throws LivreNonDisponibleException si aucun exemplaire disponible
     * @throws MembreNotFoundException si le membre n'existe pas
     * @throws MembreInactifException si le membre est inactif
     * @throws LimiteEmpruntsException si la limite est atteinte
     */
    public Emprunt emprunter(String isbn, String numeroAdherent) {
        // 1. Récupérer le livre
        Livre livre = livreRepo.trouverParId(isbn)
            .orElseThrow(() -> new LivreNotFoundException(isbn));

        // 2. Vérifier la disponibilité
        if (!livre.estDisponible()) {
            throw new LivreNonDisponibleException(livre.titre());
        }

        // 3. Récupérer le membre
        Membre membre = membreRepo.trouverParId(numeroAdherent)
            .orElseThrow(() -> new MembreNotFoundException(numeroAdherent));

        // 4. Vérifier que le membre est actif
        if (!membre.actif()) {
            throw new MembreInactifException(membre.nomComplet());
        }

        // 5. Vérifier la limite d'emprunts
        long nbEmpruntsActifs = empruntRepo.compterEmpruntsActifsParMembre(numeroAdherent);
        if (nbEmpruntsActifs >= membre.limiteEmprunts()) {
            throw new LimiteEmpruntsException(membre.nomComplet(), membre.limiteEmprunts());
        }

        // 6. Créer l'emprunt
        Long idEmprunt = empruntRepo.prochainId();
        Emprunt emprunt = new Emprunt(idEmprunt, livre, membre);

        // 7. Décrémenter les exemplaires disponibles
        Livre livreMisAJour = livre.emprunter();
        livreRepo.sauvegarder(livreMisAJour);

        // 8. Sauvegarder l'emprunt
        Emprunt empruntSauvegardé = empruntRepo.sauvegarder(emprunt);

        // 9. Publier l'événement
        publier(new EvenementBibliotheque.LivreEmprunté(empruntSauvegardé));

        return empruntSauvegardé;
    }

    /**
     * Retourner un livre.
     */
    public Emprunt retourner(Long idEmprunt) {
        // 1. Récupérer l'emprunt
        Emprunt emprunt = empruntRepo.trouverParId(idEmprunt)
            .orElseThrow(() -> new BibliothequeException(
                "EMPRUNT_NON_TROUVE", "Emprunt " + idEmprunt + " non trouvé"));

        // 2. Vérifier qu'il n'est pas déjà retourné
        if (emprunt.statut() == StatutEmprunt.RENDU) {
            throw new BibliothequeException(
                "EMPRUNT_DEJA_RENDU", "L'emprunt " + idEmprunt + " est déjà clos");
        }

        // 3. Enregistrer le retour
        Emprunt empruntRetourné = emprunt.enregistrerRetour();
        empruntRepo.sauvegarder(empruntRetourné);

        // 4. Incrémenter les exemplaires disponibles
        livreRepo.trouverParId(emprunt.livre().isbn())
            .map(Livre::retourner)
            .ifPresent(livreRepo::sauvegarder);

        // 5. Publier l'événement
        publier(new EvenementBibliotheque.LivreRetourné(empruntRetourné));

        return empruntRetourné;
    }

    /**
     * Prolonger un emprunt.
     */
    public Emprunt prolonger(Long idEmprunt) {
        Emprunt emprunt = empruntRepo.trouverParId(idEmprunt)
            .orElseThrow(() -> new BibliothequeException(
                "EMPRUNT_NON_TROUVE", "Emprunt " + idEmprunt + " non trouvé"));

        Emprunt empruntProlongé = emprunt.prolonger();
        empruntRepo.sauvegarder(empruntProlongé);

        publier(new EvenementBibliotheque.EmpruntProlongé(empruntProlongé));

        return empruntProlongé;
    }

    // Statistiques

    public Map<String, Long> statistiquesLivresParEmprunts() {
        Map<String, Long> stats = new java.util.LinkedHashMap<>();
        empruntRepo.trouverTous().stream()
            .collect(java.util.stream.Collectors.groupingBy(
                e -> e.livre().titre(), java.util.stream.Collectors.counting()))
            .entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .limit(5)
            .forEach(entry -> stats.put(entry.getKey(), entry.getValue()));
        return stats;
    }

    public List<Emprunt> trouverEnRetard() {
        return empruntRepo.trouverEnRetard();
    }
}
```

---

### Interface Utilisateur Console

```java
// ===== ConsoleUI.java =====
package com.formation.bibliotheque.ui;

import com.formation.bibliotheque.exception.*;
import com.formation.bibliotheque.model.*;
import com.formation.bibliotheque.service.*;
import com.formation.bibliotheque.repository.*;

import java.util.*;

/**
 * Interface utilisateur en ligne de commande.
 */
public class ConsoleUI {

    private final Scanner scanner = new Scanner(System.in);
    private final LivreService livreService;
    private final MembreService membreService;
    private final EmpruntService empruntService;
    private final LivreRepository livreRepo;

    public ConsoleUI(LivreService livreService,
                     MembreService membreService,
                     EmpruntService empruntService,
                     LivreRepository livreRepo) {
        this.livreService = livreService;
        this.membreService = membreService;
        this.empruntService = empruntService;
        this.livreRepo = livreRepo;
    }

    public void démarrer() {
        System.out.println("╔══════════════════════════════════════╗");
        System.out.println("║   GESTIONNAIRE DE BIBLIOTHÈQUE       ║");
        System.out.println("║   Version 1.0 - Java 17              ║");
        System.out.println("╚══════════════════════════════════════╝");

        boolean continuer = true;
        while (continuer) {
            afficherMenuPrincipal();
            int choix = lireEntier("Votre choix : ");

            continuer = switch (choix) {
                case 1 -> { afficherMenuLivres(); yield true; }
                case 2 -> { afficherMenuMembres(); yield true; }
                case 3 -> { afficherMenuEmprunts(); yield true; }
                case 4 -> { afficherStatistiques(); yield true; }
                case 0 -> { System.out.println("Au revoir !"); yield false; }
                default -> { System.out.println("Choix invalide."); yield true; }
            };
        }
        scanner.close();
    }

    private void afficherMenuPrincipal() {
        System.out.println("\n=== MENU PRINCIPAL ===");
        System.out.println("1. Gestion des livres");
        System.out.println("2. Gestion des membres");
        System.out.println("3. Gestion des emprunts");
        System.out.println("4. Statistiques");
        System.out.println("0. Quitter");
    }

    private void afficherMenuLivres() {
        System.out.println("\n--- GESTION DES LIVRES ---");
        System.out.println("1. Ajouter un livre");
        System.out.println("2. Rechercher par titre");
        System.out.println("3. Rechercher par auteur");
        System.out.println("4. Lister les livres disponibles");
        System.out.println("5. Voir le détail d'un livre");
        System.out.println("0. Retour");

        int choix = lireEntier("Votre choix : ");
        switch (choix) {
            case 1 -> ajouterLivre();
            case 2 -> rechercherParTitre();
            case 3 -> rechercherParAuteur();
            case 4 -> listerDisponibles();
            case 5 -> voirDétailLivre();
        }
    }

    private void ajouterLivre() {
        System.out.println("\n--- AJOUTER UN LIVRE ---");
        try {
            String isbn     = lireTexte("ISBN (format XXX-X-XX-XXXXXX-X) : ");
            String titre    = lireTexte("Titre : ");
            String prenom   = lireTexte("Prénom de l'auteur : ");
            String nom      = lireTexte("Nom de l'auteur : ");
            String genre    = lireTexte("Genre : ");
            int    année    = lireEntier("Année de publication : ");
            int    exemplaires = lireEntier("Nombre d'exemplaires : ");

            Auteur auteur = new Auteur(System.currentTimeMillis(), prenom, nom);
            Livre livre   = new Livre(isbn, titre, auteur, genre, année, exemplaires);
            livreRepo.sauvegarder(livre);

            System.out.println("✅ Livre ajouté avec succès : " + livre.résumé());
        } catch (IllegalArgumentException e) {
            System.out.println("❌ Erreur de validation : " + e.getMessage());
        }
    }

    private void rechercherParTitre() {
        String motCle = lireTexte("Mot-clé dans le titre : ");
        List<Livre> résultats = livreRepo.rechercherParTitre(motCle);
        if (résultats.isEmpty()) {
            System.out.println("Aucun livre trouvé pour : \"" + motCle + "\"");
        } else {
            System.out.println("\n" + résultats.size() + " livre(s) trouvé(s) :");
            résultats.forEach(l -> System.out.println("  " + l.résumé()));
        }
    }

    private void rechercherParAuteur() {
        String auteur = lireTexte("Nom de l'auteur : ");
        List<Livre> résultats = livreRepo.rechercherParAuteur(auteur);
        résultats.forEach(l -> System.out.println("  " + l.résumé()));
    }

    private void listerDisponibles() {
        List<Livre> disponibles = livreRepo.trouverDisponibles();
        System.out.println("\n=== LIVRES DISPONIBLES (" + disponibles.size() + ") ===");
        disponibles.forEach(l -> System.out.println("  " + l.résumé()));
    }

    private void voirDétailLivre() {
        String isbn = lireTexte("ISBN du livre : ");
        livreRepo.trouverParId(isbn).ifPresentOrElse(
            livre -> System.out.println(livre.résumé()),
            () -> System.out.println("Livre non trouvé : " + isbn)
        );
    }

    private void afficherMenuMembres() {
        System.out.println("\n--- GESTION DES MEMBRES ---");
        System.out.println("1. Ajouter un membre");
        System.out.println("2. Désactiver un membre");
        System.out.println("3. Voir les emprunts d'un membre");
        System.out.println("0. Retour");

        int choix = lireEntier("Votre choix : ");
        switch (choix) {
            case 1 -> ajouterMembre();
            case 2 -> désactiverMembre();
            case 3 -> voirEmpruntsMembers();
        }
    }

    private void ajouterMembre() {
        System.out.println("\n--- AJOUTER UN MEMBRE ---");
        try {
            String numéro = lireTexte("Numéro adhérent (MBR-XXXXX) : ");
            String prenom = lireTexte("Prénom : ");
            String nom    = lireTexte("Nom : ");
            String email  = lireTexte("Email : ");

            Membre membre = new Membre(numéro, prenom, nom, email);
            membreService.inscrire(membre);
            System.out.println("✅ Membre ajouté : " + membre.résumé());
        } catch (IllegalArgumentException e) {
            System.out.println("❌ Erreur : " + e.getMessage());
        }
    }

    private void désactiverMembre() {
        String numéro = lireTexte("Numéro adhérent : ");
        try {
            membreService.désactiver(numéro);
            System.out.println("✅ Membre désactivé.");
        } catch (BibliothequeException e) {
            System.out.println("❌ " + e);
        }
    }

    private void voirEmpruntsMembers() {
        String numéro = lireTexte("Numéro adhérent : ");
        // Afficher les emprunts (implémentation dans EmpruntRepository)
        System.out.println("Fonctionnalité à implémenter dans le cadre de l'exercice.");
    }

    private void afficherMenuEmprunts() {
        System.out.println("\n--- GESTION DES EMPRUNTS ---");
        System.out.println("1. Emprunter un livre");
        System.out.println("2. Retourner un livre");
        System.out.println("3. Prolonger un emprunt");
        System.out.println("4. Voir les emprunts en retard");
        System.out.println("0. Retour");

        int choix = lireEntier("Votre choix : ");
        switch (choix) {
            case 1 -> réaliserEmprunt();
            case 2 -> enregistrerRetour();
            case 3 -> prolongerEmprunt();
            case 4 -> voirRetards();
        }
    }

    private void réaliserEmprunt() {
        System.out.println("\n--- EMPRUNTER UN LIVRE ---");
        String isbn   = lireTexte("ISBN du livre : ");
        String numéro = lireTexte("Numéro adhérent : ");
        try {
            Emprunt emprunt = empruntService.emprunter(isbn, numéro);
            System.out.println("✅ Emprunt enregistré : " + emprunt.résumé());
        } catch (BibliothequeException e) {
            System.out.println("❌ " + e);
        }
    }

    private void enregistrerRetour() {
        long idEmprunt = lireEntier("ID de l'emprunt : ");
        try {
            Emprunt retour = empruntService.retourner(idEmprunt);
            String retardInfo = retour.joursDeRetard() > 0
                ? String.format(" (Retard : %d jours)", retour.joursDeRetard())
                : "";
            System.out.println("✅ Retour enregistré." + retardInfo);
        } catch (BibliothequeException e) {
            System.out.println("❌ " + e);
        }
    }

    private void prolongerEmprunt() {
        long idEmprunt = lireEntier("ID de l'emprunt à prolonger : ");
        try {
            Emprunt prolongé = empruntService.prolonger(idEmprunt);
            System.out.println("✅ Emprunt prolongé jusqu'au : " + prolongé.dateRetourPrévue());
        } catch (BibliothequeException e) {
            System.out.println("❌ " + e);
        }
    }

    private void voirRetards() {
        List<Emprunt> retards = empruntService.trouverEnRetard();
        if (retards.isEmpty()) {
            System.out.println("✅ Aucun emprunt en retard !");
        } else {
            System.out.println("\n⚠️ EMPRUNTS EN RETARD (" + retards.size() + ") :");
            retards.forEach(e -> System.out.println("  " + e.résumé()));
        }
    }

    private void afficherStatistiques() {
        System.out.println("\n=== STATISTIQUES ===");
        System.out.println("Total livres : " + livreRepo.compter());
        System.out.println("Livres disponibles : " + livreRepo.trouverDisponibles().size());

        System.out.println("\n--- Top 5 livres les plus empruntés ---");
        empruntService.statistiquesLivresParEmprunts()
            .forEach((titre, nb) -> System.out.printf("  %-40s : %d emprunt(s)%n", titre, nb));

        System.out.println("\n--- Répartition par genre ---");
        livreRepo.compterParGenre()
            .entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .forEach(e -> System.out.printf("  %-20s : %d livre(s)%n", e.getKey(), e.getValue()));
    }

    // Méthodes utilitaires de saisie

    private String lireTexte(String prompt) {
        System.out.print(prompt);
        return scanner.nextLine().trim();
    }

    private int lireEntier(String prompt) {
        while (true) {
            System.out.print(prompt);
            try {
                return Integer.parseInt(scanner.nextLine().trim());
            } catch (NumberFormatException e) {
                System.out.println("Veuillez saisir un nombre entier.");
            }
        }
    }
}
```

---

### Point d'Entrée

```java
// ===== Main.java =====
package com.formation.bibliotheque;

import com.formation.bibliotheque.event.EvenementBibliotheque;
import com.formation.bibliotheque.model.*;
import com.formation.bibliotheque.repository.*;
import com.formation.bibliotheque.service.*;
import com.formation.bibliotheque.ui.ConsoleUI;

/**
 * Point d'entrée de l'application Bibliothèque.
 * Initialise les composants et démarre l'interface utilisateur.
 */
public class Main {

    public static void main(String[] args) {
        // 1. Créer les repositories
        LivreRepository livreRepo    = new LivreRepository();
        MembreRepository membreRepo  = new MembreRepository();
        EmpruntRepository empruntRepo = new EmpruntRepository();

        // 2. Créer les services
        LivreService  livreService  = new LivreService(livreRepo);
        MembreService membreService = new MembreService(membreRepo);
        EmpruntService empruntService = new EmpruntService(livreRepo, membreRepo, empruntRepo);

        // 3. Abonner le journal des événements
        empruntService.abonner(événement -> {
            String description = EvenementBibliotheque.décrire(événement);
            System.out.println("[LOG] " + description);
        });

        // 4. Pré-charger des données de démonstration
        chargerDonnéesDémo(livreRepo, membreRepo);

        // 5. Démarrer l'interface utilisateur
        ConsoleUI ui = new ConsoleUI(livreService, membreService, empruntService, livreRepo);
        ui.démarrer();
    }

    private static void chargerDonnéesDémo(LivreRepository livreRepo, MembreRepository membreRepo) {
        // Auteurs
        Auteur tolkien   = new Auteur(1L, "J.R.R.", "Tolkien", "Britannique", null);
        Auteur martin    = new Auteur(2L, "George R.R.", "Martin", "Américain", null);
        Auteur horstmann = new Auteur(3L, "Cay S.", "Horstmann", "Américain", null);
        Auteur martin2   = new Auteur(4L, "Robert C.", "Martin", "Américain",
                                      "Auteur de Clean Code et des principes SOLID");

        // Livres
        livreRepo.sauvegarder(new Livre("978-2-07-061275-3", "Le Seigneur des Anneaux",
            tolkien, "Fantasy", 1954, 3));
        livreRepo.sauvegarder(new Livre("978-2-07-036024-7", "Le Hobbit",
            tolkien, "Fantasy", 1937, 2));
        livreRepo.sauvegarder(new Livre("978-2-07-036822-9", "A Game of Thrones",
            martin, "Fantasy", 1996, 2));
        livreRepo.sauvegarder(new Livre("978-0-13-468599-1", "Core Java Volume I",
            horstmann, "Technique", 2022, 4));
        livreRepo.sauvegarder(new Livre("978-0-13-235088-4", "Clean Code",
            martin2, "Technique", 2008, 5));

        // Membres
        membreRepo.sauvegarder(new Membre("MBR-00001", "Alice", "Dupont", "alice@exemple.com"));
        membreRepo.sauvegarder(new Membre("MBR-00002", "Bob", "Martin", "bob@exemple.com"));
        membreRepo.sauvegarder(new Membre("MBR-00003", "Claire", "Petit", "claire@exemple.com"));

        System.out.println("✅ Données de démonstration chargées.");
        System.out.println("   " + livreRepo.compter() + " livres, " + membreRepo.compter() + " membres.\n");
    }
}
```

---

## Critères d'Évaluation

### Fonctionnalités (60 points)

| Fonctionnalité | Points |
|----------------|--------|
| Les Records (Livre, Auteur, Membre, Emprunt) compilent et fonctionnent | 10 |
| Les validations dans les constructeurs compacts fonctionnent | 5 |
| Les Sealed Classes sont correctement implémentées | 5 |
| Le Pattern Matching dans `EvenementBibliotheque.décrire()` fonctionne | 5 |
| L'emprunt respecte toutes les règles métier | 10 |
| Le retour incrémente correctement les exemplaires | 5 |
| La prolongation fonctionne et limite à 1 prolongation | 5 |
| Les recherches (titre, auteur, genre) fonctionnent | 5 |
| Les statistiques sont correctes | 5 |
| L'interface console est utilisable | 5 |

### Qualité du Code (40 points)

| Critère | Points |
|---------|--------|
| Utilisation appropriée de l'API Streams (pas de boucles for manuelles) | 10 |
| Utilisation d'Optional (pas de null checks directs) | 5 |
| Exceptions personnalisées utilisées correctement | 5 |
| Repository générique réutilisé | 5 |
| Lambdas et interfaces fonctionnelles utilisées | 5 |
| Code lisible et bien nommé (Clean Code) | 5 |
| Pas de répétition de code (DRY) | 5 |

### Extensions Optionnelles (Bonus)

- **Persistance** : Sauvegarder/charger les données dans un fichier JSON (+10)
- **Tests unitaires** : Écrire des tests JUnit 5 pour `EmpruntService` (+15)
- **Recherche avancée** : Implémenter un filtre multi-critères avec le Visitor Pattern (+10)
- **Notifications** : Ajouter un système de notification par email simulé (+5)

---

## Comment Lancer le Projet

```bash
# 1. Créer la structure de dossiers
mkdir -p bibliotheque/src/main/java/com/formation/bibliotheque/{model,event,exception,repository,service,ui}

# 2. Copier les fichiers Java dans les bons dossiers

# 3. Compiler avec Maven
cd bibliotheque
mvn compile

# 4. Exécuter
mvn exec:java -Dexec.mainClass="com.formation.bibliotheque.Main"

# OU : Créer le JAR et l'exécuter
mvn package -DskipTests
java -jar target/bibliotheque-1.0.0.jar
```

---

**Retour au cours** : [Module 01 - Java 17 cours.md](./cours.md)
**Module suivant** : [Module 02 - Spring Boot](../Module_02_SpringBoot/cours.md)
