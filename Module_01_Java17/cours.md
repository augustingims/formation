# Module 01 - Java 17 : Fondamentaux et Nouveautés

> **Durée estimée** : 20 heures | **Niveau** : Intermédiaire | **Module** : 01/13

---

## Objectifs Pédagogiques

A l'issue de ce module, vous serez capable de :

- Utiliser les nouveautés de Java 17 : Records, Sealed Classes, Pattern Matching, Text Blocks, Switch Expressions
- Maîtriser la POO avancée : classes abstraites, interfaces, polymorphisme
- Manipuler les Collections et l'API Streams de manière fluide
- Utiliser `Optional` pour éviter les `NullPointerException`
- Comprendre et utiliser les Generics
- Gérer les exceptions de manière professionnelle
- Écrire des expressions lambdas avec les interfaces fonctionnelles
- Comprendre les bases de la concurrence Java
- Appliquer les principes SOLID et les bonnes pratiques Java

---

## 1. Nouveautés de Java 17

### 1.1 Records (Java 16+)

Les `Record` sont des classes immuables conçues pour porter des données. Ils éliminent le boilerplate (getters, equals, hashCode, toString).

#### Problème avant les Records

```java
// AVANT Java 16 : Beaucoup de code répétitif
public final class Point {
    private final int x;
    private final int y;

    // Constructeur
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }

    // Getters
    public int getX() { return x; }
    public int getY() { return y; }

    // equals() et hashCode() (générés par l'IDE mais verbeux)
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point)) return false;
        Point point = (Point) o;
        return x == point.x && y == point.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }

    // toString()
    @Override
    public String toString() {
        return "Point{x=" + x + ", y=" + y + '}';
    }
}
```

#### Solution avec les Records

```java
// AVEC Java 16+ : Une seule ligne !
// Un Record est automatiquement :
// - final (non héritable)
// - Immuable (tous les champs sont final)
// - Doté de : constructeur, getters, equals, hashCode, toString

public record Point(int x, int y) {}

// Utilisation
Point p1 = new Point(3, 4);
Point p2 = new Point(3, 4);

System.out.println(p1.x());         // 3  (getter = nom du champ sans get)
System.out.println(p1.y());         // 4
System.out.println(p1);             // Point[x=3, y=4]  (toString automatique)
System.out.println(p1.equals(p2));  // true  (equals automatique)
```

#### Record avec Validation (Constructeur Compact)

```java
// Le constructeur "compact" permet d'ajouter de la validation
// sans répéter les assignations

public record Personne(String nom, String email, int age) {

    // Constructeur compact : les assignations sont faites automatiquement APRÈS
    public Personne {
        // Validation des données
        if (nom == null || nom.isBlank()) {
            throw new IllegalArgumentException("Le nom ne peut pas être vide");
        }
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Email invalide : " + email);
        }
        if (age < 0 || age > 150) {
            throw new IllegalArgumentException("Age invalide : " + age);
        }

        // Normalisation (optionnel)
        nom = nom.trim();           // Modifier la valeur AVANT l'assignation
        email = email.toLowerCase();
    }

    // On peut ajouter des méthodes supplémentaires dans un Record
    public String affichage() {
        return String.format("%s (%d ans) - %s", nom, age, email);
    }

    // On peut avoir des méthodes statiques
    public static Personne creer(String nom, String email, int age) {
        return new Personne(nom, email, age);
    }
}

// Utilisation
Personne alice = new Personne("Alice", "alice@exemple.com", 25);
System.out.println(alice.affichage());   // Alice (25 ans) - alice@exemple.com

// Test de validation
try {
    new Personne("", "invalide", -5);
} catch (IllegalArgumentException e) {
    System.out.println("Erreur : " + e.getMessage());  // Le nom ne peut pas être vide
}
```

#### Records dans des Listes et Streams

```java
// Les Records s'intègrent parfaitement avec les Streams
List<Personne> equipe = List.of(
    new Personne("Alice", "alice@ex.com", 30),
    new Personne("Bob", "bob@ex.com", 25),
    new Personne("Claire", "claire@ex.com", 35),
    new Personne("David", "david@ex.com", 28)
);

// Filtrer les personnes de plus de 27 ans
List<String> seniors = equipe.stream()
    .filter(p -> p.age() > 27)
    .map(Personne::nom)   // Référence de méthode
    .sorted()
    .toList();            // Java 16+ : toList() au lieu de collect(Collectors.toList())

System.out.println(seniors);  // [Alice, Claire, David]

// Calculer l'âge moyen
double ageMoyen = equipe.stream()
    .mapToInt(Personne::age)
    .average()
    .orElse(0);
System.out.printf("Age moyen : %.1f ans%n", ageMoyen);  // Age moyen : 29.5 ans
```

---

### 1.2 Sealed Classes (Java 17)

Les `Sealed Classes` permettent de contrôler précisément quelles classes peuvent hériter d'une classe ou implémenter une interface. Idéal pour modéliser des domaines fermés.

```java
// Sealed interface : Seuls les types déclarés avec "permits" peuvent l'implémenter
public sealed interface Forme permits Cercle, Rectangle, Triangle {
    double calculerAire();
    double calculerPerimetre();
}

// Chaque implémentation doit être : sealed, non-sealed ou final
// - final : aucun héritage possible
// - non-sealed : réouvre la hiérarchie (permet les sous-classes)
// - sealed : continue la restriction

// Implémentation FINALE (aucune sous-classe possible)
public record Cercle(double rayon) implements Forme {

    // Validation dans le constructeur compact
    public Cercle {
        if (rayon <= 0) throw new IllegalArgumentException("Rayon doit être > 0");
    }

    @Override
    public double calculerAire() {
        return Math.PI * rayon * rayon;
    }

    @Override
    public double calculerPerimetre() {
        return 2 * Math.PI * rayon;
    }
}

// Autre implémentation finale
public record Rectangle(double largeur, double hauteur) implements Forme {

    public Rectangle {
        if (largeur <= 0 || hauteur <= 0) {
            throw new IllegalArgumentException("Les dimensions doivent être > 0");
        }
    }

    @Override
    public double calculerAire() {
        return largeur * hauteur;
    }

    @Override
    public double calculerPerimetre() {
        return 2 * (largeur + hauteur);
    }

    // Méthode spécifique au Rectangle
    public boolean estCarré() {
        return largeur == hauteur;
    }
}

// Implémentation finale (Triangle)
public record Triangle(double a, double b, double c) implements Forme {

    public Triangle {
        // Vérifier l'inégalité triangulaire
        if (a + b <= c || a + c <= b || b + c <= a) {
            throw new IllegalArgumentException("Ces côtés ne forment pas un triangle valide");
        }
    }

    @Override
    public double calculerAire() {
        // Formule de Héron
        double s = (a + b + c) / 2;
        return Math.sqrt(s * (s - a) * (s - b) * (s - c));
    }

    @Override
    public double calculerPerimetre() {
        return a + b + c;
    }
}

// Utilisation avec Pattern Matching (voir section suivante)
public class CalculateurForme {

    public static String decrire(Forme forme) {
        // Le compilateur sait que tous les cas sont couverts
        // grâce aux Sealed Classes !
        return switch (forme) {
            case Cercle c -> String.format("Cercle de rayon %.2f, aire=%.2f", c.rayon(), c.calculerAire());
            case Rectangle r when r.estCarré() -> String.format("Carré de côté %.2f", r.largeur());
            case Rectangle r -> String.format("Rectangle %.2f×%.2f", r.largeur(), r.hauteur());
            case Triangle t -> String.format("Triangle (%.2f, %.2f, %.2f)", t.a(), t.b(), t.c());
            // Pas besoin de 'default' car toutes les formes sont couvertes !
        };
    }
}
```

---

### 1.3 Pattern Matching (Java 16+)

Le Pattern Matching simplifie les tests de type et les casts.

```java
// AVANT Java 16 : Verbeux et redondant
public String traiterObjet(Object obj) {
    if (obj instanceof String) {
        String str = (String) obj;  // Cast manuel redondant
        return "Chaîne de " + str.length() + " caractères : " + str.toUpperCase();
    } else if (obj instanceof Integer) {
        Integer num = (Integer) obj;  // Cast manuel
        return "Nombre entier : " + (num * 2);
    } else if (obj instanceof List) {
        List<?> liste = (List<?>) obj;
        return "Liste de " + liste.size() + " éléments";
    } else {
        return "Type inconnu : " + obj.getClass().getSimpleName();
    }
}

// AVEC Java 16+ : Pattern Matching pour instanceof
public String traiterObjet(Object obj) {
    if (obj instanceof String str) {          // str est automatiquement casté
        return "Chaîne de " + str.length() + " caractères : " + str.toUpperCase();
    } else if (obj instanceof Integer num) {  // num est automatiquement casté
        return "Nombre entier : " + (num * 2);
    } else if (obj instanceof List<?> liste) {
        return "Liste de " + liste.size() + " éléments";
    } else {
        return "Type inconnu : " + obj.getClass().getSimpleName();
    }
}

// Pattern Matching encore plus puissant : Guarded Patterns
public String analyserNombre(Object obj) {
    if (obj instanceof Integer n && n > 0) {
        return "Entier positif : " + n;
    } else if (obj instanceof Integer n && n < 0) {
        return "Entier négatif : " + n;
    } else if (obj instanceof Integer n) {
        return "Zéro";
    } else if (obj instanceof Double d && d.isNaN()) {
        return "Pas un nombre (NaN)";
    } else {
        return "Autre chose";
    }
}
```

---

### 1.4 Switch Expressions (Java 14+)

Le nouveau `switch` est une expression (retourne une valeur) et est exhaustif.

```java
// Ancien switch : Statement (pas d'expression, verbeux)
String ancienCode(int jour) {
    String resultat;
    switch (jour) {
        case 1:
            resultat = "Lundi";
            break;
        case 2:
            resultat = "Mardi";
            break;
        case 6:
        case 7:
            resultat = "Week-end";
            break;
        default:
            resultat = "Autre";
    }
    return resultat;
}

// NOUVEAU switch : Expression concise avec ->
String nomJour(int jour) {
    return switch (jour) {
        case 1 -> "Lundi";
        case 2 -> "Mardi";
        case 3 -> "Mercredi";
        case 4 -> "Jeudi";
        case 5 -> "Vendredi";
        case 6, 7 -> "Week-end";    // Plusieurs valeurs en une ligne
        default -> throw new IllegalArgumentException("Jour invalide : " + jour);
    };
}

// Switch avec blocs et yield (pour retourner une valeur depuis un bloc)
double calculerRemise(String typeClient, double montant) {
    return switch (typeClient) {
        case "VIP" -> montant * 0.20;       // 20% de remise
        case "FIDELE" -> montant * 0.10;    // 10% de remise
        case "NOUVEAU" -> {
            // Logique plus complexe
            double remiseBase = montant * 0.05;
            double bonus = montant > 100 ? 5.0 : 0.0;
            yield remiseBase + bonus;       // yield = retourner depuis un bloc switch
        }
        default -> 0.0;
    };
}

// Switch avec des Records/Sealed Classes (exhaustivité garantie)
String decrireStatutCommande(StatutCommande statut) {
    return switch (statut) {
        case EN_ATTENTE -> "Commande reçue, en attente de traitement";
        case EN_COURS -> "Commande en cours de préparation";
        case EXPEDIEE -> "Commande expédiée, en transit";
        case LIVREE -> "Commande livrée avec succès";
        case ANNULEE -> "Commande annulée";
    };
}
```

---

### 1.5 Text Blocks (Java 15+)

Les Text Blocks facilitent l'écriture de chaînes multi-lignes (JSON, SQL, HTML, etc.).

```java
// AVANT : Concaténation ou échappement laborieux
String ancienJson = "{\n" +
    "  \"nom\": \"Alice\",\n" +
    "  \"age\": 25,\n" +
    "  \"ville\": \"Paris\"\n" +
    "}";

String ancienSql = "SELECT u.id, u.nom, u.email\n" +
    "FROM utilisateurs u\n" +
    "INNER JOIN commandes c ON u.id = c.utilisateur_id\n" +
    "WHERE u.actif = true\n" +
    "ORDER BY u.nom";

// AVEC Text Blocks (délimiteurs """)
String json = """
        {
          "nom": "Alice",
          "age": 25,
          "ville": "Paris"
        }
        """;

String sql = """
        SELECT u.id, u.nom, u.email
        FROM utilisateurs u
        INNER JOIN commandes c ON u.id = c.utilisateur_id
        WHERE u.actif = true
        ORDER BY u.nom
        """;

String html = """
        <!DOCTYPE html>
        <html lang="fr">
        <body>
          <h1>Bonjour !</h1>
          <p>Ceci est un Text Block.</p>
        </body>
        </html>
        """;

// Text Block avec interpolation (formatted())
String nom = "Bob";
int age = 30;
String message = """
        Bonjour %s !
        Vous avez %d ans.
        Bienvenue dans la formation.
        """.formatted(nom, age);

System.out.println(message);
// Bonjour Bob !
// Vous avez 30 ans.
// Bienvenue dans la formation.
```

---

## 2. POO Avancée

### 2.1 Classes Abstraites vs Interfaces

```java
// ==========================================
// CLASSE ABSTRAITE
// - Peut avoir des champs d'état (variables d'instance)
// - Peut avoir des méthodes concrètes ET abstraites
// - Une seule classe abstraite peut être héritée
// - Utilisée quand les sous-classes partagent du comportement commun
// ==========================================

public abstract class Vehicule {
    // Champs d'état communs (impossibles dans une interface)
    protected final String marque;
    protected final String modele;
    protected int vitesse;
    protected boolean moteurDemarre;

    // Constructeur
    public Vehicule(String marque, String modele) {
        this.marque = marque;
        this.modele = modele;
        this.vitesse = 0;
        this.moteurDemarre = false;
    }

    // Méthode concrète partagée par toutes les sous-classes
    public void demarrer() {
        if (!moteurDemarre) {
            moteurDemarre = true;
            System.out.println(marque + " " + modele + " : Moteur démarré !");
        }
    }

    public void arreter() {
        if (moteurDemarre) {
            moteurDemarre = false;
            vitesse = 0;
            System.out.println(marque + " " + modele + " : Moteur arrêté.");
        }
    }

    // Méthode abstraite : CHAQUE sous-classe DOIT l'implémenter
    public abstract void accelerer(int increment);

    // Template Method Pattern : définit un algorithme, laisse les détails aux sous-classes
    public final void demarrerEtAccelerer(int vitesseCible) {
        demarrer();
        while (vitesse < vitesseCible) {
            accelerer(Math.min(10, vitesseCible - vitesse));
        }
        System.out.println("Vitesse atteinte : " + vitesse + " km/h");
    }

    // toString()
    @Override
    public String toString() {
        return String.format("%s %s (vitesse: %d km/h)", marque, modele, vitesse);
    }
}

// Sous-classe Voiture
public class Voiture extends Vehicule {
    private final int puissance;

    public Voiture(String marque, String modele, int puissance) {
        super(marque, modele);    // Appel du constructeur parent OBLIGATOIRE
        this.puissance = puissance;
    }

    @Override
    public void accelerer(int increment) {
        if (!moteurDemarre) {
            System.out.println("Le moteur n'est pas démarré !");
            return;
        }
        vitesse += increment;
        System.out.printf("Voiture accélère de %d km/h → %d km/h%n", increment, vitesse);
    }
}

// Sous-classe Moto
public class Moto extends Vehicule {
    private boolean estSurBequille;

    public Moto(String marque, String modele) {
        super(marque, modele);
        this.estSurBequille = true;
    }

    @Override
    public void accelerer(int increment) {
        if (estSurBequille) {
            System.out.println("Retirez la béquille avant d'accélérer !");
            return;
        }
        vitesse += increment;
        System.out.printf("Moto accélère de %d km/h → %d km/h%n", increment, vitesse);
    }

    public void retirerBequille() {
        estSurBequille = false;
        System.out.println("Béquille retirée.");
    }
}
```

#### Interfaces avec méthodes default

```java
// ==========================================
// INTERFACE
// - Aucun champ d'état (sauf static final)
// - Méthodes abstraites, default, static, private
// - Une classe peut implémenter PLUSIEURS interfaces
// - Utilisée pour définir des contrats de comportement
// ==========================================

public interface Exportable {
    // Méthode abstraite (contrat obligatoire)
    String exporterEnJson();

    // Méthode default : implémentation par défaut (surchargeable)
    default String exporterEnCsv() {
        // Implémentation par défaut basique
        return exporterEnJson()
            .replaceAll("[{}\"\\[\\]]", "")
            .replaceAll(":", ",");
    }

    // Méthode statique dans l'interface
    static String formaterDate(java.time.LocalDate date) {
        return date.format(java.time.format.DateTimeFormatter.ofPattern("dd/MM/yyyy"));
    }
}

public interface Comparable<T> {
    int comparerAvec(T autre);
}

public interface Serialisable {
    byte[] sérialiser();
    static <T> T désérialiser(byte[] données, Class<T> type) { /* ... */ return null; }
}

// Une classe peut implémenter plusieurs interfaces
public class Rapport implements Exportable, Serialisable {
    private final String titre;
    private final String contenu;

    public Rapport(String titre, String contenu) {
        this.titre = titre;
        this.contenu = contenu;
    }

    @Override
    public String exporterEnJson() {
        return """
                {
                  "titre": "%s",
                  "contenu": "%s"
                }
                """.formatted(titre, contenu);
    }

    @Override
    public byte[] sérialiser() {
        return exporterEnJson().getBytes();
    }
}
```

### 2.2 Polymorphisme

```java
// Le polymorphisme permet de traiter des objets de types différents
// de manière uniforme via leur type parent commun

public class DemoPolymorphisme {
    public static void main(String[] args) {
        // Référence de type Vehicule, objet de type Voiture
        Vehicule v1 = new Voiture("Renault", "Clio", 75);
        Vehicule v2 = new Moto("Honda", "CBR");

        // Appel polymorphique : la méthode correcte est appelée à l'exécution
        List<Vehicule> flotte = List.of(v1, v2);

        flotte.forEach(vehicule -> {
            vehicule.demarrer();
            vehicule.accelerer(30);   // Comportement différent selon le type réel
        });

        // Pattern Matching pour identifier le type réel
        for (Vehicule v : flotte) {
            String info = switch (v) {
                case Voiture voiture -> "Voiture de " + voiture.puissance + "ch";
                case Moto moto -> "Moto (béquille: " + moto.estSurBequille + ")";
                default -> "Véhicule inconnu";
            };
            System.out.println(info);
        }
    }
}
```

---

## 3. Collections et Streams API

### 3.1 Les Collections Java

```java
import java.util.*;

public class DemoCollections {

    public static void main(String[] args) {

        // ==========================================
        // LIST : Collection ordonnée, doublons autorisés
        // ==========================================

        // ArrayList : Accès rapide par index, ajout/suppression lents au milieu
        List<String> liste = new ArrayList<>();
        liste.add("Alice");
        liste.add("Bob");
        liste.add("Claire");
        liste.add("Alice");  // Doublon autorisé !
        System.out.println(liste);              // [Alice, Bob, Claire, Alice]
        System.out.println(liste.get(1));       // Bob
        System.out.println(liste.size());       // 4
        System.out.println(liste.contains("Bob")); // true
        liste.remove("Alice");                  // Supprime le PREMIER "Alice"
        System.out.println(liste);              // [Bob, Claire, Alice]

        // LinkedList : Ajout/suppression rapides aux extrémités, accès par index lent
        LinkedList<String> deque = new LinkedList<>();
        deque.addFirst("Premier");
        deque.addLast("Dernier");
        deque.offerFirst("Avant Premier");

        // Listes immuables (Java 9+)
        List<Integer> nombres = List.of(1, 2, 3, 4, 5);
        // nombres.add(6); // EXCEPTION : UnsupportedOperationException

        // ==========================================
        // SET : Collection sans doublons
        // ==========================================

        // HashSet : Pas d'ordre, très rapide pour contains()
        Set<String> ensemble = new HashSet<>();
        ensemble.add("Java");
        ensemble.add("Spring");
        ensemble.add("Java");    // Ignoré : doublon !
        System.out.println(ensemble);   // [Java, Spring] (ordre non garanti)

        // LinkedHashSet : Ordre d'insertion préservé
        Set<String> ordreInsertion = new LinkedHashSet<>();
        ordreInsertion.add("C");
        ordreInsertion.add("A");
        ordreInsertion.add("B");
        System.out.println(ordreInsertion);  // [C, A, B]

        // TreeSet : Trié par ordre naturel (ou Comparator)
        Set<String> trié = new TreeSet<>();
        trié.add("C");
        trié.add("A");
        trié.add("B");
        System.out.println(trié);    // [A, B, C]

        // ==========================================
        // MAP : Association clé → valeur
        // ==========================================

        // HashMap : Pas d'ordre, très rapide
        Map<String, Integer> map = new HashMap<>();
        map.put("Alice", 30);
        map.put("Bob", 25);
        map.put("Claire", 35);
        System.out.println(map.get("Bob"));          // 25
        System.out.println(map.containsKey("Alice")); // true
        System.out.println(map.getOrDefault("David", 0)); // 0 (clé absente)

        // Itérer sur une Map
        for (Map.Entry<String, Integer> entrée : map.entrySet()) {
            System.out.printf("%s : %d ans%n", entrée.getKey(), entrée.getValue());
        }

        // forEach avec lambda
        map.forEach((nom, age) -> System.out.printf("%s → %d%n", nom, age));

        // computeIfAbsent : Calculer la valeur si absent
        Map<String, List<String>> groupes = new HashMap<>();
        groupes.computeIfAbsent("Java", k -> new ArrayList<>()).add("Alice");
        groupes.computeIfAbsent("Java", k -> new ArrayList<>()).add("Bob");
        groupes.computeIfAbsent("Python", k -> new ArrayList<>()).add("Claire");
        System.out.println(groupes); // {Java=[Alice, Bob], Python=[Claire]}

        // Map immuable (Java 9+)
        Map<String, Integer> mapImmutable = Map.of("a", 1, "b", 2, "c", 3);
    }
}
```

### 3.2 Streams API

Les Streams permettent de traiter des collections de manière déclarative et fonctionnelle.

```java
import java.util.*;
import java.util.stream.*;
import java.util.function.*;

public record Employe(String nom, String departement, double salaire, int anneeEmbauche) {}

public class DemoStreams {

    public static void main(String[] args) {

        List<Employe> employes = List.of(
            new Employe("Alice",   "Dev",     55000, 2019),
            new Employe("Bob",     "Dev",     62000, 2017),
            new Employe("Claire",  "RH",      45000, 2020),
            new Employe("David",   "Dev",     70000, 2015),
            new Employe("Emma",    "RH",      48000, 2018),
            new Employe("Félix",   "DevOps",  65000, 2016),
            new Employe("Gaëlle",  "Dev",     58000, 2021),
            new Employe("Henri",   "DevOps",  72000, 2014)
        );

        // ==========================================
        // OPÉRATIONS INTERMÉDIAIRES (retournent un Stream)
        // ==========================================

        // filter() : Filtrer les éléments
        List<Employe> devs = employes.stream()
            .filter(e -> e.departement().equals("Dev"))
            .toList();
        System.out.println("Devs : " + devs.size()); // 4

        // map() : Transformer chaque élément
        List<String> noms = employes.stream()
            .map(Employe::nom)    // Référence de méthode : équivalent à e -> e.nom()
            .sorted()
            .toList();
        System.out.println("Noms triés : " + noms);

        // mapToDouble/mapToInt/mapToLong : Vers des types primitifs
        double salaireMoyen = employes.stream()
            .mapToDouble(Employe::salaire)
            .average()
            .orElse(0);
        System.out.printf("Salaire moyen : %.2f€%n", salaireMoyen);

        // flatMap() : Aplatir les streams imbriqués
        List<List<String>> listes = List.of(
            List.of("a", "b", "c"),
            List.of("d", "e"),
            List.of("f", "g", "h", "i")
        );
        List<String> aplati = listes.stream()
            .flatMap(Collection::stream)   // Chaque liste → ses éléments
            .toList();
        System.out.println("Aplati : " + aplati); // [a, b, c, d, e, f, g, h, i]

        // sorted() : Trier
        List<Employe> triéParSalaire = employes.stream()
            .sorted(Comparator.comparingDouble(Employe::salaire).reversed())
            .toList();
        System.out.println("Plus payé : " + triéParSalaire.get(0).nom()); // Henri

        // distinct() : Supprimer les doublons
        List<String> depts = employes.stream()
            .map(Employe::departement)
            .distinct()
            .sorted()
            .toList();
        System.out.println("Départements : " + depts); // [Dev, DevOps, RH]

        // limit() et skip() : Pagination
        List<Employe> page2 = employes.stream()
            .sorted(Comparator.comparing(Employe::nom))
            .skip(3)          // Ignorer les 3 premiers
            .limit(3)         // Prendre 3 éléments
            .toList();

        // peek() : Déboguer un pipeline (ne modifie pas le stream)
        List<Double> salaires = employes.stream()
            .filter(e -> e.departement().equals("Dev"))
            .peek(e -> System.out.println("Traitement de : " + e.nom()))
            .map(Employe::salaire)
            .sorted()
            .toList();

        // ==========================================
        // OPÉRATIONS TERMINALES (consomment le Stream)
        // ==========================================

        // collect(Collectors.toList()) / toList() - Java 16+
        List<String> liste = employes.stream()
            .map(Employe::nom)
            .collect(Collectors.toList());   // Liste mutable
        // OU
        List<String> listeImmutable = employes.stream()
            .map(Employe::nom)
            .toList();  // Java 16+ : Liste immuable

        // collect(Collectors.toSet())
        Set<String> ensembleDepts = employes.stream()
            .map(Employe::departement)
            .collect(Collectors.toSet());

        // collect(Collectors.joining())
        String tousLesNoms = employes.stream()
            .map(Employe::nom)
            .sorted()
            .collect(Collectors.joining(", ", "[", "]"));
        System.out.println(tousLesNoms); // [Alice, Bob, Claire, David, Emma, Félix, Gaëlle, Henri]

        // collect(Collectors.groupingBy()) - TRÈS UTILISÉ !
        Map<String, List<Employe>> parDept = employes.stream()
            .collect(Collectors.groupingBy(Employe::departement));
        System.out.println("Dev team : " + parDept.get("Dev").size()); // 4

        // Grouper avec comptage
        Map<String, Long> countParDept = employes.stream()
            .collect(Collectors.groupingBy(Employe::departement, Collectors.counting()));
        System.out.println(countParDept); // {Dev=4, RH=2, DevOps=2}

        // Grouper avec salaire moyen
        Map<String, Double> salaireMoyenParDept = employes.stream()
            .collect(Collectors.groupingBy(
                Employe::departement,
                Collectors.averagingDouble(Employe::salaire)
            ));
        salaireMoyenParDept.forEach((dept, sal) ->
            System.out.printf("%-10s : %.2f€%n", dept, sal));

        // collect(Collectors.toMap())
        Map<String, Double> salaireParNom = employes.stream()
            .collect(Collectors.toMap(
                Employe::nom,        // Clé
                Employe::salaire     // Valeur
            ));

        // reduce() : Réduire à une seule valeur
        double totalSalaires = employes.stream()
            .mapToDouble(Employe::salaire)
            .reduce(0, Double::sum);

        Optional<Double> maxSalaire = employes.stream()
            .map(Employe::salaire)
            .reduce(Double::max);

        // count(), sum(), min(), max()
        long nbDevs = employes.stream()
            .filter(e -> e.departement().equals("Dev"))
            .count();

        Optional<Employe> mieuxPayé = employes.stream()
            .max(Comparator.comparingDouble(Employe::salaire));
        mieuxPayé.ifPresent(e ->
            System.out.println("Mieux payé : " + e.nom() + " (" + e.salaire() + "€)"));

        // anyMatch, allMatch, noneMatch
        boolean tousEnDevDepuis2020 = employes.stream()
            .filter(e -> e.departement().equals("Dev"))
            .allMatch(e -> e.anneeEmbauche() >= 2015);

        boolean qqunGagne100k = employes.stream()
            .anyMatch(e -> e.salaire() >= 100000);

        boolean personneSousSmig = employes.stream()
            .noneMatch(e -> e.salaire() < 20000);

        // findFirst, findAny
        Optional<Employe> premierDev = employes.stream()
            .filter(e -> e.departement().equals("Dev"))
            .findFirst();
        premierDev.ifPresent(e -> System.out.println("Premier dev : " + e.nom()));
    }
}
```

---

## 4. Optional - Éviter les NullPointerException

```java
import java.util.Optional;

// NullPointerException est l'erreur la plus fréquente en Java !
// Optional est un conteneur qui peut contenir ou non une valeur.

public class DemoOptional {

    // MAUVAIS exemple : peut lancer une NullPointerException
    public String mauvaisExemple(Map<String, Utilisateur> cache, String id) {
        Utilisateur u = cache.get(id);         // Peut retourner null
        return u.getNom().toUpperCase();        // NPE si u est null !
    }

    // BON exemple avec Optional
    public Optional<Utilisateur> trouverParId(Long id) {
        // Retourne un Optional (jamais null !)
        return utilisateurRepository.findById(id);
    }

    // Création d'Optional
    Optional<String> vide = Optional.empty();
    Optional<String> avecValeur = Optional.of("Alice");         // Erreur si null !
    Optional<String> nullable = Optional.ofNullable(null);      // OK si null

    // Vérification
    System.out.println(vide.isPresent());     // false
    System.out.println(avecValeur.isPresent()); // true
    System.out.println(avecValeur.isEmpty());   // false (Java 11+)

    // Récupérer la valeur
    String valeur = avecValeur.get();           // Attention : NoSuchElementException si vide !
    String valeurSécurisée = vide.orElse("Valeur par défaut");
    String valeurCalculée = vide.orElseGet(() -> calculerDefaut()); // Lazy evaluation
    String ouException = vide.orElseThrow(() ->
        new EntityNotFoundException("Utilisateur non trouvé"));

    // Transformer avec map() et flatMap()
    Optional<String> nomUppercase = trouverParId(1L)
        .map(u -> u.getNom())       // Optional<Utilisateur> → Optional<String>
        .map(String::toUpperCase);   // Optional<String> → Optional<String>

    // flatMap quand la transformation retourne elle-même un Optional
    Optional<Adresse> adresse = trouverParId(1L)
        .flatMap(u -> Optional.ofNullable(u.getAdresse())); // Pas de double Optional

    // filter() : Vider l'Optional si la condition n'est pas remplie
    Optional<Utilisateur> admin = trouverParId(1L)
        .filter(u -> u.getRole().equals("ADMIN"));

    // ifPresent() et ifPresentOrElse()
    trouverParId(1L).ifPresent(u ->
        System.out.println("Utilisateur trouvé : " + u.getNom()));

    trouverParId(99L).ifPresentOrElse(
        u -> System.out.println("Trouvé : " + u.getNom()),
        () -> System.out.println("Utilisateur 99 inexistant")
    );

    // EXEMPLE CONCRET : Service avec Optional
    public UtilisateurDto getUtilisateurOuErreur(Long id) {
        return utilisateurRepository.findById(id)
            .map(u -> new UtilisateurDto(u.getId(), u.getNom(), u.getEmail()))
            .orElseThrow(() -> new EntityNotFoundException("Utilisateur " + id + " non trouvé"));
    }

    // NE PAS utiliser Optional comme paramètre de méthode
    // MAUVAIS :
    public void sauvegarder(Optional<String> nom) { /* ... */ }

    // BON :
    public void sauvegarder(String nom) { /* ... */ }

    // NE PAS utiliser Optional dans les entités JPA ou les champs de classes
    // MAUVAIS :
    private Optional<String> telephone;

    // BON :
    private String telephone;  // Peut être null

    // NE PAS utiliser .get() sans vérification préalable
    // MAUVAIS :
    String badPractice = optional.get();  // Peut lancer NoSuchElementException !

    // BON :
    String goodPractice = optional.orElse("défaut");
    // OU
    String goodPractice2 = optional.orElseThrow(RuntimeException::new);
}
```

---

## 5. Generics (Génériques)

```java
// Les Generics permettent d'écrire du code réutilisable et type-safe.

// ==========================================
// CLASSE GÉNÉRIQUE
// ==========================================

// Exemple : Paire générique
public class Paire<A, B> {
    private final A premier;
    private final B second;

    public Paire(A premier, B second) {
        this.premier = premier;
        this.second = second;
    }

    public A getPremier() { return premier; }
    public B getSecond() { return second; }

    @Override
    public String toString() {
        return "(" + premier + ", " + second + ")";
    }

    // Méthode statique générique
    public static <X, Y> Paire<X, Y> de(X x, Y y) {
        return new Paire<>(x, y);
    }
}

// Utilisation
Paire<String, Integer> note = new Paire<>("Alice", 18);
Paire<Integer, Boolean> flag = Paire.de(42, true);

System.out.println(note.getPremier());  // "Alice"
System.out.println(note.getSecond());   // 18

// ==========================================
// MÉTHODE GÉNÉRIQUE
// ==========================================

public class OutilsCollections {

    // Trouver le maximum d'une liste (T doit être Comparable)
    public static <T extends Comparable<T>> Optional<T> trouverMax(List<T> liste) {
        if (liste == null || liste.isEmpty()) return Optional.empty();
        return liste.stream().max(Comparator.naturalOrder());
    }

    // Inverser une liste (crée une nouvelle liste)
    public static <T> List<T> inverser(List<T> liste) {
        List<T> résultat = new ArrayList<>(liste);
        Collections.reverse(résultat);
        return résultat;
    }

    // Partitionner une liste en sous-listes de taille fixe
    public static <T> List<List<T>> partition(List<T> liste, int taille) {
        List<List<T>> résultat = new ArrayList<>();
        for (int i = 0; i < liste.size(); i += taille) {
            résultat.add(liste.subList(i, Math.min(i + taille, liste.size())));
        }
        return résultat;
    }
}

// Wildcards (? extends T et ? super T)
// - ? extends T : Covariance (lecture) - "Producteur"
// - ? super T : Contravariance (écriture) - "Consommateur"
// Règle mnémotechnique : PECS (Producer Extends, Consumer Super)

// Lecture depuis une collection de sous-types de Number
public static double somme(List<? extends Number> nombres) {
    return nombres.stream()
        .mapToDouble(Number::doubleValue)
        .sum();
}

// Écriture dans une collection de super-types d'Integer
public static void remplirAvecZero(List<? super Integer> liste, int taille) {
    for (int i = 0; i < taille; i++) liste.add(0);
}

// Utilisation
List<Integer> entiers = List.of(1, 2, 3, 4, 5);
List<Double> doubles = List.of(1.1, 2.2, 3.3);
System.out.println(somme(entiers));   // 15.0 (Integer extends Number)
System.out.println(somme(doubles));   // 6.6  (Double extends Number)
```

---

## 6. Gestion des Exceptions

```java
// ==========================================
// HIÉRARCHIE DES EXCEPTIONS
// ==========================================
//
// Throwable
// ├── Error (Erreurs JVM → ne pas attraper en général)
// │   ├── OutOfMemoryError
// │   └── StackOverflowError
// └── Exception
//     ├── RuntimeException (Non vérifiées - unchecked)
//     │   ├── NullPointerException
//     │   ├── IllegalArgumentException
//     │   ├── IllegalStateException
//     │   └── ArrayIndexOutOfBoundsException
//     └── IOException, SQLException... (Vérifiées - checked)

// ==========================================
// EXCEPTIONS PERSONNALISÉES
// ==========================================

// Exception métier de base
public class MetierException extends RuntimeException {
    private final String code;

    public MetierException(String code, String message) {
        super(message);
        this.code = code;
    }

    public MetierException(String code, String message, Throwable cause) {
        super(message, cause);
        this.code = code;
    }

    public String getCode() { return code; }
}

// Exceptions spécifiques
public class EntiteNonTrouveeException extends MetierException {
    public EntiteNonTrouveeException(String type, Object id) {
        super("ENTITY_NOT_FOUND",
              String.format("%s avec l'id '%s' non trouvé(e)", type, id));
    }
}

public class ValidationException extends MetierException {
    private final List<String> erreurs;

    public ValidationException(List<String> erreurs) {
        super("VALIDATION_ERROR", "Erreurs de validation : " + String.join(", ", erreurs));
        this.erreurs = erreurs;
    }

    public List<String> getErreurs() { return Collections.unmodifiableList(erreurs); }
}

public class AccesInterditException extends MetierException {
    public AccesInterditException(String action) {
        super("ACCESS_DENIED", "Accès refusé pour l'action : " + action);
    }
}

// ==========================================
// TRY-CATCH-FINALLY
// ==========================================

public class GestionnaireException {

    public Utilisateur chargerUtilisateur(Long id) {
        try {
            // Code susceptible de lever une exception
            return utilisateurRepository.findById(id)
                .orElseThrow(() -> new EntiteNonTrouveeException("Utilisateur", id));

        } catch (EntiteNonTrouveeException e) {
            // Exception métier : log et propagation
            log.warn("Utilisateur {} non trouvé : {}", id, e.getMessage());
            throw e;  // Re-propager

        } catch (DataAccessException e) {
            // Exception technique : wrapper dans une exception métier
            log.error("Erreur BDD lors du chargement de l'utilisateur {}", id, e);
            throw new MetierException("DB_ERROR",
                "Impossible de charger l'utilisateur " + id, e);

        } finally {
            // Toujours exécuté (succès OU erreur)
            // Exemple : fermer des ressources
            log.debug("Fin du chargement de l'utilisateur {}", id);
        }
    }

    // Try-with-resources : Fermeture automatique des ressources AutoCloseable
    public List<String> lireFichier(String chemin) {
        try (BufferedReader reader = new BufferedReader(new FileReader(chemin))) {
            // reader sera automatiquement fermé à la fin du bloc try
            return reader.lines().toList();
        } catch (IOException e) {
            log.error("Erreur de lecture du fichier : {}", chemin, e);
            throw new MetierException("FILE_ERROR", "Impossible de lire : " + chemin, e);
        }
        // Pas besoin de finally pour fermer reader !
    }

    // Multi-catch : Attraper plusieurs types d'exceptions
    public void opérationComplexe() {
        try {
            // Code complexe
        } catch (IOException | SQLException e) {
            // Attraper IOException OU SQLException
            log.error("Erreur I/O ou BDD", e);
        }
    }
}
```

---

## 7. Lambdas et Interfaces Fonctionnelles

```java
import java.util.function.*;

// ==========================================
// LES 4 INTERFACES FONCTIONNELLES DE BASE
// ==========================================

public class DemoLambdas {

    // Function<T, R> : Reçoit un T, retourne un R
    // Méthode : R apply(T t)
    Function<String, Integer> longueur = String::length;
    Function<Integer, String> intToString = n -> "Nombre : " + n;
    Function<String, String> trim = String::trim;

    // Composition de fonctions
    Function<String, String> trimEtUppercase = trim.andThen(String::toUpperCase);
    System.out.println(trimEtUppercase.apply("  hello  ")); // "HELLO"

    // Predicate<T> : Reçoit un T, retourne boolean
    // Méthode : boolean test(T t)
    Predicate<String> estVide = String::isEmpty;
    Predicate<Integer> estPositif = n -> n > 0;
    Predicate<String> estEmail = s -> s != null && s.contains("@");

    // Composition de prédicats
    Predicate<String> estEmailValide = estEmail.and(s -> s.endsWith(".com"));
    Predicate<Integer> estNonPositif = estPositif.negate();
    Predicate<Integer> estPositifOuZero = estPositif.or(n -> n == 0);

    System.out.println(estEmailValide.test("alice@exemple.com")); // true
    System.out.println(estEmailValide.test("invalide"));          // false

    // Consumer<T> : Reçoit un T, ne retourne rien (void)
    // Méthode : void accept(T t)
    Consumer<String> afficher = System.out::println;
    Consumer<String> loguer = msg -> log.info("LOG: {}", msg);

    // Chaîner des consumers
    Consumer<String> afficherEtLoguer = afficher.andThen(loguer);
    afficherEtLoguer.accept("Bonjour");  // Affiche ET logue

    // Supplier<T> : Ne reçoit rien, retourne un T
    // Méthode : T get()
    Supplier<String> message = () -> "Bonjour " + LocalDateTime.now();
    Supplier<List<String>> listeFraîche = ArrayList::new;    // Référence de constructeur

    System.out.println(message.get());    // Bonjour 2026-04-21T...
    List<String> nouvelle = listeFraîche.get();

    // ==========================================
    // INTERFACES FONCTIONNELLES SPÉCIALISÉES
    // ==========================================

    // BiFunction<T, U, R> : Reçoit T et U, retourne R
    BiFunction<String, Integer, String> répéter = (s, n) -> s.repeat(n);
    System.out.println(répéter.apply("Java!", 3)); // "Java!Java!Java!"

    // BiPredicate<T, U> : Reçoit T et U, retourne boolean
    BiPredicate<String, String> contient = (texte, mot) -> texte.contains(mot);
    System.out.println(contient.test("Hello World", "World")); // true

    // BiConsumer<T, U>
    BiConsumer<String, Integer> afficherAvecId = (nom, id) ->
        System.out.printf("[%d] %s%n", id, nom);

    // UnaryOperator<T> : Function<T, T>
    UnaryOperator<String> majuscule = String::toUpperCase;
    UnaryOperator<Integer> doubler = n -> n * 2;

    // BinaryOperator<T> : BiFunction<T, T, T>
    BinaryOperator<Integer> somme = Integer::sum;
    BinaryOperator<String> concat = String::concat;

    // ==========================================
    // RÉFÉRENCES DE MÉTHODES
    // ==========================================

    // 4 types de références de méthodes :

    // 1. Méthode statique : Classe::méthode
    Function<String, Integer> parseInt = Integer::parseInt;

    // 2. Méthode d'instance sur une instance particulière
    String prefixe = "Hello, ";
    Function<String, String> saluer = prefixe::concat;

    // 3. Méthode d'instance sur un type arbitraire
    Function<String, String> upper = String::toUpperCase;

    // 4. Constructeur
    Supplier<ArrayList<String>> créerListe = ArrayList::new;
    Function<String, StringBuilder> créerSB = StringBuilder::new;

    // Exemples pratiques avec streams et lambdas
    List<String> noms = List.of("alice", "bob", "claire", "david");

    // Utilisation des références de méthodes
    noms.stream()
        .map(String::toUpperCase)     // Méthode d'instance
        .sorted(String::compareToIgnoreCase)  // Méthode d'instance comme Comparator
        .forEach(System.out::println);  // Méthode d'instance pour Consumer

    // Utilisation de Predicate, Function, Consumer dans une méthode
    List<String> traiter(List<String> entrée, Predicate<String> filtre,
                         Function<String, String> transformation,
                         Consumer<String> action) {
        return entrée.stream()
            .filter(filtre)
            .map(transformation)
            .peek(action)
            .toList();
    }

    // Appel :
    List<String> résultat = traiter(
        noms,
        s -> s.length() > 3,      // Predicate : noms de plus de 3 caractères
        String::toUpperCase,        // Function : en majuscules
        System.out::println         // Consumer : afficher
    );
}
```

---

## 8. Concurrence de Base

```java
import java.util.concurrent.*;

public class DemoConcurrence {

    // ==========================================
    // THREAD ET RUNNABLE
    // ==========================================

    // Méthode 1 : Hériter de Thread (déconseillé)
    class MonThread extends Thread {
        @Override
        public void run() {
            System.out.println("Thread en cours : " + getName());
        }
    }

    // Méthode 2 : Implémenter Runnable (préféré)
    Runnable tâche = () -> {
        String nomThread = Thread.currentThread().getName();
        System.out.println("Runnable exécuté dans : " + nomThread);
    };

    // Démarrer un thread
    Thread thread = new Thread(tâche, "MonThread-1");
    thread.start();
    thread.join();   // Attendre la fin du thread

    // ==========================================
    // EXECUTOR SERVICE (POOL DE THREADS)
    // ==========================================

    // Pool fixe de 4 threads (recommandé pour CPU-bound)
    ExecutorService executor = Executors.newFixedThreadPool(4);

    // Soumettre des tâches Runnable
    for (int i = 1; i <= 10; i++) {
        final int numero = i;
        executor.submit(() -> {
            System.out.println("Tâche " + numero + " sur " +
                Thread.currentThread().getName());
        });
    }

    // Soumettre des tâches Callable (retournent une valeur)
    Callable<Integer> calcul = () -> {
        Thread.sleep(100);  // Simulation de travail
        return 42;
    };

    Future<Integer> résultat = executor.submit(calcul);
    Integer valeur = résultat.get(5, TimeUnit.SECONDS);  // Attendre max 5 secondes
    System.out.println("Résultat : " + valeur);  // 42

    // Arrêter proprement le pool
    executor.shutdown();
    executor.awaitTermination(30, TimeUnit.SECONDS);

    // ==========================================
    // COMPLETABLE FUTURE (Programmation asynchrone moderne)
    // ==========================================

    // Exécuter une tâche de manière asynchrone
    CompletableFuture<String> futur = CompletableFuture.supplyAsync(() -> {
        // Simuler un appel API lent
        try { Thread.sleep(500); } catch (InterruptedException e) { }
        return "Données de l'API";
    });

    // Transformer le résultat
    CompletableFuture<String> transformé = futur
        .thenApply(données -> données.toUpperCase())
        .thenApply(données -> "Résultat : " + données);

    // Exécuter une action finale
    transformé.thenAccept(System.out::println);

    // Gestion des erreurs
    CompletableFuture<String> avecGestionErreur = CompletableFuture
        .supplyAsync(() -> {
            if (Math.random() > 0.5) throw new RuntimeException("Erreur simulée");
            return "Succès";
        })
        .exceptionally(ex -> "Valeur par défaut (erreur: " + ex.getMessage() + ")")
        .thenApply(s -> "Traité : " + s);

    // Combiner plusieurs CompletableFuture
    CompletableFuture<String> cf1 = CompletableFuture.supplyAsync(() -> "Hello");
    CompletableFuture<String> cf2 = CompletableFuture.supplyAsync(() -> "World");

    CompletableFuture<String> combiné = cf1.thenCombine(cf2,
        (s1, s2) -> s1 + " " + s2);
    System.out.println(combiné.get());  // "Hello World"

    // Attendre plusieurs futures en parallèle
    CompletableFuture.allOf(cf1, cf2).join();   // Attendre tous
    CompletableFuture.anyOf(cf1, cf2).join();   // Attendre le premier
}
```

---

## 9. Bonnes Pratiques Java

### 9.1 Conventions de Nommage

```java
// Packages : tout en minuscules, séparés par des points
package com.formation.backend.service.impl;

// Classes : PascalCase (CamelCase avec majuscule initiale)
public class UtilisateurService {}
public class HttpClientFactory {}

// Interfaces : PascalCase (sans préfixe I)
public interface UtilisateurRepository {}
public interface Exportable {}

// Méthodes : camelCase, verbe + nom
public Optional<Utilisateur> trouverParEmail(String email) {}
public boolean estValide(String valeur) {}
public void sauvegarder(Utilisateur utilisateur) {}

// Variables : camelCase, nom descriptif
String nomComplet = "Alice Dupont";
List<Employe> listeEmployes = new ArrayList<>();
boolean estActif = true;

// Constantes : SCREAMING_SNAKE_CASE
public static final int TAILLE_MAX_PAGE = 100;
public static final String PREFIX_ERREUR = "ERR-";

// Records : PascalCase (comme les classes)
public record UtilisateurDto(Long id, String nom, String email) {}

// Enums : PascalCase, valeurs en SCREAMING_SNAKE_CASE
public enum StatutCommande {
    EN_ATTENTE, EN_COURS, EXPEDIEE, LIVREE, ANNULEE
}
```

### 9.2 Principes SOLID en Pratique

```java
// ==========================================
// S - Single Responsibility Principle
// Une classe = Une seule raison de changer
// ==========================================

// MAUVAIS : La classe fait trop de choses
class UtilisateurServiceMauvais {
    public Utilisateur sauvegarder(Utilisateur u) { /* BDD */ return u; }
    public void envoyerEmail(Utilisateur u) { /* Email */ }
    public String exporterPdf(Utilisateur u) { /* PDF */ return ""; }
    public void loguer(String message) { /* Log */ }
}

// BON : Responsabilité unique
class UtilisateurService {
    private final UtilisateurRepository repository;
    public Utilisateur sauvegarder(Utilisateur u) { return repository.save(u); }
    public Optional<Utilisateur> trouver(Long id) { return repository.findById(id); }
}

class NotificationService {
    public void envoyerEmailBienvenue(Utilisateur u) { /* Email */ }
}

class RapportService {
    public byte[] exporterPdf(Utilisateur u) { /* PDF */ return new byte[0]; }
}

// ==========================================
// O - Open/Closed Principle
// Ouvert à l'extension, fermé à la modification
// ==========================================

// Utiliser des abstractions pour étendre sans modifier
interface StratégieRemise {
    double calculer(double montant);
}

record RemiseVIP(double taux) implements StratégieRemise {
    public double calculer(double montant) { return montant * taux; }
}

record RemiseSaisonière(double montantFixe) implements StratégieRemise {
    public double calculer(double montant) { return Math.min(montantFixe, montant); }
}

class CalculateurCommande {
    // N'a pas besoin d'être modifié pour ajouter une nouvelle stratégie
    public double calculerTotal(double montantBrut, StratégieRemise remise) {
        return montantBrut - remise.calculer(montantBrut);
    }
}

// ==========================================
// D - Dependency Inversion
// Dépendre des abstractions, pas des implémentations
// ==========================================

// Abstractions
interface EnvoiEmailPort {
    void envoyer(String destinataire, String sujet, String corps);
}

interface StockageImagePort {
    String sauvegarder(byte[] image, String nom);
}

// La classe Service dépend des INTERFACES (pas des implémentations)
class ProduitService {
    private final ProduitRepository repository;    // Interface
    private final EnvoiEmailPort emailPort;         // Interface
    private final StockageImagePort imagePort;      // Interface

    // Injection par constructeur (recommandé)
    public ProduitService(ProduitRepository repository,
                          EnvoiEmailPort emailPort,
                          StockageImagePort imagePort) {
        this.repository = repository;
        this.emailPort = emailPort;
        this.imagePort = imagePort;
    }

    // Méthodes métier...
}
```

---

## 10. Exercices Pratiques

### Exercice 1 : Records et Streams

```java
// Créer les records suivants et répondre aux questions

public record Produit(String nom, String categorie, double prix, int stock) {}

List<Produit> catalogue = List.of(
    new Produit("Laptop", "Informatique", 999.99, 15),
    new Produit("Souris", "Informatique", 29.99, 100),
    new Produit("T-shirt", "Vêtements", 19.99, 200),
    new Produit("Pantalon", "Vêtements", 49.99, 80),
    new Produit("Casque audio", "Informatique", 149.99, 30),
    new Produit("Veste", "Vêtements", 89.99, 40)
);

// TODO 1 : Lister les produits Informatique triés par prix décroissant
// TODO 2 : Calculer la valeur totale du stock (prix * stock)
// TODO 3 : Grouper les produits par catégorie (Map<String, List<Produit>>)
// TODO 4 : Trouver le produit le moins cher par catégorie
// TODO 5 : Lister les produits avec un stock < 50, triés par stock croissant
// TODO 6 : Créer un rapport : Map<String, Double> (catégorie → prix moyen)
```

### Exercice 2 : Exceptions Personnalisées

```java
// Implémenter un service de banque avec :
// - CompteNonTrouvéException
// - SoldeInsuffisantException
// - MontantInvalideException

public class CompteBancaire {
    private final String iban;
    private double solde;

    // TODO : Implémenter virer(String ibanSource, String ibanDest, double montant)
    // Règles :
    // - Le montant doit être > 0
    // - Le compte source doit exister
    // - Le compte destination doit exister
    // - Le solde source doit être suffisant
    // - La transaction doit être atomique (tout ou rien)
}
```

### Exercice 3 : Interfaces Fonctionnelles

```java
// Créer un pipeline de traitement de données avec :
// - Un Predicate pour filtrer
// - Une Function pour transformer
// - Un Consumer pour afficher
// - Un Supplier pour générer des données

public class PipelineDonnées<T, R> {
    // TODO : Implémenter un pipeline générique réutilisable
    // La méthode process(Supplier<List<T>> source,
    //                    Predicate<T> filtre,
    //                    Function<T, R> transformation,
    //                    Consumer<R> action)
    // doit :
    // 1. Récupérer les données depuis le Supplier
    // 2. Filtrer avec le Predicate
    // 3. Transformer avec la Function
    // 4. Exécuter le Consumer sur chaque résultat
}
```

---

## Récapitulatif du Module 01

| Concept | Description | Maîtrisé ? |
|---------|-------------|-----------|
| Records | Classes immuables sans boilerplate | A valider |
| Sealed Classes | Hiérarchies de types fermées | A valider |
| Pattern Matching | instanceof sans cast manuel | A valider |
| Switch Expressions | Switch comme expression | A valider |
| Text Blocks | Chaînes multi-lignes | A valider |
| Classes abstraites vs Interfaces | Choix architectural | A valider |
| Polymorphisme | Comportement dynamique | A valider |
| Streams API | Traitement fonctionnel des collections | A valider |
| Optional | Éviter les NPE | A valider |
| Generics | Code générique et type-safe | A valider |
| Exceptions personnalisées | Gestion métier des erreurs | A valider |
| Lambdas et interfaces fonctionnelles | Function, Predicate, Consumer, Supplier | A valider |
| CompletableFuture | Asynchronisme moderne | A valider |

---

**Module précédent** : [Module 00 - Prérequis](../Module_00_Prerequisites/cours.md)
**Module suivant** : [Module 02 - Spring Boot](../Module_02_SpringBoot/cours.md)
**Projet** : [Projet pratique du Module 01](./projet.md)
